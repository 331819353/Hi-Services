# 数据服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](data.yaml) · [版本追踪](../../../roadmap/traceability.md#data)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](data.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#data)

[list_sources](#list_sources) · [search_tables](#search_tables) · [get_schema](#get_schema) · [query](#query) · [get_dataset](#get_dataset) · [get_lineage](#get_lineage) · [read_file](#read_file)

与[总架构中的数据服务分工](../../../architecture/README.md#data)一致。P0 先提供五个工具，P1 再增加血缘查询和文件读取。以下为建议契约，工具尚未上线。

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
| 关键输入 | 已绑定时间窗和参数的 `query_ref`、可收紧的预算 |
| 输出和使用边界 | 精确结果版本、实际结构与范围、快照和执行记录。变更已绑定的时间范围需要新的计划 |
| 入口及依赖 | [DATA-03](../capabilities/query-executor.md) → 02、05、06 |
| Skill 与直调 | [`metric-query`](../../../skills/README.md#S01) 或获准的已绑定计划 |
| 交付要求 | 完整正式结果引用、实际快照、执行身份和结构。`quality_refs` 可暂为空 |

<a id="get_dataset"></a>

### `data.get_dataset`

P0 v1 · 读 · [DATA-05 数据集登记与生命周期](../capabilities/dataset.md) · [工作包与用例](../../../roadmap/traceability.md#data.get_dataset-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `dataset_ref`，按需提供 `preview.columns` 和 `preview.max_rows`。不带 `preview` 时仅返回可见元数据 |
| 输出和使用边界 | 返回结构、键、范围、保留期、可见质量摘要和可选脱敏预览，显式标记采样或截断 |
| 入口及依赖 | [DATA-05](../capabilities/dataset.md) → 04 |
| Skill 与直调 | 已有版本可直调，[`metric-analysis`](../../../skills/README.md#S03)、[`report-review`](../../../skills/README.md#S05) 等按需核对 |
| 交付要求 | 元数据按用途裁剪。预览引用绑定本次身份、列、行数、采样、时限与截断标记。预览不接收业务筛选条件，交付符合条件的完整子集须走[加工变换](../../processing/contracts/README.md#transform) |

<a id="get_lineage"></a>

### `data.get_lineage`

P1 v1 · 读 · [DATA-06 血缘与影响查找](../capabilities/lineage.md) · [工作包与用例](../../../roadmap/traceability.md#data.get_lineage-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 表或数据集引用、方向、深度限制 |
| 输出和使用边界 | 授权可见的来源、字段、快照、变换和依赖边。对不可见节点执行裁剪 |
| 入口及依赖 | [DATA-06](../capabilities/lineage.md) |
| Skill 与直调 | [`metric-reconciliation`](../../../skills/README.md#S13) 或获准的溯源直调 |
| 交付要求 | 受限边、方向、深度与可见分页。无完整证据时不推断不存在上游 |

<a id="read_file"></a>

### `data.read_file`

P1 v1 · 算 · [DATA-04 文件读取与受限探查](../capabilities/file-reader.md) · [工作包与用例](../../../roadmap/traceability.md#data.read_file-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 精确 `file_ref`、`format` 和 `parse_profile_ref`。Excel 必须指定 `worksheet`，CSV 禁止指定工作表 |
| 输出和使用边界 | 输出数据集、解析统计与受限诊断引用。遇到歧义不得自行丢行或修订金额 |
| 入口及依赖 | [DATA-04](../capabilities/file-reader.md) → 03、05、06 |
| Skill 与直调 | 登记文件可直调，[`dataset-preparation`](../../../skills/README.md#S02) 可接续变换 |
| 交付要求 | 返回文件精确版本、解析行数、异常依据与数据集，不自动丢行 |

## 跨入口约束与错误处理

`data.query` 和 `data.get_dataset` 的 `grain: []` 都代表全局聚合，至多返回一行。空集合是否产生零值或空行由聚合定义决定。元数据按权限未披露 `grain` 时不能推断为全局聚合。

只读目录、执行与保存分别授权。预览凭据、计划管理、运行中止、结果登记和回收属于内部能力。跨任务数据集搜索仍是[待评审提案](#mcp)，本期不增加入口。`data.get_dataset` 的状态全集供受限治理视图使用，普通业务调用不允许以状态差异发现无权对象。

| 错误组 | 处理方式 |
| --- | --- |
| `ACCESS_DENIED`、`QUALITY_BLOCKED`、`DATASET_EXPIRED` | 拒绝相关读取，依授权仅返回可披露原因。缺检查则补检，过期需重评重算依据 |
| `CURSOR_EXPIRED`、`PLAN_EXPIRED`、`SCHEMA_CHANGED` | 重新取得同范围目录、计划或结构。新旧分页不能拼接 |
| `SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH` | 停止合并，按批准的新清单重做完整关联组 |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`FILE_FORMAT_INVALID` | 核实输入结构或变换约束，禁止自选去重方式或修正原文件 |
| `BUDGET_EXCEEDED`、`UPSTREAM_TIMEOUT`、`EXECUTION_UNKNOWN` | 已提交任务先对账，再决定等待、中止或获准重试 |
| `LINEAGE_UNAVAILABLE` | 停止依赖完整血缘的影响判定，保留当前能独立核实的记录 |

## 业务调用与返回示例

**建议扩展，待评审**　`data.search_datasets` 适合跨会话发现已经交付的结果。输入目标口径、范围、粒度、时效和必要字段，输出可见候选、匹配类型、缺少条件及可用期限。候选需要在消费时重新验证。P0 先复用本次运行已知的引用，待跨任务需求得到验证后再评估独立工具。该提案不计入总架构 v0.3 的 76 个工具。

基础探查可先走受限预览或登记统计模板。计划校验、SQL 编译、权限判断、缓存匹配、自动登记和回收属于内部能力。需要自主查看、取消长任务时，再按独立交付价值评审开放范围。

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
      "run_id": "run_east90_01",
      "query_ref": "q_east90_01",
      "execution_id": "exec_east90_01",
      "dataset_ref": "ds_east90_customer@1",
      "snapshot_ref": "snap_east90_01",
      "actual_batch": "retail_close_20260701",
      "grain": ["payer_id"],
      "columns": ["payer_id", "first_paid_at", "paid_fen", "refund_fen", "net_fen"],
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

该响应供具备相应核验权限的可信宿主使用。`complete` 只表示执行结果未截断，`READY` 只表示生产完成。`quality_refs` 为空时仍待核验，不得向业务消费者开放预览、缓存命中或导出，也不得向无权调用方泄露字段、行数或对象是否存在。[数据集契约](../capabilities/dataset.md#dataset)展示同一版本完成复核后的登记记录。宿主验证 `structuredContent`、批次、粒度和当前有效的检查记录，再按用途决定可交付范围。计划执行许可与结果读取期限分别校验。

输入 Schema 要求 `query_ref` 为非空字符串。选填 `limits` 时至少提供 `max_scan_bytes`、`timeout_seconds`、`max_rows` 之一，每项均为正整数，禁止未声明参数。用户身份、授权、运行和步骤标识来自可信宿主。禁止通过工具参数提交凭据、任意 SQL 或自称已获批准。JSON-RPC 的 `id` 只用于请求响应配对，不能当作业务幂等键。

### 常见失败与恢复

协议错误按 JSON-RPC 处理。工具执行失败使用 `isError: true` 和脱敏的错误码、可否重试及追踪标识。业务检查发现问题时，检查工具可以正常执行并返回 `BLOCK`。

| 情况 | 建议处理 |
| --- | --- |
| `ACCESS_DENIED` | 停止本次受限读取，不暴露表名和客户信息。若允许提供区域汇总，另按获准范围规划 |
| `PLAN_EXPIRED` 或 `SCHEMA_CHANGED` | 重新规划并确认定义、参数和字段映射保持兼容，禁止直接修改原计划 |
| `SNAPSHOT_UNAVAILABLE` 或 `SNAPSHOT_MISMATCH` | 标明缺失的重放条件或实际版本冲突。不能使用不匹配的版本继续。经确认按新批次重算整组受影响的查询并保留差异 |
| `GRAIN_UNSUPPORTED` 或 `UNSAFE_JOIN` | 指明缺失的支付键、首付标签或退款预聚合步骤，退回规划方 |
| `BUDGET_EXCEEDED` | 评估已验证的等价汇总或复用路径。缩短时间窗等业务范围变化需要确认 |
| `EXECUTION_UNKNOWN` | 查询已有执行状态。未确认终态前暂停重复提交，避免产生两份副本 |
| `DATASET_EXPIRED` | 核验保留政策、原快照与重算条件。不能静默指向其他版本 |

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

这里的阶段表示 Skill 首次计划交付的时间。90 天案例需要多表关联、退款预聚合和对账能力，完整流程在 P1 验收。源就绪、数据集、计算和报告检查由可信宿主强制执行，缺少有效记录时调用对应的质量工具。

### 在三个 Agent 之间传递结果

| 接收方 | 可以得到什么 | 不足时怎么办 |
| --- | --- | --- |
| 内部财务对账 Agent | 经授权的 `ds_east90_customer@1`、检查结果和受限血缘 | 需要逐笔退款时另查支付级证据，客户级结果没有原始退款键 |
| 区域经营 Agent | 从获准渠道取得的区域汇总、口径及截止时刻 | 核对最小分组策略。未取得明细权限时不传客户级引用 |
| 外部口径助手 | 获批的指标定义、术语和口径差异 | 不开放数仓执行和内部血缘。需要数据时由有权宿主另行发起任务 |

宿主在任务上下文中传递输入引用、所需粒度、交付目的和预期输出。接收服务按自身和发起人的有效委托范围重新鉴权。即使两个 Agent 由同一人发起，也需遵守各自的工具白名单和数据用途限制。
