---
date: 2026-12-26
tags:
  - agent
  - llm
  - csharp
  - architecture
---
maf框架给我们提供了构建agent的基础设施和运行时能力，而不是一整套完整的业务框架，因此agent本身的运行方式和完整的业务框架需要开发者自己完成。在这个笔记主要讲解整洁架构在maf框架开发中的作用。

maf为我们提供的基础设施里包含：

| 能力               | 解决的问题               |
| ---------------- | ------------------- |
| Agent            | 定义 Agent 的身份、指令和行为  |
| Chat Client      | 与底层模型交互             |
| Tools            | 让 Agent 调用外部能力      |
| Middleware       | 在 Agent 执行链路中插入横切逻辑 |
| Workflow         | 编排多个 Agent 或执行步骤    |
| Streaming        | 以流式方式获取 Agent 输出    |
| Memory / Context | 为 Agent 提供上下文能力     |
这些能力可以解决agent系统里的通用技术问题，但不能决定工作流组织，agent和业务服务的隔离还有执行器是否是无状态等。设计到业务层面，我们需要整洁架构的指导。

## 整洁架构的拆分思路

我们进行分层的目的，是隔离不同变化原因。Agent 业务流程和业务规则是系统的核心，而 LLM SDK、Provider、存储、通信协议、Workflow Runtime 等属于外围技术机制。外围机制发生变化时，应尽可能通过适配器和抽象实现变化隔离，而不是让变化传播到核心业务逻辑。

**依赖倒置不是为了让所有东西都变成接口，而是为了让高层策略不依赖低层实现细节。**

如果一个实现本身稳定、没有替换需求，也没有必要为了形式上的整洁而增加抽象。agent的业务逻辑是唯一需要反复的修改的部分，围绕他的东西需要变化，但是修改他们的时候不应该导致业务逻辑需要修改。

就比如LLM SDK 和 provider、模型输出的不可靠性、存储、前端协议、业务规则。

分层如下：

```mermaid
flowchart TB
    N["Native / 3 文件<br/>Exports.cs（JSExport 门面 + 全部入参 DTO）<br/>RuntimeHost.cs（组合根 + Json 信封 + ErrorTranslator）<br/>Presentation/StreamEventPresenter（wire 映射）"]
    A["Application / 25 文件<br/>Abstractions（13 个接口文件）· Executors（4 组）· Workflows（4 策略）<br/>Pipeline（Runner/Factory/State/Persister）· Services（校验器 + 状态机）· Models · Instructions"]
    D["Domain / 2 文件<br/>AgentSession（聚合根 + 不变量）<br/>DomainException（5 种异常类型）"]
    I["Infrastructure / 11 项<br/>AI/MafAgentRunner · Parsing · Context · Persistence · Messaging<br/>Workflows/Maf（适配器 + 上下文）· SqliteDb · McpToolManager"]

    N --> A
    N --> I
    A --> D
    A -. "只依赖接口，不引用实现" .-> I
    I --> A
    I --> D

```

整洁架构中Domain这个领域层不应该有任何的外部依赖，它不能依赖Application、Infrastructure、Presentaion等外层模块，也不依赖maf、native addon等具体技术实现，他可以使用.net的基础类库，但是其核心业务逻辑不应该建立在外部框架之上。

从我们的设计上来说，我们应该把Agent应用中的核心业务概念从MAF、数据库和Native Addon中剥离出来，比如说Agent的会话：

```cs
public sealed class AgentSession
{
    public Guid Id { get; }
    public string ProjectId { get; }
    public string Title { get; private set; }
    public string ModelId { get; private set; }
    public int LastSequence { get; private set; }
    public SessionStatus Status { get; private set; }
    public bool IsPinned { get; private set; }
}
```

业务代码不能随意的new获取，应该从统一入口获得，这样可以确保新建的会话始终执行projectId的校验；默认的标题处理和长度校验等：

```cs
public static AgentSession Create(
    string? projectId,
    string? title,
    string? modelId)
```

还有记录Token使用量的值对象：

```cs
public sealed record TokenUsage(
    int InputTokens,
    int OutputTokens,
    int CachedInputTokens = 0,
    int ReasoningTokens = 0)
```

还有图片的多模态信息也放在了这里，编码则放在基础设施层里。

应用层主要是用于去实现业务流程的地方，我们看一下就能知道maf的具体的执行流程和类型。现在可以看看Abstractions看看依赖倒置的实现。这里要解决的问题是如何定义可复用无状态的工作流执行器，怎么让执行器在不同的工作流里可以共享运行器的状态；怎么去隔离Agent的执行引擎；怎么隔离流式事件发布、上下文裁剪等运行时能力；

