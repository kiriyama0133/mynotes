---
date: 2026-12-26
tags:
  - llm
  - components
  - web-client
---
老生常谈说，模型提供商的Streaming Chunk 不等于应用层的消息边界，因此Provider每次返回多少Tokens、多少字符、甚至一个完整的Token，因此我们的应用层要做好对接。

## 消息的流转

应用层面应该将增量的字符当做流式增量转发，这里我先讲解一下我的项目里的消息流转流程，这里不看也可以直接跳转，和本笔记其实没有太大关系：

```cs
/// <summary>
/// 基于 Microsoft Agent Framework (<c>ChatClientAgent</c>) 的 <see cref="IAgentRunner"/> 实现：
/// 完整保留工具并发调用、上下文裁切中间件、思维链与 Token 观测轨迹，以及取消令牌语义。
/// </summary>
public sealed class MafAgentRunner(AgentBuilder agentBuilder) : IAgentRunner
{
    public async IAsyncEnumerable<AgentRunUpdate> RunStreamingAsync(
        AgentRunRequest request,
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var agent = agentBuilder(
            request.AgentName,
            request.Instructions,
            request.Tools,
            request.MaxRounds,
            request.ContextTrimmerOverride);

        await foreach (var update in agent.RunStreamingAsync(request.Messages, cancellationToken: cancellationToken))
        {
            if (!string.IsNullOrEmpty(update.Text))
            {
                yield return new AgentRunUpdate(update.Text);
            }
        }
    }
}
```

我们将AgentRunUpdate当做文本增量，这样每次从模型提供商那里接收到了文本增量之后我们就转发回去，因为还需要保存会话，因此实现的代码可以预留一个straing来接受每次会话的文本增量，当任务完成的时候落库，这就是一次完整的对话。


```cs
            _ = Task.Run(async () =>
            {
                var token = session.Token;
                try
                {
                    await foreach (var evt in RuntimeHost.Current.Runner.RunAsync(
                        prepared,
                        connectionId,
                        maxRounds,
                        mode,
                        session.RegisterPlanWaiter,
                        token,
                        maxContextTokens,
                        session.RegisterStudyWaiter,
                        session.RegisterInterviewWaiter))
                    {
                        await session.Events.Writer.WriteAsync(evt, token);
                    }
                }
                catch (OperationCanceledException)
                {
                }
                catch (Exception ex)
                {
                    RingLog.Write(LogLevel.Error, "AgentChat", $"stream {streamId} failed: {ex.Message}", ex);
                    var err = ErrorTranslator.Translate(ex);
                    session.Events.Writer.TryWrite(ChatStreamEvents.Error(err.Code, err.Message));
                }
                finally
                {
                    session.Events.Writer.TryComplete();
                    session.DisposeProducer();
                    if (session.IsCancelled)
                    {
                        Streams.TryRemove(streamId, out _);
                    }
                }
            });
```

在导出层这里我们消费转发过来的文本增量，当然中间还经过了一系列的pipeline比如说AgentTurnRunner，主要是为了给中间件处理，比如限流熔断操作，但是这里不展开细讲了，只要通过了那就代表没有问题。

所以这里消费之后吗，会写入第二级的channel：   `await session.Events.Writer.WriteAsync(evt, token);`

**`FullMode = Wait`**，当缓冲达到256之后，这一行就会挂起，然后await foreach就不再往下取数据了。

接下来在另一个读取端读取到我们写入的数据：

```cs
    public static async Task<string> Next(string requestJson)
    {
        var streamId = Json.Deserialize<StreamRequest>(requestJson)?.StreamId;
        if (string.IsNullOrWhiteSpace(streamId) || !Streams.TryGetValue(streamId, out var session))
        {
            return Json.Ok(null);
        }

        try
        {
            var evt = await session.Events.Reader.ReadAsync();
            return Json.Ok(StreamEventPresenter.ToWire(evt));
        }
        catch (ChannelClosedException)
        {
            return Json.Ok(null);
        }
        finally
        {
            if (session.Events.Reader.Completion.IsCompleted)
            {
                Streams.TryRemove(streamId, out _);
            }
        }
    }
```

Next是没有取消令牌的，所以完全没有可取消的语义，他就只能等待来一条事件 or 流关闭抛出ChannelClosedException来停下，所以当生产者自己走完了之后他就会关闭。

错误返回的`Json.Ok(null)` ， 不算是错误，因为null是流正常结束的唯一信号，因此前端侧拿到了null就可以return。

到了这一步，就涉及到N-API的边界了，消息要从C#的托管堆进入到Node内了，也就是C#与Node.js的进程内互操作了。Node.js不是直接加载和执行C#的.dll的，而是通过一个叫作原生Node.js Addon 进入.NET运行时，再去调用我们的C#程序集：

```
Node.js
   │
   │ require() / import
   ▼
原生扩展 Maf.Agent.Native.node
   │
   │ N-API
   ▼
.NET Native Bridge
   │
   │ .NET Hosting API
   ▼
.NET Runtime（CoreCLR）
   │
   │ 加载程序集
   ▼
Maf.Agent.dll
   │
   ▼
Application → Workflow → Executor → AgentRunner
```

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798274295981-7g6rwq4o.webp)

它的核心价值是：原生扩展可以通过 N-API 与 Node.js 交互，而不必直接依赖 V8 的内部 C++ API。

```cs
/// <summary>
/// Presentation（N-API 边界）层响应映射器：
/// 负责将 Application 层的内部用例模型（Proposal / State / StreamEvent）映射为前端消费的 API 传输 DTO，
/// 使 Infrastructure 与 Application 层均不感知前端传输协议字段命名。
/// </summary>
internal static class StreamEventPresenter
{
    public static ChatStreamWireEvent ToWire(ChatStreamEvent evt) => new()
    {
        Event = evt.Event,
        Content = evt.Content,
        ToolCallId = evt.ToolCallId,
        ToolName = evt.ToolName,
        Args = evt.Args,
        Result = evt.Result,
        DurationMs = evt.DurationMs,
        Failed = evt.Failed,
        Code = evt.Code,
        Message = evt.Message,
        Model = evt.Model,
        Round = evt.Round,
        InputTokens = evt.InputTokens,
        OutputTokens = evt.OutputTokens,
        CachedInputTokens = evt.CachedInputTokens,
        ReasoningTokens = evt.ReasoningTokens,
        EstimatedInputTokens = evt.EstimatedInputTokens,
        BudgetTokens = evt.BudgetTokens,
        DroppedMessages = evt.DroppedMessages,
        Plan = evt.Plan is null ? null : ToWire(evt.Plan),
        PlanDecision = evt.PlanDecision,
        StudyPlan = evt.StudyPlan is null ? null : ToWire(evt.StudyPlan),
        StudyPlanDecision = evt.StudyPlanDecision,
        StudyState = evt.StudyState is null ? null : ToWire(evt.StudyState),
        InterviewSetup = evt.InterviewSetup is null ? null : ToWire(evt.InterviewSetup),
        InterviewSetupDecision = evt.InterviewSetupDecision,
        InterviewState = evt.InterviewState is null ? null : ToWire(evt.InterviewState)
    };
```

我们将原生模块里生成的业务数据正式给转换成了Node.js / 前端可以稳定消费的DTO。

