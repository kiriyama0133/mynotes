---
date: 2026-08-05
tags:
  - architecture
  - csharp
  - genocs
  - ddd
---

> 本文以基于 **Genocs** 工具链的 `Genocs.CleanArchitecture.Template` 为蓝本，按照**自顶向下（全局架构 → 核心领域 → 读写双路径 → 基础设施与跨服务通信 → 工程治理）**的顺序，循序渐进地拆解一个现代 .NET Clean Architecture + DDD + CQRS 项目是如何落地的。

---

## 一、全局架构与依赖法则

在传统三层架构（Controller → Service → DAO）中，随着业务复杂度上升，通常会遇到三个结构性问题：

1. **持久化与领域耦合**：实体类直接承载 ORM 特性与外键字段，表结构或 ORM 变更会直接波及业务逻辑。
2. **贫血模型与规则分散**：实体仅包含属性，业务校验分散在各个 Service 中，调用方容易绕过约束直接修改状态。
3. **读写模型耦合**：复杂查询与事务写入共用同一套 ORM 实体与变更追踪机制，既增加内存开销，又容易引发锁竞争。

**Clean Architecture + DDD + CQRS** 的核心思路，是通过**依赖倒置原则（DIP）将易变的外部基础设施（HTTP、SQL Server、RabbitMQ）隔离在外层，使核心领域模型不依赖任何外部框架。

### 1.1 分层与依赖法则（Dependency Rule）

源码依赖箭头**只能从外向内指**，内圈永远不知道外圈的存在：

```mermaid
flowchart TB
    subgraph Outer["外圈：入口与宿主（Composition Root）"]
        WebApi["WebApi（HTTP Controller / Presenter / DI 组装）"]
        Worker["Worker（后台消息消费者进程）"]
    end

    subgraph Infra["基础设施层（Infrastructure）"]
        EF["EF Core + SQL Server（写侧持久化 / Outbox）"]
        Dapper["Dapper 原生 SQL（读侧高速查询）"]
        Bus["Rebus / MassTransit + Refit / Polly（通信）"]
    end

    subgraph App["应用编排层（Application）"]
        UC["Use Cases（Deposit / Withdraw / GetAccountDetails）"]
        Ports["抽象契约（IAccountRepository / IAccountQueries / IUnitOfWork / IOutputPort）"]
    end

    subgraph Core["领域核心层（Domain —— 零外部依赖）"]
        Agg["聚合根（Account / Customer）"]
        VO["值对象（PositiveMoney / SSN / Name）"]
        Factory["领域工厂契约（IEntityFactory）"]
    end

    WebApi --> App
    WebApi --> Infra
    Worker --> App
    Worker --> Infra
    Infra --> App
    Infra --> Core
    App --> Core
```

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1794489788406-fzegrasu.webp)

| 层级 | 核心职责 | 允许依赖 | 严禁出现 |
| :--- | :--- | :--- | :--- |
| **Domain（领域层）** | 聚合根、实体、值对象、业务不变量、领域事件 | 仅语言基础库与极薄的 `Genocs.Common` 抽象 | EF Core、SQL、HTTP、外键字段、第三方 SDK |
| **Application（应用层）** | 用例编排（Use Case）、输入/输出端口、仓储与查询接口 | 仅 `Domain` | 具体数据库驱动、ASP.NET Core `Controller`/`HttpContext` |
| **Infrastructure（基础设施层）** | 仓储实现、Dapper 查询实现、DbContext、消息总线、弹性 HTTP | `Application`、`Domain` 及各类外部驱动 | 核心业务规则判断 |
| **WebApi / Worker（宿主层）** | 协议适配（HTTP / MQ 消费）、Presenter 视图组装、DI 组合根 | 所有层（仅用于装配依赖） | 直接操作 `DbContext` 或编写业务计算逻辑 |

### 1.2 快速脚手架初始化

模板基于 `dotnet new` 分发，按需选择用例规模、消息总线与数据库即可生成完整骨架：

```shell
# 安装 / 更新模板（.NET 7+）
dotnet new install Genocs.CleanArchitecture.Template

# 生成项目
dotnet new gnx-cleanarchitecture --name "dddotNet" -o "./dddotNet"
```

| 常用参数 | 可选值 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `-uc, --use-cases` | `full` / `basic` / `readonly` | `full` | 完整钱包读写 / 基础开户 / 纯只读 |
| `-sb, --service-bus` | `rebus` / `masstransit` / `azureservicebus` / `nservicebus` | `rebus` | 异步消息总线实现 |
| `-da, --database` | `sqlserver` / `mongodb` / `inmemory` | `sqlserver` | 持久化存储引擎 |

