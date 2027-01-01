# PROCESSING-04　聚合与透视

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/processing.yaml)

## 如何把没有观测和值为零分开？

按已批准的统计粒度和可加性先形成长表，独立校对日期与成员集合。透视前验证行键、列成员组合唯一，输出列按发布清单映射。

只有完整清单证明该集合确实为空且聚合规则允许时才能补零。新增未登记列、同格多值或分母证据缺失都需暂停，不能默认取第一条。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 聚合和透视工具传入 `GroupSpec` 或 `PivotSpec`、可加性与单位 |
| 返回对象 | `GroupedRelation` 或 `WideRelation`，附列映射、分子分母和核对量 |
| 可由配置改变的部分 | 分组、计算函数、允许列、宽度、空组含义、数值范围 |
| 核对记录 | [`processing_step`](../data-model.md#table-processing-step) · [`processing_control`](../data-model.md#table-processing-control) · [`processing_output`](../data-model.md#table-processing-output) |
| 协作模块 | [PROCESSING-03 关系匹配](join.md) · [ANA-02 绑定与检查](../../analytics/capabilities/sample-binding.md) |
| 主责入口 | [`processing.aggregate`](../contracts/README.md#aggregate) · [`processing.pivot`](../contracts/README.md#pivot) |

## 分组与列展开的校验

| 操作 | 编译前的条件 | 执行后的复核 |
| --- | --- | --- |
| 聚合 | 分组组合、每项度量允许的聚合方式、单位、分母、精度及空组策略 | 输出键唯一，核对输入覆盖与总量。对人数保留原始去重条件，对比例保留可复算分子分母 |
| 透视 | 行键、列键、值字段、允许的列集合、最大宽度、冲突处置、空单元含义 | 每个行列组合至多一个值。重名或意外新增列要先处理。核对展开前后非空计数及可加量 |

**聚合前声明粒度和可加性依据。** `processing.aggregate` 必填输入粒度 `input_grain`、目标分组 `group_by` 和 `additivity_basis`。`METRIC_DEFINITION` 表示可加性由指标定义给出，必带 `metric_ref`，服务端按语义登记的可加性核对每项度量。`DISJOINT_GROUPS` 表示分组互斥且度量是笔数、金额这类可加量。`RECOUNT_FROM_KEYS` 表示从输入粒度的原始键重新计数，去重人数只能用这一种。依据与度量不相容时返回 `NON_ADDITIVE_MEASURE`，分组键不在输入粒度可推导范围内时返回 `GRAIN_UNSUPPORTED`。

**合计不一定可以相加。** 交易笔数和金额在分组互斥、单位相同、没有重复关联时可累加。客户数和分渠道去重人数不能天然相加，日末库存一般不能跨日求和。缺少生成新粒度的原始依据时需补取。透视表缺一格可能是无业务、来源缺失或不适用，只有已证明的业务零可以填零。

<a id="boundary"></a>

**先区分缺值和空组。** `null_policy` 约束已经存在的明细。若同一支付有两笔成功退款，金额为 2,000 分与空值，`reject` 应阻断，`preserve_unknown` 应将该组退款合计标为未知并记录一条缺值。两种策略都不允许直接返回 2,000 分。`count_rows` 仍按存在的行数计 2。只有确实没有明细时才进入空组判定。

**空组以独立日历为准。** 顶层 `population_ref` 定义营业在售范围，聚合步骤的 `population_ref` 提供授权日期和应发布的店群组合。先按已核验的营业在售键聚合，再由这份日历左关联计数。这样一侧只有日历、没有明细时，日历占位行不会被 `count_rows` 算成 1。默认 `omit` 不补组，`preserve_unknown` 留空并标原因。两者都不能绕过覆盖检查。

`verified_zero` 还要求 `controls_refs` 给出绑定本次授权、批次、范围和全量清单闭合证据的控制量，变换说明里用 `proof_role` 指明所需证据的角色。本例用 `ctrl_store_sku_08`。例如全县门店临时停业，权威范围已闭合且确无营业在售对，县域仍输出 `stockout_pairs=0`、`eligible_pairs=0` 的控制行，比率未定义。只有契约认可空集合为零的计数或加总可用此模式，最大值和最小值不可补零。证明缺失时暂停，存在应有键却少一条库存记录时阻断，均不能靠补零通过。

### 透视后怎样证明列的归属正确

先按目标引擎的列名规则检查 `members` 中成员码与别名分别唯一，别名不能覆盖行键，实际派生列数不超过 `max_columns`。用获准的成员清单生成 `column_map_ref`，不得从输出列顺序反推。重复格返回 `DUPLICATE_CELL`，不在透视时擅自求和。

按这份清单将宽表还原为“行键、成员、是否存在、空值原因、原值”，与长表按键比对。若 `missing=preserve_unknown`，存在性与缺失原因另存控制记录，避免还原时把空格误认为原始空值。差异定位到具体业务日与成员并阻断交付。

## 验收方法

两天城市缺货数为 2、5，县域为 2、3。关闭全县门店并提供范围证明后，保留县域 0/0 控制行。少一条在售状态时应拒绝该结果。

交换 6 月 8 日 `urban_stockouts` 和 `county_stockouts` 的值，总数仍是 8，非空格数仍是 2。应报告城市组期望 5 实得 3、县域期望 3 实得 5，6 月 1 日无差异。

**关联检查**　[P04a](../acceptance.md#check-p04a) · [P06](../acceptance.md#check-p06)
