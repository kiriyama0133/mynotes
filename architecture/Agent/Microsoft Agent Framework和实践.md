---
date: 2026-11-25
tags:
  - maf
  - agent
  - plugin
  - architecture
---
maf是 semantic kernel 和 autogen 的继任者，由微软的同一批团队打造，于 2026 年 4 月正式 GA。它并非从零开始的新框架，而是将 AutoGen 的**简洁 Agent 抽象**与 SK 的**企业级工程底座**（会话状态管理、类型安全、执行过滤器、遥测等）深度融合的产物。

MAF的官方文档将其能力归纳为了四个主要领域，分别是Agent，个体智能体，负责处理输入、工具调用包括MCP服务器，生成响应，MAF支持多种模型提供商，并抽象出统一的agent基类。
harness agent，这是一个开箱即用的，有主见的agent，内置了规划与任务追踪、上下文压缩、文件访问与记忆、工具审批等能力。
workflows，基于图的工作流，用于以显示执行路径连接多个Agent和函数，管理顺序、并发、群聊和交接等编排模式。
integrations，连接模型提供商、工具、中间件、评估服务等一切。

maf本身支持了c#和python，官方的入门显示，python需要3.10+，.net则需要受支持版本。maf的核心设计原则是统一，所有的agent都继承自同一个基类，无论底层使用openai、azure openai、anthropoic还是本地ollama模型，我们的重点都会放在agent抽象接口上，而不是纠结于特定模型提供商的sdk细节。

## 思考内容回灌

在工业界里，思考内容回传使用场景很多，但是一般分为两个场景，一个是同一个回合内的工具循环，回传时硬性要求：

|Provider|规则|
|---|---|
|Anthropic Claude|带 extended thinking 时，工具循环里必须把 `thinking` 块**原样**放回 assistant 消息。删掉或改写 → 直接 400|
|Google Gemini 2.5|function call 上带 `thoughtSignature`，必须回传，否则后续推理崩掉|
|OpenAI o 系列 / GPT-5|reasoning item 通过 `previous_response_id` 或 `reasoning.encrypted_content` 带回；官方建议多轮工具调用时保留|
共同点是：这些块里带着 **provider 自己生成的签名或加密串**。你没法重建、没法裁剪、没法只留一部分——只能原样带回。这也是为什么"选择性保留思考"这条路在协议层就走不通。

第二个场景是跨回合的对话历史，一般来说是丢弃的。

|Provider|规则|
|---|---|
|Anthropic|上一轮的 `thinking` 块会被自动剥离，**且不计入输入 token**|
|DeepSeek|`reasoning_content` 明确禁止出现在请求的 messages 里，传回去会报错|
|Qwen3|多轮对话建议剔除 thinking 内容|
理由三条：跨回合保留会把上下文迅速撑爆；对效果提升不明显；还容易让模型复读自己上一轮的推理。

## 工具和MCP


这两个不是一个层级的东西，工具是宿主主进程里的函数注册，mcp是跨进程调用工具的标准协议。

我们知道模型可以决定调用哪个模型，maf里有AIFunction，模型可以直接调用内部工具，但是如果没有可以使用的工具在内部呢，我们就需要去调用MCP客户端了，远端工具在AITool适配，mcp客户端在宿主进程里，通过stdio或者http去调用mcp服务，这个时候mcp服务在另一个进程。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1796028670935-5im0asjc.webp)



工具使用起来很方面，只需要一个函数，一段json schema描述即可，通过DI注册了IChatTool之后，启动时会序列化成AIFuntion，能够访问DI、EF、HttpContext、配置、日志等东西，非常灵活，失败了就直接抛异常即可。

MCP工具使用的是json rpc协议，客户端连上了服务后tools/list，把每个工具包成 `AIFunction`，只有请求里的 JSON 参数；想反向要东西得靠协议扩展。

MCP截止2026-11，生态非常大，但是可用性和数量非常脱节，索引条目九万多个，真正由厂商维护、可上生产的只有几百个，这就是ai时代下的造shi能力。

provider一般提供了多项托管工具，可在模型侧执行，只需要我们传入一个声明，无需提供web search、code interpreter/sandbox 、file search 比如rag检索，computer use，很少提供通用的事件工具或者计算器，因为时间、加减乘除这类确定性计算交给模型或远程服务做，既不准也不划算，本地一行代码更合适。

托管工具是厂商的私有api字段，例如 Responses API 的 `tools: [{type: "web_search"}]`，走openai兼容协议时基本用不了，现在连接deepseek，那边没有这些，一旦更换 endpoint，它们就消失。

>**DeepSeek 从 2026-11-13 起在 Chat Completions 上也支持托管搜索了**。

写法是：

```json
"tools": [
  { "type": "deepseek_web_search" },
  { "type": "deepseek_read_url" }
]

```

但是，**`Microsoft.Extensions.AI` 的托管工具抽象对不上这个类型**。MEAI 10.11 有 `HostedWebSearchTool` 标记类，但它被映射成 OpenAI Responses 的 `{"type":"web_search"}`，不是 DeepSeek 的 `deepseek_web_search`；而且我们的客户端是 `GetChatClient()`（Chat Completions 路径），这条路径配 `tool_choice` 还有已知的 400 问题（dotnet/extensions#6274），官方建议走 Responses。


而且调用过程你无法接入：没有 trace，无法截断结果，也无法注入权限。在前端投入大量精力实现的 trace UI，对它们不起作用。

### 什么时候应该使用

判断的重点是能力归属问题，如果需要阅读数据库、拿到当前登录用户，写会话表，需要使用内部工具的话，MCP化会让我们多写一层协议，丢掉DI上下文， 要操作文件系统、浏览器、GitHub、Figma、别人的 SaaS → MCP。已经有的东西不用重写，直接接现成服务。

### json-rpc

这是一个轻量级远程调用协议，使用json编码，规范定义了消息格式，不管怎么传，可以用http、ws、tcp裸连socket、stdio、消息队列都行。核心规范（2.0）大概两三页，没有 IDL、没有 schema、没有服务发现、没有流式协议，任何一方都可以既当客户端又当服务端（双向调用）。

**当前版本**：**JSON-RPC 2.0**（2010 年发布，规范见 [jsonrpc.org](http://jsonrpc.org/ "http://jsonrpc.org")）。1.0 已基本淘汰。

所有 JSON-RPC 通信只由三种消息构成：

|类型|有无 `id`|有无 `method`|有无 `result`/`error`|是否收到回复|
|---|---|---|---|---|
|**Request**（请求）|有|有|无|必须回复|
|**Notification**（通知）|**无这个字段**|有|无|**不回复**|
|**Response**（响应）|有|无|二者之一|—|
请求：

```json
{
  "jsonrpc": "2.0",
  "method": "subtract",
  "params": [42, 23],
  "id": 1
}
```

方法名method以rpc.开头的是保留名，给系统扩展使用的是rpc.discover。params是选填，用于结构化值，比如object/array，省略就表示无参。id是选填，是请求标识，**允许 string / number / NULL**；规范**不建议**用 NULL，**不建议**用小数，**推荐用字符串**（避免浮点精度问题）

`params` 两种形式：

```json
{"params": [42, 23]}                    // 按位置（by-position）{"params": {"minuend": 42, "subtrahend": 23}}   // 按名称（by-name）
```

响应：

```json
{"jsonrpc": "2.0", "result": 19, "id": 1}
```

错误响应：

```json
{
  "jsonrpc": "2.0",
  "error": {"code": -32602, "message": "Invalid params", "data": "missing field: minuend"},
  "id": 1
}
```

`error` 对象：

- `code`：整数
    
- `message`：简短描述（英文短句）
    
- `data`：可选，任意结构化补充信息（堆栈、字段名、业务错误码等）


通知：

```json
{"jsonrpc": "2.0", "method": "update", "params": [1, 2, 3]}
```

json没有id字段，服务端不得回复，这个是2.0与1.0的差异，1.0用`"id": null` 表示通知，2.0 直接**

标准错误码

|code|含义|
|---|---|
|`-32700`|Parse error —— 收到非法 JSON|
|`-32600`|Invalid Request —— JSON 合法但不是合法请求对象|
|`-32601`|Method not found|
|`-32602`|Invalid params|
|`-32603`|Internal error|
|`-32000 ~ -32099`|**保留给实现自定义**（业务错误放这里）|

使用场景：

|场景|说明|
|---|---|
|**LSP**（Language Server Protocol）|VS Code 生态的语言服务器，基于 JSON-RPC over stdio，是它最大的实际部署场景|
|**MCP**（Model Context Protocol）|AI 工具的上下文协议，JSON-RPC 2.0 + stdio/HTTP 传输|
|**Ethereum / Bitcoin 节点**|`eth_call`、`eth_getBalance` 等，JSON-RPC over HTTP|
|**DAP**（Debug Adapter Protocol）|调试器协议，同出 Microsoft 之手|
|**各类编辑器/IDE 插件、RPA、游戏后端**|轻量 RPC 的常见选择|
## Normal模式下的实现

经过我的测试，我将最终的职责和文件拆分为了如下：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797670751138-s0idgdk8.webp)

AgentTurnRunner是顶层的声明周期编排，是系统的入口和总调度器。AgentTurnState.cs负责线程安全的状态机，AgentMessageFactory.cs来负责消息和多模态组装（没有状态）。AgentChatMiddlewares.cs是独立的中间件管道。AgentAgentFactory.cs负责Agent的装配和工具解析，AgentToolAdapters.cs负责工具的适配和显式熔断。AgentTurnPersister.cs是最后的持久化层的实现。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797671071142-4cq9whz5.webp)

大致的关系如上。

AgentTurnRunner 依赖于：

**IAiClientProvider**模型创建

**IAiSettings**模型配置

