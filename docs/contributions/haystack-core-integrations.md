<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🧩 [**Haystack Core Integrations**](https://github.com/deepset-ai/haystack-core-integrations)

这是 Haystack 的官方集成仓库。各集成以独立 Python 包发布，按需把模型服务、文档存储或向量数据库接进现有的检索与问答流程。比如用 Valkey 组件存储文档、召回相近向量，并把评分交给后续排序。

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **恢复 Dragonfly 的向量检索评分**：去掉计算字段别名，让 Dragonfly 和 Valkey 都返回解析器认识的字段，同时保留合法的 L2 零分。已随 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/) 发布；不包含同一 Issue 的文档请求。 | [相关 Issue #4408](https://github.com/deepset-ai/haystack-core-integrations/issues/4408) · [PR #4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣&nbsp;Merged |
| **隔离 FAISS 文档的共享元数据**：过滤更新时替换目标文档而不改共享字典，避免未命中的另一条文档也被改写。回归同时检查两条记录和过滤检索结果。 | [Issue #4483](https://github.com/deepset-ai/haystack-core-integrations/issues/4483) · [PR #4487](https://github.com/deepset-ai/haystack-core-integrations/pull/4487) | 🟢&nbsp;Open |
