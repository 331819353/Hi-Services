# 记忆与反馈服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [记忆与反馈服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](memory.yaml) · [版本追踪](../../../roadmap/traceability.md#memory)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](memory.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#memory)

[save_context](#save_context) · [retrieve_context](#retrieve_context) · [get_analysis_history](#get_analysis_history) · [get_user_preference](#get_user_preference) · [record_feedback](#record_feedback) · [track_outcome](#track_outcome) · [save_verified_case](#save_verified_case)

[`outcome-review`](../../../skills/README.md#S23) 核对真实实施、观察成熟度、可比较性和反事实，得出分层结论。[`case-curation`](../../../skills/README.md#S24) 核验证据、脱敏、归纳适用条件，组织团队审核。两者都可以拒绝沉淀不具备许可的材料。普通“记住我的显示偏好”和“记录这句话有误”可直接使用相应工具。

这些工具均在 P2 首发。身份由平台核定，客户端给出业务范围不能代替授权。写操作带业务幂等键和对应许可依据，更新已有对象要校验预期旧版。

<a id="save_context"></a>

### `memory.save_context`

P2 v1 · 写 · [MEM-02 摘要与显式偏好](../capabilities/context.md) · [工作包与用例](../../../roadmap/traceability.md#memory.save_context-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | `kind` 为任务摘要或白名单偏好、允许字段、来源、用途、许可和到期时间 |
| 产物 | `memory_ref`、实际保存范围、截止和版本 |
| 关键失败与退出 | 含禁存内容、未获准或期限不明时拒绝。偏好更新只覆盖选定用途 |
| 使用人和模块 | 个人或项目用户，[MEM-02](../capabilities/context.md) 写一条偏好或摘要 |
| 异常或降级 | `RETENTION_DENIED` 或 `CONTENT_NOT_ALLOWED` 不保存。`VERSION_CONFLICT` 先核对前版 |

<a id="retrieve_context"></a>

### `memory.retrieve_context`

P2 v1 · 读 · [MEM-03 召回与历史索引](../capabilities/recall.md) · [工作包与用例](../../../roadmap/traceability.md#memory.retrieve_context-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 当前项目、任务类型、问题、允许复用目的与时间限制 |
| 产物 | 获授权摘要、时间和来源状态 |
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
| 异常或降级 | `REFERENCE_UNAVAILABLE` 不能借旧运行取回受限样本 |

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
| 业务输入 | 运行号、目标对象与位置、反馈类型、建议、依据 |
| 产物 | `feedback_id` 和受理状态 |
| 关键失败与退出 | 目标不清先澄清。重复反馈去重，意见冲突分别记载 |
| 使用人和模块 | 复核者，[MEM-04](../capabilities/feedback.md) 将意见与原版绑定 |
| 异常或降级 | `TARGET_MISMATCH` 要求确认版本或位置。成功仅表示受理 |

<a id="track_outcome"></a>

### `memory.track_outcome`

P2 v1 · 写 · [MEM-05 措施复盘](../capabilities/outcome.md) · [工作包与用例](../../../roadmap/traceability.md#memory.track_outcome-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 决策、操作、回执、实际范围、观察窗、分析记录与核验结果 |
| 产物 | `outcome_ref`、已确认项目、未评估项和后续条件 |
| 关键失败与退出 | 缺生效事实时只允许登记执行未决或失败，不能填实绩。观察未满不得写成熟效果 |
| 使用人和模块 | S23，[MEM-05](../capabilities/outcome.md) 对齐审批、实际范围、观察与效果 |
| 异常或降级 | `EVIDENCE_MISMATCH` 表示证据不属该对象。证据相符但未到期可得到待观察状态 |

<a id="save_verified_case"></a>

### `memory.save_verified_case`

P2 v1 · 写 · [MEM-06 候选与撤回](../capabilities/case-governance.md) · [工作包与用例](../../../roadmap/traceability.md#memory.save_verified_case-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 复盘记录、原始证据、核验、复核人证明、脱敏稿和拟复用范围 |
| 产物 | `case_ref` 及候选状态 |
| 关键失败与退出 | 未核实、来源限制冲突或主体自报审批时拒绝。成功也不产生共享条目 |
| 使用人和模块 | S24，[MEM-06](../capabilities/case-governance.md) 登记有证据、经脱敏的候选 |
| 异常或降级 | `VERIFICATION_INVALID` 或 `DERIVATION_DENIED` 停止。未发布的候选不能在知识检索出现 |

## 跨入口约束与错误处理

`ACCESS_DENIED` 与 `IDEMPOTENCY_CONFLICT` 遵循[公共契约](../../../platform/contracts/README.md#errors)。历史任务标识是受核验的资源。复盘请求同时指定原操作与回执，服务须比对关联事实。缺回执只能核对操作状态，不能接收调用者填报的生效金额。跨任务记录不可用时，业务对账和查询仍由原服务负责。

## 复盘对象与记录要求

上下文、偏好和历史查询返回可解释的来源类别与期限。偏好写入使用 `save_context` 的受限类型，不开放任意字段写入。撤销和删除通过平台的受理流程执行，见[撤销、修正与删除](../capabilities/case-governance.md#deletion)。这样不必给所有宿主开放跨账户的记忆管理权限。

### 复盘记录节选

```yaml
outcome_ref: out_budget_aug@1
decision_ref: dec_budget_aug@1
operation_id: op_budget_aug_01
receipt_refs: [rcpt_budget_aug_applied_01]
analysis_ref: an_budget_aug_observed@1
period:
  start: "2026-08-01T00:00:00+08:00"
  end_exclusive: "2026-09-01T00:00:00+08:00"
  time_zone: Asia/Shanghai
execution:
  status: SUCCEEDED
  confirmed_effect: APPLIED
  channels: [S, F]
observed:
  currency: CNY
  amount_unit: fen
  approved_limit: 8000000
  applied_limit: 8000000
  settled_spend: 7800000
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

这里只展示可读的业务字段。真实记录还应带结算台账与支付快照、渠道去重规则、质量凭据、许可版本和期限。未识别项用空值加原因。该示例许可仅限投放复盘，**不能直接拿这条记录发布案例**。[MEM-06 候选与撤回](../capabilities/case-governance.md)的共享路径以另行取得派生许可、生成授权范围内的候选并完成批准为前提。

**执行与观察**　[复盘映射表](../capabilities/outcome.md#boundary)定义单操作和多分项的判定。执行端的真实状态保留在原账本，复盘只说明本次目标是否有可用证据。未决时先提交 `execution` 目标。已核实范围与分析证据齐备后，再按相应目标登记独立观察。

### 并发、重复与失败

- 同一反馈被移动端和网页重提，按受理标识、主体、目标版本和内容校验。相同键同内容返回原记录，变化内容必须重新提交或显式修订。
- 两人同时修订同一复盘，后提交者若基于旧版则返回冲突，先查看差异再合并。确认执行、补齐财务和纠正客户数分别保留证据，不允许迟到事件覆盖新结论。
- 写入超时后由平台按原键核查结果。索引更新失败时保存事实与可检索状态分开，不能承诺其他用户已能找到。长期记忆不可用时当前分析仍可按当次信息继续。
- 读取接口重查授权、有效期和来源状态。写入和删除并发时先阻断读取，再清查已派生内容，禁止旧任务把已撤回的摘要重新写入。
