# 周大福周报与 Vivian Catch-up 工作记忆

## 2026-12-30｜FY27 演练收尾、FY28 排期及三方衔接

### 本周进展

- **Planning Tool**　FY27 8+4 v1 以 Prelim 9+3 为底稿。12 月 30 日中午是上传目标，尚无全部复核完成及锁版的确认。请按市场和模块核对上传、复核与归档状态，留存完整 12 个月的最终模板，并同步更新进度和问题清单。
- **AI SF / PT / DSC**　三方清单已细化中文 Y 列，未增加流程节点。跟进表仍为 4 项关闭、7 项待确认。换用新基线时须保留批准总额并重算差额，门店销售目标与费用预算分别发布。

### 风险与依赖

- **集团 YTD COGS**　用当月汇率折算累计金额与逐月折算后相加会产生差异，并影响存货周转天数。原因已有解释，修复效果待复测。另需核对 FY26 现金流跨月衔接、OTB 疑似重复及 CAPEX 缺项。
- **Planning Tool 二期**　P2-028 已登记。三张财务报表联动时需按字段单位自动换算元与百万元，刷新或重算后须核对同币种金额。需求待确认及评估。
- **三方接口**　继续核实 HIP 取数、跨月日权重及自然周口径，并与 Wing、Anita 对齐滚测分工和排期。

### 下一步

12 月 31 日拟确认 FY28 支持方式和填报单位。初步计划为 1 月 4 至 8 日提交 Topline，1 月 18 日当周提交损益表、资产负债表、现金流量表和 CAPEX。并行运行及线下范围仍待决定。

依据为 12 月 29 日预算系统试运行协调会、三方跟进表 Follow_Up(6)、二期需求清单 P2-028，以及 12 月 30 日财务系统项目排查会和共享工作记忆 v216。

## 2026-12-29 上午增量｜AI SF 需求与流程对齐

**会议结论与待确认**

- AI SF 与 Planning Tool 的规划口径继续按自然月、自然周；Power BI 需要保留 Monday–Sunday 的周视图；只有交付 DSC／o9 时才转换为 retail calendar 的财周、财月。跨月周须先按日明细归属月份，再在不同系统展示同一周总额。会议要求用一个完整示例同时展示 Planning Tool、Power BI 与 DSC 的结果，模型底层粒度、PT 实际传输粒度及 DSC 是否另传财月字段仍需确认。
- 全新品类（从未有历史销售的 category）与已有品类下的新系列分开处理。全新品类可先作为 Planning Tool 的预算 placeholder，但当门店趋势线全部为零时，AI SF 不能直接按历史趋势拆店；需要另定适用门店、参考总量、门店标签或其他分配依据。该场景应写入需求与蓝图，不能假设自动均分已获批准。
- 加盟商 B/C 仓支持应按类似长期活动的量效曲线评估：先确认受影响的加盟门店、货类和持续时间，再观察前几周较高、随后递减的净增量；它主要影响 Qty／RSV，不应自动改变 ASP 或 Discount，除非同时存在促销。需与 Anita 进一步确认历史样本、门店范围、货类和曲线。
- Wing／零售运营团队的角色、流程和输入仍待 Anita 返岗后确认。Finance、ICC 与意臣先整理流程和模型问题，元旦后再决定是否召开三方正式对齐会；若 Wing 依赖导致需求确认或排期延后，应记录原因、影响周期和同意的调整日期，不归因于系统执行问题。

**本周下一步**

Sampson 与新红先统一 calendar 与 retail calendar 的示例口径，再向 Ivy 展示；跟进 Anita 与 Wing 的安排，补齐全新品类分配和 B/C 仓量效曲线问题，并把尚未确认的依赖保留在需求清单中。准确率评估仍按 SOW 准备，不能将本次会议讨论视为已签认 KPI。

