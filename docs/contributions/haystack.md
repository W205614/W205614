<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🌾 Haystack

[上游仓库](https://github.com/deepset-ai/haystack)

一个知识库应用可能要先解析文档、建索引，再根据问题选择检索或调用工具。Haystack 用可组合的 Python 组件把这些步骤拆开：开发者可以替换检索器、调整路由，也可以让 Agent 在运行时决定是否调用工具，而不必把整条流程绑在一个提示词里。

**我提交的改动**针对滑动窗口压缩：较早的纠错消息即使被裁掉，本轮结构化输出的重试次数也不应该丢失。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **滑动窗口压缩不再重置结构化输出重试**：把当前轮次的纠错次数保留在裁剪后仍可读取的消息上，防止较早的纠错被裁掉后反复调用模型和工具。 | [Issue #14278](https://github.com/deepset-ai/haystack/issues/14278) · [PR #14289](https://github.com/deepset-ai/haystack/pull/14289) | 🟢&nbsp;Open |
