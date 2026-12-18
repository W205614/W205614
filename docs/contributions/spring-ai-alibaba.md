<h1 align="center"><a href="https://github.com/alibaba/spring-ai-alibaba">🌱 Spring AI Alibaba</a></h1>

<p align="center">面向 Java 开发者的 Agent 应用框架，支持工作流编排、工具调用和会话状态管理。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/alibaba/spring-ai-alibaba/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> Agent 跑通只是第一步：报错后要能接着聊，重试不能绕过预算，同一会话也不能把两轮消息互相覆盖。

## 🛠 已合并的改动

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **限额是 1，却发了 3 次请求**<br>普通模型请求遇到两次 503，重试绕过了限额。现在每次实际发出的请求都扣减本轮和会话预算，即使最后失败也保留已用次数。回归覆盖同步、流式和跨轮次。 | [#5219](https://github.com/alibaba/spring-ai-alibaba/pull/5219) | 🟣&nbsp;Merged |
| **工具超限后，下一轮对话接不上**<br>超限异常抛得太早，历史里留下了工具调用，却没有对应结果。改成先保存拒绝结果再报错；从检查点恢复时，被拒绝的工具也不会重新执行。 | [#5218](https://github.com/alibaba/spring-ai-alibaba/pull/5218) | 🟣&nbsp;Merged |
| **说好每轮暂停，自循环却一口气跑完**<br>节点跳回自己时，`interruptAfter` 没有在每轮生效。现在每执行完一轮就交还控制权，恢复后从保存的下一个位置继续。 | [#5217](https://github.com/alibaba/spring-ai-alibaba/pull/5217) | 🟣&nbsp;Merged |
| **换一种重试策略，预算不能重算**<br>结构化输出校验失败时，修正输出、回退策略或压缩上下文都可能再发请求。把这些请求归进同一本账，最终失败也不会给下一轮恢复一份满额预算。 | [#5210](https://github.com/alibaba/spring-ai-alibaba/pull/5210) | 🟣&nbsp;Merged |
| **同一会话并发请求，有一轮“消失”了**<br>两个请求都返回成功，后写入的检查点却可能让下一轮漏掉另一轮消息。现在同一会话的重叠运行会在执行节点前被拒绝；不同会话仍能并行。 | [#5208](https://github.com/alibaba/spring-ai-alibaba/pull/5208) | 🟣&nbsp;Merged |