到这里信封数据还在C#的内存里，写进 `StreamSession.Events`（有界 256）。接下来前端会去调用Chat.next，从 channel 取出**一条**。


```mermaid
sequenceDiagram
    participant UI as 微应用 UI (for await)
    participant SDK as remote-sdk/src/maf.ts<br/>MafClient.streamChat
    participant Bridge as platform/src/maf.ts<br/>MafBridge
    participant Main as Electron Main<br/>nativeModules.ts (N-API)
    participant CS as C# Native Exports.cs<br/>ChatImpl + BoundedChannel

    UI->>SDK: streamChat(request, signal)
    SDK->>Bridge: bridge.startChat(request)
    Bridge->>Main: IPC invoke("Chat.start", json)
    Main->>CS: facade.invoke("Chat.start", json)
    CS-->>CS: 创建 StreamSession + BoundedChannel(256)<br/>Task.Run 启动后台 Runner 写入 Writer
    CS-->>SDK: { ok: true, value: { streamId } }

    loop while (true) 逐条主动拉取
        SDK->>Bridge: await bridge.nextChatEvent(streamId)
        Bridge->>Main: IPC invoke("Chat.next", { streamId })
        Main->>CS: await facade.invoke("Chat.next", json)
        CS-->>CS: await Events.Reader.ReadAsync()<br/>(无数据时异步挂起，不占 CPU)
        CS-->>Bridge: '{ "ok": true, "value": { "event": "message_delta", ... } }'
        Bridge-->>SDK: { ok: true, data: ChatStreamEvent }
        SDK-->>UI: yield event
    end

    Note over CS: Runner 结束 → Writer.TryComplete()<br/>Reader 抛出 ChannelClosedException
    SDK->>Bridge: await bridge.nextChatEvent(streamId)
    CS-->>SDK: { ok: true, value: null }
    SDK-->>UI: return (流结束)
    SDK->>Bridge: finally: bridge.cancelChat(streamId)
```


看这里：

```cs
    public static Task<string> Invoke(string method, string payloadJson) => method switch
    {
        "Settings.snapshot" => Task.FromResult(SettingsImpl.Snapshot()),
        "Settings.configureAi" => SettingsImpl.ConfigureAi(payloadJson),
        "Settings.configureSearch" => SettingsImpl.ConfigureSearch(payloadJson),
        "Conversations.list" => ConversationsImpl.List(payloadJson),
        "Conversations.getMessages" => ConversationsImpl.GetMessages(payloadJson),
        "Conversations.getStudyState" => ConversationsImpl.GetStudyState(payloadJson),
        "Conversations.getInterviewState" => ConversationsImpl.GetInterviewState(payloadJson),
        "Conversations.create" => ConversationsImpl.Create(payloadJson),
        "Conversations.rename" => ConversationsImpl.Rename(payloadJson),
        "Conversations.setPinned" => ConversationsImpl.SetPinned(payloadJson),
        "Conversations.remove" => ConversationsImpl.Remove(payloadJson),
        "Chat.start" => ChatImpl.Start(payloadJson),
        "Chat.next" => ChatImpl.Next(payloadJson),
        "Chat.cancel" => Task.FromResult(ChatImpl.Cancel(payloadJson)),
        "Chat.registerTools" => Task.FromResult(ChatImpl.RegisterTools(payloadJson)),
        "Chat.submitToolResult" => Task.FromResult(ChatImpl.SubmitToolResult(payloadJson)),
        "Chat.submitPlanDecision" => Task.FromResult(ChatImpl.SubmitPlanDecision(payloadJson)),
        "Chat.submitStudyDecision" => Task.FromResult(ChatImpl.SubmitStudyDecision(payloadJson)),
        "Chat.submitInterviewSetup" => Task.FromResult(ChatImpl.SubmitInterviewSetup(payloadJson)),
        "Mcp.list" => Task.FromResult(McpImpl.List()),
        "Mcp.upsert" => McpImpl.Upsert(payloadJson),
        "Mcp.setEnabled" => McpImpl.SetEnabled(payloadJson),
        "Mcp.remove" => McpImpl.Remove(payloadJson),
        "Diagnostics.takeLogs" => Task.FromResult(DiagnosticsImpl.TakeLogs(payloadJson)),
        _ => Task.FromResult(Json.Fail("unsupported_method", $"Maf.Agent 不支持方法: {method}"))
    };
}
```

导出层这里封装了Chat.next，它会调用ChatImpl.Next(payloadJson)，这样我们就会得到返回的json数据了，我们用一个Json.OK将一个对象给包装成了Json HTTP响应结果，

例如，假设 `ToWire(evt)` 得到：

```cs
new ChatStreamWireEvent
{
    Event = "message_delta",
    Content = "Hello"
}
```

那么 JSON 序列化后的内容可能是：

```json
{
  "event": "message_delta",
  "content": "Hello"
}
```

在ts侧，我们通过事件来调用：

```ts
async function call<T>(method: string, payload: unknown): Promise<MafResult<T>> {
try {
  const raw = await invoke(method, JSON.stringify(payload ?? {}))
  const envelope = JSON.parse(raw) as { ok?: boolean; value?: T; error?: MafErrorDto }

  return envelope.ok === true
	? { ok: true, data: envelope.value as T }
	: { ok: false, error: envelope.error ?? { code: 'unknown', message: '运行时没有返回错误详情' } }
} catch (error) {
  return {
	ok: false,
	error: {
	  code: 'maf_unavailable',
	  message: error instanceof Error ? error.message : String(error),
	},
  }
}
}
```

`MafClient.streamChat` 把底层的 `startChat` + `nextChatEvent` + `cancelChat` 三个扁平 RPC 包装成一个标准的 JavaScript `AsyncGenerator`，让业务方只需要写 `for await (const evt of client.streamChat(...))`。


```ts
  async function* streamChat(
    request: MafStartChatRequest,
    signal?: AbortSignal
  ): AsyncGenerator<ChatStreamEvent> {
    if (signal?.aborted) return

    const handle = unwrapMaf(await bridge.startChat(request))

    // 取消只是让运行时停下，流的收尾仍统一走那条 null
    const onAbort = () => bridge.cancelChat(handle.streamId)
    signal?.addEventListener('abort', onAbort, { once: true })

    try {
      while (true) {
        if (signal?.aborted) return

        // 逐条拉取，await 本身就是流式语义
        // eslint-disable-next-line no-await-in-loop
        const event = unwrapMaf(await bridge.nextChatEvent(handle.streamId))

        if (event === null) return

        // 会话列表变了不是对话内容，转成广播，渲染层不该看见它
        if (event.event === 'conversations_changed') {
          emitConversationsChanged()
          continue
        }

        yield event
      }
    } finally {
      signal?.removeEventListener('abort', onAbort)
      // 中途 return / throw 时没人再拉这一轮，必须让运行时停下，否则模型会一直跑下去
      bridge.cancelChat(handle.streamId)
    }
  }
```

`const handle = unwrapMaf(await bridge.startChat(request))` 启动了c#的后台流，换取了streamId的句柄；

我们绑定外部的取消信号，从而实现用户取消功能：

```ts
const onAbort = () => bridge.cancelChat(handle.streamId)
signal?.addEventListener('abort', onAbort, { once: true })
```

