<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🔗 [**LangGraph**](https://github.com/langchain-ai/langgraph)

用于编排有状态的 Agent 工作流，支持持久化和流式输出。这里记录我在上游 Issue 中的复现与测试讨论；未提交上游 PR。

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **核对成对更新丢失流式消息**：发现最终状态有两条消息，但 `messages` 流只收到一条；在讨论里附上修复分支和同步、异步回归结果。 | [Issue #10203](https://github.com/langchain-ai/langgraph/issues/10203) · [我的回复](https://github.com/langchain-ai/langgraph/issues/10203#issuecomment-7775216455) | 🟢&nbsp;Open |
| **让 Windows 流式测试不再依赖时间戳**：建议用 `asyncio.Event` 验证输出时机，并核对测试能识别把输出攒到最后一次性发送的情况。 | [Issue #9966](https://github.com/langchain-ai/langgraph/issues/9966) · [我的回复](https://github.com/langchain-ai/langgraph/issues/9966#issuecomment-7760707571) | 🟢&nbsp;Open |
| **复现异步节点的自定义流事件问题**：在 CPython 3.10 和 3.11 对照显式 `StreamWriter` 参数的行为，并在上游讨论里报告复现和本地验证。 | [Issue #6447](https://github.com/langchain-ai/langgraph/issues/6447) · [我的回复](https://github.com/langchain-ai/langgraph/issues/6447#issuecomment-7311439611) | 🟢&nbsp;Open |
