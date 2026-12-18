<sub>🌱 <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🧩 Haystack Core Integrations

这是 [Haystack 的官方集成仓库](https://github.com/deepset-ai/haystack-core-integrations)。各集成以独立 Python 包发布，按需把模型服务、文档存储或向量数据库接进现有的检索与问答流程。比如用 Valkey 组件存储文档、召回相近向量，并把评分交给后续排序。

> 同一条向量查询，换了引擎却少了评分。这次改动让两边都能把分数带回来。

## 🛠 已合并的改动

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **向量检索命中了，Dragonfly 却没返回分数**<br>评分字段加了别名后，Valkey 能读到，Dragonfly 却漏掉这一列。改用原始字段名，并在两种引擎上验证同步、异步检索都能拿到数值，连合法的零分也保留。已随 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/) 发布。 | [#4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣&nbsp;Merged |

想看表格之外的记录？[查看我在本项目提交的全部 PR](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX)，也包括尚未合并的改动。
