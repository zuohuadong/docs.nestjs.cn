<!-- 此文件从 content/faq/batteries-included.md 自动生成，请勿直接修改此文件 -->
<!-- 生成时间: 2026-12-05T10:36:12.506Z -->
<!-- 源文件: content/faq/batteries-included.md -->
<!-- 源哈希: 86f48ceb7b64ac00084b24a1b1ff4f70 -->

### 开箱即用

Nest 是一个开箱即用的 Node.js 框架，提供了一套用于认证、数据访问、队列、邮件、文件存储、可观测性和 AI 的第一方包。与核心功能结合后，它涵盖了后端除了路由之外所需的一切，包括验证、配置、GraphQL、WebSocket、微服务、OpenAPI 和测试。本页面按需求列出这些包，并附有记录每个包的章节。

每个“电池”都是一个独立的包，因此项目只需安装其使用的部分，并且它们以相同的方式集成：导入一个 **Module**，注入 **Provider**，并在类上使用 **Decorator**。

#### 新项目เริ่มต้น 包含的内容

`nest new` 会生成一个包含 **Module**、**Dependency Injection**、HTTP 服务器、测试设置以及构建、运行和监听脚本的 TypeScript 项目。CLI 还设置了 [NestJS Observe](/observability/overview) 用于追踪和错误监控，以及用于编码代理的官方代理技能。参见 [First steps](/first-steps)。

这些都包含在核心功能中，无需额外包：

| 需求 | Nest 提供的功能 |
| --- | --- |
| 验证 **Request** 体、参数和查询 | [Validation pipes](/techniques/validation)，可使用 class-validator 类或 Zod、Valibot、ArkType 和其他标准 **Schema** 库 |
| 塑形和过滤 **Response** | [Serialization](/application/serialization) |
| 保护路由和处理错误 | [Guards](/overview/guards)、[interceptors](/overview/interceptors) 和 [exception filters](/overview/exception-filters) |
| 安全头、**CSRF** 保护和 **CORS** | [Security headers](/security/helmet)、[CSRF protection](/security/csrf) 和 [CORS](/security/cors)，适用于每个 HTTP **Adapter** |
| **Cookie** | [Cookies](/http/cookies)，适用于每个 HTTP **Adapter** |
| **文件上传** | [File upload and streaming](/techniques/file-upload)，带有类型和大小验证器。在 Fastify 上，也需要安装 `@fastify/multipart` |
| 流式传输 **Response** 和服务端推送事件 | [Streaming responses](/http/streaming-responses) 和 [Server-Sent Events](/http/server-sent-events) |
| **版本控制** API | [Versioning](/http/versioning) |
| 日志记录 | [Logger](/application/logger) |
| **Lifecycle Hook** 和优雅关闭 | [Lifecycle events](/fundamentals/lifecycle-events) |
| 运行在正在运行应用程序中的交互式控制台 | [REPL](/recipes/repl) |
| 在 Express、Fastify 或 `node:http` 上运行 | [HTTP adapters](/techniques/performance) |

#### 按需求划分的第一方包

以下包由 Nest 核心团队维护。使用 npm 安装项目所需的包。

**安全**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 使用密码、**Session**、访问和刷新令牌、双因素认证、魔术链接、OpenID Connect 和 API 密钥进行登录 | `@nestjs/authentication` | [Authentication](/security/authentication) |
| 在策略中检查权限 | `@nestjs/authorization` | [Authorization](/security/authorization) |
| **速率限制** | `@nestjs/throttler` | [Rate limiting](/security/rate-limiting) |
| 签名和验证 JWT | `@nestjs/jwt` | [Passport (auth)](/recipes/passport) |

