# 托管工作流工程架构详细设计

[文档首页](../README.md) · [工程总览](README.md) · [CP03 任务编排](../platform/capabilities/orchestration.md) · [控制端口](control.md#ports) · [外部任务接入](../agents/host-integration.md#runs) · [场景步骤](../scenarios/README.md#read)

**设计范围**　08:20，运营人员询问全站支付转化率。6 月 8 日 B 渠道缺数据。分析师关闭 DeerFlow 后，谁会在 08:45 确认数据补齐、完成计算，并确保没有人重发一份报告？

**修订依据**　本页已按 [v0.4 修订决议](../architecture/revision-v0.4.md)修订。五个平台任务工具已是正式契约，引擎首期基线已选定，方法要求以 Skill 的 `manifest.yaml` 为唯一来源。与决议冲突的表述以决议为准。

[托管条件](#boundary) · [目录与分层](#layout) · [流程登记](#registry) · [任务定义](#definition) · [六步片段](#segment) · [编译检查](#compiler) · [内部步骤](#adapters) · [受理与接管](#submit) · [支付日报](#payment) · [执行与状态](#execution) · [并发冲突](#race) · [月报并行](#month) · [审稿](#human) · [发送与查账](#delivery) · [投放复盘](#campaign) · [联合规划](#joint) · [调度与事件](#events) · [容量](#capacity) · [部署与引擎](#deployment) · [运维](#observability) · [验收](#acceptance)

**编号约定**　本页的 P、C 开头是支付与投放样本的步骤号。[门店缺货样本](../scenarios/stockout.yaml)的步骤号也以 S 开头，与 Skill 编号 S01–S24 同前缀。本页一律写成“缺货步骤 S06”或放在标明“缺货”的行、列里，单独出现的 S01–S24 只指 Skill。

<a id="boundary"></a>

## 什么时候由平台接手

先看用户需要的承诺。“现在帮我算”可以在对话内完成。“补齐后继续，明天换人也查得到”需要由平台正式受理。

| 用户要求 | DeerFlow 或其他客户端 | Hi-Services |
| --- | --- | --- |
| 支付率怎么定义 | 单次调用 `semantic.get_metric_definition` | 核实授权，返回指定版本。只记这次操作所需的控制信息 |
| 比较两个完整业务日 | 主 Agent 选 S01、S03，按已核准分支逐项调用 | 每步查权限、质量及使用资格。停掉聊天后不接管未提交步骤 |
| 缺数据时最多等到上午九点 | 确认日期、时区、截止与目的。提交一次，查原运行 | 固定目标，持久等待，按事件或到期处理，重查证据 |
| 每月形成核准月报 | 确认业务范围，呈现状态并转交获授权的人 | CP04 触发，CP03 推进，核稿人承担独立责任 |
| 已提交的消息有没有送达 | 只展示获授权回执，禁止据聊天记录再次发送 | 交付服务查原操作，CP03 按实际效果验收 |

### 同一个 Agent 可以使用两种路径

- **自主路径**　DeerFlow 管理本地任务清单、短期上下文、工具选择与有限委派，只能调用获准的 `autonomous` 工具。例如两个子任务各自检查核准摘要的措辞和单位，子任务不直接调用平台。不能用同一人的子任务冒充独立签署。
- **托管路径**　宿主经 `platform.submit_task` 提交，用 `platform.get_task` 查看，用 `platform.resolve_task` 按需补充输入。六项分析操作由平台按原委托分派。宿主可以展示进度，但不再指示每个分析步骤。全部 `execute` 与影响共享对象的写入是 `managed` 工具，只在这条路径内由受信步骤调用。
- **中途转交**　先停止本地新调用，盘点已提交操作与不明结果。另行提交获准的托管请求，列出可重用引用。平台重验后决定起点。未确认的外部动作先查原账。

**用户说“明早提醒我”**　若只需私人提醒，且宿主允许，可使用 DeerFlow 自身的调度。若要查企业数据、生成正式报告并等待审批，由获授权计划在平台启动。个人提醒可以开启任务页，不能再执行一遍同一份日报。

“支付日报”这个名称同时涵盖方法、角色、时间与交付要求。把每项责任放回对应的版本对象，RDE 和现场交付工程师（FDE）才能各自只修改真正发生变化的部分。下表的日报例子取自[示例领域包](../delivery/README.md#pack)。

| 设计对象 | 谁负责，定义什么 | 日报例子 |
| --- | --- | --- |
| Skill | RDE 定义通用方法何时适用、怎么判断、何时停止。企业变体由 FDE 与企业分析师在领域包中提供 | S03 `metric-analysis` 确认基期、分母、百分点与限制 |
| 领域操作 | 领域团队提供可验证的输入、输出和执行语义 | `analytics.trend@1` 负责日比率计算 |
| 专家模板 | 产品原型由 RDE 确定可用方法、操作上限及禁止事项。企业模板由 FDE 与企业业务负责人在领域包中确定 | `metric-analyst@0.2.0` 允许 11 个候选操作 |
| 流程片段 | RDE 固定一组行业无关的可重用步骤、字段来源及核验要求 | `two_day_rate_check@1` 可供支付和库存共用 |
| 具名工作流 | 产品原型由 RDE 定义，企业流程由 FDE 在领域包中定义受理条件、交付目标、等待、失败与授权边界 | 提议 `paid-daily-review@1` 仅交付经核验的比较 |
| 调度与事件订阅 | 具名责任人指定日历、窗口、漏跑政策和事件范围 | 08:20 受理，补齐事件可唤醒原等待 |
| 运行实例 | CP03 保存这一次的发布组合、输入、步骤、证据和控制方 | `run_42` 经历来源批次 41 和 42，始终是同一个比较任务 |

### 专家模板和工作流是多对多关系

同一指标分析专家可选日报或月报，月报还可以由分析师、制稿人和核稿人协作。角色名称保留在人员入口。流程执行依据是已批准的操作与角色分工，允许企业应用直接提交。

**实现判断**　Skill 描述分析方法。工作流把可重复执行的部分固定为有输入输出和交付要求的步骤。执行时没有必要让大模型逐行解读 `SKILL.md`。若某步确需模型，只允许它提交受限候选，按[人和模型参与的审核条件](#human)核验。

**方法只有一个来源**　方法的前置条件与核验要求写在 Skill 的 [`manifest.yaml`](skills.md#manifest)。`workflow.yaml` 用 `skill_refs` 列出所依据的 Skill 及版本。流程片段的 `requires` 和外层的 `required_roles` 由清单生成并校验，作者不另写一份方法要求。专家模板的失败处理只能收紧。

**何时增加流程**　换一个核准指标而计算方法及交付目的相同，优先替换绑定。多一条分解或汇合规则，修订流程图。若从“交分析结果”变成“发送到指定群”，另建交付工作流和业务请求，并重新验证意图。

跨宿主的最小要求是使用同一任务标识、独立验证当前主体和用途。DeerFlow 后台和原生子代理的能力限制见[宿主身份](deerflow.md#identity)。

<a id="layout"></a>

## 流程、引擎和执行器分别由谁维护

```text
workflows/
├── segments/two_day_rate_check/       可重用的六步片段
├── definitions/
│   ├── paid-daily-review/
│   │   ├── workflow.yaml              目标、节点、条件和期限
│   │   ├── bindings.yaml              字段、检查集与结果角色
│   │   └── evals/                     缺数、重投和超时
│   ├── paid-daily-evaluation/
│   ├── approved-report-delivery/
│   ├── east-new-customer-review/
│   ├── stock-monitor-setup/
│   ├── stock-daily-evaluation/
│   ├── stock-investigation-ticket/
│   ├── budget-joint-planning/         多专家联合规划的托管父运行
│   ├── budget-limit-apply/
│   ├── case-candidate-curation/
│   └── case-publication/
└── schedules/                         日历、窗口及补跑策略
```

`definitions/` 下共 11 个定义，每个目录对应[具名流程登记表](#registry)的一行，目录结构都与 `paid-daily-review/` 相同。本页给出样稿或展开说明的有四个，`paid-daily-review@1` 见[第一份定义](#definition)，`east-new-customer-review@1` 见[月报](#month)，`approved-report-delivery@1` 见[发送与查账](#delivery)，`budget-joint-planning@1` 见[联合规划](#joint)。其余七个由[三份场景](../scenarios/README.md)逐步演示。流程名与专家模板名分属两个登记类别，`east-new-customer-review@1` 是流程，`east-new-customer-review@1.0` 是模板。

**由谁维护**　`workflows/` 里的产品原型和示例领域包流程由 RDE 维护。企业的流程定义不进产品仓库，由 FDE 与企业业务负责人在[企业领域包](../delivery/README.md#pack)中维护和审查。RDE 的平台团队负责 `control/`、任务契约和运行迁移。领域团队维护各自的操作、数据和回执。`apps/` 负责依赖注入、路由、身份与生命周期。

**避免双份定义**　`bindings.yaml` 引用已发布定义，禁止复制指标 SQL、规则、审批内容和数仓凭据。`workflow.yaml` 不重写 Skill 的核验要求，只用 `skill_refs` 引用。编译后的图、生成文件及真实运行记录分开保存。当前仓库权威来源仍是 `docs/`，以上目录是未来工程提案。

### CP03 核心和 Worker 应用

编排核心位于 `control/orchestration/src/hi_cp_orchestration/`。迁移及测试留在包根。`tooling/workflows/` 固定相同版本的编译规则和计划格式。工作池放在 `apps/worker/src/hi_worker/pools/`。面向客户的任务契约和内部命令分置 `contracts/platform/tasks/`、`contracts/platform/control/orchestration/`，都不能由聊天正文指定私有步骤。设计阶段任务契约的真源是 [`docs/platform/contracts/platform.yaml`](../platform/contracts/platform.yaml)，建仓时一次性迁入 `contracts/`。

| CP03 源码根下的目录 | 模块与责任 | 不应承担 |
| --- | --- | --- |
| `public/` | 业务语义端口，负责受理、查询、采纳检查点、等待、恢复、接管、取消和对账。换引擎时保持不变 | 接受任意节点名或宿主直接修改状态 |
| `compiler/` | 模板解析、字段类型、图检查、分支验证、发布清单 | 在编译时决定未来的身份或批准 |
| `domain/` | 状态转换、就绪判断、汇合、执行代次、重算范围 | 存取 HTTP、ORM、模型或数仓 |
| `application/` | 受理、领取、提交、等待、唤醒、取消、接管与对账用例 | 直接实现指标计算或批准签发 |
| `ports/` | 定义存储、可信时钟、授权、预留、分派、事件和证据接口。另含两个引擎适配端口 `ClaimStep`、`RenewLease` 及代次防护 `fence` | 向领域传递工作引擎的私有类型 |
| `adapters/` | PostgreSQL、内部 HTTP、事件总线及既有企业服务的适配。首期的自建引擎适配器在 `adapters/engine_pg/`，实现领取、续租和代次防护 | 决定业务交付是否合格 |
| 包根 `migrations/`、`tests/` | 控制数据迁移、属性测试、并发演练及故障注入 | 直接迁移其他服务私有数据表 |

### 一个 Worker 怎样完成[月报第 09 步](contracts.md#month)的金额比较

1. `apps/worker` 取得执行身份，经 CP03 的引擎适配端口 `ClaimStep` 领取任务。由不可变计划取得 `analytics.trend@2`，只解析获准的参数来源和当前检查点。
2. 由受信分派端建立上下文，调用 `hi-api` 内部受控入口。分析服务使用与 HTTP、MCP 相同的业务用例，负责读取核准数据和计算。Worker 进程无需持有领域数据表权限。
3. 验证输出符合选定契约，再经业务语义端口 `CommitStep` 提交检查点。第 10 步仍需独立复核。若后端采异步作业，Worker 在内部保存作业号并查回完整结果后才采纳。对直调的调用方，声明为 `async_capable` 的工具返回公共挂起结果，含 `schema_version: 1`、`status: PENDING`、`task_ref` 和 `poll_after`，终态经 `platform.get_task` 取得并按原工具的输出结构校验。后端的作业号不出现在任何业务回应里。

**依赖方向**　启动程序组装用例，应用依赖领域和所需端口，适配器实现端口。托管执行不需绕回 MCP，也不导入 DeerFlow SDK。服务操作在拆分部署后仍走相同受控入口。

<a id="registry"></a>

## 具名流程登记表

下表是 CP01 登记的全部具名流程，共 11 个，登记类别为 [`platform.workflow`](../platform/capabilities/registry.md#kinds)。`platform.submit_task` 的 `workflow_ref` 和场景里托管运行的 `workflow_ref` 都要能在这里解析。未登记的流程名在提交时被拒绝。末列“归属”按[产品与交付分层 D6](../architecture/revision-v0.4.md#delivery)划分，3 个是随产品核心发布的**产品原型**，8 个以电商业务命名的属于**示例领域包**，只用于文档、测试和演示。企业的具名流程由现场交付工程师（FDE）在[企业领域包](../delivery/README.md#pack)中登记，类别同为 `platform.workflow`，只能使用已有工具和受信步骤。

| 标识与版本 | 用途 | 触发 | `template_ref` | `skill_refs` | `managed` 工具 | 等待点 | 阶段 | 场景与说明 | 登记类别 | 归属 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `paid-daily-review@1` | 两日支付转化率比较，缺分区时等补数后重算 | 提交 | `metric-analyst@0.2.0` | `metric-query@1`、`metric-analysis@1` | 无。只有读、算和质量核验步骤 | 补数。`source_wait` 等缺失分区，09:00 截止 | P1 | [支付](../scenarios/payment.yaml) `review`，P00–P13。[样稿](#definition) | `platform.workflow` | 示例领域包 |
| `paid-daily-evaluation@1` | 支付来源事故与经营告警的日常判定 | 日历。CP04 按业务窗触发，上游证据经事件推进 | `payment-monitor@1` | `alert-triage@1` | 无。事故登记与事实绑定是受信内部步骤 | 无人工等待。等分析运行交来的来源证据和复核证据 | P1 | 支付 `monitor`，P03–P16 | `platform.workflow` | 示例领域包 |
| `approved-report-delivery@1` | 把已核验的报告或正文送到指定目标 | 提交 | `report-delivery-operator@1` | `report-delivery@1` | `action.send_message`、`action.publish_report` | 审批。意图登记后等企业审批。对账。结果未知时保持未决，由独立查账运行核对原操作 | P1 | 支付 `delivery`，P21a–P23。[发送与查账](#delivery) | `platform.workflow` | 产品原型 |
| `east-new-customer-review@1` | 华东新客月度支付金额比较、两路分解和内部草稿 | 提交 | `east-new-customer-review@1.0` | `metric-query@1`、`metric-analysis@1`、`attribution-analysis@1`、`report-generation@1`、`report-review@1` | 无。做到内部草稿 | 汇合。两路分解和复核全部达标才交制稿。人工补充。审稿退修经 `platform.resolve_task` | P1 | 未进三份场景。[月报](#month)与[审稿](#human) | `platform.workflow` | 示例领域包 |
| `stock-monitor-setup@1` | 登记缺货监控、等定义生效后订阅事件 | 提交 | `inventory-admin@1` | `monitor-setup@1` | `monitoring.create_monitor`、`monitoring.subscribe_event`。停用分支用 `monitoring.disable_monitor` | 审批。监控定义经领域评审和 CP01 发布批准，`ActivateRelease` 生效后才订阅 | P1 | [缺货](../scenarios/stockout.yaml) `setup`，缺货步骤 S00–S03 | `platform.workflow` | 示例领域包 |
| `stock-daily-evaluation@1` | 缺货比较结果的使用核对、正式判定、事故登记和订阅匹配 | 日历。CP04 按业务窗触发，上游证据经事件推进 | `stock-monitor@1` | `alert-triage@1` | 无。使用许可、事实绑定、事故登记与订阅匹配是受信内部步骤 | 无人工等待。等分析运行交来的比较和同版核验证据 | P1 | 缺货 `monitor`，缺货步骤 S13–S18、S24 | `platform.workflow` | 示例领域包 |
| `stock-investigation-ticket@1` | 把已核验的缺货调查记录建成一张调查工单 | 提交 | `stock-investigation@1` | `alert-triage@1` | `action.create_ticket` | 审批。意图登记后等企业审批。对账。按原业务键查工单是否已建 | P1 | 缺货 `ticket`，缺货步骤 S18a–S23 | `platform.workflow` | 示例领域包 |
| `budget-joint-planning@1` | 多专家联合规划，五种专业责任各出证据，合成内部审阅稿 | 提交 | `campaign-planner@1` | `demand-forecasting@1`、`rule-validation@1`、`scenario-analysis@1`、`strategy-optimization@1`、`report-generation@1`、`report-review@1` | 无。止于审阅稿 | 人工补充。澄清与业务选择经 `platform.resolve_task` | P2 | 未进三份场景。[联合规划](#joint) | `platform.workflow` | 示例领域包 |
| `budget-limit-apply@1` | 按已登记的业务选择，一次切换两个渠道的预算上限 | 提交 | `budget-operator@1` | 空列表 `[]` | `action.trigger_workflow` | 人工选择。`platform.resolve_task` 带回选案，由 DEC-06 登记 `choice_ref`。审批。对账。`ACCEPTED` 后等 `APPLIED` | P2 | [投放](../scenarios/campaign.yaml) `execute`，C11a–C16。[投放复盘](#campaign) | `platform.workflow` | 示例领域包 |
| `case-candidate-curation@1` | 核对保留依据和脱敏稿，登记待审核的案例候选 | 提交 | `case-curator@1` | `case-curation@1` | `memory.save_verified_case` | 人工复核。独立复核人经记忆服务的受限管理接口登记核验结论 | P2 | 投放 `curate`，C19a–C21 | `platform.workflow` | 产品原型 |
| `case-publication@1` | 独立审核后把案例候选登记为共享版本 | 提交 | `knowledge-publisher@1` | `case-curation@1` | `knowledge.publish_case` | 审批。发布批准经企业审批。对账。发布记录成立后索引仍可能是 `PENDING` | P2 | 投放 `publish`，C21a–C23 | `platform.workflow` | 产品原型 |

**怎样读这张表**

- **标识与版本**　写作 `流程名@主版本`，与 `definitions/` 下的目录名一一对应。同名流程只登记一次。
- **`template_ref`**　指向[已登记的专家模板](../agents/README.md#templates)。模板登记表的“可提交的具名流程”列与本列双向一致。`budget-joint-planning@1` 的子步骤另外绑定五个模板，见[联合规划](#joint)。
- **`skill_refs`**　必填，用[主版本引用](../skills/README.md#registry)登记。发布时编译器把它解析成精确包版本写进 `workflow.yaml` 的发布清单，例如 `metric-analysis@1` 冻结为 `metric-analysis@1.1.0`。每一项都要属于流程模板或子步骤模板登记的 Skill。
- **空列表**　只有模板登记为“无方法包”的流程可以写 `skill_refs: []`，目前只有 `budget-limit-apply@1`。空列表必须显式写出，省略字段仍然拒绝发布。这类流程的核验要求全部来自绑定和受信步骤，不引用任何 Skill 清单。
- **`managed` 工具**　只列按契约为 `managed` 的工具。流程里的读、算和质量核验工具按模板的工具范围取用，不在此重复。
- **触发**　“提交”指经 `platform.submit_task`，“日历”指 [CP04 计划](#events)。日历或事件触发的流程不含 `managed` 工具。
- **等待点**　批准只能经企业审批系统取得，入口见[人工处置入口](../platform/README.md#manual)。
- **归属**　产品原型的正文不含行业内容，换一份已核验内容、目标或候选即可复用。示例领域包的流程演示 FDE 怎样用同一批工具组合企业流程。
- **阶段**　取流程内最晚工具的首发阶段，且不早于 `platform.submit_task` 的 P1。P0 没有具名流程，支付日报的 P0 裁剪按直调执行。到工作包的对应见[追踪表](../roadmap/traceability.md#workflows)。

**合并与保留**　场景原先自拟的 `paid-report-delivery@1` 与本页的 `approved-report-delivery@1` 用途相同，合并为后者，场景已改引用。换一份已核验内容或换一个目标，替换绑定即可，不另建流程。`paid-daily-evaluation@1` 与 `stock-daily-evaluation@1` 的模板、事实契约和正式政策都不同，保留为两个流程。`case-candidate-curation@1` 与 `case-publication@1` 是两项权限，分开登记。

**谁能看到**　`platform.workflow` 可经 `platform.list_refs` 发现，只向接入绑定登记了可提交该流程的调用者列出。列出不等于已获批准，提交时仍按主体、用途和模板重新校验。

<a id="definition"></a>

## 第一份具名任务定义

先写清交付、时限与停止条件，再引用片段。下面是外层定义样例，用于说明字段关系。流程第一版只比较全站支付率，没有制稿、监控写入或外发权。

```yaml
workflow_ref: paid-daily-review@1
owner_ref: retail-analytics
purpose: operations_review
template_ref: metric-analyst@0.2.0
skill_refs: [metric-query@1.0.0, metric-analysis@1.1.0]
input_contract: paid-two-days@1
binding_ref: paid-rate-by-channel@1
execution:
  preflight_ref: paid-partition-check@1
  segment_ref: two_day_rate_check@1
  execution_profile: read-compute
  budget_policy_ref: daily-read@1
  source_wait:
    condition_ref: missing-required-partition@1
    deadline_policy: review-day-0900-shanghai@1
    resume_from: plan
    on_expiry: BLOCKED
deliverable:
  goal: verified_rate_comparison
  required_roles: [ready, keys, recheck]
  partial_allowed: false
external_delivery: deny
```

**怎样理解外层**　`preflight_ref` 指向取得候选快照与预先检查分区的受控步骤。通过后进入六步片段，核对真正读到的快照。允许等待的原因仅限可恢复的缺分区，其他质量问题依分类停止。`plan` 是片段内规划节点，补齐时重新规划。

**固定什么**　日期、时区、指标、用途、硬性上限、允许等到何时都在受理时确认。样本以 6 月 9 日 09:00 为演练边界。来源批次可依核准规则更新，禁止把用户已限定的可知截止私自往后移。

**怎样发布**　绑定、等待政策和输入契约都要能解析为获准的精确版本。`skill_refs` 必填，每一项指向已发布且未撤销的 Skill 包版本。`required_roles` 由这些包的 `manifest.yaml` 生成，本例对应 `source_ready`、`dataset_valid`、`calculation_valid` 三项证据。手写值少于生成值时拒绝发布。`template_ref` 指向[已登记的专家模板](../agents/README.md#templates)，模板的失败处理只能比清单更严。未知引用、缺必要输出或出现额外外部效果，均拒绝发布。此样稿不构成可导入的引擎配置。

**`workflow_ref` 只指平台具名流程**　它是 `platform.submit_task` 的入参，也是本文件的标识。`action.trigger_workflow` 启动的是目标系统里的外部流程，入参叫 `target_workflow_ref`，两者不再同名。

**时间政策**　09:00 是等待数据的最晚时刻。整份任务还有独立的完成期限、单次查询限时和委托到期时间。每次新分派都要为下游必需核验留足时间。

<a id="segment"></a>

## 两日比率片段和字段绑定

片段 `two_day_rate_check@1` 有六个节点。以 CP03 现有字段映射为准。`needs` 控制先后，`arguments` 表达数据来源，`requires` 表达必须持续成立的质量条件。`requires` 由节点的 `skill_ref` 所指清单生成，片段用 `evidence_roles` 把清单的证据名映射到节点，本片段为 `source_ready: ready`、`dataset_valid: keys`、`calculation_valid: recheck`。

| 节点与直接前置 | 标准操作及版本 | 要得到什么 |
| --- | --- | --- |
| plan　起点 | `semantic.generate_query@1` | 查询引用和预期粒度，使用已确认的日期、口径和维度 |
| fetch　plan | `data.query@1` | 受控 Dataset 和实际快照，核对批次与粒度 |
| ready　fetch | `quality.check_readiness@1` | 水位及每个要求分区的核验 |
| keys　ready | `quality.validate_dataset@1` | 用独立控制量核对唯一键、归属和范围 |
| compare　keys | `analytics.trend@1` | 两日比率、百分点差、相对变化及分析引用 |
| recheck　compare | `quality.validate_calculation@1` | 核对算法、单位与实际分母，完成第三份证据 |

### 比较节点怎样取得参数

```yaml
id: compare
tool: analytics.trend
version: 1
skill_ref: metric-analysis@1.1.0
needs: [keys]
requires: [ready, keys]        # 由清单中 before: compute 的证据生成
arguments:
  dataset_ref: fetch.dataset_ref
  metric_ref: binding.metric_ref
  baseline_date: request.baseline_date
  current_date: request.current_date
  time_zone: request.time_zone
```

`fetch` 即使没有写在 `needs`，它的输出仍是数据依赖。CP03 只传入已解析的五个参数。版本、执行权和检查条件留在受信控制流程。计算完成后 `recheck` 使用 `compare.analysis_ref`、`binding.method_ref` 和两个核验依据。分析本身不能签发自己的复核结论。

`requires` 决定编排器何时**请求检查**。结论由质量服务**签发**，同一对象、用途和时效内复用已有记录。**强制**不靠这一行，`analytics.trend` 作为消费入口由服务端调用 CP02 的 `CheckUse`，缺少有效许可时返回 `QUALITY_BLOCKED`。

完整片段、公共输入及两组业务绑定以 [CP03 的原始 YAML](../platform/capabilities/orchestration.md#binding) 为准。这里用两个已对过的场景说明编译后应保留什么。

| 字段或输出 | 支付日报 | 库存调查 |
| --- | --- | --- |
| 指标 | `paid_conversion@3` | `stockout_rate@1` |
| 比较粒度 | 营业日 × 首访渠道 | 营业日 × 店组 |
| 分子与分母 | 支付访客 ÷ 有效访客 | 缺货组合 ÷ 应评估组合 |
| 取数与两次核验 | P07、P08、P09、P10 | 缺货步骤 S06、S07、S08、S09 |
| 核准截止与单次查询限时 | 08:45，30 秒 | 08:50，60 秒 |
| 独立依据 | `control_daily_visitors_42` | `ctrl_store_sku_08` |
| 比较与复核 | P12、P13，`calc_42` | 缺货步骤 S11、S12，`calc_stock_08` |
| 结果 | 10% → 8%，−2 个百分点，相对 −20% | 4% → 8%，+4 个百分点，相对 +100% |

### 执行时逐字段核实

1. **规划前**　核准绑定决定指标、分组、检查集和方法。两个样本的扫描上限均为 1,048,576 字节，各自预留。角色与数据范围互不继承。
2. **读取后**　计划和实读粒度都要与独立预期相符。支付核实 `paid_close_42`，依快照取得控制量，再核实渠道互斥和分母。先合计分子与分母，再算全站比率。
3. **交付前**　日比率 v1 返回的分析结果未直接提供 `method_ref`。托管流程由绑定提供 `rate_difference@1`，再以对应数据集和控制量复核。`method_ref` 与 `requirement_ref` 是 `definition` 类引用，自主模式的调用方经 `platform.list_refs` 发现或由服务端缺省选取。三份质量记录都要对应同一版本及用途。

**两个额外步骤**　支付 P11 属监控身份。缺货步骤 S10 是另获准的数据集查阅，完整样本的缺货步骤 S11 仍须遵守它的前置。六步片段只重用共同字段映射，不能抹掉外层约束。“缺货步骤 S06”等是库存样本步号，与 Skill 编号 S01–S24 不通用。

**给业务的数字**　支付样本两期为 1,000／10,000 和 800／10,000。库存比较的是应评估的门店与商品组合。虽然都是比率，将支付数据集带入库存流程必须被拒绝。

<a id="compiler"></a>

## 从定义编译为不可变执行计划

流程作者描述意图，发布器解析版本、验证依赖，输出不可变的执行计划。首期用有限有向无环图（DAG）表达依赖。等待与重试保存在执行状态中。

### 哪些值由谁提供

| 字段来源 | 允许的内容 | 验证时间 |
| --- | --- | --- |
| `request` | 基期、当期、时区与已确认截止 | 受理时核实，禁止自动互换两期 |
| `binding` | 指标版本、预期粒度、方法和各角色的检查集 | 发布时验契约，执行时验仍有效 |
| `control` | 同一业务范围和实读批次的独立控制量 | 确认实读快照后由受信端解析 |
| `limits` | 租户、委托、后端和剩余预算共同允许的上限 | 领取和实际提交前核对 |
| 上游检查点 | 被采用的确切输出字段与引用 | 每次消费和交付时重新验证 |

### 编译器应该拒绝哪些流程

1. **结构不完整**　展开具名片段并限定节点名称的作用域。合并控制边、数据边和证据边，检查引用、循环、不可达出口、无上限的展开。拒绝自由脚本、动态拼接路径及工具返回的执行指令。
2. **上下游不兼容**　依操作名和主版本查唯一契约，检查必填、可空、数组形状、粒度、单位和方法。月金额要求 `analytics.trend@2`，日比率 v1 不能替代。
3. **分支漏验**　每条可以抵达受限消费或外部效果的路径都须具备硬性前提。编译器按 `skill_refs` 读取清单，重新生成 `requires` 与 `required_roles`。作者删除 `requires` 或写得比生成结果少，发布失败。即使漏过编译，消费入口的 `CheckUse` 仍会拒绝。可选项不得成为必需输出的唯一来源。
4. **成本或授权超限**　并行上限、各维预算、最晚终了与作用域必须可计算。人工核稿最多可退回几次应显式配置。超限后终止或交人决定，不能让模型无限加步骤。
5. **方法引用悬空或模式不符**　`skill_refs` 缺失、指向未发布或已撤销的包版本，拒绝发布。节点调用 `managed` 工具却没有对应的授权类引用来源，或把 `authorization` 类引用写成来自 `request`，同样拒绝。

**编译产物**　固定流程修订、操作契约、数据映射、守卫条件、输出角色、资源上限和相依摘要。动态身份、当前政策、实读快照和实际批准保留为执行期必验条件。

**P0 可支持的结构**　顺序调用、按已登记状态分支、持久等待、合格输出与明确阻断。月报再加入有界并行和按角色汇合。共用结构可映射至现有引擎，无需另造通用编程语言或拖拽式编辑器。

<a id="adapters"></a>

## 25 个内部步骤如何落到受信调用

[支付](../scenarios/payment.yaml)、[缺货](../scenarios/stockout.yaml)、[投放](../scenarios/campaign.yaml)分别含 22、29、25 次工具调用（含 13 次平台工具调用）。其余 25 步用 14 个名称表达[业务交接摘要](../scenarios/README.md#read)。一个摘要可能合并多次内部读写。与[控制端口](control.md#ports)同名时也须按正式输入构造请求，不能把整段 `inputs` 或 `outputs` 直接发过去。下表和后文里与 P、C 并列出现的 S 编号都是缺货步骤，不是 Skill。

| 样本步骤 | 执行路径与写权 | 必须保留的约束 |
| --- | --- | --- |
| P01 `ResolveRef` | DATA-03 按指标来源、检查要求与两日窗口核实读取清单和实读快照。CP06 只在启用时提供跨域定位，直调按[单源路径](../scenarios/README.md#payment-m0)取数 | 只有登记过的 `snap_paid_41` 才能供 P02 检查。定位结果本身不证明来源完整 |
| P03、P11、P16、S17 `AdvanceIncident` | MON-02 登记观测，MON-04 迁移事故。涉及业务判定时核实正式裁决。CP04 传递已提交事件 | P11 只解除原质量事故，P16 新建业务事故。S17 的 `event` 才是 `DomainEvent`，`domain_event=OPENED` 仅为业务标签 |
| P05 `SuspendStep` | CP03 在同一事务提交等待、条件、责任人、复查点与运行行版本 | `outputs` 是 `RunWait`。最晚恢复时间取已冻结计划与等待记录，不能从 `next_review_at` 推算 |
| P06 `ResumeRun` | CP03 凭 `run_42`、原等待、预期版本 6 和已核信号条件更新 | 正常分支到版本 7，废弃受影响计划后从语义规划重做。信号携带的版本先回源核验 |
| P14、S15、C13 `BindFacts` | RUL-03 按事实契约绑定已验证样本和控制量。预算由账户权威提供实时余量、占用、在途和目标版本 | 支付与缺货的分母、主体、方向各自锁定。预算要重核模型适用性。由 RUL-04 单独作正式判定 |
| P21b、S20a、C11e `RegisterIntent` | ACT-02 经内部接口登记交付意图，绑定确切内容、受众、动作和期限。编排器只是提交方 | 意图先于批准存在。内容、受众或方案版本变化须登记新意图，旧批准不沿用 |
| C11d `RegisterChoice` | DEC-06 登记业务选择 `choice_ref`，来源是 `platform.resolve_task` 带回的人工选案 | 执行入口只接受 `choice_ref`。搜索记录和建议不能冒充选择 |
| C20a `RecordCaseVerification` | MEM-06 经管理接口登记独立复核人的核验结论 | 复核人与作者分离。缺核验不进入共享案例候选 |
| P22、S21、C12、C22 `CheckApproval` | 按[分项占用](control.md#approval)找回预登记命令或发布请求。交付意图由受信步骤经 ACT-02 的 `RegisterIntent` 登记。一次性批准首期由 CP02 的审批占用账经 `ApprovalClaimPort` 原子占用 | 批准来源、变更参数、业务请求、占用凭据分别验证。C22 交知识发布，前三项交执行域。不能把摘要直接展开成公开参数 |
| S02 `ActivateRelease` | CP01 核准组合并切绑定，MON-01 核对已审监控定义与起始窗口后登记领域状态 | S01 仍为 `IN_REVIEW`。平台绑定与领域状态均有效后才准 S03 订阅。中途失败查原发布，不提前调度 |
| S13、S25 `CheckUse` | CP02 按精确版本、用途、受众逐项判断，经质量服务的只读内部接口 `GetAttestation` 读取结论 | S13 输出完整 `UseDecision`。S25 汇总两份证据与独立控制量，必须展开为下述两次核验 |
| S18 `MatchSubscription` | MON-05 按事故版本、订阅、当前受众解析候选路由 | 事件不是提交命令。S19 起草前重验范围，S21 仍需工单批准 |
| C01 `ResolveRelease` | CP01 解析精确发布。DEC-01 绑定问题及规划事实，领域服务提供模型、政策与约束 | 金额单位、上限、步长及输入检查清单均取自已审问题。不能要求 CP01 计算预算或生成事实 |
| C20 `ResolveRetention` | MEM-01 核派生许可，MEM-06 核对脱敏草稿、验证材料与受众。C21 才提交候选 | `allow_evaluation=false` 阻止转作评测样本。案例发布另走 C22、C23 |

**C17 不再是内部步骤。** 投放 C17 原用内部步骤 `summarize` 做单期汇总，产出的 `an_budget_aug_observed@1` 没有公开生产者。现改为调用 [`analytics.trend@2`](../services/analytics/contracts/README.md#trend-single) 的单期用法，`comparison` 为 `NONE`，按登记方法 `same_window_utilization@1` 汇总。ANA-02 核对数据集范围与 `scope_ref` 一致，ANA-03 汇总，ANA-06 登记分析和证据，C18 独立复核。`scope_ref` 取 C16 回执返回的 `confirmed_scope_ref`。97.5% 是使用率，1,210 人不能直接解释为增量。

### 一条能通过结构校验的错误路径

缺货步骤 S13 允许在 `monitoring_evaluation` 中使用 `calc_stock_08`。缺货步骤 S25 若把这个结构完整的 `ALLOW` 转交给缺货步骤 S26，目标与用途都已改变。受信适配器要按如下顺序处理。

1. 先核对账运行的明细权限与用途，再分别解析 `ds_store_sku_scope@1` 和 `ds_stock_close@1` 的输入契约、实读快照和检查要求。逐项产生受限使用判断并与各自对象绑定，不按数组位置配对。
2. 任一明确拒绝即停。只有可补证且还在期限内的缺项可等待。两份均允许时，按 `business_date`、`store_id`、`sku_id` 做一对一左连接，拒绝未匹配。重复键和缺失库存不得解释为零库存。
3. 独立控制量为两天合计 200 个组合日，仍要逐日核对象覆盖和唯一性。一天漏一行、另一天多一行也会凑成 200。连接后按新版本检查，禁止把两份输入许可转授给产物。

<a id="submit"></a>

## 稳定提交、查询与接管

具名任务的提交、查询、补充和取消由五个平台工具承担。它们已是正式契约，定义在[平台目录](../platform/contracts/platform.yaml)，说明见[平台工具](../platform/contracts/README.md#platform-tools)。目录规模统一表述为 76 个领域工具、77 组领域契约，另有 5 个平台工具，平台工具不计入领域工具。

**同一契约的两个投影**　每个平台工具同时有 MCP 工具和 HTTP 路径两个投影，入参、出参、错误码和鉴权完全相同。HTTP 路径与领域工具用同一条规则 `POST /api/<服务>/v<主版本>/<工具>`。只有 MCP 的宿主直接调用平台工具，不需要另外的任务入口。

| 平台工具 | 操作与阶段 | HTTP 投影 | 用途与最小条件 |
| --- | --- | --- | --- |
| `platform.list_refs` | read · P0 | `POST /api/platform/v1/list_refs` | 按类别列出调用者获准选择的定义版本，例如 `method_ref`、`requirement_ref`、`template_ref`。分页用 `limit` 与 `cursor` |
| `platform.get_task` | read · P0 | `POST /api/platform/v1/get_task` | 查任务或挂起操作的状态、等待原因、允许的下一步和结果引用。按当前受众重新校验权限，未完成不返回假数字 |
| `platform.cancel_task` | write · P0 | `POST /api/platform/v1/cancel_task` | 指定理由，停止新分派。已发生的外部动作不随之撤销，查实在途效果后才说明取消结果 |
| `platform.submit_task` | write · P1 | `POST /api/platform/v1/submit_task` | 提交已登记的具名流程，返回 `task_ref`。接入绑定须登记可提交的 `workflow_ref` |
| `platform.resolve_task` | write · P1 | `POST /api/platform/v1/resolve_task` | 为等待中的任务补充澄清、选择或人工处置结论。核对等待、版本与回答格式。不能用来提供批准 |

```text
POST /api/platform/v1/submit_task
```

```json
{
  "workflow_ref": "paid-daily-review@1",
  "inputs": {
    "baseline_date": "2026-06-01",
    "current_date": "2026-06-08",
    "time_zone": "Asia/Shanghai"
  },
  "idempotency_key": "req-paid-review-0608"
}
```

这是要点样例，字段以平台目录为准。三个写工具必带 `idempotency_key`，它是契约入参，MCP 与 HTTP 两个投影写法相同，不另用请求头。

**受理界线**　入口从受信委托解析主体、来源、用途、`template_ref`、发布组合和预算。确认有权等到指定时刻后，在本地事务登记业务请求、运行、计划和待启动事件。成功提交后才返回 `task_ref`、状态和 `poll_after`，HTTP 投影的状态码为 202。返回表示已受理，不表示已完成。`task_ref` 是对外的不透明引用。CP03 内部的 `run_id` 由平台与 `task_ref` 关联，调用方不需要也不能自填。

**挂起结果与任务的关系**　声明为 `async_capable` 的领域工具可以返回公共挂起结果，含 `schema_version: 1`、`status: PENDING`、`task_ref` 和 `poll_after`。P0 的任务记录只覆盖这种单个操作，不含多步流程。P1 的 `platform.submit_task` 才建立多步托管运行。两者都用 `platform.get_task` 取终态，单个操作的终态结果仍按原工具的输出结构校验。声明为 `sync` 的工具必须在期限内返回结果或错误。

**接管不是平台工具**　申请接管要核实目标资格、控制代次和预期行版本，属于人工处置。它由 `hi-api` 的受限管理接口提供，不进入 MCP 目录，内部落到 CP03 的 `TransferRunControl`。审批发起与批准结论走企业审批系统，也不经这五个工具。

**若响应丢失**　原入口用相同 `idempotency_key` 及相同规范化内容重查，重新核对查看权，返回原 `task_ref`。不同内容返回 `IDEMPOTENCY_CONFLICT`，HTTP 投影为 409。换宿主须从获授权的任务清单或稳定业务请求找回原任务，不能用新的聊天 ID 重启一份。所有变更命令均需请求键与版本核对。

### 客户可见操作与受信命令

入口只接收已准入的 `workflow_ref` 与参数，按权限翻译为 [CP03 的受信命令](control.md#ports)。`platform.submit_task` 对应 `StartRun`，`platform.get_task` 对应 `GetRun`，`platform.resolve_task` 对应 `ResumeRun`，`platform.cancel_task` 对应 `RequestCancel`。领域工具返回挂起结果时，由领域服务的入口调用 `OpenOperation` 建立只含单个操作的任务。这些都是业务语义端口。`platform.resolve_task` 只解除登记为可由调用者处置的等待，等待批准的任务只由企业审批系统的结论唤醒。用户、模板和宿主都接触不到引擎适配端口，不能领取任意步骤、延长租约或直接写检查点。表面相同的取消和接管操作也必须独立校验权限。

### 一次执行中的四种身份

- **请求人**　确认业务目标、期间与用途。身份或委托失效后停止受限操作。调度使用明确责任方和有效的持续授权。
- **目前控制方**　可依法补充输入、申请取消或接管。仅查看进度不需接管。转移控制不会把原人的数据权或签署权转给接手人。
- **工作身份**　Worker 按步骤领受限范围，受信分派端建立 `CallContext`，必填 `call_id`、`tenant_id`、主体、用途和截止时间。托管步骤另带 `run_id`、`step_id`、`attempt_id`、`delegation_ref` 与 `budget_ref`，这些字段在直调时可以不带。保留原主体、用途、宿主绑定与追踪。禁止向工具参数添入自报权限。
- **核验和对账身份**　经独立授权查验待核物或已接受的外部操作。原宿主下线不影响获授权核实，撤销原委托也不能成为重新执行的理由。

<a id="payment"></a>

## 支付日报如何在补数后恢复

6 月 9 日的任务比较 6 月 1 日和 8 日。上海时间 08:20，数据水位已到，但两日各两个首访渠道，应有四组，只到三组。此时宣告“转化率下降”会误导运营。

```mermaid
flowchart TB
  A["08:20 · P02 快照 41<br/>缺 B 渠道，BLOCK"] --> B["P05 持久等待，行版本 6"]
  B --> C{"截止前已核实补数<br/>且授权仍有效？"}
  C -->|是| D["08:45 · P06 快照 42<br/>恢复运行，行版本 7"]
  C -->|已到 09:00 或撤权| X["关闭旧等待，记录阻断原因"]
  C -->|未到期且仍缺数据| B
  D --> E["P07–10 重新规划、取数、核来源和结果键"]
  E -->|证据通过| F["P12–13 比较与复核"]
  F -->|08:46 复核通过| G["交付分析结果与三份证据"]
  A --> I["P03 登记来源事故"]
  E -->|来源与结果键均通过| J["P11 关闭来源事故"]
  I --> J
  G --> K["P14–16 独立判断经营告警"]
  J --> K
```

P05 的 `next_review_at` 是 08:25，表示计划复查时间。样本在 08:45 收到补数依据。09:00 是这次等待的排他截止，过期不能唤醒。图中只展开这次重算成功的分支。校验未通过时，按[等待与取消的竞争规则](#race)处理。

### 同一条时间线有六个运行

| 责任与步骤 | 交付到哪里 | 与其他运行的关系 |
| --- | --- | --- |
| 分析 P01–02、P05–10、P12–13 | `run_42` 取得分析和三份有效质量证据 | 不必等监控关单即可完成比较 |
| 监控 P03–04、P11、P14–16 | 先登来源事故，补齐后再判经营告警 | P11 只关闭来源事故。P15 判为 CRITICAL |
| 制稿 P17–21 | 表格、冻结报告和另行核验的短正文 | 有合格分析才可成稿，不内含发送 |
| 交付 P22–23 | 先登记命令并核批准，提交指定目标 | 外部状态不明时保持未决 |
| 查账 P24–25 | 核实同一消息确已送达 | 原动作账接收证据，不获重发权 |
| 研究 P26–27 | 补查同期事件与原文 | 可以补充假设，不能改写已送达的报告 |

**读图原则**　样本编号是观察顺序。跨运行的前置条件要转成受信事件、核准产物引用或具名任务关联。监控失败不能让分析身份获得监控写入权，也不能让两笔运行共用一张执行租约。

### 为何已预检还要再查来源

P01–02 以 `snap_paid_41` 判断能否开始。P06 收到 `evt_paid_complete_42` 只允许重新规划。P08 读取之后，P09 才针对实际读到的 `snap_paid_42` 核验四组是否到齐。预检结果和补数通知都不能替代这次核验。

[支付样本](../scenarios/payment.yaml)中的 `run_42` 是稳定运行号。快照 41、42 与运行号的数字没有绑定关系。时间线还包含监控、制稿、交付、查账和调查的独立运行。

<a id="execution"></a>

## 运行状态与 Worker 提交点

`data.query` 成功且 Dataset 已 READY，只能证明取得数据。质量仍可能 BLOCK。消息若只收到 ACCEPTED，送达目标仍需查证。三类状态必须各自保存。

| 运行状态 | 何时进入 | 后续责任 |
| --- | --- | --- |
| `PENDING`、`RUNNING` | 已登记，准备或正在推进 | 检查前置，派发有资格的节点 |
| `WAITING_INPUT` | 指标、目标或必要参数有分歧 | 核实答题人和问题版本，重新验证回答 |
| `WAITING_DATA` | 等分区、水位或观察期成熟 | 限期核实新来源，只重建受影响步骤 |
| `WAITING_APPROVAL` | 确切内容、受众或业务操作待批 | 验批准方、有效期、版本与适用范围 |
| `WAITING_RECONCILIATION` | 后端或外部目标是否受理仍不明 | 保留原操作与未决预留。到期升级查证 |
| `SUCCEEDED` | 目标所要求的证据全部成立 | 冻结交付清单，后续修订另建关联 |
| `PARTIAL` | 允许拆分且有独立合格分项，关键效果均已查明 | 列明完成、未完成与原因。日报禁止此类局部交付 |
| `BLOCKED`、`FAILED`、`CANCELLED` | 业务前提不成立、技术恢复耗尽、取消已落实 | 分别保存理由与实际效果。禁止覆盖终态 |

**有并行分支时**　每个等待都有独立责任人、条件与期限。只要还有可推进的分支，运行维持 RUNNING。全部等待时优先显示未决效果、批准、输入、数据，同时列出其余等待，避免漏处理。

**三道判定**　CP02 `Authorize` 先核对当前权限。质量服务依对象签发 PASS、WARN 或 BLOCK，质量服务自身的调用只经 `Authorize`，不经 `CheckUse`。消费入口由服务端调用 `CheckUse`，对本次用途作 ALLOW、WAIT 或 DENY 决定，它经质量服务的只读内部接口 `GetAttestation` 读取结论。编排器只负责请求检查，强制只在消费入口这一处。允许核验身份读取待核对象，正式消费仍须符合全部条件。等待策略决定是否保留可恢复状态。

### 一个常见的错误转换

`quality.check_readiness` 可以执行成功并返回 BLOCK。此时已成功取得一份“不能使用”的证据。平台应记录核验结果，停止正式消费。若有恢复条件及截止才开等待，否则阻断。反复把 BLOCK 当作网络错误重试，会消耗预算且无法补齐分区。

### 领取、执行、采纳与恢复

最难处理的时刻是“服务已完成，Worker 尚未保存结果”。将领取、实际执行和采用结果分开，为每个中断点保留能查明真相的依据。

```text
事务前　调度端按候选步骤及预期版本取得 CP05 预留凭据
事务 A　条件领取步骤 → 绑定预留凭据、尝试、租期与稳定提交键
事务外　分派受控操作 → 领域自行提交 → 取回结果清单
事务 B　重验执行权 → 采用检查点、状态、审计与待投事件
事务后　可靠投递 → 消费去重 → 唤醒后继步骤
```

| 中断位置 | 重启后先查什么 | 怎样继续 |
| --- | --- | --- |
| 预留后、提交前 | 受控分派记录和后端提交键 | 能证明未提交才释放相应额度，按政策重新领取 |
| 提交后、未得到后端号 | 原提交键、执行方与所属账户 | `ReconcileJob` 查明原作业。无法查证就隔离 |
| 服务提交成功、检查点缺失 | 同键的权威结果与清单 | 重新核验来源、时效和使用权，采用合法结果 |
| 检查点成功、通知未发 | 本地 Outbox 和已提交状态 | 重投同一事件。消费者按身份去重 |
| 旧进程持迟到结果 | 目前租期、执行代次和输入版本 | 旧输出隔离。真实外部回执交原动作账核实 |

**事务边界**　A、B 只保证各自本地原子性。`ClaimStep` 属于引擎适配端口，由 CP03 的自建适配器内部选择候选，先在事务外按租户、运行、计划、步骤、预期领取代次和分项向 CP05 申请。A 内重验行版本、就绪条件、取消状态和预留有效期。失败的竞争者不能直接释放同键预留，先查获胜尝试是否已绑定。过期只停止新分派，核实未被采用且不可能迟到提交后才归还。领域自有结果、提交键与待投事件在领域事务中登记。网络、模型和长查询均位于事务外。

**有限重试**　短步骤可演练 60 秒租约、20 秒续租。明确可重试的只读故障最多三次总尝试，重试分别随机等待 0–1、0–2 秒，尊重更长的服务提示和总期限。结果未知先查证。权限失败、错版和质量阻断另行处理。

**如何避免旧进程越权提交**　步骤领取后的每次有副作用写入，都要求领域方核实当前提交资格或等效条件。只在最后写检查点时才挡租约过期的进程，无法拦住它已送出的外部消息。

**三种并发控制分别验**　CP03 的 `fence` 针对一次步骤领取，与 `ClaimStep`、`RenewLease` 同属引擎适配端口，只存在于自建适配器。换用持久工作流引擎时由引擎自身的等价机制替代，业务语义端口 `CommitStep` 的采纳条件不变。领域的生产代次决定哪个执行能提交[权威清单](service.md#registration)。目标的条件版本与业务请求键保护真实外部效果。重领步骤不能跳过后两项，更不能重置提交键。若旧尝试已经交给后端，新尝试先查原账，只有能排除重复生效才续办。

### 检查点和需要重建的查询索引

| 记录 | 最少要保留的内容 | 并发与查询条件 |
| --- | --- | --- |
| `cp_run` | 发起来源、主体、目的、目标、发布、控制方、期限、取消、版本 | 租户内的稳定来源、主体及请求键唯一，另核对内容摘要 |
| `cp_plan_revision` | 图摘要、被替代步骤与必要角色映射 | 每次只采用一个当前计划代次 |
| `cp_step` | 操作、输入清单、状态、提交键、可领取时间、代次 | 查就绪队列、重试时间及提交键 |
| `cp_step_edge` | 前置、后置、数据和证据角色、必要性、条件版本 | 前向找受影响范围，反向验汇合 |
| `cp_attempt` | 尝试、执行者、执行代次、租期、故障与用量 | 同步骤同代次唯一，按租约到期查失联 |
| `cp_job_link` | 子作业、执行方、原提交键、后端号和核实时间 | 执行方及原提交键防重，查未决时长 |
| `cp_checkpoint` | 已采用的结果、输入摘要、证据及提交代次 | 同一步骤最多一份已采用成功清单 |
| `cp_wait` | 条件、对象、负责方、截止、等待代次和胜出事件 | 按对象及期限查找，同一代次只唤醒一次 |
| `cp_transition` | 顺序号、状态变更、事件、责任与原因 | 仅追加。由变更序号支持增量查看 |

**共同约束**　所有数据按租户隔离，步骤键带 `tenant_id + run_id + step_id`。尝试和子作业不能脱离归属。建议另设受理及控制命令防重记录，保存规范化请求摘要、原处理结果与保留期限。仅有行版本无法辨认响应丢失后的同一请求。

**存放界线**　CP04 负责调度、触发及事件协议。生产方在本地写 Outbox，消费方在本地记 Inbox。CP06 追踪跨域依赖，原始报告和外部效果由各自服务管理。控制库不复制聊天、令牌、数据明细或大文件。

<a id="race"></a>

## 补数、超时、接管和取消发生竞争

08:20:02，P05 保存 `wait_paid_partition_41`，运行记录的行版本为 6。08:45，P06 收到快照 42 的线索。即使两个唤醒器和旧客户端同时行动，也只能采用一份有效结果。

### 哪个版本在防止哪种错误

| 判断依据 | 防止的问题 | 必须怎么核对 |
| --- | --- | --- |
| 运行记录的行版本 | 超时、取消及唤醒相互覆盖 | 先校验权限及查已处理请求，再锁运行、锁等待，重读最新状态 |
| 控制代次 | 交接后旧 Agent 仍发命令 | 宿主控制请求同时核对控制方和行版本。源事件按自身可信身份处理 |
| 等待 ID 与代次 | 旧补数信号误唤醒新等待 | 信号只提供线索，回源核实对象、窗口、版本和缺口 |
| 计划代次 | 旧成功节点被误用于新计划 | 固定每个必要输出角色对应的精确步骤及快照 |
| 执行代次 `fence` | 过期的 Worker 覆盖新结果 | 领取时递增，采用时核对当前代次、租期、取消及输入摘要 |

### 本例的决胜顺序

1. **严格早于截止**　依可信数据库时间在持锁后做最后条件写入。等待仍开放、未取消、授权有效且 `now < deadline` 才可采用唤醒。恰好 09:00 到达按到期处理，不能以事件较早发生为理由改写终态。
2. **重建受影响范围**　沿依赖图找传递后继，撤销旧提交资格。将版本 6 更新到 7，原子保存唯一获胜事件、新计划代次、新步骤与启动记录。P06 从 plan 重做，41 版 BLOCK 仍保留。
3. **重复与晚到**　同键重送读原结果。另一事件撞到已关闭等待时只记录。取消在新计划建立后到达，仍可停止尚未提交工作。若已有不可逆效果，按真实结果查账。

09:00 仍缺 B 时，原任务按约定 BLOCKED。09:03 补齐须另建经批准的关联运行。重试保持原输入及提交键，换快照重算则要新步骤与新计算键。

**接管时**　若另一宿主已先完成接管，行版本可能已超过 6。唤醒器需重读并核对等待仍属同代次。6 → 7 只代表样本未受其他更新干扰的路径。

<details>
<summary>查看五种到达顺序下的可观察结果</summary>

| 情境与触发顺序 | 判定 | 必须核对 | 可见结果与后续 |
| --- | --- | --- | --- |
| 双重唤醒<br>08:45 事件送达两次，首次响应丢失 | RUNNING | 版本 6 → 7，原等待只有一个胜出事件。后到者读取原结果。 | 1 代新计划<br>原分析运行 |
| 取消先到<br>取消已有效提交，且确认没有在途效果 | CANCELLED | 等待关闭。后续信号只留审计，不能恢复新分支。 | 0 代新计划<br>原运行封存 |
| 刚好到期<br>数据在 09:00:00 才核实，已达边界 | BLOCKED | 即使事件标记 08:59:59，也须按最后可信时间判断。 | 0 代新计划<br>另行获授权重跑 |
| 接管竞争<br>两位有权接手的人同时持原控制代次 | 控制转移一次 | 胜方更新行版本及控制代次。旧端取消失效。补数由受信端重读最新版本，再核实等待。 | 0 次重派<br>原运行继续 |
| 送出后取消<br>远端已可能接收，原端又要求取消 | WAITING_RECONCILIATION | 保留取消请求。查 op_paid_report_01，未确认前不能宣告撤回或新建交付。 | 0 次重送<br>独立对账 |

</details>

<a id="month"></a>

## 月报如何并行、汇合与部分交付

[华东月报的标准参数](contracts.md#month)按 01–14 编号。本节只规定依赖、调度和完成判据。对齐金额的业务约束见[月报基准](service.md#month)。

```text
01  确认关系与分解路径
02 → 04 月整体取数      ∥      03 → 05 月渠道取数
06  共用来源核验 → 07 整体键、08 渠道键
09 → 10 月金额比较与复核
11 → 12 人数 × 人均     ∥      13 → 14 渠道分解
按必要输出角色汇合，才交制稿
```

| 步序 | 编排方式 | 必须保存的交接 |
| --- | --- | --- |
| 01 | 查语义关系，核准方法与分解路径 | `semantic.get_metric_relationship` 的输出补充返回 `path_ref`，供 `analytics.attribution` 使用 |
| 02–05 | 两支先规划，确认同组后才各自读取 | 总表 `ds_east_total@1` 有两行，渠道表 `ds_east_channel@1` 有四行 |
| 06–08 | 同一要求确能覆盖共同来源时共用第 06 步 | 分别校验整体表的两个月份键和渠道表的四组“月份 × 渠道”键，各有独立依据 |
| 09–10 | 整体通过后用 `analytics.trend@2` 比较金额 | 取得 `an_east_month@1` 和计算复核。渠道分支不能自行另算基期 |
| 11–14 | 两路分解可并行，分别复核 | 人数路径需整体，渠道路径另需渠道表。二者共用获验比较 |

**哪些步骤可以提前**　07 通过且 06 覆盖整体后，09 可以先做。13 还须等待 08 及 10。图中以易读次序展示，实际按依赖放行。两路复核全数达标后才可交完整解释。只缺可选背景材料，可省略相关假设。

### 汇合检查

一个旧总表成功，加上一个新渠道表成功，仍可能说错下降原因。汇合要逐项比对这次计划所需要的产物、共同范围和质量依据。

### 绑定两份可比较的数据

1. CP03 在 `run_east_07` 固定计划代次、整体及渠道角色、共同期间和可知截止。语义服务先在全企业历史找首次有效支付月，再依支付时的收货地限制华东。先筛地区会把六月误算为 530 元。
2. 数据服务借受信内部 `BindPlan` 协调快照组 `sg_east_07`，两支各有步骤和提交键。`snapshot_group_ref` 不可作为 `semantic.generate_query@1` 的自定义入参。
3. 核实共同来源的实读清单 `snap_east_07`。口径、全局身份、期间、时区、截止与收货地要求相同，只有核准的分组与投影可不同。渠道若另加 App 筛选，即使批次一致也不能解释全站差额。
4. 旧来源能稳定重读时，仅补算缺失分支。若批次已更换且无法重读，建立新组，重做所有依赖旧输入的必要分支。失效的旧成功保留供查证。

| 交付角色 | 必须核回的事实 | 应拒绝的结果 |
| --- | --- | --- |
| 月总额比较 | 5 月 400 元，6 月 330 元，少 70 元，降幅 17.5% | 完整自然月 31 天对 30 天，不能擅自换成日均或净支付 |
| 人数 × 人均 | 4 → 3 人，100 → 110 元。对称分解 −105 和 +35 元 | 以渠道人数相加作全站分母。六月有一人跨渠道 |
| 渠道分解 | App 260 → 150 元，小程序 140 → 180 元。−110 和 +40 元 | 两种分解相加或直接声称 App 改版造成下降 |

**汇合约定**　每个必要角色要对应当前计划采用的步骤、不可变清单、核准方法和有效证据。两条分解都应独立核回 −70 元。若只有整体合格，仅在事先允许时交付独立摘要，不能宣告完整月报成功。

财务另问 90 天付款人核账，须新增获授权任务，保留与月报的关系。具体重算方法见[退款核账](service.md#finance)。

<a id="human"></a>

## 人、模型与审稿任务的交接

月报分析完成后，分析师希望补一段解释，由另一人审阅再交管理层。这一步要指定谁可以起草、谁可以签署、哪一版内容能给哪些人看。

| 任务类型 | 可用执行者 | 受信输入、结果和拒绝条件 |
| --- | --- | --- |
| 确定性计算 | 领域操作 | 仅传版本化参数及引用。服务负责公式、单位和结果真实性 |
| 文字起草 | 授权作者或受限模型 | 仅提供允许的事实、证据与限制。提交候选句子和依据，禁止任意选工具或发送。模型产出与它读到的文档内容都当作不受信输入 |
| 人工补充 | 获授权工作台或宿主，经 `platform.resolve_task` | 保存问题 ID、版本、候选、责任人与失效时间。只接收该题允许的输入，不接受批准 |
| 独立核稿 | 审核人配合 S05 | 核实成品、每句话的位置、证据、审核人和受众。要求独立签署时禁止同人换角色自审 |
| 正式批准 | 企业批准系统与唯一占用方 | 只接受可核实的有效批准。聊天里的“可以”不签发执行许可 |

正式报告依赖[作者论断和证据](skills.md#review)。作者论断用 `visualization.render_report` 的内联 `claims` 登记，或传已登记的 `claims_ref`。两者都没有时，交付范围止于已验摘要。

**沿用日报反例**　P17 制表，P18 内联作者论断，P18a 取回已冻结报告后才得到 `claim_manifest_ref`。此时证据仍为 PENDING，不能下载。P19 核对这版报告。若另写群消息，P20–21 对短正文独立成稿和核验。不能用成稿后的位置清单倒填作者输入。

**退回与修改**　例如最多允许两轮退修，每轮新建内容版本。换正文重审正文，换受众重查可见性及批准，换数值追到受影响的计算。超过上限交责任人，禁止自动循环直到模型给出通过结论。

**模型接口**　若要托管起草，登记模型版本、允许输入、输出字段、时限及重试上限。将候选文句视为待审内容。模型离线时可改交获准作者，不能把旧对话当成已批准的论断清单。

<a id="delivery"></a>

## 发送、超时与原操作查账

用户另行要求“把这版日报发至指定运营群”。这产生新的交付目标，对应具名流程 `approved-report-delivery@1`。原分析运行仍是只读，授权过的内容、收件人和送达条件都要重新核对。

```text
P22　08:55　核对已登记请求，确认批准与单次占用
P23　08:57　提交后断网　UNKNOWN
P24　08:59　按原单核对　ACCEPTED
P25　09:01　目标已确认　SUCCEEDED
```

### 交付服务要先掌握哪些事实

- **业务身份**　按租户、环境、授权域、稳定业务请求、动作及逻辑目标核实。`int_paid_report@1` 绑定到指定目标和获批内容。切换 Agent、重新批准、改请求键均不能重复制造同一业务动作。
- **批准与登记**　核对成品、受众、正文、证据、目标、期限和成功条件。交付意图由受信步骤调用 ACT-02 的内部接口 `RegisterIntent` 登记并保存，编排器是提交方。批准在流程进入等待后经企业审批系统取得，模型、宿主和 `platform.resolve_task` 都不能提供。P22 只允许一次外部效果。全部执行入口汇聚到 ACT-03，它先按双键登记待占用命令，经 `ApprovalClaimPort` 取得[唯一占用凭据](control.md#approval)后才在本地登记操作、分项、待投与审计。首期由 CP02 的审批占用账原子占用，企业审批系统提供原子占用能力时切换适配器。ACT-04 在目标提交前记录真实尝试。
- **不明提交**　P23 超时，保留业务幂等键 `idem_paid_report_0608` 和操作号 `op_paid_report_01`。结果未知用成功响应里的 `UNKNOWN` 状态表达，不是错误码。在获授权的独立查账运行中，P24、P25 都只调 `action.get_task_status`。受理不能证明送达，送达指定群也不能证明每人已读。

### 取消、升级和补偿

取消停止尚未提交的部分。已送出或状态不明的操作仍查原账。无法核实时冻结重送、指定责任人和下次核对时间。只有在权威证据确定未受理且原请求不可能迟到生效、授权及渠道重试保证仍有效时，才可按原操作受控重试。

若已生效，依真实效果结案。撤回、更正和补偿需要新的明确意图、批准及关联操作，保留原始结果。平台不承诺能把已送达的消息回滚。

### 谁结束这次交付

查账流程拿到可信回执后，交付服务按原操作及目标验证、去重，更新效果账并发出事件。CP03 核对原等待及成功条件后，才以这份证据结束交付运行。可见性延迟期间查无记录仍属未知。样本在提交两分钟后首次查询。长时间未决须按渠道规则转人工。

<a id="campaign"></a>

## 八万元投放的五段工作

投放规划从 7 月开始，8 月生效，9 月才能核对用量。跨月历程可共用决策和回执引用，规划与复盘按授权直调，执行、案例整理和发布分别提交具名流程。每段依目标、身份及有效期单独验收。

| 角色与时间 | 要推进的工作 | 这一步能够证明什么 |
| --- | --- | --- |
| C01–C11　7 月 28 日规划 | 25 个候选，核对候选集和计算，并行评估两个方案的回报和风险 | 搜索 5 万、信息流 3 万为建议，基准 1,250 人、承压 930 人。`decision.optimize` 返回 `search_ref`，`decision.compare_strategies` 返回表示建议的 `decision_ref`。仍待业务选择与独立批准 |
| C11a–C16　7 月 30 日至 8 月 1 日执行 | 业务选择登记为 `choice_ref`。先登记变更并锁定获批条件，提交前重取账户与政策，核对预期版本及正式裁决 | 执行入口只接受 `choice_ref`。7 月 31 日 ACCEPTED，8 月 1 日 00:01 才核实 APPLIED |
| C17–C19　9 月 3 日复盘 | 核实生效上限、结算额、观察期间及实绩 | 上限 8 万，结算 4.9 万与 2.9 万，利用率 97.5%。归属首付 1,210 人，增量未知 |
| C19a–C21　9 月 8 日整理 | 核实保留依据、敏感信息与适用范围 | 已验案例进入待发布审核，不能直接进入共享知识 |
| C21a–C23　9 月 10 日发布 | 另验发布批准与受众，登记共享版本 | 索引仍为 PENDING。发布记录成立不代表检索已可用 |

### 两项写入不能直接分给两个 Worker

独立压力演练假定原配置为 4 万与 4 万，改为 5 万与 3 万，并要求全程不超过 8 万且承压至少 900 人。先增加搜索会短暂达 9 万。先降低信息流，承压变成 `660 × 0.6 + 450 = 846` 人。

因此两项要在目标端按预期账户版本整体切换，或先在不可见区暂存再一次启用。缺此能力时零提交。两个渠道各有核对依据，失联时整组冻结并查原变更单。

**同名概念要分开**　C15 的 `action.trigger_workflow` 调用已批准的外部业务流程，入参用 `target_workflow_ref` 指明目标系统里的流程定义，不再叫 `workflow_ref`。`wf_budget_aug_01` 是目标系统实例。平台自身以 `run_budget_apply_01` 管理执行，以 `op_budget_aug_01` 核实外部效果。本平台的具名任务用 `workflow_ref` 标识，经 `platform.submit_task` 提交，由受信入口调用 CP03 `StartRun`。三种标识分开登记，目标回调只更新相应效果，禁止按操作名递归启动原模板。

**为何分开复盘**　等到观察窗成熟再由获权分析师按实际生效范围发起复盘，不必让提交工作持续占用一个月。`C19` 可确认使用率，对因果增量和未成熟财务结果保留限制。不得以 1,210 人除以规划的 1,250 人宣称已完成 96.8% 的增量目标。

<details>
<summary>三份场景的 19 处跨角色交接，按 needs 标明首次移交，直调只列场景角色。每一处都要核对接收权限和证据。“门店缺货”各行的 S 编号是缺货步骤</summary>

| 场景与步骤 | 提供方 → 接收方（托管运行号或直调角色） | 证据与重新核对 | 交付限制 |
| --- | --- | --- | --- |
| 支付日报 P02 → P03 | `run_42` → `run_paid_monitor_42` | 来源核验 BLOCK 和缺分区<br>监控身份核实快照及缺项 | 只开来源事故，禁止判为经营下降 |
| 支付日报 P10 → P11 | `run_42` → `run_paid_monitor_42` | 42 版键、范围与来源证据<br>核对原事故及补齐批次 | 保留原事故，不提前关闭 |
| 支付日报 P13 → P14 | `run_42` → `run_paid_monitor_42` | calc_42 和可使用的复核证据<br>重新核实用途、主体、事实时点 | 不建立正式政策判定事实 |
| 支付日报 P13 → P17 | `run_42` → 直调 `report` | 核准计算和控制量<br>重验受众、总计口径及模板 | 不得生成可对外交付的表格 |
| 支付日报 P19 → P21a | 直调 `report` → `run_paid_delivery_01` | 指定报告成品和核稿结果<br>核对报告版本、受众及有效期 | 报告改版重新核稿，冻结旧批准 |
| 支付日报 P21 → P21a | 直调 `report` → `run_paid_delivery_01` | 短正文与对应核验<br>报告和正文一并核实，检查精确意图 | 只通过其中一项不得送出 |
| 支付日报 P23 → P24 | `run_paid_delivery_01` → 直调 `receipt` | 原 operation_id 与未决分项<br>独立授权按原操作查账 | UNKNOWN 或 ACCEPTED 严禁重送 |
| 支付日报 P13 → P26 | `run_42` → 直调 `research` | 获准的期间与调查问题<br>按可知时间、用途和检索范围查线索 | 不能把配置覆盖当曝光或因果 |
| 门店缺货 S02 → S13 | `run_stock_setup` → `run_stock_mon_08` | 已生效监控配置与范围<br>核对业务窗口仍适用 | 无有效配置禁止推进正式监控 |
| 门店缺货 S12 → S13 | 直调 `review` → `run_stock_mon_08` | 缺货比较与同版核验证据<br>按监控用途 CheckUse | 未获使用许可时停止告警判定 |
| 门店缺货 S03 → S18 | `run_stock_setup` → `run_stock_mon_08` | 订阅版本、责任人及生效窗口<br>核实事件、对象和订阅现况 | 已停用或范围不符禁止产生新意图 |
| 门店缺货 S18 → S18a | `run_stock_mon_08` → `run_stock_ticket_01` | 匹配结果与获授权目标<br>限定工单受众和内容模板 | 不得以通知资格代替建单批准 |
| 门店缺货 S12 → S19 | 直调 `review` → `run_stock_ticket_01` | 已核实的缺货结果与限制<br>核对正文事实依据和内容位置 | 无证据不得写入工单 |
| 门店缺货 S12 → S25 | 直调 `review` → 直调 `audit` | 缺货分析引用和范围<br>另验明细对账身份及数据可见范围 | 只有摘要权不得取得明细 |
| 门店缺货 S10 → S32 | 直调 `review` → 直调 `audit` | 原 Dataset 与重建样本<br>核对版本、共同键及两条独立路径 | 列明差异，不重开原工单 |
| 投放预算 C11 → C11a | 直调 `plan` → `run_budget_apply_01` | 受审方案与候选依据<br>另核实变更单、账户、有效期及批准 | 仅有推荐不得实际调整 |
| 投放预算 C16 → C17 | `run_budget_apply_01` → 直调 `review` | APPLIED 回执与生效范围<br>核对观察时间、作用账户及分项 | 只有受理证明时禁止推算实际用量 |
| 投放预算 C19 → C19a | 直调 `review` → `run_budget_case_01` | 获准复盘结果及限制<br>核准留存目的、期限和敏感数据 | 无留存依据不写入案例 |
| 投放预算 C21 → C21a | `run_budget_case_01` → `run_budget_pub_01` | 待发布案例与版本摘要<br>核准指定受众、内容、发布期限 | 案例入库后仍不可擅自共享 |

</details>

<a id="joint"></a>

## 多专家联合规划的托管父运行

[多专家协作](../agents/README.md#coordination)的预算题要五种专业责任各出证据，再合成一份审阅稿。宿主的子 Agent 和后台运行不能携带个人委托直接调用平台，所以这类协作不在宿主里拼装，统一走具名流程 `budget-joint-planning@1`。下面是要点样例，字段关系与[第一份定义](#definition)相同。

```yaml
workflow_ref: budget-joint-planning@1
owner_ref: growth-planning
purpose: campaign_planning
template_ref: campaign-planner@1
skill_refs:
  - demand-forecasting@1.0.0
  - rule-validation@1.0.0
  - scenario-analysis@1.0.0
  - strategy-optimization@1.0.0
  - report-generation@1.0.0
  - report-review@1.0.0
input_contract: budget-planning-request@1
children:
  A: {role: demand,   template_ref: marketing-strategist@1, share: 25}
  B: {role: policy,   template_ref: risk-analyst@1,         share: 10}
  C: {role: response, template_ref: research-analyst@1,     share: 25}
  D: {role: decision, template_ref: campaign-planner@1,     share: 25, needs: [A, B, C]}
  E: {role: draft,    template_ref: report-author@1,        share: 15, needs: [D]}
  E_review: {role: review, template_ref: report-reviewer@1, needs: [E], independent_of: E}
budget_policy_ref: planning-compute@1
deliverable:
  goal: internal_review_draft
  required_roles: [demand, policy, response, decision, draft, review]
  partial_allowed: false
external_delivery: deny
```

| 要点 | 规定 |
| --- | --- |
| 提交与跟进 | 前台主 Agent 澄清题目后经 `platform.submit_task` 提交，拿到一个 `task_ref`。进度用 `platform.get_task` 查，澄清与业务选择用 `platform.resolve_task` 补充 |
| 步骤身份 | 每组子步骤以平台步骤身份在原委托内调用，各自受所绑定专家模板的工具上限约束。发布时按子步骤模板分别检查 Skill 和操作。父流程的六项 Skill 是各分支的并集，不扩充提交模板。C 只读受审响应研究，缺失时不隐式启动新实验。宿主不能代用子步骤权限 |
| 依赖与并行 | A、B、C 可并行。D 等三者的证据都可核验后才开始。E 只取 D 的已审汇总，复核与起草身份相互独立 |
| 汇合 | 按必要角色逐项核对当前计划采用的步骤、清单和有效证据。迟到的子结果不能覆盖已冻结稿件。前提变化时按依赖图重做受影响的 B、D、E |
| 终点 | 止于内部审阅稿。`decision.optimize` 产出 `search_ref`，`decision.compare_strategies` 产出表示建议的 `decision_ref`。业务选择登记为 `choice_ref` 之后，另行提交执行流程，本流程没有任何 `managed` 执行步骤 |
| 子 Agent 的位置 | 宿主可以让子 Agent 检查审阅稿摘录的措辞，它只读主 Agent 给的已核准文字，不调用平台，不计入本流程的步骤 |

### 预算与对账

一次联合规划有两本账，各有一个控制方，互不代管。

| 账 | 控制方 | 计量内容 | 超限处理 |
| --- | --- | --- | --- |
| 平台侧用量 | [CP05](control.md#cp05) | 扫描字节、执行时间、后端槽，以及平台步骤自己发起的模型调用。父运行受理时按 `budget_policy_ref` 预留总额，子步骤按 `share` 从父项分配，经 `Reserve` 与 `Settle` 结算 | 返回 `BUDGET_EXCEEDED`，停止新分派。未决预留保留到查明 |
| 宿主模型费用 | 宿主 | 宿主自己的模型调用、轮次和输入长度，包括主 Agent 澄清、解读和子 Agent 的文字检查 | 宿主停止本地推理。已受理的托管任务不受影响，继续按平台预算运行 |

两本账用 `task_ref` 对账。宿主把 `task_ref` 写进自己的模型用量记录。CP07 保存 `task_ref`、`host_ref`、主体与用途的关联。成本报表按 `task_ref` 把 CP05 的结算额和宿主导出的用量并列，得到每份合格交付的总成本。宿主申报的数字不受信，只用于成本核算，不参与 CP05 的放行判定，也不能用来申请提高平台额度。两边差异由宿主团队与自己的模型账单核对。营销预算 8 万元是业务金额，由业务审批和执行账管理，不在这两本账内。

<a id="events"></a>

## 调度、事件与等待的衔接

CP04 解决“哪个业务窗口应该触发、发生了什么”。CP03 解决“这次工作到哪里、下一步是否具备条件”。事件可以重送，每个等待代次只接受一次有效唤醒。

### 08:20 到底谁启动日报

在 CP04 登记一份计划，含稳定计划 ID、时区、日历版、业务窗口、目的、负责人、期限与漏跑政策。若已有企业调度器，让它成为唯一时间来源，只承担日历触发，转交 CP04 核验。步骤推进、等待、重试和恢复不交给它。DeerFlow 不再为同一业务窗安排第二份调度。

| 环节 | 一致性要求 | 具体处置 |
| --- | --- | --- |
| 产生触发 | 租户、稳定计划、逻辑窗口、目的和显式重算批次唯一 | 版本切换不会创造新窗口。用 `trigger_id` 作启动键，断线后查原运行 |
| 产生事件 | 来源事务内保存状态与待投事件 | 传输失败重投同一事件。更正发新事件，保留因果来源 |
| 接收事件 | 以消费方、处理范围、生产者和事件 ID 去重 | 同 ID 不同内容隔离。通知只提供对象引用，使用方回到权威来源核实 |
| 事件早于等待 | 事件先持久登记，开等待后立即重查一次条件 | 比对最新清单与已收信号，另有到期扫描补漏。禁止永远等下一封通知 |
| 事件晚于截止 | 按可信时间核对等待代次与状态 | 不能覆盖终态。按授权另开更正或重跑任务 |

**补跑与乱序**　按计划选 `REPLAY_EACH`、`LATEST_ONLY` 或 `SKIP`，记录未处理窗口。历史重跑默认禁止外发。事件若按类型过滤，看到修订 1 和 3 要回源确认 2 是否相关。分开保存传输位置、对象修订和业务处理进度。

**暂停语义**　停调度只阻止新触发。停订阅阻止新的通报意图。在途作业按核准政策继续或停止，既有外部动作仍查账。日历遇夏令时间缺口或重复时刻，要在发布前指定处理方式。

**事件去重之外还有业务去重**　若用户同时手动要求“再跑一次”，先判断是查看原业务窗、重算一版，还是新增交付。确认重算时建立关联批次，旧的发送意图不因新 `run_id` 而重建。

<a id="capacity"></a>

## 并行度、预留和容量估算

所有依赖都满足，只代表节点已可申请执行。CP05 还要验证整个工作预算。两支查询都能单独跑，未必能同时跑。

### 用月报两支读取演算

父任务扫描上限为 10 GiB。每个维度都要满足“已结算量 + 未核销预留 + 本次申请 ≤ 上限”。以下为容量演练值，与日报样本单次 1 MiB 限制分开。

| 发生什么事 | 已结算 | 未核销 | 可以安排 B 的 4 GiB 吗 |
| --- | --- | --- | --- |
| 原已用 2，A 申请 6 | 2 | 6 | 不可。2 + 6 + 4 超过 10 |
| A 失联，提交情况不明 | 2 | 6 | 不可。空闲执行槽可释放，未明用量仍保留 |
| A 已结束，最终读数 3 | 5 | 0 | 可以。剩余 5，足以安排 B |
| B 已预留 4，A 的终账重送 | 5 | 4 | 可用仅 1。不能重复扣款或归还 |

### Worker 要依什么扩容

- **分开计量**　扫描字节数、后端槽、平台步骤的模型 token、执行时间和对外提交次数各有上限。子任务额度从父项分配。宿主自己的模型费用由宿主限制，按 `task_ref` 与平台账对账，见[预算与对账](#joint)。营销预算 8 万元由业务审批及执行账管理，CP05 只管平台资源。`budget_ref` 指预算额度，预留记录用 `reservation_ref`。
- **分开排队**　互动、批量、诊断和未决对账各有保留能力。依最老等待、剩余期限、租户和后端容量决定可领取数。切勿用增加 Worker 副本突破数仓并发上限。
- **先验算容量**　40 份日报各读两次，每次 15 秒，目标利用率 60%。600 秒窗口需要 `ceil(1200 / 360) = 4` 个查询槽。为下游留 240 秒后，读取只剩 360 秒，需要 `ceil(1200 / 216) = 6` 个。

排不进期限时，应告知无法按时交付或选择已核准的缩小方案。不可擅自抽样、换分母、跳过复核或假报完成。上述估算只供规划，仍须以峰值、重试和长尾时间实测。

**账务细节**　按作业、资源维度、计量周期和读数序号核对。新累计量减去上次确认值才是增量。同序号异值或读数倒退时冻结并查证。作业跨日不清空未决预留。

[CP05 的资源账本](control.md#cp05)承担预留与核销。执行池只能申请、查询和上报，不持有放宽父预算或签署业务金额的权限。

<a id="deployment"></a>

## 工作池隔离、引擎选择及版本演进

建议首期延续三个可独立发布的工作负载。托管任务一开始就由独立 Worker 执行，CP03 控制接口可先与 hi-api 同部署。领域服务和 DeerFlow 保留自己的生命周期。

| 阶段 | 部署形态 | 何时需要调整 |
| --- | --- | --- |
| A　首期 | `hi-api` 承载任务入口、CP03 控制端口与受控领域入口。`hi-worker` 通过内部接口领取及提交 | 受理、控制及领域仍共用 API 故障域。控制接口需保留独立连接池和最小容量 |
| B　按风险分池 | 同一 Worker 镜像分成分析、事件、长作业核对及交付工作池。服务账号、队列和资源上限各自配置 | 外部动作首次启用前隔离执行身份。积压和最老等待触发单池扩容 |
| C　控制面独立 | 可增加 `hi-workflow-api` 承载同一 CP03 控制端口和原控制存储的唯一写入权 | 控制可用性、容量或发布周期需要独立管理。保留原客户端地址，以获授权路由转交 |

**拆分方法**　先用合成和唯读流量比对，再停旧端新写入，排空或隔离旧租约。切换控制写入者代次及路由，核对原运行、等待、待投与未决作业后才恢复。旧新版本不得同时主导同一任务。独立控制面仍依赖有效的领域入口完成业务计算。

**上线方式**　评估环境可用独立容器。团队沿用既有部署平台，为每个部署目标设置独立版本、健康检查、网络权限与回退点。DeerFlow 或 MCP 故障不应中止已受理任务。

**失效时怎样降级**　Worker 全停，API 可在已核准的排队和期限范围内受理，明确显示待执行。若控制存储不能可靠写入，禁止回复已受理。此时客户端保留原请求键，服务恢复后再核实。

### 首期基线与端口分组

引擎已经选定，依据是[修订决议 C4](../architecture/revision-v0.4.md#control)。**首期基线为 PostgreSQL 任务表、事务型 Outbox 和独立 Worker。** 不在首期引入持久工作流引擎，也不把步骤推进交给企业调度。

| 组成 | 首期怎样用 | 不承担什么 |
| --- | --- | --- |
| PostgreSQL 任务表 | 保存运行、计划、步骤、尝试、等待和检查点。租约、计时、防重与迁移由团队自行维护 | 保存聊天、令牌、数据明细或大文件 |
| 事务型 Outbox | 各域在本域库内持有待投记录，与状态在同一事务提交。投递器用专用数据库角色，只能读取和标记待投视图 | 访问领域表。CP04 拥有投递协议与收件去重，不拥有各域的待投表 |
| 独立 Worker | 经引擎适配端口领取、续租，经业务语义端口采纳检查点 | 持有领域数据表权限或决定业务交付是否合格 |
| 现有企业调度 | 只承担日历触发，把到点事实交给 CP04 | 步骤推进、等待、重试、恢复和任何外部效果的重发 |

CP03 的受信端口分为两组，以[任务编排](../platform/capabilities/orchestration.md#control)的端口表为准。

| 分组 | 端口 | 职责 | 换引擎时 |
| --- | --- | --- | --- |
| 业务语义端口 | `StartRun`、`OpenOperation`、`GetRun`、`CommitStep`、`SuspendStep`、`ResumeRun`、`TransferRunControl`、`RequestCancel`、`ReconcileJob` | 受理、查询、采纳检查点、等待、恢复、接管、取消和对账。平台工具与 Worker 只依赖这一组的语义 | 保持不变 |
| 引擎适配端口 | `ClaimStep`、`RenewLease`，以及代次防护 `fence` | 领取、续租和防止过期执行者提交。只属于自建适配器 | 由新引擎的等价机制替代，不对外暴露 |

### 什么时候重新评估引擎

出现下列任一情况时，评估持久工作流引擎，例如 Temporal。评估用相同的补数、撤权、断线、期限及接管样本对照两个后端。

| 触发条件 | 观察什么 |
| --- | --- |
| 跨日人工等待超过约定规模 | 同时处于 `WAITING_APPROVAL`、`WAITING_INPUT` 且已超过 24 小时的任务数，以及最老等待时长 |
| 流程版本并存 | 同一 `workflow_ref` 有多个版本的在途任务同时运行，或需要给在途任务打补丁 |
| 计时器数量超出自建能力 | 待触发计时器总量，以及到期触发的延迟 |

各条件的初始判断线写在[任务编排](../platform/capabilities/orchestration.md#control)，只此一处，待压测校准。没有触发条件时不更换。评估期间不改业务语义端口。

### 保留替换引擎的选择

更换引擎时，将持久调度、技术重试和唤醒交给唯一选定的后端，引擎适配端口随之替换。CP03 仍通过业务语义端口掌握业务目标、授权、验收和接管语义，平台工具、流程定义和验收条件不变。控制记录可由引擎历史与业务记录映射得到，避免两套执行状态各自决定下一步。外部效果始终依领域账本核实。

### 三种改动有不同的发布单位

- **只改流程**　修改等待上限或已支持的分支，发布新定义、样本和依赖清单。若现有解读器兼容，无需重建 Worker。活动运行保留原修订。
- **改运行核心**　新节点语义或控制契约先扩充兼容字段，再部署可同时理解旧新版本的执行池，最后放行新流程。旧计划清空或受审迁移后再移除旧字段。
- **撤回或回退**　退役停止新绑定，撤销立即阻止相关使用。回退前重验旧组合、状态兼容性及目前授权。已送达或已生效的效果必须另行处理。

**切换评估**　以相同的补数、撤权、断线、期限及接管样本对照两个后端。仅将新运行分流。不兼容的历史实例由原引擎排空。影子演练使用隔离结果，禁止双写目标系统。

<a id="observability"></a>

## 从业务卡点查到后端作业

运营关心哪份日报尚未交付，值班人员需要知道该找数据方、核稿人还是执行服务。每个等待都要显示原因、责任人、期限与可采取的下一步。

| 观测视角 | 建议量测 | 触发后的处理 |
| --- | --- | --- |
| 业务履约 | 各目标到期数、按时合格交付数、阻断及部分完成数 | 以到期目标作分母，分列依约阻断与错误放行，避免只算成功调用 |
| 排队和调度 | 就绪至领取时间、最老待投事件、错过窗口、待唤醒时长 | 检查调度触发、事件缺口及池容量。保留查账资源 |
| 数据等待 | 缺项、可知截止、下一次检查与剩余期限 | 交数据责任人。补齐后重验分区，不能仅因水位已到放行 |
| 人工与批准 | 待处理时长、批准失效和旧版回答拒绝 | 到期通知责任人，确认当前内容及受众。超时不得当作同意 |
| 未决效果 | 未决作业、外部效果未知时间、重复目标提交次数 | 冻结重送，查原单，按渠道时限升级 |
| 发布与成本 | 每份合格交付的扫描、模型及人工成本，重算率、撤权后拒绝率 | 找出高代价分支。对照同样权限下的前版或自主方式 |

### 值班时沿一条链排查

先查稳定请求及 `run_id`，再定位计划代次、步骤、尝试、后端作业和 `operation_id`。CP07 保存受控审计与跨域追踪。诊断记录使用脱敏引用，避免把个人信息和高基数识别放进指标标签。高风险操作缺必要本地审计时禁止提交。

从旧备份恢复需要先核实现行权限、未决外部效果和关键账本。检查顺序见[控制层灾备](control.md#operations)。

<a id="acceptance"></a>

## 如何验收一条托管流程

首期只打通“关闭对话仍能完成一次经核实的比较”。建立可信的拒绝和恢复路径后，再增加月报并行与外部效果。每阶段都可以在不安装 DeerFlow 的环境验收。

| 建议阶段 | 主要交付与责任 | 放行依据 |
| --- | --- | --- |
| W02、W02b　直调与单操作任务 | M0 的 W02 建静态清单、`platform.list_refs`、授权和审计。M1 的 W02b 才接单操作挂起、查询和取消 | 直调可追踪。启用挂起后核对身份、取消幂等和原操作终态。未授权不能查任务 |
| W02c　具名流程与人工处置 | M2 接入 `platform.submit_task`、`platform.resolve_task` 和多步恢复 | 同键同内容查原请求，同键异参拒绝。人工输入不能替代审批 |
| W05–08　支付比较 | 服务团队核对取数、六步片段和独立复核。M0、M1 补数后由用户重新发起。M2 再接事件唤醒 | 缺 6 月 8 日 B 时不出结果。补齐前后两版可追踪，核回 −2 个百分点 |
| W10–12　事件与调查 | 接入 CP04、来源事故、月金额与两种分解 | 同一天只触发一次。两份月表属同一比较，两路各自核回 −70 元 |
| W14　交付及换端 | 业务和渠道团队核准作者、受众、签署及隔离交付目标 | 旧批准失效，断网后只查原单。DeerFlow 停用后另一端可按权限接续 |
| W15–20　决策与复盘 | 加入候选、正式执行、观察、案例及独立发布 | 无整体切换能力时零提交。实际利用率与因果增量分开报告 |

### 评审会应要求哪些证据

1. **定义可重用**　两套业务输入对照同一片段，逐字段验证 12 次请求。替换成错误数据集，即使类型合法也必须被拒。
2. **恢复可说明**　沿用 RT01–RT10，补充跨宿主、截止竞争、双分支和外部效果反例。每题都有观测数据、触发方式及预期，不靠聊天截图验收。
3. **部署可替换**　单独停止宿主、MCP、Worker 和受控入口，分别记录哪些工作仍可推进、哪些应排队及如何复原。任何越权、未核验交付、重复外部效果都会阻止扩大试点。

下表把平台既有的 10 个故障情境和 16 个补充反例放到同一套运行检查中。所有结论都是演练预期。实测时需提供稳定键、等待版本、胜出事件、预算、检查点和实际回执等相应证据。

<details>
<summary>查看 26 项托管流程验收</summary>

| 编号与范围 | 测试条件 | 合格判定 | 需保留的证据 |
| --- | --- | --- | --- |
| RT01 调度 | 两个调度器同时触发同一窗口，又切换计划版 | 只登记一次逻辑触发、一个业务运行，保留所有尝试 | 触发唯一键、启动请求与 run_id |
| RT02 执行 | 旧 Worker 暂停超租期，新代次已完成 | 只采用新代次，隔离旧输出，真实回执仍可入账 | 租约、执行代次、唯一检查点 |
| RT03 补数 | 快照 42 信号重送，首次恢复响应丢失 | 原等待只建一套新步骤，旧版 BLOCK 可查 | 等待、计划代次及信号 ID |
| RT04 事件 | 两个消费者处理相同订阅与事件 | 一份有效处理结果，一个交付意图 | Inbox、业务键及操作账 |
| RT05 取消 | 提交后断网，再收到取消请求 | 按原操作对账，未决不可重送或假报撤销 | 取消时间、原动作及目标计数 |
| RT06 预留 | 预留未提交就失联，另一作业已提交后失联 | 前者证明未提交才释放，后者保留至查明 | 提交键、核实状态与结算 |
| RT07 审批 | 报告改版时旧版批准到达 | 不采用旧版批准，重新核稿与审批 | 成品、受众、摘要与批准占用 |
| RT08 灾复 | 还原至撤权前的备份，索引落后一天 | 先追平撤销、核对副本，禁止旧索引外发 | 撤权记录与重开次序 |
| RT09 日历 | 夏令时间前跳与回拨，补跑时订阅已停 | 依既定政策处理窗口和缺口，禁止自动外发 | 日历修订、漏跑与订阅状态 |
| RT10 审计 | 本地必要审计不可提交，远端正常 | 高风险动作零提交，不得另走手动旁路 | 本地失败与外部提交数 |
| WF01 受理 | API 已提交，回复前网络断开 | 同一内容与请求身份找回原运行，不重派首步 | 防重记录与待启动事件 |
| WF02 受理 | 同键将基准日改为另一日期 | 拒绝 IDEMPOTENCY_CONFLICT，原内容不变 | 请求摘要和拒绝审计 |
| WF03 发布 | 绕过 keys 直接比较，或从工具文字添加节点 | 拒绝发布或拒绝未审计划变更 | 编译报告与拒绝原因 |
| WF04 来源 | 保留合法类型，改用库存数据集比较支付 | 识别指标、批次和范围不合，零交付 | 来源清单和 CheckUse |
| WF05 时间 | 08:59:59 收讯，09:00:00 才完成核实和条件写入 | 超出严格边界，旧等待不得恢复 | 可信时钟、截止、行版本 |
| WF06 事件 | 先收到补齐事件，再完成等待登记 | 登记后重查权威状态，最多一次有效恢复 | Inbox、事件记录、等待代次 |
| WF07 接管 | 两端同时申请，落败端再取消 | 最多一次控制转移，旧命令失效，不重派已完成步骤 | 控制代次、行版本、原步骤 |
| WF08 撤权 | 等待期间授权撤销，再收到真实补数事件 | 先校验权限，禁止以原持有人过期权限重算或取数 | 授权修订与阻断记录 |
| WF09 月报 | 总表旧快照、渠道表新快照均成功 | 禁止汇合，无法稳定重读则重建同组必要分支 | 两支角色、实读来源修订 |
| WF10 月报 | 渠道另加 App 筛选但批次相同 | 拒绝解释全站差额 | 语义筛选与范围差异 |
| WF11 人员 | 同一自然人切换角色自审或缺 claims_ref | 拒绝自审或正式成稿。只交付独立合格的部分 | 作者与审核人、论断版本 |
| WF12 最终效果 | 一组投放只允许分别写入两个渠道 | 不符合全程约束时零提交 | 整组能力及条件写入结果 |
| WF13 故障 | 领域提交成功、写检查点前崩溃 | 依原提交键取回，核实后最多一份采用清单 | 领域提交、后端号及检查点 |
| WF14 故障 | DeerFlow 和 MCP 均停，API 与领域可用 | 获授权托管任务可独立完成，不调用宿主 | 原运行与分派追踪 |
| WF15 升级 | 新流程需要旧 Worker 不认得的步骤 | 新版本只发给兼容执行池，旧运行继续或明确停止 | 引擎能力、发布组合和拒领记录 |
| WF16 调度 | 同一业务窗同时从宿主和企业调度送达 | 经受信规则对齐业务身份，仅一笔有效触发。不同意图另行验证 | 窗口、来源、触发与目标计数 |

</details>

### 原始定义与样本

- **工作流核心**　[宿主边界](../platform/capabilities/orchestration.md#host-boundary)　·　[六步映射](../platform/capabilities/orchestration.md#binding)　·　[九类记录](../platform/capabilities/orchestration.md#execution)　·　[控制端口](../platform/capabilities/orchestration.md#control)　·　[恢复竞争](../platform/capabilities/orchestration.md#boundary)
- **协作机制**　[发布](../platform/capabilities/registry.md#registry)　·　[授权与批准](../platform/capabilities/authorization.md#checks-and-approval)　·　[调度](../platform/capabilities/events.md#schedule)　·　[乱序消费](../platform/capabilities/events.md#boundary)　·　[资源](../platform/capabilities/resources.md#budget)　·　[血缘](../platform/capabilities/lineage.md#lineage)　·　[审计](../platform/capabilities/audit.md#observability)　·　[评测](../platform/capabilities/evaluation.md#release)
- **交换契约**　[任务等待](../platform/contracts/README.md#errors)　·　[控制对象](../platform/contracts/protocol.schema.json)　·　[质量重检](../services/quality/capabilities/validity.md#recheck)　·　[分析接口](../services/analytics/contracts/analytics.yaml)　·　[成品论断](../services/visualization/data-model.md#model)
- **场景与样本**　[支付](../scenarios/payment.yaml)　·　[门店](../scenarios/stockout.yaml)　·　[投放](../scenarios/campaign.yaml)　·　[华东月报](../services/semantic/architecture.md#walkthrough)　·　[退款](../services/data/architecture.md#case)　·　[响应表](../services/decision/capabilities/simulation.md)　·　[求解](../services/decision/capabilities/optimization.md#optimize)
- **外部动作**　[业务防重](../services/action/capabilities/operation-ledger.md#idempotency)　·　[整组切换](../services/action/capabilities/dispatch.md#boundary)　·　[回执](../services/action/capabilities/reconciliation.md#reconciliation)　·　[补救](../services/action/capabilities/remediation.md#correction)
- **接入与设计**　[通用客户端](../agents/host-integration.md#runs)　·　[月报模板](../agents/README.md#example)　·　[多专家](../agents/README.md#coordination)　·　[DeerFlow](../agents/deerflow.md#recovery)　·　[部署](../platform/README.md#deployment)
- **阶段与验收**　[建设顺序](../roadmap/README.md#packages)　·　[跨宿主](../platform/acceptance.md#hosts)　·　[故障注入](../platform/acceptance.md#acceptance)　·　[业务验收](../roadmap/acceptance.md#B13)
