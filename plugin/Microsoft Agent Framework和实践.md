---
date: 2026-11-25
tags:
  - maf
  - agent
  - plugin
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

## WebSearch工具

为了更好的进行搜索和使用，控制trace，我们不会使用deepseek的托管搜索工具，而是去自己实现一套工具，并注册进去。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1796030695888-r8dzdwsf.webp)

服务商适配上，向 Tavily / Brave / Exa 发一次 POST，处理鉴权、限流、格式转换使我们需要做的，检索内核层上，需要做爬虫集群、倒排索引、时效性、反爬对抗、正文抽取、排序去重。

但是一般不会去动第三层，因为 Bing Search API 已经在 2025-08-11 被微软彻底下线，Google CSE 也对新客户关闭了；所以现在业内没有任何人自建这一层，大家都是调用别人的搜索 API。这是 2026 年的常识，并不算放弃难度。

## 将流式对话回合包装为可订阅事件流

把一轮的会话回合包装为可订阅的事件流，`IAsyncEnumerable<ChatStreamEvent>`，同时在模型调用、工具执行、上下文裁剪和持久化环节来控制，能够限长、增加容错。这种写法在工业界里是主流做法，单次回合或者叫做Turn包装为统一、强类型的可订阅事件流、SSE流、Async Iterator，本质上就是把黑盒的请求、响应拆成了可观测、可拦截、可控的状态事件流。

这个过程也是为了更好地和前端交互，我们在常见的agent工具里可以看到ReAct循环的细节，执行包含了思考——调用工具——工具返回——正式回复——用量/完成/错误。事件流可以让前端或者调用方能够实时渲染中间过程。

并且这种设计模型可以在事件流与底层客户端/Tool的包装之间，做token预算熔断、敏感内容和工具参数的审计，结果截断和耗时统计，避免把这些横切关注点塞进业务提示词或主循环里。

通过CancellationToken或者异步流取消，用户在点击停止的时候也可以沿着调用链向下传播来来种植模型请求或者在执行的工具。能够统一背压与取消传播。

流结束后再统一落库，发通知或者触发后续的工作流，执行器本身只需要专注产出事件。


```cs
public async IAsyncEnumerable<ChatStreamEvent> RunAsync(
	PreparedChatTurn turn,
	[EnumeratorCancellation] CancellationToken cancellationToken = default,
	int? requestedMaxContextTokens = null)
{
	var channel = Channel.CreateUnbounded<ChatStreamEvent>(new UnboundedChannelOptions
	{
		SingleReader = true,
		SingleWriter = false
	});

	var producer = ProduceAsync(turn, requestedMaxContextTokens, channel.Writer, cancellationToken);

	await foreach (var evt in channel.Reader.ReadAllAsync(cancellationToken))
	{
		yield return evt;
	}

	await producer;
}
```

 `[EnumeratorCancellation] CancellationToken cancellationToken = default,` 是8.0引入的一个特性，专门用在`async IAsyncEnumerable<T>` 异步流方法的 `CancellationToken` 参数上。
能够把外部传给`await foreach (... .WithCancellation(ct))`的取消令牌，合并绑定到当前异步迭代器方法自身`CancellationToken`的参数上。

### 读取流

并且能使用yield return也是因为`IAsyncEnumerable<ChatStreamEvent>`，8.0引入的异步迭代器，允许方法里同时出现await 和 yield return


```cs
var producer = ProduceAsync(turn, requestedMaxContextTokens, channel.Writer, cancellationToken);

await foreach (var evt in channel.Reader.ReadAllAsync(cancellationToken))
{
    yield return evt;
}

await producer;
```

我们启动后台生产者，`ProduceAsync(...)` 一开始就被调用，返回一个 `Task`（存在 `producer` 变量里），在后台往 `channel.Writer` 写事件。

然后消费者会拉取事件，`ReadAllAsync(cancellationToken)` 从 `channel.Reader` 异步读取事件，没有则异步挂起并等待`ProduceAsync` 往 `channel.Writer` 写入新事件或者调用`TryComplete()` 结束通道

当我们执行`yield return evt` 的时候我们就会暂停并交出控制权，一旦拿到了一个evt，`yield return evt` 会把它作为当前异步流的一项发给外面的调用方，它的调用方可以是sse的响应，可以是ui的订阅者，同时暂停RunAsync自己的执行状态，等外部处理完这一条、准备要下一条的时候再恢复。

当 `ProduceAsync` 的 `finally` 执行 `writer.TryComplete()` 且通道里剩余事件都被读完后，`await foreach` 结束循环。

```cs
var channel = Channel.CreateUnbounded<ChatStreamEvent>(new UnboundedChannelOptions
{
	SingleReader = true,
	SingleWriter = false
});
```

我们需要定义一个无界异步通道，用来在后台生产事件和前台异步流消费事件之间做解耦与缓冲传递，我们知道`Channel<T>` 属于 `System.Threading.Channels`，是 .NET 中专门为**生产者-消费者异步模式**设计的队列原语。

### 异步通信之channel