**数据**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 使用 Drizzle ORM 的 SQL | `@nestjs/drizzle` | [Drizzle](https://docs.nestjs.com/data/drizzle) |
| 使用 TypeORM 的 SQL | `@nestjs/typeorm` | [TypeORM](/recipes/sql-typeorm) |
| 使用 Sequelize 的 SQL | `@nestjs/sequelize` | [Sequelize](/data/sequelize) |
| 使用 Mongoose 的 MongoDB | `@nestjs/mongoose` | [MongoDB](/techniques/mongo) |
| 缓存 | `@nestjs/cache-manager` | [Caching](/data/caching) |

**应用服务**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 配置和 **Environment Variable** | `@nestjs/config` | [Configuration](/application/configuration) |
| 后台 **Job** | `@nestjs/bullmq` | [Queues](/techniques/queues) |
| **Cron Job**、间隔和超时 | `@nestjs/schedule` | [Task scheduling](/techniques/task-scheduling) |
| 进程内事件 | `@nestjs/event-emitter` | [Events](/application/events) |
| 调用其他 HTTP API | `@nestjs/http-client` | [HTTP client](/application/http-client) |
| 从模板、通过 SMTP 或邮件 API 发送邮件 | `@nestjs/mail` | [Mail](/application/mail) |
| 本地文件夹、S3 或 S3 兼容存储中的文件，带有签名 URL | `@nestjs/storage` | [File storage](/application/file-storage) |
| 翻译 | `@nestjs/i18n` | [Internationalization](/application/i18n) |
| 静态文件 | `@nestjs/serve-static` | [Serve static](/recipes/serve-static) |
| 将命令、**Query** 和事件分开 | `@nestjs/cqrs` | [CQRS](/recipes/cqrs) |

**可靠性**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 重试、超时和熔断器 | `@nestjs/resilience` | [Resilience](/reliability/resilience) |
| 安全可重复的 **Request** | `@nestjs/idempotency` | [Idempotency keys](/reliability/idempotency) |
| 与数据在同一事务中发送的消息 | `@nestjs/outbox` | [Transactional outbox](/reliability/outbox) |
| 存活于重启的长时间运行进程 | `@nestjs/workflows` | [Durable workflows](/reliability/workflows) |
| 一次只执行一项工作的实例 | `@nestjs/locks` | [Distributed locks](/reliability/locks) |
| Webhook：发送时签名和重试，接收时验证 | `@nestjs/webhooks` | [Webhooks](/http/webhooks) |
| **健康检查** | `@nestjs/terminus` | [Health checks](/recipes/terminus) |

**API 和传输**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| OpenAPI 文档和 Swagger UI | `@nestjs/swagger` | [OpenAPI](/openapi/introduction) |
| GraphQL，使用 Apollo 或 Mercurius | `@nestjs/graphql` | [GraphQL](/graphql/quick-start) |
| WebSocket，使用 Socket.IO 或 `ws` | `@nestjs/websockets` | [Gateways](/websockets/gateways) |
| Redis、MQTT、NATS、RabbitMQ、Kafka 和 gRPC 传输器 | `@nestjs/microservices` | [Microservices](/microservices/basics) |
| 用于 AI 助手的 MCP 服务器 | `@nestjs/mcp` | [MCP](/mcp/overview) |

**AI**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 语言模型、将 **Provider** 作为工具调用的代理和嵌入 | `@nestjs/ai` | [AI](/ai/overview) |

**可观测性和操作**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 追踪、错误监控和日志，使用 NestJS Observe | `@nestjs/observe` | [Observability](/observability/overview) |
| **Module**、**Provider** 和路由的实时图表 | `@nestjs/devtools-integration` | [Devtools](/devtools/overview) |
| 使用 Mau 部署到 AWS | `@nestjs/mau` | [Deployment](/deployment) |

**工具**

| 需求 | 包 | 章节 |
| --- | --- | --- |
| 生成项目、**Module**、资源和 **Library** | `@nestjs/cli` | [CLI](/cli/overview) |
| 替换 **Provider** 的单元测试和端到端测试 | `@nestjs/testing` | [Testing](/fundamentals/testing) |

#### 与您已使用的技术集成

这些“电池”可以集成到您的团队已运行的服务和库中：

- **您的数据库。** 第一方包集成了 Drizzle、TypeORM、Sequelize 和 Mongoose，而 [Prisma](/recipes/prisma) 和 [MikroORM](/data/mikroorm) 也有自己的集成，因此您可以使用团队熟悉的 ORM。[Data](/data/overview) 对比了它们。
- **您的基础设施。** 后台 **Job** 在 Redis 上运行，通过 BullMQ。邮件通过 SMTP 或邮件提供商的 API 发送，文件存储在本地文件夹或 S3 或 R2 等存储桶中。
- **任何模型 **Provider**。** `@nestjs/ai` 基于 AI SDK 构建，因此它与您使用的模型的 **Provider** 包（例如 `@ai-sdk/anthropic` 或 `@ai-sdk/openai`）协同工作。
- **您的前端。** Nest 为 Web 和移动应用构建后端。它使用 [Model-View-Controller](/http/mvc) 渲染服务端页面，而像 [Next.js](/recipes/nextjs) 这样的独立前端可以与 API 共享类型。

#### 常见问题

##### 什么是“开箱即用”？

一个“开箱即用”的框架除了路由外，还提供了大多数应用所需的组件：登录、权限、数据访问、配置、后台 **Job**、邮件和测试，这些组件由一个团队维护并设计为协同工作。像 Express 这样的最小化框架将这些选择都留给了您。Nest 采用了“开箱即用”的方法，但将每个组件都作为一个可选的包。

##### NestJS 是“开箱即用”的吗？

是的。除了核心中的路由、**验证**和 **依赖注入** 之外，Nest 团队维护了本页面上列出的包，涵盖了从 **认证** 和 **队列** 到 Webhook、工作流、GraphQL、WebSocket、邮件和翻译。Nest 使用 TypeScript 编写，并且每个包都有类型定义，因此它也是一个“开箱即用”的 TypeScript 框架。

##### Nest 有 ORM 吗？

Nest 提供了四个第一方包：[Drizzle](https://docs.nestjs.com/data/drizzle)、[TypeORM](/recipes/sql-typeorm) 和 [Sequelize](/data/sequelize) 用于 SQL 数据库，以及 [Mongoose](/techniques/mongo) 用于 MongoDB。每个包都会注册数据库连接，然后您将 ORM 的模型或 **仓储** 作为 **提供者** 进行注入。大多数 [tutorials](/tutorials/overview) 使用 Drizzle，而 [Data](/data/overview) 进行了比较。

##### Nest 内置了 **认证** 吗？

是的：[`@nestjs/authentication`](/security/authentication) 支持使用密码、**会话**、访问令牌和刷新令牌进行用户登录、双因素 **认证**、魔术链接、Google 等 OpenID Connect **提供者** 以及 API 密钥，无需配置 Passport 策略。[`@nestjs/authorization`](/security/authorization) 在策略中检查权限。

##### Nest 是全栈框架吗？

Nest 是一个后端框架。它可以使用 [Model-View-Controller](/http/mvc) 渲染服务端页面，但大多数应用会将其与独立的**前端**（如 [Next.js](/recipes/nextjs)、移动应用或两者兼有）配对。

##### 如何添加一个组件？

使用 npm 安装其包，并在您的 `AppModule` 中导入其 **模块**，如每个章节所示。[First steps](/first-steps) 创建项目，而 [tutorials](/tutorials/overview) 则按章节逐步添加应用所需的包。

#### 组合使用示例

每个 [tutorial](/tutorials/overview) 都从一个空项目构建一个完整的应用，大多数应用会组合使用其中几个包，例如 [multi-tenant SaaS backend](/tutorials/multi-tenant-saas) 和 [e-commerce backend](/tutorials/ecommerce-backend)。每个教程都有一个匹配的 GitHub 示例仓库。

要将 Nest 与最小化框架进行比较，请参阅 [Nest vs Fastify, Express and Hono](/faq/nest-vs-fastify-express-hono)。如果您来自其他“开箱即用”框架，[Laravel](/migrating/laravel)、[Django](/migrating/django)、[Spring Boot](/migrating/spring-boot) 和 [ASP.NET Core](/migrating/aspnet-core) 的指南将这些概念映射到 Nest。