# 展示服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [展示服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/visualization.yaml)

<a id="model"></a>

## 一张图、一份报告与一份可交付文件

### 版本对象

| 对象 | 必要内容 | 变化如何处理 |
| --- | --- | --- |
| 展示约定 | 字段引用、类型、单位、显示精度、时区、类别顺序、空值原因、允许的图形 | 模板不兼容时拒绝，调用方可另选适用的表格模板，不能猜测单位 |
| 内容块 | 稳定块标识、标题和替代文本、数据或分析版本、行列选择、证据定位 | 图、表、段落可以复用。对来源重新鉴权 |
| 论断 | 句子标识、原文、类型、引用、支持的范围、假设和限制 | 数字、比较、推断、建议按各自标准审查 |
| 产物 `artifact_ref` | 类型、内容版本、父版本、模板、依赖、内容摘要、预期受众、敏感级别、到期时间 | 改标题、文字、图形、筛选、格式或内容受众形成新对象或版本 |
| 复核与访问 | 目标版本、质量记录、审核意见、访问政策、可下载范围 | 记录附着在内容外。撤销后可立即停止预览与下载 |

同一 `artifact_ref` 的字节和内容清单不可变。审核、撤回、失效等状态单独追加，避免“把报告检查结果写进被检查的报告”产生循环。质量状态和发送状态可在查看器周边呈现。需要嵌入审批章的文件必须按最终成品重新验证内容。

<a id="storage"></a>

## 模型与配置

### 先定义字段角色，再指定内容位置