**ISessionStore**数据持久化

**IAgentTool / IClientToolBroker**工具来源

**IMcpToolProvider**MCP 工具

对应的流程：

```
ProduceAsync
    │
    ├── InitializeTurn()
    │      ├── 创建 IChatClient
    │      ├── 解析 ProviderAdapter
    │      └── 创建 AgentTurnState
    │
    ├── ResolveToolsAsync()
    │      └── 获取本轮可用工具
    │
    ├── BuildMessages()
    │      └── TurnMessage → ChatMessage
    │
    ├── AgentContextWindow.Trim()
    │
    ├── 根据模式分发
    │      ├── Plan → AgentPlanWorkflow
    │      └── Direct → StreamDirectTurnAsync
    │
    ├── TurnFinished
    │
    └── PersistAndNotifyAsync()
```

### 耗时的实现

为了追踪一次agent turn的执行耗时，我们会使用stopwatch来计时：

```cs
var stopwatch = new Stopwatch();
stopwatch.Start();

if (isPlanMode)
{
    await AgentPlanWorkflow.ExecuteAsync(
        BuildAgent, trimmed.Messages, activeTools,
        state, registerPlanWaiter, writer, cancellationToken);
}
else
{
    await StreamDirectTurnAsync(
        BuildAgent, trimmed.Messages, activeTools,
        state, writer, cancellationToken);
}
```

最后：

```cs
await writer.WriteAsync(
    ChatStreamEvents.TurnFinished(stopwatch.ElapsedMilliseconds),
    cancellationToken);
```

通过 `ElapsedMilliseconds` 获取从开始计时到停止计时之间经过的毫秒数，并将其传递给 `TurnFinished` 事件。

### 并发工具写入保护共享状态

AgentTurnState中有好几个锁对象，主要**是为了保护共享状态，避免多个并发工具调用或其他执行流程同时读写数据时发生线程安全问题。**

```cs
private readonly Lock _answerGate = new();
private readonly Lock _stepsGate = new();
private readonly Lock _usageGate = new();
private readonly Lock _failureGate = new();
```

增加回复文本：

```cs
public void AppendAnswer(string? text)
{
	if (string.IsNullOrEmpty(text)) return;
	lock (_answerGate) _answer.Append(text);
}
```

增量token消耗：

```cs
public void AddUsage(TokenUsage usage)
{
	lock (_usageGate) _totalUsage = _totalUsage.Add(usage);
}
```

### 解析可用工具、装配中间件管道和创建

AgentAgentFactory 重点研究`CreateAgent()` 方法，接下来应该从顶层编排进入 Agent 的实际构建过程。

我们需要把不同来源的工具给统一收集和装配起来；配置模型客户端、中间件管道和工具集合，最终创建一个可以执行任务的 `ChatClientAgent`。


工具装配：

```cs
public async Task<List<IAgentTool>> ResolveToolsAsync(
    string connectionId,
    string? projectId,
    CancellationToken cancellationToken)
{
    var mcpFunctions = mcpTools is not null
        ? await mcpTools.ResolveToolsAsync(cancellationToken)
        : [];

    return serverTools
        .Where(t => t.IsAvailable)
        .Concat(mcpFunctions.Select(fn => (IAgentTool)new McpFunctionAgentTool(fn)))
        .Concat(clientToolBroker.Resolve(connectionId, projectId))
        .ToList();
}
```

MCP tools：

```cs
var mcpFunctions = mcpTools is not null
    ? await mcpTools.ResolveToolsAsync(cancellationToken)
    : [];
```

这个属于典型的适配器模式，最后使用CreateAgent构建Agent的执行环境：

```cs
public ChatClientAgent CreateAgent(
	string agentName,
	string? instructions,
	IChatClient rawClient,
	IReadOnlyList<IAgentTool> tools,
	int maxRounds,
	AgentTurnState state,
	ChannelWriter<ChatStreamEvent> writer)
{
	var wrappedTools = AgentToolAdapters.WrapAll(tools, state, writer, logger);
	// ChatClientBuilder 按“外 → 内”顺序注册：FunctionInvocation → ContextPreparation（短路/裁剪/预算）→ StreamTelemetry → RawClient
	var pipelineClient = new ChatClientBuilder(rawClient)
		.UseFunctionInvocation(loggerFactory: null, configure: fic =>
		{
			fic.MaximumIterationsPerRequest = maxRounds;
			fic.AllowConcurrentInvocation = true;
		})
		.Use(inner => new AgentContextPreparationMiddleware(inner, state, writer))
		.Use(inner => new AgentStreamTelemetryMiddleware(inner, state, writer))
		.Build();

	return new ChatClientAgent(
		pipelineClient,
		new ChatClientAgentOptions
		{
			Name = agentName,
			UseProvidedChatClientAsIs = true,
			ChatOptions = new ChatOptions
			{
				Instructions = instructions,
				MaxOutputTokens = state.Adapter.MaxOutputTokens,
				AllowMultipleToolCalls = true,
				Tools = wrappedTools.Count > 0 ? wrappedTools : null
			}
		});
}
```

**ChatClientBuilder** 是这个环节最值得学习的部分，我们用它来构建中间件管道：


```cs
var pipelineClient = new ChatClientBuilder(rawClient)
    .UseFunctionInvocation(loggerFactory: null, configure: fic =>
    {
        fic.MaximumIterationsPerRequest = maxRounds;
        fic.AllowConcurrentInvocation = true;
    })
    .Use(inner => new AgentContextPreparationMiddleware(inner, state, writer))
    .Use(inner => new AgentStreamTelemetryMiddleware(inner, state, writer))
    .Build();
```

让每个中间件包装下一个 `IChatClient`，最终形成一条请求处理链：

```cs
.UseFunctionInvocation(loggerFactory: null, configure: fic =>
{
    fic.MaximumIterationsPerRequest = maxRounds;
    fic.AllowConcurrentInvocation = true;
})
```

这个中间件可以负责函数调用：

```cs
fic.MaximumIterationsPerRequest = maxRounds;
fic.AllowConcurrentInvocation = true;
```

限制一次请求处理过程中允许的最大工具调用迭代次数，允许模型在返回多个工具调用时并发执行这些工具。

>注意：这里允许并发调用，并不意味着所有工具内部都自动具备线程安全性。这也是为什么之前的 `AgentTurnState` 需要锁。


```cs
.Use(inner =>
    new AgentContextPreparationMiddleware(inner, state, writer))
```

这个中间件负责模型请求前的上下文准备，做检查触发了熔断没；裁剪上下文消息；选择需要保留的工具截图；将图片注入到模型的消息里；检查Token Budget；超出预算时候的短路请求，有点像前端路由守卫的功能？


```cs
.Use(inner =>
    new AgentStreamTelemetryMiddleware(inner, state, writer))
```

这个中间件主要负责流式调用过程里的监控和记录，可以统计模型调用的轮次、手机模型思考 thought/resoning内容、收集token usage、将相关信息记录到AgentTurnState、向外发送对应的流式事件。

这里插入一下，我讲一下thought和reasoning的区别，reasoning是推理过程或者推理能力，偏向于模型的一种认知能力或过程，用于描述模型如何根据已有信息来分析、推导、判断，最终得出结论，thought是一次思考内容或者思考记录，偏向于具体的思考片段、思考记录或者步骤，例如：

```
Thought 1:
我需要先确认用户的问题是什么。

Thought 2:
用户给出了两个条件，需要结合起来分析。

Thought 3:
根据条件，可以得出最终结论。
```

每一个 Thought 都可以看作一次思考记录，在agent系统里，thought被看做一种执行的trace来保存，对应我们的代码：

```cs
state.AddStep(
    new ChatTraceStep(
        "thought",
        thought.ToString(),
        null,
        null,
        null,
        0,
        false));
```

这里 `"thought"` 是一个步骤类型，`thought.ToString()` 是该步骤记录的文本内容。

好了，回来：

最终会形成一个调用链：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797673960429-w7jzadau.webp)

这是模型请求向内经过的顺序。模型响应则沿着相反方向返回，经过各层中间件处理，`FunctionInvocation` 不只是一个普通的请求前处理器。它还会处理模型返回的 Function Call，并调度对应工具执行。因此工具调用会涉及请求和响应两个方向。

到这一步，我们认识了AgentAgentFactory，本质是一个Agent组装工厂：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797674055999-jzgnk4sb.webp)

### 请求预处理

还记得我们刚才在构造agent客户端的时候传入了**AgentContextPreparationMiddleware** 和 
`AgentStreamTelemetryMiddleware` 了吗。


```cs
var pipelineClient = new ChatClientBuilder(rawClient)
    .UseFunctionInvocation(...)
    .Use(inner => new AgentContextPreparationMiddleware(inner, state, writer))
    .Use(inner => new AgentStreamTelemetryMiddleware(inner, state, writer))
    .Build();
```


这个中间件的构造函数如下：

```cs
internal sealed class AgentContextPreparationMiddleware(
    IChatClient innerClient,
    AgentTurnState state,
    ChannelWriter<ChatStreamEvent> writer,
    int maxRetainedToolScreenshots = AgentContextPreparationMiddleware.DefaultMaxRetainedToolScreenshots)
    : DelegatingChatClient(innerClient)
```

`DelegatingChatClient` 是一个装饰器基类，它持有另一个 `IChatClient`，允许子类在调用内部客户端之前或之后增加逻辑。

逻辑上形成了一条调用链：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797674738603-4hw3lqgd.webp)

请求从上往下传递，模型响应则沿调用链返回。

`GetStreamingResponseAsync` 是 AgentStreamTelemetryMiddleware 内的重载的方法，我们可以重写父类的流式响应方法：

```cs
public override async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
    IEnumerable<ChatMessage> messages,
    ChatOptions? options = null,
    [EnumeratorCancellation] CancellationToken cancellationToken = default)
```

