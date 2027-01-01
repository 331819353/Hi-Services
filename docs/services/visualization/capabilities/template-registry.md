# VIS-01　模板目录

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 同一个模板能否用于不同业务？

先根据交付媒介、受众类别和使用目的选择版本，核对每个槽位要求的对象类型、单位、基准、方向和必要说明。将渲染环境与字体能力纳入版本验证。

若目标渠道无法呈现必要的限制说明，改用已批准的兼容模板或停止交付。替换显示模板不会授予新的数据访问权。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 模板维护者登记，展示入口调用 `resolveTemplate` |
| 输入 → 产出 | 模板、格式、受众类别、用途、宿主能力 → `TemplateSpec` |
| 必须守住的边界 | 只解析已发布且兼容的版本，固定渲染器、字体、语言、页幅、时区策略与无障碍要求 |
| 核对记录 | [`visualization_template`](../data-model.md#table-visualization-template) · [`visualization_job`](../data-model.md#table-visualization-job) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [VIS-02 内容绑定](evidence-binding.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 示例配置　缺货排查工单

以下是受控正文模板和一次绑定的节选。模板由业务负责人审定，绑定由受信流程根据具体事件和授权生成。审批、受众成员和目标系统凭据均不进入模板。

```yaml
template:
  template_ref: stock_ticket@1
  kind: ticket_body
  format: plain_text
  purpose: operations_review
  language: zh-CN
  time_zone: Asia/Shanghai
  measure_kind: rate
  heading: 试点门店日末缺货排查
  slots:
    - {id: baseline, source: comparison, field: baseline, unit: ratio, decimals: 1}
    - {id: current, source: comparison, field: current, unit: ratio, decimals: 1}
    - {id: change, source: comparison, field: delta_pp, unit: pp, decimals: 1}
    - {id: relative, source: comparison, field: relative_change, unit: ratio, decimals: 1}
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

## 验收方法

把支付率和缺货率填入同一个 8% 槽位。两者风险方向和比较基准必须跟随各自定义，不能继承上一次报告的颜色语义。

**关联检查**　[VIS-T01](../acceptance.md#check-vis-t01) · [VIS-T04](../acceptance.md#check-vis-t04) · [VIS-T05](../acceptance.md#check-vis-t05)
