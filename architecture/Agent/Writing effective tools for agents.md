---
date: 2026-12-22
tags:
  - ai
  - llm
  - agent
  - tools
  - architecture
---
文章发布于2025/09/11日，标题是_Writing effective tools for agents — with agents_。核心思想是：不要只靠工程师主观判断工具设计得好不好，而是让 Agent 使用工具完成真实任务，再根据执行轨迹、成功率、Token 消耗和错误记录持续迭代。

这是一套完整的工具方法论，而不是单纯的MCP工具编写教材。

文章建议先快速构建一个工具原型，让 Agent 真正使用它。

整体流程是：

1. **构建工具原型**
    
    先实现最小可用的工具，不需要一开始就设计完整的工具体系。
    
2. **连接 Agent**
    
    可以通过本地 MCP Server、Claude Desktop Extension，或者直接通过模型 API 提供工具。
    
3. **亲自测试**
    
    让 Agent 执行真实任务，观察它是否理解工具、是否选错工具、是否传错参数。
    
4. **建立 Evaluation**
    
    把真实任务转化为可重复执行的评测用例。
    
5. **分析执行轨迹并改进**
    
    根据工具调用、响应、错误、Token 消耗等数据修改工具。
    
6. **重新评测**
    
    确认修改是否真正改善了结果，而不是只让工具看起来更漂亮。

不要先花大量时间设计一个自认为完美的工具接口，然后才让 Agent 使用，因为很多工具设计问题，只有在模型真正调用时才会暴露出来，原型的价值，就是尽早让真实使用行为暴露设计缺陷。


每个任务都必须有Verfier，因为有了任务之后还需要如何判断结果正确，所以A / 建议每个Prompt都应该对应一个可验证的结果或者Outcome，比如说：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797921881681-jq158g9q.webp)

有两种常见的验证方式，一个是程序化验证，适合可以明确表达为条件的任务：

```cs
bool VerifyMeeting(MeetingResult result)
{
    return result.Participants.Contains("Jane")
        && result.RoomReserved
        && result.NotesAttached;
}
```

另一个方式是LLM-as-a-Judge，让另一个模型根据任务目标、执行结果和评分标准来判断回答质量，适合开放式的研究、总结、分析等任务。

LLM Judge 本身也会产生判断偏差。因此如果业务结果可以通过数据库状态、文件内容或测试结果直接验证，应该优先使用程序化验证。

我们不应该过渡规定Agent必须调用哪些工具，假设任务是：

> 找到客户 Jane 最近的订单，并分析是否存在异常。

你可能预先规定：

```
必须调用：
1. SearchUser
2. GetOrders
3. GetPayments
4. AnalyzePayments
```

但实际上 Agent 可能调用一个聚合工具： GetCustomerContext，来直接获得用户、订单和支付信息。

这两结果应该都是允许的，所以 Anthropic 建议：

- 可以记录预期工具调用，用来研究模型是否理解工具用途。
- 但不要过度规定执行策略。
- 应该优先验证最终任务结果，而不是要求 Agent 严格复现某条调用路径。

这和软件测试中的一个思想很像：

**测试应该验证外部行为契约，而不是过度绑定内部实现细节。**

还有一点，不要只去记录成功率，我们还要记录完整的执行指标：

|指标|价值|
|---|---|
|Task Accuracy|最终任务是否成功|
|Runtime|整体执行时间|
|Tool Latency|每次工具调用的耗时|
|Tool Calls|总工具调用次数|
|Token Consumption|总 Token 消耗|
|Tool Errors|工具调用错误数量|
这些数据组合起来，才能分析 Agent 的实际问题。

Anthropic 不仅建议记录工具调用，还建议仔细分析 Agent 的原始执行 Transcript。

为什么？

因为模型的文字解释不一定完整反映它真正的行为。

例如模型可能说：

> 我已经搜索了相关客户记录。

但实际轨迹可能是：

```
SearchCustomers("Jane")
  ↓
返回 100 条记录
  ↓
模型只查看前 10 条
  ↓
GetCustomerDetails("Jane")
  ↓
参数错误
  ↓
重试
  ↓
最终选择了错误的用户
```

如果只看最终回答，你可能不知道问题发生在哪里，如果只看模型给出的文字总结，也可能漏掉它没有主动提及的错误。

因此应该同时分析三种信息：

**1. Reasoning / Feedback**

模型为什么选择某个工具？是否理解工具的用途？

**2. Tool Calls / Responses**

实际传入了什么参数？工具返回了什么？有没有重复调用？

**3. External Ground Truth**

最终数据库、文件、业务系统的状态是否符合任务要求？