这种异步流允许模型响应逐阶段产生，async则让我们可以在内部使用await。`yield return update`：将一个响应片段交给调用者 可以印证我刚才说的话。

`[EnumeratorCancellation]` 特性可以让异步枚举器使用的取消令牌能够传递到方法的参数里，`ChatOptions?`：允许调用者不传入额外的模型选项。

它的核心：

```cs
if (state.AbortedWithError) yield break;
```

如果当前的Turn被熔断了，就直接返回异步迭代，不再调用模型，这里的 `yield break` 相当于提前结束整个异步流。

```cs
var prepared = PrepareMessages(
    messages,
    state,
    maxRetainedToolScreenshots,
    out var estimatedTokens);
```

把原始消息交给 `PrepareMessages()`，得到处理后的消息，同时通过 `out` 参数拿到 Token 估算值。

接下来检查预算：

```cs
if (state.InputTokenBudget is > 0 &&
    estimatedTokens > state.InputTokenBudget.Value)
```

只有设置了正数预算，并且估算 Token 数超过预算，才会进入这个分支。

```cs
if (state.TryTripCircuitBreaker())
{
    await writer.WriteAsync(
        ChatStreamEvents.Error(
            "context_budget_exceeded",
            $"本轮上下文约 {estimatedTokens} token，超出你设置的 {state.InputTokenBudget.Value} 预算上限"),
        cancellationToken);
}
yield break;
```

PrepareMessages是上下文准备的核心，这是整个类里最值得关注的方法：

```cs
internal static List<ChatMessage> PrepareMessages(
    IEnumerable<ChatMessage> source,
    AgentTurnState state,
    int maxRetainedScreenshots,
    out int estimatedTokens)
```

它先裁切了历史，再尝试注入了工具截图，最后保证了注入后的上下文不会超过Token预算，整体分为了四步：

**获取原始消息**

```cs
var raw = source as List<ChatMessage> ?? source.ToList();
```

如果 `source` 本身就是 `List<ChatMessage>`，直接复用；否则通过 `ToList()` 转成 List。这里使用 `as` 是为了避免不必要的复制。

**裁剪文本上下文**

```cs
var trimmed = AgentContextWindow.Trim(raw, state.InputTokenBudget);
var kept = trimmed.Messages;
estimatedTokens = trimmed.EstimatedTokens;
```

调用之前见过的 `AgentContextWindow.Trim()`，先处理文本历史。`kept` 是裁剪后保留的消息，`estimatedTokens` 是裁剪后的 Token 估算值。

**收集工具截图候选**

```cs
var candidates = CollectToolImageCandidates(kept, state);
```

从保留的消息中找出可以重新注入的工具截图。

**筛选并注入截图**

```cs
var selected = SelectWithinCapAndBudget(
    candidates,
    maxRetainedScreenshots,
    state.InputTokenBudget,
    ref estimatedTokens);

return InjectSelectedImages(kept, selected);
```

同时受截图数量上限和 Token 预算限制，最后把筛选出的截图插入消息序列。

这里有个设计上的重点，文本历史优先级高于工具截图，因为它先调用 `Trim()` 保留文本，再根据剩余预算决定是否注入图片。这样就不会为了保留截图而挤掉已经保留下来的关键文本历史。

**CollectToolImageCandidates：收集截图** ：

```cs
private static List<(int MessageIndex, ChatMessage ImageMessage)>
    CollectToolImageCandidates(
        List<ChatMessage> messages,
        AgentTurnState state)
```

返回值是一个元组列表，每个元素包含：

- `MessageIndex`：截图应该插入的位置。
- `ImageMessage`：实际要插入的截图消息。

遍历消息之后，只处理工具，跳过用户信息和助手消息：

```cs
for (var i = 0; i < messages.Count; i++)
{
    var msg = messages[i];
    if (msg.Role != ChatRole.Tool) continue;

....

// 这里是在防止重复注入。
var alreadyHasAdjacentSynthetic = i + 1 < messages.Count
    && messages[i + 1].AdditionalProperties?
        .ContainsKey(AgentContextWindow.SyntheticImageFlag) == true;

if (alreadyHasAdjacentSynthetic) continue;

```

这里体现了一个重要的关联关系：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797675343274-8pafylit.webp)

因为一次 Agent 执行中可能有多个工具调用。通过 `CallId` 可以将工具执行结果和对应的截图关联起来，而不是简单地按照工具调用顺序猜测对应关系。

**SelectWithinCapAndBudget：筛选截图**：

这里是截图注入的核心：

```cs
private static Dictionary<int, List<ChatMessage>>
    SelectWithinCapAndBudget(
        List<(int MessageIndex, ChatMessage ImageMessage)> candidates,
        int cap,
        int? budgetTokens,
        ref int currentTokens)
```

- `ref int currentTokens`：允许方法直接修改调用者传进来的 Token 估算值。
- `Dictionary<int, List<ChatMessage>>`：按原工具消息的索引组织选中的截图。

它先创建结果，再从最新候选截图向旧的候选截图遍历，因此，策略是优先保留最新的工具截图：

```cs
var selected = new Dictionary<int, List<ChatMessage>>();
var taken = 0;

...

for (var i = candidates.Count - 1; i >= 0 && taken < cap; i--)
```

计算截图token，检查预算，如果加入这张截图会超过预算，就跳过它，继续尝试更早的候选截图，这里的 `continue` 很重要：它不是直接终止整个筛选，而是允许后面的候选继续参与：


```cs
var imgTokens = TokenEstimator.Estimate(img); // 计算截图 Token

// 检查预算
if (budgetTokens is > 0 &&
    currentTokens + imgTokens > budgetTokens.Value)
{
    continue;
}

// 通过预算检查后：
if (!selected.TryGetValue(msgIdx, out var bucket))
{
    bucket = [];
    selected[msgIdx] = bucket;
}

// 如果当前工具消息还没有对应的截图列表，就创建一个。
bucket.Insert(0, img);
currentTokens += imgTokens;
taken++;
```

候选是倒序遍历的。插入列表头部，可以使同一条工具消息关联的多张截图最终保持原始候选顺序,这里的 `cap` 是全局截图数量上限，而不是每条工具消息的截图上限。

 **InjectSelectedImages：把截图插回消息**：
 
```cs
private static List<ChatMessage> InjectSelectedImages(
    List<ChatMessage> kept,
    Dictionary<int, List<ChatMessage>> selectedByIndex)
```

它创建了一个新的列表，遍历了原消息，先添加原始工具消息之后，如果这个位置有选中的截图，就紧接着添加截图：

```cs
var result = new List<ChatMessage>(
    kept.Count + selectedByIndex.Count);
    
// 遍历原消息
for (var i = 0; i < kept.Count; i++)
{
    result.Add(kept[i]);

    if (selectedByIndex.TryGetValue(i, out var images))
    {
        result.AddRange(images);
    }
}
```


```
原始消息：

[User]
[Assistant: 调用工具]
[Tool: 执行结果]
[Assistant: 总结]

注入后：

[User]
[Assistant: 调用工具]
[Tool: 执行结果]
[Tool Screenshot]
[Assistant: 总结]
```

到这里位置，这个中间件讲完了！后面就是**AgentStreamTelemetryMiddleware** 中间件，这个负责观察模型的响应。

本身我们的ChatMessage一开始就是设计成了可以携带多模态内容了的，看这里：

```cs
if (content is FunctionResultContent fnRes)
{
    // 处理工具调用结果
}
```

这就是通过运行时类型判断区分不同内容。图片会消耗模型的上下文容量，但图片和文本token计费不一样，文本可以根据tokenizer来估算，图片可能取决于图片分辨率、图片切块数量、模型使用的视觉编码策略、是否进行了缩放或者压缩、还有具体的provider的计费和token计算规则。

### 观察模型响应

**AgentStreamTelemetryMiddleware** 的作用是观察模型的响应，我们上一个讲的中间件是负责请求发送之前的准备。

它是纯观测，意味着不负责裁剪消息、不决定工具选择，也不主动修改模型的请。先初始化本轮的观测状态：

```cs
var round = state.NextRound();
var thought = new StringBuilder();
var thoughtStarted = false;
TokenUsage? roundUsage = null;
```

这几个变量分别代表：

| 变量               | 作用                   |
| ---------------- | -------------------- |
| `round`          | 当前模型请求轮次             |
| `thought`        | 累积本轮推理文本             |
| `thoughtStarted` | 是否已经发送过 ThoughtStart |
| `roundUsage`     | 本轮 Token 用量          |
`state.NextRound()` 我们之前已经分析过，它通过原子递增获得轮次编号。

接受到模型传来的流式响应：

```cs
await foreach (var update in
    InnerClient.GetStreamingResponseAsync(
        messages, options, cancellationToken))
```

这里调用内部客户端，逐个获取模型响应片段，一个 `ChatResponseUpdate` 可能包含多个内容片段，因此还需要：

```cs
foreach (var part in update.Contents)
```

遍历其中的每个内容。

处理推理的文本：

```cs
if (part is TextReasoningContent reasoningPart
    && !string.IsNullOrEmpty(reasoningPart.Text))
{
    thought.Append(reasoningPart.Text);

    await writer.WriteAsync(
        thoughtStarted
            ? ChatStreamEvents.ThoughtDelta(reasoningPart.Text)
            : ChatStreamEvents.ThoughtStart(reasoningPart.Text),
        cancellationToken);

    thoughtStarted = true;
}
```

这里有两个动作，一个先积累文本，模型可能会分多次返回推理文本；最终thought中保存完整的本轮推理文本；第二个向外发送流式事件：

```cs
thoughtStarted
    ? ChatStreamEvents.ThoughtDelta(reasoningPart.Text)
    : ChatStreamEvents.ThoughtStart(reasoningPart.Text)
```

