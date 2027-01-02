# 跨服务对象与 MCP 调用契约

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md) · [统一契约工程设计](../../engineering/contracts.md)

> **工程规格 v0.2**　支持 12 个领域，共 76 个领域工具、77 组领域契约，另有 5 个平台工具。此处提供协议映射、校验与版本策略，供 RDE、业务服务开发和测试人员协作。目录文件是设计样本，不构成已配置的工具或授权。本页按 [v0.4 修订决议](../../architecture/revision-v0.4.md)修订，旧表述与决议冲突时以决议为准。

**一份工具契约有三个使用层次。** [目录结构](catalog.schema.json)校验描述字段，各领域 YAML 与[平台目录](platform.yaml)内的 Schema 校验单次输入输出，[内部交换结构](protocol.schema.json)约束受信上下文、使用决定、挂起结果、等待、失败、事件和控制端口的请求与响应。三者都不能替代真实的身份、业务和证据验证。

[共享对象](#contracts) · [引用类别](#ref-classes) · [引用与上下文](#objects) · [登记](#catalog) · [调用](#dispatch) · [字段规则](#values) · [结果与错误](#errors) · [平台工具与挂起结果](#platform-tools) · [控制端口目录](#ports) · [事件目录](#event-catalog) · [验收](#tests)

<a id="contracts"></a>

## 共享对象与 MCP 契约

### 传递引用与证据

工具之间优先传递类型明确的引用和必要摘要。大表、明细、文件、凭据和含个人信息的日志留在受控系统内。引用本身不授予访问权，每次解引用都重新鉴权。

| 对象 | 最少需要记录的内容 | 主要生产者 → 消费者 |
| --- | --- | --- |
| 调用 `call_id` | 租户、主体、用途、截止时间、工具与版本、结果分类、追踪标识 | 受信入口为每次调用生成，CP07 登记调用记录 → 全链路。单项直调只有它，不建运行 |
| 运行上下文 `run_id` 与任务 `task_ref` | 发起主体、代理身份、用途、授权范围、预算额度、步骤、追踪标识 | CP03 → 托管任务和挂起操作的全链路。领域输出里的 `run_id` 一律可选 |
| 口径 `metric_ref` | 指标标识、版本、生效时间、粒度、单位、时区、去重和过滤条件 | 语义 → 数据、加工、分析、质量 |
| 查询计划 `query_ref` | 口径、数据源、参数化查询、投影列、过滤条件、成本估计、有效期 | 主人是数据服务 DATA-02，签发、保存、吊销和到期都在数据侧。语义只保存 `logical_plan_ref` 及其关联，并转交数据侧返回的 `query_ref` → 数据 |
| 源快照 `snapshot_ref` | 数据来源、版本或水位、分区、读取时间、可重放范围 | 数据 → 加工、质量、审计 |
| 数据集 `dataset_ref` | 源结果或派生结果、来源引用、粒度、键、时间窗、结构、口径版本、敏感级别、保留期 | 数据服务 DATA-05 是唯一登记方，加工、分析或决策等生产方经它登记 → 获授权的消费者 |
| 变换记录 `transform_ref` | 输入输出数据集、变换版本、参数、前后粒度、行数和核对量 | 加工 → CP06 跨域索引、质量、审计 |
| 分析记录 `analysis_ref` | 输入数据集、口径、问题、方法与版本、样本、基准、结果和限制 | 分析 → 展示、决策、复盘 |
| 校验记录 `quality_ref` | 目标版本、用途、覆盖范围、依赖、检查及策略版本、预期与实际、严重程度、状态、有效期及适用受众 | 质量 → 编排器、展示、交付 |
| 事实包 `facts_ref`、策略 `rule_ref` 与判定 `evaluation_ref` | 政策版本、业务时点、场景、事实及口径版本、命中项、理由、结果、试算或正式标记 | `facts_ref` 的主人是规则服务 RUL-03，可由规则工具接受内联 `fact_bindings` 登记。规则 → 监控、决策、复盘 |
| 证据 `evidence_refs` | 数据集、计算记录、参数、规则、文档片段、可复现条件 | 分析、知识 → 报告、复核、决策 |
| 产物 `artifact_ref` | 不可变内容版本、内容摘要、访问范围、模板和证据映射 | 展示 → 质量、交付 |
| 知识与事件来源 `document_ref`、`citation_ref` | 文档版本、片段定位、出处、有效时间、可见范围与冲突 | 知识 → 分析、质量、展示 |
| 监控 `monitor_ref`、事故修订 `alert_ref`、事件 `event_id` | 定义、业务窗口、输入版本、状态迁移、去重及更正依据 | 监控 → 编排器、交付 |
| 情景 `scenario_ref`、搜索结果 `search_ref`、建议 `decision_ref`、业务选择 `choice_ref` | 目标、假设、预测与响应关系、成本、硬约束、风险、可行性及候选版本。`search_ref` 是 `decision.optimize` 的求解结果，`decision_ref` 是 `decision.compare_strategies` 给出的建议，`choice_ref` 是业务人员登记的选择，由 DEC-06 经管理接口 `RegisterChoice` 或 `platform.resolve_task` 登记，属 `definition` 类，登记类别 `decision.choice` | 决策 → 负责人、交付、复盘。执行入口只接受 `choice_ref` |
| 交付意图 `intent_ref`、审批 `approval_ref` | 主体、目的、确切内容或方案、动作、接收范围、有效期、授权状态 | `intent_ref` 的主人是交付服务 ACT-02，由受信步骤经内部接口 `RegisterIntent` 登记，编排器只是提交方。`approval_ref` 来自企业审批系统 → 执行 |
| 执行记录 `operation_id`、回执 `receipt_ref` | 业务幂等键、尝试、目标系统、已证实的效果层次、部分结果与未知项 | 交付 → 监控、复盘 |
| 记忆 `memory_ref`、效果 `outcome_ref`、候选 `case_ref` | 允许保留的摘要、用途、期限、执行依据、观察期、复核和撤回 | 记忆 → 复盘、知识 |
| 反馈 `feedback_id` | 原始运行、修正或实际效果、来源、可见范围、审核状态 | 记忆 → 人工复核、知识。进入评测须经 [CP08 的摄入端口](../capabilities/evaluation.md#intake) |
| 内联登记的结果 `claims_ref`、`problem_ref`、`study_ref` | 调用方给出的论断集、问题或研究设计内容，服务端校验后的版本与摘要 | 由首个消费它的工具登记并在输出返回，主人依次是 VIS-04、DEC-01、ANA-01 |
| 发布评测结论 `release_eval_ref` | 候选与基线清单、环境、范围、必测集合、结果、到期 | CP08 → CP01。与规则判定 `evaluation_ref`、决策评价 `assessment_ref` 不是同一对象 |

时间窗采用左闭右开区间，保存 IANA 时区。比率在接口中采用小数，展示时转换成百分数。比率差用百分点 `delta_pp`，金额差用最小货币单位的 `delta_minor`，相对变化以基准值为分母。分母为零时相应结果为空并附原因，基准值为零时只计算有定义的绝对变化。

<a id="ref-classes"></a>

**每个引用字段归入四类之一。** 契约里凡以 `_ref`、`_refs`、`_id`、`_ids` 结尾的输入字段，都要在工具的 `refs` 中声明类别和来源。没有声明或来源不存在时，契约检查失败。`idempotency_key` 不是引用。递归检查所有可达输入分支，按路径登记，例如 `problem.response.analysis_ref` 和 `steps[].proof_ref`。数组逐项验，字段同名不继承其他路径的声明。

| 类别 | 含义 | `source` 怎么写 | 谁能填写 |
| --- | --- | --- | --- |
| `result` | 某次操作产生的结果 | 产生它的公开工具名，多个来源用逗号分隔。来源输出的字段与本字段不同名时写作 `工具名#字段`。或写 `inline:<字段>`，表示本工具接受内联内容并登记 | 调用方转交上一步输出。内联与引用两种写法互斥 |
| `definition` | 经治理流程发布的定义或配置版本 | 登记类别，写作 `主人服务.类别`，例如 `requirement_ref` 的来源是 `quality.requirement` | 调用方用 [`platform.list_refs`](#platform-tools) 按类别发现获准版本后填写 |
| `authorization` | 授权、批准、许可或交付意图 | 签发方标识，只能取下表登记的值 | 只由受信步骤在托管运行中取得。模型和宿主不能填写。工具 `mode` 必为 `managed` |
| `context` | 上下文标识或仅在当前对象内有效的键 | 指明核对范围与依据 | 服务端从受信上下文取得或核对，不符时拒绝。`claims[].claim_id` 仅在同一论断集内唯一，不能拿它查外部对象 |

**`result` 类来源的写法。**

| 情形 | 写法 | 例子 |
| --- | --- | --- |
| 来源工具的输出里有同名字段，或只差单复数 | 只写工具名 | `dataset_ref` 的来源写 `data.query`。`quality_refs` 可取自输出 `quality_ref` |
| 本字段名表示角色，来源工具输出的是另一个字段 | `工具名#字段`，字段须确在该工具的输出结构里，含嵌套字段 | `comparison_ref` 写 `analytics.trend#analysis_ref`。`subject_set_ref` 写 `data.query#dataset_ref`。`comparator_scenario_ref` 写 `decision.simulate#scenario_refs` |
| 重放或续作，引用本工具此前一次调用的输出 | 同样写 `工具名#字段` | `original_evaluation_ref` 写 `rule.evaluate#evaluation_ref` |
| 工具挂起，尚无领域结果 | `protocol:PendingResult#task_ref`，只允许 [`PendingResult`](protocol.schema.json) 中的这个字段 | `platform.get_task`、`platform.cancel_task` 可用。另一个合法来源是 P1 的 `platform.submit_task` |
| 受信步骤已有结果 | `internal:模块.步骤#字段`，只承认下表列出的来源 | 只沿受审流程或受信事件移交。模型不能指定生产步骤或假造内部记录 |

**受信结果来源的范围。** 这两个步骤已经出现在[场景文件](../../scenarios/README.md#modes)里。登记它们不新增 MCP 工具，也不开放内部接口。

| 步骤 | 允许字段与用途 | 运行时必须核对 |
| --- | --- | --- |
| `RUL-03.BindFacts` | `facts_ref` 交 `rule.evaluate`，如支付 P14、投放 C13 | 当前输入契约、主体与时点。正式重验必须读取本次事实，禁止挪用计划试算包 |
| `MON-04.AdvanceIncident` | `alert_ref` 供论断和成品复核，`event_id` 供工单，如缺货 S17 | 事故版本、已发生事件、订阅匹配与本次授权。事件不能充当意图或批准 |

**首次调用必须可启动。** 普通结果不能只引用本工具。仅在重放分支必填的字段可显式指向本工具前次输出，例如 `rule.evaluate#evaluation_ref`。检查器要证明非重放分支无需该字段且可独立完成。禁止用本次输出满足本次前置。检查工具来源时核对具体输出字段。已登记结果跨任务使用时须提供原生产记录并重新验权，不能靠重新包装改变签发方。`result` 的来源列表只是候选范围，实际调用还须核对所选主版本、分支、业务角色和对象种类。例如规则的 `source_type=DATASET` 不能绑定到分析记录，`evidence_refs` 数组内各项也须能定位到签发它的具体字段。

`authorization` 类的 `source` 只写简短的签发方标识，不写说明性长句。允许的标识如下，新增标识要先在本表登记。

| 签发方标识 | 签发方 | 用于哪些引用 |
| --- | --- | --- |
| `enterprise approval` | 企业审批系统，经 CP02 的 `CheckApproval` 核验与占用 | `approval_ref` |
| `ACT-02 RegisterIntent` | 交付服务 ACT-02 的内部接口，受信步骤提交 | `intent_ref`，以及意图清单中冻结的 `evidence_link_ref`、`change_ref`、`parameter_set_ref`、预期旧版本引用 |
| `MEM-06 RecordCaseVerification` | 记忆服务 MEM-06 的管理接口，由独立复核人登记 | `verification_ref` |
| `platform governance permit` | 平台治理流程签发的许可，由消费方服务核验 | `derivation_permit_ref`，即来源权利人的派生许可，MEM-01 核验 |

**引用如何衔接**　源查询和派生结果都通过 `dataset_ref` 交付，加工派生版本另关联 `transform_ref`。分析和决策若需交付可独立复用的表，也通过 DATA-05 登记数据集，保留分析记录或方案引用。分析记录引用实际使用的数据集，可通过 `evidence_refs` 返回给调用方。下方趋势示例中的 `ds_paid_by_channel_42` 唯一指向一版输入数据集，`calc_42` 是产生的分析记录。分析记录的证据指向输入，成稿时再引用分析记录，避免自引用。产物只改配色时复用分析记录。变换版本改变时，重新校验派生结果，并重算受影响的分析和报告。

### 工具注册和调用

工具名采用 `域.动词或动宾短语`，例如 [`analytics.trend`](../../services/analytics/contracts/README.md#trend)。名称恰好含一个点号，点号两侧只用小写字母、数字和单个下划线，不以下划线开头或结尾，**不得出现连续两个下划线 `__`**。函数调用宿主把点号改写成 `__`，反向映射靠它切分，见 [MCP 改写规则](../../engineering/mcp.md#naming)。[目录 Schema](catalog.schema.json) 的 `name` 模式已按此收紧，含 `__` 的名称不能通过目录校验。每个工具登记维护人、描述、输入与输出 JSON Schema、契约版本、执行模式、权限、数据分级、操作类型、超时、成本限制和重试策略。MCP Server 通过协议提供名称、描述及 Schema 等标准信息，其余治理属性保存在平台注册中心。

<a id="neutral-naming"></a>

**行业中立**　工具名、输入输出的字段名、枚举与常量取值、错误码、事件类型与载荷字段、登记类别名都不得出现行业词，例如 `campaign`、`coupon`、`refund`、`sku`、`store`。需要表达业务范围时用通用名，如 `program`、`intervention`、`event`、`dimension_members`、`target`，具体含义由企业在语义、规则和模板的定义里给出。依据是[产品与交付分层 D3](../../architecture/revision-v0.4.md#delivery)，词表与检查办法见[行业词检查](../../engineering/contracts.md#neutrality)。**示例值、说明文字、示例领域包和企业领域包不受此限**，本页和各服务契约页示例里的支付、渠道、门店等内容都属于示例领域包。

下面展示 [`analytics.trend`](../../services/analytics/contracts/README.md#trend) 的 v1 日比率契约的外形，权威字段以[分析服务目录](../../services/analytics/contracts/README.md#trend)为准。P0 比较同一支付转化率的两个完整自然日。示例特意限定为比率和单一时区，累计值、金额等类型需要对应的单位和输出约束。数值与[支付转化率案例](../../scenarios/analysis.md#example)一致。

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
    "required": ["analysis_ref", "baseline", "current", "delta_pp", "relative_change", "limitations", "evidence_refs"],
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

v2 支持自然月、金额和人数等类型，适用单位和变化字段见[分析服务](../../services/analytics/contracts/README.md#mcp)。旧宿主只识别 v1 时，新增任务须先验证支持的契约版本，不能将金额套用百分点字段。服务还要检查日期顺序、快照覆盖、指标版本和数据集粒度。输出里的 `run_id` 可选，只在托管任务中由 CP03 生成并返回。单项直调没有运行，服务端生成的 `call_id` 随追踪信息返回，不进入领域输出。调用方不能通过模型参数指定用户身份或冒充审批人。消费端验证 `structuredContent` 后再计算或渲染，避免从自然语言反解数字。接入只支持文本结果的宿主时，适配层提供相同结构的序列化文本并校验。

协议级错误使用 JSON-RPC 错误响应。工具执行失败通过 `isError: true` 和脱敏错误信息返回，包含[错误码](#errors)、能否重试及追踪标识。质量检查发现缺数时，检查工具本身可以正常成功，业务状态为 `BLOCK`。编排器必须同时检查调用结果和业务状态。

<a id="objects"></a>

## 引用有效范围与运行上下文

### 对象标识与不可变版本

[共享对象定义](#contracts)登记共享引用。这里规定如何使用它们。

| 识别对象 | 必须稳定的范围 | 可以变化的部分 |
| --- | --- | --- |
| 调用、任务与步骤 | `call_id` 标识一次调用。`task_ref` 是任务或挂起操作对外的句柄。`run_id` 标识一次编排，`step_id` 在运行内唯一，`attempt_id` 区分尝试 | 等待、重试及迁移记录追加保存。用户重新发起可产生新运行。直调没有后三者 |
| 定义与计划 | 指标、规则、模型、模板、参数和合同版本在一次计算内固定 | 定义换版后创建新的计算分支，保留旧分支 |
| 数据与产物 | `snapshot_ref`、`dataset_ref`、`analysis_ref`、`artifact_ref` 指向确定内容，支持不透明 ID 或带版本 ID | 可更新访问政策、存储副本和保留状态。内容或范围改变需新版本 |
| 证据与质量 | `evidence_refs` 指向上游依据。校验记录绑定受检对象、版本、用途、检查项和时效 | 新检查生成新记录，过期、撤回或失效需解释 |
| 政策与方案 | `facts_ref` 固定事实，`evaluation_ref` 固定一次判定，`search_ref` 固定一次求解，`decision_ref` 固定一份建议，`choice_ref` 固定一次业务选择 | 政策变化、新预算、输入修订均触发受影响步骤的复核 |
| 外部动作 | `intent_ref` 固定业务意图，由 ACT-02 登记保存。`approval_ref` 绑定批准范围，`operation_id` 识别操作，`receipt_ref` 保留外部证据 | 多次尝试归属同一操作。新增业务请求、更正或补偿分别成链 |

**同一批次名称不足以证明同一快照。** 多个计划可共享 `snapshot_group_ref` 描述同一输入约束。执行后按实际读到的版本、分区及水位核实能否合并。多源之间没有共同事务快照时，记录逐源快照及可容许的截止差异。无法满足业务一致性时停止联合结论。

**五种时间分别保存**　业务事件时间决定计入哪个窗口，信息可见时间决定当时能知道什么，规则或定义生效期决定使用哪个口径，实际运行时间决定读取与留证，审批和保留期限决定能否继续使用。回放原报告与使用新事实重算需分别标识。自然日、周、月用 IANA 时区和左闭右开区间，明确节假日和可比期规则。

### 运行上下文示例

以下是受信运行端为一次托管任务保存的运行摘要，具体服务只取得本步骤需要的字段。单项直调没有这份摘要，只有 CP07 的调用记录。示例对应[转化率复盘](../../scenarios/analysis.md#example)，并不扩充 [`analytics.trend`](../../services/analytics/contracts/README.md#trend) 的 `arguments`。

```yaml
tenant_id: pilot_retail
run_id: run_42
step_id: trend
attempt_id: trend_try_01
call_id: call_42_trend_01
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

这里的 `input_checks` 只列前置要求，来源是 Skill 的 `manifest.yaml`。它们说明应当请求哪些检查，不承担强制责任。强制只在消费入口由服务端调用 `CheckUse` 完成。计算结果供报告或预警使用前还要核验 `qr_paid_calc_42` 所覆盖的用途和时效，超出范围时另行复核。`contract` 是平台注册信息。对外发现的工具名仍为 [`analytics.trend`](../../services/analytics/contracts/README.md#trend)。`delivery_allowed` 表示该运行的上限。即使后来有用户口头要求，发送也要走有资格的交付模板和新的权限检查。

### 接口校验与降级

- 工具注册时声明输入输出 Schema、支持的语义类型、单位、空值和成本范围。调用端校验参数，服务端再次验证，消费端校验结构化输出。出错信息只返回允许披露的原因、可否重试及追踪号。
- 依次检查传输、JSON-RPC、工具 `isError`、业务结果和交付资格。空结果、结果未知、质量阻断和业务无解均不能解释成数值零。文本宿主可接收经验证的等价序列化结果，不能从叙述中猜测审批或数值。
- 计划将“支付金额”和“日支付转化率”绑定到不同契约约束。只支持日比率的宿主不能把人民币填入 `delta_pp`。缺少月度金额契约时仍可交付获准的原始月汇总，标注未完成比较的原因。
- 具名工作流可用已注册的确定性模板组织经过核验的事实。例如复盘同月投放额度和实际消耗，计算使用率并由分析服务登记描述性结果。模板受版本、授权和质量约束。Agent 只能引用有权使用的记录，不能自行写入分析结论或跳过校验。
- 共享对象可以按需通过受控资源接口读取。无权访问、不存在和不属于本部署租户的引用一律返回 `ACCESS_DENIED`。只有鉴权通过后，才向调用者区分 `REFERENCE_EXPIRED` 和 `REFERENCE_UNAVAILABLE`。引用可解析只表明对象存在，不能作为业务质量证明。

[服务目录](../../services/README.md) · [契约目录结构](catalog.schema.json) · [内部交换结构](protocol.schema.json) · [调用过程](#dispatch) · [字段约束](#values) · [结果与错误](#errors) · [验收](#tests)

<a id="catalog"></a>

## 一个能力如何登记

以“分析日指标变化”为例。Skill 决定是否要比较、缺哪个输入、什么时候停止。服务内部的比较方法接收合格样本，按正式定义计算。[`analytics.trend`](../../services/analytics/contracts/README.md#trend) 是受权限和 Schema 约束的调用入口。模板给出允许的版本与方法，平台注入实际主体和资源上限。**业务指标名不会变成工具名**。同一契约可处理支付转化率和缺货率，风险方向由各自的政策判断。

### 给不同角色的材料

| 材料 | 谁用 | 包含与不包含的内容 |
| --- | --- | --- |
| [工具总目录](../../roadmap/traceability.md) | 产品和业务负责人 | 场景、归属、操作类型和首次建设阶段 |
| [专家与任务设计](../../skills/README.md#skills) | RDE 的方法负责人、FDE 与企业分析师 | 24 个通用 Skill 的选择、产物、分支和停止条件。允许直接调用单项工具 |
| [交付与领域包](../../delivery/README.md) | FDE 与企业协作方 | 领域包结构、工具链、扩展点与产品变更的界线、交付验收 |
| [分服务设计和 YAML](../../services/README.md#services) | 服务研发、接入方、测试 | 模块、操作、字段、版本、输入输出示例、领域错误码及事件。每个服务一份独立目录 |
| [平台目录](platform.yaml) | 接入方、平台研发、测试 | 五个[平台工具](#platform-tools)、平台任务相关领域码和平台自身发布的事件 |
| [平台公共机制](../README.md)与[运行控制](../capabilities/orchestration.md#control) | 平台和运维 | 所有者、发布清单、授权、检查、资源、重试、审计和清理。只可由受信端配置 |
| [跨服务走查](../../scenarios/README.md) | 联调和验收 | 用具体业务版本及结果逐步核实从意图到回执的交接 |

### 文件语义

设计阶段的契约真源是 `docs/services/<service>/contracts/<service>.yaml` 与本目录的 `platform.yaml`。建仓时一次性迁到 `contracts/`，迁移后文档目录只保留说明。每份目录由 `service`、`error_catalog`、`events[]` 与 `tools[]` 构成。加载时将 YAML 的局部别名展开为可独立读取的 JSON 对象。只接受 JSON 可表示的值，拒绝重复键、非有限数、自定义类型和越界引用。对不受信的导入先限制文档大小、嵌套和别名展开次数。

| 字段 | 解释 | 目录校验之外仍需检查 |
| --- | --- | --- |
| `name`、`version` | 服务限定名和契约主版本，二者联合唯一 | 前缀和文件归属一致。主版本不是 MCP 协议版本或业务定义版本 |
| `revision` | 同一主版本内的兼容修订号，可选，缺省为 1 | 只有新增可选输出字段这类兼容变更才递增。规则见 [CP01 的版本与弃用](../capabilities/registry.md#compat) |
| `phase`、`operation` | 首发阶段及读、算、写、执行 | 发现权限和副作用清单独立控制。生成数据的计算也要预算和保存依据 |
| `mode` | `autonomous` 表示获准宿主可以直接调用。`managed` 表示只能由托管任务中的受信步骤调用，不向宿主的工具发现暴露 | `read`、`compute` 和只写调用者本人范围的 `write` 为 `autonomous`。影响共享对象的 `write` 和全部 `execute` 为 `managed`，`action.get_task_status` 例外 |
| `execution` | `sync` 必须在期限内返回结果或错误。`async_capable` 可以改为返回[挂起结果](#platform-tools) | 声明 `sync` 的工具不得自造任务号。`async_capable` 的终态结果仍按本工具的 `outputSchema` 校验 |
| `refs` | 每个引用类输入字段的[类别与来源](#ref-classes)，可为空对象 | 按[来源规则](#ref-classes)逐路径核对生产者及输出字段。首次调用不能依赖自己的输出。`authorization` 类只出现在 `managed` 工具 |
| `module`、`description` | 负责入口语义的主模块编号与简短说明 | 主模块在本领域有定义。内部可依赖多个模块，无需各拆一个工具 |
| `inputSchema`、`outputSchema` | JSON Schema Draft 2020-12 的参数对象和正常结构化结果 | 单独验证 Schema 自身、格式、分支与实例。对象顶层拒绝未登记属性 |
| `example.arguments`、`example.result` | 一组输入与对应结构化输出 | 核对业务约束及数值，不能把示例中的身份或引用当成真实授权 |
| `errors` | 该工具可能返回的领域码，可为空数组 | 只列领域码。[十三个通用码](#errors)对所有工具隐含适用，不重复列出。每个码都能在本服务或共享主人的 `error_catalog` 找到。业务返回的阻断、无解、结果未知等另有状态 |
| 顶层 `error_catalog` | 本服务拥有的领域码及含义、是否可重试 | 一个码只有一个含义和一个主人。不含通用码和已合并的旧码 |
| 顶层 `events` | 本服务发布的事件类型、版本、排序键、载荷结构和已知订阅方，可为空数组 | 见[事件目录](#event-catalog)。类型名为 `服务.对象.动作` 三段 |

[目录 Schema](catalog.schema.json)校验每条描述的外形，不会递归执行字段中保存的另一份 Schema，也不能靠 `uniqueItems` 实现按名称和版本去重。登记器须分别执行[验收清单](#tests)的检查。文件中小写的 `read / compute / write / execute` 对应总表的读、算、写、执行。[`analytics.trend`](../../services/analytics/contracts/README.md#trend) 有两份契约，其余工具各一份。两个版本只占一个逻辑名称。所以领域目录是 76 个领域工具、77 组领域契约。平台目录另有 5 个工具，不计入这两个数。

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

可信接入层单独注入的 `CallContext`。必填只有 `schema_version`、`call_id`、`tenant_id`、主体 `principal_ref`、用途 `purpose` 和截止时间 `deadline_at`。`run_id`、`step_id`、`attempt_id`、`delegation_ref`、`budget_ref` 可选，运行前的授权调用和单项直调可以不带。`budget_ref` 统一指预算额度，`reservation_ref` 指 CP05 的一条预留记录，二者不能混用。跨服务只向下一跳传递必要且可验证的受限委托。

下例是托管任务中的一步。宿主为 `host_inventory_console@1`，平台按已核验的运行信息取得 `inventory-review@1` 模板。这里使用身份、额度和预留记录的引用，没有可重用凭证。

```json
{
  "schema_version": 1,
  "call_id": "call_stock_08_trend_01",
  "tenant_id": "pilot_retail",
  "principal_ref": "principal_stock_ops",
  "purpose": "operations_review",
  "deadline_at": "2026-06-09T09:00:00+08:00",
  "delegation_ref": "delegation_stock_08",
  "host_ref": "host_inventory_console@1",
  "policy_rev": "tenant_policy@4",
  "run_id": "run_stock_08",
  "step_id": "trend",
  "attempt_id": "stock_trend_try_01",
  "budget_ref": "budget_stock_review@1",
  "reservation_ref": "rsv_stock_08_trend",
  "trace_id": "trace_stock_08"
}
```

同一工具被宿主单项直调时，上下文只有下面这些字段。CP07 按 `call_id` 登记一条调用记录，CP03 不建运行。

```json
{
  "schema_version": 1,
  "call_id": "call_6f2a_trend",
  "tenant_id": "pilot_retail",
  "principal_ref": "principal_stock_ops",
  "purpose": "operations_review",
  "deadline_at": "2026-06-09T08:56:00+08:00",
  "host_ref": "host_inventory_console@1",
  "trace_id": "trace_6f2a"
}
```

以下结果对应上面的托管示例，匹配 v1 的 `outputSchema`。若按第二份上下文直调，输出不带 `run_id`。已产生可核验的计算对象，尚未获得外发许可。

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

如需正式用于预警，消费入口的服务端调用 CP02 的 `CheckUse`，CP02 经质量服务的只读接口 `GetAttestation` 读取已签发的结论并产生本次使用决定。`UseDecision` 只表示该项消费所需的检查已经满足。授权、适用规则和其他前置条件仍由各自端口处理。对象自带决定标识 `decision_id`、签发者 `issuer`、主体 `principal_ref`、受众 `audience_ref` 和策略代次 `policy_rev`，消费方逐项核对后才采信。`valid_until` 仅表示质量匹配的最晚有效时刻，不能把计算步骤的委托延长到 09:15。09:00 的监控判定与后续建单分别使用新调用上下文并重查所有前提，不能传递此对象取得授权。

```json
{
  "schema_version": 1,
  "decision_id": "use_stock_calc_08_01",
  "issuer": "cp02.use_permit",
  "principal_ref": "principal_stock_ops",
  "audience_ref": "aud_stock_ops_internal@1",
  "policy_rev": "tenant_policy@4",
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

三套相近的词各管一件事，不能互换。

| 字段与取值 | 出处 | 回答的问题 |
| --- | --- | --- |
| `effect`：`PERMIT`、`DENY` | `Authorize` 返回的 `AuthorizeDecision` | 当前主体可否对目标执行此操作 |
| `decision`：`ALLOW`、`WAIT`、`DENY` | `CheckUse` 返回的 `UseDecision` | 这一版内容所需的检查是否已满足本次用途 |
| `outcome`，例如 `ALLOW`、`SATISFIED` | 规则服务的判定结果 | 业务政策对这组事实的结论 |
| `PASS`、`WARN`、`BLOCK` | 质量服务签发的检查记录 | 受检对象是否达到检查要求 |

**消费端反例**　若一次使用实际需要两个检查集，把第二个名称加入 `required_checks`，仍只传 `qr_stock_calc_08` 并声称 `missing=[]`，对象可能符合结构。消费方须回查权威记录究竟覆盖哪些要求。若只覆盖首项，拒绝这份使用决定，由 [CP02](../capabilities/authorization.md#boundary) 重算。可补证则等待，到期不得放行。一个记录可以覆盖多个要求，多个记录也可能只覆盖同一要求。

<a id="values"></a>

## 十二个服务共用的字段规则

| 类型 | 传输与持久化 | 只有服务端才能核实的内容 |
| --- | --- | --- |
| 对象标识 | `*_ref` 指向受管对象，精确版本可用 `@n` 或本身已唯一的标识。`*_id` 可表示一次运行、事件或操作 | 按字段语义解析对象类型和所属领域，核验版本、租户、范围及当前可见性。不得靠切割标识推断版本或访问路径 |
| 身份与业务对象 | 当前调用身份取自受信上下文。输入中指定的历史运行、受众、客户、案例作者或复核记录属于被查询对象 | 原运行和当前运行分别记录。模型不能通过填写原运行 ID 冒充其主体，复核人必须来自可验证记录 |
| 时间 | 完整日期用 `YYYY-MM-DD`。时刻用带偏移的 RFC 3339 字符串，另存 IANA 时区。窗口用左闭右开区间 | 核实开始早于结束、时区偏移正确、日历和可比周期一致。区分事件时间、已知时间和执行时间 |
| 金额和数量 | 金额一律用最小货币单位的整数，字段以 `_minor` 结尾，并带 ISO 4217 的 `currency`。计数保留整数。通用契约不出现示例业务的列名，控制量用名称、单位和值三元组 `{name, unit, value}` 表达 | 不同币种不得直接加总。检查溢出与安全整数范围，约定一次舍入的位置。展示时才换算成元或万元 |
| 比率和变化 | 0.08 表示 8%。比率差用 `delta_pp`，为两期比率差乘 100。金额差用 `delta_minor`。`relative_change` 为基于基期的相对差 | 核对分子分母范围、粒度和可加性。基准 0 时相对差为 `null`，说明原因。百分比和百分点不能互换 |
| 空值和缺项 | 仅显式支持空的字段接受 `null`。缺省、未观察、零、空集合、无权和失败各有不同含义 | 缺失数据不能补为有效 0。完整覆盖且未命中才能声称该范围内无命中。被隐藏数据不能透过计数泄漏 |
| 分页与截断 | 统一用输入 `limit` 与 `cursor`，输出 `next_cursor`。没有下一页时不返回 `next_cursor`。排序含稳定次键。游标不暴露内部主键或访问策略 | 绑定租户、主体、用途、查询摘要、排序、版本、最后位置、时效与策略代次，重查授权。游标失效或不属于本次查询返回 `CURSOR_INVALID`。截断不能当完整样本 |
| 幂等键 | 所有 `write` 和 `execute` 工具必填 `idempotency_key`。记录规范化载荷摘要。落库的 `compute` 工具不带键，按规范化输入摘要去重，不声明 `IDEMPOTENCY_CONFLICT` | 同键同内容查原状态，同键异内容返回 `IDEMPOTENCY_CONFLICT`。新的 JSON-RPC ID、重试轮次、Agent 或时钟不能成为重复执行的理由 |
| 枚举 | 状态、结论、类别等枚举值统一大写加下划线，例如 `READY`、`WAITING_DATA`。`operation`、`mode`、`execution` 等目录描述字段和登记类别用小写 | 未登记的取值按输入严格规则拒绝。消费方遇到未知的输出枚举值时按不可用处理，不猜测含义 |
| 租户 | 每家企业单租户部署。`tenant_id` 仍是所有键的必备分区字段，不出现在工具入参 | 取值来自部署配置，并与通道封套核对，不一致即拒绝。见[租户约定](../README.md#tenant) |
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
| 挂起 | 结构化内容是否为[挂起结果](#platform-tools) | 只有声明 `async_capable` 的工具可以返回。用 `platform.get_task` 取终态，不把挂起当成空结果或失败 |
| 业务状态 | 完整性、适用范围、质量、判定、可行性、确认等级 | `BLOCK`、`NEEDS_CLARIFICATION`、无解、无可用样本或 `UNKNOWN` 都由一次成功的工具调用返回，不是错误。按状态进入相应分支 |
| 使用与交付 | 当前用途、权限、证据、受众、意图与审批 | 获准阅读不代表可导出或发送。目标系统受理不能证明业务结果已生效 |

内部 `ToolFailure` 的示例。对外 `isError: true` 时由适配器把这四项按允许范围序列化到文本内容。必要时公开更笼统的失败码，详细原因保留在受限日志中。

```json
{
  "schema_version": 1,
  "code": "WINDOW_MISMATCH",
  "retryable": false,
  "message": "所选快照没有覆盖两个完整业务日。",
  "trace_id": "trace_stock_08"
}
```

<a id="error-codes"></a>

### 错误码登记

错误码分两层。**通用码**共十三个，对所有工具隐含适用，工具的 `errors` 不重复列出。**领域码**写在所属服务目录的 `error_catalog`，工具的 `errors` 只列领域码。一个码只有一个含义和一个主人。

| 通用码 | 含义 | 重试规则 |
| --- | --- | --- |
| `ACCESS_DENIED` | 无权、已撤销、不存在或不可公开区分 | 不重试探测。可信内部可记录更细的失效原因 |
| `INVALID_ARGUMENT` | 入参不符合契约或业务约束 | 修正入参后作为新请求提交 |
| `CONTRACT_MISMATCH` | 引用对象的版本、类别或来源与本操作要求不符 | 换用符合要求的引用或工具版本，原样重试没有意义 |
| `REFERENCE_EXPIRED` | 调用者有权访问的引用已到期或失效 | 重新取得引用。鉴权未通过时只返回 `ACCESS_DENIED` |
| `REFERENCE_UNAVAILABLE` | 调用者有权访问的引用对象暂不可读 | 可按退避重试，仍受期限约束 |
| `QUALITY_BLOCKED` | 消费入口的使用许可未通过 | 补齐检查或等待结论后重试，不能绕过消费入口 |
| `VERSION_CONFLICT` | 条件写的预期版本不符 | 获取当前版本并重新评估，不能覆盖新内容 |
| `IDEMPOTENCY_CONFLICT` | 同一幂等键携带不同内容 | 冻结分歧，核实原业务意图 |
| `BUDGET_EXCEEDED` | 超出预算、配额或资源上限 | 核对已执行部分和消耗，经批准收敛范围或新建任务 |
| `DEADLINE_EXCEEDED` | 超过调用期限 | 先查原调用是否已有结果，写入和执行不得盲目重发 |
| `TEMPORARILY_UNAVAILABLE` | 依赖暂不可用或上游超时，可稍后重试 | 遵守退避、次数、授权和期限。执行类先核对原操作，`retryable` 只是必要条件之一 |
| `OUTPUT_INVALID` | 结果未通过输出校验 | 阻止进入下游，关联审计与已有操作，修复适配后复核 |
| `CURSOR_INVALID` | 游标失效或不属于本次查询 | 从第一页重新查询 |

**旧码的去向**　下列旧码不再使用，目录检查遇到即失败。

| 旧码 | 现在怎样表达 |
| --- | --- |
| `UPSTREAM_TIMEOUT` | 并入 `TEMPORARILY_UNAVAILABLE` |
| `RESOURCE_LIMIT_EXCEEDED` | 并入 `BUDGET_EXCEEDED` |
| `CURSOR_EXPIRED` | 并入 `CURSOR_INVALID` |
| `INPUT_EXPIRED`、`DATASET_EXPIRED` | 并入 `REFERENCE_EXPIRED` |
| `FACT_CONTRACT_MISMATCH` | 并入 `CONTRACT_MISMATCH` |
| `RENDER_LIMIT` | 并入 `BUDGET_EXCEEDED`。展示服务超过行数、页数或字节限制时使用 |
| `RENDER_UNAVAILABLE` | 并入 `TEMPORARILY_UNAVAILABLE` |
| `EXECUTION_UNKNOWN`、`DELIVERY_UNKNOWN` | 不是错误。成功响应中的操作状态 `UNKNOWN` |
| `METRIC_AMBIGUOUS` | 不是错误。成功响应中的状态 `NEEDS_CLARIFICATION` |
| `DATA_NOT_READY` | 不是错误。质量结论 `BLOCK` 及其原因。在消费入口被拦下时为 `QUALITY_BLOCKED` |

**共享领域码**　两个服务需要同一含义时使用下列共享码。主人在自己的 `error_catalog` 登记，使用方只在工具的 `errors` 引用，不重复登记。

| 共享领域码 | 主人 | 使用方 |
| --- | --- | --- |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH` | data | semantic、processing |
| `WINDOW_MISMATCH`、`MODEL_NOT_APPROVED`、`OUT_OF_SUPPORT` | analytics | knowledge、decision |
| `APPROVAL_INVALID` | action | monitoring、knowledge |
| `RETENTION_DENIED` | memory | processing |

平台目录拥有的领域码是 `REF_KIND_UNKNOWN`、`TASK_CONTROL_DENIED`、`TASK_DUPLICATE_INTENT`、`WAIT_NOT_RESOLVABLE` 和 `WAIT_CLOSED`，含义见[平台目录](platform.yaml)。

**防探测顺序**　服务端先鉴权，再解析引用状态。鉴权未通过时，无论对象不存在、已过期、已撤销还是属于别的范围，一律返回 `ACCESS_DENIED`，消息和耗时不随真实原因变化。只有鉴权通过后才返回 `REFERENCE_EXPIRED`、`REFERENCE_UNAVAILABLE`、`CONTRACT_MISMATCH` 或领域码。领域码的消息同样不能携带调用者无权知道的对象信息。

**`UNKNOWN` 不是错误**　对外提交后未能确认目标是否受理时，工具调用本身成功，结构化结果中的操作状态为 `UNKNOWN`，并给出原 `operation_id`。调用方按状态进入对账分支，不得把它当成失败重发。只有连本地登记都没有完成时才返回错误。

### 长任务和等待

长操作统一用[挂起结果](#platform-tools)。工具声明 `execution: async_capable` 时，可以不返回领域结果，改为返回公共的 `PendingResult`。声明为 `sync` 的工具必须在期限内返回结果或错误，不能在超时时返回一个自造的 `job_id` 冒充完整结果。对外动作的操作进度继续用 [`action.get_task_status`](../../services/action/contracts/README.md#get_task_status) 查原操作，它回答目标系统执行到哪一步。`platform.get_task` 回答平台任务或挂起操作走到哪一步。跨会话的运行号、请求键、查询和控制权移交见[具名任务入口](../../engineering/workflow.md#submit)。

下面的 `RunWait` 保存在受信运行控制面，用于恢复原运行。客户端经 `platform.get_task` 看到的是它的获准投影，也就是 `waits[]` 中的等待标识、等待原因和解除方式。两者都不能作为领域工具的 `structuredContent` 继续运算。

```json
{
  "schema_version": 1,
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

<a id="platform-tools"></a>

## 平台工具与挂起结果

[平台目录](platform.yaml)登记五个平台工具。它们符合同一份[目录结构](catalog.schema.json)，`service` 为 `platform`，不计入 76 个领域工具。

| 工具 | 操作 | 阶段 | 模块 | 作用 |
| --- | --- | --- | --- | --- |
| `platform.list_refs` | read | P0 | CP01 | 按登记类别列出调用者获准选择的定义版本 |
| `platform.get_task` | read | P0 | CP03 | 查询任务或挂起操作的状态、等待原因和结果引用 |
| `platform.cancel_task` | write | P0 | CP03 | 请求取消。已发生的外部动作不随之撤销 |
| `platform.submit_task` | write | P1 | CP03 | 提交已登记的具名流程，返回 `task_ref` |
| `platform.resolve_task` | write | P1 | CP03 | 为等待中的任务补充澄清、选择或人工处置结论。不能用来提供批准 |

五个工具都是 `autonomous` 和 `sync`，三个 `write` 工具必填 `idempotency_key`。它们同样逐次鉴权。任务不存在、不属于调用者或调用者无权查看时，一律返回 `ACCESS_DENIED`。

`platform.submit_task.inputs` 是按具名流程选择的业务参数。CP03 必须先核对调用方获准的流程与精确版本，再按该版本的封闭输入结构及引用绑定逐项检查，不能只通过平台外层的对象检查就受理。未声明字段、身份覆盖、内嵌审批凭据或错误来源均拒绝。`platform.resolve_task` 的选择限同一任务、等待项和修订列出的可选集合，人工处置依据另核原始凭证。两条入口都不能直接改变目标系统的事实。

**发现定义版本**　`platform.list_refs` 必填 `kind`，也就是 CP01 的登记类别。`definition` 类引用的 `source` 写的就是它，两处必须逐字相同。类别写作 `主人服务.类别`，例如 `semantic.metric`、`quality.requirement`、`analytics.method`、`visualization.template`、`decision.solver`、`data.query_template`、`platform.workflow`，清单见 [CP01 的登记类别](../capabilities/registry.md#kinds)。可选过滤有目标工具 `for_tool`、关键词 `query` 和业务时点 `effective_at`。分页用 `limit` 与 `cursor`。返回项只含调用者在当前用途下获准选择的版本，缺省只列 `ACTIVE`。列表可见不等于调用一定放行，调用时仍按当次上下文鉴权。

**挂起结果**　`async_capable` 的工具在挂起路径已启用、同步等待窗口将结束且原总期限和预算仍允许执行时，可返回下面的 `PendingResult`，结构见[内部交换结构](protocol.schema.json)。适配器对这类工具按“本工具 `outputSchema` 或 `PendingResult`”二选一校验，各目录不在 `outputSchema` 里重复声明它。

```json
{
  "schema_version": 1,
  "status": "PENDING",
  "task_ref": "task_query_stock_08",
  "poll_after": "2026-06-09T08:50:15+08:00",
  "tool": "data.query@1"
}
```

1. `task_ref` 由 CP03 签发，绑定租户、主体、授权范围、用途、工具修订、有效输入版本和规范化入参摘要。同一次请求在有效重试范围内重放时返回同一 `task_ref`，不重复提交后端。相同文字的独立查询须重定数据时点并验权。已过期、跨主体或换快照的请求不能仅凭参数摘要命中旧任务。
2. 调用方在 `poll_after` 之后调用 `platform.get_task`。早于该时刻的查询仍可回答，但可能被限流。
3. `kind=OPERATION` 且终态为 `SUCCEEDED` 时，`result.content` 是原工具的领域结果，服务端已按 `result.tool` 指明的工具与主版本的 `outputSchema` 校验。外层 `tool`、内层 `result.tool` 与原任务签发记录必须一致，调用方按原绑定再验。`WORKFLOW` 按流程约定返回获准结果引用。`result_refs` 列出其中可直接传给下一步的结果引用。
4. 终态为 `FAILED` 或 `BLOCKED` 时，`failure` 携带与同步调用相同的错误码。`PARTIAL` 另给 `incomplete_items`。
5. 结果在留存期内可重复读取。到期后返回 `REFERENCE_EXPIRED`，已登记的结果引用按各自主人的规则继续有效或失效。

**任务状态**　`platform.get_task` 的 `status` 沿用 [CP03 状态机](../capabilities/orchestration.md#control)，取值为 `PENDING`、`RUNNING`、`WAITING_INPUT`、`WAITING_DATA`、`WAITING_APPROVAL`、`WAITING_RECONCILIATION`、`BLOCKED`、`SUCCEEDED`、`PARTIAL`、`FAILED`、`CANCELLED`。处于等待时，`waits[]` 逐项给出 `wait_id`、等待原因 `reason_code`、期限，以及由谁解除 `resolvable_by`。

| `resolvable_by` | 含义 |
| --- | --- |
| `RESOLVE_TASK` | 有权的调用者经 `platform.resolve_task` 补充澄清、选择或处置结论 |
| `APPROVAL_SYSTEM` | 只由企业审批系统的结论唤醒。`platform.resolve_task` 对它返回 `WAIT_NOT_RESOLVABLE` |
| `PLATFORM_EVENT` | 由已登记的事件或计时器唤醒，例如源数据就绪 |
| `ADMIN_API` | 由责任人经受限管理接口处置，见[人工处置入口](../README.md#manual) |

**P0 与 P1 的范围**　P0 的任务记录只覆盖单个操作，`kind` 恒为 `OPERATION`，不含多步流程。`platform.submit_task` 与 `platform.resolve_task` 在 P1 提供，此后才有 `kind` 为 `WORKFLOW` 的任务。外部宿主想触发对外动作时，提交对应的具名流程，不直接调用执行工具。交付意图和批准在流程内由受信步骤取得，`platform.submit_task` 与 `platform.resolve_task` 的入参都没有承载它们的字段。

**取消**　`platform.cancel_task` 返回 `cancel_state`。`REQUESTED` 表示已受理、尚在落实。`CANCELLED` 表示已确认终止。`ALREADY_TERMINAL` 表示任务早已结束，状态不变。`external_effects` 为 `RECONCILING` 或 `COMMITTED` 时，外部动作仍按原操作对账，不能向用户报告“已撤回”。

<a id="ports"></a>

## 控制端口目录

控制端口是进程内或受信网络内的内部接口，不进入 MCP 目录。下表列出领域服务会调用的端口，请求与响应对象都在[内部交换结构](protocol.schema.json)中定义，并各带 `schema_version`。除 `AppendAudit` 外，请求都内嵌本次调用的 `CallContext`。

| 端口 | 所属 | 调用方 | 请求要点 | 响应要点 |
| --- | --- | --- | --- | --- |
| `Authorize` | CP02 授权判定 | 接入层和每个领域服务的入口。质量服务自身的调用也只用它 | `AuthorizeRequest`：操作、资源引用、请求范围、去向 | `AuthorizeDecision`：`effect` 为 `PERMIT` 或 `DENY`，带决定引用、签发者、主体、策略代次、义务和有效截止 |
| `CheckUse` | CP02 使用许可 | 消费入口的服务端。强制只在这一处 | `CheckUseRequest`：目标版本、用途、受众、实际依赖版本，可追加检查 | `UseDecision`：`decision` 为 `ALLOW`、`WAIT` 或 `DENY`，带决定标识、签发者、主体、受众、策略代次、所用质量记录和缺项 |
| `CheckApproval` | CP02 审批占用 | 交付服务 ACT-03，在登记操作前 | `CheckApprovalRequest`：批准、意图、获批分项、内容摘要，`claim` 为真时带 `claim_key` 请求原子占用 | `ApprovalDecision`：`VALID`、`CLAIMED`、`INVALID` 或 `UNRESOLVED`。`UNRESOLVED` 不得执行 |
| `Reserve` | CP05 | 服务端入口，在提交后端作业前 | `ReserveRequest`：额度 `budget_ref`、预留键、各维度申请量、有效期 | `ReserveResult`：`RESERVED` 时返回 `reservation_ref`。`REJECTED` 对应通用码 `BUDGET_EXCEEDED` |
| `Settle` | CP05 | 提交过后端作业的领域服务 | `SettleRequest`：`reservation_ref`、读数序号、各维度累计读数、是否最终 | `SettleResult`：`OPEN`、`SETTLED` 或 `FROZEN`，带已确认序号 |
| `ResolveRelease` | CP01 | 需要按业务时点选定义版本的领域服务和 CP03 | `ResolveReleaseRequest`：登记类别 `主人服务.类别`、稳定名称、环境、业务时点、可知截止 | `ResolveReleaseResult`：`RESOLVED` 时返回发布清单、绑定代次和各角色的精确版本及生效状态 |
| `RegisterEdges` | CP06 | 生产方，在本域提交之后 | `RegisterEdgesRequest`：输出类别与版本、清单摘要、各输入边及读到的上游失效代次 | `RegisterEdgesResult`：登记引用、状态、当前失效代次和未结的失效项 |
| `AppendAudit` | CP07 | 所有生产者，含接入层在鉴权前的拒绝 | `AppendAuditRequest`：生产者、序号、上一条与本条哈希、阶段、动作、结果分类、`call_id` | `AppendAuditResult`：`APPENDED`、`DUPLICATE` 或 `QUARANTINED`，带连续确认位置 |

相邻的几个内部接口不属于上表，但常被一并提到。

| 接口 | 提供方 → 调用方 | 用途 |
| --- | --- | --- |
| `GetAttestation` | 质量服务 QUALITY-06 → CP02 | `CheckUse` 只读取已签发的质量结论。依赖方向单向，质量服务不调用 `CheckUse` |
| `RegisterIntent` | 交付服务 ACT-02 → 托管流程中的受信步骤 | 登记交付意图并返回 `intent_ref` |
| `EvaluateBatch` | 规则服务 RUL-04 → 监控服务和决策服务 | 与公开工具 `rule.evaluate` 是同一用例的两个投影，批量判定。依赖方向单向，规则不回调监控 |
| `ApprovalClaimPort` | CP02 内部 → 占用账适配器或企业审批系统适配器 | 一次性批准的原子占用，见 [CP02](../capabilities/authorization.md#claim) |
| `ApplyErasure` | 各领域服务 → 平台治理流程 | 各域处理本域副本并回报，见 [CP06](../capabilities/lineage.md#erasure)。入口是事件 `platform.erasure.requested`，各域的[实现模块](../capabilities/lineage.md#erasure-modules)即该事件的订阅方 |
| `IngestFeedback` | CP08 → 记忆服务经事件或受信步骤 | 反馈进入评测集的唯一入口，见 [CP08](../capabilities/evaluation.md#intake) |

<a id="event-catalog"></a>

## 事件目录

每份目录的 `events` 登记本服务发布的事件类型、版本、发布模块、排序键、载荷结构和已知订阅方。没有登记的事件类型不得投递，订阅方只能订阅目录中存在的类型。平台自身发布的事件登记在[平台目录](platform.yaml)，包括任务状态变化、定义生效、退役与撤销、授权撤销、对象失效和删除受理。

| 约定 | 内容 |
| --- | --- |
| 类型名 | `服务.对象.动作` 三段小写，例如 `memory.case.withdrawn`、`semantic.definition.changed`、`platform.task.status_changed` |
| 封套 | [`DomainEvent`](protocol.schema.json)。必带 `tenant_id`、`payload_digest` 和 `chain_depth`，由其他事件引发时带 `parent_event_id` |
| 投递语义 | 至少一次。不承诺只投一次 |
| 顺序 | 同一排序键内按修订号 `revision` 有序。不同排序键之间不保证顺序 |
| 去重 | 消费方按生产者与事件标识 `event_id` 去重。同标识不同摘要进入隔离 |
| 订阅方 | `consumers` 列已知订阅方，一律写处理模块编号，如 `ACT-06`、`CP03`。新增订阅方要同步修改生产方目录 |
| 链路 | 订阅方处理后继续发出的事件带 `parent_event_id`，`chain_depth` 加一，上限 16。订阅不得在消费事务内同步调用事件的生产方 |

<a id="event-table"></a>

### 全平台事件总表

下表由十二份领域目录和平台目录的 `events` 汇总而成，共 42 个事件类型，领域 35 个，平台 7 个。权威来源仍是各目录，本表与它们逐项一致，改目录时同步改这里。订阅方一律写处理模块编号，共 189 条订阅关系。每条订阅在订阅方的文档里都有对应的处理行，见下方的[订阅登记规则](#subscription-rules)。

| 事件类型 | 版本 | 主人模块 | 排序键 | 已知订阅方 |
| --- | ---: | --- | --- | --- |
| `action.operation.settled` | 1 | ACT-05 | `operation_id` | CP03、CP07、VIS-06 |
| `action.operation.escalated` | 1 | ACT-05 | `operation_id` | CP03 |
| `action.remedy.proposed` | 1 | ACT-06 | `operation_id` | CP03 |
| `analytics.method.changed` | 1 | ANA-01 | `definition_id` | MON-03、DEC-06、QUALITY-06 |
| `analytics.record.invalidated` | 1 | ANA-06 | `analysis_ref` | RUL-03、MON-06、DEC-06、VIS-06、MEM-06、CP06 |
| `data.dataset.state_changed` | 1 | DATA-05 | `dataset_ref` | DATA-05、PROCESSING-05、QUALITY-06、ANA-06、VIS-06、CP02、CP03、CP06 |
| `data.plan.invalidated` | 1 | DATA-02 | `query_ref` | SEMANTIC-06、CP03 |
| `data.asset.schema_changed` | 1 | DATA-01 | `asset_ref` | DATA-02、SEMANTIC-05、QUALITY-06、CP06 |
| `decision.recommendation.invalidated` | 1 | DEC-06 | `decision_ref` | ACT-06、MEM-05、VIS-06、CP06 |
| `decision.choice.recorded` | 1 | DEC-06 | `choice_scope_key` | ACT-06、MEM-05 |
| `knowledge.case.published` | 1 | KNOW-06 | `case_ref` | MEM-06 |
| `knowledge.case.withdrawn` | 1 | KNOW-06 | `case_ref` | MEM-06、VIS-06、CP06、CP08 |
| `knowledge.edition.withdrawn` | 1 | KNOW-01 | `document_ref` | VIS-06、CP06、CP08 |
| `knowledge.conflict.resolved` | 1 | KNOW-05 | `conflict_group` | QUALITY-05、CP06 |
| `memory.feedback.confirmed` | 1 | MEM-04 | `feedback_id` | SEMANTIC-01、DATA-01、PROCESSING-01、ANA-06、VIS-06、CP06、CP08 |
| `memory.case.withdrawn` | 1 | MEM-06 | `case_ref` | KNOW-06、VIS-06、CP06、CP08 |
| `monitoring.incident.opened` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.acknowledged` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.escalated` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.reminded` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.recovered` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.closed` | 1 | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.corrected` | 1 | MON-04 | `incident_key` | CP03、ACT-06、CP06 |
| `monitoring.incident.retracted` | 1 | MON-04 | `incident_key` | CP03、ACT-06、CP06 |
| `monitoring.definition.changed` | 1 | MON-01 | `monitor_id` | ACT-06 |
| `monitoring.subscription.changed` | 1 | MON-05 | `subscription_id` | ACT-06 |
| `processing.transform.completed` | 1 | PROCESSING-05 | `transform_ref` | CP03 |
| `processing.package.revoked` | 1 | PROCESSING-06 | `package_ref` | DATA-05、QUALITY-06、CP01、CP06 |
| `quality.attestation.issued` | 1 | QUALITY-06 | `quality_ref` | CP02、CP03、CP06、VIS-06、MON-02 |
| `quality.attestation.revoked` | 1 | QUALITY-06 | `quality_ref` | CP02、CP06、DATA-05、VIS-06、ACT-06、MON-06、MEM-06 |
| `rule.definition.changed` | 1 | RUL-02 | `rule_id` | MON-03、DEC-02 |
| `rule.evaluation.invalidated` | 1 | RUL-04 | `evaluation_ref` | MON-06、DEC-02、ACT-06、CP06 |
| `semantic.definition.changed` | 1 | SEMANTIC-01 | `scope_id` | DATA-02、QUALITY-06、ANA-06、MON-06、CP06 |
| `visualization.artifact.withdrawn` | 1 | VIS-06 | `artifact_ref` | ACT-06、CP06、CP08 |
| `visualization.view.promoted` | 1 | VIS-06 | `definition_ref` | CP03 |
| `platform.task.status_changed` | 1 | CP03 | `task_ref` | ACT-02、MON-05、CP05 |
| `platform.definition.activated` | 1 | CP01 | `definition_key` | DATA-01、SEMANTIC-01、RUL-02、PROCESSING-01、ANA-01、VIS-01、KNOW-01、QUALITY-01、MON-01、DEC-01、ACT-01、CP02 |
| `platform.definition.retired` | 1 | CP01 | `definition_key` | DATA-01、SEMANTIC-01、RUL-02、PROCESSING-01、ANA-01、VIS-01、KNOW-01、QUALITY-01、MON-01、DEC-01、ACT-01、CP02、CP03 |
| `platform.definition.revoked` | 1 | CP01 | `definition_key` | DATA-01、SEMANTIC-01、RUL-02、PROCESSING-01、ANA-01、VIS-01、KNOW-01、QUALITY-01、MON-01、DEC-01、ACT-01、QUALITY-06、MEM-06、CP02、CP03、CP06 |
| `platform.grant.revoked` | 1 | CP02 | `grant_ref` | DATA-05、SEMANTIC-06、RUL-04、PROCESSING-05、ANA-06、VIS-06、KNOW-06、QUALITY-06、MON-05、DEC-06、ACT-06、MEM-01、MEM-06、CP06、CP07、CP08 |
| `platform.resource.invalidated` | 1 | CP06 | `resource_ref` | DATA-05、SEMANTIC-05、RUL-03、PROCESSING-05、ANA-06、VIS-06、KNOW-06、QUALITY-06、MON-06、DEC-06、ACT-06、MEM-06、CP03、CP08 |
| `platform.erasure.requested` | 1 | CP06 | `erasure_ref` | DATA-05、SEMANTIC-01、RUL-04、PROCESSING-05、ANA-06、VIS-06、KNOW-06、QUALITY-06、MON-06、DEC-06、ACT-06、MEM-06、CP07、CP08 |

决议点名的链路都在表中。`semantic.definition.changed` 由 DATA-02 订阅，用来使引用旧版本的查询计划失效（[O1](../../architecture/revision-v0.4.md#owners)）。`memory.case.withdrawn` 由 KNOW-06、VIS-06 和 CP08 订阅，各自停用派生对象并经 CP06 回报处理进度（[O10](../../architecture/revision-v0.4.md#owners)）。`platform.erasure.requested` 由各域实现 `ApplyErasure` 的模块订阅（[O12](../../architecture/revision-v0.4.md#owners)）。事故的开启、升级与提醒只由 CP03 订阅并启动托管流程，交付服务不直接订阅，因为对外动作只能经 `managed` 工具完成（[M1](../../architecture/revision-v0.4.md#modes)）。

<a id="subscription-rules"></a>

**订阅登记规则。** 一条订阅要同时出现在两处，缺一处即不成立。

| 规则 | 内容 |
| --- | --- |
| 生产方登记 | 订阅模块写进生产方目录该事件的 `consumers`。没有登记的模块不得消费，`ConsumeEvent` 拒收并告警 |
| 订阅方文档 | 订阅方所在服务的契约页有“订阅的事件”表，平台模块写在各自能力页的“订阅的事件”小节。锚点统一为 `#subscriptions` |
| 表的必备项 | 事件类型、来自、处理模块、处理动作、幂等依据、处理失败与回报、继续发出的事件 |
| 必须有处理动作 | 处理动作要落到本模块的表或状态。只为“知悉”或“记录”的订阅不登记，审计事实只经 `AppendAudit` 追加 |
| 幂等 | 按生产者与 `event_id` 去重。同一排序键内封套修订号不高于已处理值的事件丢弃，旧修订不恢复旧状态 |
| 失败 | 退避重试，超过上限进入 `cp_quarantine` 转负责人，用原事件身份重投。撤回与失效类订阅逐对象向 CP06 回报处置进度 |
| 不成环 | 处理只写本模块的表，不同步回调生产方。经 CP06 的失效传播按根事件与目标去重，`chain_depth` 超过 16 即隔离 |
| 双向核对 | 目录 `consumers` 中的每个模块在其文档里有对应行，文档里的每一行都在某个事件的 `consumers` 里。核对不过不得合入 |

各订阅方的表：[交付](../../services/action/contracts/README.md#subscriptions) · [分析](../../services/analytics/contracts/README.md#subscriptions) · [数据](../../services/data/contracts/README.md#subscriptions) · [决策](../../services/decision/contracts/README.md#subscriptions) · [知识](../../services/knowledge/contracts/README.md#subscriptions) · [记忆](../../services/memory/contracts/README.md#subscriptions) · [监控](../../services/monitoring/contracts/README.md#subscriptions) · [加工](../../services/processing/contracts/README.md#subscriptions) · [质量](../../services/quality/contracts/README.md#subscriptions) · [规则](../../services/rule/contracts/README.md#subscriptions) · [语义](../../services/semantic/contracts/README.md#subscriptions) · [展示](../../services/visualization/contracts/README.md#subscriptions) · [CP01](../capabilities/registry.md#subscriptions) · [CP02](../capabilities/authorization.md#subscriptions) · [CP03](../capabilities/orchestration.md#subscriptions) · [CP04](../capabilities/events.md#subscriptions) · [CP05](../capabilities/resources.md#subscriptions) · [CP06](../capabilities/lineage.md#subscriptions) · [CP07](../capabilities/audit.md#subscriptions) · [CP08](../capabilities/evaluation.md#subscriptions)

投递、去重和隔离的实现见 [CP04](../capabilities/events.md#schedule)。

<a id="tests"></a>

## 用同一套门槛验收服务

1. **静态目录**　用 [catalog.schema.json](catalog.schema.json) 校验 12 份领域目录和平台目录，核对所属服务、主模块、唯一名称与版本、阶段、操作类别、执行模式。领域目录按本次基线应有 19、36、21 个首次出现的名称，按版本为 19、37、21 组。平台目录另有 5 个工具，P0 三个，P1 两个。
2. **引用与错误码**　每个引用类输入字段都在 `refs` 中声明。`result` 类逐项按[来源表](#ref-classes)核对，`authorization` 类只出现在 `managed` 工具。工具 `errors` 中的每个码都能在本服务或共享主人的 `error_catalog` 找到，不含通用码和已合并的旧码。所有 `write` 与 `execute` 工具的输入必填 `idempotency_key`。
3. **结构测试**　对每个输入和输出分别执行 Draft 2020-12 元模式检查及实例验证，启用日期等 `format` 检查。部分验证库将 `format` 仅作注解，或缺少 `date-time` 扩展。启动校验前先用不存在的日期和缺时区偏移的时间戳验证拒绝能力。正则只限制时间戳外形，日历合法性、偏移和时区的对应关系仍需独立校验。示例应通过。删除每个必填字段、加入未知属性、伪造入口身份、错用类型和不合条件的分支应失败。
4. **内部协议**　对照 [protocol.schema.json](protocol.schema.json) 单独核实上下文、使用决定、工具失败、挂起结果、等待、[领域事件](../capabilities/events.md#schedule)及[控制端口](#ports)的请求与响应。类型正确之后仍要验证实际签发者、期限、撤权和依赖。
5. **语义测试**　基准日与当期互换、引用跨租户、不同口径混用、缺一个门店、无分母、同键不同内容等，可能结构完全合法，应被服务端规则、权限或质量检查阻止。
6. **双向兼容**　回放既有报文，新宿主消费旧响应、旧宿主消费旧投影均要成功。将月度金额路由到 v1、向封闭对象强加新属性、撤销正在使用的契约应得到明确拒绝。
7. **联调验收**　[场景走查](../../scenarios/README.md)核对每一步的具体业务引用、计算与副作用。对重复请求、未决提交、乱序回执、撤权、超时和损坏的输出做故障注入。只通过 Schema 验证不能签署运行验收。

[选取领域契约](../../services/README.md#services) · [公共机制](../README.md) · [运行和故障处理](../capabilities/orchestration.md#execution)
