# PROCESSING-03　关系匹配

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/processing.yaml)

## 如何在关联前识别金额放大？

先按完整连接键统计两侧频次，检查允许的基数和保留侧。需要支付粒度时先按原支付汇集有效退款，保留本来没有退款的支付。

执行后对照每键命中数、保留侧键集和不可重复累加的金额。出现缺键与重复并存时分别报告两张清单，禁止仅用结果行数判断成功。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 关联工具传入两个 `Relation`、等值键、时点角色、保留侧和 `CardinalityContract` |
| 返回对象 | `JoinPlan` 及实际匹配分布、异常键引用、未匹配标志 |
| 可由配置改变的部分 | 主表、复合键、基数、已登记有效期约束、列别名与预期缺口 |
| 核对记录 | [`processing_input`](../data-model.md#table-processing-input) · [`processing_control`](../data-model.md#table-processing-control) |
| 协作模块 | [PROCESSING-01 样本契约与计划校验](plan-validation.md) · [PROCESSING-04 聚合与透视](aggregate.md) |
| 主责入口 | [`processing.join`](../contracts/README.md#join) |

## 一次关联的记录

下例对应[七日净额案例](../architecture.md#case)步骤 4，属于服务端保存的记录。示例来自托管任务，所以带 `run_id` 与 `step_id`，直调时没有这两项。身份和目的由受信上下文提供。两个输入来自兼容的支付与退款快照清单，键约束已核验。

```yaml
transform_ref: tr_pay_refund@1
run_id: run_order_7d
step_id: restore_payments
definition_ref: payment_left_refund@1
operation: processing.join
purpose: finance_reconciliation
inputs:
  - role: left
    ordinal: 0
    dataset_ref: ds_pay_7d@1
    grain: [payment_id]
  - role: right
    ordinal: 1
    dataset_ref: ds_refund_by_pay@1
    grain: [payment_id]
snapshot_refs: [snap_order_7d@1]
parameters:
  kind: left
  keys: [{left: payment_id, right: payment_id}]
  cardinality: one_to_zero_or_one
  unmatched: keep_with_flag
  time_zone: Asia/Shanghai
  conserved_measures:
    - {side: left, field: paid_minor, unit: minor_unit, currency: CNY}
output:
  dataset_ref: ds_pay_refund@1
  grain: [payment_id]
  controls_ref: ctrl_pay_refund@1
observed:
  left_rows: 2
  right_rows: 1
  matched_left_rows: 1
  unmatched_left_rows: 1
  unreferenced_right_rows: 0
  output_rows: 2
  distinct_output_keys: 2
  controls:
    - {name: paid_minor.sum, unit: minor_unit, currency: CNY, value: 20000, scope: left}
    - {name: paid_minor.sum, unit: minor_unit, currency: CNY, value: 20000, scope: output}
    - {name: refund_minor.matched_sum, unit: minor_unit, currency: CNY, value: 3000, scope: output}
```

工具入参的 `dataset_refs` 按序给出左、右输入，对应记录里的 `ordinal`。两侧粒度由 `left_grain` 与 `right_grain` 声明，服务端按声明核对实际键的唯一性，不符时返回 `KEY_CONFLICT`。控制量用通用结构，每项有名称、单位、取值和所属范围，金额带币种。契约里没有 `left_paid_minor` 这类按业务字段命名的键，哪些量需要守恒由入参的 `conserved_measures` 指定。

这里的 `unmatched_left_rows=1` 是合理业务结果。是否可以据此填零，还要确认每一笔支付对应的退款分区和时间均完整。`refund_minor.matched_sum` 仅统计已匹配的退款，关联结果保留匹配标记，后一步才能区分没有退款和金额未知。

## 关联与时间有效性

| 操作 | 编译前的条件 | 执行后的复核 |
| --- | --- | --- |
| 关联 | 左右键、类型、身份作用域、时间角色、预期基数、主表、未匹配策略和字段别名 | 两侧行数与键数、匹配分布、两侧未命中、意外重复、金额守恒。明细只在权限内披露 |
| 时间有效关联 | 取业务事件时点适用、在指定可知截止已可见的维表版本，生效区间左闭右开 | 每条事实在指定角色下最多匹配一个有效版本。区间重叠、空档或未来版本不得静默选择 |

**基数不能只看总行数。** 如果 P1 匹配两次而 P2 被误删，输出仍可为两行。逐键核对“应保留键减实际键”“实际键减应保留键”和每键匹配次数。唯一标识缺失时不能用任意占位值让多条未知记录互相匹配。允许一对多展开时声明新粒度，重复出现的上级金额只作属性，不能再次求和。

**空值必须带原因。** 只有全部来源完整且证明没有匹配事件，才可以按定义把退款或回访标记设为零。存在匹配但金额为空、源未到齐、字段无权读取、窗口未成熟，分别记录原因。金额缺失时即使其他退款有效也要停止净额交付，防止求和函数忽略空值。时间和金额范围、币种、退款不早于支付等检查也必须先于金额发布。

关联后扩展到分组或宽表时，按[PROCESSING-04 聚合与透视](aggregate.md)重新确定允许相加的度量与列集合。

<a id="boundary"></a>

**基数有两层含义。** `one_to_one` 要求范围内两侧键唯一且完整对应。`one_to_zero_or_one` 允许保留侧无匹配。普通等值 `many_to_one` 要求右侧连接键唯一，是否允许左侧未命中由登记策略决定。`one_to_many` 必须声明展开依据和新键，原上级金额标为不可重复累加。多对多没有明确桥接、分配或重组依据时拒绝。`kind=inner` 的未命中排除要求有授权依据，不能靠换成内关联掩盖缺数。

**历史维度按事件定位。** 使用 `time_condition_ref` 时，按[语义服务登记的关系](../../semantic/capabilities/inference.md)先应用本次可见的更正与撤销，再检查同一业务键下的有效区间。允许同一城市有多段互不重叠的区划历史。对每笔支付按城市和支付时点匹配，保留命中的版本依据。未引用的历史段计入 `unreferenced_right_rows`，无需为其虚构一笔支付。要求唯一归属时，区间重叠、应有归属却缺失都按 `UNSAFE_JOIN` 停止，不能去重取最新区划。

## 验收方法

P1 的两笔退款不可复制实付，P2 无退款仍保留。应核到实付 20,000 分和退款 3,000 分。若交付 29,000 分净额，先查关联输入的基数。

上海时间 6 月 3 日零点某城市由华东转入华南。前一秒 6,000 分与零点 4,000 分应分别归入华东、华南，合计 10,000 分。把旧区间结束点推迟一秒，第二笔会双重命中，必须拒绝。删除新段也不得将第二笔默认归入华东。

**关联检查**　[P03](../acceptance.md#check-p03) · [P04](../acceptance.md#check-p04) · [P05](../acceptance.md#check-p05)
