<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🍃 Spring AI

[上游仓库](https://github.com/spring-projects/spring-ai)

在 Spring 应用里接入模型，不只是调用一次 API：每轮请求还可能要读会话历史、补检索结果、执行工具，再把结果交回模型。Spring AI 提供统一的模型和向量存储接口，并通过 `ChatClient` 的 Advisor 链把这些行为组合起来，让业务代码不用各自维护一套调用流程。

**我提交的改动**主要涉及这条请求链：工具结果与调用 ID 如何配对，检索增强后的文本如何在下一轮重放，以及文档读取和查询去重。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **让工具搜索错误留在模型循环里**：保留超限错误和原调用 ID，不把错误文本误解析成工具名列表，让模型能处理失败结果。 | [Issue #7639](https://github.com/spring-projects/spring-ai/issues/7639) · [PR #7645](https://github.com/spring-projects/spring-ai/pull/7645) | 🟢&nbsp;Open |
| **会话记忆中的工具调用和结果成对重放**：历史过滤掉助手消息时，只补回与当前工具结果相关的待处理调用，不恢复更早的被过滤消息。 | [Issue #7637](https://github.com/spring-projects/spring-ai/issues/7637) · [PR #7644](https://github.com/spring-projects/spring-ai/pull/7644) | 🟢&nbsp;Open |
| **重放已增强的用户文本**：让下一轮发给模型的历史保留先前检索补充的文本，避免 OpenAI Responses 的推理上下文前缀变化；会话日志仍保存原始提问。 | [相关 Issue #7503](https://github.com/spring-projects/spring-ai/issues/7503) · [PR #7565](https://github.com/spring-projects/spring-ai/pull/7565) | 🟢&nbsp;Open |
| **保留 Markdown 缩进代码块**：缩进代码和围栏代码走同一套读取逻辑，测试覆盖启用和关闭代码块提取的行为。 | [PR #7522](https://github.com/spring-projects/spring-ai/pull/7522) | 🟢&nbsp;Open |
| **给空 Prompt 补上首条用户消息**：修复增强文本被空消息列表静默丢弃的问题，保留原有聊天选项。 | [PR #7521](https://github.com/spring-projects/spring-ai/pull/7521) | 🟢&nbsp;Open |
| **去重后再检索**：相同的 `Query` 只调度一次；文本相同但上下文不同的查询仍独立检索。 | [相关 Issue #5124](https://github.com/spring-projects/spring-ai/issues/5124) · [PR #7520](https://github.com/spring-projects/spring-ai/pull/7520) | 🟢&nbsp;Open |
