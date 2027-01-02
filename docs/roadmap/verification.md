# 设计核验与独立复算

[文档首页](../README.md)　　[工作包](README.md) · [工具追踪](traceability.md) · [业务验收](acceptance.md) · [服务目录](../services/README.md)

> **核验范围**　[工程规格 v0.1](../services/README.md)、配套[总架构 v0.3](../architecture/README.md)及原业务详设。记录的是设计材料和模拟样例的静态核对、独立复算与交叉评审，不代表生产验收。各项部署、性能、权限联调和外部操作均未在真实系统执行。

> **读法**　当前实施计划见[审阅稿核对](#implementation)，产品架构和模拟样例见[工程落地前核对](#preflight)。[v0.4 修订后的核对](#v04)保留当时的方法、错接反例与 v0.5 首次重跑记录。后续各节保留 v0.3 的评审背景。数字不跨版本相加。

[工程落地前核对](#preflight) · [v0.4 修订后的核对](#v04) · [工程架构](#engineering) · [宿主适配](#host-review) · [模块复核](#module-audit) · [核验结果](#results) · [审查后的改动](#changes) · [独立复核步骤](#repeat) · [试点前的条件](README.md#decisions)

<a id="implementation"></a>

## 实施审阅稿核对

以 `dev` 的 `fbc5264` 为基线，核对[四项实施方案及根目录指引](../implementation/README.md#review)。下表是独立于产品运行的离线检查，检查程序未加入仓库。

| 检查 | 本轮结果 | 仍需取得 |
| --- | --- | --- |
| [任务依赖](../implementation/mvp.md#tasks) | 19 项 M0 与 9 项 M1 任务的前置编号可解析，无环。W22-B 覆盖本期 19 项，W25-A 最终验收覆盖累计 28 项 | 真实投入、交接耗时、返工与阻塞记录 |
| [首版范围](../implementation/mvp.md#scope) | 逐项与追踪表和目录核对。M0 的 29 个模块与 16 个工具、M1 新增的 8 个模块与 6 个工具均匹配。22 个工具版本均为 P0 自主模式 | 实际工具发现按身份裁剪、MCP 与 HTTP 互通及独立部署 |
| [验收范围](../implementation/checks.md#m0) | 核对 M0 的 13 项业务编号及分支、M1 的 20 项业务编号和后续阶段。K01–K12 和 QA01–QA32 均能定位。支付的 10 个同步检查点和 P0 的 12 步与样本对应 | 运行中拒绝、实际副作用计数、独立审稿、撤权和恢复 |
| 文档与样本 | 175 份 Markdown 含两份根指引。相对链接、锚点、表格、结构示例和 26 张 Mermaid 图核对通过。复查 13 份目录、3 个模拟场景及下方的数值基准 | [自动化检查](../implementation/checks.md#layers)尚未建成，未执行双工具联合开发验收 |
| [候选依赖](../implementation/technology.md#resolution) | 三种安装组合的 Python 依赖均可解析，纯 HTTP 组合不含 MCP 和 DeerFlow | 未安装，无法据此确认框架、驱动或目标系统支持 |

核对结果不能替代[开工依据](../implementation/README.md#w00)。需求、平台差距、建买结论及实际投入仍待确认。

<a id="preflight"></a>

## 工程落地前核对

基于 `dev` 的 `7787ca1` 和本轮设计修订，对照[落地顺序](README.md#execution-plan)、[模块与工作包](traceability.md#module-map)、契约源和模拟报文。以下为一次性离线核验结果。未实现服务或提交检查程序，也没有连接企业系统。

| 检查对象 | 核对方法与结果 | 仍需工程验证 |
| --- | --- | --- |
| 80 个能力模块 | 逐行核对模块文档、主责、工具、首建与扩展工作包。47 个模块主责领域工具，25 个承担内部协作，另有 8 个平台模块。按最早可用子集划分，M0／M1／M2／M3 分别首次涉及 29／8／28／15 个模块 | 只实现当期用例所需的部分。首建不代表整个模块、全部工具或独立进程同时上线 |
| 13 份目录与协议 | 用 JSON Schema Draft 2020-12 开启格式校验。77 组领域契约与 5 组平台契约的请求、响应示例通过。3 个场景的挂起终态及平台目录的查询终态均按原工具复验。86 个错误码各有唯一登记方 | 70 组自主契约含 5 个平台工具，按授权裁剪。12 组托管契约不能进入宿主发现。实际部署还需验证两类入口一致拒绝越权 |
| 引用与发现 | 按完整路径核对 296 条引用声明，含 34 条内嵌路径。54 个定义类别加 2 个内部类别与 [CP01](../platform/capabilities/registry.md#kinds) 对齐。逐项追溯 127 次结果引用使用，含[回放前须备齐的 12 个对象](../scenarios/README.md#read) | 样例只证明有对应的来源路径。实际签发方、状态、主体、时点、授权及控制量独立性须由服务核实 |
| Skill、模板与流程 | 24 个 Skill 的登记表与工程依赖表逐项一致，含按需核验共 67 组任务与操作名关系。核对 29 个专家模板、11 个具名流程及 19 处跨角色交接。联合规划按子步骤模板分别核对 | [月报](../engineering/workflow.md#month)与[联合规划](../engineering/workflow.md#joint)只有专项设计，仍需完整流程联调 |
| 事件与回放 | 比较生产方、排序键、订阅方及消费页。42 种事件、189 组订阅一致。3 份场景共 101 步，76 次工具调用、25 个内部摘要。依赖、时间、直调与托管边界及挂起取回已核对 | 模拟调用覆盖 37 组领域契约和 3 个平台工具。余下 40 组领域契约、`platform.list_refs` 和 `platform.cancel_task` 仍需按[验收用例](acceptance.md#coverage)补运行证据 |
| 拒绝路径 | [原有 9 个结构反例](#v04)和新增 7 个反例均被结构校验拒绝。新增项涵盖退役版本探测、挂起缺版本、终态缺字段、直调冒用与托管缺失运行号、伪造审批、取消缺幂等键。另 6 组同形错接仍能通过结构校验 | 6 组错接的服务端拒绝尚未实测。尤其要确认试算判定不能执行、建议不能代替选案、其他工单意图不能发送日报 |
| 行业中立 | 逐词扫描目录规范字段与登记类别，按[词表](../engineering/contracts.md#neutrality)排除数据源枚举 `file_store` 的文件存储含义后无行业词命中。试加 `campaign_id` 能被识别 | [K09](acceptance.md#K09) 要求同版本换包回放。下面的工单计算只核对标准答案，不能凭此认定 K09 已通过 |

**独立复算。** 从业务输入重算后再同场景核对，未使用模型结论作基准。

- 支付为 10% → 8%，缺货为 4% → 8%。两者当期同为 8%，相对变化分别为 −20% 和 +100%。另核缺货四键、八个计量值。
- 投放按两列响应表枚举 25 个组合。10 个超额，11 个额度内但承压不足，4 个可行。5／3 的基准为 1,250 人，承压 930 人，4／4 则为 1,220 人与 956 人。执行利用率 97.5% 不证明因果增量。
- 设备服务样例按完整七天观察期核实 160／200 与 170／200，变化为 +5 个百分点、相对 +6.25%。三段 SQL 用 SQLite 独立执行，新客月额为 400 元和 330 元，数据侧退款后合计 69,500 分，加工侧两单净额 17,000 分。
- 文档层核对 168 份 Markdown 的内部链接、显式锚点、表格和结构示例，25 张 Mermaid 图可渲染。

**开工判断。** 产品需求、首批企业的适配器差距、建买结论、团队及基线尚需按 [W00](README.md#W00) 确认。未通过前只保留候选设计。权限撤回、并发与故障恢复、实际性能、跨环境发布与回退、目标回执和企业验收均未实测。

<a id="v04"></a>

## v0.4 修订后的核对

本节只记录修订后实际运行并看到输出的检查。**检查脚本是一次性的，没有放进仓库。仓库目前没有任何自动化校验，下一次修改后这些结果不会自动更新。** 把脚本入库并接入提交检查是待办，见本节末尾。

| 编号 | 检查 | 方法 | 实测结果 |
| --- | --- | --- | --- |
| a | 工具目录 | 一次性脚本 `check_catalog.py`。按[目录结构](../platform/contracts/catalog.schema.json)校验 12 份领域目录和[平台目录](../platform/contracts/platform.yaml)，校验各工具示例、引用声明和错误码归属 | 13 份目录，失败项 0。脚本已把“来源工具输出无同名字段”和“唯一来源是工具自身”计为失败。角色化字段与重放类引用改写为 `工具名#字段` 后逐项通过，不再有待人工确认的提示 |
| b | 文档链接 | 一次性脚本 `links.py`。扫描 `docs` 下全部 Markdown 的相对链接和锚点，跳过代码围栏与外部链接 | 167 个 Markdown 文件，断链 0 |
| c | 场景调用 | 一次性脚本 `check_scn.py`。按名称和版本取契约，用 Draft 2020-12 并开启 `format` 校验每步的 `arguments` 与 `result`。挂起结果按[公共协议](../platform/contracts/protocol.schema.json)的 `PendingResult` 校验，`platform.get_task` 终态的 `result.content` 再按原工具的输出结构校验 | 101 步，其中工具调用 76 次，内部步骤 25 个，共 14 个名称。76 次调用全部通过，152 个请求与结果对象全部通过。其中领域工具 63 次，平台工具 13 次。3 个挂起结果及其 3 个终态内容通过。覆盖 37 组领域契约和 3 个平台工具，另 40 组领域契约和 2 个平台工具没有场景调用。投放步骤 C17 由内部步骤改为 `analytics.trend` v2 的单期汇总调用 |
| d | 场景结构 | 同一脚本。三份场景对[场景结构](../scenarios/scenario.schema.json) v0.2 校验，并核对 `needs` 只指向先出现的步骤、时间不早于前置。缺货步骤 S13、S17 的 `event` 和支付步骤 P05 对公共协议的 `UseDecision`、`DomainEvent`、`RunWait` 校验 | 结构错误 0，依赖错误 0，时间错误 0。3 个公共对象通过 |
| e | 模板、Skill、模式与裁剪 | 同一脚本。`template_ref` 对照[模板登记表](../agents/README.md#templates)。`skill_refs` 的机器名对照[任务目录](../skills/README.md#skills)，步骤上的 Skill 须属于该模板登记的 Skill。`managed` 工具须在由 `platform.submit_task` 提交的托管运行内。P0 裁剪集的工具须为 P0 且可直调，入参不得引用只由集外步骤产生的对象 | 16 个 `template_ref` 全部可解析。76 处 `skill_refs` 全部可解析。7 次 `managed` 工具调用都在托管运行内，模式错误 0。支付 P0 裁剪集 12 步，裁剪错误 0 |
| f | 检查脚本的反向验证 | 每次只改场景一处再运行 c 至 e，共 14 种改动，例如改回旧字段名、把执行工具移进自主运行、删掉提交步骤、给 P0 步骤加 `monitor_ref` | 14 种改动都被识别为失败 |
| g | 场景里的结构反例与错接 | 在修订后的场景请求上改一处，只做输入结构校验 | 9 个结构反例被拒绝，见下。6 组同类引用错接通过结构校验，须由服务拒绝，见下 |
| h | 事件订阅双向一致 | 一次性脚本 `check_subs.py`。从 13 份目录的 `events[].consumers` 提取订阅关系，与各服务契约页和八个平台能力页的“订阅的事件”表逐条对照，并沿订阅关系计算事件链路深度 | 42 个事件，189 条订阅关系，两侧一致，失败项 0。4 个事件处于回路上，回路只经 CP06。去掉回边后的最长链路深度 11，上限 16 |
| i | Skill、流程与模板登记 | 一次性脚本 `check_wf.py`。场景的 `skill_refs`、`workflow_ref` 对照 [Skill 登记表](../skills/README.md#registry)与[具名流程登记表](../engineering/workflow.md#registry)，流程的 `template_ref` 与 `skill_refs` 对照[模板登记](../agents/README.md#templates) | Skill 24 项，流程 11 项，模板 29 个。场景 `skill_refs` 76/76、`workflow_ref` 23/23 可解析。流程与模板双向一致，失败 0。`budget-joint-planning@1`、`east-new-customer-review@1` 两个流程没有场景步骤 |
| j | SQL 算例 | 用 SQLite 逐个执行[语义](../services/semantic/architecture.md#fixture)、[数据](../services/data/architecture.md#fixture)、[加工](../services/processing/architecture.md#fixture)三页的 SQL 代码块。字段由 `_fen` 改名为 `_minor` 后重跑 | 3 个代码块全部执行成功。新客月报 5 月 400 元 4 人、6 月 330 元 3 人。90 天对账 7 位付款人净额合计 69,500 分。七日净额两单合计 17,000 分，即 170 元。与正文一致 |
| k | Mermaid 图 | 用 Mermaid 11 的解析器在无头浏览器里逐张解析全部 `mermaid` 代码块。只验证语法，没有人工看图 | 25 张，解析失败 0 |

**9 个被拒绝的结构反例**　投放步骤 C15 多传 `decision_ref`。支付步骤 P13 多传 `dataset_ref`。P24 同时传两个定位字段。P18 正式报告加 `diagnostic_ref`。P18 同时传 `claims` 与 `claims_ref`。投放步骤 C06 同时传 `fact_bindings` 与 `facts_ref`。缺货步骤 S09 改回旧名 `control_refs`。C21 去掉 `idempotency_key`。缺货步骤 S22 去掉 `title`。

**6 组通过结构校验的错接**　这些只能由服务端按引用的登记类别和来源工具拒绝，本轮没有可运行的服务，没有验证拒绝。

| 原请求及字段 | 替换成 | 应由谁拒绝 |
| --- | --- | --- |
| C15 `choice_ref` | C11 的建议 `dec_budget_aug@1` | 交付服务核对业务选择。建议不是选择 |
| C15 `choice_ref` | C03a 的搜索记录 `search_budget_aug@1` | 同上。搜索记录只是证据 |
| C15 `evaluation_ref` | C06 的 `eval_budget_aug_01` | 规则和交付服务核实 `OFFICIAL` 与当前事实。C06 是试算 |
| C21 `outcome_ref` | [主题分析示例](../services/analytics/contracts/analytics.yaml)的 `review_feedback@1` | 记忆服务要有本域登记的复盘记录 |
| [支付 P19](../scenarios/payment.yaml) `claim_manifest_ref` | P17 的 `mf_paid_table_42` | 质量服务核对最终报告上的论断位置。组件清单不覆盖报告全文 |
| 支付 P23 `intent_ref` | [缺货 S20a](../scenarios/stockout.yaml) 的 `int_stock_ticket@1` | 交付服务核对意图的动作、目标和正文 |

**v0.5 产品与交付分层后的重跑**　按[修订决议的产品与交付分层](../architecture/revision-v0.4.md#delivery)改名和改写后，重跑了 a、b、c、d、e、f、h、i 八项，结果全部为失败 0、断链 0，反向验证 14/14 被识别。链接检查覆盖新增的[交付与领域包](../delivery/README.md)。j、k 两项没有重跑，这次没有改动 SQL 代码块和 Mermaid 图的内容。

| 编号 | 检查 | 方法 | 实测结果 |
| --- | --- | --- | --- |
| l | 契约行业词 | 一次性脚本 `scan_industry_words.py`。扫描 13 份目录的工具名、输入输出属性名、枚举与常量值、错误码、事件类型与载荷属性名，不含示例与说明文字 | 改名 4 处后，剩余命中全部是子串误报，例如 `RESTORE`、`file_store`、`promoted`、`summary_order`、`warehouse`，人工逐条确认不是行业词。脚本是子串匹配，尚未并入目录检查，词表见[统一契约](../engineering/contracts.md#neutrality) |

**本轮没有做的事**

- 没有重跑 v0.3 的错误变体、原报文兼容和组合复用。下文相应数字全部是 v0.3 记录。
- 业务数值只重跑了 j 项的三个 SQL 算例。转化与监控、政策与研究、预算与复盘等算例没有重跑。
- Mermaid 图只做了语法解析，没有逐张目检布局和内容。
- 场景是手写的模拟报文。通过结构校验只说明形状与契约一致，不说明服务会这样返回。
- 6 组同类引用错接只能由服务端拒绝，本轮没有可运行的服务，没有验证拒绝。

**场景中仍是占位的内容**

| 内容 | 现状 |
| --- | --- |
| 独立控制量的取数步骤，例如 `ctrl_store_sku_08`、`control_daily_visitors_42`、`ctrl_budget_grid@1` | 契约已有公开生产者。`data.query` 按控制量用途的取数模板返回 `controls_ref`。三份场景没有展开这一步，引用直接作为质量步骤的输入出现 |
| 投放步骤 C17 读取的 `ds_budget_aug_observed@1` | C17 已改为 `analytics.trend` v2 的单期汇总调用。它读取的 8 月结算数据集没有在场景里展开取数步骤 |
| `budget-joint-planning@1`、`east-new-customer-review@1` | 已在流程登记表登记，没有对应的场景步骤 |

**待办**　把上述一次性脚本和反向验证入库，放到 `tools/` 或等价位置，并在提交检查中运行。在此之前，任何改动后都要人工重跑并更新本节。

<a id="engineering"></a>

## 工程设计与现有规格的静态核对

> **v0.3 记录，v0.4 修订后未重跑。** 本节的模块数、端口数、调用数和变体数都来自修订前。场景现为 101 步、76 次调用、25 个内部步骤，见[修订后的核对](#v04)。

[八份工程设计的评审结论](../engineering/README.md#review)按责任方列出业务风险与投产前提。下表记录文档和样本之间的核对口径。运行时保障需按[工程验收清单](../engineering/README.md#checks)另行验证。

| 设计材料 | 核对方法与范围 |
| --- | --- |
| [Service](../engineering/service.md#layout) 和 [Control](../engineering/control.md#ports) | 将[72 个领域模块](../engineering/service.md#handoffs)及[8 个控制模块](../engineering/control.md#scopes)逐项对应原评审与边界。77 个操作版本逐一回查主责与阶段，47 个领域模块有主责操作，25 个仅内部协作。8 个控制包共 29 个内部端口。32 类控制记录按归属列出，其中 9 类运行记录见[工作流](../engineering/workflow.md#execution) |
| [契约调用](../engineering/contracts.md#month)和 [MCP 报文](../engineering/mcp.md#call) | 用现有目录的名称和主版本核对月报 14 次调用。比较工具参数、结构化结果和领域示例。协议版本与领域主版本分开判断 |
| [方法包](../engineering/skills.md#catalog)和[宿主映射](../engineering/deerflow.md#mapping) | 按 S01–S24 核对 60 项既有关系和 3 项条件核验。分别按名称、任务与名称、任务与主版本计为 58、63、65。另核 18 个未列操作的去向。支付助手 11 项候选收窄至 6 项计算，无业务执行权 |
| [托管工作流](../engineering/workflow.md#segment) | 支付、门店和投放合计 82 步。59 次调用覆盖 36 个操作版本，核对两组六步片段。[23 个内部步骤](../engineering/workflow.md#adapters)按 13 个名称逐一匹配。P05、S13 和 S17 的 `event` 分别符合等待、使用判断和事件结构 |

**静态验证结果**　按 [MCP 两版协议](../engineering/mcp.md#protocol)分别核验 77 组工具描述、请求、结果和 6 种发现清单。月报 14 次调用的业务参数逐项通过领域输入校验。第 09 步的 [MCP 请求](../engineering/mcp.md#call)、[Service API 正文和结果](../engineering/contracts.md#projection)、[控制上下文](../engineering/control.md#context)使用同一操作及模拟数据对照。相同示例运行号不表示两个入口应重复执行。金额差额、人数与人均贡献、渠道贡献均与[月报复算](../services/semantic/architecture.md#walkthrough)一致。尚需实机验证 SDK 兼容性、宿主权限、并发恢复及外部回执。

### 结构会挡住什么，业务核对还要挡住什么

以 [77 个版本](traceability.md)的 `example` 为基准，154 个请求与结果通过对应结构检查。逐个添加未声明的顶层字段，154 个反例均被拒绝。另按必填字段逐项删除，检查 873 个缺项反例。9 个写入、6 个执行中，14 个要求显式幂等键，10 个要求批准引用。保存 v1 的例外见[写入身份](../engineering/contracts.md#mutations)。

**可重放的结构反例（v0.3 记录）**　修订后 `processing.create_dataset` 已要求 `idempotency_key`，S25 与 S17 的写法也已改变，下列反例不再适用，现行反例见[修订后的核对](#v04)。当时的记录是：给 `processing.create_dataset@1` 加 `idempotency_key`，给 P13 多传 `dataset_ref`，给 P24 同时传两个定位字段，给 P18 正式报告加 `diagnostic_ref`，均无法通过输入校验。把 S25 整份摘要作为 `UseDecision`，或把 S17 的 `domain_event` 当作 `DomainEvent`，均不符合[公共协议](../platform/contracts/protocol.schema.json)。

**结构正确的六组错接（v0.3 记录）**　表中 C15 `decision_ref`、`dec_budget_aug_search@1` 和 C21 `review_ref` 在修订后已不存在，现行的六组见[修订后的核对](#v04)。从下表左列取原请求，保持其余字段不变，只用中列的真实引用替换同名或同类型输入。六组替换均通过原有 JSON Schema。右列给出按业务设计必须拒绝的原因，留给未来的服务及跨入口联调。这里没有执行线上拒绝测试。

| 原请求及字段 | 替换成 | 校验责任及拒绝理由 |
| --- | --- | --- |
| [月报渠道分解](../engineering/contracts.md#attribution) `comparison_ref` | [投放 C11](../scenarios/campaign.yaml) 的 `cmp_budget_aug@1` | 分析服务要比较分析记录，方案排序不能作为变化基准 |
| 同一分解的 `path_ref` | [维度解析示例](../services/semantic/contracts/semantic.yaml) 的 `payment_ship_area@2` | 语义与分析核对路径用途，地区维度路径不能分解金额 |
| C15 `decision_ref` | C03 的 `dec_budget_aug_search@1` | 执行服务核对已选建议及选择记录。求解过程只提供搜索证据 |
| C15 `evaluation_ref` | C06 的 `eval_budget_aug_01` | 规则和执行服务核实 `OFFICIAL` 与当前事实。两次都满足约束，C06 仍是试算 |
| C21 `review_ref` | [主题分析示例](../services/analytics/contracts/analytics.yaml) 的 `review_feedback@1` | 记忆服务要有授权的复盘来源和派生许可，主题复核不证明经营效果 |
| [支付 P19](../scenarios/payment.yaml) `claim_manifest_ref` | P17 的 `mf_paid_table_42` | 质量服务要核对 P18 最终报告上的论断位置。组件清单不覆盖报告全文 |

**复核入口**　对照[引用绑定](../engineering/contracts.md#bindings)及三份[业务样本](../scenarios/README.md#read)。发布前还要在同进程、跨服务、Service API 和 MCP 下核对同一拒绝结果，验证没有产生新效果或泄漏另一对象。

<a id="host-review"></a>

## 可选宿主与共享能力的静态核对

> **v0.3 记录，v0.4 修订后未重跑。** 文件数、只读模板的操作数和配置反例数都来自修订前。

对照[接入设计](../agents/host-integration.md)和 [DeerFlow 只读绑定](../agents/deerflow.md#binding)，核对了以下材料。产品功能依据来自[上游文档](../agents/deerflow.md#sources)，示例字段仅供设计审查。

| 核验项 | 检查结果 |
| --- | --- |
| 依赖方向 | 24 个任务的公共设计、80 篇模块规格和 18 份 YAML 或 JSON 文件均未引用 DeerFlow 专属标识。两个专家模板仍可独立读取。此检查不能证明部署时已完全解耦 |
| 只读范围 | 绑定中的两个 Skill 与只读模板一致。六项操作和版本逐项匹配 [CP03 映射](../platform/capabilities/orchestration.md#binding)和支付样本 P07–P10、P12–P13，均在模板范围内。更换样例宿主和连接别名后，业务依赖不变 |
| 配置反例 | 静态比对识别出八种偏离，包括扩大外发、替换主体模式、删掉复核、加入发送、变更趋势版本、缺少方法、重复操作和错用模板 |
| 服务复用 | [定义查询样例](../agents/host-integration.md#service-api)的业务参数通过同一 v1 输入契约，注入 `host_ref` 被拒。服务 API 路径仍为提案 |

**待实测**　[H01–H08](../platform/acceptance.md#hosts)需要独立客户端和隔离的运行环境。真实委托传递、宿主隔离、协议互通、停用后的任务恢复及回执去重均未联调。

<a id="module-audit"></a>

## 逐模块复核后的验证范围

> **v0.3 记录，v0.4 修订后未重跑。** 2,946 个变体、103 张逻辑表、82 步和 59 次调用都来自修订前。修订后只重跑了[这几项](#v04)。

本轮在 `73efe91` 的基础上复核[全部模块](../architecture/capability-review.md#modules)。每个模块都有一条带反例的修订记录，详细约束和验收仍由服务维护。下表只列本轮实际核对的材料和复算结果，原有各项检查口径见[既有核验记录](#results)。

| 核对对象 | 可复查结果 | 如何推翻一个表面正常的结果 |
| --- | --- | --- |
| 责任归属 | 80 个唯一编号对应 80 篇独立设计和 80 条评审记录。12 个领域的逻辑表由 97 增至 103 | 核对新增的[物理对象版本](../services/data/data-model.md#table-data-object-version)、[资产绑定](../services/data/data-model.md#table-data-asset-binding)、[分页清单](../services/data/data-model.md#table-data-result-page)、[业务选择](../services/decision/data-model.md#table-decision-choice)、[整组提交](../services/action/data-model.md#table-action-submission)和[分项回执](../services/action/data-model.md#table-action-receipt-item)能否解释一次失败恢复 |
| 工具契约 | 按[追踪表](traceability.md)核对 76 个名称的 77 个版本，154 个正例通过。删除必填项、注入额外字段、替换类型、非法枚举或日期的 2,946 个变体均被拒绝 | [四份收紧的契约](../architecture/capability-review.md#readiness)还需验证状态和业务值之间的关系。合法报文不能证明事实来自权威系统 |
| 模拟调用 | 三份场景的 82 步、59 次工具调用均核对依赖及对应版本。用同一六步映射生成门店与支付的参数，12 次请求均吻合，10 个扰动样例均被识别 | 改变受众、版本、检查要求或有效期后重新核对。确认 P19 引用 P17 表格与嵌入检查，P21 的对象是最终消息。C06 的事实来自候选，不能指回 C01 的原始计划 |
| 样本计算 | 三份 SQL 在隔离样本上复算。月支付 400、330 元，90 天净额 695 元，七日净额 170 元。预算 25 对中 4 对可行，按 900 人下限选 5 万和 3 万 | [退款边界](../services/data/capabilities/query-planner.md)分别试右端点和支付前时间。[预算切换](../services/action/capabilities/dispatch.md)同时核对两个中间状态。9 万超限，另一顺序仅 846 人 |
| 文档完整性 | 从[首页](../README.md)检查可达性、锚点、Markdown 表格、代码围栏和结构化示例 | 每一行清单要能回到正确的模块，数据模型、工具主责和业务验收要能按相同编号追踪 |

**证据范围**　修订后实测，模拟场景覆盖 37 组领域契约和 3 个平台工具，余下 40 组领域契约和 2 个平台工具仍需补充端到端运行证据。业务反例写明预期结果，人工审查与样例复算不能替代真实的并发故障注入、授权传播、外部回执和生产数据验证。[试点前的准入条件](../architecture/capability-review.md#readiness)按责任方列出取证要求。

<a id="results"></a>

## 核对了什么

> **v0.3 记录，v0.4 修订后未重跑。** 下表的 154 个实例、各类错误变体数、118 个对象、45 项业务验收和 20 张 Mermaid 图都来自修订前。修订后目录为 76 个领域工具、77 组领域契约，另有 5 个平台工具，验收也新增了机制项。现行可引用的数字只有[修订后的核对](#v04)。Mermaid 图修订后没有重新渲染。

| 核验组 | 使用的基准与方法 | 结果与可解释范围 |
| --- | --- | --- |
| 责任与计数 | 逐项对照[总架构服务目录](../architecture/README.md#catalog)、各域的模块和契约目录 | 12 个领域各 6 个模块，合计 72 个。8 项平台职责单列。所有工具主模块均可定位 |
| 工具版本 | 以 `name + version` 唯一，核对服务、主模块、阶段与读算写执行分类 | 76 个名称、77 组版本。新增名称按 P0、P1、P2 为 19、36、21。多出的契约为 [`analytics.trend`](../services/analytics/contracts/README.md#trend) v2 |
| Schema 与示例 | 展开 YAML 局部别名，按 Draft 2020-12 分别校验目录、输入和输出，开启日期和带时区时刻检查 | 154 份输入输出 Schema 与各自对应的 154 个实例相符。本组只检查形状、取值和已表达的条件 |
| 原报文兼容 | 从原详设和总架构取 13 对请求参数与结果，包括 JSON-RPC 对象及节选的结构化对象 | 26 份原报文对象通过相应契约，v1 趋势输入输出结构与总架构一致 |
| 错误变体 | 针对 154 个基准对象分别删除必填项、加入额外字段、替换字段类型、越界枚举或非法日期 | 873 次缺项、924 次未知字段、1,006 次错型、71 次非法枚举、72 次日期错误均被拒绝。另检 906 次嵌套对象与数组错型或额外字段 |
| 公共对象 | 以受信上下文、检查决定、等待、事件和失败样例对照[内部协议](../platform/contracts/protocol.schema.json) | 5 类正例通过。缺时区、假身份、缺检查却放行等 8 个反例被拒。真实批准和授权仍要回源核对 |
| 联调场景 | 验证场景结构、前置依赖、版本、时间、受众、各工具入参和返回，以及关键业务引用 | 3 份场景共 82 步，59 次模拟工具调用的 118 个请求与响应对象均符合对应版本。覆盖 36 组不同契约，另 41 组只有独立报文和领域验收设计 |
| 组合复用 | 按[同一份六步字段映射](../platform/capabilities/orchestration.md#binding)分别代入库存和支付的已确认输入，采用各自的上游模拟结果 | 12 次生成的业务参数与原场景逐字段相等。两组最终计算引用与三项证据分别对齐。故障变体按设计条件核对，未运行真实编排器 |
| 追踪关系 | 对照[原验收计划](acceptance.md)、[专家任务](../skills/README.md#skills)及[工作包](README.md) | 24 个 Skill、45 项业务验收、77 组契约均有追踪关系。工程规格另列 113 项分服务检查、16 项跨域反例和 10 项平台故障演练 |
| 文档与图例 | 检查相对路径、锚点、表格、代码围栏、JSON 与 YAML 示例，并渲染流程图 | 核对正文、目录、契约与场景之间的链接。20 张 Mermaid 图可渲染。三个既有 SQL 样例按隔离样本复算 |

以上变体数量取决于示例的具体字段和检查方式。它们是不同层次的测试记录，存在重复覆盖。不能相加解释为生产场景覆盖数、系统正确率或已经完成的研发进度。

### 业务数值复核

> **v0.3 记录，v0.4 修订后未重算。** 修订没有改动样本数值，只把预算金额改成最小货币单位的整数。

| 复核对象 | 独立重建方法 | 结果 |
| --- | --- | --- |
| 门店缺货 | 生成两日 200 个组合日，按资格和日末数量逐对判断，再按店组和日期聚合 | 2/60、2/40 到 5/60、3/40。总体 4% 到 8%，+4 个百分点，+100%。两组贡献 +3、+1 个百分点。4/50 即使同为 8% 也达不到政策门槛 |
| 支付转化 | 用 20,000 个访客日重建渠道和控制数，再单独核验整体变化、贡献及评级 | 10% 到 8%，−2 个百分点，−20%，贡献 −2.4 和 +0.4 个百分点。缺 B 分区时全体口径不可用 |
| 新客与退款 | 运行既有样例 SQL，分别核对全局首付、业务截止、原支付键、关联前后的订单金额和更正路径 | 月度 400 → 330 元。另一口径的 90 天净额 695 元，补录后 645 元。七日订单净额 170 元，多次退款直接展开后的错误结果为 290 元 |
| 预算 | 读取累计响应表，独立枚举 25 对组合、检查每个约束、比较排名并复算净贡献 | 下限 900、950、956、957 分别选 5 / 3、4 / 4、4 / 4、无解。5 / 3 的模型基准 ROI 56.25%。真实额度使用率 97.5%，增量仍未知 |
| 案例发布 | 将复盘证据、独立派生许可、候选及批准正文逐项对齐，复核 UTF-8 正文摘要、受众和期限 | 复盘不自动可发布。候选和共享文档为不同对象，知识登记不表示已经可查或可以外发 |

<a id="changes"></a>

## 交叉评审后已在规格中调整的关键问题

| 原风险 | 处理位置和复验要点 |
| --- | --- |
| 同指标类别使用不同类型名，或计数单位在规则端改名 | 语义到分析统一 `measure_kind=rate`，比率单位 `ratio`，百分点 `pp`，店与商品组合计数 `pair`。跨服务核对角色、粒度和版本 |
| 一次性批准可在不同入口同时消费 | [平台批准占用](../platform/capabilities/authorization.md#checks-and-approval)要求唯一消费记录。跨系统使用时由权威系统原子占用和核实，失去可靠性时停止该自动动作 |
| 步骤只按局部编号关联，过期执行权仍可提交 | [运行模型](../platform/capabilities/orchestration.md#execution)限定租户、运行和步骤的联合范围，并以代次和租期阻止迟到覆盖 |
| 只有四行汇总就认定 200 个组合都在 | [质量检查](../services/quality/architecture.md#flow)分别核验 2 个分区、4 个发布单元、底层完整键集和 8 个计算控制值。空组由日历和独立清单证明 |
| 同样的空数组在不同服务表达不同粒度 | [数据](../services/data/architecture.md#flow)、[加工](../services/processing/architecture.md#flow)和[质量](../services/quality/contracts/README.md#mcp)区分未指定与显式整体粒度，整体聚合至多一行 |
| 内容核验、审批和业务回执被混用 | 工单完整正文与[展示](../services/visualization/architecture.md#flow)一致。09:02 登记、09:03 受理、09:05 确认存在。计算步骤的授权与质量有效期不可转授 |
| 把任务可选工具和默认权限混在一起，或以补数为由继续出错数 | [工具追踪](traceability.md)与 24 项任务逐一比对。文件读取另行授权，跨期可比时复盘可选趋势。明确[业务停止与等待](../platform/capabilities/orchestration.md#control)的边界 |
| 保存范围漏掉接口的必填任务类型 | [保存策略](../services/memory/capabilities/context.md#policy)允许摘要类型、问题、限制与两个可选引用，来源依据单独必填 |
| 仅声明日期格式，验证库未实际检查带时区的时间 | [接口验收](../platform/contracts/README.md#tests)要求显式启用格式校验，补测不存在的日期、缺失偏移和错误时间戳 |

<a id="repeat"></a>

## 后续修改应如何重复核对

0. 先重跑[修订后的核对](#v04)的 a 至 g 项。脚本未入库前，按该节的方法描述重写。
1. 以[名称与版本追踪](traceability.md)核对工作包、首次阶段和模块。先读 [catalog.schema.json](../platform/contracts/catalog.schema.json) 再逐个验证 `inputSchema` 与 `outputSchema`，不能只校验 YAML 是否能解析。
2. 对示例做一次通过验证，逐个去掉顶层必填项，加入未声明的 `tenant_id`、`principal_ref`、`host_ref` 等字段，再验证互斥分支、嵌套类型和时点。验证库若不主动执行 `format`，须补充日期和时区校验。
3. 按[联调步骤](../scenarios/README.md#read)用独立公式重建数值。逐步核对上游结果引用、使用目的、批准对象、正文、最终效果与版本。将 8% 的两个结果互换，观察服务端是否能拦截。仅校验 JSON 不能发现这种错误。
4. 在有受控实现后按[试点放行要求](README.md#release)运行权限矩阵、并发、故障、容量和真实渠道核对。需保存真实的请求记录、操作结果、证据与独立验收人，并复测回滚路径。

**剩余不确定性**　现有企业的数据质量、映射是否等价、历史修订留存、授权传播时效、数仓取消、成本限额、模型适用范围、政策值、外部幂等与回执能力尚未由生产事实验证。本次静态验证不能证明这些依赖已经具备。