来源：[12 月 29 日需求及流程对齐智能纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-d1f5d60ab6588191af41c452b954555b_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-911d701618e48191802d54979a450af4_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[跨月周换算示例](https://chatgpt.com/library?file_id=libfile_fde3_f-bc0f78c8d0908191b420476bb7dfaa35_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-28 傍晚增量｜AI SF 财务复核与收入分工提案

**本周进展**

- 已对意臣首版 39 条需求逐条做财务复核：4 条可保留、9 条需补充、7 条需修订、19 条原批注为空；其中 16 条需优先确认、17 条进入蓝图细化、6 条通过测试验证。完整中英文建议稿已覆盖 39 条；另一个中英文批注版各有 22 条现有 Comments。两版用途需在外发前确认。
- 已形成一期收入预测内部提案：AI SF 负责基础预测，Planning Tool 负责差额调整和 P&L 对账，DSC／o9 提供库存及补货参考。建议 AI SF 将直营、寄售 RSV 换算为收入，并尝试估算批发基础收入；PT 只补未纳入基线的取货跨月、开关店等差额，会计调整单列。

**风险与待决**

- 上述内容为 12 月 30 日供 Ivy、Anita、Vivian 讨论的建议，不是已批准方案。需确认批发取货计划能否按月取得、无计划时的替代方法、FP&A 调整范围、回仓冲减条件，以及渠道明细和月度 P&L 对账要求。
- 需求签认前仍需集中处理六组问题：预测与同店、收入与损益表、范围与版本、Actualization、分配与审批、评分与追踪。18 个月固定跨度、历史版本恢复、评分版与下发版分离仍与既有 SOW／财务要求存在待对齐点。

来源：[财务复核底稿](https://chatgpt.com/library?file_id=libfile_fde3_f-13d835941c8481918ac403e0aa36cb49_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[完整中英文建议稿](https://chatgpt.com/library?file_id=libfile_fde3_f-f3849f0ebbd88191868bcae9e6fd714f_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[收入分工提案](https://chatgpt.com/library?file_id=libfile_fde3_f-9b3c1dae3bfc81919e27aaff36690270_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[12 月 30 日讨论稿](https://chatgpt.com/library?file_id=libfile_fde3_f-34b8533f69788191b0e4197021d389fb_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-28｜FY28 提交准备度与 AI SF 首版需求评审

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| Planning Tool FY28 准备度 | Vivian 请 Sampson 在 Teams 群逐人确认，用户能否基于本次 Dry Run 直接通过 Planning Tool 提交 FY28 预算。Progress 页新增 `Ready for Go-Live?`（仅 Yes／No）及 `Comments (required if No)`；空白只表示未回复。本轮 12 人中 8 人标记已上传、7 人标记已复核，Winnie 因汇率问题尚未复核；Huang Yuan Feng、Vicky Cui、Aaron Fung、Jay Hui 两项状态均空白。是否需要并行提交尚未决定。 | 将新增两列复制到群内权威进度表，逐人补齐答复；No 必须说明困难、缺少条件或所需支持。Vivian 另向 Aaron 了解准备情况。团队拟 12 月 30 日上午与 Dennis 逐项复核，再按实际障碍决定培训、修复或是否建议并行。 |
| Planning Tool 待复测问题 | 库存周转件数当前按 RSV 取数，沈娜建议改用 REV，须先核批发销售及库存范围。珠宝店均库存分子已剔除钟表，分母仍须剔除 CN Watch 门店后复测。CAPEX 缺失主数据待 Novus 补齐和重传；新增类型是否属 CR、CAPEX／OPEX 合计展示仍待 Dennis。黄元凤 OTB 和 Winnie 报表均待补齐汇率后复测。 | 分库存、CAPEX、FX 三条跟踪修正证据和用户复测回执。Vivian 判断 CAPEX 问题本身不阻断整体上线，但不能据此把相关问题标为已关闭。 |
| AI SF 首版需求清单 | 意臣 12 月 25 日提交 39 个需求号，进入 12 月 28 日至 2027 年 1 月 7 日的评审、更新与确认阶段；尚无签核。E 列 7 项标记拆成 9 个待确认问题，集中在新系列／铺货、调价、预测日历、参照店、准确率及跨系统版本。UR-02-12 写死 18 个月且不可调，与签署版 SOW §3.4 的可配置输出周期存在差异；Official Final 也须与准确率使用的人工调整前 Trendline 分开。 | Sampson／新红协调 FP&A、ICC、意臣逐项收口；Anita 先与 Wing 对齐角色及输入。请意臣说明预测跨度默认值与可配能力，补足 PT 一期线下调整和上传流程，并在蓝图定稿前返回首轮回测。需求评审计划推进至 50%、数据字典至 100% 都是计划值，不报成已完成。 |

依据为 12 月 28 日[Planning Tool 会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-636f122915448191b82a713101aebc44_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[FY27 Dry Run／FY28 Readiness 单页](https://chatgpt.com/library?file_id=libfile_fde3_f-e13565adcdcc819181f38e6089600735_15583dc88e508191963b6ed2390f4d47&account_id=personal)、意臣 12 月 25 日的[需求清单邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-5f97a5999c9c81919bdd263faaa136f6_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[W8 周报](https://chatgpt.com/library?file_id=libfile_fde3_f-91b2482182bc8191848dcbf36a82c4ad_15583dc88e508191963b6ed2390f4d47&account_id=personal)，并与共享主档 v201、AI SF 蓝图 12 月 28 日记录去重。上述会议纪要、邮件、Excel 和录音仅作核对依据，不计作公开二进制备份。

## 2026-12-24 下午｜Planning Tool 币种与汇率待核

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| Phase 1 币种范围 | Vivian 在 Dry Run Support 群说明，一期仅处理 CNY、HKD、USD，不含 TWD；Level 按自身币种录入，集团合并层折算为 HKD。HOF TW／HK／International 及 US 的未来币种安排尚未据此完成配置确认。 | Fiona／Novus 逐 Level 核实币种及一期临时口径；TWD 如属后续范围，另列 Phase 2 待办。 |
| USD 汇率与集团报表 | Fiona 回查称截图所涉 Levels 当时均为 USD，集团 Level 为 HKD。Winnie 指出当前没有 USD 汇率，并怀疑这导致集团 HKD 报表显示 0；尚无修正后报表证明根因。 | 补齐目标版本、期间和方向对应的 USD 汇率，分别核本币、Level 与集团 HKD 结果。未复测前不关闭问题，也不写成系统自动折算已验证。 |

依据为 12 月 24 日 15:12–15:26 的 [Planning Tool Phase 1 - Dry Run Support 群截图](https://chatgpt.com/library?file_id=libfile_fde3_f-27c8d5b71d1c8191ae9e383a52fd1084_15583dc88e508191963b6ed2390f4d47&account_id=personal)。截图仅作核对依据，不计作公开备份；USD 汇率、Level 配置和集团折算结果仍待回执。

## 2026-12-24 下午｜向 Vivian 汇报的进展与待确认事项

### 本周进展

- **AI SF 与三方流程**　月初用上月实绩替换该月剩余预测，保留后续月份，常规情况下无需重跑整版趋势。三方跟进表共 11 项，4 项已关闭，7 项待确认。
- **Planning Tool**　进度会上确认本轮权限配置问题已解决。存货金额录入一次后由系统计算相关 KPI，重复录入的疑问可关闭。另有门店数和件数取数问题仍需验证。
- **DSC / o9**　第七次指导会纪要确认 MFP / OTB R1 已技术上线试运行。成本价与牌面价拟并行验证 1 至 2 个月，最终口径待定。

### 风险与下一步

- **Planning Tool**　跟进 Novus 对分店 Store ID、Cost Center 及非分店缺项的增量补录，核对导入结果及合计。用 4 月样本复测珠宝门店数是否剔除钟表店，再核对店均存货。季度及半年度期初门店数为零、仅录入金额却出现件数的问题分开排查。
- **AI SF / PT / o9**　12 月 29 日拟复核自然月与财周转换，同步跟进 Wing 参与环节、接口和交付时点。待确认的日期继续保留为计划。
- **DSC**　按 12 月 23 日发出的纪要，生产环境恢复后仍需验证联通性，预生产环境尚未恢复，AP / DP UAT 暂缓。元旦后视恢复情况重排。R1 试运行和 AP / DP 验收分开汇报。

依据为 12 月 24 日的三方跟进表、系统项目进度会、存货取数排查会、两份主数据缺项表及用户反馈截图，以及 12 月 10 日 DSC 第七次指导会的会后纪要。

## 2026-12-24｜CAPEX Dry Run 主数据缺项及临时处理

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| Cost Center 增量 | 本轮先沿用 ES，与此前导入保持同一口径；ES 的区域 Parent 可能滞后于实际调区。加盟店没有成本中心，先从门店 CAPEX 清单剔除，仅处理直营店。 | 蔡坤抽取全量 ES 并匹配 Parent，金科再剔除加盟店；按编码去重后交 Sampson／Novus。Phase 2 再确认 ES 或 ICS 作为未来来源。 |
| Store ID 展示 | 上传模板需要门店编码，Dashboard 只展示名称；部分工程由后勤部门承担，也须纳入门店工程范围。 | 本轮先保证编码导入正确。待 Dennis 返回后判断前台是否需要同时显示 ID 与名称，并登记为待评估需求。 |
| 模板与分类缺项 | Store Nature 在基础资料和前台存在，但上传模板没有字段；更细的 CAPEX Type、Store Concept 是否扩展尚未决定。“新一／新二”等临时名称没有正式规则，暂不导入。 | 三项拆开写入 Dry Run Issue Log，由 Dennis／项目组判断属于缺失资料、模板缺陷或新增需求；不在确认前改系统标准。 |
| 非分店项目 | IT、Office、PSC 有 Project Code、Project Type 及名称增量缺项。工作簿中部分编码仍为跨文件 VLOOKUP 公式，不宜直接当成已完成主数据。 | 转成可核对实际值，检查空项、重复及代码—名称关系后，再交 Novus 导入。 |
| Go-live 后维护 | CAPEX 主数据增量预计在正式上线后仍会持续发生，当前依赖人工抽取、匹配及再导入。 | 与 Vivian、Dennis 确定临时维护节奏：主动通知、定期抽取或定期匹配；待 Phase 2 接口落地后再切换自动来源。 |

依据为 [12 月 24 日 CAPEX Dry Run 数据导入协调会](https://chatgpt.com/library?file_id=libfile_fde3_f-cdfafe7623dc819184ad8f1f82325b97_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[非分店缺失资料工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-59fccc90aaa88191b9bee4bcc45b20b9_15583dc88e508191963b6ed2390f4d47&account_id=personal)。会议和工作簿仅作核对依据，不计作公开备份；未见 Novus 导入回执、修正后报表或 Dennis 的分类决定。

## 2026-12-23 下午｜P&L 与 CFO Scorecard 试跑安排

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| 管理报表与 Parallel Run 判断 | Karen 需要详细 P&L 和精简 CFO Scorecard 两份 Excel。12 月 28 日拟由 Aaron 试用系统数据完成集团合并、核数及报表，再按差异、耗时和可操作性讨论是否保留并行流程；目前尚未决定取消或启动 Parallel Run。 | Aaron 试用并反馈；Vivian 下周向 Ivy 汇报。结论须以试用结果及后续决定为准。 |
| 源报表下载 | Channel 文件可下载；另一份现场报错，会上称超过约 300 万个单元格。Aaron 希望保留全部明细，Frank 建议按 Entity 拆分；没有同意删除零值行，也未确认拆分已实施。 | Sampson 跟 Dennis／Novus 确认拆分方案。Aaron 将报错截图发 Dennis、Fiona、Issac，并抄送 Vivian、Sampson、Frank、Andy。 |
| 集团核数与版式 | Aaron 先填已有 NOP 至 NP、检查 Dashboard 并修正 HQ，再汇总 CN、HKM、International、SCM、Group Consolidation 和 Group HQ 的核数。Frank 先做一个 Level 的详细 P&L 样本；资产负债表及现金流留待下周。 | 目标为本周出样、12 月 28 日试用。Aaron 会上承诺 12 月 23 日 18:00 前反馈，但本轮尚未见回执。 |
| 内地 P&L 差异 | 人民币百万元口径下，Revenue 系统数比底稿高约 1.84，即约 184 万元；COGS、SG&A 亦有差异，NGP 初看一致。现有 FY26 Actual 交叉检查工作簿还标出 Retail Backoffice (CN)／Backoffice (CN) 的 COGS 应为零，以及 Normalised Operating Profit 不正确；这些是待核提示，不是修正完成证明。 | Aaron 与金欣并排核系统与底稿；Sampson 继续跟进完整源报表。舍入、税项及根因均未证实。 |
| HOF／HJ 抵销 | 市场已含的 HJ、HOF 销售在品牌层单列，并在对应 Elim 录等额负数；未重复计入的独立成本中心费用不能照搬销售抵销。 | Winnie、Aaron 核实 HJ 费用是否已计入市场；HOF APAC／International 归属及 FY28 扩展规则继续确认。 |

依据为 [12 月 23 日 P&L 与 CFO Scorecard 会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-ab3379f497748191a15be0684d6067b2_15583dc88e508191963b6ed2390f4d47&account_id=personal)、原始录音及 [FY26 Actual P&L 交叉检查工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-bb3e6001e1748191b5894253f3820e64_15583dc88e508191963b6ed2390f4d47&account_id=personal)，并与共享主档 v193 去重。录音和工作簿仅作核对依据，不计作已公开备份；未见修正后报表、下载方案落地或用户签认的事项继续列为待办。

## 2026-12-23｜Dry Run 用户问题与 AI SF 准确率下一步

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| Dry Run 整体进度 | Issue Log 登记 22 条：DR-07、DR-10 已关闭，DR-01 至 DR-06 待确认，其余 14 条未填状态。Rita、金欣、Ben、Zoe 的上传及核对均为 Yes；沈娜上传为 Yes、核对为 TBC。其余空白不能直接解释为未上传。 | 上传完成、底稿复核和问题关闭分开跟踪。12 月 29 日集中复核前，补齐责任人、处理结果及用户复测回执。 |
| 库存、OTB 与集团汇总 | CN Mkt 向 CN Entity 汇总出现 OTB 重复，Group 又只见 HKMO 未含 CN；库存周转、QTY 来源、店均库存分母、HKM／国际 COGS Qty 仍有差异。 | Fiona／Dennis 分别核层级汇总、公式与映射；Sampson 协助用户对照 Topline、库存件数和底稿。未取得修正后报表前不关单。 |
| CAPEX 一期范围 | 门店性质、成本中心、门店、形象和项目编码有缺项；覆盖值后总 CAPEX／OPEX 未显示。会上明确一期先确保项目级 CAPEX／OPEX 总额，完整折旧和现金流仍用线下模型。 | 金科交缺项表给 Sampson，与 Dennis 原表比对，目标 12 月 28 日前补传；Fiona 核公式是否采用覆盖值。逐月已报销实际与未来预测留待二期评估。 |
| AI SF 业务反馈 | Anita 已对因子和人工规则清单作首轮反馈：开关店及新品影响需同时看 Qty、ASP；翻新增幅不能统一套 15%，还要纳入门店差异和装修停业损失。 | 请意臣逐条说明采纳和验证方法；业务已反馈不等于清单或蓝图已签核。 |
| 准确率与意臣关注点 | SOW 的 92%／85% 和 12 个预测起点中 75% 达标要求保持不变。Finance 对同店 RSV 的 95% 为内部期望，逐店还是汇总评分、逐月还是四个月合计仍待确认。 | 请意臣用同一批同店样本试算不同评分算法，并重点核四区及门店占比、金价单因子重跑、跨轮稳定性，以及 F／R 等货类的 RSV、Qty、ASP 和 DSC 补货件数影响。蓝图签核前确认样本、期间、截止日和试跑安排。 |

依据为 12 月 23 日 Planning Tool Issue Log、10:30–11:17 会议纪要、Anita 12 月 21 日回邮及[给意臣的中英文准确率讨论稿 v2](https://chatgpt.com/library?file_id=libfile_fde3_f-1ab1adc2d5e48191b1657eb2312480ce_15583dc88e508191963b6ed2390f4d47&account_id=personal)。原始录音、表格和附件仅作核对依据，不计作已公开备份；未见修正后报表、用户确认或双方书面接受的事项继续列为待办。

## 2026-12-22 下午｜Dry Run 进度源与 Mar-25 门店数待确认

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| 中英文进度表 | 两份表覆盖相同 12 位责任人和 DR-01 至 DR-06。中文版 v1 的上传／复核状态均为空；英文版 v0 仅 Rita 两栏为 Yes，其余为空。 | 指定一个权威文件，合并 Rita 状态后只在该文件维护；未合并前不把英文版单一 Yes 扩展成整体完成。 |
| Mar-25 Total 门店数 | 最新 ByType 工作簿的 Total new 为 6,644：Self-operated 1,854、Franchise (Wholesale) 2,621、Franchise (Consignment) 2,169，加总一致。 | 确认这是否为交 Fiona 录入的 FY26 Mar-25 Total 口径及系统层级。 |
| Mar-25 Retail 门店数 | 同一工作簿的 Retail new 为 6,498：1,745、2,624、2,129，加总一致。 | 不与 Total 6,644 混用；说明 146 家差额的范围，并确认 Apr-25 opening 的衔接。 |
| 与会议倒推值的差异 | 上午会议临时用 4 月期末、opening 和 closure 倒推 6,487；它与最新工作簿的 Total 6,644、Retail 6,498 都不同，也不是 Mar-26 的 5,689。 | 12 月 23 日早会确认期间、范围、层级和最终上传值；确认前保留三组数字及来源，不直接覆盖。 |

以上依据为 12 月 22 日下午的中英文 Dry Run 进度表和 FY26_All_Sheets_New_Mapping_PL_Mar25_ByType.xlsx，并与共享主档 v188 去重。工作簿只作核对依据，不计作已公开备份；状态为 Yes 也不能替代问题关闭及底稿签认。

## 2026-12-22｜Planning Tool 门店统计异常与当日跟进

| Vivian 需要掌握的事项 | 已核实情况 | 责任与下一步 |
| --- | --- | --- |
| Closure 符号与门店总数 | 关店及关店相关的 Business Mode Change 应填正数；本轮负数输入造成计算逻辑和门店总数异常。 | Rita 统一改为正数，再检查修正后是否仍有公式或逻辑问题；以报表复核为完成依据。 |
| FY27 opening／ending | FY27 opening 尚未载入，ending store count 无法正确计算，并出现 store concept 不一致。 | Fiona 当日载入 FY27 opening，并回查此前称已上传的期初数据；须核平 opening、ending 及 concept，不能只以载入成功关闭。 |
| 跨市场与支持窗口 | 香港、国际市场也须检查 closure 是否误填负数。Fiona 次日没有 Norbert 团队支持，会议要求用户尽量当日提前上传。 | 在工作群同步 closure 正数规则，逐市场复测并联系用户确认进度。CAPEX／Capbox 可按已准备部分分批上传，以尽早暴露问题。 |
| Dry Run 问题清单 | 12 月 21 日清单已有 DR-01 至 DR-06，均未标为已解决；尚未见 12 月 22 日门店数、closure 和 opening 问题的新增登记回执。 | 新问题应续号追加，保留前六项及来源；上传时间和口头安排都不等于提交或问题关闭。 |

依据为 12 月 22 日 09:40–09:55 的系统数据异常排查协调会议智能纪要，并与 12 月 21 日 Dry Run 问题清单及共享主档 v186 去重。未取得修正后报表、跨市场复测、opening 载入回执或用户完成确认前，不把行动项写成已完成；纪要和清单仅作核对依据，不计作已公开备份。

## 2026-12-21 下午｜Planning Tool Dry Run 用户问题与提交控制

| Vivian 需要记录的问题 | 现场核实情况 | 责任与下一步 |
| --- | --- | --- |
| Turnover 公式与 YTD 期间 | Inventory 和 Product COGS 已上载，Turnover 最初不显示；Novus 调整后可显示但仍与用户计算不完全一致。3 月 31 日有约一天差异；部分 10／11 月才开售的新品类，YTD 疑似仍从 4 月起算。 | Dennis 与 Fiona／Novus 确认 COGS 取数层级、日／月转换及首次开售期间。未取得定稿前不报成公式已修复。 |
| QTY、Inventory per Store 与层级显示 | 用户只上载金额，Product COGS 却出现 QTY；Inventory per Store 为空。部分库存须选全上层层级后才汇总显示。 | Fiona／Novus 查后台科目与公式，并在操作指引标明必选父层。 |
| 版本、重传与抵销 | 上载到错误版本后，预期 Dashboard 不显示。模型表有增行、替换可编辑行、更新并新增等模式；普通表可直接粘贴保存或整表重传。HJ／HOF 包在 Wholesale 总额时，须用负数 Elim 避免重复汇总。 | 正式填报前再用样例验证版本、增量／全量重传及 Elim 汇总结果。 |
| 权限与历史实绩 | Winnie、Su Yi、HOF／HJ 及国际用户出现访问或可见性差异。已载 FY26 Actuals 仍需与 FP&A 源数比对。 | Fiona／Novus 对照 Dennis 配置逐人验权。Sampson 提供原邮件／范围，Novus 导出 P&L、Inventory／OTB、Cash Flow 和 Balance Sheet Actuals 供核对。 |
| 提交完成判定与截止锁定 | 系统暂不能稳定判断市场是否已完成提交，上载时间也不是最终确认。 | FY28 另维护离线提交日历，要求责任人明确回复完成；截止后由管理员锁定／设只读，特殊更改才限时解锁。 |

依据为 12 月 21 日 15:13–18:10 的系统测试问题排查协调会纪要与录音，并与共享主档 v192 及当日 8+4 映射记录去重。原纪要和录音只作核对依据，不计作已公开备份；现场调整不等于问题已关闭。

## 2026-12-21｜AI Sales Forecast 周会与三方集成跟进

| Vivian 需要掌握的事项 | 已确认的进展 | 风险／依赖与下一步 |
| --- | --- | --- |
| Planning Tool 一期过渡 | Vivian 在周会明确确认 PT 一期没有数据集成。PT 二期就绪前，用户在线下完成预测调整，再从 AI SF 页面导入；意臣须把这项常规操作纳入自动化方案。 | 实际调整、上传和确认人仍须结合 Finance 与 Wing／Retail Operations 分工确定。PT 二期尚未启动、CAPEX 未取得，上线时间及接口细节未定。 |
| 三系统整合文件 | Vivian 与 Sampson 沿用已发初稿，汇总 12 月 3 日、8 日讨论及未决事项，区分各系统上线前后的交接方式，并覆盖 PT 向 o9 提供月度货类 COGS、o9 向 PT 回传 OTB 和预计自然月末库存。 | 先请意臣、Novus 和 o9 分别复核遗漏及理解差异，再安排三方共同评审。受假期影响，可能在 2027 年 1 月；会议日期、交稿期限及发邀人均未定。 |
| 需求与 Wing 参与 | 意臣预计本周中发需求收敛清单，由新红与 Sampson 协调审阅。结合 Anita 与 Wing 的前期讨论，需确认零售运营中台的参与人、负责确认的流程及需求范围。 | 签核权限、业务复核时间、系统处理时间和会议安排仍待确认。应把业务复核 Lead Time 与供应商系统处理 Lead Time 分列，不把技术耗时当成端到端周期。 |
| 模型与数据依赖 | 波哥要求意臣整体复核模型首稿，先与 ICC／IT 确认可实现性，再用财务语言向 Anita 和 Finance 说明。AI SF 一期八类 Driver 及影响指标仍待业务确认。 | o9 UAT 尚未恢复，VPN 白名单待核；意臣本周先出自动化框架，完整方案需待环境恢复并完成实测。数据字典须标明 AI SF 与 DSC 既有字段的对应及新增字段。 |

以上为 12 月 21 日 09:59–10:42 AI Sales Forecast 周会及 Vivian 后续三方集成要求的增量。依据为同日周会逐字稿、会议录音、共享主档 v191 与 AI SF 蓝图 v30；录音和纪要仅作核对依据，不计作已公开备份。已讨论安排不等于需求签署、供应商接受、接口上线或模型获批。

## 2026-12-17 傍晚｜下周三项目 Teams 高层同步口径

| 项目 | 给 Vivian 的精简重点 | 本轮不写入 Teams 的细节 |
| --- | --- | --- |
| AI Sales Forecast | 下周一先向 Anita 提交 Weekly Interim Report；考虑 Ivy 下周休假，详细汇报并入 12 月 29 日下次周会。跟进意臣首版 User Requirement List。 | 不加入协调财务内部讨论 Wholesale Revenue 预测逻辑及 AI SF／PT 职责分工。该事项仍作为下午会议事实和内部待办保留。 |
| Planning Tool | 完成 12 月 18 日 EUT，推进下周 Dry Run；已建议 Dennis 建立 tracking list，统一记录和跟进演练期间发现的问题。 | 不写 Aaron 验证数据调整／重提／合并流程及操作耗时，也不延伸评估对 2027 年 1 月 FY28 正式预算提交的潜在影响。 |
| DSC – MFP & OTB | 上周已协助 Elsie 与 o9 及相关业务团队完成中英文字段命名的最终确认。 | 清稿、系统配置和实际签收仍须以回执核实，不把“最终确认”扩展成系统配置已经完成。 |

以上为本次 Teams 消息的取舍规则。完整项目事实、风险与依赖继续保留在下方周报记忆和共享主档。

## 2026-12-17 下午｜9+3 如何补实，批发收入由谁估算

| Vivian 需要了解的事项 | 已明确的做法 | 仍需跟进 |
| --- | --- | --- |
| 9+3 滚测 | 12 月实绩到位后，AI SF 只替换已结束月份的数据，保留 1–3 月预测。跨月周按日期拆分。另行重跑时要保留原版，便于对比。 | 请意臣说明如何区分已经推送给 Planning Tool 的未补实版、后续补实版和另行重跑版。Power BI 需能复核门店及货类明细。演示中的版本名和审批步骤待确认。 |
| 批发收入 | 加盟商取货及回仓的时点会影响批发收入估算。直营和寄售由零售额换算收入的处理方式，不能直接套用于批发。 | Sampson 先核对 Anita 在 12 月 21 日当周的档期，协调 Ivy、Anita 和 Vivian 讨论估算方法、AI SF 与 Planning Tool 的分工及对账方式，再向意臣反馈。会上提到的滞后一至两个月仅作举例。 |
| 零售运营参与滚测 | Anita 先与 Wing 对齐下一轮滚测如何分工。 | 建议由 Finance 和 ICC 介绍流程及责任，再由意臣演示工具。逐步核实输入人、审核人和系统权限，会议日期尚未确定。 |

**需求评审。** Anita 优先复核影响因子和人工规则，并与 Ivy 确认新系列增量放在 AI Trendline 还是 Planning Tool 调整项，避免两边重复计入。意臣预计 12 月 21–22 日提供需求初稿，签署时间待定。

**同店销售。** 演示第 2 期的同店销量明细和汇总均为 8，另一页显示 7，公式仍用 8 对比上年同期的 4。请意臣核对展示和计算引用，尚无证据表明生产数据出错。

依据为 12 月 17 日下午的需求答疑及 Trendline Actualization 会议记录、Teams 录像复核和蓝图工作记忆。

## 2026-12-17｜AI Sales Forecast 模型框架评审与内部复核 V3

| 已核实进展 | 风险／依赖与下一步 |
| --- | --- |
| 已完成首轮模型框架业务评审。下一版需以财务现行 Excel 方法为基线，逐项列出保留、修改、新增及未采用内容，并解释原因、影响和待确认人；意臣口述约 60%–70% 沿用现行方法，没有可核对分母，不能当作范围或进度。 | 先由 Finance 核业务规则，技术方案另行评审。类别分群、月／周建模、门店拆分、QTY／RSV／ASP 路径、F／R 销售分流、蚕食及情景模拟均须以真实数据回测，不能把本次讨论写成算法或验收结论。 |
| 12 月 17 日内部复核 V3 继续跟进 81 条未关闭意见，优先级更新为高 18、中 59、低 4；意臣 12 月 16 日稿已改写第 3 章，第 5、6 章、流程图及四张清单仍沿用前稿。 | 用户需求清单预计 12 月 21 日当周发出，具体日期、反馈期及责任人待确认。该安排不等于模型第二轮评审日期；下一轮日期由意臣 PM 提出。 |
| Wing onboarding 拟分两场：先核业务流程及角色，再用同一版 9+3 脱敏样例演示 AI 预测、业务调整、四区核平、拆店、下游对账和版本追溯。 | 业务授权及与讨论不一致的流程事项由 Ren Bo 与军爷确认，不再泛称 Management。两场材料是内部工作稿，不代表 Wing 已接受分工、需求已签署或费用已批准。 |

依据为[12 月 17 日模型框架评审转写](https://chatgpt.com/library?file_id=libfile_fde3_f-3844077d897c8191818583ed9cc15fe4_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[会议录音](https://chatgpt.com/library?file_id=libfile_fde3_f-a58bb95e281c8191a01630081f1589bf_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[内部复核 V3](https://chatgpt.com/library?file_id=libfile_fde3_f-6cf1e1d74500819184c9f017902d92dd_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[Wing onboarding 工作稿](https://chatgpt.com/library?file_id=libfile_fde3_f-8b1024cced908191b9a22aa66bc91468_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-16 晚间｜Planning Tool 培训准备与 SSO 风险更新

| 已核实进展 | 风险／依赖与下一步 |
| --- | --- |
| Sampson 已向参训人员发出 12 月 18 日 14:00–15:30 End-User Training 邮件，并附中英文用户手册 v1.0；所有 EDIT 与 VIEW 用户须在培训前完成登录及 Dashboard／Report 访问检查。缺席者会后收录影链接，并须在开始 Dry Run 前看完。 | SSO 仍是“预计 12 月 17 日完成”，尚无 Dennis 完成后台配置、全员试登录或逐人验权回执。登录或访问异常须尽快同时交 Sampson 和 Vivian 跟进。 |
| SSO 配置表已有 33 位具名用户工号；17 位 EDIT（含 3 位管理员）及 16 位 VIEW 与培训角色基本对应。 | 配置前核 Vivian 工号前导空白、Arthur 7 位工号及 Jess 两个邮箱域名；另实测伍琦可看 CAPEX／电商 P&L、Anita 与 YZ 可看全部中国财务数据且三人均只读。 |
| v1.0 中英文手册均为 88 页，新增公司邮箱／空密码／工号 SSO 登录指引及 MFA 附录。 | 英文版第 12、14、79 页的 `toe`、`natually`、`crush` 仍未修正；BS／CF 仍无独立操作章节。培训可现场补充，下一版手册应修文并补明确指引。 |
| 周会确认培训用版本与 Dry Run 版本分开，培训时锁定相关版本；本次 Dry Run 不演练 Actualization。 | 一月如更新 12 月实绩出错，可评估复制空版本或只清指定模块，再于首周重交含 12 月实绩的 9+3；这是备选方案，尚未批准为例行重置流程。 |

依据为[已发送培训邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-c59be0e1d9408191b278e0c23eaf56fb_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[英文用户手册 v1.0](https://chatgpt.com/library?file_id=libfile_fde3_f-99d705ac294c8191b957b95c1e550d43_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[中文用户手册 v1.0](https://chatgpt.com/library?file_id=libfile_fde3_f-7702c01057b88191a894a2c9956d6af3_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[SSO 配置表](https://chatgpt.com/library?file_id=libfile_fde3_f-e2433b902c608191a37a50812f56c159_15583dc88e508191963b6ed2390f4d47&account_id=personal)及 12 月 16 日周会记录。邮件已发不等于 SSO、权限或培训完成。

## 2026-12-16｜给 Vivian 的阶段材料复核与近期行动

| 项目 | 已核实的增量 | 风险／依赖与下一步 |
| --- | --- | --- |
| AI Sales Forecast | 已完成意臣 12 月 15 日阶段初稿 V2 的内部复核：81 条逐项意见全部待复核，其中 19 高、58 中、4 低；原 26 项诊断与之有重叠，不重复相加。首批六份材料尚未包含报告引用的正式《需求清单》。 | 请意臣按需求编号补来源、SOW 对应、状态、分期、确认人及修改位置。12 月 17 日用同一版 9+3 样本演示预跑、实绩替换、选版、调整、拆店、对账和异常恢复。Wing／Retail Operations 应在需求签署前完成 onboarding；基线选择、区域调整、锁版及发布权限仍待确认。 |
| Planning Tool | 生产部署、主场培训安排及只读用户范围沿用已核记录。 | 继续用普通用户账号核 SSO、可见范围和实际任务权限。BS／CF 独立操作章节、层级图及手册文字问题仍待修订回执；培训通知不等于登录和配置已经验证。 |
| DSC / o9 | 12 月 15 日 16:14 双语字段表已发出，财务与商品字段分别以相关团队建议为主；Layout 的 K／L／M 为原名、英文、简中。 | Caroline 的商品侧确认、各方签收及系统配置验证仍未取得。继续核 Target WOC 与期末 Turnover、加盟批发范围、黄金净重、拼写及 Wholesale Price 金额含义。AP 当前仍是 data／process／version first，不报成 AI 自动优化。 |

**汇报边界。** 阶段材料复核属于内部审阅，不写成供应商已接受或需求已退回；总体流程口头认可不写成接口、版本和责任正式签认。o9 环境、Finance 排期和 Wing 新增复核的影响分别记录，不笼统归为 Finance delay。

依据为[阶段材料复核 V2](https://chatgpt.com/library?file_id=libfile_fde3_f-e101cec2dc308191a7654a878e424769_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[12 月 15 日双语字段表](https://chatgpt.com/library?file_id=libfile_fde3_f-a99adbfa85e08191adb64b76673912ac_15583dc88e508191963b6ed2390f4d47&account_id=personal)及共享主档 12 月 16 日合并记录。

## 2026-12-15 下午｜向 Vivian 同步的新增组织与流程变化

| 事项 | 已核实进展 | Vivian 回来后需确认 |
| --- | --- | --- |
| Win 团队加入 | 未来预算及滚测 Topline 拟由 Win／Retail Operations 在前端统筹资源、与区域对齐目标及 Initiatives，Finance 提供数据、财务调整和 P&L 支持。高层流程预计不会整体推翻，但操作角色会变化。 | Anita 确认 Win 代表；项目组安排一至两个小时 immersion session，并在 User Requirement sign-off 前让其复核。更新流程 RACI、输入时间和审批点。 |
| 排期与责任留痕 | Ren Bo 与军爷要求把 o9 环境、Finance 参会限制和新增 Win 复核造成的影响分别记录，不能笼统写成 Finance delay。 | 建立变更及 delay log，记录原因、责任方、决定日期、影响节点和恢复计划；再核 1 月初稿、2 月确认及 8–9 月上线目标。 |
| 三系统集成 | 关键高层流程图方向获得口头认可；PT 仍按手工过渡及后续自动集成两阶段，颗粒度与版本控制已有初步方向。 | 最终文件由 Vivian／Sampson先审，发现与会议讨论不一致再请 Ren Bo 与军爷确认。Lead time、字段、版本和责任尚未全部签认。 |
| DSC／o9 AP | 当前 AP 是把既有 F／R／RU 类和重点系列业务逻辑系统化，先解决 data、process、版本和离线 Excel 问题；暂不是 AI 自动优化推荐。AP 与 AI 门店目标、o9 OTB 双向影响。 | 后续定义如何证明 AP 有效，候选包括覆盖率、人工改动率、售罄／滞销、库存及销售达成；本次未定 KPI 和阈值。 |

依据为[项目对接安排会](https://chatgpt.com/library?file_id=libfile_fde3_f-91937e3213908191bc22f456cfb5856d_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[集成调研与进展评审](https://chatgpt.com/library?file_id=libfile_fde3_f-ddeb4df98b188191ac7aafbf6705cd4a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。以上为已讨论方向和待办，不代表 Win 团队已接受角色、最终流程已签认或 AP KPI 已批准。


## 2026-12-15｜本周新增进展、风险与 Vivian 跟进

| 项目 | 已核实的增量 | 风险／依赖与下一步 |
| --- | --- | --- |
| AI Sales Forecast | 月度汇报将 8 个业务 Topic 标为 7 个已有阶段结论，12 月 17 日拟完成需求 Q&A 与 Trendline Actualization 收口；1 月蓝图初版、2 月确认仍是计划节点。意臣已把参考数据导入 o9 preprod，Data Status 可见。 | Month To Date 业务视图仍为空，Daily Refresh 的 Python 依赖安装超时；工单 703038 已建，12 月 14 日又出现安全原因临时停机。需 o9 给恢复时间，并用同批样例完成加工、显示和金额／行数复测；否则环境探索和模型验证不能报完成。 |
| Planning Tool | FY28 预算将由各地区及专题负责人通过 Planning Tool 向 Group FP&A 提交。12 月 18 日 14:00–15:30 主场培训已通知 EDIT 与 VIEW 用户；15 位 EDIT、16 位 VIEW 的分工已列。 | 与 Dennis 按账号验证 SSO 和只读范围：伍琦需看 CAPEX 及 Ecommerce P&Ls，Anita 与 Liu Yan Zun 需看全部 China Financials；三人均不得上传或编辑。邮件已提出范围，不等于配置和登录已验证。 |
| DSC / o9 | 12 月 15 日财务字段会明确：期末结果使用 Turnover（Weeks／Days），未来覆盖保留 Target WOC；Revenue 写全，次新店用 PY Opened Store RSV，成品黄金净重需标 FG／Ending／Gold Weight。 | Caroline 未参会，商品侧名称仍待会后同步。ASP／RSV CoC 先从财务界面隐藏，牌面价英文仍向数据治理核实；清稿、系统配置、自然月末库存回传及 OTB 测试签收均未完成。 |

**汇报边界。** AI SF 的 7／8、12 月底收口和 1–2 月蓝图节点是当前汇报计划，不写成签收；Planning Tool 的权限通知不写成账号验证通过；DSC 的财务字段对齐不写成财务与商品两方已逐行定稿。

依据为[AI SF 月度汇报](https://chatgpt.com/library?file_id=libfile_fde3_f-3e38868670d48191890bf76df3434908_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[o9 环境风险升级](https://chatgpt.com/library?file_id=libfile_fde3_f-fd3190fa5f0c81918be26b749ba7052f_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[Planning Tool 培训通知](https://chatgpt.com/library?file_id=libfile_fde3_f-def41e4720d88191a95184bd24fdcddc_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[Ivy 的只读范围回复](https://chatgpt.com/library?file_id=libfile_fde3_f-f5bd63a6e4288191bedec5c5d9852cbb_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[DSC 字段命名会议记录](https://chatgpt.com/library?file_id=libfile_fde3_f-3f6e07103b888191997323104fcc25e7_15583dc88e508191963b6ed2390f4d47&account_id=personal)。


## 2026-12-14｜本周与 Vivian 对齐的三项进展

| 项目 | 已核实的进展 | 接下来要确认 |
| --- | --- | --- |
| AI Sales Forecast | 已复核 12 月 11 日 SSSG 纪要。示例表的 570 个日期判断均吻合，但仍缺直营转寄售门店换号前后的销售对账。 | 建议请意臣补真实算例和交付日期。Accuracy 专题要区分同一对象多次预测的一致性与预测对实际的误差。12 月 17 日拟讨论的 Trendline Actualization 另行跟进。 |
| Planning Tool | 部署完成。已将 78 页用户手册 v0.5 的培训审阅建议与 44 条 UAT 登记逐项核对。两项 Critical 均为 Fixed。 | 12 月 16 日周会核实 SSO、试登及材料发放安排。建议 12 月 18 日用普通用户账号演练导入、查错、更正重传和交接，并补充集团报表与现金流复核。 |
| DSC / o9 | 会后已收到 1214 版财务字段表。407 个可见字段位置均有英文建议，其中 11 个已有简中名称，396 个待补。 | 财务复核 M 列并补 N 列，先核实 126–127 行疑似错位及两行隐藏的库存重量字段。12 月 15 日 OTB 测试复核与命名工作分别跟进。 |

本条用于安排后续跟进。供应商修改、培训材料批准和 OTB 验证结果均需以实际回执为准。三个项目的核对依据及具体行号见共享主档 12 月 14 日下午记录。

## 2026-12-11 傍晚｜Sampson 发给 Vivian 的英文周报

[12 月 11 日 17:57 发出的邮件及内嵌周报](https://chatgpt.com/library?file_id=libfile_fde3_f-bf4aef726cfc81918b9896e44b77655c_15583dc88e508191963b6ed2390f4d47&account_id=personal)覆盖 12 月 7–11 日，下周为 12 月 14–18 日。以图中英文版为本期已发送内容。邮件下方是 Vivian 的原始周会邀请，没有本期审批意见。原会邀显示的 12 月 17 日 14:30–15:30 属于财务系统周会，不能据此确定意臣专题时间。

| 项目 | 本期实发重点 | 下次跟进 |
| --- | --- | --- |
| AI Sales Forecast | 调研接近尾声。内地同店计算、定价商品价格带和换新抵扣原则已对齐。12 月 3 日及 8 日三方确认跨系统流程及版本管理规则。 | 先由 Anita 和 Wing 确认业务流程及 AI Trendline 的用法，再定完整滚测时间表。实发稿用 Wing，早期资料写作 Win。12 月 17 日计划与意臣讨论未决问题及 Trendline Actualization。 |
| Planning Tool | 12 月 7 日通报一期 UAT 已签收，41 项解决、3 项转二期。市场填报、集团合并。两类费用模板由市场直接上传，部分用户尚未测试 A&P 和 Professional Fee 模板。 | 15 日与 Dennis 核部署，16 日 Sampson 主持周会，确认 SSO、权限及手册。18 日 Sampson 休假，团队先讲 9+3，再分损益、库存、资本开支培训。23 日为新增内部演练，Novus 确认支持 21、22、29 日。 |
| DSC / o9 | 港澳及海外 MFP 测试完成，期初库存未导入，成品 OTB 待复核。各团队已交年度数据，内地试运行采用 FY27 8+4，实际数截至 11 月。 | 14 日与 o9 澄清 CoC 基期、WOC 与周转定义、未结生产订单口径，再统一共用字段命名。争取 15 日完成成本法下期末库存、周转及剔除加盟批发库存的验证。继续跟进内地 8+4 数据提交。 |

本期英文标题为 **Finance Systems Weekly Update**，署名 Sampson Sun。沿用一页红灰四列表格，栏目为 Project & status、1. This week's progress、2. Risks & dependencies、3. Next week / near-term plans。三方结论并入 AI Sales Forecast。英文实发版突出影响排期的业务决策，财务字段反馈条数等明细留作核对。

## 2026-12-11 下午｜给 Vivian 的三项项目更新

| 项目 | 已核对的进展 | 后续跟进 |
| --- | --- | --- |
| AI Sales Forecast | 内地同店销售专题明确了门店范围和同比基数。各报告期按期末重新筛店，本期和上年同期使用同一批门店，上年同期保留原始实际数。 | 在 Accuracy 专题与 BI 对账，确认历史门店范围能否重建，再讨论可接受偏差。 |
| DSC / o9 | 财务字段工作簿共 409 个字段位置、242 个不同原名。四位同事在 52 行留下 56 条非空输入，其中 46 条为命名建议、10 条为业务问题。I、K 两列共有 8 行、10 个单元格带红字，仅统计整格红字会漏项。12 月 10 日项目周会资料显示，港澳及海外 MFP 已完成 UAT，OTB 新成本口径和加盟批发剔除仍在验证。 | 拟约 12 月 14 日用 30 分钟澄清 CoC、市场或集团层级、目标期间及库存覆盖口径，再定字段名称。FY27 8+4 试跑中，计划月末与自然月末库存的衔接仍需核对。12 月 15 日是 OTB 验证目标。 |
| Planning Tool | 本次归档的 11 月 17 日超级用户培训记录补充了测试环境中的版本复制、实际数覆盖和汇率权限。复制计划版本时要同时保留数据及建模行，避免漏掉 CAPEX 等明细。用于外汇比较的虚拟版本只读。 | Dry Run 要明确实际数覆盖期间、锁定期间和版本负责人，并安排汇率或金价假设变动通知。12 月 18 日培训准备及生产权限另行跟进。 |

以上更新可与共享主档的 12 月 11 日条目交叉核对。DSC 依据同一轮财务意见及 12 月 10 日 PMO 周会材料，Planning Tool 依据 11 月 17 日培训记录。

## 2026-12-11｜AI SF 调研收口与 DSC 字段澄清

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| AI SF 调研收口 | 需求收集接近尾声，尚余 SSSG 计算规则和准确率专题；准确率场次暂拟约 12 月 28 日。韩慧已汇总未决问题及缺失资料，SSSG 会延长至 1 小时但仍先处理重点，余项另约专项 Q&A。意臣还需安排一次 Interim Insights 会议；这些均为工作计划，不代表蓝图已签认。 |
| Trendline Actualization | Ivy 明确要求讨论 Actualization。需让意臣说明实际数覆盖期间、未来预测保留、版本和审计追溯、与 PT 的金额对账，以及人工修正何时退出；不能把月初动作默认写成重跑整版 Trendline。 |
| 蚕食效应与新需求 | 需求研究需区分新品／新系列的真实增量和既有品类转移，防止 Trendline 与 What-if 重复计数，并用历史数据验证蚕食强度及持续时间。并行 9+3、Budget、13 周 Outlook、关店日期及部分重批等目前是测试场景，不是批准规则；SBUX 保持参考案例。 |
| DSC 字段命名 | Finance 已收集 Rita、黄元凤、卢傲环和沈娜意见，但仍需 o9 解释现有字段。12 月 11 日反馈表的 K 列有 5 个酒红字待澄清字段，涉及平均售价滚测／季度目标／差异、销售银码 CoC% 及商品目标销售银码。拟下周一约 30 分钟 Q&A；在定义未清前不提交最终名称。 |

依据为[AI SF 调研安排](https://chatgpt.com/library?file_id=libfile_fde3_f-14aaaacadf108191bfd8854f07193758_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[韩慧邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-78d4410d7f288191b579ebfba9ad0ab2_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[Ivy 的 Actualization 回复](https://chatgpt.com/library?file_id=libfile_fde3_f-a44138d67d3481918f1a603768b2be35_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[SBUX CTF 评审表](https://chatgpt.com/library?file_id=libfile_fde3_f-2f8517e11df081919533f06e86de03fe_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[DSC 沟通截图](https://chatgpt.com/library?file_id=libfile_fde3_f-40059a0c1d88819184dffc0a2f145f07_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[Finance 反馈表](https://chatgpt.com/library?file_id=libfile_fde3_f-a93196ea15bc8191b65d374696fdca8d_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-10 下午｜Vivian 年假交接与字段命名复核

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| 12 月 15–16 日交接 | Sampson 于 15 日下班前向 Dennis 核实生产部署和系统可操作状态，无论是否就绪都告知 Vivian；有风险提前告知 Ivy。16 日 15:00–16:00 由 Sampson 主持 Planning Tool 周会。就绪时请 ICC 同事参加并对齐 SSO、权限和试用；未就绪时请 Dennis、Andy 说明恢复时间及对培训和演练的影响。 |
| 12 月 18 日培训 | 14:00–15:30 全员主场，之后依次安排 P&L、Inventory、CAPEX 分场。Vivian 拟把许可名单交 Dennis 配权；20 个许可拟分 18 个、留 2 个，最终以名单为准。A&P 和 Professional Fee 拟改由各市场直接上传，集团仍负责合并；CAPEX 实际上传人待确认。 |
| Dry Run | 沿用 21、22、29 日主要安排，并拟在 23 日 10:30–11:30 查各市场进度。只有 Topline 和市场 P&L 至 NOP 稳定后，才安排 NOP→NP 和 CFO Scorecard；Jay 29 日返岗后收尾 BS／CF。新增 23 日内部安排不代表 Novus 已确认新增支持时段。 |
| 三方行动项 | Lead time 模板和业务时间待确认；可估事项写 PIC 和目标时间，具体日期未定时至少核预计月份。设计签署和 UAT 前继续澄清版本交接、接口触发、粒度、财历转换及过渡期手工备选。 |
| DSC／o9 字段命名 | 429 行工作簿由各模块用户先核中文业务含义和建议英文，`COC／CoC` 等不明字段先请 o9 澄清。Planning Tool 用语只是参考，本会未决定全部字段必须与其一致。Rita、沈娜、黄元凤等拟在 10 日下班前按模块反馈；Vivian 与 Sampson 拟于 11 日上午汇总复核，最终确认和系统采纳仍待回执。 |

依据为[Vivian 年假交接逐字记录](https://chatgpt.com/library?file_id=libfile_fde3_f-c4ab0284f7508191a6c4c72547c9ea0c_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[字段命名讨论逐字记录](https://chatgpt.com/library?file_id=libfile_fde3_f-d6865d58a3688191a55ed894deefd494_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[429 行复核表](https://chatgpt.com/library?file_id=libfile_fde3_f-bfb0cd9f982c8191b68ff1d15a1a33b3_15583dc88e508191963b6ed2390f4d47&account_id=personal)。日期按会议中的“下周”换算为香港／北京时间；自动转写人名和拟议日期仍以会邀及书面回执为准。

## 2026-12-10｜滚测分工与 DSC 运营周会新增跟进

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| AI SF 滚测时序 | FP&A 通常在前一月月底启动滚测，AI Trendline 需提前运行，月初 Actuals 到位后对既有 Trendline 做 Actualization；常规处理不是默认重跑整版。Topline 暂以每月 9 日供 OTB 使用为参考，端到端时间表待 Anita 与 Win 团队对齐后再锁定。 |
| 业务分工与排程 | Win 团队拟牵头销售预测方向和业务举措，FP&A 继续编制 P&L。是否以 AI Trendline 为起点、业务输入和复核时间尚未确定。Forecast Calendar 需支持可调整的自动排程及授权手动触发；供应商技术耗时不包含业务沟通和审批。 |
| DSC 港澳海外测试 | 港澳 MFP 已完成测试；OTB 逻辑暂未发现重大问题，但期初库存尚未入数，目标 12 月 14–15 日复核并争取 15 日关闭。正式签收、销售输入覆盖范围、币种表头 ADO 和业务复核回执继续跟进。 |
| 自然月末库存 | Finance 仍需 DSC 同时回传 OTB 与预计自然月末库存。o9 口头表示可做自然月末方案，但算法、适用范围、触发时点、精度及样例尚未提交；月度目标库存的拆分不能替代预计 EOH。 |
| 原料 OTB | FY27 当前试运行不含原料 OTB。滚动方案依赖 AP／DP 能力及发单审核流程；1 月推进、三模块联动压力测试和性能验证均属计划或待评审事项，不写成已批准上线日。 |

依据为[12 月 10 日滚测会议逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-22cbaa6754048191a4c5027ffb9f1a1f_15583dc88e508191963b6ed2390f4d47&account_id=personal)、[会后邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-37b8f2258fec8191bc9ce1a744c214c0_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[DSC MFP／OTB 周会纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-937ca2dcd3388191a6f97b8d31d3347b_15583dc88e508191963b6ed2390f4d47&account_id=personal)。同期录音未逐句独立校听。

## 2026-12-09 晚间｜AI SF Actuals 上传过渡支持待确认

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| 新增蓝图议题 | Sampson 拟在蓝图阶段向意臣提出：正式集成就绪前，支持 FP&A 完成 AI SF Actuals 上传。当前是待提出／待确认的过渡需求，不记为供应商承诺。 |
| 合同与服务范围 | Vivian 初步判断该 Actualization 可能不在 Hypercare 或维护合同范围。需核对具体数据、频率、支持期、责任、工时／费用和失败处理，再决定纳入蓝图、项目实施范围、单独支持安排或正式变更。 |
| 与既有流程的关系 | 该事项不同于 PT 一期由 Market & Function FP&A 提取并上传实际数，也不同于 PT 二期未就绪时在 AI SF 上传预测调整。周报应分别列示，避免把临时 Actuals 支持写成目标态接口或已批准的长期人工流程。 |

依据为 12 月 9 日[聊天截图](https://chatgpt.com/library?file_id=libfile_fde3_f-7a9c62ac039881919cd1698c8e02b220_15583dc88e508191963b6ed2390f4d47&account_id=personal)；截图未包含合同原文或意臣回复。

## 2026-12-09｜技术接口纪要与单租户风险需纳入管理层跟进

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| 三系统技术链路 | 12 月 7 日技术会已把数据湖、AI SF／DSC o9、Planning Tool 与 Power BI 的传输拆为九条链路。初步方向包括 AI SF 调 PT API 发送选定基线、PT 经 o9 OSS 回传调整后 Topline，以及 DSC／PT 经 OSS 或 API 交换 OTB、库存和周转目标。实际 RSV 来源、自动触发、路径、粒度、频率及端到端时限仍待 Novus、o9、意臣和数据湖团队验证。 |
| o9 单租户风险 | 意臣补充五项影响：共享表变更需双方共同评审；租户故障同时影响 AI SF 与 DSC；大型明细表可能产生性能压力；两项目需协调发版；未来拆分多租户的周期和成本较高。当前不把单租户写成最终选型。 |
| 与 12 月 8 日业务会衔接 | PT 回 AI 仍按“批准 Delta＋所用基线标识”理解；门店目标按 AI SF 发布至 DSC，PT→DSC 的月度货类 COGS 发布版另行保留。技术时效不能替代会中业务复核、返修和管理层截点。 |
| 管理跟进 | 建议由 ICC 牵头建立接口决定表与联合变更／发版机制，逐链记录 owner、触发条件、输入就绪、系统处理、业务核对、失败恢复和目标时限。同步把共享表、性能、共同故障域及未来拆租户列入风险清单。技术纪要和补充邮件均未给出责任截止日或风险关闭证据。 |

来源为[12 月 7 日技术会议纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-562db0e117408191839ebffb8e2ee854_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[意臣 12 月 9 日补充邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-5951607f6a048191ab5e82fb8459e5b1_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-08 晚间｜三方版本管理说明已补入

**财务定稿与门店目标。** 《版本管理说明-20261208.xlsx》已经列出预算、主要季度滚测、BOE 月度滚测和每周 13 周展望的版本示例。预算和主要季度滚测的两份定稿按财年、预测周期和同一主版号对应。财务选定的趋势线和拆店实际采用的基线都要保留，方便复核两边的来源。一轮调整结束也可出现 Final 后缀，识别当轮正式采用的版本时要核对官方标签。

**三方需要确认的事项。** 以一个预算和一个季度滚测示例走通 PT 与 DSC 的版本交接，逐项核对源版本、视图和 ETL 落地值，尤其是多条门店调整都落为 Store_Target 时如何回查。期间字段和四类预测的 Final 在 o9 的留存方式仍待确认。已有的 DSC 工作视图及快照约定可作为讨论依据。这份工作表列出了示例，未记录新增的责任人、截止日或接口签认。

## 2026-12-08 会后｜三方确认的业务口径与后续跟进

| 向 Vivian 同步的事项 | 会上结论及下一步 |
| --- | --- |
| 财务定稿与门店目标 | 每轮选择一版 AI Trendline 进入 PT。PT 将批准的调整差额和基线标识传回 AI，财务定稿和门店目标按同一财年、周期和版次对应。DSC 每周期接收一份正式门店目标。技术组仍需明确如何调度、谁发布以及跨系统如何回查版本。 |
| 滚测截点 | 自然月 9 日收工前，Caroline 团队开展 OTB 需要一版汇总 Topline，实体门店目标随后交付。集团实际 P&L 通常在 10 日收工前后齐备，预计 10–11 日装载；小滚测参考 14–15 日与 Karen 复核，大滚测的 COGS 经业务负责人审阅，可能至 18–19 日。Finance 需分别核实大小滚测、周末及返修窗口。 |
| 供应商耗时 | 已将会中估时填入中英文逐节点表。AI 单版全量约 3.5 小时、拆店约 4 小时，业务选版和区域复核另计。33 个节点的版本及耗时确认栏仍待签认；预算的 31 个适用供应商耗时格均待确认。请用核实后的技术和业务时间倒排整轮交付。 |
| PT 二期前过渡 | AI SF 先上线时，FP&A 可经 o9 的 AI SF 界面上传调整，再将批准总盘回填 PT 对账。意臣本周准备一页过渡方案，由 Sampson 与 ICC 复核，供下周向 Karen／Patrick 汇报。UAT 分过渡入口和正式接口两步验证，日期取决于 PT 二期排期。 |

拟于 12 月 9 日协调 ICC、Novus、o9 和数据湖团队核实两向接口、触发方式与耗时。DSC 另行确认自然月末预计库存算法及最迟接收门店目标的时间；Finance 汇总反馈后再交三家确认。依据为 12 月 8 日三系统对接会逐字稿和会后耗时表。

## 2026-12-08 午前｜三方会前终版与当天需锁定的事项

| 向 Vivian 同步的事项 | 已核实的进展与当天重点 |
| --- | --- |
| 会前材料已细化 | Final 将端到端流程归纳为 20 项活动，Cross-check 展开为 24 项；两者仍对应 12 月 3 日的 33 个业务节点，同一 M 编号在两表可能含义不同。供应商滚测及预算工时栏仍为空，文件名 Final 不代表三方已签认。[Final](https://chatgpt.com/library?file_id=libfile_fde3_f-93cf2f8e98dc81918556a986ebbcf027_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Cross-check](https://chatgpt.com/library?file_id=libfile_fde3_f-4d6743d27a4c81919b0e5d9775d91ba6_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| 版本控制要收口 | 14:00–16:00 以意臣前期调研／方案为起点，明确跨系统可识别的命名、选版、审批及锁版、发布、返修和重跑。主链路为选定 AI 基线→PT 批准版及 Delta→AI 实体门店周目标→o9 正式 OTB／预计库存→下一周期 DII；候选命名及权限均未批准，SBUX 继续只作参考。 |
| Lead Time 比较基准 | 16:00–17:45 先由孙方雨说明 DSC 现行时限，再由三家供应商分别填滚测／预算工作日。Sampson 已整理 Aaron 和 Anita 提供的 FP&A 现行滚测日历与关键节点，并准备高层级模板。常规比较用 6+6F 的香港 21 个工作日，12 月 9+3F 的 14 个工作日只作压缩参考；FY28 Budget 以 2027 年 1 月 4 日为 Day 1，财务日历列 2 月 3 日 Sonia／Kent 审阅。 |
| 当天必须确认的依赖 | Gate 1 的批准及锁版人、Karen 审后至少一个工作日返修、Delta 回传触发点、门店目标是供当轮还是下轮 OTB、o9 的 T+1 属运算还是跨系统推送，以及 AI SF 早于 PT 二期上线时的过渡流程。预算 1 月 6 日交 Topline，意臣／Novus 还要确认是否需在 12 月底预跑。 |
| 对外表述边界 | 目标工作日是会前倒排建议，不是供应商工时承诺；表内 20／24 项为同一业务链的不同聚合层次，不是新增两套流程。全节点手册的金额、版本号和耗时是教学示例。当天现场结论及会后书面回执才构成版本规则、端到端 Lead Time 和责任分工的完成证据。[全节点手册](https://chatgpt.com/library?file_id=libfile_fde3_f-959f189d58448191ad2de078eed1adfe_15583dc88e508191963b6ed2390f4d47&account_id=personal) |

最后 15 分钟用于汇总未决事项、负责人和补充材料。对 Vivian 的简报应突出“已完成会前交叉复核，现场仍需填数和确认”，不要把空白供应商估时、候选版本名或倒排日期写成定案。

## 2026-12-07 下午｜12 月 18 日培训、Dry Run 分工与三方会前准备

| 向 Vivian 同步的事项 | 已核实的进展与下一步 |
| --- | --- |
| 一期 UAT 与用户支持 | Sampson 在 12 月 7 日培训筹备会上通报一期 UAT 已签署、Dry Run 的 Teams 支持群已建。12 月 4 日记录的是 FP&A 会上同意签署及随后索取回邮；本次进展依据为 7 日会议通报。用户可在群内向 Novus 提问并回报演练进度。 |
| Ivy 对 12 月 18 日培训的要求 | Sampson 准备一张 9+3 端到端流程图，标清谁开周期、谁提交和谁合并。集团更新 12 月实际数时沿用已提交版本；集团要求改预测时，市场再调整重提。请 Vivian 确认是否介绍项目背景并带 FP&A 讲业务流程，Dennis 负责系统示范。Sampson 按许可证名单核人数，通用部分全员参加，模块填报再分场。 |
| 培训准备 | Dennis 准备中英文操作手册。生产环境就绪后，IT 配置 SSO、按角色开权限，用户在培训和演练前试登录。会议讨论过为 Winnie 等新用户预培训，授课语言、预培训时段和生产环境就绪日仍待确认。 |
| Dry Run 分工与时段 | Novus 线上支持为 12 月 21 日 14:00–18:00、22 日 09:00–13:00、29 日 14:00–18:00（北京时间）。内地 Topline 拟由金欣上传 REV 至 NGP，Rita 上传其余部分，两人需协调模板写入顺序。Aaron 代 Yetta 做集团合并；Vicky 可在市场上传完成后于 22 日开始集团库存，计划 29 日完成。31 日拟向 Ivy 汇报演练结果及上线准备。 |
| 12 月 8 日三方会 | 14:00–16:00 核版本控制，16:00–17:45 核耗时和过渡方案，17:45–18:00 汇总未决事项。6 阶段、18 项活动的供应商预计工作日仍待填写。请以 9 日 Topline 审阅、14 日 P&L 复核和 18 日终审分别倒排，确认 Gate 1 锁版人及各方交接点。 |

依据为 12 月 7 日《End User Training Plan for Planning Tool Go-Live》会议、Vivian 的 Dry Run 书面分工、内地 9+3F 时间表、集团财务日历及 12 月 8 日三方对齐工作簿。

## 2026-12-07｜周一更新：业务时点已补、AI SF W5 风险与三方会前待办

| 向 Vivian 汇报的事项 | 已核进展与下一步 |
| --- | --- |
| **Rolling Forecast 时点** | Aaron 已回复四个实例。重大 6+6F：9 月 7 日中午交 Topline、8 日 Karen 审阅、29 日 Sonia／Kent 最终评审；重大 9+3F：12 月 7 日中午交 Topline、8 日与 Ivy 复核、9 日 Karen 审阅、18 日 Sonia／Kent 最终评审。常规 4+8F、7+5F 没有单列同类 Topline 截点，完整预测分别于 8 月 12 日、11 月 11 日提交，Karen 审阅窗口分别为 8 月 14–18 日、11 月 13–17 日。通用计日规则及系统／人工耗时仍待三方确认。[Aaron 回复及原会邀](https://chatgpt.com/library?file_id=libfile_fde3_f-b20555552e588191a5974e2d640aa9bb_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| **12 月 8 日三方会** | 14:00–16:00 核版本命名、批准人、锁版／重跑与发布去向；16:00–18:00 用真实财务日期逐节点倒排输入、运行、复核和交接，区分可并行步骤，并讨论 AI SF 先于 PT 二期上线时的过渡。Aaron 的输入已取得；Anita／Rita 的 RSV Actuals D1／D2 到位点和业务复核时长仍待确认。 |
| **AI SF W5** | 意臣把门店／Dummy Store／调整、RMIP 调研及数据需求初版列为完成活动；蓝图结构／内部分工至 12 月 4 日为 10%，计划 12 月 11 日完成。o9 UAT 环境及数据视图 50% At Risk，WBS 评审定稿 50% At Risk。完整数据、跨租户共享、跳板机样本及 Finance／ICC 回覆继续列依赖；供应商百分比不等于蓝图签认或环境就绪。[意臣 W5 周报](https://chatgpt.com/library?file_id=libfile_fde3_f-015bea7b22c48191a074dd596c2d5195_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| **RMIP／AP** | Ivy 书面确认 AP 不作为预测 Qty 的硬上限。意臣需验证 Signature Collection 新产／增产分货量与增量销售、以及金价快速大幅涨跌时 F 类销售 Qty 与 AP 的关系。两项均未形成规则或结论；AP 字段、Store×CM 映射、快照、RGM 回传、日权重及周月转换继续进入蓝图验证。[RMIP 书面跟进](https://chatgpt.com/library?file_id=libfile_fde3_f-0b729c746ab08191a8d9fb529978082d_15583dc88e508191963b6ed2390f4d47&account_id=personal) |
| **Planning Tool Dry Run** | 12 月 21 日下午、22 日上午、29 日下午为 Novus 线上支持时段；用户按分工实操、在 Teams 群报版本和完成状态，并记录问题、截图与耗时。保留 V1A 基线、V1B 盲改、V1C 还原，实测差异发现、合并、锁版及报表效率。演练结果、性能、SSO 和关键问题决定是否上线，仍以 2027 年 1 月 4 日前的 FP&A 判断为准。 |

对 Vivian 的本周口径：把“向 Aaron 询问”改为“已取得实例时点”，不要把实例日期直接换算成系统承诺；12 月 8 日现场结论和会后书面回执仍是版本规则、端到端 Lead Time 与过渡方案的完成证据。

## 2026-12-06 晚间｜Planning Tool Phase 2 Actual 与 Funds Centre 映射补核

- **v38 没有新增编号，实质更新 P2-004／009。** 当前仍为 23 项、全部未关闭、0 项高优先级未关闭。对 Vivian 汇报时可写“新增 0、更新 2”，但不能写成二期范围、接口或交付已经批准。
- **Actual 来源和粒度。** PT 从 Lucanet 接收财务实际 REV，粒度为组织架构 Level×货类×月，不到门店；o9 从 ICS 取中国门店×中模历史 REV，仅供自身参考。实际 SG&A、其他收支和税项按 PT 最细 Cost Centre／费用科目×月导入，命名与口径映射放在 PT 外部。财务与 ICC 要在二期设计前确认明细、Level 差异、映射表及承载位置。
- **SAP S/4 预算控制边界。** S/4 只接收 Funds Centre，PT 二期按 Cost Centre 编预算；映射包含 1:1、多对一，以及香港／大区、ICT、国际部公共池按 Budget Owner 拆分。Adaptive 支持多对一不等于落点已定；Vivian、Vicky Chui、Sean Wong、Issac Lau、Lydia 与 ICC 先盘点全量清单，再确认 PT、外部 ETL 或 SAP 承载及维护责任。
- **待办边界。** 英文页签、Glossary 和未列行未做全量逐项复核；旧的 UAT 后段、AI 模型会议其余部分、截图、流程 PPT 与 12 月 8 日工作簿继续列待处理，未读部分不视为无新增。

依据：[Planning Tool Phase 2 用户需求清单 v38](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal)及[12 月 3 日三方对齐终版](https://chatgpt.com/library?file_id=libfile_fde3_f-ff5dc2e230b08191aaa331a4250b13c0_15583dc88e508191963b6ed2390f4d47&account_id=personal)中文页签第 9、39、41 行。

## 2026-12-06｜Planning Tool Phase 2 台账的新增及修订

- **台账现为 23 项，仍是候选／待评估清单。** v37 新增 P2-023“P&L 与库存 COGS 桥接及对账”，把 12 月 3 日 UAT 中 Ivy 提出的 P&L COGS 至 Product COGS 调整桥、内地／香港统一口径和联动要求纳入二期。需继续确认调整项、来源、期间、货类及与 Actual、o9 接口、情景重算的依赖；登记不代表范围或开发已批准。
- **三项集成边界补正。** P2-008 补入 PT 按批准总盘计算月度货类 COGS、o9 回传汇总 OTB 与剔除加盟商自有库存后的自然月末 Reporting EOH，新的周转目标原则上进入下一预测周期；P2-009 补入 Cost Centre→SAP Funds Centre 映射及按预算负责人分摊规则，承载系统和维护责任仍待定；P2-017 明确 PT 回传批准目标减所选 AI 基线的差额，换基线时按最新目标重算，PT 调整仍限内地总盘，区域月目标由 AI 侧录入并核平后拆店。
- **存量项目结转保持分期。** P2-021 明确一期可手工导入并标记新旧项目、计算折旧／摊销；二期的 Actual 结转基线和自动连接取决于源系统字段，不能把一期手工能力当作自动结转完成。
- **Sampson 向 Vivian 汇报时的边界。** 可报告“新增 1、实质更新 4、总计 23”，同时注明 23 项均未关闭、0 项高优先级未关闭，负责人、实现、预算及日期仍须后续确认；未完整读取的旧资料继续列待处理，不据此认定无新增。

依据：[Planning Tool Phase 2 用户需求清单 v37](https://chatgpt.com/library?file_id=libfile_fde3_f-c27ac73f4a688191b67b11725f1c9cd5_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-12-05｜Vivian 对 12月8日会前准备的新增要求

| Vivian 的要求 | Sampson 的待办与汇报边界 |
| --- | --- |
| 三系统统一版本控制 | 沿用 Ivy 先前分享、与 SBUX 实务相近的方向，但把 Planning Tool 与 DSC 的数据进出步骤一并纳入，目标为三系统统一命名或一致识别，避免混淆和重复。12 月 8 日现场确认最终规则；SBUX 只作参考，不写成 CTF 已定方案。 |
| 业务复核时间与 Actuals 到位点 | 向 Anita／Rita 确认其团队各复核节点所需时长，以及最新月份 RSV Actuals 通常在 D1 还是 D2 可用；未获回复前不把候选值写入承诺时间线。 |
| Rolling Forecast 的最迟边界 | 向 Aaron 确认 Topline 和最终 P&L、Inventory、B/S、Cash Flow 最迟需何日完成，并与 Karen 完成复核，用于反推端到端 Lead Time。 |
| 关键人参会 | 确认 Ivy、Anita 是否参加 12 月 8 日讨论；当前只见 Vivian 的询问，未见接受会邀或出席确认。 |
| 12月3日纪要用词 | 将 `Next Steps` 改为 `Outstanding Items from Dec 3 Meeting`，避免把全部遗留项误解为只在 12 月 8 日讨论。用词调整不改变事项含义、负责人或完成状态。 |

依据为 Vivian 12 月 5 日 10:08 邮件及同日上午纪要评论。[会前数据点](https://chatgpt.com/library?file_id=libfile_fde3_f-cb11247ff25c8191a3bff2ef0b714382_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [纪要用词意见](https://chatgpt.com/library?file_id=libfile_fde3_f-9ca466cbf20c8191a0837208cc99f680_15583dc88e508191963b6ed2390f4d47&account_id=personal)。本轮没有对方答复或邮件发送回执，不将拟询问内容记为已完成。

## 2026-12-04｜一期 UAT 已获 FP&A 会上签署，三方与 Dry Run 后续

| 向 Vivian 汇报的事项 | 实际进展及下一步 |
| --- | --- |
| Planning Tool 一期 UAT | 业务用户确认复测可用，Ivy 在 12 月 4 日会上代表 FP&A 同意签署。ICC 提出 SSO 继续跟进，会上未列为签署阻碍。含 CAPEX 的 7 个工作簿共 44 项，41 项关闭、3 项列入二期、0 项开放。给 Ivy 和 Lydia 发简短纪要及书面确认请求，分别跟进两方回邮。 |
| Dry Run | 12 月 18 日计划终端用户培训。Novus 线上支持时段为 21 日下午、22 日上午及 29 日下午；各市场按分工自行上传并记录错误、截图和耗时。请各负责人确认 SSO 试登录和上传人手。FP&A 根据演练结果及性能决定是否上线，目标在 2027 年 1 月 4 日前作出判断。 |
| 三方接口 | 12 月 3 日会后的 Final(2) 中英文对齐表均有 33 个业务节点，Session 1 流程方向 33/33 已对齐。Session 2 有 14 项定稿、17 项待会后补齐、2 项为内部步骤。会后邮件按 AI SF 10.1 发实体店周目标、o9 12.2 结合自身 26 周计划与 AP 测算 OTB 说明。12 月 8 日跟进周月转换、接口字段及未决责任。 |
| AI Sales Forecast | 意臣送交更新后的 WBS 并请回邮；1 月 11 日拟交首版蓝图和原型。与 Ivy 确认 FP&A 在预算高峰可留的预审时间，再核首批上线、试运行与陪跑的起算和验收证据。门店分配已澄清 AP 可提供组货结构，库存件数需另找依据。 |
| DSC／o9 | 12 月 4 日 PMO 通报 MFP／OTB 的 Rel 1 UAT 已完成，港澳及海外 OTB 仍在验证。DP 于 12 月 2 日开始培训及 UAT，进度 5%；AP 开发配置 80%，计划 12 月 17 日开始 UAT。1 月初拟做 AP／DP 跨模块测试。 |

依据为 12 月 4 日 UAT 签署会议、更新后的签署材料和问题汇总、Dry Run 分工会议、DSC PMO 进展邮件、意臣 WBS 确认邮件及三方会后 Final(2) 对齐表。

## 2026-12-03｜下次会议前要落实的两项跟进

- **Sampson 向 Ivy 回报 FP&A 的接受情况。** 在下次会议前向 FP&A 核实是否接受当前一期 UAT 结果和设计，并说明签收后进一步修改设计将按收费变更申请处理。把 FP&A 答复及 Nana 对中国区中央仓周转的复测结果带到 Vivian 安排的签收短会；正式签收仍待记录。[Ivy 12:09 的书面要求](https://chatgpt.com/library?file_id=libfile_fde3_f-644bce8046d081919d4d50e92132f013_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **三方会后核对表传阅前需同步中英文状态。** 工作簿有 34 个业务节点。中文表第一场流程确认已勾选 32 项，9.2 月拆周及 Budget 成本中心／资金中心映射待确认；英文栏仍有 34 项待确认。最终确认栏两种语言均有 32 项待确认、2 项内部步骤不适用。对 Vivian 汇报可引用上述进度，接口及版本签认以最终记录为准。[12/3 会后双语工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-e2c5ad0473e081918c33db10934939b2_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-12-03｜会后状态与 Vivian 跟进

- **Planning Tool 一期尚未正式签收。** 12月3日 UAT 评审中，Nana 指出中国区中央仓周转公式在排除电商后还需排除独立模块的钟表 COGS。Dennis 已作公式修正，Nana 需用实际数据再核。Ivy 明确复测确认前不能向 Novus sign off，并请 Vivian 另排约15分钟正式签收会。因此会前的29／31关闭、0项 Critical／Major 阻塞不等于 UAT 已签收。[UAT 评审转写 43:59–01:00:38](https://chatgpt.com/library?file_id=libfile_fde3_f-d97871dd78088191bf9b201461c58828_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **三系统总体流程方向已对齐，接口细节继续开放。** 下午两段会议完成逐节点供收方及粒度检查。AI SF 用同一前瞻门店范围和状态向 DSC／o9 发布真实门店周目标；AI／o9 共享零售周，AI 负责周↔日↔PT 自然月的总量守恒转换。实际数可增量、滚动预测按完整 Horizon 全量刷新；PT 的 DII／WOC 调整供下一预测周期，不回改当前轮。[流程讨论](https://chatgpt.com/library?file_id=libfile_fde3_f-c28fd3c463508191b9741c2e3e9f00f9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [粒度与接口研讨](https://chatgpt.com/library?file_id=libfile_fde3_f-fb39ebf0f6548191b4dcbf299975f41f_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **本周立即跟进。** Sampson 更新流程图、核对表和 glossary，向 Anita 团队核 Week 1；o9 给意臣一版门店×中模 AP 历史样例，意臣评估是否可用及接点；Vivian／Vicky／财务与 ICC 继续 Cost Centre→Funds Centre 映射；新洪另组技术会处理连接、部署和租户。12月8日接续版本命名、release、各系统 lead time 及本次未决项。PT→DSC 的周数据来源、AP 当期／上版及软／硬约束均不得先写成定案。

## 2026-12-03｜会前终版与 Vivian 跟进

- **三方会材料已就绪。** 终版主持拆解手册、议程和单页目标态流程图已完成。会议按端到端节点核 AI SF、PT、DSC／o9 的提供方、接收方、粒度、口径、版本和接口。当前状态是会前准备完成，不写成三方已签认。[主持人拆解手册](https://chatgpt.com/library?file_id=libfile_fde3_f-147f2563b7648191a5de6b9c72a13f58_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [终版议程](https://chatgpt.com/library?file_id=libfile_fde3_f-ffedc767c5c081919f86e6b5d35d8eb3_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **现场优先拍板。** 重点确认 PT→o9 的 COGS 取库存成本还是 P&L COGS、PT→o9 传全额还是差额、AP 给 AI 的版本和接点、Collection RSV 的真实来源、ICS 原币期初库存接口，以及 Cost Centre→Funds Centre 映射放在哪一端。Gate 2 的 o9 买货审批与 PT 财务库存／DII 下轮约束要分开。
- **口径提醒。** PT 不提供门店明细，门店目标看板应取 AI SF 或共享数据层；Market 是经营／财务市场，Channel 是直营、加盟寄售、加盟批发、电商等渠道；周与自然月通过共同财历映射，月度对账时 RSV／Qty 分别加总、ASP 重算。
- **DSC 回测新证据。** 牌面价法与成本价法截图显示，期初成本价 524.55 亿元几乎等于财务 524.54 亿元；但期末成本价 524.46 亿元仍不能直接与财务 555.68 亿元比较，须把入库范围、拆货及其他调整5.63亿元、币种和货权拉齐。该截图支持继续做同口径回测，不代表已决定切换算法。[回测截图](https://chatgpt.com/library?file_id=libfile_fde3_f-0f32490517708191bf5b38d869f62fdd_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-12-02｜晚间更新，供 Vivian 跟进

- **一期 UAT。** 12/3 给 Ivy、Lydia 的会前材料按新分类统计，31 条中 29 条关闭，含 9 条系统修复及 20 条接受现状。报告列 0 项 Critical／Major 阻塞。余下 2 条已完成修改，Nana 核仓库周转中电商成本的排除，Vicky 核金价调整在 Elim 或 Group (Only) 的录入。CAPEX 已单独签收，整体签收仍待会议结论。二期另跟踪 P&L 商品 COGS 拆分需求。[12/3 UAT 签收会预读页](https://chatgpt.com/library?file_id=libfile_fde3_f-f5ae4817d974819190679b900a197121_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **AI SF 建模评审已举行。** 后续请意臣用相同样本比较单店预测与同渠道长尾门店分组后下拆、直接预测 RSV 与分开预测 ASP／Qty，并说明 F／R 替代在哪些条件下成立。数据湖已有表字典，血缘、手工输入及权限继续跟进。12/3 三方会需核清 PT 汇总接口及数据责任，模型表现与蓝图签认按后续证据更新。[12/2 建模评审逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-084a854cfe7c8191b2a2511a1764d01a_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-12-02｜三系统会前对齐与 Vivian 跟进

- **12/3 三方会。** 12/2 13:42 内部英文纪要已发，唯一附件为 Final_Verified 核对表。工作簿已纳入意臣 8 问、Novus 11 问、o9 5 问，共 24 问。中英核对表各列 33 个业务节点，双语术语表有 48 条。12/3 14:00–16:00 由 Vivian 说明系统边界，按节点对齐提供方、接收方和数据。16:00–18:00 由 ICC 与供应商确认粒度、主数据、字段及接口。下午已修订三页目标态图，外发、接口签认和行动关闭仍逐项用证据确认。[内部已发纪要及附件](https://chatgpt.com/library?file_id=libfile_fde3_f-5de7eae22b648191a185f65f1597723a_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [最新目标态图](https://chatgpt.com/library?file_id=libfile_fde3_f-b7cd332574508191a5bf812df943905b_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **AI Sales Forecast。** 已完成本轮门店调整／Dummy Store 业务讨论。财务锁定批准总目标，AI 按大区月目标分配到门店并按周拆分，DSC 接收真实门店周目标。常规沿用所选基线，重大变化的重跑分配及技术触发条件待设计；允许评估前一轮 AP，输入点和版本仍待对齐。周五拟继续 RMIP，建模方案、本周 UAT 环境和数据就绪及 WBS 提签按实际回证更新。[下午讨论逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-1dbdfdae11788191ba001c793bf15dda_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [上午项目同步](https://chatgpt.com/library?file_id=libfile_fde3_f-ec5215b1a23081918abce30dbb6adebb_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **Planning Tool。** 一期保持 Excel 建模与调整后提交 PT 的路径，输出完整 P&L 和批准 Topline，可供下游 UAT 与核对，技术交付方式待确认。二期目标态将 driver 调整及财务目标追溯纳入系统。UAT 签收、12 月培训和 1 月上线分别追踪。12/31 仍为有条件的上线公告目标，实际使用计划为 1 月预算周期。成本中心到 SAP 资金中心的映射由财务与 ICC 待定。[上午项目同步](https://chatgpt.com/library?file_id=libfile_fde3_f-ec5215b1a23081918abce30dbb6adebb_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [最新目标态图](https://chatgpt.com/library?file_id=libfile_fde3_f-b7cd332574508191a5bf812df943905b_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **DSC／o9。** 推进 MFP／OTB 及 FY27 实际业务数据的测试。港澳及海外测试仍按 12/2 当日目标记录，AP 预计 12/18 开测，12/31 计划核对自上而下与自下而上的 OTB，1 月拟做贯通 UAT。12/3 核实 o9 MFP 1.4 与 AI SF 拆店的职责、送 PT 的 OTB 版本及周转口径。排期结论以项目回证为准。[12/2 上午会议转写](https://chatgpt.com/library?file_id=libfile_fde3_f-ec5215b1a23081918abce30dbb6adebb_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-12-01｜下午更新，供 Vivian 跟进与周报引用

- **Planning Tool UAT。** 六份脚本共 31 条 Issue Log，27 条标 Fixed、3 条待复核、1 条进行中，汇总页评估该范围内有 0 项 Critical／High 阻塞。CAPEX 单列。剩余为库存 COGS 直传（Vicky 记录已与 Elsie 对齐方向，仍待配置和复测）、集团 COGS 调整行的层级、100K 报表显示和 OTB 平铺。Jay 已留 Currency Realignment 书面复测记录。Vivian／Sampson 继续收逐人确认，准备本周短会与对 Karen、Patrick 的事实通报，再走正式 UAT 签收。[问题汇总](https://chatgpt.com/library?file_id=libfile_fde3_f-ec3899b764808191961c90023c428859_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [库存／OTB 脚本](https://chatgpt.com/library?file_id=libfile_fde3_f-a78a1758403481918989e8a3d15cede7_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **培训与上线准备。** Dennis 承诺 12/7 日终交培训大纲供 Ivy 审阅，12/18 拟用共同基础和分模块教学。Vivian／Sampson 核名单、准备约 30 分钟 Dry Run 用户说明并与 Novus 确认 Office Hours，优先讨论 12/29 下午支援及关键日 hypercare。生产预留独立训练版本、验证 SSO 和访问范围。12/31 上线公告目标取决于演练、培训、主数据等准备结果。[UAT 签收与培训逐字稿](https://chatgpt.com/library?file_id=libfile_fde3_f-f2b3d750cfdc8191bce211785fb2f90f_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **下午 9+3 Dry Run 对齐。** Aaron 代集团 FP&A 串起汇率及金价假设、开版、市场 Topline、给 OTB 的取数、集团报表和锁版。Vivian／Sampson 协助开版。演练拟由 Sampson 请 Rita 自选一笔盲改，Aaron 找出差异后请 Rita 还原，保留 V1A、V1B、V1C 并实测差异发现、修订、合并及出表用时。CFO Scorecard 约 10 分钟为演练验证目标。12 月初版实质为 8 个月实际＋4 个月预测，拟 1 月复制版本并替换 12 月实际，形成正式 9+3。[下午 Dry Run 走查](https://chatgpt.com/library?file_id=libfile_fde3_f-96a35da1c464819184aabed3d0d44466_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **Karen 报表格式。** Vivian 请 Frank 参照 CFO Scorecard 的取数衔接，将 Planning Tool 的 P&L、BS、Cash Flow、Inventory 导出链接到 Karen 的既有 Excel 格式，用于 FY28 预算及后续月度预测。Aaron 的 P&L 及 Jay 的 BS／CF 样板已提供，库存样板、链接方式和导出效率待跟进。[Vivian 的格式要求](https://chatgpt.com/library?file_id=libfile_fde3_f-94347ed3d85881918cb04dd5091a4a51_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **三系统 12/3 会前准备。** 11/30 已将前版议程和流程图发 Ivy、Elsie 征求意见，抄送 Vivian。最新四页签双语工作簿加入术语表，将意臣 8 条、Novus 11 条问题挂到节点，o9 栏待补。14:00–16:00 先对齐流程、系统边界和供收方，16:00–18:00 再对齐粒度、财历、口径、接口及签认。重点带出 Data Lake 的 Actuals 来源和库存与财务成本口径的依赖。新版供应商发放及签认待确认，版本及上线错峰留待 12/8 接续。[11/30 内部发送邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-582553258a3081918a51b661eac726a3_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [12/3 最新工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-8ce5a5af5a4081919a78e3f144ec748a_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-12-01｜Vivian 跟进与周报输入

- **Planning Tool Dry Run。** Vivian 09:15 修订表以 12/21 为市场演练主日，Sampson 带 Winnie 跑 ID Topline 和 P&L，Aaron 代 Yetta 处理 A&P／Professional Fee 及集团合并，P&L 合并建议从 12/22 开始并在 12/29 前完成。沈娜负责 CN 市场库存，市场库存及 OTB 可排 21 或 22 日。Jay 列为 29 日 BS／CF 承接人，CAPEX 由团队 21 日开始、最晚 29 日完成。各人出勤、AM／PM、替补、Aaron 的支持及 Novus 支援待确认。集团库存拟由 Vicky 负责，Elsie 协调。[Vivian 12/1 修订邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-6ca06dec8de08191bdf02f09003dac46_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **9+3 讨论。** 已备中英流程及讲解稿供 Ivy 过目。提请确认 CEO／VC 是否及何时提前看 Topline、谁授权管理员锁定唯一 Final；请 Dennis 核开店承接、市场自锁和按范围重开。沿用初版 9+3 用于 FY28 Budget 比较的演练口径，最终比较版本以确认结果为准。[11/30 中英讲解稿](https://chatgpt.com/library?file_id=libfile_fde3_f-9c17ffded39c8191bd519b81db79a489_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **12/3 三方会。** 已汇集 Novus 11 项及意臣 8 项问题。新工作表按 14:00–18:00 排好，前半段对齐系统边界、流程和交接双方，后半段对齐粒度、日历、定义及接口。Vivian 请先给 Ivy 和 Elsie 审阅方向及模板，再按反馈传阅。供应商正式会邀、o9 回复和签认待后续核实，12/8 拟接续版本与上线错峰讨论。[最终排版工作簿](https://chatgpt.com/library?file_id=libfile_fde3_f-533448f00ed48191b4430b488bcdc0d4_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Vivian 审阅顺序](https://chatgpt.com/library?file_id=libfile_fde3_f-afb2e62a2ce881919db74cfe1586d7bf_15583dc88e508191963b6ed2390f4d47&account_id=personal)
- **AI SF 蓝图与排期。** 供应商已给 WBS 3.0 审阅版。待给 Ivy 安排模拟数据原型预审，按业务、模型、数据集成三线准备验收证据，并与 ICC 和供应商确认蓝图交付及财务反馈窗口、o9 测试环境。周报以已提交的版本、已完成评审和当前风险表述，送审里程碑保留待确认状态。[11/30 周会纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-68331245bf548191923e04816413f44e_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [WBS 修订邮件](https://chatgpt.com/library?file_id=libfile_fde3_f-91707da31eb4819184041c9b0d2f3014_15583dc88e508191963b6ed2390f4d47&account_id=personal)

## 2026-11-29｜11 月 23–27 日周报复核与下周重点

- **汇报原则。** Vivian 版写实际工作产出、对业务的影响和待决定事项。Sampson 要求以 CAPEX 签收、准确率内部初步对齐等结果呈现进度，省去会次数量。拟议排期注明状态，沿用本周进展、风险及依赖、下周重点三栏。
- **AI Sales Forecast。** Finance 与 ICC 已初步对齐准确率评估的预测版本、同店范围和实际 RSV 比较口径。供应商仍需确认样本、评分与重复运行容差。后续安排门店调整、Dummy Store 与 RMIP 专题，核蓝图初稿与财务审阅窗口。
- **Planning Tool。** 一期 CAPEX 已签收，其他模块由原提报人按 Issue Log 及脚本截图进系统复测，争取 12/1 收反馈。总体 UAT 签收取决于实测结果。IT CAPEX 四笔付款默认月份仍待业务确认，大部分增强需求记录为二期候选。Actual 上传跟随统一 FP&A 计划，初版 9+3 用于 FY28 Budget 比较。
- **DSC／三方会。** 内地业务认可一期 MFP／OTB 问题的处理及库存差异原因，DP 联测项与试运行准备单列。港澳／海外以 12/2 为 UAT 目标，生产准入后续确认。下周跨项目首要事项为 **举行 12/3 三方会**，推进端到端交接、数据粒度与责任对齐，重点关注 DSC OTB、期末库存与 Planning Tool 财务输入。会后按共同结论细化 12/8 版本发布与错峰议程。

依据：[已复核英文周报](https://chatgpt.com/library?file_id=libfile_fde3_f-ee9b595744f48191a3ddeb07a17d251c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [Vivian 上传口径回复](https://chatgpt.com/library?file_id=libfile_fde3_f-54fd59c4a5108191932f3f7dc803f26c_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [五项目共享工作记忆](https://chatgpt.com/library?file_id=libfile_fde3_f-4feb1ed9ec848191a90509691f99d7af_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

## 2026-11-26｜组合周报与 Vivian 跟进的最新口径

- **AI Sales Forecast。** 将需求调研后的事实、供应商排期草案和管理层签核拆开写。2027-01-21 不可作财务签核承诺日，1 月初稿先预审，管理层详审另排。准确率专题已延后，要随数据粒度、初步模型验证与三系统进展再约。
- **Planning Tool。** 分开汇报 12/1 本轮 UAT 复测书面回执、后续 UAT 正式签收、培训准备和 Dry Run。12/21、12/22、12/29 是工作排期。FY27 9+3F 的流程按角色、提交对账、锁版合并和授权更正讲清楚，工作日历另列。
- **DSC。** PMO 的 11/20 截点进度须带日期。MFP／OTB 回测差异、Go／No-Go 与市场验收从各自证据确认。组合更新需带出库存成本和周转口径对 Planning Tool 财务测算的依赖。
- **三系统。** Warm-up 总结及两个内部占位已发，外部人员补邀待名单。跟踪 11/27 名单、11/30 问题及建议、12/2 会前汇总。12/3 先看端到端 I/O 与粒度，12/8 再做版本和错峰过渡。架构与数据集成由 ICC 牵头，Finance 带业务流程及财务决策输入，流程图和共同数据字典继续跟踪签认。

依据：[五项目共享工作记忆](https://chatgpt.com/library?file_id=libfile_fde3_f-4feb1ed9ec848191a90509691f99d7af_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [11月26日一期复测与协作纪要](https://chatgpt.com/library?file_id=libfile_fde3_f-5d83a1d8fb688191bf99ea54263710d9_15583dc88e508191963b6ed2390f4d47&account_id=personal) · [三系统会后书面口径](https://chatgpt.com/library?file_id=libfile_fde3_f-1870096ec7908191b222a729a754d83a_15583dc88e508191963b6ed2390f4d47&account_id=personal)。

更新日期：2026年10月13日。适用人：Sampson，周大福 Finance System Manager。用途：下次编制财务系统组合周报、Vivian Catch-up 纪要或行动项前，读取本页及共享记忆主档，继承已确认的工作方式，再根据新证据更新。以下新增 10 月 13 日邮件与行动项记录；原 10 月 7 日确认的周报内容保留为历史基线。

本次复盘的核心结论：周报需要同时做到项目事实准确、跨项目依赖清楚、管理层容易阅读，以及交付物真实可见。用户已确认的修改必须累计保留。稳定偏好可长期沿用，项目状态和每周重点必须带日期，不能把旧稿或旧计划当作新一周的事实。


## 2026-10-13｜Vivian 1:1 与 Sampson 行动项增量

### 本次事实与版本基准

- 本节适用日期：2026-10-13。第 1 项已在新邮件中标注完成；第 2–5 项仍为会后跟进计划，不代表已经完成。相对时间以 2026-10-13 为基准，不能在以后自动顺延。
- 最新用户修订附件：《Sampson_后续重点与行动项_20261013 (1).xlsx》，文件标识 `libfile_0493c5d62c6881918321505a0b1bc6d0`。内容与排版修订以用户最新附件、明确删除及本次邮件为准。
- 新增邮件来源：《回复_ Weekly 1_1 meeting with Vivian.msg》，文件标识 `libfile_6159ab5d4af48191a7434ead547faf28`。顶层邮件由 Sun Yang（CTFCN-孙洋，署名 Sampson Sun）发给 Vivian，客户端发送时间为 2026-10-13 11:35:46（UTC+08:00）。这是 Sampson 的会后跟进邮件，不是 Vivian 的回复或批准。
- 英文交付：《Sampson_Action_Items_EN_20261013.xlsx》，文件标识 `libfile_611e8108848c8191b9d04ca02f589866`。这是邮件发送前的英文行动表。第 1 项后来已在邮件中更新为完成；本次只更新项目工作记忆，原 Excel 未改写，后续不能将其待核查状态当作最新状态。
- 9 月周报及 10 月 7 日确认状态在下方保留为历史快照。本轮没有足够依据将合同签署、项目启动、SIT/UAT 完成或上线状态升级。

### 最新五项行动状态（最新邮件优先，修订表作交叉参照）

| 优先级 / 时间要求 | 关注领域 | Sampson 下一步与协同对象 |
| --- | --- | --- |
| 已完成；原列 P0 / Immediate | AI Sales Forecast：合同工时核查 | Sampson 最新邮件标注 Already Done，并记录 ICC 确认总人天不会减少。不得继续列为尚未核查。邮件还称 proportion 不会 downgraded，但未定义其口径；不要推断为人员职级、资深人员占比或某项具体配置。此确认不能扩展为交付范围全部不变、合同已签署或项目已启动。 |
| P0；未来 4–6 周重点 | Planning Tool：12 月上线准备 | 配合 Vivian 梳理 Demo 决议与未决项，准备 FP&A 业务侧 UAT 场景、测试数据及验收标准；协同 Vivian、Dennis（Novus）。12 月是准备目标，不等于已上线。 |
| P1；本周内 | DSC / o9：UAT 场景了解 | 向 Sun Fangyu 索取 UAT 场景清单，梳理财务相关内容并完整同步 Elsie 评审。索取清单不等于 UAT 已开始或完成。 |
| P1；下阶段研讨 | AI SF × PT：跨系统过渡 | 提醒 Vivian 安排与 Andy、Dennis 的讨论，评估提前开发 Planning Tool Phase 2 数据集成模块的可行性。提前开发仍为待评估方案，不是已批准排期。 |
| P2；视半年结进展 | FP&A：现行流程调研 | 待 FP&A 完成 Q2 半年结，经 Anita 许可，再适时与业务同事了解现行 Rolling Forecast 流程。保留半年结及许可前提，不提升为立即执行。 |

第 1 项邮件虽沿用 P0 / Immediate 标签，新增 Already Done 完成说明优先于旧标签。第 3 项邮件将英文精简为“share it with Elsie for review”，不需要把旧版较长的 oversight / keeping all parties informed 结尾重新加入。

此表“协同对象”不等于对方是唯一负责人。英文列标题使用 Key Contacts / Work With 等，不自动改为 Owner。

### 本次明确修订及后续写作约束

1. 严格以用户最后上传或确认的附件为内容基准。要求“严格按截图转 Excel”时保留栏目、五项内容与重点；未经授权不自行扩写、重排业务优先级或加入旧纪要的其他议题。
2. 用户已明确删除“细化 5 步双向调整方案”。后续修订、翻译、周报摘要均不得从旧稿自动恢复，也不得换一种表达重新加入。该删除是输出边界，不表示底层集成问题已解决或项目决策被取消。
3. 不自动把此前 75 项蓝图清单等旧纪要内容加回此五项行动表。其他独立任务如明确要求讨论蓝图清单，可按其最新有效来源处理。
4. 优先突出 Vivian 的 comments 与 Sampson 的下一步，语言简洁、直接、有层次、逻辑严谨。区分老板原话、Sampson 的会后跟进、其他 LLM 归纳和助手建议；不能把其他 LLM 的推断写成 Vivian 的指示。
5. 中英转换保持行动、条件、优先级、时间和事实强度一致，允许优化自然表达，不添加承诺。用户已明确要求英文时，直接完成，不再重复中文确认。
6. 布局沿用本次深红主标题及表头、浅灰交替行、灰色优先级列；调整列宽、行高、换行及留白，长句完整显示，层次清楚，交付可编辑 Excel。
7. 费用核查重点是开发工时及交付是否相对原 RFP 缩减，不是验证“4.9M − 1.28M = 3.3M”。这三个数不满足该等式，不能用错误算式串联，也不擅自解释差额。
8. 原中文表中正文“孙方雨”与联系人“孙方宇”存在字形差异；已交付英文按拼音统一为 Sun Fangyu，不据此杜撰正式英文名。本次 Sampson 邮件已使用 Sun Fangyu 与 Li Xinhong，可据此保持英文一致；不由英文拼音反推或静默修正原中文姓名。


### 邮件线程的边界与历史计划

- 第 1 项费用背景继续按原文保存：原 4.9M RFP、3.3M development fee、单列 1.28M license fee。邮件新增的是 ICC 对总人天的确认，没有解释上述金额差额。
- 顶层五项行动体现 Sampson 对会后优先事项的书面整理。可以作为后续工作安排基准，不能标成 Vivian 的逐字原话或已回复批准。
- 引用的 2026-10-12 15:08 邮件是会前议程：首月表现回顾及下月重点、Vivian 休假期间事项更新、Rolling FP&A 逻辑与流程学习；其中列有 10 月 13 日 bi-weekly meeting 与 10 月 20 日 AI tools data flow review。它们是当时议程或计划信息，不等于已召开或已有决议。
- 引用的 2026-10-09 14:21 邮件是首月回顾预告；2026-09-18 发送的原始邀请列本次会议为 2026-10-13 09:30–10:00（UTC+08:00）。邀请发送时间、会议计划时间、最新跟进邮件发送时间须分开。
- 本次更新范围为本工作记忆文件。没有据此声称已同步更改原 Excel、Word、Linear、GitHub 或 Obsidian；后续跨系统同步需以实际成功结果为准。


## 长期内容与协作偏好

- 每次更新都结合 AI Sales Forecast、Planning Tool、DSC / o9 的最新动态及其相互影响。逐项目核对后，再检查数据集成、I/O、颗粒度、测试阶段和排期是否存在依赖；不能只读取某一个项目或机械复制上周周报。
- 面向 Vivian、Ivy 等管理层，语言言简意赅、直击重点，采用 MECE 思路区分本周进展、风险与依赖、下周重点。项目事实各归其项目，跨项目关系保持一致，不堆积背景或未经确认的细节。
- 默认沿用四列：项目与状态、1. 本周进展、2. 风险与依赖、3. 下周重点；目前包含三个项目，后续按实际项目范围调整。项目栏包含名称、范围、状态和责任背景。内容按重要性取舍，优先清楚的一页总览。
- 默认先交中文图片供用户审阅；用户确认无误后再生成英文版本。收到英文授权后直接完成，不重复索取同一确认。
- 用户逐条补充修改时，累计应用全部已接受意见，区分删除、替换和保留。最新明确更正优先于旧附件及先前摘要；没有新证据时不能自行升级项目状态。
- 英文版需独立交叉复核事实、语法和自然表达，核对日期、阶段、姓名、术语及限定词。检查实际生成图片中的文字，不能只检查源稿。
- 输出实际可下载的 PNG，并在最终答复提供文件链接和完整图片预览。已经承诺更新的 Word / Excel 也需与本轮事实一致；未请求的格式不机械增产。

## 版式与可见交付标准

沿用本次批准的周大福风格：红色主标题、红色状态及风险重点、黑色项目名和小标题、灰色正文、白底与低饱和浅色表格背景。项目列可用暖灰，风险列可用极浅粉，网格线细且完整。

| 布局对象 | 认可的处理方式 |
| --- | --- |
| 行与列 | 表格边界贯通；同列文字左边界一致；项目行跨四列严格对应；各单元格内边距一致。 |
| 项目栏 | 名称、范围、状态、责任背景组成紧凑整体；不用大间隔或装饰填空。 |
| 单元格内部 | 将整个内容块上下居中，让短内容的上下留白均衡；双组内容自然堆叠，组间距一致。 |
| 内容长短不同 | 按文字长度调整列宽、行高及自然换行；较长的进展栏获得足够空间，避免只缩字号。 |
| 内部标题对齐 | 不强制不同单元格第二组标题位于同一纵坐标；这种做法会拉散短内容、挤压长内容。 |
| 标题与正文 | 层级清晰、字号易读；检查长标题右侧安全边距、孤字或孤词、重叠及裁切。 |
| 画布比例 | 用户已撤销 16:9 要求。按内容自然决定比例，不将 16:9 固化为后续约束。 |

最终交付前必须打开真实文件查看，确认它存在、内容完整、无裁切，并能通过最终答复的链接与图片预览访问。附件路径失效时，使用可见附件或可访问的最新版本继续；不能声称已经读取不存在的文件，也不能反复只回复“已调整”而未交付图片。

## 历史周报基线｜时间和有效版本（2026-10-07 确认）

- 报告进展期：2026年9月28日至9月30日，按国庆假期前的实际工作时段呈现。
- 本期下周重点：2026年10月8日至10月10日。
- 最终项目状态确认及英文授权：2026年10月7日。9月29日的进展事件日期不因10月7日确认而改变。
- 有效内容基线：DSC 阶段修正后的中文稿，以及据此完成交叉复核的英文图片。早期“DSC 已进入 UAT / UAT 进行中”已被明确撤销。
- 旧附件文件名中的 2026-09-21 不是本期报告日期。下次根据实际报告周期、假期和最新进展确定日期，不沿用旧文件名或机械滚动本期重点。

## 历史周报基线｜项目状态快照（2026-10-07 确认）

以下是用户于2026年10月7日确认的周报事实，适用本次报告。下次必须读取更新证据后重新判断；周报确认不等于合同签署、正式 RACI 落文、系统上线或业务验收。

| 项目 | 已确认状态及实质进展 | 风险与未完成事项 |
| --- | --- | --- |
| AI Sales Forecast | 待审批与签署，尚未 Kick-off。9月29日明确 Finance 与 ICC 共同负责：ICC 负责技术与数据交付，Finance 负责业务交付，共同确认里程碑。SOW 的范围、品类、频率及准确率标准基本对齐；核心细节在 Blueprint 进一步细化。 | 部分 SOW 细节需修正，并与 ICC 再确认。“基本对齐”不能写成完全定稿、已批准或已签署；Blueprint 细化不能写成已完成。 |
| Planning Tool | Phase 1 模板与报表处于评审和修改跟进中。9月29日明确 Professional Fee、A&P、T&E 的字段名称、公共列顺序和专属字段标识要求；相关模板补充 Project Code、CXO 标识的要求已记录。 | 系统修改及业务签收仍待完成；需先完成相关模块确认，再最终评审报表。记录要求不等于字段已上线。本轮没有新证据更新 Phase 2 阶段。 |
| DSC / o9 | SIT 进行中，准备 UAT；供应链 / ICC 主导。实质进展是与 Elsie 对齐项目预期：跨系统数据对齐、尽早识别集成风险、UAT 质量保障。 | 核心风险是 DSC 与尚未 Kick-off 的 AI SF 存在阶段差异和数据集成依赖，可能影响跨系统联调排期及端到端验证。该风险不等于已经延期、被阻塞或必须等待 AI SF 才能完成全部 SIT。 |

UAT 质量保障是与 Elsie 对齐的关注方向，不能据此推断 UAT 已开始、通过或完成。供应链 / ICC 主导 DSC，不将 Sampson 或 Finance 扩写成三项目整体 PM 或技术集成实施主责。

## 历史周报基线｜10月8日至10月10日计划

这些内容是当时的未来计划，不能当作已经发生的进展，也不能在下次周报自动滚动保留。

| 项目 | 已确认重点 |
| --- | --- |
| AI Sales Forecast | 10月8日内部月会：汇报 SOW 审批、签署状态和关键待决事项。10月8日至10月10日：跟进 Ivy 反馈及签署。 |
| Planning Tool | 跟进 P&L Dashboard 和 Comparison 进展。 |
| DSC / o9 | 三方对接准备：梳理三个系统的 I/O 和数据颗粒度；与王帅确认数据相关事项，跟进 DSC 当前进度。 |

三方对接是准备工作，本轮没有确认新的会议日期、三方人员名单或接口已交付。旧的10月中下旬会议窗口不能未经重新核实变成本期承诺。

## 历史周报基线｜删除和替换记录

| 项目 | 用户明确修改 | 下次使用边界 |
| --- | --- | --- |
| AI Sales Forecast | 删除“审批与条款仍需闭环”；将“FP&A 书面需求待确认”改为“SOW 细节需修正，并与 ICC 再确认”。 | 本期风险按替换后文案呈现；审批与签署状态及跟进工作仍保留。 |
| AI Sales Forecast | 删除下周重点“补齐 FP&A 书面要求、确认启动前置条件”。 | 不因沿用旧模板自动加回；不把这次删除解释为相关业务要求已解决。 |
| Planning Tool | 删除“汇率与汇总口径待核实”风险块；删除“安排节后报表评审”下周重点。 | 本期重点为 P&L Dashboard 和 Comparison；“模块签收影响报表定稿”风险仍保留。 |
| DSC / o9 | 将旧进展、风险与重点分别替换为 Elsie 预期对齐、阶段差异及集成依赖、三方准备和王帅数据进度跟进；将 UAT 进行中纠正为 SIT 进行中、准备 UAT。 | 以最后确认稿为准，旧阶段表述作废。 |

删除是本期报告的编辑决定，不等于问题关闭或永久禁止出现。未来若有新的重要证据，先重新评估是否值得进入当期周报，在中文审阅环节处理，不机械复活旧段落，也不删除底层历史风险台账。

## 英文术语与逻辑约束

| 中文含义 | 本次正确英文或约束 |
| --- | --- |
| SIT 进行中，准备 UAT | SIT underway; preparing for UAT |
| AI SF 尚未启动 | AI SF has not kicked off |
| 可能影响联调排期及端到端验证 | may affect cross-system testing schedules and end-to-end validation；保留 may，不写成已阻塞或必然延期。 |
| 范围等基本对齐 | largely aligned；不改为 fully approved / signed。 |
| Blueprint 中进一步细化 | key details are to be refined in Blueprint；谓语完整，不能写成细化已完成。 |
| Project Code 与 CXO 标识要求 | a Project Code field and a CXO flag；不要将 Project Code 也误写成 flag。 |
| 系统修改及业务签收待完成 | system changes and business sign-off remain pending |
| 跟进 Ivy 反馈及签署 | Follow up on Ivy's feedback and the SOW signing process；不假定 Ivy 为唯一签署人。 |
| 王帅 | Wang Shuai；未假定另有正式英文名。 |
| 固定术语 | Elsie、Ivy、ICC、Finance、DSC / o9、Professional Fee、A&P、T&E、Project Code、CXO、P&L Dashboard、Comparison 保持准确。 |

审批 approval、合同签署 signing、业务或模块签收 sign-off、测试阶段 SIT / UAT 必须分清。采用一致的自然英文；本次使用英式拼写 standardise、standardisation、finalisation。

## 深度复盘与下次改进

| 本次出现的问题 | 原因及下次处理 |
| --- | --- |
| DSC 阶段从早期 UAT 表述更正为 SIT | 早期稿使用了之后被用户更正的 UAT 表述。下次保留更正链，将最新阶段确认同步到状态、风险及全部交付版本；分清“当前阶段 / 下一阶段准备 / 已完成结果”。 |
| 用户多次反馈不齐、局部空或挤 | 只追求边界或内部标题坐标一致，未兼顾实际文字长度。下次按完整内容块排版，以列宽、行高、换行、内边距和组间距共同调节。 |
| 用户多次看不到图片 | 完成声明或工具返回不足以证明可见交付。下次必须交付实际文件链接和完整预览，先打开最终文件验证。 |
| 多轮意见容易丢失或旧内容回流 | 没有把累计修改和版本冻结明确分开。下次维护本轮变更清单，中文确认后冻结内容，再翻译英文。 |
| 风险、要求和完成状态可能被语言提升 | 翻译时丢失“基本”“待完成”“可能”等限定。下次逐项核对事实强度，不将管理层表达精简成错误结论。 |

下次标准流程：读取本工作记忆和共享主档 → 汇总各项目最新证据与跨项影响 → 确认报告日期并维护累计修改清单 → 生成中文图片并检查真实文件 → 用户确认内容后生成英文 → 独立复核实际图片及所有承诺交付的版本 → 提供下载与预览 → 回写新事实和本轮新偏好。

## 共享入口与最终交付索引

- 当前共享记忆主档：[Linear 跨项目共享记忆](https://linear.app/sampson-project-management/document/跨项目共享记忆-4d900f696404)。下次读取现行内容，继续沿用原有主档及项目归属。
- GitHub 镜像：[sampsonsun22-creator/sampson-work](https://github.com/sampsonsun22-creator/sampson-work)，既有中枢为 `9 System/Claude 共享记忆.md`。云端提交与 Windows / Obsidian 本机接收分别验证。
- 中文最终图片：`财务系统组合周报_中文版_SIT修正.png`，持久化文件标识 `libfile_f6ad36ab8c208191b462c7ffbb30fceb`。
- 英文最终图片：`Finance_Systems_Weekly_Report_EN.png`，持久化文件标识 `libfile_9a8c143b83b081919cd76f33c166ab8d`。
- 中文 Word：`Weekly_Report_Finance_Systems_CN_20260928-0930_Focus_1008-1010.docx`，持久化文件标识 `libfile_593be82c960c8191bbf2553b8d4c3a3d`。

本页是周报工作记忆摘录。业务事实以共享主档现行记录和新的有效证据为准；时间标签及用户明确的修改边界必须保留。
