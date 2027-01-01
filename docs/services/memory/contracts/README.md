# 记忆与反馈服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [记忆与反馈服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](memory.yaml) · [版本追踪](../../../roadmap/traceability.md#memory)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](memory.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#memory)

[save_context](#save_context) · [retrieve_context](#retrieve_context) · [get_analysis_history](#get_analysis_history) · [get_user_preference](#get_user_preference) · [record_feedback](#record_feedback) · [track_outcome](#track_outcome) · [save_verified_case](#save_verified_case) · [内部接口](#internal) · [管理接口](#admin) · [事件](#events) · [状态迁移入口](#transitions)

[`outcome-review`](../../../skills/README.md#S23) 核对真实实施、观察成熟度、可比较性和反事实，得出分层结论。[`case-curation`](../../../skills/README.md#S24) 核验证据、脱敏、归纳适用条件，组织团队审核。两者都可以拒绝沉淀不具备许可的材料。普通“记住我的显示偏好”和“记录这句话有误”可直接使用相应工具。

这些工具均在 P2 首发，目录按[契约目录 v0.2](../../../architecture/revision-v0.4.md#catalog)声明 `mode`、`execution`、`refs`、`error_catalog` 和 `events`。身份由平台核定，客户端给出业务范围不能代替授权。

| 工具 | 操作 | 模式 | 说明 |
| --- | --- | --- | --- |
| `retrieve_context`、`get_analysis_history`、`get_user_preference` | read | `autonomous` | 服务端逐次鉴权 |
| `save_context`、`record_feedback`、`track_outcome` | write | `autonomous` | 只写调用者本人范围。必带 `idempotency_key`。调用方不提供 `permit_ref` |
| `save_verified_case` | write | `managed` | 登记共享案例候选，影响共享对象。只由托管任务中的受信步骤调用 |

**留存许可由服务端判定。** 三个自主写工具不再接收 `permit_ref`。MEM-01 按已发布的留存策略、来源许可和当前身份判定，通过时在输出的 `permit_ref` 返回实际采用的许可，不通过时返回 `RETENTION_DENIED`。`RETENTION_DENIED` 是共享领域码，主人是本服务。更新已有对象要校验预期旧版，不符时返回平台通用码 `VERSION_CONFLICT`。分页统一用 `limit` 与 `cursor`。

<a id="save_context"></a>

### `memory.save_context`

P2 v1 · 写 · [MEM-02 摘要与显式偏好](../capabilities/context.md) · [工作包与用例](../../../roadmap/traceability.md#memory.save_context-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | `kind` 为任务摘要或白名单偏好、允许字段、来源、用途和期望的到期时间 |
| 产物 | `memory_ref`、实际保存范围、采用的 `permit_ref`、截止和版本 |
| 关键失败与退出 | 含禁存内容、未获准或期限不明时拒绝。偏好更新只覆盖选定用途 |
| 使用人和模块 | 个人或项目用户，[MEM-02](../capabilities/context.md) 写一条偏好或摘要 |
| 异常或降级 | `RETENTION_DENIED` 或 `CONTENT_NOT_ALLOWED` 不保存。`VERSION_CONFLICT` 先核对前版 |

<a id="retrieve_context"></a>

### `memory.retrieve_context`

P2 v1 · 读 · [MEM-03 召回与历史索引](../capabilities/recall.md) · [工作包与用例](../../../roadmap/traceability.md#memory.retrieve_context-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 当前项目、任务类型、问题、允许复用目的与时间限制 |
| 产物 | 获授权摘要、时间和来源状态。`source_status` 与历史查询共用 `VERIFIED`、`SUPERSEDED`、`HISTORICAL_ONLY` 三个取值，后两种必带限制语且不返回 `analysis_ref` |
| 关键失败与退出 | 无记录返回空。不从会话日志扩充 |
| 使用人和模块 | 获准宿主，[MEM-03](../capabilities/recall.md) 查任务线索 |
| 异常或降级 | `CURSOR_INVALID` 重新按许可分页。无记录用本次信息继续 |

<a id="get_analysis_history"></a>

### `memory.get_analysis_history`

P2 v1 · 读 · [MEM-03 召回与历史索引](../capabilities/recall.md) · [工作包与用例](../../../roadmap/traceability.md#memory.get_analysis_history-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 业务对象、域、可见时间、方法或运行条件、页大小 |
| 产物 | 按权限过滤的历史分析清单、状态和有效引用 |
| 关键失败与退出 | 不能由他人的运行号枚举历史，失效结果不作为当前依据 |
| 使用人和模块 | 项目人员，[MEM-03](../capabilities/recall.md) 查已获复用许可的结果索引 |
| 异常或降级 | 通用码 `REFERENCE_UNAVAILABLE` 不能借旧运行取回受限样本。`CURSOR_INVALID` 重新按许可分页 |

<a id="get_user_preference"></a>

### `memory.get_user_preference`

P2 v1 · 读 · [MEM-03 召回与历史索引](../capabilities/recall.md) · [工作包与用例](../../../roadmap/traceability.md#memory.get_user_preference-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 当前主体允许读取的用途与字段 |
| 产物 | 生效的显式偏好、来源版本和期限 |
| 关键失败与退出 | 未设置时用本次要求或安全默认值，不能猜测 |
| 使用人和模块 | 本人，[MEM-03](../capabilities/recall.md) 只读当前允许字段 |
| 异常或降级 | 无设置使用本次要求或合规默认值，不从历史推断新偏好 |

<a id="record_feedback"></a>

### `memory.record_feedback`

P2 v1 · 写 · [MEM-04 反馈与处置](../capabilities/feedback.md) · [工作包与用例](../../../roadmap/traceability.md#memory.record_feedback-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 运行号、目标对象与位置、反馈类型、建议、依据。补证或申请复审时带 `related_feedback_id` 指向本人此前的受理号 |
| 产物 | `feedback_id`、当前状态、采用的 `permit_ref`。已处置时另有 `disposition_ref`，已更正时另有 `correction_ref` |
| 关键失败与退出 | 目标不清先澄清。重复反馈去重，意见冲突分别记载 |
| 使用人和模块 | 复核者，[MEM-04](../capabilities/feedback.md) 将意见与原版绑定 |
| 异常或降级 | `TARGET_MISMATCH` 要求确认版本或位置。成功仅表示受理。提交人按原幂等键重提即可查到当前状态，状态由处理人经[管理接口](#admin)推进 |

<a id="track_outcome"></a>

### `memory.track_outcome`

P2 v1 · 写 · [MEM-05 措施复盘](../capabilities/outcome.md) · [工作包与用例](../../../roadmap/traceability.md#memory.track_outcome-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | `choice_ref`、`decision_ref` 或 `measure_ref` 三选一，执行状况 `execution_status`，操作清单 `operation_ids`（可为空数组），回执、已确认范围、观察窗、分析记录与核验结果 |
| 产物 | `outcome_ref`、执行结论 `execution`、已确认项目、未评估项、后续条件和采用的 `permit_ref` |
| 关键失败与退出 | 缺生效事实时只允许登记执行未决或失败，不能填实绩。观察未满不得写成熟效果 |
| 使用人和模块 | S23，[MEM-05](../capabilities/outcome.md) 对齐选择、实际范围、观察与效果 |
| 异常或降级 | `EVIDENCE_MISMATCH` 表示证据不属该对象。证据相符但未到期可得到待观察状态 |

| `execution_status` | 含义 | `operation_ids` | 可登记的目标 |
| --- | --- | --- | --- |
| `NOT_SUBMITTED` | 已有选择或建议，尚未提交任何操作 | 必须为空 | 只有 `execution`，输出 `execution: NOT_SUBMITTED` |
| `DECLINED` | 已决定不执行 | 必须为空 | 只有 `execution`，输出 `execution: DECLINED` |
| `PLATFORM` | 经平台操作执行 | 至少一项，至多 20 项 | 四种目标都可以。输出为 `PENDING`、`FAILED`、`PARTIAL` 或 `CONFIRMED` |
| `OFF_PLATFORM_MANUAL` | 在平台外由人工执行 | 必须为空，另必填 `manual_evidence_refs` | 四种目标都可以。输出 `execution: MANUAL_REPORTED`，表示没有平台回执 |

标识复盘对象时优先用 `choice_ref`，它是业务方登记的选择。只有建议、尚无选择时用 `decision_ref`。工单排查这类非决策措施用 `measure_ref`。`confirmed_scope_ref` 是 `result` 类引用，调用人不能手填实际范围。单个操作时取 [`action.get_task_status`](../../action/contracts/README.md#get_task_status) 返回的已确认生效范围。多个操作要归并时，先登记 `execution` 目标，取它输出的 `confirmed_scope_ref`。经平台执行的观察、效果和财务目标必填它。平台外人工执行时可缺省，范围由服务端从 `manual_evidence_refs` 核对后登记并在输出返回。未提交和决定不执行时不得携带。一项选择拆成多个操作时，把它们全部列入 `operation_ids`，服务端经交付服务的只读接口逐项核对归属。

<a id="save_verified_case"></a>

### `memory.save_verified_case`

P2 v1 · 写 · [MEM-06 候选与撤回](../capabilities/case-governance.md) · [工作包与用例](../../../roadmap/traceability.md#memory.save_verified_case-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 复盘记录 `outcome_ref`、原始证据、复核人证明 `verification_ref`、派生许可、脱敏稿和拟复用范围。脱敏稿用内联 `sanitized_draft` 提交，MEM-06 登记后返回 `sanitized_draft_ref`，已登记时直接传引用 |
| 产物 | `case_ref`、`sanitized_draft_ref` 及候选状态。`state` 取 `PENDING_PUBLICATION_REVIEW`、`PUBLISHED`、`UNPUBLISHED`、`REJECTED`、`WITHDRAWN`、`EXPIRED`，`published` 仅在 `PUBLISHED` 时为真。按原幂等键重提返回当前状态 |
| 关键失败与退出 | 未核实、来源限制冲突或主体自报审批时拒绝。成功也不产生共享条目 |
| 使用人和模块 | 托管的案例整理流程中的受信步骤。S24 准备材料并提交流程，[MEM-06](../capabilities/case-governance.md) 登记有证据、经脱敏的候选。`verification_ref` 与 `derivation_permit_ref` 是 `authorization` 类引用，模型和宿主不能填写 |
| 异常或降级 | `VERIFICATION_INVALID` 或 `DERIVATION_DENIED` 停止。未发布的候选不能在知识检索出现 |

## 跨入口约束与错误处理

平台通用码对所有工具隐含适用，遵循[公共契约](../../../platform/contracts/README.md#errors)，目录的 `errors` 不再列出。`ACCESS_DENIED`、`IDEMPOTENCY_CONFLICT`、`VERSION_CONFLICT`、`REFERENCE_UNAVAILABLE` 和 `CURSOR_INVALID` 都属此类。历史任务标识是受核验的资源。复盘请求列出的操作与回执由服务端比对关联事实。缺回执只能核对操作状态，不能接收调用者填报的生效金额。跨任务记录不可用时，业务对账和查询仍由原服务负责。

<a id="internal"></a>

## 内部接口

| 接口 | 提供方与调用方 | 输入要点 | 输出要点 |
| --- | --- | --- | --- |
| `ResolveRetention` | MEM-01 提供。本服务的写入与读取入口调用 | 主体、项目、用途、来源集合、期望期限 | 可保存字段、`permit_ref`、实际截止，或拒绝原因 |
| `GetCaseCandidate` | MEM-06 提供，只读。KNOW-06 在 `knowledge.publish_case` 中调用 | `case_ref`、期望的正文摘要 | 候选状态、正文引用、受众、截止、派生许可是否仍有效 |
| `ApplyErasure` | MEM-06 提供。平台治理流程调用 | 平台受理的请求号、主体或对象范围、失效代次 | 本域逐项处置结果，含已止用、待清理、已清理、隔离保留及依据。见 [MEM-06 的本域执行](../capabilities/case-governance.md#deletion) |

知识服务依赖记忆服务，方向只有这一个。记忆服务不调用知识服务、展示服务和 CP08。案例的发布与撤下经事件回写，撤回经事件传播。

<a id="admin"></a>

## 管理接口

管理接口由 `hi-api` 提供，不进入 MCP 目录，每次调用经 CP02 鉴权并写审计。

| 管理接口 | 使用人 | 作用 | 约束 |
| --- | --- | --- | --- |
| `ListFeedback`、`GetFeedback` | 反馈处理人、原对象责任人 | 查询待办与单条反馈的处置链 | 提交人的联系方式和受限证据按权限裁剪 |
| `ClaimFeedback` | 反馈处理人 | 领取一条反馈，进入 `VERIFYING` | 带预期行版本 |
| `RecordAssessment` | 原对象责任人、复核人 | 登记核实结论，进入 `NEEDS_EVIDENCE`、`CONFIRMED` 或 `NOT_CONFIRMED` | 带复算依据和预期行版本。`CONFIRMED` 时发布 `memory.feedback.confirmed` |
| `RecordRemediation` | 原对象责任人 | 登记原领域产生的更正版本，进入 `REMEDIATED` | 更正引用经 CP06 核对确为原对象的替代版本 |
| `CloseFeedback` | 复核人 | 核对处置、可披露理由和未决项后关闭 | 关闭人不能是核实结论的登记人 |
| `ResolveOutcomeConflict` | 复盘责任人 | 两份互相冲突的复盘候选并存时裁定当前版本 | 两份候选都保留 |
| `RecordCaseVerification` | 独立复核人 | 登记对候选正文与证据的事实复核，产生 `verification_ref` | 复核人不能是候选作者 |
| `RejectCase`、`WithdrawCase` | 资料治理人、案例负责人 | 审核退回候选，或撤回候选及其发布 | `WithdrawCase` 先止用，再发布 `memory.case.withdrawn` |
| `SubmitRetentionPolicy`、`ReviewRetentionPolicy` | 治理负责人 | 提交和评审留存策略版本 | 内容状态归本服务，生效状态读自 CP01 |

**删除与撤回的受理不在本服务。** 用户查看保存项、撤回许可或申请删除的入口是平台治理流程。平台受理、校验主体并分发，本服务只实现本域的 `ApplyErasure` 并回报。撤销和删除的各阶段见[撤销、修正与删除](../capabilities/case-governance.md#deletion)。业务选案、澄清这类等待中任务的人工结论经 `platform.resolve_task`，它不用于本页的处置。

<a id="events"></a>

## 事件

| 事件 | 何时发布 | 已知订阅方与后续 |
| --- | --- | --- |
| `memory.feedback.confirmed` | 责任人经 `RecordAssessment` 确认一条异议成立 | SEMANTIC-01、DATA-01、PROCESSING-01、ANA-06、VIS-06、CP06、CP08 |
| `memory.case.withdrawn` | 候选经 `WithdrawCase`、`ApplyErasure`、`platform.grant.revoked` 或到期计时器进入 `WITHDRAWN` 或 `EXPIRED` | KNOW-06、VIS-06、CP06、CP08 |

本服务订阅 `knowledge.case.published` 与 `knowledge.case.withdrawn` 只用来回写候选状态。全部订阅及处理见[订阅的事件](#subscriptions)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.record.invalidated` | ANA-06 | MEM-06 | 来源集合命中该分析记录的案例候选暂停复用，无替代依据的撤回 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `memory.case.withdrawn` |
| `decision.recommendation.invalidated` | DEC-06 | MEM-05 | 把以该建议为对象的复盘记录标为依据失效，不再给出增量结论 | 事件标识。排序键 `decision_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `decision.choice.recorded` | DEC-06 | MEM-05 | 登记或替换措施复盘的跟踪对象。被替代的选择其复盘记录标为已替代 | 事件标识。排序键 `choice_scope_key` | 重试，超限入隔离转人工 | 无 |
| `knowledge.case.published` | KNOW-06 | MEM-06 | 把候选回写为 `PUBLISHED`，保存 `publication_ref` | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工 | 无 |
| `knowledge.case.withdrawn` | KNOW-06 | MEM-06 | 把候选的发布状态回写为 `UNPUBLISHED`。不因此再次撤回候选 | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工 | 无 |
| `quality.attestation.revoked` | QUALITY-06 | MEM-06 | 事实复核引用该结论的案例候选暂停复用，无替代依据的撤回 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `memory.case.withdrawn` |
| `platform.definition.revoked` | CP01 | MEM-06 | 复用范围引用该受众版本或来源引用该方法版本的案例候选暂停复用 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `memory.case.withdrawn` |
| `platform.grant.revoked` | CP02 | MEM-01 | 提高 `mem_grant_binding` 的失效代次，切断该许可名下记录的读取与后续写入 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `platform.grant.revoked` | CP02 | MEM-06 | 派生许可被撤销的案例候选进入 `WITHDRAWN` | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `memory.case.withdrawn` |
| `platform.resource.invalidated` | CP06 | MEM-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：案例候选暂停复用或撤回。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `memory.case.withdrawn` |
| `platform.erasure.requested` | CP06 | MEM-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置上下文、偏好、历史索引、反馈、复盘与案例候选 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `memory.case.withdrawn` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="transitions"></a>

## 状态迁移入口

| 对象与迁移 | 入口 |
| --- | --- |
| 反馈：无 → `RECEIVED` | 公开工具 `memory.record_feedback` |
| 反馈：`RECEIVED` → `VERIFYING` | 管理接口 `ClaimFeedback` |
| 反馈：`VERIFYING` → `NEEDS_EVIDENCE`、`CONFIRMED`、`NOT_CONFIRMED` | 管理接口 `RecordAssessment` |
| 反馈：`NEEDS_EVIDENCE` → `VERIFYING` | 公开工具 `memory.record_feedback` 带 `related_feedback_id` 补证 |
| 反馈：`CONFIRMED` → `REMEDIATED` | 管理接口 `RecordRemediation` |
| 反馈：`NOT_CONFIRMED`、`REMEDIATED` → `CLOSED` | 管理接口 `CloseFeedback` |
| 反馈：`CLOSED` 之后的复审 | 公开工具 `memory.record_feedback` 带 `related_feedback_id`，建立新受理并关联，历史处置不变 |
| 候选：无 → `PENDING_PUBLICATION_REVIEW` | 公开工具 `memory.save_verified_case` |
| 候选：→ `PUBLISHED` | 事件 `knowledge.case.published` |
| 候选：`PUBLISHED` → `UNPUBLISHED` | 事件 `knowledge.case.withdrawn`，原因不是候选撤回 |
| 候选：→ `REJECTED` | 管理接口 `RejectCase` |
| 候选：→ `WITHDRAWN` | 管理接口 `WithdrawCase`。内部接口 `ApplyErasure`。事件：`platform.grant.revoked`、`platform.definition.revoked`、`platform.resource.invalidated`、`analytics.record.invalidated`、`quality.attestation.revoked` |
| 候选：→ `EXPIRED` | 计时器：到达 `expires_at` |
| 记忆记录：到期或撤销 | 计时器、`ApplyErasure`、`platform.grant.revoked`。读取入口每次回查，不等清理完成 |
| 复盘：新修订 | 公开工具 `memory.track_outcome` 带预期前版。冲突裁定经管理接口 `ResolveOutcomeConflict` |

查询反馈或候选的当前状态有两条路。提交人按原幂等键重提同一请求，得到当前 `state`。处理人用管理接口。

## 复盘对象与记录要求

上下文、偏好和历史查询返回可解释的来源类别与期限。偏好写入使用 `save_context` 的受限类型，不开放任意字段写入。撤销和删除的受理入口是平台治理流程，本服务经 `ApplyErasure` 执行本域处置，见[撤销、修正与删除](../capabilities/case-governance.md#deletion)。这样不必给所有宿主开放跨账户的记忆管理权限。

### 复盘记录节选

```yaml
outcome_ref: out_budget_aug@1
choice_ref: choice_budget_aug@1
execution_status: PLATFORM
operation_ids: [op_budget_aug_01]
receipt_refs: [rcpt_budget_aug_applied_01]
analysis_ref: an_budget_aug_observed@1
period:
  start: "2026-08-01T00:00:00+08:00"
  end_exclusive: "2026-09-01T00:00:00+08:00"
  time_zone: Asia/Shanghai
execution: CONFIRMED
confirmed_scope_ref: scope_budget_aug_sf@1
confirmed_effect_ref: rcpt_budget_aug_applied_01
observed:
  currency: CNY
  approved_limit_minor: 8000000
  applied_limit_minor: 8000000
  settled_spend_minor: 7800000
  utilization: 0.975
  attributed_first_paid_customers: 1210
impact:
  incremental_customers: null
  incremental_customers_reason: no_valid_counterfactual
  contribution_30d: null
  contribution_30d_reason: missing_mature_finance_evidence
  incremental_roi: null
  incremental_roi_reason: missing_incremental_and_finance_evidence
eligibility:
  scope: acquisition_review_team
  permitted_purposes: [campaign_review]
  reuse_for_evaluation: false
  publish_allowed: false
```

额度使用率用**实际生效范围内的结算消耗 ÷ 该范围生效额度**。本例双渠道全额配置，获批与生效额度相同。若仅搜索生效，实际消耗 49,000 元，则为 49,000 ÷ 50,000 = 98%，另披露另一渠道未实施。生效范围未明时不能计算整体使用率。

这里只展示可读的业务字段。`execution` 与契约输出用同一组取值。交付账本里的操作状态 `SUCCEEDED` 和效果 `APPLIED` 留在原账本，经回执引用追溯，不复制进复盘。金额用最小货币单位的整数，字段以 `_minor` 结尾并带 `currency`。真实记录还应带结算台账与支付快照、渠道去重规则、质量凭据、许可版本和期限。未识别项用空值加原因。该示例许可仅限投放复盘，**不能直接拿这条记录发布案例**。[MEM-06 候选与撤回](../capabilities/case-governance.md)的共享路径以另行取得派生许可、生成授权范围内的候选并完成批准为前提。

**执行与观察**　[复盘映射表](../capabilities/outcome.md#boundary)定义未执行、单操作、多操作和多分项的判定。执行端的真实状态保留在原账本，复盘只说明本次目标是否有可用证据。未决时先提交 `execution` 目标。已核实范围与分析证据齐备后，再按相应目标登记独立观察。

### 并发、重复与失败

- 同一反馈被移动端和网页重提，按受理标识、主体、目标版本和内容校验。相同键同内容返回原记录，变化内容必须重新提交或显式修订。
- 两人同时修订同一复盘，后提交者若基于旧版则返回冲突，先查看差异再合并。确认执行、补齐财务和纠正客户数分别保留证据，不允许迟到事件覆盖新结论。
- 写入超时后由平台按原键核查结果。索引更新失败时保存事实与可检索状态分开，不能承诺其他用户已能找到。长期记忆不可用时当前分析仍可按当次信息继续。
- 读取接口重查授权、有效期和来源状态。写入和删除并发时先阻断读取，再清查已派生内容，禁止旧任务把已撤回的摘要重新写入。
