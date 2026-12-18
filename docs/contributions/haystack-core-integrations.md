# [Haystack Core Integrations](https://github.com/deepset-ai/haystack-core-integrations)

Haystack 的官方集成仓库，提供模型、向量存储和检索组件。

我的贡献解决了 Dragonfly 与 Valkey 在结果字段上的兼容差异。

[← 返回主页开源贡献](https://github.com/WangJinyangX#user-content--open-source-contributions) · [查看该项目里我提交的全部 PR](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX)

## 已合并的贡献

| 贡献内容 | PR | 状态 |
| --- | --- | --- |
| **恢复 Dragonfly 向量检索评分**：修复评分字段使用别名后，Dragonfly 返回结果缺少评分的问题。改用原始字段名，并在 Dragonfly 和 Valkey 上验证同步、异步检索均返回数值（含合法的零分）。已发布于 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/)。 | [#4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣 Merged |
