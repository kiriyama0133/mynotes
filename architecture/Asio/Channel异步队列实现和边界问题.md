---
date: 2026-12-20
tags:
  - channel
  - csharp
---
`Channel<T>` 不只是一个异步队列，它实际上是 .NET 中实现**生产者—消费者（Producer–Consumer）并发通信**的一套基础设施。

我之前编写的agent项目里已将在使用了：

```cs
ChannelWriter<ChatStreamEvent> writer
```

它承担这样的职责：

```
Agent 执行逻辑（生产者）
        |
        | WriteAsync(event)
        v
   Channel<ChatStreamEvent>
        |
        | ReadAllAsync()
        v
HTTP 流式响应 / 前端事件输出（消费者）
```

Agent 产生一个 Token、工具调用状态、执行进度或错误事件，就把事件写入 Channel；另一个异步任务负责读取这些事件并发送给客户端。

这个模型中，生产者不知道消费者在哪，也不知道什么时候读取，不需要直接调用消费者，双方仅需要约定通过channel来交换数据，那么根据这种场景，我们要展开为三个问题：


```
Channel 如何去实现异步通信？

为什么需要有界Bounded和无界UnBounded这两种Channel？

生产者-消费者依靠哪些设计原则？
```

## channel的原理

本身它是一个线程安全的异步队列，普通队列 `Queue<T>` 只负责存取数据：

```cs
queue.Enqueue(item);
var item = queue.Dequeue();
```

但如果两个任务同时操作这个队列，就需要自己处理并发安全；如果队列暂时没有数据，消费者还需要自己设计等待机制。

`Channel<T>` 把这些事情封装起来了：

能够进行线程安全的数据传递、多生产者、多消费者的并发协调。数据暂时不可用的一步等待、队列写满的时候的处理策略、写入完成和读取结束的通知。

微软官方将 Channel 定义为一种用于生产者与消费者之间异步传递数据的同步数据结构。这里的“同步数据结构”指的是它负责并发同步，不代表读写操作会阻塞线程。


```
             Channel<T>
       ┌─────────────────────┐
       │                     │
Writer │   FIFO 数据缓冲区    │ Reader
  ────>│                     │────>
       │   [A] [B] [C]       │
       │                     │
       └─────────────────────┘
```

在 .NET 中，它主要暴露三个对象：

|对象|职责|
|---|---|
|`Channel<T>`|整个通道，负责创建和提供读写端|
|`ChannelWriter<T>`|写入数据、完成通道|
|`ChannelReader<T>`|等待和读取数据|

例如：


```cs
var channel = Channel.CreateUnbounded<string>();

ChannelWriter<string> writer = channel.Writer;
ChannelReader<string> reader = channel.Reader;
```

这里有一个设计细节：生产者只拿到 `Writer`，消费者只拿到 `Reader`，这意味着生产者不需要知道消费者的实现，消费者也不需要知道生产者是谁。

那么这个异步是如何实现的？


```cs
using System.Threading.Channels;

var channel = Channel.CreateUnbounded<int>();

// 生产者
async Task ProducerAsync()
{
    for (int i = 1; i <= 5; i++)
    {
        await channel.Writer.WriteAsync(i);
        Console.WriteLine($"生产：{i}");
    }

    channel.Writer.Complete();
}

// 消费者
async Task ConsumerAsync()
{
    await foreach (var item in channel.Reader.ReadAllAsync())
    {
        Console.WriteLine($"消费：{item}");
        await Task.Delay(1000);
    }
}

await Task.WhenAll(
    ProducerAsync(),
    ConsumerAsync()
);
```

生产者先写入1，`WriteAsync(1)` 把数据放入 Channel，如果消费者正在等待数据，Channel 会使等待的读取操作能够继续执行。消费者取得 `1`，执行自己的业务逻辑，生产者继续写入后续数据。

那么，如果消费者先启动，但生产者还没有写入数据呢？

```cs
await foreach (var item in channel.Reader.ReadAllAsync())
```

消费者会异步等待。

