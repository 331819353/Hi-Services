# QUALITY-01　检查集选择

[文档首页](../../../README.md) / [全部服务](../../README.md) / [质量服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/quality.yaml)

## 谁决定这一版必须通过哪些检查？

按被检对象类型、业务口径、用途、风险与受众选定检查集，叠加不可关闭的强制检查。冻结分项版本、独立基准、阈值、误差单位和有效期。

若选择结果不唯一、豁免无有效批准或缺少独立控制来源，报告未满足条件。不得让待检对象自行决定是否需要检查。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 服务端按 `SubjectRef`、业务定义、风险、使用阶段与受众选取已批准的 `RequirementSet`。工具入参的 `requirement_ref` 可选，只是在允许集合内的一个选择 |
| 输出与独立责任 | `CheckPlan` 明确必需项、阈值、基准、检查方法与可接受的限制 |
| 证据不足时 | 缺少适用版本或标准冲突时停止，不允许调用方削减要求 |
| 核对记录 | [`quality_requirement`](../data-model.md#table-quality-requirement) · [`quality_check_spec`](../data-model.md#table-quality-check-spec) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [QUALITY-06 判定、适用性与撤销](validity.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 谁定义阈值

数据负责人指定分区清单、水位承诺、键和控制基准。业务负责人批准口径容差、风险范围和可接受的限制。质量负责人将其登记为版本化检查集并维护独立复核方法。变更前对历史通过、警告和阻断样本回放，记录新增与消失的失败、适用日期和批准人。调用者可提出更严要求，不能删除必检项、放宽容差或把财务复核改成探索用途。

| 示例检查项 | 比较方法 | 策略示例 |
| --- | --- | --- |
| 必需日期与渠道 | 与外部预期集合做双向键比较 | 4 组必须齐全，缺 1 组也会影响整体，阻断。未知组先核实范围 |
| 一笔支付的合法退款 | 键非空唯一，退款金额为正，累计退款不超该笔支付 | 影响财务口径的冲突允许数为 0，任一违规阻断 |
| 对齐的人民币财务明细 | 原始整数分逐键及总计比较 | 每个键差 0 分，总差 0 分。不能靠报表四舍五入消除差异 |
| 展示精度 | 用指定舍入模式将独立计算值转换为目标格式，比较数值、符号、单位与限定语 | FDE 与企业业务负责人在领域包的质量要求中约定显示一位小数的百分点，−2 写作“下降 2.0 个百分点” |
| 可选的背景备注 | 已核验数值与背景材料分开 | 内部趋势简报允许缺可选背景时，明确标注资料缺失且移除相关解释，可按批准策略警告交付 |

对于允许数值误差的非财务指标，预先声明比较基准 `b`、实测值 `x`、绝对容差 `a` 和相对容差 `r`。示例检查以 `abs(x−b) ≤ max(a, r×abs(b))` 为通过边界，并保留两个差值。`b=0` 时只用绝对容差，相对差为空。只有要求对称比较且无指定基准时才采用另行批准的对称方法。缺失值、非有限数、单位不同和口径未对齐不能进入容差计算。这里的策略仅用于说明，不能当成所有业务的默认值。

<a id="boundary"></a>

## 多份标准同时适用时怎样选

先按目标版本、业务时点、用途、风险和受众取得各自获准的强制要求。敏感数据的适用范围由治理负责人确认。语义服务决定分母和单位，规则服务定义业务阈值。质量服务判断证据和误差是否足以支持本次使用。由 [CP01](../../../platform/capabilities/registry.md) 绑定已评测的版本。

对每项检查保留要求来源及版本。只有对象、范围、方法、基准与单位完全相同，才可合并执行一次，再逐个对照标准。相同断言的容许集合取交集，不能将不同币种、不同基期或不同误差公式直接按数值取小。已批准的例外须限定到具体标准，不得覆盖其他强制项。

`requirement_ref` 是 `definition` 类引用，只指向一个已经批准的版本，调用方用 `platform.list_refs` 按类别 `quality.requirement` 发现。它在工具入参中可选。缺省时服务端按对象与用途选取缺省检查集。传入时只能取允许集合内的一份，通常用来指定更严的要求。两种情况下响应都返回实际采用的版本。若消费动作需要多个集合，调用方分开请求或使用已批准的组合版本，保留每个来源的覆盖映射，消费入口的 `CheckUse` 会逐项核对。无有效版本、必需项矛盾、引用与目标不符或不在允许集合内时返回 `REQUIREMENT_CONFLICT`，不能把其中一项通过当作综合通过。附加更严条件保存在本次计划摘要中。

例如同一笔净额，探索看板容差 1 分，正式财务复核允许 0 分。相差 1 分时前者可满足，后者必须阻断。删除财务约束重新提交仍不能把看板凭据用于结账。

### 试点店群的检查集

```yaml
release_ref: release_stock_review@1
metric_ref: stockout_rate@1
scope_ref: pilot_stores@1
purpose: operations_review
time_zone: Asia/Shanghai
requirements:
  - requirement_ref: stock_source@1
    target: snapshot
    expected_dates: requested_closed_business_dates
    expected_groups: [urban, county]
    required: [source_watermark, partition_coverage, publication_coverage, closure]
    evidence: [calendar_store_group@1, store_stock_day_close@1]
  - requirement_ref: stock_pairs@1
    target: dataset
    grain: [business_date, store_group]
    population_key: [business_date, store_id, sku_id]
    baseline_ref: open_listed_store_sku@1
    required: [unique_groups, complete_population, valid_quantity, unique_membership]
    tolerance: {missing_keys: 0, conflicting_keys: 0, negative_quantity: 0}
  - requirement_ref: stock_calc@1
    target: analysis
    method_ref: rate_difference@1
    required: [baseline_numerator, baseline_denominator, current_numerator,
               current_denominator, baseline, current, delta_pp, relative_change]
    compare: {count_tolerance: 0, rate_tolerance: 0, use_unrounded_inputs: true}
    undefined_result: null_with_reason
```

这里固定试点店群的两个组，生效范围发生变化时另立版本。日期和当日应有的门店商品键集按运行窗口从权威来源取得。示例恰好每天 100 对，未要求日后每一天都等于 100。业务政策 `stockout_high@1` 的样本门槛、告警阈值和确认状态由规则服务负责。出现真实的 99 对时，只要与当日权威清单一致，质量核验可以通过，政策资格仍需单独判断。

## 验收方法

将仅供内部查看的日报改作向群组发送。原计算证据可以按条件复用，但必须增加最终正文与受众核验，不能只凭原数值合格放行。

**关联检查**　[Q01](../acceptance.md#check-q01) · [Q02](../acceptance.md#check-q02) · [Q08](../acceptance.md#check-q08)
