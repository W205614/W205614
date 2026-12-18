<p align="center"><sub><strong>OPEN SOURCE CONTRIBUTIONS</strong></sub></p>

<h1 align="center"><a href="https://github.com/infiniflow/ragflow">RAGFlow</a></h1>

<p align="center">面向文档检索与问答的开源 RAG 引擎，也支持 Agent 工作流。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/infiniflow/ragflow/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> **贡献方向** · 响应协议 · 执行复用
>
> 在 OpenAI 兼容响应中分离推理与答案，让并行终点共享一次 Agent 执行。

## 已合并的贡献

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **分离推理与最终答案**<br>修复 OpenAI 兼容接口把推理混进答案的问题。流式和非流式响应分别用 `reasoning_content` 和 `content` 返回推理与答案，同时保留结构化输出中的字面文本。 | [#23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣&nbsp;Merged |
| **并行消息只执行一次 Agent**<br>多个终点消息读取同一 Agent 时，共享同一次执行的结果，避免重复调用模型和工具。每条消息仍输出完整模板；只有一个终点时保留原有的逐步流式输出。 | [#23717](https://github.com/infiniflow/ragflow/pull/23717) | 🟣&nbsp;Merged |