>**异步等待不等于占用一个线程一直等待。**

当读取操作暂时无法完成时，`await` 会让出当前执行权，等数据可读后再恢复后续执行。这个并不会阻塞，也不会让线程空转，而是由 Channel 内部的并发协调机制管理等待与唤醒。

因此，生产者和消费者可以独立推进，不需要通过轮询来检查对方的状态。


```cs
channel.Writer.Complete();
```

这个是生产者声明不会有新数据写入，如果缓冲区里还有数据，消费者仍然可以继续读取这些数据。等剩余数据全部消费完，`ReadAllAsync()` 才会结束。

这就是生产者与消费者之间的生命周期协作。

## 有边界与无边界


channel有有界和无界两者，在正式讲解之前先设定一个场景。

先想象一个现实场景：

生产者每秒产生 1000 条数据，消费者每秒只能处理 100 条。

那么每秒就会积压 900 条数据。

如果这种情况持续发生，缓冲区会不断增长。

这就是为什么需要区分有界和无界。


```cs
var channel = Channel.CreateUnbounded<int>();
```

这个是无界的channel，无界意味着channel不会限制缓冲区中可以积累的多少个元素，

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797779747685-qnuw1ols.webp)

写入通常可以立即完成；生产者不需要等待消费者来释放空间；很适合数量可控、短时间突发的任务。

缺点是： 如果生产速度过于快了，长期大于消费速度，内存占用就会持续增长，严重时甚至可能造成GC压力，最终内存耗尽。

>注意：无界不是说它真的拥有无限内存，而是没有人为设置缓冲区容量上限。

有界则是：

```cs
var channel = Channel.CreateBounded<int>(100);
```

有界意味着：

**缓冲区最多容纳指定数量的元素。**

例如容量为 3：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797779862485-ct2d3mlw.webp)

默认情况下，满了之后：

```cs
await channel.Writer.WriteAsync(4);
```

这次写入会异步等待，直到消费者读取数据、释放出空间。

```
Channel: [1] [2] [3]    已满

生产者：WriteAsync(4)
              |
              v
          异步等待
              |
消费者：读取 1
              |
              v
Channel: [2] [3] [4]
              |
              v
生产者的写入完成
```

这个引出了一个叫做**背压**的概念，生产者太快，消费者太慢的时候，系统通过限制生产者继续写入，让生产速度收到了消费能力的约束，这不仅是内存保护，也是一种流量调节机制。

有界的channel还提供了不同的满载处理策略：


```cs
var channel = Channel.CreateBounded<int>(
    new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait
    });
```

`FullMode` 有四种模式：

|模式|缓冲区满时的行为|
|---|---|
|`Wait`|等待空间释放，不丢数据|
|`DropOldest`|丢弃缓冲区中最旧的数据|
|`DropNewest`|丢弃缓冲区中最新的数据|
|`DropWrite`|丢弃当前准备写入的数据|
**所以，有界和无界的区别，本质上是系统如何处理生产速度与消费速度不匹配的问题。**

## 指导原则

channel 是并发系统的设计思想，有好几条原则很重要，生产者和消费者的解耦；要考虑生产者和消费者的速度差异，不要默认生产者和消费者的速度相同，如果使用无界 Channel，就可能出现持续积压；如果使用有界 Channel，并且选择 `Wait`，那么生产者会受到消费者速度的约束，这个叫做背压传输；明确数据所有权和消费语义，假设有三个消费者：


```
             Channel
                |
         ┌──────┼──────┐
         v      v      v
      Consumer1 Consumer2 Consumer3
```

多个消费者共享同一个 Channel Reader 时，每条数据通常只会被其中一个消费者取走。这个叫做竞争消费，而不是广播；

要设计完成、异常和取消机制，生产者—消费者模式不仅需要考虑正常的数据传递，还需要考虑生命周期。考虑到生产者正常完成，怎么通知消费者；异常退出，怎么处理；消费者取消了，生产者还要写入吗；消费者处理失败，是否要重试。

