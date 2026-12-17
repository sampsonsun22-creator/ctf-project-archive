# 跨项目历史对话与工作记录节选

按项目和时间保留与财务系统相关的讨论、需求与交接记录。省略了个人对话、账号设置、资料定位信息及重复片段。原文中的“今天”“下周”均指相应记录当时的时间。文中旧指令只供追溯当时的工作。

摘自 `Sampson_CTF_Conversations_20261216_v171.md`。这里保留的是 2026 年 12 月 16 日整理的历史记录。查当前状态请先看[项目阅读指南](../../../START_HERE.md)。历史记录中提到的任务、提议和预定日期不代表已经执行或获批。

---

## 12 月 10 日至 16 日的需求和后续沟通

### 12-10　AI SF 业务分工与月初更新

用户要求按会议结论进一步压缩中英文邮件，保留最重要的结论。讨论销售预测牵头团队、财务编制损益以及月底预跑、月初用实际数更新已结束月份的办法。较早的 Win 拼法按后续材料校为 Wing。排期受职责调整影响，未把某个交接日定为已批准时点。

### 12-10　Planning Tool 和 TF

追问 TF 的来历、两行展示和同店口径，强调回到 10 月演示与讨论核实。历史说明指向投资金条。报表归并、预测覆盖、同店增长计算和实际数据映射分别确认。

### 12-10　Vivian 休假交接

重点是周会由谁主持、生产部署、单点登录、普通用户权限、培训和演练。计划由 Sampson 主持 12 月 16 日周会，实际结果另核。

### 12-10　字段命名复核

要求对照项目记忆和附件，在原表增加页签或列，标出需要修改的字段及原因。后续用 12 月 15 日版本的列位，不把不同工作簿的列号混用。

### 12-11　并行版本和 Actualization

围绕 9+3、FY28 Budget、13 周 Outlook 并行时哪些版本需要变、谁确认和 DSC 何时切换，讨论门店提前关闭等例外、区域能否看见变更原因。拟于 12 月 17 日与意臣讨论需求疑问和实绩替换。

### 12-11　o9 字段答疑

财务汇总不同业务方意见后拟约半小时，集中解释标红的疑问。要同时核对列名、定义、报表映射和系统实现。

### 12-11　过往项目经验

希望核查过往调研中是否提及新店分流及现有调研还漏了什么。可用作访谈问题，避免将外部案例写作 CTF 既有规则。

### 12-14　同店增长与会议纪要

要求用具体门店例子解释 CTF 同店销售增长，并根据 12 月 11 日调研记录交叉核对供应商纪要。特别区分同店名单、历史门店编号、换号衔接和准确率特殊剔除。

### 12-14　培训与双语字段

希望结合用户验收测试的实际痛点完善培训材料。字段复核需分清原名、英文建议及中文名称，当前工作表以 12 月 15 日版为准。

### 12-15　同步 Vivian 与集成评审

希望在 Vivian 休假期间简要同步销售预测的对接分工，并从集成评审提炼可执行待办。需先确认 Wing 团队代表，供应商修订材料先交 Vivian 与 Sampson 复核。

### 12-16　意臣阶段材料复核

复核 12 月 15 日阶段材料。V2 中 81 条逐项意见均待复核，另有 26 项旧诊断对照。不要把内部采纳写成供应商认同，或把同一问题在不同清单中的条目相加。

## 各项目讨论记录

### [02] 01 AI Sales Forecast

- **创建时间**：`2026-10-08 08:07:25`
- **归属模块**：`01 AI Sales Forecast`
- **核心摘要**：AI 销售预测主阵地：吸收 12/04 RMIP 专题、12/05 韩慧纪要（审计 5 处偏差）、12/04 W5 周报、12/07 Ivy 书面封死 AP 硬上限及 12/08 Session 2 版本规范，将需求追踪台账自动更新至 V8.1（18 项 R001–R018）。

#### 核心决策与知识沉淀
1. **Ivy Cheng (2026-12-07 09:25 HKT) 书面一锤定音（韩慧 09:48 确认）**：
   - 彻底推翻韩慧 `12/05` 纪要残留的“基于库存上限调整拆店待验”模糊表述：**AP 绝不作为门店销量（`Quantity`）的硬约束上限**（周大福门店 6–7 个月周转周期下备货充裕）。
   - 锁定唯一需用实际数据验证的 **2 项相关性**：① 新增/追加生产的 **`Signature collection`** 配货到店数量 vs 增量销售（`incremental sales`）；② 金价剧烈涨跌下 **`F` 类（足金）**销量 `Quantity` vs `AP` 组货关系。
2. **韩慧 `12/05` 正式纪要书面承诺与 5 处核查偏差留档**：
   - **节点 `8.1` 大陆四大区录入 UI 升级为意臣书面承诺**：展示 PT 下传的 `MLC Total`，开放总部财务填写 4 大区分配值并强制校验 `4 区之和 = 大陆总数`，随后将 `Quantity` 与 `ASP` 双指标拆至门店以支撑 BI 算 `RSV` 与 `SSSG`。
   - **日度准确率排除出模型考核 KPI**：日系数仅服务于跨月周与自然月聚合分配。
   - **RGM 线下上传与 Dummy Store 边界**：RGM 线下上传调店目标，大区总目标锁死不可改（建议聚焦调 `F` 类 `Quantity` 保 ASP 稳定）；每大区设 1 个非经营性 `Dummy Store` 吸收尾差，真实新店独立按同城可比店建模。
   - **审计揪出的 5 处偏差**：① 英文邮件表头日期误写 `2 Dec`（实为 `12/04`）；② 将未发言的抄送人胡志军/任波列为参会人；③ 残留已否决的库存上限口径；④ 漏记 4 项规则（未开新店跨城改址重学品类 Mix 与爬坡、可选 `Dummy Region`/折扣周平衡、`Dummy Store` 严禁传 DSC、BI 三套 `SSSG` & RGM 严禁跨月挪数）；⑤ 2 项待办无截止日且自营/加盟寄售权重差异未展开。
3. **W5 项目周报（11/30–12/04，韩慧 12/04 18:21 HKT）**：
   - **Risk #1（工程翻新/特殊事件历史标签）正式 `Closed`**（黎新洪已补交 `2023/03–2024/03` 数据并获签收）；初版数据需求清单 `12/04` 定稿（持续动态更新至 `2027/01/05`）。
   - **2 项亮黄灯（`At Risk 50%`）**：① o9 UAT 环境（`12/02` 获账号，`12/07` 黎新洪跨租户串讲，`12/07–14` 探查）；② **WBS 锁版**（注明 ICC 仍有顾虑且待财务回复，结合 Risk #4 承认全量数据待齐，继续暂缓书面锁版 `.mpp` `XC-39`）。
   - **W6 关键日程**：`12/07` 技术对齐与跨租户串讲 → `12/08` 三方会 Session 2 → **`12/11`（周五）SSSG 专题会**及蓝图结构完成；堡垒机样例探查 `12/04–16`。
4. **需求追踪台账升级至 V8.1（2026-12-09 09:22 HKT）**：
   - 共 **18 项合并需求（`R001–R018`）**：18 未关闭 / 15 P1 未关 / 1 CR 争议（`R001` 预算与高珠价位段） / 0 锁入蓝图。
   - 最新合入 12/08 Session 2 拍板：删除字典第 5 行、动态 `Final` + `FYxx` 前缀、版本号不绑审阅人、PT/DSC 后缀一致、`XC-46` 版本表 6 处原表缺陷、3 情景 ~10h / 拆店 ~4h 工作假设耗时、`13-week OL` 周日错峰跑批、o9 手工上传永久灾备口及 2 轮集成 UAT（含原 SOW 内）。

### [03] 02 Planning Tool

- **创建时间**：`2026-10-08 08:10:21`
- **归属模块**：`02 Planning Tool`

#### 核心决策与知识沉淀
1. **`9+3` 端到端详细流程图定稿（中英双版 Master PPTX）**：
   - 确立 Stage 03 **非对称锁数**（锁各市场写权限、保留 HQ 权限以在 CFO 看 Full P&L 前完成 `NOP → NP` 与集团抵销）；区分金色虚线 `Group Adj.`（HQ 直调）与红色虚线 `Copy-to-Revise`（局部重开市场）；仅保留唯一只读 `[Final]` 版本；共享报表只 Copy 不 Move。
2. **UAT 问题收口与重分类（6 份核心脚本 → 含 CAPEX 共 44 项清零）**：
   - 11/27 纠偏人名：OTB 缩进问题提报人为 **陆卓君（Lu Zhuojun）**（非 ASR 误听的黄元凤）；`hujingruo-IT capex` 登记 4 期付款起点需求。
   - 12/01–12/03 状态演进：`General-1`（库存 COGS）经 Elsie 与 Vicky 拍板改为**允许用户直接上传库存 COGS** + 12 项 Warehouse 周转逻辑（沈娜复核排除电商与独立模块钟表 COGS）；`General-2` 改为 Elim/Group 层直填；6 核心脚本达 `9 Fixed + 20 Accepted As-Is + 2 Pending Re-Test`，最终含 CAPEX 共 **44 项实现 0 开放（41 Fixed + 3 转二期）**。
4. **12/04 放行生产部署、层级改名与 Dry Run 防覆盖分工**：
   - **放行生产部署**：Vivian 确认 UAT Sign-off，推进 `12/07–12/16` Workday 生产迁移与 SSO。
   - **Entity / Elim 当场改名**：`CN Entity`、`HKMO Entity`、`CN Entity Elim`、`HKMO Entity Elim`、`Group Elim ...`（通知 Frank 更新映射）。
   - **唯一标准 Code 铁律**：找**蔡鲲**拉取全市场（CN/HK/Intl/E-comm）标准 `Store Code + Store Name` 于 12 月底补导。
   - **Dry Run 时段与防覆盖（Overwrite）分工**：定档 `12/21 PM`、`12/22 AM`（避港冬至）、`12/29 PM`；因同层级×货类二次上传直接覆盖，内地 P&L 主表与 Supplement 分离上传（12/07 Ivy 进一步细化建议金欣传 `REV to NGP`、Rita 传其余 Topline 与 Supplement）；Arthur 梁永健负责 SCM Jewelry Trading；**2027 年 1 月 FY28 Budget 严禁再用 Excel 邮件发给集团 FP&A**。
5. **三供应商对接会议程表重构（`Checklist_v2.xlsx`）**：按 Vivian 11/30 要求将 Session 1/2 严格分离，每步拆独立行写清输入→输出，并以五方彩色职责矩阵（CTF FP&A / ICC / 意臣 / Novus / o9）控场。

### [04] 03 DSC Project

- **创建时间**：`2026-10-08 08:12:04`
- **归属模块**：`03 DSC Project`
- **核心摘要**：数字化供应链主阵地：吸收 10/29 Elsie 1:1 真实底线、10/30 张颖加盟批发库存扣减邮件三大冲突、EP/Anaplan 实际化流程图审阅，以及任波 11/23 与 12/04 PMO 双周报。

#### 核心决策与知识沉淀
1. **10/29 Elsie Wong 与 Sampson 1:1 核心底线与风控指令**：
   - **F 类全量库存成本重估测算**：严禁只拿 2 个系列下结论（无系列占近半且差异 >20%，`F` 类计价黄金占总库存超 50%，2% 即数亿元差额），必须测算牌面价法 vs 成本价法对 F 类全量库存的绝对金额与百分比影响。
   - **RO / PO 预算占额缺口升级治理**：改前端 RO/PO 业务流程绝非军爷或 Elsie 可单方拍板，若要改必须上 **SteerCo**，此前项目组必须备妥 **Plan B** 防超买。
   - **唯一财务周转口径（Karen 红线）**：主报表绝不允许并列“业务口径”与“财务口径”两个正式周转指标，**唯一保留财务口径（不含加盟批发门店库存、含寄售）**，全口径仅放入 `Scenario`。
   - **主计划金价/ASP 与预期管理**：主计划锁定财务滚测指导金价（Rita 按月上传）与计划 ASP，波动模拟走 `Scenario`；向高层汇报必须写明 **Rel 1 仅含 MFP 与成品 OTB（不含原料 OTB，且后端 AP/DP 未打通）**，严防“报喜不报忧”。
   - **跨板块拍板**：PT 10 万价位段按本位币一口价（内地 10 万 RMB / 港澳海外 10 万 HKD），上传 Total + 其中一项，另一项系统相减；镶嵌其他尾差统一归入对应管理大类。
2. **10/30 张颖（o9）加盟批发库存扣减邮件三大冲突拆解**：
   - 冲突一：o9 提议双周转并列 vs Karen 唯一财务周转红线；
   - 冲突二：o9 提议分母同步扣减加盟批发 RSV，但周大福批发卖断给加盟商的发货销货成本（COGS）本就属于周大福损益表（且财务周转是成本周转 `期末库存成本 ÷ COGS × 天数` 而非 `Inventory / RSV`）；
   - 冲突三：o9 拆不出加盟批发库存的根源是其在 1.6 模块将 `自营 + 寄售 + 批发` 强行合并成了单一 `Offline` 维度，须在从 ICC 取期初库存及算未来周目标库存时按门店性质剔除加盟批发社会库存。
3. **71 条 UAT 清单固化规则**：金价波动影响 `F/IF/TF/R/RU` 五类且仅影响未来 OTB 成本（不动现有库存与在产订单成本）；过期在产订单（O3）顺延至当周下一周（W2）；回仓按商品部中模级件数×牌面单价计算；提前期按天加总后向上取整（Roundup）转周。
4. **任波 11/23 & 12/04 PMO 双周报关键进展**：
   - 截至 `12/04`：**MFP / OTB Rel 1 UAT 完成并进入试运行**（重点验证成本价法、港澳/海外 OTB 及新增财务期末库存目标成本输入）；
   - **牌面价法 vs 成本价法差额量化**：Backtesting 查明**期初库存成本相差约 35 亿元、期末相差约 32.8 亿元**，两法并行展示实跑 **1–2 个月**后再定切换；
   - **AP 达 80%**（定档 **`12/17`** 启 Rel 1 UAT）；**DP 开发完成**（已于 **`12/02`** 启培训及 UAT 5%，`2027-01` 初跨模块测试）；**`12/10`** 召开 DSC SteerCo。

### [05] 04 Project Connections

- **创建时间**：`2026-10-08 08:12:22`
- **归属模块**：`04 Project Connections`
- **核心摘要**：三系统集成最新问答与吸收：阐明 Est. 自然月末预估库存、翻译 Workday Pull-only API 约束、吸收并通俗解读韩慧 12/09 o9 单租户共用五大风险，以及明确回复 o9 为何 13.1 必须同时输出 OTB 与预计期末库存。

