# MON-03　检测与分级

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/monitoring.yaml)

## 统计异常与经营等级能否相互代替？

选择同口径、同日历且成熟的历史点。按批准方法计算偏离或变点，保留基线范围、尺度、阈值和命中方向。将需正式分级的事实交政策求值。

历史不足、尺度为零或序列有未解缺口时，返回方法不适用的原因。只有正式政策明确依赖统计结果时才将其纳入该项判定。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者与内部入口 | 调查工具或正式任务调用 `AssessWindow` |
| 输入 → 输出 | 合格两期事实、获准历史、检测配置与政策 → `DetectionResult`（`detection_ref`）、`evaluation_ref` |
| 配置来源及职责 | 检测算法给出统计证据，方法版本归分析服务的[方法目录](../../analytics/capabilities/method-registry.md#detection)，本模块只保存引用、参数绑定和运行记录。业务等级始终来自[规则服务](../../rule/capabilities/evaluation.md#flow)，缺历史不得捏造离群分数 |
| 核对记录 | [`monitor_observation`](../data-model.md#table-monitor-observation) · [`monitor_dependency`](../data-model.md#table-monitor-dependency) · [`monitor_detector`](../data-model.md#table-monitor-detector) · [`monitor_detection_run`](../data-model.md#table-monitor-detection-run) |
| 协作模块 | [RUL-04 条款求值与裁决](../../rule/capabilities/evaluation.md) · [ANA-01 方法登记与计划](../../analytics/capabilities/method-registry.md) · [ANA-03 描述与路径计算](../../analytics/capabilities/descriptive.md) |
| 主责入口 | [`monitoring.detect_anomaly`](../contracts/README.md#detect_anomaly) · [`monitoring.detect_change_point`](../contracts/README.md#detect_change_point) |

<a id="detection"></a>

## 变化、离群与业务等级

### 三种判断不能互相代替

- **两期变化**由 [`analytics.trend`](../../analytics/contracts/README.md#trend) 计算。本例有两个完整周一，足够计算绝对差和相对差。
- **统计异常**由 [`monitoring.detect_anomaly`](../contracts/README.md#detect_anomaly) 评估。需要足够的可比历史和可解释的基线。只给两个日期，无法声称 8% 已经超出历史正常波动。
- **业务分级**由 [`rule.evaluate`](../../rule/contracts/README.md#evaluate) 根据正式政策和事实包裁决。`paid_drop@1` 直接使用两期差值，示例不要求统计异常同时成立。正式任务经规则服务的内部接口 `EvaluateBatch` 取得判定，它与公开工具是[同一用例的两个投影](../../rule/architecture.md#dependency)。监控单向调用规则，规则不回调监控。若后续政策要求统计证据，需发布新版本并把检测结果列为必需事实。此时监控先完成检测，再把 `detection_ref` 作为事实绑定中 `source_type=DETECTION` 的来源交给规则。

两期均有至少 5,000 名有效访客时，示例政策对未舍入的百分点差进行以下分级。任一分母为零或事实未知会阻止业务结论，正分母不足 5,000 时返回 `INSUFFICIENT_BASE`，两者都不能当作恢复。

| 政策判断 | 业务等级 | 本监控的处理 |
| --- | --- | --- |
| 差值 ≤ −2 | `CRITICAL` | 新开严重事故或升级已有事故 |
| −2 < 差值 ≤ −1 | `WARNING` | 新开预警或更新已有事故 |
| −1 < 差值 < −0.5 | `WATCH` | 继续观察，不新开，不计正常 |
| 差值 ≥ −0.5 | `NORMAL` | 有在途事故时累积正常窗口 |

政策条件为阅读方便列在此处，执行时只引用[规则版本和正式判定](../../rule/capabilities/scoring.md#policies)。试算、历史重放、政策冲突、版本空档或不可比的口径都不推进生产状态。

### 可比历史进入检测前的检查

固定每个历史点的口径、业务日和当时可见版本。检查分母规模、节假日、促销、渠道结构与缺口。若差异足以改变基线，改用批准的同类时段并单独回测。监测大量对象时还需校准整体误报和处理量，不能将稳健参考带称为置信区间。

本例八个历史周一是另一份完整样本，不能从支付日报的两个日期外推出它们。连续变化检测要求日历和数据版本可比。分区重建、指标改版或暂未成熟的后段均要单独解释。未复核的异常段不得立即写回训练窗成为新的正常水平。

<a id="ownership"></a>

## 方法归谁，监控保存什么

| 对象 | 主人 | 监控服务保存的内容 |
| --- | --- | --- |
| 统计方法版本，如 `median_mad@1`、`single_break_sse@1` | 分析服务的方法目录，类别 `analytics.method` | 只保存 `method_ref` |
| 检测配置 `detector_ref`，如 `comparable_weekdays@1` | 监控服务，类别 `monitoring.detector` | 方法版本、参数、最少样本、比较方式和用途角色 |
| 检测运行 `detection_ref` | 监控服务 | 每次调用一条运行记录，含方法版本、输入、状态、结果和证据 |

`monitoring.detect_anomaly` 通过 `detector_ref` 间接引用方法，并在输出返回实际使用的 `method_ref`。`monitoring.detect_change_point` 直接引用 `method_ref`。方法的算法、量纲和适用条件以分析服务的登记为准，下面的规格是监控对两个已登记方法的使用约定。订阅 `analytics.method.changed`，方法版本被撤销或替换时，依赖它的检测配置标记不可用，直到绑定新版本并回放通过。

## 检测方法的最小实现规格

- **P1 稳健偏离。** 输入需有等频、同口径、同对象的可比历史及当期值。`history_end_exclusive` 不得晚于 `current_date`，历史点严格早于前者。基线不能使用当期及后续数据。先算历史中位数，再算绝对偏差中位数 MAD。按批准方法用 `1.4826 × MAD` 作尺度，得分为 `(当期值 − 中位数) ÷ 尺度`。参考带为中位数上下三个尺度。本例采用绝对得分至少 3 的边界，等于或低于下界为 `LOW`，等于或高于上界为 `HIGH`，严格位于带内为 `WITHIN_BAND`。样本不足或尺度为零时不给伪分数。
- **复算样例。** `ds_paid_eight_mondays@1` 包含八个历史周一和独立的当期值。八个历史周一的支付率按百分数显示为 9.7、9.8、9.9、10、10、10.1、10.2、10.3。中心 10%，尺度 0.22239 个百分点。当期 8% 的得分约为 −8.99，参考带 9.33283% 至 10.66717%。只有基期和当期两个点时无法作此判断。
- **P2 变化点。** [`monitoring.detect_change_point`](../contracts/README.md#detect_change_point) 的首版支持扫描单个分割点，拟合前后两段均值。`method_ref` 绑定季节调整方式、连续性条件、并列优先级和稳定性核验。固定残差单位和惩罚，计算整段平方误差，按要求的最短长度扫描合法分割点。只有误差下降大于惩罚且稳定性检查通过时报告候选，并列时按已批准的先后规则选择。无可比分段与可计算但未检测到变化分开处理。
- **复算样例。** 16 个完整日的季节调整残差前 8 天为 0，后 8 天为 −1.5 个百分点。每段至少 7 天，整段均值 −0.75，平方误差合计 9。第 9 天起分段时两段误差为 0。若惩罚为 4 平方百分点，改善 9 大于 4，产生候选。本例假定口径、日历和两段连续性检查已通过。复核时还要检查促销等共同影响，不能据此认定根因。

<a id="boundary"></a>

### 惩罚项如何随计量单位变化

`single_break_sse@1` 将输入残差转换为百分点，`penalty` 和 `loss_reduction` 使用平方百分点。`unit=pp` 描述前后均值和差额。方法登记时固定损失的量纲，调用时核验数据列和方法，不按数值大小猜测单位。若另一种方法直接使用比率值，百分点除以 100，平方误差与惩罚均须除以 10,000。两者单位无法对齐时返回 `SERIES_INCOMPATIBLE`。

同一 16 日序列，按百分点的改善 9 对惩罚 4，换成比率后为 0.0009 对 0.0004，两次都应选 6 月 9 日。只换残差单位却沿用 4 会错误漏报。令惩罚恰为 9 平方百分点，改善并未严格超过门槛，应返回 `NO_CHANGE`。若 16 日中缺一天且方法要求连续，不得把相邻两段拼作完整 15 日序列。

## 验收方法

给定历史常数序列时偏离分数无定义。另给完整 4/100 到 8/100 的合格缺货事实，仍可按已发布的业务门槛独立判为预警。

**关联检查**　[MON-T02](../acceptance.md#check-mon-t02) · [MON-T07](../acceptance.md#check-mon-t07) · [MON-T09](../acceptance.md#check-mon-t09)