在while循环内，我们主动拉取下一条事件，await本身异步阻塞等待，就形成了流式传输：

```cs
const event = unwrapMaf(await bridge.nextChatEvent(handle.streamId))
```

像刚才说的一样，原生模块返回了null就代表流关闭：

```cs
if (event === null) returna
```

最后清理：

```ts
finally {
    signal?.removeEventListener('abort', onAbort)
    // 6. 兜底清理：如果调用方中途 break / return / throw，通知 C# 停止后台生成
    bridge.cancelChat(handle.streamId)
  }
```

在每一次的await中，每一次 `nextChatEvent` 发出后，Promise 会一直 pending，直到 C# 吐出下一条事件或流结束。

`cancelChat` 极其重要：如果上层 `for await` 循环因为页面卸载或异常提前退出，必须把后台 C# 的 LLM 请求停掉，否则模型会继续空跑消耗 Token。

获取了json信息之后，我们需要解析为统一的`MafResult<T>`，然后通过ipc传输到前端让渲染进程可以处理这些信息。

```ts
async function call<T>(method: string, payload: unknown): Promise<MafResult<T>> {
  try {
    const raw = await invoke(method, JSON.stringify(payload ?? {}))
    const envelope = JSON.parse(raw) as { ok?: boolean; value?: T; error?: MafErrorDto }

    return envelope.ok === true
      ? { ok: true, data: envelope.value as T }
      : { ok: false, error: envelope.error ?? { code: 'unknown', message: '运行时没有返回错误详情' } }
  } catch (error) {
    return { ok: false, error: { code: 'maf_unavailable', message: String(error) } }
  }
}

// Chat.next 实际就是一次普通的 JSON RPC 调用
nextChatEvent: (streamId) => call<ChatStreamEvent | null>('Chat.next', { streamId }),
```

c#侧用一个`ConcurrentDictionary<string, StreamSession>` 维护所有活跃的流，每个 `StreamSession` 内部持有一条有界通道 `Channel<ChatStreamEvent>`：

```cs
public Channel<ChatStreamEvent> Events { get; } = Channel.CreateBounded<ChatStreamEvent>(
    new BoundedChannelOptions(256)
    {
        SingleReader = true,
        SingleWriter = true,
        FullMode = BoundedChannelFullMode.Wait
    });
```

当 `MafBridge.nextChatEvent` 将 C# 返回的 JSON 字符串解析为 `MafResult<ChatStreamEvent | null>` 之后，事件按 **「传输解包 → 业务分发 → Pinia 响应式状态 → 虚拟化视图渲染」** 四层流向页面组件。

```mermaid
flowchart LR
  A["MafBridge.nextChatEvent<br/>JSON.parse → MafResult"] --> B["MafClient.streamChat<br/>unwrapMaf → yield ChatStreamEvent"]
  B --> C["agentTurn.ts<br/>for await + handleEvent 分发"]
  C -- "同步回调 handlers" --> D["agentChatStore.ts (Pinia)<br/>更新 reply 响应式代理 + markRaw"]
  C -- "tool_call 并发执行" --> T["runTool → submitToolResult<br/>回填 C# 挂起的工具调用"]
  D -- "storeToRefs" --> E["AgentChatPanel.vue<br/>VirtualList / AgentTrace / MarkdownRender / 审批卡片"]
```
解包了之后，上层就只需要for await来消费正常的事件了，错误统一通过 `MafError` 抛出：


```ts
while (true) {
  if (signal?.aborted) return

  // 1. 解包 MafResult：ok=true 返回事件或 null，ok=false 抛出带 code 的 MafError
  const event = unwrapMaf(await bridge.nextChatEvent(handle.streamId))

  // 2. 哨兵值 null 表示后端流已彻底关闭
  if (event === null) return

  // 3. 旁路事件拦截：会话列表变更转内部广播，不进入对话流
  if (event.event === 'conversations_changed') {
    emitConversationsChanged()
    continue
  }

  yield event
}
```

业务服务层可以不碰vue的响应式，负责把通用`ChatStreamEvent` 翻译成强类型的 `AgentTurnHandlers` 回调，并协调客户端工具的并发执行与结果回填：

```ts
for await (const event of client.streamChat({ ... }, signal)) {
  if (signal?.aborted) break
  handleEvent(event, handlers, inflightTools, signal)
}
```

`AgentChatPanel.vue` 文件中，组件通过`storeToRefs(store)` 订阅 `messages`、`studyState`、`interviewState`，交由 `<VirtualList>` 按 `message.id` 虚拟化渲染每条消息：

```vue
<!-- 1. 思考与工具调用轨迹 -->
<AgentTrace :steps="message.steps" :phase="message.phase" />

<!-- 2. Human-in-the-Loop 审批卡片（点击后反向调用 submit*Decision 唤醒 C# RequestPort） -->
<PlanApprovalCard
  v-if="message.plan"
  :plan="message.plan"
  :decision="message.planDecision"
  :submitting="message.submittingPlan"
  @decide="(decision) => store.decidePlan(message.id, decision)"
/>

<!-- 3. 流式 Markdown 正文渲染（合并解析 + 节点虚拟化） -->
<MarkdownRender
  v-if="message.content"
  mode="chat"
  :content="message.content"
  :final="message.status === 'done' || message.status === 'failed'"
  :parse-coalesce-ms="32"
  node-virtual="auto"
  :max-live-nodes="120"
  :batch-rendering="true"
/>
```

## 流式渲染的优化

组件的性能优化不只是`<VirtualList>`，必须要从消息的状态更新再到列表的虚拟化，再到markdown的增量解析和节点分批渲染的多层的优化体系。

pinia会管理流式消息的状态；virtualList会控制消息级别的DOM数量；markdownRender会控制markdown的解析频率；markdown内部的节点会虚拟化和批量渲染来控制单条长消息的DOM数量和创建节奏。

我们沿着一次 Token 到达的完整链路分析就可以了解这个完整的过程。

先看pinia是怎么控制流式数据进入组件的：

```ts
const store = useAgentChatStore()

const {
  messages,
  isRunning,
  conversations,
  activeId,
  loadingHistory,
  historyError,
  studyState,
  interviewState,
} = storeToRefs(store)
```

我们知道`storeToRefs()` 是Pinia提供的一个方法，pinia store本身就是响应式对象，这个可以把store里的响应式状态转换为Ref。

例如：

```ts
const { messages } = storeToRefs(store)
```

这样就可以在组件中通过：

```ts
messages.value
```

访问状态，同时保留响应式追踪，它并不是另外创建了一套消息数据，也不是每次变化都复制整个数组。

然后是消息的虚拟化，接下来是：

```vue
<VirtualList
  v-else
  :items="messages"
  :item-key="keyOfMessage"
  :estimate-size="160"
  follow-latest
  class="min-h-0 flex-1"
>
```

它解决的是一个非常直接的问题，当历史的聊天记录不断增加，不能把所有消息保留在DOM里，不然导致渲染卡死和内存暴增，虚拟滚动技术在各大ui开发和应用开发里屡见不鲜。

这里几个属性值得关注：

|属性|作用|
|---|---|
|`items`|虚拟列表的数据源|
|`item-key`|使用稳定的消息 ID 标识每个项目|
|`estimate-size`|预估每条消息的高度|
|`follow-latest`|新消息到达时跟随最新消息|

