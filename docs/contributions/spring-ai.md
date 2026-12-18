<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🍃 [**Spring AI**](https://github.com/spring-projects/spring-ai)

Spring 生态的 AI 应用框架，把模型、工具、向量存储和 RAG 接进 Java 应用。这组 PR 主要涉及会话记忆、文档读取和检索。

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **让工具搜索错误留在模型循环里**：保留超限错误和原调用 ID，不把错误文本误解析成工具名列表，让模型能处理失败结果。 | [Issue #7639](https://github.com/spring-projects/spring-ai/issues/7639) · [PR #7645](https://github.com/spring-projects/spring-ai/pull/7645) | 🟢&nbsp;Open |
| **会话记忆中的工具调用和结果成对重放**：历史过滤掉助手消息时，只补回与当前工具结果相关的待处理调用，不恢复更早的被过滤消息。 | [Issue #7637](https://github.com/spring-projects/spring-ai/issues/7637) · [PR #7644](https://github.com/spring-projects/spring-ai/pull/7644) | 🟢&nbsp;Open |
| **重放已增强的用户文本**：让下一轮发给模型的历史保留先前检索补充的文本，避免 OpenAI Responses 的推理上下文前缀变化；会话日志仍保存原始提问。 | [相关 Issue #7503](https://github.com/spring-projects/spring-ai/issues/7503) · [PR #7565](https://github.com/spring-projects/spring-ai/pull/7565) | 🟢&nbsp;Open |
| **保留 Markdown 缩进代码块**：缩进代码和围栏代码走同一套读取逻辑，测试覆盖启用和关闭代码块提取的行为。 | [PR #7522](https://github.com/spring-projects/spring-ai/pull/7522) | 🟢&nbsp;Open |
| **给空 Prompt 补上首条用户消息**：修复增强文本被空消息列表静默丢弃的问题，保留原有聊天选项。 | [PR #7521](https://github.com/spring-projects/spring-ai/pull/7521) | 🟢&nbsp;Open |
| **去重后再检索**：相同的 `Query` 只调度一次；文本相同但上下文不同的查询仍独立检索。 | [相关 Issue #5124](https://github.com/spring-projects/spring-ai/issues/5124) · [PR #7520](https://github.com/spring-projects/spring-ai/pull/7520) | 🟢&nbsp;Open |