---

## 二、领域核心层（Domain）

Domain 层不依赖数据库与外部框架，核心由三个构件组成：值对象、聚合根、领域工厂。

### 2.1 值对象（Value Object）：以类型约束业务规则

领域层避免直接使用基础类型表达业务概念（Primitive Obsession）：
- 身份证号定义为 `SSN`，而非 `string`；
- 客户姓名定义为 `Name`，而非 `string`；
- 存取款金额定义为 `PositiveMoney`，而非 `decimal`（在构造函数中强制校验 `> 0`）。

只要一个 `PositiveMoney` 实例构造成功，其合法性即由类型保证，下游方法无需重复编写 `if (amount <= 0)` 校验逻辑。

### 2.2 聚合根（Aggregate Root）：不变量约束与事务边界

在贫血模型中，任意 Service 都可以直接修改 `account.Balance`，一旦业务规则变更（例如取款前校验余额、销户前校验余额为零），修改点会分散在多处代码。

DDD 要求**所有状态变更必须通过聚合根公开的领域方法执行**：

```csharp
namespace dddotNet.Domain.Accounts;

public class Account : IAccount
{
    public Guid Id { get; protected set; }
    public CreditsCollection Credits { get; protected set; } = new();
    public DebitsCollection Debits { get; protected set; } = new();

    public ICredit Deposit(IEntityFactory entityFactory, PositiveMoney amountToDeposit)
    {
        var credit = entityFactory.NewCredit(this, amountToDeposit, DateTime.UtcNow);
        Credits.Add(credit);
        return credit;
    }

    public IDebit? Withdraw(IEntityFactory entityFactory, PositiveMoney amountToWithdraw)
    {
        // 不变量守护：禁止透支，规则只存在于聚合根内部这一处
        if (GetCurrentBalance().LessThan(amountToWithdraw))
            return null;

        var debit = entityFactory.NewDebit(this, amountToWithdraw, DateTime.UtcNow);
        Debits.Add(debit);
        return debit;
    }

    public bool IsClosingAllowed() => GetCurrentBalance().IsZero();

    public Money GetCurrentBalance()
        => Credits.GetTotal().Subtract(Debits.GetTotal());
}
```

聚合根同时承担两重角色：
1. **业务不变量边界**：余额永远由流水计算得出，透支与非零余额销户在源头被拦截。
2. **数据库事务边界**：一个聚合根的一次状态变更（账户 + 新增流水 + 领域事件）对应一个本地 ACID 事务，要么全部成功，要么全部回滚。

### 2.3 `IEntityFactory` 的设计意图与工程权衡

注意上面 `Account.Deposit(IEntityFactory entityFactory, ...)` 的参数——为什么聚合根不直接 `new Credit(...)`，而是要传入一个抽象工厂？

```csharp
public interface IEntityFactory
{
    ICustomer NewCustomer(SSN ssn, Name name);
    IAccount NewAccount(ICustomer customer);
    ICredit NewCredit(IAccount account, PositiveMoney amountToDeposit, DateTime transactionDate);
    IDebit NewDebit(IAccount account, PositiveMoney amountToWithdraw, DateTime transactionDate);
}
```

- **模板的设计动机（持久化无知，Persistence Ignorance）**：

  领域层的 `Domain.Credit` 不包含数据库外键字段（如 `AccountId`）；基础设施层通过派生类 `SQLServer.Credit : Domain.Credit` 补充 `AccountId` 外键与 ID 生成逻辑。为了让领域层在不引用基础设施类的前提下实例化持久化子类，模板定义了 `IEntityFactory`，运行时由 DI 容器注入 `SQLServer.EntityFactory`。

- **工程权衡**：

  在多数 .NET 项目中，每次调用领域方法都传入 `IEntityFactory` 会增加接口复杂度。现代 EF Core 支持**影子属性（Shadow Property）**，可在不向领域模型添加外键属性的情况下由 ORM 维护外键，无需额外编写持久化派生类与实体工厂：

```csharp
// 在 DbContext 的 OnModelCreating 中用 Fluent API 维护外键，Domain 层完全零污染
modelBuilder.Entity<Account>(b =>
{
    b.ToTable("Account");
    b.HasMany(a => a.Credits)
     .WithOne()
     .HasForeignKey("AccountId"); // 影子外键，仅存在于数据库映射层
});
```