这个部分的设计就是让Application决定业务流程如何运行，让基础设施决定这些能力具体如何实现。

### Workflow相关

我们要解决执行器和工作流框架的耦合的话，就需要设计入口和出口标记，它们不会负责传输数据、运行时的分发、序列化、创建执行器、管理工作流的生命周期。它们的作用是配合泛型约束：

```cs
public interface IWorkflowExecutor<in TInput, TOutput>
    where TInput : IInputType
    where TOutput : IOutputType
```

让编译器约束 Executor 的输入输出类型。

```cs
public interface IInputType
{
}

public interface IOutputType
{
}
```

>只有明确声明为 Workflow 输入或输出的类型，才能进入统一的 Executor 执行契约。如果某个类型没有实现 `IInputType`，就不能作为 `IWorkflowExecutor` 的输入参数。

例如：

```cs
public sealed record BuildPlanInput(
    IReadOnlyList<IAgentTool> ReadOnlyTools,
    int MaxRounds) : IInputType;

public sealed record BuildPlanOutput(
    PlanProposalDto Proposal) : IOutputType;
```


它不是为了运行时多态，而是为了建立统一的类型边界。

`IWorkflowExecutor<TInput, TOutput>` 这个是我们的工作流里的执行器，具有强类型的输入输出，每个执行器不需要使用object、字典或者动态类型传递业务数据；因为没有状态，所以没有要求执行器去保存本次的执行的状态；

```cs
public interface IWorkflowExecutor<in TInput, TOutput>
    where TInput : IInputType
    where TOutput : IOutputType
{
    ValueTask<TOutput> ExecuteAsync(
        TInput input,
        IWorkflowExecutionContext context,
        CancellationToken cancellationToken);
}
```

```cs
public sealed class SynthesizeExecutor(
    IAgentRunner agentRunner,
    IChatEventPublisher eventPublisher)
    : IWorkflowExecutor<SynthesizeInput, SynthesizeOutput>
{
}
```

这个 Executor 看起来没有保存本次执行状态，但接口本身并没有禁止开发者这样写：

```
public sealed class SomeExecutor
{
    private PlanProposalDto? _proposal;
}
```

因此，无状态不是由 `IWorkflowExecutor` 自动保证的，而是由设计规范和实现约束共同保证的。

通过依赖注入，执行数据通过 `input` 和 `context` 传递，因此，同一个 `SynthesizeExecutor` 实例可以被多个 Workflow 复用，而不需要在实例字段中保存每次执行的对话状态。

执行器也不需要依赖具体的工作流，他只知道自己需要什么输入；自己要执行什么操作；自己返回什么结果；自己需要什么运行上下文。它不知道是谁调用了自己，也不需要知道自己位于 Plan、Study 还是 Interview。

这就形成了一个很好的复用边界：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798294871107-uy1m30iv.webp)

这个是共享执行器的设计，workflow就只需要负责组合和编排，执行器去负责完成可以复用的业务操作。

这部分符合整洁架构中 Application Use Case 的设计方向。

`IWorkflowExecutionContext` 可以把运行期间的状态从执行器中分离开，

```cs
public interface IWorkflowExecutionContext
{
    ValueTask SetStateAsync<T>(
        string key,
        T value,
        CancellationToken cancellationToken);

    ValueTask<T?> GetStateAsync<T>(
        string key,
        CancellationToken cancellationToken);
}
```

这部分是无状态的执行器可以成立的关键，如果说Plan Workflow分为了两个状态：

```
BuildPlanExecutor
       |
       | 生成 PlanProposal
       v
等待用户审批（RequestPort）
       |
       v
ExecutePlanExecutor
       |
       | 读取 PlanProposal
       v
执行计划
```

两个 Executor 之间存在一个问题，如果`BuildPlanExecutor` 生成提案，如何传递给 `ExecutePlanExecutor`？

如果使用普通字段：

```cs
private PlanProposalDto? _proposal;
```

那么 Executor 就不再是无状态的了，而且多个 Workflow 并发执行时，共享 Executor 实例会导致数据串扰。

那么久使用另一种方式：

```cs
await context.SetStateAsync(
    WorkflowStateKeys.PlanProposal,
    proposal,
    cancellationToken);
```

后续节点再读取：

```cs
var proposal = await context.GetStateAsync<PlanProposalDto>(
    WorkflowStateKeys.PlanProposal,
    cancellationToken);
```

这意味着：