第一次收到推理文本时，发送 `ThoughtStart`，之后收到的文本增量则发送 `ThoughtDelta`。

这里需要区分：`writer` 负责把事件发送给外部消费者，而 `yield return update` 负责把模型响应继续传给上层的 ChatClient 调用链。两者不是同一条数据通道。

处理token的用量：

```cs
else if (part is UsageContent { Details: { } details })
{
    roundUsage = new TokenUsage(
        (int)(details.InputTokenCount ?? 0),
        (int)(details.OutputTokenCount ?? 0),
        (int)(details.CachedInputTokenCount ?? 0),
        (int)(details.ReasoningTokenCount ?? 0));
}
```

这里也是c#的属性模式匹配：

```cs
UsageContent { Details: { } details }
```

part必须是`UsageContent`，`Details` 必须不为 null，把 `Details` 赋值给变量 `details`。然后构建`TokenUsage`：

- InputTokenCount：输入 Token 数。
- OutputTokenCount：输出 Token 数。
- CachedInputTokenCount：缓存输入 Token 数。
- ReasoningTokenCount：推理 Token 数。

如果一次流中出现多个 `UsageContent`，当前代码会用后一个值覆盖前一个值，而不是累加。它隐含了本轮 Usage 信息通常只需要读取一次，或者最后一次包含完整用量的假设。

然后将模型的响应继续向上转发：

```cs
yield return update;
```

中间件虽然读取了模型响应，但并没有把响应全部消费掉，而是继续将它交给上层。

**本轮流结束后的处理**，当 `await foreach` 完成后，执行：

```cs
if (thought.Length > 0)
{
    state.AddStep(
        new ChatTraceStep(
            "thought",
            thought.ToString(),
            null,
            null,
            null,
            0,
            false));
}
```

如果本轮存在推理文本，就创建一条 `ChatTraceStep`，类型为 `"thought"`，保存完整推理文本。然后：

```cs
if (roundUsage is not null)
{
    state.AddUsage(roundUsage);

    await writer.WriteAsync(
        ChatStreamEvents.Usage(round, roundUsage),
        cancellationToken);
}
```

1. `state.AddUsage(roundUsage)`：将本轮用量累加到整个 Turn 的总用量。
2. `ChatStreamEvents.Usage(...)`：发送本轮 Token 使用情况事件。


到了这一步，我们就把两个类的职责给串了起来，前者对应了模型请求前，我们把消息裁切、截图注入、预算检查都给做了；这个中间件我们在模型响应过程中，可以采集推理文本，Token 统计，不会阻止，或者说不会堆推理过程产生什么影响。

### 工具调用环节

我们接下来应该看AgentToolAdapters，我们在此之前看过了整个Turn的执行调度、保存Turn状态、创建Agent和middleware，还有准备模型输入和观测模型输出，接下来就要深入到工具调用的地方了，这些地方很考验思维！

现在还没有深入的是：

```cs
var wrappedTools = AgentToolAdapters.WrapAll(
    tools, state, writer, logger);
```

这行代码背后的机制。函待解决的问题有四个，工具适配为什么要把`IAgentTool` 转换成模型框架认识的工具类型；模型生成的 JSON 参数是如何转换成 C# 方法参数的？；工具最终由谁调用，异步执行过程是怎样的？工具执行结果如何写入 `AgentTurnState`，又如何通过 Channel 通知前端？

我们现在该学习`AgentToolAdapters.cs`，现在会分成6个部分学习：

1. `WrapAll()`：工具适配与包装。
    
2. `InvocableClientAIFunction`：前端工具的执行。
    
3. `TracingServerAIFunction`：服务端工具的执行。
    
4. `CheckToolHealthAsync()`：工具失败检测与熔断。
    
5. `ExtractServerToolOutput()`：多模态工具结果解析。
    
6. `Clip()`、Base64 解码和图片类型检查：结果安全处理。

```cs
internal static class AgentToolAdapters
```

这个类不保存某个Turn的运行状态，状态都在State里呢，而是集中提供工具适配相关的静态方法和内部包装类。

tools是 `IReadOnlyList<IAgentTool>` 的，但模型框架最终需要的是： `List<AITool>`的，因此，`AgentToolAdapters` 承担的是一个适配器角色：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797683777200-5of0ft5n.webp)

这层包装类增加了额外的能力，包括了： 工具的调用开始和结束事件；执行耗时统计；工具结果记录；异常捕获；图片附件缓存；连续失败检查；

也就是说，它在适配接口的同时，给工具执行增加了统一的观测和管理能力。

WrapAll实现统一包装所有的工具：

```cs
public static List<AITool> WrapAll(
    IReadOnlyList<IAgentTool> tools,
    AgentTurnState state,
    ChannelWriter<ChatStreamEvent> writer,
    ILogger logger)
{
    var wrapped = new List<AITool>(tools.Count);

    foreach (var tool in tools)
    {
        if (tool is IClientTool clientTool)
        {
            wrapped.Add(
                new InvocableClientAIFunction(
                    clientTool, state, writer, logger));
        }
        else if (tool.Definition is AIFunction serverFn)
        {
            wrapped.Add(
                new TracingServerAIFunction(
                    serverFn, state, writer, logger));
        }
    }

    return wrapped;
}
```

`AITool` 是模型框架中的工具抽象类型，所以返回`List<AITool>`，后面的`CreateAgent()` 会把它们放到：

```cs
ChatOptions = new ChatOptions
{
    Tools = wrappedTools.Count > 0 ? wrappedTools : null
}
```

这样模型框架就可以获取到工具的名称、描述、参数schema，并在模型请求中提供这些工具定义。

这里会判断tool是否实现了`IClientTool`，实现了就转换为`IClientTool` 类型，并把转换之后的对象交给`clientTool`，然后创建一个专门负责前端工具调用的包装对象：

```cs
if (tool is IClientTool clientTool)
...
wrapped.Add(
    new InvocableClientAIFunction(
        clientTool, state, writer, logger));
```

这里类型判断是不是 `AIFunction`，是就创建一个负责服务端工具的包装对象。

```cs
else if (tool.Definition is AIFunction serverFn)
...
new TracingServerAIFunction(
    serverFn, state, writer, logger)
```

分的这么细是因为客户端和服务端工具执行的地方不一样，前端的可以通过 `IClientTool.InvokeAsync()` 发起调用，服务端的直接调用已有的 `AIFunction`。

他们要不同的执行适配器，两个包装类要继承不同的基类：

```cs
private sealed class InvocableClientAIFunction(...) : AIFunction
private sealed class TracingServerAIFunction(...) : DelegatingAIFunction(inner)
```

```
Client Tool
    ↓
InvocableClientAIFunction
    ↓
自己实现 InvokeCoreAsync()
    ↓
调用 IClientTool.InvokeAsync()

Server Tool
    ↓
TracingServerAIFunction
    ↓
调用 base.InvokeCoreAsync()
    ↓
执行原来的 AIFunction
```

负责在前端执行工具的类是 **InvocableClientAIFunction**，这个文件里我们最应该关注他，它定义工具的元数据如下：

```cs
private sealed class InvocableClientAIFunction(
    IClientTool clientTool,
    AgentTurnState state,
    ChannelWriter<ChatStreamEvent> writer,
    ILogger logger) : AIFunction
```

接受四个参数，真正的客户端工具、当前的turn状态、事件输出通道、日志记录器。然后重写三个属性：

```cs
public override string Name => clientTool.Definition.Name;
public override string Description => clientTool.Definition.Description;
public override JsonElement JsonSchema => clientTool.Parameters;
```

这三个属性很重要，因为模型需要知道如何使用工具。

| 属性            | 提供给模型的信息 |
| ------------- | -------- |
| `Name`        | 工具名称     |
| `Description` | 工具功能描述   |
| `JsonSchema`  | 工具参数结构   |
如果有一个客户端的工具长这样：

```json
{
  "name": "take_screenshot",
  "description": "获取当前桌面的截图",
  "parameters": {
    "type": "object",
    "properties": {
      "window": {
        "type": "string"
      }
    },
    "required": ["window"]
  }
}
```

模型就可以根据这些元数据决定是否调用它，以及应该生成什么参数。

>注意：这里的 `JsonSchema` 是参数结构定义，不是实际调用参数。

**InvokeCoreAsync** 是真正执行工具的入口：


```cs
protected override async ValueTask<object?> InvokeCoreAsync(
    AIFunctionArguments arguments,
    CancellationToken cancellationToken)
```

这个是核心办法，当模型框架决定要调用这个工具的时候，就会进入这个方法，几个类型需要理解：

- `AIFunctionArguments`：模型框架传入的工具参数集合。
- `ValueTask<object?>`：异步返回一个可为空的对象结果。
- `CancellationToken`：允许取消工具执行。

>`ValueTask` 是一种可用于异步返回的类型，在某些可能同步完成的场景中可以减少额外分配。不过这里方法内部实际执行了异步调用，不能简单认为使用它就一定更快。想了解看其他笔记

我们要获取工具调用的上下文：

```cs
var ctx = FunctionInvokingChatClient.CurrentContext;
```

`FunctionInvokingChatClient` 是前面 Factory 中注册的函数调用中间件，它在执行工具时提供当前调用上下文。

然后能获取到模型产生的callid，就使用它，如果没有就自己生成一个GUID，callid很重要！ 因为一个模型的响应会产生多个工具的调用，用callid可以将以下信息关联起来：

```
Tool Call
    ↓
工具执行
    ↓
工具执行结果
    ↓
工具截图
    ↓
Trace 记录
```

一次工具调用的关联标识符。

我们会序列化工具参数，把`AIFunctionArguments` 转成 `JsonElement`，因为工具参数不知要传给工具执行，还需要被记录到事件和执行的trace：