> **学习要点**：理解 `IEntityFactory` 背后“解耦领域对象创建与持久化细节”的**思想**，但在实际业务选型时优先使用 EF Core 影子属性来降低复杂度。

---

## 三、应用编排层（Application）：端口适配与垂直切片

Domain 层负责定义业务规则与不变量，不负责数据加载、事务提交与协议响应。用例流程编排由 **Application 层的 Use Case** 负责。

### 3.1 Input / Output Port（输入输出端口模式）

本模板没有让 Use Case 直接 `return DepositOutput`，而是采用了严格的 **Port + Presenter** 模式：

```mermaid
sequenceDiagram
    autonumber
    participant Client as HTTP Client
    participant Ctrl as AccountsController
    participant UC as Deposit (IUseCase)
    participant Agg as Account (聚合根)
    participant Pres as DepositPresenter (IOutputPort)

    Client->>Ctrl: PATCH /api/v1/accounts/deposit
    Ctrl->>UC: ExecuteAsync(DepositInput)
    UC->>Agg: account.Deposit(factory, amount)
    UC->>Pres: _outputHandler.Default(DepositOutput)
    Note right of Pres: 将领域输出转换为 HTTP 200 ViewModel
    Ctrl-->>Client: return _presenter.ViewModel
```

- **Controller 极薄**：只做协议反序列化与值对象构造，不写一行 `if/else` 业务分支。
- **Use Case 与传输协议解耦**：通过 `IOutputPort` 推送结果（`Default` / `Error` / `NotFound`），同一套用例代码无需任何修改，就可以被 REST API、gRPC、CLI 甚至单元测试直接驱动。

```csharp
[ApiVersion("1.0")]
[Route("api/v1/[controller]")]
[ApiController]
public sealed class AccountsController(
    IUseCase<DepositInput> depositUseCase,
    DepositPresenter presenter) : ControllerBase
{
    [HttpPatch("Deposit")]
    public async Task<IActionResult?> DepositAsync([FromBody][Required] DepositRequest request)
    {
        var input = new DepositInput(request.AccountId, new PositiveMoney(request.Amount));
        await depositUseCase.ExecuteAsync(input);
        return presenter.ViewModel;
    }
}
```

### 3.2 跨层边界模型隔离（Request / Input / Output / Response）

同一笔存款请求会依次经过 4 种模型，而不是复用同一个 DTO：

| 模型 | 所属层 | 职责 |
| :--- | :--- | :--- |
| `DepositRequest` | WebApi | 承接 HTTP JSON 反序列化与基础格式校验（如 `[Required]`） |
| `DepositInput` | Application | 携带领域值对象（如 `PositiveMoney`），作为用例的强类型输入 |
| `DepositOutput` | Application | 用例执行结果的纯领域数据投影，不含 HTTP 状态码 |
| `DepositResponse` | WebApi（Presenter） | 面向外部调用方的响应契约，与具体接口版本绑定 |

分层映射的目的在于隔离变化：外部 HTTP 字段增删或版本演进只影响 `WebApi` 与 `Presenter`，不会波及 `Application` 与 `Domain`。

### 3.3 架构红线：禁止用例之间互相调用

每个 Use Case 必须是一条**独立的垂直业务切片**，严禁 `UseCaseA` 注入并调用 `UseCaseB`：
1. **OutputPort 串流风险**：`UseCaseB` 内部调用 `_outputHandler.Default(...)` 会直接污染或覆盖 `UseCaseA` 的输出流，导致 Presenter 产出错误的 `ViewModel`。
2. **事务边界失控**：每个用例各自调用 `UnitOfWork.SaveAsync()`，嵌套调用会导致内层提前提交、外层失败无法回滚。
3. **正确复用方式**：多个用例共享的领域逻辑下沉到 **Domain Service** 或 **聚合根方法**；共享的跨服务通知通过 **领域事件** 异步触发。

---

## 四、写路径拆解（Command Side）：强一致事务闭环

在 Clean Architecture + DDD 中，写操作（存款、取款、开户、销户）遵循标准的事务执行流程。以 `Deposit.cs` 为例：