执行器实例就纯纯负责行为了，上下文只负责本次运行的数据，工作流负责定义节点之间的执行关系，这个职责划分是非常清晰的，我们定义`WorkflowStateKeys`：

```cs
public static class WorkflowStateKeys
{
    public const string SharedScope = "workflow";

    public const string PlanProposal = "PlanProposal";
    public const string StudyProposal = "StudyProposal";
    public const string StudyState = "StudyState";
    public const string InterviewSetupProposal = "InterviewSetupProposal";
    public const string InterviewState = "InterviewState";
    public const string ExecutionMetadata = "ExecutionMetadata";
}
```

这避免了各个 Executor 随意使用字符串作为状态键，降低了拼写错误和隐式约定带来的维护成本。**这里实际上形成了一个轻量的 Workflow 运行时状态协议。**

`IMafExecutorAdapter`执行器配置器，这部分非常值得讲，因为它是 Application 与 MAF Workflow 之间的桥梁。

```cs
using Microsoft.Agents.AI.Workflows;

public interface IMafExecutorAdapter
{
    ExecutorBinding Bind<TInput, TOutput>(
        IWorkflowExecutor<TInput, TOutput> executor,
        string nodeName,
        Func<TOutput, IWorkflowExecutionContext,
            CancellationToken, ValueTask>? onCompleted = null)
        where TInput : IInputType
        where TOutput : IOutputType;

    IWorkflowExecutionContext CreateStandaloneContext();
}
```

这个配置器的目标是把一个纯业务的执行器给转换为MAF可以识别到的workflow节点，对应的 Infrastructure 实现是：

`Infrastructure/Workflows/Maf/MafExecutorAdapter.cs`

内部可以接受maf的`IWorkflowContext`，可以把它包装成应用层的`IWorkflowExecutionContext`，调用`IWorkflowExecutor.ExecuteAsync()`，处理可选的完成回调，将业务输入输出映射为maf节点需要的类型，传播取消令牌。

如：

```cs
Func<TInput, IWorkflowContext, CancellationToken,
    ValueTask<TOutput>> handler = async (input, mafContext, ct) =>
{
    var execContext = new MafWorkflowExecutionContext(mafContext);

    var output = await executor.ExecuteAsync(input, execContext, ct);

    if (onCompleted is not null)
    {
        await onCompleted(output, execContext, ct);
    }

    return output;
};

return handler.BindAsExecutor(nodeName);
```

这段代码的架构意义非常明确：

```
Application Executor
        |
        v
IWorkflowExecutor
        |
        v
IMafExecutorAdapter
        |
        v
Infrastructure MafExecutorAdapter
        |
        v
MAF ExecutorBinding
```

因此，业务 Executor 不需要知道 MAF 的节点绑定方式。

### Agent的执行和模型编排

这一组决定Agent的执行引擎和业务模式之间的协作，`IAgentRunner` 用于隔离Agent的执行引擎。

```cs
public interface IAgentRunner
{
    IAsyncEnumerable<AgentRunUpdate> RunStreamingAsync(
        AgentRunRequest request,
        CancellationToken cancellationToken);
}
```

```cs
public sealed record AgentRunRequest(
    string AgentName,
    string? Instructions,
    IReadOnlyList<TurnMessage> Messages,
    int MaxRounds,
    Func<string, bool>? ToolFilter = null,
    int? TrailingMessageCap = null);
```

对应 Infrastructure 实现：

```cs
public sealed class MafAgentRunner(AgentBuilder agentBuilder)
    : IAgentRunner
```

`MafAgentRunner` 内部创建 `ChatClientAgent`，执行 MAF 的 `RunStreamingAsync`，再把文本增量转换为 `AgentRunUpdate`，因此 Application 中的 Executor 只依赖 `IAgentRunner`。

### `ChatClientAgent`

这里插入一下，讲一下`ChatClientAgent`，这个算是MAF为我们提供的一个面向对话模型的Agent运行时封装，不是底层的大语言模型，也不是简单的`ChatClient` 调用器。

它把模型交互、Agent 指令、工具调用以及多轮执行等能力组合起来，让开发者可以用一个统一的 Agent 抽象来运行对话式 Agent。

我们可以先将几个角色区分开来：

- **ChatClient**：负责与模型通信，发送消息并接收模型响应。
- **ChatClientAgent**：在 ChatClient 之上组织 Agent 的身份、指令、工具和执行行为。
- **Workflow**：负责把多个 Agent 或执行步骤组织成一个更大的业务流程。

`ChatClientAgent` 的职责有 Agent身份与行为定义：

```cs
var agent = new ChatClientAgent(
    chatClient,
    instructions: "You are a helpful assistant.",
    name: "ResearchAgent",
    description: "负责研究和分析任务",
    tools: tools
);
```