Channel 提供了 `Complete()` 和 `TryComplete()` 来表示写入端完成，也提供了 `CancellationToken` 来支持取消等待和读取。


```cs
async Task ProducerAsync(
    ChannelWriter<int> writer,
    CancellationToken cancellationToken)
{
    try
    {
        for (int i = 0; i < 100; i++)
        {
            cancellationToken.ThrowIfCancellationRequested();

            await writer.WriteAsync(i, cancellationToken);
        }

        writer.TryComplete();
    }
    catch (Exception ex)
    {
        writer.TryComplete(ex);
        throw;
    }
}

async Task ConsumerAsync(
    ChannelReader<int> reader,
    CancellationToken cancellationToken)
{
    await foreach (
        var item in reader.ReadAllAsync(cancellationToken))
    {
        await ProcessAsync(item);
    }
}
```

`TryComplete(ex)` 会把异常作为 Channel 的完成原因传递给读取端。消费者在读取时可能因此观察到异常。实际项目中还需要设计取消后的清理逻辑，避免后台任务遗留。

根据并发模型配置 Reader 和 Writer，Channel 还提供了两个配置：

```cs
var channel = Channel.CreateBounded<int>(
    new BoundedChannelOptions(100)
    {
        SingleWriter = true,
        SingleReader = true
    });
```

它们表达的是：

- `SingleWriter = true`：只有一个并发写入者。
- `SingleReader = true`：只有一个并发读取者。

这些配置允许 Channel 根据使用场景采用更合适的内部实现，如果你有多个并发生产者，就不能错误地声明 `SingleWriter = true`。

## 广播的办法

刚才我们说了竞争消费，例如有 100 个任务，三个 Worker 分别处理其中一部分，这种模式的目标是：**分担工作，提高吞吐量。**

广播要求的是：

```
                 Event
                   |
                   v
             Event Dispatcher
                   |
          ┌────────┼────────┐
          v        v        v
       Logger    Metrics   HTTP
          |        |        |
          v        v        v
       Channel  Channel  Channel
```

同一条事件分别送到多个订阅者。比如说：

```cs
new ToolExecutionCompletedEvent(
    toolName: "Search",
    duration: TimeSpan.FromSeconds(2));
```

我们希望：

- HTTP 输出组件把事件发给前端。
- Logger 记录工具执行情况。
- Metrics 统计工具执行耗时。
- Trace 组件记录执行链路。

每个订阅者都应该获得自己的事件副本或不可变事件引用。所以真正实现广播的核心机制是：

**发布者（Publisher）+ 订阅者（Subscriber）+ 分发器（Dispatcher）。**

我们可以根据系统的规模来选择不同的实现，简单的进程内通知可以直接调用多个订阅者，发布订阅可以用Observer / Event Dispatcher；进程内异步广播可以用多个独立的channel；进程内统一的时间分发则可以用进程内的消息总线。

例如，你可以自己实现一个简单的进程内广播器：

```cs
public sealed class EventDispatcher<T>
{
    private readonly List<ChannelWriter<T>> _subscribers = [];

    public void Subscribe(ChannelWriter<T> writer)
    {
        _subscribers.Add(writer);
    }

    public async Task PublishAsync(
        T message,
        CancellationToken cancellationToken)
    {
        foreach (var subscriber in _subscribers)
        {
            await subscriber.WriteAsync(
                message,
                cancellationToken);
        }
    }
}
```

使用：

```cs
var dispatcher = new EventDispatcher<string>();

var loggerChannel = Channel.CreateBounded<string>(100);
var metricsChannel = Channel.CreateBounded<string>(100);
var httpChannel = Channel.CreateBounded<string>(100);

dispatcher.Subscribe(loggerChannel.Writer);
dispatcher.Subscribe(metricsChannel.Writer);
dispatcher.Subscribe(httpChannel.Writer);

await dispatcher.PublishAsync("Agent started", cancellationToken);
```

