<sub><a href="https://github.com/WangJinyangX#user-content--open-source-contributions">主页开源贡献</a></sub>

🌱 [**Spring AI Alibaba**](https://github.com/alibaba/spring-ai-alibaba)

这是一个面向 Spring 应用的 Agent 框架，用来把模型、工具和多步骤流程接进 Java 服务。Agent Framework 负责工具调用、结构化输出和上下文管理；Graph 负责流程分支与状态保存，遇到需要人工审核的步骤可以暂停，确认后再继续。

## 🛠 代表案例 · 限额是 1，却发了 3 次请求

[问题 Issue #5214](https://github.com/alibaba/spring-ai-alibaba/issues/5214) · [修复 PR #5219](https://github.com/alibaba/spring-ai-alibaba/pull/5219) · 🟣&nbsp;Merged

把一轮的模型调用限额设成 1，服务连续返回两次 HTTP 503，普通 Agent 的重试拦截器却发出了第 2 次和第 3 次请求。更麻烦的是，最终失败后，同一会话的下一轮还有可能重新拿到完整预算。

我把扣减预算移到请求真正发出之前：先过本地校验，再为每次发出的请求扣一次额度。到了上限，重试就停；即使这一轮失败，已用次数也会留下来。

**怎么确认修好了？** 用本地 HTTP 测试端复现 503，并同时把本轮和会话限额设为 1。修复后，第一轮只发 1 次，下一轮发 0 次；同步、流式和失败后再次调用都纳入了回归。Windows + JDK 21 上 137 项选定测试通过，未调用真实模型。

## 其他已合并的改动

| 改动 | PR | 状态 |
| --- | :---: | :---: |
| **超限后，对话还能接下去**：报错前先记录被拒绝的工具结果，恢复后不重新执行。 [Issue #5215](https://github.com/alibaba/spring-ai-alibaba/issues/5215) | [#5218](https://github.com/alibaba/spring-ai-alibaba/pull/5218) | 🟣&nbsp;Merged |
| **自循环也得按轮暂停**：每轮都执行 `interruptAfter`，恢复后从保存的位置继续。 [Issue #5216](https://github.com/alibaba/spring-ai-alibaba/issues/5216) | [#5217](https://github.com/alibaba/spring-ai-alibaba/pull/5217) | 🟣&nbsp;Merged |
| **换了重试策略，预算不重算**：校正输出、策略回退和上下文压缩共用同一调用限额。 [Issue #5209](https://github.com/alibaba/spring-ai-alibaba/issues/5209) | [#5210](https://github.com/alibaba/spring-ai-alibaba/pull/5210) | 🟣&nbsp;Merged |
| **同一会话不再互相覆盖**：同一会话的重叠运行会被拒绝；不同会话仍能并行。 [Issue #4489](https://github.com/alibaba/spring-ai-alibaba/issues/4489) | [#5208](https://github.com/alibaba/spring-ai-alibaba/pull/5208) | 🟣&nbsp;Merged |

想看表格之外的记录？[查看我在本项目提交的全部 PR](https://github.com/alibaba/spring-ai-alibaba/pulls?q=is%3Apr%20author%3AWangJinyangX)，也包括尚未合并的改动。
