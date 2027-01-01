# VIS-02　内容绑定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 如何从报告的一句话定位到来源？

按模板槽位解析来源版本、行键、计量角色和限制。将数值、单位、时间和支撑的主张关联到组件坐标，再生成受众允许的最小投影。

检查隐藏组能否由总计与其他组反推。若证据只支持时间共现，返回不受支持的因果论断及位置，交作者修订后重新送审。展示服务不得替作者弱化语气并自动放行。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 图表与内容组合模块调用 `bindEvidence` |
| 输入 → 产出 | 已授权引用、字段角色、论断与受众 → `BindingSet` 或缺口 |
| 必须守住的边界 | 追到具体行、字段与证据范围。限制数字、标题、替代文本、备注和下载的可见性 |
| 核对记录 | [`visualization_binding`](../data-model.md#table-visualization-binding) · [`visualization_artifact`](../data-model.md#table-visualization-artifact) |
| 协作模块 | [ANA-06 结果与证据](../../analytics/capabilities/evidence.md) · [QUALITY-05 成品证据与受众](../../quality/capabilities/evidence-review.md) |
| 调用范围 | 由公开工具触发后在服务内部调用。论断经 [`visualization.render_report`](../contracts/README.md#render_report) 内联提交并登记 |

## 同一数字在不同位置的映射

```yaml
artifact_ref: rpt_paid_0608@1
claims_ref: claims_paid_daily_42@1
manifest_ref: mf_paid_report_42
claim_manifest_ref: map_paid_report_42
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
    evidence_locator: current
    value_binding: {field: current, value: 0.08, unit: ratio, decimals: 1}
    limitations: []
    locations: [headline]
  - claim_id: period_change
    kind: comparison
    text: 较上周同日下降 2.0 个百分点
    evidence_refs: [calc_42]
    evidence_locator: delta_pp
    value_binding: {field: delta_pp, value: -2, unit: pp, decimals: 1}
    limitations: []
    locations: [summary]
  - claim_id: next_check
    kind: recommendation
    text: 建议先检查 A 的支付路径
    evidence_refs: [ds_paid_by_channel_42]
    evidence_locator: "first_visit_channel=A/paying_visitors"
    limitations: [仅观察到人数变化，未识别原因]
    locations: [next_check]
```

这是内容清单节选。`claim_id`、`kind`、`text`、`evidence_refs`、`evidence_locator`、`value_binding` 和 `limitations` 来自调用方内联提交的论断，`locations` 由排版后反查填入。完整版还应覆盖表格单元格、样本、时间与限制语。方向词和负号只能表达一次。示例显示“下降 2.0 个百分点”或“变化 −2.0 个百分点”，避免双重否定。报告检查结果在清单冻结后生成。

<a id="boundary"></a>

### 从实际成品反查漏项

`claims_ref` 标记作者提交的论断。它没有别的生产者，由 `render_report` 接受内联 `claims`，VIS-04 逐条校验分析引用、证据位置和限制后登记，并在输出中返回。先把每个论断关联到来源和模板位置，排版后再从成品反向枚举每一处业务表达，按位置、绑定和格式核对原值。一个标题可含多项绑定，一项绑定也可在多个位置出现。模板固定语句单列，不能把未绑定的动态文本归为固定语句。`claim_manifest_ref` 固定最后核对的位置及对应证据，随 `manifest_ref` 一起冻结，并由各工具的输出直接返回。

例如表头和正文都写当期 8%，同一表的无障碍摘要却复制了基期 10%。即使两数都能在 `calc_42` 中找到，摘要的当期位置仍然错绑，须返回 `BINDING_MISMATCH`。只核对论断数量、只比对可见文本都会漏检。

## 验收方法

将 −2 个百分点交给比例格式化器或把支付来源改为库存来源。数值类型仍可解析，但单位或来源检查均应阻止渲染。

**关联检查**　[VIS-T01](../acceptance.md#check-vis-t01) · [VIS-T03](../acceptance.md#check-vis-t03) · [VIS-T04](../acceptance.md#check-vis-t04)
