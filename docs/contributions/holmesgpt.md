<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

# 🔍 HolmesGPT

[上游仓库](https://github.com/HolmesGPT/holmesgpt)

收到一条服务异常告警后，值班工程师往往要来回查 Kubernetes 事件、Prometheus 指标和应用日志。HolmesGPT 是面向这类场景的 SRE 调查 Agent：它通过工具集查询配置好的数据源，把原本分散的排查步骤串起来，并据收集到的信息给出调查结果。

**我提交的改动**关注调查过程的几处边界：重复工具调用的判断、图像上下文计数，以及健康检查暂停和恢复时怎样处理排队任务。

## 🛠️ 贡献记录

| 贡献内容 | Issue / PR | 状态 |
| --- | --- | :---: |
| **工具参数规范化后仍能识别重复调用**：比较按工具 schema 转换后的参数，避免数字字符串等价却再次执行；审批和真正调用仍接收原参数。 | [Issue #2831](https://github.com/HolmesGPT/holmesgpt/issues/2831) · [PR #2834](https://github.com/HolmesGPT/holmesgpt/pull/2834) | 🟢&nbsp;Open |
| **跨 CLI 会话缓存版本检查**：先展示上次检查结果，再在后台刷新；刷新失败时保留旧值，并覆盖已安装版本比旧缓存更新的场景。 | [Issue #566](https://github.com/HolmesGPT/holmesgpt/issues/566) · [PR #2812](https://github.com/HolmesGPT/holmesgpt/pull/2812) | 🟢&nbsp;Open |
| **停用触发器时暂停待执行健康检查**：恢复后只认领已到期的任务，未来任务继续排队。 | [PR #2801](https://github.com/HolmesGPT/holmesgpt/pull/2801) | 🟢&nbsp;Open |
| **普通工具结果遵循视觉模式开关**：关闭视觉时不把工具返回的图片内联发给模型，仍保留已有的结果大小检查。 | [PR #2800](https://github.com/HolmesGPT/holmesgpt/pull/2800) | 🟢&nbsp;Open |
| **Claude 图像继续计入缓存后的上下文总量**：重算历史消息时复用图像 token 估算，既不漏算，也不重复解码。 | [PR #2799](https://github.com/HolmesGPT/holmesgpt/pull/2799) | 🟢&nbsp;Open |
| **区分健康检查失败与执行错误**：补充告警文档，并验证执行错误会记为 `error`，不发送只针对 `fail` 的通知。 | [PR #2798](https://github.com/HolmesGPT/holmesgpt/pull/2798) | 🟢&nbsp;Open |
