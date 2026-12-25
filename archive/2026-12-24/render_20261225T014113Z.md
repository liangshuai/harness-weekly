# AI Harness 市场观察周报

数据窗口：2026-12-18 — 2026-12-24

详细报告：https://harness.mise.fun

## 一、主流Harness汇总表

| Harness | 周 Token 使用量（万亿） | OpenRouter市场份额 | 周下载量 | 开源贡献者 | 插件数量 | 本周新功能 | 洞察和行动 |
|---|---|---|---|---|---|---|---|
| Pi | 13.80T（**↑19.1%**） | 16.8% | 1,025.3万（**↓4.7%**） | 313 | 5,718 | 1）配置文件可声明决策模型和图像模型<br>2）Radius 从订阅切换到按量付费时发出提醒<br>3）长对话按渲染耗时调整刷新间隔，跳过未变组件 | 洞察：<br>1）辅助任务可以独立选模型<br>2）长对话只刷新变化的内容，可减少重复渲染<br>行动：<br>为编码、决策和图像处理分别配置默认模型，对比任务成功率和响应时间（计划 2027-01-06 前） |
| Claude Code | 12.63T（**↓33.2%**） | 15.4% | 1,480.4万（**↑0.2%**） | 57 | 2,362 | 1）多数套餐的 Opus、Sonnet 默认升级至 5.6<br>2）首次向每个连接器发送本地文件前请求确认<br>3）沙箱可为指定路径设置访问前审批 | 洞察：<br>1）文件外发需要区分接收方<br>2）敏感路径可按需放行，减少整库授权<br>行动：<br>按路径和接收方分别授权，记录文件外发的审批依据（计划 2027-01-14 前） |
| Codex | 4.01T（**↓22.4%**） | 4.9% | 2,903.9万（**↓12.5%**） | 476 | 1,470 | 1）终端和 exec 实时显示 MCP 长任务进度直至完成<br>2）exec 和 review 可用 --effort 设置推理强度<br>3）符合条件的工作区写入会话默认由系统审核权限请求 | 洞察：<br>1）进度可见有助于判断任务是否卡住<br>2）不同评审任务可按复杂度分配推理预算<br>行动：<br>为后台工具调用记录进度和最后更新时间，超时前提示用户（计划 2027-01-08 前） |
| DeepSeek Harness | 3.25T（**↓1.5%**） | 4.0% | 77.4万（**↓7.1%**） | 62 | 17,144 | 1）0.4 Alpha 支持在同一工作区配置多个本地目录<br>2）可为标题、翻译、时间线和自动审查分别指定模型<br>3）MCP 导入新增 Kimi Code 等三个来源 | 洞察：<br>1）跨仓改动需要明确每个目录的读写范围<br>2）翻译与代码审查对模型能力的要求不同<br>行动：<br>给多仓任务配置目录权限清单，写入前展示涉及的仓库（计划 2027-01-15 前） |

**官方披露**

- **Codex**：2026-10-07 披露活跃用户 4,000万+（Codex 与 ChatGPT Work 合计口径）
- **DeepSeek Harness**：2026-11-04 披露日活 154万、月活 548万、单日Token 92.10万亿、公开第三方插件 3.49万

## 二、Token使用情况（行业）

- 四家周Token总量 33.69T（环比-13.5%）；周请求总量 2.82亿；份额第一 Pi 41.0%；Token环比增速最高 Pi +19.1%

### 模型使用量及占比

| Harness | 周 Token 使用量 | 样本内 Token 占比 | Token 使用量周环比 | 占比周变化（百分点） | 周模型请求量 |
|---|---|---|---|---|---|
| Pi | 13.80T | 41.0% | +19.1% | +11.2 | 1.19亿 |
| Claude Code | 12.63T | 37.5% | -33.2% | -11.0 | 8,859.9万 |
| Codex | 4.01T | 11.9% | -22.4% | -1.4 | 5,548.9万 |
| DSH | 3.25T | 9.7% | -1.5% | +1.2 | 1,885.6万 |

### 近四周 Token 使用量趋势（连续七天窗口，Token）

| Harness | 12-03 | 12-10 | 12-17 | 12-24 |
|---|---|---|---|---|
| Pi | 6.86T | 8.82T | 11.59T | 13.80T |
| Claude Code | 12.84T | 17.63T | 18.91T | 12.63T |
| Codex | 2.73T | 3.02T | 5.17T | 4.01T |
| DSH | 2.36T | 2.48T | 3.30T | 3.25T |

**Pi 用量增长分析**

- 本期 Pi 的周 Token 用量增长 19.1%，其中请求量增长 6.2%，单次请求平均消耗增长 12.1%。按自然周（12 月 14—20 日）计算，用量从 9.43T 增至 13.75T，增长约 46%。同期请求量增长 6.1%，单次请求平均消耗从 8.54 万增至 11.75 万 Token，增长 37.5%。
- DeepSeek V4.1 Flash 1214 是目前证据最强的短期增长来源。本期该模型在 Pi 中的用量从上期的 2.47T 增至 6.15T，同期 1017 版本减少了 2.06T，部分增量可能来自版本切换。
- Radius 推理服务开始商业化，基于 Pi Durable 的 Pi Roam 于 12 月 21 日发布公开测试版。Pi 正从独立编码助手向开放的 Agent 基础设施演进。Roam 发布晚于上述自然周，后续需分别跟踪直接用户的增长与留存，以及生态应用汇集到 Pi 名下的调用量。

