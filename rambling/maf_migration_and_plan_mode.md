# Microsoft Agent Framework (MAF) 迁移与 Plan 模式架构设计

> [!NOTE]
> 本文档针对当前 `Maf.Chat`、`Maf.Agent`、`Maf.Design` 三个 C# N-API 原生模块的真实现状进行剖析，并给出**保留现有手写循环代码（用于底层原理对照学习）**的同时，平滑引入真正的 **Microsoft Agent Framework (`Microsoft.Agents.AI` + `Microsoft.Agents.AI.Workflows`)** 以落地 **Plan 模式**与 **Human-in-the-Loop 审批**的完整方案。

---

## 1. 现状诊断：为什么当前代码还不是真正的 MAF？

检查 [Maf.Agent.csproj](file:///E:/AgentWebApplication/apps/remote-Agent/native/Maf.Agent.csproj)、[Maf.Chat.csproj](file:///E:/AgentWebApplication/apps/remote-Chat/native/Maf.Chat.csproj) 与 [Maf.Design.csproj](file:///E:/AgentWebApplication/apps/remote-Design/native/Maf.Design.csproj) 可以确认：

- **当前实际依赖**：仅使用了 `Microsoft.Extensions.AI.OpenAI`（即基础模型抽象层 `IChatClient`、`ChatMessage`、`AIFunction`）。
- **当前执行方式**：在 [AgentTurnRunner.cs](file:///E:/AgentWebApplication/apps/remote-Agent/native/Application/AgentTurnRunner.cs)、[ChatTurnRunner.cs](file:///E:/AgentWebApplication/apps/remote-Chat/native/Application/ChatTurnRunner.cs)、[DesignTurnRunner.cs](file:///E:/AgentWebApplication/apps/remote-Design/native/Application/DesignTurnRunner.cs) 中手写了 `for (var round = 0; round < maxRounds; round++)` 循环，手动处理：
  1. `TextReasoningContent`（思维链提取与 `RequiresReasoningEcho` 回传）
  2. `FunctionCallContent` 收集、客户端工具桥接（`ClientToolBroker`）与 `FunctionResultContent` 拼接
  3. 截图工具产生的合成多模态消息（`BuildSyntheticToolImageMessage`）
  4. 连续失败空转熔断（`MaxIdleRounds`）与上下文滑窗裁剪（`AgentContextWindow.Trim`）

这套手写实现非常直观地展示了 **Agent Loop 的最底层状态机原理**（非常适合保留作为学习样本），但一旦要继续演进 **Plan 模式（规划 → 用户确认/修改计划 → 分步执行 → 校验自愈）**、**高危命令人工审批（HITL）**、**子 Agent 委派** 与 **断点恢复（Checkpointing）**，继续往单个 `for` 循环里堆状态分支会迅速变得难以维护。

---

## 2. 真正的 Microsoft Agent Framework 核心组件映射

**Microsoft Agent Framework (.NET)** 构建在 `Microsoft.Extensions.AI` (`IChatClient`) 之上，因此我们现有的 `AiClientProvider`（OpenAI 兼容网关 + 多模态适配）和 `SQLite` 存储完全无需推倒重写，可以直接向上对接：

| 现有手写组件（保留在 `Classic/`） | Microsoft Agent Framework 对应原语 | 迁移后职责与收益 |
| :--- | :--- | :--- |
| `AgentTurnRunner` 手写 `for` 循环 | `Microsoft.Agents.AI.ChatClientAgent` (`AIAgent`) | 封装 `IChatClient`，内置多轮工具调用编排、流式 `RunStreamingAsync` 与中间件管线 |
| `PrepareTurnAsync` 手动拼接历史文本 | `ChatHistoryProvider` + `AgentThread` | 将 SQLite `conversation_items` 封装为 `SqliteChatHistoryProvider`，原生管理多模态历史与滑窗 |
| 前端把 `@文件` / `@图层` / `SKILL.md` 硬拼进用户 Prompt | `AIContextProvider` | 每轮动态注入工作区 CWD、引用文件/图层、按需 Skill 到系统上下文，**不再污染数据库里的用户原始提问** |
| `IClientToolBroker` 手动 `InvokeToolAsync` | `AIFunctionFactory.Create` + Agent Middleware | 将前端跨 N-API 工具包装为标准 `AIFunction`；通过调用拦截层向前端 `Channel<ChatStreamEvent>` 推送 `tool_call` / `tool_result` |
| 无原生暂停能力（命令/写文件直接跑） | `ApprovalRequiredAIFunction` / `FunctionApprovalRequestContent` | 原生支持 Human-in-the-Loop：执行终端命令或落盘计划前挂起回合，等待前端用户点击“批准/拒绝”后无损续跑 |
| 单一自由对话模式 | `Microsoft.Agents.AI.Workflows` (`WorkflowBuilder`) | 基于有向图编排 `PlannerAgent → ApprovalGate → ExecutorAgent → VerifierAgent`，支持状态检查点（Checkpoint） |

---

## 3. 双引擎并存架构（保留现有代码用于原理学习）

为了既不破坏现有功能，又把当前清晰的底层手写实现完整保留作对照学习，建议在 `native/Application/` 下抽出一层极薄的 `ITurnExecutionEngine` 接口，采用**双引擎并存**目录结构：

```text
apps/remote-Agent/native/
├── Application/
│   ├── Abstractions/
│   │   └── ITurnExecutionEngine.cs        # 统一输出 IAsyncEnumerable<ChatStreamEvent>
│   ├── Classic/                           # 【完整保留：底层原理学习参考】
│   │   ├── ClassicAgentTurnRunner.cs      # 现有的手写 IChatClient 多轮循环 + 熔断 + 滑窗
│   │   └── AgentContextWindow.cs          # 手写按轮次分组 Token 估算与裁剪算法
│   └── MafFramework/                      # 【新增：真正的 Microsoft Agent Framework 引擎】
│       ├── MafAgentTurnRunner.cs          # 基于 ChatClientAgent.RunStreamingAsync 的执行引擎
│       ├── SqliteChatHistoryProvider.cs   # 对接现有 stores/agent_sessions.db 的历史提供器
│       ├── WorkspaceContextProvider.cs    # AIContextProvider：动态注入 CWD / @文件 / @画布
│       ├── ClientBrokerAIFunction.cs      # 将 N-API ClientToolBroker 适配为标准 AIFunction
│       └── Workflows/
│           └── PlanExecuteWorkflow.cs     # 基于 WorkflowBuilder 的 Plan 模式有向图工作流
```

```mermaid
flowchart LR
    UI["Vue 微应用 (Chat / Agent / Design)"] -->|"N-API: Chat.start (mode)"| Router["TurnEngineRouter"]
    Router -->|"mode = classic (教学/对照)"| Classic["ClassicTurnRunner (手写 IChatClient 循环)"]
    Router -->|"mode = agent (标准 MAF)"| MafAgent["ChatClientAgent (Microsoft.Agents.AI)"]
    Router -->|"mode = plan (规划工作流)"| MafWorkflow["PlanExecuteWorkflow (Microsoft.Agents.AI.Workflows)"]

    Classic --> Client["IChatClient (AiClientProvider)"]
    MafAgent --> Client
    MafWorkflow --> MafAgent
    MafAgent --> History["SqliteChatHistoryProvider"]
    MafAgent --> Context["AIContextProvider (@引用 / Skill)"]
    MafAgent --> Broker["ClientToolBroker (跨 IPC 前端工具)"]
```

> [!TIP]
> 这种并存结构让你随时可以在同一个项目里对比：**“框架帮我们做的 `ChatClientAgent` + `AIContextProvider` + `WorkflowBuilder`，底层展开后到底对应 `ClassicAgentTurnRunner` 里的哪几行代码”**，教学与工程演进两不误。

---

## 4. 基于 `Microsoft.Agents.AI.Workflows` 实现 Plan 模式的设计

在 `Maf.Agent` 与 `Maf.Design` 中引入 `Microsoft.Agents.AI.Workflows` 后，**Plan 模式**不再是靠提示词“求模型先别改文件”，而是**物理隔离工具权限的多阶段状态图**：

```mermaid
sequenceDiagram
    participant U as 用户 (Vue 前端)
    participant W as PlanExecuteWorkflow (C# MAF)
    participant P as PlannerAgent (仅只读工具)
    participant E as ExecutorAgent (完整读写工具)
    participant V as VerifierAgent (审计/截图工具)

    U->>W: Chat.start (mode: "plan", prompt)
    W->>P: 阶段 1：探索代码/画布（仅暴露 read/search/get_nodes）
    P-->>W: 输出结构化 ExecutionPlan (JSON: steps[], files[], risks[])
    W-->>U: 推送事件 plan_proposed (展示可编辑步骤卡片)
    Note over W,U: Workflow 在 RequestPort 挂起并保存 Checkpoint
    U->>W: Chat.submitPlanDecision (approved / modifiedPlan / rejected)
    loop 按批准的 Plan 逐步执行
        W-->>U: plan_step_started (stepIndex)
        W->>E: 执行当前步骤（开放 write/edit/shell/pencil_update）
        E-->>W: 步骤产物摘要
        W-->>U: plan_step_completed (stepIndex)
    end
    W->>V: 阶段 3：验证（typecheck / pencil_audit_layout / 视觉截图）
    alt 发现错误且未超自愈上限
        V->>E: 回流修正指定步骤
    else 验证通过
        W-->>U: turn_finished + 变更汇总
    end
```

### Plan 模式的三个关键技术点

1. **工具集的物理读写隔离**：
   - 前端在 `registerClientTools` 时为每个工具附带 `readonly: boolean` 标签（如 `read_file`、`list_dir`、`pencil_get_design_bundle` 为 `readonly: true`；`write_file`、`run_command`、`pencil_create_node` 为 `readonly: false`）。
   - `PlannerAgent` 实例在构造 `ChatClientAgentOptions` 时**只挂载只读工具**，从根源杜绝“规划阶段偷偷改代码/画布”。
2. **结构化计划输出与 N-API 挂起恢复**：
   - `PlannerAgent` 使用 `ChatResponseFormat.ForJsonSchema<ExecutionPlan>()` 输出严格类型的步骤清单。
   - 新增流事件：`plan_proposed`、`plan_step_started`、`plan_step_completed`、`approval_requested`，以及 N-API 方法 `Chat.submitPlanDecision`（复用现有 `ClientToolBroker` 相同的 `TaskCompletionSource` 异步挂起机制，无需轮询阻塞线程）。
3. **多模态截图在 MAF 中的优雅注入**：
   - 在 `Microsoft.Agents.AI` 中，工具返回 `AgentImage[]` 时，可通过自定义 `DelegatingChatClient`（位于 `ChatClientAgent` 内层）检测工具结果中的附件，自动注入带 `DataContent(bytes, mediaType)` 的观测消息，同时保留我们刚实现的**上游 400 自动纯文本降级**逻辑。

---

## 5. 推荐的分阶段落地路线

1. **Phase 1 — 抽离 `Classic/` 并引入 `Microsoft.Agents.AI` 包**：
   - 将现有 `ChatTurnRunner` / `AgentTurnRunner` / `DesignTurnRunner` 归档至 `Application/Classic/`，抽离 `ITurnExecutionEngine`。
   - 在三个 `.csproj` 中引入 `Microsoft.Agents.AI` 与 `Microsoft.Agents.AI.Workflows`，验证 `dotnet publish` 与 `node-api-dotnet` 程序集预加载（`RuntimeHost.PreloadManagedAssemblies`）完全兼容。
2. **Phase 2 — 实现 `ChatClientAgent` + `SqliteChatHistoryProvider` + `AIContextProvider`**：
   - 先在 `Maf.Chat` 与 `Maf.Agent` 跑通标准 `agent` 模式下的 `ChatClientAgent.RunStreamingAsync`，确保前端现有的 `ChatStreamEvent` 协议零破坏无缝切换，且支持在设置或开发开关中一键切回 `Classic` 引擎对比学习。
3. **Phase 3 — 落地 `PlanExecuteWorkflow` 与前端 Plan 交互卡片**：
   - 在 `Maf.Agent`（以及 `Maf.Design` 复杂画布重构场景）上线 `Chat / Agent / Plan` 模式切换器、计划预览审批卡片与步骤进度追踪条。
4. **Phase 4 — 接入 `FunctionApprovalRequestContent` 高危动作审批**：
   - 对终端命令执行（`run_command`）、批量删除文件/画布节点启用原生 HITL 审批拦截。

---

## 6. 待你确认的架构决策

> [!IMPORTANT]
> 在我们动手编写 MAF 迁移代码前，可以确认以下两个偏好：
> 1. **三个模块是否统一引入 MAF，还是按复杂度分层？**
>    - 方案 A（推荐）：`Maf.Agent` 与 `Maf.Design` 完整引入 `Microsoft.Agents.AI` + `Microsoft.Agents.AI.Workflows`（它们都需要多工具编排与 Plan 模式）；`Maf.Chat` 接入轻量的 `ChatClientAgent`（统一 `ChatHistoryProvider`），三者都保留 `Classic/` 目录供原理对照学习。
>    - 方案 B：仅在 `Maf.Agent` 引入 MAF 与 Plan 模式，`Maf.Chat` 保持纯手写 `Classic` 极简实现作为最纯粹的入门对照。
> 2. **前端模式切换入口**：你希望在 `Agent`（及 `OpenPencil`）聊天输入框左下角直接增加一个 **`Agent / Plan`（以及可选的 `Classic` 学习引擎开关）胶囊切换器**吗？
