# 质量服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [质量服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/quality.yaml)

<a id="model"></a>

## 质量记录、阈值与可用性

### 记录必须回答的六个问题

| 问题 | 核心信息 |
| --- | --- |
| 查了什么 | 目标类型和确切引用、实际快照、上游版本、受影响的字段、分区、结论或文件位置 |
| 按什么要求查 | 检查集与版本、口径版本、方法、预期来源、阈值、单位、风险等级、适用时区和窗口 |
| 为谁、做什么 | 租户、任务目的、使用环节、适用受众或可见范围、所需委托和执行身份依据 |
| 得到什么 | 预期值、实际值、差额、样本覆盖、逐项严重度、总体结论、限制、责任人和下一步 |
| 证据在哪里 | 独立控制总量、基准清单、抽样说明、复算方法、上游检查引用、受限诊断和人工复核记录 |
| 何时有效 | 观测与检查时间、信息可见截止、有效上限、撤销或替代关系、触发复核的条件 |

`quality_ref` 指向一次不可变检查。复核新建记录并说明替代范围。撤销、到期及失效通过关联状态表达，不覆盖旧观测。数据集或报告记录里查询到的 `quality_refs` 便于定位，**这些记录与当前对象、用途及时间是否匹配，由消费入口经 CP02 `CheckUse` 校验**，CP02 通过只读接口 `GetAttestation` 读取权威状态。只凭一个历史 `PASS` 或非空数组不能放行。

<a id="storage"></a>

## 检查记录和存储一致性

### 逻辑表

