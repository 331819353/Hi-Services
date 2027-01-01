# RUL-03　事实核验与绑定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/rule.yaml)

## 如何证明事实属于这次判断？

按主体、窗口和事实角色把证据投影到政策所需的字段。核对每项的来源版本、统计单位、可知时间、有效范围及检查结论，保留原始引用。

单主体的合法空值按政策进入未知分支。整批事实缺失、权限不足或键不唯一均须在绑定阶段停止，不能把来源故障解释成所有人不合格。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者 | 匹配、判定、评分和对照任务 |
| 输入 → 输出 | `facts_ref` 或内联 `fact_bindings`、主体范围、`FactSchema` → 已登记的事实包、`BoundFacts` 或阻断原因 |
| 配置与边界 | 本模块是事实包的主人，负责登记、版本和失效。按版本绑定获准字段，复查质量、身份、用途、时效和粒度。事实计算留给原生产者 |
| 核对记录 | [`rule_fact_package`](../data-model.md#table-rule-fact-package) · [`rule_fact_binding`](../data-model.md#table-rule-fact-binding) · [`rule_evaluation`](../data-model.md#table-rule-evaluation) |
| 协作模块 | [QUALITY-06 判定、适用性与撤销](../../quality/capabilities/validity.md) · [RUL-04 条款求值与裁决](evaluation.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

<a id="owner"></a>

## 谁登记事实包

事实包 `facts_ref` 的唯一主人是本模块。没有别的服务或工具产出它。

1. **入口。** `rule.match`、`rule.evaluate` 和 `rule.calculate_score` 接受 `facts_ref` 或内联 `fact_bindings`，两者互斥。[内联内容](../contracts/README.md#inline-facts)只有用途和来源清单，每个来源写明角色、类别和引用。类别可取数据集、分析记录、质量记录、评分、检测结果和此前的判定。
2. **核验。** 逐项鉴权，经 CP02 的 `CheckUse` 核对质量许可，核对来源版本、主体覆盖、可知时间和用途。按政策或评分卡的输入契约把角色解析到字段。任一项不通过就不登记。
3. **登记。** 规范化后按摘要写入 [`rule_fact_package`](../data-model.md#table-rule-fact-package)，输出返回 `facts_ref`。相同绑定再次提交返回原引用。事实包不可改，补证或来源更新生成新版本。
4. **失效。** 订阅数据、分析和质量服务的失效事件，按来源反向索引标记受影响的事实包，阻止正式复用，并发布 `rule.evaluation.invalidated`。

事实值始终留在原生产者处。事实包保存的是引用、字段投影和核验结论，调用方不能借内联绑定上传自称已通过的标签、质量状态或审批。

## 事实包中的一条记录

```yaml
facts_ref: facts_coupon_0716@1
purpose: coupon_policy_comparison
business_at: "2026-07-16T10:00:00+08:00"
snapshot_ref: snap_coupon_0716_1000
dataset_ref: ds_coupon_candidates@1
quality_refs: [qr_coupon_source_01, qr_coupon_keys_01]
identity_ref: unified_customer@2
segment_ref: high_value@1
claim_ref: successful_claim@1
exclusion_ref: repeat_exclusion@1
sample_row:
  subject_ref: U01
  high_value: true
  excluded: false
  claim_state: KNOWN
  last_claim_at: "2026-07-01T10:00:00+08:00"
```

`sample_row` 只用于讲解。调用者在求值接口传入事实引用或来源绑定，不能上传自称已通过的分层标签、质量状态或审批。事实包和主体标识受权限约束，外部助手默认只能看到获批的汇总变化。

**完整性要求**　最近领取时间按判定业务时点之前的成功领取记录计算。同一时刻并发领取以目标系统的原子检查为准。`KNOWN` 要有有效事件，`NEVER` 要有完整历史或权威状态证明，`UNKNOWN` 保留无法确认的原因。仅能证明最近 30 天内无成功领取时，可以按已批准的窗口证明规则确认两版都过冷却期，但不能据此记录为从未领取。窗口证明短于候选政策要求时，该版本需补证。

<a id="boundary"></a>

### 有限窗口证明如何参与冷却判断

绑定时区分“最近一次成功事件已知”和“某段时间内可证无成功事件”。前者仍需证明从该事件到判断时点之间没有未覆盖的更新。后者在 `BoundFacts` 单列证明引用、覆盖起止、客户身份版本、同类券范围和空档。它可以证明经过冷却，不能生成虚构的 `last_claim_at` 或 `NEVER`。

设判断时点为 `T`，冷却要求为 `H` 小时。最近一条成功领取恰在 `T−H` 时已满足间隔，阻断资格的区间为 `(T−H, T)`。覆盖该区间、同一客户和券组且完整无领取的证据，才可使该版间隔检查通过。缺失关键分区先交质量服务阻断。仅个体历史不足时保留未知。

例如 U08 后续取得 7 月 9 日 10:00 至 7 月 16 日 10:00 的完整无领取证明，另建事实版本。7 天政策可确认已过冷却，30 天政策仍为未知。把证明起点推迟 1 秒，首秒可能存在一次领取，新版也不得判定通过。原始八人样本不随补证改变。

## 先定义可被规则使用的事实

业务负责人指定适用对象、最小检查和可接受的未知处理。语义与分析负责人提供每项事实的含义。FDE 在领域包中登记字段绑定，经受控目录发布。相同的数字如果分别表示比率、百分点和相对变化，仍是三种类型。

| 字段 | 类型 | 来源与验证 |
| --- | --- | --- |
| `object_key` | 已登记主体键 | 主体集合与事实批次一致。示例取整个试点店群，不能按渠道或某一个 SKU 直接套用整体政策 |
| `baseline_count`、`current_count` | 非负整数，单位为门店与 SKU 的组合数 | 两个完整业务日的分母控制量。核对经营状态、在售清单和互斥分组 |
| `baseline`、`current` | 比率，定义域为 0 至 1 | 已复核的分析结果，附原分子分母和时间窗。不能把 8% 写成数字 8 |
| `delta_pp` | 有符号百分点 | 同口径两期差额。按原始整数比率或无损定点值比较，展示舍入不得进入判定 |
| `high_value`、`excluded` | 可未知的布尔值 | 领券时才绑定分层和独立排除状态，不能用空字段代替否 |
| `claim_state`、`last_claim_at` | 领取历史状态、带时区时间 | 只有 `KNOWN` 才要求有效的最近领取时间。`NEVER` 需完整历史证明，`UNKNOWN` 保留为未知 |

## 验收方法

缺货率都是 8%，一份来自 8/100，另一份来自 4/50。替换分母证据后绑定必须失败。完整绑定 4/50 后由条款单独判断样本是否足够。

**关联检查**　[RUL-T03](../acceptance.md#check-rul-t03) · [RUL-T08](../acceptance.md#check-rul-t08)