```csharp
public sealed class Deposit(
    IEntityFactory entityFactory,
    IOutputPort<DepositOutput> outputHandler,
    IAccountRepository accountRepository,
    IUnitOfWork unitOfWork,
    IServiceBusClient serviceBus) : IUseCase<DepositInput>
{
    public async Task ExecuteAsync(DepositInput input, CancellationToken cancellationToken = default)
    {
        // 1. 通过仓储加载完整聚合根（含历史流水）
        var account = await accountRepository.GetAsync(input.AccountId, cancellationToken);
        if (account is null)
        {
            outputHandler.Error($"The account {input.AccountId} does not exist or is already closed.");
            return;
        }

        // 2. 交由聚合根执行领域决策（用例本身不做业务计算）
        var credit = account.Deposit(entityFactory, input.Amount);

        // 3. 将状态变更纳入 EF Core ChangeTracker（此时尚未提交事务）
        await accountRepository.UpdateAsync(account, credit, cancellationToken);

        // 4. 发布集成事件（借助 Outbox，仅写入同一 DbContext 的 Outbox 表，未发网络请求）
        await serviceBus.PublishEventAsync(
            new DepositCompleted { AccountId = input.AccountId, Amount = input.Amount.ToMoney().ToDecimal() },
            cancellationToken);

        // 5. UnitOfWork 统一提交本地 ACID 事务（业务数据 + Outbox 消息原子落盘）
        await unitOfWork.SaveAsync(cancellationToken);

        // 6. 驱动输出端口，由 Presenter 渲染视图模型
        outputHandler.Default(new DepositOutput(credit, account.GetCurrentBalance()));
    }
}
```

### 4.1 工作单元（Unit of Work，`IUnitOfWork`）

在 DDD 与 Clean Architecture 中，**Repository 负责集合语义的对象读写，Unit of Work 负责事务边界的统一提交**，二者职责明确分离：

1. **仓储不负责提交**：`IAccountRepository.AddAsync / UpdateAsync / DeleteAsync` 只将实体变更登记到 `DbContext.ChangeTracker`，内部不调用 `SaveChangesAsync()`。
2. **统一事务提交点**：`IUnitOfWork` 作为单次用例中唯一的提交入口。当一个用例同时操作多个仓储（如开户时同时写入 `ICustomerRepository`、`IAccountRepository` 以及 Outbox 事件表）时，所有仓储在同一个 DI `Scoped` 生命周期内共享同一个 `GenocsContext` 实例，最终由 `IUnitOfWork.SaveAsync()` 在单个数据库事务中原子提交。

```csharp
// Application 层定义抽象契约，不依赖 EF Core
public interface IUnitOfWork
{
    Task<int> SaveAsync(CancellationToken cancellationToken = default);
}

// Infrastructure 层基于 EF Core DbContext 实现
public sealed class UnitOfWork(GenocsContext context) : IUnitOfWork, IDisposable
{
    public Task<int> SaveAsync(CancellationToken cancellationToken = default)
        => context.SaveChangesAsync(cancellationToken);

    public void Dispose() => context.Dispose();
}
```

**工程约束**：
- **生命周期必须为 `Scoped`**：保证同一次请求内的所有仓储与 `UnitOfWork` 持有同一个 `DbContext` 实例；若误注册为 `Transient`，各仓储会拿到不同连接上下文，事务原子性失效。
- **不在事务内混入外部同步 I/O**：外部 HTTP 调用（如第三方支付、发邮件）不受本地数据库事务管理，应通过 Outbox 移出本地事务之外异步执行。

### 4.2 领域事件（Domain Events）与集成事件（Integration Events）

模板中同时出现了聚合根的 `DomainEvents` 与 `Contracts.Events.DepositCompleted`，两者定位不同：

| 维度 | 领域事件（Domain Event） | 集成事件（Integration Event） |
| :--- | :--- | :--- |
| **传播范围** | 当前服务进程内（同一限界上下文） | 跨进程 / 跨微服务（不同限界上下文） |
| **定义位置** | `Domain` 层 | 独立的 `Contracts` 契约项目 |
| **传递机制** | 进程内中介者同步或提交前分发 | `IServiceBusClient` + Outbox + MQ 异步投递 |
| **一致性语义** | 通常与当前聚合变更处于同一本地事务 | 最终一致性（至少一次投递 + 消费端幂等） |

### 4.3 事务性发件箱（Transactional Outbox）

观察 `Deposit` 用例的第 4 步与第 5 步：如果直接向 RabbitMQ 发布消息再提交数据库事务，当数据库因网络异常或约束冲突发生回滚时，会出现**消息已发出但数据库未落库**的双写不一致问题；反之，若先提交数据库再发消息，则可能出现**落库成功但消息丢失**。

引入 **Transactional Outbox** 后：
- `PublishEventAsync` 只是往同一个数据库的 `OutboxMessage` 表插入一行待发记录；
- `UnitOfWork.SaveAsync()` 在**同一个本地事务**里同时提交业务表与 `OutboxMessage` 表；
- 后台中继线程异步轮询 Outbox 表投递到 MQ（配合消费者幂等处理实现至少一次投递）。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1794489749259-ot45q776.webp)

