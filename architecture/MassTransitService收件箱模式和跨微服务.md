---
date: 2026-08-06
tags:
  - architecture
  - masstransit
  - aspnet
  - outbox
---

在微服务架构中，一个业务用例往往同时涉及两类状态变更：**写本地数据库**与**向消息队列发送事件**。两者分属不同的进程与网络资源，无法直接套用单机数据库事务。

本文按问题演进顺序，拆解 MassTransit 如何用 **Outbox / Inbox** 解决单服务双写问题，再用 **Saga / Routing Slip** 解决跨微服务回滚问题。

---

## 一、理论前置：为什么需要最终一致性？

### 1.1 2PC（两阶段提交）的局限

单库内可以通过本地 ACID 事务保证多张表同时成功或回滚。跨微服务时，订单、库存、支付各自持有独立数据库。

如果强行用 2PC / XA 协议协调多个数据库：
- **持锁时间长**：参与节点在 Prepare 阶段必须锁定数据行，直到协调者发回 Commit/Rollback。
- **可用性低**：协调者或任一参与节点故障，都会导致其他节点长时间阻塞。

因此微服务普遍采用 **BASE 理论**：允许短暂的中间不一致，通过异步机制收敛到**最终一致性（Eventual Consistency）**。

### 1.2 双写问题（Dual-Write Problem）

假设存款用例需要同时更新数据库并通知下游服务：

```csharp
await accountRepository.UpdateAsync(account, credit); // 1. 写数据库
await serviceBus.PublishEventAsync(new DepositCompleted()); // 2. 发 MQ
await unitOfWork.SaveAsync(); // 3. 提交数据库事务
```

这段代码无论怎么调整顺序，都存在一致性漏洞：

```mermaid
flowchart LR
    A["先发 MQ，再提交 DB"] --> A1["DB 回滚 → 下游收到幽灵消息"]
    B["先提交 DB，再发 MQ"] --> B1["MQ 断网 → 下游永远收不到通知"]
    C["消费端先落库，再回 ACK"] --> C1["ACK 丢失 → MQ 重投导致重复执行"]
```

### 1.3 投递语义与解决思路

消息系统有三种投递语义：
- **At-Most-Once（至多一次）**：可能丢消息，不适合金融/订单场景。
- **At-Least-Once（至少一次）**：不丢消息，但可能重复投递。
- **Effectively-Once（等效精确一次）**：**At-Least-Once + 消费端幂等去重**。

在 MassTransit 中，问题被拆分为两层解决：
- **单服务边界**：`Outbox`（保证至少一次发出） + `Inbox`（保证消费幂等去重）。
- **跨服务边界**：`Saga` 状态机 / `Routing Slip` 路由单（保证多服务失败时按逆序补偿）。

---

## 二、Transactional Outbox：解决生产端双写

### 2.1 核心思想

Outbox 解决双写的方式很直接：**不在业务请求里发网络消息，而是把待发消息写成同一数据库里的普通数据行**。

```mermaid
sequenceDiagram
    autonumber
    participant UC as UseCase
    participant DB as SQL Server / PostgreSQL
    participant Relay as 后台投递线程
    participant MQ as RabbitMQ

    UC->>DB: 同一本地事务：INSERT 业务表 + INSERT OutboxMessage
    Note over DB: 任一失败则全部 ROLLBACK，不会产生幽灵消息
    Relay->>DB: 轮询已提交的 OutboxMessage
    Relay->>MQ: 投递消息
    MQ-->>Relay: ACK
    Relay->>DB: 标记已发送 / 删除记录
```

它保证了什么：**只要业务提交成功，消息一定在库里；只要业务回滚，消息也随之撤销**。  
它牺牲了什么：**实时性**（消息由后台线程异步投递，存在毫秒级延迟）与**额外数据库写放大**。

### 2.2 底层原理：为什么能共享同一个本地事务？

这里依赖两个基础机制：**DI `Scoped` 生命周期**与 **EF Core `ChangeTracker`**。