其中 `item-key` 很重要。

```ts
const keyOfMessage = (message: AgentMessage) => message.id
```

使用稳定 ID 可以帮助虚拟列表识别消息身份，避免仅仅因为数组位置变化而错误复用列表项。

`estimate-size` 则与滚动位置计算有关。消息高度不固定，因此虚拟列表通常需要估算高度，并在实际渲染后根据测量结果修正。

MarkdownRender是流式的解析合并，这个是最值得深入的地方：

```vue
<MarkdownRender
  v-if="message.content"
  mode="chat"
  :content="message.content"
  :final="message.status === 'done' || message.status === 'failed'"
  :parse-coalesce-ms="32"
  node-virtual="auto"
  :max-live-nodes="120"
  :live-node-buffer="24"
  :viewport-priority="true"
  :defer-nodes-until-visible="true"
  :batch-rendering="true"
  :render-batch-size="24"
  :render-batch-delay="16"
  :render-batch-budget-ms="4"
  :fade="false"
/>
```

做的优化是非常多的。这里有解析合并优化，`parse-coalesce-ms`。

```
:parse-coalesce-ms="32"
```

假设模型持续输出 Token：

```
第 1 次：Hello
第 2 次： World
第 3 次：!
第 4 次： How
第 5 次： are
第 6 次： you?
```

如果每次更新都立即重新解析整个 Markdown 文档，就会产生大量重复工作。

假设每秒收到 100 次增量：

- 不合并：可能触发 100 次解析。
- 合并窗口为 32ms：理论上可以将短时间内的多次更新合并成较少的解析任务。


![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798282144151-nbl7jou0.webp)

这就是一个很重要的性能思想，数据更新频率不必等于视图解析频率，模型可以持续输出增量，但是UI那没必要对每一个增量都执行完整的Markdown解析，32ms 大约对应 31.25 次/秒，已经接近常见屏幕刷新频率的量级。

当然，这不代表解析一定每 32ms 执行一次，还要看组件内部采用的是 debounce、throttle 还是定时合并。

然后还包括了节点虚拟化`node-virtual`，这里写的是auto：

```
node-virtual="auto"
:max-live-nodes="120"
:live-node-buffer="24"
:viewport-priority="true"
:defer-nodes-until-visible="true"
```

这就已经是第二层的虚拟化了，这里`MarkdownRender` 则是消息内部的节点级别虚拟化。例如一条很长的 Agent 回答：

```
# 项目分析

## 第一部分

大量文字……

## 第二部分

大量文字……

## 第三部分

大量代码……

## 第四部分

大量表格……
```

即使聊天列表只渲染了当前的一条消息，这条消息本身也可能有几百甚至上千个 Markdown 节点。

如果全部转换成 DOM，仍然会产生很大的渲染成本。所以 MarkdownRender 又进行一次控制：

- `node-virtual="auto"`：自动决定是否启用节点虚拟化。
    
- `max-live-nodes="120"`：限制同时处于活动状态的节点数量。
    
- `live-node-buffer="24"`：提供额外的活动节点缓冲。
    
- `viewport-priority="true"`：优先处理视口附近的节点。
    
- `defer-nodes-until-visible="true"`：延迟处理尚未进入视口的节点。

虚拟化的重要思想就是不要为了展示一条长信息就提前创建内部所有的DOM节点，这和 VirtualList 的思想一致，只不过作用对象不同。

批量渲染功能可以解决：即使我们只需要渲染视口附近的节点，如果一次性创建几十甚至上百个复杂 Markdown 节点，仍然可能造成主线程卡顿。

```
:batch-rendering="true"
:render-batch-size="24"
:render-batch-delay="16"
:render-batch-budget-ms="4"
```

那么把渲染任务拆成多个批次，比如

```
需要渲染 120 个节点

Batch 1：渲染 24 个
Batch 2：渲染 24 个
Batch 3：渲染 24 个
Batch 4：渲染 24 个
Batch 5：渲染 24 个
```

几个参数：

|参数|含义|
|---|---|
|`render-batch-size`|每批最多处理 24 个节点|
|`render-batch-delay`|批次调度间隔 16ms|
|`render-batch-budget-ms`|每批渲染时间预算约 4ms|

这里尤其值得关注 `render-batch-budget-ms`。这个是时间预算，浏览器不仅要执行vue的渲染工作，还要去处理用户的输入、滚动、布局、绘制等任务，如果一次渲染的任务耗时很长，就会影响到交互响应。

因此我们可以给每批渲染设置时间预算来避免占用主线程太久，不过需要强调：这几个属性的具体行为仍然要看 `MarkdownRender` 内部实现。仅凭调用处无法确认它究竟使用 `requestAnimationFrame`、`setTimeout` 还是其他调度机制，也无法确认 4ms 是硬限制还是软预算。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798282413471-8i6ckfvw.webp)

## markstream-vue

刚才我们说的都是源自于一个叫做`markstream-vue` 的npm包，他值得单独拿出来说。它面对的核心矛盾是：

> 每来一个 delta，都要**重算一遍整段文本**、**重新 diff 一遍节点数组**。而内容会一直变长。

那么就有两个成本，一个是CPU成本，整段重新解析，会让内容逐Token增长，重复解析总量接近O(n^2)，每一次patch会掉几百个节点，那就是一个长任务，一个帧放不下就会导致掉帧。

因此这个npm包重点要解决的事情就是，把一次要做完的事情给拆分为多次可以做一点，三层节流就是为了这个目标而制作的。先降低了触发的频率之后再控制单次规模，最后让规模跟着机器跑。

里面有两个很值得看的内部组件，分别是NodeRender还有SimpleInlineRender；

前者是核心渲染器来吧解析后的AST节点给映射到组件并支持流式复用，批量处理和可选虚拟化；
后者针对文本、强调、链接等简单行内节点提供快速渲染路径，避免所有内容都经过完整的块级节点渲染器。


```mermaid
flowchart TB
    A["content += delta"] --> B
    subgraph B["L1 · content watcher (flush: sync)"]
        B1["是纯追加 且 增量无块级语法？"]
        B1 -- 是 --> B2["立刻解析（快路径）"]
        B1 -- 否 --> B3["delay = max(0, coalesceMs − (now − 上次解析)"]
    end
    B2 --> C
    B3 --> C["nodes 数组（每次解析产出全新数组）"]
    C --> D
    subgraph D["L2 · renderedCount 游标"]
        D1["只渲染 nodes[0, renderedCount)"]
        D2["其余 → node-placeholder，高度 = estimateHeight()"]
    end
    D --> E
    subgraph E["L3 · 调度 + 自适应"]
        E1["immediate / idle / rAF+watchdog / setTimeout"]
        E2["nextTick 后测耗时 → 调 adaptiveBatchSize"]
    end
    E2 -- 下一轮 --> D

```

L1的作用是解析合帧，通过削减频率来控制。

延迟 = max(0, coalesceMs − (now() − 上次解析时间))
延迟 ≤ 0 → 立刻解析
延迟 > 0 → setTimeout(解析, 延迟)

如果本次是纯追加，并且增量里没有出现什么块级语法比如空行、#、列表符、围栏等，就直接去解析不会等待。

