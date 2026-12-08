<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=600&amp;size=24&amp;duration=2800&amp;pause=1200&amp;color=5C91E6&amp;center=true&amp;vCenter=true&amp;width=620&amp;height=48&amp;lines=AI+Application+Development;Agent+Workflows+%2F+RAG+%2F+Java" alt="AI Application Development · Agent Workflows / RAG / Java">

做 AI 应用开发，关注 Agent 编排、可溯源检索，以及把模型能力接进可运行的 Java 业务流程。

</div>

## 🔭 Focus

- **可溯源 RAG**：检索网页与授权资料，把报告引用定位到原文片段，并保留证据不足的结论和局限供人工核对。
- **Agent 编排与约束求解**：用 LangGraph 串联检索和工具调用，将预算、地点偏好、每日时窗与固定到离时间纳入行程规划。
- **Java 业务集成**：Spring Boot 负责权限、业务校验和状态落库，Python Agent 负责检索、规划和模型工具调用，审核与交易确认由业务流程控制。
- **可观测性与交付**：用 Prometheus 指标和 Loki 日志支撑故障调查，冻结取证窗口及工具回包，并以 Docker/OCI 镜像交付和验证应用。

## 🧩 Featured Projects

| 项目 | 说明 | 技术 |
| --- | --- | --- |
| [DeepResearch](https://github.com/W205614/DeepResearch) | 研究报告工作台。检索网页或授权资料，生成带原文引用的草稿。读者可核查引用片段，由审核员确认后发布冻结版本。 | LangGraph · Python · Spring Boot |
| [AI 旅行规划](https://github.com/W205614/langchain-trip-planner) | 把预算、偏好、预约与固定到离时间转成行程约束，串联地点查询、逐日规划和时间求解，支持保存与后续调整。 | LangGraph · Spring Boot · Vue 3 |
| [AI-Order-Assistant](https://github.com/W205614/AI-Order-Assistant) | Agent 按口味和预算推荐菜品、准备跨店购物车。Java 后端复核价格和库存，由顾客确认后结算。 | Spring Boot · FastAPI · LangGraph |
| [Causelume](https://github.com/W205614/Causelume) | 把告警、工单、AI 调查和复盘串起来。HolmesGPT 基于冻结的指标与日志提出推断，由值班负责人核对。 | Spring Boot · HolmesGPT · Prometheus / Loki |
| [CareContinuo](https://github.com/W205614/CareContinuo) | 在合成数据环境中串联门诊预约和出院随访。Agent 提取带原文出处的随访事项，经医护审核后才派发。 | Spring Boot · FastAPI · PostgreSQL |

## 🌱 Open Source

以下是我提交到三个上游项目的公开 PR，当前均为 Open。

### Spring AI

- [**#7565**](https://github.com/spring-projects/spring-ai/pull/7565) · 会话回放使用模型实际收到的 RAG 增强文本，并保留原始用户消息。
- [**#7522**](https://github.com/spring-projects/spring-ai/pull/7522) · 让 Markdown 文档读取器保留缩进代码块，与围栏代码块走同一处理逻辑。
- [**#7521**](https://github.com/spring-projects/spring-ai/pull/7521) · 增强空 Prompt 时补入用户消息，避免请求文本丢失。
- [**#7520**](https://github.com/spring-projects/spring-ai/pull/7520) · 检索前去重等价的扩展查询，保留文本相同但上下文不同的查询。

### HolmesGPT

- [**#2812**](https://github.com/HolmesGPT/holmesgpt/pull/2812) · 跨会话缓存最近一次成功的 CLI 版本检查，并在后台刷新。
- [**#2801**](https://github.com/HolmesGPT/holmesgpt/pull/2801) · 禁用健康检查时暂停仍在队列中的触发检查。
- [**#2800**](https://github.com/HolmesGPT/holmesgpt/pull/2800) · 让工具结果中的图片遵守视觉功能开关。
- [**#2799**](https://github.com/HolmesGPT/holmesgpt/pull/2799) · 将命中缓存的 Claude 图像计入上下文统计。
- [**#2798**](https://github.com/HolmesGPT/holmesgpt/pull/2798) · 补清健康检查何时发出告警，以及执行错误如何报告。

### Milvus Haystack

- [**#83**](https://github.com/milvus-io/milvus-haystack/pull/83) · 给 BM25 混合检索补上可直接运行的 Milvus Lite 示例，无需 API 密钥。
- [**#82**](https://github.com/milvus-io/milvus-haystack/pull/82) · 依据现有集合的向量维度生成占位向量，让纯文本写入适配自定义维度。
- [**#81**](https://github.com/milvus-io/milvus-haystack/pull/81) · 重新打开集合时沿用索引距离度量，保持稠密检索的分数与排序。

[查看全部公开 PR](https://github.com/search?q=is%3Apr+author%3AW205614+is%3Apublic&type=pullrequests)

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,spring,fastapi,vue,postgres,redis,docker,prometheus,grafana&amp;perline=10&amp;theme=dark" alt="Python、Java、Spring、FastAPI、Vue、PostgreSQL、Redis、Docker、Prometheus、Grafana">
</p>

**Agent** · LangGraph / 工具调用 / 可溯源 RAG

**业务与运行** · Spring Boot / PostgreSQL / Docker / Prometheus / Grafana

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/W205614/W205614/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/W205614/W205614/output/github-snake.svg" width="800" alt="基于 GitHub 公开贡献日历生成的贪吃蛇动画">
</picture>