在一次 HTTP 请求（一个 DI Scope）中：
- `AccountRepository` 拿到的是当前 Scope 的 `GenocsContext`；
- MassTransit Outbox 拿到的也是同一个 `GenocsContext`；
- `UnitOfWork` 持有的还是同一个 `GenocsContext`。

三者共享同一个 `DbContext` 内的 `ChangeTracker`（内存变更追踪器）。EF Core 为每个被追踪的实体维护 `EntityState`：

| `EntityState` | 触发动作 | `SaveChangesAsync()` 生成的 SQL |
| :--- | :--- | :--- |
| `Added` | `Add()`（业务实体与 `OutboxMessage`） | `INSERT` |
| `Unchanged` | 查询加载后未改动 | 无 |
| `Modified` | 查询加载后修改属性（通过内存快照脏检查发现） | 仅针对变更列的 `UPDATE` |
| `Deleted` | `Remove()` | `DELETE` |
| `Detached` | 未纳入当前 `DbContext` | 无 |

在调用 `unitOfWork.SaveAsync()` 之前，数据库没有收到任何 SQL；调用时，EF Core 自动开启一个本地事务，把批处理发给数据库：

```sql
BEGIN TRANSACTION;
INSERT INTO [Credit] (...) VALUES (...);
INSERT INTO [OutboxMessage] (...) VALUES (...);
COMMIT TRANSACTION;
```

若任一条语句因主键冲突、约束检查或断网失败，数据库引擎依据 UNDO Log 执行 `ROLLBACK`，两张表的写入同时撤销。后台投递线程只读取已 `COMMIT` 的记录，因此永远不会向 RabbitMQ 发送幽灵消息。

### 2.3 逐步接入 MassTransit Outbox

#### 第一步：在 `DbContext` 中映射收发箱表

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    modelBuilder.AddInboxStateEntity();
    modelBuilder.AddOutboxMessageEntity();
    modelBuilder.AddOutboxStateEntity();
}
```

**作用**：告诉 EF Core 在迁移与运行时识别 MassTransit 的三张内部表，使其与业务表处于同一个 `DbContext` 下。

#### 第二步：开启 `EntityFrameworkOutbox` 与 `UseBusOutbox`

```csharp
services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<GenocsContext>(o =>
    {
        o.UseSqlServer(); // PostgreSQL 使用 o.UsePostgres()
        o.UseBusOutbox();
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host(rabbitHost, virtualHost, h => { h.Username(user); h.Password(pass); });
        cfg.ConfigureEndpoints(context);
    });
});
```

**作用**：
- `AddEntityFrameworkOutbox<GenocsContext>()`：启用 EF Core 持久化收发箱并启动后台投递服务。
- `UseBusOutbox()`：注册中间件拦截 `IPublishEndpoint` / `ISendEndpointProvider`，将其改为写入 `OutboxMessage` 表而非直连 RabbitMQ。

#### 第三步：注入 `IPublishEndpoint`（而非 `IBus`）

```csharp
public sealed class MassTransitServiceBusClient(IPublishEndpoint publishEndpoint) : IServiceBusClient
{
    public Task PublishEventAsync<T>(T message, CancellationToken ct = default)
        where T : IEvent
        => publishEndpoint.Publish(message, ct);
}
```

```csharp
services.AddScoped<IServiceBusClient, MassTransitServiceBusClient>();
```

**为什么不能注入 `IBus`？**
- `IBus` 是 `Singleton` 生命周期，无法感知当前 HTTP 请求的 `Scoped` `DbContext`，调用 `IBus.Publish()` 会直接绕过 Outbox 发往 RabbitMQ。
- `IPublishEndpoint` 是 `Scoped` 生命周期，与当前请求的 `DbContext` 绑定，因此必须把适配层 `MassTransitServiceBusClient` 也注册为 `Scoped`。

---

## 三、三表协同模型与 Transactional Inbox

开启 EF Core Outbox 后，MassTransit 会在数据库中创建三张表，分别承担**消息内容**、**生产端批次锁**、**消费端去重**三个独立职责。

### 3.1 `OutboxMessage`：消息载荷与顺序

存放实际要发往 RabbitMQ 的消息内容，发完即删。关键字段：
- `SequenceNumber`（自增主键）：保证同一事务内多条消息严格按入队顺序发送。
- `MessageId` / `CorrelationId`：单条消息唯一 ID 与全局链路追踪 ID。
- `MessageType` / `DestinationAddress` / `Headers` / `Body`：反序列化类型、路由目标与 JSON 载荷。
- `OutboxId`：关联生产端 `OutboxState`（WebApi 主动发布时使用）。
- `InboxMessageId` + `InboxConsumerId`：关联消费端 `InboxState`（Consumer 消费后级联发布下游事件时使用）。

### 3.2 `OutboxState`：生产端批次锁与断点续传

一次 `SaveChangesAsync()` 可能同时产生多条 `OutboxMessage`，且生产环境通常部署多个服务实例（多 Pod）。

`OutboxState` 以**单次数据库事务（`OutboxId`）**为批次单位，解决多实例并发投递问题：
- `LockId`：当前抢占该批次的后台线程锁标识。
- `LastSequenceNumber`：该批次已成功投递的最后一条序号，进程重启后从断点续传。
- `Delivered`：整个批次投递完成的时间戳。

多实例抢锁时，后台服务利用 PostgreSQL 的跳过锁机制避免阻塞：

```sql
SELECT *, xmin FROM "OutboxState"
ORDER BY "Created"
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