因为块级语法是半成品库最容易出错的地方，流式输出到一半的时候 一些符号已经开了但是没有闭合，表格的表头出现了，就会让解析出现一个错误的结构；下一个delta来了再去解析，结果又会被推翻，表现为输出会闪烁，而且多做了工作，因此这条快路径是快速解析那些可以稳定渲染的内容，就比如平常的文字。

L2是渲染分批，用于控制单次的规模。里面的状态有5个：

| 变量                     | 作用                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------- |
| `renderedCount`        | 唯一的进度游标：已渲染节点数                                                                                        |
| `desiredRenderedCount` | 目标数 = `max(liveRange.end + liveNodeBuffer, initialRenderBatchSize)`，**单调不减**（`max(renderedCount, …)`） |
| `pendingAmount`        | 待推进的增量；**已排着定时器时，新请求只累加它，不新建定时器**                                                                     |
| `phase`                | `'raf' \| 'idle' \| 'timeout'`，决定用哪个 api 取消                                                           |
| `token`                | 每轮自增，`nextTick` 回调里先校验它没变 → 防止过期回调乱改                                                                  |

`pendingAmount` 的累加语义：这是**背压**的处理方式。内容来得快时，不会排出一堆定时器，而是把它们归并成下一轮多做几个。


**renderedCount** 是当前的进度，这是最重要的，可以理解成一个游标：

```
真实 DOM                  占位节点
[0 ... 47]                [48 ... 499]
          ↑
    renderedCount
```

每次推进，它都会增加。

关键是为什么调度器要去选择不同的API，浏览器有好几种调度时机，这个我们应该比较熟悉：

rAF，也就是requestAnimationFrame，在下一次绘制之间回调，我们学习了很多次，但它有一个很重要的问题：**页面进入后台时，rAF 可能被浏览器暂停或大幅降频。**

因此，不能只依赖 rAF。

requestldleCallback，利用浏览器的空闲时间：

```ts
requestIdleCallback(() => {
  renderNextBatch()
}, {
  timeout: 120
})
```

这个API的设计思想是浏览器当前没有紧急任务的时候，可以利用空闲时间来执行一些非紧急工作，比如：

```
浏览器一帧的工作：

处理用户输入
处理 JavaScript
计算样式
布局
绘制
    ↓
如果还有空闲时间
    ↓
执行 requestIdleCallback 回调
```

那么就比较适合预加载、非紧急数据的数据处理、后续节点的渐进式渲染、不需要立即呈现的工作。这里的 `timeout: 120` 值得注意。

它表示如果一直没有合适的空闲时间，浏览器也应该在超时条件满足后安排回调。

然后可以依靠setTimeout来调度兜底：

```ts
setTimeout(renderNextBatch, 16)
```
不依赖浏览器是否正处于绘制周期，也不要求浏览器认为当前存在空闲时间，因此，它主要承担兜底职责。

貌似rAF配置了一个看门狗：

```
             启动 rAF
                │
                ├───────────────┐
                │               │
          rAF 正常回调       setTimeout 看门狗
                │               │
                └───────┬───────┘
                        │
                   谁先触发？
                        │
                 执行任务并取消另一个
```

这里ai给出的解释是，用悲观来看待问题，不能假设rAF一定会去执行，因为用户切换到后台可能页面没有触发`visibilitychange`；rAF已经被浏览器暂停；看门狗定时器可以提供另一条执行路径。

反过来如果raf先执行，就取消看门口，这是一种典型的双路径调度，开发者可以学习和借鉴这种开发思路。另外，页面已经明确处于 `hidden` 状态时，直接使用 setTimeout，也可以避免把任务安排到一个可能长期不触发的 rAF 上。

并且markstream-vue还会渲染占位的节点，假设一篇 Markdown 文档有 100 个节点，每个节点平均高度 100px。

那么整个文档的理论高度就是：

$$
 H = 100 \times 100 = 10000px 
$$

现在我们只渲染前 20 个节点，未渲染的节点直接不创建：

```
真实 DOM：

Node 0
Node 1
...
Node 19
```

页面高度只有：

$$
 H = 20 \times 100 = 2000px 
$$

随后渲染下一批 20 个节点：

```
真实 DOM：

Node 0
...
Node 39
```

页面高度变成：

$$
 H = 40 \times 100 = 4000px 
$$

继续渲染，页面高度不断增长，这会导致滚动容器的布局高度不断变化，比如当用户正在阅读文档靠下的位置，浏览器此时可能需要重新计算滚动范围、滚动位置和视口区域，特别是当页面已经滚动到底部时，内容高度增加可能导致用户看到滚动位置发生变化。

这就是占位节点要解决的问题。

因此未渲染节点可以使用占位高度，即便不去创建真实的组件，但是可以保留一个空间

```html
<div class="node-placeholder" style="height: 100px"></div>
```

这样，初始 DOM 可以是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798290961711-r0gegwd8.webp)

后续即使把占位节点替换成真实节点，只要真实节点高度和占位高度接近，文档整体高度就不会发生明显变化。

**未渲染的节点不是不存在，而是暂时用占位节点维持布局。**

那么占位高度是需要估算的，就涉及到一个难点，因为md的节点高度不固定，例如：

|节点类型|高度可能受到什么影响|
|---|---|
|标题|字体、行高、上下间距|
|普通段落|文本长度、容器宽度、换行|
|代码块|代码行数、代码字体、滚动区域|
|表格|列宽、行数、单元格内容|
|Mermaid|图表结构、最终布局|
|数学公式|公式复杂度、换行|

因此，不可能简单地认为每个节点都是 100px。

这里有两个来源：

一种是探针测量办法，先实际渲染一些节点，测量它们的真实高度。

例如：

```
节点 0： 40px
节点 1： 80px
节点 2：120px
节点 3： 60px
```

系统就可以知道某些节点的真实高度。

第二种是平均高度，如果某个节点尚未测量，就根据已测量节点的平均高度估算。

假设已测量节点的高度是：

$$
 40,\ 80,\ 120,\ 60 
$$

那么平均高度：


$$
 \bar H = \frac{40+80+120+60}{4}=75px 
$$

如果某个未知节点暂时没有高度信息，就可以先使用 75px 作为估算值，实际实现还可能根据节点类型、内容长度等信息做进一步估算；你提供的这段描述没有给出具体公式，所以不能直接断言它使用了哪一种计算方式。

 **估算不准确会发生什么？**

假设某个占位节点估算高度为 75px，但真实渲染后高度是 120px。

那么替换时会产生：

$$
 \Delta H = 120-75=45px 
$$

也就是说，文档布局会增加 45px。

如果用户正在阅读这个节点后面的内容，就可能感受到页面位置轻微变化。

这就是占位技术的代价：

- 好处：未渲染节点仍然占据空间，减少整体布局变化。
    
- 代价：高度只是估算值，替换时仍可能出现布局偏移。

它并不能保证 CLS（Cumulative Layout Shift）绝对为零，只是尽量降低布局变化。

这就是整个L2的机制。

接下来有个我自己个人的疑问：那么markstream-vue内部没有保存一套tab来映射不同富文本的高度吗？

似乎一些成熟的虚拟滚动会去实现这种方式，用类型级估算比如例如段落、标题、代码块分别有一个初始高度估计、某个具体节点真正渲染后，记录它的实际高度、根据已测量节点更新平均值或估算模型。

