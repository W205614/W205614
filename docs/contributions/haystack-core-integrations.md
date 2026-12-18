<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🧩 Haystack Core Integrations

[上游仓库](https://github.com/deepset-ai/haystack-core-integrations)

一条 Haystack 检索链可以保持不变，下面的文档存储、向量索引或模型服务却可能完全不同。Haystack Core Integrations 把这些对接做成独立发布的 Python 包，例如 `valkey-haystack` 和 `faiss-haystack`。对接的难点不只是接口能调用，还要让分数、过滤条件和更新结果符合调用方的预期。

**我的贡献**落在这两处：已合并 Dragonfly 检索评分的兼容修复；另提交了 FAISS 过滤更新的修复，避免修改一条文档时连带改写另一条。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **恢复 Dragonfly 的向量检索评分**：去掉计算字段别名，让 Dragonfly 和 Valkey 都返回解析器认识的字段，同时保留合法的 L2 零分。已随 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/) 发布；不包含同一 Issue 的文档请求。 | [相关 Issue #4408](https://github.com/deepset-ai/haystack-core-integrations/issues/4408) · [PR #4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣&nbsp;Merged |
| **隔离 FAISS 文档的共享元数据**：过滤更新时替换目标文档而不改共享字典，避免未命中的另一条文档也被改写。回归同时检查两条记录和过滤检索结果。 | [Issue #4483](https://github.com/deepset-ai/haystack-core-integrations/issues/4483) · [PR #4487](https://github.com/deepset-ai/haystack-core-integrations/pull/4487) | 🟢&nbsp;Open |
