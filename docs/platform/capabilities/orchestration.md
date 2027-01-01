# CP03　任务编排

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [跨服务契约](../contracts/README.md) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md) · [CP03 工程边界](../../engineering/control.md#cp03) · [执行器与检查点](../../engineering/workflow.md#execution)

## 日报因缺数停止，补齐后从哪里恢复？

先固定业务窗口和原受阻尝试。就绪事件经去重后仅重算依赖新快照的步骤，校验已提交结果与当前授权。消息回执未知时保留原操作，由执行服务查证。

| 交接项 | 约定 |
| --- | --- |
| 权威对象与主要入口 | 托管任务与挂起操作的运行、步骤、尝试、租约、等待和取消。内部 `StartRun`、`ResumeRun`，公开的四个[平台任务工具](../contracts/README.md#platform-tools) |
| 不归本模块的内容 | 单项直调不经过本模块，由 [CP07](audit.md#calls) 记调用记录。方法前置条件的来源是 Skill 的 `manifest.yaml` |
| 领域必须提供的内容 | 前置依赖、可重试性、有效输出和终止条件 |
| 失效时怎样处理 | 仅从已提交的合格结果恢复 |
| 产品侧（RDE）需要提供的接口或机制 | 顺序、分支、并发、人工等待、失败恢复、跨 Agent 上下文 |
| 首期可用的实现方式 | PostgreSQL 任务表、事务型 Outbox 和独立 Worker。P0 的任务记录只覆盖单个操作，P1 起支持具名流程 |

按 [v0.4 修订决议](../../architecture/revision-v0.4.md#control)的 C3、C4、C5 和 [M2–M4](../../architecture/revision-v0.4.md#modes) 修订。

**协作模块**　[CP04 调度与事件](events.md) · [DATA-03 读取执行与快照](../../services/data/capabilities/query-executor.md) · [ACT-05 回执与对账](../../services/action/capabilities/reconciliation.md)

<a id="runtime"></a>

## 编排、恢复与并发

<a id="host-boundary"></a>

### 宿主计划与平台运行如何分工

宿主负责对话、澄清和计划建议。**单项直调不经过 CP03。** 只有托管任务和挂起操作才在 CP03 建立记录。平台接受托管委托后，CP03 对这次运行有唯一调度权。宿主的消息、模型工具调用记录、本地检查点与平台运行分别管理。[三种运行方式](../../agents/host-integration.md#runs)可共用同一套服务。

| 请求类型 | 平台保存什么 | 谁决定下一步 |
| --- | --- | --- |
| 单项直调，同步返回 | CP03 不保存任何记录。服务端生成 `call_id`，CP07 登记一条调用记录，沿用领域操作原有提交约束 | 该操作返回后即结束，不自动展开完整 Skill。领域输出里的 `run_id` 可选，此时不返回 |
| 单项直调，返回挂起结果 | 工具声明 `async_capable` 且未能在期限内完成时，CP03 建一条只含单个操作的任务记录并签发 `task_ref` | 调用方用 `platform.get_task` 取终态，用 `platform.cancel_task` 请求取消。没有后续步骤 |
| 调用方自行组合 | 同上两行，逐次处理。每次调用的真实输入输出和依赖证据由领域服务与 CP06 保存 | 外部 Agent 选择下一项，平台不承诺恢复其本地计划。服务端仍可阻断不合格的输入和消费 |
| 平台托管的具名流程 | 经 `platform.submit_task` 提交。绑定版本、已确认输入、步骤图、预算、等待和可恢复检查点 | CP03 驱动后续步骤。宿主只能经四个平台任务工具查询、取消或解除等待，不能再并行启动另一条同意图流程 |

**P0 与 P1 的范围**　P0 的任务记录只覆盖单个操作，不含多步流程。此时 `cp_run` 只有一个步骤，`kind` 为 `OPERATION`，公开的只有 `platform.get_task` 和 `platform.cancel_task`。P1 提供 `platform.submit_task` 与 `platform.resolve_task`，才有 `kind` 为 `WORKFLOW` 的任务。下文的步骤图、重规划和汇合都属于 P1。

**写入与执行的前置对象在托管流程内产生。** `managed` 工具只能由流程中的受信步骤调用。交付意图由受信步骤调用 ACT-02 的内部接口 `RegisterIntent` 登记。批准由流程进入 `WAITING_APPROVAL` 后经企业审批系统取得，`platform.resolve_task` 不能提供批准。自主模式下只装 Skill 的宿主做到草稿为止。

**接管示例**　A 提交支付比较后失联。B 先用合法委托查原请求。可见结果不代表有权恢复或取消。确需更换控制方时，平台核实接管权限与预期运行版本，原子更新控制方绑定和版本并记录交接。旧控制方提交的过期指令拒绝，已提交的外部操作继续查原账。若仅更换查看客户端，无需转移执行权或重新提交作业。

### 区分三种状态

| 状态归属 | 回答的问题 | 例子 |
| --- | --- | --- |
| 工作流运行、步骤 | 用户要求的工作完成到哪里？ | 已生成草稿，正等待发送审批 |
| 领域对象 | 这份数据或结果是否可用？ | Dataset 为 `READY`，缺少退款分区的质量结果为 `BLOCK` |
| 外部操作 | 对方究竟执行到了哪一步？ | 供应商返回 `ACCEPTED`，业务平台尚未确认配置生效 |

运行成功只覆盖该运行声明的交付目标。用户仅要求草稿时，草稿通过检查即可成功。若目标为送达，收到远端任务号仍需核实送达。报告中保留各分项实际状态。

### 工作流状态与检查点

当前状态按[控制端口与转换表](#control)判断。步骤可以分别等待，运行摘要只反映当前需要优先处理的事项。

每次状态迁移记录运行版本、步骤、尝试、触发事件、输入清单、输出引用、尚缺证据、责任主体与期限。仅持有当前步骤有效执行权的工作进程可以提交结果，隔离旧尝试迟到的计算结果。已经提交给外部系统的操作仍须对账，迟到的可信回执按原操作校验并去重归档，不能丢弃或借此重新获得执行权。进程重启后先恢复记录，再处理未提交结果。

**示例**　6 月 8 日 B 渠道分区迟到。查询任务已完成但 [`quality.check_readiness`](../../services/quality/contracts/README.md#check_readiness) 阻断经营指标，流程进入 `WAITING_DATA`。补齐后基于新快照重做相应取数、检查、分析和报告。如果先前已发数据延迟通知，在原数据延迟事故下追加恢复修订并产生独立事件。经营指标按完整快照另行判断。

### 哪些结果可以重用

| 变化 | 可保留的结果 | 必须重新核对 |
| --- | --- | --- |
| 查询返回前断线 | 原执行 ID 和已提交清单 | 是否已经完成、可否取回，状态未知时不重复提交 |
| 只改图表颜色 | 原数据集、计算、数值复核 | 新产物版本、可读性、证据与原有批准范围 |
| 口径或历史事实改变 | 原报告的审计副本和来源记录 | 受影响的数据集、分析、分解、行动条件及下游报告 |
| 收件群成员变化 | 原有分析和获准内容 | 受众快照、有效授权、再识别风险、是否需新审批 |
| 外部动作超时 | 原 `intent_ref`、`operation_id` 和每次尝试 | 真实状态、允许的重试路径和通过何种证据确认最终效果 |

明确失败且可重试的只读调用按剩余预算、有界退避和截止时间重试。提交结果未知时先查原操作。即使目标支持幂等，也要确认其保证范围、有效期、当前授权和原操作状态。不能核实时停止自动重试，交责任人对账。已经取消本地工作流，也要通过独立对账步骤跟踪外部动作。

<a id="execution"></a>

## CP03　可恢复的运行模型

### 执行单元

模板作者声明业务目标与必要证据。平台编排器将托管模板和已确认参数展开为有限有向无环图。分析型 Agent 可以在获准能力内选择补充调查，但新增步骤须通过同一编译和资源检查。循环复核按有界轮次展开，禁止工具返回文本自行注入新节点。需要超过上限时输出当前发现和未完成原因。

| 单元 | 身份与输入 | 何时产生新记录 |
| --- | --- | --- |
| 目标 | 调用主体、用途、要求的产物、到期、最小完成条件 | 从“生成草稿”变成“发给成员”需要新的权限和目标 |
| 运行 `run_id` | 模板约束、发布清单、任务范围与预算 | 新的独立业务请求或对终态的修正重跑。通过 `parent_run_id`、`supersedes_run_id` 关联 |
| 步骤 `step_id` | 在运行内唯一，固定方法、参数、输入版本、前置条件和交付类型 | 新输入、修订计划、变化的业务范围或新轮次产生新步骤，旧步骤保留 |
| 尝试 `attempt_id` | 同一步骤的一次执行权、期限、租约代次与提交请求键 | 仅在允许重试且原操作状态已查清时建立。请求键不随尝试改变 |
| 后端作业 | 执行方、后端任务号或可查询提交键、用量和结果清单 | 一个步骤可以拆成多个受控子作业，必须逐项核销 |
| 外部操作 `operation_id` | 由交付服务登记的意图、目标分项、请求内容、批准与回执 | 各目标效果独立建账，重投和重跑查原业务身份。平台保存关联 |

**计划检验**　入口先解析模板和契约版本，检查依赖闭环、资源类型、字段投影、时间及单位。对有外部效果的步骤静态查找所有可达路径，验证均具有授权、内容核对和批准检查。运行时仍逐步核实实际证据。只要有一条路径能绕开必需检查，就拒绝发布模板。并行分支显式声明汇合方式，必要分项全部通过后才能交付。仅可选背景检索失败时，可保留数值并去掉相关解释。

<a id="method-source"></a>

### 方法只有一个来源

Skill 的 `manifest.yaml` 是方法前置条件与核验要求的唯一来源。流程片段和专家模板不另写一份。

| 材料 | 写什么 | 与来源的关系 |
| --- | --- | --- |
| Skill 的 `manifest.yaml` | 方法的前置条件、必需的核验要求、停止条件 | 来源。由 CP01 登记为 `platform.skill` 类别的定义版本 |
| 流程片段的 `requires` | 每个节点必须核对的前序质量结果 | 由所列 Skill 的清单生成。发布前校验生成结果与片段一致，手工改动不一致即失败 |
| `workflow.yaml` | 具名流程的节点、字段映射和 `skill_refs` | 必须列出所依据的 `skill_refs` 及精确版本。没有列出的 Skill 不能为节点提供 `requires` |
| 专家模板 | 组合哪些 Skill、失败时怎样处理 | 失败处理只能收紧，不能放宽 Skill 的核验要求 |

`requires` 表达的是方法要求，用来在发布前发现绕开检查的路径。运行时是否放行，仍只看消费入口的 [`CheckUse`](authorization.md#gates)。

### 最少需要的持久化记录

以下逻辑表沿用[通用键与版本规则](registry.md#registry)。每个键、唯一约束、索引和关联都以租户为边界。`row_version` 为单调递增的并发版本，时间比较以可信数据库时钟为准。凡涉及步骤的主键、外键与请求唯一性约束均携带 `tenant_id + run_id + step_id`，包括作业、等待、预留、事件关联和前后置边。尝试编号不能替代这一归属核验。敏感正文与凭证不进入任务表。

| 表 | 主键及关键字段 | 关键约束、查询方式 |
| --- | --- | --- |
| `cp_run` | `run_id`，对外句柄 `task_ref`，类别 `OPERATION` 或 `WORKFLOW`，父运行、稳定请求来源、发起宿主、主体、用途、目标清单、发布版本、当前控制方与控制代次、状态、截止、取消请求、行版本 | 按租户、稳定请求来源、主体和请求键唯一，另存参数摘要。换宿主不改变原请求身份。按负责人、状态和期限查积压 |
| `cp_step` | 运行和步骤，依赖摘要、契约、输入清单、提交键、状态、可重试时间、代次、结果引用 | 步骤与提交键绑定，按就绪状态、队列和时间领取。旧步骤不覆写 |
| `cp_step_edge` | 运行、前置、后置、输出角色、必要性及条件版本 | 正反向索引，用于确定重算范围、检查前置和逐项验收 |
| `cp_attempt` | 尝试 ID，运行、步骤、序号、执行者、`fence`、租期、开始结束、故障码和用量 | 同一步骤代次唯一。按有效租约到期和执行节点查失联工作 |
| `cp_job_link` | 步骤、子作业号、执行方、提交键、后端号、状态、最后核实时间 | 每个子作业单独派生稳定提交键，按租户、执行方和子作业提交键唯一。后端号在所属账户、集群与原生命名空间内唯一。按未决时长核查 |
| `cp_checkpoint` | 运行、步骤、提交代次、输入摘要、结果清单、质量依据、后续状态 | 同一步骤至多一份已采用的成功清单。失败尝试另存。核对历史依据时不直接复用旧权限 |
| `cp_wait` | 等待 ID、目标步骤、等待类型、条件摘要、关联对象、截止时间、唤醒事件、责任人 | 保存等待代次、计划代次、条件状态及唯一获胜事件。同一条件代次只唤醒一次。按对象与到期索引 |
| `cp_plan_revision` | 运行、计划代次、图摘要、被替代步骤集、必需输出角色与新步骤映射 | 每次重规划原子切换一个当前代次。保留未受影响的精确前置引用，历史成功不可覆盖 |
| `cp_transition` | 运行与顺序号、步骤、尝试、原状态、目标状态、原因、触发者、关联事件、时间 | 仅追加。状态投影、迁移、审计与待投事件在同一所属事务登记 |

每一类写操作先固化请求身份和规范化参数摘要。相同请求键且内容一致时返回已登记状态或可见结果。内容不同返回 `IDEMPOTENCY_CONFLICT`。同一业务运行内，动态生成的分支以已批准的分支标识和轮次约束总量，不能用随机步骤名绕过幂等。

<a id="binding"></a>

### 把同一段流程绑定到两种业务

**任务**　比较两个完整业务日的比率。指标与分组已经确认，S01 负责查询准备，S03 负责趋势比较。把[库存样例](../../scenarios/stockout.yaml)的 S06–S09、S11–S12 和[支付样例](../../scenarios/payment.yaml)的 P07–P10、P12–P13 放在一起看。两组各六次调用可以按同一份字段映射生成。两个专家的运行、输入记录、用途核验与交付资格仍分别管理。

#### 第一层　明确哪些值谁能填写

| 来源 | 本例所用字段 | 可信来源和禁止事项 |
| --- | --- | --- |
| `request` | 基准日、比较日、时区、已知截止 | 由宿主收集日期角色与范围，在受信端核实。若请求未指定截止，由获准的业务时钟规则补全后冻结。禁止静默调换基期和当期 |
| `binding` | 口径、带版本的维度、预期粒度、三个检查集和方法引用 | 从[有效发布](registry.md#registry)和语义定义取值，使用具名角色选检查集，不能依赖清单顺序。平台不接受模型自填通过条件 |
| `control` | 当前范围和批次的独立控制记录 | 由受信适配器在快照确认后，按业务范围、日期、授权和实际批次取得。控制记录来源须通过独立性检查，不能由待核对象自证 |
| `limits` | 最大扫描量与超时 | 由预算分配器按用户请求上限、租户策略、后端上限和剩余资源取交集。超出硬上限直接停止 |
| 前置节点 | 核准的结构化返回字段 | 只读本次已采用检查点的相应投影。缺少字段、来源不合法或版本不符时停止。自由文本和外来键名不能作为字段路径 |

下面给出受信模板内的**字段映射样例**。每个叶值取自已登记的来源，数组保持顺序，直接引用数组时不再嵌套一层。`needs` 表达直接的控制依赖。字段引用还会产生数据依赖，两者取并集后校验无环。这里只允许固定的“来源.字段”选择，不使用脚本、变量拼接、通配符或任意网络读取。真实工具调用只发送求值后的 `arguments`。`version` 用于绑定工具版本，`requires` 是本段流程的业务前置，均不下传为工具参数。

```yaml
segment_ref: two_day_rate_check@1
skill_refs: [metric-query@1, metric-analysis@1]
external_delivery: deny
nodes:
  - id: plan
    tool: semantic.generate_query
    version: 1
    needs: []
    arguments:
      metric_refs: [binding.metric_ref]
      group_by: binding.group_by
      business_dates: [request.baseline_date, request.current_date]
      time_zone: request.time_zone
      as_of: request.as_of
  - id: fetch
    tool: data.query
    version: 1
    needs: [plan]
    arguments:
      query_ref: plan.query_ref
      limits:
        max_scan_bytes: limits.max_scan_bytes
        timeout_seconds: limits.timeout_seconds
  - id: ready
    tool: quality.check_readiness
    version: 1
    needs: [fetch]
    arguments:
      snapshot_ref: fetch.snapshot_ref
      requirement_ref: binding.source_check
      business_dates: [request.baseline_date, request.current_date]
      time_zone: request.time_zone
  - id: keys
    tool: quality.validate_dataset
    version: 1
    needs: [ready]
    requires: [ready]
    arguments:
      dataset_ref: fetch.dataset_ref
      requirement_ref: binding.dataset_check
      expected_grain: binding.input_grain
      controls_refs: [control.basis_ref]
  - id: compare
    tool: analytics.trend
    version: 1
    needs: [keys]
    requires: [ready, keys]
    arguments:
      dataset_ref: fetch.dataset_ref
      metric_ref: binding.metric_ref
      baseline_date: request.baseline_date
      current_date: request.current_date
      time_zone: request.time_zone
  - id: recheck
    tool: quality.validate_calculation
    version: 1
    needs: [compare]
    requires: [ready, keys]
    arguments:
      analysis_ref: compare.analysis_ref
      requirement_ref: binding.calculation_check
      method_ref: binding.method_ref
      basis_refs: [fetch.dataset_ref, control.basis_ref]
deliverable:
  analysis_ref: compare.analysis_ref
  quality_refs: [ready.quality_ref, keys.quality_ref, recheck.quality_ref]
  requires: [ready, keys, recheck]
```

`skill_refs` 列出本段所依据的 Skill 及版本，这里是 [S01 与 S03](../../skills/README.md#skills)，版本号为示例。`requires` 由这些 Skill 的 `manifest.yaml` 生成，指定必须核对的前序质量结果。运行到消费节点时，由该节点所调工具的服务端结合当前用途执行 `CheckUse`，CP03 不代替它放行。本段只接受适用且仍有效的 `PASS`，签出的许可还要覆盖本次消费。本次取数刚完成时，允许受限质量身份核实暂未获准的结果。`recheck` 可读取待核的计算对象，不能要求该对象预先具备自身复核结论。未验证的输出不可流入正式报告。

#### 第二层　只替换业务绑定和运行输入

以下是同一段流程的两组解析结果。`common` 为本次恰好相同的输入，不能跨运行沿用授权。`control` 在取数后才可解析，表中预先列出模拟演练时预期查到的值。每个来源按同名字段合并，禁止同一次解析中重复赋值。

```yaml
common:
  request:
    baseline_date: "2026-06-01"
    current_date: "2026-06-08"
    time_zone: Asia/Shanghai
  binding:
    method_ref: rate_difference@1
  limits:
    max_scan_bytes: 1048576
stockout:
  request:
    as_of: "2026-06-09T08:50:00+08:00"
  binding:
    metric_ref: stockout_rate@1
    group_by: [business_date@1, store_group@1]
    input_grain: [business_date, store_group]
    source_check: stock_source@1
    dataset_check: stock_pairs@1
    calculation_check: stock_calc@1
  control:
    basis_ref: ctrl_store_sku_08
  limits:
    timeout_seconds: 60
payment:
  request:
    as_of: "2026-06-09T08:45:00+08:00"
  binding:
    metric_ref: paid_conversion@3
    group_by: [business_date@1, first_visit_channel@1]
    input_grain: [business_date, first_visit_channel]
    source_check: paid_daily_full@1
    dataset_check: paid_channel_keys@1
    calculation_check: rate_review@1
  control:
    basis_ref: control_daily_visitors_42
  limits:
    timeout_seconds: 30
```

**编译和执行的验收方法**

1. **发布前校验**　展开模板和宿主可用集。校验节点唯一性、字段存在性、必填性、可空性、上下游类型与单位、版本兼容、费用及操作类别。每个受限消费者的所有到达路径必须包含相应检查。无法静态确定的实际范围、批次和身份等条件列为运行时强制项。`requires` 与 `skill_refs` 所列清单生成的结果不一致时发布失败，硬性检查不可通过删除 `requires` 取消。
2. **逐次代入**　读取本节两组输入，用每个场景上一步的模拟 `result` 生成下一个 `arguments`，与对应步骤逐字段比对。每步都检查输入和输出 Schema。`plan.grain` 和 `fetch.grain` 必须都等于独立的 `binding.input_grain`，`fetch.actual_batch` 必须与要求批次相符。不可把实际粒度同时当作预期粒度。
3. **交付核对**　库存得到 `calc_stock_08`，对应 `qr_stock_source_08`、`qr_stock_keys_08`、`qr_stock_calc_08`。支付得到 `calc_42`，对应 `qr_paid_source_42`、`qr_paid_keys_42`、`qr_paid_calc_42`。原场景中的库存 S10 另获准读取目录，支付 P11 单独恢复来源事故。两者均保留各自权限和前后置关系，不是本段的默认权限。
4. **反例**　把支付的 `dataset_ref` 填到库存比较中，即使 Schema 合法且两者当期均为 8%，也因来源、对象、范围与检查证据不相符而停止。删除 `keys` 或绕开该节点的检查，发布失败。把 P09 换为旧批次 P02 的 `BLOCK`，禁止比较。复算通过后撤销消费许可，不得向报告、监控或其他专家交付。
5. **增加分支**　允许使用已授权的额外查询或诊断步骤时，另验受信检查点、预算和目标。向群发消息或建工单须创建独立交付流程，重新核对正文、受众、操作意图、许可和回执。月度金额不能只改绑定，需要改用兼容的工具版本、金额方法和复算契约。

这段映射用于展示编排如何接入两个业务。实现团队可用已有工作流引擎的字段投影和条件节点表达相同语义，无需另建语言或向 Agent 新增“执行任意流程”入口。

<a id="control"></a>

## CP03　控制端口、状态转换与提交顺序

<a id="engine"></a>

### 首期基线与端口分组

首期基线为 PostgreSQL 任务表、事务型 Outbox 和独立 Worker。企业现有调度只承担日历触发，不承担步骤编排。CP03 的端口分为两组，换引擎时只替换第二组。

| 分组 | 端口 | 负责什么 | 换引擎时 |
| --- | --- | --- | --- |
| 业务语义端口 | `StartRun`、`OpenOperation`、`GetRun`、`CommitStep`、`SuspendStep`、`ResumeRun`、`RequestCancel`、`TransferRunControl`、`ReconcileJob` | 受理、采纳检查点、等待、恢复、取消和接管 | 保持不变。平台任务工具、领域服务和审计只依赖这一组 |
| 引擎适配端口 | `ClaimStep`、`RenewLease`，以及代次 `fence` 的签发与核验 | 领取、续租和代次防护 | 只属于自建适配器。换用持久工作流引擎后由引擎自身的机制取代 |

出现下列任一情况时，重新评估持久工作流引擎。阈值为初始目标，待压测校准。

| 触发条件 | 初始判断线 |
| --- | --- |
| 跨日人工等待超过约定规模 | 同时处于等待且已超过 24 小时的任务持续多于 500 条 |
| 流程版本并存 | 同一具名流程需要三个以上版本的在途任务同时运行，或需要给在途任务打补丁 |
| 计时器数量超出自建能力 | 待触发计时器持续多于 10 万个，或到期触发延迟的 P95 超过 60 秒 |

评估结论记入[建买评估](../../architecture/revision-v0.4.md#product)。评估期间不改业务语义端口。

公开工具与业务语义端口的对应关系如下。

| 公开工具 | 内部端口 | 说明 |
| --- | --- | --- |
| `platform.submit_task` | `StartRun` | 以 `idempotency_key` 为入口请求键 |
| 领域工具返回挂起结果 | `OpenOperation` | 由领域服务的入口调用，建只含单个操作的任务 |
| `platform.get_task` | `GetRun` | 返回获准视图 |
| `platform.cancel_task` | `RequestCancel` | 受理不等于已取消 |
| `platform.resolve_task` | `ResumeRun` | 只接受 `WAITING_INPUT` 和登记为人工对账的 `WAITING_RECONCILIATION` |

### 受信内部端口

| 端口 | 必要输入 | 返回与拒绝条件 |
| --- | --- | --- |
| `StartRun` | 入口请求键、模板版、目的、目标、参数引用、期限、预算上限 | 返回 `run_id`、状态和行版本。同键异参、版本不符、无权或无预算拒绝 |
| `OpenOperation` | `call_id`、工具与版本、规范化入参摘要、期限、预留引用 | 建一条只含单个操作的任务并返回 `task_ref`。同主体同摘要的重复调用返回原 `task_ref`，不重复提交后端 |
| `GetRun` | 运行、已看到的变更序号、允许的视图 | 返回授权内的状态、当前缺项、允许的后续操作和检查点摘要，隐藏敏感依赖 |
| `TransferRunControl` | 原运行、预期行版本、原控制代次、目标接入绑定、接管依据和请求键 | 校验目标主体、委托及托管资格，原子更新控制绑定与代次并追加交接记录。重复同意图只查原结果，不重复派发已提交步骤 |
| `ClaimStep` | 队列、执行能力、工作身份、期望的行版本 | 原子分配 `attempt_id`、`fence`、租期与受限输入。未就绪返回无任务 |
| `RenewLease` | 运行、步骤、尝试、代次、实际用量 | 仅有效持有者可续，不能超过任务和委托期限。过期者停止提交 |
| `CommitStep` | 步骤、尝试、代次、输入与结果清单、状态、缺项及消耗 | 比对版本、执行权、结果类型和完整性。重复相同提交返回原检查点，过时代次拒绝 |
| `SuspendStep` | 当前步骤与有效代次、等待类型、缺项、条件、责任人、期限和预期行版本 | 登记 `RunWait` 与迁移，释放空闲执行槽。未知提交继续保留预留和核对任务 |
| `ResumeRun` | 运行、等待 ID、预期行版本、唤醒事件或确认引用 | 重取受信事实，核验等待条件及权限。旧事件只记审计，实质变化创建新后续步骤 |
| `RequestCancel` | 运行、预期行版本、责任人、原因和请求键 | 写入取消请求，停止发放执行权并逐项对账。接受请求不等于已撤销外部效果 |
| `ReconcileJob` | 原提交键、已知后端号、核实依据和核对身份 | 返回已完成、确无提交、进行中或仍未知。原执行者失联不构成未提交证明 |

带控制效果的宿主请求由受信入口从登记绑定解析控制方和代次。接管、宿主补充输入和取消均比较当前控制代次及运行版本。独立的源就绪事件与已登记的外部回执按各自权威来源核实，不依赖原宿主保持在线。接管不会更改业务主体、提高额度、转移批准或重新领取已派发步骤。

内部恢复命令示意。接入层从已授权的触发记录读取来源，调用者无权声明数据已通过检查。

```yaml
command: ResumeRun
run_id: run_42
wait_id: wait_paid_partition_41
expected_row_version: 6
signal_ref: evt_paid_complete_42
observed_source_ref: snap_paid_42
request_key: resume_paid_42_01
```

验证事件来源、实际快照和覆盖窗口以后，新建取数及核验步骤，不修改旧快照。若两个唤醒器同时读取版本 6，首个提交改为版本 7，另一个先按请求键核对是否已处理，再按最新状态判断，无权盲目重放。

### 状态机与超时处置

| 当前条件 | 迁移和保存内容 | 恢复或结束 |
| --- | --- | --- |
| 计划和预算建立 | `PENDING → RUNNING`，固化目标、清单和前置检查 | 启动可执行分支 |
| 关键口径、目标未确认 | `WAITING_INPUT`，保存确切分歧及候选 | 有权确认后校验新输入。超时按约定阻断 |
| 源批次迟到或观察期未满 | `WAITING_DATA`，保存缺项、预期水位、宽限期 | 满足条件从最早受影响节点重建。到期未齐为 `BLOCKED` 或明确的独立部分结果 |
| 等待内容、对象或受众批准 | `WAITING_APPROVAL`，保存精确意图、内容版本、审批人职责与期限 | 同一对象的有效批准触发重检。拒绝则阻断，变更须重新送审 |
| 后端或目标是否接收未知 | `WAITING_RECONCILIATION`，登记原任务、操作、核对负责人和下次核对时间 | 先查原提交记录。核实完成后按真实效果继续，超时升级，保留未决账 |
| 必需目标已有证据 | `SUCCEEDED`，保存交付清单和证据 | 终态不可回写。后续撤销、更正或补送另建关联记录 |
| 有可独立使用的合格分项 | `PARTIAL`，列已完成、未完成、失败依据和缺项 | 只在目标允许拆分且关键效果均已查清时使用 |
| 确认无法满足前提、失败或取消 | `BLOCKED / FAILED / CANCELLED`，保存原因和已发生的效果 | 分别用于业务前提不成立、执行故障耗尽恢复策略、终止请求已落实。必要时另启关联运行 |

<a id="transitions"></a>

**每条迁移的入口。** 入口只能是公开工具、管理接口、事件或计时器。这里的管理接口指受信内部端口和受限管理接口。下表未列出的迁移不存在。

| 迁移 | 入口 | 触发方与条件 |
| --- | --- | --- |
| 无 → `PENDING` | 公开工具 `platform.submit_task`。管理接口 `OpenOperation`。事件或计时器经 `ClaimTrigger` | 宿主提交具名流程。领域入口登记挂起操作。订阅事件或计划触发 |
| `PENDING` → `RUNNING` | 管理接口 `ClaimStep` | Worker 领到首个步骤，计划和预算已建立 |
| `RUNNING` → `WAITING_INPUT` | 管理接口 `SuspendStep` | 步骤返回 `NEEDS_CLARIFICATION`，或关键口径、目标未确认 |
| `RUNNING` → `WAITING_DATA` | 管理接口 `SuspendStep` | 消费入口返回 `QUALITY_BLOCKED` 且原因可恢复，或观察期未满 |
| `RUNNING` → `WAITING_APPROVAL` | 管理接口 `SuspendStep` | 受信步骤已向企业审批系统送审 |
| `RUNNING` → `WAITING_RECONCILIATION` | 管理接口 `SuspendStep` | 步骤结果中的操作状态为 `UNKNOWN`，或后端提交结果不明 |
| `WAITING_INPUT` → `RUNNING` | 公开工具 `platform.resolve_task` | 有权的主体提交 `CLARIFICATION` 或 `SELECTION` |
| `WAITING_DATA` → `RUNNING` | 事件。`data.dataset.state_changed`、`quality.attestation.issued` 或 `processing.transform.completed` 经 `ConsumeEvent` 调 `ResumeRun` | 回源核实新清单后才接受。外部通知只是线索 |
| `WAITING_APPROVAL` → `RUNNING` | 事件。审批系统适配器转入的批准结论 | `CheckApproval` 核验通过。`platform.resolve_task` 对这种等待返回 `WAIT_NOT_RESOLVABLE` |
| `WAITING_APPROVAL` → `BLOCKED` | 事件。审批系统适配器转入的拒绝或撤销 | 变更内容后须另建任务重新送审 |
| `WAITING_RECONCILIATION` → `RUNNING` 或终态 | 事件。ACT-05 的对账结论 `action.operation.settled`。登记为人工对账时为公开工具 `platform.resolve_task` 的 `DISPOSITION` | 按真实效果继续。`STILL_UNKNOWN` 不改变状态，只延后下次复查 |
| 任一等待 → `BLOCKED` 或 `PARTIAL` | 计时器。等待期限到达 | 到点未满足即关闭本轮等待。目标允许拆分且已有合格分项时为 `PARTIAL`，否则为 `BLOCKED`。未决外部效果继续单独对账 |
| `RUNNING` → `SUCCEEDED`、`PARTIAL` | 管理接口 `CommitStep` | 最后一个必需步骤的检查点被采纳，必需目标已有证据 |
| `RUNNING` → `FAILED` | 管理接口 `CommitStep`。计时器，任务期限到达 | 执行故障耗尽恢复策略，或超过期限 |
| `RUNNING` → `BLOCKED` | 管理接口 `CommitStep` | 业务前提确认不成立 |
| 非终态 → 取消已请求 | 公开工具 `platform.cancel_task`。管理接口 `RequestCancel` | 只记 `cancel_requested_at`，状态暂不变 |
| 取消已请求 → `CANCELLED` | 管理接口 `CommitStep` 或 `ReconcileJob` | 在途步骤已停止，外部效果已查清。查不清时停在 `WAITING_RECONCILIATION` |
| 步骤租约过期 | 计时器 | 只回收执行权并提高代次，不改变运行状态 |

终态不可回写，没有从终态出发的迁移。每条迁移都追加 `cp_transition`，并在同一事务写入待投的 `platform.task.status_changed` 事件。

**停止范围和等待期限分开控制。** [模板策略](../../agents/README.md#example) `on_quality_block=stop` 停止整个业务任务的计算与交付，`stop_affected_branch` 只允许无依赖、可独立验收的分支继续。另由已批准的运行计划决定是否保留等待，质量返回的 `next_step` 只能提供建议。没有可恢复条件或最晚唤醒时间，按阻断结束。已有终态不能被新批次改写。

例如[支付样例](../../scenarios/payment.yaml) P02 发现缺 B 分区。08:20 是来源延迟的判定点，P05 的 08:25 是下次复查。假设本次运行允许等到 09:00，08:45 的合格批次可在原运行中建立新步骤，旧批次始终阻断。等待期间独立的监控身份可以记录来源事故，分析模板不输出渠道 A 的局部日报。若 09:00 仍缺失，原运行转 `BLOCKED`。此后即使有补齐信号也要另建有授权的关联运行。时间为本例设定，由负责人配置。

并行时状态先记在步骤上。还有可执行分支，运行维持 `RUNNING` 并返回各等待项。均在等待时，运行摘要按未决效果、审批、输入、数据顺序展示首项，所有等待独立可见和可恢复。已取消但对外提交未知时仍须核对，记录 `cancel_requested_at`，不能报“已撤回”。若已不可逆完成，按真实效果报告，另行决定是否发起经批准的补偿。

<a id="boundary"></a>

### 补数、到期与取消同时到达

`ResumeRun`、超时处理和取消按同一运行版本竞争。锁定运行后再锁相应等待，先查相同请求的已提交结果，再以可信提交时钟判断。只在等待仍开放、当前代次匹配、没有取消且 `now < deadline` 时接受唤醒。外部通知只提供线索，必须回源核实新清单。到点未满足时关闭本轮等待，未决外部效果始终单独登记并升级查证。

1. 从不可用输入沿 `cp_step_edge` 取传递后继，撤销旧分支的提交资格。为变化的步骤分配新身份和提交键，保持重试只针对相同输入。原子登记唤醒、计划代次、重算分支与启动事件。启动失败从待投记录继续。
2. 汇合按当前输出角色逐一核对精确的步骤、依赖快照组和证据，不能按成功节点数量计齐。无关分支仅在授权、快照、参数和时效仍相容时复用。已失效分支的迟到成功只进对账。
3. 取消晚于新计划创建时，取消仍可阻止未提交工作。已越过外部提交边界的动作，转 [ACT-05](../../services/action/capabilities/reconciliation.md) 查原账。计划代次不参与业务动作去重。

### 防止重复提交和过期写入

1. 领取时锁定就绪步骤，验证前置完成、无取消、预算与授权仍有效。原子增加代次并写入尝试和租约。长计算在事务外执行。
2. 提交后端前先登可靠的提交键。若后端支持同键查找，连接中断后先查键。没有查找或防重能力时，将不明提交隔离，不能猜测未执行。大文件写到尝试专属的临时位置。
3. 领域事务仅接受有效代次或本服务同等的条件写入。平台验收时再次核实 `current_fence = attempt.fence`、租约未过期、步骤仍运行、无未处理取消、输入未变化。权威结果已生成而检查点未提交时，按提交键重取原结果并复查，禁止重复制造副作用。
4. 同一事务内登记检查点、状态迁移、审计和待投事件。通过独立过程清理未采用的临时内容。迟到的真实外部回执按原操作入账，永远不赋予旧工作进程新的提交权。

**建议演练参数**　短任务租约 60 秒，每 20 秒续租，连续失败在租约到期前停止主动提交。只读暂时性故障可设置最多 3 次总尝试，第 2、3 次分别在 0 至 1 秒、0 至 2 秒间随机退避。服务指定更长的等待时间时遵守该值。若重试将超过期限则不发起。权限、输入和不兼容错误原样重试没有意义。技术重试、等新数据和外部对账各有计数与预算。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../contracts/README.md#event-catalog)。“事件标识”指按生产者与 `event_id` 去重，“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃。处理失败按退避重试，超过上限进入 `cp_quarantine` 转人工。处理只写本模块的表，不在消费事务内同步调用事件的生产方。继续发出的事件带 `parent_event_id`，`chain_depth` 加一，超过[上限 16](events.md#catalog)时隔离。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `action.operation.settled` | ACT-05 | CP03 | 按 `operation_id` 找到处于 `WAITING_RECONCILIATION` 的任务，回源核对结案状态后经 `ResumeRun` 继续或转终态 | 事件标识。排序键 `operation_id` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `action.operation.escalated` | ACT-05 | CP03 | 把对应任务的等待登记为人工对账，此后 `platform.resolve_task` 可受理 `DISPOSITION`。状态不变 | 事件标识。排序键 `operation_id` | 重试，超限入隔离转人工 | 无 |
| `action.remedy.proposed` | ACT-06 | CP03 | 原操作属于托管任务时，在该任务登记一项待人工决定的补救项并通知控制方。任务已终态时只建关联，不改状态 | 事件标识。排序键 `operation_id` | 重试，超限入隔离转人工 | 无 |
| `data.dataset.state_changed` | DATA-05 | CP03 | 目标状态为 `READY` 时，回源核实后唤醒等待该数据集的 `WAITING_DATA` 任务。目标状态为隔离或失效时撤销依赖步骤的提交资格 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `data.plan.invalidated` | DATA-02 | CP03 | 持有该 `query_ref` 的未提交步骤撤销提交资格，按流程定义重新规划或转 `BLOCKED` | 事件标识。排序键 `query_ref` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.opened` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。启动前回查事故与订阅仍有效 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.acknowledged` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。已有等候处理人确认的升级步骤时解除等待，`change=REOPENED_FOR_ACK` 时重新计时 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.escalated` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。按新等级的路由启动升级通知流程 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.reminded` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。静默期内不启动 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.recovered` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。取消该事故尚未提交的提醒与升级步骤，订阅了恢复事件的启动恢复通知流程 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.closed` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。取消该事故全部未提交的步骤 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.corrected` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。撤销依据旧修订且尚未提交的步骤，订阅了更正事件的启动更正通知流程 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `monitoring.incident.retracted` | MON-04 | CP03 | 按监控订阅与路由的当前状态，经 `ClaimTrigger` 启动或继续订阅指定的具名流程。取消该事故全部未提交的步骤，订阅了撤回事件的启动撤回通知流程 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `processing.transform.completed` | PROCESSING-05 | CP03 | 按 `transform_ref` 找到等待该变换的挂起操作或步骤，回源核对终态后登记结果引用并继续 | 事件标识。排序键 `transform_ref` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `quality.attestation.issued` | QUALITY-06 | CP03 | 回源核实结论后，唤醒等待该对象质量结论的 `WAITING_DATA` 任务 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `visualization.view.promoted` | VIS-06 | CP03 | 发布流程中等待默认视图切换的步骤回源核对头修订号后继续。没有等待时只记处理位置 | 事件标识。排序键 `definition_ref` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `platform.definition.retired` | CP01 | CP03 | 不再给新任务绑定该版本。在途运行按 `cp_dependency` 的兼容范围核实，不兼容的转 `BLOCKED` | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `platform.definition.revoked` | CP01 | CP03 | 停止绑定该版本的在途运行，未提交步骤撤销提交资格。已越过外部提交边界的动作转 ACT-05 对账 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `platform.task.status_changed` |
| `platform.resource.invalidated` | CP06 | CP03 | 沿 `cp_step_edge` 找出依赖该对象的未提交步骤，撤销其提交资格并按流程定义重算或转 `BLOCKED` | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工 | `platform.task.status_changed` |

八个 `monitoring.incident.*` 事件只对有效订阅匹配到的路由生效，是否订阅哪一类由 MON-05 的订阅登记决定。交付服务不直接订阅事故的开启、升级与提醒，对外动作一律由本模块启动的托管流程经 `managed` 工具完成。

## 验收与故障注入

把支付日报拆为渠道明细和全站汇总。补数后仅新明细完成，原汇总成功但快照已失效。汇合必须等待新汇总，不能用两条成功记录通过。两个唤醒和一次超时并发，至多一代新计划，截止时才收到的信号不得恢复旧等待。

再验证直调边界。一次同步直调结束后，`cp_run` 没有新增记录，CP07 有一条带 `call_id` 的调用记录。对等待批准的任务调用 `platform.resolve_task`，应得到 `WAIT_NOT_RESOLVABLE`，任务状态不变。

[P-05](../acceptance.md#P-05) · [P-07](../acceptance.md#P-07) · [P-16](../acceptance.md#P-16) · [P-17](../acceptance.md#P-17) · [P-18](../acceptance.md#P-18) · [RT02](../acceptance.md#RT02) · [RT03](../acceptance.md#RT03)。
