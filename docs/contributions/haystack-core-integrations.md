<p align="center"><sub><strong>OPEN SOURCE CONTRIBUTIONS</strong></sub></p>

<h1 align="center"><a href="https://github.com/deepset-ai/haystack-core-integrations">Haystack Core Integrations</a></h1>

<p align="center">Haystack 的官方集成仓库，提供模型、向量存储和检索组件。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> **贡献方向** · 向量检索 · 跨引擎兼容
>
> 让 Dragonfly 和 Valkey 的同步、异步向量检索都能稳定返回评分，包括合法的零分。

## 已合并的贡献

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **恢复 Dragonfly 向量检索评分**<br>修复评分字段使用别名后，Dragonfly 返回结果缺少评分的问题。改用原始字段名，并在 Dragonfly 和 Valkey 上验证同步、异步检索均返回数值（含合法的零分）。已发布于 [`valkey-haystack 1.1.2`](https://pypi.org/project/valkey-haystack/1.1.2/)。 | [#4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣&nbsp;Merged |
