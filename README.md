<div align="center">

<img src="assets/profile-banner-wide.svg" width="100%" alt="晨光下的雪山、松林与高山湖泊">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=600&amp;size=24&amp;duration=2800&amp;pause=1200&amp;color=5C91E6&amp;center=true&amp;vCenter=true&amp;width=620&amp;height=48&amp;lines=Evidence-backed+AI+Applications;Research+%2F+Investigate+%2F+Plan" alt="Evidence-backed AI Applications · Research / Investigate / Plan">

<a href="#user-content--featured-projects"><img src="https://img.shields.io/badge/Projects-245A81?style=flat-square&amp;logo=github&amp;logoColor=white" alt="跳转到代表项目"></a>
<a href="#user-content--open-source-contributions"><img src="https://img.shields.io/badge/Open_Source-326C64?style=flat-square&amp;logo=git&amp;logoColor=white" alt="跳转到开源贡献"></a>
<a href="#user-content--tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-344968?style=flat-square&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSIjZmZmIiBkPSJNMjIgNWE2LjMgNi4zIDAgMCAxLTguNiA4LjZsLTggOGEyLjUgMi41IDAgMCAxLTMuNS0zLjVsOC04QTYuMyA2LjMgMCAwIDEgMTguNSAxbC00LjIgNC4yIDMuNSAzLjV6Ii8%2BPC9zdmc%2B" alt="跳转到技术栈"></a>

</div>

<h2 align="center">👨‍💻 About Me</h2>

<p align="center">
  🔭 我做<strong>可复核的 AI 应用</strong>，让研究报告可查原文，故障调查可回看证据。<br>
  💡 用 <strong>Java 和 Python</strong> 把模型输出接进可审核的业务流程。<br>
  🌱 <strong>Spring AI Alibaba</strong>、<strong>RAGFlow</strong> 和 <strong>Haystack Core Integrations</strong> 开源贡献者。
</p>

## 🧩 Featured Projects

