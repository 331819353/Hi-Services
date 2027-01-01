# 记忆与反馈服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [记忆与反馈服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/memory.yaml)

<a id="objects"></a>

## 保存什么，以及为什么可以保存

### 公共记录

| 维度 | 最小字段与约束 |
| --- | --- |
| 所有者与归属 | 租户、主体、本人或获授权团队、项目与业务域。身份由可信会话提供 |
| 来源与用途 | 来源运行号、来源引用和版本、摘要类型、许可依据、允许的用途、准许的接入方与保留上限 |
| 内容与证据 | 最小必要摘要、证据引用、适用业务时间和人群、证据状态、限制、脱敏要求 |
| 版本与时间 | 记录版本、创建时间、可知时间、上版关系、失效时间、复核日期、撤销或删除状态 |
| 可见与衍生 | 读者范围、是否可派生、团队共享与评测许可、依赖关系、删除回执和例外责任人 |

默认不收集完整会话、明细行、原始客户标识、访问凭据、未授权附件或私密推断。证据引用过期后，摘要不自动升级为独立证据。确需长期保存的基准或快照须另在数据与治理流程申请。

<a id="storage"></a>

## 逻辑表、版本和查询路径

各键和索引默认带 `tenant_id`。授权与审批的权威依据保留在原平台。这里保存受限引用、实际决定、失效代次和许可下的必要内容。敏感数据分区隔离，读取与删除按主体或项目可定位。

| 表 | 键和字段 | 约束、索引及冲突处理 |
| --- | --- | --- |
| <a id="table-mem-grant-binding"></a>`mem_grant_binding`<br>[MEM-01](capabilities/retention.md) · [MEM-02](capabilities/context.md) · [MEM-06](capabilities/case-governance.md) | `permit_ref`，许可版本、留存策略版本、主体或项目、来源集合、允许用途、复用和派生范围、到期、失效代次 | 本人范围的写入由 MEM-01 按留存策略判定后签发，调用方不提供，工具输出返回采用的 `permit_ref`。派生许可经平台治理流程签发。按主体、项目、来源及截止反查，授权变更先阻止使用。无法核实时按无许可处理 |
| <a id="table-mem-record"></a>`mem_record`<br>[MEM-02](capabilities/context.md) · [MEM-03](capabilities/recall.md) | `memory_ref`，稳定记录、版本、类型、项目、受限摘要或偏好、来源、许可、创建及可知时间、到期、状态 | 稳定记录和版本唯一。按归属、用途、类型、到期和可知时点查询 |
| <a id="table-mem-current"></a>`mem_current`<br>[MEM-02](capabilities/context.md) · [MEM-03](capabilities/recall.md) | 主体、项目、用途、记录种类和业务键，当前引用与行版本 | 一项偏好一个字段一条当前指针。首次写只可创建，已有则必须匹配预期前版 |
| <a id="table-mem-history-entry"></a>`mem_history_entry`<br>[MEM-03](capabilities/recall.md) | 记录版本、历史运行及分析引用、业务对象、方法版本、证据状态、时间、来源关系 | 仅为获准的记录建索引。按项目、对象、时间、稳定 ID 分页 |
| <a id="table-mem-feedback"></a>`mem_feedback`<br>[MEM-04](capabilities/feedback.md) | 受理号、受限核查任务引用、主体、原运行、目标版本、位置、反馈类型、原说法引用、建议、证据、关联受理号、处理人、状态、行版本 | 受理请求键与正文摘要防重。相反意见不覆盖。按目标、类型和待处理时长查询。七个状态的推进入口见[状态迁移入口](contracts/README.md#transitions) |
| <a id="table-mem-disposition"></a>`mem_disposition`<br>[MEM-04](capabilities/feedback.md) | 受理号、事件序号、核实、处理、复核人、更正版本引用、关闭依据 | 顺序只增，重复事件防重。核实成立时同一事务写入待投的 `memory.feedback.confirmed`。关闭后补证走关联复核记录 |
| <a id="table-mem-outcome"></a>`mem_outcome`<br>[MEM-05](capabilities/outcome.md) | `outcome_ref`，`choice_ref`、`decision_ref` 或措施，执行状况，操作集合（可为空），已确认范围、观察类型、周期、方法、上一版、证据清单、许可 | 同业务对象、操作集合、实际分项、观察窗、评价目标和修订唯一。变更比较预期前版。未提交、决定不执行和平台外人工执行都有记录 |
| <a id="table-mem-finding"></a>`mem_finding`<br>[MEM-05](capabilities/outcome.md) | 复盘版本、分项和评价项目，状态、原因、来源、可显示值、单位、成熟时点 | 同一版本的评价项标识唯一，实施明细随受限结果引用保存。保持未识别、未成熟和真实零的区别 |
| <a id="table-mem-case-candidate"></a>`mem_case_candidate`<br>[MEM-06](capabilities/case-governance.md) | `case_ref`，来源集合、派生许可、脱敏正文引用及摘要、事实复核、适用与排除条件、事故分组键、拟受众、截止、状态 | 仅同版候选可提交审核。任何正文或范围变更派生新版。状态为 `PENDING_PUBLICATION_REVIEW`、`PUBLISHED`、`UNPUBLISHED`、`REJECTED`、`WITHDRAWN`、`EXPIRED`，发布与撤下由订阅知识服务的事件回写。撤回时同一事务写入待投的 `memory.case.withdrawn` |
| <a id="table-mem-erasure-item"></a>`mem_erasure_item`<br>[MEM-01](capabilities/retention.md) · [MEM-06](capabilities/case-governance.md) | 平台治理流程的撤回或删除请求号、本域目标、位置、失效代次、状态、例外依据、确认时间 | 只登记本域对象，由 `ApplyErasure` 写入并向平台回报。其他服务的副本由各自的 `ApplyErasure` 和 CP06 的失效进度负责。按请求、目标版本、副本位置和处置代次唯一。按未确认项、到期和例外复查日查询 |

留存策略（示例 `project_memory@1`）是 `definition` 类对象，登记类别 `memory.retention_policy`，经治理流程发布，生效状态读自 CP01。

通用写入记录按租户、受信发起方、授权作用域、操作和请求键唯一，另存规范化载荷摘要校验冲突。摘要不参与唯一键，避免同键异文被当成新请求。受理原子写入受限记录、依赖与待投事件，索引异步更新。请求超时先按原键查状态。若授权已撤销，允许核查处置状态的受信人员也不能据此重看原正文。
