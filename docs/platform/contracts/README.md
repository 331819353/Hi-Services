# 跨服务对象与 MCP 调用契约

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md) · [统一契约工程设计](../../engineering/contracts.md)

> **工程规格 v0.1**　支持 12 个领域、76 个具名工具、77 组输入输出契约。此处提供协议映射、校验与版本策略，供 RDE、业务服务开发和测试人员协作。目录文件是设计样本，不构成已配置的工具或授权。

**一份工具契约有三个使用层次。** [目录结构](catalog.schema.json)校验描述字段，各领域 YAML 内的 Schema 校验单次输入输出，[内部交换结构](protocol.schema.json)约束受信上下文、使用决定、等待、失败和事件。三者都不能替代真实的身份、业务和证据验证。

<a id="contracts"></a>

## 共享对象与 MCP 契约

### 传递引用与证据

工具之间优先传递类型明确的引用和必要摘要。大表、明细、文件、凭据和含个人信息的日志留在受控系统内。引用本身不授予访问权，每次解引用都重新鉴权。

| 对象 | 最少需要记录的内容 | 主要生产者 → 消费者 |
| --- | --- | --- |
| 运行上下文 `run_id` | 发起主体、代理身份、用途、授权范围、预算、步骤、追踪标识 | 运行时 → 全链路，身份取自可信会话 |
| 口径 `metric_ref` | 指标标识、版本、生效时间、粒度、单位、时区、去重和过滤条件 | 语义 → 数据、加工、分析、质量 |
| 查询计划 `query_ref` | 口径、数据源、参数化查询、投影列、过滤条件、成本估计、有效期 | 语义 → 数据 |
| 源快照 `snapshot_ref` | 数据来源、版本或水位、分区、读取时间、可重放范围 | 数据 → 加工、质量、审计 |
| 数据集 `dataset_ref` | 源结果或派生结果、来源引用、粒度、键、时间窗、结构、口径版本、敏感级别、保留期 | 数据、加工、分析或决策等生产方经数据集管理器登记 → 获授权的消费者 |
| 变换记录 `transform_ref` | 输入输出数据集、变换版本、参数、前后粒度、行数和核对量 | 加工 → 血缘索引、质量、审计 |
| 分析记录 `analysis_ref` | 输入数据集、口径、问题、方法与版本、样本、基准、结果和限制 | 分析 → 展示、决策、复盘 |
| 校验记录 `quality_ref` | 目标版本、用途、覆盖范围、依赖、检查及策略版本、预期与实际、严重程度、状态、有效期及适用受众 | 质量 → 编排器、展示、交付 |
| 事实包 `facts_ref`、策略 `rule_ref` 与判定 `evaluation_ref` | 政策版本、业务时点、场景、事实及口径版本、命中项、理由、结果、试算或正式标记 | 规则 → 监控、决策、复盘 |
| 证据 `evidence_refs` | 数据集、计算记录、参数、规则、文档片段、可复现条件 | 分析、知识 → 报告、复核、决策 |
| 产物 `artifact_ref` | 不可变内容版本、内容摘要、访问范围、模板和证据映射 | 展示 → 质量、交付 |
| 知识与事件来源 `document_ref`、`citation_ref` | 文档版本、片段定位、出处、有效时间、可见范围与冲突 | 知识 → 分析、质量、展示 |
| 监控 `monitor_ref`、事故修订 `alert_ref`、事件 `event_id` | 定义、业务窗口、输入版本、状态迁移、去重及更正依据 | 监控 → 编排器、交付 |
| 情景 `scenario_ref`、方案 `decision_ref` | 目标、假设、预测与响应关系、成本、硬约束、风险、可行性及候选版本 | 决策 → 负责人、交付、复盘 |
| 交付意图 `intent_ref`、审批 `approval_ref` | 主体、目的、确切内容或方案、动作、接收范围、有效期、授权状态 | 编排器、审批系统 → 执行 |
| 执行记录 `operation_id`、回执 `receipt_ref` | 业务幂等键、尝试、目标系统、已证实的效果层次、部分结果与未知项 | 交付 → 监控、复盘 |
| 记忆 `memory_ref`、效果 `outcome_ref`、候选 `case_ref` | 允许保留的摘要、用途、期限、执行依据、观察期、复核和撤回 | 记忆 → 复盘、知识 |
| 反馈 `feedback_id` | 原始运行、修正或实际效果、来源、可见范围、审核状态 | 记忆 → 人工复核、知识、评测 |

