# 知识服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [知识服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](knowledge.yaml) · [版本追踪](../../../roadmap/traceability.md#knowledge)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](knowledge.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#knowledge)

[search](#search) · [retrieve_document](#retrieve_document) · [get_business_context](#get_business_context) · [get_event_history](#get_event_history) · [publish_case](#publish_case) · [内部接口](#internal) · [管理接口](#admin) · [事件](#events) · [状态迁移入口](#transitions)

[`knowledge-lookup`](../../../skills/README.md#S12) 用于确认问题、时间、来源可信范围、冲突和证据充分性。已知原文编号只看其中一段时可直接读取。[`attribution-analysis`](../../../skills/README.md#S07) 根据差异定位可疑时间段，再请求事件与原文。[`report-review`](../../../skills/README.md#S05) 核查引用是否支持原句。[`case-curation`](../../../skills/README.md#S24) 在 P2 组织案例审核，正式发布独立授权。

目录按[契约目录 v0.2](../../../architecture/revision-v0.4.md#catalog)声明 `mode`、`execution`、`refs`、`error_catalog` 和 `events`。四个读工具为 `autonomous`，服务端逐次鉴权。`knowledge.publish_case` 影响共享对象，为 `managed`，只由托管任务中的受信步骤调用，必带 `idempotency_key`。五个工具都是 `sync`。分页统一用 `limit` 与 `cursor`。`source_refs` 是 `definition` 类引用，登记类别 `knowledge.source`，经 `platform.list_refs` 发现。

<a id="search"></a>

### `knowledge.search`

P1 v1 · 读 · [KNOW-03 可见候选检索](../capabilities/retrieval.md) · [工作包与用例](../../../roadmap/traceability.md#knowledge.search-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 问题、`kind`、主体对象、域、窗口、可知时点、来源和数量上限 |
| 产物与失败语义 | 排序候选、摘要、文档引用、匹配理由、覆盖与水位。无命中明确为未查到 |
| 使用场景及负责模块 | S12 输入问题和类型，[KNOW-03](../capabilities/retrieval.md) 给候选 |
| 主动停止与恢复 | `SCOPE_UNRESOLVED` 先明确对象。`INDEX_NOT_READY` 可查已核准的旧批次或等待 |

<a id="retrieve_document"></a>

### `knowledge.retrieve_document`

P1 v1 · 读 · [KNOW-04 引用解析](../capabilities/citations.md) · [工作包与用例](../../../roadmap/traceability.md#knowledge.retrieve_document-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 精确 `document_ref`、章节或 `citation_ref`、可知时点 `known_at`、上下文长度。`known_at` 缺省为调用时刻。做历史复核时填当时的时点，服务端只返回该时点已可知且现在仍获准的版本 |
| 产物与失败语义 | 授权原文、上下文、出处、适用时间和引用片段。缺版本时先解析候选，失效时不静默替换 |
| 使用场景及负责模块 | 已知精确文档和唯一片段选择器，[KNOW-04](../capabilities/citations.md) 取证。供 S05 复核 |
| 主动停止与恢复 | `CITATION_MISMATCH` 停用该证据。`CONTEXT_INCOMPLETE` 和 `SOURCE_UNVERIFIABLE` 转人工核对 |

<a id="get_business_context"></a>

### `knowledge.get_business_context`

P1 v1 · 读 · [KNOW-05 事实与事件](../capabilities/timeline.md) · [工作包与用例](../../../roadmap/traceability.md#knowledge.get_business_context-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 对象与业务时点、可知时点、要查的事实类别 |
| 产物与失败语义 | 适用背景、并列说法、依据与缺口。不能充当正式规则判定 |
| 使用场景及负责模块 | [KNOW-05](../capabilities/timeline.md) 查某一时点适用事实，供 S12 或 S07 的补充调查 |
| 主动停止与恢复 | 空事实不推断没有影响。冲突保留，`resolution` 取 `PENDING_OWNER_REVIEW`、`PARTIALLY_RESOLVED` 或 `RESOLVED`，部分裁决时 `open_scope_refs` 列出未裁决范围。通用码 `CURSOR_INVALID` 重新限域 |

<a id="get_event_history"></a>

### `knowledge.get_event_history`

P1 v1 · 读 · [KNOW-05 事实与事件](../capabilities/timeline.md) · [工作包与用例](../../../roadmap/traceability.md#knowledge.get_event_history-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 对象、事件类型、业务窗口、可知时点、是否含计划 |
| 产物与失败语义 | 依业务时间排列的事件、修订、覆盖、来源和冲突组。无记录不能推断无事件 |
| 使用场景及负责模块 | [KNOW-05](../capabilities/timeline.md) 按窗口返回配置、计划或观察，供 S12 组织时间线 |
| 主动停止与恢复 | `WINDOW_MISMATCH` 重新澄清时间，它是共享领域码，主人是分析服务。事件时间与配置比例不能直接进入效果估计 |

<a id="publish_case"></a>

### `knowledge.publish_case`

P2 v1 · 写 · [KNOW-06 案例发布与撤回](../capabilities/publication.md) · [工作包与用例](../../../roadmap/traceability.md#knowledge.publish_case-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 业务输入 | 被核验的 `case_ref`、审批 `approval_ref`、内容摘要、可见范围、有效期、幂等键。`case_ref` 来自 `memory.save_verified_case`。`approval_ref` 是 `authorization` 类引用，由企业审批系统签发、托管步骤登记 |
| 产物与失败语义 | 生成受治理的 `document_ref` 和发布记录，并发布 `knowledge.case.published`。`index_state` 取 `PENDING`、`SEARCHABLE`、`QUARANTINED`、`WITHDRAWN`、`EXPIRED`，按原幂等键重提返回当前状态。审批不匹配、撤回或过期即停止 |
| 使用场景及负责模块 | S24 准备材料并提交具名发布流程，流程取得独立批准后由受信步骤调用，[KNOW-06](../capabilities/publication.md) 登记。发布时经记忆服务的只读接口 `GetCaseCandidate` 读取候选 |
| 主动停止与恢复 | `CANDIDATE_INVALID`、`APPROVAL_INVALID` 停止。`APPROVAL_INVALID` 是共享领域码，主人是交付服务，原 `APPROVAL_MISMATCH` 并入此码。通用码 `REFERENCE_EXPIRED` 停止，`IDEMPOTENCY_CONFLICT` 核对原请求 |

## 跨入口约束与错误处理

平台通用码对所有工具隐含适用，目录的 `errors` 只列领域码。`ACCESS_DENIED`、`REFERENCE_UNAVAILABLE`、`CURSOR_INVALID` 与不可披露引用按[共同错误规则](../../../platform/contracts/README.md#errors)处理。配置阈值示例为每路最多 100 个召回候选、合并后最多 20 个片段深读，超过预算按页继续或停止并标注覆盖。需要完整时间线的任务不能将检索前 20 条当作全部事件，应走结构化事件索引逐页处理。

检索结果中的 `coverage.through` 只说明已确认的来源水位，截断、召回限制和原文核实各有独立依据。引用接口遇不可安全截取的必要上下文时使用 [`CONTEXT_INCOMPLETE`](../capabilities/citations.md#boundary)。案例登记成功也可能尚未可查，索引进度不能替代[当前发布资格](../capabilities/publication.md#boundary)。

<a id="internal"></a>

## 内部接口

| 接口 | 提供方与调用方 | 说明 |
| --- | --- | --- |
| `GetCaseCandidate` | 记忆服务 MEM-06 提供，KNOW-06 调用 | 只读。发布前和每次切换可查状态前读取候选状态、正文摘要、受众、截止和派生许可 |
| `ApplyErasure` | KNOW-06 提供，平台治理流程调用 | 处置本域的文档版本、索引、摘要和引用副本，向平台回报 |

依赖方向只有一个：知识服务依赖记忆服务。记忆服务不调用本服务。案例撤回经事件 `memory.case.withdrawn` 到达，本服务处理后经 CP06 的失效进度回报。

<a id="admin"></a>

## 管理接口

管理接口由 `hi-api` 提供，不进入 MCP 目录，每次调用经 CP02 鉴权并写审计。

| 管理接口 | 使用人 | 作用 | 约束 |
| --- | --- | --- | --- |
| `RegisterSource`、`ReviewSource` | 资料治理人 | 提交和评审来源合同版本 | 内容状态归本服务，生效状态读自 CP01。凭据只存在连接器 |
| `ResolveConflict` | 获准的资料负责人 | 对冲突组的全部或部分范围作出裁决 | 带冲突组预期修订号、适用范围、证据、生效和可知时点。追加裁决版本，不删原说法。发布 `knowledge.conflict.resolved` |
| `WithdrawEdition` | 资料治理人、案例负责人 | 人工撤回一个文档版本 | 带版本、原因、影响范围和预期代次。先停读，再发布事件 |
| `GetPublication` | 资料治理人 | 查询发布记录、索引状态和撤回处置进度 | 只读 |

<a id="events"></a>

## 事件

| 事件 | 何时发布 | 已知订阅方 |
| --- | --- | --- |
| `knowledge.case.published` | `publish_case` 登记成功 | 记忆服务把候选回写为 `PUBLISHED`。CP06 |
| `knowledge.case.withdrawn` | 已发布案例被撤回、到期或因许可撤销停用 | 记忆服务把候选回写为 `UNPUBLISHED`。VIS-06、CP06、CP08 |
| `knowledge.edition.withdrawn` | 一般文档版本因来源撤权或人工处置停用 | VIS-06、CP06 |
| `knowledge.conflict.resolved` | 冲突组被全部或部分裁决 | CP06、引用该冲突组的报告所属流程 |

本服务订阅 `memory.case.withdrawn` 和 CP02 的许可撤销事件。

<a id="transitions"></a>

## 状态迁移入口

| 对象与迁移 | 入口 |
| --- | --- |
| 发布：无 → `PENDING` | 公开工具 `knowledge.publish_case` |
| 发布：`PENDING` → `SEARCHABLE` 或 `QUARANTINED` | 事件：KNOW-02 建索引任务完成或失败。切换前重核候选与撤销状态 |
| 发布：`QUARANTINED` → `PENDING` | 管理接口触发重建，按原文档身份恢复 |
| 发布：任一 → `WITHDRAWN` | 事件 `memory.case.withdrawn`、CP02 许可撤销。管理接口 `WithdrawEdition`。内部接口 `ApplyErasure` |
| 发布：任一 → `EXPIRED` | 计时器：到达 `valid_until` |
| 冲突：无 → `PENDING_OWNER_REVIEW` | 事件：KNOW-05 在同步批次中检出相交范围的不一致说法 |
| 冲突：→ `PARTIALLY_RESOLVED`、`RESOLVED` | 管理接口 `ResolveConflict`。裁决覆盖全部相交范围时为 `RESOLVED`，否则为 `PARTIALLY_RESOLVED` 并列出 `open_scope_refs` |
| 冲突：`RESOLVED` → `PENDING_OWNER_REVIEW` | 事件：新修订与裁决结论再次不一致，冲突组追加修订 |
| 来源合同的内容状态 | 管理接口 `RegisterSource`、`ReviewSource`。生效与退役由 CP01 发布流程完成 |

## 业务调用与返回示例

`kind` 约定为 `document`（一般资料）、`methodology`（方法）或 `case`（已审核案例）。已有知识库的审核案例可在 P1 只读接入。P2 才从本平台的案例候选发起受控发布。相同资源按类型过滤可以共用检索，时间线问题需要事件修订与区间相交，不能用文档排序代替。

### 调用节选

下面的问题是“截至 6 月 9 日早会，前一天支付页有过哪些实际上线记录”。调用参数不允许客户端自报角色或扩大权限。

```json
{
  "name": "knowledge.get_event_history",
  "arguments": {
    "object_ref": "checkout_page",
    "event_types": ["release"],
    "window": {
      "start": "2026-06-08T00:00:00+08:00",
      "end_exclusive": "2026-06-09T00:00:00+08:00",
      "time_zone": "Asia/Shanghai"
    },
    "known_at": "2026-06-09T09:00:00+08:00",
    "include_planned": false
  }
}
```

```yaml
events:
  - source_event_ref: pay_rollout_0608@1
    event_kind: configuration
    effective_from: "2026-06-08T10:00:00+08:00"
    known_from: "2026-06-08T10:10:00+08:00"
    scope: {channel: A, client: mobile, configured_fraction: 0.20}
    document_ref: doc_pay_release@1
    citation_ref: cit_pay_release_1_row7
    conflict_group: pay_coverage_0608
conflicts:
  - group: pay_coverage_0608
    citation_refs: [cit_pay_release_1_row7, cit_pay_digest_1_p2]
    field: rollout_scope
    resolution: PENDING_OWNER_REVIEW
coverage:
  sources: [release_register, daily_brief]
  through: "2026-06-09T09:00:00+08:00"
limitations:
  - 配置记录不含真实曝光
  - 简报与发布台账对覆盖范围的陈述不一致
```

示例中 `release` 为发布事件大类，`configuration` 为配置生效子类。假定两项来源均可见且已同步到查询时点。若只有一方可见，不返回会暗示另一方存在的冲突组、引用、覆盖计数或标题，只说明可核实的范围。`source_event_ref` 是被描述的业务事件版本，平台投递“台账已更新”的 `event_id` 是另一种对象。事件到达两次不会多出第二次上线。第二版按照同一业务事件的新修订入库。
