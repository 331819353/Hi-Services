# 质量服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [质量服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](quality.yaml) · [版本追踪](../../../roadmap/traceability.md#quality)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](quality.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#quality)

[check_readiness](#check_readiness) · [validate_dataset](#validate_dataset) · [validate_calculation](#validate_calculation) · [verify_evidence](#verify_evidence) · [reconcile_metrics](#reconcile_metrics) · [目录声明](#catalog-v02) · [请求、签发与强制](#gate) · [事件](#events) · [内部接口](#internal) · [管理接口](#admin)

[质量工具目录](../../../roadmap/traceability.md#quality)保留五个算类工具，都是 `autonomous`，在首个生产激活前按 [R4](../../../architecture/revision-v0.4.md#closure) 就地修订 v1。执行主体、租户、用途、交付风险和受众从受信上下文取得，检查集合和最低标准由服务端按对象与用途选取。**质量工具只签发结论，不负责强制。** 强制只在消费入口由服务端调用 CP02 `CheckUse` 完成。请求只指定获准的目标、必要约束和可选诊断范围。不能接受调用者自填“已通过”、任意 SQL、凭据或自由降低标准的参数。

<a id="check_readiness"></a>

### `quality.check_readiness`

P0 v1 · 算 · [QUALITY-02 来源就绪](../capabilities/readiness.md) · [工作包与用例](../../../roadmap/traceability.md#quality.check_readiness-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 实际 `snapshot_ref`、业务窗口 `business_dates` 或 `window_ref`、时区。`requirement_ref` 可选 |
| 输出及独立验收 | 分项水位、分区、完整性证据和总判定。时效与完整性即使共享一次读取也要分别出结果 |
| 调用方 | [`metric-query`](../../../skills/README.md#S01)、[`alert-triage`](../../../skills/README.md#S15) 按清单请求，也可直调。同一快照、用途和时效内已有结论时直接复用 |
| 成功调用返回什么 | 同快照的水位、分区覆盖和其他必需项。时效与覆盖不得合并成一个布尔值。范围用通用的 `scope.dimensions` 表达，缺口用 `missing[].members` 逐项给出维度名和成员。已证实的阻断可以单独返回，尚未核验的必需项列在 `unevaluated_items` |

<a id="validate_dataset"></a>

### `quality.validate_dataset`

P0 v1 · 算 · [QUALITY-03 结构、键和覆盖](../capabilities/dataset-validation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.validate_dataset-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 确切 `dataset_ref`、预期结构、主键、粒度、业务范围。独立控制量用 `controls_refs` 传入，取自 `data.query` 按控制量模板返回的源表控制总量 `controls_ref`，或加工工具输出的 `controls_ref`。是否独立由服务端按[来源独立性](../capabilities/reconciliation.md#independence)判断。`requirement_ref` 可选 |
| 输出及独立验收 | 实测行数、键覆盖、冲突、空值、越界、异常分布及受限样本引用 |
| 调用方 | [`dataset-preparation`](../../../skills/README.md#S02)、[`experiment-evaluation`](../../../skills/README.md#S11)，或已知目标时直调。`async_capable`，全量键核验可返回挂起结果 |
| 成功调用返回什么 | 目标数据集、粒度与键检查、独立控制量和获准诊断 |

<a id="validate_calculation"></a>

### `quality.validate_calculation`

P0 v1 · 算 · [QUALITY-04 独立复算与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.validate_calculation-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `analysis_ref` 或含计算结果的 `dataset_ref` 二选一、方法版本 `method_ref`、独立控制量 `controls_refs`，来源同 [`validate_dataset`](#validate_dataset)。被检对象实际依赖的输入版本由服务端从它的登记记录取得，不靠调用方申报。`requirement_ref` 可选 |
| 输出及独立验收 | 逐项复算、分母、单位、舍入、偏差、样本限制和适用条件。检验结果与重新取数分开 |
| 调用方 | [`metric-analysis`](../../../skills/README.md#S03)、[`attribution-analysis`](../../../skills/README.md#S07)、[`report-review`](../../../skills/README.md#S05)、策略评估流程 |
| 成功调用返回什么 | 精确分析记录或计算表的公式、单位、复算结果、容差和限制 |

<a id="verify_evidence"></a>

### `quality.verify_evidence`

P0 v1 · 算 · [QUALITY-05 成品证据与受众](../capabilities/evidence-review.md) · [工作包与用例](../../../roadmap/traceability.md#quality.verify_evidence-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 已冻结的 `artifact_ref`、主张清单 `claim_manifest_ref`、证据引用、受众 `audience_ref`。`requirement_ref` 可选 |
| 输出及独立验收 | 逐条主张和位置、支持强度、缺失或冲突、必要的人工检查、产物披露和适用范围。P1 增加导出文件 |
| 调用方 | [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)、[`report-delivery`](../../../skills/README.md#S16) 与获授权的产物流程 |
| 成功调用返回什么 | 冻结对象、主张位置、可见性与证据核验记录。文件和工单按对应能力阶段接入 |

<a id="reconcile_metrics"></a>

### `quality.reconcile_metrics`

P1 v1 · 算 · [QUALITY-04 独立复算与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.reconcile_metrics-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `dataset_refs` 给出两份或更多可比来源的精确版本，首项是基准方。另有口径 `metric_ref`、对齐规则 `alignment_ref`、键、可选的授权容差 `tolerance_ref` 和 `detail`。`requirement_ref` 可选 |
| 输出及独立验收 | 对齐说明、逐键与总计差异、最早偏差步骤和修订后复核。`detail` 选择摘要或问题分区，查看明细另行鉴权 |
| 调用方 | [`metric-reconciliation`](../../../skills/README.md#S13) 或已指定基准和范围的对账直调 |
| 成功调用返回什么 | 多份来源的逐键和总体差异、获准分区引用、最早分歧。金额项的 `unit` 为 `minor_unit` 并带 `currency`。`async_capable` |

## 跨入口约束与错误处理

全部入口都经过 [QUALITY-01](../capabilities/requirements.md) 选择检查集、[QUALITY-06](../capabilities/validity.md) 聚合和登记。检查记录通过[平台凭据索引](../../../platform/capabilities/lineage.md#lineage)关联冻结对象。已知目标时可按权限直调。

<a id="gate"></a>

**请求、签发与强制分开。** 这三件事各有一个承担者。

| 环节 | 谁做 | 说明 |
| --- | --- | --- |
| 请求 | Skill、托管流程或直调方 | 按清单调用质量工具。漏请求不会造成放行，只会让消费入口返回 `QUALITY_BLOCKED` |
| 签发 | 质量服务 | 五个工具独立核验并登记 `quality_ref`。服务自身的读取只调用 `Authorize`，不调用 `CheckUse` |
| 强制 | 消费入口的服务端 | 数据预览、分析、出报告、导出、交付等入口调用 CP02 [`CheckUse`](../../../platform/capabilities/authorization.md#checks-and-approval)。CP02 经[只读接口 `GetAttestation`](#internal) 读取已签发的结论，给出 `ALLOW`、`WAIT` 或 `DENY` |

`CheckUse` 的决定只说明本次消费所需的质量记录、用途和受众已匹配，不能证明已获访问权或业务批准。授权与批准按[分项条件](../../../platform/capabilities/authorization.md#boundary)单独核实。宿主、Skill 和模板都不承担强制责任。

**检查集的选取。** `requirement_ref` 是 `definition` 类引用，可选。缺省时服务端按被检对象、业务定义、用途、风险和受众选取已批准的检查集。调用方传入时，它必须落在服务端对该对象与用途允许的集合内，只能选更严的一份，不能借此放宽，否则返回 `REQUIREMENT_CONFLICT`。响应的 `requirement_ref` 必填，返回实际采用的版本。附加的 `controls_refs` 或 `tolerance_ref` 只能补充依据，不能替代或放宽检查集。

**复用已有结论。** 同一对象版本、检查集、用途和受众在有效期内已有结论时，工具直接返回原 `quality_ref`，`reused` 为 `true`，不重复执行，也不重复发布签发事件。记录已到期、被撤销或被替代时重新检查并生成新记录。

`quality.validate_dataset` 未传 `expected_grain` 时按登记要求确定粒度。显式 `[]` 表示全局聚合，须验证至多一行及空集合的约定，不能当作未提供。非空数组声明要核对的完整分组键。

`quality.validate_calculation` 请求只指定一个待核验目标。响应中的 `target` 可以同时出现 `analysis_ref` 和 `dataset_ref`，后者用来说明前者实际依赖的输入。

`quality.reconcile_metrics` 返回的 `difference_ref` 绑定来源对、归属期、比较粒度、差额分区与权限，`detail=partitions` 不授予读取客户明细的资格。

**值与引用复核**　结构校验后仍要核对 `checks` 的业务键、必需覆盖和数值。重复位置、虚构水位、等量错组、基准自比及过期凭据均不能通过。不得为满足 Schema 编造读数。

**已证实的阻断与未完成的检查。** `status` 只有 `PASS`、`WARN`、`BLOCK` 三种。`PASS` 与 `WARN` 要求必需项全部完成，此时不得出现 `unevaluated_items`，`quality.check_readiness` 还必须同时含 `source_watermark` 与 `partition_coverage`。`BLOCK` 只要求至少一个已完成且为 `BLOCK` 的分项，其余没能核验的必需项写进 `unevaluated_items` 并给出原因码。例如权威清单已证明缺 B 渠道分区，而来源级水位读不到，工具返回 `BLOCK`，分项只有覆盖一项，水位列为未核验。一项都没能证实时没有结论，工具以 `EVIDENCE_UNAVAILABLE` 失败，见[来源就绪](../capabilities/readiness.md#boundary)。

| 工具错误 | 处置 |
| --- | --- |
| 通用码 `ACCESS_DENIED`、`REFERENCE_EXPIRED`，领域码 `ARTIFACT_CHANGED` | 重新核实权限和确切版本，禁止改用可见的另一份结果冒充 |
| `REQUIREMENT_CONFLICT`、`METHOD_UNAVAILABLE` | 提交策略或方法维护方处理，不能让请求者自行取消检查 |
| 领域码 `EVIDENCE_UNAVAILABLE`，通用码 `DEADLINE_EXCEEDED`、`TEMPORARILY_UNAVAILABLE` | 证据接口不可达就保留缺项。若已确证报告本身缺引用，则为业务检查发现的问题 |
| 通用码 `BUDGET_EXCEEDED` | 保留完成范围与原因。未满足完整检查时不得给出通过记录 |

通用码对所有工具隐含适用，工具的 `errors` 只列领域码。本服务拥有 `REQUIREMENT_CONFLICT`、`EVIDENCE_UNAVAILABLE`、`METHOD_UNAVAILABLE`、`ARTIFACT_CHANGED`。`QUALITY_BLOCKED` 是通用码，由消费入口返回，质量工具自身不返回它。

## 业务调用与返回示例

成功完成检查时统一返回 `quality_ref`、目标、检查集版本、检查时间、范围、`status`、可见分项、证据和处置要求。诊断信息按权限裁剪，随结果返回足够的追踪标识。质检结果用于判定可用性，不向原数据集或报告写入“已批准”字段。

### 08:20 的源检查

示例请求引用预先登记的日表检查要求，固定两个业务日和要求的来源水位。响应面向有权查看分区的调用方，示例采用来源级水位已达标、B 渠道发布分区尚缺的故障。请求显式传了 `requirement_ref`，省略时服务端会选出同一份并在响应中返回。原快照保留这次结果，补齐后另核验新快照。

```json
{
  "jsonrpc": "2.0",
  "id": 81,
  "method": "tools/call",
  "params": {
    "name": "quality.check_readiness",
    "arguments": {
      "snapshot_ref": "snap_paid_41",
      "requirement_ref": "paid_daily_full@1",
      "business_dates": ["2026-06-01", "2026-06-08"],
      "time_zone": "Asia/Shanghai"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 81,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "6 月 8 日缺 B 渠道分区，全站转化率暂不可用。"}
    ],
    "structuredContent": {
      "quality_ref": "qr_paid_source_41",
      "snapshot_ref": "snap_paid_41",
      "requirement_ref": "paid_daily_full@1",
      "metric_ref": "paid_conversion@3",
      "checked_at": "2026-06-09T08:20:00+08:00",
      "scope": {
        "business_dates": ["2026-06-01", "2026-06-08"],
        "dimensions": [{"name": "first_visit_channel", "members": ["A", "B"]}],
        "time_zone": "Asia/Shanghai"
      },
      "status": "BLOCK",
      "checks": [
        {
          "item": "source_watermark",
          "required_until": "2026-06-09T00:00:00+08:00",
          "observed_until": "2026-06-09T00:00:00+08:00",
          "status": "PASS"
        },
        {
          "item": "partition_coverage",
          "expected_count": 4,
          "observed_count": 3,
          "missing": [
            {"business_date": "2026-06-08", "members": [{"name": "first_visit_channel", "value": "B"}]}
          ],
          "status": "BLOCK"
        }
      ],
      "evidence_refs": ["manifest_paid_41", "watermark_paid_41"],
      "next_step": "await_new_snapshot"
    }
  }
}
```

`isError: false` 表示检查工具已完成工作，`status: BLOCK` 才是数据可用性结论。`source_watermark` 只判断所列来源的声明，无法替代逐分区覆盖。完整记录在服务端保留基期与当期各自的时效证据，不能由当期水位推断基期所有分区完整。维度名 `first_visit_channel` 是这份检查集里的数据，不是契约字段，换一个指标不需要改契约。

### 一条通过的计算记录

```yaml
quality_ref: qr_paid_calc_42
tool: quality.validate_calculation
target:
  analysis_ref: calc_42
  dataset_ref: ds_paid_by_channel_42
  snapshot_ref: snap_paid_42
  metric_ref: paid_conversion@3
scope:
  time_zone: Asia/Shanghai
  business_dates: ["2026-06-01", "2026-06-08"]
  purpose: operations_review
  claim: two_day_rate_difference
requirement_ref: rate_review@1
method_ref: rate_difference@1
checked_at: "2026-06-09T08:46:00+08:00"
valid_until: "2026-06-10T08:00:00+08:00"
status: PASS
checks:
  - {item: baseline, expected: 0.10, observed: 0.10, unit: ratio, status: PASS}
  - {item: current, expected: 0.08, observed: 0.08, unit: ratio, status: PASS}
  - {item: delta_pp, expected: -2, observed: -2, unit: pp, status: PASS}
  - {item: relative_change, expected: -0.20, observed: -0.20, unit: ratio, status: PASS}
evidence_refs: [qr_paid_source_42, qr_paid_keys_42, control_daily_visitors_42]
```

本例的有效上限按一次经营复盘设定。上游先失效时立即停止复用。此记录只证明两日变化的计算，不能作为内容发布凭据。监控、规则事实、报告等路径若复用同一计算，由各自的消费入口经 `CheckUse` 确认仍处于批准的经营复盘范围，核对其各自要求的附加检查。高影响用途应另验适用性。

### 调用异常与重试

| 场景 | 处理 |
| --- | --- |
| 授权拒绝、证据不可披露 | 停止受限访问。若受信服务可在批准范围内核验，只返回获准结论。核验本身无权进行时无有效记录 |
| 读取超时、服务中断、检查未完整执行 | 工具失败时以 `isError: true` 返回脱敏错误与可否重试。保留已完成分项供定位，不推测总体通过 |
| 来源确实缺数或超阈值 | 正常返回 `BLOCK` 或策略规定的 `WARN`，记录证据和责任方。重复读取同一不完整快照不会形成新事实 |
| 口径或粒度无法对齐 | 返回可验证的差异和限制，阻断该项对账结论。不得将不可比较报告为差额为零 |
| 检查完成后响应丢失 | 用相同入参重调。服务端按精确目标、检查集、用途和时效找到原记录并返回，`reused` 为 `true`，避免重复检查触发重复事故 |
| 长检查期限内未完成 | `quality.validate_dataset` 与 `quality.reconcile_metrics` 返回[挂起结果](../../../platform/contracts/README.md#platform-tools)，用 `platform.get_task` 取终态，用 `platform.cancel_task` 取消 |
| 资源预算不足 | 估计必要检查成本，按需申请更合适的获准计算路径。不得私自将要求全量逐键的检查降为抽样 |

<a id="catalog-v02"></a>

## 目录 v0.2 声明

| 工具 | `execution` | 引用类输入 | 领域错误码 |
| --- | --- | --- | --- |
| `quality.check_readiness` | `sync` | `snapshot_ref` 为 `result`，来源 `data.query`、`data.read_file`。`window_ref` 为 `definition`，类别 `semantic.time_window` | `REQUIREMENT_CONFLICT`、`EVIDENCE_UNAVAILABLE` |
| `quality.validate_dataset` | `async_capable` | `dataset_ref`、`controls_refs` 为 `result`。`controls_refs` 的来源是 `data.query#controls_ref` 和五个加工计算工具的 `controls_ref` | 同上 |
| `quality.validate_calculation` | `sync` | `analysis_ref` 为 `result`，来源是分析服务的各工具。`dataset_ref`、`controls_refs` 为 `result`，`controls_refs` 的来源同上一行。`method_ref` 为 `definition`，类别 `analytics.method` | 上两项与 `METHOD_UNAVAILABLE` |
| `quality.verify_evidence` | `sync` | `artifact_ref`、`claim_manifest_ref`、`evidence_refs` 为 `result`，前两者来自展示服务，后者来自分析和质量工具。`audience_ref` 为 `definition`，类别 `platform.audience` | `REQUIREMENT_CONFLICT`、`ARTIFACT_CHANGED`、`EVIDENCE_UNAVAILABLE` |
| `quality.reconcile_metrics` | `async_capable` | `dataset_refs` 为 `result`。`metric_ref`、`alignment_ref`、`tolerance_ref` 为 `definition`，类别 `semantic.metric`、`quality.alignment`、`quality.tolerance` | `REQUIREMENT_CONFLICT`、`EVIDENCE_UNAVAILABLE` |

五个工具的 `requirement_ref` 都是 `definition` 类，类别 `quality.requirement`。`definition` 类引用的获准版本用 [`platform.list_refs`](../../../platform/contracts/README.md#platform-tools) 按类别发现。五个工具都是落库的计算工具，按对象、检查集、用途和时效去重，不接收 `idempotency_key`。领域输出不含 `run_id`。

<a id="events"></a>

## 事件

| 事件 | 发布模块与排序键 | 何时发布 | 已知订阅方 |
| --- | --- | --- | --- |
| `quality.attestation.issued` | QUALITY-06，`quality_ref` | 一条新结论登记后。复用已有记录时不发布 | CP02、CP03、CP06、VIS-06、MON-02 |
| `quality.attestation.revoked` | QUALITY-06，`quality_ref` | 结论的全部或部分范围被撤销、替代或到期。载荷含目标状态、修订号和原因码 | CP02、CP06、DATA-05、VIS-06、ACT-06、MON-06、MEM-06 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。封套与投递语义见[事件目录](../../../platform/contracts/README.md#event-catalog)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.method.changed` | ANA-01 | QUALITY-06 | 按 `quality_dependency` 撤销依赖该方法版本的复算结论 | 事件标识。排序键 `definition_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `data.dataset.state_changed` | DATA-05 | QUALITY-06 | 目标状态为 `QUARANTINED` 或失效时，撤销以该版本为对象或依赖的质量结论 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `data.asset.schema_changed` | DATA-01 | QUALITY-06 | 撤销依赖旧结构修订的质量结论 | 事件标识。排序键 `asset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `knowledge.conflict.resolved` | KNOW-05 | QUALITY-05 | 把因该冲突组未决而保留限制或阻断的成品证据复核标为需重审，已失去依据的结论交 QUALITY-06 撤销 | 事件标识。排序键 `conflict_group` | 重试，超限入隔离转人工 | `quality.attestation.revoked` |
| `processing.package.revoked` | PROCESSING-06 | QUALITY-06 | 撤销以这些版本为对象的质量结论 | 事件标识。排序键 `package_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `semantic.definition.changed` | SEMANTIC-01 | QUALITY-06 | 撤销依赖旧定义版本的质量结论 | 事件标识。排序键 `scope_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `platform.definition.activated` | CP01 | QUALITY-01 | `owner_service` 为本服务时，把检查要求、对齐规则与容差的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | QUALITY-01 | `owner_service` 为本服务时，把检查要求、对齐规则与容差的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | QUALITY-01 | `owner_service` 为本服务或本域引用了该版本时，停止选用该检查要求、对齐规则或容差 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `platform.definition.revoked` | CP01 | QUALITY-06 | 撤销依赖该定义版本的质量结论 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `platform.grant.revoked` | CP02 | QUALITY-06 | 撤销以该受众或用途为适用范围的质量结论 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `platform.resource.invalidated` | CP06 | QUALITY-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：质量结论撤销。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `quality.attestation.revoked` |
| `platform.erasure.requested` | CP06 | QUALITY-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置检查运行、复算明细和质量结论 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `quality.attestation.revoked` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="internal"></a>

## 内部接口

| 接口 | 提供模块 → 调用方 | 用途 |
| --- | --- | --- |
| `GetAttestation` | QUALITY-06 → CP02 | 只读。入参是目标版本、用途、受众和所需检查类别，返回当前适用的 `quality_ref`、`status`、检查集版本、有效期、有效性修订号和限制。没有适用记录时返回空集，不触发检查 |

依赖方向单向，CP02 读质量服务，质量服务不调用 `CheckUse`。接口每次读取权威的有效性状态，不读异步缓存。调用方带上次看到的修订号时，修订落后的响应会被拒绝。

<a id="admin"></a>

## 管理接口

下列接口由 `hi-api` 提供给质量负责人和治理人员，不进入 MCP 目录，Agent 不可调用。每个接口都经 `Authorize` 鉴权并写审计，带读取时的修订号做条件写，不符返回 `VERSION_CONFLICT`。

| 接口 | 调用者 | 作用与对应迁移 |
| --- | --- | --- |
| `RevokeAttestation` | 质量负责人、来源负责人 | 撤销一条结论的全部或部分范围并记录原因，`VALID → REVOKED`，发布 `quality.attestation.revoked` |
| `RecordManualReview` | 指定的复核人 | 登记人工复核结论。生成新记录并把原记录置为 `SUPERSEDED`，不改写原观测 |
| `CancelCheckRun` | 质量平台值班 | 中止卡住的检查运行，`RUNNING → CANCELLED`，不产生结论 |
| `RegisterRequirement` | 质量负责人 | 提交检查集、对齐规则或容差的新版本并送审。激活与退役在 CP01 登记 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 QUALITY-06 实现，不由人直接调用。按 `erasure_ref` 处置本域的检查运行、复算明细和质量结论中涉及的对象。受影响结论经 `quality.attestation.revoked` 失效。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [QUALITY-06 的本域执行](../capabilities/validity.md#erasure) |

状态全集与每条迁移的触发入口见[数据模型](../data-model.md#states)。

<a id="skills"></a>

## 谁使用检查结果

| Skill 或流程 | 质量服务参与方式 | 可验收的交付 |
| --- | --- | --- |
| [`metric-query`](../../../skills/README.md#S01)、[`dataset-preparation`](../../../skills/README.md#S02) | 按清单请求核验实际快照、已有或新生成的样本、变换控制量 | 有明确用途、证据与有效期的数据集，或缺失项和恢复条件 |
| [`metric-analysis`](../../../skills/README.md#S03)、[`attribution-analysis`](../../../skills/README.md#S07) | 复核变化单位、可比性、去重、分母、贡献与残差 | 有限制说明的分析记录。不可分解时只保留获证实的整体变化 |
| [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05) | 生成时核验成稿，独立审稿从原始报告逐条回查 | 摘录原句与位置、证据缺口、建议改法、复核结果。改稿另审 |
| [`metric-reconciliation`](../../../skills/README.md#S13) | 对齐口径与时点，以独立基准定位分歧 | 逐键差异、最早偏差步骤、影响清单、复核依据 |
| [`alert-triage`](../../../skills/README.md#S15) | 区分数据问题和真实经营变化 | 可用的事故证据和恢复条件。未解决缺数时不判断业务恢复 |
| [`experiment-evaluation`](../../../skills/README.md#S11) | 核查分流名单、成熟窗口、随机化单位和计算依据 | 复核样本、效果与区间。因果资格另经方法审查 |
| [`report-delivery`](../../../skills/README.md#S16) | 检查获准产物、证据、实际受众和有效期是否仍匹配 | 仅交付服务执行发送并核实回执。阻断时停止该版本外发 |

源就绪和数据集核验不单独包装成面向用户的 Skill，由上表的 Skill 按清单请求。是否放行由消费入口经 `CheckUse` 强制，Skill 漏请求时消费入口返回 `QUALITY_BLOCKED`。简单查询可复用当前有效记录。收到财务争议或独立审稿任务时，才由相应 Skill 组织排查、解释、修订和复核。