这种是一个合理的实现设计，Markstream 目前的 2.x 文档，发现一个值得补充的细节：**它确实已经有比简单平均高度更完善的高度估算体系。**

而且还引入了可选的高度估算引擎 `@chenglou/pretext`。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798291298628-bm8cxk5e.webp)

Markstream 2.x 文档公开了 `heightCache`、`heightCacheWidth` 等机制，说明它支持按具体节点缓存高度，而不是单纯依赖一个全局平均值。

特别是宽度也参与缓存有效性判断：容器宽度改变时，旧高度可能失效，因为文本换行会改变节点高度。

L3解决的问题是渲染优化里最值得学习的一层，他实现了一个batchSize动态调整的效果，因为考虑到设备的性能差异问题，固定batchSize并不是一个好的设计。

假设我们设置：

```
renderBatchSize = 24
```

这意味着每轮最多推进 24 个节点。

但不同设备的处理能力存在差异。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798292388296-doy8f5as.webp)

我们真正需要控制的其实不是节点数量，而是：

$$
 \boxed{\text{单次渲染任务的执行时间}} 
$$

这就是 L3 的设计出发点。

在markstream-vue中，使用的是AIMD的简化思想，这常见于TCP拥堵的控制，TCP面对的问题是，网络带宽并不是固定的，发送方也无法知道网络当前能承受多少的流量，因此TCP会在状态良好的时候增加发送速率；在拥堵的时候迅速降低发送速率，这个迁移到Markstream里面就类似：

- 渲染耗时太长：减少下一批节点数。
    
- 渲染耗时很短：增加下一批节点数。

经典 AIMD 的 AI 是加法增加，而这里使用乘法增加，因此更准确地说，它是 AIMD 思想的自适应变体。

```ts
budget = max(2, renderBatchBudgetMs ?? 6)
floor = max(1, floor(batchSize / 4))
```

假设：

```ts
renderBatchSize = 24
renderBatchBudgetMs = 4
```

那么：

$$
 budget = \max(2,4)=4ms 
$$

$$
 floor = \max(1,\lfloor 24/4\rfloor)=6 
$$

含义：

|参数|值|作用|
|---|---|---|
|budget|4ms|希望一次渲染控制在附近的时间预算|
|floor|6|自适应批次的最小值|
|batchSize|24|自适应批次的最大值|
因此：

$$
 6 \leq adaptiveBatchSize \leq 24 
$$

注意，这里的 4ms 是目标预算，不是硬性执行时间限制。JavaScript 任务一旦开始执行，通常不能被浏览器中途强制打断。

如果耗时比较长，就出现乘法退让：

```ts
if (elapsed > budget * 1.5) {
  adaptiveBatchSize = Math.max(
    floor,
    Math.floor(adaptiveBatchSize * 0.8)
  )
}
```

意思是：

如果本轮执行时间超过预算的 1.5 倍，就将批次大小缩减到原来的 80%。

**耗时很短：乘法回升**

```ts
if (elapsed < budget * 0.6) {
  adaptiveBatchSize = Math.min(
    batchSize,
    Math.ceil(adaptiveBatchSize * 1.2)
  )
}
```

如果本轮耗时低于预算的 60%，说明还有性能余量。

就增加 20%。

这就是L3做的事情。

## 通过Performance来监测和优化

无论是electron还是web开发（两者都一样），你都可以ctrl shift i 来打开开发者工具，perfomance是我们很重要的调试和监测工具，在性能优化上我们需要它给我们提供的数据：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798308722014-bvveujnv.webp)

### performance工具的指标

INP 叫做**Interaction to Next Paint** ，意思是下一次绘制交互延迟，这个是衡量网页交互响应速度的核心性能指标之一。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798310935022-iz7lu6gk.webp)

INP = 64ms，表示用户进行交互后，浏览器完成对应的下一次视觉更新，测得的延迟为 64 毫秒。

INP有三个组成的阶段，一个是输入延迟，浏览器收到了交互，等待主线程有机会处理事件的时间；处理耗时，执行事件回调以及相关同步 javascript的时间；呈现延迟，从事件处理结束到浏览器完成下一次绘制的时间。

$$
 INP = InputDelay + ProcessingDuration + PresentationDelay 
$$

Google Web Vitals 使用以下标准：

|INP|评价|
|---|---|
|≤ 200ms|良好|
|200ms–500ms|需要改进|
|> 500ms|较差|

因此，64ms 属于非常不错的交互响应水平。

然后是LCP，最大内容绘制，是Core Web Vitals 的核心指标之一。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798311195512-wl7f6cne.webp)

衡量的是从页面开始加载，到视口最大的内容元素完成绘制需要多长时间，例如 Agent 应用首次打开时，浏览器可能需要显示：

- 应用主界面。
- Agent 聊天区域。
- 欢迎页或空状态插画。
- 页面中的大标题、文本区域或图片。

浏览器会跟踪视口中符合条件的内容元素，并测量最大内容元素完成绘制的时间。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798311244914-txh9qm8l.webp)

LCP 越低，用户越早看到页面的主要内容。

| LCP       | 评价   |
| --------- | ---- |
| ≤ 2.5 秒   | 良好   |
| 2.5–4.0 秒 | 需要改进 |
| > 4.0 秒   | 较差   |
接下来是CLS这个指标。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798311332957-6ay8hkto.webp)

衡量的是页面在加载和使用过程里，是否发生了用户非预期的布局移动，越低说明布局稳定性越高。CLS 并不是简单统计页面移动了多少次，而是根据布局偏移的影响范围和移动距离计算分数。

单次布局偏移的基本计算公式：

$$
 Layout\ Shift\ Score = Impact\ Fraction \times Distance\ Fraction 
$$

其中：

- **Impact Fraction**：发生移动的元素影响了多大比例的视口。
- **Distance Fraction**：元素移动距离占视口尺寸的比例。

假设某个元素发生移动：

- 影响了视口面积的 30%。
- 移动距离占视口高度的 20%。

那么：

$$
 0.3 \times 0.2 = 0.06 
$$

这次布局偏移的分数就是 0.06。





我们来看看ai给我们的解答：

### **Agent 流式渲染性能指标总览**

