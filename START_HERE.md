# 项目资料阅读指南

从[五项目共享工作记忆](knowledge/CTF_五项目共享工作记忆.md)了解周大福财务系统项目的背景、决策和跨系统依赖，再按下表进入对应项目。共享记忆覆盖五个编号项目。SBUX 的资料单独归档，用于参考相关方法。

回看历史决定时，可查阅[2026 年 12 月 9 日跨项目记忆快照](knowledge/projects/04%20Project%20Connections/ctf_all_projects_master_memory_2026_12_09.md)。[记忆版本清单](sync/knowledge-versions.json)列出各份文件的当前版本和仓库路径。

| 项目 | 阅读范围 | 建议入口 |
| --- | --- | --- |
| 01 AI Sales Forecasting | 销售预测、财务业务规则、需求调研和蓝图 | `AI_Sales_Forecast_User_Requirements_Tracker.xlsx`、`AI_Sales_Forecast_Business_Logic_Rules_and_Process.docx` |
| 02 Planning Tool | Phase 1 的模板、报表和 UAT，以及 Phase 2 需求 | `Planning_Tool_Phase_2_User_Requirements.xlsx` |
| 03 DSC Project | 数字供应链、MFP/OTB 和财务 UAT | `CTF × o9_数字化供应链项目_MFP_OTB业务周例会_v20261120.pptx` |
| 04 Project Connections | AI Sales Forecasting、Planning Tool 和 DSC/o9 的接口、数据流与依赖 | `3 vendors data integration_pre-meeting.pptx` |
| 05 Catch up with Vivian | 与 Vivian 的工作对齐、财务系统项目群周报和行动项 | `CTF_Weekly_Report_Working_Memory.md` |
| SBUX For AI SF | Starbucks EP 案例和需求资料，用于比较可借鉴的方法 | `Starbucks_EP_Knowledge_Export_SBX001-105.docx` |

表中的文件名可在[原件备份](https://github.com/sampsonsun22-creator/ctf-project-archive/releases)下对应项目的 ZIP 中查找。仓库中的 Markdown 可以直接阅读。引用原件时注明压缩包内的项目路径。

## 12 月 16 日跨项目历史资料

按问题选择资料。判断当前状态时，请先核对日期和后续修订。

| 想查什么 | 入口 |
| --- | --- |
| 当时五个项目的分工、进展和风险 | [跨项目主档 v171](knowledge/projects/01%20AI%20Sales%20Forecasting/Sampson_CTF_Master_20261216_v171.md) |
| 最早提出的需求和历次沟通 | [项目对话节选](knowledge/history/2026-12-16/project-conversations.md) |
| 评审结果、未决事项及当时的计划 | [评审与里程碑节选](knowledge/history/2026-12-16/review-and-decisions.md) |
| AI SF、Planning Tool 与 DSC 如何衔接 | [跨系统业务规则节选](knowledge/history/2026-12-16/cross-project-notes.md) |

三份节选只保留项目相关内容，省略了个人资料、通讯录、账号信息和部分重复记录。[节选版本清单](sync/public-history-versions.json)分别记录来源版本和公开文件校验值。[原导出包导入说明](knowledge/projects/01%20AI%20Sales%20Forecasting/00_START_HERE_LLM_INGESTION_GUIDE.md)描述当时导出包内的路径，查阅本仓库请使用上表链接。

## 使用资料时

1. 先识别项目、阶段、市场和所问日期，再定位最直接的原始资料。回答当前状态时，优先核对最新版本的需求清单、会议纪要、确认邮件或验收记录。共享记忆可用于找线索，涉及结论时回查原始来源。
2. 把已确认决策、方案建议、待确认事项和推断标清楚。保留来源中的适用范围、批准人、时间和条件。若来源冲突，说明各自日期和状态，并指出仍待确认的部分。
3. 让读者能复核。引用仓库相对路径，并尽量注明页码、工作表、行号或会议日期。回答单个项目的问题时，只引入与该问题直接相关的跨项目依赖。把 SBUX 的做法作为案例，引用前核对它是否已被周大福采纳。

## English quick start

Start with the [shared working memory for the five CTF projects](knowledge/CTF_五项目共享工作记忆.md), then use the project table to find the relevant source. Use the SBUX material as a reference case and verify whether CTF adopted any practice before describing it as a CTF decision. Check the latest applicable primary evidence, state the status and effective date, and cite repository-relative paths. If a source is missing or records conflict, identify the gap and qualify the answer.

For earlier decisions, read the [9 December 2026 cross-project snapshot](knowledge/projects/04%20Project%20Connections/ctf_all_projects_master_memory_2026_12_09.md). The [memory version manifest](sync/knowledge-versions.json) lists the current files and repository paths.

Start with the [16 December 2026 project overview](knowledge/projects/01%20AI%20Sales%20Forecasting/Sampson_CTF_Master_20261216_v171.md). You can also read the public excerpts of [project discussions](knowledge/history/2026-12-16/project-conversations.md), [reviews and milestones](knowledge/history/2026-12-16/review-and-decisions.md), and [cross-system dependencies](knowledge/history/2026-12-16/cross-project-notes.md). These excerpts omit personal and account details. Treat earlier proposals and action dates as historical context.
