# 统一契约详细设计

[文档首页](../README.md) · [工程总览](README.md) · [公共对象与分派](../platform/contracts/README.md#dispatch) · [工具版本追踪](../roadmap/traceability.md) · [MCP](mcp.md) · [方法包](skills.md) · [托管工作流](workflow.md)

**设计范围**　建议以“领域操作名 ＋ 契约主版本”识别能力。例如 `analytics.trend@2`。领域团队维护参数、结果及业务含义。Service API 和 MCP 从同一来源取得结构。Skill 引用能力，教 Agent 判断何时使用、何时停止。

> **v0.4 修订**　本篇已按[v0.4 修订决议](../architecture/revision-v0.4.md)改写。引用字段按四类声明，编译检查以 `refs` 为依据（[R1–R4](../architecture/revision-v0.4.md#closure)、[E5](../architecture/revision-v0.4.md#engineering)）。工具分自主与托管两种模式，长操作用挂起结果（[M1–M4](../architecture/revision-v0.4.md#modes)）。错误码、幂等与弃用按[公共协议的补充](../architecture/revision-v0.4.md#protocol)执行。CP01 出现首个生产激活记录之前，各工具的 v1 可以就地修订。

[唯一来源](#source) · [目录与移交](#layout) · [三种投影](#projection) · [引用绑定](#bindings) · [版本选择](#selection) · [14 次调用](#month) · [计划示例](#query-example) · [分解路径](#path) · [正式样本](#sample) · [共同快照](#snapshot) · [分解与制稿](#attribution) · [写入身份](#mutations) · [错误语义](#errors) · [兼容矩阵](#compatibility) · [验收](#acceptance)

<a id="source"></a>

## 操作身份与唯一来源

| 问题 | 由谁决定 | 华东新客月报中的答案 |
| --- | --- | --- |
| 操作接收和返回什么 | 分析服务 | `analytics.trend` v2 接两个月窗，金额返回 `delta_minor` 与 `currency` |
| 业务数字怎么算 | 语义、数据和分析各自负责 | 全企业首付月、支付时收货地、整月毛额及比较方法各有版本 |
| 为什么选这项操作 | RDE 维护的通用 Skill，企业变体由 FDE 在领域包中维护 | 先取同口径月表，核对后比较。需要解释才分解，缺证据就停 |
| 这次谁可以用 | 平台与领域服务 | 只允许核准的华东汇总，结果通过检查后用于内部复盘 |

[目录规范 v0.2](../platform/contracts/catalog.schema.json)规定每份目录有 `service`、`error_catalog`、`events` 和 `tools[]`。每个工具除身份、输入输出、例子和领域错误外，必填 `mode`、`execution` 和 `refs`，可选 `revision`。十二份领域目录共 76 个领域工具、77 组领域契约。平台目录 `docs/platform/contracts/platform.yaml` 另有 5 个平台工具，不计入前者。SDK 模型和操作文档都从此处取得定义。示例中 `analytics.trend@2` 表示主版本 2，与 `new_paid_amount@1` 这样的业务定义版本分开解析。实际 MCP 工具名不附加主版本。

先从 `docs/services/analytics/contracts/analytics.yaml` 的 `tools[]` 中找出名称为 `analytics.trend`、版本为整数 2 的项目。这份已存在的操作条目可以直接作为契约来源。设计阶段的真源就是 `docs/services/<domain>/contracts/*.yaml` 与 `docs/platform/contracts/`。建仓时按[移交程序](#layout)一次性迁到 `contracts/`，迁移后文档目录只保留说明。

### 既有操作的内容

以下为字段节选，省略 Schema 的属性与条件分支。本例使用 JSON Schema Draft 2020-12。完整约束以[分析服务原始契约](../services/analytics/contracts/analytics.yaml)为准，`refs` 的取值在此为示意。目录外层另有 `service: analytics`、`error_catalog` 和 `events`。

```yaml
name: analytics.trend
version: 2
phase: P1
operation: compute
mode: autonomous
execution: sync
module: ANA-03
description: 比较两个日历窗口，按比率、金额、计数互斥返回变化单位。comparison 为 NONE 时做单期汇总
refs:
  dataset_ref: {class: result, source: data.query}
  metric_ref: {class: definition, source: metric}
inputSchema:
  type: object
  additionalProperties: false
  required: [dataset_ref, metric_ref, measure_kind, period,
             current_window, time_zone]
  # 两期比较另必填 baseline_window，单期汇总另必填 method_ref
```

| 契约部分 | 要固定的内容 | 哪里验证 |
| --- | --- | --- |
| 身份与分类 | 名称、主版本、阶段、读算写执行类型、主责模块 | 目录结构、联合唯一性、服务前缀、模块归属 |
| `inputSchema` | 必填字段、类型、窗口结构、日期格式、禁止额外字段 | 接入层和提供方，明确启用格式检查 |
| `outputSchema` | 比率、金额、计数的互斥字段、单位、空值与限制 | 提供方出站及消费方入站都要检查 |
| `mode`、`execution` | 自主或托管，同步或可挂起 | 发现投影、分派入口和任务记录。见[字段投影](#projection) |
| `refs` | 每个引用类输入字段的类别与来源，可为空对象 | 契约检查和流程编译。见[引用绑定](#bindings) |
| `revision` | 同一主版本内的兼容修订序号，缺省为 1 | 发布清单与[兼容矩阵](#compatibility) |
| `example`、`errors` | 相配的请求与正常结果。`errors` 只列领域码，可为空数组 | 两入口使用同一组测试。平台通用码对所有工具隐含适用，见[错误语义](#errors) |

### 一份结构还要配哪些业务条件

**例如 400 元到 330 元**　`delta_minor` 写成 +7000 仍是合法数字。服务必须验证差额为当期减基期，质量服务再独立复算。日期格式正确也不能证明窗口为完整自然月。

建议每个版本另有配套的 `semantics.md` 和验收案例，写清楚输入粒度、前提、单位、计算、限制与副作用。指标和方法只引用其负责域的正式版本。既有目录禁止额外键，路由、权限、方法及部署配置分别绑定。

<a id="layout"></a>

## 拟议目录与一次性移交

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
│   ├── platform.yaml                 五个平台工具的目录
│   ├── tasks/                        平台工具的语义说明与样例
│   └── control/                      受信内部命令
├── errors/                           通用码登记与各域 error_catalog
├── projections/                      协议映射规则
├── compute/                          算子、类型和 IR
└── events/                           提供者、事件种类与版本
```

### 建仓时一次性移交

设计阶段的契约真源是 `docs/services/<domain>/contracts/*.yaml` 与 `docs/platform/contracts/`（[E4](../architecture/revision-v0.4.md#engineering)）。创建产品仓库时把十二份领域目录和平台目录一次迁完，不设新旧并行期。迁移之前，所有文档和变更矩阵里的 `contracts/...` 路径都表示迁移后的目标位置。

1. 以 `name + version` 建立来源清单，记原修订、所有者和目标路径。展开 YAML 共用别名。保留名称、主版本、修订、阶段、操作类别、`mode`、`execution`、`refs`、主责、描述、输入输出、例子和错误。目录顶层的 `error_catalog` 落到 `contracts/errors/`，`events` 落到 `contracts/events/`。
2. 对候选条目在内存中组回目录 v0.2 的形状，用原目录 Schema 验证，并跑一遍[修订后的核对](../architecture/revision-v0.4.md#checks)。比较规范化内容、正反例、字段限制、单位及错误。对象键可排序，具有顺序的数组须保留。
3. 在同一次合并更新 `docs/migration/contract-owners.yaml`，把全部条目的唯一来源切到 `contracts/`。文档目录的原位置只保留说明、生成视图或链接，不再可编辑。CI 对来源重复或缺失即失败。
4. 生成 API 说明、MCP 投影、类型、可见依赖索引与测试数据。由制品库保存确切修订。

**文件定位**　`semantics.md` 解释前提与边界，不能另定字段。指标、方法、映射及政策的业务内容由权威领域维护，发布只绑定其精确版本。

`contracts/operations/<domain>/<operation>/vN/operation.yaml` 保存一个操作主版本的完整定义。`contracts/internal/data/{physical-plan,sample-read,snapshot-group,dataset-registration}/v1/` 按数据服务的提供方接口拆分。`contracts/events/<producer>/<event-type>/vN/` 管跨进程事件。平台的 `platform.yaml` 与 `tasks/` 保存五个平台工具，`control/` 管私有命令。领域操作集合不因此增加。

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
  "measure_kind": "amount", "baseline_minor": 40000, "current_minor": 33000,
  "delta_minor": -7000, "currency": "CNY", "relative_change": -0.175,
  "limitations": ["CALENDAR_MONTH_TOTALS_31_VS_30_DAYS"],
  "evidence_refs": ["ds_east_total@1", "snap_east_07"]
}
```

**共同执行位置**　`hi-api` 依核准路由转交分析服务的 `public` 入口。`hi-mcp` 只做协议转换，把请求交给 `hi-api` 的同一入口流水线，不能把工具名拼成任意网址。示例取自托管运行，所以带 `run_id`。直调不建运行，输出省略 `run_id`，由 CP07 的调用记录和服务端生成的 `call_id` 关联。验收核对业务字段与效果。

**托管步骤**　编译器将计划中的业务字段映射到相同输入，私有执行入口使用相同的业务校验和结果结构。身份、租约与步号由受信层补入。参考[进程间调用](service.md#calls)和[MCP 封装](mcp.md#call)。

- **OpenAPI 3.1**　`analytics_trend_v2` 为建议的唯一 `operationId`。`inputSchema` 对应 `requestBody` 的 JSON 结构，`outputSchema` 对应 200 回应的 JSON 结构。错误另列。
- **MCP**　按授权取 `name`、`description` 和支持的输入输出 Schema。若宿主只支持文字，传同结构的 JSON 字符串并完整校验。不得从叙述句还原正式数字。
- **Skill**　由依赖索引反查所需版本、条件分支及读取字段。修改字段或语义时列出受影响的 Skill、流程与独立客户端，逐一回放。未声明的隐性依赖以任务评测和调用记录排查。

### 目录 v0.2 的字段怎样投影

| 目录字段 | Service API | MCP | 托管步骤 |
| --- | --- | --- | --- |
| `mode` | `autonomous` 生成公开路由。`managed` 只生成受信内部路由，不进入对外 OpenAPI | `autonomous` 且获准才进入 `tools/list`。`managed` 不向工具发现暴露，直接 `tools/call` 按 `ACCESS_DENIED` 拒绝 | 两种模式都可以被已编译的受信步骤调用 |
| `execution` | `sync` 在期限内返回 200 与结果，或返回错误。`async_capable` 可返回 202 与挂起结果 | 输出结构投影为“领域结果或挂起结果”二选一。挂起时 `isError` 为 false | CP03 记步骤等待，不另建任务 |
| `refs` | 不改变请求结构。公开部分写入 OpenAPI 扩展 `x-hi-refs`，供客户端和编译器读取 | 公开部分写入工具定义的 `_meta`。客户端不读也不影响服务端校验 | 编译器据此检查每个引用的来源，见[引用绑定](#bindings) |
| `revision` | OpenAPI 扩展 `x-hi-revision`，响应头 `Hi-Contract-Revision` | 工具 `_meta`。工具名不带主版本和修订 | 发布清单固定精确修订 |
| `error_catalog` | 通用码按[逐码映射](#errors)。领域码统一为 422，正文带 `code` | `isError: true`，`ToolFailure.code` 为通用码或领域码 | 记为步骤失败原因，由流程的失败处理决定 |
| `events` | 不生成路由 | 不生成工具 | 生成 `contracts/events/` 条目与消费方类型，经 CP04 投递 |

`authorization` 类引用只出现在 `managed` 工具，所以不会出现在公开路由和 `tools/list` 的输入结构里。`context` 类字段保留在结构中，由服务端从受信上下文取得或核对。

### 长操作的挂起结果

**按绑定生成对外结构。** 领域目录只保存最终业务输出。M0 及未启用挂起的绑定只发布该结构。M1 起，只有原工具允许挂起、CP03 可用、调用方能查询和取消、宿主能识别两种结果时才开放异步路径。HTTP 同步成功用 200，挂起用 202 和 [`PendingResult`](../platform/contracts/README.md#platform-tools)。MCP 在 `outputSchema` 的对象根下用 `oneOf` 包含原业务输出与同一公共挂起结构，解析本地定义引用后发布。两分支不得重叠。`platform.submit_task` 本身同步返回流程受理回执，业务状态为 `PENDING` 时也按自己的结构校验。

工具声明 `execution: async_capable` 时，可以不返回领域结果，改为返回公共的挂起结果（[M3](../architecture/revision-v0.4.md#modes)）。

```json
{"schema_version": 1, "status": "PENDING", "task_ref": "task_east_channel_01", "poll_after": "2026-07-08T09:03:00+08:00"}
```

调用方用 `platform.get_task` 查询状态、等待原因和结果引用。终态结果仍按该工具的 `outputSchema` 校验，出错时仍是同一套错误码。仅[同次请求的合法重试](../platform/contracts/README.md#platform-tools)复用 `task_ref`。声明为 `sync` 的工具必须在期限内返回结果或错误，不能返回挂起。P0 的任务记录只覆盖单个操作，不含多步流程。

### 五个平台工具

平台工具与领域工具用同一目录格式、同一生成器和同一入口流水线，`service` 为 `platform`，定义在[平台目录](../platform/contracts/platform.yaml)，说明见[平台工具](../platform/contracts/README.md#platform-tools)。它们不计入 76 个领域工具。

| 工具 | 操作 | 阶段 | HTTP 建议路由 | 背后的控制端口 |
| --- | --- | --- | --- | --- |
| `platform.list_refs` | read | P0 | `POST /api/platform/v1/list_refs` | CP01 `ListRefs` |
| `platform.get_task` | read | P0 | `POST /api/platform/v1/get_task` | CP03 `GetRun` |
| `platform.cancel_task` | write | P0 | `POST /api/platform/v1/cancel_task` | CP03 `RequestCancel` |
| `platform.submit_task` | write | P1 | `POST /api/platform/v1/submit_task` | CP03 `StartRun` |
| 领域工具返回挂起结果 | | P0 | 不另设路由 | CP03 `OpenOperation`，由领域入口调用 |
| `platform.resolve_task` | write | P1 | `POST /api/platform/v1/resolve_task` | CP03 `ResumeRun` |

三个写入工具必带 `idempotency_key`。`platform.cancel_task` 只请求取消，已发生的外部动作不随之撤销。`platform.resolve_task` 为等待中的任务补充澄清、选择或人工处置结论，不能用来提供批准。宿主想触发对外动作时，用 `platform.submit_task` 提交已登记的具名流程，不直接调用执行工具。

`SKILL.md` 保留自然语言判断。`manifest.yaml` 中的 `expects` 描述方法消费哪些结果键。v1 无 `method_ref` 时，从经核准的方法绑定取得相应依据。见[完整 S03 清单](skills.md#manifest)。

<a id="bindings"></a>

## 跨操作引用按业务角色绑定

把上一步与下一步的同名字段直接连接，可能既通过 JSON Schema，又把错误对象交给服务。契约里凡以 `_ref`、`_refs`、`_id`、`_ids` 结尾的输入字段，都在工具的 `refs` 中声明**类别和来源**。这是编译检查的唯一机器依据（[R1](../architecture/revision-v0.4.md#closure)、[E5](../architecture/revision-v0.4.md#engineering)）。没有声明或来源不存在时，契约检查失败。按[原始契约](../platform/contracts/README.md#contracts)解释字段。操作的 `semantics.md` 和已审[流程绑定](workflow.md#compiler)只补充可用分支、取值路径、关联要求和缺项处理，不能另立来源。不给传输对象加类型标签或平台私有字段。

| 类别 | `source` 的写法 | 契约检查 | 谁能填写 |
| --- | --- | --- | --- |
| `result` | 产生它的公开工具名，多个用逗号分隔。来源输出字段与本字段不同名时写 `工具名#字段`。或 `inline:<字段>`、[列明的公共结果与受信步骤](../platform/contracts/README.md#ref-classes) | 来源工具的输出确实返回该字段，写了 `#字段` 时核对所指字段。唯一来源不能是工具自身。内联字段存在且与引用互斥 | 调用方传上游输出，或首次提交内联内容由服务端登记 |
| `definition` | 登记类别 | 类别已在 CP01 登记，所属服务的数据模型有对应版本对象。业务选择按 [CP01 的受限规则](../platform/capabilities/registry.md#discoverability)解析 | 调用方用 `platform.list_refs` 按类别选获准版本 |
| `authorization` | 受信步骤 | 所在工具的 `mode` 必为 `managed` | 只有托管运行中的受信步骤。模型和宿主不能填写 |
| `context` | 受信上下文 | 不要求上游步骤 | 服务端取得或核对 |

**角色化字段与重放。** 字段名表示角色时，来源要指到实际输出字段。例如 `analytics.retention.cohort_dataset_ref` 写 `data.query#dataset_ref`，`visualization.create_table.totals_source_ref` 写 `analytics.trend#analysis_ref`。重放类自引用也用同一写法，例如 `rule.evaluate.original_evaluation_ref` 写 `rule.evaluate#evaluation_ref`。重放专用字段必须在正常分支禁传，并从此前一次合格调用的输出绑定。首次调用若依赖本次输出，编译失败。完整规则见[引用类别](../platform/contracts/README.md#ref-classes)。

下表是几处同名或近似字段最容易接错的地方。`refs` 管来源，服务端仍要核对业务前提。

| 消费字段 | 受信来源与前提 | 应拒绝的连接 |
| --- | --- | --- |
| `analytics.attribution.comparison_ref` | 已通过复核的 `analytics.trend.analysis_ref`，重验度量、期间和样本关系 | `decision.compare_strategies.comparison_ref` 是方案比较，哪怕同为字符串也不可用 |
| `analytics.attribution.path_ref` | `result` 类，来源 `semantic.get_metric_relationship`。取[分解关系](#path)中匹配指标、角色和方法的精确路径 | `semantic.resolve_dimension.path_ref` 只证明维度角色，来源声明不符。关系的 `target_refs` 不是路径 |
| `quality.validate_calculation` 的对象和 `method_ref` | 输入在 `analysis_ref`、`dataset_ref` 中恰选一项。日比率 v1 由方法绑定提供 `rate_difference@1`。月比较 v2 再与结果核对 | 禁止从 `evidence_refs[0]` 猜方法或同时传两项。结果 `target` 可描述多个关联对象，不可整体回填请求 |
| `visualization.render_report.claims_ref` | `result` 类，来源 `inline:claims`。首次提交内联 `claims`，VIS-04 核验后登记并返回 `claims_ref`。报告分支还需 `component_refs` | 表格的 `manifest_ref` 不是论断。`claims` 与 `claims_ref` 不能同时出现。诊断分支的入参只用未通过的质量结论 `quality_ref` 替代两项，输出返回 `diagnostic_ref`，禁止把诊断标成正式报告 |
| `quality.verify_evidence.claim_manifest_ref` | `result` 类，来源 `visualization.render_report`。本次冻结的报告或正文位置清单，连同对应 `artifact_ref` 和 `audience_ref` | 不能用 `claims_ref`、组件清单、导出文件的原稿清单或另一版正文代替 |
| `rule.match`、`rule.evaluate`、`rule.calculate_score` 的 `facts_ref` | `result` 类，来源 `inline:fact_bindings`。RUL-03 核验绑定后登记事实包并返回 `facts_ref`，后续调用直接传引用 | 内联与引用同时出现。用模型生成的标识补齐。监控的检测结果只能作为事实包内容进入，不能直接当裁决 |
| `decision.simulate`、`decision.optimize` 的 `problem_ref` | `result` 类，来源 `inline:problem`。DEC-01 登记问题版本并返回 `problem_ref` | 把另一问题版本的引用接到本次候选。约束集只取规则服务产出的 `constraint_set_ref`，决策不另建约束 |
| `analytics.hypothesis_test`、`analytics.regression`、`analytics.causal_inference` 的 `study_ref` | `result` 类，来源 `inline:study`。ANA-01 登记研究设计并返回 `study_ref` | 用相关分析的结果引用冒充研究设计 |
| `action.trigger_workflow.choice_ref` | 由 [DEC-06](../services/decision/capabilities/decision-record.md#boundary) 登记的业务选择，可追溯到 `decision.compare_strategies` 返回的 `decision_ref`。`definition` 类引用，登记类别 `decision.choice`。由 DEC-06 经管理接口 `RegisterChoice` 登记，托管流程内由 `platform.resolve_task` 的 `SELECTION` 驱动受信步骤调用该接口 | `decision.optimize` 的 `search_ref` 只是搜索证据。`decision_ref` 只是建议。两者都不能直接提交执行 |
| 执行工具的 `intent_ref`、`approval_ref` | `authorization` 类。交付意图由受信步骤经 ACT-02 的内部接口 `RegisterIntent` 登记，批准在流程等待后经企业审批系统取得 | 宿主或模型自填。用 `platform.resolve_task` 提供批准 |
| `action.trigger_workflow.evaluation_ref` | C14 的 `OFFICIAL` 裁决，核对主体、事实、目标版本和有效期。C12 另查批准 | C06 同为 `DECIDED` 且满足约束，模式为 `SIMULATE`，不能据此执行 |
| `memory.track_outcome.receipt_refs` | 逐项收集经 ACT-05 核实的 `receipt_ref`，关联操作和实际生效范围 | `ACCEPTED` 不能证明生效。缺分项时只记录能证实的范围，不能替整批结案 |
| `memory.save_verified_case.review_ref` | C19 的复盘 `outcome_ref` 经 C20 核准派生，另验 `verification_ref` 和脱敏摘要 | `analytics.text_topics.review_ref` 是主题复核。保存成功仍是候选，不能当作 `knowledge.publish_case` 的批准 |

**编译时**　以 `refs` 为依据，逐分支检查每个引用输入，包括嵌套对象与数组中的每项，各有一个确定来源。`result` 要求上游产出、可核验的已登记输入、合法内联或明确声明的受信来源。跨运行输入必须能追溯到允许的生产字段。`PendingResult` 只满足任务引用，`get_task` 成功后才按原工具的输出解析 `result.content`。`definition` 类要求登记类别存在，静态依赖固定精确版本，允许运行时选择的参数限定类别和范围，在使用前锁定具体版本。`authorization` 类只能出现在 `managed` 工具，并由受信步骤的产出提供。`context` 类不要求上游步骤。可选字段、空值、数组元素、条件必填和分支互斥按对应路径判断。某个字段只在成功分支出现时，要有分支守卫或明确的缺项出口。不能递归用本操作的响应满足自己的前置。内联登记是例外，它在本次调用内由服务端完成。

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

`arguments` 只能接收所选操作声明的参数。禁止加入平台选版提示、凭证或“已经批准”的断言。`approval_ref`、`intent_ref` 等 `authorization` 类字段只出现在 `managed` 工具，由受信步骤填写并由权威核实，模型和宿主不能填写。`expected_target_version` 约束目标版本。两者均不能覆盖平台选版。MCP 协议日期、宿主安装版本与操作主版本独立选择。两种协议的身份及会话处理见[协议矩阵](mcp.md#protocol)。本节 `release_ref` 表示评测环境具体组合，环境切换仍遵守[候选、评测、生效、运行四类记录](README.md#release)。

<a id="month"></a>

## 华东新客月报的 14 次调用

沿用[整月支付样本](service.md#month)。假设全企业首次支付月、支付时收货大区、统计范围及用途已确认，使用 `run_east_07` 走一次内部复盘。S01、S03、S07 各自负责编排取数、比较、解释的方法。表中 8 个操作名、14 次调用覆盖完整的两条分析路径。检查权限、读取样本、登记记录、制稿和外发不计入该数。

| 步号与操作 | 输入或精确差异 | 必须保留的事实 |
| --- | --- | --- |
| 01 [`semantic.get_metric_relationship@1`](../roadmap/traceability.md#semantic.get_metric_relationship-v1) | `{"metric_ref": "new_paid_amount@1", "relation_types": ["decomposition"]}` | 确认可分解关系，取得两条分解的 `path_ref` |
| 02 [`semantic.generate_query@1`](../roadmap/traceability.md#semantic.generate_query-v1) | [月整体计划的完整请求](#query-example) | 月整体计划 q_east_total |
| 03 [`semantic.generate_query@1`](../roadmap/traceability.md#semantic.generate_query-v1) | 只将整体请求的 `group_by` 换成 `["paid_month@1", "order_channel@1"]` | 月渠道计划 q_east_channel |
| 04 [`data.query@1`](../roadmap/traceability.md#data.query-v1) | `{"query_ref": "q_east_total"}` | 月整体 ds_east_total@1 |
| 05 [`data.query@1`](../roadmap/traceability.md#data.query-v1) | `{"query_ref": "q_east_channel"}` | 月渠道 ds_east_channel@1 |
| 06 [`quality.check_readiness@1`](../roadmap/traceability.md#quality.check_readiness-v1) | `{"snapshot_ref": "snap_east_07", "time_zone": "Asia/Shanghai", "window_ref": "east_may_june@1", "requirement_ref": "east_source@1"}` | 示例假设同一项检查可覆盖共同来源 |
| 07 [`quality.validate_dataset@1`](../roadmap/traceability.md#quality.validate_dataset-v1) | `{"dataset_ref": "ds_east_total@1", "requirement_ref": "east_total_keys@1", "expected_grain": ["paid_month"], "controls_refs": ["ctrl_east_total@1"]}` | 两个唯一月键与独立总额 |
| 08 [`quality.validate_dataset@1`](../roadmap/traceability.md#quality.validate_dataset-v1) | `{"dataset_ref": "ds_east_channel@1", "requirement_ref": "east_channel_keys@1", "expected_grain": ["paid_month", "order_channel"], "controls_refs": ["ctrl_east_channel@1"]}` | 两个月 × 两个渠道的四组键与独立分项控制量 |
| 09 [`analytics.trend@2`](../roadmap/traceability.md#analytics.trend-v2) | [月金额入参](#projection) | 整体差额 −70 元，取得 an_east_month@1 |
| 10 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_month@1", "requirement_ref": "east_change@1", "method_ref": "amount_difference@1", "basis_refs": ["ds_east_total@1", "ctrl_east_total@1"]}` | 核对差额、降幅、范围与币种 |
| 11 [`analytics.attribution@1`](../roadmap/traceability.md#analytics.attribution-v1) | `{"dataset_ref": "ds_east_total@1", "metric_ref": "new_paid_amount@1", "comparison_ref": "an_east_month@1", "method_ref": "symmetric_product@1", "path_ref": "new_amount_by_people_spend@1"}` | 按人数和人均解释 |
| 12 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_people@1", "requirement_ref": "east_people_check@1", "method_ref": "symmetric_product@1", "basis_refs": ["ds_east_total@1", "an_east_month@1", "ctrl_east_people@1"]}` | 核对 −105 元与 +35 元 |
| 13 [`analytics.attribution@1`](../roadmap/traceability.md#analytics.attribution-v1) | [渠道分解入参](#attribution) | 按下单入口解释 |
| 14 [`quality.validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1) | `{"analysis_ref": "an_east_channel@1", "requirement_ref": "east_channel_check@1", "method_ref": "additive_amount_delta@1", "basis_refs": ["ds_east_channel@1", "an_east_month@1", "ctrl_east_channel@1", "ds_east_total@1"]}` | 核对 −110 元与 +40 元，残差 0 元 |

步骤 06 以一份就绪检查能覆盖两支实际来源为前提。`quality.check_readiness` 的 `snapshot_ref` 是单个引用。本例两支同为 `snap_east_07`，且同一检查要求覆盖两支。若两支来源范围不同，追加相应检查。两支数据都须满足[正式样本要求](#sample)和[共同快照证明](#snapshot)。步骤 11、13 的 `path_ref` 取自步骤 01 的输出。步骤 02、03 返回的 `query_ref` 由数据服务 DATA-02 签发，语义服务只转交。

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

v0.3 的 `path_ref` 没有公开生产者。首个生产激活之前 v1 可以就地修订，`semantic.get_metric_relationship@1` 现在在分解关系中补充返回 `path_ref`（[R2、R4](../architecture/revision-v0.4.md#closure)）。语义域发布具名分解路径，分析域发布允许的方法。S07 选业务角度，从关系查询的输出取回确切引用。`analytics.attribution` 的 `refs` 把 `path_ref` 声明为来自该工具的 `result` 类引用。

### 同名字段仍要按来源区分

`semantic.get_metric_relationship@1` 的 `relations[]` 原有 `kind`、`target_refs`、`grain`、`prerequisites`、`limitations`，修订后分解类关系增加 `path_ref`。不能把第一个目标当作路径。`semantic.resolve_dimension` 也有 `path_ref`，它指的是角色路径，例如支付到收货地，不能拿来解释金额变化。两者同名，`refs` 的来源声明不同，编译检查和分析服务都会拒绝错接。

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
2. **调用时解析**　外部宿主从关系查询的输出取得获准选项与精确引用，或委托平台执行。分析服务以内部 `ReadBinding` 或核准副本核实路径，再以本域记录和数据证据重验比较、样本及方法。即使提交的字符串合法，也不能自由替换。
3. **不确定就停止**　没有匹配、出现多解、条件欠缺或路径已撤销时，只保留独立合格的比较。禁止从别名、清单序号或模型臆测路径。

**首个生产激活之后**　再改关系查询的输出就按[兼容规则](#compatibility)处理。新增可选输出字段记入 `revision`。删除字段或改变语义才开新主版本。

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
| `path_ref` | 关系查询返回的渠道分解路径 | 属于分解用途。每笔交易只归属一个下单入口，未知入口单列 |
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

`visualization.render_report` 需要可验证的论断来源，v0.3 却没有任何公开操作产生 `claims_ref`。按[R2](../architecture/revision-v0.4.md#closure)改为内联登记。调用方首次在 `claims` 字段提交论断内容。[展示服务](../services/visualization/data-model.md#model)的 VIS-04 核验每条论断关联的获准分析、原文、证据位置和限制，登记论断集，并在输出返回 `claims_ref` 与 `claim_manifest_ref`。已有合格版本时直接传 `claims_ref`。`claims` 与 `claims_ref` 互斥，同时出现按 `INVALID_ARGUMENT` 拒绝。目录里写作 `claims_ref: {class: result, source: "inline:claims"}`。核验未通过时只交付经核实的摘要，禁止拼接引用。正式报告、审稿和交付分别校验权限，具体状态见[稿件交接](skills.md#review)。

同样的做法用于其余三个缺生产者的结果引用。

| 引用 | 接受内联内容的工具 | 内联字段与登记方 |
| --- | --- | --- |
| `facts_ref` | `rule.match`、`rule.evaluate`、`rule.calculate_score` | `fact_bindings`，RUL-03 登记事实包 |
| `problem_ref` | `decision.simulate`、`decision.optimize` | `problem`，DEC-01 登记问题版本 |
| `study_ref` | `analytics.hypothesis_test`、`analytics.regression`、`analytics.causal_inference` | `study`，ANA-01 登记研究设计 |

内联登记属于落库的计算。服务端按规范化内容摘要去重，同一内容重复提交返回原引用，不声明 `IDEMPOTENCY_CONFLICT`。登记只证明内容已校验并有了版本，不授予读取权或使用许可。

<a id="mutations"></a>

## 写入身份、批准与不确定结果

按目录的 `operation` 和 `mode` 决定准入，按领域状态机决定能否重试。77 组领域契约含 20 个 `read`、42 个 `compute`、9 个 `write` 和 6 个 `execute`。全部 15 个写入或执行版本，加上平台目录的 3 个写入工具，输入必填 `idempotency_key`（[P6](../architecture/revision-v0.4.md#protocol)）。`approval_ref`、`intent_ref` 等 `authorization` 类字段只出现在 `managed` 工具，具体哪些工具需要以各目录的 `refs` 为准。这几个维度分别核对，不能从工具动词推断。

| 操作类别 | 模式 | 准入要点 |
| --- | --- | --- |
| `read`、`compute` | `autonomous` | 服务端仍逐次鉴权，并在消费入口核验质量使用许可 |
| `write`，只写调用者本人范围 | `autonomous` | 必带 `idempotency_key`。留存许可由服务端按策略判定，不要求调用方提供 `permit_ref` |
| `write`，影响共享对象 | `managed` | 创建监控、订阅、发布案例、保存共享数据集、登记共享案例候选。只能由托管任务中的受信步骤调用 |
| `execute` | `managed` | 全部对外动作。`action.get_task_status` 为只读，保持 `autonomous` |

自主模式下只装 Skill 的宿主做到草稿为止。想触发共享写入或对外动作，提交对应的具名流程。下表按工具组列出稳定身份。各工具的确切模式以目录为准。

| 操作组 | 稳定身份及额外约束 | 响应丢失时查什么 |
| --- | --- | --- |
| 监控创建、订阅、停用（3） | `idempotency_key`、批准、预期定义或状态，按操作检查交接责任。影响共享对象，走托管流程 | 原变更请求和监控、订阅或停用结果。停用不能关闭未决外部操作 |
| 记忆保存、反馈、复盘、案例候选（4） | `idempotency_key`。只写本人范围时留存许可由服务端判定。登记共享案例候选走托管流程。适用时比较预期母版。派生许可不授予发布权 | 原登记及实际版本，另核当前读取权限。重试不能续期 |
| `knowledge.publish_case`（1） | `idempotency_key`，核批准分项、正文摘要、受众和期限。走托管流程 | 原发布、批准占用与索引进度。索引失败不重建文档 |
| `processing.create_dataset@1`（1） | `idempotency_key` 与四个业务字段。保存到共享空间走托管流程 | 在加工域按幂等键查保存号，再按[登记协议](service.md#registration)查 DATA-05。不能用母本引用代替本次请求 |
| ACT-04 的 6 个 `execute` | 同时校验业务请求身份、`idempotency_key`、`intent_ref`、批准与完整分项。按[占用协议](control.md#approval)办理 | 已建操作走 `action.get_task_status`，未建操作查原命令。任何入口重试都不能添加分项或消耗第二次批准 |
| 平台的取消、提交、处置（3） | `idempotency_key`、任务引用和预期状态。`platform.resolve_task` 不接收批准 | 用 `platform.get_task` 查原任务。同键重试返回原受理结果 |

**保存入口不再特殊处理**　v0.3 的 `processing.create_dataset@1` 没有幂等字段，只能靠受信登记凭据或 `Idempotency-Key` 请求头绕行，MCP 入口因此不发布它。首个生产激活之前 v1 可以就地修订（[R4](../architecture/revision-v0.4.md#closure)）。现在输入直接必填 `idempotency_key`，与 `dataset_ref`、`target_space_ref`、`access_policy_ref`、`retain_until` 一起构成请求。HTTP 与 MCP 两个投影都把它放在业务参数里，不再用请求头或内部登记凭据表达业务幂等。工具能否被宿主发现只取决于 `mode` 和授权，与入口种类无关。首个生产激活之后要改必填字段，按[兼容规则](#compatibility)开新主版本。

**比较与重试**　幂等键的作用域是租户、主体、工具名和主版本。领域服务按稳定业务范围、规范操作及登记键查账，校验当初锁定的主版本、授权对象和[规范化载荷](../platform/contracts/README.md#values)。同键同义请求经当前授权后取原状态，同键异义返回 `IDEMPOTENCY_CONFLICT`。批准、载荷和技术键不能互换。两个确有独立授权的保存请求即使参数相同，也不能只用参数哈希合并。去重记录覆盖最长补跑、迟到回执和对账期。记录失效后先核实实际效果，不自动重发。

**读取和计算**　`compute` 可以消耗预算、产生数据集或写入证据。没有通用的“恰好一次”保证。落库的 `compute` 按规范化输入摘要去重，不声明 `IDEMPOTENCY_CONFLICT`。丢失应答先由受信端查原执行、生产代次、输出及计费，按领域重入条件处理。外部客户端缺少可查身份时交受信方核实。CP03 的重试次数和 JSON-RPC 请求号均不能充当保存键。

**状态查询**　`action.get_task_status` 的输入在 `operation_id`、`idempotency_key` 中恰选一项。按原键找到待占用命令但还没有操作时，获准者得到 `STATUS_UNAVAILABLE`。不构造成功响应所必需的 `operation_id`，也不向普通客户端暴露内部命令。操作已存在但效果未明时按[交付恢复](workflow.md#delivery)逐目标核验。

<a id="errors"></a>

## 调用失败与业务判定

一个请求可以成功完成质量检查，并得到禁止继续的结论。无论 MCP、HTTP、进程内调用或不同 Agent，正式服务端都应作出相同处置。

### 平台通用码逐码映射

通用码对所有工具隐含适用，工具的 `errors` 不再重复列出（[P1](../architecture/revision-v0.4.md#protocol)）。MCP 一列中，除特别说明外都以 `isError: true` 返回受控的 `ToolFailure`。

| 通用码 | HTTP 建议 | MCP 与上游任务的处置 |
| --- | --- | --- |
| `ACCESS_DENIED` | 403。无权、已撤销、不存在或不可公开区分都用它，不用 404 暴露对象是否存在。未通过认证由协议层返回 401 | 返回受控原因，不能泄漏隐藏对象。不重试 |
| `INVALID_ARGUMENT` | 422，返回允许披露的诊断 | 格式或协议参数错误按 JSON-RPC 处理。工具输入校验失败标为执行错误，修正后再申请 |
| `CONTRACT_MISMATCH` | 422 | 引用的版本、类别或来源与本操作要求不符。换成相符的引用，原请求不重试 |
| `REFERENCE_EXPIRED` | 410 | 重新取得引用。鉴权未通过时只返回 `ACCESS_DENIED`，不透露是否过期 |
| `REFERENCE_UNAVAILABLE` | 503，带 `Retry-After` | 对象暂不可读。可稍后用同一请求重试 |
| `QUALITY_BLOCKED` | 409 | 消费入口的使用许可未通过。停止依赖该对象的步骤。托管流程在仍可补检时转入等待 |
| `VERSION_CONFLICT` | 409 | 条件写的预期版本不符。重读当前版本，由调用方决定是否再提交 |
| `IDEMPOTENCY_CONFLICT` | 409 | 同键异内容。停止并查原意图。改 JSON-RPC id 或换 HTTP 不会重置业务键 |
| `BUDGET_EXCEEDED` | 429 | 超出预算、配额或资源上限。不自动重试，缩小范围或另申请额度 |
| `DEADLINE_EXCEEDED` | 504 | 先查原执行是否已提交，再决定是否重试 |
| `TEMPORARILY_UNAVAILABLE` | 503，带 `Retry-After` | 依赖暂不可用或上游超时。有界退避后重试，写入与执行沿用原幂等键 |
| `OUTPUT_INVALID` | 500 | 结果未通过输出校验，不交付。记为提供方缺陷，不重试 |
| `CURSOR_INVALID` | 400 | 游标失效或不属于本次查询。从头重新查询 |

下列旧码已合并，不再出现在目录中。`UPSTREAM_TIMEOUT` 并入 `TEMPORARILY_UNAVAILABLE`。`RESOURCE_LIMIT_EXCEEDED` 并入 `BUDGET_EXCEEDED`。`CURSOR_EXPIRED` 并入 `CURSOR_INVALID`。`INPUT_EXPIRED`、`DATASET_EXPIRED` 并入 `REFERENCE_EXPIRED`。`FACT_CONTRACT_MISMATCH` 并入 `CONTRACT_MISMATCH`。`EXECUTION_UNKNOWN` 不再是错误，结果未知用成功响应中的 `UNKNOWN` 状态表达。

### 领域码与共享领域码

领域码写在所属服务目录的 `error_catalog`，登记含义和是否可重试。一个码只有一个含义和一个主人。工具的 `errors` 只列领域码，每个码都要能在本服务或共享主人的 `error_catalog` 找到。领域码统一映射为 HTTP 422，正文的 `code` 为领域码。`error_catalog` 的 `retry` 取 `same_request` 时 `retryable` 为真，取 `after_fix` 或 `never` 时为假。两个服务需要同一含义时使用共享领域码。

| 共享领域码 | 主人 | 使用方 |
| --- | --- | --- |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH` | data | semantic、processing |
| `WINDOW_MISMATCH`、`MODEL_NOT_APPROVED`、`OUT_OF_SUPPORT` | analytics | knowledge、decision |
| `APPROVAL_INVALID` | action | monitoring |
| `RETENTION_DENIED` | memory | processing |

### 成功响应里的业务状态

| 情形 | HTTP 建议 | MCP 与上游任务的处置 |
| --- | --- | --- |
| 质量检查得出缺分区 | 200，`status: BLOCK` | `isError: false`，结果仍为 `BLOCK`。阻断依赖该版本的工作 |
| 口径有多个候选 | 200，`status: NEEDS_CLARIFICATION` | 把候选差异交给用户。托管任务经 `platform.resolve_task` 补充选择 |
| 长操作尚未完成 | 202，`status: PENDING` | `isError: false`。按 `poll_after` 用 `platform.get_task` 查询 |
| 对外操作结果未知 | 200，操作状态 `UNKNOWN` | 查原 `operation_id`。状态未知不等于失败，不可再次提交 |

**`QUALITY_BLOCKED` 与 `BLOCK` 的区别**　`BLOCK` 是质量服务对某个对象签发的检查结论，属于业务状态，出现在质量工具的成功响应里。`QUALITY_BLOCKED` 是通用错误码，出现在消费入口。服务端调用 CP02 的 `CheckUse`，使用许可未通过就拒绝本次消费。原因可能是结论为 `BLOCK`，也可能是缺少必需检查、结论过期或用途不符。做检查的人拿到 `BLOCK`，调用是成功的。用结果的人拿到 `QUALITY_BLOCKED`，调用是失败的。证据服务不可用时没有新质量结论，返回 `TEMPORARILY_UNAVAILABLE`，不能当成 `BLOCK`。

**工具失败**　`ToolFailure` 包含 `code`、`retryable`、`message`、`trace_id`。MCP 将获准披露的部分序列化为错误文字。失败不能填入成功结果，允许重试仍须核对原操作状态。

**两道独立检查**　`Authorize` 核对当前权限。`CheckUse` 根据质量记录、用途、对象及受众给 `ALLOW / WAIT / DENY`。`PASS / WARN / BLOCK` 是检查结果。警告仅限核准例外。强制只在消费入口一处完成，宿主、Skill 和模板都不承担强制责任。直调时 `WAIT` 与 `DENY` 都返回 `QUALITY_BLOCKED`，原因中区分可补检和已阻断。托管流程中 `WAIT` 转为 CP03 保管的 `RunWait`，它不能代替成功的业务结果。

[工具错误的版本差异](mcp.md#errors)由协议层表示。重试须先确认业务幂等性、现有运行以及剩余额度。原始上下文和诊断信息留在受信侧。

<a id="compatibility"></a>

## 变更审查、并存和退役

### 兼容性要从调用者和提供方两边看

**旧客户端要能送、新服务要能收**　对同一兼容范围，旧合法请求应仍能按原含义处理。新服务给旧客户端的结果必须满足旧的输出契约。新客户端连到旧服务也要单独验证，不能假设双向兼容。

| 变更 | 建议处理 |
| --- | --- |
| 新增选填输入 | 输入严格，拒绝未知字段。先让提供方兼容，再启用新消费者。旧提供方会拒收新增字段 |
| 新增选填输出字段 | 兼容变更，记入工具的 `revision`。输出对消费方宽容，生成的类型和消费方校验器读输出时忽略未知字段。提供方出站仍按自己的修订严格校验 |
| 新增状态枚举值 | 会改变消费方的分支判断，按改变语义处理 |
| 删除字段、收紧输入或改变语义 | 新的主版本 |
| 结构没变，元改成分、毛额改成净额 | 即使结构仍合法，也要阻挡原样替换。确认改的是操作语义、指标或方法，分别发版。金额字段按[P7](../architecture/revision-v0.4.md#protocol)用最小货币单位的整数并以 `_minor` 结尾 |

**首个生产激活之前**　各工具的 v1 可以就地修订，不为未上线的版本保留兼容（[R4](../architecture/revision-v0.4.md#closure)）。`analytics.trend` 的 v1 与 v2 并存关系保留。**首个生产激活之后**　按上表执行。弃用先发通知，新旧版本并存不少于一个发布周期且不少于 90 天，调用量归零或到期后退役（[P9](../architecture/revision-v0.4.md#protocol)）。发布侧的做法见[版本弃用](README.md#release)。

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

- **审核与退役**　内容状态 `DRAFT → IN_REVIEW → APPROVED` 归领域。生效状态 `ACTIVE → RETIRED` 与 `REVOKED` 归 CP01，领域工具返回的生效状态读自 CP01。送审后内容冻结。退役阻止新绑定，等待旧任务有续跑、迁移或终止安排。`REVOKED` 立即阻止受影响的执行与复用。
- **回退**　先核对旧实现可读现有状态，建立更高代次的新绑定。既有任务依兼容性逐笔处理，不能把 v2 的金额请求直接重送 v1。已发出的消息须另查回执与补救。
- **重放**　原答复依原发布清单、业务时点、可知截止和实际快照核对。重新计算要再校验权限。补数或新定义回算另建结果，标明替代关系。原版本过期时明示可重放的限制。

**何时可以下线**　检查 Skill、模板、流程、独立客户端及进行中任务对旧版的依赖。没有未迁移的必要依赖、回退安排有效、未决操作已处理，才移除旧路由。

<a id="acceptance"></a>

## 结构校验和业务反例

12 份领域目录合计 20 组读、42 组计算、9 组持久写入及 6 组外部执行，平台目录另有 5 个平台工具。校验时必须检查真实约束，尤其是含组合或条件的 Schema。对 77 组领域契约和 5 个平台工具的入参与结果分别验证，注入额外字段、逐项删除必填字段。先以非法日期验证 `date`，以缺时区、日期不存在和偏移超范围的时间戳验证 `date-time`。不能仅凭启用了 `format` 选项判断。

### 分辨结构与业务责任的反例

| 设计扰动 | 结构检查实测 | 执行时应有的处置 |
| --- | --- | --- |
| 把月度请求交给 v1 或金额结果加 `delta_pp` | 拒绝 | 停止该版本调用，不猜测替换字段 |
| 模型自填快照组，或给 `autonomous` 工具塞入 `approval_ref` | 拒绝 | 保留既有形状，由受信步骤取得依据 |
| 写入或执行请求缺 `idempotency_key` | 拒绝 | 不受理，不建任何记录 |
| 同时提交 `claims` 与 `claims_ref` | 拒绝 | 两种写法互斥，调用方二选一 |
| 把维度路径填进 `analytics.attribution` | 通过字符串检查 | 流程编译按 `refs` 的来源拒绝。直调由分析服务核对引用种类与分解适用性后返回 `CONTRACT_MISMATCH` |
| 差额改为 +70，或把 CNY 改成 USD | 各自通过 | 领域核对算式及币种，质量服务按实际依据复算 |
| 基期 0 仍报相对增长 | v2 拒绝 | 改为空值并附限制。v1 较宽，仍须服务检查 |

**目录级核对**　每个引用类输入字段都在 `refs` 中声明。`result` 类的来源工具确实在输出中返回该字段，不同名时按 `工具名#字段` 核对，唯一来源不能是工具自身。`authorization` 类只出现在 `managed` 工具。工具 `errors` 中的每个码都能在本服务或共享主人的 `error_catalog` 找到，不含通用码和已合并的旧码。所有 `write` 与 `execute` 工具的输入必填 `idempotency_key`。这几项与[修订后的核对](../architecture/revision-v0.4.md#checks)一致，由契约检查工具执行。

<a id="neutrality"></a>

**行业词检查**　产品核心与行业无关，依据是[产品与交付分层 D3](../architecture/revision-v0.4.md#delivery)。契约检查对十三份目录的**规范性部分**逐词比对行业词表，命中即不能发布。

| 项 | 约定 |
| --- | --- |
| 检查范围 | 工具名、输入输出的属性名、`enum` 与 `const` 的取值、`error_catalog` 的码、事件类型名与载荷属性名、`refs` 的字段名，以及[登记类别](../platform/capabilities/registry.md#kinds)名。通用 Skill 的机器名和产品原型的模板名、流程名按同一词表人工评审 |
| 不检查 | `example`、`description`、`meaning` 等说明文字，示例领域包和企业领域包里的任何内容。行业内容只能出现在这些位置 |
| 词表初版 | `campaign`、`coupon`、`refund`、`paid`、`payment`、`visitor`、`sku`、`store`、`shop`、`stock`、`inventory`、`cart`、`checkout`、`merchant`、`promo`、`retail`、`discount`、`purchase`、`buyer`、`seller`、`goods`、`shipment`、`gmv`，以及作为销售渠道含义的 `channel` |
| 通用词，不算命中 | `order` 与 `order_by` 指排序。`warehouse` 指数据仓库。只在数据源类型枚举中，完整值 `file_store` 表示文件存储，不能据此放过 `store_id`。`item`、`member` 指清单项和维度成员。`user` 指系统用户。交付目标统一用 `target`，不用 `channel` |
| 维护人 | 词表由 RDE 的契约维护人维护，随产品版本发布。[第二示例领域包](../roadmap/README.md#W23)回放中发现的行业假设逐条补进词表 |
| 已改名的残留 | `incremental_vs_no_campaign` 改为 `incremental_vs_no_intervention`。`FIRST_PAYMENT_UNKNOWN` 改为 `FIRST_EVENT_UNKNOWN`。`rule.evaluate` 与 `rule.match` 入参的 `campaign` 改为 `program`。`knowledge.get_event_history` 输出里 `scope` 的 `channel`、`client` 改为通用的 `dimension_members`，键是企业登记的维度名 |

当前十三份目录的命中数为 0，对应[产品验收 K10](../roadmap/acceptance.md#K10)。

**日后联调**　用同一批正反例经 HTTP、MCP 和本地受控入口调用，比较业务对象、状态、限用范围及副作用。再测分区漂移、撤权、跨协议重试及回退，不能用静态校验代替运行证据。

### 评审时的责任分配

- **领域负责人**核准操作条目、业务限制与已知答案。语义团队维护分解关系和可用路径，分析团队维护方法适用性，数据团队维护正式读取和实际快照，质量团队保有独立依据。
- **RDE 的方法负责人与分析师**维护通用 Skill 的方法及反例，声明分支所需操作、用户可见输出与证据。企业的方法变体、标准答案与反例由现场交付工程师（FDE）与企业分析师在[企业领域包](../delivery/README.md#pack)中维护。平台团队维护选版、受限委托、审计和运行恢复。
- **接入方**证明客户端能处理所选 Schema、结构化结果、错误与中断。若客户端不支持复杂条件，使用经验证的适配方案或停止该分支，不能直接删除条件后放行。

[静态核验与独立复算](../roadmap/verification.md#engineering)列明已验证的样本范围。跨入口互操作、权限传递和故障恢复仍需在目标环境实测。

### 对照来源

- **修订依据**　[v0.4 修订决议](../architecture/revision-v0.4.md)　·　[引用闭合](../architecture/revision-v0.4.md#closure)　·　[执行模式](../architecture/revision-v0.4.md#modes)　·　[公共协议](../architecture/revision-v0.4.md#protocol)　·　[目录 v0.2 字段](../architecture/revision-v0.4.md#catalog)
- **公共契约**　[目录结构](../platform/contracts/catalog.schema.json)　·　[交换对象](../platform/contracts/protocol.schema.json)　·　[选版和调用](../platform/contracts/README.md#dispatch)　·　[结果判读](../platform/contracts/README.md#errors)
- **接入与治理**　[服务 API](../agents/host-integration.md#service-api)　·　[Skill 包](../skills/README.md#portable)　·　[华东模板](../agents/README.md#example)　·　[发布](../platform/capabilities/registry.md#registry)　·　[编排](../platform/capabilities/orchestration.md#binding)
- **跨服务依据**　[语义](../services/semantic/contracts/semantic.yaml)　·　[数据](../services/data/contracts/data.yaml)　·　[分析](../services/analytics/contracts/analytics.yaml)　·　[质量](../services/quality/contracts/quality.yaml)
- **场景**　[月报](../services/semantic/architecture.md#walkthrough)　·　[计划组](../services/semantic/capabilities/logical-plan.md#boundary)　·　[样本读取](../services/data/capabilities/dataset.md#lifecycle)　·　[日比率](../scenarios/payment.yaml)