```cs
var argsJson = arguments.Count > 0
    ? JsonSerializer.SerializeToElement(arguments, WireOptions)
    : (JsonElement?)null;
```

然后发送工具调用事件，这一步没有执行工具，只是向外发布某个工具即将被调用，调用 ID 是什么，工具名称是什么，参数是什么。之后开始计时，并进入try，我们要转换参数并执行工具


```cs
await writer.WriteAsync(
    ChatStreamEvents.ToolCall(callId, Name, argsJson),
    cancellationToken);
    
...

var sw = Stopwatch.StartNew();
var dict = arguments.Count > 0
    ? arguments.ToDictionary(kv => kv.Key, kv => kv.Value)
    : null;
```

将 `AIFunctionArguments` 转成普通 Dictionary，随后真正执行工具：

```cs
var outcome = await clientTool.InvokeAsync(
    callId, dict, cancellationToken);
```

这里不是模型执行cs代码，模型生成的是工具调用意图和参数，`FunctionInvokingChatClient` 负责调度，而这个方法负责将调用转交给项目自己的 `IClientTool` 实现，这里就是harness的功能体现。

```
模型返回 Tool Call
       ↓
FunctionInvokingChatClient
       ↓
InvokeCoreAsync(arguments)
       ↓
IClientTool.InvokeAsync(...)
       ↓
客户端工具执行
       ↓
返回 ToolOutcome
```

我们处理工具返回的图片，先对工具返回文本进行长度限制。

```cs
var resultText = Clip(outcome.Result);
...

if (outcome.Attachments is { Count: > 0 })
{
    state.RecordToolImage(
        callId,
        AgentMessageFactory.BuildSyntheticToolImageMessage(
            Name,
            outcome.Attachments));
}
```

和之前的`AgentContextPreparationMiddleware` 联系起来了，如果工具返回了图片的附件，我们要根据工具名称和附件构造一条合成图片消息，使用callid将它保存到AgentTurnState，后续的ContextPreparation可以根据同一个callid找到这张图片，下一次模型请求的时候可以决定是否重新注入图片，这就是工具截图缓存机制的另一半。

我们之后会发送工具结果并记录Trace：

```cs
await writer.WriteAsync(
    ChatStreamEvents.ToolResult(
        callId,
        Name,
        resultText,
        sw.ElapsedMilliseconds,
        outcome.Failed),
    cancellationToken);
```

发送工具执行结果事件。


```cs
state.AddStep(
    new ChatTraceStep(
        "tool",
        null,
        Name,
        argsJson,
        resultText,
        sw.ElapsedMilliseconds,
        outcome.Failed));
```

把工具执行过程保存到当前 Turn 的 Trace 中。和之前的thought记录很像：

```
Thought Step：
记录模型推理内容。

Tool Step：
记录工具名称、参数、结果、耗时和失败状态。
```

最后：

```cs
await CheckToolHealthAsync(
    outcome.Failed,
    ctx,
    state,
    writer,
    cancellationToken);

return resultText;
```

检查工具健康状态、将结果返回给模型框架。

>发送给前端ToolResult 事件和返回给模型框架的 `resultText` 是两条不同用途的数据流。前者用于 UI 展示和执行观测，后者用于模型后续推理。

这里有两种异常处理方式，第一种捕获后直接抛出，因为取消就意味着调用方主动取消任务，不应该当普通的工具失败，第二种是其他异常，包括了写日志、异常消息截断、发送失败的ToolResult、添加失败的Trace Step、检查工具健康状态、返回异常文本。

>这里值得注意：普通异常不会继续向上抛出，而是被转换成一个失败结果返回。这样 Agent 有机会看到工具执行失败的信息，并决定下一步怎么做。


**TracingServerAIFunction** 是服务端工具的包装，这个相比客户端的工具来说要轻便一些。


```cs
private sealed class TracingServerAIFunction(
    AIFunction inner,
    AgentTurnState state,
    ChannelWriter<ChatStreamEvent> writer,
    ILogger logger) : DelegatingAIFunction(inner)
```

这里继承的是 `DelegatingAIFunction`，因为服务端工具本身已经是一个 `AIFunction`，不需要重新实现它的业务逻辑。

它的调用方法和 Client Tool 非常相似：

```cs
protected override async ValueTask<object?> InvokeCoreAsync(
    AIFunctionArguments arguments,
    CancellationToken cancellationToken)
```

不同之处在于真正执行工具的代码：

```cs
var raw = await base.InvokeCoreAsync(
    arguments,
    cancellationToken);
```

这里调用父类的委托的原始Funciton，因此：

```cs
InvocableClientAIFunction
    → clientTool.InvokeAsync()

TracingServerAIFunction
    → base.InvokeCoreAsync()
```

其余部分遵循相同设计，server tool还有**解析可能包含图片的服务端工具输出。**

工具失败怎么办，我们还要有工具失败检测和熔断机制：


```cs
public const int MaxIdleRounds = 3;
private static async Task CheckToolHealthAsync(...)
...
var iteration = ctx?.Iteration ?? state.CurrentRound;
var batchSize = ctx?.FunctionCount ?? 1;

var evaluation = state.RecordToolOutcome(
    iteration,
    batchSize,
    failed,
    MaxIdleRounds);
```

我们要把工具调用分批次进行统计，因为模型可能在同一轮响应中同时调用多个工具，三个工具可能并发执行，因此只看单个的话，就会有问题，不能单单因为某一个工具失败就默认这一轮都失败，所以 `RecordToolOutcome()` 会按 `iteration` 统计这一批工具的结果。

当一批工具全部执行完毕后：

- 只要有一个成功，就将连续失败轮数清零。
- 如果全部失败，连续失败轮数加一。
- 连续失败达到 3 轮，则建议触发熔断。

紧接着：

```cs
if (!evaluation.ShouldTripCircuitBreaker) return;
```

没有达到熔断条件就直接返回，如果达到条件：

```cs
if (ctx is not null) ctx.Terminate = true;
```

要求当前函数调用上下文终止执行。

然后：

```cs
if (state.TryTripCircuitBreaker())
{
    await writer.WriteAsync(
        ChatStreamEvents.Error(
            "tool_stuck",
            $"连续 {MaxIdleRounds} 轮工具调用全部失败，本轮已中止"),
        cancellationToken);
}
```

触发 Turn 级别熔断，并发送错误事件。

处理模型返回的信息，**ExtractFromAiContents：处理 AIContent**。


```cs
private static (
    string Text,
    bool IsError,
    List<DataContent> Images)
    ExtractFromAiContents(
        IEnumerable<AIContent> contents,
        List<DataContent> images)
```

遍历每个内容：

```cs
foreach (var item in contents)
```

如果是文本：

```cs
if (item is TextContent text &&
    !string.IsNullOrEmpty(text.Text))
{
    lines.Add(text.Text);
}
```

如果是图片：

```cs
else if (item is DataContent data &&
         IsSupportedImageMime(data.MediaType) &&
         images.Count < ChatAttachment.MaxPerMessage)
{
    images.Add(data);
    lines.Add(
        $"[image: {data.MediaType}, {data.Data.Length} bytes]");
}
```

这里有两个动作：

1. 把原始图片数据保存在 `images` 中。
2. 在文本结果中添加一条图片摘要。

不能把图片直接转换为文本，真正的图片数据仍然保存在 `DataContent` 中，之后可以构造成多模态消息。

对于其他内容：


```cs
else
{
    lines.Add(JsonSerializer.Serialize(item, WireOptions));
}
```

则将其序列化成 JSON 字符串，避免直接丢失内容，最后：

```cs
return (string.Join("\n", lines), false, images);
```

把所有文本内容拼接起来。

MCP结果的解析**ExtractFromJsonElement**，这个是最为复杂的解析分支，注释中已经告诉我们它要识别一种标准 MCP 工具结果结构：


```json
{
  "content": [
    {
      "type": "text",
      "text": "执行成功"
    },
    {
      "type": "image",
      "data": "BASE64_IMAGE_DATA",
      "mimeType": "image/png"
    }
  ],
  "isError": false
}
```

其中：

- `content` 是内容数组。
- `text` 表示文本内容。
- `image` 表示图片内容。
- `data` 是 Base64 编码的图片。
- `mimeType` 表示图片媒体类型。
- `isError` 表示工具是否返回错误。

如果 JSON 本身是字符串，就直接提取字符串。

然后判断是否存在标准的 `content` 数组：

```cs
if (json.ValueKind == JsonValueKind.Object
    && json.TryGetProperty("content", out var contentArr)
    && contentArr.ValueKind == JsonValueKind.Array)
```

如果符合条件，就进一步读取 `isError`：


```cs
var isError = json.TryGetProperty(
        "isError", out var errProp)
    && errProp.ValueKind == JsonValueKind.True;
```

这里的逻辑是：

只有属性存在，而且 JSON 值为 `true`，才认为工具执行失败。接下来遍历内容块：

```cs
foreach (var block in contentArr.EnumerateArray())
```

如果是文本块：

```cs
if (string.Equals(
        type,
        "text",
        StringComparison.OrdinalIgnoreCase)
    && block.TryGetProperty("text", out var txt)
    && txt.ValueKind == JsonValueKind.String)
```

就把文本加入 `StringBuilder`。如果是图片块：

```cs
else if (string.Equals(
             type,
             "image",
             StringComparison.OrdinalIgnoreCase)
         && block.TryGetProperty(
             "data", out var b64Prop)
         && b64Prop.ValueKind == JsonValueKind.String)
```

则提取 Base64 字符串，并读取 MIME 类型，接下来：

```cs
if (IsSupportedImageMime(mime)
    && images.Count < ChatAttachment.MaxPerMessage
    && TryDecodeBase64(b64Prop.GetString(), out var bytes))
```

