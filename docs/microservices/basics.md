<!-- 此文件从 content/microservices/basics.md 自动生成，请勿直接修改此文件 -->
<!-- 生成时间: 2026-12-18T08:02:12.282Z -->
<!-- 源文件: content/microservices/basics.md -->
<!-- 源哈希: da1e067fc98c646842bc41b6d2014f05 -->

### 概述

除了传统的（有时称为单体）应用程序架构外，Nest 原生支持微服务架构风格的开发。文档其他部分讨论的大多数概念，例如依赖注入、装饰器、异常过滤器、管道、守卫和拦截器，同样适用于微服务。在可能的情况下，Nest 抽象了实现细节，使得相同的组件可以在基于 HTTP 的平台、WebSocket 和微服务之间运行。本节涵盖了 Nest 中特定于微服务的方面。

在 Nest 中，微服务本质上是使用不同于 HTTP 的**传输器**层面的应用程序。

> info **提示** 对于通过 RabbitMQ 通信的两个完整服务，涉及事件、请求-响应、重试、死信队列以及可存活于崩溃中的消息，请参阅 [Build microservices in Node.js with RabbitMQ](/tutorials/microservices-rabbitmq)。

<figure><img class="illustrative-image" src="/assets/Microservices_1.png" /></figure>

Nest 支持几种内置的传输器层实现，称为**传输器**，它们负责在不同的微服务实例之间传输消息。大多数传输器原生支持**请求-响应**和**事件模式**两种消息风格。Nest 在两种风格背后都提供了一个规范的接口来抽象每个传输器的实现细节。这允许您在不更改应用程序代码的情况下，从一个传输器层切换到另一个（例如，利用特定传输器的可靠性或性能特性）。

#### 安装

要开始构建微服务，首先安装所需的包：

```bash
$ npm i --save @nestjs/microservices

```

#### 入门

要实例化一个微服务，请使用 `NestFactory` 类的 `createMicroservice()` 方法：

```typescript title="main.ts"
import { NestFactory } from '@nestjs/core';
import { Transport, MicroserviceOptions } from '@nestjs/microservices';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.createMicroservice<MicroserviceOptions>(
    AppModule,
    {
      transport: Transport.TCP,
    },
  );
  await app.listen();
}
await bootstrap();

```

> info **提示** 微服务默认使用 **TCP** 传输器层。

`createMicroservice()` 方法的第二个参数是一个具有两个成员的 `options` 对象：

<table>
  <tr>
    <td><code>transport</code></td>
    <td>指定传输器（例如，<code>Transport.NATS</code>）</td>
  </tr>
  <tr>
    <td><code>options</code></td>
    <td>一个特定于传输器的选项对象，用于确定传输器行为</td>
  </tr>
</table>
<p>
  <code>options</code> 对象是特定于所选传输器的。<strong>TCP</strong> 传输器暴露了下面描述的属性。对于其他传输器（例如 Redis 或 MQTT），请参阅相关章节了解可用选项的描述。