| 指标                    | 测量结果                           | 指标含义                     | 初步分析                         |
| --------------------- | ------------------------------ | ------------------------ | ---------------------------- |
| 录制时长                  | 60.30 s                        | Performance Trace 的总录制时间 | 本次测试时间范围                     |
| 主线程 RunTask 总耗时       | 17,316.4 ms                    | Renderer 主线程执行任务的累计时间    | 占录制时长 28.7%，主线程存在较明显工作负载     |
| 总渲染帧数（Commit）         | 1,874 帧                        | 统计到的帧提交数量                | 用于评估页面渲染活动                   |
| 平均帧耗时                 | 7.42 ms                        | 每帧耗时的算术平均值               | 平均值低于 16.67ms，但不能代表每帧都流畅     |
| P50 帧耗时               | 3.27 ms                        | 50% 的帧耗时不超过该值            | 典型帧的处理成本较低                   |
| P90 帧耗时               | 19.79 ms                       | 90% 的帧耗时不超过该值            | 已超过 60 FPS 的单帧预算             |
| P95 帧耗时               | 23.70 ms                       | 95% 的帧耗时不超过该值            | 存在明显的尾部慢帧                    |
| 最大帧耗时                 | 65.65 ms                       | 最慢一帧的耗时                  | 出现明显卡顿                       |
| 超预算帧（>16.67ms）        | 409 / 1,874（21.8%）             | 超过 60 FPS 单帧时间预算的帧占比     | 帧时间稳定性不足                     |
| 严重超预算帧（>33.3ms）       | 18 帧                           | 超过 30 FPS 单帧时间预算的帧数量     | 存在较明显的卡顿帧                    |
| Long Tasks（≥50ms）     | 4 次（排除 DevTools 启动干扰后实际应用 3 次） | 主线程连续执行超过 50ms 的长任务      | 需要排查 GC 和重帧渲染                |
| UpdateLayoutTree      | 2,601 次 / 7,608.6 ms           | 浏览器样式及相关布局树更新工作          | 累计耗时约占主线程总耗时 44.0%，是主要瓶颈     |
| UpdateLayoutTree P90  | 13.59 ms                       | 90% 的样式更新事件耗时不超过该值       | 部分样式更新已经接近一帧预算               |
| UpdateLayoutTree 最大耗时 | 26.97 ms                       | 单次样式更新的最大耗时              | 单次操作就可能突破 60 FPS 帧预算         |
| Layout                | 538.8 ms                       | 浏览器计算元素几何尺寸和位置的累计耗时      | 相对较低，不是当前主要瓶颈                |
| Paint                 | 1,409.9 ms                     | 浏览器绘制页面内容的累计耗时           | 存在一定绘制开销，但低于样式计算             |
| GC                    | 264 次 / 1,676.7 ms             | V8 垃圾回收次数和累计耗时           | GC 占用了一定主线程时间                |
| MinorGC 长任务           | 4 次 / 278.6 ms                 | 新生代垃圾回收产生的长耗时事件          | 可能存在较大的短生命周期对象分配压力           |
| MinorGC 最大耗时          | 146.01 ms                      | 单次 MinorGC 最大耗时          | 可能造成明显主线程停顿                  |
| DOM 节点数（开始）           | 41,405                         | 录制开始时页面 DOM 节点数量         | 初始 DOM 规模已经较大                |
| DOM 节点数（峰值）           | 68,248                         | 录制期间 DOM 节点数量峰值          | 需要检查历史消息、Trace、编辑器等组件是否过量挂载  |
| DOM 节点数（结束）           | 38,443                         | 录制结束时页面 DOM 节点数量         | DOM 数量有所下降，但仍然较高             |
| JS Heap（开始）           | 132 MB                         | 开始时 JavaScript 堆内存       | 内存基线                         |
| JS Heap（结束）           | 152.4 MB                       | 结束时 JavaScript 堆内存       | 比开始时增加约 20.4 MB，需进一步判断是否持续增长 |

### **关键性能结论**

|优先级|性能问题|证据|优化方向|
|---|---|---|---|
|P0|样式重算开销过高|UpdateLayoutTree 累计 7,608.6ms，占主线程 44.0%|CSS 样式边界隔离、排查高频 class 和 CSS 变量变化|
|P0|VirtualList 强制同步回流|Forced Reflow 272 次，累计 358.8ms|合并 DOM 读取，结合 ResizeObserver / requestAnimationFrame|
|P1|DOM 节点数量过大|DOM 峰值 68,248|排查历史消息、AgentTrace、Monaco、KeepAlive|
|P1|GC 停顿|GC 累计 1,676.7ms，存在 146ms 长任务|分析临时对象分配和内存引用关系|
|P2|高频文本更新和定时器操作|setElementText 236.71ms、clearTimeout 235.73ms|流式 Delta 使用 rAF 合批，检查定时器重置逻辑|

可以看到主线程的耗时真的很高，Chromium 的 Renderer 进程中有一个非常重要的线程：

`CrRendererMain`，它就是你当前页面执行大量 JavaScript、处理 DOM、执行样式计算等工作的主要线程。

可以把它理解成页面的主要工作线程。60.3 秒的录制时间中，它累计执行了约 17.3 秒的任务。

计算：

$$
 \frac{17316.4}{60300}\times100\% \approx28.7\% 
$$

约 28.7% 的录制时间，主线程正在执行任务，其余时间可能在等待、空闲，或者执行其他线程上的工作。

主线程任务可能集中在某些关键帧发生。比如某一帧需要 25ms 才能处理完，即使整个一分钟的平均占用率不高，也会产生明显掉帧。浏览器显示画面是按帧进行的。如果目标是 60 FPS：
$$

 T_{\text{frame}}=\frac{1000}{60} \approx16.67ms 
$$

也就是说，每帧大约只有 16.67ms 的预算。

数据中：

- p50 = 3.27ms：一半帧的耗时不超过 3.27ms。
    
- p90 = 19.79ms：90% 的帧不超过 19.79ms。
    
- p95 = 23.70ms：95% 的帧不超过 23.70ms。
    
- max = 65.65ms：最慢的一帧花了 65.65ms。

虽然大多数帧比较快，但较慢的那部分帧已经突破 60 FPS 的预算，说明按照它采用的帧耗时判定方法，约 21.8% 的帧超过了 16.67ms。

```
Long Tasks >= 50ms：4 次
```

浏览器中有一个重要概念：Long Task，一般来说，如果主线程上的一个连续任务执行超过 50ms，就会被认为是长任务，因为 JavaScript 执行期间，主线程不能及时处理其他任务。

例如：

```
时间轴：

0ms                  50ms                 100ms
|---------------------|---------------------|

     一个 JavaScript 长任务
|-------------------------------------------|
```

在这段时间里，页面可能无法及时响应用户输入，也无法按预期完成渲染。报告指出：

- 146.17ms：MinorGC。
- 75.40ms：MinorGC。
- 65.65ms：重帧渲染。

V8 在回收某些内存时，也可能占用主线程，这就引出了后面的 DOM 数量和内存问题。最大的问题是**UpdateLayoutTree**

```
UpdateLayoutTree：2,601 次
累计耗时：7,608.6 ms
占主线程总耗时：44.0%
p90：13.59 ms
max：26.97 ms
```

UpdateLayoutTree是 Chromium Trace 中用于**表示样式和布局树更新相关工作的事件名称**。这里主要反映浏览器更新样式计算所需的内部结构、重新计算元素样式等开销，说明**浏览器正在重新判断页面中大量元素应该使用什么 CSS 样式。**

这也解释了为什么 `markstream-vue` 解析速度很快，但页面依然可能卡顿。

还有个瓶颈是性能回流问题，这是虚拟列表造成的，这部分涉及一个非常重要的浏览器性能知识点：**读写 DOM 的顺序。**

报告中指出：

```
Forced Reflow：272 次
累计耗时：358.8ms

VirtualList.vue
updateOverflowState()

37 次：151.35ms
```

我们先看典型问题代码：

```ts
function updateOverflowState() {
  // 写入 DOM
  element.value?.classList.add('updated');

  // 读取布局信息
  const isOverflow =
    element.value!.scrollHeight >
    element.value!.clientHeight;

  // 更新状态
  hasOverflow.value = isOverflow;
}
```

问题在哪里？

在这里：

```ts
element.value!.scrollHeight
element.value!.clientHeight
```