#### 核心决策与知识沉淀
1. **`Est.`（`o9 P1 estimates Cal. Mth-End EOH`）口径解释**：指 o9 一期仅到 4-4-5 零售周（原生天级库存排在二期配补货），因此一期按比例**预估（Estimate）**自然月末（1/31、2/28、3/31）期末库存传给 PT。
2. **Workday `Pull-only` API 标准英文表述**：
   `The Planning Tool (Workday Adaptive) API only supports external pulls and cannot push data out from PT; therefore, middleware is required to pull the data on a scheduled or triggered basis.`
3. **韩慧（意臣）`2026-12-09 10:22` 书面补充「o9 单租户共用（AI-SF 与 DSC）五大风险」及底层通俗解读**：
   - **租户（Tenant）=“云端写字楼合租房间”**，**发版（Release）=“系统上线新功能/改规则/修 Bug”**；
   - **五大风险**：① 共用表结构与数据变更互相影响，一切改动须跨团队评审；② 租户级故障会导致 DSC 与 AI-SF 同时瘫痪；③ 共用大明细表随数据膨胀存在查询性能衰减风险；④ 两项目发版节奏强耦合，须互相迁就档期无法独立排期；⑤ 未来若需“分家”拆为多租户，剥离改造周期长、成本高。
4. **回复 o9 供应商标准口径：为何节点 `13.1` 必须同时输出 `OTB` 和 `预计期末库存（Ending Stock）`（不能因 `14` 步模拟期末库存而只传 OTB）**：
   - **角色完全不同（Projected vs Target）**：`13.1` 是供应链基于实际期初库存、当前 OTB 和业务周转算出的**「业务基准预计期末库存（Projected）」**，供 `13.3` 跑初版资产负债表、现金流和黄金借贷，并让管理层看清供应链现状与财务目标的 Gap；而 `14/15.1` 是财务结合现金流与压降目标用 DII 设定的**「管理目标库存（Target）」**（留作下一轮 OTB 约束，当轮不重跑）。
   - **PT 无法自行反推**：PT 没有供应链货权明细（如剔除加盟批发自有货）与进销存流水，只给 OTB 无法在 PT 内还原供应链预计库存。因此一期按 `12/08` 共识，由 o9 按比例折算出自然月末预估 EOH 与 OTB 一并在 `13.1` 传给 PT。

### [06] 05 Weekly Team Meeting

- **创建时间**：`2026-10-08 08:12:41`
- **归属模块**：`05 Catch up with Vivian`
- **核心摘要**：例会与跨项统筹：沉淀 10/21 Vivian 架构纠偏（AI SF 直传 DSC 单店目标、15.2 防死循环）、Monologue 10/1 并入四区、PT UAT v8.1 三大通关铁律及 23 模板 227 项 Phase 1/2 数据源映射。

#### 核心决策与知识沉淀
1. **10/21 与 Vivian 1:1 架构最高定调**：
   - **职责移交**：保持每周二 1:1；Sampson 主抓 AI SF，并逐步全面承接 Vivian 移交的 Planning Tool UAT 与上线推进工作。
   - **AI SF → DSC 目标直连铁律**：坚决纠正 o9 以为“只接 PT 自拆”的误解——**门店×周×大类销售目标必须由 AI SF 直接传给 DSC，严禁由 PT 传递**；
   - **15.2 防死循环铁律**：财务定稿期末库存推回 DSC **仅作为下一轮滚动预测输入基准，绝不当期反复回传重算**。
2. **10/23 周报重大口径更新**：Anita 明确**自 10 月 1 日起，`Monologue`（独白品牌）已正式并入东南西北四大区核算**（取消早期独立区域口径）。
3. **PT Phase 1 UAT 验收标准（v8.1）与 Phase 2 227 项全景映射**：
   - 通关铁律：场景 100% 测完、**Critical/High 缺陷 100% 清零**、每模块遗留 Low 缺陷 ≤3 个（10/29 更新基线），集团合并响应超 1 分钟算不通过，导出表（含 Frank 版 Scorecard）可用前不予 Sign-off。
   - 23 张模板 **227 个输入项** Phase 2 自动化方向：实际数已明确系统源 102 项（Lucanet 84、Power BI 11、SAP 4、PT 计算 3）；预测数中来自 AI SF 的混合输入共 14 项（门店数、RSV/Qty、SSSG）。
4. **FP&A `6+6F` 六阶段流程与 PT 香港现场 UAT 排期**：归档 `11/18–19` 香港 KC 24/F 集中测试分工及 `2027-01-05` 启动预算提交、`01-08` Karen Topline Review 节点。

### [08] 会议纪要深度整理与分析

- **创建时间**：`2026-10-14 07:43:57`
- **归属模块**：`01 AI Sales Forecast (As-Is Deep Dive)`
- **核心摘要**：解析 10/14 112 分钟张晶访谈录音及 9 份 FY27 6+6F 实操模型底稿，完整沉淀 1.0–4.0 四级滚测架构、5 店龄核算规则、8 大蓝图架构鸿沟（G-01~G-08）及加盟实控人返利/钟表 SSSG 拖累洞察。

#### 核心决策与知识沉淀
1. **现行手工滚测四级传导模型实数基线（`FY27 6+6F`）**：
   - `1.0 中间表`（量价矩阵）：内地总 RSV **959.07 亿 RMB**（+2.0%），QTY **1,189.60 万件**（-11.2%），ASP **8,062 元**（+14.8%）。5 店龄：同店 **825.66 亿**（SSSG +8.1%，剔除 TF）、次新店 **30.61 亿**、新店 140 家 **13.30 亿**、闭店 745 家当月尾数 **3.42 亿**（关店前正常月留同店不回溯抹除）、翻新 541 家净增 **+5.21 亿**（停业 -8.17 亿 + 临时位 +2.15 亿 + 重开 +11.22 亿，平均增速 +21.76%）。
   - `2.0 级联利润表`（四通道 `flow_fromRSV / flow_fromREV / flow_plugin / flow_actual`）：全年 REV **713.47 亿**，NGP **161.93 亿 / 171.83 亿**（NGPM 22.70%）；后勤 `S2` 服务费 4.94 亿走 `flow_plugin`。
   - `3.0 Scorecard` & `4.0 重点系列表`：6 大系列占线下珠宝 49.65%（传承 309.06 亿、万相 58.13 亿[蚕食率 ~60%]、故宫 18.97 亿、传福 15.17 亿、传喜 9.55 亿、传颂 8.87 亿）。
   - **金价比价传导**：金价急涨未调价时，一口价 `R` 折算克价与计重 `F` 克价比值下探至 **1.2 倍**，显著拉高定价黄金性价比与调价前“逼单效应”。
   - **拆店闭环**：地区目标表必须在 `Check` 页实现 18 行矩阵差额 100% 归零。
2. **手工滚测 vs AI SF 8 大架构鸿沟（`G-01` 至 `G-08`）**：Baseline 历史异动清洗防重、粗总额自动下拆引擎、双店号（源行号串联历史 vs 最新行号映射属性）、翻新店第 13–18 月增速回落衰减、REV 手工 Plug 留在 PT、按日权重跨月周桥接、电商并表接口预留、拆店库存参考边界。
3. **Anita & 张晶后半场管理洞察**：9 月下半月 `F` 类策略性回仓拖累临界加盟商返利达标，且“按实控人汇总考核”导致未达标大商旗下 ~30% 达标盈利单店被连坐；钟表（100% 直营）拉低直营整体 SSSG 约 **2.0–2.7 pct**，分析珠宝直营同店须单独剔除钟表。

### [09] Follow-up list for Elsie

- **创建时间**：`2026-10-22 07:41:41`
- **归属模块**：`Cross-Project Governance (Elsie Tracker)`
- **核心摘要**：维护 Elsie 跨项目跟进清单原生 OOXML 样式克隆与五端同步至 V8.2（11 项未关闭），并于 12/07 按指令暂停每日定时自动更新。

#### 核心决策与知识沉淀
- 固化 **OOXML 原生样式克隆铁律**（Arial、`#CA001B` 表头、`showGridLines=0`、冻结 `C7`、D/E 列条件格式标签、`COUNTIFS` 汇总栏、严禁 `libreoffice --convert-to xlsx` 重写）及**未经书面闭环凭证绝不自动改 Completed** 治理红线。
- 截至 **V8.2（2026-12-07 晨）**：完整收录 11 项跨项目重点（AI SF 架构/KPI、意臣驻场与 WBS 暂缓锁版、PT 44 项清零与 Entity 改名、CAPEX Funds Centre 盘点、DSC 港澳海外与 SteerCo、三系统 12/07–08 集成、Novus HKD 40K T&M 双签、三方答复校验、General-1/2 复测归档、Dry Run 分工与蔡鲲 Store Code、人名与 GitHub/NotebookLM 同步），随后按 Sampson 指令暂停每日自动触发。

### [10] 记忆吸收方法研究

- **创建时间**：`2026-10-22 22:08:02`
- **归属模块**：`Cross-Project Early Baseline`
- **核心摘要**：解析 5 封早期核心邮件、DSC MFP 161 步测试计划与上传模板包，以及截至 2026-10-11 的《國內財務日報》YTD 渠道与区域实绩基准。

#### 核心决策与知识沉淀
2. **《國內財務日報》实绩快照基准（截至 `2026-10-11`，单位：百万 RMB）**：
   - **全年累计（YTD）全盘**：RSV **44,080**（同比 -0.8% / 同店 +4.0%；预算达标率 91.9% / 滚测达标率 98.8%）；REV **32,018**（+0.5%）；NGP **7,025**（-0.6%，NGPM **21.9%**）。
   - **YTD 分渠道**：直营 RSV **19,877.3**（+14.4%，NGPM **30.1%**）；加盟寄售 RSV **11,053.9**（-20.2%，NGPM **12.0%**）；加盟批发 RSV **13,149.2**（-0.5%，NGPM **12.4%**）。
   - **YTD 分区域 RSV**：北区 12,192、南区 11,116、东区 9,747、西区 5,614、电商 3,879（+27.7%）、钟表 1,479（-14.1%）。
   - **YTD 核心货类 RSV**：`F` 黄金 25,615（NGPM 17.2%）、`RU` 4,726（+64.2%，NGPM 34.8%）、`IF` 4,272（NGPM 8.1%）、`R` 4,119（-42.6%，NGPM 34.8%）、`A` 1,482、`M` 钟表 1,479；YTD 净关店 -272 家，寄售转批发累计 46 家。

### [11] 星巴克项目设计思路分析

- **创建时间**：`2026-10-30 08:55:11`
- **归属模块**：`Isolated Reference (SBUX SBX-001~105)`
〔涉及过往供应商的段落已排除〕

#### 核心决策与知识沉淀
〔涉及过往供应商的段落已排除〕
- **原始底表交叉复核补强的 5 项关键机制**：① 同月多基线路由表（`latest version` 二维表：跨年周预测与当年收官考核在 P9–P12 引用不同基线）；② 跨财年基准期（Base Year）三段式时间窗拼接；③ 财务报表分类与商品主数据跨层非对称映射及“进计算 vs 进报表”双标识；④ 因子归因拆解仅挂载在交易/件数（`txn/qty`）上，单价与营业日仅出总预测；⑤ 发布前异常极值拦截（负折扣、单价超同组历史最大值、可比/非可比口径跳变）。

### [12] 周大福AI销售预测需求调研

- **创建时间**：`2026-11-03 11:12:16`
- **归属模块**：`01 AI Sales Forecast (W1 Discovery)`
- **核心摘要**：输出 AI SF W1 首场 118 分钟调研双语纪要与业务逻辑手册 Word 文档，纠偏赵秋红 11/04 英文纪要 3 处笔误，确立假设「放法 A/B/C」与双 Dummy Store 解耦，并映射 SBX 6 项设计方案。

#### 核心决策与知识沉淀
1. **赵秋红 `11/04` 英文纪要 3 处偏差与 Sampson 正式回信纠偏**：
   - 纠偏意臣片面写“AI 仅出历史趋势线、新举措全放 PT”（重申假设边界按单逐项 TBD）；纠偏 `33-week` 笔误（实为 **13-week Outlook**）；纠偏 `watch targets allocated to regions`（实为线下珠宝拆四区，钟表单独给目标且 100% 直营）；指令意臣提交五类预测的**版本命名提案**并提前发访谈问卷。
2. **假设「放法 A/B/C」积木防重公式**：`预算 RSV = 基线（含常态活动）+ Σ 增量举措 − 蚕食`；逐项归入 **A. AI SF Driver**、**B. PT 高阶调整** 或 **C. 仅做历史清洗标签**，严防两处重复加计。
3. **两种同名 `Dummy Store` 彻底解耦**：① 吸收月拆周及整数 QTY 取整尾差的区域虚拟平衡节点（`is_dummy=1`，禁传 DSC）；② Frank 为未拿正式店号的未开新店赋的临时编码（`Dummy ID`）。
4. **跨项目调取 `SBX` 解答 6 大设计难题**：四段式版本编码+路由表、每周滚动双基准偏差诊断表、`SIM_` 沙盒前缀+禁用发布按钮、双闸门发布+按大区局部精准失效、角色阶段权威反转、日级权重桥+周节奏零和挪移。

### [14] 记忆吸收机制研究 (11-12 基线)

- **创建时间**：`2026-11-13 02:09:26`
- **归属模块**：`Cross-Platform Memory Migration`
- **核心摘要**：吸收 2026-11-12 版导出包（67 份文件），固化 6 类门店分模、高珠吊牌价 >10 万口径、PT Level Hierarchy、DSC 三阶段路线图与全局可下载交付铁律。

#### 核心决策与知识沉淀
- 固化 Ivy 拍板的 **6 类门店分模**（同店、次新、新店、闭店、翻新、经营模式转换；剔除老店新开与 Go dark）、高珠按**标价/吊牌价 > 10 万**划分、浏览器中英文模板日期格式差异预警（EN `09012026` vs CN `20260901`）、DSC 三阶段路线图（Phase 1 MFP/AP/DP → Phase 2 分货补货 → Phase 3 供应计划/MEIO）及**全项目在线文档均同步交付可下载 `.docx/.xlsx/.pptx` 铁律**。

### [15] 记忆吸收机制研究 (11-18 基线)

- **创建时间**：`2026-11-19 01:51:33`
- **归属模块**：`Cross-Platform Memory Migration`
- **核心摘要**：吸收 2026-11-18 版导出包（70 份文件），补齐 11/16–17 开关店/翻新、iStore 门店主数据、CTF Select 店型与新系列规划调研。

#### 核心决策与知识沉淀
- 补齐 `11/16–17` 专项调研：Norah 徐勤开关店/翻新调研（老店合并、`CTF Select` 下沉店形象）、唐小龙 iStore 门店主数据调研（经纬度缺口、关店会员推荐规则、山姆自提柜）、Chasel 黄文思新系列规划调研（万相蚕食评估与结构性 ASP 变化）及 Vivian `11/17` 正式签收 PT 建模里程碑。

