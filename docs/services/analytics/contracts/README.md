# 分析服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [分析服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](analytics.yaml) · [版本追踪](../../../roadmap/traceability.md#analytics)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](analytics.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#analytics)

[trend](#trend) · [attribution](#attribution) · [funnel](#funnel) · [retention](#retention) · [correlation](#correlation) · [regression](#regression) · [hypothesis_test](#hypothesis_test) · [causal_inference](#causal_inference) · [forecast](#forecast) · [segment](#segment) · [text_topics](#text_topics)

以下工具均为计算操作，`mode` 都是 `autonomous`，按[分析工具目录](../../../roadmap/traceability.md#analytics)逐项授权。契约按[目录 v0.2](../../../architecture/revision-v0.4.md#catalog)登记 `refs`、`execution`、领域错误码和事件。输出里的 `run_id` 一律可选，只有托管任务才带，直调由平台调用记录的 `call_id` 追踪。共同要求是输入引用可访问且已固定，输出附 `analysis_ref`、方法版本、样本范围、可复核数值、诊断、限制与证据。具体公开字段随契约版本变化，完整运行记录留在受控系统中。

[分析工具契约](analytics.yaml)覆盖 11 个名称、12 个版本条目。共同经过 [ANA-01](../capabilities/method-registry.md)、02 和 06，各工具只列计算分支。已知目标与输入时可按权限直调相应入口。涉及选择比较基准、研究方法或解释证据强度时使用下列 Skill。直调也要满足全部检查。

<a id="trend"></a>

### `analytics.trend`

P0 v1、P1 v2 · 算 · [ANA-03 描述与路径计算](../capabilities/descriptive.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.trend-v1) · [v2 追踪](../../../roadmap/traceability.md#analytics.trend-v2)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`metric-analysis`](../../../skills/README.md#S03) |
| 关键输入 → 核心输出 | 两期数据、口径、时区、基准 → 两期值、带单位的差额与相对变化。v2 另有无基期的[单期汇总](#trend-single) |
| 失败或降级条件 | 版本不兼容则补齐契约，分母缺失不重构整体 |
| 执行关键输入 → 可复核结果 | 日期或两个窗口、口径、数据集 → 两期值、同类型变化和相对变化 |

<a id="trend-single"></a>

**v2 的单期汇总。** 只有一个业务期、没有可比基期时，`comparison` 传 `NONE`。缺省值 `PERIOD_OVER_PERIOD` 保持两期比较，原有请求不受影响。YAML 的示例保留两期比较。

| 项目 | 单期汇总的约定 |
| --- | --- |
| 入参 | 必填 `method_ref`，指[方法目录](../capabilities/method-registry.md)已登记的描述性方法版本。不得带 `baseline_window`。可带 `scope_ref`，指交付回执确认的实际生效范围 |
| 返回 | 观测值 `current` 或 `current_minor`、`comparison: NONE`、样本范围 `sample`、`analysis_ref`、证据与局限。`sample` 含窗口、落入窗口的行数和采用的 `scope_ref` |
| 不返回 | 基期值、差额 `delta_pp`、`delta_minor`、`delta_absolute` 和 `relative_change`。`limitations` 至少一项，写明没有基期 |
| 构成量 | `components` 按方法登记列出分子、分母、分项和同窗同范围的伴随计量。每项是名称、单位、值的三元组，另带角色 `role`，金额用最小货币单位并带 `currency` |
| 负责模块 | [ANA-03](../capabilities/descriptive.md#single)。ANA-01 解析方法，ANA-02 核对数据集范围、窗口与 `scope_ref` 一致，ANA-06 登记结果 |

8 月获客复盘的请求与结果如下，对应[投放场景](../../../scenarios/campaign.yaml)步骤 C17。

```json
{
  "arguments": {
    "dataset_ref": "ds_budget_aug_observed@1",
    "metric_ref": "budget_utilization@1",
    "measure_kind": "rate",
    "period": "calendar_month",
    "comparison": "NONE",
    "method_ref": "same_window_utilization@1",
    "scope_ref": "scope_budget_aug_sf@1",
    "current_window": {"start": "2026-08-01", "end_exclusive": "2026-09-01"},
    "time_zone": "Asia/Shanghai"
  },
  "result": {
    "analysis_ref": "an_budget_aug_observed@1",
    "method_ref": "same_window_utilization@1",
    "metric_ref": "budget_utilization@1",
    "measure_kind": "rate",
    "comparison": "NONE",
    "current": 0.975,
    "unit": "ratio",
    "sample": {
      "window": {"start": "2026-08-01", "end_exclusive": "2026-09-01"},
      "row_count": 2,
      "scope_ref": "scope_budget_aug_sf@1"
    },
    "components": [
      {"name": "settled_spend", "role": "numerator", "unit": "minor_unit", "value": 7800000, "currency": "CNY"},
      {"name": "applied_limit", "role": "denominator", "unit": "minor_unit", "value": 8000000, "currency": "CNY"},
      {"name": "attributed_first_paid_customers", "role": "companion", "unit": "person", "value": 1210}
    ],
    "limitations": ["SINGLE_PERIOD_NO_BASELINE", "ATTRIBUTED_COUNT_NOT_INCREMENTAL"],
    "evidence_refs": ["ds_budget_aug_observed@1", "scope_budget_aug_sf@1", "rcpt_budget_aug_applied_01"]
  }
}
```

场景里的结果另列两个渠道的结算分项和获批额度。

<a id="attribution"></a>

### `analytics.attribution`

P1 v1 · 算 · [ANA-03 描述与路径计算](../capabilities/descriptive.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.attribution-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`attribution-analysis`](../../../skills/README.md#S07) |
| 关键输入 → 核心输出 | 已核准分解关系、两期分项、控制总量 → 贡献、交互项和残差 |
| 失败或降级条件 | 重复归属、分母不一致、残差超限时停止 |
| 执行关键输入 → 可复核结果 | 路径、完整分组及控制总量 → 分项与残差 |

<a id="funnel"></a>

### `analytics.funnel`

P1 v1 · 算 · [ANA-03 描述与路径计算](../capabilities/descriptive.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.funnel-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`funnel-analysis`](../../../skills/README.md#S08) |
| 关键输入 → 核心输出 | 有序事件、实体键、关联键、窗口、重入规则 → 步骤人数、分母、流失 |
| 失败或降级条件 | 时间排序或订单关联无法确定则补样 |
| 执行关键输入 → 可复核结果 | 事件与路径定义 → 逐步人数、分母、未成熟数 |

<a id="retention"></a>

### `analytics.retention`

P1 v1 · 算 · [ANA-03 描述与路径计算](../capabilities/descriptive.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.retention-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`retention-analysis`](../../../skills/README.md#S09) |
| 关键输入 → 核心输出 | 入组清单、回访事实、日龄和水位 → 同期群留存矩阵 |
| 失败或降级条件 | 观察未满标空，分区漏报不填零 |
| 执行关键输入 → 可复核结果 | 同期群、回访、日龄定义 → 留存矩阵与观察状态 |

<a id="correlation"></a>

### `analytics.correlation`

P1 v1 · 算 · [ANA-04 估计与推断](../capabilities/inference.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.correlation-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`relationship-analysis`](../../../skills/README.md#S10) |
| 关键输入 → 核心输出 | 成对观测、方法、缺失策略 → 相关系数、样本数和诊断 |
| 失败或降级条件 | 常量列、成对样本不足或选择偏差限制推断 |
| 执行关键输入 → 可复核结果 | 成对观测与变量 → 系数或未定义原因 |

<a id="regression"></a>

### `analytics.regression`

P1 v1 · 算 · [ANA-04 估计与推断](../capabilities/inference.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.regression-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`relationship-analysis`](../../../skills/README.md#S10) |
| 关键输入 → 核心输出 | 结果、特征、模型族、研究设计（`study_ref` 或内联 `study`，二选一）→ 估计、区间及诊断，并返回 `study_ref` |
| 失败或降级条件 | 完全共线、分离、不可识别或特征泄漏时拒绝无效估计 |
| 执行关键输入 → 可复核结果 | 结果、特征、设计与模型族 → 参数、样本数及诊断 |

<a id="hypothesis_test"></a>

### `analytics.hypothesis_test`

P1 v1 · 算 · [ANA-04 估计与推断](../capabilities/inference.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.hypothesis_test-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`experiment-evaluation`](../../../skills/README.md#S11) |
| 关键输入 → 核心输出 | 分配证据、检验设计（`study_ref` 或内联 `study`，二选一）、分析样本 → 效应、区间、p 值、护栏，并返回 `study_ref` |
| 失败或降级条件 | 分组混乱、观察未满或检验计划不匹配时不做正式实验判断。v1 的[单侧检验与区间](../capabilities/inference.md#experiment)各有约定，不接受事后改方向 |
| 执行关键输入 → 可复核结果 | 实验分配和检验设计 → 估计、区间、检验及限制 |

<a id="causal_inference"></a>

### `analytics.causal_inference`

P2 v1 · 算 · [ANA-04 估计与推断](../capabilities/inference.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.causal_inference-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`causal-evaluation`](../../../skills/README.md#S17) |
| 关键输入 → 核心输出 | 干预、对照、目标效应、识别假设（`study_ref` 或内联 `study`，二选一）→ 估计、敏感性及限制。已识别且设计含剂量档位时附 [`response_curve`](#response-curve) |
| 失败或降级条件 | 无有效对照或假设不可信时只保留描述 |
| 执行关键输入 → 可复核结果 | 干预、对照与识别设计 → 效应、敏感性或识别缺口 |

<a id="forecast"></a>

### `analytics.forecast`

P2 v1 · 算 · [ANA-05 模型执行](../capabilities/model-execution.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.forecast-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`demand-forecasting`](../../../skills/README.md#S18) |
| 关键输入 → 核心输出 | 时距、历史版本、已登记的模型版本 `model_ref`、回测方案 → 预测区间和回测误差 |
| 失败或降级条件 | 未来信息泄漏、校准不合格或超出支持范围时停止决策使用 |
| 执行关键输入 → 可复核结果 | 序列与模型配置 → 分时距预测、区间和回测 |

<a id="segment"></a>

### `analytics.segment`

P2 v1 · 算 · [ANA-05 模型执行](../capabilities/model-execution.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.segment-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`user-segmentation`](../../../skills/README.md#S19) |
| 关键输入 → 核心输出 | 同时点特征、样本范围、候选方法 → 画像、稳定性与授权结果引用 |
| 失败或降级条件 | 极小群、身份冲突或不稳定时限制披露和复用 |
| 执行关键输入 → 可复核结果 | 特征与分群版本 → 群组稳定性、受控画像 |

<a id="text_topics"></a>

### `analytics.text_topics`

P2 v1 · 算 · [ANA-05 模型执行](../capabilities/model-execution.md) · [工作包与用例](../../../roadmap/traceability.md#analytics.text_topics-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 主要 Skill | [`text-analysis`](../../../skills/README.md#S20) |
| 关键输入 → 核心输出 | 脱敏语料、抽样和主题规范 → 主题分布、抽检结果和来源 |
| 失败或降级条件 | 未授权语料、代表性不足或模型不合规时缩小交付范围或停止 |
| 执行关键输入 → 可复核结果 | 语料和分类体系 → 主题分布、覆盖与抽检依据 |

## 跨入口约束与错误处理

**单期复盘的入口**　当需要[同一业务月的实际额度使用率](../../decision/architecture.md#review)，调用 [`analytics.trend` v2 的单期汇总](#trend-single)，`comparison` 为 `NONE`，`method_ref` 指已登记的描述性方法。[ANA-01](../capabilities/method-registry.md) 解析方法，[ANA-02](../capabilities/sample-binding.md) 核对生效回执、结算、观察窗口、账户名单及支付归属的可见版本，[ANA-03](../capabilities/descriptive.md#single) 汇总，[ANA-06](../capabilities/evidence.md) 登记结果。方法只能从目录里选，不开放任意计算，也不构造虚假的第二期。原先只有内部接口 `summarize` 能做单期汇总，结果没有公开生产者，现已由这个用法补齐。

以 `scope_budget_aug_sf@1` 为例，`rcpt_budget_aug_applied_01` 只证明 8 月两个渠道的配置生效。再取同范围已结算账单，按分计算 `7,800,000 / 8,000,000 = 0.975`，同时保留原始计量和去重归属的 1,210 人。`an_budget_aug_observed@1` 通过 `qr_budget_observed_01` 后，[`outcome-review`](../../../skills/README.md#S23) 才能引用。若只核实搜索渠道，就只报已核实范围的 `4,900,000 / 5,000,000 = 0.98`。分母未知时停止全量计算。复盘不把归属人数当作增量。

### 引用和失败语义

- `method_ref` 指定经评审的方法。研究、路径、模型和分类配置引用分别解析为 `StudyDesign`、步骤与观察窗定义、`ModelSpec` 和主题分类表。各引用的类别和来源见[引用从哪里来](#refs)。引用与显式参数须一致。参数只可在登记允许的范围内选择。声明“按客户”，却绑定到一行一笔支付的数据时，必须先回到样本准备。
- 区分运算成功、前提通过和获准交付。失败按[平台约定](../../../platform/README.md)返回可披露原因和追踪标识。无权限、失效引用、缺失水位、样本不符、无效方法、资源耗尽需分别处理。仅前置依赖暂时不可用或可核实的瞬时故障允许按原条件重试。
- 相关变量无方差时系数为空并注明原因。观察未成熟与未识别反事实分别记录。输出确有证据支持的描述，不能把空系数、未知增量和未发生事件统一替换为零。
- 消费方按版本读取结构化字段。v1 日比率保留原有上海日历和字段。v2 支持日、月窗口和按指标分支互斥的变化类型，另支持无基期的[单期汇总](#trend-single)。有专用明细字段的工具可返回受控数据集引用，结构和单位按[ANA-06 结果与证据](../capabilities/evidence.md)登记，通过授权和质量检查后方可消费。内嵌数组超限时按契约拒绝，不用未声明的引用替代数组。
- v1 保持[总架构原有报文](../../../platform/contracts/README.md#contracts)，数值关联由运行时校验。`baseline=0` 且 `relative_change=1`、`baseline=null` 且 `delta_pp=10` 均拒绝登记。基期为正且当期非负时相对变化必须为数值。负基期或跨正负金额默认只给原单位差额，若需相对变化另验已批准的专用定义。所有未定义值都附相应原因，不能仅给空的 `limitations`。v2 同时在 Schema 检查部分空值约束。
- 对齐[语义类型](../../semantic/data-model.md#storage)。`measure_kind=rate` 专指按百分数展示的无量纲比率，传输单位 `unit=ratio`。`amount` 与 `count` 按各自单位比较。`quantity`、`average` 与元/人等复合单位超出 `analytics.trend` v2 支持范围，返回 `MEASURE_TYPE_MISMATCH`，不得通过改名强行兼容。
- `diagnostics_ref` 对应固定方法和样本的核验清单，按检查项保留执行版本、实际量、适用阈值、通过状态、理由和影响范围。`parameter_table_ref` 按参数名、比较组和模型版本保存估计、标准误及区间，输出中的 `parameters` 为同版数值。`sensitivity_ref` 记录改变假设的范围与结论变化，不能替代识别前提。模型评估和人工抽检同样要固定样本、时间、方法和允许用途。

| 失败或限制 | 处理规则 |
| --- | --- |
| `QUALITY_BLOCKED`、`WINDOW_MISMATCH`、`MISSING_DENOMINATOR` | 先核对快照、覆盖和单位，再决定重取或补证。已知分母为零时表达无定义，不能按缺列处理 |
| `NON_ADDITIVE_GROUPS`、`RESIDUAL_MISMATCH`、`AMBIGUOUS_ORDER` | 退回核对分区、路径和控制量。不能隐藏差异、制造顺序或分摊未知残差 |
| `DESIGN_MISMATCH`、`ASSIGNMENT_CONFLICT`、`MODEL_NOT_CONVERGED` | 暂停推断。更换设计或方法另起版本，保留原失败原因。因果工具的 `UNIDENTIFIED` 是已查明识别缺口的正常结果 |
| `FEATURE_LEAKAGE`、`OUT_OF_SUPPORT`、`DISCLOSURE_RISK` | 不交付受影响的估计或明细。按可知时点重建样本、限制范围或改用核准的汇总结果后重新评估 |
| `RESULT_LIMIT_EXCEEDED`、`BUDGET_EXCEEDED` | 分别处理报文上限与运行配额。前者是本域码，须调整已批准的问题范围或升级契约，单纯增加算力无法解决。后者是平台通用码，原 `RESOURCE_LIMIT_EXCEEDED` 已并入 |

<a id="refs"></a>

### 引用从哪里来

每个引用类输入字段都在 YAML 的 `refs` 中声明类别和来源，规则见[引用闭合](../../../architecture/revision-v0.4.md#closure)。

| 字段 | 类别 | 来源与登记 |
| --- | --- | --- |
| `dataset_ref`、`cohort_dataset_ref`、`event_dataset_ref`、`control_ref` | `result` | 数据或加工服务的取数、变换工具产生的数据集版本。`control_ref` 是对照单元清单的数据集版本。后三个字段名表示角色，来源工具输出的字段是 `dataset_ref`，YAML 里写作 `工具名#dataset_ref` |
| `comparison_ref` | `result` | `analytics.trend` 返回的 `analysis_ref`，字段名表示它在分解中的角色，YAML 里写作 `analytics.trend#analysis_ref`。须是两期比较的结果，单期汇总没有差额，不能分解 |
| `scope_ref`（`analytics.trend` v2 单期汇总） | `result` | `action.get_task_status` 返回的 `confirmed_scope_ref`，多操作归并时取 `memory.track_outcome` 输出的同名字段 |
| `path_ref`（分解） | `result` | `semantic.get_metric_relationship` 返回的核准分解路径 |
| `study_ref` | `result` | 内联 `study` 由 [ANA-01](../capabilities/method-registry.md#study) 校验后登记到 [`analysis_study`](../data-model.md#table-analysis-study)，输出返回引用。已有引用时直接传引用，两种写法互斥 |
| `metric_ref` | `definition` | 语义服务登记的口径版本，类别 `semantic.metric` |
| `method_ref` | `definition` | [方法目录](../capabilities/method-registry.md)，类别 `analytics.method` |
| `model_ref` | `definition` | 已登记的模型版本，类别 `analytics.model`。训练与发布走治理流程，不属于工具范围 |
| `path_ref`（漏斗）、`cohort_ref`、`backtest_ref`、`taxonomy_ref`、`sampling_ref` | `definition` | [`analysis_definition`](../data-model.md#table-analysis-definition) 中的步骤路径、同期群、回测方案、分类体系和抽样方案，类别依次为 `analytics.path`、`analytics.cohort`、`analytics.backtest_plan`、`analytics.taxonomy`、`analytics.sampling_plan` |

`definition` 类引用由调用方用 `platform.list_refs` 按类别发现获准版本。服务端仍逐次核对版本、用途和生效状态，生效状态读自 CP01。

### 同步与挂起

`analytics.trend`、`analytics.attribution`、`analytics.correlation` 和 `analytics.hypothesis_test` 为 `sync`，必须在期限内返回结果或错误。`analytics.funnel`、`analytics.retention`、`analytics.regression`、`analytics.causal_inference`、`analytics.forecast`、`analytics.segment` 和 `analytics.text_topics` 为 `async_capable`，预估超出同步期限时返回公共挂起结果，由平台任务承接续跑，[ANA-06](../capabilities/evidence.md#boundary) 的提交清单规则不变。落库的计算按规范化输入摘要去重，相同输入返回原 `analysis_ref`，不声明 `IDEMPOTENCY_CONFLICT`。

<a id="response-curve"></a>

### 响应曲线如何交给决策服务

[决策服务](../../decision/capabilities/simulation.md)需要按档位的投放响应表。产出路径是 `analytics.causal_inference` 的可选输出 `response_curve`，不新增工具。研究设计的 `dose` 写明剂量角色、单位、对照点和档位。识别成立时按组成项和档位返回估计。

```json
{
  "analysis_ref": "an_response_aug@1",
  "study_ref": "design_budget_response@1",
  "identification": "ESTIMATED",
  "response_curve": {
    "dose_role": "channel_budget",
    "dose_unit": "minor",
    "currency": "CNY",
    "outcome_unit": "person",
    "effect": "incremental_vs_reference",
    "reference_level": 0,
    "interaction": "additive_assumed",
    "interpolation": "none",
    "points": [
      {"component_key": "S", "level": 2000000, "estimate": 350},
      {"component_key": "S", "level": 5000000, "estimate": 800},
      {"component_key": "F", "level": 3000000, "estimate": 450}
    ]
  }
}
```

上面只摘出三行，完整的十个档位见[可手算的响应表](../../decision/capabilities/simulation.md)。约定如下。

| 项目 | 约定 |
| --- | --- |
| 适用范围 | 只在 `identification=ESTIMATED` 时返回。`UNIDENTIFIED` 不带曲线，决策侧只能做明确标注的假设试算 |
| 支持域 | 只有 `points` 列出的档位有估计。`interpolation=none` 时不得在档位之间或对照点与最低档之间插值。`linear_within_support` 只允许在最小与最大档之间线性取值 |
| 外推 | 任何超出最大档、低于最小档或更换人群、期间的请求返回 `OUT_OF_SUPPORT`，不延长曲线 |
| 组成项 | `interaction=additive_assumed` 表示各组成项相加是研究登记的假设，须写入 `limitations`。`joint_estimated` 表示已按组合估计，点的 `component_key` 为组合键 |
| 金额档位 | `dose_unit=minor` 时 `level` 是最小货币单位的整数，并带 `currency` |
| 大表 | 超过 512 个点时改由 `curve_dataset_ref` 交付，经数据集管理器登记 |

决策问题在 `response.analysis_ref` 中绑定这份记录。决策服务读取曲线后不再改动数值，环境系数由问题定义另行给出。

<a id="admin"></a>

## 管理接口

以下入口由 `hi-api` 的受限管理接口提供，不进入 MCP 目录，依据见[人工处置入口](../../../architecture/revision-v0.4.md#product)。内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本域，生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 归 CP01。

| 接口 | 调用方 | 作用 |
| --- | --- | --- |
| `SubmitMethod` | 分析负责人、RDE | 提交方法版本及正反例，进入评审。批准后经 CP01 发布流程生效，发布 `analytics.method.changed` |
| `RegisterModel` | 模型负责人 | 登记离线训练得到的模型版本、训练批次、评估记录和适用范围。训练在受控环境完成，不经工具触发。发布同样走 CP01 |
| `RegisterDefinition` | 分析负责人 | 登记步骤路径、同期群、回测方案、分类体系和抽样方案的版本 |
| `RetireDefinition` | 分析负责人、治理角色 | 请求停用或撤销方法、模型或定义。CP01 改变生效状态后发布事件，[ANA-06](../capabilities/evidence.md) 按依赖索引发布 `analytics.record.invalidated` |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 ANA-06 实现，不由人直接调用。按 `erasure_ref` 处置本域的分析记录、研究设计、模型输入引用和诊断件。受影响记录发布 `analytics.record.invalidated`。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [ANA-06 的本域执行](../capabilities/evidence.md#erasure) |

<a id="events"></a>

## 发布的事件

| 事件 | 发布模块 | 排序键 | 已知订阅方 |
| --- | --- | --- | --- |
| `analytics.method.changed` | ANA-01 | `definition_id` | MON-03、DEC-06、QUALITY-06 |
| `analytics.record.invalidated` | ANA-06 | `analysis_ref` | RUL-03、MON-06、DEC-06、VIS-06、MEM-06、CP06 |

载荷结构见 [YAML 的 `events`](analytics.yaml)。投递为至少一次，消费方按事件标识去重。本服务订阅的事件及处理见[订阅的事件](#subscriptions)。

<a id="subscriptions"></a>

## 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `data.dataset.state_changed` | DATA-05 | ANA-06 | 按 `analysis_dependency` 把依赖该版本的分析记录置为失效 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `analytics.record.invalidated` |
| `memory.feedback.confirmed` | MEM-04 | ANA-06 | `feedback_kind` 为 `method` 时，登记更正记录并把原分析记录置为失效，标明替代关系 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工 | `analytics.record.invalidated` |
| `semantic.definition.changed` | SEMANTIC-01 | ANA-06 | 回滚或撤销时，把依赖被撤版本的分析记录置为失效。新版本激活不使旧记录失效，只标明有新口径 | 事件标识。排序键 `scope_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `analytics.record.invalidated` |
| `platform.definition.activated` | CP01 | ANA-01 | `owner_service` 为本服务时，把方法、模型与分析定义的新版本加入本域的可选版本索引，生效状态仍读自 CP01，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `analytics.method.changed` |
| `platform.definition.retired` | CP01 | ANA-01 | `owner_service` 为本服务时，把方法、模型与分析定义的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `analytics.method.changed` |
| `platform.definition.revoked` | CP01 | ANA-01 | `owner_service` 为本服务或本域引用了该版本时，停止按该方法或模型受理，转交 ANA-06 使依据它的分析记录失效 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `analytics.method.changed`、`analytics.record.invalidated` |
| `platform.grant.revoked` | CP02 | ANA-06 | 把依据该授权读取样本的分析记录置为失效 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `analytics.record.invalidated` |
| `platform.resource.invalidated` | CP06 | ANA-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：分析记录置为失效。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `analytics.record.invalidated` |
| `platform.erasure.requested` | CP06 | ANA-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置分析记录、研究设计、模型输入引用和诊断件 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `analytics.record.invalidated` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

## 业务调用与返回示例

### 自然日比率和自然月金额如何兼容

[总架构的 `analytics.trend` 例子](../../../platform/contracts/README.md#contracts)以日比率为限定契约 v1，输入含 `baseline_date` 和 `current_date`。月度金额作为 v2 能力在 P1 与分解场景一起验收，工具名保持不变。宿主在注册信息中选择兼容版本，不能靠改变度量名称来绕过旧 Schema。

v2 将调用分为带判别字段的互斥分支。选择月窗口时还须核实[方法支持的统计粒度](../capabilities/method-registry.md)，日比率方法不能自动扩展到月去重。`measure_kind` 必须与 `metric_ref` 的登记类型一致。每个窗口用业务日期的起点和右开端点表达，配 IANA 时区。服务端核验日历边界、粒度、实际覆盖和允许的比较方式。分支不接受额外字段。

| 类型 | 度量约束 | 输出约束 |
| --- | --- | --- |
| `rate` | 限于以百分数展示的无量纲比率，接口传小数，保留分子分母并校验适用范围 | 使用 `delta_pp` 表示百分点，`relative_change` 为小数 |
| `amount` | 核实币种与最小货币单位，全程用整数 | 返回 `baseline_minor`、`current_minor`、`delta_minor` 和 ISO 4217 的 `currency`，不输出 `baseline`、`current`、`unit`、`delta_absolute`、`delta_pp` |
| `count` | 同一口径下的去重人数、单数等，指定计数单位 | `delta_absolute` 为可正可负的整数，注明单位 |

人均金额属于元/人。华东复盘按已登记公式从月整体金额和人数重算，交由分解方法核对。若要单独返回元/人、单/人等复合单位的趋势，需先扩充可识别单位的契约。不得把任意除法结果都当作百分数。

下面是与语义服务华东月报衔接的示例报文。假设宿主已选择支持月度金额的 v2 契约，示例字段由本方案提出。

```json
{
  "jsonrpc": "2.0",
  "id": 51,
  "method": "tools/call",
  "params": {
    "name": "analytics.trend",
    "arguments": {
      "dataset_ref": "ds_east_total@1",
      "metric_ref": "new_paid_amount@1",
      "measure_kind": "amount",
      "period": "calendar_month",
      "baseline_window": {"start": "2026-05-01", "end_exclusive": "2026-06-01"},
      "current_window": {"start": "2026-06-01", "end_exclusive": "2026-07-01"},
      "time_zone": "Asia/Shanghai"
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
      {"type": "text", "text": "华东新客支付金额由 400 元降至 330 元，减少 70 元，下降 17.5%。"}
    ],
    "structuredContent": {
      "run_id": "run_east_07",
      "analysis_ref": "an_east_month@1",
      "method_ref": "amount_difference@1",
      "metric_ref": "new_paid_amount@1",
      "measure_kind": "amount",
      "baseline_minor": 40000,
      "current_minor": 33000,
      "delta_minor": -7000,
      "currency": "CNY",
      "relative_change": -0.175,
      "limitations": ["CALENDAR_MONTH_TOTALS_31_VS_30_DAYS"],
      "evidence_refs": ["ds_east_total@1", "snap_east_07"]
    }
  }
}
```

金额按[统一约定](../../../architecture/revision-v0.4.md#protocol)用最小货币单位的整数。上例 40000 分即 400 元，差额 −7000 分即 −70 元，换算成元只在展示层做一次。v2 的两期值、`relative_change` 和各分支变化字段允许在无定义时返回 `null` 并附对应原因。若数据缺失导致任务必须阻断，不能把所有字段设为空后当作一次合格比较。结果消费端检查类型、单位、限制、方法与证据，绝不从自然语言反解析数值。

### 失败处理与结论边界

鉴权、预算、任务追踪、引用和重试由宿主与服务端执行。协议级错误按 JSON-RPC 处理，工具无法执行时返回 `isError: true`、脱敏原因码、追踪标识与可否重试。下表是建议的区分方式。

| 现象 | 工作流处理 |
| --- | --- |
| 宿主只有日比率契约，用户要求按自然月比较金额 | 启动前发现契约不兼容。允许交付已校验的原始月度取数，提示缺少金额比较能力 |
| `SAMPLE_GRAIN_MISMATCH` 或 `MISSING_DENOMINATOR` | 指明所需键、分子分母和范围，退回 [`metric-query`](../../../skills/README.md#S01) 或 [`dataset-preparation`](../../../skills/README.md#S02) |
| `ACCESS_DENIED` 或授权范围变化 | 拒绝执行和历史复用，不暴露被拒数据的内容或规模 |
| [`quality.check_readiness`](../../quality/contracts/README.md#check_readiness) 返回 `BLOCK` | 即使工具本身成功，停止所有依赖该来源的分析和发布 |
| 已完成检验且区间包含零 | 交付点估计和区间，陈述证据不足。禁止通过更换主指标或改变截止日寻求显著结果 |
| 对照不可用，仍有合法的同期统计 | 独立登记描述性记录，明确原问题中的因果关系仍待验证。不可把新记录当成干预效果交给决策服务 |
| 预测迭代未收敛、任务超时或结果残缺 | 保留失败说明，禁止发布未完成的模型或结果。明确终态后才能重试，回到基线时另记版本 |
| 声明 `async_capable` 的工具返回 `status: PENDING` 与 `task_ref` | 这不是失败。按 `poll_after` 用 `platform.get_task` 取终态，终态结果仍按该工具的输出结构校验。放弃时用 `platform.cancel_task` |

<a id="skills"></a>

## 专家组合与数据治理

### 同一个问题如何跨任务分支

| 任务阶段 | 技能与判断 | 交付给下一步 |
| --- | --- | --- |
| 发现变化 | [`metric-query`](../../../skills/README.md#S01) 核验完整来源，[`metric-analysis`](../../../skills/README.md#S03) 选择基准和单位 | 输入快照、两期值与 `calc_42` |
| 定位差额 | [`attribution-analysis`](../../../skills/README.md#S07) 确认互斥分组，[`knowledge-lookup`](../../../skills/README.md#S12) 取回同期事件出处 | 互相独立的贡献记录、残差、待验证假设 |
| 追查步骤 | [`dataset-preparation`](../../../skills/README.md#S02) 构造事件样本，[`funnel-analysis`](../../../skills/README.md#S08) 固定重入和观察窗 | 每步用户集合的计数及排除原因 |
| 评估改动 | 随机分配成立时用 [`experiment-evaluation`](../../../skills/README.md#S11)，有适当对照时另立 [`causal-evaluation`](../../../skills/README.md#S17) 设计 | 效应、区间、适用人群与识别限制。不满足时停止推断 |
| 复核交付 | [`report-generation`](../../../skills/README.md#S04) 生成草稿。另有独立审稿任务时，[`report-review`](../../../skills/README.md#S05) 检查证据与表述 | 获准的说明和证据摘要。通知由另行授权的交付流程处理 |

最小分析 Agent 可以只启用 [`metric-analysis`](../../../skills/README.md#S03) 并使用预先授权的数据集。若需从业务词开始补取数据，增加 [`metric-query`](../../../skills/README.md#S01)。外部宿主只获得获准的汇总、结论强度、单位、限制和可见证据。审批、模型发布和外部执行都不能通过一个分析参数开启。
