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

判断的重点是能力归属问题，如果需要阅读数据库、拿到当前登录用户，写会话表，需要使用内部工具的话，MCP化会让我们多写一层协议，丢掉DI上下文， 要操作文件系统、浏览器、GitHub、Figma、别人的 SaaS → MCP。你已经有的东西不用重写，直接接现成服务。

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

