<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🔎 RAGFlow

[上游仓库](https://github.com/infiniflow/ragflow)

把 PDF 里的一张表变成可追溯的回答，不只是把文字交给模型。RAGFlow 将文档解析、分块和索引接到全文与向量混合检索，再把召回内容的出处带回答案；读者可以点开引用核对原文。它也提供 Agent 工作流，把检索、模型和工具串进一项多步骤任务。

**我的贡献**主要涉及检索结果和 Agent 输出：同一个 Agent 被两个并行输出读取时只执行一次，推理与答案分开返回；另外提交了父分块分页和检索诊断方面的改动。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **推理与答案分开返回**：OpenAI 兼容接口分别用 `reasoning_content` 和 `content`，覆盖流式与非流式响应，并保留结构化输出原文。 | [相关 Issue #23740](https://github.com/infiniflow/ragflow/issues/23740) · [PR #23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣&nbsp;Merged |
| **多个并行输出只执行一次 Agent**：两个终点读取同一结果时，共用一次执行并各自渲染完整消息，单终点仍可流式输出。本地模型替身验证请求数从 2 次降到 1 次。 | [Issue #23705](https://github.com/infiniflow/ragflow/issues/23705) · [PR #23717](https://github.com/infiniflow/ragflow/pull/23717) | 🟣&nbsp;Merged |
| **修正 Loop 的判空条件**：`empty` 和 `not empty` 不再要求填写比较值；需要两个操作数的条件仍按原规则校验。 | [Issue #23742](https://github.com/infiniflow/ragflow/issues/23742) · [PR #23747](https://github.com/infiniflow/ragflow/pull/23747) | 🟢&nbsp;Open |
| **重排预算不足时在本地拒绝**：当查询占满模型的输入窗口时，返回明确的限额错误，而不是把空候选发给模型或触发模型组切换。 | [Issue #23743](https://github.com/infiniflow/ragflow/issues/23743) · [PR #23746](https://github.com/infiniflow/ragflow/pull/23746) | 🟢&nbsp;Open |
| **父分块先合并排名，再分页**：避免同一父分块在不同页重复出现、分数还不一致；候选结果不完整时给出明确错误，不返回误导性页码。 | [Issue #23741](https://github.com/infiniflow/ragflow/issues/23741) · [PR #23745](https://github.com/infiniflow/ragflow/pull/23745) | 🟢&nbsp;Open |
| **解释相似度阈值为何过滤结果**：通过可选诊断返回被阈值过滤的候选数量和分数信息，不改变默认检索结果。 | [Issue #20148](https://github.com/infiniflow/ragflow/issues/20148) · [PR #23692](https://github.com/infiniflow/ragflow/pull/23692) | 🟢&nbsp;Open |
