# 规则服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](rule.yaml) · [版本追踪](../../../roadmap/traceability.md#rule)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](rule.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#rule)

[get](#get) · [validate](#validate) · [match](#match) · [evaluate](#evaluate) · [calculate_score](#calculate_score)

[完整 YAML 契约](rule.yaml)给出五项 v1 输入输出和样例。`arguments` 与 `result` 分别对应 MCP 业务入参和结构化结果。认证、运行预算、幂等身份和错误追踪由受信宿主处理。

<a id="get"></a>

### `rule.get`

P1 v1 · 读 · [RUL-02 版本解析](../capabilities/version-selection.md) · [工作包与用例](../../../roadmap/traceability.md#rule.get-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 政策 ID、场景、适用时点、必要时指定历史版本或可知时刻 |
| 输出 | 生效版本、条件摘要、负责人、依赖事实清单、解释范围 |
| 必须拦截或转换的情况 | 版本空档、重叠无法裁决、敏感条款不可见，按权限解释或返回配置问题 |
| 调用场景 | 直接确认生效要求，或为 [`rule-validation`](../../../skills/README.md#S06)、[`alert-triage`](../../../skills/README.md#S15)、[`scenario-analysis`](../../../skills/README.md#S21) 获取前提 |
| 解释或停止条件 | 稳定政策 ID 按时点解析，精确引用可用于获准历史查阅。查到定义不保证可正式执行 |

<a id="validate"></a>

### `rule.validate`

P1 v1 · 算 · [RUL-06 试算、回放与差异报告](../capabilities/replay.md) · [工作包与用例](../../../roadmap/traceability.md#rule.validate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 候选版本或登记草案、对照版本、样本引用、测试范围 |
| 输出 | 结构冲突、边界覆盖、差异矩阵、未定样本和证据 |
| 必须拦截或转换的情况 | 未获准草案、样本不可比、输入快照不同，停止出具可发布结论 |
| 调用场景 | [`rule-validation`](../../../skills/README.md#S06) 组织结构检查、边界试算和两版差异，调用 [RUL-01](../capabilities/compiler.md) 编译 |
| 解释或停止条件 | 验证无效、覆盖不全均不得发布。完整验证报告本身不具发布权 |

<a id="match"></a>

### `rule.match`

P1 v1 · 算 · [RUL-04 条款求值与裁决](../capabilities/evaluation.md) · [工作包与用例](../../../roadmap/traceability.md#rule.match-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 精确政策、场景、业务时点、事实包和获准对象范围 |
| 输出 | 候选条款、未满足条件及未知项，根据角色提供裁剪理由 |
| 必须拦截或转换的情况 | 仅靠命中不得认定资格，受限排除原因不得透露给外部调用者 |
| 调用场景 | 政策人员单独调查某项命中，检查未知和被覆盖候选 |
| 解释或停止条件 | 只返回授权范围内的条款线索，不能代表最终资格 |

<a id="evaluate"></a>

### `rule.evaluate`

P1 v1 · 算 · [RUL-04 条款求值与裁决](../capabilities/evaluation.md) · [工作包与用例](../../../roadmap/traceability.md#rule.evaluate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 精确政策、场景、业务时点、事实包和获准对象范围，另含宿主允许的试算、重放或正式上下文 |
| 输出 | `evaluation_ref`、状态、业务结果、最终条款、覆盖依据、证据和失效条件 |
| 必须拦截或转换的情况 | 不接受外部伪造的正式模式或审批。输入未知和冲突分别处理，拒绝覆盖历史判定 |
| 调用场景 | 直接询问资格、受信监控分级、[`strategy-optimization`](../../../skills/README.md#S22) 核对约束 |
| 解释或停止条件 | 单项读取状态、模式和业务值。批量按 `item_results_ref` 逐项取状态和业务值，不给全批单一结论。两种路径均须独立验证当前动作授权 |

<a id="calculate_score"></a>

### `rule.calculate_score`

P2 v1 · 算 · [RUL-05 评分与约束交付](../capabilities/scoring.md) · [工作包与用例](../../../roadmap/traceability.md#rule.calculate_score-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 经授权的输入 | 固定评分卡版本、特征和主体范围、业务时点 |
| 输出 | 分项映射、权重、未舍入总分、缺失理由和结果引用 |
| 必须拦截或转换的情况 | 特征版本不兼容、分值越界、权重非法或不满足缺失策略 |
| 调用场景 | 已明确评分卡和主体的直接计算，可供政策或风险专家引用 |
| 解释或停止条件 | 返回映射分数和权重贡献，预测概率或决策优化另行处理 |

## 跨入口约束与错误处理

**传输与服务端校验**　`rule.match` 的 `trace_ref` 指向可核验的条款输入、证据、真值和未求值原因。命中、不满足和未知三个集合不重叠。受限投影与求值短路都不能被下游误解为不存在该条件。`rule.evaluate` 的单项输入可用登记的 `campaign` 或 `scenario` 标明适用场景，两者互斥。批量时提供获准主体集合引用，结果以受限集合记录替代逐行传输。`evaluation_ref` 可索引每个分片的主体、条款、理由和输出。按政策直接取得约束时返回 `CONSTRAINTS` 和 `constraint_set_ref`。对具体候选的约束判定返回 `SATISFIED` 或 `VIOLATED`，并附理由。无论使用哪种入口，都不能将自动执行许可写入业务输出。

`rule.validate` 的 `VALID` 表示本次检查范围已完整执行且未发现违反定义的结果。数据确实未知仍可按政策产生 `UNKNOWN`。例如[领券试算](../architecture.md#case)中两版都可核实的 7 人有 2 人改变资格，另 1 人两版都未知。`matrix_ref` 按主体归入唯一的旧、新判定组合，`changed_count` 只计两边都已确定且业务值改变的对象，`unresolved_count` 计任一侧未确定的对象。关联规则判断异常或与必测预期不符时为 `INVALID`，缺分片或缺预期对照时为 `INCOMPLETE`。仅完整有效的 `COMPARE` 响应携带 `diff`。其他状态查 `diagnostics` 与获准的验证记录，不能将半份矩阵当成可用结论。

| 建议错误码 | 应对措施 |
| --- | --- |
| `ACCESS_DENIED`、`EVALUATION_MODE_MISMATCH` | 停止受限步骤，不能靠更换宿主或改填正式模式恢复 |
| `RULE_VERSION_UNAVAILABLE`、`FACT_CONTRACT_MISMATCH` | 核对日历、版本、单位、主体和事实字段。若重建依赖则开新分支 |
| `QUALITY_BLOCKED`、`REFERENCE_EXPIRED` | 返回可披露的缺项，重新核验原输入或申请有依据的新版本 |
| `BUDGET_EXCEEDED`、`EVALUATION_INCOMPLETE` | 保留批次身份，检查缺失分片与剩余预算。不能把局部结果发布为全量 |
| `IDEMPOTENCY_CONFLICT` | 同一请求身份绑定了不同内容，停止覆盖并核对原记录 |

业务拒绝、样本不足、未知和并列冲突是可以成功返回的业务信息。字段组合、类型或互斥校验不通过时在求值前拒绝。即使输入通过 Schema，服务仍核验权限、引用、条款适用性、单位和时间先后。

## 业务调用与返回示例

工具名、契约版本、政策版本和求值器版本分开登记。v1 契约明确金额单位、时间解释、可空项、状态与理由码。后续若增加调用方不认识的状态，旧调用方须停止自动推进，不能用默认允许兜底。

常规流程可直接调用 `rule.evaluate`，内部完成候选匹配。调查命中差异或解释被覆盖条款时再独立使用 `rule.match`。验证草案、发布政策和执行外部动作的权限分别管理。

### 客户 U01 的一次试算

示例使用允许查看单客试算结果的内部运营角色。已锁定 `facts_coupon_0716@1`。宿主赋予试算权限，接口无权接收伪造身份、发布状态或正式授权。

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
      "campaign": "repeat_2026",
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