</p>
<table>
  <tr>
    <td><code>host</code></td>
    <td>连接主机名（默认：<code>'localhost'</code>）。从 NestJS v12.5 开始，空值（<code>undefined</code>、<code>null</code> 或 <code>''</code>）也表示 <code>'localhost'</code>，因此其他主机连接的服务器（例如在容器中运行的服务器）必须设置 <code>'0.0.0.0'</code> 或 <code>'::'</code></td>
  </tr>
  <tr>
    <td><code>port</code></td>
    <td>连接端口（默认：<code>3000</code>）</td>
  </tr>
  <tr>
    <td><code>retryAttempts</code></td>
    <td>服务器在意外关闭后再次尝试监听的次数（默认：<code>0</code>）</td>
  </tr>
  <tr>
    <td><code>retryDelay</code></td>
    <td>这些尝试之间的延迟（毫秒）（默认：<code>0</code>）</td>
  </tr>
  <tr>
    <td><code>serializer</code></td>
    <td>用于传出消息的自定义 <a href="https://github.com/nestjs/nest/blob/master/packages/microservices/interfaces/serializer.interface.ts" target="_blank">serializer</a></td>
  </tr>
  <tr>
    <td><code>deserializer</code></td>
    <td>用于接收消息的自定义 <a href="https://github.com/nestjs/nest/blob/master/packages/microservices/interfaces/deserializer.interface.ts" target="_blank">deserializer</a></td>
  </tr>
  <tr>
    <td><code>socketClass</code></td>
    <td>一个扩展了 <code>TcpSocket</code> 的自定义 Socket（默认：<code>JsonSocket</code>）</td>
  </tr>
  <tr>
    <td><code>tlsOptions</code></td>
    <td>配置 TLS 协议的选项（参见 <a href="/microservices/basics#tls-support">TLS 支持</a>）</td>
  </tr>
  <tr>
    <td><code>maxBufferSize</code></td>
    <td>单个数据包的最大长度（字符数）（默认：<code>16 * 1024 * 1024</code>）。声明长度大于此的数据包在任何数据被缓冲之前即被拒绝，连接将被断开。从 NestJS v12.5 开始，此限制应用于每个数据包，其默认值已从 <code>128 * 1024 * 1024</code> 降低。客户端对其接收的回复应用其自身的 <code>maxBufferSize</code>。从 NestJS v12.7 开始，此限制也应用于发送的数据包：更长的包将导致其自身的请求、回复或事件失败，因此应在两端提高限制</td>
  </tr>
  <tr>
    <td><code>incompleteMessageTimeout</code></td>
    <td>在数据包中间，对等方可以保持静默的最长时间（毫秒），否则连接将被断开。设置为 <code>0</code> 可禁用（默认：<code>30000</code>）</td>
  </tr>
  <tr>
    <td><code>messageReceiveTimeout</code></td>
    <td>对等方从第一个字符到最后一个字符发送单个数据包的最长时间（毫秒），否则连接将被断开。与 <code>incompleteMessageTimeout</code> 不同，后续读取不会延长此时间。设置为 <code>0</code> 可禁用（默认：<code>300000</code>）</td>
  </tr>
  <tr>
    <td><code>maxSendBufferSize</code></td>
    <td>在连接断开之前，可能排队等待读取的对等方响应字节的最大数量。设置为 <code>0</code> 可禁用（默认：128MB）</td>
  </tr>
  <tr>
    <td><code>drainTimeout</code></td>
    <td>为对等方排队的响应在没有被写入出之前可以持续的最长时间（毫秒），否则连接将被断开。设置为 <code>0</code> 可禁用（默认：<code>30000</code>）</td>
  </tr>
  <tr>
    <td><code>maxConcurrentMessages</code></td>
    <td>单个对等方可以同时处理的消息数量。一个消息在它的处理器和返回的流稳定之前都会被计数。后续消息等待，一旦等待的消息超过 <code>maxBufferSize</code> 个字符，则暂停从对等方读取。如果消息正在等待，并且没有一个待处理的消息在 <code>drainTimeout</code> 内稳定，则连接将被断开。设置为 <code>0</code> 可禁用（默认：<code>1000</code>）</td>
  </tr>
  <tr>
    <td><code>gracefulShutdown</code></td>
    <td>启用优雅关闭。启用时，关闭服务器会保持正在处理请求或事件的连接保持打开状态，直到它们完成，并且不再接收来自它们的任何消息。其他连接会立即关闭（默认：<code>false</code>）</td>
  </tr>
  <tr>
    <td><code>gracePeriod</code></td>
    <td>当启用 <code>gracefulShutdown</code> 时，在每个连接关闭之前的最长时间（毫秒）（默认：<code>10000</code>）</td>
  </tr>
</table>

非数字的 `maxBufferSize`、`incompleteMessageTimeout`、`messageReceiveTimeout`、`maxSendBufferSize`、`drainTimeout` 或 `maxConcurrentMessages`（例如 `NaN` 由未设置的环境变量产生的）将使用其默认值。

> info **提示** 从响应中取消订阅不会在服务器上终止其流，服务器会继续将其计入 `maxConcurrentMessages`。如果许多调用者共享一个模式的客户端，而该流永不结束，请提高限制或为该模式提供自己的客户端。

#### 消息和事件模式

微服务通过**模式**来识别消息和事件。模式是一个纯值，例如字面量对象或字符串。模式会自动被序列化并通过网络发送，连同消息的数据部分。这样，消息发送者和消费者就可以协调哪些请求被哪些处理器消费。