> 完整 Outbox 机制与跨微服务细节可参阅：[[MassTransitService收件箱模式和跨微服务]]。

### 4.4 并发写控制（乐观并发与 `RowVersion`）

在账户余额这类高竞争写场景下，仅靠聚合根内的余额校验无法阻止并发超扣：若两个取款请求同时读到余额 100 并各取 80，两个请求都会通过内存校验，最终导致余额变为 -60（丢失更新 / Lost Update）。

在 EF Core + SQL Server 中，标准做法是在聚合根主表上增加并发令牌（`byte[] RowVersion` 配合 `IsRowVersion()`）：
- EF Core 在生成更新语句时会自动附加版本号条件：`UPDATE Account SET ... WHERE Id = @id AND RowVersion = @originalVersion`；
- 若并发请求已先一步修改该行，受影响行数为 0，EF Core 抛出 `DbUpdateConcurrencyException`，由上层按业务策略决定重试或返回 `409 Conflict`。

---

## 五、读路径拆解（Query Side）：CQRS 读写分离演进

**领域模型与聚合根仅用于约束写操作的不变量。** 读操作不修改业务状态，无需加载完整聚合树进入 EF Core `ChangeTracker`。若读操作仍经过仓储与聚合根，会带来不必要的对象分配、追踪开销与锁竞争。

因此在 .NET 工程中常见做法是：**写路径使用 EF Core + 聚合根，读路径使用 Dapper + 只读 DTO**。

```mermaid
flowchart TD
    DB[("SQL Server 数据库")]

    subgraph WritePath["写路径（Command Side）"]
        direction TB
        W1["技术栈：EF Core + Outbox"]
        W2["模型：富领域聚合根（Account）"]
        W3["流程：加载聚合 → 规则校验 → 产生流水 → 事务提交"]
        W1 --- W2 --- W3
    end

    subgraph ReadPath["读路径（Query Side）"]
        direction TB
        R1["技术栈：Dapper 原生 SQL"]
        R2["模型：扁平只读 DTO（record）"]
        R3["流程：单次复合查询 → 流式反序列化 → 直接返回"]
        R1 --- R2 --- R3
    end

    WritePath -->|"写事务：行锁、强一致"| DB
    DB -->|"读查询：WITH NOLOCK、零追踪"| ReadPath

    style WritePath fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    style ReadPath fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
```

### 5.1 应用代码级读写分离（第一阶段：单库即可落地）

读用例 `GetAccountDetails` 完全绕过 `IAccountRepository` 与 `Account` 聚合根，直接依赖只读查询端口 `IAccountQueries`：

```csharp
public sealed class GetAccountDetails(
    IOutputPort outputHandler,
    IAccountQueries accountQueries) : IUseCase<GetAccountDetailsInput>
{
    public async Task ExecuteAsync(GetAccountDetailsInput input, CancellationToken cancellationToken = default)
    {
        var dto = await accountQueries.GetAccountDetailsAsync(input.AccountId, cancellationToken);
        if (dto is null)
        {
            outputHandler.NotFound($"The account {input.AccountId} does not exist.");
            return;
        }

        var transactions = dto.Transactions
            .Select(t => new Transaction(t.Description, t.Amount, t.TransactionDate))
            .ToList();

        outputHandler.Default(new GetAccountDetailsOutput(dto.AccountId, dto.CurrentBalance, transactions));
    }
}
```

底层 `AccountQueries` 利用 Dapper 的三个特性把读取开销压到极低：
1. **单次复合查询（`QueryMultipleAsync`）**：把“查账户是否存在”和“查合并后的存取款流水”拼在一次网络往返中完成。
2. **`WITH (NOLOCK)` 消除读写阻塞**：避免写事务的排他锁（X 锁）卡住高频查询（需结合业务容忍度使用，强一致账务对账场景慎用）。
3. **零 `ChangeTracker` 开销**：直接流式反序列化为只读 `record`，并保留 `IsRelational()` 分支平滑兼容 InMemory 单元测试。

