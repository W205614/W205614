<div align="center">

<img src="assets/profile-banner.webp" width="100%" alt="晨光下的雪山、松林与高山湖泊">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=600&amp;size=24&amp;duration=2800&amp;pause=1200&amp;color=5C91E6&amp;center=true&amp;vCenter=true&amp;width=620&amp;height=48&amp;lines=AI+Application+Development;Agent+Workflows+%2F+RAG+%2F+Java" alt="AI Application Development · Agent Workflows / RAG / Java">

<a href="#-featured-projects"><img src="https://img.shields.io/badge/Projects-245A81?style=flat-square&amp;logo=github&amp;logoColor=white" alt="跳转到代表项目"></a>
<a href="#-open-source"><img src="https://img.shields.io/badge/Open_Source-326C64?style=flat-square&amp;logo=git&amp;logoColor=white" alt="跳转到开源贡献"></a>
<a href="#-tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-344968?style=flat-square" alt="跳转到技术栈"></a>

</div>

<h2 align="center">👨‍💻 About Me</h2>

<p align="center">
  🔭 我做<strong>可复核的 AI 应用</strong>，让研究报告可查原文，故障诊断可查证据，交易由用户确认。<br>
  💡 用 <strong>Java</strong> 承接业务流程，由 <strong>Python Agent</strong> 处理检索与规划。<br>
  🌱 向 <strong>Spring AI、HolmesGPT 和 Milvus Haystack</strong> 提交过开源 PR。
</p>

<p align="center">
  <a href="https://ghfind.com/u/w205614?ref=badge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/w205614?variant=radar&amp;theme=dark&amp;lang=zh">
      <img src="https://ghfind.com/api/card/mini/w205614?variant=radar&amp;theme=light&amp;lang=zh" width="64%" alt="GHFind 对 W205614 的 GitHub 活动六维评分">
    </picture>
  </a>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/agent-workflow.webp">
    <img src="assets/agent-flow.svg" width="29%" alt="蓝绿与金色光流沿曲线交汇和循环的 Agent 编排动效">
  </picture>
</p>

## 🔭 Focus

- **Agent 编排** · 用 LangGraph 串联独立的候选查询、模型规划和时间求解阶段。
- **可溯源 RAG** · 按资料权限检索，引用定位到原文片段，证据不足时保留缺口。
- **业务与模型分工** · Spring Boot 负责权限、报价和库存校验，Python Agent 负责检索、推荐与规划。
- **故障取证** · 固定服务范围与取证时间窗，让 HolmesGPT 和值班人员核对同一份指标与日志快照。

## 🧩 Featured Projects

| 项目 | 说明 |
| --- | --- |
| [DeepResearch](https://github.com/W205614/DeepResearch)<br><sub>LangGraph · Spring Boot</sub> | 检索网页与授权资料，生成带引用的报告草稿，审核后冻结发布。 |
| [Causelume](https://github.com/W205614/Causelume)<br><sub>HolmesGPT · Prometheus · Loki</sub> | 基于冻结的指标和日志调查告警，保留模型推断供值班人员复核。 |
| [AI 点餐助手](https://github.com/W205614/AI-Order-Assistant)<br><sub>Spring Boot · FastAPI · LangGraph</sub> | 按预算准备跨店购物车，后端校验价格和库存，顾客确认下单。 |
| [AI 旅行规划](https://github.com/W205614/langchain-trip-planner)<br><sub>LangGraph · Spring Boot · Vue 3</sub> | 查询候选地点，将预算、预约和固定到离时间纳入逐日行程求解。 |

DeepResearch 与 Causelume 提供版本发布和 Docker 镜像启动说明。

## 🌱 Open Source

截至 2026-12-09，以下三个上游 PR 均为 Open。

- [**Spring AI #7565**](https://github.com/spring-projects/spring-ai/pull/7565) · 让会话回放使用模型实际收到的 RAG 增强文本，同时保留原始用户消息。
- [**HolmesGPT #2812**](https://github.com/HolmesGPT/holmesgpt/pull/2812) · 跨会话缓存最近一次成功的 CLI 版本检查，并在后台刷新。
- [**Milvus Haystack #83**](https://github.com/milvus-io/milvus-haystack/pull/83) · 为 BM25 混合检索补上可直接运行的 Milvus Lite 示例，无需 API 密钥。

[查看全部上游 PR](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AW205614+-user%3AW205614&type=pullrequests)

## 🛠 Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cpostgres%2Cdocker%2Cprometheus%2Cgrafana&amp;perline=8&amp;theme=dark">
    <img src="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cpostgres%2Cdocker%2Cprometheus%2Cgrafana&amp;perline=8&amp;theme=light" alt="Java、Spring Boot、Python、FastAPI、PostgreSQL、Docker、Prometheus、Grafana">
  </picture>
</p>

**Agent** · LangGraph、工具调用、可溯源 RAG<br>
**交付与观测** · Docker / OCI 镜像、Prometheus、Loki、Grafana

## 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/W205614/W205614/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/W205614/W205614/output/github-snake.svg" width="800" alt="基于 GitHub 公开贡献日历生成的贪吃蛇动画">
  </picture>
</p>