传统的 `Queue<T>` 加锁、手写 `SemaphoreSlim` 或 `TaskCompletionSource` 相比，有async await友好，写入方可以直接`await writer.WriteAsync(...)`，读取可以直接`await reader.ReadAsync(...)` 或 `reader.ReadAllAsync(...)`，等待时不会阻塞线程池线程，且内部线程安全，能够很好处理多线程/多异步任务并发读写的同步细节。

我们用 SingleReader = true 来设置通道运行的时候是单消费者读取的，开启这个提示可以让内部优化某些读取路径，但前提是确实只有一个读取者并发读。

SingleWriter = false 设置是多写入写或者可能并发写入，如果未来有多个并发任务同时往 `channel.Writer` 写事件，它不会按“单写者无锁假设”去优化，避免竞态问题。

这种方式我们就可以实现：

写入端交给后台的 `ProduceAsync(...)`。模型流输出文本、思考片段、调用工具或出错时，往 `writer` 写 `ChatStreamEvent`；最后在 `finally` 里调用 `writer.TryComplete()` 告诉下游“不会再有新事件了”。

读取端留在 `RunAsync` 里，通过 `channel.Reader.ReadAllAsync(cancellationToken)` 边读边 `yield return evt`，把事件实时吐给外面的调用方。

### 写入流

ProduceAsync是整个事件流的后台生产者或者叫做写入端，接受`ChannelWriter<ChatStreamEvent> writer`，在单次对话回合（Turn）的各个阶段按顺序往通道里写入事件，最后在 `finally` 中关闭写入端。


```cs
private async Task ProduceAsync(
	PreparedChatTurn turn,
	int? requestedMaxContextTokens,
	ChannelWriter<ChatStreamEvent> writer,
	CancellationToken cancellationToken)
{
	try
	{
		var config = aiSettings.Current;
		var rawClient = clientProvider.CreateClient(config);
		var model = config.ModelId;
		var adapter = clientProvider.ResolveAdapter(config.Endpoint, model);
		var effectiveBudget = requestedMaxContextTokens is > 0
			? requestedMaxContextTokens
			: adapter.InputTokenBudget is > 0
				? adapter.InputTokenBudget
				: null;
		var state = new TurnExecutionState(adapter, effectiveBudget);

		var trimmed = ChatContextWindow.Trim(BuildMessages(turn.Messages), effectiveBudget);
		await writer.WriteAsync(
			ChatStreamEvents.TurnStarted(model, trimmed.EstimatedTokens, effectiveBudget, trimmed.DroppedMessages),
			cancellationToken);

		var wrappedTools = _tools
			.Where(t => t.IsAvailable)
			.Select(t => t.Definition)
			.OfType<AIFunction>()
			.Select(fn => (AITool)new TracingServerAIFunction(fn, writer, state, logger))
			.ToList();

		var adapterClient = new TracingStreamChatClient(rawClient, state, writer);
		var invokingClient = new ChatClientBuilder(adapterClient)
			.UseFunctionInvocation(loggerFactory: null, configure: fic =>
			{
				fic.MaximumIterationsPerRequest = MaxChatRounds;
				fic.AllowConcurrentInvocation = false;
			})
			.Build();

		var agent = new ChatClientAgent(
			invokingClient,
			new ChatClientAgentOptions
			{
				Name = "MafChatAgent",
				Description = "Microsoft Agent Framework conversational assistant",
				UseProvidedChatClientAsIs = true,
				ChatOptions = new ChatOptions
				{
					MaxOutputTokens = adapter.MaxOutputTokens,
					Tools = wrappedTools.Count > 0 ? wrappedTools : null
				}
			});

		var stopwatch = Stopwatch.StartNew();
		await foreach (var update in agent.RunStreamingAsync(trimmed.Messages, cancellationToken: cancellationToken))
		{
			if (!string.IsNullOrEmpty(update.Text))
			{
				state.Answer.Append(update.Text);
				await writer.WriteAsync(ChatStreamEvents.MessageDelta(update.Text), cancellationToken);
			}
		}

		stopwatch.Stop();
		if (!state.AbortedWithError)
		{
			await writer.WriteAsync(ChatStreamEvents.TurnFinished(stopwatch.ElapsedMilliseconds), cancellationToken);
		}

		var question = turn.Messages.LastOrDefault(m => string.Equals(m.Role, "user", StringComparison.OrdinalIgnoreCase));
		var persistError = await TryPersistAsync(new ChatTurnPersistRecord(
			turn.ConversationId,
			model,
			question?.Text ?? string.Empty,
			state.Answer.ToString(),
			state.Steps,
			state.TotalUsage.IsEmpty ? null : state.TotalUsage,
			question?.Attachments), cancellationToken);

		if (persistError is not null)
		{
			await writer.WriteAsync(ChatStreamEvents.Error("database_error", persistError), cancellationToken);
		}
		else
		{
			await writer.WriteAsync(ChatStreamEvents.ConversationsChanged(), cancellationToken);
		}
	}
	finally
	{
		writer.TryComplete();
	}
}
```

这里是执行流程的核心流程，我们想要去主动控制token限流、做上下文裁切再写入Turn内都要在这里去实现，因此我们需要去初始化配置：

