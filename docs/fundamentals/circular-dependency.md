<!-- 此文件从 content/fundamentals/circular-dependency.md 自动生成，请勿直接修改此文件 -->
<!-- 生成时间: 2026-12-18T07:58:12.295Z -->
<!-- 源文件: content/fundamentals/circular-dependency.md -->
<!-- 源哈希: 4db822e673f1aefa65df7480e9545d72 -->

### 循环依赖

当两个类相互依赖时，就会发生循环依赖。例如，类 A 需要类 B，而类 B 也需要类 A。在 Nest 中，循环依赖可能发生在模块之间以及提供者之间。

尽可能避免循环依赖，但并非总能做到。在这种情况下，Nest 允许你通过两种方式解决提供者之间的循环依赖：使用**前向引用**，或者使用 **ModuleRef** 类从依赖注入容器中检索提供者实例。本章描述了这两种技术，以及如何解决模块之间的循环依赖。

> warning **警告** 使用“桶文件”（`index.ts` 文件）来分组导入也会导致循环依赖。避免为模块和提供者类使用桶文件。特别是，不要使用桶文件导入与桶文件在同一目录中的文件，即 `cats/cats.controller` 不应导入 `cats` 以导入 `cats/cats.service` 文件。更多详情请参阅 [this GitHub issue on barrel files and circular dependencies](https://github.com/nestjs/nest/issues/1181#issuecomment-430197191)。

#### 前向引用

使用 `forwardRef()` 实用函数创建的**前向引用**允许 Nest 引用尚未定义的类。例如，如果 `CatsService` 和 `CommonService` 相互依赖，关系的两侧都可以使用 `@Inject()` 和 `forwardRef()` 实用函数来解决循环依赖。否则，Nest 不会实例化它们，因为并非所有必要的元数据都可用。这是一个示例：

```typescript title="cats.service.ts"
@Injectable()
export class CatsService {
  constructor(
    @Inject(forwardRef(() => CommonService))
    private commonService: CommonService,
  ) {}
}

```

> info **提示** `forwardRef()` 函数是从 `@nestjs/common` 包导入的。

这涵盖了关系的一侧。现在对 `CommonService` 做同样的操作：

```typescript title="common.service.ts"
@Injectable()
export class CommonService {
  constructor(
    @Inject(forwardRef(() => CatsService))
    private catsService: CatsService,
  ) {}
}

```

> warning **警告** 实例化顺序是不确定的。请确保你的代码不依赖于哪个构造函数先被调用。依赖于具有 `Scope.REQUEST` 的提供者的循环依赖可能导致未定义的依赖。有关更多信息，请参阅 [this GitHub issue on request-scoped circular dependencies](https://github.com/nestjs/nest/issues/5778)。

> warning **警告** 具有 `forwardRef()` 构造函数依赖的类不会作为其构造函数运行时的对象被注入。Nest 会注入一个在构造函数运行前创建的占位符，并将构造函数设置的属性复制到该占位符上。因此，该类无法使用 `#private` 字段，并且在构造函数中捕获的 `this`（例如，在事件监听器或定时器中）引用的是应用程序其余部分永远不会接收到的对象。即使 `forwardRef()` 仅用于规避导入顺序，这也适用。循环依赖具有这样的怪癖，并且总的来说是一种不良实践，因此应重构代码以消除循环。

> warning **警告** 对于请求作用域和 [durable](/fundamentals/provider-scopes#持久提供者) 提供者，不要在注入它的类的构造函数中读取具有 `forwardRef()` 依赖的类。它的构造函数可能尚未运行，因此从中复制的值可能是 `undefined`，而持久提供者会为后续请求保留该副本。请在需要时读取该值。

#### ModuleRef 类替代方案

替代 `forwardRef()` 的方法是重构代码，并使用 `ModuleRef` 类在（否则）循环关系的某一侧检索提供者。在 [module reference](/fundamentals/module-reference) 章中了解有关 `ModuleRef` 实用类的更多信息。

#### 模块前向引用

要解决模块之间的循环依赖，请在模块关联的两侧使用相同的 `forwardRef()` 实用函数。例如：

```typescript title="common.module.ts"
@Module({
  imports: [forwardRef(() => CatsModule)],
})
export class CommonModule {}

```

这涵盖了关系的一侧。现在对 `CatsModule` 做同样的操作：

```typescript title="cats.module.ts"
@Module({
  imports: [forwardRef(() => CommonModule)],
})
export class CatsModule {}

```