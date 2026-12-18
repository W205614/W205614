<p align="center"><sub><strong>OPEN SOURCE CONTRIBUTIONS</strong></sub></p>

<h1 align="center"><a href="https://github.com/alibaba/spring-ai-alibaba">Spring AI Alibaba</a></h1>

<p align="center">面向 Java 开发者的 Agent 应用框架，支持工作流编排、工具调用和会话状态管理。</p>

<p align="center">
  <a href="https://github.com/WangJinyangX#user-content--open-source-contributions">返回主页开源贡献</a>
  ·
  <a href="https://github.com/alibaba/spring-ai-alibaba/pulls?q=is%3Apr%20author%3AWangJinyangX">查看我在本项目提交的 PR</a>
</p>

> **贡献方向** · 调用预算 · 工具恢复 · 会话并发
>
> 让每次实际发出的模型请求都计入预算，保留工具超限后的恢复状态，并防止同一会话的并发请求覆盖检查点。

## 已合并的贡献

| 贡献内容 | PR | 状态 |
| --- | :---: | :---: |
| **普通模型重试计入预算**<br>修复普通请求遇到上游错误时，重试绕过模型调用上限的问题。每次实际发出的请求都计入本轮和会话预算；即使请求最终失败，已用额度也不会丢失。回归测试覆盖同步、流式和跨轮次场景。 | [#5219](https://github.com/alibaba/spring-ai-alibaba/pull/5219) | 🟣&nbsp;Merged |
| **工具超限后可安全恢复**<br>工具批次超限时先保存与调用对应的拒绝结果，再向上抛出限额错误。后续对话保留完整的调用与结果顺序；从检查点恢复时，不会再次执行被拒绝的工具。 | [#5218](https://github.com/alibaba/spring-ai-alibaba/pull/5218) | 🟣&nbsp;Merged |
| **自循环节点按轮暂停**<br>修复自循环回到同一节点时跳过 `interruptAfter` 的问题。每轮完成后按配置交还控制权；恢复时核对已保存的状态和下一个执行位置。 | [#5217](https://github.com/alibaba/spring-ai-alibaba/pull/5217) | 🟣&nbsp;Merged |
| **结构化输出重试共用预算**<br>将结构化输出校正、策略回退和上下文压缩后的重试纳入同一调用限额。终止失败时保留已用会话额度，避免下一轮重新拿到未扣减的预算。 | [#5210](https://github.com/alibaba/spring-ai-alibaba/pull/5210) | 🟣&nbsp;Merged |
| **防止同一会话覆盖历史**<br>当两个请求使用同一会话 ID 时，在执行节点之前拒绝重叠运行，避免后写的检查点覆盖消息。回归测试同时验证不同会话仍可并行执行。 | [#5208](https://github.com/alibaba/spring-ai-alibaba/pull/5208) | 🟣&nbsp;Merged |