### [17] 记忆吸收机制研究 (11-20 基线与折扣调研)

- **创建时间**：`2026-11-20 00:01:06`
- **归属模块**：`01 AI Sales Forecast & Glossary`
- **核心摘要**：吸收 claude-memory-2026-11-20.zip 与 11/19 四封邮件：补齐 1008 SOW 140 工作日试运行条款、26 货类字典、销售折扣调研（林效/邱明辉）与三系统三道 Gate。

#### 核心决策与知识沉淀
- **AI SF 合同考核条款（`1008 SOW`）**：140 个工作日试运行部署期、3 个月陪跑与 12 个月质保结构、全国 `>10%` 重大例外门槛。
- **11/19 销售与折扣数据调研（林效/邱明辉）**：日汇总流水无法直接识别单笔促销类型；促销规则表（可适用）与实际享折扣须分开；**会员积分兑换计入 RSV，严禁与商品降价混同**；`F99` 黄金回收与以旧换新待查关联口径；品牌牌价调整 vs 加盟批发价率调整须分开梳理。
- **DSC 线上成本率取值优先级**：计价类按销售成本率、定价类按入库成本率，均依次取 `近 1 月 → 近 3 月 → 业务分类`。

### [18] 附件文档英文演示文稿转换

- **创建时间**：`2026-11-20 00:09:54`
- **归属模块**：`05 Weekly Report Deliverable`
- **核心摘要**：将财务系统中文周报幻灯片无损转换为高管英文版 CTF_Finance_Systems_Weekly_EN_20261123.pptx（红灰母版 + Arial 字体）。

#### 核心决策与知识沉淀
- 验证并固化财务系统周报中文转英文 PPTX 交付标准：100% 保留周大福红灰视觉色板与排版结构，中文字体（微软雅黑）统一替换为 `Arial`，严格对齐 Yichen / Novus / o9 三供应商官方英文术语。

### [19] 记忆吸收机制研究 (11-21 完整交接包)

- **创建时间**：`2026-11-21 00:15:52`
- **归属模块**：`Cross-Platform Memory Migration`
- **核心摘要**：吸收 2026-11-21 完整项目交接包：纳入意臣 11/20 首版三系统数据流图、PT CAPEX 11/16 实测结论、底层逻辑默认双轨解读规则与星巴克 10 条隔离铁律。

#### 核心决策与知识沉淀
- **PT CAPEX 与脚本导航实测校正**：门店工程复杂拆分一期改线下拆好上传、IT OPEX 补期间摊销、权限按 CN/HKMO 分；月度 SSSG 走 `001_Store Planning`、Signature Collection 走 `018_Signature Collection`、NOP→NP 需关 Copy Formulas Mode 做 `Paste Values`。
- **长期输出双轨规则确立**：所有项目在正式交付物之外，默认同步提供中文「问题与需求的底层逻辑解读」，并将星巴克参考边界升级为 10 条隔离铁律与四段式引用法。

### [21] 记忆吸收机制研究 (AI SF Research Phase Review)

- **创建时间**：`2026-11-22 12:54:59`
- **归属模块**：`01 AI Sales Forecast`
- **核心摘要**：吸收 AI SF 29 页《Research Phase Review》阶段汇报与 W3 周报：沉淀 POC 量价分离/Direct 直测实证与手工表 T-01~T-14 / 规则 R-01~R-12。

#### 核心决策与知识沉淀
- **POC 建模实证**：**Direct 直测**较 Iterative 4–5 轮后 FA 高约 **10%**；**量价分离 `QTY × ASP`** 较直测 RSV 提升门店-月 FA **1–3 个百分点**；确立样本外回测准入清单与 **ABRS** 数据质量框架；确认库存仅用于历史缺货清洗、不入预测因子。

### [23] 项目演示文稿修订与整合

- **创建时间**：`2026-12-03 23:53:56`
- **归属模块**：`04 Project Connections`
- **核心摘要**：交叉复核三方核对表与目标态数据流 PPT，修正中文页漏项与门店损益残留，输出 CTF_Target_State_Flow_20261203_Final_v3.pptx 并增补 o9 AP* 依赖注释。

#### 核心决策与知识沉淀
- 揪出三方核对表中文页漏 `6.4` 行及 `16.2/Budget` 残留“门店损益”字样的出入（一二期明确无门店 P&L）；重写 `8.1` 节点表述并在图底增补 `o9 AP*` 依赖标星注释（后续由 Ivy 12/07 邮件最终锁定 AP 仅验 2 项相关性、绝不作销量硬上限）。

### [24] 会议记录分析与任务提取

- **创建时间**：`2026-12-07 07:57:02`
- **归属模块**：`02 Planning Tool (Training & SSO)`
- **核心摘要**：吸收 12/07 PT 终端用户培训计划会纪要，提炼 Ivy 交办 Sampson（4 项）与 Vivian（3 项）行动项、生产迁移加急与 IT 苗江 SSO 对接流程，并起草致 Vivian 的中英分版邮件。

#### 核心决策与知识沉淀
- **培训任务分工**：Sampson 负责 ① 出 1 页极简 6 步流程图、② 核定 ~20 名全量 License 参训名单、③ `12/18` 请假 1 天请 Vivian 代串讲新流程、④ 协助 Winnie 等英文答疑；Vivian 负责 `12/18` 开场串讲、与 Dennis 敲定 `Level` 拆 CN/HKMO 及 `What to Submit` 按重合度拆场顺序、安排新人前置 mini-training。

### [26] 项目简化流程图设计

- **创建时间**：`2026-12-08 13:42:26`
- **归属模块**：`02 Planning Tool (Simplified Flowchart Finalization)`
- **核心摘要**：设计 PT 端到端极简 6 步双泳道流程图，经 Vivian 12/08 审阅反馈（一期实际数由各市场提取上传）及 Sampson 最终定版（去 closed 限定词、加 e.g. Dec actuals 举例），输出中英双版 PPTX 与培训口播稿。

#### 核心决策与知识沉淀
- **重大口径修正与最终定版（2026-12-08）**：
  - 经 **Vivian Teams 审阅指正**：Phase 1（在 Phase 2 与 Lucanet 自动数据集成上线前），因管理报表实际数分散在多系统需线下提取计算，且 Novus 运维合同（24 人天/年）与集团 FP&A 均不代传市场实际数，**第 6 步 `6. Actualize (Upload)` 必须归在各市场泳道（`Market & Function FP&A`）**，由各市场提取并上传实际数，再由 HQ `Lock & Roll Cycle`。
  - **Sampson 最终措辞定稿**：去掉 `closed`（“已关账”）硬性限定词，统一采用 **`Extract & upload actuals (e.g. Dec)`** / **`一期各市场提取并上传实际数（如 12 月），二期自动集成`** 举例口径，兼容 Prelim 闪报与正式月结场景，中英双版 PPTX 及备注串讲稿已 100% 对齐定稿。

## 历史需求和工作指示

### Planning Tool Phase 2 user requirements collection lists