必须同时满足三个条件：

1. 图片 MIME 类型受支持。
2. 图片数量没有超过每条消息的上限。
3. Base64 解码成功，并且图片大小符合限制。

满足后：

```cs
images.Add(new DataContent(bytes, mime));
```

图片数据就被转换成了 `DataContent`。这就是从 MCP 图片结果到框架多模态内容类型的转换过程。

现在整个工具调用链可以串起来，就可以大致了解Agent工具调用的生命周期了：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797685731230-1xtia5g3.webp)


## WebSearch工具

为了更好的进行搜索和使用，控制trace，我们不会使用deepseek的托管搜索工具，而是去自己实现一套工具，并注册进去。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1796030695888-r8dzdwsf.webp)

服务商适配上，向 Tavily / Brave / Exa 发一次 POST，处理鉴权、限流、格式转换使我们需要做的，检索内核层上，需要做爬虫集群、倒排索引、时效性、反爬对抗、正文抽取、排序去重。

但是一般不会去动第三层，因为 Bing Search API 已经在 2025-08-11 被微软彻底下线，Google CSE 也对新客户关闭了；所以现在业内没有任何人自建这一层，大家都是调用别人的搜索 API。这是 2026 年的常识，并不算放弃难度。


## Human In the Loop

Plan模式是一种行为范式，先只读探索生成计划 → 人工确认 → 再执行。

Workflow/图模型是实现这种范式的一种编排机制。如果去掉MAF的代码之后，本质就是三个计算/控制原语：


```
T1(只读上下文)            → Plan 数据
P(挂起，等外部 Decision)  → Decision 数据
T2(上下文 + Plan + Decision) → 副作用 + 文本
```

节点靠消息类型和边来触发，数据沿着边流动；计划内容是运行时数据，驱动Executor的行为。但是图拓扑本身不是数据驱动的，三个节点、两条边是编译器写死的，Planner 生成的 steps/options不会动态、生成新节点或者新边，只是塞进Prompt 和 DTO。

不能用流程图来表达这个计算模型，因为它没有条件菱形、没有转移表；因此是数据流图，而非控制流流程图。

Microsoft.Agents.AI.Workflows能够为我们提高有向图编排WorkflowBuilder和请求端口挂起的原语： `RequestPort<TReq, TRes>`和工具物理隔离配合跨进程TaskCompletionSource 完成的，因此实现难度可以说不大。

以我的plan模式实现为例：

```mermaid
flowchart TD
    subgraph FE["remote-Agent 渲染进程"]
        UI["Plan 模式开关 + 输入框"] --> TURN["services/agentTurn.ts<br/>streamAgentTurn(mode: 'plan')"]
        CARD["审批卡片<br/>批准 / 取消 · 选项 · 自定义指令"] --> SUB["submitAgentPlanDecision()"]
        TURN --> H["handlers<br/>planRequested / planResolved"]
    end

    subgraph SDK["@kiriyama-agent/remote-sdk"]
        MC["MafClient<br/>streamChat / submitPlanDecision"]
    end

    subgraph DESK["Electron 主进程"]
        BR["N-API 宿主 (node-api-dotnet)"]
    end

    subgraph NATIVE["Maf.Agent 程序集 (.NET 10)"]
        EXP["Native/Exports.cs<br/>MafAgentModule.Invoke"]
        RUN["Application/AgentTurnRunner.cs<br/>ProduceAsync：按 mode 分流"]
        PLAN["Application/AgentPlanWorkflow.cs<br/>★ 本次学习主题"]
        OTHER["StreamDirectTurnAsync（agent）<br/>AgentStudyWorkflow（study）"]
    end

    TURN --> MC --> BR --> EXP --> RUN
    RUN -- "mode == 'plan'" --> PLAN
    RUN -- "其他模式" --> OTHER
    SUB --> MC
    PLAN -- "plan_approval_requested 事件" --> H
    SUB -. "投递 PlanDecisionDto 唤醒挂起的 RequestPort" .-> PLAN

```

`AgentTurnRunner.ProduceAsync` 的分流逻辑就是这一节的定位锚点：

```cs
// apps/remote-Agent/native/Application/AgentTurnRunner.cs
var normalizedMode = (mode ?? "agent").Trim().ToLowerInvariant();
...
if (normalizedMode == "plan")
{
    await AgentPlanWorkflow.ExecuteAsync(
        BuildAgent, trimmed.Messages, capabilities.Tools, state,
        registerPlanWaiter, writer, cancellationToken, capabilities.McpServerInstructions);
}
```

agent和plan是合用一个回合的外壳，只有回合内部的驱动方式不同，回合外壳包括：鉴权与裁剪上下文、流事件通道、Trace 记录、结果保存到数据库、`TurnStarted/TurnFinished`。

如果只是把mode当做一个简单的system prompt就会带来很大的问题，所以才需要workflow：

我们需要在规划期不动代码（越权修改）；高风险改动需要人确定；规划结论要传给执行阶段；

因此我们在planner阶段只挂载了工具，写工具既没有对应的 `Function`，也不在 agent 上。

**`RequestPort` 挂起**：工作流在中间暂停，等前端审批卡片回传 `PlanDecisionDto` 才继续

Planner 输出结构化 JSON → 拼成 `approvalContext` 追加成 exec 阶段的消息。

在概念上，流水线大为下：

```mermaid
flowchart LR
    A["用户 prompt"] --> B["Planner 阶段<br/>只读工具集 · 上限 15 轮"]
    B --> C["PlanProposal<br/>title / summary / steps / options / question"]
    C --> D["RequestPort<br/>挂起等待人工决策"]
    D -- "Approved" --> E["Executor 阶段<br/>全量读写工具"]
    D -- "Rejected" --> F["直接回一句取消说明<br/>工作区零改动"]

```

### 只读模式失守的情况

即便只读不写的约束写在了Instructions 里，它依然只是概率约束。真正的失守场景按危险程度排序：

| 失守条件          | 为什么在这份代码里成立                                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **竞争指令**      | `baseMessages` 里用户说的是「帮我实现 X」。工具 schema 里有 `write_file`，模型先验就是「有写工具 + 用户要功能 = 动手改」。约束和意图互相打架，由模型临场判断胜负                                     |
| **并行批里混入写调用** | `AllowMultipleToolCalls = true` + `AllowConcurrentInvocation = true`。一轮里模型可以同时发 `read_file` 和 `write_file`，**中间没有任何可干预点**，prompt 一句提醒来不及介入 |
| **15 轮自治漂移**  | planner 有 15 轮迭代预算。读了一堆文件后，「我已经看清楚了，顺手就改了」是很典型的漂移                                                                                          |
| **静默且不可逆**    | 代码里没有 git 快照 / 回滚，规划期真写了文件就回不去；而用户点「取消」时，`executePhase` 会输出 **「已取消本次计划执行，未对工作区进行任何修改」**——这句话就变成谎话，而且用户会信                                   |
而且MCP 工具和客户端工具的**名字不由这里控制**。`post_message`、`append_note`、`insert_text`、`format_document`、`save_file`、`commit` 全都过得了这个过滤器。

因此物理隔离不是绝对的安全。


### 执行端职责

我们需要来学习一下plan的职责边界问题，可以看看参数签名，`AgentPlanWorkflow` 的入参签名很值得仔细观察：

```cs
public static async Task ExecuteAsync(
    Func<string, string?, IReadOnlyList<IAgentTool>, int, ChatClientAgent> agentFactory,
    List<ChatMessage> baseMessages,
    IReadOnlyList<IAgentTool> allTools,
    ...
    Func<string, TaskCompletionSource<PlanDecisionDto>>? registerPlanWaiter,
    ChannelWriter<ChatStreamEvent> writer, ...)

```

我们关注的是这两个委托，`agentFactory(name, instructions, tools, rounds) → ChatClientAgent` 负责：中间件管道、熔断、MCP 指引等。

`registerPlanWaiter(requestId) → TaskCompletionSource<PlanDecisionDto>` ，用户的审批也不管，而是只要等某个 requestId 的决策注册出去，等待外部 `Chat.submitPlanDecision` 唤醒。

不属于执行端的还有负责消息组装的AgentMessageFactory、负责上下文裁切的AgentContextWindow、负责事件协议与trace的`ChatStreamEvents` / `AgentTurnState`、负责持久化的AgentTurnPersister。

末尾的12行就是整个maf的全部骨架

```cs
var plannerNode  = planPhase.BindAsExecutor("PlannerExecutor");
var approvalPort = RequestPort.Create<PlanProposalDto, PlanDecisionDto>("PlanApprovalPort");
var executorNode = executePhase.BindAsExecutor("PlanExecutor");

var workflow = new WorkflowBuilder(plannerNode)
    .WithName("MafAgentPlanWorkflow")
    .AddEdge(plannerNode, approvalPort)
    .AddEdge(approvalPort, executorNode)
    .WithOutputFrom(executorNode)
    .Build();

await using var run = await InProcessExecution.RunStreamingAsync(workflow, "start", cancellationToken: cancellationToken);
await foreach (var wfEvent in run.WatchStreamAsync(cancellationToken)) { ... }

```

>注意：这段代码**没有执行任何业务逻辑**。它只描述有哪些节点、谁把数据交给谁。真正的规划逻辑在 `planPhase` 这个 lambda 里，而此刻 lambda 还没有被**调用**。Workflow 不等于 Agent。Workflow 负责规定执行步骤和数据流，Agent 负责在某个执行步骤中完成智能任务。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797696279254-y03b4cmj.webp)

planPhase整段14行，但是做了7个职责：

