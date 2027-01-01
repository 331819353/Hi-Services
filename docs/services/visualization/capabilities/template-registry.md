# VIS-01　模板目录

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 同一个模板能否用于不同业务？

先根据交付媒介、受众类别和使用目的选择版本，核对每个槽位要求的对象类型、单位、基准、方向和必要说明。将渲染环境与字体能力纳入版本验证。

若目标渠道无法呈现必要的限制说明，改用已批准的兼容模板或停止交付。替换显示模板不会授予新的数据访问权。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 模板维护者经管理接口 `SubmitTemplate`、`ReviewTemplate` 登记，展示入口调用 `resolveTemplate` |
| 输入 → 产出 | 模板、格式、受众类别、用途、宿主能力 → `TemplateSpec` |
| 必须守住的边界 | 只解析已发布且兼容的版本，固定渲染器、字体、语言、页幅、时区策略与无障碍要求。调用方缺省 `template_ref` 时按产物类型、格式和受众类别选默认模板，并在输出返回实际采用的版本 |
| 核对记录 | [`visualization_template`](../data-model.md#table-visualization-template) · [`visualization_job`](../data-model.md#table-visualization-job) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [VIS-02 内容绑定](evidence-binding.md) |
| 调用范围 | `template_ref` 与 `filter_contract_ref` 是 `definition` 类引用，登记类别为 `visualization.template` 与 `visualization.filter_contract`，调用方经 `platform.list_refs` 发现获准版本。内容状态归本服务，生效状态读自 CP01。[查看对外入口与依赖](../contracts/README.md#refs) |

## 示例配置　缺货排查工单

以下是受控正文模板和一次绑定的节选。模板由业务负责人审定。绑定由调用方在 `render_report` 的 `ticket_body` 模式下用内联 `claims` 提交，每条论断的 `slot` 对应模板槽位，服务端展开为下面的形态。审批、受众成员和目标系统凭据均不进入模板。

```yaml
template:
  template_ref: stock_ticket@1
  kind: ticket_body
  format: plain_text
  purpose: operations_review
  language: zh-CN
  time_zone: Asia/Shanghai
  measure_kind: rate
  allowed_metrics: [stockout_rate@1]
  allowed_rules: [stockout_high@1]
  heading: 试点门店日末缺货排查
  slots:
    - {id: baseline, source: comparison, field: baseline, unit: ratio, decimals: 1}
    - {id: current, source: comparison, field: current, unit: ratio, decimals: 1}
    - {id: change, source: comparison, field: delta_pp, unit: pp, decimals: 1}
    - id: relative
      source: comparison
      field: relative_change
      unit: ratio
      decimals: 1
      when_undefined:
        ZERO_BASELINE: 基期缺货率为零，相对变化不适用
    - {id: risk, source: evaluation, field: outcome, expected: WARNING}
  required_sections: [scope, periods, counts, comparison, risk, next_check, limitations]
  next_check: 请核对在售清单、库存同步与可售数量，确认缺货原因
  limitations: 本工单仅请求排查，未发起补货
binding:
  event_id: evt_stock_0608_open_01
  audience_ref: aud_stock_ops@1
  metric_ref: stockout_rate@1
  comparison: calc_stock_08
  evaluation: eval_stock_0608_01
  rule_ref: stockout_high@1
  counts: {source_ref: calc_stock_08, role: period_controls, unit: pair, key: [store_id, sku_id]}
  quality_refs: [qr_stock_source_08, qr_stock_keys_08, qr_stock_calc_08]
  windows: ["2026-06-01", "2026-06-08"]
```

`period_controls` 是读取分析记录中已核验的两期分子、分母的内部角色。门店与 SKU 的有序组合记为一对，计数单位为 `pair`。图表与表格的 `kind=count` 指显示整数，`unit` 保留原始单位。访客数使用 `person`，门店组合数使用 `pair`，两者都不保留小数。公开趋势结果无需增字段。`comparison`、`evaluation` 等别名在生成时展开为不可变引用。若控制量不可用，退回补证，不从模板中的百分数反推人数或对数。只有正式评估与事件范围、口径、时点一致，才可填入预警结果。

<a id="boundary"></a>

### 必填槽位遇到未定义的变化

模板发布时逐项校验值及其允许的空值原因。绑定时先核实指标、政策和统计对象，再取[分析记录](../../analytics/capabilities/descriptive.md)的原值与原因。`relative` 槽位按绑定字段从受控记录解析原因，无权从自由文本或任意一条 `limitations` 推断。仅当值为空且原因在允许清单内，才用对应文案填满这个槽位。缺字段、原因不明或数值与原因矛盾都退回补证。

另取一组完整数据，基期 0/100、当期 8/100。分析给出增加 8 个百分点、相对变化为空且原因为 `ZERO_BASELINE`。[缺货规则](../../rule/capabilities/compiler.md)仍能按当期值和百分点差判为 `WARNING`。正文同时保留预警与相对变化不适用的说明。若改成基期 0/0，分母不足以计算基期率，不能套用前述说明生成预警工单。

## 验收方法

把支付率和缺货率填入同一个 8% 槽位。两者风险方向和比较基准必须跟随各自定义，不能继承上一次报告的颜色语义。

**关联检查**　[VIS-T01](../acceptance.md#check-vis-t01) · [VIS-T04](../acceptance.md#check-vis-t04) · [VIS-T05](../acceptance.md#check-vis-t05)
