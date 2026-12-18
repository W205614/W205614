<h1 align="center"><a href="https://github.com/deepset-ai/haystack-core-integrations">🧩 Haystack Core Integrations</a></h1>

<p align="center">Haystack 的官方集成仓库，提供模型、向量存储和检索组件。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> 同一条向量查询，换了引擎却少了评分。这次改动让两边都能把分数带回来。

## 🛠 已合并的改动

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **向量检索命中了，Dragonfly 却没返回分数**<br>评分字段加了别名后，Valkey 能读到，Dragonfly 却漏掉这一列。改用原始字段名，并在两种引擎上验证同步、异步检索都能拿到数值，连合法的零分也保留。已随 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/) 发布。 | [#4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣&nbsp;Merged |