时间窗采用左闭右开区间，保存 IANA 时区。比率在接口中采用小数，展示时转换成百分数。绝对变化用原始单位或百分点，相对变化以基准值为分母。分母为零时相应结果为空并附原因，基准值为零时只计算有定义的绝对变化。

**引用如何衔接**　源查询和派生结果都通过 `dataset_ref` 交付，加工派生版本另关联 `transform_ref`。分析和决策若需交付可独立复用的表，也通过同一管理器登记数据集，保留分析记录或方案引用。分析记录引用实际使用的数据集，可通过 `evidence_refs` 返回给调用方。下方趋势示例中的 `ds_paid_by_channel_42` 唯一指向一版输入数据集，`calc_42` 是产生的分析记录。分析记录的证据指向输入，成稿时再引用分析记录，避免自引用。产物只改配色时复用分析记录。变换版本改变时，重新校验派生结果，并重算受影响的分析和报告。

### 工具注册和调用

工具名采用 `域.动词或动宾短语`，例如 [`analytics.trend`](../../services/analytics/contracts/README.md#trend)。每个工具登记维护人、描述、输入与输出 JSON Schema、契约版本、权限、数据分级、操作类型、超时、成本限制和重试策略。MCP Server 通过协议提供名称、描述及 Schema 等标准信息，其余治理属性保存在平台注册中心。

下面展示 [`analytics.trend`](../../services/analytics/contracts/README.md#trend) 的 v1 日比率契约。P0 比较同一支付转化率的两个完整自然日。示例特意限定为比率和单一时区，累计值、金额等类型需要对应的单位和输出约束。数值与[支付转化率案例](../../scenarios/analysis.md#example)一致。

**工具描述样例**

```json
{
  "name": "analytics.trend",
  "description": "按业务自然日比较同一口径的两期比率，返回百分点差和相对变化。",
  "inputSchema": {
    "type": "object",
    "required": ["dataset_ref", "metric_ref", "baseline_date", "current_date", "time_zone"],
    "properties": {
      "dataset_ref": { "type": "string", "minLength": 1 },
      "metric_ref": { "type": "string", "minLength": 1 },
      "baseline_date": { "type": "string", "format": "date" },
      "current_date": { "type": "string", "format": "date" },
      "time_zone": { "type": "string", "enum": ["Asia/Shanghai"] }
    },
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "required": ["run_id", "analysis_ref", "baseline", "current", "delta_pp", "relative_change", "limitations", "evidence_refs"],
    "properties": {
      "run_id": { "type": "string" },
      "analysis_ref": { "type": "string", "minLength": 1 },
      "baseline": { "type": ["number", "null"] },
      "current": { "type": ["number", "null"] },
      "delta_pp": { "type": ["number", "null"] },
      "relative_change": { "type": ["number", "null"] },
      "limitations": { "type": "array", "items": { "type": "string" } },
      "evidence_refs": { "type": "array", "minItems": 1, "items": { "type": "string" } }
    },
    "additionalProperties": false
  }
}
```

**MCP 调用样例**

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "analytics.trend",
    "arguments": {
      "dataset_ref": "ds_paid_by_channel_42",
      "metric_ref": "paid_conversion@3",
      "baseline_date": "2026-06-01",
      "current_date": "2026-06-08",
      "time_zone": "Asia/Shanghai"
    }
  }
}
```

**成功响应样例**

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "isError": false,
    "content": [
      { "type": "text", "text": "支付转化率从 10% 降至 8%，下降 2 个百分点，相对下降 20%。" }
    ],
    "structuredContent": {
      "run_id": "run_42",
      "analysis_ref": "calc_42",
      "baseline": 0.10,
      "current": 0.08,
      "delta_pp": -2.0,
      "relative_change": -0.20,
      "limitations": [],
      "evidence_refs": ["ds_paid_by_channel_42"]
    }
  }
}
```