```cs
Func<string, IWorkflowContext, CancellationToken, ValueTask<PlanProposalDto>> planPhase = async (_, _, ct) =>
{
    var plannerRounds = Math.Min(MaxPlannerRounds, state.MaxRounds);                      // ④-1
    var plannerAgent  = agentFactory("MafPlannerAgent", PlannerSystemInstructions,
                                     readOnlyTools, plannerRounds);                       // ④-2
    var rawPlanJson = new StringBuilder();
    await foreach (var update in plannerAgent.RunStreamingAsync(baseMessages, cancellationToken: ct))
    {
        if (!string.IsNullOrEmpty(update.Text)) rawPlanJson.Append(update.Text);          // ④-3
    }

    currentProposal = ParsePlanProposal(rawPlanJson.ToString());                          // ④-5 / ④-6
    state.AddStep(new ChatTraceStep("thought",
        $"已生成执行计划：{currentProposal.Title}（共 {currentProposal.Steps.Count} 步）",
        null, null, null, 0, false));                                                     // ④-7
    return currentProposal;                                                               // ④-8
};
```

它会计算轮次的预算，会去创建agent，会去消费流式响应，但是只做拼接，没有`writer.WriteAsync`，`RunStreamingAsync` 返回的是 `ChatResponseUpdate` 流。这里只把 `update.Text` 收集起来，**不推给前端**：

```cs
if (!string.IsNullOrEmpty(update.Text)) rawPlanJson.Append(update.Text);
```

planner 输出的是那段 JSON。如果把它作为 `MessageDelta` 推给用户，用户会看到一大段 `{"title": ...}`。所以规划期的**正文**不进对话流。

还会把自由文本转换为合法的json  `ParsePlanProposal`，而后不为null。

```cs
currentProposal = ParsePlanProposal(rawPlanJson.ToString());
```


```mermaid
flowchart TD
    P["planPhase 的返回值"] --> PORT["approvalPort<br/>（类型化边，编译器看得见）"]
    C["闭包 currentProposal"] -.-> EXE["executePhase<br/>（旁路，编译器看不见）"]

```

写完了trace的摘要之后，返回，传递输出。

```cs
return currentProposal;
```

这一行就是**向边发送消息**，到这里，`planPhase` 已经完成它全部七个职责，**下一个动作在它体内不会发生**：把消息送给 port 由工作流运行时做，把卡片推给用户由 `ExecuteAsync` 的事件循环做。

### 节点

在workflow里，一个节点是一个固定形状的委托：

```cs
Func<string, IWorkflowContext, CancellationToken, ValueTask<PlanProposalDto>> planPhase = ...
```
这个签名中的三部分都有含义，框架的约定如下：

string是上游边送来的消息，被写成 `_`，因为真正输入是闭包里的 `baseMessages`。IWorkflowContext是工作流上下文（跨节点共享数据、发事件用），也被写成 `_`，本文件不使用。

运行时的取消信号不讲，一直向下传递到 `RunStreamingAsync`。

返回的是一个`ValueTask<PlanProposalDto>`，会被送到下游边的消息。

`BindAsExecutor("PlannerExecutor")` 是拿一个普通的委托，按照签名推导`TIn = string`、`TOut = PlanProposalDto`，注册成一个节点。不需要写 `class PlannerExecutor : Executor<string, PlanProposalDto>`。

我们建图完了之后，处理的第一个参数是start：

```cs
await using var run = await InProcessExecution.RunStreamingAsync(workflow, "start", cancellationToken: cancellationToken);
await foreach (var wfEvent in run.WatchStreamAsync(cancellationToken)) { ... }
```

`"start"` 就是要送进起始节点的消息，起始节点是 `new WorkflowBuilder(plannerNode)` 指定的 `plannerNode`，而它的 `TIn` 是 `string`，所以传 `"start"` 才能通过类型检查。

这个就是给工作流提供一个启动信号，值本身是没有业务含义的，这也解释了为什么 lambda 里写 `_`。

### 边

说完了节点，我们来说边，边是一种带类型的消息通道，这是最容易低估、却最影响设计的一点。

```cs
.AddEdge(plannerNode, approvalPort)     // planner 的 TOut  →  port 的 TIn
.AddEdge(approvalPort, executorNode)    // port 的 TOut     →  executor 的 TIn
```

`AddEdge(from, to)` 能够成立的前提是：`from` 的输出类型能赋给 `to` 的输入类型。因此：

```cs
RequestPort.Create<PlanProposalDto, PlanDecisionDto>("PlanApprovalPort")
                //            ↑ 入        ↑ 出
```

>**`planPhase` 的返回类型属于工作流拓扑的一部分，并非内部实现细节。** 你把它从 `PlanProposalDto` 改成 `string`，`AddEdge(plannerNode, approvalPort)` 就无法成立。


这正是 `ParsePlanProposal` 存在的原因：模型输出的是自由文本，而**边需要类型化消息**，所以中间必须有一个把「文本」转换成「类型」的转换器。转换器做得再粗糙，也必须转换成功。

最后的run是事件出口+响应入口：

```cs
await using var run = await InProcessExecution.RunStreamingAsync(workflow, "start", ct);
await foreach (var wfEvent in run.WatchStreamAsync(ct)) { ... await run.SendResponseAsync(...); }
```

RunStreamingAsync会启动这个图并返回一个run对象，他不会执行到结束，- 只执行到第一个挂起点。

WatchStreamAsync 来读取工作流的事件流，只读取一次，读完了就结束。因为Maf里数据只能沿着edge流动，沿着edge投递只能由运行时完成，一个 executor 的输出消息，只能由**该 executor 自己执行产生**。但 `RequestPort` 的输出 `PlanDecisionDto` 有个特殊性质，它不是工作流图内的执行器产生的，是来自用户，所以 MAF 的 `RequestPort` 执行时会做一件事：

```
RequestPort<PlanProposalDto, PlanDecisionDto> 收到 PlanProposalDto
        ↓  不产生输出消息
        发出一个 RequestInfoEvent（内含 ExternalRequest：请求 id + 请求载荷）
        ↓
        该分支进入 pending external request 状态，无节点可调度

```

此时工作流**在等一个外部响应**，所以运行时无法继续。`WatchStreamAsync` 的事件流不会关闭，但不再有新事件。

于是需要一个从宿主进入工作流内部的反向通道：**`run.SendResponseAsync`**。整个 MAF 外部交互 API 就两个方向：

```mermaid
flowchart LR
    subgraph RUN["Run（工作流运行实例）"]
        WF["workflow 图"]
    end
    WF -- "WatchStreamAsync<br/>事件流出：RequestInfoEvent / ExecutorCompleted / Output" --> HOST["宿主（ExecuteAsync 的事件循环）"]
    HOST -- "SendResponseAsync<br/>响应流入：ExternalResponse" --> WF

```





SendResponseAsync 是向待处理外部请求提交响应的唯一 API，

### `planPhase`的周期


 `planPhase` 是在什么阶段被调用的：
 
```mermaid
sequenceDiagram
    participant EX as ExecuteAsync 主流程
    participant WF as 工作流运行时
    participant PN as plannerNode<br/>（planPhase 的 lambda）
    participant AG as MafPlannerAgent
    participant PT as PlanApprovalPort

    EX->>EX: 过滤 readOnlyTools<br/>（不调用任何模型）
    EX->>EX: 定义 planPhase / executePhase<br/>★ 只是"声明"，一行都不执行
    EX->>WF: Build() + RunStreamingAsync(workflow, "start")
    WF->>PN: 调度 plannerNode，把 "start" 送进去
    PN->>PN: ★ 此刻 lambda 体才第一次运行
    PN->>AG: agentFactory("MafPlannerAgent", ...) 造 agent
    PN->>AG: RunStreamingAsync(baseMessages)
    AG-->>PN: 流式 update（含工具调用、推理）
    PN->>PN: 拼 rawPlanJson → ParsePlanProposal
    PN-->>WF: return PlanProposalDto
    WF->>PT: 把 PlanProposalDto 经边送出
    PT-->>EX: RequestInfoEvent 出现在 WatchStreamAsync 里
    EX->>EX: 推送审批卡片 + 等用户（工作流在此挂起）

```

这里可以看出，建图的时候不会调用模型，不会创建agent，只有节点被调度时，lambda 才执行。而且只会执行一次，`AddEdge` 是一条链，没有回边 → planner 节点在一轮 Plan 里只运行一次，这正是 `currentProposal` 可以用闭包变量的前提（上一节说的「旁路」）。


### `executePhase`全量工具的执行阶段

```cs
Func<PlanDecisionDto, IWorkflowContext, CancellationToken, ValueTask<string>> executePhase = ...
```

|位置|`planPhase`|`executePhase`|类型从哪来|
|---|---|---|---|
|入参|`string`（`"start"`）|**`PlanDecisionDto`**|来自 `approvalPort` 的 `TOut`|
|出参|`PlanProposalDto`|**`string`**|去向 `WithOutputFrom(executorNode)`|
|上下文 / ct|同|同|固定约定|

入参类型是被 `RequestPort.Create<PlanProposalDto, PlanDecisionDto>` 的第二个类型参数**倒推固定**的；出参类型由 `.WithOutputFrom(executorNode)` 决定为工作流的最终输出。

审批节点把用户的决策交给 Executor，如果用户拒绝了：

```cs
if (!decision.Approved)
{
    var cancelNote = ...;

    state.AppendAnswer(cancelNote);

    await writer.WriteAsync(
        ChatStreamEvents.MessageDelta(cancelNote), ct);

    return cancelNote;
}
```

这里没有创建 Executor Agent，也没有执行任何工具。

>注意，`return cancelNote` 只代表当前 Executor 委托返回了结果。外层 Workflow 是否继续完成，要结合 Workflow 的边和运行机制来看。

我们要把审批结果交给**Executor** ：

