<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🧩 [**Haystack Core Integrations**](https://github.com/deepset-ai/haystack-core-integrations)

这是 Haystack 的官方集成仓库。各集成以独立 Python 包发布，按需把模型服务、文档存储或向量数据库接进现有的检索与问答流程。比如用 Valkey 组件存储文档、召回相近向量，并把评分交给后续排序。

## 🛠 代表案例 · 向量检索命中了，Dragonfly 却没返回分数

[相关 Issue #4408](https://github.com/deepset-ai/haystack-core-integrations/issues/4408) · [修复 PR #4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) · 🟣&nbsp;Merged

同一个 Haystack 检索组件，连 Valkey 时能拿到分数，换到 Dragonfly 却读到 `None`。不是没有命中文档，而是请求给计算字段 `__vector_score` 起了别名，Dragonfly 没返回这一列。

我去掉了别名，让两个引擎都按解析器已经认识的字段名返回。没有改分数计算或排序规则，也不需要用户换接口。这次只修复了 Issue 里的分数缺失，不包括另一项文档请求。

**零分也要测。** 在 Dragonfly 和 Valkey 上分别跑了同步、异步检索，同时核对余弦距离和 L2 距离。完全匹配时的合法 L2 零分也能保留下来。已随 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/) 发布。

想看表格之外的记录？[查看我在本项目提交的全部 PR](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX)，也包括尚未合并的改动。