- `FOR UPDATE`：对选中的批次加排他行锁。
- `SKIP LOCKED`：其他实例发现该行已锁时直接跳过并取下一批，实现多实例无阻塞并发投递。

### 3.3 `InboxState`：消费端幂等去重

由于 Outbox 只能保证 At-Least-Once，消费端可能收到重复消息。`InboxState` 以 `(MessageId, ConsumerId)` 为联合唯一键记录消费状态：

```mermaid
flowchart TD
    R["收到 RabbitMQ 消息"] --> L["按 (MessageId, ConsumerId) 插入或锁定 InboxState"]
    L --> C{"Consumed 已有值？"}
    C -- "是（重复投递）" --> S["跳过 Consumer.Consume()<br/>直接补发未完成下游消息"]
    C -- "否（首次消费）" --> E["执行 Consumer.Consume()<br/>业务表写入 + 下游事件写 OutboxMessage"]
    E --> T["同一本地事务提交：<br/>业务表 + OutboxMessage + Consumed = NOW()"]
    T --> D["投递下游 OutboxMessage 到 MQ"]
    S --> D
    D --> A["更新 Delivered = NOW()，向 MQ 发送 BasicAck"]
```

- **两个时间戳的分工**：`Consumed` 标记“本地业务已落库”，`Delivered` 标记“下游级联消息也已发完”。即使在 `T` 和 `D` 之间宕机，重启重投时因为 `Consumed` 非空，会跳过业务逻辑不重复扣款，仅补发尚未发出的下游消息。

### 3.4 历史表清理

为了防止 `InboxState` 和 `OutboxState` 无限增长，MassTransit 后台清理任务按保留期限分批删除已完成记录：

```sql
DELETE FROM "InboxState"
WHERE "Id" IN (
    SELECT "Id" FROM "InboxState"
    WHERE "Delivered" IS NOT NULL AND "Delivered" < @removeTimestamp
    ORDER BY "Delivered"
    LIMIT @batchSize
);
```

---

## 四、跨微服务事务：Saga 补偿模式

Outbox / Inbox 只能保证单个服务内部的“库 + MQ”一致。当一笔业务需要依次调用多个微服务，且后面步骤失败时，必须撤销前面已提交的本地事务，这就是 **Saga 模式**：
- 每个服务执行正向本地事务；
- 任一步骤失败，按逆序向已成功的服务发送**补偿命令**（如：扣减库存的补偿是释放库存，扣款的补偿是原路退款）。