这些参数分别承担不同职责：

| 配置             | 作用                     |
| -------------- | ---------------------- |
| `chatClient`   | 指定底层模型通信客户端            |
| `instructions` | 定义 Agent 的角色、行为规则和任务要求 |
| `name`         | Agent 的身份标识            |
| `description`  | 描述 Agent 的用途和能力        |
| `tools`        | 提供 Agent 可以调用的工具       |
这里有一个重要区别：`instructions` 并不是让 Agent 获得了新的程序逻辑，而是把行为约束作为上下文提供给模型，由模型根据指令决定如何行动。

 **工具调用与自动执行**是 `ChatClientAgent` 很重要的一项能力。假设你给 Agent 注册了两个工具：

```cs
AITool[] tools =
[
    AIFunctionFactory.Create(SearchAsync),
    AIFunctionFactory.Create(ReadFileAsync)
];
```

模型可能返回一个工具调用请求，例如：

```
我需要先搜索相关资料。
调用 SearchAsync("MAF Workflow")
```

`ChatClientAgent` 所在的执行管线可以处理工具调用：

1. 将用户消息和可用工具描述发送给模型。
2. 模型决定是否调用工具。
3. 执行对应的 Function Tool。
4. 将工具执行结果交还模型。
5. 再次请求模型，让它根据工具结果继续推理。
6. 返回最终响应，或者继续下一轮工具调用。

履行的是harness的职责，因此，它不只是一次 `ChatClient` 请求，而是可以承载一个多轮的模型与工具交互过程。

需要注意：工具是否自动执行、是否需要审批，取决于具体工具调用管线和配置。不能因为注册了工具，就认为危险操作已经有审批保护。

他还参与多轮对话和会话历史，`ChatClientAgent` 可以与 Conversation / Session 机制配合，支持多轮对话。

例如：

```
Turn 1:
User: 帮我分析这个项目
Agent: 我先检查项目结构

Turn 2:
User: 那么 Application 层呢？
Agent: 根据之前的项目分析，Application 层……
```

第二轮不必重新把所有历史消息手动拼接到请求中。通过 `ChatHistoryProvider`，可以在执行时加载历史，并在执行后保存新的消息。

历史可以是内存存储，也可以接入服务管理的持久化机制。具体采用哪一种，需要看配置。

**Streaming 流式输出**

```cs
await foreach (var update in agent.RunStreamingAsync(
    messages,
    cancellationToken))
{
    // 处理流式更新
}
```

你可以逐步接收模型生成的内容，而不必等待整个响应完成，对于 Agent 来说，流式执行不仅意味着文本逐字输出，还可能涉及工具调用等过程中的更新。

这对项目很有价值：Infrastructure 中的 `MafAgentRunner` 可以消费 MAF 的流式结果，再转换为 Application 自己定义的 `AgentRunUpdate`，而不需要让业务 Executor 直接接触 MAF 的事件类型。

**Middleware 与 Context Provider** 是`ChatClientAgent` 不应该被低估的地方。提供了不同层次的扩展点：

| 扩展点                   | 介入位置         | 典型用途          |
| --------------------- | ------------ | ------------- |
| Agent Middleware      | Agent 整体执行入口 | 日志、验证、异常处理    |
| Context Provider      | 模型调用前后的上下文处理 | 历史加载、RAG、记忆注入 |
| ChatClient Middleware | 底层模型请求       | 请求修改、模型调用日志   |
| Function Middleware   | 工具执行过程       | 参数检查、权限审批     |

例如，你希望在模型执行前自动注入项目上下文，可以通过 Context Provider 实现，而不需要把这部分逻辑写进每一个 Executor，这实际上形成了一个分层的 Agent 执行管线。

 **Structured Output** 它也可以配合结构化输出能力，让模型按照指定的数据结构生成结果。

例如，你希望 Agent 返回：

```cs
public sealed record PlanProposal(
    string Summary,
    IReadOnlyList<PlanStep> Steps
);
```

那么可以利用结构化输出机制约束模型的输出格式，降低后续解析成本。不过要特别注意：**结构化输出只解决数据格式问题，不保证业务数据正确。** 

即使模型成功返回了一个符合 JSON Schema 的 `PlanProposal`，也仍然需要 Application 层的 Validator 检查业务规则。

可以把一次 `ChatClientAgent` 执行理解为下面这条管线：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798299893914-e456xuer.webp)

工具调用可能让 ChatClient Pipeline 重复执行多次，而不是一次模型请求就结束。上图是概念上的主要层次，实际执行细节由配置的 Middleware、Provider 和工具调用管线决定。