Nest 通过键和值将对象模式匹配到其处理器，限制如下：最多 5 级嵌套，每个对象（或数组项）最多 20 个键，键长度最多 256 个字符，字符串值长度最多 4096 个字符，整个模式中最多 100 个键。超出这些限制的部分，或整个模式超过 100 个键的部分，在匹配前会被替换为诸如 `[TOO_MANY_KEYS]` 这样的标记，因此请将处理器的模式限制在这些范围内。到达的 JSON 文本长度超过 1 MiB 的模式将被作为纯字符串匹配，而不会被解析。

#### 请求-响应

请求-响应消息风格在需要在服务之间**交换**消息时非常有用。它确保了服务确实接收到了消息，而无需您手动实现确认协议。然而，请求-响应并非总是最佳选择。例如，使用基于日志持久化的流媒体平台，如 [Kafka](https://docs.confluent.io/3.0.0/streams/) 或 [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream)，是针对不同挑战进行优化的，这些挑战更符合事件消息范式（有关更多详细信息，请参阅 [event-based messaging](/microservices/basics#event-based)）。

要启用请求-响应消息类型，Nest 会创建两个逻辑通道：一个用于数据传输，另一个用于等待传入的响应。对于某些底层传输器，如 [NATS](https://nats.io/)，这种双通道支持是开箱即用的。对于其他传输器，Nest 通过手动创建单独的通道来补偿，这可能会引入一些开销。如果您不需要请求-响应消息风格，请考虑使用基于事件的方法。

要基于请求-响应范式创建消息处理器，请使用从 `@nestjs/microservices` 包导入的 `@MessagePattern()` **装饰器**。仅在 [controller](/overview/controllers) 类中使用此装饰器，因为它们是应用程序的入口点。Nest 运行时会忽略它在提供者中的使用。

```typescript title="math.controller.ts"
import { Controller } from '@nestjs/common';
import { MessagePattern } from '@nestjs/microservices';

@Controller()
export class MathController {
  @MessagePattern({ cmd: 'sum' })
  accumulate(data: number[]): number {
    return (data || []).reduce((a, b) => a + b);
  }
}

```

在上述代码中，`accumulate()` **消息处理器** 监听匹配 `{ cmd: 'sum' }` 消息模式的消息。消息处理器接收一个参数，即从客户端传递的 `data`。在这种情况下，数据是一个需要累加的数字数组。

#### 异步响应

消息处理器可以同步或**异步**响应，因此支持 `async` 方法。

```typescript
@MessagePattern({ cmd: 'sum' })
async accumulate(data: number[]): Promise<number> {
  return (data || []).reduce((a, b) => a + b);
}

```

消息处理器还可以返回一个 `Observable`，在这种情况下，结果值会持续发出直到流完成。

```typescript
@MessagePattern({ cmd: 'sum' })
accumulate(data: number[]): Observable<number> {
  return from([1, 2, 3]);
}

```

在上面的示例中，消息处理器**响应了三次**，对应数组中的每个项。

#### 基于事件

虽然请求-响应方法适用于服务间交换消息，但它不太适合基于事件的消息传递，在这种模式下，您希望发布**事件**而无需等待响应。在这种情况下，维护请求-响应的两个通道的开销是不必要的。

例如，如果您想通知另一个服务系统中的特定条件已经发生，请使用基于事件的消息风格。

要创建事件处理器，请使用从 `@nestjs/microservices` 包导入的 `@EventPattern()` **装饰器**。

```typescript
@EventPattern('user_created')
async handleUserCreated(data: Record<string, unknown>) {
  // business logic
}

```

> info **提示** 您可以为**单个**事件模式注册多个事件处理器，Nest 会并行触发所有这些处理器。

`handleUserCreated()` **事件处理器** 监听 `'user_created'` 事件。事件处理器接收一个参数，即从客户端传递的 `data`（在这种情况下，通过网络发送的事件负载）。

<app-banner-enterprise></app-banner-enterprise>

#### 附加请求详情

在更高级的场景中，您可能需要有关传入请求的附加详细信息。例如，在使用带有通配符订阅的 NATS 时，您可能希望检索生产者发送消息的原始主题。同样，在使用 Kafka 时，您可能需要访问消息头。为此，请使用下面显示的内置**装饰器**：

```typescript
@MessagePattern('time.us.*')
getDate(@Payload() data: number[], @Ctx() context: NatsContext) {
  console.log(`Subject: ${context.getSubject()}`); // e.g. "time.us.east"
  return new Date().toLocaleTimeString(...);
}

```

> info **提示** `@Payload()`、`@Ctx()` 和 `NatsContext` 从 `@nestjs/microservices` 导入。

> info **提示** 您还可以向 `@Payload()` **装饰器** 传递一个属性键，以从传入的负载对象中提取特定属性，例如 `@Payload('id')`。要根据**模式**验证负载，请参阅 [microservice pipes](/microservices/pipes)。

#### 客户端（生产者类）

客户端 Nest 应用程序可以使用 `ClientProxy` 类与 Nest 微服务交换消息或发布事件。该类提供了与远程微服务通信的多个方法，例如 `send()`（用于请求-响应消息）和 `emit()`（用于事件驱动消息）。您可以通过以下方式获取此类的实例。

一种方法是导入 `ClientsModule`，它暴露了静态 `register()` 方法。此方法接受一个表示微服务**传输器**的对象的数组。每个对象必须包含一个 `name` 属性，并且可以包含一个 `transport` 属性（如果省略，Nest 使用 `Transport.TCP`）和一个 `options` 属性。

`name` 属性充当一个**注入令牌**，您可以使用它在任何需要的地方注入 `ClientProxy` 的实例。其值可以是任何字符串或 JavaScript 符号，如 [non-class-based provider tokens](/fundamentals/dependency-injection#非基于类的提供者令牌) 所述。

`options` 属性是一个具有我们在 `createMicroservice()` 方法中看到的相同属性的对象。

```typescript
@Module({
  imports: [
    ClientsModule.register([
      { name: 'MATH_SERVICE', transport: Transport.TCP },
    ]),
  ],
})

```

或者，如果需要在设置期间提供配置或执行其他异步过程，请使用 `registerAsync()` 方法。

```typescript
@Module({
  imports: [
    ClientsModule.registerAsync([
      {
        imports: [ConfigModule],
        name: 'MATH_SERVICE',
        useFactory: async (configService: ConfigService) => ({
          transport: Transport.TCP,
          options: {
            host: configService.get('HOST'),
            port: configService.get('PORT'),
          },
        }),
        inject: [ConfigService],
      },
    ]),
  ],
})

```

导入**模块**后，使用 `@Inject()` **装饰器**注入为 `'MATH_SERVICE'` **传输器**配置的 `ClientProxy` 实例。

```typescript
constructor(
  @Inject('MATH_SERVICE') private client: ClientProxy,
) {}

```

> info **提示** `ClientsModule` 和 `ClientProxy` 类是从 `@nestjs/microservices` 包导入的。

有时，您可能需要从另一个服务（例如 `ConfigService`）获取**传输器**配置，而不是在客户端应用程序中硬编码。为此，请使用 [custom provider](/fundamentals/dependency-injection) 注册一个，该注册使用 `ClientProxyFactory` 类。此类提供一个静态 `create()` 方法，接受一个**传输器**选项对象并返回一个定制的 `ClientProxy` 实例。

```typescript
@Module({
  providers: [
    {
      provide: 'MATH_SERVICE',
      useFactory: (configService: ConfigService) => {
        const mathSvcOptions = configService.getMathSvcOptions();
        return ClientProxyFactory.create(mathSvcOptions);
      },
      inject: [ConfigService],
    }
  ]
  ...
})

```

> info **提示** `ClientProxyFactory` 类是从 `@nestjs/microservices` 包导入的。

另一种选择是使用 `@Client()` 属性**装饰器**。

```typescript
@Client({ transport: Transport.TCP })
client: ClientProxy;

```

> info **提示** `@Client()` **装饰器**是从 `@nestjs/microservices` 包导入的。

`@Client()` **装饰器**不是首选技术，因为这样创建的客户端更难测试也更难共享。

`ClientProxy` 是**延迟**的。它不会立即建立连接。相反，在第一次微服务调用之前建立连接，并为后续每次调用重用该连接。如果您想延迟应用程序启动过程直到建立连接，请在 `onApplicationBootstrap()` **生命周期钩子**内使用 `ClientProxy` 对象的 `connect()` 方法手动建立连接。

```typescript
async onApplicationBootstrap() {
  await this.client.connect();
}

```

如果无法创建连接，`connect()` 方法将以相应的错误对象拒绝。

#### 发送消息

`ClientProxy` 暴露了一个 `send()` 方法，该方法调用微服务并返回一个带有其响应的 `Observable`。

```typescript
accumulate(): Observable<number> {
  const pattern = { cmd: 'sum' };
  const payload = [1, 2, 3];
  return this.client.send<number>(pattern, payload);
}

```

`send()` 方法接受两个参数，`pattern` 和 `payload`。`pattern` 应匹配在 `@MessagePattern()` **装饰器**中定义的项。`payload` 是要传输到远程微服务的消息。此方法返回一个**冷 `Observable`**，这意味着在发送消息之前必须显式地订阅它。

#### 发布事件

要发送事件，请使用 `ClientProxy` 对象的 `emit()` 方法。此方法将事件发布到消息代理。

```typescript
async publish() {
  this.client.emit<number>('user_created', new UserCreatedEvent());
}

```

`emit()` 方法接受两个参数，`pattern` 和 `payload`。`pattern` 应匹配在 `@EventPattern()` **装饰器**中定义的项，而 `payload` 是要传输到远程微服务的事件数据。此方法返回一个**热 `Observable`**（与 `send()` 返回的冷 `Observable` 相反），这意味着代理会立即尝试投递事件，无论您是否订阅该 Observable。

<app-banner-observe></app-banner-observe>

#### 请求作用域

如果您来自不同的编程语言背景，可能会惊讶地发现，在 Nest 中，大多数事物在传入的请求之间是共享的。这包括数据库连接池、具有全局状态的单例 **服务** 等。Node.js 不遵循请求/响应多线程无状态模型，即每个请求由一个单独的线程处理。因此，使用单例实例对您的应用程序是**安全**的。

然而，在某些边缘情况下，可能需要处理程序的基于请求的生命周期，例如 GraphQL 应用程序中的每次请求缓存、请求跟踪或多租户。请在 [injection scopes](/fundamentals/provider-scopes) **模块**中了解如何控制 **作用域**。

请求作用域的处理器和 **提供者** 可以使用 `@Inject()` **装饰器**结合 `CONTEXT` **注入令牌**注入 `RequestContext`：

```typescript
import { Injectable, Scope, Inject } from '@nestjs/common';
import { CONTEXT, type RequestContext } from '@nestjs/microservices';

@Injectable({ scope: Scope.REQUEST })
export class CatsService {
  constructor(@Inject(CONTEXT) private ctx: RequestContext) {}
}

```

这提供了对 `RequestContext` 对象的访问，其形状如下：

```typescript
export interface RequestContext<TData = any, TContext extends BaseRpcContext = any> {
  pattern: string | Record<string, any>;
  data: TData;
  context?: TContext;
  getData(): TData;
  getPattern(): string | Record<string, any>;
  getContext(): TContext;
}

```

`data` 属性是消息 **生产者** 发送的消息负载。`pattern` 属性是用于识别传入消息处理器的模式。`context` 属性包含传输器特定的 **执行上下文** 对象（例如 `NatsContext`），即 `@Ctx()` **装饰器**注入的相同对象。

#### 实例状态更新

要获取连接和底层驱动实例状态的实时更新，请订阅 `status` 流。此流提供特定于所选驱动的状态更新。例如，对于 TCP 传输器（默认），`status` 流会发出 `connected` 和 `disconnected` 事件。

```typescript
this.client.status.subscribe((status: TcpStatus) => {
  console.log(status);
});

```

> info **提示** `TcpStatus` 类型是从 `@nestjs/microservices` 包导入的。

类似地，您可以订阅服务器的 `status` 流，以接收有关服务器状态的通知。

```typescript
const server = app.connectMicroservice<MicroserviceOptions>(...);
server.status.subscribe((status: TcpStatus) => {
  console.log(status);
});

```

#### 监听内部事件

在某些情况下，您可能希望监听微服务发出的内部事件。例如，您可以监听 `error` 事件，以便在发生错误时触发附加操作。为此，请使用 `on()` 方法：

```typescript
this.client.on('error', (err) => {
  console.error(err);
});

```

类似地，您可以监听服务器的内部事件：

```typescript
server.on<TcpEvents>('error', (err) => {
  console.error(err);
});

```

> info **提示** `TcpEvents` 类型是从 `@nestjs/microservices` 包导入的。

对于 TCP 传输器，从 NestJS v12.1.1 开始，使用客户端的 `on()` 方法注册的监听器会一直注册，直到您调用 `close()`，因此它们也会附加到客户端在连接关闭后下一次 `send()` 或 `emit()` 调用中打开的新套接字上。注册不会去重，因此请只注册每个监听器一次，而不是从其回调或每次重新连接后再次注册。

#### 底层驱动访问

对于更高级的用例，您可能需要访问底层驱动实例，例如手动关闭连接或使用特定于驱动的方法。然而，在大多数情况下，您**不应该**直接访问驱动。

为此，请使用 `unwrap()` 方法，它返回底层驱动实例。泛型类型参数指定了您期望的驱动实例类型。

```typescript
const netSocket = this.client.unwrap<Socket>();

```

在这里，`Socket` 是从 `net` **模块**导入的类型。

类似地，您可以访问服务器的底层驱动实例：

```typescript
const netServer = server.unwrap<Server>();

```

如果您只需要停止传输监听器（关闭其端口或连接），而不需要运行应用程序关闭 **生命周期钩子**，例如在 **混合应用程序** 中，请在微服务实例上调用 `getTransportServer()`：

```typescript
await server.getTransportServer().close();

```

`getTransportServer()` 返回 Nest 的传输服务器作为一个 `ITransportServer`（来自 `@nestjs/common`，暴露 `listen()` 和 `close()`），而不是由 `unwrap()` 返回的底层驱动。

#### 处理超时

在分布式系统中，微服务有时会宕机或不可用。为避免无限期等待，请使用 [RxJS](https://rxjs.dev) `timeout` **操作符** 为微服务调用应用超时。如果微服务在指定时间内没有响应，则会抛出错误，您可以捕获并适当处理该错误。

在 **管道** 内应用 `timeout` **操作符**：

```typescript
this.client
  .send<TResult, TInput>(pattern, data)
  .pipe(timeout(5000));

```

> info **提示** `timeout` **操作符**是从 `rxjs/operators` 包导入的。

如果微服务在 5 秒内没有响应，则会以 `TimeoutError` 错误抛出 `Observable`。

#### 随每条消息发送元数据

要将不属于负载的值（如关联 ID、租户、区域设置）附加到每个传出的请求和事件上，请在客户端注册一个钩子，使用 `setOnDispatchHook()`。该钩子在每个数据包发送到传输器之前接收它，并可以分配 `packet.metadata`，一个字符串值记录：

```typescript
client.setOnDispatchHook((packet) => {
  packet.metadata = { 'x-correlation-id': getCorrelationId() };
});

```

在钩子中不要替换 `pattern` 或 `data`。在接收端，使用传输上下文的 `getMetadata()` 读取值（`TcpContext`、`RedisContext`、`NatsContext`、`RmqContext`、`MqttContext` 或 `KafkaContext`）：

```typescript
@MessagePattern('orders.create')
create(@Payload() data: CreateOrderDto, @Ctx() context: NatsContext) {
  const correlationId = context.getMetadata()?.['x-correlation-id'];
}

```

TCP 和 Redis 将元数据包含在数据包内部。NATS、Kafka、RabbitMQ、MQTT 5 和 gRPC 将其作为消息头（gRPC：调用元数据）携带，名称由钩子指定，绝不放在负载中。设置在记录本身上的头部，例如使用 `NatsRecordBuilder`、`RmqRecordBuilder` 或 `MqttRecordBuilder`，会覆盖同名元数据条目。MQTT 3 没有头部通道，因此元数据不会通过它传输。

> info **提示** 在 NATS、Kafka 和 RabbitMQ 上，`getMetadata()` 仅返回具有单个字符串值的头部；在 MQTT 上仅返回具有单个值的用户属性。使用 `getHeaders()` (NATS)、`getMessage()` (Kafka, RabbitMQ) 或 `getPacket()` (MQTT) 读取其他值。

#### 跨服务跟踪请求

超时告诉您调用未及时返回。但它没有告诉您时间花在了*哪里*，在一个由五个服务通过 TCP、NATS 和 Kafka 通信的系统中，这就是关键问题。一个需要 3 秒的网关请求可能在没人怀疑的下游服务中花费了 2.9 秒，而每个服务的日志都显示一切正常。

通常的修复方法是手动通过每个传输器传播关联 ID，然后事后将时间线重新拼接起来。[NestJS Observe](https://www.observe.nestjs.com/ 'NestJS Observe') 为您完成了这种拼接。使用 `@nestjs/observe` SDK 记录每个服务，并在传输器已有的任何通道（Kafka 头部、NATS 头部或 TCP 负载字段）上转发跟踪 ID，仪表板将重新组装一个跨所有参与服务的瀑布图：

<figure><img src="https://www.observe.nestjs.com/docs/telemetry/service-flow.webp" alt="Trace correlation across services" /></figure>

从那时起，超时就不再是谜团了。您可以看到网关的 `send()` 等待、消费者拾取消息（以及消息在此之前等待了多长时间）、处理程序内部运行时间过长的查询，以及它最终抛出的错误及其源行，所有这些都在一个时钟上显示。消息和事件处理程序会自动记录，因此 `@MessagePattern()` 和 `@EventPattern()` 处理程序显示为操作，无需手动设置跨度。

转发跟踪 ID 是唯一需要应用代码的部分，因为只有您知道您的传输器释放了哪个通道。有关每个传输器的模式，请参阅 [Distributed tracing](/observability/distributed-tracing)，有关设置，请参阅 [Observability](/observability/overview) 章节。

#### TLS 支持

在私有网络外部通信时，请加密流量。TCP 传输器内置了基于 Node.js [TLS](https://nodejs.org/api/tls.html) 模块的 TLS 支持，允许您加密微服务与其客户端之间的通信。

要为 TCP 服务器启用 TLS，您需要 PEM 格式的私钥和证书。使用 `tlsOptions` 属性将它们添加到服务器的选项中：

```typescript
import * as fs from 'node:fs';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';

async function bootstrap() {
  const key = fs.readFileSync('<pathToKeyFile>', 'utf8').toString();
  const cert = fs.readFileSync('<pathToCertFile>', 'utf8').toString();

  const app = await NestFactory.createMicroservice<MicroserviceOptions>(
    AppModule,
    {
      transport: Transport.TCP,
      options: {
        tlsOptions: {
          key,
          cert,
        },
      },
    },
  );

  await app.listen();
}
await bootstrap();

```

为了让客户端通过 TLS 安全通信，还需要定义 `tlsOptions` 对象，这次使用 CA 证书，即签署服务器证书的授权的证书。这确保了客户端信任服务器的证书并可以建立安全连接。

```typescript
import * as fs from 'node:fs';
import { Module } from '@nestjs/common';
import { ClientsModule, Transport } from '@nestjs/microservices';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'MATH_SERVICE',
        transport: Transport.TCP,
        options: {
          tlsOptions: {
            ca: [fs.readFileSync('<pathToCaFile>', 'utf-8').toString()],
          },
        },
      },
    ]),
  ],
})
export class AppModule {}

```

`ca` 属性接受一个数组，因此如果您的设置涉及多个受信任的授权，您可以列出多个 CA。

设置完成后，像往常一样使用 `@Inject()` 装饰器注入 `ClientProxy`。然后，您的微服务之间的通信将被加密，由 Node.js 的 TLS 模块处理加密细节。

有关更多信息，请参阅 Node.js [TLS documentation](https://nodejs.org/api/tls.html)。

#### 动态配置

微服务的传输器选项在任何提供者（例如来自 `@nestjs/config` 包的 `ConfigService`）可以被注入之前传递给 `createMicroservice()`。要使用注入的提供者配置微服务，请传递 `AsyncMicroserviceOptions`：Nest 解析 `inject` 中列出的提供者，并将它们传递给 `useFactory` 函数，该函数返回传输器选项。

```typescript
import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';
import { AsyncMicroserviceOptions, Transport } from '@nestjs/microservices';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.createMicroservice<AsyncMicroserviceOptions>(
    AppModule,
    {
      useFactory: (configService: ConfigService) => ({
        transport: Transport.TCP,
        options: {
          host: configService.get<string>('HOST'),
          port: configService.get<number>('PORT'),
        },
      }),
      inject: [ConfigService],
    },
  );

  await app.listen();
}
await bootstrap();

```

#### 与非 Nest 服务器通信

大多数微服务设置会与至少一个不了解 Nest 的系统通信：一个已在生产环境中的网关、一个用其他语言编写的工作进程、一个其他服务也消费的队列。通过 TCP 和 Redis 传输器传输的数据包具有固定形状，因此该系统可以在不使用 `@nestjs/microservices` 包的情况下调用处理程序并响应客户端。

一个请求有三个字段。`pattern` 选择处理程序（通过 Redis 时，通道负责，如下所述），`data` 是处理程序接收到的内容，而 `id` 将回复与请求关联起来。`id` 是一个数字或最多 256 个字符的字符串：带有任何其他 `id` 的请求不会收到回复，服务器会记录错误。

```json
{ "pattern": "sum", "data": [1, 2], "id": "b7e1c0" }

```

回复会重复 `id`，并携带一个 `response` 或一个 `err`。成功的回复还会设置 `isDisposed`，这告诉 Nest 客户端请求已完成：

```json
{ "id": "b7e1c0", "response": 3, "isDisposed": true }

```

如果没有 `isDisposed`，值仍然到达调用者，但 `send()` 永远不会完成：`lastValueFrom()` 和任何等待 Observable 关闭的都将挂起。当处理程序返回一个流时，Nest 服务器会为它发出的每个值发送一个回复，并在最后一个值发送后或流在发送完最后一个值后完成时，在一个没有 `response` 的回复中设置 `isDisposed`。

失败的请求会收到一个 `err`，无论 `isDisposed` 是否设置，都会结束请求：

```json
{ "id": "b7e1c0", "err": { "message": "Division by zero", "status": "error" } }

```

如果回复中省略了任何其他字段。Nest 客户端会接收一个包含其未期望字段的数据包，如果该数据包不是 Nest 响应，则整个数据包成为响应。

没有 `id` 的数据包被作为事件分派：处理程序运行，但没有数据返回。这就是 `emit()` 发送的形状：

```json
{ "pattern": "user_created", "data": { "id": 42 } }

```

到达的响应带有不同的 `id` 或没有 `id`，不匹配任何请求，调用者会继续等待。`send()` 没有默认超时：除非调用者通过 `timeout()` 运算符（参见 [Handling timeouts](/microservices/basics#handling-timeouts)）处理它，否则它会等待连接关闭，然后以 `Connection closed` 错误失败。`pattern` 也可以是对象而不是字符串，Nest 会根据其键和值进行匹配，限制如 [message and event patterns](/microservices/basics#message-and-event-patterns) 所列。在 TCP 上，Nest 客户端将此类模式作为请求中的对象发送，但作为字符串发送其路由，在事件中，其中 `{ cmd: 'sum' }` 作为 `{"cmd":"sum"}` 到达。不使用 Nest 的服务器应接受这两种形式。

TCP 传输器不会将任何数据包作为纯 JSON 写入。`JsonSocket`，服务器和客户端共享的套接字，首先放置 JSON 文本的长度，然后是 `#`，最后是文本本身：

```typescript
import { connect } from 'node:net';

const packet = JSON.stringify({ pattern: 'sum', data: [1, 2], id: 'b7e1c0' });
const socket = connect({ host: 'localhost', port: 3000 }, () => {
  socket.write(`${packet.length}#${packet}`);
});

```

该长度计算 JSON 文本的 UTF-16 字符单元数，这是 JavaScript 中 `String#length` 返回的，而不是其字节数。写入字节数的对等方在包含非 ASCII 字符（例如带重音的字母）的任何数据包上都会不同步，而计算 Unicode 码点的对等方（如 Python 中的 `len()`）在基本平面之外的字符（如表情符号）上会不同步。

Redis 传输器将数据包发布为纯 JSON 文本，在这种情况下，数据包发布到的通道决定了处理程序，而不是其 `pattern` 字段。针对 `sum` 模式的请求或事件发布到 `sum` 通道，而对请求的响应发布到 `sum.reply` 通道。对象模式使用其路由作为通道名称，例如 `{"cmd":"sum"}`。

在 TCP 和 Redis 上，客户端使用 `setOnDispatchHook()` 附加的元数据会随数据包的 `metadata` 字段传输，这是一个字符串值的记录。其他传输器如 [sending metadata with every message](/microservices/basics#sending-metadata-with-every-message) 所述，将其作为头部携带。