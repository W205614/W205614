<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🔎 [**RAGFlow**](https://github.com/infiniflow/ragflow)

RAGFlow 的开源引擎把文档解析、全文与向量检索、带原文引用的问答串成一条流程。可以拿它把 PDF 等资料做成可查原文的知识库，也可以用 Agent 工作流把检索、模型和外部工具接到一起。

## 🛠 代表案例 · 两个终点要结果，同一个 Agent 却跑了两遍

[问题 Issue #23705](https://github.com/infiniflow/ragflow/issues/23705) · [修复 PR #23717](https://github.com/infiniflow/ragflow/pull/23717) · 🟣&nbsp;Merged

一个工作流接了两个并行输出：一个拿答案，另一个拿推理。它们读的是同一个 Agent，但各自打开结果时都可能启动一次执行，连模型和工具也跟着跑两遍。

我把共享范围限定在同一次工作流执行里，让两个输出共用一次 Agent 执行，再各自渲染完整消息。并行输出等结果齐了再显示；只有一个终点时，逐步流式输出照旧。

**验证时看请求次数。** 在本地 HTTP 模型替身上，两种并行模板修复前都发出 2 次请求，修复后都只发 1 次。回归也覆盖了多个读取方共用一次失败的情况。

## 其他已合并的改动

| 改动 | PR | 状态 |
| --- | :---: | :---: |
| **推理不再混进答案**：流式和非流式响应都分开返回 `reasoning_content` 和 `content`，保留结构化输出的字面文本。 | [#23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣&nbsp;Merged |

想看表格之外的记录？[查看我在本项目提交的全部 PR](https://github.com/infiniflow/ragflow/pulls?q=is%3Apr%20author%3AWangJinyangX)，也包括尚未合并的改动。