```csharp
public sealed class AccountQueries(GenocsContext context) : IAccountQueries
{
    public async Task<AccountDetailsDto?> GetAccountDetailsAsync(
        Guid accountId,
        CancellationToken cancellationToken = default)
    {
        if (!context.Database.IsRelational())
            return await GetInMemoryFallbackAsync(accountId, cancellationToken);

        const string sql = """
            SELECT a.Id AS AccountId FROM Account a WITH (NOLOCK) WHERE a.Id = @AccountId;

            SELECT 'Credit' AS Description, Amount, TransactionDate FROM Credit WITH (NOLOCK) WHERE AccountId = @AccountId
            UNION ALL
            SELECT 'Debit'  AS Description, Amount, TransactionDate FROM Debit  WITH (NOLOCK) WHERE AccountId = @AccountId
            ORDER BY TransactionDate ASC;
            """;

        var conn = context.Database.GetDbConnection();
        if (conn.State != ConnectionState.Open) await conn.OpenAsync(cancellationToken);

        using var multi = await conn.QueryMultipleAsync(
            new CommandDefinition(sql, new { AccountId = accountId }, cancellationToken: cancellationToken));

        if (await multi.ReadSingleOrDefaultAsync<Guid?>() is null) return null;

        var rows = (await multi.ReadAsync<RawTransactionRecord>()).ToList();
        var balance = rows.Sum(r => r.Description == "Credit" ? r.Amount : -r.Amount);
        var items = rows.Select(r => new TransactionItemDto(r.Description, r.Amount, r.TransactionDate)).ToList();

        return new AccountDetailsDto(accountId, balance, items);
    }

    private sealed record RawTransactionRecord(string Description, decimal Amount, DateTime TransactionDate);
}
```

### 5.2 架构演进：物理主从分离与异构读模型投影

因为接口已经在代码层拆成了 `IAccountRepository`（写）与 `IAccountQueries`（读），后续扩展**用例层一行代码都不用改**：

- **第二阶段（物理主从分离）**：在 `appsettings.json` 配置 `MasterConnection`（写库）和 `SlaveConnection`（只读从库），DI 组装时让 `GenocsContext` 走主库、`AccountQueries` 走从库即可。
- **第三阶段（异构读模型投影）**：Worker 监听 Outbox 发出的 `DepositCompleted` 事件，把组装好的账户宽表实时写入 **Redis**（毫秒级读取）或 **Elasticsearch**（复杂检索），彻底释放关系型数据库读压力。
- **应对主从延迟 / 最终一致性**：用户刚存完 100 元刷新页面如果读到旧副本，常见解法有三类：
  1. **写后回传**：写接口直接返回最新 `CurrentBalance`，前端用返回值局部更新；
  2. **短时粘滞读主**：写后几秒内对当前用户/账户的读请求路由到主库；
  3. **版本号校验**：读模型带聚合版本号，客户端按版本判断是否需要等待同步。

---

## 六、基础设施层（Infrastructure）：持久化适配与组合根

面向对象模型（聚合根、值对象）与关系型数据库（二维表）之间存在**对象-关系阻抗失配（Object-Relational Impedance Mismatch）**。Infrastructure 层负责在两者之间完成映射与适配。

### 6.1 持久化映射机制

1. **持久化适配子类**：在 `Infrastructure.PersistenceLayer.SQLServer` 中继承领域模型，补充物理外键 `CustomerId` 与用于从数据库水合（Rehydrate）流水集合的 `Load()` 方法：
   ```csharp
   public class Account : Domain.Accounts.Account
   {
       public Guid CustomerId { get; protected set; }
       protected Account() { }

       public Account(ICustomer customer)
       {
           Id = Guid.NewGuid();
           CustomerId = customer.Id;
       }

       public void Load(IList<Credit> credits, IList<Debit> debits)
       {
           Credits = new CreditsCollection(); Credits.Add(credits);
           Debits = new DebitsCollection();   Debits.Add(debits);
       }
   }
   ```
2. **值对象映射（`ValueConverter`）**：SQL Server 只认 `DECIMAL(18,2)`，不认 `PositiveMoney`，通过 `HasConversion` 透明互转：
   ```csharp
   modelBuilder.Entity<Credit>()
       .Property(b => b.Amount)
       .HasConversion(
           v => v.ToMoney().ToDecimal(), // 写入：领域值对象 → decimal
           v => new PositiveMoney(v));   // 读出：decimal → 领域值对象
   ```
3. **仓储只管追踪，事务归 `UnitOfWork`**：`AccountRepository` 的 `AddAsync` / `UpdateAsync` / `DeleteAsync` **一律不调用 `SaveChangesAsync()`**，只把变更挂入 `DbContext` 的 `ChangeTracker`。这样无论是存款还是销户（同时删流水、删账户、写 Outbox 事件），都由 `IUnitOfWork.SaveAsync()` 在同一个事务中原子提交。

