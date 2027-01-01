# 规则服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](rule.yaml) · [版本追踪](../../../roadmap/traceability.md#rule)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](rule.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#rule)

[get](#get) · [validate](#validate) · [match](#match) · [evaluate](#evaluate) · [calculate_score](#calculate_score)

[完整 YAML 契约](rule.yaml)给出五项 v1 输入输出和样例，按[目录 v0.2](../../../architecture/revision-v0.4.md#catalog)登记 `mode`、`execution`、`refs`、领域错误码和事件。`arguments` 与 `result` 分别对应 MCP 业务入参和结构化结果。五个工具都是 `autonomous` 的读或计算操作，认证、运行预算和错误追踪由平台处理。输出里的 `run_id` 一律可选，直调由平台调用记录追踪。`rule.validate` 与 `rule.evaluate` 为 `async_capable`，批量超出同步期限时返回挂起结果，用 `platform.get_task` 取终态。

<a id="get"></a>

### `rule.get`

P1 v1 · 读 · [RUL-02 版本解析](../capabilities/version-selection.md) · [工作包与用例](../../../roadmap/traceability.md#rule.get-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 政策 ID、场景、适用时点、必要时指定历史版本或可知时刻 |
| 输出 | 政策版本、内容状态 `content_state`、读自 CP01 的生效状态 `release_state`、条件摘要、负责人、依赖事实清单、解释范围 |
| 必须拦截或转换的情况 | 版本空档、重叠无法裁决、敏感条款不可见，按权限解释或返回配置问题 |
| 调用场景 | 直接确认生效要求，或为 [`rule-validation`](../../../skills/README.md#S06)、[`alert-triage`](../../../skills/README.md#S15)、[`scenario-analysis`](../../../skills/README.md#S21) 获取前提 |
| 解释或停止条件 | 稳定政策 ID 按时点解析，精确引用可用于获准历史查阅。查到定义不保证可正式执行 |

<a id="validate"></a>

### `rule.validate`

P1 v1 · 算 · [RUL-06 试算、回放与差异报告](../capabilities/replay.md) · [工作包与用例](../../../roadmap/traceability.md#rule.validate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 候选版本或登记草案、对照版本、已登记的事实包 `facts_ref`、测试范围 |
| 输出 | 结构冲突、边界覆盖、差异矩阵、未定样本和证据 |
| 必须拦截或转换的情况 | 未获准草案、样本不可比、输入快照不同，停止出具可发布结论 |
| 调用场景 | [`rule-validation`](../../../skills/README.md#S06) 组织结构检查、边界试算和两版差异，调用 [RUL-01](../capabilities/compiler.md) 编译 |
| 解释或停止条件 | 验证无效、覆盖不全均不得发布。完整验证报告本身不具发布权 |

<a id="match"></a>

### `rule.match`

P1 v1 · 算 · [RUL-04 条款求值与裁决](../capabilities/evaluation.md) · [工作包与用例](../../../roadmap/traceability.md#rule.match-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 精确政策、场景、业务时点、获准对象范围，以及事实包 `facts_ref` 或内联 `fact_bindings`（二选一） |
| 输出 | `facts_ref`、候选条款、未满足条件及未知项，根据角色提供裁剪理由 |
| 必须拦截或转换的情况 | 仅靠命中不得认定资格，受限排除原因不得透露给外部调用者 |
| 调用场景 | 政策人员单独调查某项命中，检查未知和被覆盖候选 |
| 解释或停止条件 | 只返回授权范围内的条款线索，不能代表最终资格 |

<a id="evaluate"></a>

### `rule.evaluate`

P1 v1 · 算 · [RUL-04 条款求值与裁决](../capabilities/evaluation.md) · [工作包与用例](../../../roadmap/traceability.md#rule.evaluate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 精确政策、场景、业务时点、获准对象范围，事实包 `facts_ref` 或内联 `fact_bindings`（二选一），另含受信上下文允许的试算、重放或正式模式 |
| 输出 | `evaluation_ref`、`facts_ref`、状态、业务结果、最终条款、覆盖依据、证据和失效条件。按政策取约束时另有 `constraint_set_ref` |
| 必须拦截或转换的情况 | 不接受外部伪造的正式模式或审批。输入未知和冲突分别处理，拒绝覆盖历史判定 |
| 调用场景 | 直接询问资格、受信监控分级、[`strategy-optimization`](../../../skills/README.md#S22) 核对约束 |
| 解释或停止条件 | 单项读取状态、模式和业务值。批量按 `item_results_ref` 逐项取状态和业务值，不给全批单一结论。两种路径均须独立验证当前动作授权 |

<a id="calculate_score"></a>

### `rule.calculate_score`

P2 v1 · 算 · [RUL-05 评分与约束交付](../capabilities/scoring.md) · [工作包与用例](../../../roadmap/traceability.md#rule.calculate_score-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 固定评分卡版本、主体范围、业务时点，事实包 `facts_ref` 或内联 `fact_bindings`（二选一） |
| 输出 | `facts_ref`、分项映射、权重、未舍入总分、缺失理由和结果引用 |
| 必须拦截或转换的情况 | 特征版本不兼容、分值越界、权重非法或不满足缺失策略 |
| 调用场景 | 已明确评分卡和主体的直接计算，可供政策或风险专家引用 |
| 解释或停止条件 | 返回映射分数和权重贡献，预测概率或决策优化另行处理 |

## 跨入口约束与错误处理

**传输与服务端校验**　`rule.match` 的 `trace_ref` 指向可核验的条款输入、证据、真值和未求值原因。命中、不满足和未知三个集合不重叠。受限投影与求值短路都不能被下游误解为不存在该条件。`rule.evaluate` 的单项输入可用登记的 `program`（适用项目，如一次活动或一项制度）或 `scenario` 标明适用场景，两者互斥。批量时提供获准主体集合引用，结果以受限集合记录替代逐行传输。`evaluation_ref` 可索引每个分片的主体、条款、理由和输出。按政策直接取得约束时返回 `CONSTRAINTS` 和 `constraint_set_ref`。对具体候选的约束判定返回 `SATISFIED` 或 `VIOLATED`，并附理由。无论使用哪种入口，都不能将自动执行许可写入业务输出。

`rule.validate` 的 `VALID` 表示本次检查范围已完整执行且未发现违反定义的结果。数据确实未知仍可按政策产生 `UNKNOWN`。例如[领券试算](../architecture.md#case)中两版都可核实的 7 人有 2 人改变资格，另 1 人两版都未知。`matrix_ref` 按主体归入唯一的旧、新判定组合，`changed_count` 只计两边都已确定且业务值改变的对象，`unresolved_count` 计任一侧未确定的对象。关联规则判断异常或与必测预期不符时为 `INVALID`，缺分片或缺预期对照时为 `INCOMPLETE`。仅完整有效的 `COMPARE` 响应携带 `diff`。其他状态查 `diagnostics` 与获准的验证记录，不能将半份矩阵当成可用结论。

| 建议错误码 | 应对措施 |
| --- | --- |
| `ACCESS_DENIED`、`EVALUATION_MODE_MISMATCH` | 停止受限步骤，不能靠更换宿主或改填正式模式恢复 |
| `RULE_VERSION_UNAVAILABLE`、`CONTRACT_MISMATCH` | 核对日历、版本、单位、主体和事实字段。若重建依赖则开新分支。原 `FACT_CONTRACT_MISMATCH` 已并入平台通用码 `CONTRACT_MISMATCH` |
| `QUALITY_BLOCKED`、`REFERENCE_EXPIRED` | 返回可披露的缺项，重新核验原输入或申请有依据的新版本 |
| `BUDGET_EXCEEDED`、`EVALUATION_INCOMPLETE` | 保留批次身份，检查缺失分片与剩余预算。不能把局部结果发布为全量 |

本域拥有的领域码是 `RULE_VERSION_UNAVAILABLE`、`EVALUATION_MODE_MISMATCH` 和 `EVALUATION_INCOMPLETE`，登记在 YAML 的 `error_catalog`。其余为[平台通用码](../../../architecture/revision-v0.4.md#protocol)，对所有工具隐含适用，工具的 `errors` 不再重复列出。`rule.evaluate` 是落库的计算，按规范化输入摘要去重。输入完全相同返回原 `evaluation_ref`，任何输入变化都得到新判定，旧判定保留，因此不声明 `IDEMPOTENCY_CONFLICT`。

业务拒绝、样本不足、未知和并列冲突是可以成功返回的业务信息。字段组合、类型或互斥校验不通过时在求值前拒绝。即使输入通过 Schema，服务仍核验权限、引用、条款适用性、单位和时间先后。

<a id="refs"></a>

### 引用从哪里来

| 字段 | 类别 | 来源与登记 |
| --- | --- | --- |
| `rule_id`、`rule_ref`、`candidate_rule_ref`、`baseline_rule_ref` | `definition` | [`rule_version`](../data-model.md#table-rule-version)，类别 `rule.policy`。用 `platform.list_refs` 发现获准版本，或由 `rule.get` 按业务时点解析 |
| `scorecard_ref` | `definition` | 同一张版本表中的评分卡，类别 `rule.scorecard` |
| `facts_ref` | `result` | [RUL-03](../capabilities/fact-binding.md#owner) 登记的事实包。`rule.match`、`rule.evaluate`、`rule.calculate_score` 接受内联 `fact_bindings` 并在输出返回引用。`rule.validate` 只接受已登记的引用 |
| `subject_ref` | `context` | 事实包内的主体键，服务端按事实包范围和授权核对 |
| `subject_set_ref` | `result` | 数据或加工服务登记的主体集合数据集版本。来源工具输出的字段是 `dataset_ref`，YAML 里写作 `data.query#dataset_ref` 等 |
| `original_evaluation_ref` | `result` | 此前 `rule.evaluate` 返回的 `evaluation_ref`，字段名表示它在重放中的角色。重放类自引用在 YAML 里写作 `rule.evaluate#evaluation_ref` |

<a id="inline-facts"></a>

### 内联绑定事实

没有现成事实包时，调用方在首个消费工具里给出 `fact_bindings`。它只列已核实的来源引用和用途，不携带事实值。

```json
{
  "rule_ref": "stockout_high@1",
  "subject_ref": "pilot_stores@1",
  "scenario": "stockout_warning",
  "business_at": "2026-06-09T09:00:00+08:00",
  "mode": "SIMULATE",
  "fact_bindings": {
    "purpose": "operations_review",
    "sources": [
      {"role": "approved_comparison", "source_type": "ANALYSIS", "source_ref": "calc_stock_08"},
      {"role": "approved_counts", "source_type": "DATASET", "source_ref": "ds_stock_by_group@1", "fields": ["baseline_count", "current_count"]},
      {"role": "calculation_check", "source_type": "QUALITY", "source_ref": "qr_stock_calc_08"}
    ]
  }
}
```

服务端逐项鉴权，经 CP02 的 `CheckUse` 核对质量许可，按政策的输入契约解析角色，登记事实包并在输出中返回 `facts_ref`，本例为 `facts_stock_0608@1`。`source_type` 可取数据集、分析记录、质量记录、评分、检测结果和此前的判定。来源类别不被输入契约接受时返回 `CONTRACT_MISMATCH`。`facts_ref` 与 `fact_bindings` 同时出现或都缺失时在入口拒绝。

<a id="projections"></a>

### 同一用例的两个投影

公开工具 `rule.evaluate` 与内部接口 `EvaluateBatch` 是同一求值用例的两个投影，共用 RUL-02 到 RUL-04 的同一条代码路径、同一张判定表和同一套去重规则。差别只在入口。前者面向获准宿主，后者只给监控和决策的受信步骤，用于大批量主体和托管任务内的分片续跑。两者的结果都以 `evaluation_ref` 标识，可相互引用和重放。依赖方向与防环约束见[架构页](../architecture.md#dependency)。

<a id="admin"></a>

## 管理接口

以下入口由 `hi-api` 的受限管理接口提供，不进入 MCP 目录，依据见[人工处置入口](../../../architecture/revision-v0.4.md#product)。

| 接口 | 调用方 | 作用 |
| --- | --- | --- |
| `CompilePolicy` | 政策作者 | 提交候选定义和输入契约，取得编译摘要与诊断。内容状态进入 `DRAFT` |
| `SubmitForReview` | 政策作者 | 连同 `rule.validate` 的验证报告送审，内容状态进入 `IN_REVIEW`。批准由企业审批系统给出，通过后为 `APPROVED` |
| `ScheduleRelease`、`RevokeRelease` | 政策负责人 | 请求 CP01 按生效日历激活、停用或撤销。生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 由 CP01 持有，本域只追加日历修订并发布 `rule.definition.changed` |
| `ReplayEvaluation` | 受信复核人 | 按原判定重现或做带新版本的差异报告，不触发交付 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 RUL-04 实现，不由人直接调用。按 `erasure_ref` 处置本域的事实包、判定、约束集和验证报告中涉及的对象。受影响判定发布 `rule.evaluation.invalidated`。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [RUL-04 的本域执行](../capabilities/evaluation.md#erasure) |

托管流程等待人工补充事实或政策负责人裁决冲突时，用 `platform.resolve_task` 提交结论。它不能用来提供批准。

<a id="events"></a>

## 发布的事件

| 事件 | 发布模块 | 排序键 | 已知订阅方 |
| --- | --- | --- | --- |
| `rule.definition.changed` | RUL-02 | `rule_id` | MON-03、DEC-02 |
| `rule.evaluation.invalidated` | RUL-04 | `evaluation_ref` | MON-06、DEC-02、ACT-06、CP06 |

规则服务不订阅监控服务的事件，订阅的事件及处理见[订阅的事件](#subscriptions)。载荷结构见 [YAML 的 `events`](rule.yaml)。

<a id="subscriptions"></a>

## 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.record.invalidated` | ANA-06 | RUL-03 | 把绑定该 `analysis_ref` 的事实包置为失效，转交 RUL-04 处理依赖它的正式判定 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `rule.evaluation.invalidated` |
| `platform.definition.activated` | CP01 | RUL-02 | `owner_service` 为本服务时，把政策与评分卡的新版本加入本域的可选版本索引，生效状态仍读自 CP01，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `rule.definition.changed` |
| `platform.definition.retired` | CP01 | RUL-02 | `owner_service` 为本服务时，把政策与评分卡的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `rule.definition.changed` |
| `platform.definition.revoked` | CP01 | RUL-02 | `owner_service` 为本服务或本域引用了该版本时，修订生效日历，转交 RUL-04 使依据该版本的判定失效 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `rule.definition.changed`、`rule.evaluation.invalidated` |
| `platform.grant.revoked` | CP02 | RUL-04 | 把依据该授权取得事实的正式判定与约束集置为失效 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `rule.evaluation.invalidated` |
| `platform.resource.invalidated` | CP06 | RUL-03 | 按本域依赖清单找出由 `resource_ref` 派生的对象：事实包置为失效，转交 RUL-04。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `rule.evaluation.invalidated` |
| `platform.erasure.requested` | CP06 | RUL-04 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置事实包、判定、约束集和验证报告 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `rule.evaluation.invalidated` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

## 业务调用与返回示例

工具名、契约版本、政策版本和求值器版本分开登记。v1 契约明确金额单位、时间解释、可空项、状态与理由码。后续若增加调用方不认识的状态，旧调用方须停止自动推进，不能用默认允许兜底。

常规流程可直接调用 `rule.evaluate`，内部完成候选匹配。调查命中差异或解释被覆盖条款时再独立使用 `rule.match`。验证草案、发布政策和执行外部动作的权限分别管理。

### 客户 U01 的一次试算

示例使用允许查看单客试算结果的内部运营角色。已锁定 `facts_coupon_0716@1`，它由此前的内联绑定登记。受信上下文赋予试算权限，接口无权接收伪造身份、发布状态或正式授权。

```json
{
  "jsonrpc": "2.0",
  "id": 51,
  "method": "tools/call",
  "params": {
    "name": "rule.evaluate",
    "arguments": {
      "rule_ref": "coupon_repeat@2",
      "facts_ref": "facts_coupon_0716@1",
      "subject_ref": "U01",
      "program": "repeat_2026",
      "business_at": "2026-07-16T10:00:00+08:00",
      "mode": "SIMULATE"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 51,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "试算符合新版政策。上次领取距今 360 小时，已满足 168 小时的间隔。未发券。"}
    ],
    "structuredContent": {
      "run_id": "run_coupon_0716",
      "evaluation_ref": "eval_coupon_0716_u01_v2",
      "rule_ref": "coupon_repeat@2",
      "facts_ref": "facts_coupon_0716@1",
      "subject_ref": "U01",
      "mode": "SIMULATE",
      "status": "DECIDED",
      "outcome": "ALLOW",
      "matched_clauses": ["R40"],
      "overridden_clauses": [],
      "reason_codes": ["SEGMENT_AND_COOLDOWN_MET"],
      "elapsed_hours": 360,
      "minimum_hours": 168,
      "eligible_for_execution_review": false,
      "evidence_refs": ["qr_coupon_source_01", "qr_coupon_keys_01"]
    }
  }
}
```

`eligible_for_execution_review` 表示是否具备进入独立执行审查的前提。即使为真也不授予外部动作权限。服务端从可信运行上下文判定允许的模式，调用方的 `mode` 只能在此范围内选择。过期、撤销或失配的事实和授权会在复用时重新检查。

### 区分业务状态和工具错误

| 情况 | 返回与恢复方式 |
| --- | --- |
| 只有 U08 的领取信息未知 | 调用成功，`status=UNKNOWN`，`outcome=null`，保留缺失原因，重新取得事实后产生新判定 |
| 已绑定组合内的同优先级条款互相矛盾 | 调用成功，`status=CONFLICT`。冻结自动裁决，通知政策负责人 |
| 来源质量检查阻断 | 工作流停止相关判定。若绕过宿主直接请求，服务端返回 `QUALITY_BLOCKED` |
| 试算引用被传入正式执行 | 拒绝 `EVALUATION_MODE_MISMATCH`。必须重新获得适用的正式判定和审批 |
| 版本已撤销或事实不再新鲜 | 拒绝新动作，重新解析已批准版本和事实，留存前后依据 |
| 权限不足、输入结构无效或引擎失败 | 按协议或工具错误处理，提供可披露错误码及追踪标识。不得虚构“拒绝资格”的业务结论 |

工具失败采用 `isError: true`，业务判定成功时仍需检查 `status` 与 `mode`。高敏感场景中的理由和条款按受众裁剪，防止通过重复试探还原受限名单。

<a id="skills"></a>

## Skills、审批与运行边界

| 请求 | 建议入口 | 可验收交付物 |
| --- | --- | --- |
| “现在的冷却期是几天？” | 读取 `rule.get` | 已发布条件、生效日历与授权说明 |
| “为什么这位客户不能领？” | 查原判定，按需读取 `rule.get`、`rule.match` 或受控 `rule.evaluate` 重放 | 当时事实、命中、最终理由及原处理结果，区分发券失败与资格拒绝 |
| “30 天改成 7 天影响多少人？” | [`rule-validation`](../../../skills/README.md#S06) | 对照组、边界样本、政策冲突、差异矩阵和未定人群，仅试算 |
| “下降到哪个等级？” | [`alert-triage`](../../../skills/README.md#S15) 引用正式分级判定 | 质量、有效业务窗口、等级和通知建议 |
| “哪个预算方案合规且收益更高？” | [`scenario-analysis`](../../../skills/README.md#S21) 和 [`strategy-optimization`](../../../skills/README.md#S22) | 情景和可行性证据，无解时返回冲突及需确认的限制 |

**[`rule-validation`](../../../skills/README.md#S06) 的最小判断步骤**

1. 说明变更的政策、对象、用途、旧版和候选版本，冻结对照范围、时点与同一份事实包。若同时修改分层定义，应另做口径影响分析。
2. 用 `rule.validate` 检查配置和负例。运行覆盖低于、等于、高于门槛以及缺失、冲突和边界时间的反例。
3. 对同一批主体用两版 `rule.evaluate` 试算，必要时用 `rule.match` 解释被覆盖条件。总数不守恒、主体重叠或范围变化时停止比较。
4. 输出新增、流失、未定和成本敏感性，列出未覆盖情形、负责人和决策依据。只输出“已完成试算”，不自动发布或发券。

控制面应具备版本审批、回放、停用和审计能力，优先复用已有政策平台。审计保存必要的事实引用、判断时间、模式、版本、裁决路径和关联操作，避免扩散原始名单。分析、审核、发布和执行身份相互分离。被撤权的语义资产或个人事实不得因为已有判定引用而继续读取。
