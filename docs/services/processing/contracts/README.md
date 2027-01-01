# 数据加工服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](processing.yaml) · [版本追踪](../../../roadmap/traceability.md#processing)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](processing.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#processing)

[transform](#transform) · [aggregate](#aggregate) · [join](#join) · [pivot](#pivot) · [create_dataset](#create_dataset) · [run_python](#run_python) · [目录声明](#catalog-v02) · [受限表达式](#expr) · [挂起结果](#async) · [事件](#events) · [管理接口](#admin)

沿用[数据加工工具目录](../../../roadmap/traceability.md#processing)。算类工具默认创建受限临时结果，返回 `dataset_ref`、`transform_ref`、目标粒度、结构、控制量、异常、实际快照、状态和有效期。返回字段按调用方可见性裁剪。写类工具另需显式保存授权。五个算类工具是 `autonomous`，`processing.create_dataset` 是 `managed`，只在托管流程的受信步骤中调用。六个工具都声明 `async_capable`。契约在首个生产激活前按 [R4](../../../architecture/revision-v0.4.md#closure) 就地修订 v1。

<a id="transform"></a>

### `processing.transform`

P0 v1 · 算 · [PROCESSING-02 单表转换与去重](../capabilities/transform.md) · [工作包与用例](../../../roadmap/traceability.md#processing.transform-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 单个数据集 `dataset_ref`，必填 `output_grain`，带类型的 `steps`，每步失败策略。筛选、派生、补值和去重规则各有两种写法，引用已发布定义或内联[受限表达式](#expr)，二者互斥。可选 `spec_ref` 指向已批准的变换说明。`deduplicate` 即使通过结构检查也须核实 P1 能力已开放 |
| 独立验收重点 | 逐步行数、类型、异常、合法排除和派生字段，拒绝未授权步骤与静默丢行 |
| 入口模块和调用链 | [PROCESSING-02](../capabilities/transform.md) 经 01 校验、05 登记 |
| Skill 或直调 | [`dataset-preparation`](../../../skills/README.md#S02)。目标明确的单表步骤可直调，窗口去重需 P1 能力 |
| 重点返回 | `transform_ref`、输出引用、必填 `controls_ref` 与控制量。用了内联规则时 `inline_definitions` 列出服务端登记的一次性定义。输入行数须等于输出、合法排除、隔离和折叠四项之和 |

<a id="aggregate"></a>

### `processing.aggregate`

P0 v1 · 算 · [PROCESSING-04 聚合与透视](../capabilities/aggregate.md) · [工作包与用例](../../../roadmap/traceability.md#processing.aggregate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 数据集、输入粒度 `input_grain`、目标分组 `group_by`、度量、单位、空组及分母约定，以及可加性依据 `additivity_basis`。取 `METRIC_DEFINITION` 时必带 `metric_ref`。空组按已证实的零输出时必带 `controls_refs` |
| 独立验收重点 | 分组唯一、加总可解释、保留有效分母。拒绝从比例均值推整体 |
| 入口模块和调用链 | [PROCESSING-04](../capabilities/aggregate.md) 经 01、05 |
| Skill 或直调 | [`dataset-preparation`](../../../skills/README.md#S02)，按需由 [`metric-query`](../../../skills/README.md#S01) 和 [`metric-analysis`](../../../skills/README.md#S03) 委托 |
| 重点返回 | 目标键、实际列、输入与输出行数、必填 `controls_ref` 和通用结构的 `controls`。空分组键表示全局聚合 |

<a id="join"></a>

### `processing.join`

P1 v1 · 算 · [PROCESSING-03 关系匹配](../capabilities/join.md) · [工作包与用例](../../../roadmap/traceability.md#processing.join-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | `dataset_refs` 按序给出左、右两个输入，两侧粒度 `left_grain` 与 `right_grain`、关联键、预期基数 `cardinality`、保留侧、匹配策略、目标投影和 `output_grain`。需要守恒的量写在 `conserved_measures`，逐项给出所在侧、字段和单位。历史维度须传 `time_condition_ref` 并按事实时点检查唯一性 |
| 独立验收重点 | 每侧未命中与匹配次数、行数和金额变化。违反声明的关联基数时不交付 |
| 入口模块和调用链 | [PROCESSING-03](../capabilities/join.md) 经 01、05 |
| Skill 或直调 | [`metric-reconciliation`](../../../skills/README.md#S13)、[`experiment-evaluation`](../../../skills/README.md#S11)、[`retention-analysis`](../../../skills/README.md#S09) 通过样本准备调用 |
| 重点返回 | 未匹配统计、键与行数、必填 `controls_ref`。`controls` 按 `name`、`unit`、`value`、`scope` 的通用结构返回每个守恒量关联前后的取值，金额另带 `currency`。契约里没有按业务字段命名的金额键 |

<a id="pivot"></a>

### `processing.pivot`

P1 v1 · 算 · [PROCESSING-04 聚合与透视](../capabilities/aggregate.md) · [工作包与用例](../../../roadmap/traceability.md#processing.pivot-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 行键、列键、值字段、允许列、空格含义、宽度上限 |
| 独立验收重点 | 指定布局的新表，列级血缘明确。重复单元先明确聚合，禁止任取一条 |
| 入口模块和调用链 | [PROCESSING-04](../capabilities/aggregate.md) 经 01、05 |
| Skill 或直调 | 需要新宽表时由 [`dataset-preparation`](../../../skills/README.md#S02) 调用 |
| 重点返回 | 输出版本、列映射及控制量。展示服务只改样式无需调用 |

<a id="create_dataset"></a>

### `processing.create_dataset`

P1 v1 · 写 · [PROCESSING-05 控制量、提交与保存](../capabilities/result-registration.md) · [工作包与用例](../../../roadmap/traceability.md#processing.create_dataset-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 派生母本、访问范围 `access_policy_ref`、保留期、目标空间 `target_space_ref`，以及必填的 `idempotency_key` |
| 独立验收重点 | 按独立保存身份核实新版本、母本关系、实际存储与期限。无保存权限、超期或用途不兼容时拒绝 |
| 入口模块和调用链 | [PROCESSING-05](../capabilities/result-registration.md) 复核母本并向 [DATA-05](../../data/capabilities/dataset.md) 提交 |
| Skill 或直调 | `mode: managed`。由托管流程的受信步骤调用，Agent 不能直调。取数或查询成功不自动触发 |
| 重点返回 | 新保存版本、母本、原变换与稳定保存操作、获准期限 |

<a id="run_python"></a>

### `processing.run_python`

P2 v1 · 算 · [PROCESSING-06 受控代码转换](../capabilities/sandbox.md) · [工作包与用例](../../../roadmap/traceability.md#processing.run_python-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 已审核代码包 `package_ref`、有序输入 `dataset_refs`、可选参数集引用、环境引用、资源上限与输出契约引用 |
| 独立验收重点 | 派生结果、执行环境和控制证据。审核失效、资源超限或输出越界时隔离 |
| 入口模块和调用链 | [PROCESSING-06](../capabilities/sandbox.md) 经 01、05 |
| Skill 或直调 | 受信且显式获权的转换直调，不默认加入外部 Agent |
| 重点返回 | 代码包、环境、执行、变换、必填 `controls_ref` 和受限派生版本 |

## 跨入口约束与错误处理

`controls_ref` 绑定输入、输出、步骤、各键分布、业务计量、排除及检查口径。`column_map_ref` 绑定原值字段、成员和每个输出别名。`diagnostics_ref` 记录经脱敏的异常类型、行位置及受限样本。`execution_ref` 绑定隔离环境、资源和销毁记录。[契约示例](processing.yaml)的 `quality_refs: []` 代表刚完成生产的阶段，相邻样例之间必须先取得匹配的复核依据，不能无条件串联。

| 错误组 | 恢复条件 |
| --- | --- |
| 通用码 `REFERENCE_EXPIRED`、`ACCESS_DENIED`、`QUALITY_BLOCKED`，共享码 `RETENTION_DENIED` | 停止使用受限输入。确认新版本、合法用途或请求检查后重试。`QUALITY_BLOCKED` 由输入的消费入口经 `CheckUse` 给出 |
| `INVALID_TRANSFORM`、`KEY_CONFLICT`，共享码 `UNSAFE_JOIN`、`SNAPSHOT_MISMATCH` | 修订表达式、处理源冲突、重建一致输入或补充合法分配关系，再按新版本运行 |
| 共享码 `GRAIN_UNSUPPORTED`，领域码 `NON_ADDITIVE_MEASURE`、`DUPLICATE_CELL`、`WIDTH_EXCEEDED` | 把缺失键、分母和布局冲突交给样本准备流程，禁止自行更换聚合口径 |
| `PACKAGE_REVOKED`、`ISOLATION_UNAVAILABLE`，通用码 `BUDGET_EXCEEDED` | 不降级到普通解释器。恢复隔离环境或重新批准预算后重试 |
| 通用码 `IDEMPOTENCY_CONFLICT` | 只出现在 `processing.create_dataset`。同一键携带不同内容时拒绝，内容变化需新的键 |
| 返回挂起结果 | 不是错误。终态未知时任务处于 `WAITING_RECONCILIATION`，服务端按原提交身份对账，见[挂起结果](#async) |

通用码对所有工具隐含适用，工具的 `errors` 只列领域码。本服务拥有 `INVALID_TRANSFORM`、`KEY_CONFLICT`、`NON_ADDITIVE_MEASURE`、`DUPLICATE_CELL`、`WIDTH_EXCEEDED`、`PACKAGE_REVOKED`、`ISOLATION_UNAVAILABLE`。`GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_MISMATCH` 的主人是数据服务，`RETENTION_DENIED` 的主人是记忆服务。

## 业务调用与返回示例

`steps` 限定为声明的转换种类和参数，字段由输入结构解析。规则既可以引用已发布的定义，也可以内联结构化的[受限表达式](#expr)。禁止调用者提交自定义 SQL、表达式字符串、文件路径或伪造审核凭据。P0 没有独立清洗入口。关联、透视、保存和自定义代码的验收对象或权限不同，分开保留。

### 关键关联的一次调用

以下请求以 `payment_id` 为唯一键，要求支付左关联退款汇总。`matched` 是按右侧键实际匹配生成的标记，与金额是否为空分开。两侧粒度都是 `payment_id`，声明左侧 `paid_minor` 为需要守恒的量。这是一次直调，响应不带 `run_id`。粒度与[变换记录](../data-model.md#contract)一致。

```json
{
  "jsonrpc": "2.0",
  "id": 72,
  "method": "tools/call",
  "params": {
    "name": "processing.join",
    "arguments": {
      "dataset_refs": ["ds_pay_7d@1", "ds_refund_by_pay@1"],
      "left_grain": ["payment_id"],
      "right_grain": ["payment_id"],
      "kind": "left",
      "keys": [{"left": "payment_id", "right": "payment_id"}],
      "cardinality": "one_to_zero_or_one",
      "unmatched": "keep_with_flag",
      "left_columns": ["order_id", "payment_id", "paid_at", "paid_minor"],
      "right_columns": ["refund_minor"],
      "output_grain": ["payment_id"],
      "conserved_measures": [
        {"side": "left", "field": "paid_minor", "unit": "minor_unit", "currency": "CNY"}
      ]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 72,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "已生成两行支付匹配结果。未匹配一笔，待核验可否补零。"}
    ],
    "structuredContent": {
      "dataset_ref": "ds_pay_refund@1",
      "transform_ref": "tr_pay_refund@1",
      "snapshot_refs": ["snap_order_7d@1"],
      "grain": ["payment_id"],
      "columns": ["order_id", "payment_id", "paid_at", "paid_minor", "refund_minor", "matched"],
      "row_count": 2,
      "unmatched_left_rows": 1,
      "unreferenced_right_rows": 0,
      "controls_ref": "ctrl_pay_refund@1",
      "controls": [
        {"name": "paid_minor.sum", "unit": "minor_unit", "currency": "CNY", "value": 20000, "scope": "left"},
        {"name": "paid_minor.sum", "unit": "minor_unit", "currency": "CNY", "value": 20000, "scope": "output"}
      ],
      "state": "READY",
      "quality_refs": [],
      "expires_at": "2026-06-10T09:00:00+08:00"
    }
  }
}
```

`quality_refs` 为空说明输出版本仍待独立复核。下游消费入口经 `CheckUse` 核对有效结论，没有时返回 `QUALITY_BLOCKED`，不能直接用于正式结论。`controls` 中左侧与输出的 `paid_minor.sum` 都是 20,000 分，金额守恒。若两行 P1 退款明细未经聚合，预期基数冲突，应返回脱敏的 `UNSAFE_JOIN`，不产生可用结果。输入契约不合法、越权、期限不足、资源超限与上游就绪失败分开记录。工具执行失败用 `isError: true`，质量工具成功完成但业务被阻断时看其 `BLOCK` 结论。

<a id="catalog-v02"></a>

## 目录 v0.2 声明

| 工具 | `mode` | 引用类输入 | 领域错误码 |
| --- | --- | --- | --- |
| `processing.transform` | `autonomous` | `dataset_ref` 为 `result`。`spec_ref` 为 `definition`，类别 `processing.spec` | `INVALID_TRANSFORM`、`KEY_CONFLICT` |
| `processing.aggregate` | `autonomous` | `dataset_ref`、`controls_refs` 为 `result`。`spec_ref`、`metric_ref`、`population_ref` 为 `definition`，后两者类别 `semantic.metric`、`semantic.population` | `INVALID_TRANSFORM`、`GRAIN_UNSUPPORTED`、`NON_ADDITIVE_MEASURE`、`KEY_CONFLICT` |
| `processing.join` | `autonomous` | `dataset_refs` 为 `result`。`spec_ref`、`time_condition_ref`、`expansion_ref`、`exclusion_ref` 为 `definition`，类别 `processing.spec`、`semantic.relation`、`semantic.relation`、`processing.exclusion_rule` | `INVALID_TRANSFORM`、`SNAPSHOT_MISMATCH`、`UNSAFE_JOIN`、`KEY_CONFLICT` |
| `processing.pivot` | `autonomous` | `dataset_ref` 为 `result`。`spec_ref` 为 `definition` | `INVALID_TRANSFORM`、`DUPLICATE_CELL`、`WIDTH_EXCEEDED` |
| `processing.create_dataset` | `managed` | `dataset_ref` 为 `result`，来源是五个算类工具。`target_space_ref`、`access_policy_ref` 为 `definition`，类别 `data.dataset_space`、`platform.access_policy` | `RETENTION_DENIED` |
| `processing.run_python` | `autonomous` | `dataset_refs` 为 `result`。`package_ref`、`environment_ref`、`output_contract_ref`、`parameter_set_ref` 为 `definition`，类别依次为 `processing.package`、`processing.environment`、`processing.output_contract`、`processing.parameter_set` | `PACKAGE_REVOKED`、`ISOLATION_UNAVAILABLE`、`INVALID_TRANSFORM` |

`result` 类的数据集引用来自 `data.query`、`data.read_file` 或本服务的任一工具。`controls_refs` 来自五个算类工具输出的 `controls_ref`，或 `data.query` 按控制量模板返回的[源表控制总量](../../data/contracts/README.md#source-controls)，YAML 里写作 `工具名#controls_ref`。`definition` 类引用的获准版本用 [`platform.list_refs`](../../../platform/contracts/README.md#platform-tools) 按类别发现。

`steps` 内部的定义引用不在顶层，目录的 `refs` 不逐个声明，它们同样是 `definition` 类，类别如下。

| 步骤字段 | 类别 | 内联替代 |
| --- | --- | --- |
| `filter.predicate_ref` | `processing.predicate` | `predicate` |
| `derive.formula_ref` | `processing.formula` | `expression` 加 `logical_type` |
| `resolve_missing.policy_ref` | `processing.missing_policy` | `fill_value` |
| `deduplicate.retention_rule_ref` | `processing.retention_rule` | `keep` 取 `first` 或 `last`，配合 `order_by` |
| `cast.parse_profile_ref` | `data.parse_profile` | 可省略，按逻辑类型的规范格式解析 |

`resolve_missing.proof_ref` 是 `result` 类，取自上游工具输出的 `controls_ref`。

`spec_ref` 可选。带上时服务端核对本次入参没有超出这份变换说明批准的步骤、键和检查项，超出时返回 `INVALID_TRANSFORM`。不带时是一次性任务，约束全部来自入参和输入契约。

五个算类工具按调用者范围和规范化入参摘要去重，不接收 `idempotency_key`。`processing.create_dataset` 是写工具，必填 `idempotency_key`。领域输出里的 `run_id` 可选，只在托管任务中出现。

<a id="expr"></a>

## 受限表达式与内联规则

一次性任务往往没有预先发布的公式或谓词。`processing.transform` 允许把规则内联为结构化表达式，服务端校验后登记为一次性定义。表达式是 JSON 树，不接受字符串形式的 SQL 或脚本。

| 节点 | 写法 | 约束 |
| --- | --- | --- |
| 取字段 | `{"op": "field", "field": "net_minor"}` | 字段必须在输入结构中且已授权 |
| 常量 | `{"op": "const", "value": 10000}` | 标量，字符串不超过 256 字符 |
| 比较 | `eq`、`ne`、`lt`、`lte`、`gt`、`gte`、`in`，带 `args` | 两侧类型与单位一致。`in` 的首个参数是被测值 |
| 逻辑 | `and`、`or`、`not`、`is_null` | 参数为布尔表达式。空值按三值逻辑处理，筛选步骤对未知结果按隔离计数，不静默剔除 |
| 算术与取值 | `add`、`sub`、`mul`、`div`、`coalesce`、`if_else` | 金额只做整数运算。`div` 的除数为零时结果为空并计入异常 |

每个节点至多 8 个参数，嵌套和节点总数由服务端限额约束。没有聚合、窗口、子查询、正则和自定义函数。需要这些能力时发布正式定义，或改用对应的工具。

**互斥。** 每个步骤只能二选一，引用已发布定义或内联，同时给出或都不给出都不通过结构校验。`derive` 内联时必带 `logical_type`，引用时必带 `inputs`。

**登记。** 服务端对内联规则做类型、单位和授权校验，规范化后登记到 [`processing_definition`](../data-model.md#table-processing-definition)，类别 `processing.adhoc_expression`。输出的 `inline_definitions` 逐项返回步骤序号、种类和 `definition_ref`，变换记录引用这个版本，事后可以复核。一次性定义不出现在 `platform.list_refs` 中，也不能在别的调用里当作 `predicate_ref` 或 `formula_ref` 传入。反复使用的规则应由业务负责人发布为正式定义。

例如“只看净额大于 100 元的客户”写成一步筛选。

```json
{
  "op": "filter",
  "reason_code": "net_not_above_threshold",
  "predicate": {
    "op": "gt",
    "args": [{"op": "field", "field": "net_minor"}, {"op": "const", "value": 10000}]
  }
}
```

<a id="async"></a>

## 挂起结果与未知终态

六个工具都声明 `execution: async_capable`。期限内拿不到领域结果时返回公共的[挂起结果](../../../platform/contracts/README.md#platform-tools)，调用方在 `poll_after` 之后用 `platform.get_task` 取终态，用 `platform.cancel_task` 请求取消。

| 情形 | 服务端行为 |
| --- | --- |
| 后端作业仍在运行 | 任务为 `RUNNING`。完成后核对控制量并登记 |
| 后端终态未知，或登记确认的响应丢失 | 运行记录为 `UNKNOWN`，任务为 `WAITING_RECONCILIATION`。对账计时器按原提交身份核实后端与数据集登记 |
| 请求取消 | 已进入登记确认的运行继续完成，其余中止并调用 `AbortDataset` |
| 对账超过期限 | 责任人经[管理接口](#admin) `ResolveRun` 落定 |

终态为 `SUCCEEDED` 时，`result.content` 是本工具的领域结果，`state` 仍为 `READY`。领域输出没有“未知”分支。相同入参的重调返回同一 `task_ref`，不会产生第二个派生版本。

<a id="events"></a>

## 事件

| 事件 | 发布模块与排序键 | 何时发布 | 已知订阅方 |
| --- | --- | --- | --- |
| `processing.transform.completed` | PROCESSING-05，`transform_ref` | 一次变换运行进入终态。`COMMITTED` 时数据集已是 `READY` | CP03 |
| `processing.package.revoked` | PROCESSING-06，`package_ref` | 受审转换包的批准被撤销 | DATA-05、QUALITY-06、CP01、CP06 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。封套与投递语义见[事件目录](../../../platform/contracts/README.md#event-catalog)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `data.dataset.state_changed` | DATA-05 | PROCESSING-05 | 输入版本被隔离或失效时，停止引用它的在途变换运行并中止登记 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `processing.transform.completed` |
| `memory.feedback.confirmed` | MEM-04 | PROCESSING-01 | `feedback_kind` 为 `transformation` 时，把对应加工规格标为待更正，新的运行须引用更正后的版本 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.activated` | CP01 | PROCESSING-01 | `owner_service` 为本服务时，把加工规格、排除规则、输出契约、参数集、环境与转换包的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | PROCESSING-01 | `owner_service` 为本服务时，把加工规格、排除规则、输出契约、参数集、环境与转换包的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | PROCESSING-01 | `owner_service` 为本服务或本域引用了该版本时，拒绝引用该版本的新计划，在途运行由 PROCESSING-05 停止登记 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `processing.transform.completed` |
| `platform.grant.revoked` | CP02 | PROCESSING-05 | 停止该授权名下的在途变换与保存操作，已保存的结果按授权范围复核 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `processing.transform.completed` |
| `platform.resource.invalidated` | CP06 | PROCESSING-05 | 按本域依赖清单找出由 `resource_ref` 派生的对象：停止在途运行的登记。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `processing.transform.completed` |
| `platform.erasure.requested` | CP06 | PROCESSING-05 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置变换运行记录、输入输出登记和保存操作 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | 无 |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="admin"></a>

## 管理接口

下列接口由 `hi-api` 提供给加工研发和数据负责人，不进入 MCP 目录，Agent 不可调用。每个接口都经 `Authorize` 鉴权并写审计。

| 接口 | 调用者 | 作用与对应迁移 |
| --- | --- | --- |
| `ResolveRun` | 数据平台值班 | 对账期限后落定未知运行，`UNKNOWN → COMMITTED` 或 `FAILED`，须附后端与登记证据 |
| `ResolveSave` | 数据负责人 | 落定未知的保存操作 |
| `RegisterDefinition` | 加工研发、业务负责人 | 提交变换说明、谓词、公式、补值策略、保留规则、排除规则、输出契约或参数集的新版本并送审。激活与退役在 CP01 登记 |
| `RegisterPackage` | 加工研发 | 提交受审转换包及环境并送审 |
| `RevokePackage` | 安全负责人 | 撤销包的批准，发布 `processing.package.revoked` |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 PROCESSING-05 实现，不由人直接调用。按 `erasure_ref` 处置本域的变换运行记录、输入输出登记和保存操作中涉及的对象。派生数据集版本本身由数据服务处置。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [PROCESSING-05 的本域执行](../capabilities/result-registration.md#erasure) |

状态全集与每条迁移的触发入口见[数据模型](../data-model.md#states)。

<a id="skills"></a>

## Skills 与专家 Agent 如何组合

| 入口 | 何时调用加工 | 交付与停止条件 |
| --- | --- | --- |
| [`dataset-preparation`](../../../skills/README.md#S02)，P0 起 | 样本需要改粒度、去重、合并、汇总或透视 | 数据集、变换记录、输入限制与质量证据。无法确定一行代表谁时先澄清 |
| [`metric-query`](../../../skills/README.md#S01)、[`metric-analysis`](../../../skills/README.md#S03)，P0 起 | 已有口径无法直接提供可比样本时，委托样本准备 | 确认输入与目标口径一致。认证表可直接满足时跳过加工 |
| [`metric-reconciliation`](../../../skills/README.md#S13)，P1 | 差异首次发生在关联或清洗步骤，需要构建修订结果 | 逐键差额、修订依据、独立复核和影响范围。原始数据有争议时停止修补 |
| [`retention-analysis`](../../../skills/README.md#S09)、[`experiment-evaluation`](../../../skills/README.md#S11)，P1 | 需要完整入组分母、事件去重和成熟标记 | 用户级样本与检验限制。缺随机化证据或存在跨组冲突时不能做随机实验结论 |

一个内部财务 Agent 可以组合对账和样本准备，外部口径助手只需读取定义。保存结果由托管流程的受信步骤调用，执行隔离代码属于另行授权的直调操作。若任务仅需复核已有报告，[`report-review`](../../../skills/README.md#S05) 应先检查现有记录，再决定是否需要重建样本。没有额外的按工具一一包装的 Skill。