### 6.2 组合根（Composition Root）与数据库韧性

在 `WebApi` 的扩展方法 `SQLServerInfrastructureExtensions.cs` 中，所有抽象接口被统一绑定到 SQL Server 实现（**依赖倒置的最终闭环**——未来换 PostgreSQL 只需替换这一处注册）：

```csharp
services.AddScoped<IEntityFactory, EntityFactory>();
services.AddScoped<IUnitOfWork, UnitOfWork>(); // Scoped：单次 HTTP 请求共享同一事务上下文
services.AddScoped<IAccountRepository, AccountRepository>();
services.AddScoped<ICustomerRepository, CustomerRepository>();

services.AddDbContext<GenocsContext>(options =>
    options.UseSqlServer(
        configuration.GetConnectionString("DefaultConnection"),
        b =>
        {
            b.MigrationsAssembly("dddotNet.Infrastructure");
            b.EnableRetryOnFailure(); // 瞬时网络抖动自动重试
        }));
```

这里的三个工程细节值得特别注意：
1. **`EnableRetryOnFailure` 与 `ExecutionStrategy` 必须成对使用**：开启连接重试后，任何手动迁移或显式事务都必须包在 `context.Database.CreateExecutionStrategy().Execute(...)` 内，否则 EF Core 会抛出策略冲突异常。
2. **Scoped `UnitOfWork` 切忌包裹外部 HTTP 调用**：如果在一个 `UnitOfWork` 事务里先调第三方支付 API、再 `SaveChangesAsync()`，第三方成功但本地落库失败就会产生账实不符——外部副作用应拆到 Outbox 异步处理。
3. **启动自动迁移 vs CI/CD 独立迁移**：模板在启动时用 `MigrationLock` 防止多线程并发跑 `Database.Migrate()`，这仅适合本地开发或单机演示。**生产环境多副本部署时，应禁用启动自动迁移**，改为在 CI/CD 流水线中通过 `dotnet ef database update` 或迁移包（Migration Bundle）独立执行。

---

## 七、跨服务通信：异步事件总线与同步弹性 HTTP

分布式系统中的跨进程通信通常分为异步事件驱动与同步 HTTP 调用两类：

### 7.1 异步通信（事件驱动解耦）：Service Bus + Worker

- **作用**：WebApi 仅完成核心事务落库并快速返回；发邮件、风控审计、积分入账、读模型更新等非核心耗时操作交由独立进程 `dddotNet.Worker` 异步消费，实现服务解耦与流量削峰。
- **技术选型**：模板支持 `Rebus`（轻量、接入 `Rebus.RabbitMq`）、`MassTransit` 或 `Azure.Messaging.ServiceBus`，用例层只依赖抽象接口 `IServiceBusClient`。

```csharp
// dddotNet.Worker 独立消费进程
public class RegistrationCompletedHandler(ILogger<RegistrationCompletedHandler> logger)
    : IHandleMessages<RegistrationCompleted>
{
    public Task Handle(RegistrationCompleted message)
    {
        logger.LogInformation("开户成功，异步执行欢迎邮件与风控检查，CreditId: {CreditId}", message.CreditId);
        return Task.CompletedTask;
    }
}
```

### 7.2 同步通信（实时远程调用）：Refit + Polly

当业务需要同步调用外部 REST 服务时，直接手写 `HttpClient` 存在样板代码多、缺少容错保护的问题。模板采用 **Refit + Polly** 组合：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1794489703830-ox3p23mc.webp)

- **Refit（声明式强类型客户端）**：像定义本地接口一样声明远程 API，编译期自动生成代理实现，彻底告别手拼 URL 与反序列化样板代码：
  ```csharp
  [Headers("Accept: application/json")]
  public interface IOrderApi
  {
      [Get("/orders")]
      Task<ApiResponse<PagedOrdersDto>> GetOrdersAsync(
          [AliasAs("page")] int pageIndex,
          [AliasAs("size")] int pageSize,
          CancellationToken cancellationToken = default);
  }
  ```
- **Polly（弹性策略）**：挂载在 `HttpClientFactory` 管道上，防止下游故障引发级联失败：
  - **超时（Timeout）**：为单次远程调用设置上限，防止慢请求耗尽线程池；
  - **重试（Retry + 指数退避 + 抖动）**：针对幂等请求与瞬时故障（5xx / 网络超时）自动重试；
  - **熔断（Circuit Breaker）**：下游持续失败时进入断路状态并快速失败（Fail-Fast），待恢复窗口后再试探放行。

