# CP03　任务编排

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [跨服务契约](../contracts/README.md) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md)

## 日报因缺数停止，补齐后从哪里恢复？

先固定业务窗口和原受阻尝试。就绪事件经去重后仅重算依赖新快照的步骤，校验已提交结果与当前授权。消息回执未知时保留原操作，由执行服务查证。

| 交接项 | 约定 |
| --- | --- |
| 权威对象与主要入口 | 运行、步骤、尝试、租约、等待和取消。`StartRun`、`ResumeRun` |
| 领域必须提供的内容 | 前置依赖、可重试性、有效输出和终止条件 |
| 失效时怎样处理 | 仅从已提交的合格结果恢复 |
| RDE 与平台需要提供的接口或机制 | 顺序、分支、并发、人工等待、失败恢复、跨 Agent 上下文 |
| 首期可用的实现方式 | 先用固定步骤与显式状态，按场景增加并发和多 Agent 协作 |

**协作模块**　[CP04 调度与事件](events.md) · [DATA-03 读取执行与快照](../../services/data/capabilities/query-executor.md) · [ACT-05 回执与对账](../../services/action/capabilities/reconciliation.md)

<a id="runtime"></a>

## 编排、恢复与并发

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

模板作者声明业务目标与必要证据。可信宿主将模板和已确认参数展开为有限有向无环图。分析型 Agent 可以在获准能力内选择补充调查，但新增步骤须通过同一编译和资源检查。循环复核按有界轮次展开，禁止工具返回文本自行注入新节点。需要超过上限时输出当前发现和未完成原因。

| 单元 | 身份与输入 | 何时产生新记录 |
| --- | --- | --- |
| 目标 | 调用主体、用途、要求的产物、到期、最小完成条件 | 从“生成草稿”变成“发给成员”需要新的权限和目标 |
| 运行 `run_id` | 模板约束、发布清单、任务范围与预算 | 新的独立业务请求或对终态的修正重跑。通过 `parent_run_id`、`supersedes_run_id` 关联 |
| 步骤 `step_id` | 在运行内唯一，固定方法、参数、输入版本、前置条件和交付类型 | 新输入、修订计划、变化的业务范围或新轮次产生新步骤，旧步骤保留 |
| 尝试 `attempt_id` | 同一步骤的一次执行权、期限、租约代次与提交请求键 | 仅在允许重试且原操作状态已查清时建立。请求键不随尝试改变 |
| 后端作业 | 执行方、后端任务号或可查询提交键、用量和结果清单 | 一个步骤可以拆成多个受控子作业，必须逐项核销 |
| 外部操作 `operation_id` | 由交付服务登记的意图、目标分项、请求内容、批准与回执 | 各目标效果独立建账，重投和重跑查原业务身份。平台保存关联 |

**计划检验**　入口先解析模板和契约版本，检查依赖闭环、资源类型、字段投影、时间及单位。对有外部效果的步骤静态查找所有可达路径，验证均具有授权、内容核对和批准检查。运行时仍逐步核实实际证据。只要有一条路径能绕开必需检查，就拒绝发布模板。并行分支显式声明汇合方式，必要分项全部通过后才能交付。仅可选背景检索失败时，可保留数值并去掉相关解释。

### 最少需要的持久化记录

