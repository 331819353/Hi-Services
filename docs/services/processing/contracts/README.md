# 数据加工服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](processing.yaml) · [版本追踪](../../../roadmap/traceability.md#processing)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](processing.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#processing)

[transform](#transform) · [aggregate](#aggregate) · [join](#join) · [pivot](#pivot) · [create_dataset](#create_dataset) · [run_python](#run_python)

沿用[数据加工工具目录](../../../roadmap/traceability.md#processing)。算类工具默认创建受限临时结果，返回 `dataset_ref`、`transform_ref`、目标粒度、结构、控制量、异常、实际快照、状态和有效期。返回字段按调用方可见性裁剪。写类工具另需显式保存授权。

<a id="transform"></a>

### `processing.transform`

P0 v1 · 算 · [PROCESSING-02 单表转换与去重](../capabilities/transform.md) · [工作包与用例](../../../roadmap/traceability.md#processing.transform-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 单个数据集，带类型的 `steps`，每步失败策略。`deduplicate` 即使通过结构检查也须核实 P1 能力已开放 |
| 独立验收重点 | 逐步行数、类型、异常、合法排除和派生字段，拒绝未授权步骤与静默丢行 |
| 入口模块和调用链 | [PROCESSING-02](../capabilities/transform.md) 经 01 校验、05 登记 |
| Skill 或直调 | [`dataset-preparation`](../../../skills/README.md#S02)。目标明确的单表步骤可直调，窗口去重需 P1 能力 |
| 重点返回 | `transform_ref`、输出引用与控制量。输入行数须等于输出、合法排除、隔离和折叠四项之和 |

<a id="aggregate"></a>

### `processing.aggregate`

P0 v1 · 算 · [PROCESSING-04 聚合与透视](../capabilities/aggregate.md) · [工作包与用例](../../../roadmap/traceability.md#processing.aggregate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 数据集、目标分组、度量、单位、空组及分母约定 |
| 独立验收重点 | 分组唯一、加总可解释、保留有效分母。拒绝从比例均值推整体 |
| 入口模块和调用链 | [PROCESSING-04](../capabilities/aggregate.md) 经 01、05 |
| Skill 或直调 | [`dataset-preparation`](../../../skills/README.md#S02)，按需由 [`metric-query`](../../../skills/README.md#S01) 和 [`metric-analysis`](../../../skills/README.md#S03) 委托 |
| 重点返回 | 目标键、实际列、输入与输出行数、控制量。空分组键表示全局聚合 |

<a id="join"></a>

### `processing.join`

P1 v1 · 算 · [PROCESSING-03 关系匹配](../capabilities/join.md) · [工作包与用例](../../../roadmap/traceability.md#processing.join-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 两个输入、关联键与类型、基数、保留侧、匹配策略、目标投影。历史维度须传 `time_condition_ref` 并按事实时点检查唯一性 |
| 独立验收重点 | 每侧未命中与匹配次数、行数和金额变化。违反声明的关联基数时不交付 |
| 入口模块和调用链 | [PROCESSING-03](../capabilities/join.md) 经 01、05 |
| Skill 或直调 | [`metric-reconciliation`](../../../skills/README.md#S13)、[`experiment-evaluation`](../../../skills/README.md#S11)、[`retention-analysis`](../../../skills/README.md#S09) 通过样本准备调用 |
| 重点返回 | 未匹配统计、键与行数、受控金额列，必要时带匹配标记 |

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
| 关键输入 | 派生母本、获准用途、访问范围、保留期、目标空间 |
| 独立验收重点 | 按独立保存身份核实新版本、母本关系、实际存储与期限。无保存权限、超期或用途不兼容时拒绝 |
| 入口模块和调用链 | [PROCESSING-05](../capabilities/result-registration.md) 复核母本并向 [DATA-05](../../data/capabilities/dataset.md) 提交 |
| Skill 或直调 | 单独授权的保存直调，取数或查询成功不自动触发 |
| 重点返回 | 新保存版本、母本、原变换与稳定保存操作、获准期限 |

<a id="run_python"></a>

### `processing.run_python`

P2 v1 · 算 · [PROCESSING-06 受控代码转换](../capabilities/sandbox.md) · [工作包与用例](../../../roadmap/traceability.md#processing.run_python-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 关键输入 | 已审核代码包、有序输入引用、可选参数集引用、环境引用、资源上限与输出契约引用 |
| 独立验收重点 | 派生结果、执行环境和控制证据。审核失效、资源超限或输出越界时隔离 |
| 入口模块和调用链 | [PROCESSING-06](../capabilities/sandbox.md) 经 01、05 |
| Skill 或直调 | 受信且显式获权的转换直调，不默认加入外部 Agent |
| 重点返回 | 代码包、环境、执行、变换、控制量和受限派生版本 |

## 跨入口约束与错误处理

`controls_ref` 绑定输入、输出、步骤、各键分布、业务计量、排除及检查口径。`column_map_ref` 绑定原值字段、成员和每个输出别名。`diagnostics_ref` 记录经脱敏的异常类型、行位置及受限样本。`execution_ref` 绑定隔离环境、资源和销毁记录。[契约示例](processing.yaml)的 `quality_refs: []` 代表刚完成生产的阶段，相邻样例之间必须先取得匹配的复核依据，不能无条件串联。

| 错误组 | 恢复条件 |
| --- | --- |
| `INPUT_EXPIRED`、`ACCESS_DENIED`、`RETENTION_DENIED`、`QUALITY_BLOCKED` | 停止使用受限输入。确认新版本、合法用途或补齐有效检查 |
| `INVALID_TRANSFORM`、`KEY_CONFLICT`、`UNSAFE_JOIN`、`SNAPSHOT_MISMATCH` | 修订表达式、处理源冲突、重建一致输入或补充合法分配关系，再按新版本运行 |
| `GRAIN_UNSUPPORTED`、`NON_ADDITIVE_MEASURE`、`DUPLICATE_CELL`、`WIDTH_EXCEEDED` | 把缺失键、分母和布局冲突交给样本准备流程，禁止自行更换聚合口径 |
| `PACKAGE_REVOKED`、`ISOLATION_UNAVAILABLE`、`BUDGET_EXCEEDED` | 不降级到普通解释器。恢复隔离环境或重新批准预算后重试 |
| `IDEMPOTENCY_CONFLICT`、`EXECUTION_UNKNOWN` | 内容变化需新请求身份，未知结果按原提交身份对账 |

## 业务调用与返回示例

`steps` 限定为声明的转换种类和参数，字段由输入结构解析，禁止调用者提交自定义 SQL、任意表达式字符串、文件路径或伪造审核凭据。P0 没有独立清洗入口。关联、透视、保存和自定义代码的验收对象或权限不同，分开保留。

### 关键关联的一次调用

以下请求以 `payment_id` 为唯一键，要求支付左关联退款汇总。`matched` 是按右侧键实际匹配生成的标记，与金额是否为空分开。输出仅给具备核验权限的宿主，粒度与[变换记录](../data-model.md#contract)一致。

```json
{
  "jsonrpc": "2.0",
  "id": 72,
  "method": "tools/call",
  "params": {
    "name": "processing.join",
    "arguments": {
      "left_ref": "ds_pay_7d@1",
      "right_ref": "ds_refund_by_pay@1",
      "kind": "left",
      "keys": [{"left": "payment_id", "right": "payment_id"}],
      "cardinality": "one_to_zero_or_one",
      "unmatched": "keep_with_flag",
      "left_columns": ["order_id", "payment_id", "paid_at", "paid_fen"],
      "right_columns": ["refund_fen"],
      "output_grain": ["payment_id"]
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
      "run_id": "run_order_7d",
      "dataset_ref": "ds_pay_refund@1",
      "transform_ref": "tr_pay_refund@1",
      "snapshot_refs": ["snap_order_7d@1"],
      "grain": ["payment_id"],
      "columns": ["order_id", "payment_id", "paid_at", "paid_fen", "refund_fen", "matched"],
      "row_count": 2,
      "unmatched_left_rows": 1,
      "unreferenced_right_rows": 0,
      "left_paid_fen": 20000,
      "output_paid_fen": 20000,
      "state": "READY",
      "quality_refs": [],
      "expires_at": "2026-06-10T09:00:00+08:00"
    }
  }
}
```

`quality_refs` 为空说明输出版本仍待独立复核，不能直接用于正式结论。若两行 P1 退款明细未经聚合，预期基数冲突，应返回脱敏的 `UNSAFE_JOIN`，不产生可用结果。输入契约不合法、越权、期限不足、资源超限与上游就绪失败分开记录。工具执行失败用 `isError: true`，质量工具成功完成但业务被阻断时看其 `BLOCK` 结论。

<a id="skills"></a>

## Skills 与专家 Agent 如何组合

| 入口 | 何时调用加工 | 交付与停止条件 |
| --- | --- | --- |
| [`dataset-preparation`](../../../skills/README.md#S02)，P0 起 | 样本需要改粒度、去重、合并、汇总或透视 | 数据集、变换记录、输入限制与质量证据。无法确定一行代表谁时先澄清 |
| [`metric-query`](../../../skills/README.md#S01)、[`metric-analysis`](../../../skills/README.md#S03)，P0 起 | 已有口径无法直接提供可比样本时，委托样本准备 | 确认输入与目标口径一致。认证表可直接满足时跳过加工 |
| [`metric-reconciliation`](../../../skills/README.md#S13)，P1 | 差异首次发生在关联或清洗步骤，需要构建修订结果 | 逐键差额、修订依据、独立复核和影响范围。原始数据有争议时停止修补 |
| [`retention-analysis`](../../../skills/README.md#S09)、[`experiment-evaluation`](../../../skills/README.md#S11)，P1 | 需要完整入组分母、事件去重和成熟标记 | 用户级样本与检验限制。缺随机化证据或存在跨组冲突时不能做随机实验结论 |

一个内部财务 Agent 可以组合对账和样本准备，外部口径助手只需读取定义。保存结果和执行隔离代码属于另行授权的直调操作。若任务仅需复核已有报告，[`report-review`](../../../skills/README.md#S05) 应先检查现有记录，再决定是否需要重建样本。没有额外的按工具一一包装的 Skill。
