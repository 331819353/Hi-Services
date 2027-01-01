# 统一契约详细设计

[文档首页](../README.md) · [工程总览](README.md) · [公共对象与分派](../platform/contracts/README.md#dispatch) · [工具版本追踪](../roadmap/traceability.md) · [MCP](mcp.md) · [方法包](skills.md) · [托管工作流](workflow.md)

**设计范围**　建议以“领域操作名 ＋ 契约主版本”识别能力。例如 `analytics.trend@2`。领域团队维护参数、结果及业务含义。Service API 和 MCP 从同一来源取得结构。Skill 引用能力，教 Agent 判断何时使用、何时停止。

[唯一来源](#source) · [目录与移交](#layout) · [三种投影](#projection) · [引用绑定](#bindings) · [版本选择](#selection) · [14 次调用](#month) · [计划示例](#query-example) · [分解路径](#path) · [正式样本](#sample) · [共同快照](#snapshot) · [分解与制稿](#attribution) · [写入身份](#mutations) · [错误语义](#errors) · [兼容矩阵](#compatibility) · [验收](#acceptance)

<a id="source"></a>

## 操作身份与唯一来源

| 问题 | 由谁决定 | 华东新客月报中的答案 |
| --- | --- | --- |
| 操作接收和返回什么 | 分析服务 | `analytics.trend` v2 接两个月窗，金额返回 `delta_absolute` |
| 业务数字怎么算 | 语义、数据和分析各自负责 | 全企业首付月、支付时收货地、整月毛额及比较方法各有版本 |
| 为什么选这项操作 | 分析师与 RDE 维护的 Skill | 先取同口径月表，核对后比较。需要解释才分解，缺证据就停 |
| 这次谁可以用 | 平台与领域服务 | 只允许核准的华东汇总，结果通过检查后用于内部复盘 |

[现行目录规范](../platform/contracts/catalog.schema.json)规定每个领域有 `service` 和 `tools[]`。SDK 模型和操作文档都从此处取得定义。示例中 `analytics.trend@2` 表示主版本 2，与 `new_paid_amount@1` 这样的业务定义版本分开解析。实际 MCP 工具名不附加主版本。

先从 `docs/services/analytics/contracts/analytics.yaml` 的 `tools[]` 中找出名称为 `analytics.trend`、版本为整数 2 的项目。这份已存在的操作条目可以直接作为契约来源。

### 既有操作的内容

以下为字段节选，省略 Schema 的属性与条件分支。本例使用 JSON Schema Draft 2020-12。完整约束以[分析服务原始契约](../services/analytics/contracts/analytics.yaml)为准。目录外层另有 `service: analytics`。

```yaml
name: analytics.trend
version: 2
phase: P1
operation: compute
module: ANA-03
description: 比较两个日历窗口，按比率、金额、计数互斥返回变化单位
inputSchema:
  type: object
  additionalProperties: false
  required: [dataset_ref, metric_ref, measure_kind, period,
             baseline_window, current_window, time_zone]
```

| 契约部分 | 要固定的内容 | 哪里验证 |
| --- | --- | --- |
| 身份与分类 | 名称、主版本、阶段、读算写执行类型、主责模块 | 目录结构、联合唯一性、服务前缀、模块归属 |
| `inputSchema` | 必填字段、类型、窗口结构、日期格式、禁止额外字段 | 接入层和提供方，明确启用格式检查 |
| `outputSchema` | 比率、金额、计数的互斥字段、单位、空值与限制 | 提供方出站及消费方入站都要检查 |
| `example`、`errors` | 相配的请求与正常结果、常见操作失败 | 两入口使用同一组测试，另应用平台通用错误 |

### 一份结构还要配哪些业务条件

**例如 400 元到 330 元**　`delta_absolute` 写成 +70 仍是合法数字。服务必须验证差额为当期减基期，质量服务再独立复算。日期格式正确也不能证明窗口为完整自然月。

建议每个版本另有配套的 `semantics.md` 和验收案例，写清楚输入粒度、前提、单位、计算、限制与副作用。指标和方法只引用其负责域的正式版本。既有目录禁止额外键，路由、权限、方法及部署配置分别绑定。

<a id="layout"></a>

## 拟议目录与逐条移交

```text
contracts/
├── operations/analytics/trend/
│   ├── v1/                           日比率
│   └── v2/
│       ├── operation.yaml            完整条目
│       ├── semantics.md              前提与业务解读
│       └── cases/                    正例、反例与兼容样例
├── internal/data/                    规划、样本、共同快照与生产登记
├── platform/
│   ├── catalog.schema.json           目录格式
│   ├── protocol.schema.json          共享交换类型
│   ├── tasks/                        客户端可见的任务操作
│   └── control/                      受信内部命令
├── projections/                      协议映射规则
├── compute/                          算子、类型和 IR
└── events/                           提供者、事件种类与版本
```

### 建议的移交程序

1. 以 `name + version` 建立来源清单，记原修订、所有者和目标路径。展开 YAML 共用别名。保留名称、主版本、阶段、操作类别、主责、描述、输入输出、例子和错误。
2. 对候选条目在内存中组回 `service + tools[]`，用原目录 Schema 验证。比较规范化内容、正反例、字段限制、单位及错误。对象键可排序，具有顺序的数组须保留。
3. 在同一次合并更新 `docs/migration/contract-owners.yaml`，切换该条目的唯一来源。未移交的条目仍读旧 YAML。已移交的原位置只保留生成视图或链接。CI 对来源重复或缺失即失败。
4. 生成 API 说明、MCP 投影、类型、可见依赖索引与测试数据。由制品库保存确切修订。确认已经迁移的消费方之后再移除兼容视图。

**文件定位**　`semantics.md` 解释前提与边界，不能另定字段。指标、方法、映射及政策的业务内容由权威领域维护，发布只绑定其精确版本。

`contracts/operations/<domain>/<operation>/vN/operation.yaml` 保存一个操作主版本的完整定义。`contracts/internal/data/{physical-plan,sample-read,snapshot-group,dataset-registration}/v1/` 按数据服务的提供方接口拆分。`contracts/events/<producer>/<event-type>/vN/` 管跨进程事件。平台的 `tasks/` 只公开核准的客户任务接口，`control/` 管私有命令。操作集合不因此增加。

**生成约束**　手写映射只规定协议外层、路由和错误。派生物写明操作修订、源摘要、生成器和映射规则版本，进入制品库。发现 OpenAPI、MCP 或 Python 类型与源不一致，修正映射或提供方并重新生成。禁止反向覆盖原始操作。

<a id="projection"></a>

## 同一操作生成 HTTP、MCP 与任务投影

以“比较 5 月与 6 月华东新客支付毛额”为例。已核准的月整体版本为 `ds_east_total@1`。以下两个对象取自 v2 既有示例，可以逐字段对照。

### 共用的请求正文

```json
{
  "dataset_ref": "ds_east_total@1",
  "metric_ref": "new_paid_amount@1",
  "measure_kind": "amount", "period": "calendar_month",
  "baseline_window": {"start": "2026-05-01", "end_exclusive": "2026-06-01"},
  "current_window":  {"start": "2026-06-01", "end_exclusive": "2026-07-01"},
  "time_zone": "Asia/Shanghai"
}
```

| 对照 | Service API | MCP 工具 |
| --- | --- | --- |
| 发现与选版 | 拟议 `POST /api/analytics/v2/trend`。OpenAPI 3.1 说明获准的路由与结构 | 按选定协议，`tools/list` 只呈现本次绑定的 `analytics.trend` 及 Schema |
| 送入 | HTTP 请求正文直接使用上方对象 | `tools/call` 的 `params.name` 为 `analytics.trend`，`params.arguments` 放上方对象 |
| 收回 | 正常回应正文使用下方对象 | 成功时 `result.structuredContent` 放下方对象，`isError` 为 false，文字描述与结果一致 |

### 共用的结构化结果

```json
{
  "run_id": "run_east_07", "analysis_ref": "an_east_month@1",
  "method_ref": "amount_difference@1", "metric_ref": "new_paid_amount@1",
  "measure_kind": "amount", "baseline": 400, "current": 330,
  "unit": "CNY", "delta_absolute": -70, "relative_change": -0.175,
  "limitations": ["CALENDAR_MONTH_TOTALS_31_VS_30_DAYS"],
  "evidence_refs": ["ds_east_total@1", "snap_east_07"]
}
```

**共同执行位置**　`hi-api` 依核准路由转交分析服务的 `public` 入口。`hi-mcp` 通过受控分派调用同一用例，不能把工具名拼成任意网址。独立请求的运行 ID 可异，验收核对业务字段与效果。

**托管步骤**　编译器将计划中的业务字段映射到相同输入，私有执行入口使用相同的业务校验和结果结构。身份、租约与步号由受信层补入。参考[进程间调用](service.md#calls)和[MCP 封装](mcp.md#call)。

- **OpenAPI 3.1**　`analytics_trend_v2` 为建议的唯一 `operationId`。`inputSchema` 对应 `requestBody` 的 JSON 结构，`outputSchema` 对应 200 回应的 JSON 结构。错误另列。
- **MCP**　按授权取 `name`、`description` 和支持的输入输出 Schema。若宿主只支持文字，传同结构的 JSON 字符串并完整校验。不得从叙述句还原正式数字。
- **Skill**　由依赖索引反查所需版本、条件分支及读取字段。修改字段或语义时列出受影响的 Skill、流程与独立客户端，逐一回放。未声明的隐性依赖以任务评测和调用记录排查。

`SKILL.md` 保留自然语言判断。`manifest.yaml` 中的 `expects` 描述方法消费哪些结果键。v1 无 `method_ref` 时，从经核准的方法绑定取得相应依据。见[完整 S03 清单](skills.md#manifest)。

<a id="bindings"></a>

## 跨操作引用按业务角色绑定

把上一步与下一步的同名字段直接连接，可能既通过 JSON Schema，又把错误对象交给服务。每条依赖在消费方声明**输入角色、合法签发方、可用分支、取值路径、关联要求和缺项处理**。按[原始契约](../platform/contracts/README.md#contracts)解释字段，相关约束可放在操作 `semantics.md` 和已审[流程绑定](workflow.md#compiler)中。不给传输对象加类型标签或平台私有字段。

| 消费字段 | 受信来源与前提 | 应拒绝的连接 |
| --- | --- | --- |
| `analytics.attribution.comparison_ref` | 已通过复核的 `analytics.trend.analysis_ref`，重验度量、期间和样本关系 | `decision.compare_strategies.comparison_ref` 是方案比较，哪怕同为字符串也不可用 |
| `analytics.attribution.path_ref` | [分解绑定](#path)中匹配指标、角色和方法的精确路径 | `semantic.resolve_dimension.path_ref` 只证明维度角色。关系查询不直接签发分解路径 |
| `quality.validate_calculation` 的对象和 `method_ref` | 输入在 `analysis_ref`、`dataset_ref` 中恰选一项。日比率 v1 由方法绑定提供 `rate_difference@1`。月比较 v2 再与结果核对 | 禁止从 `evidence_refs[0]` 猜方法或同时传两项。结果 `target` 可描述多个关联对象，不可整体回填请求 |
| `visualization.render_report.claims_ref` | 作者登记的一组论断。`mode=report` 还需 `component_refs` | 表格的 `manifest_ref` 不是论断。诊断分支只用 `diagnostic_ref` 替代两项，禁止把诊断标成正式报告 |
| `quality.verify_evidence.claim_manifest_ref` | 本次冻结的报告或正文位置清单，连同对应 `artifact_ref` 和 `audience_ref` | 不能用 `claims_ref`、组件清单、导出文件的原稿清单或另一版正文代替 |
| `rule.evaluate.facts_ref`、`decision.optimize.problem_ref` | 受信事实绑定和 DEC-01 问题快照。先有权威记录，公开操作才消费 | 同名输出可能仅回显输入。禁止将回显当成首次创建或用模型生成的标识补齐 |
| `action.trigger_workflow.decision_ref` | C11 的 `dec_budget_aug@1` 和由 [DEC-06](../services/decision/capabilities/decision-record.md#boundary) 登记的确切选择。若获准另选 4/4，要换情景依据和批准 | C03 的 `dec_budget_aug_search@1` 仅为搜索证据。不可用搜索结果或不同情景的裁决直接提交 |
| `action.trigger_workflow.evaluation_ref` | C14 的 `OFFICIAL` 裁决，核对主体、事实、目标版本和有效期。C12 另查批准 | C06 同为 `DECIDED` 且满足约束，模式为 `SIMULATE`，不能据此执行 |
| `memory.track_outcome.receipt_refs` | 逐项收集经 ACT-05 核实的 `receipt_ref`，关联操作和实际生效范围 | `ACCEPTED` 不能证明生效。缺分项时只记录能证实的范围，不能替整批结案 |
| `memory.save_verified_case.review_ref` | C19 的复盘 `outcome_ref` 经 C20 核准派生，另验 `verification_ref` 和脱敏摘要 | `analytics.text_topics.review_ref` 是主题复核。保存成功仍是候选，不能当作 `knowledge.publish_case` 的批准 |

**编译时**　逐分支检查每个必填输入有且仅有一个确定来源。可选字段、空值、数组元素、条件必填和分支互斥按对应路径判断。某个字段只在成功分支出现时，要有分支守卫或明确的缺项出口。输入来自目录、审批、人工或内部服务时声明读取主体与有效期，不能递归用本操作的响应满足自己的前置。

**运行时**　解析引用要核对租户、签发服务、对象种类与版本、真实上游关系、用途、权限、时点及撤销状态。引用前缀仅供人阅读。签发服务负责解释对象，CP06 只提供受限定位，CP02 核本次使用。错误种类或同类型错版本拒绝，缺少仍可补齐的证据由托管流程等待。恢复时重验，禁止沿用旧的通过结论。

<a id="selection"></a>

## 同名版本与运行绑定

`analytics.trend@2` 表示工具契约主版本 2。它没有指定哪个指标、哪个统计方法、哪个宿主或哪个分析服务镜像。这几项可以分开演进，运行时要能还原确切组合。

| 版本对象 | 本例或建议标识 | 何时改版 |
| --- | --- | --- |
| 操作契约 | `analytics.trend@2` | 调用者需要改参数、结果解读、错误处理或副作用时评估主版本升级 |
| 不可变修订 | `cp_revision` 的 `revision_ref` 和内容摘要 | 同主版本下修正文档、兼容修订也要留新记录。目录内同名同主版本只有一个选定条目 |
| 业务定义 | `new_paid_amount@1`、`retail@2026.05.1` | 全企业首付月改成区域首购，需要独立定义或新版及新映射验证 |
| 方法与证据 | `amount_difference@1`、对应检查集 | 日均、整月、不同贡献算法或核验标准的变更各自登记 |
| 方法包与模板 | `metric-analysis` 包、`east-new-customer-review` 模板 | 改正文、停止条件、工具依赖或任务资格 |
| 部署与协议 | 服务镜像摘要、HTTP 映射、MCP 协议日期、宿主适配版 | 修复程序、调整路由或升级 SDK，先证明业务契约仍兼容 |
| 运行结果 | `dataset_ref`、`analysis_ref` | 补数、换快照或方法、重新计算均另留结果版本 |

### 从既有月报模板到一份执行清单

以下为发布清单节选，字段为提案。既有华东模板限定 `regional_operations`、汇总数据及禁止外发。完整清单还需记录环境、操作修订、授权、检查集、适用期间、部署摘要与回退点。

```yaml
release_ref: release_east_review@1
environment: evaluation
template_ref: east-new-customer-review@1.0
skill_ref: metric-analysis@1.1.0
purpose: regional_operations
semantic_release: retail@2026.05.1
metric_ref: new_paid_amount@1
mapping_ref: customer_day@3
trend_method_ref: amount_difference@1
required_contracts:
  - {name: semantic.generate_query, version: 1}
  - {name: data.query, version: 1}
  - {name: quality.check_readiness, version: 1}
  - {name: quality.validate_dataset, version: 1}
  - {name: analytics.trend, version: 2}
  - {name: quality.validate_calculation, version: 1}
external_delivery: deny
```

以上只列出已确认口径的比较分支。分解另需 `semantic.get_metric_relationship@1`、`analytics.attribution@1` 及相应路径。`release_ref` 指整体组合，语义响应的 `release` 只指语义发布包。

### 运行时依序核实

1. CP01 `ResolveRelease` 依环境、任务、用途、业务时点、可知截止、精确范围与客户端能力解析。多解或缺少兼容版本时停止。CP02 另验当前身份、委托与可见范围。
2. 核对实际入口的 Schema 和发布摘要。同一授权视图对同名工具只暴露一份已选结构。需要并存时分开受信绑定或使用各自核准的 HTTP 路由，不能依赖连接复用或默认取最大版本。
3. 锁定操作、修订、模板、Skill、方法、检查集及灰度组。运行记录在取数后补录实际快照，不回写或修改发布清单。重试沿用原运行选择，当前撤权和安全停用仍即时生效。

**只有 v1 的宿主**　不启用要求 v2 的月报模板。若另有已核准的取数入口，可只交付 400 元和 330 元，列明比较能力缺失。禁止假借日比率流程输出月度降幅。

`arguments` 只能接收所选操作声明的参数。禁止加入平台选版提示、凭证或“已经批准”的断言。契约要求的 `approval_ref`、`expected_target_version` 等仍须提供，前者由审批权威核实，后者约束目标版本，均不能覆盖平台选版。MCP 协议日期、宿主安装版本与操作主版本独立选择。两种协议的身份及会话处理见[协议矩阵](mcp.md#protocol)。本节 `release_ref` 表示评测环境具体组合，环境切换仍遵守[候选、评测、生效、运行四类记录](README.md#release)。

<a id="month"></a>

## 华东新客月报的 14 次调用

沿用[整月支付样本](service.md#month)。假设全企业首次支付月、支付时收货大区、统计范围及用途已确认，使用 `run_east_07` 走一次内部复盘。S01、S03、S07 各自负责编排取数、比较、解释的方法。表中 8 个操作名、14 次调用覆盖完整的两条分析路径。检查权限、读取样本、登记记录、制稿和外发不计入该数。

| 步号与操作 | 输入或精确差异 | 必须保留的事实 |
| --- | --- | --- |
| 01 [`semantic.get_metric_relationship@1`](../roadmap/traceability.md#semantic.get_metric_relationship-v1) | `{"metric_ref": "new_paid_amount@1", "relation_types": ["decomposition"]}` | 确认可分解关系。路径引用另查发布绑定 |
| 02 [`semantic.generate_query@1`](../roadmap/traceability.md#semantic.generate_query-v1) | [月整体计划的完整请求](#query-example) | 月整体计划 q_east_total |
| 03 [`semantic.generate_query@1`](../roadmap/traceability.md#semantic.generate_query-v1) | 只将整体请求的 `group_by` 换成 `["paid_month@1", "order_channel@1"]` | 月渠道计划 q_east_channel |
| 04 [`data.query@1`](../roadmap/traceability.md#data.query-v1) | `{"query_ref": "q_east_total"}` | 月整体 ds_east_total@1 |
| 05 [`data.query@1`](../roadmap/traceability.md#data.query-v1) | `{"query_ref": "q_east_channel"}` | 月渠道 ds_east_channel@1 |
| 06 [`quality.check_readiness@1`](../roadmap/traceability.md#quality.check_readiness-v1) | `{"snapshot_ref": "snap_east_07", "time_zone": "Asia/Shanghai", "window_ref": "east_may_june@1", "requirement_ref": "east_source@1"}` | 示例假设同一项检查可覆盖共同来源 |
| 07 [`quality.validate_dataset@1`](../roadmap/traceability.md#quality.validate_dataset-v1) | `{"dataset_ref": "ds_east_total@1", "requirement_ref": "east_total_keys@1", "expected_grain": ["paid_month"], "control_refs": ["ctrl_east_total@1"]}` | 两个唯一月键与独立总额 |
| 08 [`quality.validate_dataset@1`](../roadmap/traceability.md#quality.validate_dataset-v1) | `{"dataset_ref": "ds_east_channel@1", "requirement_ref": "east_channel_keys@1", "expected_grain": ["paid_month", "order_channel"], "control_refs": ["ctrl_east_channel@1"]}` | 两个月 × 两个渠道的四组键与独立分项控制量 |
| 09 [`analytics.trend@2`](../roadmap/traceability.md#analytics.trend-v2) | [月金额入参](#projection) | 整体差额 −70 元，取得 an_east_month@1 |
| 10 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_month@1", "requirement_ref": "east_change@1", "method_ref": "amount_difference@1", "basis_refs": ["ds_east_total@1", "ctrl_east_total@1"]}` | 核对差额、降幅、范围与币种 |
| 11 [`analytics.attribution@1`](../roadmap/traceability.md#analytics.attribution-v1) | `{"dataset_ref": "ds_east_total@1", "metric_ref": "new_paid_amount@1", "comparison_ref": "an_east_month@1", "method_ref": "symmetric_product@1", "path_ref": "new_amount_by_people_spend@1"}` | 按人数和人均解释 |
| 12 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_people@1", "requirement_ref": "east_people_check@1", "method_ref": "symmetric_product@1", "basis_refs": ["ds_east_total@1", "an_east_month@1", "ctrl_east_people@1"]}` | 核对 −105 元与 +35 元 |
| 13 [`analytics.attribution@1`](../roadmap/traceability.md#analytics.attribution-v1) | [渠道分解入参](#attribution) | 按下单入口解释 |
| 14 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_channel@1", "requirement_ref": "east_channel_check@1", "method_ref": "additive_amount_delta@1", "basis_refs": ["ds_east_channel@1", "an_east_month@1", "ctrl_east_channel@1", "ds_east_total@1"]}` | 核对 −110 元与 +40 元，残差 0 元 |

步骤 06 以一份就绪检查能覆盖两支实际来源为前提。`quality.check_readiness` 的 `snapshot_ref` 是单个引用。本例两支同为 `snap_east_07`，且同一检查要求覆盖两支。若两支来源范围不同，追加相应检查。两支数据都须满足[正式样本要求](#sample)和[共同快照证明](#snapshot)。步骤 11、13 的 `path_ref` 取自获批的分解定义。

<a id="query-example"></a>

## 两份逻辑计划只改变分组

```json
{
  "metric_refs": ["new_paid_amount@1", "new_paying_customer_count@1"],
  "group_by": ["paid_month@1"],
  "filters": [
    {"dimension_ref": "ship_region_at_pay@2", "operator": "eq", "value": "EAST"}
  ],
  "time_range": {"start": "2026-05-01", "end_exclusive": "2026-07-01"},
  "time_zone": "Asia/Shanghai",
  "as_of": "2026-07-08T00:00:00+08:00"
}
```

月整体返回引用后，`data.query` 的最小输入为 `{"query_ref":"q_east_total"}`。数据服务从绑定计划读回条件。取数及必要核验完成后，再使用 `analytics.trend` v2。

两次请求的过滤、时区和可知截止必须一致。计划绑定后再核对执行的分区、水位和实际投影。调用者不能向 `semantic.generate_query` 的业务参数追加快照组或虚构已读版本。

<a id="path"></a>

## 交接一　从关系候选确定合法分解路径

保留既有 v1。语义域发布具名分解路径，分析域发布允许的方法。由 CP01 将两者绑到已核准任务的具体分支，S07 选业务角度，受信适配器取回确切引用。

### 先排除两种看似可用的做法

`semantic.get_metric_relationship@1` 的 `relations[]` 只包含 `kind`、`target_refs`、`grain`、`prerequisites`、`limitations`。不能把第一个目标当作路径，也不能直接加字段。`semantic.resolve_dimension` 虽有 `path_ref`，它指的是角色路径，例如支付到收货地，不能拿来解释金额变化。

### 受控发布绑定的示例

下列路径、方法与绑定名称均为设计示例。业务指标与语义发布包沿用现有月报。引用必须由对应领域登记后才可使用。

```yaml
semantic_release: retail@2026.05.1
metric_ref: new_paid_amount@1
decompositions:
  people_and_spend:
    path_ref: new_amount_by_people_spend@1
    method_ref: symmetric_product@1
    input_role: monthly_total
    expected_grain: [paid_month]
  order_channel:
    path_ref: new_amount_by_channel@1
    method_ref: additive_amount_delta@1
    input_role: monthly_channel
    expected_grain: [paid_month, order_channel]
```

1. **发布时验证**　在包、指标、任务、用途和分支内唯一选定路径。验证分解恒等式、互斥性、粒度、单位与方法支持条件。所需字段均可从批准的输入角色取得。
2. **调用时解析**　外部宿主可取得获准选项与精确引用，或委托平台执行。分析服务以内部 `ReadBinding` 或核准副本核实路径，再以本域记录和数据证据重验比较、样本及方法。即使提交的字符串合法，也不能自由替换。
3. **不确定就停止**　没有匹配、出现多解、条件欠缺或路径已撤销时，只保留独立合格的比较。禁止从别名、清单序号或模型臆测路径。

**何时再升级**　若多个外部宿主需要动态探索新路径，可为关系查询设计 v2，仅在分解关系中返回明确的 `decomposition_path_ref`。由适配器映射到归因工具的 `path_ref`。原 v1 继续保持原形。

<a id="sample"></a>

## 交接二　用数据集引用取得正式样本

`data.get_dataset@1` 用于查看状态、可见结构及有限预览。正式分析通过受信端口向数据服务申请读取。客户端只提交 `dataset_ref` 和分析所需的业务条件。

### 这份数据为什么不能靠预览取得

预览结果只有 `preview_ref`、返回行数、取样与截断标记及期限。即使两行月表恰好全部可见，也缺少正式消费的授权及完整性保证。`READY` 只证明版本已完整登记。取得引用不会授予读取权。

### 建议的内部读取协议

以下示例由分析服务的 `SampleReader` 发起 `OpenDataset` 请求。调用身份、受限委托及任务用途在独立可信上下文传递。字段与预期粒度来自已核准的绑定。

```yaml
request:
  dataset_ref: ds_east_total@1
  expected_snapshot_ref: snap_east_07
  expected_grain: [paid_month]
  columns: [paid_month, new_paid_amount, new_paying_customer_count]
receipt:
  dataset_ref: ds_east_total@1
  snapshot_ref: snap_east_07
  lease_ref: lease_east_total_01
  projection_ref: projection_east_total_01
  expected_rows: 2
  valid_until: "2026-07-08T09:08:00+08:00"
```

| 时点 | 强制履行的责任 |
| --- | --- |
| 开启 | 数据服务核实版本、当前主体及服务委托、行列范围、用途、保留期限及 `CheckUse` 决定。原子取得限时读取租约 |
| 读取 | 小样本通过 `ReadBatch` 受控传输，按序检查页、数据摘要和结束证据。大样本可在受控位置计算，仅交付核准结果 |
| 失败 | 版本漂移、缺页、过期或撤权都停止使用。部分结果隔离。原版本无法重读时明确重规划，禁止换成最新结果 |
| 完成 | 验证实际键、行数与独立控制量，计算提交前重验授权及使用条件。`CloseRead` 可重复释放。租约只保护读取一致性 |

质量服务可用受限 `ReadForCheck` 核验待检版本，避免要求数据先通过自己的检查。两类端口都不注册为 MCP 工具。租约、连接和实际存储地址不交给 Agent。

<a id="snapshot"></a>

## 交接三　两次查询如何证明可比

分三层证明。语义服务核对两个分支问的是同一个问题。数据服务固定必须共用的实际来源版本。质量与分析服务确认两份交付足以支持同一个比较。

```text
CP03 受信流程      先定共同业务范围和两个分支，分配两个 step_id
  ├─ monthly_total    → q_east_total    → 2 行的 ds_east_total@1
  └─ monthly_channel  → q_east_channel  → 4 行的 ds_east_channel@1
规划时由数据服务绑定 sg_east_07     执行后核实 snap_east_07
```

### 先确认共同范围，再确认实际读到的内容

1. **建立分支关系**　CP03 记录任务、规划代次、共同范围及两个步骤角色。建议提供方按可信运行和步骤身份取得这份关系，通过内部 `BindPlan` 交接，保持现有 `CallContext` 和公开入参不变。
2. **验证业务等价**　语义锁定口径、发布包、首付身份、收货地角色、时间窗、可见截止、授权范围和用途。两支只允许事先声明的分组与投影差异。渠道若另加 App 筛选，同一快照也不得用于解释整体变化。
3. **绑定组**　数据服务按租户、运行、规划代次和已核准的分组身份唯一建立 `sg_east_07`。同组不同步骤各有自己的计划与提交键。同一分支失联按原计划找回，不能新建第二组混用。
4. **固定版本**　优先一起锁定来源。若版本只能在读取时确定，第一个分支按修订号原子确认，另一支验证并使用原版本。无法稳定重读时，可获准后一次物化共同基础数据，再分别汇总。
5. **核对结果**　本例两支实际清单均为 `snap_east_07`。更一般的多源情况须逐项对齐共享的资产修订、分区、水位和身份版本，并核实明确允许的差异。只有同名批次不足以支持比较。

**超时和漂移**　快照不符时停止合并。原快照可读就沿用，否则以新组重做所有必需分支。保留旧版及阻断依据。

**外部 Agent**　`snapshot_group_ref` 在 v1 为可选输出，不能作为 `generate_query` 的入参。双分支任务可要求必须取得组证据。没有受信分支绑定时走核准的具名流程，或仅交付可独立验证的单支结果。

<a id="attribution"></a>

## 分解的五个字段与正式报告的交接

`analytics.attribution@1` 只接收一个 `dataset_ref`。月渠道表负责列出分项。月整体控制数从 `comparison_ref` 追溯已复核的比较。两张表各有用途，不能把字段强塞进一个新对象。

### S07 怎样取得五个必填参数

| 字段 | 已核准的来源 | 收件方还要核对什么 |
| --- | --- | --- |
| `dataset_ref` | 渠道分支已采用的取数结果 | 是精确版本，符合月与渠道粒度，已通过匹配的数据检查 |
| `metric_ref` | 本次运行绑定的支付毛额指标 | 与比较记录的指标、地区和单位一致 |
| `comparison_ref` | S03 的 `analysis_ref` | 可用的计算复核，月整体与渠道表属于可比较的输入 |
| `path_ref` | 发布清单的渠道分解路径 | 属于分解用途。每笔交易只归属一个下单入口，未知入口单列 |
| `method_ref` | 该路径允许的分析方法 | 适用于金额差，禁止改成人数相加 |

### 渠道分支送出的业务对象

```json
{
  "dataset_ref": "ds_east_channel@1",
  "metric_ref": "new_paid_amount@1",
  "comparison_ref": "an_east_month@1",
  "method_ref": "additive_amount_delta@1",
  "path_ref": "new_amount_by_channel@1"
}
```

预期 App 为 150 − 260 = −110 元，小程序为 180 − 140 = +40 元，合计 −70 元，残差 0 元。`comparison_ref` 使分析服务能按授权追溯整体版本与范围。禁止把两期数字交给模型拼成未登记的比较记录。

### 另一条分解只替换三个参数

将输入换成 `ds_east_total@1`、`symmetric_product@1`、`new_amount_by_people_spend@1`，指标与比较不变。人数贡献为 (3 − 4) × 105 = −105 元，人均贡献为 (110 − 100) × 3.5 = +35 元，残差同为零。

两次调用分别取得新 `analysis_ref`，由 `quality.validate_calculation` 使用各自的方法、检查集和独立依据复核。两套解释不可再相加，也无法直接证明改版导致下降。

### 交接四　正式制稿需要的 `claims_ref`

77 组公开操作没有任何一组直接返回顶层 `claims_ref`，`visualization.render_report` 却需要可验证的论断来源。由[展示服务](../services/visualization/data-model.md#model)的受信作者流程核验获准作者或托管起草步骤提交的候选，登记 ClaimSet，关联获准分析、原文、证据位置和限制，或使用已有合格版本。缺少时只交付经核实的摘要，禁止拼接引用。正式报告、审稿和交付分别校验权限，具体状态见[稿件交接](skills.md#review)。

<a id="mutations"></a>

## 写入身份、批准与不确定结果

按目录的 `operation` 决定准入，按领域状态机决定能否重试。现有 77 个版本含 20 个 `read`、42 个 `compute`、9 个 `write` 和 6 个 `execute`。其中 14 个写入或执行版本要求 `idempotency_key`，10 个另要求 `approval_ref`。这两个维度分别核对，不能从工具动词推断。

| 操作组 | 稳定身份及额外约束 | 响应丢失时查什么 |
| --- | --- | --- |
| 监控创建、订阅、停用（3） | 预登记键、批准、预期定义或状态，按操作检查交接责任 | 原变更请求和监控、订阅或停用结果。停用不能关闭未决外部操作 |
| 记忆保存、反馈、复盘、案例候选（4） | 预登记键与用途许可，适用时比较预期母版。派生许可不授予发布权 | 原登记及实际版本，另核当前读取权限。重试不能续期 |
| `knowledge.publish_case`（1） | 独立登记发布键，核批准分项、正文摘要、受众和期限 | 原发布、批准占用与索引进度。索引失败不重建文档 |
| `processing.create_dataset@1`（1） | 四个业务字段均按原契约。由受信调用记录绑定本次保存身份 | 在加工域按登记键查保存号，再按[登记协议](service.md#registration)查 DATA-05。不能用母本引用代替本次请求 |
| ACT-04 的 6 个 `execute` | 同时校验业务请求身份、技术键、意图、批准与完整分项。按[占用协议](control.md#approval)办理 | 已建操作走 `action.get_task_status`，未建操作查原命令。任何入口重试都不能添加分项或消耗第二次批准 |

**保存入口的兼容方案**　上述保存 v1 只收 `dataset_ref`、`target_space_ref`、`access_policy_ref`、`retain_until`，拒绝额外属性。拟由受信任务在调用前把稳定步骤身份与规范化摘要登记到加工域，再把受限登记凭据作为内部调用绑定随请求交给适配器。独立 Service API 可把 `Idempotency-Key` 请求头映射到同一登记，经身份和归属校验后使用。该头属于拟议的传输绑定，不修改 v1 请求或 `CallContext`。没有可靠绑定的 [MCP 入口](mcp.md#guard)不发布此操作，直调也必须拒绝。需要纯参数自包含时另审新主版本，不在 v1 临时加字段。

**比较与重试**　领域服务按稳定业务范围、规范操作及登记键查账，校验当初锁定的主版本、授权对象和[规范化载荷](../platform/contracts/README.md#values)。同键同义请求经当前授权后取原状态，同键异义返回 `IDEMPOTENCY_CONFLICT`。批准、载荷和技术键不能互换。两个确有独立授权的保存请求即使参数相同，也不能只用参数哈希合并。去重记录覆盖最长补跑、迟到回执和对账期。记录失效后先核实实际效果，不自动重发。

**读取和计算**　`compute` 可以消耗预算、产生数据集或写入证据。没有通用的“恰好一次”保证。丢失应答先由受信端查原执行、生产代次、输出及计费，按领域重入条件处理。外部客户端缺少可查身份时交受信方核实。CP03 的重试次数和 JSON-RPC 请求号均不能充当保存键。

**状态查询**　`action.get_task_status` 的输入在 `operation_id`、`idempotency_key` 中恰选一项。按原键找到待占用命令但还没有操作时，获准者得到 `STATUS_UNAVAILABLE`。不构造成功响应所必需的 `operation_id`，也不向普通客户端暴露内部命令。操作已存在但效果未明时按[交付恢复](workflow.md#delivery)逐目标核验。

<a id="errors"></a>

## 调用失败与业务判定

一个请求可以成功完成质量检查，并得到禁止继续的结论。无论 MCP、HTTP、进程内调用或不同 Agent，正式服务端都应作出相同处置。

| 情形 | HTTP 建议 | MCP 与上游任务的处置 |
| --- | --- | --- |
| 数据类型错误 | 422，返允许披露的诊断 | 格式或协议参数错误按 JSON-RPC 处理。工具输入校验失败标为执行错误，修正后再申请 |
| 无权使用 | 403，按保密策略统一不可见响应 | 协议层验证另处理。业务拒绝以 `isError: true` 返回受控原因，不能泄漏隐藏对象 |
| 同键异内容 | 409，`IDEMPOTENCY_CONFLICT` | 停止并查原意图。改 JSON-RPC id 或换 HTTP 不会重置业务键 |
| 质量判定缺分区 | 200，`status: BLOCK` | `isError: false`，结果仍为 `BLOCK`。阻断依赖该版本的工作 |
| 证据服务不可用 | 暂时性服务故障可用 503 | 没有新质量结论。按剩余时间、预算和既有状态决定等待或停止 |
| 对外操作结果未知 | 操作契约允许时返回未决状态 | 查原 `operation_id`。状态未知不等于失败，不可再次提交 |

**工具失败**　`ToolFailure` 包含 `code`、`retryable`、`message`、`trace_id`。MCP 将获准披露的部分序列化为错误文字。失败不能填入成功结果，允许重试仍须核对原操作状态。

**两道独立检查**　`Authorize` 核对当前权限。`CheckUse` 根据质量记录、用途、对象及受众给 `ALLOW / WAIT / DENY`。`PASS / WARN / BLOCK` 是检查结果。警告仅限核准例外。长任务的 `RunWait` 由 CP03 保管，不能代替成功的业务结果。

[工具错误的版本差异](mcp.md#errors)由协议层表示。重试须先确认业务幂等性、现有运行以及剩余额度。原始上下文和诊断信息留在受信侧。

<a id="compatibility"></a>

## 变更审查、并存和退役

### 兼容性要从调用者和提供方两边看

**旧客户端要能送、新服务要能收**　对同一兼容范围，旧合法请求应仍能按原含义处理。新服务给旧客户端的结果必须满足旧的输出契约。新客户端连到旧服务也要单独验证，不能假设双向兼容。

| 变更 | 建议处理 |
| --- | --- |
| 新增选填输入 | 先让提供方兼容，再启用新消费者。旧提供方可能拒收新增字段 |
| 新增选填输出或状态值 | 现有 77 组契约顶层均拒绝额外字段。旧版须保留原投影，无法保持语义时开新主版本 |
| 结构没变，元改成分、毛额改成净额 | 即使结构仍合法，也要阻挡原样替换。确认改的是操作语义、指标或方法，分别发版 |

### 从两日比率升级到整月金额

仓库已规划两版 `analytics.trend`。此处演练从仅开放 v1 的 P0 环境升到可选 v2 的 P1 环境。旧日报必须照常运行。

| 提供方 | 消费方 | 预期结果 |
| --- | --- | --- |
| 仅有 v1 | 日比率 v1 | 正常，百分点及相对变化均需核实 |
| 仅有 v1 | 月金额 v2 | 发布前拦截，不将金额擅自转成比率 |
| v1、v2 并存 | 日比率 v1 | 按原绑定返回，旧客户端没有新必填字段 |
| v1、v2 并存 | 月金额 v2 | 金额、元、方法与跨月限制完整，计算再复核 |
| 仅有 v2 | 旧日报或其重放 | 退役审查失败，先恢复兼容 v1 路由 |

### 四次可独立审查的交付

1. **契约与样本**　`contracts/operations/analytics/trend/v2/` 放月额定义，保留 v1。生成类型、API 和工具投影。核对金额、时间和差额限制，目录暂不公开。
2. **提供方**　发布 `services/analytics/` 的新 wheel，重建实际采用它的镜像。验证样本交接和两种入口。可动态读取新投影且协议未变时，MCP 只换目录。
3. **消费方**　使 S03 的月额分支和选中的专家可达。需要托管才增加计划。先验两宿主加 HTTP，再验不经宿主的 14 次受控调用，保留缺少分解路径的负例。
4. **启用与回退**　CP08 评测，独立审核后 CP01 只开指定范围。若 v2 数值错误，停新分支，列出在途运行、依赖结果与已发稿件。旧日报维持 v1，月报需兼容修复或另建更正版本。

### 活跃运行与历史结果

- **审核与退役**　`DRAFT → IN_REVIEW → APPROVED → ACTIVE → RETIRED`。送审后内容冻结。退役阻止新绑定，等待旧任务有续跑、迁移或终止安排。`REVOKED` 立即阻止受影响的执行与复用。
- **回退**　先核对旧实现可读现有状态，建立更高代次的新绑定。既有任务依兼容性逐笔处理，不能把 v2 的金额请求直接重送 v1。已发出的消息须另查回执与补救。
- **重放**　原答复依原发布清单、业务时点、可知截止和实际快照核对。重新计算要再校验权限。补数或新定义回算另建结果，标明替代关系。原版本过期时明示可重放的限制。

**何时可以下线**　检查 Skill、模板、流程、独立客户端及进行中任务对旧版的依赖。没有未迁移的必要依赖、回退安排有效、未决操作已处理，才移除旧路由。

<a id="acceptance"></a>

## 结构校验和业务反例

12 份目录合计 20 组读、42 组计算、9 组持久写入及 6 组外部执行。校验时必须检查真实约束，尤其是含组合或条件的 Schema。对 77 份入参与结果分别验证，注入额外字段、逐项删除必填字段。先以非法日期验证 `date`，以缺时区、日期不存在和偏移超范围的时间戳验证 `date-time`。不能仅凭启用了 `format` 选项判断。

### 分辨结构与业务责任的反例

| 设计扰动 | 结构检查实测 | 执行时应有的处置 |
| --- | --- | --- |
| 把月度请求交给 v1 或金额结果加 `delta_pp` | 拒绝 | 停止该版本调用，不猜测替换字段 |
| 对关系 v1 补 `path_ref` 或模型自填快照组 | 拒绝 | 保留既有形状，由受信绑定取得依据 |
| 把维度路径填进 `analytics.attribution` | 通过字符串检查 | 由分析服务核对引用种类与分解适用性后拒绝 |
| 差额改为 +70，或把 CNY 改成 USD | 各自通过 | 领域核对算式及币种，质量服务按实际依据复算 |
| 基期 0 仍报相对增长 | v2 拒绝 | 改为空值并附限制。v1 较宽，仍须服务检查 |

**日后联调**　用同一批正反例经 HTTP、MCP 和本地受控入口调用，比较业务对象、状态、限用范围及副作用。再测分区漂移、撤权、跨协议重试及回退，不能用静态校验代替运行证据。

### 评审时的责任分配

- **领域负责人**核准操作条目、业务限制与已知答案。语义团队维护分解关系和可用路径，分析团队维护方法适用性，数据团队维护正式读取和实际快照，质量团队保有独立依据。
- **RDE 与分析师**维护 Skill 方法及反例，声明分支所需操作、用户可见输出与证据。平台团队维护选版、受限委托、审计和运行恢复。
- **接入方**证明客户端能处理所选 Schema、结构化结果、错误与中断。若客户端不支持复杂条件，使用经验证的适配方案或停止该分支，不能直接删除条件后放行。

[静态核验与独立复算](../roadmap/verification.md#engineering)列明已验证的样本范围。跨入口互操作、权限传递和故障恢复仍需在目标环境实测。

### 对照来源

- **公共契约**　[目录结构](../platform/contracts/catalog.schema.json)　·　[交换对象](../platform/contracts/protocol.schema.json)　·　[选版和调用](../platform/contracts/README.md#dispatch)　·　[结果判读](../platform/contracts/README.md#errors)
- **接入与治理**　[服务 API](../agents/host-integration.md#service-api)　·　[Skill 包](../skills/README.md#portable)　·　[华东模板](../agents/README.md#example)　·　[发布](../platform/capabilities/registry.md#registry)　·　[编排](../platform/capabilities/orchestration.md#binding)
- **跨服务依据**　[语义](../services/semantic/contracts/semantic.yaml)　·　[数据](../services/data/contracts/data.yaml)　·　[分析](../services/analytics/contracts/analytics.yaml)　·　[质量](../services/quality/contracts/quality.yaml)
- **场景**　[月报](../services/semantic/architecture.md#walkthrough)　·　[计划组](../services/semantic/capabilities/logical-plan.md#boundary)　·　[样本读取](../services/data/capabilities/dataset.md#lifecycle)　·　[日比率](../scenarios/payment.yaml)