---

## 八、工程化底座与生产治理

Clean Architecture 模板不仅关注代码分层，还内置了一整套开箱即用的生产治理工具链。

### 8.1 Genocs 组件分工

| 组件包 | 归属层级 | 核心职责 |
| :--- | :--- | :--- |
| `Genocs.Common` | Domain / Contracts | 实体、聚合根基类、CQRS 事件/命令契约、通用扩展 |
| `Genocs.Logging` | WebApi / Worker | 结构化日志（Serilog 封装）、统一日志字段与上下文关联 |
| `Genocs.Telemetry` | WebApi / Worker | OpenTelemetry 链路追踪（Traces）与指标收集（Metrics） |
| `Genocs.WebApi.OpenApi` | WebApi | OpenAPI / Swagger 文档自动生成与多版本聚合展示 |

### 8.2 API 演进与灰度发布

- **API 多版本控制（`Asp.Versioning.Mvc.ApiExplorer`）**：通过 `[ApiVersion("1.0")]` 与路由 `/api/v1/...` 支持并行维护多个接口版本，避免破坏老客户端兼容。
- **功能开关（`Microsoft.FeatureManagement.AspNetCore`）**：将“代码部署”与“功能上线”解耦，支持按配置、时间窗口或用户比例灰度放量，出现异常可秒级关闭而无需回滚镜像。
- **报表导出（`EPPlus`）**：宿主层按需承载 Excel 等纯呈现/导出能力，不侵入领域层。

### 8.3 健康检查与可观测性

- **健康探针（`AspNetCore.HealthChecks.RabbitMQ` / `.Uris`）**：在 K8s 环境下区分两类探针：
  - **Liveness（`/health/live`）**：仅检查进程本身是否死锁/崩溃，不检查外部依赖（防止 RabbitMQ 抖动导致 K8s 误杀所有 Pod）；
  - **Readiness（`/health/ready`）**：检查 SQL Server、RabbitMQ 及关键下游 URI 是否就绪，未就绪时临时摘除流量。
- **云原生遥测（`Microsoft.ApplicationInsights.Kubernetes` + OpenTelemetry）**：自动附带 Pod / Node / Namespace 元数据，将 HTTP 入口、EF Core SQL、MQ 消费串联在同一条 `TraceId` 下。

### 8.4 全局代码质量与分层测试金字塔

- **编译期统一规范**：通过根目录 `Directory.Build.props` 向所有子项目统一注入 `Roslynator.Analyzers`（代码异味与性能建议）与 `StyleCop.Analyzers`（代码风格强制校验），无需在每个 `.csproj` 重复配置。
- **天然契合 Clean Architecture 的测试分层（xUnit）**：
  1. **Domain 单元测试（最快、最多）**：零 Mock、零数据库，直接 `new` 聚合根与值对象，验证所有业务不变量（如透支拦截、非零余额禁止销户）。
  2. **Application 用例测试**：Mock `IAccountRepository`、`IUnitOfWork`、`IOutputPort`，验证编排顺序、异常分支与事件发布。
  3. **Infrastructure / WebApi 集成测试**：使用 EF Core `InMemory` 或 `Testcontainers`（真实 SQL Server 容器），验证 `ValueConverter`、Dapper SQL 语法与完整 HTTP 端到端链路。

---

## 九、复盘与自检（Active Recall）

读完后可以合上笔记，试着用自己的话回答下面 5 个问题，检验是否真正掌握了这套架构的核心脉络：

1. **依赖法则**：为什么 `IAccountRepository` 定义在 `Application` 层，而实现放在 `Infrastructure` 层？如果反过来会破坏什么？
2. **聚合根 vs 读模型**：同样是查询余额，为什么 `Withdraw`（取款）必须通过 `IAccountRepository` 加载完整的 `Account` 聚合根，而 `GetAccountDetails`（查详情）却可以直接用 Dapper 绕过聚合根？
3. **一致性边界**：在 `Deposit` 用例中，如果去掉 Outbox，把 `PublishEventAsync` 写在 `SaveAsync` 之前或之后，分别会产生哪两种数据不一致？
4. **架构权衡**：模板用 `IEntityFactory` + 持久化派生类解决外键污染，现代 EF Core 还可以怎么用更轻量的方式达到同样效果？
5. **用例隔离**：为什么严禁 `UseCaseA` 直接调用 `UseCaseB`？如果两者的确有复用需求，应该把公共逻辑下沉到哪里？