现在三个 Channel 都会收到 `"Agent started"`。但是慢的消费者可能拖慢整个广播过程，实际的事件的分发系统必须要决定是否持久化、是否允许慢消费者拖累其他消费者；是否允许地区部分事件。

这就是为什么真正的消息分发系统不只是把消息复制几份那么简单。

C#本身是支持了发布-订阅者模式的语言机制，主要是委托和事件，Delegate委托可以定义函数签名：


```cs
public delegate void MessageHandler(string message);
```

然后可以让多个方法注册到同一个委托：

```cs
public class Publisher
{
    public MessageHandler? OnMessage;

    public void Publish(string message)
    {
        OnMessage?.Invoke(message);
    }
}
```

订阅者：

```cs
public class Subscriber
{
    public void Receive(string message)
    {
        Console.WriteLine(message);
    }
}
```

使用：

```cs
var publisher = new Publisher();

var subscriber1 = new Subscriber();
var subscriber2 = new Subscriber();

publisher.OnMessage += subscriber1.Receive;
publisher.OnMessage += subscriber2.Receive;

publisher.Publish("Hello!");
```


```
                 Publisher
                     |
                  Publish()
                     |
                     v
                OnMessage
                     |
              Multicast Delegate
                 /       \
                v         v
          Subscriber1  Subscriber2
```

调用 `Invoke()` 时，会按照调用列表依次执行这些方法，这就是 C# 实现广播通知的基础。

但是上面代码有个问题，外部不仅可以订阅，还可以直接覆盖整个委托，甚至可以直接触发：

```cs
publisher.OnMessage += Handler;
publisher.OnMessage = Handler;
publisher.OnMessage?.Invoke("Hello");
```

这意味着外部可以控制发布者内部的通知机制，而这不符合良好的封装原则。

于是 C# 提供了 `event`：

```cs
public class Publisher
{
    public event MessageHandler? OnMessage;

    public void Publish(string message)
    {
        OnMessage?.Invoke(message);
    }
}
```

外部只能：

```cs
publisher.OnMessage += subscriber.Receive;
publisher.OnMessage -= subscriber.Receive;
```

不能直接调用事件，也不能通过赋值覆盖整个事件。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797781876246-pmm59yaw.webp)

### **Action 和 EventHandler**

我们不必每次都声明自己的委托类型，实际上.net已经提供了通用的委托Action：

```cs
public event Action<string>? OnMessage;
```

适合不需要返回值的通知。

**EventHandler**

```cs
public event EventHandler? OnMessage;
```

通常用于标准 .NET 事件模式。

### 消息总线

消息总线是实现广播和消息分发的常见基础设施，但是本身不天然保证流量的控制和背压，它通常提供实现这些能力所需的机制，但具体效果取决于消息中间件和系统架构。

消息总线最重要的价值是解耦发布者和订阅者。


```
             Producer
                 |
                 | Publish(Event)
                 v
             Message Bus
                 |
       ┌─────────┼─────────┐
       v         v         v
   Consumer A Consumer B Consumer C
```

消息总线例如rabbit，也可以解决流量控制：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797782150165-5s7z2ccn.webp)

可以使用其中的几个机制，Prefetch来限制消费者未确认消息数量；ACK 让消费者确认消息处理结果；Queue Limit 限制队列积压规模；TTL控制消息的有效期；DLQ将无法正常处理的消息转移到死信队列；

**Prefetch 限制的是消费者未确认消息的数量，不是直接限制生产者每秒发送多少条消息。**

如果生产者继续高速发布，队列仍然可能持续积压，因此还需要结合队列容量、生产者限流、发布确认和消息积压监控等机制。

Rabbit的背压实现方式是 Prefetch、ACK、队列容量，不同系统的背压实现方式不同，但核心目标都是让数据输入速率与下游处理能力协调起来。

可以把消息总线看成分布式系统里的一个缓冲和解耦边界。

我们在监测的流程中，可以看看队列积压、消费者能力、消息流转状态来判断：

