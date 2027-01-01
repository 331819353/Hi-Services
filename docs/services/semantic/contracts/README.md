# 语义服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [语义服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](semantic.yaml) · [版本追踪](../../../roadmap/traceability.md#semantic)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](semantic.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#semantic)

[search_metrics](#search_metrics) · [get_metric_definition](#get_metric_definition) · [resolve_dimension](#resolve_dimension) · [generate_query](#generate_query) · [resolve_entity](#resolve_entity) · [get_metric_relationship](#get_metric_relationship) · [目录声明](#catalog-v02) · [事件](#events) · [管理接口](#admin)

沿用[语义工具目录](../../../roadmap/traceability.md#semantic)，P0 四个工具，P1 再增加两个。以下约定的字段和错误码为建议契约。读取工具按权限返回定义和依据，计算工具解析维度或生成计划，六个工具均不执行数仓取数。六个工具都是 `autonomous`、`sync`，在首个生产激活前按 [R4](../../../architecture/revision-v0.4.md#closure) 就地修订 v1。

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
| 输出的最低解释要求 | 标准维度和路径，或澄清项。`status` 取 `RESOLVED` 或 `NEEDS_CLARIFICATION`。`RESOLVED` 必填 `member_code`，请求含 `member` 时它是标准成员码，只要求分组时为 `null`，详见[成对校验](../capabilities/term-resolution.md) |

<a id="generate_query"></a>

### `semantic.generate_query`

P0 v1 · 算 · [SEMANTIC-06 逻辑计划与解释](../capabilities/logical-plan.md) · [工作包与用例](../../../roadmap/traceability.md#semantic.generate_query-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 读取或使用的模型 | 四个模型 |
| 关键输入 | 指标版本、已解析维度与过滤、时间窗、时区、截止时间，或数据服务登记的 `query_template_ref` 与类型化参数 |
| 应交付的内容与本例行为 | 校验可计算性，登记 `logical_plan_ref`，转交数据服务签发的只读 `query_ref`，并返回输出粒度、单位、来源能力、理由、成本与有效期。指标路径必带 `release` 与 `mapping_ref`，模板路径回显 `query_template_ref`，这两项不是必填。无合格来源时不生成计划 |
| 入口模块和内部依赖 | [SEMANTIC-06](../capabilities/logical-plan.md) → 01、03、04、05 → [DATA-02](../../data/capabilities/query-planner.md) |
| 调用者与直接使用条件 | [`metric-query`](../../../skills/README.md#S01) 或已获授权的取数模板。模板版本用 `platform.list_refs` 按类别 `data.query_template` 发现 |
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
| 应交付的内容与本例行为 | 分列计算依赖、允许拆解、适用粒度、所需分母和限制。返回人数与人均金额路径，提示渠道人数不可直接相加。每条 `decomposition` 关系带已登记的 `path_ref`，顶层 `path_refs` 汇总本次返回的全部路径 |
| 入口模块和内部依赖 | [SEMANTIC-04](../capabilities/measure-planning.md) → 01、03 |
| 调用者与直接使用条件 | [`attribution-analysis`](../../../skills/README.md#S07) 或关系查阅 |
| 输出的最低解释要求 | 依赖、合法分解、相关关系分列，附前提和限制，不输出因果判定。[`analytics.attribution`](../../analytics/contracts/README.md#attribution) 的 `path_ref` 只能取自这里 |

## 跨入口约束与错误处理

P0 可在受控样例内固定客户角色和批准路径，无需先调用 P1 发现工具。内部的发布、候选验证、依赖求解和绑定恢复不对 Agent 暴露。`group_by` 为空表示请求整体结果，`grain` 为空时整个范围至多一行。`units` 的键对应输出度量字段。比率的 `measure_kind` 为 `rate`，单位 `unit` 为 `ratio`，可与[分析契约](../../analytics/contracts/README.md#mcp)对齐。比率计划可返回可复核的分子分母，分析服务按同一目标粒度计算比例。金额度量的 `unit` 为 `minor_unit`，数值是最小货币单位的整数，币种写在 `currency`。`run_id` 可选，只在托管任务中出现。

错误码按[平台登记](../../../platform/contracts/README.md#error-codes)分层。通用码对所有工具隐含适用，工具的 `errors` 只列领域码。本服务拥有 `DEFINITION_UNAVAILABLE`、`DEFINITION_VERSION_MISMATCH`、`FIRST_PAYMENT_UNKNOWN`，并使用数据服务拥有的共享码 `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_UNAVAILABLE`。读取和计算工具不声明条件写才有的 `VERSION_CONFLICT`。

| 错误或业务状态 | 责任与处理 |
| --- | --- |
| 状态 `NEEDS_CLARIFICATION` | 维度或实体解析返回获准候选。Skill 澄清后重试，无最终查询引用。总览中的 `METRIC_AMBIGUOUS` 对应这个状态，不是错误 |
| 通用码 `ACCESS_DENIED`、`CURSOR_INVALID`，领域码 `DEFINITION_UNAVAILABLE` | 保持不可见对象的外部响应一致。游标失效后从已授权目录重新检索 |
| `DEFINITION_VERSION_MISMATCH`、`FIRST_PAYMENT_UNKNOWN` | 停止跨版或未知历史推导，取得合法回算条件或权威标签后重新规划 |
| 共享码 `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN` | 指出缺失键、唯一性或分摊依据，不能靠简单去重修复 |
| 共享码 `SNAPSHOT_UNAVAILABLE`，通用码 `BUDGET_EXCEEDED` | 核实一致读取与预算。不得悄悄缩短业务窗口或替换数据 |

## 业务调用与返回示例

维度解析针对“按什么看、选哪个成员”，实体解析针对“指哪个业务对象、扮演什么角色”。已知标准指标和维度时，调用方可直接读取定义并规划。P0 可以固定已确认的客户角色和白名单路径，运行时不依赖 P1 的两个发现工具。

语义规划器完成映射匹配、关系基数检查和推理解释，经内部接口调用[数据服务的物理规划与 SQL 编译](../../data/capabilities/query-planner.md#planning)。数据服务签发并保存 `query_ref`，`semantic.generate_query` 把它和可披露的依据转交给调用方。授权执行统一经过 [`data.query`](../../data/contracts/README.md#mcp)。对每个模型、每张表、每项指标各建一个取数工具会让多个入口重复处理同一组权限、版本和失败条件。

对[数据服务的登记模板取数](../../data/capabilities/query-planner.md#planning)，同一工具也可在授权范围内接受 `query_template_ref` 和已声明的类型化参数。**模板的主人是数据服务 DATA-02**，它登记模板内容、参数结构和批准记录，语义服务只负责绑定参数。模板与自由组合的指标请求互斥，模板固定字段、键、过滤边界和可选来源，经相同的物理检查后取得 `query_ref`。只登记了明细投影的模板不声称输出认证指标，响应可以没有 `release` 和 `mapping_ref`，不能追加任意 SQL 或改写关联路径。

### 查询计划的请求与响应示例

以下为本例按月和下单入口取数的 MCP 报文设计。整体计划沿用[共同业务范围](../capabilities/logical-plan.md)，只将 `group_by` 改为 `["paid_month@1"]`。服务端按调用者范围和共同业务范围摘要，把同次复盘的两个请求关联到同一计划组。两次执行都必须绑定同一份不可变的输入，整体人数在该输入上独立去重。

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
      "query_ref": "q_east_channel",
      "logical_plan_ref": "lp_east_channel",
      "release": "retail@2026.05.1",
      "mapping_ref": "customer_day@3",
      "grain": ["paid_month", "order_channel"],
      "units": {"new_paid_amount": "minor_unit", "new_paying_customer_count": "person"},
      "currency": "CNY",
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

这里假设调用发生在 7 月 8 日 09:00，计划有效期 15 分钟，扫描量为示例估值。这是一次直调，响应不带 `run_id`，调用记录由 CP07 按服务端生成的 `call_id` 保存。金额列以整数分交付，400 元在数据集中是 40000。数据服务保存的 `query_ref` 关联不可变的指标及规则版本、受控表达式、绑定参数、投影、行列与聚合限制、数据批次和预算，`expires_at` 也由它给出。业务参数在计划生成时完成校验和绑定。执行时只能沿用 `query_ref` 并收紧预算，修改时间窗或业务过滤需重新规划。身份、授权和用途来自可信会话，托管任务另带 `run_id`。执行前由 [`data.query`](../../data/contracts/README.md#query) 重新检查，返回的实际 `snapshot_ref` 用于校验和重放。

`snapshot_group_ref` 是运行时分配的快照一致性约束。批次相同仍可能有分区覆盖写入。若来源支持固定快照，第一步锁定输入版本清单，后续查询拒绝漂移。若来源不能稳定重读，可在本次权限与预算内一次读取并保留一致的受控基础数据，再分别汇总。两条路径都不可行时，不合并两份结果做贡献分解。[数据服务的快照与交付约束](../../data/capabilities/query-planner.md#planning)负责校验实际读取结果。

上述指标请求只允许已登记的指标、维度、类型化过滤值和比较运算符。服务验证起止顺序、自然日历、定义生效区间、时区、实际数据可见时点和最大查询范围。计划、发布包和映射引用按受众裁剪，外部说明不能泄露明细或源端标识。

### 失败与恢复

| 情况 | 返回与处理 |
| --- | --- |
| 指标或角色有多种解释 | 指标搜索只返回可见列表，维度或实体解析有多个选项时返回 `NEEDS_CLARIFICATION`。Skill 只追问会改变结果的选项，确认前不生成最终计划 |
| 实际输入版本与计划组不一致 | `SNAPSHOT_MISMATCH`。停止跨结果计算。获准重跑时让两份结果都绑定同一快照，重新验证控制总量 |
| 只能读到局部历史 | `FIRST_PAYMENT_UNKNOWN`。说明缺少全局首付证据，允许改用经认证、已授权的标签。不得默默改成区域首购 |
| 汇总粒度过粗或关联膨胀 | `GRAIN_UNSUPPORTED` 或 `UNSAFE_JOIN`。指出缺失的键、分摊或预聚合条件。只有等价且获准的来源可以重新规划 |
| 指标版本不兼容 | `DEFINITION_VERSION_MISMATCH`。列出变更点与可回算时段，由任务确认对比方式 |
| 计划过期、失效或权限变化 | 这三种情况都由 `data.query` 报告。单纯到期是通用码 `REFERENCE_EXPIRED`，因定义变更或吊销而失效是数据服务的 `PLAN_EXPIRED`，两者都允许在原约束下重新规划。`ACCESS_DENIED` 停止，仅给可披露原因和追踪标识 |
| 查询成功但缺少渠道分区 | 质量工具正常返回 `BLOCK`。下游消费入口经 `CheckUse` 得到 `QUALITY_BLOCKED`，趋势、归因与正式报告都读不到该结果，等待补齐后从新快照复核 |

区分协议错误、工具执行失败和业务检查结果。协议错误用 JSON-RPC 错误响应。执行失败用 `isError: true` 返回脱敏业务错误码、是否可重试和追踪标识。执行成功时编排器仍需检查候选是否唯一、Schema 是否有效、质量状态是否允许继续。

<a id="catalog-v02"></a>

## 目录 v0.2 声明

| 工具 | `mode` | `execution` | 引用类输入及类别 | 领域错误码 |
| --- | --- | --- | --- | --- |
| `semantic.search_metrics` | `autonomous` | `sync` | `domain_ref`、`topic_ref` 为 `definition`，类别 `semantic.domain`、`semantic.topic` | 无 |
| `semantic.get_metric_definition` | `autonomous` | `sync` | `metric_ref`、`metric_id` 为 `definition`，类别 `semantic.metric` | `DEFINITION_UNAVAILABLE`、`DEFINITION_VERSION_MISMATCH` |
| `semantic.resolve_dimension` | `autonomous` | `sync` | `metric_ref` 为 `definition` | 上两项与 `GRAIN_UNSUPPORTED` |
| `semantic.generate_query` | `autonomous` | `sync` | `metric_refs` 为 `definition`。`query_template_ref` 为 `definition`，类别 `data.query_template` | `DEFINITION_VERSION_MISMATCH`、`GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`FIRST_PAYMENT_UNKNOWN`、`SNAPSHOT_UNAVAILABLE` |
| `semantic.resolve_entity` | `autonomous` | `sync` | `domain_ref`、`metric_ref` 为 `definition` | `DEFINITION_UNAVAILABLE`、`DEFINITION_VERSION_MISMATCH` |
| `semantic.get_metric_relationship` | `autonomous` | `sync` | `metric_ref`、`dimension_refs` 为 `definition`，类别 `semantic.metric`、`semantic.dimension` | 同 `resolve_dimension` |

`definition` 类引用的获准版本用 [`platform.list_refs`](../../../platform/contracts/README.md#platform-tools) 按类别发现，指标也可以用 `semantic.search_metrics` 按词检索。`semantic.generate_query` 是落库的计算工具，按规范化输入摘要去重，不接收 `idempotency_key`，也不声明 `IDEMPOTENCY_CONFLICT`。分页统一用 `limit` 与 `cursor`。

本服务对外产出的结果引用有两个。`query_ref` 由数据服务签发、经 `semantic.generate_query` 转交，是 `data.query` 的唯一来源。`path_ref` 由 `semantic.get_metric_relationship` 返回，是 `analytics.attribution` 的唯一来源。`semantic.resolve_dimension` 返回的 `path_ref` 是维度的关联路径，与指标分解路径同存于[关系表](../data-model.md#table-semantic-edge)，类型不同，不能互换。

<a id="events"></a>

## 事件

| 事件 | 发布模块与排序键 | 何时发布 | 已知订阅方 |
| --- | --- | --- | --- |
| `semantic.definition.changed` | SEMANTIC-01，`scope_id` | 一个作用域的发布包激活、回滚或撤销并在 CP01 登记成功后。载荷含激活代次、变更类型、新旧发布包和受影响的对象版本 | DATA-02、QUALITY-06、ANA-06、MON-06、CP06 |

事件经本域 Outbox 发出，封套与投递语义见[事件目录](../../../platform/contracts/README.md#event-catalog)。同一 `scope_id` 内按激活代次有序，消费方按事件标识去重。本服务订阅的事件及处理见[订阅的事件](#subscriptions)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `data.plan.invalidated` | DATA-02 | SEMANTIC-06 | 把 `logical_plan_ref` 与该 `query_ref` 的关联标为失效，后续 `generate_query` 重新取计划 | 事件标识。排序键 `query_ref` | 重试，超限入隔离转人工 | 无 |
| `data.asset.schema_changed` | DATA-01 | SEMANTIC-05 | 暂停受影响映射的新计划，登记待重验项 | 事件标识。排序键 `asset_ref` | 重试，超限入隔离转人工 | 无 |
| `memory.feedback.confirmed` | MEM-04 | SEMANTIC-01 | `feedback_kind` 为 `definition` 时，为 `target_ref` 指向的定义开立更正草稿并登记负责人。其余类别不处理 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.activated` | CP01 | SEMANTIC-01 | `owner_service` 为本服务时，把语义对象与发布包的新版本加入本域的可选版本索引，生效状态仍读自 CP01，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `semantic.definition.changed` |
| `platform.definition.retired` | CP01 | SEMANTIC-01 | `owner_service` 为本服务时，把语义对象与发布包的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `semantic.definition.changed` |
| `platform.definition.revoked` | CP01 | SEMANTIC-01 | `owner_service` 为本服务或本域引用了该版本时，阻止新绑定，逐一核实引用原版的任务 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `semantic.definition.changed` |
| `platform.grant.revoked` | CP02 | SEMANTIC-06 | 把该主体或用途名下的逻辑计划标为不可用 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `platform.resource.invalidated` | CP06 | SEMANTIC-05 | 按本域依赖清单找出由 `resource_ref` 派生的对象：暂停依赖该对象的映射。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `platform.erasure.requested` | CP06 | SEMANTIC-01 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置定义、术语、映射和逻辑计划中涉及的对象 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | 无 |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="admin"></a>

## 管理接口

下列接口由 `hi-api` 提供给指标管理流程和治理人员，不进入 MCP 目录，Agent 不可调用。每个接口都经 `Authorize` 鉴权并写审计。

| 接口 | 调用者 | 作用与对应迁移 |
| --- | --- | --- |
| `SubmitRelease` | 业务建模人员 | 冻结草案并提交评审，`DRAFT → IN_REVIEW`。带读取时的修订号做条件写，不符返回 `VERSION_CONFLICT` |
| `ReturnRelease` | 评审人 | 退回修订，`IN_REVIEW → DRAFT` |
| `ApproveRelease` | 业务负责人与数据负责人 | 校验通过后批准，`IN_REVIEW → APPROVED` |
| `ActivateRelease` | 语义服务维护人 | 向 CP01 登记激活代次，成功后发布 `semantic.definition.changed`。回滚是指向已批准旧包的一次新激活 |
| `RevokeRelease` | 治理负责人 | 紧急撤销，CP01 置 `REVOKED` 并发布变更事件 |
| `SuspendMapping` | 数仓负责人 | 暂停一份映射参与新计划。来源重建或等价证明失效时使用，恢复需重新批准 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 SEMANTIC-01 实现，不由人直接调用。按 `erasure_ref` 处置本域的定义、术语、映射和逻辑计划中涉及的对象。已发布定义的撤销仍走 `RevokeRelease`。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [SEMANTIC-01 的本域执行](../capabilities/definition-registry.md#erasure) |

状态全集与每条迁移的触发入口见[数据模型](../data-model.md#states)。

<a id="skills"></a>

## 从 Skills 组装经营分析 Agent

### 按交付物选择 Skill

Skill 负责安排业务步骤、何时澄清、何时停止和如何交付。MCP 工具负责有明确输入输出且可独立验证的操作。质量检查可以由 Skill 请求，结论只由质量服务签发，**强制只在服务端的消费入口经 CP02 `CheckUse` 完成**，鉴权和预算同样由服务端执行。宿主、Skill 和模板都不承担强制责任。以下约定复用[现有任务型 Skill](../../../skills/README.md#skill-review)，工具按实际分支调用。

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
4. 执行计划，核对实际快照、时效和分区覆盖，校验结果主键、金额单位和人数去重范围。`READY` 仅表示数据生产完成。缺少有效质量记录时先请求补检，返回 `BLOCK` 时只交付获准诊断。即使 Skill 漏了这一步，下游工具的消费入口也会以 `QUALITY_BLOCKED` 拒绝。
5. 输出实际采用的 `metric_ref`、`snapshot_ref`、`dataset_ref`、`quality_ref`、限制与说明。新查询关联 `query_ref`，复用时记录原生产引用及本次消费决定。若用户只问口径，读取定义后就可结束。

### 同一语义能力接给不同宿主

| 专家 Agent | 组合方式 | 默认可见范围示例 |
| --- | --- | --- |
| 外部口径助手 | 直接使用搜索和定义工具，需要历史出处时加 [`knowledge-lookup`](../../../skills/README.md#S12) | 已批准的指标、术语和说明。关闭数仓执行及内部血缘 |
| 区域经营助手 | [`metric-query`](../../../skills/README.md#S01) → [`metric-analysis`](../../../skills/README.md#S03) → 按需 [`report-generation`](../../../skills/README.md#S04) | 获准区域汇总、口径、质量和证据摘要。禁止返回客户键 |
| 内部经营调查助手 | 在经营助手基础上按需加入 [`attribution-analysis`](../../../skills/README.md#S07) 和 [`metric-reconciliation`](../../../skills/README.md#S13)，需要新样本时加 [`dataset-preparation`](../../../skills/README.md#S02) | 按岗位审批开放明细级对账，输出仍受接收者范围限制 |

宿主差异集中在身份传递、可用工具、数据范围和展示方式。同样的业务参数、口径、授权范围和快照应得到一致结果。工具白名单只限制可发起的操作，服务端还要逐次验证主体、用途、字段和最小分组等策略。
