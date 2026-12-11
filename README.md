<div align="center">

<img src="assets/profile-banner.webp" width="100%" alt="晨光下的雪山、松林与高山湖泊">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=600&amp;size=24&amp;duration=2800&amp;pause=1200&amp;color=5C91E6&amp;center=true&amp;vCenter=true&amp;width=620&amp;height=48&amp;lines=Evidence-backed+AI+Applications;Research+%2F+Investigate+%2F+Plan" alt="Evidence-backed AI Applications · Research / Investigate / Plan">

<a href="#-featured-projects"><img src="https://img.shields.io/badge/Projects-245A81?style=flat-square&amp;logo=github&amp;logoColor=white" alt="跳转到代表项目"></a>
<a href="#-upstream-contributions"><img src="https://img.shields.io/badge/Upstream-326C64?style=flat-square&amp;logo=git&amp;logoColor=white" alt="跳转到上游贡献"></a>
<a href="#-tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-344968?style=flat-square&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZmZmIiBkPSJNMjIgNWE2LjMgNi4zIDAgMCAxLTguNiA4LjZsLTggOGEyLjUgMi41IDAgMCAxLTMuNS0zLjVsOC04QTYuMyA2LjMgMCAwIDEgMTguNSAxbC00LjIgNC4yIDMuNSAzLjV6Ii8%2BPC9zdmc%2B" alt="跳转到技术栈"></a>

</div>

<h2 align="center">👨‍💻 About Me</h2>

<p align="center">
  🔭 我做<strong>可复核的 AI 应用</strong>，让研究报告可查原文，故障调查可回看证据。<br>
  💡 用 <strong>Java 和 Python</strong> 把模型输出接进可审核的业务流程。<br>
  🌱 向 <strong>Spring AI、HolmesGPT 和 Milvus Haystack</strong> 提交上游修复。
</p>

<p align="center">
  <a href="https://ghfind.com/u/w205614?ref=badge">
    <img src="https://ghfind.com/api/card/mini/w205614?variant=radar&amp;theme=light&amp;lang=zh" width="64%" alt="GHFind 对 W205614 的 GitHub 活动六维评分">
  </a>
  <img src="assets/agent-flow-cream.svg" width="29%" alt="暖金与雾蓝流线在米白底上交汇的 Agent 编排动效">
</p>

## 🧩 Featured Projects

| 项目 | 说明 | 技术栈 |
| --- | --- | --- |
| [DeepResearch](https://github.com/W205614/DeepResearch) | Agent 检索公开网页或授权资料，起草带原文引用的报告。读者可定位 PDF 引用、定向补查证据缺口，报告经人工审核后冻结发布。 | LangGraph · Spring Boot · Milvus |
| [Causelume](https://github.com/W205614/Causelume) | 告警调查先冻结 Prometheus 指标和 Loki 日志，供 HolmesGPT 只读分析。值班人员可以回查推断依据，也可回放同一份证据对照不同模型。 | Spring Boot · HolmesGPT · Prometheus · Loki |
| [CareContinuo](https://github.com/W205614/CareContinuo) | 模型从授权的合成出院资料提取复诊和待跟进检查。系统核验日期出处，遇到资料冲突时阻断派发，随访安排由医护复核后确认。 | Spring Boot · FastAPI · Vue 3 |
| [AI 旅行规划](https://github.com/W205614/langchain-trip-planner) | 用高德 MCP 查候选地点，模型按偏好拟好草案，求解器按预约和固定到离时间排程。支持局部改排，也可用上传的旅行资料做带引用的攻略问答。 | LangGraph · Spring Boot · Vue 3 |
| [ManuLattice](https://github.com/W205614/ManuLattice) | 多工厂协作和批次追溯平台。质量岗可从隔离批次发起调查，计划岗可从订单行查看交期风险，调查助手从授权的业务记录取证并标明出处。 | Spring Boot · FastAPI · PostgreSQL · Vue 3 |

## 🔭 Focus

- **可溯源 RAG** · 按资料权限检索，把引用定位到原文片段，证据不足时标明缺口。
- **Agent 与业务校验** · 用 LangGraph 编排行程规划，用 Java 校验权限和资料版本，报告与随访草稿由业务人员审核。
- **故障取证** · 先限定服务和查询时间窗，再冻结指标与日志，让 Agent 和值班人员核对同一份快照。
- **Agent 评测** · 在固定的合成业务用例上对照模型，逐案核对任务结果和证据，并记录用量、耗时与费用估算。

## 🌱 Upstream Contributions

- [**Spring AI #7565**](https://github.com/spring-projects/spring-ai/pull/7565)（Open）· 会话回放使用模型实际收到的 RAG 增强文本，同时保留原始用户消息。
- [**Spring AI #7520**](https://github.com/spring-projects/spring-ai/pull/7520)（Open）· 扩展查询在检索前去重，相同文本但上下文不同的查询仍分别检索。
- [**HolmesGPT #2801**](https://github.com/HolmesGPT/holmesgpt/pull/2801)（Open）· 停用触发器时暂停排队中的健康检查，重新启用后继续执行已到期的检查。
- [**Milvus Haystack #81**](https://github.com/milvus-io/milvus-haystack/pull/81)（Open）· 重新打开集合时按原索引距离度量检索，保持结果排序和相似度分数一致。

[查看全部上游 PR](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AW205614+-user%3AW205614&type=pullrequests)

## 🛠 Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cvue%2Cmysql%2Cpostgres%2Credis%2Cdocker%2Cgithubactions%2Cprometheus%2Cgrafana&amp;perline=12&amp;theme=dark">
    <img src="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cvue%2Cmysql%2Cpostgres%2Credis%2Cdocker%2Cgithubactions%2Cprometheus%2Cgrafana&amp;perline=12&amp;theme=light" alt="Java、Spring Boot、Python、FastAPI、Vue 3、MySQL、PostgreSQL、Redis、Docker、GitHub Actions、Prometheus、Grafana">
  </picture>
</p>

**Agent** · LangGraph、HolmesGPT、高德 MCP　**AI Coding** · Codex<br>
**检索与观测** · Milvus 向量检索、Loki 日志

## 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/W205614/W205614/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/W205614/W205614/output/github-snake.svg" width="800" alt="基于 GitHub 公开贡献日历生成的贪吃蛇动画">
  </picture>
</p>
