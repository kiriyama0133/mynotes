---
date: 2026-12-21
tags:
  - ai
  - agent
  - llm
  - tools
  - architecture
---
Anthropic 的 **《Building effective agents》** 发布于 2024 年 12 月 19 日，作者分享了他们与大量团队构建 Agent 的经验。它最重要的观点并不是教你如何搭建一个复杂的 Agent 框架，而是让你不用为了**Agent 而 Agent。先选择最简单有效的架构，只有当简单方案无法满足任务需求时，才逐步增加自主性和复杂度。**

文章url：https://www.anthropic.com/research/building-effective-agents

文章分为六个部分，什么是agent；什么时候应该用agent；agent的基础构件；五种常见的workflow的设计模式；自助agent的执行循环；工具设计、透明度和系统可靠性。

workflow是LLM 和 工具按照预先编写好的代码和路径进行编排。Agent是让LLM可以动态决定下一步做什么，以及使用哪些工具，并在执行过程中控制自己流程，两者的区别不是有没有工具调用，而是谁决定执行路径。

例如，我们要实现一个代码分析功能：

```
用户提交代码
|
v
代码分析 LLM
|
v
静态检查工具
|
v
结果汇总 LLM
|
v
返回报告
```

这条执行路径是程序预先定义的，即使 LLM 在分析过程中发现了其他问题，它也不能随意改变整个流程，除非你事先编写了对应的分支。

## Agent的架构

Workflow模式一般是有5种的：

- Prompt Chaining
    
- Routing
    
- Parallelization
    
- Orchestrator-Workers
    
- Evaluator-Optimizer

设计agent的时候不是只能用其中一个，而这些实际是一个可组合的编排原语。还是想一下刚才的代码审查Agent。

用户提出：

>检查项目中的安全问题、性能问题和代码质量问题，并修复发现的问题。

我们可以把五种模式组合起来。

我们先Routing，判断任务的类型，Router来负责判断确定需要哪些审查流程。比如说：

```
用户请求
   |
   v
Router
   |
   +-- 安全审查
   |
   +-- 性能审查
   |
   +-- 代码质量审查
```

然后再Parallelization，不同的审查任务之间具有一定的独立性，可以同时执行：

```
Security Worker
|
Performance Worker
|
Quality Worker
|
v
Result Merge
```

>**注意：这三个 Worker 的任务是预先定义的，因此属于并行化，而不是 Orchestrator-Workers。

**Evaluator-Optimizer** 负责验证修复结果，发现问题后，Agent 修改代码：

```
发现问题
|
v
生成修改方案
|
v
修改代码
|
v
运行测试
|
+-- 失败 -> 重新分析
|
+-- 成功 -> 进入下一阶段
```

最终由**Orchestrator 管理整体任务**，如果审查过程里发现某个问题涉及多个文件，他可以动态拆分任务：

```
Orchestrator
|
+-- 分析依赖关系
|
+-- 分配文件修改任务
|
+-- 收集 Worker 结果
|
+-- 检查是否需要继续修改
|
+-- 汇总报告
```

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797918346796-yvl5luqc.webp)

文章里重点指出：不要为了使用某种模式而设计架构，应该根据任务的结构组合合适的模式，这些模式**不是固定规范**，应该**根据实际任务组合**，并通过评估来**验证复杂度**是否真的带来了收益。

评估方法可以用指标来确认：

|评估维度|量化指标|想回答的问题|
|---|---|---|
|任务效果|Task Success Rate|能否完成用户任务？|
|输出质量|Accuracy / Quality Score|完成结果是否正确？|
|稳定性|Success Rate Variance|多次运行是否稳定？|
|执行效率|Latency / P50 / P95|完成任务需要多久？|
|资源成本|Token / API Cost|完成任务花费多少？|
|工具效率|Tool Calls / Retry Count|是否频繁调用工具、反复重试？|
|安全性|Invalid Action Rate|是否执行了不允许的操作？|
例如：

