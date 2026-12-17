# Antigravity 完整导出包导入指南（00 · START HERE）

- **导出版本**：`CTF_All_Memory_Export_2026-12-16`（导出时间：`2026-12-16 11:36 UTC+8`）
- **权威基线**：
  - **GitHub 主库（Primary SSOT）**：`sampsonsun22-creator/ctf-project-archive` @ **`c27b19a`**（`CTF_五项目共享工作记忆.md` **`v170` / Library `v176`**；Blueprint **`v23`**；Weekly Report **`v30`**）
  - **Gemini 反向快照**：全部 20 份（`2026-11-23 → 2026-12-15 18:58 UTC+8`）
  - **Antigravity 双向复核**：全部 19 轮（`2026-11-22 → 2026-12-15`）+ `2026-12-16` 增量追平 `v170`
  - **历史对话与会议**：Gemini 26 段历史对话 + Antigravity 19 轮完整会话复核纪要 + `2026-12-08` Session 2 3.5 小时 76,918 字完整逐字稿与结构化记忆 + 早期 Claude 对话索引

---

## 一、 不同大模型的推荐导入方式

| 目标平台 / 场景 | 推荐喂入文件 | 说明 |
| :--- | :--- | :--- |
| **快速上手 / 单文件上下文（ChatGPT / Claude / DeepSeek / 新对话首轮）** | `01_Master_Context/CTF_All_Projects_Master_Memory_2026-12-16.md` + `01_Master_Context/ctf-memory-sync_SKILL.md` | 约 25 KB 精华全量主文档，一次读完即可精准进入工作状态。 |
| **Claude Projects / ChatGPT Custom GPT / Gem 知识库** | 上述 `01_Master_Context/` + `03_Modular_Persistent_Memories/` + `04_CrossCheck_and_Bridge_Mirrors/01_CTF_Latest_Mirror_for_Gemini.md` + `03_Cross_Check_Log.md` | 结构化模块化知识，检索命中率最高。 |
| **NotebookLM 深度溯源 / 长上下文大模型（Gemini 1M+）** | 增挂 `02_GitHub_SSOT_Latest/`（含 `v170` 全量 1.28 MB 编年史主档）+ `05_Conversations_and_Meeting_Transcripts/` | 可追溯到逐条原始邮件、逐字稿时间戳与完整决策演变。 |
| **RAG / 向量库 / 程序化微调与评测** | `07_Machine_Readable_JSONL/*.jsonl` + `manifest.json` | 4 份严格 UTF-8 校验的结构化 JSONL 语料库。 |

---

## 二、 目录结构总览

- `00_START_HERE_LLM_INGESTION_GUIDE.md`：本导入说明与安全合规声明。
- `manifest.json`：全包文件清单、字节数、行数、SHA-256 校验码与合规审计元数据。
- `01_Master_Context/`：
  - `CTF_All_Projects_Master_Memory_2026-12-16.md`（单文件全量主记忆，已更新至 `2026-12-16` `v170`）
  - `ctf-memory-sync_SKILL.md`（Antigravity 持久化项目技能与工作偏好完整定义）
- `02_GitHub_SSOT_Latest/`：GitHub 主库最新核心工作记忆原文（`START_HERE.md`、`CTF_五项目共享工作记忆.md` `v170`、`AI_Sales_Forecast_Blueprint_Working_Memory.md` `v23`、`CTF_Weekly_Report_Working_Memory.md` `v30`、`DAILY_DIGEST.md`、`knowledge-versions.json`）。
- `03_Modular_Persistent_Memories/`：
  - `00_Delta_Addendum_2026-12-09_to_2026-12-16.md`（补齐 `12/09 → 12/16` 全部增量）
  - `profile/`、`people/`、`topics/`、`workflows/`（16 份持久化记忆，**已直接修复原 12/09 导出包中的 `XC-49/50` 4 处细节瑕疵**：`Seller→Channel`、`2023/03+` 翻新台账仍待补、PT 财年 4 月 1 日起、`胡志军` ≠ `Jun Ye` 拆行）
  - `legacy_modular_notes/`（精选保留的专题工作笔记：中国内地财务日报、集团滚测模型、PT BS/CF/CAPEX/Reporting/UAT、AI SF 新品/门店生命周期、Elsie 跟进与周报规范）
- `04_CrossCheck_and_Bridge_Mirrors/`：
  - `01_CTF_Latest_Mirror_for_Gemini.md`、`02_Gemini_Inbox_Notes.md`、`03_Cross_Check_Log.md`（完整 `XC-01`–`XC-64`）、`04_Auto_Schedule_Check_Log.md`、`ctf-shared-memory-sync.md`
  - `antigravity_handoffs/`（全部 17 份 Antigravity 交接文档 `2026-11-22 → 2026-12-15`）
  - `gemini_snapshots/`（全部 20 份 Gemini 每日快照 `2026-11-23 → 2026-12-15 18:58`）
- `05_Conversations_and_Meeting_Transcripts/`：
  - `00_All_Conversations_Master_Index.md`（全部对话与复核轮次总索引）
  - `Antigravity_Session_History_Rounds_01_to_19.md`（Antigravity 19 轮完整对话决策与复核编年史）
  - `2026-12-08_Session2_Three_Vendor_Alignment_Memory.md` + `2026-12-08_Session2_Three_Vendor_Transcript_extracted.txt`（3.5 小时三系统集成会结构化记忆与完整逐字稿）
  - `historical_claude_threads_2026-09_to_11.md`（2026 年 9–11 月早期对话主题与摘录）
  - `gemini_conversations/`（全部 26 段结构化历史对话实录 `01`–`26` + 索引）
- `06_Reference_Methodology_Isolated_SBUX/`：**物理隔离区**，仅保留彻底清洗后的星巴克方法论交叉复核（`Starbucks_Claude_Cross_Review_20261030.md`、`starbucks-reference.md`）。**已 100% 物理排除任何含杉数科技（Shanshu）内部文档、人员、报价或系统表的原始文件。**
- `07_Machine_Readable_JSONL/`：4 份机读 JSONL 语料库（`master_projects_and_rules_2026-12-16.jsonl`、`conversations_and_rounds_2026-12-16.jsonl`、`memories_2026-12-16.jsonl`、`cloud_ssot_and_snapshots_2026-12-16.jsonl`）。

---

## 三、 安全与合规自检声明
1. **零凭据/零密码**：本导出包不含任何 OAuth Token、API Key、会议密码或系统登录凭据。
2. **零杉数专有泄漏**：已物理剔除 GitHub `SBUX For AI SF/` 中 4 份含杉数内部记录的原始文件；`CTF_五项目共享工作记忆.md` 第 2633 行仅保留周大福 2026 年 8 月自有招标评标得分历史记录，其余全部命中均为隔离禁令声明。
3. **术语与事实纠偏已完成**：已确保主文档及模块化记忆中不存在 `11.2 回款` 误译、`李信宏`、`阿伟`、`Seller`、`剔除 F99` 或损坏的 `AB/AJ` 误链（相关词语仅出现在历史交叉复核日志的纠偏关闭说明中）。