所有主键、唯一约束和索引均前置 `tenant_id`。托管任务中的核验运行及其观测、提交另记[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，直调只有 `call_id`，下表省略。对象引用指确切内容版本。涉及客户、库存、政策条款或小组别的诊断只能由获准身份读取。

| 逻辑表 | 逻辑主键、内容 | 约束和访问索引 |
| --- | --- | --- |
| <a id="table-quality-requirement"></a>`quality_requirement`<br>[QUALITY-01](capabilities/requirements.md) | `requirement_ref`，检查集标识、版本、适用对象、定义、用途、阶段、最低标准、有效期和批准记录 | `(requirement_id, version)` 唯一。按作用域、生效区间查已激活版本。另存每个对象类型与用途下允许选用的检查集集合和缺省项。在 CP01 登记为类别 `quality.requirement` |
| <a id="table-quality-alignment"></a><a id="table-quality-tolerance"></a>`quality_alignment`、`quality_tolerance`<br>[QUALITY-04](capabilities/reconciliation.md) | `alignment_ref` 与 `tolerance_ref`。对齐规则含可比的口径版本、归属期、键映射、截止和币种。容差含比较基准、绝对与相对容差、单位、币种和批准人 | `(id, version)` 唯一，版本不可变。在 CP01 登记为类别 `quality.alignment`、`quality.tolerance`，供 `platform.list_refs` 发现。容差只能在检查集允许的范围内选用 |
| <a id="table-quality-check-spec"></a>`quality_check_spec`<br>[QUALITY-01](capabilities/requirements.md) | `(requirement_ref, check_id)`，检查类型、字段、独立基准、单位、计算精度、容差、严重度、失败方式 | 不允许同一版本隐藏必需项。按基准引用、方法版本及依赖反查 |
| <a id="table-quality-run"></a>`quality_run`<br>[QUALITY-02](capabilities/readiness.md) · [QUALITY-04](capabilities/reconciliation.md) | `check_run_ref`，目标、计划摘要、实际采用的检查集版本、用途与受众、执行代次、租约、状态和截止 | `(调用者范围, 目标版本, 检查集, 用途, 受众, 计划摘要)` 唯一。按状态及租约找待恢复检查。状态见[状态与迁移入口](#states) |
| <a id="table-quality-observation"></a>`quality_observation`<br>[QUALITY-02](capabilities/readiness.md) · [QUALITY-03](capabilities/dataset-validation.md) · [QUALITY-04](capabilities/reconciliation.md) | `(check_run_ref, shard_id, attempt_id, requirement_ref, check_id, scope_key)`，预期与实测、差额、采样框、证据和异常 | 主键防止重复计算计数。范围分片明确，完整性核验时不得遗漏或重复合并 |
| <a id="table-quality-record"></a>`quality_record`<br>[QUALITY-03](capabilities/dataset-validation.md) · [QUALITY-05](capabilities/evidence-review.md) · [QUALITY-06](capabilities/validity.md) | `quality_ref`，目标版本、检查集、用途、范围、受众、结果、未核验项、核验与失效上限、责任人和限制 | 每个成功检查运行最多一条最终记录。按目标、用途、受众、检查集和时间检索，这也是工具复用和 `GetAttestation` 的查找键。不允许覆盖历史记录 |
| <a id="table-quality-dependency"></a>`quality_dependency`<br>[QUALITY-03](capabilities/dataset-validation.md) · [QUALITY-04](capabilities/reconciliation.md) · [QUALITY-05](capabilities/evidence-review.md) · [QUALITY-06](capabilities/validity.md) | `(quality_ref, upstream_ref, role, scope_key)`，记录输入、基准、上游检查和产物范围 | 反向索引 `(upstream_ref, scope_key)`。禁止把本记录列为自身输入，版本依赖须可终止 |
| <a id="table-quality-claim"></a>`quality_claim`<br>[QUALITY-05](capabilities/evidence-review.md) | `(quality_ref, claim_id, location_id)`，主张、绑定字段、证据、可见性和核验依据 | 同一主张可出现在多个位置。按产物位置核查未登记内容，检查结果放在产物外部 |
| <a id="table-quality-validity"></a>`quality_validity`<br>[QUALITY-06](capabilities/validity.md) | `(quality_ref, revision)`，范围、撤销或替代原因、来源事件、登记与生效时间 | `(quality_ref, producer, source_event_id, scope_key)` 唯一。以修订号和生效时间确定适用状态，乱序通知不得恢复旧记录 |

`quality_run` 另存所需检查集及版本、分片清单、覆盖摘要与冻结依赖代次。每个分片按 `(check_run_ref, shard_id)` 条件采用一次尝试，采用记录绑定范围和摘要。变更范围或基准要重开检查运行。`quality_validity` 关联替代记录、被替代范围和来源代次，允许同一目标不同分片有不同的有效状态。详见[部分替代](capabilities/validity.md#boundary)。

### 写入与并发复核

- 生成检查计划时固定对象版本、适用策略和上游的有效修订。开始前登记运行、必需项清单与各项预期覆盖。允许不同分片并行，领取租约后按相同版本和检查参数计算。
- 分片可重试。只合并已确认的单一尝试。重叠键集不能把分片去重数直接相加。全量键检查需按同一键稳定分区或在受控环境全局核对。
- 形成结论前复读依赖版本和有效状态。若正好发生撤销或替代，隔离原尝试的结果，重新选择适用依据。最终记录、依赖边、有效修订号、受限证据索引和发布事件在同一事务提交。
- 复核后遇到上游更正，在原记录上追加有效性修订并沿依赖传播。交付入口执行前再读权威状态，不能只等待异步缓存更新。无法确认时保持暂停。
- 结果正文、观察值与历史判定不覆盖。证据到期后按合规要求删除或脱敏，保留允许的审计摘要，并明确哪些结论已无法完整复现。

<a id="states"></a>

## 状态与迁移入口

每条迁移的触发入口只能是公开工具、管理接口、事件或计时器。管理接口见[契约页](contracts/README.md#admin)。

### 检查运行 `quality_run`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `PLANNED` | 五个公开质量工具之一。没有可复用的有效结论时登记运行、必需项清单和冻结的依赖代次 |
| `PLANNED` → `RUNNING` | 同一次工具调用，领取租约后开始各分片 |
| `RUNNING` → `RECORDED` | 同一次工具调用或恢复计时器。最终记录、依赖边、首条有效性修订和签发事件同事务提交 |
| `RUNNING` → `FAILED` | 同一次工具调用。一项都没能证实，或依赖在形成结论前被撤销。工具返回对应错误，不产生结论 |
| `PLANNED`、`RUNNING` → `CANCELLED` | 公开工具 `platform.cancel_task`，或管理接口 `CancelCheckRun` |
| `RUNNING` → `RUNNING` | 恢复计时器，租约到期后由新的执行代次接手未采用的分片 |

`RECORDED`、`FAILED`、`CANCELLED` 是终态。`RECORDED` 对应恰好一条 `quality_record`，结论可以是 `PASS`、`WARN` 或 `BLOCK`。

### 结论的有效性 `quality_validity`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `VALID` | 检查运行进入 `RECORDED` 的同一事务 |
| `VALID` → `EXPIRED` | 计时器，到达 `valid_until` |
| `VALID` → `REVOKED` | 事件 `data.dataset.state_changed`、`data.asset.schema_changed`、`semantic.definition.changed`、`processing.package.revoked`、`platform.definition.revoked` 命中记录的依赖。或管理接口 `RevokeAttestation` |
| `VALID` → `SUPERSEDED` | 公开质量工具对同一目标和范围签发了新记录。或管理接口 `RecordManualReview` |

状态按范围分片记录，同一条结论的不同分片可以处于不同状态。三个非 `VALID` 状态都是终态，**没有反向迁移**。恢复可用只能靠新记录，迟到的旧修订不能把状态改回 `VALID`。每次离开 `VALID` 都追加一条修订并发布 `quality.attestation.revoked`，载荷的 `to_state` 指明去向。`GetAttestation` 只返回 `VALID` 的范围。
