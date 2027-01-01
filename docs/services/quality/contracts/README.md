# 质量服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [质量服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](quality.yaml) · [版本追踪](../../../roadmap/traceability.md#quality)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](quality.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#quality)

[check_readiness](#check_readiness) · [validate_dataset](#validate_dataset) · [validate_calculation](#validate_calculation) · [verify_evidence](#verify_evidence) · [reconcile_metrics](#reconcile_metrics)

[质量工具目录](../../../roadmap/traceability.md#quality)保留五个算类工具。执行主体、租户、用途、交付风险、受众、检查集合和最低标准从可信上下文及服务端登记取得。请求只指定获准的目标、必要约束和可选诊断范围。不能接受调用者自填“已通过”、任意 SQL、凭据或自由降低标准的参数。

<a id="check_readiness"></a>

### `quality.check_readiness`

P0 v1 · 算 · [QUALITY-02 来源就绪](../capabilities/readiness.md) · [工作包与用例](../../../roadmap/traceability.md#quality.check_readiness-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 实际 `snapshot_ref`、业务窗口、来源要求和预期清单依据 |
| 输出及独立验收 | 分项水位、分区、完整性证据和总判定。时效与完整性即使共享一次读取也要分别出结果 |
| 调用方 | 宿主强制检查，[`metric-query`](../../../skills/README.md#S01)、[`alert-triage`](../../../skills/README.md#S15) 可读取结果 |
| 成功调用返回什么 | 同快照的水位、分区覆盖和其他必需项。时效与覆盖不得合并成一个布尔值 |

<a id="validate_dataset"></a>

### `quality.validate_dataset`

P0 v1 · 算 · [QUALITY-03 结构、键和覆盖](../capabilities/dataset-validation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.validate_dataset-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 确切 `dataset_ref`、预期结构、主键、粒度、业务范围、对应输入与控制量 |
| 输出及独立验收 | 实测行数、键覆盖、冲突、空值、越界、异常分布及受限样本引用 |
| 调用方 | 宿主和 [`dataset-preparation`](../../../skills/README.md#S02)、[`experiment-evaluation`](../../../skills/README.md#S11) |
| 成功调用返回什么 | 目标数据集、粒度与键检查、独立控制量和获准诊断 |

<a id="validate_calculation"></a>

### `quality.validate_calculation`

P0 v1 · 算 · [QUALITY-04 独立复算与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.validate_calculation-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `analysis_ref` 或含计算结果的 `dataset_ref`、公式或方法版本、原始汇总、控制依据 |
| 输出及独立验收 | 逐项复算、分母、单位、舍入、偏差、样本限制和适用条件。检验结果与重新取数分开 |
| 调用方 | [`metric-analysis`](../../../skills/README.md#S03)、[`attribution-analysis`](../../../skills/README.md#S07)、[`report-review`](../../../skills/README.md#S05)、策略评估流程 |
| 成功调用返回什么 | 精确分析记录或计算表的公式、单位、复算结果、容差和限制 |

<a id="verify_evidence"></a>

### `quality.verify_evidence`

P0 v1 · 算 · [QUALITY-05 成品证据与受众](../capabilities/evidence-review.md) · [工作包与用例](../../../roadmap/traceability.md#quality.verify_evidence-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 已冻结的 `artifact_ref`、主张清单、证据引用、受众与交付形式 |
| 输出及独立验收 | 逐条主张和位置、支持强度、缺失或冲突、必要的人工检查、产物披露和适用范围。P1 增加导出文件 |
| 调用方 | [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)、[`report-delivery`](../../../skills/README.md#S16) 与获授权的产物流程 |
| 成功调用返回什么 | 冻结对象、主张位置、可见性与证据核验记录。文件和工单按对应能力阶段接入 |

<a id="reconcile_metrics"></a>

### `quality.reconcile_metrics`

P1 v1 · 算 · [QUALITY-04 独立复算与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#quality.reconcile_metrics-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 两份或更多可比来源的精确版本、基准方、口径与键、授权容差和 `detail` |
| 输出及独立验收 | 对齐说明、逐键与总计差异、最早偏差步骤和修订后复核。`detail` 选择摘要或问题分区，查看明细另行鉴权 |
| 调用方 | [`metric-reconciliation`](../../../skills/README.md#S13) 或已指定基准和范围的对账直调 |
| 成功调用返回什么 | 多份来源的逐键和总体差异、获准分区引用、最早分歧 |

## 跨入口约束与错误处理

全部入口都经过 [QUALITY-01](../capabilities/requirements.md) 选择检查集、[QUALITY-06](../capabilities/validity.md) 聚合和登记。检查记录通过[平台凭据索引](../../../platform/capabilities/lineage.md#lineage)关联冻结对象。平台 [`CheckUse`](../../../platform/capabilities/authorization.md#checks-and-approval) 只对消费所需的质量记录、用途和受众匹配情况给出 `ALLOW`、`WAIT` 或 `DENY`。该决定不能证明已获访问权或业务批准。授权与批准按[分项条件](../../../platform/capabilities/authorization.md#boundary)单独核实。已知目标时可按权限直调。强制检查由宿主安排，Agent 无权跳过。工具版本固定时，`requirement_ref` 标识服务端批准的最低要求，附加 `basis_refs`、`control_refs` 或 `tolerance_ref` 只能补充依据，不能替代或放宽检查集。

`quality.validate_dataset` 未传 `expected_grain` 时按登记要求确定粒度。显式 `[]` 表示全局聚合，须验证至多一行及空集合的约定，不能当作未提供。非空数组声明要核对的完整分组键。

`quality.validate_calculation` 请求只指定一个待核验目标。响应中的 `target` 可以同时出现 `analysis_ref` 和 `dataset_ref`，后者用来说明前者实际依赖的输入。

`quality.reconcile_metrics` 返回的 `difference_ref` 绑定来源对、归属期、比较粒度、差额分区与权限，`detail=partitions` 不授予读取客户明细的资格。

**值与引用复核**　结构校验后仍要核对 `checks` 的业务键、必需覆盖和数值。重复位置、虚构水位、等量错组、基准自比及过期凭据均不能通过。v1 缺少可表达的水位时见[来源就绪](../capabilities/readiness.md#boundary)。不得为满足 Schema 编造读数。

| 工具错误 | 处置 |
| --- | --- |
| `ACCESS_DENIED`、`DATASET_EXPIRED`、`ARTIFACT_CHANGED` | 重新核实权限和确切版本，禁止改用可见的另一份结果冒充 |
| `REQUIREMENT_CONFLICT`、`METHOD_UNAVAILABLE` | 提交策略或方法维护方处理，不能让请求者自行取消检查 |
| `EVIDENCE_UNAVAILABLE`、`UPSTREAM_TIMEOUT` | 证据接口不可达就保留缺项。若已确证报告本身缺引用，则为业务检查发现的问题 |
| `BUDGET_EXCEEDED` | 保留完成范围与原因。未满足完整检查时不得给出通过记录 |

## 业务调用与返回示例

成功完成检查时统一返回 `quality_ref`、目标、检查集版本、检查时间、范围、`status`、可见分项、证据和处置要求。诊断信息按权限裁剪，随结果返回足够的追踪标识。质检结果用于判定可用性，不向原数据集或报告写入“已批准”字段。

### 08:20 的源检查

示例请求引用预先登记的日表检查要求，固定两个业务日和要求的来源水位。响应面向有权查看分区的核验宿主，示例采用来源级水位已达标、B 渠道发布分区尚缺的故障。原快照保留这次结果，补齐后另核验新快照。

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
        "channels": ["A", "B"],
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
          "missing": [{"business_date": "2026-06-08", "first_visit_channel": "B"}],
          "status": "BLOCK"
        }
      ],
      "evidence_refs": ["manifest_paid_41", "watermark_paid_41"],
      "next_step": "await_new_snapshot"
    }
  }
}
```

`isError: false` 表示检查工具已完成工作，`status: BLOCK` 才是数据可用性结论。`source_watermark` 只判断所列来源的声明，无法替代逐分区覆盖。完整记录在服务端保留基期与当期各自的时效证据，不能由当期水位推断基期所有分区完整。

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

本例的有效上限按一次经营复盘设定。上游先失效时立即停止复用。此记录只证明两日变化的计算，不能作为内容发布凭据。监控、规则事实、报告等路径若复用同一计算，须经宿主确认仍处于批准的经营复盘范围，核对其各自要求的附加检查。高影响用途应另验适用性。

### 调用异常与重试

| 场景 | 处理 |
| --- | --- |
| 授权拒绝、证据不可披露 | 停止受限访问。若受信服务可在批准范围内核验，只返回获准结论。核验本身无权进行时无有效记录 |
| 读取超时、服务中断、检查未完整执行 | 工具失败时以 `isError: true` 返回脱敏错误与可否重试。保留已完成分项供定位，不推测总体通过 |
| 来源确实缺数或超阈值 | 正常返回 `BLOCK` 或策略规定的 `WARN`，记录证据和责任方。重复读取同一不完整快照不会形成新事实 |
| 口径或粒度无法对齐 | 返回可验证的差异和限制，阻断该项对账结论。不得将不可比较报告为差额为零 |
| 检查完成后响应丢失 | 按任务和精确目标查找原检查，核对检查集、依赖、时效和授权后复用，避免重复检查触发重复事故 |
| 资源预算不足 | 估计必要检查成本，按需申请更合适的获准计算路径。不得私自将要求全量逐键的检查降为抽样 |

<a id="skills"></a>

## 谁使用检查结果

| Skill 或流程 | 质量服务参与方式 | 可验收的交付 |
| --- | --- | --- |
| [`metric-query`](../../../skills/README.md#S01)、[`dataset-preparation`](../../../skills/README.md#S02) | 宿主核验实际快照、已有或新生成的样本、变换控制量 | 有明确用途、证据与有效期的数据集，或缺失项和恢复条件 |
| [`metric-analysis`](../../../skills/README.md#S03)、[`attribution-analysis`](../../../skills/README.md#S07) | 复核变化单位、可比性、去重、分母、贡献与残差 | 有限制说明的分析记录。不可分解时只保留获证实的整体变化 |
| [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05) | 生成时核验成稿，独立审稿从原始报告逐条回查 | 摘录原句与位置、证据缺口、建议改法、复核结果。改稿另审 |
| [`metric-reconciliation`](../../../skills/README.md#S13) | 对齐口径与时点，以独立基准定位分歧 | 逐键差异、最早偏差步骤、影响清单、复核依据 |
| [`alert-triage`](../../../skills/README.md#S15) | 区分数据问题和真实经营变化 | 可用的事故证据和恢复条件。未解决缺数时不判断业务恢复 |
| [`experiment-evaluation`](../../../skills/README.md#S11) | 核查分流名单、成熟窗口、随机化单位和计算依据 | 复核样本、效果与区间。因果资格另经方法审查 |
| [`report-delivery`](../../../skills/README.md#S16) | 检查获准产物、证据、实际受众和有效期是否仍匹配 | 仅交付服务执行发送并核实回执。阻断时停止该版本外发 |

源就绪和数据集核验由宿主强制执行，不单独包装成面向用户的 Skill。简单查询可复用当前有效记录。收到财务争议或独立审稿任务时，才由相应 Skill 组织排查、解释、修订和复核。
