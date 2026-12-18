# [RAGFlow](https://github.com/infiniflow/ragflow)

面向文档检索与问答的开源 RAG 引擎，也支持 Agent 工作流。

我的贡献集中在 Agent 输出：把推理与答案正确拆开，避免并行消息重复执行同一个 Agent。

[← 返回主页开源贡献](https://github.com/WangJinyangX#user-content--open-source-contributions) · [查看该项目里我提交的全部 PR](https://github.com/infiniflow/ragflow/pulls?q=is%3Apr%20author%3AWangJinyangX)

## 已合并的贡献

| 贡献内容 | PR | 状态 |
| --- | --- | --- |
| **分离推理与最终答案**：修复 OpenAI 兼容接口把推理混进答案的问题。流式和非流式响应分别用 `reasoning_content` 和 `content` 返回推理与答案，同时保留结构化输出中的字面文本。 | [#23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣 Merged |
| **并行消息只执行一次 Agent**：多个终点消息读取同一 Agent 时，共享同一次执行的结果，避免重复调用模型和工具。每条消息仍输出完整模板；只有一个终点时保留原有的逐步流式输出。 | [#23717](https://github.com/infiniflow/ragflow/pull/23717) | 🟣 Merged |