|指标|A：简单 Agent|B：复杂 Agent|
|---|---|---|
|任务成功率|70%|85%|
|平均耗时|8 秒|15 秒|
|平均 Token|4,000|9,000|
|工具调用次数|3 次|7 次|

B 的成功率提高了 15 个百分点，但代价是耗时接近翻倍、Token 成本也明显增加。

这时我们不能简单地说 B 更好，而应该问：

**多花费的资源，是否换来了足够有价值的成功率提升？**

### SWE-Agent/bench

SWE-bench 是一个评估基准，用于测试AI能否解决真实的软件工程问题；SWE-agent 是一个具体的 AI 编程 Agent 系统，用于操作代码仓库、执行命令、尝试修改文件并解决issue。

SWE 是 Software Engineering 的缩写。

SWE-bench 的核心思路是：不再让模型简单地写一段代码，而是给它一个真实的 GitHub 项目和一个真实存在过的 Issue，让它自己解决问题。

这就比普通代码生成复杂得多：Agent 不仅要生成代码，还要理解一个已有的代码库，并通过执行环境验证自己的修改。原始 SWE-bench 包含 2,294 个来自 12 个 Python 开源仓库的真实软件工程问题。

这里有一个很有意思的设计：SWE-bench 使用两类测试。

|测试类型|含义|验证目标|
|---|---|---|
|FAIL_TO_PASS|修改前失败，正确修复后应该通过|是否真正修复了问题|
|PASS_TO_PASS|修改前后都应该通过|是否破坏了原有功能|
假设项目原本有 100 个测试：

- 其中 5 个测试因为 Issue 而失败。
    
- 另外 95 个测试原本正常。

Agent 修改代码后：

- 5 个问题测试全部通过。
    
- 95 个原有测试仍然通过。

这时才能认为修复成功，如果只让 Agent 把那 5 个测试修好，却破坏了其他 20 个测试，就不能算成功。


### Coding Agent

文章附录里介绍了两个典型的应用，分别是：

- Customer Support
- Coding Agents

Coding Agent很适合Agent，而不是一个简单的 Prompt Chaining Workflow，因为代码开发任务里具有几个特殊的性质：

任务路径难以提前确定，比如说：修复项目中的用户登录问题，一开始Agent是不知道登录逻辑在哪个文件；是否涉及数据库；是否涉及JWT；是否存在多个认证中间件；是否要修改前端；是否需要修改数据库的结构。

如果采用了固定的Workflow：

```
读取 UserController
|
检查 LoginService
|
修改 LoginService
|
运行测试
```

这条路径可能不适用真实的项目，而Agent可以根据每次工具的调用的反馈来决定下一步应该做什么。

其二，代码任务是有真实反馈的，这是Coding Agent的真实的优势，如dotnet build返回的编译器的错误，Agent去分析错误再次修改再重新编译，这个叫做Ground Truth。编译器不会因为模型觉得代码正确就告诉他编译成功，这些任务全都有相对客观的完成标准：

|验证方式|可以验证什么|
|---|---|
|`dotnet build`|是否能够编译|
|`dotnet test`|测试是否通过|
|静态分析|是否存在已知代码问题|
|Git Diff|实际修改了哪些内容|
|人工 Review|是否满足业务需求|
模型生成了正确的解释，不等于任务真正完成，客观的完成指标才是任务完成的证据，因此，Agent 的完成状态最好由程序根据可验证的条件判断，而不是完全由模型自己宣告。

### ACI 工具接口

ACI的全称叫做Agent Computer Interface，这一部分值得深入学习，Anthropic 提出了一个观点：

> 工具定义和工具规范，应该得到与整体 Prompt 同样认真程度的设计。

这句话非常值得记住。

一个不够好的工具可能设计如下，假设我们给Agent提供文件修改能力：

