# 展示服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](visualization.yaml) · [版本追踪](../../../roadmap/traceability.md#visualization)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](visualization.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#visualization)

[create_chart](#create_chart) · [create_table](#create_table) · [render_report](#render_report) · [create_dashboard](#create_dashboard) · [export](#export)

- **[`report-generation`](../../../skills/README.md#S04)** 负责明确读者要做的决定、组织论点和证据、选图、排版与返工。已有合格内容只需一张表时可以直接用工具。

- **[`report-review`](../../../skills/README.md#S05)** 对原版本独立核查数字、单位、限制和推断强度。输出带位置的修改意见。原作者修改后重新评审，审核意见不触发发布。

- **[`report-delivery`](../../../skills/README.md#S16)** 在 P1 根据目的、受众、目标与授权选择交付方式。报告可审核、用户可下载、允许群发分别判断。把模板换成 PPT 无需新建一个 Skill。

公共输入由宿主提供可信身份、运行、用途及授权上下文。各工具都返回受控的 `artifact_ref` 和冻结时的检查状态。来源、受众、限制及成品位置通过对应的清单核实。预览凭据按需签发，不能嵌入可转发的永久链接。

[契约目录](visualization.yaml)定义五个计算工具。每个例子给出 `arguments` 和冻结当时的 `result`。调用者可以直接请求已知格式的单一产物。业务需求涉及受众、叙事、选择图表或安排多组件时，才需要 [`report-generation`](../../../skills/README.md#S04) 组织多个步骤。

<a id="create_chart"></a>

### `visualization.create_chart`

P0 v1 · 算 · [VIS-03 图表与表格](../capabilities/components.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_chart-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 已核验的结果、字段语义、图形意图、可见系列、展示精度 |
| 成功产物 | 图形、字段映射、等价摘要引用 |
| 拒绝或降级 | 时间断档不插值，单位或图形不兼容时建议表格 |
| 主模块和阶段 | [VIS-03](../capabilities/components.md)，P0 |
| 输入的关键约束 → 返回 | 可见来源、字段角色、轴、系列与意图 → 组件、字段映射和等价摘要 |
| 何时使用 | 指定图形可直调。未指定时由 Skill 按问题选择。不能从两期值补六个中间点 |

<a id="create_table"></a>

### `visualization.create_table`

P0 v1 · 算 · [VIS-03 图表与表格](../capabilities/components.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_table-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 已授权列和类型、行键、排序、总计来源、分页与限制语 |
| 成功产物 | 表格和单元格映射 |
| 拒绝或降级 | 无总计来源时不生成合计。截断仅用于明确标注的预览 |
| 主模块和阶段 | [VIS-03](../capabilities/components.md)，P0 |
| 输入的关键约束 → 返回 | 来源、行键、列、排序、总计模式、页大小 → 表格和单元格映射 |
| 何时使用 | 直接查看已有数值或作为报告块。`provided` 要有合计来源，`none` 禁止带合计来源 |

<a id="render_report"></a>

### `visualization.render_report`

P0 v1 · 算 · [VIS-04 内容组合](../capabilities/composition.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.render_report-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 模板、块引用、带依据的论断、范围、目标格式 `markdown` 或 `html` |
| 成功产物 | 冻结草稿及论断清单 |
| 拒绝或降级 | 缺关键证据时退回补证。受限诊断须另行请求并核实排错权限 |
| 主模块和阶段 | [VIS-04](../capabilities/composition.md)，P0 |
| 输入的关键约束 → 返回 | 模板、受众、`html / markdown`、内容模式 → 正式草稿或受限说明 |
| 何时使用 | `report` 需要组件与待核论断清单 `claims_ref`，返回的 `claim_manifest_ref` 已固定成品位置。`diagnostic` 只取脱敏缺口。两种模式互斥。正式草稿仍待核验 |

<a id="create_dashboard"></a>

### `visualization.create_dashboard`

P1 v1 · 算 · [VIS-04 内容组合](../capabilities/composition.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_dashboard-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 组件引用、布局、筛选契约、刷新批次与预期受众 |
| 成功产物 | 有版本的看板定义和当前受控视图 |
| 拒绝或降级 | 筛选改变分母或组件不兼容时退回编排器 |
| 主模块和阶段 | [VIS-04](../capabilities/composition.md)，P1 |
| 输入的关键约束 → 返回 | 已有组件、布局、筛选契约、刷新批次 → 定义和冻结视图 |
| 何时使用 | [`report-generation`](../../../skills/README.md#S04) 组织看板。`filter_contract_ref` 含允许字段、类型、枚举、组合和重算策略。`batch_ref` 固定窗口、实际选择、快照、水位和质量引用 |

<a id="export"></a>

### `visualization.export`

P1 v1 · 算 · [VIS-05 文件适配与检查](../capabilities/export.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.export-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 源版、`format`、模板版本、受众和下载目的 |
| 成功产物 | 已完成文件安全检查的 `xlsx` 或 `pptx` 引用 |
| 拒绝或降级 | 模板越权、含隐藏明细或不可验证时隔离，不能交付 |
| 主模块和阶段 | [VIS-05](../capabilities/export.md)，P1 |
| 输入的关键约束 → 返回 | 精确源版、目标格式、模板、受众与受信用途 → 新文件引用及冻结时的状态 |
| 何时使用 | 已有核准内容可直接调用。不把 `pptx`、`xlsx` 各建一个 Skill |

## 跨入口约束与错误处理

- **通用路径**　每个工具先经 [VIS-01](../capabilities/template-registry.md)、02。[VIS-03](../capabilities/components.md) 与 [VIS-04](../capabilities/composition.md) 的输出通过 [VIS-05](../capabilities/export.md) 检查后由 [VIS-06](../capabilities/artifact-access.md) 冻结。[VIS-05](../capabilities/export.md) 的办公文件路径复用原稿绑定，按成品重新核验。导出响应保留[原始紧凑结构](#mcp)，来源、可见范围和限制随文件清单登记。
- **清单解析**　复核器按 `artifact_ref` 在受控登记中读取精确版本及其清单，核实内容摘要、用途与受众。图形的 `field_map_ref`、表格的 `cell_map_ref` 仅定位字段或单元格。单独复核组件或文件时，`claim_manifest_ref` 从其冻结清单取，覆盖实际文字、位置、替代内容与证据。导出回包未带 `manifest_ref` 时走同一登记路径。诊断稿没有正式论断清单。
- **复核路径**　[`report-review`](../../../skills/README.md#S05) 复用 [`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation) 与 [`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence)，引用仍有效的独立检查。作者自检不能替代此路径。已确认的高风险缺项和 `BLOCK` 停止后续使用。
- **正文路径**　`renderBody` 只供已登记、获准的内部工作流调用。以模板和精确证据生成独立受控产物，不接受模型提交的自由文本。[`report-delivery`](../../../skills/README.md#S16) 核对报告与消息正文后，根据意图申请 [`action.send_message`](../../action/contracts/README.md#send_message) 或 [`action.publish_report`](../../action/contracts/README.md#publish_report)。工单走独立动作授权流程。两条流程均无权通过展示工具提交外部动作。
- **错误处理**　`ACCESS_DENIED`、`REFERENCE_EXPIRED`、`TEMPLATE_MISMATCH` 要求重新判断可用范围或版本。`QUALITY_BLOCKED`、`BINDING_MISMATCH`、`CLAIM_UNSUPPORTED` 退回补证。`CHART_UNSUPPORTED`、`BATCH_MISMATCH`、`CONTENT_UNSAFE` 分别要求更换图形、重新锁定批次、隔离产物。`RENDER_LIMIT` 退回调整规模。仅瞬时的 `RENDER_UNAVAILABLE` 在平台剩余预算内重试。

## 业务调用与返回示例

**导出请求与返回节选**　此处省略 MCP 外层和可信上下文。文件安全检查通过后，编排器还需为该文件核对业务证据。前端收不到任意路径或公开地址。

```json
{
  "name": "visualization.export",
  "arguments": {
    "artifact_ref": "rpt_paid_0608@1",
    "format": "xlsx",
    "template_ref": "daily_workbook@2",
    "audience_ref": "aud_ops_daily@7"
  }
}
```

```json
{
  "artifact_ref": "file_paid_0608_xlsx@1",
  "source_artifact_ref": "rpt_paid_0608@1",
  "format": "xlsx",
  "content_check": "PASS",
  "evidence_check": "PENDING",
  "download_allowed": false
}
```

`evidence_check: PENDING` 说明编排器仍在等待该文件的有效 `quality_ref`。它属于流程进度，质量结论只有 `PASS`、`WARN` 和 `BLOCK`。

重试同一内容生成任务时校验输入版本、格式、模板、用途及可见范围。相同条件下可以返回既有产物，再核实现时权限和时效。v1 一次导出只返回一个文件。超过约定的行数、页数或字节限制返回 `RENDER_LIMIT`。例如工作簿上限为 50,000 行时，第 50,001 行不能悄悄丢弃。若业务同意分册，须先核准各册范围及完整性，再逐册生成与复核。