> 帮我创建一个planning tool phase 2 的用户需求收集list( 和phase 1无关，只和phase 2有关），格式可以仿照参考tracking list for Sampson & Elsie的，因为是这样的，你有planning tool项目的记忆，目前我们在聊phase1的时候，用户提出了很多phase2的需求，所以我需要你每天可以基于我投喂给你的资料，会议记录，各种文件可与自动识别到phase 2的需求，需要你每天下午5点后定时自动执行

### AI SF user requirement collection lists

> 帮我创建一个AI Sales Forecast 的用户需求收集list(格式可以仿照参考tracking list for Sampson & Elsie的，因为是这样的，你有AI Sales Forecast

> 昨天的planning tool的会议纪要上ivy有提到一点，需要把我截图上的补充到AI SF user requirement

### 吸收记忆更新

> 随同附件 ⸱ `D09-S051` Sales Forecast Project Weekly Report - Nov 30 - Dec 4_ 2026.msg（入库日期 2026-12-07）

### 起草英文邮件

> 帮我起草一封简单的英文邮件，需要收集大家的expectation for ICC FY28 Budget, 同时请你也结合项目经验和scope，帮我构思一下AI SF project phase 2 的建议scope和维度等等

### 映射复核总表

> 附件1的J列是最新的P&L,附件2是财务提供的P&L FY26的actual,需要将这个实际数据映射到附件1的J列对应的template，请你帮识别有哪些是无法一一映射对应的（可以拿 Total来举例），然后在附件2创建一个新的sheet 叫total New,按照新的tempate的格式，把FY26 total

### 复核Vendor测试脚本

> 附件1是vendor最终的capex UAT scenarios scipts， 附件2，3是之前提出的要求，请帮我交叉复核一遍，看看vendor是否有遗漏的

### 映射不可对应项

> 请你在fy26actual里面新创建一个sheet 叫 CN cashflow (new) ,按照新的tempate的格式，把FY26 CN cashflow的数据mapping进去，不确定部分进行highlight

### 起草邮件议程计划群

> 请你结合所有项目的记忆，帮我起草一封邮件给ivy和vivian,重点帮我 list out the topics & schedule，我想先从ivy获得她的想法和建议，然后再去和xin hong （AI SF PM)和sun fang yu (DSC PM)去沟通

### 梳理周大福业务概念

> 请你扫描所有的项目记忆和周大福的业务逻辑，帮我详细梳理周大福相关的所有基础概念定义和逻辑（比如什么叫同店，新店，sssg, 次新店等等）

### Accuracy Session

> 选用模型已纳入主要业务驱动因素、且未经 FP&A 手工调整的预测版本，与同一批门店、同一期间的实际 RSV 比较，并剔除新开、关闭及翻新门店的影响。实际销售已包含促销和新品上市的影响，采用这一版本可使预测与实际销售的比较口径更一致。滚动评估用于支持下一季度预测及门店指标分配（RMIP），模型运行频率待定。 翻译英文

### 吸收记忆更新

> 随同附件 ⸱ `D09-S004` RE_ 【Meeting Minutes】_ SalesForecast_DSC_Planningtool三系统集成对接技术讨论.msg（入库日期 2026-12-09）

### 英文邮件撰写

> 这句话请你帮我委婉的帮我表达 all about data integration, actually, ICC should take the lead

### Warmup会议中文介绍

> 因为三个系统后续会涉及销售预测、财务目标和库存数据的衔接，我们想先听听大家有哪些问题需要另外两个团队澄清，以及正式讨论前需要准备

> **AI Sales Forecast** 的合作伙伴是 Yichen。周大福这边由 ICC 的新洪和财务的 Vivian 共同担任项目经理，项目 Sponsor 是 Bo Gor 和 Jun Yeh。  sponsor 缺少了 Ivy

> 接下来先请 Yichen 的同事简单介绍一下今天参会的成员和各自的分工，然后请 Novus 和 o9 的同事依次介绍。这句话也不用了

### 起草英文邮件

> 请你结合项目的会议记忆，帮我起草一封简单的英文邮件，我想和vivian，dennis聊一下UAT 的重测plan

### 梳理Vivian事项

> 请你分别帮我准备中英版本的话术，我需要在teams询问每一个UAT test user

### 优化流程图建议

> 流程图里面的 market  /Chanel 具体指什么，为什么这么写

### 起草成功标准

> 关于会上聊的capex，哪些是in scope,哪些tbd的

> 如线上提交不可行，由 Ivy 决定是否采用线下处理或 CAPEX 单独并行 翻译英文

### 生成周报PPT

> 把 AI Sales forecast 当前的进度仿照之前 Claude 所生成的周大福 风格生成一页 ppt

> 描述看起来怪怪的，有点AI味，请你结合我实际的工作内容，进行调整，比如像planning tool,本周已经完成Capex的Sign off, AI SF已经完成对accuracy的内部初步对齐，我不需要你给vivian看我们举行了多少多少场会议，这个意义不大

> 重点就是举行12月3号的三方会谈

### 会议对齐与下一步

> 11 月 27 日已与伍琦团队确认，**CAPEX 一期沿用现有方案，大部分新增需求留待二期评估。一期当前需要业务补充确认的是 IT CAPEX 四笔付款的默认时点。**  结合简单的next step 写一封简单的英文邮件

### 撰写中英文邮件

> 并核对零售库存周转是否使用零售 COGS。会上我们也会和 Dennis 一起核对仓库的周转计算。加上你在集团层面录入的金价影响调整数. 这两句不用

### 复核Dry Run安排

> 基于你这之前的项目的记忆，帮我复核一下，截图附件这么安排 dry run 是否合理

### 三方会议安排翻译

> 其实涉及version control的部分会结合yichen的调研，主要解决version control 的统一的name logic, version control的process logic,结合之前yichen的proposal来做为start point. 涉及lead time,会让DSC的孙方雨基于renbo上次会上所提议的来介绍一下DSC lead time的现状，同时也从Aaron和anita收集当前现在的current practice的lead time,明

> 财务这边，Aaron 已提供滚动预测日历，我们会再和 Anita 核实业务复核所需的时间 这句话改成 同时我们已经整理了 Aaron 和 Anita 提供的 FP&A 现行滚测日历与关键节点，并准备了一张高层级耗时填报模板

### Teams群目的说明

> 请按照vivian的意思，我会建一个teams group for dry run. 等我拉了群以后，请帮我简单用中英文给大家brief一下这个群的purpose(分中英文）

### 撰写中英邮件

> 请帮我简单的写一封英文邮件来过一下12/08的session 2的思路 （主要是过version control 和 lead time)，大致意思是在12/03的check list基础上，version control会让3个vendor就该对应的data flow来确认是否有version control,如果有的话，是否有统一的version name logic可以让其他vendor的系统识别 ,涉及到lead time的环节会基于12/3 renbo提出的要求让 sun fang yi来讲一下当前DSC的各环节lead time，之后在我的check list的基础上，会上统一收集各vendor对应各数据data flow节点的预估lead time,最终会和管理层所期待的以及现状的时间来比对，看是否满足预期，请你大致围绕上面的意思帮

### RMIP

> 基于vendors的问题和以及项目SBUX rmip的经验，看看有什么好的insights可以分享给到yichen

### 中英邮件请求签署

> , but must be completed before the Dry Run. 这句话不需要

### 解释445零售周日历

> 以及流程图的fund centre/ cost centre有什么区别 请你在详细的帮我拆解

## 按月查阅项目记录

### 2026-12

**2026-12-09**

> 新增重点：九条三系统技术链路、API／OSS 待核事项，以及 AI SF 与 DSC 共用 o9 单租户的五项治理风险。

**2026-12-09**

> 基于三家供应商在会上提供的技术层面耗时，我们与 Ivy 和 Anita 对照现行 FP&A 滚动预测日历，共同拟定了端到端建议排期……

**2026-12-09**

> 各位好，感谢大家参加 12 月 8 日的第二场三方数据集成对齐会……

**2026-12-09**

> 与 Ivy、Anita 对照现行滚测及年度预算日历，复核业务审阅与修改窗口，再

**2026-12-09**

> Attachment 2 – Lead Time…worked with Ivy and Anita…proposed end-to-end schedule…We would appreciate all three vendors reviewing and confirming the feasibility…

**2026-12-09**

> Attachment 2 – Lead Time Based on the technical lead times provided by the three vendors… worked with Ivy and Anita…

**2026-12-09**

> Attachment 1 – Version Control…Prepared by Yichen and aligned with all parties…

**2026-12-09**

> Attachment 1 – Version Control Prepared by Yichen and aligned with all parties during the meeting…

**2026-12-08**

> 集团评审时若要求改预测，相关市场要重提，集团再合并。预测定稿后若只是补入12月实际数，集团可以沿用已提交的9+3，市场就省去再填、再交一整份Excel。

**2026-12-08**

> 新版 Excel 已保留原有六个页签和历史财务日历。`Lead Time Input` … I–K 列是三家供应商的系统耗时，L 列是财务复核窗口和交付截点。

**2026-12-08**

> 待办：三家供应商工时仍为空；统一版本命名、Gate 1 锁版权限、o9 T+1 归属、预算是否需提前预跑及过渡流程仍待会议确认。

**2026-12-08**

> 已按 Ivy 在 12 月 7 日培训筹备会上的要求，把附件 1 简化成一页可编辑的英文流程图

**2026-12-08**

> 已按 Ivy … 要求，把附件 1 简化成**一页可编辑的英文流程图**……

**2026-12-08**

> AI SF 10.1（下发实体门店周目标）→ DSC o9 12.2（制定执行计划并测算买货预算）

**2026-12-08**

> AI SF 10.1…→ DSC o9 12.2…

**2026-12-08**

> 2027 年 2 月 3 日列为 Sonia／Kent 审阅 FY28 预算…

**2026-12-08**

> 12 月 8 日晚新增的《版本管理说明》已整理进项目记忆，并已推送到公开仓库…commit `1ed7b58`

**2026-12-08**

> 12 月 8 日三方会后的 3 份记忆已推送到公开仓库 `ctf-project-archive` 的 `main`

**2026-12-08**

> **滚测耗时及交付。** …**自然月 9 日下班前，向 Caroline 团队提供一版汇总 Topline，供 OTB 使用。** 此后，门店拆分及区总复核可与 P&L 编制并行。

**2026-12-08**

> **COGS 与月末库存。** Planning Tool 按自然月提供 COGS，供 DSC 参考。o9 按计划月展示时会注明口径差异。财务需要的是**自然月最后一天**的预计库存，例如 1 月 31 日及 2 月 28 日。

**2026-12-07**

> 若 P&L 和费用由同一批同事负责，可将两场相邻安排。

**2026-12-07**

> 核查至 12/7：检索窗口为 11/23–12/7，已读相关培训转写、AP 回复及 DSC 进展原文。音频、完整历史及部分资料仍未覆盖，完整成功核查截止未推进。

**2026-12-07**

> 我 12 月 18 日可能休假，Ivy 请我和你确认：你当天方便在介绍项目背景后，带 FP&A 走一遍预测提交流程吗？

**2026-12-07**

> 建议群名用 **Planning Tool Phase 1 – Dry Run Support**。

**2026-12-07**

> 已更新原文件：新增 0 项、更新 4 项……核查至 12/7：检索窗口为 11/23–12/7，已读相关培训转写、AP 回复及 DSC 进展原文。音频、完整历史及部分资料仍未覆盖……

**2026-12-07**

> 如集团要求调整预测，市场仍需修改后重提；如果只是补入 12 月实际数，集团可以直接更新已提交的 9+3，市场无需再交一整份 Excel。

**2026-12-07**

> 共享主档 v148 已收录下午的培训安排、12 月 8 日三方会的耗时表和零售日历样本。

**2026-12-07**

> 两项标为 At Risk。WBS 实绩 50%，原计划 100%，仍待 ICC 与 Finance 确认。o9 环境实绩 50%，已取得账号，配置、数据视图和跨租户共享仍待核实。

**2026-12-07**

> We’ve also pulled together the current FP&A rolling forecast calendar and key milestones shared by Aaron and Anita, and prepared a high-level template for lead-time estimates.

**2026-12-07**

> Version control — We’ll use Yichen’s findings and earlier proposal...

**2026-12-07**

> Planning Tool 用户培训｜12 月 7 日会议要点及 12 月 18 日安排

**2026-12-07**

> Parallel run and interim arrangements — If AI Sales Forecast is ready ahead of Planning Tool Phase 2...

**2026-12-07**

> Karen’s Topline review on 9 December and Sonia and Kent’s full forecast review

**2026-12-07**

> Ivy 特别想让你用 9+3 讲清一个区别……如果只是后来取得了 12 月实际数，集团可以在已提交的 9+3 上更新，市场无需为此重填、重交整份 Excel。

**2026-12-07**

> If the only update is to bring in December actuals, Group can update the existing 9+3 submission without asking markets for another Excel workbook.

**2026-12-07**

> Hi Ivy，明天（12 月 8 日）下午 2–6 点，我们会沿用 12 月 3 日三方确认的数据流程，和意臣、Novus、o9 先讨论版本控制，再核对各环节耗时和过渡安排。

**2026-12-07**

> Hi Ivy，明天（12 月 8 日）下午 2–6 点……1. 版本控制……2. 各环节耗时……3. 并行及过渡安排……

**2026-12-07**

> Hi Ivy, tomorrow’s session with Yichen, Novus and o9 runs from 2 to 6 pm...

**2026-12-07**

> Dry Run Teams group is already available for users to raise questions directly with Novus.

**2026-12-07**

> Aaron 和 Anita 提供的 FP&A 现行滚测日历与关键节点

**2026-12-07**

> Aaron 原回信…确认本轮 9+3F：12/7 中午市场交 Topline、12/9 Karen 审 Topline、12/18 Sonia／Kent 审完整预测。

**2026-12-07**

> 12/7–9培训计划、简化流程图、管理层Style

**2026-12-07**

> 12 月 8 日拟讨论版本控制、发布及各环节耗时。

**2026-12-07**

> 12 月 8 日三方会：优化表已将流程拆成 18 项活动，三家供应商尚未填报预计耗时。

**2026-12-07**

> 12 月 7 日向集团报 RSV／REV，9 日另报 NGP；9 日也是 Karen 审阅集团 Topline 的日期。

**2026-12-07**

> **中文** 大家好！建这个群是为了方便大家在 Planning Tool Dry Run 期间直接联系 Novus 团队……

**2026-12-07**

> **English** Hi everyone! I’ve set up this chat so you can reach the Novus team during the Planning Tool Dry Run…..

**2026-12-06**

> 新增记录包括 Lucanet Actual 的来源与粒度，以及 Cost Centre→Funds Centre 的映射、共享池拆分和维护责任边界。

**2026-12-05**

> 为准备周二下午与三家供应商的讨论，想请你们在周一上午帮忙确认两点：... 每个环节通常需要预留多长时间？... 上月的实际零售值（RSV）通常在次月第几天可以拿到？... 12月8日（周二）下午的这场会议，两位是否都方便参加？

**2026-12-05**

> 下个工作窗口的小实验（Sampson，12/7）：用 Rita／Anita、Aaron 的回覆，在原表先倒排一条 Topline。

**2026-12-05**

> Ahead of Tuesday afternoon’s session with the three vendors, could you please share your input on two timing questions by Monday morning?... When are the previous month’s RSV actuals usually available?... Could you also let me know whether you’ll each be able to join the session on Tuesday afternoon, 8 Dec?

**2026-12-05**

> 12/8 三方会…Rita／Anita 给上月实际零售额（RSV）…Aaron 给 Topline 和最终预测各自与 Karen 的评审节点…

**2026-12-05**

> **主题：12月8日三方会议（第二场）｜确认复核用时及参会安排** Rita、Anita，你们好，... 另外，也想确认一下，12月8日（周二）下午的这场会议，两位是否都方便参加？

**2026-12-04**

> 流程图的主箭头确实是 AI SF 10.1「Send store targets」→ DSC o9 12.2「Build execution plan & OTB」。

**2026-12-04**

> 建议 Finance 同意意臣按 2027 年 1 月 11 日提交蓝图初稿和原型，暂缓确认整份 WBS 为正式基线。

**2026-12-04**

> 已将 12 月 4 日 AI Sales Forecast 模型讨论纳入[共享项目记忆 v132]…财务明确提出每个大区设置一个 Dummy Store…月内净额归零。

**2026-12-04**

> 三家供应商已对齐全部 33 个节点的业务流程方向

**2026-12-04**

> SSO…does not block UAT sign-off

**2026-12-04**

> SBUX 的 RMIP…保留每家店原有的预测，再分配大区目标与预测之间的差额。

**2026-12-04**

> Ivy, on behalf of FP&A, and Lydia, on behalf of ICC, to confirm Planning Tool Phase 1 UAT sign-off by replying to this email

**2026-12-04**

> Following the UAT sign-off meeting on 4 December…

**2026-12-04**

> Following Ren Bo’s request on 3 Dec… ask Sun Fangyu to walk us through how long each stage of the DSC process takes today.

**2026-12-04**

> AI SF：采用12月2日对齐版计划，区分2027年9月17日首批部署、11月19日稳定确认及12月8日最终验收，均保留待书面确认限定。

**2026-12-04**

> AI SF…按 4-4-5 零售周…按货类和自然月汇总

**2026-12-04**

> AI SF 10.1（下发门店周目标）→ DSC o9 12.2（制定执行计划并测算买货预算）

**2026-12-04**

> 10.3（按货类计算月度销售成本）…11.1（向 o9 提供月度货类销售成本）

**2026-12-04**

> **Version control (14:00–16:00)**

**2026-12-04**

> **Subject: 8 Dec Three-Vendor Session 2 | Version Control and Lead Times**

**2026-12-03**

> 请复核各自负责范围内的 UAT 测试结果……请在下次会议前回复，明确是否同意签收一期 UAT。

**2026-12-03**

> 编预算时…看的是 Cost Centre（成本中心）。发起采购时，SAP 要知道…看的是 Funds Centre（资金中心）。

**2026-12-03**

> 本轮已整理并校验新增 1 项、更新 5 项，共 23 项，但写回失败……新增 P2-023：P&L 与库存 COGS 衔接及对账……需 Sampson 确认 P2-007 门店／区域 P&L 的范围冲突。部分音频、MSG、MPP 未能读取……

**2026-12-03**

> 新增内容涵盖：12月3日三方会终版会前口径、系统边界与未决项、Cost Centre／Funds Centre、Market／Channel、财历对账，以及 DSC 牌面价法与成本价法回测。

**2026-12-03**

> 已将意臣的门店调整与 Dummy Store 纪要纳入[共享项目记忆 v126]…改用新基线 B 时…重算差额 `T−B`…Dummy Store…按月抵回为零，不下发 DSC。

**2026-12-03**

> 今晚优先核对三方会 Session 1 的原始记录和预算系统 UAT 的签核边界。会前手册和议程只作对照，不当作会后决议。

**2026-12-03**

> 三方对齐事项 … 意臣生成多个预测情景，FP&A 在 Power BI 选定一版基线交给 Planning Tool。管理层确认调整后的目标后，Novus 将**批准目标减去所选基线的差额（Delta）**回传意臣。

**2026-12-03**

> 三方对齐了业务分工，接口还没签；Planning Tool一期也未整体签核。

**2026-12-03**

> Session 1 的核心共识是，财务在 Planning Tool 确定销售总目标，意臣把目标分到门店，o9 据此编制商品及买货计划，再把库存结果交回财务。

**2026-12-03**

> Planning Tool 一期尚未正式 UAT 签收

**2026-12-03**

> PT 按成本中心输出、SAP S/4 按资金中心控制…具体哪些编码对应、在哪一端转换、由谁维护，仍是待确认项。

**2026-12-03**

> Once UAT is signed off, the current design will be frozen.

**2026-12-03**

> Ivy 也要求二期做一张可对账的桥，把损益表销售成本和库存周转用的货品成本连起来。

**2026-12-03**

> Cost Centre（成本中心）回答‘这笔费用归谁承担？’；Funds Centre（资金中心）回答‘这笔支出要检查谁的可用预算？’

**2026-12-03**

> **reply before our next meeting to confirm whether you sign off on Phase 1 UAT**

**2026-12-03**

> **Subject: Planning Tool Phase 1 UAT – Sign-off Confirmation**

**2026-12-02**

> 这条 Dummy 记录代表一家将来会开业的店，还是代表一笔暂时没有落到真实门店的调整？

**2026-12-02**

> 截至 12 月 2 日，31 项 UAT 问题中已关闭 29 项

**2026-12-02**

> 已更新原主表：新增 0 项，更新 2 项（P2-008、P2-017）……补充 DSC 汇总目标传输及 AI 基线切换对账要求……待 Sampson 确认：COGS 明细需求的原始依据、资金中心映射归属。

**2026-12-02**

> 先核对 Vault 规则和昨天的复盘…UAT 签收…

**2026-12-02**

> 今晚优先核对三方会 Session 1 的原始记录和预算系统 UAT 的签核边界。

**2026-12-02**

> 仅用于 AI 内部平衡、不计门店数、不进入基线、不下发 DSC

**2026-12-02**

> RMIP 的分配逻辑可以理解为：先确定哪家店可以分，再计算每家店分多少，最后核对门店加起来是否等于财务批准的目标。

**2026-12-01**

> 跨项目共享记忆（v123）补入 Planning Tool UAT 下午复核结果。31 条记录中，27 条标为已修复、3 条待复核、1 条进行中，整体签收仍待确认。也补入了 12 月 3 日三方会新版议程及 19 条供应商问题的流程节点映射。

**2026-12-01**

> 新版三方会议程已把两家供应商的 19 条问题对应到流程节点。我会同时补录下午的 UAT 复测统计，并保留正式签收的待确认状态。GitHub 仓库仍为公开，未达到你指定的写入条件。

**2026-12-01**

> 我会把这次 9+3 Dry Run 的录音和纪要与已有排期对照，重点核实哪些安排已经明确、哪些还要等人或数据确认，再更新共享记忆。

**2026-12-01**

> 我们明天（12 月 2 日）开个短会，一起复测库存销售成本（COGS）的上传功能。Dennis，系统更新可以测试后，麻烦通知大家。

**2026-12-01**

> 已更新并回读核验 ChatGPT 中的 **3 份工作记忆**……AI SF 蓝图工作记忆补入原型预审、WBS 3.0 送审计划、o9 测试环境依赖，以及暂缓的会员 What-if。

**2026-12-01**

> 已更新[CTF 五项目共享工作记忆]，后续以 Vivian **12 月 1 日 09:15 的修订表**为准。- **演练日期**为 12 月 21、22、29 日。CAPEX 从 21 日开始，最晚 29 日完成。- **人员安排**更新为 Sampson 带 Winnie 做 ID Topline 和 P&L，沈娜负责 CN 库存，Aaron 代 Yetta 做费用模板及集团合并，Jay 排在 29 日做 BS／CF。邮件记录的是排期分工。**个人出席、具体时段和替补仍待确认**，已在记忆中注明。

**2026-12-01**

> 已将 AI Sales Forecast 第 3 次周会纪要及 WBS 3.0 修订纳入[共享项目记忆 v111]。- **新版排期。** 2027 年首批生产部署改为 **9 月 17 日**，陪跑完成和最终验收随之顺延至 **11 月 19 日**和 **12 月 8 日**。附件还将今年「集成推送」的开始日从 12 月 14 日提前至 **12 月 3 日**，具体产出和依赖待确认。

**2026-12-01**

> 已吸收并合并至 v112……收录 Novus 11 项＋意臣 8 项会前问题……更新 Novus 参会安排：Andy、Dennis 参会，Issac 参与技术议题。

**2026-12-01**

> 已吸收两份逐字稿，更新至 **v114**，保留此前记录。重点记住：**UAT 尚未整体签收**，需完成复测、问题汇总及正式确认；**12/7 提交培训大纲**；12/18 培训、月底补训及上线公告分别按就

**2026-12-01**

> 各位同事好，经与新洪、方雨沟通，我们已就周四与意臣、Novus 和 o9 的会议安排达成一致。届时会以附件中的核对清单初稿为基础，分两部分讨论：**14:00–16:00｜确认数据流转。** … **16:00–18:00｜核对数据要求。** … 我们会在 **12月

**2026-12-01**

> Zoe and Shen Na, could you each test the upload for your market during the call? Vicky, please review the market results and the Group COGS total. If everything looks correct, could you please sign off on Inventory UAT?

**2026-12-01**

> Vivian 跟进与周报记忆（v6）补入培训安排、Aaron 主导的 9+3 Dry Run、盲改对账演练，以及 Karen 所需的四份 Excel 报表格式。

**2026-12-01**

> Vivian 与 Ivy 已确认，请 Frank 将 Planning Tool 的 **P&L、资产负债表、现金流量表和库存报表**连接到 Karen 惯用的 Excel 版式，供 FP&A 在 2027 年 1 月提交 FY28 预算时下载或刷新使用。Aaron 另明确，每月提交 Karen 的滚动预测 Excel，希望下载后几分钟内即可备妥。

**2026-12-01**

> Novus 已提交 11 项问题，并说明 Andy、Dennis 参会，Issac 参与技术集成议题；意臣提交了 8 项问题……

**2026-12-01**

> Let’s have a short call on 2 Dec to retest the Inventory COGS upload. Dennis, please let us know when the update is ready for testing.

**2026-12-01**

> If the retest results are as expected, could you please confirm your sign-off on Inventory UAT?

**2026-12-01**

> Hi all, Following our discussion with Xin Hong and Fangyu, we agreed to use the attached draft checklist to guide Thursday’s workshop with Yichen, Novus and o9. We’ll cover two topics over the afternoon: **14:00–16:00 | Confirm the data flow.** … **16:00–18:00 | Review the data requirements.** … We’ll walk through the draft together at our **CTF internal meeting on Wednesday morning, 2 December**, and incorporate your feedback before sharing the updated checklist with all three vendors later that day. Best regards, Sampson

**2026-12-01**

> 6 份 Issue Log 共 31 条：27 条标为 Fixed，3 条待复核，1 条仍在处理。Vivian 重点关注的两项中，Jay 已核对集团现金汇兑调整；库存周转成本仍需验证取数口径并复测。页面按模块和提报人列出问题、状态及 Novus 的处理说明。全部 31 条记录的原表行号和逐项反馈保留在演讲者备注中。

**2026-12-01**

> - **蓝图与设计。** 1 月 11 日仍拟交首版蓝图及原型，用模拟数据展示录入和交互。2 月 19 日蓝图确认、2 月 26 日设计确认仍为拟议节点，Ivy 提出的额外缓冲尚未排入。- **12 月 2 日待对齐。** WBS 仍为送审版。试运行与陪跑各自的三个月起止、

**2026-12-01**

> **目前四份报表中，三份已有格式样板。** Aaron 已提供 7+5F P&L 定稿，Jay 已提供资产负债表和现金流量表的最新格式。库存报表样板仍待补充，Frank 的模板搭建及刷新验证也待确认。

**2026-12-01**

> **主题：Planning Tool｜12 月 2 日库存 UAT 复测及签核**

**2026-12-01**

> **Subject: Planning Tool | Inventory UAT Retest and Sign-off – 2 Dec**

### 2026-11

**2026-11-30**

> 已更新[共享项目记忆 v109]。- **WBS 与蓝图。** Ivy 希望先看假设如何录入、BI 结果如何呈现，允许用假数据做原型。**2027 年 2 月 19 日蓝图确认、2 月 26 日设计确认**仍为供应商拟议节点。Ivy 提醒一周返工缓冲偏紧，建议再留一周。

**2026-11-30**

> 各位好，想邀请大家在 12 月 1 日用 30 分钟，一起确认 FY27 9+3 滚动预测导入 Workday 时，Department Code 应如何填写。……谢谢大家，Sampson

**2026-11-30**

> Ivy，我想用一份市场提交的 9+3 预测，带您走一遍一期 Planning Tool 怎么配合现有的财务日历。我们从市场交数开始，看您和 Karen 在每一轮分别审什么、如果要求改数会交回给谁，以及最后哪一版会成为 FY28 预算的比较基准。

**2026-11-30**

> Hi all, I’d like to set aside 30 minutes on 1 December to agree on how we should use the Department Code field when uploading the FY27 9+3 rolling forecast into Workday.……Thanks, Sampson

**2026-11-29**

> 纪要里有三处需要保留边界：门店场景是否一期交付、Planning Tool 与 AI SF 的假设入口，以及固定假设回测如何与既有准确率评价并用。我会按已有书面口径标注这些待确认项。

**2026-11-29**

> 我的判断是：可以按 1 月 11 日交付蓝图初稿和 Demo 推进，但暂不建议 Finance 签认整版时间线。修订版已经回应 Ivy 的两项要求：把财务蓝图签核目标从 1 月 21 日移到春节后的 2 月 19 日，并在开发阶段写入每一至两周一次 Demo。

**2026-11-29**

> 已核出几处会影响后续汇报的差异。Google 包把 Planning Tool 二期需求记为 18 项，现行主表已有 22 项。11 月 29 日英文周报也明确区分了 CAPEX 一期已签收和整体 UAT 仍在复测。我会把日期、适用范围和原件依据一起写入共享记忆。

**2026-11-29**

> 已找到 11 月 29 日更新的五项目共享记忆 v105，并与中英文周报交叉核对。新版会明确写出三个不同的状态：Planning Tool 一期 CAPEX 已签收，其他模块仍待复测；AI Sales Forecast 的准确率口径已在内部初步对齐；DSC 的书面认可限于内地一期问题的处理结果。

**2026-11-29**

> 已将 11 月 27 日 What-if 纪要和意臣 W4 周报纳入共享项目记忆 v105。交叉复核后，重点保留了四个判断。场景优先级：金价优先，按逐月假设测算各货类的 Qty、ASP 和 RSV；促销一期聚焦全国性活动；开关店及翻新的 What-if 先预留设计，是否纳入一期取决于清单导入和重跑方案；独立会员情景暂按二期方向记录。系统分工：意臣提出由 Planning Tool 录入假设、AI SF 计算和展示；此前三方书面口径是两套系统分别试算。已把具体假设入口

**2026-11-29**

> 修订版已经把蓝图初稿和 Demo 放在 1 月 11 日，也写入了开发期每一至两周演示。更值得在明天会上追问的是验收：明细把 9 月 16 日列为首批部署、12 月 7 日列为终验，里程碑页却把 12 月 7 日写成试运行启动。我正在把这些日期与 10 月 8 日 SOW 的试运行和陪跑条款对齐。

**2026-11-29**

> 五项目共享工作记忆 v114：衔接 Google 跨项目记忆与历史决定，补齐 CAPEX 签收范围、实际数上传口径、A&P 部门分组及三方会待办；AI Sales Forecast 蓝图记忆 v3：更新 What-if 验证要求、门店调整与 Dummy Store 案例，以及 RMIP 专题准备；Vivian 周报与跟进记忆 v4：按实际成果汇报进度，明确一期 CAPEX 签收与整体 UAT 的区别，将 12 月 3 日三方会列为下周重点。

**2026-11-29**

> Planning Tool — CAPEX 已完成 Sign-off…下周跟进其余模块复测及整体 UAT 签收。

**2026-11-27**

> 细化门店调整、RMIP权重、专题安排及外部因子、30%阈值的证据差异

**2026-11-27**

> 库存周转只在 Total Store Type 层计算，Retail 取各市场的 Wholesale COGS，仍待业务重测。

**2026-11-27**

> We reviewed all CAPEX UAT feedback with Wu Qi and the team and agreed on the next steps for each item.

**2026-11-27**

> We agreed to keep the current CAPEX setup for Phase 1 and review most of the new requests in Phase 2.

**2026-11-27**

> Thank you for today’s discussion. We reviewed all CAPEX UAT feedback together and agreed on the next steps for each item. We will proceed with the current CAPEX setup for Phase 1. **For most of the new requests, the only action at this stage is to record them for assessment in Phase 2.**

**2026-11-27**

> Subject: [AI SF Requirements Discovery] Store Lifecycle and Forecast Adjustment Rules; Dear all, Following Yichen’s proposed discovery plan, we would like to invite you to a one-hour session on Wednesday, 2 December to discuss how forecast adjustments should be defined and applied across the store lifecycle. Objective: Agree on when a forecast adjustment is needed, at what level it should be applied, and how the rules should differ for new stores, renovations and changes in operating model. Proposed agenda: 1. Store lifecycle – Review three cases from the rolling forecast: a new store with limited sales history, a store trading from a temporary counter during renovation and reopening afterwards, and a store that changes operating model and receives a new store code. 2. Adjustment rules and levels – For each case, identify what the baseline forecast already captures, what FP&A may need to adjust, and whether the adjustment applies to an individual store, a region or another level. 3. Dummy Store and Adjustment Store – Clarify what Yichen means by each term, when each would be used, and how the amounts would flow into forecast totals without double counting. For Ivy’s guidance / confirmation: Confirm the scope of forecast adjustments and the level at which each should be applied. Confirm where new stores, renovated stores and stores that change operating model require

**2026-11-27**

> Subject: Planning Tool – A&P cost centre list

**2026-11-27**

> Subject: FY28 Department Budget – Estimated Project Travel Expenses

**2026-11-27**

> Subject: CAPEX UAT – Phase 1 Scope and Next Steps

**2026-11-27**

> DSC：回测差异核实仍是验收前提，未见后续上线批准回执。

**2026-11-27**

> DSC / o9｜回测差异会直接影响首批上线判断。

**2026-11-27**

> - **IT CAPEX payments** – Jingruo, please confirm with IT how many months after project start each of the four payments is typically due. Dennis will use these timings as the system defaults.

**2026-11-27**

> - **FY27 data upload** – CAPEX will follow the same upload requirements and schedule as the other FP&A teams. We expect to upload the preliminary FY27 9+3 forecast in late December for use as the comparison baseline for the FY28 budget. I’ll share the date once FP&A confirms it.

**2026-11-27**

> **Subject: CAPEX UAT Feedback and Next Steps**

**2026-11-27**

> **Subject — Planning Tool Phase 1 UAT – Please retest and confirm by 1 December** Hi all, Novus has updated the UAT issue log. Please open the **UAT Scripts** folder, review the comments and screenshots for your **Pending Review** items, and retest the relevant scenarios in **Workday Adaptive**. If the result is as expected, please change the status to **Fixed**. If further changes are needed, please change it to **On-Going** and describe the remaining issue in **column H**. By **Tuesday, 1 December**, please reply to Vivian and me to confirm that you have covered your assigned scripts and retested the issues you raised. Please flag anything still outstanding. If you need more time, please let us know when you expect to finish. Thanks, Sampson

**2026-11-26**

> 市场差异化假设、库存目标反馈周期、AI SF 周／月数据衔接

**2026-11-26**

> 已核实：11 月 26 日的会后邮件明确了 ICC 牵头，以及 11 月 27 日交名单、11 月 30 日交问题、12 月 2 日分享汇总的安排。两场内部占位邀请已发出；供应商待名单确认后加入。

**2026-11-26**

> 已在 Google 原稿上完成更新，并按 **11 月 26 日会议逐字稿**逐项复核。中英文版各一页，保留原稿的五个阶段和四条角色泳道。每一步都写明了**谁负责、做什么、完成后交给谁**。图中重点理顺了三处交接：1. **先确认门店与销售预测，再开放其余模板。** 市场上传后，下载数据与底稿核对并确认。管理员锁数，集团 FP&A 复核，再依次交 Ivy、Karen 审阅。2. **明确集团何时完成净利润。** Ivy 审阅合并后的市场损益时，集团可同步处理抵销和调整。交 Karen 审阅完整损益前，必须完成从经营净利润（NOP）到净利润（NP）的测算。3. **收到改数意见才走红色虚线。** 管理员复制锁定版，仅开放受影响范围。市场修改、核对并确认后，管理员重锁，集团重新合并，交回提出意见的审阅人。Karen 确认后才建立高管审阅版，待 Kent、

**2026-11-26**

> Please use Column C for the Department code… Column B… without creating a parent-child hierarchy… Store CAPEX… does not use the Department field.

**2026-11-26**

> 11/26 三方会议 agenda 12/3、12/8 做成 Excel，Sampson 问如何提前布置作业

**2026-11-26**

> **三系统工作会。** **12 月 3 日**集中定流程、数据交接、粒度和归属，**12 月 8 日**讨论版本发布、各环节耗时、整合排期及过渡安排。Vivian 希望能在 3 日定下来的就当场定下来，需查证的再带到 8 日。

**2026-11-25**

> 已更新原主表：**新增 2 项、更新 2 项，共 18 项**。- 新增：P2-017 AI SF 趋势导入及批准调整回传；P2-018 CAPEX 滚动预测与实际数对比。- 更新：P2-002 全盘财务敏感性分析；P2-008 库存／OTB 集成细节。新增项均为候选／待评估。待确认：接口粒度、Gate 2 审批归属及 CAPEX 需求提出日期。3 份邮件正文读取失败，部分附件、音频等尚未完成核对，已记录待重试／续核。

**2026-11-25**

> 对于没有历史参照的全新品类，是否通过 Planning Tool 处理，留待集成讨论。

**2026-11-25**

> 大家下午好，我是周大福财务系统团队的 Sampson。谢谢大家抽时间参加今天的 warm-up meeting。我先简单介绍一下三个项目的团队。**AI Sales Forecast** 的合作伙伴是 Yichen。周大福这边由 ICC 的新洪和财务的 Vivian 共同担任项目经理，项目 Sponsor 是 Bo Gor、Jun Yeh 和 Ivy。**Planning Tool** 是我们的财务预算和滚动预测项目。Vivian 负责财务端的协调，实施伙伴是 Novus，平时主要由 Dennis 和我们对接。**DSC** 主要负责供应链规划和补货。周大福这边的项目经理是孙方雨，合作伙伴是 o9。Vivian，你这边有什么想补充的吗？其他同事也欢迎补充。

**2026-11-25**

> 各位好，…建议于 **12 月 1 日（周二）**召开一小时会议，讨论销售预测准确率及验收标准。…**讨论议程**…1. **准确率计算**…2. **回测与盲测**…3. **多次运行结果的一致性**…4. **预测版本及其他考核范围事项** 5. **其他验收标准**…谢谢，Sampson Sun

**2026-11-25**

> 下载 FY27 9+3 滚动预测端到端流程图（中文可编辑 PPT）［原附件链接略］　｜　查看单页预览［原附件链接略］

**2026-11-25**

> Xin Hong, as the focus is on data integration across the three systems, it would be helpful if ICC could guide the discussion on Monday. I’ll prepare the draft and bring the Finance inputs so we can work through any open points together before the vendor sessions.

**2026-11-25**

> Subject: [AI SF Requirements Discovery] Forecast Accuracy – Scoring and Test Plan

**2026-11-25**

> Subject: Planning Tool – Updated COA mapping for Professional Fees"

**2026-11-25**

> Subject: AI Sales Forecast Accuracy – Key Agreements and Next Steps

**2026-11-25**

> Subject: AI Sales Forecast Accuracy – 24 November Internal Alignment and Next Steps

**2026-11-25**

> Sampson，Ivy 让你画这张图，是因为 **UAT 已经逐个看过模块，但连她自己都还无法从头讲清楚：如果现在启动一轮 9+3，第一步谁做，做完以后谁接，直到最后怎样定稿。** 她希望在教用户、做 Dry Run 之前，财务团队先把这条流程讲通。她在 11 月 24 日会上说得很直接：“Who needs to do what before you can do something else.

**2026-11-25**

> I’ve attached a summary of the Phase 1 UAT feedback and the testers’ availability for retesting and the December dry run.

**2026-11-25**

> Could you please use the attached updated COA mapping to configure the Professional Fees template in the Planning Tool?

**2026-11-25**

> As confirmed with Yetta, I’ve updated the mapping so that audit fees are included under **Professional fees** in both **Selling and distribution costs** and **General and administrative expenses**, in line with the consolidated P&L.

**2026-11-25**

> **回测输入** 向模型提供历史金价、商品调价、重大促销及现有货类的新品上市信息……对于没有历史销售数据的全新货类，是否通过 Planning Tool 处理，将在系统集成讨论中确认。

**2026-11-25**

> **Subject: 30 Nov review ahead of the 3 and 8 Dec sessions** … map what each system sends and receives… Clarify when DSC and AI Sales Forecast need UAT… Xin Hong… lead that part… I’ll bring the Finance inputs…

**2026-11-25**

> **Forecast version and scope** Compare forecast retail sales value (RSV) with actual RSV for the same stores and period, excluding the impact of store openings, closures and renovations. Use the forecast generated after the model incorporates the main business drivers and before FP&A makes any manual adjustments. This provides a like-for-like comparison, as actual sales already reflect promotions and new product launches. The rolling assessment supports next-quarter forecasting and store target allocation (RMIP). The frequency of model runs is still to be confirmed.

**2026-11-24**

> 这版可以作为今天 Version Control 讨论的底稿。供应商已经用 `V0a`、`V1a` 和 `Final` 举例说明了预算和季度预测的迭代，但**最需要定清的是：AI 基线重跑后，财务调整怎么处理，以及哪个版本可以正式发布到下游。**

**2026-11-24**

> 已更新五项目共享工作记忆（v87）。Vivian 已将一期 Dry Run 范围草案发给 Dennis，仍待确认。草案拟纳入核心提交、集团合并、锁版及管理层报表；A&P、专业费明细及 CAPEX 列为尽力试测，100K 分段列在本轮演练范围外。门店 CAPEX 优先评估线上提交的可行性。如不可行，由 Ivy 决定改为线下处理，或安排 CAPEX 单独并行。

**2026-11-24**

> 如果只采纳中国内地未来三个月的金价假设，系统应据此建立新的 Adjusted 候选版，记录来源情景、采纳范围和后续人工调整。

**2026-11-24**

> We’ll spend most of the hour on the deck, walking through how data is expected to flow across AI Sales Forecast, Planning Tool and DSC, what each system will handle, and what the vendors should prepare for the proposed sessions on 3 and 8 December.

**2026-11-24**

> Vivian and I would like to walk you through the Planning Tool templates again and explain why they were designed this way. We’ll go over how to complete the key fields and address any questions your team has, including on the CAPEX inputs.

**2026-11-24**

> Subject: Planning Tool | UAT Retest Plan

**2026-11-24**

> Subject: AI Sales Forecast Version Control – Points for Discussion

**2026-11-24**

> Hi [名字]，想跟你确认两件事，方便我们安排 Planning Tool 的 UAT 重测和 12 月的 Dry Run。

**2026-11-24**

> Hi [Name], a quick check as we plan the Planning Tool UAT retests and the December dry run.

**2026-11-24**

> Hi Ivy, I’ve attached the deck for our 25 November warm-up with the three vendors, along with a one-page process flow. Vivian and I reviewed the flow together. It summarises the Excel you and Vivian put together earlier so the handoffs between systems are easier to follow. We’ll spend most of the hour on the deck, walking through how data is expected to flow across AI Sales Forecast, Planning Tool and DSC, what each system will handle, and what the vendors should prepare for the proposed sessions on 3 and 8 December. In the final 10–15 minutes, we’ll briefly introduce the one-page flow and share it afterwards for the vendors to review. We’ll ask them to come back on 3 December with feedback on whether the handoffs are feasible, any gaps or questions they see, and an initial estimate of how long their steps would take. I’d welcome any comments before the session. Best regards, Sampson

**2026-11-24**

> 2. **使用感受**：这次测试下来，你觉得 Planning Tool 用起来怎么样？有没有哪个步骤特别花时间，或者稍微改一下就能让操作更方便？

**2026-11-24**

> 1. **时间安排**：从本周到 12 月底，你有哪些已计划的休假？主要想确认你本周和下周哪些时段方便重测，以及 **12 月 21、22、29 日**这三天分别能否参加 Dry Run。这样 Dennis 可以配合你的时间，优先安排相关问题的修复。

**2026-11-24**

> 1. **Availability** — Do you have any leave planned between now and the end of December? It would help to know when you’re available to retest this week and next, and which of the three dry run dates (**21, 22 and 29 December**) you can attend. That will help Dennis prioritise fixes around your availability.

**2026-11-24**

> **Subject: Planning Tool Phase 1 | Follow-up Template Walkthrough**

**2026-11-23**

> 已核对 10 月 8 日版 SOW。全国 92% 和门店 85% 都是未来前三个月单月准确率的平均值。会上讨论的固定财季 95% 仍是提案，明天应先与 ICC 确认用哪一版预测、对哪一版 Actual，以及如何处理 Finance 的人工调整。

**2026-11-23**

> 在拟定的三个工作日内，实际负责 FY28 预算的同事能完成全部约定的核心提交，集团 FP&A 能对账、完成一次指定市场的更正重提，并从锁定版本生成供 Karen 审阅的 P&L 和 CFO Scorecard。

**2026-11-23**

> 会上有两层口径。按 Dennis 转述的 Andy／Novus 一期范围，只有 Store CAPEX 属于 In Scope。按 Vivian 对本次 Dry Run 的建议，Store CAPEX 列 Best Effort，IT、Office、PSC CAPEX 均为 TBD。

**2026-11-23**

> 下载中文版 Excel｜Planning Tool 一期演练范围汇总 …

**2026-11-23**

> We’re finalising the GL account dropdowns for the A&P and Professional Fee templates ahead of the Planning Tool go-live. In the attached COA workbook, the proposed accounts are highlighted in the Consol breakdown column (column F):

**2026-11-23**

> Vivian wants you to... review the Planning Tool’s P&L Supplement... confirm which fields should be retained, which figures should flow automatically from upstream, and where users are entering the same information twice.

**2026-11-23**

> The proposed **21 January 2027 blueprint sign-off date** is still under review. Vivian noted that January is a peak period for FP&A budget submissions, and Ivy would like to see a short demo before sign-off. **Hu Zhi Jun (ICC) also shared the concern that the proposed date may be tight.**

**2026-11-23**

> Thank you for today’s discussion. Ivy highlighted four priorities for the forecast design: validating store renovation assumptions, aligning forecast granularity across the three systems, cross-checking RSV forecasts, and prioritizing major promotions for the first release.

**2026-11-23**

> Subject: AI Sales Forecast | Accuracy Session on 24 November

**2026-11-23**

> Subject — Planning Tool | A&P and Professional Fee COA Review by 25 November

**2026-11-23**

> MFP／OTB的UAT进度为 **95%**，尚未签收；确认回测差异及计算结果可靠，仍是验收和试运行的前提。已补录Rel 1上线范围、AP拟于12月中旬启动UAT、DP同月验证预测模型，以及三系统拟从12月3日起细化交接流程的安排。

**2026-11-23**

> If any accounts are missing or need to be corrected, please share the account name and the applicable SAP or EAS code so we can update the lists before configuration.

**2026-11-23**

> Following Finance’s discussion on 23 November, I’d like us to agree with ICC on how we will assess forecast accuracy. The first decision is which forecast version to assess, which actual sales figures to compare it against, and how to account for Finance adjustments.

**2026-11-23**

> Could you please check these accounts against the FY27 templates you use and confirm by close of business on Wednesday, 25 November whether each list is correct and complete?

**2026-11-23**

> AI Sales Forecast Research Review – Key Takeaways and Blueprint Timeline

**2026-11-23**

> AI Sales Forecast Research Review – Blueprint Timeline and Key Takeaways

**2026-11-23**

> 3. Forecast horizons and thresholds. The SOW sets thresholds of 92% nationally and 85% at store level, both based on the average of the first three months’ individual accuracy scores. Discuss whether Phase 1 should also include the proposed 95% target for national RSV in the next full fiscal quarter at the 3+9, 6+6 and 9+3 cycles, and the proposed

**2026-11-23**

> 2. Metrics and scope. Confirm whether to assess same-store RSV, same-store sales growth, or both. Agree which regions, product categories and collections should be included in formal acceptance and which should be monitored.

**2026-11-23**

> 2. **Forecast granularity and integration.** Ivy clarified that **Yichen should recommend the training data needed for the most accurate forecasts, including SKU-level data where useful. Forecast outputs must be aggregated above SKU level.** Subcategory-level output is acceptable. Please consider accuracy, data volume and trendline run time when recommending the output level, and ensure the

**2026-11-23**

> 11 月 20 日的记录补清了 Ivy 的原意。她要用 12 月 21–23 日这三天判断，业务能否按正式预算节奏完成整套模板。上一版把 P&L 主线写得过窄。

**2026-11-23**

> 1. Forecast version and actuals. Walk through one forecast month from the AI baseline through Planning Tool adjustments to the final forecast, then compare it with actual RSV. Agree which version to use for vendor acceptance, how to handle the effects of initiatives such as product launches and store renovations, and how to validate RMIP allocations.

**2026-11-23**

> **最需要修改的是第 17 行 CAPEX。**……**Store CAPEX 可优先评估是否试跑，IT、Office、PSC 需逐项确认。Vivian 建议将 CAPEX 的试跑结果单独评估，整体 Dry Run 以核心财务提交能否跑通为准。

**2026-11-23**

> **明天（11 月 24 日）Accuracy Session 最先要定的是：用哪一版预测、对哪一版 Actual 验收，以及 Finance 调整如何归责。** 新品、翻新等举措的影响已经体现在实际销售里，增量很难单独拆出。建议拿同一个预测月的样例，把 AI Baseline、Planning Tool 调整、最终预测、RMIP 门店目标和实际 RSV 放在一起，请 Finance 和 ICC 逐项确认。

**2026-11-23**

> **建议周会上用一句话对齐成功标准：** 在拟定的三个工作日内，实际负责 FY28 预算的同事能

**2026-11-23**

> **Subject: AI Sales Forecast – Follow-up Discussion This Week** … 1. **Store renovations and temporary stores** … 2. **Discounts** … 3. **Project timeline** … January blueprint sign-off is still to be confirmed … 4. **Forecast drivers** … Thanks, Sampson

**2026-11-23**

> **Subject: AI Sales Forecast Weekly Meeting** … **Weekly report** Please circulate the weekly report to all attendees **by 6:30 p.m. (Hong Kong time) every Friday** … give everyone a heads-up … Thanks, Sampson

**2026-11-23**

> **Subject** AI Sales Forecast – Research Review Takeaways and Blueprint Timeline … Vivian noted that January is a peak period for FP&A budget submissions… **Hu Zhi Jun (ICC) also raised a concern that the proposed 21 January 2027 sign-off date may be tight.** … **Ivy’s four forecast design priorities** …

**2026-11-23**

> **Blueprint sign-off.** Vivian noted that January is a peak period for FP&A budget submissions, and Ivy would like to see a short demo before sign-off. **Hu Zhi Jun (ICC) also raised a concern that the proposed 21 January 2027 sign-off date may be tight.** Could the Yichen team please share the delivery date for the first blueprint draft, the proposed Finance review window, and the proposed demo date? We can then assess whether 21 January is feasible.

**2026-11-22**

> 我会把这份新版汇报翻译成中文 PowerPoint，保留原稿结构和图表，并沿用‘供应商阶段汇报，仅供参考’的口径。

**2026-11-22**

> 已将意臣的阶段汇报中英文稿、预读邮件及 W3 周报补入 [CTF 五项目共享工作记忆]，统一标注为**供应商汇报参考**。

**2026-11-21**

> 新版仅沿用周大福红灰配色，采用一页项目简报布局。左侧突出当前调研阶段，右侧呈现阶段成果与待确认事项，底部列出近期里程碑。

**2026-11-21**

> 已更新五项目共享工作记忆（v80）。Vivian 确认部分测试人员已回填。尚未完成的人员须在 11月23日（周一）中午前提交 Pass／Not Pass、Issue Log 中的未结事项及其他反馈。这是回填截止，正式 UAT 签收仍待确认。11月12日的 regroup 邮件

**2026-11-20**

> 两类接口就绪条件继续分别追踪，单系统上线不自动结束财务目标手工上传。

**2026-11-20**

> As Ivy highlighted, a successful dry run covering all templates is required before proceeding with go-live for the budget cycle.

**2026-11-20**

> AI Sales Forecast｜为什么要区分基线、调整版和批准版。11月19日讨论提出分别选择趋势基线与业务调整版，再用同一批门店比较预测方法。翻新场景尤其需要区分工程完工与实际复业，因为两者之间仍可能停业或局部营业。比较时应固定门店、月份和销售金额口径，保留预测时已知的信息，并记录哪一版获批、哪一版传给下游。

**2026-11-14**

> **业务小课：**假设同月同口径的线下预测为 90，电商业务提交 10，接入财务总盘是 100。如果新模型给电商算出 12，应该先比较 10 和 12，再决定采用哪版；不能两份都加成 112。这是教学例子，不是周大福接口方案。

**2026-11-13**

> 新增的问题是：**新店的 BD 审批状态是否影响纳入 RSV 预测及其权重？** 计划店原则上都有 RSV 预估，但审批、延期和待申请是否采用不同权重，仍未定。原有事项已补充参照店选择、新店货类拆分及同店基线处理。

**2026-11-13**

> 待 Sampson 确认：Planning Tool 与 AI SF 调整对接的阶段及范围，目前仅记为线索。

**2026-11-13**

> 已吸收 **11月13日 AI Sales Forecast 周会**，更新了共享记忆、中英文需求清单和业务规则文档。

**2026-11-13**

> PT 调整录入及回传 AI SF，与财务目标从手工上传切换为 PT→o9 自动传入，仍按各自的就绪条件分别追踪。

**2026-11-13**

> AI Sales Forecast｜门店历史决定预测可以用什么证据。未开新店缺少自身销量，可用相似店及开业后的销售增长曲线建立基线。已有短期历史的门店，可以随着实际销售积累逐步校准。Ivy要求供应商讲清各类门店怎么预测，以及开关店、翻新等信息从哪里取得。

**2026-11-13**

> AI SF 和 DSC 的重复内容已去重，尚未签收、上传或验证的事项继续保留为待确认。

**2026-11-12**

> **同店预测应以本店历史为主，结合未来经营变化更新；核心是判断“过去的销售规律，哪些还能延续、哪些已经改变”。**

**2026-11-11**

> 门店建模场景与财务同店标签分开，翻新不自动取消同店资格。Driver须明确来源、输入粒度和指标影响；数字化录入方案仍待供应商提出。

**2026-11-10**

> 所以她让你推动的重点是：组织业务和供应商验证“系统算出来的结果能不能用于业务决策”，并把这个验证纳入 UAT 完成判断。

**2026-11-10**

> 已吸收并更新至 **v51**，纳入第六次DSC会议结论、AP／DP验收要求及三系统衔接。回测、未关闭问题和上线日期冲突继续保留，其他项目记忆完整保留。

**2026-11-09**

> 已吸收，并同步更新项目记忆及需求清单 **SF001、SF008**：- **100K分层**：按货类识别已售商品 ASP 高于100K的数量和销售额；Xin Hong确认ICC历史数据，Yichen提出标签设计。- **版本控制**：三系统采用共同命名规范；Yichen纳入调研专题及三供应商会议议程。均记录为**已书面提出，具体方案待确认**。

**2026-11-09**

> Other Pt / K-gold（各指标）、Capex subsidy、IT capex subsidy、联营公司损益

**2026-11-09**

> FY26 Actual 提取和分类映射仍需 Vivian 先审，再交 Dennis 研究转换上传。

**2026-11-09**

> **有。结合两张截图，Ivy 已覆盖主要框架：门店类型，以及影响 store days、QTY、ASP 的因素。建议补充以下四点，让周三的讨论能落到具体预测规则。** **1. 明确门店分类的边界及切换规则** - **xx months 的定义**：按开业后的自然月还是实际营业月？刚好达到 xx 个月归哪类？ - **成熟店与同店是否一致**：现有调研按财年区分新店、次新店及同店，不能直接把“开业超过 xx 个月”等同于财务同店口径。 - **分类随预测期间变化**：例如目前未开业，预测期内开业后，应如何转入新店爬坡逻辑；达到门槛后如何切换到成熟店趋势。 **2. 补充特殊营业状态及重开后的处理** Ivy 第 4、5 类建议进一步涵盖：非装修原因的临时停业、部分营业；装修后已重新开业；搬迁、扩店、转营；计划关店与已关店，并明确营业天数、恢复期、历史�

**2026-11-06**

> 已将跨项目时间轴更新至 **2026年11月6日**，并保存回原中英文文件。...

**2026-11-06**

> Sampson，我核对了今天生成的中英文 Timeline：两份文件目前仍写 DSC 的 Go／No-Go 为 **11 月 18 日**。但你随后提供的 11 月 5 日 DSC 周会附件，第 3 和第 10 页都写 **11 月 19 日**。

**2026-11-06**

> DSC／o9：11 月 13 日前支持 Elsie 核对测试范围、脚本、通过率及 P1／P2 关闭情况，并跟进 RO／PO 占额、全 F 类期末实际成本复算和财务周转口径。11 月 13 日仍为目标签收日。

**2026-11-04**

> 11 月 4 日复盘｜关键收获……AI Sales Forecast 11 月 3 日的首次需求调研已举行……三方供应商对齐仍是需求签收前提……

### 2026-10

**2026-10-30**

> 我的核心建议是：**让 Yichen 沿着一轮真实 6+6F，把‘业务变化—数字形成—复核确认—目标下发’完整走一遍，再用异常案例验证理解。**

**2026-10-29**

> 已吸收并更新共享记忆，新增：- **进度**：截至10月23日，MFP／OTB UAT 65%、AP设计90%、DP开发29%、数据集成90%。- **业务结论**：AP四维门店分群已确定；DP首版基准预测已生成，仍待验证优化。- **计划**：11月中下旬完成MFP／OTB UAT，11月4日向指导

**2026-10-29**

> Dennis确认成本中心已导入，Vivian提出用‘FY26’区分财政年度、用‘2026’表示自然年度。

**2026-10-28**

> 已更新每日规则：**按 Raised date 增量维护，同题保留首次日期，新答案更新原条目**，继续在工作日北京时间17:30执行。检索五项目的可读记忆并核对 DSC 原转写后，可以这样区分：……已将解释补回 **S002**，保留 Raised date **10/20**，最近更新 **10/28**，状态为‘跟进中’。

**2026-10-27**

> 数据来源方面的新要求也已整理：Phase 2 的 Actual 与 Forecast 要分开梳理，P&L 优先，同时覆盖 BS／CF；期初数可能来自预测版本，门店期初、期末净差也不能替代开关店明细。

**2026-10-27**

> - 持续更新同一文件，保留你的修改，不从历史 SOW 预填需求。

**2026-10-23**

> 这轮会覆盖 AI SF、Planning Tool、DSC，以及 Project Connections 和 Vivian 沟通记录中的跨项目约束。

**2026-10-23**

> PT 调整回传 AI SF，与 PT→o9 财务目标自动集成，是两条不同的依赖链。

**2026-10-22**

> 已吸收并更新记忆，重点包括：- **UAT**：正文‘已解决23项’与附件‘Closed 21项’不一致，已标注待核对。- **OTB与RO／PO**：成本口径、到货时间及超买风险仍需验证。- **系统衔接**：财务目标手工上传是过渡方案，未来待Planning Tool就绪后自动传入o9。已保留责任人、未决事项及证据差异，避免把计划或测试记录误记为正式签收。

**2026-10-22**

> AC06｜业务模板与报表完整性｜已纳入本轮的P&L／SG&A、CAPEX、IT Spend、A&P、Professional Fee、库存及BS／CF，均按批准样表完整展示；金额、数量、单位和期间口径正确。

**2026-10-21**

> **Vivian 最需要你优先跟进三件事：** 1. **会前复核流程**：请 Ivy、Elsie 在三方供应商会议前重新审阅数据流……2. **确认 DSC 目标来源**……3. **查清期初库存来源**……同时保留逐步承接 Planning Tool、每周五汇报及暂时维持 weekly 1:1 的安排。

**2026-10-19**

> 12.3 A&P项目明细、分类及汇总<br>12.4 Professional Fee项目明细、分类及汇总<br>12.5 IT Spend的CAPEX／OPEX分类、Expense Type映射及项目维度

**2026-10-16**

> Planning Tool 也会同步更新：本周写明完成上传模板标准化讨论及 CAPEX & IT Spend 模板会议纪要；下周聚焦 P&L、资产负债表／现金流量表及 CFO Scorecard。

**2026-10-16**

> Elsie 需要你重点协助：明确财务分工、统一问题跟进、提出验收标准、提前安排场景专题会。

**2026-10-16**

> Elsie 交给你的核心工作已明确：梳理财务分工、建立内部沟通机制、推动跨市场问题解决、提出验收标准，并提前安排场景专题会。

**2026-10-15**

> 已确认本次有两条主线：上传模板共用字段的标准化，以及 IT／CAPEX 付款计划的计算与维护。

**2026-10-13**

> 交叉核对后，Ivy 的核心要求很清楚：先用年度 P&L 比较 Budget 和上次 Forecast，再按需追查差异；固定 Scorecard 则应切换版本、刷新即可使用。

**2026-10-10**

> 9 月 29 日记录已明确 Vivian 的回复及 Finance／ICC 分工……正式职责确认、数据交付等剩余工作会单独核实……

**2026-10-09**

> 已经连通，刚验证了你的私有 sampson-work vault，可以读取 main 分支的 README 和 AI Sales Forecast、DSC-O9、Planning Tool 项目目录，无需重新连接。

**2026-10-09**

> 好，只更新英文一页稿，加入可核实的 Planning Tool MoM 清单，措辞具体、简洁。

**2026-10-08**

> 系统需要收齐一个市场各组成部分的数据，才能正确汇总出该市场的完整 P&L。

**2026-10-08**

> 优先在 Planning Tool 录入：FP&A 基于指定版本的 AI 预测填写调整额及原因，审批后自动回传 AI SF，完成门店分配及总额对账。

**2026-10-08**

> 10月8日工作复盘……AI Sales Forecast：SOW进入措辞修订与正式审批准备阶段……三方供应商讨论窗口调整为11月……

**2026-10-07**

> 英文版已生成，并完成内容、项目逻辑、英文表达及版式的交叉复核。DSC 状态准确保留为 **SIT underway; preparing for UAT**。

**2026-10-07**

> Planning Tool 的下周重点也会改为‘跟进 P&L Dashboard 及 Comparison’，替换原来的模板复核和报表评审安排，并与 AI Sales Forecast 的修改一起更新。

**2026-10-05**

> 记下了：每次更新周报，都要结合 AI Sales Forecast、Planning Tool、DSC 的最新项目记录，并检查三者的依赖关系。本次已纳入9月29日治理分工、模板评审和Vivian的最新要求；我会使用个人上下文技能记录这项偏好。

**2026-10-05**

> 中文版已完成，涵盖 **9月28—30日进展**及 **10月8—10日下周重点**。后续每次周报，都会结合三项目最新动态、待办及跨项目依赖更新。...

### 2026-09

**2026-09-29**

> Payment arrangements and key terms are aligned, pending final written confirmation from the vendor… Legal will finalise the contract, while Finance will sign off the SOW… Kick-off is tentatively planned for November 2026… go-live provisionally targeted for July 2027.

**2026-09-23**

> 已确认 vendor 在录音约 53:12 离会，后续内部讨论会排除。当前最关键的两点是：库存与组货应区分‘基线预测’和‘门店目标拆分’两个阶段；质保延期已有讨论方向，但最终条款仍需 vendor 修改后确认，不能写成已定稿。

**2026-09-22**

> 后续在 **04 Project Connections** 中，我会重点关注：一个项目的变化，会影响另两个项目的哪些输入、输出、业务口径和交付时间。

**2026-09-21**

> AI Sales Forecast 需记录具体开店日以支持 RSV 预测；CAPEX 按月还是按日使用，尚待确认。

**2026-09-14**

> Planning Tool 的 Phase 1 已涉及 P&L、Topline、OTB、Inventory、Collection

## 其他项目记录

> MOM 0917 SOW review with Yichen

> AI Sales Forecasting 项目准备

> Collection Storage & OTB + Inventory

> DSC-O9 Project knowledge sync

> 吸收 FY28 预算汇率与金价指引邮件（.msg 和两份 Excel）进记忆

> 起草 Planning Tool UAT 英文邮件：陆卓君 11/19 到场确认；CN 测试人改为金欣并告知程丹

> 建三份跟踪清单（AI SF 需求、PT Phase 2 需求、个人疑问）的 Excel 和在线页面，设每日定时任务；登记第一条需求（按价格带分析销售）

> 项目系统为 AI Sales Forecast、Planning Tool、DSC/O9；需保留新旧状态，不将目标蓝图当作已上线。

> 三系统目标数据流：AI SF→Planning Tool、Planning Tool→AI SF、AI SF→DSC/O9、DSC/O9→Planning Tool；Planning Tool→DSC/O9 为虚线 TBC；Phase 1 主要仍用 Excel/邮件模板；实线不代表接口已上线；删除无依据的 DSC/O9→AI SF。

> 已确认方向：AI SF→PT、AI SF→DSC/O9、DSC/O9→PT、PT→AI SF；PT→DSC/O9 为虚线 TBC；曾删除无直接证据的 DSC/O9→AI SF；Phase 1 主要为 Excel/邮件模板提交。

> 英文数据流图已修正：删除无依据的DSC/O9→AI直连；Inventory Balance归入DSC/O9→Planning Tool；E5 Planning Tool→DSC/O9保留虚线TBC；实线仅表示目标业务方向已确认。

> 三系统主线：AI Sales Forecast 提供预测基础，Planning Tool 形成财务目标，DSC负责商品目标拆分、组货及采购预算并回传；月度PT与周度o9衔接、回传指标/粒度/接口、版本机制均未最终确认。

> 项目讨论对象为 AI Sales Forecast、Planning Tool、DSC；用户要求基于项目最新记忆和附件理解 DataFlow、流转逻辑并批评潜在缺陷。

> 附件 DataFlow 为三系统目标状态；主链路：AI预测销售→财务调整目标→O9/DSC推算采购库存→Planning Tool汇总财务影响；已识别预测/目标/计划边界、粒度衔接、重算闭环等问题。

> DataFlow为目标蓝图；16步主线：AI基线→财务调整审批→回传差额→AI分配门店→RGM/FP&A校正→货类ASP/QTY→DSC→OTB/期末库存→Planning Tool财务汇总；第10步AI→DSC对象仍待确认。

> 关键粒度/字段：门店/周/月/大区/业务分组/货类；RSV、ASP、QTY、COGS、Collection RSV、OTB、期初/期末库存、DII、FG/RM、情景；需区分AI Forecast、Finance Adjustment、Final Approved Target，保留调整追溯。

> AI Sales Forecast 生成基线并接收财务调整、Planning Tool 做财务调整/审批/COGS/P&L/B/S/Cashflow、DSC/O9 做商品/采购/库存计划；附件为End State蓝图，非已实现功能。

> 关键待确认：AI→DSC传预测还是已审批目标；SAM-71。Planning Tool月度与DSC周度颗粒度转换、门店明细和周月对账；SAM-70/SAM-68。Topline审批后门店调整的重新审批/重算规则及防止调整重复计入。

> 库存调整若仅下一轮反馈，可能导致财务库存与本轮采购/现金流不一致；OTB不等于现金支出。应区分AI基线、财务调整、门店调整、最终批准目标，并明确版本、情景、金价、门店/产品

> 已生成30页 Word 学习手册《CTF_三系统数据流学习手册_20260922.docx》，含16步流程、系统关系图、数字案例、周月转换、成本库存逻辑、12类潜在问题、术语及Excel单元格索引，并区分原表、最新记录和待确认事项。

> 已生成30页Word《CTF_三系统数据流学习手册_20260922.docx》，含16步、系统关系图、数字案例、周月转换、库存/成本逻辑、12类

> 项目数据流：AI Sales Forecast→DSC，粒度为门店×周×品类；直接回传未定义，截图10.2标TBC。

> 已确认目标数据流：AI Sales Forecast→DSC/O9（门店×周×品类销售目标，含ASP/QTY）；AI→Planning Tool；Planning Tool→AI（销售调整）；DSC/O9→Planning Tool（Inventory Balance/OTB等）。Planning Tool→DSC/O9接口/数据对象TBC；无DSC→AI直接回传证据；Phase 1主要仍为Excel模板/邮件提交，业务方向不等于接口已上线。

> AI Sales Forecast → DSC o9：门店×周×品类销售目标（ASP、QTY）；AI Sales Forecast → Planning Tool：品类汇总目标；DSC→AI 直接回传未定义；第10步接口标注 TBC，技术路径待确认。

> 数据流：AI Sales Forecast→DSC，粒度门店×周×品类，含ASP/QTY；AI→Planning Tool为品类汇总目标，PT计算COGS后→DSC；DSC→PT回传OTB/期末库存；DSC→AI未定义，接口未上线/方向待确认。

> 第10步AI→DSC已列明但截图10.2标TBC；需确认AI直传DSC还是经Planning Tool转发。原流程四条主流：AI→PT、AI→DSC、PT→AI销售调整、DSC→PT库存结果；PT→DSC接口待确认。

> 截至2026-09-29上午，AI Sales Forecast SOW仍待修订版、Ivy审阅及最终审批，未确认签署；三家供应商对接会建议约2026-10-20，条件具备可提前至10月中旬。

> 2026-09-29 SOW仍待修订版、Ivy审阅及最终审批，未确认签署；三供应商会建议10月20日左右，条件具备可提前至月中；交付PPT：CTF_AI_Sales_Forecast_SOW_Status_Vendor_Alignment_20260929.pptx。

> Project “AI Sales Forecast”; user Sampson; ICC PM 黎新洪/Li Xin Hong, Finance PM Vivian; Finance sign-off owner Ivy.

> 要基于原始纪要写 AI Sales Forecast 项目对齐会纪要；语言简洁干练、突出重点、逻辑严谨；需全面交叉复核并可直接发送。

> 已核实治理为 ICC/Finance Co-Lead PM：ICC PM 黎新洪、Finance PM Vivian；ICC负责计划及技术/数据交付，Finance负责业务需求、预测流程、数据核验、UAT及预测准确率验收；双方共同负责蓝图、里程碑、KPI、上线及陪跑，并共同汇报/升级风险。

> 条款/付款已对齐但待供应商书面确认；合同由 Legal 定稿、SOW 由 Finance（Ivy）签批；验收未达标则延长质保；签署后暂拟 2026-11 Kick-off、2027-07 上线；审批 P0，1–2 天无反馈即催办

> Governance: Co-Lead PM model, Li Xin Hong (ICC) and Vivian (Finance); ICC leads planning/technical-data delivery/vendor management; Finance leads requirements/processes/data validation/UAT/forecast-accuracy acceptance/adoption; joint blueprint/milestone sign-off, KPI, go-live/hypercare, risk escalation.

> Final concise English minutes: Co-Lead PM; ICC handles planning/technical/data/vendor management; Finance handles requirements/forecasting/data validation/UAT/accuracy acceptance/adoption/benefits; joint blueprint/milestones/KPIs/go-live/hypercare; key terms aligned pending vendor confirmation; Legal contract and Finance SOW sign-off; P0 escalation after 1–2 days; kick-off Nov 2026, go-live Jul 2027.

> 项目「01 AI Sales Forecasting」相关周报需面向跨职能伙伴、利益相关者和高管；偏好中文，并严格参考截图的布局、颜色、字体。

> 周报草稿称 AI Sales Forecast 共同牵头已明确，合同/SOW、审批签署待完成；Planning Tool 模板统一与签核推进中；DSC/o9 接口口径仍待确认。

> 已识别AI Sales Forecast；9月29日共同牵头安排明确，ICC负责技术与数据交付、财务负责业务成果、双方共同签核里程碑；合同/SOW正式批准与签署仍待完成。

> 既有中文稿称截至2026-09-30，后续重点为10月8日内部项目群评审；供应商工作坊拟10月中下旬、日期未确认；正式签署、报表控制闭环和接口规范均未核实。

> 已整理“财务系统项目群周报”中文四列表格：项目与状态、本周进展、风险与依赖、下周重点；范围含 AI Sales Forecast、Planning Tool Phase 1、DSC/o9。

> AISF SOW仍待修订/正式审批，不能称已批准；PT二期最早可能次年4月、可能晚于AISF上线，过渡方案仅待评估；DSC处SIT、准备UAT，需厘清预测口径、上传内容及业务分类

> 需逐字逐句审核最终 SOW，并结合老板要求识别全部潜在风险，证明已全面 double-check。

> 0929 baseline vs 1008 latest contract/SOW review: 630 non-empty paragraphs, 73 clause groups, 2 flowcharts, 7 Vivian comments; 30 risks/items; unresolved “12 round” wording, Power BI reporting ownership, accuracy definition, source-code timing, warranty exceptions, acceptance/payment alignment, and entity-name discrepancy. Outputs: DOCX and XLS

> 0929 为基线、1008 为最新版；审核覆盖630个非空段落、73组条款、2幅流程图、Vivian 7项意见，识别30项风险/待确认。重点：12 round流程图未澄清、Power BI报表开发责任未明确、准确率口径歧义、源码交付/质保例外/验收付款节点及合同主体需对齐。

> 已覆盖630个非空段落、73个条款组、2幅流程图、7项Vivian意见；整理30项风险/待明确事项；交付Word与Excel；主要主题含12 round、Power BI责任、准确率、源码交付、质保例外、验收付款、主体名称差异。

> 项目「01 AI Sales Forecasting」；0929为基线、1008为最新版本；用户称 Vivian 为老板。

> 已制作三列表格，对照 Vivian 7项 comments 的 0929 As-Is、1008 Revised；1008 未改项保留用户邮件回复，纳入“AI Sales Forecast统一使用 Pt/K”，并注明两版均采用该写法。

> 项目资料位于私有 GitHub vault 的 AI Sales Forecast、DSC-O9、Planning Tool 目录；当前仅含已同步版本，本地未推送修改不可读

> workaround针对时序错位：PT Phase 2最早下一财年4月1日启动；AI SF实施约10–11个月，可能先上线；过渡期需支持系统外调整、手工上传。

> workaround仅为解决时序错位：PT Phase 2最早2027-04-01启动；AI SF实施约10–11个月，11月调研后上线时PT Phase 2可能未上线，避免FP&A系统外整理并手工上传调整数。

> AI SF 最早2026-11 kick-off；PT Phase 2最早2027-04-01启动，AI SF实施约10–11个月，存在上线时序错位及系统外手工调整风险。

> 五步闭环：带入带版本号AI基线→录入区域/月度等维度调整额及原因→审批冻结、修改形成新版本→按批准批次自动回传并校验→AI SF分配门店、返回状态并对账；示例1000万−50万=950万。

> workaround五步：带入带版本AI基线→FP&A录入调整额/原因→审批冻结（修改须新版本）→按批准批次自动回传AI SF→按认可规则分配并对账；1,000万−50万=950万示例；需防基线变更及重复传送。

> 仅采用 Planning Tool 初步数字调整能力；删除“受控 Excel＋自动集成”备选；支持 AI SF UAT/上线期间调整。

> 删除“受控Excel＋自动集成”备选；目标是在AI SF UAT/上线时，PT已具备初步数字调整能力，流程为AI SF基线→PT录入与审批→回传AI SF→分配对账。

> 当前主档将X1定义为Finance/Planning Tool向DSC提供年度或滚动财务目标；E5为Planning Tool→DSC的下一周期库存/周转目标；旧Grok摘要“三家供应商对接会”等定义不采用，现状保留

> Vivian重点关注跨系统衔接：基线数字存储位置、调整计算方式、结果回传AI Sales Forecast；DSC还需与另外两套系统衔接。

> Vivian重点：基线数字存放位置、调整计算方式、结果如何回传AI SF；Planning Tool上线准备、合同开发工时核对、DSC财务UAT及跨系统衔接仍需确认。

> 已核实五个 ChatGPT Projects（含 AI Sales Forecasting、Planning Tool、DSC、Project Connections、Catch up with Vivian）；需区分“更新本次聊天记忆”与“五个项目都已同步”。

> AI Sales Forecasting 旧 v2 来源已移除；重新添加 v3 尚未成功；共享记忆来源暂缺；Library 原件保留，其他四个项目仍保留 v2。

> 该记录属于 DSC Finance UAT War Room/Planning Tool MoM，非「01 AI Sales Forecasting」早期线程；包含库存、ASP、分类映射、场景测试及 o9 待确认事项。

> Kick-off拟定2026-10-29 10:00–10:30（香港/中国标准时间），参与Finance、ICC及Yichen，议题含目标范围、治理职责、里程碑、下一步。

> AI Sales Forecasting kick-off拟于2026-10-29 10:00–10:30（香港/中国标准时间），参与Finance、ICC、Yichen；议程含目标范围、治理职责

> 要求基于附件整理 AI Sales Forecasting 会议纪要；项目邮件涉及 kick-off、Finance、ICC、Yichen、目标/范围、治理、里程碑及后续行动。

> PT一期含提交汇总、基础计算、报表、版本管理，不含外部集成；AI SF调整回传与PT→o9财务目标自动集成是两条不同依赖链；AI SF约10–11个月但起算点/阶段待确认；PT UAT为11月10、18–19日，12月3日目标签收；三方对接会12月为暂定，旧记忆

> 项目范围明确包括 AI Sales Forecasting、Planning Tool、DSC；用户要求保留项目问题与理解状态。

> 项目限定为 AI Sales Forecasting；用户需求清单当前应为 0 条，后续仅基于新提供的调研资料、会议记录和文件增量识别、合并重复需求并统计。

> 已创建中英文 AI_Sales_Forecast_User_Requirements_Tracker.xlsx；每日北京时间17点后约18:00运行，保留手动修改，不从历史 SOW 预填需求；当前0条。

> Planning Tool 会议纪要中 Ivy 提到的内容需补充到 AI SF user requirement；需核对用户截图后写入现有清单。

> 已核到 11 月 21 日的共享记忆 v82，以及 11 月 20 日更新的清单。新版有 30 项 AI Sales Forecast 需求、16 项 Planning Tool Phase 2 需求和 54 项个人疑问。我也在补收旧版只列文件名的邮件、演示稿、工作簿和截图文字，让其他 LLM 能查到具体依据。

> want to tell Bo we r going to (1) email 3 vendors the PPT that PC and Karen saw/approved (2) asking them for their availability on Dec 3 and 8 to meet (3) arrange a Q&A session next week if they have questions about the PPT or the meeting objective

> arrange a Q&A session next Wed with the 3 vendors (1 hr online meeting) to address if they have any questions on the data flow diagram and the agenda of meeting on Dec 3 & 8

> 3 vendors Q&A session (pls ensure Ivy and Elsie’s availability, ICC team’s too, esp Bo, Jun and of course Xin Hong and DSC side)

> For Planning Tool to go-live, we need the master data (for the dimensions) of COA and Dept.

> Once this is sorted out, could you please share with Novus on the list of COAs required for A&P / Prof Fee / Capex / IT expenses.

> pls effect the change next week and confirm when it's done.  pls make sure HK SAP side has the increase in budget coz we'll submit PR next week, thanks

> please remind me to discuss the trendline logic of the different types of stores

> even at sbux we never considered to do it at sku level

> and sbux has much lesser skus than CTF

> P&L COGS SG&A 20 min, Inventory & OTB 30 min

> i will share you the preparation maybe after mid of Nov (after UAT training Nov 20)

> 1.首先明确“85% 不等于全部门店全部月份都达到 85%”  2. 85% 不是为了追求算法展示指标，而是因为模型结果将用于 Planning Tool 调整、门店目标分解和后续经营管理；如果门店级准确率没有最低门槛，即使全国汇总达到 92%，也可能因正负偏差相互抵消而失去门店端使用价值 3. “全国 92% 保证财务总盘可用，门店 85% 保证目标分解可用，两者解决的是不同业务问题

> 待你做的：把同结构回写 Obsidian `04 Project Connections/`。

> 2026-10-10：Sampson 定，每次更新必须同时用最强推理，并做全面、深度、仔细的交叉复核，避免错误与逻辑混乱。禁止浅扫。未通过不改表、不开单。已写入《跨项目共享记忆》§0 与日扫 `daily-shared-memory-refresh`。

> 2026-10-05：Sampson 定，每次更新用最强推理做深度交叉复核（第一性 + MECE，不重不漏），禁止浅扫。已写入《跨项目共享记忆》§0 与日扫 `daily-shared-memory-refresh`。

> 2026-10-05：每次更新先做深度交叉复核（第一性 + MECE，不重不漏）。未通过不改《跨项目共享记忆》、不开单。协议已写入文档§0；日扫 `daily-shared-memory-refresh` 已按此执行。

> 2026-09-29 日扫已扩到 Grok 七目录：01 AISF · 02 PT · 03 DSC · 04 Connections · 05 Linear-PM（不另建项目）· 06 CTF Knowledge · 07 Catch up with Vivian。自动化 `daily-shared-memory-refresh` 每日 09:00 Asia/Shanghai。文档§0 为对照表与快照。

> 本页范围为AI Sales Forecast、Planning Tool及DSC / o9：三个项目共享财务需求、验收及数据接口依赖，按项目群视角呈现进展与待决事项。如需调整范围或受众，可在此提出。
