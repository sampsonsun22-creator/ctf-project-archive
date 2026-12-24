# CTF 五项目共享工作记忆

版本：v196 · 2026-12-24。补入 Planning Tool CAPEX Dry Run 的增量主数据处理、模板缺项及待 Dennis 复核事项。

## 12 月 24 日上午｜Planning Tool CAPEX Dry Run 主数据补齐

依据 09:58–10:39 的 [CAPEX Dry Run 数据导入协调会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-cdfafe7623dc819184ad8f1f82325b97_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[非分店缺失资料工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-59fccc90aaa88191b9bee4bcc45b20b9_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本次为 Dry Run 的增量资料补齐和问题收敛，不代表正式主数据接口或全部字段设计已经定案。

### 本轮先处理的主数据

- **成本中心先保持同一来源口径。** 之前版本取自 ES，本轮增量也先沿用 ES，避免新旧批次的父级口径不一致。ES 的区域父级可能滞后于门店实际调区，能否在后续自动更新时改取 ICS，留待 Planning Tool Phase 2 数据集成设计确认。Go-live 后预计会持续发生增量，需与 Vivian、Dennis 再定主动通知、定期抽取或定期匹配的维护机制（08:40–13:34）。
- **门店 CAPEX 的 Cost Center。** 加盟店没有对应成本中心，金科先从清单剔除加盟店，仅保留需要预算处理的直营店。表内以“新一／新二”等临时名称记录、但尚无正式映射规则的项目暂不导入；这部分能否在 12 月 28 日前处理取决于 Dennis 返回后的 workaround（05:12–08:40）。
- **Parent 与去重。** 蔡坤先提供当前全量 ES 抽取并匹配 Parent，金科再做加盟店剔除。清单须按编码去重，不能因同一后勤部门承担不同工程而重复创建相同编码（13:34–19:16）。
- **Store ID。** 上传模板需要门店编码，Dashboard 目前只展示 Store Name。门店工程还包含由后勤部门承担、但需要覆盖的项目。是否在前台同时显示 ID 与名称是待讨论需求；本轮先确保编码和名称的导入位置无误（14:15–19:16）。
- **非分店项目。** IT、Office、PSC 仍有 Project Code、Project Type 及对应名称的增量缺项。工作簿分别保留原清单与去重／筛选后的 “(2)” 页签，部分 Project Code 仍为跨工作簿 VLOOKUP 公式，交 Novus 前需转成可核对的实际值并检查空项（25:08–28:29）。

### 先登记、待 Dennis／项目组判断的三项

1. **CAPEX Type** 是否需要新增更细分类；
2. **Store Concept** 是否保留整改、转营、维修等业务细分，还是归入现有四类标准；
3. **Store Nature** 在基础资料及前台已有，但上传模板缺少可填字段。

以上三项先拆开写入 Dry Run Issue Log，由 Dennis 返回后逐项判断是缺失资料、模板缺陷还是新增需求。Store Concept 的细分类影响后续追踪及计算，但尚未获准扩展；不能把本次讨论写成配置已变更。优先级仍是完成 Cost Center、Store ID 与非分店 Project／Project Type 的可导入增量（19:20–31:39）。

前版记录：版本：v195 · 2026-12-24。核听 12 月 23 日准确率协调会，补充 Sampson 待办、数据依赖及模板差异。

## 12 月 23 日傍晚｜同一场会议的原声补充

12 月 24 日补充的[智能纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-8c41a66320b48191aa4435d86e75bbed_15583dc88e508191963b6ed2390f4d47&account_id=personal)与前一份逐字稿去除排版空白后内容一致。已抽听[12 月 23 日会议原声](https://chatgpt.com/library?file_id=libfile_fde3_f-717372e6bf748191bbbdb02e073034c9_15583dc88e508191963b6ed2390f4d47&account_id=personal)的关键段落，以下时间均按这段约 59 分 22 秒的录音。

- **Sampson 跟进三方接口和滚测时序。** Vivian 要求把三方输入、输出、格式、颗粒度及尚未回复的项目写进同一份清单，请意臣、Novus、o9 再确认。流程及各步耗时先内部审阅，拟节后发初稿，意臣如需估算资源可提前看草稿。涉及 Wing 的角色、审批和用时先标待确认。（48:31–50:09、52:46–54:45）
- **Wing 参与期间照常推进。** Anita 先与 Wing 谈内部协作，意臣照常提交阶段材料，由 Sampson 转交需零售运营审核的部分。门店目标分配、业务输入字段及粒度需核实。超出范围的内容通过邮件记录。（50:12–52:42、55:19–57:04）
- **下次与 Ivy 核对。** Sampson 拟于 12 月 29 日确认自然月、自然周和 DSC 零售财周的衔接。意臣提前与新红、Sampson 选定周会主题，说明业务背景、要展示的成果、待决事项及确认人。（24:09–24:50、42:03–45:38）
- **首轮回测尚有数据依赖。** 会上意臣说明尚未收到完整三年数据。CTF 要求蓝图定稿前回填模板，如有缺口联系新红及 ICC 团队。下方同店 RSV 评分方式经核对保持不变，95% 仍为财务建议目标。模板远期加总的截止月需统一，计算示例写第 16 月，KPI 表和会上说明写第 12 月。（25:01–26:21、30:58–31:46、37:47–40:48）

前版记录：版本：v194 · 2026-12-23。补入同店 RSV 回测口径、蓝图定稿前交付要求和三方集成待办。

## 12 月 23 日傍晚｜AI Sales Forecast 回测要求及系统衔接

依据[12 月 23 日会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-360576852ff881919bbd2823a5b20d98_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[准确率计算方式及 KPI 回测模板](https://chatgpt.com/library?file_id=libfile_fde3_f-dc29c4c8de70819180c3bb396209ecab_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[会后中英文讨论稿](https://chatgpt.com/library?file_id=libfile_fde3_f-e75623d79f0c819190565c70643b3511_15583dc88e508191963b6ed2390f4d47&account_id=personal)。同店口径采用会中 25:01–26:21 的澄清，下方早前版本保留作历史记录。

- **同店 RSV。** 按 SSSG 资格选店。每月以全国同一批同店的预测、实际 RSV 两项总额计算该月准确率，再取预测期前三个月单月准确率的算术平均值。模板按过去 12 个预测起点的结果取第 25 百分位数。Finance 提出的 95% 仍待回测后确认。原 SOW 全国 92%、门店 85% 的最低要求不变。此前讨论的四个月逐月达标方案不再沿用。
- **蓝图定稿前。** 请 Yichen 按附件模板各适用维度填报并返回回测结果，双方据此确认准确率考核标准。数据支持联系 ICC 的 Xin Hong。评估使用人工调整前、含主要业务因素的 AI Trendline，分别检查 RSV、Qty 和 ASP。模板所列维度用于回测，新增考核标准尚待确认。盲测样本与期间由 CTF 内部另定。
- **Planning Tool 与 DSC。** 一期无集成。若 AI SF UAT 时二期已启动，争取优先做数据集成。Sampson 整理三方输入输出、格式及颗粒度，请三家供应商再确认。ICC 提出可能由 AI SF 经 HIP 拉取销售调整，方案待核。财务按自然月与 PT 对齐，向 DSC 提供时再转零售财周，周月衔接待 Ivy 确认。
- **业务角色与进度。** Anita 先与 Wing 对齐目标输入和分工，角色、审批及时间表仍待复核。Sampson 先整理流程和 lead time 草案。面向 Ivy、Anita 的周会先与 Sampson 和新红确认议题、业务背景及待决策事项。

前版记录：版本：v193 · 2026-12-23。补入 Planning Tool 8+4 演练的 P&L 与 CFO Scorecard 安排、下载问题、合并核数及品牌抵销规则。

## 12 月 23 日下午｜Planning Tool 管理报表与集团合并

依据 14:46 开始的 [P&L 与 CFO Scorecard 会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-ab3379f497748191a15be0684d6067b2_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[原始录音](https://chatgpt.com/library?file_id=libfile_fde3_f-27ccab753348819183a7d10ddc566e75_15583dc88e508191963b6ed2390f4d47&account_id=personal)。已核听关键报错、报表要求、分工及时间。下列时间戳为录音相对位置。

**判断是否需要 Parallel Run 的依据。** Karen 需要可直接阅读的详细 P&L 和精简 CFO Scorecard 两份 Excel。此次演练要验证 Aaron 能否用系统数据完成集团合并、核数和管理报表，减少另收市场 Excel、手工合并及两套数据对账。12 月 28 日（周一）拟由 Aaron 试用并反馈差异、耗时与可操作性，再讨论是否保留并行流程。Vivian 计划下周向 Ivy 汇报。尚未决定取消或启动并行（51:15–53:38、55:20–58:25、01:21:41–01:22:51）。

### 跟进事项与状态

| 责任人 | 行动及进展 | 时间及录音依据 |
| --- | --- | --- |
| Sampson、Dennis／Novus | Vivian 点名请 Sampson 跟进第二份源报表下载失败。Aaron 希望保留全部明细，Frank 建议按 Entity 拆文件，Sampson 已与 Dennis 初步沟通并倾向此方案，待 Novus 确认。可先分 CN 与其他实体，如仍过大再细分。没有同意删零值行，也未确认拆分已实施。 | Vivian 希望一两天内有方案。01:12:41–01:15:34、01:20:53–01:21:41、01:24:14–01:24:24 |
| Aaron、Vivian | Aaron 会上确认已发报错邮件。Vivian 要求附截图发 Dennis、Fiona、Issac，抄送 Vivian、Sampson、Frank、Andy。Vivian 已微信催 Dennis，拟另请 Andy 协调。 | 49:36–50:28、01:10:19–01:10:51、01:21:05–01:21:41 |
| Aaron → Sampson | 先填已有的 NOP 至 NP，检查 Dashboard 合计，修正并重传 HQ。Aaron 将中国内地、香港、International、SCM、Group Consolidation 和 Group HQ 的核数情况合成一份摘要给 Sampson。 | 承诺 12 月 23 日 18:00 前反馈，未确认已收到。15:59–17:00、01:11:01–01:12:41、01:22:51–01:24:12 |
| Aaron、Frank Zhou | Aaron 提供最新线下 P&L 样本。Frank 先做一个 Level 的详细 P&L，Aaron 再复制页签并更换 HKM、ECOM 等标签。可先做版式与取数关联，完整验数依赖源文件下载。资产负债表及现金流留待下周再看。 | 最后希望本周出样，供 12 月 28 日试用。47:31–49:28、01:07:00–01:10:38 |

### 报表取数及核对

- **下载与刷新分开跟踪。** 系统 Reports 中 Channel 文件可下载，另一份在现场报错，会上称超过约 300 万个单元格。Frank 已处理时间字段为空引起的 Excel 刷新报错，Aaron 重试时已读到 8+4 版本。仅有 Channel 时部分 Entity 缺失，报表显示 0 不能据此认定业务值为零。待补齐文件后由 Aaron 和 Frank 复核 Entity 标签及各项数值（19:18–20:35、53:38–54:50、01:00:18–01:06:25）。
- **模板操作。** 使用本地路径，源文件放在模板旁的 data 子文件夹，每个版本均须收齐对应导出文件。执行 Refresh All，在 Data Workday 核对实际版本名，再在 Mapping 关联展示名称。模板可一并读取多份文件。P&L 与 Scorecard 共用源数据，另按标签和明细程度排版。详细 P&L 预留本轮滚测、上轮滚测、实际、预算四组数据及金额和百分比差异，可分组展开至费用明细（21:05–24:45、44:00–48:12、59:25–01:05:55、01:09:05–01:09:54）。
- **内地对账新增差异。** 人民币百万元口径下，Revenue 系统数比底稿高约 1.84，即约 184 万元。COGS 和 SG&A 亦有差异，NGP 初看一致。Aaron 已联系金欣，需将系统与底稿并排截图核实。舍入、税项都没有证实。此项与上午已关闭的 DR-07 层级汇总问题分开跟踪（01:15:34–01:20:04、01:23:36–01:24:08）。

### HOF／HJ 抵销范围

- 市场已含的 HJ、HOF 销售由 Winnie 在品牌层单列，再于对应 Elim 录入等额负数。单看品牌合计时不带抵销。HJ 预测参考预算，不能因缺独立预测而省略。美国团队管理的 HOF APAC 随 HOF US 填报，无其他市场重复时不抵销。国际市场已含的 HOF 销售归 HOF International 并同步抵销，FY28 扩展时需核实归属（01:12–05:37、07:25–12:00、12:51–13:36）。
- Winnie 与 Aaron 需核实 HJ 独立成本中心费用是否已计入市场。未重复计入的费用保留，不能照搬销售抵销逻辑。HOF HQ 单列（13:36–15:59）。

前版记录：版本：v192 · 2026-12-23。补入给意臣的准确率重点关注事项，保留 SOW 验收与同店 RSV 内部期望的边界。

## 12 月 23 日｜AI Sales Forecast 准确率评审重点

依据 [给意臣的中英文准确率讨论稿 v2](https://chatgpt.com/library?file_id=libfile_fde3_f-1ab1adc2d5e48191b1657eb2312480ce_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本版已改成“需要 Yichen 重点关注的内容”，用于讨论和蓝图签核前试跑，不是双方已经确认的验收补充条款。

- **保留两层标准。** SOW 的全国渠道全货类 ≥92%、门店全货类 ≥85%，按预测前三个月单月准确率算术平均，并要求过去 12 个预测起点至少 75% 的考核值达标；回测和盲测均须达标。Finance 对同店 RSV 的 95% 是内部期望，评分方法仍待确认，不能替代或扩张 SOW 验收。
- **同店 RSV 分数尚不能直接计算成一个定案值。** 仍需与意臣确认按单店逐店评分，还是先汇总同一批样本门店的 RSV 后评分；按单月判断，还是按当月及随后三个月的四个月合计判断。两种算法须用同一批门店试算并说明对滚测和 RMIP 门店目标分配的影响。
- **意臣要重点核对四项。** 一是分开看东、南、西、北四区及门店销售占比，避免全国层高低估互相抵销；二是保留原预测，仅把金价换成实际值重跑，区分金价与调价、促销、新品的影响；三是比较相同输入的重复运行及不同预测起点对同一月份的预测，解释稳定性；四是按 F、R 等重点货类同时核 RSV、Qty、ASP、销售占比百分点及 DSC 补货件数影响。
- **蓝图前待确认。** ICC 牵头与 Finance、意臣确认回测／盲测样本、月份、数据截止日，以及 SOW“前三个月”从预测当月还是次月起算；特殊事件调整须先确定门店及日期并书面确认。请意臣说明蓝图签核前能否展示多轮试跑、预计时间和所需数据。Finance 复核 RSV、Qty、ASP 后，再讨论可接受的 RSV 波动范围并写入蓝图。

前版记录：版本：v191 · 2026-12-23。补入 Planning Tool FY27 8+4 演练的用户问题、已澄清的填报规则及复核安排。

## 12 月 23 日上午｜Planning Tool 8+4 演练的用户反馈

依据 [进度、问题清单及截图](https://chatgpt.com/library?file_id=libfile_fde3_f-0ba9b30d94948191a6a5616a4bd4c1c1_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[10:30–11:17 会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-f43e03ee8af48191a301d5cbda6a3aa3_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-a25877436e948191859d08472be2e083_15583dc88e508191963b6ed2390f4d47&account_id=personal)。已回听各用户反馈及填报要求的关键片段。以下为附件所示状态，时间为录音相对位置。

**9 人在 Issue Log 登记 22 条，另有 Ben 和罗永健在会上反馈。** DR-07 和 DR-10 已关闭，DR-01 至 DR-06 待确认，其余 14 条状态空白。Progress 页中 Rita、金欣、Ben 和 Zoe 两栏均选 Yes，沈娜上传选 Yes、核对选 TBC。其余 7 位两栏为空，不能据此认定未上传。Vicky Cui 和 Jay Hui 暂无具体问题记录。胡靖若未单列在进度页，但有 5 条登记。上传完成和问题关闭须分别判断。

### 库存、OTB 与集团汇总

- **黄元凤（DR-22，22:59–23:43）。** 电商和线下珠宝汇到 CN Mkt 正常。向 CN Entity 汇总时重复，4 月钻石成品 OTB 从 71,158,635 变为 142,317,270。Vivian 批注 CN Mkt 与 CN Entity (Only) 两处都有数。另一个问题是 Group 只见 HKMO，未体现 CN。4 月非金原料截图显示 Group 与 HKMO 都为 141,210,748，CN 为 47,830,746。请 Fiona 分开查两个层级，集团漏计原因待核。
- **沈娜（DR-01 至 04、08、19，18:58–20:35）。** 库存金额和销售成本已传。原提交不要求件数及超 10 万数据时本轮可不补。周转差约 1 天，TF、家品等首销较晚，TF 截图 12 月用了 275 天，待 Dennis 查起算和换算。库存端未传件数却有值，Fiona 指向 003，截图公式含 COGS 除以 ASP，仍要核对 RSV 与 REV 件数口径。低于 10 万的累计 COGS 金额和件数相同。店均库存与底稿不符，4 月例子分母为直营及寄售 1,695 家。另待解释 Inventory KPIs (Value) 和 Inventory (Value) 的区别。
- **Zoe Cheung（DR-05 及进度页，20:36–22:45）。** 014 香港库存曾报导入权限错误，现已报完成，原问题仍待确认。另有 HKM 的 COGS 总件数为空或零，Ben 确认已传。国际市场有数但多货类 4 月均为 3,030 件。Sampson、Fiona 协助对照 Topline 和库存件数。
- **Aaron Fung（DR-09、10，24:00–25:30）。** 各季和两个半年度期初门店数为零，待查。本次询问的抵销放 Group Elim (Others)，该项已关闭。会上抵销约传一半，HQ SG&A 计划当天上传，待国际市场广宣费和专业费等齐备后核对合并损益。

### CAPEX 的缺项及一期范围

- **唐金科（DR-12 至 15，29:15–33:44、45:36–46:37）。** 新店及存量店均有缺项，涉及门店性质名称和编码、成本中心、门店及门店形象。部分工程记录未能导入，已导入部分基本对齐。金科交差异清单给 Sampson，与原交 Dennis 的门店表比对后补缺，目标 12 月 28 日前补传。Store CAPEX Assumptions 未录导致工程投入无法计算。录入覆盖值后未显示本币 CAPEX 与 OPEX 合计，Fiona 待查公式是否采用覆盖值。
- **胡靖若（DR-16 至 18、20、21）。** Office 分类及 PSC 区分规则不清，Office、PSC、IT 项目名称和编码及 IT 项目类型不完整。一个项目跨月预算无法在一行录入。导入后 Office、IT 无合计，PSC 只汇总部分，处理结果未填。
- **阶段范围（34:31–45:36）。** 一期先确保按项目填准 CAPEX 与 OPEX 总额，付款时间和金额有资料可填，完整折旧和现金流测算继续用线下模型。按门店逐月分列已报销实际与未来预测留待二期评估。会上提出 12 月 29 日集中核对，30 日必要时再请 Dennis 复查，随后再评估 FY28 提交安排。

### 市场数据及模板使用

- **Winnie Wong（DR-06，05:24–08:10）。** 国际 003 曾报权限错误，已上传待核数，HOF、HJ 拟当天补传。广宣费和专业费明细不会自动带入一期损益表，须另填金额。月、季、半年和全年 SSSG 的同店范围可不同，须分开上传。Sampson 协助查月度入口，既有导入指南第 44–47 行依次列 001_Store Planning、005、006、007。
- **Ben Hui（08:49–14:31）。** 会上称 002 门店形象资料不齐，需与 Kitty 核实，和进度勾选结果一并确认。切换含或不含回收金的版本，重做和重传曾花 1–2 小时。Vivian 建议 FY28 把 Mimic Template 与模型联动，再粘贴为值到上传表。准备耗时与实际导入耗时应分开反馈。
- **金欣、罗永健（15:23–18:46）。** 金欣 DR-07 内地汇总与单独层级差异已调平关闭。审计费缺同口径明细，广宣费明细处理待定。罗永健反馈 SCM 未按项目管理专业费，事后拆分可能不匹配。Vivian 确认无现成专业费项目明细可留空项目模板，损益表总额仍须报。
- **Rita Zhang（DR-11，14:32–15:05）。** 本轮已传并核对。SSSG 再次导入未沿用上次字段匹配，需重新操作。

前版记录：版本：v190 · 2026-12-23。补录 Anita 对 AI Sales Forecast 两份清单的书面反馈。

## 12 月 21 日下午｜Anita 已审阅因子及人工规则，模型方案待验证

**更新 12 月 17 日待办及 21 日周会状态。** Anita 已于 12 月 21 日 15:16 回邮，完成两份清单的首轮反馈。她指出，As-Is 反映 FP&A 在人力有限情况下的测算做法，部分经验未必最优。后续应让 AI 系统建模、从历史数据中学习。反馈不代表财务已签署蓝图或批准全部规则，意臣如何采纳仍待核对。

- **业务因子。** I2、I3、I9 建议把开店、关店和新品／新系列的影响指标由仅看销量（Qty）扩展到销量及平均售价（ASP）。原表已有新品蚕食旧品的考虑。因子仍为 8 类。
- **门店差异。** J36 建议结合城市级别、分店级别、门店形象和店龄学习，进一步评估直营、寄售、批发等经营属性。
- **翻新影响。** J44、J47 明确不能给所有翻新店套用 15% 增长。复业后增幅应考虑形象有无变化、城市及门店级别，同时纳入装修闭店期间的销售损失。

**下一版评审建议。** 让意臣逐条说明以上反馈如何体现在因子映射和模型中，展示翻新停业损失、临时摊位销售和复业增量的净影响，区分明确业务定义、现行经验及需数据验证的假设。

依据为 [Anita 12 月 21 日 15:16 回邮](https://chatgpt.com/library?file_id=libfile_fde3_f-567206236094819192bf7bd0ae903697_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[人工规则反馈版](https://chatgpt.com/library?file_id=libfile_fde3_f-5f3dc04cb7108191a823feccf7af68a8_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[因子反馈版](https://chatgpt.com/library?file_id=libfile_fde3_f-c2fde5acdee08191ac5548313a9fa01a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。逐格对照 12 月 16 日存档的[人工规则原稿](https://chatgpt.com/library?file_id=libfile_fde3_f-c5add6778fac8191a4678794e45ec926_15583dc88e508191963b6ed2390f4d47&account_id=personal)与[因子原稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8c604dd8cd288191975ef301af138dbf_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v189 · 2026-12-22。补记下午形成的 Dry Run 中英文进度表及 FY26 Mar-25 门店类型映射，标明状态表和门店数口径仍须统一。

## 12 月 22 日下午｜Dry Run 进度表与 Mar-25 门店数口径

### 进度表应保留一个权威状态源

- [中文版进度表 v1](https://chatgpt.com/library?file_id=libfile_fde3_f-135ab86178c0819187a97890c1d06f2a_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[英文版进度表 v0](https://chatgpt.com/library?file_id=libfile_fde3_f-c7e010d609648191bca7fe3cec6077fe_15583dc88e508191963b6ed2390f4d47&account_id=personal)均覆盖 12 位责任人及同一组 Workstream，并附 DR-01 至 DR-06。
- 中文版的 All uploaded?、All checked? 当前均为空；英文版仅 Rita Zhang 的两栏写为 Yes，其余为空。两个文件不能同时作为实时状态源。需先确认以哪个文件为主，合并 Rita 的状态及后续更新，避免中英文分别维护后产生不同完成结论。
- 只有全部上传且与底稿复核无误后，两栏才可同时选 Yes。DR-01 至 DR-06 仍未关闭，Rita 的完成状态也不能推导其他模块或门店数口径已经核准。

### 2025 年 3 月门店数新增核对依据

[按门店类型整理的最新工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-fb817348b03081918416bd188003553f_15583dc88e508191963b6ed2390f4d47&account_id=personal)列示：

| 范围 | Mar-25 总数 | Self-operated | Franchise (Wholesale) | Franchise (Consignment) | 加总检查 |
| --- | ---: | ---: | ---: | ---: | --- |
| Total new | 6,644 | 1,854 | 2,621 | 2,169 | 1,854 + 2,621 + 2,169 = 6,644 |
| Retail new | 6,498 | 1,745 | 2,624 | 2,129 | 1,745 + 2,624 + 2,129 = 6,498 |

**口径边界。** 以上是 Mar-25 工作簿中的 Total new 和 Retail new 两个层级，不等同于上午会议用 4 月期末、开店和关店临时倒推的 6,487，也不等同于 Mar-26 清理重复后的 5,689。交给 Fiona 录入前，须确认目标是 FY26 Mar-25 Total 还是 Retail、对应系统层级及与 Apr-25 opening 的衔接；未取得确认前，不以任一数字替代另一口径。

前版记录：版本：v188 · 2026-12-22。补入 Planning Tool 8+4 Dry Run 第二天的排查进展、Vivian 交给 Sampson 的四项工作及 12 月 23 日早会安排。

## 12 月 22 日｜Planning Tool 8+4 Dry Run 进度、用户复核及数据交接

依据 10:07–13:06 的[系统上线前问题排查协调会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-560745d21a5c8191974c902082e0aba1_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[原始录音](https://chatgpt.com/library?file_id=libfile_fde3_f-7b19cfb5bab08191974dc437b3deb0da_15583dc88e508191963b6ed2390f4d47&account_id=personal)。已核听点名交办、进度选项、模板交接、门店数和关单等关键片段。时间均为录音相对位置。

### Vivian 交给 Sampson 的工作

| 事项 | 具体动作与完成条件 | 录音位置 |
| --- | --- | --- |
| 收集进度 | Sampson 提议 12 月 22 日下午在群内收集。Vivian 建议在已分享的 Issue Log 加一个进度页，行列出用户，列覆盖所有要提交的 Tab，包括 Store Count、Store Concept、Topline、Collection、P&L、CAPEX、Inventory 等。每人逐项选 Not yet started、Work in progress 或 Completed and checked。只有已上传并核对数字才选最后一项，方便 Aaron 判断可复核范围。FY28 可沿用。 | 02:44:21–02:47:28 |
| 更新 Issue Log，跟进用户确认 | 表已发到 Teams 群。状态旁加备注或跟进行动，写明谁做了什么、还在等谁。先找 Winnie Wong 复测 003 国际市场的上传层级问题。Fiona 判断可能已处理，仍须由提问人验证并同意，再由用户或项目组更新状态并关闭。明确不加 Impact to Go Live 栏。 | 02:48:10–02:50:33、02:51:35–02:53:24 |
| 收齐最终上传模板 | 通知用户核对 FY27 8+4 全年数据后，将实际上传且核对无误的最终 Upload Template 放到 Teams 群共享文件夹。汇齐后交 Dennis／Novus，下周由其提取前 8 个月实际数，转入 Actual scenario，用户无需再录一遍。后续形成 9+3 时补入 12 月实际数，沿用 8+4 中最后 3 个月的预测。 | 02:38:23–02:41:04 |
| 补 FY26 期初门店数 | Sampson 整理 2025 年 3 月期末门店数，核对底稿后交 Fiona，由她录入 Actual，再核对是否带到 2025 年 4 月期初。Vivian 会上用 4 月期末 6,407 家加关店 93 家、减新开 13 家，倒推期初 6,487 家。此为倒推值，未确认交付或补录。 | 02:21:36–02:21:51、02:28:09–02:31:51、02:54:03–02:54:19 |

**12 月 23 日（周三）早会。** Sampson 和 Vivian、Aaron、用户一起过各页签进度与未结问题，分清哪些已核对、哪些待复测、哪些仍待处理。Vivian 表示当天下午来不及逐条跟进的可在早会核实，未限定当天全部关闭（02:49:07–02:49:37、02:53:24–02:53:49）。

### 本次已厘清及仍需跟进的事项

- **两个财年的门店数分开看。** 2026 年 3 月因 CN Retail Only 与区域数据重复，清理后 Sampson 现场核对期末总数为 5,689 家，衔接 FY27 期初。Actual 期末数可直接录入，因此这次核对不能证明 FY26 期初已补齐。2025 年 3 月仍需按上述分工处理。更早月份的区域明细及其他 FY26 指标未确认全部核平（01:39:56、02:27:10–02:28:41、02:42:05–02:43:45）。
- **Group Elim。** Vivian 最初请 Sampson 确认抵销范围并引导 Aaron 查 Level Mapping。随后她已发截图并直接说明，能区分来源的放 Group Elim CN 或 HK，无法归属的放 Others。Aaron 表示清楚，可按已答复跟踪，实际上传及核数由 Aaron 跟进（02:16:09–02:17:51、02:25:52、02:36:14–02:38:00、02:50:33–02:50:57、02:53:07–02:53:22）。
- **CAPEX。** 金科反馈三列 Override 导入成功但 CAPEX 和 OPEX 未汇总。金科负责截图并登记，Fiona 与 Dennis 核查明细和报表显示。新店临时编号、缺少的维度值需另行确认统一规则，先用已有编码测试（01:01:38–01:03:29、02:32:02–02:36:09、02:54:19–02:54:55）。
- **其余问题。** CN NOP 各分项核对后，汇总显示仍与底稿有差异，已请提出人登记，原因待查（00:47:16–00:52:07）。沈娜的周转计算仍待 Dennis 回来核对（00:01:34–00:02:20、00:33:20）。尚未取得 Zoe 完整文件复测通过的确认。

前版记录：版本：v187 · 2026-12-22。补入 Planning Tool 门店统计异常排查，明确 closure 符号、FY27 opening 缺口、跨市场核查及当日上传安排。

## 12 月 22 日｜Planning Tool 门店统计异常与当日动作

依据 09:40–09:55 的[系统数据异常排查协调会议智能纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-37c0483b3b4c8191b964a39696713a6f_15583dc88e508191963b6ed2390f4d47&account_id=personal)。会议将门店数异常分为输入符号和期初数据两类，尚不能写成已经修复。

| 已核实事项 | 当前判断 | 责任与下一步 |
| --- | --- | --- |
| Closure／Business Mode Change 符号 | 关店及关店相关的经营模式变更应填正数；本轮出现负数输入，导致计算逻辑及门店总数异常。 | Rita 将相关关店数据统一改为正数，再检查修正后是否仍有公式或逻辑问题。完成须以报表复核为准。 |
| FY27 opening 与 ending | FY27 opening 数据尚未载入，导致 ending store count 无法正确计算，并出现 store concept 不一致。 | Fiona 当日载入 FY27 opening，并回查此前称已上传的期初数据。载入动作不等于期初、期末和概念维度已经核平。 |
| 市场范围 | 当前发现不能只按中国市场处理；香港和国际市场也要检查是否存在相同的 closure 负数输入。 | 按市场逐一复核 closure／模式变更符号及门店汇总，保留复测结果。 |
| 当日支持与上传节奏 | Fiona 次日将没有 Norbert 团队支持，因此会议要求用户尽量在当日提前上传；CAPEX／Capbox 等资料可按已准备部分分批上传，不必等整份底稿完成。 | 在工作群同步 closure 正数规则，联系用户确认上传进度；分批上传用于尽早暴露问题，不能据上传时间判定提交完成。 |

**问题跟踪衔接。** [12 月 21 日 Dry Run 问题清单](https://chatgpt.com/library?file_id=libfile_fde3_f-83a8537257c0819196462e93e65b6432_15583dc88e508191963b6ed2390f4d47&account_id=personal)目前保留 DR-01 至 DR-06，覆盖周转差异、QTY、Inventory per Store 及香港／国际上传权限，均未标为已解决。12 月 22 日的门店数、closure 符号和 FY27 opening 应作为新增问题继续登记，不覆盖前六项；本轮未取得清单已追加的回执。

**证据边界。** 智能纪要部分内容由系统生成，且会议记录的是排查结论与行动安排。未取得修正后报表、跨市场复测、opening 载入回执或用户完成确认前，不把上述事项记为关闭。

前版记录：版本：v186 · 2026-12-21。补入 Planning Tool 一期 8+4 Dry Run 首日答疑，记录 Vivian 点名要求跟进的库存周转差异、追加问题和上传权限核查。

## 12 月 21 日｜Planning Tool 8+4 Dry Run 用户问题排查

依据 15:13–18:10 [系统测试问题排查协调会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-ca95a9bd9b70819185625bc01d437b26_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[原始录音](https://chatgpt.com/library?file_id=libfile_fde3_f-0f83f47863148191814a46f04322cfa6_15583dc88e508191963b6ed2390f4d47&account_id=personal)。时间均从录音起点计算。已核听点名、问题描述和分工等关键段落。

**Vivian 在 02:53:06 左右明确请 Sampson 和 Fiona 记录沈娜刚提出的两项周转差异。** 逐字稿漏掉了 Sampson。Vivian 认为相差一天影响不大，可待 Dennis 下周回来后复核。沈娜紧接着补充两项显示问题，建议分开登记。下表列的是待核问题，原因尚未确认。

| 提出顺序 | 沈娜反馈的现象 | 复核重点 | 录音位置 |
| --- | --- | --- | --- |
| 点名记录 1 | 3 月 31 日按货类核对，系统周转天数与线下直接按天计算的结果相差约 1 天。 | Vivian 记得先按财年累计天数（YTD）算周转天数，再折算为月。沈娜怀疑系统先算月再转天。请 Dennis 核对计算顺序、折算及取整规则。 | 02:51:27–02:51:57、02:52:29–02:53:11 |
| 点名记录 2 | TF、家品等部分新货类在 10 月或 11 月才开始销售。沈娜观察到系统似从 4 月起计，造成周转天数偏差。 | 对照财年起点与首次销售月份，确认首销前无销售期间是否纳入累计天数。业务尚未确定改法。 | 02:51:57–02:52:29 |
| 追加 1 | 仅上传金额，未上传件数，Product COGS QTY 却有数。 | 查数量来源、公式和行映射，确认是否引用了其他数量数据。 | 02:53:11–02:53:35、02:54:08–02:55:19 |
| 追加 2 | KPI 下 Inventory per Store（店均库存）为空。 | 核实计算分母的门店数由用户上传还是系统关联，检查对应层级和期间是否有值。原音说的是「店数」，与上一项「件数」分开。 | 02:53:35–02:53:58、02:54:51–02:55:19 |

**排查进度。** 沈娜已上传存货金额和 Product COGS，钟表、电商等起初均无周转数。Fiona 与 Dennis 沟通后表示将调整公式，00:54:52 已反馈恢复出数，沈娜随后完成部分对账。不能把恢复出数等同于计算已核准，也未证实早期猜测的层级、Above 100K 或 QTY 缺失为根因。全货类总计不显示另有筛选原因，现场指导在 Store Type、Product Category、FG/RM 等维度勾选顶层，待沈娜复核（02:06:15–02:22:52）。

### Vivian 另请 Fiona 跟进的上传问题

- **Zoe Cheung（014 库存）**。香港库存多科目合并上传出现访问报错，去掉 QTY 仍有报错。单独试传 Retail 显示完成，首个页签可见数据，完整文件待重试。核对 HKMO Entity 下香港及海外库存和 OTB 的实际权限与映射（01:06:45、01:30:31、01:41:52–01:51:56、02:47:38）。
- **Winnie Wong（003 国际市场）**。上传 RSV、Revenue、COGS 时提示一个或多个层级或科目无导入权限。Fiona 用收到的文件可走到最后一步，初步怀疑层级权限。应核实 International 全市场损益及跨市场 HOF／HJ 的授权，保留内地及港澳其他业务的权限限制（01:52:02–01:59:50、02:46:48–02:50:23）。Vivian 于 02:56:58 再请 Fiona 查两人的问题，尚无完整复测通过记录。

### 首日跟进与已解释事项

- **问题清单（01:03:16–01:05:30）**。Sampson 请 Fiona 将跟踪表及说明发到 Teams 群，供所有 Dry Run 测试者登记尚未解决的问题。现场已解答的操作问题可另存 FAQ。尚未确认清单已发或以上各项已录入正式清单。
- **版本与重传。** Rita 误选 Actual 上传 SSSG，先核影响期间及原值，再用正确数据覆盖，未确认已纠正。普通数值重传覆盖对应数据，明确填 0 才会清零，留空保留旧值。Modeled Sheet 有新增或替换等导入模式，Cube Sheet 无同一选项。024 A&P 仅作演示。导入与 Dashboard 查看需选同一 Dry Run 版本（00:57:08–01:00:32、01:25:57–01:30:20、02:34:58–02:41:04、02:56:07–02:56:49）。
- **业务复核与交接。** 已包含在市场总数内的 HOF／HJ，单列金额并在相应 Elim 等额冲回，单看品牌时排除抵销（00:04:15–00:07:06）。用户上传后先与底稿自核，再通知 Sampson 和 Vivian，本轮由 Aaron 跟进合并。上传时间不能证明已完成。FY28 需结合提交日历确定各市场截止点、完成回执及管理员锁定安排，会上举例的时间未定案（01:40:24–01:41:39、02:41:15–02:46:48）。
- **FY26 实绩核对（02:24:39–02:32:35）**。Sampson 拟把原始邮件和范围转给 Fiona，请其协助从后台导出 P&L、库存、OTB、现金流和资产负债表实绩，再与 FP&A 原表核对。未确认已导出。

前版记录：版本：v185 · 2026-12-21。补入 Vivian 在 Planning Tool 一期 Dry Run 说明会后发出的 FY27 8+4 层级映射 v2 和 Mimic Template 操作指引。

## 12 月 21 日｜Planning Tool 一期 8+4 Dry Run 填报与上传

Vivian 在 13:30 说明会后于 14:16 [发邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-f86c3a6432a08191b7147a6740cddead_15583dc88e508191963b6ed2390f4d47&account_id=personal)，抄送 Sampson 和 Dennis。本轮填报查阅[8+4 Forecast Level Mapping v2 和 Working Tips](https://chatgpt.com/library?file_id=libfile_fde3_f-1926e5c25acc8191b0a47e9b22d68a0d_15583dc88e508191963b6ed2390f4d47&account_id=personal)中的 `Final_Level_261221`。与 12 月 11 日版相比，Z 列现列原材料库存，OTB 移至 AA 列，资产负债表和现金流量表移至 AC 列。

### Vivian 建议的工作方法

1. 在自己的 Excel 模型内建立与系统导入模板同结构的 Mimic Template。用直接引用、VLOOKUP 或 SUMIF 等公式关联模型数据，模型更新时自动取数。
2. 每次从 Workday Adaptive Planning 下载新的独立上传模板，核对目标版本、科目、层级、产品类别、月份和单位。保留模型内的公式，将明细**仅粘贴为数值**到上传文件，再上传该文件。
3. `3_MimicTemplate` 第 2–8 行以 HKM Retail 的 Revenue 为例。源表 `OwnModel` 按百万列示，示例乘 1,000,000 转为元，已按元或件填列的数据无需重复放大。4–7 月七个品类共 28 个示例数与 `2_Workday_TemplateForUpload` 第 22–28 行一致。示例未覆盖全年，也不能据此认定系统已导入。
4. 按 12 月 17 日晚会议安排（v182），业务本轮在 FY27 8+4 Dry Run 提交全年 12 个月，2026 年 4–11 月为实绩，2026 年 12 月至 2027 年 3 月为预测。附件 `1_Workday_Template` 的 Actuals 截图演示下载位置，不能据此改投 Actual 场景。

### 本轮按模块选择层级

| 模块 | 关键填报位置 | 工作表依据 |
| --- | --- | --- |
| Topline、费用、P&L | HKM 零售损益用 HKM Retail，门店成品库存另用 HK Retail (Only)。CN、HKM、Intl. 分列 HJ 和 HJ Elim，SCM 本身及抵销也分列。HOF Wholesales (US) 包含美国及由美国供货的 HOF APAC。 | K–R 列，L72、X73、O35–36、O83–84、O112–113、P55／57、P152／154、N136 批注 |
| 成品库存 | 门店与仓库分开。中国、香港、国际仓分别用对应的 Warehouse (Inventory)。 | W23、W38、X73、X87、X103、X117 |
| 库存调整、原材料库存、BS／CF | 对应实体分别用 CN Entity (Only) 或 HKMO Entity (Only)。集团库存抵销另列 Group Elim (Only)。 | Y、Z、AC 列第 62、159 行，Y187 |
| OTB | 内地和香港成品 OTB 分别用 CN Warehouse (Inventory) 和 HK Warehouse (Inventory)。原料 OTB 列在 SCM (HKMO) 下的 Raw Material。国际仓仅见库存映射。 | AA38、AA87 批注，AA153 及层级图 |

**与 EUT 手册的衔接。** 本轮库存调整按 Y62、Y159 的实体层级执行，与 v1.0 第 74 页图及第 77 页正文一致。第 77 页表格仍写 Market Total，需统一表述。该附件说明填报层级，未确认 014 实际可写权限，也未解决 SG&A 的 Standard／004 或 RM Gold OTB 的 016／017 选表问题。示例模型沿用 Gold products (TF) 旧名，沿用 12 月 17 日 Topline 仅保留一行 Bullions (TF) 的口径，避免重复填报。

前版记录：版本：v184 · 2026-12-21。补记 Vivian 对三家供应商数据集成的跟进要求，接续同日周会记录。

## 12 月 21 日｜三方数据集成跟进

- **Sampson 与 Vivian 先复盘遗留事项。** Vivian 在[上午 10:17 的 Teams 消息](https://chatgpt.com/library?file_id=libfile_fde3_f-989dcdd8caac8191ac35c031a2f9cba8_15583dc88e508191963b6ed2390f4d47&account_id=personal)中问三方集成还缺什么，特别是哪些流程和耗时需要 Wing 参与确认。她提议当天上午再聊，后续讨论结果尚待记录。
- **共同整理一份三方都能按其执行的文件。** [周会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-3ae45f9a30bc8191b3ac9493fc5d06ff_15583dc88e508191963b6ed2390f4d47&account_id=personal) 35:27–37:33，Vivian 提出沿用 Sampson 已发的初稿，汇总 12 月 3 日、8 日的讨论和未决事项。会后需向意臣重申 PT 一期无接口，过渡期由用户线下调整后在 AI SF 导入。整合稿应区分各系统上线前后的交接方式，覆盖 PT 向 o9 提供月度货类销售成本、o9 向 PT 回传 OTB 和预计自然月末库存的安排。
- **先分别复核，再共同评审。** 请意臣、Novus 和 o9 逐家指出遗漏或理解差异。波哥建议节后再共同审阅整合结果，Vivian 同意（37:38–38:21）。考虑休假，可能排在 2027 年 1 月。会议日期、交稿期限及发邀人均未指定。
- **建议带给 Vivian 的问题清单。** 结合 Anita 与 Wing 的分工讨论，逐项确认 AI 基线是否作为起点、谁与区域核对销售目标及业务举措、谁审核和锁版、何时交给财务。将业务复核时长和供应商系统处理时长分列，再核滚测排期。以上为待核问题，Wing 的具体权限、耗时及参会安排尚未确定。

前版记录：版本：v183 · 2026-12-21。更新 AI Sales Forecast 周会确认的 PT 一期过渡流程、三系统整合分工、模型评审和零售运营参与安排。

## 12 月 21 日｜AI Sales Forecast 周会

- **PT 一期无数据接口（20:08–23:00、36:39–37:05）。** Vivian 明确确认。PT 二期集成就绪前，线下调整预测，由用户通过 AI SF 页面导入，意臣需在自动化方案中覆盖这一常规操作。供应商原稿中的一期接口场景已撤回。PT 二期尚未启动，CAPEX 尚未取得，上线时间及二期接口细节待定。
- **Vivian 与 Sampson 统一整理三系统方案（32:11–38:21）。** 12 月 3 日和 8 日讨论已有初稿，整合版尚未共同确认。需覆盖各系统上线时间差、AI SF 与 PT 衔接，以及 PT 与 DSC/o9 的库存、OTB、COGS 交接。先发意臣、Novus 和 o9 核对，再约三方共同评审，可能在 2027 年 1 月。
- **零售运营的参与范围待落实（03:41–04:12、06:28–07:20）。** 意臣预计本周中发出需求收敛清单，由新红、Sampson 协调评审。结合 Anita 与 Wing 的分工讨论，Sampson 需确认零售运营中台由谁参与、确认哪些业务流程与需求。具体操作人、签核权限和处理时间待定。
- **模型与因子（23:35–30:12、38:21–41:56）。** 波哥要求意臣全面复核并重新提交模型首稿，先与 ICC/IT 确认可行性，再向 Anita 和财务说明业务逻辑。AI SF 一期八类因子和影响指标待业务确认。ICC 要求系统支持配置新增因子并纳入维保。业务能否自助配置待澄清，加盟商铺货支持仅为 Anita 提出的案例。
- **数据与环境（03:12–04:54、05:11–07:56、30:49–32:07）。** 意臣预计 12 月 21–22 日提供与 DSC 现有字段的比对及新增字段清单。o9 UAT 尚未恢复，VPN 白名单待核。本周先出自动化框架，待实测后补完整方案。AI SF 与 DSC 共用单租户的风险措施继续跟进。

依据为 2026 年 12 月 21 日 09:59–10:42 [AI 销售预测项目周会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-9019cf1a0f808191b72f7c8e84eca317_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-3a91701e4ca48191884ca8115a2a50e8_15583dc88e508191963b6ed2390f4d47&account_id=personal)。已核听关键段落，时间戳按会议相对时间标注。

前版记录：版本：v182 · 2026-12-21。补录 12 月 17 日晚 Planning Tool 演练安排、Wing 团队参与需求评审及三方跟进。

## 12 月 17 日晚｜预算系统演练与 AI Sales Forecast 需求评审

### Sampson 与 Vivian 在 12 月 21 日当周的跟进

- **先审首稿，再确认蓝图（10:10–12:42）。** Sampson 拟与 Vivian 先看意臣首版用户需求清单，向 Ivy、Anita 反馈。Anita 已在与 Wing 沟通。Vivian 提出在锁定需求前，让 Wing 了解项目目标、已有需求和预期输出，尽早提出补充或修改意见，避免设计返工。拟邀 Anita、Ivy 及波哥、军爷、新红等项目成员参与，具体会次、日期和名单待定。
- **三家供应商的遗留事项（12:43–13:42）。** Vivian 希望与 Sampson 复盘除流程外仍有哪些问题未解决。Sampson 已和供应商确认下周一 AI SF 会议议题并通知 Anita。会议材料当时预计 12 月 17 日晚或 18 日早提供，交付状态另核。与意臣首版用户需求清单分开跟进。
- **项目分工（13:43–17:47）。** Karen 关注 DSC 如何评估 AP 准确性，此项归 DSC 跟进。Vivian 表示会与新红再沟通数据流汇报分工。她提及 Wing 团队加入后可讨论是否由 ICC 牵头，会上未决定调整现有 Finance 与 ICC 共同牵头安排。

### Planning Tool 一期 Dry Run

- **场景与期间（05:52–08:22）。** 生产环境演练选 FY27 8+4。业务可沿用 Prelim 9+3 的称呼。2026 年 4–11 月为实绩，2026 年 12 月至 2027 年 3 月为预测。计划 2027 年 1 月补入 12 月实绩后形成 Final 9+3。Training 仅供练习。会上共享屏幕时确认演练场景已开放 12 个月，用户实际上传结果另核。
- **上传顺序（02:55–05:27）。** 当时 FY27 Actual 场景尚缺前 8 个月实绩。由业务用户先上传全年 12 个月到 Dry Run，自行核对后交回各自的上传模板。Novus 再逐份剔除后 4 个月预测，只将前 8 个月载入 Actual。这是本次演练安排，后续要核实模板回收和实绩导入结果。
- **模板和培训（00:23–02:52、05:27–05:51、08:33–08:50）。** Topline RSV 的 TF 暂保留 Bullions 单一项，不单拆 Gold Products。Wholesale 先录含 High J 的总额，再单列 High J 并作等额抵销，确保可单独提取且合计不重复。此处仅说明模板列报，批发收入预测方法仍待 Finance 内部讨论。12 月 18 日培训计划先讲通用操作约 1.5 小时，再分三组。资产负债表和现金流量表不单开分组，已提醒 Dennis 将相关章节及系统访问链接补入手册。

依据为 2026 年 12 月 17 日 18:09–18:27 [Budget System Dry Run & Project Alignment Meeting 智能纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-acae29b835888191bf6afc156775c6a0_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-f4476e4b135481918f6607545b403233_15583dc88e508191963b6ed2390f4d47&account_id=personal)。12 月 21 日补录，已核听关键段落。发言人结合称呼和项目分工按 Vivian、Sampson 归纳。

前版记录：版本：v181 · 2026-12-17。补入给 Vivian 的下周三项目 Teams 高层同步口径及用户删改要求。

## 12 月 17 日傍晚｜给 Vivian 的下周三项目 Teams 同步口径

本次只保留管理层需要看到的关键动作，具体业务背景和会议细节继续留在项目记忆，不全部搬入 Teams 消息。

- **AI Sales Forecast。** 下周一先向 Anita 提交 Weekly Interim Report；考虑 Ivy 下周休假，详细汇报并入 12 月 29 日下次周会。同步跟进意臣首版 User Requirement List。给 Vivian 的本轮 Teams 摘要不加入“协调财务内部讨论 Wholesale Revenue 预测逻辑及 AI SF／PT 分工”，但项目事实仍按下午会议记录保留。
- **Planning Tool。** 重点是 12 月 18 日 EUT 和下周 Dry Run。Sampson 已建议 Dennis 建立 tracking list，集中记录和跟进 Dry Run 期间发现的问题。Teams 摘要不写 Aaron 验证数据调整／重提／合并及操作耗时，也不延伸评估对 2027 年 1 月 FY28 正式预算提交的潜在影响。
- **DSC – MFP & OTB。** 上周已协助 Elsie 与 o9 及相关业务团队完成中英文字段命名的最终确认。后续状态仍须以清稿、系统配置及实际签收回执为准。

该删改只约束本轮面向 Vivian 的高层 Teams 表述，不删除原会议事实、技术待办或历史来源。

前版记录：版本：v180 · 2026-12-17。同日下午 AI Sales Forecast 需求研讨会录像补充。

## 12 月 17 日下午｜录像复核

[12 月 17 日 Teams 录像](https://chatgpt.com/library?file_id=libfile_fde3_f-2898353841908191bf5c01a76c3bc836_15583dc88e508191963b6ed2390f4d47&account_id=personal)与下方 v179 的录音、转写属于同一场会议。以下按录像计时，原录音相应时点约晚 1 分 49 秒。抽查共享画面和重点原声，会议约 01:01:06 结束。

- **Ivy 交给 Sampson 的事项（17:25–18:49）。** 查看 Anita 下周休假及空档，协调 Ivy、Anita、Vivian 内部讨论批发收入，再由财务反馈意臣。直营、寄售按规则换算货品收入，关账会计调整由 Planning Tool 处理。批发估算方法和系统分工仍待定，1–2 个月仅为举例。
- **Anita 与 Wing（46:17–48:15）。** 由 Anita 在下一轮滚测前先谈两团队如何配合，拟请意臣为零售运营介绍工具、进度与驱动因素，并邀请其参与关键流程设计。会议日期及逐环节权限未定。
- **蓝图复核。** Ivy 要求可识别已推 PT 但尚未补实的版本和补实后的版本，供应商演示名称待确认（19:11–19:35）。另发现同店示例第 2 期的销量明细与汇总均为 8，增长表填 7，公式仍用 8，待意臣核对（29:30、30:46）。这是录像复核发现，仅涉及演示样例。

版本：v179 · 2026-12-17。下午 AI 预测项目需求研讨会补录。Ivy 请 Sampson 协调财务内部收入讨论，Anita 先与 Wing 沟通滚测分工。

## 12 月 17 日下午｜Sampson 的收入讨论安排与 Anita、Wing 的协作

**Ivy 点名 Sampson 跟进（19:15–20:50，待安排）。** Anita 下周有几天休假，先查看她在 12 月 21 日当周的日历，协调 Ivy、Anita、Vivian 的共同空档。FP&A 先讨论批发收入（Wholesale REV）如何估算及 AI SF、Planning Tool 的分工，形成内部意见后再反馈意臣。会上未指定会议日期或反馈截止日。

- **财务会的决策点。** 直营、寄售按规则从 RSV 换算 REV，关账会计调整在 Planning Tool 处理。批发尚未定案，需讨论加盟商取货节奏、回仓与关店撤场，AI SF 是否先估、PT 如何调整及与最终收入核对。滞后 1–2 个月只是 Ivy 举例，未确认为规则。（13:08–20:25）
- **Anita 先与 Wing 对齐（48:05–50:14、54:20–55:12）。** 零售运营牵头 Topline，RSV 由 Wing 团队与财务共同推进。9+3 接近完成，Anita 拟在接下来约一个月内、下一轮滚测前（约 2027 年 1 月）与 Wing 先谈两团队如何协作。同期拟请意臣向零售运营介绍工具用法、项目进度、驱动因素与设计方向，随后邀请相关代表共同设计蓝图和流程，逐环节确认谁输入什么、谁审核、谁有权限。具体人选和日期待确认。[Wing 两场介绍会工作稿](https://chatgpt.com/library?file_id=libfile_fde3_f-33979a57d5e08191907dfda181c2f848_15583dc88e508191963b6ed2390f4d47&account_id=personal)中 Finance／ICC 内部说明、意臣案例演示及圣诞周安排仍为建议。
- **另列待办。** Anita 另与 Ivy 商量新系列增量归 AI Trendline 还是 PT 的业务举措。意臣请 Anita 优先核对因子清单与人工规则清单，预计 12 月 21–22 日左右提供初版用户需求清单。该时间仅指预计交件，不能作 Wing 会议或需求签署日期。（45:13–47:02、01:00:57–01:02:37）

依据为 2026 年 12 月 17 日[下午研讨会转写](https://chatgpt.com/library?file_id=libfile_fde3_f-6da44470c764819181ad62ed6a3dbf06_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-70aa35db6e7c819191ff51cd79a18276_15583dc88e508191963b6ed2390f4d47&account_id=personal)。抽听了 19:15、21:00、48:05–50:04、54:20、58:10、01:01:59 等相对时间附近原声。Sampson、Ivy、Anita、Wing 按点名与上下文统一。与上午的模型框架评审分开记录。

版本：v178 · 2026-12-17。补入 AI Sales Forecast 模型框架首轮业务评审、内部复核 V3 及用户修订后的排期和决策称谓。

## 12 月 17 日｜AI Sales Forecast 模型框架首轮评审与 V3 复核

**本次先核业务规则，技术方案另行评审。** 意臣下一版须以 Finance 现行访谈及 Excel 测算方法为基线，逐项列出一期保留、修改、新增和未采用内容，说明原因、影响和待确认人。会上口述约 60%–70% 沿用现行方法，但未给可核对的分母或清单，不能据此认定范围、进度或准确率。

- **模型与输出。** 类别分群、月／周建模、门店拆分、QTY／RSV／ASP 路径、F／R 销售分流、库存结构、蚕食、开关店与情景模拟均须用真实历史数据比较。低销量高波动组合拟先汇总后拆分，仍需检验月周和层级汇总一致性；本次未批准最终算法或验收结果。
- **阶段材料。** [12 月 17 日内部复核 V3](https://chatgpt.com/library?file_id=libfile_fde3_f-6cf1e1d74500819184c9f017902d92dd_15583dc88e508191963b6ed2390f4d47&account_id=personal)继续跟进 81 条未关闭意见，优先级为高 18、中 59、低 4，取代 V2 的 19／58／4。意臣 12 月 16 日稿已改写第 3 章，第 5、6 章、流程图和四张清单仍沿用前稿。用户需求清单预计 12 月 21 日当周发出，具体日期、反馈期及责任人待确认。
- **排期与治理修订。** 下一轮评审日期由意臣 PM 提出，会议未确认具体日期。业务授权及与会议讨论不一致的流程事项，具体请 Ren Bo 与军爷确认，不再泛称 Management。Wing onboarding 两场工作稿仍属内部讨论材料，不代表 Wing 已接受分工、需求已签署或费用已批准。

依据为[12 月 17 日模型框架评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-3844077d897c8191818583ed9cc15fe4_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-a58bb95e281c8191a01630081f1589bf_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[Wing onboarding 工作稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8b1024cced908191b9a22aa66bc91468_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v177 · 2026-12-17。补入 Planning Tool 一期培训资料的共享盘入口、版本更新方式及访问问题联系人。

## 12 月 17 日｜Planning Tool 一期 EUT 资料以共享盘最新版为准

Dennis Chen 于 11:25 在《Planning Tool Phase 1 - End User Training》邮件中补充了 **User Manual** 共享盘链接，见[当天的邮件截图](https://chatgpt.com/library?file_id=libfile_fde3_f-9633719d7e6081918cec63d1af431afe_15583dc88e508191963b6ed2390f4d47&account_id=personal)。12 月 16 日 Sampson 发出的中英文 v1.0 附件保留为当日发放记录。后续查阅手册和配套资料时，优先查看该文件夹中的最新版本。

- **共享盘访问。** 请参训用户点击 Dennis 原邮件中的 User Manual 链接，确认可以打开共享文件夹。无法访问时联系 Sampson。Planning Tool 的 SSO 登录、Dashboard 或报表权限问题仍需及时同时联系 Sampson 和 Vivian。两项访问需分别检查。
- **资料更新。** 手册可能随时修订。Dennis 团队还会按需在同一文件夹补充系统维度映射清单（System Dimension Mapping List）等资料。截至本封邮件，清单仍属计划补充项，未确认已上传。
- **后续起草提醒。** Sampson 指出 12 月 16 日的培训邮件漏写了共享盘安排。今后起草 Planning Tool 培训、Dry Run 材料邮件或 Teams 通知时，核对是否提供可用的共享盘入口、请用户测试访问、注明无权限时的联系人，并说明最新版及后续补充材料的获取位置。只有截图时可指向具体邮件及链接名称，不猜测网址。

前版记录：版本：v176 · 2026-12-16。补核 Planning Tool 一期 EUT 用户手册 v1.0 的英文文字及 BS／CF 章节，保留仍需修订的材料缺口。

## 12 月 16 日｜Planning Tool 用户手册 v1.0 仍需修订的材料缺口

中英文 v1.0 已作为 EUT 正式附件发出，但**版本号前进不等于 v0.5 的审阅问题已全部关闭**。本轮以两份 88 页原件逐页核对后，保留下列培训后修订项：

- **英文文字仍未改。** 英文版第 12 页仍写 `rolls up toe HKMO entity`，第 14 页仍写 `natually users cannot`，第 79 页仍将连接异常写作 `may crush`。中文版已用正确中文表达相应意思；下一英文版仍应分别改为 `to`、`naturally` 及 `crash` 或更准确的连接失败表述。
- **BS／CF 独立操作章节仍缺。** v1.0 的目录、范围和培训议程均列 Balance Sheet／Cash Flow，导入说明也列 `Standard`；但正文从 P&L 转入 NOP、CAPEX、Inventory／OTB 后，未见独立的 BS／CF 操作章节。EUT 可现场补充，正式材料仍应补页或明确另附指引。

前版记录：版本：v175 · 2026-12-16。确认 Planning Tool 一期 EUT 中英文手册 v1.0 已发出，更新试登录要求，记录三处待核实的导入说明。

## 12 月 16 日｜Planning Tool 一期培训材料与登录安排

**Sampson 于 17:27 发出[培训邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-c59be0e1d9408191b278e0c23eaf56fb_15583dc88e508191963b6ed2390f4d47&account_id=personal)。** 邮件附件与单独上传的[中文手册 v1.0](https://chatgpt.com/library?file_id=libfile_fde3_f-7702c01057b88191a894a2c9956d6af3_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[英文手册 v1.0](https://chatgpt.com/library?file_id=libfile_fde3_f-99d705ac294c8191b957b95c1e550d43_15583dc88e508191963b6ed2390f4d47&account_id=personal)逐字节一致，各 88 页。后续 EUT 引用这两版，v0.5 保留作审阅历史。v172 中材料待发的状态已更新。

- **12 月 17 日（周四）**预计完成 SSO 配置。按 Sampson 拟发的 Teams 提醒，配置完成后由 Dennis 或 Sampson 在群内通知，所有 EDIT 和 VIEW 用户务必在**周四下班前**试登录。暂未见群通知已发、全员开通或验权完成的回执。v174 名单与权限待核项继续跟进。
- **12 月 18 日（周五）14:00–15:30** 在 Teams 举行 EUT 主场（香港／北京时间）。已发邮件要求两类用户在 14:00 前确认能登录并访问所需 Dashboard 和报表。提前阅读材料，操作问题可在培训时提出。登录失败、权限异常或会前需澄清的事项及时联系 Vivian 和 Sampson。缺席者须在本人开始 Dry Run 前看完会后分享的录影。
- **登录步骤（第 7 页，MFA 见第 82–88 页）**。在 Planning Tool 首屏填写 CTF 公司邮箱，密码留空，点击 Sign In。跳转至公司 SSO 页面后用工号验证，按提示完成 MFA，无需另设 Adaptive 密码。

### 培训前建议请 Dennis 核实的三处导入说明

中英文 v1.0 的相关图表一致。以下差异尚未取得系统验证结果，涉及这些科目时请同时查阅本表与 v173 的[导入截图](https://chatgpt.com/library?file_id=libfile_fde3_f-ff2523a7e3a08191b5ad55e8a8ab07fe_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

| 项目 | 资料差异 | 建议核实 |
| --- | --- | --- |
| SG&A / Other Expense | 第 46 页指向 004，截图第 43 行指向 Standard。第 61 页把 SG&A 和 Other Income 列于 Standard，未列 Other Expense。 | 分别核对费用与收入科目的实际模板，避免把 Other Income 和 Other Expense 混用。 |
| RM Gold OTB | 第 46 页及截图第 54 行归入 016。第 76 页把 Raw Material OTB – Gold (Kg) 及 Above 100K 项列在 017。 | 按科目代码、单位和维度核实黄金原料的目标表。FG OTB 为 016，RM Non-Gold OTB 为 017，两处一致。 |
| 014 存货调整 | 第 74 页图和第 77 页正文指向 CN / HKMO (Only)，正文称 Entity Total。同页表格将 Inventory Adjustment、Provision、Gold Cost、Other Adjustment 标为 Market Total。 | 确认允许导入的具体 Level 及代码，避免将市场和实体层级混用。 |

### 培训与演练操作索引

- **范围与版本（第 2–6、23–25 页）**。一期 FY28 预算沿用 Excel 测算，在系统提交、合并和管理版本。第 6 页以 9+3 展示完整流程。[12 月 16 日周会](https://chatgpt.com/library?file_id=libfile_fde3_f-8df43d6eb74881919a39c9b40ddf9d5d_15583dc88e508191963b6ed2390f4d47&account_id=personal)明确本次 12 月 21 日起的 Dry Run 不演练 Actualization，培训版本另设。第 11–13 页沿用 v0.5 层级图，不能用来确认 HJ 和 SCM 抵销层级已调整。
- **导入和复核（第 34–35、43–55、79–81 页）**。每次下载新模板，保留工作表名和首行表头。Standard 保留 Split Label 列并留空。Code 必填，Name 可选。离线名称可先填在 Code 列，再映射至已有维度、科目及层级。目标为 (Only) 时映射父层级，明细选叶节点。空白不会清除原值，单个数值可填 0 覆盖，批量清理请管理员处理。用 Explore Cell 和 Audit Trail 追溯差异。
- **分模块实操（第 59、65、69–71、74 页）**。Signature Collection RSV 在 Group (Only) 填报，Non-Collection 以差额公式向后复制，核对 Topline RSV。NOP 到 NP 在 Group (Only) 关闭 Copy Formula Mode，将第 1–2 行 NGP/NOP 以数值复制至第 4–5 行。门店 CAPEX 按面积与对应店型、层级及期间费率计算，分期查 Row Details。China Retail (Only) 分 Self-operated 和 Consignment，其他 Retail (Only) 选 Store Uncategorized。

前版记录：版本：v174 · 2026-12-16。核对 Planning Tool 的 SSO 用户清单、培训名单和只读权限要求，补入三处配置前需核实的资料。

## 12 月 16 日｜Planning Tool 一期 SSO 用户清单核对

**33 位具名用户均已填入 USERID，去除首尾空白后无重复。** [Configuration of SSO.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-e2433b902c608191a37a50812f56c159_15583dc88e508191963b6ed2390f4d47&account_id=personal) 中 `End_Users` 的 A–K 列与 [12 月 10 日用户名单](https://chatgpt.com/library?file_id=libfile_fde3_f-2f6cb258be608191ad1d3cefbd97252e_15583dc88e508191963b6ed2390f4d47&account_id=personal)逐格一致，L 列新增 USERID。此表已补齐工号，尚无 Dennis 完成后台配置或全员试登录的回执。仍按周会安排，预计 12 月 17 日完成配置，18 日 14:00 培训前试登录。

- **名单对应。** 第 5–21 行是 17 位具名 EDIT（含 3 位管理员），第 22 行为 HQ 占位，第 23–24 行预留。第 29–44 行是 16 位 VIEW。Vivian 和 Sampson 以外的 15 位 EDIT 及 16 位 VIEW 均与培训通知的姓名和角色匹配。
- **邮件去重。** [本次上传的培训通知副本](https://chatgpt.com/library?file_id=libfile_fde3_f-5fff26850fd8819198a9fa0a81f4f475_15583dc88e508191963b6ed2390f4d47&account_id=personal)与 Vivian 12 月 15 日 08:53 原通知的邮件编号、邮件头和正文相同，沿用同一记录。31 位收件人与表中参训名单按邮箱匹配 30 位，另 1 位 Jess Mok 的邮箱域名差异见下表。

### 建议与 ICC 和 Dennis 核对的三处资料

| End_Users 位置 | 核对结果 | 处理建议 |
| --- | --- | --- |
| L5 · Vivian Lau | USERID 开头有制表符和换行符。 | 核对传入后台的值是否已去掉前导空白。 |
| L42 · Arthur Leung | USERID 为 7 位字母数字组合，其余 32 人清除空白后均为 8 位。 | 与 ICC 核实原始标识，保留字母和原长度，不自行补零。 |
| D37 · Jess Mok | 配置表使用 @chowtaifook.com，培训邮件收件地址使用 @heartsonfire.com。 | 确认两者是否为同一账号的别名，并核实 SSO 实际绑定身份。 |

**业务权限仍须单独验证。** [Ivy 12 月 15 日 09:40 补充要求](https://chatgpt.com/library?file_id=libfile_fde3_f-f5bd63a6e4288191bedec5c5d9852cbb_15583dc88e508191963b6ed2390f4d47&account_id=personal)继续适用。伍琦应可查看 CAPEX 和电商 P&L，Anita 和 YZ 应可查看全部中国区财务数据。新表第 31、33、34 行仍分别列集团全层级、China Market、China Market，Dashboard 与 Reporting 只读范围均为 All。需核实实际可见范围及只读限制，不能凭 USERID 已填写判断权限已生效。

前版记录：版本：v173 · 2026-12-16。补入 Planning Tool 按模板导入的 17 项数据源与目标表对照，明确 SG&A / Other Expense 及各周期 SSSG 的入口。

## 12 月 16 日｜Planning Tool 一期 · Submit by Template 导入指引

依据 Sampson 提供的 [Submit by Template — Import Guide 截图](https://chatgpt.com/library?file_id=libfile_fde3_f-ff2523a7e3a08191b5ad55e8a8ab07fe_15583dc88e508191963b6ed2390f4d47&account_id=personal)第 38–57 行整理，供 EUT 和 Dry Run 查阅。第 43 行明确 **SG&A / Other Expense 选择 `Standard`**。此前 UAT 摘要中 `004` 对应的描述为 SG&A／Other Income 及 Reported GP／OP，后续查本图的费用导入入口时以第 43 行为准。截图未列出 Other Income、Reported GP／OP、A&P 或 Professional Fee 的独立映射，不能据此判断这些入口有变或 004 已停用。

| 原图行号 | 数据源（To Import） | 目标表（Import into Sheet） |
| --- | --- | --- |
| 40 | Store count (Store type) | `001_Store Planning` |
| 41 | Store count (Store concept) | `002 Store Concept Planning` |
| 42 | RSV/Qty/Revenue/COGS | `003_Revenue , COGS Planning` |
| 43 | SG&A / Other Expense | `Standard` |
| 44 | SSSG (M) | `001_Store Planning` |
| 45 | SSSG (QTR) | `005_SSSG_Quater` |
| 46 | SSSG (HY) | `006_SSSG_HY` |
| 47 | SSSG (FY) | `007_SSSG_FY` |
| 48 | Signature Collection RSV | `018_Signature Collection` |
| 49 | Balance Sheet | `Standard` |
| 50 | Cashflow | `Standard` |
| 51 | Key Metrics | `013_Key Metrics` |
| 52 | Inventories | `014_Inventories` |
| 53 | Inventories (Gold Balance) | `015_Inventories Supplement (no Prod Category)` |
| 54 | FG OTB / RM Gold OTB | `016_FG/RMGold OTB` |
| 55 | RM Non-Gold OTB | `017_RM Non-Gold OTB` |
| 56 | FX rate | `Standard` |

- **SSSG 按周期选表。** 月度与按 Store type 统计的门店数共用 001，季度、半年、全年分别用 005、006、007。第 45 行保留截图拼写 `Quater`。月度 SSSG 和 Signature Collection RSV 的入口与 11 月 17 日复核结果一致。
- **库存与 OTB 分开。** Gold Balance 使用不含产品类别的 015 补充表。成品 OTB 和黄金原料 OTB 共用 016，非黄金原料 OTB 使用 017。
- **第 57 行的映射说明。** 来源中的 Dimension、Level 和 Account 可采用不同格式，导入时系统会提示用户映射至 Workday Adaptive 已有项目。仍需核对匹配结果，不能假设系统会自动创建缺失项。此图用于查找导入入口，未验证具体账号权限或导入结果。

前版记录：版本：v172 · 2026-12-16。补入 Planning Tool 周会结论，更新 SSO 试登录、12 月 18 日培训实操、缺席人员跟进及 9+3 演练预案。

## 12 月 16 日｜Planning Tool 一期周会与培训准备

**生产环境已就绪，预计 12 月 17 日（周四）完成参训用户的 SSO 账号配置。** 12 月 18 日（周五）主场培训为 14:00–15:30（香港／北京时间），安排现场实操。按 Sampson 的会后要求，所有 EDIT 和 VIEW 用户均应在培训前登录一次。

依据 [12 月 16 日 14:57–15:28 会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8df43d6eb74881919a39c9b40ddf9d5d_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[原始录音](https://chatgpt.com/library?file_id=libfile_fde3_f-818fb5224c3c8191bf4e3bae2c791f42_15583dc88e508191963b6ed2390f4d47&account_id=personal)关键段落。下列时间为录音位置。主场时间沿用 Vivian 12 月 15 日通知，分场按会邀。

### SSO 和访问权限（04:54–09:47）

- Dennis 确认已归档 UAT 版本、清理测试内容。Sampson 和 ICC 李妙丹已通过 SSO 登录生产环境。首阶段对接完成，仍待李妙丹把用户工号交给 Dennis 做后台配置。Dennis 收到后争取当天处理，周四开放试登录。全员登录及按角色验权结果待核，尤其是 Ivy 12 月 15 日补充的伍琦电商 P&L、Anita／YZ 中国区全部财务数据只读范围。
- 当前在 Planning Tool 首屏输入用户名，密码栏留空，点击 **Sign In**，再按公司 SSO 页面提示验证。外网登录可能需额外验证，可参照材料附录（25:33–27:39）。ICC 期望通过专用链接直接进入公司认证页，Dennis 将向 Workday 查询可行性及替代方式。

### 培训及后续分工

- **会前通知。** Dennis 负责整理英文稿并核对中文译名。Sampson 拟随邮件提供中英文材料，提醒用户预读、试登录并核对所需页面。操作问题可在会上集中提出。登录失败、权限异常或会前需澄清的事项，及时同时告知 Sampson 和 Vivian。本次为邮件草拟，未确认材料已发出。
- **培训实操（14:45–20:12）。** Dennis 将单建培训版本，与 Dry Run 版本分开，演练时锁定培训版本。主场用 Excel 与系统示例帮助用户理解版本和层级，分段演示 Dashboard、报表和数据导入，预留跟做及答疑时间。按个人权限练习，VIEW 用户只查看、下钻。
- **分模块教学（20:12–25:33、28:54–30:43）。** 讲清多维模板、代码映射、输入与计算科目，以及分次上传的原因。P&L 分场重点带未参加相关 UAT 的 Aaron 逐步完成合并操作，便于他承担演练并与 Yetta 互相替补。CAPEX 讲假设、行明细及报表下钻。Inventory／OTB 讲提交层级、维度切换及市场层级调整。
- **培训后（25:33–28:46）。** Dennis 将在共享盘持续更新 FAQ。Ivy 请 Sampson 核对出席名单，向未参加者（如 Jay）发送录影链接或共享盘位置，提醒在本人开始 Dry Run 前看完。演练自 12 月 21 日（周一）起按原排期进行。

### 9+3 演练与一月备选方案（09:47–12:30）

本次 Dry Run 不演练 Actualization。Ivy 担心一月更新 12 月实绩时发生操作错误。Dennis 确认可以复制版本但不带数据，或仅清理指定模块（例如仅清 P&L，保留 CAPEX）。若实际更新出错，Ivy 的备选方案是在 2027 年 1 月首周重新提交含 12 月实绩的 9+3。会上未决定例行清空演练数据或要求全员重报。

前版记录：版本：v171 · 2026-12-16。合并五项目导出资料，补入意臣阶段初稿 V2 复核、Wing 团队分工、三系统接口及培训准备的核对结果。

## 12 月 16 日｜五项目记忆合并与近期跟进

**近期重点是让 Wing 团队在需求签署前复核业务分工，并请意臣用一版 9+3 样本演示从预测到拆店的全过程。** 12 月 15 日评审所述 8 个主题中 7 个有阶段结论。管理层认可三系统总体方向。需求范围、接口明细、版本、耗时和签核日期仍需逐项确认，最终文件先由 Vivian 和 Sampson 审阅。

### 01｜AI Sales Forecast

**意臣 12 月 15 日阶段初稿。** 可继续核对现状流程。确认范围前，建议请意臣补交报告第 5 章及附录引用的《需求清单》，按需求编号列明来源、SOW 对应章节、状态、分期及确认人，并修订第 5、6 章及影响金额的规则。首批六份材料未含该清单，邮件说明分批交付。现有资料未证实逾期、正式退回或签收。

| 复核材料 | 已核数量 | 后续使用方式 |
| --- | --- | --- |
| [12 月 16 日复核 V2](https://chatgpt.com/library?file_id=libfile_fde3_f-e101cec2dc308191a7654a878e424769_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 逐项意见 81 条，19 高、58 中、4 低，全部标为待复核。逐行索引覆盖 74 条人工规则、27 个输入输出节点、14 条手工表、8 项因子，共 123 条。 | 按修改位置追踪，同一主题可涉及多处。优先处理系统交接、金额、范围及验收。请意臣按编号回复修改位置、证据、负责人和预计日期。 |
| [原诊断清单](https://chatgpt.com/library?file_id=libfile_fde3_f-f19c74b1298881918e6ad22a055f4468_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 明细 26 项，10 P0、13 P1、3 P2。V2 对照表采纳 13 项、部分采纳 12 项、待验证 1 项。 | 采纳指内部复核意见。与 81 条有重叠，不相加，不据此判定供应商违约或系统发生损失。 |

- **分工与排期。** [12 月 15 日对接会逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-91937e3213908191bc22f456cfb5856d_15583dc88e508191963b6ed2390f4d47&account_id=personal) 00:19–04:24 与实发周报合读，统一写 Wing／Retail Operations。Wing 团队拟牵头销售总盘和区域举措，Finance 负责在 PT 录入假设、调整数字并编制 P&L。Anita 先确认代表，Sampson 同步 Vivian，拟于圣诞周安排 1–2 小时介绍。另核业务假设提供人、基线选择、区域及门店分配、锁版和发布权限。o9 就绪问题、财务参会限制、Wing 新增复核按实际影响分别记录。未批准固定延期或暂停。
- **12 月 17 日拟议专题。** 建议演示月底预跑 Trendline、月初补齐已结束月份的实绩并保留未来预测、选版、调整、拆店与对账。核对日历可调、自动及手动触发、防重复、例外重跑、历史版本恢复和下游撤换。金价若只维护 12 个月，请示范预测至第 18 个月时如何延展、审批和冻结。每月 9 日与季前月 25 日均为参考节点。
- **准确率与一致性。** [10 月 8 日签署版 SOW](https://chatgpt.com/library?file_id=libfile_fde3_f-1728935957108191b05a715d289c9df7_15583dc88e508191963b6ed2390f4d47&account_id=personal) §4.2.7 举例，12 个预测起点 × 6,000 家示例门店＝72,000 个考核值，75% 即至少 54,000 个达标。两数均指考核值，不能用作门店规模或 RMIP 覆盖量。验收用真实历史因子回测对实绩，运营追踪保留人工调整前冻结版。Consistency 比较不同起点对同一对象的预测，另核预测与实际 SSSG 的偏差口径。
- **样本边界。** 转营漏计旧行号导致 4 个百分点偏差是演算，仍须真实门店跨号对账。短期翻新不设 21 天同店剔除门槛。换新须保留旧金负 RSV，单独回收、空 Qty、TF 投资金范围、100K 分档及 FY24 历史重建另核。Mall Scale 已提供，使用方式待定。离线建模样本、o9 参考数据、CTF 实绩接入分开验证。工单 703038 和临时停机仍缺后续复测证据，不能推定当前仍在停机。
- **台账索引。** 蓝图 32 项 SF001–SF032、跨项目表 18 项 R001–R018、V2 修改意见使用不同编号。两份主记忆分别记载合并表 V8.5 和 V8.6，均报 18 未关、15 P1、1 CR、0 锁定。当前生效版本待原表确认。

### 02｜Planning Tool

- 生产部署已完成。12 月 16 日周会拟由 Sampson 主持，与 Dennis 和 ICC 核实 SSO、普通账号登录、实际可见范围及培训材料。伍琦保留 CAPEX 并加看电商 P&L，Anita 和刘艳遵（YZ）应能查看全部中国财务数据，需核 CN Entity 与 China Market 覆盖。三人均为只读。20 个编辑名额含 17 位具名用户，培训通知列 15 位 EDIT，未列 Vivian 和 Sampson，不能据此推断撤权。
- [用户手册 v0.5](https://chatgpt.com/library?file_id=libfile_fde3_f-ca5ff01de98881918518448b04a41124_15583dc88e508191963b6ed2390f4d47&account_id=personal)目录列 BS／CF，正文缺独立操作章节。第 77–78 页引用带生成标识的图片，第 12、14、78 页分别有 toe、natually、crush 用词或拼写问题。建议对照 Final_Level_261211 复核第 11–13、72 页层级图。未见修订版确认。12 月 18 日主场培训按原会邀，12 月 23 日内部演练与 Novus 支持时段分开。2027 年 1 月 FY28 预算通过 PT 提交。

### 03｜DSC／o9

沿用 [12 月 15 日 16:14 发出的双语表](https://chatgpt.com/library?file_id=libfile_fde3_f-a99adbfa85e08191adb64b76673912ac_15583dc88e508191963b6ed2390f4d47&account_id=personal)，已发待确认。Layout 的 K／L／M 为原名、英文、简中，N–V 已隐藏，含 T。除下文 v170 所列目标覆盖、期末周转、加盟口径及金重问题，另核 L280、288、411 的 Grouop 拼写，L305、320、426 的 Wholesale Price 能否准确表达金额。80 个英文位置含 Market，需按商品目标或市场层级分别判断。未改原表。AP 当前先落实组货数据、流程和版本管理，不能直接用作预测 Qty 上限。

### 04｜三系统集成

- PT 按内地总盘 × 货类 × 自然月承接基线，保留批准总额，正式流程回传差额及基线标识。四区月目标在 AI SF 8.1 录入并核平。AI SF 10.1 向 DSC 12.2 和 Power BI 发布实体店周目标，Dummy 留在 AI 内部。
- 取消的是 AI 拆店结果回存 PT 的旧接口。PT 10.3 仍按 6.3 批准总盘计算月度货类 COGS，经 11.1 提供给 o9。11.2 指商品系列 RSV，按预算、大滚测与月滚测核对来源和流向。
- 13.1 自然月末库存应取快照或按跨月销售、到货、回仓等流量滚算。导出记录 XC-52 提及 Power BI 过渡方案，仍待核原纪要、Elsie／孙方雨的决定及回传 PT 路径。技术表第 4、7、9 条涉及的 PT 写入 OSS 能力、触发及耗时需联调验证。

### 05｜Vivian 周报与跨项目沟通

面向 Vivian 先讲业务结果、风险依赖和下一步。Ivy 使用一页英文摘要，Elsie 聚焦三点以内。三方会后邮件先列共识，再按会议日期列事项、行动和负责人。复杂问题的中文原理说明与管理层成稿分开，双语对照中文在上。历史零售项目仅作独立方法参考。人名按原邮件和职责核对，尤其区分 Ivy Cheng 与黄凯仪、Vicky Chui 与 Vicky Cui、胡志军与 Jun Ye、罗永健与梁永健、李妙丹与苗江。

**导出资料索引。** [12 月 16 日完整包](https://chatgpt.com/library?file_id=libfile_fde3_f-070bab9ff49c819190ffed47914daed7_15583dc88e508191963b6ed2390f4d47&account_id=personal)的 118 个清单条目逐项校验通过。[导读](https://chatgpt.com/library?file_id=libfile_fde3_f-34fcc45725f88191800b6c9caf8ab9a9_15583dc88e508191963b6ed2390f4d47&account_id=personal)和[大写文件名主稿](https://chatgpt.com/library?file_id=libfile_fde3_f-f969b7bfd25881919b1641c8ad7ca580_15583dc88e508191963b6ed2390f4d47&account_id=personal)与包内对应文件相同。包内共享记忆标 v170、蓝图 v23、周报 v30。现有共享记忆同标 v170，另含安琪回邮与字段核查，已保留。[小写文件名补充稿](https://chatgpt.com/library?file_id=libfile_fde3_f-ce215056bc8c8191838cd35b844c9307_15583dc88e508191963b6ed2390f4d47&account_id=personal)有新增审阅意见，按原件及 V2 校正。导出包中的对话、快照和机读副本按同源材料处理。有关外部仓库可见性、镜像刷新和任务运行状态的描述仅为导出时记录，当前状态未核。

前版记录：版本：v170 · 2026-12-16。补入 12 月 15 日 o9 发出的 MFP／OTB 中英文命名表，更新确认进度及财务复核事项。

## 12 月 15 日 16:14｜DSC／o9 双语字段表已发出，待各方确认

[Angie Liang 的回邮](https://chatgpt.com/library?file_id=libfile_fde3_f-52d0e5c10fe881919446520664802a4c_15583dc88e508191963b6ed2390f4d47&account_id=personal)沿用 12 月 3 日周会邮件主题，回应 Sampson 12 月 14 日的反馈。**财务字段以财务建议为主，商品字段以 Caroline 建议为主，提供英文和简体中文两版。** 安琪已发出汇总稿，邮件称“最终版本”并请大家查阅、确认或反馈调整。尚未见 Caroline 单独确认、各方签收或系统配置验证的证据。

以 [CTF_MFP_OTB_报表字段名称_20261215.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-a99adbfa85e08191adb64b76673912ac_15583dc88e508191963b6ed2390f4d47&account_id=personal) 的 Layout 为本轮复核依据：**K 为原名，L 为英文，M 为简体中文**。N–V 已隐藏，保留 Caroline、财务、个人建议和备注。行序已调整，不沿用 1214 版列位和行号。扣除 18 行分隔符和 2 行 K 空白，共 409 个字段位置（含重复展示），L、M 均有值。

**上午会议意见在表中的体现。** 124–131 行采用 Revenue，与 Planning Tool 一致，RSV 仍指销售银码。368 行次新店采用 `Fin - PY Opened Store RSV`，按上一财年开业判断。380–381 行财务 ASP／RSV CoC 均列入“商品销售目标”，V 列注明从财务界面移至商品目标界面。原表疑似错位在展示列已厘清：418 为分隔符，419 为 Market ASP，427 为积分使用率，429 为批发率；隐藏的 O419 仍为批发率，不应用它覆盖 L419。表内使用 Tag Value，数据治理统一用语仍待核实。

**按 1215 版行号复核，以下为核对意见，尚未改动原表：**

| 位置 | 发现及建议 |
| --- | --- |
| M173–177 | K 是目标库存覆盖周数，L 是 Target WOC，M 却写“期末成本周转（周）”。建议改回“目标库存覆盖周数”。前瞻覆盖与期末周转不同，只有同口径的周转周数和天数可按 ×7 换算。 |
| M199、L／M362 | 199 原名及英文均不含加盟批发，中文误写“含”，与 198 重名。362 英文写成本法，中文写牌面价法并注明含加盟批发，需按实际取数确认方法及范围。 |
| M251–252 | 英文为 FG Ending Inv Gold Weight，备注只看黄金金重。中文“期末库存金重(周)”应去掉“(周)”。按上午会议取普通金及投资金的黄金净重。 |
| L202、206、208、209、223；M224 | 五处 `Trunover` 应改为 `Turnover`；224 中文期末成本周转应补“（周）”。 |
| 265–266 | 市场计划发单模拟及差异仍用英文 WOC、中文周转。先核对计算依据，再统一双语名称。 |

## 12 月 15 日下午｜Win 团队纳入 AI Sales Forecast 及三系统集成评审

**Topline 的前端业务主导模式发生变化，Win 团队需尽早正式进入项目。** 未来预算及滚测的销售 Topline 将由 Win／Retail Operations 在前端统筹公司资源、与区域团队对齐目标及业务举措，Finance 在后端提供数据、财务调整和 P&L 支持。AI 学习历史数据形成的 baseline 本身不因组织分工立即改变，但何时运行、谁提供业务 assumption、谁选基线、谁参与区域／货类／门店目标的调整与确认，都需要重新梳理。现有高层闭环预计不会整体推翻，具体操作角色和控制点可能改变。

- Anita 先与 Win 确认项目代表；项目组随后安排约一至两个小时的 immersion／onboarding session，说明当前进度、已讨论的 drivers、蓝图方向及未决事项。Win 团队应在 User Requirement sign-off 前查看相关设计，并对重大修改及时提出意见。
- 若因新增业务主导方而需要延后，应把范围变化、决策等待及责任来源留痕，不能泛化为 Finance delay。o9 环境未就绪、Finance 关键人员不能参会及 Win 团队新增复核应分别记录。
- 12 月 15 日项目评审继续把 8 个 Topic 中 7 个阶段结论、12 月底／1 月阶段成果、2 月蓝图确认及 2027 年 8–9 月上线陪跑列为计划；新增 Win 团队参与后，日期须按实际评审和变更影响重新核实，不构成无条件承诺。

**三系统集成的高层方向获得认可，最终文件仍待复核。** 会议重述 Data Lake、Lucanet 与线下 Excel 三类输入，以及 AI SF → Planning Tool → 门店目标 → DSC／o9 的 DP／AP／OTB → 库存与财务报表闭环。Planning Tool 仍分过渡期手工操作及后续系统自动集成两阶段；接口颗粒度和版本控制已形成初步方向，各节点 lead time 尚在内部梳理。管理层认可关键流程图的总体方向，但也明确最终文档出来后应先由 Vivian／Sampson 审阅，与已讨论内容有差异再回到管理层确认；不能据此写成全部接口、版本及责任已经正式签认。

**DSC／o9 AP 的当前边界需要在 AI SF 蓝图和验收中写清。** 当前 Assortment Plan 先把现行业务决定的 F／R／RU 类和重点系列逻辑系统化，重点是 data and process first，减少离线 Excel、增强版本与过程控制；现阶段不是由 AI 自动优化的推荐方案。AP 可反向影响 AI SF 的门店目标分配，AI SF 的门店目标又会影响 o9 OTB，形成滚动闭环。下一阶段才在运行数据和业务反馈基础上逐步优化逻辑并评估 AI 能力。管理层要求后续能说明推荐 AP 是否有效；应设计覆盖率、人工改动率、售罄／滞销、库存与销售达成等验证指标，但本次会议没有批准具体 KPI 或阈值。

依据为[销售预测项目对接安排会](https://chatgpt.com/library?file_id=libfile_fde3_f-91937e3213908191bc22f456cfb5856d_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[业务系统集成调研与进展评审](https://chatgpt.com/library?file_id=libfile_fde3_f-ddeb4df98b188191ac7aafbf6705cd4a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。自动转写中的人名、系统名和口语缩写按上下文规范化；正式责任人及日期仍以书面回执为准。


版本：v169 · 2026-12-15。补录 AI Sales Forecast 的 o9 环境风险升级，更新样例数据处理、临时停机、工单 703038 及 DSC 数据复用的跟进状态。

## 12 月 9–14 日｜AI Sales Forecast 的 o9 样例数据已导入，业务视图仍未显示

**截至 12 月 14 日 22:37，意臣已将环境问题升级给黎新洪协调。** 意臣在 Data Status 能看到导入的参考数据，但未能在业务视图验证结果，影响平台流程探索和后续模型验证。另有 12 月 14 日报告的临时停机。两项均未见恢复时间或复测通过记录。W5 原计划 12 月 7–14 日开展环境探索，相关验证仍有缺口，尚无项目里程碑改期的书面结论。

依据为[韩慧发给黎新洪的风险升级邮件及完整往来](https://chatgpt.com/library?file_id=libfile_fde3_f-fd3190fa5f0c81918be26b749ba7052f_15583dc88e508191963b6ed2390f4d47&account_id=personal)。以下时间均为北京／香港时间，补充 v164 的意臣周会记录。

### 事件经过与当前影响

- **12 月 9–11 日。** 9 日 16:47，意臣产品架构师王敬超（Porter）报告 Python 依赖包安装超时，同时无法登录 o9 Support Central 提交工单。韩慧 19:03 升级风险。10 日黎新洪向 o9 协调支持，Kai Xu 请 Simon Yu 与 Gavin 排查。11 日下午意臣已提交[工单 703038](https://support.o9solutions.com/hc/zh-cn/requests/703038)。按 14 日晚邮件，DevOps 工程师已获分派，Gavin 正在跟进。本次内嵌截图显示早期支持站点登录失败，工单进展依据后续邮件正文。
- **样例数据处理。** 按王敬超 14 日 20:33 的说明，o9 preprod 租户 CTFYechtech（5213）此前可登录和完成基础配置，reference dataset（含事实数据）已导入，正在验证 reference product 流程。Data Status 可见，Demand Planner Workspace → Transactional Data → Month To Date 仍为空。按意臣引用的配置指南第 17 页，原始数据需经 `o9DP010DailyRefresh` 加工。配置 Python 依赖时安装超时，意臣报告软件包源无法连通。是否必须安装该包、能否由 o9 代装或改走其他加工路径，仍待 o9 确认。此处为参考数据验证，未证实 CTF 实际销售数据已完成接入。
- **12 月 14 日新增环境不可用。** 韩慧 11:20 报告当日环境无法使用。王敬超晚间转述因安全原因临时停机，影响既有工单跟进及新工单所需环境信息的获取。实际影响范围、原因和恢复计划待 o9 确认。现有材料未证明停机与此前依赖包超时或单租户方案有关。
- **DSC 数据复用。** 意臣可见 DSC Solution。因 DSC 仍在 UAT，现阶段不建议加载其方案。14 日下午 o9 架构师 Hary 已安排基于文档的介绍和答疑。后续仍需确认可复用的维度和事实数据，以及实际取数验证结果。

### 后续跟进

黎新洪（Leon／ICC）协调 o9 资源。王敬超对接技术细节，韩慧协调排期。日常技术问题通过微信群与 Gavin、Andy 沟通，正式支持继续走工单。意臣希望 o9 提供环境恢复计划、工单预计解决时间及可并行推进的替代路径。

**建议复核依据。** 分别记录环境恢复时间、工单处理结果，以及意臣用同一批样例走完数据加工并在 Month To Date 查看核对结果的证据。再根据实际受阻时长评估模型验证和蓝图排期。跳板机样本、Power BI 导出粒度及 DSC 试运行仍按各自事项跟进。

前版记录：版本：v168 · 2026-12-15。补入 Planning Tool 一期终端用户培训安排、FY28 预算提交分工和 Ivy 对三位用户只读范围的最新要求。

## 12 月 15 日｜Planning Tool 一期培训及 FY28 预算提交

[Vivian 发给 FP&A 的培训通知](https://chatgpt.com/library?file_id=libfile_fde3_f-def41e4720d88191a95184bd24fdcddc_15583dc88e508191963b6ed2390f4d47&account_id=personal)（08:53，香港／北京时间）明确，**2027 年 1 月提交 FY28 预算时，各地区及专题负责人将通过 Planning Tool 向 Group FP&A 提交，取代原来的邮件提交方式**，统一模板并加强版本管理。

- **12 月 18 日（周五）14:00–15:30 为主场培训**，鼓励 EDIT 和 VIEW 用户都参加。会议邀请已另发，未收到可联系 Vivian 或 Sampson。此邮件只确认主场，未更新此前的分模块安排。
- **15 位 EDIT 用户**负责各自模块的 FY28 预算上传、编辑及提交。Frank Zhou 负责 Reports support，Elsie Wong 的分工已列明为 Sensitivity（12 月 10 日表中曾标 TBC），唐金科负责 CAPEX，黄元凤负责 OTB。与原表 17 位具名编辑相比，本次名单未列发件人 Vivian 和抄送人 Sampson，邮件未提及撤销管理员权限或调整许可数量。
- **16 位 VIEW 用户**可查看及下钻预算数据，不能上传或编辑。通知称已授予访问权限，实际登录和可见范围仍需按账号核实。

### Ivy 对只读范围的补充

[Ivy 于 09:40 回复 Vivian 和 Sampson](https://chatgpt.com/library?file_id=libfile_fde3_f-f5bd63a6e4288191bedec5c5d9852cbb_15583dc88e508191963b6ed2390f4d47&account_id=personal)，明确以下三人的查看范围。三人均保留 VIEW 角色。

| 用户 | 培训通知所列模块 | Ivy 明确的只读范围 |
| --- | --- | --- |
| Wu Qi（伍琦） | CAPEX | 保留 CAPEX，并可查看电商损益表（Ecommerce P&Ls），因其在集团负责电商相关工作。 |
| Anita Lu（陆颖君） | CN Topline | 中国区全部财务数据（all China Financials）。 |
| YZ（按原通知名单对应 Liu Yan Zun，刘艳遵） | CN P&L | 中国区全部财务数据（all China Financials）。Ivy 原文仅用缩写 YZ。 |

**待核实。** [12 月 10 日 End_Users 表](https://chatgpt.com/library?file_id=libfile_fde3_f-2f6cb258be608191ad1d3cefbd97252e_15583dc88e508191963b6ed2390f4d47&account_id=personal)中，伍琦的范围为集团及全部层级，Anita 和 Liu Yan Zun 为 China Market，三人的 Dashboard／Reporting 只读栏均列 All。原表可能已覆盖部分或全部要求。建议与 Dennis 按账号验证伍琦能否打开并下钻电商 P&L、China Market 能否覆盖 Ivy 所指全部中国区财务数据，并确认三人均无法上传或编辑。两封邮件未说明 Ivy 的补充要求是否已配置或验证，SSO 登录状态另行跟进。

前版记录：版本：v167 · 2026-12-15。补入 DSC／o9 财务字段对齐会结论：区分期末周转与前瞻覆盖，确认 Revenue、次新店和成品黄金净重的用语，更新财务界面及清稿安排。

## 12 月 15 日｜DSC／o9 财务字段命名：财务口径已对齐，商品侧待同步

**12 月 14 日拟约的对齐会已举行。** 以 1214 版 Layout 的 M 列为财务英文基础，叠加本次修订。Caroline 临时未能参会，安琪需会后向她同步商品计划相关字段。L 列是 Caroline 的建议，不能将本次财务意见当作双方已逐行确认全部字段（01:00–03:10）。

依据：[12 月 15 日会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-3f6e07103b888191997323104fcc25e7_15583dc88e508191963b6ed2390f4d47&account_id=personal)（09:29–10:01，北京／香港时间）和[同期录音](https://chatgpt.com/library?file_id=libfile_fde3_f-ae2654a05fd08191b0cf79ae3244d77c_15583dc88e508191963b6ed2390f4d47&account_id=personal)，对照[12 月 14 日会后字段表](https://chatgpt.com/library?file_id=libfile_fde3_f-3a16ba97445c81919bbde85cdaee59b2_15583dc88e508191963b6ed2390f4d47&account_id=personal)。录音可完整解码，时长 31:17.4，逐字稿末条发言在 31:10。以下时间据自动转写，未逐句听校；行号指 1214 版，供复核清稿使用。

### 期末库存周转和目标库存覆盖（23:08–26:52）

- **期末结果用 Turnover。** o9 根据建议 OTB 推算期末库存，以截至所选期的财年平均销售成本为基准，先按周计周转，再以 **周转天数＝周转周数×7** 换算。例如 30 周为 210 天。第 102 行应改为 Turnover (Weeks)，与 92／103 的 Turnover (Days) 是同口径不同单位。这里的“历史”指从财年起点累计至所选期；如所选期跨入预测周，仍按 12 月 14 日 FYTD 说明区分实际与预测。换算关系是会议说明，尚未用系统明细验算。
- **目标覆盖保留 Target WOC。** 它按未来需求或销售成本估算目标库存。不能将财务周转天数除以 7 当作前瞻覆盖周数。本次澄清的是期末周转的单位，不改变跨系统 15.2 对周转与覆盖的区分。
- **清稿核对。** M102、321、365、366 仍写期末 WOC，350、408、419、427 已写 turnover；按同一逻辑统一名称，保留计价方法及含／不含加盟批发等限定。409／410 涉及市场发单模拟及差异，先核其计算口径。222、289、331、378、429 为 Target WOC，保留。

### 财务界面、业务定义与英文名称

| 项目 | 本次决定及理由 |
| --- | --- |
| CoC（03:16–12:24） | CoC 仍指同一时间粒度下与上一期比较，系统计算，非财务另行输入。财务主要看 ASP 绝对值，销售有季节性，RSV 更常看同比及与预测的差异。财务界面先隐藏 ASP CoC、RSV CoC（12、45 行），财务 ASP 增幅移到商品目标界面，供设定系列 ASP 时参考。不代表删除底层计算、自动套用增幅，或一并隐藏 Qty 和商品侧 150／157 行。保留给用户看的陌生指标应在培训中说明算法和用途。 |
| 营业收入（12:39–14:44） | 为与 Planning Tool 和日报一致，REV 写全为 Revenue。会上已纠正口误，RSV（销售银码）保持不变。1214 版 34–41 行等 M 已写 Revenue，L 仍有 REV，按字段含义核对。 |
| 成品黄金净重（15:17–17:48） | 成品期末库存明确标示 FG、Ending 和 Gold Weight，取普通金及投资金的黄金净重，用于安排黄金原料 OTB。不取整件货品重量，也不混入铂金、银。320／346 在 1214 版仍隐藏、M 空白，清稿需核对是否展示及名称，不能据此改写全部在产订单重量。 |
| 次新店（27:11–29:43） | 第 85 行按 Rita 提议采用 `PY Opened Store RSV`，不用 `PY Non-SSSG Store RSV`。次新店为上一财年开业，新店为本财年开业。会上口述“满两年”不替代 12 月 11 日内地同店按原行号开关日期及期间末判断的规则，不新增滚动 24 个月门槛。 |

### 后续动作和待核事项

- **牌面价（18:51–22:38）。** Tag Value 与 List Price 未定，会上有人承接向数据治理团队核实标准英文。牌面价法（Tag Method）与成本法（Cost Method）在试运行中继续并行；如后续正式选定成本法，再从界面移除牌面价法相关字段。
- **语言与发布（29:43–31:10）。** 香港同事可用英文，本轮优先英文及简体中文，未要求另做繁中。简中没有新建议的沿用系统现名；N 列空白不等于必须重填，修正此前“396 项待补”的理解。安琪需整理干净版本供大家核对，并与 Caroline 跟进商品侧。126／127 行疑似错位仍需对照字段标识检查。
- 本次没有清稿发出、系统配置生效或 OTB 测试签收的证据。计划月末与自然月末预计库存的差异及 13.1 回传验证仍单独跟进。

前版记录：版本：v166 · 2026-12-14。补入同店销售纪要复核、o9 会后字段表和 Planning Tool 培训审阅。以下记录区分已核实的事实、复核建议和待确认事项。

## 12 月 14 日下午｜三个项目的复核结果和后续工作

### AI Sales Forecast｜同店门店范围通过样例复算，转营销售归属仍需验证

12 月 11 日供应商纪要的选店和同比思路与会上讨论基本一致。重算 `ss_demo.xlsx` 的 30 家模拟门店、19 个期间，570 个判断均与样表一致，其中 262 个符合日期条件。样表只验证开关店日期，无法由此判断换号前后有无漏计销售，或认定预测准确率已经通过验收。

- **转营案例。** 建议中英文稿统一描述为经营模式变更。请供应商选一家直营转寄售门店，列出转营当月与上年同月新旧店号的销售额和销量，并标明生效日。由 FP&A 和 BI 用同一组其他门店，对照包含和排除该店的结果，再核对整体与分渠道归属。现有 1814 对应原号 1810 的例子只能说明映射和原开业日。
- **输出及验收。** 10 月 8 日 SOW 第 3.3 节列明 RSV、Qty 和 ASP 三项增速。第 4.2.7 节的 Consistency 比较不同预测时点对同一对象的预测。若要衡量预测与实际同店增速之差，还需明确比较版本、样本、实际报表、单位和阈值。建议另外确认零基数及缺失值处理、计划开关店日期版本，以及 AI SF 和 BI 对 TF 投资金的处理是否与 Planning Tool 一致。
- **会后跟进。** 两版纪要需核对责任人和目标日期，保留 F99 事项。历史门店名单能否按期末重建至 FY24 仍待验证。12 月 17 日拟讨论的 Trendline Actualization 单独跟进。以上为审阅意见，尚未见供应商完成修订或业务签署的证据。

依据为 12 月 11 日 SSSG 会议纪要及邮件、12 月 14 日《SSSG_MoM_Review_20261214.docx》、同店示例与 10 月 8 日签署版 SOW。重复上传的同一份纪要只计一次。

### DSC / o9｜核对 1214 版字段，先处理行号和列位变化

会后邮件已附修订稿。财务复核以 `CTF_MFP_OTB_报表字段名称 from Fin_1214.xlsx` 的 Layout 页为准。L 列为商品侧建议，M 列为财务英文工作稿，N 列为简体中文。O 列起保留个人建议。早先 1211 版中的列字母仅适用于当时版本。后续由四位财务同事复核英文并补充简体中文名称，最终命名仍待确认。

| 复核位置 | 核对发现 | 建议处理 |
| --- | --- | --- |
| K、M、N 列 | 去掉 18 行分隔符和 2 行空白，保留 409 个字段位置。407 个可见位置的 M 列均有值，N 列有 11 项，余 396 项待补。 | 该统计按位置计算，含不同报表重复出现的同名字段。有值也需复核。 |
| 126–127、135、137 行 | 第 126 行 K 为分隔符，M、N 却填了积分使用率。第 127 行 K 为商品目标平均售价，M 为批发率。第 135、137 行已分别列有积分使用率和批发率。 | 请核对是否粘贴错位，确认正确的字段标识后再改名。 |
| 320、346 行 | 两行均为隐藏的成品 OTB 期末库存重量，M 列空白，O 列仍有建议名称。 | 先核实是否仍在发布范围内，暂不计入可见字段缺口。 |

第 102 行以周为单位的 WOC 与按天计算的周转分开处理。计划月末和自然月末库存的衔接、12 月 15 日 OTB 验证另行跟进。字段命名进展不能作为测试通过的依据。

### Planning Tool｜用 UAT 记录检查培训是否覆盖提交和复核

核对了 Novus 的 78 页用户手册 v0.5 和 12 月 14 日审阅表。两份上传的 PPT 内容相同。审阅表与《UAT Issue Summary.xlsx》按编号、分类、状态逐项匹配，共 44 条登记，41 条为 Fixed、3 条为 Feature Request，其中两条 Critical 均标记为 Fixed。登记中也有重复项和符合设计的行为，不能把 44 条都列作缺陷。

- **12 月 16 日周会。** 建议确认 SSO、不同角色的权限、用户试登和培训材料的发放安排。部署完成与用户能够按权限登录应分别核实。
- **12 月 18 日培训准备。** 建议用普通用户账号在训练副本完成一次选版本和组织层级、导入、核数、更正重传和通知交接。检验重复追加、多人共用填报层级及非目标记录是否受影响。只读用户也要能独立查看差异。
- **财务复核。** 建议补充资产负债表与现金流量表操作，演示市场重新提交后如何复核集团数据、中央仓周转和集团汇差。以审阅表的「提交自查」页支持 Dry Run。以上是课程建议，需等 Novus 回复及业务确认。

依据为 `CTF x Workday Adaptive User Manual_v0.5.pptx`、`CTF_Planning_Tool_Training_Review_v0.5.xlsx`、UAT 汇总及本周例会邮件。

前版记录：版本：v165 · 2026-12-14。补入 DSC／o9 财务字段答疑结论，区分财务目标、OTB 推算结果和报表展示，更新中英文定名分工及待办。

## 12 月 14 日｜DSC／o9 财务系统字段命名对齐

**12 月 11 日拟约的答疑会已举行。会上先统一财务口径，英文以修订后的 M 列为工作稿，尚未完成财务与商品两方定稿。** 本节更新此前“拟答疑”和“可能全部界面只显示英文”的记录。12 月 15 日的 OTB 测试复核和本次命名工作分别跟进。

依据：[会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-c2de878c9850819197451f052903a5ba_15583dc88e508191963b6ed2390f4d47&account_id=personal)（10:59–11:59，北京／香港时间）、[Finance 1211(2) 字段表](https://chatgpt.com/library?file_id=libfile_fde3_f-7af96ace337881918bab8ccdaa76d581_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[同期录音](https://chatgpt.com/library?file_id=libfile_fde3_f-7db2bab50dfc819196a3c5c419ccca80_15583dc88e508191963b6ed2390f4d47&account_id=personal)。录音可完整解码，时长 1:00:38.54，末条发言时间戳 1:00:34。以下按自动转写定位、用表内原文核对字段，未逐句听校。行号均指 Layout。会上按 Sampson 的 M 列黄底项分组讨论（06:03），表内仍有 53 格黄底、M12 的问号、M90 的 Group 和 M92 未补的 OTB／RF，不能将附件当作会后修订版。

### 财务目标与 o9 结果如何比较

| 行号与时间 | 会上澄清的口径 | 命名及验证 |
| --- | --- | --- |
| 90／91、93／94（17:52–20:47、32:25–32:56） | 财务上传的周转目标：市场×管理大类为 90 年度、91 滚测；更细的市场×业务分类为 94 年度、93 滚测。 | 将 Group 改为 Market／MKT，列明年度或 RF 及分类层级。集团指内地、港澳与海外整体。 |
| 92（25:08–32:14） | **建议 OTB → 预计期末库存 → o9 滚动推算的期末周转天数。** 它是预测结果，不是财务目标，不另建一套年度推算周转。年初首次生成时可反映年度计划，此后随滚动刷新。 | 以后段澄清为准，纠正早段“可能年度、可能滚测”的答复。英文拟明确 FG OTB 和 RF。业务需分别对比财务年度及滚测目标，对比页面和展示方式仍待核。 |
| 92／97／99（33:03–35:44） | 92 按牌面价法，97 按成本法，均含加盟批发。99 从成本法期末库存中剔除加盟批发库存，再算周转。 | 两种方法先并行验证，未最终择一。剔除库存不代表同步扣减销售成本；97／99 也应标明 OTB、滚动属性和范围。 |
| 102／103（35:47–37:22、43:00–43:33） | 102 表示 92 对应的周数，中文补“（周）”；103 是 92 在另一报表的复用。按月查看仍显示天数或周数。 | 102 的 WOC 与 Turnover 英文之争暂缓，天周换算未核实。321／350／408／419／427 等同名项需一并复核。勿与 222 等目标库存覆盖周数 Target WOC 混用。 |
| 105（41:36–45:56） | FYTD COGS 自财年首周累计到所选周。按会上示例，算至 12 月 21 日当周，取 12 月 14 日前的实际数，加 14 日及 21 日两周的预测。 | 沿用 `FYTD COGS`，既非一整年预算，也非全部使用预测。示例切点不代表实际数据刷新已验证。 |

- **版本保留。** MFP 年度与后续滚测可共用上传入口。识别为年度目标后，另复制到固定年度字段；更新当前滚测不会改写年度目标。区分当前值更新、上轮可比较和年度基准保留，未据此认定全部历史版本都可追溯。
- **月末时点仍有差异（37:49–41:32）。** 财务自然月目标直接映入 o9 计划月。OTB 计算还使用期初库存和零售周 RSV，计划月取最后一周的期末库存，未必等于自然月最后一天。映入目标不能消除日期差；12 月 10 日提出的 13.1 自然月末预计库存回传，仍需 o9 提供跨月计算示例并与 Planning Tool 核对。

### 期间、版本及其他字段

- **CoC、YoY 与 Last RF（06:44–08:23、52:32–58:04）。** CoC＝Cycle over Cycle，按报表粒度与紧邻上一期比较：本周对上周、本计划月对上计划月、本年对上年（如 12、45 行）；YoY 为上年同期比较。13 行 Last RF 比较预测版本，例如当前是 12 月上传版，上轮为 11 月上传版。不能把“上一版预测”理解为“上个月的数”。
- **季度目标（14、17 行）。** 指季度滚测目标，不等于年度预算分季或三个月合计。季度和月度滚测均按 4 月至次年 3 月逐月给数；季度滚测会下达地区、前线作业绩目标，普通月度滚测主要供管理层看展望，商品部亦可用于下单规划。第 17 行所比的季度基准由此明确，具体差异公式未演算；163 行商品目标销售银码未单独核定。
- **门店（08:26–09:44、15:48–17:52）。** 84 行按所看经营模式计当月转入为正、转出为负，沿用 M 列 `Business Model Transfer (Net)`；86 行为当期新开门店数，沿用 M 列。85 行次新店 RSV 指上财年新开门店的销售银码，不能等同全部非同店。Rita 需向 Anita 核实 `PY Opened Store RSV` 与 `PY Non-SSSG Store RSV` 的选用。
- **业务分类、入库及费率（45:56–49:43）。** 119／237／245 依黄元凤 P 列及 ICS 用语采用 Material Nature Group，原表 `material_nature_Grouop` 拼写需核实，不直接作为技术键。121／123、231–236、242–243 等入库字段统一用 Stock in。125／135／137 暂按 Rita 的 N 列：Discount Rate (%)、积分使用率／Points Redemption Rate (% of RSV)、Wholesale Rate (%)；284／299／306 等重复项同步核对。本次定用语，不据此推定折扣率计算方向或其他公式已经验证。
- **在产订单与重量（49:43–51:44）。** 255–263 等按期／逾期在产订单沿用 P 列 Pro-Order。两者均已上产线，以提数时点看预计到货日（ETA）：未来为按期、已过为逾期。ETA 恰逢当天的判定未讲明，另有 PO 发单，不能一概归为在产。320／346 的期末库存重量是否只含黄金、铂金及银在哪里查看，待 Sampson 向黄元凤确认；257／261 等也不能一律先改为 Gold Weight。

### 定稿与跟进（09:55–15:36、43:33–45:56、58:28–1:00:34）

o9 说明可按浏览器语言显示简中、繁中、英文，同一字段每种语言只能有一个名称。财务已明确需要简中；简中、繁中如需启用，均需提供对应译名。金额随数值显示币种，名称不写死 `$` 或 HKD，避免切换市场或币种时误读。UI 与 Excel 导出表头差异的 ADO 1042711 未在本次确认关闭。

1. 安琪（o9）按会议意见修订 M 列，通过链接或邮件发回。
2. 财务同事复核修订后的英文及所需简中名，拟 **12 月 14 日下班前**反馈 Sampson。另跟进次新店、周转周数英文及金重范围。
3. 拟请安琪、张颖或孙方雨于 **12 月 15 日**安排 15–30 分钟，与 Caroline、Elsie、Sampson 及拟参加的财务代表沈娜协调 L 列商品建议和 M 列财务建议。会上未确认修订版已回传、会邀已发或系统已配置。

前版记录：版本：v164 · 2026-12-14。补入 12 月 9 日意臣周会邮件与 12 月 11 日管理层一页汇报稿，更新单租户方向、调研交付状态和会前准备要求。

## 12 月 9–11 日｜AI Sales Forecast 与意臣周会及阶段汇报

依据为[周会邮件往来及内附一页 PPT](https://chatgpt.com/library?file_id=libfile_fde3_f-2ff7c60724fc8191a8514e0622c96c79_15583dc88e508191963b6ed2390f4d47&account_id=personal)。12 月 9 日周会原定 17:30–18:00。韩慧于 19:51 发出七项要点，Sampson 于 20:10 补充参会建议。以下均按北京／香港时间。

### 项目协作与技术待办

- **单租户方向基本确认。** 继 12 月 9 日上午的风险邮件，晚间纪要明确 AI SF 与 DSC 拟共用 o9 单租户。意臣与 o9 后续需细化多方协作和风险措施，覆盖共享表变更评审、共同故障影响、查询性能、联合发版和日后拆分成本。实施及风险处置结果仍待核实。
- **o9 环境与 Power BI。** 环境问题已另发邮件，仍需协调解决和后续支持。已有 UAT 账号、数据视图可用、样本验证通过分别跟踪。意臣需与财务业务团队核对 Power BI 报表维度，确定导出粒度。三方已对齐的业务流程和门店目标下发粒度不能直接代替报表字段确认。
- **调研 Q&A。** 意臣须至少提前 2–3 天向参会人分享问题清单。按拟于 12 月 17 日举行的需求澄清及 Trendline Actualization 讨论倒推，可在 12 月 14–15 日核对发题情况。此为推算，发出情况待核。Sampson 建议后续会议由戴婷（DT）或赵秋红（QH）至少一人参加，确保需求准确传达给意臣团队，尚未见固定参会承诺。
- **周报与休假。** 意臣周报每周五 18:30 前提交，关键风险和问题提前沟通。意臣建议 CTF 提前提供关键成员休假安排，便于安排调研和评审。

### 12 月 11 日管理层一页汇报稿

韩慧于 15:01 将《AI Sales Forecast 项目－阶段进度与成果说明》发给 Sampson、黎新洪及 Vivian，请尽快反馈。**阶段汇报稿已发出征求意见，未见管理层批复。** 附件未展开 AI SF 先于 Planning Tool 二期上线时的临时上传、回传和对账安排。12 月 8 日约定供 Karen／Patrick 汇报的一页过渡方案仍单独跟进。

| 事项 | 意臣在附件中报告的进展 |
| --- | --- |
| 调研交付物 | **5 项待提交**，包括 As-Is 流程图、输入输出表、人工规则清单、因子清单、To-Be 流程图。**2 项编制中**，需求调研报告初稿与业务蓝图框架均在内部审核。 |
| 模型框架 | 初稿已向 CIO 汇报，覆盖量价分开、结果解释、分类建模、长尾与新店适配、价位档配置。可运行验证与解释输出列为下一阶段工作。 |
| 业务能力 | 拟从数据湖取实绩，统一模板、提交校验及版本追溯。按规则性质分别自动计算、设置参数区间或保留人工判断记录。四个预测周期拟在门店 × 小类层面对照预测与实绩，支持逐店下钻和按月调整因子的量价情景分析。 |
| 跨系统协作 | 意臣将端到端流程、门店与日历口径、三方职责列为已确认。接口实现、触发与版本流转细节仍在设计，另需核实字段和接入方式、探索 o9 环境。 |

**附件中的阶段计划。** 2027 年 1 月初调研收口，2 月确认蓝图及设计，3–6 月开发，6–9 月 UAT，12 月起列“陪跑验收／开启质保期”。详细日期仍参照 v133 的送审 WBS。附件未明确陪跑起算日、验收证据或质保触发条件，也未提供 WBS 正式锁版回执。

前版记录：版本：v163 · 2026-12-14。复核 12 月 11 日 AI Sales Forecast 同店销售增长（SSG／SSSG）录像、逐字稿和 Excel，补充 BI 字段、可复算案例和意臣问题清单。

## 12 月 11 日｜SSSG 复核补充

**后续复核先对同店名单，再对两期销售，最后对增长率。** 以目标期间确定一批可比门店，本期和上年同期都取这批店。预测时可以还原一次性影响，算同比时保留上年原始实际数。财务同店报表、预测模型与 Accuracy 验收各有适用范围，验收样本及阈值另核。下文补充 v157、v158、v160，属同一场调研。

### 录像核对到的字段和日期

- **11:00、15:56、17:40。** BI 透视表用 `retail_group_code` 和 `retail_group_desc_zhs` 对照，画面显示 1 为前线、11 为电商、99 为后勤。内地同店先筛 1。这里的 99 是门店分组，F99 是货类，两者分别处理。演示中 `dim_branch_scd` 下可见 `ref_branch_start_date`。
- **1814 对应原行号 1810。** 当前行号对应的开店日（`branch_start_date`）以录像和截图的 **2022-11-01** 为准，纠正逐字稿 19:14 的 2022-10-01。同店判断取原开店日 **2018-05-08**。现场临时透视表在 Sheet2，所附工作簿的 Sheet2、Sheet3 均为空。此例仅能核对原行号和开店日，无法证明换号原因、原关店日或销售衔接。
- **04:25、逐字稿 23:36–24:25。** 先按原行号日期和所选期末判定资格，再按门店及期间关联销售。FY27 开店日须早于 2025-04-01，关店日须晚于期末。未来期间还需结合计划开关店。空关店日期的表示方法待数据侧核实。

### 复算与可复用的核对案例

| 场景 | 复核结果及使用方法 |
| --- | --- |
| 同期末、不同期间 | Sheet1 的 30 家模拟店 × 19 个期间共 570 个判断逐格一致，其中 262 格入选。Q1 至 Q4 各有 20、16、11、7 家。P12、Q4、H2、FY 同在 2027-03-31 截止，入选的 7 家逐店相同。算销售时，分别取这批店的 1、3、6、12 个月，再取上年对应区间。不能把 12 张月度动态名单下的销售直接相加作为年度同店销售。工作簿仅演示日期，不含真实交易。 |
| 满 12 个月仍未入选 | Branch_Q 于 2025-04-06 开店，到 2026-04-30 已满一年，仍未完整经历 FY26，FY27 各期均未入选。Branch_X 于 2026-12-31 关店，恰逢期末，P09 和 Q3 均剔除。 |
| 台风停业与同比 | 逐字稿 27:06–29:32 举例，上年营业 25 天、销售 100 万。若仅为演算假设日均不变，今年开足 30 天可预测 120 万，预测 SSSG 为 120 ÷ 100 − 1 ＝ 20%。120 万为推算值，实际还原按事件判断。 |
| ASP 双向核对 | 录像 26:00、30:30，逐字稿 34:19–35:25。按同一批店分别汇总两期 RSV、Qty，各期 ASP＝合计 RSV ÷ 合计 Qty。分母有效时，ASP 同比也等于 `(1 + RSV同比) ÷ (1 + Qty同比) − 1`。两法可互验。零分母、缺失数量的例外规则待核。 |

### 意臣工作表与会后结论的区别

- **SSSG 调研问题清单（录像 34:20，第 6–8 题）。** Accuracy 专题还要明确偏差计算方法、阈值和实际值来源报表。会上听完 Frank 说明后，意臣表示无需另行提供同店判定规则，未见 SQL 已交付的证据。历史回溯问题具体问到能否逐月追至 **FY24**。Power BI 从 2025 年起可查，早期数据需从数据湖重算，FY24 可用性仍待验证。
- **直营转寄售。** 沿用 Sampson 原会邀要求，仍缺转营当月纳入／剔除两种结果。建议以同一地区、月份和其余门店为固定条件，按有效期核对换号前后交易，分别列出两种方案的本期及上年同期 RSV、SSSG 和差异百分点。两种方案各自保持两期名单一致。此为复核建议。
- **价格带和 F99（录像 40:52、51:10）。** 表内细分价档供讨论，定价商品以牌面价归档，计价黄金不套用，具体边界待定。D205 将“不融入 F 类预测”列作待核问题。会上明确换新交易须保留新货全额和旧金负额，避免高估净 RSV。是否单独预测 F99、单独回收如何处理、零售与批发如何结算仍须用样例核实。
- **其余调研问题（录像 59:20）。** 第 10、12、14–17 题涉及三方指标释义、预测期延长、异常归因与人工解释、异常监控阈值、多版本比较在 Power BI 的展示、8.1 中 AP 对跨分类或跨店分配的影响。仅作后续核对索引，不能据画面认定已拍板。18→20 个月、78→80 周是举例。AP 仍按 Ivy 12 月 7 日意见，不设销量硬上限。上述问题不另计入 v160 会后纪要的六项行动。

本次依据为[会议录像](https://chatgpt.com/library?file_id=libfile_fde3_f-7c08c9887378819190f1049e0164faa7_15583dc88e508191963b6ed2390f4d47&account_id=personal)的关键共享画面、[逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-000a26e961a881919466892ca05b971a_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[演示工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-23a5f518b1648191ba9b42c5a441ad6f_15583dc88e508191963b6ed2390f4d47&account_id=personal)以及 v160 的中英文会后纪要。[独立录音](https://chatgpt.com/library?file_id=libfile_fde3_f-9a25bb3fee248191ba8783516eaabbc7_15583dc88e508191963b6ed2390f4d47&account_id=personal)可完整解码。录像时长约 1:34:38，录音约 1:04:12，逐字稿止于 1:04:03。时间按各自来源标注，发言依据逐字稿，未逐句听校。

前版记录：版本：v162 · 2026-12-14。补入 Vivian 发给 Dennis 的 Planning Tool 一期用户配置清单及 Level 填报指引，核对编辑名额、只读范围和 Dry Run 分工。

## 12 月 10 日｜Planning Tool 一期用户名单与填报层级（12 月 14 日补录）

Vivian 于 12 月 10 日 18:52（香港／北京时间）发给 Dennis、抄送 Sampson 的[邮件《Planning Tool - List of Users》](https://chatgpt.com/library?file_id=libfile_fde3_f-5a1c30b2729c819194693798746f9537_15583dc88e508191963b6ed2390f4d47&account_id=personal)要求先采用附件的 End_Users，后续可能调整。邮件附件与[单独上传的用户和 Level 指引](https://chatgpt.com/library?file_id=libfile_fde3_f-2f6cb258be608191ad1d3cefbd97252e_15583dc88e508191963b6ed2390f4d47&account_id=personal)逐字节相同。此前交接中的“拟发名单”已有发出记录。12 月 14 日 Vivian 另确认部署完成，SSO、实际配权及用户试登录结果仍需分别确认。

### 编辑名额及角色

End_Users 第 5–24 行列 **20 个编辑／上传名额**。第 1–17 席已具名（3 名 admin、14 名 User），第 18 席为 HQ 占位，第 19–20 席空白。第 29–44 行另列 **16 名纯只读用户**。两个区段共有 33 个不同的具名用户。此前“分配 18、预留 2”的 18 席包含 HQ 占位。配置时按 E 列的 Level／Scope、F–G 列的 Dashboard／Reporting 编辑权、H–I 列的只读范围及 J 列角色逐项核对。K 列标 new 的是 Aaron、Winnie、Luo Yong Jian。

| 编辑区行号 | 具名人员及拟分工 | 授权范围或注意事项 |
| --- | --- | --- |
| 5、6、8 | Vivian Lau、Sampson Sun、Aaron Fung | 三人列为 admin，集团及全部层级，Dashboard 和 Reporting 均为 All。Aaron 负责集团合并和抵销。此前关于 Aaron 是否列为管理员的问题已有书面依据。 |
| 7、9、10、21 | Frank Zhou、Yetta Chiu、Jay Hui、Elsie Wong | 均为 User，集团全层级、两项编辑范围均为 All。分别列全模块及报表、总部费用／合并／抵销、总部与集团 BS／CF、Sensitivity（TBC）。Elsie 的具体职责待确认。 |
| 11 | Tang Jin Ke（唐金科） | 集团及全部层级，CAPEX 仪表板和报表可编辑。 |
| 12、15、17、19 | Huang Yuan Feng（黄元凤）、Shen Na（沈娜）、Zoe Cheung、Vicky Cui | 分别负责 OTB、内地库存、HKM／ID 库存、集团库存。层级分别为全集团、China Entity、HKMO Entity、全集团。四人均可编辑 Inventory and OTB 及 Inventory Report，Rolling Forecast P&L - Topline 列为只读。 |
| 13、14 | Rita Zhang（张晶）、Jin Xin（金欣） | 同属 China Market。Rita 可编辑 Topline 仪表板。金欣负责 REV 至 NGP、P&L 和费用。演练继续按模板页签协调，避免互相覆盖。 |
| 16、18、20 | Ben Hui、Winnie Wong、Luo Yong Jian | Ben 负责 HKM，Winnie 覆盖 International Market、全部 HOF 和跨 CN／HKM／ID 的 HJ，Luo 负责 SCM（CN、HK）。三人与金欣均列 Rolling Forecast P&L、Professional Fee、A&P 仪表板及 P&L（K／M）报表编辑权。 |

### 只读范围及演练核对

- **纯只读 16 人**均不可编辑或上传。在各自 Scope 内，Dashboard／Reporting 均列 All 的有 Anthony Lai（HKM）、Flora Ho（International／HOF／HJ）、Anita Lu 和 Liu Yan Zun（China Market）、Wu Qi（伍琦）、Ivy Cheng、Jess Mok、Lu Zhuo Jun（陆卓君）、Arthur Leung、Quennie Lam（后六人为集团及全部层级）。
- **按模块只读**的有 Hu Jing Ruo（胡靖若，CAPEX），Cheng Dan（China Market）、Chen Pui Jun（SCM CN／HK）、Wilson Leung（HKM Market）查看 P&L、Professional Fee、A&P 和 P&L（K／M）报表，Priscilla Huang Hui（China Market）及 Lu Ao Huan（HKMO Entity）查看 Inventory and OTB 与 Inventory Report。
- **12 月 7 日演练排期与本清单对照。** CAPEX 三位参与者中，唐金科列为编辑，伍琦及胡靖若只读。OTB 原列陆卓君或黄元凤，清单中黄元凤可编辑，陆卓君只读。Zoe 可带 Ben 演练 HKM Topline，Zoe 对该页只读。Ben、Winnie 和 Luo 所列 P&L 编辑范围是否覆盖实际需要操作的 Topline 页签，需按账号验证。演练参与、模板制作、实际上传及业务签收分别记录。

### Final_Level_261211 填报指引

- **K–R 列为 Topline、费用和 P&L。** 按市场及父节点识别同名的 Retail、Retail Backoffice 和 Wholesales。中国市场自身 CN Backoffice 与 HQ 的 Group Backoffice (CN) 分列。市场、实体、集团抵销各有层级。HJ 分 CN、HKM、Intl. 及对应 Offset。SCM 的 CN／HK 本身和抵销分别填报。HOF 按地区和渠道区分，N122 批注说明 HOF Wholesales (US) 包含美国以及由美国供货的 HOF APAC。
- **W–Y 列为库存，Z 列为 OTB，AB 列为 BS／CF。** 库存列出 CN、HK、Intl. Warehouse (Inventory) 和集团 Group Elim (Only)。Z35／Z78 批注明确内地、香港成品 OTB 对应各自 Warehouse，Z138 列 Raw Material。X105 的国际仓在库存列，不能仅据此推定 OTB 也使用同一输入点。BS／CF 列 CN Entity (Only) 及 HKMO Entity (Only)。CurrentLevel_Excel 的旧口径和讨论问题另存，具体生产层级与可写节点仍以系统核对为准。

前版记录：版本：v161 · 2026-12-14。Vivian 确认 Planning Tool 一期部署完成，更新 12 月 16 日周会议程、参会名单与 SSO 跟进分工。

## 12 月 14 日｜Planning Tool 部署完成，周三跟进培训材料和单点登录

Vivian 于 12 月 14 日 02:23（香港／北京时间）发给 Dennis Chen 和 Sampson 的[邮件《Planning Tool - weekly meeting on this Wed》及内嵌会邀截图](https://chatgpt.com/library?file_id=libfile_fde3_f-01969ee42970819195187ceb525f7bdb_15583dc88e508191963b6ed2390f4d47&account_id=personal)明确写明 “As the Deployment is done now”。据此更新 12 月 10 日交接和 11 日周报中的待确认状态。**部署已完成，ICC 的 SSO 完成情况仍待确认。** 用户权限、实际登录、Dry Run 结果和正式启用决定分别跟进。原部署延期预案暂不启动。15 日与 Dennis 会前对齐时，重点核实登录准备情况和培训材料，并按交接要求同步 Vivian。

**12 月 16 日（周三）15:00–16:00，FP&A Planning Tool 周会按原名单举行。** Vivian 因航班无法参加，按 12 月 10 日交接由 Sampson 主持。Vivian 在邮件中请 Dennis 和 Sampson 对齐议题。

- **Ivy、Elsie 与培训材料。** 会上与两人简要过一遍拟用于 12 月 18 日的 End User Training 材料，明确包括介绍项目背景的 4 页。此前交接中另提用户手册草稿及发放前审阅安排。此次邮件没有确认材料已获批准或已发放。
- **Dennis 与 ICC。** Vivian 请 Dennis 在周会上跟进并确认 ICC 是否已完成 SSO。她预计 Dennis 可能已与 ICC 联系，邮件未附联系或完成回执。如仍未完成，按交接要求明确预计就绪时间，评估对培训和演练前试登录的影响。Dennis 和 Sampson 可补充其他议题。
- **会邀名单。** 必选为 Ivy Cheng、Andy Wu、Dennis Chen、Elsie Wong、Aaron Fung、李妙丹（Li Miao Dan，ICC）及 Sampson。可选为 Lydia、Sean、Lawrence、Wu Zhen。以上为邀请设置，实际出席待核。12 月 10 日交接中转写为 maodan 的 ICC 同事按截图核为李妙丹。虽然当时讨论进度正常时 Andy 可不专门参会，本次沿用原名单，Andy 仍列必选。

前版记录：版本：v160 · 2026-12-14。补入意臣 12 月 11 日 SSSG 中英文会后纪要，明确 Planning Tool 调整环节、六项后续行动及直营转寄售案例的验证缺口。

## 12 月 11 日｜AI Sales Forecast 同店销售增长（SSSG）会后书面补充

韩慧于北京时间 12 月 11 日 22:18 发出[英文纪要及原会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-f2de3f16bebc819181d7c5ec1c247e93_15583dc88e508191963b6ed2390f4d47&account_id=personal)，请参会者补充或更正。[中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-2977e16751ec81919e2caf98927631ca_15583dc88e508191963b6ed2390f4d47&account_id=personal)与邮件附件逐字节一致。两版记录同一场会议，所列为阶段性共识。邮件未载 Ivy 对最终规则的签核。

### 对已有记录的补充

- **预测流程。** 按目标流程，AI SF 先生成 Trendline。财务在 Planning Tool（PT）补入模型尚未覆盖的未来举措，集团评审后的目标调整也在 PT 处理。意臣需修订原流程图中“集团先下达总目标”的起点。此前约定的 PT 二期上线前过渡方案仍单独保留。财务按月更新 Calendar，年度预算、季度和月度滚测各按届时公布的日程启动。12 月 17 日拟讨论的 Trendline Actualization 另行跟进。
- **同店和可比基数。** 书面纪要与 v157、v158 的原行号、分期选店及同比计算原则一致。内地按 `retail_group_code = 1` 筛选，再按原行号开关日期判断。FY27 开业日须早于 2025-04-01，关店日须晚于所选期末。模型先预测门店销售，SSSG 按相同门店两期汇总结果计算。预测可还原一次性影响，上年同期分母保留原始实际值。
- **历史与次新店。** 书面明确 Power BI 可查 2025 年至今，按所选期间动态计算同店清单。此前历史需从数据湖取数重算，最早可追溯日期待核。纪要注明 Power BI 无原生次新店分类。业务上仍可按上一财年开业推算，FY27 的次新店开业范围为 2025-04-01 至 2026-03-31。不要预设有现成静态标签。
- **直营转寄售仍缺完整算例。** Sampson 原会邀要求比较一家店在转营当月纳入和剔除时的 SSSG，核对与上年同月的销售衔接。英文纪要将转营写成 re-branding，后续按原会邀的经营模式转换理解。两版纪要只说明门店未彻底关闭时仍可能入选，未附当月两种口径的计算对比。1814／1810 截图仅说明原开业日取法，换号原因未证实。此前 iStore 关于加盟与直营互转的字段说明涉及另一场景。后续要分场景核对原行号、有效期和销售归属。

### 纪要列出的六项行动

英文表多处统称 Project Team。下表依中文稿列具体团队与交付内容，原件未列截止日，完成情况待后续材料确认。

| 事项 | 责任团队 | 待交付或确认 |
| --- | --- | --- |
| 1. 原行号与历史数据 | 意臣、数据相关团队 | 核对原行号开关店字段及更早历史的获取办法，列清数据需求。 |
| 2. 同店增长偏差 | 项目团队、CTF 财务 | 在 Accuracy 专题确定偏差算法、阈值与验收口径。 |
| 3. 价格带 | 意臣、CTF 财务 | 确认定价商品按牌面价划分的层级、边界及跨档规则。计价黄金不套此规则。 |
| 4. 预测流程 | 意臣 | 更新流程说明，标明 Trendline 起点和集团目标调整环节。 |
| 5. F99 黄金回收 | CTF 财务、意臣 | 提供零售、批发及结算记账样例，核对换新正负抵扣，避免因数量为空而漏减旧金金额。 |
| 6. 门店形象与业态 | 意臣、CTF 业务及数据团队 | 取得 Shop Style 分类和映射，核实已交付业态字段的用途。逐字稿提及 Mall Scale，书面纪要未列字段名。 |

前版记录：版本：v159 · 2026-12-11。补入 Sampson 发给 Vivian 的 12 月 7–11 日英文周报及 12 月 14–18 日计划。

## 12 月 11 日｜发给 Vivian 的财务系统周报

Sampson 于北京时间 17:57 向 Vivian 发出[英文周报](https://chatgpt.com/library?file_id=libfile_fde3_f-bf4aef726cfc81918b9896e44b77655c_15583dc88e508191963b6ed2390f4d47&account_id=personal)。正文内嵌的 `image001.png` 为本周实际汇报版本。原始会邀来自 Vivian，邮件中未见她对本期周报的批复。以下为汇报口径及后续计划，原有工作记录保留细节。

### AI Sales Forecast

- 财务与 BI 已对齐内地同店销售增长（SSSG）的计算原则。各期按期末重新选店，用同一批门店的上年同期原始实际数作基数。定价商品价格带和以旧换新抵扣原则已对齐，具体分档、F99 交易关联等仍按专题记录核实。12 月 3 日和 8 日三家供应商已对齐跨系统集成流程和版本管理规则，接口触发、耗时及技术验收仍需跟进。
- **滚测排期取决于 Anita 与 Wing 对业务流程及 AI Trendline 使用方式的共识。** 12 月 10 日记录写作 Win，12 月 11 日发给 Vivian 的周报写作 Wing，后续周报沿用 Wing，保留早期资料原文。两方确认后再定端到端时间表，每月 9 日仍是参考目标。
- **12 月 17 日**计划与意臣（Yichen）逐项澄清未决需求，讨论 Trendline Actualization，即月初如何补齐实际数并保留后续预测。具体时段以专题会邀为准。

### Planning Tool 一期

- 12 月 7 日项目组通报 UAT 已签收，44 项中 41 项已解决、3 项转入二期。9+3 演练由各市场填报、集团合并。Novus 已确认 12 月 21、22、29 日支持，**23 日为新增内部演练**。A&P 和 Professional Fee 两份模板改由各市场直接上传，部分用户尚未测试，需核对权限并在培训中演示。
- Workday 部署决定 SSO 和用户权限何时可用，延误会压缩用户试用时间。**12 月 15 日**由 Sampson 与 Dennis 核实生产环境，**16 日**由 Sampson 主持周会，跟进单点登录、权限及手册。**18 日**按计划先讲 9+3 流程，再分 P&L、Inventory 和 CAPEX 培训，为 21 日演练做准备。周报注明 Sampson 当日休假，培训照常列入团队计划。

### DSC / o9

- 港澳及海外 MFP 已完成测试，成品 OTB 仍在复核。期初库存尚未导入，暂时无法验证期末库存和周转。各团队已交年度数据，内地试运行按 FY27 8+4，实际数截至 11 月、12 月起为预测。内地 8+4 滚测数据提交仍需跟进。
- **12 月 14 日**计划与 o9 澄清 CoC 比较基期、WOC 与库存周转定义及未结生产订单口径，再统一跨系统共用字段命名。**12 月 15 日**为 OTB 复核目标日，待按成本法核对期末库存和周转，并验证财务口径剔除加盟批发库存的结果。正式签收另行核实。

前版记录：版本：v158 · 2026-12-11。补入内地同店判定的门店编号与日期实例，并合入 DSC／o9 财务字段复核及 12 月 10 日 MFP／OTB 周会材料。

## 12 月 11 日｜AI Sales Forecast、BI 与 DSC：同店判定用哪个门店号和开业日

同一门店可能有多个行号。财务判断同店时按原行号的开关日期筛选；关联本期及上年同期销售时，还要按有效期核对每段交易应归属哪个行号。以下是同日 SSG 专题的截图补证。

- **筛选和公式。** [Sheet2 门店对照](https://chatgpt.com/library?file_id=libfile_fde3_f-5f95204ea7648191a420c728458eab7f_15583dc88e508191963b6ed2390f4d47&account_id=personal)显示筛选项为 `retail_group_code = 1`，对应会上所说的内地零售范围。[Sheet1!E5 演示公式](https://chatgpt.com/library?file_id=libfile_fde3_f-f2772ae73a9c8191b8f11126e90ce56d_15583dc88e508191963b6ed2390f4d47&account_id=personal)取第 3 行的期间末日，按财年起算：`ref_branch_start_date < DATE(FY−2,4,1)` 且 `ref_branch_end_date > 期间末日` 才标为 Same Store。两端均不含等号。零售范围筛选不在这条日期公式内。
- **1814 对应 1810。** 1814 的 `branch_start_date` 为 2022-11-01，但 `ref_branch_code` 为 1810，`ref_branch_start_date` 为 2018-05-08，与 1810 行的起始日和原起始日一致。按原开业日 2018-05-08 测试开店条件，不能因现行号较晚启用就把门店历史截断。
- **案例边界。** 两个日期都早于 FY27 的门槛 2025-04-01。若仅用 FY24 门槛 2022-04-01 演示差异，原开业日通过，误用现行号日期则不通过。此为开店条件推演；对照表未展示原关店日，不能据此确认任一期最终同店资格。后续核对 1810／1814 各自有效期和交易明细，确认可比两期销售不重不漏。截图不能确定换号原因，也不能证明所有转营均保留同一原行号。

## 12 月 11 日｜DSC 字段命名：Finance 反馈复核

[财务反馈表 1211(1)](https://chatgpt.com/library?file_id=libfile_fde3_f-75b27398a37c8191bf01c83bf10d61bb_15583dc88e508191963b6ed2390f4d47&account_id=personal)与[同日 1211 版](https://chatgpt.com/library?file_id=libfile_fde3_f-a93196ea15bc8191b65d374696fdca8d_15583dc88e508191963b6ed2390f4d47&account_id=personal)的 Layout 单元格内容、建议和批注相同，按一批反馈计。以下行号为 Excel 实际行号，补正 v155 仅统计整格红字及三位反馈人的记录。

- **范围。** 429 行资料扣除 18 行分隔符和 2 行主数据（138、421，K 空白），有 409 个字段位置，K 列原名去重后 242 种。L 为 Caroline 108 格，M 为 Sampson 409 格。N Rita 4、O 沈娜 10、P 黄元凤 34、Q 卢傲环 8，合计 56 个非空单元格，覆盖 52 行（92、97、99、102 行各有两人反馈）。其中 46 格为命名意见，沈娜的 10 格为问题。M 列 53 个黄底单元格对应上述 52 行及 M12；黄底不表示已批准。
- **红字范围。** I、K 两列共 10 格、8 行。K13／14／17 为平均售价上轮滚测、季度目标及当期对季度目标差异，K45 为财务目标销售银码 CoC%，K163 为商品目标销售银码。另有局部红字：I90／91「管理大类」、K90「集团」、K91「集团」「周转目标」、K92「成品OTB期末成本周转(天)」。M12 的 `Cycle-over-Cycle?` 带问号，CoC 的全称、比较基期和公式仍需 o9 解释。

### 待 o9 解释后再定名

| 行号 | 需澄清的业务含义与建议差异 |
| --- | --- |
| 90–94 | 「集团」是集团总计还是分市场？90／91 与 94／93 是否只差管理大类层级？区分年度预算、滚测目标和 o9 计算结果，不能从英文初稿反推定义。 |
| 92、97、99、102、103、105 | 沈娜要求解释 97 对 92、99 对 97、102／103 对 92 的区别，以及 105 财年累计 COGS 是年度目标还是滚测。核对计价方法、是否含加盟批发、期间、分母及天／周单位。卢傲环建议 92／97／99 英文明确保留 OTB。 |
| 102、321、350、408、419、427 | Sampson 写 `WOC (Weeks)`，黄元凤写 `turnover (Weeks)`。第 102 行在 YTW 覆盖周数报表下，第 92 行在财务成本周转目标报表下；需核对是向前覆盖还是周转指标，不能只做天周换算。 |
| 84–86、125、135、137、284、299、306 | 卢傲环强调转营净变动及新开门店数量；Rita 建议次新店用 PY Opened Store。折扣率有 Sales Realisation Rate、Discount Rate、Sales Discount Rate 三种意见，须先查计算方向；积分使用率是否以 RSV 为分母、批发率是否为价格系数也待核。 |
| 119、237、245 及入库、在产、重量字段 | 黄元凤批注要求对齐 90901、914，原文 `material_nature_Grouop` 的拼写及其与业务分类的映射待查。Receipt／Stock in、On-Order／Pro-Order、Weight／Gold Weight 须核实业务范围，尤其是否仅为金重。 |

**版本与动作。** 12 月 10 日周会 PPT 第 8 页示例的 M 列为黄元凤，12 月 11 日财务表 M 列为 Sampson、P 列才是黄元凤。须按文件和列头辨认。各语言界面统一显示英文的前提是方案获采纳。先核中文含义和计算口径，再将共用字段与 Planning Tool 对齐，DSC 专用字段另审。Sampson 拟 12 月 14 日安排 30 分钟 Q&A，未见会邀、定稿或配置回执。

## 12 月 10 日｜MFP／OTB 运营周会材料补充

[12 月 10 日周会 PPT](https://chatgpt.com/library?file_id=libfile_fde3_f-abb1aa7035ec8191b29c976ecef0149f_15583dc88e508191963b6ed2390f4d47&account_id=personal)与下文同日运营周会纪要合读，属于同一场会议。

- **港澳海外 UAT（第 3 页）。** 卢傲环确认 MFP 测试完成。黄元凤仍在验证 OTB 新增成本法、剔除加盟批发库存后的期末库存及周转，12 月 15 日是争取收尾的目标。UI 与 Excel 导出同一字段的币种显示不一致已提 ADO **1042711**（P4）；另列的字段命名建议为 P4、Pending Discussion，两项分别跟进。
- **版本（第 2、4 页）。** 议程写 FY28 滚动数据，内地明细表列 FY27 9+3，会上明确本次试运行按 **FY27 8+4**（实际至 11 月，12 月起预测）。沈娜的库存目标、Rita 的财务目标／门店／费率／预测金价年度数据已交，滚测预计下周提供；Caroline 已交年度和 7+5。商品目标随财务 9+3 自动刷新是后续安排，未证实已刷新。全月预测与 Current 已实际化零售周的衔接仍待核。
- **预计库存与目标库存（第 5–7 页）。** Planning Tool 按自然月×业务分类看 Ending Stock，o9 按周×业务分类×系列×线上／线下。计划月末与自然月末最多相差 6 天。13.1 需分别取得 OTB 和预计自然月末库存；A&R 的执行预测与 OTB 计划口径不同。若按日推算，应拆销售、到货、回仓等流量，从已知库存滚算，不能按比例拆期末余额。到货按 ETA 或均摊等规则未定。按 MFP 目标 COGS 分摊、同月各周沿用月目标是目标库存方案；CN／HKM／ID 的渠道粒度和是否加回加盟批发实际库存仍列待确认，财务查看须能剔除。
- **第 7 页讲者备注仅为演示。** 示例先以财务周转天数÷30 保留一位小数，乘财年累计月均 COGS 得基准目标库存，再除未来三个月月均 COGS 得 Target MOC，示例 WOC＝MOC×4；反算周转天数用财年累计日均 COGS。100 天、次年 4 月 COGS 为 25 均为假设；月末次日起每 7 天为一周仅用于演示，不能据此认定 o9 周历、字段公式或跨月拆分方法已定。
- **原料 OTB（第 9 页）。** 八类管控层级为半宝、宝石、淡水珠、翡翠、海水珠、和田玉、石胚、天然钻石。年度以成品 OTB 按业务分类×系列×线上／线下计算需求；滚动拟用商品视角审核发单结果在中模层级计算，两者均汇总至八类。当前试运行不含原料 OTB，仍依赖 AP／DP 与审核发单流程。

前版记录：版本：v157 · 2026-12-11。补入 AI Sales Forecast 内地同店增长（SSG／SSSG）专题，更新同店判定、可比基数、转营取数与需求收敛进展。

## 12 月 11 日｜AI Sales Forecast 同店计算与需求收敛

**专题已举行，财务和 BI 说明了内地同店口径。** 早前“尚余 SSSG 专题”的安排更新至此。模型先预测门店销售，财务按同一批可比门店计算增长率。验收偏差、历史数据和部分需求仍待确认，不能据此认定蓝图已签收。

依据为[逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-fcbff8962c888191a5867ac63fa21957_15583dc88e508191963b6ed2390f4d47&account_id=personal)（北京时间 14:59–16:03）及 Frank 的 [ss_demo.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-93317d9aff508191969cbfabd8bb59a4_15583dc88e508191963b6ed2390f4d47&account_id=personal)。[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-d048fbbb101c819185d473aaa9260d26_15583dc88e508191963b6ed2390f4d47&account_id=personal)可完整解码，时长 1:04:12，逐字稿末段为 1:04:03。下列时间按逐字稿定位，未逐句听校。字段名以演示表为准。

### 如何判定同店

- **内地零售店（04:42–11:24、12:23–14:27）。** 先筛选 Retail Code＝1，再按原行号日期判断。按所选期间末确定财年 FY，4–12 月取公历年份加一，1–3 月取当年。两个条件须同时满足，即 `ref_branch_start_date < DATE(FY−2,4,1)` 且 `ref_branch_end_date > 期间末日`。FY27 全年开店门槛固定为早于 2025-04-01，开店恰逢门槛日或关店恰逢期末日均不入选。不能按滚动满 12 个月判断。示例表仅演示日期条件，未覆盖零售标记和空关店日期的处理。
- **按期间重选（12:23–13:46、21:31–24:57、39:20–40:54）。** 月、季、半年、全年各按对应期末筛选，按门店和期间关联销售。未来期还需考虑计划开关店。FY27 例中，2025-04-01 至 2026-03-31 开业为次新店，本财年开业为新店。新店与次新店按财年划分，不能把所有未入同店的门店都归为新店。
- **示例复算。** Sheet1!E5:W34 共 30 家模拟店、19 个期间，570 个日期判断均与表内结果一致。Branch_A 于 2026-07-04 关闭，计入 Q1，排除于 H1 和全年。Branch_X 于 2026-12-31 关闭，计入 P08，排除于 P09 和 Q3。季度或年度同店销售不能直接累加各月按不同名单算出的同店销售。
- **转营和翻新（07:49–10:09、15:08–20:38、24:42–24:57）。** Frank 说明，BI 依原行号的开关日期判定，按原行号串联同一家店换号前后的销售，避免只取现店号而漏掉部分月份。短期翻新停业本身不取消资格，不套用连续停业 21 天规则。11 月 24 日准确率评估另有剔除翻新影响的要求，两个样本口径分别维护。
- **转营取数仍须验证。** 此前 iStore 书面资料称加盟与直营互转会改变 `ref_branch_code`。本次确认了财务要求的销售连续性，尚不能据此假设源系统该字段永久不变。需用转营实例核对 BI 原行号、源系统门店号、原行号及根行号的有效期映射，验证跨号销售无遗漏、无重复。

### 如何计算与核对增长率

- **可比基数（25:10–35:25）。** 先定本期同店清单，两期均取这批店。RSV 同店增长率＝本期实际或预测 RSV 合计÷上年同期原始实际 RSV 合计−1。Qty 同理。ASP 先在两期分别用合计 RSV÷合计 Qty 计算，再算同比。大区和全国均先汇总再计算，不能平均各店增速或单店 ASP。门店、大区、全国均有分析需求。现有 BI 可看日、周等期间，不能据此推定 AI 模型日频交付。此次说明门店资格，原有货类范围和零分母等例外处理分别核对。
- **一次性影响（26:06–32:00）。** 预测今年 RSV 时可按事件还原去年台风停业损失，或扣除异常调价带来的临时增量。现行人工预测可从全国层面调整，季度滚测会分区评估。实际及预测 SSSG 的同比基数都保留去年同期原始实际数。未确定统一的自动调整系数。
- **历史与验收（35:28–38:45）。** Power BI 按期间动态算名单，未单独保存各期清单快照。Frank 口述可见范围为“25 年到现在”，更早期间需核数据湖覆盖和重算能力。同店一致性偏差的衡量和验收留待后续 Accuracy 专题，未新增阈值。AI SF 与 Power BI 最终在哪里汇总，仍按集成设计跟进。

### 本次一并澄清的需求

- **价格带与系列（42:05–45:10、47:31–50:18）。** 黄金价格带适用于定价黄金，计价黄金 F 类不按该价格带划分。按牌面价归档，调价跨档后重新分类，分档数量及边界待财务确认。未上市系列可以举措纳入，上市后按系列跟踪学习，模型需考虑新品对既有系列的蚕食。不额外假定“次新系列”有单独的业务分类或 SOW 已改。
- **滚测流程（45:18–47:31、56:30–57:22）。** 先出 Trendline，再叠加尚未反映的举措和集团调整，集团总目标不作为生成 Trendline 的前置约束。后续财务定稿、目标分配仍保留。正式与过渡期的系统分工沿用三方对齐记录。预算及季／月／周滚测的具体启动时间待财务提供，Trendline Actualization 仍需另议。
- **F99 旧金抵扣（50:18–56:30）。** 对以旧换新，ICS 新货按全额记正、旧金抵扣记负，两笔共同计入净销售，不能因数量为空就丢弃负金额。Rita／财务待核零售端与批发端的记账和结算影响。单独回收与换新如何区分、交易关联及数量处理仍需核实，不能把所有 F99 当作已匹配换新，也不能把会上粗估的占比当固定参数。
- **新店与门店标签（57:22–1:03:39）。** BD 已批准开设的新店有 12 个月的月度业绩目标。尚未获批或未定具体店址的计划可按城市、店铺形象等占位估算。Shop Style／Shop Tag 有现成分类，先看现有标签并核对旧标签清洗与手工映射。会上指出已提供的数据含 Mall Scale，意臣需内部核对字段和使用方式。其余问题留待后续 Q&A。

前版记录：版本：v156 · 2026-12-11。补录 11 月 17 日 Planning Tool 超级用户培训，涵盖版本管理、汇率与金价、清数、授权和维度维护。保留 12 月 10 日 Vivian 的上线交接与后续项目进度。

## 11 月 17 日｜Planning Tool 一期 Foundation & General Settings 超级用户培训

Sampson 以 Super User 身份请 Fiona Li 在全体用户培训前讲解基础设置，Vivian 约 24:20 加入。依据[培训逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-d296bc77e7648191b4be8a23f65a8627_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[会议录像](https://chatgpt.com/library?file_id=libfile_fde3_f-a4e93cad196c8191be940d5b9321a2f9_15583dc88e508191963b6ed2390f4d47&account_id=personal)关键画面。下列时间为录像位置。共讨论 10 个场景，前 9 项包含实操演示和流程讲解，第 10 项说明提醒功能限制。记录反映 11 月 17 日测试环境，正式验收、生产权限与 12 月演练安排分别取证。

### 开版、实际数及权限

- **建立或复制计划版本（02:19–06:44、12:24–20:48、23:49–27:43）。** 在 Modeling → Model Management → Versions 选择来源，使用 Create Plan Version，复核名称、说明、来源版本、期间及权限。完整复制时检查 Copy all data（含汇率）和 Copy modeled rows（含 CAPEX 等所有建模表的逐行记录）。公式与规则、覆盖项、拆分、备注、历史审计及情景有各自的选项。建空版时不带入原数据。保存后等就绪提示，刷新并核对目标数据。可用 Date created 核实旧版。25:18 画面中的脚本另要求旧版恢复至已有目标时清除仅目标有的数据，本次只讲了选旧版作为来源，未演示覆盖已有目标后的清除结果。Archive version 的具体行为也未讲清。
- **实际数与计划期（06:44–12:24）。** Left scroll limit 控制可回看的历史范围，Start of plan 定义计划起点，End of plan 决定末期。计划起点前按 Actuals version for overlay 取对应实际数，实际数更正应回实际版本处理。展示实际数的前提是实际版本已有数据，外部自动加载另核。检查期间锁定，误选 Completion Day 可能锁住原拟录入的日期。新版本启用 Audit trail 才便于追踪后续修改，Copy audit trail history 另管历史复制。
- **可编辑性与锁版（04:45–06:44、20:07–23:49、53:17–54:43）。** Cube Sheet 需选到可写的末级 Level 和具体维度成员，汇总层不能直接录入。Modeled Sheet 按行维护。版本权限可按组配置 Hidden、Locked、Locked Except Notes、Import And Notes Only、Full Access。整版 Locked version 演示中，数值和公式不可改，界面显示 Locked Except Notes，单元格变灰并可查看锁定提示。若只要关闭市场填报、仍需 HQ 处理 NOP → NP 和抵销，应单独核对分组权限，避免提前整版锁定。
- **报表共享（54:43–58:22）。** Dashboard 可按用户或组授予 View／Edit，Report 还可按 Level 共享给有该层级访问权的人员。共享页面和录入权限需分别核对。Fiona 说明当时分享 Dashboard 不会自动发邮件，需要另行通知用户。

### 汇率、虚拟版本和金价

- **汇率导入（27:43–40:55）。** Integration → Import Data，先选 Actuals 或 Plan 及目标版本，选择 Standard 下载模板。示例以 CNY TO HKD、HKD TO CNY 分行标明方向，Level Code 填 GROUP，Split Label 留空，去除 Region Code／Name，按月填数。按 Account Code 映射到对应币对及汇率类型，按 Level Code 映射至集团层。完成后到 Modeling → Currency Exchange Rates 切回同一版本逐月核对。该配置下各层级共用本版本汇率，样例的 1.00 仅供演示。
- **汇率类型与比较（35:19–38:59、41:06–46:30、48:44–49:14）。** 每个科目选一种汇率方法，可在 Modeling → Custom Accounts 查看。Average 为月平均，Current 为月末。Vivian 以 P&L 和 BS 采用不同汇率举例，实际配置逐科目核实。虚拟版本 V3 引用示例 V1 的业务数据和 V2 的汇率，仅供比较，不可编辑或作为导入目标。Offset (Month) 调整的是汇率月份。44:30 画面未勾选 Enable Constant Currency Reporting，恒汇率报表效果仍须单独核实。
- **金价（46:48–49:19）。** 讲解沿用 Plan → 目标版本 → Standard。48:18 脚本列加权平均或标准化金价科目，Level 为 `Group (only)`，Split 留空、去除 Region 并按月填数。不要将其与汇率样例的 `GROUP` 直接互换。现场未完整演示金价模板上传。后续手工录入金价用于清数演示，不据此推断 Topline 自动重算。
- **假设变更通知（00:55–01:47）。** Fiona 明确当时仅修改汇率或金价数据不会触发系统提醒。与 Topline 脚本 J12 的一期人工邮件安排一致。Dry Run 由 Aaron 提供假设，Vivian／Sampson 开版。协调正式发布人与 Sampson 的通知分工，说明版本、期间及影响范围。版本就绪的页面提示不能代替假设变更通知。

### 清数和维度维护的风险

- **清数（49:19–53:06）。** Integration → Manual Import → Erase Data。先核对版本、科目或整张 Cube Sheet、期间、Level 和是否包含备注。52:06–52:36 画面为 V2、Gold Price_Weighted Average、2026 年 4 月、Group。界面明确警示，选择汇总科目或父层级会清除范围内下级数据，系统科目和公式单元格的值不在清除范围。测试用隔离副本，完成后刷新 Dashboard，并检查非目标范围。
- **批量新增维度值（58:23–1:02:32）。** Modeling → Dimensions，可先导出现有结构核对，再通过 Import Dimension Structure 下载模板。演示模板 A5／B5 填维度名称与代码，从第 6 行起 G／H 列填新增成员代码与名称。新增或更新选 **Update and append**，误用 Remove 或 Reload 有删除或重载风险。本次仅讲解流程，未完整执行导入。该选择仅针对维度结构，A&P、CAPEX 等业务数据重传规则须按各模板另核。

前版记录：版本：v155 · 2026-12-11。补入 AI SF 调研收口、Trendline Actualization 与蚕食效应验证议题，以及 DSC／o9 字段命名的 Finance 反馈和待澄清字段。

## 12 月 11 日｜AI SF 调研收口、Trendline Actualization 与待验证议题

- **调研进入收口，不等于需求已签认。** Sampson 向 Ivy 汇报，需求收集接近尾声，尚余 SSSG 计算规则和准确率专题（准确率场次暂拟约 12 月 28 日）。韩慧已把未决问题及缺失资料整理进 Question List，并把 SSSG 会延长至 1 小时；因无法覆盖全部问题，会议先处理重点，余项另约专项 Q&A。意臣还需再安排一次 Interim Insights 会议。以上是调研与澄清安排，蓝图、模型规则及完成日仍以后续书面确认和交付为准。[调研安排截图](https://chatgpt.com/library?file_id=libfile_fde3_f-14aaaacadf108191bfd8854f07193758_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [韩慧邮件截图](https://chatgpt.com/library?file_id=libfile_fde3_f-78d4410d7f288191b579ebfba9ad0ab2_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **Actualization 必须单独讨论。** Ivy 明确提出需要讨论 Trendline 的 Actualization，进一步确认 12 月 10 日记录的月初实际化不能只按“例行重跑整版”处理。待意臣在蓝图中说明实际数覆盖期间、预测保留、版本及审计追溯、与 PT 接收金额的对账，以及人工调整何时退出；当前没有新增批准规则。[Ivy 回复截图](https://chatgpt.com/library?file_id=libfile_fde3_f-a44138d67d3481918f1a603768b2be35_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **把蚕食效应和新需求识别列为验证问题。** 调研需区分新品／新系列带来的真实增量与既有品类转移，防止 Trendline 与 What-if 对同一影响重复计数、抬高 RSV，并用历史数据验证蚕食强度及持续时间。配套评审表还列出并行 FY27 9+3、FY28 Budget、13 周 Outlook、门店关闭日期变化、特殊目标／RGM 调整、部分重批和旧修正退出等场景；这些是 CTF 待验证问题，不是已批准逻辑。[关键问题截图](https://chatgpt.com/library?file_id=libfile_fde3_f-274346653a808191a15c954878b94357_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [SBUX CTF 评审表](https://chatgpt.com/library?file_id=libfile_fde3_f-2f8517e11df081919533f06e86de03fe_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **案例边界不变。** Starbucks／SBUX 材料只用于发现问题和设计测试；Planning Tool 名称可作跨系统识别参考，均不自动成为 CTF 的版本、计算或审批规则。

## 12 月 11 日｜DSC／o9 字段命名 Finance 反馈及 Q&A

- Finance 已收集 Rita、黄元凤、卢傲环和沈娜的建议，但仍有多项现有字段含义不清。Sampson 拟先把红色项请 o9 解释，再于下周一约 30 分钟 Q&A；Finance 只有在理解业务定义后才能给出名称建议，当前没有最终字段字典或系统采纳回执。[沟通截图](https://chatgpt.com/library?file_id=libfile_fde3_f-40059a0c1d88819184dffc0a2f145f07_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- 12 月 11 日 Finance 反馈表共 429 个资料行；Rita、沈娜、黄元凤建议列分别有 4、10、34 个非空项。K 列有 5 个酒红字待澄清字段：`财务目标平均售价上轮滚测$`、`财务目标平均售价季度目标$`、`财务目标平均售价当期vs季度目标差异$`、`财务目标销售银码CoC%`、`商品目标销售银码$`。这些只是待解释对象；Caroline、Sampson 及各 Finance 建议列均不是最终批准名称。[Finance 反馈表](https://chatgpt.com/library?file_id=libfile_fde3_f-a93196ea15bc8191b65d374696fdca8d_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v154 · 2026-12-10。补入 DSC／o9 字段命名复核的责任、时限与未决边界；保留 Vivian 年假期间的 Planning Tool 一期交接、培训与 Dry Run 调整。

## 12 月 10 日｜DSC／o9 MFP 与 OTB 字段命名复核

依据[字段命名讨论逐字记录](https://chatgpt.com/library?file_id=libfile_fde3_f-d6865d58a3688191a55ed894deefd494_15583dc88e508191963b6ed2390f4d47&account_id=personal)（13:59–14:13，自动转写）及会上使用的[429 行复核工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-bfb0cd9f982c8191b68ff1d15a1a33b3_15583dc88e508191963b6ed2390f4d47&account_id=personal)。后续财务反馈版可作建议汇总依据，不把自动生成的交叉仲裁标签当作业务批准。

- **复核对象和顺序。** o9 后续界面拟统一显示英文字段，但本会没有批准最终英文名称。业务用户先核现有中文字段是否符合财务含义、是否能理解，再核建议英文；重点为 K 列字段，同时可检查 G／I 列视图和报表名称。遇到如 `COC／CoC` 等业务方无法识别的字段，须先由 o9 澄清定义及用途，不能仅翻译后视为确认。
- **建议列不是定案。** Caroline 的建议和 Sampson 的 M 列初稿均为讨论输入。Planning Tool 的既有叫法可供识别同类业务概念时参考，但本会没有形成“全部字段必须与 Planning Tool 一致”的决定；DSC 专用字段、跨系统共用字段和财务内部常用语仍要分别判断。用户修订优先于自动生成的融合版或差异标签。
- **分工与时限。** Rita、沈娜、黄元凤等按各自熟悉的模块筛选复核，不要求每人逐行审完全部字段；先把已知模块的中文、英文及定义问题写入各自建议列。会上要求 12 月 10 日下班前反馈，Vivian 拟于 12 月 11 日上午与 Sampson 汇总再看一遍，之后才向项目组和 o9 提交对齐版本。当前尚无最终确认、项目组采纳或系统配置完成回执。

前版记录：版本：v153 · 2026-12-10。补入 Vivian 年假期间的 Planning Tool 一期交接、培训与 Dry Run 调整，以及三方行动项跟进要求。

## 12 月 10 日｜Vivian 年假交接给 Sampson 的 Planning Tool 上线安排

依据 [Vivian 与 Sampson 的交接逐字记录](https://chatgpt.com/library?file_id=libfile_fde3_f-c4ab0284f7508191a6c4c72547c9ea0c_15583dc88e508191963b6ed2390f4d47&account_id=personal)（15:02–15:41，自动转写）。下列日期按会中“下周”及 12 月演练排期换算，均为香港／北京时间。以下是工作指引和拟议安排，部署、SSO、权限、手册发放和演练结果均待实际确认。

### 周二确认进度，周三照常主持例会（00:18–04:00、12:21–14:42、23:17–26:23、37:14–38:44）

- **12 月 15 日（周二）下班前**，Sampson 与 Dennis 核实 Workday 生产部署是否完成、系统是否恢复可操作，并事先对齐周三议程。无论是否就绪都告知 Vivian。有明确风险尽早告知 Ivy，不等到例会才报。休假期间如确需商量或发出前把关，可用 Teams 或微信联系 Vivian，微信可能没有即时提醒。
- **12 月 16 日（周三）15:00–16:00**，Vivian 在航班上，由 Sampson 主持 Planning Tool 周会。两种情况都保留会议，及时同步 Ivy 和 ICC，不等 Vivian 周四返岗。请 Dennis 会前备妥可供 Ivy 审阅的用户手册草稿，会上过内容和周五培训安排，询问 Ivy 是否希望在周五分发前先看。
- **部署就绪**，确保 ICC 的 Lydia 和另一位同事（转写为 maodan，按邀请核名）参会，明确 SSO 何时可用，衔接权限、登录与演练前试用。进度正常时 Andy 无须专门出席。
- **部署尚未就绪**，请 Dennis 和 Andy 一起出席，说明预计恢复时间、赶回原排期的办法以及对培训和 Dry Run 的影响。仍争取 18 日培训，若周四或周五恢复，用户可能只能在 21 日首次操作。若 21 日确实无法启动，Sampson 先核对整体顺延一天后各场人员能否参加，Vivian 17 日返岗后可调整日历。顺延只是预案。

### 12 月 18 日（周五）培训和权限（04:00–14:42）

- 14:00–15:30 全员主场，包含只读用户。15:30–16:00 P&L，16:00–16:30 Inventory，16:30–17:00 CAPEX。若主场超时，导入实操移入分场。Sampson 周三负责介绍安排，周五主讲分工沿用此前记录。
- Vivian 拟发名单给 Dennis 配权并另向用户说明职责。20 个许可拟分配 18 个、预留 2 个，含待到岗名额，最终以名单为准。按 Level、Dashboard 和报表区分编辑及只读权限，例如库存可编辑、Topline 只读。CAPEX 是否由唐金科实际上传，仍待 Vivian 向伍琦确认。
- **A&P 和 Professional Fee 的市场提交分工已调整。** Vivian 转述与 Ivy、Elsie 讨论后的安排，各市场拟直接上传，不再先交 Yetta／集团 FP&A 统一代传。按此更新培训与权限，集团合并仍须保留。部分市场用户 UAT 只做过 P&L／SG&A，P&L 分场要补讲两份模板的共同字段、差异列、Level 选择与上传，给实际操作人留答疑时间。
- **Cost Center 仅按本次讨论的两类费用模板和阶段理解。** 一期未直连 SAP，正确的 Level 是关键。1 月提交时若暂时查不到成本中心，可先线下留底，预算定稿及 3–4 月后续上传前补齐。Dry Run 仍应练习查找和填入，不能据此把其他模板、COA 或 Department 一概设为可选。

### Dry Run 补充（14:42–23:17）

- 以 P&L 为主，覆盖 Topline、各市场 P&L 及费用、Inventory、OTB、CAPEX、BS／CF，补入 NOP → NP 和 CFO Scorecard。Sampson 按最新日历向团队说明 21、22、23、29 日安排。原 21、22、29 日 Novus 支持时段另见 12 月 7 日邮件，新增 23 日内部安排不等于供应商已确认新增支持。
- **12 月 23 日（周三）**拟 10:30–11:30 检查各市场进度。只有 Topline 和市场 P&L 至 NOP 已稳定，才于下午拟定的 15:30–17:00 由 Aaron 处理 NOP → NP，随后生成 CFO Scorecard。上游未齐时数字会变，先完成上游。23–25 日留作缓冲，跟进 CAPEX。BS／CF 需等 Jay 29 日返岗，届时收尾。
- **Sampson 要核实** Frank 是否已把最终 CFO Scorecard 模板分享给 Aaron 和 Yetta，可问 Frank 或两位接收人。Frank 负责模板和必要调整，实际出表人待核实。跟进 Frank 反馈的下载问题，尚不能确定由部署造成。

### 三方会议纪要和行动项（27:05–37:14）

- Lead time 受业务流程调整影响，内部模板和时间待进一步确认。对外用 relevant stakeholders，不把等待归因于特定个人。其他可估时间的行动项写明负责人（PIC）和目标时间，具体日期未定时至少向新红、孙方雨核实预计月份。“春节前”为会上建议，临时方案评审日期未定。
- 在设计签署和 UAT 前明确三系统的版本命名与交接、接口调度及触发、数据粒度和日历转换。PT 版本命名由业务方决定，管理员锁定／解锁，o9 侧关注所需交接版本。PT 按自然月提供数据，DSC 回传 OTB 及自然月末预计库存，须与 4-4-5 周历衔接。Topline 确定且门店分配不影响后续输入时，门店目标分配和 P&L 编制可并行。把系统处理、传输和业务复核时间纳入计划，保留过渡期线下调整和手工上传备选，尽早澄清依赖以减少设计签署后的变更。

前版记录：版本：v152 · 2026-12-10。补入 DSC MFP／OTB 运营周会：港澳海外测试收尾、FY27 试运行数据、自然月末库存方案、目标库存拆分与原料 OTB 的依赖。

## 12 月 10 日｜DSC MFP／OTB 运营周会：试运行、自然月末库存与原料 OTB

[周会智能纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-937ca2dcd3388191a6f97b8d31d3347b_15583dc88e508191963b6ed2390f4d47&account_id=personal)记载 10:02–10:42（香港／北京时间），为带时间戳的自动转写；[同期录音](https://chatgpt.com/library?file_id=libfile_fde3_f-75932552290881919569d571cf6c89c8_15583dc88e508191963b6ed2390f4d47&account_id=personal)约 40 分钟，未逐句独立校听。人名和缩写按既有项目记录核对。这场运营周会与当天原拟举行的 DSC 指导委员会及同日 FP&A 滚测分工会是不同事项。

### UAT 与试运行

- **港澳海外（00:10–04:25）。** 卢傲环的 MFP 测试已完成；黄元凤沿用内地用例验证 OTB，现阶段逻辑未发现重大问题，期初库存尚未入数，库存结果无法核对。拟 12 月 14–15 日复核，争取 **12 月 15 日（周二）**关闭 OTB 测试；保持分市场正式签收另行留证。该测试版本最短库存覆盖约 30 周，黄元凤担心进入 FY28 后约七八月会缺下一财年销售输入。o9 提及未来 AI SF 滚动 18 个月可缓解，仍需核实销售输入和 WOC 的覆盖范围。港币／人民币切换已加入；Excel 下载表头追加所选币种后缀，与界面名称有差异，已提 ADO 待产品跟踪，中文译名由安琪与业务确认。
- **年度数据与滚测（04:30–10:20、36:32–39:50）。** 四位业务负责人已交年度数据。沈娜提供财务库存目标，张晶（Rita）提供内地年度财务目标、门店数据、费率和预测金价；两组拟下周给更新滚测。商品年度目标已提供，现有滚测为 7+5，需确认最新版本；如已编制 FY28 商品年度计划，可另放入 o9，与财务 FY28 计划分别维护。o9 预计 12 月 10 日处理并放入试运行环境、11 日起可查，尚无上传或业务复核回执。环境就绪后安琪／o9 应通知相关用户何时查看、验证什么，可群内点名或约 15–30 分钟短会，邮件留档；孙方雨明确不接受默认通过。
- **Current 与整月预测（06:14–10:20）。** 当前试运行按 **FY27 8+4**：11 月实际数已出、12 月仍为预测；12 月实际数齐备才进入 9+3。这不改变 FP&A 正式 9+3 的申报周期或版本名。Current 是 o9 的最新工作版本；以 12 月 14 日周界为例，此前刷新为历史实际，此后为周计划。财务仍提交完整自然月预测，即使月内已有已过周。o9／安琪待与财务核对整月计划如何落到零售周并处理当月已经实际化的部分，避免重复计入；本会未定拆分或上传规则。

### 自然月末预计库存与目标库存

**13.1 回传的业务用途（10:20–17:35）。** 财务需要 DSC 的 **OTB 和预计自然月末库存（Reporting EOH）**，尤其要能在 3 月 31 日把预计结果与财务目标比较，用于三表分析及下轮滚测。Planning Tool 定下轮目标还考虑现金流、商业举措和拆货等影响。OTB 是其中一项输入；会议没有给出以 OTB 代替已下单量、直接估回货或还原 EOH 的规则。库存是期初加减到货、销售及其他库存流动后的时点余额，不能像销售额那样直接按日比例拆周末库存。

**方案状态（15:10–21:27）。** 会上讨论先核计划月末和自然月末差异能否接受、待配补货模块具备日粒度时按日计算、或在 MFP 以存货流量推算自然月最后一天。近期也可评估仅对跨月周处理：从已知周界库存起，把影响库存的流量按适用规则落日后加减；原有零售周拆日系数可作起点，预计到货、回仓、展销和开店等需核数据与业务规则。孙方雨要求 o9 先给可行结论和方案，若不能做则书面说明；o9 口头答复可以做，细节线下核清。沿用孙方雨／张颖跟进，待 o9 提交可复核样例及拟议的算法、适用范围和处理时点。会上未选定算法，未验证精度、触发方式或交付日期。

**OTB 目标库存的拆分（21:37–26:17）。** 供应商给出的设计是将财务月度目标按市场和业务分类接入，用 MFP 目标 COGS 占比拆到系列及渠道，再映射到周；归属同一自然月的各周使用相同的月末目标值。这是管理目标的拆分方式，不能用来推算实际或预计 EOH。内地称能提供月×市场×业务分类×线上／线下；港澳及海外的 FY27 暂先按月×市场×业务分类提供，线上／线下可暂按 COGS 比例拆。港澳及海外从 FY28 预算开始提供线上／线下目标，若编预算时也补出 FY27 可比数据，可调整后再提供。市场层级在本议题指 CN、HKM、海外。

**含加盟批发的 OTB 计算与财务查看口径（26:17–27:40）。** 财务原始库存目标不含加盟批发库存。供应商建议测算整体 OTB 时先将加盟批发库存加至财务目标，再在报告层剔除对应库存，计算剔除后的 EOH／周转。Elsie 要求财务查看的结果不含加盟批发库存，含批发的 OTB 目标必须明确标注。这是输出及标签要求；逐步计算、货权及成本处理仍按既有核对流程验证，未批准一并扣除批发销售成本。12 月 4 日记录的成本法／牌面价双轨仍待用实际数据比较。

### 字段与原料 OTB

- **字段字典（27:47–31:38）。** Caroline 提出 MFP 英文字段名，黄元凤主要提出 OTB 中文名称。Elsie 要求先把 DSC 专用字段和不同系统共用的字段分开，统一共用定义和名称（如周转、COGS），再定简体、繁体和英文展示。o9 已整理字段清单，孙方雨会后与 Sampson 等核对跨系统用语；发纪要附表和单个 UAT 用户建议均不代表审定。
- **原料 OTB（31:42–36:08）。** 已收到八类原料管理层级定义。当前设计是年度计划由成品 OTB 按业务分类、系列、线上／线下及市场拆出原料需求，再汇总到原料管控层级；滚动计划拟以财务与商品 OTB 对比后最终审核的发单结果为输入，按中模拆原料需求，依赖 AP／DP 能力及发单审核节点。当前 FY27 试运行不含原料 OTB；会上提及 MFP Release 2 拟于 2027 年 1 月与 AP／DP 一同推进，未给出获批上线日。Elsie 要求先看 AP／DP 与审核发单的端到端流程和时间，暂未评审该设计。孙方雨拟在 AP／DP 相关 UAT 时与业务拉通，并提到 1 月底安排三模块联动压力测试；中模全量计算性能由 o9 跟进。此次流程评审及压力测试，与 12 月 4 日 PMO 已记录的 DP Rel 1 开测及 1 月初 AP／DP 跨模块业务联测分别跟踪。

前版记录：版本：v151 · 2026-12-10。补入 FP&A 对滚测时间的复核、AI SF 月初实际数更新要求和 Planning Tool 二期建议。端到端时间表待 Anita 与 Win 对齐。

---

版本：v151 · 2026-12-10。补入 FP&A 对滚测时间的复核、AI SF 月初实际数更新要求和 Planning Tool 二期建议。端到端时间表待 Anita 与 Win 对齐。

## 12 月 10 日｜滚动预测分工、时间安排与系统需求

**业务分工与排期。** Sampson 发给 Ivy、Anita 并抄送 Vivian 的会后邮件写明，预计由 Win 团队牵头销售预测，FP&A 继续编制 P&L。会上讨论由业务团队与区域协调销售目标、提供业务举措。Anita 与 Win 仍需确认是否以 AI Trendline 为预测起点、业务输入及复核时间、Win 团队如何参与。待流程明确后再敲定完整时间表。三家供应商提供的技术耗时不含业务沟通与审批。

### 会后邮件列出的参考节点

| 环节 | 时间及适用范围 |
|---|---|
| AI Trendline | 在滚测前一个月的月底提前运行，为月初业务复核留出时间。 |
| Actualization | 月初实际销售数据可用后，用实际数补齐上月尚未结算的日期，保留后续预测，无需例行重跑整版 Trendline。 |
| Topline for OTB | 暂以每月 9 日向 Caroline 团队提供汇总 Topline 为目标，前置流程待定。该节点不要求同步完成门店拆分。 |
| 门店目标 | 在下一季度开始前一个月的 25 日左右收齐区域复核后的门店目标，往前预留约两周供 RGM 逐店沟通，遇周末可调整。该日期为季度前的回收目标，向 DSC 发布的具体时间另核。 |
| Karen 复核 P&L | 小滚测约 14–15 日，大滚测通常在下半月，会上提及 20 多日。 |
| 管理层终审 | 依当轮滚测日历和管理层档期确定，未固定为 29 日。 |

### 系统需求与后续分工

- **AI SF 蓝图。** Sampson 会上表示将提前向意臣（Yichen）说明月底预跑和月初 Actualization 的要求，确认传给 Planning Tool 的实际销售额一致。实际数更新后的版本命名及保留方式仍待确认。此项是常规滚测功能，与 12 月 9 日提出的集成就绪前临时协助上传实际数分开跟进，后者的服务范围尚待确认。
- **排程。** 每轮可调整 Forecast Calendar，需同时支持自动定时执行和手动触发。Sampson 先与意臣和 Planning Tool 团队沟通，待 Anita 与 Win 对齐后再更新并正式分享排期。会后邮件记录需求及方向，尚无供应商交付承诺。
- **Planning Tool 二期建议。** Ivy 提议预算及大滚测（3+9、6+6、9+3）可采用驱动因素模型，支持差异解释与自动瀑布图分析。小滚测（如 1+11、2+10）可沿用上版并直接上传调整后的数据。两种方式均待二期评估。
- **仍待核实。** 原邀请提及的 DSC 接收门店目标和 COGS 的具体时间、年度预算额外复核时间，未在本次会后邮件中敲定。滚测参考日期不能直接套用为年度预算时间表。

**依据。** 以[12 月 10 日会后邮件及原邀请](https://chatgpt.com/library?file_id=libfile_fde3_f-37b8f2258fec8191bc9ce1a744c214c0_15583dc88e508191963b6ed2390f4d47&account_id=personal)为书面口径。[会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-22cbaa6754048191a4c5027ffb9f1a1f_15583dc88e508191963b6ed2390f4d47&account_id=personal)补充实际数更新（05:39–12:28）、二期建议和分工（13:57–19:06）、业务参与（20:11–26:56）、门店回收与报表复核（27:08–30:35）、排程及后续（31:08–33:20）。[录音](https://chatgpt.com/library?file_id=libfile_fde3_f-d01fd79fcdf481918734402c1a965e73_15583dc88e508191963b6ed2390f4d47&account_id=personal)与同日此前上传件一致，未逐句独立复听。同一会议及重复上传件只计一次。

前版记录：版本：v150 · 2026-12-09。补录 AI SF 蓝图拟议的实际数上传过渡支持及服务范围待确认事项。

## 12 月 9 日｜AI SF 蓝图待议：集成就绪前的实际数上传支持

- **拟提需求。** 聊天后续消息（10:07）记录，拟在 AI SF 蓝图阶段向意臣提出，请其在系统集成就绪前协助 FP&A 上传实际数（Actuals）。当前状态为拟提出，意臣回应、具体数据范围、各方分工及服务安排待确认。
- **服务范围待核。** Vivian 在被引用的 10:03 消息中判断，前文所指的实际数更新（Actualization）可能超出 Hypercare 或维护合同的覆盖范围。截图未展示前文所指的具体系统、数据范围或合同条款，按初步意见留存。
- **相关流程。** 此条记录 AI SF 临时的实际数上传支持请求。PT 一期仍按 v149 记录由 Market & Function FP&A 提取和上传实际数。AI SF 先于 PT 二期上线时的预测调整和批准总额回传仍按 12 月 8 日三方过渡安排另行跟进。

按 12 月 9 日收到的材料归档，截图仅显示聊天时刻。[聊天截图](https://chatgpt.com/library?file_id=libfile_fde3_f-7a9c62ac039881919cd1698c8e02b220_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v149 · 2026-12-09。合并 12 月 9 日全项目主档与结构化导出包的增量，重点更新 PT 一期实际数上传、DSC 库存双输出、三方未决事项及各台账的统计范围。保留此前的原始邮件、会议记录和版本历史。

## 12 月 9 日｜五项目跨系统工作记录

[全项目主档](https://chatgpt.com/library?file_id=libfile_fde3_f-5b3061947ed881918ab12c1c97a615b2_15583dc88e508191963b6ed2390f4d47&account_id=personal) 与[分目录导出包](https://chatgpt.com/library?file_id=libfile_fde3_f-822038c7efbc8191b234eacf6c52c150_15583dc88e508191963b6ed2390f4d47&account_id=personal)内的主档逐字节相同。导出以 v146 为基础，包含后续补充。包内 16 份专题记忆、4 份镜像与交叉复核记录、3 项任务说明、26 段历史对话摘要均可在 Markdown 中查回，三份 JSONL 的 49 条内容不重复计数。历史对话为整理稿，不能代替原始录音、签收邮件或财务底表。12 月 7 日技术会的九条链路和韩慧 12 月 9 日补充的五项风险沿用 v147、v148。

### 01｜AI Sales Forecast

- **预测、调整、分配分开。** 预测覆盖中国内地线下珠宝和钟表。按零售周建模，用日权重转自然月。历史可识别、未来可取数且回测有改善的因素进模型，新增管理举措在 PT 单列，偶发停业等仅用于历史清洗，防止同一增量算两遍。按经营渠道分别评估聚类，四象限看销量和销量波动。CV、聚类店数、子模型数量及 POC 提准幅度均按试验条件理解，不作统一验收门槛。日拆分用于期间衔接，日级准确率不列为模型 KPI。
- **组货与门店。** AP 的宽度指门店覆盖哪些中模、系列和价位段，深度指备货件数。沿用 Ivy 12 月 7 日确认，AP 不设销量硬上限。验证重点是重点系列增配到店与销售增量、金价剧烈变动下足金销量与 AP 的关系。8.1（录入内地四区月目标）由 AI SF 展示 PT 总盘并校验四区合计。9.1（区域复核门店目标）维持区月总额，不跨月挪数；优先调足金件数属待验证建议。规划新店临时 ID、统计聚类和吸收取整差额的 Dummy Store 分开，平衡店不下发 DSC。
- **历史连续性。** 同店、次新店、新店、闭店、翻新和转营分别处理。原址翻新与转营换号分别核对 Branch Code、ref_branch_code、Bay ID 和转营映射。转营需续接历史；未开新店跨城改址需重估城市货类结构和爬坡。翻新需区分停业、临时位、重开和增量衰减，具体百分比取历史样本验证。
- **调研与蓝图。** 12 月 11 日计划讨论 SSSG，蓝图结构和分工、版本表修订及一页过渡方案分别跟进。历史标签风险虽标 Closed，W5 同时写明 2023 年 3 月起手工台账待补，不能据导出摘要认定全年份签收。已获 UAT 账号、数据视图可用、样例探查完成分开判断。2027 年 1 月 5 日需求收敛、1 月 11 日首版蓝图与原型、2 月 19 日蓝图确认均按送审计划记录。Ivy 已排除 1 月 21 日作为财务签核日。WBS 正式锁版、140 工作日试运行部署期限和三个月陪跑起算点待核。

### 02｜Planning Tool

**六步培训流程。** 按导出包 12 月 9 日快照及对话 26 所记 Vivian 审阅与 Sampson 修订，更新 12 月 7 日的口头示例。① HQ 开周期及版本 → ② 各市场下载模板 → ③ 线下填报、上传、校验并提交 → ④ 集团合并审阅，必要时定向退回修改重交 → ⑤ 管理层定稿，HQ 锁定唯一只读 Final → ⑥ **Market & Function FP&A 提取并上传实际数**，随后由 HQ 锁定并滚入下个周期。第六步英文用 “Extract & upload actuals (e.g. Dec)”，兼容闪报与月结。未到实际化月份的预测仍保留，各市场无须重交整套 9+3 工作簿。一期市场实际数需要从多系统线下提取，集团 FP&A 和 Novus 不代传，自动集成属于二期方向。

- **权限与模板。** 集团审阅时可锁市场写入、保留 HQ 完成 NOP 至 NP 和抵销的权限。集团调整与退回市场修订分别处理。共享报表复制后使用。历史操作记录中月度 SSSG 对应 001，重点系列对应 018，NOP 至 NP 关闭 Copy Formulas Mode 后粘贴值。日期格式曾因浏览器语言出现 MMDDYYYY 与 YYYYMMDD 差异，导入以当前模板为准。Frank 的 P&L、BS、CF、库存格式模板需跟进库存样本和目标格式、Entity／Elim 改名后的公式。集团敏感实数底稿不外发供应商。
- **验收与上线。** 一期 44 项登记为 41 Fixed、3 转二期、0 开放。12 月 7 日会上已通报签署，导出补述 Vivian 已签，Ivy／Lydia 书面回执归档仍单列。生产迁移已提加急，环境就绪后由 Issac Lau、Andy Wu 与 Lydia、IT 苗江衔接 SSO 和权限。12 月 18 日培训安排按新增材料记 Sampson 休假、Vivian 讲背景和流程、Dennis 演示系统，约 20 名持证用户按名单核对，另顾及 Winnie 等用户的预培训及英文支持。
- **演练。** 12 月 21 日下午、22 日上午、29 日下午为支持窗口。内地按 Ivy 建议由金欣上传 REV 至 NGP、Rita 上传其余 Topline 和 Supplement，两人需确认分工以防同层级同货类覆盖。SCM 书面排期列 Luo Yong Jian，较早记录列梁永健 Arthur，未核前不合并身份。30–31 日评估就绪情况。FY28 Budget 以 PT 提交为目标，是否启用备用方案看上线决定。
- **二期映射。** 导出对话 06 把 23 张模板的 227 项与已识别来源的 102 项实际数分开，后者含 Lucanet 84、Power BI 11、SAP 4、PT 计算 3。另有 14 项涉及 AI SF 的预测混合输入。来源清单不表示已自动化。P2-023（损益表与库存商品成本对账）在 v37 新增，v38 更新 P2-004（实际数及映射）和 P2-009（成本中心至资金中心），23 项仍为候选需求。

### 03｜DSC 与库存财务口径

**13.1（回传 OTB 和预计自然月末库存）须有两项输出。** DSC 按期初、预计进销和货权算出预计库存，PT 缺少这些明细，单凭 OTB 无法还原库存。13.3（编制初版财务报表）据此测算资产负债表、现金流和金贷，显示与管理目标的差距。14（财务审阅及模拟）和 15.1／15.2（向 DSC 提供下轮库存与周转目标）给出的是管理目标。目标不替代预计值，也不触发本轮已批 OTB 重算。孙方雨与张颖跟进一期按比例估算自然月末库存的方案，算法、人工触发和实际到数时效待验证，原生日级能力属后续配补货阶段。

财务周转按货权剔除加盟批发商自有库存，保留集团所有的中央仓、直营和寄售库存。不能随之机械扣掉集团已确认的批发发货成本。检查合并 Offline 后是否仍可识别各门店性质，区分财务 DII 与前瞻覆盖周数 WOC。成本价法与牌面价法仍需并行比较。Rel 1 仅覆盖相应 MFP 和成品 OTB 范围，港澳海外 OTB 收尾、原料 OTB 和全市场终验分开。12 月 10 日指导委员会、17 日 AP 启动 UAT 及次年 1 月 AP／DP 联测按计划跟进。

### 04｜三系统接口、版本和排期

| 核对主题 | 后续引用口径 |
|---|---|
| 门店与成本 | 对外写 AI SF 10.1（下发实体门店周目标）→ DSC o9 12.2（制定执行计划并测算 OTB），10.2 仅作表内接收核对。取消的是 AI 拆店结果回传 PT 的旧接口，保留 PT 10.3（计算月度货类 COGS）及 11.1（向 DSC 提供 COGS）。11.2 的 Collection 指商品系列 RSV 目标。 |
| 输入与输出 | PT 接收基线的 API 方向与 PT 对外输出能力需分别核实。12 月 7 日技术表第 4、7、9 项含 PT 写 OSS 方案，导出记载 Novus 提到出站需外部拉取。拟由中间件拉取发布版后写 OSS，尚缺联调结果。第 9 项为最终库存与周转目标，COGS 专版另列。保留单租户五项风险及选型待确认状态。 |
| 粒度与版本 | 业务会 PT 内地总盘与技术会货类×区域、字典 by region 分别核对输入字段和输出用途。PT 保留批准全额，回 AI 为调整差额及选定基线标识。财务与门店定稿同主版号，分配用基线各自可追溯。预算 18 个月预测、o9 跨财年计划能力及 PT 单财年 12 个月展示分别描述，注明起止月份。 |
| XC-40 至 XC-42 | 核 BOE／BOY 月度滚测是否入 PT、常规月滚测初版放行人、9.1 区域复核是否需 10 日日终前完成、门店目标供本轮或下轮 OTB、港澳及国际周目标入 o9 的路径、Gate 1 最终锁版授权。另核预算是否须年底预跑、o9 日权重与 Frank 的 Day Index 是否一致。 |
| XC-46 | 版本表核对 BOE／BOY、Offical 字段、43 行 ETL 映射、33–36 行源版本保留、Period 与各类 Final 留存、财年前缀。另查耗时表第 27 行文本求和显示 0.0 WD 的风险。33 项流程方向与版本、耗时逐项确认分开，估时不作 SLA。 |
| 日历及过渡 | FY27 9+3F 集团 14 个工作日从 12 月 1 日起，7 日为市场 Topline 截点，内地准备更早。FY28 预算按 v29 于 1 月 4 日启动、6 日交 Topline、12 日交 COGS、15 日 OTB 回市场、20 日交 P&L 与库存、2 月 3 日管理层审阅。PT 一期演练和现行财务提交分别排程。AI 先上线时先测手工过渡，PT 二期再测正式接口，保留应急入口。 |

取零售日历时按实际日期映射。2026 年首周从 3 月 30 日开始，只说明该年 o9 周界。逐日样本至 2028 年 12 月 31 日，2032 年 4 月 1 日为参数值。2024 计划年第 53 周有明细，2030 属参数。避免将样本日期外推为 PT 固定财年起点。

### 05｜跟进清单、沟通与历史模型

- **不同台账分别引用。** 导出快照列 AI SF 细表 SF001–032 共 32 项，合并表 V8.1 的 R001–018 共 18 项未关闭、15 项 P1、R001 的预算及高珠价位段有变更争议、0 项锁入蓝图。本次更新 R002、R004–008。Elsie V8.2 列 11 项未关闭（4 进行中、3 待确认、4 待验证），涵盖预测和数据、PT 上线与 CAPEX、DSC、三方技术、Novus 工时、版本缺陷与签收归档等。Sampson 疑问表快照 81 项、42 未关闭。编号体系和统计日期分别保留，不相加、不自动销项。导出记载的其他平台任务状态仅作历史参照。
- **协作。** Sampson 统筹财务业务衔接，黎新洪牵头集成技术，孙方雨负责 DSC。区分 Ivy Cheng 与黄凯仪、Vicky Chui 与 Vicky Cui、胡志军与 Jun Ye。给 Ivy 用英文一页摘要，给 Elsie 最多三点。给 Vivian 的对外稿简明委婉，先列共识，再按会议日期列遗留事项、动作与 PIC。节点号附业务描述，邮件附件导读标明对应工作表和列。中文审阅、英式英文；正式双语对照时中文在上、英文在下。复杂问题把中文原理说明与管理层成稿分开。周报保持红灰三行四列、原生可编辑，专项按当次要求添加；周五中午初稿和 18:30 交付分开。个人英语练习先由 Sampson 作答再纠偏。过往零售项目仅供方法参考，与 CTF 的事实、需求和验收分开。
- **现行模型。** FY27 6+6F 案例按 1.0 量价中间表、2.0 级联利润表、3.0 Scorecard、4.0 重点系列回查。季度大滚测以上版为基础做增减并下拆，月度小滚测更简化。区分 RSV 推导、独立 REV 调整、手工调整和实际锁数。批发取货、返利及后勤服务费等需单独追溯。主档同时列 NGP 161.93 亿和 171.83 亿，按 REV 713.47 亿分别对应 22.70% 和 24.08%，需核对版本或调整范围。所列六个系列金额相加为 419.75 亿，与摘要 419.73 亿差 0.02 亿，需用未取整底数复核。个案蚕食率、翻新增幅等不套作全局参数。
- **术语。** A 单为申请单，R 单为报销单，PR／PO 仅作流程类比。积分抵扣与商业折扣分开，F99 回收记录与销售匹配另核。26 个主组按正式字典和映射维护，不按 stock_type 首字母推断。高珠门槛按导出中的吊牌价口径回查业务定义，涉及预算范围、币种和临界值时仍需核对相应原表。

---

版本：v148 · 2026-12-09。补充 AI SF 与 DSC 共用 o9 单租户的五项风险及项目间的协作要求。

## 12 月 9 日｜韩慧补充 12 月 7 日技术会的 o9 单租户风险

[意臣韩慧（Han Hui）的补充邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-5951607f6a048191ab5e82fb8459e5b1_15583dc88e508191963b6ed2390f4d47&account_id=personal) 于 12 月 9 日 10:22（北京／香港时间）发出，对应下方技术纪要第 5 项「AI SF ↔ DSC（o9 内）」。o9 在会议最后一个议题中介绍了单租户共享数据方案。韩慧补充了会上讨论的五项影响。

1. **共享表变更。** 修改共用表的结构或数据会影响两个项目，所有涉及共用表的变更都需由双方团队共同评审。
2. **故障影响。** 租户级故障会同时影响 DSC 和 AI SF，业务影响范围因此扩大。
3. **查询性能。** 两个项目共用大型明细表，随着数据量增长，查询速度可能下降。
4. **发版排期。** 两个项目需协调发版节奏，无法各自独立排期。
5. **日后拆分。** 如需从单租户改为多租户，预计改造周期较长、成本较高。

**跟进状态。** 沿用原纪要分工，由意臣与 o9 核对数据粒度、发版维护及共享数据对双方的影响。后续评估单租户方案时需一并考虑以上五项。邮件未确认最终租户选型、风险处置结果或完成期限，也未变更其他八条数据链路。

---

版本：v147 · 2026-12-09。补录 12 月 7 日三系统技术会的九条数据链路、传输时效及跟进分工，并与 12 月 8 日的业务结论核对。

## 12 月 7 日｜AI Sales Forecast、DSC 与 Planning Tool 集成技术讨论

[黎新洪（Leon）发出的技术会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-562db0e117408191839ebffb8e2ee854_15583dc88e508191963b6ed2390f4d47&account_id=personal) 对应 12 月 7 日 17:00–18:00 的会议，邮件于 12 月 8 日 17:39 发出（北京／香港时间）。下表编号沿用邮件接口表，区别于业务流程图的节点号。

**接入原则。** 数据湖通过 JDBC、API 或读取对象存储（OSS）文件主动拉取数据，外部系统不能直接写入湖表。Planning Tool（PT）支持 API 接收，文件导入目前仅支持手动上传，Novus 待确认能否定时或按事件触发。会上建议大批量、时效要求较低的数据走文件，小批量、时效要求高的数据走 API。PT 所需实际 RSV 和预测基线的业务粒度为货类 × 区域，无需门店或 SKU 明细。实际 RSV 的取数来源和接口粒度仍需核实。

| 序号及方向 | 数据与传输方式 | 时效与跟进 |
|---|---|---|
| 1．数据湖 → AI SF、DSC（o9） | 现有链路由 HIP 定时从数据湖抽取主数据、销售和库存等，再上传至 o9 OSS。 | AI SF 暂按每周一次，意臣根据预测运行安排确认抽数频率及货品主数据特征库字段。 |
| 2．实际 RSV → PT | 可由 HIP 抽数后调 PT API，或从 o9 OSS 读取。Dennis 建议在粒度一致的前提下，由 o9 随基线一起提供，或由 HIP 将同一份数据分两个接口传送。 | Novus 确认是否改从 o9 OSS 取数及粒度，时效待定。 |
| 3．o9 → 数据湖 → Power BI | o9 可用定时任务将预测和门店拆分结果放到指定 OSS 路径，由数据湖拉取。 | 意臣与 o9 确认路径、命名和频率，数据湖团队验证流式读取能否接近实时。 |
| 4．PT → 数据湖 → Power BI | 财务调整后数据可由数据湖通过 JDBC／API 拉取，或由 PT 写入数据湖提供的 OSS，再由数据湖流式读取。 | 原表列出 JDBC 约十几分钟、OSS 流式接近实时、定时任务每小时一次。Novus 核实写入 OSS 及自动触发能力，流式方案待验证。 |
| 5．AI SF ↔ DSC（o9 内） | 单租户方案共用数据库，按表授权访问共用主数据、组货计划（AP）和门店拆分结果。粒度不同时先用 Spark 转换。 | 预计接近实时。意臣与 o9 核对粒度、发版维护及共享数据对双方的影响。 |
| 6．AI SF → PT | 初步方案由 AI SF 在 o9 调用 PT 提供的 API，传送选定的预测基线（Trend Line）。 | 数据量较小且财务时效要求高，目标为接近实时。 |
| 7．PT → AI SF | 技术表以“调整后的目标（Topline）”概括回传用途，拟由 PT 写入 o9 OSS，供 AI SF 拆分至门店。 | 意臣与 Novus 确认时效。回传内容按下方 12 月 8 日业务结论理解。 |
| 8．DSC → PT | 期末库存及买货预算（OTB）可由 PT 读取 o9 OSS，或由 DSC 调用 PT API。 | o9 与 Novus 确认方式及时间。 |
| 9．PT → DSC | 最终期末库存及周转目标拟由 PT 写入 o9 OSS。 | o9 与 Novus 确认时效。 |

**与 12 月 8 日三方会的衔接。** 第 7 项按业务会明确的口径，由 PT 回传最终调整差额及所选基线标识，AI SF 据此还原批准总额后拆店，避免将全额重复叠加。门店目标仍按 AI SF 10.1（下发实体门店周目标）→ DSC o9 12.2（制定执行计划并测算买货预算）表述。第 9 项列的是库存与周转目标，PT 向 DSC 提供月度货类销售成本（COGS）专用发布版本的要求另行保留。财务需要自然月末库存，DSC 一期估算方式仍待孙方雨与 o9 确认。

**尚待技术验证。** 表内时效按方案分别引用，需区分源端生成和调度等待、文件到达后的读取耗时以及端到端交付时间。此次邮件没有确认跨境传输安排、正式服务时限或待办截止日期。12 月 8 日提出由黎新洪／ICC 协调的后续技术讨论仍需另跟进，不能用这封较早会议的纪要认定相关事项已完成。

---

版本：v146 · 2026-12-08。补入三方会后《版本管理说明》的预测周期、官方标签、财务与门店版本的追溯示例，以及仍需确认的接口字段。

## 12 月 8 日｜AI Sales Forecast、Planning Tool 与 DSC 的版本管理说明

[版本管理说明-20261208.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-b908edc79a5c81919a709a21c03e6d90_15583dc88e508191963b6ed2390f4d47&account_id=personal) 含「Version Control」及「Version Naming conventions」两页。下列命名按原表保留；示例中的财年、人员与版号用于解释流程。

| 场景 | 频率及预测长度（Version Control 第 2–4 行） | 门店清单刷新及版本 |
|---|---|---|
| 年度 Budget | 每年一次，预测 18 个月 | 刷新门店清单；支持多条趋势线、财务调整及门店目标。 |
| 主要季度滚测 | 每年三次。3+9F、6+6F、9+3F 的预测长度分别列为 10、7、4 个月。 | 刷新门店清单；沿用 Budget 的高层调整和拆店版本规则。 |
| BOE 月度滚测 | 总览列出 0+12F 至 11+1F，预测期由 12 个月递减至 1 个月。季度栏与 BOE 栏中同名周期的预测长度需按各自场景读取。 | 刷新门店清单；BOE 示例仅用最新趋势线，不设高层调整。 |
| Weekly OL | 每周运行，OLWK01 至 OLWK52，每次滚动 13 周。 | 不要求刷新门店清单；示例的版本及 ETL 落地值为 OL，周次由预测周期区分。 |
| Actual | 每月；预测长度不适用。 | 按命名页第 20 行备注，Budget、3+9F、6+6F、9+3F 的 V0a 关联 Actual 记录，其他版本不另建 Actual 记录。 |

**如何识别定稿。** 命名页分列预测周期（FCST_CYCLE）、基线版本（version）、具体视图（view_type）、ETL 落地值、数据类别、官方标签（原表拼作 Offical）及财年（Fcst Year）。示例先出现 Budget_V1Final，随后 Budget_V0b 被标为 Trendline，Budget_V2Final 被标为 Final，财年另列 FY27。名称带 Final 可以表示某轮调整收口；定位该周期财务最终采用的一版，要结合财年、周期及官方标签。高层调整可在同一轮使用 a/b/c，多轮调整在上一轮 Final 后顺延主版号；V0b 可在任何高层调整后重新生成。总览列有 V1 Anita／Rita、V2 深圳团队、V3 Karen、V4 Store Target 的审阅示意；会上已明确实际复核轮次可变，不能据此固定谁审批哪一版。

**财务定稿如何追溯到门店。** 命名页第 32 行以 Planning Tool 的分配版本 Budget_V2Final 配对分配所用基础版本 Budget_V0c；第 36 行以 DSC 的门店调整定稿 Budget_Store_Target_V2Final 配对门店基线 Budget_Store_Target_V0a。财务与门店定稿沿用同一主版号并核平总额，财务计算时引用的趋势线、分配时采用的基础版本及门店基线可分别追溯。第 33–36 行示例按门店、按周，多个门店视图在 ETL 列均落为 Store_Target，识别具体版本仍须保留源版本字段。

**接口与留存待核。** 总览第 8 行 Period 留空，第 9 行关于四类预测的 Final 是否保存至 o9 均为问号。会上确认的 DSC Current Working View 与历史快照仍依 v144 记录；这项约定不能自动补齐四类 Final 的存放规则。命名页部分源版本与 ETL 示例有差异，如第 43 行 3+9F_Store_Target_V0b 对应 3+9F_V0a；财年也以独立字段呈现。正式建接口前仍须核对字段组合和示例映射，附件没有给出新的责任人或截止日。

---

版本：v145 · 2026-12-08。补录三方会后耗时表的填写状态，并核对目标态流程图 6.3 的修订。下午的会议记录和会前版本保留在下方。

## 12 月 8 日会后｜耗时表已补写，预算及接口时限仍待确认

- **怎样阅读新表。** 《CTF_1208_Three_Vendor_Alignment_Lead_Time_Updated.xlsx》是依据会议整理的工作稿。与会中 Final(1) 逐项比较，中英文清单各有 33 个业务节点，AN 列保留会前参考，AO 列原先为空的 33 行现已补入会议估算或跟进事项。两种语言的版本控制（AB）与耗时（AJ）确认栏均仍为 33 项待确认。后续引用某个时长时，要同时说明是系统运行、财务复核还是等待上下游。
- **滚测与预算分开读。** “Lead Time Input” 仍为 M01–M20。I–K 列列示意臣、Novus、o9 的滚测技术估算，L 列单列人员复核和自然日截点。M06 为 Anita 团队比较并选择基线暂留半天至一个工作日，重跑另计；M12 的自然月 9 日收工前交付物是给 Caroline 团队开展 OTB 的汇总 Topline。M13 拆店约 4 小时，区域复核另排。M16 的周一凌晨批次用于更新实际数，运行 OTB 和审批库存的时间还须向 DSC 核实。不同环节是否并行、何时可以启动，需逐段检查后才能倒排端到端时间。
- **预算栏的状态。** O–Q 三列共 60 格，其中 31 格标为待确认，29 格标示不适用。R 列保留会前拟议的预算排期。各方仍需单独提供预算耗时及业务审阅窗口。
- **PT 6.3 的范围。** 对照目标态流程图 Final(2) 与会上使用的 Final(3)，6.3 在原有“内地 MLC 总盘、不到区域或门店”上补明总盘要与管理层对齐。图上未指定锁版人。将批准总盘拆至实体店仍由 AI SF 处理，版本、回传差额和分配的关系见下方会议记录。

来源为 12 月 8 日《三系统数据集成对接会》逐字稿、会中 Final(1)、会后 Lead_Time_Updated，以及目标态流程图 Final(2) 和 Final(3)。

---

版本：v144 · 2026-12-08。补入三方会第二场的版本交接、财历和耗时、Planning Tool 二期前的过渡安排。12月8日上午 v143 的填表假设和历史财历继续作为会前参照。

## 12月8日下午｜三系统数据集成第二场

**依据。** 会议为 13:58–17:27。按逐字稿的发言时间与会中 1208 Final 核对，以附件 Final 的 M01–M20 及 12/3 流程图的步骤号定位。已达成的业务原则、用于倒排的估时、仍待验证的接口及截点分开引用。[会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-623bf58840d08191a4d136236e8b29b3_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [原始录音](https://chatgpt.com/library?file_id=libfile_fde3_f-8b0f2e958d3481918d76c07ff3f55776_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [1208 会中工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-e50688a0e35c8191b5b81742762888be_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [目标态流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-90931215385c8191b2b9bbbab7548aea_15583dc88e508191963b6ed2390f4d47&account_id=personal)

**版本和业务流转（00:09–01:37）。**

- 预算及 3+9、6+6、9+3 的门店目标采用经管理层审阅的财务总数。每轮从 AI 的候选 Trendline 中在 Power BI 选一条送入 PT。重大假设变化可另跑一批再选，保留旧版。PT 将最终调整差额连同所用基线标识返回 AI。财务定稿和拆至实体门店的 Store Target 定稿按财年、预测周期及同一版次对应，总数对齐。例如 FY28 Budget V2 Final 对应 FY28 Budget Store Target V2 Final。分配时如使用更新的门店基线，须另记其版本。保留原版本号，并以 Trendline／Final 标签方便检索所用基线和定稿；版本号不绑定指定审阅人。每周期仅一份当前正式门店目标送 DSC。月度 BOY 和每周 13 周 outlook 有各自用途，不能照搬季度拆店流程。
- PT 的财务用户选定给 DSC 的 COGS 后，由管理员准备专用发布版本供调用，并可回溯源版本。具体管理员、接口和触发点待定。DSC 用 Current Working View 收发最终数据，将采纳的 what-if 结果并回，刷新前保留快照；会上同意保留一年供复核。
- PT 仍可提供自然月 COGS 供 DSC 参考。DSC 一期按计划月展示并标明财历差异，实际商品计划使用系列粒度。预算及主要季度滚测以财务报管理层的数为准，较轻月度滚测（如 1+11、2+10）可按 DSC 商品团队的系列计划。DSC 可向 AI 提供 AP 作拆分参考。三方沿用 o9 已有的零售日历和周拆日系数，AI 按 4-4-5 建模，转自然月与 PT 交接。财务需要自然月最后一天的期末库存，如 1/31 或 2/28；孙方雨与 o9 跟进一期估算方案，日级能力属于后续配补货阶段。

**滚测 lead time 工作假设（01:56–02:37）。** 以下均为会中估计或现行作业安排。系统耗时与人员审阅分别计量，约束未验证的环节保留待核状态。

| 环节 | 12/8 记录 | 依赖及使用条件 |
|---|---|---|
| 3–5.2 预测及选版 | 单条全量 Trendline 约 3.5 小时，三条按串行保守估约 10 小时。Power BI 交接预计数分钟。选定基线导入 PT 可连续执行。 | 取决于输入齐备、算力、数据湖刷新和接口。会议以 12/3 晚齐数、12/4 上午见三版作举例。意臣评估滚测／预算排程如何避开每周 13 周 outlook。 |
| 6.1–7 调整及批准 | PT 随输入重算；如相关团队能同时投入，录入驱动调整暂按 1 天。四区 RGM 与 Kent／Wing 核数约 2 天，Karen 审 Topline 连修改约 1 天，若在日终评审可再留半天。 | 审阅和等待由 Finance 复核。已批准 Delta 回传所说的实时指就绪后无额外批次等待；实际传输受数据量和网络影响。 |
| 8.1–10.2 门店目标 | AI 拆店约 4 小时，RGM 和总部复核、调整另计；同租户下向 DSC 发布近实时。 | 实体门店目标与 P&L 准备可并行。需 DSC 确认最迟何时要到店，供当轮或下轮 OTB。 |
| 10.3–13.2 COGS、OTB、库存及实际 | 小滚测在 Topline 已定且模型就绪时，COGS 计算约 1–2 小时，从初稿到选定版本可能约 2 天。准备可拉取的发布版本约数分钟。ICS → DSC 实际化为现行每周一凌晨批次，历时数小时。小体量 OTB／库存回 PT 在接口就绪并触发后估数分钟。 | 排程、数据量、外部触发及按需运行仍待技术组确认。OTB 运算工时、等候触发的时间、LucaNet 实际装载时长均需另核。 |
| 终审与预算 | Karen 复核完整 P&L、BS、CF 约 1 天；Sonia／Kent 复核约 1 天，跨市场修改可延至 2 天。 | 预算的地区及管理层协商需更长时间，不能沿用小滚测的两天业务窗口。o9 确认可覆盖 1 月发起、至下一财年 3 月的预算展望。预算逐步耗时及工作日目标待财务复核。 |

**滚测的财务截点（01:49–01:54、02:04–02:07）。** Ivy 建议先按环节收时长，再结合 Aaron 和 Anita 提供的 FP&A 提交日历倒排。自然月 **9 日收工前**应有一版汇总 Topline 给 Caroline 团队开展 OTB，此时还未拆至门店；周末按业务安排前移或顺延。集团实际 P&L 通常约 10 日收工后齐备，系统装载约 10–11 日，小滚测与 Karen 看 P&L 约 14–15 日。重大滚测须另与业务负责人对齐 IT、电商、商品、OTB、A&P 等，COGS 可能至 18–19 日才可交。这些日期、逐日示例和原模板 WD 节点各有适用周期，不构成通用 SLA。

**过渡期与后续（02:47–03:27）。** AI SF 按现计划预计 2027 年 9 月先于 PT 二期上线。PT 尚不能按 driver 调整或后续临时不可用时，FP&A 可通过 o9 的 AI SF 界面上传线下调整，沿用一致的交接颗粒度。PT 恢复后可用一期现有总额上传入口把批准总数放入对应版本并对账。RSV、QTY、ASP 可回传，Discount 待二期调研，缺少它不阻碍分配；由 AI 提供 SSSG 信息，PT 没有门店级数据。意臣待环境就绪测试在线编辑等方式。UAT 先验证临时交接，PT 二期可用时再测正式集成，保留应急入口。具体 UAT 日期、过渡期长度和验收安排视 PT 二期排期再定。

| 承接方 | 下一步 |
|---|---|
| 黎新洪／ICC、Novus、o9、数据湖团队 | 拟 12/9 协调技术讨论，明确 PT 以外的拉取／调度或触发方式、数据量、接口路径和两向时间，反馈 Sampson。 |
| Sampson、Vivian、Ivy、Anita | 汇总技术反馈，分别核实大小滚测与预算的复核、返修、提交窗口，再将 Finance 提案交三家供应商确认。 |
| 意臣、Sampson、黎新洪 | 意臣本周准备一页过渡方案，由 Sampson／黎新洪复核，供下周向 Karen／Patrick 汇报。 |
| 意臣、孙方雨／o9、三家供应商 | 意臣分享节点版本表并检查排程冲突；DSC 跟进自然月末库存临时算法及门店目标输入截点。供应商可直接交换日历与日拆分等问题，并抄送 CTF 项目团队。 |

---

版本：v143 · 2026-12-08。补入三方会前 Final 与 Lead Time Cross-check 的 20／24 项活动映射、现行财历截点与待核依赖，以及全节点手册的教学口径。

## 12月8日｜三方会前终版、耗时交叉复核与全节点手册

**本次资料的用途。** 12月8日上午核对三份附件。在上一版九个里程碑和十八项活动的会前记录基础上，本次 Final 的 Lead Time Input 用 **20 项活动（M01–M20）**组织讨论；Cross-check 用 **24 项（M01–M24）**展开依赖与修订时间。两份 Excel 的 01 议程、02/03 中英文节点清单、04 术语页的单元格内容相同。项目流程仍按 33 个业务节点定位，跨表引用活动时同时写明文件和业务节点。同一个 M 编号在两表中可能指不同工作，例如 Final M12 合并锁版及 Delta 回传，Cross-check M12 为审后返修及锁版、M13 才是回传。[12月8日 Final](https://chatgpt.com/library?file_id=libfile_fde3_f-93cf2f8e98dc81918556a986ebbcf027_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [LeadTime Cross-check](https://chatgpt.com/library?file_id=libfile_fde3_f-4d6743d27a4c81919b0e5d9775d91ba6_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 讨论方式及填表状态

- **版本控制（14:00–16:00）。** 以意臣前期调研及版本方案为起点，逐节点对齐跨系统可识别的版本命名、选版、审批与锁版、发布和修订逻辑。重点串起选定的 AI 基线、PT 批准版、只回传一次的差额（批准总额减去所选基线）、实体门店目标批次、o9 唯一正式 OTB 回传版及下周期库存目标。候选命名如 V0a/V0b、V01a/V01b 和锁版权限仍须三方确认。对外数据流沿用 **AI SF 10.1（下发实体门店周目标）→ DSC o9 12.2（制定执行计划并测算 OTB）**，10.2 是同一交接的接收核对标记。
- **耗时（16:00–17:45，之后 15 分钟总结）。** 按任波在12月3日会上所提，由孙方雨先说明 DSC 现行节点、耗时及最迟输入时点。Sampson 已整理 Aaron 和 Anita 提供的 FP&A 现行滚测日历与关键节点，并准备高层级填报模板。意臣、Novus、o9 分列填写滚测工时（I–K）及预算工时（O–Q），再与现行作业窗口、管理层期待的完成时点比较。G/H/N 为现行或日历参考，L/R 为目标完成工作日。记录系统执行、业务复核、等待及返修；有并行活动，列底合计只衡量工作量，排期看上下游依赖和实际截止点。若 AI SF 早于 PT 二期上线，过渡交接也待讨论。
- 两份表均保留12月3日 K 列 33 项流程确认及 W 列 14 项规格定稿、17 项待补、2 项 PT 内部步骤。12月8日版本控制 AB 和耗时 AJ 各有 33 项待确认，AF、AO 的 33 个业务行结论均空。两份高阶表的供应商适用填报格均未见数值。文件名 Final 标识会前工作底稿，各方承诺、实测完成和书面签认应另据会后结论更新。

### 三种财务节奏与待核差异

| 场景 | 财务日历／现行业务基准 | 三方核对时的用法 |
|---|---|---|
| 重大滚测 6+6F | 2026/9/1–9/29，按香港集团财历 21 个工作日，内地 20 个工作日。9/7 中午市场交 Topline，9/8 Karen 审 Topline，9/21 市场交完整 P&L 并与 Ivy 复核，9/29 Sonia/Kent 审阅。 | 模板建议 WD2–3 AI 跑基线，WD4 预留 Anita 审阅／重跑，同时 PT 在 WD2–5 按业务驱动因素测算。市场在 WD5 中午交表，调整后 RSV 推 Power BI 供预审，Karen 线下复核后预留修改、再锁版回传。Karen 的日历审阅角色和 6.3 的最终锁版授权须分别核实。 |
| 压缩滚测 9+3F | 2026/12/1–12/18，共 14 个工作日。12/7 中午市场交 Topline，12/8 Ivy 复核，12/9 Karen 审 Topline，12/14 Karen 审预测 P&L，12/18 安排 Sonia/Kent 审阅。 | 圣诞／新年及周末赶工背景下的压缩参照。现行内地门店 12/15–25 拆分、12/28 录入，与当轮 OTB 若需提前收到门店目标的拟议时点分开。常规 4+8F、7+5F 没有单列同类 Topline 截止，保留各自完整预测提交日。 |
| FY28 年度预算 | 2027/1/4＝WD1。1/6 市场交 Topline、1/7 Ivy 复核、1/8 和 1/11 Karen 两轮复核。1/12 HQ 将含 COGS 的 Topline 交 OTB，1/15 OTB 发市场。1/20 市场交 P&L 和库存，1/21 Ivy 复核。1/27–28 Karen 审 P&L，1/29 审材料及现金流／OTB／库存。 | **2/3 是财历列示的管理层审阅日。** Final 列 1/4–2/3 共 23 个工作日；Cross-check 将 1/4–1/29 计为 20 个工作日，二月部分因其附件缺 2702 截图标 TBC。已独立查 v29 原表：2702!D11 为 2/1 Karen 再审现金流／OTB／库存，E11 为 2/2 再审预算汇报材料，F10 为 **2/3 Sonia/Kent 审 FY28 Budget**。日历佐证排期，实际审批、锁版和各系统按时交付仍待执行证据。 |

**另核会议钟点。** 6+6F 9/29 的管理层审阅在 Final 的 Lead Time Input!H26 写 15:00，在 Cross-check 的 H30 写 17:00。v29 的 2609!C44 明列 3pm，后续引用这版财历时用 **15:00**。[FY27 Finance Calendar – FPA v29，2609、2701、2702 页签](https://chatgpt.com/library?file_id=libfile_fde3_f-de2bd1ad5a748191a038f15f1b82ad30_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 事项 | Final 与 Cross-check 的读法 | 须明确的交接 |
|---|---|---|
| 预算基线进 PT | Final 的 M07（R13）拟 1/5 下午装入 PT，Cross-check 同项拟 1/6 上午。两者都为赶 1/6 市场交预算 Topline。 | 意臣与 Novus 对照 12/24 业务假设、实际 RSV 可用时间和 Anita 选版窗口，核实是否需在 12 月底预跑、何时可装载。PT 可并行做驱动因素测算。 |
| 同轮门店周目标 | 6+6F 现行离线入系统为 WD18。若需供当轮 OTB，Final M14 拟 WD9，Cross-check M15 提出 WD8。预算 Final 列当轮拟 WD8，Cross-check 保留待 DSC 核实当轮／下轮；现行预算离线 1/20 入库是另一时点。 | 孙方雨／o9 核清当轮必须取得的输入及最迟截点，再判断 AI 拆分、大区人工复核、总部调整和发布能否完成。Gate 1 后 PT 计算 COGS 可与 AI 拆店并行。 |
| OTB 与库存返回 | 1/15 为预算 OTB 发市场。1/19 是为衔接 1/20 市场提交而倒排的库存入 PT 时点。Cross-check M17–18 要求核清 DSC 所说 T+1 归于 12.2 计算、还是 13.1 跨系统推送。 | 分别记录 o9 运算完成、发布、PT 装载可用的时间。保留 DSC 当前用时、目标窗口、供应商估时三个口径。 |
| 复核、修订和下周期 | Cross-check 单列 M12（Karen 审 Topline 后修订及锁版）、M13（批准 Delta 回 AI）、M19/M20（实际数据与费用准备、完整三表／Ivy 预审）、M22（Karen 审 P&L 后修订及材料定稿）、M23（下周期 DII 和库存目标回传）。M06 为 Anita 选版及约 1 个工作日重跑缓冲，M12/M22 标 ≥1 个工作日修订缓冲。 | 这些为排期预留，12月8日需确认适用轮次及触发条件。Gate 2 的新周转目标在下一轮生效，本轮已批 OTB 继续执行。 |

### 12月7日全节点手册｜后续引用

手册将开场 0.0 与 33 个业务节点按 7 条泳道、4 个阶段串联。讲解一条数字的去向时，先辨别实绩、无约束预测基线、批准销售目标／调整差额、实体门店周目标、买货预算／预计库存，随后说明对应版本、粒度及责任方。手册的 5.00 亿基线、5.20 亿批准目标、0.20 亿差额、3.10 亿 OTB、51.50 亿库存等属于贯穿教学的假设值。日权重桥接自然月末库存的方法、AP 历史快照的可用性及示例耗时均保留验证状态。[全节点深度拆解与精通学习手册](https://chatgpt.com/library?file_id=libfile_fde3_f-959f189d58448191ad2de078eed1adfe_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- 7 的 Delta 随 PT 批准版和原 AI 基线标识交接。基线重跑时按新基线重新计算差额。PT 在一期／二期按中国内地总盘×货类×自然月计算，AI SF 对外发布实体门店×货类×零售周。大区负责人复核，总部财务在批准月总额内微调。Dummy 留在 AI 核平，AP 在门店×中模层面提供组货结构信号，实际版本及应用点待 o9 样例验证。
- 13.1 回传汇总 OTB 与 Reporting EOH，按货权排除加盟商自有存货，同时保留仍属 CTF 的备货库存。15.2 的 DII 和 WOC/MOC 分别使用财务周转与前瞻需求口径，DSC 需核实基数和换算方法，不能把 DII 直接除以 7 当作库存覆盖周数。
- 两份 Excel 均仍保留 02 页签 H27/I27 的旧参与标记，以及 E40、D41/E41 的“门店损益”措辞。引用时以 10.3 的节点结论为准：一期／二期由 PT 根据 6.3 批准总盘内部计算月度货类 COGS，11.1 交 o9 商品团队参考。内地门店 RSV 目标由 AI SF 发布，PT 预算输出为成本中心费用预算。Level／费用科目映射放在 PT 外部；Cost Centre→SAP Funds Centre 的实现位置和维护方仍待确认。

前版记录：版本：v142 · 2026-12-07。补录 Dry Run 书面分工与具体时段、内地 9+3F 排期、12月8日两版耗时表的使用口径，以及 o9 零售周与自然月的逐日对照。

## 12月7日｜Planning Tool 演练分工与三系统会前材料

### Vivian 的 Dry Run 邮件更新

12月7日08:54 Vivian 随邮件发九页简报和排期。Novus 线上支持窗口为 **12月21日14:00–18:00、22日09:00–13:00、29日14:00–18:00**（香港／北京时间）。请用户在各自时段前或时段内操作，留足下游集团合并时间。Vivian 上午请 Sampson 建 Teams 群，同日下午培训筹备会已通报群建好（见 v141）。12月18日参加培训，缺席可看录影；演练前试登录及权限。[Vivian 的邮件及演练简报，第4、6–8页](https://chatgpt.com/library?file_id=libfile_fde3_f-4653232c3f188191b5bba69aa22b8ba9_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 工作 | 书面分工与交接 |
|---|---|
| 内地 Topline | Ivy 建议金欣上传 **REV 至 NGP**，其余 Topline 模板由 Rita 上传。Vivian 请两人协调确认，以免不同人员向同一模板写入时覆盖数据。12月4日讨论的 RSV 至 NOP 整包上传方案仅留作讨论历史。金欣继续负责内地 SG&A／P&L。 |
| 市场 Topline、P&L | HKM 由 Zoe 带 Ben 上传 Topline，Ben 负责 P&L；ID 由 Sampson 带 Winnie 上传。SCM 的 Topline 与 SG&A／P&L 均列 **Luo Yong Jian**，拟12月9日另作说明。实际上传人按此书面排期识别。 |
| 集团合并与费用 | Aaron 代 Yetta。21日可开始 A&P／Professional Fee；22日起合并 Topline、P&L，29日继续合并并完成 P&L。 |
| 库存、OTB、三表及 CAPEX | 沈娜（CN）、Zoe（HKM）于21／22日做市场库存，OTB 由陆卓君或黄元凤处理。**Vicky 可在市场上传完成后于22日开始集团库存，29日完成**。Jay 于29日做集团 BS／CF。CAPEX 由伍琦、唐金科、胡靖若自21日开始，29日完成。 |

以 Prelim 9+3（备选 8+4）走完整个上传、检查、调整、提交流程，逐日将步骤、预期／实际结果与截图记入 Issue Log。30日视未解决的关键问题安排讨论、处理及必要复测，31日项目组和 Novus 拟向 Ivy 报告结果，确认 FY28 预算上线准备情况；届时如未达要求，再决定备用方案或并行运行。正式签署、部署、演练、上线判断各沿用对应日期的记录。

### 内地 FY27 9+3F 与集团审阅日程

| 日期 | 中国大陆 Topline 工作及集团交接 |
|---|---|
| 11月4日–25日 | 4日启动；11日徐勤／总部业财收首轮开关店、翻新店及翻新影响；20日与四区确认门店变化数字，同时收地区举措、风险及产品计划；25日收各子品牌 RSV／REV（含钟表、HJ、ENZO、HOF）。 |
| 11月27日–12月4日 | 11月27日排完成销售预测，30日发四区；12月3–4日与区总对齐 Q4 销售目标。先看 RSV 总额、货类结构、关键假设，确定总额后再调直营占比和 SSSG。 |
| 12月7、9、14、18日 | **7日内地报 RSV／REV，9日另报 NGP**。集团层面 Aaron 列7日中午为市场 Topline 截止、9日 Karen 审 Topline；v29 为集团列六项指标。各表所列交付范围不同，应保留9日内地 NGP 这一步。14日与 CFO 复核预测 P&L，18日集团向 Sonia／Kent 汇报完整预测。 |
| 12月15–28日 | 地区业财与营业于15–25日拆门店销售目标，总部业财计划28日完成系统录入。拆店与集团终审准备有重叠。内地时间表未指定28日的系统或录入粒度；Planning Tool 演练沿用21、22、29日的独立安排。 |

内地时间表另记首轮与四区核对门店变化对 RSV 的影响、CFO 评审后增加确认环节，启动提前半周以预留收数时间；上轮 6+6 延后一至两周为历史背景。可见页是内地 9+3F，隐藏页留有历史 6+6F／3+9F 参考。Aaron 的本次邮件副本与 v140 已收录的四组截止日期一致，其内嵌财务日历与本次单传的 v29(1) 文件相同。7日中午的提交截止没有对应市场实际提交回执。[内地 9+3F 时间表](https://chatgpt.com/library?file_id=libfile_fde3_f-191069bc54188191b56b46eb47c6cfb1_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Aaron 邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-9f0814c61e108191bc34936abe8a8dd6_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [FY27 财务日历 v29](https://chatgpt.com/library?file_id=libfile_fde3_f-6ba7dd263f2881919de73fdacfe61870_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 12月8日会前两版耗时表

12月3日详细清单有33个业务节点（不含0.0，含 Budget），33项流程方向已对齐；详细规格14项定稿、17项待补、2项为 PT 内部处理。12月8日两版另开版本控制（AB）和节点耗时（AJ）确认，两列各33项均待确认。计划14:00–16:00讨论版本，16:00–17:45讨论耗时和过渡方案，17:45–18:00收口。孙方雨先说明 DSC 侧现有时限，三方再按 FP&A 提交和管理层审阅日期倒排。[12月3日详细清单](https://chatgpt.com/library?file_id=libfile_fde3_f-867c3bcb77e48191a412d195af0c655f_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- **Updated (4)** 的 Lead Time Input 用9个里程碑和每月1–20日甘特图，前两行有开始日／时长示例，其余未填。结束日公式按日期序号加时长，未跳过周末；若 Gate 1 为空，校验也可放行。AO 中预填的文字为倒排建议。凭甘特图显示无法判断能否赶上截点。[Updated (4) 工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-d8031c81056881918990afbe9676c4a9_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **LeadTime Optimized** 将9个里程碑展开为六阶段、18项活动（M01–M18）：准备输入、AI 基线、Topline 审批、拆店与下发、OTB 与库存、三表与终审。I–K 分列意臣、Novus、o9 的预计工作日，适用格尚无填值；业务行 AF／AO 的现场结论留空。附录两图是 Aaron 截止日期与内地时间表的摘录。12月1日实际数到位、3–4日出趋势线、10–13日合表等是表内参考／推算，实际数据可用时点、人工复核、接口等待及供应商运行时长仍需核实。[优化版工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-77b352eb71cc8191baff6ada1a50e1fd_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **审批及并行关系。** 节点6.3草案写 Sonia／Kent 审批后由管理员锁版，优化表 M09–M10 又按12月9日 Karen 审 Topline 后锁版。9日、18日分别有财务日历佐证；Gate 1 的最终授权人、何时锁版、何时回传 Delta 要在会上单独确认。Gate 1 后，AI 拆店与 PT 从批准总盘计算 COGS 可并行。o9 计算 OTB、回传预计库存、PT 合表仍有前后依赖；系统运行、业务复核和交接等待要分别填报，并行步骤不直接加总。单个 AI 版本的合同参考时间也不能代替整链用时。

### o9 零售日历样本与 PT 自然月

o9 以周一为一周起点，常规季度为 4–4–5 周。样本的 02–04 表对同一日期的周、零售月、季、计划年一致，有2,471个连续日期，覆盖2022年3月28日至2028年12月31日。参数表的2032年4月1日为设置值。05 表虽名为 FY2026，明细实际跨多个计划年。后续用实际日期、零售周和自然月对应，不依赖财年名称直接关联。[o9 × CTF 零售日历样本，01–05 页签](https://chatgpt.com/library?file_id=libfile_fde3_f-b4a6770b062c8191a6978adf8e980acb_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 样本实例 | 对三系统交接的含义 |
|---|---|
| W01-2026 为2026年3月30日至4月5日，归零售 M01；Planning Year 2026 从3月30日至次年3月28日。 | PT 按自然月接数，这一周有2天属3月、5天属4月。Lite 将其分为 PW16-2026、PW17-2026 两段；PW 是跨月时的部分周编号。日期可核实，销售金额的星期／节假日权重还须验证。 |
| 零售 M01 于4月26日结束，4月27日已入 M02。9月27日为 W26／M06 末，9月30日已在 W27／M07。 | 回传 Reporting EOH 时，仍需按财务自然月末计算，不能直接取最近零售周末库存余额。 |
| W53-2024 为2025年3月24–30日，计入 M12-2024（42天），当年 Q4 为4–4–6。参数还列2030为53周计划年。 | 2024有逐日明细可复核；2030在当前逐日覆盖之外。业务对不同系统财年标签和权重的签认另行跟进。 |

### 目标态流程图与学习手册的引用口径

12月3日一页流程图按7条泳道、4个阶段和3个审批关口展示目标态。12月7日手册分6章，按开场0.0及33个业务节点串讲，另附20个假设数值算例，适合解释业务逻辑。具体设计沿用逐节点清单、财务日历与后续业务书面回复：[目标态流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-e127e01ebb4081918a2656c0ab08edd8_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [全节点学习手册](https://chatgpt.com/library?file_id=libfile_fde3_f-a35fc3cfb2348191b827971d1abb62c7_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- PT 保存批准总盘；向 AI 回传批准总额减所选基线的差额。内地门店目标由 AI 分配，经 RGM 复核后发 PBI 和 o9，对外以10.1→12.2表述（10.2为接收核对）。Ivy 12月7日已明确 AP 不作预测 Qty 硬上限，使用环节、门店×中模映射及数据验证仍待落实。Dummy 用于 AI 内部取整核平。
- 10.3 在 PT 内依据6.3批准总盘计算 COGS，经11.1供 o9；10.3 行参与矩阵 H27／I27 与详细规格有出入，引用详细行说明。11.2 系列 RSV 的来源另由 ICC／o9 确认。o9 回传汇总 OTB 及自然月末预计库存，按货权计算库存；Gate 2 的库存／周转目标影响下一周期。
- 预算发布以 AI 门店 RSV→PBI、PT 成本中心费用预算→SAP 资金中心为两条不同用途的交接。16.2 和 Budget 行仍有“门店损益”旧文字；PT 一、二期未承接内地门店 P&L，Cost Centre→Funds Centre 的映射位置及维护方仍待定。手册的金额、周转天数、版本代号与时长示例仅用于学习。

前版记录：版本：v141 · 2026-12-07。补入 Planning Tool 一期用户培训筹备会、Ivy 对 FP&A 流程图及参训名单的要求，以及转生产和 SSO 的依赖。

## 12月7日｜Planning Tool 一期用户培训：Ivy 交办、参训范围与权限准备

12月7日 15:00–15:48，Sampson 在培训筹备会上通报一期 UAT 已签署，Dry Run 的 Teams 支持群已建立。正式用户培训计划在12月18日举行，随后用户在 Dry Run 实际操作并可在群里联系 Novus。12月4日记载的是当时的书面签署请求；本次会上通报了新的项目状态，未附各方签署回邮。[12月7日《End User Training Plan for Planning Tool Go-Live》逐字记录](https://chatgpt.com/library?file_id=libfile_fde3_f-a846e075b2ec8191bae68254738fa756_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### Ivy 要 Sampson 跟进的三件事

| 事项 | 动作、分工及状态 |
|---|---|
| 培训用 FP&A 流程图（37:26–40:47） | Sampson 准备一张简单的端到端图。说明 Sampson／Vivian 开新周期并告知提交版本，市场从系统下载模板、填写或调整、上传、核对、提交，集团合并；如需修改，市场重提、集团再合并；定稿后更新实际数，再开下一周期。需要比较时可在系统查看或下载。Ivy 用 9+3 举例：市场提交后，集团在已有版本上更新12月实际数，市场无需为这一步再填交一整份 actualised 9+3 Excel。该示例用于培训，不据此取消当期财务日历上已安排的线下交接。目标是在培训时、Dry Run 前讲清；会上没有另定交图日期。 |
| 12月18日由谁讲财务流程（37:26–38:29） | Sampson 提到当天可能休假，可看录影补课。Ivy 请他联系当日未参会的 Vivian，确认她能否参加培训并带 FP&A 走一遍业务流程；项目背景也拟由 Vivian 介绍，Dennis 负责系统操作。Vivian 出席和主讲仍待回复。 |
| 参训名单与分场（41:11–43:43） | Ivy 请 Sampson 核对最终用户，范围按所有持有 Planning Tool 许可证的用户。会上提及 Vivian 手上约20人的名单仅作核对起点，未确认最终人数。共同背景和操作安排全员参加，“提交什么”按模块职责分场；Vivian 统筹顺序，Dennis 按参训人员重合情况调整，确切顺序待定。 |

### 培训准备与技术依赖

- Dennis 拟在培训前发出中英文手册，以用户熟悉且去除业务数字的 Excel 底稿说明层级、科目、维度和版本，示范 Dashboard、报表、导入和映射，区分用户上传行与系统计算行。FAQ 放入手册并持续补充。Dennis 与 Vivian 对齐一期范围、项目背景和层级呈现。
- 会上讨论12月18日前先为 Winnie 等新用户安排小范围预培训。正式培训倾向普通话，Winnie 可用英文手册、需要时向 Sampson 求助。Ivy 请团队定下授课语言后告知她；预培训具体时间和主讲待落实（29:40–34:30）。
- Dennis／Novus 已向 Workday 提交转生产请求，Isaac 已提交加急工单；生产环境就绪时间待 Workday 回复。环境可用后，由 Andy、Isaac 联同 Lydia／IT 完成 SSO，再按用户职责配置权限、发登录链接并由 Dennis 更新手册截图。目标是在12月18日培训前就绪；现场讨论的常规处理时长并非对本次日期的承诺（43:43–48:13）。

前版记录：版本：v140 · 2026-12-07。补入 Aaron 提供的四次滚动预测截点，以及 FY27 FP&A 日历 v29 中的 OTB 交接、12月实际化和 FY28 预算安排，供12月8日三方会倒排耗时。

## 12月7日｜Aaron 回复滚动预测时点，供三方核对处理时间

12月5日，Sampson 请 Aaron 分别提供 Topline 和完整财务预测的提交／审阅日期，说明是否按自然日或工作日计算。12月7日10:37（北京时间），Aaron 回复四次滚测实例并附最新日历。v135 中“向 Aaron 询问”已取得书面回复；跨月份通用的计日规则仍待确认。单独上传的 v29 与邮件内嵌工作簿为同一文件。[Aaron 的回复及原会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-b20555552e588191a5974e2d640aa9bb_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [FY27 Finance Calendar - FPA v29.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-de2bd1ad5a748191a038f15f1b82ad30_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 四个滚测实例（均为2026年）

| 类型与轮次 | 市场 Topline 提交与 Karen 审阅 | 完整预测（P&L、库存、资产负债表、现金流） |
|---|---|---|
| 重大滚测 6+6F | 9月7日中午市场提交，9月8日 Karen 审阅。日历 2609 标明 5+7F／6+6F 共用部分 Topline，下接 OTB。 | Aaron 给出的最终评审为9月29日 Sonia／Kent。日历另列9月21日市场交完整 P&L，9月24日 Karen 审滚测，9月28日 Karen 审汇报材料，9月29日15:00 Sonia／Kent 审阅。 |
| 重大滚测 9+3F | 12月7日中午市场提交，12月8日与 Ivy 复核，12月9日 Karen 审阅。日历 2612!D21 正文并列 8+4F／9+3F，批注却写“no 8+4F”。Aaron 只确认 9+3F 的截止，是否另交 8+4F 无确认；Dry Run 的备选用数沿用其单独安排。Karen 当天会议的 Topline 用途由 Aaron 邮件明确。 | Aaron 给出的最终评审为12月18日 Sonia／Kent。此前12月14日下午 Karen 审 P&L，12月15日排现金流、OTB、库存及资产负债表审阅；18日另有 Karen 的 OTB 签署会。 |
| 常规滚测 4+8F | Aaron 列为 Nil，即没有单列同类 Topline 截止；日历仍列8月7日市场提交 OTB 所需 RSV／Qty／ASP。 | 8月12日市场提交，8月14–18日为 Karen 审阅窗口。日历分列14日 RF、18日库存／现金／OTB。 |
| 常规滚测 7+5F | 同样没有单列 Topline 截止；日历仍列11月6日市场提交 OTB 所需 RSV／Qty／ASP。 | 11月11日市场提交，11月13–17日为 Karen 审阅窗口。日历分列13日 RF、16日资产负债表；17日的周度更新未标为签署。 |

上述日期是 FP&A 排期，各市场的 P&L、库存与现金流可分步交接。12月7日中午是本轮提交截止，邮件本身未报告市场已完成提交。四组日期及审阅窗口不能直接换算成系统处理时长。日历定位：2608!D28/F26/C35、2609!B19/C19/B36/E37/B43/C44、2611!F29/H27/D35、2612!D21/E21/F19/H26。

### 12月9+3交接，与1月两条并行流程

- **12月初版 9+3（2612）。** 12月7日市场 Topline 含 RSV、Rev、Qty、ASP、COGS、NGP。9日 HQ 向 Caroline 提供 RSV／Qty／ASP，并于中午向陆卓君交含 COGS 的 Topline 供 OTB。10日 EOD 把 9+3F OTB 交回市场，同日市场与 Ivy 审完整 P&L；11日市场交修订 P&L，库存备妥交 Elsie；14日上午11时与 Ivy 审库存。12月18日管理层评审与12月21、22、29日 Planning Tool Dry Run 分属不同环节。
- **FY27 9+3 的12月实际化（2701）。** 2027年1月8日市场交以12月实际更新的六项指标，HQ 将含 COGS 的 Topline 交陆卓君。11日 HQ 向 Caroline 交实际化 RSV／Qty／ASP，市场交实际化完整 P&L；12日 OTB 回市场；14日中午前库存交 Elsie，并安排与 Ivy 复核。此轮更新 FY27 比较基线。
- **FY28 预算（2701、2702）。** 另按新财年编制。1月6日市场按 HQ 模板交预算 Topline，7日与 Ivy 复核，8日及11日与 Karen 复核。12日 HQ 把含 COGS 的预算 Topline 交陆卓君，15日 FY28 OTB 回市场。20日市场交完整预算 P&L（含门店数、RSV、Rev、SG&A、CAPEX）及库存，21日 Ivy 审 P&L。27–28日 Karen 审预算 P&L，29日审预算材料及现金流／OTB／库存；2月1日复核现金流／OTB／库存，2日复核预算材料，3日排 Sonia／Kent 审预算。以上均为 v29 计划日期。

### 12月8日三方会议的使用方式与开放项

12月8日14:00–18:00（香港／北京时间），15楼传喜会议室及 Teams。原会邀已补入供应商联系人。14:00–16:00 Topic 03 拟明确跨系统版本命名、批准人和发布去向，避免重复计入；16:00–18:00 Topic 04 含约15分钟收尾，拟用 Aaron 的真实日期逐步核对 AI Sales Forecast、Planning Tool、DSC o9 的输入最晚何时就绪、输出最迟何时交下一方，排出可并行步骤，以及 AI SF 先于 PT 二期上线时的过渡流程。三方各环节耗时、综合排期、版本规则和过渡方案仍待会上确认。

日历隐藏页“Market FP&A dates”按工作日列出惯例，如 WD7 日终市场交 Topline、WD12 日终交完整 P&L 等资料、WD13 下午与 Karen 审滚测；页首注明假期或会议提前可使日期前移，且此表未包含 AOP。Flow 页列 OTB 依赖 Topline COGS，预留两天并向库存、P&L 和现金流供数，两天的计日方式未注明。上述参考安排与四个实例分别使用。隐藏页另列 WD1 的 BI Hub RSV 就绪，Anita／Rita 团队实际可取用最新月 RSV 的时间及业务复核耗时仍待其确认。

前版记录：版本：v139 · 2026-12-07。补录意臣 W5 周报，更新数据需求初版、蓝图准备、WBS 与环境风险、后续三方及 SSSG 安排。

## 意臣 W5 周报｜11月30日–12月4日进展、风险与下周安排

韩慧于 12 月 4 日 18:21（北京时间）发送给黎新洪、Vivian、Sampson 等，抄送 Ivy、Anita、胡志军、任波、孙方雨等。进度、计划和风险均来自邮件内嵌的三张图。本节记录 12 月 4 日供应商周报截点，后续业务确认以相应会议或邮件为准。[意臣 W5 周报原邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-015bea7b22c48191a074dd596c2d5195_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 本周交付与风险

| 事项 | 周报状态及与现有记录的衔接 |
|---|---|
| **门店专题与 RMIP** | 门店／Dummy Store／调整于 12 月 2 日完成调研活动，RMIP 门店分配于 12 月 4 日完成调研活动，均报 100%。规则、模板和算法分别按 v126／v132 跟进。AP 使用以 v138 收录的 Ivy 12 月 7 日书面要求为准，供应商的两项数据验证仍待开展或回报。 |
| **数据初版与建模** | 数据需求初版于 12 月 4 日报 100%，建模框架及方法汇报于 12 月 2 日报 100%，两项均由 W4 的 50% 推进。初版数据需求会随调研继续迭代。W5 风险表称目前仅部分数据可用，全量仍待提供，建模假设及可行性须继续验证。 |
| **12 月 3 日三方对齐** | 业务流程、跨系统 I/O 与粒度、主数据与定义的研讨已举行，供应商参会任务报完成。逐项结论和接口待办沿用 v130／v134 的会后资料与 v135 的会前跟进。 |
| **蓝图结构与内部分工** | 12 月 4 日开始，实绩及计划均为 10%，意臣标为 On Track。12 月 11 日是蓝图结构和内部模块分工这项工作的计划完成日。完整业务蓝图、首版原型以及正式评审日期仍按 v133 的 WBS 另行跟踪。 |
| **o9 UAT 环境与数据视图** | 实绩及计划均为 50%，意臣标为 At Risk。12 月 2 日已取得 UAT 账号，意臣仍须完成后续配置和处理，数据视图及跨租户共享待核。新红计划安排 12 月 7 日跨租户数据共享 walkthrough。跳板机样本是独立风险，意臣整理所需数据表，新红协调申请，仍待 ICC 提供支持。 |
| **WBS 评审与定稿** | 原周计划至 12 月 2 日、计划完成率 100%，12 月 4 日实绩 50%、At Risk。送审邮件已发，风险表列 ICC 仍有顾虑及等待 Finance 回覆，跟进人为黎新洪、Vivian、Sampson 及韩慧。下周表将目标改列 12 月 7 日，正式回邮和锁版仍待确认。 |
| **历史翻新／特殊事件标签** | 意臣风险表标 Closed，进展写已收到新红提供的数据，2024 年 4 月起翻新记录已更新。同时仍明确 2023 年 3 月起人工工程台账需补。原表所列交易异常筛选 `Q3-1.5IQR` 为拟议写法，阈值定义及财务核验保留此前待确认口径。 |

### 供应商所列后续安排

| 日期 | 计划及依赖 |
|---|---|
| **12 月 7 日** | 准备第二场三方会材料，安排三方系统底层技术对齐及跨租户数据共享说明。WBS 评审定稿列同日目标。 |
| **12 月 8 日** | 参加三方业务专题，讨论版本控制与发布、各环节耗时、整体时间线及并行运行。周报是会前安排，议程和 CTF 需补的业务时点沿 v134／v135。 |
| **12 月 11 日** | SSSG 专题拟在当天举行，周报 CTF 栏列 Ivy、Anita、Rita。12 月 2 日 MPP 原列 12 月 7–11 日任务窗口，实际会期和参会以确认回执为准。同日拟完成蓝图结构及内部模块分工。 |
| **12 月 7–14 日** | 探索 o9 UAT 环境，包括数据导入、集成和模型使用。与账号获取及 WBS 后续正式环境验证分别追踪。 |
| **12 月 4–16 日** | 跳板机数据样本申请及探索，取决于审批耗时，意臣估计实际探索约一周。 |
| **12 月 7 日–2027 年 1 月 5 日** | 持续识别并更新数据需求，周报备注工作将持续至需求和设计确认。该行结束日为周报计划，需求收敛按 WBS 独立记录。 |

前版记录：版本：v138 · 2026-12-07。补入 RMIP 会后纪要及 Ivy 对 AP 的书面要求，记录两项新增数据验证与周月转换行动。

## 12月7日｜RMIP 门店分配纪要复核与 Ivy 对 AP 的书面要求

这是 v132 收录的 12 月 4 日 RMIP 门店分配讨论的书面跟进。韩慧 12 月 5 日 21:23 发英文纪要，其中把会期标为 12 月 2 日 14:00–15:00。原邀请明确为 12 月 4 日 14:00–15:00，中文纪要同为 12 月 4 日，逐字稿记录 13:59–14:47。按 12 月 4 日同一场归档。时间均为北京时间。本次 MSG 为回复链，中文纪要另行提供。配套录音完整解码约 48:08，与逐字稿末尾 48:03 及上次的时长记录相符，未逐句复听。[英文邮件及 Ivy 回覆](https://chatgpt.com/library?file_id=libfile_fde3_f-0b729c746ab08191a8d9fb529978082d_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [意臣中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-0e8d74da13a88191b2aed0fbe3b2b862_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [同场带时间戳逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-55a5760351088191be157381a5f9afd7_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [音频](https://chatgpt.com/library?file_id=libfile_fde3_f-7e05ae92e8288191b1499acd7bce7d4f_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Ivy 12月7日书面确认及两项验证

Ivy 于 09:25 明确，**AP 不作为预测 Qty 的硬上限**。AP 提供门店未来可经营的款式范围和组货变化，具体如何纳入预测及门店分配依赖数据验证。韩慧于 09:48 回复会把两点纳入考虑并用数据验证。两项均待验证，尚无结论、采用规则或完成日期。

| 事项 | Ivy 要求核对的关系 |
|---|---|
| **Signature Collection 新产／增产** | 核对新品或追加生产的 Signature Collection 分到各店的件数，与未来商品举措带来的增量销售有何相关性。记录为待验证的关系，增量归因和自动抬升目标均未确定。 |
| **金价快速大幅涨跌** | 历史上金价短期明显上冲或下跌时，核对 F 类销售 Qty 与 AP 之间的关系，以及考虑该关系能否改善预测准确率。仍待确定样本、涨跌识别口径及评价方法。 |

12月4日逐字稿 14:53–17:38 以计划向更多门店新增翡翠组货说明未来经营范围可与零销售历史不同。意臣早段提出的两轮拆店、按上限削减并转移缺口属于初案。实际 AP 字段、Store×CM 映射、快照、适用阶段及建模方式仍沿 v130／v132 评估。库存水平与周转的不同口头／邮件表述仅保留为会议背景，此处不固化为已验证指标。

### 供应商纪要的执行口径

| 纪要主题 | 与逐字稿核对后的记录 |
|---|---|
| Dummy Store 与新店 | 财务提出每大区一个 Dummy Store，承接拆分产生的整数 Qty 舍入差，正负差额在同一自然月净归零，限 AI 内部且不下发 DSC。跨区 Dummy Region 仅为备选。周月转换有独立的实际日期、日权重及汇总勾稽要求，不能以 Dummy 兜底业务不平。计划开业的实体店进入新店计划，参考类似门店的品类结构和爬坡。18:24–25:48、30:55–35:36。 |
| RGM 回传及 F 类 | 纪要记录线下回传为设计方向。RGM 确认同区同月的门店 RSV 增减，地区×月×货类汇总对回上层目标。随后 AI 重算 Qty／ASP。把最终差额尽量集中在 F 类 Qty 是财务提出的算法候选，回传模板和校验仍待细化。39:48–44:35。 |
| PT 与步骤 8.1 | PT 一、二期提供 MLC 总盘，AI 端由财务填写四大区月度目标并核回总盘，再下拆门店量价。意臣书面记录展示及录入界面的需求，逐字稿为调研后给方案。字段、权限与实现待定。BI 依同口径 Qty、ASP 及可比基数支持 RSV、SSSG，具体计算及落点另随 SSSG 专题。44:52–47:34。 |
| 金价情景与日权重 | Trendline 保留基准、高、低金价输入情景，按当期判断选用。日级分布服务于跨月周转换，按实际落月天数及星期、节假日权重核平，算法与系数待验证。本场未提出日粒度准确率考核。27:03–30:52、31:25–39:35。 |

### 意臣纪要的两项行动

英文本列 Project Team，中文列意臣建模团队。两项行动均未列完成日期。Ivy 12 月 7 日新增的两项验证另按邮件跟进。

| 行动 | 交付与依赖 |
|---|---|
| AP 样表与处理方案 | 取得 AP 样例，核对字段及商品适配范围，补门店分配及预测的处理方案。依赖 AP 数据提供。 |
| 日权重与周月转换 | 验证周拆日、日汇总自然月及跨月周星期分布影响，提出日系数及转换规则。依赖历史日销售及财务日历。 |

前版记录：版本：v137 · 2026-12-06。补核 12 月 3 日三方对齐原表，细化 Planning Tool Phase 2 的 Actual 来源／粒度与 Cost Centre→Funds Centre 映射边界；保留实施落点和维护责任未定状态。

## 12月6日晚间｜Planning Tool Phase 2 台账 v38 增量

[Planning Tool Phase 2 用户需求清单 v38](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal) 在 v37 的 23 项基础上新增 0 项、实质更新 2 项；23 项仍全部未关闭，0 项高优先级未关闭。本轮同时定点核对 [12 月 3 日三方对齐终版](https://chatgpt.com/library?file_id=libfile_fde3_f-ff5dc2e230b08191aaa331a4250b13c0_15583dc88e508191963b6ed2390f4d47&account_id=personal) 中文页签第 9、39、41 行。以下为需求细化，不表示接口、范围、负责人或交付日期已经批准。

- **P2-004｜Actual 系统取数与数据映射。** PT 的财务实际收入（REV）来源明确为 Lucanet，接收粒度为组织架构 Level×货类×月，不到门店；o9 另从 ICS 取得中国门店×中模的历史 REV 参考，不能把 ICS 自动写成 PT 来源。Lucanet 的实际 SG&A、其他收支与税项按 PT 最细 Cost Centre／费用科目×月导入；Lucanet 与 PT 的科目名称、大小写或口径映射放在 PT 外部维护。财务与 ICC 仍须核对 SG&A 明细粒度、命名映射表、组织 Level 差异及 Lucanet／ICS 口径，并在 Phase 2 设计前确认映射落点。
- **P2-009｜Cost Centre→Funds Centre 映射。** SAP S/4 的预算控制只接受 Funds Centre；PT Phase 2 底层按 Cost Centre 编制费用预算。映射同时存在 1:1、多对一，以及香港／大区、ICT、国际部公共池按 Budget Owner 拆分。Issac 确认 Adaptive 支持多对一技术映射，但应由 PT、外部 ETL 还是 SAP 承载，以及维护责任、公共池拆分基准和核平规则仍待确认。Vivian、Vicky Chui、Sean Wong、Issac Lau、Lydia 与 ICC 负责盘点完整映射清单；联系人不等同实施负责人。

原表的英文页签、Glossary 及未列行未做全量逐项复核；v37 延续的 UAT 后段、12 月 4 日 AI 模型会议其余部分、其他截图、流程 PPT 和 12 月 8 日工作簿仍在待处理队列。未读部分不据此推断无新增，也不计为已备份。

前版记录：版本：v136 · 2026-12-06。吸收 Planning Tool Phase 2 需求台账 v37：新增 P2-023，并补正 P2-008／009／017／021；保留候选、待评估及非交付承诺边界。

## 12月6日｜Planning Tool Phase 2 需求台账 v37 增量

[Planning Tool Phase 2 用户需求清单 v37](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal) 当前登记 23 项，全部仍未关闭，0 项高优先级未关闭。本轮只吸收来源明确的新增及修订内容；登记不代表范围、预算、接口实现、负责人或交付日期已经批准。

- **P2-023｜P&L 与库存 COGS 桥接及对账。** 12 月 3 日 UAT 评审中，Ivy 提出二期从 P&L COGS 出发，明确调整项并对账至库存／周转使用的 Product COGS，使相关变化联动；内地与香港采用一致口径和模板。需继续确认桥接调整、来源、期间、货类及联动规则，并核 P2-004 Actual、P2-008 接口和 P2-002 情景重算依赖。提出日期保留为 12 月 3 日，状态为待评估，不写成开发承诺。
- **P2-008｜Planning Tool 与 DSC／o9 集成。** 补入 12 月 3 日终稿路径：AI SF 10.1 向 o9 12.2 发送实体门店周目标；PT 以批准总盘计算月度货类 COGS；o9 回传汇总 OTB 及预计自然月末 Reporting EOH，并排除加盟商自有库存。新的周转目标原则上作用于下一预测周期。接口、字段、版本、频率、对账、跨境传输与调度仍待三方及技术专题确认。
- **P2-009｜批准预算回传 SAP／EAS。** 二期设计前须梳理 Cost Centre 与 SAP Funds Centre 映射及按预算负责人分摊规则；承载系统、维护责任和实施方案未定。Vivian、Vicky Chui、Sean Wong、Issac Lau、Lydia 与 ICC 被列为对齐联系人，不等同实施负责人已确认。
- **P2-017｜AI SF 基线与批准调整回传。** FP&A 在 Power BI 选基线；一期以 Excel 交接，二期计划直连。Gate 1 线下批准后，PT 保留批准总额，只回传“批准目标减所选基线”的差额；如改用新基线 B，须按最新目标 T 重算 T−B，不沿用旧差额。PT 一、二期的调整边界仍为内地总盘，区域月目标在 AI 侧录入并核平后再分配实体门店；版本、重传对账、重新审批及 P2-007 门店 P&L 的关系待定。
- **P2-021｜存量项目折旧／摊销结转。** 一期可手工导入旧项目、标记新旧并计算折旧／摊销；二期可评估以 Actual 作为结转基线及自动连接，但取决于源系统能否提供资产／项目标识、原值、开始日期、累计折旧／摊销、未摊余额和剩余年限。手工能力不能当作自动结转已经完成。

需求表同时保留未完成的来源复核：12 月 3 日 UAT 逐字稿只核到 17:38、12 月 4 日销售预测会议只核 44:52–47:34；截图及若干历史资料仍未读全。未读取部分不据此推断无新增需求，也不计为已备份。

前版记录：版本：v135 · 2026-12-05。补录 Vivian 对 12 月 8 日第二场三方会议的统一版本命名、业务复核时长、月度关账边界及参会确认要求；保留 12 月 3 日未决项与 12 月 8 日议题的区别。

## 12月5日｜Vivian 对 12月8日三方会议的会前要求

Vivian 于 12 月 5 日 10:08（北京时间）回复 Sampson 的 `12/08 Session 2 checking list`。以下均为会前输入及待取得的业务数据点，不表示相关规则、时长、截止日或参会人已经确认。[Vivian 12月5日邮件截图](https://chatgpt.com/library?file_id=libfile_fde3_f-cb11247ff25c8191a3bff2ef0b714382_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- **统一版本命名。** Vivian 认为 Ivy 之前已向意臣分享过与 SBUX 实务相近的版本控制思路，本轮可沿用该方向，但必须把数据进出 Planning Tool 和 DSC 的集成步骤一并纳入。目标是三个系统使用一套统一版本命名或可一致识别的规则，避免混淆和重复。SBUX 仍只作参考案例；最终字段、编号、锁版／解锁、审批、发布及重跑规则须由 CTF 三方在 12 月 8 日确认。
- **向 Anita／Rita 取得业务复核时长。** 对所有涉及其团队复核的节点，确认需要多长时间；同时确认最新月份 RSV Actuals 通常在月初第 1 天还是第 2 天可用。该实际数到位点会限制后续预测、复核及跨系统交接的最早时间，不能先以 D1 或 D2 代入正式时间线。
- **向 Aaron 取得 Rolling Forecast 的最迟完成边界。** 请确认 FP&A 通常最迟需在何日（可用自然日表述）完成流程并与 Karen 复核；Topline 以及最终 P&L、Inventory、B/S、Cash Flow 分开确认。该信息用于反推各节点可用时长及端到端边界，不等同现有排期已承诺。
- **确认关键业务参会。** 核实 Ivy 与 Anita 是否参加 12 月 8 日讨论。邮件提出的是确认问题，未提供两人已接受会邀或实际出席的回执。

另据 Vivian 同日上午对 12 月 3 日会议纪要的简短意见，原 `Next Steps` 建议改名为 `Outstanding Items from Dec 3 Meeting`，避免读者误以为全部项目只属于 12 月 8 日讨论；12 月 8 日讨论本身仍是这些未决项的下一步。后续邮件、纪要和清单应区分“12 月 3 日遗留事项”与“12 月 8 日会议议题／行动”，不改变原事项含义或完成状态。[Vivian 纪要用词意见](https://chatgpt.com/library?file_id=libfile_fde3_f-9ca466cbf20c8191a0837208cc99f680_15583dc88e508191963b6ed2390f4d47&account_id=personal)

Sampson 下一步是分别向 Anita／Rita、Aaron 核实上述数据点，并确认 Ivy／Anita 参会；本轮仅见要求与拟询问内容，未见对方答复或发送回执，因此均保持待办状态。

前版记录：版本：v134 · 2026-12-04。核对12月3日三方对齐终版和目标态流程图，记录12月8日版本控制、逐节点耗时与过渡方案的会前安排。

## 12月4日｜12月3日三方对齐基准与12月8日版本控制、环节耗时议程

12月3日清单记录已讨论过的流程与数据粒度，流程图补充系统间走向。12月8日清单提供下一场会议的议程、候选规则、逐节点衔接和参考估时。

### 12月3日｜流程与粒度对齐基准

- 以 [12月3日终版清单 Final(3)](https://chatgpt.com/library?file_id=libfile_fde3_f-ff5dc2e230b08191aaa331a4250b13c0_15583dc88e508191963b6ed2390f4d47&account_id=personal) 及 [目标态数据流程图 Final(2)](https://chatgpt.com/library?file_id=libfile_fde3_f-f5da8c2470b88191be480f4edd7345ec_15583dc88e508191963b6ed2390f4d47&account_id=personal) 为本次参考。两份 Excel 的中英文流程页在 A–X 列除页首标题与 0.0 开场说明外，业务单元格值一致。02 中文与 03 英文页签，L–N 对应意臣、Novus、o9 的问题及回复，O 记录流程结论。P–R 记录三方粒度与规格，W 记录状态，X 记录结论及后续行动。K 列 33 项流程方向全部确认，W 列 14 项定稿、17 项会后补齐、2 项属 PT 内部步骤（2.2、6.3）。术语以12月3日 04 页签为完整参考，12月8日版保留双语定义与货类编码，省略了 F 列的对齐要点。
- **对外沿用 AI SF 10.1（下发实体门店周目标）→ DSC o9 12.2（制定执行计划并测算买货预算）。** AI SF 将定稿目标按门店×周×货类发往 DSC o9 和 Power BI，按月度调整节奏发布，按周粒度交接。Dummy Store 只用于 AI 侧取整核平。o9 结合自身按门店×中模的滚动 26 周需求计划及组货计划（AP）测算，AI 门店目标供参照。o9 执行粒度为价带×中模×系列×周。清单与图上仍用 10.2 标注同一交接的接收核对，包括租户、共用驱动因素、AP 使用。该编号用于原表定位，对外按 10.1→12.2 写。
- **财务与库存交接。** Gate 1 后 PT 向 AI SF 回传批准目标减所选基线的差额。一、二期 PT 的 10.3 直接基于 6.3 已批总盘计算月度货类销售成本，经 11.1 供 o9 商品团队核对。图下方 P1/P2 的简写描述 AI SF 回传 PT 的路径调整，10.3 内部计算以详细节点为准。o9 经 13.1 向 PT 回传汇总买货预算（OTB）及财务报表口径的预计自然月末库存（Reporting EOH，按货权剔除加盟商自有存货），周度中模明细留在 DSC。Gate 2 的周转／库存目标经 15.1、15.2 供下一预测周期使用，当期 OTB 按已批版本执行。

### 12月8日｜下一场三方工作坊计划

本次上传的 [12月8日三方对齐清单](https://chatgpt.com/library?file_id=libfile_fde3_f-97313a1454ec8191884a2c2835f1808e_15583dc88e508191963b6ed2390f4d47&account_id=personal) 的 01 总览列示12月8日（周二）14:00–18:00，15楼传喜会议室 + Teams。14:00–16:00 为 Session 3 版本控制与发布，16:00–17:45 为 Session 4 环节耗时、整体排期及过渡方案，17:45–18:00 汇总待办、明确技术专题会衔接及书面确认安排。项目沟通可称12月8日为第二场三方会议，清单按 Session 3／4 定位。节点行 A 列的旧时段仍用于回查12月3日基准，12月8日安排以 01 总览为准。

- **清单用法。** 02 中文／03 英文页签，Session 3 的 Y–AF 中 Y–AA 为三家版本控制参与矩阵，AB 为核对状态，AC–AE 为候选规则／待讨论点，AF 为现场结论。Session 4 的 AG–AO 中 AG–AI 为三家耗时参与矩阵，AJ 为核对状态，AK–AM 为对应三家上下游衔接与估时信息，AN 为节点参考总耗时，AO 为现场结论。AB、AJ 在两种语言均为 33 项待确认，AF、AO 各节点结论均为空，第 42 行为汇总。A–X 的12月3日已有结论与 Y–AO 的待确认状态分别引用。
- **版本控制的讨论方法。** 按对应数据流逐节点确认三家是否需要版本控制。涉及的节点一起核对统一命名或可映射标识、接收系统如何识别、审批人、锁版／解锁与发布顺序、重跑和补发的处理。预计产出统一命名规则和版本流转说明，避免重复导入、差额累加及跨轮错配。优先核对 AI SF 基线、PT 批准版及差额、门店周目标发布批次、o9 OTB 与 Reporting EOH 正式回传、下周期库存目标。
- **版本候选口径，待三方确认。** 步骤 3 区分常规重跑（如 V0a／V0b）、金价 What-if 与每周 13 周滚动预测，步骤 4 每轮由 FP&A 在 Power BI 选唯一基线。5.1／5.2 候选字段为计划周期、基线版本号、实际数截止月，PT 校验同轮唯一生效。6.1–6.3 追溯草稿、审阅、Gate 1 批准版与解锁权限，7 随差额同时回传 PT 批准版号及原 AI 基线版本号。若原基线 A 重跑为 B、批准总额 T 不变，则按 Δ＝T−B 重新计算差额。8.1 绑定冻结门店清单、批准总盘和大区月目标，历史 AP 快照作为待验证输入，月度总额仍按已批范围核平。10.1 拟附门店快照及发布批次号，修订、新批次、通知、接收端保留旧版及无调整期沿用规则待议。11.1 拟核对 COGS 与门店周目标对应同一轮批准版。12.2／13.1 拟区分 o9 草稿与正式审批版，并标注 OTB 所属周期、成本价或牌面价口径，尤其核对 8+4 OTB 如进入 9+3 财报如何注明。14–15.2 拟标注 Gate 2 正式版及下一生效周期，16.2 拟锁定 Gate 3 三表正式版。预算区分 1 月初版和 4 月重检版（True-up），跨系统正式版绑定待确认。
- **耗时的讨论方法。** 按12月3日任波提出的要求，由孙方雨先介绍 DSC 当前关键节点用时和时间要求，三家随后按 33 个节点补充预计耗时并核对上下游交接与提交截点。对照各系统当前实际耗时、FP&A 预算／预测提交时点和管理层预期，再判断能否满足要求、哪里需要调整。区分系统运行、人员复核、交接等待及可并行步骤。工作簿列出 Gate 1 后 PT 的 10.3 COGS 可与 7–9.2 的门店目标分配链并行，端到端时间以依赖和需要等待的路径计算。
- **会前参考值。** 步骤 3 的 AI 多情景预测拟 0.5–1 个工作日，表引单一版本合同参考值 ≤3.5 小时，实际适用条件以合同为准。6.1 财务调整拟 2 个工作日，9.1 大区复核拟限 1 个工作日，12.2 OTB／期末库存拟 2 个工作日（待 DSC 确认），13.3 财务三表更新拟 2–3 个工作日。现状中的 o9 每日 T+1 自动同步和新流程参考耗时分别使用。承诺的时效、开始与结束口径及各方责任待现场核对。
- **会议产出及后续衔接。** 预期形成版本流转说明、逐节点耗时表和整合时间线，并讨论 AI SF 若先于 PT 二期上线的过渡方案。跨境传输、调度、租户等技术细节沿用黎新洪牵头的技术专题，12月8日总结时衔接。会后确认以各节点结论与书面回执为准。

前版记录：版本：v133 · 2026-12-04。补入一期 UAT 会上签署和书面跟进状态、AI SF 最新 WBS，以及三方会后邮件的门店目标路径。

## 12月4日｜Planning Tool 一期 UAT 的签署与后续

12月4日上午，业务用户在会上确认复测结果，Ivy 代表 FP&A 口头同意一期 UAT 签署。ICC 指出 SSO 仍在跟进，当场未将其列为签署阻碍。Sampson／Vivian 后续发送纪要，并请 Ivy（FP&A）及 Lydia（ICC）书面回复。当前证据止于会议表态与书面请求；书面回执日期、SSO 完成日期、生产上线决定分别跟踪。

更新后的签署材料与问题表可逐项对回。含 CAPEX 的 7 个工作簿共登记 44 项，41 项状态为 Fixed，3 项列为二期需求，0 项开放。41 项中包含重复项及经复核接受现有设计的事项。六个核心工作簿的子集为 32 项关闭、1 项二期需求。此前不同日期的汇总保留其原范围。中央仓周转口径、期初现金余额及香港与中国内地贷款分开展示已有业务复核记录。发正式请求时，列明需要两位代表确认的范围即可。

依据为 12 月 4 日《UAT 测试问题修复确认与签署会议》05:07–05:40、《UAT Issue Summary.xlsx》的 Issue Log (All)，以及《CTF_Planning_Tool_UAT_SignOff_Deck_1203 updated.pptx》。

## 12月4日｜AI SF 送审计划与三方数据流补正

- **意臣已将周会对齐的计划发出，请 CTF 回邮确认。** 来件说明，确认后锁定计划列，实际开始、实际完成及备注继续可填。计划列示 2027 年 1 月 5 日需求收敛，1 月 7 日前继续验证建模假设，1 月 11 日提交第一版业务蓝图及原型，2 月 19 日确认蓝图，2 月 26 日确认设计。Finance 与 ICC 需分别确认可签范围及 Ivy 审阅窗口，回邮和正式基线状态待核。
- **试运行、陪跑和终验需逐段核对。** 新版 WBS 列 9 月 17 日首批生产部署，9 月 20 日开始首批并行核对，11 月 19 日确认稳定，12 月 8 日终验。从 9 月 17 日到 11 月 19 日相隔 63 个自然日。合同签署后 140 个工作日的试运行部署期限，须按实际签署日和工作日历核算；试运行验收、准确率证据及随后三个月陪跑的起算点仍待双方明确。
- **三方会后对外沟通采用 AI SF 10.1 → DSC／o9 12.2。** AI SF 在 10.1 发送实体门店周目标；o9 在 12.2 将其与门店×中模的滚动 26 周需求计划、组货计划（AP）结合，编制执行计划并测算 OTB。邮件正文直接描述这段交接。历史工作簿另标 10.2 的核对事项，保留在原版记录，不能据此在邮件数据流中另加一个已签核的接口。

依据为意臣《CTF AI Sales Forecast | Project Plan Confirmation》回邮线程、随附中英文 WBS、12 月 4 日 WBS 复核，以及《CTF_Session1_会后邮件_CN_EN_20261203》修订稿。

前版记录：版本：v132 · 2026-12-04。吸收 AI SF 门店分配研讨，明确 AP 与数量约束、RGM 复核、Dummy Store、新店计划及跨月周取整的业务口径。

## 12月4日｜AI Sales Forecast 模型方案讨论：RMIP、AP 与门店目标

会议时间 13:59–14:47（北京时间）。以[同场带时间戳逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-096bb0c2f9dc8191b302d6d16bee91b8_15583dc88e508191963b6ed2390f4d47&account_id=personal)为业务依据，并核对[同场录音](https://chatgpt.com/library?file_id=libfile_fde3_f-4e97b9d1d51c8191ab1bd8db7b6adb6e_15583dc88e508191963b6ed2390f4d47&account_id=personal)。录音可解码，时长 48:08，逐字稿末尾为 48:03。本次未逐句复听。逐字稿中 RIMP、ISV、RSB 等明显误转在语境明确处统一为 RMIP、RSV。与 v126 的12月2日纪要和 v130 的三方会后对齐表衔接，以下记录本场确认的业务口径及设计待项。

### RMIP 分配及回对

| 议题／录音位置 | 本场业务口径与待验证设计 |
|---|---|
| **AP 如何影响分配** 03:19–17:38 | 意臣初案先按 Topline 拆店，再接 AP 做第二次分配，假设 AP 有店×货类×周的可供件数上限，把受限门店的 RSV 差额按先前占比转至未触顶门店。在 14:53–17:14，CTF 澄清 **AP 提供未来可经营的款式／组货与品类结构信息，AP 本身不含库存件数**。例如计划新增翡翠的门店，即使历史翡翠销售为零，也要评估其正向分配权重。意臣认可据业务小类结构重做考虑，待 o9／DSC 提供 AP 样例后验证 Store×CM 映射、数据量、版本和进入模型的位置。基于其他数据估算销售区间，以及新开／转型门店或小货类的供给例外，分别留作待验证问题。此次没有采纳硬限量和差额重分配方案。 |
| **步骤 8.1 与 PT 总盘** 44:52–47:34 | PT 一、二期内地接口仍按 MLC 汇总层衔接，结合 v130 维持货类×自然月口径。财务在 AI 侧拆录各大区月目标，合计对回 PT 批准总盘，再按大区目标拆店。以总盘 500 万拆为 120／180／100／100 万作说明。会上提出在 AI／o9 配录入应用，意臣答复调研，应用或模板、字段、权限及回对校验仍待设计。总盘批准及选版规则沿用三方会后口径。 |
| **RGM 复核与回传** 39:48–44:35 | 财务要求保留区域确认与调整入口，讨论口径是向 RGM 提供门店×月 RSV 表，RGM 在同区同月内做逐店增减并互抵，不跨月挪目标。地区×月×货类汇总须对回上层目标。逐字稿提到线下回传，文件与校验规则待确认。AI 收到确认的门店 RSV 后，以该目标重算 Qty／ASP，再做周分配与取整对账，沿用 RGM 复核后 HQ Finance 核对的业务流程。**把最终对平差额优先放入 F 类 Qty** 是财务提出的算法简化建议，适用场景、整件集、类别总数和合理 ASP 能否同时守恒待样例验证。RGM 反馈的是门店 RSV，F 类建议属于 AI 后处理。 |
| **门店输出与 BI** 46:21–47:34 | 门店层需要 RSV、Qty、ASP 互相勾稽，RSV＝Qty×ASP。BI 需能用当年预算及可比上年基数呈现 RSV／Qty／ASP 的同店变化。沿用跨层先汇总 RSV 和 Qty 再重算 ASP；SSSG 可比口径、数据字段和计算落点按 SSSG 专题另定。 |

### Dummy Store、新店与跨月周

- **每大区一个 Dummy Store。** 18:24–20:30，财务明确提出每个大区配置一个以对平区域数据。这比 v126 中作为过往案例的说法更明确，记录为本场财务要求、待蓝图落实。仅在确有跨区余差时评估 Dummy Region，仍按月净额为零。取整守恒示例为 10 件分三店可落 4／3／3，具体余数归属算法未定。
- **只在 AI 内承接舍入余差。** 30:55–35:36，实店周目标及 ASP 保持合理。Dummy 可暂存各周件数余差，例如 +1／−2／+1／0，同月含月初月末短段核回零。沿用无 Actual、Forecast 或 Trendline、不计实体店数、不下发 DSC 的边界。折扣金额也可能需要调平是会中探讨，尚待验证。
- **未开店录入新店计划。** 20:30–25:48，已知要开、具体日期、城市或店型仍可变的记录，进入开关店计划。预计同类、同城门店的品类结构和新店爬坡可作参照。例中拟开店从北京变杭州，应改按杭州类似店重新估计，沿用原计划编号或更换编号及更新生效规则由主数据设计确认。
- **自然月按日衔接周。** 31:25–39:35，月初／月末跨月周需依据实际落在该月的日期，加权考虑星期几、周末和节假日，以免日历切点造成月度波动。可参考 Frank 的星期及节假日权重，仍需在蓝图验证周→日→自然月汇总及月目标→日→周拆分的勾稽。本场未要求评估日粒度准确率。PT 自然月与 o9 零售周的系统边界沿用三方会后口径。

### 金价情景与后续验证

27:03–30:52，财务说明基准金价情景通常用作参照，同时保留高、低两种金价假设以观察影响，实际采用哪条线视当期情况确定。情景命名按金价输入高／基准／低表达，销售结果随模型变化。意臣提出日后可通过 What-if 按新金价重跑，具体时点、授权和版本衔接仍待对齐。

意臣据本场输入继续细化 AP 对品类分配的用法、步骤 8.1 录入及 RGM 回传、店周量价与 Dummy 勾稽、跨月周日权重。关键分配验证样例包括无历史销售但次年新增品类、新店换城、月末周跨月以及 RGM 同区同月调店。本场未设这些事项的完成日期。

前版记录：版本：v131 · 2026-12-04。补录 Planning Tool 一期 Dry Run 时段与上传分工、部署前实体层级更名，以及 CAPEX 门店和项目主数据的准备工作。

## 12月4日｜Planning Tool 一期 Dry Run、实体层级与主数据

依据 [Vivian 12月2日排期邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-c0c4ee11ea308191874be207cc9e6b02_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[12月4日 10:29 实体层级与主数据逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-9ffee8456e848191994e70d0c6824708_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[同日 11:30 Dry Run 与上传分工逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-4c8f104027b0819181f73061fc1b165c_15583dc88e508191963b6ed2390f4d47&account_id=personal)。日期和时段均为香港／北京时间。人员中文名按排期邮件核对，如程丹（Cheng Dan）、金欣（Jin Xin）、梁永健（Arthur）。

### 演练时间、用数及上线判断

| 日期 | 安排及状态 |
|---|---|
| 12月3–4日 | 原排期为处理余项并正式签署一期 UAT。12月4日上午会议表示可发起签收并请 Workday 准备部署。三份材料没有附上正式签署回执。 |
| 12月7–16日 | Workday 计划部署。ICC 配合设置公司单点登录（SSO），用户收到开通通知后，须在21日前用 CTF 账号试登录。 |
| 12月17–18日 | 原邮件为沟通和培训窗口。12月4日进一步明确18日安排终端用户培训。财务介绍一期／二期及上传层级，Dennis／Novus 讲解系统操作、导入、报表与 Dashboard 的下载、下钻及显示选项，拟分 P&L 和 CAPEX 讲解提交内容。仅有查看权限的用户可参加通用场。出席有冲突者另行协调或看录音。 |
| **12月21日下午、22日上午、29日下午** | 已与 Novus 对齐的线上支持时段。22日下午香港提早下班。用户各自实际操作，遇问题在群内求助；可提前下载模板、关联底稿，21日上午也可先开始。建议当天记录问题、截图、用时并反馈。另有一位参会者说明21日无法参加、22日可以，尚需核实对应人员并协调其任务。 |
| 12月30–31日／1月4日前 | 30日视问题安排处理，争取31日决定是否上线；12月2日邮件要求在 **2027年1月4日前**由 FP&A 据演练结果和性能作出决定。关键问题未解决可暂缓。若决定上线，FY28 预算由 Planning Tool 正式提交，集团 FP&A 将不再接收邮件 Excel 作为正式提交件。 |

**演练用数与对账。** FY26 数据已载入。12月演练用真实 FY27 Prelim 9+3（邮件也列 8+4 为备选，会上内地按当时可得的 8+4 讨论），为1月 FY28 预算提供比较基线。用户从线下 Excel 底稿出发，验证门店数、Topline、费用、P&L、库存、资产负债表和现金流量表的上传、合并与输出，按同版数字核回 Excel。内地本次可按实际报集团的 Retail Only、Retail Back Office 等层级上传，无须为演练另拆东南西北区。年度预算的详细颗粒度和1月取得12月实际后的正式 9+3 按各自流程执行。

### 候选分工与内地上传顺序

| 模块 | 12月2日邮件候选分工与12月4日会议补充 |
|---|---|
| Topline、市场 P&L 及费用 | 21日市场先行。邮件列内地 Topline 为 Rita、P&L 为金欣，内地各页签分工见下段。HKM Topline 为 Zoe 与 Ben，P&L 为 Ben。ID 由 Sampson 带 Winnie 上传 Topline 和 P&L。Aaron 代 Yetta 于21日处理 A&P／Professional Fee，22日及29日做 Topline 合并，P&L 合并建议22日开始、29日完成。SCM 的 Jewellery Trading 即使只有一行亦须纳入 Topline，另向梁永健补讲背景与安排。 |
| 库存、OTB、BS／CF | 21日或22日由 Zoe（HKM）、沈娜（内地）上传市场库存，OTB 候选为陆卓君或黄元峰；29日 Vicky 做集团库存，Jay 做资产负债表及现金流量表。 |
| CAPEX | 候选为伍琦、唐金科、胡靖若，计划21日开始、29日完成。 |

**内地 P&L 与库存使用不同成本口径（11:30场 15:37–28:01、36:03）。** Rita／Anita 团队的 NGP 反映货品毛利。程丹／金欣团队补入消费税及附加等非货品成本后，才得到报集团 P&L 的完整毛利。同一层级、货类、科目等维度落到同一数据点时，后一次上传默认覆盖前值。会上倾向沿用现有线下交接，由 Rita 提供 Topline 底稿，程丹／金欣团队补齐后统一上传 P&L 相关 RSV 至 NOP，Rita 自行上传新店、门店形象、Signature Collection 等补充页。另向内地库存同事提供 Product COGS，在库存模块用于周转。Rita 表示当前 P&L 无须另列纯货品毛利。内地负责人当时未在会，金欣此前主要测试 COGS 以下部分；须在演练前按 Topline 各页签书面明确谁上传，并在培训中补足前段操作。用虚拟层级分开存数是会上举例，未定为执行方案。

### 部署前已更改的层级显示名称

| 原显示 | 会中确认的新显示 |
|---|---|
| CN、HKMO | CN Entity、HKMO Entity |
| CN Elim、HKMO Elim | CN Entity Elim、HKMO Entity Elim |
| Group Elim 下的 Elim … 子项 | 增加 Group 前缀，如 Group Elim CN |

Dennis 在会议所用环境更改名称，其他参会者当场看到更新（10:29场 22:56–27:06）。CN Market／HKM Market 继续用于市场层，Entity 用于对外披露层，集团抵销与实体抵销分别标识。Retail／Back Office／East 等同名节点沿用现有名称，培训中建议沿组织树看父节点选取，并拟按现行 P&L Excel 页签说明上传位置，特别讲清 HOF、HJ、SCM 等容易混淆的项目。会后需通知 Frank 检查 CFO Scorecard 的取数映射，生产环境部署及报表刷新结果另待核实。

### Sampson 的主数据跟进

| 事项 | 现在的缺口与下一步 |
|---|---|
| CAPEX 门店清单 | 测试时使用的 CAPEX 底稿只覆盖有开店或装修事项的部分门店，测试中出现下拉列表找不到门店的情况。Sampson 向蔡坤取得覆盖内地、香港、国际及电商的**分店号＋店名**清单，先查 ICS、iStore、Power BI 等可用来源。以唯一分店号匹配，EAS／SAP S/4 成本中心编码需另核。拟在12月下旬演练期间用最新清单与已载入数据比对，把缺项交 Novus 补录。 |
| FY28 CAPEX 项目清单 | 测试底稿中无 Project Code 或标为 NA 的项目先跳过。Sampson 与伍琦团队在 CAPEX 培训分场确认 FY28 项目初稿时间，协调 Novus 按 **Project Code＋Project Name** 提前分批载入、随后补增。仅按名称自动建档会因空格、全半角或拼写差异产生重复。会上举的完成比例不构成预载门槛，未来对接其他主数据源仍是设想。 |

前版记录：版本：v130 · 2026-12-04。吸收12月3日三方会后终版对齐表，更新33个节点的中英确认状态、路由、粒度、开放项与责任，保留表内未定案及口径差异。

## 12月4日｜12月3日三方会后终版对齐表：中英状态同步与当前设计口径

来源：[CTF_1203_Three_Vendor_Alignment_20261203_Final.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-5a96248a8cc48191b34114f594d34eec_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本轮读取全部四个页签（总览、中英文流程／粒度清单、55项通用术语），交叉核对双方语言及此前会议记录。作为**当前会后工作簿基准**使用；文件名 Final、表内勾选及汇总结论不单独证明三方已出具独立书面签收或接口已经实施。原文件未修改，本轮只更新共享工作记忆。

### 当前确认状态取代旧表快照

| 核对层次 | 本版实际内容 | 解释 |
|---|---|---|
| 业务节点数 | 中、英文均33项，排除0.0、包括Budget；原6.4已删除。 | 旧版34项及中文32/34、英文全Pending仅保留为历史快照。 |
| Session 1流程方向 | 两个页签K列均33/33已确认／Aligned。 | 9.2拆周及Budget的流程方向也已确认，详细规则仍待补齐。 |
| Session 2整行状态 | 两个页签W列均14项已定稿、17项会后补齐、2项内部步骤不适用（2.2、6.3）。 | 不能写成33个接口全部定稿或所有开放项关闭。 |
| 各方确认 | S列CTF：15确认、16跟进、2不涉及；T列意臣：12确认、4跟进、17不涉及；U列Novus：15确认、7跟进、11不涉及；V列o9：11确认、5跟进、17不涉及。 | 中英文逐项对应；这些是本工作簿记录的状态，保留角色及适用范围。 |
| 表格结构 | A–O为流程、参与矩阵、原问题与12/03回复、S1结论；P–R为三家规格；S–V为各方确认；W为整行状态；X为S2结论／行动。 | O、X均已填结论，不再沿用旧表Y／Z列或“结论栏为空”的描述。 |

14项已定稿节点为1.3、4、6.1、6.2、8.2、9.1、10.1、10.3、12.1、12.2、13.2、13.3、14、16.2；17项会后补齐节点为1.1、1.2、2.1、3、5.1、5.2、7、8.1、9.2、10.2、11.1、11.2、13.1、15.1、15.2、16.1、Budget。总览14:00–16:00／16:00–18:00及30分钟slot仍为议程组织框架，不反推为实际发言起止；12月8日下一场专题与12月3日下午Session 2分别识别。

### 三系统业务口径与路由

1. **共同底数与输入（1.1–2.2）。** 工作簿记录iStore／数据湖在营门店经HIP按T+1同步至o9底层；前瞻开关店、翻新采用全市场单表增量上传，内地门店管理科徐勤、港澳海外BD提供，集团FP&A统一月度金价（期初、期中、期末、均价）。保留大区、城市、店铺形象、Luxury／Main／Fashion业态、Branch Code／ref_branch_code及Bay ID，翻新保留原行号。PT只取月度门店数量变动，不存门店清单。共享底数覆盖全市场，不扩大AI SF当前中国内地线下（含钟表、不含电商）的预测范围。关店／翻新目标为零须按停业生效期间理解，不能扩为全年无条件归零。o9实际RSV按门店×CM×天接入；AI申请牌仔级输入仍须论证，预测输出仍为门店×周×货类。PT实际REV、库存／金贷及费用税项源自Lucanet，o9历史REV参考源自ICS；PT实际RSV来源与Lucanet／ICS口径对账仍未关闭。
2. **选版、财务调整和Delta（3–7）。** AI SF生成无库存约束的情景，FP&A经Power BI选定唯一基线。AI将周数据拆日、再汇总自然月，向PT提供MLC总盘×货类×月及RSV、QTY、ASP、Discount dollar预留和同店本年／去年汇总基数；SSSG聚合在AI还是PBI仍待定。PT一、二期中国内地为总盘，不编制内地大区／门店P&L；另含港澳、国际及其组织实体范围。PBI用于看数，此次Gate 1由管理层线下审批，不能泛化为PT所有业务均无审批控制。PT保留全额，计算批准目标减所选基线的Delta回AI，版本标签及字段结构待12月8日。总目标T不变而分配基线因重大变动从A重算为B时，应重算Δ=T−B，保留旧版本追溯，不重复叠加旧差额。
3. **内地门店目标归属AI（8.1–10.2）。** FP&A在AI录入大区月目标、合计核回PT批准总盘；意臣拆门店×月×货类，RGM按月复核、HQ Finance微调，月总额不变且不另加审批关口。月→日（周末／节假日权重）→周算法及跨月周仍待细化。Dummy只留AI处理整数Qty舍入差，月净额归零、不计实体门店数、不向DSC下发。**原6.4 PT直发o9的月度路径已移除，正式门店周目标按AI 10.1→10.2→o9 12.2交接。** 10.1同时发PBI。o9用AI目标作达成对照及AP参考，以自身门店×中模26周需求预测服务配补货、排产及买货；不以DP替代AI内地12个月门店目标。目标按月调整节奏发布与数据按周粒度交接应分开。
4. **10.3保留为PT内部COGS计算，不再是AI回传（10.3–11.2）。** 一、二期取消10.1→10.3回传接口；PT直接用6.3批准总盘测算货类×月COGS并经11.1供o9商品部参考。未来若启用大区／门店P&L再评估，不代表Phase 3范围及排期已批准。实际数增量、预测按完整Horizon全量刷新；这与步骤7业务Delta是不同接口规则。PT无Collection系列维度，11.2系列拆分由商品部主导，参考数据源待ICC／o9核定，不把PT写成系列RSV计算方。
5. **AP仍为待验证输入。** AP最细为实体门店×中模，表内明确不含Product Line层。当前方案暂放8.1，优先评估已有／上月快照以减少等待；意臣尚未确认算法能直接采用。样例、映射、数据量、步骤3或8.1、软参考或硬约束、当期或上一版均需评估；“上月／0等待”不能写成已验证SLA或最终快照规则。
6. **库存回传与下一周期（12.1–16.2）。** ICS→数据湖／HIP→o9接期初库存和成本；12.2最细执行粒度更正为价带×中模×系列×周，不能继续写SKU。周度中模明细留DSC，只向PT回传汇总OTB及自然月末Reporting EOH，按货类／市场×月衔接三表、现金流、金贷和拨备。Reporting库存按货权排除加盟商自有存货，不等于一概扣除为加盟备货的CTF存货。共享日权重推算进出并桥接自然月末库存是Harry提出、待技术细化验证的方法。Gate 2在PT审阅财务举措及下周期库存／周转目标，15.1准备导出、15.2交o9供下一预测周期使用；本轮已批OTB不回改。DII、库存目标金额、WOC／MOC最终字段与转换仍待定，不能机械把DII除以7即视作WOC。
7. **预算发布及映射职责。** 门店RSV目标由AI发PBI；PT费用预算按Cost Centre，SAP S/4控费按Funds Centre。一对一、多对一及按Budget Owner拆分须分别盘点，Cost→Funds映射在哪端实现／维护仍未定。组织Level及Lucanet费用科目映射当前表明确放PT外部维护；不要将其与Cost→Funds的未决落点混为一事。PT非ETL／主数据维护中心，单表50万行限制为会上所述导入场景，数百行MLC汇总与公司数据库规范仍须各自核查。

### 后续行动及责任（02／03页签X列）

| 节点／位置 | 责任及应补内容 | 时间／状态 |
|---|---|---|
| 1.1，X6 | 财务／ICC制定全市场统一上传模板；核PT门店数来源为AI汇总还是PBI。 | 会后补齐，未给具体截止日。 |
| 1.2／3，X7／X11 | 钱家晨／意臣向孙方雨论证牌仔粒度必要性，给黎新洪额外表／字段及业务用途。 | 提需求不等于获准全部字段或已建接口。 |
| 2.1，X9 | ICC组织比对PT管理报表Level与o9组织架构，核Lucanet与ICS实际REV口径。 | 待对账。 |
| 3／9.2，X11／X23 | Sampson与Anita核Week 1；意臣在蓝图细化日权重、跨月周及总量回对。 | Week 1候选为周一至周日、含4月1日整周；2026/03/30–04/05为FY27例子，待财务复核。 |
| 5.1，X13 | 黎新洪牵头新加坡PT↔国内o9跨境技术专题及外部Level映射；意臣／ICC定SSSG聚合落点。 | API／SFTP／连接器、调度及网关仍待定。 |
| 5.2，X14 | 孙方雨／ICC核Workday表结构与公司规范适配性。 | 会后跟进，行数可装载不等于架构通过。 |
| 7／13.1，X19／X33及版本问题回复 | 三方对齐版本命名、标签、release、运行lead time与FP&A提交节奏；孙方雨提供DSC既有时效要求。 | 12月8日为讨论安排，不是所有事项完成期限。 |
| 8.1，X20 | o9（表内记张颖）提供Store×CM历史AP样例，意臣评估数据量／映射／使用位置及约束方式。 | 未定案签认；不据匿名转写另定姓名。 |
| 10.2，X26 | Harry（表内对应杨海愿）提供C-06租户新方案，黎新洪技术会确认；意臣与o9交换共用／独立Driver清单；o9核AI目标在AP中的具体用途。 | 同租户初案未等于最终批准；金价等公共因子需统一，模型与专属Drivers不强制相同。 |
| 11.1，X28 | Novus供COGS导出样例；财务／DSC核库存商品COGS与含税调节P&L COGS的边界。 | 字段及跨境实现待补。 |
| 11.2，X29 | ICC／o9明确系列参考数来自数据湖、ICS历史数据还是内部拆解。 | 来源待定，仍为参考。 |
| 13.1，X33 | Harry与意臣对齐共享日权重及月末库存桥接口。 | 候选方法须细化验证，非已上线。 |
| 15.1／15.2，X37／X38 | Novus提供导出样例；DSC核传DII还是目标期末库存额、内部WOC／MOC换算展示；跨境实现归黎新洪。 | 下一周期用途已对齐，指标和换算仍待定。 |
| 16.1，X39 | 财务／ICC核Lucanet与PT费用科目粒度、命名及外部映射落点。 | 表内要求PT二期设计前拍板。 |
| Budget，X41 | 表内列Vivian、Vicky Chui（秋萍）、Sean Wong（黃育成）、Issac Lau、Lydia及ICC盘点CC／FC映射和Budget Owner拆分。 | PT二期设计前定落点；未给具体日期，映射能力可行不等于维护责任已定。 |

Sampson继续整理流程／双语清单与术语供三方复核，Vivian协调；技术连接、部署和租户专题由ICC黎新洪另组，不自动扩为12月8日财务会议须逐项完成的内容。

### 术语及产品字典补充

本版术语表共55项，新增／细化RSP、Discount、牌仔、CM、组织与主数据字段、产品主组及接口边界。采用RSV、QTY可加总，汇总ASP以总RSV÷总QTY重算（QTY为零时另定处理），不能简单平均ASP；Discount dollar须明确单位／金额或比率格式；SSSG保留本年／去年可比基数、TF剔除规则及关店后同期剔除，聚合实现仍待定。AI Drivers与PT调整动因分开，What-if不等于财务改目标；Dummy不等于统计聚类虚拟店，也不同于实体Pop-up和财务Adjustment Store。

术语表引用product_nature2于2026-10-01的12,369行×55列快照，称material_nature_group为26项主组、stock_type为568项且非唯一映射键；这些行数与穿透明细是**本次附件所载字典分析**，本轮未另重算原字典。后续接口不得以stock_type首字母硬推货类。尤其A主组为钻石，不是报表Gem-set父层；K为玉、E才是K-gold；stock_type W可能为玉，不等于手表简称W；M／M2才是主组手表／配件；stock_type P也不等于主组P。NR家品独立于B／P，F／IF／TF保持独立主组，F99金箱需隔离；HTY和田玉不是该表所述原始主组编码，单列须派生属性。MX与Business_Type_1存在跨组映射，Group_Report_Type的“定价首饰”不能等同R。其余PA／H／OX／OZ／Z／ZX／ZZ／0及非一般货类须依用途清洗。产品线、报表分类及主组等字段的真实映射须以主数据核实，不把术语表的示意链当成所有字段唯一的一对多层级。高珠100K仍需明确RSP或ASP、币种及边界。

### 吸收时保留的表内差异与证据限制

- **时间等式需修正。** 02／03!P11、X11及04!F15写“90天=13周=3个月”，不是精确等式：13周为91天，三自然月天数随月份变化。记忆只采用“同一明确日期区间的日／周／月汇总守恒”，按真实切点对账；不能据该简写固定日历转换。
- **窗口与快照不固化。** 11.1的M28仍写“如／e.g.未来78周”，固定规则是完整Horizon刷新，不把78周扩大为所有系统／接口统一硬窗口；AI 18个月、AI门店12个月和DP26周各自用途分开。AP上月“0等待”与X20仍待定并列，按暂定参考而非已验证运行承诺处理。
- **PT范围不扩大。** 16.2 E40及Budget D41／E41仍有“门店损益”旧措辞，与6.1、6.3、10.3的一／二期不含门店／大区P&L冲突。当前执行边界采用明确范围，不据尾部标签补入一期／二期门店P&L。5.1 C13及Q7等仍见“大区”文字，也应结合O13／Q13的MLC总盘消费口径区分来源汇总与PT规划能力。
- **过渡与方案强度。** 5.2 C14／O14新增“一期Excel过渡、二期系统直连”的成稿表述，记录为本版清单方案，原M14问答没有独立证明具体迁移计划已审批；不由此宣布新增实施承诺、重开已移除的备用任务或自动改变合同范围。03!N33的“Harry designed”强于中文“已提出方法、待落实”，采用待技术细化及验证口径。表内“Forecast=Baseline+Drivers”为概念说明，不证明实际预测模型线性可加。
- **主体与确认范围。** L13 Q10对AI／DSC全市场的合并表述不能扩大AI内地线下范围；表内S–V可行性勾选、W定稿状态与实际开发／集成／正式回执分别留证。共享底数不等于C-06租户方案已签认，14项已定稿也不能替代依赖项如13.1月末库存桥验证。


前版记录：版本：v129 · 2026-12-04。吸收任波截至12月4日的DSC进展通报，更新分市场UAT、成本双轨与目标库存规则、AP／DP排期及三方衔接，保留验证、试运行和正式投产的证据边界。

## 12月4日｜DSC PMO通报：Rel 1测试进展、库存成本与下一阶段安排

来源：[任波（Ren Bo，PMO）《[DSC]项目进展更新（截至12月4日）》](https://chatgpt.com/library?file_id=libfile_fde3_f-62be2182b9cc8191812b7c31a856bdf5_15583dc88e508191963b6ed2390f4d47&account_id=personal)，发送于**2026年12月4日11:26:55（香港／北京时间）**。已核邮件完整正文及发送属性，无附件；文件保存时刻不作为发送时间。这是截至12月4日的PMO项目通报，不是SteerCo决议或逐项签收单。

| 工作流 | 本期通报 | 解释与边界 |
|---|---|---|
| MFP／OTB | **Rel 1 UAT已完成**；继续验证成本及目标库存规则。 | 这是PMO里程碑口径，同封明确**港澳及海外OTB测试仍在进行**。不能把里程碑完成扩大为全球各市场全部通过、正式签字回执、Go／No-Go批准或生产切换完成；试运行阶段仍要验证业务结果。 |
| AP（商品组合规划） | 开发配置 **80%**，计划 **12月17日**启动Rel 1 UAT。 | 较11月20日同名阶段40%的快照更新；依新通报采用17日为当前计划，12月3日会前包所列18日留作此前计划。两者都不是实际开测、接口可用或正式上线日。 |
| DP（需求计划） | 开发配置标记完成，用户验收进度 **5%**；**12月2日已启动Rel 1培训及UAT**。 | 原12月2日开测线索由PMO本封补证。5%是进度，不能作通过率；不推定培训已结束、SIT每项已通过、门店拆分已验收或已确定预测模型。 |
| 数据集成 | 项目内的集成配置／开发标记完成。 | 这更新11月20日95%的开发快照，不等于三方新接口已联调、已签认或相应验收前置已满足。 |

PMO报告整体按计划推进。**2027年1月初**安排AP／DP跨模块测试，重点为核心业务流程、系统计算结果、数据衔接；没有具体日期、通过标准、整改台账或新的生产上线日。12月2日所提12月31日两路OTB核对节点在本封未重述，仍为此前计划，未有回执。沿用既有Rel 1／Rel 2的能力边界，不把AP／DP的Rel 1 UAT当成MFP／OTB商品视角Rel 2已交付。11月27日周会的62条关闭、5条WIP与4条ADO属于当时的问题分类（其中3条ADO拟12月底升级）；本封没有逐项状态，不据进度标记重算、关闭或豁免旧问题。

### 成本双轨、海外验证及目标库存

- **成本法已配置并并行展示，最终口径未定。** PMO称近期回测已厘清主要差异：牌面价法以期初牌面价和成本率估算，成本价法直接用实际库存成本；**两种方法之间**期初相差约**35亿元**、期末约**32.8亿元**。这是估价方法间的差额，不是o9与财务账或11月27日4月末EOH剩余差异的重新计算。与12月3日截图（方法差异35.86／32.83亿元）分别保留精度；截图中成本法期初贴近财务，不能据此说期末已对平。成本价法已完成**UAT配置**并与原牌面价法并行展示。拟用**1至2个月实际业务数据**对比，再决定最终计算口径及切换安排；当前未给出实跑期间、验收容差、最终选型或切换日。原截图的入库范围、拆货及其他财务调整仍是对账关注点。
- **港澳／海外测试已推进到OTB。** PMO称财务目标数据已上传、MFP测试已完成，港澳及海外OTB测试进行中，重点验证成本价法、剔除加盟批发库存后的期末库存及周转。接续11月27日“已备数、已通知测试”的状态；不把原12月2日完成目标写成已达成。本封不另定加盟库存的识别、权属时点、分母或日／月换算算法，也不视为各市场OTB均通过。
- **新增财务目标库存成本输入的方向。** 计划增加**财务期末库存目标成本**作为输入，与现有**周转天数**口径并行；**WOC（Weeks of Cover）参数保留**，供后续MEIO（多层级库存优化）使用。财务库存目标如何拆到商品系列，仍需与业务团队确认。未说明两种输入冲突时的优先级、系列分摊逻辑或配置／上线完成；不将此DSC规则直接改写成Planning Tool库存或DII接口口径。

### 三系统及治理节点

**12月3日已启动三方集成讨论。** PMO归纳为三类：①市场／区域／门店、货类／系列等主数据与汇总拆分颗粒度；②RSV、REV、COGS、库存、自然月／零售周及跨月周的定义与转换；③销售目标／调整的版本、审批和发布交接。现场既有记录确认总体流程方向，接口节点、周月转换细节、版本与数据定义仍按开放项走；不以“梳理／对齐”替代书面签认或把旧会前安排写为已实施。**12月8日**续谈版本、接口和实施节奏，并整理三方需确认的流程和数据定义。

**12月7日**已安排与Supply Chain Excellence团队交流交付进度、里程碑及项目边界，未发生或达成协议的部分仍按计划跟进。**12月10日**拟向DSC项目指导委员会汇报工作进展、实施计划和重点事项。这两项与12月8日三方会分开追踪；都不表示已经举行或新增交付承诺。对MFP／OTB“进入试运行”的表述，保留为项目阶段及业务验证方向，具体进场日、市场范围、生产切换和正式回执另核。

前版记录：版本：v128 · 2026-12-03。补录会后双语核对表的实际勾选状态，以及 Ivy 对一期 UAT 签收前沟通的要求。

## 12 月 3 日｜会后工作簿与 UAT 签收跟进

**三方流程核对。** 按会后工作簿逐行统计，排除 0.0 开场、计入 6.4 和 Budget，共有 34 个业务节点。中文表 K 列的第一场流程确认已勾选 32 项，9.2 月拆周和 Budget 的 Cost Centre／Funds Centre 映射仍待确认。英文表 K 列 34 项仍标为待确认。两个页签 Y 列的最终确认均为 32 项待确认、2 项内部步骤不适用（2.2、6.3），P／Z 结论栏尚空。Sampson 在传阅前需逐行核实并同步中英文状态。总体流程方向的现场共识、工作表勾选和各方最终签认须分别留证。[12/3 会后双语工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-e2c5ad0473e081918c33db10934939b2_15583dc88e508191963b6ed2390f4d47&account_id=personal)

**FP&A 接受确认。** Ivy 在 12:09 请 Sampson 在下次会议前直接向 FP&A 核实是否接受当前 UAT 结果和设计，并向她回报签收情况。她提醒，接受当前设计后再提出设计变更，将按收费变更申请处理。Sampson 的跟进需与 Dennis 的公式记录、Nana 对中国区中央仓周转的复测，以及 Vivian 安排的正式签收短会衔接。FP&A 的实际答复及正式签收时间待回证。[Ivy 的书面要求](https://chatgpt.com/library?file_id=libfile_fde3_f-644bce8046d081919d4d50e92132f013_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v127 · 2026-12-03。补录 Planning Tool UAT 评审及三系统 12 月 3 日现场对齐结论；纠正一期尚未正式签收，并把总体流程共识与仍待验证的接口细节分开。

## 12月3日10:59–12:00｜Planning Tool 一期 UAT 评审：正式签收暂缓

会议先回顾一期问题分类、Actualization、Zero-out、CAPEX Carryover 及上传体验。Actual overlay 已按三个月实际加九个月预测的版本方式测试，参会业务用户未在会上报告该功能问题；CAPEX Carryover 一期仍以项目清单导入并加新／旧项目标识，若仅有汇总实际数或要自动连接其他系统，留二期按可取得字段设计。批量上传与模板重复下载的易用性改进继续列二期候选。[UAT 评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-d97871dd78088191bf9b201461c58828_15583dc88e508191963b6ed2390f4d47&account_id=personal)

**本场没有完成一期正式签收。** 约 43:59 起，Nana 指出中国区中央仓周转公式此前用 Market Total COGS 减电商，但钟表的存货和 COGS 在独立模块，因此中央仓分母还需排除钟表。Dennis 表示可作公式修正并称已调整；Nana 仍要求核清并复测。Ivy 明确在 Nana 确认前不能向 Novus 给出 UAT sign-off，要求复测通过后另开约 15 分钟会议正式签收。故 12 月 2 日预读页的“0 项 Critical／Major 阻塞”和 29／31 关闭是会前统计，不能代替 12 月 3 日签收结果。

后续以三项证据闭环：① Dennis 留下最终公式及适用范围；② Nana 用中国区数据复测中央仓周转并书面确认；③ Vivian 安排短会形成正式 sign-off 记录。钟表库存的组织责任在会上另有讨论，但未形成治理结论，不写成系统验收决定。P&L COGS 与库存／商品 COGS 的桥接仍列 Planning Tool 二期设计，须覆盖中国、香港及国际不同处理并能追溯差异。

## 12月3日13:59–17:38｜AI SF、Planning Tool、DSC／o9 三系统现场对齐

下午分两段逐节点检查端到端流程、供收方、粒度、财历及接口。主持人在第一段末总结三方已对总体 data flow 作方向确认；第二段仍逐项留下 follow-up，并约定更新流程图、核对表及术语表后再传阅。因此本轮可记为**总体流程方向对齐，若干关键接口设计未关闭**，不能扩写为所有字段、版本、接口或算法已签认。[流程与供收方讨论](https://chatgpt.com/library?file_id=libfile_fde3_f-c28fd3c463508191b9741c2e3e9f00f9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [粒度与接口研讨](https://chatgpt.com/library?file_id=libfile_fde3_f-fb39ebf0f6548191b4dcbf299975f41f_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 已形成的工作口径

| 议题 | 12月3日现场口径 |
|---|---|
| 门店主数据与前瞻门店范围 | 系统主数据拟共享同一来源并按数据湖节奏同步；用于本轮预测及向下游发布的前瞻门店范围，由 AI SF 结合既有门店及 Finance 上传的新开、关店、翻新计划形成同一版本。AI 向 DSC／o9 传真实门店目标时应带可识别的新店、关店、翻新状态；关店／停业期目标为零。双方不能各自在不同日期另取一套门店清单后直接混用。清单版本、冻结点和迟到变更规则仍待 12 月 8 日版本专题确定。 |
| 周、日与自然月 | AI SF 与 DSC／o9 按共同零售周工作，现场以周一至周日、包含 4 月 1 日的周作为 Week 1 的口径核对；Sampson 需向 Anita 团队复核是否与财务对老板汇报的 Week 1 一致。AI 可在周预测基础上按日分配，再汇总至 PT 的自然月；PT 的月度调整回 AI 后，由 AI 按周末、节假日等规则再拆日并汇总回周给 DSC。三个时间层级总量必须一致，新增调整如何按日分配的算法仍待意臣设计和验收。 |
| 预测及实际刷新 | DSC／o9 说明实际数可增量上传；滚动预测按完整 Horizon 刷新，会上示例为未来 78 周全量。o9 的买货／OTB 输出回 PT 供财务三表和库存模拟；PT 经管理层对 DII／WOC 等目标调整后的结果用于**下一预测周期**，不回改已完成的当前轮。 |
| 数据接入 | AI SF 如需数据湖现有字段之外的数据，先提交表、字段及所需粒度和业务理由；ICC／HIP 汇总后通过约定存储／接口提供，意臣在租户内开发 pipeline 取数。是否真的需要细到排载须先说明用途，AI 对外预测仍为门店×周×货类，不输出 SKU。技术连接、部署地域及 o9 租户方案由新洪另组技术会，不继续混入财务流程会。 |

### 明确保留的开放项与责任

1. **AP→AI。** o9 表示 AP 最终可到真实门店×中模；意臣当场未确认算法能否直接使用该粒度。张莹／o9 提供一版历史样例，意臣评估数据量、映射及放在基线步骤3还是分配步骤8.1；作为软参考还是约束、采用当期还是上一版仍未关闭。
2. **PT→DSC 的周粒度。** PT 本身按自然月，DSC 要周。现场要求把相关节点的 month 改为 week，但周数据究竟由 6.3 经 AI 转换还是取 10.1 的门店周目标，留下一次 workshop 确认。不能把 PT 直接描述为已能输出周数据。
3. **Cost Centre→Funds Centre。** S/4 接收 Funds Centre，PT 二期会保留 Cost Centre。部分一对一、部分多对一或需按 Budget Owner 拆分，现状仍有人工作业。Dennis 确认 PT 可做 mapping，但关系由谁维护、在 PT／外部 ETL／S/4 哪端完成，需 Vivian、Vicky、相关财务及 ICC 继续设计。
4. **版本与节奏。** 12 月 8 日会议继续处理版本命名、release、各系统运行 lead time 及本次开放项；DSC／o9 提供既有 lead-time 约束，AI SF 和 PT 说明如何配合。Sampson 更新流程图、核对表及 glossary 后再发三方审阅。

前版记录：版本：v126 · 2026-12-03。补录意臣门店调整与 Dummy Store 纪要及五项后续行动，对照 12 月 2 日原话厘清分配、基线和 AP 边界。

## 12月3日｜意臣补发12月2日门店调整与 Dummy Store 纪要

韩慧于12月2日22:57（北京时间）发送英文纪要及中文附件《CTF数据需求调研2026-12-02_中文版.docx》。独立上传的中文文件与内嵌附件逐字节一致。纪要列会议14:00–15:00，已核逐字稿标14:02–15:02，为 v120／v121 收录的同一场。下列为供应商纪要与原发言的对照及其书面行动项。[韩慧英文纪要邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-b2fb7691a3c48191acdf6f7b003561c2_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-87bc5ad81d288191ab0ce27d97ef0f81_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [同场时间戳转写](https://chatgpt.com/library?file_id=libfile_fde3_f-a4689ec20990819191d9e4f7e928e59a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

| 供应商纪要要点 | 业务口径与待确认事项 |
|---|---|
| 总部及区域目标向门店拆分 | 财务先确定总目标和各大区目标，HQ Finance 在 AI SF 录入大区月目标，AI SF 分到门店×月×货类。RGM 看门店月目标并反馈，HQ 核对和调整，再按统一财历或时间指数拆成周。**大区到店的权重**可用 Trendline／Index 作基准，评估门店对促销、新品、调价等响应差异，具体按意臣数据验证。51:36 Ivy 举促销增量5,000件为例，要求考虑把调整原因随 PT 结果传给 AI，以便按门店及货类响应分配。传递字段及实现仍待定义。**店月到周的时间指数**另行处理。上下层回对批准目标，目标过度集中及激励公平性属供应商记录的设计关注，具体权重和评估指标待 RMIP 专题。 |
| PT、AI SF、DSC 与 AP | PT 6.3 已批汇总 Topline 可并行给 AI SF 和 DSC，AI SF 门店层目标向 DSC 传递另按后续节点。意臣纪要列图上6.3、8.1、10.1，现行图另保留6.4、10.2／10.3的接收模块和路由待确认。产品线×店群 AP 是候选参考。上一版 AP 能否先用、何时出新版以及是否接步骤3或8.1待核，新洪负责向 DSC 核耗时和上一版可用性。RGM 已确认后新增 AP 拟在下一轮评估。 |
| 开关店、翻新、货类调整及 A／B | 意臣纪要要求明确变更生效阶段、同店比较口径和重跑条件。执行引用 v121 澄清：T 为纳入业务变化后最新确认的财务目标。采用新门店分配基线 B 时，于相同财务层级重算 Δ＝T−B，保留原版差额用于追溯。变更阈值、授权及正式版本映射仍需确定。 |
| Dummy Store 与数量取整 | 意臣正文把每区域一个 Dummy 写成分配缓冲。52:56 原话归于过往案例，CTF 的实体配置、标识和个数待设计。已对齐用途是在 AI 内承接周件数取整差额，按月抵回为零。Dummy 不计实体店数，无 Actual／Forecast／Trendline，不传 DSC。新品缺历史的周残差可能异常偏大，实际场景、容差、记账和发布前对账待验证。 |

### 纪要列出的五项后续行动

| 责任方 | 需核或交付 |
|---|---|
| 项目组 | 更新6.3、8.1、10.1数据流，补清 PT 汇总目标、AI SF 门店结果、DSC／AP 的输入、输出及先后关系。以最新设计图和三方核对表衔接。 |
| 项目组及 DSC | 核 AP 提供时点、所需输入、上一版可用性及换版条件。 |
| 项目组与 CTF 业务 | 定门店／货类调整项、数据源、生效阶段和趋势线／同店口径受影响时的重跑条件。 |
| 项目组与 CTF 业务 | 定 Dummy 数量取整、周月及门店汇总勾稽，以及正式预测和 DSC 发布的边界。 |
| 项目组与 CTF 财务 | 续议预算组织及总部目标调整职责。已讨论的总部录入分工与后续完整职责定义分别留证。 |

五项的具体完成日期均待定。该邮件向参会方征补正，为供应商书面纪要及行动记录。RMIP 分配规则、AP 设计和三方接口继续按专题确认。

前版记录：版本：v125 · 2026-12-03。补录三方数据集成对齐会终版会前材料及 DSC 库存估值回测证据；现场决定仍待会后记录。

## 12月3日｜三方数据集成对齐会终版会前包

截至本次更新，12月3日三方会的终版主持人拆解手册、议程及单页目标态流程图已存档。材料用于当日现场逐节点核对 AI Sales Forecast、Planning Tool 与 DSC／o9 的提供方、接收方、粒度、口径、版本和接口；它们属于**会前主持与拍板清单**，不能据此写成三方已批准、接口已签认或行动已关闭。[主持人拆解手册](https://chatgpt.com/library?file_id=libfile_fde3_f-147f2563b7648191a5de6b9c72a13f58_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [终版议程](https://chatgpt.com/library?file_id=libfile_fde3_f-ffedc767c5c081919f86e6b5d35d8eb3_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [终版流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-7bb0ea9d21008191aa3d41625d0f1a98_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 会前已收敛的讲解口径

- **预测与规划分层。** AI SF 先基于历史实绩、已知计划及外部驱动形成不受库存约束的候选基线；Finance 选定一条基线后，PT 在市场／渠道×货类×自然月层录入管理调整并完成集团汇总。PT 不承接门店级预测，门店×周×货类输出仍由 AI SF 形成并向 o9 提供。这里是会前目标态口径，实际接口字段和责任以现场结论为准。
- **三种粒度分开管理。** AI 内部建模粒度可根据数据稀疏度聚合；对外预测输出需拆回真实门店×周×货类；PT 接收市场／渠道×货类×自然月汇总。建模用“虚拟门店”是统计聚合，RMIP 的 Dummy Store 只处理周度整数 Qty 残差、月净额归零且不得下发 o9，两者不能混用。
- **并行交接和 AP 开放项。** PT 批准 Topline 后拟并行交给 o9 启动 MFP／AP，并交 AI 做门店分配。AI 是否引用 AP、接在步骤3还是8.1、使用前轮快照还是当期版本、作为软参考还是硬约束，仍是现场必须拍板的开放项；AP 12月18日开测计划不能当作接口已可用。
- **库存与财务双轨。** o9 用销售需求、BOH、On Order、OTB 与成本率做 SKU／周级买货及库存测算；PT 接收经对齐的 Reporting EOH 和 Cost OTB 进入三表。Gate 2 拟区分 o9 的当期买货执行审批与 PT 的财务 DII／期末库存及下轮约束，月度滚测是否遵循“当月不反复回算、下轮生效”仍待确认。
- **Cost Centre 与 Funds Centre。** PT 的 Cost Centre 用于预算编制和费用责任归集；SAP S/4 Funds Centre 用于 PR／报销的预算控制。两者不是同一维度，需要映射。映射放在 PT、外部 ETL 还是 SAP 侧仍待 ICC、Novus 与财务确认。间接费用按适用成本中心管理，不由图中旧标签推导为必须逐店分摊。
- **Market／Channel 语义。** Market 表示经营／财务市场范围，Channel 表示该市场内的销售经营模式或渠道，例如直营、加盟寄售、加盟批发、电商等；用于汇总、责任和接口切片，不等于行政地区或门店层级。最终成员表、层级码及跨系统映射仍须数据字典确认。
- **财历与对账。** AI／o9 可使用周粒度及 4-4-5 等运营周历，PT 与集团报表以自然月／财务期间汇总。跨系统对账先在市场／渠道×货类×自然月层进行：RSV、Qty 分别加总，ASP 由 RSV÷Qty 重算，不能把周 ASP 直接平均。

### 现场必须保留的未决项

1. PT→o9 的月度货类 COGS 应取纯货品／库存 COGS 还是含税金及其他调整的 P&L COGS；Planning Tool 一期将库存 COGS 改为直接输入并更新 Warehouse 公式，不自动决定 o9 接口口径。
2. PT→o9 应传带版本号的全额还是差额；会前建议使用全额覆盖并保留版本，但仍待三方书面确认。
3. Collection RSV 不能由仅到货类层的 PT 凭空产生；应从 PT→o9 接口移出，改由 o9 内部下拆或 AI SF 提供，来源待定。
4. 期初库存目标态拟由 ICS 按原币、成本口径自动接入 o9。历史回测曾出现币种误用造成巨额差异的案例，但数值及根因须以正式会后材料再次确认，不能由主持稿直接升级为签认结论。
5. Power BI Store RSV targets 的真实门店数据源应为 AI SF 输出或共享数据层，不应因图形位置误读为 PT 提供门店明细。

## 12月3日｜DSC 牌面价法与成本价法回测截图

新增截图比较牌面价法、成本价法与财务账面数，单位亿元。期初牌面价法560.40、成本价法524.55、财务524.54；入库分别32.71、35.75、财务71.53；销售成本两法均35.83、财务34.76；期末牌面价法557.29、成本价法524.46、财务555.68，财务另列拆货及其他调整5.63。截图的“牌面价 vs 成本价差异”列还显示期初+35.86、入库−3.04、销售成本0、其他调整−1.70、期末+32.83。[回测截图](https://chatgpt.com/library?file_id=libfile_fde3_f-0f32490517708191bf5b38d869f62fdd_15583dc88e508191963b6ed2390f4d47&account_id=personal)

本图支持两点：第一，期初层面成本价法几乎与财务账一致，说明期初实际成本直接使用比“牌面价×成本率”更贴近账面；第二，期末不能只比较两种算法，因为财务期末555.68与成本价法524.46的差异主要还受入库范围、拆货及其他调整影响。截图本身没有完整期间、市场范围、加盟货权、币种、成本率来源或调整明细，因此只作为回测证据。是否改用成本法、如何处理 On Order／OTB、财务调整及期末对账，仍需 o9、财务及相关业务负责人正式确认。

## 12月2日｜AI Sales Forecast 项目计划会后确认及 MPP 复核

韩慧于2026年12月2日18:45（北京时间）发给黎新洪、Vivian、Sampson，抄送 Ivy、胡志军、王子欣、孙方雨及意臣相关同事。邮件表明供应商认为当天 weekly catch-up 已对齐，正式发出 `CTF AI Sales Forecast_20261202.mpp`，请收件人无异议时回邮确认。**收到确认后**按计划执行，计划表仅开放 Actual Start Date、Actual Finish Date、Remarks 三列，其他列拟锁定。本批材料没有收件人回复、已锁定回执或新增回复截止。Ivy 为抄送人。邮件转引的11月29日四条意见和11月30日晚修订沿用 v111 历史记录。[项目计划确认邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-bdd326635af881919ca485b4400f32d0_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [12月2日 MPP 计划原件](https://chatgpt.com/library?file_id=libfile_fde3_f-cdaf7947d41081918685c14fcbad17a7_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

独立上传的 MPP 与邮件内嵌附件逐字节一致。已读取原生任务日期、实际日期及前置关系。项目汇总排期为2026年10月29日至2027年12月8日，所有任务的原生 Baseline Start／Finish 为空。邮件请求确认及拟锁列是治理安排，软件基线保存及锁定执行分别留证。本次以该 MPP 作为会后发出的最新待书面确认计划。

### 近期工作和依赖

| 事项 | MPP 计划、实际及口径 |
|---|---|
| 门店专题、RMIP 与 SSSG | ID 17 门店／Dummy Store／调整填实际11/30–12/2并标100%，按供应商任务状态记录。12/2财务讨论的规则及接口开放项沿 v120／v121 核对，不将活动状态当需求签认。ID 18 RMIP 拟12/3–4，ID 19 SSSG 拟12/7–11，前后均以 FS（前项结束后开始）衔接。需求收敛 ID 21 拟12/28–2027/1/5，依 SSSG 完成加10个工作日。准确率专题 ID 20 排12/28–30，与需求收敛并行启动，正式会邀及11月26日先核集成、数据粒度及初步模型的前置条件仍待落实。 |
| 数据／建模 | 数据探查／数据需求初稿 ID 25 拟12/4收口，ID 26 数据需求更新12/7–2027/1/4。ID 27 建模框架汇报计划12/2，MPP 的实际起止仍空，会议已举行另有 v122 转写。ID 28 假设验证与持续可行性探查拟12/3–2027/1/7，接建模汇报完成。建模评审中的聚类及 RSV 对照仍待验证。 |
| 三方对接及环境 | ID 29「三方对接–系统集成对齐与依赖确认」合并为12/3–25工作窗口，原 v111 的两段在其对应工作中追溯。12/3及12/8为专门工作坊，以各自会邀、议程和会后记录确认。o9权限拟11/30–12/9，CTF堡垒机拟11/27–12/10，环境验证拟12/11–24，原生前置要求两项权限开通后才验证。三项均无实际起止，不能由排入计划推断已开通。 |
| 蓝图与设计依赖 | ID 30 业务蓝图滚动编制12/4–2027/1/8，与 RMIP 开始加1工作日衔接。ID 31 蓝图首版及原型拟1/11、2/19确认，直接前置是滚动编制，未直接连接1/5需求确认。ID 33–36 部分设计仍排至1/25，ID 38 设计2/15送审、2/26确认，设置为手工排程且前置为空。3/1开始的历史补数、集成、手工导入、What-if、RMIP与接口开发等任务明确接设计确认完成。Ivy 之前提出的额外反馈缓冲、1/5 正式签核口径及 2/19→2/26如何吸收反馈需继续确认。 |

### 后段里程碑与未决事项

2027年开发拟3/1–6/24，UAT 拟6/25–9/14。上线就绪拟9/14，首批生产部署9/17，首批陪跑与现行结果并行核对9/20–10/25，生产准确率监控9/20–11/18，陪跑完成及稳定确认11/19，最终验收12/8，与 v111 主要节点一致。MPP 中首批部署接 UAT 就绪后加1工作日。陪跑稳定确认直接接生产准确率监控完成。验收评审直接接知识移交，验收证据整理与移交均计划11/22–12/3，仍需确认能否将证据审核明确列为签核前置。

任务名称未列独立试运行部署、考核与验收窗口，也未显示更新后的 M7 对照说明。若用既有候选起点检视，6/25–9/14相隔81天，9/17–11/19相隔63天，9/17–12/8相隔82天。两个三个月如何起算、试运行部署及验收、陪跑与最终验收的签核分工和证据仍按 v111 专项跟进。MPP 的资源分配列把 UAT 签署、上线就绪和陪跑稳定确认交给 CTF 业务负责人配合运维／PM，最终验收由 CTF 验收负责人和双方 PM 跟进，具体签核人仍待明确。文件「标准」日历将2026/12/25、2027/9/16都排为工作日。该信息仅用于复核 WBS 日历配置，内地和香港实际适用的双日历仍待核对。跨系统接口设计、生效日期及 WBS 实际锁版以后续证据为准。

前版记录：版本：v123 · 2026-12-02。按 12/3 签收会预读材料更新 Planning Tool 一期问题的关闭分类，保留 12/1 六份脚本的原始统计。

## 12 月 2 日晚｜Planning Tool 签收会预读

给 Ivy 和 Lydia 的 12/3 预读页按 12/2 的业务对齐结果重列六份核心 UAT 脚本的 31 条记录。**29 条已关闭，其中 9 条通过系统修复关闭，20 条由业务接受现有设计、限制或操作指引。另有 2 条已修改，等待用户复测。** 汇总页将本次范围评为 0 项 Critical／Major 阻塞。Phase 1 CAPEX 已单独签收，整个一期 UAT 仍待正式签收记录。[12/3 签收会预读页](https://chatgpt.com/library?file_id=libfile_fde3_f-f5ae4817d974819190679b900a197121_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 问题 | 最新进展和验证责任 |
|---|---|
| General-1 库存 COGS 和仓库周转 | 按 12/1 Novus 更新记录，库存 COGS 已改为直接输入，12 个 Warehouse 周转公式已改用 Market COGS。Nana 复测仓库周转时需确认是否正确排除电商成本。 |
| General-2 金价调整 | 按更新后的直接录入口径，Vicky 可在 Elim 或 Group (Only) 层级录入金价调整，无需另设调整科目。最终操作及接受由 Vicky 确认。 |
| Yetta 的 100K 展示和 OTB 平铺 | 100K 科目结构及小计已修正，Yetta 接受 ASP 分段按现有报表方式展示。陆卓君的 OTB 层级平铺按现状接受。两项均已纳入本次关闭统计。 |

**二期衔接。** 预读页另列 P&L 商品 COGS 拆分需求。二期需求主表现有 22 项未关闭。P2-008 补充 PT 批准的汇总 Topline 可并行交给 DSC，P2-017 补充调整原因、基线版本及改用 B 时按 T−B 重算差额。商品 COGS 拆分的台账对应项、范围与优先级仍待核实。下次更新签收状态，以 Vicky／Nana 复测及正式结论为据。[UAT 预读页](https://chatgpt.com/library?file_id=libfile_fde3_f-f5ae4817d974819190679b900a197121_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [二期需求主表](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v122 · 2026-12-02。补录 AI SF 建模方案技术评审，明确基线起点、渠道分组、量价对照试验、品类替代研究及数据依赖。

## 12月2日15:08–16:05｜AI Sales Forecast 建模方案技术评审

12月2日的建模框架汇报已举行。该场为意臣与 CTF 技术团队的初步评审，承接 W4 周报的建模汇报计划，与当日14:02–15:02财务目标及门店分配会分别记录。以带时间戳的转写为依据，最后一条在57:23。录音（97）约57分28.62秒，已核时长、可解码及对应关系，未逐句复听。发言按角色引用，自动识别中的同音人名不作身份或地点确认。[建模方案评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-084a854cfe7c8191b2a2511a1764d01a_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [对应录音（97）](https://chatgpt.com/library?file_id=libfile_fde3_f-219907e28554819194583add0fef7101_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 业务流程及交接

- **将管理目标画在正确的流程位置（05:54–13:28）。** CTF 技术方质疑图把「下达年度目标」画在起点。AI SF 先按历史实际、已知未来计划及相关驱动假设产出候选 Trendline，Finance 选择基线，送 Planning Tool 做财务调整。集团或区域目标作为规划、差异对照及线下对齐的参考。供应商澄清，集团目标未作为基线模型的约束输入。业务信心反馈及 DSC AP 可作为之后分配的候选参考。目标制定与预测的关系仍需同 Finance 确认，AP 的版本、接口及步骤3／8.1落点按14:02财务讨论保持待定。
- **先区分三种粒度再定接口（18:13–22:04、48:14–54:09）。** 建模粒度依信号稀疏度、数据覆盖和回测确定。最终仍需评估怎样得到门店×业务小类的输出及所需周粒度。PT 接收倾向按渠道、货类和期间汇总，AI 先汇总还是 PT 内汇总留待12/3讨论。采用当日既有会前口径继续核市场／渠道×货类×月的交接、主数据映射及版本。会上提出上线后再随实际使用优化粒度，3–6个月只是设想。既有接口范围、审批和里程碑分别依据已确认材料跟进。

### 模型方向及验证边界

| 时间及议题 | 会议记录与后续验证 |
|---|---|
| 19:37–22:04、36:43–47:21｜四象限、业务小类和新品 | 以**销量规模及销量波动**区分高低组合，比较不同预测处理。销量稀疏及高波动阈值拟在训练阶段调参。高量高波动优先探查 AI 带来的改善，其他象限的低备货、订单拉动为行业例子，DSC 策略另按业务核定。会上围绕11个业务小类讨论，口述66项指小类间的可比配对，数量范围和样本待原矩阵核。11×5＝55用于说明可能的模型组合复杂度，相似小类可评估共享数据或合并，最终模型数量待测试。新品可结合相似品历史、上市／铺货计划及上市后的动态实销，逐渐提高实际销量权重，前三或六个月是示例。新店、翻新店及新系列需另做历史特征探查。 |
| 27:43–29:16、42:32–44:46、49:27–54:51｜长尾门店聚合与经营渠道 | 对比单店直预测、相似门店成组后预测再下拆的效果，拆分可用业务规则或另建模型。月粒度 CV 低于0.5及合并10／20家仅为意臣探查示例。CTF 技术方要求**不同经营渠道分开并可各自汇总**，同渠道可评估跨行政大区聚类，并保留市场、城市、商圈、价格带及竞争差异，比较按相似店或按经营市场分组。输出到单店的要求需与聚类训练区分。建模用虚拟门店指真实门店序列的统计聚合，与 v121 的业务 Dummy Store 周拆分整数差额处理分别管理。 |
| 23:19–28:39｜波峰波谷、直接 RSV 与量价拆分 | 供应商拟对照按业务规则处理波峰波谷，以及将双11、618等活动日历和预测时已知的市场信号作特征。RSV 可直接预测，也可分别预测 ASP、Qty 再计算 RSV。会上用不同货类的波动及既往初步结果说明拆量价可能有效。仍需同一预测起点、同一留出样本、评估窗口和口径比较残差、偏差及业务表现，才可按货类或渠道定方案。会上未给完整回测样本、误差百分比或验收结果。内部准确率评估与正式验收分别沿既有记录和专项确认跟进。 |
| 25:40–27:43、54:51–56:57｜F／R 等货类替代 | 意臣观察部分市场下 F 与 R 的此消彼长，拟对两类分开建模并考虑交互。CTF 要求将金价直接影响与通过品类结构变化产生的影响分开，并单独说明哪些市场、时段或条件下会蚕食以及如何纳入预测。强负相关提供研究线索。意臣在拿到详细数据后做专题验证。跨类相关性、聚类规则、品类替代因果及权重均待验证。 |
| 29:56–33:56｜生产数据准备及模型运维 | 金价、调价、营销、新品、开关店、会员等是供应商候选研究方向。历史可取的因子须再核未来业务假设或稳定数据供给。生产候选模型结合偏差、业务合理性及预测稳定性评估，并验证数据管线。自动／半自动重训与部署、版本回测和回滚为工程化设计方向，频率、权限、触发和验收待细化。模型版本及业务审批后的正式预测分别留痕。 |

### 数据和工作安排

- **数据湖与权限（14:04–17:43、33:56–36:43）。** 意臣报告已收集预算／目标拆解、历史预测、商圈、金价、活动日历及组织层级等资料。历史预测有部分与下达目标重叠，按数据用途及版本区分。团队称上周已取得数据湖表字典，表级血缘和手工决策资料仍需补。供应商提出手工表先入湖供 AI 取用，或先进入 AI 后连同输入输出沉淀到数据湖。CTF 明确一般应用数据通过数据湖取用，强时效性场景按响应需求另评估。数据资产清单、手工入口、实时例外及 o9 账号／数据权限以实际定义和开通确认。
- **架构与接下来两项验证。** 意臣建议设跨三系统架构统筹角色，愿提供专家协助。CTF 表示总体架构已在推进，具体角色及分工依 ICC 和后续三方议程确认。12月3日聚焦流程、I/O及粒度，对照现行内部纪要和议程。供意臣后续验证的重点为同渠道分组和下拆比较、F／R替代的条件研究。会上未新定个人交付期限、平台开通日、接口签认或蓝图批准。

前版记录：版本：v121 · 2026-12-02。交叉复核两场逐字稿、内部整理纪要及单页 Polished 流程图，补充财务目标和分配基线的边界、Dummy Store 异常场景，并标明图文差异。保留此前全部记录。

## 12 月 2 日｜同场材料补证与业务口径澄清

本轮两场逐字稿分别对应已收录的上午 10:00–10:28、下午 14:02–15:02 会议，不重复计为新会议或新的批准。以下补充优先于 v120 中相应简写；其余既有结论与开放事项保留。

| 事项 | 补充后的引用口径 |
|---|---|
| **财务目标 T 与重跑基线 B** | T 指纳入相关业务变更后**最新确认的财务目标**。重大开关店变化可以先改变 PT 财务目标；仅在更换门店分配基线时，AI 必须对齐该 T，不能自行改变总数。按同口径计算 Δ=T−B，旧基线 A 的差额不可再叠加。42:35–48:43 的演示中，原基线约 200k，加促销 10k，再减关店影响 5k，PT 最新目标为 205k；新分配基线 B 为 900 店×220＝198k，重算差额为 7k。以上是演示数字，不能据此设实际预算或重跑阈值。v120“保留已批准总目标”不表示业务变化发生后仍永久冻结变更前目标。 |
| **Dummy Store 的用途及异常场景** | 下午确认其在 AI 内承接整数拆分差额，按月抵回至零，不代表真实门店，不生成自身 Actual／Forecast／Trendline，也不传 DSC。58:02–59:31 Ivy 另举过往公司新品缺历史、可分配门店不足时某周残差达几千件、后续周抵回的少见例子。因此不可假定差额永远只有几件，也不能将历史例子直接作为 CTF 容差或常态设计。异常残差的识别、清理及发布前对账仍待供应商验证。 |
| **总部录入与审批边界** | 35:27–37:17 Anita 确认当前由中国区总部财务录入区域目标；先给予操作权限，审核人暂放，线下核对数据正确性，会上倾向不在这一录入环节额外增加正式审批层。此讨论不取消 Topline 管理层批准、RGM 月目标 review 或后续版本控制。 |
| **AP 跟进人与输入时点** | 25:16–25:44、28:05–28:34 新洪表示向 DSC 核实 AP 运行耗时及能否采用上一版 AP。产品线／店群匹配参考不直接等同库存数量约束。34:55 明确当场不对 AP→8.1 作结论；是否需要 AP、接 AI 基线步骤 3 还是分配 8.1、用哪版及何时生效继续待定。RGM 确认后新产生的 AP 拟留下一轮评估，不自动刷新当轮目标。 |

### 单页 Polished 流程图：保留改动，并记录尚未同步的标签

本次 `CTF_Target_State_Flow_Optimized_20261202_Polished.pptx` 实际为 **1 页，备注为空**，与 v120 引用的三页流程图分开记录；文件名或本轮上传顺序不能证明其已覆盖全部下午结论。

图中已表达：④选择一条基线、⑤携带基线／版本；PT 按市场／渠道×货类×月且无逐店目标；6.3 批准 Topline、6.4 在 DSC 承接汇总 MFP／AP；8.1 加入区域目标与 AP reference TBC；9.1 表达 RGM 月度 review、HQ Finance 修改；成本中心到资金中心映射标为 PT／SAP TBC。已核实 6.3→6.4 有实体箭头；AP→AI 未画实体箭头，仅在 8.1 注明候选参考 TBC。上述均为图示内容，具体接口、字段和责任仍按会前清单待三方核定。

| 图内文字或设计 | 后续使用边界 |
|---|---|
| 步骤⑦表头为 Approved Topline，交接标签仍写 Approved adj. delta | 批准总目标、差额、原基线／分配基线与版本必须关联；不能仅凭此图定案“只传差额”或“只传全量”。 |
| 页脚仍写 Dummy stores stay in PT/AI | 与下午“Dummy 仅在 AI 内、不传 DSC”的口径未完全同步，引用以逐字稿澄清为准。 |
| 9.1 的 monthly totals fixed／no extra gate | 应限于当轮门店分配与总部录入核对，不能解释为财务目标永远不可变或取消其他审批。 |
| Budget 标题及映射已提 Funds centre，输出仍写 Store P&L and expense budgets by cost centre | 不能由旧输出标签推断间接费用已要求逐店分配。当前计划仍按适用成本中心等层级管理，PT／SAP 映射位置待核。 |
| Gate 2 库存审批、10.2／10.3、15.1 WOC／DII 及财务联动仍在图中 | 保留图示与待确认状态，不表示相关流程／审批责任已经批准。图例用不同颜色区分 Forecast、Adjustment、Sequence/reference 等数据或顺序关系；10.2／10.3 标有 TBC 但仍用实线箭头，不能把实线一概当作签认。 |
| 未注明一期／二期过渡、A／B 重跑及 AP 当轮冻结／下一轮使用 | 这些缺项沿用上午、下午已核会议记录，不因该单页图未写而撤销。 |

### 整理纪要的证据边界

内部整理纪要作为同场摘要及改图建议保存。两期“最终财务输出一致”不等于接口字段、驱动解释和自动集成能力完全相同；一期仍无原范围内自动集成。正式预测选一条基线不等于禁止任何多版本技术传输；AI 负责细分不取代 HQ／RGM 的业务目标与调整责任。摘要提出 AP→8.1／9.2、完整 PT 标尺等属于待核改图建议，不能覆盖下午的开放结论。

摘要所写“DP 于 12/2 启动核心团队 UAT”在上午 16:13 自动转写中不够清晰，先作为待核候选，不记已启动。 **后续补证：**12月4日任波PMO邮件确认DP Rel 1培训及UAT于12月2日启动；“核心团队”的单独参与范围未在该邮件限定。Keith 身份、胡志军与“军爷”的对应及新增系统名不仅凭二次摘要建立新的独立确认。港澳／海外测试、环境数据就绪、WBS 提签、12/3 现场签认均区分计划与完成。13:42 内部邮件已发的事实保留，供应商实际收件仍须发送记录佐证。

**本轮来源与核验范围。** 三份 Word 正文与表格、PPT 文本及图示关系已交叉核对。两份录音均可完整解码：95 号约 **60 分 15.58 秒**，与下午逐字稿末条 1:00:07 对应；94 号约 **27 分 46.20 秒**，与上午末条 27:40 对应。录音本轮核了时长和文件完整性，**未独立逐句听校**；自动地点标签不作为会议地点。保留以下本轮文件与此前来源的对应，不声称不同文件逐字节相同。

- [上午逐字稿（本轮副本）](https://chatgpt.com/library?file_id=libfile_fde3_f-7061bb298c908191bb7fed47b0360251_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- [下午逐字稿（本轮副本）](https://chatgpt.com/library?file_id=libfile_fde3_f-a4689ec20990819191d9e4f7e928e59a_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- [内部对齐整理纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-be204c4f9d7881919bf9e4dfb8be0d39_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- [单页 Polished 流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-14dca11d3a288191ad9e09e78f77aea8_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- [下午录音 95](https://chatgpt.com/library?file_id=libfile_fde3_f-354a07bfbe68819188c5f26cc862f589_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [上午录音 94](https://chatgpt.com/library?file_id=libfile_fde3_f-bfb93f972a948191849a45c2999a0f37_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v120 · 2026-12-02。补录下午销售预测调整讨论和最新版三系统目标态流程图。上午纪要、内部发送记录及附件继续按原时点保留。

## 12 月 2 日 14:02–15:02｜财务目标、门店分配与跨系统对账

依据本场带时间码逐字稿及三页新版流程图。流程图区分二期目标态和一期过渡，实线表示已对齐的业务交接，虚线和 TBC 表示待议设计。12/3 仍需按清单确认三方实施口径。[下午逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-1dbdfdae11788191ba001c793bf15dda_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [12/2 最新流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-b7cd332574508191a5bf812df943905b_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 事项 | 当前业务口径与待确认项 |
|---|---|
| **PT 6.3→DSC 6.4，及步骤 7** | 已批准的 PT 汇总 Topline 可并行给 DSC 的 MFP／AP 和 AI SF。PT 以市场／渠道、货类、期间的财务层级提供总额。DSC 接收模块及维度映射仍待核。步骤 7 给 AI SF 的批准目标以及可提供的 driver／调整明细，需确认具体字段、原基线与版本关联、计算及交付责任。（12:16–18:41） |
| **大区月目标→门店月目标→门店周目标** | HQ Finance 在 AI 中录入已对齐的大区月目标，大区合计须回对 PT 批准总目标。8.1 结合选定基线将其分到门店×月×货类，RGM 先看月目标并反馈，HQ 核对和调整，随后 9.2 按统一财历或时间指数拆到周并核对舍入。组货分配、驱动敏感度、基线权重及整数处理由供应商提出并验证。（03:15–11:02、26:23–37:17） |
| **基线 A／B 例外与差额** | 常规沿用同一选定基线 A，开关／翻新店清单和金价等先在跑预测前尽可能确认。若后续重大门店范围或金价变化需重新生成分配基线 B，保留 PT 已批准总目标 T，在一致财务层级重算 Δ=T−B，按 B+Δ 分配并回对 T。此前基于 A 的差额只保留在原版本，B 用于重新分配，重跑阈值、审批／授权与版本对照留待设计。RSV、Qty 分别加总，汇总 ASP 用同口径 RSV／Qty 重算，折扣、币种、财历和零分母规则待核。（38:59–50:26） |
| **Dummy Store 的周差清理** | 只在 AI 内记录整数 Qty 拆分的舍入差，月净额需归零。Dummy 无实际、无自己的预测或趋势线，门店数和 DSC 发布清单均排除。会中 10,000 对 9,998 的 +2、再以 −1／−1 释差是演示。实体门店目标仍由实体门店数据承接，清理算法、周残差容差与发布前对账待设计及验收。（51:36–59:48） |
| **AP 作为候选参考** | 是否需要 AP、用哪版、何时运行、接在 AI 基线步骤 3 还是分配步骤 8.1，下午讨论仍留待确认（34:55）。可评估前一轮 AP 或固定快照。RGM 已确认后产生新版 AP，拟在下轮评估影响，不自动刷新当轮批准目标。MFP 1.4 与 AI 门店分配的职责边界仍需同 o9 对齐。（22:15–37:17） |

**12/3 继续确认。** 10.2 o9 落地模块及路由、10.3 AI 回传用途及 COGS 口径、11.2 Collection RSV 来源及拆分、13.1／15.1 OTB 版本与周转时序、PT Cost Center 到 SAP S/4 Fund Center 的映射责任和位置。间接费用暂按适用成本中心等层级管理，逐店分摊未纳入当前计划。一期仍由 Excel 建模和调整再交 PT，最终输出可支持下游测试与核对，交付方式待定。13:42 内部邮件已发会前核对表，最新版流程图及清单对供应商的实际发放仍需发送凭据。[新版流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-b7cd332574508191a5bf812df943905b_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [13:42 内部已发邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-5de7eae22b648191a185f65f1597723a_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v119 · 2026-12-02。补录 13:42 内发的三系统纪要及所附 Final_Verified 工作簿，更新三方提问与材料发放状态。

## 12 月 2 日｜三系统内部纪要已发，o9 五项提问已纳入会前清单

- **已发邮件与预读材料。** Sampson 于 12/2 13:42（北京时间）在三系统月会邮件串向 CTF 内部同事发出英文纪要，收件人包括 Vivian、Elsie、Ivy、胡志军、黎新洪及孙方雨等。随信唯一附件为 `CTF_1203_Three_Vendor_Agenda_20261203_Final_Verified.xlsx`。正文约定 Sampson 与新洪、方雨复核流程图，补明组货信息如何用于门店目标分配，再于当日将清单和流程图发给三家供应商及 CTF 团队。这封邮件可确认内部纪要及清单已发；对外发送两份预读材料仍待后续回邮佐证。下方引用的是 Vivian 9/22 发出的原始月会邀请，12/2 10:00–10:30 为预约时段，前节 10:00–10:28 为会议记录。[Sampson 已发邮件及内嵌工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-5de7eae22b648191a185f65f1597723a_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **财务与 ICC 的书面口径。** PT 两期均输出完整 P&L 和最终销售目标。一期由 FP&A 在 Excel 完成建模与调整后提交 PT，可在二期延后时支持 AI SF UAT 及差额核对，自动集成在一期范围之外；二期可在 PT 内按业务驱动调整。以基线 95、财务目标 100 为例，差额为 5，二期能追溯其构成。每轮预算／预测财务只选一条 AI 基线，AI SF 沿用同一版，按城市差异、店群产品线及组货安排拆至门店×周，汇总与 PT 渠道／货类最终目标核平。DSC 据门店周目标及 MFP 开展 AP、DP。
- **12/3 会议方法。** 14:00–16:00 Vivian 先说明三系统职责，再按编号用 Excel 清单逐步确认数据、提供方与接收方。16:00–18:00 ICC 与供应商核数据粒度、字段及传递方式。工作簿含总览、中英文核对清单和双语术语表（按术语列实点 48 条，含 Week）；两份清单的节点编号一致，除 0.0 开场外共有 33 个业务节点。M/N/O 列分别收录意臣 8 问、Novus 11 问、o9 5 问，共 24 项。12/1 版本记载的「o9 待补」在这份附件中已有更新。33 个业务节点的 Session 1 流程核对均为待确认，第二场最终确认栏为 31 项待确认、2 项内部步骤不适用，两场结论／备注栏（P、Z）均未填；文件名 Final_Verified 指会前工作簿版本。
- **o9 五项问题在流程中的位置。** 下列为供应商提问及建议，供 12/3 核对。

| 节点 | o9 提问 | 需要对齐的事项 |
|---|---|---|
| 1.1 | Q1 门店开关清单 | 哪个系统负责开关店主数据，如何提供给 DSC 的 MFP、AP、DP。 |
| 8.1 | Q2 门店目标归属 | o9 蓝图的 MFP 1.4 生成门店目标并由大区经理调整，与三系统设计由 AI SF 拆店存在职责交叠。对照当天内部确认的 AI SF 拆分原则，核清 MFP 的接收、调整与最终版本责任。 |
| 13.1 | Q3 周度 DP／买货计划回传 | PT 需要哪些结果、用途、粒度及频率。o9 建议向 PT 传月度 OTB／期末库存等汇总，周度 SKU 计划留在 DSC，待三方确认。 |
| 10.2 | Q4 共享业务假设 | 开店、金价、ASP、折扣等哪些驱动应给 DSC，由谁提供、在 o9 哪个模块维护、DP 是否直接使用。 |
| 15.1 | Q5 周转与 OTB 版本 | 核清周转目标是 OTB 前置输入还是经 PT 调整后的输出，WOC 与 DII 如何衔接，以及传 PT 的 OTB 是财务版、商品版还是经审批的最终版。 |

- **后续引用注意。** 8.1 同时保留意臣关于 AP 依赖的问题和 o9 关于 MFP 1.4 职责的问题，但该行上游目前仅列 PT 差额和 AI 原基线。9.2 的 L 栏仍引用原图“门店×月与 PT 对账（基准待定）”，Q 栏另列“大区×货类×自然月”作为 PT 核对层，需按双方共同财务维度确认。步骤 7 已列按原基线编号回传批准差额的设计，关联基线、差额、总额及技术装载方式仍待核定；10.2 接收路径、10.3 回传用途也需确认。上午讨论的 SAP 资金中心映射继续作为开放事项跟进，未在本封正文定案。

前版记录：版本：v118 · 2026-12-02。补录 Ivy 与 Jun 爷在三系统会前对齐的业务原则、12/3 三方会准备及流程图修订依据。

## 12 月 2 日｜三系统进展与三方会准备

会议 10:00–10:28（北京时间）。以下时间点取自[12/2 带时间码的会议转写](https://chatgpt.com/library?file_id=libfile_fde3_f-ec5215b1a23081918abce30dbb6adebb_15583dc88e508191963b6ed2390f4d47&account_id=personal)。[同场录音](https://chatgpt.com/library?file_id=libfile_fde3_f-854abba1981c81919f0db7681895d1e7_15583dc88e508191963b6ed2390f4d47&account_id=personal)长约 27 分 46 秒，未独立听校。未具名发言按上下文归属；以下简称 PT 为 Planning Tool。

- **财务最终输出与两期路径（06:31–10:53）。** Ivy 和 Jun 爷确认，一、二期均可提供完整 P&L 和最终 Topline，包括 RSV、数量、ASP、货类与门店数。门店数不等于逐店销售目标。一期由 FP&A 在 Excel 建模和调整，最终结果提交 Workday；一期 PT 不保存 AI 基线，自动集成不在原范围。若二期后移，可用一期最终输出支持 AI SF UAT 和差异核对，实际数据交付方式待定。二期把选定基线送入 PT，按 driver 调整后回传财务目标，并能解释调整来源。Ivy 以基线 95、目标 100 举例，一期可算差额 5，二期可说明促销、会员或新品等贡献。
- **一次正式预测选一条基线（11:24–13:42）。** 可按不同金价等假设生成多版预测，由财务选择一版用于当轮预算／预测和后续分配，同一选定 trendline 贯穿 PT 调整及回传后的 AI 分配。金价数值和三个情景均为说明方法的例子。基线选择与管理层批准财务目标是不同的动作。
- **财务定总数，AI SF 拆店拆周，DSC/o9 做商品规划（10:53–11:24；13:42–15:45）。** PT 输出渠道、类别等汇总目标，无逐店目标。AI 以选定基线和财务最终目标为依据，在渠道内结合城市、店群产品线和组货分配，拆至门店×周；细分后汇总必须匹配 PT 最终总数。DSC 承接门店周目标，结合 MFP 做商品／组合计划（AP）并衔接需求计划（DP）。AP／组货对 AI 分配有业务影响，具体数据版本、输入时点、技术接口和是否回算未定。Vivian 重点点到 10.1–12，新洪要求补依赖，Sampson 提议在 10.2 或两系统交接处表达（22:31–23:55）。
- **原图及清单的具体修订方向。** [本次评审的附件 3](https://chatgpt.com/library?file_id=libfile_fde3_f-7f13a8aa421881918c29adb306e685ae_15583dc88e508191963b6ed2390f4d47&account_id=personal)定位为二期目标态，一期过渡另注。④–⑤区分多情景与所选基线；⑦–⑨须识别同版基线、批准总目标及差额，防重复叠加。原注「Reconcile with PT by Store × Month」与 PT 无逐店目标冲突，建议店／周验证在 AI 内，跨系统按共同财务层级及期间核总，RSV／Qty 可加、ASP 按同口径重算，折扣口径另核。对照 12/1 工作簿 8.1 的意臣问题 Y02，建议将门店分配与 10.2／12.2 的组货依赖互引；先落 MFP 或进执行计划、10.3 是否需要按货类回传作 COGS 输入等留三方会。以上是改图建议，未形成接口签认。
- **预算控制（25:34–27:12）。** 间接费用预算当前计划按成本中心等适用层级管理，无逐店分配计划。PT 的 Cost Center 与 SAP 的 Funds Center 为不同维度；PT 增设资金中心或由 SAP 映射，从哪端处理尚待确认。
- **对外安排（05:39–06:31；17:44–25:29）。** Ivy 要求 Finance／ICC 先内部确认业务口径，认可 Vivian／Sampson 用同一流程编号、Excel 和术语表对齐三家供应商。Jun 爷请孙方雨、黎新洪复核既有图，Sampson 牵头短会，争取 12/2 中午前走查，预发流程图和工作簿并给供应商留半天预读。12/3 14:00–16:00 计划 Vivian 先用 10–15 分钟说明边界，三家核流程、供收方与 I/O；16:00–18:00 计划由 ICC 协助核粒度、主数据、字段与接口，结果落 Excel。实际发放、签认和待办关闭另核。
- **项目进展（02:00–04:22；15:46–17:28）。** AI SF 本周拟讨论门店调整／Dummy Store、周五 RMIP，意臣拟汇报建模方案，UAT 环境与数据预期本周就绪，12/2 下午拟复核 WBS 后提签。PT 一期仍在复核 UAT，12 月拟培训、1 月目标上线；会上以 FY28 下半年描述二期 driver-based planning 和联动场景。DSC 在做 MFP／OTB 测试，拟以 FY27 真实数据校验业务逻辑；港澳及海外数据测试计划当日完成，AP 预计 12/18 开测，12/31 为上下两路 OTB 核对的关键节点，1 月拟推进贯通 UAT。均按会中计划记录。

前版记录：版本：v117 · 2026-12-01。按新版 UAT 台账及 12/3 三方会议程补录进展，保留当日上午会议口径和前版议程作历史记录。

## 12 月 1 日｜Planning Tool 一期 UAT 下午复核

- **六份脚本的 Issue Log 共 31 条。** Topline & Foundation 13 条、库存／OTB 7 条、费用 7 条、BS／CF 2 条、P&L 1 条、集团合并／NOP→NP 1 条。原表标记 **27 条 Fixed、3 条 Pending Review、1 条 On-Going**。31 条含与 General-1 重复记录的 Zoe-2，CAPEX 另行跟踪。给 Ivy 和 Lydia 的汇总页在该范围内评估为 0 项 Critical／High 阻塞。上午会议提到的 7 份脚本、3 份全部修复是另一口径和时间点；整体正式签收、部署和上线仍须分别核证。[12/1 UAT 问题汇总](https://chatgpt.com/library?file_id=libfile_fde3_f-ec3899b764808191961c90023c428859_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **General-1 库存周转成本。** 上午讨论了从 P&L 取成本再补调整、直接上传库存周转用 COGS 两条路径。最新版库存脚本所载 Vicky 的 CTF Note 明确写明，她与 Elsie 讨论后允许用户直接上传库存 COGS。备注没有独立时间戳，同一问题行仍保留待确认的备注，状态为 On-Going。现按书面方向跟进配置、Warehouse 周转引用与成本上卷防重、按市场复测及关单。内地纯货品成本与含税及其他调整的 P&L COGS 继续分开跟踪，其他市场以各自确认口径为准。[库存／OTB 原脚本](https://chatgpt.com/library?file_id=libfile_fde3_f-a78a1758403481918989e8a3d15cede7_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11 点专题逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8d5385560dd48191a174a43e5aa19302_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **三条待复核及一项书面验证。** General-2 已有金价影响的 COGS 调整行，拟限集团或特定层级，显示范围待业务确认。Yetta-1 的 P&L 100K 分段展示仍待评估报表能否接受平铺及复杂度。陆卓君的 09 OTB 分组因公式需要同级账户，平铺方案待用户复核。Jay 在 BS／CF 脚本记录已用「[UAT Base] FY27 6+6 V1」验证 Currency Realignment 在集团呈现、CN／HKMO 不呈现。签收前继续核对各提报人的接受结果，按未结事项和责任人跟进。[Topline 原脚本](https://chatgpt.com/library?file_id=libfile_fde3_f-4848da9f537881918401eaaeb29c93ca_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [BS／CF 原脚本](https://chatgpt.com/library?file_id=libfile_fde3_f-2e7443f2647881918fc3e5b2f3f65828_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 12 月 1 日｜12/3 三方会新版双语工作簿

- **议程仍为 12/3 14:00–18:00，八个半小时段。** 新版有四个页签，新增双语术语表，含 47 条。第一场 14:00–16:00 用 A–P 列对齐流程、边界、I/O 和供收方。M 列意臣 8 条、N 列 Novus 11 条，均已挂到对应流程节点，O 列 o9 问题仍待补。第二场 16:00–18:00 用 Q–Z 列对齐粒度及主数据、财历、定义及币种、接口，以及各方签认。实际结论和签认待会上与会后记录。[12/3 新版双语工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-8ce5a5af5a4081919a78e3f144ec748a_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **前版差异以新版为准。** 中英清单均列 34 行，已去掉旧英文版单列的 AP (TBC) 和 8.1 的可选 AP 输入，意臣对 8.1 的 AP 依赖问题仍保留待澄清。1.2 的英文数据提供方由 Power BI 改为 Data Lake，中英一致。1.1 的 ICC 参与方也已对齐。11.2 Collection RSV 的来源及分配方式待确认，涉及 o9 拆分、AI SF 输出及 Planning Tool 目前缺少系列粒度的限制。12/8 接续跟踪版本与错峰议题。[新版及问题映射](https://chatgpt.com/library?file_id=libfile_fde3_f-8ce5a5af5a4081919a78e3f144ec748a_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **实际内发与待发送材料。** 11/30 18:40 的邮件截图显示 Sampson 已将 Final_V2 议程草稿和目标流程图发给 Ivy、Elsie 征求意见，抄送 Vivian。Vivian 在 Teams 同意以草稿身份供 ICC 相关同事审阅，并拟在 12/2 上午走查后发供应商。12/1 的转发邮件记录 Ivy 要求加术语表，Vivian 要求把两家供应商的问题挂到流程节点并标记提出方，最新工作簿已纳入。新版供应商发放、各方出席及签认待核。[11/30 内部发送邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-582553258a3081918a51b661eac726a3_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Vivian 的 Teams 要求](https://chatgpt.com/library?file_id=libfile_fde3_f-bc727894f4dc81919562ce1418a83e08_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [12/1 修订要求](https://chatgpt.com/library?file_id=libfile_fde3_f-a29a650166448191a10693bdc80d193f_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v116 · 2026-12-01。补录 FP&A 为 Karen 准备预算及月度滚动预测报表的 Excel 格式要求、样板交接及库存待办。

## 12月1日｜Planning Tool 四份报表对接 Karen 的 Excel 审阅格式

Vivian 与 Ivy 对齐后，请 Frank（周帮云）参考此前协助 Aaron、Yetta 建立 CFO Scorecard 取数链接和格式的做法，将 Planning Tool 的 P&L、资产负债表、现金流量表和库存报表导出结果链接至 Karen 惯用的 Excel 版式。按 Vivian 邮件，系统已有四份报表及所需内容，下载后仍缺少合计行加粗、着色等展示格式。目标是让 FP&A 在 2027 年 1 月 FY28 预算提交时，下载或刷新即可得到预设版式。Aaron 另说明，每月都要向 Karen 提交滚动预测 Excel，希望系统下载后几分钟内即可备妥；实际用时及刷新效果待验证。

| 报表 | 已交给 Frank 的资料 | 状态 |
|---|---|---|
| P&L | Vivian 提供系统导出样例 `Rolling_Forecast_P&L_(M)_-_Download.xlsx`。Aaron 提供 `FY27 Group Rolling Forecast 7+5F v10 breaklink.xlsb` 作为 Karen 审阅的定稿样板。 | 原始导出及目标样板已提供。因 P&L 数据保密，Aaron 在发送定稿的该次回复中暂时移除 Dennis。 |
| 资产负债表 | Vivian 和 Jay 的附件均名为 `Balance_Sheet_Comparison.xlsx`。Vivian 提供系统导出，Jay 的最新格式另含 `Balance Sheet` 工作表。 | 两份同名文件用途不同，按发件人区分。 |
| 现金流量表 | Vivian 和 Jay 的附件均名为 `Cashflow_Comparison.xlsx`。Vivian 提供系统导出，Jay 的最新格式另含 `HKMO Cashflow forecast` 工作表。 | 对照格式以 Jay 回复为准。 |
| 库存 | Vivian 已明确纳入四表范围。三封邮件中尚未见独立的库存系统导出样例或 Karen 审阅样板。 | 库存样板提供人及交接待确认。 |

Vivian 请 Aaron、Jay 提供最新版式，并请 Frank 搭建链接。Sampson 在该邮件串为抄送。三封邮件仅确认需求及上述样板交接，Frank 搭建和验证的完成情况待确认。

邮件依据：[Vivian 的要求及三份系统导出](https://chatgpt.com/library?file_id=libfile_fde3_f-94347ed3d85881918cb04dd5091a4a51_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Aaron 的 7+5F P&L 定稿](https://chatgpt.com/library?file_id=libfile_fde3_f-c6271b8dcc308191ac56088cc236a1a2_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Jay 的资产负债表及现金流量表格式](https://chatgpt.com/library?file_id=libfile_fde3_f-9b2885eeeda88191bc12e7889e050680_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v115 · 2026-12-01。补录 Ivy、Aaron 等对 FY27 9+3 业务演练的分工、盲改与对账步骤，以及 8+4 初版和 9+3 实际化的区别。

## 12月1日下午｜FY27 9+3：Aaron 按真实申报组织 Dry Run，Sampson 配合盲改测试

[14:03–14:53 会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-96a35da1c464819184aabed3d0d44466_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [原录音（93）](https://chatgpt.com/library?file_id=libfile_fde3_f-b5e70ecc5f788191b4e91586eeaee601_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [上午 09:15 修订排期](https://chatgpt.com/library?file_id=libfile_fde3_f-6ca06dec8de08191bdf02f09003dac46_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本次走查补的是每一步“谁做完、通知谁、交出哪个版本、多久做完”；排期继续沿用 12/21、12/22、12/29。会上示例的 Topline 下午4点、P&L 翌日中午不是正式截止时间；个人到场按逐项安排跟进。

**谁带演练，如何交接（00:30–12:30、16:11–17:39、40:18–40:49）。** Ivy 休假期间由 Aaron 站在集团 FP&A 角度跑完整申报。Aaron 提供汇率、金价假设，Vivian／Sampson 以管理员身份开版；Aaron 排各步截止时间，在 Teams 群说明版本、谁可开始、谁已完成、更正时暂停或重做哪些步骤。可由 Sampson 建群。市场先交 Topline，Aaron 从系统导出 RSV、ASP、销量，对照原来交 Caroline 的 Excel，实测是否能按市场及时提供 OTB 用数；若慢或需要大量拼表，再找 Vivian／Sampson／Dennis 核按市场导出或专用报表。集团 P&L 对回手头 9+3 后，通知 OTB、库存及 BS／CF 同事使用哪一版；库存完成后通知 Jay 等人完成依赖库存的现金流工作，独立步骤可先做。把相关人纳入消息流，不代表其各演练日均能出席。若数不符，由 Aaron 追查并让相关市场更正、重传。

**Sampson 的盲改测试（13:11–16:45、22:00–23:50、31:38–34:55）。** Ivy 收回先指定“三月加100万”的示例。保留基线 V1A；Sampson 私下请 Rita 自选市场／货类／月份，改一笔数，不透露改了哪里或多少。保留改后 V1B，Aaron 自己对比、下钻，向群里报出具体差异，再请 Rita 还原；保存 V1C，以 V1C 对 V1A 确认差异归零，不删除 V1B。分别记录改数、重新合并、找到差异、还原和复核的用时，与 Excel 流程对照。再检验最终版如何锁定、锁前锁后关键指标是否一致，并核对 Topline 增长、NOP、NP 与原底稿。会上提及上次 AOP 约65版是 Ivy 的历史例子；数分钟、20分钟或一小时几版都是待验证的效率假设，不能作为已达成结果。

**报表与审批（19:14–21:35、25:00–28:30、34:55–35:36）。** 库存团队操作时，Aaron 可并行生成集团 CFO Scorecard，记录从导出到形成可交付报表的实耗，对照 Dennis 口述约10分钟；核最新与上次预测的差额、方向、百分比、单位和格式。试出与 P&L 同版的 Excel，放到共享盘供管理层材料／PPT 使用。Aaron 向 Dennis 核如何准备历史汇率并将两期折为同一汇率，以系统验证恒定汇率 RSV 增长（FY27/FY28 为示例）；若市场变动重大，亦试 NOP-to-NP 重传的影响。一期 Topline 线下测算后上传，不能假定改金价即可在 sandbox 自动重算销售。走查图区分 Ivy、Karen 和最终管理层评审；模拟审批可口头或邮件，建议邮件留证，不据此要求管理层在系统点击或认定已批准。

**培训、休假与上线支持（00:00、18:08–19:14、29:00–31:20、35:36–37:05、42:02–43:33）。** Vivian 本周向参与人及主管说明 UAT 后排期、目的、行动和联系人，并安排答疑说明。Novus 负责系统教学及虚拟 Office Hours，不把授课转给 Yetta 或其他财务同事；Sampson 的现场配合、Aaron 的业务交接与供应商培训职责分开。把难测步骤排在供应商在线时段；会上下午2–5时为例子。Vivian 与 Novus 协商正式提交关键日的晚间 hypercare、由谁待命及何时结束，未承诺每天到午夜。香港本次讨论的上传岗位只有一个许可，由 Vivian 请 Anthony 确定能参加培训和演练的人选；Ben 是建议，Wilson 的休假需核实，Kitty 亦曾被讨论，未定人。这不等于推翻上午分模块排期。Dry Run 有问题须及时上报并决定是否上线，Excel 是必要时的备选。

**“初版 9+3”与实际化（37:05–39:41）。** 管理层惯称的初版 9+3 在12月实际数未齐时，实质为 **8个月实际＋4个月预测**。讨论做法是锁定初版，1月取得12月实际后复制版本、只替换该月，形成正式 **9个月实际＋3个月预测**；其余预测原则上沿用，金价大幅变动时另评估。版本名称、实际化配置和操作留待落实。12月演练不能据此证明1月实际化已完成。

证据说明：以上时间为逐字稿段落定位。配套录音长 49分18秒；已另行转写抽核培训责任、版本实际化及散会段落，约44分39秒道别后未辨认出新的业务结论。未将零散误转写当作指派或决定。

前版记录：版本：v114 · 2026-12-01。补录 Planning Tool UAT 签收与培训周会、库存周转成本专题；区分上午修复汇报与后续新发现的成本口径及待确认方案。

## 12月1日｜Planning Tool UAT、培训、Dry Run及周转成本口径

依据两份带时间戳逐字稿，分别标注 **09:59–10:51**、**11:00–11:26**（北京时间）。文件名虽为“智能纪要”，正文均为逐字稿，无独立总结。配套录音（92）长 **51分35.14秒**，与首份末条51:29相符；录音（91）长 **25分41.76秒**，与第二份末条25:32相符，两份音频均可完整解码。本轮业务核对基于逐字稿，录音核了时长及对应关系，未独立逐句听校。自动转写的地点标签不作为会议地点。

### UAT：12月1日晨会尚未正式签收

| 事项 | 本次记录及跟进 |
|---|---|
| 进展口径（02:01–03:10、36:00–36:47） | Dennis 口述 **7份 UAT script 中3份 fully fixed**，部分用户尚未进系统复测。这个统计不是3/7已签收或完整通过率。Sampson 汇报 Ben、Jin Xin、Yetta 及 CAPEX 已 OK，其中最初说“Rita OK”立即更正为 **Yetta**；Rita仍在催办。晨会明确当时不能完成整体签收，待当日日终复测及逐人确认后更新。 |
| 待确认人员（08:02–10:25） | 跟进 **Vicky、Jay、Rita、沈娜、Zoe**，并由 Elsie 协助催库存／OTB相关人员。Jay回复拟当日完成，不能记已完成；“只剩Vicky”当场被纠正。元凤相关反馈与11点专题会的后续确认合读，未因此关闭所有Inventory问题。 |
| 两项较重要的逻辑问题（04:33–08:02） | Dennis将库存周转COGS与BS／CF的 **Currency Realignment** 列作相对关键／高优先级事项，称已修复，其余多为显示及排序。汇兑例子为期初1,000保持1,000，汇差5独立列示，CN无汇兑时为0；仅为说明例子。库存修复沿11/27与Elsie讨论的逻辑，但**11点专题会又识别成本来源差异**，见下节。供应商修复汇报与业务复测、问题关单及整体签收各自留证，未据口头critical/minor替换既有正式分级和准入标准。 |
| 签收前的汇总及短会（37:01–40:47） | 汇总 **UAT期间、发现问题、关键／一般问题数量、已修复与待办、用户复测确认及下一步**。本周拟安排简短regroup，邀请提出关键问题的用户说明是否已接受解决结果；周四只是会议中建议的时间。整理事实向 **Karen、Patrick** 通报，再向Novus给出正式签收。当前未有该汇总、会议或正式签收完成证据。 |

**对 Vivian／Sampson 的沟通要求（30:15–36:47）。** Ivy指出Vicky、Zoe等仍不清楚要复核什么及如何确认，要求主动把每个人的待办、截止时间与下一步讲清楚。邮件已发不能替代对方理解和执行；缺席者也须收到简明会议记录。Dry Run前应开说明会，避免用户等待指示而未操作。此为具体工作反馈，不扩展为对人员性格或动机的判断。

### 培训、环境与上线准备

| 日期／安排 | 负责人、内容及状态 |
|---|---|
| **12/7（下周一）日终** | Dennis承诺发 **training outline** 供Ivy先审，确认内容后继续准备手册及首稿。手册截图在UAT修复和布局稳定后、生产部署期间制作。内容包括Levels／组织层级、Dimension与Account、登录、模板及数据导入、报表、UAT常见问答。（10:25–13:02、25:58–26:44） |
| **12/18培训** | Ivy建议约30分钟共同基础，再按P&L、库存／OTB、BS／CF等职责分段；各段时长和人员仍需确定。Vivian／Sampson整理名单，Ivy协调各主管确保当天在岗用户参与。培训需有录制及可复用材料，不能把无人参加的模块自动视作已覆盖。（13:02–15:05） |
| 生产环境与SSO | 计划在生产环境开**独立训练版本**、限定用户访问训练版，上线时锁训练版并开放正式版。生产就绪即配置SSO，由Vivian／Sampson等先验证登录，并预留约1–2天测试。Dennis与Issac核部署、SSO配置及测试所需时间；未证明环境或SSO已完成。（19:44–23:11） |
| 部署提前期及测试环境 | Dennis说明复制开发模型至生产实例预留 **4–7个工作日**，常见约3–4个；会上“47天”被当场更正，且须考虑队列和节假日。UAT／开发环境约90天、可申请延长或另建sandbox，为供应商说明，实际起算、保留期及延期状态待确认。开发环境仅作必要时的培训备选，存在账号密码及清理限制。（21:40–25:39） |
| **12月最后一周定向补训** | Ivy要求在1月预算高峰前解决用户不会操作的问题。Sampson在Dry Run识别困难用户，判断是否安排必须参加的定向辅导，并与Dennis协调。最初约30分钟统一Q&A的建议，经讨论允许灵活约时、按人按问题辅导；未定一个所有人必到的固定场次。（15:33–19:44） |
| **12/31正式Go-live公告目标** | 前提是12/29演练结果可接受、培训与补训、主数据等准备完成。需正式邮件记录上线并通知相关FP&A／ICC人员。此为条件性沟通计划，不是已批准上线或已发公告。（41:52–43:35） |

### Dry Run与用户准备的增量

- **继续按12/21、12/22、12/29工作排期准备。** 让终端用户亲自上传初版FY27 9+3，既熟悉1月操作，也建立FY28预算比较基准。Vivian已向Flora核Winnie，会上称她21／22日应在岗；Sampson带Winnie完成国际相关上传。Aaron代Yetta做集团合并及A&P／Professional Fee。Jay、Vicky的21／22日休假使集团工作重点放29日；CAPEX提早准备和开始，以便获得支援。会议笼统说集团工作在29日，**不据此撤销09:15邮件中Topline集团22／29日及Aaron可22日起、最晚29日完成P&L的细分窗口**，最终按逐项排期协调。（27:08–30:15）
- **本周拟开约30分钟用户说明会。** 说明演练目的、各人任务、注意事项、截止时间及Novus虚拟Office Hours。Vivian／Sampson先向用户提出时段并核可用性，再交Dennis安排支援。Ivy建议一天上午、一天下午交错，**29日支援优先下午**，让休假返岗者先操作；具体时段未定。（30:15–33:19）
- **CAPEX继续重点跟进使用理解。** 伍琦参加前期设计，但实际测试的唐金科、胡靖若未参加部分demo／设计；前轮澄清已帮助理解一期用途，多数新增需求属二期记录。Dry Run期间继续观察、准备适配上传格式，不能以“解释过”代替实际操作。（44:00–46:36）
- **权限及SSO用户清单。** Vivian／Sampson列管理员；其他用户补全姓名、email、模块和市场scope，交Dennis配置。Frank拟有all modules并参与Dry Run。SSO用户识别采用email，最终访问控制仍按名单及配置验证。会上口述20个license、尚余3个，属于当时规划快照。（46:36–47:35、49:31–50:31）
- **CFO Scorecard验证效率。** Dennis估计顺畅时从下载至放入现有模型约5–6分钟，单下载约30–40秒；Ivy以约 **10分钟**作为Dry Run应检验的预期，关注合并后能否快速出表。应记录实际耗时及错误，不把口头估计写成已测性能或正式SLA。（47:35–49:09）

### 11点专题：周转成本来源与仓库计算仍需确认

**关键变化。** 上午Dennis称周转COGS逻辑已修。随后Vicky、沈娜等核实：**内地周转使用Rita提供的纯货品cost；预算团队在此基础上加入税金及其他调整后形成P&L COGS，两版不能直接等同。** 因而11/27的General-1处理及上午汇报，不能替代这次新增口径的确认和复测。（09:47–12:44）

| 议题 | 本次澄清、候选方案及责任 |
|---|---|
| 实际／预测上传与局部UAT确认（01:43–03:08） | 元凤询问实际月同时上传金重和金额、预测月上传重量由系统价格计算金额，Dennis答可以；主持人请更新相应UAT状态为Fixed。原转写把相关词记为“品众／竞价”，结合上下文理解为金重／金价，具体字段仍按模板核。另提“陈杰的问题暂时处理不了”、数字并非两者相加，所指问题未展开，保留待核；不扩成整个Inventory／OTB已签收。 |
| 成本来源（09:47–13:29） | 沈娜说明内地一直使用Rita的纯货品cost；交预算团队后加入税金等调整，导致集团P&L COGS不同。港澳／国际是否有跨市场交易或其他调整须分别核，不能默认全部市场成本口径一致。 |
| **两条候选路径，均未定案**（13:11–20:58、23:26） | A：从P&L取COGS，在库存侧补调整；B：直接上传已经核好的纯货品COGS。Dennis倾向若正确总数已有，直接上传可减少另算差额的工作，除非差额本身有分析用途；沈娜指出预算调整过程复杂，计算差额未必由Rita负责。**Vicky等Elsie确认后在群内回复**，未决定采用直接上传。 |
| Warehouse与上卷（03:19–07:43、21:03–25:19） | 讨论现状是Retail引用Wholesale COGS，Warehouse借Market Total，电商和钟表取相应COGS。把市场成本再放入仓库参与上卷会重复，需要将“可加总的COGS”和“仓库周转使用的引用值”分开。沈娜建议仓库不重复记入汇总成本，只在周转公式引用合适成本；Dennis检查能否用单独项目／计算逻辑实现，尽量不增加用户操作，**只改仓库取数逻辑、不改动汇总COGS**。这是待验证实现方向，未完成配置。 |
| 操作提醒（07:59–09:38） | 沈娜反馈Excel存储单位为元、显示为百万，粘贴后出现按显示值取得而不完整的情况。Dennis建议粘贴前把单位和小数显示调到要导入的格式，并核结果；保留为本次操作问题，不扩成所有导入途径的系统通则。 |

**范围与公式继续待核。** Vicky在05:17提出加盟批发成本是否应进入所讨论周转的疑问，具体对象及层级未完整确认，不能套用于DSC整体周转而统一扣减加盟批发。15:09“暂不算Warehouse周转”只是简化设想，结尾仍在研究仓库周转逻辑。沈娜25:01提到有时用总COGS减电商作为中央仓引用，是个案做法，非各市场统一公式。两份材料没有新定周转按天／月、平均或期末库存、期间及年化参数；900等数字保留为解释例子。主持人未自报姓名，不仅凭协调动作指定为Sampson。

**接续待办。** Vivian／Sampson明确逐人复测任务、收回确认并准备UAT汇总和regroup；Dennis于12/7交培训大纲，并与Issac核生产及SSO提前期；Vivian／Sampson核用户清单、安排Dry Run说明和支援时段；Sampson跟进Winnie操作及困难用户补训；Vicky向Elsie确认COGS路径，Dennis验证仓库计算实现后再复测。

**来源：**[UAT签收与培训逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-f2b3d750cfdc8191bce211785fb2f90f_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [对应录音92](https://chatgpt.com/library?file_id=libfile_fde3_f-140c9ffb346c8191b70515f1b34c1caa_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [周转成本取值逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8d5385560dd48191a174a43e5aa19302_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [对应录音91](https://chatgpt.com/library?file_id=libfile_fde3_f-c99b533457788191ab3d0d1ae37fd086_15583dc88e508191963b6ed2390f4d47&account_id=personal)。


前版记录：版本：v113 · 2026-12-01。补录 12/3 三方会筹备、新一版 9+3 讲解稿、Planning Tool 导入维度和 AI SF 需求台账。既有签认、排期及历史统计按原日期保留。

## 11 月 30 日至 12 月 1 日｜跨项目接续记录

### 12/3 三方会｜按交接顺序推进

- **前两个小时对齐流程和责任。** 开场拟由 CTF 用 10–15 分钟交代 AI SF、Planning Tool 和 DSC／o9 的目标与边界，供应商补充，Sampson 带表，ICC 协助识别技术依赖。先按 A–M 列核对端到端流程、上下游系统、输入输出、数据提供方和接收方。AI SF Actuals 的会前讨论以 Data Lake 为来源，Power BI 用于展示和复核，也可接收输出，接口仍待各方确认。遇到来源或技术问题，记录负责人和跟进动作，继续处理可确定的交接。[11/30 筹备会转写](https://chatgpt.com/library?file_id=libfile_fde3_f-b41308b266a48191ab3679e23870b53b_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **后两个小时确认数据规格。** 按 N–W 列讨论粒度、时间日历、定义、接口和传输频率。命名、版本、联测与 UAT、前置时间拟留待 12/8。候补时段仍待确认。新版三页 Excel 按 12/3 14:00–18:00 划分八个半小时段，含总览和中英文核对表。英文 AP (TBC) 单列与中文表行列、11.2 收集节点和非内地负责人、Shared Calendar Mapping 的中英文摘要需统一。双方工作表均以 34 项计算进度，签认栏待填。[11/30 最终排版工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-533448f00ed48191b4430b488bcdc0d4_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **会前审阅顺序。** Vivian 请 Sampson 先发方向和工作模板给 Ivy、Elsie 预审，再按反馈补齐供应商问题并安排传阅。筹备会还提出先给 Bo Gor、Jun Yeh 预览，拟 12/2 上午内部复核后发供应商。发送和签认以之后的邮件或会邀为准。11 项 Novus 与 8 项意臣提问沿用下节清单。[Vivian 会后交代](https://chatgpt.com/library?file_id=libfile_fde3_f-afb2e62a2ce881919db74cfe1586d7bf_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### Planning Tool｜9+3 讲解稿与维度导入

- **给 Ivy 的 9+3 讲解按六阶段准备。** 冻结月结实际、汇率、金价等假设并发 V1a；市场 Topline 依次走 Ivy 的 V1、Karen 的 V2 评审；V2→V3 开放其他填报；锁定市场输入，按获批范围处理集团调整；先完成 NOP→NP，再交 Karen 审 V4 完整 P&L；V5 供 CEO／VC 审阅，关闭反馈后锁定唯一 Final，同版本同期间出报及作为 FY28 比较参考。市场修订按范围解锁、重跑、重锁和再汇总，集团抵销按授权在市场锁定状态下处理。V1–V5 为讲解示例。请 Ivy 确认 CEO／VC 提前看 Topline 的触发条件及谁授权管理员锁 Final，Dennis 需复核开店承接、市场自锁和指定范围重开的可行性。以上为讲解及待确认事项。[11/30 中英讲解稿](https://chatgpt.com/library?file_id=libfile_fde3_f-9c17ffded39c8191bd519b81db79a489_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **Workday 的 Level、Department、Cost Center 粒度待内部确认。** 内地 9+3 预测当前可提供六个 Level 总额，CAPEX 可到 Cost Center 并希望用统一映射上卷。零售与后台可出现相同的 East 显示值，需按 Level 代码区分。仅按 Level 上传、Department 和 Cost Center 留空、按 Cost Center 父级派生 Department 都是待验证做法，需由 Dennis 与相关团队复核必填校验、层级和共享映射。Sampson 拟向 Vivian 同步并安排后续确认，11/25 已确认的 18 个 Department 编码继续沿用。[11/30 导入讨论](https://chatgpt.com/library?file_id=libfile_fde3_f-db7a9e5f8ca48191afc2cd0ebf705ef1_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### AI SF｜需求及业务规则

- **11/30 台账现有 SF001–SF032 共 32 项。** 28 项待澄清、2 项待确认、1 项已确认、1 项暂缓。新增 SF032／BR032 为会员 What-if。按 Ivy 意见放至上线后或二期，蓝图保留 CRM 和会员分群的扩展设计，待数据和分析能力成熟后确认假设、验收及交付日期。11/27 历史台账的 31 项为该日快照。[需求主表](https://chatgpt.com/library?file_id=libfile_fde3_f-9f23916213e081918101374ba3b27560_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [业务规则](https://chatgpt.com/library?file_id=libfile_fde3_f-e9da69f61e4c8191b2ec4932d6cae708_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v112 · 2026-12-01。补录 Novus 的参会安排与 11 项会前问题、意臣的 8 项会前问题，明确需在三方会核实的业务及技术分歧。

## 12月1日｜Novus、意臣三系统会前问题与参会回复

本节按两封原始 MSG 的正文、时间属性及引用链更新，时间均为北京时间。Novus 的邮件发于 **11月30日15:56**；意臣初稿发于 **12月1日00:30**，**09:07**按要求重排为含 Systems Concerned、Raised By 的格式，8 项问题内容保持一致。按 **Novus 11 项＋意臣 8 项，共19条供应商提问记录**收录；其中存在重叠主题，意臣的两版不重复计数。

### 会前准备状态

- **Novus 已给出参会安排**：Dennis 表示 **Andy 与 Dennis 参加这些场次，Issac Lau 参加技术相关场次，提供系统集成意见**。邮件未细分 Issac 的日期／时段，也不证明三人均参加两天下午全程；Novus 的人员回复已有证据，正式外部日历补邀状态另核。原 HKD 40,000 报价按单人参会计费的商业条件继续独立保留，本邮件未变更计费人数或费用。
- **两家问题清单已收到**：Novus 回复给 Sampson、Vivian，并把 Issac、Andy 列为收件人；意臣发送 Vivian、Sampson、黎新洪、孙方雨，抄送 Elsie。需按原安排汇总并于 **12月2日**向 CTF 及三家统一分享。当前两封邮件没有 o9 的问题清单、全体名单收齐或汇总已发的证据，也没有对每议题两小时是否充足作明确答复。
- **材料形态**：问题均在邮件正文。Novus 仅附签名 PNG，意臣无附件；不另记为 Excel 清单或新版流程图。以下编号采用本节的 N01–N11、Y01–Y08 便于引用，并非供应商新增编号。

### Novus：11项问题及建议（原表1–11）

| 索引 | 原邮件问题／建议 | 对应系统及记忆口径 |
|---|---|---|
| N01 | AI SF 原数为店×周，Adaptive 按片区×月；Novus 说明 4-4-5 财历不在本次范围，询问能否由 AI SF 先汇总至各自然月再传入。 | AI SF／PT。周月转换责任及跨月周规则待定。保留 Novus 的范围说明，不扩大为 CTF、DSC 全部不用 4-4-5。 |
| N02 | 是否使用与 Adaptive model sheets 兼容的扁平结构；Novus 提及最多 **500,000行**，要求核 AI SF 最大输出结构及行数是否适用。 | AI SF／PT。50万是 Novus 在本邮件提出的容量约束，需按实际模型、版本和导入方式验证；不能据此推定项目数据已经超限。 |
| N03 | AI SF 的计划维度是否只有 Store、Category，还是还含其他维度。 | AI SF／PT。需完整维度及粒度清单，与图中 Driver、District、Month、Version 分别对齐。 |
| N04 | 传入 PT 的 accounts／measures 是否含 RSV、ASP、Quantity 及哪些其他指标。 | AI SF／PT。示例字段不是已签认的完整接口字典。 |
| N05 | PT 回 AI SF 的调整差额数据结构和版本标签如何定义，如 V01a、V01b。 | PT→AI SF。保留示例命名，与已有正式版、基线和调整轮次规则共同核实，不以示例替代最终标准。 |
| N06 | Adaptive 与 AI SF 的导入／导出采用固定 scheduler，还是经 API／直接操作手动触发；DSC 的导出能否手动触发也须问。 | AI SF／PT／DSC。须区分业务批准后可发布、技术触发方式和实际传输完成。 |
| N07 | CTF 详细审批是否只需审阅，还是必须明确点击／签核后才能放行数据。 | CTF 业务审批。Sonia／Kent 批准最终版的既定原则保留，待落实具体操作、状态和放行条件。 |
| N08 | DSC 是否维护版本，PT 回给 DSC 的数字是否也需带版本标签。 | PT／DSC。原 Topic 写“Inbound Data Structure from O9”，问题正文同时问 PT→DSC，需按标题与正文所指对象、流向核清，不能只按标题归类。 |
| N09 | PT 发给 DSC 的数值应为调整差额还是完整金额。 | PT→DSC。与 PT→AI SF 的调整差额接口分别定义。 |
| N10 | DSC、AI SF 的 Level／组织结构是否与 Adaptive 当前版本一致；若不同需 ETL。Novus 建议映射转换放在 Adaptive 外，因规则可能变化且多系统共用，Adaptive 并非 ETL 工具。 | AI SF／DSC／PT／ETL。外置转换是 Novus 建议；实际权威主数据、映射表、运行平台及维护人由 ICC 牵头共同确定。 |
| N11 | 质疑流程图 **10.3** 再从 AI SF 接收 final trendline 的必要性：Novus 理解 PT 已把最终趋势传 AI SF 拆店，似乎无需再次接回。 | AI SF→PT。记录为对设计理由的提问；10.3 尚未取消，须结合门店／周度调整、货类拆分后的最终结果、COGS及对账用途解释。 |

### 意臣／Yechtech：8项问题（原表1–8）

| 索引 | 原邮件问题 | 对应系统及记忆口径 |
|---|---|---|
| Y01 | 开店、关店、翻新主数据（①.1.1）的唯一权威源是什么，怎样同步至 AI SF，采用 push／pull／事件驱动及多长延迟。 | AI SF／Store Master Data（iStore）／o9。表中提及 iStore，不等于此邮件已选定最终权威源或同步路径。 |
| Y02 | AI SF 的 **M2 门店分配模型引用 DSC 生成的 AP**，但目标流程图未画此流向，哪份材料作为基准。 | AI SF／DSC。与先前 AP 可售货品输入的缺口衔接，须在共同流程基准和接口清单中确认。M2 指模型名称，勿混同审批 Gate 2。 |
| Y03 | PT 按 Month×District 回传的 delta（⑦），接口是 full load 还是 delta only。 | PT→AI SF。业务上的“财务调整差额”与技术上的“全量／增量加载”是两层问题；需分别定义覆盖范围、替换、删除、更正及重传规则。 |
| Y04 | AI SF 将店×周数据汇总为 **driver×Category×District×Month**（5.1）后，PT 怎样消费这些数据。 | AI SF／PT。结合 N01–N04 核接收模型、维度、指标、周月转换及数据量。 |
| Y05 | FP&A 是否在 driver×category×district×month（6.1）手工调整；若如此，AI SF What-if 在哪些情景使用。 | PT／AI SF。独立 What-if 及最终批准版下发原则保留，进一步说明模型重算、财务调整、使用场景及过渡期入口。 |
| Y06 | PT 是否在 o9 平台之外部署；若是，采用何种集成模式交换数据。 | PT／o9 Platform。属于待澄清的部署及集成问题。 |
| Y07 | 以“o9 部署 Azure、CTF Data Lake 在本地”为提问前提，询问 AI SF 与 PBI 交换是否需要 gateway、如何使用。 | AI SF／PBI／Data Lake。部署位置是意臣问题中的前提，须由 ICC 核实，不能直接作为已确认架构；gateway 是否需要及用法均未定。 |
| Y08 | AI SF 与 DSC 均基于 o9，是否运行在不同 tenants。 | AI SF／DSC。与11/30 WBS会议的环境、数据迁移和 DSC UAT 影响问题共同跟进，邮件未确定共租户或独立租户方案。 |

### 与现有流程衔接的关键待决点

1. **先核 I/O 的业务含义。** 将 N05、N09、Y03 分开对应 PT→AI SF、PT→DSC，再分别写明业务差额／完整数、传输全量／增量、版本、审批和覆盖规则。不能因都出现 delta 就合为同一条规则。
2. **解释 10.3 的回传目的。** 现行图在 6.3 批准 Topline 后，AI SF 先拆店、再经 RGM／FP&A 调整与拆周拆货类，10.3 接收最终货类结果并计算 COGS。这是讨论 N11 的既有流程依据；需核后续是否改变 PT 所需的量、价、货类构成或金额，才能决定回传内容及是否可简化。Novus 所称“已回传最终趋势”的理解也要与图中⑦调整差额统一，尚不能据此删箭头。
3. **把共同缺口交回三方及 ICC。** 周月财历、维度和容量，AP→AI SF、主数据／ETL归属，以及 PT／PBI／Data Lake／o9 tenant 的路径均需共同确认。原有 ICC 牵头集成、Finance 提供业务输入和验证的分工继续适用。Gate 2 的 OTB／库存目标职责及其余图上 TBC 未被本轮问题清单关闭。

这些内容用于补充 **12/3 的流程、I/O、粒度、主数据与接口讨论**，版本及发布细节与 **12/8** 议题衔接。具体议程归属是据现行工作会目标的整理，最终时段和承接人仍按汇总议程确认。两家提交问题代表会前准备推进，不代表相关假设、产品限制或设计建议已获 CTF／三方批准。

**来源：**[Dennis／Novus会前问题及参会回复](https://chatgpt.com/library?file_id=libfile_fde3_f-8f8dbeb359b88191b163a43c6ffc58b3_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [韩慧／Yechtech会前问题及格式修订](https://chatgpt.com/library?file_id=libfile_fde3_f-050e0a8086608191897f7d42b4adc94b_15583dc88e508191963b6ed2390f4d47&account_id=personal)。


前版记录：版本：v111 · 2026-12-01。补录 AI SF 第3次项目周会、Sampson 排期反馈与意臣 WBS 3.0 逐表复核。

## 11月30日 AI Sales Forecast 周会纪要及 WBS 3.0 修订（12月1日收录）

韩慧于11月30日19:49及21:42（北京时间）分别发出第3次项目周会纪要和 WBS 修订。周会纪要无附件，记录会议09:30–10:00，原会邀预留09:30–10:30。v109 的09:43–09:56为已核录音转写片段。修订邮件内嵌《销售预测项目_详细WBS_20261130修订版.xlsx》，核对了中英文 WBS 和工作安排三个页签。[韩慧第3次周会纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-68331245bf548191923e04816413f44e_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [WBS 修订邮件及内嵌工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-91707da31eb4819184041c9b0d2f3014_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 第3次项目周会

- **计划管理。** 纪要列2027年1月5日需求确认、2月19日蓝图确认及2月26日设计确认为计划节点。管理层重点看大里程碑及业务反馈风险，双方 PM 跟进 WBS 明细。供应商拟本周定稿和分享，项目团队与新红、Sampson、Vivian 跟进。蓝图与设计存在并行工作，两次确认只隔一周。v109 记录 Ivy 建议多留一周的原话，现无额外缓冲或整版 WBS 获批证据。
- **评审方式。** 蓝图预审看草拟 UI、交互、业务录入路径及数据链路，可用模拟数据，便于 CTF 提早反馈。开发期每周或隔周复盘可见产物、主要里程碑、下一步交付及待解问题。业务、模型和数据各自的确认材料按 v109 要求落实。
- **o9 环境及数据。** 沟通通道已建立。现有 UAT 环境共用可能干扰其他工作，另建环境有数据前置。项目组、新红及方宇须与 Harry 等核可行方案、数据边界和开通时间，延误及时升级。数据不全、定义缺口、环境问题继续跟进，完成状态以后续开通、核对及使用回执为准。

### 11月30日晚修订的具体影响

11月29日18:48 Sampson 给意臣的四项意见为：1月5日需求签核与 FP&A 预算高峰冲突，需为 Ivy 正式确认留缓冲。具体设计可并行推进，涉及业务反馈的任务应在蓝图签认后收口。试运行和陪跑各自的三个月窗口须补足或澄清。全表要复核内地和香港假期，并并入新红意见。韩慧在11月30日晚回复中明确两项调整：以香港假期为由将首批部署从2027年9月16日移到17日，蓝图阶段的 `demo` 改称 `prototype`，用于展示初步设计和交互。韩慧拟在**12月2日周三 catch-up** 敲定终版，这是拟议评审目标。逐表比对11月29日版本发现，新版还补了前置任务及资源栏，集成推送和后段里程碑日期也有变化。

| 项目 | 新版工作簿内容及后续验证 |
|---|---|
| 需求、蓝图和设计 | WBS 第29、32–40行保留2027年1月5日需求收敛目标、1月11日首版蓝图和原型、2月19日蓝图确认及2月26日设计确认。整体数据架构、功能、模型、第三方集成设计第34–37行仍在1月25日结束，第38行文档编写及完善延至2月23日。开发拟3月1日启动。需要说明预算期需求评审留量、蓝图反馈能影响哪些并行任务，以及返工和复核缓冲。 |
| UAT、上线及验收 | UAT 仍列2027年6月25日–9月14日，9月14日确认上线就绪。第67–75行显示首批生产部署为**9月17日**，首批并行核对9月20日–10月25日，生产准确率监控9月20日–11月18日，陪跑完成与稳定确认顺延到**11月19日**，验收整理及移交11月22日–12月3日，最终验收评审12月6–7日，最终验收顺延到**12月8日**。总计划表由274改275个工作日，上线及陪跑阶段仍列55个工作日。 |
| 两个三个月及里程碑对应 | 按新版日期作条件检验，6月25日至9月14日相隔81个日历日。若从9月17日首批生产部署算，至11月19日陪跑完成相隔63天，至12月8日最终验收相隔82天。仍需明确试运行实际部署／考核起点、陪跑起点及各自的验收证据。三页附件不含前版「项目里程碑计划」，此前 M7 上线试运行与最终验收明细混用的问题尚待更新里程碑表。按11月29日评审报告继续跟进各节点、签核和付款条件。 |
| 中英表字段及环境依赖 | 前版已存在的第5–6行两语版任务标签对调仍在：中文版堡垒机为11/27–12/10、o9权限为11/30–12/9，英文版将相同日期分别放给 o9、堡垒机。第38行英文标题含2/15–2/26设计送审／确认，实际日期栏为1/13–2/23，中文版写设计文档编写及完善。第39行才对上2/15–2/26，前置任务栏仍空。新增资源列第65、66、71行中文版列CTF财务负责人，英文版列CTF业务负责人，涉及UAT签署、上线就绪及陪跑稳定确认。需用同一节点名、日期及签核责任核中英表，明确蓝图与最终设计之间的任务依赖。环境验证仍列12/11–24，开通与验证各自依实际回执。 |
| 双日历与三方会 | 韩慧说明其他香港假期多处于开发或 UAT 期间，并未调整。覆盖内地与香港的全表复核、跨假期任务的依赖及资源可用性待补证。工作安排页第15行仍写12月4日、8日，按当前外发会邀及会后书面口径采用**12月3日、12月8日**。详细 WBS 第20行集成推送由2026年12月14–18日提前至12月3–18日（5→12个工作日），是供应商调研／工作窗口，产出和依赖待核。第31行另列12月21–25日第三方集成对齐，继续分别跟进。 |

12月2日评审仍须处理三个月窗口及验收定义、设计依赖和缓冲、双市场日历、环境选项，以及中英计划一致性。WBS 3.0 记为当前供应商送审版。项目签核、上线承诺、三方接口签认及环境启用状态各自追踪。

前版记录：版本：v110 · 2026-12-01。补录 Vivian 发给 Dennis 与 Sampson 的 Planning Tool 一期 FY27 9+3 Dry Run 最新排期和拟议分工，并对照此前出勤记录。

## 12月1日｜Planning Tool 一期 Dry Run 邮件排期及人员更新

Vivian 于 12 月 1 日 08:44 发出排期，09:15 回复微调负责人及候选人（北京时间／香港时间）。以下排期和分工以 09:15 回复内嵌表为准；08:44 原表保留为历史对照。邮件列出 12 月 21、22、29 日三个演练日。[Vivian 的排期邮件及修订表](https://chatgpt.com/library?file_id=libfile_fde3_f-6ca06dec8de08191bdf02f09003dac46_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 工作流 | 最新邮件安排 |
|---|---|
| Topline | 12/21 做市场；CN 为 Rita，HKM 由 Zoe 带新同事，ID 更新为 Sampson／Winnie，由 Sampson 带 Winnie 操作。12/22 和 12/29 均列集团合并，由 Aaron 代 Yetta。 |
| P&L 与费用 | 12/21 做市场 SG&A 及 P&L；HKM 为 Ben，CN 为 Jin Xin，ID 由 Sampson 带 Winnie 操作。Aaron 12/21 代 Yetta 做 A&P 和 Professional Fee 费用模板，负责人栏明确列为 Aaron。考虑 Aaron 未参与该轮 UAT，Vivian 建议集团 P&L 合并由他 12/22 开始、最晚 12/29 完成。 |
| 库存与 OTB | 新增沈娜（Shen Na）负责 CN 市场库存，Zoe 负责 HKM。市场库存和陆卓君负责的 OTB 按文字排期可在 12/21 或 12/22，右侧日期栏仅在 21 日标出市场库存。集团库存 12/29，拟由 Vicky 负责，Elsie 协调。 |
| 合并／资产负债表及现金流 | 修订表将 Jay 列为 12/29 的 BS／CF 承接人，原表列为当日候选。 |
| CAPEX | 伍琦、唐金科、胡靖若与 CAPEX 团队。修订表将原 12/21 执行更新为 12/21 开始、最晚 12/29 完成。右侧三个日期均标为 CAPEX 团队。 |

**出勤与时段。** 邮件内的负责人为 Vivian 的排期安排。邮件链未附参会人确认、具体 AM／PM、替补名单或 Novus 支援安排。沿用已知出勤约束至有更新：Rita 21 日仅部分时段；Ben 22 日建议预排在 15:00 前，香港办公时段待核，29 日休假；Jin Xin 21／22 日暂定，29 日可能缺席；Yetta、Arthur 三日均休假；Jay 29 日预计返岗，具体出席仍待本人确认；Vicky、Aaron、沈娜、Winnie 及 HKM 新同事的场次需落实。Zoe 和陆卓君在 11/25 出勤表列为三日可参加，具体场次待定。CAPEX 为团队执行窗口，表中未列三人的逐日出席确认。[11月25日逐人出勤记录](https://chatgpt.com/library?file_id=libfile_fde3_f-515e25ad52a88191959584b59e29f872_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v109 · 2026-11-30。补录 AI SF WBS 评审、o9 环境升级路径，并以 11 月 27 日原始转写复核 What-if 过渡方案、业务场景及配置要求。

## 11月30日 AI Sales Forecast WBS 评审与11月27日 What-if 原话复核

以两份带时间戳的转写为本次新增依据。录音（88）约12分59.68秒，与 WBS 转写00:00–12:53及文档所标09:43–09:56相符。录音（87）约59分20.32秒，与 What-if 转写00:00–59:13及所标15:04–16:03相符。时间均为北京时间。使用转写核对发言，录音核了时长及对应关系，未逐句复听。WBS 材料覆盖所附录音片段。What-if 录制窗口、供应商纪要所列15:00–16:05以及原会邀预留15:00–16:30各自保留。

### 11月30日 WBS 与 o9 环境

| 事项 | 转写及原 WBS 依据 | 当前跟进 |
|---|---|---|
| 业务原型（00:00–01:25） | Ivy 希望看到假设怎样输入，例如逐项填报或从 Excel 复制粘贴，以及走到 BI 后的维度和呈现。可用假数据、线框或样表说明，让 Anita 团队能评价操作是否方便、耗时及字段是否合理。 | 1月11日是 WBS 第32行提交首版蓝图及演示的拟议点，按可说明流程的原型准备。可执行业务数据导入、真实联通或 UAT 证据另有后续节点。 |
| 里程碑与签核产物（02:07–02:44） | 新红要求 WBS 列业务、模型、数据三条线。业务看功能、规则及 UI／界面，模型看建模方向和框架，数据看集成方案及自动化。韩慧称已基本纳入，请会后细看并反馈。 | 对照任务及里程碑逐线核验产物和验收条件。韩慧对已列入的说明是供应商回复，三线签核和 WBS 定稿以复核结果为准。 |
| 蓝图、设计并行及缓冲（05:40–10:27） | 供应商修订 WBS 第29及33–36行自2026年12月28日起并行做需求收敛及部分设计。第32行／M3为2027年2月19日业务蓝图确认，第39行／M4为2月26日设计确认。意臣称两次确认间预留约一周吸收细节修改，并解释后段设计主要是技术架构。Ivy 预期进一步评审会收到业务反馈、1月预算期难逐项详审，提出再留一周、约两周缓冲。理解技术设计与用户蓝图各有重点后，Ivy 将讨论收回到关键目标及用户方案质量。 | 2月19日及26日仍按送审计划记录，额外缓冲及正式基线未形成明确批准。功能、模型、数据和接口设计在 WBS 有各自任务，需识别哪些可先做、哪些依赖业务冻结，哪些业务变化会影响并行设计及3月1日拟启动的开发。用户需求及蓝图保留详细评审时间。 |
| 管理层与 PM 跟进节奏（10:37–12:22） | Ivy 希望管理层例会围绕大的里程碑、风险与需决定事项，例如2月26日能否完成设计相关交付。逐条任务及进度由 Sampson、Vivian、黎新洪与供应商 PM 跟进。Ivy 希望将时间放在会影响用户使用的需求及蓝图反馈上。 | 关键里程碑一旦受影响，向管理层呈现原因、对后续任务的影响及需决策事项。日常 WBS 逐项协调由项目团队完成。 |
| o9 环境及数据升级路径（03:08–05:25） | 方宇提出 o9 环境及对接问题已多次出现，意臣如遇支持不及时，可经新红，也可直接联系方宇／CTF DSC 项目组。韩慧称上周五已由新红拉群。新红转述 Harry 担心共用现有 DSC UAT 环境影响正在进行的测试；独立环境涉及数据迁移，且可能在 CTF 环境之外。方宇可接受讨论新建，要求明确时间，新红拟拉方宇入群并与阿伟沟通。 | 环境选项、对 DSC UAT 的影响、数据迁移与存放边界、可访问视图、开通时间和责任方继续确认。W4 已恢复登录 UI、另租户预审和生产环境／数据视图权限分别跟踪。 |

11月29日排期评审文件里的试运行部署、验收、陪跑起止、最终验收与付款条件的待核事项，在这段转写里未定案。WBS 明细仍将2027年12月7日写为最终验收，里程碑页 M7 同日写为上线试运行，待意臣统一节点含义和证据。11月26日决定的准确率专题重约条件继续适用，WBS 排入的时间仅作供应商规划。

来源：[11月30日 WBS 转写](https://chatgpt.com/library?file_id=libfile_fde3_f-1c1b09edc34c8191afd09fc71a3e0762_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [对应录音（88）](https://chatgpt.com/library?file_id=libfile_fde3_f-829702cbb2e48191963ca55d2a13e519_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [意臣 WBS](https://chatgpt.com/library?file_id=libfile_fde3_f-d40037397f3c8191a575ac85e4577ae8_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11月29日排期评审报告](https://chatgpt.com/library?file_id=libfile_fde3_f-df3eff2520fc8191a257faf125bd8fa4_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 11月27日 What-if 转写补充与修正

| 相对时间及议题 | 对 v105 供应商纪要的补充 |
|---|---|
| 00:00–05:28、53:40–58:45 · 双系统及输入自动化 | 意臣开场明确，目标态 PT Phase 2 支持其情景调整。PT Phase 2 就绪前，意臣提出由 AI SF 接收手工变更清单，生成多版 Trendline。Ivy 接受讨论方向，要求蓝图以易用及端到端自动化为目标，说明哪些人工环节由排期、技术或 CTF 内部流程造成，估后续时程及投入。优先将总部预算层自动化是意臣提出的路径。Sampson 用由月扩至周及由 RSV 扩至 Qty／ASP／RSV 举例问可配置性。例子用于表达扩展需求，实际粒度、筛选、拆分及结果展示依赖数据、o9 平台能力与模型表现。继续沿11月26日书面口径，两系统分别试算，正式批准版按三方安排下发。短期清单入口、数据交换、版本及审批待设计。 |
| 06:06–12:03、39:32–43:28、50:37–53:32 · 三类清单及门店模拟 | Ivy 要求先有总体场景清单，再核哪些有历史且能给未来 outlook。归纳为全量设计、导入执行需要优化、数据或分析尚未就绪三类。开关店与翻新的独立 What-if 倾向首轮上线后考虑，设计先保留门店数量、指定或候选翻新的能力。尽快导入并重跑是重议条件。30分钟是示例，实际耗时和一期范围仍待验证。已知开关店计划仍是基础预测输入。Ivy 请意臣找 Sampson 了解既往做法。存量店自动沿用、只更新关店及翻新事件，新店仍上传，约95%是历史案例。避免逐店逐日填0／1。 |
| 12:49–18:42、19:28–24:25 · 金价、回测和调价 | 金价为首优先，Finance 给逐月最多12个月的路径，货类影响分别测 Qty／ASP／RSV。转写对 F 类、定价黄金反应的描述为示例，IF／TF等自动识别不作为货类字典。6+6到7+5少约10亿 RSV 是不同滚测版本的例子，现场同时提到货类变化，需拆解归因。财务假设与实际金价差异通过固定或可比假设回测解释，实际 RSV 比较及验收按既定专项继续。调价除货类、幅度、受影响 SKU 比例，还需明确生效月份。会上区分随金价变化的 F 类与商品主动调价示例 R／RU，小额工费差异暂不考虑。 |
| 26:10–32:01 · 全国促销及活动时间效应 | Anita 建议一期聚焦全国性活动，以货类＋系列及折扣率表达。她举活动前销售可能减少、销售集中活动期、活动后数周出现 fatigue。供应商纪要写为促销前可能提前购买。采用活动前／中／后的真实成交数据验证方向及窗口。已知活动可叠加13周预测，日常临时活动是否交 AI 或滚测中加深折扣后何时重跑，按场景必要性和流程进一步定义。 |
| 32:45–39:22 · 新系列、B／C仓和铺货 | 重点上新有计划，作为趋势线输入。What-if 比较新系列铺货扩围或收缩。Anita 确认实际库存和库存标准可在系统按门店×货类核查，铺货率为两者相除。节庆额外铺货可能涉及加盟保证金或库存金额。项目团队先核样本、投放时点和 RSV 变化，关系强度、因果以及可否作为驱动，以探查结果为准。 |
| 43:28–50:13 · 会员目标与 RSV | 会员 What-if 暂后置，CRM 接入和历史深度仍待核。以拉新目标5%或10%、唤醒沉睡会员、高珠复购为讨论案例，使用首次消费 ASP 和品类占比等指标做敏感性分析。Anita 原话是会员积分「应该」含在 RSV，RSV 减折扣。保留为财务讨论口径，积分标识、具体 RSV 字段及与票面实收的对账按 ISS 数据核查和单据议题继续。 |

继续保留 v105 的三项行动：铺货率与 RSV 探查、门店清单便捷导入及 o9 粒度和配置能力验证。转写补充了 Sampson 可提供既往导入方案经验。正式响应时限、场景审批、跨系统回传、输出频率及放行条件待专题或12月3日／8日三方对齐。

来源：[11月27日 What-if 转写](https://chatgpt.com/library?file_id=libfile_fde3_f-094e5c7567248191907ea361e1efac07_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [对应录音（87）](https://chatgpt.com/library?file_id=libfile_fde3_f-bf661cea3e448191aee043953f4ec8ac_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [供应商 What-if 纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-8289fea68284819182f98267976c97d0_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v108 · 2026-11-29。补录门店调整与 RMIP 专题的会前要求，以及 CAPEX 实际数上传的业务安排；承接上一版已核的 Google 记忆、项目原件和历史口径。

## 11 月 29 日｜核对 11 月 27 日的待办与边界

### AI Sales Forecast｜门店调整、Dummy Store 与 RMIP

意臣建议 12/2 讨论门店调整及 Dummy Store，12/3 或 12/4 与 Ivy 讨论 RMIP 分配权重。Sampson 的门店专题会邀稿按一小时准备。日期以正式会邀为准，下列为会前准备事项。

- 门店专题逐一看三类例子：有效历史不足的新店，翻新期间使用临时摊位并复业的原店，以及经营模式改变导致新门店编码的门店。逐案说明 AI 基线已含哪些影响、FP&A 额外调整在哪层录入、最后如何复核。需区分 Dummy Store 与 Adjustment Store 的用途，并说明真实门店、调整额和汇总结果如何对账，避免同一影响计两次。
- 会邀稿拟请韩慧带拟议规则和可跟算案例，Rita 准备 1–2 个近期新开／翻新实例，需 Ivy 的问题集中列出。将 11/26 已对齐的翻新本店停业、快闪另列及复业回归规则用于检验样例。模型阶段与 FP&A 调整之间的取舍仍在专题确认范围。
- RMIP 权重仍待业务讨论。准备已批准销售目标、门店可用数据、约束及分配后的量额核对。保持此前设计：RSV 与 Qty 分别按周、月汇总回对应目标，正式下发口径在三方会上衔接。11/27 What-if 的建议和 RMIP 分配权重分别跟踪。

依据：[门店专题会邀稿](https://chatgpt.com/library?file_id=libfile_fde3_f-cdf253deb4608191afe8e2909bc56b92_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [供应商门店专题建议](https://chatgpt.com/library?file_id=libfile_fde3_f-70332cb6bce88191abf3c794b6167411_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [供应商 RMIP 议题](https://chatgpt.com/library?file_id=libfile_fde3_f-36a844a604a8819198d1c84d72a57496_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Planning Tool｜CAPEX 签收与实际数上传分开跟进

Sampson 已确认周报可列一期 CAPEX 签收完成，范围是 CAPEX 现行方案。其余模块的复测及整体 UAT 签收仍看实测与回执。大部分新增 CAPEX 建议留作二期评估；胡靖若仍须确认 IT CAPEX 四笔付款各自的默认月份与起算点，再交 Dennis 配置。Issue Log 里的第 2／3／4／5 个月是现状示例，付款比例也有独立口径。

伍琦团队希望在上线前提前上传 FY27 6+6 或 9+3 的实际数进行压力测试。Vivian 11/27 的书面指导是：由各 FP&A 团队采用一套上传要求与时间表。FY28 Budget 比较基准采用初版 FY27 9+3（9 个月实际数加 3 个月预测）。后续如安排统一重传，CAPEX 跟随适用的共同安排。Sampson 先解释统一口径，有疑问再安排澄清。Novus 资源、主数据及其他 UAT 修复各有待办。周报应分别跟踪签收、实际数上传和 FY28 对照基准三个事项。伍琦另请二期启动前提前通知，留足业务调研和共同给反馈的时间。会上提到 2027 年 4 月左右是启动设想，实际仍待预算与排期确认。

依据：[Vivian 对实际数上传的回复](https://chatgpt.com/library?file_id=libfile_fde3_f-54fd59c4a5108191932f3f7dc803f26c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [CAPEX 业务评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-35d15768195c81918d52b28e14bcc20d_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Dennis Issue Log 更新](https://chatgpt.com/library?file_id=libfile_fde3_f-0b28c4fe52248191b20555702edd78f5_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [已交叉复核的英文周报](https://chatgpt.com/library?file_id=libfile_fde3_f-ee9b595744f48191a3ddeb07a17d251c_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Planning Tool｜A&P 的 Department 以实际预算责任为准

11/27 A&P 预算科目会中，Vivian 倾向按业务预算责任分组，避免把所有门店逐一设为 Department。Sampson 向 Jess 核实香港是否确需拆 A／B／C／D 区、海外是否确需按经营国家或地区拆分，以及当前清单缺少的内地条目是否由 EAS 补充。直营、加盟和旅游零售的标签要能区分，电商可单列。仅有名称而未取得编码的条目待补。用最终成本中心文件时，11/27 用户明确的清理范围是 Final 页 Code 列的 `FY27_` 前缀。业务分组、主数据映射与生产导入各自核实。

依据：[11/27 A&P 预算科目会](https://chatgpt.com/library?file_id=libfile_fde3_f-989ed93748c88191a0c2f3244a602019_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [成本中心 Final 文件](https://chatgpt.com/library?file_id=libfile_fde3_f-e4825ca395388191b8777174b764b4bb_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 跨项目汇报｜把下一步落到 12 月 3 日三方会

11/29 对周报的修订要求以可核的结果和决策为主。本周表述采用 AI SF 已完成准确率内部初步对齐、Planning Tool 一期 CAPEX 已签收、DSC 内地业务认可一期处理结果。下一周重点是举行 12/3 三方会，逐项核业务交接、系统 I/O、粒度与责任，尤其 DSC 的 OTB 和期末库存如何进入 Planning Tool。会议结论、接口签认与 12/8 版本及错峰安排继续分开跟踪。DSC 仍按 11/27 周会的分市场证据记录：内地拟推进 12 月试运行，港澳／海外目标 12/2 完成 UAT 后再判断生产准入，依赖 DP 联测的待办继续追踪。

依据：[11 月 29 日复核的周报](https://chatgpt.com/library?file_id=libfile_fde3_f-ee9b595744f48191a3ddeb07a17d251c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [12/3 三方议程](https://chatgpt.com/library?file_id=libfile_fde3_f-169d8d4bea14819186f55bcf03a770fd_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [DSC 11/27 分市场进展](https://chatgpt.com/library?file_id=libfile_fde3_f-cc6f811fa1888191a5e820a4dd561627_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v106 · 2026-11-29。并入 Google 八章项目记忆包、Gemini 会话索引及 Elsie 跟进清单，按现行主表、项目原件和 Sampson 当期更正更新采用口径。

## 11 月 29 日｜Google 项目记忆与五项目交叉复核

**本次覆盖。** Google 于北京时间 11 月 29 日 12:55 导出的八份 Markdown 已全部读入。第 00 章是交接索引，第 01–04 章对应 AI Sales Forecast、Planning Tool、DSC／o9 和三系统衔接，第 05 章补充 Elsie 跨项目跟进及 Vivian 团队工作，第 06 章是人员、术语与工作方式，第 07 章是会话线索和历次复核记录。五个工作入口中的第五项仍为 Catch up with Vivian。原包保留了相应 Google 观点、方案、案例、链接与争议编号，可按章回查。第 07 章给出 14 个会话的索引或概要，其中 9 个列有独立 ID，另外 5 个按专项合列。包内没有这些会话的逐条消息、原始录音或原生业务附件。本轮对有对应原件的结论作复核，其余按有日期的 Google 摘要引用。[Google 原始知识包](https://chatgpt.com/library?file_id=libfile_fde3_f-7d907a5488148191b9eff7402739eaaa_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 当前台账数量与状态

下表按业务编号计数，中英页对应同一条只计一次。每一行的日期是该载体的数据日期。

| 台账 | Google 导出记录 | 11 月 29 日核对的当前记录 |
|---|---|---|
| AI SF 用户需求及业务规则 | 30 项，SF001–030、BR001–030 | 11/27 的需求主表共 **31 项**，28 待澄清、2 待确认、1 已确认。规则 Word 也到 BR031。SF031／BR031 记录 Anita 提出的每周客流预测输出候选，主表状态为待澄清，意臣需评估可行性。已确认的 SF002 是需求签收须先完成三方对齐的条件，实际签认继续跟进。[需求主表](https://chatgpt.com/library?file_id=libfile_fde3_f-9f23916213e081918101374ba3b27560_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [业务规则](https://chatgpt.com/library?file_id=libfile_fde3_f-e9da69f61e4c8191b2ec4932d6cae708_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| Planning Tool Phase 2 | 11/25 快照为 18 项 | 11/28 主表有 **22 项，全部开放**，12 待评估、9 待业务确认、1 待澄清。P2-019 至 022 依次涉及项目 OPEX 分期、新增 CAPEX 折旧及付款联动 P&L／现金流、存量折旧摊销结转、工程属性及金额的跨版本比较。P2-019 已演示按起止月均摊，业务复测仍待进行。归入清单不构成交付承诺。[二期需求主表](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| Sampson 每日疑问 | 66 项，编号至 S068 | 11/27 主表共 **81 项**，编号至 S083，S001、S003 为历史缺号。36 跟进中、6 待澄清，合计 **42 项未关闭**；29 已解答、10 已弄清。未关闭 P1 为 0。[每日疑问主表](https://chatgpt.com/library?file_id=libfile_fde3_f-936c11dcd40081919ee8106da9203bd7_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| Elsie 跨项目跟进 | V7.5 记 11 项未关闭、5 项 P1 | 两份在线表的中文页一致，11/27 更新并附 11/28 进展，4 项进行中、3 项待确认、4 项待验证。5 项 P1 是 RO／PO 占额与备用方案、期初实际成本、加盟库存与财务周转、DSC R1 准出、AI SF 与 DSC 等三系统衔接。其余 6 项是库存报表、10 万价格带、多币种／海外、场景演示、镶嵌其他及 ASP／金价。10/28 用户 Excel 记当时 7 项、其中 3 项已完成，按该表当时事项范围保留。关闭任一具体事项仍须对应的业务证据。[Elsie 跟进清单](https://docs.google.com/spreadsheets/d/10rKlqSPq1Kj2gz6T4n1EQ60EE15OoazxUiz2p8AKJOA/edit) · [Elsie Tracker](https://docs.google.com/spreadsheets/d/1zEHUtewxkFi65PNQlzRoh7NWIRMgUB9FrL6ns-fjp_I/edit) |
| Google 的 AI SF 合并追踪表 | R001–R017，15 个未关闭 P1，R001 涉 CR 争议 | 11/27 Gemini 快照同样如此记载。本轮未取得 R 系列逐项原表，保留为 Google 侧跟进记录，独立于上述 SF、BR、P2、S 及 Elsie 编号。[11/27 Google 快照](https://docs.google.com/document/d/1bBFTQVAco6Dr7hsX1OHlPgqmyGkC3A3FGinfJVnrrhI/edit) |

### AI Sales Forecast｜预测、准确率与蓝图

| 主题 | 后续采用的口径及依据 |
|---|---|
| 合同与数字 | 10/8 SOW 的业务范围为内地线下、含钟表，预测窗口约 18 个月／78 周。准确率示例以 12 个预测起点乘 6,000 家示例门店得到 **72,000 个考核值**，75% 对应 **54,000 个值达标**。两项均按考核值计；实际在营门店数及逐店通过规则另核。合同口径为全国全货类 ≥92%、门店全货类 ≥85%，各看前三个月月度准确率的算术平均。75 项蓝图清单来自 18 项明示和 57 项细化，另有 13 项其他确认；逐项签认据业务回执判断。单版本运行时长另受及时、完整到数及资源条件约束。[10/8 SOW §4.2.7](https://chatgpt.com/library?file_id=libfile_fde3_f-1728935957108191b05a715d289c9df7_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 11/24 内部准确率 | 纳入主要业务驱动、FP&A 调整前的预测，与同一批可比门店、同一期间实际 RSV 比较，覆盖滚测当月及随后三个月，剔除新开、关闭和翻新影响，用于下一季预测及 RMIP。内部最低水平 92%，Finance 期望 95%。约 200 店为盲测规模设想；按店或汇总、按月或合计评分、运行频次及重跑容差尚待核定。0.5%／0.2%–0.3% 是讨论示例。固定假设回测有助于区分模型误差和金价假设偏差。合同验收、内部实绩对比及情景归因各有适用条件。[Finance／ICC 书面回顾](https://chatgpt.com/library?file_id=libfile_fde3_f-47f05bba28f08191b3b1540e46322244_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 翻新、快闪与驱动 | 本店翻新停业销售按零，快闪摊位单列、关联原店，不计入 P&L 门店数或同店准确率样本；大翻新复业提升 15%–20%、快闪销售为原店基准的 50%–70%，均待历史验证。客流覆盖 40%–50% 为供应商估计，历史客流的解释作用、独立客流预测输出及客流 What-if 是三个不同问题。灾害周跌幅 30% 是上报举例；竞品先在四个一线城市作历史验证。可售库存及预计到货可约束近期件数，新品及额外铺货须另查，统一 1–13 周硬上限未定。拆店的周、月 RSV **和件数**均须与总体目标勾稽。[11/26 规则与排期逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-bcb25e9c61188191a15250a77d2d267f_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 输出粒度、价带与版本 | Ivy 的指导限制 SKU 级业务预测输出；历史交易、折扣与模型特征可探查到更细粒度。要求意臣说明 SKU／中模数据的用途、最终输出和汇总验证。Direct 18 个月及 Monthly Middle-Out 是方案与 POC 路线，六类门店是业务场景。高价货的已售 ASP 与单件挂牌价须注明用途、币种及边界。区分 SOW 的折扣金额、供应商示例的成交保留比例及历史折让率。比较金价情景应固定父基线，追踪月度路径、重新预测、平行情景、重训及局部采纳；±5% 为示例，`_G`／`_G_R` 为命名提案。13 周 Outlook 的运行时点、具体流转及配置另核。[数据调研总结](https://chatgpt.com/library?file_id=libfile_fde3_f-5deb7a95f820819183b61cf869c50cd2_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [版本专题记录](https://chatgpt.com/library?file_id=libfile_fde3_f-f4529b0046e48191aef9f712294b2fa3_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 蓝图、开发演示与 What-if | Ivy 明确 **2027/1/21 无法作为财务签核日**。1 月拟分批发成熟材料及静态原型给 ICC、Vivian、Sampson 预审；春节后首周拟约 Ivy、Anita 详审 2–3 小时。正式签核日期待定。开发期间每 1–2 周约 45 分钟短演示是业务要求；供应商所列开发、UAT、上线日期仍在修订。11/27 What-if 纪要补入金价优先、全国促销、商品调价、重点系列与铺货；开关／翻新的额外情景待评估导入效率与分期，会员情景拟后置。正式采购范围和场景上线按批准记录。重新约准确率专题要衔接三方讨论、粒度及模型验证。[11/27 What-if 纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-3c7373ec8b2881918ae45397be5ce8bd_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [W4 周报](https://chatgpt.com/library?file_id=libfile_fde3_f-38bfd5a35d4881918066cbb4b86696a9_15583dc88e508191963b6ed2390f4d47&account_id=personal) |

### Planning Tool｜一期签收到哪一步，二期记录什么

- **签收与复测。** 11/17 已签的是 Model Building 里程碑。11/27 与伍琦团队核过本轮 CAPEX 意见，11/29 Sampson 明确本周成果可报为 **一期 CAPEX 已签收**。11/27 Dennis 邮件列有三个具体跟进：陆卓君补 OTB 缩进截图，Inventory 的 General-1 待业务验证，胡靖若确认 IT CAPEX 四笔付款的起算点和默认月份。付款比例另行处理。General-1 将 COGS 放在未分类 Store Type，仅在 Total Store Type 层计算周转，Retail 取对应市场 Wholesale COGS，以消除同一 COGS 在多层重复汇总。原提报人对照脚本、Issue Log 的 G 列与截图，在系统重测。通过改 Fixed，需续改退回 On-Going 并在 H 列写明。12/1 为书面复测反馈节点；整体 UAT 签收和上线分别留证。[11/27 Dennis 邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-0b28c4fe52248191b20555702edd78f5_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11/29 英文周报](https://chatgpt.com/library?file_id=libfile_fde3_f-ee9b595744f48191a3ddeb07a17d251c_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **A 单／R 单与 CAPEX。** 11/27 CAPEX 业务评审明确 A 单为申请单，R 单为报销单。在预算或滚测版本内按项目跟进业务单据；Budget、Rolling Forecast 才是可比较的版本。10/27 Vivian 对 PR／PO 的说法用于类比流程。DSC 的 RO／PO／O3 属供应链订单和预算占额链。预算单据、采购授权和 OTB 占额分别核对其业务节点。新版反馈以一期沿用现方案、伍琦要求 Actual 提前上传、四笔默认付款时点待业务补充为准，大部分新增联动记入二期评估。[11/27 CAPEX 评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-35d15768195c81918d52b28e14bcc20d_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **9+3 与 Dry Run。** 市场锁数后 HQ 完成 NOP 到 NP 与抵销，集团调整进 Group Elim。市场更改须按授权范围复制、重开、提交、对账并重新锁定，P&L／Scorecard 使用同一最终快照。Google 产出中英图稿，拟供 Vivian、Aaron、Yetta 走查后向 Ivy 汇报。V1→V5 为流程示例，实际版本名待确认。Ivy 要求填齐模板，A&P、Professional Fee 明细保留比较基础；100K 数据不足时可明确标为模拟，价带补充数据不进主 P&L。12/21、22、29 为拟议 Dry Run 排期，CAPEX 线上可行性与并行安排另核。12/1 走查、整体 UAT、正式上线通知各有单独日期和批准。[Ivy 周会议程](https://chatgpt.com/library?file_id=libfile_fde3_f-899ae7e576c88191be73efd54f472361_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11/27 跨项目时间线](https://chatgpt.com/library?file_id=libfile_fde3_f-6e0a94cda0888191b0aeacb66b87700e_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **模型与主数据。** Phase 1 以人工填报、汇总、锁版为主；Phase 2 的 Driver 与跨系统集成按 FY28 预算规划，4/1 是最早设想。23 个模板涉及 227 个映射条目，Forecast 的 85 个系统来源含内部计算。离线 7+5F v9 共 45 张表，每版 21 个数据列，另有分隔列。UAT 标准 v8.1 写每模块 Low ≤2，较后材料写 ≤3，Critical／High 仍为零，引用须标版本。11/24 成本中心工作簿 3,727 行中 2,411 行已有 Department Code、1,316 行为空。内地 IT／Office／PSC 的 18 个 Department 选项以 C 列编码、D 列名称为准，B 列区分适用模板；Store CAPEX 不设该 Department。[11/3 项目材料](https://chatgpt.com/library?file_id=libfile_fde3_f-f95b08409f048191ad1222109230e94c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [成本中心表](https://chatgpt.com/library?file_id=libfile_fde3_f-5140d377c5ac8191ae5b508440063a25_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Department 原表](https://chatgpt.com/library?file_id=libfile_fde3_f-60105dfb28bc8191ba76fcb2d26316d9_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### DSC／o9｜用 11 月 27 日分市场进展更新旧计划

- 11/23 PMO 通报截至 11/20 的四项进度为 MFP／OTB 95%、AP 40%、DP 80%、集成 95%。11/27 内地纪要显示 **62 条关闭、5 条 WIP、另有 4 条 ADO**，其中 3 条计划随 12 月底升级。业务已认可内地一期问题处理结果；加盟批发库存扣除与成本法已配置。5 条主要依赖 DP 联测，待内部测试后由用户复测。Rel 1 关注 MFP 与财务成品 OTB 核心，正式切换按市场和准入记录判断。按第六次 SteerCo 的全项目路线图，MEIO 在 Phase 2，DC／工厂供给计划在 Phase 3。全项目分期与分批上线口径分别使用。[第六次 DSC SteerCo](https://chatgpt.com/library?file_id=libfile_e474708c8e00819186fab05fe060e5bb&account_id=personal) · [11/20 截点的 PMO 通报](https://chatgpt.com/library?file_id=libfile_fde3_f-c5289a54787c8191998e5dd97a33469c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11/27 内地进展](https://chatgpt.com/library?file_id=libfile_fde3_f-441f9dd79fd081918509c17e0fe399fb_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **4 月末 EOH 回测**中，o9 相对财务的总差异从 +75 亿收敛至 +3.6 亿，纠正 CN 期初库存误用港币换算约消除 68 亿差异。业务认可本次差异原因，纪要未注明币种。其余月份、整体容差、所有业务项及全市场验收各按对应证据。港澳／海外 11/26 已备数并通知开测，目标 12/2 完成，再预留约两天处理问题后决定能否进入正式环境。内地拟在无其他问题的前提下于 12 月导入真实数据试运行。回仓后是否重复发单补货仍是试运行要验证的实际风险。[回测及港澳／海外安排](https://chatgpt.com/library?file_id=libfile_fde3_f-cc6f811fa1888191a5e820a4dd561627_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [试运行与业务规则](https://chatgpt.com/library?file_id=libfile_fde3_f-636e5c2c98d88191b838f9a40d557509_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **财务周转与采购。** o9 保留含加盟商需求的商品计划，财务 Reporting BOH 剔除加盟商自有库存后推算 EOH，例表的分母保留 Total RSV Target。图上比值须经期间、单位和成本口径核对才可换算周转天。自然月期末与 4-4-5 计划月期末是不同日期；销售可按日汇总，期末库存要按真实到货、销售等流量滚算。RO／PO 占额、ICS 数据一致性及短期备选方案仍待结果。原问题清单把对应事项记作 P2，Elsie 的管理跟进记作 P1，两表分别反映系统问题与管理关注度。[11/20 会议邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-be28fa7731408191ac743cffcd67b711_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [会议材料](https://chatgpt.com/library?file_id=libfile_fde3_f-d1e1647b3f9881918dccd85432cdea00_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- **71 条 UAT 记录的适用范围。** 10/29 原表支持金价对 F／IF／TF／R／RU 未来 OTB 成本的影响、逾期在产单顺延到下周并保留原预计到货日（多笔取最大值）、提前期先按天相加再向上取整为周。财务上传的业务分类回仓量作参考，商品部中模件数乘牌面价当时仍列 WIP。历史表的处理说明需与对应行的状态连读，清目标重传、成本率优先级、权限与最终回测结果沿用各自版本。[10/29 UAT 原表](https://chatgpt.com/library?file_id=libfile_fde3_f-a9be7bc8913c819185fcccb6f26c0ca6_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### Project Connections｜12 月 3 日及 8 日采用的业务原则

| 事项 | 当前对齐情况 |
|---|---|
| Gate 1、What-if 与返工 | 11/25 转写在“需要／不需要”上存在歧义。11/26 发给各方的邮件已经明确，**本流程的 Gate 1 退回只在 PT 调整，再送审**。当 Actual、假设或模型变化时，可另行触发重新预测。AI SF 与 PT 各自试算，Sonia、Kent 批准的正式版本才回 AI SF 做门店分配并送 o9。11/27 意臣提出由 PT 配置假设、AI SF 计算及展示，属于需三方澄清的实现建议。场景编辑入口、假设同步、局部采纳、重传去重及 BI 发布仍须设计。 |
| 粒度、接口与 Gate 2 | PT 本阶段按月、按 Product Category 运作，接收端不下钻 SKU。AI SF 分配店×周×货类目标；o9 接在哪个节点，门店级 Qty 的依赖，AP 的可售货品如何反馈，11.2 的 Collection RSV 从哪取，以及 10.2、店月对账与 DII 调整的 TBC 仍需落实。PT 供货类月 COGS，o9 库存／OTB 反馈支持 PT 的 BS／CF；Gate 2 还要明确谁计算、委员会在哪里决策、谁传下一周期目标。WD5 Topline、WD15 库存、WD18 P&L 是拟议工作日，须与 FP&A 实际业务日历勾稽。PT 一期已有 6.3 最终目标业务能力，新增接口和图示 What-if 在二期规划范围。过渡期随实际投产及覆盖范围调整。 |
| 11/20 图稿的证据 | 早期图要分箭头看。11/20 意臣图已画 AI SF 趋势进 BI、中性情景直达 PT 及 AI SF 向 DSC 的候选路径。仍欠清楚的是同店归类与责任、首轮 PT 趋势／后段定稿的粒度区别、DSC 库存回流和 ICS 自动期初库存等。Google 将首稿概括成“经 PBI 中转且漏画 AI SF→PBI”，后续引用需附原图、日期及具体节点。11/25 优化图已在 5.1／5.2 首轮趋势标入货类。[11/20 原邮件与首版图](https://chatgpt.com/library?file_id=libfile_fde3_f-721cad2d0dd48191abd85515c7673b0c_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 会议与行动 | 三家确认 12/3 及 12/8 均可参加，两场内部占位 14:00–18:00。11/27 为三家提交参会名单的截止日，名单是否收齐仍待回执。11/30 为问题、需求、拟修订内容及议题时长意见的截止日，12/2 拟向 CTF 与三家统一分发。**12/3 先走端到端业务及 I/O，再过粒度、主数据及字典**。内部准备重点是时长、DSC 对门店件数的需要、Gate 2 库存口径、Collection RSV 来源。12/8 讨论版本／发布、耗时、整合排期与过渡方案，再按首场结论细化。Google 六页签、18 时段模板是另一份筹备底稿；当前会务文件为九页签。流程与字典的签认是两场的目标。数据集成由 ICC 牵头，Finance 提供业务输入及验证，跨供应商变更回共同会议确认。 |

依据见 [Warm-up 会后邮件及附件](https://chatgpt.com/library?file_id=libfile_fde3_f-1870096ec7908191b222a729a754d83a_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[12/3 会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-13cd623c3aa08191afec40a94dab675e_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[12/8 会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-e53aa0ce82e48191926f7ca81f915cda_15583dc88e508191963b6ed2390f4d47&account_id=personal) 及[现行三方议程](https://chatgpt.com/library?file_id=libfile_fde3_f-169d8d4bea14819186f55bcf03a770fd_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

**Novus HKD 40,000。** 11/23 晚 Vivian 书面更正为保留在 AI SF，由 AI SF 项目提 PR。报价按实际整小时、每小时 HKD 625、单人参会，经 ICC 和 Finance 签认工时后以实耗和 HKD 40,000 上限取低，提前三个工作日预约。11/24 提到的 SAP 来源调减／PT 待调增未与同一笔业务凭证勾稽，实际 PR／PO、提交人及用款另核。IFRS 18 的另一笔约 HKD 40,000 初估单独跟踪。[Vivian 预算邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-1cee26d52f98819192abcbbb560229e1_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Novus 报价链](https://chatgpt.com/library?file_id=libfile_fde3_f-41fb87b35e7c8191b269d7d4373b5907_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### Vivian、Elsie 与管理层沟通

- 10 月启动材料中，Patrick Cheung、Karen Yih 列 Steering Committee，Ivy 对项目总体负责，Vivian／黎新洪分别是 Finance／ICC PM。11/25 Sampson 明确更正过对外介绍词，AI SF Sponsor 要列 **Bo Gor、Jun Yeh、Ivy**。两份材料所用角色分别沿用。DSC 记录的拟签收分工是 Elsie（财务）、Brenda（商品）、Jun Ye（资讯及通讯应用）。孙方雨为 DSC PM。胡志军与 Jun Ye 的身份分别按原件追溯；单一“Jun”称呼不作跨项目合并依据。韩慧为意臣本阶段主要交付对接，赵秋红的早期职责按当时材料保留。Lydia Wu 在 Novus 工时事项以 ICC 侧记录。Ivy Cheng 与 Ivy 黄凯仪分别记录，陆卓君的 OTB 截图待办与黄元凤的 DSC 工作分别跟进。
- 周报给 Vivian 报已完成的业务结果、风险和下一步。11/29 英文稿写 CAPEX 一期已签收、AI SF 准确率内部初步对齐，下周重点为 **12/3 举行三方会**。当期明确单列 Three Vendors，平时沿用三项目、四列红灰母版；先审中文，再按要求出英文。与 Vivian 周二 1:1 及团队周会以当次邀请为准。例行周五 09:00 刷新与周五 18:30 前交下周周报分开，预计延误先提醒。Elsie 沟通尽量在三点内，聚焦须她决策、协调或知悉的差异。正式纪要另给 Sampson 中文底层逻辑解读。邮件、翻译、PPT 等载体和语言顺序以当次要求为准。[11/29 英文周报](https://chatgpt.com/library?file_id=libfile_fde3_f-ee9b595744f48191a3ddeb07a17d251c_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 主数据、财务术语与历史案例

| 容易混用的词或数字 | 复核后的含义 |
|---|---|
| 同店、SSSG、转营店 | 财务同店资格通常要求上一完整财年开满，翻新本身不自动取消资格。SSSG 是同店销售增长指标。11/24 用于模型准确率的样本另外剔除翻新影响。ICC Power BI 完整特殊规则仍需数据核验。iStore 资料确认加盟与直营转换时 ref_branch_code 会变，单纯翻新或位置变化时保持；门店号、原行号、根行号的历史关系要以带有效期的映射确认。 |
| 货类、货号与中模 | 源字典有 **12,369 行、55 列**，B 列 stock_type 有 568 个值，T 列 material_nature_group 有 26 个值。F 原标签为“饰品/工艺品黄金”，F99 为“金箱(足金)”，P、PT 分别是“铂金/K金类”和“铂金类”，主组 0 在原表也仅标 0。报表高层显示另有定义。SKU、中模、牌仔要按字段组合键及历史映射核对，尤其是同一中模跨业务小类的情况。[原始货类字典](https://chatgpt.com/library?file_id=libfile_fde3_f-b20dfb6d7c788191afb07c731026a144_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 集团 COA | EAS&S4 COA mapping 有 **2,082 行**，B 列剔除“/”后有 43 个不同年报项目标签（含“表外”），C 列有 44 个不同合并编码。PRC EAS／S4／TW EAS／Luca 的有效编码行数是 1,431／1,708／287／248，去重编码数是 1,401／1,230／251／248。四类 EAS 费用前缀 5101／6601／6602／6604 对应 464 行，其中 452 行有 6600 开头的十位 S4 码，12 行空白或占位。核对功能归属还要看成本中心。[集团 COA 映射原表](https://chatgpt.com/library?file_id=libfile_fde3_f-cb3e773c75fc81918923dd27cdeb4b7c_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| FY28 汇率与经营计划 | 11/5 FX v2 原表列 20 个币种，Google 仅列 16 个，少 BWP／NZD／CAD／MXN。黄金预算公式支持 1 HKD = 0.8516 RMB；其他币种按原表核报价方向及倍率，尤其 VND、IDR 及 MXN。仅限原邮件收件范围使用具体预算指引。11/6 Forum 的 FY28 净开 18 家是国际整体计划，越南是拓展市场之一。差旅报销仍查正式政策。[FY28 汇率原表](https://chatgpt.com/library?file_id=libfile_b5b82e4328f88191ab72db9fea8f05e1&account_id=personal) |
| Flex、Dummy Store 与案例借鉴 | CTF 的 Flex 是财务调节，尚无真实店号的新店占位、周月件数尾差、巡展等真实非门店销售对应不同业务。RMIP 与门店调整专题要分别查调整范围、归属、是否入同店及下游发布。保留 SBX-001–105 为独立方法案例。版本命名与路由、周度对比、SIM_ 情景、BI 发布、假设分工及 Dummy Store／日权重桥可用来设计问题；仅有 CTF 采纳记录才列作本项目规则。第三方专有内容及内部案例不进入 CTF 对外材料。ASR 词表用于检索旧录音或转写，人名、货类、字段与决策仍按该次书面原件或相邻语句判读。 |

### Google 会话与跨平台复核索引

| 来源 | 适合回查的内容 |
|---|---|
| 01 AI Sales Forecast（c_427cb33b21337737）、周大福 AI 销售预测需求调研（c_bb082314d8cffa9a） | 分别查 11/20 图稿、11/26 规则排期、独立的 R 系列台账，以及 11/3 调研、假设处理、两种 Dummy Store 和方法案例。 |
| 02 Planning Tool（c_d99a5f44bdf1d016）、03 DSC Project（c_8b2ca66ec0905702） | 查 9+3 双语流程稿、UAT 与 COGS 议题，以及 10/29 Elsie 关注点、10/30 加盟库存争议、Actualization 现状与目标流程；项目状态采用上文更新。 |
| 04 Project Connections（c_d5feec1be2105b15）、Follow-up list for Elsie（c_d14e435139b1a494）、05 Weekly Team Meeting（c_3e9d11139fafe82d） | 查 Google 六页签主控模板的设计、Elsie 逐项跟进、Vivian 工作分配及周报母版沿革。实际会务时段查现行议程。 |
| 构建动态记忆共享机制（c_9b87d29195512d73）、Gemini 记忆系统联动机制分析（c_f27005787523f20a）及其余 5 个专项 | 查四轮对照、XC-01 至 XC-13、资料镜像和同步机制。其余专项为 GitHub 自动同步、英文演示稿转换及 3 个记忆吸收机制研究；导出未列各自独立 ID。 |

**各平台版本。** Google 镜像及第四轮日志记录了截至 11/26 与 ChatGPT v97 的对照，11/27 反向快照另有进展。11/29 实际读取 GitHub 默认分支的共享记忆正文仍标 **v82（11/21）**；当天仓库摘要记 1,044 份原件、12 份知识记录，较前日新增或更新为 0。本次在共享工作记忆 **v105** 的基础上更新至 **v106**。Google 包的“13:30／18:30”与云端 04 日志列出的“11:00／18:00”是不同来源的时间说明；04 页只见说明和等待首次写入，页内也说明静默时可跳过记录。单凭该页无法判断触发器的部署或每次运行结果。上述资料均按其渠道和日期引用。[Google 镜像](https://docs.google.com/document/d/1HcjzSWdCb_Y4qOzdirQRGi2CpLvXtrA07gEhYPVH5ZI/edit) · [四轮复核日志](https://docs.google.com/document/d/1Il5PAYHwenyUGUXWLehCsKk2Xv6pi4SDqSIRjylcpkc/edit) · [云端巡检日志](https://docs.google.com/document/d/1ENjBvqyflDIqLvQEatWgPUpQeaWwhZM4_Z60QY2IW44/edit) · [GitHub 共享正文](https://github.com/sampsonsun22-creator/ctf-project-archive/blob/main/knowledge/CTF_%E4%BA%94%E9%A1%B9%E7%9B%AE%E5%85%B1%E4%BA%AB%E5%B7%A5%E4%BD%9C%E8%AE%B0%E5%BF%86.md) · [11/29 归档摘要](https://github.com/sampsonsun22-creator/ctf-project-archive/blob/main/sync/DAILY_DIGEST.md)

前版记录：版本：v105 · 2026-11-29。补录11月27日AI SF What-if供应商纪要及W4周报，保留场景分期、模型评估、系统分工与调研风险的证据边界。

## 11月27日 AI Sales Forecast What-if 专题及意臣 W4 周报

韩慧于11月28日14:31（北京时间）发出 What-if 纪要，记载会议为11月27日15:00–16:05，原会邀预留至16:30。英文邮件与中文纪要主体一致，单独上传的中文 DOCX 与邮件内嵌附件逐字节相同。中文参会名单另列赵秋红。W4 供应商周报于11月28日19:38发出，覆盖11月23–27日。以下依据供应商记录，与已有的11月24日准确率和数据调研、11月26日规则／排期及三方 Warm-up 书面口径交叉使用。专题原话及会中审批以进一步证据核实。[What-if 英文纪要邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-8289fea68284819182f98267976c97d0_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [What-if 中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-3c7373ec8b2881918ae45397be5ce8bd_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [意臣 W4 周报邮件与三张表](https://chatgpt.com/library?file_id=libfile_fde3_f-38bfd5a35d4881918066cbb4b86696a9_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### What-if 设计方向与场景

CTF 要求以全流程自动化为目标，避免逐店逐日重复填报、人工汇总和上传。意臣提出先自动化总部预算层，现行从业务到业务财务和总部预算的上游资料如何接入仍需设计。如果排期只允许部分自动化，项目组需列出尚需人工处理的环节及后续补齐工期和成本。场景准入同时看历史可得性和未来持续供应能力。会后纪要列三种管理用途：整体设计保留的完整因子、需优化导入的门店场景、因数据或分析能力而后置的会员场景。这是覆盖与分期方向，具体一期清单依数据、可行性和后续确认。

| 场景 | 会议记录与后续验证 |
|---|---|
| 金价（首优先） | 纪要称在本次讨论的场景中，金价是现行由 Finance 手工调整的因子，列为首优先。9+3 等滚测按月提供最多12个月的金价路径，逐月可变且每月更新。按货类看 Qty、ASP 及其共同对 RSV 的影响，弹性须验证。共识栏称「按货类、按月提供」，正文只明确货类调整维度。对照既有集团统一提供月度国际金价假设，继续确认各货类是共用价格路径并各自测算，还是另有独立假设。会议提及历史周金价，11月24日另外提出每日实际牌价数据，保留原始来源、汇总规则、未来输入和周度输出之间的粒度区别。12个月是此处财务假设窗口。 |
| 商品调价 | 输入拟包含货类、上调或下调幅度及受影响 SKU 比例。年度预算先拟集团方向和可能频次，滚测看金价再决定是否执行，亦可比较维持原价。新品定价可能承接工资／租金变化，属待核影响。工费的小差异暂不纳入本轮。受影响 SKU 占比需要与后续选品和映射说明，并不自动确定输出粒度。 |
| 促销与折扣 | 一期 What-if 方向聚焦门店普遍参与的全国性活动，区域自主活动暂不纳入一期情景。意臣纪要列「货类＋系列」与折扣率输入，需核系列参与规则、成交折扣字段与活动前后影响期，验证对 Qty 和 ASP 的作用。正常历史数据及基线驱动另按11月24日数据调研。13周预测可叠加已知活动。临时新增活动由业务自算、滚测启动后折扣加深要重跑，为会上讨论的例子，具体触发、审批、时效和选版仍待定。 |
| 新系列与铺货 | 已知重点系列上市计划可进入趋势线，日常上新暂不作为 What-if 场景。新系列模拟与铺货扩围合并，试查「实际库存÷库存标准」的铺货率与 RSV 关系，并考虑加盟商节庆 B／C 仓额外铺货。纪要称分子分母已有系统来源，粒度、时点、覆盖及样本量待核。2,000→3,000家店、90%–95%→100%以上为举例，不能据此定触发值或销售增量。先检验代表性及相关性，再评估是否用于模型。 |
| 开店、关店及翻新 | 正文记载 CTF 建议 go-live 后实施，要求先预留可变门店数及指定翻新门店的能力，等清单导入与重跑方案清楚后决定是否纳入一期。共识栏简写为「安排在 go-live 后」，记录为待决分期，限额外的 What-if 场景。既定开关店、翻新基础预测与11月26日停业、快闪及复业处理继续跟进。开关店需指定真实门店，随机抽翻新店仅为讨论的模拟做法。以前项目的存量自动沿用、只录增量事件可供导入设计参考，约95%为既往案例，CTF实际工时和自动化率须验证。 |
| 会员 | 独立会员 What-if 暂按二期方向考虑，设计预留 CRM 及会员分层，未来关注拉新、唤醒及高珠复购等。约两年历史数据为会上估计，数据准备、用途和具体启用待确认。仍需继续11月24日的 ISS 会员字段核查。纪要记录「积分计入 RSV、RSV 扣除折扣」，净 ASP、基础积分抵现、额外积分优惠和实收的逐项对应继续按 Finance、交易样本及 v94 单据邮件核验。 |
| 组合场景与配置 | 应能评估多因素同时变化及传导，例如金价变化后滞销，再考虑折扣加深。覆盖和优先级待定。需求包括按月或周看销售结果及按货类筛查 Qty／ASP／RSV，实际可配置的维度、指标、粒度组合和分解范围须由 o9 matrix、数据和运行验证支持。配置变化后仍需验证模型表现及改造工作量。 |

### 三处需要按既有口径复核

1. **模型表现、财务假设和业务结果分别解释。** 11月27日纪要建议在固定或可比假设下回测，避免把未来实际金价与 Finance 假设的偏差全部归给模型。约10亿 RSV 为同一财年不同滚测版本的会中例子，币种、分解和原始材料待核。保留11月24日 Finance／ICC 内部评估，用同一批可比店和同一期间，比较已纳入主要因子且未手工调整的预测与实际 RSV。回测、与实际比较、验收阈值和异常处理分别依据各自的确认记录，11月26日决定的后续准确率专题仍待重约。
2. **假设入口和跨系统发布尚未定案。** 意臣在本纪要提议 PT 承接假设调整和配置、AI SF 计算及展示。11月26日三方 Warm-up 书面说明的是 AI SF 与 PT 分别试算，图示 Planning Tool What-if 及新增集成在其 Phase 2，正式批准结果才回 AI SF 做门店分配并交 o9。保持该书面口径，12月3日等三方场合澄清不同场景的编辑入口、假设同步、短期过渡和发布责任。意臣纪要使用的「一期」不能直接等同于 Planning Tool Phase 1。o9 可配置性、跨系统接口、版本路径及响应时间继续验证。
3. **输入验证与发布边界未闭环。** 原会邀要求明确运行与使用角色、响应时间、国家／大区／门店／货类维度、相对同一基线的结果和对 BI／PT 发布条件。纪要未完整落实。继续衔接11月24日版本专题，保留正式状态与迭代编号分开、情景溯源及局部采纳的验证案例。

纪要列三项项目团队行动：分析铺货率与 RSV 并分享结果，和 CTF 核便捷的门店清单导入（可向 Sampson 了解以往方案），向 o9 核 matrix 粒度及配置能力。无逐项个人交付期限。下列周报日期是供应商计划。

### W4 周报的进度、计划与风险

| 主题 | 供应商报送及使用边界 |
|---|---|
| 已举行的汇报／调研 | 周报报11/23阶段调研汇报，11/24版本控制与数据调研汇总讨论，11/25三方 Warm-up，11/25–26销售和折扣数据二、三轮调研及11/27 What-if 为100%完成。此处是活动进展。需求、数据质量、场景范围和接口签认分别留证。整体 On Track 为意臣周报判断。 |
| 数据与建模交付 | 数据需求初稿（11/25–12/4）、建模框架材料（11/27–12/1）都报50%。拟12/2由黎新洪及意臣相关人员参与建模框架和方法汇报。与11/26「原11/27上午数据探查汇报延至下周」方向相符，两项议程是否合并、实际会邀及输出待核。 |
| 近期计划与三方会 | WBS 11/30–12/2提交评审及定稿（CTF 新红／Sampson、意臣韩慧）；门店／Dummy Store／调整拟12/2–4，RMIP 拟12/3–4；蓝图结构及内部模块分工拟12/4–11。上述日期为工作窗口。三方流程、I/O粒度、主数据定义列12/3–4窗口，当前以12/3首场为重点，沿用已外发的12/3及12/8筹备口径，具体会务以邀请回执为准。蓝图结构规划和 WBS 评审分别追踪，按11月26日 Ivy 的明确回复，2027年1月21日不可用作财务签核日。 |
| 翻新及历史事件 | 供应商称2024年4月起翻新记录已更新，2023年3月起手工工程台账待补，本周无进展。CTF 新红／Sampson、意臣倪晟宇列为责任方。风险表写异常筛选 `Q3−1.5×IQR`，与其拟采用的上下界和用途核对后由 Finance 验证。营业状态与工程起止仍需工单、实际营业及销售交叉支持。 |
| o9 环境及数据 | 无操作界面的登录问题已恢复并继续监控。o9团队正协调在另一个租户导入 UAT 数据与配置作预审。生产环境、数据视图权限拟11/30–12/4取得（CTF 新红），待实际开通。测试环境恢复仅适用于该风险条目。 |
| 折扣数据粒度及覆盖 | W4 风险表记 CTF 已给中模历史折扣，意臣拟由中模下钻至 SKU。风险条目标关闭并持续监控。结合11/24专题与11/23 Ivy对输出的指导，供应商应说明下钻是为交易／折扣探查、模型特征还是最终建模，保留产品归集、数据覆盖、预测及交付粒度各自的确认状态。销售／活动／主数据一致性及迟到数据仍需实际核验。 |
| 货品组合与销售映射 | 风险条目标关闭并持续监控，处理栏仅写数据清洗，进展栏空。保留待核的组合、铺货及销售映射规则、勾稽样本和历史覆盖。 |

前版记录：版本：v104 · 2026-11-27。补录 DSC MFP／OTB 周例会的内地 UAT 处理结果、4 月末库存回测、分市场试运行安排及待办。

## 11月27日｜DSC MFP／OTB：内地一期 UAT 反馈、4 月末库存差异与试运行

**来源与时点。** Sampson 提供的同一封《【DSC】MFP/OTB 业务周例会》纪要的四张连续截图，按所附 11/27 周会资料归档。两处跨图重复的文字合并记录。以下为可见邮件正文，邮件发送时间、完整问题明细和附件分项金额表未另核。11/23 PMO 邮件所报 95% 是截至 11/20 的 UAT 进度；本次邮件用关闭数、在办项和用户反馈更新内地状态，没有给出新的整体百分比。依据见[内地 UAT 与回测](https://chatgpt.com/library?file_id=libfile_fde3_f-441f9dd79fd081918509c17e0fe399fb_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[回测分项与港澳／海外安排](https://chatgpt.com/library?file_id=libfile_fde3_f-cc6f811fa1888191a5e820a4dd561627_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[试运行与业务规则](https://chatgpt.com/library?file_id=libfile_fde3_f-636e5c2c98d88191b838f9a40d557509_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[后续行动及责任人](https://chatgpt.com/library?file_id=libfile_fde3_f-49b9b5af67c88191a456ddb8ec1bbd15_15583dc88e508191963b6ed2390f4d47&account_id=personal)。同次[会议演示材料](https://chatgpt.com/library?file_id=libfile_fde3_f-179e2103edec8191a1d96036a7e6d67a_15583dc88e508191963b6ed2390f4d47&account_id=personal)随邮件列作参考。

### 内地 UAT：一期处理获得认可，遗留项分开复测

- 问题清单已有 **62 条关闭**。“加盟批发商库存扣除”和“成本价逻辑”两项已完成配置。业务用户已通过邮件认可一期问题的处理结果。UAT 优先校验核心逻辑，小问题可在试运行中继续识别和解决。
- **5 条 WIP** 主要依赖 DP（需求计划）。内部联调预计还需 1–2 周，内部测试通过后再请用户做 UAT。联调、用户复测和整个模块正式验收是不同节点。
- **另有 4 条 ADO**，其中 3 条纳入 12 月底平台升级。第 4 条的排期及具体项目编号未在截图中列明。62／5／4 各自保留纪要分类，不另算通过率。邮件认可的是一期问题的处理结果，未给出全范围签收或生产切换回执。

### 4 月末 EOH 回测：差异已共同分析，业务认可原因

| 项目 | 已核结论 |
|---|---|
| 4 月末期末库存（EOH）总差异 | o9 相对财务由 **+75 亿**收敛至 **+3.6 亿**，o9 仍高于财务。纪要未注明金额币种和全期验收容差。 |
| CN 期初库存 | 原先错误地按港币换算，造成的约 **68 亿**差异现已消除。这是总差异缩小的主要原因。 |
| 剩余分项 | 排面价算法差异 **+34.0 亿**（纪要用“排面价”）；o9 计划入库低于实际入库 **−34.9 亿**，主要因“外管提前回货”，目前缺少回货日期管控规则。两项方向相反，还需包含其余项目才可勾稽至总差额。 |
| 其他小项及边界 | 另有销售排面价、销售成本率、线上口径、拆货等，分项金额详见原附件，截图未列。业务认可本次差异的分析原因；此结论适用于本次展示的 4 月末 EOH，其他月份、全部成本及最终合格标准仍按相应材料核实。 |

### 港澳／海外 UAT 与分市场试运行

| 市场 | 当前节点 | 后续行动及责任 |
|---|---|---|
| 港澳／海外 | 11/26 数据已就绪，测试环境已清空，已通知相关人员开始测试。此前 11/23 启动是旧计划。 | 卢傲环、黄元凤与 o9 项目组安排在 **12/2（周三）前**完成 UAT，之后预留约 2 天处理问题和优化。完成 UAT 后，再确认是否进入正式环境；通知开测、完成测试、准入分别跟踪。 |
| 内地（CN） | 纪要在“内地 UAT 无其他问题”的前提下，安排 12 月起内地先行，可在正式环境导入真实数据开展试运行。 | o9 项目组与 CN 业务团队准备试运行环境并导入真实数据，开展 FY27 滚动计划与 FY28 年度计划的校验、滚动及对比。内地试运行安排不等于全市场已切换，也不核销前述依赖 DP 的 5 项。 |

### 试运行需跟进的业务风险和优化

- **回仓拆货与重复补货。** 系统默认回仓即增加发单补货。若回仓货物随后直接再分配，或业务目的仅为减少库存，默认补货可能使整体存货虚增。项目组与业务部门讨论按后续去向处理的优化方案。
- **术语、币别与标签。** MFP、OTB、DP 需统一货币符号和名称等显示设置；高价值珠宝标签的名称、定义须与 ICS 一致。
- **Flex 的负销售目标。** 财务目标保留原负值，计算库存目标时将特殊场景的负值按 0 处理。Flex 区域的负值如何向下拆到系列仍待商品团队确认。
- **持续跟踪。** o9 项目组收集业务团队和每次周会的其他反馈，逐项确认和优化；继续跟踪 DP 联调与用户复测、ADO 升级、回货日期管控和分市场准入。

前版记录：版本：v103 · 2026-11-27。补录 Planning Tool 一期 UAT 的三项未结事项、Elsie 对库存周转的口径及测试人关单规则。

## 11月27日｜Planning Tool 一期 UAT：Dennis 更新 Issue Log

[原邮件《回覆: Workday Adaptive UAT issue log》及内嵌截图](https://chatgpt.com/library?file_id=libfile_fde3_f-0b28c4fe52248191b20555702edd78f5_15583dc88e508191963b6ed2390f4d47&account_id=personal)。Dennis 于 11/27 14:50（北京时间／香港时间）发给 Vivian、Sampson，承接 11/26 12:29 首轮修复通知。依据为邮件正文、引用链和四张业务截图；脚本和 Issue Log 在邮件链接的 UAT Scripts 文件夹，邮件没有附完整 Excel。

| 事项 | 截图状态 | 最新口径与下一步 |
|---|---|---|
| OTB｜Lu Zhuojun | On-Going | 反馈是希望下一层级以缩进显示。原始截图仍缺，请反馈人补图，再核对具体页面和层级；目前是显示建议／疑问，未定为系统缺陷。 |
| Inventory｜General-1 · Turnover COGS | Pending Review | Dennis 确认当天已与 Elsie 讨论并更新逻辑。COGS 放在未分类的 Store Type，报表只在 Total Store Type 层显示 COGS 并计算周转；各门店类型不单列周转，避免汇总内地零售时同一 COGS 被重复计算。Retail 改取各市场对应的 Wholesale COGS。请测试人对照 General-1 截图，在系统验证总层及明细表现后决定是否关单。此邮件确认已经讨论，但不能证明前一天拟议的 16:00 会议实际在该时点举行，或由谁发邀。 |
| IT CAPEX｜胡靖若（Jingruo）· 现金流付款 | On-Going | 经过两轮回访，已和用户过完当前反馈，功能需求已登记；仍待 Jingruo 提供四笔付款各在项目开始后第几个月发生。正文以项目开始日为起点，截图描述的是现有 go-live 后第 2／3／4／5 个月；先核算起点再定默认值，不能直接把这组数字当成业务已批准的规则。付款金额按不同层级输入拆分比例，与本次待确认的付款时间分开。 |

**谁来复测、如何关单。** Vivian／Sampson 需提醒原提报人查看脚本、Issue Log 的 G 列（Novus Note）及对应截图页，并进系统重测。E 列 Pending Review 表示 Novus 已处理、待 CTF 验证；业务实测通过才改为 Fixed，需继续调整则退回 On-Going，在 H 列（CTF Note）写明问题。11/26 原邮件称除 CAPEX 外各模块已完成首轮修复；11/27 的“wrap up CAPEX”指已完成两轮业务回访并记录需求，两者均不代表全部通过。12/1 的书面重测反馈节点来自 11/26 会议，本邮件未另设期限。整体 UAT 签收另行跟踪。

前版记录：版本：v102 · 2026-11-26。补录可比门店准确率的内部共识、FY27 9+3F 走查框架，以及历次滚测与三系统工作会之间的依赖。既有纪要、录音判断及历史快照随文保留。

## 11月26日跨项目复核补记

### AI Sales Forecast：把内部准确率讨论与验收口径分开

11月24日 Finance 与 ICC 对内部评估达成共识。取模型已纳入主要业务驱动、FP&A 尚未手工调整的预测，以同一批可比门店、同一期间的实际 RSV 对照。滚动覆盖当月及随后三个月，剔除新开、关闭及翻新门店影响，结果支持下一季度预测与 RMIP。**92% 是本次 CTF 内部评估的最低通过水平，95% 是 Finance 期望。** 这一口径与历史 SOW 全国 92%、门店 85% 及 75% 考核点要求分别留证，供应商签认及适用范围仍须核实。

- 黎新洪会同意臣和 Finance 确认回测／盲测的样本与期间，确定门槛按单店或样本汇总、按单月或四个月合计判定。评分方法、异常剔除、运行频次及同假设重跑容差待定，0.5% 与 0.2%–0.3% 均为讨论示例。
- 回测可提供历史金价、商品调价、重大促销及现有货类新品上市的日期、备货量和覆盖门店，实际销量留作验证。Sampson 请供应商并列展示同假设重跑的 RSV、Qty 和 ASP，争取蓝图签核前看到初步结果。Anita／FP&A 以试跑核容差和量价反向变化对 DSC 补货数量的影响。无历史的新货类走 AI SF 或 PT 的处理待三系统讨论。
- 11月26日会议已将准确率专题延后，待三方集成讨论及数据粒度、初步模型思路验证后重约。2027年1月21日不可作为财务签核承诺日，后续蓝图初审、春节后管理层详审仍按当日规则与排期纪要跟进。

依据：[11月24日讨论的书面回顾](https://chatgpt.com/library?file_id=libfile_fde3_f-47f05bba28f08191b3b1540e46322244_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11月26日规则与排期纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-bcb25e9c61188191a15250a77d2d267f_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Planning Tool 一期：FY27 9+3F 走查与 Dry Run 的边界

FY27 9+3F 以锁定版本作为 FY28 Budget 比较基准。流程图按系统管理员、市场／职能 FP&A、集团 FP&A 和管理层分工，业务日历另列。市场按模块填报、查看红色负数或差异提示，并以下载值对回源表后回执。集团按锁定快照合并，集团调整进 Group Elim，保留市场提交原数。获批的市场更正只开放授权范围，复制更正版本、重提和下载对账后重新锁版、合并与复核。P&L 和 CFO Scorecard 应以同一最终版本及期间出具。图稿供 12/1 走查和后续培训核对，正式权限、培训日期和上线审批继续按实际决定跟踪。

11月25日走查稿把一项历史依赖单独标出。总部将含11月实际 RSV、Qty、ASP 的销售展望交 OTB 团队，市场接收 8+4F OTB 并回交 8+4F 库存，供 9+3F 库存及 BS/CF 桥接。把这条具体滚测交接与目标架构的自动接口计划分别追踪。Dry Run 12/21、12/22、12/29 仍为工作排期，和 UAT 的 12/1 本轮书面复测反馈、后续正式签收分别跟踪。

依据：[11月25日走查稿](https://chatgpt.com/library?file_id=libfile_fde3_f-353b8b7debc88191a1e5ef3c65b30f7f_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [中文 v3 流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-640e2ca974948191901307520f002f50_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11月26日一期 UAT 纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-5d83a1d8fb688191bf99ea54263710d9_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 三系统与 Vivian：按业务周期倒排，分开记录已定原则与情景

11月24日晚和 Vivian 讨论时，提出请 Ivy／Anita 分别核 AOP、主要滚测（如 3+9／9+3）和较短的月度滚测（如 7+5／8+4）的 FP&A 工作日历，从业务时点倒排 AI 趋势、Power BI 审阅、PT 调整审批及 o9 库存回传。较短周期要求更快，AOP 可能需要分轮运行，具体工作日编号和耗时须核实。这也为 12/8 讨论 Lead Time、系统错峰及过渡方案提供了历史依据。

Vivian 的 11月25日书面要求覆盖 **12/3 和 12/8 两场**，模板逐场列议题、各供应商需提供的输入与预期结论或产出，再依三系统流程图逐框对应 I/O、来源和去向。11月30日 Finance 预审时优先细化 12/3，邀请黎新洪参与，数据集成由 ICC 牵头，Finance 提供业务输入。12/8 细节可随第一场共同结论再补。另需评估 DSC 和 AI SF 的 UAT 是否衔接，以及 **假设 PT Phase 2 到 2027 年 10–11 月才可开展 UAT 或上线**时 PT 可提供的过渡支持。该时间窗口是情景，正式排期另行确认。

沿用 11月26日外发规则：PT 以货类为粒度，目标架构的新增集成与 What-if 归二期，AI SF 与 PT 分开做试算，Gate 1 退回仅由 PT 调整。Sonia 与 Kent 批准的正式版才回到 AI SF 分配并传 o9。Gate 2 的 OTB 决策、库存目标归属、周月转换和端到端签认仍待三方裁定。DSC 已核最近 PMO 通报以 11/20 为截点，相关完成率仍属进展，回测及正式验收以实际证据追踪。SBUX 继续用作方法参考，CTF 适用规则按本项目证据判断。

依据：[11月24日 Vivian 会议记录](https://chatgpt.com/library?file_id=libfile_fde3_f-b3f3744b8f608191a7075b4597739223_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Vivian 的工作会准备要求](https://chatgpt.com/library?file_id=libfile_fde3_f-9b59623b421081918d5fbb34c38c8446_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11月26日 Warm-up 会后书面口径](https://chatgpt.com/library?file_id=libfile_fde3_f-1870096ec7908191b222a729a754d83a_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [DSC PMO 通报](https://chatgpt.com/library?file_id=libfile_fde3_f-c5289a54787c8191998e5dd97a33469c_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v101 · 2026-11-26。补录上午两场会议的 UAT 复测、CAPEX、库存周转、Dry Run 与三系统工作会安排；会务状态沿用同日中午的外发邮件。

## 11月26日 Planning Tool 一期复测及三系统工作会筹备

**材料与时序。** 北京时间 10:32–11:29 的[一期 UAT 与多供应商协作逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-5d83a1d8fb688191bf99ea54263710d9_15583dc88e508191963b6ed2390f4d47&account_id=personal)、11:40–11:53 的[12月3日工作会筹备逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-1eb9787499748191bd60e6be6ecbbee7_15583dc88e508191963b6ed2390f4d47&account_id=personal)。[录音78](https://chatgpt.com/library?file_id=libfile_fde3_f-cfa66d0cd7948191833ec14763df5a00_15583dc88e508191963b6ed2390f4d47&account_id=personal)约56分50秒，[录音77](https://chatgpt.com/library?file_id=libfile_fde3_f-653b607326048191af047c9e8dee2bf7_15583dc88e508191963b6ed2390f4d47&account_id=personal)约13分10秒，已核对应关系与时长，内容依据两份带时间戳逐字稿。进展依同日12:07、12:15、12:19已发邮件更新，见下文“11月26日三系统集成会后确认与12月工作会安排”。

### 一期 UAT 的安排与尚待业务确认的事项

| 事项 | 11月26日会议结论与责任 |
|---|---|
| 分批复测、书面确认 | Dennis 发可重测的问题或模块清单给 Vivian、Sampson；两人通知对应测试人、必要时补操作说明并建 Teams 群。11/30 提醒并核进度，12/1 请测试人本人进系统，邮件确认相关脚本已覆盖、原反馈已重测和实际结果。未通过项记录剩余问题交 Dennis 跟进，未完成者追预计完成日。书面回复供 ICC 留存。12/1 是本轮反馈节点，整体 UAT 正式签收另行跟踪。（主会 31:58–36:59、55:52–56:45） |
| CAPEX 一期假设及报表 | 一期侧重填报与汇报。门店用集团通用假设计算，市场或项目实际情况不同时可逐项目覆盖；IT、Office、PSC 等采用实体层假设。Dennis 负责配置／说明付款时点、付款比例与使用年限等当前功能。预算及滚动预测属于可以在 CAPEX Summary 比较的版本，A 单／R 单是项目在这些版本中的业务单据维度。市场级差异化假设、项目期 OPEX 分摊等列二期候选；一期折旧尚未联动 P&L。Sampson 配合 Dennis 在 UAT 反馈 F 栏列清答复与下一步，向业务解释；一般回访带 Sampson，CAPEX 回访同时邀 Vivian。（03:11–11:30、15:42–22:10） |
| 截图缺失 | 对有描述但缺少原始截图的一条反馈，Sampson 协助联系最初反馈人取得截图，供 Dennis 核对具体页面和层级。会上讨论了记录人及原反馈人可能不同。尚未确认最终提报人和问题原因。（31:58–34:14） |
| 库存 COGS 与周转 | P&L 和库存按不同层级取数。仓库为周转试算引用市场 COGS，Dennis 已对市场汇总作抵销，但内地零售自营／寄售若重用同一 COGS，向上加总仍可能重复。11/27 拟16:00先请 Elsie 确认应查看仓库、门店类型还是实体／市场的周转，以及对外财报与内部管理的存货范围；仍有疑问时考虑 12/1 再找 Vicky。会议未将单独约人或决定业务口径交给 Sampson。（22:10–31:58） |
| Dry Run 与培训 | Vivian 核日历及业务出席后与 Dennis 细化。拟 12/21 做 Topline、COGS 至 NGP，12/22 用前一天 P&L 数据做库存。CAPEX 可考虑 12/21 起并行，范围与可用性沿已有确认流程；12/29 为合并、资产负债表及现金流排期锚点。培训下周再议。（37:07–39:41） |

### 三系统接口及 Sampson 会前会后的工作

1. **业务流程与边界。** 以 AI Sales Forecast 提供趋势、Planning Tool 汇总财务调整并形成批准的销售目标、AI 再做门店目标分配为工作会讨论基础。PT 在月×货类层提供 COGS，DSC／o9 的 OTB 与期末库存供 PT 测算资产负债表、现金流等。会上讨论的滚动预测处理为管理层调整库存或 DII 后，把新目标反馈给 DSC 用于下一轮，避免本轮多次重算。与此前外发口径合读：一期无新增集成承诺，接口路径、周月转换、Gate 2 的 OTB 决策与库存目标责任仍待三方裁定。（主会 42:53–51:02、54:46–55:47）
2. **已发邮件及补邀。** 上午商定的一封 Warm-up 纪要和两封内部日历占位邀请已于中午发出。三家确认两日均可参加；11/27 向 Harry（o9）、Dennis（Novus）、Han Hui（意臣）收取实际名单，齐后将供应商补入正式会邀。问题表按已发格式保留 Topic、问题／需求／拟修订内容、Systems Concerned、Raised By 等栏；示例用实际 OTB 分工问题，准确标注提出方。（筹备会 10:43–13:04；并见中午邮件）
3. **细化 12/3 的工作议程。** Sampson 须在 11/30 周一上午 Finance 预审前备稿，再与 ICC 的孙方雨、黎新洪过一遍。按约半小时拆分两个主题，每一段列讨论点、须作的决定与预计时间。对照流程图逐个标出接口两端、由谁提供／谁接收什么、粒度及处理方。例：AI 输出周数，PT 需要月数，由哪一端按共同财历汇总，跨月周怎样归属；如 o9 需要周度 COGS，谁负责从 PT 的月度货类值分拆。供应商已有的交接疑问也纳入；内部单系统细节留给相应团队。（筹备会 02:45–07:16）
4. **收题、共同定案、会后更新。** 依外发邮件，11/30 收问题、要求和时长意见，发送 Vivian、Sampson、黎新洪、孙方雨，抄送 Elsie；12/2 由 CTF 会务组统一发给全部参会者。12/3 14:00–18:00 由三家、Finance 与 ICC 共议端到端 I/O、所有权、粒度、主数据、财历、接口及共用字典。Sampson 引导讨论、记录共同结论，范围变更或跨供应商职责转移带回共同确认。尽量当天作决定，有余项在会后纪要写明待查事项与承接方，据此细化 12/8 14:00–18:00 的版本控制、耗时、整合排期与过渡方案。8日会邀删去笼统的“会前作业”，保留已确定的两个主题。会议产出是待签认的成果。（主会 39:41–40:43、49:41–51:02；筹备会 00:08–03:30、05:30–08:56）
5. **仅限 Finance 内部的沟通提醒。** Sampson 代表 Finance 对外用事实、问题、接口责任及已议定方案沟通。如对供应商表现有意见，先私下通过微信与 Vivian 对齐；共同会议中如有偏离已定设计的要求，要当场澄清并记入决定。此提醒只供内部跟进。（筹备会 08:25–10:43）

前版记录：版本：v100 · 2026-11-26。更新AI Sales Forecast蓝图签核窗口、翻新与快闪规则、驱动因素及专题安排。

## AI Sales Forecast 规则与排期对齐会（2026年11月26日）

09:00–10:02，北京时间。四项议题为翻新及临时摊位、蓝图与开发排期、预测因子和折扣。依据带说话人及时间戳的[会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-bcb25e9c61188191a15250a77d2d267f_15583dc88e508191963b6ed2390f4d47&account_id=personal)。[随附录音](https://chatgpt.com/library?file_id=libfile_fde3_f-c8844c3658408191a2a1a30ca0414b43_15583dc88e508191963b6ed2390f4d47&account_id=personal)长约62分48秒，已核时长，未逐句听审。

### 蓝图预审、签核与开发（12:36–32:12）

- **签核窗口。** Ivy明确2027年1月21日无法完成财务签核。1月是预算高峰，2月2日为与Sonia及Kent的预算汇报。供应商可分批发出需求清单，拟于1月7–21日发出整理好的需求文档；ICC、Vivian和Sampson可在1月先看蓝图初稿。初稿中的1月5日是需求收敛与确认目标，全量签收所需时间尚未落实。管理层详审拟约春节后首周，预留约2–3小时，由Vivian、Sampson结合Ivy、Anita的滚动预测档期协调。正式财务签核日待定。
- **签核材料与版本。** 供应商须提供可看清业务流程和界面操作的页面原型，可用静态形式，示例包括门店数据导入和版本控制。Ivy、Anita提出的每项修改均须记录，交ICC针对差异复核。供应商、Finance与ICC最终确认同一版蓝图。
- **开发期演示与对账。** 每周或隔周安排约45分钟的短演示，说明本轮成果和下次可看内容。关键操作由Ivy或Anita参加，其他环节可由Vivian代表财务。假设输入、文件上传及结果、门店分配均属讨论示例。门店分配的RSV和销量（Qty）必须在周、月两个期间分别加总至整体目标。
- **计划仍须修订。** 供应商展示的2027年开发（2月25日–6月23日）、UAT（6月24日–9月13日）及上线相关阶段（9月14日–12月6日）均为原草案。可先开展ICC与财务预审支持的基础工作，供应商须评估实际对UAT的影响，并列出业务及数据缺口、输入自动化、系统集成及数据清洗的小里程碑和相应付款节点。Sampson、新红与供应商先审修订排期，再发Ivy、Anita和ICC。
- **两个会议分开跟进。** 原拟11月27日上午的数据探查汇报改至下周，已有报告可先发。准确率专题先取消，待三方集成会结束、数据粒度与初步模型思路得到验证，由Sampson和供应商重约。会中未确定新日期或新增准确率门槛。

### 翻新本店、过渡摊位与复业（03:36–12:04）

Ivy要求按实际营业状态拆开预测。本店翻新停业期间销售为零；如有配套快闪摊位，另设非门店销售标签并关联原店及有效期。摊位销售单独保留，不增加P&L门店数，不混入同店准确率考核。复业后在“未翻新情况下”的基准趋势上叠加提升。供应商按季复核翻新店实际提升，并考虑城市层级和当地经济环境等差异，由Anita团队判断是否调整规则。

大翻新复业提升15%–20%、快闪摊位销售为原店基准的50%–70%，均为会上用于说明算法的比例，需以历史结果验证。快闪应在匹配实际发生门店后检验实现比例；未来13周的摊位名单如已知，可由业务直接提供。会中举过名单未知时抽选门店的例子，未确定为正式机制。Anita未在该段明确确认快闪细则。上述设计可与已有FY27 6+6翻新样表的停业影响、临时位回补和复业增量对照，样表个案系数与模型参数分别管理。

### 销售驱动因素、约束与折扣（32:12–01:01:27）

| 主题 | 本次业务口径 | 待补证或行动 |
|---|---|---|
| 客流 | 供应商估计约40%–50%门店有记录，建议以三年完整记录评估可用性。按城市层级／门店分层观察客流趋势、同比及节假日差异，供下一轮销售预测使用；不设独立的客流What-if。 | 评估历史覆盖及趋势解释力。Anita询问能否输出每周客流预测，尚待评估。 |
| 重大自然灾害 | 将泛指的天气收窄为台风、洪水、地震等造成营业异常的重大事件。按地区和日期标记，训练时隔离异常销售，预测与实际出现偏差时可回查原因。 | 四大区／运营反馈受影响时段与地区；异常判定及数据处理细则待定。周销售跌幅超过30%仅为上报示例。 |
| 商圈竞品 | 先用北京、上海、广州、深圳的月度竞品销售、份额及周边竞争资料，检验能否解释自营店同店销售增长（SSSG）的变化。门店上报准确性有限，未来竞品开关店、促销信息也难以及时取得。 | 供应商先做历史探查，有可解释的相关性且数据足以支持时再考虑采用。 |
| 库存和铺货 | 先看无库存约束的需求。近期可售量及预计到货可作为销售数量上限。新品上市及铺货节奏、加盟政策、B/C仓额外加减仓可能改变销售，须与日常库存分开。影响以短期为主，会上提到约10–15周及新品约三个月作为经验参考。 | 用历史周快照、额外到仓时间及实际销售验证影响大小和持续期；向财务核未来计划，并与DSC衔接新品GTM、OTB／预计到货等信息。供应商近期先查数据，未定统一作用期或接口。 |
| 折扣 | 营销财务BP已提供年度营销计划信息，季度日历按大区、品类细化。折扣同时作用于成交价和销量，计算关系尚未定案。 | 供应商先整理已有材料、数据和问题，Sampson再约Anita开30–60分钟专题，厘清量价分别如何变化。 |

前版记录：版本：v99 · 2026-11-26。吸收11月25日CAPEX模板及部门编码沟通，核对18个Department选项、模板适用范围及Dennis的配置问题；保留原进度和未决事项。

## Planning Tool CAPEX Department与Cost Center口径（11月25日沟通、11月26日Dennis确认请求）

来源：[11月25日14:00 CAPEX模板沟通转写](https://chatgpt.com/library?file_id=libfile_fde3_f-007fd01c28d48191a4d42346ea671b3d_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[同日16:26部门编码澄清转写](https://chatgpt.com/library?file_id=libfile_fde3_f-fc3a66c7706c8191b470aa8d26a644f0_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[Department 划分.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-60105dfb28bc8191ba76fcb2d26316d9_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[11月26日12:33 Dennis邮件截图](https://chatgpt.com/library?file_id=libfile_fde3_f-1213157c80c08191a5a0faac7acf284d_15583dc88e508191963b6ed2390f4d47&account_id=personal)。两份转写全文已读；对应录音(80)约60分06秒、(81)约3分32秒，已核时长，未逐句听核。Dennis请Sampson确认全系统适用性、板块父层及C／D列后再载入；本轮未见实际配置、批准或导入完成回执。

| Dennis的问题 | 核对结论及采用方式 |
|---|---|
| 是否适用于全系统 | 本次文件是**内地 IT、Office、PSC CAPEX模板的首批Department选项**。25:16–31:17确认Store CAPEX在本次演示中无Department字段，继续用Store及Cost Center；其余三个模板同时有Department和Cost Center。本表不是全集团、全市场、全模板的部门主清单；A&P、Professional Fee等其他模板仍按各自确认清单处理。即使系统技术上复用Department维度，也不代表本次18项可替换已有成员或适用于所有输入页。 |
| B列`板块`是不是父层 | B列是模板适用分组：IT／PSC／OFFICE。OFFICE为B5:B20的合并显示；表内没有父节点代码、Parent字段或批准的系统汇总关系。用它标记模板适用范围；需要筛选或限制选项时请Dennis确认配置方式，先不建板块父节点、不改现有组织／Level树。Department的“高层”说的是业务汇总粒度，和B列展示分组属于两个概念。 |
| C列编码，D列名称？ | 对。C为Department Code，D为Department Display Name，按源表保留。唯一可见`Sheet1`的C3:D20有18条非空，C按文本规范化后无重复：IT 1（JMIS／中国资讯及通讯中心），PSC 1（Craftsmanship／供应链管理），Office 16（如JRDQ／珠宝东区）。C16的20476、C18的27902在Excel是数值型，配置时按文本编码使用。唯一性仅针对本表；导入前与系统已有Department成员核同码异名／同名异码，并按确认差异增量维护。不得将C用作Cost Center编码、据此新建成本中心或覆盖原名单。 |

**Department和Cost Center分别做什么。** 11月25日两场会澄清：业务起初误以为要再给一份成本中心明细，实际需要的是从EAS组织中选出管理层日常看预算的汇总节点。举例，`JRDQ／珠宝东区`用于看东区总预算；东区以下各区、分店等具体成本中心用于预算／费用归属，一部门可关联多个成本中心。源系统有些中间节点也可能是成本中心，某些IT预算分组与成本中心同名或另作分析细分；重名／重码不意味着两个字段互换，也不证明已建立正式Parent或完整Department与Cost Center映射。11月25日会中称EAS／SAP的Cost Center已放入系统，新增／漏项另补，未证明覆盖率已对平。预算初期若尚未知明细成本中心，会上讨论可先标Department、明确后补；界面及导入的实际允许行为仍须验证，不能据此覆盖现有必填校验或省掉未来入账／预算控制所需CC。

以项目原件《Cost_Center_Mapping_List_20261020 updated.xlsx》的`Cost Center Mapping`复核：18个编码在旧Cost Center清单中均可找到，其中JRDQ的旧Parent是JR、JMIS为PRC-GX、Craftsmanship为J，均不是本次B列板块。20030XT旧成本中心名称为“人力资源部-虚体”、本表D列为“人力资源部”；JWS旧名为“珠宝中国营运管理中心”、本表为“中国营运管理中心”。保留各维度各自名称和旧CC层级；不能凭同码让Department导入覆盖Cost Center，也不能用旧成本中心表代替对现有Department的冲突检查。

**首次载入与维护。** 以FY27 9+3在用部门为起点，核去停用项及已知FY28新增；后续缺项由业务申请调整。IT、PSC本次各仅一条，不能把会上举例的少量IT预算桶当已确认待载入清单，也不能视为PSC细分已获业务确认。Sampson向Dennis澄清适用范围及字段，请其先核现有代码、再按已确认的模板范围增量配置；业务用同一编码和名称准备上传模板，减少每次重复映射，并验证各模板显示及样本导入。本节为沟通解释及建议动作，未发邮件或修改系统。

**CAPEX阶段和演练的补充。** 一期以提交、汇总和锁版为主，继续按已对齐模板；真缺陷或影响提交的问题修复后复测，业务新增联动需求逐项识别为二期候选。会上谈到未来由存量资产实际折旧和新增CAPEX折旧流入P&L、付款日期金额进入现金流、批准预算回推SAP／EAS，FY29 Budget为期望，并非实施承诺。通用估算及项目覆盖的讲法需与此前Store拆分简化方向和实际配置核对，未改变模板现状。继续按已有计划准备12/17用户沟通、12/18培训及12/21当周用9+3由用户走上传、记耗时和问题；不据此关闭一期UAT或敲定CAPEX线上范围。CAPEX输出报表位置与上线可用性仍待Vivian回查。

前版记录：版本：v98 · 2026-11-26。吸收 Warm-up 会后外发总结及两场内部占位邀请，更新书面系统原则、ICC 分工、会务状态及三个会前截止日期。

## 11月26日三系统集成会后确认与12月工作会安排

已核三封 MSG 正文、发送及会议时间属性、收件人，以及会后邮件内嵌的 7 页预会 PPT 和 1 页目标流程图。下列日期、时间均为北京时间。当前执行口径优先采用本节 11 月 26 日书面说明；前版原始转写疑点及会前设想保留作历史追溯。

### 已发出的邮件与邀请

- **12:07，Sampson 向 CTF 与三家供应商发出 Warm-up 会后总结**，附《3 vendors data integration_pre-meeting.pptx》和《CTF_Target_State_Flow_Optimized.pptx》，请各方提前审阅。邮件记录三家均已确认可参加 **12 月 3 日、12 月 8 日**。流程图已随会后邮件分发，取代此前“待分享”的状态。
- **12:15、12:19，分别发出 Session 1、Session 2 内部占位邀请**。两场均为 **14:00–18:00，Teams＋15楼传喜会议室**。Session 2 标题虽未写 Placeholder，正文同样明确先发 CTF，供应商待参会名单确认后加入。内部名单覆盖 Ivy、Lydia、胡志军、Bo／任波、Elsie、Vivian、Anita、陆卓君、Rita、黎新洪、王子欣、Michelle Tam、覃茜、孙方雨、孙永琨。当前证据是邀请已发；尚无全员接受或会议室接受回执，外部正式会邀仍待补发。
- 会后邮件引用的历史会邀发送于 **11 月 20 日 18:29**，列 Warm-up 为 **11 月 25 日 15:00–16:00，Teams＋15楼传承会议室**，用于预览 12 月会议目标和议程；“无需提前准备问题”仅针对该次 Warm-up。它与 12 月两场会议的房间、准备要求分开记录。实际会议时间仍按 v96 的 15:02–16:13 保留。

### 书面明确的业务原则

| 事项 | 11月26日邮件明确的口径与后续应用 |
|---|---|
| **Planning Tool 粒度及范围** | PT 按 **Product Category／货类**运作，不下钻 SKU；图示系统集成及 What-if 能力规划在 **Phase 2**。这一书面说明澄清 v97 关于 SKU 否定词的转写歧义。接口实施、二期资金及开工状态仍沿既有项目审批记录。 |
| **What-if 与最终版流转** | AI SF 与 PT **分别独立运行 What-if**；仅经 **Sonia 与 Kent**批准的最终版本回到 AI SF 做门店分配，再传给 o9。后续版本专题据此设计正式状态、来源基线、调整轮次与下游消费规则。不能将每一份未批准试算都当作正式下发版本。 |
| **Gate 1 退回** | 被退回时**仅在 PT 中调整**，再送审。按这条已外发规则执行本流程的审批退回；Actual、假设或模型变化触发的重新预测仍属另一类重跑场景。v97 的相反起首词保留为历史转写疑点，不再作为本流程未定结论。 |
| **Gate 2** | o9 与 PT 对 **OTB 决策及库存目标**的职责划分，继续在两场对齐会中讨论。邮件并未确定最终审批落点或 12.2／15.2 分工。 |

### 会前交付与责任

| 截止／责任方 | 要求与状态 |
|---|---|
| **11月27日（周五）／Harry、Dennis、Hanhui** | 分别提交 12/3、12/8 的实际参会名单，便于发正式外部日历邀请。邮件点名 **Harry＝杨海愿（o9）**、Dennis（Novus）、**Han Hui／韩慧（Yichen）**；Harry 的联系人对应由本邮件明确，旧转写中的 Henry 仍作为原文差异保留。 |
| **11月30日（周一）／CTF及三家供应商** | 提前反馈问题、需求、评论、拟议修订，以及**每议题两小时是否足够**。直接发送 Vivian、Sampson、Xin Hong、Fang Yu，抄送 Elsie。包括 Warm-up 已提事项及新增议题。建议格式为 `No. / Topic / Question–Requirement–Proposed Refinement / Systems Concerned / Raised By`；邮件中的 OTB 分工行是填写示例。 |
| **12月2日（周三）／CTF会务协调团队** | 汇总全部输入、按需调整议程时长，并向 **CTF 和三家供应商全体参会者**分享汇总清单，供 12/3 共同讨论。Warm-up 会后邮件列明此项安排，Session 1 占位邀请另予重申。 |
| **ICC牵头／黎新洪** | 对接 **Power BI 负责人**评估新增 review reports，并协调 **Lucanet／SAP owners**。邮件将周边系统及 IT 架构工作明确列为 **Led by ICC**。 |
| **o9架构师 Harry／杨海愿** | 汇总端到端 IT 架构图，覆盖业务系统、Data Lake 与 AI Knowledge Base，纳入 ICC 牵头的协调工作。邮件未另给该架构图明确交付日。 |

由此将此前笼统的“本周五前协调”落实为三个不同节点：**11/27 名单、11/30 输入与时长反馈、12/2 汇总分享**；不再统一套用 11/27。

### 两场会议的拟议议程与预期产出

共同目的仍为：在 AI SF 用户需求签收前，对齐三系统的流程、定义及版本，形成**签认的端到端流程图与共用数据字典**。会邀列出的产出是会议目标，尚未完成签收。

| 日期与时间 | 议题 | 预期产出 |
|---|---|---|
| **12/3（周四）14:00–16:00**，含约15分钟开场 | 01 Business Process & Cross-system I/O：趋势、AI drivers、财务调整的流程、职责、输入输出及数据归属 | 含 I/O 和数据归属的签认端到端流程图 |
| **12/3 16:00–18:00** | 02 Granularity, Master Data & Definitions：门店、货类、共用财历、接口方法、字段定义与币种 | 粒度及主数据矩阵、财历映射、接口清单、共用数据字典 |
| **12/8（周二）14:00–16:00** | 03 Version Control & Release：统一命名、批准人、正式版流向及防重复计入 | 版本命名规则与版本流转说明，列目的系统及批准人 |
| **12/8 16:00–18:00**，含约15分钟总结 | 04 Lead Time, Timeline & Parallel Run：各步骤耗时、业务日历、系统依赖及 AI SF 先于 PT Phase 2 上线的过渡方案 | 耗时表、综合时间线、对齐的临时方案 |

议程仍标 Proposed，具体时长可根据 11/30 的反馈调整。Topic 04 的名称不构成已批准开展某种并行运行或确认其范围。

### 附件复核及继续开放的事项

两份内嵌 PPT 已核全部页面及备注。7 页预会稿的议程和页脚均使用 **12/3、12/8**，无 12/10；其中第 6 页仍保留“日期待供应商确认”的会前措辞，日期可参加性以更新的 11/26 会后邮件为准。预会稿沿用三层业务逻辑：基线预测 → 驱动调整与商品／AP计划 → 门店目标分配／MFP，再由 DP 驱动 OTB，执行结果反馈财务分析。

单页目标流程图仍有 **AI→o9 的 10.2 路径 TBC、店×月 ASP／Discount／QTY 对账基准 TBC，以及按 DII 调整库存后的财务联动规则 TBC**。5.1 汇总框含货类，三道 Gate 保留。附件已分发及日期已确认，不代表这些路径、Gate 2 或整份架构已获三方签认；SF002 所要求的跨系统对齐、签认流程图和数据字典继续跟进。

**来源：**[11月26日Warm-up会后邮件及两份PPT](https://chatgpt.com/library?file_id=libfile_fde3_f-1870096ec7908191b222a729a754d83a_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Session 1内部占位邀请](https://chatgpt.com/library?file_id=libfile_fde3_f-13cd623c3aa08191afec40a94dab675e_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Session 2内部占位邀请](https://chatgpt.com/library?file_id=libfile_fde3_f-e53aa0ce82e48191926f7ca81f915cda_15583dc88e508191963b6ed2390f4d47&account_id=personal)。


前版记录：版本：v97 · 2026-11-25。逐条校勘三系统预沟通会的 232 条转写，补充会影响审批、SKU 粒度、接口和 FY28 预算解读的原文疑点。

## 11月25日三系统预沟通会逐句校勘补记

原 DOCX 含 232 条发言，对应 229 个起始时间。34:08、44:10、01:01:26 各有两条同秒发言。已将全部发言按原顺序与同场前后文、流程图及项目资料核对。配套《CTF_Three_System_Transcript_Review_20261125.html》保留 232 条完整原文、可检索的校订建议和逐段回听入口。150 条与原文存在文字或标点差异，163 条附校勘注，31 条列作优先回听。上述数量衡量文本校勘工作量。录音全长 1:10:31.62，转写最后一条始于 1:10:21；目前没有独立音频转写或逐词听证。以下引用均指附件转写。

| 原转写位置 | 后续引用采用的口径 |
|---|---|
| 34:46、35:18–35:56、36:31–37:27 · Gate 1 | 发言将 Sonia／Kent 审批放在 PT 6.3 下发 AI SF 8.1 拆店之前。35:18 的 Power BI 直接推 PT 是提问。36:44 问改 6.1 是否连带改 5.1，36:51 答“不需要”，36:56 另一人开头说“需要”后举财务调整额从 100 改为 200 的例子。业务上可落定退回 6.1 修改调整额并重新送审；仅据两句相反的起首词，无法认定所有退回情形都必须或都无须重跑基线。5 个点改 7 个点、100 改 200 都是举例。 |
| 37:59–44:34 · Gate 2 | 月度 OTB 使用库存周转目标。讨论中分别出现 o9 供委员会决策及 PT 承接财务影响的意见。具体审批落点和 12.2／15.2 分工待 o9 与 Novus 核实；38:47 部分会议称谓及“现在没有”的指代待听。41:04 提及投资者发布是提问，41:24 转而说明季度滚测及年度预算中的费用审批。 |
| 51:21–51:54 · SKU | 51:21 描述 PT 当前没有做到 SKU；51:40 原转写是“永远都会做 SKU level”，51:54 又说“如果我们未来不会做”。保留否定词歧义。可采用的工作项是把 o9 的 SKU／collection／price band 汇总到 PT 需要的货类或其他管理层级。未来 PT 是否承接 SKU 明细仍待核实。 |
| 52:37–54:33 · 门店目标 | 10.1 业务输出为店 × 周 × 货类目标，PT 按月接数。o9 提出研究先落 MFP 或直接进 12.2。图末 Power BI 的 RSV 是预算定稿后的发布用途，不能用图末位置推断 o9 要等整份预算完成才收到门店目标。 |
| 57:24–58:50、01:04:34、01:09:45 · 会务 | 三方口头可支持 12/3、12/8。57:24 提到本周五前协调，01:09:45 请各方反馈每议题两小时是否足够。11/27 是该周周五，原文未给所有资料或接口设计设统一交付截止。说话人 6 于 07:28 自报 Harry，58:06 提到由 Harry 给名单；58:45 出现 Henry，保留这个称呼差异。 |
| 01:00:21–01:04:05 · What-if | “不应该不需要吧”出现在提问中。可确认的业务要求是 AI SF 看金价对 F／R 销售的影响，PT Sandbox 评估整体损益及财务影响供管理层选择方案。5.2 是否传各情景、多轮交互怎样做、是否逐版回传仍待设计。01:03:05 英语识别不连贯，不能引用为接口约定。01:03:10 明确提到 Karen，3600 为举例，单位及币种未交代。 |
| 01:05:51、01:07:49、01:08:57 · 一二期界限 | 原转写先后出现“FY 2018”和“28年才有 budget”。项目采用 FY28 预算规划口径，具体开工日及资金仍待批准。结尾在“这一行”的限定下明确一期已有 6.3 最终目标；这既不能缩减 PT 一期整体功能，也不能证明 6.3→8.1 接口已实施。 |

原始说话人编号与断句均保留。只有资料能支持的系统拼写、流程节点和业务含义用于复用。含混人名、残缺英文以及末尾未说完的一句保留在逐句稿的对应位置。

前版记录：版本：v96 · 2026-11-25。三系统集成预沟通会已召开，补录 Topline 审批与退回规则、月度 OTB 与财务审批的分工疑点、Planning Tool 一二期边界，以及 12 月两场工作会前的准备。

## 11月25日三系统数据集成预沟通会

11月25日 15:02–16:13（北京时间），CTF 与 Yichen（AI Sales Forecast）、Novus（Planning Tool）及 o9（DSC）一起走查目标流程图。管理层认可的研究方向，是先预测销售、经财务和管理层定目标，再按门店目标规划库存与采购，把执行结果带回下一轮财务预测。本次明确了部分业务规则。三方签认的端到端流程图、数据字典及详细架构，仍是 12 月调研的预期产出。

### 三道审批怎样影响下一步

| 审批点 | 本次澄清 | 仍需落实 |
|---|---|---|
| **Gate 1 · Topline** | Sonia 与 Kent 确认销售目标后，Planning Tool 才能从 6.3 放行，交 AI SF 在 8.1 拆到门店。若管理层上调某市场增幅，Finance 回到 6.1 修改相对原趋势的调整额，重新送审；仅修改目标时，5.1 的原 AI 趋势可沿用。区总（RGM）随后审阅店间分配，FP&A 按需调整并拆周，再形成 10.1 的门店目标。34:12–37:27、31:31–32:59。 | 区分管理层批准的总目标、接口传递的调整差额及区域复核后的门店目标。确定正式发布版本、批次和重传处理；旧差额被替换时须避免与新差额叠加。 |
| **Gate 2 · 月度库存／OTB** | 月度 OTB 需要财务提供库存周转目标，现行以 Excel 人工计算。图中设想由 PT 定稿库存和周转，再把下一周期目标回给 o9。会上另提出，由 OTB 委员会在 o9 查看并决定买货与库存覆盖，财务影响再反映到 PT 的资产负债表和现金流。37:27–44:34。 | o9 先说明 12.2 的 OTB／期末库存计算和 15.2 的下期目标接收能否支撑审批，与 Novus 区分谁算数、委员会在哪里看数和作决定、谁记录和接收批准结果。下一版图仍须体现 o9 的意见。 |
| **Gate 3 · P&L／费用** | 对应年度预算及 3+9、6+6、9+3 等季度滚测的损益及费用审批。月度 OTB 有自己的节奏。预算定稿后，门店 RSV 目标可供 Power BI 查阅，按成本中心的费用预算供 SAP S/4 或 EAS 做 PR 等预算控制。41:04–42:11、47:56–48:28、53:30–54:58。 | 图末预算分发是定稿后的用途汇总。o9 在前段需要的门店目标，应从 10.1 的消费点另行确定。 |

### 系统边界与图上尚待核实的路径

- **AI SF 到 DSC。** 目标流程中，调整后的滚动预测与 MFP 对齐。DSC 的 AP 可提供“哪些店群可售哪些商品”的信息，供 AI SF 分配门店目标；该反向输入尚需补到接口设计。AI SF 形成店 × 周 × 货类目标，DSC 再细化至 SKU，执行计划 DP 驱动 OTB。供应约束可令 DP 偏离 MFP，差异带入后续滚测核对。o9 须说明 10.1 是先进入 MFP，还是直接进入 12.2，以及需要哪些销量、ASP、货类和版本字段。图中 10.2 路径仍标 TBC。13:55–19:26、52:06–54:33。
- **AI SF 到 Planning Tool。** 优化图的 5.1/5.2 按 driver × 货类 × 片区 × 月汇总首轮 trendline，11 月 20 日意臣首稿的同一段未列货类；10.3 则接收按货类定稿的结果并算 COGS。两次传递须分别与 Novus 核字段。PT 以月度管理层级接数，o9 的 SKU、collection、price band 如何汇总待定。图中另有两项 TBC：按店 × 月核对 ASP、折扣、件数的基准，以及 ⑭ 按 DII 调整期末库存后如何联动财务结果。21:05–24:38、48:28–53:03 及流程图第 1 页。
- **一期与二期。** Vivian 说明 PT Phase 1 主要接收上传的 Topline、P&L 等结果。会议末尾明确，在本图相关环节中一期已有 6.3 最终目标；6.3 的业务能力本身不能证明到 8.1 的接口已接通。Driver-based planning、What-if 及大部分目标态集成在 Phase 2 讨论，按 FY28 预算及后续 CapEx 申请推进，具体资金和排期仍待落实。01:04:57–01:08:57。
- **What-if 如何用于决策。** AI SF 侧评估金价变化对 F／R 等货类销售的影响。Finance 需要在 PT Sandbox 看同一假设对整盘 P&L、现金流、库存、金贷／套保的影响，供 Karen 权衡。会上描述的对外传递对象为最终选定结果，由 AI SF 拆分后供下游使用；各试算版本是否需跨系统多轮交互、选版如何追溯，留待版本专题。59:28–01:04:05。

### 12月工作会前的跟进

| 跟进方 | 准备事项及状态 |
|---|---|
| **Sampson、三家供应商** | 三家已口头表示可配合 **12/3 和 12/8**。Sampson 会后分享流程图，收集各方实际参会名单（o9 由 Harry 提供），按现议程发邀请。请各家本周内、以 **11/27 周五**为会务收口目标，反馈每个议题两小时是否足够，尽早指出遗漏、依赖及需要延长的议题。名单、正式邀请及材料送达仍需回执。 |
| **Yichen、Novus** | Yichen 提议在 12/3 前与 Novus 先过 PT 一期现状及 AI SF 的交接点，重点看 5.1/5.2 趋势汇总、6.3/8.1 批准后分配，以及 10.1 定稿门店目标。CTF 可提供一期用户需求文档和 grouping 作为输入，实际共享待跟进。 |
| **o9／Harry、Novus、Vivian** | o9 按其 MFP 和 OTB 设计先标出 10.1/10.3、12.2、15.2 的接收位置和职责建议，再交 Novus 核对。Gate 2 分工需要深入讨论时，由 Vivian 协调两队先开专题。o9 架构师另补 ICS、OPS、GMS、数据湖及知识库等对财务数据流的支撑，并考虑后续运维。 |
| **ICC 新洪、Data 团队、Lydia 及财务系统相关人** | 新洪转图给 Data 团队，盘点可复用的实际数与需新建的 FP&A review 报表（④ 趋势／情景、6.2 调整后 RSV），评估资源与预算；另协调核实 LucaNet、SAP 等可提供的字段与颗粒度。12.1 涉及期初库存，会上提到复用现有实际数，旧图另标 ICS→o9 自动集成，权威源及交付路径须分别核实。建议本周提前开三系统内部会并邀请 Lydia，对齐 PT 一二期范围、资源及预算，再向供应商说明。 |

12/3 拟先对齐端到端流程、各系统输入输出及数据责任，再逐项核颗粒度、财历、主数据和字段定义；12/8 拟对齐版本、审批和发布，以及各步耗时与系统错峰上线安排。审批和跑数时间应能配合 FP&A 的实际预算／预测日历。原会前材料中的日期和时长是工作安排；本次三方口头回复进一步确认了两天的可参加性。关键发言见 07:48–13:23、25:17–29:59、44:34–48:28、55:16–59:57、01:04:34–01:10:15。

**资料依据。** 会议发言按带时间戳的逐字稿核对，步骤号、系统名和图上 TBC 与单页流程图对照。随附录音可完整解码，时长约 1 小时 10 分 32 秒，与转写末条 1:10:21 相符；未独立逐句听校。 [会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-c4cb9ea74f288191bb4ab8d072119dde_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [目标流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-cc7d841515b88191a7967a21b9ec0ff4_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-f0a9751082c08191985d700821c4f743_15583dc88e508191963b6ed2390f4d47&account_id=personal)

前版记录：版本：v95 · 2026-11-25。补录Ivy对11月24日及12月1日Planning Tool周会的书面要求，明确UAT、培训、9+3F全部模板与100K模拟数据条件、CAPEX最终建议；核对三系统数据流为11月20日同一首稿的补充来源，未新增方案签认。

## Ivy对Planning Tool周会的书面要求（11月20日、24日邮件，11月25日收录）

两封邮件均由Ivy发给Vivian、Sampson，抄送Dennis、Andy，是两次周会的会前议程要求，非会后决定或重复副本。已核顶层正文、发送时间及引用会邀，无内嵌附件。日期按北京时间：

- [11月20日12:29的邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-527d93d6b99081919ac3edbff9ec278d_15583dc88e508191963b6ed2390f4d47&account_id=personal)对应**11月24日10:00—11:30**周会。
- [11月24日12:24的邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-899ae7e576c88191be73efd54f472361_15583dc88e508191963b6ed2390f4d47&account_id=personal)对应**12月1日10:00—11:30**周会。原会邀6月18日的发送日期是循环邀请来源，不作为本次讨论日期。

### 11月24日议程的原始要求

| 主题 | Ivy要求准备或讨论的内容 |
|---|---|
| UAT问题及验证 | 演示负数录入；审阅全部UAT问题，逐项给出预计关闭时间。负数演示不等于所有模块／字段都允许负数，仍须结合各模块规则验证。 |
| 测试者反馈及变更沟通 | 收集测试者、尤其各市场的使用反馈，用于change management，不限于系统缺陷计数。 |
| Dry Run支援 | 准备演练，说明Novus如何投入支援资源；未在本封指定人员或承诺时段。 |
| CAPEX模板 | 澄清伍琦团队为何在其参与设计的模板上遇到录入困难；这是待解释问题，不能据此归因为用户不会操作或设计一定无误。 |
| 终端培训 | 明确参加者、培训材料、讲师，以及培训前须准备的访问权限、流程图、模板和模拟数据。 |
| 面向FP&A的说明 | 解释Planning Tool愿景、为何按模块设计，以及为何采用现有entities结构；培训须帮助业务理解设计和操作流程。 |

这些书面要求与本档11月24日上午UAT／Scope两场会议记录衔接。邮件本身不证明演示已完成、反馈已收齐、问题已修复或培训已就绪。

### 12月1日议程：从问题反馈推进到就绪检查

1. **UAT进度与签收**：汇报当前进展及能否签收。原文为询问，不构成UAT签收；11月17日Model Building签收继续与UAT及上线审批分开。
2. **培训准备与可参加性**：核培训材料、议程、数据准备，以及终端用户是否能参加；不能仅列一个培训日期就视为就绪。
3. **FY27 9+3F Dry Run**：核Novus支持及终端用户可参加性，Ivy明确要求**全部模板填齐**。若9+3F此前未妥善准备`>100K`分段资料，允许该部分使用模拟数据。此为有条件的演练数据安排，不扩展为全套9+3F均可用假数，也不证明100K的价格字段／币种／边界已统一。沿用11月24日会议的要求：模拟值须清楚识别，不能当成正式历史比较数。具体CAPEX在线可行性和替代方案仍须按后续建议确认。
4. **演练日期与上线沟通**：邮件列“Dec 21, 22 and 29?”并要求讨论Go-live communication。三个日期与11月24日会议的工作排期一致，但本封仍带问号；不能推定全体用户及Novus资源已确认，亦不以此取消或批准既有培训、上线及公告安排。
5. **CAPEX方案收口**：Vivian、Sampson须跟进伍琦团队，带回CAPEX模板的最终建议。邮件未给出最终建议内容、批准人结论或已落实的替代路径。

**Sampson的准备重点**：与Vivian、Dennis衔接问题关闭／复测及签收状态，收集市场用户反馈和可参加时间，核培训及Dry Run资料、Novus支持和全部模板准备情况，推进CAPEX最终建议并准备上线沟通。两封邮件的收件关系与既有任务分工共同提供跟进依据，不把每一项都改成Sampson单独执行或已经完成。

原循环周会说明要求回顾上周进展、对齐下次会议预期产出及参会人，议程提前一周更新。本轮据此保留“会前写清需要什么产出和谁参与”的工作要求，不新建或更改日历／定时任务。

## 三系统数据流首稿重复来源核对（2026年11月25日收录）

本轮[赵秋红回复邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-50f118651dac81919f37dd7e697d4c39_15583dc88e508191963b6ed2390f4d47&account_id=personal)发送于**11月20日21:48**，正文仍为提交三系统数据流图first draft并请Sampson反馈，引用11月12日22:52的双语需求。它对应本档已收录的《意臣首版三系统数据流图》同一邮件与首稿，不是11月25日的新方案或批准。邮件有一张内嵌PNG；[用户单独提供的图片](https://chatgpt.com/library?file_id=libfile_fde3_f-34e79863d8808191abe697b3bbdcbcc6_15583dc88e508191963b6ed2390f4d47&account_id=personal)与原图内容相符，但尺寸／编码不同，不是逐字节相同的文件。

**本轮按图再次核实的讨论路线**：FP&A提供开关店／翻新计划与金价假设，AI SF结合实际门店及Actual RSV生成趋势；三种情景进入BI展示，图中中性情景另连PT。PT的财务调整及最终调整进入BI供审阅，最终调整差额另直接回传AI SF；AI SF分到门店、加回趋势，再由FP&A参与周度调整，进一步分货类，最终分别向DSC提供周×店×货类×版本、向PT提供Driver×月×片区×货类×版本。图右侧I/O摘要为简化说明，不能代替逐项接口字典。

**继续沿用的未决点**：

- AI SF／BI承接同店分类和汇总的最终分工仍待验证。原请求写AI SF直推PT、无直接BI—Workday连接，首稿却有PT调整流向BI；两种方向和用途需明确，不能据图将BI定为所有数据的必经层，或将同一供应商绘图视为三方接受。
- 三种情景如何选版、谁批准、是否仅中性进入PT尚未定；Driver并不自动等于已确认的因果贡献。初段PT Trendline框无Category、后段Forecast含Category，需分别核Novus的接收要求。
- 门店分配、拆周及货类分摊是图中处理顺序，算法、月周勾稽、审批版本、与11月24日`_G`／`_G_R`方案的对应及调整防重复规则继续待定。
- 原请求明确DSC门店目标来源应标TBC、补库存／OTB回传。当前首稿仅画AI SF→DSC的预测输入，未画DSC库存／OTB回路，右侧也缺DSC I/O摘要。保留来源待三方确认及回传缺口，不能将未画出的链路理解为取消；ICS→o9自动期初库存来源仍按既有目标流程保留。
- 原约定“先Novus核可行性，再与DSC复核，随后会前给三方”仍是后续步骤；本邮件未附完成回执或签认结果，SF002签收前置未因重复收图而满足。

本轮仅增量维护共享工作记忆和当前事项摘要。原邮件及图片保留不改，其他项目历史完整保留；没有据此更新需求Tracker、流程图、日历、GitHub、Linear或向他人发送消息。

前版记录：版本：v94 · 2026-11-24。补录CTF单据改版邮件与Ivy对中国区折扣打标、净ASP和AI SF适用性的追问。

## CTF 单据改版与 AI SF 折扣数据（2026年11月24日收录）

这是 Loyalty 征询各市场对客户单据版式的意见，以及 Ivy 由此提出的后台折扣数据问题。邮件按原始发送时点（北京时间）去重记录。当前已取得 Marx 对本次改版范围的说明，CN 现有数据及交易标签适用性仍待确认。

| 日期 | 邮件内容及行动 |
|---|---|
| 11月20日 11:17 | Annie Chen（Loyalty）会后发稿，征询各订单类型的拟议客户单据版式、当地市场要求及需增加的信息，意见反馈日期为**12月4日**。此日是版式征询期限。 |
| 11月23日中午及13:16 | Jess 建议 HKM 财务意见对接 Anthony 和 TT，ID 对接 Flora，并询问是否已联络中国区财务。Kirsten 回复 HKM、CN 已分别开过对齐会。单据拟列原价、优惠、积分抵现和最终售价，她称票面金额在 ICS 及 BI 报表有对应 TC。ID 推出 CTF 积分机制时拟增加基础积分赚取和抵现 TC，额外积分优惠（point inflation）另设 TC、另开会讨论。依 Kirsten 当时说明，该 TC 议题独立于票面设计。 |
| 11月23日 13:42、13:45 | Ivy 问 Marx／ICC，新单据下后台数据能否识别折前牌面价、各类优惠金额及净 ASP，以及系统如何打折扣标签。随后转给 Anita、黎新洪，抄 Vivian、Sampson、王子欣，追问中国区是否有同样口径，并指出正确打标可用于 AI 促销分析与销售预测。 |
| 11月24日 17:25、19:29 | Marx 回复，此次单据调整的目的是让客户看清牌面价与最终实付之间的关系，相关系统沿用现有后台数据、定义及存储方式。未提供字段字典、交易样本或中国区对照。Ivy 后续回“Got it. Thanks!”确认收到。版式签认、实际覆盖及 AI SF 数据验证结果仍待对应证据。 |

**票面示例。** Ivy 转发内嵌《CTF單紙調整.pptx》（24页）。第3–23页是HKM保证单调整及订单类型样例。第4–5页显示逐件拆列一般优惠、基础积分抵现和额外积分优惠，票尾列品牌零售价合计、价格调整合计及实收金额合计。第5页示例为牌面价10,000减一般优惠500、基础积分抵现500和额外积分优惠1,000后实收8,000。价格调整合计也可能含旧货回收抵扣和其他调整，指标须按构成核对。第6页起按零售、预收／退订、退换、金箱及其他类型区分显示逻辑。第24页关于退货／无效交易扣回积分和开单时出示有效会员号的条款待 Legal 审阅。票样、积分规则参考与市场实际配置各自保留证据。

**与 AI SF 数据调研衔接。** 将 Ivy 关于 CN 折扣打标的追问接到11月24日数据调研的折扣及会员字段事项。核实 ISS／ICS 销售及关联数据、BI 报表中可取得的订单行字段、TC 字典、市场及渠道覆盖、历史起点和样本金额勾稽。需要区分一般促销、基础积分抵现、额外积分优惠、退换货、旧货回收和其他调整。净 ASP 要按 Finance 确认的净销售金额及销量口径计算，票面实收合计仅作为交易核对参考。Kirsten 对 ICS／BI 对应关系的说明是一条核查线索。中国区实单是否能逐项还原、标签完整性及数据湖可用性仍待验证。邮件只将 Sampson 列在抄送中，未单独指派交付人与完成日。纳入 AI SF 驱动因子仍需业务规则核实及模型验证。

来源：[Ivy 向 Marx／ICC 提问](https://chatgpt.com/library?file_id=libfile_fde3_f-b2324d260408819197a6f192b8378e13_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Ivy 转 Anita／黎新洪及内嵌24页单据方案](https://chatgpt.com/library?file_id=libfile_fde3_f-bc948660306c8191982a53fff0a64c1b_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Marx 回复](https://chatgpt.com/library?file_id=libfile_fde3_f-42845ae94c3c81918e278555ff547c9d_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Ivy 收到确认和完整邮件链](https://chatgpt.com/library?file_id=libfile_fde3_f-e20e113ee7648191875ba16d12b6dbaf_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

前版记录：版本：v93 · 2026-11-24。补录AI Sales Forecast版本控制与数据调研两场会后纪要，更新正式发布规则、数据核查进展及深圳集中办公行动。

## AI Sales Forecast 版本控制及数据调研会议（2026年11月24日）

下文按韩慧会后发送的英文纪要与所附中文纪要记录。两份单独上传的中文纪要均与对应邮件内嵌附件逐字节一致。对照 v88 数据调研阶段总结、v90 专题截图、v91 三系统目标流程和 v92 会前方案。阶段性共识、方案可行性、正式签认及执行结果各自按可取得的证据跟进。

### 15:00–16:00 版本控制专题

纪要列意臣赵秋红、戴婷、倪晟宇、王敬超、韩慧、钱家晨，CTF 有 Ivy、Anita、胡志军、黎新洪、Sampson 等。韩慧当天18:40（北京时间）发出会后确认稿。[版本控制会后邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-3abd345e16008191ac24336f05bf91f9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [版本控制中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-35004611cb948191be4a3fb04cc639ff_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 主题 | 会议纪要及后续验证 |
|---|---|
| 周期与版本溯源 | 预测周期、模型重跑、财务审阅、正式发布是不同维度。命名草案覆盖年度预算、季度滚测（3+9F、6+6F、9+3F，前、后数字分别表示已有实际数和待预测的月份数）、月度滚测及周 Outlook。周期内初始模型 Trendline 与各轮业务调整分别编号。CTF 要求记录差异、父版及每轮审阅人，审阅阶段和轮数按业务流程配置。 |
| 正式发布 | 阶段性共识为设独立的 `Final` 状态，任一经批准的迭代可成为正式版本。项目组拟设置单独标识，具体实现须核 o9 能力。拟议流程为 AI SF 产出 Trendline，Planning Tool 承接财务调整与多轮审阅，Finance 确认后正式版回传锁定，按需拆分供 DSC。各下游收到的输出须带明示版本状态。 |
| 三类重跑 | Actual、假设或 Driver 更新后重新预测。What-if 保留基线，另跑平行情景供比较。准确率持续偏离预期时重训或校准模型。何时全量或局部重跑留模型优化阶段，具体阈值、流程及版本变更规则仍待细化。 |
| 金价情景 | 业务可提供多套逐月金价路径作比较，±5%可作示例，避免作为固定模板或唯一触发规则。项目组比较月均价、月初／月末价及组合口径，会中未定最终输入字段。沿 v90 样表进一步核价格单位、实际截点及假设生效月。 |
| 三系统交付 | 共享图示列门店×周×货类以及月、季、年汇总。除 RSV 外，Qty 是否一并提供 DSC 支持其后续拆分须确认，具体字段、粒度、接口及发布路径由 AI SF、Planning Tool、DSC 三方对齐。图示交付粒度仍需与建模粒度及各接口口径分别核对。 |

**后续责任。** 项目组验证 o9 能否支持周期命名、多轮版本、派生溯源及正式状态，并据结果改方案。项目组和 CTF 相关团队确定金价输入字段。AI SF、Planning Tool、DSC 各项目团队确认正式版回传及发布流程与 RSV／Qty 粒度和接口。纪要按团队列责任，具体人员和期限待确定。

**与提案衔接。** `_G`／`_G_R`、`V0a/V0b`及各轮`Final`继续按原材料追溯。会后纪要确立独立正式状态的原则。集团与区域标签的最终名称、批准／锁定人、与三系统流程节点的映射、已发布后更正及旧财务调整继承规则仍待确认。原会邀列 System／Adjusted／Consensus、13周 Outlook 和已发布版重跑等讨论项。锁定、重新发布与消费端切换待案例验证。局部采纳金价情景仍可用「指定市场及月份」例题验证追溯。

### 17:00–17:30 数据调研汇总

纪要列意臣戴婷、倪晟宇、王敬超、韩慧，CTF 有胡志军、黎新洪、孙永琨等。韩慧当天19:21（北京时间）发出会后确认稿。旧会邀排到18:00，本次会议时长按会后纪要。 [数据调研会后邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-2a2bd549bf888191ac43b339e223474b_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [数据调研中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-218a288c8950819197f1df3fad447b1c_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 议题 | 新进度及证据边界 |
|---|---|
| 数据可用性 | 纪要称 DSC 提供的门店／产品主数据、销售日表及库存周／月表基本支持中模初步建模，门店分组编码、双语描述及团队分组待补。沿 11月23日记录继续核库存周表覆盖、字典中「周末存货」标记、字段可靠性及源表关联。 |
| 工程、历史金价及手工台账 | 工程表已取得部分历史记录，补旧手工台账的工程起止并用实际销售辨识影响期。未来开关店／装修计划沿 v88 追踪。补 CTF 每日实际黄金挂牌价及历史调价、营销活动与计划。日挂牌价、外部历史金价和未来月度 What-if 假设应分别识别来源及用途。 |
| 商品建模候选与输出 | 深圳探查比较牌仔及中模，验证 `牌仔 → 中模 → 业务小类` 的归集和同一中模跨业务小类的归属，判断商品销售组合变化造成的 ASP 和折扣波动在中模层有无损失。下钻至牌仔需重新评估数据颗粒度及连接字段。最终建模粒度待定。业务小类预测输出及11月23日 Ivy 对交付层级的指导仍以各自原记录追溯。中文原文「牌仔」应保留，英文稿的 SKU-item 涉及具体数据键时另核字段定义。 |
| 折扣与活动 | 已经业务沟通取得部分折扣信息，仍需入数据湖及落实政策与实单关联。用交易核实各门店实际折扣，比较节日前后及历年同期，核货类、渠道、会员差异和跨活动是否重复出现。新品上市、成熟阶段及营销排除条件的关系待验证。即便最终以中模建模，也要先解释活动、折扣与成交记录的对应。 |
| 会员数据 | 按预测所需优先核 ISS 销售及关联数据的会员消费标识、折扣类型、积分使用，必要时再对接会员团队。检查不同门店会员／非会员占比、会员专享与常规营销区分，以及会员等级权益差异是否值得细分。会员数据依公司数据保护要求处理。 |
| 客流、聚类和模型框架 | 部分门店客流已取得，覆盖仍不全。先按历史销售（纪要示例为客单价、件数、走势）聚类，再按已有客流核周末和节假日的模式及组内／组间差异，验证后评估差异化建模。客单价及 11月23日提到的 ASP 分别核定义。CTF 要求方案交代门店分组依据（城市、消费能力、商品结构等候选）、商品归集依据、建模和输出粒度、金价／折扣／活动等 Driver 交互，以及 Qty、ASP、RSV 的分模推导或独立预测后校准关系。 |

| 计划时间 | 纪要行动 |
|---|---|
| 11月25日 | 整理数据需求和未决事项，与数据团队核覆盖、缺字段、关联及中模归集规则。 |
| 11月26日 | 对接相关供应商核现有商品折扣分析、底层数据和计算逻辑。CTF 已安排进一步沟通，纪要未点名供应商。 |
| 深圳集中办公期间 | 验证 ISS 会员字段及关联，必要时对接会员团队。对照牌仔／中模分析商品组合、ASP、折扣及会员因素，形成门店／商品聚类、Driver 与量价指标的初步模型框架。 |
| 11月27日 | 组织阶段性方案汇报，讨论模型方向并推动建模粒度选择及后续方案收敛。 |

上述为计划，逐项个人责任及完成证据待确认。11月23日的牌仔映射、交易折扣及会员关联探查计划继续作为技术验证分项。11月27日阶段评审的完成和建模定案以后续会议记录为准。

前版记录：版本：v92 · 2026-11-24。补录意臣版本表及流程图的重复附件核对。

[Version Control(2).xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-f29532a0756c81919039892c7f1b4465_15583dc88e508191963b6ed2390f4d47&account_id=personal) 与 [flow-en(2).png](https://chatgpt.com/library?file_id=libfile_fde3_f-efbf2cd1a8ec81919ebead6607a8232b_15583dc88e508191963b6ed2390f4d47&account_id=personal) 分别与此前的 (1) 版逐字节一致。两者作为会前方案的同源副本留档。Excel 仍以 V0a/V0b 表示趋势线，以 V1Final/V2Final 表示各轮冻结，第 15 行的 Budget_V6 对应门店 RMIP 用途仍待确认；流程图仍在多个节点使用 Final。会议展示的集团定版 `_G`、区域确认 `_G_R`、三类重跑和金价 ±5% 情景见 v90 会议材料，尚未同步到这两份附件。v91 三系统目标流程图继续单独引用。

前版记录：版本：v91 · 2026-11-24。补记三系统目标流程图的本次来源与版本控制专题的衔接。

## 三系统目标流程图复核（2026年11月24日收录）

[本次提供的《CTF_Target_State_Flow updated.pptx》第1页](https://chatgpt.com/library?file_id=libfile_fde3_f-ba29dd6ef170819195b4637e0be5ac99_15583dc88e508191963b6ed2390f4d47&account_id=personal)与11月20日已收录的同名档件相比，仅文件修改时间及总编辑时长属性变化，幻灯片、备注及其他内容一致。本次档件的修改时间为11月20日10:40（北京时间）。16步流程、三道审批和月度滚测时间带详见v74专节。**WD5 Topline、WD15 库存、WD18 P&L**继续作为月度滚测的拟议管理层审批点，具体工时和接口SLA待确认。

三方会结合v90版本专题，细化步骤6.3的Topline定稿、9.1–9.2的RGM审阅及门店周目标、10.2–10.3的DSC及Planning Tool接收之间的版本关系。需要将供应商提出的 `_G`／`_G_R` 标记对应到批准人、锁定范围和发布批次。图中10.2的DSC传递路径、店×月的ASP／折扣／件数对账基准，以及DII调整后的财务联动均标为待定。步骤12.1后续绘制应援用10月22日图中的 **ICS → o9 自动集成**标注，实际接通、字段及历史覆盖留待验证。

前版记录：版本：v90 · 2026-11-24。补录意臣版本专题展示的 G／G_R 标签、重跑分类、金价情景与月度金价模板。上午 Planning Tool 会议沿用 v89 专节。

## AI Sales Forecast 版本控制专题及金价假设样表 2026年11月24日

本次以 Sampson 提供的四张会议截图为依据。下表区分供应商工作表已写明的设计、财务示例及需要在蓝图进一步确认的规则。11 月 20 日会邀记录仍可用于追溯原始问题。

| 主题 | 供应商当日展示 | 财务使用及待确认事项 |
|---|---|---|
| 集团定版与区域确认 | 供应商拟用周期后缀 `_G`（Group_Final）标记集团预算定版，用 `_G_R`（R = Region Confirmed）标记 RGM 调整后、供库存侧拆分使用的版本。两者用于区分全国预算和拆分后预算，起锁定标记作用。流程图仍沿用若干 `Final`。 | 下一版应将两个标签对应到具体流程节点，明确谁确认／锁定、生效范围、何时推送，以及更正后各下游接收哪一批。截图提供了命名提议，尚无生产锁版或端到端发布证据。 |
| 重新预测（Re-forecast） | 保持模型参数，更新实际数、假设或驱动后重新生成预测。示例包括年度预算、季度／月度／周度滚动预测。 | 仍需演示旧基线的财务调整如何选择性沿用至新基线，尤其是促销等已被新基线吸收的情况。 |
| 平行情景（What-if） | 保留原基线，另跑情景比较。表内明确列出金价上浮或下调 5%；其他例子包括营销日历更新、周内新增活动、门店开关／翻新／转营清单变化、新品或产品线推出、调价信号。 | 金价 ±5% 为演示情景。下一步核对情景如何命名、如何绑定同一条金价路径与预测基线、怎样比较结果，以及仅采纳一个市场或几个月时如何留痕。 |
| 模型重训（Model retraining / recalibration） | 当准确率低于用户预期时，考虑重新估计模型参数或系数。对全量或局部重跑，表中明确写作模型优化阶段进一步确定。 | 触发门槛、审批、适用范围及新旧模型验证仍待细化。不可由截图推定局部重跑已可用，亦不可将每次更新金价路径等同模型重训。 |

**财务金价输入。** 样表将 FY26 PY、FY27 Budget 与滚测版本并列，按财年 4 月至次年 3 月展开，并展示全年及 Q1–Q4。6+6F 与 7+5F 的实际截止月不同，7+5F 中 4–10 月为 Actual，11 月至次年 3 月为预测。市场金价（USD/oz）分期初、期末及期间均价，另列 HKD/g 和 RMB/g。做敏感性比较时，应记录所选预测版本、对应月度价格路径、价格字段、单位、实绩截止月与变动生效期。截图未给出季度或年度均价公式、换汇规则、零售牌价传导或正式审批记录。

**对会前评审的更新。** 后续与 Yichen 沟通时，保留供应商已明确的三类重跑、平行情景及 G／G_R 标签。继续以同一 6+6F 案例验证三件事：原基线与调整组合能否追溯，金价情景被部分采纳后能否追溯到市场和期间，已下发后更正能否区分原发布版、新批准版及 DSC 实收批次。这些属于 Finance 的验证问题。

来源：[版本标签与重跑分类表](https://chatgpt.com/library?file_id=libfile_fde3_f-4287521d7880819190c540263f3b7be9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [金价年度与 7+5F 样表](https://chatgpt.com/library?file_id=libfile_fde3_f-b6a5ff98d82c81919a87224172a00704_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [6+6F 与 7+5F 金价对比](https://chatgpt.com/library?file_id=libfile_fde3_f-1d61a46ba3708191bf8085bcaf7cc1b1_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [To-Be 流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-ec35a61ddadc8191ae6573a563ae43e1_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

同批附件中的 [Budget System Requirements & Planning Scope Alignment Meeting 转写](https://chatgpt.com/library?file_id=libfile_fde3_f-e12874f835f08191a73a37708dd7c765_15583dc88e508191963b6ed2390f4d47&account_id=personal) 记录 11:30–12:02 的 Planning Tool 会议。其预算调拨、Dry Run、页面布局、系统管理员与提交延期等内容已记入下方 v89 专节，保留为同场会议的补充出处。随附[录音（70）](https://chatgpt.com/library?file_id=libfile_fde3_f-583d5aacd5b48191b4de77133f64de40_15583dc88e508191963b6ed2390f4d47&account_id=personal)时长约 32 分 25 秒，本次以带时间戳转写核对上午内容，未逐句复听。下午 AI SF 的会中材料以四张截图为证；AI SF 正式发布权责仍待确认。

前版记录：版本：v89 · 2026-11-24。补录 Planning Tool 一期当日两场会的 UAT 复测、FY27 9+3 Dry Run 范围、培训与版本治理，以及 Ivy／Vivian 交办 Sampson 的事项。以下是 11 月 24 日上午的会议安排及决策边界，实际执行、签核和生产权限另待证据。

## Planning Tool 一期 UAT 复测与 Dry Run 范围对齐 2026年11月24日

**来源与顺序**：10:00–11:18 [UAT Issue Closure, Training and Dry Run Schedule Arrangement](https://chatgpt.com/library?file_id=libfile_fde3_f-a9bfa0e2aa748191b888fcf51890187d_15583dc88e508191963b6ed2390f4d47&account_id=personal)，11:30–12:02 [Budget System Requirements & Planning Scope Alignment Meeting](https://chatgpt.com/library?file_id=libfile_fde3_f-45e5d57cdc0c81918504e807dfd1f29a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。依两份时间戳转写分析。随附录音 (71) 对应 UAT 场，(70) 对应范围对齐场，已核时长与对应关系，未独立复听。后场以 Vivian、Dennis、Sampson 的对话承接前场 Ivy 指导，不能将后场的表述直接归给 Ivy。此前邮件范围表仍作历史草案。

| 主题 | 本次安排及判断边界 |
|---|---|
| UAT 复测及签收 | Dennis 争取 11/26 下班前完成首轮修复，按模块逐批通知复测。测试人复测后标 Fixed，仍有问题则重开并写明原因。Ivy 请 Sampson 确认测试人近日休假，优先排将休假者，顺带询问系统使用反馈。Dennis 口述 12/4 为 UAT 最后一天，既有计划 12/3 为签收目标，须厘清测试截止、实际签收与 Workday 生产部署前置时间（Ivy 提到 7 天，口径待确认）。Critical＝0、High＝0、每模块 Low≤3 的历史门槛未因本会改变；配置、复测及签收均待执行证据。UAT 46:12–47:26、51:00–55:27。 |
| UAT 业务与系统问题 | P&L 集团调整采用 Group Elim 入口，保留市场提交原数，Dennis 在培训中教 Yetta、Aaron 具体操作。库存周转基于 P&L COGS，另需库存侧调整行处理金价或周转口径，保留差异解释并复测；仓库 COGS 需核市场总额。BS／CF Currency Realignment、Topline 汇总及科目排序、个别导入／导出意见继续处理。报表保留负值／差异红字，常规输入页能力另计。PT／K Gold 按既有分类归入 PT 或 K Gold，无独立 Gold Palette 项。UAT 08:00–25:35、41:51–44:05。 |
| Dry Run 日期、人员及支持 | 最新工作排期为 12/21、12/22、12/29，Dennis 后场称已沟通该三天。29 日用于补做、库存合并与 CF 尾项。Arthur、Jay 12/23 休假，Jay 12/29 才返回；Elsie 协调 Vicky。Vivian 建议现有 UAT 测试人主做、潜在上传人可旁听，具体人选由项目组定。Vivian／Sampson 确认业务主备、休假、AM／PM 和提交顺序，建议 Topline→P&L→库存及 CF。拟每日 3 小时 Teams Office Hours，Fiona 为候选，Dennis 选人、交接及确认覆盖时段。UAT 56:07–01:02:00、01:07:19–01:10:31，范围 02:58。 |
| Dry Run 范围更新 | Ivy 明确要求纳入 A&P 项目及 Professional Fee 明细，以保留 FY27 9+3 供 FY28 Budget 比较。Vivian 随后将原 Best Effort 并入 In Scope 的更新方向包括额外费用及 CAPEX 模板。后续逐项核修订版范围和实际在线可行性。Store CAPEX 仍按原草案评估，若线上不可行，原草案由 Ivy 决定线下处理或 CAPEX 单独并行，未确认全 FP&A parallel run。100K 价带有真实数据即用，缺数可用标识清楚的模拟值验证上传；价带补充数不进入主 P&L，模拟值在后续真实比较中须单独识别。原草案中库存 100K 仍待核可用数据与具体做法；未定汇率、ASP／挂牌价等跨系统口径。UAT 01:03:28–01:07:19，范围 02:58–04:10。 |
| 页面口径与底版 | Topline 100K 只展示 RSV、Qty、ASP；Revenue 页展示 Revenue；NGP 页展示 Revenue／COGS／NGP。Revenue 按货类及价带流入 NGP，减少重复输入。Dennis 称已按 Yetta 需求改科目层级以支持小计，仍需更新布局；按最新 UAT Base 核定修订，旧 Budget 版可能显示旧布局。新周期复制时核所用底版及继承的配置。范围 04:56–10:21。 |
| 费用主数据 | Vivian 请 Sampson 向 Yetta（Professional Fee）及 Jess Mok（A&P）重收实际使用的 Department，核是否齐套，并确认 COA 选项、遗漏项及对应编码。Department 按汇总职能，Cost Center 保留明细，以免把内地原 300+ 层级直接当用户下拉项。此次 CAPEX 用 Capex Type。此前草稿向两位业务争取 11/25 下班前回覆，会中给 Dennis 的汇总目标为本周或下周初，未证明邮件已发。范围 10:44–12:22。 |
| CAPEX 沟通 | Ivy 要 Vivian、Sampson 协助伍琦解释已对齐的统一模板并先筛反馈。Vivian 要 Sampson 约 11/25，备选 11/26，伍琦须参加，拟同唐金科、胡靖若开会，邀 Dennis 视情况参加。重议 Ivy 提过的假设时请 Ivy 参与。区分培训、真缺陷与额外设计请求。A／R 单金额、复杂支付／分摊和市场权限未因讨论新增字段或批准；非标准付款可以评估线下测完再提交，一期提交结果与二期驱动式规划分开。UAT 25:35–40:50，范围 13:37–15:35。 |
| 9+3 端到端流程与权限 | Ivy 请 Sampson 1–2 天内先找 Yetta／Aaron 对业务，再请 Dennis 校验系统，12/1 向 Ivy 等走读。流程应覆盖建开版本、通知、提交、查齐套、汇总复核、更正重提、锁版及复制，标清责任、依赖、通知方式和权限；通知自动化及局部重开方式待实测。后场 Vivian 明确她与 Sampson 共同做系统管理，按 Forecast Calendar 控制开关版本，超期由 Ivy 批准，市场提交／下载自查，HQ 参与复核。Aaron 是否为额外管理员、主备及维护合同边界待定，无生产授权证据。Dennis 核 20 个编辑席位及只读合同定义、配额、权限、下钻。UAT 48:53–51:00、01:14:33–01:17:20，范围 16:16–24:30。 |
| 培训、审批与正式公告 | 12/17 拟做内部 FP&A 变更沟通及问答，解释 Excel 版本及历史 Actual 治理、一期提交及合并、二期驱动及未来愿景。12/18 拟终端培训，Dennis 提供议程、逐步手册及具体操作，覆盖 Levels、Group Elim、9+3 流程。Ivy 要先看内容；Vivian 或 Sampson 录制的负责人待定。12/21 项目讨论批准目标，Vivian／Ivy 确认就绪后由 Vivian 向 Karen／Patrick 申请邮件审批。Ivy 区分内部获批与对用户正式 Go-Live 公告，和 Dry Run 的先后待定。UAT 18:23–21:07、01:07:40–01:15:38。 |

**会前预算执行差异，单列跟进。** 范围会 00:24–02:58，Vivian 请 Sampson 在邮件中注明来源已调减生效，避免经办人重复调减，会中提到 Planning Tool 待调增但未提金额和订单。11/23下午[调拨沟通转写](https://chatgpt.com/library?file_id=libfile_fde3_f-ca891869b12c81918bc0b6d3a60c5d56_15583dc88e508191963b6ed2390f4d47&account_id=personal)提到 HKD 40,000 调减／调增和释放状态。11/23晚[Vivian书面更正](https://chatgpt.com/library?file_id=libfile_fde3_f-1cee26d52f98819192abcbbb560229e1_15583dc88e508191963b6ed2390f4d47&account_id=personal)明确 Novus 三方集成支持的 HKD 40,000 留在 AI SF、由 AI SF 提 PR。两段口头记录指向类似步骤，仍须由 Sampson 和 Vivian 对照邮件及 SAP 记录核金额和订单，确认是否同笔、是否需恢复 AI SF 额度和 PT 是否另有调增。暂无实际调增、恢复或新决定证据。

前版记录：版本：v88 · 2026-11-24。补录AI SF 11月23日数据调研阶段性总结，记录数据缺口、汇总假设及11月25日至27日的验证计划。

## AI SF 数据调研阶段性总结（2026年11月23日）

来源：[数据调研阶段性总结_20261123.pdf](https://chatgpt.com/library?file_id=libfile_fde3_f-5deb7a95f820819183b61cf869c50cd2_15583dc88e508191963b6ed2390f4d47&account_id=personal)，共3页。此为数据调研的阶段性资料，记录当时的数据反馈、汇总假设与拟验证方法。11月25日至27日的探查为计划，结果、字段可用性、驱动因子准入及蓝图口径待验证。结合11月23日调研阶段汇报中Ivy对预测粒度、重大促销和门店翻新的要求使用。

### 数据状态与用途

| 数据或资料 | 11月23日反馈及核查边界 |
|---|---|
| 门店／产品主数据、销售日表、库存 | 材料列已有门店主数据、产品主数据、销售日表、库存周表和月表；历史梳理列有库存周表，字典总表却将「周末存货」标为N，实际周表交付及历史覆盖待盘点。分店经纬度、零售分组与门店团队分组的编码及中英描述待核数据湖来源，直营与加盟转换时需核门店编码变化及历史连续性。（第1页） |
| 门店工程项目表与未来门店计划 | 工程部已交历史工程项目表。按实际营业状态及销售记录复核翻新、异常停业、开／关店及转营的时段和打标日期。2023年3月至2024年4月手工补录为此前建议，实际缺口以交付表核查为准。**未来开店、关店及装修计划仍待提供**，至少含门店标识、事件类型、预计日期。装修宜含预计起止日和营业影响。与11月18日工程数据调研衔接，供应商材料未给历史覆盖完整性或统一的翻新影响比例。（第1–2页） |
| 待补业务数据 | CTF历史实际金价、客流 `customer_flow`、折扣 `jwl_cn_dis_group_match`、业务分组 `product_group_dsc`。客流优先取 `customer_flow`，会员优先取CRM或交易系统。已列待补来源，仍需确认覆盖及可关联性。（第1–2页） |
| 财务和业务资料 | 历史调价表复核已成交商品挂牌价变化及生效时间，训练分析优先用销售日表三价。营销计划、折扣测算及分类映射用于确认政策与活动窗口，实际折扣与销量响应从交易取证。年度预算及季度滚测样例用于确认用例／输入输出，日销售拆分样例用于流程参考，本轮历史分析用销售日表。月度金价假设用于未来预测，历史验证使用对应历史实际金价。（第1–2页） |

### 粒度与验证方法

- **牌仔明细用于诊断，报告拟在业务小类层面预测。** 中间汇总暂用「国家地区 × 门店 × 日期 × `mould_item`」。有中模且维护中模货组时，产品主数据按 `stock_type + '_' + mould_no`，销售日表普通分支按 `material_type_c + '_' + mould_no`。无中模或无中模货组时，按字典用牌仔或订单资料生成组合键，包含货类、模号、货组、业务分类及系列。SKU键 `sku_item` 基于 `model_master_no`。先验证两边编码、漏配／重复及与销售日表的Qty和金额勾稽，再确定归集规则。建模、周度交付及三系统货类映射仍按各自专题确认。（第1–2页）
- **调价、折扣及商品生命周期。** 三价为初始价 `sales_org_price`、牌面价 `sales_selling_price`、实际成交金额 `sales_actual_price`（字典为RSV含积分，先核单位、金额及积分口径）。初始价对牌面价看调价，牌面价对成交金额看折扣。实际折扣率用同口径汇总后计算 `1 − Σ成交金额 / Σ牌面金额`，会员指标按统计层级去重。已成交样本只反映有成交商品。对定价类商品以实际日金价与可观察挂牌价检验传导滞后，交易间隔长时只识别变化区间。结合上市及状态分析生命周期，实际退市日期仅作事后验证。（第1–2页）
- **节日与折扣。** 以节日和全国活动窗口作为共同背景，按门店日比较节日前后、跨年及多活动窗口稳定性，检验货类／渠道／会员变化，区分商品销售组合变化与同款折扣变化。活动计划、交易折扣及业务因果归因分别留证。（第2–3页）
- **客流。** 先按Qty、ASP走势和各业务小类销售占比随时间的变化聚类。选有可比客流门店，在同一观察期及统计口径检验工作日、周末和节日表现，区分经过客流、进店客流、真实零值和缺测。仅在多个时段稳定观察到组内差异小于组间差异时，才考虑以典型客流作店群特征。客流是否入模及预测时点可得性仍待验证。（第2页）

### 11月25日至27日拟验证的事项

| 日期 | 计划检查 |
|---|---|
| 11月25日 | 牌仔 → 中模分析键 → 业务小类映射，核Qty／金额和三价口径，按门店×日期×业务小类重算折扣率。 |
| 11月26日 | 对齐节日及全国活动窗口，抽查开单模式、可识别营销优惠／会员优惠与原价成交，拆分货品组合变化和同款实际折扣变化。 |
| 11月27日 | 验证会员标识、优惠及积分兑换的关联和可识别贡献，记录无法归因交易并汇总拟用于小类预测的特征。店群客流验证继续跟进。 |

前版记录：版本：v87 · 2026-11-24。纳入Vivian发Dennis确认的一期Dry Run范围草案，记录Best Effort／100K及CAPEX备选决策边界。

## Planning Tool一期 Dry Run范围草案：Vivian发Dennis确认（2026年11月24日）

来源：[Vivian邮件《CTF Planning Tool - scope》及内嵌范围表](https://chatgpt.com/library?file_id=libfile_fde3_f-9edc681be9188191a33da6f582c41662_15583dc88e508191963b6ed2390f4d47&account_id=personal)。发送时间为11月24日00:11（北京时间；原属性为11月23日16:11 UTC），To Dennis、Cc Sampson。附件《CTF_Phase1_Dry_Run_Scope_Summary_Revised.xlsx》只有一个可见页 `Dry Run Scope`，范围表A3:F23，20个模块／报表行。邮件明确是**草案**，Vivian请Dennis确认能否接受；未见Dennis／Novus回执、Ivy批准、试测结果或更新后的执行排期。B列14行、C列6行；D列4处是部分模块下的细分项，与同一行B项并存，不能把这些模块整体算出范围。

| 草案分类 | 具体范围与检查点 |
|---|---|
| In Scope：门店与Topline（第4–8行） | 月度门店期初、开闭店、转营及期末数按直营／加盟／寄售核对；Concept按月末分类、合计对期末店数。按货类提交RSV、数量，推导ASP及mix。Signature Collection RSV虽在B列，原文仍标**Proposed**；拟核Collection＋Non-collection＝总RSV。SSSG用当期／可比基期RSV与数量四项输入，检查季／半年／全年ASP与SSSG。 |
| In Scope：基础财务、库存及OTB（第9–11、18–20行） | 按货类提交Revenue并勾稽P&L；Revenue转入COGS页、输入COGS，核NGP＝Revenue−COGS；提交SG&A及Other Income并核Reported GP／OP，SG&A费率以Revenue为参考。库存线上提交数量及金额，补充表对期末余额；成品及原料OTB均线上提交、对源表。本草案写月度BS及CF按CN、HKMO实体层上传并核余额与变动；具体入口、BS输入层和汇总分工需与早期UAT脚本的BS Group(Only)、CF CN(only)／HKMO(only)核对。 |
| In Scope：版本、合并及管理层输出（第21–23行） | 核Forecast版本、Actual截止月、市场和集团权限、FX及金价。市场合并后对NOP至NP，再开放一个市场重提、重合并并锁版，确认更正只计一次。为Karen生成Excel P&L及CFO Scorecard，将关键数字与更正追溯到锁定版本。此为拟演练的业务流程与证据要求；具体单市场开放机制、基线刷新及报表导出路线仍需实测。 |
| Best Effort：A&P和Professional Fee明细（第12–13行） | 尝试线上上传A&P项目明细、Professional Fee按科目／部门／成本中心的费用明细，并分别对P&L。线上不可行时是否接受线下处理尚待决定，表内未指派此项决策人。备注称Phase 1 RFP未含两种Expense Template；这项备注需与适用RFP／变更记录核对，不把它写成P&L内A&P或专业费科目整体排除。 |
| Best Effort：CAPEX（第14–17行） | Store CAPEX优先**评估可行性**：拟用有代表性的FY27 9+3门店项目及当前模板；若试测，核映射、导入、合计和系统支持的付款批次。唐金科及伍琦评估映射工作量、时间和所需支援；Ivy与Andy／Novus待确认。若线上提交不可行，由Ivy决定线下处理或另做CAPEX单独parallel run。Office／PSC试测内容引用Store，仍各自待Ivy及Andy／Novus确认；Store行的具体评估分工和备选路径未在Office／PSC两行另行指定。**IT CAPEX行Best Effort栏仅写IT Opex**，又注明Phase 1 RFP中IT OPEX范围外，Ivy及Andy／Novus待确认；不能据此认定全部IT CAPEX承诺线上。 |
| Out of Scope栏：100K分段（第6、9、10、18行） | Topline、Revenue、COGS／NGP及Inventory的100K分段均放在D列：Topline若后续试做，拟填高价带RSV／Qty、低价带倒挤、两档重算ASP；Revenue／COGS按价带并推导NGP。库存100K金额／数量另需单独决定并视数据而定。备注反映数据能否备妥不确定；保留草案列位，不把有计算说明或附数据条件视为已纳入本轮、已批准删除或已经解决价格／币种／边界定义。 |

**仍需确认的下一步：** Dennis回应整张范围草案；CAPEX按表内责任完成可行性评估并由Ivy及Andy／Novus确认，必要时由Ivy选CAPEX替代路径。A&P／Professional Fee线下备选与库存100K分别决定。11月12日提出12月18日后用FY27 9+3、12月21日当周演练，当前邮件未重新承诺日期，范围表只在Store CAPEX行明确样本版本；不由此批准全FP&A parallel run、正式UAT签收或上线。原邮件和范围表均保留原样。

前版记录：版本：v86 · 2026-11-23。补录Novus三方集成准备报价、豁免证据和AI SF预算及PR安排。

## Novus三方集成准备：HKD 40,000留在AI SF，由AI SF项目提PR（2026年11月23日）

Vivian于11月23日18:40向Sampson及黎新洪更正预算安排。**HKD 40,000保留在AI Sales Forecast预算，由AI SF项目为Novus提出PR，无需转至Planning Tool。** 当日18:05，Lydia请胡志军（Jun）安排AI SF PM申请PR，并附Novus报价及三家比价豁免资料。Vivian在最上层转发写由Jun推进，具体Ariba提交人和PR号以后续记录核实。Sampson和黎新洪负责按Vivian要求核实预算仍留在AI SF。12:35 Vivian请ICC在Ariba发起PR，此为请求，现阶段仍待实际发起、审批和PO回执。来源：[Vivian、Lydia邮件链及附件](https://chatgpt.com/library?file_id=libfile_fde3_f-1cee26d52f98819192abcbbb560229e1_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 环节 | 证据及适用边界 |
|---|---|
| 已取得的内部确认 | 9月22日11:22，胡志军同意周健蓉提出的用Sales Forecast已批准预算支持约HKD 40,000前期集成的处理方式。11月12日08:52，Ivy对Novus参与Phase 1范围外的三系统集成讨论及豁免申请回复“approve”，原邮件和附表截图一致。11月16日15:37，翁溢国回复无其他意见，请提交Novus报价留档。Lydia于11月23日将有关资料作为三家比价豁免批准转发。各节点分别留证。 |
| 豁免表与预算编码 | 11月11日填表按Continuity project申请，说明Novus熟悉Workday Adaptive Planning一期设计。表头仍列Finance FP&A Planning Tool、原Internal Order和ICC Cost Center。战略采购及其他签字栏在该副本为空。按11月23日晚邮件确定项目归属，PR实际使用的预算编码和系统审批以AI SF及Ariba记录核实。旧表头只用于追溯采购申请。 |
| 服务范围 | Quotation_CTF_T&M_v2已随邮件收到。服务涵盖与Yichen、o9讨论系统集成和数据流I/O，Novus内部准备和协调，以及形成包括集成架构在内的支持文档，供Planning Tool Phase 2后续实施方使用。此为Phase 1原范围外的前期对齐服务。实际开发、上线、一期扩项、Phase 2供应商任命及三方方案签认分别跟踪。 |
| 商业口径 | 报价v2为远程HKD 5,000／人日或HKD 625／人小时（8小时折算），实际工时按整小时计，参会、文档及内部讨论／准备可计时。参会只计Novus一人。实际应付为经CTF签认timesheet的工时金额与**HKD 40,000上限**两者取低。豁免表8人日是上限折算，实际用量按记录。9月邮件约定取消0.5人日起算、ICC（Lydia）及Finance（Vivian或Ivy）签核，并由Andy要求排会至少提前3个工作日。报价v2以整小时写法呈现，签核写ICC／Finance（或CTF按适用情况）。实际报验仍须对照执行口径。 |

**历史口径衔接。** 11月12日regroup的0.5天工时单位为当时讨论，本次有9月原往来及11月报价v2可核，引用按实际小时及封顶规则。报价、Ivy书面确认和豁免资料已取得。PR／PO、已签工时、发票、付款及工作交付仍待凭证。这笔费用独立于FY28 Budget P&L的IFRS18格式另一个约HKD 40,000初步估算，也独立于三方会的最终排期和需求签收（SF002）。

前版记录：版本：v85 · 2026-11-23。吸收任波截至11月20日的DSC进展通报，更新工作流进度、Rel 1／2边界、AP UAT与DP模型验证计划、三系统衔接及试运行前提。保留本周会差异及其他项目既有记录。

## DSC PMO进展：截至11月20日，11月23日通报

来源：[任波（Ren Bo，PMO）《[DSC]项目进展更新（截至11月20日）》](https://chatgpt.com/library?file_id=libfile_fde3_f-c5289a54787c8191998e5dd97a33469c_15583dc88e508191963b6ed2390f4d47&account_id=personal)，发送于**2026年11月23日14:34:03（香港／北京时间）**。已核完整正文及发送属性，未附文件。**11月20日是进展截点，23日是通报日期**；邮件汇报过去两周，并非新一次周会纪要或审批回执。与11月20日Ying Zhang周会纪要及PPT互相补充：本封给管理层进度、分阶段范围及后续安排；具体差异和市场UAT前置仍以周会来源追溯。

| 截至11月20日工作流 | PMO通报 | 如何使用 |
|---|---|---|
| MFP／OTB | 🟢 UAT进度 **95%** | 进度，不是用例通过率、跨市场覆盖率或签收；邮件未交代分母。 |
| AP（商品组合规划） | 🟢 开发配置 **40%** | PMO称开发进度已恢复正常；推进核心流程配置与测试准备，拟**12月中旬启动AP UAT**。这里是UAT启动目标，不能和11月4日材料的配置开发目标混写为同一里程碑或承诺完成日。 |
| DP（需求计划） | 🟢 开发配置 **80%** | 继续推进SIT、UI Review、UAT计划及场景脚本准备；不据此认定SIT已通过、UAT已启动或DP与AP同日开测。 |
| 数据集成 | 🟢 集成配置／开发 **95%** | 配置／开发进度，不是三供应商端到端联调通过、接口验收或SF002签收前置完成。 |

四项绿灯和“整体可控”为PMO状态判断。与10月23日AP详细设计90%、DP开发配置29%、数据集成90%的历史快照保留各自时间及统计含义；尤其**AP详设与开发配置不是同一分母**。本封没有新问题明细、UAT用例台账或关闭数，不用95%改写11月5日完整快照（71项、24项未关、其中6项P2）或当时79行脚本结果；也未给出P2关闭／豁免或港澳／海外实际开测、结束及签收证据。

**MFP／OTB仍先验证，再验收和试运行。** PMO称正在逐项核期初库存、成本率、期间天数与计算过程，同时比较牌面价法及成本价法。明确差异来源、验证系统结果可靠后，才完成UAT验收并进入试运行。这是周会差异核对行动的后续进展描述；尚未交逐表结果、容差、通过确认或最终算法选型。11月20日已明确的独立Reporting库存及海外数据映射仍按周会证据保留，不能从本封未重述推定取消、完成或结项。

**上线范围与时间不混用。** PMO重申按**11月底**推进系统上线及切换、**12月进入试运行**；这是当前目标，未给逐日安排、Go／No-Go结果、正式签字或上线回执，不能用来消除11月30日旧目标与PPT中11月23日—12月1日切换活动窗口的差别。Rel 1为MFP及财务OTB首阶段核心能力，包括MFP年度计划、成品OTB年度预算及财务视角OTB滚动，**不是整个OTB Dashboard一次上线**。Rel 2待AP／DP上线后引入商品及需求计划输入，形成商品视角OTB，与财务OTB比较及打和，完善滚动计划。本封未扩大为原料OTB交付、未取消此前记录的MFP滚动能力，也未重新给出AP／DP生产上线日期。DSC这些发布阶段与Planning Tool Phase 1／2、AP／DP部署步骤或OTB Dashboard分期不可直接互换。

**DP模型验证是独立工作流。** PMO报告o9数据科学团队已完成**促销驱动因子建设、多轮历史回测、国家至门店预测拆分能力部署**。其后拟在**12月中旬**用统一回测口径比较智能模型与传统统计预测的准确率及实际改善，并完成门店预测拆分验证。已经部署拆分能力与尚待验证效果不矛盾。邮件无测试样本、准确率数值、改善幅度、评估公式或批准门槛；不能声称智能模型已胜出，也不能拿DP模型回测替代MFP／OTB财务差异核对或AI SF准确率验收。

**三系统衔接。** PMO计划自**12月3日起**，以已对齐的三系统高层数据流及`Forecast → Planning → Execution Planning`边界为前提，不重议或扩大各项目Scope，细化端到端业务流程、交接输入输出、谁产出／谁接收、结果状态及版本，进一步对齐数据定义、版本管理、接口方式与实施节奏，避免重复计算和多套口径。与已有11月25日Warm-up／Q&A及12月3日、8日暂定安排并行核对；本封仅写开始日，未确认第二场日期、参会回执、接口／流程图签认或集成可用，不能据此算SF002达成。高层边界已对齐，不等于所有字段、阈值、版本和责任已经锁定。

**Supply Chain Excellence**：PMO确认DSC与该项目团队已建立联系，后续保持交流；未提出合并范围、资源或明确交付承诺，不凭本封将其等同于此前Weave／Supply Chain Operating Model工作。**下一次项目进展通报拟12月4日**，这是通报安排，与第七次SteerCo或三供应商会议是不同事项。

前版记录：版本：v84 · 2026-11-23。补录AI SF调研汇报实际进展、Ivy四项重点及Vivian／ICC对蓝图签认排期的意见。

## AI SF 11月23日调研阶段汇报 会议结论及后续验证

**实际召开与进度。** 11月23日召开调研阶段汇报，录音记录08:59–10:12。意臣报告，项目进入第4周，前三周12场访谈（9场财务、3场数据），8个主题已完成3个。五类调研产物（现行流程、输入／输出、人工规则、手工表单、因子及可得性）待财务复核。以上为会议当日供应商汇报口径。To-Be、直接多期预测与量价拆分的初步POC、相似门店处理新店冷启动等，后续仍需用完整数据及业务流程验证。此前预读稿和周报作为历史依据单独保留。证据：[带时间戳会议转写](https://chatgpt.com/library?file_id=libfile_fde3_f-03bb96de119c8191bf09497bd0b63d3d_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Vivian会后截图](https://chatgpt.com/library?file_id=libfile_fde3_f-e935b0825eb481919af9147623194d04_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Ivy四项重点

- **门店翻新（14:17–16:45）。** Ivy暂不签认临时店一律承接50%–70%销售。区分有无临时店、原店停业与复业销售曲线，意臣以实际历史数据验证规则适用范围。ICC另提醒品牌转型下历史翻新数据的代表性。
- **建模、交付粒度与三系统（23:58–28:58）。** 明确预测层级不下沉到SKU，具体货类和时间／门店建模层级待实证。供应商比较各层级数据可得性、准确率、数据量和运行耗时，区分训练输入和预测输出。输出须达到Planning Tool／DSC所需粒度或可汇总至其要求，三家供应商专题对齐货类映射。未禁止以明细原始数据作训练或验证，未批准固定IF／TF拆分或正式性能时限。
- **Qty、ASP与RSV（42:02–47:06）。** 支持量价分别预测，保留独立的直接RSV模型作对照／参照区间，联查量价同向偏差相乘放大等情况。明显差异应追查三个模型和量价逻辑后调整。意臣表示三模型已初步建立；基于约一周数据的初测不足以确定最终选型。ICC另提醒Qty和ASP相互影响。
- **区分折扣并管理首版预期（47:06–54:52）。** 日常折扣体现在基线，优先考虑春节／双十一等重大促销对ASP与Qty的影响，Anita团队聚焦重大活动资料，数据成熟后再优化。讨论中的准确率数字为示例，未形成新验收目标。

### 蓝图里程碑与跨系统依赖

- **1/21/2027蓝图确认是供应商拟议日期，待复核（1:02:30–1:10:37）。** Vivian指出1月FP&A预算提交高峰，请供应商明确初稿交付日与财务评审时段，再和Anita、Abby核实资源。Vivian转述且截图确认，Ivy希望签认前先看一版简要Demo。胡志军（ICC，截图英文名Hu Zhi Jun）明确同样担心节点偏紧，核心预测框架及AI SF／Planning Tool／DSC职责边界尚待对齐。没有决定改期。供应商拟留三周蓝图评审，方案设计确认暂排2/24，若蓝图节点后移，可能影响暂排6月下旬的UAT。
- **最近专题。** ICC关注门店×货类细粒度准确率与铺货差异，优先验证金价What-if快速拆量价、F／R之间替代、Planning Tool Phase 1的系统承接及三方边界。12月拟组织三家供应商对齐。供应商后续顺序包括What-if、Dummy Store／门店调整／RMIP、集成推送、同店增长与需求收敛。客流、天气、竞品、库存四个候选因子，待历史数据探查后另开专题决定准入及用途。意臣拟本周下半周到深圳加快数据探查，韩慧待确认人员和时间后向新红同步协调。

前版记录：版本：v83 · 2026-11-22。补录意臣11月23日阶段汇报两版、Sampson预读邮件及W3供应商周报，保留POC、口径差异和支持事项。

## AI SF 11月23日阶段汇报及W3供应商周报（2026年11月22日收录，供参考）

Sampson于11月21日上午将意臣的初步调研稿转给Ivy、Vivian、Anita预读，说明修订稿已有改善，并已要求意臣把To-Be补得更可执行。所引11月18日更新会邀明确**11月23日09:00–10:00（北京时间），12楼1215／Teams**，由意臣汇报。已核到会邀安排及预读发送，实际召开和讨论结果待会后记录。附件有22页中文为主的预读稿及另行提供的29页英文汇报稿，二者内容和进度统计有差异。韩慧另于11月22日19:17发送W3周报，覆盖11月16–20日。用户明确这批是供应商汇报参考，涉及现状概括、模型选型、POC数字、业务参数和里程碑时，继续标为供应商口径。来源：[Sampson预读邮件及内嵌22页稿](https://chatgpt.com/library?file_id=libfile_fde3_f-e7d20342de748191b331e234e885dde4_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [29页英文汇报稿](https://chatgpt.com/library?file_id=libfile_fde3_f-f90eb4d111ac8191bf87ef5395a384e9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [韩慧W3周报及三张表](https://chatgpt.com/library?file_id=libfile_fde3_f-4809f5d3aaf08191bb6b348ab5536e73_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 汇报前的原始要求及待补内容

| Sampson 11月18日发给赵秋红、戴婷的要求 | 供应商稿已覆盖及仍待补 |
|---|---|
| 按年度预算、季度滚测、月度滚测、周Outlook解释每项痛点由AI自动化、增强或解释什么，哪些保留人工或规则。 | 英文P8–12、P14–16已列门店级预测、What-if、规则显性化、模板采集与财务审批。还需四周期逐场景标明人工、规则、AI的分工、输入和输出。附带中文稿P7的As-Is图标明待Anita确认，英文P7是五类产物截图及名称。 |
| 比较Top-down与Bottom-up的利弊，按场景提出方法并说明哪些店型需要不同方法。 | 英文P16、P19–20提出财务自上而下设定／分配目标、模型估测未来表现，并比较周度Bottom-up与按月Middle-out，给新店及重开店候选方法。还需按周期说明各方案适用条件、舍弃方案及门店分组与切换规则。P16列年／季／月运行和周监控／需求交付，独立周预测、13周Outlook以及各周期冻结和发布要求仍待核。 |
| 驱动因子按系统取数、手工收集后数字化录入、假设等分类，说明AI SF与PT分工、影响指标、历史打标和Excel替代方式。 | 英文P21–22给候选来源、量价关联和回测准入流程。仍缺字段／数据责任矩阵、AI SF或PT的落点、带生效和已知时点的历史标记方法，以及手工模板如何移入系统。 |
| 对商圈、竞品、天气逐项说明来源、成本、覆盖、更新频率及用在历史清洗还是未来预测。 | 英文P28仅列天气预测有效期有限、竞品活动难取得及采购成本待核，客流仅部分门店可得，考虑与活动联用。待补来源、覆盖率、更新频率、历史与未来可得性、成本和采购责任，客流究竟进模型还是仅用于What-if仍待评估。 |
| 给尚未覆盖专题排期，列Ivy、Anita、Vivian或ICC需要决策／支持的事项。 | 英文P26给W4–W8排期并对部分会标Ivy指导，尚需逐项列决策人、输入前置、输出、评审和关闭口径。中稿P10将1/14标验收口径汇报、1/21标M1交付；英稿P5/P26将1/21标Blueprint Confirmation并另列2/24 Design Confirmation。须核各标签对应交付物及正式签批日期。 |

### 供应商建议与POC数字的使用范围

- **从基线到目标。** 英文P14–16用可解释销售基线定位目标缺口，结合QTY、ASP和货类利润比较商业举措。提出Finance在Planning Tool审阅趋势、提供变更假设，AI SF多轮输出QTY／ASP／RSV供选择，Finance审阅后定目标，门店×财周×货类需求供DSC。P12称最终输出到店×周×小类，图中店月目标节点又标店×周，AI SF泳道标“(O9)”。建模层级、输出层级、小类与CTF货类映射、接口、What-if入口及平台部署需要按已签范围和三方设计分别核实；DSC及PT正式收发的版本和回路仍依赖三方对齐。
- **同一截点直接预测及量价拆分。** 英文P17供应商称POC中迭代约4–5次后，FA比直接预测差约10%，图中未定义相对降幅还是百分点。拟用同一个预测起点分别估测各未来月，最长看18个月，近端用近期实绩与已确认计划，远端用当时可见的假设、财历和历史模式。英文P18称门店×月QTY及ASP分开预测后推导RSV，FA比直接预测RSV高1–3个百分点；内嵌中文稿P15图片只写1–3%，未标层级。需供应商给样本、起点、跨度、实际口径、对照组、聚合方式及完整回测。图中FA＝1−WAPE为分析口径，需另核正式验收要求。RSV＝QTY×ASP，ASP＝RSP×保留价格系数属于量价解释，是否需要分别预测RSP和折扣另核。零销量和退货的量价定义亦待核。
- **以月建模、按周交付的候选方案。** 英文P19对比店×货类×周直接Bottom-up面临零销售及波动。稳定门店用店×货类×月，不稳定时用相似店群×货类×月并回分到店，按共用财周和历史周度模式拆至店×货类×周。周度QTY和RSV分别回勾月度，汇总ASP＝总RSV／总QTY。建模层级依据回测校准，月预测、门店分配、最终周结果分别验证。货类、系列和价格带定义须分开。英文P20提新／复业店使用Business Case及开业计划动态更新，或取相近门店叠加爬坡／季节性。通过平行回测确定转常规预测条件，图中没有统一成熟店龄。集中上新需核分批覆盖、货类及系列映射、替代效应、量价结构和执行更新。
- **驱动准入及质量反馈。** 英文P21–24把销售历史、门店及商品属性、财历和客流、金价定价、促销、开／复／关店、集中上新及商圈竞品作为候选。只有在起点可取的数据，才按同一起点、样本和Actual口径回测有／无该因子，分别检查QTY／ASP／RSV收益在货类、店群及跨度上的稳定性，再决定启用范围。ABRS由Accuracy、Bias、Reasonability、Stability组成，缺货影响后的销售另做诊断。P21/P28把库存用于历史清洗或异常判断，提出无约束需求模型；库存约束在其他规划环节怎样进入、其SOW和验收边界仍待项目组确认。
- **引用访谈数字时保留用途。** 英文P8–11的15个货类、翻新临时位保留50%–70%、关店邻店承接基准60%及区域实践40%–50%、每月准备4–5天均为供应商在阶段稿引用的语境。正式参数、业务定义及代表性须回到原会议、样表和各市场口径，不能用汇报概述覆盖既有已核事实。

### 进度差异、供应商周报及后续专题

- **访谈和产物。** 预读稿P5–6报9场、2.5／8；英文P5–6报12场、3／8，将M10–12数据调研合列11/17–26，与本周周报列iStore 11/17、工程11/18、销售折扣11/19的具体记录需对照；英文尾日跨到11/23汇报之后。访谈场次、主题覆盖及需求确认／关闭各有口径，采用原会邀和纪要校准。英文P7列四周期As-Is流程图、I/O清单、Manual Rules、Manual Data Doc Scenario、Drivers五类产物，图示及标题支持进入审阅。完整清单、缺口状态、业务确认及签收须另取证。周报将新产品线／开关店逻辑、营销折扣与预测逻辑、汇报准备以及三场数据调研共六项标为Completed、Actual 100%；实际完成日期未列，且汇报准备的计划结束为11/22。周报合列的新系列与开关店工作时段为11/13–16，阶段稿及原件另有11/17新系列专题。周报11/17促销调研与阶段稿11/13营销专题是否同一工作待核，两者均与11/19销售及折扣数据调研分开追踪。
- **供应商近期计划。** 11/23阶段汇报及Ni S.Y.汇总数据Issue Log，11/24版本控制及黎新洪参与的数据问题整理，11/25三方Warm-Up（CTF栏Sampson），11/27 What-if。周报将版本和What-if的50%列在Planned栏，版本的调整备注为待完整系列三方会议后决定，正式专题仍按独立会邀／实际结果跟踪。英文P26列W4（至12/1）为版本、What-if、准确率及数据调研；12/2–8门店／Dummy Store、Adjustment、RMIP并含三方对齐；12/9–15集成推送；12/16–21 SSSG含直营／寄售转换；12/29–1/5收敛。1/21、2/24按前述汇报节点记录，未经项目里程碑签批。
- **W3供应商风险台账。** ①翻新／特殊事件历史标记：周报称2024年4月起的翻新记录已更新，2023年3月起的人工工程台账仍须补，Finance核异常；同张图把方法写为`Q3-1.5IQR`，须先澄清是否笔误或有其他定义。②o9数据就绪：拟12月初三方核定义和排期，未见就绪验证。③销售／促销／主数据一致性和时效：已提供中模层历史折扣，意臣核可否在中模层止步或须下钻SKU／单款，保留逐笔促销匹配和取数待办。④商品组合与销售关联规则：周报标“Closed, under continuous monitoring”，拟通过数据清洗解决，需清洗证据和业务验证后再核关闭。⑤o9环境登录后没有可操作UI，o9仍在调查、反馈待回。周报风险标记和本周完成率各自保留，以实际可用性和后续记录校准。

前版记录：版本：v82 · 2026-11-21。补录意臣11月20日首次提交的三系统数据流图，记录输入粒度、调整回传及DSC待补回路。

## 意臣首版三系统数据流图（2026年11月21日收录）

11月20日21:48（北京时间），赵秋红向Sampson发送三系统数据流图初稿并请其给反馈。邮件附一张PNG，已核对其文字和内嵌图层连线。Sampson于11月12日22:52发起双语请求，请赵秋红协调钱家晨用既往“预测系统→BI→规划系统”图作模板，增加DSC的输入和输出，供三方会的“业务流程与职责”议题讨论。原定11月23日前交初稿，现已提前收到。原邮件约定先与Novus核可行性，再同DSC团队复核，然后在对接会前发给三方。后续各步仍待回执。[原请求、赵秋红回复及随附首版图](https://chatgpt.com/library?file_id=libfile_fde3_f-721cad2d0dd48191abd85515c7673b0c_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 环节 | 首版图所画路线及粒度 |
|---|---|
| 门店计划与实际数 | FP&A向AI SF提供开店／关店／翻新计划和金价假设。AI SF将计划门店清单与Power BI泳道的实际门店清单合并，并从该泳道接收Actual RSV。图将Power BI放在DataLake框内，源表、所有者及实际取数接口待核。 |
| 趋势线进入BI与PT | AI SF把保守、中性、进取三种趋势送Power BI。AI SF侧框标店×周×版本×Driver，BI接收框标店×周×版本。图从AI SF中性情景节点拉出另一支直达PT，PT首个Trendline框标Driver×月×片区×版本。审核选版流程、谁批准和三种情景中哪一种／哪些送PT仍待确认。 |
| 财务调整与回传 | PT记录Driver×月×片区×版本的调整，并将供审阅的调整及最终调整画到Power BI的月×片区×版本层。BI呈现Trendline＋Adjustment供FP&A审阅。PT另将最终调整差额直接按Driver×月×片区×版本送回AI SF。需在版本规则内明确同一趋势和差额怎样配对、迭代及对账。 |
| 门店分配、拆周及货类 | AI SF先把差额分到月×店×Driver×版本，再加回趋势线，店×月×版本结果供BI查看。FP&A参与周度调整与分配，AI SF生成周×店×Driver×版本，再分到货类。右侧I/O摘要另列AI SF给BI的分配结果及预测，需进一步区分显示粒度及数据集。 |
| 分配结果的两个去向 | 图画AI SF给DSC的Forecast为周×店×货类×版本，给PT的Forecast为Driver×月×片区×货类×版本。PT首轮趋势与后段Forecast是两个交付物，后段多货类维度。DSC端只画接收，右侧I/O摘要也未列DSC。 |

### 复核重点与待决事项

1. **核清BI与Workday的边界。** 11月12日邮件的当前设想是AI SF承担同店／新店／关店趋势分拆，按店型、片区、月汇总，按PT所需维度直推Workday。邮件同时说BI不直接连接Workday，并征求AI SF或BI承接同店分类与汇总的建议。首版将趋势线画为AI SF→PT，将调整展示画为PT→BI。须明确原要求所指的边界是否仅为趋势输入，并落实SSSG口径、分类归属、时间有效的开／关／翻新日期、店型及片区主数据，以及两种方案对差额回传和门店分配的影响。图尚未列出上述分类规则或所有者。
2. **补齐DSC回路与门店目标来源。** 11月12日原邮件要求将DSC门店目标来源标TBC，同时画库存／OTB回传。首版中AI SF→DSC已画为候选箭头，仍需三方确认来源和发布版，补齐DSC库存／OTB回传的接收系统、指标、周期、粒度和负责人。与既有目标流程对照时须一并保留10月22日版的ICS→o9自动期初库存来源标注。首版把AI SF和DSC画在同一o9边框内。实际平台部署、技术连接和自动化方式待确认。
3. **分别核对两段PT输入。** 原请求描述PT为区域×货类×月且不下钻门店，并另询问首轮能否按Driver×片区×月汇总。按本图逐项核实首轮Trendline无货类、后段Forecast含货类是否符合Novus可接入粒度。区分片区与区域，另补时间／财历、货类与主数据映射、指标口径、接口方式、数据Owner、批准和发布时间。保留AI SF直接送PT及DSC目标来源待定的讨论状态，待三方共同签认端到端流程及共用数据字典后再推进SF002需求签收。

前版记录：版本：v81 · 2026-11-21。吸收11月20日DSC MFP／OTB周会原邮件与14页PPT，补录回测差异及复核前置、成本价及Reporting库存配置方向、港澳／海外UAT计划与数据映射。保留最新完整问题清单、未签收状态及其他项目历史。

## DSC 11月20日MFP／OTB周会：回测差异、财务周转双口径及港澳／海外UAT（11月21日吸收）

来源：[Ying Zhang（o9）会后纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-be28fa7731408191ac743cffcd67b711_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[14页会议PPT](https://chatgpt.com/library?file_id=libfile_fde3_f-d1e1647b3f9881918dccd85432cdea00_15583dc88e508191963b6ed2390f4d47&account_id=personal)。会议于**2026年11月20日**举行，未标具体时段；邮件当日**20:17:33（香港／北京时间）**发出，11月21日08:16为文件保存时间。已读取完整正文、附件各页及关键图表；邮件唯一内嵌PPT与单独上传PPT逐字节一致，为同源证据。纪要请各方查阅确认，没有回复签收或Go／No-Go回执；收件或抄送名单不作出席或任务分工证明。

**状态推进：回测已有对比及差异，仍待核对通过。** 这补足11月9日Elsie要求后的新进展；库存成本及销售成本均有差异，o9、Priscilla（黄荟）、沈娜拟于11月23日所在周逐项表对表检查，邮件确认最终比对结果后再推进UAT完成确认。尚无回测通过、全范围验证、正式差异容差或签收证据。11月9日提过的3%／5%仍为举例；不能据图表直接判断是否达标。旧13日签收、19日Go／No-Go及30日切换仍作为前期目标留存；本轮未提供这些节点的实际结果或获批改期。

### 自然月、计划月与成本法分别处理

| 事项 | 11月20日会议方向及需要验证的部分 |
|---|---|
| **财务自然月／o9计划月** | 财务实际报表继续用自然月，o9周度计划以4-4-5零售周及计划月为基础；现行将自然月周转目标映射到对应计划月，先保持现方案，观察近月两个期末库存时点的差异，以及对预测周转和OTB发单金额的影响；项目组在财务周转目标处增加口径提示。P6用9月30日对计划月9月27日示例，邮件说可能相差2—3天，均非所有月份固定天差。P6起始日期写作`20160921`，按9月两种截点理解，不用该疑点定义财历。未批准改成全系统自然月或财务统一改用4-4-5。 |
| **流量与存量不能同样拆分** | P5说明销售等期间流量按交易日期或合理日分布拆至日再汇总；期末库存是时点余额，须有合适的日销售、到货时间和其他变动，以期初＋入库−销售等日滚动求自然月最后一天，不可按日比例分摊周末库存。P6提出未来可考虑由财务提供可比计划月目标，并称后续配补货可看日级库存（26周×7天），属于建议和路线图，不是Release 1现已具备日级数据或相关日历规则已冻结。 |
| **牌面价法与成本法并行** | 会议确认增加成本价计算逻辑，保留现有牌面价法做对照。业务倾向历史实际采用真实成本；未来预测用哪种，须两套并行跑数、验证后决定。不是已完成配置或正式切换。P3财务测算示意为`月末存货成本＝期初成本−销售成本＋入库成本`，与o9原按期初、销售及OTB发单牌面额滚动后乘成本率区分。P7成本法示意为`OTB成本＝库存目标成本＋销售成本−期初库存成本−On Order成本`；牌面价法同结构先算牌面额，再按成本率及黄金类金价增长调整。预计销售成本仍可由销售目标牌面价×成本率推导，库存目标由WOC、对应销售目标及特殊业务手工输入得到，期初／On Order对应字段从ICS取。近1／3月销售成本率或入库成本率是材料列的候选，金价调整因子的精确定义、选择窗口和适用货类仍待复算，不等于未来全部使用实际成本或已批准新公式。 |
| **计划库存与Reporting库存并行** | 保留MFP／OTB含加盟批发需求及库存变动的原计划逻辑；o9另加剔除加盟批发商自有库存的Reporting BOH／EOH，用于财务周转。纪要概括期初、期末都排除，P8具体写从已剔除的Reporting BOH推导Reporting EOH、Reporting RSV Target取**Total RSV Target，不扣加盟批发RSV**，并示意`Reporting Stock Turnover＝Reporting EOH／Total RSV Target`。应从权属一致的期初和流量推导，不从已排除的期末余额机械再扣一次；仍须核字段、实际取货／REV时点、对应成本、期间与天数／月数换算。图示比值不能直接认作财务周转天数的完整已核公式。P8两处`2016/11/20`与本次会期资料的2026日期不一致，不视为另一次会议。 |

上述两组“并行”解决的问题不同：两种估价法验证金额计算是否合理，两种库存范围服务计划采购与财务权属分析。11月20日推进了11月2日关于机械二次扣减及分母的讨论，**10月30日分子、分母均直接扣减仍仅为历史提案**。现时有新配置方向，但没有给出实测、算法明细或Elsie最终业务验收，不能自动关闭Item7库存口径、Item2期初实际成本或Item1 RO／PO占额。

### 回测读数、可比性与差异核对

P10—11为内嵌差异截图（未附可重算的底层工作簿），范围展示**FY27-4至FY27-10**。P10分别列o9对财务口径的存货／销售成本差异与o9对整体存货成本差异。例如FY27-4总数在“o9系统 VS 整体存货成本”差异表列6,887及12%，在“o9系统 VS 财务口径”销售成本差异表列691及21%；F类对应1,943／7%及507／30%。仅FY27-4列有Var%，图未交代金额单位、所有分母定义或取数版本，不能将这些数当真实库存余额、全期间百分比或批准容差。P11周转天差异如F类图示63、28、14、−26、−83、−86、−94，货类／月份差异及正负方向须穿行原表，不能据此推断所有货类均同向或单一成因。

P11差异来源表应作为核查路径：①o9销售成本以周累计及零售销售牌面价×成本率推算，财务按自然月、以对应REV的销售成本为基础（自营／寄售与批发进货按经营模式区分）；②期末库存的计划周末与自然月末不同；③以牌面价滚动乘成本率与直接按成本滚动不同；④全部库存与CTF权属范围不同；⑤OTB发单按估价换成本与预计实际入库成本的到货期间不一定相同。**先对齐期初、范围、时间截点、成本率、销售天数、发单到入库的映射及计算过程，再归因和判断容差。** PPT展示多货类及黄金分组，未证明原要求的所有黄金和无系列数据已逐项对完，亦未附可核的实际OTB全量勾稽；不能用这组差异截图宣称原4—9月回测要求已全数满足、原P2已关闭或历史实际已重述。

### 港澳／海外UAT安排与ID数据映射

- **港澳／海外拟11月23日启动**。前提是o9确认回测后的环境清理及数据上传准备，提前通知业务安排测试人；o9、卢傲环、黄元凤为邮件明确的跟进方，业务关键用户带领海外UAT，o9支持。P12建议日程：11月20日为数据／环境准备目标，11月23日导入财务目标、设商品目标并输出MFP年度目标，24日成品OTB年度预算，25日财务视角成品OTB滚动，27日UAT执行结束目标；11月23日—12月1日标为Rel1**系统切换活动窗口**。不能以图推定20日已准备好、23日必开测、27日已结束、12月1日为获批上线日期，或港澳／海外已纳入正式签收／获准分批上线。书面Release 1范围仍不含原料OTB与商品视角／最终OTB。
- **海外线上／线下映射，采用会后确认**：P13仍列待确认；邮件确认以原区域区分：电子商务区×eCom→对应海外国家线上，国家／地区×eCom并入同国家／地区线下Physical。后续上传用“海外国家线上／线下”，页面提示为可增加项。P13新加坡示例将原国家线上128,186并入原Physical 456,778,418得456,906,604，电子商务区10,310,319留线上；ID源eCom中A类37,251,034／98.43%，B类595,533／1.57%，仅材料分析样本，不能作为所有版本固定比例，亦不证明映射已执行。
- **ID中国内地DF／MONO**：P14为候选；邮件确认原Monologue区域并入中国内地DF，历史及计划数据均需同步合并，参数按DF口径上传。按本场明确的海外ID数据场景使用，不能改写CN四大区国内并区或其他项目品牌Mono规则。P14提10月取消及门店生效映射仍需核实，不认定历史数据已迁移或所有地区都应追溯到同一天；65%对60%、99.79%对0.21%属于所列R类示例。
- **泰国FR／TR未定**：当前国家维度不能直接分别上传；评估独立区域、ICS能否拆出历史及系统是否支持按经营模式细分。P14例同为A钻石Physical，FR占47.72%、VAT 0.60%、批发率58.30%，TR占52.28%、VAT 0.00%、批发率64.10%；先核门店主数据的经营模式能否唯一对应，PPT无法区分时合并用均值是候选，未确认决定、平均权重或全部历史适用性。不能直接合并Rate、硬绑定TR／FR与直营／加盟，或把建议的分区写成已实施。

### UI、问题清单及行动状态

P9是Caroline的四项UI明细切片，不替代11月5日71项完整清单（当时47关闭、24未关、其中6项P2），也不能把11月12日两项直接加为当前全量计数。冻结列／Planning Year Subtotal（P4 ADO 1017346）仍列11月30日Due，却写预计12月底升级解决；Attributes占版面（P4 ADO 1018231）确认Workaround，未有软件修复证据。11月12日新增周转天／月（P2 WIP，Due 11月30日），PPT写配置已调、待用户确认；HKD／RMB金额符号（P2 WIP，Due 11月30日），PPT写方案已确认、待配置，邮件概述两项均已调配置待确认，**第二项进度表述不一致，须核实际配置与用户复测**。部分演示Workaround获接受不等于全项关闭。此两P4 ADO与历史两项P2上传问题不是同一批；上传P2预计12月底、与上线前关闭条件的矛盾未见获批例外，RO／PO、市场筛选等也无新状态表。

| 行动 | 人员／验收所需证据 |
|---|---|
| 增成本价逻辑并和牌面价对跑 | o9项目组、业务团队；历史成本勾稽及未来场景对照后才判断方法。 |
| 增Reporting BOH／EOH，保留原计划逻辑 | o9；用取货与权属例子核期初／期末及不重复扣减，确认周转分母和天／月。 |
| 回测差异专项复核、邮件确认 | o9、Priscilla、沈娜；期初、成本率、期间天数及计算过程逐表勾稽后，再推进UAT完成确认。Sampson既有协调角色保留，未被本封另指为执行Owner。 |
| 港澳／海外数据环境及启动 | o9、卢傲环、黄元凤；环境和上传准备、实际开测时间及关键用户通知分开取证；泰国方案需与ICS及业务再确认。 |

本轮只更新共享工作记忆及DSC当前快照。保留旧会议原始状态、既有验收门槛与其他项目内容；未变更原邮件、PPT、Elsie追踪表或自动任务。

前版记录：版本：v80 · 2026-11-21。补录Vivian的UAT会后通知：部分测评已回填、11月23日中午截止；复核11月12日regroup邮件与既有记录一致。

## Planning Tool UAT会后：11月23日中午前完成结果回填（2026年11月21日）

来源：[Vivian的UAT会后邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-53cfd10b06908191a6ed2d9cd7b65003_15583dc88e508191963b6ed2390f4d47&account_id=personal)。Vivian于11月21日08:17（北京时间）向UAT参与者及Novus相关人员发信，确认已有参与者完成评估和回填，并感谢参与现场测试的内地同事及Novus的Dennis、Fiona。这是现场UAT已开展及**部分测评已回填**的会后证据；邮件未列全部场景结果、未回填者、通过率、实际出席名单或缺陷关闭清单。11月17日收到的六本空白脚本保持当时快照，不能用其空栏否定后续回填，也不能用致谢信补填具体结果。

**本轮明确动作：尚未完成者须在11月23日（周一）中午前，把测试记录填写并保存到项目共享目录的UAT Scripts。** Vivian要求回填三项：①各自测试评估“Pass / Not Pass”；②在Issue Log登记遗留事项或观察；③其他可帮助改进工具的反馈。如需要，团队会逐人澄清。邮件要求面向尚未完成的测试人；Sampson在收件范围内，未被单独指定代填、批准或关闭全部脚本，不推定他个人仍未回填。实际文件内容及反馈数以后续记录核实。

**回填与签收分别留证。** 中午是回填截止，不是正式UAT签收日、修复完成日或上线批准。11月17日Model Building书面签收仍只用于开发和报表页面里程碑。UAT需核对各场景实际结果及问题复测，继续沿用Critical＝0、High＝0、每模块Low≤3的上线门槛。Vivian提到12月End User Training，未在这封信另定培训日期或修改上线、dry run、parallel run安排。原邮件线程引用10月23日通知，场次及人员按较新会邀／实际记录使用，不恢复其中P&L下午场的am笔误。

邮件直接收件人显示名可校准**伍琦、唐金科、胡靖若**的正式写法。收件名单不证明三人参加所有场次或匿名转写发言可逐人归属。

同批重收的[11月12日regroup邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-6370a7d6dd0481919c83874f22a95efd_15583dc88e508191963b6ed2390f4d47&account_id=personal)已于11月12日11:49发出，九项要点与本档原记录一致，不另列新会议。原会邀提出预估9+3F比较版与之后12月实际化是否需上传两次，正文只确认Actual月与Budget／Forecast月由配置区分，具体做法仍待验证。旧12月3—4日窗口保留为历史；现行跨系统对外提案按后续邮件的12月3日及8日（暂定）跟进。

前版记录：版本：v79 · 2026-11-21。补录Aaron FY27 9+3F提交排期邮件中的实际化、比较基准和交接责任，保留11/11中英差异、同期三供应商Q&A更新。重复日历及7+5F底稿不重复收录。

## FY27 9+3F提交时间与交接责任：Aaron排期邮件补证（2026年11月21日吸收）

来源：[FW_ FY27 9+3F Rolling Forecast Key dates of submission (draft).msg](https://chatgpt.com/library?file_id=libfile_fde3_f-cec9fd02626c8191b3648953edfe20b7_15583dc88e508191963b6ed2390f4d47&account_id=personal)。Aaron原邮件为10月28日20:36，Yetta于11月19日17:33转发给Sampson（北京时间）。**转发补足原排期的业务口径和交接责任，未重新发布、改期或确认完成。** 邮件主题保留draft，日历、提交回执及实际签核分别使用。若市场预见不能按期提交，Aaron要求尽早通知以便协调；不据该要求视为市场已承诺。

邮件内嵌财务日历与本轮两个单独上传的`sent.xlsx`／`sent(1).xlsx`逐字节一致，三份只作同一日历证据。核对可见`2611`／`2612`主要事项与下方已收录的v24日历相符，沿用原有日历记录，不重复增加一套排期。另收的`FY27 Group Rolling Forecast 7+5F v9 breaklink to sampson(1).xlsb`与11月16日已收录7+5F v9底稿逐字节一致，沿用原分析（45表、ASP 100K、未来月及比较数据齐套限制）。这本底稿不是本邮件所列9+3F提交结果。

| 日期／交付环节 | 邮件补充的口径与交接 | 与日历及其他证据的衔接 |
|---|---|---|
| 11/4、6及12；12/3、7及11，瀑布和趋势 | 11月对应RSV、REV及NGP Margin／NOP瀑布，以去年同期、预算及6+6F为比较基准；12月对应提交以去年同期、预算及7+5F为基准。11/4与12/3的实际RSV瀑布及周趋势覆盖所有市场含电商，中文列与Aaron讨论RSV瀑布。 | 参考版本用于解释偏差，不等同当期提交版本；不将旧底稿零值当成有效可比基数。 |
| 11/6–12，OTB／库存与7+5F | 11/6市场交已更新至10月实际的RSV／QTY／ASP展望，日历列HQ P&L格式；11/9由HQ汇交OTB团队，11/11由陆卓君向市场下发最终OTB，11/12市场完成库存并分享Elsie。 | 日历分别列7+5F OTB（`2611!F28`）和7+5F库存（`G29`），有助区分市场提交、总部汇交和结果回发。11/11 P&L的中英差异见下。 |
| 12/7–11，Topline／OTB输入／Full P&L | 12/7中午前交9+3F Topline，同时交REV瀑布；12/8各市场交**已更新至11月实际**的RSV／QTY／ASP展望；12/9 HQ交OTB团队。12/10为11月实际P&L＋9+3F市场评审；12/11所有市场含电商按HQ模板提交。 | `2612!D21`写by noon且批注“No 8+4F”，限Topline；`G21`细化了与Ivy评审，`H21`明示会后交修订版。12/8的OTB输入不能写成12/14的成品结果，也不能只凭月份推断它与9+3F Topline使用同一文件或同一版本号。 |
| 12/14–18，OTB回发、财务评审及库存 | 12/14总部安排Karen审9+3F及Holdco材料，陆卓君向市场下发最终OTB；12/15总部排9+3F现金流及月中OTB／库存评审、月度现金流及资产负债表评审；12/17市场完成库存并分享Elsie；12/18总部安排Karen月末OTB／库存评审。 | `2612!D28`标12/14下发为**8+4F OTB**，`G29`标12/17交HQ的库存为**8+4F**。同月9+3F财务线与8+4F OTB／库存并行；12/21库存／OTB签核会仍只按日历排期记录。 |

**11/11 P&L中英差异保留待核。** 中文写“中国市场及电商”“9月实际损益表及7+5F（HQ模板）”，并列与各市场开7+5F P&L会议；英文写“All markets (incl. E-com)”及“actualised Oct P&L and 7+5F”。日历`2611!F29`只显示市场交7+5F Full P&L，批注写“meeting on 13th”，未逐项确认邮件中文的会议或适用市场，也不能证明已提交。已收录7+5F底稿的`Helper!F2`位于10月，支持该底稿的10月实际化口径，但不证明所有市场实际提交月份或中文笔误原因。后续引用时说明冲突，准确名单、截止月及实际评审以发件人确认和提交回执为准。

**对Planning Tool、AI SF及DSC复用：** 对账须在交付物层面记录计划版本、实际化截止月、源模板、比较基准和接收方。12/10评审、12/11修订提交、OTB输入／回发、库存评审与签核分别留证。该FP&A业务日历不替代Planning Tool的9+3 dry run／上线安排、DSC项目上线决定或三系统接口确认。本轮未修改源邮件、工作簿、日历或自动任务。

前版记录：版本：v78 · 2026-11-21。补录11月25日三供应商Q&A会前材料，更新对外沟通状态及12月两场集成会议程。

## 11月25日三供应商Q&A会前材料（11月21日收录）

这份英文PPT共7页。封面日期为2026年11月25日。第2页列出预备会的两个目的：让意臣（AI Sales Forecast）、Novus（Planning Tool）和o9（DSC）理解CTF预期的数据流，并预览12月两次集成会要解决的问题。第3–5页沿用8月ICC-SBA汇报对应页的模型说明。第6页把12月两场会议的议题、时段和预期产出放在同一张表里，表格和页脚已统一为12月3日及8日。[三供应商英文会前材料，第1–6页](https://chatgpt.com/library?file_id=libfile_fde3_f-d082a63d63b08191ac45e3c982156f31_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 11月20日对外邮件与排期

- **会前材料已发送。** 11月20日15:57（北京时间），Sampson向三家供应商及内部相关同事发出邮件。邮件所附7页英文PPT与本次提供的文件逐字节一致。邮件通知11月25日（周三）举行一小时线上Q&A，向三家说明12月会议的目的与议程，并说明日历邀请随后发。具体起止时间、正式会邀及出席回执仍待核实。[11月20日对外邮件及附件](https://chatgpt.com/library?file_id=libfile_fde3_f-fd9a22a166a48191a41ca2664dda7efc_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **供应商须回复什么。** Sampson请意臣赵秋红、Novus的Dennis Chen及o9的杨海愿，最迟于11月25日确认本方能否参加12月两场会议，并提供名单。外发正文已修正11月19日审阅稿中星期与日期不符的回复期限。各家提前梳理自身数据流、书面列出疑问、缺口及依赖，源自前期筹备要求。外发正文明确要求回复的是出席情况与名单。
- **有一处日期仍冲突。** 外发邮件的主题、正文及英文PPT均列12月3日与8日，正文标明暂定。同一封已发邮件内嵌的中文截图在第3、4项及页脚仍写12月10日。后续排期按12月8日向三方核实，留意供应商可能看到两个不同日期。
- **内部参会协调。** Vivian要求11月25日分开约会，针对三供应商Q&A先核Ivy、Elsie及ICC团队的空档，尤其是Bo、Jun、Xin Hong和DSC同事。实际出席待回执。[Vivian的排期要求](https://chatgpt.com/library?file_id=libfile_fde3_f-7bb9899136148191a3127926889177f2_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 预备会从哪一条业务流程讲起

1. **建立基线。** AI SF用销售历史、业务标签及金价、节庆、促销等未来假设预测趋势。基线按店×周×货类／系列输出RSV、件数、售价及折扣。
2. **调整并分配到店。** Finance在Planning Tool中按业务驱动和管理假设调整滚动预测，商品团队同步按地区／店群规划商品组合（AP），可细到SKU。AI SF参考AP，将调整后的目标分配到店×周×货类，形成门店MFP。门店分配结果须能与Finance的已调整滚动预测核对。
3. **从门店目标到采购。** DSC以门店MFP为方向，按供应与执行约束形成店×周×SKU的26周DP，进而驱动商品端OTB。DP可能因约束偏离MFP。执行结果回传Planning Tool，用于库存、现金流及财务分析。26周指DSC执行窗口。PPT第4页称DP为Distribution Plan，第5页写Demand Plan，正式全称和字段含义留给共同数据字典统一。

第5页建议以o9承载预测和执行规划。财务调整的回传内容、门店目标怎样交给DSC、哪个版本可发布以及具体接口如何实施，仍须三方在现有PT与DSC输入输出的基础上逐项确定。8月方案被选作此次讲解材料，说明项目组将沿这条业务流程讨论。

### 12月拟议议程及可验收的产出

| 拟议时段 | 三方要解决的问题 | 预期产出 |
|---|---|---|
| 12月3日（周四）14:00–16:00，含约15分钟开场 | 统一Trendline、业务Driver与财务调整的先后关系，逐项确定各系统收发什么、谁负责数据。 | 标明输入、输出及数据归属的端到端流程图，交三方签认。 |
| 12月3日 16:00–18:00 | 对齐门店、货类、财政日历、字段名称、定义及币种，并明确每项交换的粒度和接口方式。 | 粒度与主数据矩阵、财历映射、接口清单及共用数据字典。 |
| 12月8日（周二）14:00–16:00 | 对齐版本命名、谁批准、批准后发往哪里，以及如何避免重复计入调整。 | 统一命名规则和版本流转说明，列明批准人与接收系统。 |
| 12月8日 16:00–18:00，含约15分钟总结 | 估算各步耗时，核对三项目排期和依赖，商定AI SF先于Planning Tool Phase 2上线时的并行做法。 | 耗时表、整合时间表和商定的过渡方案。 |

两轮之间留作准备。SF002仍须等三方对齐集成方案，以签认的端到端流程图及三系统共用数据字典作为AI SF需求签收依据。

前版记录：版本：v77 · 2026-11-20。补录KPI内部对齐会议的可见片段，标明转写缺失及待确认口径。

## KPI Internal Alignment Meeting（2026年11月20日，可见片段）

来源：[《智能纪要：KPI Internal Alignment Meeting 2026年11月20日》](https://chatgpt.com/library?file_id=libfile_fde3_f-6b990d06f0148191b7ecfb4c363393b1_15583dc88e508191963b6ed2390f4d47&account_id=personal)。文档标注录音08:29–10:38，但实际转写仅00:43–03:38；已核正文及DOCX包内结构，无后续段落或嵌入附件。本轮没有完整录音或全程转写，不能据此完整归纳Ivy及Vivian全部交代。说话人仅以1／2标记，部分段落混有问答，不能可靠逐人归属；闲聊不录为项目事项。

- **会议目的与顺序（01:58–02:54）**：在下一次邀请意臣参与准确率讨论前，先与ICC内部对齐。SOW目前高层级MLC及门店KPI不足以覆盖本次希望讨论的维度，需要审阅拟议指标、维度及具体目标值。原文“store QC”疑为转写误差，不据此新增独立QC指标。附件未包含会上所指的KPI表，新增目标值尚无定案证据。
- **RSV与同店口径（02:54–03:21）**：问答将92／85与total RSV联系起来，随后强调“only SSSG”，并提及公司开店数量不准确。结合前句，此处Quantity不宜解释成商品销售件数。后续应澄清同店考核对象、开店计划偏差的处理，以及与既有总RSV要求的关系；不能据片段将销售额准确率改成SSSG增长率准确率，或认定新店已正式豁免。此前MLC 92%、门店85%及适用考核点等要求继续按原依据保留，11月9日／16日全部门店与同店框架不能仅凭本段视为已撤销。
- **Sampson拟跟进**：为Ivy和Vivian汇总KPI讨论要点，整理新增维度／指标／目标值及同店口径待确认项，供与ICC内部对齐后带到意臣专题。此为结合会议目的及用户本次邮件请求整理的行动稿，不是转写已逐项点名分派、已批准或已完成的记录；没有新增截止日期。

待补完整会议记录后，再核是否有其他行动、责任人、阈值或明确决定。邮件本轮仅起草，未发送；不以本片段覆盖原有准确率、预测输出及三系统接口边界。

前版记录：版本：v76 · 2026-11-20。补录FY27 FP&A 11–12月业务日历、不同交付物的滚测版本、评审与库存签核排期。

## FY27 Finance Calendar v24（2026年11–12月）

本次补录FP&A业务日历。2026年11、12月均在FY27 Q3，按可见月页 `2611`／`2612` 的具体日期使用。日历记录提交、评审及签核会议的排期，各节点实际完成、出席及批准结果须以会后记录或回执为准。带TBC的场次仍待确认，右侧例行节奏及隐藏模板只作参考。[FY27 Finance Calendar - FPA v24 (Nov & Dec) - sent.xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-258a96da7de8819185dd0bf9336f68e3_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 日期 | 业务排期 | 源表 |
|---|---|---|
| 11/2–6 | 2日月结汇率，4日市场交Actual RSV瀑布及RSV周趋势，5日POS主数据就绪，6日市场交Actual REV瀑布及OTB所需RSV／QTY／ASP（HQ P&L格式）。 | `2611!D20:H21` |
| 11/9–13 | 9日HQ将RSV／QTY／ASP交OTB，10日合并数据就绪、市场交P&L给Karen，Karen双周预审#1同日安排。11日市场交7+5F Full P&L，HQ向市场发7+5F OTB并准备集团P&L deck（Arthur）。12日市场交7+5F库存及NOP／NGP瀑布，Arthur准备CFS。13日Leadership #1、Karen月中OTB及库存评审、09:00 Karen RF Review。 | `2611!D26:H29`，`E27/F29`批注 |
| 11/16–30 | 16日Monthly Cashflow Review及Karen BS评审。20日Karen库存及OTB评审，23日Inventory and OTB Sign Off Meeting及Karen双周预审#2。24日中期业绩发布与Holdco deck review，26日列Leadership #2及Holdco，Karen有路演标记。路演差旅栏覆盖23–27日并延至30日及12月首周。30日发下月BI汇率。 | `2611!D34:H35,D41:H43,D49:D52`，`2612!D9:H9` |
| 12/1–4 | 1日月结汇率，3日市场交Actual RSV瀑布及RSV周趋势，4日POS主数据就绪。 | `2612!E12:H13` |
| 12/7–11 | 7日中午前市场交9+3F RF Topline，同日交Actual REV瀑布。8日市场用HQ P&L格式交OTB所需RSV／QTY／ASP给HQ，9日HQ交OTB。9日Karen双周预审#1，旁注列11月Inventory Actual MTD。10日合并数据就绪、市场交P&L给Karen并与Ivy评审9+3F Full P&L。11日市场交Ivy审后的9+3F修订版及NOP／NGPM瀑布，Arthur准备集团P&L deck，另排Leadership #1。 | `2612!D18:H21,P18`，`D21`批注 |
| 12/14–18 | 14日排Karen审Holdco deck及下午9+3F P&L #1。同日HQ向市场发8+4F OTB，Arthur准备CFS。15日Monthly Cashflow Review，并排9+3F现金流、月中OTB／库存及Karen BS评审，旁注列OTB完成后出库存报告。16–17日栏标Karen在深圳，17日市场交8+4F库存给HQ。18日Holdco、与Sonia／Kent审9+3F及Karen库存／OTB评审。 | `2612!F25:G25,D26:H29,P20` |
| 12/21–31 | 21日Inventory and OTB Sign Off Meeting，22日Karen双周预审#2标TBC，24日Leadership #2。25–26日日历标记香港公休，28–31日标记Karen休假。31日发下月BI汇率。 | `2612!D34:G35,H39:I39,D41:G44`，`MasterDates!A270:J271` |

### 对三系统设计及对账的参考

- **同月可并行不同预测版本。** 11月表列7+5F Full P&L、OTB及库存。12月表列9+3F Topline、Full P&L及现金流，并在OTB和库存明确使用8+4F。7日Topline格的批注写“No 8+4F”，结合14／17日安排，应限于该Topline格解读。AI SF、Planning Tool及DSC／o9在对齐传输、测试数据和对账时，需逐交付物核对预测轮次、实际化截止月及正式版本，并区分市场提交、Ivy审阅后重提、Karen／管理层审阅和库存签核等节点。
- **现行常规提交与目标工作日各有适用范围。** 隐藏页 `Market FP&A dates!A3:A6,A11:P26` 说明会议或假期可提前，AOP另行确定。常规模板为WD1 BI Hub RSV就绪、WD3实际Flash RSV提Karen、WD5交实际RSV瀑布及初步REV估算、WD7收RF Topline（EOD）、WD8做Topline评审和瀑布分析、WD10合并数据就绪（09:00）、WD12交实际／预测P&L及现金流、WD13安排Karen滚测评审。该页图注解释，按收入数据先到的业务条件，将RSV／REV与全P&L分两段开展。12月实际排期以 `2612` 具体日期为准。此前目标流程的WD5 Topline、WD15库存及WD18 P&L仍为拟议审批节点，须结合实际可用输入、节假日及审批提前期验证。
- **财历字段需逐一映射。** 隐藏页 `MasterDates` 的Week of Year使用Excel默认 `WEEKNUM`（周日起算），Week day使用 `WEEKDAY(...,2)`（周一为1），另有FY和财政季度、香港和内地假期标记。跨系统联测需核双方对周、财政期间及工作日的定义，再使用该表对齐日期。2027假期表另有TBC批注。
- **排期重合供会前协调。** 11/23意臣拟阶段汇报与库存／OTB签核会同日，11/24版本专题与中期业绩发布同日。12/3及8日拟议三方场次分别碰到市场RSV及OTB输入提交日，12/18与21日也有既有Planning Tool安排。以实际会邀及负责人核对时段，Planning Tool审批和DSC上线决定分别取对应项目回执。

前版记录：版本：v75 · 2026-11-20。补录11月19日销售与折扣调研、三方预Q&A草稿及版本／What-if会邀。完成Claude记忆包70份笔记的增量核对。

## 11月20日补收销售与折扣纪要、跨系统邮件及专题会邀

### 销售与折扣数据调研（11月19日14:00–15:00）

原会邀以DSC既往的日销售与折扣集成为取数背景。赵秋红11月19日22:41（北京时间）邮件发英文纪要及内嵌中文纪要。两版的主要共识和行动一致，以下按中文的“批发价率”和“不计积分时”校准英文表述。会议纪要证明调研交流已发生。项目组已取得下述日汇总数据，底层POC明细及AI SF正式接入仍待取得和验证。[销售与折扣调研邮件及中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-24b02513f5f88191849044420ebed233_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 事项 | 数据层级、业务口径和使用条件 |
|---|---|
| 已取得的日销售汇总 | 按门店×商品中模×日，含销售件数、牌价、实际成交额，可算综合成交折扣。一个汇总行可能包含多笔使用不同促销的交易。实际用了哪类优惠须回到交易行识别，先看既往POC底层结构，再确定能汇总为哪些预测特征。综合折扣仍须核字段单位、牌价是单价还是金额、金额范围和汇总权重。 |
| 促销计划与实际成交 | 独立规则数据记录商品、门店、活动／规则和生效期，代表适用资格。同一商品同日可能命中数条规则，按商品和日期直接连销售汇总会产生误标和重复。历史实际优惠按交易核实。未来以业务系统已维护的计划为准，近期较完整，年度预测初期无法齐取远期临时活动。回测保留预测时点可见的计划版本。 |
| 会员积分与预测目标 | 先确认预测采用哪一种销售额，再选含或不计积分兑换的金额字段。积分兑换与商品降价分列，在财报中可能归入不同项目。英文“when points are not accrued”按中文“计算不计积分口径”理解，是否作为Driver、分子分母、财报归类及有无重复扣减待Finance核。 |
| F99及以旧换新 | 见到F99黄金回收记录，先区分单独回收与以旧换新，再核它与新货销售、优惠的连接键。黄金以旧换新与钻饰以小换大分别核。逐笔关联方式仍待原销售风险／异常分析团队说明，F99不能直接作为已匹配的新货交易标签。 |
| 零售调价与加盟拿货 | 牌价历史用于识别零售定价变化。批发价率影响加盟商拿货成本与进货意愿，业务建议单独纳入影响分析。英文wholesale margin以中文“批发价率”为准。牌价、批发价率、营销折扣、会员积分分别核历史及用途，因子效果和建模选择仍待验证。 |

四项行动按邮件记录。CTF数据团队提供既往POC交易及促销明细和字段结构。意臣整理字段及所需粒度，黎新洪协调数据湖团队核来源、接入及权限。黎新洪另协调既往风险／异常分析团队核F99关联口径。意臣、Finance及数据团队核牌价与批发价率历史，明确营销折扣和积分在预测指标、财报中的位置。纪要未列硬截止或完成回执。会议名单、会邀及抄送各自按原件使用。

### 跨系统Q&A及12月两轮集成会的Vivian审阅稿

11月19日18:45 Sampson把修订草稿发给Vivian审阅，实际收件人仅Vivian。正文里的“Hi all”是拟发给三家供应商的内容。草稿拟11月25日周三用一小时线上讲解三系统图的目的、范围、预期和四项议程，日历邀请随后发，数据流图拟在会前分发。各供应商提前看自身数据流，带疑问、缺口及依赖，并回覆两场出席情况及名单。[Sampson给Vivian的跨系统邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-8a83879020c481919f4c42688f19d7eb_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- **待统一日期。** 邮件主题及正文暂定12月3日周四和8日周二。内嵌议程截图的第3／4项及页脚仍写12月10日周四，属待改错位。整包Claude导出也沿用旧12月10日。正文“Wed 26 November”星期与日期不一致，11月26日是周四，须在发出前确认回复截止。以修订议程和邮件主题的12月3日／8日为当前提案，供应商是否接受、Q&A时段、会邀及预读发送仍待回执。
- **四项议题及最终产出。** 业务流程／I/O、颗粒度／主数据／数据定义、版本控制及发布、Lead time／整合时间表／并行期。依次明确各系统职责、粒度／接口及财历映射、审批版的可追溯发布和PT Phase 2错期过渡。整体产出为三方签认的端到端流程图与通用数据定义清单，仍按SF002前置跟进。
- **流程附件身份。** 内嵌PPTX与本档11月20日已收录的《CTF_Target_State_Flow updated.pptx》逐字节相同，继续以WD5／15／18时点作为拟议设计。报送前处理议程截图的日期，以及按10月22日ICS版保持12.1 ICS→o9自动输入的流程标注。现有接口实现、运行工时和审批SLA均待验证。

### 已发出的版本管理和What-if会邀

两封均为Sampson于11月19日发出的日历邀请。以下会期来自MAPI开始／结束字段，按北京时间记录。议程均为TBD，Ivy、Anita、Vivian、Rita、ICC及意臣等在邀请范围，实际出席、最终方案及专题召开结果仍待后续记录。

| 会邀 | 主要待确认内容及会前准备 |
|---|---|
| **11月24日周二15:00–16:00，版本管理**。地点字段为15楼传喜＋Teams。 | 年度预算多轮、季度3+9／6+6／9+3、月滚测、13周Outlook及What-if／敏感性，各自明确版本类型和命名。拟讨论System／Adjusted／Consensus三类。请Ivy指导正式版标准、确认／锁版人、锁定后下游去向，以及重跑何时允许或必须、版本号变化、已发布版重跑的处理。赵秋红／戴婷须在11月23日周一下班前发命名及版本流程初稿。 |
| **11月27日周五15:00–16:30，What-if**。地点字段为15楼传承＋Teams，资源收件人仍显示15楼传喜，现场房间待核。 | 对照现行怎么提问、频率、响应时效、工具、数据和痛点。请Ivy指导场景范围与优先级、可调Driver、国家／区域／店／货类粒度、预测窗口、RSV／QTY／ASP／Discount／结构及相对基线变化等所需输出。明确运行者、使用者、正式版关系及向BI／PT等流转的条件。意臣准备问题和初步场景指南，Anita／Rita准备1–2个近期管理层问题及当时的分析，有Excel可带上。金价暴跌仅为例题。 |

三类版本的实际定义、What-if场景、配置范围及结果向下游推送，都以该专题的后续决定为准。会邀的预约状态独立于11月23日意臣阶段汇报、11月25日Q&A草稿和11月27日项目周会安排。[版本管理会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-21090b245b4481919f3b8541a32caf6a_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [What-if会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-fd53c0759784819197be4eef75e786c7_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 11月20日Claude记忆包增量核对

核对70份Markdown，覆盖账号资料、人物、工作偏好、三交付项目、Project Connections、Vivian跟进及隔离保存的SBUX参考。包内进度多是前几轮材料的整理。业务状态继续按原件及较新日期的结果回执跟进。本次新增资料和冲突依据可回查原包。[Claude 2026-11-20记忆包](https://chatgpt.com/library?file_id=libfile_fde3_f-794510e524888191ae8e3cf53ef3315c_15583dc88e508191963b6ed2390f4d47&account_id=personal)

- **Elsie汇报偏好。** `people/elsie.md:8`记录用户10月22日要求控制在三点以内，只保留需她关注、协调或决策的事项。追踪表继续按用户要求给可下载Excel。周报仍按已确认母版、三项目和当期指定专项交付。
- **AI SF周报历史查证线索。** 项目01 `areas/ai-sales-forecast.md:167`记11月6日意臣周报风险表的IQR上界疑似误写为`Q3−1.5×IQR`。若用常规1.5倍IQR围栏，待核上界`Q3+1.5×IQR`和下界`Q1−1.5×IQR`。这是首周复核的历史线索，实际用的异常规则及原周报待核。包内另有将全国可归因条件写为影响超过10%且金价不适用的合同二手摘要。须与现行签署SOW及双方确认记录核对，11月16日金价波动窗口、阈值和例外仍按待确认处理。11月23日阶段汇报、Ivy拟另谈翻新及外部数据采购争议与11月18日导出同一来源，沿前次口径。
- **Planning Tool。** 本包最晚到11月17日Model Building签收、会邀、测试账号和脚本。这批笔记没有11月18—19日实际执行结果。正式UAT、报表可用性和上线审批继续留证。7+5F按原件为45表、每版21数据列及分隔列，100K双区完整呈现限总表、CN、HKM、ID。CF按首个预测月手工汇率衔接调整的后续确认使用。
- **DSC。** 包内11月18日和19日是不同版本Go／No-Go计划，无实质新回执。11月5日原始问题统计和签收待办继续使用。财务视角成品OTB滚动按本阶段记录，MEIO按第六次SteerCo原图属Phase 2。账号级`areas/dsc-o9.md:18,33`新增历史查证线索：10月19日Rita据称已交首版、拟请o9代导入，实际导入及验证待核。10月22日摘要记o9演示的成本率候选顺序为计价类近一月销售成本率、近三月、业务分类；定价类近一月入库成本率、近三月、业务分类。演示称可手工覆盖。实际逻辑、权限和UAT结果待查，且须与期初实际成本和未来估算规则分别核对。
- **跨项目与复用。** 导出中的Phase 1和中间方案按其当时用途保留。三方会当前草案、已确认的财务与ICC牵头边界、ICS→o9及WD5／15／18提案按较新原始材料。五入口复核、可下载交付、中文审阅后再出英文等偏好继续适用。SBUX的Comp store及CY store可供检索原项目案例，CTF同店资格以本地业务口径判断。

前版记录：版本：v74 · 2026-11-20。补录目标流程图的月度滚动预测时间带及WD5／15／18管理审批安排，核对10月12日、10月22日原图与ICS自动输入要求。

## 月度滚动预测的拟议工作日与三项审批（2026年11月20日收录）

这张单页英文目标流程图在16步业务流程下方增加了月度滚动预测时间带。按图上提案，管理层在**第5个工作日（WD5）批准Topline，第15个工作日（WD15）批准库存，第18个工作日（WD18）批准P&L**。这些是每月规划周期内的相对工作日，供三方讨论资料到位、计算、审阅及批准各需多久。图中将年度预算（AOP）列为另一种用途，上传S4／EAS的时间待定。[本次《CTF_Target_State_Flow updated.pptx》，第1页](https://chatgpt.com/library?file_id=libfile_fde3_f-27f22f615408819183e34016fd1e8ab4_15583dc88e508191963b6ed2390f4d47&account_id=personal)

### 月度滚动预测时间带

| 拟议工作日 | 业务动作、交接时间与审批 |
|---|---|
| WD1–2 | 门店开关／翻新及金价等假设于月末备齐，WD1取得实际RSV。AI由ASP×件数生成销售趋势线，单次运行标注≤3.5小时，再由FP&A在Power BI审阅三种情景。选定的趋势线先按Driver汇总，此时尚无货类拆分。图拟WD2自动或隔夜交PT，传输≤0.5个工作日。 |
| WD3–5 | FP&A在PT按Driver、区域及月份调整，在Power BI复核合并后的RSV，可返回修改。调整和审阅拟占WD3–4共2个工作日，WD5为Topline管理层审批点。 |
| WD5–7 | PT向AI回传批准后的调整差额，拟≤0.5个工作日。AI用1个工作日把差额分配到店，加回原趋势线，形成店×月结果。WD6–7预留1个工作日供RGM审阅、FP&A按需修订，再拆至周及货类。 |
| WD7–8 | WD7拟将门店目标送o9和PT，交接≤0.5个工作日，当天备妥后续OTB计算所需的销售输入。10.2标注店×周×货类的ASP×件数。10.3由PT接收按货类拆分后的最终趋势线，据以计算货类COGS。随后PT向o9提供COGS及Collection RSV，COGS交接拟≤1个工作日。期初库存拟在WD7到位。 |
| WD8–10 | o9结合门店目标、价格带／SKU／系列及库存覆盖要求编制执行计划，计算本轮OTB和期末库存。图列OTB计算2个工作日，o9回传PT≤0.5个工作日。 |
| WD11–15 | PT结合o9计算结果与Lucanet实际库存、金贷余额，更新资产负债表，计算现金流、金贷及拨备，并按DII调整期末库存。WD11–14为4个工作日，WD15为库存管理层审批点。PT再把批准的期末库存和周转目标送o9供**下一轮预测**使用，拟≤0.5个工作日。 |
| WD16–18 | WD16–17用2个工作日结合实际SG&A、其他收支及税项完成剩余财年预测（BOY）和三张财务报表，WD18为P&L管理层审批点。 |

时间带的部分工作日重叠。排规划日历时须考虑资料到位、版本选定和审批先后，不能直接相加图中各段工时。图上≤3.5小时与项目既有单版本运行口径衔接；三个情景的运行、排队及财务审阅总耗时仍待实测。跨系统传输和审批日期按本图的proposed口径登记，正式SLA及实际达到情况待三方验证。

### 跨版本差异及待确认的业务规则

- **流程正文与日期。** 对照10月12日英文版，忽略空白后，本次时间带之前的可见文字与旧版一致。16步流程和三个审批对象已有原图依据，本次补齐的是逐段提前期和三个具体审批工作日。文件属性记11月19日修改，11月20日为收录日。两日期本身没有业务批准含义。[10月12日英文流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-8da05e878f0481919ad6070524b1de2a_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **步骤12.1的来源标注需要沿用10月22日修订。** 本次附件把期初库存放在Excel offline泳道，写作“Opening inventory; category × store / warehouse; Upload / integration”。10月22日版把来源列为“Excel / ICS”，并明确画出“12.1 ICS / DSC source data / Automatic integration”。后续绘制目标流程应保留可见的**ICS → o9自动集成**节点。期初库存字段、门店／仓库映射、实际连通和WD7交付能力仍需核实。[10月22日ICS版流程图](https://chatgpt.com/library?file_id=libfile_fde3_f-d7c9ea638cac819192eda6dee608ab33_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **销售目标传递和对账。** 图上10.2将AI到o9的具体路径标为TBC。9.1是RGM审阅，9.2汇成周目标并按货类拆分，10.3是PT接收最终的货类结果。对账提示列出店×月ASP、折扣及件数，具体核对基准仍为TBC。后续须用同一基线、调整及批准版本解释RGM复核前后的差异，承接11月19日讨论的Trendline与Adjustment选版需求。
- **库存回传与预算控制。** 13.1传回本轮OTB和期末库存。14按DII调整后的相关财务结果要复核，联动规则在图上标为TBC。15.2则接收下一轮使用的期末库存及周转目标。AOP专用部分在PT按成本中心分配预算，Power BI承接门店RSV目标，S4／EAS承接门店P&L及成本中心费用预算控制。图中保留线下输入／审阅的画法，具体数字化入口仍按11月蓝图要求讨论。

这份时间带可用于三供应商会议的Lead time议题。届时需落实各交接点的起算条件、审批版本、运行及审阅耗时，并签认端到端流程和共用数据定义。12月3日／8日的会议日期继续按待确认的提案跟进。

前版记录：版本：v73 · 2026-11-19。补录7月Novus三系统数据流Option 1及8月ICC-SBA模型分工、评标与早期排期，同11月19日管理要求关联。

## 三系统早期数据流与销售预测项目立项依据（2026年11月19日补录）

7月图记录了财务调整怎样从Planning Tool回到AI SF、门店目标怎样进入供应链，以及商品采购预算怎样回到财务模型。8月ICC-SBA汇报进一步列出了预测、分配、商品组合和执行计划各自的粒度。两份材料分别反映当时的设计和招标进展。11月17日双周会及11月19日规划讨论继续作为当前分工、范围和进度的依据。

### 7月给Novus的数据流方案

P1标注July 2026。P2只展示Option 1，前提是AI SF供应商能把销售调整分配到店。图上有12个业务编号，包括系统内的计算步骤和跨系统数据交换。以下按本页编号记录。[7月《AI tools and Planning Tool – data flow_v2_to Novus》P1–2](https://chatgpt.com/library?file_id=libfile_fde3_f-4d9e17f2b7d88191aee74155577f57e2_15583dc88e508191963b6ed2390f4d47&account_id=personal)

| 图中编号 | 数据或业务动作 | 用途 |
|---|---|---|
| 1 | Lucanet → Planning Tool。节点列有合并实际P&L、BS、CF，箭头文字具体写市场／成本中心P&L、BS。 | 比较实际与预算，并为预测提供基数。CF的具体交换内容须核字段。 |
| 2–4 | AI SF结合历史销售、门店假设、金价、促销及重点系列上市计划生成Trendline。PT接收Topline，Finance完成调整并纳入P&L。 | PT按市场／BU建立驱动模型，合并部门费用，联动资产负债表、库存、现金流及资本开支。 |
| 5–6 | PT → AI SF传回财务调整。AI SF分配到店，向DSC提供门店销售目标。 | 配套Excel步骤7–10进一步区分已批Topline与AI基线的差额、门店分配、RGM审阅及周／货类勾稽，避免将全部已批金额当成新增调整再叠加。 |
| 7–9 | PT → DSC提供库存目标。DSC拆至SKU，支持自动补货并形成OTB。DSC → PT将OTB作为库存／现金流模型的输入。 | Excel步骤13补充本轮OTB及期末库存回传，步骤15把更新后的库存／周转目标供下一轮使用。PPT未标这两条流的所属轮次。 |
| 10–11 | 预算批准后PT可生成上传模板提交S4／EAS，或通过接口提交。S4／EAS回传实际支出、项目及活动明细。 | 对照预算及上年实际，并为后续预测提供依据。预算提交方式待定。 |
| 12 | PT → Power BI发布实际数与差异。 | 供非财务用户查阅。Excel另列门店预算RSV到Power BI，二者的指标及受众应分别定义。 |

配套原Excel《CTF Planning Tool and AI Tools_data flow_v2_sent》的DataFlow工作表有16步。第5步初次传PT的数据按Driver、月、区域汇总，不带货类。第10步把店×周×货类目标供DSC使用，PT另收较高层级结果。PPT圈号、Excel步骤及项目接口E1–E5／X1分别引用。ICS→o9自动输入继续保留在完整流程图中。

### 8月ICC-SBA汇报中的模型与业务分工

封面标注2026年8月。文件名含0807，P6内嵌邮件日期为8月10日，故按8月历史材料引用。P2为议程，P9为致谢，流程、模型、招标及排期见P3–8。[《销售预测项目汇报20260807v4 1》](https://chatgpt.com/library?file_id=libfile_fde3_f-0c09555192188191b9e420f845210994_15583dc88e508191963b6ed2390f4d47&account_id=personal)

P3把工作分为三层。第一层用历史、标签和未来假设算出销售基线。第二层在基线上做业务及管理调整，同时开展系列结构及区域／店群的商品组合规划。第三层结合调整后目标和商品组合计划（AP）分配到店，形成门店层MFP，进而支持26周DP与OTB。P4–5说明各模型、负责人和产出。

| 历史设计中的模型 | 责任及用途 | 当时列示的输出粒度 |
|---|---|---|
| M1 销售预测 | AI SF用历史、标签、金价、节庆及促销假设建立Trendline，输出RSV、件数、售价及折扣。 | 店×周×货类／系列。Selling Price保留原指标名，具体价格定义按蓝图核对。 |
| M2 门店目标分配 | AI SF参考AP将调整后总目标拆到店，输出RSV、件数、售价及折扣。 | 店×周×货类。与11月所称RMIP对应的是门店目标分配职能。 |
| M3 商品组合规划 | 商品团队决定各地区／店群应配哪些商品，由供应链／DSC承接组合计划。 | 地区／店群的货品组合可细到SKU，供分配及执行参考。 |
| M4 执行计划 | DSC将MFP转为26周计划，考虑供给和执行约束，驱动采购规划。 | 店×周×SKU，覆盖26周。P3–4使用distribution plan，P5另用Demand Plan，引用当前DSC口径时以其项目定义为准。 |

这里的26周是DSC执行计划窗口。AI SF预测跨度按现行约18个月／78周理解。

P5将Driver调整、Rolling Forecast及高层MFP放在Finance／Planning Tool，将系列目标、AP和执行计划放在Supply Chain／DSC。MFP应与调整后的Rolling Forecast一致。DP可因供给、补货等执行条件偏离MFP，执行结果回到PT支持库存和现金流分析，Power BI支持决策。P5亦提出o9作为预测和执行规划平台，具体部署及接口仍依赖后续设计。与11月DSC材料衔接时，须分别看商品端买货建议、财务OTB额度及两者如何对齐。

### 招标及旧排期的使用范围

- **P6招标进度。** 截图邮件记8月10日评审意见。述标、技术／商务评标及结果评审标完成。议价澄清及定标发通知当时仍待推进。因评委打分有差异，会上建议ICC先找技术排名前二的意臣（5.46）和览众（5.17）了解技术模型与项目匹配度，待澄清后再考虑调分及确定商务议价名单。表中总分前二为意臣（8.46）和杉数（6.89），览众列第三（6.81）。技术得分、综合得分和后续签约各有依据。此页未提供可用于准确率验收的预测回测结果。
- **P7–8早期计划。** P7拟8月中旬定标发通知、8月下旬确定PM和财务专家、9月初启动调研、10月中旬确认蓝图。P8把PT／DSC集成讨论及各自UAT列入时间轴，上线阶段画在2027年4月刻度附近之后，未写具体上线日。现行v2.5基线为2027年2月M2、8月M4、11月M5。11月19日提到的1月蓝图汇报及个人对签收时点的估计，分别按最新规划会议记录使用。

### 11月19日三方走查可直接使用的待决问题

1. **Finance批准什么版本、AI按什么粒度分配？** 最新业务期望可选Trendline与Adjustment版本形成RMIP。若门店已填年度或月度总目标，仍可能需要拆到周及货类。具体调整入口、审批、回传差额和剩余分配，应同时覆盖Top-down与Bottom-up场景。
2. **目标和库存结果如何交接？** AI SF提供财务门店销售目标，o9基于商品结构及供应条件制定执行计划。正式蓝图仍须定义直接传递或经PT的路径、AI／BI的汇总责任、本轮及下一轮的版本和对账方法。PT Phase 1沿用既定外部集成范围边界。
3. **三方要确认哪些产物？** 11月17日要求先向项目组及供应商发已对齐流程，书面收问题，再形成签认的端到端流程图和共用数据定义清单，补齐数据湖、Power BI、ICS等实际流经系统。11月19日会中称曾向意臣提供关系图及I/O Excel，具体所发版本和Novus／o9收件情况仍待核实。12月3日／8日仍为征询安排，SF002需求签收前置继续跟进。

前版记录：版本：v72 · 2026-11-19。修订：吸收11月17日AI SF双周会、11月18日门店工程调研及11月19日FY28规划讨论，更新业务牵头、蓝图演示、工程历史取数和三方沟通。

## AI SF双周会、工程数据调研与FY28规划（2026年11月19日收录）

本轮核对11月17日双周会书面纪要、11月18日工程调研中英文纪要及11月19日AI Forecast Planning完整转写。11月19日录音约28分15秒，已核时长，内容依据转写，录音未独立听核。工程纪要中英文来自同一邮件。规划转写使用匿名编号且部分段落混录，管理方意见按正文记录，直接点名的行动按姓名记录。涉及过去项目的主观评价及对他人想法的推测不作事实引用。相关来源见各节。

### 11月17日双周会及11月18日发出的会议纪要

黎新洪于11月18日09:55:51（UTC+8）发出纪要，正文明确是11月17日会议。到会、交付和付款状态以纪要实际写明的范围为准。邮件记业务调研完成第2周（计划共8周），供应商拟11月下旬汇报阶段成果，当周继续开关店、新系列，以及门店、销售折扣和工程系统的数据调研。项目计划仍待项目组签收，首笔费用列为即将支付。11月23日的阶段汇报安排仍是此前导出线索，邮件只支持11月下旬。参见[11月17日双周会纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-bdba710833308191a5069d8e868c2ba7_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

- **先发图，后细化。** Karen和任波建议先把已对齐的业务功能、流程图和结论发给三个项目组及供应商，书面收集问题，再细化范围与颗粒度。12月上旬按两天、四议题安排，产出为三方签认的端到端流程图及三系统通用数据定义清单。纪要未给精确日期，既有12月3日／8日仍为征询方案。系统全貌还须纳入数据湖、Power BI、ICS及其他数据流经系统。具体接口、在线／现场安排、技术代表与供应商时间继续核实。
- **把自动化写进蓝图。** 供应商阶段汇报需再强调大量手工Excel流程的系统化或自动化。开店、关店、移位、翻新等先交意臣提出方案，写清目标、现状差距和分阶段步骤，项目组评估可行性，有成果后再向Karen／Patrick汇报。自动化后应用AI能力。纪要明确要求每个影响因子能单独用AI算出预测结果，准确率达标与否都能解释原因。可用单因子情景及基线对照核实业务期望，因子交互、解释层级和验收方法仍待蓝图设计。

| 原纪要列出的行动 | 责任人或后续安排 |
|---|---|
| 发送已对齐的业务功能与数据流程图给各项目组和供应商，尽快约时间 | Vivian。 |
| 1月份汇报蓝图方案，包含整体系统集成全貌图 | 黎新洪。成果汇报日期及蓝图签收分别跟进。 |
| 组织意臣给出开关店、移位、翻新等的系统化方案，评估后向Karen／Patrick汇报 | 黎新洪负责协调，意臣拟方案，项目组评估。 |
| 12月双周会按已对齐的系统分工汇报整体进度、三系统调研结论、需求调研成果 | Vivian／黎新洪。 |

### 11月18日门店工程数据调研及历史取数

会议纪要记11月18日10:00—11:00，赵秋红当日19:38:38（UTC+8）发送英文正文和内嵌中文DOCX，邀请补充纠正。两份主要规则一致。中文说工程系统自2024年10月起“较完整地用于工程管理”，据此记录覆盖口径。英文多列一位参会者，名单作纪要记录，实际出席待各方核实。参见[门店工程数据调研邮件及中文纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-6f46e06de6848191baf87f867a8090bf_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

| 主题 | 已有说明与复用方式 |
|---|---|
| 历史覆盖 | 2024年10月起工程系统较完整使用。已进入管理流程的项目包括筹备、施工和已完工。系统无固定年限清理规则，实际留存及字段完整度须抽样验证。更早项目主要依靠线下台账。拟取约三年并争取从FY24开始，未立项的远期计划需另向Finance／业务或BD取。 |
| OA、工程系统和iStore | OA立项后进工程系统，后者按逐项目保存类型、门店标识、勘察、图纸、计划节点、进场、日志、完工、验收、计划变更、形象和面积等。iStore提供当前基础信息、部分变更历史及实际开关店日期，用于关联和佐证。工程系统是同一门店多次工程事件的主要取数来源。 |
| 实际营业状态 | 工程完工表示现场施工到可进入开业准备的阶段。实际复业还受商品、IT等准备影响，验收后局部整改也未必改原完工日。施工前设计筹备可仍营业，施工中可能全停、局部营业或经临时位交易。须将计划、进场、完工、验收、实际停业和复业字段分开，并结合业务营业记录核准期间。首次开店／永久关店日期单独保留。 |
| 铺位和面积 | 工程分类有新开、翻新、移位、扩铺、局部整改、临时位、撤场、局部撤场。整体面积与营业面积分别记录，后者扣除仓库等非营业空间。一店多铺位时，局部作业可能只影响某铺位，门店行号仍显示正常。工程团队拟按铺位号细分，历史铺位及面积变动可追溯程度要样本验证。移位与经营性质转换分别跟踪。 |
| 预测用途 | 对历史分析使用实际事件节点，连同真实营业状态、销售、客流和受影响面积识别施工暴露、停业损失及复业变化。工程提供事件和状态，FY27 6+6样表提供财务测算，须以有效期间内的源行号／门店编码映射对接。停业影响、临时位销售及复业增量继续按各自来源判断，避免把施工期间全部视作零销售或同比差全部归因于翻新。 |

黎新洪与项目组核系统较完整使用前的线下台账。项目组先用事件、营业日期、销售、客流和面积核是否能识别全停、局部施工、临时位及面积变化，再提缺字段。会议已举行并取得会后纪要，历史导出、字典、铺位覆盖和对接验证待取证。6+6样表的计划完工月、临时位补回假设和复业模型保持其财务测算用途。详见11月18日样表专节。

### 11月19日规划讨论及管理要求

转写记录09:02—09:30，正文00:00—27:27。FY28预算、蓝图可用性、Finance业务推进和三方预沟通是本次的工作重点。参见[AI Forecast Planning转写](https://chatgpt.com/library?file_id=libfile_fde3_f-434cc6f5be108191b5a9c24a54c14f8b_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[录音63](https://chatgpt.com/library?file_id=libfile_fde3_f-3d99954f0bec8191bf6f18bfba863765_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

1. **FY28预算路径**（00:00—04:04、23:13—24:36）。先讨论向ICC预留约0.5–1 million做CR，收敛为约1 million的条件方案：如果一期按期，先考虑用于香港／澳门扩展，FY28内如需CR再评估调整。金额币种、财务批准、重拨权限及二期范围仍待确认。现行100K已在一期范围，价格字段、币种和阈值边界沿用待核清单。先核ICC今年向谁收集预算需求，如需提供两至三年系统及主数据路线图，再准备投资依据。既有二期方向留作机会池；本会没有进一步确认电商、独立日级预测或其他市场的预算。
2. **FP&A需求由Finance牵头**（04:47—06:14、08:02—08:56、11:37—12:42）。Vivian和Sampson组织业务需求与日程，先核关键财务人员可参加时间。Sampson持续追踪全部专题、依赖、待定决定及收口，既有经验清单可由黎新洪和意臣补充。技术集成、数据清洗等继续由ICC牵头，按现有Finance／ICC双PM分工执行。11月16日确认供应商可负责发会邀，本次强调实际议题和时间由Finance掌握，发邀操作按具体安排确认。Sampson可向意臣说明旧EP App的版本控制及关店录入等经验，按CTF流程验证可用部分。
3. **蓝图先看Demo再谈签收**（06:14—07:01、08:56—10:55）。签收前演示应用实际操作与界面体验，覆盖如何输入金价等假设、运行Trendline及处理业务输入。画出完整数字化终态，确需过渡时说明桥接步骤、持续期及退出条件，避免业务持续依赖手工Excel。会中判断一月充分确认及七月上线／八个月工期有风险，个人预期蓝图签收可能在2027年2月底或3月初。将1月方案汇报、M2签收、M4上线各自跟进。正式基线仍按v2.5记录M2为2月、M4为8月，变更待与双方对齐并留证。1月15日仍无批准记录。
4. **版本组合及目标编制**（13:46—18:39）。业务希望在应用里可选择Trendline版本和Adjustment版本，组合成RMIP分配，容纳Top-down及Bottom-up两种财务流程。可以先提供AI基线，再让业务集中调整有差异的门店，保留与地区讨论及认可的环节。建议用业务准确率和实际人工工作量对照验证。80%可用、20%调整与节省约80%时间是口述经验或假设，未有CTF验证。人如何提交目标、模型自何层级预测、剩余周／货类如何分配分别设计。调整入口、批准版本、各系统职责、回传粒度仍待三方明确。
5. **首笔费用跟进**（21:01—23:13）。会中反馈意臣尚未收到首笔付款，需查项目计划签收、Finance／ICC共同确认、发票和付款条件等实际状态，明确当前卡点。相关条件齐备后仍卡在ICC，或未获其跟进，再带到Karen／Patrick双周会。与11月17日纪要“即将支付、项目计划待签收”衔接记录，需凭回执确认提交、签收、应付或到账。会中对供应商额外BI协助的期待无交付承诺。
6. **三供应商先对齐全貌**（24:36—27:27）。会中称系统关系PPT及各系统角色、I/O Excel已给意臣，意臣提出需要走查。提议也让Novus／o9先听清CTF预期的三系统流程，再书面返问题和新增议题，纳入四议题研讨。先提下周约一小时讲解，后讨论12月3日开场的Kick-off用法，具体是否另开预讲、时间、会邀和人员仍待落实。Vivian／Sampson需核Novus技术代表及Dennis可用性，Dennis表示会拉技术同事的口述待确认。现有12月3日／8日征询及内部准备节点保留为计划状态。规划讨论再次澄清业务边界：AI SF形成门店销售目标，o9从商品结构及供给角度规划如何达到门店目标。o9也可使用门店粒度，接口细目、数据回传和范围打和由三方继续确认。SF002所需正式对接与签认成果待完成。

前版记录：版本：v71 · 2026-11-19。修订：吸收11月18日Claude导出，补录AI SF阶段汇报改期、Ivy待确认事项、Planning Tool新测试人预演及翻新样表固定输入风险；核对三供应商排期与现有原始材料。

## 11月18日Claude导出补充核对（2026年11月19日收录）

对照11月18日完整导出、外发版及拆分记忆包。三份资料同源。已核原邮件、转写和工作簿继续作为业务事实的依据。本节补录原主档未收录的事项，注明导出所述安排的核验状态。导出的对话、Artifact和任务清单截至11月12日，作为历史记录。来源：[完整导出](https://chatgpt.com/library?file_id=libfile_fde3_f-df66bd4cc5248191882f1aa078cddb05_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[外发版](https://chatgpt.com/library?file_id=libfile_fde3_f-1723ac69340c8191a062af2cc8e9cea7_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[拆分文件包](https://chatgpt.com/library?file_id=libfile_fde3_f-9c1523466b788191b4cd13bc3491b666_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### AI Sales Forecast：阶段汇报及业务待确认事项

- **调研阶段汇报改拟11月23日。** 项目01 `areas/ai-sales-forecast.md` 记录，11月17日复核后，原拟11月20日向Ivy、Anita作阶段汇报的安排改为11月23日（周一），由意臣主讲一小时。上一版As-Is流程图尚待Finance核对，汇报需补To-Be流程、AI可增强或自动化的环节，以及Top-down与Bottom-up预测在适用条件和利弊上的业务洞察。尚未调研的专题待完成调研后再纳入汇报。新会邀及实际召开待核。11月20日例会此前拟与汇报合并，例会是否另行举行仍待确认。
- **翻新测算待Ivy审阅。** 项目01 `areas/ai-sf-store-lifecycle.md` 记录，Ivy于11月17日08:54回复，对会后纪要列出的翻新计算提出疑问，表示可能有不同意见，拟11月20日当面讨论。讨论结果和原回复待核。已收到的FY27 6+6表用于说明现行人工测算，AI SF的施工期基线、临时位和复业增量算法仍待业务确认。
- **外部Driver的采购责任待定。** 项目01 `areas/ai-sales-forecast.md` 记录，Ivy对由CTF购买商圈、竞品及天气数据提出异议，并要求单独讨论竞品数据。继续核实可用来源、采购责任和适用场景。导出未载采购决定。
- **已由原表复核的翻新汇总风险。** 《门店翻新增量 (6+6)》`AI12`、`AI30`、`AI45`的东、南、西区直营全年“翻新后店月均”均硬填3.12。下行`AI13`、`AI31`、`AI46`用该值除以各自翻新前店月均后减1。因此这三处展示的全年增幅受固定输入影响，复用时须回查总额与店月分母。全年净增量`G17`单独按三项RSV影响汇总，维持11月18日的原件复算结果。来源：[FY27预算工程翻新6+6(翻新增量).xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-aaae1266bc58819191044c39a8866dcd_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### Planning Tool：11月16日新测试人预演

项目02 `areas/planning-tool-uat-golive.md` 按《Planning Tool UAT测试准备会议》转写整理，记载11月16日13:30—15:28由Vivian讲解、Dennis参加、Sampson协调，为未参加前期设计或演示的测试人走查。与当日下午CAPEX专项实测及11月17日正式培训分别记录。此处为导出中的转写摘要，实际配置、测试结果和问题关闭仍须留证。

| 主题 | 预演记录与后续核对 |
|---|---|
| 样本和导入 | 测试人准备FY27 6+6的4—6月业务样本，预演以3—5个货类或少量行观察系统反应。正式UAT以模板上传为主，每位测试人另试一次粘贴或网页编辑。Vivian要求工作底稿与上传模板对齐。完整市场及E2E覆盖继续按原场景要求验证。 |
| Topline与SSSG | 演示的Topline dashboard显示至Revenue，用户对完整P&L为只读。Store Concept示例仅录月末数，并测试与Store Count不一致时的提示。SSSG需本期及基期RSV与件数，UAT可用样本值，上线前由市场准备实际基数。粒度、权限及提示应按实际环境复核。 |
| 费用与后台SG&A | A&P／Professional Fee项目明细及P&L汇总在Phase 1分别填报，联动留待Phase 2。预演中Dennis补回SG&A dashboard的Revenue行。后台SG&A率用市场还是集团收入为分母，待Vivian与Elsie／Ivy确认，Dennis向Issac核对。 |
| 库存与Actual覆盖 | 演示按>100K输入价值、数量和周转用COGS，低价段由系统倒挤。Topline COGS能否复用于库存周转仍待确认，币种及恰好100K的归属沿用现有待决。Vicky提出香港“金箱”库存找不到对应货类，由Vivian与Elsie核P&L及库存的共用货类。预演还展示了部分FY26 Actual按截止月覆盖及后台实际数留在父级，完整性待数据核对。 |

### 跨项目冲突与证据取舍

- **三供应商会议。** 导出的项目01仍列12月3日及10日两个下午。11月16日原始讨论先提10日，随后明确优先向供应商征询12月3日及8日，修订议程与之相符。当前沿用这两个拟定下午14:00—18:00，四项议题及业务前置见原筹备专节。供应商答复及正式会邀待核。
- **FY27 7+5F和DSC。** 7+5F以11月16日已核原工作簿的45张表及版本实际列宽为准。DSC导出未提供11月13日UAT签收、11月19日Go／No-Go或11月30日上线的新回执，沿用原目标与待核事项。

前版记录：版本：v70 · 2026-11-18。修订：吸收FY27 6+6工程翻新RSV样表，确认三项净影响、逐月增量方法、计划范围、临时位与历史数据边界。

## AI SF门店翻新增量测算样表（2026年11月18日收录）

本次收到FY27 6+6翻新RSV影响样表，可用来还原门店财务的现行测算。本表与11月16日访谈描述的三段影响一致，现场展示版的文件身份仍待核。工作簿有10个工作表。两张可见表为《门店翻新增量 (6+6)》和《10.翻新明细表》。八张隐藏表保留3+9和预算底稿、装修过渡临时位、未纳入的引流临时位、Main翻新计划、FY26实际RSV及BD数据。本次核对了公式、保存值和依赖，另按明细复算汇总。收录日期为11月18日，原表属于FY27 6+6版本，11月16日所提7+5更新表、工程系统历史及实际起止仍待取得。来源：[FY27预算工程翻新6+6(翻新增量).xlsx](https://chatgpt.com/library?file_id=libfile_fde3_f-aaae1266bc58819191044c39a8866dcd_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

### 现行测算的三项RSV影响

11月19日补充复核另定位东、南、西区直营全年店月均固定输入及受影响的增长率，见本文件首节。

| 环节 | 工作簿取数与计算 | 适用范围 |
|---|---|---|
| 装修期间的销售影响 | 明细X列记录金额，混有录入值、引用FY26月均N列等公式及空值。汇总AE14等按区域、经营类别和AB计划季度取X并加负号。 | 当前表将整笔影响归入计划季度。跨月／跨季施工的分摊、实际停业天数、节庆影响及空白原因仍须核。 |
| 装修期间的临时位补回 | 明细Y列记录回补。Y7按`X×50%`，Y531按`X`，其余有录入值、0或空。汇总AE15等与X使用同一计划季度。 | 比例是样表的个案输入。过渡期页记录临时位、展期、申请等，Y3反查明细Y；回补值由主明细管理。引流提升销售另页标明“未包括”。 |
| 复业后逐月增量 | AQ:BB使用已纳入月份的FY26同期RSV，典型AW4按源行号D及月份对`FY26RSV数据`的J列做SUMIFS，再除以100万。预计月示例BO4=`AW4×AH4`，CG4=`AW4+BO4`。部分已纳入的5—7月用FY27实际减FY26同月，例如BJ519=`CP519−AR519`。 | BI:BT的非空值共2,242个店月，包含2,119个按同期基数×增幅的预计值、119个实际同比差和4个直接录入值。按保存值，复业后结果混合实际和预计。 |

**净增量＝负的装修期影响＋装修期临时位补回＋复业后增量。** 汇总第14—17行分别对应三项及结果。全年保存值按表记载以百万计，约为−827.74＋221.72＋1,219.97＝613.95。由明细X、Y及BD重算可勾稽，按完整精度加总。第16行也可由同期基线与复业后结果的差额复核（`G16=G11−G9`）。这些数字用于定位本版本的测算结果。已入实际的同比差仍包含同期其他经营变化，翻新的独立贡献需要单独验证。

### 时间、门店范围与增幅来源

- **时间与起算月。** 明细AB／AC／BC分别为计划季度、计划时间和完工月份。4—6月为Q1，7—9月为Q2，10—12月为Q3，1—3月为Q4。AC含531个日期和17个文本，例如只给月份或状态。明细第4行从9月完工后10月计入，第5行8月初完工从8月计入，另有135行本财年无复业增量月。月份由实际入列情况体现。汇总G8的“翻新月数合计”统计纳入增量计算的非空店月。工期、实际复业日期及天粒度仍需工程数据。
- **计划覆盖与分类。** 《10.翻新明细表》4:551共548条计数为1的记录，本快照D列源行号唯一。四大区及MONO科都有，原位350、移位174、扩位24。汇总G7按计划季度和经营类别COUNTIFS，Q1—Q4分别53／118／208／169。S、T列保留不同口径的审批状态，S列表内有97条“已审批已完工”、130条“已审批待完工”，其余321条为短横线。直营用G列运营方＝直营，加盟寄售／批发用F列分店性质。第4行F为合营寄售、G为直营，自动化映射须复核两个字段。
- **分开使用增幅与历史基数。** AH1注明可用BD、3+9和当区形象平均。AH列实际有145条`第一年月均AE÷近一年月均AG−1`、189条查3+9、84条取AJ的BD增幅、130条录入值。AF另以FY26月均N为分母。BD的`T:V`为翻新前月均、第一年预计月均及增长。增幅来源和适用期需随版本保留，FY26同月基数与近一年月均承担不同计算用途。
- **实际数据的截面。** 明细CO:CR仅有4—7月的FY27实际值，CN只在少数行做小计，复用时以有值月份和原始销售记录核对。6+6标题下仍需区分已录实际、实际已被用于差额、预测和空白。FY26历史页有97,637条记录、12个月，含分店号、源行号、根行号、性质、组成及RSV。按分店号×月核查无重复，按源行号×月有10,100组对应多条记录。样表在源行号×月做加总，在2,242个纳入月份中，2,154格公式基数能从源表复算。另有88格直接录入，其中53格与源行号×月直接加总有差异，须追溯调整来源。548个计划源行号中544个在历史页命中，已命中的6,396个源行号×月有870组对应多条分店号。用于建模前须核有效期内的门店映射、组成范围和多号销售归属。历史页含零销售和非前线门店记录。

### 数据核对及后续取证

- **样表中的缺口。** X空白56条，Y空白150条。AJ查BD有341个`#N/A`，AH采用其他来源的行仍可有增幅。汇总第19—21行的多金点位有遗留`#REF!`，H19明确写“工程增量里不计算了”，G17公式沿第14—16行计算。过渡临时位支持页也有匹配失败。文件带5个外部工作簿引用，历史及支持页部分公式依赖外部数据。两张可见页公式无直接外链，本轮使用文件保存值，未刷新外部链接。
- **AI SF数据用途。** 这份样表提供业务计划、历史销售底数及测算方法。训练和回测需要带版本和有效日期的历史事件、当时可见的计划、实际开停业时间、临时位是否经营及销售归属。单凭计划完工月或零RSV无法确定实际翻新。财务同店继续使用上一完整财年口径，翻新不会自动取消同店资格。模型应核实施工损失、临时位回补、复业变化落在基线、Driver还是财务调整中，防止重复计入。
- **待接的原数据。** 11月16日讨论所提工程系统对接继续追踪。将已收到的6+6样表用于核工程台账、区域BP／BD计划、历史计划快照、已批和实际日期，以及临时位的可取字段。保留Ivy要求的数字化输入方向，按项目推进确认正式数据源与维护责任。

前版记录：版本：v69 · 2026-11-17。修订：吸收新系列规划与iStore主数据两封会后邮件及中文附件，补录新品净增量、铺货与ASP、编码变化、邻店承接、数据获取和八项行动；纠正中英纪要差异，保留资料未交付、规则未验证及全部其他项目更新。

## AI SF新系列规划与iStore门店主数据调研（2026年11月17日）

### 来源与状态更新

本轮完整读取赵秋红发出的两封会后邮件、英文正文、引用会邀及各自中文DOCX附件，并核对邮件Header与MAPI提交时间：

- [新系列规划调研会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-771c19f716388191a6a2d45f88e1ce39_15583dc88e508191963b6ed2390f4d47&account_id=personal)：会邀及正文记11月17日15:00—16:00，北京／香港时间；邮件22:36:15发出，附《CTF 财务需求调研 2026-11-17.docx》。
- [iStore门店主数据调研会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-d69d5f34d1108191b7ea257282ca6df4_15583dc88e508191963b6ed2390f4d47&account_id=personal)：会邀及正文记11月17日16:00—17:00，北京／香港时间；邮件22:30:40发出，附《CTF 数据需求调研 2026-11-17_中文版.docx》。另附图片为供应商签名标识，不作为业务证据。

两项专题由此前“拟约／已安排”推进为**已收到供应商会后纪要，有举行的书面证据**；时间是会邀／纪要所列，不等于已核实际起止。邮件均请求补充、纠错，只有发件人会后总结及原会邀，没有业务批准回复。本轮未提供这两场的原始转写／录音，故内容按**供应商书面整理的现状、阶段性共识与待办**吸收；中英为同源，不能作为两次独立确认。两份新系列测算表、iStore字段清单／关店推荐规则未附，不记成资料已取得或验证完毕。

### 新系列规划：业务目标、财务测算与AI逻辑分层

| 主题 | 本次纪要补充 | 使用边界 |
|---|---|---|
| 商品目标与财务预测 | 商品／产品规划团队在财年初规划新系列、预计上市时间及销售目标，重点系列结合铺货范围测算，与区域沟通后自上而下拆目标。Finance按实际经营信息独立测算；两边有差异先核铺货范围、发单计划等，再判断是否调整预测。 | 明确两套计算过程及核差顺序，不代表商品目标直接覆盖FP&A预测；具体审批、打和节点与系统承接仍未定，也未关闭11月11日市场／商品目标协调scope。 |
| 上市前冷启动 | Finance先按定价及货品构成估ASP，再参照价格／定位相近的现有系列估件数及RSV；商品／产品规划提供参照。 | 这是本场人工做法，不把顺序直接固化成AI算法或指定相似度权重；与既有RSV、Qty、ASP逻辑分开追溯。 |
| 发单与供货 | 发单件数、预计回货和售罄用于检查估计件数是否落在可销售范围；生产、回货及铺货节奏影响放量。数据有业务提供和系统查询两类来源，可向Power BI／商品规划系统核查。 | **发单件数不等于销量预测**。数据可查的说明不证明字段、历史、完整性或接入已核；人工可行性检查不自动把11月13日首轮无库存封顶的需求预测改成库存上限模型。 |
| 铺货与爬坡 | 不同门店可能分批上新，铺货门店逐步增加；万相有较明显的爬坡与相对稳定阶段，但不同系列表现不同。 | 不设全部门店同日上市、统一爬坡长度或固定稳定期；需要系列×门店的实际／计划覆盖及有效日期，具体可用字段待核。 |
| ASP结构影响 | 万相ASP低于原有整体水平，销售占比上升可能拉低组合ASP；应区分件数变化与mix变化。 | 组合ASP降低不自动意味着单品降价、折扣增加或预测变差；本场未给通用数值参数。 |
| 当前财务范围 | Finance重点测算传承、传福、传喜等标志性系列，非逐系列单独测算。常规“大海货”新品可能替代差款，在现行财务预测中作为日常货类生意，不逐款按重点上新处理；退出SKU有标记，可能去奥莱或回中央仓。 | 这是人工预测现状，**不取消AI SF对所有有Collection标签产品的系列输出要求**，也不等于每系列必须独立建模。未给退出标记字段、强制处置规则或覆盖验证。 |

### 万相案例：净增量与蚕食的测算边界

中文纪要说明：以传承、周大福故宫、传福、传喜等定位相近、体量较大的系列作观察对象，选基线周时尽量避开促销与特殊事件，建立旧系列稳定件数基线；再把**万相上市后的销量＋这些旧系列同期销量**与上市前旧系列基线比较，考察净增量。不能把万相全部销售当成货类新增，也不能只看旧系列下跌而漏掉新品销售。

较小系列的分流可能淹没在正常波动中；本次没有统一蚕食率、固定基线周数或因果归因结果。跨期比较还需核相同门店范围、铺货扩张、价格和促销等条件，这是后续验证要求，不是已签收模型。**是否把蚕食作为AI Forecast固定逻辑，仍以历史数据和模型验证决定**；项目组拟分析传福、传喜等既往上新案例。

### 新系列中英纪要的明确差异

1. 英文第1点后混入“1.2 Marketing Campaign Classification”及人工营销名称分类段落，中文附件和本场其余结构均没有该段。按疑似误贴处理，**不据此登记为本场新结论**；11月13日已核营销分类事实继续保留。
2. 英文第3点写上市后“existing series”的合计，未明确把Wanxiang纳入比较，而中文明确“万相＋相关旧系列”。后续复用按中文保留完整比较范围，并将英文遗漏作为待更正项；没有原始转写，不能声称已逐句听核业务口径。
3. 中文第4点另有“新系列上市时通常按定价销售，没有折扣”，英文未载。保留为本场供应商中文说明，**“通常”不是所有新系列／全上市期一律禁折扣**，适用范围及活动例外仍需业务核实。
4. 两封英文参会名单均额外列Jiachen Qian，中文名单未列；新系列英文姓名拼写亦有差异。收件人／抄送不等于实际到场，不补造出席证据或个人责任。

### iStore：主数据、编码、标签与数据来源

| 主题 | 本次书面说明 | 待核及与旧记忆衔接 |
|---|---|---|
| 经纬度与接入 | 主数据包含地址、经纬度、组织及标签，已有标准API。项目组现有表未见经纬度，需核数据湖与现用表。数据湖主数据据称按日更新，API可更及时；按预测时效选择。 | **当前提取表缺字段不等于源系统无字段**。优先核数据湖已有数据，再补缺口；未确定AI SF最终接口路径或SLA，也不证明API已与项目连通。 |
| 组织与标签 | 大区以下继续细分管理层级，通常按地理管辖；“下沉门店”等跨地区分类通过标签维护。 | 不强行把业务标签变组织层级；完整层级码、标签字典、历史有效期及覆盖待核。 |
| 转营与编码 | 中英文均明确：**加盟↔直营时`ref_branch_code`会变，单纯装修／店内位置调整不变**。开单模式由前端零售系统管理，不属本次主数据维护讨论范围。 | 11月11日vendor关于经营模式变化仍关联相同`ref_branch_code`的说法此前已标待核；本次较新书面说明不支持把该字段当跨性质永久标识。仍须核`branch_code`、`ref_branch_code`与分店号／原行号／根行号的对应及全历史映射，不直接画等号。 |
| 营销参与门店 | 能否从iStore取得活动／试点门店名单，取决于业务有无维护标签；没有时向营销活动业务系统取清单。 | 不假定所有活动均已有统一标签或iStore全覆盖；需核来源、活动ID、门店及有效期。 |
| 山姆自提柜 | 纪要称目前未在门店主数据系统按常规门店纳入，Xin Hong协调了解管理标识及归属。 | 新业务实体身份与销售数据关联待核；不自动建立普通门店、扩AI SF范围或认定企业无数据。 |
| 客流 | 区分经过门店人数与实际进店人数；数据湖／管理报表据称有来源，逐店覆盖待核。 | 两种客流不能混用，也不能当全店完整可用或AI有效Driver已验证。 |

### 关店后的邻店、会员推荐与销售承接必须分开

经纬度支持识别邻店，但主数据团队没有现成的“几公里内承接多少销售”结果。唐小龙提及已有**关店会员推荐规则**，按业务优先级、加盟商属性、品牌及距离推荐其他门店；推荐次序既不等于按距离平均分配，也不证明会员实际转店或销售转移比例。

会上提到的**约60%承接率**仅待核估计，未给计算依据、样本、时间窗或适用范围，不能写为固定模型参数、集团认可比例或全量实际结果。这与11月16日门店BP在关店缺口测算中不加周边吸收的现状并存；要另核原店损失、邻店新增及集团净影响，避免两边重复扣减／补回。本次也没有批准直接以会员推荐规则替代销售转移模型。

### 历史事件与未来门店计划分别处理

已发生的开关店、翻新、转营应保留可追溯历史记录；未来BD等团队维护的计划表是随业务变化的预测输入。项目组先评估Finance已有计划表能否用于预测，再判断是否进一步对接BD上游。这个研究顺序**不代表批准长期只用Excel上传**，11月16日要求供应商给出减少多环节手工传递、统一版本及提升时效的技术方案仍有效。

较早年份可能受特殊经营时期影响，历史窗口按建模需求选择，本场未指定排除哪些年份。iStore专题已取得会后书面记录，**不等于11月18日工程系统专题已举行**，也未取齐历史翻新、临时柜、未来三年计划或两套门店等级资料。 11月19日补收11月18日工程专题纪要，已核会议举行及工程系统来源说明，实际数据覆盖及交付仍待验证。根行号定义、原行号跨性质追溯、传承多号合并历史仍待验证。

### 八项后续行动

| 来源 | 行动 | 原纪要负责方 | 当前状态 |
|---|---|---|---|
| 新系列1 | 将会上两套新系列测算表交Rita并放项目共享区域 | 财务相关同事、Rita | 待交付；邮件未附测算表。 |
| 新系列2 | 核Power BI／商品规划中的发单、回货、铺货数据及配货／发货流程 | 项目组 | 待字段、历史及输入适用性验证。 |
| 新系列3 | 分析传福、传喜等历史上新与旧系列变化，评估蚕食建模证据 | 项目组 | 待分析；不预设固定蚕食模型。 |
| iStore1 | 提供门店字段清单及关店会员推荐规则 | 门店主数据团队 | 待收到并核映射／优先级。 |
| iStore2 | 核经纬度是否进入数据湖／当前表，整理预测缺字段 | 门店主数据团队、项目组 | 待核覆盖；不是已修复。 |
| iStore3 | 核约60%承接估计的依据及周边销售分配逻辑 | 项目组、Finance | 待业务验证。 |
| iStore4 | 核活动门店名单来源、山姆自提柜管理及数据标识 | Xin Hong协调相关团队 | 待各数据Owner确认。 |
| iStore5 | 梳理Finance开关店／翻新／转营计划输入，评估BD对接 | 项目组 | 待流程与技术方案；未确认长期运行方式。 |

两封邮件均未给这些行动的硬截止或完成回执；团队级Owner不自动转为Sampson个人全责。iStore英文“Qin Qian”与中文／会邀“覃茜（Qin Xi）”存在姓名差异，不据此新增人员。本轮只更新共享记忆及AI SF当前快照，并为旧编码说法增加后续证据注记；未更改原邮件、Tracker、业务规则Word、日历或自动任务，未发出任何消息。


前版记录：版本：v68 · 2026-11-17。修订：吸收Vivian开发／报表Model Building正式签收、UAT场次及测试账号通知，核对六份154行执行脚本并校正SSSG／Collection导入导航；区分阶段签收、UAT和上线审批，保留CAPEX待改、AI SF最新调研及其他项目全部内容。

## Planning Tool模型搭建正式签收、UAT通知及六份执行脚本（2026年11月17日）

### 开发与报表页面的Model Building里程碑已明确签收

11月16日新测试人预演的流程、权限与待查配置见本文件首节，与本次里程碑签收及正式UAT分别记录。

来源：[RE_ Workday Adaptive Planning Phase 1 Development and Reporting Sign-Off (1).msg](https://chatgpt.com/library?file_id=libfile_fde3_f-a41e4bf2979c8191901c1c9d23792525_15583dc88e508191963b6ed2390f4d47&account_id=personal)。已读取完整正文、引用邮件及发送属性；Vivian于**2026年11月17日09:15:51（北京时间）**明确回复Dennis和Andy，确认Planning Tool开发与报表页面完成的签收，并明示这是**“model building”里程碑**。

**当前状态由“客户待复核／尚无签收证据”更新为“开发及报表页面的Model Building里程碑已获Vivian书面签收”。** 这是11月17日的主动确认，不是依据Dennis于11月5日提出“11月6日结束前无回复即视为签收”的推定，也不追溯写成11月6日或9日已签收。11月5日前置修改及11月12日当周末前签收目标保留为历史。

该邮件签收对象与其他状态分开：

| 对象 | 11月17日证据状态 |
|---|---|
| Phase 1开发与报表页面／Model Building | Vivian正式邮件已签收；不再沿用“尚无阶段签收证据”。 |
| UAT场景执行、问题关闭及业务验收 | 仍需实际测试、结果留证、修复复测和UAT签收；本批六份结果栏为空，11月16日CAPEX也仅有部分操作证据。 |
| 上线就绪与Karen／Patrick邮件审批 | 未因模型阶段签收自动完成；培训、数据、账号／权限、测试及原五项上线条件继续分别验证。 |
| 逐条配置、合同顺序和付款 | 邮件未逐条列A&P Campaign、Special Event、Group Backoffice等修改结果，亦未提供Eddie对历史先后顺序问题的答复、发票／付款或合同条款结论。不再以缺逐条附件否认本次阶段签收，但也不把签收等同全部缺陷关闭或款项已付。 |

引用的Dennis旧邮件提出UAT问题及变更登记、时间允许则调整、来不及的变更记到Phase 2；本次简短签收不应扩大为允许所有缺陷延期、取消既有需求或豁免Critical＝0、High＝0、每模块Low≤3。Phase 1／Phase 2范围及变更确认仍按具体事项处理。

### UAT通知、场次及测试账号信息已发出

来源：[回覆_ Planning Tool - Training for UAT participants.msg](https://chatgpt.com/library?file_id=libfile_fde3_f-71e249d80ed48191aa6c84293e6c4f94_15583dc88e508191963b6ed2390f4d47&account_id=personal)。线程内Sampson于**11月17日11:04**发出参测脚本及准备要求，Dennis于**11:14:55**回复开发／测试环境登录说明。原约会为Vivian于10月23日发出的11月17日10:00—11:00 Teams培训邀请；这两封后续邮件不包含出席或培训完成记录，不单凭发送时间认定所有参与者已完成培训。

Sampson明确要求：各测试人在对应场次前阅读步骤及预期；有共享目录权限者可取全套，无权限者用邮件附件；**11月17日结束前**自行确认能登录、看到对应版本及Level／Entity，并打开脚本中的输入表和报表，有问题联系Sampson或Novus。这是已发出的行动要求，尚无全员完成回执。

| 测试人（按邮件） | 对应脚本 | 场次（北京时间） |
|---|---|---|
| Rita | Topline and Foundation | 11月18日09:30—11:30 Topline。 |
| Zoe | Topline and Foundation；Inventory and OTB | 11月18日Topline；11月19日09:30—13:00 Inventory／OTB。 |
| Yetta | Topline and Foundation；PL and E2E；Consolidation and NOP to NP | 11月18日Topline及P&L；11月19日14:30—16:00 Consolidation。 |
| Jin Xin、Ben | Expense；PL and E2E | 11月18日09:30—11:30 Expense；13:30—18:00 P&L。 |
| Shen Na、Vicky、Lu Zhuo Jun | Inventory and OTB | 11月19日09:30—13:00。 |
| Arthur、Jay（Backup） | Consolidation and NOP to NP；Balance Sheet and Cash Flow | 11月19日14:30—16:00；16:00—18:00。 |

该表进一步明确P&L、Consolidation及BS／CF的下午时间，可作为当前执行通知；不再沿用旧通知中的下午am／pm笔误。Topline与Expense仍同时进行；本表未单列Sampson及Cheng Dan的执行行，不等于取消其既有角色，也不证明Sampson原有跨场次冲突已解决。场次通知不代表参与者已接受日历、实际出席或数据已上传。

Dennis邮件列出9个具名测试账号，对应Yetta、Arthur、Rita、Zoe、Jin Xin、Ben、Shen Na、Vicky、Lu Zhuojun。**该批仅用于实施／开发／测试环境，上线时另用一套链接及账号凭据。** 首次登录须改密码，忘记密码由Novus重置。邮件明确若Jay替Arthur测试，可使用Arthur名下测试账号；只记录为本次测试安排，不推广为生产账号共享规则。回填脚本应按实际测试人记录，不据账号名推断实际操作者。没有单列的人不据此判定无账号；9个测试账号也不等同生产20个license已分配、生产SSO就绪或权限已全部验证。

共享记忆不保存初始密码、账号登录字符串、会议口令或带访问参数的链接；需要登录时回原邮件。该回复MSG仅内嵌签名／图标，六份工作簿是本轮另行提供的文件；虽名称与通知对应，未据此声称已比对邮件原发附件字节。

### 六份脚本本次实物核对

本轮只读核对六本相关工作表、隐藏表、批注及内嵌操作图片，并与11月13日共享记忆对照。**未取得旧六本原件作逐格版本差异比较，故不把新增收录细节一概称为供应商本次改动，也不以无括号后缀推定正式版号。**

| 本次文件 | 正式执行行 | 实际结果／反馈 |
|---|---:|---|
| [Topline and Foundation](https://chatgpt.com/library?file_id=libfile_fde3_f-b5cdcc91304c8191a48981d13e868a2a_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 44，主脚本3—46行 | K／L栏为空。 |
| [PL and E2E](https://chatgpt.com/library?file_id=libfile_fde3_f-f95fdf5c6f4881919451681fd94cc709_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 35，3—37行 | K／L栏为空。 |
| [Inventory and OTB](https://chatgpt.com/library?file_id=libfile_fde3_f-4c47e21bc4c481919ac02816b0c81043_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 23，3—25行 | K／L栏为空。 |
| [Expense](https://chatgpt.com/library?file_id=libfile_fde3_f-0067421334e48191a643e9b955a0f7ef_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 15，3—17行 | K／L栏为空。 |
| [Balance Sheet and Cash Flow](https://chatgpt.com/library?file_id=libfile_fde3_f-d99a33ae4d788191acc99c486e79ba6d_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 18，3—20行 | K／L栏为空。 |
| [Consolidation and NOP to NP](https://chatgpt.com/library?file_id=libfile_fde3_f-fe5eddb369b48191bd21db2b4e6c7175_15583dc88e508191963b6ed2390f4d47&account_id=personal) | 19，3—21行 | L／M栏为空。 |

合计仍为**154条执行行**，不是154项独立需求、已执行数或通过数。Issue Log／Dennis-1为示例，隐藏Age Class Allocation Logic为旧演示数据，嵌图是操作指引，均不能当本批真实执行结果。未附CAPEX新版脚本，不用本批覆盖11月16日CAPEX待改／补测状态。

### 当前操作口径及未结事项

1. **校正上传导航概括**：本次`Submit by template!A44:C44`明确月度SSSG走`001_Store Planning`，`A48:C48`的Signature Collection RSV走`018_Signature Collection`；BS、CF及FX分别在49、50、56行指向Standard。旧11月13日共享记忆曾将月度SSSG／Collection概括为Standard，本轮按实物更正；这不代表已验证配置或确定旧原文件本身改版。A&P／Professional Fee指向CAPEX目的表的旧guide误指仍在，需Dennis核正确入口。
2. **样本与完整E2E仍有缺口**：脚本多用Apr—Jun 2026、CN East及少量货类／dummy，PL区域子合并仍只测East；不能替代11月12日要求的全相关地区、货类及抵销链E2E。HOF同批口径也需统一：Topline主脚本J44列Copy 1及CN／HK Elim；PL J36列UAT Base、Level未列Elim而Data又要求每个Elim等额反向。不能据示例“HJ不抵销”建立通用财务规则。
3. **NOP至NP基线与追溯**：Consol主脚本G6:K6仍要求关闭Copy Formulas Mode、将NGP／NOP复制值到基线，由Arthur操作、Yetta核对。市场重提后须确认刷新；G18:K19的融资成本／SG&A变化需线下计算重传，部分步骤未完整列重贴基线。K4期待Explore Cell追到市场NOP，但复制值后的来源版本／期间及刷新追溯仍须实测，不把菜单存在当公式链完整。
4. **BS／CF边界**：Currency realignment继续手工输入首个Forecast月，其余月为0，期初＝上月期末＋调整；J3的Apr—Jun Actual与J11的4月首个Forecast月需先统一测试版本。BS全年取3月末、Q1取6月末，三个月样本不能证明全年列。DSO／DPO／DII步骤虽列市场输入、Group Elim及Group Only，方法、来源、抵销范围仍待Dennis／Arthur确认。
5. **Inventory层级图是配置／测试参考**：本次Inventory指南G1:U27附近嵌图示CN／HKMO Only放Raw Materials及Adjustment，零售FG按Store Type、Warehouse／Ecomm另列，CN另有Watches FG；须与实际Level及授权核对。图示和IN-04预期“只影响Group”、CS-01拟在Group Only调整之间的范围差异仍需厘清，不能将图当已批准财务口径。100K币种／阈值、NGP／金价、周转COGS期间及OTB业务合理性原未决继续保留。
6. **Expense及其他控制未因脚本发出而关闭**：费用明细与P&L差额提示、全量／增量导入语义、重复和漏行、整版锁与市场权限、Actual缺月、100K与SSSG边界等仍需按预期实测。已配置的FX折算和基础公式不代表金价、费用或市场变化自动驱动全链；Phase 1线下重算、重提、再核输出的步骤保留。
7. **报表、性能及实际结果**：Office Connect按Frank格式刷新、Scorecard／管理层下载可用、集团合并≤1分钟及FY26足量性能均是待执行要求，空结果或几条数据的演示不能证明达标。Model Building签收不取消这些UAT验证及结果留证。

8. **100K、SSSG与报表路线的补充定位**：Topline G24:J24要求P&L Supplement输入Above-100K RSV／Qty、Below倒挤及ASP重算，PL G13:J13对应Revenue／COGS／NGP；币种、恰好100K、粒度、FX是否改变分段及具体输入方法仍待确认。Topline G22的Non-collection需先贴指定公式，G42现状称无SSSG超Topline警示但H42仍预期flag，须按真实行为登记。PL G30虽写P&L经OfficeConnect，不单凭脚本措辞将此前两条输出路线定为已批准；阶段签收邮件未单独指定该路线。
9. **Sampson的脚本拟职责**：Topline J12写Phase 1无系统alert、由Sampson发邮件通知，须与Corporate Planning正式假设发布责任衔接，不能将其当FX／金价维护人或通知已发。Expense拟由Sampson参与HQ上传、增量、版本比较及上传下载核对，Inventory拟参与权限和导出；这些不等于生产管理员已授权或同时段出席冲突已解决。

### 后续使用与维护范围

Sampson及Novus继续承接访问问题；测试人按本次邮件场次预读脚本、检查权限和数据并回填结果；Dennis对齐错误导入入口、数据覆盖／HOF与库存调整等脚本矛盾及待确认算法。以上区分邮件明确任务与本轮识别的复核待办，不新设额外截止日期、不把分析建议当已获供应商承诺。

本轮只更新同一共享记忆及相关当前状态；原两封MSG、六本Excel、测试结果／问题台账、需求Tracker、日历及自动任务均未改，未登录测试环境或对外发送消息。此前AI SF门店BP／管理指导、CAPEX UAT、7+5F及其他项目内容完整保留。

## AI SF 11月16日门店规则调研、供应商会后纪要及晚间管理指导

### 来源、会议先后与证据边界

本轮完整读取两份原始转写，并核对供应商会后英文正文及中文附件：

- [门店销售预测规则调研](https://chatgpt.com/library?file_id=libfile_fde3_f-b7ca8e42bdec8191a81aa191b7fa0a3f_15583dc88e508191963b6ed2390f4d47&account_id=personal)：文档记11月16日17:33—18:26，266段，正文00:00—50:44；以下称“门店访谈”。
- [AI Sales Forecast Discussion](https://chatgpt.com/library?file_id=libfile_fde3_f-b53635b3e55c819183192ddd82d46c8d_15583dc88e508191963b6ed2390f4d47&account_id=personal)：文档记18:29—19:10，129段，正文00:22—41:17；以下称“晚间讨论”。对话可辨Ivy、Vivian及Sampson，未对零散误转名另建身份，闲聊与对他人的情绪评价不作项目事实。
- [回复：销售预测项目－开关店调研会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-a1b276dd6d148191b2bc37a3db292d20_15583dc88e508191963b6ed2390f4d47&account_id=personal)：赵秋红于11月16日**22:16:12（北京时间／香港时间）**发出，邮件Header与MAPI提交时间一致；邮件所列17:30—18:30为会议安排，与转写录音时间分别记录。中文《CTF 财务需求调研 2026-11-16.docx》与英文正文同属供应商会后整理，另一个附件是签名图片；请求审阅纠错，**没有业务签收或批准回执**，两种语言不算两次独立确认。

另附[录音61](https://chatgpt.com/library?file_id=libfile_fde3_f-a4db19f8afdc81918f338cc4e198507a_15583dc88e508191963b6ed2390f4d47&account_id=personal)（41分22秒）及[录音62](https://chatgpt.com/library?file_id=libfile_fde3_f-a358cffdcd1c819187f161e560371182_15583dc88e508191963b6ed2390f4d47&account_id=personal)（50分53秒），本轮只核音频时长，**未独立听核或仅凭上传顺序认定音轨对应关系**。下文时间戳均指相应转写。门店BP在原转写被称Laura／琴姐等，供应商记Norah，暂按业务角色记录，不据别名将其与此前拟约的徐晴直接等同；中英文供应商参会名单亦有不同，不能视为已核实际出席名册。

本次门店BP专题已有举行证据，更新11月13日“拟安排访谈”状态；新品专题、样表交付、iStore／工程系统对接及三供应商签认未因此自动完成。保留同日CAPEX UAT、7+5底稿、准确率／二期候选和中午三供应商筹备的全部已核事实，晚间新增指导按时间顺序补充。

### 门店访谈：新店、关店与业务测算的真实分工

| 主题／时间 | 新澄清及复用边界 |
|---|---|
| 新店参照，00:00—05:17 | 本场BP先按门店形象建立月均销售基准，再找同城市同形象；同城无样本时看相同城市级别，结合面积及商场集团／商业项目进一步匹配。主流月均150万、武汉／50平方米等为示例，不作固定参数。比11月12日更清楚地说明该BP人工判断顺序，**仍不是AI相似度权重、唯一降维算法或最小样本数已定**。 |
| BD已批／待申请，02:30—04:36 | 每月月初向BD收门店计划，展示表A:R为业务资料；已审批门店已有逐月销售测算，Finance BP团队在上会前参与测算／合理性审核，不能写成全由BD独立预测、Finance只事后照抄。未审批门店由财务参考可比店估计。采用获批测算是现行人工输入，不是AI独立预测必须等于BD目标。 |
| 覆盖期，05:59—06:21 | 本套滚测每次做到集团财年末3月31日，非自然年末。与既有“BD个案按12个月测算”是不同对象；本场没有重述或撤销11月11日BD口径，也不缩短AI SF既有18个月能力要求。 |
| 关店异常，07:39—08:35 | 个别批发加盟店关前系统销售突增，可能涉及买断货品销号、内部促销等，业务也不确定全部是否真实终端售出；难以预估，当前一般关店预测不纳入。不能当公开政策允许清仓、固定关前冲量，或认定该批记录全部虚假；历史数据须另核。 |
| 关店缺口与周边承接，18:18—19:29 | BP测关店缺口时不加周边吸收；若已有Anita团队目标，参考目标与实际完成差额，部分暂停营业店参考上年同期销售测算停业缺口。BP认为总部在周边店同店增长／目标中可能考虑承接，**本会未确认比例或已实现两边勾稽**。须区分单店损失、其他店承接与集团净损失，防重复扣减或重复补回。 |
| 计划及差异跟踪，33:07—34:17 | 本套计划／测算工作从FY26开始，不能等同企业更早门店历史不存在；有预算与实际／滚测对比、分析不开店及延期等原因。未提供经验证的逐店销售预测误差率，不能由计划数量达成分析推定模型准确率已达标。 |

### 门店身份：原行号不等于跨性质永久标识

09:17—16:09、39:59—40:49补清此前开放的主数据问题：

| 业务对象 | 本场说明 | 仍须核实 |
|---|---|---|
| 转营 | 实体店持续经营，经营性质／经营者改变，不作真实关店损失或新店重新爬坡；当前RSV测算通常不另加转营影响。直营、寄售、批发的REV归属及确认时点仍不同。 | 不把“当前不加调整”扩为任何转营永远零经营影响；须保留期间内性质变化及新旧店号关联。 |
| 传承合并 | 过去传承形象与相邻时尚店可能有两个行号，后把两个行号合为一个，两个经营形象／实体销售未必消失。为阶段性历史整合，BP称能合并的基本已合并。 | 此前“传承合并含义未明”推进为业务已解释；具体哪些店、合并日期、合并前后历史合计／去重仍未取数核验，不扩大为所有传承店都合并完成。 |
| 分店号／原行号 | 展示“1928”表A列为分店号，C列“原行号”指**同一经营性质下最早的行号**；跨直营／加盟等性质变更时，两者都可能变。 | 供应商写“源行号／source row ID”，应回源字段核别名；不能用原行号直接贯穿所有跨性质历史，也不等同尚未解释的根行号。 |
| 同性质换号 | 14:50举直营甲方变动等同性质转换：当前行号可变，原行号不变；40:17也说明加盟经营者／公司变化仍属持续经营。 | 不能仅凭换号生成新店；具体变更条件、编码规则及有效期须核通告及源表。 |
| 翻新／形象变化 | 单纯装修、形象调整不因该动作直接改变行号；经营性质及其他换号原因另算。 | 不根据“行号未变”推断门店经营条件从未改变。 |

15:16已口头说明Xin Hong安排了iStore负责人沟通，要重点核**根行号、原行号、分店号**及完整门店主数据规则；本次没有解释根行号的确定定义或拿到已验证映射。BP表示自己取数自ICS，认为与iStore底数相同，**“应为同一底数”不是接口血缘或数据一致性验收**。后续应取得门店规则通告、跨性质迁移及多号合并历史，而非只按当前主数据重连历史。

### 翻新影响：施工损失、临时柜补回与复业增量分开

20:15—32:20、45:06—47:01明确，现有翻新门店明细之外另有一张销售影响测算表，并向Anita团队提供影响总额。现行人工结构为：**扣施工影响、加临时柜预计销售、再算完工后剩余期间的增长**，不能简单把整个翻新期销售设为零。

- **复业增量**：参考地区填报的翻新前后月均、BD上会测算及业务向管理层承诺的增长，再按完工后月份估当年影响。5%、35%等增长率只是不同示例，未统一全国参数；这是计划／承诺，不是已实现的因果提升，也未固定永远“一年只算一次”。
- **施工损失**：目前按形象的平均工期及翻新前月均作粗估；计划常给完工月，BP据平均工期倒推开工，工期会随施工优化变化。30天／一个月是例子，**不能写成所有计划已有准确开始／结束日，或所有翻新都停业30天**。
- **改进建议**：27:14—27:34提出用装修月份的上年同期销售，必要时叠加同店增长，可能更贴近季节性；当前仍是候选改法，非已替换人工基线的统一公式。临时柜、部分月及特殊营业日仍需样表与源数据支持。
- **统计范围**：原位、移位、扩位翻新均有；日常少量工程小整改未纳入这套大规模翻新统计。几万／几十万／上百万为解释，不形成统一金额阈值；财务用语“大小翻新”与该BP统计范围须映射，不能把清单外所有施工都认定无销售影响。
- **临时柜**：前线口头给预计保留销售比例，50%／70%只是示例，尚未验证全国经验系数。**不另建临时店号，原店在ICS／iStore状态仍可能与正常营业相同**，销售补回原店。业务状态已获说明，但完整临时柜标记／清单／时间及历史实际仍待核，不能再仅靠停业状态识别全部临时柜，也不能据此断言任何系统绝无补充标签。

历史与未来要分来源：BP尚未整理过去三年的完整翻新起止，但工程有台账线索；11月18日已补收FY27 6+6测算样表，现场展示版及工程历史仍待核。本会口头说已约**11月18日（周三）工程／系统团队**，戴婷需列清缺字段，与Xin Hong核系统是否留存及能否取数。当前分析表人工制作，BP不了解所有上游系统，不能据此判企业完全没有工程系统。

35:25—36:38任波进一步说明管理层要求存量店三年内完成翻新，BD已有**未来三年、至FY30**的店单、时点及目标形象，远期销售等字段未必像近年计划完整。供应商把“未来三年”追问为“历史与计划都有”时被纠正；**未来BD计划与过去工程历史不能互相替代**。这更新11月13日仅有“三年”口述线索的状态，但本会未附原计划，不能宣布每店日期已冻结、计划已交付或实际已按时翻新。

### 两类门店分级及CTF Select必须保留

34:30—39:10：装修年限目前用于翻新排序参考，BP不直接用它调整RSV；这是人工现状，不是禁止AI研究其作用。财务销售分级本表基于**FY26月均销售**作分析维度，不是已核完整等级阈值。任波强调COO侧另有A／B／C／D分级，影响可配货范围，要求Xin Hong将其与财务销售分级拉通；系统可能在iStore或ICS，实际字段／历史未核。**不能把两套等级直接等同或合成一个字段，也不能因BP仅用于统计而删除销售分级**。配货等级影响实际可售商品，不自动改变11月13日首轮无库存封顶需求预测的流程边界。

41:32—44:12：**CTF Select要补入门店预测场景**，会上说明面向四、五线下沉市场；正式属于品牌还是门店形象仍有口头犹疑，先作为需维护的业务形象／类型核主数据。展示的6+6旧表没有，BP自报**7+5已纳入**，中间口误提9+3后纠正；尚未收到本场更新开店表，不以自报代替取数验证。REV／GP及费用投入可能与CTF原有形象不同，具体规则另核；当前门店表只测RSV，未承诺本期新增独立费用模型或二期扩范围。新形象更新也需与1928／主数据及当前计划版本一致。

47:18—50:11明确要求供应商技术／IT团队提出门店计划信息衔接方案：BD、门店BP、总部财务多环节Excel传递会造成时效、版本及一致性问题，不能只是再增加一处手工上传。供应商应给技术方案及所需CTF支持，CTF再协调内部资源；未确定具体平台、流程引擎或预算。该要求延续Ivy数字化输入方向，不能把“先收Excel样表”升格为批准长期运行方式。

### 供应商门店纪要交叉复核

| 纪要内容 | 吸收或修正意见 |
|---|---|
| 已批／待批新店、传承合并、原行号及翻新三段影响 | 大体承接原话；补入Finance在BD上会前参与、原行号不跨经营性质、临时柜状态与正常营业相同、FY26历史覆盖及工程／BD两个来源等关键限制。 |
| “关店按预计日、月中只计营业天数” | 可见转写未复现完整讲解，先记为供应商书面整理，结合既有日期讨论核规则；录音文档开始时间晚于会邀、开头已在讨论中，不能仅因未复现断言没有依据，也不能标成本场已逐项确认的日均分摊公式。原话重点为目标／实际差额、暂停店同期销售及异常关前销售；最后营业日是否含当日、日权重仍待细化。 |
| “装修年限不是RSV直接因子” | 应限定为BP当前人工滚测未直接使用；不能据此从AI Driver、主数据或管理层分析中永久删除。 |
| CTF Select覆盖市场 | 中文为四、五线，英文扩大为third-, fourth-tier and below；原话支持四、五线／下沉市场，**英文增加三线未经本场确认**。不由这句制定完整地域准入规则。 |
| 门店参照“mono”及行号术语 | 原转写写MALL，供应商写mono；须核展示样表及形象字典，不凭误转创建新形象代码，本轮未听核该词。“源行号”应与源表“原行号”核同义，“legacy-store”须保留原业务名“传承合并”，不泛化为所有老店整合。 |
| 行动表 | 四项跟进可作供应商承接：门店计划／测算表、主数据规则、工程台账、计划传递方式。但缺明确交付日期及验收回执，不等于已拿齐数据或关闭事项；本轮未附晚间管理讨论的vendor确认。 |

### 晚间Ivy要求：Finance Tech主动管理议题、计划与对外信息

02:00—18:36、27:21—31:52的核心是**Finance作为业务方应主动推动项目，而非仅参会和批注纪要**。Ivy表示从碎片化计划、会邀及纪要中难以判断当前进度、待决事项和何时需要她参与，要求：

1. **一套统一进度表**：列清原计划、已覆盖／未覆盖的topic、交付及审核状态、当前所处里程碑、未来几周事项与风险。不能同时流传多套未经解释的timeline，也不能把Sampson口头“看起来on track”写成已核无偏差。
2. **Finance先安排业务议题及关键人**：Sampson与赵秋红、Xin Hong提前过议程，明确哪场需Ivy、为何需要她、是否可参加，必要时另找有经验的人承接。ICC继续负责技术／数据和共同PM职责；**不把“take control”误读为取消9月29日Co-Lead或排除ICC**。
3. **小组先对齐、再向广泛参与者发摘要**：未审过的日历／计划不直接群发给Ivy等；详细讨论和中间稿先在核心组消化，对管理层提供可读的摘要及待决点。并非禁止供应商沟通或要求每份技术文档都由Ivy逐字批准。
4. **把问题变成可决策选项**：出现反复讨论、方案分歧或无法收敛时，向Ivy说明问题、Option A／B、优缺点、影响及待决定项，而非仅转发长纪要。利用经验支持判断，但不要提前把需求探索误报成已完成方案设计。
5. **审视数据准备而非笼统归责**：13:36—15:17要求判断vendor所要数据是否合理；合理需求拿不到时应说明CTF的数据清理、缺口和支持计划，不因字段多就认定供应商要求不当。仍需逐项核历史字段、来源、质量及替代方案，未宣布所有需求合理／全量数据已齐。

31:03提议每周初与赵秋红过议题，周一9:00／9:30／10:00只是备选时间；没有设定正式重复会。**38:58—39:53最终收敛为Sampson每周审议题及timeline，供应商仍可发会邀**。Sampson先说今后自己发全部需求会，Vivian追问后已调整，不能把那句中途设想记成“所有会邀必须Sampson发”。中午已记下周What-if／Version Control需Ivy参加的安排继续执行，确切日期待协调。

### 11月17日汇报、首里程碑与日期管理

- **管理层预读**：晚间Ivy要求在11月17日汇报前知道内容与进度，不能与Karen等同时首次看到；对外应讲当前里程碑、完成／待审核状态、财务判断、近期议题、数据准备、准确率讨论及三供应商下一步。准确率仍无正式结论，汇报可以列下一步讨论，不能把上午候选维度及阈值视作批准。
- **一页近三个月计划**：34:26—36:38 Vivian建议做简洁一页，说明原计划与当前位置、已做事项及下一步；向Anita核是否已覆盖其需求，再判断是否on track。Sampson展示供应商中文草稿，已按八topic重写但仍有问题；不能把“有草稿”记为完整deck已审定。中午要求正式汇报英文、Vivian讲三系统、Xin Hong其余部分的分工未被本段撤销。
- **首里程碑签收／付款待核**：05:43—06:33、15:40 Ivy要求查首里程碑是否已签、Finance有否参与；完成且符合条件时应及时签收，避免耽误vendor付款。**32:38 Vivian转述Xin Hong：invoice已收到，里程碑所含项目计划仍在修改；Vivian据此理解／判断当前应尚未确认**，并已告知须Finance与ICC共同sign-off。是口头状态，未核合同、发票或签收回执，不记为已付／逾期／已批准付款，也不是本会批准跳过材料审核。
- **1月15日不是获批里程碑**：37:14—38:38 Sampson指出供应商擅写“1月15日蓝图确认”未讨论／签收，应去掉硬日期；Vivian只接受预计2027年1月的暂定表达，仍看八周调研进展。须回现行批准基线核差异，**不把该口头预计自动覆盖原Kickoff v2.5里程碑或标已批准延期**。
- **完整资料仍待流转**：40:00以后Vivian希望当晚取得其余汇报资料／页面预审；Sampson自己的页面自报已准备，Vivian表示已看过，新增该页内部准备及看过的口头证据。未见完整deck完成预审、正式交付或管理层汇报完成证据，不替ICC／vendor宣告完成。晚间对另位汇报受众写Patrick，中午转写为Patricia，正式姓名应核会邀，不擅自合并成同一个人。

### Top-down／Bottom-up：区分AI基线、人工目标与分配

18:56—27:08是对11月13日灵活编制需求的进一步管理解释，**没有批准两套独立系统／模型，也没有撤销门店预测**。Ivy强调Trendline本身仍是AI基线；Top-down／Bottom-up更多关系到人如何提交、调整、汇总目标。她以Store×Week×Product描述预期基础，具体Product层级须与SOW／三系统颗粒度对齐，不能扩大为已批准SKU级预测。

| 情形 | 讨论中的处理逻辑 | 当前状态 |
|---|---|---|
| 人工在完整底层粒度调整 | AI先给基线，业务可调整门店明细，完成后向上汇总；对已完整确定的同一层级无需再做一次门店总数分配。 | 是逻辑说明，不代表CTF已要求每家店逐周逐货类人工录入；Ivy同时质疑大量门店逐月维护的实际可行性。 |
| 门店只给年度／月度RSV总目标 | 仍可能需分配到周及商品结构，再供下游配货；Ivy要求明确业务到底填年度还是月度、只填RSV还是更细内容。 | 需与Anita／vendor讨论输入粒度、绝对目标与调整额、如何补未填维度；系统入口及算法未定。 |
| 高层级目标调整后向下分配 | 保留现有基线与分配能力，评估怎样容纳门店自下而上目标，而非因编制方法变动另建第二套完整方案。 | 不是强行锁定所有场景都先Region×Month调整再重新分店；11月13日链路是需支持场景，三方流程需覆盖新讨论条件。 |

100基线调到150、F／R各50变75／75或由AI判断增量结构，仅为候选算例；**等比例放大与重新推断货类mix未选定**。Middle-out也是讨论选项，未新增正式范围。Ivy关于“完全人工Bottom-up可能用不到AI”的话是对使用价值／流程的质疑，不记为取消AI、删除PT调整或取消接口；关于某位管理层意图及全行业做法的个人判断不作项目事实。最终应把现有方案如何满足不同人工调整方法、减少重复录入与分配的选项整理给Ivy评审。

### 本轮后续事项及保留状态

| 事项 | 责任／下一步 | 状态边界 |
|---|---|---|
| 门店最新输入 | BD／门店BP提供7+5含CTF Select的门店计划、翻新销售影响测算及相关规则；项目组核与已有6+6差异。 | 已提出／口头承接，未取得本场更新表。 |
| 主数据及工程资料 | Xin Hong协调iStore／数据Owner；戴婷列缺字段，11月18日工程系统专题核历史翻新起止、计划工期、临时柜及数据接口。 | 对接已口头提及安排，实际举行／材料取得待证据；根行号及全量映射未确认。 |
| 两类门店等级 | Xin Hong与相关COO／商品及Finance Owner核销售分级、ABCD配货级别、历史有效期及对应关系。 | 未指定一套替代另一套，也未核系统现成字段。 |
| Excel链路改进 | 意臣技术／IT团队给更新、版本衔接和系统取数方案，说明CTF需提供的支持；Finance、BD及ICC共同评审。 | 非长期Excel上传方案已获批，也未指定新平台。 |
| 每周议题／计划审核 | Sampson与赵秋红及Xin Hong提前对齐统一timeline、Ivy参与专题及对外摘要；Vivian支持协调。 | 已明确工作要求，具体周初会邀时间未定；供应商可执行发邀。 |
| 首里程碑／11月17日预审 | Sampson／Vivian与Xin Hong核签收材料及Finance＋ICC共同确认，取得完整汇报页，去掉未经同意的1月15日硬日期。 | 未新增签收、付款或管理层汇报完成事实。 |
| 调整方式可选方案 | 与Anita／vendor核Top-down、Bottom-up的输入层级及剩余分配需求，以选项／利弊向Ivy汇报。 | 未冻结架构；SF002三供应商会及流程／字典签认前置不变。 |

晚间01:10 Sampson自报已发CAPEX UAT纪要及Next steps，仅新增其已发送的口头说明，不代替邮箱核验或CAPEX整体UAT签收。未修改原转写、邮件、需求Tracker、规则Word、UAT脚本或自动任务，未对外发送消息；本轮更新共享记忆及相关当前摘要。

前版记录：版本：v66 · 2026-11-16。修订：吸收11月16日CAPEX UAT原始转写，记录基础操作实测、门店拆分简化、IT OPEX及付款自动化待确认、市场权限和补测留证；保留CAPEX19项未结要求、同期7+5F底稿、AI SF及其他项目全部更新，未修改源件或UAT脚本。

## Planning Tool CAPEX UAT：实测反馈、简化方向与补测事项（2026年11月16日）

### 来源与确认程度

来源：[智能纪要：CAPEX系统UAT测试讨论 2026年11月16日.docx](https://chatgpt.com/library?file_id=libfile_fde3_f-ee5a132601848191a474483fa6e2441d_15583dc88e508191963b6ed2390f4d47&account_id=personal)。文档记会议15:40—17:23（北京时间），逐段转写00:01—01:42:00；本轮完整阅读转写并与既有CAPEX 19项需求及11月13日六本脚本核对，未实际操作系统、取得更新后的执行表或独立听核录音。文档无嵌图，虽题名“智能纪要”，正文主要为匿名说话人转写。Dennis及Vivian在直接称呼、回应和交接中可辨；测试人名字有金科／金克、金若／心若等变体，除既有名单已核Tang Jin Ke外，不据发音新增正式姓名或替所有匿名发言指定身份。伍琦按既有姓名记录校准武奇／武琪。

**主要结论：基础导入及部分操作已在会上演练并获口头反馈，但CAPEX整体UAT尚未完成。门店工程复杂拆分先简化为线下拆好上传；IT固定规则的自动化另行确认，不能概括为全部CAPEX取消计算或整体移至Phase 2。** 会中“大部分应该可以Pass／Fail就是上不去”是现场口述，不能替代逐项预期、结果留证及现行Critical＝0、High＝0、每模块Low≤3的验收门槛。

### 实测进展与设计方向

| 主题／转写时间 | 本次事实或方向 | 限制与后续 |
|---|---|---|
| 上传、修改、覆盖及追溯，00:01—24:06、38:15—38:58、01:02:40—01:12:21 | Office中文界面与英文Code／Name表头不匹配，经调整后导入；门店演示重复追加由3条变6条，再选“替换所有可编辑行”恢复3条。用户操作修改保存、筛选、下载及Audit Trail查询；另一测试人表示三个表均已导入并可见数据。 | 是具体样本的操作证据，不能推为每个模板、市场、字段或完整E2E已通过。IT会末仍出现两批共6条，会后由测试人选覆盖重传复测。下载再上传需选正确版本／范围并核对，覆盖不是只改差异行，其他市场／模板隔离未由该演示证明。 |
| 门店工程Assumption简化，26:15—38:58 | 原设计按门店形象／面积及rate算总额、再拆分；填写Override时以人工值优先。业务有约10种拆分场景，地区／门店规则不统一。Vivian同意一期先用业务线下已拆好金额上传，Dennis调整复杂拆分Assumption；汇总仍保留。 | 这是对当前使用方式的口头设计方向，尚无修改完成／复测证据。标准化后再与伍琦讨论Phase 2拆分；不等于全部基础计算、折旧、现金流自动化取消或二期预算已批准。 |
| IT OPEX期间分摊，01:34:35—01:36:04 | 业务指出IT的P&L／DP逻辑不同，IT OPEX需在相关期间摊销；Dennis说明当前沿用go-live当月集中确认的逻辑，需要补写相应计算。 | 登记Issue Log，由业务补计算规则／例子，Dennis确认并调整；具体起止月、分摊方式及与DP关系待核。不能把此问题写成“所有IT CAPEX折旧未实现”，也不能据一句平均摊销把全部规则定为等额。 |
| IT付款自动化，01:36:08—01:38:50 | Dennis初拟简化付款比例／时间设置；业务希望IT保留相对固定的付款期间与比例自动化，避免Excel另算后上传。Dennis接受继续评估保留，先盘点现有能力，再在群里与使用者确认。 | 原话举下单后2／4／6个月及20%／40%／20%／20%，时间节点与四档比例未逐一对应，不形成批准的完整付款表；不能覆盖10月29日所记Start Date＋2／3／4／5个月旧限制。自动／手动范围、时点基准与覆盖方式仍待确认。 |
| Summary／版本对比与Monthly phasing，47:00—56:08、01:06:29—01:07:53、01:12:21及01:29:09—01:29:47 | 报表／对比受Assumption调整影响，Dennis需梳理后通知复测。Monthly phasing前段说划掉原逻辑，后段明确需重新设计、与版本比较一起再测；未就绪项先留空。 | 以会末“待调整／补测”为当前状态，不能记永久取消、已通过或全部推到Phase 2。逐步下钻差异是说明，尚未证明同店同性质多项目逐条跨版本匹配已解决。 |
| 权限，01:15:06—01:27:24 | 讨论后选择先按CN／HKMO市场分权限，不再按四个CAPEX表细拆；查看和编辑区分。同一人可兼具两市场权限，Dennis提出先给相关现有测试人两组权限，以后按分工收窄。 | 是配置方向，非已实施或按创建人独占记录。国际提交归属、最终用户／license／读写矩阵仍待确认；不能将整版锁测试当成“HKMO锁、CN可写”的市场隔离验证。 |
| FX与版本管理，58:02—01:04:02、01:13:11—01:14:07、01:39:57—01:40:44 | 管理员复制6+6 CAPEX测试版、修改该版FX并演示全版锁定；界面锁后变灰不可编辑。FX按版本，原币输入不因换算而改，集团以HKD汇总。Vivian明确Forecast FX由Corporate Planning／Ivy团队统一提供。新建版本由Dennis／Fiona等管理员处理，终端用户不自行创建。 | 当场FX先改错财政年后纠正，用户亦需切到正确版本；未见完整前后金额核对或上传锁定失败记录，不能把演示称为所有FX／锁定场景已通过。主数据共享与版本业务数锁定分开。 |
| 负数及性能，09:53—12:17、56:08—57:57 | 页面输入负数触发红色校验且不能保存；零可接受。会上下载了小样本。网络一度卡顿，转用手机热点尝试。 | 测试时因资料不齐暂关其他校验，不等于正式取消规则。网页负数拦截不证明批量导入负数也被阻断；三条样本不够测上传／下载性能。未给出性能结果或经核的网络根因，不认定正式环境已达标。 |

### 主数据、映射及项目治理

1. **代码及正式映射**：39:06—45:48、01:30:26—01:33:55强调代码栏不能留空；未知代码可在导入时以名称帮助找到已有成员并映射，PSC可按其已有Level处理，不要求硬分东南西北。正式Department名单仍缺，会上临时映射近似部门／拟加PSC只为走通测试，不能成为生产主数据规则。与旧CAPEX-01“除Level外可空、Uncategorized”预期存在差异，需按字段确认，不扩大成全模板所有维度必填或任意名称可自动建成员。
2. **映射共享范围**：同一导入destination保存一套映射、所有用户共用；同一源值在同一destination按一对一映射，更新后按最新设置复用；Office与PSC因不同目的表可各有映射。需统一正式费用类型／部门口径，不能把每人自行映射理解为互相隔离，也不把导入映射等同后台主数据维护。
3. **新店占位**：没有正式店码时，讨论共用Dummy、逐店临时代码或文本描述等选项，未决定最终方案。共用Dummy会损失逐店下钻；维度主数据不按版本隔离，管理员改名／编码可能反映到历史版本的显示，而锁定预算金额仍不可改。历史店码留痕、占位转正式及代码更改方式尚须确认；不等于新增权限已授权。
4. **合法多条与误重复分开**：同店同性质不同开始时间可存在多条业务记录；当前未设唯一性拦截。追加两次产生重复与合法多项目不是同一事，旧Ivy对同名同编码误重复的控制要求尚未解决，不能据当前可重复宣告业务接受。项目名称、门店项目标识、A／R单金额及跨版本匹配仍待梳理。
5. **先完成当前设计测试**：51:20—54:00 Vivian要求先按现有脚本验证系统行为，新增／删减字段及设计问题另议，拟下周与伍琦再看；这是后续讨论安排，未给确定日期，不等于所有业务设计问题均获准延后上线。

### Next steps及责任

| 下一步 | 责任依据 | 时间／完成依据 |
|---|---|---|
| 补齐UAT执行记录：测试人、Pass／Fail、反馈；Issue Log关联脚本及提出人。未测／未就绪项留空并标色。 | 两位业务测试人填写；Dennis补问题说明、修改状态并标识未测项。反馈可写中文，保留英文脚本页面；不要求业务把反馈翻译英文。 | 会后继续；实际脚本留证尚未收到。 |
| 简化门店复杂拆分，调整Summary／版本比较和Monthly phasing；按最终设计修订脚本并通知复测。 | Dennis调整；CAPEX业务用户复测，具体完成日期未承诺。 | 设计／配置完成后群内通知；必要时再约测试会议。 |
| 提供IT OPEX期间分摊规则及样例，确认DP差异；补逻辑后核对P&L／月份结果。 | IT业务测试方说明，Dennis承接Issue Log与配置跟进。 | 后续确认及复测；本轮不关闭该问题。 |
| 盘点并确认IT保留的付款自动化、比例、期间及手工覆盖范围。 | Dennis与IT业务用户；按群内沟通先确认，必要时另约。 | 未承诺本周完成，四档比例与月份仍需逐项对应。 |
| 落实CN／HKMO查看／编辑权限，明确双市场用户及国际提交分工，并验证授权边界。 | 业务侧确认分工，Dennis配置。 | 配置后测试；整版锁与市场权限分别验，不据本次锁版关闭CAPEX-18。 |
| 梳理A／R单、项目名称、新店占位码／正式码及部门／费用类型映射。 | Dennis、业务团队；Vivian提出后续与伍琦讨论字段。正式部门名单责任需按现有收集链确认，不新增指派给Sampson。 | 字段讨论拟下周，具体时间未定；正式映射应在业务核对后替换测试临时映射。 |
| IT数据重新覆盖上传并核条数；安排足量数据的上传／下载测试。 | IT测试人承诺会后重传；性能补测的具体负责人及时间待落实。 | 覆盖重传是明确待办；足量性能是会上指出的未验证内容，尚未形成排期。 |

### 与既有状态的衔接

CAPEX 19项清单继续作为需求追溯基线，本次转写无更新后的脚本实物，不能将口述尾号7／T1等直接强配CAPEX-07／其他旧编号。本轮为11月16日实际测试及设计反馈，不抹去11月10日议程／11月12日邮件“昨日”的历史日期差异；也不把11月13日六本非CAPEX脚本的空白结果改成已填写。

新增了部分具体操作证据，但跨财年结转、Actualization、错误币种识别、分月超总额、按市场锁定、误重复控制、报表比较及足量性能等原未结项不因“只剩两条没测”的口述全部关闭。继续按真实场景、预期、实际结果及复测记录判断，未新增整体UAT签收或上线批准。

本轮更新共享记忆并提供简要会议结论／下一步；原Word、UAT脚本、Issue Log、需求表、日历及自动任务未改，未对外发消息。

## FY27集团7+5F底稿：版本、P&L结构与ASP价带（2026年11月16日吸收）

来源：[FY27 Group Rolling Forecast 7+5F v9 breaklink to sampson.xlsb](https://chatgpt.com/library?file_id=libfile_fde3_f-fa96792ff4b88191b89aa344ead38dde_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本轮扫描全部45张表的保存值、标签、公式记录和错误缓存，核对隐藏表、批注及代表性原始公式；**没有重算整本、更新外部数据、修改原文件或完成逐格财务审计**。文件元数据最后修改者为Yetta，时间2026年11月13日16:34:57（北京时间）；仅为保存信息，不证明业务批准时间。文件名中的v9／breaklink／to sampson不等于正式签收版或完整全年预测。

### 版本、期间与比较结构

`Helper!E2:E5`依次为当前版FY27 7+5 Forecast、前版FY27 6+6 Forecast、上年FY26 Actual、本年FY27 Budget。`F2`实际化月为2026年10月；`A8:F19`将FY27对应2026年4月—2027年3月，7+5F对应10月实际化、11月报告。该实物支持“7+5参照6+6”的现行滚测背景，不把前版直接等同AI Baseline。

以`Total`为例，每个版本块含12个月，以及FY、Q1—Q4、1H／2H、YTD、MTD：

| 列区 | 本底稿标签 |
|---|---|
| H:AB | FY27 7+5 Forecast；H:N为4—10月，O:S为11月—次年3月；T为FY、AA为YTD、AB为MTD。 |
| AD:AX | FY27 6+6 Forecast。 |
| AZ:BT | FY26 Actual，日期为2025年4月—2026年3月。 |
| BV:CP | FY27 Budget。 |
| 后续比较块 | 分别比较当前版与PY、Budget及Last Forecast，金额差异和百分比差异分开。标签存在不代表比较数据已填齐。 |

**当前保存内容不能直接当完整7+5全年预测。** `Total!O:S`的RSV（25行）、Revenue（95）、COGS（117）、SG&A（161）、Profit for the period（233）均为零，相关FY列T等于YTD列AA；前版6+6和Budget相同主要行也为零。各市场总表抽查有同样现象，但门店数未来月仍有值，不能概括为所有未来单元格均为空／零。应向提供者核实该副本是否特意仅保留实际数及所需范围；不能将这些零视为获批零预测、据FY标题当完整全年结果，或直接输出预算／前版达标率。

### 45张工作表的用途及汇总边界

| 分组 | 工作表及数量 |
|---|---|
| 控制与辅助（3） | Helper、checking、FX。 |
| 集团／业务类别视图（12） | Total、Retail、Retail Backoffice、Ecomm、Wholesale、Watch、SCM、Mkt Backoffice、Group Backoffice、Mkt Elim、Consol Elim、Consol。 |
| CN（8） | Total、Retail、Retail Backoffice、Ecomm、Backoffice、Watch、Wholesale、Elim，各带(CN)。 |
| HKM（7） | Total、Retail、Retail Backoffice、Ecomm、Backoffice、Wholesale、Elim，各带(HKM)。 |
| ID（6） | Total、Retail、Retail Backoffice、Ecomm、Wholesale、Elim，各带(ID)。 |
| HOF（5） | Total、Retail、Retail Backoffice、Backoffice、Wholesale，各带(HOF)。 |
| SCM（3） | Total (SCM)、SCM（汇总）、SCM Elim (CN+HKM)。 |
| 科目映射（1） | HK Mapping，唯一隐藏表；包含SGNA Level 1／2／3及lv等映射列。 |

这些是底稿的市场、品牌、业务类别和抵销视图，不能照抄为已批准的Adaptive Level树或把所有Total互相加总。本文件未见独立BS、CF或Inventory模块，不能作为这些模块数据齐套证明。

代表性公式已核：`Total!H40/H110`汇总Retail、Retail Backoffice、Ecomm、Wholesale、Watch、SCM、Mkt Backoffice、Group Backoffice、Mkt Elim、Consol Elim的对应格。`Retail!H40/H110`将Retail (CN)对应格除以按汇率视角与版本查得的CN FX，再加HKM、ID、HOF对应格；抽样XLOOKUP对未匹配键返回1，取得数值不等于汇率匹配成功。`Consol!H40/H110`在本副本为常数，不能推成“Total＝Consol＋CN”或把Consol再加一次；代表公式也不证明每个指标、历史区块和抵销均已全量核对。

FX表同时有Constant rate及Current rate，并按四个版本分行；当前7+5的10月值为0.8515，11月至次年3月为0.8516，前版6+6 Current rate的10月至次年3月为0.88。此为本底稿的版本假设，不改写FY28已批准预算指引。汇总FX存在错误缓存，不能将其FY／季度格视为已核有效汇率；其他市场／品牌的币种基础及价带判定币种仍需逐项确认。

### P&L、单位、正负号及映射参考

主要行布局可供后续对数定位：Store counts／Opening／Closing／Change（8—23），RSV（25）、Qty（45）、ASP（65）、SSSG／Qty／ASP增长（85／88／91），Revenue（95）、COGS（117）、NGP excluding gold price impact（139）、SG&A（161）、Other income（204）、NOP（213）、NOP minus interest expenses（214）、Gold Price Impact（216）、RGP（218）、Reported OP（220）、PBT（231）、Taxation（232）、Profit for the period（233）。

- `E1`明确本工作簿输入符号：COGS及SG&A费用用正数，Gold Price Impact、Other Expense及Tax用负数。仅适用于该模板，不自动推广为所有源系统符号。
- `Total!E7`写Million，但全表混合单位：金额、数量、门店数、比率及ASP须分别处理。已核`H65=IFERROR(H25/H45*1000000,"0")`，说明RSV百万展示转单位金额后除件数；不能整表统一乘百万，也不能直接以展示缩放值上传PT。公式返回文本“0”与数字零须区分。
- 代表公式：NOP＝NGP−SG&A＋Other income；RGP＝NGP＋Gold Price Impact；Reported OP＝NOP＋Gold Price Impact；Profit＝PBT＋Tax。`H214=H213+H229`体现Finance cost的原符号，不能另扣一次。NGP、RGP、NOP、Reported OP和最终利润继续分开。
- 门店数按期末口径取值，开关店流量与销售金额按适用期间汇总，ASP按对应金额／数量重算；不得累加月末门店数或平均月ASP。SSSG结果行存在，不代表已提供PT所需Current／Base的RSV与Qty或同店池明细。
- SG&A保留CN／HKM／INT-HOF-Group Backoffice／Consol等本地分类参考，隐藏HK Mapping的A4:D115提供香港科目层级。现有映射不等于SAP COA完整性、PT新模板映射正确或已签收；一对多／重分类仍须回业务确认。

### ASP 100K：新增底稿实物，不等于规则及数据已闭环

`Total`、`Total (CN)`、`Total (HKM)`、`Total (ID)`四张汇总表设有明确区块：E560为**Product with ASP >100k**，E711为**Product with ASP <100k**。高价带分别列RSV 561、Qty 581、ASP 601、Revenue 621、COGS 643、NGP 665、NGPM 687；低价带对应712、732、752、772、794、816、838行，并保留货类明细。本轮未比较该工作簿前版，不认定这些区块是v9才新增。

这是当前已收到的ASP分段模板／数据实物，补充此前仅有要求和待设计的证据状态；仍不是挂牌价分段，不自动等于AI SF高珠Listing Price分类。HOF、SCM和各BU没有同样两个完整分区，不能据四表推广覆盖范围。两个严格不等号未解决恰好100K的归属，币种、跨币种阈值、分组依据和填写完整性仍待确认，不能关闭SF001或PT相关需求。

需保留的数据现状：CN高价带`H643:N643`的COGS为零、同期Revenue有值，导致NGP等于Revenue；HKM高价带`H581:N581`月度Qty出现小数。未经来源／计算说明及复核，不能将其当真实零成本、100%毛利率或逐月交易原始件数。未来月份和比较版本未齐的限制同样适用于这些区块。

### 分类、批注与原文件质量提示

- Helper的F类简表写F & IF，而P&L `E39:E42`为F＋IF＋TF并单列三者；不能据Helper直接覆盖实际行层级。`Helper!K8`的A类英文为Diamond set in K gold，L8／M8却为“鉑金／铂金镶钻”，P&L亦沿用该中文，保留差异供字典核对，不自行修订正式分类。
- 批注记录本底稿范围：CN Watch E-com计入Ecomm而非Watch；HKM Ecomm的批注称不含E-com Watch；HOF Total的RSV批注为TW／HK，Revenue批注为all markets；HOF Wholesale批注将North America电商因规模小并列处理。**不同指标／页签覆盖不同范围**，这些批注不自动变成所有系统统一业务定义。
- Total (CN)约H116:S130的图形文本框写“Not updated”，只保留为该区域提示，不推定整张CN表均未更新。原文件共19个批注部件、67条批注，本轮作为来源说明核对，不把历史调拨／预算说明升级为新决定。
- 全表保存的错误缓存共5,799个：`#VALUE!`5,781、`#DIV/0!`18。例：Total的NPM第331行比较区、H392及H508／T508，FX的S4及O9:V9等。**这是原文件缓存扫描，不是本轮重算后的结果，也不表示每个错误均为独立业务缺陷。** checking存在部分零值、非零control及错误，且C3／D3分别指向GN161／GN95不同指标行，不能按表头或几个零值判定全量对平。
- 包内未发现externalLinks、connections或VBA部件，但仍有大量内部公式及缓存。可记录未发现上述外链部件，不能仅凭breaklink或此扫描保证所有历史外部依赖已追溯、缓存最新或全本可重新计算。

### 跨项目复用与当前状态

将本文件作为集团P&L、期间／版本比较、市场／BU汇总、SG&A分类及ASP价带的参考源。它不自动替换已讨论的6+6 UAT数据方向，不证明FY26新版模板映射／上传完成，也不裁定Mono、Group Backoffice历史重述、HK回收金重分类及HOF／SCM抵销。所有UAT结果、业务签收、上线批准、AI SF需求及三系统接口状态维持既有证据。本轮只更新共享记忆，未修改原工作簿、需求清单或任务安排。

## AI SF准确率考核维度与Phase 2候选方向讨论（2026年11月16日）

### 来源与确认程度

完整读取[《智能纪要：准确率考核维度与AISS预测二期规划讨论 2026年11月16日》](https://chatgpt.com/library?file_id=libfile_fde3_f-0e301c8392bc8191b5f14857bb54127c_15583dc88e508191963b6ed2390f4d47&account_id=personal)的逐段转写，文档记09:29—09:58，相对时间00:20—28:50。另附[录音audio-file (58).m4a](https://chatgpt.com/library?file_id=libfile_fde3_f-847d0ff395e88191a76f873c5a4a0364_15583dc88e508191963b6ed2390f4d47&account_id=personal)，本轮只核时长28分57.74秒，未独立听核，不声称已完成音频逐字复核。

文档仅标说话人1／2，未列姓名；发起方展示准确率工作表与Phase 2 proposal、称先前与Rita／ICC讨论，以下按“发起方／业务讨论方”记录，不能仅凭末尾“李总”或既有人员画像指定对方为Anita、Rita、Ivy或Vivian。AISS／AISC／ASFO按本次上下文归AI SF主题，其他模糊人名、系列名与“One／EP”等系统转写不逐词强行归一。

**本次为内部意见征询和下一次会议准备，不是正式验收标准、合同例外或二期范围签收。** 本轮未附会中展示的准确率表新版本；行号60／61／63／65／67／68只作录音定位，不能直接映射旧Excel并宣称已改表。

### 一期准确率：输出范围与考核范围分开

01:30—03:49发起方重申“前三个月全国MLC 92%、门店85%”为既有约定，并询问中间层级、货类及时间窗的完整性。业务方关心门店向上汇总后全国是否仍能达标。**总量与门店分别满足适用要求，不能由一个层级合格推定另一层级合格。** 本次没有改变现有适用SOW、75%考核点口径及Q25／Q75工作稿的计算边界，也未确认所有新增交叉维度沿用92%或85%。

| 主题／原文时间 | 本次业务意见与讨论结果 | 当前保留状态 |
|---|---|---|
| 子品牌，04:08—05:57 | 业务方倾向不独立考核：担心店中店、商品识别与子品牌历史数据清理困难；小规模业务波动大。即使假设数据可用，仍认为一期考核困难。发起方答应先标黄／TBC。 | 这是对11月9日会后子品牌KPI提案的新意见；不直接删除子品牌输出或宣布正式豁免。示例营业额和占比未核实，不作主数据／财务事实。 |
| 地区、钟表、店属性及同店，06:03—06:28 | 四大区、钟表条线及店属性获得业务方支持；店龄全面展开较难，同店需要，开关店相关更难。发起方提出店龄只保留同店，业务方认同该讨论方向。 | 延续全部店汇总／同店汇总的框架；不是新增逐家同店高门槛，也不取消新店、次新店、关店预测；口述SSG不把同店销售准确率替换为SSSG增长率准确率。四大区与钟表仍是不同维度性质。 |
| 大类／小类主次，06:28—09:32 | 认可重点小类单列、其余合计；指出定价金等大／小类重复，以及西铂金、镶嵌与“其他”可能跨层重叠。业务方建议小类为主，大类作为聚合输出；发起方解释大类用于展示。四项重点黄金方向继续有支持。 | 应先清理分类、主次及“其他”归属，再决定独立考核层级；不把大类考核已经删除、分类已重构或“小类准则大类必准”记为定论。F／R／IF／RU等名称以既有字典及后续新表核对，不能凭本次误转词造代码。 |
| 重点系列，09:36—13:21 | 对Top8固定名单、为何不选10、未来爆款／系列替换及供应链预测衔接提出疑问；业务方认可系列拆分、走势和预测输出有用，倾向不要单列准确率考核。双方同意留待会上结合Ivy／集团要求商定。 | 不批准Top5、Top8或全部系列考核，也不删除既有有标签系列输出。未来替换是否触发CR是发起方口述判断，未核变更条款，不定为每次替换必收费／必CR。 |
| 节庆／周末，13:41—14:58 | 在已有周／月考核前提下，业务方认为无需再单列重点假日及周末准确率，倾向简化。 | 记录为业务建议，仍待正式框架确认；不取消节假日Driver、历史标签、营销拆日或相关分析。没有新增日级预测准确率要求。 |
| 具体阈值，13:41及20:32—21:40 | 发起方表示准确率百分比及特殊指标还要与Ivy等在会上商量；本次先看纵向维度完整、横向时间合理和特殊指标。 | 所有新增阈值、样本、公式、适用组合仍待定；已有3%／5%等草案不因举例而获批。 |

11:46—13:21对给DSC什么数据、谁拆门店及系列是否用于生产计划存在不同理解，且对方先说整体forecast、后又提系列应用。发起方称财务侧拆店，但本次未核三方规格。**财务预测输出、准确率KPI及下游接口是三件事**；不能将本次口述“最多subcategory”或误转“by day／by week”直接变为接口上限、按日模型承诺或系列不传的正式决定。继续放入三系统对齐事项，与11月11—13日已存I/O、版本、拆分及库存边界一起解决。

### Consistency有了业务定义，mix与总量变化分别衡量

- **跨版本稳定性**（15:01—15:38）：同一目标期间在不同预测起点／版本中的结果变化，例如11月和12月分别预测次年1月。双方认可应关注，阈值待与Ivy等商议。它不是跨层级汇总勾稽，也不意味着新信息出现后预测不能调整。
- **总量变化也要看**（20:56—21:40）：业务方以同一目标月从100变成115举例，发起方答应纳入Consistency。需区分金额／数量绝对变化和相对变化；币种、期间、版本、比较基准、相对变化分母、零值处理及容差未定。例子不是15%允许阈值，也不是已批准与mix相乘的综合指标。
- **mix继续用占比绝对差**（19:32—20:32）：预测54%、实际50%相差**4个百分点**，不是4%的相对误差。它比较预测与Actual的货类结构，和同一目标期间的跨版本变化分别记录；原工作簿Q25准确率、Q75 mix偏差及分位数／达标率边界继续待统一。

### 金价异常与考核例外：新增争议，尚无豁免决定

15:38—19:32业务方提出：实际金价与指导价走势相反、剧烈波动改变消费者货类偏好时，考核是否考虑例外、由谁判定。发起方转述此前可能以10%作benchmark，并称须在蓝图定义范围；先讨论日／周／月，末尾口头倾向按日。

**“金价波动10%／按日／可免责”在本次均不能写成生效条款。** 本轮未重核有效签署SOW或取得双方书面批准；10%到底衡量金价变化还是销售影响、参考价格与基期、时间窗口、归因方法、申请与确认权、涉及哪些KPI／期间，都仍须回适用合同和后续讨论核实。不能把所有预测误差归因金价，也不能从本次讨论自动排除考核点、降低阈值或放宽付款／质保条件。

原转写中有算术口误，后续不复用：4,000×5%应为200，不是20；4,000跌至3,600为10%，跌至3,000为25%；4,000跌至3,850为3.75%。这些只是校正讨论算例，不代表金价事实、预期路径或建议阈值。

### AI SF Phase 2：预算讨论候选及业务纠正

22:04以后发起方为ICC FY28 Budget／期望收集提出个人proposal，业务方回应。**本次没有批准AI SF Phase 2范围、预算、时间或供应商交付，也不能与Planning Tool Phase 2混为一个阶段。**

| 候选或问题 | 本次意见／新增依赖 | 当前边界 |
|---|---|---|
| 港澳及海外推广 | 从当前MLC向Hong Kong、Macau及其他海外推广的候选。 | 尚无市场优先级、币种／税／数据准备方案及承诺日期。 |
| 电商 | 提议纳入二期；业务方强调先解决数据取得，需与天猫、京东、拼多多等各平台谈申请及数据对接。 | 是关键前置依赖和核查方向，非已获授权、接口完成或已证明CTF所有系统完全没有电商数据；电商仍非一期新增范围。 |
| 日级能力 | 发起方建议从按周预测进一步到按日输出。 | 须区分独立日级预测、周／月目标拆日和日级接口；现有日标拆分需求不能借此整体移至二期。具体新增能力待需求定义。 |
| REV／NGP独立预测提议 | 业务方说明NGP为计算结果，直营及加盟寄售REV由RSV衍生；批发需展销会时间、回仓计划等关键假设／举措。倾向先把RSV做好，再计算REV并补批发业务假设。 | 不形成REV／NGP独立AI模型需求，不将批发一律视为当期RSV直接换算。线上化输入不等于批准Finance长期Excel重复上传；仍遵循Ivy的数字化输入要求。 |
| 100K及其他标签 | 发起方以100K高珠为例提出进一步标签方向，业务方当场指出100K一期就应做，发起方认可；其他新标签仅泛泛举例。 | 100K继续归一期已有SF001；11月9日已售ASP要求与11月11日挂牌价表述、跨系统币种及分档边界仍待对齐。本次“已打标”只是口述，不证明数据全齐或实现验收。未批准额外标签名单，也不把100K以上都等同高珠。 |
| 三系统集成及重叠能力 | 提议后续增强AI SF与PT联动；业务方质疑initiative输入和What-if重复建设、系统成本及AI是否将只剩baseline，发起方以系统定位／备用能力解释。 | 这是需澄清的架构和投资问题，非取消PT、将AI限定为纯baseline、复制全部功能或双向任意编辑的决定。11月12日已存错期／故障备用、正常主要入口及恢复补录要求继续有效。 |

发起方重述AI SF约2027年8月上线、届时PT Phase 1先行；与既有计划衔接记录，未新增延期或时间批准。PT Phase 1“无data integration”按既有边界指无外部系统集成，不能误解为无系统内部计算或数据。对既往SBUX经验及管理层动机的猜测不写作人物事实；备用能力也不等于业务连续性和双系统同步方案已完成。

### Sampson后续衔接事项

以下根据发起方会中承接及Sampson财务桥梁角色整理，未新增其独立审批权或硬截止：

1. 更新准确率讨论稿：子品牌／系列考核标TBC；清理大类、小类与“其他”的重叠；保留同店和地区／店属性方向；把节庆／周末独立KPI的简化意见带给Ivy等确认。取得当前工作表后再改具体行，不直接改旧版编号。
2. 补全Consistency定义及样例，将总量跨版本变化、mix对Actual偏差和层级汇总勾稽分开，提出可审阅的计算及阈值方案；核金价例外的适用合同、定义和批准方式。
3. 把AI SF二期候选按业务价值、数据前置、现有一期责任和新增能力整理供预算讨论；先核海外／电商取数，100K不重复列为二期新增。
4. 将initiative／What-if主归属、备用条件、门店拆分、系列与DSC交换范围放入三系统对齐，先清楚职责与数据流再估成本，保留共同版本、防重复计入及恢复同步规则。

本轮仅更新共享工作记忆及AI SF当前摘要，未修改原纪要、准确率工作簿、需求tracker或业务逻辑Word，未发送邮件或创建自动任务。其他项目历史与已核证据保留。


前版记录：版本：v63 · 2026-11-16。修订：吸收11月16日AI SF会议规划转写及三供应商修订议程，更新拟12月3日／8日双下午、内部对齐与Ivy参与安排，补录11月17日汇报分工及调研专题／周会计划；保留供应商未确认、集成未签认、音频未独立听核和全部其他项目历史。

## AI SF管理层汇报与三供应商会议规划（2026年11月16日）

### 来源与本轮证据

完整读取[11月16日会议规划转写](https://chatgpt.com/library?file_id=libfile_fde3_f-75385e66c5a8819182738b69af820aca_15583dc88e508191963b6ed2390f4d47&account_id=personal)（记录12:00—12:19，逐段时间戳00:02—19:26），并核对[修订版三供应商议程PPT](https://chatgpt.com/library?file_id=libfile_fde3_f-142025f1c9908191ae54777cfae2f2d0_15583dc88e508191963b6ed2390f4d47&account_id=personal)中文、英文各一页及备注。[录音59](https://chatgpt.com/library?file_id=libfile_fde3_f-297e50167ee88191b499207fe4400ae1_15583dc88e508191963b6ed2390f4d47&account_id=personal)仅核实约19分38秒，本轮未独立听核；以下以完整转写和PPT为依据。转写人名、系统名有误识别，按会话及既有资料对应Sampson、Vivian、Xin Hong、Ivy、孙方雨、意臣与Planning Tool，不据误转字新增人员或系统。

**已发生的是11月16日内部会议筹备与汇报分工讨论。三供应商会议仍未举行，议程中的流程、版本、接口和过渡方案都是待讨论／待交付，不是实现或签收证据；SF002需求签收前置继续未满足。**

### 11月17日管理层汇报的内容及分工

- 会议中确认次日即**11月17日12:00**已有面向Karen、Patricia的AI SF会议（03:10—03:45）；这是会中确认的安排，本轮未独立核日历或出席回执。
- Xin Hong统筹约4—5页汇报，赵秋红准备一页过去两周的调研进展：覆盖哪些内容、哪些已完成、哪些未完成、预计完成时间及未来两周计划。重点是交付与进度状态，不能只讲供应商对业务的理解（02:04—03:10、03:45—04:19）。
- Sampson提供三系统对接的一页材料；**Vivian主讲三系统／三供应商部分，Xin Hong讲其余部分**。三系统内容仍为初步方案，供管理层补充意见。汇报页采用**英文**；本次附件包含中英两页，可使用英文页，不能据此称整份管理层deck已汇总或已发送（03:45—04:19、18:26—19:04）。
- Xin Hong计划11月16日下午汇总初稿并在群内沟通；本轮没有该汇总deck或发送回执。会中提及供应商向ICC提出的数据字段不少可能不存在，应继续核实际可用性、替代来源及需求含义，不能记为所有字段已就绪或已被正式否决（01:20—01:35）。

### 三供应商会议最新提案及产出

11月16日讨论先提出12月3日＋10日，随后改为**先按12月3日＋8日征询供应商**；若不可行再调整（04:42—09:38）。修订PPT采用两个完整下午、两周内完成，每个议题约两小时。此提案替代此前12月3—4日连续安排及中间的12月10日备选，**不是正式会邀或全体确认**。11月12日Novus对旧窗口的可参加表态不能自动延伸为12月8日已确认。

| 拟定日期与时段 | 议题 | 目标及预期产出 |
|---|---|---|
| 12月3日（周四）14:00—16:00，含约15分钟Kickoff | 业务流程及跨系统输入输出 | 明确Trendline、AI Drivers、Finance调整各在哪一环，确定I/O及数据归属；形成三方签认的端到端流程图。 |
| 12月3日（周四）16:00—18:00 | 颗粒度、主数据及数据定义 | 对齐门店、货类、共用财历、接口方式、字段命名／口径／币种；形成颗粒度与主数据矩阵、财历映射、接口清单及通用数据字典。 |
| 12月8日（周二）14:00—16:00 | 版本控制及发布 | 明确AI基线、FP&A审阅及PT调整后版本的含义、命名、审批人和流向，避免重复计算并可追溯；形成版本规则和流转说明。 |
| 12月8日（周二）16:00—18:00，含约15分钟总结 | Lead time、时间表及并行／过渡安排 | 梳理环节耗时、交付依赖，以及AI SF进入UAT或上线时PT Phase 2尚未就绪的处理；形成Lead-time表、整合时间表及确认的过渡方案。 |

四项是对旧六项议题的合并呈现，不代表删除接口、数据定义或交付依赖。仍先定流程，再定颗粒度／定义、版本及时间安排，AI SF适配PT、DSC已明确的I/O。两项核心交付继续为**三方签认端到端流程图＋三系统通用数据定义清单**。

拆开两轮是为让供应商消化、内部讨论和准备答复；会上认可必要时还需第三／第四次regroup，不能视两个下午为全部问题关闭承诺。12月3日至8日实际相隔5天；PPT页脚“中间一周／the week between”只表达间隔做作业的意图，不另记完整一周缓冲。确切时段来自PPT，均带Proposed／subject to vendor confirmation；时区、地点和线上／现场方式仍需会邀确认。

### 先内部对齐，再带着明确需求找供应商

- **首轮前拟11月30日内部对齐**：Vivian要求Sampson与Xin Hong、孙方雨梳理CTF想要的流程、连接方式与预期蓝图，先形成清晰需求和可讨论的输出，再于12月3日与供应商沟通。排期考虑本周PT UAT及之后的问题处理；不是把业务需求定义交给供应商临场自由发挥（09:57—12:32）。
- **两轮之间拟12月4日或7日内部recap**：回顾12月3日结论、整理遗留及下一轮应谈内容。Sampson查看Ivy日历，尽量邀请；Vivian提醒周一及接近Forecast submission时可能繁忙，日期未定（11:20—13:30）。
- **Ivy也应尽量参加12月3日首轮正式对接**：Sampson曾理解为首轮无需Ivy、会后再更新，Vivian当场纠正为首轮参加更好；不能沿用“12月3日不需要Ivy”的说法（13:22—13:39）。内部recap是否参加看她的时间，不代表已经接受会邀。

### 调研计划、Ivy参与及周会安排

- Sampson已于11月16日上午与赵秋红过甘特图，针对Ivy指出的status及描述不一致／不清楚要求更新；赵秋红下午再与Xin Hong复核。上午走查是会中自报已发生，最终新版计划及审批尚无实物（14:37—14:55）。
- Ivy需要参加的专题应在甘特图明确标识，或通过邮件**提前一天提醒**。按会中沟通可查其空闲日历直接预约；本轮只记录这一工作安排，未代发会议邀请（14:55—15:50）。
- 本周11月16—20日需兼顾Planning Tool UAT；Ivy预计主要参加**11月20日阶段汇报**。下周11月23—27日的**What-if与Version Control**两项专题明确需要Ivy参加；Sampson在赵秋红刷新计划后协调具体时间并同步Xin Hong。尚未确定具体日期或发出会邀；“最多一周一次”是本次资源安排表述，不设为永久出席上限（14:55—15:59）。
- 新开／关店与新系列专题不必当然要求Ivy参加；本周供应商与ICC的数据调研较多、Finance业务专题较少，不表示停止调研或这些专题已完成（13:48—14:37、16:52—17:29）。
- 同意将**本周五11月20日周会与阶段成果汇报合并**，先报进度，再报成果，避免同日两场占用。Xin Hong拟在群内同步；此处不是ICC FY28 Budget会议（15:59—17:37）。下周周会仍拟周五**11月27日**，Vivian表示中午不行、上午或下午可，Xin Hong查各方时间后安排（17:39—18:09）。

### Sampson后续行动及沿用边界

1. 提供英文三系统议程页供Xin Hong汇总、Vivian于11月17日汇报；目前附件已具备英文页，尚无提交或汇报完成证据。
2. 与Xin Hong、孙方雨准备11月30日内部对齐，明确CTF期望流程、输入输出、数据归属与待决问题；继续向三供应商确认12月3日／8日及参加方式。
3. 查看Ivy日历，协调12月3日首轮参与及12月4／7日内部recap；刷新甘特图后落实下周What-if／Version Control，并提前通知及同步Xin Hong。
4. 保留既有未决：AI SF直连PT或经BI汇总、架构统筹Owner、市场／商品门店目标协调、共用财历、版本规则、接口与过渡方案均未定；本轮也未关闭Novus商业报价／资源确认事项。PT Phase 1外部集成边界及SF002签收前置不变。

本轮增量更新共享工作记忆及Project Connections、AI SF、Vivian当前快照；原附件、Tracker、业务规则Word、日历和自动任务未改，未对外发送消息。


前版记录：版本：v62 · 2026-11-13。修订：吸收六份Planning Tool UAT执行脚本，核对154条主脚本行及全部结果空白状态，补录版本隔离、输入位置、NOP复制值和报表路径；保留编号错位、测试范围及脚本冲突，不覆盖v2.1、最新E2E数据要求、同期AI SF营销调研更新和其他项目历史。

## Planning Tool六份UAT执行脚本（2026年11月13日吸收）

### 来源、数量与证据状态

本轮完整读取用户提供的六份Workday Adaptive／Planning Tool UAT脚本，包括工作表正文、隐藏表、批注、公式及内嵌操作图片，并与当前v60共享记忆、11月6日v2.1需求场景及11月12日Vivian的数据准备指导交叉核对。**这批是Planning Tool的执行脚本，不能套用为DSC／o9测试计划或验收结果。** 11月13日为本次收录日；文件名的(1)／(2)／(5)不作为正式业务版号或批准日期。

| 本次来源 | 主脚本执行行数 | 主要覆盖 |
|---|---:|---|
| [Topline and Foundation (5)](https://chatgpt.com/library?file_id=libfile_c0f271c7d74881918c6fce9ffad8933b&account_id=personal) | 44 | 版本、FX／金价、权限、门店数／Concept、RSV／Qty／ASP／SSSG、Collection、100K及Topline业务场景。 |
| [PL and E2E (2)](https://chatgpt.com/library?file_id=libfile_7afce48281508191bc7d7141e02d866a&account_id=personal) | 35 | P&L上传／重提、集团合并、报表、锁定后更正、端到端流程、集团专项视图及管理层下载。 |
| [Inventory and OTB](https://chatgpt.com/library?file_id=libfile_1b5e5c5c06f48191883a34023dba53b0&account_id=personal) | 23 | 库存、调整、周转、成品／原料OTB、金价估值及重提后联动核对。 |
| [Balance Sheet and Cash Flow (1)](https://chatgpt.com/library?file_id=libfile_e52bed53fe1881918fa000a5aae5dd3e&account_id=personal) | 18 | BS、CF、Currency realignment、Key Metrics及相关E2E／导出。 |
| [Consolidation and NOP to NP (1)](https://chatgpt.com/library?file_id=libfile_53c3fa004b1c8191986a7eadc36794d7&account_id=personal) | 19 | 集团合并、NOP基线复制、NOP至NP、融资成本／SG&A重提、Scorecard。 |
| [Expense (1)](https://chatgpt.com/library?file_id=libfile_25ab7023d60c819199b3249dfb3ac030&account_id=personal) | 15 | A&P／Professional Fee上传、修改、全量／增量重提、比较、P&L与明细差异、下载。 |

合计**154条执行行**，包含多本重复的通用、报表及业务场景，不是154个独立需求或已通过案例。原v2.1的**80条功能、7条脚本要求、13条E2E、18条业务场景**仍作为需求追溯基线；本次未包括CAPEX脚本，也不证明全部需求已完整映射。

六本正式场景的实际结果及反馈栏均为空：一般为K／L列，Consolidation为L／M列。Tester、Proposed Test Scope、Expected Result均属于分工／拟测范围／预期；批注中的PASS／PASS with reservation／FAIL只是填表解释，不是实际通过记录。Issue Log及截图示例不当作本轮新缺陷、正式关闭或验收证据。此前CAPEX已有测试反馈仍按11月12日邮件保留，不能反向宣称整个PT从未开始测试。

### 脚本已提供的执行组织与数据方案

**版本隔离**：脚本拟用UAT Base放主要上传数据，Yetta先核总额；从核过的Base复制Copy 1用于业务修改、Copy 2用于FX／金价，按各场次基础核对后重新建立；清数等破坏性测试另用Test-only copy。FY26 Actual拟用于足量性能测试。以上是执行方案，不证明这些版本、数据及权限已建好。基线锁定、复制、解锁和重锁须按测试顺序安排，不能因脚本列Sampson为admin就认定已授予生产管理员权限。

**测试数据范围需再对齐**：本批多处将期间细化为**Apr—Jun 2026**，并提出CN East、若干指定节点、4个货类或少量dummy。可记录为当前脚本拟测切片，不能默认为业务已批准的最终数据包。特别PL的区域子合并明确备注“仅加载East，其余地区未测”，与11月12日Vivian对完整E2E的指导存在覆盖缺口：**E2E需保留相关完整地区、货类及抵销链，通过缩短至三个月／一季度减量；功能测试才可抽样。** 一地区子合并检查不代替其他市场及完整集团勾稽，dummy也不代替上线前真实历史／SSSG基数。

**拟定分工**进一步落到Who／Version／Level／Data／Check：市场用户自行上传并核自己的结果；Sampson参与基础设置、Intl及HQ相关场景；Yetta核集团总额、合并及Scorecard；Arthur负责NOP至NP、BS／CF相关场景；库存／OTB按沈娜、Vicky、Lu Zhuojun等脚本安排执行。此为本批拟分工，不代表个人已确认出席、取得全部权限或成为业务最终签收人，既有场次冲突及安排仍须落实。

**录入与留证**：说明页要求测试脚本用英文记录，问题可用中文或英文填Issue Log，截图以问题编号关联。填报实际结果、问题性质、复测及最终接受仍需另完成。Pass with reservation不自动满足每模块Low≤3，也不代表Critical／High可带入上线。

### 可复用的具体操作说明与当前限制

| 主题 | 本批脚本补充的操作／测试内容 | 使用边界 |
|---|---|---|
| 标准上传入口 | 导入说明对应001 Store Planning、002 Store Concept Planning、003 Revenue／COGS、004 SG&A／Other Income及Reported GP／OP；BS、CF走Standard；月度SSSG走001_Store Planning、Signature Collection RSV走018_Signature Collection（11月17日按本次指南实物校正此前概括）；季度／半年／全年SSSG另有005／006／007。 | 作为脚本内导航参考；现有账户／维度、权限、各Level是否可填仍需实测。文字称可经映射导入，不表示任意名称／代码都可直接创建或自动正确匹配。 |
| 库存与OTB入口 | 014 Inventories、015 Inventories Supplement (no Prod Category)、016 FG／RMGold OTB、017 RM Non-Gold OTB；013 Key Metrics独立。 | 脚本列出入口，比此前仅待索取模板更具体；不能据清单认定每个页面或集团／市场／仓库层级均已可编辑。 |
| 追溯与审计 | Explore Cell查看汇总层级或公式及引用值，Audit Trail查看操作者、时间和旧／新值；报表按金额、余额、比率各自正确规则下钻。 | 仍待权限、实际修改记录和导出复核；余额取期末、比率／ASP重算、SSSG按对应期间口径，不把“各层相加”推广至所有指标。 |
| 报表与导出 | Shared report先复制到Personal再改；可选K／M及期间，保存与仅Run的效果不同；另可从Integration→Manual Export选择账户、维度、Level、期间、币种及是否含汇总／空行。 | 下载、来源对账、可供管理层文件使用是不同验证步骤；仍须避免汇总行与明细重复计入。脚本列的保护能力不代表已测试，编辑／移动／删除权限仍按实际结果确认。 |
| CFO Scorecard | GC-02／BIZ-14描述安装并登录Office Connect、使用Frank格式选版本／期间后Refresh，与P&L及原始导出核对。 | 已有具体待测路径，不是插件可用、授权就绪、链接已打通或Scorecard已签收。Frank／Issac的格式交接、11月20日复核安排仍待证据。 |
| 性能 | 本批BIZ-12要求集团合并≤1分钟，其他计算、下载记录用时；范围栏特意指出小测试集不能证明速度，拟用FY26 Actual足量测试。 | 不把一分钟套到所有操作，也不据未计时的截图认定达标。实际数据量、权限、测试条件及结果须记录。 |

### 各模块新增细化与仍待澄清的问题

**Topline／Foundation与P&L**：版本复制、独立FX、虚拟版本隔离FX影响、按月／版本金价、清数范围、锁定和权限已列操作步骤。版本A业务数配版本B汇率是FX比较方案，不代表业务数重算。Topline和P&L继续要求100K补充信息、Collection／Non-collection、门店变动、SSSG及报表前后勾稽。FY26、Actual overlay、100K边界／币种／价格字段、缺数处理等原有未决不能因脚本出现场景就关闭。Foundation FD-10称无系统通知、Topline BIZ-07称无SSSG超限警示，属于本稿的供应商说明，须记录真实行为并确认限制，不等于业务已接受豁免，也不能取消现行假设变更邮件流程。

其他明确的限制声明包括Topline BIZ-06缺RSV或Qty时ASP显示0、PL-03没有Other Income%行、PL BIZ-09缺COGS不警示；这些应核真实系统行为、影响和处理方式，不能将缺数当有效零、自动判Low或默认准许延期。加提示需进Issue Log评估的文字，不表示实际问题已经登记或业务接受。

**业务检查的前置步骤**：门店数继续按期初＋开−关＋转入−转出＝期末，转营两边抵销；Concept本期只填期末，不另设movement。TL-02／E2E-03／BIZ-08明确需先将指定公式贴入Non-collection月格并保存，才按Total减Collection倒挤；不能写成无需设置的自动联动，手工Collection输入也不应因此随意改变。SC-03让某个Concept“补差”的操作只能作测试步骤待纠正，业务应定位真实分类错误，不能据此建立随意塞差规则。SSSG月度与季度／半年／全年分别按对应可比期间输入／计算，不加月度百分比。

**Actual与语言／共用设置**：PL E2E-06用专用测试版本，先把不同于Forecast的6月SG&A手工载入Actual，再将2+10切3+9并保存；脚本称未加载当月Actual时不显示，缺月提示、防误Final及未来Forecast保持仍未实际验证，不能自定为空即0或自动保留原Forecast。FD-09说明新增共用Dimension影响所有版本，Copy 1并不隔离主数据变更。PL CR-08将界面语言切换与模板语言／日期格式相联系，需重新下载对应模板并验证；自建标签仍英文，不扩成全部业务内容双语已实现。原币基本单位上传、报表K／M显示的区别继续保留。

P&L集团层需要市场及抵销后的结果，HJ、eCom、HOF分别提取，并避免重叠累计。脚本GC-01的例子及“HJ不抵销”、HOF少量dummy等属于本批拟测安排，不能扩大为已批准的通用抵销规则或完整品牌范围，更不能把外部加盟交易一概当内部交易抵销；11月12日HOF／SCM、历史重述、地区Mono与品牌Mono的未决仍保留。集团总额简写CN＋HKM＋Intl＋HQ也不能取代完整层级、新CN Backoffice、其他品牌／供应链及抵销边界核对。GC-01步骤选择Ecommerce后却称得到“全部渠道”，须澄清筛选范围，不能吸收为正确规则。

**NOP至NP**：NP-01新增明确的**Paste Values**操作：关闭Copy Formulas Mode，将页面上方NGP／NOP的底层汇总数复制到指定基线行，形成delinked基线。Arthur复制、Yetta核同一版本／期间最新NOP；这是供应商脚本给出的操作方法，实际行号／账户、权限及市场重提后的刷新仍待验证。NP-02测试集团调整行及NP，NP-03核利润率分母Revenue；NP-04内置Scenario为可选，脚本称主版本更新可流入分支、分支改动不改主版本，须核实际共享与刷新行为，不能等同Phase 2的P2-013独立调整额需求已实现。

E2E对融资成本／SG&A变化的描述继续要求Arthur下载最新数、线下重算并重提，再由Yetta先合并NOP、再合并NP并核对。部分步骤仅写改CF／SG&A和查看比较，未把重贴基线、重传融资成本等关键动作完整列出；不能据这些短步骤恢复“NP自动随市场变化”的旧理解。CS-05要求追溯NP至市场NOP还须结合脱钩基线：复制值可能没有自动公式级血缘，应核来源版本／期间及刷新记录，不能只看Explore Cell菜单就认定追溯完整。

**Expense**：AP-01覆盖部门／Cost Centre／Account／月份及中英混合文字，AP-03网页编辑，AP-04全量重提，AP-05增量，AP-06复制及过滤，AP-07版本比较；明细上传／下载核对由本批BIZ-13列出。BIZ-11操作说明明确写当前没有P&L A&P与费用明细的差异比较，若需显示差异应记Issue Log评估报表；这是脚本陈述的现有限制，未独立实测。原要求仍为识别差异、Finance线下调整重提，并对不能提示的情况确认与培训；不得直接宣布要求取消或限制已获接受。Top-down／Bottom-up优先及削减自动分摊继续是Phase 2待讨论规则。该册未单列Campaign、Special Event选项、费用排序的完整验收，也没有Professional Fee的独立汇总／明细差额场景；既有要求不因未单列而关闭。

**Inventory／OTB**：拟按CN／HKM的Store type、专用Warehouse、E-comm No Store等位置区分输入，成品不按Region拆，原料按CN／HKMO及SCM Raw Materials安排；这是拟测试的Level说明，不能覆盖11月12日仍需Dennis核页面、输入层及权限的待办。IN-01输入Total及Above-100K金额／数量，Below倒挤；IN-02将Above设大于Total，预期负差额黄色高亮且可保存，是异常测试，不代表100K定义或提示已通过。IN-03依赖11月18日同版本P&L的COGS并核季度末余额（Apr—Jun测试取6月末），不证明当前数据已加载。IN-04步骤列出Provision、Gold Cost及Other Adjustment三类字段，拟测范围仅在CN(only)录入一项Adjustment Provision，而预期又称只影响Group，需区分原始市场输入、市场汇总及集团调整的影响范围，不能直接记为“市场总额不变”。

OTB及金价逻辑继续区分系统已配置的原料金估值与线下业务重算：仅改变金价不能让已上传Topline／COGS／库存／CF自动变化；市场重算重提后再比较。10 kg×金价的示例须先统一单位和币种，不能直接乘正式指引USD／oz。模板入口及步骤不证明OTB异常案例已补齐，也不解决库存周转累计COGS区间、天／月数、集团COGS是否含金价变化等未决。

Topline／Inventory的BIZ-17部分步骤只要求改金价并看已上传数不变，或称可留Phase 2测试；这只能验证“不自动联动”，未覆盖Phase 1已经要求的线下重算、重提及按市场比较合理性。原人工处理链继续须测，不能被该简写延期。Expense／PL A&P差异场景同样须走完明细调整重提，而非仅记录系统没有提示。

**BS／CF**：拟由Arthur主测、Jay backup，BS在Group、CF在CN(only)／HKMO(only)输入，与各自原Excel核对。BC-01本稿明确全年列拟取3月末、Q1取6月末；这是脚本新增的待验证取值，三个月样本不能证明全年列正确，BS余额不可累加各月。BC-03继续按已确认的手工Currency realignment规则测试首个Forecast月正／负调整，后续月为0，期初＝上月期末＋调整；FX换算不代替手工输入。该册CS-01拟上传Apr—Jun Actuals，而BC-03又拟4月作为首个Forecast月调整，须先定义测试版本的Actual／Forecast边界，不能把4月定为正式滚测首月。BC-04提出市场录入、Group Elim冲销、Group Only填天数的步骤，但预期仍要求Dennis与Arthur确认DSO／DPO／DII公式、来源和方法，不能据步骤宣布算法或抵销方案已批；HKM／HKMO输入Level差异也待核。

### 脚本质量与追溯：不得静默改写需求或系统事实

1. **编号已重编，不能只按ID合并。** 例如本批Foundation金价为FD-05，而v2.1为FD-08；Inventory的E2E-08为库存重提，旧v2.1同号是NOP至NP；本批BIZ-17为金价跨Topline／库存，旧同号为区域子合并。Expense／Consol本批BIZ-12为性能（旧BIZ-13），Consol E2E-01／04／05分别承接旧FX／融资成本／SG&A后的NOP至NP（旧E2E-04／07／08）。应以**文件＋行号＋场景主题**追溯；同主题合并，旧功能不因编号改变被删除。部分正文仍引用旧BIZ-18，需修订引用映射。
2. **A&P／Professional Fee导入对照误指CAPEX。** 相关guide将A&P指向019_Store CAPEX、Professional Fee指向019a_Store CAEPX Assumption；需由Dennis核正确目标页后再用，不能照错表填报。它在多个模块文件中重复，不代表这些模块新增了CAPEX测试范围。
3. **步骤、范围与预期并非始终一致。** AP-02预期拒绝无效账户／维度，步骤却让用户映射后Accept导入，须区分合法映射与真正无效主数据；AP-04漏行处理仍写由Dennis说明，不能仅凭Scope“全部替换”认定已验证删除；AP-05选Add imported rows但要求更新旧行且不重复，步骤只新增一行，尚未充分测试旧行匹配。截图另列Update existing rows等选项，不能自行把Add模式解释为已证明upsert。
4. **复制和修改步骤须真正覆盖预期。** Foundation旧版恢复到已存在版本的范围，不能由“创建新版本”步骤代替；新开店BIZ-01改期初数不能替代新增门店／开业月份场景，BIZ-02的第二月关店与拟用4月／“下月”不一致、BIZ-03故意制造Concept不平与预期总数保持亦须对齐。Expense复制项目场景不能只执行筛选便证明复制成功。AP-07应核新行及旧行修改的完整差异，而非只看一行。Expense BIZ-13设Group并清全部筛选，范围却仅核HQ文件，须先统一下载与源文件范围，不能把其他市场数据误判差异。若预期要求输入变化／重提／再核无关项不变，只有静态看报表不能判通过。
5. **锁定与市场权限需统一。** PL E2E-07范围写先锁整版再只解锁HKM，步骤却说明整版锁不能直接作市场例外；CS-07另述用户组权限可跨版本生效。须由管理员确认整版解锁、市场权限、其他版本影响及恢复的安全顺序，不能宣布已支持单版本单市场解锁。
6. **旧模板与演示资料隔离。** 六本均有隐藏Age Class Allocation Logic及旧Dennis示例，含Beverage／Food等非CTF模板数据与公式；不导入CTF业务规则，不作当前缺陷或性能证据。内嵌流程、导入及示例截图说明操作，不是本批实际执行结果。原件本轮只读，未清理、改写或修复这些内容。

当前下一步仍是将上述差异和覆盖缺口交由业务／Dennis对齐，落实数据包、Level、具体动作、预期及人员后执行并留结果。本次吸收不构成六脚本正式签收，也不取消11月3日已确认的**Critical＝0、High＝0、每模块Low≤3**及主数据、实际／预测载入、培训、20个license／权限／SSO等上线条件。12月21日上线目标、Vivian／Ivy就绪确认及Karen／Patrick邮件签核流程维持；未因脚本上传证明任何节点完成。

本轮仅更新共享工作记忆及PT当前状态摘要；六份源脚本、v2.1场景清单、需求／问题tracker和自动任务均未修改，其他项目及历史记录完整保留。

前版记录：版本：v61 · 2026-11-13。修订：完整吸收11月13日下午营销折扣与销售预测调研及三张截图，更新营销访谈已举行、首轮需求预测与库存约束的流程边界，补录折扣／积分口径、日标与周刷新、RSV／REV／NGP、金价输入及后续责任；保留全部其他项目与历史状态。音频仅核时长，未独立听核。

## AI SF 11月13日营销折扣、日标拆分及预测输入调研（下午实际讨论）

### 来源及本轮状态更新

完整读取[《智能纪要：营销折扣测算与销售预测调研 2026年11月13日》](https://chatgpt.com/library?file_id=libfile_8a4b957602dc819183251d99c75021df&account_id=personal)456段，文档标记16:03—17:35，正文相对时间00:34—01:31:57。另核[录音audio-file (57).m4a](https://chatgpt.com/library?file_id=libfile_3189b2b040c481918446a6d24d35592e&account_id=personal)时长91分59秒；**本轮完整核对转写及三张截图，未独立听核音频**。以下时间戳为转写相对时间。转写中的RSV／REV、ICS／ICC、o9／DSC、Planning Tool等按上下文理解，不把误转字新建为系统或字段；“杨姐／杨杰”正式姓名未核，记为本场营销对接财务同事，不自行建立人事身份。

截图来源：[FY27月度折扣报告](https://chatgpt.com/library?file_id=libfile_9225a6c359848191a1d0aa475115d26d&account_id=personal)（095038）· [FY25 RSV／REV／NGP公式参考表](https://chatgpt.com/library?file_id=libfile_15f8c31450748191aeaf9813d17e3065&account_id=personal)（095049）· [FY27 5+7F金价指引参考](https://chatgpt.com/library?file_id=libfile_66828576b1a081919ebbfdffaaccf86f&account_id=personal)（095056）。本节访谈安排的日历时间均按北京时间／香港时间记录。

**上午周会所说“下午拟营销BP访谈”现有实际举行证据**，可以更新该事项为讨论已举行；不等于营销全部规则／数据已齐、需求签收或相关交付完成。As-Is／I-O／人工规则仍按初稿待审核，11月20日阶段汇报、三供应商准备及其他项目状态继续保留。截图是会上参考材料，不是新发正式预算指引或系统验收证据。

### 营销计划、活动分类与折扣测算现状

| 主题 | 本场业务说明及使用边界 |
|---|---|
| 计划来源与编制节奏 | 04:02—07:38、12:23—12:46、18:13—18:33：营销提供年度活动节奏，季度更新计划、每月再次确认，包含活动期间及货类优惠规则。Finance与营销各做测算并沟通拉齐，**不是营销直接提供最终综合Discount Rate**（24:19）。预算比较上年同期活动天数／力度，滚测比较预算及最新计划变化。未来如何输入系统和关联计算仍待设计。 |
| 历史覆盖 | 11:35—12:16、33:12—34:29：Finance整理的营销日历FY26、FY27相对完整，可提供两财年表及对应活动分类／折扣结果样本。仅说明这套手工日历的覆盖，不把两财年当全部销售训练历史上限，也不宣称样本已上传或字段已验证。 |
| 人工分类与系统来源 | 05:25—05:55、36:14—40:05：开单模式名称繁多，Finance手工Mapping成一般开单、单件折扣、全国活动、地区自主、会员活动等。**截图写“单件折扣”，转写多作“单店折扣”，正式名称及定义须核Mapping，不据误转扩成独立门店级机制。** 营销与ICC推进系统归类的进度只是业务口述，尚未证明上线。H-被说明为全国活动标识，E、M亦有业务规则，但完整字典、新代码接入、历史有效期及互斥关系仍需原表确认，不以几个前缀直接上线分类。优惠活动／优惠小类与开单模式是不同系统展示名称，POS→ICS→BI为会上描述的数据路径；字段及各环节加工逻辑须核，不能把Power BI、源系统和数据湖视为同一对象。 |
| 当前测算过程 | 06:49—11:24、25:59—30:25：按货类、店属性，结合活动规则、期间、历史活动占比及预估销售形成综合折扣率，再提供滚测。参考同期或近三个月只是现行经验，未形成统一取窗。活动期和平日、不同活动类型及货类组合都影响总体结果；连单等叠加机制可能使实际成交折扣不同于“九折”名义规则。具体权重基数、叠加顺序与公式需用样表复算，不能把口述相乘直接当正式计算规格。 |
| 现状颗粒度 | 16:24—17:07：给Rita的是Excel中的货类×店属性折扣结果，按需贴取。34:31—35:16、46:57—47:42进一步澄清：当前主测算是全国线下珠宝，不含钟表和电商；实际底数可分大区，但未逐大区细估每种活动占比，也未逐店预测。不能据供应商“到大区”复述就认定未来率已按大区完整编制。地区自主按历史比例估计，当前未逐区收集未来自主活动清单。 |
| 货类／门店范围与新品 | 13:17—14:51、19:49：奥莱、臻选、下沉市场等经营群体与直营／寄售／批发店属性不同。业务有名单、随项目变化，未确认完整系统标签。重点系列若不参加活动，其销售占比上升会改变综合折扣；70%九折、30%原价为例子，不是固定比例或所有新品免折扣政策。 |
| 新店、关店与会员活动 | 20:43—23:22：新开店、店庆促销纳入地区自主；没有针对关店的统一专项促销，延续11月12日清货政策边界。会员招新、老客促活／发券及会员日属于营销日历中的活动，须与长期会员权益分开。会员分级／人头在CRM，当前数据服务不能据此认定可直接取得，不能推断企业没有会员数据。 |
| 钟表／电商 | 15:00—15:35：电商未细分且供应商重申本期聚焦线下珠宝与钟表；钟表当前主要区分一般开单与自主活动，细分较少。主珠宝折扣率没有涵盖钟表，不等于钟表被移出AI SF本期范围；未新增电商范围。 |

**预测输入有时间先后问题**（29:27—30:25；57:30—59:07）：季度／年度初先形成较粗的RSV及折扣假设，后续细化活动时再参考已编滚测；并非已证实一条固定“先折扣后RSV”或“先RSV后折扣”的单向流程。Finance常在月初已开始做下月滚测，而营销到月中会议、月底才细化下月活动，必须使用预测当时最新可得计划，并保留版本／修订关系。**不得在回测中把后来定案的活动日期、力度或实际Discount当作当时已知输入。** 此为依据本会时序的复核要求，完整回测方案尚未签认；也未补齐18个月未来营销输入。

### 截图与转写交叉核对：折扣率、优惠幅度及聚合公式

月度折扣报告截图中常见90%以上、接近100%的Discount Rate，FY25公式图写“一口价＝RSV／折扣率”，与06:49“一般开单理想100%”、19:49“不参与活动部分100%”一致。**这些语境中的折扣率是成交额占牌价额的比例，不是减免比例**；例如九折为90%，优惠幅度为10%。15:55—16:07却口头用“牌价与RSV差额÷牌价”描述折扣率，此时得到的是优惠幅度，存在术语混用，不能同时录为同一字段。

为避免混用，后续字典至少区分：`d＝RSV／对应牌价额`、`优惠幅度＝1−d`、`折扣额＝牌价额−RSV`，金额必须同期间、同范围、同币种、同税／积分口径。**这是截图与原话的复核解释，原始工作簿的精确字段、公式及积分处理仍需确认。** 28:18—28:40说明计价金“克减50”等固定每克优惠，在不同挂牌金价下对应不同率；不能把固定金额减免当恒定百分比，也不能直接用国际金价替代CTF牌价。

**权重基数待核**：如果d定义为上述成交／牌价比，整体d应为`ΣRSV／Σ牌价额`；按牌价额占比可作算术加权，若用RSV占比w则为`1／Σ(w÷d)`。会上多次口述“RSV占比×折扣率”，需穿行原表确定是否只是简述、另有分母或另用定义。该数学核对不等于已经发现实际Excel错误，亦不据此擅改原公式。一般开单100%是理想分类规则，叠加积分权益后实际率仍可能受影响，不能强制把所有历史一般开单率重置100%。

### 积分膨胀：Actual已受影响，独立字段及预测方法未闭合

40:20—45:28提到9月刚更新的高等级会员积分权益：部分定价珠宝可将原积分权益膨胀使用，从而产生额外优惠。100元积分膨胀至300元等为解释例子，不据此制定所有会员、货类或期间的倍数政策。

- **Actual中已含效果**：44:10明确系统输出RSV已经扣除膨胀积分相应影响，折扣报告只是没有单独拆为一个膨胀积分类别，而散在各开单活动中。不能记为“历史RSV或Actual折扣率遗漏了这项优惠”。
- **字段仍待核**：先有“系统应能追踪／TC小类”意见，后由实际报表使用者明确当前BI无可直接承载的独立字段；这不证明原交易系统完全没有信息，也不证明可用接口已存在。应由ICC查交易标签、金额及报表加工。
- **预测目前是经验补入**：按货类×店属性参考最近稳定月份影响约1—2个百分点等，90%降到89%为例；不是统一参数。满足资格会员规模、使用概率等只是可研究因子，不能认定已纳入模型。会中“二期再考虑”是建议，未形成批准延期或删范围。
- **防重复扣减**：须区分原有积分抵扣、膨胀新增优惠及会计公式中的“积分使用率”，核RSV、Discount、REV之间已经扣了什么。后续不能在已含膨胀效果的RSV上再次无条件扣同一笔优惠。

46:08说明偏差来源包括活动节奏改变、金价引起F／R等货类结构变化、计划外举措及新权益；不能把综合折扣变化全归因于同一货类优惠力度改变。

### 月度目标拆日、内部周滚测与AI门店预测分别记录

50:52—59:38：营销先按活动节奏拆一版，Finance复盘合理性；以已含经营举措的整月目标再分配到日，重点节庆看历史水平及期间内峰值分布，普通周一／三／四作基准，周二因“金色星期二”单列，周五、周六、周日分别看倍数。周日通常略低于周六是经验，未给全国固定系数。历史参考须区分节庆、金价异常和机制变化，不把已退出的旧活动永久外推；31:20—31:37有活动停用更正，具体活动版本需看原日历，不能笼统说全部“金色星期二”已停。

- 财务周按财年初确定的周起点连续排，未确认等同自然周或每月固定四周。普通日、节庆日期及营业日性质应统一，月目标拆分须与月汇总相符；本次日拆样表不自动增加AI日级独立预测／验收要求。
- 七夕、春节等农历节日及调休补班须标记；营销档期并非法定节日日期，也非每年固定时长。57:30举520年初计划较长、实际仅做一天说明计划变化，不能据此规定未来520都只做一天。无最新计划时可参考当时年度版，但须保留版本和输入时点。
- 01:09:04—01:11:54：Finance确有**每周内部刷新**，因新举措更新预测，流程／细度与正式滚测不同。通常看到相关季度，若后续季度计划已明确也会更新，不锁死只看当季或固定一个月；总部团队目前不逐店编制，地区做门店拆分。供应商需取周滚测样表理解实际内容，不把它等同此前Frank日预测或“月数÷4”。
- 01:11:17—01:12:20：业务希望AI有条件做到门店，供应商倾向自门店向上汇总；这是能力期望与方法方向，尚未锁定每店独立模型。现行人工Top-down受资源限制，不应直接复制成AI唯一架构。

### RSV、REV及NGP：经营属性改变的是收入归属与确认时点

01:02:33—01:06:48进一步解释FY25示意表：RSV是折后终端零售金额，直营与加盟没有因店属性另换一个RSV定义；**CTF的REV及NGP并不相同**。直营在合并后覆盖品牌至消费者的收入；加盟零售端收入属于加盟商，CTF保留批发端收入。加盟又须分寄售与批发：寄售随终端售出逐件结算，批发按向加盟商实际批出的货形成收入，不能用同周期终端RSV一律同步推全部加盟REV。

| 表内对象／计算展示 | 本次说明 |
|---|---|
| 一口价、批发价、成本 | 图中一口价＝RSV÷d；批发价＝一口价×批发率；成本＝一口价×成本率。是所示FY25表的代数关系，不表示所有货类成本都随当期金价同步重估。 |
| 零售营业额 | 图中＝RSV×（1−积分使用率）÷1.13；直营REV取此行。加盟列空白不表示加盟店没有终端零售，而是该端收入不归CTF。 |
| 批发营业额 | 图中＝（一口价×批发率−RSV×积分使用率）÷1.13；加盟REV取批发收入，但仍须区分寄售售出结算与批发出货的真实确认基础。 |
| 零售毛利／批发毛利 | 图中零售毛利＝零售营业额−批发营业额；批发毛利＝批发营业额−成本。本会说明直营NGP取零售毛利＋批发毛利，加盟NGP取批发毛利。不能把直营两段REV或内外批发重复加总。 |

**截图表头为FY25营业目标，属于历史参考公式**。1.13仅是这张内地示意表所用除数，不据此发布全货类／全市场／全期间税务口径；积分率分母、RSV是否已含原积分与膨胀部分、成本税口径及实际交易粒度须与原Excel／系统确认。01:05:53称系统可取REV、每件商品批发率可不同，是业务口述的可取数方向，未验证已获全量字段或未来批发率计划。

### 三系统与库存：本轮进一步明确的工作方向

01:12:35—01:13:52重述财务工作链：AI预测经Planning Tool在**Region×Month×Category**层面审阅／调整，再回AI拆至Week×Store，交DSC作配货依据；100调到150只是示例。Planning Tool为管理层高层级使用，不据此认为全部PT模块都没有门店信息，也不默认PT Phase 1已具外部集成。项目方明确**What-if应与预测颗粒度匹配，不能只假设全国／MLC一层**；具体维度组合及性能仍需细化，未批准任意粒度自由组合。

01:14:26—01:16:08：Finance预算方法正在探索，设计需考虑Top-down、Bottom-up及可能的Middle-out；今年试行向上收集不代表以后永远只走一条路径。DSC配货仍需要门店层面的信息。该灵活性需求不等于算法、流程权限或三种模式规格已全部签认。

**01:16:28—01:17:37明确区分两件事：**

1. 首轮AI Trend Forecast看市场需求，不先以库存约束封顶；回传目标、进入DSC配货环节再考虑库存条件。这将上午“未来需求是否受库存约束”从开放问题推进为本次明确工作方向，但具体系统实现、受约束与无约束输出及对账流程尚待三方设计。这里的“第一轮／第一阶段”指预测到配货的流程顺序，**不是把库存事项从项目Phase 1全部移到Phase 2**。
2. 历史Actual已受缺货影响，训练／清洗时是否及如何还原潜在需求、如何选Ground Truth仍未解决。供应商提出这一数据问题，项目方要求与ICC讨论；不能把“不封顶未来需求”解释为完全忽略历史库存，也不能宣布已批准删除缺货销售或已完成失销还原。

本会未替代三供应商正式集成对齐，SF002签收前置及11月12日PT错期／故障备用与恢复一致性待办继续有效。

### 金价假设、币种及截图用途

01:19:24—01:22:26：集团指引可含月初、月末及Average，Anita希望考虑起止及步长，也接受预测用平均数；**没有决定仅保留Average或删去期初／期末路径**。国际金价USD/oz换算为HKD/g、RMB/g只是指导值，**不等于CTF系统挂牌价**，系统另维护每日金价，具体传导公式未在本会确定。

金价截图标题为FY27 5+7F Gold Price Guidance，展示PY FY26及Budget FY27；可见FY26 Apr的Average公式为`AVERAGE(E8,E7)`，即所示月初与月末两值平均。它不证明真实每日金价平均，也不能推出所有月／季／全年均采用简单平均；FY27旧表不替换11月5日已核FY28正式金价／FX指引。本会进一步明确当前内地相关预测表使用RMB，HKD栏供港澳，不据此解除高珠价带及跨系统各字段的币种待核。

01:23:22—01:24:37：当前金价Assumption由总部财务提供，Yetta为清单所列当前提供人；**未来输入方式仍待商量，项目方不建议默认沿用Excel，要求向ICC查现成系统及集成可能性**。转写末尾“不要用integrate”与上下文不一致，不能据此反写成禁止集成，也不能把讨论认定为已选定接口。海外币种仅要求蓝图预留扩展位置，随后明确“不是现在把逻辑放进来”，未批准本期海外上线或完整多币种开发；AI项目阶段与Planning Tool Phase 1／2不混用。

### 行动、时间及责任边界

| 行动 | 本次承接及状态 |
|---|---|
| 营销样表及Mapping | 33:12—34:29、48:18、59:24、01:31:31：营销对接财务同事答应提供FY26／FY27日历、活动对应折扣结果、分类Mapping及日标拆分样表，经Rita放共享文件夹。现为已答应提供，未有上传／验收回执。 |
| 手工资料历史覆盖 | 01:07:17：供应商更新手工文件清单，补样表提供方、历史覆盖及相关字段；业务帮助补充，不能因已有清单就认定所有历史数据已齐。 |
| 周滚测样本 | 01:09:08—01:10:48：取Finance内部周刷新样表，确认与正式滚测不同的流程、颗粒度及覆盖期间；尚未见交付。 |
| 临时售卖位 | 01:18:27—01:19:24：Anita不确认系统标签，供应商复述上午ICC承接取标签。继续由Xin Hong／ICC及数据Owner核源数据，门店BP补业务细节；不能因会上提过标签就关闭完整历史／准确性待办。 |
| As-Is流程图 | 01:25:31：供应商表示拟下周二左右（11月17日前后）出当前流程图，Finance再核偏差；这是计划，需与11月20日汇报准备及上午提出的逐日预审安排衔接，不宣布初稿已通过审核。 |
| 门店BP及新品访谈 | 01:26:20—01:30:02：Anita协助问徐晴／门店管理财务BP是否11月16日可约；会中提出周一17:30后可参加的时间窗，未发正式邀请。新品追踪因周一周报分析工作，讨论倾向11月17日，仍待确认。商品调价也在后续专题考虑，先后顺序未最终冻结；尽量在11月20日阶段汇报前补足关键理解。 |
| 数据需求清单与协调 | 01:30:13—01:31:12：Xin Hong要求供应商具体写清数据需求、疑问、需ICC联系哪些同事及预计分几次沟通，不能仅列笼统风险。供应商数据／模型负责人承诺11月16日上午给清单，再交Xin Hong协调；数据同事姓名转写不一，按角色记录，未标为已提交。 |

后续仍须核样表真实公式、活动Mapping及历史版本、积分字段、未受库存约束需求的训练与验收、What-if维度、门店与高层级结果一致性、金价输入入口和三方接口。用户本次要求为吸收记忆，不将访谈等同需求签收、Tracker结项或系统实现完成。

前版记录：版本：v60 · 2026-11-13。修订：完整吸收11月12日门店销售预测讨论及Meeting 7中英文供应商纪要，补录新店与次新店测算、Qty／ASP与RSV、转营历史关联、调价历史可查询进展和PT备用调整；纠正供应商计算链等表述。保留11月13日周会最新状态、其他四项目及全部既有历史；音频仅核时长，未独立听核。

## AI SF 11月12日门店销售预测逻辑：原始转写与Meeting 7供应商纪要复核（11月13日吸收）

### 来源、证据等级及时间边界

完整读取[《智能纪要：门店销售预测逻辑讨论 2026年11月12日(1).docx》](https://chatgpt.com/library?file_id=libfile_51b9f95bb66c8191bb05cf99da947192&account_id=personal)454段，文档标记16:01—17:30，正文相对时间00:04—01:28:46；另核[录音audio-file (56).m4a](https://chatgpt.com/library?file_id=libfile_f25ca55052ac819184513e8e5688c30b&account_id=personal)时长88分48秒。**本轮以完整转写核对会议内容，未独立听核音频。** 下列时间戳均为转写相对时间，自动转写中的姓名、英文缩写和示例数字不直接升级为正式字典或规则。

同时完整核对[《回复：Sales Forecast User Requirements Discovery Meeting 7---Meeting Minutes(1).msg》](https://chatgpt.com/library?file_id=libfile_5262995f88a4819194e439b22f8f3a5b&account_id=personal)本封英文纪要及内嵌中文《CTF财务需求调研2026-11-12.docx》。赵秋红Qiuhong Zhao于**11月12日23:46:01（北京时间／香港时间）**发送，邮件Header与MAPI提交时间一致；11月13日文件保存时间不是发送时间。邮件／旧邀请标会议16:00—17:30，录音文档从16:01起，不据此建立第二场会议。引用链是10月30日旧邀请，不是新增会后决定。

两种语言是**同一供应商的会后整理，不能算两次独立业务确认**。邮件请收件人审阅、补充与更正，未有签收或批准回执。中文附件列10项待确认、9项行动；第9项负责人为空，不擅自补成已确认Owner。中文参会名单列Ivy，英文未列，原转写提及其前一日意见不足以核实本场出席，因此不新增11月12日Ivy实际参会事实；11月11日已有参会证据继续保留。

**本节补录11月12日业务讨论，不回滚11月13日后续进展。** As-Is／I-O／人工规则“初稿已完成待审核”、11月20日调研阶段汇报、营销BP访谈计划、临时柜数据治理、库存与无约束需求边界，以及三供应商筹备的最新状态，继续以本文件11月13日专节为准。11月12日所说“明天”指11月13日，不能在本次吸收时重新变成11月14日行动。

### 编制逻辑：版本迭代、全国目标与区域承诺须分开

09:19—10:52，Anita说明现行预测从前一版迭代，并非每轮从零开始；年度预算通常参考本年度9+3等当时最新Actual＋Forecast，再叠加下一年度经营计划。**这是编制方法，不能写成11月12日已取得九个月Actual，或AI必须只复制上一版而不重跑模型。**

41:30—45:42进一步说明正在变化的年度流程：去年先将内地总体目标分至区域，再由区域安排开关店、翻新及经营举措；今年先有全国方向／目标，但暂不直接分派各区域增长数，由区域结合城市历史、门店计划等自下而上提出方案，再与商品、营销、会员等跨部门计划汇合并同管理层沟通。**“不给区域目标”不等于没有全国目标。** 6%为会上举例，“约两周后向CEO首轮汇报”为当时计划，无批准或已举行证据。11月10日FY28向上汇总方向得到细化，仍未冻结全流程；每轮预算／滚测最终需与市场达成承诺，不能称为财务单方面预测。

### 新店与占位计划：先参照、再细化，不能把BD状态当固定概率

| 事项 | 11月12日说明与使用边界 |
|---|---|
| 新店计划资料与BD | 10:19—14:31：门店管理科收地区计划，包含城市、商圈、计划开业时间、店形象、面积等；已获BD批准的，可取BD中的分月RSV作为现行财务新店计划输入。BD也看楼层及相似门店。**这是人工现状，不是AI必须直接采用BD目标、不作独立估计的设计决定。** |
| 相似店逐级退让 | 12:30—15:49、31:17—33:37：先找本城市及相近商圈体量、形象、面积、开业月份的组合；不足时扩至相似城市级别或其他可比店，再减少匹配维度，最后考虑区域／已知属性平均。业务强调组合相似度，不是只以一个字段排序；没有固定权重、唯一优先级序列、自动降维阈值或最低样本数。 |
| Placeholder存在 | 16:44—17:56：远期计划可能只有地区／城市及拟开数量，具体位置甚至店形象尚未落实，随滚测补全。16:44关于取均值的句子有转写否定歧义，结合33:07明确的逐级退让方向保留，**不固化为所有占位店一律使用全局平均**。Placeholder、具体计划店和正式行号主数据应区分，具体编号及转实店映射未定。 |
| BD状态与RSV | 18:35—22:18：已审批、待申请、延期等状态记录计划进展，计划清单中的店原则上均需有RSV预估；不同信息完整度可能影响测算方法。Sampson提出可信度／状态与预估关系的问题，尚未形成概率权重或状态过滤公式。讨论中“主数据已有预估”当场被纠正：未开业计划店不一定已录入门店主数据，不能宣布全部输入已在系统。 |
| 计划会变动 | 21:36—25:34：已审批可能延期，待申请的项目也可能替换，清单、时间和店形象组合每月变化，即便计划数量相同，RSV也会不同。不能由“待申请”推定某一具体店保证开业。145家、Luxury十家变五家等均为例子，不是承诺或项目覆盖数。 |
| 开店与关店管控不同 | 22:43—25:34：开店清单来自区域／门店管理协调；关店则因RSV损失需与管理层对齐年度控制量，已关／待关池在滚动中协调替换。1000降至750等数字只是机制说明。不能将数量控制等同批准每家关店、给模型设定硬阈值，或据此忽略经营不佳店的实际关闭。 |

**商品结构是新店预测的另一层**（31:17—33:37）：当前财务先取得门店总RSV，再参考区域新店货类平均占比分解；希望AI利用更相似门店学习货类结构，找不到时再退至较粗平均。门店管理资料中的总数与Finance后续货类拆分不同，不应误称BD已给所有货类／Qty／ASP。结构迁移、总体RSV和各货类输出需一致，但最终最细建模层级、匹配算法及校准方式仍待验证；11月13日继续讨论Top-down／Bottom-up和颗粒度取舍的状态保留。

### 爬坡、全年化与季节性不是同一增长来源

26:32—29:28、38:03—41:20：业务先解释全年旺淡季分布，随后明确新店还存在客流、转化、会员积累等成长过程。**季节性影响在日历上的销售分布；爬坡是开业后的成长；全年化是上年只营业部分月份、今年覆盖更多月份。三者要分开，避免重复加增长。** 原话“去年新店、今年次新店”是现行年度分组说明，不能直接替换为每店滚动满12个月的统一模型切换条件。

次新店当前参考同城市／区域历史新店进入下一年度的表现；Anita先说明由财务估算，随后补充曾由区域逐店测算全年增量／销售再收上来。参与方式会随年度流程改变，不能把责任永久写死给门店管理科或总部财务单方。BD Business Case应另取样表穿行，核客流、转化、会员等因素；15%／20%／1.2倍均为举例，不是全国次新店增长参数。新店BD按12个月测算的11月11日明确口径继续保留；财务同店仍按上一完整财年开满判断，模型稳定期需独立验证。

### RSV、Qty与ASP：现行表格公式不等于预测因果顺序

34:20—37:24，Rita纠正供应商对Excel呈现的理解：**现行人工通常先形成RSV，再暂沿用上一版ASP倒推Qty，必要时按金价等手工修改ASP**。表里ASP是公式计算，只说明该表呈现方式，不能倒推出业务先独立预测Qty。Anita说明人工受工作量限制才先保证RSV合理，业务期待AI能利用金价、客流、转化等解释数量和单价，**先预测Qty及ASP，再计算RSV**；供应商称与SOW方向一致，Anita认同。

这比11月11日仅回述POC方法更明确了业务期望，但**不是逐货类算法、Traffic独立预测模型或最终架构已选定**；本轮未重审SOW原条，亦不以口述改变现有输出／验收要求。ASP较稳定、UPT上下约0.1为当时业务经验，不是普适统计规律或可省略建模验证的依据；UPT英文口述有误，不按“per thousand transaction”建立字典。

**准确率的对象必须保留**（47:14—49:00；01:23:48—01:25:13）：Anita说一般月份人工预测偏差约5%以内、11月截至前一天完成度约101%、9月约97%—98%，并明确指整体大盘，未追踪到门店；金价剧烈变化的月份偏差较大。现行门店目标主要由总数向下分配，**不是逐店独立预测后获得95%准确率**；但BD个案及区域次新店测算已有逐店估计，不能概括成当前完全没有门店测算。上述准确度是未经数据复算的业务口述，不是新店回测结果、容差标准或AI验收门槛，也不据“整个周大福”笼统称呼扩成已核全球／多市场覆盖。门店级输出与是否每店独立建模是不同问题。大盘相互抵消的误差不能证明细粒度准确；11月9日粒度／考核点及正式回测待办继续有效。

### 同店基线、一次性事件及业务举措的关系

1. **先清除不应自动重复的一次性影响**（52:33—53:48）：人工识别异常金价事件等，参考正常趋势或此前已量化的事件增量，从用于后续预测的基数中剥离，使其回到正常季节性。事件复盘资料散落在不同位置；不能写成已有统一完整事件库或批准直接删除历史Actual。事件是否一次性、影响量、保留训练特征还是调整基线仍需数据及业务验证。
2. **新品计净增量**（50:08—51:51）：应扣除对老系列的蚕食，关注新品对所属货类的净提升，不把新品总销售全部叠加成新增RSV。当前根据重点系列实际观察、计划体量、发单／铺货判断；40%及四五亿／二十亿是说明例子，没有统一蚕食率或固定类比公式。
3. **常规促销与新增变化分开**（53:55—54:44）：年度重复的三八、七夕等多已反映在日常销售／季节性中，现行人工通常不再给每个常规活动额外加一轮增量。不能解释成营销／折扣对AI无影响或删除Driver；活动力度、期间、覆盖变化仍应单独分析。
4. **战略性新项目需要业务输入**（54:55—58:16）：各部门或项目方提供时点、覆盖门店、预计销售等；信息不全时Finance先测算大致体量、与管理层沟通，并随试点和落地节奏迭代。不是所有项目已获CFO批准或有成熟Business Case。Anita倾向在Submission／Planning Tool录入无法从历史学习的新举措，但**不把“AI只做baseline、所有因子都归PT”升格为最终系统边界**；继续按AI driver／PT adjustment／historical tag逐项对齐，防重复叠加。
5. **库存动作及资源覆盖**（59:14—01:00:59；01:25:13）：回仓、换畅销款等更多是短期经营管理，未听到统一完整年度召回计划；各店获得的系列与库存不同，不能把全国新品增量无差别分给所有店。两周检视、补货一两周及2000／3000店均是口述／例子，不作SLA或覆盖承诺。**11月13日进一步提出未来需求与资源约束处理边界仍待Finance／DSC对齐**，本次不将库存强制设为未来销售预测上限。

### 翻新、关店、转营与调价数据的新澄清

| 事项 | 本次新增事实及保留条件 |
|---|---|
| 翻新资料与销售等级 | 01:01:45—01:03:36：Anita称门店管理有表记录位置、计划翻新、前后形象及停业时长，应与BP走样表；本会未核全量历史齐备。销售等级按上年度实际RSV÷12得到月均再分档，所举50—80万等不是最终等级字典；是否剔除未开满全年／特殊停业仍须核。翻新后参照重在近期表现，3／6／12月取窗没有统一规则。 |
| 调价需求前移 | 01:04:34—01:07:29：调价前销量上升、随后一段回落、再恢复正常，是业务说明的需求前移模式；幅度与当时金价趋势交互。10／11／12月及50%／30%均为例子，不设固定事件窗口或必然增量。分析通常从PBI临时拉取，Working Paper会留存但不统一结构，不能概括成没有任何底稿。 |
| 调价历史已确认有记录，抽取未解决 | 01:07:45—01:08:32先问ICS是否保留变价；**01:13:53—01:14:10 Rita现场反馈逐件可查历史与当前价格，但业务端不能批量导出**。状态从“历史是否存在待查”推进为“业务报告有历史记录、批量抽取方案待解决”，尚未验证字段、全量覆盖或接口。此次讨论的定价商品调价修改牌价，折扣通过开单模式表达；不可推广成计价金牌价不日变。 |
| 关店前预测与清货 | 01:09:30—01:11:54：现行按近期销售正常预测至计划关闭，不另默认持续衰减或关店清仓促销。Anita说明公开政策不允许关店前清货扰动市场价格，按退货结算处理，同时承认以往出现过异常散货；**历史异常不代表政策授权例外，也不应从实际数据中假定不存在**。实际异常需识别，不能生成无条件清仓增量。 |
| 部分月营业天数 | 01:12:34—01:13:32：门店原则上每日营业；关店清单中近期已知记录已有具体日期，另有部分仅列月末，实际哪日关闭尚不清楚。按日期处理部分月是需求方向；最后营业日包含规则、计划未知日期及特殊临停仍需细化。该段不证明所有开店计划也已精确到日，不代表已确认按日均匀折算，也不等于所有历史营业天数、翻新临时位和日数据已完整。 |
| **转营换号不等于真实关店再开新店** | **01:14:30—01:17:20**：直营、寄售、批发间可能转换；行号变更在系统中可能出现一关一开，但实际门店继续经营。现行按既有门店沿用原行号历史预测，并把RSV从原店属性转移至新店属性，避免虚增开／关店数量或再按新店初始化。转营本身对RSV影响不大为该场业务判断，不扩成所有转型永远零影响；经营属性变化的REV推导另按既有规则。新旧行号映射及标签取数待核；“传承合并”表名含义本次仍未答清。 |

### 人工调整及PT未就绪／故障的备用路径

01:18:04—01:23:10确认人工判断仍需保留，先覆盖核心主要场景；这不是允许核心范围任意削减或放弃以后扩展。

- Sampson明确提出两类备用情形：**AI SF先上线而PT Phase 2未就绪，以及PT故障／网络问题不能操作**，AI SF应有可用调整路径。应在一个入口调整，不能两边重复改同一数。
- Xin Hong回应，前期可沿用销售预测侧原有手工导入／操作方案，PT集成就绪后仍以PT为主要输入、自动对接；其“已有SOW条款”是会中陈述，本轮未重核合同原文。**这是对备用能力的承接，不是长期Excel上传链、全量双向编辑或具体接口设计已经签收**；须与Ivy11月9日减少重复人工、数字化输入的要求一并落实。
- 供应商追问故障期间在AI端调整、PT缺少记录时如何补回。Xin Hong认为PT故障恢复后的补全由PT侧处理，不能据此当作已经确定具体执行人、自动回写、完整审计链或AI供应商不承担任何跨系统配合。恢复后的版本一致性、回补方式、校验、重复叠加防护及RACI仍需三方设计。

这些是11月12日新增的明确应用场景和回应；11月13日接口清单及三供应商准备安排继续有效，SF002“会议已举行且集成一致后才签收”的前置未满足，不由本次财务访谈代替。

### 调研行动及后续使用边界

| 行动 | 本次责任与状态 |
|---|---|
| 识别输入Owner、安排专题 | 02:48—08:11：供应商已汇集来源表，但关键BP与字段信息不足。Anita要求先找业财BP，财务无法解答再找业务部门，区域财务放后续。拟11月13日讨论营销日历、促销／折扣及激励，具体对接人由财务协调；11月13日周会仍按下午拟访谈记录，未据日期自动标完成。 |
| BD／新店样本穿行 | 27:31—30:35、38:49—41:20：取得BD Business Case及相关BP说明，核参照门店、成长因子、年度分组与分月曲线；次新店同时核区域／Finance实际测算，不全部交门店管理。 |
| 门店生命周期及历史数据 | 门店管理／BP核翻新起止、前后形象、营业天数、转营新旧行号及特殊表名；实际字段、全量历史与旧计划快照继续待取得。11月13日临时柜历史治理安排优先沿用。 |
| 价格历史抽取 | Rita已反馈逐件可查，后续由相应源系统／数据团队与供应商核批量读取及历史留存，需保留变价前后而非只取现价；未给确定接口Owner／日期或数据就绪回执。 |
| 核心调整及备用／恢复流程 | 三方明确核心调整、唯一编辑入口、PT错期／故障时AI操作及恢复后补全，不能只把它列为What-if分析；具体权限、版本和联动待设计。 |
| 远程会议有效参与 | 01:26:13—01:28:43有明确回音反馈，影响线上人员发言；承接下次使用会议室设备并改进收音。记录为会议执行问题，不归因为某人的固定能力，也不推定前六场均无法参与；次日周会参加回应不直接当实际出席证明。 |

后续整理须继续区分现行人工方法、业务对AI的期望、供应商候选算法及待验证数据；本轮未关闭门店粒度／准确率、18个月场景、同店完整规则、高珠ASP／Listing Price及币种、未来Discount可得性或三系统接口待办。

### 供应商会后纪要的交叉复核结论

| 供应商条目 | 吸收结论与应修订内容 |
|---|---|
| §7.1计算链 | 中英文均串联“金价／经营Driver→客流→转化→Quantity→ASP→RSV”。原话支持数量与单价共同形成RSV，**应按RSV＝Qty×ASP理解，不能固化Qty→ASP因果链**；Driver、数量与单价的具体建模仍待验证。 |
| §5.3调价历史待确认 | 保留字段／全量历史／抽取可用性待核，但须加上01:13:53—01:14:10现场反馈：历史及当前价格可逐件查询、业务端暂不能导出。不得把已得到的口头进展全部退回“是否存在待确认”。 |
| §6.2关店前清货 | “通常不会统一安排／特殊市场例外”弱化了原话的政策边界。应明确公开政策不允许清货扰动市场价格，历史异常不等于获批例外促销；预测按近期正常销售，未形成统一衰减或清仓增量规则。 |
| §6.3转营及§7.2准确率 | 供应商已正确区分转营换号与真实开关店，也保留整体正常月约5%偏差不代表单店精度。这两点继续采用，补充转营沿用历史、按经营属性迁移RSV及未持续跟踪逐店误差的原话。 |
| §3.2次新转成熟、§7.3门店分配 | 模型何时转成熟可待研究，但不能撤销11月11日已经说明的财务同店原则。门店库存差异是重要场景，不据“改善分配”认定AI只做总量分摊，也不认定未来无约束需求必须被库存封顶；以11月13日颗粒度及业务目标对齐为后续状态。 |
| §8.2阶段一及§8.3跨系统调整 | 优先核心场景有口头支持，不能据此增删既有SOW范围，也不能误写为PT Phase 1批准新增功能。PT未就绪／故障时AI备用调整的需求应保留，并补录PT侧手工补全故障期记录的口头意见；入口、恢复、同步及版本责任尚未完整确认。 |

供应商§5.2改变调价月份顺序作为例子，不当作已批准真实调价安排。新店BD的12个月测算口径不缩短AI SF既有18个月输出要求。需求数据、Owner、时间及“阶段性共识”均须按上文来源和状态使用，供应商书面整理不构成需求签收、模型验收或接口已落地的证据。

前版记录：版本：v59 · 2026-11-13。修订：吸收AI SF第二周周会，更新调研交付状态、11月20日阶段汇报、数据责任和预测业务待确认事项。此前修订：合并11月12日Claude完整／外发导出及67份拆分记忆，核对11月12日PT regroup原邮件，补充UAT准备、历史数、圣诞支援及三供应商安排；保留原始证据优先、全部待确认状态和其他项目内容。

## AI SF 第二周周会进展及业务调研要求（2026年11月13日）

依据11月13日11:29—12:23的自动转写，时间戳均为会议相对时间。音频约54分38秒，本轮以转写核对内容，音频未独立听核。技术负责人的姓名转写不一致，按角色记录。 [会议转写](https://chatgpt.com/library?file_id=libfile_d8e92bbe522c8191810d3e60e8a8ff06&account_id=personal) · [录音](https://chatgpt.com/library?file_id=libfile_2bc5ae28795c819192488b9b4c0d1fcb&account_id=personal)

### 交付状态及阶段汇报

- **As-Is、输入输出、人工规则按初稿待审核跟进。** 戴婷称已初步理解总部财务年、季、月、周的核心流程及输入输出，材料仍在内部整理与复核，韩慧报月／周细节仍在推进。Sampson要求供应商内部完成初稿时标为“已完成待审核”，待业务及财务双方对齐后才标交付完成。周会按模块列原计划、实际覆盖、进度偏差和遗留问题。供应商口头判断整体按计划，完成率待补（06:08—14:58）。
- **11月20日以调研阶段汇报为主。** 戴婷主讲业务理解、覆盖缺口及待反馈问题，可附初步洞察或简要建议。Sampson建议11月17日发思路、18日发框架、19日按反馈细化，供20日前审核，逐日提交时间待供应商确认。供应商原先理解需介绍初步解决方案，会上已澄清汇报目标（33:15—39:20）。
- 供应商计划11月16日出第二周调研总结。11月13日下午拟与营销业财BP了解营销日历、促销及折扣，后续拟约商品／调价、新系列、开关店、转营与翻新等访谈。访谈落实、材料流转、What-if细化及12月并行蓝图均继续按计划跟进（04:20—05:22、14:58—21:56、27:05—30:16）。

### 业务逻辑增量

| 事项 | 当前口径及待验证问题 | 转写时间 |
|---|---|---|
| 门店事件的业务决策与财务测算 | 向BD核实事件触发、计划调整及业务管控，向业财BP了解事件既定后如何估算RSV。先访谈BP，再带具体问题找BD。Finance判断模型是否需要覆盖触发或管控逻辑，纳入范围仍待确认。关店数量为讨论示例。 | 15:23—21:56 |
| 转营及翻新 | 门店专题加上加盟／自营间转营，核实对REV及零售／批发利润的影响。转营与物理移位分别记录。翻新按BD提出的原位、移位、扩位核实，财务口语“大小翻新”定义待对齐。三年周期是会上口述，正式规则向BD核实。 | 27:05—30:13 |
| 翻新期间临时摊位 | 先由Xin Hong协调门店历史数据源和治理负责人，与供应商技术团队核实临时柜标签、数据治理及适用规则，再决定历史营业天数与销售如何归属。供应商关于清洗难以完全处理的判断待专家验证。 | 39:20—40:47 |
| 模型起点与最细颗粒度 | 供应商暂倾向门店起算、逐层汇总至区域和中国。该组织路径与商品起算的路径须分别评估。韩慧、戴婷带回与Rita、Sampson及Finance对齐Top-down／Bottom-up、最细层级与准确率取舍，模型选型待确认。现有SOW输出要求另行对照。 | 43:01—44:58、49:46—50:34 |
| 历史供货影响与未来需求 | 评估寄售等场景下历史货品不足是否压低实际销售，以及能否用数据验证并修正。会上提出财务销售预测先反映市场需求，供MFP制定参考，资源限制在后续规划环节处理。拟请孙方雨介绍DSC既有组货与销售逻辑，再由供应商和Finance澄清历史修正及未来受限／不受限需求的适用边界。方法、数据和建模责任均待确认。 | 42:01—48:37 |

### 数据及项目跟进

| 行动 | 牵头与状态 |
|---|---|
| 接口清单及三供应商会议准备 | 供应商技术团队优先梳理初版数据源及接口清单，目标11月16日所在周末前后，会上提到20日／22日，具体交付日待对齐。Xin Hong与孙方雨先核内部数据需求、接口与议题，再开展三供应商沟通。11月13日周会沿用12月初计划，11月12日邮件暂列12月3—4日且Novus表示可参加，正式日期及全体确认待落实（27:05—32:06、47:01—48:37）。 |
| 数据访问及解释 | 据供应商口述，o9堡垒机审批于11月12日下午完成。Xin Hong按表对接ICC源系统负责人／数据治理专家，与技术团队共同取数和核口径，涉及o9、ICS、EAS等，专家沟通纳入周报。逐表可访问性、字段及历史数据就绪状态待验证（22:23—26:36、41:07—41:47）。 |
| POC反馈与模型方向 | 供应商称已提交POC精度，拟下周由ICC协调CTF相关方反馈表现及改进点，讨论调研所得信息如何进入模型。指标结果、正式反馈及验收状态待核。接口清单及POC两项在计划中补CTF ICC接口人，会议建议Xin Hong或孙方雨参与，逐项责任待对齐（30:27—33:12）。 |
| 技术问题推进顺序 | 优先接口清单，再处理数据访问和翻新标签。组货与销售议题先与戴婷、Finance对齐，结合DSC已有实践。供应商提前给Xin Hong资源需求，逐项约对应专家（47:01—49:42）。 |
| 周会覆盖与跨地协调 | 赵秋红与Xin Hong、PMO提前对齐代会及通知、里程碑与资源，维持财务及技术负责人的有效覆盖。供应商提前发资源请求，ICC表示下周可协调支持（50:43—54:01）。 |

## 11月12日Claude导出合并及PT会后邮件核对（2026年11月13日吸收）

### 来源、覆盖与证据优先级

本轮完整核对[完整版导出](https://chatgpt.com/library?file_id=libfile_08315dbf16308191b63864de904b366f&account_id=personal)、[外发版导出](https://chatgpt.com/library?file_id=libfile_3c8ab73d203c8191b4144faf95912e8b&account_id=personal)和[拆分文件包](https://chatgpt.com/library?file_id=libfile_a4ac596945748191997f52cc1e16b5b5&account_id=personal)。文件包含67份记忆（账号级36、项目级31），另有README、manifest及Part C／D。67份记忆和两个extras的全文均与完整版对应内容一致；分区全文复核后，与本文件v57及已核原件增量比较，不将完整版、外发版和ZIP计为三份独立确认。

导出为截至11月12日的二次记忆汇编，`[stated]`标签不等于本轮独立核实原始发言。Part C是6个项目、项目外对话、22个Artifact及6项旧定时任务的清单，Part D是任务配置文本；不含完整对话、上传原件、Artifact正文或Obsidian／Linear原文。本轮没有据链接声称读过这些未附原件，也没有执行嵌入的旧任务、更新tracker或日历。

外发版为66份记忆：删去FY28预算指引整份文件及Yetta相应条目、内地财务日报10月11日经营快照、PT账户结构章节，并替换邮箱。**删减只说明该版本做过这些处理，不表示其余内部项目／人员／商业信息已获外发授权，也不据此从内部共享记忆删除既有事实。** 已有FY28受限分发要求继续保留。

### 11月12日PT regroup：原始会后邮件确认的进展

为核实导出中主要新增内容，另完整读取[Vivian会后邮件《CTF Planning Tool - regroup before UAT / timeline & status update / support in Dec》](https://chatgpt.com/library?file_id=libfile_71b0e0797be48191ab206b1b22cc8ef1&account_id=personal)。会议邀请为11月12日10:00—11:00；正文为Vivian向Andy、Dennis、Sampson、Ivy发出的会后要点。以下采用该原邮件，优先于导出概括；“下周一／下周五”按该会议日期对应11月16日／20日，不使用旧循环邀请头中的6月22日推算。

| 事项 | 邮件记录及当前采用方式 | 待办／不能推定的结果 |
|---|---|---|
| UAT方法与脚本 | Ivy重申模块功能测试之外必须有端到端场景，例如A／B上传→C合并→A重提；Dennis须确保脚本覆盖。 | 既有v2.1场景和11月12日后续数据口径继续适用；要求写入脚本不等于脚本已交付或测试通过。 |
| CAPEX测试与准备 | 邮件已经记录此前CAPEX UAT遇到连接及测试人不熟悉模板的问题；弱会议室Wi-Fi只是可能原因，Tang Jin Ke表示12日早上连接正常。 | 原议程标CAPEX UAT为11月10日，而会后正文写“yesterday’s UAT”；不擅定为同一场或将具体日期矛盾抹去。可确认已有测试反馈，不能认定全项通过、根因已证实或缺陷已关闭。 |
| 测试人预备与Phase 2参与 | 为未参加前期demo／设计讨论者安排下周一11月16日pre-UAT，测试人事先阅读说明；Phase 2设计阶段需工作团队参与，demo阶段邀请Finance team leads提出意见。 | 11月16日补课不取代已通知的11月17日正式培训；参会名单及实际完成另取证，不据此认定Phase 2已批准启动。 |
| 时间表 | Dennis、Andy当时认为没有重大进度风险；计划下周开始三周UAT，CAPEX相对计划提前。 | 属供应商当时判断，不代表全部就绪或风险清零；12月21日目标上线及现行0／0／3门槛、培训／授权等条件不变。 |
| Modelling／Demo签收 | Vivian正在完成最终审阅，表示当周末前签收。 | 更新了目标，但本轮仍未取得签收结果；11月5日Campaign、Special Event和Group Backoffice等前置修改不能自动关闭。 |
| 圣诞支援 | FP&A可能在2027年1月4日前开始上传，Novus须确认圣诞期间两周的支援人员姓名。 | 人员、覆盖日期／时段及实际支援安排仍待Novus回复，不写已落实。 |
| Dry run | 提议12月18日后使用FY27 9+3；Vivian、Sampson与Dennis再对齐，并安排FP&A在12月21日当周dry run。 | 数据准备、具体场次及完成结果待证据；dry run、12月21日上线目标与上线后parallel run是不同事项，不能互相替代或据此推断上线日期改变。 |
| FY26历史数 | BS、CF已交Novus用于上传；P&L、Inventory计划当周五11月13日前交。 | “已交付用于上传”不是“已上传／已勾稽”；其余资料到达截止日也不能自动记已交。 |
| FY27 9+3实际化 | Actuals上传到“Actual”平台，由Tool配置哪些月份取Actual、哪些保留Budget／Forecast。 | 原邮件称platform，导出称version；具体配置／版本对象、cut-off及是否需额外重提仍须验证，不据该原则答复推定数据已加载或全部联动完成。 |
| Scorecard复核 | Sampson安排下周五11月20日上午短会，拟参与者为Aaron、Yetta、Frank、Ivy、Vivian、Sampson、Dennis、Issac。 | 这是安排动作，未见正式会邀、会议已举行或Scorecard已获接受。 |
| UAT regroup／parallel run | Vivian已安排下周五11月20日UAT regroup；根据下周UAT反馈及结果判断上线后是否需要FP&A parallel run。 | 不把安排记成已举行；是否并行、范围、时长及退出条件仍未批准。 |

### 三供应商会：Novus可参加，完整安排与商业确认仍待闭环

11月12日原邮件将12月3—4日列为暂定窗口，**Novus表示可以参加**。这比11月11日内部提议多了一个供应商的可参加确认，仍不是所有供应商、地点／方式和正式会邀都已落实。Sampson须向其他供应商确认线上或现场；现场则进一步明确上海或深圳。沿用Jia Chang的数据流图作为起点，CTF提前提供议题及目标；该称呼不单凭邮件扩展为已核中文身份或总架构Owner。

- Andy须提供覆盖预期工作、交付和收费的报价，邮件列总额HKD40K；尚未见报价已出、合同／采购批准、付款或工作交付证据。
- 提议用0.5天为单位的timesheet，涵盖准备、参会和会后交付；Vivian与ICC对齐该方式。不是已批准计费规则、固定工日数或全套实施集成包。
- 继续以11月11日已核范围／流程／I/O、颗粒度与接口、定义、版本、Lead time及时间表议题筹备。AI SF／BI／PT路线、门店目标来源及总体架构统筹仍未定；不扩张PT Phase 1的外部集成范围。
- 三供应商正式集成会尚无已举行证据，流程／字典未三方签认，SF002需求签收前置仍未满足。

### 导出的新增线索与不能覆盖原始讨论的部分

来源主要为`projects/02_Planning_Tool/areas/planning-tool-uat-golive.md`第132—138行。下表均保留为导出线索；未附原准备表、配置记录或下午讨论原件，不能提升为已验证状态。

| 线索 | 保留方式与优先证据 |
|---|---|
| 双语导入模板 | 摘要记字段名及日期格式随界面语言不同，Sampson需预试两种语言的上传／下载；`09012026`／`20260901`仅原摘要示例，不能固化为通用日期解析规则或判定系统缺陷。 |
| 固定数据抽样 | 摘要写CN East、3—4货类等固定切片，且写Apr—Jun 2026。已核11月12日后续转写的最终讨论倾向E2E保留全地区／全货类，以缩短月份控制数据量，故**不采用固定切片为全体E2E已定范围**；三个月／一季度及6+6为已核方向，具体月份待准备表核实，不将讨论方向升级为正式批准的数据包。功能测试可按既有指导抽样。 |
| 库存讨论 | 摘要记与Elsie／Vicky／Dennis讨论FY26库存按CN／HKMO市场层、已含调整及拨备；集团调整＝集团总额−市场汇总，不按地点拆；计划库存按店／仓／电商；下载014 Inventory、016 OTB模板。其“loaded”只作摘要陈述，未独立核验上传、输入Level或权限，不能据此关闭当前库存准备待办。 |
| 库存周转 | 摘要仍将集团COGS是否包含金价波动标为open，继续待业务确认；不自行套用为当前系统公式或改变DSC周转口径。 |
| 组织历史与姓名 | 摘要称CN Backoffice从FY28移出、Arthur缺席11月16日，较已核转写更确定；历史FY26／FY27重述及具体生效处理仍未定，“Alpha”等姓名仍待核，不用二次摘要解除这些限制。 |
| OTB支援 | 摘要提Elsie作为OTB backup，可保留为待核参会安排；不把对Lu Zhuojun出席频率的概括写为个人固定特征或职责转移。 |

### 其他项目复核、偏好与旧任务索引

AI SF 11月11日Meeting 6、赵秋红11月9日回复Ivy、第六次DSC SteerCo、11月9日库存回测和海外协调等已由本文件既有专节覆盖，分别保留原件核对与二次摘要的来源等级；其中11月9日DSC回测／海外协调仍为导出二次摘要。本轮不重复建立需求或将旧状态回滚。重点保留以下限制：

- AI SF同店按上一完整财年开满、翻新不自动取消资格；导出“开业两年以上”不替代该定义。Anita的营销／员工激励优先级建议不泛化为全部加盟商激励；挂牌价>100K、已售ASP>100K及供应商英文新增RMB仍分开核实。折扣率与金额公式的基础和单位仍待核，不因摘要称等价就视为已定。
- DSC原SteerCo中MEIO在全项目Phase 2；导出将其放入Phase 3的概括不采用。六类Dashboard未由原PPT逐项承诺为“前三Rel1、后三Rel2”，不新增该精确交付映射。11月13日签收、19日Go／No-Go及30日上线仍是目标／计划，未新增回测通过、问题关闭或批准证据。
- PT继续用v2.1、每模块Low≤3、100K新要求、首个Forecast月手工Currency realignment等既有口径；旧75项／Low<3／200K／自动调整不可回滚当前要求。Karen评审1月8日的后续记录仍待原会邀核，不恢复旧1月11日。现行周报母版、人员已核名字及FY28逐币种方向限制优先于较旧摘要。

可复用的小增量：

1. `projects/04_Project_Connections/people/qiuhong.md`记11月11日通过秋红联系Jiachen的联络路径。该片段未给具体回复／交付，作为联系人线索，不证明联系动作已完成或为Jiachen新增集成责任。
2. 项目01偏好文件记用户于11月11日重申：**交付物可下载、在线文档同时提供Word的要求适用于所有项目及未来需求**。这延续既有交付偏好，不将本次记忆合并扩为另做报告。
3. 账号角色文件及Part D2补充Sampson每日疑问清单：汇集五个入口里本人明确不理解的问题，参照Elsie清单格式；他人open item、普通整理／翻译请求不自动算个人疑问。已有可靠解释但尚未表示理解仍“待确认理解”，本人明确理解后才“已弄清”。17:30为旧导出安排，不表示本轮建立或更新任务。
4. Part D1保留需求登记方法的线索：稳定编号、同一事项更新原行、区分需求与纯会务／助手建议；PT Phase 1内缺陷及用例不自动列Phase 2，仅明确推迟或未来能力要求按证据区分p2／beyond／tbc，均不等于范围批准。业务逻辑记录区分SOW、业务要求、现行做法、待确认及待核。此为既有流程索引，不将其字段／编号自动映射覆盖当前tracker。
5. Part D3延续Elsie事项一事一行、不自行关闭、每次提供Excel；D5延续中英周报一致、保护已定稿周中内容；D6只做可观察工作行为分析，区分事实与推测。Part D4里的政策日期及支持地区是旧任务基线，未做现时核验，不当当前政策事实或账号状态判断。

Part C记6个旧任务的北京时间安排分别为每日17:07需求、17:30疑问、17:47 Elsie、20:47合规，以及周五11:40周报、17:50协作观察。其“启用／运行成功”均为导出当时的自述快照，不是本轮实时任务检查。账号清单中的私有链接及全部旧任务配置保留在源文件作为后续检索线索；本轮仅更新本共享工作记忆。

## Planning Tool层级图补充核对（2026年11月12日）

来源：[本次层级图《图像 (5).png》](https://chatgpt.com/library?file_id=libfile_d28a77cc03ac8191a916314376ca9275&account_id=personal)。已逐区检查，并与项目内既有高清《Level Hierarchy.png》（原文件引用`file_00000000d08881f7b3bee0967062b140`）交叉核对。两图的布局、节点、连线及标记一致，**可作为同源图的缩略展示，不计作第二次独立业务确认**；不是逐字节相同的文件。本次图为2047×401，原图7275×1425，细小标签以对应高清区域辅助核实。图中未标业务日期或批准版本，11月12日仅为本次收录日期。

### 图示结构的复用要点

已记录的主结构仍为**Group→CN／HKMO／Other**；左侧标Group／Market／Segment／BU／Entity，底部为Cost Centers(Store level)。图示混合市场、业务、品牌及后台分类；“Entity”层级标签不证明每个节点都是法定实体。没有实际成本中心编码、唯一Level ID、完整Parent清单或各节点输入权限，不直接用图生成已确认主数据。

以下将容易混淆的细分关系明确保留，均指**这张参考图中的父子关系**，不是当前配置完成证明：

| 分支 | 图中关系及使用限制 |
|---|---|
| CN | CN下有CN Mkt、HOF(CN)、SCM(CN)、Elim(CN)。CN Mkt下的Backoffice与Offline Jew.下的Retail Backoffice是不同节点；Retail及Retail Backoffice各保留East／West／North／South／Mono。Wholesales下图示HJ，不能据图取消11月12日另述的CN ex HJ上传及抵销核对。 |
| HK Mkt | 下有Offline Jew.、E-comm、Market Elim；Offline Jew.下有Retail、Retail Backoffice、Wholesales及Warehouse(Inventory)。Retail Backoffice下列District Director、District Manager、HKM Watch；Wholesales下标签为“HKM excl. HOF SG&A”。这是原图标签，不单凭名称推导当前交易或费用归属。 |
| Intl. Mkt现有分支 | Offline Jew.下有Retail、Retail Backoffice、Wholesales、Warehouse(Inventory)；Retail下有Direct Retail／MSA；Wholesales下有Travel Retail／Franchise／Back Office／Mono。该归属按图保留，不擅自改成另一套渠道分类；图亦有E-comm分支。 |
| Intl. Mkt未来分支 | 紫色星标旁为红框“Future Phase US/TW…”，其下有Offline Jew.／E-comm及类似经营模式细分。**星标及红框在既有原图中已存在，不是本次新增指示。** 不能据此认定新国家已批准上线、当前Phase 1已逐国拆分或Phase 2交付日已确认。 |
| HOF | CN为HOF Wholesales及HOF CN Elim；HKMO的HOF(HQ/US/TW)分Retail、Retail Backoffice、Wholesales及Backoffice(HQ)，图示TW零售／零售后台、US／TW／HK／Intl批发及TW／HK／Intl抵销。黄色说明指出HOF抵销用于REV／RSV／COGS，避免与零售重复；未给出实际抵销金额、输入责任或完整计算方法。 |
| Other | Group Enzo下为CN Enzo及CN Enzo Elim；Group Mono下为CN Mono／CN Mono Elim／Intl Mono／Intl Mono Elim；Group Production下为Production及Product Elim。不可将品牌原值、抵销行和父级净额混为同一个“品牌总额”，也不能把全部Other节点理解为一类零售市场。 |

灰色框中的Elim是各自层级的抵销节点，不能把Market Elim、HOF Elim、CN／HKMO Elim及品牌Elim互换。红色边框或星标没有附“已完成／已批准”的图例，不据颜色确定交付或UAT状态。

### 与11月5日要求及11月12日讨论的差异

1. **CN Group Backoffice**：图仍把Backoffice放在CN Mkt内，未显示Group Backoffice(CN)；HKMO仍写未加(HK)后缀的Group Backoffice。11月5日新增要求及11月12日Vivian在屏幕说明CN Backoffice已拉出的证据继续保留。此旧图不能反向证明变更被取消或尚未发生，也不能证明历史数据已迁移／重述。
2. **地区Mono与品牌Mono分开**：图中两组CN地区仍各有Mono，不覆盖11月12日“并回四区、避免继续填旧独立地区节点”的指导；Other中的Group Mono／CN Mono／Intl Mono为品牌视图，不能因地区并区而一并删除。FY26／FY27历史处理仍待业务确认。
3. **库存节点不等于可用输入入口**：图有CN／HK／Intl的Warehouse(Inventory)，SCM下亦有PSC及Raw Materials，但不能由名称确定店铺、中转仓、成品、原料和集团库存各在哪里录入。11月12日请Sampson向Dennis核输入页、Level及可编辑权限的待办未关闭。
4. **HOF／SCM抵销仍待落实**：图解释了为什么需要抵销及可能放置的位置，未解决11月12日提出的独立品牌预算与市场数据重复、完整HOF总额如何提取、SCM各层抵销如何填报。继续由Vivian与Ivy／Elsie对齐，再落实上传指引和UAT；不能从“有抵销节点”跳到“抵销业务规则已确认”。

后续讲解、映射及UAT准备可用此图定位层级，但执行口径优先采用最新已明确的会议／邮件要求，并核实际系统。本次仅补充图片来源、细分关系和版本差异，未修改结构图、Level主数据、Actual、UAT清单或其他项目记录。



前版记录：版本：v56 · 2026-11-12。修订：吸收11月12日Vivian关于UAT准备、完整地区／货类勾稽、三个月数据、FY26及SSSG上线资料、历史重分类、抵销与库存上传的指导；保留模拟测试与真实数据准备的区别、未决责任和全部其他项目历史。

## Planning Tool UAT准备与数据上传口径（2026年11月12日Vivian讨论）

### 来源及当前结论

已完整读取[《智能纪要：Planning Tool UAT Discussion 2026年11月12日》](https://chatgpt.com/library?file_id=libfile_e0e70420a74c8191b27c0d6641252c4d&account_id=personal)的112段正文／转写，文件标注12:29—13:47，最后发言时间戳01:17:30；配套[audio-file (53).m4a](https://chatgpt.com/library?file_id=libfile_55488cce0aa88191b8f4f2c35f441326&account_id=personal)时长约77分34秒。本轮未独立听辨或重新转写音频，下列时间戳来自DOCX；自动地点、误转专名及断句不作为已核事实。开场称呼和连续对话可支持说话人1为Vivian、说话人2为Sampson，不把其转述当作Ivy／Elsie本人在本场作出的决定。

**本次新增重点是：压缩UAT测试期间，保留端到端所需完整结构和勾稽；把“数据填在哪里、谁负责抵销、怎样与现有Excel核对”落实到测试准备及培训。** 这是Vivian对Sampson测试准备方案的进一步指导，不是UAT已经完成、历史数据已重述、所有Level／公式已配置或正式签收的证据。11月6日v2.1仍为已核场景文件基线；本次补充其数据准备及执行方法，未实际修改该Excel或重新统计场景数。Phase 1独立上传、线下业务计算后重提及已配置公式能力的边界保持有效。

### 测试数据范围：少选月份，不能省掉验证所需的地区和货类

- **用现成底稿提高核对效率**（31:00后—37:22；58:34—01:08:40）：讨论以现有**6+6**数据准备UAT，期间约**三个月／一季度**；53分钟附近曾说“两、三个月，至少一个季度”，其后明确重申只做三个月。具体月份、版本名和最终数据包尚待落实，不扩为全年所有月份必须在UAT前齐备。
- **单模块抽样与E2E区分**（32:23—35:28）：只验证单项功能可选地区／货类；但要测试CN Market Elim，须有相关全部地区的零售数据、批发CN ex HJ／HJ及相应抵销，至少覆盖销售至毛利链条。只选一个地区、却配全额批发数，无法验证完整抵销。
- **货类要求在讨论中有收敛**：33:50一度认为可选两货类，35:28后因Signature Collection横跨货类、Non-collection倒挤及完整P&L勾稽，58:34、01:06:20—01:08:02最终倾向**全地区、全货类，用较短期间减量**。不能把早段“两货类即可”与后段指导并列为同一E2E最终标准。上传现有完整数更便于直接对Excel核RSV、Revenue、COGS、NGP、SG&A／Other Income及NOP；零散造数会增加人工重算负担。
- **各市场仍须验证自身树结构**（50:58后）：CN抵销通过不能证明HK也通过，两者Level树不同；香港也应覆盖对应完整Topline和抵销。不能把一市场功能抽样扩成取消其他市场E2E。
- **先拿实际上传模板再定工作量**（01:16:07—01:17:09）：Sampson向Dennis索取可用的upload template，核对行标题、映射及复制粘贴方法，再确定最快准备路径。Vivian举例若已有对应行标题，映射复制可能只需五分钟；这是条件性估计，非交付时限或实际已验证耗时。

UAT同时让未来填报者亲手走一遍上传、核对与修改，提早暴露上线后“放哪里”的问题。培训听讲不能替代操作，但测试时间与覆盖要平衡；本次未增加正式UAT日数或放宽0／0／3上线门槛。

### FY26 Actual、SSSG和100K测试的不同处理

| 对象及时间戳 | 本次可采用的准备方法 | 上线要求及限制 |
|---|---|---|
| FY26比较数据，38:18—40:29、01:08:02—01:08:40 | UAT前有历史实际数最好，可测上年比较；若来不及，不必阻塞全部UAT，先以Version 1复制Version 2、修改、锁定及差异显示测试比较逻辑。 | **上线前仍要补齐所需历史／上年数据。** 两版本比较通过不能冒称真实FY26来源、映射和上年比较已验证；也不能替代SSSG自己的可比基数。 |
| SSSG月度输入，38:18、40:50—42:33 | 提醒Topline测试者准备本年RSV、基期RSV及对应数量，让系统计算ASP和SSSG；集团过去主要收增长率，不代表地区没有底层基数。若本次拿不到，可提供一组明确的dummy数字测试公式及关联页／P&L百分比显示。 | Dummy只验证功能，不代表真实同店数据完整。Vivian明确请Sampson记下并提前提醒：**上线前须落实本年／基期销售及数量、所需上年比较资料的来源及准备。** 未指定数据交付的确切日期。 |
| SSSG季度／年度，42:52—44:04 | Vivian说明关店自发生月及之后从当期同店及基期可比池剔除，既往月份不回改；例如五月关店不追改四月。季度／年度可比范围需另算，所以页面还设对应期间输入。 | **不能把月度SSSG简单累计，也不能不调整可比池就用月度数机械汇总。** 本轮未给出完整系统公式或所有边界处理；“bimonth”按上下文理解为按月，不记成隔月。既有完整财年同店资格原则不因本段被改写。 |
| 100K补充行，约01:00—01:04 | 现有资料可能没有价带细分，本轮可只填一条100K以上的示例，其余暂假设在以下，验证以下档倒挤及Revenue／COGS补充信息。可故意输入RSV÷Qty实际低于100K的“以上档”数据，观察系统反应并记录。 | 一行示例只为本轮简化，不豁免上线完整数据，不定义币种、恰好100K归属、挂牌价／已售ASP的跨系统口径或验证机制。未证明系统一定拦截、提示或该功能已通过；原100K待确认事项继续保留。 |

SSSG无需为了本轮dummy测试强行与所有现有业务底稿数相等，但其输入、计算结果及关联显示须一致；这不取消原有适用范围与数据合理性检查。FY26实际数也不能为迎合新结构而由Sampson自行重分或替业务批准重述。

### 组织Level与抵销：先明确上传位置，再确认重述及品牌合计

**外部与管理报告分层**（02:41—04:06）：Vivian解释根层CN、HKMO来自外部报告分类，HKMO包含香港及国际；下一层市场、HOF、SCM等用于管理报告。不能把HKMO等同仅香港市场，也不能将两套分类当互不相关的两份数据重复累计。

**Retail／Wholesale内部利润分拆**（07:02—09:45）：本场说明产品由内部批发环节交零售，批发Revenue对应零售COGS，集团合并须抵销内部收入及成本。示例外部售价150、原始成本80，集团毛利仍70；内部转售价未在转写中给出，不补造数字。Sampson提及sell-in／sell-out和加盟是其理解提问，不能据此把本段所有Wholesale都定义成对外加盟销售，亦不能把内部抵销逻辑套到已转移给外部加盟商的交易。

| 结构／重分类事项 | 本场指导及证据状态 | 后续处理 |
|---|---|---|
| CN Monologue并四区，04:06—07:02 | Vivian表示独立地区Monologue应并回四区、不希望用户继续填旧分支；FY26是否已经按此重述尚不清楚，Yetta集团底稿可能仅有Retail／Retail Backoffice而无四区明细。 | 核历史粒度和重述后再处理上传；不要从高层合计臆造地区拆分，也不删除品牌分析所需的其他Mono节点。不能把“地区不独立填Mono”扩为所有系统取消Monologue系列／品牌。 |
| CN批发／HJ及Market Elim，09:45—11:42、33:00—35:28 | Vivian提出四区零售、四区Retail Backoffice、批发CN ex HJ与HJ的输入分工；批发Revenue与零售COGS在Market Elim抵销。她说此处HJ是批发HJ、没有同类抵销，并表示须与Ivy／Elsie对齐。 | 把上述作为本次讨论的路径及待确认口径，不推广为所有HJ永远无需抵销。需要明确每个节点填什么、抵销谁提供及金额对应，不能仅验证总数碰巧相等。 |
| Group Backoffice (CN)，09:45—14分钟附近 | Vivian在屏幕说明当前结构已把CN Backoffice从CN Mkt拉出，回应了11月5日要求的结构方向；但FY26、FY27既有数放旧节点还是新节点、是否重述及何时通知市场均未定。 | 记录“据Vivian屏幕说明已拉出”，不升级为全部Parent／权限／历史迁移已验证。不能直接删除旧Backoffice；Vivian须与Ivy／Elsie对齐重述及通知，避免CN用户以旧目标比较后误认数据缺失。 |
| HK旧金回收，约14—19分钟 | **按Vivian说明**，现有PBI管理报将回收金相关金额抵减COGS，令HKM NGP偏高；拟改归原材料采购；她称外部报告已正确。Ivy拟与HKM管理层TT／Peter讨论重分类。 | 这属于会上报告的业务问题和方向，未独立核会计分录、PBI取数或外报。目前先上传现有FY26数据，待业务明确更改时点／口径后再以调整或重传处理；FY26 Actual／FY27 Forecast影响待定。17:41英文与18:00中文对PBI能否更改表述不一致，技术方式不作定论。Sampson提到“data migration”不等于ICC已接受执行责任。 |
| International，19:00—19:40 | Phase 1暂不按单个国际市场拆分，讨论按现有Retail、Retail Backoffice、eCom、Wholesale及Market Elim上传。 | 当前阶段汇总边界，不取消Phase 2市场／币种细分诉求；实际节点与模板仍需对照。 |
| HOF，19:40—28:01、30:34后 | HOF作为品牌有独立部门填报，但销售／部分成本已嵌在CN、HK等市场P&L；独立HOF数据若再汇总会重复，需同时满足品牌总览和集团抵销后的正确总额。Vivian多次调整思路，明确将与Ivy／Elsie厘清哪里上传什么。 | **没有形成最终HOF上传／抵销公式。** 要分清Retail／Wholesale／Backoffice、CN／HK／国际、抵销前品牌视图与抵销后集团视图，不能简单把HOF父级净额当品牌总额。本场说HOF未安排独立UAT参与组，但HOF合并仍要测，不等于取消范围或新增已确认参会人。 |
| SCM、Other品牌，28:01—30:34 | SCM有CN／HK及抵销，具体Elim位置Vivian仍不确定，需结合Elsie原讨论核实。Enzo／Mono等可能既包含在市场P&L，又需品牌视图。 | 独立录入及配套抵销是待对齐方向；选Enzo或Mono作样本是Sampson提议，不是已定抽样方案，更不取消上线前厘清所有实际路径。 |

以上新结构、重述、重复包含和抵销是不同问题，不能用“系统自动合并”代替业务口径确认。当前未据本会更改任何Actual数、账户、Level树或历史报表。

### 门店、Collection及P&L的具体检查方法

1. **Store Count按经营模式做完整movement**（50:58后—56:57）：自营／批发加盟／寄售之间转换，一边减少、另一边增加，集团总门店数不应因此净增减；真实开店、关店与转营分开。刻意只改一边，查看系统在哪里显示不抵销、能否提示。总表目前不显示Business Model Change的理由是应互抵，但若实际未抵销如何发现仍待测试；不是已决定新增展示行，也未证明自动替用户改平。
2. **Store Concept是期末存量**（56:57—58:34）：Luxury、Fashion等只填对应月末门店数，不要求另填movement；Concept合计应与Store Count期末总数一致。Vivian期望同页显示前表总数、方便核对并提示差异；85对105是错配例子，不是实际门店规模或已通过功能。
3. **Signature Collection依赖完整Topline及公式步骤**（35:28—37:22、58:34—59:58）：系列可能跨多个货类，Non-collection为倒挤。Vivian回忆用户需复制／建立指定公式，方能从Topline更新并计算Non-collection，培训应说明该步骤；实际操作及刷新机制仍向Dennis核实。不能将“应自动重算”改成完全无需设置、全模板自动联动的保证。
4. **Expense Templates与P&L输入分开**（约44—51分钟）：第一天上午另一组的Expense Templates指A&P和Professional Fee明细／汇总模板，不是P&L的SG&A或Revenue／COGS行。P&L输入采用向集团汇报的颗粒度；CN本地明细更多，需先对应到集团行数，不能要求系统照搬所有本地底稿细项。
5. **维度准备仍有缺口**（49—51分钟）：Department、COA及A&P分类／定义仍须提供或核实；成本中心虽已发送／可见，仍要确认用户能找到正确层级，不把公司节点当成本中心；Special Event讨论涉及CTF100。会议未提供完整新选项表，也未推翻原CTF 100／N/A及Campaign要求。
6. **上传单位与展示缩放分开**（01:04:02—01:06:00）：Vivian明确金额按所属币种的**元／基本货币单位（to the dollar）**上传，不预先除以千或百万；这里不是全部改用USD。门店按个，数量讨论亦要求基本单位；报表可显示K／M，数量显示千时应有K标签，ASP按相同缩放基础计算后仍为金额／件。应在培训提醒并用样例核实际模板单位，不能把此话扩为黄金重量一律按件或所有表币种一致。

### Sampson的明确跟进与会议安排

| 跟进 | 已明确的行动及当前状态 |
|---|---|
| 修订UAT准备说明及覆盖表 | 按本次讨论重新看每个板块需增减什么；区分单功能与E2E、A&P／Professional Fee与P&L输入，按约三个月且可对Excel的完整数据设计准备。尚无修订文件或通知已发证据。 |
| 向Dennis取得上传模板 | 先拿实际格式，确认对应行、维度、Level、上传入口及最省时的映射方法；避免要求测试者自行猜测。原场景／脚本责任仍保留，未变成由Sampson替vendor完成全部脚本。 |
| SSSG及FY26上线资料 | 记下并提醒相关地区／Topline测试者准备本年、基期销售和数量、所需上年资料；UAT可用dummy及版本比较先行，上线前真实数据缺口仍须补。Vivian建议周一提前提示；不把本场“下周一training”称呼自动覆盖已明确的11月17日正式线上培训。 |
| 当天维度／库存沟通 | Sampson说已安排**11月12日下午**与Vicky、Dennis讨论所需导入维度，并让Vicky熟悉系统；口述约15:00／15:30不稳定，准确时点以会邀为准。Vivian列可选参加，若无法出席，请Sampson代问；没有该会已举行的证据。Dennis忙时可请实际执行配置／上传的同事参加，提到Fiona，另一人名转写不清，不固化。 |
| 成品库存上传位置 | 问清CN／HK成品库存、店铺库存、仓库库存、集团库存各在哪个输入页及Level；CN warehouse被说明为中转仓，不能直接当所有门店库存位置。末段Vivian在导航中认为找到部分CN／HK入口，但仍有不可输入及集团位置疑问，须与Dennis逐项过。OTB演示仅Raw Material节点可用，不扩大为PSC、Elim或其他节点均能录；报表可见不等于输入页可写。 |
| 库存测试协同 | Sampson当场复述香港Zoe、CN沈娜、Group Vicky；按本次口述分工记录，人员确认／权限及输入范围仍核实。Vivian希望Elsie参与以说明各项业务内容，不宣称她已答应。 |
| 下周一参加安排 | Vivian说**11月16日**一位同事（转写为Alpha，姓名待与会邀核对）应优先Ivy事项，可不参加该次会，Sampson线下另对齐；不自动归为Arthur，也不是免除该同事全部UAT职责。Jay被认为熟悉模板，亦不等于数据准备已完成。 |

开场Sampson口述相关会议已按安排重排，其中下周一一场AI SF相关会议移至中午，转写会议名不清；仅记协调进展，不补造具体时段或改写任何日历。本次不代发通知、不修改日历、UAT／需求追踪Excel、自动任务或系统配置。

### 可复用的底层逻辑

这次指导把UAT从“若干输入框能否操作”推进到“真实填报链能否形成可信管理报表”：用较短期间保留完整数据关系，以现有Excel作预期结果；分别检查内部抵销、品牌重复包含、门店转营与期末数勾稽、期间同店可比池和报表缩放。结构变更必须先确定历史是否重述及比较口径，再说明用户上传位置；未知结果应在测试中显露并登记，不能用临时假数、手工调平或版本比较替代上线数据准备与业务确认。



前版记录：版本：v55 · 2026-11-11。修订：吸收11月11日供应商中英文会后纪要及赵秋红发送邮件，核对同源附件、同店原则、翻新示例用途、激励优先级和高珠英文币种补写；保留数字化输入等待办、三供应商筹备增量及其他项目全部历史。

## AI SF 11月11日供应商会后纪要及邮件：书面承接与口径复核

### 来源、发送时间及同源关系

已完整读取[《CTF财务需求调研会议纪要2026-11-11.docx》](https://chatgpt.com/library?file_id=libfile_55cac4c920608191a15a8ff4929bdd56&account_id=personal)正文及两张表，并核对赵秋红Qiuhong Zhao于**2026年11月11日21:12:43（香港／北京时间）**发送的[《回复：Sales Forecast User Requirements Discovery Meeting 6 -Meeting Minutes》](https://chatgpt.com/library?file_id=libfile_a55080166b4c8191adc4e39f70e07480&account_id=personal)完整英文正文、引用链及两项内嵌附件。发送时间由邮件Header与MAPI提交时间共同核实；邮箱接收／导出时间不当成发送时间。

邮件内嵌中文DOCX与独立上传DOCX逐字节一致；另一附件为供应商签名logo。**两份中文文件是一份证据，英文正文是同一供应商会后整理，不是第二次独立业务确认。** 赵秋红请收件人审阅、补充或纠正，未表示已经获客户签收，也无另行修改模型或批准范围的指示。引文仅为10月30日发出的Meeting 6会邀，不计为另一场11月11日会议或新增业务回复。

邮件列会议10:00—12:00，与旧会邀一致；原始转写文档标注10:01—12:27且末尾仍有超时讨论，故10:00—12:00只按邮件／计划时段记录，不能截掉后段库存、高珠及Store Day等内容。供应商列的参会名单保留为其会后记录，不由收件／抄送名单推定每个人全程出席或认领全部事项。

本轮与已完整读取的[11月11日原始转写](https://chatgpt.com/library?file_id=libfile_96e94caaf018819192b7238b8df54675&account_id=personal)及当前共享记忆交叉核对；未新增独立音频听核。以下时间戳引用该原始转写。

### 供应商纪要的承接与使用状态

供应商《CTF财务需求调研2026-11-11》按门店差异化建模、Driver与输入、营销折扣、金价／调价、客流天气、激励／库存、新品及商品结构七组记录，并列**13项待确认事项、8项后续行动**。正文明确近期六个月特征只是初步框架，文末亦保留15%翻新增幅、7／30天及6／12个月等均为示例、尚未成为正式业务规则的说明。

这份纪要补足供应商已经书面承接“按场景形成方法、补Driver影响路径、研究数据与输入方式、继续专题调研”的证据；**“阶段性共识”标题不代表模型选型、需求范围、优先级、接口或准确率已经签收**。原始转写中的明确澄清继续保留，不因供应商摘要缩写而退回未定或改成相反口径。13／8是文件内清单数量，不是新增需求编号、已完成数或关闭数。

### 交叉复核后必须保留的口径

| 供应商纪要位置 | 复核结论及当前采用口径 |
|---|---|
| §1.5同店：“参考上一财年同期经营状态的思路” | **不足以替代原话。** 原转写01:00:44—01:01:00已明确“上一财年开满完整财年，翻新不会取消同店资格”。上一完整财年不等于仅看上年同期。完整ICC／PBI规则、特殊边界及标签取得仍待核，但该原则已得到业务说明；模型成熟度与财务同店标签分开。 |
| §1.5翻新／经营模式变化可能改branch_code、关联相同ref_branch_code | 保留为待核关系，不能推广成翻新必换号或同地址必共用reference号。48:02—49:33 Rita已纠正Main转Luxury按其理解通常不换行号、寄售转直营可能换号；应将两种变化分开核实。 **后续11月17日iStore中英纪要明确加盟↔直营会改变ref_branch_code、单纯装修／店内位置调整不变；旧“参考号稳定”说法不能用于跨性质历史关联。字段与原行号／根行号对应及实际映射仍待核。** |
| §1.4以停业30天／7天辅助识别翻新 | 纪要虽声明是示例，仍混合了两个用途：22:41是从停业间断推断翻新的候选思路；32:55的大翻新30天、小翻新一周，是已知翻新月份但缺具体时长时的估算举例。**识别事件、估算停业时长、定义大小翻新是不同问题**，不能将7／30天直接配置成统一识别阈值。原记录及临时营业须验证。 |
| §1.3“12个月作为观察新店爬坡的重要参考周期” | 不能把该表述固化为模型训练或观察窗。02:20:39的明确业务事实是**新店BD委员会按12个月测算，财务滚测截至财年末**；其他6／12／18个月属于模型讨论示例。参照店选择、爬坡构造及状态迁移仍待比较。 |
| §6.1、§6.3及“阶段性共识”的库存／激励优先级 | 02:01:49是**Anita建议库存更应Must-have，营销激励／员工激励偏Nice-to-have**；纪要§6.3改写为“员工及加盟商激励”不宜直接当最终分类。“营销激励”不能扩大成全部营销计划／促销，也不能未经确认替换成全部加盟商激励。01:57:10已说明调研标签非最终状态；库存也未确定成为预测硬约束。 |
| §7.2高价货挂牌价及可配置价带 | 纪要开始书面采用10万元以上挂牌价，方向与02:12:52澄清一致，属于供应商承接进展。仍须与11月9日SF001“已售ASP高于100K”直接邮件及PT／DSC需求对齐；字段、币种／税／折扣、恰好100K边界和Tiers未定。不能因会后摘要采用挂牌价就宣称跨系统已统一；需保留02:14:18财务提供现行价带样表、供应商评估组合与样本稀疏性的待办。 |
| 英文邮件§7.2补入“RMB 100,000” | 中文附件及本场原话仅表述10万元，未逐项确定跨市场币种。**将RMB视为供应商英文稿新增限定，待业务确认**，不据此把全部AI／PT／DSC价带统一成人民币。英文§4.1每克金价举例也不能替代集团国际金价每盎司假设的单位与换算定义。价格带“随变化调整”指需支持业务配置，不是模型自行自动调阈值。 |
| §2.2四类数据与减少Excel上传 | 四类是供应商将“可预知／历史／未来计划／未来外部假设”重新编排的整理方式，与Ivy“系统自动填充／人工收集并数字化／假设”的输入来源要求交叉，不是替换原三类或批准新架构。原要求仍是避免FP&A每次运行重复上传历史，并设计人工业务信息数字化进入系统的办法；不能仅以“尽量减少”认定问题解决。 |
| “阶段性共识”保留事件时间及计划版本 | 与11月10日历史预测时点计划快照问题一致，可作为供应商书面整理方向。11月11日转写未逐项确定全部事件版本机制，不能据摘要宣布存储、时间有效性、版本命名及回测接口已批准。实际日期、当时计划和事后Actual继续区分。 |

**其他量化表述不升级为系统参数**：客流约50%／2000—3000家仍是未核概数，原转写有不同估计；1.5倍相对价格虽在纪要称“固定系数作为示例”，只能作为业务解释而非固定公式；每店两次周年庆来自口述现状，未形成审批或活动次数硬约束。正文列的五类门店场景不是最终互斥分类，未单列关店也不取消既有关店预测与邻店承接需求。

### 正式摘要未充分覆盖的事项继续保留

- **Store Day及翻新临时销售**：02:22:27—02:24:18明确需补营业天数，翻新期间可能有临时销售位；起止、日标签、历史完整性仍待门店BP核查，不能一律当翻新全期零销售。
- **关键数据尚未取得齐全**：35:04算法方当时见到的是2025年3月至2026年9月月数据，日级仅见字典；历史翻新、当时所知的未来计划、客流覆盖、重点系列铺货历史等并未证明齐备。供应商会后清单不等于数据交付回执。
- **预测路径和验证边界**：人工RSV先行／ASP倒推Qty与POC中Qty、ASP分开预测的路径仍需比较；不得仅以数量金额一致就替代独立准确性检查。11月10日未来实际Discount在POC／回测中的使用风险、各运行场景18个月适用性及正式验收标准继续未关。
- **AI／PT／DSC责任与输入边界**：金价在哪里维护、What-if作用何处、人工资料数字化入口、Driver配置边界及三系统共同版本均待设计。本会后纪要没有完成三供应商集成签认，SF002前置条件继续有效；同日后续三供应商筹备讨论按其独立专节保留。

### 后续行动保留原会议中已明确的先后与责任

| 供应商书面行动 | 结合原始转写后的跟进方式 |
|---|---|
| 完善门店模型方案、更新Driver及方案 | vendor先提出按场景可评审方案及数据／影响指标清单，与Anita团队、Sampson等验证；不能把算法解释和方案形成全部交财务。算法仍候选，未承诺完成日。 |
| 同店规则牵头“待确认” | 原转写01:03:29已给出下一步：**倪博／秋红先拟具体问题邮件，项目协调方转ICC／PBI，先书面回复，不清再开会**。总体Owner可继续落实，但不能因此停在无人承接。 |
| 整理开关店／翻新记录 | 门店管理／相关财务BP协助取历史及未来计划并核完整性；供应商说明所需字段及数据处理，Finance验证业务，不扩大为FP&A逐店逐日人工补齐全部缺失。 |
| 营销折扣专题、调价资料 | vendor先列所需粒度、底表及问题；Anita核开单模式起止资料能否导出；专题原计划下周或下下周，尚无确定日期。历史调价样表与营销计划截图是要求／承诺，未证明已齐套。 |
| 库存／新品数据对接 | 继续核周库存快照、结构／铺货、新品发单及覆盖门店的关联；AI使用方式、归属、粒度及因果关系仍需评估。双方对接不等于已建接口。 |
| 人工业务信息数字化输入方案 | 原转写02:24:54—02:25:25由黎新洪明确要求vendor先提出系统设计及经验，并称为重大遗留项。供应商八项动作未独立列此项，**后续跟进须保留**，不能被一般“更新Driver清单”替代。 |

本轮仅吸收新增供应商纪要及会后邮件、更新共享记忆与AI SF当前快照，完整保留三供应商筹备增量和其他项目历史；未改原附件、需求Tracker、业务规则Word、日历或自动任务，亦未代发更正邮件。

前版记录：版本：v54 · 2026-11-11。修订：吸收11月11日三供应商对接会筹备的两场讨论及Excel、双语PPT，补录scope、市场／商品门店目标打和、接口路径与架构统筹未决项、拟议排期及Sampson行动；保留AI SF／BI汇总未定、SF002签收前置和全部历史内容。

## 三供应商对接会筹备：财务指导、范围缺口与PM对齐（2026年11月11日）

### 来源与会议状态

已读取以下四份附件全部正文、表格或幻灯片文字，并交叉核对：

- [《智能纪要：Cross System Data Planning Discussion 2026年11月11日》](https://chatgpt.com/library?file_id=libfile_a48613694ac08191a43421c5a3b6c481&account_id=personal)：09:28—09:57，Sampson与Ivy、Vivian讨论议程、目标及筹备。以下称“上午讨论”，时间戳为转写相对时间。
- [《智能纪要：三方会谈议题规划 2026年11月11日》](https://chatgpt.com/library?file_id=libfile_603b5ba8a1a88191b9776ee04a0c31c1&account_id=personal)：14:28—14:59，Sampson与Xin Hong、孙方雨复核议程及范围。以下称“下午讨论”。转写人名／缩写按上下文谨慎对应，未以误转字设立新系统、字段或人员。
- [《三供应商对接会_议题与目标_中文版_20261111.xlsx》](https://chatgpt.com/library?file_id=libfile_088a1de2b1108191a7a1bda170ce6ea1&account_id=personal)：六项实质议题，另有“决策、作业与下一步”收尾安排。
- [《Three_Vendor_Alignment_Meeting_20261111_v3.pptx》](https://chatgpt.com/library?file_id=libfile_e6b3b86a0f348191ad5ae0f289605240&account_id=personal)：中文、英文各一页的议程呈现稿，已在议题2加入数据接口，并在讨论顺序中强调先定范围。

附带[录音49](https://chatgpt.com/library?file_id=libfile_819d5bd82ef88191a833b1def238f3ca&account_id=personal)及[录音51](https://chatgpt.com/library?file_id=libfile_a5a167de1c648191b5c930b309856b20&account_id=personal)，本轮未独立听核。Ivy在上午讨论要求录音保密，Sampson答应；本节用于内部工作记忆，对外稿不带入会中对BI或供应商的非正式评价，也不将潜在BI合作想法写为采购决定。

**已发生的是财务内部指导及跨项目PM筹备讨论。三供应商正式集成对接会尚未举行，流程／字典尚未三方签认，SF002“会议已举行且集成达成一致后才签收AI SF用户需求”的条件继续未满足。** Excel和PPT属于本次筹备材料，不构成各方批准或独立的实现证据。

### 会议目的、顺序及交付要求

Ivy要求用表列清“议题、讨论考虑、预期产出”，先把业务如何使用系统、流程与输入输出讲清，再谈颗粒度／主数据、定义、版本和时效。流程、职责、跨系统I/O合并讨论，因为流程决定上下游需要什么数据（上午03:28—09:55、20:31—25:23）。下午进一步提出先核清蓝图范围及客户自身业务需求，防止把未定业务选择交给供应商代决。

| 议题 | 本次要求与讨论方向 | 预期产出及待决边界 |
|---|---|---|
| 1. 范围、业务流程与跨系统I/O | 梳理Trendline、AI Drivers、Finance调整、门店目标及DSC库存回流分别在哪一环。AI SF作为后加入项目，应适配PT／DSC已明确的I/O及PT较高层级的P&L需求。 | 三方签认的端到端流程图，含输入输出、数据归属；实际路线及新增需求归属待讨论，不因此扩大PT Phase 1范围。 |
| 2. 数据颗粒度、主数据与接口 | 按每项交换列门店号及层级、货类、日／周／月、财历和技术路径。Xin Hong要求补自动／人工方式、接口及数据经何处中转，Sampson最终放入议题2（下午12:49—14:35）。 | 颗粒度及主数据矩阵、共用财历映射；接口方式、PT侧能力、企业集成层／数据湖是否介入均待核，不把会上HIP等举例当已选方案。 |
| 3. 数据定义与命名 | 统一同一术语的业务含义、字段及币种；RSV命名、Sales／Category、o9 MFP与3+9、“财务预测”指AI输出还是PT批准结果均需逐项说明。 | 三系统通用数据定义清单。MFP是否等同3+9是待讨论问题，不记录为同义关系。 |
| 4. 版本控制与发布 | 识别最终Trendline、PT多版本中的批准版、回传AI的Topline调整、RMIP最终版及DSC接收版，BI须识别所用版本。 | 统一命名、流转、批准及发布规则；o9如何选版、命名如何传到BI待vendor说明。目标流向不等于接口已实现或已定直连。 |
| 5. 各环节Lead time | 同时看模型运行、多情景、业务审阅、FP&A选择、推送BI及系统间传输，才能排完整规划日历。 | 分环节耗时表，尚无端到端SLA。上午约4小时／版、三个金价情景约12小时及过程中提及约两天均为讨论估算；Excel将约两天列为业务审阅示例，原转写对此归属不够清晰，正式审阅、传输及选版耗时仍待确认。下午重述SOW不超过3.5小时；Excel另列数据及时完整及蓝图算力条件，本轮未重审合同正本，不能用4小时估算改写SOW。 |
| 6. 时间表、依赖与过渡 | 对齐各系统交付节奏，评估AI SF上线而PT Phase 2尚未就绪的调整／Driver回传安排。 | 整合时间表及确认的过渡方案。会上称Parallel run，实质也涵盖错峰上线的workaround，未批准双轨并行或恢复长期Excel手工调整链。 |

两项核心最终交付是**三方签认的完整端到端流程图＋三系统通用数据定义清单**。版本、财历、接口、耗时及时间表为配套成果。每轮末尾确认决定、行动、Owner及时间；三方认可产出、分工及后续作业也是Kickoff议程，当前不是这些事项均已落实。

### AI SF、BI与PT之间的汇总路径仍未选定

上午03:28—09:55，Ivy要求意臣借用其既往项目经验，准备适用于CTF的流程图底稿，提前给Novus审阅，再与DSC一起讨论。需要明确门店明细如何汇总到PT的P&L层级，以及同店／SSSG明细、维度汇总和分析由AI SF还是BI承接。**AI SF直接给PT，还是经BI汇总后给PT，尚无决定。** 既往项目的AI／BI／规划工具路线仅为讨论起点，Excel中“AI SF→BI→Workday”不能当成已选架构。

下午15:34—16:32明确意臣出底稿不等于其主导整个蓝图；24:07—25:23再次提出需有人统筹三套方案，避免供应商互相推责。总体方案架构师、业务与技术统筹责任尚未确定，不能把“请意臣起草”或“财务推动讨论”解释为Sampson承担总架构师责任。各供应商共同参与并签认的方向，与最终RACI／统筹人选分开。

### 共用财历需要定义规则并映射历史数据

上午09:55—16:55，Ivy强调三系统的同一个Day／Week编号须代表相同日期范围，周不一定完整落在一个月里。需要统一财年、实际日期、周次、月份及跨月周关系，并给历史日数据（如FY24）按同样规则打标，才能将历史学习与未来预测对应。春节在不同年份落在不同周，不能用固定周号替代节日日期。

Day 1映射4月1日、Week 1从Day 1还是首个周一起、用每日tag映射周次等均是讨论示例，**尚未选定周规则或批准转换表**。Ivy表示不考虑改用4-4-5；本次未批准完整日历方案，也不自动改动现有三系统日历配置。门店→片区→城市→城市级别→大区也是示意层级，须按CTF实际主数据核实。这是时间维度一致性要求，不改变AI预测的已定最低输出粒度。

### 新增重点：市场／商品门店目标与财务目标如何“打和”

下午16:32—28:50，孙方雨提出市场侧门店参考目标以及商品规划可能进入年度目标编制，并需与财务结果“打和”，潜在影响RMIP最终分配。Xin Hong称已向意臣传达相关信息，但目标颗粒度、先参考目标再拆分或拆分后调整均未定。会上提供“孔庆华／孔姐”为市场侧核实联系人；既往部门参与及流程属于口头说明，尚未取得需求方说明或业务样本。

这里的“打和”指不同来源目标的比较、协调和形成一致采用数，**不表示机械取平均、直接覆盖或已批准算法**。需要核清：现行业务是否已有该环节、谁提交什么粒度和版本、差异由谁决定、在PT调整／AI分配／其他流程哪个节点承接。不能因为PT不下钻门店就认定该业务不相关，也不能直接新增为已批准的PT、AISF或DSC范围。

孙方雨对PT—DSC衔接的口述强调DSC接收一致的财务目标，不再自行整合一套冲突的市场目标。此句只说明目标协调的业务诉求，**不推翻RMIP可能向DSC提供门店目标的既有方向，也不证明DSC所有数据只来自PT**。未来正式路线、范围及审批仍需统一。

会上曾讨论先在Kickoff提出再拉业务方，最后Sampson承接先与Vivian沟通，并一并向Anita核实现行内地流程，再判断是否联系孔庆华、邀请Ivy及市场／商品相关方。是否需要更多业务方参与、加入哪轮及具体scope仍待内部对齐。11月10日转写中DSC返回数据／业务目标的模糊线索，现可补充为本次明确讨论的待确认问题，不能追溯写成此前已批准需求。

### 筹备排期与Sampson的下一步

| 行动／安排 | 本次记录 | 状态 |
|---|---|---|
| 整理议题、目标及产出，回给Ivy／Vivian审阅 | 上午25:23—28:35要求当日整理；再与Xin Hong、孙方雨对齐。下午对齐已实际举行。 | 当前已见Excel及v3双语PPT实物，未见回传邮件、Ivy／Vivian最终认可或正式发出会邀。 |
| 先澄清门店目标协调scope | Sampson先与Vivian、Anita核现状，再判断是否联系孔庆华及其他业务方（下午28:32—28:50）。 | 待跟进；未证明已约会议或已由PT承接。 |
| 请意臣准备流程初稿并提前共享 | 结合既往经验及CTF输入输出，提出AI SF／BI汇总建议，供Novus、DSC审阅。 | 筹备要求，未见初稿实物、vendor正式承诺日期或架构签认。 |
| Novus资源与决策层对齐 | 上午26:02—28:35建议让Andy参与11月12日会议并知悉集成议程；Vivian承接线下通知／协调。 | 需具备决策和资源协调能力的代表参与；不把对Dennis授权能力的疑问写成事实。会议或Andy出席尚无完成证据。 |
| ICC／DSC内部对齐 | 由Xin Hong／ICC及相关PM向其管理层说明，核对参与人员及资源。 | 方向，具体人选及承诺待定；转写“俊爷／军爷”等称呼不新建身份对应。 |
| 正式Kickoff候选窗口 | 下午03:53—05:11及29:46—30:37暂提12月3日或4日，预计1.5—2小时；后续约4—5轮，每轮约2小时。 | 依赖PT目标UAT签收后的vendor资源，并非UAT已完成。孙方雨口头称候选上午可行，不代表全体确认。PPT仅列“12月初（拟）”，未有正式日期或会邀。 |
| 内部先发议题，再协调各vendor | Sampson称先与Vivian谈，再拟于下周内部分享议题、由各PM提出候选时间及项目负责人参与（下午30:20）。 | 暂定顺序／时间，不写硬截止或已发邮件。 |

前段业务流程、使用方式和I/O由Finance驱动，技术／系统问题与时间表更多由ICC推动，三方仍须共同参与（上午21:49—23:20）。这延续Finance与ICC co-lead治理，不取代各系统PM或冻结完整职责矩阵。上午02:43另要求把Store Scorecard进展加入次日议程，作为独立待办保留，不混入六项三供应商议题，也不表示报表已完成。

### 与既有口径及附件的衔接

- v3 PPT已体现“范围优先”和议题2“数据接口”；Excel仍以“数据颗粒度与主数据”为标题。上午形成的Excel细节与下午新增scope、技术接口、统筹责任合并使用，不能只读PPT标题便认为未决问题已解决。PPT文件名日期不代表正式三供应商会已召开。
- v3的“100K以上高价货品标签”是定义对齐示例，没有确定用ASP还是Listing Price。继续保留11月11日Anita的Listing Price>10万元澄清与11月9日SF001已售ASP>100K书面需求差异，须统一字段、币种、边界及跨系统适用性。
- E1—E5／X1现有编号及待确认项、PT Phase 1无外部集成边界、AI driver／PT adjustment／historical tag逐项TBD、差额不重复叠加、PT Phase 2错期的数字化过渡要求均继续有效。本次没有新增上线证明、接口签收、总架构责任任命或合同范围批准。
- 本轮仅增量更新共享工作记忆及相关当前快照，原Excel、PPT、两份转写与录音保持原样。未据此发送邮件、改会议日程或同步需求Tracker、业务规则Word、GitHub、Linear及自动任务。

前版记录：版本：v53 · 2026-11-11。修订：吸收11月11日AI SF模型讨论，补录Ivy门店场景与数字化输入要求、同店与模型分组区别、Driver数据及指标影响、新店BD与营业天数；明确高珠Listing Price与11月9日ASP书面需求差异，保留库存优先级建议、全部候选算法与未决事项，其他项目及全部历史内容完整保留。

## AI SF 11月11日模型方案讨论：门店场景、Driver及输入设计

### 来源、会议状态及证据边界

已完整读取[《智能纪要：AI销售预测模型方案讨论 2026年11月11日》](https://chatgpt.com/library?file_id=libfile_96e94caaf018819192b7238b8df54675&account_id=personal)所附原始转写（596段，文档标注10:01—12:27；正文00:31—02:25:25）。另核[录音audio-file (50).m4a](https://chatgpt.com/library?file_id=libfile_6a686deeb62481919a2a31659dcf105d&account_id=personal)时长约145分30秒，**未独立听核音频**。下列时间戳均为转写相对时间；人名、商品代码及误转缩写不直接充当正式字段字典，地点及会前闲聊不纳入项目事实。

本次补足**11月11日讨论已举行、Ivy实际参与并提出要求**的证据，更新11月9日邮件及11月10日记忆中的“拟参加”状态。供应商在场承接及口头解释不等于需求、模型或接口已签收；本会不能替代三供应商集成对齐会。11月11日会议末尾，黎新洪再次将“大量手工信息怎样高效数字化输入”列为重大遗留项（02:24:54—02:25:25）。

### Ivy要求的是不同门店场景的预测处理，不止标签

02:02—05:07及08:30—18:21，Ivy要求供应商讲清一周多调研后对业务的理解：**哪些门店场景、用什么参考基础、如何生成Trendline、需要哪些输入及规则**。未开业新店也要能在当前运行中产生其未来开业后的预测；短历史新店不能仅凭首月数据代表完整走势。AI工具可结合规则方法，不要求所有场景都采用同一纯AI模型；具体方案由供应商与Anita团队、Sampson继续细化、比较和验证。

| 场景 | 本次要求／业务说明 | 尚未批准的候选方法与边界 |
|---|---|---|
| 未开业新店 | 需要开业后销售的参考基础。Anita说明现行会看城市及城市级别、商圈、店形象、面积、相似新店的历史及爬坡，可给Base Store参考（02:19:21—02:21:34）。 | 供应商提出借相似店历史、同属性均值作为先验；已有首月Actual后再贝叶斯更新（09:54）。城市平均、人工选店、匹配算法及更新频率均未定稿，也未承诺与成熟店同样准确。 |
| 已开业但历史不足 | 结合参照店和新店实际表现，说明如何更新；随着历史积累，处理方式可变化（13:52—14:57）。 | 六个月、十二个月、十八个月等出现在举例或候选中，未形成统一“次新店”门槛、训练窗或模型切换时点。 |
| 历史较充分的门店 | 不能只把所有已开业店一律放进同一处理逻辑；需考虑成熟程度、成长阶段和经营变化（14:57—18:21）。 | 供应商“尽量用近六个月特征、较早特征保留业务含义”的框架尚待验证；技术转写中的CV／ABXY等不扩写为已批准分层标准。 |
| 翻新及重新开业 | 翻新可能改变形象、客群、货类及ASP；可评估先按规则处理、随后积累新历史再转入其他方法（32:55—39:56）。财务同店身份与模型阶段分开。 | 增长15%／12%、大翻新30天、小翻新一周、停业3／30天自动识别以及六／十二个月后切换均为示例。不能写成全国系数、已部署识别规则或自动把所有停业归为翻新。 |
| 关店、邻店及经营属性转换 | 周边开关店／装修承接、转营及行号衔接继续需要规则与数据；不同经营模式还影响REV推导（07:20—08:30；48:02—50:27）。 | 承接比例、距离范围、历史拼接及Reference Branch Code关系仍待核；本会未重置此前关店与转营需求。 |

**新店BD的12个月与财务截取期间分开**（02:20:12—02:20:53）：Anita说明新店BD委员会的月均销售测算按12个月；滚测表出现3／6等不同月数，主要与开店时间及截取至财年末有关，不能误当统一参照历史取窗。每年约100多家新店是口头样本背景，不是项目覆盖数或样本充分性的验证结论。

### 门店主数据、同店及营业天数的新增澄清

- **财务同店原则进一步明确**（01:00:44—01:01:00）：上一财年开满完整财年的门店属于同店，翻新不会因此取消同店身份。历史名单可从PBI取得，标签可能由报表层规则生成；未来还需考虑计划开关店。须取得ICC／PBI的完整逻辑及有效期间并保持一致，不能凭一句口述重新实现全部规则（59:21—01:03:51）。本次澄清了原则，**没有完成全部同店边界及模型“次新店”定义**。
- **形象变化不必然换行号**（47:17—50:27）：Rita纠正供应商推测，Main转Luxury按其理解通常不改Branch Code，寄售转直营等经营属性转换可能换号；其他换号原因及Reference Branch Code映射待查。形象转换、物理门店身份、经营模式和财务同店标签不能混为一个维度。
- **历史Actual与未来计划继续分开**（30:54—35:04）：实际开关店可在系统查；未来关店有门店管理科每月与地区核对的清单，但主数据是否提前保存计划日期仍待核。历史翻新主要Excel，未见统一系统记录；现有历史宜一次收集／导入，后续增量维护需设计，完整性尚未证明。
- **供应商已见数据不等于企业全部可用历史**（35:04）：算法方称当时只看到2025年3月至2026年9月的月数据，日级仅拿到数据字典；拟取得实际日数据后统计并与Anita团队验证。不能把这一区间当成正式训练历史上限、宣布日数据已交付，或据字典认定翻新缺口已补齐。
- **翻新不必然全程零销售**（02:22:27—02:24:18）：须补Store Day／营业天数，门店BP可能有翻新起止、临时售卖位等资料。Rita明确完整历史清单和准确性不确定。不能简单按“翻新结束减开始”一律扣除全部营业天数；日标签、日期区间及临时营业处理待专题确认。

### Driver清单需要支持真实输入与误差解释

Ivy在18:42—24:27、38:21—45:15要求清单逐项说明：**历史／未来来源、系统自动获取／人工收集／假设、输入途径与时间粒度，以及对RSV、Qty、ASP、Discount、Traffic、Conversion等指标的作用**。一个促销可能同时影响多个指标，不可一概归成Traffic Driver。历史既有数据应自动取得或一次整理，不能每次运行再由FP&A重复上传；此要求延续11月9日书面方向，未变成可接受长期手工Excel运行链。

Qty直接影响下游采购等决策，不能只看RSV对而不检查Qty／ASP合理性。后续解释应区分**模型误差与输入Assumption偏差**，同时避免把促销、激励等相关因子的效果机械相加。会上95%等表达不替代正式准确率口径与阈值；瀑布图只是可解释性的呈现设想（01:56:40），不是本次批准的新报表规格。

| Driver／数据主题 | 本次业务说明、可得性及后续边界 |
|---|---|
| 集团金价路径 | 18:42—21:09要求支持逐月不同的金价，不能用单个数覆盖全预测期；预算／What-if均需考虑该输入能力。01:37:52—01:41:25明确集团在预算及月／季滚测时统一用Excel提供，与对外指引拉齐，为国际金价每盎司走势、不按货类另给一套价。会中未确认币种／换算及18个月完整路径；示例4000／4200／3800或每月降50不是正式假设。 |
| 金价历史与市场传导 | 历史实际金价有系统信息；未来用假设而非未来真实金价（29:19—29:50）。F／IF随计价金价变化，定价黄金等的相对每克价格又会影响货类选择、客流及ASP（01:30:59—01:34:21；01:41:45—01:42:30）。国际、上金所与CTF牌价不能直接当同一字段；具体牌价生成公式未披露。1.5／1.2／1.3倍为解释例子，未批准为模型常数。 |
| 调价计划与事件 | 财务与商品科在预算预计月份／幅度，每次滚测复核可能性，计划可以取消；主动调价主要讨论定价产品，F类日常随金价变动不同（01:22:04—01:27:10）。调价可提前消费、改变价位及货类结构，效果受当时金价环境影响，某次异常增量不可直接复制。历史日期／涉及货类可整理样表；实际变价可细到单件，AI所需学习粒度待定（01:27:10—01:30:44）。 |
| 公共节日与营销计划 | 两者不是同一数据对象。公众节庆尽量自动维护；营销有年度框架、月度安排，具体活动期间／力度可变，双十一范围不一定年年相同。下月通常提前约一个月沟通，但折扣几天前仍可调整，**没有确认统一提前一个月冻结**（24:27—30:42；01:21:03—01:21:25）。跨财年18个月所缺计划沿用本年活动或折扣趋势只是候选处理，非已定默认规则。 |
| 折扣及活动历史 | 未来营销日历主要手工资料；历史单据有开单模式、折扣、积分、金重等信息，全国活动适用起止由后台核算相关团队维护（01:04:17—01:06:25；01:13:54）。能否导出完整有效期及关联报告待问，不能简单写成“促销完全无系统历史”或“已有可用接口”。开单模式、会员、区域活动、店庆及逐件特批折扣的关系留专题确认。 |
| 促销适用范围 | 活动门店清单随方案变化，不一定是永久门店分类；清货项目标签不等于业务小类（01:15:42—01:18:31）。需要明确期间、力度、门店／品类覆盖，但不表示每个SKU及每项清货项目都须独立建模。区域店庆／商场周年庆次数及折扣权限是口述现状，尚非系统审批规格。 |
| 客流及成交率 | 财务当前不单独编未来Traffic预测；已有部分门店的日客流／成交率可研究。会中约2000家、两三千家、30%—40%及超过50%等说法不一致，均为估计，实际覆盖待取数（50:50—54:20；01:20:04）。Transaction替代缺失Traffic是建议，不能混淆到店人次、交易笔数、成交率与UPT。 |
| 员工与加盟商激励 | 员工额外项目奖励多依据全国通告／Word／PDF，不是常规工资提点，也非每月必有，Topline BI未直接包含完整政策。加盟商寄售供货支持、批发进货返利等机制不同，先影响铺货再可能影响终端RSV；历史通告多来自营销／批发管理，财务作测算支持。逐案规则、输入Owner、量化形式及与其他Driver的重叠仍待厘清（01:42:48—01:56:17）。 |
| 库存与门店匹配 | 不只金额，还包括货类／款式结构、畅销品、铺货率及门店客群匹配；本次重点是加盟商资金与取货选择导致的缺货／错配。库存与销售有双向作用，不能未经验证把它定为预测上限。供应商称DSC已有周库存快照，需核字段、历史与接口；与R-MIP／门店分配有关不等于已加入AI Baseline（01:53:12—02:08:57）。 |
| 重点新品 | 本次Driver关注重磅系列上新，不是每周日常新增款。商品科提供上市规划，商品规划／o9相关发单和铺货计划决定覆盖门店、爬坡及增量；单看首销日期不足以解释铺货扩张。财务明确系统性追踪主要是今年几个重点系列，完整历史未证实；以首销推断上市是补充候选，仍需结合库存（02:09:19—02:12:43）。 |
| 竞品与天气 | 现行财务缺相关数据。暴雨、台风、洪水等极端天气短期What-if是讨论方向，未形成普通天气逐日预测、数据采购或新增范围承诺（01:34:37；01:39:58—01:40:32）。 |

**指标与模型计算路径仍需分别核清**（55:35—59:14）：现行人工财务主要先估RSV、再用ASP推Qty；供应商称POC多数货类分别预测Qty及ASP后相乘较好，部分货类直接预测RSV更适合。这是供应商结果自述，本次没有核模型实验，未选定全货类统一路径。ASP、ISP／牌价、Discount金额及Discount Rate的基数／单位尚须正式字典，不能把“ASP＝ISP−Discount”口头表达直接固化为适用全部货类的公式。11月10日POC未来实际Discount的时点可得性风险继续待核，未因此解决。

### 高珠价格口径：本次明确纠正，跨系统书面需求仍需对齐

02:12:50项目方说ASP大于10万，**Anita于02:12:52明确纠正为Listing Price大于10万元，折后才是ASP**，作为当前高级珠宝定义。02:13:11—02:16:16补充：价带是与系列／业务小类并行的分析维度，业务希望分Tier并可组合，不能永远锁死10万。此前20万为口述历史，未来30万为举例；具体价带尚待提供，含糊口述的区间不能自行整理成已批准分档。供应商表示可研究灵活分类，并提醒高价带稀疏可能影响预测准确性；未承诺所有自定义细档都达统一准确率。

**与11月9日直接邮件SF001的“已售ASP高于100K的数量／金额标签”存在明确字段差异。** 本次业务澄清必须进入后续需求对齐，不能继续笼统把高珠等同成交ASP；同时不静默覆盖旧书面需求或推定PT／DSC都已改成Listing Price。须确认两者是同一指标的更正还是需要并存的价格维度，并落实字段、币种／税／折扣、恰好100K边界、跨市场及三系统映射。11月9日SF001的ICC可得性与Yichen标签设计待办沿用，不重建重复编号；Planning Tool已售ASP要求及库存价带各按其原来源保留，待统一确认。

补充商品层级解释（01:23:18—01:24:46）：业务口述SKU指款，中模再区分圈口等属性，单件“牌仔／排载”还含金重差异。正式字段名称及映射待核，不能套用通用零售“SKU就是单件实物最细层”的假设，也不据此扩大AI最低预测粒度。

### Driver优先级、配置和系统归属尚未签收

- **优先级出现新建议，但未冻结范围**（01:57:10；02:01:49—02:03:06）：供应商提醒Must／Nice列仍为调研状态，须看数据与模型支持。Anita认为库存近期影响大，更应列Must-have；营销激励／员工激励因重叠、细碎及量级可偏Nice-to-have。会上同时回顾Ivy此前不宜把库存作为唯一约束的考虑，不能把本次建议写成全体已批准的范围变更或删除激励需求。
- **需要灵活配置，不代表任意因子可零开发加入**（01:57:27—02:00:38）：项目方要求Driver及重要性不能永久写死；供应商说明须先明确可量化输入、输出、数据形态及未来期可用性，再评估配置能力。配置边界、动态增删方式及性能／准确率影响尚未定稿。
- **PT与AI间Assumption／What-if边界仍待三方会**（01:38:45—01:39:44）：Planning Tool有金价Assumption输入方向，但由哪里维护、怎样传给AI、各自What-if影响哪个输出仍未确定。本会不关闭逐项AI driver／PT adjustment／historical tag的TBD，也不满足SF002“三供应商会议已举行且集成达成一致后方可签收”。

### 本次行动与仍未关闭的事项

| 后续行动 | 会上责任／安排与证据 | 状态边界 |
|---|---|---|
| 提交按门店场景的预测处理方案 | 供应商与Anita团队、Sampson细化参考基础及方法；供应商承接出明确方案（11:33—18:21）。 | 未见成稿、回测或签收；没有统一门槛／模型数量。 |
| 完善Driver清单与专题计划 | vendor补影响指标、历史／未来来源、输入形态、粒度，整理下一步调研（40:00—44:44；02:21:52）。 | 清单补充属会上自报；本轮未取得清单实物，不标全部回填／Owner已齐。 |
| 取得ICC／PBI同店完整规则 | 倪博／秋红先拟问题邮件，由项目协调方转相关同事，书面不清再开会（01:01:29—01:03:51）。 | 尚无规则文档或正式映射；不扩大为由Sampson独立完成全部定义。 |
| 折扣、会员及营销活动数据专题 | vendor先列粒度／样例需求；拟下周或下下周沟通（01:06:32—01:07:34）。Anita问核算团队开单模式起止能否导出（01:13:54）。 | 日期及实际数据交付未定；不是已经建立自动接口。 |
| 分享营销及历史调价样例 | 财务可整理历史调价时间／货类；供应商结合实际数据评估，会上营销截图亦要求共享（01:27:10—01:28:51；01:20:48）。 | 提供承诺／要求，不等于样例已上传齐全。 |
| 门店BP及库存／铺货深入访谈 | 门店专题核开关店、翻新起止、临时销售、行号和营业天数；库存专题核结构、补货、销售关系及数据（02:08:11；02:23:43—02:24:18）。 | 门店BP不直接归Anita管理；具体PIC、完整历史及会议日期待协调。 |
| 提供现有价带、对齐高珠字段 | 财务提供价带，vendor评估灵活组合及稀疏性（02:13:49—02:15:53）；与SF001书面需求衔接。 | 具体Tiers／币种／边界及跨系统更正未确认。 |
| 提出人工资料数字化输入方案 | 黎新洪要求vendor先思考系统设计与经验，再深入讨论（02:24:54—02:25:25）。 | 重大遗留项；未选定录入工具、自动化方案或RACI。 |

**截至本次仍未关闭**：月／季各运行场景是否每次滚动18个月、跨财年未来Driver数据、正式准确率／回测标准及未来Discount可得性、门店模型分组与迁移条件、同店完整报表逻辑、翻新及历史计划快照、Driver最终范围／配置能力、AI／PT／DSC输入输出与共同版本规则。本次曾用18个月讨论新店及跨财年输入，不能据此宣称11月6日起的预测范围分歧已解决。

本轮仅更新共享工作记忆及AI SF当前快照，保留其余四项目和全部历史来源；未修改原附件、需求Excel、正式纪要／规则Word、自动任务或对外发消息。

前版记录：版本：v52 · 2026-11-10。修订：吸收11月10日AI SF编制流程调研，补录跳过滚测周期及历史计划快照、FY28门店向上汇总方向、门店生命周期细则、Driver分类与Discount输入风险、季度目标拆日链路；更正RSV与Revenue日型和日金额转比例顺序，保留候选算法及全部待决项，其他项目与历史内容完整保留。

## AI SF 11月10日编制流程调研及日目标分配澄清

### 来源与本轮确认范围

已完整读取[《智能纪要：销售预测编制流程调研 2026年11月10日》](https://chatgpt.com/library?file_id=libfile_7cbd3bd4e1a4819194c67163b93bed15&account_id=personal)所附原始转写，文档标注14:59—16:20，正文时间戳02:35—01:19:56。另核[录音audio-file (48).m4a](https://chatgpt.com/library?file_id=libfile_d5330760d4088191a4483ba3ca423707&account_id=personal)时长约80分40秒，**未独立听核音频**；以下时间戳均为转写相对时间。人名及指标误转不直接当作正式字典；Rita、Anita、Frank按会中明确称呼对应发言，不凭声音认定身份。本次主要覆盖月度编制、历史数据可用性、门店生命周期、Driver／What-if，以及季度目标拆日，不表示周度13周Outlook专题或全部算法设计已经完成。

### 月度编制与历史版本的新事实

1. **月度与季度用同套财务模板，但前置工作较简化**（04:26—10:10）：月度一般月初约一周编制、约6日提供初步RSV，约10日提供含成本等进一步资料，相关利润指标待核样表；都是典型时间而非每月固定SLA。月度不另向地区完整收集举措、不拆门店目标，仍更新开关店资料，并纳入近期收到的新举措测算；产品计划通常不单独刷新。不能简写成月度没有业务举措。样表含电商属于现行财务流程，不扩大AI SF线下项目范围。
2. **Excel拷贝按钮不是系统接口**（10:36—11:24）：所示“拷贝数据到Data”是本地插件，把前表数据归集到后表以便汇总／粘贴，没有因此与外部系统交换数据。Data 6+6底稿中Actual由同事从PBI取出，Forecast由业务输入加工后手工整理（37:11—37:33）；两种来源不能混成全部系统自动生成。
3. **财务滚测并非每年完整12版**（15:11—15:56；19:58—20:20）：Anita说明滚测流程约自2025年开始，按planning cycle走，部分月份会跳过；更早主要一年一次预算。Rita估本年度约10次，不能固化为固定10次规则。财务Forecast相关记录现为Excel、没有统一系统记录；这不否定Actual、Power BI目标展示等既有系统。门店数量／开关店底稿仍由门店管理相关团队按月更新，底稿更新频率与财务完整出Forecast频率须分开。
4. **历史计划快照可用性待查**（12:49—17:02）：算法团队需要每个历史预测时点当时所知的未来开关店／翻新计划，不只是事后Actual日期。Rita称本年度可能有，往年模板、保存情况及各月版本不确定；供应商先收现有Excel，随积累评估使用。收样表入湖是调研／历史数据准备讨论，**不推翻Ivy11月9日要求人工收集资料须数字化进入AI、不能依赖FP&A经常Excel上传的To-Be方向**。尚未证明已收齐历史快照或建成接口。

### FY28编制方向正在变化

15:56—17:02，Anita说明预算／滚测流程仍在演化：此前年度预算先有大区目标再拆到店；目前了解FY28预算拟由GM带领零售中台，从约5,000家门店向上汇总。**旧“年度必为top-down”只作历史流程，不再当作永久业务约束**；新方向是会上所述正在推进的业务做法，不等于全流程已定稿或AI方案已批准。约5,000为本次口头规模背景，不是正式项目覆盖数，更不替换既有考核点数口径。系统需支持流程变化的诉求已提出，具体配置及上下层打和机制仍待设计。

### 门店生命周期与主数据的细化

| 事项 | 本次说明及证据 | 后续使用边界 |
|---|---|---|
| 开关店计划覆盖与延期 | 20:53—22:49：现行计划通常更新至本财年3月；预计开店数与实际不同会影响后续月份销售，需手工重估。 | 不仅更新历史Actual；应按后续计划重估。现有资料至财年末不等于AI只需至财年末，也不关闭18个月适用场景分歧。 |
| 关店日期实际存在 | 27:50—29:28：vendor手中样表N列多数为空，Rita展示的版本有具体到天的滚测关店日期，猜测之前清理时删除。 | **更正“关店表没有日期”的笼统判断**。需补完整样表；删除原因只是推测，不能写成已经确认。更不能据此认定翻新起止也已齐。 |
| 关店损失测算 | 30:08—30:53：参考关店前近3或6个月月均销售，从后续月度预测剔除，并可能参考上年季节性倍数调整旺季。 | 3／6月取窗规则尚未固定；1.5／1.8倍为举例，不是全国参数。该现行扣减法与邻店承接须分别核净影响，防重算。 |
| 关店邻店承接 | 17:02—18:51：商圈是一个角度，更关注周围数公里的门店；Anita手上无距离地图，拟问门店管理相关同事。 | 60%是算法方回述此前说法，本次未重新验证为固定比例。半径、距离数据、承接关系和可用历史仍待查。 |
| 转营与形象转换 | 31:39—34:48：转营是店属性转换，门店数量不减少，另表处理且基本每月发生；店形象变化如main到luxury，与转营不同。 | 不当真实关店重复扣减；形象对销售的业务测算作为参考。表名“传承合并”的具体含义Rita仍需核实，不能直接归为转营。 |
| 翻新测算与字段 | 33:06—35:49：装修前后月均销售／增长由门店科BP相关测算提供；财务目前未按3／5年标签细分预测，统一按翻新看。起止、周期及历史各月是否完整仍不明。 | 年限标签未用于现行财务不等于AI必须忽略；应请门店财务BP讲实际规则和原始表，不能宣称翻新起止缺口已解决。 |
| 新店RSV来源 | 26:59—27:44：Rita从对接门店科的业财取得新店RSV及门店数据。 | 具体由地区业财还是门店科测算、怎么测算，Rita承诺继续问；提供渠道不等于算法／数据Owner已完整确认。 |
| Monologue管理归属 | 23:07—24:43：该管理分组与同名系列不是同一维度，门店并回东南西北区；Rita认为历史已按门店重述但明确还要核实2026及2024／2025。 | 历史重述范围和系统完成情况仍待确认；不抹掉系列标签、不恢复旧独立区、不新增已确认的生效日。 |
| 钟表合营批发标签 | 24:57—26:11：本次讨论的钟表“合营批发”在财务预测按自合营／直营逻辑处理；不同系统标签不一致。 | 核源字段与自营／寄售／批发映射，不能仅凭名称把它归成加盟批发，也不推广为所有合营都同一规则。 |

### 新品和调整标签不能直接当成统一Driver字典

- **新系列信息及业务测算**（41:53—46:58）：业务可提前获得上新时间及所属货类；Anita团队的相关BP测算上新后至财年末的分月销售，Rita再拆入Forecast。完整生命周期、后续SKU、铺货策略、提前可知时间及历史版本是算法方提出的进一步数据问题，尚非已齐备字段。Rita将先找团队内相关同事取资料并另约专场；口述“小黄”姓名未核，不扩写正式人名。11月6日同等级系列参照的既有逻辑不因本次只讲流程而取消。
- **Data底稿“举措”列是混合调整标签**（37:36—39:52）：记录调整来源，既有举措金额增减，也有不改变RSV总值的货类、ASP及Qty相关结构调整；当前缺少统一命名，夹有What-if。不能整列原样认定为已批准Driver清单、把每个标签都作独立外生因子，或把无总额变化理解为无业务变化。vendor请财务先归集实际场景，What-if专题再展开。
- **Must-have／Nice-to-have明确用于Driver优先级**（47:04—49:40）：会上纠正算法方将其说成What-if分类。What-if围绕管理层或FP&A的业务假设与分析目的，金价变化及其对RSV、Qty、ASP影响是常见例子；没有因此给全部What-if场景排好优先级。4000／4100／3900为举例，不是正式预算指引或模型必须自行预测金价的要求。输入是否已知、需预测或属假设仍须逐项区分。
- **assumptions清单回填进展更新**（52:17—52:43）：Rita称已把自己知道的内容填入共享清单，vendor表示重新查看。比“尚未见业务输入”推进一步，但本轮未取得该清单实物，不能标完整回填、Owner齐全或逐项签收。

### Discount回测与真实可用输入需专门核查

49:40—51:53，算法方说明POC曾取得未来时段实际交易Discount，而真实预测时拿不到未来实际折扣；要求系统梳理活动计划、商场联合促销、会员权益、以旧换新、客减及业务类型等规则，并表示尚未看到所需会员记录。**这是供应商的POC做法自述，尚未复核原始数据和代码**；不能据此宣布全部POC结果无效，也不能把未来实际Discount继续默认当可用预测输入。

分析含义：须按forecast point检查当时可得计划／假设与事后实际的区别，分别评估未来Discount来源、缺失时的处理及对准确率的影响；这是后续验证要求，不是本会已决定剔除Discount、已批准某个估算模型或豁免准确率。历史Actual Discount用于训练本身不等于泄漏，关键须核查回测／未来期输入是否使用了预测时点不可得的信息。与11月9日准确率／Back test待决项衔接，不另当问题已经关闭。

### 季度目标拆日的完整现行链路

**用途先分清**（54:33—01:01:24；01:12:03—01:15:26）：现行只把季度滚测完成后的**下一个季度**作为门店考核目标，进一步拆到店、日、货类以支持日报追踪；月度滚测目前不作该项拆日。区域侧关注月度门店目标，不等于已有持续更新的逐店每日AI预测或每周13周Outlook。

1. 大区滚测总额先与区总达成共识，区域营业团队再分到门店／小区，逐层沟通确认；门店月目标汇总须与区域及总部月总额一致（01:14:03—01:15:26）。**这是同一版已确认目标的上下层打和要求**，不推翻不同周期Budget与Forecast总额可不同。
2. 营销管理部与财务同事杨杰协作，结合节庆、营销活动、农历错期、同比以及“金色星期二”等人工判断时间分布（01:07:42—01:08:42）。金色星期二指以旧换新较优惠的安排，本次未定义具体折扣公式。现行判断尚未文件化为完整规则（57:15）。
3. **重要后续纠正：营销端给的是每天金额，Frank再反算daily ratio**（01:10:19—01:10:52），不是只收到比例，更不是把“源头日金额由Frank比例生成”倒置。营销日金额的月合计须与财务月度目标一致（01:13:36）。ratio按月归一，月内合计100%；再以门店×货类的月目标乘当日比例生成日目标（01:04:39；01:06:36）。
4. 本次展示的线下珠宝RSV日型没有分区域，全国相关门店及货类共用同一套比例；演示另涉及电商曲线，不能推广成所有渠道／所有指标完全共用（01:04:39；01:06:12—01:07:40）。这属于现行较粗分摊方法，不是未来AI必须复制的设计，也不新增电商项目范围。
5. **RSV与Revenue日型必须分开**（01:05:31—01:05:54）：Frank先说加盟批发周末／假日收入接近零，Anita当场指出这是Revenue；RSV仍采用线下珠宝日比例。不能把加盟批发RSV也置零，不能从Revenue发货／确认节奏推断消费者无销售。
6. Frank把最终目标放进Power BI，实际数与目标比较形成vs Forecast，日报以PDF邮件分发（01:12:03—01:12:46；01:16:18—01:17:00）。同一最终财务滚测目标用于MFP的方向被说明，但不证明AI SF、PT、DSC接口已经自动打通。按日加总周可描述当前目标分配结果，不替代独立的周度预测方法及其验收。

### AI建模方向仍待比较验证

01:00:13—01:02:23，Anita强调现行allocation与希望AI从门店趋势形成预测的目的不同。算法方说明细颗粒度波动大，当前倾向**middle-out**：在合适中间层预测、向上聚合、向下拆分；某些小量货类可能用门店×业务小类×月，再拆到周，但最终仍要比较方法后决定。**仅记录供应商研究倾向，未批准取消门店／周输出，也未确认全国统一月度模型、最低预测粒度或验收口径**。日分摊样表可帮助理解现状，不足以证明目标分配就是AI预测。

01:15:39项目方提到拆店功能还需参考DSC返回的数据及业务评估目标，转写有“DAC／主货”等不清词；保留为后续接口／目标打和专题线索，须回有效SOW和字段定义确认，不自行展开为已批准补货量公式、市场部另立目标或新增接口规格。本轮并未完成三供应商集成对齐会。

### 明确行动及尚未关闭事项

| 行动 | 会议责任及时间证据 | 当前状态 |
|---|---|---|
| 提供与季度不同的年度样表及各部门举措输入样例 | Rita，11:34—12:05及01:17:06—01:18:29；月度若相同无须重复提交 | 承诺提供，未见全部文件齐套回执。 |
| 查历史开关店／翻新计划快照、Monologue重述、新店测算人及传承合并含义 | Rita核相关同事；12:49—17:02、24:33—24:43、26:59、32:12 | 待核；不开出会上没有的硬期限。 |
| 核附近门店距离／地图并请门店财务BP讲规则 | Anita核门店管理同事并提议专题；18:41、35:49—36:04 | 数据有无和会议日期未确认。 |
| 新品预测流程与原始数据专场 | Rita找相关BP，先取资料再约；46:11—46:58 | 未完成；不凭“小黄”补正式PIC。 |
| 归集What-if、Discount／会员／促销及拆日等专题 | vendor先列深入问题和所需样表，提前给黎新洪协调不同对口同事；39:04—39:52、51:53—53:30、57:06 | 不是全部交门店科回答；Finance需配合实际案例，Owner逐项落实。 |
| 提供daily ratio样表 | Frank可先给Rita再统一分享；01:18:30—01:19:12 | 已承接，未看到实际上传回执。 |
| 提前发下一场预读问题 | vendor；01:19:24—01:19:49，指11月11日会前尽早 | 明日线下为会上安排，非已举行；与Ivy11月11日10:00—11:00Driver议题衔接，不自动合并所有专题。 |

**本轮未关闭**：18个月是否适用于各运行场景、财历边界、同店／次新店门槛、关店承接比例、翻新起止历史、门店分配细则、版本命名、三系统接口以及准确率／回测正式标准。门店日期和拆日过程得到更清晰说明，不代表所有数据、规则或验收已冻结。

本轮仅增量更新共享工作记忆及AI SF当前快照，保留其他项目与全部历史来源；未修改原附件、需求Excel、业务规则Word、自动任务或对外发消息。后续清单／规则文档更新须使用本节的现状、提案、待决分类，避免把Rita自报回填或样表承诺直接标成已完成。

前版记录：版本：v51 · 2026-11-10。修订：吸收第六次DSC指导委员会11月4日会议及11月10日会后邮件／26页附件，补录FY28应用、AP／DP场景一致性、26周DP及Central WOC、三系统过渡与Weave协同；保留日期冲突、最新财务回测及未关问题，其他项目和历史记录完整保留。

## 第六次DSC指导委员会：11月4日会议及11月10日会后摘要

### 来源、会议状态及新旧证据衔接

已读取任波Ren Bo（PMO）于**2026年11月10日12:52:01（香港／北京时间）**发送的[《Summary of the 6th DSC Steering Committee Meeting》](https://chatgpt.com/library?file_id=libfile_e474708c8e00819186fab05fe060e5bb&account_id=personal)完整正文，并核对唯一内嵌附件《CTF × o9_DSC Project_Steer_Co_6_20261104.pptx》的26页正文、表格、备注及关键图表。附件封面日期为**11月4日**，没有隐藏页；邮件感谢委员参与并汇总讨论，补足第六次会议已举行的证据。邮件发送／收录日期不是会议日期。正文及附件属同一份会后材料，不算两次独立批准；收件人／抄送人也不直接等于出席者或行动PIC。

**本次新增的是管理应用方向、AP／DP业务设计及后续安排，不是上线批准或逐项签收。** 11月4日材料中的“进展正常”“上线准备”“详设基本完成”不覆盖较新的11月5日完整问题清单及11月9日Elsie财务验证要求。当前继续保留71项问题、24项未关及其中6项P2；两项P2上传问题拟12月底修复与上线前关闭要求的冲突仍未获豁免。4—9月库存／OTB历史Back test、港澳／海外实际数据及签收覆盖、加盟库存／周转、牌面价／成本、RO／PO等事项均没有因本邮件关闭。11月9日讨论仍按用户提供的二次摘要标明来源，不升级为本轮已核原始会话。

### 应用目标、验收基线及责任边界

- **MFP／成品OTB服务FY28管理**：用于MFP编制、财务与商品目标管理及打和、年度OTB预算与滚动管理；AP／DP上线后再补商品视角的销售、库存及采购需求，与财务目标／OTB比较调整。后续管理链不自动扩大当前Release 1范围；原料OTB及商品视角／最终OTB仍不属于本期交付。
- **AP／DP验收须保持四份内容一致**：以场景化需求清单作为配置和UAT验收基线，核对**需求清单、Paper Model、系统配置、UAT场景**，验证已确认的业务方案是否完整实现。这是新增治理要求，不表示追溯表、全部场景或签收已经完成。
- **系统计算与业务决策分工仍须落实**：明确财务、商品、市场、地区在目标制定、调整、打和、确认中的责任，及系统建议、业务调整、管理确认的关系。材料没有新增逐项人名或批准完整责任矩阵，不能把PMO、Sampson或全部收件人设为所有事项负责人。
- **Weave团队已进场**：邮件通报后续结合Supply Chain Operating Model检视库存策略、计划职责及决策机制，结合DSC进度评估并落实建议。进场是本封通报事实，具体重设计、重测及变更批准仍无证据；不能据此关闭Elsie对UAT重做的担忧，也不未经来源将Weave与11月9日摘要中的Theresa Wang逐人对应。

### 排期与阶段范围：保留材料内部日期差异

| 事项 | 本次材料所列计划／状态 | 当前采用方式 |
|---|---|---|
| MFP／OTB上线 | 邮件、P7标题、P24列2026年11月30日；P4贴签及P7阶段一图却列2026年12月10日。 | 11月30日继续是执行目标；记录12月10日图示冲突并待PMO澄清，不自行视为获批延期，也不能把上线标签直接解释成下次委员会日期。 |
| AP／DP上线 | P7标题及P24再次列2027年1月31日；P4另标“预期2027.02.01”。 | 旧1月31日计划在11月4日材料再次列示，不再说从未重新列示；两日期差异未解释，均不是上线完成或可行性签收。邮件正文自身没有AP／DP具体上线日。 |
| AP／DP配置开发 | P24更新为12月中旬完成；较10月23日PMO所报“11月同步完成配置”后移。P25预计12月10日前后即将完成配置／集成测试并开展UAT。 | 作为较新计划记录，没有具体12月15日承诺、正式变更批准或已完成证据。不能写成12月10日全部UAT完成或三系统接口上线。 |
| 详细设计与进度 | 邮件称AP／DP详设基本完成，P7备注称详设完成、正在配置。 | 记录项目方所报阶段；Central WOC、责任及实际数据验证仍待处理，不等于所有详设已签。没有新完成百分比，10月23日AP设计90%、DP开发29%、集成90%仍只作历史快照。 |
| 委员会治理 | 第七次计划2026年12月10日，回顾MFP／OTB上线运行及AP／DP配置测试；原定9月底第五次因管理层会议安排取消，期间以邮件及日常会议更新。 | 第六次已举行；第七次仅计划，未见会邀或已举行证据。第五次取消不改写为已召开，也不重排本次编号。 |

最新执行节点继续沿11月5日材料：11月13日UAT Sign-off目标、11月19日Go／No-Go、11月27日准备完成、11月30日切换；没有新回执证明节点条件已满足。11月9日新增的签收前Back test要求继续与上述计划衔接，不被较早会议概述豁免。旧“12月可用”描述也不等于正式交付证明。

P4为**DSC全项目路线图**：Phase 1含MFP、AP、DP；Phase 2含MEIO库存优化、Allocation以及Store Replenishment／Transfer；Phase 3含DC／Factory Supply Plan及生产采购／补货可行性。P7的“第一阶段财务MFP／OTB、第二阶段AP／DP商品计划接入”是部署步骤，AP／DP仍在P4全项目Phase 1内，不能混成同一种Phase 2，也不能套用Planning Tool Phase编号。总体图出现FG／RM OTB仅表明整体能力，不扩大当前成品OTB上线范围或证明未来预算已批。

P7细化AP为**中模×门店**的组合与在售期，DP为**中模×地点×周**的需求及采购；销售／库存预估上卷至MFP，采购金额上卷至成品OTB，比较打和后再细化区域／渠道。不同层级不能统一简写成全部SKU或月度。P24后续测试培训／上线准备延至1月底附近、2月试运行、随后FY28启用及Enhancement，仍只是计划示意，不从图形条段另造精确日或完成状态。

### MFP目标打和、Dashboard与手工过渡

**MFP颗粒度及待决责任（P17）**：财务按市场×渠道×业务分类制定目标；Global商品按市场×渠道×系列制定目标；在市场×渠道×业务分类进行打和，再传递至AP指导组合及宽度。由Corporate Merch还是Regional Market Merch输入商品目标并打和，页面明确为待决项。不能省略业务分类维度，或推定任一方目标无条件优先。

**Dashboard分阶段（P8—14）**：按Rel1财务数据、Rel2 DP滚动数据推进，整体管理链涵盖RSV Target Review、Inventory Analysis、OTB Overall Analysis、Demand Analysis、OTB Gap Analysis和Demand／Supply Schedule，贯通销售目标、库存、需求缺口、OTB投入及供需安排。页面没有逐项划定六类分析各自完整交付期，不能仅按排序将前三项固定为Rel1、后三项固定为Rel2承诺。邮件明确管理上需要**周度**观察月内销售、生产及交付变化，并按货类、系列、SKU分析。截图为设计／示例展示，均为月度视图，不能证明周度、所有维度或全部功能已经交付或验收。

P11的币种标注沿用原稿、待确认，不能据“$”认定已确定USD或HKD。P12需求增量成因只解释需求侧，不等于全部OTB差异；新开店、门店要货、促销Uplift等为演示归因标签，正式使用须按已批准输入口径，不能直接变成已批AI Driver或自动因果归因功能。目标库存差异来自不同需求基线，不代表覆盖政策另行调整。

P13示例中的“预计销售RSV”是新增情景展示，并非改写原需求预测；原始图片脚注声明不是已验收功能，且假设无替代、无跨店调拨、未满足需求不结转，正式测算须按商品、可用库存、到货时点及履约约束计算。页面底部有裁切，核对原嵌入图片后保留上述限制。图中差额按分类定位是“归属”而非原因归因；不跨分类调剂、剩余额度不强制用完属于情景假设，不能写成新批通用采购政策。P14部分工厂存量／已发单批次仍标待核对；图中示例金额、缺货影响、情景结果及供需安排不吸收为CTF实际数、已执行决定、到货承诺或统一算法。

**手工导入仅为MFP／OTB过渡（P15及邮件）**：财务业务用户提供／导入财务目标，o9项目组早期支持、CTF COE后续承接，覆盖填报、校验、转换和上传；图示支持安排未指定个人或证明交接完成。P15示意填报约30分钟、校验约30分钟、转换及上传各1分钟，属于方案估计，非实测SLA或全部用户操作已完成的证明。标题／操作说明以AI SF上线为过渡终点，背景却写Planning Tool上线前无法自动集成；两个触发条件未对齐，须明确自动衔接依赖、可用数据、接口及切换责任，不能自行选一个日期结束手工。

P15简化时间轴显示2026年11月至2027年4月后继续向右箭头，没有AI SF上线旗帜；不能把4月当上线承诺或取代AI SF现行v2.5的2027年8月M4验收／上线计划，也不证明Planning Tool上线即会提供全部接口。三系统仍需统一口径、时间粒度、输入输出及边界。**MFP财务目标临时上传不扩成AI SF接受FP&A常规Excel调整／Driver上传**；Ivy关于人工收集信息应数字化进入AI的要求、PT Phase 1边界、SF002三供应商会已举行且集成一致的签收前置继续有效。

### AP：从经营目标、商品宽度到具体店货匹配

P19—20进一步展开方案链，仍待配置及实际门店／商品数据验证：

1. **店群**采用商圈、销售等级、门店ASP等级、分店形象四维；城市等级保留为筛选属性，不增列成第五个分群轴。图示建议不等于分群主数据与结果已获确认。
2. **总宽度**由已发布MFP目标结合销售效率计算参考，业务分类与系列分别核验同一店群总宽度，由业务确认。
3. **产品池与运营角色**包括老品保留／退出，跨年及本财年新品；老品设核心、热门、观察等角色与理想宽度。
4. **宽度／结构打和**协调店群总宽度与各标签理想宽度，再分配店群×运营标签×款数名额，不把每个标签独立最优直接相加当总目标。
5. **具体选款**先店群推荐并校验组合与目标差距；单店继承标签名额，按本店ROS重排款式。因此相同名额可选不同款，不要求店群所有门店持完全相同SKU。
6. **新品匹配及产物**重点系列按套餐，其余按中模×门店，最终形成门店×中模×生效时间。系统提供计算与建议，业务保留必要判断。

P20为教学算例：600万元目标、10店、6个月、ASP 5,000元；核心／热门／新品观察贡献40%／40%／20%，ROS 2／1／0.5件／中模／店／月，对应单模半年销售能力60／30／15万元，推导4／8／8个中模、共20个中模。业务分类11／9与系列10／10只是同20个中模的不同切片，不能加为40个中模，也不等同具体SKU款式数。目标、ASP、角色占比、ROS及宽度均为示例，不能写成CTF正式参数或已通过的实际组合。

### DP：26周需求、分段WOC、买货与财务OTB比较

邮件明确DP基于**26周滚动需求**，结合库存、在途／已下单、提前期及WOC，形成中央买货建议和商品OTB，再与财务成品OTB比较、打和及决策。此26周是DP计划用途，不替代AI SF约18个月／78周能力或Finance 13周Outlook，也不证明AI SF向DSC的输出／参数访谈已经完成。

P16的自下而上逻辑为：汇总中模在各门店的需求预测；业务输入Central WOC，以其覆盖期需求合计形成中央目标库存；**买货建议＝需求＋目标库存－库存－已下单**；“库存与已下单”框标注“门店＋中央库存以及已下单”，未进一步细分已下单的节点归属或RO／PO范围；按提前期前移下单，再以**买货建议×ASC**生成商品OTB，与财务成品OTB比较并进入图示OTB Committee决策环节。以上是方案逻辑，ASC估价／币种、库存所有权与范围、在途重复计入、约束及具体实现仍须可复核数据和业务确认；不据此认定11月2日／9日财务争议已解决，也不推定OTB委员会成员、权限或决策已批准。

P21的全局需求设计包含基准、促销、节假日、金价及门店数因素；列因素不证明全部算法有效或都由AI SF提供。**门店WOC支持门店库存及补货，Central WOC支持中央库存及买货**；中央覆盖期影响库存水位与有货率，备注仍要求进一步与业务讨论，需结合货类、提前期、有货率及实际业务验证。图中3周／6周都是中央仓无约束买货区域的覆盖期示意，不能硬配成门店3周、中央6周或相加为9周政策。

P22为NooS系统UI示意，演示WOC或目标库存、提前期、安全库存、到货建议及倒推下单。例用WOC 3周、提前期2周、安全库存1,000，Week 3原预计期末1,940对目标3,380形成缺口1,440，按OTB约束减90后确认到货1,350、期末3,290，并倒推Week 1下单1,350。该8周例子说明时间与预算约束，非真实订单、完整26周计划或生产验证；NooS名称沿用原页，不自行扩写。P25仍要求明确业务侧中央仓卖货策略及WOC，再推进预测、滚动及买货配置和UAT。

### 后续使用本轮记忆的核对重点

P5把YTD标成“累计库存周转”，并用年度平均销售消化库存次数解释，存在指标标签／定义疑点。保留为待核术语，不收为通用YTD释义，也不据此将已有财务周转天／月口径改成次数或接受其计算公式。

优先追踪四件套是否能逐场景对应、真实数据下AP宽度／新品／匹配及DP WOC／买货是否合理；澄清MFP／APDP日期差异与三系统过渡终点；明确目标输入、调整、打和及确认责任。现有Sampson任务继续是协调沈娜、Priscilla和o9完成签收前历史Back test，以及协同o9／孙方雨形成港澳海外数据和测试计划。该邮件没有另行把DSC整体实施管理交给Finance，也没有为上述新核对点补全个人PIC和硬期限。

本轮只更新共享工作记忆；保留其他四项目及全部历史来源，未修改原邮件／PPT、问题台账、Elsie tracker、需求清单或自动任务，未发送对外消息。

前版记录：版本：v50 · 2026-11-10。修订：合并11月10日两份跨模型记忆导出，补录门店六类Trendline场景、DSC签收前Back test及跨市场协调、Elsie tracker交付偏好；同时吸收赵秋红11月9日22:53的Week 1回复，更新Driver议题已获承接及清单自报状态，保留既有直接证据和全部历史内容。

## AI SF Week 1赵秋红回复：Driver议题已获承接

已读取[赵秋红回复邮件](https://chatgpt.com/library?file_id=libfile_8adf4632a0288191ba5b0c73f77a3b4a&account_id=personal)的完整正文及引用链，并检查唯一内嵌图片为意臣科技签名标志。邮件于**2026年11月9日22:53（香港／北京时间）**发送；引用链中的Ivy邮件显示17:30，与既存原MSG的17:29:43视为同一封来源，保留原件精确时间，不增加一次独立指示或确认。

本封真正新增三点：

1. **赵秋红称上周已整理assumptions／drivers清单**。这是供应商自报整理进展；本封没有附该清单，不能认定它已完整覆盖Ivy三类输入、业务回填已齐、逐项归属已确认或清单已签收。与原汇总“已有初稿，待业务回填后整理”衔接记录，不将“wrapped up”扩大为正式需求闭环。
2. **供应商明确承接Ivy的输入议题**，称这会是未来两周重点，可以在周三会议详细讨论。由此将此前“尚未见供应商答复”更新为“已回应并同意讨论”；未来两周是工作重点描述，没有给出新增硬性交付日或八项输出物全部完成承诺。
3. **周三指11月11日**，承接Ivy已提出的10:00—11:00参与及Driver输入讨论，但新回复没有重发完整议程或证明会议已举行。准确率讨论仍单独跟进，不自动合并议题或会议。

Ivy的完整Driver清单、系统自动填充／人工收集但数字化进入AI／假设三类输入，以及与历史Actual共同生成Trendline的要求保持不变。下一步仍需取得可复核清单、补齐数据来源与Owner、频率、输入途径及AI driver／PT adjustment／historical tag边界，并确认周三议程；这些是现有事项的推进，不新增重复需求编号，也不把邮件抄送Sampson等同指派其独立完成所有内容。本轮仅更新共享记忆，未修改需求tracker、业务逻辑Word或安排日历／自动任务。

## 11月10日跨模型记忆合并及当前增量

### 来源与取舍

本轮对照用户提供的[完整版记忆导出](https://chatgpt.com/library?file_id=libfile_5951dc1e5c388191be6dcee10749b6f0&account_id=personal)与[外发版记忆导出](https://chatgpt.com/library?file_id=libfile_26f08e0ea824819187b961f952cc33df&account_id=personal)，按账号级及各项目分片交叉核对当前共享记忆，完整版66段均已覆盖（账号级36、项目级30）。外发版65个，删除整段FY28预算指引及部分其他内容，另替换邮件地址，两者不是131份独立证据。

这些是用户提供的Claude二次记忆，包含不同日期的访谈摘要、判断与计划，不包含其全部原始聊天、项目附件、Obsidian或Linear内容。本轮未声称访问这些外部载体、重新听原录音或核验全部原文件。`[stated]`及较新的导出／updated日期不自动代表事实已验证、方案已批准或任务已完成；同源内容去重，原始邮件、已核附件与用户明确更正继续优先。11月9日已核准确率会议及会后邮件、Ivy 17:29的Driver输入要求保持有效，不被导出中的早期摘要覆盖。

外发版删除了FY28预算整节、Yetta关联一行、国内日报10月11日快照、Workday账户结构一节并移除邮箱，但仍保留项目、合同、供应商及人物信息；该版本名称不表示所有内容均已获准公开。删节是分发处理，不表示相关内部业务事实被撤销，也不据此删除当前内部记忆。本轮仅合并记忆，不执行文件中的历史自动化、发信或外部同步安排。

### AI SF门店Trendline讨论清单收敛为六类

来源为项目01 `areas/ai-sales-forecast.md`末节及`areas/sbux-reference.md`。导出记录：Ivy于11月9日Teams列出五类门店，Sampson提出三项补充；当晚Ivy认为“老店新开”和“Go dark”不需单列，经营模式转换需要，故当前讨论清单为以下六类，拟11月11日继续讨论。

| 序号 | 当前讨论类别 | 尚未确定的边界 |
|---|---|---|
| 1 | 现有店／开业满xx个月 | xx月尚未给定，不直接等同按完整财年定义的同店。 |
| 2 | 开业不足xx个月 | 月数门槛及成熟曲线仍待确认。 |
| 3 | 未开业门店 | 预测所需计划、占位标识及新店方法仍待设计。 |
| 4 | 翻新中、将重新开业的门店 | 翻新期间、重开时间和预测处理仍待细化。 |
| 5 | 关店 | 关店前后销售与邻店承接规则仍须确认。 |
| 6 | 经营模式转换 | 涉及直营、加盟寄售、加盟批发之间转换；历史连续性、REV及其他指标处理仍待定义。 |

以上为二次记录中的业务讨论范围决定，不是六套算法已批准或功能已实现。“不单列Go dark”不等于取消台风／临停等历史标签或要求把停业零销售作为正常需求；“不单列老店新开”也不等于相关门店无须覆盖。经营模式转换与开店／翻新等可能重叠，类别优先级及处理顺序未定，不宣称六类天然互斥。

对应讨论表的用户要求：三列 **Store Type／Description／Previous Project Know-how**；先中文再英文，经验列借鉴以前项目中类似门店的逻辑并结合CTF应用，成品该列不出现“SBUX”字样。此为这份表的呈现要求，不代表删除内部来源追溯，也未在本轮生成或交付此表。导出称Ivy请Sampson周三提醒她讨论；记录为会议跟进线索，不冒称已设置提醒或已加入11月11日10时议程。

### AI SF周会的补充跟进线索

导出项目01补录11月6日首次周会内容：Sampson要求按每个场景列输入、输出、颗粒度、数据流及依赖的Excel大表，并将会前清单提前约1—1.5天提供；赵秋红答应整理“大宽表”，实际交付待证据。新洪希望次周先有至少到维度的初步数据需求及DSC字段可用性判断，供应商称约11月20日明确，两者尚未对齐。孙方雨指出尚未安排DSC业务场景访谈，须明确AI SF向DSC提供哪些输出、AP／DP参数是否参考AI SF；该问题未闭环，不能直接写成AP／DP全部由AI SF驱动。

三供应商会“仍按12月初”及待约11月20日数据需求明确后再约均为计划线索，不是正式会邀或签收前置已满足。导出还记Ivy不参加11月13日周会，作为历史参加安排线索，后续以实际会邀／回复为准。同日100K及三系统共同版本命名已有Sampson11月9日10:15直接邮件证据，按该既有专节执行，不重复新建需求编号。

### DSC库存与周转争议的新增说明

来源为项目03 `areas/dsc-project.md`对11月9日12:59—13:34讨论的二次摘要。记录Elsie强调财务库存与周转只看仍归属CTF的存货；加盟商取货、确认REV时，相关库存已转出CTF、成本在同月体现。她关注终端RSV与批发REV的时间差，以及加盟商不一定全量取货、未取走货品仍压在CTF的情况，认为不能仅由RSV推算并机械扣减批发库存。“只取八成多”为讨论例子，不设为参数；REV视角也不代表完整周转公式已定或分母一律改用REV。

o9在摘要中回应：牌面价换算已区分经营模式，自营／加盟寄售用RSV推、加盟批发用REV推，认为已考虑时间差，并拟向Angie（安琪，完整身份待核）确认；三模式的RSV、REV、当前库存分别保存，但OTB计算不按自营／加盟分开。此为供应商解释及待核动作，没有样例复算、公式／代码或Finance接受证据，不据此关闭11月2日对二次扣减的质疑，也不把10月30日方案认定为已批准或已否决。

### DSC签收前历史Back test及Sampson待办

**后续直接证据：**11月20日周会已展示差异，仍需逐表复核并以邮件确认后推进UAT完成确认；见本页最新专节。以下保留11月9日二次摘要当时的状态。

摘要记录Elsie要求用上半年4—9月的RSV、件数、批发率等输入，按现有系统逻辑生成期末库存与OTB，再与实际库存及实际OTB比较；差异较大则修正逻辑。**Elsie认为完成该验证才算真正完成财务UAT，请Sampson协调内地沈娜、Priscilla和o9，争取一两天内取得结果、赶在11月13日签收前。** 当前仅记录要求及目标，未见数据已齐、结果已出或回测通过证据。

- 3%／5%只是Elsie举例，按比例还是金额、正式容差、数据版本／期间／范围／估价基础，以及“实际OTB”的可比定义仍待明确；不能记作已批准验收门槛。
- o9称静态数据UAT原不含此回测，但可以开展，需要Finance指定人提供数据及业务判断。双方对UAT完成的口径尚需衔接，不能把供应商功能测试完成等同财务接受。
- Sampson据摘要提出按范围区分：CN做过供应商场景测试，bug及UI仍需关键用户复测；港澳卢傲环的数据仍在准备上传。Back test可与演示并行，但都要有明确结果。
- 本项为DSC库存／OTB历史验证，与AI SF预测准确率验收回测是不同事项，不能共享一套阈值或互相代替签收。
- Priscilla是11月9日新回测安排中的参与人；不倒写为10月15日已承担正式测试／签收，也不恢复用户从10月15日发布稿删除的配套安排。

### DSC演示、海外范围及顾问影响

| 事项 | 导出中的最新安排 | 当前状态／限制 |
|---|---|---|
| 11月10日端到端演示 | 保留财务→商品→成品OTB流程及职责讲解；回测结果出来后另约分析。 | 未见已举行证据；演示走通不能代替数据合理性、回测或签收。 |
| Release 1业务校验 | Elsie要求测试人判断真实数据的OTB与周转结果是否合理，发现异常及时反馈；o9表示会提示，也请Elsie强调。 | 功能通过、问题关闭、结果合理和最终接受分别取证。 |
| 港澳／海外UAT | Sampson、o9项目侧、孙方雨核实数据与剩余测试、形成计划，评估能否在11月19日Go／No-Go前完成，再供管理层判断上线范围。 | Elsie同意继续协调并要求列清各节点、已过／未过范围及Workaround；不等于批准延期、分批上线、缩减范围或豁免11月13日签收要求。 |
| 外部顾问MFP／OTB调研 | 摘要提Theresa Wang等；Elsie此前只介绍RSV／滚测财务流程，尚未讲o9具体实现。商品自下而上与财务自上而下两个MFP视角需对齐。 | Elsie担忧大改导致UAT重做；军爷拟11月10日见顾问、随后专题说明现状，尚无重设计／重测批准或会后结果。 |

Sampson新增跟进重点为：①协调内地与o9完成可复核的Back test；②与o9、孙方雨明确港澳／海外准备及11月19日前范围决策所需计划。Elsie在此情境倾向15—30分钟快速catch-up，不扩大为所有沟通都不得使用邮件。

o9当场“只剩两条重要业务问题”的说法指加盟批发库存和牌面价／成本价两条财务逻辑，不覆盖当前已核的11月5日71项问题快照、24项未关、6项P2及两项上传ADO拟12月底修复。没有新的完整清单、复测及批准例外，继续保留原问题和治理条件；回测也不自动关闭RO／PO占额、期初成本、上传问题或海外覆盖。

### 用户偏好与历史项目参考

- **Elsie tracker下载要求新增**：项目03 `areas/elsie-follow-up.md`记用户11月9日要求每次更新都提供可下载Excel，每日任务无内容变化也提供当次文件。继续按当前实物样式、稳定编号和Raised Date增量维护；本轮没有更新该表或改变其自动任务。
- **跨项目一致性延续**：复盘及更新材料时同时核对AI SF、Planning Tool、DSC、Project Connections及Vivian跟进；一个事项有一个主归属，跨项目只说明依赖与影响。原文的“所有交付可下载、在线文档同步提供Word”作为文档交付偏好保留；11月12日导出补记用户11月11日重申适用于所有项目及未来需求，不把本次记忆收录当作新报告需求。
- **SBUX作为独立参考**：在AI SF调研中主动识别有用的旧项目设计，但不变成CTF需求、决定或待办，不带入杉数科技相关材料。导出提供SBX-001—105及知识分卷、参考映射路径，仅为检索线索，本轮未读那些源文档；不得声称已核验105条设计。4-4-5财历、跨月周与Dummy Store等方案先验证CTF适用条件，不能照搬或把未核参考稿变为定案。

### Planning Tool与全局记忆的少量补充

导出记Sampson于11月6日向测试人走查UAT场景，并通过邮件／Teams征集11月11日下班前补充场景；这补充了已存的反馈期限及沟通方式，不表示所有场景已收齐、Novus脚本已完成或UAT已通过。当前仍以已核v2.1的80项功能、7项脚本要求、13条E2E及18个业务场景为准。

11月6日Forum的业务重点此前已按原转写吸收。本次导出的员工调研行动细目留作回查线索：阿福问答与FP&A对口服务、内部职位信息、季度发展对话、HR胜任力模型，以及预算完成后推进团建；这些是当时宣导／行动方向，不是已落地事实或Sampson新任务。Rebecca Chu／朱秋华的中英文对应、其他新人身份、T&E细则及新增系列英译均未在本轮核原始政策／主数据，不能据二次导出扩充人员权限、报销依据或系统配置。

旧项目参考文档名`FP Logic Enhancement`、`EP Logic Enhancement 0910`、`Store List Recon Solution`、`Dummy Store Weekend Closure`及`New Storelist & FF Logic Enhancement`保留为检索词；未读内容不用于确定CTF规则。导出中的“同店=SSSG”仅是来源简写，SSSG本身为同店销售增长指标，不替代CTF同店资格定义。

### 本轮合并继续保留的较强证据

| 主题 | 合并后仍有效的当前口径 |
|---|---|
| AI SF价带、准确率及Driver | 11月9日直接邮件已提出已售ASP高于100K的数量／金额标签；币种及边界待核。准确率Q25、mix偏差Q75及有限样本达标判定分别处理；Ivy三类输入与逐项AI driver／PT adjustment／historical tag仍待设计和确认。 |
| AI SF排期与集成 | v2.5的2027年2月M2、8月M4验收／上线、11月M5陪跑验收保留为现行计划；不回退早期样例。12月初三方会未有正式日期，SF002会议举行且集成一致的签收前置未关闭。 |
| Planning Tool | 保留v2.1、Low≤3、Karen 1月8日评审计划、库存100K口径、首个Forecast月手工Currency realignment与Phase 1重提边界；23模板工作稿Finalized不等于业务签收。 |
| DSC | 保留11月19日Go／No-Go、71项问题及24未关／6项P2的最新完整快照和上传ADO计划；演示、功能测试、历史回测、市场覆盖与签收各自取证。 |
| 人物、模板、预算 | 按已核来源保留Zoe中文名、黎新洪英文Li Xinhong及10月23日周报母版；FY28 FX逐币种核方向，不采用旧导出“一律每1HKD”的概括。人物观察不变成固定人格或新增权限。 |



## AI SF Week 1汇总及Ivy的Driver输入要求 2026年11月9日

### 来源与确认程度

已读取[赵秋红Week 1汇总原邮件](https://chatgpt.com/library?file_id=libfile_dface268e21c819191d21f092d5091a3&account_id=personal)及其内嵌《业务调研周总结_中文版.docx》（正文、表格与8张表格图片），并核对[Ivy回复](https://chatgpt.com/library?file_id=libfile_b155981514308191a5fadd10365c915c&account_id=personal)。原邮件于2026年11月9日16:57发送，Ivy于17:29回复（香港／北京时间）。回复所引原邮件与独立原件同源，不计为两份独立确认。中文图片部分右侧截断，部分长表只保留上段；英文正文可提供更多内容，但不能称中英逐格完整一致。

供应商汇总覆盖11月3—6日，列11月3、5、6日三场业务调研、约4.5小时；这是本汇总统计范围，不据此修改项目全部场次编号。阶段为W1—W2现状梳理与数据清单确认。**邮件供Anita审阅，Ivy的“Thanks for the summary”不构成对所有口径、假设、流程或交付状态的签收。** 新增直接管理要求以下方Ivy原文为准；供应商所述共识、草稿、未来安排分别保留状态。

### Ivy明确新增的要求与时间

Ivy要求讨论Driver如何作为输入进入AI Sales Forecast，并先列出**完整Driver清单**，按以下三类梳理：

| 类别 | Ivy举例 | 明确要求／尚待设计 |
|---|---|---|
| System populated 系统自动填充 | Holidays、CNY、Chinese V days | 明确哪些Driver由系统自动填充；不等于相关数据源、接口及维护机制已落实。 |
| Manually collected 人工收集 | Store opening、closure、renovation | 信息可以由人工收集，但须以数字化方式进入AI SF，**不能依赖FP&A通过Excel上传**。具体入口、来源部门、提供人、审核和集成方式待设计，不能自行宣布全部改用某个API或某个系统。 |
| Assumptions 假设 | Gold price | 明确假设的提供与输入方式；金价是例子，不代表假设清单只有金价，也不说明金价应由模型自行预测。 |

**这些输入应与历史Actual共同用于生成Trendline。** 这进一步书面确认11月3日Ivy的方向及11月4日Sampson的更正：不能把AI SF说成只读历史数据、所有未来假设均在Planning Tool处理。仍须逐项区分AI driver、PT adjustment、historical tag，并确认同一因素不同用途、更新频率及防止重复计入的规则；本邮件没有批准所有Driver的算法有效性、优先级或最终系统归属。

三类是Ivy要求的输入梳理方式，与“预测／仿真／解释用途”“Must-have／Optional”“已验证／待验证”等原字段是不同问题，后续清单应一并衔接，不删除既有字段。人工收集与数字化输入并不矛盾；这一要求也不禁止当前调研共享历史Excel样表，或否定原始资料仍由业务部门手工维护。需解决的是未来不能把FP&A变成经常整理并上传Excel的输入通道。

Ivy明确计划参加**2026年11月11日（周三）10:00—11:00**，希望留时间理解上述输入，并要求若Week 2没有覆盖此主题须告知她。此为本人明确参加意向与议题要求。11月9日22:53赵秋红已回复承接并同意周三详细讨论，正式议程更新与会议完成仍待证据；与准确率专题“拟周三继续”分开记录，不能自动合并为同一会议或将10点套给准确率讨论。

### Week 1供应商汇总新增的交付状态

以下八项是供应商对两周流程场景调研输出物的自报状态，本轮没有取得全部对应成品或签字，不能视为验收完成。

| 输出物 | 供应商报告状态 | 应保留的内容要求 |
|---|---|---|
| 维度与KPI定义 | 已有初稿 | 能确认的先整理，未定项列Pending及确认人。 |
| Driver清单整理版 | 原汇总：待业务回填后整理；22:53回复称上周已整理清单，实物及业务确认未见 | 因子、更新频率、提前预告期、必须／可选及假设转数字的判断规则；加上Ivy本次三类输入和进入AI的方式。 |
| 需求跟踪清单 | 已启动 | 需求、优先级、提出人、确认人及状态。此为vendor清单状态，不等于Sampson现有tracker已更新。 |
| As-Is流程图 | 初稿已出 | 年度预算及季度／月度调整、V01—内部Review—集团提交的现行链路。 |
| To-Be流程图 | 初稿已出 | 与As-Is保持同粒度；不确定环节用虚线并说明原因，不能画成已确认实施流程。 |
| 数据清单及数据字典 | 未启动 | 字段名称、含义、计算逻辑、来源、责任部门、频率。 |
| 核心口径冻结确认单 | 待启动 | RSV→REV、同店／次新店、关店承接及货类×店属性×店龄逐条列示、待双方确认。 |
| 待决事项及风险清单 | 已有初稿 | 层级预测、周度滚测定位、财年对齐、版本命名，附影响与建议处理时间。 |

“部分定义具备冻结条件”是供应商判断；其本人仍列确认单待启动、同店定义待Finance确认，因此不更新为口径已冻结。原文“四项风险”标题下实际列出三项风险；不补造第四项，亦不把四项待决自动等同四项风险。

### 业务理解与已知更正的衔接

1. **场景及预测跨度不缩减**：汇总称“四类”，是把Quarterly与Monthly合写；继续保留Budget、Quarterly、Monthly、Weekly、What-if／Sensitivity五类场景和各自版本规则。16个月以上是预算覆盖需要，不替代约18个月／78周的既有能力；13周预测方向与早期“33周”稿件差异仍须在正式材料中改正。Weekly现状表仍多项TBC，不能认定目标拆分及来源已定。
2. **现状分配与未来输出分开**：当前预算／滚测通常按货类×店属性汇总、地区再分配到门店，不单列产品线或子品牌，不表示AI输出不需要子品牌／系列。所有有标签系列可输出的原答复继续保留；Top系列验收KPI是11月9日另一封准确率邮件的再议提案，不因此缩减输出能力。先高层预测再分配是供应商所记倾向，仍由回测验证后决定，不写成已选定模型方案。
3. **年度与滚测目的不同**：年度集团目标自上而下分解，季度从最新经营情况自下而上滚出，与预算允许有差异，仍须按业务流程Review。季度表的6+6约8月启动与正文“5月中至6月底”属不同轮次／表述，需按具体周期核实；不是统一季度SLA。月度约2日取Actual、4—5天编制、次周一前毛利层提交、约13日集团Review是现状描述，不代表每月已批准固定日期。
4. **三系统链路是目标方向**：AI Trendline→Power BI分析→PT调整→回传AI形成目标→自动发布并衔接DSC，需进一步确认实际接口方向、粒度、Store ID、日周月、版本及触发点；箭头不能证明每段均经过Power BI或集成已落地。继续沿用同日共同版本命名要求SF008、PT Phase 1无外部集成、错峰数字化备用流程及SF002签收前置（三供应商会实际举行且集成一致）。
5. **历史标签的工作方法未变**：先由Yichen／ICC分析异常与分类、Finance验证，不能要求Finance为所有门店逐条追溯；需区分系统已有开关店日期、人工翻新台账和无标记的临停／台风等。模型推断不是已经证实的原因。3—5年历史及优先疫情后数据仍是供应商建议，缩短训练窗或降权需验证；不把材料中的5,000家当正式覆盖数。
6. **关店承接率不是冻结参数**：需求表写地区估40%—50%，字典写约60%，分别保留为访谈估计／例子，均缺少统一场景和验证；不能取其一作为全国固定比例。需要核商圈、受影响门店、时间滞后及净影响，不能将总承接额与新增销售重复加。
7. **库存影响不能据此降权定案**：汇总从调货等业务特性推到缺货影响有限、初期库存因素可降权；此前Anita已纠正为“现有数据无法看出缺货损失多少”。没有新验证证据，不以供应商汇总代替该更正，也不将Actual视为无约束需求或取消库存约束。
8. **商品关系需要主数据验证**：汇总称货类之间不直接转换、系列内SKU可增减但商品不跨系列，先记为业务陈述，历史重分类、标签更改和有效期仍需字典／数据证明，不直接成为不可变模型约束。
9. **指标与人工调整边界继续保留**：AI以RSV为主，REV按经营模式衍生，NGP出现在现行财务流程不自动扩大AI交付范围；加盟=批发+寄售需防重算。同店按财年及适用同店池核实，不能等同滚动12个月。Flex是调节项、Channel是真实的四区外销售，均需保留适当人工干预，但不能将Channel当虚拟差额或把Flex等同Dummy Store。

### Week 2跟进及责任状态

日期按汇总覆盖11月3—6日及W2理解为11月9—13日；由于邮件11月9日才发送，英文“next week／next Tuesday”存在相对日期歧义，应结合既有约定使用，不无依据推迟一周。

| 跟进 | 原邮件责任 | 当前记录方式 |
|---|---|---|
| 上传已知workbook、KPI、假设清单到共享目录 | Finance：Rita、Anita | 汇总写下周二中午，即按W2理解11月10日中午；既有11月5日纪要为11月10日例会前先交初版。两个时点待衔接，不扩大为全部资料齐套或已交付。 |
| 月度滚测偏差与What-if访谈 | Yichen／Finance | 汇总目标周五下午，即按W2理解11月13日；会议完成待证据。 |
| 完整年度／季度套表及编制日历 | Rita | 带必要公式及脱敏Actual，W2计划，未证明资料已全。 |
| 翻新台账字段、年份、分类及审批记录来源 | Rita向Engineering／Store BP核实；Yichen整理规则 | 核历史覆盖能否与销售匹配；无统一完成回执。 |
| 数据湖样本 | ICC | 供团队确认可用性、结构、字段及粒度；不是全部数据接口已通。 |
| 财年／自然年及3月31日处理 | Yichen与Rita核实 | 待形成适用日历规则；不能据此笼统认定CTF全部财年定义未知。 |
| 各场景版本定义／命名建议 | Yichen | 衔接五类场景及AI SF／PT／DSC共同命名，Finance等相关方确认。 |
| 金价表、Discount专题及Driver回填 | 邮件分别列Finance提供金价、Owner栏“ICC?”；Rita跟进Discount；Anita／Rita回填Drivers | 金价责任存在问号，不能指定ICC为已确认业务Owner；数据项和算法责任逐项确认。 |
| 11月11日10:00—11:00讨论Driver输入 | Ivy向赵秋红提出，相关业务／ICC协同 | 赵秋红22:53已回复承接，称未来两周重点并同意周三详细讨论；仍需落实议程和清单实物。Sampson可追踪入口、Owner及待决项，属职责衔接，不冒称邮件直接指派他独自交付全部Driver。 |

**复用重点**：完整Driver清单不仅列“影响销售的因素”，还要说明谁产生数据、如何进入AI、何时更新、怎样与历史Actual共同形成Trendline。Ivy新增要求属于输入流程与责任设计，不能仅在需求表加一个分类列就视为闭环。本轮仅增量更新共享工作记忆，未改原附件、需求tracker、业务逻辑Word或日历／自动任务。

## AI SF准确率与验收KPI维度讨论及会后补充 2026年11月9日

### 来源与当前状态

已核对[11月9日会议转写](https://chatgpt.com/library?file_id=libfile_2368ecc96b3881919aff1b5359995096&account_id=personal)、[孙永琨会后邮件](https://chatgpt.com/library?file_id=libfile_2162062f77e48191ad68708d97c4c71d&account_id=personal)及用户随后补充的[准确率及验收标准工作簿](https://chatgpt.com/library?file_id=libfile_fa9ec3aa009c8191a0ce0b0abd9fb606&account_id=personal)全部三个sheet。原[CSV](https://chatgpt.com/library?file_id=libfile_640a103b0bc4819196038dbe17e34f15&account_id=personal)中文字符已变成问号，维度内容以Excel核对，不猜测乱码。另附[录音](https://chatgpt.com/library?file_id=libfile_ff48674c12588191b3ea0c22dd02902f&account_id=personal)留作原始追溯，本轮未独立听录音；转写中的说话人编号、误转人名及术语不能全部视为身份确认。

原会议由Sampson邀请，计划11月9日13:30—14:00；转写记载实际录音13:38—14:15。孙永琨于当日15:03（北京时间）发送文档链接与会后补充，收件人为Sampson、黎新洪、Rita，抄送覃茜。**会议顺序是先确定业务考核维度，再提出阈值供老板复核；本次不是最终验收标准签收。** 原有适用SOW／启动材料中的全国92%、门店85%及75%考核点要求不因本次讨论被取消；工作表将数字扩展至新增层级、时间窗和品类的适用性仍属草案。

### 业务维度与会议方向

| 主题 | 本次新增或澄清 | 状态与复用边界 |
|---|---|---|
| 总量与结构分开 | 全货类总量考核预测准确率；货类结构用预测占比与实际占比的绝对差。 | 工作簿列qty／RSV／ASP，但实际mix算例仅展示RSV；不能自行把ASP当可加总指标计算份额。 |
| 地理与店属性 | 全国、四大区、钟表、门店；补充独立店属性：自营、加盟批发、加盟寄售，并交叉到如“东区×自营”。 | 钟表是业务条线，不是第五个地理大区；电商不在本次范围。工作表总量列“（四大区+钟表）×店属性”，mix交叉行只列“四大区×店属性”，钟表适用组合仍须明确。 |
| 同店 | 同时保留“全部门店汇总”和“同店汇总”两行；财务关注如“东区×自营×同店”的销售总数，不是新增逐家同店考核。 | 次新店／新店暂不独立加该类汇总KPI；不表示删去预测输出。mix无需再按店龄拆；同店具体门槛及考核样本仍待确认，不能把讨论中的高于85%或接近92%写成决定。 |
| 业务大类 | 工作簿五类为黄金类、定价金类、镶嵌类、钟表类、西铂金类；会上从四类讨论并补充钟表。 | Rita拟核对门店业务KPI的大类定义，使财务与业务分类一致；并非已完成核对。 |
| 业务小类 | 优先F、R、IF、RU，加“其他业务小类合计”兜底。IF为工艺金章金条，TF为投资黄金；两者不同。 | 会上曾提议单列TF，随后因金额小撤回，最终讨论方向仍为四项重点加其他；TF不单列不等于不在数据范围内。 |
| 定价珠宝 | 财务关注其RSV占比；会议解释为剔除黄金类（讨论涉及F／IF／TF）和钟表后其余相关货类，包括定价黄金。 | 可从业务大类组合推导；与“定价黄金R类”不同。家品等边界在转写中不清晰，需核正式分类字典；没有批准新增独立定价珠宝验收行。 |
| 100K高价货 | 纳入价带考核讨论，需看其销售及货类结构，并结合地区、店属性；业务现行高价货预测还涉及Qty、ASP、REV、NGP等。 | 关联SF001，延续当日上午邮件已明确的“已售ASP高于100K”需求；管理层看哪些财务指标，不等于全部改为AI独立预测／验收责任。币种、含税／折扣、恰好100K分档仍待定。会上倾向高价货不必细到门店，工作簿C28仍保留门店，须下次确认。 |
| 直营销售占比 | 财务关注其变化，会中认为可先由店属性总量准确率覆盖。 | 未新增独立直营占比阈值；总量与比例的数学关系不构成两个验收标准严格等价。 |

### 会后重新提出的子品牌与重点系列

会议05:17—05:40的业务观点是子品牌已并入四大区，暂不单列子品牌KPI；**孙永琨15:03邮件随后重新提出**：SOW要求输出子品牌，建议在总量部分设置子品牌KPI；同样建议讨论是否选Top重点系列设置KPI。因此工作簿C7“子品牌”是会后新增提案，不能按会上意见直接删掉，也不能写成已批准。

重点系列列为“Top8？”：传承、传喜、传福、故宫、生肖、锁愿、万相、ING（KPI sheet C47:D54）。问号保留，选取依据、数量、名单和门槛均待讨论。邮件是孙永琨对SOW的引用，本轮未以工作稿替代有效签署SOW逐条核验；“要求能输出该维度”与“每项均有独立准确率验收”分开。此提案不缩减既有“有标签系列可输出”的能力要求。

### 数字、分位数与计算方式

- **全货类准确率**：KPI sheet第4行及计算sheet E9:E10用过去12个FP准确率的25分位数（Q25），要求不低于门槛；**mix偏差**用第15行及mix sheet D22:D23的75分位数（Q75），要求不高于门槛。FP是预测起点，不自动等于自然月；月度示例才是12个月。不能把准确率与偏差都写成Q75。
- **mix是百分点差**：mix sheet B3及G5:G8明确为 `ABS(预测品类RSV/预测总RSV − 实际品类RSV/实际总RSV)`。例如70%与73%相差3个百分点，不是70%乘3%的相对误差。币种、时间和组织范围应一致；这是公式成立的解释，不是新增已批准控制条款。
- **72,000是考核点数示例**：KPI sheet B1写“维度个数×FP个数”，以12×6,000举例，支持既有72,000个考核点而非72,000家门店的更正；54,000仅是其75%的算术数。全国示例为12个FP；跨店样本为FP×门店，不自行改成每家店须9／12达标，也不认定实际在营门店数为6,000。分母还需界定适用门店、缺失／零销售及例外。
- **“75%达标”与分位数算法需统一**：会议用12点中9点说明；Excel用`QUARTILE.EXC`插值。有限样本下两者不总是严格等价。B1还笼统写75分位数，与准确率区Q25有表述差异；正式标准应指定判断方式及边界，不能凭该句改掉明示公式。
- **草案数值**：KPI sheet D6:L10为92%；门店D11:K11为85%，L11（未来4—16月）为82%；所有mix行暂为3%。会上提到较细层级可放宽至5%，仅属讨论，未确认替换3%。这些草案的新增适用范围不能自动扩大原合同约定，82%也不是全部门店预测统一降标。
- **时间窗未定**：表列未来1—4周、5—8周每周、9—12周每周、未来3个月月均、1—13周加总、4—16个月加总。上方标题写“未来4周每周”而下方延伸12周；下一次需确认保留范围、滚测频率及各窗口。未来4—16个月共13个月，不能直接称为完整未来18个月验收。
- **工作簿算例不是模型成绩**：前三个月示例使用各月准确率／mix偏差的算术平均，不等同先汇总预测销售和实际销售后再计算误差；总量单点准确率本身的完整公式、零值处理和加权规则也未在三个sheet中明确定义。“Yes／No”为样例文本，不是实测通过证据。表内“2027.03上线”、回测／盲测／质保时间轴不更新现行v2.5计划（2027年8月M4验收／上线）；正式日期须另核。

### 尚待决定的回测与Discount问题

1. **历史management initiatives／judgement怎么处理**：Actual包含举措影响，需先定义验的是AI baseline、含driver结果还是人工调整后的forecast，以及举措归AI SF还是Planning Tool。会上讨论剥离Actual中的举措与让模型学习历史举措两个方向，倾向后者但未定规则。不能记为已批准删除举措、已批准全部让模型学习或已确定系统责任。
2. **回测时可用哪些信息**：讨论在已知真实开关店、价格、库存等条件下回测，与实际比较；使用哪个历史时点、哪些当时已知／事后已知输入、数据区间、举措标签及转换规则仍未决。需要区分“给定真实假设的模型解释／回测能力”和“站在当时信息条件下的真实预测能力”（复核解读，非会议新增决定）。不能把两类结果直接等同，也不能把训练期成绩当独立验证成绩。
3. **Discount是否单独设KPI**：会上财务观点偏向关注最终预测结果、Discount作参考；另有对Ivy预期的转述认为应先预测折扣。尚须财务内部及管理层确认，并界定折扣率／折扣金额、计算方式和AI责任。不能因该观点认定供应商无法预测折扣，或认定Ivy已批准不考核。工作表B34仍为“discount?”。
4. **Consistency**：工作表B35仅留英文占位词，无定义、公式和阈值，不自行扩写成已批准的跨层级一致性验收条款。 **后续更新**：11月16日内部讨论已将其明确为同一目标期间跨预测版本的稳定性，并补充总量变化；正式公式、适用条件与阈值仍待定，详见11月16日准确率专节。

### 下一步及Sampson衔接

孙永琨邮件已列周三继续讨论的六项：子品牌、Top重点系列、产品／地理等维度遗漏、时间维度、历史回测举措／judgement、Discount。结合11月9日会议及邮件，“周三”记为拟2026年11月11日，具体时段／邀请未确认；不因转写一次“下周三”口误推迟为11月18日。

- Rita复核当前框架是否覆盖日常及管理层报表需要，并核门店业务大类；会上表示翌日再看，仍无完成回执。
- 孙永琨已发送准确率文档并补充两项提案；待继续修订、讨论和确认，不能将“已发文档”标成“标准已定”。
- Sampson可衔接Rita／Finance补充、协调周三议题及后续老板确认；这是依据其会议组织与财务桥梁职责整理的跟进，不新增其独立批准权限、硬截止或已发送邀请事实。
- 本轮仅更新共享工作记忆。未修改原工作簿、需求tracker、业务逻辑Word、任务状态或定时任务；今后复用时把本节的已发生事实、业务方向、会后提案及未决项分别带入。

## AI SF 周会补充邮件及当前需求口径 2026年11月9日

**来源及状态**：Sampson于2026年11月9日10:15发出的《回复 Sales Forecast Project Weekly Meeting》邮件截图。[原始截图](https://chatgpt.com/library?file_id=libfile_ae798057c4188191aedbf514b8435e67&account_id=personal)。邮件要求赵秋红将以下两项会议内容补入minutes及action list，明确均由Ivy提出。该截图证明Sampson已经书面提出要求及跟进分工，尚无vendor接受、修订回执、数据齐备或设计完成的证明。未列具体截止日。

| 当前事项 | 书面要求 | 责任及后续安排 |
|---|---|---|
| 100K以上商品分析 对应SF001 | Sonia／Karen将查看100K以上商品作为关键KPI。AI SF trendline需按product category设置tag，区分已售商品中ASP高于100K的数量及销售额。该100K是本封邮件明确提出的门槛，当前不能继续笼统写成仅为示例。 | 依赖ICC历史数据。Xin Hong（黎新洪）向ICC确认数据可获得性；逸晨Yichen提出tag设计。Planning Tool及DSC可能受影响，具体改动范围尚未确认。 |
| 三系统版本控制 对应SF008 | 明确哪版最终trendline推送Planning Tool，哪版Planning Tool结果返回AI SF并继续流向DSC；邮件明确要求三个系统采用共同版本命名规范。 | Yichen纳入调研计划的version control专题，并加入三家供应商会议议程；具体命名方案、映射及发布规则尚待提出和确认。 |

### 与先前记录的衔接

- **100K需求增量**：10月27日及11月3日的示例门槛保留作历史；11月9日邮件把当前诉求明确为已售ASP高于100K、按货类识别数量及销售额。币种、税／折扣及价格字段、恰好100K的分档、覆盖市场和时间颗粒度仍待核；不把Elsie此前提及的库存币种规则直接套入AI SF。
- **销售与库存分开**：管理层高价货可视性与系统影响需跟进，但本邮件明确的是销售trendline分层，不证明AI SF已承诺直接预测高价货库存。管理层KPI也不是新增的模型准确率验收指标，不改变原准确率要求。
- **版本命名增量**：11月6日转写仅足以支持跨系统识别最终版本、共同理解；11月9日邮件进一步书面要求common version naming convention。今后以这条书面要求记录当前方向，不将其倒写成11月6日已批准完整命名方案。与11月4日五类场景命名要求一起交Yichen设计、Finance及相关系统团队确认。
- **状态控制**：两项需求均有明确业务诉求，实施口径及方案仍待澄清；书面分工不等于vendor已确认、功能已交付或用户签收。既有SF001、SF008合并维护，不新建重复编号；原raised date保留，11月9日记作增量更新日。

## Planning Tool账户结构与模板维度参考（2026年11月9日收录）

来源为本轮两份原始Excel：《Workday Account Structure.xlsx》（`libfile_102e022c757c8191a88e7a5044df1436`）及《Modeled sheet dimensions.xlsx》（`libfile_53b28d33f9688191be2a436ce4e23e3f`）。已只读核对全部工作表、非空单元格，以及维度文件中六张内嵌图片；未修改源文件。账户文件`Accounts!A373`明确导出于**2026年10月22日14:23:34 HKT**，A374标注Confidential Information，不得未经许可分发。维度文件未标业务生效日／批准版本，字段仍含待确认文字，属于设计参考。**11月9日是本次收录日期，不能当作两份资料的配置更新日或签收日。**

这批资料用于理解账户计算、汇总及模板分类；当前执行仍以11月6日UAT v2.1、11月5日签收前新增要求和后续明确确认优先。两份文件都不构成开发完成、测试通过、主数据全量导入或正式签收的新增证据。

### 账户结构：Group、父Account与输入不可混为一类

`Accounts!A5:D370`共有**351个层级条目＝27个Group＋324个Account**；Account的Display As为Currency 231、Percent 48、Number 45。324个Account中，70条有Default Formula文本、254条为空；这些是Adaptive模型表达式字符串，**Excel原生公式数为0**，不能据工作簿无Excel公式错误认定系统运算正确。四列依次为Name、Rolls Up To、Display As、Default Formula，没有独立Account Code列。

- **Group是分类容器**：C2说明Display As空白即Group，只组织账户、不自动加总。例如Topline下的RSV、Qty和ASP不能相加。
- **Account可以作为汇总父级**：父Account会汇总子Account；SG&A在第41行有Group、第42行另有同名Account，应按完整层级区分。254条空公式Account中有52条带子层级，包含费用、CF小计、BS分类及库存总额，不能全部当作独立叶级输入。
- **空Default Formula的原注释要结合结构使用**：D2称空白可供用户导入，但实际导入／编辑权限、叶级输入、父级汇总或覆盖方式仍须核实。空白也不等于缺陷、未配置或无需计算。
- **名称不等于唯一标识**：SG&A、NOP、NGP、Others、Bond、Hedging Ratio等在不同分支重名；Rolls Up To名称能找到不代表唯一Parent已验证。跨表映射需完整路径和真实代码，不能仅按Name合并。公式中的`ACCT.*`引用也不能单靠显示名称逐项验证。

八个主要分支为Rolling_Forecast_P&L、Gold Price Assumption、Custom Cash Flow、Custom Balance Sheet、BS Key Metrics、Margin %、Inventories、Signature Collection Accounts。

### 历史快照中的主要计算及复用边界

| 范围／位置（Accounts） | 文件中可核实的逻辑 | 后续复用边界 |
|---|---|---|
| 门店及Topline，D17、D22、D27 | Store Type期初承接上期末；期末＝期初＋开店－关店＋转营开－转营关；ASP＝RSV÷Qty。 | Store Concept第9—13行无默认公式，不推定两套门店输入自动互通；SSSG第29—34行有当期／基期输入但未列增长率公式，不能据此认定其他页面也没有。 |
| NGP／NOP，D39、D94:D95、D147:D149 | NGP＝Revenue－COGS；集团NGP／NOP有汇总公式；Reported GP／OP引用NOPOP_NGP／NOPOP_NOP并加GPI。 | 第91—92行Reported GP & OP分支NGP／NOP仍为空公式输入，与集团计算账户须区分。这不证明市场SG&A变动会自动贯穿NOP至NP；v2.1线下更新、重提及NOP基线刷新待Dennis说明继续有效。 |
| 财务费用及借款，D116:D119、D126、D135 | 银行存款利息及银行／黄金借贷利息按余额、利率等计算并含÷12；银行借款有分项合计，CN借款承接上期并加借入／归还项。 | 历史账户有公式不推翻最新Phase 1上传及人工更新边界；余额采用期初／期末／平均、还款和费用正负号仍须结合实际输入规则核实。 |
| PBT／NP，D143、D145 | PBT＝Reported OP＋Before Tax Items；Profit＝PBT＋Taxation。 | Taxation以加法进入，须确认税项符号；不能自行改写成输入正税额后直接相减。 |
| BS及指标，A256:D307 | BS账户未列Default Formula；Gearing＝Net Debt／Equity；CCC＝DSO＋DII－DPO。 | DSO／DPO／DII第305—307行仍为空公式；其来源、集团计算／抵销责任按最新BC-04待确认，不能据CCC有公式认定三项天数已自动算出。BS与CF现金亦未获自动勾稽证明。 |
| 费用率，A309:D346 | 多项费用÷Revenue；部分父比率账户汇总子Account。 | 核同一分母、期间、Level及范围，不能跨币种或范围机械相加比率。 |
| 库存／OTB，A348:D366 | Total Inventories(Value)下含Inventory Value、Adjust、Provision、Gold Cost及Other Adjust；D361为RM_OTB_GOLD_KG×GP_N；D366按自营＋寄售筛选合计门店。 | 调整／拨备符号和库存范围仍须核实；门店数不扩大为所有经营模式。原料金估值与输入单位需统一，见下方核对点。 |
| Signature Collection，D370 | RSV mix＝SC_Storage／SC_Storage[Signature_Collection=Signature_Col]。 | 按该筛选范围核实分母及维度，不由显示名称推定等于全集团所有RSV。 |

### 必须保留的旧版差异与公式核对点

1. **现金流三段式是旧结构**：A155:D254仍分Cash inflows、Cash outflows、Other cash inflows/outflows，不能覆盖10月23日新五段模板及11月2日名称调整。D156期初仅承接上月期末，D253在G9.3用FX变化×期初现金÷当期FX计算Currency realignment，D254按旧三段加总。**当前v2.1明确期初＝上月期末＋手工Currency realignment，首个Forecast月可正可负，以后月份为0**；旧公式不改变此要求，也不能作为已实现新规则的证明。
2. **明确的占位引用**：D146 ROP Margin原文为`div (ACCT.RPTOP,ACCT.?)`，分母包含`ACCT.?`。记为10月22日快照待核，不能直接声称当前生产报错或已修复。
3. **Hedging Ratio门控需解释**：D286:D300的多项现金、借款、债券及库存公式含`iff(Hedging_Ratio!=0,…,0)`。须确认0及空白时的实际效果和业务原因；汇总为0不一定表示真实无余额。
4. **黄金计量单位尚未闭合**：A128金价标HKD/g，A129／A131金贷余额标ton，而D119未显式列吨转克；A360原料量标kg，D361直接乘GP_N。需核真实输入单位、账户缩放及金价代码，不因显示标签直接判公式错，也不能套用FY28指引的USD/oz或省略换算。此证据补充最新FD-08／OT-03单位检查，不替换正式预算假设。
5. **显示类型及父子汇总要结合实数检查**：C185:C188、C212／C214含数量／kg／单价标签却列Currency，部分数量与金额账户处于同一父分支；C293:C294黄金／总贷款使用率为Number，C290银行贷款使用率为Percent。应核实际格式、单位及汇总配置；不能仅据导出表断定系统已把不同量纲错误相加。

上述是结构文件直接提示的核对事项，尚无当前系统截图、样例运算或修复回执。应与Dennis结合最新模型及UAT脚本确认，保留来源版本；不自动改问题追踪表、严重级别、责任承诺或截止日期。

### 模板字段：38个类型定义，不是五张完整上传模板

维度工作簿共四张表：Template有字段单元格；Level Hierarchy有一张大图，A&P Dimension有四张截图，Type of CAPEX有一张分类树。后面三表即使单元格稀少／为空，也包含业务信息，不能当作空表忽略。

Template列出五块、**38个字段定义＝Level 5＋Dimension 19＋Text 10＋Value lookup 3＋Number 1**。各块均有Level Code；字段块部分注明只列差异字段，Store块明确不含日期／数量／金额，故不是完整上传列清单，也未统一确认全模板列顺序。

| 模板及位置 | 文件列出的字段 | 边界／待核 |
|---|---|---|
| CAPEX(Store)，A2:C12，10字段 | Level Code；Tag Name；Depreciation Type；Type of Capex；Project Status；Store Name；Store_Code；Store CAPEX Nature；Store Concept；Level Currency。 | Store Name／Store_Code为Text；Level Currency为Value lookup；折旧类型为SG&A／Manufacturing COGS，Project Status列Approved／budgeted／Delete，Store CAPEX Nature列Selfop／MSA／Consignment／wholesale。标签不能当作实际项目获批或记录已删除。 |
| CAPEX(IT)，A14:C19，5字段 | Level Code；New/Carried over Name；Department；Project Type；Category。 | 后四项为Dimension；例值包括Proj C/F／New FY28、HR／ICC／Finance／Ecomm，Category分新项目／结转／新常规／既有常规。标题说明仅列差异项目，不据此删除项目名／编码或认定IT完整模板只有五列。 |
| CAPEX(Office/PSC)，A21:C24，3字段 | Level Code；District Name；Project Type。 | 后两项为Dimension；仅列差异字段，省略项目名／编号。地区例值保留原分组HQ (HK/PRC)、CN (4 regions)、ID (SG/TW/MY/AU)，不能把示例名单当已批准的完整Level主数据。 |
| A&P，A26:C39，13字段 | Level Code；A&P Department；Nature；Budget Tiers；Budget Projects；Dept(Source)部门；科室；Type；Project；主项目；子项目；Level Currency；Target。 | 前四个业务分类为Dimension，Budget Projects说明由Aaron提供；六个原始字段为Text，Level Currency为Value lookup，Target为Number。B39称Target为项目目标，但指标及单位未定义，不能自行解释为预算额／销售额。 |
| Professional Fee，A41:C48，7字段 | Level Code；Department；项目名称(Project name)；Project Description；项目负责人；会计科目Name；Level Currency。 | Department／项目名称／会计科目Name为Dimension，描述／负责人为Text，币种为Value lookup；不能按其他模板惯例把项目名称改成自由文本。 |

E1:F5区分：Level用于业务市场、实体、成本中心的组织组合；Dimension是维护的受限列表、供分析汇总；Text由用户输入字符串；Number为数字；Value lookup按预设映射取值。**Level Currency按Level带出，不能当用户自由选择币种。** IT／Office差异字段块未列币种，不代表完整模板没有币种。币种标签正确本身不能发现用户把RMB金额填入HKD Level的业务错误，CAPEX币种误填场景仍须核实际校验。

每个Level Code说明都保留成本中心“to be added”。这反映本设计参考的状态，不证明本轮已完成配置，亦不能覆盖Dennis10月22日已明确确认成本中心导入的邮件；Parent、范围和全量正确性仍按现有主数据记录验证。

A&P六个Text字段的说明仍是问句：Dept(Source)“Similar to Department?”、科室“Subdivision?”、Type“Similar to Nature?”、Project“Project name?”、主项目“Similar to budget tiers?”、子项目“Similar to budget projects?”。这些是原始字段与目标维度的**待确认映射**，不得自动合并、删除原始列或宣称已一一对应。

### 六张图片补充的层级与维度含义

- **Level Hierarchy**：集团根节点下分CN、HKMO、Other；图示层次依次Group／Market／Segment／BU／Entity，底部提到Cost Centers(Store level)，未给实际成本中心编码或完整Parent映射。CN含CN Mkt、HOF(CN)、SCM(CN)、Elim(CN)，市场再分Offline Jewellery、E-Commerce、Watches、Backoffice及抵销，线下另有Retail、Retail Backoffice、Wholesales、Warehouse(Inventory)，四区／Mono及HJ等分支。HKMO含HK Mkt、Intl Mkt、HOF(HQ/US/TW)、SCM、Group Backoffice及抵销；Other含Group Enzo、Group Mono、Group Production。层级中的经营板块、地区和法律实体不可不分层重复加总。
- **层级图的特殊标记**：HOF抵销注释说明需抵销REV／RSV／COGS以避免零售重复；Intl Mkt中红色“Future Phase US/TW…”只是设计标注，不新增已批准的市场上线时间或交付范围。该图HKMO仍写无(HK)后缀的Group Backoffice，CN未列Group Backoffice(CN)，因此不是11月5日新增Level要求的实施回执。
- **A&P Department截图**：包含品牌、HJ、MONOLOGUE、P&C、地区／分行、商品、Loyalty、总务、电商、营销／R.Marketing、VCO、钟表、ENZO、HOF、COO、IRCC、SCM及Others等，混合部门／业务分类，须按实际业务定义使用，不仅凭名称归为组织Level。
- **Nature截图**：包括Digital、PR、Celebrities/KOLs/Influencers、Event Activation、Media Buy、Agency Retainer、Instore Display/materials、Client Experience、Creative Production、Gifting、Incentive、Sponsorship及电商平台等类别；原文仍有**“Media-Buy 廣告投放 OR DIGITAL?? To check with finance”**。PR／PR fee、Media Buy／Digital等重叠含义须业务澄清，不自动去重；图片下缘被截断，不能当完整已批准成员表。
- **Budget Tiers与Budget Projects两图**：Tiers除T0 Brand、T1 Leading Product/Seasonal、T2 Social/Limited Activation、Tier 3 Social Only/Always on外，还有Foundation、HJ、Monologue、P&C、Incentive、Loyalty、VCO、Watch、ENZO、Ecom、HOF、IRCC、DMC等。不能把该维度简化为只有T0—T3，也不能将品牌类成员自动迁往Department。Projects图有Acquisition/Retention、Air Mileage、Always On media、Brand Partnership、Culture／Chuan、CNY等具体项目，底部被截断，不能据截图构造完整项目主档。
- **Type of CAPEX树**：Store分New／Renov／Pop-up／Temp／Demolish／Design／Others；IT分Ariba／Hardware／Software／Digitalization Proj；Office/PSC分Leasehold Improv／F&F／Equip／Land／Machinery。它与Depreciation Type、Project Status、Store CAPEX Nature、New/Carried over及Category是不同字段，不能因为出现New等同名词就跨维度合并。

### 与最新要求的衔接

此维度参考未列**A&P - CAMPAIGN（Market／HQ）**、**SPECIAL EVENT（CTF 100／N/A）**，也未反映CN新增Group Backoffice／HK加后缀；这些缺项不构成最新要求被取消、已完成或当前系统仍未完成的证据。11月5日明确的插入位置、CAPEX及所有费用模板范围、Level修改和签收前置继续有效。

后续编脚本、讨论映射或解释模型时，先定位**业务日期及版本 → 完整账户／Level路径 → 输入、公式或父级汇总性质 → 单位与符号 → 实际结果**。分类清单、公式文本及旧截图只能说明其自身内容；新字段的选项、导入新增权限、组织Parent及实际数／预测数来源仍按原待办逐项核实，不因本次“吸收记忆”转为完成。



## Karen财务法务论坛：经营重点、FY28方向与团队要求（2026年11月6日，11月9日吸收）

### 来源与证据边界

- 已完整读取附件《智能纪要：财务法务团队工作复盘与规划 2026年11月6日.docx》的自动转写，会议标注时间为2026-11-06 15:04–16:58。来源：[转写附件](https://chatgpt.com/library?file_id=libfile_a089f62823908191a3c3008fbcbed1e5&account_id=personal)；配套[audio-file (41).m4a](https://chatgpt.com/library?file_id=libfile_30248086b8c881918a8dfc5011dc5e8a&account_id=personal)。本轮未完成M4A独立听辨或重新转写，不能称为录音逐句复核；以下时间戳均来自DOCX。
- Karen主讲段为00:01–39:40：39:40主持人明确感谢Karen；46:53补充财务办公区安排；01:30:10–01:31:04表扬Ivy并解释三年规划及FY28预算逻辑。发言归属较可靠，自动转写中的精确数字、缩写和专名仍须分项核实。
- 这是Karen直接讲话的转写证据，不再仅靠Ivy/Vivian的转述理解其管理要求。既有100K分层、金价敏感性和CFO报表样式仍各按原来源使用；本次讲话不自动确认这些需求的细节、实施状态或签收。
- 说话人编号不是全程固定身份：说话人9在01:35:58为Frank致谢，01:36:25以后转为Anita发言。茶歇旁聊、尾段串音、文档自动地点和无法核实的人名不纳入正式决议。

### Karen的直接要求与经营判断

| 主题／时间戳 | 讲话内容与逻辑 | 后续复用边界 |
|---|---|---|
| 先理解业务与战略（01:15；29:42；36:46） | 财务及法务应理解公司和跨部门的重点，知道自身工作在整体战略中的作用，才能提供有效支持。 | 后续项目材料需说明业务目的及影响，不能只列系统功能和完成动作。此为工作方法应用，不是新增项目交付承诺。 |
| 消费需求与关店（02:26–05:21） | Karen将行业压力与门店缩减、消费者选择性提高联系起来；设计、价值、自我表达和情感连接更重要；传统节庆／喜庆购买较过去减弱，自我奖励需求更突出。 | 属Karen在会议中的经营判断；不能直接写成每个市场、货类均已验证的模型规律，也不能未经检验删除节假日driver。 |
| 品牌转型与市场表现（05:21–09:36；14:58–15:32） | 她用公司相对行业和同业的表现，说明品牌转型、韧性及市场份额的价值。国内、香港／HKM及International的增长背景不同；香港部分提到旅客及价格差，International提到新店和高产出选址。 | 国内和海外必须分开解释；不能用单一增长率代替同店、净开关店和经营结构的拆解。比较期间也必须一致。 |
| 同店与经营模式（09:36–11:08；35:32） | 在关店背景下，用同店表现看保留下来的门店经营情况；国内拆直营与加盟；对加盟商提出提升经营能力、网格重组、释放网格潜力等举措。 | 这是分析用途，不是新SSSG公式；不得理解成关店没有影响或总增长等于同店增长。 |
| 产品结构与品牌定位（11:08–14:58；33:58–35:32） | 持续推广万象及其他标志性系列，提高定价珠宝类占比；Karen认为其利润贡献重要。奢华店、高级珠宝同时承担销售、利润及全球高端品牌定位作用。 | 投资和产品分析应同时交代财务与战略目的；本段未给出系列毛利率、单店回报阈值或具体审批标准。系列名称听写不确定时不自行标准化。 |
| FP&A扩展到库存与现金流（17:12–18:36） | 明确要求提升分析能力及跨部门支持，不能只看P&L，应扩大到库存与现金流分析和预测；以后开会会问各人对库存与现金流的贡献。 | 这是本次最重要的管理要求。财务系统价值需连接到库存、营运资金及现金决策；不能只报销售预测准确率或上线进度。未规定具体算法、目标值或系统责任分界。 |
| AR／AP与结构性改善（18:36–21:19） | 强调应收回款、应付管理及库存对现金的贡献；从政策、流程、职责改变做法，单纯加密催收频次不等于改善；指出相关表现未达标，并提到相关指标与团队评分挂钩。 | 转写“预期付款”结合催收语境较可能指逾期回款，但未回听；“DPO、AP这两个”表述不清，不能自行改成已确认DSO／DPO指标组合或补造阈值。营收→利润→现金为管理叙述，不等于无时点差异的自动转换或现金保证。 |
| 专家主动发现并表达（21:19–22:16） | 员工最了解自己领域的细节，应主动识别机会、提出建议并产生效果；等待Karen指出问题才行动不符合她的期望，知道但不说也不够。 | 对Sampson的应用是带事实、影响和方案主动推进，并沿现有Vivian／Ivy治理路径对齐；不能据此绕过授权或替业务决定口径。 |
| 国际业务支持（22:16–24:49；31:39–33:58） | 财务、Controller、税务、法务、供应链等应共同支持国际开店、改善利润及适合跨国业务的运营架构；供应链和税务安排会影响盈利。欢迎Rebecca作为集团VP Controller加入，期望提升相关财务团队能力。 | 全球扩张要求支持能力提前准备；没有给出某市场税率或具体税务方案，不将口头举例当执行依据。Tax Anita与FP&A Anita不因同名而合并身份。 |
| 效率、流程与AI（24:49–28:17） | 要立即改革工作方式、财务政策、分工职责和资源配置，减少一件事多人重复处理；同时推进自动化、系统现代化，以及对账、录单、填表等AI应用。期望团队加速执行。 | 不能简化为“Karen反对AI”或“必须先完成所有流程改革才能自动化”；流程改革与技术应用均需落到实际效率。 |
| SAP复盘与复制（24:49–26:53） | HKM作为先行市场存在需修补之处；既要改善HKM，也要把学到的经验用于International及未来内地SAP rollout。 | 她认可先行市场可积累教训，不等于接受任何缺陷上线；本段不是UAT豁免或确定部署日期。转写中的历史上线年份不覆盖正式项目记录。 |
| 风险与法务（28:03–29:42） | Risk Management的process review同时关注风险和效率；Legal加强新市场进入SOP，以及与HR等部门的合作，避免后续遗留风险。 | 控制与效率是共同目标；没有宣布减少必要控制或自动授权新的审批链。 |
| FY30愿景与FY28方向（29:42–36:46） | Karen以FY30／品牌转型及百年节点说明“全球奢华品牌”的愿景，强调全球布局、标志性产品、高级珠宝、国际新市场、线上线下客户体验、加盟商经营能力。提到日本线上业务已启动及美国线上业务后续探索。 | 按讲话保留FY标签，不自行换算公历目标年或修正周年关系；具体市场时点和项目范围仍看正式材料。战略方向不是已批准系统CR。 |
| 员工反馈与认可（36:46–39:40；46:53） | 强调已投入人力、精力和资金回应员工意见；包括弹性时间、办公环境及连续季度论坛对同事贡献的公开认可。46:53补充香港新世界大厦33楼装修后财务拟有专用区域。 | 将“高要求”与“认可贡献／回应反馈”共同记录；办公安排是当时计划，未验证落地，不用其推断固定人格。 |
| 三年规划与FY28预算（01:30:10–01:31:04） | 公开表扬Ivy带领FP&A结合财务、商业及测算逻辑搭建三年目标，为跨部门思考业务行动、发展速度和资源配置提供方向；再细化第一年FY28财务目标并下发，各部门据此搭建commercial plan。 | 已下发的是财务目标；不等于各部门commercial plan、预算全部完成或最终签收。与现有Phase 2三年规划需求形成战略背景衔接，但未确定交付阶段和日期。 |

### 会议数字只作带来源的记录，避免固化转写错误

- Karen口述：国内RSV Q1约+10.7%、上半年约+2%；香港市场上半年约+40%（讲话同时提及HKM，市场范围待原演示确认）；International约+35%。这些是会议陈述，未对照演示页或公告独立验证；不能将其当作预测基线或全部当同店增长。
- 14:58另一个同业比较是2026年1–9月自然年口径，与财年上半年不是同一期间；Karen称该比较下周大福大致持平，不与上半年约+2%混为一谈。
- 万象口述全年目标20亿元、上半年27亿元、当前约3,000家门店售卖。27÷20＝1.35，原文“翻了一倍”与这组数字不一致；仅可记录“按所述金额超过全年目标”，不写成增长一倍。3,000是该系列覆盖口述，不是集团总店数。币种及金额口径未明，不擅补。
- 原文“行业三位数字下跌”、金价4,200／4,000的单位、利润“翻一倍”、具体新系列名称、部分部门缩写与人名均未核实，不变成稳定业务事实。Karen开头明确未展示尚未公布的利润明细，后段只提及其所称已公布的盈喜；不推导精确净利润。

### 对Sampson五项目工作的应用（分析建议，非Karen逐项指派）

| 项目／工作 | 后续建议采用的判断方式 | 必须保留的现有边界 |
|---|---|---|
| AI Sales Forecast | 将预测用途连接到采购／补货、库存和现金决策；按市场、直营／加盟、同店／新关店、产品结构解释变化；把情感消费、自我奖励、系列扩张等视为待验证业务假设。 | AI SF是否直接预测库存／现金、所需字段及系统归属需在调研中确认；不把管理方向自动扩大为AI SF验收范围。 |
| Planning Tool Phase 1／Phase 2 | P&L、B/S、库存、CF输出要让管理层能解释经营结果；三年目标、FY28商业计划与资源配置应有清晰衔接；重点关注假设变化后如何更新及复核输出。 | Phase 1仍是各模板独立上传及已配置公式能力；跨模块业务影响线下计算后重传，不假设自动联动。Phase 2增量须走现有需求／预算确认。 |
| DSC／o9与跨系统衔接 | 以可信库存、周转、补货和现金相关决策解释价值；检查门店／货类／市场口径及业务动作是否衔接。 | 不能把“库存与现金优先”当成周转公式批准；normalized、reported／WAC及加盟口径仍按已有待确认问题处理。ICS→o9自动集成节点继续保留。 |
| 财务系统效率与后续推广 | 先找重复输入、交接、返工和职责模糊，明确流程及owner；用处理时间、人工量、错误／返工、数据时效等衡量改善；把试点问题形成可复用经验。 | 衡量指标为建议，目标值及基线未由Karen指定；现有正式UAT／签收控制不变。 |
| Catch up with Vivian／管理层汇报 | 用“业务问题→库存／现金／利润／效率影响→根因→结构性方案→owner及时间→需要的决策→成效证据”组织汇报。 | 这是吸收后的沟通方法；不代Sampson承诺新的截止日期，也不直接向任何人发送消息。 |

### 其他发言的相关增量（与Karen直接讲话分开）

- **Ivy（01:31:50–01:33:43）**：三年模型贡献包括Anita支持China、Elsie支持inventory、Arthur支持cash flow、Yetta从零搭模型并在假设多变时快速出结果。她认可Queenie提供及时分析并用证据支持HK／International电商更高目标。显示快速情景迭代和分析用于商业决策的价值，不能写成Karen逐项要求。
- **Vivian（01:34:39；01:41:57–01:44:28）**：认可财务数据校验、差异解决以及Power BI与相关财务报表的一致性；感谢财务系统团队的AI阿福、自动化与SAP S/4内部能力建设。口述9–10月人工处理EAS支援查询较去年同期下降约47%；这不是全团队工时下降47%，也不是AI SF项目成效，且不能把全部变化单独归因AI。
- **Anita（01:36:25–01:41:31）**：认可沈娜搭建、统一库存指标和追踪报告，帮助及时发现并纠正问题；认可Bella主动整合weekly sales review模板，包含金价、traffic、conversion rate、连带率、货类、ASP、Qty、RSV以及forecast／去年比较。提到周报常从午夜或更晚完成改善至有时晚8点完成；属于个案口述，非每周固定SLA或标准工时。01:41:03起Bella点名回应Anita支持身份映射，不能将相同编号前段Frank发言归Anita。
- **Flora（01:04:34–01:16:32）**：国际业务四类经营模式为direct retail、travel retail、franchise、MSA（management service agreement model）。她解释MSA由当地代理协助人员／选址等，业务控制仍在CTF；不能仅凭该解释确定法律实体或会计合并。FY28口述净开18家、推进越南及深耕现有市场，为当时计划，不是已落实开店；当前总店数在转写中矛盾，不固化。
- **T&E宣导，小林（50:54–01:04:28）**：提到9月新政策、事前审批及预算、优化行程和合并事项、使用指定差旅平台与推荐酒店、简化部分报销要求。转写“30天内报销”不能当作保证30天到账；聚餐、酒店及职级额度未对照正式政策，不直接用于Sampson差旅预算或报销结论。本轮不替换已有Vivian香港UAT出行安排。
- **法务Maggie（01:46:14–01:48:xx）**：合同管理政策及线上平台涉及流程、授权和合同类型梳理；口述香港9月逐步推出、10月全面推出，内地预计12月及后续海外。保留为计划／报告，不视为已完成全球上线。
- **茶歇准确率讨论（01:21:10–01:21:44）**：身份未核实的说话人7／8／9提到全国92%、门店85%，考虑product mix等场景，倾向内部先讨论proposal。仅作待核线索；不知道数值是目标、示例还是既有约定，也未给公式、粒度、期间、权重、样本和例外。不得写入正式验收阈值，不归Karen，不认定供应商已承诺或已达标。

### 后续引用规则

本次更新共享项目记忆及人物协作档案；优先沿用Karen的库存／现金、结构性改善、主动贡献、全球业务支持和三年规划逻辑。保留其他项目当前范围、阶段、未结项和正式证据要求。没有据这场论坛替换UAT清单、需求Excel、自动化任务或对外沟通记录；未来提取需求时须把战略背景、待核线索、建议和已确认要求分开。


## Planning Tool UAT v2.1：Phase 1计算边界及新增场景（2026年11月6日）

来源为Sampson本轮提供的《Planning_Tool_UAT_Scenarios_v2.1_CN.xlsx》（`libfile_130399784a4081918b125065b4cc8cf3`）、对应英文版（`libfile_f2be8007ae1c8191ab36160facc215b7`）及《Planning_Tool_Ivy_UAT测试逻辑解读_20261105_CN.docx》（`libfile_001259d23a948191bc2dc4a6e32410b4`）。两份Excel均完整读取四表并按ID、数量、数字、人员及主要边界交叉核对。本轮以**v2.1作为最新场景工作基线**，下方v1.7／v1.8留作历史；清单中的预期结果、拟定测试人及新需求不等于功能已实现、实际测试通过或正式签收。源Excel未改动。

### 最新规模与组织方式

| 内容 | v2.1实计 | 相对本页v1.8 |
|---|---:|---|
| 功能检查 | **80条**，Sheet2 B5:B84 | 原75条新增FD-13、FD-14、TL-04、PL-04、CR-09 |
| Ivy对场景／脚本要求 | **7条**，Sheet3 D7:E13 | 原6条加Phase 1上传型边界 |
| E2E主线 | **13条**，Sheet3 B16:G28 | 数量不变，预期与步骤修订 |
| 业务场景 | **18条**，Sheet3 B32:G49 | 原16条加BIZ-17、BIZ-18 |
| 测试人 | **12人**，Sheet4 B7:F18 | 名单、Power user标记及拟定场次延续 |

功能分组为FD14、CS7、SC3、TL4、PL4、NP4、GC3、BC5、IN5、OT3、AP7、CX12、CR9；跨模块通用层不另称独立签收模块。功能、E2E、业务场景互相覆盖，不相加冒充独立测试数。工作簿无公式、无批注，备注／待确认列仍空；大量未决直接写在场景及预期中，不能据空备注认定已关闭。

功能检查分配代表市场，特殊市场逻辑另测；E2E需各市场提交及Yetta合并。Framework仍要求所有相关人员执行自己的导入、本人报表和导出，不能用“每项一人”取消其他市场自身输入输出验证。新增**测试人员于11月11日（周三）前将补充场景交Sampson**，给Novus留脚本编写时间；此为当前工作簿的补充反馈节点，旧11月6日逐人review计划不能继续当最新统一截止，也无反馈已收齐证明；Dennis须提供逐步脚本、测试数据及预期结果，功能和E2E分开。

### 以新稿修正自动联动的旧期望

Sheet3新增11月6日说明：**Phase 1各模板独立上传，不是驱动型模型**。COGS由销售推算、SG&A变化后的NOP至NP、金价对已上传Topline／库存／现金流的业务影响在线下计算、再上传／重提；已配置的FX折算、比率与KPI、倒挤及原料金价值仍按系统配置计算。不能简化成“系统完全没有计算”，亦不能将端到端业务衔接误作各表业务数全自动联动。

- **NOP至NP（NP-01、E2E-07／08）**：集团NOP基线与市场delinked。市场改SG&A或现金流反映银行／黄金借贷变化后，Arthur下载最新NOP及相关数据，线下更新NOP至NP／融资成本及按需BS／CF文件，再上传；Yetta先合并NOP、再合并NP。未改调整保持，最终使用最新提交，不混用新旧版本。**基线如何刷新仍由Dennis说明**；旧“SG&A改后NP应自动跟随”的分析／v1.7期望不再当当前Phase 1实现要求。
- **金价（FD-08、E2E-11／12、BIZ-18）**：按月、按版本导入。OTB原料金金额属于已有配置的估值；已上传Topline、COGS、库存、CF需线下重算重提。集团按市场比较前后版本、发现没重提或方向不合理的数据。4,000→4,200仅示例，不固定所有指标同方向或统一变动比例。FD-08／OT-03的“10 kg×当月金价”还须先统一计量单位与币种，不能直接把kg乘FY28指引的USD/oz；也不以测试例价替换受限正式预算指引。
- **CF Currency realignment（BC-03、FD-06、E2E-04）**：明确为手工录入项，期初现金＝上月期末＋该调整，首个预测月可正可负、以后月份为0；不因FX折算正确便认定该行自动完成。
- **P&L输入及明细（PL-01、E2E-02、BIZ-11）**：COGS线下算后上传，CN将明细预算科目线下对应集团汇报颗粒度再上传（员工成本三行只是例子）。A&P明细200、管理层仅批P&L100时，本期测试差异能否识别及Finance调整明细重提；以top-down或bottom-up为准、削减自动分摊规则属Phase 2待讨论业务规则，不当本期已实现。

### 五项新增功能与两项新增业务场景

| ID | 本次要求／测试范围 | 未决及责任边界 |
|---|---|---|
| FD-13 | 管理员一次新增共用店铺Concept／产品品类，CN、HKM、ID相关页面和报表可见，已有数据不受影响 | 管理员与CX-02可在导入时新增维度的Power user分开；Sampson／Novus测试，Zoe／Rita核可见性，均属拟定安排。 |
| FD-14 | FX／金价变化时通知受影响用户，最好邮件；清单记当前由Aaron团队发邮件，可能被漏看 | Dennis确认邮件、站内提示或均不支持；如无功能记录限制并保留邮件流程。尚未确认不能判Pass，支持时须说明假设、版本和期间。 |
| TL-04 | 清单注明Karen于11月6日新增要求：FY28预算起，Topline补充100K ASP以上／以下的RSV、数量、ASP，覆盖CN／HKM／ID／Group；价带汇总、ASP重算及重提后Group更新 | 币种、恰好100K归属、品类颗粒度、FX是否导致跨价带、两档都填还是Total＋一档均须脚本前确认；中文原句“10万以下（高价货）”标签含义亦待核，保留原文歧义不静默判定高价货归属；不是开发完成或正式签收证据。 |
| PL-04 | 同一100K补充信息延伸至Revenue／COGS，覆盖三市场及Group，价带加总与主报表核对、并列审阅 | 定义跟TL-04，填报方法Dennis确认。中文“主数据不受影响”对应英文主报表／总额不变，不另推成master data已验证。 |
| CR-09 | 浏览器中文时Workday菜单及系统文字用简体中文；Phase 1配置的输入页／报表标签仍英文 | 测试预期，不扩为全部标签中英双语功能已完成。 |
| BIZ-17 | 区域子合并（CN举例）：下级区域／板块及抵销正确形成CN，能下钻、与HQ汇报数核对并正确进入Group；改一项只影响相关合计 | Jin Xin／Yetta拟测。地区与业务板块按确认层级处理，不机械重复加总；一地区验证通用逻辑不取消各市场E2E。 |
| BIZ-18 | 金价变动后，市场线下重算并重提Topline／库存，集团按市场比较版本及变化方向 | Rita／Shen Na／Yetta／Vicky拟参与；Dennis说明系统比较能力，缺口记限制并培训。 |

BIZ-16继续**分别**核对HJ／eCom／HOF集团视图，新增强调数据在不同页签、用户如何从报表或数据导出取各项合计；映射、适用范围、统一币种、抵销及可能重叠须确认，不能默认三类互斥相加。E2E-13要求格式确认后将这些集团视图与100K补充信息纳入下载核对；下载可供团队P&L／CF管理文件使用仍是签收前提，团队自己的Excel链接另跟进。

### 本轮仍未关闭的重点

- **DSO／DPO／DII（BC-04）**：清单记Arthur于11月6日质疑抵销做法；Dennis与Arthur在编脚本前确认公式、来源或集团录入＋Elim。20／30经抵销后输入25只是例子，不是已批准的集团计算方法。
- **OTB异常案例（BIZ-12）**：本次场景栏写“无补充”，预期仍“收到案例后再补”；Framework仍提Elsie／Lu Zhuojun／黄元凤待补。不能视为案例已收到、11月6日review已完成或无需测试。
- **性能**：BIZ-13新增操作时大致记录每步用时、不需精确计时；集团合并超过1分钟Fail仍保留，NGP和下载记录耗时。计时口径与临界判断由脚本说明，不将一分钟扩至所有步骤。
- **原有未决继续保留**：全量导入漏行是否删、AP与CAPEX增量语义差异、旧版恢复、选择性清除、管理员与Power user权限、实际数加载／cut-off、100K定义、库存累计COGS区间及天／月数等，均未因本稿更新获得执行回执。CAPEX零可接受、负数网页及导入拒绝仍明确。限制记录／培训不自动豁免已确认需求或取消0／0／3上线门槛。
- **分工与排期**：12人名单及11月10日CAPEX线上、18日市场三场、19日库存／集团场次与v1.8记录延续。建议测试人仍标TBC；没有账号权限配置、邀请／出席或测试完成证明。

11月5日Ivy逻辑解读及其11月6日删节稿仍作学习背景；涉及自动联动的旧期望，以本节v2.1明确的Phase 1计算及线下重提边界为当前工作口径。详细来源及解读限制见本次另列逻辑稿记录。


## Planning Tool开发及报表签收前新增FY28要求（11月5日邮件，11月6日吸收）

来源：《RE_ Workday Adaptive Planning Phase 1 Development and Reporting Sign-Off .msg》（`libfile_379b4d354d508191bd98883be041500a`）。已读取完整线程、发送属性及4张内嵌PNG（Novus标志、Level树和模板字段标注）；无已签文件或改后模板。Dennis原邮件为**11月5日17:41**，Vivian回复发送于**当日23:48:42（香港／北京时间）**；11月6日对象保存时间不作邮件发生日。

**本节为11月5日历史状态：供应商已提出签收、客户要求先改并申请延后检查，当时未有签收完成证据。11月17日Vivian已正式签收开发及报表页面的Model Building里程碑，当前状态见11月17日专节；UAT和上线审批仍分别跟进。** Dennis称多轮Demo和修订完成，拟进入UAT，并提出如11月6日结束前无回复便按已签收处理。Vivian已实际回复，要求Dennis先纳入三项新FY28预算需求，之后才能签开发及报表阶段；因11月6日Finance forum，她表示修改后只能到下周一检查，并询问可否**11月9日回复／签收**。无回复的条件已不适用；11月9日是客户请求的安排，未见Dennis同意的新期限或实际签字。

| 新增要求 | 字段／层级及位置 | 目的与当前责任 |
|---|---|---|
| A&P Campaign | 在“A&P – Budget Tiers”前新增**“A&P - CAMPAIGN”**维度下拉，选项**Market／HQ**。 | 区分支出发生在市场与活动归属HQ，不能把两者混为同一字段。Vivian要求Dennis配置；未见完成或测试回执。 |
| Special Event | **CAPEX及所有费用模板**在“Cost Centre”后新增**“SPECIAL EVENT”**维度下拉，当前选项**CTF 100／N/A**，未来可加其他活动。正文示例覆盖A&P、Professional Fee、CAPEX、IT Spend，不因此把“所有费用模板”缩为截图中的几张。 | 标识与百周年等专项相关的CAPEX／OPEX，并非批准新预算或新增项目管理系统。Vivian提出、Dennis更新，字段及历史数据处理仍需实施验证。 |
| Group Backoffice | 在CN下新增与CN Mkt同层的**“Group Backoffice (CN)”**；HKMO下原Group Backoffice加“(HK)”成为**“Group Backoffice (HK)”**。 | 是组织Level变更，不是成本中心或普通维度标签；未证明Parent映射、配置及数据迁移已完成。 |

Vivian说这些要求在当晚已讨论的其他Level改动之外，线程未完整列出此前讨论，不据此恢复或猜测全套组织结构。截图红字／箭头表示需求插入位置，不是系统已完成；示例里的Approved、FY28 Budget等行不当作实际预算批准。

Dennis提出UAT问题及变更均登记，时间允许则调整，来不及的变更记录至Phase 2。这是供应商的处理表述，**不代表客户批准把上述三项签收前修改延期或纳入Phase 2**，也不能改写11月3日的Critical＝0、High＝0、每模块Low≤3等上线条件。原11月3日要求当周完成全模块Demo签收，现有证据推进到请求及客户前置条件，不能写成当周目标已完成。开发／报表签收、UAT签收与Karen／Patrick上线邮件签核分别留证；收件人或抄送人不等于已批准。


## Ivy UAT逻辑解读稿与11月6日删节稿的复用边界

本批《Planning_Tool_Ivy_UAT测试逻辑解读_20261105_CN.docx》（`libfile_001259d23a948191bc2dc4a6e32410b4`，标注来源为11月5日15:57—17:02讨论转写）及《Planning_Tool_Updated 1106.docx》（`libfile_289c9f0a9afc8191b4d37a4915711682`）已交叉阅读。后者为同源删节整理，保留相同17个编号业务例子和要求／NGP步骤／抵销／下载四表，删去来源说明、英文引文、方法解释及部分会后待办，没有新增测试结果、实施完成或签收证据。17个编号例子混合模块业务与流程步骤，不与工作簿用例数量直接相加；也不能凭11月6日文件创建时间覆盖本批最新v2.1明确的Phase 1范围、输入责任和计算／手工同步方式。未重写的HJ／eCom／HOF集团视图等要求不因此取消。

长稿明确将“场景／为什么测”作为对Ivy原意的还原，将“底层逻辑”作为编者解释归纳，将“期望／待Dennis确认”作为须由脚本说明的实际系统行为。因此后续复用应保持三层：**真实业务事件 → 当前系统实际反应 → 用户是否接受及如何处理限制**。不能把逻辑上应一致直接写成系统已自动联动，也不把编者解释或英文转写细节当作逐字正式决定。

可复用的检查方法：改动一个业务输入、FX／金价或版本状态后，核对哪些已配置公式应重算、哪些输入须人工重提、哪些数据应保持不变；再由集团下钻定位不一致的市场，并验证只开放有关市场、纠错、重锁和保留版本的全过程。功能检查按代表市场分担，特有逻辑另测；全市场E2E、集团核对及下载验证继续保留。Dennis写清预期与实际行为，我方在脚本定稿前复核。集团合并超过1分钟Fail；NGP与下载另记录耗时，不自动套同一阈值。

稿中门店Concept顶部差异、可右键下钻但仍可提交，属于会议演示观察，非全范围UAT通过。限制培训适用于尚未在已确认需求中的能力缺口，不能豁免已明确同意的强制控制。旧稿NP自动随NOP变化的期望，须按本批v2.1更明确的复制／刷新／人工处理范围解读；1A／1B仅命名例子。库存周转近似公式不替代已待定义的期间、基数及单位，示例金额不作实际业务预测。中国线下计算及漏传完整性列为培训事项，不取消系统自身汇总、映射及适用抵销结果的核验。

**模型阶段签认与UAT顺序仍待确认**：长稿“会后待确认”备注记Ivy问，在合同里程碑“模型搭建完成／最后一次model sprint review签认”尚未签认前，是否可先开展UAT；Vivian表示向Eddie确认。这是解读稿中的会后待办，本批未附合同条款、Eddie答复或正式许可，不能认定可以先开始，也不自行裁定必须暂停。11月5日开发／报表签收邮件证明供应商请求及客户前置修改尚待闭环，没有回答这一合同顺序问题。11月6日删节稿删去该备注，不构成取消或关闭。


## AI SF第三次调研供应商会后纪要（11月5日邮件，11月6日吸收）

赵秋红于**11月5日22:36:45（北京时间）**发出第三次需求调研的英文摘要及中文Word附件，来源《回复_ Sales Forecast User Requirements Discovery Meeting 3 ---Meeting Minutes.msg》（`libfile_90b8bf8d02088191b1a52186c20b68a0`）及《CTF年度预算及滚动预测需求调研会议纪要_20261105.docx》（`libfile_91c10cdcc1488191bcfd0a40cd6c3279`）。单独Word与内嵌附件字节一致，为同源材料；邮件另有供应商标志图片，无业务Excel及CTF批准回复。该邮件是会后摘要，须与当日12:26会前准备清单分开。原邀请及中文均确认会议11月5日13:30—15:00，英文“35 November 2026”为笔误，不能当新日期。

会后稿重申现有资料先共享、缺口逐步补充；样例保留必要数据及公式；历史异常由数据／算法侧初筛、Finance验证，翻新台账、历史长度及排除／降权规则待核。新店潜力、关店吸收、举措分配及货类结构建议仍为探索需求，不是获批开发或已实现能力。Rita／Finance拟在**11月10日周二例会前上传初版清单，完整资料继续补充**；结合原转写，保留“上午／中午先填已知部分”的性质，不改成全部材料交齐或已上传。其余翻新台账、编制日历、三系统Driver／数据口径及月度／Weekly继续调研仍未定完成日。

**必须保留原书面更正**：供应商再次概括“AI提供Baseline、PT管理经营假设及人工调整”，只可视为当前讨论描述；11月4日Sampson要求的**AI driver／PT adjustment／historical tag逐项TBD**继续优先，不接受所有假设自动归PT，也不反向把全部假设归AI。三供应商会议实际举行并对集成达成一致的SF002签收前置未满足，12月初仅既有意向；PT Phase 1无集成、Phase 2粒度及错期数字化备用流程仍待设计。

供应商稿列GP而此前转写涉及NGP，须按原Excel核指标定义及输出，不能新增AI毛利预测责任；PFA／MOLO原词待核，不擅自映射。摘要将Flex列待确认不覆盖已记录的Flex、Dummy Store和真实Channel区别；中央／地区未来分配责任待细化亦不抹掉既有As-Is分工。纪要名单出现倪晨宇／孙继琨等与邮件收件拼写不一致，身份及出席待核，不据此更新人员主档。未重复的Must-have／Optional、月度金价、What-if及五类版本、13／33周差异、系列输出和具体业务边界继续沿用既有证据。

本轮仅新增“会后纪要已发出”的证据及上述差异，不把同一11月5日讨论重复登记为新事件，也不把供应商摘要当需求签收。


## 11月6日周报补充核对与同源去重

本批另提供《CTF_Finance_Systems_Weekly_CN_20261106.pptx》（`libfile_3397502ff45c8191b645589562ad1d9b`，1页）及《回复_ Weekly Team Meeting - Finance Systems.msg》（`libfile_e1b5aa43804c81918a97f543e4f3e17b`）。已完整读取PPT文字／表格、邮件线程并查看唯一内嵌英文周报图；邮件发送属性为**11月5日22:27:06（北京时间）**，无Vivian批准回复。内容与下方此前已保存的11月2—6日周报记录对应，作为同源对照，不重复新增会议、批准或完成状态。

- **中英日期差异**：中文PPT直接写17日线上培训、18—19日香港现场UAT；英文图左侧17—20日为概括窗口，右侧也列17日培训、18—19日现场。继续采用明确场次，不以概括窗口扩大现场测试天数或改差旅。中文PPT另列DSC **11月12日MFP／OTB周例会**，属于后续计划。
- **签收节点分层**：PT周报中12月3日目标UAT签收、12月21日计划确认上线，不替代本轮11月5日开发／报表邮件中的三项前置修改及11月9日复核请求。11月6日CAPEX脚本终审和AI SF第四场／周例会均晚于邮件发出，不能据本周栏认定已完成。
- **DSC风险继续看完整清单**：本周报重点为RO／PO预算占额及F类期末实际成本复算，不能因此遗漏两项P2上传问题预计12月底解决、HKM／ID数据及分市场签收待决，也不缩窄11月5日要求的全部黄金类／无系列分析。OTB额度可能重复释放是条件性风险，未有实际重复释放金额证据；加盟库存／周转分母的财务反证继续未结。Sampson配合Elsie、提示风险及先与Sun Fangyu对齐财务周转，不替代正式业务签核。
- **姓名与角色**：英文周报写Li Xinhong，正式中文沿用人员索引及已核邮件的**黎新洪**，不因下方既存周报摘要写“李新红”新增另一人或回退已更正姓名。DSC签字人的中文部门按本次PPT为Elsie／集团财务、Brenda／集团商品、军爷／资讯及通讯应用，英文图保留Jun Ye／ICC原写法。
- **汇报复用**：继续用本周进展／风险与依赖／下周重点三栏、管理层视角及中文先审后英文；采用用户最新指定母版，独立专题仍由用户另行指定。下方周报已记11月10—13日AI SF第5—8场、10—11日三方议题准备、PT与Dennis逐模块走查及11—13日P&L脚本计划，均无完成回执。

同批《【DSC】MFP_OTB 业务周例会_20261105_会议纪要(1).msg》（`libfile_28b9fc9899cc8191a8fbf2f22cf5804b`）与上一轮`libfile_5924db32f8fc8191b4cb2260bb5d2eb5`文件字节完全一致，正文、发送时间及唯一12页PPT已吸收，不重复登记新事件或问题关闭。本轮仅更新共享记忆；本批原件、项目工作簿、Timeline及自动任务未改。


## 11月2—6日财务系统团队周报：11月9—13日工作重点（2026年11月6日吸收）

**证据范围**：Sampson于11月5日（香港／北京时间）发给Vivian的《回复_ Weekly Team Meeting - Finance Systems(3).msg》（`libfile_d0bb0f1935d08191bfe4fa9108195395`），正文为提交本周总结及下周重点，实际业务内容见内嵌英文周报 `image002.png`。周报覆盖11月2—6日（截至当时），下周为11月9—13日。邮件早于11月6日，图中列出的周五活动按当时安排记录，完成情况以实际纪要或回执为准。Vivian仅在所引原会邀中发言；她对AI SF签收的要求由Sampson在周报转述，并与已有记录一致。

| 项目 | 本期进展及汇报口径 | 下周重点及后续节点 |
|---|---|---|
| AI Sales Forecast | 11月3—6日安排需求调研第1—4场。第1场和第3场已有其他材料佐证，第4场排在11月6日下午，同日列有AI SF项目周会。跨项目月度更新（AI SF／o9／Planning Tool）在周报中记录为11月2日预审、11月4日更新。 | 11月10—13日每天一场，推进第5—8场并更新用户需求清单。11月10—11日拟先与Ivy对齐议题和安排，再与李新红（AI SF PM）、孙方雨（DSC PM）沟通。三方供应商集成会周报窗口为11月下旬至12月上旬，日期待定；11月5日调研纪要曾提12月初，仍在此窗口内。 |
| Planning Tool Phase 1 | 周报记录11月2日讨论数据来源、演示BS／CF报表并梳理FP&A UAT场景；3日讨论CFO Scorecard、P&L及上线条件；4—5日开展UAT角色说明和场景评审；5日继续FY28 Budget模板讨论。6日列为CAPEX UAT脚本终审节点。当前工作聚焦场景和脚本准备，Roadmap数据来源仍待核实。 | 与Dennis按模块走查UAT脚本，P&L脚本计划11月11—13日；11月10日CAPEX UAT；数据来源Roadmap先起草P&L部分，再与Dennis核对。11月17日线上参测者培训、18—19日香港现场UAT，周报状态栏17—20日是较宽窗口，按具体分项安排记录。23—27日拟修复、12月3日目标UAT签收、12月21日计划确认上线，继续按既有五项上线条件及邮件签核路径跟踪。 |
| DSC／o9 | 周报记录11月2日财务UAT要求及o9问题跟进，4日向Elsie更新跟进情况，5日召开MFP／OTB周会。11月6日列为UAT阶段性结果及问题确认节点，11月13日目标签收，11月19日Go／No-Go，11月30日计划上线（待确认）。 | 11月13日前支持Elsie核对测试范围、脚本、通过率和P1／P2关闭情况，签收前明确剩余风险。周报所列签收人为Elsie（集团财务）、Brenda（集团商品）、Jun Ye（ICC）；实际签收和分市场范围仍待确认。向Jun Ye跟进RO／PO占额决策，跟踪o9复算全F类期末实际成本的差异金额及比例；与孙方雨对齐财务周转口径后提交o9。 |

### 下次汇报应延续的判断

- **AI SF需求签收**：Vivian要求将三方会实际召开且集成达成一致作为需求签收前置条件，并写入需求清单。11月10—11日为会前对齐安排。调研第5—8场和清单更新继续推进，前置条件在签收时核验。
- **Planning Tool的证据顺序**：邮件汇总的是当周准备与计划；场景细目以当前工作簿为准。CAPEX脚本终审、11月10日CAPEX UAT、11月18—19日现场测试、12月3日UAT签收、12月21日上线确认分别记录。17日线上培训延续已发通知。
- **DSC签收和业务风险**：RO／PO口径待管理层决策，周报提示OTB额度可能重复释放；沿用既有逐单检查逻辑核对承诺、转单和释放时点。全F类复算针对期末实际成本，期初成本仍单列。11月5日详细周会的47项关闭／24项未关、78／79行脚本通过、两项P2上传问题预计12月底才解决，以及海外分批签收待决继续适用；签收前需核对关闭、复测及例外审批依据。

所引会邀的日历字段列11月9日10:00—11:00，历史说明写每周一11:00—12:00，实际场次以最新日历通知为准。团队周会时段与周五周报更新是两个安排。

## 跨模型记忆吸收与口径对齐（2026年11月5日）

### 来源范围与使用原则

本轮吸收Sampson提供的《Sampson_Memory_Export_20261105_full.md》及拆分ZIP。已核对manifest，共65份记忆文件（账号级35份、项目级30份）；ZIP中65份正文全部可在完整版Markdown中逐一对应，不把两个载体计为两份独立证据。导出不含Claude项目中的原始上传资料、完整聊天、Obsidian或Linear原件，不能据此声称重新核验过这些原件。

- [完整导入记忆](https://chatgpt.com/library?file_id=libfile_9061924b6aa08191a74344915a2b3d84&account_id=personal)：保留65份全文、各份updated时间和来源路径。
- [原始拆分包](https://chatgpt.com/library?file_id=libfile_fe75a5d4de088191b0fd459e0a7afda5&account_id=personal)：保留account、01 AI SF、02 PT、03 DSC、05 Catch up with VV及SBUX参考目录与manifest。

新增背景及偏好按附件吸收；项目状态仍按事件日期、原始证据及用户最新明确更正判断。附件的文件更新时间只帮助定位，不自动压过本页已核原始邮件、工作簿和11月5日最新进展。同源摘要不算再次确认；明确区分事实、要求、计划、提案、实施完成、测试通过及正式签收。后续详细问题可按上述来源路径回查，未在本节重抄的历史内容仍保存在导入原文。

### 身份、姓名与角色索引

以下补充来自account/profile及account/people记忆（主要updated为2026年10月22日；Yetta为11月5日）；用于识别人名和职责背景，不据此扩大个别会议中的发言归属、任务指派或签核权。

| 人员／别名 | 工作关系与使用口径 |
|---|---|
| Sampson Sun／孙洋／Sun Yang | 用户本人；Samson常为转写变体。2026年9月14日加入CTF，上海，Finance System Manager；工作时区Asia/Shanghai。 |
| Vivian Lau Man Ming／劉敏明 | 直属经理，香港；附件记职位Associate Director, Financial Systems and FP&A。PT PM、AI SF Finance PM；会议偏好粤语／英文。 |
| Ivy Cheng／鄭凱因 | Finance VP，职级高于Vivian；PT Sponsor、AI SF项目负责人。 |
| Ivy／黄凯仪 | Financial Systems团队同事，附件记香港Manager，负责系统／流程项目、PMO及协同；与Ivy Cheng是两个人，不能合并。 |
| Karen | CFO。11月6日论坛新增本人直接讲话转写，明确库存／现金、结构性改善、主动贡献及全球业务支持要求。此前及具体报表／拼写偏好仍按Ivy／Vivian等原转述来源使用；附件记Vivian于10月22日提及英式拼写，不因本轮讲话改称直接证据。 |
| Patrick／PC | 附件记ICC最高主管、AI SF高层；不能仅凭一场匿名转写出现“PC”就认定具体发言人。 |
| Anita Lu Ying Jun／陆颖君 | 上海，中国区FP&A Topline团队关键用户；Anitah为旧拼写；指定Rita参与DSC参数工作。 |
| Elsie Wong Ching Yin／黃靖燕 | 财务侧DSC对口及数据治理接口；非DSC总体业务负责人，也非全部模块的最终批准人。 |
| 黎新洪／Li Xinhong | AI SF ICC PM；英文周报写Li Xinhong，邮件收件人亦写Li Xin Hong；正式中文用已核黎新洪。“新红”“李新红”为早期误记，不新增另一人。 |
| 孙方雨／Sun Fangyu | DSC PM；“方宇”为转写变体。 |
| Dennis Chen／Denis | Novus PT实施主导，模板、报表、UAT及培训接口；Denis为变体。 |
| Issac Lau／Isaac | Novus PT技术负责人，报表／OfficeConnect；附件记用户曾明确更正为Issac，后续新稿优先此拼写，引用原件不改写原文。 |
| Andy Wu；Fiona | Andy负责Novus资源、估算与可行性；咨询不等于交付承诺。Fiona为可粤语现场支援的顾问。 |
| 方萍；Keith／曹基荣；蔡鲲 | 方萍是入职mentor，SAP主数据／财务流程接口，非“方评”；Keith为香港SAP侧Senior Manager；蔡鲲负责内地运维／主数据与权限，常误写蔡坤。不将其团队事项自动转派给Sampson。 |
| Frank Zhou Bang Yun／周帮云 | PT报表取数及模板映射，熟悉门店临时ID／转营历史。 |
| Yetta Chiu Tsz Yan／趙紫恩 | HQ／FP&A，三年战略规划模型及PT命名／排序、集团UAT接口；不是Novus人员。 |
| Rita／张晶；沈娜；黄元凤／Yuan Feng | Rita提供财务参数；沈娜对接内地年度目标，不扩展到全部市场；黄元凤核验成品OTB链路及原料Mapping，“袁凤”为旧转写。 |
| Caroline；翁洁仪 | Caroline为商品计划／MFP系列拆分接口；翁洁仪对接Elsie的数据治理和财务口径评审。 |
| Zoe／張鈞婷 | 港澳／海外目标复核及HK UAT接口。附件说中文名未核，但本页10月29日正式通知已核收件人显示名，保留更强证据，不退回“未核实”。 |

卢傲环与陆卓君仍是不同人员；上述身份索引不能替换本页按原始邮件确认的具体测试人。人物观察只基于可见沟通和工作行为，重点帮助与Ivy／Vivian协作，不将性格推测写成事实。

### 长期工作方式及责任边界

- **三个交付项目、五个工作入口**：AI SF、PT、DSC是三个交付项目；Project Connections、Catch up with Vivian是管理视图，SOW治理归AI SF。Sampson连接财务需求、业务流程、数据口径和交付，并非最终业务批准人、DSC总体PM或三系统集成总负责人。附件记Vivian于9月29日明确不要求Sampson接替ICC原有AI SF纪要职责；这不妨碍按具体授权整理财务会议纪要。
- **知识与行动各有主归属**：附件记录Obsidian vault经GitHub同步为知识／证据入口，Linear团队SAM承接行动与风险，按工作流归并，不一事一issue；Notion不是主工作台。同一业务对象只有一个主归属，跨项目页面引用并说明影响。导入记忆不等于上述应用已同步。
- **材料更新前跨五入口复核**：既看各项目自身进展，也看管理指示及跨系统依赖；正式优先级、阶段性投入和某场具体冲突安排分开，不能把10月13日“未来4—6周主要投入PT”当永久优先级。
- **沟通节奏**：导出记录常用Vivian 1:1为周二09:30—10:00，前一天发agenda；团队周会通常周一11:00—12:00。实际邀请有调整，以当次日历为准，不据摘要认定固定日历已核实。每周五12:00前备好周报初稿，与现有周五09:00刷新并不冲突；仍用10月23日最新母版，不能恢复10月16日旧字体。
- **输出与复核**：先中文审阅再英文；逐段对照时中文在上、对应英文在下，数字、条件、责任、编号及天／工作日准确对应；不擅修原文歧义或增加义务。英文平实，正式管理材料可采用英式拼写。复杂交付多角度独立复核后裁定，只对实质问题出新版；样式参考不作业务证据。在线文档需配可下载版本。
- **学习与语言**：业务解读重视来源、计算、使用者、跨项目影响及验证方式；正式摘要和学习解读分开。附件记录每日中文Word学习报告的历史请求及英语口语即时纠错／课后总结、粤语从发音学习以参与Vivian会议的偏好；慢速韩语中文讲解、两周日语强化是历史学习背景，不能当现行任务或已建立日程。
- **参考项目隔离**：联想经历只迁移ERP UAT方法，不导入其业务知识。星巴克独立作方案参考，排除杉数科技内容；适用CTF的借鉴要写清前提和差异，不能自动变成CTF需求、决定或待办。本包仅含SBX-001—105及6份分卷／映射文档的索引，不含105条全文，不声称已阅读完整星巴克方案。

来源：account/areas/ctf-finance-systems-role.md（updated 10月27日）、account/topics/work-learning.md（10月22日）、projects/05_Catch_up_with_VV/preferences.md及areas/finance-systems-projects.md（10月29日）、areas/weekly-report.md（10月22日）、projects/01_AI_Sales_Forecast/preferences.md（11月3日）、areas/sbux-reference.md（11月3日）、projects/SBUX_for_AI_SF/areas/starbucks-reference.md（10月30日）。上述日期为2026年，完整UTC时间见manifest。

### 关键更正及冲突处理

| 主题 | 后续采用的口径 |
|---|---|
| AI SF 72,000／54,000 | **纠正旧摘要中的门店数误记**：导出解释为12个forecast origins × 6,000家示例门店＝72,000个考核值，至少54,000个值达标；不是72,000家门店，也不代表覆盖54,000家。75%是考核值达标占比，不等于整体准确率或MAPE，亦不自动变成每店12点中9点达标。此解释来自SOW记忆，详细考核组合仍回原件／蓝图核实；本页Kick-off PPT未定义分母的限制继续保留。 |
| PT阶段命名 | 附件记用户10月26日明确当前只用Phase 1／Phase 2；不沿用End State v4的Phase 2.5／3／3.5。未定内容写“是否纳入Phase 2（TBD）”；旧Phase 3资料仅保留历史，不据命名改动宣称范围或预算获批。 |
| PT当前工作基线及签收 | 11月6日v2.1明确Phase 1独立上传，业务驱动变化在线下重算重提，系统仅按已配置公式折算／汇总／计算；80功能、7要求、13 E2E、18业务场景。11月5日Vivian已提出三项签收前修改并申请11月9日复核，不能按供应商“无回复”规则推定开发及报表已签收。 |
| PT UAT门槛 | 以11月3日已达成共识的Critical＝0、High＝0、每模块Low≤3为当前要求；10月27日v8.1原工作簿仍为≤2，未改原Excel就不能声称公式已更新，更不能声称UAT通过。 |
| 价格带 | PT库存预算按10月27日正式邮件从200k改100k；11月6日v2.1再列Karen要求FY28 Topline及Revenue／COGS补充100K ASP价带信息，CN／HKM／ID／Group均覆盖。币种、门槛边界、字段、跨币种及填报方式待核，不能视为已配置。AI SF SF001以11月9日Sampson书面补充为当前要求：按货类识别已售ASP高于100K的数量及销售额，Xin Hong确认ICC历史数据、Yichen提标签设计；币种及详细口径待核。旧示例及Elsie库存记录保留历史，不混用为当前AI SF已定口径。 |
| Karen FY28 Topline评审 | 附件项目02记10月26日将评审从2027年1月11日改为**1月8日**（Karen 11—12日不可用）；录为“导入的后续调整记录，原始会邀待核”。不再无条件沿用11日为最新，但也不声称已核实新日历；1月5—8日提交窗口与管理层评审日是不同节点。本轮未改Timeline。 |
| Monologue | DSC／管理沟通记10月1日起并入东南西北四区；11月5日AI SF访谈另有并区日期及分析tag待核。保留业务语境及日期差异，不恢复“始终独立于四区”，不据此删除系列输出或认定主数据配置已完成。 |
| DSC Release 1 | 按11月5日周会更新：1.6财务视角成品OTB滚动仍在范围；11月6日为阶段性结果／问题确认、13日目标签收、19日Go／No-Go、27日准备完成、30日计划切换。两项P2上传问题预计12月底才解决，分市场签收及例外未获批准；旧18日Go／No-Go仅留作历史，不把计划当上线事实。 |
| DSC缺陷与周转提案 | 11月5日邮件／PPT一致报Closed47／未关24，不能倒推10月29日邮件44与Excel47的旧差异原因已查明；66.2%是问题关闭比例，不是UAT通过率。10月30日双扣及分母方案受11月2日财务意见质疑，11月5日供应商再次提出扣减但未调和冲突，仍不能写成“方案已定，仅等扣减比例”。 |
| 三供应商会及签收 | 11月5日拟12月初对齐I/O，具体日期未定；旧10月／11月／12月7日或14日当周只是历史。实际开会且集成对齐是AI SF需求签收前置，财务调研不能替代。 |
| 其他不能升级为定论的摘要 | 同一o9租户／主数据仍是预期；Dummy Store仍是参考候选；Weekly是否调整／经PT待细化；A单锁预算只是待核；共享报表允许COPY、不允许MOVE不能推出全部禁止格式编辑；FY28全币种FX方向不能统一按摘要推断。保留本页原证据边界。 |

以上冲突核对以本页截至11月5日的原始资料分析为主，导出项目01（updated 11月4日）、项目02（主要updated 11月2日）及项目03／05（10月29—30日）为补充。本轮未回退UAT v1.8、11月3—4日AI SF书面更正、11月5日调研和受限FY28指引。

### 新增业务与历史资料检索线索

以下保留附件中的历史知识和文件定位，不代表本轮重新读取原始SOW、日报、字典或模板；正式计算、合同应用及实施前仍按适用原件核验。

1. **AI SF蓝图清单**：10月12日《SOW1008_蓝图设计细化清单_中英对照.xlsx》正确历史规模为75项蓝图事项（15项明确蓝图、3项明确调研、57项方案细化）＋13项其他确认＋336条原文索引，基线1008 clean(3)；不回退154项旧表，不恢复用户删除的H列原文定位和A3—A5说明。SOW的回测起点2017/1与图2017/8、每月12 round定义、零实际数处理、试运行时长等仍有原件核对线索，不从导出自行裁定合同义务。
2. **预测与计算口径**：数据湖与Power BI是不同对象，不写“数据湖（Power BI）”。同口径汇总ASP＝汇总RSV÷汇总QTY，不加总或简单平均子项ASP；SOW记忆中的RSP−Discount金额与Kick-off中的RSP×(1−Discount%)涉及不同单位，应显式区分。九份10月14日滚测底稿不是固定1→2→3→4串行；2.0有RSV／REV／plugin三个入口，4.0重点系列可直接取1.0。地区、日历周、月目标须按范围／版本勾稽，不能简单月÷4；22%翻新、40%新品等仅为个案示例。
3. **商品字典**：stock_type为详细货类且单独不能充当唯一映射键；stock_nature为款式／业务性质；material_nature_group为主组；Group_Report_Type、Business_Type_1为独立维度。“定价首饰”不自动等于R；报表Gem-set(A)、K gold不能改写字典A钻石、K玉类。历史product nature2.xlsx索引为12,369条、55列、568个stock_type、26个主组，updatedt=2026-10-01不等于生效日或当前配置。IF工艺金条／金章、TF投资黄金、ZZ不适用、ZX礼券；部分模型IF／TF并F仅适用于其自身模型。重点系列映射（如HUA／传承、Rouge／传福、JOIE／传喜）回主数据确认。
4. **财务术语与日报**：NGP＝Normalised Gross Profit，不是净利润；RO需求单、PO采购单、O3在产订单，RO→PO与PO→receipt提前期分开，franchisee stock collection指加盟商取货。10月11日Power BI《國內財務日報》历史样本含日／周累／月累／季累／年累，以及整体／直营／加盟合计／寄售／批发；另《分店性質》分直营、加盟寄售、加盟批发。单位百万、币种未标明；“预算／滚测”与“目标”的分母、各页季度滚测达标率与月度滚测达标率相同（包括年累计页）的对应分母版本、CJ映射及电商过滤均需核实，不用样本当今日业绩。
5. **CAPEX治理背景**：PT不是项目管理系统；稳定项目名称／负责人／市场与各周期金额／时间假设分开。导出记Tag Name用项目开始周期（如FY28 Budget）替换New／Carry-forward标记，项目作dimension。Ivy拟由Frank建CAPEX／A&P／Professional Fee集中Excel编码库、取消项目关闭原码、用途变化另建新码；仅记计划，不写成已建库、已批准Phase 2设计或现成能力。伍琦为IT CAPEX业务用户，武琪／武奇／穆奇为转写变体。
6. **PT报表单位历史要求**：10月26日记录千元／百万元P&L结构一致，QTY按千、ASP按元两位小数并标单位；门店输出不显示小数、输入页保留以暴露问题。OfficeConnect全工作簿缩放可能误缩放门店数／金价，应按指标处理。保留11月2日以后输出路线的新要求，旧讨论不锁定当前方案。

来源路径：projects/01_AI_Sales_Forecast/areas/ai-sales-forecast.md（updated 11月4日）、topics/ctf-business-glossary.md（11月3日）、topics/ctf-mainland-daily-finance-report.md（10月28日）；projects/02_Planning_Tool/areas/planning-tool-capex-template.md（10月29日）、areas/planning-tool-reporting.md（11月2日）、people/wu-qi.md（10月26日）。

### Excel参考样式及维护范围

导出项目02/preferences.md（10月28日）记两套参考风格：A为Arial、16pt红标题#CA001B、浅灰KPI#F4F2F1、10pt红底白字表头、10pt正文#202327、Topic加粗、白／#F7F6F5交替、细边#E2DEDD；B为Noto Sans CJK SC、17pt酒红标题／KPI#8F1830、11pt灰标签#68727A、11pt正文#263238、#F8F6F4／白交替、无边框及使用说明页。两套都关闭网格，A另有冻结表头、无合并要求。**它们是不同参考，不混成统一母版；以后编辑先读目标文件最新实物及用户修订，保持其字体、列宽、布局和语言。** 本页10月28日已核Elsie清单的中英差异继续有效。

本轮实际维护对象仅为此共享工作记忆：65份已完整分工审阅、与现有相关记录对照，全文留在原附件供检索。没有改写原附件、项目Excel、日历、自动任务或外部项目系统；不把附件中的历史定时要求当作本轮重新创建任务的授权或执行证明。



前版记录：版本：v43 · 2026-11-06。修订：吸收Sampson发给Vivian的11月2—6日周报邮件，补充AI SF第5—8场与三方会准备、Planning Tool脚本及P&L数据来源路线图、DSC签收人及签收前待办；区分周报计划与实际完成证据。此前11月5日DSC周会及五项目各项详细记录继续保留。

前版记录：版本：v41 · 2026-11-05。修订：完整吸收并交叉核对Sampson提供的65份Claude记忆文件，新增人物／职责／工作偏好及历史资料索引，纠正72,000／54,000误作门店数，明确PT仅Phase 1／2、Karen评审新日期线索及冲突处理；保留11月5日最新UAT v1.8、AI SF调研、FY28受限指引及全部既有证据边界。

前版记录：版本：v40 · 2026-11-05。修订：按Vivian转述Ivy的新要求，在Planning Tool UAT中英文v1.7上各新增BIZ-16（HJ、eCom及HOF分别跨市场汇总），更新为v1.8，业务场景16条；保留同版本／期间、币种、映射、抵销、下钻及重提验证。Lucanet中HJ CN销售可能缺失仅记为后续待核，非已确认缺口或本次UAT前提；完整保留全部此前项目事实。

前版记录：版本：v39 · 2026-11-05。修订：吸收Sampson最新Planning Tool UAT v1.7中英文场景清单，记录75条功能检查、6条Ivy脚本要求、13条E2E及15条业务场景，更新12人分工和拟定场次；明确1分钟合并及可用下载门槛，并保留导入语义、NOP／NP联动、Scorecard范围、OTB案例等未决事项。原Excel不改，最新草稿不等于功能通过或正式签收；此前AI SF、FY28受限指引、Planning Tool、DSC和其他项目事实完整保留。

前版记录：版本：v38 · 2026-11-05。修订：吸收11月5日AI SF第三次需求调研，补充年度／季度／月度编制差异、按月金价假设、历史标签分层、样表和指标清单、Flex及转营口径；明确11月10日上午／中午先填已知部分、12月初三方会仍待安排。以实际转写为会后依据，会前问题邮件不等同结论；保留11月3—4日更正、既有预测能力和签收前置，完整保留同日FY28预算汇率／黄金价格指引及其传播限制、其他项目内容。

前版记录：版本：v37 · 2026-11-05。修订：吸收Yetta于11月5日发布的FY28预算汇率及黄金价格指引，记录人民币汇率0.8516、Karen已确认的4,200—4,400 USD/oz金价路径、月／季／全年口径及收件范围限制；保留金价7.8与FX隐含7.83的差异、其他币种报价方向和系统应用待核，不将预算假设发布等同系统已更新。其余项目事实及历史完整保留。

前版记录：版本：v36 · 2026-11-04。修订：吸收11月3日AI SF首次需求调研及Sampson11月4日已发更正邮件，明确五场景、To-Be、假设职责逐项TBD、数字化备用流程、月周勾稽及全部系列输出；保留13／33周邮件差异、示例参数和未决接口边界。完整保留最新Planning Tool管理层状态会、上线共识、报表要求及其他项目内容。

前版记录：版本：v35 · 2026-11-04。修订：吸收11月3日管理层状态会及11月2日报表会后邮件；将五项上线条件与邮件签核路径更新为会议共识，补充20个license、逐场景通过标准、Excel报表分工及CF期初拆分；同源UAT邮件去重，保留实际执行／正式签核待证据及其他项目全部内容。此前修订：吸收Sampson11月2日DSC财务UAT会后六项要求及会议转写，记录加盟库存无需机械二次扣减的财务解释（待Elsie确认）、周转分母争议、F类差异待算、11月5日行动、海外签收风险、ASP补充和导入范围待核；保留既有书面范围、统计差异及其他项目内容。此前修订：吸收Sampson11月2日已发UAT会后要点；登记Sandbox基线加独立调整额需求P2-013及其低优先级、非Phase 1上线前提、Phase 2待评估边界；补充后续自动识别和增量去重规则。此前修订：补充Vivian共享报表复制／移动及格式修改权限UAT要求，区分明确预期与待确认权限。此前修订：吸收赵秋红10月30日AI SF需求调研计划邮件及线程内嵌表，记录拟11月3日起两个月的分周议题／产出、Ivy待反馈、早晚版差异及业务可用时间冲突；保留三供应商会议及集成对齐后方可签收的前置条件。保留此前o9加盟库存／财务周转提案、UAT统计与排期差异、Elsie追踪表、Planning Tool、CAPEX19项及其他项目历史；计划提交不等于批准、会议已举行或成果已完成。

本文供 AISF、Planning Tool、DSC、Project Connections、Catch up with Vivian 共同引用，作为简明阅读入口。完整事实、决定、原始材料和历史仍保留在各项目 vault 原页；跨项目对象与行动沿用现有 Linear 主档和工作流。本文不替代原页，不改变各 Project instructions，也不声称覆盖全部历史。

## Planning Tool UAT v1.8新增：HJ、eCom与HOF集团视图（2026年11月5日）

后续状态：11月6日已收到v2.1，当前数量、Phase 1计算／重提边界及新增场景以上方v2.1专节为准。本节保留11月5日版本历史，不把当时自动联动期望继续当作当前范围。

- 来源：Vivian聊天截图《image(20261105-132001).png》（`libfile_bc83024a77848191b3049612e7e0203a`），19:44—19:45。Vivian转述Ivy刚要求Dennis增加汇总HJ、eCom与HOF的UAT场景；HJ明确为High Jewellery。Sampson要求在最新清单上补充一个scenario。
- 已在中英文清单Sheet3追加**BIZ-16：HJ、eCom及HOF集团视图**，更新为v1.8。仍为75条功能检查、13条E2E、6条Ivy脚本要求，业务场景由15增至16，测试人员名单保持12人。两份工作簿沿用原有文件身份：英文`libfile_68539bb8451081919e4d96fd69220784`，中文`libfile_89663f7d5f5081918732e7e375bbeead`；最新版本优先于下方历史v1.7。
- 场景：相同版本／期间下，分别形成HJ、eCom、HOF的跨市场集团视图，与底层市场／业务数据核对；修改一项输入、重提并重新合并，验证相关影响正确反映。按已确认映射、统一报告币种及适用抵销规则勾稽，无漏计／重复计入，并可下钻追溯。关联GC-01及E2E-03，不另加重复功能项。建议Yetta与相关市场／业务测试人执行，仍TBC；Dennis支持脚本，Dennis与Finance先确认指标、适用范围及映射。
- 口径依据：6月16日Kick-off纪要明确分别需要Group High Jewellery／Group HOF／Group E-Commerce；6月23日Scope & Timeline纪要以CN／International／HK的eCom汇总为Group E-Com举例，并讨论Level Attributes。因此不将HJ＋eCom＋HOF机械相加成一个独立总额，也不推断三类互斥或最新系统映射已配置；不扩展本轮未要求的Monologue，HOF全称保持未展开。
- **Lucanet另项待核**：Vivian说后续“probably before Phase 2”检查Lucanet覆盖范围，举例HJ CN sales可能未包含。记为后续可能在Phase 2前进行的数据来源覆盖核查，非确定截止日期；“可能缺失”不写成已确认缺失。核实数据项、维度／实体、期间及来源后，再评估缺口／替代来源；不将Lucanet自动集成或该核查完成变成本次UAT新增前提。当前未新增Phase 2实施承诺或自动更新需求Tracker。


## Planning Tool UAT 历史场景基线 v1.7（2026年11月5日吸收）

### 来源、版本及使用边界

- Sampson在11月5日该轮明确将附件作为“最新的场景清单”要求吸收。当时工作基线为《Planning_Tool_UAT_Scenarios_v1.7_EN (1).xlsx》（`libfile_68539bb8451081919e4d96fd69220784`）和《Planning_Tool_UAT_Scenarios_v1.7_CN (4).xlsx》（`libfile_89663f7d5f5081918732e7e375bbeead`），当时优先于v1.5／v1.6或独立Ivy补充表。11月6日起整理场景、分工及脚本应以上方v2.1专节列明的文件及ID为当前基线；本节及此前版本保留历史，草稿不等于业务批准、功能交付、UAT通过或签收。
- 已逐表读取两份工作簿，交叉核对结构、场景ID、数字例子、门槛、分工及与v1.6的变化；未修改源Excel。中英文未发现实质性场景／门槛／人员差异。英文dashboard与中文输入页在部分行表达不同；Currency realignment中文写“货币重估”，继续按本项目现金流汇率衔接定义理解，不扩展为通用重估功能。
- 四张表为Framework／测试框架、Scenario List／场景清单、Ivy Comments & E2E、Tester & Access／测试人员与权限。Sheet2有**75条功能检查**（B5:B79）；Sheet3有**6条脚本要求、13条E2E、15条业务场景**。不同层次用于互相覆盖，不相加冒充独立通过用例数。Sheet2的Remark／open point列全空，不代表历史待确认项已关闭。
- 功能检查索引：FD基础12、CS通用提交7、SC门店3、TL销售3、PL损益3、NP从NOP到NP4、GC集团合并及报表3、BC资产负债／现金流／Key Metrics5、IN库存5、OT采购预算3、AP费用7、CX资本开支12、CR通用审阅8。CS／CR为跨模块通用层，不将这13个前缀误称13个独立签收模块。
- 相对v1.6的73条，v1.7移除独立Import dimension（power user）及Management-review export usability，后者实质移入Sheet3；新增FD-11 Final锁定、FD-12用户组页面／报表权限，恢复GC-03明细下载，并新增CX-12默认付款排期及折旧，合计75条。CX-12纳入的是默认计算及CAPEX报表验证，不据此将实际CAPEX／折旧实际数的后续阶段事项纳入Phase 1。

### Ivy的要求与执行方式

1. **目的**：用真实业务事件验证完整预算／预测流程，以及一处数据或假设变化后，跨模块和集团结果是否正确联动。顶层顺序覆盖门店数→Topline→Revenue／COGS／NGP及抵销→SG&A／OE→NOP至NP→集团合并→报表下载，并补全Inventory／OTB、BS／CF及周期控制。
2. **分工**：功能检查分给代表测试人，市场特殊逻辑另测；E2E必须各市场提交、Yetta集团合并。Framework仍明确Import、本人报表及导出由所有相关测试人执行，不能把“一人测一项功能”扩大成其他市场不测自身输入／输出。
3. **脚本**：Dennis将功能脚本与E2E脚本分开，逐项写清预期结果，供测试人判断Pass／Fail。若系统无自动提示或拦截，Dennis解释实际行为、登记限制并纳入培训；不能将所有业务异常一概假设为已有强制阻断，也不能自行将明确要求降级。CAPEX零值允许、负数网页录入及导入均拒绝的要求仍明确保留（CX-10）。
4. **速度**：GC-01、E2E-03、BIZ-13均规定集团合并不得超过1分钟，超过即Fail；NGP计算及下载也记录耗时。数据量、并发、计时起止须在脚本界定，不能把1分钟套给所有计算／导出步骤。
5. **输出是签收前提**：下载必须可用，A&P／Professional Fee上传与下载相符，CFO Scorecard符合Frank格式，输出能用于团队P&L／CF文件，并记录下载速度。各团队Excel文件链接工作另行跟进，不一概纳入UAT脚本；CR-07 OfficeConnect仅在Karen的P&L文件选用该方案时测试。

### 13条E2E主线（Sheet3 B16:G28）

| ID | 关键流程及验证点 |
|---|---|
| E2E-01 | FX／金价未就绪却先提交后重启：管理员仅清指定市场、版本及剩余预测月份，保留实际月、其他市场／表／版本；具体清除能力待核。 |
| E2E-02 | 全市场依次提交门店数、RSV、Revenue／COGS至NGP；Rita负责CN Topline、Zoe负责HKM、Sampson负责ID，P&L分别为Jin Xin、Ben Hui、Sampson。 |
| E2E-03 | Yetta集团合并及CN批零抵销；例：批发120收入／100成本、零售150／120，合并前270／220，两边各抵销120后150／100；合并超过1分钟Fail。 |
| E2E-04 | 只改FX，本币业务输入不变，集团HKD及SG&A正确更新；CF的Currency realignment结果正确。Sampson、Yetta及Arthur协作。 |
| E2E-05 | 只重开CN，HKM尝试修改仍被拒绝，验证选择性开放及重新锁定。 |
| E2E-06 | HKM改门店数但未改Concept、CN改RSV但未改Signature；集团发现不一致，Yetta以Explore Cell下钻，开放相关市场修正再提交。提示／拦截按实际能力核验并说明限制。 |
| E2E-07 | NOP锁定后录入NP调整；CF借款／黄金贷款增加需要修改融资成本，重提NP；Dennis说明版本和命名，1A／1B仅为例子。 |
| E2E-08 | 上游SG&A改变NOP，已有NP调整项保持不变，NP随NOP正确更新；Yetta依次合并NOP和NP，不能要求重录既有调整。复制基线与自动联动的设计仍待验证。 |
| E2E-09 | 2+10临时版→带入June actual→3+9 Final，SG&A即可演示；由Dennis按步骤说明Actual化及版本流转。 |
| E2E-10 | Final锁定后发现SG&A实际数210应为201，仅开放有关市场、更正、重锁及保存Final；版本识别／命名和权限程序由Dennis说明。 |
| E2E-11 | 市场上传库存、Vicky集团审阅；分别测FX、金价及COGS变化。已上传库存的金价变化须让用户看见、按需重算重提；库存固定而COGS下降时周转天／月数增加。 |
| E2E-12 | Arthur验证FX／金价变化后的CF；换算／衔接正确，黄金采购现金流按需人工重算及重提，不默认为所有手工上传金额自动重估。 |
| E2E-13 | 各团队取得可用下载，A&P／Professional Fee核对，Scorecard符合Frank格式，记录速度，签收前能用于P&L／CF管理层文件。 |

### 15条模块业务场景（Sheet3 B32:G46）

- BIZ-01—03：开店后门店数10／20／30变11／21／31但Concept未变，每月差1；第2个月关店后10／19／29，Concept随后月份多1；直营转批发，Concept不应无条件随经营模式变化。Concept按月手填不自动滚动。
- BIZ-04—08：数量固定改RSV，ASP重算；预测负销量无效，实际退货另分；RSV／Qty缺失或不匹配导致ASP零／负／错误须检查；同月同店RSV／Qty不应超过Topline，不以月度SSSG之和推季度SSSG；Signature100m固定而总RSV120m→90m，剩余20m→−10m应提示。不得从“不按月加总季度”推成其他期间无需有效性检查。
- BIZ-09—11：商品收入漏COGS与可零COGS的服务费收入分开；收入变而SG&A金额不变，费用率及时重算；A&P的P&L汇总修改而费用明细未改，验证差异发现与处理。不能因模块标题同时含Professional Fee就声称已有独立完整Professional Fee差异案例。
- BIZ-12：**Elsie／Lu Zhuojun提供真实历史OTB异常案例，计划11月6日与Lu review；收到后补充预期。当前仍待补，未把计划写成已开会或案例已收齐。**
- BIZ-13—15：NGP／集团合并／下载计时；A&P／Professional Fee上传下载一致；Frank提供Scorecard格式给文件所记“ Issac ”，按该格式下载后签收。姓名拼写未另核，不自行改名；Frank格式仍为待落实输入。

### 必须保留的待确认项与范围边界

- **NOP与NP**：NP-01复制市场NOP作为集团基线，而E2E-08要求上游变化传至NP；旧设计可能脱钩的缺口未有关闭证据，Dennis须演示复制、刷新及合并顺序。GC-02要求Frank Scorecard刷新，与Sheet3排除团队Excel链接脚本的边界也须对齐，不扩展为全部Excel集成已定。
- **导入／恢复／清除语义**：FD-03旧版恢复到现有目标且清空目标多余数据、FD-09按市场／月份清除、CS-04空白保留旧值，均是新版预期而非实现证明。AP-04／CX-04称全量替换，但漏行“删或保留由Dennis说明”仍待定；AP-05增量可更新已有行，CX-05仅新增项目，需逐模块明确模式、键、漏行、0／空白及重复上传规则，不能擅自统一。
- **维度及权限**：CX-02询问Power user能否导入时新建维度，Pass条件则写可以；须核实际维护流程及权限，不将主数据维护权等同交易导入自动创建权。FD-11管理员解锁Final及审计、FD-12用户组可见／读写范围亦需测试；表中Power user标记不证明账号配置已完成。
- **Actual与FX**：FD-04自动显示已关账实际月不等于外部Actual接口自动化已上线；加载人、cut-off及实际数未更新处理仍待核。BC-03明确期初＝上月期末＋Currency realignment，首个预测月可正可负、以后月份为0；FX改变后的人工／自动责任由Dennis说明。
- **金额、余额与比率**：CR-04金额按适用维度求和，库存／BS取期末，ASP及比率从正确基数重算，SSSG按期间口径。IN-03新版要求“月末库存／累计COGS×相应天数或月数”，具体累计区间、天／月数、0分母和维度匹配仍待定义；库存固定、COGS下降对应周转期间变长，不写成周转效率提升。
- **100K及金价**：价带最新阈值为100K，输入Total与一个价带、剩余为差额，负差额提示且不禁止保存；币种、分类价格基础、恰好100K归属仍未由本稿明确。FD-08／OT-03按月、按版本金价及原料黄金数量估值，10kg×金价须先对齐单位／币种；OT-03自动公式不代表所有已上传库存／现金流自动跟随金价变化。
- **默认CAPEX规则**：CX-12按开始日期后2／3／4／5个月及配置比例分期，按完工日期及折旧月份计算；须验证具体规则、日期边界和报表输出，不把示例固化为未经确认的统一项目参数。
- **控制强度**：SC-03红色差异、TL-02／IN-02黄色负差额及业务校验均需实测，区分允许保存、是否允许提交及如何跟踪修正。没有提示／拦截时的接受方式需要说明和确认，不自动认定已实现，也不以培训替代CAPEX等明确强制要求。原0／0／3上线门槛及其他上线条件不因场景稿更新而取消。

### 最新测试人员与拟定场次

本表共12人（此前v1.6为13人），Cheng Dan未列入新版；CN P&L／费用现列Jin Xin。这仅反映最新UAT清单，不推断Cheng Dan退出整个项目。场景列仍标Proposed tester（TBC），日期是工作簿拟定安排，不证明邀请／出席确认。

| 测试人 | 范围 | Power user | 场次 |
|---|---|---|---|
| Sampson Sun | ID Topline／P&L；HQ费用；基础设置 | Y | UAT前设置；11月18日全部三场 |
| Yetta Chiu | Group Topline／P&L及合并 | Y | 11月18日Topline及P&L；19日14:30—16:00合并 |
| Arthur Leung | Group NOP至NP／BS／CF／Key Metrics | Y | 11月19日14:30—18:00 |
| Rita Zhang | CN Topline | N | 11月18日09:30—11:30 |
| Zoe Cheung | HKM Topline／库存 | N | 11月18日Topline；19日库存 |
| Jin Xin | CN费用／P&L／COGS／SG&A／Other Income | N | 11月18日全天 |
| Ben Hui | HKM费用／P&L／COGS／SG&A／Other Income | N | 11月18日全天 |
| Shen Na | CN库存 | N | 11月19日09:30—13:00 |
| Vicky Cui | Group库存 | N | 11月19日09:30—13:00 |
| Lu Zhuojun | OTB | N | 11月19日09:30—13:00 |
| Wu Qi | HQ CAPEX | Y | 11月10日线上 |
| Tang Jin Ke | HQ CAPEX | N | 11月10日线上 |

本轮仅增量更新共享项目记忆；源场景Excel未改动，未发送草拟邮件、未替用户确认测试安排，也未声称追踪表、GitHub、Linear或自动任务同步完成。


## FY28预算汇率及黄金价格指引（2026年11月5日）

### 来源、批准及传播范围

- Yetta于2026年11月5日12:13:33（北京时间／香港时间）发送《FY28 Budget FX Guidance and Gold Price Guidance.msg》（`libfile_692be5191a9481918deb10552349a67b`）。邮件明确：**FY28人民币汇率假设更新为0.8516；4,200—4,400黄金价格指引已与Karen确认**。金价单位由附件确认为USD/oz。不能据此扩大为Karen已批准全部FX币种或各系统实现。
- 邮件包括Aaron于11月4日19:09发出的FY28 Budget FX Guidance线程；本轮按Yetta最新正文和所附FX v2／Gold v3取值，不从旧版号猜测此前具体数值。
- **受限使用**：Yetta与Aaron均明确仅限当前收件范围内部使用，不向其他团队转发或进一步传达。Sampson、Vivian在本次To名单，Ivy、Elsie、Aaron在Cc名单。本节用于Sampson个人工作记忆；后续面向供应商、ICC或其他团队的材料／导出／自动汇总，不应自动带出受限具体参数，需先确认可分享范围。跨项目分析关联不等于扩大邮件分发授权。
- 两份原始Excel：黄金价格《FY28 Budget 黄金价格指引 Gold Price Gudiance v3.xlsx》（`libfile_0c5dd9ae63248191946060f3a63dd410`）；汇率《FY28 Budget FX guidance - sent v2.xlsx》（`libfile_b5b82e4328f88191ab72db9fea8f05e1`）。本轮读取邮件正文及表格缓存值／公式，未改动原附件，也未导入或调整任何业务系统。

### 黄金价格：FY28正式预算区与时间口径

取值位置为`FY28 Budget!E124:U135`，E:P对应Apr—Mar，Q为Full Year，R:U为Q1—Q4。该表同时保留多个历史版本，不能将FY27滚测区或其他sheet当作FY28预算当前值。FY28 Apr期初`E127=P113`，衔接同sheet内FY27 7+5F的Mar期末4,200。

| USD/oz口径 | Q1（Apr—Jun） | Q2（Jul—Sep） | Q3（Oct—Dec） | Q4（Jan—Mar） | 全年 |
|---|---:|---:|---:|---:|---:|
| 期初（row 127） | 4,200 | 4,250 | 4,300 | 4,350 | 4,200 |
| 期末（row 128） | 4,250 | 4,300 | 4,350 | 4,400 | 4,400 |
| 期间平均（row 132） | 4,225 | 4,275 | 4,325 | 4,375 | 4,300 |

- **4,200—4,400是表内全年期初至期末的预算路径，不能理解成各月任意选择的区间，也不能把4,400当全年平均**。row 129每月增加`50/3=16.666666… USD/oz`（等价于全年200/12），每季累计增加50；本月期初承接上月期末，月均价为本月期初与期末的算术平均。全年`Q132=AVERAGE(Q128,Q127)`为全年期初与期末平均；FY28线性路径下，它恰好等于12个月均价的平均。季度均价在本路径下也与对应三个月均价的平均一致，没有按月份天数加权；不能把这一等价关系无条件推广至其他非线性版本。
- 月均价Apr—Mar依次为4,208.333333…、4,225、4,241.666666…、4,258.333333…、4,275、4,291.666666…、4,308.333333…、4,325、4,341.666666…、4,358.333333…、4,375、4,391.666666… USD/oz。展示可四舍五入，导入／计算应保留适用底层精度。
- row 134：`HKD/g = 期间平均USD/oz × 7.8 ÷ 31.1035`；row 135：`RMB/g = HKD/g × 0.8516`。全年缓存分别为1,078.3352355844202 HKD/g与918.3102866236923 RMB/g。此公式明确该人民币换算使用**1 HKD＝0.8516 RMB**；不要反向相乘。
- row 130为增幅（增量／期初），全年约4.7619%，不是另一组金价。金价、单位、期初／期末／平均、版本及适用期间必须一并引用。市场金价假设不直接等于零售ASP或各货类售价；本附件没有确认向ASP、销售量、库存或OTB传导的业务规则。
- **历史区域只作背景，不复制其残留公式作为标准**：另七个sheet均隐藏，当前sheet亦隐藏若干历史行。FY27 7+5F全年`Q117`采用全年期初／期末平均4,404.175，而季度`R117:U117`采用月均价平均，非线性路径下不等价；`K114:P114`的Increment均为4，却不等于对应期末减期初（如K113−K112＝−262.75）。本轮保留原样并记录差异，不将其误认为FY28当前金价路径错误或系统已有缺陷。

### FY28 FX指引：保留原值和报价方向待核

来源为唯一sheet `FY28 Budget - sent`，row 4币种代码，row 12为FY28 Budget；rows 6—10为FY24／FY25／FY26平均、FY27 Apr—Sep平均和FY27 Sep期末等历史比较，不能作为当前预算假设。

| 币种 | row 12原值 | 币种 | row 12原值 |
|---|---:|---|---:|
| CNY（B） | 0.8516 | GBP（L） | 0.097 |
| USD（C） | 0.1277139208173691 | NZD（M） | 0.22 |
| MOP（D） | 1.0309278350515465 | CAD（N） | 0.18 |
| TWD（E） | 4.0621 | KRW（O） | 172.7116 |
| MYR（F） | 0.52 | PHP（P） | 7.8 |
| SGD（G） | 0.1628 | THB（Q） | 4.2786 |
| BWP（H） | 1.75 | AED（R） | 0.467 |
| EUR（I） | 0.113 | VND（S） | 0.0003 |
| JPY（J） | 20.2 | IDR（T） | 0.00043 |
| AUD（K） | 0.183 | MXN（U） | 0.41 |

- FX表没有明确标注统一基准货币、报价方向或每100／1,000单位等倍率。人民币方向可由黄金表公式确认；其余币种不能仅凭表格位置认定全部同向。USD数值倒数为7.83；VND／IDR／MXN与其他列的数量级及疑似报价习惯不同，应请Finance确认，**不能擅自倒数、纠错或套用统一乘除公式**。
- USD单元格显示约0.1277、MOP显示约1.0309，但实际存储精度如上；IDR显示到5位小数。使用表内原值、显示值或系统规定精度需明确，不能在导入时无意截断。

### 已识别差异及跨项目复用边界（分析／待确认，非新增会议决定）

1. **美元兑港元基准有差异**：黄金表换算硬编码7.8 HKD/USD；FX表USD原值若按USD/HKD解释，倒数为7.83 HKD/USD。按7.83替代7.8会令同一USD金价的港币及人民币换算值上升约0.3846%。这是附件间的口径差异，不是已证明哪个文件错误；需向Yetta／Aaron确认是否有意采用不同基准及最终适用规则，未擅自更正。
2. **Planning Tool**：可关联已有版本说明、仅改FX的S2 UAT、金价按月输入、集团币折算与CF Currency realignment等核验主题。应区分预算参数更新、版本绑定及实际导入验证；本邮件没有证明系统参数已改、UAT已通过，也没有规定所有P&L／BS／CF项目都用同一种均价或汇率。
3. **AI SF**：本次为集团金价假设来源和时间展开提供了实际资料，有助于逐项确认AI driver／PT adjustment／historical tag、单位和情景基线。不能把预算指导路径当作模型预测结果，也不能把市场金价变化直接等同ASP同幅变化；具体参数及原附件受传播限制。
4. **DSC／Project Connections**：既有Rita暂按月上传、同月各周相同的分工未改变。须确认DSC相应指标使用月均、月末还是其他口径，及USD/oz、HKD/g、RMB/g的转换；附件发布不证明已上传或三系统已完成同步。此前Anita口述集团按季度提供金价，与本次工作簿月度明细／季度汇总可并存，实际接口及使用规则仍待明确。
5. 本轮仅更新共享工作记忆；系统设置、需求Excel、问题Tracker、邮件、GitHub、Linear及自动任务均未据本次附件实际修改。上列检查点为资料复用与待核说明，不是业务已批准的新需求或已分派行动。

## AI SF年度／季度调研及数据准备增量（2026年11月5日）

**证据与状态**：完整读取《智能纪要：年度及季度预算编制相关调研 2026年11月5日.docx》原始转写（`libfile_9e4f557c2114819195ffe71bb79b0351`，录音时段13:30—15:14），并核《回复_ Sales Forecast User Requirements Discovery Meeting 3.msg》（`libfile_04806acf0c34819181c553c42fba7100`）正文及发送属性。音频（`libfile_efa909ccc2048191b5e7d32225e5d61d`）未回听；转写地点、模糊姓名／术语不作独立事实。赵秋红MSG于11/5 **12:26:26（北京时间）发送，早于13:30会议**；虽然开头写“today’s meeting”，应定性为会前问题／准备清单，不能当作会后确认。15:27是消息对象保存属性，不是发送时间。唯一附件为供应商标志图片，未附业务Excel；正文提到清单不代表样表已交。

本次已开展年度／季度业务访谈并展示现有套表，进一步明确现状与期望；未证明字典批准、资料齐套、算法启用、接口完成或需求签收。11/4 Sampson关于逐项明确AI driver／PT adjustment／historical tag及五类版本命名的更正继续有效。

会前清单用于索样、询问维护部门及整理定义，允许后续增减。指标、假设表多数栏位未填，开店预填Y也不代表整表确认。邀请名单仅证明邀请范围；Anita在约53:49离会，后续由Rita展示细节，不能将全部发言当作所有受邀人逐条批准。

### 编制目的、滚测流程与职责

**Budget与Quarterly的核心差别是起点**：Budget先有集团给各市场／地区的奋斗目标，财务据此编细节及举措；Quarterly没有预设总数，根据最新实际、金价、门店计划及举措形成展望，再与地区确认承担目标。季度不能只描述为“轮次较少的Budget”，也不代表禁止管理调整。年度虽有总额约束，金价重大变化仍可能触发重新估算；管理目标不能直接当作历史真实销售或AI训练标签。（05:21、38:23、01:05:43）

年度／季度／月度大体使用同套表。开关店等假设在季度大滚测和月度小滚测中每月复核；无变化或未收到新信息可沿用上版。月度通常不逐区review、不再拆门店目标，偏向与营销负责人看整体线下珠宝；这是当前流程，非未来系统能力限制。Weekly与What-if尚未完整调研，不改变11/3每周日未来13周的口述要求及邮件33周差异待确认。（27:23、01:40:19）

应继续分别管理Budget多轮、Quarterly Forecast、Monthly Rolling Forecast、Weekly runs及Sensitivity。业务逻辑上，趋势用于判断可达展望，目标表达管理承诺，举措／风险用于解释相对基准的增减，情景用于比较假设；它们不能只因同列“销售额”就混成同一版本。此为衔接本次流程与11/4要求的解释原则，命名、取数时点、审批／发布规则仍由供应商提出、Finance确认，不能通过自动回写强使模型趋势等于管理目标。

最近一次6＋6为具体流程例子：财年4月至次年3月，6＋6／3＋9分别指已发生Actual月数＋Forecast月数。财年Q3为10—12月，9月底前门店目标入系统，约提前1.5个月启动；8月中上旬收输入，Finance约1—2周编RSV／REV，再经地区、集团／CFO审阅，整体财务review还看NGP、费用等。以上不是每年固定SLA；早期编制的Actual截止、后续补实际及冻结规则仍需书面明确。（01:03:37—01:05:43、01:30:39）

业务／门店管理提供计划，Finance复核、量化和汇总。专责门店科BP对接地区并提供开关店／翻新资料；中央Finance编至大区，大区至门店由地区业财拆分。希望业务先对齐后提交，Finance可追问、剔除重复或不合理举措并通知地区BP，不必每次让来源方重填原表；这些现状不等于未来审批流、权限或退回机制已定。区域有相对固定模板，主要整合痛点是门店计划多版本及来源列结构微调，不能概括为“全无标准模板”。（42:19—46:04、56:39、01:00:40）

### 数据、标签与Driver边界

**金价更新为明确月度口径**：Anita说明现在逐渐规范为每月都有预测、覆盖至每个财年末，可提供月度表；替代11/3“到季度”的口述。仍需核币种、单位、版本和来源，以及财年末以外的输入缺口；不代表每次已备齐18个月假设，也不证明与DSC口径已对齐。**约18个月／78周预测能力不因本次输入覆盖而取消或缩短**。（06:32—07:43）

供应商讨论模型可能需3—5年或更长历史，并倾向先评估疫情后资料、清洗成本；尚未定历史起止、实际可用性或交付年限。当前人工编制方法近一年才采用，不等于历史销售只有一年。讨论不能改写既有材料中的十年回测能力目标，也不能声称十年训练数据已齐。（02:11、31:26—34:31）

| 历史记录／标签 | 本次最新结论及边界 |
|---|---|
| 开业、结业 | 系统有日期字段，可先用主数据；不能据此解释所有期间零销售。 |
| 翻新 | Rita当场询问后反馈系统无相关数据，手工台账“应该有”，仍须找到、核字段及年份；先查2022年后是方向，不是已确认完整覆盖。 |
| 特殊事件／临时停业 | 未有完整标签；疫情、封控、商场等情形需要识别，但Finance无法逐店逐日回忆所有原因。 |
| 模型识别异常 | 供应商／ICC先作基础分析、归类及insights，Finance验证修正；推断标签须与有凭据记录区分，零销售不能直接判定为翻新。 |

采用35:01之后的细分澄清，纠正主持人此前“历史标签暂无”的笼统总结。已有记录优先，先分有限业务类别、避免无差别补录；算法方承认细标签不是全部mandatory。疫情样本少参考、排除或降权均为候选方法，未批准统一算法、权重及验收规则；标签价值与补录工作量须一起评估。（14:01—22:09、35:01—36:05）

**Driver表的Y只是业务调查标记**：需区分当前人工有无考虑、未来希望采用、能否提前提供、历史用途、PT调整意向、更新频率和规则。Y不等于数据ready、算法有效／启用、接口完成或PT批准交付；“先填Y”用于收集期望。Sampson要求增加Must-have／Optional列，供应商接受改表，但未完成逐项优先级确认。现行人工未纳入竞品、天气，不代表未来永久排除；vendor预填Traffic／Qty／ASP分组也不是已验证因果模型。（10:47—13:05、23:04—31:26）

同一因素可有不同用途：未来翻新计划用于评估之后停业与复业，历史翻新记录用于解释过去零销售，管理层额外调整则须说明相对哪个基准。三者应逐项标清，不能重复加效果，也不能因为历史台账缺口就假定未来计划不存在。供应商需先说明所需标签及价值，Finance提供可提前获知的业务计划和判断，算法有效性应通过模型验证，不应要求Finance代替算法团队决定所有特征。

### 指标、输出与手工判断

AI侧重点仍为**RSV预测，REV按业务规则衍生**。现有财务套表、CFO review及批发退货讨论出现NGP，不自动新增AI SF的NGP预测／交付范围。指标字典须补定义、计算逻辑、维度、来源／计算方式及日周月频率。会前邮件ASP写Actual Selling Price、示意RSP减折扣金额，须核统计平均售价与成交价口径；RSP行又写RSP−Discount属自引用／疑似复制错误，不能吸收为确认公式。（08:12—10:47）

Rita举例直营举措增量REV＝RSV÷1.13，寄售参考rate；不能推广为全部货类、经营模式、期间的统一公式。总体REV区分零售／批发，涉及批发率、折扣率、积分使用率，产品相关BP按月、货类、店属性提供，每轮滚测更新。须核RSV是否已含折扣／净额，防止重复扣减；完整公式、率来源及适用范围仍待样表验证。（01:13:36、01:19:25—01:20:11）

展示套表含直营／寄售／批发，**加盟是寄售与批发之和，不能重复加总**；另有15个货类、RSV／QTY／ASP、开关店数与月末店数、店龄和同店指标。15类是本次样表口述，正式字典待核；钟表同类套表、电商排除。新店按财年识别；同店base依每月月末同店清单取相应门店去年销售，不能把11/3“完整经历财年”定义简化为滚动12个月。完整同店池、次新／闭店及迁移规则须补齐。（01:15:01—01:18:50）

Rita要求未来产出保留相关分析维度，并非仅交一项总RSV；但RSV、REV、NGP现有表的维度未必完全相同，不能把展示列机械复制成每项指标统一输出。年度与季度用同一套样表可减少准备量，仍需分别说明流程差异。本轮未收取地区产品计划，拟向同事索类似样表，不等于不存在该业务流程。

现行开店表按月给全年计划、实际日期及RSV；BD审批预期可用，未上会可能空白，由Finance参考城市等级、形象、面积等相近店估算，空白不等于零。关店以PBI／系统月均实际销售估影响；翻新表含计划／实际时间、前后形象及预估增长率／金额，审核状态字段的系统来源仍待核。地区举措／风险按本轮6＋6相对上轮3＋9报增减及店属性影响，这个比较基准不等于AI Baseline。（01:06:59—01:12:19）

业务期望AI帮助：以相似城市／商圈／店形象历史评估新店潜力；估计关店后邻店承接的净影响；减少举措金额拆大区、店属性、货类的人工分配；综合近期一两个月趋势、相似金价及结构变化建议货类mix。新店200／300／150万、3／5公里、40%／50%吸收等均为举例，不是参数，也不把11/3约60%经验升格为统一规则。细方法、验证及人工覆盖权待定。拟在拿到样表后用30—45分钟专场讲判断规则，无需先写长篇流程。（48:37—59:48）

### 财务调整、门店变化与跨系统依赖

**Flex、Dummy Store和Channel必须分开**：Flex是无真实地理对应的财务调节sheet，可对齐集团目标与区域合计、抵销最终局部更新以维持某版总额；Sampson明确不完全等于Dummy Store。不能与11/3星巴克周月数量差额案例或未来新店占位编码合并为已定方案。Channel含巡展／展会等四区之外真实业务，须计入总额；不是电商或虚拟轧差池。会中金额为讲解／展示，不能当正式批准预算。（01:24:09—01:27:22）

批发门店净变动需考虑闭店退货等对REV的影响；直营与寄售转换当前未单独考虑，Rita待与Anita讨论、非最高优先，不代表永久排除或已新增算法承诺。Mono已并入四区、总部不再单列旧sheet，但9月／10月生效口述有冲突；独立分析需求须Anita确认，保留tag是Sampson建议，不能当作取消品牌／系列输出。产品跨系列归属变化据Rita了解一般没有，系列内SKU增减则有，仍须主数据负责人核实，不能断言技术上永不发生。（01:20:46—01:35:36）

PT Phase 2拟作driver-based调整，粒度仍设计中；本场谈“相对Baseline的调整在PT”不能覆盖11/4逐项TBD的书面更正。Anita期望Baseline改变时同步建议相关举措增量影响，属于设计诉求，不是自动覆盖已批目标／下游版本获准。希望12月初召开三供应商I/O对齐会只是意向。继续保留P1无外部集成、P2 kickoff不等于上线、错峰时数字化备用路径待设计、月周勾稽及防重复计算；**SF002要求三供应商会议实际举行并对集成达成一致后方可签收AI SF用户需求，本次访谈不满足该前置条件**。（23:04—26:18、38:23—41:24）

### 行动、期限及待完成状态

| 跟进 | 责任／协作 | 时间与状态 |
|---|---|---|
| 补手工表清单、源提供人，给字段有样数且保留公式的套表；金价、集团目标可用脱敏材料 | Rita／Finance协调源部门 | 现成先给；拟分享前6个月Actual、移除后6个月Forecast样本，未证明已交。年度／季度可先给同一套，另补年度timeline。 |
| 填指标与Driver清单；供应商加Must-have／Optional列 | Rita跟进，相关BP补充；Yichen改表 | **11/10周二上午／中午先填已知部分供会上讨论，持续共享更新**。11/9下班前是vendor期望，非Rita承诺交齐。 |
| 提年度／季度／月度动作timeline，补产品计划类似样表 | Rita | 待提供；日历指编制流程节点，不只是财年表。 |
| 明确历史年限、字段／频率；核翻新台账覆盖及审核字段来源，开展异常分类与业务验证 | Yichen算法团队提需求；ICC、Rita／门店BP协作 | 未定完整范围、规则与完成日，不能转为Finance全量手工补标签。 |
| 补折扣政策、活动日历，讲人工判断／分配规则 | Anita／Rita；供应商安排专题 | 折扣未结案；今年日历“应该有”、去年未确认，不能写两年已齐。规则专场待样表后安排。 |
| 确认转营优先级、Mono生效月及独立分析、系列归属与指标规则 | Rita与Anita／相应主数据、业务负责人 | 均待核，不凭转写猜姓名或映射。 |
| 将Rita加入项目Channel并共享资料 | ICC协助 | 会中承接，未见完成回执。 |
| 预发首场周会材料及下午访谈详细问题，先供Sampson等预览 | Yichen／供应商协调人 | 指**11/6**会议；要求提前发，未证明已发或会议已举行。下午约1小时继续月度差异及What-if，来不及顺延下周；周度流程仍待细化。 |
| 三供应商对齐维度、Store ID、财历、粒度、I/O、Driver／调整及Baseline变化依赖 | 项目组协调AI SF／PT／DSC，Finance／ICC参与 | 希望12月初，未落实会议日期／批准方案；集成一致及SF002签收前置仍开放。 |

后续引用应保留“现行做法／业务要求／候选方法／待确认／已完成”状态，不能以暂填Y、口头例子、应有台账、会前清单或希望排会替代需求签收与执行证据。

## AI SF 首次需求调研及Sampson会后更正（2026年11月3—4日）

**当前状态**：11月3日首场财务需求调研已实际举行，Ivy先明确业务框架，Anita介绍年度预算现状；供应商于11月4日08:49发出纪要，Sampson于当日10:59:22（北京时间）回复四项要求／更正。已开会、已发纪要和已提出需求分别记录，不等于蓝图批准、系统能力已实现或需求已签收。此前“11月2日当周业务不能参加”的反馈保留为协调历史，不能再据此断言11月3日未开展；其他场次和整个两个月计划仍须落实。

### 证据范围与最新书面更正

主要依据：邮件《回复_ Sales Forecast User Requirements Discovery Meemting 1----Meeting Minutes .msg》（`libfile_fe7a8020ee288191b7e34a07409b9c40`）及《智能纪要：新录音 4 2026年11月3日.docx》原始转写（`libfile_4c12c95cf6188191947ac612122aa021`）。已核邮件完整正文、发送属性及唯一内嵌图片（意臣标志）；该回复文件未携带中文Word附件，正文提到“Chinese version attached”不能证明本地各版Word哪一份是原邮件附件。会邀为11月3日16:30—18:30、12楼1208；转写记录16:27—18:25是录音时段，其位置文字不作为正式会议地点。录音《audio-file (36).m4a》（`libfile_e1b7acae359481919dd8ae58f64161dd`）留作核查，本轮未逐段回听，不声称已完成音频校对。

**Sampson已发出的四项要求，后续优先沿用**：

1. **纪要归档**：每次MoM上传共享目录，持续追踪；路径／操作可向黎新洪确认。发出这项要求不代表供应商已上传。
2. **会前预读**：下次会议前通过邮件或共享目录提供详细问卷，使FP&A有时间审阅准备；不能只有议题标题、临场才提出细问题。
3. **纠正AI职责边界**：供应商纪要Point 5将AI表述为仅以历史数据生成Trendline、所有新举措由Planning Tool处理，过于绝对。Ivy在会上明确历史与假设共同输入AI SF，既有SOW框架为Forecast＝Baseline＋Drivers并含归因及仿真。正确记录为：**哪些假设是AI SF drivers、哪些是Planning Tool adjustments、哪些仅为historical tags，须逐项确认（TBD）**。Anita会中对职责的理解是真实讨论内容，但经本邮件更正后不得继续作为已定系统分工；也不反向断言所有假设都必须由AI计算。
4. **纠正版本命名**：要求供应商分别提出Budget（含多轮运行）、Quarterly Forecast、Monthly Rolling Forecast、Weekly runs及Sensitivity的命名规范，交CTF Finance确认；不是笼统Budget／Forecast／Actual几类已足够，也不是命名方案已获批准。

### 五类场景与调研方法

Ivy在30:47最后复述、Anita在30:44回应的场景为以下五类。早段口头说“四个”不能覆盖随后明确枚举的五类。

| 场景 | 本次明确的业务用途／要求 | 仍须细化的边界 |
|---|---|---|
| Annual Budget | 以完整年度预算端到端流程为基准，支持多轮假设、Trendline比较、调整和审批；预算期前即需开始预测，为次年4月起的财年提供覆盖。 | 会中按当财年剩余约4个月＋下一财年12个月说明约16个月／超过16个月的需要；起算月、Actual cut-off及包含首月方式待定义，不能将例子机械换算，也不把项目约18个月／78周能力改成固定16个月。多轮可能很频繁，须预留运行、复核及修改时间。 |
| Quarterly Forecast | 以Budget流程增减步骤，通常少一些假设和反复；重点支持下一季度门店目标。Anita说明Q1通常沿用预算拆目标，其后进入3＋9等滚测。 | 财政周期、目标下达、运行频率及各轮Actual／Forecast组成需形成书面规则，不能把三个Quarterly Forecast与Monthly Rolling合成一种版本。 |
| Monthly Rolling Forecast | 每月运行新的Trendline，观察滚动趋势；会中讨论可能先actualize一个月再重跑，并较季度流程减少输入与调整。 | 具体预测跨度、调整／审批／发布步骤及输入清单尚未确认。 |
| Weekly 13-week Outlook | Ivy最终复述要求**每周日运行未来13周**，供FP&A观察、比较；需要城市／城市等级、货类、ASP、Quantity及SSSG等视图。 | 具体时点、数据截止、是否输入新假设或调整，须与Anita团队再讨论。不能把“可能不需要调整／可能不经过月度PT”写成已排除调整。原始转写多次提13周，未找到33周；供应商邮件另写“Finance proposal for a 33-week forecast”，需确认是后续提议还是误记，不能认定新增／替代周期已确认。 |
| What-if／Sensitivity | 比较金价等假设变化对Trendline、货类结构、ASP及QTY的影响，供管理层评估。 | 本次定义为情景分析，不自动成为正式Forecast、Outlook或门店目标；示例金价值及单位非已确认输入，方案数量、基线、发布和权限待定。 |

**调研重点是未来可运行的To-Be**：了解As-Is以确认业务逻辑和痛点，但不应大量时间重复手工步骤；以Budget为最长流程，再逐场景说明增减。每个流程须覆盖输入、责任人、何时更新／运行、在哪里看结果、怎么调整、谁审阅、版本与下游输出。Ivy希望每周／每主题第一场参加高层框架讨论，细节由Anita团队继续，周五核对理解、下周查看产出是会中拟议节奏，不代表全部邀请已建立。Ivy表示英文邮件更便于她快速阅读／答复；Sampson要求中英文纪要，可英文正文＋中文附件，明确Ivy的要求、Next steps、Pending及Dependencies，并逐步建立有优先级的需求清单。

### 三系统闭环、Power BI及错峰上线

Ivy的目标流程为：历史及适用假设输入AI SF → 生成多版Trendline → 在Power BI按多维度分析 → Finance选择用于规划的版本 → Planning Tool进行适用调整 → 调整结果／可用驱动回到AI SF分配 → 门店月／周结果复核并可下载供区域确认 → 确认后自动发布目标至Power BI，并与Actual比较；DSC所需目标、Quantity等由三方明确。该链路是业务需求框架，不能用流程箭头证明任何接口已经开发或上线。

- **数字化备用流程是明确要求**（17:36—19:30）：若AI SF先于PT Phase 2上线、尚无driver base，甚至相关系统不可用，也不能简单要求财务在错期期间常规手工Excel上传adjustments。Ivy提出可研究从PT取得最终topline／与现版的差额，回AI SF并补充可用分配假设。这只是待设计路径；数据来源、备用入口、可取得信息及责任未定，不能声称单一方案已解决停机情况。她的表述强于供应商邮件“长期依赖Excel不理想”，后续不能弱化为短期手工已被接受。
- 若PT具备driver base，讨论可用Discount、ASP、Quantity等驱动说明调整，再分配至门店；如果只有总额，需另定分配依据。**总额回传与驱动回传是两种条件下的设计，不能混作已确认能力**。既有SOW模板过渡与新数字化要求需核对范围／实现及变更，会议要求不自动改签合同，也不改变PT Phase 1无外部集成、Phase 2启动不等于上线的边界。
- 月转周拆分必须保持同一口径下的门店周汇总与月目标勾稽，不能出现无法解释的差额。Ivy21:40提到以往星巴克使用Dummy Store平衡周间Quantity差异，请Sampson介绍经验；这是**历史案例／候选设计**，不是CTF已经选定的方案。若后续采用，仍须定义如何展示、汇总和隔离，防止被误认真实门店及重复计入。
- Power BI需支持多维筛选、版本比较、细节查看及下载；调整后区域确认、目标自动发布以及与Actual比较均为待落地要求。下载供区域审阅与拒绝手工Excel回传调整并不冲突，不得将后者扩写为禁止任何Excel使用。
- 三供应商须共同对齐数据维度、时间／财周口径、颗粒度、门店主数据及同一Store ID，评估粗细粒度的利弊。AI SF与DSC可能共用o9租户／主数据是ICC会中预期，不是已核实架构事实。Vivian的**SF002仍有效：三供应商会议实际举行且集成事项达成一致后，才能签收AI SF用户需求**；本场财务调研不是该三方集成会议。

### 假设、历史标签和指标的业务逻辑

Ivy要求一份完整Assumption清单，并按五场景说明需要／不需要、必选／可选、原因及影响指标；还需明确谁提供、谁输入、谁审核、更新频率及下游使用者。Pricing、Promotion、Collection、开关店等可能由不同岗位提供，不能假定由一个Finance用户全部维护；Ivy同时提出应能让相关人员同时输入，具体并发、权限及冲突处理尚待设计。

- 未来假设和历史标签是不同用途：如翻新，须识别停业期间、翻新类型、复业后影响，避免将停业零销售学成正常需求走低。大翻新8周、小翻新2周及15%等提升仅是Ivy举例，不是CTF统一参数。历史翻新标签是否存在，Anita尚不确定，须向门店管理／ICC核实并评估补录；**不能由一段零销售或停业直接认定翻新**。
- 天气／台风、竞店及商场事件需判断是未来输入、历史事件标记还是由模型学习，不能默认所有因素都能预测、数据均在数据湖或一律需要手工输入。标签缺口有可能影响调研后的数据准备时间。
- 活动销售总额不等于净新增销售。Anita以活动场次、历史同期、货类结构及日销替代说明，现行预算由Finance整理数据并作判断，再与区域沟通；不能把各部门提交RSV直接相加，也不能把所有判断描述为已有自动公式。避免Baseline、AI drivers与PT调整重复计算，是对此讨论及更正邮件的分析原则，不是已批准算法。
- 不只关注RSV：当前人工预算可基于RSV和趋势平均ASP倒算Quantity，数量主要交集团合并，未证明已作为现行DSC自动输入。Finance同样关心ASP及QTY，它们用于解释销售变化；DSC尤其关注数量。人员激励、High Jewellery等为Ivy举例说明可能的使用场景，不自动新增为本期交付承诺。各指标与用户／决策用途、系统及颗粒度应建立对应关系。
- **Actual不等于已证明的无约束需求**：01:14—01:16供应商尝试作此推论，Anita明确纠正为现有数据无法读出缺货造成多少影响；不能记录成全部需求已满足或缺货影响为零。珠宝的调货、稀疏款式及购买延后使简单类比快消不可靠；是否调整Actual需另有证据。

### Anita介绍的预算现状与门店／产品口径

**年度流程现状**：集团约10—11月给China market从topline至bottomline目标，重视YoY；约12月收集跨部门行动及关键假设，Finance约花两周转成预算数字，与区域／BU反复讨论，再提交CFO／集团及CEO层面review，约1月首轮、3月底按适用已确认预算拆下一财年Q1门店目标，财年4月起。日期为会中描述，不能写成每年固定SLA或本轮审批已经完成。该top-down编制方法约从上年开始，不能据此断言更早历史销售数据不可用；管理编制方式变化与门店历史流水需分开。

**当前信息来源**：集团提供金价假设，口述到季度；这与DSC此前Rita按月上传、同月各周相同的做法是不同流程描述，来源和季度到月／周的展开尚需核对，不自行认定已对齐。开关店及翻新由门店管理科统筹区域资料及审批信息，以该科汇总为准；区域营业及各中台／业务部门提供“人、货、场”举措，按月收集。开店时间、店型、获批RSV、翻新起止与临时营业点等影响不同；重大Collection需区分日常上新和真正新增。子品牌目标已包含在区域／Total，当前可另以手工Appendix展示，不能重复加总。会中集团分别给钟表／电商目标，随后讨论营销中台拆分至东南西北的是线下珠宝；供应商邮件将区域拆分写到钟表，不能据此确定钟表分配流程。当前表格收集及人工判断是现状，不是未来仅复制原Excel流程的结论。

| 口径 | 会议说明与复用边界 |
|---|---|
| 范围与经营属性 | 本项目继续以大陆线下珠宝及钟表为范围，电商排除；Anita说钟表全直营、预算流程类似，但品牌经营角色不同。电商95%自营及多处门店数量口述不作为本项目正式规模／验收分母，也不改变已核SOW覆盖。 |
| 新店／次新店／同店 | 新店按相应财年识别；次新店为上财年新店，需区分annualization（由首年不足12个月变为完整年度）与ramp-up（经营成熟带来的单位期间提升）。同店口述为上一个财年之前开业、至少完整经历一个财年，不能简单替换为“开满12个月”。上年5月开店、今年7月仍不算同店是会中例子；SSSG同店池、计算时点及翻新／经营属性转换等须书面定义。 |
| 店形象 | Anita说明Store Concept关乎商圈、客群及配置等战略定位，不只是挑差店翻新；会中未来3—5年及店均销售额为业务背景／举例，不是AI SF交付期限或默认预测参数。 |
| 关店影响 | Anita说以往分析约60%生意可被周边门店吸收，未给样本、期间、区域、时间滞后等依据；只是待验证经验，不能作为全国固定转移率，也不能把关店影响记为零。 |
| 系列输出与算法层级 | 01:25—01:28供应商明确答复所有具有Collection标签的产品可输出系列结果，并非仅Top 10／20重点系列；不是预测到SKU。先按Category建模再分配、底层预测再汇总或层级方法仍需回测选择。**输出到系列不等于必须逐系列独立训练模型**；稀疏销售大量为零可能令表面准确率好看，需检查非零销售表现。 |
| RSV与REV | 会中明确预测RSV，REV按业务规则衍生；店端零售销售与CTF确认Revenue不同，批发加盟REV反映批发端收入，货类批发率及经营模式会影响换算。直营折扣、积分、税等为会中解释；需核RSV本身是否已含折扣／净额，不能未经数据字典确认直接写乘法或再次扣减。寄售等具体规则仍待确认。 |

### 数据准备与下一步，状态均保留为待完成

| 跟进 | 责任／协作依据 | 应取得的材料或确认 |
|---|---|---|
| 纪要、预读与需求清单 | Yichen整理；黎新洪提供共享目录指引，Finance审阅 | 中英文MoM、下次会前详细问卷、需求及优先级／Pending／Dependency／Next steps；邮件已提出要求，尚无归档及修订回执。 |
| 样表与业务定义 | Anita／Rita团队分批提供，Yichen先消化再提问 | 现有Budget／滚测表样、字段、月度举措、门店生命周期及RSV→REV等定义；材料可先提供已有部分，无须全部齐备才开始。 |
| 假设分类与版本规范 | Yichen提案，CTF Finance确认；ICC／PT团队参与系统边界 | 每条假设在AI driver／PT adjustment／history tag中的处理及重叠防控；五类版本命名含Budget多轮。均未确认最终方案。 |
| 数据源及样本 | ICC／数据团队，供应商提供需求 | ICC说明销售、月／周库存及会员／客流等可能来自数据湖，近期样本需单独抽取；账号开通中。先看现有样本，再由Yichen明确字段、粒度、历史跨度及频率，才便于数据开发。不能写成账号已开、自动接口已通或所有业务假设已在湖中。 |
| 历史标签 | Finance向门店管理／ICC核实，Yichen说明用途 | 开关店、翻新等字段及覆盖期，缺口、补录工作量及责任；未确认的个人姓名不由转写猜测补全。 |
| 三系统及备用路径 | 项目组协调PT、AI SF、DSC供应商与Finance／ICC | Store ID、财历、字段粒度、I/O、驱动／总额回传、数字化备用方案、月周勾稽和目标发布；会议日期及方案批准待定，SF002未关闭。 |
| 后续专题 | Yichen与Finance继续 | 会后邮件列下一主题Quarterly Forecast；原转写“明天”不作为下一场已举行或邀请确认的证据。 |

### 学习资料去重与今后引用边界

本轮同时交叉核对《AI SF 用户需求调研会1会议纪要_20261103.docx》（`libfile_fc5512c0b5a88191a25d8de27db5b812`）及(1)版（`libfile_b581a42a59bc81919f1345143184e5f1`），两份正文相同；《学习笔记_1103调研会业务逻辑与Ivy需求解读.docx》（`libfile_5a2dcdf0e55c8191966f78af5896c3ac`）及(1)版（`libfile_6b82532bfe548191bd42e3a3fdb974c4`）文件字节相同，已查看其中流程图；另核《AI_Sales_Forecasting_用户需求调研会议纪要_20261103.docx》（`libfile_0f38b168866c8191bb45f76e0b7edfdb`）与《AI_SF_需求调研纪要与业务解读_20261103.docx》（`libfile_656a9a04439c8191bc2f6b4dbf3d76e3`）。这些纪要／解读不是独立多次批准，流程图不能把候选Dummy Store、同租户等推论变为已定设计。历史因素、未来驱动、人工调整、预测输出、管理目标、分析情景须分开记，再通过版本和数据口径连接。

本次只增量更新共享记忆及AI SF当前快照，保留其他项目和历史来源；未修改原附件、需求Excel、日历、Linear、GitHub或自动任务。最新更正已发出不代表供应商已接受、修订或获得需求签收。

## Planning Tool管理层状态会：上线共识与下一步 2026年11月3日

**来源及状态**：Sampson于2026年11月4日10:15:36（北京时间／香港时间）发送《回复_ Planning Tool - Status update and discussion on go-live criteria.msg》（`libfile_2dce9dbe1c3c81919b7275d36713048f`），正文回顾前一日11月3日会议，无附件。原会邀为11月3日12:30—13:00；10月28日19:44是Fion发送／改期会邀的时间。会后正文支持会议已举行及下述会议共识，不能只停留在10月29日v3 PPT“拟议”状态；也不能将共识、发出纪要或收件人名单当作上线条件已满足、正式签核已获得或所有人实际出席的证明。

### 已达成共识的目标、条件与签核路径

- **目标上线日仍为2026年12月21日**，支持FP&A从2027年1月4日所在周开始使用系统提交FY28 Budget。这里是整体业务使用窗口，未逐项重排v3的1月5—8日Topline、1月19—22日其他财务提交，也没有取消既有Karen评审安排。
- **以邮件签核，无须另开签核会议**：Vivian与Ivy确认上线条件满足后，由Karen签核；Patrick也同意以邮件签核。Vivian须在12月21日或之前汇总五项准备结果，邮件向Karen及Patrick请求签核，并通知大家能否按计划上线。不能将Vivian／Ivy的就绪确认替代Karen／Patrick签核，也不能写成两位已批准上线。

| 已同意的上线条件 | 最新明确要求及执行边界 |
| --- | --- |
| UAT完成 | 每个测试场景须定义通过标准；未解决Critical＝0、High＝0，**每模块未解决Low≤3**。本次已是会议共识，取代“仅拟议”作为当前状态；测试结果和关闭证据仍待取得。 |
| 主数据完整 | Master data complete。邮件没有逐项确认任何清单、映射或导入已完成；此前COA／Department／Cost Center等核验仍须落实。 |
| 历史数据已载入 | **FY26 Actuals及FY27 9+3 preliminary forecast**；后者仍为初步预测，不是全年Actual或已最终批准的Forecast。 |
| 最终用户培训完成 | **上线前完成培训**，不只是确认材料、培训人或日期。12月30日复训不能替代12月21日前的首次就绪要求。 |
| 用户账号准备好 | **全部20个license完成分配，权限校验及SSO测试完成**。20是本邮件明确的license数；尚无实际分配、授权校验或SSO通过结果。 |

UAT另须覆盖五类场景：①访问控制及授权；②数据／公式准确性；③上传、下载、合并速度；④版本控制与治理；⑤FX计算。速度测试已被明确纳入，但邮件未给秒数、数据规模或并发阈值，须在场景预期结果／通过标准中定义，不自行添加硬指标。

原v8.1验收工作簿仍保留0／0／2的历史公式，尚未据本次请求修改；v3的九主题与旧工作簿六模块映射、计数及例外处理仍须对齐。本次共识不批准用Temporarily closed绕过未解决Critical／High，也不代表UAT或任何模块已通过。

### 变更治理与Phase 2设计前提

1. **建立业务变更流程**：新品类、Scorecard增删行等不能全部预见。会议认为新品／行可较快新增，但COA或Legal Entity属于结构性变化，**可能**需要Novus CR；不能扩大为所有新增均免费、均无影响，或所有结构变化必然收费。Phase 2需求曾在Phase 1基础设计时向Novus分享，是已有输入，不证明全部设计已覆盖或后续无CR。
2. **先对齐未来预算方式，再开始Phase 2设计**：与跨职能管理层明确预算流程如何重设、哪些drivers输入工具、由Finance主导还是部分领域与其他职能共同输入，以及人与AI工具（AI Sales Forecast、DSC／o9）的分工。未来预算方式可能影响Planning Tool设计；这是设计前置依赖，不是具体驱动模型、责任矩阵、范围或预算已批准。本项与既有流程重塑／driver-based方向衔接，不将同一方向重复登记成新功能，也不混入Phase 1缺陷。

### 下一步与责任

| 事项 | 行动、责任及日期 |
| --- | --- |
| 全模块Demo签收 | Vivian、Novus完成本周全部模块Demo签收；“本周”对应11月2日所在工作周，邮件未给精确截止时刻。较v3暂定11月3日的单日目标更宽，不能继续把11月3日当成已完成签收日。 |
| UAT准备 | Novus、Vivian定义场景、预期结果及每场景通过标准（含权限）；**11月18日现场UAT前**与Ivy及FP&A测试人确认。11月2日另要求Sampson于11月6日结束前汇总反馈，属于更早的准备节点，未被本邮件取消；初稿是否已交、评审是否完成仍待回执。 |
| 三供应商集成会 | Vivian协调AI SF、DSC／o9及Planning Tool，在AI SF用户需求签收前对齐接口及输入／输出。暂定**11月下旬至12月上旬**；继续遵守此前“会议已举行且集成已对齐”后方可签收的要求，不以拟定窗口代替完成。 |
| 上线邮件签核 | Vivian于12月21日或之前汇总五项就绪结果，向Karen及Patrick请求邮件签核，并公布是否如期上线。 |
| IFRS18 FY28 Budget P&L | CTF于12月初提供IFRS18格式pro-forma P&L后，Novus确认费用；Vivian跟进。原v3的最多10人日／HKD40K仍为初步估算，未转成正式确定报价；与三供应商设计会另一笔HKD40K分别保留。 |

原邮件Next Steps的Ref.4重复出现，分别指上线签核与IFRS18，按事项名称识别，不把重复编号当成同一任务或臆造遗漏事项。邮件未重设12月3日UAT目标签核、12月7—18日部署、18日培训及30日复训；它们继续是既有计划，实际完成另核。

**复用逻辑**：先以逐场景通过标准和业务复测形成UAT证据，再同时确认数据、培训、账号／SSO准备，由Vivian／Ivy确认就绪后进入Karen／Patrick邮件签核。标准已同意、标准已满足、签核已发出与上线已发生是不同状态。

## Planning Tool报表会后邮件：Excel输出及BS／CF结构 2026年11月2日

**来源**：《回复_ _placeholder_ CTF Planning Tool - demo of reporting - BS Cashflow and CFO Scorecard.msg》（`libfile_07cca141ab548191a2fe1ce5ec8f51fb`），Sampson于2026年11月2日14:31:37（北京时间／香港时间）发出，无附件；正文回顾当日会议，原会邀为11:00—11:30。标题保留placeholder不否定会后正文的会议记录；发送纪要不等于收件人批准、功能实现或模板签收。

### 三项正式内容及分工

| 事项 | 要求与下一步 |
| --- | --- |
| CFO Scorecard及P&L的Excel报表方案 | 两类报告均须用系统导出数据形成供Karen审阅的Excel，明确下载、映射、填报及日常更新流程。**Sampson**与Dennis、Frank、Yetta对齐方案及分步时间计划；**Dennis**完善导出结构；**Frank**建立Scorecard映射和报表，并向**Yetta**演示流程。**Dennis、Yetta**评估P&L两种方案：链接OfficeConnect报表，或导出数据后映射；明确人工展开、刷新及更新步骤，最终方案待确认。不把OfficeConnect路线或全自动刷新写成已选定。 |
| 月度BS／CF导出与模板审阅 | 支持月度导出并适配现有Excel报表。**BS是月末余额，全年列不得将各月余额相加**；邮件未另行定义全年列具体取值公式。CF行名对齐Finance最新确认模板，重点B、E、F项。**Dennis**提供月度BS／CF样例供**Jay**检查如何纳入现有报表，预留12月调整时间；Dennis更新CF名称后，**Sampson**先复核再推进CF模板签收。预留12月调整不等于延期取消11月输出可用性确认。 |
| CF期初余额拆分及Currency realignment | 在“Opening cash and cash equivalents”下单列“Closing balance from previous month”和“Currency realignment”，两项相加形成当月期初现金，支持展开查看。若Actual与Forecast使用不同汇率，在**首个Forecast月录入正或负调整**衔接差异。**Dennis**配置两条明细及汇总；**Vivian**审阅呈现；其余现有结构保持不变。尚无配置或测试完成证据。 |

### 与既有记录衔接及待确认点

- **两场11月2日会议分别保留**：本报表会明确Frank的Scorecard责任；随后11:30—12:30 UAT会议的最终五项要点已删除独立报表分工项，不将Frank重新塞入UAT最终稿，也不因UAT删项而删除本报表会的正式责任。
- **CF最新口径优先但不扩大**：10月21日记载Currency realignment由系统计算，10月23日K列未明确保留承接位置；11月2日已新增期初两明细的展示／汇总及首个Forecast月正负调整要求。不能再无条件引用旧“Currency realignment由系统计算”表述，也不能反向概括成所有月份、所有FX转换全部改为手工。差额如何计算、录入位置和权限、后续月份及期末折算怎样衔接，属基于新旧材料识别的实现核对点，邮件尚未给完整方案。
- **模板基线与签收**：10月23日K列仍是已提交的结构证据，11月2日名称及期初明细为后续要求；原K列F2.8删除指示、编码／顺序及参考表公式问题未因此自动关闭。需以Dennis配置后的模板、导出样例及业务复核回执证明完成。最新要求不重写整套CF结构。
- **输出可用性与日期**：本会强调Excel实际工作流程和12月调整余量；11月2日UAT邮件另要求11月、签收前验证管理层输出可用性。应把样例提供、业务确认、调整及复测列清时间计划；本次并未批准延期至12月才开始业务确认，也未改变12月3日UAT目标签核。

**底层逻辑（学习解读）**：报表能够导出并不等于能直接用于Karen评审，必须验证系统最终版本到Excel的映射、刷新和人工步骤。BS为时点存量，不能按CF期间流量方式求全年合计；CF拆开上月期末与汇率衔接项，有助说明Actual／Forecast切换时的期初差异。这些解释不新增业务决定。

本轮新增两封独立会后邮件，并核对同源UAT邮件副本；仅增量维护本共享工作记忆，未据此宣称已修改验收工作簿、需求清单、日历、自动任务或外部项目系统。

## Planning Tool UAT 会后邮件与 Phase 2 Sandbox 需求 2026年11月2日

**正式会后要点已发出**：来源《回复_ FP&A Planning Tool - UAT topics & scenarios.msg》（`libfile_8d59be5d26988191b24742e5c7876c42`），Sampson于2026年11月2日15:25:30（北京时间／香港时间）发给Vivian、Ivy、Dennis等相关人员。纪要直接在邮件正文中，无附件；邮件表示供参考，不能将发出记录升级为收件人认可、UAT通过或正式签收。下方9月15日10:02是Vivian原会议邀请的发送时间；会议为11月2日11:30—12:30、Microsoft Teams。

2026年11月4日收到《回复_ FP&A Planning Tool - UAT topics & scenarios(1).msg》（`libfile_5c2ccc7adad88191ba1a6b25a9676902`），发送时间、会议日期、正文五项及分工均与上述邮件一致，按同源副本吸收，不新增需求、行动或另一场会议。

本邮件沿用用户精简后的五项，保留原编号1、3、4、5、6。用户修订中文《Planning_Tool_UAT_MoM_CN_20261102 (1).docx》（`libfile_63ea8d579f448191a5f1d8b58b18fe74`）及对应英文《Planning_Tool_UAT_MoM_EN_20261102.docx》（`libfile_297921b6603c8191b276b06fa44baecb`）为本次整理基线；后续编辑不能从早稿恢复已删的独立第2项、Frank分工或其他删除内容。完整原会转写和学习说明只作背景，不冒充最终邮件的新增承诺。

### 正式邮件中的要求和责任

| 原编号 | 要求与行动 | PIC及期限／边界 |
| --- | --- | --- |
| 1 | 各团队应从审核／调整后的系统最终版本，快速形成给Karen审阅的Excel／Scorecard；覆盖Inventory、OTB、Cash Flow、Collections及各市场P&L。Dennis先提供现有导出样例，各团队比较当前评审文件并识别差距，明确报表下载／数据导出方法与支持安排；可结合UAT或另设短会。 | Dennis；Vivian统筹。样例在UAT前提供，用户确认须在11月、UAT签收前完成；具体场次未落实。邮件正文“requires user confirmation”缺主语，结合本会原记录仍属Ivy要求，不能据此视为取消。 |
| 3 | CAPEX按付款批次调整月份、比例或金额，并核对付款合计与项目总额；例如3月付款移至2月。同一项目金额可改为零，负数应拒绝保存及上传。将预期写入脚本，并测试审计轨迹、市场锁定。 | Dennis。付款批次调整不是开放12个月任意逐格重分摊；尚不表示已完成正式UAT。 |
| 4 | 核对Inventory总额、100K分类及剩余分类的平衡；子项超过总额导致负差额时高亮。Signature Collection同样覆盖负差额。Dennis确认可实现的提示格式，优先考虑黄色背景并在UAT验证。 | Dennis。当前拟采用报表提示，不支持同类输入拦截；高亮触发为计算出的差额为负，不是所有低于100K的库存。 |
| 5 | Ivy期望保留Forecast基线、单独录入调整额，计算Outlook（100＋3＝103）；仅需RSV、REV、NGP等主要P&L行，无需按货类细分。内置Scenario不能直接满足，需评估调整层及结构改动。 | Dennis、Ivy。低优先级，非Phase 1上线前提，可上线后或Phase 2再评估；未批准开发或确定交付日期。 |
| 6 | Dennis预计11月3—4日提供初稿；Sampson先审阅，再组织Ivy、Vivian、Elsie及业务同事按模块评审，11月6日结束前回传Dennis。P&L／Topline邀请Aaron、Yetta，Cash Flow邀请Arthur，Inventory邀请Zoe、Vicky等，按时段参与。Vivian下次catch-up更新逐周任务、责任人及下载验证安排。 | Dennis提交日为预计；Sampson周五反馈为明确要求。不能把计划会议或脚本编写记成已完成。 |

**排期复用**：11月完成输出可用性验证与“签收前必须满足”是本会业务要求；既有v3材料的12月3日目标签核仍须由Vivian对齐，不直接把正式签收日改成11月。此次邮件未重新批准或取消整体上线日期，也未改动现有验收缺陷分级门槛。

### P2-013 Sandbox 基线加调整额形成 Outlook

Sampson随后提供该需求截图《image(20261102-073725).png》（`libfile_0539619dec38819194f2893e8c1e3cca`），并以《image(20261102-073746).png》（`libfile_3254ded87858819185e5911e8cf17ae0`）指定“Planning Tool Phase 2 user requirements collection lists”，明确要求将此需求纳入并今后自动识别、梳理。

- 需求登记为 **P2-013**，Raised date为2026年11月2日；低／Low，待评估／For assessment，Target date留空。CN／EN使用同一编号，Sources & Updates记录邮件第5项、用户截图及明确归属指示。固定主表为《Planning_Tool_Phase_2_User_Requirements.xlsx》，`libfile_c27ac73f4a688191b67b11725f1c9cd5`。
- 需求目标为 **Outlook＝所选Forecast基线＋独立调整额**，原Forecast不被覆盖；范围限主要P&L行RSV／REV／NGP等，可不拆货类。用户明确指定纳入Phase 2需求清单，但仍属候选／待评估，不等于已纳入批准范围、已承诺开发或已完成。
- 与既有P2-002区分：P2-002关注driver-based关键假设变化后的全链重算及多情景比较；P2-013关注保留Forecast并增加独立高层调整输入。二者业务结果不同，不能因为都提到Scenario／Sandbox就合并，也不能重复新增同一调整需求。
- 方法论：先确认基线版本、调整输入与最终Outlook三个对象，再评估调整层、结构变动及实施阶段。内置Scenario不能直接满足该方式，不应扩大为系统完全没有Sandbox；Phase 1非上线必交的边界继续保留。

### 后续自动识别规则

依据Sampson本次明确指示，后续处理相关会议、邮件、截图及项目资料时，应主动识别并梳理Phase 2需求，不等待用户逐条提醒。现有每日任务《更新 Planning Tool Phase 2 需求清单》（`6ae06a4f11848191bc05cb7dcea3bcc2`）已补充同样的执行规则，保留原每日18:00、Asia/Shanghai安排，不新建重复任务。

- 明确属于Phase 2、用户明确指定归入Phase 2清单，或原材料明确提出可在Phase 2重新评估的具体业务需求，进入主表；候选项保留待评估／待澄清状态。
- 单纯“未来”“增强”“上线后”或“Phase 1范围外”，若没有Phase 2关联或用户指定，只在Sources & Updates／结果中记录候选依据及待确认点，不自动扩大主表范围。Phase 1缺陷、UAT及当前模板整改仍不属于Phase 2需求。
- 保留低优先级、非Phase 1上线前提、上线后或Phase 2再评估等限定；按业务目标去重，固定编号，保持CN／EN一致及原格式。登记不等于预算批准、技术承诺或交付完成。

本轮维护共享工作记忆、既有Phase 2需求主表及其现有每日任务的识别规则；未发送邮件、修改其他追踪表、日历或外部项目系统。

## Vivian补充：共享报表权限UAT场景（2026年10月30日收录）

来源：Sampson提供的Vivian聊天截图（1000113003.jpg）；截图未显示消息日期，10月30日为本轮收录日期。Sampson要求先记下，稍后整理UAT scenarios时纳入。属于Planning Tool共享报表／文件夹权限测试，不能仅因后续补充而归入Phase 2；也不应仅限于CAPEX模块。

| Scenario topic | 测试内容与预期结果 | 确认状态 |
| --- | --- | --- |
| 共享报表复制／移动权限（Shared report copy / move permissions） | 测试用户能否将Shared Folder内报表复制或移动到Personal Folder。Vivian明确要求：允许复制，但不能把共享原报表移走；操作后原报表仍须保留在Shared Folder，避免共享报表突然消失。 | 预期结果已明确；尚未测试。 |
| 共享报表格式修改权限（Shared report format editing permissions） | 测试用户能否直接修改共享报表格式。Vivian要求验证该能力，但截图未明确哪些用户可修改、哪些用户不可修改；需确认预期权限后再判定通过／不通过，不能擅自记录为一律禁止修改。 | 测试主题已明确；预期权限待确认，尚未测试。 |

后续整理UAT scenario topics时纳入以上两项；本轮仅记录要求，不代表已补入任何现有scenario Excel、已生成测试脚本或已完成UAT。截图上方AI SF英文会议纪要对话不属于本次UAT补充，不混入以上场景。

## Planning Tool状态与上线标准 v3材料 2026年10月29日收录

来源：《Planning Tool_Status Update & Go-Live Criteria_261028_v3.pptx》，22页，`libfile_f95b08409f048191ad1222109230e94c`。已核正文、备注及报表／分级图片，原PPT未修改。文件名含261028，**封面日期为2026年11月3日**；本轮于10月29日提前收录，不能写成11月3日汇报会已经举行或管理层已经批准。材料明确使用Proposed、To obtain alignment及Tentative，须区分已报告进展、计划和待批准事项。**后续状态**：11月4日会后邮件已证明11月3日会议举行，并记载五项就绪条件及邮件签核路径达成共识，见前文11月3日专节；本节保留PPT提前收录时的历史状态，不能继续据其“拟议”否定后续共识，也不能据共识认定已达标／已签核。

### Phase 1交付价值与当前完成状态（P4、P6—10）

- **FY28预算提交定位**：集中平台、版本留痕、统一BU收集／FP&A上传模板、市场与BU财务合并、跨模板校验、CFO Scorecard、差异下钻和Sandbox敏感性分析。历史数在FY28预算提交前预载是准备要求，不等于已上传；Phase 2才继续增强driver-based planning、预算流程重塑及非财务用户参与，并建设与AI SF、DSC、Lucanet、Power BI等的集成。
- **材料报告的历史里程碑**：6月14日签Novus SI合同，6月16—17日Kick-off，7月29日签Workday Adaptive订阅，8月6日需求签收、8月17日设计签收；9月进行输入模板演示，10月继续报表优化／签收评审。上述日期来自本材料，本轮未逐项查验签署正本。P6仍写模块签收进行中，全部demo签收暂以**11月3日**为目标，不能把标题“completed on schedule”扩展为全部交付或签核完成。
- **截图可确认的展示结构**：Store Counts／Topline／SG&A标签及格式，P&L当前／比较版本及PY Actual视图、Revenue按市场层级下钻，Direct CF的经营流入／流出、投资流入／流出及融资五段，A&P项目明细下钻，以及CFO Scorecard。截图多为FY2024等示例，不能作为当前FY28实数、全量计算或UAT通过的证据；P10“消除公式／链接错误”属于价值表述，不是保证系统绝无错误。CF已展示新结构，也不证明10月23日K列重导入、Currency realignment和全部映射核验均完成。

### 五项拟议上线准备与UAT分级（P14、P22）

| 准备项 | 材料明确的覆盖及拟议证据 |
|---|---|
| UAT完成 | 模块负责人确认所有场景已测试；依P22，未解决Critical＝0、High＝0，每主题／模块Low≤3；未结问题有约定处理。 |
| 主数据完整 | COA（A&P／Professional Fee）、Department、Cost Center、费用相关筛选维度等已上传、核对并可供生产使用；清单收到不等于满足该条件。 |
| 历史数据 | **FY26 Actual及FY27 9+3 preliminary forecast**准确上传且可供生产使用。不能将后者改成FY27全年Actual或正式最终预测。 |
| 培训准备 | 材料、培训人、用户名单及日期确认；覆盖栏要求在计划12月21日上线前完成，证据栏另要求相关用户开始业务提交前完成培训。须与12月18日培训、30日复训对应，不能用复训日期代替首次培训就绪。 |
| 用户账号 | 生产账号及访问角色确认；**上线前完成SSO测试，即使UAT使用临时非SSO账号**。计划12月4日设置SSO不等于测试已通过。 |

**门槛与工作簿差异**：P22正文及内嵌表均为0／0／3，与10月29日CAPEX要求页一致；旧v8.1 Excel原文及公式仍是0／0／2，尚未据本次请求修改。P14只写“no critical”与“low/non-critical≤3”，没有完整写High清零；复用时以P22明确说明补全，不能把non-critical解释成可保留High。就本PPT而言仍为拟议标准，未附批准或实际测试结果；11月4日会后邮件已将五项条件及0／0／3门槛记为会议共识，实际测试结果和上线签核仍须另取证。

P14／P22共列**九个主题**：Foundations、Store Count、Topline、Expenses、CAPEX、Inventory & OTB、Balance Sheet、Cashflow、Consolidation & Reporting。旧v8.1按六模块汇总，须核对主题与模块的对应、负责人、计数及汇总范围；不能只改阈值或自行宣称已正式设立九个独立签核模块。

- **Critical**：系统逻辑／控制错误、无权限查看或修改、锁定失效、版本复制不一致、Actualization意外改变此前Actual等。例“香港用户能改中国数据”须按是否未经授权解释，不能否定获授权、可追踪的跨市场修改。
- **High**：数字或功能错误，包括市场与集团汇总不符、百分比基数错误、上传／保存／提交失败、上传10后改0／空白仍保留10。零与空白具体行为仍依适用导入规则核实，不能从示例推定当前缺陷已发生。
- **Low**：数字和功能正确前提下的文字、标签、字体、颜色、提示或列宽等问题。若标签误导数值含义，仍应按业务影响判级，不因表面属于显示问题而自动降级。
- **关闭与例外**：P14“Open issues have agreed treatment”不等于允许未解决Critical／High上线，也不自动批准v8.1的Temporarily closed例外。分级、修复、业务复测及例外审批证据仍应分别保留；不能只凭汇总0判定完成。

### 当前材料中的部署、培训及提交计划（P12）

| 节点 | 本版计划及变化 |
|---|---|
| 11月2—13日 | Novus于2—6日内部测试，10日CAPEX UAT，其余为UAT准备。 |
| 11月17—27日 | 17日线上参测培训，18—19日香港现场UAT及Novus支持，23—27日修复及CTF复核；具体11月场次／人名仍参考10月23日正式通知及后续CAPEX补充。 |
| 12月3—4日 | 3日目标签核UAT；4日ICC设置SSO，Novus准备上线。 |
| 12月7—30日 | 7—18日部署窗口；**18日End-user training、21日邮件确认项目Go-live、30日Refresher training**。这比旧Timeline单列29日培训更具体，后续概览按本版计划表述，旧日期保留为历史。 |
| 2027年1月5—8日 | Topline提交，材料列Novus现场支持；旧计划为6—8日。 |
| 2027年1月19—22日 | P&L、Inventories、BS及CF提交，材料列Novus现场支持。 |

这些是本版计划；后续11月3日会议重申12月21日目标并明确邮件签核路径，**仍非已获得正式上线签核或已完成上线**；12月3日仍是UAT签核目标，18日培训需与部署后环境可用性协调。P12区块标签仍写DEC 7–29却包含30日，小标题JAN 4–8而具体事项写Jan 5–8；采用正文具体事项并保留待校对提示。11月20日buffer、1月11日及27—29日Karen评审等既有节点未在本页重列，不因遗漏取消。

### 范围变化与Phase 2准备（P16、P17、P19）

- **Phase 1免费追加与IFRS18分开**：A&P、IT Spend、Professional Fee项目明细免费纳入P1，沿用既有记录。SG&A模板P1为提交及版本管理，材料预期P2继续增强而无需CR；具体增强仍须按正式范围确认，不扩写成任何需求皆免费。FY28 Budget P&L的IFRS18格式另为初步上限估算**10人日／HKD40K（off-site）**，待12月初pro-forma确定工作及最终收费，未见报价接受或交付证明。
- **P17列出的Phase 2 RFP外事项**：三方供应商集成设计会、AI SF集成后的门店P&L、Lucanet／SAP等Actual集成、DSC／o9集成、批准预算传SAP／EAS、供BU负责人评审的市场Scorecard、按Brand／Store Concept拆分库存及“Above HKD100K”输入逻辑、独立流程的3—5年年度化战略P&L。战略规划已被本材料列到P2，比旧登记表未分配阶段更明确，但仍非合同变更已批准；3—5年材料范围须与既有三年用户需求对齐。
- **范围限制**：本页“AI SF数据集成原在scope、DSC不在”限于本页RFP／Phase 2对照，不能改写P1无外部集成。库存“Above HKD100K”输入逻辑与此前Phase 1每100k价带分段是不同描述，须核具体边界及计算；不互相替代。原登记表的其他未重列事项也不自动取消。
- **三方会窗口与独立40K报价**：本版拟**11月下旬至12月上旬**召开，以便对齐Yichen、o9及PT集成设计；较此前拟12月窗口更宽，具体日期仍待落实。Novus对此会议／设计工作的T&M报价HKD40K，可由AI SF预算承担，**与IFRS18的另一个40K是不同事项**。材料称该新增项9月经ICC／Finance对齐，不等于预算转拨、PR、付款或会议已完成。原文“complete the project before Planning Tool Phase 2 commences”未明确project范围，且本材料另列AI SF约8月上线，不推断AI SF／o9全部必须4月前上线。AI SF需求签收前“三方会已举行且集成已对齐”的既有要求继续有效。
- **P2准备顺序及预算前提**：清理COA以支持ID SAP rollout及IFRS18；2027年2月跨职能FY29 Budget workshop，形成一致业务假设、评估非财务参与及业务驱动分析；2027年1—3月P1 hypercare；2月底—3月初P2 CAPEX审批；计划2027年4月1日P2 Kick-off。日期属计划，预算批准和合同前提继续保留。Novus原RFP报价**HKD1.7M，不含P17新增需求**，不能当作已批准总预算或最终固定价；ID未展开。

### 费用页的算术与口径限制（P19）

单位为HKD million。按材料列数核算：

| 项目 | Budget | 表内Actual／测算列数 | 差额 |
|---|---:|---:|---:|
| Implementation | 1.35 | 1.18＋IFRS18 CR 0.04＝1.22 | 0.13 |
| License | 0.40 | 约0.30，12个月取整数 | 0.10 |
| Maintenance | 0.135 | 0.135 | 0 |
| 合计（据上表计算） | 1.885 | 1.655 | 0.23 |

差额0.23M算术一致，但P16的IFRS18 CR仍待最终确定；License覆盖2026年8月至2027年7月，Maintenance为2027年4月至2028年3月FY28预算期间。因此可称**材料列示预算对比测算**，不能笼统认定全部已经发生、结算或实现节省0.23M；两笔不同用途的40K不得混为一项、重复抵销。

**证据优先及复用逻辑**：前几页notes保留旧来源摘录，部分与当前页标题不对应，并含四项准备、Lydia少于5项M/L示例、旧扣分提案及12月29日培训。它们不恢复为当前规则，也不作为独立批准；正文及附录的新表述须与正式审批和原始证据分开。上线判断要同时满足测试、数据、培训和账号条件；一份状态PPT、完整场景表或预算对比表不能替代实际执行证据。本轮仅维护共享记忆，未改原PPT、验收Excel、需求清单、日历或自动任务。

## Planning Tool CAPEX UAT 中英文整合清单 2026年10月29日

**11月16日后续进展**：已有部分基础操作的会中演练，门店拆分简化、IT OPEX及付款自动化、权限和报表补测见11月16日专节。以下保留19项需求与当时状态；不能据本次口述直接全标通过、删除Monthly phasing／版本比较，或将整版锁替代按市场锁定。

**最新内容基线**：用户本轮提供《Planning_Tool_CAPEX_UAT_Scenario_Topics_CN.xlsx》（`libfile_94f389710b2081919e143ff4ae6ca718`）及对应英文《Planning_Tool_CAPEX_UAT_Scenario_Topics_EN.xlsx》（`libfile_eee8b3598f90819197c24362f508d6e5`）。两份均逐页读取，均有“Scenario Topics”和“Ivy 的 UAT 要求／Ivy's UAT Requirements”两个sheet；场景编号、数量与主要含义一致。它们是当前场景内容及编号基线，不等于脚本已完成、Dennis已确认、系统功能已实现、UAT已通过或正式签收。

### 最新编号与场景边界

正式清单共 **19项，CAPEX-01～19**。原有01～08保留；“Ivy审阅后补充”区为 **09～19，共11项**。此前仅新增／扩展10项的独立工作簿（`libfile_c1dae4769cb08191941f8ace9b8ea8cb`，ADD-01～10）为整理过程稿，后续优先使用当前完整清单编号。新增区已独立保留CAPEX-18市场锁定；重复项目仍归05／08及要求页，不另增重复编号。

| 编号 | 当前主题 | 核心测试内容及必要条件 |
|---|---|---|
| CAPEX-01 | 首次上传 | Store／IT CAPEX导入正确Version及Level，条目数和金额与文件一致；清单预期除Level外可空，空维度归Uncategorized。 |
| CAPEX-02 | 系统不存在的维度值 | 未识别值标黄并待确认，误填值手工对应及后续复用；新成员仅指定账号可批量新增。中文名称／英文代码互认限两者确实存在的维度，不能假定所有部门有英文资料。 |
| CAPEX-03 | 修改已上传数据 | 筛选定位后只改目标条目，Summary同步变化；已锁版本不可编辑。 |
| CAPEX-04 | 重新上传全覆盖 | 新文件整体替换而非叠加，新增／修改／删除均体现；其他市场及模板不受影响。例120条替换为130条。 |
| CAPEX-05 | 重新上传添加条目 | 只追加新条目，旧条目不更新。例130条加2条变132条；当前清单仍假设重复上传产生重复记录，与Ivy拒绝重复的期望需对齐。 |
| CAPEX-06 | 新建版本 | 完整复制源版本，后续删改新版本不改变源版本。 |
| CAPEX-07 | 版本对比 | 差额与实际删改一致，可按项目、IT Category、时间下钻并导出；后勤按项目，门店按门店编号加新开／翻新追踪。 |
| CAPEX-08 | 条目筛选 | 从异常汇总回查明细，找出并修正重复等原因。例3,000,000被导入两次形成6,000,000，删除一条恢复原值；这是原测试假设，并非已确认应允许重复。 |
| CAPEX-09 | 端到端提交流程 | 上传、重传、系统内修改、版本对比、确认提交、最终下载串成连续流程。3项目V1到4项目V2后修改金额，下载须包含最终有效修改；不扩写为新增审批工作流。 |
| CAPEX-10 | 跨财年结转9+3至Budget | International仅用1个项目，项目总额10，本财年2月付5、下一财年5月付5。自动带入还是重新上传由Dennis定义；Ivy理解Phase 1可能需重传，不认定自动结转已承诺。 |
| CAPEX-11 | Actualization | 第一阶段无外部系统集成，按项目手工上传实际支出；建立如3+9版本后下载含Actual模板并填写余下月份Forecast；预测周期前3个月Actual加后9个月Forecast形成全年数。月份为周期内月份，不能擅自等同自然年1～3月。 |
| CAPEX-12 | 市场币种校验 | 测试香港提交RMB、中国内地提交HKD。清单目标是拒绝错误币种并提示，要求页仍需Dennis明确基于Level本币的模板如何识别币种错误，不代表控制已测试通过。 |
| CAPEX-13 | 汇率变动对集团的影响 | 本币项目金额不变，仅改变版本汇率，集团币金额及版本差异反映FX。例中国3 RMB加香港3 HKD，若1 RMB＝1 HKD为6 HKD，若1 RMB＝0.9 HKD则为5.7 HKD。汇率方向是例子的条件，不作为系统固定报价方向。 |
| CAPEX-14 | Forecast与Budget对比 | 扩展07：V1与V2及各自与Budget比较，如3+9对Budget，相同项目代码正确对应并显示差异。 |
| CAPEX-15 | 月度付款手工调整 | 覆盖系统计算的月份，如项目9月上线、规则安排12月付款，将12月清零并移至1月，比较可按月定位。能否覆盖、如何实现仍需结合现有模板确认。 |
| CAPEX-16 | 分月金额超过项目总额 | 项目总额1，将12月清零后1月填2，期望拒绝或提示超额；因跨财年延期导致本财年分月金额较少可合理，不能要求本财年合计必须等于项目总额。校验范围与阻断方式待明确。 |
| CAPEX-17 | 多人修改与修改记录 | A上传、获授权的B改同一版本，A可查修改人、修改内容和时间；要求页还列修改前后数值。若Dennis确认同版本仅一人可维护，可确认不适用。重点为审计追踪，不是实时刷新或并发压力。 |
| CAPEX-18 | 按市场锁定 | 香港锁定后不能重传或修改，中国内地仍可重传，集团变化只来自中国内地。除非Dennis确认既有脚本完整覆盖，否则保留该独立场景；不能仅以03的版本锁定替代。 |
| CAPEX-19 | 负数校验 | 以负100等CAPEX金额测试拒绝或提示。目标为不接受负CAPEX，实际是否存在校验、仅提示是否仍可提交待明确，不记成已具备强制拦截。 |

### Ivy的测试方式与分工

- 以真实提交过程做端到端验证，不能只凭各按钮／步骤单独可用判断整个流程正确。基础数据保持简单：中国内地3项目、香港3项目、International 1个跨财年项目；结转只用1个项目便于定位。会议中“一个项目可以就等于十个”表达精简样本的偏好，不证明大批量或性能测试通过。
- 最新附件列测试人为伍琦及其团队1人，共2人，配合多人修改场景；UAT与培训区分。Sampson向Dennis说明想测什么、目的及简单例子，不承担完整详细Script编写。Dennis按既定用户需求编脚本、定义预期结果，不明处可向Ivy确认。
- Ivy认为补充后约覆盖90%～95%可能出问题的情形，属于经验估计，不是实际测得覆盖率、通过率或验收硬门槛。
- Phase 1定位为提交工具，无外部系统集成，不因场景要求或“Expected”字样升级为已交付驱动模型或Phase 2功能。

### 仍须与Dennis对齐的事项

1. **结转与期间**：10的自动／手工处理未定。附件将“延长CAPEX期间至FY29以承接结转金额”列为Vivian的方案，应保留为待评估选项，不记成已配置或获批实施。
2. **币种识别**：12的模板按Level本币取数，怎样识别“用错币种的金额”、是否有明确币种输入及报错方式仍需说明。不能只因为选了CN／HK就认为系统已能辨别原金额币种。
3. **付款覆盖与金额控制**：最新要求页记载当前模板付款时点固定为Start Date＋2／3／4／5个月、只可改付款金额。这是本轮附件记载的模板限制，未通过原模板或系统独立验证，不能倒推为Ivy会上逐字确认。需明确15如何移动月份、16按哪个期间校验及超额如何处置；两份文件均未提出“只可在当前财年内移动月份”的限制。
4. **多人修改权限**：有权限的同版本编辑必须留痕，未经授权修改属于Critical。不能将所有“修改别人数字”一概判Critical，否则与17矛盾。
5. **重复项目**：Ivy期望拒绝同名同编码项目，而05／08仍以重复导入后筛选删除为预期。最新要求页已显式列出差异，未证明已解决或已支持自动拦截。
6. **按市场锁定与负数**：18须验证市场间隔离和禁重传，不只版本不可编辑；19及16的“拒绝或提示”需在Script中明确是否允许继续提交，不能把提示等同强制拦截。

### 验收口径与部门名称

- 本次要求页将验收标准说明人列为Vivian：未解决Critical＝0、High＝0，**每主题／模块未解决Low不超过3个（Low≤3）**，仍需与Dennis对齐。10月27日v8.1工作簿原文／公式为Low≤2（少于3）；这是旧稿的真实状态，最新讨论要求改为≤3，但本轮没有修改验收工作簿，也未取得最终批准或测试结果。
- Critical涵盖逻辑／计算错误及权限／锁定失效；High涵盖功能、保存、百分比计算、上传或提交失败；Low限外观／呈现问题。要求页提醒把“能修改他人的数字”澄清为“未经授权修改”，获授权修改需追踪。缺陷严重度仍应按实际业务后果判断，不能因表面表现为标签或提示就掩盖数字／控制风险。
- 部门名称Phase 1沿用源系统中英混用现状，不要求所有部门立即翻译；CAPEX-02测的是中文名称与英文代码，在两者存在时对应同一成员。Phase 2统一同字段“英文／中文”作为标准化方向，不据整理稿较肯定的措辞新增交付承诺。
- 中英复核提醒：CAPEX-10中文写“次年5月（下一财年）”，英文仅写“May (next fiscal year)”。后续统一表达为“本财年2月、下一财年5月”，不据“次年”推定隔一个日历年。CAPEX-02的英文code与英文department name不可混用。

### 附件结构与复用方式

当前中英版本保持4列：Item／Topic Name／Description（目的及验证要点）／Example（情境及预期），按A～H分组；Ivy要求另置第二sheet。主题级内容与具体Script分开。主表红色表头`#CA001B`，中文正文Noto Sans CJK SC、英文Arial，正文10pt，冻结至C7。后续维护优先沿用这两份最新附件的内容、编号及样式，保留条件性表述；新增区计数为11、总计19，不再沿用独立10项稿的计数。

本轮仅将已读附件及相关差异增量写入共享工作记忆，未修改两份Scenario工作簿、UAT验收工作簿、追踪表、定时任务、GitHub或Linear。

## Planning Tool UAT时间及参会分工正式通知 2026年10月29日收录

来源：《Planning Tool UAT timeline and participants list (Nov 17 Training _ Nov 18-19 UAT).msg》，`libfile_90a361f70cfc8191a0c1a18eba52de98`。Vivian于**2026年10月23日17:08（北京时间）**向测试参与者发出，抄送Ivy、Anita、Elsie等相关负责人及Novus Andy。已核完整正文与原始富文本，邮件无附件。此为已发出的培训／UAT通知及FP&A分工安排；正文仍写Meeting invites will follow shortly，故正式日历邀请、个人确认出席及实际执行尚无回执。

**11月UAT具体时段的正式通知依据为本10月23日邮件。** 它比10月22日供应商认可的方案更晚且明确到测试人，不能因10月28日时间标签邮件外层日期较新，就将其中引用的10月22日旧表恢复为当前安排。10月28日日期标签修订及10月27日v8.1验收工作稿各按其事项继续有效，本通知未批准或替代这些后续内容。

### 时间、地点与测试人

11月10日CAPEX及11月17日参测培训为线上；**11月18—19日UAT要求参与者到香港KC office 24/F现场参加所分配场次**。下表时段按香港／北京时间复用，正式邀请仍待核对。

| 日期 | 时段 | 主题 | 邮件列出的FP&A参与者／负责范围 |
|---|---|---|---|
| 2026年11月10日 | 10:00—12:00 | CAPEX（线上） | Wu Qi（伍琦）。正文另安排在CAPEX UAT开始前为其提供30分钟简短培训，未给出独立起止时间，不能自行设为09:30。 |
| 2026年11月17日 | 10:00—11:00 | UAT测试者培训（线上） | All，全体UAT测试者；伍琦的CAPEX前培训另按上述安排。 |
| 2026年11月18日 | 09:30—11:30 | Topline | Rita（CN）、Zoe（HKM）、Sampson（ID）、Yetta（Group／consolidation）。 |
| 2026年11月18日 | 09:30—11:30 | Expense Templates | Chengdan、Jin Xin（CN）；Ben（HKM）；Sampson（HQ）。 |
| 2026年11月18日 | 原文1:30 am—6:00 pm，开始时间待核 | P&L、COGS、SG&A、Other Income、P&L KPI | Chengdan、Jin Xin（CN）；Ben（HKM）；Sampson（ID）；Yetta（HQ & Group consolidation）。 |
| 2026年11月19日 | 09:30—13:00 | Inventory and OTB | Shen Na（CN Inventory）、Zoe（HKM Inventory）、Vicky（Group Inventory）、Lu Zhuo Jun（OTB）。 |
| 2026年11月19日 | 14:30—16:00 | P&L Group consolidation、NOP to NP | Yetta（Group）、Arthur（HQ）。 |
| 2026年11月19日 | 16:00—18:00 | B/S、Cashflow & Key metrics | Arthur。 |

午休／邮件处理时间为11月18日11:30—13:30、11月19日13:00—14:30。由18日午休结束时间及下午议程推断，`1:30 am`很可能应为`1:30 pm`（13:30），但这是上下文判断，尚未获发件人更正，不能静默记作已确认时间。

收件人显示名可核：Rita＝张晶、Zoe＝張鈞婷、Chengdan＝程丹、Jin Xin＝金欣、Ben＝許畝誠、Yetta＝趙紫恩、Arthur＝梁永健、Shen Na＝沈娜、Vicky＝崔霞、Lu Zhuo Jun＝陆卓君、Wu Qi＝伍琦。Yetta在本通知列作FP&A集团／合并参与者，不能仅因其与Dennis协同核对就归为Novus。`ID`按邮件原缩写保留，未提供全称，不自行解释为某国家或组织；表内范围是本轮测试分工，不扩大为永久岗位职责或个人最终签核权。

本节参会表保留10月23日通知的名单；10月29日CAPEX整合清单已补充伍琦及其团队1人共2名测试者，具体执行安排需结合后续确认，不以较早通知仅列伍琦否定该增量。

### 参与要求、Sampson冲突及准备边界

- **测试目标**：Phase 1为FY28 Budget及Forecast提供集中式网页提交平台，覆盖Topline、P&L、Expenses、Inventories、BS及CF，解决Excel提交／合并的人工工作量。邮件说预计10月底完成demo，不等于所有demo、模板或业务签收已经完成，也未新增外部集成范围。
- **Novus与业务分工**：Novus负责提供测试场景及操作步骤；参与者执行分配的场景、验证提交工具是否按预期运行、报告问题／异常，并确认所测功能能否满足业务使用。邮件不附脚本及测试证据，“将提供”不能记为脚本全部就绪；所测功能满意也不自动等于全项目正式签收。
- **Sampson有明确的同时段冲突**：18日09:30—11:30同时列在Topline（ID）和Expense Templates（HQ），该通知未交代分场方式、代测人或优先顺序。须向Vivian确认如何覆盖，不能自动删除其中一个职责或认为已能同时完成。下午另列P&L等场次的ID测试；19日表未列其专项角色，不等于禁止参加或免除其他协助。10月27日已答应协助参加17日培训的事实继续保留。
- **与其他安排分开**：10月27日Vivian指示若AI SF调研与PT UAT冲突，Sampson优先AI SF并尽量协调参加，Vivian可承接PT现场；本通知更早，不能覆盖该后续安排。11月20日上午备用、11月27日问题评审、12月3日目标签核、旧12月29日End User Training按原证据保留版本轨迹；本通知未提及它们，不据遗漏取消。后续v3状态材料已提出12月18日培训、21日确认上线及30日复训，当前计划见本文件首节，均未视为批准或完成。
- **下一步核实**：正式日历邀请及参会回执、18日上午Sampson双场次冲突、下午am／pm笔误，以及脚本、测试版本、数据、账号和主数据准备。11月17日培训时间已从“未核具体时间”推进为“邮件通知10:00—11:00”，但不能据此认定Vivian的日历冲突或其他资源问题已解决。

**底层逻辑**：供应商认可排期、向测试人发通知、日历邀请、实际出席、测试完成与业务签核是不同证据阶段。当前已落实到“发出通知、明确场次及角色”，后续应核实资源能否覆盖并取得执行结果；同时段列名和疑似时间笔误需要澄清，不能用一张完整排期表替代就绪判断。

## CN预算主体及SAP成本中心清单 2026年10月29日收录

**本次进展是收到两份主数据来源，并完成只读结构及差异核对。** CN文件说明预算编制主体，SAP文件提供成本中心及公司、有效期等属性；两者用途和粒度须分别确认。不能把文件收到、编码可在旧表找到，或10月22日Dennis对此前Cost Center导入的回执，延伸为这两份清单已获批准、已导入或已通过UAT。原Excel未修改，也未据此更新跟进表或自动任务。

| 来源及定位 | 已核内容 | 使用边界 |
|---|---|---|
| 《预算编制主体清单 CN Cost Center.xlsx》；`libfile_caf18b0a16a88191bcb203ecf240afc8` | 仅Sheet1，B1／C1为编码／名称，B2:C317为316条、316个唯一编码、279个不同名称。 | 只有编码和名称，无Parent、公司、有效期、状态或模板适用范围字段；不能当成完整四列导入映射或已批准的全部CN成本中心。 |
| 《SAP成本中心清单10.23.xlsx》；`libfile_a04e2b4730dc8191a38236259885dff8` | 仅Data，表头第2行，B4:K1104为1,101条、1,101个唯一成本中心、64个公司代码。 | 文件名10.23不是正式生效／签核证明；覆盖哪些市场和模板、是否全量、导入及验收状态均未附确认。 |

### CN预算主体与原映射清单的关系

- **编码为旧清单子集**：316个编码全部能在《Cost_Center_Mapping_List_20261020 updated.xlsx》的Cost Center Mapping中找到；旧表共有7,591个唯一编码。旧原始Sheet1也能查到全部316项。因此这次并非新增316个编码；但不能自行以这316项取代旧全量表，也不能直接定为最终UAT／预算导入范围。内容涵盖部门、区域、前线／后勤及钟表等主体，不能把“预算编制主体”全部解释为法人实体或最底层成本中心。
- **名称不是唯一键**：15组重名涉及52条、均为不同编码，如A区、B区、J区等；后续匹配、去重和汇总须保留编码，不能仅凭名称合并。编码当前混有223个数值和93个文本，应按标识符保留原值及字母／标点，不做统一数字化处理。
- **20505名称差异须保留**：新表B92:C92为`20505／东区运作管理部`，旧Cost Center Mapping第3783行为“东区行政部”；旧原始Sheet1第3525行已是“东区运作管理部”，Parent为`JRDQ02`。可记新文件与旧原始名称一致、旧导入映射显示不同；仍需确认系统应采用的名称及是否已更新，不能记作新增编码或已修正完成。
- **六项与旧红行处理规则交叉**：新表中`20002、20391、20467、20514、23998、25998`的名称含“部门调整”，全部对应旧Mapping红底行。10月21日提交邮件曾说restricted／deprecated红行可忽略，而本次预算主体清单包含这六项；需业务确认适用期间及是否仍需编制预算，不能自动恢复启用，也不能自动从新表删除。另有15项名称含“虚体”，本文件未定义其预算或系统角色，不直接等同停用；无禁用文字也不能证明全表均可用。
- **Parent仍须核实**：新文件本身未提供Parent；旧Sheet1虽能为这316个编码各查到唯一、非空父级信息，但仅说明旧来源可供核对，不等于本次已确认其父子关系、汇总层级或系统配置。

### SAP清单结构、有效期及状态

- **原字段**：成本中心、范围、公司、CCtC、负责人、负责用户、短文本、语言、有效期自、有效日期。范围全部为`CTFJ`，语言全部为`ZH`；CCtC为W＝468、V＝632、F＝1。保留这些源系统值，文件未解释分类字母，不自行扩写其含义，也不把语言字段当成市场范围。
- **映射尚未提供**：没有Parent、独立Short Name、市场映射或适用模板字段；公司代码不能直接充当Planning Tool的Parent，短文本也不等于已有“正式名称＋可选短名”两套定义。两份新清单直接按编码比对无交集，不证明业务组织互不相关；跨系统关系需明确对照，不能仅凭名称相似拼接。
- **有效期须按适用日期筛选**：1,096条截止`9999.12.31`；`HK.0513、HK.0734、HK.0735、HK.0737、HK.0739`五条（Data第1099—1103行）截止`2026.08.09`，截至本次收录日2026年10月29日已超过表内有效期。未发现起日大于止日；本文件编码唯一，无同码多时间片或可识别的同码有效期重叠，但不能据此断言系统全量历史不存在类似情况。
- **远期截止不等于启用**：另有六条名称含“停用”，一条`HK.4807.12`含“已作废”，这七条截止仍为`9999.12.31`，且与上述五条过期记录不重叠。须结合预算适用期间、业务启停规则及历史数据保留要求确认；不直接删除、恢复或计算一个“最终可导入数量”。
- **编码与重名**：全部成本中心编码以文本保存，其中113个含字母／标点；仅有675个不同名称，154个名称对应多个编码，例如“財務與風險管理”出现在64个编码下。应保留成本中心、范围和公司等字段，不按短文本去重，也不因名称相同视为重复录入。

### 当前待确认事项及底层逻辑

1. **范围**：明确CN的316个预算主体是否为特定预算／模板／期间的选取；确认SAP文件对所需香港、澳门及国际业务的覆盖是否齐全，以及需要全量成本中心还是仅A&P／Professional Fee适用部分。SAP名称中虽见不同市场门店、财务／行政／生产等部门，但没有模板归属或全量覆盖证明，不能据此替业务回答范围问题。
2. **状态及层级**：确认CN六项旧红行、20505显示名、SAP五项过期和七项停用／作废的处理；明确Parent及市场／实体层级映射，再据适用期间确定导入集合。业务须确认含义及范围，Dennis核对Planning Tool所需字段和配置；这是后续核对方向，未新增个人承诺或截止日期。
3. **验证**：收到清单解决“有来源可核”的问题；导入后仍应核对编码、名称、Parent、下拉可选范围与汇总归属，并用实际测试结果确认。预算编制主体、源系统成本中心和Planning Tool组织层级可能承担不同角色，只有建立适用范围及对应关系后，才能判断是否完整和正确。既有10月22日导入回执仅覆盖当时所指Cost Center，不能自动证明本轮两份附件已全部载入。

## Planning Tool UAT准备邮件：主数据、时间标签与场次 2026年10月29日收录

来源：《RE_ Preliminary Disscision on Planning Tool phase 1 UAT.msg》，`libfile_d6dfd5e0695881918d08f50f69c57ff4`。最新回复为Vivian于**2026年10月28日19:10（北京时间）**发给Dennis、Sampson；本轮核对完整邮件链及内嵌时间结构／排期图片。10月19—22日为被引用的历史邮件，不按10月28日重新确认；原链提到的Excel脚本／Timeline附件本次未独立附上，图片也不证明系统已完成配置。

### 时间标签：财政年度与自然年度明确区分

Vivian最新提出统一使用 **FY26表示财政年度，2026表示自然年度**；将Dennis此前的`1H-2026`改为`1H-FY26`，`1Q-2026`改为`1Q-FY26`。月份维持`04-2025`，明确指自然月2025年4月。该邮件是命名修订要求／提议，未见Dennis随后确认或实际改配回执。

| 时间层级 | Dennis 10月22日拟改标签 | Vivian 10月28日最新方向 |
|---|---|---|
| 月 | Apr2025 → 04-2025 | 保留04-2025，使用自然年月。 |
| 季 | Q1-2025 → 1Q-2026 | 改为1Q-FY26，明确财政季度所属年度。 |
| 半年 | H1-2025 → 1H-2026 | 改为1H-FY26，明确财政半年所属年度。 |
| 年 | FY25 → FY26 | FY26表示财政年；裸2026表示自然年。 |

Dennis所附示意将**2025年4月—2026年3月归入FY26**，FY27为2026年4月—2027年3月；FY26第一季为2025年4—6月，第一半年为2025年4—9月。Vivian重贴的高亮图仍含旧`1Q-2026／1H-2026`标签，用于指出歧义，不能当成最终已实施格式。标签修订不等于把底层数据整体后移一年，也不改变月度数据的自然年月。其余季度／半年按同一原则落实时仍应核对实际显示及汇总，周历／日历映射不由此自动解决；此处是时间标签，不取代CFO Scorecard中另行统一预算版本名称的工作。

### 主数据：成本中心已导入，其余七类已列清单

**10月22日15:16，Dennis明确确认在Sampson协助下已将Cost Center加载至Workday Adaptive。** 因此状态由“清单已提交、导入待证据”推进为“供应商已确认导入”。邮件未提供导入条数、错误日志、Parent全量核对、restricted／deprecated红色行处理或业务验收结果，不能进一步认定映射全对、所有主数据齐备或已签收。

| Dennis列出的剩余维度 | 用途／邮件示例 | 允许用户导入时新增？ |
|---|---|---|
| Department | CAPEX选择部门；如ICC／HR | 空白，待确认。 |
| Store Concept | 按店型统计门店数量；如Fashion／Main | 空白，待确认。 |
| COA Accounts | A&P及Professional Fee每条明细须指定科目 | 明确N。 |
| IT Type of CAPEX | IT Spend；如New | 空白，待确认。 |
| IT Project Type | IT Spend；如Ariba／Hardware／Software | 空白，待确认。 |
| IT Expense Type | IT Spend；如CAPEX／Cloud | 空白，待确认。 |
| CAPEX Project List | IT Spend／PSC／Office CAPEX | 空白，待确认。 |

上述是待定选项及定义的维度清单，示例不是完整获批主数据值。Dennis提出：频繁变化或由单一人员管理的维度，可以考虑开放导入时创建选项；这是可选配置方案，不是已授权所有用户新增，空白也不等于Yes。业务需确认选项、定义及维护方式，Dennis据确认更新维度／下拉；他10月19日“本周列缺失维度”的动作已有10月22日清单承接，但内容确认和配置仍未完成取证。UAT应加载所需主数据；dummy dimension仅为邮件所述备选，不能据此推定已批准全面使用虚拟数据，敏感Actual与Forecast测试版本仍另待落实。

### 10月22日UAT场次与准备（历史方案）

10月22日Vivian依Ivy更新的RF／UAT安排提出以下场次，14:51再次回复“Revised per below”；Dennis14:59确认安排可行。该认可早于15:16主数据／时间结构确认请求，只支持此前UAT安排，不延伸为主数据清单、10月28日命名或v8.1验收规则获批。下表仅保留10月22日历史方案；10月23日正式测试人通知已更新时段、主题及角色，具体见上方专节。10月28日邮件只修订时间标签，引用旧链不构成重新确认旧UAT时段。

| 日期 | 时段 | 主题 |
|---|---|---|
| 2026年11月18日 | 09:00—12:00 | Topline & P&L |
| 2026年11月18日 | 14:00—15:00 | P&L续场 |
| 2026年11月18日 | 15:00—16:30 | NOP to NP |
| 2026年11月18日 | 16:30—18:00 | P&L KPI |
| 2026年11月19日 | 09:00—12:00 | Inventory OTB |
| 2026年11月19日 | 14:00—15:00 | Inventory OTB续场 |
| 2026年11月19日 | 15:00—16:30 | SG&A、Other Expenses |
| 2026年11月19日 | 16:30—18:00 | CF、BS & Key metrics |

- **前后版本分开**：10月21日曾提11月10日先测CF／BS／Inventory、19日含CAPEX；10月22日修订图改为11月10日线上CAPEX，CF／BS／Inventory移入18—19日主要场次。10月22日相对21日的变化仅作版本轨迹；当前具体11月UAT场次与分工采用10月23日正式通知及后续CAPEX补充。11月20日上午仅预留buffer／follow-up，不扩成第三个整日必测场次；11月11—13日仍列P&L脚本准备计划。
- **培训版本分开**：10月22日旧图泛述UAT含30分钟操作说明；10月23日通知明确11月17日10:00—11:00全体参测者线上培训，伍琦在CAPEX UAT前另作30分钟说明，正式邀请仍待核。旧12月29日End User Training仅作历史；本次v3材料改列12月18日培训、30日复训，见最新计划，均不代表已完成。
- **后续节点仍为计划**：11月23—26日用户繁忙，Novus修复问题；11月27日修复后评审；12月3日目标签核；12月4日SSO设置（Novus＋ICC）及上线准备（Novus）。截图注明提交Workday Adaptive部署请求后实例会暂不可用、预计4—7个工作日，10月21日正文另提两周部署安排窗口；两者不应混成已发生停机或已获保证的同一时长。未据此新增确定上线日期。
- **2027年1月业务节点及支持需求**：10月21日正文及对应图列1月6—8日Topline录入Tool并需现场支持；1月11日与Karen只评审Topline；1月20日市场向集团提交P&L、1月22日提交Inventory，要求1月19—22日现场支持；1月27—29日与Karen评审完整P&L、BS、CF。这些是业务排期／支持要求，不代表供应商已逐项承诺资源、邀请已发或提交已完成。
- **范围与治理延续**：10月19日要求先对齐核心Phase 1主题再细化脚本，额外功能视可测准备情况；组织层级按WAP的Level与其他Dimension分开，不能误解为删除维度测试。市场锁定拟通过用户组写权限实现，仍需配置验证。本邮件核对时的验收基线为10月27日v8.1工作稿，正式批准待证据；后续10月29日CAPEX会议要求Low上限改为≤3，验收工作簿修改及与Dennis对齐仍待落实，详见本文件最新CAPEX节。本邮件本身不新增签核，也不改变AI SF调研冲突时Sampson的优先安排。

**底层逻辑与下一步**：时间标签决定用户如何理解数据所属期间，主数据决定下拉、导入及汇总落点；只改展示名或成功加载一张清单，都不能证明期间归属和层级汇总正确。后续应由Dennis落实并展示时间配置，业务确认七类维度的选项及新增权限，再用同一月份／科目／成本中心的数据核对导入、季度／半年／全年汇总及报表。以确认回复、配置截图和测试结果推进状态；不把排期或供应商已收件当成完成证据。

本轮仅增量更新共享记忆，保留原邮件及既有AI SF、DSC、跨项目要求，未改验收工作簿、追踪表、日历或自动任务。

## AI SF财务用户需求调研计划邮件 2026年10月30日

**历史快照说明（11月4日更新）**：以下保留10月30日当时的提案及未决状态；11月3日首场调研已实际举行，最新框架和会后更正见上方11月3—4日增量，不再将下述首周参与冲突当作该场未举行的依据。

来源：《回复_ AI Sales Forecast – Alignment on User Requirements Gathering Plan.msg》，`libfile_06e464409d4881918b969ba4f18007f5`。本轮核对邮件正文、邮件头及两张内嵌图片；image001为较早英文计划表，image002为意臣标志，无另附独立需求工作簿。最新发件人为**赵秋红（Qiuhong Zhao）**，发送于**2026年10月30日16:29:56，北京时间**；戴婷12:08的英文版及Sampson10:46的改期会邀是同一线程内的较早内容，不能当成三份独立批准。

### 当前方案与确认状态

供应商已提交**拟从2026年11月3日起、预计两个月**的财务用户需求调研方案。赵秋红请Ivy确认两件事：是否增加议题／重点，以及本人需要参加哪些场次；明确在主题确认后再提前预订日历。当前记为“详细方案已提交，待Ivy反馈及具体场次落实”，不能记为Ivy已批准、所有用户可用时间已确认、邀请已发或调研已完成。

| 周次 | 最新正文的主题与重点 | 拟议产出 |
|---|---|---|
| W1 | 现状流程：手工Planning步骤、跨部门协作、审批节点、版本流转 | As-Is流程图、部门职责矩阵 |
| W2 | 手工业务数据收集与导入：文件盘点、业务编制字段、来源、录入频率及责任人 | 手工业务数据清单、数据缺口清单 |
| W3—W4 | Trendline及版本控制、What-if：生成逻辑（含预测指标、Drivers及地区等）、重跑机制、版本类型与正式版定义、仿真场景 | Trendline规则、版本控制规则、What-if场景设计方案 |
| W5 | 集成与推送：Trendline推至Planning Tool的业务维度、频率及具体内容 | 集成推送需求说明 |
| W6（主题一） | Store／Dummy Store／Adjustment：门店生命周期、新店、翻新、转换、Adjustment定义及层级 | 新店／翻新／转换预测规则、调整规则 |
| W6（主题二） | RMIP分配至门店：拆分权重、门店二次调整，以及直营／寄售／新店／翻新店差异 | RMIP分配规则、门店分配原型 |
| W7 | SSSG专题：计算规则及直营与寄售转换等因素的影响 | SSSG逻辑说明 |
| W8 | 汇总：未决问题决策、流程闭环确认及下一阶段蓝图输入 | 需求调研报告、待决事项清单 |

W6有两个主题，保留原周次，不擅自顺延为W9。各周尚无完整日期、时段、逐场参会人或责任分工；“约两个月”不等于确定结束日，也不表示每周固定会议已建立。各规则、原型及报告是预期产出，不是已交付或获批；Trendline与既有AI Baseline的关系、Dummy Store、调整层级、RMIP权重和SSSG具体算法仍须调研定义。

**W1的五个重点**：从预算／预测至审批、版本锁定的全过程；每一步怎样做及为什么做；当前使用的手工文件与数据源；Sales、Finance等部门间的数据流转；各阶段的发起人与审批人。不能把W1理解为只盘点文件，或根据收件／抄送名单推定全部人的具体责任。

### 同线程早晚版差异

| 对照点 | 戴婷12:08引用的内嵌英文表 | 赵秋红16:29最新正文 | 后续采用方式 |
|---|---|---|---|
| 开始日及首两周顺序 | Start Nov 2；W1数据收集，W2现状流程 | Starting Nov 3rd；W1流程，W2手工数据 | 按最新正文记录拟11月3日、先流程后数据，同时保留尚待业务确认。 |
| W5集成内容 | Integration & Data Flows；包含return-feed requirements及Return-Feed Outline | 明确Trendline推送Planning Tool的维度、频率及内容 | 新正文未重列回传，不能推定回传已取消、已批准实现或全部集成方向已定；需确认两版覆盖关系。 |
| W6调整内容 | 明列Dummy／Adjustment Store及product-adjustment treatment | Store／Dummy Store／Adjustment及定义、层级 | 商品调整未在新表单独重列，不据省略删除既有需求，也不认定已定义实现规则。 |
| W8状态措辞 | Consolidation & Sign-off，含end-to-end process sign-off | Consolidation；流程闭环确认及蓝图输入 | 不把旧标题或W8排期等同正式用户需求／蓝图签收；仍须满足Vivian的集成前置条件。 |

### 排期、参与和签收依赖

1. **业务可用时间仍待解决**：拟11月3日仍在Anita团队此前反馈不能参加的11月2日当周。邮件未附Anita／Rita重新确认；不能认为新方案已经解决此冲突。旧v2.5的11月2—6日线上、9—13日线下、16—20日消化理解及后续Q&A，与本次跨两个月专题计划如何对应，须Sampson、Anita／Rita、黎新洪及供应商落实。Vivian此前建议争取11月9—17日的窗口保留为协调背景，不继续当作全量专题调研必须两周完成的已批准期限。
2. **逐场信息仍须补齐**：Sampson在原邀约要求Yichen说明每场1—2小时的目标／议题、必需参加者（Finance、ICC或联合）及明确产出，再确认场次与整体时间线。新方案已补主题及预期产出，但尚未完整列逐场参与者、时段与Ivy选择；不能将邀请中的1—2小时扩写为所有人每天固定投入。
3. **会邀时间与举行状态分开**：线程中Sampson改期会邀明确为**10月30日13:30—14:00、15楼传喜会议室**，注明因会议冲突改期；正文仍残留“tomorrow”。以具体日期时间记录，不能据残留词新增10月31日会议，也不能仅凭下午回复认定当天对齐会或10月29日Kick-off已举行／形成正式决定。
4. **三供应商会与W5分开**：W5当前正文仅列Trendline→Planning Tool推送，不能视为覆盖全部三系统方向、接口责任或三供应商集成对齐。现有PT v3材料拟11月下旬至12月上旬、AI SF v2.5拟12月的窗口分别保留，尚无确切场次。**SF002持续有效：三供应商集成会议已举行且集成事项已达成一致，方可签收AI SF用户需求。** 本邮件未提供该条件已满足的证据，也未取消它；原指示未要求全部接口开发／上线完成，不自行扩写。
5. **其他时间线不自行改写**：预计两个月调研不等于M2蓝图签署改期；v2.5的2027年2月M2及8月M4仍按各自计划证据保留。若与11月PT UAT实际冲突，继续按Vivian此前安排保障AI SF调研并协调Sampson参测、Vivian可承接现场；不从周次直接判断某场已冲突。

**后续复用逻辑**：先明确现行流程、角色和数据，再定义预测／版本／仿真规则、系统衔接及门店分配等专题，汇总为蓝图输入。首要跟进为Ivy的补充议题与参会选择、业务可用时间、逐场责任与预读、早晚版集成范围差异；这些是依据邮件及既有依赖整理的跟进项，不是新增批准。既有SF001价带需求及SF002签收前置条件继续沿用，不因计划表未逐条重列而取消。

本轮仅增量更新共享工作记忆与当前AI SF快照，未修改用户需求Excel、原邮件、日历、自动任务、GitHub或Linear。

## Vivian指示：AI SF用户需求签收前置条件 2026年10月29日收录

**必须保留的要求**：在三供应商集成对接会已经举行、且集成事项已经达成一致之前，不得签收AI SF用户需求；同时必须把这项前置条件写入用户需求。两项条件须同时满足，不能仅凭会议已安排、已召开或清单已登记就认为可以签收。

- **提出人及来源**：Vivian；用户2026年10月29日提供的Teams截图《image(20261029-023448).png》，`libfile_cf5c825f20808191a0bac382b3734fa5`。截图显示10:28，但未显示完整日期，2026-10-29按用户本次提供日期收录。第二张截图《image(20261029-023541).png》，`libfile_ee5927b0f0a481919ef7daef9ac7a52e`，指明AI SF user requirement collection lists这一目标清单。
- **需求清单对应项**：主文件《AI_Sales_Forecast_User_Requirements_Tracker.xlsx》，`libfile_9f23916213e081918101374ba3b27560`，CN／EN两表新增同一稳定编号SF002。以P1管理其对签收的阻断性，P1为跟进分级，不是截图原话；状态“已确认／Confirmed”仅指Vivian已明确这项要求，会议及集成对齐仍待完成。SF001价格带需求及原日期、状态保持不变。
- **跟进行动**：Sampson协调三供应商集成对接会，记录并确认对齐结果，满足此前置条件后再提交用户需求签收。Target date留空，控制节点为用户需求签收之前；不自行补造会议日期或签收截止期。
- **范围边界**：截图未指定三方名称、具体接口清单或新的审批人，也未要求所有接口开发／上线完成。不得把“集成达成一致”改成“全部系统已交付”，或扩写成必须关闭所有项目未决事项。此前材料将三方系统对接沟通列入2026年12月，具体场次待落实；本指示新增其与需求签收的先后约束，不自动改动会议或蓝图里程碑日期。
- **后续复用**：在需求收集、蓝图评审、签收准备及相关汇报中持续核对该条件，并保留会议与对齐结果的证据。仅在取得对应证据后更新执行状态，不能因需求自身已确认、定时刷新或计划日期到达而认定条件已满足。

底层逻辑：集成对齐决定各系统之间的输入输出、职责与依赖是否能共同支撑业务需求；先完成对齐再签收，可避免各供应商分别认可的需求在跨系统衔接上仍有缺口。这是对指示的业务解释，接口细节仍由实际对齐结果确定。

## AI SF Kick-off v2.5 材料更新 2026年10月28日

当前来源：《AI Sales Forecast Kick Off v2.5(1).pptx》，17页，`libfile_9f136bdc212481919d89a8e542c75847`；历史对比基准为v2.4，`libfile_bec1ddf902708191866dbc22b6039186`。封面日期为2026年10月29日，本轮10月28日提前吸收，不能记成启动会已举行或会后共识。正式合同／SOW和后续批准仍按各自证据核验。

**v2.5增量**：P16将11月16—20日“暂无安排（待定）”改为“消化理解”；将第1／2／3月明确为2026年11月、2026年12月、2027年1月；12月增加“三方系统对接沟通”。后续按这些新表述复用，不再将11月16—20日记为空档，也不再把三个阶段的自然月列为未明确。消化理解的责任方、具体产出和是否需要业务参会并未指定；三方沟通仍未明确场次、人员或会议邀请。

### 项目范围与交付目标（P6、P8）

- **业务及预测覆盖**：中国大陆全部线下门店及钟表业务，不含电商。地理层级为全国→大区→省→城市等级→城市→门店；产品为业务大类／小类／子品牌／系列；渠道为直营／批发／寄售，门店含同店、新店、次新店、关店。时间为年／季／月／周，按财月、财周；预测未来约18个月／78周，周期可设置。
- **指标与逻辑**：输出RSV、QTY、ASP、Discount，衍生REV、RSP、SSSG。量价分别建模，RSV＝QTY×ASP，P8另列ASP＝RSP×(1−Discount%)；QTY为整数，明细与汇总一致。Discount单位、加权方式、REV衍生规则及映射仍需蓝图定义，不能仅凭展示公式推导全部财务算法。
- **输入、计算及分析**：主数据／业务数据API接入，金价、活动等因子自动采集，承接Planning Tool、DSC调整；支持促销、金价、调价、节假日、开关店、客流、新品等驱动，归因分析及What-if，调整分配到最细粒度。Forecast＝Baseline＋Drivers是材料框架表达，不代表所有驱动都以同一金额形式直接相加；历史特殊因素已入基线时的重复计算风险继续核对。
- **输出与决策**：版本保存、对比、溯源，预测与实际的多维报表回传Power BI，异常及准确率告警。目标分解结合Planning Tool调整，并以DSC组货计划AP、库存／执行计划为约束，形成门店目标；P8列“门店月目标”，与此前门店×周×货类及日目标需求如何对应须明确，不直接覆盖既有颗粒度。
- **主要交付文件**：业务蓝图、算法设计、PRD、测试与验收报告、用户手册、算法文档、源代码、数据字典。文件名称及能力目标不是已交付证明。

| 材料列示标准 | 复用边界 |
|---|---|
| 全国全货类准确率≥92%，门店全货类≥85%；前三个月月均；75%考核点达到门槛 | PPT未定义75%的分母、考核点组合、前三个月起算及全国／门店如何分别考核；不能写成75%的门店，也不能由此推出54,000／72,000。需对应适用SOW及蓝图细则。 |
| 单版本预测及仿真各≤3.5小时* | 原页星号未见对应条件说明，数据量、运行环境及计时边界待核，不作为无条件性能保证。 |
| 支持过去10年回测 | 是能力目标，不证明已有10年完整可用数据或已完成回测。 |
| 准确率持续监控、模型自适应 | 是交付目标，监控责任、阈值、重训及变更规则仍需细化。 |

**接口状态**：目标对接Planning Tool、DSC／o9、数据湖及Power BI；P16仍安排接口盘点、契约设计及可行性验证。方向、字段／粒度、版本、频率、重传及分期须蓝图明确，不由愿景图推定接口已上线、PT Phase 1已含集成，或自动改写E1—E5／X1编号。v2.5明确在2026年12月安排“三方系统对接沟通”，与10月23日“三方供应商I/O对接拟12月”的方向一致；具体会议日期、参与方及议程仍待落实，不能推定已发出邀请或接口方案已确认。

### 项目计划及里程碑（P10，已核图形月份）

| 阶段 | 图示计划 |
|---|---|
| 准备与启动 | 2026年10月下旬至11月初；Kick-off为10月29日。 |
| 业务调研及蓝图设计 | 2026年11月至2027年1月底附近；M2蓝图签署菱形落在2027年2月。工作条结束与签署节点分别记录。 |
| 开发与测试 | 2027年1—5月；算法建模、集成及测试报告。 |
| 试运行及UAT | 2027年5—8月，标示3个月及回测／盲测；M3试运行部署在5月。 |
| 验收／上线与陪跑 | M4验收／上线在2027年8月；随后陪跑3个月，M5陪跑验收在11月。 |
| 质保 | 从2027年11月附近延续至2028年，标示12个月；具体起算条件以适用合同及验收证据确认。 |

除Kick-off外，以上仅为图示月度计划，不补造精确日或批准承诺。2027年8月是此版的新上线计划节点；此前“2027年6—8月待重新验证”为旧Timeline背景，不再单独当作最新排期。蓝图条至1月底而M2在2月、开发从1月已开始，是否为并行安排及相应依赖需项目计划说明。P10的M3亦带星号，部署前提未在本页完整列明。

**合同进度新增证据**：P10以“合同签署✓”通报签署完成，可记为“启动材料报告合同已签署”。本轮未提供签署正本、具体合同名称／版本、签署日期或生效条件，不直接改成已逐项核验双方用印及生效，更不能推定o9合同也已完成。9月8日草稿不作为本次签署证明。

### 团队及Sampson职责（P12）

| 团队／角色 | 材料列示人选与职责 |
|---|---|
| CTF Steering Committee | Patrick／Karen。 |
| CTF项目负责人 | Ivy：总体负责，业务目标、范围及阶段成果确认。 |
| CTF项目总监 | 胡志军／任波：ICC资源协调及事项决策，技术方向及重大风险把关。 |
| 财务PM／ICC PM | Vivian负责计划进度、财务资源、跨部门协调及决策事项跟踪；黎新洪负责日常推进、计划及ICC资源、供应商、任务、问题、风险和里程碑。 |
| CTF财务小组 | Sampson：需求、预测口径及业务规则确认；蓝图评审、UAT及业务验收；因子数据管理、准确率监控与表现复盘。此为工作职责，不代表个人独立签收授权。 |
| CTF算法小组／实施小组 | 覃茜／孙永琨负责算法评审、准确率口径及效果评估、逻辑与风险、结果复核；王子欣团队负责架构、数据接口、集成、环境及上线支持、技术方案评审与交付管理。 |
| 意臣治理与PM | 张辉为Steering Committee；王竞为项目负责人；赵秋红为PM，负责日常推进、需求交付及内部任务／里程碑。 |
| 意臣财务与算法 | 戴婷／王敬超为财务顾问／业务分析；倪晟宇／胡子欣为算法专家，负责架构、调优、可解释性、训练、特征及效果验证。 |
| 意臣数据与实施 | 周涛为数据架构师，负责数据湖治理、特征库及质量监控；钱家晨为数据工程师，材料职责包括平台架构、私有部署、性能、技术评审及上线。朱先坤／张敬轩／赵世杰等实施组负责模块／接口、测试、缺陷及UAT支持、平台运维及准确率监控。 |

姓名按本版保留：“黎新洪”不沿用早期“新红”作为正式中文名；“王竞”与此前会邀“王静”尚未核实为同一人，不能自动合并。材料未提供各责任人的出席或接受职责回执。

### 治理与升级机制（P14）

- 项目日会每天或按需，形式标注现场／远程（意臣），同步进展、下一日计划、卡点及风险；不扩写为所有CTF成员每日参会。输出备忘、问题／风险清单及工作群通报。
- 项目周例会**初定每周五11:00–11:30**，双方核心团队参与，输出项目周报、状态及周计划并邮件发布；该页未写时区，且不代表定期邀请已经建立。不与Sampson个人周报刷新或Vivian周会混同。
- 评审会按阶段触发，审阅业务及技术方案；里程碑会审议阶段成果并形成签批决议；临时会处理卡点、流程细节、口径和技术难点，明确责任人及完成时间。
- L1日常问题由项目组协商处理，材料要求卡点不过夜；L2进度／跨组分歧由双方PM在**24小时内介入协调**，评估影响及纠偏，不是24小时解决保证；L3重大变更／风险交双方Sponsor审核裁决。该机制不改变正式审批权限。

### 需求调研及前三个月计划（P16）

| 材料计划日期 | 内容与参与／接收对象 |
|---|---|
| 10月27—28日 | Yichen发出用户需求清单；本轮仅见计划，尚未核到发出回执。 |
| 10月29日／30日 | Kick-off；次日Anita及Rita反馈清单修改意见。 |
| 11月2—6日 | 每日1—2小时线上访谈，Rita／Anita参与；11月6日首轮总结。 |
| 11月9日 | Yichen向Anita提交首轮总结报告。 |
| 11月9—13日 | 每日1—2小时线下访谈，Anita／Rita参与；11月13日总结报告提交Ivy／Vivian／Anita。 |
| 11月16—20日 | 消化理解；责任方、具体产出及业务参与方式未写明，不再记为暂无安排或空闲周。 |
| 11月23—27日 | 视需要补充线上Q&A，Anita／Rita参与；11月27日提交更新报告至Ivy／Vivian／Anita。 |

**排期差异仍待协调**：10月27日Vivian续会记录Anita团队11月2日当周无法参与，并建议尝试11月9—17日窗口；本PPT却列11月2—6日首轮及11月9—13日次轮，未附业务重新确认回执。因此记为“启动材料计划，需与Anita／Rita、黎新洪及供应商落实”，不直接用新文件覆盖业务可用性。Sampson继续负责预读、关键代表、时长与场次协调；如与PT UAT冲突，沿用Vivian此前的具体优先安排，不推定已解决冲突。

- **2026年11月**：摸清现状、完成业务蓝图框架。部署、权限、责任人及升级路径，数据源和Planning Tool／o9／数据湖／Power BI接口盘点，需求及业务蓝图；成果为需求清单、蓝图框架。
- **2026年12月**：蓝图与方案细化。量价、归因、仿真、版本、RMIP规则，数据模型／字典与接口契约，角色、调整留痕及审批；新增三方系统对接沟通；成果为蓝图及关键方案评审。
- **2027年1月**：验证准备与基线确认。样例口径校验与初步回测，关键接口和链路可行性，验收指标、建设优先级及实施计划；成果为蓝图、验收口径、建设清单确认。上述自然月由v2.5明确，但仍为计划；P10的M2正式蓝图签署节点仍在2月，不能将1月准备／确认成果直接等同M2已签署或提前。

**复用逻辑**：业务范围和指标定义决定需要哪些数据；蓝图把输入、计算、输出、接口及权限写成可验证规则；UAT验证业务能否按这些规则工作，准确率和性能验收再按各自标准取证。技术联通、预测达标、用户签收及合同里程碑应分别跟踪。当前首要跟进是调研清单及业务时间确认、验收口径细则、跨系统依赖和计划批准证据。

本轮仅更新共享记忆，保留原PPT，不表示GitHub、Linear、在线追踪表、日历或定时任务已经同步。

## Elsie跟进清单：用户附件基准更新 2026年10月28日

**最新附件基准**：《CTF_Elsie_Follow_Up_Tracker_Updated as of 1028.xlsx》（`libfile_f989c3eefbcc8191a8916f25c24f0d9b`）。本轮用户要求“吸收记忆”，已只读核对两表逐行内容、日期、状态及汇总公式。它取代此前“6项且EN/CN完全同步”的假设；本轮仅更新共享记忆，不改Excel、在线表或定时任务。

### 最新内容与语言差异

- **CN表**共7项，按用户顺序 **1、2、7、4、5、8、9**；4项未关闭、其中3项P1，3项已完成。Item3库存报告、Item6场景演示、Item10 UAT收尾未出现在CN表，不自动恢复或重新编号。
- **EN表**仍共10项，编号1–10；10项未关闭，其中3项P1。EN保留Item3／6／10，且Item5为P2 In progress、Item8为P2 Pending validation、Item9为P2 Pending confirmation；CN对应5／8／9均为P3低／已完成。不能把两表当作已经同步，也不能在仅要求记忆时自行选择一方覆盖另一方。
- 下一次更新从这份用户附件及其后明确修订出发，尊重每表的手动删改、范围、顺序和状态；需要同步双语时先显式识别上述差异，不能按旧版自动补齐。

| CN Item | 用户最新主题及状态 | 后续沿用的具体含义 |
|---|---|---|
| 1 | RO／PO预算占额缺口；P1高／处理中 | RO审批及预算扣减与ICS RO→ICS PO→O3可见性存在缺口；未转PO／O3的RO缺预计到货日期。建议o9、CTF项目组与业务通过流程和数据治理处理；Elsie需确认预算占额口径、差额主责及无遗漏／重复扣减标准。 |
| 2 | 期初实际成本算法验证；P1高／待确认 | 与Item7周转范围拆开。财务建议以ICC实际期初成本、件数、金重为锚，只估未来流量；请Elsie确认是否成为正式财务要求。附件以A小心意实际成本率27.4%对o9 34.6%，列期初高估约26%／884万元作说明；EN约RMB8.8m为四舍五入。此为附件记录，不能扩写为系统已修正或全样本已验收。 |
| 7 | OTB周转与财务周转口径（加盟批发）；P1高／待确认 | o9合并各店性，财务库存与销售范围不同；CN方案为①并列业务／财务两条周转，②仅保留财务口径，请Elsie选择及定义。EN方案②另强调采购继续用全口径，保留语言详略差异；两方案均不是已批准实现。 |
| 4 | Planning Tool：10万价位段；P2中／待确认 | 总库存外，预算另提供10万以下库存金额及周转目标。Elsie征询市场后与Nana、Zoe确认币种（人民币／本币）、单价基准和边界（吊牌价／成本，10万归哪档）、独立上传或系统拆算。CN删除了原有部分实施扩展描述，后续不擅自补回。 |
| 5 | DSC：海外财务参与安排；P3低／已完成 | CN认为参与安排已由卢傲环落实，Elsie知悉即可。海外材料预计11月中或之前，港澳拟10/29讨论，Zoe提出第二轮数据11/10准备上传。闭项范围是Elsie参与协调事项，不证明全部数据已上传、PM已接受排期或UAT通过。 |
| 8 | 镶嵌其他重分类；P3低／已完成 | Elsie已给口径，无需再决策：镶嵌类—镶嵌其他；铂金／K金类—镶嵌其他。CN按Elsie决策闭项；不据此认定映射已配置或复测完成。 |
| 9 | 业务与财务ASP差异（金价假设）；P3低／已完成 | CN保留黄元凤关于金价不同导致ASP差异的解释，Elsie知悉即可。EN仍保留统一假设与第二轮验证行动。关闭Elsie跟进项不等于该因果假设已验证；此前逻辑表允许覆盖默认财务ASP，统一金价后仍需按实际测试判断。 |

### 日期与增量规则

- 按附件原值保留：Item1／2 Raised Date为10/22，Item4为10/21，Item5／7／8／9为10/23；EN Item3为10/21、Item6为10/26、Item10为10/28。用户已纳入本基准的行不再按旧筛选结果移除，不把这些表内日期自动解释为历史上首次提出日期已经查证。
- 两表Item5 Target Date均为 **2026-11-15**；EN文案注明“暂定11月中”，应保留该用户填写值及暂定性质，不能清空或升格为PM承诺。CN各项Last Updated为10/28；EN Item3／6仍为10/26，其余为10/28。
- 未来独立新增事项仍遵守用户已确认规则：Raised Date晚于2026-10-22（10/23起）；上传时间或Last Updated不作为新增依据。既有事项有新证据则更新原行，保留编号和Raised Date。最新用户明确修订优先，避免历史回填、重复或自动恢复删除内容。
- 会前提纲与会后结论分开。以10/28附件时点看，10/29与Elsie的1:1尚未发生；本附件及此前会前简报均不代表她已作出待确认决定。10/29周会材料亦不证明该1:1已举行；会后按实际记录补决定、责任人、已同意日期与验证证据。

### 固定样式以新附件实物为准

- 保留红色表头 `#CA001B`、九列、冻结前六行及前两列、优先级／状态下拉和条件格式。编号是稳定Item ID，CN非连续编号不重排。
- EN正文Arial 10pt；CN现稿混用Arial与Noto Sans CJK SC 10pt，F13为微软雅黑10pt，不能再笼统认定为全表Arial。
- CN说明C列宽61.3633、方案F列宽60.2695；EN相应38.0898／38.9063。CN行7–13高度依次85.5、163.5、99、111.75、111.75、85.5、85.5pt；EN行7–16依次189.75、280.5、112.5、202.5、189.75、112.5、189.75、111.75、150.75、99pt。后续直接继承此附件的单元格样式与尺寸，不用早先统一Arial／固定行高版覆盖。
- EN Item3的Last Updated为10/26，方案仍写拟10/27演示；这是当前附件内容，不在本轮记忆中自行恢复先前被替换的Actual／overlay文案或将计划写成已发生。

## 跨项目默认学习解读要求 2026年10月20日

2026-10-20 Sampson 跨项目长期输出要求：在完成用户原本要求的正式交付物之外，默认另外同步提供「问题与需求的底层逻辑解读」，让 Sampson 理解前因后果并能迁移方法，不只获得结论或待办。

适用范围：AI Sales Forecast、Planning Tool、DSC、Project Connections、Catch up with Vivian 五个项目，以及以后相关会议纪要、需求/SOW审阅、UAT、数据治理/映射、方案、汇报、每日学习与复盘任务；不局限于 DSC 或某一次会议。

每个实质问题/需求按因果链讲清：业务背景与正常流程 → 本次触发原因/发现的差异 → 相关人员明确表达的关注与目标 → 底层业务、财务或系统原理（必要时含公式、单位、粒度、范围和前提）→ 不处理的影响及跨项目依赖 → 解决方法/应如何判断 → 要确认什么及用什么证据证明解决。

教学方式：先解释基础概念，再给简单数字或具体业务例子，必要时对比现状与期望逻辑；示例标明为教学假设，不能当成周大福实际数据。区分已证实会议事实、合理解释/推断、一般方法与待确认事项，不把推测动机写成发言人真实意图，不把建议写成会议决定。

交付方式：正式纪要/汇报继续遵守原有简洁、管理层视角、语言、篇幅、格式和中英确认顺序；教学解读单独呈现，覆盖全部实质问题并按重要性展开。正式交付为英文时，学习解读默认中文，除非用户另有要求。复杂任务可独立成学习说明；简单修订只给与变更相关的必要解释，不重复长篇背景。当次明确只要某一交付、只改格式或赶时间等要求优先；不因补充解读拖延已授权交付，不强制额外审批。

验收：解释须能回答「数据从哪里来、为什么这样分、公式为什么成立、改了什么会影响什么、怎样证明处理正确」，术语通俗、计算核对、条件保留，帮助 Sampson 自己复述并用于下一次讨论。

执行边界：这是今后工作的默认输出规则，不表示其他项目既有业务事实或状态变化，不重做所有历史文件；记忆/任务/外部载体仅在实际写入成功后报告已同步。

## 五个入口的分工

| Project | 内容与角色边界 |
|---|---|
| 01 AI Sales Forecasting（AISF） | 销售预测、业务调整、版本与系统衔接。Sampson 是 FP&A 与 ICC／供应商之间的 Finance 桥梁。 |
| 02 Planning Tool（PT） | 财务规划、提交与版本管理；Phase 1 和 Phase 2 分开。Vivian 为 PM、Ivy 为 Sponsor；Sampson 当前支持 Phase 1 整合和 UAT 准备。 |
| 03 DSC Project | 供应链与 ICC 主导；当前可见范围主要为 MFP／OTB。Finance 关注数据 I/O 和三系统衔接，不承担 DSC 总体项目管理。 |
| 04 Project Connections | 共享接口、口径、版本、粒度与依赖的关系视图；业务事实回到同一个原对象。 |
| 05 Catch up with Vivian | 会议、管理指示和周报上下文；同一事件的决定落入受影响项目，不另建一套业务事实。 |

## 已核业务快照

- Project Connections／AI SF（12月2日 v121 补充，优先于相应旧简写）：财务目标 T 是纳入业务变更后的最新确认目标；仅换分配基线 B 时保持该 T 并重算 Δ=T−B。Dummy 在 AI 内承接拆分残差、月净零且不传 DSC；新品缺历史的大额周残差为过往异常例子，非 CTF 容差。新洪核 AP 耗时及上一版可用性，AP 是否需要及输入步骤仍待定；总部录区域目标暂不加额外审批不取消管理层批准或 RGM review。本轮 Polished PPT 为一页，6.3→6.4 有箭头、AP→AI 仅 TBC 注记，Step7／Dummy／预算输出旧标签不覆盖下午结论。详见文件首部 v118–v121；以下快照按其原日期保留。

- Planning Tool（12月1日会议当前状态，优先于旧修复/签收描述）：晨会尚未整体UAT签收；7份脚本3份fully fixed为供应商统计，待逐人复测、事实汇总、短regroup及正式签收。上午称库存周转逻辑已修，11点专题再发现Rita纯货品cost与P&L含税金等调整的COGS不同，取P&L加调整或直接上传纯货品COGS两路待Vicky向Elsie确认；Dennis验证仓库单独引用、不重复汇总COGS。12/7日终培训大纲，12/18计划培训，生产/SSO预先验证；12/21、22、29演练，12月最后一周按需定向补训，12/31公告以演练、培训、主数据等就绪为前提。Vivian/Sampson须开用户说明、核各人任务及支援时段，不能以发邮件替代理解。详见v114首节。
- Project Connections（12月1日新增会前回复，优先于旧收题状态）：Novus 11/30 15:56提交11项问题，Dennis确认Andy与本人参会，Issac参加技术相关场次；意臣12/1 00:30交8项、09:07仅改格式，不重复计数。合计19条供应商提问记录含重叠主题，尚待讨论。重点为周度数据转自然月、Adaptive扁平导入与Novus提出的50万行约束、维度/指标、业务差额与技术全量/增量、审批触发和版本、Level/ETL、AP→AI输入及10.3回传必要性、PBI/Data Lake/gateway与tenant。技术架构前提待ICC核实，10.3未取消，Gate2未结项；12/2汇总分享仍待执行证据。详见v112首节。
- Project Connections（11月26日当前口径，优先于下方旧快照）：Sampson已外发Warm-up总结及两份PPT，三家确认12/3、12/8可参加；两场14:00–18:00内部占位邀请已发，地点列Teams＋15楼传喜，供应商待名单确认后加入。11/27由Harry／Dennis／Hanhui交名单，11/30交问题／需求／修订和每议题两小时时长反馈，12/2向CTF及三家统一分享汇总。ICC牵头周边系统与IT架构，黎新洪对接PBI及Lucanet／SAP，Harry＝杨海愿汇总架构图。PT按货类、不下钻SKU；图示集成及What-if属二期；AI SF与PT独立What-if，仅Sonia／Kent批准最终版回AI拆店并传o9，Gate1退回仅PT调整。Gate2分工及图上10.2／对账／财务联动TBC继续开放。完整议程、责任和历史口径澄清见本文件v98首节。
- 11月25日书面补证：Ivy的两封周会议程分别发于11月20日及24日，对应11月24日／12月1日周会。12月1日重点为UAT进展及签收、培训资料／数据／用户可参加性、Novus对9+3F Dry Run的支持、全部模板填齐、伍琦团队CAPEX最终建议及上线沟通；>100K在9+3F资料未妥善准备时可用明确标识的模拟值，不能扩大至全部数据。12月21／22／29在邮件仍带问号，资源与出席需核，既有11月24日会议工作排期保留。新增数据流邮件及图对应11月20日意臣首稿，属同源补证，不是新架构批准；DSC目标来源及库存／OTB回传仍未闭环。详见本文件本轮两节。
- Project Connections（11月21日核对）。11月20日Sampson已将本次英文会前PPT随邮件发给三家供应商，通知11月25日一小时线上Q&A，并请三方最迟于11月25日确认12月3日及8日两场的出席情况、报参会人。11月25日具体时段、正式日历邀请及各家回复待核。Vivian要求排期时核Ivy、Elsie和ICC关键同事的空档。邮件主题、正文与附件PPT均列12月3日／8日，PPT拟两天下午14:00–18:00。外发邮件内嵌中文截图仍写12月10日，需澄清。两场的四项议题为流程与I/O、粒度与主数据、版本控制与发布、耗时与并行过渡，均待供应商确认。首轮前原拟11月30日由Sampson、Xin Hong、孙方雨内部梳理需求，两轮间原拟12月4日或7日复盘。Ivy尽量参加首轮，复盘视档期。Finance Tech与赵秋红／Xin Hong先对齐议题和时间表，再向管理层汇报。AI SF负责预测和门店目标，Finance负责调整与滚测，DSC负责商品组合及执行规划。Bottom-up调整的输入层级与剩余分配、AI／BI汇总、ICS与数据湖等实际路径、财历、版本及错期方案仍待三方核对。SF002仍待三方对齐、签认流程图和共用数据字典。首里程碑Finance＋ICC签收及付款另核，Andy报价、工时单与ICC商业安排见历史专节。详见11月21日会前材料及11月16–20日筹备记录。
- AISF：12月11日内地SSG专题已举行。按原行号开关日期和各期间末日筛同店，两期用同一批店；1814对应原行号1810，取2018-05-08作开业日，跨号销售及有效期仍待核。11月26日Ivy确认1月21日不能作为Finance蓝图签核日，1月预审、春节后首周拟详审；供应商须备原型、跟踪差异及安排开发期短演示。准确率会待三方集成会和模型初验后重约。翻新原店、快闪、复业须分别处理，驱动因素及折扣状态见11月26日规则与排期专节。11月19日销售与折扣专题已取得会后纪要。门店×商品中模×日汇总支持综合折扣，逐笔实际优惠须核原POC销售行；促销规则资格与实际成交分开，积分、批发价率、牌价及折扣分别核，F99逐笔匹配待查。11月24日15:00–16:00版本及11月27日15:00–16:30 What-if会邀已发。意臣11月23日下班前交版本流程初稿，另备What-if指南，Anita／Rita备管理层实例，均待回执。11月19日新增三项证据：11月17日双周会记录调研完成2／8周、11月下旬阶段汇报、须解释单因子预测和准确率、首笔费用待计划签收。11月18日工程专题已举行；工程系统自2024年10月起较完整使用，黎新洪协调早期线下台账，实际营业与铺位覆盖待验证。11月19日明确Vivian／Sampson牵头FP&A需求及议题，先看Demo再签蓝图，1月汇报与2月底／3月初个人签收预期分开，正式计划待校准。FY28讨论约1 million条件预算，按期可评估港澳、必要时转CR，币种与批准待确认。业务希望应用可选Trendline及Adjustment支持RMIP，保留Top-down／Bottom-up方案比较。首笔付款状态待核。详见11月19日专节。据11月18日导出，调研阶段汇报改拟11月23日由意臣主讲一小时，新会邀待核。Ivy拟于11月20日另议翻新测算，竞品数据另列专题，详见本文件首节。11月18日已收到FY27 6+6工程翻新增量样表。按施工期损失、临时位补回、复业后增量三项测算RSV净影响。548条为计划测算范围，例表按计划季度归装修影响，后增量按所列月份计算，混合FY27部分实际同比差、FY26同期×假设增幅及少量手填。起算月、源行号历史匹配及临时位实际还有待核。7+5计划、工程历史和逐日事实标签仍待取，详见11月18日专节。11月17日新增：新系列与iStore专题均已收到供应商中英会后纪要、待业务审阅。新品商品年度目标与Finance独立测算分开，先核铺货／发单再调整；发单不等于销量，万相净增量比较需含新品及相关旧系列，ASP受mix影响，爬坡／蚕食无固定通用参数。当前Finance只重点测算标志性系列不缩减AI全Collection输出；两套测算表及供货历史仍待取。iStore书面明确加盟↔直营时ref_branch_code变、装修不变，不能当跨性质永久标识，原行号／根行号映射仍待核；数据湖日更／标准API已有的说明不等于项目接入完成。经纬度、双类客流及标签覆盖待核，会员推荐不等于销量承接、约60%仍未验证，山姆自提柜归属待查。历史门店事件与未来BD计划分开，先评估Finance表不等于批准长期Excel链路；11月18日工程专题后续状态见11月19日专节。八项待办见新增专节，英文营销误贴／净增量遗漏已标。 以下保留此前已核事实与时点。11月16日傍晚门店BP专题已举行，已审批新店由Finance参与BD上会前测算，原行号仅指同经营性质最早号、跨性质会变；传承合并是历史多号合一，根行号仍待核。翻新按计划完工和典型工期估损失、加回临时柜并计复业增量；临时柜沿用原店号且状态正常，比例未实证。BD据称已有至FY30未来翻新计划、历史向工程另取；11月18日工程专题及iStore对接已口头安排，数据未核齐。财务销售等级须与COO ABCD配货等级拉通，含CTF Select的7+5更新开店表待取，供应商英文三线扩写按原话四／五线纠正。晚间Ivy明确Finance主动管理统一timeline、议题及摘要，周初与赵秋红／Xin Hong预审；供应商仍可发会邀。首里程碑invoice口述已到但计划仍改，签收／付款待核、Finance＋ICC共同确认；1月15日蓝图硬日期未同意，预计1月仍非批准基线。Trendline与人工Top-down／Bottom-up目标分开，年度／月度门店目标仍可能要拆周／货类，未批准两套方案或取消AI／PT接口。11月17日完整deck待预审，已见vendor中文草稿，Sampson页面已准备并获Vivian看过的口头证据。详见本轮两场讨论及纪要复核；以下保留较早时点记录。11月16日上午准确率内部讨论新增：子品牌及重点系列独立KPI仍TBC，保留预测输出；大／小类考核主次及节庆／周末单独KPI待管理层确认。Consistency明确为同一目标期间跨版本稳定性、需看总量变化，公式／阈值未定；金价10%／按日及豁免未获确认。港澳海外、电商、日级预测与集成增强为AI SF二期候选；100K继续一期且价格／币种定义仍待对齐，REV／NGP不改为独立模型，电商先核逐平台取数，AI／PT举措与What-if分工待对齐。详见11月16日准确率专节。11月16日新增：11月17日12:00管理层会议按会中安排准备，Xin Hong统筹约4—5页、赵秋红提供两周调研进展一页、Sampson提供英文三系统页，Vivian讲三系统，其余Xin Hong讲。甘特图状态与描述待赵秋红刷新复核；11月20日周会与阶段成果汇报合并，下周What-if及Version Control需Ivy参加，Sampson协调时间并提前一天提醒。下周周会拟11月27日、避开Vivian中午。三方会最新为拟12月3／8日、11月30日内部对齐及12月4／7日recap，均未形成全体确认／签收；见本次专节。 以下保留已核业务内容与历史状态。11月13日下午营销BP访谈已举行，补齐活动计划、分类Mapping、折扣测算、日标与周刷新、收入口径讨论。首轮AI Trend Forecast按市场需求、不以库存封顶，回目标／DSC配货环节再考虑库存；历史缺货还原与Ground Truth仍待ICC／供应商核。截图折扣率为成交／牌价比例，区别优惠幅度，RSV权重汇总公式需原表复核；积分膨胀已含Actual RSV，BI未单列，防重复扣减。未来营销最终计划常晚于滚测，使用当时可得版本；当前折扣预测未逐大区／店估活动组合。直营REV取零售营业额、NGP取零售加批发毛利；加盟取批发部分且寄售／批发收入时点不同。国际金价指导≠挂牌价，未来Assumption入口不默认Excel，海外币种仅蓝图预留。供应商承诺11月16日上午交详细数据需求／疑问／协调清单，拟17日前后出As-Is图；门店BP及新品访谈待落实，样表经Rita共享尚无完成回执。11月20日阶段汇报、初稿待审核、三供应商签收前置继续有效。以下保留此前各时点状态，库存方向及营销访谈以本次下午原始证据为准。11月13日最新进度仍为As-Is／I-O／人工规则初稿已完成待审核，11月20日作调研阶段汇报；未来需求与库存约束、门店输出颗粒度／建模路径继续待对齐。补吸收11月12日Meeting 7：新店按BD及相似店参照并随计划滚动，次新店须分开全年化、爬坡与季节性；人工先RSV再倒推Qty，业务期望AI预测Qty及ASP再得RSV，供应商Qty→ASP串联不能作公式。整体正常月约5%偏差不代表单店验收。转营换号沿用原店历史并迁移经营属性，不能视作新店；业务已反馈历史／当前价格逐件可查，批量抽取仍待解决。AI须承接PT Phase 2未就绪或故障时备用调整，正常单一入口及恢复补全、版本责任仍需三方确认，SF002前置未关闭。详见11月12日转写及供应商交叉复核专节；以下保留此前状态记录。**11月11日供应商会后稿复核**：赵秋红21:12发出英文纪要及中文附件供审阅，独立DOCX与内嵌附件为同一文件；13项待确认、8项行动均未签收。供应商同店“上财年同期”表述须按原话完整财年及翻新不取消资格纠正；7／30天事件识别与时长假设用途分开。库存Must与营销激励／员工激励偏Nice仅Anita建议，不直接替换成加盟商激励。高珠已书面采用挂牌价，但英文新增RMB须确认，SF001的ASP／Listing Price及跨系统币种差异仍未关。数字化输入方案、Store Day、临时营业及vendor先拟同店规则问题邮件继续跟进。详见会后稿复核专节；其他最新事实及三供应商筹备安排保持有效。**11月11日最新讨论**：Ivy已实际参与，要求按建模场景说明未开业、短历史、成熟及翻新店的预测处理，允许AI与规则结合；参照店、贝叶斯更新、迁移门槛及翻新系数仍是候选。财务同店按上一完整财年开满判断，翻新不取消资格；须复用ICC／PBI完整规则，与模型分组分开。Driver须补历史／未来来源、数字化输入、粒度及RSV／Qty／ASP等影响，按月金价路径是明确要求；大量人工信息如何入系统仍为重大遗留。新店BD测算12个月与滚测截至财年末分开；翻新临时售卖及Store Day待门店专题。高珠本次明确按Listing Price>10万元、价带可组合，与11月9日SF001已售ASP>100K书面需求须对齐，不能静默改PT／DSC。Anita提出库存Must、营销激励／员工激励偏Nice，尚未变成最终范围或预测硬约束。18个月逐场景适用、准确率／未来Discount、模型参数、Driver配置及三系统I/O继续待决；本次不满足SF002集成签收前置。详见11月11日专节。**此前快照与历史状态，按11月11日新证据修正使用**：**11月10日最新调研更新**：月度与季度同套表但不拆门店目标；财务滚测自2025年起且可跳cycle，历史各时点计划快照留存待核，门店数量底稿另按月更新。FY28预算目前方向为门店向上汇总，旧年度top-down仅属历史。关店日期原表有到天记录，空白样本原因待核；翻新起止及Mono历史重述仍待查。季度滚测下一季度目标拆日用于考核／日报；营销先给日金额，Frank反算ratio后分配，加盟批发周末零收入特征属REV而非RSV。目标分摊与AI预测分开，middle-out仅候选；must／nice是Driver分类，POC未来实际Discount的时点可得性需核。Rita自报已填已知assumptions，未证明清单齐全；Frank承接daily ratio样表，vendor须提前发11月11日问题。详见本文件11月10日编制调研专节。**此前背景与历史状态，按上述新证据修正使用**：11月10日导出补录Ivy11月9日将门店Trendline讨论清单收敛为六类：现有店、开业不足xx月、未开业、翻新重开、关店、经营模式转换；xx月、重叠优先级及算法未定。赵秋红11月9日22:53已承接周三Driver议题并自报上周整理清单，尚无清单实物或逐项业务签收。11月9日Ivy书面要求完整Driver按系统填充／人工收集／假设梳理，人工资料须数字化进入AI、不得依赖FP&A Excel上传，并与历史Actual共同生成Trendline；拟参加11月11日10:00—11:00讨论。Week 1汇总八项输出仍为供应商初稿／待办自报，非需求签收；AI driver／PT adjustment／historical tag逐项TBD继续有效。11月9日准确率专题先定维度再提阈值，新增区域×店属性和同店汇总、重点小类及其他、100K价带；孙永琨会后重开子品牌总量及Top系列KPI提案。拟11月11日讨论维度完整性、时间窗、回测举措／Judgment及Discount，阈值和方法未最终签收；准确率Q25与mix偏差Q75、考核点组合及分位数／75%达标边界须明确，详见本文件首节。11月3日首次及11月5日第三次财务需求调研已举行。11月5日22:36供应商会后英文摘要及中文纪要已发，单独Word与内嵌附件同源；其AI baseline／PT假设概括不能覆盖Sampson11月4日逐项TBD更正，未构成需求签收。五场景仍为Budget、Quarterly、Monthly Rolling、每周日未来13周Outlook及What-if，以Budget为基础设计To-Be；转写13周／供应商邮件33周差异待核。11月5日补充：年度先有集团目标，季度依最新业务滚出再与地区确认；现行月度同套表但通常不逐区review或拆门店目标。集团金价现按月预测至财年末，不能推定已有未来18个月完整路径，也不改变约18个月／78周能力；历史3—5年仅讨论范围。开关店日期有记录、翻新系统无而手工台账待收集核年份、特殊临停缺标签；供应商／ICC先分析、Finance验证，非要求财务逐店逐日全补。Rita／Finance于11月10日例会前先交初版已知清单，与原转写上午／中午安排衔接；现成样表先共享，非届时完整资料定稿；供应商提前发11月6日周会材料及下一场问题。新店潜力、关店承接、举措多维拆分及货类mix为改进诉求，比例和距离均为示例。AI预测RSV、REV按经营模式衍生；样表含NGP不自动扩大AI责任。Flex不完全等于Dummy Store，Channel是真实非四区销售；Mono并区日期及分析tag待确认，不能据此删除系列输出。11月4日Sampson已发更正继续有效：AI drivers／PT adjustments／historical tags逐项确认，表中Y仅调查期望；五类版本由Yichen提出、Finance确认。PT P2粒度尚在设计，错期须数字化备用路径，不视Excel上传调整为已接受过渡；月周勾稽、BI目标自动发布、基线重跑与下游版本依赖待设计。供应商答复全部有标签系列可输出，模型待回测；同店完整财年原则与月末同店清单口径须细化。SF001继续跟进；SF002仍要求三供应商会议已举行且集成达成一致后方可签收。11月5日拟12月初对齐I/O，日期未定，本场财务访谈不满足前置条件。10月30日两个月调研计划持续推进；v2.5 M2计划2027年2月、M4验收／上线8月、M5陪跑验收11月未由本次改变；合同签署通报与正本核验仍分开。11月6日周报另计划11月10—13日第5—8场调研、10—11日与Ivy／Li Xinhong／Sun Fangyu对齐三方会议议题和准备计划，实际执行待证据。详见供应商会后稿差异、11月5日转写增量、11月3—4日更正及历史计划。
- PT：11月25日澄清Department为预算管理归集、Cost Center为具体归属；11月26日Dennis问配置。内地IT／Office／PSC CAPEX首批18条，C编码／D名称，B仅模板适用分组，Store不设Department；核已有成员后增量配置，未导入，详见11月26日专节。11月24日Vivian已发Dry Run范围草案请Dennis确认；核心提交／合并／锁版及Karen报表拟纳入，Signature Collection仍为Proposed；A&P／专业费明细及CAPEX属Best Effort，100K分段列本轮范围外。Store CAPEX优先评估，若线上不可行由Ivy选线下或CAPEX单独并行，未获确认，未改变演练及上线时间。详见11月24日专节。11月21日Vivian会后邮件确认已有测试人回填；尚未完成者须于11月23日中午前提交Pass／Not Pass、Issue Log及反馈。已开始回填不代表全项通过或正式UAT签收；11月17日空脚本只作历史快照。详见11月21日专节。11月18日导出补录11月16日新测试人预演及Topline权限、后台SG&A分母、香港金箱库存分类和周转COGS待核事项，见本文件首节。11月17日09:15 Vivian已邮件签收开发及报表页面的Model Building里程碑；UAT签收、缺陷关闭和上线审批仍独立待证。Sampson11:04已发18—19日脚本／分工及当日访问检查要求，Dennis11:14已发9个测试账号说明，仅限开发／测试环境，不能视为全员登录验证或生产权限就绪。六份脚本共154执行行，实际结果／反馈仍全空；按本次指南校正月度SSSG→001 Store Planning、Signature Collection RSV→018 Signature Collection，其他E2E范围、HOF／库存调整、导入误指及算法待核，详见11月17日专节。以下保留此前记录，开发／报表阶段签收以本次正式邮件为准。11月16日CAPEX UAT已完成部分导入、修改、覆盖、筛选、审计及全版锁定等操作演练；门店工程复杂拆分一期先线下拆好上传，Dennis调整相关逻辑。IT OPEX期间摊销需补逻辑，固定付款自动化保留范围另与业务确认。Monthly phasing／版本比较待调整及复测；CN／HKMO市场权限为配置方向，整版锁不代替市场隔离测试；测试人补结果，未就绪项留空标色。未收到回填脚本，不认定19项全部通过或签收，见11月16日CAPEX专节。11月16日新增FY27 7+5F v9底稿，已见Total／CN／HKM／ID的ASP >100K与<100K区块；未来五个月及比较版本主要损益数据尚不能据本副本视为齐套，币种、100K边界、分段成本／数量及错误缓存待核。仅补充源资料，不替换6+6 UAT方向或推进映射／上传／签收状态，详见本次底稿专节。11月13日已收到并核对六份UAT执行脚本，Topline44／P&L35／Inventory-OTB23／BS-CF18／Consolidation-NOP至NP19／Expense15，共154执行行（非独立需求总数），结果反馈全空；操作和拟分工更具体，但编号重编、E2E仅East／4货类抽样、锁版／市场权限、费用导入模式及CAPEX误映射、BS实际／预测边界等仍待对齐。NOP复制值、Office Connect刷新与FY26全量测速属待执行路径；v2.1需求基线、11月12日完整E2E指导、Phase 1线下重提及0／0／3门槛保持，详见本轮专节。11月12日上午regroup原邮件已有CAPEX测试反馈，三周UAT拟次周开始；当时Vivian最终审阅拟当周末前签收，后于11月17日正式邮件签收Model Building，不能反推当周末已完成。FY26 BS／CF已送Novus用于上传（非上传完成），P&L／Inventory拟11月13日前送；圣诞两周支援名单待定，拟12月18日后以9+3在21日当周dry run，11月20日regroup后判断是否需上线后parallel run，详见11月13日吸收专节。11月12日Vivian进一步指导：UAT拟用现有6+6的约三个月数据，E2E倾向保留全地区／全货类，分别测试CN／HK抵销及Collection、门店、完整P&L勾稽；单功能可抽样。FY26不足时先做版本比较，SSSG可用dummy测公式，但上线前仍须真实历史及当期／基期资料。Sampson向Dennis取上传模板、核成品／店铺／仓库／集团库存输入位置、提醒原币基本单位上传；CN Backoffice／Mono历史重述、HK回收金重分类及HOF／SCM抵销仍待业务确认，未新增UAT通过或签收证据，详见11月12日专节。11月9日补收10月22日账户结构快照及未标生效日的模板维度设计，作为历史计算／分类参考；旧CF自动realignment、A&P待映射字段及旧Group Backoffice图不覆盖v2.1手工调整和11月5日新增要求，当前配置／修复／签收仍待证据，详见《账户结构与模板维度参考》节。当前场景工作基线为11月6日中英文v2.1：80条功能、7条Ivy脚本要求、13条E2E、18条业务场景，12名测试人。Phase 1各模板独立上传，COGS及NOP至NP、金价对已上传Topline／库存／CF的业务影响在线下计算后重提；FX折算、比率／KPI、倒挤和原料金估值按已配置公式计算。新增管理员共用主数据、假设变化通知能力核实、100K ASP补充信息、界面简体中文、区域子合并及金价重提方向；HJ／eCom／HOF分别汇总、下钻及导出继续验证。集团合并≤1分钟、管理层下载可用后签收；OTB案例、NOP基线刷新、DSO／DPO／DII、通知能力、100K定义及导入语义仍待核，Lucanet来源覆盖另列后续待核。新版为测试预期，非实现或通过证明；旧稿和旧场次保留历史。11月3日管理层会已对齐五项上线条件、每场景通过标准及0／0／3门槛；上线前须完成培训、20个license分配、授权及SSO测试。目标仍12月21日，由Vivian／Ivy确认就绪、Vivian汇总并向Karen／Patrick申请邮件签核，无须另开签核会；实际达标及签核尚待证据。全模块Demo签收原为11月2日所在周目标；11月5日Dennis请求开发／报表签收后，Vivian要求先加A&P Campaign、Special Event及Group Backoffice Level，申请11月9日复核／回复；11月12日原邮件新增Vivian拟当周末前签收的目标；11月17日已取得Model Building正式签收邮件，逐项修改／复测记录另待核。Novus／Vivian于11月18日现场UAT前与Ivy及测试人确认场景；Phase 2设计前须跨职能对齐流程、drivers、输入责任及人与AI SF／o9分工，结构变更可能需CR。11月2日报表邮件另明确Sampson协调Excel方案及时间表、Dennis完善导出、Frank制作Scorecard并向Yetta演示，P&L两种导出／链接方案待Dennis／Yetta确认；月度BS／CF样例由Jay评估，BS全年列不得累加月末余额。11月2日Sampson已发出UAT会后五项要点；签收前须验证系统输出能有效用于管理层评审，早期安排为Dennis11月3—4日初稿及Sampson11月6日反馈；最新v2.1要求测试人11月11日前交补充场景，周报列11月11—13日准备P&L脚本，均无完成回执。CAPEX按付款批次覆盖调整、零值允许／负数拦截、Inventory及Collection负差额高亮等为待验证要求。用户明确要求将低优先级Sandbox基线加独立调整额需求纳入Phase 2候选清单P2-013，非Phase 1上线前提，未批准开发；具体规则及责任见首节。此前10月19—20日与Novus预讨论UAT，Dennis基于Sampson初稿完善主题清单；Novus确认排期后，Vivian已于10月23日向测试人发出UAT时间及角色通知，18—19日具体场次按该新通知、地点香港KC office 24/F；10月27日Vivian反馈要求取消10月23日UAT提案的扣分机制，改为Critical／High／Low三级，Critical和High未关闭均不得上线，修复后须复测；已收到英文v8.1工作簿，其三条规则及公式原为每模块Critical＝0、High＝0、Low≤2，续会要求的示例和现场场景亦已补入；10月29日最新CAPEX中英清单已整合19项（新增区11项），会上验收口径要求改为每模块Low≤3，并澄清未经授权修改与获授权可追踪修改的区别，待更新验收工作簿及与Dennis对齐。本批UAT台账与测试确认仍为空，UAT签收、上线签核及实际测试结果待证据；Model Building已于11月17日另获签收。暂时关闭和不计入类别的统计边界须保留，不能仅凭汇总0认定全数已修复。11月17日10:00—11:00线上培训已在通知明确，Sampson答应协助参加；18日上午同时列入Topline（ID）及Expense Templates（HQ），人员冲突和下午am／pm笔误待核。10月27日记录Vivian表示P&L输入页已签收；11月3日要求当周全模块Demo签收，当前执行须结合11月5日客户前置修改及复核请求，不能将历史P&L局部签收扩为全阶段签收。Phase 2数据来源梳理获认可，按Actual／Forecast分开、P&L优先并涵盖BS／CF。通知已发，正式日历邀请、预测测试版本、敏感Actual数据及Level层级仍待落实；Dennis10月22日已列七类待确认维度，选项、导入时新增权限及配置待业务确认。11月12日会后邮件已记录CAPEX UAT反馈，具体日期保留原议程11月10日与正文“昨日”的差异，未证明全项通过；v3状态材料的五项上线准备及0／0／3门槛已在11月3日会议达成共识，九主题与工作簿六模块映射、例外边界及旧公式更新仍待统一。12月18日培训、21日目标上线、30日复训及2027年1月5—8日Topline仍按计划准备；11月4日会后邮件另明确从1月4日所在周开始FY28提交，未取代具体模块日期，实际完成及正式上线签核待证据。CF的10月23日K列修订后新增11月2日要求：Dennis对齐B／E／F名称，Sampson复核再推进签收；期初拆为上月期末与Currency realignment，首个Forecast月以正／负调整衔接Actual／Forecast汇率差，Dennis配置、Vivian审阅；11月6日v2.1明确Currency realignment为手工录入、其余月份为0，实际配置及改FX后的效果仍须测试；库存价带按10月27日邮件由200k更新为100k，历史Actual需重提，预算采用新分段，滚测适用范围待FP&A确认；Actual overlay的cut-off及实际数未更新处理待Dennis／FP&A在端到端UAT验证。10月21日其他报表修改及语言UAT未结项继续保留；Dennis10月22日已确认Cost Center在Sampson协助下导入Workday Adaptive，映射／Parent全量正确性、红色行处理及业务签收仍待验证。已另收到CN预算主体316项和SAP成本中心1,101项来源；范围、Parent及失效／停用处理待确认，不能推定本轮两文件已全部导入。Vivian10月28日提出FY26表示财政年、2026表示自然年，季度／半年改为1Q-FY26／1H-FY26，月份保留04-2025；配置与复核尚无完成回执。10月27日CFO Scorecard邮件要求Aaron／Vivian统一预算版本命名、Dennis配合、Sampson检查易懂性；Vivian／Dennis验证S1版本复制及局部修改、S2仅改FX及旧版回用；Phase 2国际多币种与Constant Currency为准备方向，规则、测试及实施均未视为完成。Phase 1不含外部集成，Phase 2最早2027年4月1日启动且仍有批准前提。
- DSC：12月15日16:14 安琪已发双语字段表待确认：1215 版 L 英文、M 简中，409 个位置均有值。财务字段以财务建议为主，商品字段以 Caroline 建议为主。重点复核目标覆盖与期末周转、加盟批发范围、计价方法及金重单位。以下为此前记录。12月15日财务命名会已开：营业收入统一Revenue；次新店按上财年新开；成品期末取黄金净重。期末周转用Turnover，周×7为天，目标覆盖保留Target WOC。财务界面先隐藏ASP／RSV CoC。简中无修改沿用现名；安琪待发清稿并同步Caroline，牌面价英文待数据治理核实。以下保留历史记录。12月14日字段答疑已举行：CoC比上一期，Last RF比上版；市场年度和滚测目标分列，92行为o9按建议OTB计算的滚动周转，102为对应周数。自然月末与计划月末仍有差异。安琪先改M，财务拟当日下班前回传英文复核与简中名，15日拟与商品及Elsie协调L／M。次新店英文、WOC／Turnover及重量范围待核。以下为此前记录。12月11日Finance字段表两份内容一致：409个字段位置、242种原名，四人反馈覆盖52行；I／K含局部红字共8行，另见沈娜10格问题。12月14日拟向o9澄清CoC、集团／市场、年度／滚测及周转与覆盖等口径，再定共用字段英文名。UI／Excel币种显示差异另跟ADO 1042711。12月10日MFP运营周会：港澳海外MFP已测完，黄元凤的OTB逻辑测试拟12月15日收尾，期初库存未入数、库存验证和签收另核。FY27试运当前为8+4，年度数据预计12月11日起可查；Current零售周与整自然月滚测的衔接待核。o9口头确认自然月末预计库存可做，跨月流量算法和可复核样例待交。财务库存目标拟按MFP目标COGS拆系列／渠道，同月各周沿用月末目标；港澳海外FY27线上线下暂按比例拆，含加盟批发的OTB目标须标注，财务结果保留剔除口径。共用字段由孙方雨和Sampson等核对；原料OTB不在当前试运，AP／DP及审核发单流程待拉通。详见12月10日运营周会专节。以下保留12月4日PMO及更早快照。12月4日任波PMO通报：MFP／OTB Rel 1 UAT里程碑报已完成；港澳／海外财务目标已上传、MFP已测完，OTB仍在测试成本法及剔除加盟批发库存后的期末库存与周转，未见全市场签收或正式投产回执。成本价法已完成UAT配置、与牌面价法并行展示，拟用1至2个月实际业务数据比较后再定口径和切换；拟新增财务期末库存目标成本，与周转天数并行，WOC保留供后续MEIO，系列拆分待确认。AP开发配置80%，拟12月17日启动UAT；DP开发配置完成、UAT进度5%，12月2日已开培训及UAT；集成配置／开发完成，2027年1月初拟跨模块测试。12月3日三方讨论已启动并对齐总体流程方向，细项仍待核；12月7日拟交流Supply Chain Excellence，8日续谈三方版本／接口／节奏，10日拟SteerCo汇报。详见12月4日PMO专节。11月27日周会保留62条关闭／5条WIP／4条ADO及4月末EOH差异收敛证据；12月3日回测截图与本期方法比较分别留存。以下为此前截点及待办，最新状态优先按上述来源。11月23日任波PMO通报（截至11月20日）：MFP／OTB UAT进度95%、AP开发配置40%、DP开发配置80%、集成配置／开发95%，均绿灯；进度均非通过或签收。回测差异及结果可靠性确认仍是UAT验收和试运行前提。目标仍为11月底推进Rel 1核心能力切换，12月进入试运行；并非Dashboard全部上线，商品视角OTB与财务OTB打和待AP／DP上线后的Rel 2。AP拟12月中旬启动UAT；DP推进SIT、UI Review及测试准备，已报促销因子、多轮历史回测与国家至门店拆分部署，拟12月中旬统一比较智能／统计预测并验证门店拆分。三系统12月3日起按已对齐的高层边界细化I/O、责任、状态及版本，不扩Scope；集成会议确认和接口签认另核。已与Supply Chain Excellence建立联系，PMO下次通报拟12月4日。详见本轮PMO专节。以下11月20日周会及此前材料为细项证据和历史快照。11月20日Ying Zhang会后纪要及同源14页PPT：Back test已看到库存／销售成本及周转差异，o9、Priscilla、沈娜拟在11月23日所在周逐表核查期初、成本率、期间天数及过程，邮件确认后再推进UAT完成确认；未见通过或签收。财务实际用自然月，o9沿用计划月目标映射，加提示并观察两种期末对周转及OTB的影响。增加成本价法与牌面价法并行，历史业务倾向实际成本、未来方法待验证；保留含加盟批发需求的原计划逻辑，独立Reporting BOH排除加盟商自有库存、由其推导EOH，Reporting RSV取Total不扣批发，仍须验证权属、流量及周转单位。港澳／海外拟11月23日开测、27日结束，待环境清理、数据准备和关键用户通知；P12的11月23日—12月1日仅为切换活动窗口。ID电子商务区保留国家线上、原国家eCom并线下；内地DF合并MONO的历史及计划，泰国TR／FR仍待ICS和业务确认。UI部分方案或Workaround可接受，周转天／月待用户确认、币种符号配置状态邮件／PPT不一，四项UI不是新全量台账。未见11月13日签收、11月19日Go／No-Go结果或11月30日切换正式决定。详见11月20日周会专节。以下为此前完整快照及仍适用的背景；与本次直接来源有差异时，按上述增量分项更新。11月10日已收任波的第六次SteerCo会后摘要及26页PPT，确认11月4日会议已举行，明确FY28 MFP／OTB应用、AP／DP需求清单／Paper Model／配置／UAT一致性、26周DP及Central WOC业务验证、三系统过渡及Weave检视方向；第七次计划12月10日。详见第六次SteerCo专节。11月10日导出补录Elsie11月9日要求签收前完成4—9月库存／OTB历史Back test，Sampson协调沈娜、Priscilla与o9，目标赶在11月13日前；3%／5%仅为示例；11月20日已见差异但未见正式容差或验收。港澳／海外须明确剩余测试与计划，供11月19日Go／No-Go范围判断；演示与回测不互相替代，也没有批准延期或范围豁免。以下完整问题清单仍以已核11月5日MFP／OTB周会为准：报71项问题，Closed 47、WIP 11、Pending Confirmation 7、ADO 4、Pending Discussion 2，未关24项（含6项P2）；79行脚本汇总78通过、1项财务目标上传不一致未通过，不等于全市场UAT签收。11月5日原计划为11月6日阶段性确认、11月13日Sign-off、11月19日Go／No-Go、11月27日准备完成、11月30日切换；两项P2上传问题已列12月30日／预计月底平台升级后解决，与既有P1／P2上线前关闭要求冲突，无获批豁免或改期。HKM／ID模板预计11月9日所在周中段提供，CN单独或与港澳海外分批验收的范围及量化标准待Elsie／管理层决定；原Finance→MFP→OTB联合演示仍未见举行证据。7项Pending Confirmation须用户验证，其中市场／区域筛选与Subtotal不兼容，财务目标清空按钮从旧Closed变为待确认，仍按本月及未来月份目标处理。汇率切换仅由o9称方案确定、待配置，未给客户批准或完整技术方案；RO／PO仍P2 WIP、拟上线前解决。Release 1继续覆盖MFP年度／滚动、成品OTB年度预算及财务视角滚动，原料OTB及商品视角／最终OTB仍不在本期范围。11月2日财务对加盟库存机械二次扣减及周转分母扣批发销售提出质疑，11月5日供应商重申扣减未解释冲突，沈娜／Sampson跟进、Elsie确认仍待完成；牌面价与成本价差异分析现要求覆盖所有黄金类及无系列数据，此前由黄元凤协同o9；11月20日虽已见差异截图，仍缺全量逐项复算和未来方法批准。ASP先计划再推数量、集团预测金价暂由Rita按月上传同月各周相同的方向保留；港澳海外模板补ASP及财务目标导入范围尚无完成回执。币种方向为CN CNY、港澳海外HKD、集团HKD，完整权限及技术规则仍待确认。10月29日邮件44／Excel47及10月22日统计差异留作历史，不因新汇总一致而抹去；截至10月23日AP设计90%、DP开发29%、集成开发90%仅为PMO历史快照；11月4日SteerCo材料报AP／DP详设基本完成并进入配置，配置开发完成目标更新为12月中旬，并再次列示2027年1月31日上线计划。但P4另列预期2月1日，MFP的11月30日与P4／P7图示12月10日也有冲突，均待澄清且不构成获批延期；旧“12月可用”不是完成证据。财务目标手工上传仍属过渡，PT未来集成范围及日期待定。11月6日周报记录4日已向Elsie同步，后续跟进RO／PO与军爷讨论、o9按F类全量重算金额及比例，财务周转先与Sun Fangyu对齐后提交o9；这些是跟进安排，未替代全部黄金／无系列分析及上传P2、海外签收等未决。详见11月5日新增、11月2日六项要求及此前来源，保留10月28日Elsie双语状态边界。
- Vivian工作重点：11月17日双周会纪要列Vivian发送业务功能／流程图、约三方会，与黎新洪准备12月双周汇报。11月19日管理要求由Vivian／Sampson牵头FP&A需求与关键人排期，核首笔费签收／付款卡点，落实Novus技术代表；Sampson贯通议题并向意臣讲解版本选择及业务输入。详见11月19日专节。11月17日已书面签收PT开发及报表页面的Model Building里程碑，后续UAT和上线审批分别留证；UAT脚本及账号通知已发，具体见11月17日专节。11月16日晚间最新：协助Sampson主动推动AI SF议题／统一计划及管理层预审，周初与赵秋红、Xin Hong协调；先给Ivy可决策的选项及利弊，供应商仍可发会邀。拟11月17日展示近三个月进度摘要并向Anita核覆盖情况；Sampson页面已准备、Vivian口述已看过，vendor完整deck尚未完成预审证据。核首里程碑材料及Finance／ICC共同签收，去掉未经确认的1月15日蓝图硬日期，预计1月须与基线另核。以下为同日较早及历史要求。11月16日最新：11月17日管理层会由Vivian讲英文三系统议程页，Xin Hong讲其余；Sampson协调11月30日内部需求对齐、拟12月3／8日供应商双下午及12月4／7日recap，争取Ivy参加首轮和内部回顾，并落实下周What-if／Version Control专题。旧12月3—4日表态保留为历史，不能当最新确认。11月11日新增：Sampson完善Kickoff议题／目标／产出回给Ivy、Vivian审阅，并先澄清市场／商品门店目标scope；下午与Xin Hong、孙方雨的方向讨论已举行。11月12日regroup已取得Vivian会后原邮件，记录Dennis／Andy的进度判断及Novus可参加暂定12月3—4日；Sampson待确认其他供应商参会方式／地点、安排11月20日上午Scorecard短会，并与Vivian／Dennis协调12月dry run。圣诞支援名单、实际签收及parallel run决定仍待证据。以下为历史工作要求，三供应商窗口按最新暂定安排使用，非全体正式确认。10月13日未来4—6周重点投入PT的指示，结合10月21日纪要所记“继续跟进AI SF、逐步承接更多PT工作”执行，具体移交范围与Vivian对齐。10月27日续会明确：若AI SF需求调研与11月PT UAT实际冲突，Sampson优先AI SF并尽量参加UAT，Vivian可承接PT现场；这是本次冲突安排，不是永久重排项目优先级。会前请Ivy、Elsie重审旧数据流，重点核实DSC采用的门店销售目标版本及期初库存来源；暂维持每周1:1、周五同步进展与下一步。10月23日邮件附件拟12月三方供应商I/O对接；本轮PT v3材料进一步列11月下旬至12月上旬，确切日期及场次待定，不将窗口视为已发邀请。10月27日新增重点为Phase 2数据来源梳理、UAT验收方式简化及AI SF调研协调，具体见两次会议记录。

## Vivian 1:1会后邮件与数据来源工作稿更新 2026年10月27日14:23

### 本次已发生的进展与后续顺序

- **UAT修订稿已发给Vivian参考**：Sampson在《回复: Weekly 1:1 meeting with Vivian》中说明已按指导修订UAT Acceptance Criteria并附上。邮件发送时间属性为2026-10-27 14:23（北京时间）。这将状态从“工作稿已提供”推进为“已向Vivian提交参考”，未见Vivian回覆批准、Ivy签核或实际测试完成证据。
- **Roadmap的明确执行顺序**：Sampson先基于数据来源模板起草，优先P&L；先与Dennis对齐，再向Frank及其他系统负责人跟进核实。邮件明确当前无需Vivian逐项阅读明细；这是分步准备和核验安排，不是已完成对齐或来源确认。Actual／Forecast分开、BS／CF纳入最终梳理范围的会议要求继续有效。
- **附件与独立文件为同源**：已逐字节核对，邮件内嵌的UAT v8.1及Data Source Overview Mapping与本次两份独立上传Excel分别一致，不作为两次独立确认或两版修订。UAT沿用下节规则与注意事项，不重新引入计分、Medium或Conditional Pass。
- **引用历史须分开**：邮件线程10月26日18:03的四项内容为次日议程：Roadmap模板、UAT验收、个人问题及AI SF调研时间。10月27日回复正文只确认上述UAT提交和Roadmap后续顺序，不据此认定其余议程已结项、调研场次已定或新的跨项目排期已批准。

### 数据来源映射工作稿的可复用结构

- **五张表分工**：Overview Summary供概览，P&L Mapping和BS & CF Mapping保留条目明细，System View按系统反查模板、未决问题和联系人，Lists维护选项与定义。明细按编号、模板、Account / Item、Type、Phase 1 Method、Actual Source／Notes、Forecast Method／Source／Notes、Open Questions / Remarks分列；Phase 1模板状态与Phase 2数据来源和方法分开。两张明细表G／J／K备注列当前未填，具体待确认事项主要见System View，不能将未写备注理解为无缺口。
- **当前覆盖为23个模板、227个Input映射条目**：P&L／库存／明细模板20个、111条；BS／CF／指标模板3个、116条。概览与底层Type＝Input记录计数一致；这不是接口数量、底层字段数量、UAT场景数量或交付完成率。
- **Actual分类仍有大量待确认**：102条暂标为系统来源或内部计算，121条为TBC，4条为无Actual适用，人工上传分类为0。0只是该工作稿的分类结果，不证明实际流程已免人工；102也不是已验证的外部集成数。
- **Forecast方式当前分类**：System Integration 85条、Hybrid 14条、Manual Upload 54条、TBD 74条。Lists!E1明确System Integration包含Planning Tool内部计算；TBC指来源待确认，TBD指Phase 2方式待决定。因此“方法已有设想”“来源已核实”“外部接口已实施”必须分开汇报。
- **Finalized的范围必须写清**：全部23项Finalized位于Overview Summary的Phase 1 Template Status列（C23:C42、C44:C46），不是来源确认或集成完成。它是工作稿内状态标记，未附签核证据；与Vivian已明确P&L输入页签收的会议事实分开保留，不将其扩展为23项全部已获业务签收。

### 需向Dennis及系统相关人核实的实质缺口

1. **期初数及门店事件**：Store Concept期初门店数的Forecast方法暂填System Integration，但来源仍为TBC（P&L Mapping!H6:I6）；继续按会议要求核实期间、基线版本及Actual／Forecast性质。System View!F7提示Power BI只有时点余额，开店、关店及模式转换能否获取或推导待核；明细暂填Power BI不证明事件数据已具备，期初期末净差也不能代替期间事件明细。
2. **财务来源与现金流映射**：核实Lucanet／SAP各负责的P&L科目、粒度及SAP项目／活动费用明细能力；EAS数据流方向及A&P／Professional Fee是否经EAS仍待核。现金流86条Input的Actual来源全部为TBC（Overview Summary!D44:F44），System View!F4要求核对现金流模板行与Lucanet科目映射，不能因系统被列名就视为已完成对照。
3. **o9与AI SF衔接**：o9集成时点、方式及过渡期OTB提供人；AI SF输出维度、粒度以及是否覆盖门店数、SSSG，均须确认。部分Forecast Source暂填AI SF，只是工作稿映射，不能扩大已确认的SOW／交付范围。System View联系人是核实线索，不等于已接受责任或已完成确认。

**复用逻辑**：先用P&L建立可讨论骨架，与Dennis确认Planning Tool需要的输入、计算和汇总，再请源系统负责人核实可供数据与加工步骤。Overview用于说明范围和缺口；明细用于验证来源。标签或统计只有在定义、期间、版本、粒度和责任得到核实后，才能用于承诺自动化范围。

来源：邮件《回复_ Weekly 1_1 meeting with Vivian(1).msg》（`libfile_6400679a505c8191bd47f105fe230ef1`）；本次UAT工作簿（`libfile_aceefc8afccc8191ab0424ea85185de1`）；数据来源工作簿《Planning_Tool_Data_Source_Overview_Mapping_EN.xlsx》（`libfile_8273635b879c819183a12d3dd7e8b7e7`），重点为Overview Summary!D5:H7、D12:L14、C21:C46，两张Mapping的A3:K3及System View!F4:G9。仅更新此共享记忆，未改动原Excel、追踪表、自动任务或外部项目主档。

## Planning Tool UAT验收工作稿 v8.1更新 2026年10月27日

**当前依据已从会议口述／屏幕工作稿推进到用户提供的英文v8.1 Excel。** 后续验收表设计以此为最新工作稿，v7计分提案继续仅作历史。已只读核对三张工作表、关键公式及内嵌流程图；未修改、重算或导出原Excel。模块Testing done和问题台账均为空，现有缓存显示Not started／UAT go-live criterion not met yet，不能视为已测试或已获正式批准。

### 已写入工作簿的规则与分工

- **三条规则**（`1 Acceptance Rules!B3:C6`）：本模块所有场景均已测试，包括错误／异常步骤和UAT现场增加的场景；未关闭Critical＝0、High＝0；每模块最多2项Low可留待上线后修复。`3 Rules & Options!B6:B8`的阈值为0／0／2，并由模块结果公式引用。早会“少于3项”的数值在该10月27日工作稿中明确为 **Low≤2**，正式认可仍待回执；10月29日会议后要求改为Low≤3，当前段落保留旧工作簿真实内容，不能据最新讨论宣称原文件或公式已改。
- **不再计分，也没有Conditional Pass**：模块结果为Not started、In progress、Pass或Fail；Testing done由模块负责人确认。只有六模块均为Pass，首页才显示“UAT go-live criterion met”（`I10:I15、D18`）。此结果只对应UAT条件，不替代主数据、历史数据、培训准备、账号就绪等其他上线要求，也不自动形成管理层批准或人工签收。
- **六模块继续保留在本工作稿**（`3 Rules & Options!A28:B33`）：基础与控制、P&L输入、费用与CAPEX、库存与OTB、BS与现金流、合并与报表。覆盖清数、版本／实际化／锁定、FX及金价参数、上传、折旧／付款、下载对数及Topline预演等；附件提供了模块清单，不证明全部具体脚本已编写或范围获重新签核。
- **三级定义已落实**（`3 Rules & Options!A6:D8`）：权限／锁定／版本或关键逻辑失效为Critical；错误数字、上传保存、计算、提交等功能失败为High；数字与功能正确前提下的呈现或轻微易用性问题为Low。报表类别注明若标签可能误导数值含义，应设High（`D18`），不能把所有标签问题机械归Low。
- **续会例子与场景已补进文案**：先上传10再上传0／空白仍保留10、用户列宽重置、错误提示不标出错行、平台超时／报错，以及现场补充场景都已写入。零值与空白的具体保留／覆盖／清除预期仍须按实际导入规则核实；例子不能证明PT已有该缺陷或所有空白上传都应清数。
- **用户少填、Fin Tech分级**（`2 Issue Log!A2、A4:L4`）：用户选模块、写测试内容及预期／实际差异、填提出人；Fin Tech在分级时补类别、严重度、负责人和目标日期。台账另保留状态及处理说明；Open→In progress→Ready for retest→Closed，复测失败设Reopened。未定严重度且属需统计记录时暂计High。文件写每日triage，是当前工作稿安排，不据此认定会议日程已发出。
- **当前问题分类**（`3 Rules & Options!A12:E21`）：需计入的七类为权限／锁定／版本、逻辑／配置、上传／模板、计算／汇总、提交／流程、性能／稳定性、报表／呈现；不计入的三类为Change request、Out of Phase 1 scope、Test script error，分别转范围外登记、Phase 2需求及脚本修正复测。性能／稳定性项写必要时升级Workday，是流程建议，不是已升级的事件。早会讨论的数据、培训、重复等事项在此表未单独列为No类别，不沿用旧表排除口径。

### 关闭证据与统计范围仍须注意

1. **暂时关闭是例外，不等于修复完成**：首页与台账要求Ivy／Vivian批准；公式将Closed及Temporarily closed (approved)排除，不检查实际审批或复测证据。因此Critical／High统计为0不必然证明全部已修复，可能含批准暂时关闭。此例外与会议“严重问题必须修复并复测”的适用边界需确认，不能仅选状态就视为获得批准。
2. **空白模块可能漏计，未分级保护也有条件**：`2 Issue Log!I5:I204`首先检查Module，模块空白就不计；只写问题描述也可能漏出汇总。类别空白／未知默认计入，严重度空白才暂计High；负责人、日期、测试说明等不完整并不会自动阻止Pass。Testing done仍依赖负责人据测试证据确认，不能只看公式绿灯。
3. **排除统计不等于完成处理**：No类别不论是否已完成都不进入严重度统计；“Waiting for Novus fix”按计入的未关闭总数减待复测数推算，并非逐条核实责任人为Novus。零条未关闭或零条待修复不能表述为全部记录已解决、全部测试已通过。待用户复测数同样只统计未被排除的Ready for retest记录，未涵盖No类别的脚本修正复测；公式也不识别或合并重复问题，符合计入条件的重复行会重复计数。
4. **自动扩展说明有范围限制**：首页固定六模块与`COUNTIF(...)=6`，台账统计覆盖第5—204行，类别查找覆盖第12—24行；添加模块、类别或更多记录时须同步核对公式、下拉及汇总范围，不能照抄规则页“增删后其他页自动更新”为已验证能力。阈值可编辑但首页规则文字与流程图为固定表述，改变0／0／2后也须保持一致。

### 流程图与复用方法

内嵌图已改为准入检查→业务用户测试→修复与复测→上线前复测／关键控制回归→模块判定；失败回到修复，六模块Pass后仅表明UAT条件满足。图中仍有原测试人≤1天复测、向Karen和Patrick汇报等安排，只作为附件写法保留，不据此新增获批SLA、上线授权或将早会“PC”身份展开为Patrick。

**复用逻辑**：v8.1把管理判断集中到测试覆盖、Critical／High阻断和Low上限，减少用户填写负担。使用时必须同时看原始问题、分类、关闭证据及统计范围；自动汇总是台账的结果，不能替代实际测试、复测和批准证据。

来源：《Planning_Tool_UAT_Acceptance_Criteria_v8.1_EN.xlsx》，`libfile_8318143b5cfc8191b091d28ebf4e63b8`。本轮更新共享记忆，未修改原验收工作簿、其他追踪表或排期；保留当日库存报表与CFO Scorecard最终纪要的全部增量。

## Planning Tool CFO Scorecard最终纪要更新 2026年10月27日

依据Sampson于2026年10月27日12:48（UTC+8）发出的《回复: CTF Planning Tool - demo - CFO Scorecard》邮件，正文明确为10月27日会议要点。来源文件：《回复_ CTF Planning Tool - demo - CFO Scorecard.msg》，Library ID `libfile_8be236983198819199ea5d9c3ab3ce2b`；本轮直接读取MSG正文及发送时间属性。邮件发布不等于收件人确认、配置完成、UAT通过或业务签收。

### 三项正式内容及责任

| 事项 | 最新要求 | 跟进与状态 |
|---|---|---|
| 统一版本命名及说明 | 区分1月Budget与4月True-up Budget，清楚标识关键审阅／提交版本以便比较；在线版本说明记录金价等主要假设及变更。 | Aaron与Vivian制定统一规则，Dennis配合系统设置，Sampson检查名称是否易懂。数字与字母组合及Review／Final标签均为候选，最终规则及说明维护方式仍待对齐；不写死V1／V2／V3与特定审阅人的对应关系。 |
| 版本管理与FX变更UAT | **S1**：复制已有版本后，通过局部上传／直接录入修改指定市场或数据项，无需重交整份P&L；其他市场及未改动模板数据应与源版本一致，覆盖P&L、A&P、Inventory等。**S2**：仅改FX时，市场本币报送数不变；集团报表币金额、现金流折算及Currency realignment应正确反映新汇率。 | Vivian将S1／S2纳入UAT，Dennis配合验证；同时测试从较早版本建立新版，以及在已存在的目标版本中恢复旧版内容的操作和结果。邮件描述测试要求，不能记为功能已验证、已支持直接覆盖或UAT已通过。 |
| Phase 2国际业务多币种准备 | 预留按市场报送本币P&L的能力，以支持未来Constant Currency分析；保留Phase 1历史数据，支持按市场／渠道汇总，跨市场合计以HKD展示。 | Dennis说明可通过市场层级、币种及FX配置支持；PIC栏保留Dennis／TBD，另一责任人未明确。未确认最终层级方案、恒定汇率基准与公式、实施排期或交付承诺。 |

### 后续复用及编辑边界

- **正式发布版保持三项四列表格**：Ref.／Key requirements／Follow-up actions / open items／PIC；版本复制与局部修改、仅调整FX已合并为一个UAT议题，要求内用S1／S2区分。后续编辑／翻译以本邮件为基线，保留用户已删除内容和责任分工，不恢复最初五项稿。
- **现金流历史继续独立保留**：本邮件未单列早先讨论的H2／H3设置，不据删文推断CF需求取消、配置完成或签收；既有CF修订与重配状态继续参考对应历史记录。
- **边界不混用**：当前S2验证汇率变化后的折算传导，Phase 2 Constant Currency为未来分析方向，二者不能合并成已确定的恒定汇率功能。市场本币数不变不等于其集团币金额不变。
- S1／S2仅为本邮件内的场景编号，不是阶段或缺陷等级。1月／4月表示预算周期，不据此新增系统交付日期。
- 本次未给上述事项新的完成期限，也未新增Elsie个人跟进事项；不因邮件收件人、被提及姓名或既有职责补派责任。
- **学习逻辑**：名称与说明帮助选对比较基准；复制测试同时检查目标修改和其余数据的完整继承；FX测试分离业务输入与折算参数；国际市场、币种和渠道信息为未来多币种比较提供基础。这是对要求的解释，不新增会议决定。


## Planning Tool库存报表与最终纪要更新 2026年10月27日

依据Sampson于2026年10月27日12:15（UTC+8）发出的《回复: CTF Planning Tool - demo - Inventory Report》邮件；正文指向当日会议，引用会邀为10:00—10:45。邮件为最新正式纪要基线，不能把此前中英文工作稿中已删内容补回。发出纪要不等于收件人已确认、配置完成、UAT通过或业务签收；受邀名单不直接等于实际出席名单。

### 正式邮件的结构与内容

- **独立开头——Phase 1定位及版本管理**：通过手工上传保留和比较预算／预测版本；管理层审阅和详细分析继续在Excel进行。FP&A保留审阅前、修订后及最终版本，用于版本差异分析及后续budget true-up比较，不简化为仅保存最终版，也不将Phase 1写成不支持计算／汇总。
- 正文采用四列表格：Ref.／Key requirements／Follow-up actions / open items／PIC，仅保留以下三项。

| 事项 | 最新要求 | 跟进与状态 |
|---|---|---|
| Actuals and forecast alignment | Phase 1实际数仍手工上传；Actual overlay按本轮cut-off组合已完成月份的Actual与后续月份Forecast，形成全年视图。 | Dennis／FP&A在端到端UAT验证cut-off及操作流程，涵盖实际数尚未更新的月份；未确认精确切换月份、缺数默认处理或测试结果。 |
| Price band changes and upload arrangements | 库存价带阈值由200k调整为100k；历史Actual需按新分段重新提取，预算采用新分段；滚动预测是否同样适用仍待确认。 | 相关FP&A会后确认分段定义及滚测适用范围；邮件PIC保留Dennis／FP&A，但具体行动文字未单列Dennis实施任务。币种、分类价格字段及恰好等于100k的归属仍未明确。 |
| AI SF forecasting requirements by price band | 新增按价带分析销售和数量的趋势及结构（mix），支持库存规划；本项100k明确标注为example。 | Sampson记录并纳入AI SF需求调研；是待梳理需求，不能写成最终阈值、已纳入供应商合同范围、模型已实现或接口已交付。 |

- **表格后的Phase 2通道**：业务可通过邮件／群聊向Sampson、Vivian提交Phase 2需求，汇总后用于需求确认及预算讨论。最终邮件未限定仅收集品牌／门店形象需求，也未将Lydia列为本次汇总人；需求征集不代表范围、预算或启动已批准。

### 最终邮件相对工作稿的调整

- 已删除“先定Total、低于100k部分单独供reference、不采用价带逐项加总、简化12月上传”的整段说明；本次正式纪要、后续翻译和转排以邮件为准，不恢复该段。原工作稿的库存展示范围、Dennis拆成两张表及1—2天／10月30日演示等内容也不能补成最终邮件的行动或期限；删除不自动证明业务方案被取消或系统已经实现。
- AI SF项的100k仅为示例，与库存预算项已改为100k的要求分别记录，不把两项的确定程度混为一谈。Phase 2结尾使用一般性需求征集表述，不恢复早稿的品牌／门店形象限定或Actual集成前提。

### 单独保留的Total与reference学习说明

这是本轮对前序讨论的解释，不是最终邮件新增决定或已确认系统设计：Total为整体库存预算，低于100k部分是其内部子集，用于观察库存结构和周转；二者不能作为同级可加总数据再次相加。教学假设：同一期间、范围、币种及估价基础下，Total为1,000万元、其中低于100k为800万元，整体仍为1,000万元，不是1,800万元。“分开输入”只描述输入方式，不能消除整体与子集的勾稽关系；是否配置差额计算、校验及具体上传结构需另有实施确认。

来源：本次邮件 `libfile_02973692902881918ade9b35367be106`；同轮用户修订稿及对Total的提问用于记录输出偏好和学习解释，不与邮件重复计算为独立确认。引用会邀的旧发送日期、会议访问链接／口令和会外闲聊不纳入业务记忆。

## Vivian续会更新 2026年10月27日09:30

本节为当日09:30—09:56续会的增量，承接08:29会议；依据《智能纪要：Business Project Discussion 2026年10月27日.docx》完整转写。Sampson已展示按早会方向调整的工作稿，Vivian进一步提出修改意见；续会当时未附修订Excel，不把屏幕讨论视为正式签核。其后已收到英文v8.1，详见新增节；无扣分、三级严重度、Critical／High清零及Low≤2已写入工作稿。正式确认与精确上线日期仍无新增批准证据。

### UAT规则、场景与培训补充

- **问题示例须交代操作与结果**（01:22—02:07）：补全零值案例为“先上传10，随后上传0，系统仍保留10”，方便Dennis及用户理解；不能只写“系统保留10”。这是测试示例，不是当前系统已发现缺陷的证明。
- **列宽保留也是待测行为**（02:07—03:16）：Vivian理解默认列宽可能受系统限制，用户可自行调整；需检查调整后在后续使用中是否保留。该理解尚未验证，不能直接记为系统已支持自动保存用户列宽。
- **Low只用于不影响数据、功能及控制的呈现问题**（03:16—04:05）：Vivian同意把“错误提示未指出出错行”这一提示信息不足的例子暂放Low，不为单个边界案例另设Medium。Sampson同时问及“输入错误但系统不报错”，两者不能混为一谈；若错误数据被接受或影响数字／控制，应按实际后果分级。报告标签举例也不能证明所有标签错误都属Low。
- **问题类别与责任继续区分**（04:05—06:22）：需补考虑平台稳定性；上传／计算／提交等系统问题与Finance提供的测试或主数据错误、培训／用户操作问题、脚本预期错误、Phase 1范围外需求分别处理。若源数据本身有误，Finance修正后复测；不能只凭“data issue”标签把导入或系统逻辑缺陷排除。重复／同根因问题的解释未在本次充分定案，不能据此任意忽略问题。
- **场景覆盖可在UAT中补充**（07:00—08:45）：除正常步骤，也考虑异常、错误及端到端情景。Ivy要求Dennis先分享场景，是为了让业务核实覆盖；实际用户仍可能现场提出遗漏。经讨论决定增加的测试，继续按对应业务类别记录结果、问题与严重度，不因原脚本未列就自动视为Phase 2范围。提交后被集团退回、要求重提是会上举例，不能写成已证实脚本覆盖或测试通过。
- **填写说明纳入培训材料**（10:52—12:46）：文本、数字及格式如何填写，应由培训材料解释，不因本次讨论额外建立一张重复说明表。Vivian预期Dennis在UAT前为参测者培训；她提及日历上11月17日的培训与其他会议冲突，请Sampson协助参加，Sampson答应。保留为参会安排；10月23日正式通知已明确17日10:00—11:00线上培训，正式邀请仍待核。此参测培训与旧Timeline的12月29日End User Training、后续v3的12月18日培训及30日复训分开，不记为已完成。

### 模板签收与数据来源表

- **删除“签收后不再修改”的绝对表述**（09:32—10:52）：Vivian明确已签收模板仍可能在用户实际操作后需要调整；轻微呈现修正可以继续评估。早会“不重做已完成Phase 1工作”是避免重复盘点，不是禁止后续纠错，也不等于新增重大功能已获批准。
- **金价假设按月输入**（09:32）：Vivian再次说明Gold Price Assumption输入粒度为月，并表示该模板已定。此处不扩展为全部Phase 1模板或报表都已最终签收，也不改变DSC金价上传责任仍待确认的状态。
- Sampson已展示Phase 1／Phase 2分开及Actual／Forecast分开的概览工作稿（08:45—09:32）；继续按早会要求完善业务定义和来源核验。展示骨架不证明字段来源、接口或自动化范围已全部确认。

### AI SF调研安排与Sampson工作优先级

1. **先确认业务可用时间及所需时长**（12:46—16:04、20:55—23:02）：10月29日Kick-off安排不变；会上转述新红初步预计需求调研需约两周，并提到至少两周。Anita团队因结账及预测编制忙碌，Sampson转述其回复为11月2日当周不行、再下一周可以；这只是可用性反馈，未确认具体场次或供应商交付承诺。转写中的“7+1 forecast”不作为已确认版本名称。
2. **真实业务用户必须参与**（16:04—17:14、19:20）：Sampson可预先整理、协助用户评论与澄清，但不能代替Anita团队向供应商确认需求。不必每次全队参加，可与Anita确定关键代表；Rita被讨论为可能参与的关键用户，未形成正式指派或出席承诺。
3. **供应商先准备内容，再用短会澄清**（17:36—20:55）：可考虑隔日1—1.5小时、一三五各两小时或11月12—13日半天等方式，以Anita偏好和实际时间确定。供应商先发拟讨论事项，Sampson协助内部整理，让业务提前评论；若邮件足以确认，可取消对应澄清会。“周三开会、周二或中午前发预读”是安排示例，不是统一硬截止或已定周期。
4. **11月9—17日为尝试协调的窗口**（23:02—24:16）：Vivian建议争取在此期间完成调研，以便Sampson随后参加PT UAT；若确需完整两周，则接受继续协调。不能写成正式批准排期、压缩承诺或新增SOW时限。
5. **若无法兼顾，优先AI SF需求调研**（23:02—25:08）：Vivian希望Sampson参加11月18—19日PT UAT，认识关键用户与Dennis，并理解端到端流程；11月20日半天仅被提为备用。若实际与AI SF冲突，明确先保障AI SF，尝试参加另一日UAT，Vivian表示可以承接PT现场。这是本次资源冲突安排，补充此前阶段性投入PT的要求，不代表所有项目永久重排优先级。

**Sampson下一步**：向Anita确认参与方式、可用时间和关键代表；与新红及供应商核实调研时长、预读内容和准备时间，据反馈落实场次，再协调PT UAT及11月17日参测培训。UAT工作稿原需补充完整示例、列宽保留及异常场景，这些内容及Low≤2已见后续v8.1；本次上传不证明调研协调、实际系统修复或正式签核已完成。

### A单与R单的初步概念

25:08—25:28，Vivian解释 **A单概念上相当于PR（采购申请），R单概念上相当于PO（采购订单）**；“提交A单可能用于锁定预算”带有推测语气。正式单据名称、审批流程及预算占用规则仍须向业务核实，不能据此认定系统已控制占用，也不能将A单／R单直接等同DSC的RO。既有CAPEX“A单批准金额按项目开始期间汇总”的口径不因本次概念解释改变。

**复用逻辑**：签收固定的是已核对的基线，用户实测仍可发现遗漏；新增场景与问题须回到原业务范围判断。AI SF需求必须由实际使用者参与确认，预读和短会用于减轻时间占用；不能为避开UAT而用Sampson个人理解代替业务确认。

来源：续会Word `libfile_4829508a9bc0819186fb644f55f9820e`。本轮仅吸收这份新增材料并更新共享记忆，未修改验收Excel、正式排期、Sampson／Elsie追踪表或自动任务；寒暄、早餐及面试闲聊未纳入。

## Vivian沟通更新 2026年10月27日

本轮新增两条主线：Phase 2数据来源梳理按Actual／Forecast分开；Phase 1 UAT按问题严重度、修复和复测判断，取消10月23日提案的扣分机制。以下依据10月27日08:29—09:01《智能纪要：Project Content Discussion》完整Word转写；随附音频保留为原始核验来源，本轮未逐段回听。人名与系统名称结合现有项目背景校正，日期及数值歧义不强行定案。

### Phase 2数据来源与自动化路线图

1. **先搭骨架并收集事实**（01:33—04:25、09:05—09:54）：Vivian认可Sampson以模板／字段为入口的初稿，可先按现有理解填写，再向相关同事核实，Finance内部梳理后与Dennis讨论。字段须区分输入、系统计算和汇总；当前数据从哪里来、需怎样加工，与未来是否可集成分别记录。先理解业务定义，不能只填系统名称。
2. **Phase 1与Phase 2分开，Actual与Forecast也分开**（12:24—14:48）：管理层概览重点汇总Phase 2自动化机会与缺口，不重复盘点已经完成的Phase 1工作；09:30续会补充，签收后仍可按实际需要评估纠错或调整，不能写成一律不再修改。Actual标识来源已确认／未确认、仍需手工处理的例外；Forecast区分手工输入、系统集成或两者结合。保持概览简洁，明细留在各模板页。Phase 1“手工上传”描述数据进入方式，不表示系统没有计算、汇总或控制逻辑。
3. **期初数取决于期间与版本**（04:25—06:24）：不能把Opening一律映射到Power BI实际数。会上举例：若次年4月1日Budget以9+3为基线，3月31日期末仍是预测，则Budget期初来自该预测版本；其他情况下可能来自Power BI实际数、已有预测，未来也可能来自AI SF，均需逐项确认。AOP在本次对话中指Budget，不据此推定已有独立AOP系统或接口。
4. **门店快照不能直接还原期间变动**（06:24—09:05）：Power BI可能提供某时点门店余额，但能否直接取得开店、关店及经营模式转换尚未确认。期初与期末净差会掩盖“一开一关”等抵销，不能当作开关店明细。需与Power BI团队／Frank确认事件数据、期间口径和必要加工；Finance Business Partner可能维护线下明细，仅为待查的备选来源，不是已确认存在或决定长期手工维护。
5. **P&L优先，BS／CF纳入最终范围**（09:54—12:24）：与Jay、Arthur核实BS／CF的Actual来源及新报表行映射。Vivian提出Phase 2实际数应直接来自Lucanet、SAP、EAS等系统，减少FP&A手工上传；这是目标，尚不能取得的数据须标出缺口。需查清账户组合、计算、假设及转换过程，不代表接口已实现或所有字段已有系统来源。转写“looking at”结合项目语境按Lucanet理解，具体来源仍须核实。
6. **签收状态须限于已说明的对象**（12:47）：Vivian表示P&L输入页已签收，前一天仍在审阅Reporting，并希望本周内完成其余签收。这是局部完成事实与本周目标，不能推定所有模板／报表已签收，也不关闭CF重导入等已有待办。

### UAT验收方式修订

**最新工作方向：取消扣分；保留Critical、High、Low三级，将原High与Medium合并；未关闭Critical或High均不得上线，修复后须复测通过。** 依据16:40—20:01、24:02—30分钟后讨论。Sampson需据此修改验收表，再回到Vivian确认；09:30续会已展示修订工作稿并收到进一步意见，其后已提供英文v8.1，但未取得正式签核，也不能将Vivian转述的Ivy讨论等同于Ivy直接签署新版。

| 等级 | 本轮讨论的判断例子与处理 |
|---|---|
| Critical | 权限或关键控制失效，例如用户可改他人范围的数据、可改锁定版本，或锁定后数据仍异常变化。上线前必须修复并复测。 |
| High | 上传数据未正常显示、汇总／百分比计算错误、引用错误数字等。上线前同样必须修复并复测，不能因有临时办法或问题少而允许带错数上线。 |
| Low | 不影响计算、数据和控制的外观问题，如字体、格式和纯文字呈现。误导数值含义的标签／单位须按实际影响评估，不能只因属于标签就降为Low。 |

- **完整测试与按主题追踪**（19:12—20:01）：所有场景都需要测试。Vivian转述10月26日与Ivy讨论的口径是每个subject没有未解决的Critical，并在后续明确High也不能保留。保留按主题查看问题和责任的方式，不用跨主题平均分抵销阻断问题；本轮未重新确认旧六模块清单，不把subject数量固定为六个。
- **Low阈值的后续书面进展**：早会19:12与20:01两处说“fewer than three／less than three”，结尾转写不清；后续v8.1已明确每模块Low≤2，与“少于3项”一致。此为截至10月27日的工作稿口径；10月29日会议及最新CAPEX要求页已明确提出改为每模块Low≤3，需同步修改验收文件并与Dennis对齐。不得把non-critical扩大为可保留High；正式认可及例外计数边界仍待确认。
- **用户报告事实，项目团队统一分级**（24:02—26:32）：测试用户详细记录实际问题，Sampson与项目团队协助分类；不要求首次使用系统的测试者自行理解全部严重度，也不把“很急”直接等同Critical。问题类型与严重度分开，变更／Phase 1范围外事项仍需分流跟进。本轮未新增正式分级会人员名单或修复SLA。
- **新增零值与空白测试**（21:29）：验证已有数值被0覆盖后是否真正变为0，以及空白的导入／保留／清除行为是否符合规则。Vivian以过去“10改0仍保留10、曾用0.00001绕过”为经验例子，不能记为当前PT已有缺陷，不能把微小非零数当成批准的解决方法。零值问题在早期四级讨论中曾暂称Medium；最终三级方案下须按实际数字／控制影响判断，不能照搬该临时分级。

### 上线准备、时间与Sampson下一步

- **五项上线准备**（18:07—19:12）：UAT、主数据完整性、历史数据上传、培训准备、用户账号就绪均须完成。它们是Vivian准备向管理层汇报的上线条件，不是五项均已完成的证明。Vivian计划次日向Karen及PC汇报项目状态、上线前安排、范围和验收要求；PC未在此扩写为具体姓名。
- **日期分开记录**（18:07、28:34—结束）：UAT日期在会中纠正为11月18—19日，与既有场次一致。Vivian提及12月底上线；后段转写同时出现“30 of December”“November 19th to the 3rd of December”“27 or something like that”。因此年底上线保留为目标；11月27日前后复测为暂定讨论；12月3日在既有Timeline中仍是目标签核，不能改成已确定上线日，也不能仅凭该转写将12月30日定为已批准上线日。
- **Sampson下一步**：先形成Phase 2 Actual／Forecast分开的数据来源骨架，P&L优先，并向相关负责人核实BS／CF和门店事件来源；按无扣分、三级严重度、Critical／High清零且复测通过的方向修订UAT验收表，加入零值／空白场景，再与Vivian确认Low上限、主题范围及排期。本次是工作要求，不是上述修改已完成的状态。

**底层逻辑**：数据来源梳理必须同时回答“哪个期间、哪个版本、什么业务定义、怎样加工”，因为预测期初可能仍是预测、净余额也无法说明全部业务事件。UAT简化的重点是让分级直接决定是否必须修复，并让复测证据支撑关闭；评分多少不能代替关键控制、数字正确性及五项上线准备。

来源：上述Word `libfile_86ace67ecd74819184f4d3736c69478c`；随附《audio-file (24).m4a》`libfile_8f4b9f2f08448191b9c60e484e674193`。地点、早餐及寒暄等不纳入项目记忆；本轮只更新共享记忆，不表示验收工作簿、Timeline、GitHub、Linear或追踪表已同步。

## 10月23日周报、Timeline与Vivian工作要求更新

本节以《回复_ Weekly Team Meeting - Finance Systems(1).msg》的正文、内嵌英文周报及所附英文Timeline，并结合用户明确指定的《CTF_Finance_Systems_Weekly_CN_20261023.pptx》为当前汇报依据。邮件由Sampson于10月23日发给Vivian，说明提交本周总结、下周重点和三项目Timeline；不表示Vivian已审批全部内容。周报周期为10月19—23日，下周为10月26—30日。相同中英文内容及邮件内嵌图属同源材料，不当成多次独立业务确认。

### 当前进展与待落实事项

- **AI SF**：启动会邀请已发出，10月29日拟对齐目标、范围、治理、角色和时间表；11月安排需求调研。旧“11月Kick-off”不再作为当前日期，但不能写成启动会已召开或正式调研已完成。情景数量、假设差异、选择人与基线规则留待需求调研确认。
- **PT**：10月19—20日与Novus对齐UAT范围、前置条件、测试数据、维度／模板及Excel测试脚本；Dennis基于Sampson初稿完善主题清单。10月21—22日Vivian与Ivy调整测试时间，Novus确认11月18—19日P&L、KPI、Inventory OTB、SG&A、CF／BS端到端测试安排；Vivian10月23日已向测试人发出调整后的场次及角色通知（见上方专节），正式日历邀请仍待核。正式验收标准仍待与FP&A对齐，测试版本、敏感实际数使用、缺失维度及层级仍需准备。10月22日周报列Cost Center mapping list与P&L Dashboard naming工作，不扩写为全部配置或签核完成。
- **Monologue口径更正**：10月21日Vivian纪要记录与中国四大区分列；10月23日用户参考周报及邮件内嵌图更新为“Anita提出自10月1日起已并入东南西北区”。当前汇报采用后者并保留归属来源，系统实际层级、门店归属及跨系统映射仍须核实。旧分列口径只作历史，不能同时列为当前事实，也不能从区域合并推定法人／核算实体变化。
- **DSC**：10月22日MFP／OTB周会及10月19—23日财务UAT进度跟踪已列入周报，下周继续支持财务UAT。牌面价与期初实际成本使用不同估价基础，安排线下对比，不能认定差异已经解决；RO缺预计到货日期，仅按PO倒推OTB可能低估已承诺采购而超买，此为待验证的条件性风险。导入问题修复及复测结果待确认，UAT进行中不等于通过或正式签收。

### 最新Timeline中的计划与历史基线

| 对象 | 日期／节点 | 使用限定 |
|---|---|---|
| AI SF启动会／调研 | 2026年10月29日启动会；11月需求调研 | 邀请已发出／收到；会议与调研尚未完成。 |
| 三方供应商I/O对齐 | 11月3日会议继续暂定2026年11月下旬至12月上旬；旧Timeline拟12月 | Vivian协调；仍为窗口，场次未定，AI SF需求签收以会议已举行且集成已对齐为前提。 |
| PT Phase 1 UAT | 11月10日10:00—12:00线上CAPEX；17日10:00—11:00线上培训；18—19日香港现场UAT | 11月3日要求Novus／Vivian在11月18日现场UAT前与Ivy及测试人确认场景、预期结果和通过标准；Sampson11月6日反馈节点保留。10月23日通知已发，正式邀请、冲突及时间笔误仍待核；CAPEX人数见19项清单。 |
| PT问题评审／签核 | 11月27日问题评审；12月3日目标签核 | 未来目标，不是已通过验收或签收。 |
| PT部署／培训／提交 | v3：12月7—18日部署、18日培训、30日复训；11月3日重申12月21日目标上线、2027年1月4日所在周开始FY28提交；1月5—8日Topline及19—22日其余财务提交未被取消 | 五项条件及邮件签核流程已达共识；Vivian／Ivy确认就绪后，Vivian最迟21日向Karen／Patrick申请邮件签核并通知是否按期上线。执行及签核待证据；旧29日培训、1月6—8日Topline仅作历史。 |
| PT Phase 2 | v3列2027年2月workshop、2月底—3月初CAPEX审批、4月1日Kick-off | 11月3日明确设计前先跨职能对齐预算流程、drivers、输入责任及人与AI工具分工；原RFP HKD1.7M不含新增需求，预算／合同前提保留，4月1日不是上线日期。 |
| AI SF旧上线窗口 | 2027年6—8月 | 10月23日Timeline要求重新验证；10月28日v2.4启动材料进一步列2027年8月M4验收／上线，v2.5保持该节点，详见最新更新，仍为计划。 |
| DSC旧上线基线 | MFP／OTB技术上线2026年11月30日、12月可用；AP／DP为2027年1月31日 | 均为原基线，待重新验证；没有新增上线证明。 |

Timeline中的过渡期是示意：DSC先运行而AI SF尚未就绪，以及AI SF上线后PT调整／回传能力仍未就绪，是两个不同依赖窗口。“先调整录入和回传、后完善驱动式调整”仍为评估方向，未确认实现方式、批准范围或交付日期；不扩大Phase 1范围，不恢复已删除的备用方案或拆出新增执行任务。

### Vivian 10月21日纪要记录的Sampson重点

| 事项 | 后续关注及边界 |
|---|---|
| 三方会前业务复核 | 请Ivy、Elsie重审约两个月前的数据流，确认OTB等讨论对系统I/O、版本和粒度的影响；原图获理解不等于方案已重新批准。 |
| DSC门店目标 | 与Elsie及相关负责人核实DSC采用哪版AI SF门店×周×货类分配目标，避免另从PT大区总额重新拆分；业务来源明确不等于已决定技术直连。 |
| 期初库存来源 | 查清真实源系统、Lucanet是否有门店粒度、Excel中间加工的原因和维护人，再评估自动化；当前资料不足以认定Excel有错或Lucanet已满足。 |
| 审阅及回传 | 原图10.3暂保留，澄清RGM审阅后分配变化的回传校验；15.2用于下一轮预测，避免无意覆盖本轮批准结果。编号仅适用于该版原图，不自动重定义共享接口E1—E5／X1。接口方式、顺序及实现状态待确认。 |
| 工作承接／沟通 | 继续AI SF并逐步承接更多PT工作，具体移交范围与Vivian对齐；暂保持每周1:1，周五汇报进展和下一步。方萍的新开店OA、物料及权限事项未转派给Sampson。 |

上述工作要求依据《Vivian_Catchup_Minutes_and_Logic_CN_20261021.docx》整理稿，保留其转写时间戳线索；本轮未重新读取原始音频或转写，不把整理稿视为新的独立业务批准。其教学假设及建议验证方法不写成会上新增承诺。

### 来源、会邀差异与同步边界

- 新邮件：《回复_ Weekly Team Meeting - Finance Systems(1).msg》，`libfile_54e34a1fd714819183c4a755db4b94e2`。使用正文、内嵌`image001.png`及附件《00_Timeline_AI_SF_DSC_Planning_Tool_EN_Reviewed_20261023.pptx》。
- 最新用户样式参考：《CTF_Finance_Systems_Weekly_CN_20261023.pptx》，`libfile_f5cc447d47008191b0e9410a1d6a6b87`。本轮按用户明确“请参考这个”更新长期版式基线；不代表英文内容已获当期中文确认。
- 邮件所引10月22日会邀列10月27日星期二11:30—12:30（北京时间），但历史说明仍写每周一11:00—12:00；保留差异，不推定固定周会日程已变，不修改日历，也不与周五09:00周报刷新混淆。邀请对象不等于实际出席者；不在共享记忆复写会议口令或私人入会链接。
- 本轮更新此共享记忆文件；未重新核验或改动Pages、定时任务、GitHub vault、Linear、Elsie追踪表或外部日历，不宣称这些位置同步成功。既有周五09:00北京时间的周报节奏和用户内容取舍继续保留。

## CF修订稿提交与系统重导入 10月23日

**10月23日状态：Dennis已提供系统导出模板；Vivian已提交K列修订并要求重导入；系统导入、Currency realignment重配及最终复核仍待回执。后续11月2日另明确B／E／F行名对齐、Sampson先复核再推进签收，并新增期初两明细及首个Forecast月正负调整要求，见前文报表会后邮件；尚无最终完成证据。**

### 新增进展与版本依据

- 10月22日Dennis邮件确认已发出直接从系统下载的CF输入模板，并请Arthur／Jay查看后提供新模板供其重导入结构。
- 10月23日Vivian邮件明确指定附件的 **column K**，要求Dennis将修订CF重新导入系统。以《Revised CF model_with VL edits2_toNovus.xlsx》的 `Comparison!K1:K125` 为本次提交的结构依据；K1注明合并I、J列修改。单独上传的Excel与邮件内嵌附件逐字节一致，属同一份证据。
- 上述邮件证明修订稿已提交Novus。不能再笼统记为“尚无修订稿提交”，但不能据此认定Arthur／Jay于10月22日前交稿、Ivy全部审阅节点正式关闭、Dennis已完成导入或CF已最终签收。L列仅个别事项注明已与Ivy讨论，不能扩大为整份模板获批。邮件未给新的完成期限。

### K列修订结构与业务口径

| 项目 | 本次提交内容与定位 |
|---|---|
| 五段现金流 | 经营流入A+B+C、经营流出D+E+F+G、投资流入H、投资流出I、融资流入／流出J；底部保留期间净现金流、期末现金及HKD期末现金。见 `K3、K37、K81、K88、K95、K123:K125`。K列主要是标签及对I列的文本引用，不是已完成验证的金额计算模型。 |
| 加盟业务模式变动 | 原Store count相关内容改称Business Model Change，收款列经营B组、付款列经营F组；新加盟商押金／首批货款与原加盟商退押金／库存买回分列。见 `K18:K29、K61:K77`；L18注明已与Ivy讨论并按J列修订。 |
| 黄金采购与金贷 | 经营D1下分供应商购金、客户回购，分别保留kg数量与每克均价；融资J10／J11列金贷借入／偿还，偿还分本金、利息并保留kg数量及均价。见 `K39:K45、K111:K118`。10月21日“生产用金采购与偿还金贷购金分开”的用途要求仍须在实际映射中核实，不能仅凭标签认定已消除重复或错分。 |
| 投资与其他融资 | 租金收入列投资流入H1，CAPEX列投资流出I1；融资J组保留可转债、Panda Bonds、银行借款和金贷及其还本付息。见 `K83、K90、K99:K118`。旧版独立Bond coupon payments须与新债券利息行核对承接，不能直接视为业务需求取消。 |
| 英文命名 | Self-operated、Watches、SG&A Expenses及费用名称与P&L对齐；Decoration改Renovation，Processing fee to mainland改Intercompany processing fee；章节及明细大小写、interest单数统一。见 `K5、K47:K59、K76、K80` 及对应L列备注。 |

### 导入前后仍须核对的差异

以下是附件只读复核发现的待确认事项，不是已确认的生产系统缺陷，也不是新增会议决定：

1. **删除指示与提交列不一致**：`Comparison!L75` 写明按与Ivy讨论删除F2.8，但 `K75` 仍有“F2.8 Others”。最终导入清单须对齐，不能记为已删。
2. **项目编码与情景映射**：`K62` 位于F付款组却标“B1 Store closure - Buyback of inventory”，I62及下级仍为F1／F1.x。`I71:I72` 与 `K71:K72` 的两个业务转换情景次序对调，可能是调整顺序或翻译错位，须确认编码对应关系；K22、K24／K71另有英文拼写瑕疵。
3. **Currency realignment承接位置**：旧 `Comparison!B123` 有该行，K列未显式保留此名称。10月21日曾要求其由系统计算并重新配置；仅凭K列名称消失不能推断取消或改为手工输入。后续11月2日明确期初两明细及首个Forecast月录入正／负调整，属于新增实质要求；自动计算和输入环节如何衔接须核实，不能继续以10月历史表述否定该新要求。
4. **参考页汇总与依赖未完成核验**：`CN Cashflow forecast!F126:Q126` 的期间净现金流仍只相加第5、39、83行，即前三段，未纳入第90行投资流出及第97行融资流量；第127行期末现金又引用该结果。同页 `C32:E32、C85:E85、C92:E92` 存在含 `#REF!` 的公式，并保留外部 `[1]Assumptions` 链接。本轮未重算或修改工作簿，不能用其现有结果证明新结构已正确计算，也不能推断系统采用相同公式。

**后续复用逻辑**：分类变更会影响旧行映射、输入位置、汇总范围及汇率重估。确认完成应查看Dennis导入后的模板／系统结果，核对最终行清单、五段汇总、期末余额与Currency realignment，并保留业务复核回执。提交附件只证明版本已交付，不证明系统配置与验收已经完成。

来源：10月23日Vivian《RE: [Placeholder]: Planning Tool - Inputs/Dashboard sign off: BS / CF / Inventories》邮件、其引用的10月22日Dennis邮件及上述同源Excel。保留10月21日会议要求和10月16日CFO报表要求；不据本次附件关闭库存、BS或其他UAT事项。

## Planning Tool UAT提案与设计经验 10月23日（历史提案）

**历史状态：10月23日Sampson向Ivy、Vivian提交验收标准提案，抄送Elsie。10月27日Vivian已反馈取消计分、合并High与Medium并明确Critical／High清零要求；以下记录保留提案来源和设计经验，不再作为当前验收规则。后续英文v8.1已收到，并于10月27日14:23发给Vivian参考，正式确认仍待证据。** 10月23日邮件《Planning Tool Phase 1 – proposed UAT acceptance criteria》明确使用proposal并征求意见。内嵌英文v7.1与单独上传版本逐字节一致，是同源证据；中文v7.0为对应参考稿。两份工作簿的模块确认格和问题记录均尚未填写。

### 10月23日历史提案的核心口径

- **三条规则**：本模块全部测完；关键场景由业务用户本人执行且全部通过；再按未关闭问题判定。关键场景包括权限／锁定实测、关键数字对数、Topline预演等。不能仅凭低扣分或没有登记问题判断通过。
- **按模块计分**：P1／P2／P3／P4分别扣10／5／2／1分；问题全部关闭为Pass；存在未关闭计分问题、总分≤9且无P1为Conditional Pass；≥10分或任何P1为Fail。前两条测试条件仍须满足。该阈值是Sampson的项目提案，不能表述为全球行业统一标准或Ivy已接受的条件。
- **六个模块独立判断**：基础与控制、P&L输入、费用与CAPEX、库存与OTB、BS与现金流、合并与报表。所有模块均达到Pass／Conditional Pass才形成上线建议，不能用总平均分抵消失败模块；附件另要求P2在上线前关闭。模块判定、签收、上线建议和最终上线批准是不同状态。
- **按业务后果分级**：错误数字或关键控制失效属于P1；功能失败但存在经关键用户测试、仍能得到正确数字的临时办法可为P2，无已测临时办法则P1；P3／P4限于数字和控制正确时的易用性／外观问题，误导读数的标签或单位不能简单降为外观问题。例子须来自当前PT：越权改其他市场数据、集团RSV与市场合计不符、覆盖6月Actual误改4—5月。
- **一个台账、分工填写**：测试用户只填模块、测试内容、问题描述、二选一影响类型、提出人；Sampson＋Dennis在分级会补类别、严重度、负责人和目标日期。模块负责人只确认“测完”“关键全过”，其余从台账计算。修复后待用户复测仍属未关闭；复测失败重新打开。非缺陷事项分流到变更、Phase 2、数据修正、培训、脚本或重复问题处理，不等于无需跟进。
- **流程与时限均属提案**：准入检查→业务用户测试→修复与复测→第二轮关键控制回归及Topline预演→模块判定；失败返回修复。附件提及原测试人1天内复测、1月11日Topline预演及向Karen／Patrick提出上线建议；这些不是本轮新增获批排期、SLA或授权。中图“修复复测后5个工作日内重判”与英图“Fix, retest, re-decide within 5 working days”起算和覆盖范围不同，待确认后再固化。

### 今后默认采用的设计方法

1. **先让管理者一眼看懂如何判定**：首页突出少数核心规则、模块结果和下一步；详细定义放规则页，事实放台账。用户已明确反对过度复杂、要求直观清晰、逻辑严谨、突出重点和效率。不要因追求全面增加大量闸门、重复填报或长篇理论。
2. **把复杂性留给公式和分级者**：单一台账驱动汇总，测试用户报告事实，专家统一判断类别和严重度。少填字段不代表省略关键控制；量化指标必须能改变决策，且清楚说明分母、状态及统计范围。
3. **统计直接服务上线判断**：按主题／模块查看未关闭问题的严重度、负责人及修复／复测状态，保留测试覆盖与证据。10月27日起不再沿用v7扣分阈值或四级分级；Critical／High必须关闭并复测通过；v8.1原稿已写每模块Low≤2，10月29日最新讨论要求修改为Low≤3，文件修改、与Dennis对齐、正式认可及暂时关闭例外边界仍待确认。UAT结果须与主数据、历史数据、培训准备及账号就绪一并判断，不把五项上线准备误当成旧稿的扣分步骤。
4. **流程图直接说明行动**：统一字号、短标签，清楚展示测试、记录、分级、修复复测及上线判断。图与正文采用同一套最新规则；旧v7五步及三结论图形仅作历史参考，不能让旧计分结果继续驱动新版。Illustration优先用当前项目的具体例子，避免装饰性复杂图形。
5. **邮件先讲目的，再给规则，最后请求意见**：本次邮件围绕高效追踪、可量化的模块签收、分值及上线前提展开。给Ivy的说服力来自可核验的数字、控制、责任和证据，不推测个人心理，也不把发送提案当成获得认可。
6. **参考方法必须经过项目筛选**：联想材料只迁移准入、业务用户执行、缺陷分级、复测闭环及签核方法，不迁移其业务知识。全球案例用于支撑方法，不能冒充当前项目批准。Phase 1／2及已确认费用明细范围继续按PT原始证据判断。

### 复用模板时保留的核对点

以下保留10月23日v7原件的只读核对结果，便于追溯旧公式局限；10月27日要求改为无扣分方案，旧表须另行修订，本轮未修改工作簿。自动结果是管理辅助，不能替代实际测试证据和人工签收：当前“Open issues”按扣分>0统计，未计分的数据／培训等事项及批准暂时关闭项不会进入该数，不能将0直接解释为全部记录已解决；“Waiting for Novus fix”按未关闭计分数减待复测数推算，不等于逐条确认Novus责任。严重度未定时数字／控制影响暂计5分，潜在P1仍须及时判级；暂时关闭须有真实审批，不能仅选择状态就证明批准。修改模块、权重或扩展行数时须连同固定六模块范围、10分阈值及P1统计公式一起核对，不能照抄“改规则页自动全部生效”的说明。

来源：邮件`libfile_18ccbde634e08191ae75d973ee3d46f5`；英文《Planning_Tool_UAT_Acceptance_Criteria_v7.1_EN.xlsx》`libfile_af76e20df9f88191a53715355226a295`；中文《Planning_Tool_UAT验收标准_v7.0.xlsx》`libfile_1483b4bfca00819186a71e3689fe1efe`。已读取邮件正文、工作簿三页文字／公式及中英文流程图；本轮更新此共享记忆，不表示GitHub、Linear、Pages、定时任务或外部追踪表已同步。


## Planning Tool 10月21日会议更新

本节更新于2026-10-22，依据三封10月21日会议纪要邮件。会议日期及邮件日期均为10月21日，不能用上传日期替代。会邀标题中的“sign off”是会议目的，正文仍有修改、复核和未决事项，不代表已签收、UAT通过或上线。收件人及受邀人员不直接等于实际出席人。本轮没有新增AISF／DSC接口上线或Phase 2启动批准证据。

### P&L与SG&A

1. **名称与排序**：HY改为Half Year，RSV and Volume改为Topline；货类顺序对齐集团合并报表，费用顺序对齐财务惯用展示。Dennis、Yetta、Sampson安排约1小时逐页核对；Aaron等财务同事确认排序，重点为Gem-set子项及Pt/K下的Others行；Dennis落实确认后的修改。上述仍为待办，无明确截止期。Aaron为本次正文明确责任人，不能因其他任务曾删去其名字而在本事项删除。
2. **时间维度**：修正月份所属财年；拟使用日历月及年份标签，季度、半年标签保持一致并兼容Excel。Dennis与Issac核对时间维度重载方法及跨年财年映射；最终标签格式和实施待确认，不把日历年直接当财年。
3. **门店与销售汇总**：按类别及总计显示门店数，明确P&L与Store Concept中的期末门店数标签；勾稽期初、期末及经营模式之间的门店转移。录入自营与加盟数据后，系统可生成中国内地层面SSSG和ASP，无须再录内地合计；实际计算仍需核验。“经营模式转移”指门店，不能扩写为库存转移规则。
4. **Collection平衡公式**：Non-collection／Others RSV＝Total RSV－各Collection RSV合计。Dennis保留平衡公式，并验证Total RSV改变后差额自动更新；尚无测试通过回执。
5. **P&L与SG&A展示**：SG&A顶部参考行由NOP改为Revenue，与底部SG&A／Revenue比率一致。提供千元及百万元P&L视图，默认汇总、按需下钻；金额仍按完整货币单位录入，Dennis按科目配置显示单位，门店数不缩放。选定报表的金额单位在下钻时保持不变，系统不按组织层级自动切换单位；邮件未指定币种。

### 库存报表

以下保留10月21日历史讨论。价带阈值及本轮正式跟进以“Planning Tool库存报表与最终纪要更新 2026年10月27日”为准；旧200,000要求及待选上传方案不能直接作为最新规格。10月27日邮件未保留Total／reference输入说明，不据删文推定旧方案已配置或撤销。

1. **布局与比较**：直接显示主要货类，支持自营与加盟比较；通过Level、成品／原料、Version选择器切换，避免同时展开全部维度。Dennis修订并核验起止期间、当前／比较Forecast及Actual、Comparison、% Comparison列，详细布局待确认。
2. **金额及数量报表提案**：拟分别提供Value与Quantity报表，Finance重点看金额；每张报表内部的库存余额、周转及单店库存须采用一致口径。Dennis准备初稿；周转月／天选择器的行为仍待验证。
3. **集团及市场视图**：COGS、门店数可不在默认页面显示，但须保留供计算及P&L勾稽。库存调整、拨备等明细只在Group层展示，不下展至市场；Gold Loan Balance为集团关注项，不必放在市场视图。Dennis、Elsie核对两层视图。
4. **价带目标**：除总体库存外，预算需提供单价低于200,000货品的库存金额及对应周转目标。Dennis先增加价带维度／筛选器，占位名称ASP Range；正式名称和分类准则待确认，不能据名称认定为按平均售价分组。币种、估价口径及恰好等于200,000的归类未完整明确。
5. **上传及汇总方案未定**：方案一为两个价带分别上传、系统汇总Total；方案二为输入Total及低于200,000部分，以动态公式推算剩余部分。若Total与明细各自独立输入，系统不会自动关联。Elsie咨询各市场预算编制同事，争取UAT前反馈；Dennis据结果配置。后续改变联动方案需要额外调整，不能写成已选方案或已完成配置。

### BS／CF及库存输入页面

1. **CF修订链**：按Karen要求分开经营与融资／投资现金流，区分生产用金采购与归还Gold Loan的购金，未明确每种购金最终归入哪一行。当时要求先修改格式、Currency realignment由系统计算，其他行仍为输入；11月2日报表邮件后续明确期初两明细及首个Forecast月正／负调整输入，当前应结合新要求核对自动计算和录入分工。Dennis先导出现模板保留既有修改→Arthur／Jay提供修订稿（10月22日为目标）→Ivy审阅→Vivian最终检查→Dennis更新模板并重新配置Currency realignment→再审阅。后续进展：10月22日Dennis已发系统导出模板，10月23日Vivian已提交K列修订并要求Dennis重导入，见“CF修订稿提交与系统重导入”节。各审阅节点的正式关闭、系统导入、Currency realignment重配及最终确认仍无回执。
2. **库存输入与显示**：数量和金额同页，保留Unit cost和库存KPIs，周转同时显示天与月。Offline Jewellery按Store type拆分；不适用Store type的场景如电商使用Uncategorized。Dennis移除周转显示限制。当时需与Nana、Zoe确认200,000价带输入及汇总方式（10月27日阈值已改为100k，当前跟进见该日更新）；精确边界及此项具体跟进负责人待确认。前一场Elsie负责收集市场意见的安排继续单独保留，不据此替后一场未指定的执行角色补名。
3. **OTB分类**：成品保留Watch等适用货类，移除Service Income、Jewellery Trading等不适用项；原料按材料类型分类，含Gold，Gold再按拟生产产品用途细分，不能直接套成品层级。Dennis调整原料层级、顺序及适用项；英文名称在会中已更新，Vivian、Sampson按Elsie确认名称检查系统显示及遗漏。名称更新不等于所有分类配置和页面复核完成。
4. **语言及UAT**：Phase 1页面标签统一英文，修正拼写、大小写及命名；非财务用户的中文／双语标签在后续阶段评估。项目数据可含中文。Vivian、Sampson检查页面标签；A&P UAT纳入繁中、简中、英文及混合语言项目名的导入与显示，测试人员随UAT分工确认。
5. **审阅安排**：CF待修订模板在系统中重导入后进一步确认（10月23日修订稿已交Dennis，导入完成待回执）；库存报表与输入模板分开审阅。若库存页面标签核验完成，可能无需再次重复审阅输入模板，是有条件安排，不是已取消复核或已签收。

### 复用时须保留的逻辑

- **输入页面与报表是两个对象**：金额／数量同页为库存输入／页面要求；分开Value／Quantity报表为此前报表讨论提案。后续邮件明确库存报表另行审阅，不能直接判为冲突、覆盖或已取消；最终报表布局仍待确认。
- **业务口径与显示格式分开**：金额显示单位不改变输入值，隐藏COGS／门店数不删除计算基础；更改标签不代表完成财年映射、层级或公式校验。
- **Total与明细必须有清晰依赖方向**：价带两种方案的核心是明确哪个值输入、哪个值计算；独立输入的总额和分项不会自然勾稽。此为对会议问题的逻辑解读，不是新增方案决定。
- **不能补造公式**：三封邮件没有完整确认库存周转、Unit cost算法或DSC库存所有权规则；沿用既有待确认边界。门店转移不等于库存权属转移。

### 新证据来源

- 《回复_ _Placeholder__ Planning Tool - Inputs_Dashboard sign off_ P&L and SG&A.msg》：正文Ref.1—5；`libfile_944f1266b9008191aa59730c107f5e63`。
- 《回复_ _Placeholder__ CTF Planning Tool - questions on Inventories Report.msg》：正文Ref.1—5；`libfile_9e8c55d445808191a520b74c1ab16b61`。
- 《回复_ _Placeholder__ Planning Tool - Inputs_Dashboard sign off_ BS _ CF _ Inventories.msg》：正文Ref.1—5；`libfile_09ba3e25dbf48191a87fd98fdc9965f3`。

本轮新增事实写入此共享记忆；未据此宣称GitHub、Linear、Elsie追踪表或定时任务已同步。


## CFO的B/S与Cashflow审阅要求 10月16日邮件补充

2026-10-23补读《B_S and Cashflow review.msg》的正文及4张内嵌报表截图。邮件由Vivian于2026-10-16发给Dennis，抄送Sampson；10月23日为本轮吸收日期，不是邮件日期。Vivian说明这些是CFO审阅B/S和CF时关注的内容，作为Planning Tool管理层报表的需求参考，不代表系统已实现或已签收。B/S截图标题为September，未明确年份，且只展示行标签，不能当成当期实际数。

### 共同的比较列

- B/S：Current Year（budget or forecast）、Last Year、YOY $、YOY %。
- CF：Current Year、Last Year、YOY $、YOY %；邮件未对CF本年列另行明确Budget／Forecast选择方式。
- YOY $为同比金额差额列，不能据“$”认定币种为美元。B/S样例标示HK$ million；不据此将CF或所有系统报表统一成港币百万元，也不改变10月21日“完整金额录入、按科目设置显示单位”的要求。

### B/S审阅内容

| 层次 | 截图列示的指标／项目 |
|---|---|
| 非流动资产 | Property, plant and equipment；Lease assets (non-current) |
| 流动资产 | Inventory；Trade and other receivables；Bank deposits and cash equivalents |
| 资产合计 | Total Assets |
| 流动负债 | Trade and other payables；Lease liabilities (current)；Bank borrowings (within one year)；Gold loans |
| 非流动负债 | Lease liabilities (non-current)；Bank borrowings (more than one year)；Convertible bonds |
| 权益合计 | Total equity |
| 补充债务与流动性信息 | Total Borrowings & CB，下列Bank borrowings、Gold loans、Convertible bonds；Bank deposits and cash equivalents；Net debt；Working capital (Net current assets) |
| 营运效率KPI | Days of Sales Outstanding (DSO)；Days of Payable Outstanding (DPO)；Days of Inventory Turnover (DII)；Cash Conversion Cycle (CCC) |

Net debt截图注明“Total Borrowings + CB - Bank & Cash Equ.”。复用时须核实Total Borrowings、CB及现金范围，尤其不能将已含可转债的“Total Borrowings & CB”再加一次CB。该防重复说明是口径核对方法，不是邮件新增决定。DII名称按原图保留；DSO、DPO、DII、CCC及Working capital的具体系统公式、平均／期末余额和期间天数等未在邮件完整定义，不自行补成已批准口径。

### Cashflow管理层视图

截图按以下顺序展示：

1. Operating cash flows before movements in working capital，注明“PBT + non-cash adj. items”；Lease paid；Net cash from (used in) inventories；Net cash from (used in) other operating activities；Capital expenditure；Pro forma free cash flow。
2. Net change in bank borrowings；Net change in gold loans；Net proceeds from convertible bonds；Dividends paid；Dividends received；Other movements；Net cash outflow used in acquisition of subsidiaries；非控股股东出资及对非控股股东的偿还相关行。
3. Net increase (decrease) in bank balances and cash；Cash and cash equivalents (opening)；Cash and cash equivalents (closing)。

图中后两项非控股股东相关行的英文尾部被截断，按可见含义记录，不补写完整账户名称。Pro forma free cash flow为样例明确要求展示的管理层小计，邮件未提供完整计算公式、项目纳入范围或符号规则，不直接套用一般FCF定义作为CTF系统规则。

### 映射要求与后续状态

- Vivian提出，CFO视图中的部分项目可能不在现有CF statement中，可先映射系统中最接近的项目。这是映射方向，不能认定相近标签在业务含义上已完全一致，或将缺项当成零值。可复用的核对方法是逐项确认来源、包含范围及差异；映射结果和缺口确认仍待证据。
- 本邮件供Dennis理解CFO报表需求，Sampson为抄送；未指定新的完成期限、签收人或测试分工，不能扩写为Sampson承诺交付。
- 本材料早于10月21日CF修订会议。截图作为管理层关注项目与比较列的参考；CF分类、购金用途区分、Currency realignment重配和复核要求继续按10月21日记录处理，修订结构参考10月23日Vivian指定的K列提交稿及未结项，并结合11月2日报表邮件的命名、期初明细及调整输入要求，不用旧样例覆盖后续要求。已确认10月23日修订稿交Dennis；Arthur／Jay是否按10月22日目标完成及各正式审阅节点是否关闭，仍无独立回执。
- 底层逻辑：CFO需要把资产负债余额、债务和现金水平、营运效率及现金变动放在同一套本年／上年比较中判断；管理层展示项与系统科目不一定一一对应，因此需要核对映射与小计。此为对需求的学习解读，不是新增会议决定。

来源：《B_S and Cashflow review.msg》，`libfile_001bac1302488191845b82f4b48decf0`；正文及image001—004.png。本轮仅更新共享记忆，不表示GitHub、Linear或其他追踪表已同步。


## Planning Tool历史基础与近期补充

以下为本轮重新核对的长期需求和近期材料，保留各自证据日期；历史要求不等于当前已配置或验收。当前事项优先参考本页后续有明确日期的更新，库存事项以10月27日最终邮件为最新正式基线；用户后续明确更正优先。

1. **阶段与范围**：Phase 1定位为提交、汇总、基础公式／比率、版本管理及报告，不包含外部数据集成；同表平衡公式不等于跨模块驱动模型。6月17日范围材料把AI SF集成列为Phase 3，9月16日补课稿对P2／P3划分不确定，不能据口述认定正式分期已变。集成及驱动能力的具体交付阶段须按正式范围核实；9月旧排期不覆盖后续已核实的4月约束。Ivy在6月23日要求追踪范围外新增及P1／P2前移、后移事项，已讨论但延期内容不自动成为新的CR；涉及预算须与ICC对齐。来源：6月16／17日Kick-off、6月23日Scope & Timeline、9月16日Dennis catch-up及9月17日OTB／Inventory邮件。
2. **版本及粒度治理**：Ivy于6月30日要求P1／P2版本控制逻辑一致，区分正式提交版与sandbox／scenario版，定义触发条件及市场向集团汇总，支持COA、月度、实体对账。规划粒度与预算控制粒度不同，不能把Cost Center映射完成当成预算下拆、SAP／EAS集成或控制已完成。周跨月分摊、日／周输出和CTF日历仍需核实；9月16日邮件中的周首／尾分段方案只是初步讨论。来源：《Version Control & Submission》、7月6日Structure、8月4日及9月16日邮件。
3. **Phase 2战略规划诉求**：9月15日讨论、9月17日邮件明确：年度三年战略规划按Store Concept，以新开、关闭、现有店SSSG、翻新、经营模式转换五个组成部分自下而上生成RSV；RSV之后的Revenue→COGS→SG&A→NOP／NP沿用driver-based逻辑，年度与月度分模块／表。希望只改1—2个驱动即重算全链路并比较多个情景；下一年8月战略规划周期前可用为业务诉求，非已承诺交付日期。原始邮件与中英整理稿为同源，不叠加当作独立证据。
4. **P&L稳定口径**：10月8日邮件明确Homeware为非珠宝家品货类，CTF Home为跨货类系列；TF投资金两行合并，继续不纳入SSSG。整体ASP＝总RSV÷总数量；SSSG保留本年／上年可比销售与数量基数，关店后剔除对应上年销售。报表按Topline／Mix→Margin→SG&A→NOP等结构组织。修订完成与计算验证另核。来源：《FP&A Planning Tool - demo - P&L dashboard & comparison》及对应中英纪要。
5. **Scorecard与UAT治理**：Anita于10月8日已向Vivian发送MLC Budget／Forecast topline scorecard，邮件列明Store Age、不同来源REV和区域指标，并请求Phase 2考虑；不能继续只记“Anita待提供第一版”，也不等于完整模板评审或实施批准。Vivian负责分享既有模块追踪表。Ivy同日提出Vivian／Dennis先列UAT场景，FP&A补充，Dennis再编测试步骤；当日部分P&L及全部B/S未获FP&A签收是10月8日快照。设计反馈、供应商完成、复核、业务签收、UAT和上线批准分开判断；登记表的Status、VL Checked、FP&A sign off不能互换。来源：《scorecard of budget & forecast_MLC》《list of changes after demo & status》及Novus登记表。
6. **范围登记表的特殊事项**：所附《Novus_OutOfScope_Progress Register_v1.xlsx》记录A&P、IT Spend、Professional Fee项目明细免费纳入P1，模板继续考虑P2复用；实际数／o9集成、预算推送SAP／EAS等另列后续阶段，但不据登记表单独裁定正式合同分期。IFRS18另有FY28 Budget P&L在P1调整格式的T&M询价记录、向Andy询价及FP&A pro-forma预计12月初的安排；不能一概归为P2，也不能写成报价已接受或已交付。登记表生效日期及当前状态须核实，重复O6编号不能作为唯一事项标识。
7. **CAPEX／IT Spend口径（10月15日）**：A单批准金额按项目开始期间汇总；折旧从资本化日期起算；付款按各期付款月份形成现金流计划，付款时间不决定折旧或费用确认。Office折旧列SG&A，PSC折旧列COGS。共用上传字段前置，名称／选项／顺序一致，业务字段后置；Sampson收齐模板提统一建议，Dennis对齐A&P部门维度并验证上传／报表能否不同列序。IT Spend同表含CAPEX／OPEX，按Expense Type映射；项目名／编码拟改为系统下拉维度。项目预算、上年支出及维保追踪是时间不足则纳入P2，非全部已定延期。来源：10月15日CAPEX & IT Spend邮件及同源中英纪要。
8. **付款自动化边界（10月15日）**：金额已按比例拆分，日期当时手填；拟按项目开始日＋标准间隔自动计算并允许个别项目调整。2／3／4／5个月仅试算，正式间隔待确认；当时最多四期。参数维护层级、跨年度／版本继承及业务自助维护尚需确认，增加期数需供应商调整公式和汇总。10月15日纪要下钻为年度总额→类型→市场；后续用户已明确的门店原型路径“用途→Market→Approved／Budgeted→项目”、保留Approval view，继续作为原型要求，不能用旧纪要覆盖；原型要求不等于系统实现。
9. **成本中心提交及导入进展（10月21—22日）**：Sampson已向Dennis发送《Cost_Center_Mapping_List_20261020 updated.xlsx》，抄送Vivian；仅关注Cost Center Mapping页，红色行因restricted／deprecated可忽略。四列为Cost Center Name、Cost Center Code、Parent、Short Name (optional)。当前文件已包含Parent，早期“Parent可以先留空”为准备阶段指示。工作簿另有Sheet1保留业务原始父子信息。10月21日提交邮件本身不证明导入；后续《RE_ Preliminary Disscision on Planning Tool phase 1 UAT.msg》中，Dennis10月22日15:16明确确认已在Sampson协助下导入Workday Adaptive。当前可记供应商确认已导入，但不代表Parent已全量复核正确、红色行已从系统剔除或业务签收完成。来源：《Planning Tool_CC mapping list with Parent.msg》、对应更新工作簿及EAS原始工作簿，以及本轮UAT准备邮件。
10. **历史库存分类与成本层次**：历史材料区分市场normalized与集团reported／WAC及拨备层次，Inventory实体与OTB分部粒度、原料与成品分类不能直接逐行等同；10月21日集团／市场报表分层及原料层级要求应沿此方向进一步核验。金额、COGS、重量、拨备及币种口径须配对后才可计算或比较周转。上述为历史设计与待验证关系，不据此补造本轮未确认的周转公式或DSC算法。来源：6月17日、7月23日Inventories、8月7日及9月17日OTB／Inventory材料。无日期的《Level Hierarchy.png》仅为Group→Market→Segment→BU→Entity→Cost Centers及Elimination等结构参考，不可直接据图推导当前Cost Center Parent。


## DSC 11月5日周会：UAT确认、分市场签收及上线冲突（2026年11月6日吸收）

以下保留11月5日完整快照与当时计划；11月20日周会补充了回测差异、局部UI进展及港澳／海外建议日程，没有替代本次完整台账或提供正式签收，见本页最新专节。

### 来源与最新节点

来源：Ying Zhang于**2026年11月5日22:51:24（北京时间）**发送的《【DSC】MFP_OTB 业务周例会_20261105_会议纪要.msg》（`libfile_5924db32f8fc8191b4cb2260bb5d2eb5`）及唯一内嵌附件《CTF × o9_数字化供应链项目_MFP_OTB业务周例会_v20261105.pptx》，共12页。本轮读取完整正文、发送属性及全部PPT页面，并与本页10月29日、10月30日、11月2日记录对照；没有新的独立问题Excel或逐项复测原件。11月6日为吸收日期，邮件对象保存时间不改写会议发生日。PPT第4、11、12页标记为隐藏页，保留其历史背景，不默认作为本次现场展示内容。

邮件称UAT持续约3—4周，主要业务流程及脚本基本完成、总体通过情况良好，遗留问题主要涉及财务目标上传后数据一致性及功能优化。这是供应商的进度说明，不等于全市场、全脚本已通过或客户正式签收。

| 节点 | 11月5日材料中的最新计划 | 与旧记录衔接及证据边界 |
|---|---|---|
| 2026年11月6日 | UAT问题及测试结果**阶段性确认**，PPT列结果确认／UAT总结 | 不再无条件沿用10月29日“完成全部测试及问题处理”的表述；尚无阶段确认已完成的回执。 |
| 2026年11月13日 | UAT Sign-off目标 | HKM／ID数据及分市场签收范围仍未定，日期不是签收已完成或可行性已获确认。 |
| 2026年11月19日 | Go／No-Go会议，P3、P10一致 | 取代10月29日PPT的11月18日作为当前计划；不等于已作Go决定。 |
| 2026年11月27日 | 上线准备完成目标（P3） | 仍是计划。 |
| 2026年11月30日 | Release 1切换上线目标 | 两项P2上传问题预计12月底解决，与上线条件存在直接冲突，尚无获批例外或改期决定。 |

**签收治理**：可见P10仍将测试范围、脚本完整性、结果通过程度、Defect／问题优先级和解决程度（P1／P2关闭），以及无法上线前实现的新需求的优先级、方案和计划列为签收输入；拟签字人仍为**Elsie／集团财务、Brenda／集团商品、军爷／资讯及通讯应用**。11月5日邮件由o9与Elsie跟进验收标准，不表示Elsie成为全部模块唯一签核人。既有P1／P2上线前关闭要求未见获批变更；隐藏P4仍保留该要求。不能把P3／P4可对齐计划直接套用于P2，也不能套用Planning Tool的Critical／High／Low或0／0／3门槛。

### 两种统计分别使用，不能当成统一通过率

**问题状态（邮件及可见P6一致）**：71项＝Closed 47＋WIP 11＋Pending Confirmation 7＋ADO 4＋Pending Discussion 2；未关闭24项。Closed占比66.2%仅是问题清单关闭比例，不是业务脚本通过率、财务口径接受比例或UAT签收率。

- 本次Closed 47与10月29日Excel实计一致，不能称为相对该Excel“新增关闭3项”；10月29日邮件／PPT的44与当时Excel的47仍是历史快照差异，本次对齐47不倒推旧差异原因已查明。
- P7—P9仅列24项未关问题，没有47项Closed逐项清单或对应关闭／复测证据，不能仅凭总数相同认定与10月29日的47项构成相同；旧中文翻译ADO **1013345**本次未列，也不自动等于已关闭。
- 本次用WIP、Pending Confirmation、ADO、Pending Discussion描述未关项，不能按旧Open／In Progress等名称直接一一映射，亦不能因为不再单列Open就宣布旧Open全部解决。
- 隐藏P4仍留总体63.2%、P2 45.45%、P3 64.1%、P4 61.9%及“11月4日SteerCo前更新”等旧文案。新汇报采用可见P6的47／71；旧文案不作本次新统计，也不证明SteerCo已举行。P4提及11月6日沟通完成，不能在11月5日材料中据此认定未来节点已完成。

**测试脚本行数（可见P5的供应商汇总）**：

| L2流程 | 脚本行数 | 通过／未通过 | 表中UAT Owner | 表中确认日期（2026年） |
|---|---:|---|---|---|
| 导入财务目标 | 9 | 8／1，未通过原因为数据上传不一致 | 卢傲环 | 10月19日 |
| 制定商品目标 | 10 | 10／0 | Caroline | 10月14日 |
| 输出MFP年度目标 | 6 | 6／0 | Caroline、卢傲环 | 10月14日、21日 |
| 输出成品OTB年度预算 | 23 | 23／0 | 黄元凤 | 10月20日 |
| 输出财务视角成品OTB滚动 | 31 | 31／0 | Caroline、卢傲环、黄元凤 | 10月14日、15日、21日 |
| 合计 | **79** | **78／1** | — | — |

这里的79是**脚本行数**，不擅自改称79个独立测试用例；确认日期均在10月，不写成11月5日全量复测通过。不能据此证明港澳／印尼实际数据已完整覆盖，不能替代11月2日尚待确认的财务目标导入范围，也不将10月29日按L3或旧脚本计算的数量改写成同一分母。供应商汇总、原始测试证据和正式签收分开保留。

### 24项未关闭问题的当前状态与时间

P7—P9是本次未关闭清单。“谁提出”列仅表示提出人，不能当作修复负责人；下表责任说明仅采用邮件行动或Review明确表述。

**11项WIP均列Due Date为11月30日（P7）**：

| 问题／组别 | 数量及等级 | 最新说明与边界 |
|---|---|---|
| PY改FY、中文简／繁／英文Display Name、Sales Channel L1等命名 | 3项P3 | o9建议月底调整以免影响当前数据；渠道命名的旧11月6日到期日已变为11月30日。未证明配置或用户确认完成。 |
| 报表Dimension Display Name精简 | 1项P4 | 同样建议月底处理，避免影响当前数据。 |
| 中模回仓Rolling WOC／Turnover与目标比较、回仓件数×牌面单价、一键复制Bottom Up OTB至Top Down Plannable Receipts、DP买货增加件数周转 | 4项P3 | Review均列依赖DP，未证明依赖解除或功能交付。 |
| DP区分HJ标签 | 1项P3 | 依赖ICS数据情况，不因旧文案“PBI正在加”而认定已完成。 |
| **RO／PO与On Order取数** | **1项P2** | CTF项目组表示正在解决、拟上线前解决；10月14日RO预计起货、10月19日RO积压及10月22日按PO取数／ICS治理的历史意见仍留在行内。没有新的已选Plan B、RO／PO数量已对齐或预算占额验证完成证据。 |
| 汇率切换 | 1项P3 | o9 Review新写“**方案确定，待配置**”。仅能记供应商所报方案状态，未给出所选技术A／B、完整币种／汇率规则或客户批准记录，不能认定10月29日技术方案B的所有细节均获批，也不能认定功能已配置。 |

**7项Pending Confirmation（P8）**：o9已提供配置、解决方案或Workaround，仍须用户逐项验证确认。

| 问题 | 等级／Due Date | 本次增量与验证边界 |
|---|---|---|
| Planning Month／Display Name新模板 | P3／11月6日 | 11月4日更新为新模板待用户确认，并讨论数据初始化；下载模板可修改UI可编辑字段、不能新增数据的既有边界仍保留。 |
| 门店目标数量／转营计划优化及次新店Measure | P3／10月30日 | o9称配置完成、已通知用户确认；非用户已接受。 |
| 有RSV但缺积分率等参数的Exception报表 | P3／10月30日 | 同上，仍待验证异常识别及输出。 |
| Create Version／Delete Version | P3／10月30日 | 同上，不推定版本保留／删除权限及结果均已通过。 |
| 市场筛选联动区域 | **P2／10月30日** | ADO **1016619**；11月2日更新称列筛选器可按市场限制区域，但**与Subtotal功能不兼容**，待用户feedback。是带功能取舍的方案，不是两个功能同时满足或已关闭。 |
| 月／周全部展开、折叠 | P4／10月30日 | 11月2日已提供Workaround，待用户feedback；不是原生功能已实现。 |
| 财务目标清空按钮 | P3／10月30日 | 本次为Pending Confirmation，10月29日Excel曾列Closed，保留状态变化但不猜测重开原因。按10月28日澄清清空**本月及未来月份的目标**、再整月上传；不得沿用行首旧“当周到未来周”，也不能扩大为删除历史Actual。 |

**4项ADO及2项Pending Discussion（P9）**：

| 问题 | 等级／状态／Due Date | 本次说明 |
|---|---|---|
| Planning Year Subtotal无法冻结 | P4／ADO／11月30日 | 当前功能不支持；11月2日登记VOC **1017346**，不是已有可用修复。 |
| Attributes布局占比过高 | P4／ADO／11月30日 | 当前功能不支持；11月2日登记VOC **1018231**。 |
| 财务目标部分上传成功、RSV展板未同步更新 | **P2／ADO／12月30日** | BUG **1011974**，Review称预计12月底平台升级后解决；由旧11月13日预期延后。 |
| 上传失败明细下载为空、无法识别失败行 | **P2／ADO／12月30日** | 同样预计12月底平台升级后解决；本行未给新的独立ADO编号，不借用上一行BUG号。 |
| 加盟批发库存／财务周转 | **P2／Pending Discussion／10月30日** | 待业务团队确认方案；10月15日不含加盟商自有库存的原则不能当作已批准10月30日机械双扣公式。 |
| 牌面价转成本或直接成本计算OTB | **P2／Pending Discussion／10月30日** | 待业务团队确认方案，差异分析未完成。 |

按24行Due Date重新计数：**10月30日8项、11月6日1项、11月30日13项、12月30日2项**；即15项晚于11月13日目标签收，2项晚于11月30日目标上线。前两项日期不是新承诺，尤其8项仍列已过日期，需重新确认处理时间。当前仍有**6项P2未关**：RO／PO、市场筛选、两项上传问题、加盟库存及牌面价／成本逻辑；状态迁移或有Workaround不自动构成关闭。

**关键排期冲突**：两项P2上传问题的预计修复在12月底，而11月30日上线目标及P1／P2关闭要求仍在。必须把修复／可接受替代方案、复测证据及管理层签收决定对齐；目前没有已批准豁免、降级、上线后补修安排或上线延期证据。“预计平台升级后解决”也不是产品团队保证已修好。15项晚于签收日的统计只提示待解释事项，不自动推导全部15项都是上线阻断。

### 财务口径、海外数据及联合演示

- **加盟库存仍存在未解决的前提冲突**：11月5日邮件继续写财务周转需剔除批发商库存、Ending Inventory识别及扣减规则待确认；11月2日财务则提出，在期初为CTF自有库存、对加盟商的采购／销售流量正确滚动的前提下，期末已自然排除加盟商自有库存，不应再机械二次扣减，并质疑分母直接扣除加盟批发销售。新邮件未解释或调和该冲突，亦无Elsie回复批准；不能用较新的供应商复述覆盖较早的财务反证。沈娜／Sampson跟进及Elsie确认仍待完成；先查清所有权、字段及流量，再决定是否调整库存／周转指标。
- **牌面价与成本价差异分析扩大**：邮件要求重点看**所有黄金类及无系列数据**，再与Elsie讨论。保留11月2日黄元凤协同o9、F类重点复算的行动，并扩展本次明确提出的分析范围；不把“黄金类”自行替换为未经本次确认的字母分类清单。未收到实际差异结果，不把1—2%示例变成实测值或批准容差，也未决定保留双口径或统一财务口径。
- **HKM／ID签收风险更具体**：模板预计“下周中”提供，即11月9日所在周的中段，未承诺具体日；不能把它写成已交数据或某日硬性截止。可能影响11月13日整体Sign-off，**CN单独签收、港澳海外分批验收的范围和量化标准仍须Elsie及管理层决定**。未正式缩减Release 1市场范围，也未批准延期；旧11月10日数据／11月15日暂定安排留作历史，不当作新确认。
- **端到端验证仍是计划**：o9与CTF项目组拟下周组织Finance→MFP→OTB联合演示，检查上下游数据及业务流程衔接。没有会议已举行、E2E通过或PT／AI SF接口已连通的证据；财务目标手工上传过渡及未来集成待定的边界继续有效。
- **金额显示新增要求**：现系统按数值自动K／M／B缩放，下载保留完整数值；沈娜建议增加可选固定K、M或B单位。记录为新增建议／待讨论，不等于已实现，也不自动将历史已Closed的显示问题正式重开。
- **Release 1范围保持，覆盖标记另记版本差异**：本次可见P5包含财务视角成品OTB滚动；隐藏P11／P12仍留完整流程图及灰色Release 2区。新版隐藏P11的**1.5.5场景分析已标粉色（UAT已覆盖）**，不同于10月29日附件未着色的历史快照；新覆盖标记不能替代该场景各步骤的测试结果，也不证明导入问题已关闭。全图含原料、最终商品视角OTB或系统集成字样，不构成新增Release 1范围、接口已上线或所有场景已通过的证据。

### 本次行动与后续复用

| 行动 | 明确责任及计划 | 仍需取得的证据 |
|---|---|---|
| 逐项确认7项Pending Confirmation | o9＋MFP／OTB关键用户；及时沟通关闭 | 用户确认、功能取舍／Workaround接受及对应测试结果，不能只凭“配置完成”关闭。 |
| 对齐UAT验收标准及分市场签收 | o9＋Elsie，提请相关管理层决定；目标仍为11月13日前签收 | 范围、量化标准、财务逻辑结论及正式签字，不能把目标当承诺可达。 |
| 更新WIP／ADO／Pending Discussion状态与预计日期 | o9持续跟进 | 重点解释P2的12月底修复与11月30日上线冲突，核对已过期项目的新计划。 |
| 协调Finance→MFP→OTB联合演示 | o9＋CTF项目组，计划下周 | 实际安排、覆盖市场／版本／数据及演示或测试结果。 |

邮件请对未关问题优先级有不同意见者邮件反馈，以便进一步确认；没有提供已批准的新分级规则、财务接受全部现有等级或逐项重分级的证据。11月2日模板补ASP、导入范围核对及财务口径复核等行动没有获得完成回执的，继续保持未结。

复用原则：问题关闭比例、脚本行通过情况、真实市场覆盖、关键财务算法一致性和正式签收是不同证据；“方案已给／配置完成／产品团队登记”与“用户验证接受／关闭”分开。先核对上线条件与未关闭问题的实际修复时间，再判断签收及上线可行性。以上是对材料的分析，不新增管理层批准、例外或任务指派。本轮仅更新共享记忆及DSC当前快照，其他项目内容及源件保留。


## DSC财务UAT会后六项要求与加盟口径复核 2026年11月2日

**正式会后要点已发出**：Sampson于2026年11月2日17:14:38（北京时间）发送《回复_ DSC O9 UAT Fin Issues Follow-up.msg》（`libfile_0a5ff112457c8191b203982bef98a11e`），要求相关人员关注六项事项，并于**11月5日（周四）MFP／OTB周例会**及时提出。原邀请发送于10月30日15:49，会议安排为11月2日16:00—16:30、Microsoft Teams；不将邀请日期当作本次会后结论日期。邮件发出不等于收件人同意、问题关闭或正式签收。

交叉核对《智能纪要：新录音 6 2026年11月2日.docx》（`libfile_881e3679f3b88191970050accb905da3`）：文档标记录音15:59—16:28，实为逐说话人转写，包含00:41—29:00内容。最终行动与PIC以Sampson已发邮件为主；转写补充背景、未决意见及证据限制，不能恢复为邮件已承诺但未列明的事项。

### 已发邮件的六项要求和责任

| 序号 | 要求及当前进展 | 后续行动／PIC／节点 |
|---|---|---|
| 1 | **加盟批发库存口径**：财务认为期初库存仅含CTF自有部分，进货及销售均包含对加盟商的批发；若上述流量正确滚动，期末自然不含加盟商自有库存，无须另行扣减。该解释直接挑战10月30日o9“双扣”提案的前提。 | **沈娜、Sampson跟进，仍需Elsie确认**。邮件请Elsie知悉并关联旧邮件，不等于她已批准或供应商已完成算法修改／验证。 |
| 2 | **牌面价法与成本价法差异**：即使1—2%的示例差异，按规模放大也可能有较大金额影响；F类与其他类应分别看。转写称o9数据尚未准备好，复算待其就绪。 | **黄元凤协同o9**，按系列／业务分类、重点F类测算，提交周例会由管理层决定保留双口径或以财务口径为准。1—2%不是实测结果或批准容差；上线后线下核对受季节性及观察周期限制，不能据讨论认定可替代事前测算。 |
| 3 | **用户验收标准**：财务认为o9现有P1—P4表述偏技术，关键计算逻辑和财务／业务口径应纳入签收判断，相关逻辑与口径应对齐后再上线。 | **全体关键用户**检视所提问题的等级及描述，在**11月5日例会**提出意见。尚无获批的新分级定义、映射或逐项重分级结果。 |
| 4 | **港澳／海外测试与11月13日签收风险**：邮件总述“本轮UAT除HKM及海外外均已覆盖”；转写进一步说明海外数据预计月中才齐，完整细致核对仍待实际市场数据。 | **卢傲环**视情况在周例会提出时间风险。签收可行性尚未确认，也未有正式延期或缩减市场范围决定；不能把邮件“已覆盖”理解成所有CN步骤已通过，须结合第6项的导入范围待确认。 |
| 5 | **财务目标补充ASP**：邮件明确已与Elsie确认以ASP反算件数；现行港澳及海外销售目标模板未含ASP。 | **卢傲环**通知港澳及海外财务团队在目标中补充ASP。是补充输入要求，未证明模板修改、数据提供、导入或复测完成；不重开既有ASP方向，也不把新安排扩为所有算法均已完成。 |
| 6 | **财务目标导入测试范围**：财务OTB计划测试人确认覆盖市场、线上／线下及业务分类；目标导入部分的覆盖仍待核实。 | **沈娜与Rita**确认财务目标导入的测试范围，**周例会前反馈**。不能把OTB结果页覆盖推导为全部数据导入／完整性测试已完成。 |

### 加盟库存和周转分母的新反证

转写08:17—12:46的财务解释以**CTF库存所有权及进销存滚动**为出发点：期初包含属于CTF的中央仓和门店库存；为满足加盟需求而采购仍是CTF进货，卖给加盟商的部分已作为CTF销售流出；未卖出且仍属CTF的货留在期末。按这一前提计算，期末不应再机械扣一次加盟商库存。供应链若为了终端需求与补货而观察加盟商自有库存，属于另一观察范围；仍须查明o9的实际期初、采购、销售及期末字段是否按相同范围衔接。

转写26:29—27:16另明确提出：**财务周转分母不应直接减掉加盟批发销售**，因为对加盟商的批发本身也是CTF销售；讨论提到整体销售对应成本。此点比已发邮件第1项更具体，须标为会议中的财务核对意见，而非Elsie已批准的完整计算公式。转写将RSV／REV等缩写记作ISB／REE，后一句还有指代不清，**不能据此擅自确定分母字段、COGS转换、币种、期间或天数换算**。

因此，10月30日的以下o9公式继续保留为历史供应商提案：

```text
Reporting Inventory = Total Inventory – Wholesaler Inventory
Reporting RSV Target = Total RSV Target – Wholesaler RSV Target
Reporting Stock Turnover = Reporting Inventory / Reporting RSV Target
```

截至本轮，问题已从单纯“请财务补充库存扣减方法”推进到**先验证是否需要扣减、库存与销售是否同一范围及估价基础**。不能继续把“双扣只差库存识别规则”当成当前已接受方向；也不能反向宣布o9提案已被正式否决、现系统已按财务解释实现，或双指标方案已获选定。Elsie清单Item7继续未结，Item2期初实际成本、Item1 RO／PO预算占额各自保留，不能互相代替关闭。

### 测试覆盖与签收判断的边界

- **覆盖须按模块与市场核对**：转写16:02—16:42仅由财务OTB计划测试人确认其负责部分的分类覆盖，财务目标导入仍需Rita确认。港澳／海外此前使用CN数据尝试导入，只能说明进行过操作，不能替代当地数据的细致勾稽。11月10日第二轮数据、11月15日暂定安排属于此前计划；本会又报告预计月中才齐，均须与11月13日签收目标对齐，不能自动选定一个日期作为新承诺。
- **关键逻辑也是验收条件**：与会者指出期末库存／OTB计算方法及财务、业务双方需求是否满足，应视为重要签收因素；并提出这类问题可能属于P1／P2严重程度，但未正式逐项归级。部分测试人表示只提供了问题描述，等级由o9填写，不能据此认为财务已认可所有当前等级。
- **P1—P4仍与PT区分**：邮件内嵌旧截图写P1严重、P2重要须上线前关闭；P3一般、P4轻微按优先级尽量解决／澄清或对齐预计时间。会上引用Planning Tool三级做参考，不表示DSC改用Critical／High／Low或0／0／3门槛。财务提出的逻辑与口径要求是待对齐的最低使用条件，未形成新的全项目批准标准。
- **不把旧百分比当新进度**：截图P3 64.1%、P4 61.9%沿用旧材料；会上“10个步骤完成7个＝70%”只是主持人举例，不是这些百分比真实计算分母的证明。本轮没有新的完整问题清单或复测记录，10月29日44／47关闭差异及签收排期冲突继续保留。
- **不按口误扩范围**：14:15主持人口述出现原料OTB，并称约六个大主题；该口述不能覆盖10月29日书面Release 1明确排除原料OTB的范围。年度／滚动、财务视角／商品视角及完整流程图的边界继续按已核书面材料。

主持人另表示拟请PM让卢傲环参与周四周例会，以便直接报告市场测试进度；本轮无邀请已发出的证据。转写中Rita被提及有事，收件人包含Rita不等于她出席；匿名说话人5不擅自认定为Zoe、Elsie或其他人。黄元凤、卢傲环、沈娜、张晶（Rita）沿用正式邮件姓名，不能把转写中的袁凤／罗环／瑞塔当作不同人员，也不将卢傲环与陆卓君混同。

### 来源去重与后续复用

本轮另附两封`(1).msg`仍为Ying Zhang原邮件：10月29日22:26周会纪要（`libfile_ecafb174dc008191ab9112fdaa2072e5`）及10月30日12:31加盟口径提案（`libfile_60bc51ae426481918a3c60fda03e9085`），均无新增回复。11月2日是保存／本轮提供时间，不记为两项新决定。周会内嵌附件仍为10月29日问题清单和PPT，用作既有背景；不因重新提供而重复新增问题。

底层逻辑：先把库存所有权、采购及销售流量连成可核对的账，再判断是否需要调整指标；先证明覆盖到真实市场数据、关键算法和业务使用条件，再讨论签收。供应商完成率、界面可操作和业务接受分别留证，双口径也应有可解释的差异及明确用途，不能仅凭新增报表解决算法争议。以上为学习解读，不新增会议批准或硬性阈值。

核对范围：已读取全部邮件正文、发送属性、会后邮件两张内嵌图及完整DOCX转写；原始录音`audio-file (33).m4a`（`libfile_565894c98cd081919927d56273ca97fd`）约29分10秒，本轮未独立逐句复听，缩写及匿名归属疑点已保留。仅增量更新共享记忆及DSC当前快照；其他项目最新内容、源件、Excel追踪表和自动任务未改，也未代发邮件。


## DSC加盟批发库存扣减与Reporting Stock Turnover提案（2026年10月30日）

来源：Ying Zhang于**2026年10月30日12:31:59（北京时间）**发送的《【DSC】关于加盟批发商库存扣减及财务库存周转口径确认.msg》（`libfile_9052276896988191b82aa60cd18c1dc6`），正文致Elsie，无内嵌附件或回复。本轮读取邮件正文及发送时间属性；文件保存时间不作业务发生时间。**这是o9提出的处理建议及向财务发出的确认请求，不是Elsie已批准、系统已实现或UAT已关闭的证据。** **后续状态：11月2日财务团队提出期末库存无需机械二次扣减，并质疑分母扣除批发销售的前提；Sampson已发邮件请Elsie确认。故本节保留为10月30日历史提案；11月5日供应商邮件再次要求确认扣减规则，但未调和11月2日财务反证。当前判断及下一步以本页11月5日新增与11月2日更新共同为准，仍待Elsie确认。**

### 新增说明、提案与待确认项

| 事项 | 邮件新增内容 | 后续引用边界 |
|---|---|---|
| 现行规划范围 | o9说明RSV Target包含加盟批发商销售目标、OTB包含其买货需求，相应Ending Inventory及现有Stock Turnover也包含加盟库存范围。财务周转目标则不含该库存。 | 是供应商对现状的说明；邮件未提供样本、系统字段或计算验证结果。OTB采购覆盖加盟需求的业务要求继续保留。 |
| 双口径建议 | 保留现有Stock Turnover，另增**Reporting Stock Turnover**用于财务分析，同时扣除加盟批发库存及对应RSV Target，旨在与财务目标同口径比较。 | 与10月28日Elsie清单Item7方案①“双周转并列”的方向一致，但不能据此认定Elsie已选择该方案、方案②已撤销或正式范围已获批准。 |
| RSV可用性 | o9称已有明确的加盟批发商RSV Target数据，可直接扣减，无需额外定义数据识别逻辑。 | 这是供应商的可用性判断；本轮未取得该数据、核对完整性／版本／粒度，未证明已实施扣减或与财务对账。 |
| 当前具体卡点 | 如何从Ending Inventory识别并扣减加盟批发商库存尚不明确，需财务明确**扣减规则、数据来源及计算方式**。 | 收件请求面向Elsie／财务，邮件没有另定具体执行人员或截止期；不能自动把全部执行责任指定给Elsie或Sampson。 |
| 后续依赖 | 待财务明确库存扣减规则后，o9再结合现有RSV数据进一步落实Reporting Stock Turnover计算逻辑。 | 是有前提的下一步，不表示开发已完成、数据已验证或可立即签收。 |

### 供应商公式原样保留，不视为已批准财务公式

```text
Reporting Inventory = Total Inventory – Wholesaler Inventory
Reporting RSV Target = Total RSV Target – Wholesaler RSV Target
Reporting Stock Turnover = Reporting Inventory / Reporting RSV Target
```

邮件的“Apple-to-Apple”是方案目标，尚不能仅因分子、分母同时剔除加盟范围，就断言已实现与财务目标完全可比。结合既有材料，后续仍需核对以下定义；这些是本轮分析提出的检查点，不冒充邮件已达成的决定：

1. **估价基础**：Reporting Inventory究竟使用实际成本、牌面价还是其他估值？RSV为销售金额，与旧UAT脚本“库存成本／销售成本”的表达不同。需明确与财务目标的计价基础、折算规则及币种；不能擅把邮件分母改为COGS并称供应商已同意，也不能用本提案关闭期初实际成本问题。
2. **期间与单位**：分母是周／月目标、财年累计还是日均金额？分子用期末还是平均库存、结果表示天／周／其他期间比例、是否及如何换算，邮件均未完整定义。不能直接把该比值命名为已确认的财务周转天数或周转次数。
3. **库存权属与扣减范围**：沿用10月15日已记录的边界——已售予加盟商且不再属于CTF的库存从财务口径剔除；仍属CTF、仅为加盟需求备货的库存应保留。不能只按“加盟渠道”标签一概扣除，也不能把加盟终端销售等同于CTF库存权属已转移。
4. **数据识别及未来推导**：需定义实际库存与未来预计期末库存分别从哪里取得，如何按市场、品类／系列、期间及版本识别Wholesaler Inventory，并与Total Inventory勾稽。已有加盟RSV数据不构成按销售比例分摊库存的批准；历史“按渠道比例拆分”仍仅为候选方向。

底层逻辑：供应链规划需要覆盖加盟需求，财务报表关注的库存范围可能不同；在保留完整采购需求的同时，另作财务范围调整有助于分开两种用途。**范围一致只是可比的一个条件，估价基础、期间、单位及库存归属还须一致。** 这是对提案的解释，不是系统设计或财务会计口径的新增批准。

### 与既有问题、状态及排期的关系

- 这是既有加盟库存／周转问题的**10月30日进展**，不是新问题首次提出。对应Elsie清单Item7（既有Raised Date为10月23日）及10月29日UAT清单第19行；后者仍以当版P2／Pending Discussion／Ying／Due Date 10月30日为历史快照。本邮件未确认该截止期已完成或获准延期，也未新增关闭、优先级调整或客户复测证据。
- Elsie清单Item2期初实际成本、Item1 RO／PO预算占额分别保留，双周转提案不能替代这两项解决。10月29日71条问题、44／47项关闭统计差异、11月6日处理／11月13日签收与逐项到期日冲突均不因本邮件消失。
- 本轮仅更新共享记忆及DSC当前快照，保留10月28日双语追踪表差异、10月29日周会及更早历史；未更新源邮件、问题Excel、Elsie追踪表、GitHub、Linear或自动任务，也未向他人发送确认。


## DSC 10月29日周会、UAT问题清单及上线计划（10月30日吸收）

来源：Ying Zhang于2026年10月29日22:26（北京时间）发送的《【DSC】MFP／OTB 业务周例会_20261029_会议纪要.msg》（`libfile_98584bc0249c81918eeac9ff2641f129`）、《CTF × o9_DSC Project_MFP_UAT问题清单_v20261029.xlsx》（`libfile_a9be7bc8913c819185fcccb6f26c0ca6`）及14页周会PPT（`libfile_b40a55d3902c81918e67ac2a2d677e7d`）。单独附件与邮件内嵌附件内容哈希一致，属于同源材料，不算两次独立确认。邮件请收件人查阅确认，本轮未见回复签收。以下以会议日期、发送日期、问题创建日期及吸收日期分别记录；不把10月29日更新旧问题写成新提出。

### 当前范围、里程碑与签收治理

邮件明确Release 1 UAT覆盖**MFP年度及滚动计划、成品OTB年度及滚动计划；原料OTB不在Release 1范围内**。滚动范围须按P13细分：本轮标示覆盖的是**1.6财务视角成品OTB滚动**；1.7商品视角、最终成品及原料OTB仍标灰色Release 2，不能把邮件总述扩大为全部滚动链路。P12—13全流程图仍展示后续门店目标、原料OTB等；完整流程图或权限草案出现原料，不代表已纳入本轮测试／上线。财务输入旁的“系统集成”是设计标签，不证明PT接口已交付。

| 节点 | 10月29日材料计划 | 责任／证据边界 |
|---|---|---|
| 11月6日前 | 完成UAT测试及遗留问题处理、沟通和方案对齐；确认测试结果并准备总结 | 邮件：o9与MFP／OTB用户。属于目标，不是全部问题已关闭。 |
| 11月13日前 | Release 1业务确认及Sign-off | 邮件行动为o9与Elsie；P14拟签收人还列Brenda及“军爷”，不能据邮件简写认定Elsie是唯一签收人。 |
| 11月18日 | Go／No Go决策 | PPT P3计划，尚无决策结果。 |
| 11月27日 | 上线准备完成 | PPT P3计划，未证明历史数据、权限及运行准备已就绪。 |
| 11月30日 | 切换上线 | PPT P3具体节点，与邮件“11月底技术上线”一致；重新出现于本轮计划，但不是不可变承诺或已上线证明。 |

P14拟签收人及角色：Elsie为集团财务总监／财务规划关键业务用户；Brenda为集团商品零售规划总监／集团商品零售规划关键业务用户；“军爷”为资讯及通讯应用AVP／DSC项目经理。昵称按原文保留。评审依据含测试范围、脚本完整性、结果通过程度、问题优先级和关闭程度，以及无法上线前实现的新需求的优先级、方案建议及计划。P4要求**P1、P2上线前关闭**；P3／P4优先解决或澄清，需进一步工作的按优先级确认预计完成时间。不能导入Planning Tool的Critical／High／Low或0／0／3门槛，也不能仅凭此允许任意问题延期。

**排期尚须对齐**：本轮11月6日测试及问题处理、11月13日签收，与截至10月23日PMO通报“11月中下旬完成MFP／OTB UAT”存在不同目标；10月28日Elsie清单还保留Zoe第二轮数据11月10日准备上传、海外材料11月中或之前、Target Date 11月15日暂定。不能未经确认把后者全部前移或认定被取消，需澄清分市场／轮次覆盖与签收安排。AP／DP 2027年1月31日旧上线基线及“12月可用”未因本轮MFP／OTB计划自动获得重新确认。

### 统计差异与测试证据必须分层

| 来源／层次 | 本轮记录 | 使用限制 |
|---|---|---|
| 邮件与PPT P5—7 | 总71；Closed 44、WIP 12、Pending Discussion 7、Open 5、ADO 3；剩余27，关闭约62% | 邮件只列总数／已关／剩余，细分来自PPT。 |
| Excel逐行核对 | 第2—72行共71；Closed **47**、WIP **11**、Pending Discussion **5**、Open **5**、ADO **3**；未关**24** | 47／71约66.2%仅是表内状态占比，不是UAT通过率。比正文多3项Closed的统计时点／原因未说明。 |
| PPT P4 | 总体解决63.2%；P2 45.45%、P3 64.1%、P4 61.9% | 与P5总关闭率及Excel不一致，分母／口径未解释，不自行择一覆盖。 |
| PPT P5未关闭分类 | 产品bug1、数据3、CR4、澄清6、用户友好13，合计27 | bug1项占比原表写34%，按1／27算约3.7%，保留原表算术错误；不照抄34%作为有效统计。 |
| PPT P4流程汇总 | 16个L3流程均列“通过”；包含财务目标导入和1.5.5场景分析，后者记录10月19—20日黄元凤／卢傲环 | 属流程级汇总。旧脚本1.1.2有Fail、1.5.5四步未填结果，本轮仍有P2导入问题；不能推导所有步骤复测通过或整体签收。P12的1.5.5亦未按粉色标示覆盖，执行证据仍需核对。 |

Excel分类为用户友好32、问题澄清23、CR变更7、数据问题8、产品bug1；优先级P2共12、P3共39、P4共20，表中没有P1记录，不等于项目不存在P1风险。全部71条的Issue #、预生产修改日期、关闭日期、客户Reviewer及客户Review意见均为空；可记录表内Closed，不能据此断言客户已复测、已接受或从未审阅。

24项未关闭的Due Date：**10月30日4项、11月6日2项、11月13日2项、11月30日16项**。即18项晚于邮件11月6日处理目标、16项晚于11月13日签收目标；没有获批延期、豁免或移出范围的证据。表内6项未关闭P2如下，行号只作本版定位：

| Excel行 | P2事项 | 状态／指派／Due Date |
|---|---|---|
| 16 | 部分上传成功、RSV展板不更新；BUG1011974 | ADO／Ying／11月13日 |
| 17 | 上传失败明细下载为空 | ADO／负责人未填／11月13日 |
| 18 | OTB牌面价折算成本或直接按成本计算 | Pending Discussion／Ying／10月30日 |
| 19 | 加盟批发库存范围及周转对比 | Pending Discussion／Ying／10月30日 |
| 39 | 市场筛选与区域联动，仍显示其他市场区域 | Open／Angie／11月30日 |
| 68 | RO／PO差异与ICS治理 | WIP／“辉哥”／11月30日 |

新表把部分上传与RSV未更新合写在第16行，不证明已经查明同一根因；失败明细问题仍独立。问题无稳定ID、行序已变，且创建日期为10月13—27日，不能把71减65直接称“新增6项”，也不能沿用旧行号作为永久编号。10月22日正文23项／附件21项的历史差异继续保留。

### 财务方向及新增行动

| 主题 | 本轮新增或明确的口径 | 实施／验证仍待完成的部分 |
|---|---|---|
| ASP与数量 | 邮件以财务计划ASP为基准，按RSV反算Unit；市场可在Scenario调整RSV或ASP。Excel第20行明确记录10月29日Elsie选择先计划ASP、再推算数量，标Closed。 | 第21行ASP增长率优先、财务ASP回退及商品可调整逻辑仍WIP，Angie、10月30日；业务方向明确不等于配置及场景验证完成。PPT仍保留此项Pending的较早讨论快照。 |
| 预测金价 | 集团统一提供预测金价，**暂由Rita上传，按月维护，同月各周相同**。Excel第45行Closed仅写沿用当前负责人。 | 邮件是更具体的暂行分工，覆盖此前“建议由HK上传”的待定表述；无实际上传及校验完成证据。 |
| 成本计算 | 扩大牌面价法与成本价法在各系列、重点业务分类的差异分析，**重点评估F类OTB预算影响**；o9与元凤跟进。 | 第18行升为P2 Pending，未选定最终算法。与Elsie清单Item2期初实际成本验证衔接，不能以示例、界面字段或Closed总数认定差异已解决。 |
| 加盟库存／周转 | 财务周转目标不含加盟批发商库存，OTB采购仍需覆盖相关需求，库存范围及对比方式继续UAT验证。 | 第19行由旧Closed／P4转为Pending／P2；周转按天计算、名称和对比页面Closed不代表范围及估价基础统一。Elsie清单Item7仍按其独立最新证据跟进。 |
| RO／PO | CTF项目组建议内部流程变革；10月29日Elsie认为短期较难实现，建议进一步评估备选方案（Plan B）。o9负责反馈担忧并进一步讨论。 | 第68行仍WIP，保留10月22日“PO作在产订单、ICS治理保持RO／PO数量一致”的提议；不升格为已接受只计PO。未转PO的RO预算承诺、到货时点及避免漏扣／重复扣减仍需验证。 |
| 币种 | CN以CNY计划，港澳及海外以HKD计划，集团统一转换为HKD汇总。 | 是邮件的业务方向；第67行汇率切换仍WIP，Ying、11月30日。不能直接宣布全部技术方案或历史汇率规则获批。 |

UI、上传模板、市场筛选、多语言和字段统一由o9继续跟进，邮件未为每项补充单独截止期。本轮记录不证明10月29日Elsie 1:1已经召开，不自动修改其10月28日双语追踪表、编号或状态。

### 上传、显示及计算规则的增量

以下是Excel记录方向与状态，Closed仍受客户验证证据不足的限制；未提及的历史风险不因本节省略而关闭。

1. **滚测目标清空按整月**：第5行10月28日更新为先清空**当月及未来月份**目标，再上传对应完整月份数据，替代早先“当周及未来周”的说法。不得扩写为删除历史实际数或所有版本；适用市场、版本及操作范围须依实际模板确认。
2. **当月Actual／Forecast显示**：第14行10月27日明确财务销售／毛利柱状图比较年度目标与TY实际＋滚测；历史月用实际，当月即使部分周有实际仍用整月滚测目标。限定该图表口径，不自动改写所有上游计算。第9行另记Rita对线上子品牌区域数据采用“特殊渠道区域、线下渠道”的安排；不得概括为所有线上销售归线下，RSV／REV对应仍须按具体维度核对。
3. **过期订单与提前期**：第42行Closed，过期在产到货顺延下一周，保留原预计到货日期，多条时取原日期Max；不是真实到货承诺。第43行Closed，10月26日补充先把发单提前期与另一段提前期按天相加、再换算周，结合原有向上取整规则理解。原文第二段写“生成提前期”，疑似笔误，不能无说明改成正式字段名；该澄清不证明未转PO的RO已经正确计入。
4. **保留On Order Cost**：第62行10月21日新增“Keep the On Order Cost in UI”，标Closed；此前移除字段建议不再作现行要求。界面保留不等于成本来源、估算方法或与实际成本的差异已验证。
5. **打和基准仍需决议证据**：第63行由CR／Pending变为问题澄清／Closed，但描述仍仅是“管理层建议以商品目标为准”，未补正式选择、理由、算法及脚本改动。PPT P12仍保留与财务目标一致的旧流程描述；不能只凭状态断言最终已改为商品主导。
6. **回仓、DP与特殊需求**：第66行Closed澄清财务分类层回仓计划仅供参考、商品中模层参与计算；第54—57行DP回仓、Bottom-up模拟回填Top-down、采购数量周转及WOC建议仍WIP、11月30日。第64行Closed记新店需求已含于预测，展销会数据来自门店选货系统、接口已预留且考虑DP衔接；预留不等于连通，重复需求仍需检查。
7. **条件与关闭残留**：第65行10月28日记录“如果维度不到门店，可以不取含金粒管理大类”，需保留前提，不作统一删类规则；第38行成本率小于100%校验Closed仍留PMM检查字样，第58行负数／FLEX Closed仍留与Rita沟通字样，关闭依据不完整，不能推定全部输入或负数规则已接受。MONOLOG区域合并也只按业务维度记录，不扩大为实体重组。
8. **模板及界面限制**：第23行说明使用Display Name下载的模板可修改已有可编辑数据，**不能新增记录**，WIP、11月6日；第24行Online／Offline标签同日到期。中文模板翻译ADO1013345到11月30日；FY／PY、多语言与名称仍未结。第51行记录金额单位随数值自动缩放、不能固定百万展示，且留PMM检查；这是DSC当前记录限制，不改写Planning Tool固定单位需求。

### 权限与多币种技术方案仍属讨论

- **权限P9**：o9已提供初稿，业务需按场景反馈。MFP Planner可查看财务、商品目标及打和；OTB Planner查看相关OTB页面，编辑按Finance／Merch／OTB及CN／HK&ID分组。生产提前期由谁维护、WOC及成本率是否限指定人员编辑仍待定。原料OTB编辑行原文仍用FG OTB Planner标签，需核实；不能擅改角色、推定隔离测试通过或扩大Release 1范围。
- **币种P10方案A**：所有币种先转HKD上传，利用原生Currency Type动态切换；CN需承担预转换工作。**P11方案B**：市场本币计划，提交后按汇率产生集团HKD派生指标并保留本地值，计划中不使用相同的原生切换方式。邮件的市场／集团币种方向与B相近，但未正式选定其全部实现机制；转换哪些数据、历史数用历史还是计划汇率、谁触发及触发时间仍待确认。页面1,200仅作示例，不是实际预算。

### 后续引用的判断顺序

先核对71条的版本／状态口径和缺失的复测证据，再把未关闭P2及其他延期事项与11月6／13／30日节点逐项对齐；同时落实海外数据及轮次范围、成本法差异分析、加盟周转对比与RO／PO备选方案。业务方向、配置开发、数据就绪、用例复测、业务签收和技术上线应分别留证。上述为依据材料整理的跟进逻辑，不新增批准、替代方案、人员责任或硬性门槛。

本轮只更新共享记忆，保留此前Planning Tool、AI SF、CAPEX19项、DSC历史通报及Elsie追踪表差异；未改动源Excel、PPT、追踪表、GitHub、Linear、日历或自动任务。


## DSC项目进展：截至10月23日的PMO通报（10月29日收录）

来源：《_DSC_项目进展更新（截至10月23日）.msg》，`libfile_e4a93af2809881919f5931a838b75e1b`；发件人任波Ren Bo（PMO），实际发送时间为**2026年10月25日23:56（北京时间）**。10月23日是进展截止日，10月29日是本轮吸收日，不互相替代。本轮读取邮件正文及发送时间属性；邮件未附独立附件。以下是项目组进度通报及计划，不是本轮重新执行测试后的验证结果。

### 四条工作流进度分别记录

| 工作流 | 截至10月23日的通报 | 使用边界 |
|---|---|---|
| MFP／OTB | 绿色；用户验收测试（UAT）进度65% | 是UAT进度，不能解读为用例通过率、缺陷关闭率或整体签收率；邮件未说明计算分母或权重。 |
| AP（Assortment Planning） | 黄色；详细设计进度90% | 核心业务方案基本确认，逐步进入开发配置；不能写成全部设计已签收。 |
| DP（Demand Planning） | 绿色；开发配置进度29% | 预测模型进入验证及迭代优化，不代表准确率达标或业务验收。 |
| 数据集成 | 绿色；集成配置／开发进度90% | 邮件未列接口分母及逐条清单；不能推出接口全部连通、联调通过或PT／AI SF集成已完成。 |

项目总体在邮件中标绿色、评价为“进展可控”。四个百分比属于不同阶段和工作流，不能相加或取平均作为整体完成率。**65%与10月22日的65项UAT反馈是两个指标**；此前正文已解决23项、附件Closed 21项的差异未因此获得解释或消除。

### 业务及实施新增事实

1. **MFP／OTB过渡准备**：项目组通报已完成过渡期间手工上传模板及操作方式设计，并已开始与业务沟通；下一阶段结合UAT反馈继续完善流程及配套指引。可记录“设计完成、沟通启动”，不能扩大为模板已全面验证、操作指引定稿、培训完成或所有市场数据准备完成。与10月22日财务目标手工上传为过渡的方向一致，未来PT集成的范围与时点仍未新增确认。
2. **AP门店分群方案**：已确定采用 **商圈等级 × 销售等级 × 门店ASP等级 × 门店形象** 四维标签组合。运营模型及新品规划方案仍在最终确认阶段；ROS计算方案只明确整体方向，需结合不同历史期间表现和中模状态分析进一步验证业务适用性。邮件未给ROS完整公式、历史窗口、阈值或异常处理，不自行补成已批准算法。
3. **DP建模进展**：已引入o9外籍数据科学家团队参与验证优化；通报已完成数据分析与评估、预测方案设计、模型训练及首版基准预测生成。接下来验证预测结果、优化模型并引入促销等业务驱动因素。这里是DSC内部DP工作，不等于AI Sales Forecast项目已完成训练、Baseline或准确率验收，也不据此重定义两者的输入输出边界。

### 后续计划与已有时间线的关系

| 事项 | 邮件列明的计划 | 保留的边界 |
|---|---|---|
| AP详细设计 | 2026年10月内完成并追上项目计划 | 是截至当时的追赶目标；本轮没有10月底完成回执。 |
| AP／DP开发配置 | 2026年11月同步完成 | 不能当作已开发完成、已验收或已上线；未给具体日。 |
| MFP／OTB UAT | 2026年11月中下旬完成 | 新增PMO阶段目标，不证明测试已通过，也不能自行固定为11月15日、某个签收日或上线日。 |
| 上线准备及OTB Dashboard | UAT计划后续衔接上线前历史数据初始化、用户权限设置；OTB Dashboard同步上线 | 这些尚是未来安排，邮件未给Dashboard独立上线日期。 |
| 项目治理 | 2026年11月4日第六次DSC项目指导委员会会议进一步汇报 | 在本10月23日通报中只是计划，不产生Sampson新增汇报责任；后续11月10日已收到会后摘要及11月4日PPT，补足会议已举行证据，见最新专节。 |

以本PMO邮件时点看，通报仅补充UAT和开发配置的阶段目标，**未重新确认或取消**既有MFP／OTB 11月30日技术上线、12月可用及AP／DP 2027年1月31日的旧基线。后续10月29日周会已再次列出11月30日切换上线计划，并提出11月6日UAT／11月13日签收目标，详见上节；这不追溯改变本邮件的原始内容，其余旧节点仍待确认。11月“完成开发配置”与正式上线是不同里程碑，不能因日期不同自动判为排期冲突。10月28日Elsie清单中海外财务参与安排、三项P1及中英表状态差异等后续证据继续保留，不用本份较早进展通报覆盖。

### 对财务的含义与未结项

学习解读：过渡上传支持DSC先开展测试及上线准备，长期自动集成仍需单独落实；AP用门店分群形成组货规划，DP用预测支持需求计划，两者的设计／建模进度不能替代财务对OTB成本、库存范围、周转和预算占额的验证。后续检查应把“业务规则确认→配置／开发→数据及权限就绪→测试与复测→签收／上线”分开留证，而不是用一个进度百分比代表全部完成。此为方法解读，不新增会议决定。

邮件没有逐项关闭财务导入一致性、牌面价与期初实际成本、RO／PO预算占额、加盟批发库存及周转口径等既有问题，相关事项继续按各自最新证据追踪；总体绿色不覆盖局部未结风险。除PMO后续汇报外，正文未为这些事项新增具体个人责任或硬截止期，不能从收件人名单推定任务分工。

本轮仅增量更新共享记忆，保留其他项目全部既有内容；未更改追踪Excel、Timeline文件、日历、自动任务、GitHub或Linear。



## DSC 10月22日会议及UAT附件更新

更新于2026-10-23。依据Ying Zhang于10月22日北京时间18:07发送的会议纪要、18:27补发的上传模板邮件，以及两封邮件的内嵌附件。回复中引用的原邮件为同源材料，不算独立确认。本节更新DSC当前快照，10月15日记录保留为历史；“DSC第一阶段UAT”与“Planning Tool Phase 1”是不同项目对象。

### 会议结论与明确行动

| 事项 | 已有证据与下一步 | 责任及状态边界 |
|---|---|---|
| UAT进展及签收 | 正文通报约65项反馈，建议业务用户继续独立测试，正式签收需结合问题关闭情况确认。正文与附件统计存在差异，详见下表。 | 测试：Caroline、黄元凤、卢傲环、张晶（Rita）；持续跟踪：o9。未有整体签收证明，不能把全部反馈称为系统缺陷。 |
| 成品OTB计算口径 | 邮件明确现系统以牌面价进行核心计算，再经成本率折算期末库存成本。业务指出期初已有实际成本，折算可能产生偏差；用CTF历史实际数据线下对比牌面价与成本价计算结果及业务影响。 | o9、黄元凤、沈娜；尚无模拟结论、容差或改用成本价的最终决定。 |
| RO／PO差异 | Elsie、Caroline指出买货审批依据为RO，但RO缺预计到货时间；提前发单等情况下RO尚未转PO，仅按PO倒推OTB可能产生预算偏差及超买风险。讨论流程优化与数据治理方案。 | o9、CTF项目组及业务团队；未证明超买已经发生或机制已解决。Elsie是问题提出者，不据此指定她承担所有执行事项。 |
| 过期在产订单 | 会议处理方式为把到货日期顺延至当前周的下一周，后续再按实际业务影响评估调整。 | 属会议处理安排，不能当成实际到货承诺或系统已配置、复测通过；附件对应问题第65行仍为Open。 |
| 财务目标输入及跨系统衔接 | 补发本次UAT上传模板，按各模板范围及测试步骤继续测试。财务目标手工上传明确仅为过渡方案；待Planning Tool准备就绪后，相关数据通过系统集成自动传至o9。 | 这是o9邮件明确的未来方向；具体交付阶段、日期、字段粒度、触发与版本规则及双方正式确认仍待核实。不改变PT Phase 1不含外部集成的既有范围，也不扩大为全部DSC数据均经PT。 |

以上行动邮件均未列明确截止期。正文测试人“卢傲环”不能被收件人“陆卓君”替换；本轮以原文全名黄元凤、张晶（Rita）记录，不把旧转写的简称当成另一人。

### UAT统计差异：必须保留两份快照

附件《CTF × o9_DSC Project_UAT Plan_MFP_v20261021.xlsx》的“UAT问题清单”第2—66行共65条，与正文总数一致，但分类和状态不一致：

| 统计对象 | 10月22日邮件正文 | 随信附件逐行计数 |
|---|---|---|
| 问题分类 | 系统缺陷1、CR 8、数据问题10、问题澄清20、UI优化26 | 系统bug 1、CR变更7、数据问题10、问题澄清21、用户友好26 |
| 状态 | 已解决23、处理中6、待o9评估17、待客户进一步澄清19 | Closed 21、WIP 3、Open 21、Pending Discussion 20 |

不能混用两份统计，也不能未经确认把Open等标签直接映射为邮件的状态分组。待核对版本、统计时点与状态定义后再出统一数字；文件名中的20261021并不证明每一行状态均在该日更新。邮件“已解决”及表内Closed均不自动等于客户复测通过或业务签收。

### 附件新增的财务重点与未决事项

以下行号仅是本次附件定位，问题清单Issue #列未填，不作为长期唯一编号；优先级、状态均按附件原值，不自行升级或关闭。

1. **财务上传与一致性仍有明确阻塞证据**：问题清单第2行记录Upload partially successful／BUG 1011974，P2、Open、Ying；第53行记录部分上传失败但下载失败明细为空，系统bug、P2、Open；第54行记录上传RSV后展板未同步更新，数据问题、P2、Open。三条是否同一根因未确认，不擅自合并。脚本1.1.2步骤2（第19行）为Fail，日期10月19日、测试人卢傲环，验证源数据与系统导入数据一致、无丢失或重复；单独展示步骤Pass不能覆盖此失败。这些是本轮原始附件新增证据，不回写成10月15日会议已确认的事实。
2. **财务目标及维度需继续澄清**：第25行记录MONOLOG区域自10月1日后并入东南西北区，Pending Discussion；第26行记录线上子品牌RSV与REV的归集维度问题，Pending Discussion；第30行记录FLEX为允许负数的调整池、线上子品牌也有负数，仍待与Rita进一步沟通，不能据此允许所有指标无限制负值。第28行是Rita建议由香港上传金价预测，仍Pending Discussion，不能记为已分工。
3. **历史数初始化与财务目标分开**：第52行Closed记录LY只进入LY字段、财务目标以财务上传为主；脚本1.1.2步骤1仍保留LY复制至财务目标的旧预期及公式，备注另记10月19日移除手动按钮、改自动触发。应核对初始化用途、拆分比例与最终目标的覆盖顺序，不能直接用旧脚本认定LY现已成为正式目标或自动链路已经正确。
4. **“打和以谁为准”未定案**：第16行把“管理层建议以商品目标为准”登记为CR、P2、Pending Discussion、Ying；脚本1.3.1步骤3（第49行）仍为保留锁定系列、按比例将财务目标重新分配至商品系列，并标Pass。两者分别是变更诉求与既有测试逻辑，需确认最终基准；不能把CR建议写成已批准新规则，也不能因旧脚本Pass认定新诉求已满足。
5. **RO时间与流程存在不同提议**：第19行保留10月14日取RO并维护预计起货时间的讨论，以及10月19日“RO一周内发出、未来流程不应考虑RO部分”的意见，当前Pending Discussion、P2，指派栏为“辉哥”。后者不能覆盖10月22日明确仍待解决的RO／PO问题，亦不能把昵称擅自映射为某个全名。第38行提前期按天集成、可调整并向上取整到周的需求仍Open，Angie跟进、Spike支持。
6. **库存与周转的关闭状态须限定对象**：第4行Closed记录财务周转剔除加盟批发商库存而OTB仍考虑其买货需求，但正文仍写处理方式要在UAT验证；不能据Closed认定库存权属与反算周转全部对齐。第58行“周转标注天并按天计算”Open；第62行“财务集团目标天数与OTB期末库存成本周转对比”Closed，两者不是同一项。第59行牌面价转成本或直接按成本计算仍Open，由Ying跟进，与会议历史数据模拟行动衔接。
7. **金价场景有新增澄清，但公式仍需核对**：第64行Closed写金价波动直接影响F、IF、TF、R、RU五类，仅影响OTB成本，不影响库存成本／On Order成本。保留为该问题的记录；脚本其他行的计价／定价分类及期末库存成本换算写法未完全一致，需核对对象、版本及实际计算，不扩展为所有金价风险或财务估值规则。1.5.5场景分析已有创建场景、调整金价等测试步骤，但四步均无结果，不等于场景已通过或最终分工已确认。
8. **其他重要输入仍未结**：第36行财务业务分类层回仓计划仅供参考、商品中模层回仓计划参与计算的处理方式仍Pending Discussion；第49行成本率输入需低于100%的校验诉求仍Open；第63行开店／展销会数据由商品部提供并汇总到OTB粒度仍Open。新旧系列ASP、上传Code／Name、FY／PY标签、多语言显示和月份标签等仍有Pending Discussion，跨模块命名尚未整体定稿；PT Phase 1英文标签要求不能直接套为DSC已定规则。

### 测试脚本可复用的逻辑与证据限制

- **成品OTB计算链**：脚本1.5.1第81行列示，在提前期外，到货OTB牌面价＝max(0，目标库存牌面价－〔期初库存牌面价＋已下单预计到货牌面价－销售需求牌面价－特殊场景需求牌面价〕)；期末库存再按流入流出滚动，后续周承接上周期末。第85行按生产提前期把到货时点前移为下单时点。这是随信脚本的当前算法说明，不能覆盖10月22日仍要验证牌面价／成本价差异的决定。
- **WOC与周转是不同计算对象**：脚本第72、76行以未来N周需求形成目标库存，N为WOC；第84行对历史周明确以财年累计实际销售成本的周均值为分母，因此该比值按量纲为周数，不是周转次数；当前／未来周已描述累计实际与目标成本的衔接，但平均化及天数换算仍须核对，并统一库存范围和成本基础。此量纲说明为方法解读，未替项目确认完整公式。第76行零值／末四周均值填充须保留“预测为空时”的前提，不能解释为所有计划期内预测均归零。
- **脚本公式不直接变成正式财务口径**：第21行Annual Target公式出现ASP与数量字段交叉赋值；第72行“销售利润额＝REV－牌面价”等写法需复核。连同金价影响、周转天数和目标初始化的差异，均先作为脚本文档／实现对照待核事项，不在未检查系统前认定生产算法错误。
- **结果记录存在整理缺口**：Q列可见71个Pass、1个Fail，但有补充行、合并延续及未填结果，不能把非空行直接当独立测试用例计算通过率。1.6.3部分行日期／测试人列反置；数据准备列有#REF!。应先整理记录、关联问题及复测证据，再用于签收。
- **完整脚本不等于本轮已执行范围**：脚本包含门店目标、原料OTB和场景分析，其中相关行缺少测试结果；“批次一”标记不能单独证明已纳入实际执行或通过。汇总门店数／状态数据显示Pass，也不等于门店级目标生成、调整、审批已测完。保留10月15日本轮范围限制，同时将附件计划范围与实际执行范围的关系列为待核对。

### 上传模板包：范围、用途及兼容性

补发的《UAT数据上传模板.7z》含14个文件：9份CSV、5份Excel，分为1.1导入财务目标、1.2商品目标制定、1.5成品及原料OTB年度预算三组。

- 财务组含销售目标、集团库存周转目标（管理大类／业务分类两种粒度）、门店状态与RSV、财务处理模板及主数据校验；商品组含新系列目标、成品WOC及校验；OTB组含预测金价、发单部门映射、VAT／折扣／积分抵扣／批发率及校验。
- 财务处理链为业务填报→主数据校验→修正不匹配名称→转换o9格式→粘贴值到上传模板→CSV导入。这是现行手工过渡链，并非PT接口实现证明。
- 《财务目标数据处理模板.xlsx》Read Me列范围与实际表头不一致：说明为输入A—N／校验O—V／输出W—AG，实际为输入A—O／校验P—X／输出Y—AJ。其输出使用L3、Sales Planning Channel、计划月及周，并含ASP；同包Fact.SalesTarget_Forecast.csv使用L4、渠道L1／L2、计划月，不含周或ASP。直接使用前需确认版本与转换／上传对应关系；这是模板适配疑点，不能直接称为系统缺陷。
- 模板示例有缓存#N/A，不能视为可直接上传的已合格业务数据；计划月须按主数据Name／DisplayName映射，例如该版Name 01-2022对应Apr-PY23，不能把系统月份代码直接解释为日历一月。模板存在不证明全部市场数据就绪，文件夹含原料OTB也不证明原料已通过测试。

### 底层逻辑与后续复用

本轮问题可按四条因果链理解：①输入缺失、映射或版本不一致会把错误带到OTB，先证明源数据与系统一致；②牌面价、成本及库存权属不同，会使周转对比失真，需要同范围、同期间、同估价基础核算；③RO审批与PO到货数据之间有时间缺口，忽略未转PO需求可能低估已承诺买货；④按钮运行成功、脚本Pass、问题Closed与业务接受是不同证据，正式签收须能追溯到明确范围、验证结果及剩余问题处理。以上为学习解读，不新增批准、责任或硬性验收门槛。

来源：原邮件`libfile_bdca342939f881918714ae9fb337b2be`及其内嵌《CTF × o9_DSC Project_UAT Plan_MFP_v20261021.xlsx》；回复`libfile_5f9c507849208191b7f8bd117023a045`及其内嵌《UAT数据上传模板.7z》。本轮核对邮件正文、工作簿结构化单元格、模板清单／CSV表头及财务处理模板说明；未逐张复核内嵌测试截图、未逐行核验所有业务数据、未重算或执行o9导入。仅更新共享记忆，不表示GitHub、Linear、Elsie追踪表或定时任务已同步。



## DSC 10月15日会议更新

### 10月15日纪要基线与输出规则

- 10月15日会议中文基线为用户上传的《DSC_UAT会议纪要_Elsie重点.docx》（文件 ID：`libfile_a4dd49a2f9cc8191a32d00557e379710`）；《DSC_UAT_Meeting_Minutes_Elsie_Focus_EN.docx》（`libfile_dab4e5074bd481918f4cbca674ee2eec`）为已交叉复核的对应英文版。后续修订以此中文稿为准，不回退至此前生成的日期后缀版本；翻译不新增决定或完成状态。
- 纪要保留两段“进展与安排”及六项表格：财务 UAT／场景分工、数据与参数、原料映射、下单提前期、库存与周转、加盟批发库存。Elsie 协调顺德测试同事，拟请 Sampson 协助，非主责；金价／销售目标场景及最终分工仍待内部对齐。Rita 提供积分率、折扣率、批发率及成本率等参数；袁凤重发现有 Mapping，项目组核验匹配。以上为待办，未证明执行完成；排期仍为计划。
- 尊重用户删改：不自动恢复已删除的 Caroline 测试进度及反馈概述、Priscilla／Teams 等配套安排、“补充待核实”、详细测试顺序及解释性补充。原始背景保留供追溯，不据此重新加入发布稿；删去内容不等于相关事项已完成或取消。
- 本次 DSC 纪要采用简洁一页、酒红标题与表头、白色表头文字及浅灰交替行；三列为“事项／核心行动与验证重点／跟进方及节点”，英文为“Item / Key Actions and Validation Focus / Follow-up / Timing”。语言简练、去重；业务学习笔记与 1.5.5 深度场景分析单独输出，不塞入纪要。此版式适用于本次 DSC 纪要，不自动推广为其他项目模板。
- 英文术语沿用：袁凤＝Yuan Feng，瑞塔＝Rita；周转＝inventory turnover；RO＝demand order，PO＝purchase order；两段提前期为 RO-to-PO 与 PO-to-receipt。WOC-based projections 用于推导库存周转并与 Finance target 对账，不表示 WOC 等于周转；franchisee stock collection 指加盟商取货，不是收款。参数译为 points, discount, wholesale and cost rates，不补造计算定义。
- 自营／寄售／批发按比例拆分写为“评估是否增加规则”（assess whether to add an allocation rule），不写成已批准算法。现有 Mapping 的重发、匹配核验及 SIT 解阻尚未确认完成，不能误写为映射表不存在。

### 原始会议背景及状态边界

- 财务 UAT：Elsie 拟安排一名顺德同事汇总多市场数据并执行 1.1，姓名及通知待落实，拟请 Sampson 协助。先年度、后滚动；1.5.5 场景分析暂按同一同事安排，场景及最终分工待财务内部确认，不能记为取消或正式延期。Elsie 将内部梳理新增财务同事的库存／OTB 分工。
- 目标及数据：财务输入包含 RSV、REV、周转。支持汇总或细分输入；内地可按现有线下／线上／钟表数据提供，系统按历史销售拆分至业务分类、系列、区域和渠道。本轮不含门店目标，后续与 AP 衔接；不得扩大沈娜职责至全部市场。项目组提出邀请 Anitah 指定的瑞塔参与并提供牌面价换算及成本率相关参数，到场与具体时间未确认。
- 原料 Mapping：Elsie 提出优先复用 SAP 现行原料采购预算分类，袁凤会后重发，项目组核验底层物料编码至中间管理类别的映射。尚未证明已收到、完整匹配或解除 SIT 阻塞。会议提及约百个底层编码、十几至二十个管理类别，均为口头概数。
- 协作：项目组会后发脚本及账号，建立 Teams UAT 问题群。Priscilla 申请账号以熟悉输出，不能据此列为正式测试或签收负责人。匿名说话人提出 War Room 的建议，不直接归为 Sampson 承诺。

### 三项核心未结问题

1. RO／PO 与提前期：业务自 9 月起讨论的“下单”主要指 RO 需求单；需明确界面术语、纳入 RO→PO 排期备料时间并验证到货倒推日期。项目组承接调整，未证明已完成。
2. WOC 与财务周转：测试脚本需明确 WOC→目标库存／买货→预计库存→按财务口径反算周转的比较。若差异无法合理解释或调整，须复核逻辑。正式周转公式、次数／天数、平均／期末库存及金额基准未在本次完整确认；WOC 只确认按“价格”测算，不直接等同成本价、牌面价或 DII。
3. 加盟批发库存：供应链买货考虑加盟需求及其库存；财务周转剔除已售予加盟商且不再属于周大福的库存。为加盟商备货但未转移的货仍需保留在周大福库存。当前系统反算周转与财务目标的范围尚待对齐；终端 RSV 良好但加盟商不取货可能造成积压。按渠道比例拆分仅是候选方案，未批准或验证。

### 1.5.5 截图补充与讨论方向

- 10/15 用户新增截图明确：场景分析由用户输入、系统生成；分析未来金价波动对成品及原料 OTB 的影响，以及不同销售目标对 OTB 和库存的影响。这是截图范围，不是实现或验收证明。
- 与会议边界合并理解：完整场景范围包含原料 OTB，但本轮 UAT 明确不含原料 OTB。场景输入、价格传导、库存与周转口径、原料依赖及最终测试分工仍需讨论，不能把截图扩大成已测试范围。
- 已单独形成《DSC_1.5.5场景分析_Elsie讨论建议_20261015.docx》作为讨论建议：统一基线；分开金价、销售金额、实物数量及加盟取货；首轮固定库存约束，输出 OTB／RO-PO／库存／财务周转的对比与缺口。组合情景、测试幅度及建议分工均未获批准，不写入正式决定。

### 证据与使用限制

- 原始转写为《智能纪要：UAT项目进展及后续规划讨论 2026年10月15日.docx》，重点为 07:28–12:12、14:26–27:19、28:04–45:39、46:29–48:34；两份整理稿仅作二次核对，不算独立确认。
- 剔除二次稿中未获本次原稿支持的“打和基准 CR 冲突”“上传部分成功／P2／ADO Ticket”、额外模块编号、优先级、完整人名及任意硬截止期。不得将“优先复用”写成“Mapping 已解决”，或把本轮范围写成含原料 OTB。
- 本次是 DSC 内财务目标输入与 UAT 的证据，不证明 PT／AISF／DSC 接口已上线，也不改动 E1–E5／X1 的既有待确认事项。
- 本轮仅更新此共享工作记忆；不据此声称 GitHub vault 或 Linear 主档已同步。

## 共用业务口径

1. E1 为 AISF→PT 的预测；E2 为 PT→AISF 相对指定基线的调整差额，同一周期／版本只应用一次。先确认基线、批准版、调整层级和重传规则，不能把全额当差额重复叠加。
2. E3 为 AISF→DSC 的目标／预测关系，但直连或经 PT、消费模块和 DSC 回流仍需对齐。E4 是 DSC→PT 本轮库存结果。按当前 Linear 主档所列，E5 是 PT→DSC 下一周期库存／周转目标，X1 是 Finance→DSC 的财务目标。10月22日o9邮件已明确财务目标手工上传仅为过渡，未来待PT就绪后自动集成传至o9；这补充了PT承接财务目标的方向，但双方正式范围、实现方案和交付时点仍待确认。上述业务方向不证明接口已上线；E5／X1编号及具体内容的历史口径分歧未获新裁定，不以此自动重定义其他接口或扩大PT Phase 1范围。
3. PT 月度、AISF 周度、目标按日入系统须分别定义，再核跨月周、门店、货类、实体、币种和版本映射；DII 与 WOC 不直接等同。Scorecard 不能补出上游未设计的维度。
4. 10/14 现状：6+6F 相对 3+9F 加减变化，7+5F 以最新 6+6F 为参照；这个参照版不自动等于 AI Baseline。大滚测承担目标拆分／入系统，小滚测主要供管理层参考，AOP 另核。RSV、REV、NGP 调整入口分开，样本文件名与配置不一致时保留疑点，不直接判定生产错误。
5. PT 内先提供简易调整及回传仍是待评估方向；10/10 提交审阅、10/13 讨论集成前移均不等于批准。已移除的 Excel 备用不恢复，五步示意不拆成新执行任务。

## All Stores RSV 报表显示分类

以下仅转录 10/15 用户提供截图的显示层级；截图对应年份、地区／渠道范围和正式生效版本未获确认。

| 报表层级／标签 | 显示内容 |
|---|---|
| Gem-set 镶嵌类 (A) | 父层；下含 Diamond 钻石类、RU 黄金镶钻、Hetian Jade 和田玉、Gem-stone 宝石、Jade 玉类、Pearl 珍珠、Others 镶嵌其他 |
| Pt gold | 铂金类 |
| K gold | 西金类 |
| Gold products (R) | 定价黄金类 |
| CTF home | 家品类 |
| Gold products (F) | 一般足金类 |
| Gold products (IF) | 工艺金章金条 |
| Gold products (TF) | 投资黄金 |
| Watch | 钟表 |

这是报表显示分类，不是 ICS 主组代码表。10/12 已核字典中 A＝钻石类、E＝西金类、K＝玉类；不能用报表父层 A 或 K gold 改写字典。字典的主组字段为 material_nature_group（T 列），不是 stock_type（B 列）；具体货号和报表到字典的映射仍须按适用版本、完整字段核实。

## 会议纪要输出偏好

- 2026-10-27 本轮修订规则：共通背景／Phase 1定位作为独立开头，不占行动表格行；同一主题的需求与上传安排合并；Phase 2需求征集独立置于表格之后。本次库存纪要最终为四列表格三项，不能自动套成所有会议固定三项。最新用户修订或发出邮件控制内容范围，翻译重视布局、表达和逻辑，不恢复已删段落／行动；会外内容不入纪要，另行提醒用户。业务解释与正式稿分开。
- 2026-10-20 新增：每次完成正式纪要及相关交付时，另附中文业务学习解读，按本页“跨项目默认学习解读要求”解释全部实质问题的背景、原理、影响、方法与验证证据。正式稿原有格式、简洁要求及语言顺序继续保留。
- 2026-10-16 用户要求：后续每次会议纪要同时提供图片版与可编辑的 PPT deck。PPT 的文字和表格使用原生可编辑对象，并与图片内容一致。沿用各次已确认的版式、配色和语言确认顺序；本次周报也补充可编辑 PPT。

## 周报固定规则与历史确认基线

- 固定范围：AI Sales Forecast、Planning Tool Phase 1、DSC / o9 三项目；四列为“项目与状态／本周进展／风险与依赖／下周重点及近期计划”。**只有用户为当期提前明确指定单独汇报事项，才增加专项区；没有指示就不准备，不自动沿用上一期专项。** 10月16日当期Rolling FC专项为用户明确要求，保留在10月16日对应英文稿；10月23日参考稿只列三个项目。
- 最新视觉基线：用户10月23日指定《CTF_Finance_Systems_Weekly_CN_20261023.pptx》为参考，取代10月16日版式基线，保留其内容删改。A4横向、一页四列、三项目；红色主标题及首列表头，其他表头浅灰红字，项目列暖灰、风险列淡粉、浅灰网格。姓名、本周及下周日期保留；项目标题、状态、要点标题与说明分段，充分留白；风险小标题红色，正文左对齐。英文按篇幅调整列宽、换行和段距。
- 最新附件样式参数：主红 `#CA001B`，表头浅灰 `#F4F2F1`，项目列暖灰 `#F7F5F3`，风险底色 `#FCF7F8`，网格 `#D7D4D2`，正文深色 `#1A1A1A`、辅助文字 `#5E6472`。最新中文PPT字体为微软雅黑；标题约24pt，栏目约11.8pt，项目标题约10.3pt，要点约9.9pt，说明约8.5pt。实际制作按可读性和参考PPT协调；10月16日的Noto字体记录为历史，不覆盖最新母版。不用早期蓝金或酒红金线版覆盖红灰版。
- 每期先输出中文 PNG 图片＋原生可编辑 PPT（文字及表格可编辑）。当期中文获得确认或用户明确提出翻译请求后，再出对应英文 PNG＋PPT；不自动提前制作英文。两种载体及两种语言的日期、状态和内容保持一致。
- 分享版不恢复已删的顶部目标摘要、信息截止时间行、底部说明／来源行。来源与刷新时间留在页面草稿备注或讲者备注。保留用户最新删改，避免内容堆积及重复；近期10／11月计划须与下周承诺分开。每周五北京时间09:00的既有任务节奏保持，不重复新建。
- AISF（用户10月16日更新）：SOW预计本周10月12—16日并入合同正本；开发合同双方盖章预计10月20—30日，均不可写成已完成。10月计划为开发合同／SOW盖章流程、o9合同法务评审、意臣熟悉o9平台环境及业务数据；11月计划为o9合同盖章、项目启动和业务调研。未核实供应商正式英文名称时可写vendor，不猜测注册名称。
- PT（用户10月16日更新）：本周完成上传模板标准化讨论及CAPEX & IT Spend模板会议纪要，不代表模板实施或系统映射已完成。下周报表重点为P&L、BS/CF及CFO Scorecard；10月20日当时记录Webform为P&L及BS/CF、OfficeConnect为CFO P&L Scorecard；11月2日报表邮件进一步要求Excel评审链，并由Dennis／Yetta评估P&L链接OfficeConnect或导出后映射两方案，最终方式未定，不能用此旧周报锁定当前路线。各待验证事项仍按实际证据核验。
- DSC（用户10月16日更新）：本周与Sun Fangyu沟通UAT场景，与Elsie同步MFP & OTB周会重点；下周支持财务UAT。Release 1 UAT进行中不等于整体通过、缺陷关闭或财务签收。
- 10月16日独立事项：初步梳理FP&A滚动预测流程，现行做法主要相对上版预测增减。若历史一次性影响已进入AI Baseline，再叠加对应Drivers，可能重复计算；这是条件性风险，不是已证实缺陷。建议句仅保留“建议 FP&A 与 ICC 明确历史特殊因素的识别、清洗及验证规则”，不恢复用户已删的扩展方案，不自动带入后续周报专项。
- 上述业务内容是10月16日当期基线，后续每期按最新证据更新，不将预计日期、计划或旧风险机械沿用为现状。既有旧快照仍保留其原证据日期。

### 10月16日本轮附件复核与沟通依据

- 中文母版：《CTF_Finance_Systems_Weekly_CN_20261016_v3 (1).pptx》（`libfile_18cc56cc93dc8191abb6428e355e15e8`）；对应英文：《CTF_Finance_Systems_Weekly_EN_20261016_Final (1).pptx》（`libfile_e0dadb29325481918d084388dbc47ca3`）。两份均已逐项核对，日期、计划、状态及本期专项含义一致；均使用原生文字及表格，非整页图片。
- 《回复_ Weekly Team Meeting - Finance Systems.msg》（`libfile_6d4361419a0081918778c5e56c2ad445`）用于向 Vivian 汇报周度进展及下周重点。原始邀请明确周会关注在手任务状态和当周 Focus／To Do；该邮件本身不证明合同完成、业务签核或系统交付。
- 邮件中的单次邀请显示10月20日星期二11:00—12:00（北京时间），历史说明却写每周一11:00—12:00。保留此差异，不据该邮件推定周会固定星期或修改日历，也不把周会时间与每周五09:00的周报刷新安排混同。
- 本轮仅更新此共享记忆文件，未重新核验或更改定时任务、Pages、GitHub vault 或 Linear。后续不得把本次记忆写入表述为这些位置已同步或任务已成功执行。

## 使用证据的原则

区分已发生、要求、计划、提案、批准和验收。以相关原文及实际有效期判断；新文件名、上传时间、AI 摘要和任务状态不单独证明业务完成，同源副本不算独立确认。保留最新明确更正，不恢复已关闭的角色议题、工时询问、Duplicate W0 或已删除任务；有新证据再按具体范围更新。冲突保留来源，不因载体或更新时间直接选边。

## 原始维护入口

- [共享索引](https://github.com/sampsonsun22-creator/sampson-work/blob/main/9%20System/Claude%20%E5%85%B1%E4%BA%AB%E8%AE%B0%E5%BF%86.md)
- [AISF 主页](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/AI%20Sales%20Forecast/AI%20Sales%20Forecast.md) · [AISF 档案：滚测与系统集成](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/AI%20Sales%20Forecast/AI%20Sales%20Forecast%20%E9%A1%B9%E7%9B%AE%E6%A1%A3%E6%A1%88.md)
- [Planning Tool 主页](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/Planning%20Tool/Planning%20Tool.md) · [PT 档案：近期投入与 Scorecard](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/Planning%20Tool/Planning%20Tool%20%E9%A1%B9%E7%9B%AE%E6%A1%A3%E6%A1%88.md)
- [DSC / O9 主页](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/DSC-O9/DSC-O9.md)
- [10/13 Vivian 会后确认](https://github.com/sampsonsun22-creator/sampson-work/blob/main/1%20Projects/AI%20Sales%20Forecast/Meetings/2026-10-13%20%E4%B8%8E%20Vivian%201%E5%AF%B91%E5%8F%8A%E4%BC%9A%E5%90%8E%E7%A1%AE%E8%AE%A4.md)
- [商品分类字典及术语](https://github.com/sampsonsun22-creator/sampson-work/blob/main/3%20Knowledge/%E9%94%80%E5%94%AE%E9%A2%84%E6%B5%8B%E9%A1%B9%E7%9B%AE%E6%9C%AF%E8%AF%AD%E8%A1%A8.md)
- [Linear 跨项目主档](https://linear.app/sampson-project-management/document/跨项目共享记忆-4d900f696404)

来源基线：GitHub main 已核提交 01398a74（10/14）；Linear 主档为 10/10 版，10/13–14 新事实按上述 vault 原页采用，不用旧快照否定新证据。