### 4.1 协同式 vs 编排式

```mermaid
flowchart LR
    subgraph Choreo["协同式（Choreography）：无中心，事件链式触发"]
        direction LR
        O1["订单"] -->|OrderCreated| I1["库存"] -->|InventoryReserved| P1["支付"]
    end

    subgraph Orch["编排式（Orchestration）：中央状态机统一调度"]
        direction TB
        S["Saga 状态机"]
        S -->|Send 命令| O2["订单"]
        S -->|Send 命令| I2["库存"]
        S -->|Send 命令| P2["支付"]
        O2 -.->|回复事件| S
        I2 -.->|回复事件| S
        P2 -.->|回复事件| S
    end
```

- **协同式**：无中心组件，适合 2~3 步的简单异步通知；步骤增多后流转关系分散，难以追踪全貌与编排回滚。
- **编排式**：所有状态转移、超时控制与逆序补偿集中在状态机一处，状态表落库后可直接 `SELECT` 排查在途任务。

### 4.2 状态机生命周期与补偿设计

`MassTransitStateMachine<TInstance>` 内置两个锚点状态：
- **`Initial`**：收到入口事件、新建 Saga 实例时的起点。
- **`Final`**：流程终点；配合 `SetCompletedWhenFinalized()` 可在进入 `Final` 时自动删除已完结的状态行。

以「订单 → 库存 → 支付」为例，**支付失败时不能直接跳到 `Final`，必须进入显式补偿态 `CompensatingInventory`**，等待库存释放确认后再结束，确保补偿失败时仍可重试与告警：

```mermaid
stateDiagram-v2
    [*] --> Initial
    Initial --> ReservingInventory : OrderSubmitted / Send(ReserveInventory)
    ReservingInventory --> ProcessingPayment : InventoryReserved / Send(ChargePayment)
    ReservingInventory --> RolledBack : InventoryFailed / Send(MarkOrderFailed)
    ProcessingPayment --> Completed : PaymentSucceeded / Send(MarkOrderCompleted)
    ProcessingPayment --> CompensatingInventory : PaymentFailed 或超时 / Send(ReleaseInventory)
    CompensatingInventory --> RolledBack : InventoryReleased / Send(MarkOrderFailed)
    Completed --> Final
    RolledBack --> Final
    Final --> [*]
```

### 4.3 逐步拆解一个状态机实现

下面以「产品创建 → 发送邮件 → 邮件发送完成」为例，按 5 个小部件拆解。

#### 1) 状态实例：保存当前进度与上下文

```csharp
public class NewsletterEmailSagaData : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; } = string.Empty;
    public Guid ProductId { get; set; }
    public bool NotifyProductSent { get; set; }
}
```

- `CorrelationId`：Saga 主键，所有属于同一笔业务流程的事件都靠它路由到同一行记录。
- `CurrentState`：保存当前状态名，映射到数据库字段。

#### 2) 声明事件与关联键（`CorrelateById`）

```csharp
public record ProductCreated(Guid ProductId, string Name);
public record CreateEmail(Guid ProductId, string Name);
public record EmailSent(Guid ProductId);
```

```csharp
InstanceState(x => x.CurrentState);
Event(() => ProductCreated, e => e.CorrelateById(m => m.Message.ProductId));
Event(() => EmailSent,      e => e.CorrelateById(m => m.Message.ProductId));
```

- `InstanceState`：绑定状态存储字段。
- `CorrelateById`：告诉 MassTransit 从消息的哪个字段提取 `CorrelationId` 去查状态表。
- **选型注意**：一对一流程可复用业务 ID（如 `ProductId`）；若同一产品可能并发触发多次通知流程，必须单独生成独立的 `CorrelationId`。

#### 3) 入口迁移（`Initially`）与 `Publish` / `Send` 区别

```csharp
Initially(
    When(ProductCreated)
        .Then(ctx => ctx.Saga.ProductId = ctx.Message.ProductId)
        .TransitionTo(SendingEmail)
        .Publish(ctx => new CreateEmail(ctx.Message.ProductId, ctx.Message.Name)));
```

