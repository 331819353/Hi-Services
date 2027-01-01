# 语义服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [语义服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](semantic.yaml) · [版本追踪](../../../roadmap/traceability.md#semantic)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](semantic.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#semantic)

[search_metrics](#search_metrics) · [get_metric_definition](#get_metric_definition) · [resolve_dimension](#resolve_dimension) · [generate_query](#generate_query) · [resolve_entity](#resolve_entity) · [get_metric_relationship](#get_metric_relationship)

沿用[语义工具目录](../../../roadmap/traceability.md#semantic)，P0 四个工具，P1 再增加两个。以下约定的字段和错误码为建议契约。读取工具按权限返回定义和依据，计算工具解析维度或生成计划，六个工具均不执行数仓取数。

<a id="search_metrics"></a>

### `semantic.search_metrics`

P0 v1 · 读 · [SEMANTIC-02 术语检索与角色解析](../capabilities/term-resolution.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.search_metrics-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 术语、本体、分析 |
| 关键输入 | 搜索词、业务域、分析日期、主题 |
| 应交付的内容与本例行为 | 返回可见的候选 ID、版本、定义摘要、匹配依据。区分首月金额、首笔金额和七日净额 |
| 入口模块和内部依赖 | [SEMANTIC-02](../capabilities/term-resolution.md) → 01 |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01)、[`knowledge-lookup`](../../../skills/README.md#S12)，有明确检索词时可直调 |
| 输出的最低解释要求 | 可见候选、版本、命中依据，可为空 |

<a id="get_metric_definition"></a>

### `semantic.get_metric_definition`

P0 v1 · 读 · [SEMANTIC-01 定义目录与发布](../capabilities/definition-registry.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.get_metric_definition-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 分析、本体 |
| 关键输入 | 指标 ID 及业务日期，或精确 `metric_ref`。精确版本可附业务日期验证适用性，不自动替换版本 |
| 应交付的内容与本例行为 | 返回负责人、版本、事实粒度、范围、时间、单位、聚合、去重、分子分母及维度限制。能说明为什么退款不影响毛额 |
| 入口模块和内部依赖 | [SEMANTIC-01](../capabilities/definition-registry.md) |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01)、[`metric-reconciliation`](../../../skills/README.md#S13)、[`report-review`](../../../skills/README.md#S05)，已知精确引用可直调 |
| 输出的最低解释要求 | 对象版本、角色、单位、粒度及聚合限制 |

<a id="resolve_dimension"></a>

### `semantic.resolve_dimension`

P0 v1 · 算 · [SEMANTIC-02 术语检索与角色解析](../capabilities/term-resolution.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.resolve_dimension-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 本体、分析、推理、映射 |
| 关键输入 | 指标版本、维度词、角色、取值、时点 |
| 应交付的内容与本例行为 | 将“华东”绑定到支付时收货大区和标准成员码 `EAST`，给出层级、路径与版本。多个角色可行时返回待选项 |
| 入口模块和内部依赖 | [SEMANTIC-02](../capabilities/term-resolution.md) → 03 |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01)，已知指标与分组角色时可直调 |
| 输出的最低解释要求 | 标准维度和路径，或澄清项。请求含 `member` 时必须核对 `resolved` 响应中的 `member_code`，详见[成对校验](../capabilities/term-resolution.md) |

<a id="generate_query"></a>

### `semantic.generate_query`

P0 v1 · 算 · [SEMANTIC-06 逻辑计划与解释](../capabilities/logical-plan.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.generate_query-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 四个模型 |
| 关键输入 | 指标版本、已解析维度与过滤、时间窗、时区、截止时间，或登记模板引用与类型化参数 |
| 应交付的内容与本例行为 | 校验可计算性，返回只读 `query_ref`、输出粒度、单位、来源能力、理由、成本与有效期。无合格来源时不生成计划 |
| 入口模块和内部依赖 | [SEMANTIC-06](../capabilities/logical-plan.md) → 01、03、04、05 → [DATA-02](../../data/capabilities/query-planner.md) |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01) 或已获授权的固定模板 |
| 输出的最低解释要求 | 可执行计划引用、约束、理由、期限。执行另调 [`data.query`](../../data/contracts/README.md#query) |

<a id="resolve_entity"></a>

### `semantic.resolve_entity`

P1 v1 · 读 · [SEMANTIC-02 术语检索与角色解析](../capabilities/term-resolution.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.resolve_entity-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 本体、推理 |
| 关键输入 | 业务词、主域或子域、上下文、候选角色 |
| 应交付的内容与本例行为 | 将“付款客户”解析为标准客户实体及付款人角色，返回标识、匹配证据和歧义。查询具体客户明细另需数据权限 |
| 入口模块和内部依赖 | [SEMANTIC-02](../capabilities/term-resolution.md) → 03 |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01)、[`knowledge-lookup`](../../../skills/README.md#S12)，类型消歧可直调 |
| 输出的最低解释要求 | 标准业务对象和候选角色，不返回个人记录 |

<a id="get_metric_relationship"></a>

### `semantic.get_metric_relationship`

P1 v1 · 读 · [SEMANTIC-04 粒度与度量分解](../capabilities/measure-planning.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.get_metric_relationship-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 分析、推理、本体 |
| 关键输入 | 指标版本、切分维度、希望查看的关系类型 |
| 应交付的内容与本例行为 | 分列计算依赖、允许拆解、适用粒度、所需分母和限制。返回人数与人均金额路径，提示渠道人数不可直接相加 |
| 入口模块和内部依赖 | [SEMANTIC-04](../capabilities/measure-planning.md) → 01、03 |
| 调用者与直接使用条件 | [`attribution-analysis`](../../../skills/README.md#S07) 或关系查阅 |
| 输出的最低解释要求 | 依赖、合法分解、相关关系分列，附前提和限制，不输出因果判定 |

## 跨入口约束与错误处理

P0 可在受控样例内固定客户角色和批准路径，无需先调用 P1 发现工具。内部的发布、候选验证、依赖求解和绑定恢复不对 Agent 暴露。`group_by` 为空表示请求整体结果，`grain` 为空时整个范围至多一行。`units` 的键对应输出度量字段。比率的 `measure_kind` 为 `rate`，单位 `unit` 为 `ratio`，可与[分析契约](../../analytics/contracts/README.md#mcp)对齐。比率计划可返回可复核的分子分母，分析服务按同一目标粒度计算比例。

| 错误或业务状态 | 责任与处理 |
| --- | --- |
| `needs_clarification` | 维度或实体解析返回获准候选。Skill 澄清后重试，无最终查询引用 |
| `ACCESS_DENIED`、`DEFINITION_UNAVAILABLE`、`CURSOR_EXPIRED` | 保持不可见对象的外部响应一致。游标失效后从已授权目录重新检索 |
| `VERSION_CONFLICT`、`FIRST_PAYMENT_UNKNOWN` | 停止跨版或未知历史推导，取得合法回算条件或权威标签后重新规划 |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN` | 指出缺失键、唯一性或分摊依据，不能靠简单去重修复 |
| `SNAPSHOT_UNAVAILABLE`、`BUDGET_EXCEEDED` | 核实一致读取与预算。不得悄悄缩短业务窗口或替换数据 |

## 业务调用与返回示例

维度解析针对“按什么看、选哪个成员”，实体解析针对“指哪个业务对象、扮演什么角色”。已知标准指标和维度时，调用方可直接读取定义并规划。P0 可以固定已确认的客户角色和白名单路径，运行时不依赖 P1 的两个发现工具。

语义规划器完成映射匹配、关系基数检查和推理解释，经内部接口调用[数据服务的物理规划与 SQL 编译](../../data/capabilities/query-planner.md#planning)，再由 `semantic.generate_query` 返回 `query_ref` 与可披露的依据。授权执行统一经过 [`data.query`](../../data/contracts/README.md#mcp)。对每个模型、每张表、每项指标各建一个取数工具会让多个入口重复处理同一组权限、版本和失败条件。

对[数据服务的登记模板取数](../../data/capabilities/query-planner.md#planning)，同一工具也可在授权范围内接受 `template_ref` 和已声明的类型化参数。模板与自由组合的指标请求互斥，模板固定字段、键、过滤边界和可选来源，经相同的物理检查后取得 `query_ref`。只登记了明细投影的模板不声称输出认证指标，不能追加任意 SQL 或改写关联路径。

### 查询计划的请求与响应示例

以下为本例按月和下单入口取数的 MCP 报文设计。整体计划沿用[共同业务范围](../capabilities/logical-plan.md)，只将 `group_by` 改为 `["paid_month@1"]`。可信宿主将同次复盘的两个请求关联到同一计划组。两次执行都必须绑定同一份不可变的输入，整体人数在该输入上独立去重。

```json
{
  "jsonrpc": "2.0",
  "id": 17,
  "method": "tools/call",
  "params": {
    "name": "semantic.generate_query",
    "arguments": {
      "metric_refs": ["new_paid_amount@1", "new_paying_customer_count@1"],
      "group_by": ["paid_month@1", "order_channel@1"],
      "filters": [
        {"dimension_ref": "ship_region_at_pay@2", "operator": "eq", "value": "EAST"}
      ],
      "time_range": {"start": "2026-05-01", "end_exclusive": "2026-07-01"},
      "time_zone": "Asia/Shanghai",
      "as_of": "2026-07-08T00:00:00+08:00"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 17,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "已生成按支付月、下单入口分组的计划。整体人数需按月重新去重。"}
    ],
    "structuredContent": {
      "run_id": "run_east_07",
      "query_ref": "q_east_channel",
      "release": "retail@2026.05.1",
      "mapping_ref": "customer_day@3",
      "grain": ["paid_month", "order_channel"],
      "units": {"new_paid_amount": "CNY", "new_paying_customer_count": "person"},
      "required_batch": "retail_close_20260708",
      "snapshot_group_ref": "sg_east_07",
      "reason_codes": ["GLOBAL_FIRST_MONTH_AVAILABLE", "CUSTOMER_KEY_RETAINED"],
      "limitations": ["DISTINCT_COUNT_NOT_ADDITIVE_ACROSS_CHANNELS"],
      "estimated_scan_bytes": 1048576,
      "expires_at": "2026-07-08T09:15:00+08:00"
    }
  }
}
```

这里假设调用发生在 7 月 8 日 09:00，计划有效期 15 分钟，扫描量为示例估值。服务端的 `query_ref` 关联不可变的指标及规则版本、受控表达式、绑定参数、投影、行列与聚合限制、数据批次和预算。业务参数在计划生成时完成校验和绑定。执行时只能沿用 `query_ref` 并收紧预算，修改时间窗或业务过滤需重新规划。`run_id`、身份、授权和用途来自可信会话。执行前由 [`data.query`](../../data/contracts/README.md#query) 重新检查，返回的实际 `snapshot_ref` 用于校验和重放。

`snapshot_group_ref` 是运行时分配的快照一致性约束。批次相同仍可能有分区覆盖写入。若来源支持固定快照，第一步锁定输入版本清单，后续查询拒绝漂移。若来源不能稳定重读，可在本次权限与预算内一次读取并保留一致的受控基础数据，再分别汇总。两条路径都不可行时，不合并两份结果做贡献分解。[数据服务的快照与交付约束](../../data/capabilities/query-planner.md#planning)负责校验实际读取结果。

上述指标请求只允许已登记的指标、维度、类型化过滤值和比较运算符。服务验证起止顺序、自然日历、定义生效区间、时区、实际数据可见时点和最大查询范围。计划、发布包和映射引用按受众裁剪，外部说明不能泄露明细或源端标识。

### 失败与恢复

| 情况 | 返回与处理 |
| --- | --- |
| 指标或角色有多种解释 | 指标搜索只返回可见列表，维度或实体解析有多个选项时返回 `needs_clarification`。Skill 只追问会改变结果的选项，确认前不生成最终计划 |
| 实际输入版本与计划组不一致 | `SNAPSHOT_MISMATCH`。停止跨结果计算。获准重跑时让两份结果都绑定同一快照，重新验证控制总量 |
| 只能读到局部历史 | `FIRST_PAYMENT_UNKNOWN`。说明缺少全局首付证据，允许改用经认证、已授权的标签。不得默默改成区域首购 |
| 汇总粒度过粗或关联膨胀 | `GRAIN_UNSUPPORTED` 或 `UNSAFE_JOIN`。指出缺失的键、分摊或预聚合条件。只有等价且获准的来源可以重新规划 |
| 指标版本不兼容 | `VERSION_CONFLICT`。列出变更点与可回算时段，由任务确认对比方式 |
| 计划过期或权限变化 | `PLAN_EXPIRED` 允许在原约束下重新规划。`ACCESS_DENIED` 停止，仅给可披露原因和追踪标识 |
| 查询成功但缺少渠道分区 | 质量工具正常返回 `BLOCK`。停止依赖该结果的趋势、归因与正式报告，等待补齐后从新快照复核 |

区分协议错误、工具执行失败和业务检查结果。协议错误用 JSON-RPC 错误响应。执行失败用 `isError: true` 返回脱敏业务错误码、是否可重试和追踪标识。执行成功时编排器仍需检查候选是否唯一、Schema 是否有效、质量状态是否允许继续。

<a id="skills"></a>

## 从 Skills 组装经营分析 Agent

### 按交付物选择 Skill

Skill 负责安排业务步骤、何时澄清、何时停止和如何交付。MCP 工具负责有明确输入输出且可独立验证的操作。质量检查、鉴权和预算由宿主与服务端强制执行。以下约定复用[现有任务型 Skill](../../../skills/README.md#skill-review)，工具按实际分支调用。

| 任务型 Skill | 何时使用 | 典型工具组合 | 可验收的结果或停止条件 |
| --- | --- | --- | --- |
| [`metric-query`](../../../skills/README.md#S01)　P0 | 用户要求按正式口径取数 | `semantic.search_metrics`、`semantic.get_metric_definition`、`semantic.resolve_dimension`、`semantic.generate_query`、[`data.query`](../../data/contracts/README.md#query)，P1 可用 `semantic.resolve_entity` | 交付口径、粒度、快照和数据集。含义未定、缺少授权或数据未齐时列明缺项 |
| [`dataset-preparation`](../../../skills/README.md#S02)　P0 起 | 需要新样本、预聚合或新关联 | [`processing.transform`](../../processing/contracts/README.md#transform)、[`processing.aggregate`](../../processing/contracts/README.md#aggregate)，P1 增加 [`processing.join`](../../processing/contracts/README.md#join) | 交付带 `transform_ref` 的派生数据集。已有计划能直接返回目标粒度时跳过 |
| [`metric-analysis`](../../../skills/README.md#S03)　P0 | 已有可比的两期数据 | [`analytics.trend`](../../analytics/contracts/README.md#trend)、[`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation) | 输出绝对变化、相对变化、单位和基期限制。基期为零不计算相对变化 |
| [`attribution-analysis`](../../../skills/README.md#S07)　P1 | 追问人数、人均金额或渠道贡献 | `semantic.get_metric_relationship`、[`analytics.attribution`](../../analytics/contracts/README.md#attribution)、[`knowledge.get_event_history`](../../knowledge/contracts/README.md#get_event_history) | 选择可验证路径，输出贡献、残差和待验证原因。缺分项则退回取数 |
| [`metric-reconciliation`](../../../skills/README.md#S13)　P1 | 汇总与财务报表不一致 | `semantic.get_metric_definition`、[`data.get_lineage`](../../data/contracts/README.md#get_lineage)、[`quality.reconcile_metrics`](../../quality/contracts/README.md#reconcile_metrics) | 定位时间、口径、版本或关联差异，必要时调用样本准备，保留对账证据 |
| [`knowledge-lookup`](../../../skills/README.md#S12)　P1 | 询问首购定义的背景或同期变更 | `semantic.get_metric_definition`、[`knowledge.search`](../../knowledge/contracts/README.md#search)、[`knowledge.retrieve_document`](../../knowledge/contracts/README.md#retrieve_document) | 返回有效定义与资料出处。历史说明和现行定义冲突时列出时间差异 |
| [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)　P0 | 输出复盘草稿，或独立复查已有报告 | [`visualization.render_report`](../../visualization/contracts/README.md#render_report)、[`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation)、[`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence) | 分别交付草稿和复核意见，标示范围与证据。对外发送单独授权 |

**建议写入 [`metric-query`](../../../skills/README.md#S01) 的操作步骤**

1. 接收问题、允许使用的报表上下文与目标粒度。已有获准数据集可作为候选，等本次口径和范围确定后再判断能否复用。
2. 搜索并读取候选定义，解释会改变结果的差异。确认新客类型、地区角色、时间范围和下钻要求，保存选择依据。
3. 检查候选的口径、时效、快照、粒度、用途、质量和当前权限。可直接复用时避免重复取数，否则对所缺粒度分别生成计划，检查全局首付依据和实际所需列。
4. 执行计划，核对实际快照、时效和分区覆盖，校验结果主键、金额单位和人数去重范围。`READY` 仅表示数据生产完成。缺少有效质量记录时先补检，返回 `BLOCK` 时只交付获准诊断。
5. 输出实际采用的 `metric_ref`、`snapshot_ref`、`dataset_ref`、`quality_ref`、限制与说明。新查询关联 `query_ref`，复用时记录原生产引用及本次消费决定。若用户只问口径，读取定义后就可结束。

### 同一语义能力接给不同宿主

| 专家 Agent | 组合方式 | 默认可见范围示例 |
| --- | --- | --- |
| 外部口径助手 | 直接使用搜索和定义工具，需要历史出处时加 [`knowledge-lookup`](../../../skills/README.md#S12) | 已批准的指标、术语和说明。关闭数仓执行及内部血缘 |
| 区域经营助手 | [`metric-query`](../../../skills/README.md#S01) → [`metric-analysis`](../../../skills/README.md#S03) → 按需 [`report-generation`](../../../skills/README.md#S04) | 获准区域汇总、口径、质量和证据摘要。禁止返回客户键 |
| 内部经营调查助手 | 在经营助手基础上按需加入 [`attribution-analysis`](../../../skills/README.md#S07) 和 [`metric-reconciliation`](../../../skills/README.md#S13)，需要新样本时加 [`dataset-preparation`](../../../skills/README.md#S02) | 按岗位审批开放明细级对账，输出仍受接收者范围限制 |

宿主差异集中在身份传递、可用工具、数据范围和展示方式。同样的业务参数、口径、授权范围和快照应得到一致结果。工具白名单只限制可发起的操作，服务端还要逐次验证主体、用途、字段和最小分组等策略。