```cs
[Description("修改文件")]
public async Task<string> EditFile(
    string path,
    string content)
{
    // ...
}
```

人类程序员可能觉得很清楚，但是模型就会需要遇到非常多问题：

- `path` 是绝对路径还是相对路径？
- `content` 是完整文件还是增量内容？
- 文件不存在时是创建还是报错？
- 是否允许覆盖？
- 是否需要保留原始编码？

所以模型可能会产生不符合预期的调用。

那么就需要把工具设计成降低歧义的接口样子：

```cs
[Description("""
根据绝对路径写入 UTF-8 文本文件。

规则：
1. path 必须是绝对路径。
2. 默认只允许写入工作目录内的文件。
3. 如果文件存在，则覆盖其内容。
4. 如果文件不存在，则创建文件。
5. 失败时返回明确的错误信息。
""")]
public async Task<WriteFileResult> WriteFile(
    string absolutePath,
    string content)
{
    // ...
}
```

现在工具的语义就明确了很多。

当然，Description 不能代替实际权限检查。工作目录限制必须由程序执行时强制验证，而不能只依赖模型遵守说明。

### **Poka-yoke** 

文章举了一个非常经典的例子：Anthropic 在构建 SWE-bench Agent 时，发现模型使用相对路径容易出错。

原因是： Agent 执行过程中可能切换工作目录。于是 Anthropic 修改了工具接口，要求始终传递绝对路径。

```
read_file("/project/src/Program.cs")
```

这样就减少了由工作目录变化导致的错误。

这就是 Poka-yoke：

**通过改变系统设计，让错误更难发生，而不是仅仅告诉模型不要犯错。**

### ACI 的四个维度

我建议把工具接口设计理解成四个部分。

**1. Semantic Clarity：语义清晰**

工具名称、描述和参数必须让模型理解用途。

例如 `read_file` 和 `search_file_content` 应该有明确区别。

**2. Input Constraints：输入约束**

限制参数的格式、取值范围和使用条件。

例如绝对路径、枚举值、必填参数、最大内容长度。

**3. Error Feedback：错误反馈**

返回模型能够理解并据此采取行动的错误信息。

例如文件不存在、权限不足、参数格式错误。

**4. Poka-yoke：防错设计**

尽可能让非法操作无法发生。

例如路径沙箱、操作权限、并发冲突检测、写入前校验。

尤其是 Error Feedback，看看下面两种错误：

不够好的返回：

```json
{
  "success": false,
  "error": "Error"
}
```

更有用的返回：

```json
{
  "success": false,
  "error_code": "file_not_found",
  "message": "指定文件不存在。",
  "path": "/project/src/UserService.cs",
  "suggestion": "请先使用 list_files 确认文件路径。"
}
```

第二种返回不仅告诉模型操作失败，还给出了错误类型和下一步可能采取的行动，不过要注意：错误信息中的 `suggestion` 是辅助信息，不应该成为绕过权限控制的指令。

### Customer Support

传统的客服机器人一般是用户提问之后来识别用户的意图，然后匹配FAQ，再返回答案，但真实客服业务远不止回答问题。

例如用户说：

> 我的订单已经超过预计送达时间了，我想申请退款。

Agent 可能需要：

1. 查询用户身份。
2. 查询订单信息。
3. 检查物流状态。
4. 判断是否符合退款条件。
5. 请求用户确认退款。
6. 调用退款工具。
7. 查询退款执行结果。
8. 告知用户最终处理状态。

这里涉及三个重要能力：

- 对话：理解用户的意图，必要时继续澄清。
- 行动：通过工具访问外部系统并执行操作。
- 验证：确认退款是否真正成功。

Anthropic 认为客服是 Agent 的一个自然应用场景，因为它既有连续对话，又有外部数据和实际操作，**而且解决标准可以由业务定义**。

文章提到，一些公司采用按照成功解决问题收费的模式，这个意味着agent的价值不只是回答得好不好，而是能不能解决问题。


