<h1 align="center"><a href="https://github.com/infiniflow/ragflow">🔎 RAGFlow</a></h1>

<p align="center">面向文档检索与问答的开源 RAG 引擎，也支持 Agent 工作流。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/infiniflow/ragflow/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> 这两次改动都发生在 Agent 输出端：推理和答案各走各的，多个输出也不用让模型重复干活。

## 🛠 已合并的改动

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **推理混进答案，客户端分不清该显示什么**<br>OpenAI 兼容接口原来会把推理和答案写进同一个字段。现在流式和非流式响应都用 `reasoning_content` 放推理、`content` 放答案，结构化输出里的字面文本不被误改。 | [#23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣&nbsp;Merged |
| **两个终点要结果，同一个 Agent 却跑了两遍**<br>两个并行消息读取同一个待执行 Agent 时，模型和工具可能都被重复调用。现在只执行一次，每个消息都能渲染自己的完整输出；只有一个终点时仍按原方式逐步流式返回。 | [#23717](https://github.com/infiniflow/ragflow/pull/23717) | 🟣&nbsp;Merged |