虽然提供了很多Agent Runtime能力，但他并不是完整的Agent的系统，业务workflow的编排、业务状态的持久化规则、业务权限与审批策略、跨workflow的业务复用、业务错误恢复与幂等全都需要应用自己去实现。

>特别注意：MAF 还有更高层的 Harness 能力，它可以在 `ChatClientAgent` 之上组合记忆、上下文压缩、审批、任务列表等功能。因此，不要把 Harness 提供的全部能力都归到基础 `ChatClientAgent` 身上。







```cs
public sealed class BuildPlanExecutor(
    IAgentRunner agentRunner,
    ILlmStructuredOutputParser parser,
    PlanProposalValidator validator)
    : IWorkflowExecutor<BuildPlanInput, BuildPlanOutput>
```

它不需要直接创建 `ChatClientAgent`。

这就是依赖倒置，我们的application定义了agent的执行能力，基础层面使用maf实现了agent的执行能力，还有一点，限制输出契约：

```cs
public readonly record struct AgentRunUpdate(string TextDelta);
```

业务节点只接收文本增量，不需要直接消费底层 Agent 的完整事件模型，这让 Agent 的内部实现可以更换，而不必让每一个 Executor 跟着变化。

```cs
public interface IAgentTurnRuntimeFactory
{
    Task<AgentTurnRuntime> CreateAsync(
        PreparedAgentTurn turn,
        string connectionId,
        int? requestedMaxRounds,
        int? requestedMaxContextTokens,
        IChatEventPublisher eventPublisher,
        CancellationToken cancellationToken);
}
```

返回：

```cs
public sealed record AgentTurnRuntime(
    string ModelId,
    AgentTurnState State,
    IAgentRunner AgentRunner,
    string? McpServerInstructions,
    IReadOnlyList<string> AvailableToolNames);
```

我们定义了运行时能力工厂和运行时句柄，RuntimeFactory不仅仅是对象工厂，还是agent turn的运行时环境装配的边界。

`MafTurnRuntimeFactory`

```cs
/// <summary>
/// 基础设施层回合运行期工厂：
/// 集中承担 IChatClient 构建、工具与 MCP 解析、MAF 中间件管道装配和 <see cref="IAgentRunner"/> 构造，
/// 使 <see cref="AgentTurnRunner"/> 彻底与 AI SDK / MAF 隔离。
/// </summary>
public sealed class MafTurnRuntimeFactory(
    IAiClientProvider clientProvider,
    IAiSettings aiSettings,
    IEnumerable<IAgentTool> serverTools,
    IClientToolBroker clientToolBroker,
    IChatMessageContextTrimmer defaultContextTrimmer,
    ITokenEstimator tokenEstimator,
    ILogger logger,
    IMcpToolProvider? mcpTools = null) : IAgentTurnRuntimeFactory
{
    private readonly AgentAgentFactory _agentFactory = new(
        serverTools.ToList(),
        clientToolBroker,
        mcpTools,
        defaultContextTrimmer,
        tokenEstimator,
        logger);

    public async Task<AgentTurnRuntime> CreateAsync(
        PreparedAgentTurn turn,
        string connectionId,
        int? requestedMaxRounds,
        int? requestedMaxContextTokens,
        IChatEventPublisher eventPublisher,
        CancellationToken cancellationToken)
    {
        var maxRounds = requestedMaxRounds is > 0
            ? Math.Min(requestedMaxRounds.Value, AgentTurnRunner.MaxRoundsCeiling)
            : AgentTurnRunner.DefaultMaxRounds;

        var config = aiSettings.Current;
        var rawClient = clientProvider.CreateClient(config);
        var adapter = clientProvider.ResolveAdapter(config.Endpoint, config.ModelId);
        var effectiveBudget = requestedMaxContextTokens is > 0
            ? requestedMaxContextTokens
            : adapter.InputTokenBudget is > 0
                ? adapter.InputTokenBudget
                : null;

        var state = new AgentTurnState(adapter, effectiveBudget, maxRounds);
        var capabilities = await _agentFactory.ResolveCapabilitiesAsync(connectionId, turn.ProjectId, cancellationToken);

        ChatClientAgent BuildAgent(
            string name,
            string? instructions,
            Func<string, bool>? toolFilter,
            int rounds,
            IChatMessageContextTrimmer? contextTrimmerOverride = null)
        {
            IReadOnlyList<IAgentTool> activeTools = toolFilter is null
                ? capabilities.Tools
                : capabilities.Tools.Where(t => toolFilter(t.Definition.Name)).ToList();

            return _agentFactory.CreateAgent(
                name,
                instructions,
                rawClient,
                activeTools,
                rounds,
                state,
                eventPublisher,
                contextTrimmerOverride ?? defaultContextTrimmer);
        }

        var overheadTokens = EstimateOverheadTokens(capabilities);

        return new AgentTurnRuntime(
            ModelId: config.ModelId,
            State: state,
            AgentRunner: new MafAgentRunner(BuildAgent),
            McpServerInstructions: capabilities.McpServerInstructions,
            AvailableToolNames: capabilities.Tools.Select(t => t.Definition.Name).ToList(),
            SystemAndToolOverheadTokens: overheadTokens);
    }

    private int EstimateOverheadTokens(ResolvedAgentCapabilities capabilities)
    {
        var tokens = tokenEstimator.EstimateText(capabilities.McpServerInstructions);
        foreach (var tool in capabilities.Tools)
        {
            tokens += tokenEstimator.EstimateText(tool.Definition.Name);
            tokens += tokenEstimator.EstimateText(tool.Definition.Description);
            if (tool.Definition is AIFunction fn)
            {
                tokens += tokenEstimator.EstimateText(fn.JsonSchema.GetRawText());
            }
        }

        return tokens;
    }
}

```