它们属于需要布局信息的 DOM 几何属性。假设当前流程：

```
JavaScript
   |
   v
修改 DOM / CSS
   |
   v
浏览器将样式和布局标记为 Dirty
   |
   v
JavaScript 继续执行
   |
   v
读取 scrollHeight
   |
   v
浏览器发现布局信息已经过期
   |
   v
强制同步计算布局
   |
   v
返回 scrollHeight
```

正常情况下，浏览器可以把多次 DOM 修改合并起来，在合适的渲染阶段统一计算，但如果 JavaScript 在修改 DOM 之后，马上读取依赖布局的属性，浏览器就可能不得不提前计算。

这就是 Forced Synchronous Layout，也常被称为 Forced Reflow。它特别影响虚拟列表，本来虚拟列表就要维护可视区域和计算内容高度来判断溢出，进而控制滚动来决定显示，所以不可避免会接触：

```ts
scrollHeight
clientHeight
offsetHeight
getBoundingClientRect()
```

这些属性本身并不危险。

真正危险的是：在 DOM 写入之后，频繁同步读取布局属性。

```ts
// 写
element.style.height = '500px';

// 读
const height = element.offsetHeight;

// 写
element.style.width = '300px';

// 读
const width = element.offsetWidth;
```

**正确的思路：批量读取，再批量写入**

```ts
let rafId = 0;

function scheduleOverflowCheck() {
  if (rafId !== 0) return;

  rafId = requestAnimationFrame(() => {
    rafId = 0;

    const element = container.value;
    if (!element) return;

    // 统一读取布局信息
    const isOverflow =
      element.scrollHeight > element.clientHeight;

    // 再统一更新状态
    hasOverflow.value = isOverflow;
  });
}
```

这样至少可以合并同一帧内重复触发的检测。

>不过要注意：如果之前已有 DOM 写入，放进 `requestAnimationFrame` 并不保证不会发生强制回流。它主要解决重复调用和调度时机问题。

我们可以用隔离样式来优化性能，因为浏览器**并不总是只重新计算发生变化的那个 DOM 节点的样式。当一个节点发生变化时，浏览器可能需要检查它的后代节点，甚至受到祖先状态变化影响的其他节点。**

流式渲染的聊天界面有一个典型特点：流式输出时，实际上只需要更新当前消息，但页面中同时存在大量历史消息、Markdown 节点、代码块、AgentTrace 等 DOM。我们希望把一次局部更新的影响限制在当前消息内部，而不是让浏览器反复处理大量无关节点。

假设 LLM 每次产生一个 Delta：

```ts
content.value += delta;
```

Vue 更新当前消息对应的文本节点，浏览器随后需要处理样式、布局和绘制等工作。理想情况下，我们希望：

```
当前消息发生变化
    ↓
只处理当前消息相关的样式和布局
    ↓
更新当前消息的显示
```

但实际情况可能更复杂。例如，你有这样的 CSS：

```css
.message-bubble p {
  margin: 8px 0;
}

.message-bubble code {
  font-size: 13px;
}

.agent-chat-panel .message-bubble {
  color: var(--message-color);
}
```

当某个祖先节点的 class、style 或 CSS 变量发生变化时，浏览器可能需要重新检查大量后代节点的样式。

尤其是祖先class发生了变化的时候，而大量的后代元素使用这些变量。因此，**DOM 更新范围和样式重算范围并不一定相同。**

这也是报告中一个值得关注的现象：

|指标|结果|
|---|---|
|每帧 markstream + Agent JS（含 Vue Patch）P50|1.52ms|
|每帧 UpdateLayoutTree P50|12.88ms|
|每帧 Layout P50|0.60ms|

这说明在报告所统计的活跃流式帧中，Vue 和 Markdown 相关 JS 更新相对较快，而浏览器样式更新耗时明显更高。

那么，我们可以用contain: layout style，css包含的作用是告诉浏览器**某个元素内部的部分影响可以限制在自身边界内**的机制。

例如：

```
.virtual-list-item {
  contain: layout style;
}
```

它包含两个不同的隔离能力。

 `contain: layout` 表示该元素内部的布局可以被限制在这个包含上下文中。

例如：

```
VirtualList
├── Message 1
│   └── Markdown
├── Message 2
│   └── Markdown
└── Message 3
    └── Markdown（正在流式更新）
```

没有布局包含时，某条消息内部的布局变化可能影响外部布局计算，例如列表后续项目的位置，添加布局包含后，浏览器可以更明确地将内部布局影响限制在消息容器内。

>`contain: layout` 不是让浏览器完全不检查其他消息的 CSS，也不保证 UpdateLayoutTree 只处理当前消息。它主要提供布局隔离边界，而不是完整的样式计算隔离。

 `contain: style`它限制某些 CSS 特性的影响范围，例如 CSS Counter 和 Quotes 等。


报告里指出了某些 `updateOverflowState()` 调用可能直接消耗掉超过一帧的时间预算。不过，报告里的 358.8ms 是 Forced Reflow 相关事件的累计耗时，不代表这些耗时全部可以简单相加后视为独立损失。它们可能与其他 Trace 事件存在嵌套或重叠。

然后是GC和 JS Heap的问题。

```
GC：264 次
累计耗时：1,676.7ms

JS Heap：
132MB → 152.4MB
```

js heap 是js的管理的堆内存；gc是垃圾回收，负责回收不再被引用的对象。v8管理内存是新生代和老生代模型，不细讲，可以后面了解：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798309541631-p19ukty0.webp)

报告里有一个值得注意的细节：

```
MinorGC：146.17ms
MinorGC：75.40ms
```

这两个事件造成了明显停顿。

它们可能与短生命周期对象大量分配有关，但不能仅凭这两个事件断言是 `markstream-vue` 导致的。

其次，我们可以对代码块和历史消息用 **content-visibility**，例如 Shiki 高亮后的代码块可能有这样的 DOM：

```html
<pre class="shiki">
  <code>
    <span class="line">
      <span class="keyword">const</span>
      <span class="variable">message</span>
      ...
    </span>
  </code>
</pre>
```

一段较长的代码可能包含成百上千个 `span`。如果它位于视口之外，浏览器没有必要一直为它执行完整的渲染工作。

可以尝试：

```css
.markdown-code-block,
.history-message {
  content-visibility: auto;
  contain-intrinsic-size: auto 120px;
}
```

 **这里有两个需要特别注意的地方**。

`content-visibility: auto` 是针对屏幕外内容来跳过部分渲染工作，例如：

```
当前视口
┌─────────────────────┐
│ 当前消息             │ ← 正常渲染
│                     │
│ 历史消息             │ ← 正常渲染
└─────────────────────┘

视口之外
┌─────────────────────┐
│ 很长的 Shiki 代码块  │ ← 可以跳过部分渲染工作
│ 数千个 span          │
└─────────────────────┘
```

如果代码块正在视口内显示，即使它包含几千个 `span`，浏览器通常仍需要正常处理它。不能期待 `content-visibility: auto` 将当前正在显示的代码块内部全部跳过。

`contain-intrinsic-size: auto 120px` **中的 120px 是占位尺寸，不是代码块的实际高度。**

对于高度差异很大的 Markdown 内容，统一使用 120px，可能导致屏幕外内容进入视口时出现滚动位置变化或布局跳动。



