# VIS-02　内容绑定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 如何从报告的一句话定位到来源？

按模板槽位解析来源版本、行键、计量角色和限制。将数值、单位、时间和支撑的主张关联到组件坐标，再生成受众允许的最小投影。

检查隐藏组能否由总计与其他组反推。若证据只支持时间共现，删除未经证实的因果表达并退回作者复核，不能只改图例。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 图表与内容组合模块调用 `bindEvidence` |
| 输入 → 产出 | 已授权引用、字段角色、论断与受众 → `BindingSet` 或缺口 |
| 必须守住的边界 | 追到具体行、字段与证据范围。限制数字、标题、替代文本、备注和下载的可见性 |
| 核对记录 | [`visualization_binding`](../data-model.md#table-visualization-binding) · [`visualization_artifact`](../data-model.md#table-visualization-artifact) |
| 协作模块 | [ANA-06 结果与证据](../../analytics/capabilities/evidence.md) · [QUALITY-05 成品证据与受众](../../quality/capabilities/evidence-review.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 同一数字在不同位置的映射

```yaml
artifact_ref: rpt_paid_0608@1
artifact_type: report
format: html
template_ref: daily_conversion@2
audience_ref: aud_ops_daily@7
source_refs: [ds_paid_by_channel_42, calc_42]
input_quality_refs: [qr_paid_source_42, qr_paid_keys_42, qr_paid_calc_42]
claims:
  - claim_id: current_rate
    kind: observation
    text: 6 月 8 日支付转化率为 8.0%
    evidence_refs: [calc_42]
    value_binding: {field: current, value: 0.08, unit: ratio, decimals: 1}
    locations: [headline]
  - claim_id: period_change
    kind: comparison
    text: 较上周同日下降 2.0 个百分点
    evidence_refs: [calc_42]
    value_binding: {field: delta_pp, value: -2, unit: pp, decimals: 1}
    locations: [summary]
  - claim_id: next_check
    kind: recommendation
    text: 建议先检查 A 的支付路径
    evidence_refs: [ds_paid_by_channel_42]
    limitation: 仅观察到人数变化，未识别原因
```

这是内容清单节选。完整版还应覆盖表格单元格、样本、时间与限制语。方向词和负号只能表达一次。示例显示“下降 2.0 个百分点”或“变化 −2.0 个百分点”，避免双重否定。报告检查结果在清单冻结后生成。

## 验收方法

将 −2 个百分点交给比例格式化器或把支付来源改为库存来源。数值类型仍可解析，但单位或来源检查均应阻止渲染。

**关联检查**　[VIS-T01](../acceptance.md#check-vis-t01) · [VIS-T03](../acceptance.md#check-vis-t03) · [VIS-T04](../acceptance.md#check-vis-t04)
