<!-- 此文件从 content/guards.md 自动生成，请勿直接修改此文件 -->
<!-- 生成时间: 2026-12-17T08:16:51.537Z -->
<!-- 源文件: content/guards.md -->
<!-- 源哈希: d3d15c9150e72a3b1b560431ff6d7cc4 -->

### 守卫

守卫是一个用 `@Injectable()` 装饰器注解并实现了 `CanActivate` 接口的类。

<figure><img class="illustrative-image" src="/assets/Guards_1.png" /></figure>

守卫有一个**单一职责**：根据运行时存在的条件（如权限、角色或 ACL），判断给定的 ⟦Request⟧ 是否会被路由处理器处理。这通常被称为**授权**。在传统的 Express 应用程序中，授权（及其密切相关的**认证**，通常与之协作）通常由 [middleware](/overview/middlewares) 处理。中间件非常适合认证，因为验证令牌和将属性附加到 `request` 对象等任务不与特定的路由上下文（及其元数据）绑定。

然而，中间件本质上是上下文盲的：它不知道调用 `next()` 之后将执行哪个处理器。另一方面，**守卫**可以访问 `ExecutionContext` 实例，因此它们确切地知道接下来将执行什么。与异常过滤器、管道和拦截器一样，守卫允许您在请求/响应周期的恰当点插入处理逻辑，并且是声明式的。这有助于保持代码 DRY。

> info **提示** 守卫在所有中间件**之后**执行，但在任何拦截器或管道**之前**执行。

#### 授权守卫

如前所述，**授权**是守卫的常见用例，因为只有当调用者（通常是特定的已认证用户）具有足够的权限时，特定的路由才应该可用。我们现在构建的 `AuthGuard` 假设用户已认证，因此请求头中附带了令牌。它提取并验证令牌，并使用提取的信息来确定请求是否可以继续。

```typescript title="auth.guard.ts"
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Observable } from 'rxjs';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise<boolean> | Observable<boolean> {
    const request = context.switchToHttp().getRequest();
    return validateRequest(request);
  }
}

```

> info **提示** 有关真实世界的认证机制示例，请参阅 [authentication](/security/authentication) 章。有关更复杂的授权示例，请参阅 [authorization](/security/authorization) 章。

`validateRequest()` 函数内部的逻辑可以像需要的那样简单或复杂。此示例的目的是展示守卫如何融入请求/响应周期。

每个守卫都必须实现一个 `canActivate()` 方法。它返回一个布尔值，指示当前请求是否被允许，可以是同步的，也可以是异步的（通过 `Promise` 或 `Observable`）。Nest 使用返回值来决定接下来发生什么：

- 如果返回 `true`，则处理请求。
- 如果返回 `false`，Nest 拒绝请求。

<app-banner-enterprise></app-banner-enterprise>

#### 执行上下文