来源：[OpenRouter](https://openrouter.ai/apps/pi) · [Earendil](https://earendil.com/posts/looking-ahead/) · [Pi 更新日志](https://pi.dev/changelog/releases/1.11.0)

## 三、OpenRouter Top 10 动向

- **新进入 Top 10**：OpenHands（第10名 · 周 Token 1.35T）——SDK：开源自主编码 agent 平台（原 OpenDevin），提供 SDK 与自托管/云端运行时，沙箱执行
  - 集成视角：有 agent SDK，可编程嵌入与编排
- **本周增长最多**：pi（第2名 · 周 Token 13.80T，环比↑19.1%）——SDK：开源编码 agent，官方 TypeScript SDK 可编程嵌入，npm 分发、扩展生态完善
- **退出 Top 10**：Portkey AI（上期第9名）

## 四、AI Coding 行业资讯

企业披露 AI 辅助研发的交付与评审数据，Claude 5.6 和 GPT-Ada 同日接入 Copilot。

1）**Qoder 改用有效需求交付率考核团队**　丁宇在12月17日访谈（23日刊发）中称，团队不再考核代码量。同等人力下，月度需求交付率较年初增加5倍，需求是否有效还看市场份额和口碑。（来源：https://www.aitntnews.com/newDetail.html?newId=32455 ）

2）**淘宝试点自动验收**　淘宝12月18日披露，两支团队从集中评审转向分阶段自动验收，累计交付数百个需求，AI 需求覆盖率达62%，交付周期从21天缩至5.97天。（来源：https://www.infoq.cn/article/KXiE4f3RDyxdaekZcblZ ）

3）**Anthropic 按风险分级评审**　团队按风险安排0、1或2人审批。12月8日披露的每千次变更回滚数从6月的4.9降至10月的1.6（InfoQ 22日报道）。（来源：https://claude.dev/blog/our-prs-doubled-every-45-days/ ）

4）**Claude Code 指南区分提示与硬约束**　InfoQ 12月23日解读16日发布的指南，CLAUDE.md 只保留模型难以推断的信息，硬性限制交给拒绝规则、钩子或 CI 检查。（来源：https://claude.dev/blog/rethinking-claude-code-best-practices/ ）

5）**Databricks 实测多模型分工**　12月15日，团队披露约800名工程师参与的对照实验。主模型将边界明确的子任务交给低成本模型，平均成本降低约30%（InfoQ 23日报道）。（来源：https://www.infoq.com/news/2026/12/databricks-software-factory/ ）

6）**Claude 5.6 接入 Copilot**　12月21日，Opus 和 Sonnet 5.6 正式上线。Claude Code 多数套餐默认升级，企业版初始关闭，须由管理员启用。（来源：https://github.com/anthropics/claude-code/releases/tag/v2.1.354 ）

7）**OpenAI 用 GPT-Ada 并行开发 JS 引擎**　OpenAI 12月21日在 Voyager 公告中披露，约70个 GPT-Ada 智能体并行开发 jillclimb，两天累计运行超3000小时。（来源：https://openai.com/index/voyager/ ）

8）**字节用 AgentKit 串联开发与验收**　火山引擎12月19日分享字节内部实践。团队用规格文档明确任务边界和验收标准，多个智能体在沙箱中编码、测试，异常转交人工。（来源：https://aicon.infoq.cn/2026/beijing/presentation/7416 ）

9）**谷歌开源 SpannerCG**　谷歌云12月18日发布代码图索引工具。内部测试中，按图检索比反复扫描文件最多节省50% 的 Token，工具调用最多减少65%。（来源：https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner ）

10）**Pi Roam 开放多人协作**　12月21日，基于 Pi Durable 的开源应用进入公开测试。成员可从桌面端或浏览器加入同一会话，共享应用状态并按权限协作。（来源：https://earendil.com/posts/looking-ahead/ ）

## 五、口径与来源

- **周 Token 使用量**：OpenRouter app-rankings 数据集，canonical app ID，窗口 2026-12-18 — 2026-12-24；只含OpenRouter可归因渠道，不代表全市场用量。Source: OpenRouter (openrouter.ai/apps), CC BY 4.0.
- **OpenRouter市场份额**：该应用周Token ÷ 榜单全部应用周Token合计，非四家内部占比（本轮已取得 200 个应用）。
- **周下载量**：npm downloads API 最近七个已结算日的主包下载量，含更新、CI 与重复下载，不等于活跃用户。
- **开源贡献者**：官方公开仓库的 GitHub contributors 数量（非匿名账号，与官网UI同口径）；仅统计公开官方仓库，闭源/内部镜像开发不计入。
- **插件数量**：来自各产品对应插件市场的公开计数，口径互不相同。