CreateAsync 不是直接注入固定的IChatClient，而是从`IAiSettings` 获取当前 AI 配置；根据当前配置创建 `IChatClient`；根据 Endpoint 和 ModelId 解析对应的 ProviderAdapter；根据 Adapter 和请求参数计算上下文预算。

这意味着模型客户端不是在 `AgentTurnRunner` 中固定创建的，而是在每次 Turn 创建运行时的时候，根据当前配置解析。这是**模型运行环境动态确定。**

并且根据链接和项目的动态解析工具的能力也是有的：

```cs
var capabilities = await _agentFactory.ResolveCapabilitiesAsync(
    connectionId,
    turn.ProjectId,
    cancellationToken);
```

继续看 `AgentAgentFactory.ResolveCapabilitiesAsync()`：

```cs
var mcpFunctions = mcpTools is not null
    ? await mcpTools.ResolveToolsAsync(cancellationToken)
    : [];

var mcpGuidance = mcpTools?.GetActiveServerInstructions() ?? [];

var tools = serverTools
    .Where(t => t.IsAvailable)
    .Concat(mcpFunctions.Select(fn =>
        (IAgentTool)new McpFunctionAgentTool(fn)))
    .Concat(clientToolBroker.Resolve(connectionId, projectId))
    .ToList();
```
这样三个来源的工具就可以收集在一起：服务端工具、MCP工具、客户端的工具。注意最后一项，它不是简单地把所有客户端工具注入 Agent，而是通过 `connectionId` 和 `projectId` 获取当前执行环境可用的工具。

因此，不同连接、不同项目，可以解析出不同的工具集合。

在 `MafTurnRuntimeFactory.CreateAsync()` 内部，定义了一个局部委托：

```cs
ChatClientAgent BuildAgent(
    string name,
    string? instructions,
    Func<string, bool>? toolFilter,
    int rounds,
    IChatMessageContextTrimmer? contextTrimmerOverride = null)
{
    IReadOnlyList<IAgentTool> activeTools = toolFilter is null
        ? capabilities.Tools
        : capabilities.Tools
            .Where(t => toolFilter(t.Definition.Name))
            .ToList();

    return _agentFactory.CreateAgent(
        name,
        instructions,
        rawClient,
        activeTools,
        rounds,
        state,
        eventPublisher,
        contextTrimmerOverride ?? defaultContextTrimmer);
}
```

`BuildAgent` 捕获了当前 Turn 的运行时对象：

- `rawClient`：当前模型客户端。
- `capabilities.Tools`：当前连接和项目解析出的工具集合。
- `state`：当前 Turn 的状态。
- `eventPublisher`：当前 Turn 的事件发布器。
- `defaultContextTrimmer`：默认上下文裁剪器。

但它并没有立即创建一个固定的 `ChatClientAgent`。它是把一个**可以根据调用参数构建 Agent 的委托**交给 `MafAgentRunner`：

```cs
AgentRunner: new MafAgentRunner(BuildAgent)
```
```cs
var agent = agentBuilder(
    request.AgentName,
    request.Instructions,
    request.ToolFilter,
    request.MaxRounds);
```

也就是说，真正执行某次 Agent 请求时，才根据 `AgentRunRequest` 中的信息构建对应的 `ChatClientAgent`，这样同一个Turn内，可以有不同的Agent请求

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798360351939-953z4vpg.webp)