`canActivate()` 方法接收一个参数，即 `ExecutionContext` 实例。`ExecutionContext` 扩展了 `ArgumentsHost`，我们在异常过滤器章节中介绍过。上面的示例使用 `ArgumentsHost` 上定义的相同辅助方法来获取对 `Request` 对象的引用。有关此主题的更多信息，请参阅 [exception filters](/overview/exception-filters#参数主机) 章的**参数宿主**部分。

通过扩展 `ArgumentsHost`，`ExecutionContext` 添加了几个辅助方法，提供了有关当前执行过程的附加详细信息。这些详细信息有助于您构建更通用的守卫，使其能在广泛的控制器、方法和执行上下文中工作。请参阅 [execution context](/fundamentals/execution-context) 章了解有关 `ExecutionContext` 的更多信息。

#### 基于角色的认证

让我们构建一个更实用的守卫，它只允许具有特定角色的用户访问。我们将从一个基本的守卫模板开始，并在接下来的部分中在此基础上构建。目前，它允许所有请求继续：

```typescript title="roles.guard.ts"
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Observable } from 'rxjs';

@Injectable()
export class RolesGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise<boolean> | Observable<boolean> {
    return true;
  }
}

```

#### 绑定守卫

与管道和异常过滤器一样，守卫可以是控制器作用域、方法作用域或全局作用域的。下面，我们使用 `@UseGuards()` 装饰器设置一个控制器作用域的守卫。该装饰器接受一个守卫或逗号分隔的守卫列表，因此您可以使用一个声明应用一组守卫。

```typescript
@Controller('cats')
@UseGuards(RolesGuard)
export class CatsController {}

```

> info **提示** `@UseGuards()` 装饰器是从 `@nestjs/common` 包导入的。

上面，我们传递了 `RolesGuard` 类（而不是实例），将实例化责任留给框架，从而实现了依赖注入。与管道和异常过滤器一样，您也可以传递一个就地实例：

```typescript
@Controller('cats')
@UseGuards(new RolesGuard())
export class CatsController {}

```

上述构造将守卫附加到此控制器声明的每个处理器上。要仅将守卫应用于单个方法，请在**方法级别**使用 `@UseGuards()` 装饰器。

要设置全局守卫，请使用 Nest 应用程序实例的 `useGlobalGuards()` 方法：

```typescript
const app = await NestFactory.create(AppModule);
app.useGlobalGuards(new RolesGuard());

```

> warning **注意** 在混合应用程序中，`useGlobalGuards()` 默认不为连接的微服务设置守卫（请参阅 [Hybrid application](/faq/hybrid-application) 以更改此行为）。在标准（非混合）微服务应用程序中，`useGlobalGuards()` 会全局挂载守卫。

全局守卫应用于应用程序中的每个控制器和每个路由处理器。然而，在任何模块外部注册的全局守卫（如上例中的 `useGlobalGuards()`）不能注入依赖项，因为注册发生在任何模块的上下文之外。为解决此问题，请使用以下构造从任何模块直接注册守卫：

```typescript title="app.module.ts"
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: RolesGuard,
    },
  ],
})
export class AppModule {}

```

> info **提示** 当您使用此方法为守卫执行依赖注入时，无论您在哪个模块中注册它，该守卫都是全局的。我们建议在定义守卫（上例中的 `RolesGuard`）的模块中注册它。此外，`useClass` 不是注册自定义提供者的唯一方法。请参阅 [Custom providers](/fundamentals/dependency-injection) 了解更多信息。

> info **提示** 您可以多次注册 `APP_GUARD` 令牌（在同一或不同模块中）；每个注册的守卫都会为每个请求运行，按注册顺序执行。`APP_GUARD`（与其他 `APP_*` 令牌一样）是一个框架在引导期间消耗的伪提供者：它不能稍后使用 `app.get()` 检索或注入到其他地方。

> info **提示** 使用 `APP_GUARD` 注册的请求作用域和瞬态守卫（以及使用 `APP_*` 令牌注册的其他增强器）应用于控制器、网关和解析器。集成在其他提供者上找到的处理器（例如队列消费者）仅获得默认作用域的守卫。

#### 为每个处理器设置角色

我们的 `RolesGuard` 可以工作，但它还不够智能：它没有利用最重要的守卫特性——[execution context](/fundamentals/execution-context)。它不知道角色，也不知道每个处理器允许哪些角色。例如，`CatsController` 可以为不同的路由设置不同的权限方案。某些路由可能仅对 admin 用户可用，而其他路由对所有人开放。我们如何以灵活和可重用的方式将角色与路由匹配呢？

这时就需要**自定义元数据**（参见 [Reflection and metadata](/fundamentals/execution-context#reflection-and-metadata)）。Nest 允许您通过使用静态 `Reflector.createDecorator()` 方法创建的 **装饰器** 或使用内置的 `@SetMetadata()` **装饰器**，将自定义 **元数据** 附加到路由处理器上。

例如，让我们创建一个带有 `Reflector.createDecorator()` 方法的 `@Roles()` **装饰器**，该方法将元数据附加到处理器上。`Reflector` 由框架开箱即用提供，并从 `@nestjs/core` 包中导出。

```ts
import { Reflector } from '@nestjs/core';

export const Roles = Reflector.createDecorator<string[]>();

```

`Roles` **装饰器** 是一个接受单个 `string[]` 类型参数的函数。

要使用此 **装饰器**，请用它来注解处理器：

```typescript title="cats.controller.ts"
@Post()
@Roles(['admin'])
async create(@Body() createCatDto: CreateCatDto) {
  this.catsService.create(createCatDto);
}

```

在这里，我们将 `Roles` **装饰器** 元数据附加到 `create()` 方法上，表明只有具有 `admin` 角色的用户才应被允许访问此路由。

或者，您不使用 `Reflector.createDecorator()` 方法，而是可以使用内置的 `@SetMetadata()` **装饰器**。请参阅 [low-level approach](/fundamentals/execution-context#low-level-approach) 了解更多信息。

#### 整合所有内容

现在让我们将此与我们的 `RolesGuard` 结合起来。目前，它在所有情况下都返回 `true`，允许每个 **请求** 继续。我们希望返回值为条件性的，基于将**当前用户分配的角色**与正在处理的路由所需的角色进行比较。要访问路由的角色（自定义元数据），我们再次使用 `Reflector` 类，如下所示：

```typescript title="roles.guard.ts"
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { Roles } from './roles.decorator.js';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.get(Roles, context.getHandler());
    if (!roles) {
      return true;
    }
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    return matchRoles(roles, user.roles);
  }
}

```

> info **提示** 在 Node.js 应用程序中，将授权用户附加到 `request` 对象是常见做法。因此，上面的示例假设 `request.user` 包含用户实例及其角色。在您的应用中，您可能在自定义**认证守卫**（或中间件）中进行此关联。有关此主题的更多信息，请参阅 [authentication](/security/authentication) 章。

> warning **警告** `matchRoles()` 函数不是由 Nest 提供。其逻辑可以像您的应用程序所需的那样简单或复杂；此示例的目的是展示守卫如何融入请求/响应周期。

有关以上下文敏感方式使用 `Reflector` 的更多详细信息，请参阅**执行上下文**章的 [Reflection and metadata](/fundamentals/execution-context#reflection-and-metadata) 部分。

当具有不充分权限的用户请求端点时，Nest 会自动返回以下 **响应**：

```json
{
  "statusCode": 403,
  "message": "Forbidden resource",
  "error": "Forbidden"
}

```

在幕后，当守卫返回 `false` 时，框架会抛出一个 `ForbiddenException`。要返回不同的错误 **响应**，请抛出您自己的异常。例如：

```typescript
throw new UnauthorizedException();

```

由守卫抛出的任何异常都由 [exceptions layer](/overview/exception-filters)（全局 **异常过滤器** 和应用于当前上下文的任何 **异常过滤器**）处理。

> info **提示** 有关如何实现授权的实际示例，请参阅 [authorization](/security/authorization) 章。