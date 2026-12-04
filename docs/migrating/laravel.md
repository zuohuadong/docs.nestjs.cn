<!-- 此文件从 content/migrating/laravel.md 自动生成，请勿直接修改此文件 -->
<!-- 生成时间: 2026-12-04T03:03:05.192Z -->
<!-- 源文件: content/migrating/laravel.md -->
<!-- 源哈希: 643ccfdf94e20c8fbe7c980279e6acf5 -->

### 来自 Laravel

Nest 为 Laravel 开发者提供了 Node.js 和 TypeScript 中的相同“电池”，包括第一方包：签入、策略、邮件、队列、文件存储等。服务提供者变为 **模块**，表单请求变为 **验证管道**，而 Sanctum、Fortify、策略、邮件发送器、磁盘、翻译、任务和调度器都有由 Nest 核心团队维护的对应项。变化的是语言（TypeScript）、运行时（Node.js）以及一个习惯：Nest 被拆分成需要安装和导入的包。

如果你正在寻找像 Laravel 这样的 Node.js 框架，或者为 TypeScript 团队寻找 Laravel 的替代方案，本页面将 Laravel 概念映射到其 Nest 等价物，并提供简短的代码并列展示。它以 [what's different](/migrating/laravel#whats-different) 结束，这比语法更重要。有关第一方包的完整列表，请参阅 [Batteries included](/faq/batteries-included)。

#### 概览

| Laravel | Nest | 阅读更多 |
| --- | --- | --- |
| `laravel new`, `composer run dev` | `nest new`, `npm run start:dev` | [First steps](/first-steps) |
| Artisan `make:*` 命令, `tinker` | `nest generate`，REPL | [CLI usages](/cli/usages), [REPL](/recipes/repl) |
| 服务容器和服务提供者 | **模块** 和 **提供者** | [Modules](/modules), [Providers](/overview/providers) |
| 路由和 **控制器** | 使用路由 **装饰器** 的 **控制器** | [Controllers](/overview/controllers) |
| 中间件 | **中间件**、**守卫** 和 **拦截器** | [Middleware](/overview/middlewares) |
| 表单请求 | **管道**，使用 Zod 或 class-validator | [Validation](/techniques/validation) |
| API 资源 | 普通对象，或 `ClassSerializerInterceptor` | [Serialization](/application/serialization) |
| Eloquent 和 **迁移** | Drizzle 或 TypeORM 及其 **迁移** 工具 | [Drizzle](https://docs.nestjs.com/data/drizzle), [TypeORM](/recipes/sql-typeorm) |
| Sanctum, Fortify, Socialite | `@nestjs/authentication` | [Authentication](/security/authentication) |
| 门和策略 | `@nestjs/authorization` | [Authorization](/security/authorization) |
| **速率限制** | `@nestjs/throttler` | [Rate limiting](/security/rate-limiting) |
| `config/` 和 `.env` | `@nestjs/config` | [Configuration](/application/configuration) |
| 异常处理器 | **异常过滤器** | [Exception filters](/overview/exception-filters) |
| 队列和 **任务** | `@nestjs/bullmq` | [Queues](/techniques/queues) |
| 调度器，`onOneServer()` | `@nestjs/schedule`，使用 `@nestjs/locks` | [Task scheduling](/techniques/task-scheduling) |
| 邮件和邮件发送器 | `@nestjs/mail` | [Mail](/application/mail) |
| 存储和 Flysystem 磁盘 | `@nestjs/storage` | [File storage](/application/file-storage) |
| 本地化 | `@nestjs/i18n` | [Internationalization](/application/i18n) |
| 缓存 | `@nestjs/cache-manager` | [Caching](/data/caching) |
| 事件和监听器 | `@nestjs/event-emitter` | [Events](/application/events) |
| 广播，Reverb | **网关** | [Gateways](/websockets/gateways) |
| `Http` 门面 | `@nestjs/http-client` | [HTTP client](/application/http-client) |
| Pest, PHPUnit | `@nestjs/testing` 使用 Vitest | [Testing](/fundamentals/testing) |
| Telescope, Pulse, Nightwatch | NestJS Observe | [Observability](/observability/overview) |
| Blade | 一个视图引擎和 `@Render()` | [Model-View-Controller](/http/mvc) |
| 用于 Webhook、工作流和 API 文档的社区包 | `@nestjs/webhooks`, `@nestjs/workflows`, `@nestjs/swagger` 等 | [Beyond Laravel's defaults](/migrating/laravel#beyond-laravels-defaults) |

#### 启动项目

`laravel new` 创建一个应用程序，`composer run dev` 启动 `php artisan serve`（一个队列 **消费者** 和 Vite）。Nest CLI 创建项目并生成代码，就像 Artisan 的 `make:*` 命令一样：

```bash
$ npm i -g @nestjs/cli
$ nest new orders-api
$ cd orders-api
$ nest generate resource orders

```

`npm run start:dev` 启动应用程序并在文件更改时重启。队列 **消费者** 和定时 **任务** 在同一进程中运行，因此没有第二个命令。`nest generate resource orders` 创建一个包含 **控制器**、**服务**、**DTO** 和测试文件的 **模块**，类似于 `make:model Order -crR`。`php artisan tinker` 成为 [REPL](/recipes/repl)，其中所有 **提供者** 都可供使用：`await get(OrdersService).findOne(...)`。

#### 服务提供者变为模块

Laravel 应用程序通过约定找到其 **控制器**、策略和监听器，服务提供者在容器中注册绑定。Nest 应用程序是一个 **模块** 的树，每个 **模块** 列出了其包含的内容：

```typescript title="orders/orders.module.ts"
import { Module } from '@nestjs/common';
import { PaymentsModule } from '../payments/payments.module.js';
import { OrderPolicy } from './order.policy.js';
import { OrdersController } from './orders.controller.js';
import { OrdersRepository } from './orders.repository.js';
import { OrdersService } from './orders.service.js';

@Module({
  imports: [PaymentsModule],
  controllers: [OrdersController],
  providers: [OrdersService, OrdersRepository, OrderPolicy],
})
export class OrdersModule {}

```

根 **模块** `AppModule` 导入功能 **模块**。没有自动发现：未列出的 **控制器** 不会提供任何路由。代码按功能分组，而非按类型：订单 **控制器**、**服务** 和策略一起存在于 `src/orders` 中，而不是在 `app/Http/Controllers` 和 `app/Policies` 中。

##### 绑定和 **依赖注入**

服务提供者将接口绑定到实现：

```php
// app/Providers/AppServiceProvider.php
public function register(): void
{
    $this->app->bind(PaymentGateway::class, StripePaymentGateway::class);
}

```

TypeScript 接口在运行时不存在，因此 Nest 绑定一个抽象类或一个 **注入令牌**。**模块** 执行 `bind()` 的操作，并将绑定导出给导入它的 **模块**：

```typescript title="payments/payments.module.ts"
import { Module } from '@nestjs/common';
import { PaymentGateway } from './payment-gateway.js';
import { StripePaymentGateway } from './stripe-payment-gateway.js';

@Module({
  providers: [{ provide: PaymentGateway, useClass: StripePaymentGateway }],
  exports: [PaymentGateway],
})
export class PaymentsModule {}

```

构造函数注入然后像在 Laravel 中一样工作，并且每个 **提供者** 默认都是单例。参见 [Custom providers](/fundamentals/dependency-injection)。

Nest 没有门面。`Mail::to()`、`Cache::get()` 和 `Storage::disk()` 成为一个邮件发送器、一个缓存和一个磁盘，被注入到使用它们的类中，测试通过提供另一个值来替换它们。

#### 路由和 **控制器**

Laravel API 在 `routes/api.php` 中注册一个资源 **控制器**：

```php
// routes/api.php
Route::apiResource('orders', OrderController::class)
    ->only(['index', 'store', 'show', 'destroy'])
    ->middleware('auth:sanctum');

```

**控制器** 接收路由模型绑定的订单并进行授权：

```php
// app/Http/Controllers/OrderController.php
public function show(Order $order)
{
    Gate::authorize('view', $order);

    return new OrderResource($order);
}

public function destroy(Order $order)
{
    Gate::authorize('cancel', $order);
    $this->orders->cancel($order);

    return response()->noContent();
}

```

在 Nest 中，**控制器** 使用 **装饰器** 声明其路由，因此没有路由文件：

```typescript title="orders/orders.controller.ts"
import {
  Body,
  Controller,
  Delete,
  Get,
  HttpCode,
  Param,
  ParseUUIDPipe,
  Post,
} from '@nestjs/common';
import { CurrentUser } from '@nestjs/authentication';
import { Can } from '@nestjs/authorization';
import type { User } from '../users/user.js';
import {
  createOrderSchema,
  type CreateOrderDto,
} from './create-order.schema.js';
import { OrdersService } from './orders.service.js';

@Controller('orders')
@Can.Anyone() // OrdersService checks each order against OrderPolicy
export class OrdersController {
  constructor(private readonly ordersService: OrdersService) {}

  @Get()
  findAll(@CurrentUser() user: User) {
    return this.ordersService.findForUser(user);
  }

  @Get(':id')
  findOne(@CurrentUser() user: User, @Param('id', ParseUUIDPipe) id: string) {
    return this.ordersService.findOne(user, id);
  }

  @Post()
  create(
    @CurrentUser() user: User,
    @Body({ schema: createOrderSchema }) dto: CreateOrderDto,
  ) {
    return this.ordersService.place(user, dto);
  }

  @Delete(':id')
  @HttpCode(204)
  cancel(@CurrentUser() user: User, @Param('id', ParseUUIDPipe) id: string) {
    return this.ordersService.cancel(user, id);
  }
}

```

区别如下：

- `@Controller('orders')` 是 URL 前缀，每个方法 **装饰器** 添加一个路径。路由参数以 `:id` 形式编写。`app.setGlobalPrefix('api')` 添加了 Laravel 为 `routes/api.php` 提供的前缀。
- 没有资源路由和路由名称。上述四个方法是 `Route::apiResource()` 注册的，并明确写出。
- 没有路由模型绑定。像 `ParseUUIDPipe` 这样的 **管道** 检查参数，**服务** 加载记录，并在没有记录时抛出 `NotFoundException`，就像 `findOrFail()` 所做的那样。
- 处理程序以 JSON 形式返回主体。默认情况下，`POST` 回答 `201`；`@HttpCode()` 会更改它。
- 使用 `@nestjs/authentication`，除非标记为 `@Public()`，否则每个路由都需要已签入用户，因此 `auth:sanctum` 是默认值。`@CurrentUser()` 是 `$request->user()`。`@Can.Anyone()` 在 [Gates and policies](/migrating/laravel#gates-and-policies) 中解释。

##### 中间件、守卫和拦截器

Laravel 中间件包装请求，其中一些部分，例如 `auth` 和 `can`，决定控制器是否运行。Nest 将这些角色拆分为按此顺序运行的组件：

| Nest | 运行时间 | Laravel 对应项 |
| --- | --- | --- |
| [Middleware](/overview/middlewares) | 路由前，带有原始请求和响应 | 全局中间件 |
| [Guards](/overview/guards) | 路由后，决定处理程序是否运行 | `auth`、`can`、`throttle` 中间件 |
| [Interceptors](/overview/interceptors) | 包围处理程序，可访问其结果 | 修改响应的中间件 |
| [Pipes](/pipes) | 在每个参数上，处理程序之前 | 表单请求 |
| [Exception filters](/overview/exception-filters) | 任何上层抛出异常时 | 异常处理程序的 `render()` 回调 |

#### 表单请求变为验证管道

表单请求包含请求的规则：

```php
// app/Http/Requests/StoreOrderRequest.php
public function rules(): array
{
    return [
        'items' => ['required', 'array', 'min:1'],
        'items.*.product_id' => ['required', 'uuid', 'exists:products,id'],
        'items.*.quantity' => ['required', 'integer', 'between:1,20'],
        'note' => ['nullable', 'string', 'max:500'],
    ];
}

```

在 Nest 中，输入由**管道**进行验证。使用 Zod 等 [Standard Schema](https://standardschema.dev/) 库描述主体，参数类型从模式中推断出来：

```typescript title="orders/create-order.schema.ts"
import { z } from 'zod';

export const createOrderSchema = z.object({
  items: z
    .array(
      z.object({
        productId: z.uuid(),
        quantity: z.int().min(1).max(20),
      }),
    )
    .min(1),
  note: z.string().max(500).nullish(),
});

export type CreateOrderDto = z.infer<typeof createOrderSchema>;

```

控制器使用 `@Body()` 的 `schema` 选项传递它，在 `main.ts`、`app.useGlobalPipes(new StandardSchemaValidationPipe())` 中一行代码就为整个应用程序开启了验证。有三点不同：

- **状态码是 400，而不是 422。** 响应的 `message` 列出了每个失败的规则，每个规则都以字段路径为前缀。
- **模式检查形状，而不是数据库。** 没有 `exists` 或 `unique` 规则：服务会检查这些。
- **授权不在请求中。** 表单请求的 `authorize()` 成为策略检查。

如果更喜欢使用类，请使用 [class-validator](https://github.com/typestack/class-validator) 装饰器编写 DTO 并绑定 `ValidationPipe`。参见 [Validation](/techniques/validation)。

> warning **警告** TypeScript 类型在运行时不存在，因此仅有类型注解无法进行任何验证。如果没有验证管道，`@Body() dto: CreateOrderDto` 将接收客户端发送的任何 JSON。

API 资源没有直接对应项：资源的 `toArray()` 成为一个将行映射到纯对象的函数，或一个仅选择特定列的查询。参见 [Serialization](/application/serialization)。

#### Eloquent 变为 Drizzle 或 TypeORM

Nest 通过第一方包集成您选择的 ORM。本页面展示了 [Drizzle](https://docs.nestjs.com/data/drizzle)，其中模式是 TypeScript 且查询像 SQL 一样读取，以及 [TypeORM](/recipes/sql-typeorm)，其中模型是装饰器类；[Sequelize](/data/sequelize) 和 [Mongoose](/techniques/mongo) 也有相应的包。两者都不是活动记录：行是纯对象，查询通过注入的数据库进行。

Laravel 迁移：

```php
// database/migrations/2026_11_30_000000_create_orders_table.php
Schema::create('orders', function (Blueprint $table) {
    $table->uuid('id')->primary();
    $table->foreignUuid('user_id')->constrained()->cascadeOnDelete();
    $table->enum('status', ['pending', 'paid', 'shipped'])->default('pending');
    $table->integer('total_cents');
    $table->timestamps();
});

```

使用 Drizzle，表在 TypeScript 中声明一次，迁移由它生成：

```typescript title="database/schema.ts"
import { integer, pgEnum, pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid().primaryKey().defaultRandom(),
  email: text().notNull().unique(),
});

export const orderStatus = pgEnum('order_status', ['pending', 'paid', 'shipped']);

export const orders = pgTable('orders', {
  id: uuid().primaryKey().defaultRandom(),
  userId: uuid('user_id')
    .notNull()
    .references(() => users.id, { onDelete: 'cascade' }),
  status: orderStatus().notNull().default('pending'),
  totalCents: integer('total_cents').notNull(),
  createdAt: timestamp('created_at').notNull().defaultNow(),
  updatedAt: timestamp('updated_at').notNull().defaultNow(),
});

export type Order = typeof orders.$inferSelect;

```

`make:migration` 和 `migrate` 变为 `npx drizzle-kit generate`，它根据模式的变更写入 SQL 迁移，以及 `npx drizzle-kit migrate`。使用 TypeORM 时，`migration:generate` 和 `migration:run` 执行相同操作。没有约定填充内容：`timestamps()` 是您声明并保持更新的两个列。参见 [Migrations](https://docs.nestjs.com/data/drizzle#迁移)。

`DrizzleModule.forRootAsync()` 在根模块中注册数据库一次，查询通过它进行。`$user->orders()->latest()->get()` 和 `Order::find($id)` 变为：

```typescript title="orders/orders.repository.ts"
import { Injectable } from '@nestjs/common';
import { InjectDrizzle } from '@nestjs/drizzle';
import { desc, eq } from 'drizzle-orm';
import type { NodePgDatabase } from 'drizzle-orm/node-postgres';
import { orders } from '../database/schema.js';

@Injectable()
export class OrdersRepository {
  constructor(@InjectDrizzle() private readonly db: NodePgDatabase) {}

  findForUser(userId: string) {
    return this.db
      .select()
      .from(orders)
      .where(eq(orders.userId, userId))
      .orderBy(desc(orders.createdAt));
  }

  async findById(id: string) {
    const [order] = await this.db.select().from(orders).where(eq(orders.id, id));
    return order;
  }
}

```

查询在被 `await` 时运行，没有延迟加载：`$order->user` 没有在首次访问时查询的对应项，因此 N+1 不可能隐藏在模板中。使用 `join` 或 Drizzle 的关系查询加载相关行，就像 `with()` 所做的那样，并在您使用 `DB::transaction()` 的地方使用 `db.transaction()`。参见 [Relations](https://docs.nestjs.com/data/drizzle#关联关系)。

#### 登录：Sanctum 和 Fortify

Laravel 将登录分散在 Sanctum、Fortify 和 Socialite 中。`@nestjs/authentication` 在一个包中涵盖了它们，并将用户表留给您：

- **用户是您的表。** 该包从不读取它：您的凭证提供者通过 ID 加载用户，就像 Eloquent 用户提供者一样。
- **密码** 使用 `PasswordHasher` 进行哈希，使用 OWASP 的 scrypt 参数，而 Laravel 默认为 bcrypt。`needsRehash()` 像 `Hash::needsRehash()` 一样工作。
- **会话** 是服务器端的，存储在 `HttpOnly` Cookie 中。`SignInService.signIn()` 是 `Auth::login()` 和 `session()->regenerate()` 在一个调用中的体现。
- **Fortify 的流程** 是您从自己的控制器调用的服务：电子邮件验证、密码重置链接和带恢复代码的 TOTP 双因素认证，以及魔术链接。
- **Sanctum 的令牌** 成为短期访问令牌和轮换刷新令牌，用于移动应用程序，以及用户创建和撤销的 [API keys](/security/authentication#issue-api-keys-to-partners)，例如个人访问令牌。与 Sanctum 一样，该包只存储每个密钥的 SHA-256 哈希。
- **Socialite 的提供者** 成为 OpenID Connect 提供者，带有 `google()`、`github()` 和 `microsoft()` 预设。

Fortify 为您注册路由。使用 `@nestjs/authentication`，您编写控制器，而该包执行检查：

```typescript title="auth/auth.controller.ts"
import { Body, Controller, HttpCode, Post, UnauthorizedException } from '@nestjs/common';
import { Public, SignInService } from '@nestjs/authentication';
import { signInSchema, type SignInDto } from './auth.schemas.js';
import { CredentialsService } from './credentials.service.js';

@Public()
@Controller('auth')
export class AuthController {
  constructor(
    private readonly credentialsService: CredentialsService,
    private readonly signInService: SignInService,
  ) {}

  @Post('sign-in')
  @HttpCode(200)
  async signIn(@Body({ schema: signInSchema }) body: SignInDto) {
    const user = await this.credentialsService.verify(body.email, body.password);
    if (!user) {
      throw new UnauthorizedException('Invalid email or password');
    }
    const { session } = await this.signInService.signIn(user.id, { method: 'password' });
    return { mfaRequired: session.mfa === 'pending' };
  }
}

```

`CredentialsService` 是您的：它使用 `PasswordHasher` 检查密码，就像 `Auth::attempt()` 所做的那样。在 Fortify 发布迁移的地方，该包通过您针对其接口实现的存储在您的数据库中保留会话和令牌。[Authentication](/security/authentication) 章逐步构建了上述每个流程。

##### 守卫和策略

Laravel 策略几乎是一一对应的。一个带有 `before()` 过滤器的策略：

```php
// app/Policies/OrderPolicy.php
public function before(User $user, string $ability): bool|null
{
    return $user->is_admin ? true : null;
}

public function view(User $user, Order $order): bool
{
    return $user->id === $order->user_id;
}

public function cancel(User $user, Order $order): bool
{
    return $user->id === $order->user_id && $order->status === 'pending';
}

```

用于 `@nestjs/authorization` 的相同策略，一个其方法是**能力**的类：

```typescript title="orders/order.policy.ts"
import { Policy, type PolicyBefore } from '@nestjs/authorization';
import type { Order } from '../database/schema.js';
import type { User } from '../users/user.js';

@Policy()
export class OrderPolicy implements PolicyBefore<User> {
  // Admins pass every check of this policy.
  before(user: User | null) {
    if (user?.roles.includes('admin')) {
      return true;
    }
  }

  view(user: User, order: Order) {
    return order.userId === user.id;
  }

  cancel(user: User, order: Order) {
    return order.userId === user.id && order.status === 'pending';
  }
}

```

`Gate::authorize('view', $order)` 在注入的 `AuthorizationService` 上变为 `authorize()`。如果没有路由模型绑定，服务首先加载订单：

```typescript title="orders/orders.service.ts"
async findOne(user: User, id: string) {
  const order = await this.ordersRepository.findById(id);
  if (!order) {
    throw new NotFoundException();
  }
  await this.authorizationService.authorize(OrderPolicy, 'view', user, order);
  return order;
}

```

- 当策略拒绝时，`authorize()` 抛出异常，这会回答 `403`，或对访客回答 `401`。`can()` 回答 `true` 或 `false`，就像 `$user->can()` 一样。
- 不需要记录的检查，例如只接收用户的 `create` 能力，作为 `@Can(OrderPolicy, 'create')` 放在路由上，就像 `can` 中间件一样。能力名称经过类型检查。
- 与 Laravel 不同，授权守卫**默认拒绝**：声明了没有检查的路由，带有 `@Can()`、`@Can.Anyone()` 或 `@Public()`，是关闭的。这就是为什么 `OrdersController` 声明 `@Can.Anyone()` 并在服务中检查。

参见 [Authorization](/security/authorization)。

`RateLimiter::for()` 和 `throttle` 中间件变为 `@nestjs/throttler`：在 `ThrottlerModule.forRoot()` 中的命名限制、全局 `ThrottlerGuard` 和每个路由的 `@Throttle()`。参见 [Rate limiting](/security/rate-limiting)，以及 [Rate-limit sign-in](/security/authentication#rate-limit-sign-in) 查看像 Fortify 那样的登录限制。

#### 配置和错误

`@nestjs/config` 读取 `.env` 文件和环境变量，使用模式进行验证，因此缺少 `DATABASE_URL` 会在启动时停止应用程序，并将 `config()` 替换为可注入的 `ConfigService`。参见 [Configuration](/application/configuration)。

`abort(404)` 变为抛出的 `NotFoundException`，而 `HttpException` 的其他子类会以带有状态的 JSON 错误响应形式出现；任何其他异常都成为 `500`。异常处理器的 `render()` 回调变为**异常过滤器**，这些类使用 `@Catch()` 装饰器进行装饰。参见 [Exception filters](/overview/exception-filters)。

#### 队列和任务

Laravel 任务是一个具有 `handle()` 方法的类，被分派到队列中：

```php
// app/Jobs/GenerateInvoice.php
class GenerateInvoice implements ShouldQueue
{
    use Queueable;

    public function __construct(public Order $order) {}

    public function handle(InvoiceRenderer $renderer): void
    {
        // ...
    }
}

GenerateInvoice::dispatch($order);

```

`@nestjs/bullmq` 将任务类拆分为两部分。一个处理器类接收队列中的任务，而任务本身是纯数据：

```typescript title="invoices/invoice.processor.ts"
import { Processor, WorkerHost } from '@nestjs/bullmq';
import type { Job } from 'bullmq';
import { InvoiceRenderer } from './invoice-renderer.js';

@Processor('invoices')
export class InvoiceProcessor extends WorkerHost {
  constructor(private readonly renderer: InvoiceRenderer) {
    super();
  }

  async process(job: Job<{ orderId: string }>) {
    await this.renderer.render(job.data.orderId);
  }
}

```

一个服务注入队列后向其中添加任务，如 `dispatch()` 所示：

```typescript title="orders/orders.service.ts"
// constructor(@InjectQueue('invoices') private readonly invoices: Queue) {}
await this.invoices.add('generate', { orderId: order.id }, { attempts: 5 });

```

- **传递 id，而不是模型。** 任务数据是 JSON，不像 Laravel 的队列任务那样会自动重新加载模型：处理器会加载它需要的。
- **重试是任务选项**：`attempts`、`backoff` 和 `delay`。
- **BullMQ 在 Redis 上运行**，或者通过其 `backendFactory` 选项在 PostgreSQL 上运行，后者允许新的 Laravel 应用程序在数据库中排队任务。参见 [Queues](/techniques/queues)。
- **工作进程在应用程序进程中运行**，或者在一个启动相同模块的独立进程中运行。

对于 Horizon 显示的内容，[NestJS Observe](/observability/overview) 将每个任务的等待时间、运行时间、尝试次数和失败次数记录为托管服务。

#### 调度

Laravel 的调度器位于 `routes/console.php`，并从一个 cron 条目运行：

```php
// routes/console.php
Schedule::job(new ExportInvoices)
    ->dailyAt('02:00')
    ->onOneServer()
    ->withoutOverlapping();

```

在 Nest 中，来自 `@nestjs/schedule` 的 `@Cron()` 会放在任何提供者的方法上，并且调度在应用程序内部运行。来自 `@nestjs/locks` 的 `@OnOneInstance()` 和 `@WithoutOverlapping()` 执行与 `onOneServer()` 和 `withoutOverlapping()` 相同的功能：

```typescript title="invoices/invoice-export.job.ts"
import { Injectable } from '@nestjs/common';
import { OnOneInstance, WithoutOverlapping } from '@nestjs/locks';
import { Cron } from '@nestjs/schedule';

@Injectable()
export class InvoiceExportJob {
  @Cron('0 2 * * *', { name: 'invoice-export' })
  @OnOneInstance({ key: 'invoices:nightly-export' })
  @WithoutOverlapping()
  async exportInvoices() {
    // ...
  }
}

```

Laravel 从缓存存储中获取这些锁。`@nestjs/locks` 从您在数据库或 Redis 上实现的存储中获取它们，如 [Keep locks in your database](/reliability/locks#keep-locks-in-your-database) 所示。参见 [Task scheduling](/techniques/task-scheduling)。

#### 邮件

Laravel mailable 包含一个信封和内容：

```php
// app/Mail/OrderShipped.php
class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    public function __construct(public Order $order) {}

    public function envelope(): Envelope
    {
        return new Envelope(subject: 'Your order has shipped');
    }

    public function content(): Content
    {
        return new Content(view: 'mail.orders.shipped');
    }
}

```

来自 `@nestjs/mail` 的邮件类从一个 `render()` 方法返回主题、模板名称以及模板读取的值：

```typescript title="notifications/order-shipped.mail.ts"
import { Injectable } from '@nestjs/common';
import type { Mailable } from '@nestjs/mail';
import type { Order } from '../database/schema.js';

@Injectable()
export class OrderShippedMail implements Mailable<{ order: Order }> {
  render({ order }: { order: Order }) {
    return {
      subject: 'Your order has shipped',
      template: 'order-shipped',
      context: { order },
    };
  }
}

```

`Mail::to($user)->send(new OrderShipped($order))` 成为对注入的 `Mailer` 的调用，而 `data` 的类型来自邮件类：

```typescript title="orders/orders.service.ts"
await this.mailer.send(OrderShippedMail, {
  to: { name: customer.name, address: customer.email },
  data: { order },
});

```

- **模板**是逻辑无关的、Handlebars 风格的 HTML 文件，它会转义每个值。
- **传输器**：SMTP、Resend、Postmark、SendGrid 和 Amazon SES，以及用于开发的**文件**和**日志**传输器。
- **`Mail::fake()`** 变为 `InMemoryMailTransport`，其 `assertSent()` 根据收件人或邮件类查找邮件。
- **队列邮件和 `afterCommit()`**。从任务中发送，或者使用 [`@nestjs/outbox`](/reliability/outbox)，该方法在与订单相同的事务中保存消息，并在提交后发送，并包含重试。

参见 [Mail](/application/mail)。

#### 文件和翻译

Laravel 的 Flysystem 磁盘变为来自 `@nestjs/storage` 的**磁盘**：一个本地文件夹、S3 或类似 S3 的存储（如 R2）。`Storage::put()` 变为 `put()`，`temporaryUrl()` 变为 `signedUrl()`：

```typescript title="invoices/invoices.service.ts"
import { Injectable } from '@nestjs/common';
import { InjectDisk, StorageDisk } from '@nestjs/storage';

@Injectable()
export class InvoicesService {
  constructor(@InjectDisk('private') private readonly files: StorageDisk) {}

  async store(orderId: string, pdf: Buffer) {
    const key = `invoices/${orderId}.pdf`;
    await this.files.put(key, pdf, { contentType: 'application/pdf' });
    return this.files.signedUrl(key, { expiresIn: '15m' });
  }
}

```

本地磁盘会签署自己的 URL，因此 `signedUrl()` 在没有 S3 的开发环境中也有效，并且 `Storage::fake()` 变为 `InMemoryDisk`。参见 [File storage](/application/file-storage)。

`lang/en/orders.php` 变为每个语言和命名空间的 JSON 目录，使用单花括号中的占位符和命名的复数形式：

```json
{
  "notFound": "Order #{id} was not found.",
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  }
}

```

`__('orders.not_found', ['id' => $id])` 变为注入的 `I18nService` 上的 `t()`。键的类型来自英文目录，因此拼写错误的键会编译失败：

```typescript title="orders/orders.service.ts"
throw new NotFoundException(this.i18n.t('orders.notFound', { args: { id } }));

```

复数遵循每种语言的规则，并且语言是根据请求从 `Accept-Language`（查询参数、Cookie 或用户保存的语言）解析的。参见 [Internationalization](/application/i18n)。

#### 缓存、事件、广播和 HTTP

- **缓存**：`@nestjs/cache-manager` 提供一个可注入的缓存，支持 `get()`、`set()` 和 `del()`，内存或 Redis 上。TTL 以毫秒为单位，而不是秒。参见 [Caching](/data/caching)。
- **事件**：`OrderShipped::dispatch($order)` 和监听器的 `handle()` 变为 `emit()` 和一个使用 `@OnEvent('order.shipped')` 装饰的方法，来自 `@nestjs/event-emitter`。没有模型事件：从保存行的服务中发出事件。参见 [Events](/application/events)。
- **广播**：Reverb 和广播事件变为 [gateways](/websockets/gateways)，即应用程序内部的 WebSocket 服务器，使用 Socket.IO 或 `ws`。认证**守卫**和 `@CurrentUser()` 在**网关**中也有效。

`Http` 门面变为基于 Node.js 中 `fetch` 的 `@nestjs/http-client`。`Http::withToken($key)->get(...)` 变为一个命名**客户端**，在**模块**中注册其基础 URL、**头部**和超时，并在使用处注入：

```typescript title="shipping/shipping-rates.service.ts"
import { Injectable } from '@nestjs/common';
import { HttpClient, InjectHttpClient } from '@nestjs/http-client';

interface Rate {
  service: string;
  cents: number;
}

@Injectable()
export class ShippingRatesService {
  constructor(@InjectHttpClient('carrier') private readonly carrier: HttpClient) {}

  async rates(zip: string) {
    const { data } = await this.carrier.get<Rate[]>('/rates', { query: { zip } });
    return data;
  }
}

```

与 `Http` 不同，该**客户端**默认会重试 `GET`、`PUT` 和 `DELETE` **请求**最多 3 次，并且在非 2xx **响应**时抛出异常。`Http::fake()` 变为传递给测试中的存根 `fetch`，该存根由 `HttpClientModule.forRoot()` 使用。参见 [HTTP client](/application/http-client)。

#### 测试

当 Pest 功能测试调用整个应用程序上的 `getJson()` 时，Nest 测试会构建一个包含被测部分的测试**模块**，将假对象放置在依赖项的位置，并使用 [Supertest](https://github.com/ladjs/supertest) 发送**请求**。此测试仅创建**控制器**，并使用一个假**服务**：

```typescript title="orders/orders.controller.spec.ts"
import { Test } from '@nestjs/testing';
import type { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { vi } from 'vitest';
import { OrdersController } from './orders.controller.js';
import { OrdersService } from './orders.service.js';

describe('OrdersController', () => {
  let app: INestApplication;
  const ordersService = { findForUser: vi.fn() };

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      controllers: [OrdersController],
      providers: [{ provide: OrdersService, useValue: ordersService }],
    }).compile();
    app = moduleRef.createNestApplication();
    await app.init();
  });

  afterAll(() => app.close());

  it('lists orders', async () => {
    ordersService.findForUser.mockResolvedValue([]);
    await request(app.getHttpServer()).get('/orders').expect(200, []);
  });
});

```

对于整个应用程序，导入 `AppModule` 并用 `overrideProvider()` 替换**提供者**。没有 `RefreshDatabase` 也没有 `actingAs()`：将 `DATABASE_URL` 指向测试数据库，先应用**迁移**，然后通过您的登录路由登录。新项目使用 [Vitest](https://vitest.dev/)，其 `describe()` 和 `it()` 的读取方式与 Pest 非常相似。参见 [Testing](/fundamentals/testing)。

#### 监控和命令

[NestJS Observe](/observability/overview) 取代了 Pulse 和 Nightwatch：请求和任务的跟踪细化到类和方法，以及带有堆栈跟踪和日志的错误。`nest new` 设置其 SDK，仪表板是一个托管服务，提供免费套餐。没有像 Telescope 那样的本地仪表板。

一个 Artisan 命令或一个 seeder 变成了一个脚本，该脚本在没有 HTTP 服务器的情况下启动应用程序的**模块**，即 [standalone application](/standalone-applications)：`NestFactory.createApplicationContext(AppModule)`，然后 `app.get(CartsService).closeStale()`。有关参数、选项和帮助文本，请使用 [nest-commander](/recipes/nest-commander)。

#### 超越 Laravel 的默认设置

几个第一方**提供者**包涵盖了 Laravel 应用程序使用社区包或自身代码来填补的领域：[webhooks](/http/webhooks) 是签名的、重试和验证的，持久的 [workflows](/reliability/workflows)，其步骤在重启后仍然存在，一个 [transactional outbox](/reliability/outbox)，[idempotency keys](/reliability/idempotency)，[retries and circuit breakers](/reliability/resilience)，[distributed locks](/reliability/locks)，[OpenAPI documents](/openapi/introduction) 是从您的**控制器**构建的，[GraphQL](/graphql/quick-start)，[microservice transports](/microservices/basics) 用于 Kafka、RabbitMQ、NATS 和 gRPC，以及 [AI](/ai/overview) 和 [MCP](/mcp/overview) 包。有关完整列表，请参阅 [Batteries included](/faq/batteries-included)。

#### 前端、管理和计费

Nest 是一个后端框架，因此一些 Laravel 的部分映射到其他东西：

- **Blade、Livewire 和 Inertia。** Nest 使用 Handlebars 和 `@Render()` 等视图引擎进行服务器端页面渲染，如 [Model-View-Controller](/http/mvc) 所示。大多数 Nest 应用程序是位于独立前端背后的 API，例如 [Next.js](/recipes/nextjs)。
- **Nova。** 团队使用读取数据库的管理面板，或在其自己的前端中的内部页面。
- **Cashier。** 调用您的支付**提供者**的 SDK，并使用 `@nestjs/webhooks` 接收其 Webhook，如 [payments tutorial](/tutorials/payments-webhooks) 所做的那样。
- **通知。** 邮件、**网关**和数据库行都是第一方组件，一个小的自有**服务**根据用户选择通道，如 `via()` 所做的那样。
- **启动套件。** `nest new` 创建一个 API；`@nestjs/authentication` 提供登录，而您的前端提供屏幕。

#### 有何不同

上述映射适用于结构。以下是改变您编写代码的方式的差异。

**应用程序保留在内存中。** 在 PHP-FPM 下，Laravel 为每次**请求**启动。Nest 应用程序启动一次，并在同一进程中为每次**请求**提供服务，类似于 Octane。**提供者**是一个被所有**请求**共享的单例，因此请将每次**请求**的数据保留在参数中，而不是在 `this` 上。

**一个进程同时服务多个**请求**。Node.js 在一个线程上运行您的代码，当一个**请求**等待数据库时，其他**请求**会运行。忘记的 `await` 不会阻塞：在查询完成之前代码会继续执行。处理程序中的 CPU 密集型工作会阻塞所有其他**请求**，因此将其移至 [queue](/techniques/queues)，并运行多个进程或容器以利用多个核心。

**没有全局**请求**，没有门面。**没有 `request()` 或 `auth()` 辅助函数。将用户传递给**服务**，或从 `AsyncLocalStorage` 读取每次**请求**状态，该状态通过 `await`s 跟踪**请求**。参见 [Async local storage](/recipes/async-local-storage)。

**一切都明确地连接。** Laravel 会发现策略、监听器和包**提供者**。在 Nest 中，安装包后不会配置任何内容：应用程序在启动时的行为可以从其**模块**中读取。

**电池是单独的包。** 每个第一方包都是单独安装的，因此项目只携带它使用的部分。[Batteries included](/faq/batteries-included) 列出了所有这些。

**选择您的团队熟悉的 ORM。** Eloquent 是 Laravel 的一部分，并且每个 Laravel 包都假设它。Nest 中保持状态的包，例如会话存储和锁存储，通过一个小的存储接口工作，因此它们在 Drizzle、TypeORM 或您选择的任何 ORM 上运行。

**装饰器和类型。** `@Controller()` 和 `@Injectable()` 扮演了像 `#[Fillable]` 这样的 PHP 属性的角色：它们记录了框架读取的元数据。类型仅存在于编译时，因此**请求**体或任务的数据就是发送的内容，只有 [validation pipe](/techniques/validation) 或**模式**在运行时检查它。

**数字是双精度浮点数。** JavaScript 没有小数类型，因此请将金钱保留为整数分。

**ES 模块和 npm。** Nest 12 包是 ES 模块，项目使用 `.js` 扩展名导入本地文件，即使是从 `.ts` 文件中导入，因为这是编译文件的名称。npm 和 `package.json` 取代了 Composer 和 `composer.json`。参见 [ESM packages](/migration-guide#esm-packages)。