```cs
var config = aiSettings.Current;
var rawClient = clientProvider.CreateClient(config);
var model = config.ModelId;
var adapter = clientProvider.ResolveAdapter(config.Endpoint, model);
var effectiveBudget = requestedMaxContextTokens is > 0
	? requestedMaxContextTokens
	: adapter.InputTokenBudget is > 0
		? adapter.InputTokenBudget
		: null;
var state = new TurnExecutionState(adapter, effectiveBudget);

var trimmed = ChatContextWindow.Trim(BuildMessages(turn.Messages), effectiveBudget);
```
这里也把上下文裁切给做了，用 `ChatContextWindow.Trim(...)` 裁剪历史消息，拿到裁剪后的消息列表和估算统计（`EstimatedTokens`、`DroppedMessages`）。

立刻写入 `TurnStarted` 事件，让上游/前端知道回合已开始、使用的是哪个模型以及上下文估算与裁剪情况：

```cs
await writer.WriteAsync(
	ChatStreamEvents.TurnStarted(model, trimmed.EstimatedTokens, effectiveBudget, trimmed.DroppedMessages),
	cancellationToken);
```

接下来我们使用组装装饰器链模式和Agent，流式写入正文的增量，可用且属于 `AIFunction` 的工具包装成 `TracingServerAIFunction`，把 `rawClient` 包装成 `TracingStreamChatClient`，再叠上 `UseFunctionInvocation`（最多 `MaxChatRounds = 4` 轮，串行执行工具）。

### 追踪工具调用

这里可以看看我做的TracingServerAIFunction的包装：

```cs
private sealed class TracingServerAIFunction(
	AIFunction inner,
	ChannelWriter<ChatStreamEvent> writer,
	TurnExecutionState state,
	ILogger logger) : DelegatingAIFunction(inner)
{
	protected override async ValueTask<object?> InvokeCoreAsync(
		AIFunctionArguments arguments,
		CancellationToken cancellationToken)
	{
		var callId = FunctionInvokingChatClient.CurrentContext?.CallContent.CallId ?? Guid.NewGuid().ToString("N");
		var argsJson = arguments.Count > 0
			? JsonSerializer.SerializeToElement(arguments, WireOptions)
			: (JsonElement?)null;

		await writer.WriteAsync(ChatStreamEvents.ToolCall(callId, Name, argsJson), cancellationToken);
		var sw = Stopwatch.StartNew();
		try
		{
			var raw = await base.InvokeCoreAsync(arguments, cancellationToken);
			var text = raw switch
			{
				null => string.Empty,
				string str => str,
				_ => JsonSerializer.Serialize(raw, WireOptions)
			};
			var clipped = Clip(text);
			await writer.WriteAsync(ChatStreamEvents.ToolResult(callId, Name, clipped, sw.ElapsedMilliseconds, false), cancellationToken);
			state.Steps.Add(new ChatTraceStep("tool", null, Name, argsJson, clipped, sw.ElapsedMilliseconds, false));
			return clipped;
		}
		catch (OperationCanceledException)
		{
			throw;
		}
		catch (Exception ex)
		{
			logger.LogWarning(ex, "Server tool {ToolName} failed", Name);
			var clipped = Clip(ex.Message);
			await writer.WriteAsync(ChatStreamEvents.ToolResult(callId, Name, clipped, sw.ElapsedMilliseconds, true), cancellationToken);
			state.Steps.Add(new ChatTraceStep("tool", null, Name, argsJson, clipped, sw.ElapsedMilliseconds, true));
			return clipped;
		}
	}
}
```

我把写流式事件、打点耗时、截断结果、记录轨迹、吞掉普通异常这些横切面逻辑从工具里抽离，由外层的装饰器模式来接管了，因为如果让每个工具自己去拿 `ChannelWriter` 写事件，工具就会和流式协议、事件类型、日志和落库结构强耦合，以后每写一个新工具都要重复写一堆样板代码，还容易漏发事件或格式不一致。

这样具体的服务端工具（`IServerTool` / `AIFunction`）只关心“输入什么参数、查出/算出什么结果”，不需要知道 `ChannelWriter`、`ChatStreamEvent` 或 `TurnExecutionState` 的存在。

所有的工具都可以获得我们刚才说的事件格式、耗时统计、输出长度上限和错误兜底，不会出现 A 工具发了 `ToolResult`、B 工具忘了发的分裂情况。

以后如果还想做权限校验、参数脱敏、超时控制等，直接改装饰器就可以，可以做到一个很不错的通用。

### 追踪ai客户端

我们还需要一个装饰器来管理每次真正向模型发起流式请求前后，接管上下文预算的检查/裁剪，并把模型流里的思考过程和token usage给拆出来变成事件和轨迹记录，把 ChatResponseUpdate 给传递给上层：