| 指标                        | RabbitMQ 含义       | 主要用途           |
| ------------------------- | ----------------- | -------------- |
| `messages_ready`          | 等待消费者获取的消息数       | 判断队列是否正在积压     |
| `messages_unacknowledged` | 已投递但尚未 ACK 的消息数   | 判断消费者是否处理缓慢或卡住 |
| `publish rate`            | 每秒生产消息数           | 观察生产压力         |
| `ack rate`                | 每秒确认消息数           | 观察实际完成消费的速度    |
| `consumer capacity`       | 队列及时向消费者投递消息的能力指标 | 辅助判断是否需要增加消费者  |

这些指标都可以通过 RabbitMQ Management 或 Prometheus 监控获取。

`messages_ready`：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797782518859-9gevv508.webp)

如果 `messages_ready` 持续增长，通常说明消费者整体处理能力不足，或者消费者出现故障。

`messages_unacknowledged`：

这个指标容易被误解：

- Ready：消息还没有被消费者取走。
- Unacked：消息已经投递给消费者，但消费者还没有确认。

例如：

|现象|可能的问题|
|---|---|
|Ready 持续增长，Unacked 很低|消费者数量不足，或消费者没有正常工作|
|Ready 很低，Unacked 持续增长|消费者拿到了消息，但处理速度慢|
|Ready 和 Unacked 都很高|生产压力大，同时消费者处理能力也不足|
|Unacked 长时间不下降|消费者可能卡住、处理超时或没有 ACK|

假设：

- 生产速率：1000 条/秒
    
- ACK 速率：600 条/秒

$$
 \Delta Q \approx 1000-600=400\text{ 条/秒} 
$$
这里使用 ACK 速率，而不只是 Delivery 速率，是因为 Delivery 只表示消息已经投递，不代表消费者已经完成处理。

建议在 Grafana 上同时展示：

- Publish Rate
- Delivery Rate
- ACK Rate
- Ready Messages
- Unacked Messages

这样能区分消息是堵在 Broker，还是已经进入消费者但尚未处理完成。

除此以为，还应该监测消息年龄，记录消息进入队列的时间，监测最老一条待处理消息已经等待多久。

还有消费者数量，如果一个队列的消费者数量从 10 突然变成 0，那么即使此时 Ready 还不多，也应该立即告警。

**Redelivered Rate**：如果消息重复投递比例明显上升，可能意味着消费者异常退出、ACK 丢失或处理失败后重新入队。

**Broker 资源**

还应关注：

- `mem_alarm`
- `disk_free_alarm`
- Broker 内存使用率
- 磁盘剩余空间
- 连接数、Channel 数

这些指标可以帮助发现 Broker 自身的资源瓶颈。

那么Channel怎么提供指标来检测是否背压呢？`System.Threading.Channels.Channel<T>` 不一样：它是一个进程内通信原语，并没有提供一套完整的内置背压监控面板。

当使用：

```cs
Channel.CreateBounded<T>(100);
```

并且使用默认的 `BoundedChannelFullMode.Wait` 时：

- Channel 未满：`WriteAsync()` 很快完成。
- Channel 已满：`WriteAsync()` 等待消费者读取数据。
- 消费者读取一条：生产者才可能继续写入。

这就是背压。微软文档也明确将生产速度超过消费速度、导致写入端等待的情况定义为 Channel 的 backpressure

应该监测：

| 指标                  | 含义       | 监测目的        |
| ------------------- | -------- | ----------- |
| Channel Depth       | 当前缓冲区消息数 | 判断积压程度      |
| Channel Utilization | 当前占用率    | 判断缓冲区是否接近满载 |
| Write Wait Duration | 写入等待时间   | 判断生产者被阻塞多久  |
| Backpressure Count  | 发生背压的次数  | 判断背压出现频率    |

其中最重要的是：

$$
 Utilization=\frac{ChannelDepth}{Capacity} 
$$

例如：

- Capacity = 1000
- Depth = 900
- Utilization = 90%

说明缓冲区已经接近满载。

不过，利用率高不一定代表异常，关键要结合写入等待时间判断。