- `Initially`：仅在 `Initial` 状态下响应 `ProductCreated`，创建新实例并切入 `SendingEmail`。
- **`Publish` vs `Send`**：`Publish` 是广播事件（一对多，不关心订阅者是谁）；`Send` 是定向命令（一对一，发往指定队列）。在编排式 Saga 中，下发明确动作（如 `ReserveInventory`、`ReleaseInventory`）通常用 `Send`。

#### 4) 中间态迁移与终态回收（`During` + `Finalize`）

```csharp
During(SendingEmail,
    When(EmailSent)
        .Then(ctx => ctx.Saga.NotifyProductSent = true)
        .TransitionTo(EmailSentState)
        .Finalize());

SetCompletedWhenFinalized();
```

- `During(SendingEmail, ...)`：限定仅在 `SendingEmail` 状态下接收 `EmailSent`，防止乱序事件破坏状态。
- `Finalize()` + `SetCompletedWhenFinalized()`：流程完结后自动从活跃状态表删除该行，避免状态表膨胀。

#### 5) 持久化仓储与 Outbox 事务复用

```csharp
services.AddMassTransit(x =>
{
    x.AddSagaStateMachine<NewsletterNotifySaga, NewsletterEmailSagaData>()
        .EntityFrameworkRepository(r =>
        {
            r.ExistingDbContext<AppDbContext>();
            r.UsePostgres();
        });

    x.AddEntityFrameworkOutbox<AppDbContext>(o =>
    {
        o.UsePostgres();
        o.UseBusOutbox();
    });
});
```

**关键点**：`ExistingDbContext<AppDbContext>()` 让状态机仓储与 Outbox/Inbox 共享同一个 `Scoped` `DbContext`。消费单条事件时，`InboxState` 去重、`SagaData` 状态更新、下一跳命令写入 `OutboxMessage` 三件事在同一个本地事务中原子提交。

### 4.4 补偿事务的三个边界条件

网络乱序与超时会导致补偿链路出现三种异常时序：

```mermaid
sequenceDiagram
    participant Saga as Saga 调度器
    participant Inv as 库存服务

    Saga->>Inv: 1. ReserveInventory（网络延迟未到达）
    Note over Saga: 等待超时，触发回滚
    Saga->>Inv: 2. ReleaseInventory（先到达！）
    Note over Inv: 查无扣减记录 → 执行【空回滚】并写"已作废"标记
    Inv-->>Saga: 返回回滚成功
    Note over Inv: 延迟的 1. ReserveInventory 此时才到达
    Note over Inv: 查到"已作废"标记 → 直接拒绝【防悬挂】
```

1. **幂等性（Idempotency）**：补偿命令可能重发。除 Inbox 按 `MessageId` 去重外，业务表必须基于状态字段校验（已释放则直接返回成功，禁止重复加库存）。
2. **空回滚（Empty Compensation）**：补偿命令先于正向命令到达时，查无正向记录不能抛 `404` 卡死流程，应写入“已作废”记录并返回成功。
3. **防悬挂（Anti-Suspension）**：空回滚之后迟到的正向命令到达时，必须先检查是否存在“已作废”记录，存在则直接拒绝，防止资源被永久冻结。

---

## 五、动态流水线与进程内扩展

### 5.1 路由单模式（Courier Routing Slip）

当跨服务步骤需要在运行时**动态组合**（而非静态写死状态转移）时，MassTransit 提供 **Courier Routing Slip**。每个参与节点实现 `IActivity<TArguments, TLog>`：

```csharp
public class ReserveInventoryActivity : IActivity<ReserveArgs, ReserveLog>
{
    public async Task<ExecutionResult> Execute(ExecuteContext<ReserveArgs> context)
    {
        var reservationId = await inventoryService.ReserveAsync(context.Arguments.Sku);
        // 把回滚所需的凭证写入 Log，随路由单向后传递
        return context.Completed(new ReserveLog(reservationId));
    }

    public async Task<CompensationResult> Compensate(CompensateContext<ReserveLog> context)
    {
        await inventoryService.ReleaseAsync(context.Log.ReservationId);
        return context.Compensated();
    }
}
```