```cs
private sealed class TracingStreamChatClient(
	IChatClient innerClient,
	TurnExecutionState state,
	ChannelWriter<ChatStreamEvent> writer) : DelegatingChatClient(innerClient)
{
	public override async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
		IEnumerable<ChatMessage> messages,
		ChatOptions? options = null,
		[EnumeratorCancellation] CancellationToken cancellationToken = default)
	{
		var round = state.Round++;
		var trimmed = ChatContextWindow.Trim(messages.ToList(), state.InputTokenBudget).Messages;
		if (state.InputTokenBudget is > 0)
		{
			var estimated = TokenEstimator.Estimate(trimmed);
			if (estimated > state.InputTokenBudget.Value)
			{
				state.AbortedWithError = true;
				await writer.WriteAsync(
					ChatStreamEvents.Error("context_budget_exceeded", $"本轮上下文约 {estimated} token，超出你设置的 {state.InputTokenBudget.Value} 预算上限"),
					cancellationToken);
				yield break;
			}
		}

		var thought = new StringBuilder();
		var thoughtStarted = false;
		TokenUsage? roundUsage = null;

		await foreach (var update in InnerClient.GetStreamingResponseAsync(trimmed, options, cancellationToken))
		{
			foreach (var part in update.Contents)
			{
				if (part is TextReasoningContent reasoningPart && !string.IsNullOrEmpty(reasoningPart.Text))
				{
					thought.Append(reasoningPart.Text);
					await writer.WriteAsync(
						thoughtStarted
							? ChatStreamEvents.ThoughtDelta(reasoningPart.Text)
							: ChatStreamEvents.ThoughtStart(reasoningPart.Text),
						cancellationToken);
					thoughtStarted = true;
				}
				else if (part is UsageContent { Details: { } details })
				{
					roundUsage = new TokenUsage(
						(int)(details.InputTokenCount ?? 0),
						(int)(details.OutputTokenCount ?? 0),
						(int)(details.CachedInputTokenCount ?? 0),
						(int)(details.ReasoningTokenCount ?? 0));
				}
			}

			yield return update;
		}

		if (thought.Length > 0)
		{
			state.Steps.Add(new ChatTraceStep("thought", thought.ToString(), null, null, null, 0, false));
		}

		if (roundUsage is not null)
		{
			state.TotalUsage = state.TotalUsage.Add(roundUsage);
			await writer.WriteAsync(ChatStreamEvents.Usage(round, roundUsage), cancellationToken);
		}
	}
}
```

用这个seal类监管模型的推理流，因为它处在 `UseFunctionInvocation` 下面、紧挨着 `InnerClient`，因此每一次工具调用后触发新一轮的模型推理都会经过这里（这就是为什么它要维护 `round = state.Round++`）。

除了轮次的技术，还会有上下文裁剪，和token预算的熔断，先用 `ChatContextWindow.Trim(...)` 对本轮传入的 `messages` 做一次裁剪，如果设置了 `state.InputTokenBudget`（大于 0），就用 `TokenEstimator.Estimate(trimmed)` 估算裁剪后的 Token 数，一旦超出预算上限：

在遍历 `InnerClient.GetStreamingResponseAsync(trimmed, options, cancellationToken)` 返回的每个 `update` 时：

- **遇到 `TextReasoningContent`（思考/推理文本）**：
    
    - 拼进局部 `thought`（`StringBuilder`）。
        
    - 第一次出现发 `ThoughtStart`，后续片段发 `ThoughtDelta`，让前端能实时看到模型的思考过程。
    
- **遇到 `UsageContent`（用量统计）**：
    
    - 提取输入 Token、输出 Token、缓存命中输入 Token、推理 Token，构造本轮的 `roundUsage`（`TokenUsage`）。
    
- **透传 `update`**：
    
    - `yield return update;` 把原始流块继续往上交（交给 `UseFunctionInvocation` 处理工具调用请求，或交给 `ChatClientAgent` 产出正文 `update.Text`）。


```cs

var wrappedTools = _tools
	.Where(t => t.IsAvailable)
	.Select(t => t.Definition)
	.OfType<AIFunction>()
	.Select(fn => (AITool)new TracingServerAIFunction(fn, writer, state, logger))
	.ToList();

var adapterClient = new TracingStreamChatClient(rawClient, state, writer);
var invokingClient = new ChatClientBuilder(adapterClient)
	.UseFunctionInvocation(loggerFactory: null, configure: fic =>
	{
		fic.MaximumIterationsPerRequest = MaxChatRounds;
		fic.AllowConcurrentInvocation = false;
	})
	.Build();
```


因此依靠这种设计，我们把包工具和包流式客户端这种方式，工具调用相关内容和上下文裁切管理等业务逻辑给包装出去了。

这里的 AllowConcurrentInvocation 配置项是`FunctionInvokingChatClient`（由 `UseFunctionInvocation` 启用的自动工具调用中间件）上的布尔配置项，用于控制当模型在同一轮返回多个工具调用请求的时候，这些工具函数是逐个串行执行还是并发同时执行，这里我们设置的是串行非并行。

然后我们把拼装好的客户端中间件链和包装后的工具链表移交给MAF的ChatClientAgent，实例化一个可驱动的流式对话的Agent对象：

```cs
var agent = new ChatClientAgent(
	invokingClient,
	new ChatClientAgentOptions
	{
		Name = "MafChatAgent",
		Description = "Microsoft Agent Framework conversational assistant",
		UseProvidedChatClientAsIs = true,
		ChatOptions = new ChatOptions
		{
			MaxOutputTokens = adapter.MaxOutputTokens,
			Tools = wrappedTools.Count > 0 ? wrappedTools : null
		}
	});
```

经过了我们的包装，invokingClient 已经具备了自动多轮工具调用循、串行执行。内层经过 `TracingStreamChatClient` 和 `rawClient` 负责上下文预算检查、思考/用量事件上报与实际模型通信。

