# 展示服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](visualization.yaml) · [版本追踪](../../../roadmap/traceability.md#visualization)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](visualization.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#visualization)

[create_chart](#create_chart) · [create_table](#create_table) · [render_report](#render_report) · [create_dashboard](#create_dashboard) · [export](#export) · [引用来源](#refs) · [管理接口](#admin) · [事件](#events) · [状态迁移入口](#transitions)

- **[`report-generation`](../../../skills/README.md#S04)** 负责明确读者要做的决定、组织论点和证据、选图、排版与返工。已有合格内容只需一张表时可以直接用工具。

- **[`report-review`](../../../skills/README.md#S05)** 对原版本独立核查数字、单位、限制和推断强度。输出带位置的修改意见。原作者修改后重新评审，审核意见不触发发布。

- **[`report-delivery`](../../../skills/README.md#S16)** 在 P1 根据目的、受众、目标与授权选择交付方式。报告可审核、用户可下载、允许群发分别判断。把模板换成 PPT 无需新建一个 Skill。

公共输入由宿主提供可信身份、用途及授权上下文，`run_id` 可选。各工具都返回受控的 `artifact_ref`、实际采用的 `template_ref`、查看器入口 `viewer_ref` 和冻结时的检查状态。来源、受众、限制及成品位置通过对应的清单核实。预览凭据按需签发，不能嵌入可转发的永久链接。

[契约目录](visualization.yaml)按[契约目录 v0.2](../../../architecture/revision-v0.4.md#catalog)定义五个计算工具，全部是 `mode: autonomous`。`create_chart`、`create_table`、`create_dashboard` 为 `execution: sync`。`render_report` 与 `export` 为 `async_capable`，大报告和办公文件可以返回公共的挂起结果，调用方用 `platform.get_task` 取终态，终态结果仍按各自的输出结构校验。计算工具按规范化输入摘要去重，不带幂等键。`template_ref` 可以缺省，服务端按产物类型、格式和受众类别选默认模板，没有可用默认模板时返回 `TEMPLATE_MISMATCH`。每个例子给出 `arguments` 和冻结当时的 `result`。调用者可以直接请求已知格式的单一产物。业务需求涉及受众、叙事、选择图表或安排多组件时，才需要 [`report-generation`](../../../skills/README.md#S04) 组织多个步骤。

<a id="create_chart"></a>

### `visualization.create_chart`

P0 v1 · 算 · [VIS-03 图表与表格](../capabilities/components.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_chart-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 已核验的结果、字段语义、图形意图、可见系列、展示精度 |
| 成功产物 | 图形、字段映射、等价摘要引用、`component_ref`、`claim_manifest_ref` 和 `viewer_ref` |
| 拒绝或降级 | 时间断档不插值，单位或图形不兼容时建议表格 |
| 主模块和阶段 | [VIS-03](../capabilities/components.md)，P0 |
| 输入的关键约束 → 返回 | 可见来源、字段角色、轴、系列与意图 → 组件、字段映射和等价摘要。`component_ref` 与 `artifact_ref` 指向同一冻结版本，供 `render_report.component_refs` 和看板布局引用 |
| 何时使用 | 指定图形可直调。未指定时由 Skill 按问题选择。不能从两期值补六个中间点 |

<a id="create_table"></a>

### `visualization.create_table`

P0 v1 · 算 · [VIS-03 图表与表格](../capabilities/components.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_table-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 已授权列和类型、行键、排序、总计来源、分页与限制语 |
| 成功产物 | 表格、单元格映射、`component_ref`、`claim_manifest_ref` 和 `viewer_ref` |
| 拒绝或降级 | 无总计来源时不生成合计。截断仅用于明确标注的预览 |
| 主模块和阶段 | [VIS-03](../capabilities/components.md)，P0 |
| 输入的关键约束 → 返回 | 来源、行键、列、排序、总计模式、页大小 → 表格和单元格映射 |
| 何时使用 | 直接查看已有数值或作为报告块。`provided` 要有合计来源，`none` 禁止带合计来源。`page_size` 只决定查看器每页展示量，分页续读在受信查看器内完成 |

<a id="render_report"></a>

### `visualization.render_report`

P0 v1 · 算 · [VIS-04 内容组合](../capabilities/composition.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.render_report-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 模板、块引用、带依据的论断、范围、渲染目标 `mode` 与格式 `format` |
| 成功产物 | 冻结草稿或正文、`claims_ref`、`claim_manifest_ref`、`viewer_ref`。正文模式另有 `body_ref` |
| 拒绝或降级 | 缺关键证据时退回补证。受限诊断须另行请求并核实排错权限 |
| 主模块和阶段 | [VIS-04](../capabilities/composition.md)，P0。消息正文与工单正文两个渲染目标随 P1 交付启用 |
| 输入的关键约束 → 返回 | 模板、受众、格式、内容模式 → 正式草稿、正文或受限说明 |
| 何时使用 | 四种模式互斥，见下表。正式草稿和正文都仍待核验 |

| `mode` | `format` | 必填与禁填 | 输出 |
| --- | --- | --- | --- |
| `report` | `markdown`、`html` | 必填 `component_refs`，`claims_ref` 与内联 `claims` 二选一 | `claims_ref`、`claim_manifest_ref` |
| `message_body` | `plain_text` | `claims_ref` 与内联 `claims` 二选一。可带 `links` 指定受控链接指向的产物。不接受组件 | `claims_ref`、`claim_manifest_ref`、`body_ref` |
| `ticket_body` | `plain_text` | 同上 | `claims_ref`、`claim_manifest_ref`、`body_ref` |
| `diagnostic` | `markdown`、`html` | 必填未通过的质量结论 `quality_ref`。不接受组件、论断和链接 | `diagnostic_ref`。没有论断清单 |

**内联论断的登记。** `claims` 每条必带 `claim_id`、`kind`、`text`、证据引用 `evidence_refs`（数值须有数据或分析记录，已触发预警的陈述还要有判定和事故依据）、证据位置 `evidence_locator` 和 `limitations`（可为空数组），可带 `value_binding` 与模板位置 `slot`。VIS-04 校验每条论断的引用可见、位置可解析、数值与原值一致、推断强度与证据类型相称，通过后登记论断集并在输出返回 `claims_ref`。缺任一要素返回 `CLAIM_UNSUPPORTED`。返回的 `claim_manifest_ref` 固定成品位置，直接交给 [`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence)。已有合格的 `claims_ref` 时直接传引用，与内联写法互斥。

**正文渲染。** 消息正文和工单正文只用模板已登记的句式。`text` 必须等于按 `slot` 和绑定重新渲染的结果，不一致返回 `CLAIM_UNSUPPORTED`，模板没有的 `slot` 返回 `TEMPLATE_MISMATCH`。传 `claims_ref` 复用报告的论断集时，只取其中的绑定填入模板句式。因此模型提交的自由文本进不了正文。`body_ref` 与本次输出的 `artifact_ref` 指向同一冻结产物，是 [`action.send_message`](../../action/contracts/README.md#send_message) 的 `body_ref` 和 [`action.create_ticket`](../../action/contracts/README.md#create_ticket) 的 `artifact_ref` 的公开来源。展示服务只生成正文，不选接收人，不建工单，不发消息。

<a id="create_dashboard"></a>

### `visualization.create_dashboard`

P1 v1 · 算 · [VIS-04 内容组合](../capabilities/composition.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.create_dashboard-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 组件引用、布局、筛选契约、刷新批次与预期受众 |
| 成功产物 | 看板定义版本 `definition_ref`、本次固定视图 `artifact_ref`、`batch_ref`、`claim_manifest_ref` 和 `viewer_ref`。`default_view_updated` 恒为 `false` |
| 拒绝或降级 | 筛选改变分母或组件不兼容时退回编排器 |
| 主模块和阶段 | [VIS-04](../capabilities/composition.md)，P1 |
| 输入的关键约束 → 返回 | 已有组件、布局、筛选契约、刷新批次 → 定义版本和冻结视图。本工具是 `compute`，只产出版本，不更新默认视图指针 |
| 何时使用 | [`report-generation`](../../../skills/README.md#S04) 组织看板。`filter_contract_ref` 是 `definition` 类引用，含允许字段、类型、枚举、组合和重算策略。批次用内联 `batch` 提交窗口、水位、快照和质量引用，VIS-04 登记后返回 `batch_ref`。已登记的批次直接传 `batch_ref`，两种写法互斥 |
| 默认视图由谁切换 | 读者默认看到哪一版属于发布。经 [`action.publish_report`](../../action/contracts/README.md#publish_report) 把视图 `artifact_ref` 发布到获准空间，操作结案后 VIS-06 订阅 `action.operation.settled`，校验批次顺序和头修订号，再更新默认视图指针并发布 `visualization.view.promoted`。未发布的视图只能凭 `viewer_ref` 由有权者预览 |

<a id="export"></a>

### `visualization.export`

P1 v1 · 算 · [VIS-05 文件适配与检查](../capabilities/export.md) · [工作包与用例](../../../roadmap/traceability.md#visualization.export-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 源版、`format`、模板版本、受众和下载目的 |
| 成功产物 | 已完成文件安全检查的 `xlsx` 或 `pptx` 引用，以及该文件自己的 `manifest_ref`、`claim_manifest_ref` 和 `viewer_ref` |
| 拒绝或降级 | 模板越权、含隐藏明细或不可验证时隔离，不能交付 |
| 主模块和阶段 | [VIS-05](../capabilities/export.md)，P1 |
| 输入的关键约束 → 返回 | 精确源版、目标格式、模板、受众与受信用途 → 新文件引用及冻结时的状态 |
| 何时使用 | 已有核准内容可直接调用。不把 `pptx`、`xlsx` 各建一个 Skill。文件较大时返回挂起结果 |

## 跨入口约束与错误处理

- **通用路径**　每个工具先经 [VIS-01](../capabilities/template-registry.md)、02。[VIS-03](../capabilities/components.md) 与 [VIS-04](../capabilities/composition.md) 的输出通过 [VIS-05](../capabilities/export.md) 检查后由 [VIS-06](../capabilities/artifact-access.md) 冻结。[VIS-05](../capabilities/export.md) 的办公文件路径复用原稿绑定，按成品重新核验。导出响应返回文件自己的 `manifest_ref` 与 `claim_manifest_ref`，来源、可见范围和限制随文件清单登记。
- **清单解析**　复核器按 `artifact_ref` 在受控登记中读取精确版本及其清单，核实内容摘要、用途与受众。图形的 `field_map_ref`、表格的 `cell_map_ref` 仅定位字段或单元格。图表、表格、报告、正文、看板视图和导出文件的输出都带 `claim_manifest_ref`，覆盖实际文字、位置、替代内容与证据，可直接送 [`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence)。诊断稿没有正式论断清单。
- **复核路径**　[`report-review`](../../../skills/README.md#S05) 复用 [`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation) 与 [`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence)，引用仍有效的独立检查。作者自检不能替代此路径。已确认的高风险缺项和 `BLOCK` 停止后续使用。
- **正文路径**　消息正文和工单正文由 `visualization.render_report` 的 `message_body`、`ticket_body` 模式生成，以模板和精确证据形成独立受控产物，不接受模型提交的自由文本。[`report-delivery`](../../../skills/README.md#S16) 核对报告与消息正文后提交具名交付流程，由流程内的受信步骤调用 [`action.send_message`](../../action/contracts/README.md#send_message) 或 [`action.publish_report`](../../action/contracts/README.md#publish_report)。工单走独立动作授权流程。展示工具不提交任何外部动作。
- **查看路径**　预览、下载和分页续读不是 MCP 工具。工具输出的 `viewer_ref` 交给受信查看器，由查看器实时鉴权后读取，见[管理接口](#admin)。`download_allowed` 在冻结时恒为 `false`，下载资格在查看器内按当前质量结论和授权判定。
- **错误处理**　`TEMPLATE_MISMATCH` 要求重新判断可用版本。`BINDING_MISMATCH`、`CLAIM_UNSUPPORTED` 退回补证。`CHART_UNSUPPORTED`、`BATCH_MISMATCH`、`CONTENT_UNSAFE` 分别要求更换图形、重新锁定批次、隔离产物。平台通用码隐含适用，目录不再列出。无权或引用失效按 `ACCESS_DENIED`、`REFERENCE_EXPIRED` 处理，输入的使用许可未通过返回 `QUALITY_BLOCKED`。超过行数、页数或字节上限返回 `BUDGET_EXCEEDED`，原 `RENDER_LIMIT` 并入此码。渲染依赖暂不可用返回 `TEMPORARILY_UNAVAILABLE`，原 `RENDER_UNAVAILABLE` 并入此码，只在平台剩余预算内重试。

<a id="refs"></a>

## 引用来源

每个引用类输入都在目录的 `refs` 中声明类别与来源。

| 字段 | 类别 | 来源 |
| --- | --- | --- |
| `template_ref` | `definition` | 登记类别 `visualization.template`。经 `platform.list_refs` 发现，缺省时由服务端选默认模板 |
| `filter_contract_ref` | `definition` | 登记类别 `visualization.filter_contract`，与模板同一治理流程 |
| `audience_ref` | `definition` | 登记类别 `platform.audience`，是 CP02 固定的受众快照版本 |
| `source_ref`、`totals_source_ref` | `result` | 数据集引用来自 `data.get_dataset` 等返回 `dataset_ref` 的工具，分析结果来自任一分析工具的 `analysis_ref`。两个字段名表示角色，YAML 里写作 `data.get_dataset#dataset_ref`、`analytics.trend#analysis_ref`、`analytics.attribution#analysis_ref` |
| `component_refs` | `result` | `create_chart`、`create_table` 输出的 `component_ref` |
| `claims_ref` | `result` | 本工具内联 `claims` 登记，或此前 `render_report` 的输出 |
| `quality_ref`（诊断模式） | `result` | 质量服务未通过的结论，来自 `quality.check_readiness`、`quality.validate_dataset` 或 `quality.validate_calculation`。取代旧的 `diagnostic_ref` 入参 |
| `batch_ref` | `result` | 本工具内联 `batch` 登记，或此前 `create_dashboard` 的输出 |
| `artifact_ref`（导出） | `result` | `render_report` 或 `create_dashboard` 的输出 |

<a id="admin"></a>

## 管理接口

管理接口由 `hi-api` 提供，不进入 MCP 目录，每次调用经 CP02 鉴权并写审计。

| 管理接口 | 使用人 | 作用 | 约束 |
| --- | --- | --- | --- |
| 受信查看器 `OpenViewer` | 有权查看该产物的读者、质量复核身份 | 凭 `viewer_ref` 打开授权页，完成预览、表格分页续读和下载申请 | 每次打开实时核对对象状态、策略代次、主体和有效质量记录，签发短期、限主体的访问凭据。分页游标绑定产物、主体、权限范围和排序，权限或版本变化返回 `CURSOR_INVALID`。下载另需有效质量结论和下载许可 |
| `GetArtifactStatus` | 同上 | 查询产物当前的质量结论、撤回与到期状态 | 首次冻结结果不能当作当前状态 |
| `SubmitTemplate`、`ReviewTemplate` | 模板维护者、业务负责人 | 提交和评审模板与筛选契约版本 | 内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本服务。生效状态读自 CP01 |
| `WithdrawArtifact` | 报告负责人、安全负责人 | 人工撤回某个产物版本或某位成员的访问 | 先停读，再发布 `visualization.artifact.withdrawn` |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 按 `erasure_ref` 处置本域的产物版本、清单、论断集、导出件和查看器缓存。受影响产物发布 `visualization.artifact.withdrawn` | 内部接口，由 VIS-06 实现，不由人直接调用。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [VIS-06 的本域执行](../capabilities/artifact-access.md#erasure) |

`viewer_ref` 不是地址，不含凭据，转发给无权的人没有用处。外部宿主不能凭它直接取字节。

<a id="events"></a>

## 事件

| 事件 | 何时发布 | 已知订阅方 |
| --- | --- | --- |
| `visualization.artifact.withdrawn` | 产物版本因证据失效、许可撤回、案例撤回、更正、到期或人工处置停止读取 | ACT-06、CP06、CP08 |
| `visualization.view.promoted` | 已发布的看板视图成为默认视图 | CP03 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `action.operation.settled` | ACT-05 | VIS-06 | 效果为 `REPORT_PUBLISHED` 且产物是看板视图时，校验批次顺序和头修订号，更新默认视图指针 | 事件标识。排序键 `operation_id` | 重试，超限入隔离转人工 | `visualization.view.promoted` |
| `analytics.record.invalidated` | ANA-06 | VIS-06 | 撤回绑定清单中含该分析记录的产物版本，停止预览、下载与新交付 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `data.dataset.state_changed` | DATA-05 | VIS-06 | 撤回绑定该数据集版本的产物版本 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `decision.recommendation.invalidated` | DEC-06 | VIS-06 | 撤回呈现该建议的产物版本 | 事件标识。排序键 `decision_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `knowledge.case.withdrawn` | KNOW-06 | VIS-06 | 撤回引用该案例文档的产物版本 | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `knowledge.edition.withdrawn` | KNOW-01 | VIS-06 | 撤回引用该文档版本的产物版本 | 事件标识。排序键 `document_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `memory.feedback.confirmed` | MEM-04 | VIS-06 | `feedback_kind` 为 `rendering` 时，撤回原产物版本并登记待更正项 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工 | `visualization.artifact.withdrawn` |
| `memory.case.withdrawn` | MEM-06 | VIS-06 | 撤回引用该案例的产物版本 | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `quality.attestation.issued` | QUALITY-06 | VIS-06 | 结论覆盖某个已冻结待核的产物版本及其受众时，把它转为可按授权预览 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工 | 无 |
| `quality.attestation.revoked` | QUALITY-06 | VIS-06 | 停止受影响产物版本的预览与下载，无有效替代结论的撤回 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `platform.definition.activated` | CP01 | VIS-01 | `owner_service` 为本服务时，把模板与筛选契约的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | VIS-01 | `owner_service` 为本服务时，把模板与筛选契约的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | VIS-01 | `owner_service` 为本服务或本域引用了该版本时，停止用该模板或筛选契约生成新产物，已产出的产物交 VIS-06 按撤销范围复核 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `platform.grant.revoked` | CP02 | VIS-06 | 使该主体或受众的访问凭据、查看器缓存与分页游标失效。受众整体失权的产物撤回 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `platform.resource.invalidated` | CP06 | VIS-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：产物版本撤回。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `visualization.artifact.withdrawn` |
| `platform.erasure.requested` | CP06 | VIS-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置产物版本、清单、论断集、导出件和查看器缓存 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `visualization.artifact.withdrawn` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="transitions"></a>

## 状态迁移入口

| 迁移 | 入口 |
| --- | --- |
| 无 → 已冻结待核 | 公开工具：五个计算工具之一 |
| 待核 → 可按授权预览 | 事件：质量服务对该版本和受众的结论 |
| 可预览 → 默认视图（仅看板视图） | 事件：`action.operation.settled` 且效果为 `REPORT_PUBLISHED` |
| 任一状态 → 已撤回 | 事件：上游失效、许可撤销、`memory.case.withdrawn`、`knowledge.case.withdrawn`、`knowledge.edition.withdrawn`。管理接口：`WithdrawArtifact` |
| 任一状态 → 已到期 | 计时器：到达失效期 |
| 模板与筛选契约的内容状态 | 管理接口：`SubmitTemplate`、`ReviewTemplate`。生效与退役由 CP01 发布流程完成 |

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
  "manifest_ref": "mf_paid_export_42",
  "claim_manifest_ref": "cm_paid_export_42",
  "template_ref": "daily_workbook@2",
  "viewer_ref": "viewer_paid_export_42",
  "format": "xlsx",
  "content_check": "PASS",
  "evidence_check": "PENDING",
  "download_allowed": false
}
```

`evidence_check: PENDING` 说明编排器仍在等待该文件的有效 `quality_ref`。它属于流程进度，质量结论只有 `PASS`、`WARN` 和 `BLOCK`。把 `artifact_ref` 与 `claim_manifest_ref` 一起交给 `quality.verify_evidence` 即可送独立复核。

重试同一内容生成任务时校验输入版本、格式、模板、用途及可见范围。相同条件下可以返回既有产物，再核实现时权限和时效。v1 一次导出只返回一个文件。超过约定的行数、页数或字节限制返回 `BUDGET_EXCEEDED`。例如工作簿上限为 50,000 行时，第 50,001 行不能悄悄丢弃。若业务同意分册，须先核准各册范围及完整性，再逐册生成与复核。

**消息正文请求与返回节选**　日报摘要由同一个工具生成，供交付清单引用。

```json
{
  "name": "visualization.render_report",
  "arguments": {
    "template_ref": "daily_summary@1",
    "audience_ref": "aud_ops_daily@7",
    "format": "plain_text",
    "mode": "message_body",
    "claims_ref": "claims_paid_daily_42@1",
    "links": [{"slot": "report_link", "artifact_ref": "rpt_paid_0608@1"}]
  }
}
```

```json
{
  "artifact_ref": "body_paid_daily@1",
  "body_ref": "body_paid_daily@1",
  "manifest_ref": "mf_paid_body_42",
  "template_ref": "daily_summary@1",
  "viewer_ref": "viewer_paid_body_42",
  "content_check": "PASS",
  "evidence_check": "PENDING",
  "download_allowed": false,
  "format": "plain_text",
  "mode": "message_body",
  "claims_ref": "claims_paid_daily_42@1",
  "claim_manifest_ref": "cm_paid_body_42"
}
```
