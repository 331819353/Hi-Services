# MEM-02　摘要与显式偏好

[文档首页](../../../README.md) / [全部服务](../../README.md) / [记忆与反馈服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/memory.yaml)

## 临时要求可以覆盖已保存的偏好吗？

区分单次输入、任务摘要和显式偏好，分别按白名单校验。按项目、主体和偏好键核查前版，保留来源和必要限制，按条件推进当前版本。

本次指令只影响当前使用。两位编辑者基于同一前版修改时只采纳一个更新，另一方读取获准的新版本再决定是否重提。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 内部入口与输入 | `StoreContext(kind, allowed_payload, expected_ref)`。许可不由调用方传入，由 `ResolveRetention` 判定 |
| 返回 | 一个不可覆盖的记录版本、当前指针和采用的 `permit_ref` |
| 关键约束 | 只接受白名单偏好或结构化任务摘要。用条件更新防止并发覆盖 |
| 核对记录 | [`mem_record`](../data-model.md#table-mem-record) · [`mem_current`](../data-model.md#table-mem-current) · [`mem_grant_binding`](../data-model.md#table-mem-grant-binding) |
| 协作模块 | [MEM-01 留存与复用许可](retention.md) · [MEM-03 召回与历史索引](recall.md) |
| 主责入口 | [`memory.save_context`](../contracts/README.md#save_context) |

## 记录类型与冲突处理

| 对象 | 内容与最小粒度 | 典型约束 |
| --- | --- | --- |
| 上下文 `memory_ref` | 一个项目的一项可复用任务摘要，包含问题、口径版本、时间和限制 | 同一项目内再利用也需校验现时访问权 |
| 偏好 | 一个用户、一个用途下的一个允许字段，例如摘要顺序和显示单位 | 仅限明确表达并经允许保存的字段，不推断群体偏好 |
| 历史分析索引 | 指向有保存许可的运行摘要、`analysis_ref` 和结论范围 | 按可知时间和权限返回，不遍历他人会话日志 |
| 反馈 `feedback_id` | 原运行、被纠正的版本与具体位置、反馈类型、原说法、建议、依据和处置状态 | 留下对原版的指向。用户意见优先进入核实流程 |
| 效果 `outcome_ref` | 方案、真实实施范围、观察事实、分析、可比性、成熟状态与缺口 | 相同效果目标可有多个观察期和修订，不以最后一条覆盖全史 |
| 候选 `case_ref` | 经过复核的事实、适用条件、限制、失败样本、授权和待发表版本 | 可在记忆中受限保存。共享要走独立发布程序 |

<a id="policy"></a>

## 可配置的保存与召回策略

### 一个项目的个人偏好

```yaml
policy_ref: project_memory@1
project_ref: pilot_stores@1
allowed_use: operations_review
owner_scope: self
allowed_preferences:
  summary_order: [conclusion_first, evidence_first]
  amount_display: [yuan, ten_thousand_yuan]
  chart_density: [compact, standard]
allow_task_fields: [task_kind, question, metric_ref, analysis_ref, limitations]
allow_external_host: false
allow_derived_case: false
allow_evaluation: false
max_retention_days: 90
max_items_per_page: 20
max_context_chars: 1600
delete_handler_ref: project_owner_requests@1
```

1. `save_context` 为 `autonomous`，调用方不提供 `permit_ref`。`ResolveRetention` 取组织、项目、主体、来源、宿主、用途与留存策略的交集，通过后签发许可并在输出返回，示例为 `grant_pref_08`。截止取申请、组织上限、项目关闭、许可到期、必要来源允许留存中的最早时间。示例从 6 月 9 日 10:00 请求留到 9 月 7 日 10:00，项目只开放到 7 月 9 日 10:00，实际最多 30 天。区间到达右端即不可用，读取不续期。
2. `task` 必须提供 `task_kind`、`question`、`limitations`。本策略只额外接受 `metric_ref` 和 `analysis_ref`，来源证明由外层必填的 `source_refs` 绑定。只允许摘要，不存完整聊天、明细、客户标识、凭据或无权附件。`preference` 限制为显式选择的枚举键及该键对应的枚举值，禁止将“永远跳过审批”或“不要显示风险”作为偏好。金额显示只影响展示换算，不修改账本单位。
3. 事务提交时再比许可和撤销代次、内容类型、前版与上限。许可系统与存储分离时，先核对[允许落盘的范围](retention.md#boundary)。没有合法保存依据时不写正文。索引状态 `PENDING` 只表示已获准登记、尚未完成索引。异步索引仅可引用当前允许版本。撤回期间禁止以旧授权重建可见指针。
4. 本次明确要求在许可内优先于已存偏好。若未给要求，先查当前项目和用途的显式值，再使用组织允许的安全默认值。用户本次指定元，原偏好万元保持不变。任何设置不得抹掉质量限制或改变业务事实。

<a id="boundary"></a>

## 首次创建、修改和请求重放

显式偏好的业务键是租户、主体、项目、用途及偏好字段。两项偏好应独立更新。任务摘要则以受信来源中的稳定任务身份分组，`task_kind` 和问题文本仅用于筛选，同一句提问可能来自不同业务任务。首次保存由服务分配稳定记录 ID 并绑定发起请求，修改时由前版引用反查该 ID 及归属。

1. 在当前授权边界内按工具与幂等键锁定写请求，先比较规范化载荷。相同键和内容取回原提交事实，不必重新满足首次创建条件。内容变更返回 `IDEMPOTENCY_CONFLICT`。已撤权时不得借此读回旧内容。
2. 对新请求，`expected_memory_ref=null` 只创建。已有相同偏好指针时返回 `VERSION_CONFLICT`。修改要求前版仍是当前引用且项目、用途、记录类型和字段未变。读不到前版时按许可拒绝，不暴露他人的版本。
3. 事务内追加版本并条件更新指针、写入结果和索引事件。异步更新仅接受当前代次，删除和撤回后不自动退回更早偏好。

甲乙两个客户端都基于 v2 修改金额单位。甲提交 v3 后丢失响应，重传原键只得到 v3。乙以另一键提交 v2 应冲突。另改“摘要顺序”不应被金额字段的版本变化误拒。

## 验收方法

偏好以万元显示，本次要求使用元。当前报告应显示元，之后查询偏好仍为万元。尝试保存“免审批”时不得产生新记录。

**关联检查**　[MX01](../acceptance.md#check-mx01) · [MX03](../acceptance.md#check-mx03)