ChatClientAgentOptions配置项可以配置Agent的标识名称、说明，仅用于框架内部的标识、日志和可观测性/多Agent协作场景。

UseProvidedChatClientAsIs = true 让框架直接使用传入的`invokingClient` 原样实例，不要在内部再额外套一层默认的中间件或修改它的客户端管线。这样可以保证你设定的 `UseFunctionInvocation` 参数、`TracingStreamChatClient` 的包装顺序和状态引用完全按预期生效。

ChatOptions 是单次请求级别的模型调用选项，`MaxOutputTokens = adapter.MaxOutputTokens`：限制单次模型输出的最大 Token 数，由当前模型/端点对应的 `ProviderAdapter` 决定，`Tools = wrappedTools.Count > 0 ? wrappedTools : null`：把包装好的 `TracingServerAIFunction` 列表挂载给模型；如果没有可用工具则传 `null`，避免传入空工具集合。


### 开始启动一轮流式对话执行

到了这一步，就是真正开始了：

```cs
var stopwatch = Stopwatch.StartNew();
		await foreach (var update in agent.RunStreamingAsync(trimmed.Messages, cancellationToken: cancellationToken))
		{
			if (!string.IsNullOrEmpty(update.Text))
			{
				state.Answer.Append(update.Text);
				await writer.WriteAsync(ChatStreamEvents.MessageDelta(update.Text), cancellationToken);
			}
		}

		stopwatch.Stop();
		if (!state.AbortedWithError)
		{
			await writer.WriteAsync(ChatStreamEvents.TurnFinished(stopwatch.ElapsedMilliseconds), cancellationToken);
		}
```

`var stopwatch = Stopwatch.StartNew();` 我们从调用 `agent.RunStreamingAsync` 这一刻开始计时，用来统计整个回合流式阶段的总耗时（单位是毫秒）。

把每次经过上下文裁切的消息`trimmed.Messages` 交给 `agent`，开始异步拉取流式更新update。

如果这轮触发了工具调用，`UseFunctionInvocation` 会在底层自动完成“调工具 → 把结果喂回模型 → 继续吐回复”的多轮交互，外层循环持续接收后续流块。

```cs
if (!string.IsNullOrEmpty(update.Text))
{
    state.Answer.Append(update.Text);
    await writer.WriteAsync(ChatStreamEvents.MessageDelta(update.Text), cancellationToken);
}
```

把每一小段正文 `update.Text` 追加到 `state.Answer`（`StringBuilder`），等整轮流结束时，`state.Answer.ToString()` 就是完整回答，方便后面写入数据库持久化。

立刻往 `writer` 写一条 `MessageDelta(update.Text)` 事件，让下游（如 SSE/WebSocket 或前端 UI）能逐字/逐块看到回复内容。

>_顺带一提_：思考内容（`TextReasoningContent`）和每轮 `UsageContent` 已经在更内层的 `TracingStreamChatClient` 里处理并写事件了，这里只专注正文 `update.Text`。

停止计时之后，按是否出错来决定发不发TurnFinished：

```cs
stopwatch.Stop();
if (!state.AbortedWithError)
{
    await writer.WriteAsync(ChatStreamEvents.TurnFinished(stopwatch.ElapsedMilliseconds), cancellationToken);
}
```
流结束后停表，拿到 `stopwatch.ElapsedMilliseconds`，只有当 `state.AbortedWithError` 为 `false` 时才发 `TurnFinished`；如果前面因为上下文超预算（`context_budget_exceeded`）把 `AbortedWithError` 设成了 `true`，这里就跳过 `TurnFinished`，避免错误中止后还发一个“正常完成”。

这段跑完之后，`ProduceAsync` 就会拿 `state.Answer.ToString()`、`state.Steps`、`state.TotalUsage` 等数据去调用 `TryPersistAsync` 落库，并根据落库结果发 `Error("database_error", ...)` 或 `ConversationsChanged`，最后在 `finally` 里调 `writer.TryComplete()` 关闭通道。

```cs
var question = turn.Messages.LastOrDefault(m => string.Equals(m.Role, "user", StringComparison.OrdinalIgnoreCase));
		var persistError = await TryPersistAsync(new ChatTurnPersistRecord(
			turn.ConversationId,
			model,
			question?.Text ?? string.Empty,
			state.Answer.ToString(),
			state.Steps,
			state.TotalUsage.IsEmpty ? null : state.TotalUsage,
			question?.Attachments), cancellationToken);

		if (persistError is not null)
		{
			await writer.WriteAsync(ChatStreamEvents.Error("database_error", persistError), cancellationToken);
		}
		else
		{
			await writer.WriteAsync(ChatStreamEvents.ConversationsChanged(), cancellationToken);
		}
	}
	finally
	{
		writer.TryComplete();
	}
}
```

到这里为止我们就彻底梳理了一遍基本的从agent配置到上下文管理、限流、窗口裁切等等管理办法再到agent客户端创建，如何用异步流通信的办法来拆分writer和reader来实现我们的流客户端，并给上层应用使用，再往后我就会从大名鼎鼎的human in the loop 和Plan mod讲解。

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