当第 $N$ 个节点的 `Execute` 返回 `Faulted` 时，框架沿着消息中携带的历史路径，从第 $N-1$ 个节点自动逆序回调 `Compensate(TLog)`。

**选型与混用**：
- **状态机 Saga（生产占比 ~90%）**：状态落库，适合长周期异步等待、外部回调、超时调度与运维查询。
- **路由单（Routing Slip）**：无中心状态表，适合线性、短平快、动态拼装的批处理流水线。
- **上下级混用**：由 `MassTransitStateMachine` 作总控，在某个阶段组装并发射一张 Routing Slip，切入 `ExecutingSlip` 等待 `RoutingSlipCompleted` 或 `RoutingSlipFaulted` 事件后再继续主流程。

### 5.2 进程内通信：MassTransit Mediator

RabbitMQ 负责跨服务通信；如果同一个进程内也需要事件解耦，可以并行注册 `AddMediator`。

MassTransit Mediator 默认需要逐个手动 `AddConsumer<T>()`，可以通过程序集反射封装自动扫描注册：

```csharp
public static void AddMediatorConsumers(
    this IMediatorRegistrationConfigurator configurator,
    params Assembly[] assemblies)
{
    var types = assemblies
        .SelectMany(a => a.GetTypes())
        .Where(t => t is { IsClass: true, IsAbstract: false }
            && t.GetInterfaces().Any(i =>
                i.IsGenericType && i.GetGenericTypeDefinition() == typeof(IConsumer<>)))
        .Distinct();

    foreach (var type in types)
        configurator.AddConsumer(type);
}
```

**代码作用**：扫描指定程序集中所有非抽象的 `IConsumer<T>` 实现类并批量注册到 Mediator 容器，省去手工维护注册清单。调用方式：

```csharp
services.AddMediator(cfg =>
{
    cfg.AddMediatorConsumers(typeof(Program).Assembly);
    cfg.AddSagaStateMachine<NewsletterNotifySaga, NewsletterEmailSagaData>()
        .EntityFrameworkRepository(r => { r.ExistingDbContext<AppDbContext>(); r.UsePostgres(); });
});
```

### 5.3 其他跨服务编排方案：Temporal.io

若业务流程分支极多、手写状态机转移表维护成本高，可采用 **Temporal.io** 等持久化执行引擎（Durable Execution）。它允许用常规 C# `async/await` 与 `try / catch` 编写长流程与逆序补偿，底层通过事件溯源（Event Sourcing）持久化每一步结果，进程崩溃重启后可从断点精确恢复。

---

## 六、复盘自检与参考资料

### 主动回忆自检
1. 为什么在启用 MassTransit EF Core Outbox 后，业务代码注入 `IBus` 会破坏原子性，必须注入 `IPublishEndpoint`？
2. `OutboxState` 的 `FOR UPDATE SKIP LOCKED` 与 `LastSequenceNumber` 各自解决了什么问题？
3. 消费端 `InboxState` 为什么要区分 `Consumed` 和 `Delivered` 两个时间戳？
4. 为什么支付失败时，状态机不能直接从 `ProcessingPayment` 跳转到 `Final`？
5. 在网络乱序场景下，空回滚和防悬挂是如何配合防止库存被永久锁死的？

### 参考资料
- 《微服务架构设计模式》（Chris Richardson）第 4 章《使用 Saga 管理事务》：协同式 vs 编排式 Saga、语义锁与并发隔离对策。
- GitHub 官方示例：`MassTransit/Sample-Twitch`、`MassTransit/Sample-Library`（完整演示 `MassTransitStateMachine` + `EntityFrameworkRepository` + `Transactional Outbox` + `Courier Routing Slip`）。