它们可以共享同一个 Turn 的模型客户端、状态和事件发布器，但拥有不同的名称、指令、工具子集和执行轮数。

`IAgentRunner`解决了怎么去执行一个Agent，`IAgentTurnRuntimeFactory`解决了如何为一次Turn准备完整的Agent运行环境。

Infrastructure 创建了真正的 MAF Agent，但返回给 Application 的不是 `ChatClientAgent`，而是 `AgentTurnRuntime`。

这就是一个典型的 Adapter + Factory 组合。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798298430023-37ayhxpv.webp)

`IAgentWorkflowStrategy` 将模式分发从TurnRunner里抽出：

```cs
public interface IAgentWorkflowStrategy
{
    string Mode { get; }

    IContextWindowTrimmer? ContextTrimmer => null;

    Task ExecuteAsync(
        AgentWorkflowContext context,
        CancellationToken cancellationToken);
}
```

因为`AgentTurnRunner` 不应该自己写死所有模式的执行分支，随着模式增加，这个顶层 Runner 会越来越复杂。

```cs
IEnumerable<IAgentWorkflowStrategy> workflowStrategies
```

我们构建模式的映射：

```cs
private static Dictionary<string, IAgentWorkflowStrategy>
    BuildWorkflowMap(IEnumerable<IAgentWorkflowStrategy> strategies)
```

最终通过：

```cs
var strategy = ResolveStrategy(normalizedMode);
await strategy.ExecuteAsync(workflowContext, cancellationToken);
```

完成分发。

这个就是策略模式+依赖注入的体现，之后我们新增工作流模式的时候，不需要不断修改TurnRunner，每个模式就可以完成测试；每种模式可以有独立的上下文裁剪策略；不同的模式可以直接复用相同的执行器。

这比把所有模式写入一个Runner更容易去维护。

`AgentWorkflowContext` **和** `AgentWorkflowWaiters` 定义的上下文包含：

```cs
public sealed record AgentWorkflowContext(
    PreparedAgentTurn Turn,
    List<ChatMessage> BaseMessages,
    IReadOnlyList<IAgentTool> Tools,
    string? McpServerInstructions,
    AgentTurnState State,
    IAgentRunner AgentRunner,
    IChatEventPublisher EventPublisher,
    AgentWorkflowWaiters Waiters);
```

它实际上是一次 Agent Turn 的执行依赖集合，不同的workflow共享相同的基础运行环境，可以使用自己的业务逻辑。`AgentWorkflowWaiters` 则负责把用户交互等待能力传递给 Workflow：

```cs
public sealed record AgentWorkflowWaiters(
    Func<string, TaskCompletionSource<PlanDecisionDto>>? RegisterPlanWaiter = null,
    Func<string, TaskCompletionSource<StudyPlanDecisionDto>>? RegisterStudyWaiter = null,
    Func<string, TaskCompletionSource<InterviewSetupDecisionDto>>? RegisterInterviewWaiter = null);
```

这与 MAF 的 Human-in-the-Loop 工作流设计相呼应。??

### 运行时能力

执行器不应该去操作底层的IO，我们应该用一组接口解决业务节点如何使用运行时服务的问题。

`IChatEventPublisher`**可以隔离流式事件发布** ：

```cs
public interface IChatEventPublisher
{
    ValueTask PublishAsync(
        ChatStreamEvent chatEvent,
        CancellationToken cancellationToken);
}
```

它的注释已经说明了设计目的：

> 隔离 Workflow/Executor 与底层 `ChannelWriter<ChatStreamEvent>`。

对应的实现是 `ChannelChatEventPublisher`。

假设 Executor 直接持有：

```cs
ChannelWriter<ChatStreamEvent>
```

那么 Executor 就必须知道：

事件是通过channel传输，如何写入channel，channel的具体配置，生产者和消费者分并发关系。这些都不是业务执行器该关系的，它只需要

```cs
await eventPublisher.PublishAsync(
    ChatStreamEvents.MessageDelta(text),
    cancellationToken);
```

于是底层即使从 Channel 换成其他事件传输机制，业务 Executor 也不必知道。`ChatStreamEvent` 是应用层定义的事件类型，而 `ChannelWriter` 是具体的传输机制。

倒置的是事件发布机制的依赖，而不是把事件本身也隐藏起来。

`ITokenEstimator` **和** `IContextWindowTrimmer`

```cs
public interface ITokenEstimator
{
    int Estimate(IEnumerable<ChatMessage> messages);
    int Estimate(ChatMessage message);
    int EstimateText(string? text);
}
```