这是 MAF 对 executor 节点的约定：

| 参数                         | 含义                | 这里怎么用                                         |
| -------------------------- | ----------------- | --------------------------------------------- |
| `PlanDecisionDto decision` | 上游 Port 传来的审批结果   | 决定走拒绝短路还是执行                                   |
| `IWorkflowContext _`       | 工作流上下文（可发消息/持久化等） | **被忽略**，没用                                    |
| `CancellationToken ct`     | 取消令牌              | 透传给 `RunStreamingAsync` 和 `writer.WriteAsync` |
| 返回 `ValueTask<string>`     | 节点输出，也是最终工作流输出    | 返回取消文案或 `state.Answer.ToString()`             |

```cs
var plannerNode = planPhase.BindAsExecutor("PlannerExecutor");
var approvalPort = RequestPort.Create<PlanProposalDto, PlanDecisionDto>("PlanApprovalPort");
var executorNode = executePhase.BindAsExecutor("PlanExecutor");

var workflow = new WorkflowBuilder(plannerNode)
	.WithName("MafAgentPlanWorkflow")
	.AddEdge(plannerNode, approvalPort)
	.AddEdge(approvalPort, executorNode)
	.WithOutputFrom(executorNode)
	.Build();

```

**`BindAsExecutor`** 可以把普通的委托给包装成工作流节点，`planPhase` 和 `executePhase` 是两个 lambda，签名是 MAF 约定的 executor 委托形式。

- `AddEdge(a, b)` 声明有向边，决定数据流和调度顺序
- `WithOutputFrom(executorNode)` 指定最终输出节点
- `Build()` 生成不可变 `Workflow` 对象

可以说整轮的回合会拆分为三节点流水线图：

```
[PlannerExecutor] ──► [PlanApprovalPort] ──► [PlanExecutor] ──► 输出
     ↑只读工具              ↑ RequestPort           ↑全量工具
  输出 PlanProposalDto    挂起等外部响应          输入 PlanDecisionDto
```


```cs
var approvalPort = RequestPort.Create<PlanProposalDto, PlanDecisionDto>("PlanApprovalPort");
```

PlannerExecutor由 planPhase.BindAsExecutor 绑定，作为输入起始信号，"start"，产出结构化提案 PlanProposalDto；


>` PlanApprovalPort（RequestPort.Create<PlanProposalDto, PlanDecisionDto>("PlanApprovalPort")）` 是maf框架的官方的人机协同端口，当上游的 PlannerExecutor 返回 PlanProposalDto 流经该节点时，工作流引擎自动暂停状态机，并向外抛出RequestInfoEvent；


PlanExecutor（由 executePhase.BindAsExecutor 绑定），当外部向向 RequestPort 回填了 PlanDecisionDto了之后才会被唤醒，接手后续的读写执行。

符号maf executor的委托签名的回调可以这样定义：

```cs
Func<PlanDecisionDto, IWorkflowContext, CancellationToken, ValueTask<string>> executePhase = async (decision, _, ct) =>
{
	if (!decision.Approved)
	{
		var cancelNote = string.IsNullOrWhiteSpace(decision.CustomInput)
			? "已根据你的决定取消本次计划执行，未对工作区进行任何修改。"
			: $"已取消本次计划执行（备注：{decision.CustomInput.Trim()}），未对工作区进行任何修改。";
		state.Answer.Append(cancelNote);
		await writer.WriteAsync(ChatStreamEvents.MessageDelta(cancelNote), ct);
		return cancelNote;
	}

	var plan = currentProposal ?? ParsePlanProposal(string.Empty);
	var approvalContext = BuildApprovedExecutionPrompt(plan, decision);
	var execMessages = new List<ChatMessage>(baseMessages)
	{
		new(ChatRole.User, approvalContext)
	};

	state.ResetRoundCountersForNextPhase();
	var webGuidance = AgentTurnRunner.BuildWorkspaceInstructions(allTools);
	var executorInstructions = string.IsNullOrEmpty(webGuidance)
		? ExecutorSystemInstructions
		: $"{ExecutorSystemInstructions}\n\n{webGuidance}";
	var executorAgent = agentFactory("MafExecutorAgent", executorInstructions, allTools, state.MaxRounds);

	await foreach (var update in executorAgent.RunStreamingAsync(execMessages, cancellationToken: ct))
	{
		if (!string.IsNullOrEmpty(update.Text))
		{
			state.Answer.Append(update.Text);
			await writer.WriteAsync(ChatStreamEvents.MessageDelta(update.Text), ct);
		}
	}

	return state.Answer.ToString();
};
```

它并不会执行任何逻辑，只是创建委托签名的回调，执行是后面的代码：

```cs
var executorNode = executePhase.BindAsExecutor("PlanExecutor");
```

工作流跑到 `PlanExecutor`、`PlanApprovalPort` 把 `PlanDecisionDto` 送过来时，MAF 才调用这个委托。


在进入规划节点之前，先通过 IsReadOnlyToolName 把 write、edit、create、delete、command、shell、exec 等所有会产生副作用的工具直接从 readOnlyTools 列表中剔除。也就是说，MafPlannerAgent 在模型协议层根本看不见 write_file 或者 run_command，可以杜绝没确认就改代码的可能。

