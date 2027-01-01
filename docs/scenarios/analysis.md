# 专家任务与交付案例

[文档首页](../README.md)　　[跨服务联调](README.md) · [业务验收](../roadmap/acceptance.md) · [工具追踪](../roadmap/traceability.md) · [支付任务分支](../engineering/skills.md#daily) · [发出后的查账](../engineering/workflow.md#delivery)

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

<a id="example"></a>

## 案例一　支付转化率从 10% 降至 8%

业务人员问“昨天支付转化率为什么比上周同一天低，要不要通知渠道负责人？”以下使用虚构数据，展示 P0 的指标分析如何扩展为 P1 的异常调查。

**Skill 分工**　[`metric-query`](../skills/README.md#S01) 处理“用哪个转化口径、查哪两天”，[`metric-analysis`](../skills/README.md#S03) 处理“变化多大、是否可比”。追问原因时再启动 [`attribution-analysis`](../skills/README.md#S07)，需要核实改版等外部事件时复用 [`knowledge-lookup`](../skills/README.md#S12)。询问是否值得通知只需要建议，不开放发送权限。

**口径与范围**　`paid_conversion@3` 以当日去重的有效访客为分母，其中当日完成有效支付的人数为分子。按访客当日首次有效访问归属渠道，同一访客同一天只进入一个渠道。归属未知时单列，缺失整个渠道的分区则阻断发布。按上海时区比较 2026-06-01 与 2026-06-08 两个完整自然日，实际运行时记录两个时间窗和数据水位。

| 渠道 | 基期支付 / 访客 | 基期转化率 | 当期支付 / 访客 | 当期转化率 | 对整体变化的贡献 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 600 / 6,000 | 10% | 360 / 6,000 | 6% | −2.4 个百分点 |
| B | 400 / 4,000 | 10% | 440 / 4,000 | 11% | +0.4 个百分点 |
| 合计 | 1,000 / 10,000 | 10% | 800 / 10,000 | 8% | −2.0 个百分点 |

渠道贡献采用“当期该渠道支付人数 ÷ 当期全部访客数”减去“基期该渠道支付人数 ÷ 基期全部访客数”，再乘以 100 得到百分点。该方法要求分组互斥且覆盖全量。若渠道占比变化，贡献同时包含规模结构与渠道内转化率的变化，需要分别解释时再做结构分解。

| 步骤 | 工具与判断 | 产物或退出条件 |
| --- | --- | --- |
| 1. 定义问题 | [`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition) 确认指标和去重方式，[`semantic.generate_query`](../services/semantic/contracts/README.md#generate_query) 生成计划 | 两期口径无法对齐时先确认回算方式 |
| 2. 取数 | [`data.query`](../services/data/contracts/README.md#query) 按既有计划返回 `ds_paid_by_channel_42`，每天每渠道一行 | 保留支付人数、访客数与快照引用，无需另行加工 |
| 3. 确认可用 | [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness) 核对时效和分区覆盖，[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset) 核对粒度与键 | 若 B 渠道未到齐，标为 `BLOCK`，转入数据问题调查 |
| 4. 描述变化 | [`analytics.trend`](../services/analytics/contracts/README.md#trend) 依口径分别汇总每日分子、分母再比较，[`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation) 复核 | −2 个百分点，相对变化 −20%。P0 可在这里生成趋势报告 |
| 5. 定位变化 | [`analytics.attribution`](../services/analytics/contracts/README.md#attribution) 拆分贡献，核对合计与整体差异 | A 贡献 −2.4 个百分点，B 抵消 0.4 个百分点，残差为零 |
| 6. 调查背景 | [`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history) 检索同期产品变更，[`knowledge.retrieve_document`](../services/knowledge/contracts/README.md#retrieve_document) 返回原文 | 即使找到支付页改版记录，也只列作待验证假设 |
| 7. 输出证据 | [`visualization.render_report`](../services/visualization/contracts/README.md#render_report) 生成草稿，[`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) 逐项核对 | 关联口径版本、快照、计算和文档。缺少引用的判断降级或删除 |
| 8. 选择行动 | 用户在询问是否值得通知，先提供建议。取得发送指令后用 `platform.submit_task` 提交具名交付流程。企业审批系统批准后，由流程内的受信步骤调用 [`action.send_message`](../services/action/contracts/README.md#send_message)，宿主不能直调 | 记录发送回执。结果未知时操作状态为 `UNKNOWN`，用 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) 核实 |

**可交付的结论示例**

> 6 月 8 日支付转化率为 8%，比 6 月 1 日下降 2 个百分点。渠道 A 贡献了 −2.4 个百分点，渠道 B 抵消了其中 0.4 个百分点。建议通知 A 渠道负责人排查支付步骤流失和版本覆盖。现有证据还无法确定支付页变更是否导致下降。

**如果只有明细，流程如何变化？** P1 可以用 [`processing.transform`](../services/processing/contracts/README.md#transform) 按口径选出访客当日的首次有效渠道，将当日支付记录归并为每个访客是否支付，再用 [`processing.join`](../services/processing/contracts/README.md#join) 保留所有有效访客，最后用 [`processing.aggregate`](../services/processing/contracts/README.md#aggregate) 汇总到日期和渠道。新数据集通过校验后复用相同的分析步骤。当期两渠道直接平均得到 8.5%，正确整体值为 800 ÷ 10,000 = 8%。若只有渠道百分比且无法恢复分母，须补取人数。

## 案例二　从预算建议到效果复盘

**Skill 分工**　“预算少两成会怎样”由 [`scenario-analysis`](../skills/README.md#S21) 选择基线与情景，使用同一个 [`decision.simulate`](../services/decision/contracts/README.md#simulate) 试算一个或多个方案。“在预算上限内如何分配”另交 [`strategy-optimization`](../skills/README.md#S22) 求解。提交最优方案与启动执行是两项独立操作。

1. **声明目标和限制**　业务方给出下月新增用户目标、总预算上限、渠道承诺下限及风险偏好。通过 [`rule.get`](../services/rule/contracts/README.md#get) 选定生效的政策版本，[`rule.evaluate`](../services/rule/contracts/README.md#evaluate) 返回适用的渠道约束，[`analytics.forecast`](../services/analytics/contracts/README.md#forecast) 返回需求区间和回测误差。渠道投入对 8 月去重首次支付新客增量的影响需要另有经过核验的依据，保留与预测分开的 `analysis_ref`。缺少投入响应，只能在已声明假设下试算，不能承诺增量。
2. **比较方案**　[`decision.simulate`](../services/decision/contracts/README.md#simulate) 评估乐观、基准和保守情景，[`decision.optimize`](../services/decision/contracts/README.md#optimize) 求可行解，[`decision.compare_strategies`](../services/decision/contracts/README.md#compare_strategies) 显示收益、风险与假设。若无解，返回冲突约束，停止自动推进。按[决策服务示例](../services/decision/architecture.md#case)，上限从 10 万元降到 8 万元，在承压情景的预计首次支付新客增量下限为 900 人时可推荐搜索 5 万元、信息流 3 万元。提高下限至 950 人后重新评估，原组合不再可行，4 万元加 4 万元仍可行。
3. **确认执行**　展示建议与原方案差异。执行只能经 `platform.submit_task` 提交的具名流程。业务负责人用 `platform.resolve_task` 在建议的可选范围内选择，决策服务登记 `choice_ref`，企业审批系统独立批准。执行前按生效规则及最新预算重新验证，受信步骤调用 [`action.trigger_workflow`](../services/action/contracts/README.md#trigger_workflow)，绑定 `choice_ref`、`intent_ref` 与 `approval_ref`。建议的 `decision_ref` 不能直接进入执行。远端受理只说明已接单。逐项查证渠道配置生效、实际消耗和时间，部分成功按实际范围复盘。未知部分先对账。
4. **追踪效果**　达到约定观察期后，按相同口径取数并整理实际投入与产出。只有一个业务期时，用 [`analytics.trend`](../services/analytics/contracts/README.md#trend-single) v2 的单期汇总，`comparison` 为 `NONE`，范围取 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) 返回的已确认生效范围，不构造第二期。本例实际消耗 7.8 万元，按渠道归属的首次支付新客为 1,210 人。模型预计增量 1,250 人依赖反事实，不能用两个数相减计算预测误差。缺可靠对照时只描述实绩和可比的差异。[`memory.track_outcome`](../services/memory/contracts/README.md#track_outcome) 将策略、执行回执和分析结果关联保存。
5. **沉淀经验**　[`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) 记录修正和失败原因，[`memory.save_verified_case`](../services/memory/contracts/README.md#save_verified_case) 形成候选。经业务复核、脱敏和可见性审批后，由 [`knowledge.publish_case`](../services/knowledge/contracts/README.md#publish_case) 发布。这两个工具都是托管模式，各由一条具名流程的受信步骤调用。获得独立评测许可后再做样本去重和分组，防止已发布答案进入盲测。

<a id="refund-case"></a>

## 案例三　多笔退款让订单报表多算了 120 元

电商运营发现同一批订单的日报净额为 290 元，财务对账单只有 170 元。以下用两笔订单复现一对多关联造成的差异。案例三、四均采用业务流程示例和模拟数据。

**Skill 分工**　[`metric-reconciliation`](../skills/README.md#S13) 判断先核对时间口径还是追查关联膨胀。需要重新构造订单表时，交给 [`dataset-preparation`](../skills/README.md#S02) 决定转换顺序。本例每张订单恰好有一笔成功支付。退款先按原支付键核算，归并到订单后才与订单实付汇总核对。聚合与关联两个工具仍分别校验输入和输出，团队无需为这两个操作再维护两份 Skill。

双方先通过 [`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition) 确认核对范围。每笔成功支付在 `[paid_at, paid_at + 7天)` 匹配成功退款，再按原支付日归属。只有各自窗口已满且退款数据完整的支付才能纳入。分次付款跨天时应先确定交付粒度为订单还是订单 × 支付日，未成熟部分单列。两边锁定同一批支付和相同数据截止时间。若财务按退款发生日记账，应先解释归属期差异。

| 订单 | 实付金额 | 窗口内成功退款 | 正确净额 |
| --- | ---: | --- | ---: |
| O1 | 120 元 | R1 退 20 元，R2 退 10 元 | 90 元 |
| O2 | 80 元 | 无 | 80 元 |
| 合计 | 200 元 | 30 元 | 170 元 |

**差异如何产生**　订单表左关联退款流水后，O1 出现了两次，O2 出现一次。直接求和得到实付 120 + 120 + 80 = 320 元，扣除 30 元退款后为 290 元。重复的 120 元恰好等于报表差额。按金额去重也会误删金额相同的不同订单。

| 处理步骤 | 责任和工具 | 验收依据 |
| --- | --- | --- |
| 取数 | 数据服务用 [`data.query`](../services/data/contracts/README.md#query) 取得订单、支付和退款快照，保留订单号、支付键、退款流水号、状态、时间和金额 | 订单表每单一行，退款表每笔退款一行。来源独立汇总为实付 200 元、退款 30 元 |
| 判断能否加工 | 质量服务用 [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)、[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset) 检查分区、主键和观察窗口 | 若退款分区未到齐，阻断净额计算。只有覆盖完整时才能将无匹配退款解释为零 |
| 生成订单净额表 | 按原支付键匹配窗口内退款后，用 [`processing.aggregate`](../services/processing/contracts/README.md#aggregate) 汇总到支付，再用 [`processing.join`](../services/processing/contracts/README.md#join) 以支付为主表左关联，[`processing.transform`](../services/processing/contracts/README.md#transform) 算净额，最后汇总到订单 | 每个支付键最多匹配一条退款汇总，订单级输出 2 行、2 个唯一订单号。无退款的 O2 必须保留 |
| 定位与复核 | 用 [`data.get_lineage`](../services/data/contracts/README.md#get_lineage) 追溯日报变换，对比关联前后的行数与实付金额，再用 [`quality.reconcile_metrics`](../services/quality/contracts/README.md#reconcile_metrics) 核对逐单净额和总计 | 修正变换后，源实付仍为 200 元，净额为 170 元，与财务差额为零。记录受影响的下游报告 |

本例的 170 元是两笔订单的七日净额。[数据服务的 695 元样例](../services/data/architecture.md#walkthrough)是另一批客户的截止日累计净额。两者分别验收，不能跨口径直接对账。

**对账到这里即可结束。** 运营继续追问“净额为什么比上期低”时，才需要分析服务。假设可比上期实付也是 200 元，退款为 10 元，净额为 190 元。[`analytics.attribution`](../services/analytics/contracts/README.md#attribution) 按“净额变化 = 实付变化 − 退款变化”拆解，得到实付贡献 0 元、退款贡献 −20 元。报表多算的 120 元来自加工错误，两期真实净额相差 20 元来自退款金额变化。判断退款增加是否由产品问题引起还需要其他证据。

<a id="experiment-case"></a>

## 案例四　新版引导组第 7 日留存高出 2 个百分点，能否推广

产品团队在注册完成后以用户为单位等比例随机分配旧版 A 和新版 B，评估新手引导。实验预先指定第 7 日留存为主指标。按业务时区，用户在注册日后的第 7 个自然日至少有一次有效回访即记为留存。两组采用相同的入组时间窗，分母分别是各组观察期完整的入组人数，未打开引导页的用户也保留在原分组。

**为什么保留单工具 Skill**　已有合格的用户样本时，[`experiment-evaluation`](../skills/README.md#S11) 的核心计算可以只调用一次 [`analytics.hypothesis_test`](../services/analytics/contracts/README.md#hypothesis_test)。如果旧版数据只来自上月、新版数据只来自本月，且团队没有随机分组证据，Skill 应识别时间因素对比较的影响，停止随机实验推断，只报告两个月的观察差异并列明缺少的设计证据。此时跳过检验才是正确行为。

| 分组 | 已满观察期的入组人数 | 第 7 日有效回访事件数 | 回访人数 | 留存率 |
| --- | ---: | ---: | ---: | ---: |
| A 旧版 | 1,000 | 260 | 200 | 20% |
| B 新版 | 1,000 | 310 | 220 | 22% |

1. **数据服务保留完整分母**　[`data.query`](../services/data/contracts/README.md#query) 分别读取随机分组清单与回访事件，记录时区、入组日期和数据水位。仅查回访日志会遗漏没有回访的人。
2. **加工服务构造用户级样本**　[`processing.transform`](../services/processing/contracts/README.md#transform) 按已定义窗口选取有效事件，[`processing.aggregate`](../services/processing/contracts/README.md#aggregate) 将多次回访归为一个用户标记，再用 [`processing.join`](../services/processing/contracts/README.md#join) 从入组名单左关联。每个用户一行，保留原组别和 0 或 1 的回访标记。按分配时已知的入组日确定观察资格，观察期未满的整批单列等待，数据延迟时不填零。入组分母和成熟入组分母分别对账，保留原随机分组，禁止按是否接受干预或是否回访筛选。
3. **质量和分析分别把关**　质量服务核查分区、用户唯一性、跨组重复和每组人数。分析服务核查随机分配方式、实际样本比例与预设比例、检验时点和统计单位。若同一用户跨组，先查清分流问题，不能靠随意删除一条记录恢复实验可信度。
4. **分析服务判断证据强度**　[`analytics.hypothesis_test`](../services/analytics/contracts/README.md#hypothesis_test) 按独立用户比较两组比例。B 减 A 的点估计为 +2 个百分点。采用大样本正态近似，差值的 95% 置信区间约为 −1.57 至 +5.57 个百分点，覆盖零。在本次预设的双侧 5% 显著性水平下，证据不足以确认提升，也无法据此断言效果为零。
5. **交给业务方决定下一步**　展示服务同时呈现样本量、点估计和区间。若推广政策要求区间下限大于零，则本次未满足该条件。规则服务记录判定，决策服务可评估后续实验的成本与收益，发布动作另行审批。

复算时使用 `SE = sqrt(0.20 × 0.80 / 1000 + 0.22 × 0.78 / 1000)`，区间为 `0.02 ± 1.96 × SE`。若随机化单位实际是门店，同一门店内的用户可能相关，需保留门店标识，按实验设计重新选择估计方法。

<a id="delivery-case"></a>

## 案例五　从“导一份日报”到“把日报发到经营群”

运营团队围绕同一份渠道日报提出不同请求。用交付物与外部影响选择入口，可以避免每换一种格式就重新取数、分析和发送。

| 用户请求 | 使用的 Skill 与工具 | 何时算完成 |
| --- | --- | --- |
| “把昨天已核准的日报导成 Excel。” | 核对产物、版本与下载权限，直接调用 [`visualization.export`](../services/visualization/contracts/README.md#export)，参数为 `format=xlsx` | 交付受控文件。改导 PPT 只改格式和模板，无需重新分析或外发 |
| “今天的日报请重点解释转化率下降。” | [`metric-analysis`](../skills/README.md#S03) 复用已校验的指标结果，需要拆解时加 [`attribution-analysis`](../skills/README.md#S07)。[`report-generation`](../skills/README.md#S04) 选图与组织证据，调用 [`visualization.render_report`](../services/visualization/contracts/README.md#render_report) | 返回可审核草稿。若关键渠道尚未到齐，只给出缺数说明 |
| “复核报告中‘改版导致下滑’这句话。” | [`report-review`](../skills/README.md#S05) 复用同版本的数值校验，调用 [`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) 检查引文，再评估因果依据 | 给出待修改原句、证据缺口和建议措辞。同期改版记录只能支持待验证假设 |
| “把已批准的版本发到经营群。” | [`report-delivery`](../skills/README.md#S16) 核对受众和内容版本，提交具名交付流程。获准后由流程内的受信步骤调用 [`action.send_message`](../services/action/contracts/README.md#send_message)。若结果未知，用原幂等键调用 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) | 取得回执或标记待对账。未确认时停止重发 |
| “刚才那份发成功了吗？” | 已有操作标识且只需查状态时，直接调用 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) | 返回可披露的状态，查询者无需发送权限 |

**同一工具的两种用法**　查回执既可作为交付流程的一步，也可独立满足一次只读请求。若所有发送都采用相同的固定订阅、固定受众和确定的重试策略，可以交给调度与交付服务。只有需要判断受众、版本差异和异常升级路径时才加载 [`report-delivery`](../skills/README.md#S16)。