v2 支持自然月、金额和人数等类型，适用单位和变化字段见[分析服务](../../services/analytics/contracts/README.md#mcp)。旧宿主只识别 v1 时，新增任务须先验证支持的契约版本，不能将金额套用百分点字段。服务还要检查日期顺序、快照覆盖、指标版本和数据集粒度。`run_id` 由受信任的运行时生成，调用方不能通过模型参数指定用户身份或冒充审批人。消费端验证 `structuredContent` 后再计算或渲染，避免从自然语言反解数字。接入只支持文本结果的宿主时，适配层提供相同结构的序列化文本并校验。

协议级错误使用 JSON-RPC 错误响应。工具执行失败通过 `isError: true` 和脱敏错误信息返回，包含业务错误码、能否重试及追踪标识。质量检查发现缺数时，检查工具本身可以正常成功，业务状态为 `BLOCK`。编排器必须同时检查调用结果和业务状态。

<a id="objects"></a>

## 引用有效范围与运行上下文

### 对象标识与不可变版本

[共享对象定义](#contracts)登记共享引用。这里规定如何使用它们。

| 识别对象 | 必须稳定的范围 | 可以变化的部分 |
| --- | --- | --- |
| 任务与步骤 | `run_id` 标识一次编排，`step_id` 在运行内唯一，`attempt_id` 区分尝试 | 等待、重试及迁移记录追加保存。用户重新发起可产生新运行 |
| 定义与计划 | 指标、规则、模型、模板、参数和合同版本在一次计算内固定 | 定义换版后创建新的计算分支，保留旧分支 |
| 数据与产物 | `snapshot_ref`、`dataset_ref`、`analysis_ref`、`artifact_ref` 指向确定内容，支持不透明 ID 或带版本 ID | 可更新访问政策、存储副本和保留状态。内容或范围改变需新版本 |
| 证据与质量 | `evidence_refs` 指向上游依据。校验记录绑定受检对象、版本、用途、检查项和时效 | 新检查生成新记录，过期、撤回或失效需解释 |
| 政策与方案 | `facts_ref` 固定事实，`evaluation_ref` 固定一次判定，`decision_ref` 固定备选方案与边界 | 政策变化、新预算、输入修订均触发受影响步骤的复核 |
| 外部动作 | `intent_ref` 固定业务意图，`approval_ref` 绑定批准范围，`operation_id` 识别操作，`receipt_ref` 保留外部证据 | 多次尝试归属同一操作。新增业务请求、更正或补偿分别成链 |

**同一批次名称不足以证明同一快照。** 多个计划可共享 `snapshot_group_ref` 描述同一输入约束。执行后按实际读到的版本、分区及水位核实能否合并。多源之间没有共同事务快照时，记录逐源快照及可容许的截止差异。无法满足业务一致性时停止联合结论。

**五种时间分别保存**　业务事件时间决定计入哪个窗口，信息可见时间决定当时能知道什么，规则或定义生效期决定使用哪个口径，实际运行时间决定读取与留证，审批和保留期限决定能否继续使用。回放原报告与使用新事实重算需分别标识。自然日、周、月用 IANA 时区和左闭右开区间，明确节假日和可比期规则。

### 运行上下文示例

以下是受信运行端保存的运行摘要，具体服务只取得本步骤需要的字段。示例对应[转化率复盘](../../scenarios/analysis.md#example)，并不扩充 [`analytics.trend`](../../services/analytics/contracts/README.md#trend) 的 `arguments`。

```yaml
run_id: run_42
step_id: trend
attempt_id: trend_try_01
template: metric-analyst@0.2.0
purpose: operations_review
principal_ref: principal_ops_site
delegation_ref: delegated_session_42
intent: explain_change
contract: analytics.trend@1
input:
  dataset_ref: ds_paid_by_channel_42
  metric_ref: paid_conversion@3
  time_zone: Asia/Shanghai
  baseline_date: "2026-06-01"
  current_date: "2026-06-08"
input_checks:
  - quality.check_readiness
  - quality.validate_dataset
output:
  analysis_ref: calc_42
  evidence_refs: [ds_paid_by_channel_42]
delivery_allowed: false
```

这里的 `input_checks` 只列前置要求。计算结果供报告或预警使用前还要核验 `qr_paid_calc_42` 所覆盖的用途和时效，超出范围时另行复核。`contract` 是平台注册信息。对外发现的工具名仍为 [`analytics.trend`](../../services/analytics/contracts/README.md#trend)。`delivery_allowed` 表示该运行的上限。即使后来有用户口头要求，发送也要走有资格的交付模板和新的权限检查。

### 接口校验与降级

- 工具注册时声明输入输出 Schema、支持的语义类型、单位、空值和成本范围。调用端校验参数，服务端再次验证，消费端校验结构化输出。出错信息只返回允许披露的原因、可否重试及追踪号。
- 依次检查传输、JSON-RPC、工具 `isError`、业务结果和交付资格。空结果、结果未知、质量阻断和业务无解均不能解释成数值零。文本宿主可接收经验证的等价序列化结果，不能从叙述中猜测审批或数值。
- 计划将“支付金额”和“日支付转化率”绑定到不同契约约束。只支持日比率的宿主不能把人民币填入 `delta_pp`。缺少月度金额契约时仍可交付获准的原始月汇总，标注未完成比较的原因。
- 具名工作流可用已注册的确定性模板组织经过核验的事实。例如复盘同月投放额度和实际消耗，计算使用率并由分析服务登记描述性结果。模板受版本、授权和质量约束。Agent 只能引用有权使用的记录，不能自行写入分析结论或跳过校验。
- 共享对象可以按需通过受控资源接口读取。对已过期、跨租户或无权访问的引用使用防泄露响应。引用可解析只表明对象存在，不能作为业务质量证明。

[服务目录](../../services/README.md) · [契约目录结构](catalog.schema.json) · [内部交换结构](protocol.schema.json) · [调用过程](#dispatch) · [字段约束](#values) · [结果与错误](#errors) · [验收](#tests)

<a id="catalog"></a>

## 一个能力如何登记

以“分析日指标变化”为例。Skill 决定是否要比较、缺哪个输入、什么时候停止。服务内部的比较方法接收合格样本，按正式定义计算。[`analytics.trend`](../../services/analytics/contracts/README.md#trend) 是受权限和 Schema 约束的调用入口。模板给出允许的版本与方法，平台注入实际主体和资源上限。**业务指标名不会变成工具名**。同一契约可处理支付转化率和缺货率，风险方向由各自的政策判断。

### 给不同角色的材料

| 材料 | 谁用 | 包含与不包含的内容 |
| --- | --- | --- |
| [工具总目录](../../roadmap/traceability.md) | 产品和业务负责人 | 场景、归属、操作类型和首次建设阶段 |
| [专家与任务设计](../../skills/README.md#skills) | 分析师与 RDE | 24 个 Skill 的选择、产物、分支和停止条件。允许直接调用单项工具 |
| [分服务设计和 YAML](../../services/README.md#services) | 服务研发、接入方、测试 | 模块、操作、字段、版本、输入输出示例及错误码。每个服务一份独立目录 |
| [平台公共机制](../README.md)与[运行控制](../capabilities/orchestration.md#control) | 平台和运维 | 所有者、发布清单、授权、检查、资源、重试、审计和清理。只可由受信端配置 |
| [跨服务走查](../../scenarios/README.md) | 联调和验收 | 用具体业务版本及结果逐步核实从意图到回执的交接 |

### 文件语义

`docs/services/<service>/contracts/<service>.yaml` 由 `service` 与 `tools[]` 构成。加载时将 YAML 的局部别名展开为可独立读取的 JSON 对象。只接受 JSON 可表示的值，拒绝重复键、非有限数、自定义类型和越界引用。对不受信的导入先限制文档大小、嵌套和别名展开次数。

| 字段 | 解释 | 目录校验之外仍需检查 |
| --- | --- | --- |
| `name`、`version` | 服务限定名和契约主版本，二者联合唯一 | 前缀和文件归属一致。主版本不是 MCP 协议版本或业务定义版本 |
| `phase`、`operation` | 首发阶段及读、算、写、执行 | 发现权限和副作用清单独立控制。生成数据的计算也要预算和保存依据 |
| `module`、`description` | 负责入口语义的主模块编号与简短说明 | 主模块在本领域有定义。内部可依赖多个模块，无需各拆一个工具 |
| `inputSchema`、`outputSchema` | JSON Schema Draft 2020-12 的参数对象和正常结构化结果 | 单独验证 Schema 自身、格式、分支与实例。对象顶层拒绝未登记属性 |
| `example.arguments`、`example.result` | 一组输入与对应结构化输出 | 核对业务约束及数值，不能把示例中的身份或引用当成真实授权 |
| `errors` | 该工具常见执行失败代码 | 叠加平台通用失败。业务返回的阻断、无解、结果未知等另有状态 |

[目录 Schema](catalog.schema.json)校验每条描述的外形，不会递归执行字段中保存的另一份 Schema，也不能靠 `uniqueItems` 实现按名称和版本去重。登记器须分别执行[验收清单](#tests)的检查。文件中小写的 `read / compute / write / execute` 对应总表的读、算、写、执行。[`analytics.trend`](../../services/analytics/contracts/README.md#trend) 有两份契约，其余工具各一份。两个版本只占一个逻辑名称。

### 注册中心还要保存哪些配置

下例为一份**内网演练绑定**。统一的默认配置可以复用，但不允许工具缺少有效值时自动选择无限额或全权限。配置版本与契约版本独立升级。

```yaml
binding_ref: bind_trend_day_eval@1
tool: analytics.trend
version: 1
owner: analysis_methods
release_ref: release_stock_review@1
environment: evaluation
allowed_templates: [inventory-review@1]
allowed_purposes: [operations_review]
permission_ref: perm_rate_compare@1
accepted_data_class: internal_aggregate
data_location: governed_compute
preconditions: [stock_source@1, stock_pairs@1]
postconditions: [stock_calc@1]
timeout_ms: 30000
max_total_attempts: 2
budget_ref: budget_stock_review@1
on_unknown: reconcile
external_effects: []
```

运行资格取模板、工具、主体、用途、资源、环境和当次批准的交集。`max_total_attempts` 表示上限，不授权任何一次重复提交。没有登记业务作用域、证据或目标能力时拒绝相应分支。

<a id="dispatch"></a>

## 发现、选择版本与调用

**同一业务契约可以有多个协议入口。** 下文说明 MCP 协作。若接入方只有函数调用或 HTTP，按[服务 API 映射](../../agents/host-integration.md#service-api)选定获准操作、版本和参数，复用同一应用端口。运行时的客户端名称、前缀、线程号和本地路径止于适配层，不能写入领域契约。

**宿主与任务分开登记。** `host_ref` 来自已验证的接入方及部署，模板从本次业务绑定解析。示例中的 `allowed_templates` 只授权所列模板。没有平台模板的外部 Agent 可申请独立的最小操作绑定，明确对象、用途、版本和输出限制，不能将模板缺失解释为通配。相同标准操作的多个入口共用授权、业务幂等和审计范围。

### 客户端协作

1. **协议与宿主校验**　按[协议版本](../../engineering/mcp.md#protocol)处理每次请求的能力声明或兼容入口的初始化协商。传输认证与业务委托分别核对。宿主自述支持某能力不能扩大实际授权。
2. **选择工具契约**　平台按登记的宿主能力、任务模板或单项绑定、明确支持版本、作用域和运行清单为本次授权绑定选择一个可用版本。无交集则不提供该操作。两个互不兼容的宿主可通过各自绑定使用同名工具的不同版本。
3. **按权限发现**　`tools/list` 返回本次可见的名称、描述和输入 Schema，并在所用协议及宿主支持时声明输出 Schema。对同一授权和发布绑定，同名工具只能对应一份已选择的结构。分页遍历发现结果，刷新目录时重新核对绑定。既有运行继续使用锁定的兼容版本，安全撤销立即生效。
4. **发起调用**　`tools/call` 只在 `params.name` 和 `params.arguments` 携带工具名和业务参数。模型不能添加 `version`、`role` 或一个自造的批准标志来覆盖选择。协议自身的标准元数据按协议处理，不当作业务权限。
5. **服务端执行**　复核 Schema、作用域、版本、窗口、前置检查和资源，登记执行尝试。受限引用经对应服务授权解析。高风险写入还需在提交前重新核实精确目标、有效批准和唯一业务意图。
6. **消费端验收**　按[结果与错误](#errors)顺序校验，先落证据再交给下一个步骤。若接口只能提供文本，由受信适配器提供结构化对象的等价 JSON 序列化，并执行同样校验。不得从散文截取一段数字代入下游。

**版本例子**　[`analytics.trend`](../../services/analytics/contracts/README.md#trend) v1 只接受指定时区两个完整日的比率。v2 支持不同类型和周期。月度金额任务若只见 v1，停止比较或提供明确标注的已核准汇总。不得把金额塞进百分点差。新旧服务同时存在时，验证实际发现的 Schema 与本次绑定的内容摘要一致。变更字段含义、必填项、空值、单位、错误处理或副作用都要评估兼容性。

### 同一次调用的两个视图

以下是业务参数视图，省略传输头与协议元数据。新接入目标的完整请求见[MCP 调用示例](../../engineering/mcp.md#call)。`id` 仅配对请求与响应，换连接后同一个数字不代表重复动作。

```json
{
  "jsonrpc": "2.0",
  "id": 801,
  "method": "tools/call",
  "params": {
    "name": "analytics.trend",
    "arguments": {
      "dataset_ref": "ds_stock_by_group@1",
      "metric_ref": "stockout_rate@1",
      "baseline_date": "2026-06-01",
      "current_date": "2026-06-08",
      "time_zone": "Asia/Shanghai"
    }
  }
}
```

可信接入层单独注入的 `CallContext`。跨服务只向下一跳传递必要且可验证的受限委托。下例宿主为 `host_inventory_console@1`，平台按已核验的运行信息取得 `inventory-review@1` 模板。这里使用身份和预算记录的引用，没有可重用凭证。

```json
{
  "tenant_id": "pilot_retail",
  "principal_ref": "principal_stock_ops",
  "delegation_ref": "delegation_stock_08",
  "host_ref": "host_inventory_console@1",
  "purpose": "operations_review",
  "run_id": "run_stock_08",
  "step_id": "trend",
  "attempt_id": "stock_trend_try_01",
  "policy_rev": "tenant_policy@4",
  "deadline_at": "2026-06-09T09:00:00+08:00",
  "budget_ref": "budget_stock_review@1",
  "trace_id": "trace_stock_08"
}
```

返回的业务对象匹配 v1 的 `outputSchema`。已产生可核验的计算对象，尚未获得外发许可。

```json
{
  "jsonrpc": "2.0",
  "id": 801,
  "result": {
    "isError": false,
    "content": [{"type": "text", "text": "试点缺货率从 4% 升至 8%，上升 4 个百分点，相对上升 100%。"}],
    "structuredContent": {
      "run_id": "run_stock_08",
      "analysis_ref": "calc_stock_08",
      "baseline": 0.04,
      "current": 0.08,
      "delta_pp": 4,
      "relative_change": 1,
      "limitations": [],
      "evidence_refs": ["ds_stock_by_group@1"]
    }
  }
}
```

如需正式用于预警，平台读取已完成的复核结果并产生本次使用决定。`UseDecision` 只表示该项消费所需的检查已经满足。授权、适用规则和其他前置条件仍由各自端口处理。服务端记录同时绑定请求主体、目标类型、受众、用途、依赖版本和策略代次。`valid_until` 仅表示质量匹配的最晚有效时刻，不能把计算步骤的委托延长到 09:15。09:00 的监控判定与后续建单分别使用新调用上下文并重查所有前提，不能传递此对象取得授权。

```json
{
  "target_ref": "calc_stock_08",
  "use": "monitoring_evaluation",
  "required_checks": ["stock_calc@1"],
  "quality_refs": ["qr_stock_calc_08"],
  "missing": [],
  "decision": "ALLOW",
  "reason_code": "REQUIRED_CHECKS_PASS",
  "checked_at": "2026-06-09T08:59:00+08:00",
  "valid_until": "2026-06-09T09:15:00+08:00"
}
```

**消费端反例**　若一次使用实际需要两个检查集，把第二个名称加入 `required_checks`，仍只传 `qr_stock_calc_08` 并声称 `missing=[]`，对象可能符合结构。消费方须回查权威记录究竟覆盖哪些要求。若只覆盖首项，拒绝这份使用决定，由 [CP02](../capabilities/authorization.md#boundary) 重算。可补证则等待，到期不得放行。一个记录可以覆盖多个要求，多个记录也可能只覆盖同一要求。

<a id="values"></a>

## 十二个服务共用的字段规则

| 类型 | 传输与持久化 | 只有服务端才能核实的内容 |
| --- | --- | --- |
| 对象标识 | `*_ref` 指向受管对象，精确版本可用 `@n` 或本身已唯一的标识。`*_id` 可表示一次运行、事件或操作 | 按字段语义解析对象类型和所属领域，核验版本、租户、范围及当前可见性。不得靠切割标识推断版本或访问路径 |
| 身份与业务对象 | 当前调用身份取自受信上下文。输入中指定的历史运行、受众、客户、案例作者或复核记录属于被查询对象 | 原运行和当前运行分别记录。模型不能通过填写原运行 ID 冒充其主体，复核人必须来自可验证记录 |
| 时间 | 完整日期用 `YYYY-MM-DD`。时刻用带偏移的 RFC 3339 字符串，另存 IANA 时区。窗口用左闭右开区间 | 核实开始早于结束、时区偏移正确、日历和可比周期一致。区分事件时间、已知时间和执行时间 |
| 金额和数量 | 资金控制优先使用整数最小货币单位，连同币种与精度登记。展示型金额按契约保存单位。计数保留整数 | 不同币种不得直接加总。跨语言实现采用精确十进制或整数，检查溢出与安全范围，约定一次舍入的位置 |
| 比率和变化 | 0.08 表示 8%。`delta_pp` 为两期比率差乘 100，`relative_change` 为基于基期的相对差 | 核对分子分母范围、粒度和可加性。基准 0 时相对差为 `null`，说明原因。百分比和百分点不能互换 |
| 空值和缺项 | 仅显式支持空的字段接受 `null`。缺省、未观察、零、空集合、无权和失败各有不同含义 | 缺失数据不能补为有效 0。完整覆盖且未命中才能声称该范围内无命中。被隐藏数据不能透过计数泄漏 |
| 分页与截断 | 仅使用契约中已声明的游标、数量或引用。排序含稳定次键。游标不暴露内部主键或访问策略 | 绑定租户、主体、用途、查询摘要、排序、版本、最后位置、时效与策略代次，重查授权。截断不能当完整样本 |
| 幂等键 | 写入和执行用已登记请求身份，需公开字段时由受信接入组件代填并核对。记录规范化载荷摘要 | 同键同内容查原状态，同键异内容冲突。新的 JSON-RPC ID、重试轮次、Agent 或时钟不能成为重复执行的理由 |
| 大对象与内容 | 只返回获准摘要、类型、可解析引用和必要的来源信息。文件与完整样本留在受控系统 | 禁止通过任意 URL、表达式或来源文字注入新权限。跨域共享还需检查受众与字段义务 |

**规范化示例**　幂等对比前按契约版本完成字段校验，固定可用的默认值、日期时区、金额精度与顺序规则。对象键稳定排序，列表只有声明为集合的才去重排序。对“先支付再退款”的有序步骤进行排序会改变业务意义。展示正文和文件以最终受审字节为准，内容变化后原批准不能沿用。工具契约不暴露默认值的字段，调用方不能自行填入猜测值。

<a id="errors"></a>

## 按顺序判定响应

| 层次 | 判断 | 允许的后续行为 |
| --- | --- | --- |
| 传输 | 是否收到能关联的完整响应 | 断线后查已登记步骤和提交状态。尤其不能因未收到回复重发写操作 |
| 协议 | JSON-RPC 结构、请求 ID、方法及参数合法 | 消息格式、未知方法、无效的协议参数由协议层报错。不把协议错误解释为数据为空 |
| 工具执行 | `isError` 及标准化失败原因 | 工具执行失败时读受控错误。若有成功结构的声明，错误内容不伪装成符合该结构的成功对象 |
| 结果结构 | 输出匹配本次绑定的 Schema，文本投影与结构一致 | 契约不符则隔离结果并告警。已可能发生的外部效果仍按操作账本对账 |
| 业务状态 | 完整性、适用范围、质量、判定、可行性、确认等级 | `BLOCK`、无解、无可用样本或 `UNKNOWN` 都可由一次成功的工具调用返回。按状态进入相应分支 |
| 使用与交付 | 当前用途、权限、证据、受众、意图与审批 | 获准阅读不代表可导出或发送。目标系统受理不能证明业务结果已生效 |

内部 `ToolFailure` 的示例。对外 `isError: true` 时由适配器把这四项按允许范围序列化到文本内容。必要时公开更笼统的失败码，详细原因保留在受限日志中。

```json
{
  "code": "WINDOW_MISMATCH",
  "retryable": false,
  "message": "所选快照没有覆盖两个完整业务日。",
  "trace_id": "trace_stock_08"
}
```

| 共用失败或处置 | 何时适用 | 重试规则 |
| --- | --- | --- |
| `ACCESS_DENIED`、`REFERENCE_UNAVAILABLE` | 无权、撤销、找不到或不可公开区分的引用 | 不重试探测。可信内部可记录更细的失效原因 |
| `CONTRACT_MISMATCH`、`VERSION_CONFLICT` | 版本不匹配或条件写冲突 | 获取当前版本并重新评估，不能覆盖新内容 |
| `IDEMPOTENCY_CONFLICT` | 同一请求身份携带不同参数 | 冻结分歧，核实原业务意图 |
| `BUDGET_EXCEEDED`、`DEADLINE_EXCEEDED` | 超出资源、排队或执行时间 | 核对已执行部分和消耗，必要时经批准收敛范围或新建任务 |
| `TEMPORARILY_UNAVAILABLE` | 暂时性依赖不可用，且可证明可重试 | 遵守退避、次数、授权和期限。执行类先核对原操作，`retryable` 只是必要条件之一 |
| `OUTPUT_INVALID` | 无法按已选择的输出契约验收 | 阻止进入下游，关联审计与已有操作，修复适配后复核 |

### 长任务和等待

跨会话的运行号、请求键、查询和控制权移交见[具名任务入口](../../engineering/workflow.md#submit)。

本目录的普通 `outputSchema` 描述该工具约定的业务返回。有些执行工具明确返回已登记的未决状态，这时用 [`action.get_task_status`](../../services/action/contracts/README.md#get_task_status) 继续查原操作。对于要求完整计算结果的接口，不能在超时时返回一个自造的 `job_id` 冒充完整结果。可信编排器可以在请求前选择持久工作流，在独立执行进程完成后按原契约验收。外部宿主若无兼容的异步接入方式，只开放能在约定期限内完成的入口，或中止并返回可核对的失败。

下面的 `RunWait` 保存在受信运行控制面，用于恢复原运行。客户端用户可以查看获准状态，不能拿它作为工具的 `structuredContent` 继续运算。

```json
{
  "run_id": "run_42",
  "step_id": "source_check_41",
  "wait_id": "wait_paid_partition_41",
  "state": "WAITING_DATA",
  "condition_ref": "need_paid_channel_b_41",
  "owner_ref": "payment_data_owner",
  "next_review_at": "2026-06-09T08:25:00+08:00",
  "row_version": 6
}
```

<a id="tests"></a>

## 用同一套门槛验收服务

1. **静态目录**　用 [catalog.schema.json](catalog.schema.json) 校验 12 份目录，核对所属服务、主模块、唯一名称与版本、阶段、操作类别。按本次基线应有 19、36、21 个首次出现的名称，按版本为 19、37、21 组。
2. **结构测试**　对每个输入和输出分别执行 Draft 2020-12 元模式检查及实例验证，启用日期等 `format` 检查。部分验证库将 `format` 仅作注解，或缺少 `date-time` 扩展。启动校验前先用不存在的日期和缺时区偏移的时间戳验证拒绝能力。正则只限制时间戳外形，日历合法性、偏移和时区的对应关系仍需独立校验。示例应通过。删除每个必填字段、加入未知属性、伪造入口身份、错用类型和不合条件的分支应失败。
3. **内部协议**　对照 [protocol.schema.json](protocol.schema.json) 单独核实上下文、使用决定、工具失败、等待及[领域事件](../capabilities/events.md#schedule)。类型正确之后仍要验证实际签发者、期限、撤权和依赖。
4. **语义测试**　基准日与当期互换、引用跨租户、不同口径混用、缺一个门店、无分母、同键不同内容等，可能结构完全合法，应被服务端规则、权限或质量检查阻止。
5. **双向兼容**　回放既有报文，新宿主消费旧响应、旧宿主消费旧投影均要成功。将月度金额路由到 v1、向封闭对象强加新属性、撤销正在使用的契约应得到明确拒绝。
6. **联调验收**　[场景走查](../../scenarios/README.md)核对每一步的具体业务引用、计算与副作用。对重复请求、未决提交、乱序回执、撤权、超时和损坏的输出做故障注入。只通过 Schema 验证不能签署运行验收。

[选取领域契约](../../services/README.md#services) · [公共机制](../README.md) · [运行和故障处理](../capabilities/orchestration.md#execution)