```cs
await using var run = await InProcessExecution.RunStreamingAsync(
    workflow, "start", cancellationToken: cancellationToken);

await foreach (var wfEvent in run.WatchStreamAsync(cancellationToken))
{
    if (wfEvent is RequestInfoEvent reqInfo
        && reqInfo.Request.TryGetDataAs<PlanProposalDto>(out var proposal)
        && proposal is not null)
    {
        await writer.WriteAsync(ChatStreamEvents.PlanApprovalRequested(proposal), ct);

        // 等待用户决策
        decision = await waiter.Task;   // 或 fallback 到推荐选项

        await writer.WriteAsync(ChatStreamEvents.PlanApprovalResolved(decision), ct);
        await run.SendResponseAsync(reqInfo.Request.CreateResponse(decision));
    }
}
```

这个执行模型依旧是流式事件循环，`RunStreamingAsync` 以 `"start"` 作为初始输入启动工作流，返回一个 `run` 句柄，然后`WatchStreamAsync` 消费工作流产生的事件流，工作流同步跑到 **`RequestPort`** 的时候就会挂起并产出一个 RequestInfoEvent。

外部代码解包 `PlanProposalDto`，推给前端（`ChatStreamEvents.PlanApprovalRequested`），然后阻塞在 `waiter.Task` 上等用户响应

拿到了PlanDecisionDto，`SendResponseAsync` 把响应送回工作流，工作流从挂起点继续，进入 `Executor` 节点

`Executor` 跑完后事件流结束


因此这一套总共3个节点：PlannerExecutor ──► PlanApprovalPort ──► PlanExecutor，定位是数据流图，节点之间传递强类型对象，事件驱动执行，`WatchStreamAsync` 消费事件流，`RequestInfoEvent` 是挂起信号。`RequestPort` 提供“暂停-等待外部输入-恢复”，这是状态机里“等待外部事件转移”的同类概念

<svg xmlns="http://www.w3.org/2000/svg" width="680" height="430" viewBox="0 0 680 430">
  <defs>
    <marker id="a" markerWidth="8" markerHeight="8" refX="7" refY="2.5" orient="auto">
      <path d="M0,0 L7,2.5 L0,5 z" fill="#475569"/>
    </marker>
    <marker id="ar" markerWidth="8" markerHeight="8" refX="7" refY="2.5" orient="auto">
      <path d="M0,0 L7,2.5 L0,5 z" fill="#dc2626"/>
    </marker>
  </defs>

  <rect width="680" height="430" fill="#f8fafc"/>

  <text x="18" y="24" font-size="15" font-weight="700" fill="#0f172a">AgentPlanWorkflow（Plan 模式）</text>
  <text x="18" y="42" font-size="10.5" fill="#64748b">只读探索 → 人工审批（挂起/恢复）→ 全量执行；每次运行恰好 1 次审批</text>

  <!-- 主节点 -->
  <rect x="15" y="82" width="58" height="44" rx="10" fill="#e2e8f0" stroke="#94a3b8"/>
  <text x="28" y="101" font-size="11.5" font-weight="700" fill="#0f172a">Start</text>
  <text x="26" y="116" font-size="9.5" fill="#475569">"start"</text>

  <rect x="95" y="66" width="120" height="76" rx="12" fill="#e0f2fe" stroke="#0284c7"/>
  <text x="105" y="85" font-size="11.5" font-weight="700" fill="#0f172a">PlannerExecutor</text>
  <text x="105" y="101" font-size="9.5" fill="#334155">只读工具（隔离）</text>
  <text x="105" y="115" font-size="9.5" fill="#334155">轮次 min(15,N)</text>
  <text x="105" y="129" font-size="9.5" fill="#334155">→ PlanProposalDto</text>

  <rect x="240" y="66" width="130" height="76" rx="12" fill="#fef3c7" stroke="#d97706"/>
  <text x="250" y="85" font-size="11.5" font-weight="700" fill="#0f172a">PlanApprovalPort</text>
  <text x="250" y="101" font-size="9.5" fill="#334155">RequestPort 挂起</text>
  <text x="250" y="115" font-size="9.5" fill="#334155">&lt;Proposal, Decision&gt;</text>
  <text x="250" y="129" font-size="9.5" fill="#334155">发 RequestInfoEvent</text>

  <rect x="395" y="66" width="130" height="76" rx="12" fill="#dcfce7" stroke="#16a34a"/>
  <text x="405" y="85" font-size="11.5" font-weight="700" fill="#0f172a">PlanExecutor</text>
  <text x="405" y="101" font-size="9.5" fill="#334155">全量工具集</text>
  <text x="405" y="115" font-size="9.5" fill="#334155">先重置轮次</text>
  <text x="405" y="129" font-size="9.5" fill="#334155">→ string 总结</text>

  <rect x="550" y="82" width="90" height="44" rx="10" fill="#e2e8f0" stroke="#94a3b8"/>
  <text x="566" y="101" font-size="11.5" font-weight="700" fill="#0f172a">Output</text>
  <text x="560" y="116" font-size="9.5" fill="#475569">string 总结</text>

  <!-- 主链路 -->
  <line x1="73" y1="104" x2="93" y2="104" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>
  <line x1="215" y1="104" x2="238" y2="104" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>
  <text x="216" y="97" font-size="9" fill="#475569">Proposal</text>

  <line x1="370" y1="104" x2="393" y2="104" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>
  <text x="371" y="97" font-size="9" fill="#475569">Decision</text>

  <line x1="525" y1="104" x2="548" y2="104" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>

  <!-- 外部审批 -->
  <rect x="240" y="215" width="155" height="82" rx="12" fill="#f1f5f9" stroke="#64748b"/>
  <text x="250" y="234" font-size="11.5" font-weight="700" fill="#0f172a">外部审批 / 前端</text>
  <text x="250" y="250" font-size="9.5" fill="#334155">展示 Options（可多个）</text>
  <text x="250" y="264" font-size="9.5" fill="#334155">用户选或填自定义输入</text>
  <text x="250" y="278" font-size="9.5" fill="#334155">无头模式自动选推荐项</text>

  <!-- Port <-> 外部 -->
  <line x1="275" y1="142" x2="275" y2="213" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>
  <text x="281" y="178" font-size="9" fill="#475569">挂起</text>
  <text x="281" y="191" font-size="9" fill="#475569">RequestInfoEvent</text>

  <line x1="345" y1="215" x2="345" y2="144" stroke="#475569" stroke-width="1.8" marker-end="url(#a)"/>
  <text x="281" y="206" font-size="9" fill="#475569">SendResponseAsync(Decision)</text>

  <!-- 取消短路 -->
  <rect x="415" y="215" width="165" height="82" rx="12" fill="#fee2e2" stroke="#dc2626"/>
  <text x="425" y="234" font-size="11.5" font-weight="700" fill="#7f1d1d">取消短路（Approved=false）</text>
  <text x="425" y="250" font-size="9.5" fill="#7f1d1d">不构造执行 Agent</text>
  <text x="425" y="264" font-size="9.5" fill="#7f1d1d">不修改工作区</text>
  <text x="425" y="278" font-size="9.5" fill="#7f1d1d">输出取消文案并返回</text>

  <line x1="475" y1="142" x2="475" y2="213" stroke="#dc2626" stroke-width="1.8" marker-end="url(#ar)"/>
  <text x="481" y="182" font-size="9" fill="#dc2626">false</text>

  <!-- 结论 -->
  <rect x="15" y="325" width="650" height="88" rx="12" fill="#ffffff" stroke="#cbd5e1"/>
  <text x="28" y="345" font-size="11" font-weight="700" fill="#0f172a">关键结论</text>
  <text x="28" y="362" font-size="9.5" fill="#334155">• 单 RequestPort + 无回边 → 每次运行恰好 1 次审批（图结构决定，非硬编码常量）</text>
  <text x="28" y="377" font-size="9.5" fill="#334155">• 多审批扩展：加多个 RequestPort、加回边，或外层循环调用 ExecuteAsync</text>
  <text x="28" y="392" font-size="9.5" fill="#334155">• Options 数量无上限（可 2+）；EnsureDefaultOptions 仅在为空时补默认项</text>
