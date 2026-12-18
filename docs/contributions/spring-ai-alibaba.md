<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🌱 Spring AI Alibaba

[上游仓库](https://github.com/alibaba/spring-ai-alibaba)

当 Java Agent 不再是「问一次、答一次」，而要反复调用工具、按结果决定下一步，还要等人工确认，就需要管理整个执行过程。Spring AI Alibaba 把这件事分成两层：Agent Framework 管模型、工具和上下文如何协作；底层 Graph 则把流程写成带状态的节点和分支，保存检查点，让长任务能暂停、恢复。

**我的贡献**集中在 Agent 的执行边界：模型重试要计入预算，工具超限后仍能从检查点恢复，同一会话的并发运行不能互相覆盖。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **模型重试计入预算**：限额为 1 时，连续的 503 曾触发 3 次请求。修复后按实际发出的请求扣减，失败也保留会话用量；回归中首轮只发 1 次，下一轮不再发请求。 | [Issue #5214](https://github.com/alibaba/spring-ai-alibaba/issues/5214) · [PR #5219](https://github.com/alibaba/spring-ai-alibaba/pull/5219) | 🟣&nbsp;Merged |
| **工具超限后仍能恢复对话**：抛出限额错误前，先保存与工具调用对应的拒绝结果；从检查点恢复时不重复执行已拒绝的工具。 | [Issue #5215](https://github.com/alibaba/spring-ai-alibaba/issues/5215) · [PR #5218](https://github.com/alibaba/spring-ai-alibaba/pull/5218) | 🟣&nbsp;Merged |
| **自循环节点按轮暂停**：每轮执行 `interruptAfter`，恢复时从检查点记录的状态和位置继续。 | [Issue #5216](https://github.com/alibaba/spring-ai-alibaba/issues/5216) · [PR #5217](https://github.com/alibaba/spring-ai-alibaba/pull/5217) | 🟣&nbsp;Merged |
| **结构化输出重试共用预算**：校正输出、策略回退和上下文压缩后的重试共用调用上限；失败后不重置会话用量。 | [Issue #5209](https://github.com/alibaba/spring-ai-alibaba/issues/5209) · [PR #5210](https://github.com/alibaba/spring-ai-alibaba/pull/5210) | 🟣&nbsp;Merged |
| **阻止同一会话的并发覆盖**：拒绝同一 `VersionedMemorySaver` 会话上重叠的运行，不影响不同会话并行。 | [Issue #4489](https://github.com/alibaba/spring-ai-alibaba/issues/4489) · [PR #5208](https://github.com/alibaba/spring-ai-alibaba/pull/5208) | 🟣&nbsp;Merged |