| 逻辑类型 | 最少携带的信息 | 如何验证 |
| --- | --- | --- |
| `TemplateSpec` | 模板及版本、用途、格式、允许的指标类型、插槽及必填性、输出环境、格式化规范、布局和资源版本 | 按[版本目录](../../platform/capabilities/registry.md#registry)管理。禁用任意脚本、网络取数、用户公式和动态路径。缺少受众适配版时拒绝 |
| `SourceProjection` | 精确来源引用、口径和粒度、时区、输入快照、窗口、水位、角色到字段映射、有效质量记录 | 数据集按授权列和唯一行键定位，分析结果按版本化契约处理。模板可以更窄，不能扩大投影 |
| `BindingSet` | 每个绑定的稳定标识、来源、行键或结构化字段、原值与类型、单位、空值原因、精度、用途和许可范围 | 已核实的零、分母为零、未成熟、待补、无记录和受限分别编码。显示精度不改变原值 |
| `ClaimSet` | 论断标识、类型、原文或固定句式、分析引用、证据位置、值绑定、限制 | `render_report` 接受内联 `claims`，VIS-04 校验后登记并返回 `claims_ref`。已有合格引用时直接传 `claims_ref`，两种写法互斥。校验数字与证据路径、估计与限制语、建议与观察的分区。缺分析引用、证据位置或限制返回 `CLAIM_UNSUPPORTED` |
| `Component` | 组件引用、图形或表格类型、字段角色、排序、行键、轴及系列、文字摘要、可读替代表、证据位置表 | `field_map_ref` 记录系列与字段，`cell_map_ref` 记录单元格与行列来源。图形的 `summary_ref` 与正文应用相同的可见范围 |
| `Document / Body` | 标题与段落、组件、论断、位置、格式、链接目标、源稿或事件、可见敏感级别。正文是独立产物，`body_ref` 与其 `artifact_ref` 指向同一冻结版本 | 位置为稳定的段落、图形、表格单元格或文件页内坐标。一个绑定可在多处使用，每处都列入证据清单 |
| `View` | 看板定义、组件位置、筛选值域、兼容矩阵、允许的水位差、实际批次、快照及失效期 | `definition_ref` 固定布局与允许的字段，`artifact_ref` 固定本次视图。刷新产生新视图，改变筛选定义还须更新定义。`create_dashboard` 只产出这两个版本，不动默认视图指针 |
| `FilterContract` | 允许的筛选字段、类型、枚举、组合和重算策略 | `definition` 类引用 `filter_contract_ref`，登记类别 `visualization.filter_contract`，与模板一样经治理流程发布 |
| `Batch` | 业务窗口、水位、快照引用和质量引用 | `create_dashboard` 接受内联 `batch`，VIS-04 校验后登记并返回 `batch_ref`。后续刷新同一批次时直接传引用 |
| `Manifest` | 格式、版本与父版、内容摘要、模板及渲染器、受众、授权范围摘要、输入质量引用、依赖、位置、限制和失效期 | `manifest_ref` 指向全量内容清单，其中 `claim_manifest_ref` 绑定成品的论断、位置及输入证据，供 [`quality.verify_evidence`](../quality/contracts/README.md#verify_evidence) 读取。图表、表格、报告、正文、看板视图和导出文件的工具输出都直接返回 `claim_manifest_ref`，诊断稿没有。对本版的检查和批准另记，避免自引用 |

**绑定顺序**　先验证调用用途和受众，再读取允许投影。将模板插槽与来源字段按类型、单位、范围和时点匹配。核对声明值与原值，按原值决定方向，最后处理精度、负号、换行和本地化。不得按句中出现的数字去匹配“最接近”的证据。不同来源恰好都是 8% 时，也要能识别误绑。

## 领域存储和一致性

表名为逻辑名。所有主键、唯一键、关联键、检索索引以 `tenant_id` 开头，表内省略这个共同字段。

| 逻辑表 | 主键与唯一性 | 读取和更新约束 |
| --- | --- | --- |
| <a id="table-visualization-template"></a>`visualization_template`<br>[VIS-01](capabilities/template-registry.md) | 主键 `template_id, version`，同环境、逻辑名和生效范围内不得有重叠的活动版本 | 发布时固定内容摘要和渲染依赖。已提交的修订另起版本，撤销保留历史指向。每种产物类型、格式和受众类别登记一个默认模板，供调用方缺省 `template_ref` 时选用。筛选契约 `visualization.filter_contract` 按同样的键和规则存于本表的同族记录 |
| <a id="table-visualization-job"></a>`visualization_job`<br>[VIS-01](capabilities/template-registry.md) · [VIS-03](capabilities/components.md) · [VIS-05](capabilities/export.md) | 主键 `job_ref`，授权作用域内 `input_digest` 唯一。`run_id`、`step_id` 可选，只作关联 | 按状态和租约到期索引。摘要覆盖用途、调用主体和授权范围、受众、政策、来源、参数、模板、渲染依赖与批次。计算工具按规范化输入摘要去重，不使用 `IDEMPOTENCY_CONFLICT`。挂起的导出和大报告另在 CP03 有一条任务记录 |
| <a id="table-visualization-artifact"></a>`visualization_artifact`<br>[VIS-02](capabilities/evidence-binding.md) · [VIS-05](capabilities/export.md) · [VIS-06](capabilities/artifact-access.md) | 主键 `artifact_ref`，唯一 `artifact_id, revision` 和 `job_ref, output_role` | 记录类型、父版、内容摘要、清单位置、模板、受众、`viewer_ref`、冻结时间及失效期。按父版、清单依赖和受众反查变更影响。内联登记的论断集与批次各占一行，类型分别为 `claim_set` 与 `batch` |
| <a id="table-visualization-binding"></a>`visualization_binding`<br>[VIS-02](capabilities/evidence-binding.md) · [VIS-03](capabilities/components.md) · [VIS-04](capabilities/composition.md) | 主键 `artifact_ref, location_id, binding_id` | 按 `source_ref, field_ref` 和 `artifact_ref, claim_id` 索引。敏感值只留受控指针或受保护快照，日志不存正文与明细 |
| <a id="table-visualization-view"></a>`visualization_view`<br>[VIS-04](capabilities/composition.md) | 主键 `definition_ref, batch_ref, selection_digest, scope_digest`，`artifact_ref` 唯一 | 刷新批次、筛选及权限投影共同确定版本。每个范围的默认视图另记在 `visualization_head`，按定义、范围和选择唯一并检查修订号。该指针只由 VIS-06 在收到 `action.operation.settled` 且效果为 `REPORT_PUBLISHED` 时更新 |
| <a id="table-visualization-access-event"></a>`visualization_access_event`<br>[VIS-06](capabilities/artifact-access.md) | 主键 `artifact_ref, event_seq`，来源事件的处置按 `producer, event_id, artifact_ref, scope_digest, effect_type` 唯一 | 追加质量引用、撤销和访问决议。按对象和生效时间查，授权以平台当前决议为准 |

本服务订阅 `memory.case.withdrawn`、`knowledge.case.withdrawn`、`knowledge.edition.withdrawn`、`action.operation.settled` 以及质量结论、授权撤销和上游失效事件，完整清单见[订阅的事件](contracts/README.md#subscriptions)。事件接收按 `producer, event_id` 在租户内去重，撤回处置按受影响对象分别去重。处置进度经 CP06 的失效进度回报。接收记录持久化目标、代次、处理进度与完成状态，重放未完成事件时继续遍历。不能在首个对象处理完成时就标记整条事件完成。

组件、正文和文件各自有独立的产物行。清单可加密存为受控对象，内容摘要用于核验字节，不能单凭相同摘要跨租户或跨人共享。正式报告可以引用同一范围内的多个组件，禁止依赖环。删除按保留期、法定留存与来源政策执行，到期移除受控字节与缓存，审计仅保留获准的摘要和失效信息。