| 项目 | 说明 | 技术栈 |
| --- | --- | --- |
| [DeepResearch](https://github.com/WangJinyangX/DeepResearch) | Agent 检索公开网页或授权资料，起草带引用的研究报告。读者可回查原文、定向补查未回答的问题，审核通过后冻结正文、证据与发布范围。 | LangGraph · Spring Boot · Milvus |
| [AI 旅行规划](https://github.com/WangJinyangX/langchain-trip-planner) | 通过高德 MCP 查询候选地点，模型按偏好拟定草案，求解器按预约和到离时间排程。支持自然语言局部改排与带引用的攻略问答。 | LangGraph · Spring Boot · Vue 3 |
| [TillWeave](https://github.com/WangJinyangX/TillWeave) | 总部对比同店净销售，单列数据不全的门店。只读 Agent 按权限核对交易、商品和库存证据，店长接手异常并跟踪处理效果。 | Spring Boot · Python · PostgreSQL · Vue 3 |
| [Causelume](https://github.com/WangJinyangX/Causelume) | 冻结 Prometheus 指标和 Loki 日志，供 HolmesGPT 只读分析。值班人员核查推断依据并验证恢复，评测时可回放固定证据对比模型。 | Spring Boot · HolmesGPT · Prometheus · Loki |
| [ManuLattice](https://github.com/WangJinyangX/ManuLattice) | 从客户订单追踪备料、生产和分批交付。调查助手依据授权业务记录分析缺料、交期风险和质量异常，可沿批次关系回查证据。 | Spring Boot · FastAPI · PostgreSQL · Vue 3 |
| [ShopMate-AI](https://github.com/WangJinyangX/ShopMate-AI) | Agent 按预算、配送地区和多仓库存筛选商品，通过混合检索引用商家政策。加购、取消待付款订单和申请售后均需顾客确认。 | TypeScript · Express · SQLite · Vue 3 |

## 🔭 Focus

- **可溯源 RAG** · 按资料权限检索，结合关键词与向量召回，将引用定位到原文，证据不足时标明缺口。
- **Agent 编排与工具调用** · 用 LangGraph 编排研究和规划任务，通过 MCP 或业务接口获取数据，由后端校验权限、价格与库存。
- **经营分析与数据权限** · 后端按企业和门店权限计算同店销售差额，Agent 用脱敏数据核对假设，列出正反证据。
- **人工审核与操作确认** · 医护核对随访原文，管理员审核研究报告，顾客确认交易操作，关键业务状态在执行时重新校验。
- **Agent 评测** · 在固定业务用例上比较模型与检索策略，逐案核对任务结果、引用依据、工具调用、耗时和费用。

## 🌱 Open Source Contributions

**按项目查看：** <a href="#user-content-spring-ai-alibaba">Spring AI Alibaba</a> · <a href="#user-content-ragflow">RAGFlow</a> · <a href="#user-content-haystack-core-integrations">Haystack Core Integrations</a>

### Spring AI Alibaba

[上游仓库](https://github.com/alibaba/spring-ai-alibaba) · [查看该项目全部 PR](https://github.com/alibaba/spring-ai-alibaba/pulls?q=is%3Apr%20author%3AWangJinyangX)

| 贡献内容 | PR | 状态 |
| --- | --- | --- |
| 普通模型请求失败后，每次实际重试均计入本轮和会话预算。 | [#5219](https://github.com/alibaba/spring-ai-alibaba/pull/5219) | 🟣 Merged |
| 工具批次超限时保存对应的拒绝结果，恢复会话不会重跑该批工具。 | [#5218](https://github.com/alibaba/spring-ai-alibaba/pull/5218) | 🟣 Merged |
| 自循环节点每轮执行后按配置暂停，恢复后从保存的状态继续。 | [#5217](https://github.com/alibaba/spring-ai-alibaba/pull/5217) | 🟣 Merged |
| 结构化输出的校正重试计入调用预算，失败后保留会话用量。 | [#5210](https://github.com/alibaba/spring-ai-alibaba/pull/5210) | 🟣 Merged |
| 拦截同一会话的重叠执行，避免检查点覆盖历史消息。 | [#5208](https://github.com/alibaba/spring-ai-alibaba/pull/5208) | 🟣 Merged |

### RAGFlow

[上游仓库](https://github.com/infiniflow/ragflow) · [查看该项目全部 PR](https://github.com/infiniflow/ragflow/pulls?q=is%3Apr%20author%3AWangJinyangX)

| 贡献内容 | PR | 状态 |
| --- | --- | --- |
| OpenAI 兼容接口在流式和非流式响应中分别返回推理内容与答案。 | [#23767](https://github.com/infiniflow/ragflow/pull/23767) | 🟣 Merged |
| 并行终点消息共享一次 Agent 执行，各自保留完整的模板输出。 | [#23717](https://github.com/infiniflow/ragflow/pull/23717) | 🟣 Merged |

### Haystack Core Integrations

[上游仓库](https://github.com/deepset-ai/haystack-core-integrations) · [查看该项目全部 PR](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr%20author%3AWangJinyangX)

| 贡献内容 | PR | 状态 |
| --- | --- | --- |
| 修复 Dragonfly 向量评分丢失，验证 Valkey 兼容（`valkey-haystack 1.1.2`）。 | [#4470](https://github.com/deepset-ai/haystack-core-integrations/pull/4470) | 🟣 Merged |

[查看全部上游 PR](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AWangJinyangX+-user%3AWangJinyangX&type=pullrequests)

## 🛠 Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cvue%2Cmysql%2Cpostgres%2Credis%2Cdocker%2Cgithubactions%2Cprometheus%2Cgrafana&amp;perline=12&amp;theme=dark">
    <img src="https://skillicons.dev/icons?i=java%2Cspring%2Cpython%2Cfastapi%2Cvue%2Cmysql%2Cpostgres%2Credis%2Cdocker%2Cgithubactions%2Cprometheus%2Cgrafana&amp;perline=12&amp;theme=light" alt="Java、Spring Boot、Python、FastAPI、Vue 3、MySQL、PostgreSQL、Redis、Docker、GitHub Actions、Prometheus、Grafana">
  </picture>
</p>

**Agent** · LangGraph、HolmesGPT、高德 MCP　**AI Coding** · Codex<br>
**检索与观测** · Milvus、Chroma、SQLite FTS5、RRF、Prometheus、Loki

## 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WangJinyangX/WangJinyangX/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/WangJinyangX/WangJinyangX/output/github-snake.svg" width="800" alt="基于 GitHub 公开贡献日历生成的贪吃蛇动画">
  </picture>
</p>