```cs
public interface IContextWindowTrimmer
{
    TrimmedContext Trim(
        IReadOnlyList<ChatMessage> messages,
        int? budgetTokens);
}
```

这两个抽象分别负责了token的估算和上下文的裁剪。因为 Token 估算和上下文裁剪是两个不同的策略。

例如：

```
Agent Workflow
      |
      v
IContextWindowTrimmer
      |
      v
ITokenEstimator
```

你可以有不同的 Token 估算实现：

你可以用启发式估算，也可以用真实BPE Tokenizer去估算，裁剪策略也是同理，你可以用滑动窗口，也可以用其他mode需要的专用裁剪，或者未来其他模式的上下文策略的裁剪。

`IAgentWorkflowStrategy` 还可以通过：

```cs
IContextWindowTrimmer? ContextTrimmer => null;
```

覆盖默认裁剪器。这就实现了：

**默认策略由 AgentTurnRunner 提供，特殊 Workflow 可以声明自己的策略。**

这比在 `AgentTurnRunner` 中写死：

```cs
if (mode == "interview")
{
    // 特殊裁剪
}
```

要干净得多。

### 状态的持久化

application定义了存储的需求，infrastructure来负责具体的持久化，这一组是最典型的依赖倒置案例了。

 `IStudyStateRepository`

```cs
public interface IStudyStateRepository
{
    Task<StudyStateDto?> LoadAsync(
        Guid conversationId,
        CancellationToken cancellationToken);

    Task SaveAsync(
        Guid conversationId,
        StudyStateDto state,
        CancellationToken cancellationToken);
}
```

`IInterviewStateRepository`

```cs
public interface IInterviewStateRepository
{
    Task<InterviewStateDto?> LoadAsync(
        Guid conversationId,
        CancellationToken cancellationToken);

    Task SaveAsync(
        Guid conversationId,
        InterviewStateDto state,
        CancellationToken cancellationToken);
}
```

对应的 Infrastructure 实现：

- `SessionStudyStateRepository`
- `SessionInterviewStateRepository`

它们通过了`ISessionStore` 访问 SQLite，并负责 JSON 序列化与反序列化。这里的依赖关系是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798296722355-n0e97ztj.webp)

这样应用层就只需要关心：我需要根据 conversationId 读取或保存学习状态。而不需要关系sqlite的标，json存储什么，怎么去序列化，分离的很开。

这就是 Repository Pattern 在 Clean Architecture 中的典型应用。

### 结构化输出解析

`ILlmStructuredOutputParser`

```cs
public interface ILlmStructuredOutputParser
{
    string SanitizePlainText(string? rawText);

    ParseResult<ParsedStudyCurriculumDraft>
        ParseCurriculum(string? rawText);

    ParseResult<ParsedStudyEvaluationDraft>
        ParseEvaluation(string? rawText);

    ParsedPlanDraft? TryParsePlanDraft(string? rawText);

    ParsedInterviewSetupDraft? TryParseInterviewSetupDraft(string? rawText);

    IReadOnlyList<ParsedInterviewQuestionDraft>
        ParseInterviewQuestionDrafts(string? rawText);

    ParsedInterviewEvaluationDraft?
        TryParseInterviewEvaluationDraft(string? rawText);
}
```

这种接口的职责是非常明确的，**把不可靠的 LLM 原始文本解析为结构化草稿，而不是直接生成最终业务对象。**

因为我们需要用悲观态度来审查这个流程，默认考虑到llm的输出是不可信的输入，即使你在 Prompt 中要求模型返回 JSON，也可能遇到：

json前后夹杂错误markdown、json的格式错误、字段的缺失等情况。所以这里应该有两个不同阶段：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798296884273-ito0serv.webp)

例如 `BuildPlanExecutor`：

```cs
public sealed class BuildPlanExecutor(
    IAgentRunner agentRunner,
    ILlmStructuredOutputParser parser,
    PlanProposalValidator validator)
```

它分别依赖着Agent的执行能力、结构化解析的能力、业务校验的能力。这三个职责没有混在一起。

`ParseResult<T>`

```cs
public readonly record struct ParseResult<T>(
    bool IsSuccess,
    T? Value,
    string? Error)
{
    public static ParseResult<T> Ok(T value)
        => new(true, value, null);

    public static ParseResult<T> Fail(string error)
        => new(false, default, error);
}
```

显式表达解析结果，而不是简单返回 `null`，这样可以让调用方可以区分成功解析、解析失败、解析失败的原因，比静默返回 `null` 更利于错误处理和调试。

