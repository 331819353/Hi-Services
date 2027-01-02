# 数据服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](data.yaml) · [版本追踪](../../../roadmap/traceability.md#data)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](data.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#data)

[list_sources](#list_sources) · [search_tables](#search_tables) · [get_schema](#get_schema) · [query](#query) · [get_dataset](#get_dataset) · [get_lineage](#get_lineage) · [read_file](#read_file) · [目录声明](#catalog-v02) · [挂起结果](#async) · [事件](#events) · [内部接口](#internal) · [管理接口](#admin)

与[总架构中的数据服务分工](../../../architecture/README.md#data)一致。P0 先提供五个工具，P1 再增加血缘查询和文件读取。以下为建议契约，工具尚未上线。七个工具都是 `autonomous`，在首个生产激活前按 [R4](../../../architecture/revision-v0.4.md#closure) 就地修订 v1。

<a id="list_sources"></a>

### `data.list_sources`

P0 v1 · 读 · [DATA-01 来源与资产目录](../capabilities/catalog.md) · [工作包与用例](../../../roadmap/traceability.md#data.list_sources-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 业务域、来源类型、所需能力 |
| 输出和使用边界 | 可发现的来源 ID、类型、能力和限制。隐藏连接串、凭据和不可见源 |
| 入口及依赖 | [DATA-01](../capabilities/catalog.md) |
| Skill 与直调 | 已获准的目录直调，[`metric-query`](../../../skills/README.md#S01) 可按需发现 |
| 交付要求 | 空条件列当前身份可发现的来源，不枚举隐藏项 |

<a id="search_tables"></a>

### `data.search_tables`

P0 v1 · 读 · [DATA-01 来源与资产目录](../capabilities/catalog.md) · [工作包与用例](../../../roadmap/traceability.md#data.search_tables-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 来源范围、业务词、库名、粒度线索、分页参数 |
| 输出和使用边界 | 获准的表或视图候选、说明、资产引用及匹配依据。命中名称仍需结构与语义核验 |
| 入口及依赖 | [DATA-01](../capabilities/catalog.md) |
| Skill 与直调 | 目录直调、[`metric-query`](../../../skills/README.md#S01) |
| 交付要求 | 按业务词查候选，不能仅凭命中名称就绑定指标 |

<a id="get_schema"></a>

### `data.get_schema`

P0 v1 · 读 · [DATA-01 来源与资产目录](../capabilities/catalog.md) · [工作包与用例](../../../roadmap/traceability.md#data.get_schema-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 物理对象引用、目标结构版本 |
| 输出和使用边界 | 已授权字段、类型、键、分区、单位及属性依据，区分登记约束与实测状态 |
| 入口及依赖 | [DATA-01](../capabilities/catalog.md) |
| Skill 与直调 | 结构直调、[`dataset-preparation`](../../../skills/README.md#S02) |
| 交付要求 | 区分登记、实测和未知键约束。实测必须附证据 |

<a id="query"></a>

### `data.query`

P0 v1 · 算 · [DATA-03 读取执行与快照](../capabilities/query-executor.md) · [工作包与用例](../../../roadmap/traceability.md#data.query-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 已绑定时间窗和参数的 `query_ref`、可收紧的预算。`query_ref` 是 `result` 类引用，只能来自 `semantic.generate_query` 的输出 |
| 输出和使用边界 | 精确结果版本、实际结构与范围、快照和执行记录。变更已绑定的时间范围需要新的计划。计划绑定[控制量用途的取数模板](#source-controls)时，另返回源表控制总量 `controls_ref` 与 `controls` |
| 入口及依赖 | [DATA-03](../capabilities/query-executor.md) → 02、05、06。入口先经 `CheckUse` 核对来源的使用许可 |
| Skill 与直调 | [`metric-query`](../../../skills/README.md#S01) 或获准的已绑定计划 |
| 交付要求 | 完整正式结果引用、实际快照、执行身份和结构。`quality_refs` 可暂为空。`async_capable`，期限内未完成或终态未知时返回[挂起结果](#async) |

<a id="get_dataset"></a>

### `data.get_dataset`

P0 v1 · 读 · [DATA-05 数据集登记与生命周期](../capabilities/dataset.md) · [工作包与用例](../../../roadmap/traceability.md#data.get_dataset-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `dataset_ref`，按需提供 `preview.columns` 和 `preview.max_rows`。不带 `preview` 时仅返回可见元数据 |
| 输出和使用边界 | 返回结构、键、范围、保留期、可见质量摘要和可选脱敏预览，显式标记采样或截断 |
| 入口及依赖 | [DATA-05](../capabilities/dataset.md) → 04 |
| Skill 与直调 | 已有版本可直调，[`metric-analysis`](../../../skills/README.md#S03)、[`report-review`](../../../skills/README.md#S05) 等按需核对 |
| 交付要求 | 元数据按用途裁剪。预览是消费入口，服务端先调用 `CheckUse`，未放行时返回 `QUALITY_BLOCKED`。放行后 `preview.use_decision_ref` 记录本次决定。预览引用绑定本次身份、列、行数、采样、时限与截断标记。预览不接收业务筛选条件，交付符合条件的完整子集须走[加工变换](../../processing/contracts/README.md#transform) |

<a id="get_lineage"></a>

### `data.get_lineage`

P1 v1 · 读 · [DATA-06 血缘与影响查找](../capabilities/lineage.md) · [工作包与用例](../../../roadmap/traceability.md#data.get_lineage-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `dataset_ref` 或 `asset_ref` 二选一、方向、深度限制。数据集引用是 `result` 类，资产引用是 `definition` 类 |
| 输出和使用边界 | 授权可见的来源、字段、快照、变换和依赖边，数据取自 CP06 索引，`index_revision` 指明所依据的索引修订。对不可见节点执行裁剪 |
| 入口及依赖 | [DATA-06](../capabilities/lineage.md) → [CP06](../../../platform/capabilities/lineage.md#lineage) |
| Skill 与直调 | [`metric-reconciliation`](../../../skills/README.md#S13) 或获准的溯源直调 |
| 交付要求 | 受限边、方向、深度与可见分页。无完整证据时不推断不存在上游 |

<a id="read_file"></a>

### `data.read_file`

P1 v1 · 算 · [DATA-04 文件读取与受限探查](../capabilities/file-reader.md) · [工作包与用例](../../../roadmap/traceability.md#data.read_file-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 精确 `file_ref`、`format` 和 `parse_profile_ref`，两者都是 `definition` 类引用，类别 `data.file` 与 `data.parse_profile`。Excel 必须指定 `worksheet`，CSV 禁止指定工作表 |
| 输出和使用边界 | 输出数据集、解析统计与受限诊断引用。遇到歧义不得自行丢行或修订金额 |
| 入口及依赖 | [DATA-04](../capabilities/file-reader.md) → 03、05、06 |
| Skill 与直调 | 登记文件可直调，[`dataset-preparation`](../../../skills/README.md#S02) 可接续变换 |
| 交付要求 | 返回文件精确版本、解析行数、异常依据与数据集，不自动丢行。`async_capable`，大文件可返回[挂起结果](#async) |

## 跨入口约束与错误处理

`data.query` 和 `data.get_dataset` 的 `grain: []` 都代表全局聚合，至多返回一行。空集合是否产生零值或空行由聚合定义决定。元数据按权限未披露 `grain` 时不能推断为全局聚合。

只读目录、执行与保存分别授权。预览凭据、计划管理、运行中止、结果登记和回收属于内部能力。跨任务数据集搜索仍是[待评审提案](#mcp)，本期不增加入口。`data.get_dataset` 的状态全集供受限治理视图使用，普通业务调用不允许以状态差异发现无权对象。状态含 `REGISTERING` 与 `QUARANTINED`，前者表示生产方已提交清单、尚未确认本域提交，后者表示版本被隔离，两者都不可消费。

错误码按[平台登记](../../../platform/contracts/README.md#error-codes)分层。通用码对所有工具隐含适用，工具的 `errors` 只列领域码。本服务拥有 `PLAN_EXPIRED`、`SCHEMA_CHANGED`、`FILE_FORMAT_INVALID`、`LINEAGE_UNAVAILABLE`，以及供其他服务引用的共享码 `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH`。

| 错误组 | 处理方式 |
| --- | --- |
| 通用码 `ACCESS_DENIED`、`QUALITY_BLOCKED`、`REFERENCE_EXPIRED` | 拒绝相关读取，依授权仅返回可披露原因。缺检查则请求检查后重试，引用过期需重评重算依据 |
| 通用码 `CURSOR_INVALID`，领域码 `PLAN_EXPIRED`、`SCHEMA_CHANGED` | 重新取得同范围目录、计划或结构。新旧分页不能拼接。`PLAN_EXPIRED` 只表示计划因定义变更、结构修订或吊销而失效，单纯到期是 `REFERENCE_EXPIRED` |
| `SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH` | 停止合并，按批准的新清单重做完整关联组 |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`FILE_FORMAT_INVALID` | 核实输入结构或变换约束，禁止自选去重方式或修正原文件 |
| 通用码 `BUDGET_EXCEEDED`、`DEADLINE_EXCEEDED`、`TEMPORARILY_UNAVAILABLE` | 预算不足时评估等价路径。超过期限和依赖暂不可用按登记的重试规则处理。终态未知不是错误码，服务端返回[挂起结果](#async)并自行对账 |
| `LINEAGE_UNAVAILABLE` | 停止依赖完整血缘的影响判定，保留当前能独立核实的记录 |

## 业务调用与返回示例

**建议扩展，待评审**　`data.search_datasets` 适合跨会话发现已经交付的结果。输入目标口径、范围、粒度、时效和必要字段，输出可见候选、匹配类型、缺少条件及可用期限。候选需要在消费时重新验证。P0 先复用本次运行已知的引用，待跨任务需求得到验证后再评估独立工具。该提案不计入总架构 v0.3 的 76 个工具。

基础探查可先走受限预览或登记统计模板。计划校验、SQL 编译、权限判断、缓存匹配、自动登记和回收属于内部能力。查看和取消长任务用平台工具 `platform.get_task` 与 `platform.cancel_task`，数据服务不另设任务工具。

### 一次正式取数的请求与响应

示例中[语义服务的计划生成工具](../../semantic/contracts/README.md#mcp) [`semantic.generate_query`](../../semantic/contracts/README.md#generate_query) 已将[对账场景](../architecture.md#case)的时间窗、`EAST`、`east_new_asof@1`、可用来源、投影列和 `retail_close_20260701` 批次要求绑定到 `q_east90_01`。`data.query` 只接收该引用和可下调的资源上限。示例用量用于说明字段含义。

```json
{
  "jsonrpc": "2.0",
  "id": 31,
  "method": "tools/call",
  "params": {
    "name": "data.query",
    "arguments": {
      "query_ref": "q_east90_01",
      "limits": {"max_scan_bytes": 104857600, "timeout_seconds": 60}
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 31,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "已生成 7 行客户级对账结果，待核对来源完整性和计算。"}
    ],
    "structuredContent": {
      "query_ref": "q_east90_01",
      "execution_id": "exec_east90_01",
      "dataset_ref": "ds_east90_customer@1",
      "snapshot_ref": "snap_east90_01",
      "actual_batch": "retail_close_20260701",
      "grain": ["payer_id"],
      "columns": ["payer_id", "first_paid_at", "paid_minor", "refund_minor", "net_minor"],
      "row_count": 7,
      "complete": true,
      "state": "READY",
      "quality_refs": [],
      "scanned_bytes": 4194304,
      "expires_at": "2026-07-08T09:00:00+08:00"
    }
  }
}
```

该响应交给发起调用的一方。这是一次直调，没有 `run_id`，调用记录由 CP07 按 `call_id` 保存。`complete` 只表示执行结果未截断，`READY` 只表示生产完成。`quality_refs` 为空时仍待核验。预览、缓存命中、分析和导出这些消费入口各自调用 `CheckUse`，没有有效结论时返回 `QUALITY_BLOCKED`，不依赖调用方自觉。也不得向无权调用方泄露字段、行数或对象是否存在。[数据集契约](../capabilities/dataset.md#dataset)展示同一版本完成复核后的登记记录。宿主验证 `structuredContent`、批次、粒度和当前有效的检查记录，再按用途决定可交付范围。计划执行许可与结果读取期限分别校验。

输入 Schema 要求 `query_ref` 为非空字符串。选填 `limits` 时至少提供 `max_scan_bytes`、`timeout_seconds`、`max_rows` 之一，每项均为正整数，禁止未声明参数。用户身份、授权和用途来自接入层签发的受信上下文，托管任务另带运行和步骤标识。`data.query` 是落库的计算工具，服务端按调用者范围和规范化入参摘要去重，不接收 `idempotency_key`。禁止通过工具参数提交凭据、任意 SQL 或自称已获批准。JSON-RPC 的 `id` 只用于请求响应配对，不能当作业务幂等键。

### 常见失败与恢复

协议错误按 JSON-RPC 处理。工具执行失败使用 `isError: true` 和脱敏的错误码、可否重试及追踪标识。业务检查发现问题时，检查工具可以正常执行并返回 `BLOCK`。

| 情况 | 建议处理 |
| --- | --- |
| `ACCESS_DENIED` | 停止本次受限读取，不暴露表名和客户信息。若允许提供区域汇总，另按获准范围规划 |
| `REFERENCE_EXPIRED`、`PLAN_EXPIRED` 或 `SCHEMA_CHANGED` | 重新调用 `semantic.generate_query` 并确认定义、参数和字段映射保持兼容，禁止直接修改原计划 |
| `SNAPSHOT_UNAVAILABLE` 或 `SNAPSHOT_MISMATCH` | 标明缺失的重放条件或实际版本冲突。不能使用不匹配的版本继续。经确认按新批次重算整组受影响的查询并保留差异 |
| `GRAIN_UNSUPPORTED` 或 `UNSAFE_JOIN` | 指明缺失的支付键、首付标签或退款预聚合步骤，退回规划方 |
| `BUDGET_EXCEEDED` | 评估已验证的等价汇总或复用路径。缩短时间窗等业务范围变化需要确认 |
| 返回挂起结果 | 按 `poll_after` 调用 `platform.get_task`。任务状态为 `WAITING_RECONCILIATION` 时后端终态未知，服务端正在对账。用相同入参重调会得到同一 `task_ref`，不会产生两份副本 |
| 数据集引用 `REFERENCE_EXPIRED` | 核验保留政策、原快照与重算条件。不能静默指向其他版本 |
| `QUALITY_BLOCKED` | 响应列出缺失或未通过的检查。请求对应的质量工具后重试。结论为 `BLOCK` 时停止消费 |

<a id="catalog-v02"></a>

## 目录 v0.2 声明

| 工具 | `execution` | 引用类输入 | 领域错误码 |
| --- | --- | --- | --- |
| `data.list_sources` | `sync` | `domain_ref` 为 `definition`，类别 `semantic.domain` | 无 |
| `data.search_tables` | `sync` | `source_ref` 为 `definition`，类别 `data.source` | 无 |
| `data.get_schema` | `sync` | `object_ref` 为 `definition`，类别 `data.object` | `SCHEMA_CHANGED` |
| `data.query` | `async_capable` | `query_ref` 为 `result`，来源 `semantic.generate_query`。输出可选 `controls_ref`，见[源表控制总量](#source-controls) | `PLAN_EXPIRED`、`SCHEMA_CHANGED`、`SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH`、`GRAIN_UNSUPPORTED`、`UNSAFE_JOIN` |
| `data.get_dataset` | `sync` | `dataset_ref` 为 `result`，来源是 `data.query`、`data.read_file` 和六个加工工具 | 无 |
| `data.get_lineage` | `sync` | `dataset_ref` 为 `result`。`asset_ref` 为 `definition`，类别 `data.asset` | `LINEAGE_UNAVAILABLE` |
| `data.read_file` | `async_capable` | `file_ref`、`parse_profile_ref` 为 `definition`，类别 `data.file`、`data.parse_profile` | `FILE_FORMAT_INVALID`、`SCHEMA_CHANGED` |

`definition` 类引用的获准版本用 [`platform.list_refs`](../../../platform/contracts/README.md#platform-tools) 按类别发现。来源和物理对象也可以用 `data.list_sources`、`data.search_tables` 按条件检索，这两个工具返回的 `source_ref`、`object_ref`、`asset_ref` 同样是登记定义，不是运行时结果。本服务登记的类别还有 `data.query_template` 与 `data.dataset_space`，分别供 `semantic.generate_query` 和 `processing.create_dataset` 使用。分页统一用 `limit` 与 `cursor`。

<a id="source-controls"></a>

### 源表控制总量

质量复核要求独立控制量优先取源表控制总量、独立计算或已批准基准。加工工具输出的 `controls_ref` 与被检结果出自同一条变换路径，只能证明变换前后守恒。`data.query` 提供加工之外的另一条路径。

| 项目 | 约定 |
| --- | --- |
| 怎样取得 | 数仓负责人把控制量取数登记为[取数模板](../capabilities/query-planner.md#planning)，模板用途为 `control_total`，固定源资产、范围键和每个控制量的名称与单位。调用方用 `platform.list_refs` 选模板，经 `semantic.generate_query` 绑定参数得到 `query_ref`，再调用 `data.query` |
| 返回什么 | 除常规输出外返回 `controls_ref` 和 `controls`。`controls` 每项是名称 `name`、单位 `unit`、值 `value` 的通用三元组，金额用最小货币单位并带 `currency`，见[决议 P7](../../../architecture/revision-v0.4.md#protocol)。两个字段同时出现或同时缺省。其他模板的计划不返回 |
| 谁登记 | [DATA-03](../capabilities/query-executor.md#source-controls) 按模板逐项取数并绑定实际快照，[DATA-05](../capabilities/dataset.md#source-controls) 登记到 [`data_control_set`](../data-model.md#table-data-control-set)，来源类别记为 `SOURCE` |
| 与加工侧的区别 | 源表控制总量直接读源资产，不经过任何变换步骤。加工侧控制量由变换运行产生，来源类别为 `TRANSFORM`，绑定 `transform_ref` |
| 谁来用 | [`quality.validate_dataset`](../../quality/contracts/README.md#validate_dataset)、[`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation) 的 `controls_refs`，以及 `processing.aggregate` 按已证实的零输出时的证明。是否算独立由质量服务按[来源独立性](../../quality/capabilities/reconciliation.md#independence)判断 |

例如按模板 `tpl_store_sku_control@1` 取 6 月 8 日试点门店的应有在售对数，`data.query` 在结果里追加：

```json
{
  "controls_ref": "ctrl_store_sku_08",
  "controls": [
    {"name": "eligible_pairs.count", "unit": "pair", "value": 200}
  ]
}
```

数值是示意，不对应场景算例。

<a id="async"></a>

## 挂起结果与未知终态

`data.query` 与 `data.read_file` 声明 `execution: async_capable`。期限内拿不到领域结果时，返回公共的[挂起结果](../../../platform/contracts/README.md#platform-tools)，其中只有 `task_ref` 和 `poll_after`，不含部分数据。

| 情形 | 服务端行为 | 调用方做什么 |
| --- | --- | --- |
| 作业仍在运行 | 任务为 `RUNNING`。轮询计时器取得后端回执后登记结果 | `poll_after` 之后调用 `platform.get_task` |
| 后端终态未知 | 执行记录为 `UNKNOWN`，任务为 `WAITING_RECONCILIATION`。对账计时器按提交令牌核实 | 继续查询任务。不改参数重提，相同入参的重调返回同一 `task_ref` |
| 调用方不再需要结果 | `platform.cancel_task` 触发取消。取消前已完成的仍按成功登记 | 读 `cancel_state`，不把 `REQUESTED` 当成已终止 |
| 对账超过期限 | 责任人经[管理接口](#admin) `ResolveExecution` 落定，任务进入 `FAILED` 或 `SUCCEEDED` | 按终态处理 |

终态为 `SUCCEEDED` 时，`platform.get_task` 的 `result.content` 就是本工具的领域结果，仍满足 `complete: true` 与 `state: READY`。领域输出里没有“未知”分支，未知只存在于任务状态中。执行状态机见[数据模型](../data-model.md#states)。

<a id="events"></a>

## 事件

| 事件 | 发布模块与排序键 | 何时发布 | 已知订阅方 |
| --- | --- | --- | --- |
| `data.dataset.state_changed` | DATA-05，`dataset_ref` | 数据集版本每次状态迁移，载荷含前后状态、目录修订和原因码 | DATA-05、PROCESSING-05、QUALITY-06、ANA-06、VIS-06、CP02、CP03、CP06 |
| `data.plan.invalidated` | DATA-02，`query_ref` | 查询计划因定义变更、结构修订或吊销而失效 | SEMANTIC-06、CP03 |
| `data.asset.schema_changed` | DATA-01，`asset_ref` | 资产的物理结构或契约版本发生不兼容变化 | DATA-02、SEMANTIC-05、QUALITY-06、CP06 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。封套与投递语义见[事件目录](../../../platform/contracts/README.md#event-catalog)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `data.dataset.state_changed` | DATA-05 | DATA-05 | 上游版本进入 `QUARANTINED`、`EXPIRED` 或已销毁时，把由它派生的数据集版本移入 `QUARANTINED`。其余迁移不处理 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `data.dataset.state_changed` |
| `data.asset.schema_changed` | DATA-01 | DATA-02 | 按绑定的资产反查，把受影响的查询计划置为 `INVALIDATED` | 事件标识。排序键 `asset_ref` | 重试，超限入隔离转人工 | `data.plan.invalidated` |
| `memory.feedback.confirmed` | MEM-04 | DATA-01 | `feedback_kind` 为 `source` 时，把 `target_ref` 指向的来源或资产标为待更正并通知资产负责人 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工 | 无 |
| `processing.package.revoked` | PROCESSING-06 | DATA-05 | 把由该包产出、落在撤销范围内的已提交数据集版本移入 `QUARANTINED` | 事件标识。排序键 `package_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `data.dataset.state_changed` |
| `quality.attestation.revoked` | QUALITY-06 | DATA-05 | 终止凭该结论放行的活跃读取租约，分页读取停在上一个完整页面 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `semantic.definition.changed` | SEMANTIC-01 | DATA-02 | 按计划保存的语义对象版本反查 `changed_refs`，把引用旧版本的查询计划置为 `INVALIDATED` | 事件标识。排序键 `scope_id` | 重试，超限入隔离转人工 | `data.plan.invalidated` |
| `platform.definition.activated` | CP01 | DATA-01 | `owner_service` 为本服务时，把来源、资产、取数模板与解析契约的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | DATA-01 | `owner_service` 为本服务时，把来源、资产、取数模板与解析契约的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | DATA-01 | `owner_service` 为本服务或本域引用了该版本时，来源或资产下线，取数模板与解析契约停止绑定，转交 DATA-02 使引用它的计划失效 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `data.plan.invalidated` |
| `platform.grant.revoked` | CP02 | DATA-05 | 终止该授权名下的读取租约与结果页游标，按授权范围登记的数据集版本停止复用 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | 无 |
| `platform.resource.invalidated` | CP06 | DATA-05 | 按本域依赖清单找出由 `resource_ref` 派生的对象：数据集版本移入 `QUARANTINED`，终止读取租约。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `data.dataset.state_changed` |
| `platform.erasure.requested` | CP06 | DATA-05 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置数据集版本及副本、结果页、快照清单和域内血缘边 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `data.dataset.state_changed` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="internal"></a>

## 内部接口

下列接口只在受信网络内提供给其他领域服务，不进入 MCP 目录。每次调用内嵌 `CallContext` 并重新鉴权。

| 接口 | 提供模块 → 调用方 | 用途 |
| --- | --- | --- |
| `BindPlan` | DATA-02 ← 语义服务 | 接收逻辑计划和候选映射，完成物理绑定，签发并保存 `query_ref`。按逻辑计划身份幂等 |
| `GetPlanStatus` | DATA-02 ← 语义服务 | 响应丢失后按逻辑计划身份核实绑定结果 |
| `ReserveDataset` | DATA-05 ← 加工等生产方 | 预留 `dataset_ref` 与暂存位置，版本进入 `CREATING`。按 `(producer, request_key, output_slot)` 幂等 |
| `SubmitManifest` | DATA-05 ← 生产方 | 提交输出清单、结构、粒度、上游版本和内容摘要，版本进入 `REGISTERING` |
| `CommitDataset` | DATA-05 ← 生产方 | 生产方确认本域记录已提交，版本进入 `READY`。可重复调用，摘要不符时拒绝 |
| `AbortDataset` | DATA-05 ← 生产方 | 运行失败或取消，版本进入 `FAILED`，暂存内容待清理 |

数据服务不回调生产方。生产方没有确认时，由数据侧的提交期限计时器把版本移入 `QUARANTINED`，依赖方向保持为生产方指向数据服务。完整协议见[数据集登记](../capabilities/dataset.md#registration)。

<a id="admin"></a>

## 管理接口

下列接口由 `hi-api` 提供给数据负责人和治理人员，不进入 MCP 目录，Agent 不可调用。每个接口都经 `Authorize` 鉴权并写审计，带读取时的修订号做条件写，不符返回 `VERSION_CONFLICT`。

| 接口 | 调用者 | 作用与对应迁移 |
| --- | --- | --- |
| `RevokePlan` | 数据负责人 | 吊销查询计划，`ACTIVE → REVOKED` |
| `ResolveExecution` | 数据平台值班 | 对账期限后落定未知执行，`UNKNOWN → SUCCEEDED` 或 `FAILED`，须附后端证据 |
| `ReleaseSnapshotGroup` | 数据负责人 | 提前释放快照组 |
| `QuarantineDataset` | 数据负责人、治理负责人 | 隔离一个版本并记录原因，`READY → QUARANTINED` |
| `ReleaseDataset` | 数据负责人 | 复核后放行，`QUARANTINED → READY`。放行不替代质量结论 |
| `DiscardDataset` | 数据负责人 | 废弃隔离中的版本 |
| `ArchiveDataset` | 数据负责人 | 归档到期或不再使用的版本 |
| `RegisterQueryTemplate`、`RegisterParseProfile` | 数仓负责人 | 提交取数模板或解析契约的新版本并送审。激活与退役在 CP01 登记 |
| `SubmitAssetDefinition` | 获准作者提交，数据负责人评审，连接范围另经安全负责人核对 | DATA-01 接收 `data.source` 或 `data.asset` 候选定义，检查来源归属、版本、字段契约和凭据引用。支持[提交前预演](../../../delivery/README.md#preview)。只登记元数据，不代替实际读取授权 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 DATA-05 实现，不由人直接调用。按 `erasure_ref` 处置本域的数据集版本及副本、结果页、快照清单和域内血缘边。受保留义务约束的对象回报 `RETAINED`。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [DATA-05 的本域执行](../capabilities/dataset.md#erasure) |

<a id="skills"></a>

## Skills 如何组合这些能力

### 按交付物组织任务

复用[总架构中的任务型 Skills](../../../skills/README.md#skill-review)。明确的单次查表、读结构、看预览或读取登记文件可以直接调用相应工具。建立新任务入口的依据是独立的交付物和可验证的业务判断。

| Skill | 在本例中的职责 | 典型工具与退出条件 |
| --- | --- | --- |
| [`metric-query`](../../../skills/README.md#S01)　P0 | 澄清累计净额与七日净额，检查已有引用，选择合格资产并获取数据 | [`semantic.get_metric_definition`](../../semantic/contracts/README.md#get_metric_definition)、[`semantic.resolve_dimension`](../../semantic/contracts/README.md#resolve_dimension)、[`semantic.generate_query`](../../semantic/contracts/README.md#generate_query)、`data.query`、`data.get_dataset`。缺全局首付依据时停止 |
| [`dataset-preparation`](../../../skills/README.md#S02)　P0 起 | 复用输入构造新样本，核对关联前后粒度和金额 | [`processing.transform`](../../processing/contracts/README.md#transform)、[`processing.aggregate`](../../processing/contracts/README.md#aggregate)，P1 加入 [`processing.join`](../../processing/contracts/README.md#join)。标准计划已给出 7 行时跳过 |
| [`metric-reconciliation`](../../../skills/README.md#S13)　P1 | 定位报表差异发生在口径、快照、关联还是汇总 | `data.get_lineage`、[`quality.reconcile_metrics`](../../quality/contracts/README.md#reconcile_metrics)。不同时点先解释差异再对账 |
| [`metric-analysis`](../../../skills/README.md#S03)　P0 | 用可比的时间序列计算变化，区分金额与比率 | [`analytics.trend`](../../analytics/contracts/README.md#trend)、[`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation)。只有 90 天客户合计时，先补取分期结果 |
| [`attribution-analysis`](../../../skills/README.md#S07)　P1 | 追问哪个渠道贡献了变化，判断分组是否可加 | [`semantic.get_metric_relationship`](../../semantic/contracts/README.md#get_metric_relationship)、[`analytics.attribution`](../../analytics/contracts/README.md#attribution)。本例最终表缺渠道，要返回支付粒度补取 |
| [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)　P0 | 分别生成草稿、独立核对数字和引文 | [`visualization.render_report`](../../visualization/contracts/README.md#render_report)、[`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence)。仅使用获准的证据和展示范围 |

这里的阶段表示 Skill 首次计划交付的时间。90 天案例需要多表关联、退款预聚合和对账能力，完整流程在 P1 验收。源就绪、数据集、计算和报告检查由 Skill 按清单请求，质量服务签发结论，**强制只在消费入口经 `CheckUse` 完成**。缺少有效记录时消费入口返回 `QUALITY_BLOCKED`，调用方再请求对应的质量工具。

### 在三个 Agent 之间传递结果

| 接收方 | 可以得到什么 | 不足时怎么办 |
| --- | --- | --- |
| 内部财务对账 Agent | 经授权的 `ds_east90_customer@1`、检查结果和受限血缘 | 需要逐笔退款时另查支付级证据，客户级结果没有原始退款键 |
| 区域经营 Agent | 从获准渠道取得的区域汇总、口径及截止时刻 | 核对最小分组策略。未取得明细权限时不传客户级引用 |
| 外部口径助手 | 获批的指标定义、术语和口径差异 | 不开放数仓执行和内部血缘。需要数据时由有权宿主另行发起任务 |

调用方在任务上下文中传递输入引用、所需粒度、交付目的和预期输出。接收服务按自身和发起人的有效委托范围重新鉴权。即使两个 Agent 由同一人发起，也需遵守各自的工具白名单和数据用途限制。