以下逻辑表沿用[通用键与版本规则](registry.md#registry)。每个键、唯一约束、索引和关联都以租户为边界。`row_version` 为单调递增的并发版本，时间比较以可信数据库时钟为准。凡涉及步骤的主键、外键与请求唯一性约束均携带 `tenant_id + run_id + step_id`，包括作业、等待、预留、事件关联和前后置边。尝试编号不能替代这一归属核验。敏感正文与凭证不进入任务表。

| 表 | 主键及关键字段 | 关键约束、查询方式 |
| --- | --- | --- |
| `cp_run` | `run_id`，父运行、入口、主体、用途、目标清单、发布版本、状态、截止、取消请求、行版本 | 来源和发起请求键唯一，另存参数摘要。按负责人、状态和期限查积压 |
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
| `request` | 基准日、比较日、时区、已知截止 | 由宿主确认日期角色与范围。若请求未指定截止，由获准的业务时钟规则补全后冻结。禁止静默调换基期和当期 |
| `binding` | 口径、带版本的维度、预期粒度、三个检查集和方法引用 | 从[有效发布](registry.md#registry)和语义定义取值，使用具名角色选检查集，不能依赖清单顺序。宿主不接受模型自填通过条件 |
| `control` | 当前范围和批次的独立控制记录 | 由受信适配器在快照确认后，按业务范围、日期、授权和实际批次取得。控制记录来源须通过独立性检查，不能由待核对象自证 |
| `limits` | 最大扫描量与超时 | 由预算分配器按用户请求上限、租户策略、后端上限和剩余资源取交集。超出硬上限直接停止 |
| 前置节点 | 核准的结构化返回字段 | 只读本次已采用检查点的相应投影。缺少字段、来源不合法或版本不符时停止。自由文本和外来键名不能作为字段路径 |

下面给出受信模板内的**字段映射样例**。每个叶值取自已登记的来源，数组保持顺序，直接引用数组时不再嵌套一层。`needs` 表达直接的控制依赖。字段引用还会产生数据依赖，两者取并集后校验无环。这里只允许固定的“来源.字段”选择，不使用脚本、变量拼接、通配符或任意网络读取。真实工具调用只发送求值后的 `arguments`。`version` 用于绑定工具版本，`requires` 是本段流程的业务前置，均不下传为工具参数。

```yaml
segment_ref: two_day_rate_check@1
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
      control_refs: [control.basis_ref]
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

`requires` 指定必须核对的前序质量结果。平台取这些步骤的 `quality_ref` 回到权威服务验证，结合当前用途和强制检查集执行 `CheckUse`。本段只接受适用且仍有效的 `PASS`，签出的许可还要覆盖本次消费。本次取数刚完成时，允许受限质量身份核实暂未获准的结果。`recheck` 可读取待核的计算对象，不能要求该对象预先具备自身复核结论。未验证的输出不可流入正式报告。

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

1. **发布前校验**　展开模板和宿主可用集。校验节点唯一性、字段存在性、必填性、可空性、上下游类型与单位、版本兼容、费用及操作类别。每个受限消费者的所有到达路径必须包含相应检查。无法静态确定的实际范围、批次和身份等条件列为运行时强制项。登记的硬性检查不可通过删除 `requires` 取消。
2. **逐次代入**　读取本节两组输入，用每个场景上一步的模拟 `result` 生成下一个 `arguments`，与对应步骤逐字段比对。每步都检查输入和输出 Schema。`plan.grain` 和 `fetch.grain` 必须都等于独立的 `binding.input_grain`，`fetch.actual_batch` 必须与要求批次相符。不可把实际粒度同时当作预期粒度。
3. **交付核对**　库存得到 `calc_stock_08`，对应 `qr_stock_source_08`、`qr_stock_keys_08`、`qr_stock_calc_08`。支付得到 `calc_42`，对应 `qr_paid_source_42`、`qr_paid_keys_42`、`qr_paid_calc_42`。原场景中的库存 S10 另获准读取目录，支付 P11 单独恢复来源事故。两者均保留各自权限和前后置关系，不是本段的默认权限。
4. **反例**　把支付的 `dataset_ref` 填到库存比较中，即使 Schema 合法且两者当期均为 8%，也因来源、对象、范围与检查证据不相符而停止。删除 `keys` 或绕开该节点的检查，发布失败。把 P09 换为旧批次 P02 的 `BLOCK`，禁止比较。复算通过后撤销消费许可，不得向报告、监控或其他专家交付。
5. **增加分支**　允许使用已授权的额外查询或诊断步骤时，另验受信检查点、预算和目标。向群发消息或建工单须创建独立交付流程，重新核对正文、受众、操作意图、许可和回执。月度金额不能只改绑定，需要改用兼容的工具版本、金额方法和复算契约。

这段映射用于展示编排如何接入两个业务。实现团队可用已有工作流引擎的字段投影和条件节点表达相同语义，无需另建语言或向 Agent 新增“执行任意流程”入口。

<a id="control"></a>

## CP03　控制端口、状态转换与提交顺序

### 受信内部端口

| 端口 | 必要输入 | 返回与拒绝条件 |
| --- | --- | --- |
| `StartRun` | 入口请求键、模板版、目的、目标、参数引用、期限、预算上限 | 返回 `run_id`、状态和行版本。同键异参、版本不符、无权或无预算拒绝 |
| `GetRun` | 运行、已看到的变更序号、允许的视图 | 返回授权内的状态、当前缺项、允许的后续操作和检查点摘要，隐藏敏感依赖 |
| `ClaimStep` | 队列、执行能力、工作身份、期望的行版本 | 原子分配 `attempt_id`、`fence`、租期与受限输入。未就绪返回无任务 |
| `RenewLease` | 运行、步骤、尝试、代次、实际用量 | 仅有效持有者可续，不能超过任务和委托期限。过期者停止提交 |
| `CommitStep` | 步骤、尝试、代次、输入与结果清单、状态、缺项及消耗 | 比对版本、执行权、结果类型和完整性。重复相同提交返回原检查点，过时代次拒绝 |
| `SuspendStep` | 当前步骤与有效代次、等待类型、缺项、条件、责任人、期限和预期行版本 | 登记 `RunWait` 与迁移，释放空闲执行槽。未知提交继续保留预留和核对任务 |
| `ResumeRun` | 运行、等待 ID、预期行版本、唤醒事件或确认引用 | 重取受信事实，核验等待条件及权限。旧事件只记审计，实质变化创建新后续步骤 |
| `RequestCancel` | 运行、预期行版本、责任人、原因和请求键 | 写入取消请求，停止发放执行权并逐项对账。接受请求不等于已撤销外部效果 |
| `ReconcileJob` | 原提交键、已知后端号、核实依据和核对身份 | 返回已完成、确无提交、进行中或仍未知。原执行者失联不构成未提交证明 |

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

## 验收与故障注入

把支付日报拆为渠道明细和全站汇总。补数后仅新明细完成，原汇总成功但快照已失效。汇合必须等待新汇总，不能用两条成功记录通过。两个唤醒和一次超时并发，至多一代新计划，截止时才收到的信号不得恢复旧等待。

[P-05](../acceptance.md#P-05) · [P-07](../acceptance.md#P-07) · [RT02](../acceptance.md#RT02) · [RT03](../acceptance.md#RT03)。