</svg>


但是Plan模式下不推荐加裸的回边，推荐加有**明确出口、有次数上限**、有状态区分的受控回边。裸的回边是Executor直接连回Planner，这个会把Plan模式变成失控的ReAct循环，可能导致上下文污染、trace积累、后续Planner会被旧计划和已经执行的结果干扰，副作用也是不可逆的。

有的回边可以加：

**Approval → Planner** 这个回边是可以加的，用户选修改计划/重新规划的时候，推荐。明确区分“取消”和“退回修改”；限制修订次数（如 2~3 次）；每次重新走审批

**Planner → Planner** 这个也可以，可以让模型自我反思多轮，在 Planner 内部用 round budget 解决，不必提升为图回边

### 敏感指令的HITL

敏感指令hitl和Plan模式的hitl可以共享一套编排原语，用类型化消息+挂起屏障+外部响应恢复+拒绝短路来实现。

区别在于审批点不一样，又该审批多少次，审批时候给人看什么，因为每次敏感动作前都可能要触发，可能是0~N次，port在循环/工具调用链路上。

适合**工具种类固定、数量少**的场景：

```
Agent → [工具调用路由]
          ├─ 只读/低风险 → 直接执行
          └─ 敏感工具 → ApprovalPort（挂起）→ 执行/拒绝
```

每个敏感工具一个 Port，或一个统一 Port + 决策里带 `ToolCallId`。缺点是敏感工具集合变了要改图。

动态拦截则是审批放在工具调用层，这个模式更常用。如果你的工具比较多、风险规则变化多，你就可以在工具执行前加一道**拦截器/中间件**：

```
Agent 发起 tool_call
   → Policy 判定（工具名/参数/路径/命令白名单）
      ├─ 自动放行 → 执行工具 → 结果回给 Agent
      └─ 需审批 → 挂起，发 ApprovalRequestEvent
                    → 外部响应 approve/deny/修改参数
                    → approve: 执行并回结果
                    → deny: 把拒绝原因作为 tool result 回给 Agent
```

这更接近 **Human-in-the-loop as a tool-call gate**，编排框架只需要提供“挂起-恢复”和事件流，不需要为每个敏感工具画边。

