```cs
var plan = currentProposal ?? ParsePlanProposal(string.Empty);

var approvalContext = BuildApprovedExecutionPrompt(
    plan,
    decision);
```

这里的 `currentProposal` 是一个外层局部变量，两个委托都捕获了它，因此 Planner 可以写入，Executor 可以读取。

当前 Workflow 的审批 Port 定义为：

```cs
RequestPort.Create<PlanProposalDto, PlanDecisionDto>(
    "PlanApprovalPort");
```

它接收计划并返回用户决策，所以 Executor 的直接输入是 `PlanDecisionDto`，而不是 `PlanProposalDto`。

当前实现通过闭包保留 Planner 产生的计划，再通过 `PlanDecisionDto` 接收用户的选择，这是一种简洁的实现方式，但它也意味着 Planner 和 Executor 依赖同一个 `ExecuteAsync` 调用作用域中的 `currentProposal`。

最终拓扑：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797696743605-810uhdnm.webp)

### 工作流的最终输出**WithOutputFrom**

.WithOutputFrom(executorNode) 它指定 `executorNode` 的输出作为这个 Workflow 的输出。因为 Planner 的计划只是中间结果，最终工作流的业务结果是 Executor 的执行结果。

我们启动workflow和处理事件流：

```cs
await using var run = await InProcessExecution.RunStreamingAsync(
    workflow,
    "start",
    cancellationToken: cancellationToken);
```


**InProcessExecution.RunStreamingAsync** 是进程内的workflow执行器

|参数|含义|
|---|---|
|`workflow`|已经构建好的 Workflow|
|`"start"`|初始输入|
|`cancellationToken`|取消控制|

这里的 `"start"` 会作为工作流初始输入传入 Planner Executor，因为 `planPhase` 的第一个参数是 `string`，所以类型是匹配的。

`await using` 表示这个运行实例实现了异步释放接口，离开作用域时会自动执行异步清理。

这里的 `run` 代表一次实际的 Workflow 运行实例，不是 Workflow 定义本身。

**WatchStreamAsync** 可以去监听工作流事件：

```cs
await foreach (var wfEvent in run.WatchStreamAsync(cancellationToken))
{
    // ...
}
```

因为workflow的执行可不是那么简单的去await：

```cs
await planner;
await approval;
await executor;
```

而是由 Workflow Runtime 调度各个节点，外部代码通过 `WatchStreamAsync()` 监听工作流执行过程中产生的事件。

```cs
if (wfEvent is RequestInfoEvent reqInfo)
```

也就是说，当工作流运行到需要外部响应的 RequestPort 时，会产生一个请求信息事件，让外部代码接管请求处理器，这就是人工审批能够介入 Workflow 的关键。

**TryGetDataAs** 提取请求的数据：


```cs
if (reqInfo.Request.TryGetDataAs<PlanProposalDto>(
    out var proposal)
    && proposal is not null)
```

这里是从 Workflow 发出的 Request 中提取指定类型的数据：PlanProposalDto，`TryGetDataAs<T>()` 是一种安全尝试转换的模式，它通过 `out` 参数返回提取出来的数据，并通过 `bool` 表示是否成功。

因此这里的判断包含两个条件：

1. Request 中的数据可以转换为 `PlanProposalDto`。
2. 提取出来的 proposal 不是 null。

随后：

```cs
await writer.WriteAsync(
    ChatStreamEvents.PlanApprovalRequested(proposal),
    cancellationToken);
```

把计划审批请求转换为项目自己的 `ChatStreamEvent`，发送给前端。

这里体现了两个不同的事件体系：

|事件体系|用途|
|---|---|
|Microsoft Agent Framework Workflow Event|通知应用 Workflow 内部发生了什么|
|项目自己的 `ChatStreamEvent`|通知前端应该展示什么|

Workflow 不需要知道前端如何展示审批卡片，项目通过事件适配完成了两者之间的转换。

**人工审批是如何把用户输入送回 Workflow 的**？


```cs
PlanDecisionDto decision;

if (registerPlanWaiter is not null)
{
    var waiter = registerPlanWaiter(proposal.RequestId);

    await using var reg = cancellationToken.Register(
        () => waiter.TrySetCanceled(cancellationToken));

    decision = await waiter.Task;
}
else
{
    var rec = proposal.Options.FirstOrDefault(o => o.Recommended)
        ?? proposal.Options.FirstOrDefault();

    decision = new PlanDecisionDto(
        true,
        rec?.Id,
        rec?.Label,
        null);
}
```

**registerPlanWaiter** 是一个可空委托：

```cs
Func<string, TaskCompletionSource<PlanDecisionDto>>?
    registerPlanWaiter
```


`TaskCompletionSource<T>` 是一个非常重要的 .NET 异步同步原语，它可以允许一个地方创还能一个没有完成的Task，另一个地方在未来某个时刻完成它。

比如说：

```cs
var tcs = new TaskCompletionSource<string>();

// 当前方法等待
var task = tcs.Task;
...
// 另一个地方完成任务
tcs.SetResult("Hello");

// 原先等待的地方继续执行
var result = await task;
```


这里没有必要一直阻塞一个线程，`await` 会挂起当前异步方法，等 Task 完成后再继续。


```cs
var waiter = registerPlanWaiter(proposal.RequestId);
```

注册一个和当前计划请求关联的等待器，它解决的是异步交互中的请求关联问题。

```
连接 A：
  RequestId = 123
  等待用户审批

连接 B：
  RequestId = 456
  等待用户审批
```

当用户在前端提交审批结果时，服务端可以通过 RequestId 找到对应的 `TaskCompletionSource`，完成正确的等待任务，否则，当多个用户或多个会话同时进行 Plan 审批时，就可能把一个人的决策交给另一个 Workflow。

**cancellationToken.Register** 这个表示当外部的cancellationToken被取消的时候，执行注册的回调，我们的回调工作是：

```cs
waiter.TrySetCanceled(cancellationToken);
```

将等待中的 Task 标记为取消。


```cs
decision = await waiter.Task;
```

就不会无限等待一个已经取消的请求。

这里还要区分两种取消：

- `CancellationToken`：外部通知当前操作取消。
- `TaskCompletionSource`：负责把这个取消结果传递给正在等待的异步方法。

如果调用方没有提供 `registerPlanWaiter`，就选择推荐方案；如果没有推荐方案，则选择第一个选项。然后创建一个批准的 `PlanDecisionDto` ：

```cs
else
{
    var rec = proposal.Options.FirstOrDefault(o => o.Recommended)
        ?? proposal.Options.FirstOrDefault();

    decision = new PlanDecisionDto(
        true,
        rec?.Id,
        rec?.Label,
        null);
}
```

不过在真实产品中，如果操作具有较高破坏性，我会建议没有审批能力时默认拒绝，而不是自动批准。这属于产品安全策略，和当前代码实现的自动审批回退是两回事。

下面是最为关键的一行 **SendResponseAsync**。


```cs
await writer.WriteAsync(
    ChatStreamEvents.PlanApprovalResolved(decision),
    cancellationToken);

await run.SendResponseAsync(
    reqInfo.Request.CreateResponse(decision));
```

第一行里告诉了前端审批已经完成，第二行将用户的决策交给workflow runtime，这才是 Workflow 从暂停状态恢复的关键。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797752767235-0dd90fdm.webp)

这里需要记住：

**TaskCompletionSource 负责等待外部应用层的用户输入；SendResponseAsync 负责把响应真正交回 Workflow Runtime。**

两者不是同一个机制。

## 个人的思考

如果未来我们想要让Agent Runtime去支持多个用户额度多个并发会话，可以把一次Agent会话设计成一个独立的Scope作用域，让会话级的资源和状态在Scope生命周期内创建，共享和释放。

DI Scope可以实现依赖注入容器中的服务的生命周期边界，**Agent Session** 业务层面的会话生命周期边界。

每个用户都有自己的项目，甚至可能同时打开多个会话，这些数据是不能相互污染的，因此可以把每个会话看成一个独立的运行环境。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797753152305-gnt35onr.webp)

这样，A 的工具调用和状态更新不会影响 B。

可以考虑这样的服务生命周期：

| 服务                   | 生命周期                    | 原因          |
| -------------------- | ----------------------- | ----------- |
| `IChatClientFactory` | Singleton               | 共享模型客户端创建能力 |
| `AgentToolRegistry`  | Singleton               | 工具定义注册表     |
| `AgentSession`       | Scoped                  | 单个会话的状态     |
| `AgentSessionState`  | Scoped                  | 会话级状态       |
| `AgentTurnState`     | Transient / 每 Turn 显式创建 | 每次请求独立      |
| `AgentTurnRunner`    | Scoped 或 Transient      | 取决于是否有实例状态  |
不能认为一次http请求的DI Scope就等于一个Agent Session，用户大概率是通过ws来连接，连接上进行多个Agent Turn，此时：

```
WebSocket Connection
    |
    +-- Agent Session A
    |      |
    |      +-- Turn 1
    |      +-- Turn 2
    |
    +-- Agent Session B
           |
           +-- Turn 1
```

一个连接可以有多个会话，一个会话也可能在连接断开后继续存在。更推荐由业务层的 `AgentSessionManager` 管理 Session，并为每个 Session 创建独立的 DI Scope：

```cs
public sealed class AgentSessionManager(
    IServiceScopeFactory scopeFactory)
{
    public async Task RunSessionAsync(
        string sessionId,
        CancellationToken cancellationToken)
    {
        await using var scope =
            scopeFactory.CreateAsyncScope();

        var session = scope.ServiceProvider
            .GetRequiredService<AgentSession>();

        await session.RunAsync(
            sessionId,
            cancellationToken);
    }
}
```

这只是生命周期示意。实际实现还需要处理 Session 的创建、恢复、并发访问和释放。



