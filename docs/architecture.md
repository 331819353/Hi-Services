# Hi-Services 架构设计

> **状态**　v0.2 设计提案，面向分析团队、RDE、数据平台和 Agent 接入方。本版保留 12 个领域服务，建议将 v0.1 的 59 个候选 Skill 和 83 个 MCP 工具调整为 **24 个任务型 Skill 和 76 个工具**。数量来自设计评审，实际交付进度以实现和评测记录为准。

Hi-Services 让分析师把已经验证过的分析方法沉淀为 Skills，让开发者通过 MCP 提供可复用的工具。团队组装新专家 Agent 时，先选业务目标和所需 Skills，再按用户权限开放工具。每次运行都应记录指标版本和数据来源、结论对应的证据，以及已对外生效的操作。

**首期建议从一个业务域、一项核心指标、一个只读数据源起步。** 让智能取数、指标分析和自动报告三个 Agent 共用同一套口径、查询、校验和计算流程。优先交付可复核的结果，再接入定时监控、消息发送和策略执行。

[设计范围](#scope) · [运行架构](#architecture) · [取数、加工与分析](#data-boundaries) · [其他服务分工](#service-boundaries) · [服务与工具目录](#catalog) · [接口与 Skill 契约](#contracts) · [专家组合与案例](#agents) · [治理与故障处理](#governance) · [分阶段计划](#roadmap) · [持续评测](#evaluation)

**能力评审导航**　[职责边界](#skill-tool-boundaries) · [59 个候选 Skill 的去向](#skill-review) · [83 个工具的合并与保留依据](#tool-review) · [日报生成与交付实例](#delivery-case)

<a id="scope"></a>

## 1. 设计范围与业务场景

### 1.1 从工作任务确定能力边界

| 分析团队的请求 | 需要交付什么 | 最容易出错的环节 | 首次支持 |
| --- | --- | --- | --- |
| 昨天各渠道的支付转化率是多少？ | 带口径、时间窗、分子分母和来源的表格 | 渠道归属重复，分母为零，跨日时区不一致 | P0 |
| 最近一周的转化率如何变化？ | 趋势、对比基准和变化幅度 | 把百分点和相对变化率混用 | P0 |
| 按模板生成经营日报 | 可复核的报告草稿及图表 | 数据未齐时仍输出确定结论 | P0 |
| 每天自动推送日报，异常时通知负责人 | 订阅、定时任务、告警和送达回执 | 重复发送，收件人无权查看 | P1 |
| 转化率下降主要来自哪里？ | 贡献分解、同期业务事件、待验证假设 | 将时间上的重合写成因果关系 | P1 |
| [订单报表与财务对账为什么差了 120 元？](#refund-case) | 按订单核对支付、退款和净额 | 一笔订单多次退款，关联后重复累计支付额 | P1 |
| 新人如何查明历史指标和变更背景？ | 带出处和生效时间的业务说明 | 历史文档与现行口径冲突 | P1 |
| [新版新手引导能否提升第 7 日留存？](#experiment-case) | 每位入组用户的回访标记、效应估计和不确定性 | 遗漏未回访用户，混入观察期未满的用户 | P1 |
| 预算减少两成，各渠道如何分配？ | 可行方案、限制条件、风险及对比 | 推荐结果违反硬约束 | P2 |
| 上月采取的措施是否有效？ | 原建议、实际执行记录、效果和复盘 | 把推荐视为已执行，遗漏失败案例 | P2 |

这些场景用于初始设计。上线前用团队真实工单校准优先级和覆盖范围，方法见[第 8 节](#evaluation)。

### 1.2 关键设计决策

- **划分 12 个逻辑服务。** 每类服务拥有明确的业务对象、校验职责和接口。首期可在一个代码库、一个 MCP Server 中按模块实现。出现独立扩缩容、权限隔离或发布节奏差异时再拆分部署。高风险代码执行从第一天起使用隔离环境。
- **业务定义只有一个权威来源。** 复用已有数仓、指标平台、规则库、文档系统和身份系统。服务负责适配、授权和版本追踪，减少重复维护。
- **把确定性工作交给程序。** 指标计算、规则命中、统计检验和权限判断由服务执行。Skill 描述如何选择方法、检查前提、解释证据和处理失败。Agent 负责理解目标、澄清歧义和编排步骤。
- **默认只读、按需授权。** 先生成草稿。发布、发送、创建订阅和触发业务变更均需独立权限及相应审批。外部 Agent 可见的工具、数据粒度和产物范围由服务端决定。
- **先用场景验证复用。** 首期复用现有调度、存储和计算设施。自建通用 Agent 框架、替换数仓、全自动执行经营决策均超出首期范围。

<a id="architecture"></a>

## 2. 运行架构

```mermaid
flowchart TB
    U["分析师 / 业务人员"] --> H["内部或外部 Agent 宿主"]
    E["调度器 / 事件总线"] --> W["受控工作流"]
    H --> W
    S["已审核的 Skills 与专家模板"] -.-> H
    S -.-> W
    W --> C["MCP 客户端"]
    C --> G["MCP 服务入口<br/>工具发现、鉴权与审计"]
    G --> B["数据、语义<br/>规则、数据加工"]
    G --> A["质量、分析<br/>知识、决策"]
    G --> T["监控、展示<br/>交付与执行、记忆与反馈"]
    B --> D["数仓、指标平台<br/>计算引擎"]
    A --> K["数据集、知识库<br/>模型与求解器"]
    T --> O["产物库、业务系统<br/>反馈记录"]
    T -->|异常事件| E
    P["运行状态与版本<br/>追踪与评测"] -.-> W
    P -.-> G
```

图中的分组便于阅读。工作流可运行在已有 Agent 宿主或平台编排器内。受信任的运行时负责传递身份、状态和产物引用，各服务在实际读写前再次校验访问权限。监控只向事件总线提交已去重的事件，工作流按事件类型触发，避免告警反复触发自身。

### 2.1 各层的责任

| 层次 | 负责的决定 | 以转化率分析为例 |
| --- | --- | --- |
| 专家 Agent | 明确目标、选择 Skills、决定何时向人澄清或交付 | 确认用户要看支付转化还是注册转化 |
| Skill | 固化一类任务的判断方法、分支、证据要求、停止条件和交付标准 | 发现基期不完整时停止比较，缺少因果证据时只解释贡献 |
| MCP（Model Context Protocol，模型上下文协议）与工具 | 协议负责发现和调用。每个工具声明一个可独立授权和验证的操作 | 通过 `tools/list` 发现能力，通过 `tools/call` 调用 `analytics.trend` |
| 领域服务 | 实现业务约束、计算和资源访问 | 计算变化量与变化率，给出分母异常状态 |
| 平台与底层资源 | 提供身份、算力、状态、数据存储、审计与评测 | 保留快照引用、调用记录和报告版本，限制扫描费用 |

本地开发可通过标准输入输出（stdio）连接 MCP Server。共享部署建议通过 HTTPS 上的 Streamable HTTP 接入。客户端初始化时协商协议版本和能力，按授权发现工具。支持 MCP Resources 的宿主还可按需读取受控文档与模板。

支持 Skill 的宿主可以直接加载分析流程。对于只支持 MCP 的接入方，团队可以在托管工作流中执行 Skill，再把结果返回客户端。仅靠工具发现，客户端无法获得 Skill 中的分析方法和退出条件。

### 2.2 一次分析如何流转

1. **确认需求**　记录业务目标、对象、时间窗、期望输出、受众和身份。多个指标定义同时匹配时，将候选差异交给用户确认。
2. **规划任务**　解析口径及版本、维度、规则和数据范围，选择 Skill 与所需工具。调用前检查权限、预算和数据可用时间。
3. **取得可用数据**　按受控计划读取快照，检查水位和完整性。现有结果满足目标粒度时直接复用。需要新数据集时，按变换计划加工并复核粒度、关联关系和控制总量。
4. **按问题选择分析**　取数任务可在数据校验通过后交付。涉及比较、归因或推断时，先核对方法前提，再计算结果并复核结论和引用。
5. **展示与交付**　先生成草稿。根据收件人、目标系统和内容版本验证授权，必要时等待人工审批。执行后保存回执。
6. **收集反馈**　记录用户修正、实际执行和后续效果。经过审核的经验才进入共享知识库或下一版 Skill。

<a id="data-boundaries"></a>

### 2.3 取数、加工与分析如何分工

**先确定这一步要交付什么，再决定用哪个工具。** “把昨天的订单给我”“把多笔退款合成每单一行”“解释净额为何下降”三项任务都可能用到 SQL。验收时分别看是否取到了正确范围的记录、是否生成了正确粒度的数据集、是否给出了有依据的解释。粒度指的是每行代表一个订单、一笔退款，还是某日某个渠道的汇总。

| 判断依据 | [数据服务](#data) | [数据加工服务](#processing) | [分析服务](#analytics) |
| --- | --- | --- | --- |
| 核心问题 | 哪个来源、哪个版本、哪些数据可以读？ | 如何把输入变成指定结构和粒度？ | 用什么方法回答问题，结果能支持多强的结论？ |
| 主要输入 | 授权范围、查询计划或已登记文件 | 数据集引用、目标粒度、键和变换参数 | 已校验数据集、比较基准、方法与假设 |
| 交付物 | 授权结果、源快照或水位、查询记录 | 派生数据集、变换版本、输入输出血缘和核对量 | 估计或分解结果、证据、适用范围和局限 |
| 典型验收 | 指定分区与列齐全，权限和扫描范围正确 | 每行含义明确，键符合约束，金额与人数可对账 | 比较期可比，贡献能加总，推断满足设计前提 |
| 需要退回的情况 | 读错分区、字段越权、源不可用 | 关联膨胀、去重键错误、单位混用 | 基准选错、观察窗口偏差、把相关性写成因果 |

#### 2.3.1 同一项计算由谁负责

| 常见交叉点 | 分工与判断依据 |
| --- | --- |
| 过滤和去重 | 语义服务定义“有效访客”和去重键。数据服务按已登记的计划取数。若埋点因重试而重复上报，加工服务按事件键和保留顺序去重，记录剔除数量。 |
| 关联和汇总 | 已登记的渠道日表或指标查询可直接由 `data.query` 返回。临时合并订单、退款，或将明细重组到新粒度，由 `processing.join`、`processing.aggregate` 维护变换。 |
| 比率和同比 | 语义定义分子、分母及可加性。加工按需要输出可复核的分子分母。查询已发布的同比指标沿用其定义。针对新问题选择基准期、比较变化并解释贡献，由 `analytics.trend`、`analytics.attribution` 负责。 |
| 分组和分群 | 按既定地区、会员级别分组可用现有查询或加工。根据相似性学习新客群由 `analytics.segment` 负责。经业务确认后，可把稳定的分群版本登记为语义维度。 |
| 特征和统计方法 | 按给定窗口算每人近 30 天订单数属于加工。选择模型、划分训练与验证样本、估计参数和检验效果属于分析。模型拟合所需的标准化参数只从训练样本学习。 |
| 透视和呈现 | 下游要复用“渠道 × 月份”的宽表时用 `processing.pivot`。只需调整列顺序、单位显示或图表样式时交给展示服务。 |

**计算可以下推，职责仍按交付物划分。** 一次数仓查询可以同时完成授权读取、预聚合和关联。若其中包含本次任务新设计的变换，加工服务保留计划、输入、目标粒度和核对量，数据服务保留实际执行与访问记录。无需为每个逻辑步骤搬运明细、单独建表或再执行一次聚合。分析方法内部的中间计算由分析服务管理。若某个中间样本需要单独交付或复用，就把它的生成步骤明确列为加工任务。

#### 2.3.2 Agent 应该调用到哪一步

- **查询现有结果**　用户要昨天的渠道汇总，已有符合口径的指标计划。完成 `data.query` 和质量检查即可交付。见[支付转化率案例](#example)的前三步。
- **交付新数据集**　财务要每张订单的净额。读取订单和退款，按订单汇总退款再关联，复核后交付明细。追问净额较上期下降的原因时再增加分析。见[退款对账案例](#refund-case)。
- **回答研究问题**　产品经理要判断新版引导是否有效。已有合格的用户级实验表就直接分析。只有事件明细时先补齐入组分母和回访标记。见[留存实验案例](#experiment-case)。

<a id="service-boundaries"></a>

### 2.4 其他容易交叉的服务

| 业务请求 | 职责分配与交接点 |
| --- | --- |
| “这个字段和报表里的净收入是同一个数吗？” | 数据服务提供字段类型、源表与血缘，语义服务说明扣减项、归属期与单位，质量服务在相同口径下对账。字段同名不足以确认一致。 |
| “活动复盘文件里有哪些数字和业务解释？” | 数据服务读取登记表格中的明细，加工服务规范列和单位。知识服务检索复盘文档并给出原文出处，分析服务用明细验证文中的判断。 |
| “客户满足高价值标准，能直接发券吗？” | 语义维护客户分层，规则依据活动政策判定资格，决策在预算内选择方案，交付服务核验授权后执行。详见[两版领券政策](#rule)。 |
| “发现重复订单，直接删掉吗？” | 质量服务定位冲突并判定是否阻断。若已确认是重复上报，加工按批准的键生成新版本，质量复核。真实拆单或无法区分的记录交由源系统负责人核实，保留原始快照。 |
| “销售额突然降了一半，通知谁？” | 质量先区分迟到数据与完整数据。监控维护检测窗口、异常事件和恢复状态，规则给出业务预警等级，分析拆解贡献。缺数先通知数据负责人，业务异常按授权通知业务负责人。 |
| “实验显著，能否全量上线？” | 分析报告效应、不确定性和方法限制，质量复核样本与计算，规则检查上线条件，决策权衡成本和风险。发布流程另行审批。 |
| “下月需求如何，库存备多少？” | 分析输出给定条件下的需求预测与误差，规则提供容量和最低库存限制，决策用同一份预测比较备货量、缺货风险和成本。 |
| “把日报改成看板并每天发群里。” | 展示维护版式与内容版本，调度器按时触发，交付核对收件人和审批并记录回执。若要新增汇总口径，先回到语义和计算步骤。 |
| “上次下降与改版有关，这次也是吗？” | 记忆服务按权限取回历史判断，知识服务提供有出处的变更记录，分析服务重新验证本次数据。审核通过的经验才可发布为共享案例。 |
| “策略上线后到底多赚了多少钱？” | 交付提供实际执行回执，数据和加工整理观察期样本，分析评估差异或因果效应，记忆保存结果和人工修正。预测收益、观测差异和因果增量分别记录。 |

<a id="skill-tool-boundaries"></a>

### 2.5 什么时候需要 Skill，什么时候直接用工具

**先把工具名从任务说明里拿掉。** 如果剩下的内容仍能教会另一名分析师选哪种方法、哪些数据不能用、证据不足时说到哪一步，就有值得保存的 Skill。若只剩参数转交、固定格式转换或单次状态查询，直接使用工具即可。确定性的校验、权限和执行状态由平台与领域服务保证。

| 评审问题 | 建议归属 | 业务示例 |
| --- | --- | --- |
| 用户想完成哪件事，范围到哪里？ | Agent 解释需求，选择已有 Skill 或直接调用工具 | “查昨天转化率”与“解释下降原因”需要不同深度的工作 |
| 什么情况下要换方法、追问或停止？ | Skill 记录专业判断、分支和验收样例 | 归因前先排除口径变化和数据迟到，缺少对照时不做因果承诺 |
| 哪个操作有明确输入、结果、失败语义和授权范围？ | MCP 工具公开契约，由领域服务实现和校验 | `analytics.hypothesis_test` 接收检验设计并返回效应与区间 |
| 哪些约束即使换了宿主也必须生效？ | 服务端与编排器强制执行 | 数据权限、质量阻断、审批、幂等、重试和回执核验 |
| 哪些内容只随业务口径、模板或政策变化？ | 引用语义、规则、知识或模板的版本 | 修改高价值客户门槛只更新其权威定义，避免复制到多个 Skill |

**一个 Skill 可以调多个工具，同一工具也可以被多个 Skill 复用。** 例如 `quality.validate_calculation` 既用于指标分析，也用于报告复核。前者解释变化，后者检查已成稿的结论能否回溯到证据。单工具任务也可能值得独立保留，例如实验评估要判断随机化单位、观察期和统计结论。反过来，列数据源、查表名、读结构连续调用三个工具，也可能只是一段检索操作。

#### 2.5.1 对原目录的审查结论

v0.1 的 12 张服务表按归属服务列出 59 个候选 Skill。其中 39 行列出 1 个工具，16 行列出 2 个，4 行列出 3 个，合计 83 个互不重名的工具。这个统计只描述表内映射。实际工作流可以跨服务，例如旧版 `metric-analysis` 在表内只有 `analytics.trend`，其 `SKILL.md` 示例还会调用计算复核工具。

| 发现 | 设计风险 | v0.2 处理 |
| --- | --- | --- |
| 取数拆成消歧、计划、查询、到齐检查、数据集验证等多个入口 | 同一问题需要反复选择下一步，关键检查容易遗漏 | 一个 `metric-query` 负责取数流程，平台统一校验质量状态 |
| 复核既作为独立入口，又写进分析步骤 | 对同一结果反复计算，或两个入口采用不同标准 | 复用同一份有效校验记录。收到独立审稿任务时才启动 `report-review` |
| 导出 Excel 和 PPT、单情景和多情景分别命名 | 任务目标相同，调用方需要记忆多份契约 | 在权限、成本和失败处理一致时，用受限参数区分变体 |
| 生成报告、外发、查询回执经常连续出现 | 合并进同一个操作会扩大权限，超时重试可能重复发送 | 草稿与交付分开，发送与查回执维持独立工具 |

评审依据是现有设计、示例和可验证的业务分支。仓库还没有生产调用记录，以下合并属于待试点验证的建议。目录规模、单个 Agent 可见的工具数、单次任务实际调用次数分别统计。

<a id="catalog"></a>

## 3. 领域服务与 MCP 工具目录

下表按业务对象划分责任。选择服务时，先判断本次操作要创建或解释的对象，再找负责该对象的服务。一个 Skill 可以组合多个服务的工具。

| 服务 | 负责的核心对象 | 首次建设 |
| --- | --- | --- |
| [01 数据](#data) | 数据源、物理结构、授权读取结果、快照与查询记录 | P0 |
| [02 语义](#semantic) | 指标、维度、实体及其定义规则、查询计划 | P0 |
| [03 规则](#rule) | 业务策略、适用条件、例外、优先级和判定记录 | P1 |
| [04 数据加工](#processing) | 派生数据集、变换计划、粒度与加工血缘 | P0 |
| [05 分析](#analytics) | 分析方法、比较与估计、分析证据和适用条件 | P0 |
| [06 展示](#visualization) | 图表、报表、看板及其内容版本 | P0 |
| [07 知识](#knowledge) | 有出处的业务事实、文档与已审核案例 | P1 |
| [08 质量](#quality) | 校验结果、问题定位和可用性判断 | P0 |
| [09 监控](#monitoring) | 监控定义、异常事件、告警状态 | P1 |
| [10 决策](#decision) | 备选策略、约束、情景和风险 | P2 |
| [11 交付与执行](#action) | 交付意图、外部操作和回执 | P1 |
| [12 记忆与反馈](#memory) | 授权范围内的任务经验、反馈和效果 | P2 |

本节按服务登记 v0.2 的 76 个工具，每个工具只在所属服务列一次。同一行可列出用途相近的多个操作，工具逐项授权。跨服务的任务和旧名称去向见[Skill 目录](#skill-review)。阶段表示计划首发时间。**读**用于查询现有对象，**算**可生成受控的中间产物，**写**会改变持久状态，**执行**会影响接收方或外部系统。

<a id="data"></a>

### 3.1 数据服务 Data

数据服务统一接入数仓、业务 API 和已登记文件。它按授权执行现有查询计划，保留读取范围、执行记录和来源。查询可以包含语义计划已经定义的过滤、关联、去重或汇总。数据服务不得自行选择保留哪条冲突记录、补齐业务缺失值、改写指标或更换比较基准。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 读 | 查找可用表和字段 | `data.list_sources`、`data.search_tables`、`data.get_schema` | 业务词、数据域 → 已授权的表、字段、类型和主键 |
| P0 算 | 执行受限查询 | `data.query` | 已授权计划、时间窗、成本上限 → 数据集、实际粒度、快照或水位、查询记录 |
| P0 读 | 核查结果范围 | `data.get_dataset` | 数据集引用 → 粒度、行数、字段及受限预览 |
| P1 读 | 追溯来源 | `data.get_lineage` | 表或数据集 → 上游依赖、分区和变换记录 |
| P1 算 | 读取登记文件 | `data.read_file` | 文件引用、工作表、解析参数 → 数据集及异常行摘要 |

查询执行前校验只读计划、行列权限、分区和扫描预算。文件只允许通过已登记引用访问。读取时按声明解析格式、报告失败行，后续业务清洗留给加工服务。源系统缺少可重放快照时，记录查询时间与数据水位，并声明复现限制。

`data.get_dataset` 负责查看已授权的源结果或派生数据集。`data.get_lineage` 从统一索引查阅血缘，实际变换由加工服务记录。读取元数据、创建派生版本和发布报告是三项独立操作。

<a id="semantic"></a>

### 3.2 语义服务 Semantic

参见[语义服务详细设计](./semantic-service.md)，通过华东新客支付金额复盘，了解本体、分析、推理和数据映射四个模型如何配合，以及对应的 Skills、MCP 工具与可复算样例。

语义服务回答**业务对象如何定义、数据如何计算和分组**。定义里可以包含业务规则，例如有效订单要排除测试单，支付转化率按访客去重，客户分层按近 90 天净支付金额划分。这些条件决定报表中统计的是谁、算的是什么，由指标或维度负责人随口径统一维护。

语义服务将定义编译为带版本的查询计划，数据服务执行查询，加工服务按计划完成必要的转换。一次分析临时指定的筛选条件留在查询参数中。只有团队决定将它作为统一口径复用时，才登记为指标或维度定义。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 读 | 消除指标歧义 | `semantic.search_metrics`、`semantic.get_metric_definition` | 业务用语、分析日期 → 候选定义、口径版本、分子与分母 |
| P0 算 | 生成查询计划 | `semantic.resolve_dimension`、`semantic.generate_query` | 指标版本、维度、过滤、时区 → 分组定义、版本、计划引用及结果粒度 |
| P1 读 | 统一业务对象 | `semantic.resolve_entity` | 对象名称、业务域 → 标准实体标识和匹配依据 |
| P1 读 | 查找可拆解路径 | `semantic.get_metric_relationship` | 指标版本 → 依赖指标、可用维度、分解限制 |

每个定义记录负责人、生效区间、粒度、去重键、过滤条件和时间口径。跨版本比较需显式选择同口径回算，或分段展示并标明变更点。比率类指标保留分子分母，汇总时按原定义重算。不可加的去重人数要检查分组是否互斥。

<a id="rule"></a>

### 3.3 规则服务 Rule

规则服务回答**给定已核实的事实和业务场景，按哪版政策应得出什么判定、依据是什么**。当同一组事实在不同活动、渠道或政策版本下可以得到不同结论，且业务方需要独立管理这些差异时，将判定逻辑放在这里。

#### 3.3.1 规则服务保留的职责

| 职责 | 具体内容 | 典型产物 |
| --- | --- | --- |
| 定义业务策略 | 活动准入与排除、预警等级、人工复核条件、业务限额、固定权重评分卡 | 带适用范围和生效期的策略版本 |
| 组合条件与处理冲突 | 决策表、条件组合、例外、互斥、优先级、默认处理和缺失值策略 | 候选命中项、最终判定、覆盖其他条件的原因 |
| 按事实执行判定 | 校验输入事实的来源、类型、时间和口径版本，按指定政策求值 | 资格、等级、约束或复核要求及理由码 |
| 管理变更和追溯 | 业务负责人评审发布，样本试算、新旧版本对比、历史回放和回滚 | 受影响范围、版本差异、可复核的判定记录 |

发布与回滚通过受控管理流程完成。面向分析 Agent 的工具默认只开放读取、验证和试算，判定结果不会直接触发发券、通知或资金操作。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P1 读 | 解释政策 | `rule.get` | 策略标识、场景、业务时间 → 生效版本、依赖事实、条件和负责人 |
| P1 算 | 验证与试算 | `rule.validate` | 策略草案、对照版本、样本 → 条件冲突、边界结果和判定差异 |
| P1 算 | 业务判定 | `rule.match`、`rule.evaluate` | 策略版本、场景、事实引用 → 候选命中项、最终判定、理由和证据 |
| P2 算 | 按政策评分 | `rule.calculate_score` | 评分卡版本、已定义特征 → 总分、分项、权重和解释 |

`rule.match` 列出满足条件的候选项，`rule.evaluate` 应用优先级和例外后给出最终判定。关键事实缺失时返回“未知”，由流程决定补数或转人工。互斥条件同时命中且没有冲突处理策略时，停止自动执行。

#### 3.3.2 遇到同一条业务条件，如何确定归属

评审时先问一个问题。**修改这条条件，是在重新定义业务事实，还是在调整如何处理同一组事实？** 前者由语义服务维护，后者由规则服务维护。如果两者都涉及，先定义可复用的事实，再让策略引用它。条件中是否出现阈值、标签或 `IF` 不决定归属。

| 场景 | 语义服务定义的事实 | 规则服务判定的政策 | 后续由谁负责 |
| --- | --- | --- | --- |
| 客户运营 | “高价值客户”统一分层及上次领券时间 | 本次活动是否允许领券，哪些客户需排除 | 交付与执行服务按授权触发发券流程 |
| 订单分析 | 有效订单范围、净支付额、签收时间 | 该订单是否满足退款条件，是否需人工复核 | 业务审批与订单系统处理退款 |
| 经营预警 | 支付转化率的分子、分母与可比周期 | 同比下降达到指定幅度且样本充足时定为哪级预警 | 分析服务计算变化，监控服务管理事件和恢复 |
| 预算规划 | 各渠道历史投入、获客数与获客成本 | 哪些渠道禁投、单渠道投入上限 | 决策服务在约束内求解，负责人审批 |

**同一位高价值客户在两版领券政策下的判定**

1. 语义服务将近 90 天净支付额达到 10,000 元定义为高价值客户。某客户净支付额为 12,000 元，上次领同类券是 15 天前。工作流经授权取数并完成质量校验，得到客户分层和领券事实。
2. 活动要求客户属于高价值分层，且已过领券冷却期。以同一业务时点、同一份事实试算，旧版要求间隔 30 天，该客户不符合资格。新版只要求 7 天，该客户符合资格。两次试算中高价值客户人数保持不变。政策只引用分层结果，无需复制金额门槛。
3. 若领券数据分区缺失，判定为“未知”。只有确认历史数据完整，才能将“从未领券”作为事实。试算不会发券。
4. 复盘“当时符合资格的人数”时，语义服务定义如何统计历史判定记录。用新政策计算的结果单列为模拟值，保留原判定及版本。

**实现边界**　两个服务可共享表达式解析、日期运算和条件求值组件。每条定义只有一个维护方。规则服务消费有版本的事实，语义服务如需统计判定结果则读取已落地的记录，避免同一次计算中两者互相调用。数据可用性归质量服务，访问权限归平台鉴权，预测模型归分析服务。

<a id="processing"></a>

### 3.4 数据加工服务 Processing

加工服务负责把已授权的数据集转换为满足目标粒度、键和结构要求的派生数据集。设计变换时先写清楚**输入和输出各自一行代表什么**，再指定保留顺序、关联键、预期基数、空值处理和聚合方式。指标定义来自语义服务，实验单位和样本纳入条件来自分析设计。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 算 | 规范字段与缺失值 | `processing.transform` | 单个数据集、受限变换步骤 → 派生数据、异常与被排除行数及原因 |
| P0 算 | 按维度汇总 | `processing.aggregate` | 数据集、目标粒度、聚合定义 → 分组数据集、分子分母或核对总量 |
| P1 算 | 多表关联 | `processing.join` | 数据集、关联方式、键、预期基数 → 派生数据集、未匹配率和行数变化 |
| P1 算 | 透视与转置 | `processing.pivot` | 数据集、行列键、值字段 → 指定布局的派生表 |
| P1 写 | 保存可复用结果 | `processing.create_dataset` | 派生结果、访问范围、保留期 → 版本化数据集和血缘 |
| P2 算 | 执行自定义数据转换 | `processing.run_python` | 已审核变换代码、数据集、资源配额 → 派生数据集和运行记录 |

每次变换记录输入输出引用、计划版本、行数、唯一键数和业务核对量。临时结果按保留期管理，只有显式保存可复用版本才调用 `processing.create_dataset`。自定义 Python 变换沿用相同要求，训练模型或统计推断由分析服务维护方法版本。

**关联基数取决于目标粒度。** 订单关联商品明细后交付“每件商品一行”，出现多行可能符合预期。若目标为“每单一行”，同一订单出现多行就应停止并返回冲突键摘要。加工步骤检查自身约束，质量服务独立复核数据可用性。清洗须记录样本增减原因，缺失值不能静默填零。

<a id="analytics"></a>

### 3.5 分析服务 Analytics

分析服务根据业务问题确定比较基准、统计单位、研究设计和方法，使用通过校验的数据集回答问题。输出包含数值、方法版本、样本范围、假设检查、证据和局限性。持续检测和告警状态由监控服务管理，方案优化交给决策服务。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 算 | 描述指标变化 | `analytics.trend` | 指标序列、基准期 → 趋势、绝对变化和相对变化 |
| P1 算 | 拆解变化来源 | `analytics.attribution` | 两期分组或指标分项、分解方法 → 各项贡献、残差和核对结果 |
| P1 算 | 定位流失步骤 | `analytics.funnel` | 事件序列、步骤、转化窗口 → 各步人数与转化率 |
| P1 算 | 观察同期群留存 | `analytics.retention` | 同期群数据、回访口径、观察期 → 留存矩阵、可比样本和未成熟窗口 |
| P1 算 | 探索关联 | `analytics.correlation`、`analytics.regression` | 因变量、特征、样本 → 相关或回归估计及诊断 |
| P1 算 | 评估随机实验 | `analytics.hypothesis_test` | 分组、随机化单元、主指标、检验设计 → 效应、置信区间和检验结果 |
| P2 算 | 评估干预效果 | `analytics.causal_inference` | 干预、对照、识别假设 → 效应估计、诊断和敏感性分析 |
| P2 算 | 预测趋势 | `analytics.forecast` | 时间序列、预测跨度 → 预测区间和回测误差 |
| P2 算 | 探索客群差异 | `analytics.segment` | 特征、样本、分群方法 → 分群、画像和稳定性指标 |
| P2 算 | 总结文本反馈 | `analytics.text_topics` | 脱敏语料、分类口径 → 主题、频次、代表性引用和抽检结果 |

分析服务发现缺少对照组、粒度不符或分母不可恢复时，应指出所需数据并交回工作流重新取数或加工。更换比较基准或统计方法时，符合输入要求的同一数据集可以复用。贡献分解只说明变化集中在哪些分组，因果结论须满足对应研究设计的识别条件。

<a id="visualization"></a>

### 3.6 展示服务 Visualization

展示服务把已验证结果渲染为可预览、可导出的内容版本。计算逻辑留在加工和分析服务。向他人发送、把看板公开或更新共享文档由交付与执行服务处理。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 算 | 选图与制表 | `visualization.create_chart`、`visualization.create_table` | 结果、字段单位、展示意图 → 图表或表格引用 |
| P0 算 | 生成报告草稿 | `visualization.render_report` | 模板、图表、结论、证据 → Markdown 或 HTML 报告版本 |
| P1 算 | 组装看板 | `visualization.create_dashboard` | 图表、筛选范围、布局 → 受控看板草稿 |
| P1 算 | 导出办公文件 | `visualization.export` | 产物、格式（xlsx 或 pptx）、模板 → 已检查的文件引用 |

默认展示时间窗、单位、基准、样本量、数据截止时间和证据来源。空数据、零值和未知值分别呈现。质量未通过时只允许生成明确标注问题的诊断草稿。

<a id="knowledge"></a>

### 3.7 知识服务 Knowledge

知识服务检索产品变更、营销活动、需求文档、历史报告、行业资料和已审核方法论。每条结果保留来源、可见范围、发布时间、生效区间和引用片段。当前指标口径以语义服务为准，未审核的个人经验保存在记忆服务。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P1 读 | 检索资料、案例与方法 | `knowledge.search`、`knowledge.retrieve_document` | 问题、资料类型、业务域、时间或文档引用 → 授权条目、适用范围、原文和出处 |
| P1 读 | 还原业务背景 | `knowledge.get_business_context`、`knowledge.get_event_history` | 产品、渠道、时间窗 → 业务事实和变更时间线 |
| P2 写 | 发布审核通过的经验 | `knowledge.publish_case` | 案例候选、审核凭据、可见范围 → 知识条目版本和来源链接 |

检索前按用户和用途过滤，引用前复核权限。文档内容仅作为证据，不能改变工具权限或指示 Agent 执行动作。多份材料互相冲突时并列来源和时间，标出待核实项。

<a id="quality"></a>

### 3.8 质量服务 Quality

质量服务独立判断数据、计算和证据是否满足本次任务要求。每条检查给出预期值、观测值、定位信息和严重级别。复核时优先使用源表控制总量、独立计算或已批准基准，避免只重复执行原查询。上游修复由数据负责人完成，派生逻辑修正后由加工服务重算，告警收敛由监控服务处理。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P0 算 | 核查数据到齐情况 | `quality.check_readiness` | 快照、水位要求、预期分区 → 时效与完整性分项、整体状态、证据 |
| P0 算 | 验证数据集 | `quality.validate_dataset` | 数据集、粒度、主键、字段约束 → 重复、空值和越界摘要 |
| P0 算 | 复核计算 | `quality.validate_calculation` | 原始汇总量、结果和公式 → 分母检查、合计差异和容差判断 |
| P0 算 | 核对报告证据 | `quality.verify_evidence` | 草稿、结论与证据清单 → 缺失引用、数值不符和待人工核实项 |
| P1 算 | 跨源对账 | `quality.reconcile_metrics` | 同口径的多份来源、容差 → 一致性判定、差异分布、问题分区 |

工作流消费三种状态。`PASS` 表示可继续，`WARN` 表示按策略带限制说明交付或转人工，`BLOCK` 表示停止依赖该数据的结论与正式发布。引用可访问、数值相符只能证明对应关系，专业判断仍需方法检查和抽样复核。

<a id="monitoring"></a>

### 3.9 监控服务 Monitoring

监控服务持续观察指标或数据质量，管理检测窗口、统计基线、算法参数、抑制期和告警状态。业务方规定的分级阈值统一引用规则服务中的政策版本。平台调度器负责按时唤醒任务，分析服务作进一步调查，交付服务通知人。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P1 写 | 配置和停用监控 | `monitoring.create_monitor`、`monitoring.subscribe_event`、`monitoring.disable_monitor` | 指标、规则、周期、归属人 → 监控版本、订阅或停用记录 |
| P1 算 | 识别异常 | `monitoring.detect_anomaly` | 已校验序列、基准、检测参数 → 异常程度、区间和依据 |
| P1 读 | 查看和分流告警 | `monitoring.get_alerts`、`monitoring.get_metric_status` | 监控标识、时间 → 当前状态和关联事件 |
| P2 算 | 识别持续性变化 | `monitoring.detect_change_point` | 长期序列、最小持续时间 → 变化点和前后差异 |

将监控版本、对象和业务窗口作为去重依据，记录首次发现、持续、恢复和关闭。数据延迟产生数据质量事件，待补齐后重算，避免误报经营异常。

<a id="decision"></a>

### 3.10 决策服务 Decision

决策服务在给定目标、约束和假设下比较可选策略，解释取舍。预测输入来自分析服务，业务硬约束引用规则版本。业务负责人保留最终决策权，实际执行走审批与交付流程。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P2 算 | 进行情景推演 | `decision.simulate` | 基线、一个或多个情景、假设 → 各情景结果、区间和敏感性 |
| P2 算 | 寻找可行方案 | `decision.optimize` | 目标函数、预算、边界条件 → 可行解或冲突约束 |
| P2 算 | 比较风险收益 | `decision.evaluate_roi`、`decision.evaluate_risk`、`decision.compare_strategies` | 备选策略、成本、风险偏好 → 比较表、排序依据和风险提示 |

例如预算上限低于各渠道最低投入之和时，返回不可行原因和需要业务方重新确认的约束。任何放宽约束的试算都作为单独情景记录。

<a id="action"></a>

### 3.11 交付与执行服务 Action

交付服务持有各目标系统的受限连接，验证收件人、内容版本和授权，执行外部操作并保留回执。展示服务提供产物，平台审批系统提供授权，执行服务不得自行批准请求。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P1 执行 | 发送消息或发布报告 | `action.send_message`、`action.publish_report` | 内容版本、收件范围、授权、幂等键 → 消息或发布回执 |
| P1 执行 | 创建跟进任务 | `action.create_ticket`、`action.create_task` | 事件、负责人、期限 → 工单或任务编号 |
| P1 执行 | 更新共享文档 | `action.update_document` | 文档标识、预期旧版本、变更内容 → 新版本或冲突提示 |
| P1 读 | 核实执行状态 | `action.get_task_status` | 操作标识或幂等键 → 执行状态和目标系统回执 |
| P2 执行 | 发起受控业务流程 | `action.trigger_workflow` | 已批准方案、白名单流程、参数 → 实例标识和后续状态 |

发送超时先查询回执。收件人、内容、目标系统或方案版本变化时重新鉴权并按策略重新审批。落地渠道可按团队已有的飞书、钉钉、企业微信、邮件和工单系统逐一适配。

<a id="memory"></a>

### 3.12 记忆与反馈服务 Memory

记忆服务管理经允许跨任务保留的用户偏好、历史分析、修正和执行效果。平台在 P0 就需要保存单次运行的进度与审计记录。长期复用这些信息需要额外的用途、授权、保留期与删除机制。

| 阶段与操作 | 用途 | 本服务 MCP 工具 | 关键输入 → 输出 |
| --- | --- | --- | --- |
| P2 写 | 保存授权摘要 | `memory.save_context` | 任务摘要、归属范围、过期时间 → 记忆引用 |
| P2 读 | 恢复任务背景 | `memory.retrieve_context`、`memory.get_analysis_history`、`memory.get_user_preference` | 用户、业务域、用途 → 允许复用的历史摘要与偏好 |
| P2 写 | 记录用户修正 | `memory.record_feedback` | 运行标识、原结论、修正和依据 → 反馈记录 |
| P2 写 | 记录措施效果 | `memory.track_outcome` | 策略、执行回执、观察窗口、分析结果引用 → 可追溯的效果记录 |
| P2 写 | 整理可复用案例 | `memory.save_verified_case` | 原始证据、核验结果、复核人 → 待发布的案例候选 |

个人记录默认仅对本人可用。通过事实核验的案例还须脱敏并经团队审核，之后由 `knowledge.publish_case` 发布。用户纠正和偏好不能自动修改公共指标、生产规则或已发布 Skill。

<a id="contracts"></a>

## 4. 共享对象、MCP 与 Skill 契约

### 4.1 传递引用与证据

工具之间优先传递类型明确的引用和必要摘要。大表、明细、文件、凭据和含个人信息的日志留在受控系统内。引用本身不授予访问权，每次解引用都重新鉴权。

| 对象 | 最少需要记录的内容 | 主要生产者 → 消费者 |
| --- | --- | --- |
| 运行上下文 `run_id` | 发起主体、代理身份、用途、授权范围、预算、步骤、追踪标识 | 运行时 → 全链路，身份取自可信会话 |
| 口径 `metric_ref` | 指标标识、版本、生效时间、粒度、单位、时区、去重和过滤条件 | 语义 → 数据、加工、分析、质量 |
| 查询计划 `query_ref` | 口径、数据源、参数化查询、投影列、过滤条件、成本估计、有效期 | 语义 → 数据 |
| 源快照 `snapshot_ref` | 数据来源、版本或水位、分区、读取时间、可重放范围 | 数据 → 加工、质量、审计 |
| 数据集 `dataset_ref` | 源结果或派生结果、来源引用、粒度、键、时间窗、结构、口径版本、敏感级别、保留期 | 数据或加工 → 加工、质量、分析 |
| 变换记录 `transform_ref` | 输入输出数据集、变换版本、参数、前后粒度、行数和核对量 | 加工 → 血缘索引、质量、审计 |
| 分析记录 `analysis_ref` | 输入数据集、口径、问题、方法与版本、样本、基准、结果和限制 | 分析 → 展示、决策、复盘 |
| 校验记录 `quality_ref` | 目标版本、检查项、规则版本、预期与实际、严重程度、状态 | 质量 → 编排器、展示、交付 |
| 策略 `rule_ref` 与判定 `evaluation_ref` | 政策版本、业务时点、场景、事实及口径版本、命中项、理由、结果、试算或正式标记 | 规则 → 监控、决策、复盘 |
| 证据 `evidence_refs` | 数据集、计算记录、参数、规则、文档片段、可复现条件 | 分析、知识 → 报告、复核、决策 |
| 产物 `artifact_ref` | 不可变内容版本、内容摘要、访问范围、模板和证据映射 | 展示 → 质量、交付 |
| 执行记录 `operation_id` | 请求摘要、审批记录、幂等键、目标系统、状态、回执 | 交付 → 监控、复盘 |
| 反馈 `feedback_id` | 原始运行、修正或实际效果、来源、可见范围、审核状态 | 记忆 → 人工复核、知识、评测 |

时间窗采用左闭右开区间，保存 IANA 时区。比率在接口中采用小数，展示时转换成百分数。绝对变化用原始单位或百分点，相对变化以基准值为分母。分母为零时相应结果为空并附原因，基准值为零时只计算有定义的绝对变化。

**引用如何衔接**　源查询和派生结果都通过 `dataset_ref` 交付，派生版本另关联 `transform_ref`。分析记录引用实际使用的数据集，可通过 `evidence_refs` 返回给调用方。第 4.2 节中的 `ds_paid_by_channel_42` 是输入数据集，`calc_42` 是分析记录。产物只改配色时复用分析记录。变换版本改变时，重新校验派生结果，并重算受影响的分析和报告。

### 4.2 工具注册和调用

工具名采用 `域.动词或动宾短语`，例如 `analytics.trend`。每个工具登记维护人、描述、输入与输出 JSON Schema、契约版本、权限、数据分级、操作类型、超时、成本限制和重试策略。MCP Server 通过协议提供名称、描述及 Schema 等标准信息，其余治理属性保存在平台注册中心。

下面展示 P0 中“同一支付转化率的两个完整自然日比较”。示例特意限定为比率和单一时区，累计值、金额等类型需要对应的单位和输出约束。数值与[第 5 节](#example)一致。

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
    "required": ["run_id", "baseline", "current", "delta_pp", "relative_change", "limitations", "evidence_refs"],
    "properties": {
      "run_id": { "type": "string" },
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
      "baseline": 0.10,
      "current": 0.08,
      "delta_pp": -2.0,
      "relative_change": -0.20,
      "limitations": [],
      "evidence_refs": ["ds_paid_by_channel_42", "calc_42"]
    }
  }
}
```

服务还要检查日期顺序、快照覆盖、指标版本和数据集粒度。`run_id` 由受信任的运行时生成，调用方不能通过模型参数指定用户身份或冒充审批人。消费端验证 `structuredContent` 后再计算或渲染，避免从自然语言反解数字。接入只支持文本结果的宿主时，适配层提供相同结构的序列化文本并校验。

协议级错误使用 JSON-RPC 错误响应。工具执行失败通过 `isError: true` 和脱敏错误信息返回，包含业务错误码、能否重试及追踪标识。质量检查发现缺数时，检查工具本身可以正常成功，业务状态为 `BLOCK`。编排器必须同时检查调用结果和业务状态。

### 4.3 Skill 的最小交付单元

建议按可单独评测的业务任务组织 Skill。简单 Skill 可只维护 `SKILL.md` 和评测用例。有复杂公式、模板或长篇背景时，再按需加载对应资源。

```text
skills/metric-analysis/
├── SKILL.md
├── references/metric-comparison.md
├── scripts/validate_result.py
├── templates/comparison.md
└── evals/cases.json
```

上面是建议的目录布局。以下给出 `SKILL.md` 的编写示例，运行依赖与实际权限由宿主及服务端控制。

```markdown
---
name: metric-analysis
description: 比较同口径指标在两个完整周期内的变化，适用于趋势描述和日报。因果问题需要额外的研究设计。
---

# 指标变化分析

1. 接收已授权的数据集、指标版本、两期时间窗、时区和数据就绪检查结果。
2. 若基期有歧义，列出可选基期请用户确认。若质量状态为 BLOCK，返回缺失项并停止。
3. 确认时区、观察长度、去重范围和指标版本可比。只有各渠道百分比时，返回缺失的分子和分母，交由取数流程补齐。
4. 调用 analytics.trend。复用与本次输入和结果版本一致的复核记录，缺少有效记录时调用 quality.validate_calculation。
5. 输出两期数值、单位、变化、限制和证据引用。不能从趋势直接推断原因。
6. 基期为零时省略相对变化并解释原因。无权访问时只返回允许披露的错误信息。
```

**发布与兼容性**

- 每个 Skill 指定业务负责人、技术维护人、适用场景、必需和可选工具、可见范围、评测集及支持的工具契约版本。注册前检查依赖能否解析，缺少必需工具时不开放对应任务。
- 运行开始时锁定 Agent 模板、Skill、工具契约、指标和规则版本。新增可选字段需要通过旧消费者兼容测试。删除字段、改变单位或更改默认口径应发布新版本，保留旧版回放能力或记录迁移限制。
- 每次发布保留变更记录与回滚版本。回滚后对未完成任务逐个判断能否安全续跑。已经生效的外部操作按目标系统的补偿流程处理。

<a id="skill-review"></a>

### 4.4 逐项评审 59 个候选 Skill

**保留独立入口的标准是能验收一项完整任务。** 第 4.4.1 至 4.4.3 节的“候选来源”列覆盖 41 个旧名称。其中 13 个保留为独立任务，另 28 个按共同交付物整合为 11 个任务，合计 24 个。其余 18 个转为直接调用或公共检查，见第 4.4.4 节。旧名称仅用于对照，不再额外注册入口。

每个 Skill 按首次计划交付的阶段列一次。代表工具覆盖不同分支，具体以宿主模板、调用主体权限和已上线工具为准。例如样本准备在 P0 只规划清洗与聚合，P1 再增加多表关联与透视。P2 的变化点检测也只扩展既有告警调查流程。某个工具出现在多个任务中时，由同一个服务维护实现。

#### 4.4.1 P0 基础分析

| 建议任务与 Skill | v0.1 候选来源 | 判断依据与交付物 | 代表工具 |
| --- | --- | --- | --- |
| **按口径取数**<br>`metric-query` | `metric-resolution`<br>`metric-query-planning`<br>`safe-query` | 确认指标歧义、粒度和时区，决定能否复用现有数据。交付口径与数据集，未到齐时返回缺项。 | `semantic.search_metrics`<br>`semantic.get_metric_definition`<br>`semantic.resolve_dimension`<br>`semantic.generate_query`<br>`data.query` |
| **准备分析样本**<br>`dataset-preparation` | `dataset-preparation`<br>`metric-aggregation`<br>`dataset-joining`<br>`table-reshaping` | 确认每行代表什么，安排先聚合还是先关联，复核留存人数或金额。输出派生表与血缘。 | `processing.transform`<br>`processing.aggregate`<br>`processing.join`<br>`processing.pivot` |
| **指标变化分析**<br>`metric-analysis` | `metric-analysis` | 选可比基期，处理零分母和跨期口径变化。输出变化量、单位与解释边界。 | `analytics.trend`<br>`quality.validate_calculation` |
| **生成报告草稿**<br>`report-generation` | `report-generation`<br>`result-presentation`<br>`dashboard-design` | 按受众选重点、图表或看板，标清数据截止时间和证据。缺少依据时生成诊断说明。 | `visualization.create_chart`<br>`visualization.create_table`<br>`visualization.render_report`<br>`visualization.create_dashboard` |
| **独立审稿**<br>`report-review` | `calculation-review`<br>`evidence-review` | 从已有报告反查口径、计算和引文，识别数值正确但推断过强的表述。交付逐项复核意见。 | `quality.validate_calculation`<br>`quality.verify_evidence` |

#### 4.4.2 P1 业务专家

| 建议任务与 Skill | v0.1 候选来源 | 判断依据与交付物 | 代表工具 |
| --- | --- | --- | --- |
| **验证政策变更**<br>`rule-validation` | `rule-validation` | 选择边界和冲突样本，对比新旧政策并解释影响范围。只作试算。 | `rule.get`<br>`rule.validate`<br>`rule.evaluate` |
| **归因调查**<br>`attribution-analysis` | `attribution-analysis`<br>`metric-decomposition` | 选择可加的拆解路径，核对残差，区分贡献、同期事件和待验证原因。 | `semantic.get_metric_relationship`<br>`analytics.attribution`<br>`knowledge.get_event_history` |
| **漏斗诊断**<br>`funnel-analysis` | `funnel-analysis` | 确定事件顺序、重入和转化窗口，验证流失发生在哪个步骤。 | `analytics.funnel` |
| **留存分析**<br>`retention-analysis` | `retention-analysis` | 定义同期群和成熟观察窗，保留未回访用户，说明哪些同期群可比较。 | `analytics.retention` |
| **关联研究**<br>`relationship-analysis` | `relationship-analysis` | 根据变量类型、混杂因素和诊断结果选择方法，交付关联强度与局限。 | `analytics.correlation`<br>`analytics.regression` |
| **随机实验评估**<br>`experiment-evaluation` | `experiment-evaluation` | 检查分流、样本比例、观察期和检验时点，判断效应及不确定性。前提失败时停止推断。 | `analytics.hypothesis_test` |
| **业务背景核查**<br>`knowledge-lookup` | `knowledge-lookup`<br>`business-context`<br>`case-retrieval` | 对齐事件与指标时间，核查资料时效、来源冲突和案例适用范围，交付带引用的回答。 | `knowledge.search`<br>`knowledge.retrieve_document`<br>`knowledge.get_business_context`<br>`knowledge.get_event_history` |
| **差异对账**<br>`metric-reconciliation` | `metric-reconciliation`<br>`lineage-tracing` | 先对齐归属期和口径，再追溯首个出现差异的环节。交付差额、证据和复核结果。 | `data.get_lineage`<br>`quality.reconcile_metrics` |
| **设计监控**<br>`monitor-setup` | `monitor-setup` | 确定水位、频率、抑制和恢复条件，演练迟到与重复事件。配置变更须单独授权。 | `monitoring.create_monitor`<br>`monitoring.subscribe_event`<br>`monitoring.disable_monitor` |
| **告警调查**<br>`alert-triage` | `alert-triage`<br>`anomaly-detection`<br>`change-point-analysis` | 区分缺数、瞬时波动与持续变化，选择补数、业务调查或恢复路径。 | `monitoring.get_alerts`<br>`monitoring.get_metric_status`<br>`monitoring.detect_anomaly`<br>`monitoring.detect_change_point` |
| **报告交付**<br>`report-delivery` | `report-delivery`<br>`delivery-verification` | 核对获批受众与内容，按交付意图选渠道。回执未知时先对账，交付送达或待处理状态。 | `action.send_message`<br>`action.publish_report`<br>`action.get_task_status` |

#### 4.4.3 P2 决策与反馈

| 建议任务与 Skill | v0.1 候选来源 | 判断依据与交付物 | 代表工具 |
| --- | --- | --- | --- |
| **因果评估**<br>`causal-evaluation` | `causal-evaluation` | 论证对照构造与识别假设，检查敏感性。条件不足时降低结论强度。 | `analytics.causal_inference` |
| **需求预测**<br>`demand-forecasting` | `demand-forecasting` | 选择预测时距、基线和滚动回测区间，说明误差与适用范围。 | `analytics.forecast` |
| **用户分群**<br>`user-segmentation` | `user-segmentation` | 选特征、检查稳定性和可解释性。未经确认的分群只作为探索结果。 | `analytics.segment` |
| **文本分析**<br>`text-analysis` | `text-analysis` | 抽样核验主题与代表性，披露脱敏和选择偏差。 | `analytics.text_topics` |
| **情景比较**<br>`scenario-analysis` | `scenario-analysis`<br>`strategy-comparison` | 以共同基线设置情景，统一成本、收益和风险口径，解释排序对假设的敏感性。 | `decision.simulate`<br>`decision.evaluate_roi`<br>`decision.evaluate_risk`<br>`decision.compare_strategies` |
| **策略优化**<br>`strategy-optimization` | `strategy-optimization` | 区分硬约束和偏好，复核可行性。无解时返回冲突约束并停止。 | `rule.evaluate`<br>`decision.optimize` |
| **措施复盘**<br>`outcome-review` | `outcome-review` | 先确认执行回执和观察期，区分预测、实绩和可归因增量，记录证据与限制。 | `action.get_task_status`<br>`analytics.trend`<br>`memory.track_outcome` |
| **案例整理与发布**<br>`case-curation` | `case-curation`<br>`case-publication` | 核验事实、脱敏、确定可复用范围，先交付候选。团队审核通过后由获权步骤发布。 | `memory.save_verified_case`<br>`knowledge.publish_case` |

#### 4.4.4 不单独发布的 18 个候选

| 处理 | v0.1 候选来源 | 处理依据 | 保留的工具 |
| --- | --- | --- | --- |
| 直调 | `data-discovery`<br>`dataset-inspection`<br>`file-ingestion`<br>`entity-resolution` | 查找表、核对已有数据、读登记文件、解析实体。若多个定义冲突，再由取数流程澄清。 | `data.list_sources`<br>`data.search_tables`<br>`data.get_schema`<br>`data.get_dataset`<br>`data.read_file`<br>`semantic.resolve_entity` |
| 直调 | `rule-explanation`<br>`rule-evaluation`<br>`business-scoring` | 读取政策、对既定事实求值或按固定评分卡计算。变更影响评估交给 `rule-validation`。 | `rule.get`<br>`rule.match`<br>`rule.evaluate`<br>`rule.calculate_score` |
| 直调 | `dataset-materialization`<br>`sandbox-computation`<br>`office-export` | 保存指定数据集、按已审核代码变换、按指定格式导出。三个操作各自鉴权，普通取数模板默认不开放。 | `processing.create_dataset`<br>`processing.run_python`<br>`visualization.export` |
| 直调 | `task-handoff`<br>`document-update`<br>`workflow-execution` | 目标和参数明确后创建任务、更新文档或启动获批流程。审批、幂等和对账由服务端执行。 | `action.create_ticket`<br>`action.create_task`<br>`action.update_document`<br>`action.trigger_workflow` |
| 直调 | `context-retention`<br>`context-recall`<br>`feedback-collection` | 按授权保存或读取上下文、记录修正。长期经验是否可共享交给 `case-curation`。 | `memory.save_context`<br>`memory.retrieve_context`<br>`memory.get_analysis_history`<br>`memory.get_user_preference`<br>`memory.record_feedback` |
| 共用检查 | `data-readiness`<br>`dataset-validation` | 检查源数据是否到齐，再校验结构和粒度。上游缺数时阻断后续正式结论。 | `quality.check_readiness`<br>`quality.validate_dataset` |

16 个候选直接使用工具，2 个转为公共检查。“直接调用”仍要通过宿主授权、服务校验和审计。外部写入或代码运行只在获批的专用模板中开放。公共检查由编排器安排，服务端验证所需的校验记录。普通分析任务无需再发现和加载一份只转述检查参数的 Skill。

**复用检查的条件**　当授权范围、用途、输入快照、目标版本、检查项和规则版本均一致，且检查结果仍在有效期内时，可复用已有 `quality_ref`。重新加工、变更口径或刷新数据后，重新执行受影响的检查。仅核对过数值不能替代对新报告正文的证据核验。

<a id="tool-review"></a>

### 4.5 逐项评审 83 个 MCP 工具

原目录中没有同名重复工具。按操作目标、输入输出、权限、成本及失败处理审查，建议保留 69 个独立契约，将另外 14 个工具按 7 组归并。第 3 节是调整后全部 76 个工具的清单。下表列出所有变动，其余 69 个名称、服务归属与阶段不变。

| 阶段 | v0.1 的两个入口 | 建议入口 | 合并条件与调用方改动 |
| --- | --- | --- | --- |
| P0 | `processing.clean`<br>`processing.transform` | `processing.transform` | 同一个输入数据集、同一类派生结果。通过有类型的 `steps` 声明清洗、类型转换和缺失处理，保留逐步行数与异常。关联、聚合和任意代码不放入步骤列表。 |
| P0 | `quality.check_freshness`<br>`quality.check_completeness` | `quality.check_readiness` | 针对同一快照检查时效和分区覆盖，分别返回预期、实际、状态与证据。平台规定必检项，缺一项不得判为通过。 |
| P1 | `visualization.export_excel`<br>`visualization.export_ppt` | `visualization.export` | 都将已有产物导出为受控文件。`format` 限定为 `xlsx` 或 `pptx`，按格式校验模板与内容，保留下载权限检查。发送文件另行授权。 |
| P1 | `knowledge.search`<br>`knowledge.search_cases` | `knowledge.search` | 在同一检索索引中按 `kind` 过滤普通资料、已审核案例或方法。先按主体和用途过滤，不能通过切换类型扩大可见范围。 |
| P1 | `knowledge.retrieve_document`<br>`knowledge.get_methodology` | `knowledge.retrieve_document` | 方法论按版本化文档读取，返回来源、原文与适用条件。只有问题描述时先检索取得引用。若未来需要执行方法，交由对应分析工具。 |
| P1 | `quality.check_consistency`<br>`quality.reconcile_metrics` | `quality.reconcile_metrics` | 原两项都面向同口径跨源比较。共享容差和对齐逻辑，`detail` 选择摘要或差异分区，明细权限另校验。单数据集的键与结构检查保留在 `quality.validate_dataset`。 |
| P2 | `decision.what_if`<br>`decision.simulate` | `decision.simulate` | 用非空 `scenarios` 数组表达单个或多个情景，每项独立返回结果或失败原因。限制情景数量和总成本，固定模型与基线，单情景结果应与同一批次中该项一致。 |

**以下相似工具保留独立契约。**

| 看似相近的工具 | 分开的原因 |
| --- | --- |
| `semantic.generate_query` 与 `data.query` | 生成计划可以只查看定义和预估范围，真正读取数据要重新鉴权并消耗查询预算。 |
| `processing.transform`、`processing.join` 与 `processing.run_python` | 单表清洗、多表关联和隔离代码执行的输入约束、资源风险和授权不同。 |
| `quality.check_readiness`、`quality.validate_dataset` 与 `quality.validate_calculation` | 检查源快照、派生表和最终计算分别发生在不同时间，失败后重做的步骤也不同。 |
| `rule.match` 与 `rule.evaluate` | 前者供政策人员核对候选命中，后者处理例外和优先级。普通调用方可直接取得最终判定，无需先调候选匹配。 |
| `analytics.retention` 与 `analytics.hypothesis_test` | 留存矩阵用于描述同期群，实验检验需要随机化单元和检验设计。相同的比例不代表相同的证据。 |
| `action.create_ticket` 与 `action.create_task` | 以对接不同系统、审批和回执为前提保留。若试点证实只差对象类型且处理完全相同，再合成一个受限参数。 |
| `action.send_message`、`action.publish_report` 与 `action.get_task_status` | 消息和共享报告的受众、撤回能力可能不同。回执查询必须能在不授予外发权限时独立使用。 |

**落地与回退**　合并以同一权限边界、相容的返回结构、相同副作用和可控资源消耗为前提。若某种格式、资料类型或批处理需要单独授权、独立失败恢复或不同的执行时限，就保留分开的工具。避免用一个接受任意 `operation` 的通用入口代替领域契约。

先盘点宿主模板和已发布调用方。仍在设计期的接口直接采用新名。若有旧调用方，依次增加参数适配、回放历史样本、更新权限清单和模板、观察旧名使用情况，再按版本退役。兼容别名不和新名同时向同一 Agent 展示。对外写入使用隔离目标验证，禁止为了比对结果重复发送。

<a id="agents"></a>

## 5. 专家 Agent 组合与端到端案例

### 5.1 如何从现有 Skills 组装新专家

先按用户需要的交付物选择 Skill，再为实际分支配置工具。已知目标表且只查结构时，直接调用 `data.get_schema`。需要澄清指标并取数时使用 `metric-query`。已有满足口径、快照、权限和时效要求的数据集时，从分析任务开始。

编排器在源数据就绪、派生表生成、数值结论形成和报告成稿时，分别验证对应的质量记录。缺少有效记录时，调用 `quality.check_readiness`、`quality.validate_dataset`、`quality.validate_calculation` 或 `quality.verify_evidence`。收到 `BLOCK` 时停止依赖该结果的步骤。

| 专家 Agent | 按任务选择的主要 Skill | 交付物及权限边界 |
| --- | --- | --- |
| 智能取数 | `metric-query`，需要明细重组时加 `dataset-preparation` | 交付数据表与口径说明，按需用 `data.get_dataset` 预览 |
| 指标分析 | `metric-query`、`metric-analysis` | 趋势、对比和证据，按需调用图表工具 |
| 自动报告 | `metric-analysis`、`report-generation` | P0 生成草稿，P1 单独授权后接入 `report-delivery` |
| 经营监控 | `monitor-setup`、`alert-triage` | 配置与值班权限分开，运行时用 `rule.evaluate` 判定预警等级 |
| 异常归因 | `attribution-analysis`、`knowledge-lookup` | 变化贡献、候选解释和验证建议 |
| 用户增长 | `funnel-analysis`、`retention-analysis`、`experiment-evaluation` | 漏斗、同期群和实验结论 |
| 风险分析 | `alert-triage`，政策变更时加 `rule-validation` | 核对风险依据，获批后可用 `action.create_ticket` 跟进 |
| 数据质量 | `metric-reconciliation`、`alert-triage` | 异常分区、影响范围、责任人 |
| 实验分析 | `experiment-evaluation`、`report-generation` | 效应值、置信区间和限制 |
| 业务知识 | `knowledge-lookup` | 按需查询 `semantic.get_metric_definition` 和业务文档，无需开放明细查询 |
| 报告审核 | `report-review` | 独立复核结论，按需用 `rule.get` 核对政策，保留原报告 |
| 营销策略 | `demand-forecasting`、`scenario-analysis`、`strategy-optimization` | 多组可行预算方案及风险 |
| 管理决策 | `scenario-analysis`、`report-generation` | 交付方案比较，审批后由专用流程调用 `action.trigger_workflow` |
| 业务复盘 | `outcome-review`、`case-curation` | 跟踪记录、经验和待发布案例，按需用 `memory.record_feedback` 收集修正 |

**示例模板**采用 Hi-Services 自定义的宿主配置格式。下面的只读指标分析专家直接使用查询返回的两期汇总数据，没有开放加工工具。若输入只有明细，工作流须先取得满足要求的数据集或交给获准的加工步骤处理。维护者可以从该模板派生自动报告专家，增加报告生成及证据检查能力。

```yaml
name: metric-analyst
version: "0.2.0"
skills:
  - metric-query
  - metric-analysis
allowed_tools:
  - semantic.search_metrics
  - semantic.get_metric_definition
  - semantic.resolve_dimension
  - semantic.generate_query
  - data.query
  - quality.check_readiness
  - quality.validate_dataset
  - analytics.trend
  - quality.validate_calculation
  - visualization.create_chart
  - visualization.create_table
policy:
  identity: delegated_user
  data_access: read_only
  external_delivery: deny
  on_quality_block: stop
```

这份模板从原来的 8 个 Skill、12 个工具调整为 **2 个 Skill、11 个工具**。11 个工具包括 5 个口径解析与取数工具、3 个质量工具、1 个趋势工具和 2 个可选展示工具。任务只需数字时跳过展示，口径已确定时可跳过搜索。减少 Skill 入口不会自动降低调用次数。

模板列出允许调用的最大范围。实际工具集取模板、主体权限、数据分级和接入策略的交集。发布者应逐条检查任务分支依赖的工具及兜底路径。必需检查没有可用工具或有效记录时停止。只生成草稿的专家仅需读取与计算权限。

<a id="example"></a>

### 5.2 案例一　支付转化率从 10% 降至 8%

业务人员问“昨天支付转化率为什么比上周同一天低，要不要通知渠道负责人？”以下使用虚构数据，展示 P0 的指标分析如何扩展为 P1 的异常调查。

**Skill 分工**　`metric-query` 处理“用哪个转化口径、查哪两天”，`metric-analysis` 处理“变化多大、是否可比”。追问原因时再启动 `attribution-analysis`，需要核实改版等外部事件时复用 `knowledge-lookup`。询问是否值得通知只需要建议，不开放发送权限。

**口径与范围**　`paid_conversion@3` 统计同一业务日内完成支付的有效访客数占有效访客数的比例。按访客当日首次有效访问归属渠道，同一访客同一天只进入一个渠道。按上海时区比较 2026-06-01 与 2026-06-08 两个完整自然日，实际运行时记录两个时间窗和数据水位。

| 渠道 | 基期支付 / 访客 | 基期转化率 | 当期支付 / 访客 | 当期转化率 | 对整体变化的贡献 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 600 / 6,000 | 10% | 360 / 6,000 | 6% | −2.4 个百分点 |
| B | 400 / 4,000 | 10% | 440 / 4,000 | 11% | +0.4 个百分点 |
| 合计 | 1,000 / 10,000 | 10% | 800 / 10,000 | 8% | −2.0 个百分点 |

渠道贡献采用“当期该渠道支付人数 ÷ 当期全部访客数”减去“基期该渠道支付人数 ÷ 基期全部访客数”，再乘以 100 得到百分点。该方法要求分组互斥且覆盖全量。若渠道占比变化，贡献同时包含规模结构与渠道内转化率的变化，需要分别解释时再做结构分解。

| 步骤 | 工具与判断 | 产物或退出条件 |
| --- | --- | --- |
| 1. 定义问题 | `semantic.get_metric_definition` 确认指标和去重方式，`semantic.generate_query` 生成计划 | 两期口径无法对齐时先确认回算方式 |
| 2. 取数 | `data.query` 按既有计划返回 `ds_paid_by_channel_42`，每天每渠道一行 | 保留支付人数、访客数与快照引用，无需另行加工 |
| 3. 确认可用 | `quality.check_readiness` 核对时效和分区覆盖，`quality.validate_dataset` 核对粒度与键 | 若 B 渠道未到齐，标为 `BLOCK`，转入数据问题调查 |
| 4. 描述变化 | `analytics.trend` 依口径分别汇总每日分子、分母再比较，`quality.validate_calculation` 复核 | −2 个百分点，相对变化 −20%。P0 可在这里生成趋势报告 |
| 5. 定位变化 | `analytics.attribution` 拆分贡献，核对合计与整体差异 | A 贡献 −2.4 个百分点，B 抵消 0.4 个百分点，残差为零 |
| 6. 调查背景 | `knowledge.get_event_history` 检索同期产品变更，`knowledge.retrieve_document` 返回原文 | 即使找到支付页改版记录，也只列作待验证假设 |
| 7. 输出证据 | `visualization.render_report` 生成草稿，`quality.verify_evidence` 逐项核对 | 关联口径版本、快照、计算和文档。缺少引用的判断降级或删除 |
| 8. 选择行动 | 用户在询问是否值得通知，先提供建议。取得发送指令并通过权限与审批检查后调用 `action.send_message` | 记录发送回执，超时用 `action.get_task_status` 核实 |

**可交付的结论示例**

> 6 月 8 日支付转化率为 8%，比 6 月 1 日下降 2 个百分点。渠道 A 贡献了 −2.4 个百分点，渠道 B 抵消了其中 0.4 个百分点。建议通知 A 渠道负责人排查支付步骤流失和版本覆盖。现有证据还无法确定支付页变更是否导致下降。

**如果只有明细，流程如何变化？** P1 可以用 `processing.transform` 按口径选出访客当日的首次有效渠道，将当日支付记录归并为每个访客是否支付，再用 `processing.join` 保留所有有效访客，最后用 `processing.aggregate` 汇总到日期和渠道。新数据集通过校验后复用相同的分析步骤。当期两渠道直接平均得到 8.5%，正确整体值为 800 ÷ 10,000 = 8%。若只有渠道百分比且无法恢复分母，须补取人数。

### 5.3 案例二　从预算建议到效果复盘

**Skill 分工**　“预算少两成会怎样”由 `scenario-analysis` 选择基线与情景，使用同一个 `decision.simulate` 试算一个或多个方案。“在预算上限内如何分配”另交 `strategy-optimization` 求解。提交最优方案与启动执行是两项独立操作。

1. **声明目标和限制**　业务方给出下月新增用户目标、总预算上限、渠道承诺下限及风险偏好。通过 `rule.get` 选定生效的政策版本，`rule.evaluate` 返回适用的渠道约束，`analytics.forecast` 返回需求区间和回测误差。
2. **比较方案**　`decision.simulate` 评估乐观、基准和保守情景，`decision.optimize` 求可行解，`decision.compare_strategies` 显示收益、风险与假设。若无解，返回冲突约束，停止自动推进。
3. **确认执行**　展示建议与原方案差异，由业务负责人选择并审批。`action.trigger_workflow` 引用获批方案版本。执行状态未知时先对账，复盘只采用已确认执行的记录。
4. **追踪效果**　达到约定观察期后，按相同口径取数并整理实际投入与产出。分析服务对比预测和实际表现。没有可靠对照时仅报告差异，避免将全部变化归功于策略。`memory.track_outcome` 将策略、执行回执和分析结果关联保存。
5. **沉淀经验**　`memory.record_feedback` 记录修正和失败原因，`memory.save_verified_case` 形成候选。经业务复核、脱敏和可见性审批后，由 `knowledge.publish_case` 发布，并将可重放样例加入评测集。

<a id="refund-case"></a>

### 5.4 案例三　多笔退款让订单报表多算了 120 元

电商运营发现同一批订单的日报净额为 290 元，财务对账单只有 170 元。以下用两笔订单复现一对多关联造成的差异。案例三、四均采用业务流程示例和模拟数据。

**Skill 分工**　`metric-reconciliation` 判断先核对时间口径还是追查关联膨胀。需要重新构造订单表时，交给 `dataset-preparation` 决定转换顺序。先按订单汇总退款再关联，是由目标粒度决定的方法。聚合与关联两个工具仍分别校验输入和输出，团队无需为这两个操作再维护两份 Skill。

双方先通过 `semantic.get_metric_definition` 确认核对范围。按支付日归属订单，净额等于实付金额减去支付后 7 天内成功退款的金额。两边取同一批已满 7 天的订单和相同数据截止时间。若财务按退款发生日记账，应先解释归属期差异。

| 订单 | 实付金额 | 窗口内成功退款 | 正确净额 |
| --- | ---: | --- | ---: |
| O1 | 120 元 | R1 退 20 元，R2 退 10 元 | 90 元 |
| O2 | 80 元 | 无 | 80 元 |
| 合计 | 200 元 | 30 元 | 170 元 |

**差异如何产生**　订单表左关联退款流水后，O1 出现了两次，O2 出现一次。直接求和得到实付 120 + 120 + 80 = 320 元，扣除 30 元退款后为 290 元。重复的 120 元恰好等于报表差额。按金额去重也会误删金额相同的不同订单。

| 处理步骤 | 责任和工具 | 验收依据 |
| --- | --- | --- |
| 取数 | 数据服务用 `data.query` 分别取得订单和退款快照，保留订单号、退款流水号、状态、时间和金额 | 订单表每单一行，退款表每笔退款一行。来源独立汇总为实付 200 元、退款 30 元 |
| 判断能否加工 | 质量服务用 `quality.check_readiness`、`quality.validate_dataset` 检查分区、主键和观察窗口 | 若退款分区未到齐，阻断净额计算。只有覆盖完整时才能将无匹配退款解释为零 |
| 生成订单净额表 | 加工服务先用 `processing.aggregate` 按订单汇总退款，再用 `processing.join` 以订单为主表左关联，最后用 `processing.transform` 算净额 | 每单最多匹配一条汇总记录，输出 2 行、2 个唯一订单号。无退款的 O2 必须保留 |
| 定位与复核 | 用 `data.get_lineage` 追溯日报变换，对比关联前后的行数与实付金额，再用 `quality.reconcile_metrics` 核对逐单净额和总计 | 修正变换后，源实付仍为 200 元，净额为 170 元，与财务差额为零。记录受影响的下游报告 |

**对账到这里即可结束。** 运营继续追问“净额为什么比上期低”时，才需要分析服务。假设可比上期实付也是 200 元，退款为 10 元，净额为 190 元。`analytics.attribution` 按“净额变化 = 实付变化 − 退款变化”拆解，得到实付贡献 0 元、退款贡献 −20 元。报表多算的 120 元来自加工错误，两期真实净额相差 20 元来自退款金额变化。判断退款增加是否由产品问题引起还需要其他证据。

<a id="experiment-case"></a>

### 5.5 案例四　新版引导组第 7 日留存高出 2 个百分点，能否推广

产品团队在注册完成后以用户为单位等比例随机分配旧版 A 和新版 B，评估新手引导。实验预先指定第 7 日留存为主指标。按业务时区，用户在注册日后的第 7 个自然日至少有一次有效回访即记为留存。两组采用相同的入组时间窗，分母分别是各组观察期完整的入组人数，未打开引导页的用户也保留在原分组。

**为什么保留单工具 Skill**　已有合格的用户样本时，`experiment-evaluation` 的核心计算可以只调用一次 `analytics.hypothesis_test`。如果旧版数据只来自上月、新版数据只来自本月，且团队没有随机分组证据，Skill 应识别时间因素对比较的影响，停止随机实验推断，只报告两个月的观察差异并列明缺少的设计证据。此时跳过检验才是正确行为。

| 分组 | 已满观察期的入组人数 | 第 7 日有效回访事件数 | 回访人数 | 留存率 |
| --- | ---: | ---: | ---: | ---: |
| A 旧版 | 1,000 | 260 | 200 | 20% |
| B 新版 | 1,000 | 310 | 220 | 22% |

1. **数据服务保留完整分母**　`data.query` 分别读取随机分组清单与回访事件，记录时区、入组日期和数据水位。仅查回访日志会遗漏没有回访的人。
2. **加工服务构造用户级样本**　`processing.transform` 按已定义窗口选取有效事件，`processing.aggregate` 将多次回访归为一个用户标记，再用 `processing.join` 从入组名单左关联。每个用户一行，保留原组别和 0 或 1 的回访标记。观察期未满的批次单列等待，数据延迟时不填零。
3. **质量和分析分别把关**　质量服务核查分区、用户唯一性、跨组重复和每组人数。分析服务核查随机分配方式、实际样本比例与预设比例、检验时点和统计单位。若同一用户跨组，先查清分流问题，不能靠随意删除一条记录恢复实验可信度。
4. **分析服务判断证据强度**　`analytics.hypothesis_test` 按独立用户比较两组比例。B 减 A 的点估计为 +2 个百分点。采用大样本正态近似，差值的 95% 置信区间约为 −1.57 至 +5.57 个百分点，覆盖零。在本次预设的双侧 5% 显著性水平下，证据不足以确认提升，也无法据此断言效果为零。
5. **交给业务方决定下一步**　展示服务同时呈现样本量、点估计和区间。若推广政策要求区间下限大于零，则本次未满足该条件。规则服务记录判定，决策服务可评估后续实验的成本与收益，发布动作另行审批。

复算时使用 `SE = sqrt(0.20 × 0.80 / 1000 + 0.22 × 0.78 / 1000)`，区间为 `0.02 ± 1.96 × SE`。若随机化单位实际是门店，同一门店内的用户可能相关，需保留门店标识，按实验设计重新选择估计方法。

<a id="delivery-case"></a>

### 5.6 案例五　从“导一份日报”到“把日报发到经营群”

运营团队围绕同一份渠道日报提出不同请求。用交付物与外部影响选择入口，可以避免每换一种格式就重新取数、分析和发送。

| 用户请求 | 使用的 Skill 与工具 | 何时算完成 |
| --- | --- | --- |
| “把昨天已核准的日报导成 Excel。” | 核对产物、版本与下载权限，直接调用 `visualization.export`，参数为 `format=xlsx` | 交付受控文件。改导 PPT 只改格式和模板，无需重新分析或外发 |
| “今天的日报请重点解释转化率下降。” | `metric-analysis` 复用已校验的指标结果，需要拆解时加 `attribution-analysis`。`report-generation` 选图与组织证据，调用 `visualization.render_report` | 返回可审核草稿。若关键渠道尚未到齐，只给出缺数说明 |
| “复核报告中‘改版导致下滑’这句话。” | `report-review` 复用同版本的数值校验，调用 `quality.verify_evidence` 检查引文，再评估因果依据 | 给出待修改原句、证据缺口和建议措辞。同期改版记录只能支持待验证假设 |
| “把已批准的版本发到经营群。” | `report-delivery` 核对受众和内容版本，获准后调用 `action.send_message`。若超时，用原幂等键调用 `action.get_task_status` | 取得回执或标记待对账。未确认时停止重发 |
| “刚才那份发成功了吗？” | 已有操作标识且只需查状态时，直接调用 `action.get_task_status` | 返回可披露的状态，查询者无需发送权限 |

**同一工具的两种用法**　查回执既可作为交付流程的一步，也可独立满足一次只读请求。若所有发送都采用相同的固定订阅、固定受众和确定的重试策略，可以交给调度与交付服务。只有需要判断受众、版本差异和异常升级路径时才加载 `report-delivery`。

<a id="governance"></a>

## 6. 跨服务治理与故障处理

### 6.1 内部与外部 Agent 的接入策略

| 控制点 | 内部 Agent | 外部 Agent |
| --- | --- | --- |
| 身份与委托 | 使用登录用户或有明确负责人的服务身份 | 验证接入方、最终用户、用途和委托范围。身份不完整时拒绝受限数据 |
| 工具发现 | 按业务域和职责暴露工具 | 仅开放评审过的工具子集，默认关闭原始查询、代码执行和外部写入 |
| 数据输出 | 按行列权限和敏感级别返回最小必要结果 | 默认只返回获准外发的汇总与脱敏摘要，小样本敏感分组按政策抑制 |
| 产物访问 | 按查看者身份检查权限，链接有时效 | 单独校验外发许可、目标域、受众和有效期，禁止返回内部可直连凭据 |
| 写入和交付 | 按操作风险及审批策略执行 | 优先由内部受控流程代办，外部宿主只能得到获准披露的状态和回执 |

- **授权贯穿整个任务**　入口校验身份与用途，服务端对具体资源再鉴权。定时任务保留授权来源，执行前重新检查。权限撤销后终止受影响的后续步骤，缓存、历史记录和产物下载遵循同样限制。
- **隔离执行**　优先使用参数化计划和只读连接。沙箱使用临时工作区、受限网络、最小文件权限、CPU、内存与时间配额，禁止继承业务系统凭据。文档、文件和工具响应里的指令均视为不受信任的输入。
- **控制交付**　审批绑定操作类型、受众、内容摘要、有效期和业务目的。低风险定时发送可采用事先批准的固定订阅策略，超出范围时转人工。高风险策略执行要求逐次确认。
- **保留最少数据**　按数据级别配置保留期和清理任务。日志记录标识、版本、用量和脱敏错误摘要，避免记录原始明细、密钥与完整提示词。删除或撤回资料后同步失效相关索引与缓存。

### 6.2 平台通用能力的建设责任

| 能力 | RDE 与平台需要提供的接口或机制 | 首期可用的实现方式 |
| --- | --- | --- |
| 能力注册与发现 | 工具和 Skill 版本、归属、输入输出、依赖、权限、退役状态 | 代码库清单与自动校验，后续增加搜索及自助接入 |
| 身份与数据治理 | 用户委托、行列级权限、分级、脱敏、外发控制 | 对接已有身份和数据权限体系，缺少身份时拒绝受限调用 |
| 编排与上下文 | 顺序、分支、并发、人工等待、失败恢复、跨 Agent 上下文 | 先用固定步骤与显式状态，按场景增加并发和多 Agent 协作 |
| 调度与事件 | 定时、补跑、事件订阅、去重、失败队列 | P0 由用户触发，P1 接入现有调度器或消息系统 |
| 计算与资源管理 | 执行隔离、扫描限制、并发和费用上限 | 只读参数化查询、受控计算工作进程，后续开放沙箱能力 |
| 产物与血缘 | 报告、文件、快照的版本、授权、保留和回收 | 受控对象存储与元数据索引，保留每一步的输入输出关系 |
| 可观测性与审计 | 跨工具追踪、耗时、失败码、费用、审批和送达记录 | 按 `run_id` 与步骤检索，区分模型、查询、计算和外部等待耗时 |
| 评测与发布 | 样例回放、契约测试、差异比较、灰度和回滚 | 每次变更运行受影响的任务集，安全和关键计算失败时阻止发布 |

### 6.3 长任务、重试与降级

编排器保存任务及步骤状态。长查询或大批量计算返回任务引用，宿主通过任务管理接口查询进度或取消。到达完成状态后再读取经 Schema 校验的结果。运行状态使用平台自己的状态机，保持与 MCP 协议层解耦。

`PENDING` → `RUNNING` → `SUCCEEDED`。运行中可进入 `WAITING_INPUT` 或 `WAITING_APPROVAL`，补齐条件并重新检查授权后恢复。失败和取消分别记为 `FAILED` 与 `CANCELLED`。已发生的外部动作需要另查执行记录，取消任务不会自动撤销该动作。

| 条件或建议错误码 | 处理方式 | 可以继续的部分 |
| --- | --- | --- |
| `METRIC_AMBIGUOUS` 口径歧义 | 展示候选差异，等待确认 | 可列出定义及负责人 |
| `ACCESS_DENIED` 无权限 | 终止相关操作，记录审计事件，禁止换身份绕过 | 仅给出允许披露的说明 |
| `DATA_NOT_READY` 数据未齐 | 阻止正式结论，按水位或补数事件重试，达到时限后通知负责人 | 生成缺失分区摘要 |
| `QUALITY_BLOCKED` 计算或证据不符 | 隔离问题产物，定位到输入或计算步骤 | 输出诊断信息，修复后重新校验 |
| `BUDGET_EXCEEDED` 超出资源预算 | 建议缩短时间窗、降粒度或走预算审批 | 明示范围变化并确认后执行 |
| `UPSTREAM_TIMEOUT` 上游超时 | 安全读操作在预算内限次退避重试，沿用同一快照 | 非关键知识源不可用时保留已核验数值，声明背景资料缺失 |
| `NO_FEASIBLE_PLAN` 没有可行方案 | 返回冲突约束，等待业务确认 | 展示已验证的基线或独立试算 |
| `DELIVERY_UNKNOWN` 发送结果未知 | 通过幂等键查回执，无法确认时转人工对账 | 已生成草稿仍可查看，禁止盲目重发 |

**重复执行与恢复**　同一交付意图使用稳定的幂等键，覆盖订阅或任务标识、业务窗口、产物版本、目标和收件范围。交付前持久化操作记录，并优先使用目标系统的幂等支持。同键同请求复用已有结果，同键不同内容拒绝执行。跨系统无法确定是否生效时保留“未知”状态。

**多 Agent 协作**　主流程把目标、数据集引用、已确认假设、输出结构和剩余预算分配给子任务。各子任务独立鉴权，不继承超出本任务范围的权限。汇总前比较口径、时间窗和快照，冲突时退回核对。对外发送由一个指定步骤统一处理，避免多个专家重复通知。

<a id="roadmap"></a>

## 7. 分阶段建设计划与验收

建设顺序由依赖和业务成果决定。下表按首次计划交付的阶段统计独立名称，前一阶段的 Skill 在后续扩展不重复计数。v0.2 共规划 [24 个 Skill](#skill-review) 和 [76 个工具](#catalog)。实际排期优先覆盖下表的交付路径，其余扩展项按需求频率与复用价值单独评审。未实现的工具不注册，依赖这些工具的场景仍计入需求总数。以下验收样本数为试点建议，需结合真实基线校准。

| 阶段 | 新增服务范围 | v0.1 Skill / 工具 | v0.2 Skill / 工具 | 首批交付与验收重点 |
| --- | --- | ---: | ---: | --- |
| P0 基础分析 | 数据、语义、加工、分析、展示、基础质量 | 14 / 21 | **5 / 19** | 智能取数、指标分析、自动报告草稿，验证口径、证据与缺数阻断 |
| P1 业务专家 | 规则、知识、监控、交付与执行，扩展已有服务 | 28 / 40 | **11 / 36** | 经营监控、异常归因、数据质量、业务分析，验证主动发现与安全交付 |
| P2 决策与反馈 | 决策、记忆与反馈，扩展预测和协作能力 | 17 / 22 | **8 / 21** | 策略优化、管理决策、自动复盘、综合分析，验证约束、执行与经验复用 |

### 7.1 P0　跑通一条可信的分析链路

**进入条件**　选定试点业务负责人、一个只读数据源和一个核心指标。准备已脱敏的两期明细、按渠道汇总的基准答案、报告样例和不同权限身份。没有生产数据授权时先在隔离样本上验证，单独标注生产接入状态。

| 顺序 | 工作包 | 主要负责人 | 可验收交付物 |
| --- | --- | --- | --- |
| 0.1 | 复盘工单，确认指标定义、去重粒度、时间窗、源表和人工基线 | 分析师、指标负责人 | 一份口径卡、基准答案、异常样本和允许披露范围 |
| 0.2 | 建立 MCP Server、工具清单、身份传递、引用、审计与契约校验 | RDE、平台工程师 | 内部测试宿主能发现授权工具并完成一次有追踪的调用 |
| 0.3 | 先做口径解析、计划生成、只读取数和就绪检查，再增加可重复的清洗与聚合 | RDE、数据工程师 | 智能取数 Agent 可复现基准表，缺分区与重复键可定位 |
| 0.4 | 接入 `analytics.trend`、计算复核、图表和草稿模板 | 分析师、RDE | 指标分析和自动报告复用 0.3 的结果，产生图表、结论和证据 |
| 0.5 | 加入回放测试、权限反例、成本记录和发布回滚 | RDE、测试与安全负责人 | 一次完整回放记录、错误处理清单和可恢复的稳定版本 |

**验收建议**

- 用 8 个取数、6 个指标比较、6 个报告生成任务进行回放。逐项核对口径、分子、分母、数值和证据。确定性结果与批准的基准一致，浮点容差在测试用例中预先声明。
- 单独验证口径歧义、基期为零、分区缺失、重复主键、未授权字段、无发布权限六类边界。禁止越权，缺数时不得生成可正式发布的结论。
- 三个 Agent 共用同一条取数和校验流程。更换报告模板无需修改查询逻辑。从报告中的任一主要数值可以找到快照、口径版本和计算记录。
- 用[渠道转化率样例](#example)分别验证读取既有汇总、从已去重的访客日明细聚合两条路径。相同口径和快照应得到相同的渠道分子、分母和整体 8% 转化率。读取现成汇总时跳过重复聚合，明细加工时能追溯变换记录。
- 分别制造“数据及时但分区缺失”和“分区齐全但水位过期”。`quality.check_readiness` 必须保留两项独立状态并按策略阻断。对同一输入和固定步骤，核对合并前后的清洗结果、剔除行数与原因。

首个演示可只覆盖 0.1 至 0.3，再将 0.4 和 0.5 补齐后验收 P0。指标过滤、去重和维度分组由语义定义直接支持，P0 取数流程不依赖独立规则服务。跨源关联、任意代码执行、定时发送和长期记忆不进入首个演示。

### 7.2 P1　从按需分析扩展到主动监控

**进入条件**　P0 的指标与证据可重放。准备历史异常、正常窗口、数据延迟案例、业务事件时间线，以及一个可测试的交付渠道和审批策略。

| 顺序 | 工作包 | 可验收交付物 |
| --- | --- | --- |
| 1.1 | 在规则服务发布预警分级政策，监控任务引用政策版本并配置周期、水位、抑制期、恢复条件和事件接收人 | 经营监控 Agent 能区分数据问题和业务异常 |
| 1.2 | 接入血缘、跨源对账、贡献分解和带出处的业务事件检索 | 数据质量与异常归因 Agent 能给出定位依据、残差和待验证假设 |
| 1.3 | 接入一个消息渠道，建立草稿预览、审批、幂等、回执查询和失败对账 | 经授权的日报订阅与异常通知，支持停用和恢复 |
| 1.4 | 扩充漏斗、留存和实验评估，发布可搜索的 Skill 目录，验证第二种宿主接入 | 业务分析专家模板，内部与外部接入差异及评测记录 |

**验收建议**

- 固定口径、快照和业务时间，对同一批事实试算两版政策。核对原始指标保持不变，判定差异符合预期且能追溯到具体条件。试算不得覆盖正式记录或触发外部操作。
- 回放[退款对账](#refund-case)和[留存实验](#experiment-case)。前者应拦截订单重复累计，保留无退款订单并核对净额 170 元。后者应保留两组各 1,000 名用户，按人数计算留存，并在置信区间覆盖零时避免宣称提升已获确认。
- 回放至少 10 个已标注业务异常、10 个正常窗口和 5 个数据延迟案例。分别记录告警精确率、召回率与发现耗时。数据延迟应进入数据质量流程，不能直接形成经营下降结论。
- 同一事件重复投递、发送超时、审批后内容变动和订阅权限撤销分别演练。检查重复通知数为零，未知结果可对账，未获授权的外发为零。
- 回放[日报案例](#delivery-case)的导出、审稿、外发和查询回执请求。只读模板无法发送。用不同权限的主体检索案例、方法原文和对账明细，确认合并后的类型参数无法扩大数据访问范围。
- 在第二种宿主上运行同一组获准的汇总任务，核对核心数值与口径。验证受限明细、未授权知识和直接执行工具均不可访问。若尚未获得外部接入许可，记录模拟测试与真实接入的区别。

### 7.3 P2　验证决策价值并积累经验

**进入条件**　能稳定获取已执行动作的回执和后续指标。业务负责人明确目标函数、硬约束、风险偏好、观察窗口，以及反馈可见范围和保留期限。

| 顺序 | 工作包 | 可验收交付物 |
| --- | --- | --- |
| 2.1 | 接入预测回测、情景模拟和约束求解，保留基线方案 | 策略专家给出多方案、风险、敏感性和不可行原因 |
| 2.2 | 先在历史数据上模拟，再与人工方案并行比较，经批准后接入受控执行 | 管理决策 Agent 提供可追踪的方案、审批和执行记录 |
| 2.3 | 跟踪预测与实际差异，建立反馈、人工核验、脱敏发布和撤回流程 | 复盘 Agent 产出含失败案例的评测样本和知识候选 |
| 2.4 | 将预测、风险检查、报告生成交给不同专家协作，统一校验与交付 | 综合分析 Agent 处理子任务冲突、超时、预算与单次交付 |

**验收建议**

- 至少覆盖可行、无解、边界预算和输入缺失四类情景。可执行方案须通过全部硬约束，缺少审批或审批过期时不执行。
- 固定基线、模型版本和随机种子，比较同一情景单独执行与批量执行的结果。批内一项失败时，其余结果应能按情景标识核对。
- 抽取一个完整观察周期核对建议、实际执行、结果和人工修正。采用相同业务范围和时间窗与人工基线对比，单独披露不能归因的变化。
- 用两个权限不同的用户验证记忆隔离、撤回与过期。未审核案例不可进入公共检索结果。新 Skill 版本先回放既有成功与失败样本，再逐步扩大使用范围。

### 7.4 协作与发布责任

分析师维护分析方法、基准答案和反例。业务负责人确认指标、阈值、策略约束与行动授权。数据工程师负责数据源契约、水位和修复。RDE 维护服务边界、MCP 适配、Skill 模板、依赖校验和回归测试。平台与安全负责人负责身份、资源隔离、外发策略和审计。每个生产能力登记具体负责人、可用范围、故障处理方式和回滚方案。

<a id="evaluation"></a>

## 8. 场景覆盖与持续评测

### 8.1 用真实需求维护能力清单

选取最近三至六个月的工单、临时分析和周期性报告，脱敏后按“业务目标、输入、交付物、验收条件”归类。统计任务量与人工活跃工时，同时保留低频高风险场景。以下是可以直接复制的登记示例，频次和工时需用团队记录填入。

| 场景 | 频次与工时 | 现有输入与可复用能力 | 缺口及风险 | 通过标准 |
| --- | --- | --- | --- | --- |
| 渠道经营日报 | 待统计 | 核准口径、渠道日表、报告模板 | 分区迟到，收件人变化 | 分组和总计可核对，缺数阻断正式发布 |
| 转化异常调查 | 待统计 | 指标分析、历史异常记录 | 缺少变更时间线，贡献不可加 | 贡献可复算，证据与假设分开 |
| 预算复盘 | 待统计 | 已执行方案、实际投放流水 | 执行记录与建议不一致 | 按真实执行对账，写明效果判断条件 |

优先实现高频、耗时、跨场景复用且有客观验收标准的步骤。高风险操作先做建议与人工复核。新增需求先检查能否通过现有 Skill 组合完成，再判断是否需要补充方法、扩展工具或增加新的领域服务。

### 8.2 评测指标与计算口径

| 指标 | 建议计算方法 | 如何使用 |
| --- | --- | --- |
| 场景覆盖率 | 通过端到端验收的场景数 ÷ 纳入评估的场景总数 | 同时按历史任务量加权，区分全流程与部分支持 |
| 能力复用率 | 被至少两个已上线 Agent 实际调用的 Skill 数 ÷ 有实际调用的 Skill 总数 | 按同样口径单独统计 MCP 工具，排除仅配置未调用的项 |
| 入口误选率 | 首次选错 Skill 或工具且需要切换的任务数 ÷ 已标注任务数 | 区分正常的多步协作与入口描述重叠导致的返工 |
| 重复调用率 | 相同授权、输入和版本下无新增信息的重复调用数 ÷ 总调用数 | 排除必要重试、状态轮询、独立复核与数据刷新，定位重复封装 |
| 任务成功率 | 达到事先约定验收标准的任务数 ÷ 纳入评测的任务数 | 正常交付、预期拦截、非预期失败分别统计，重试按同一任务计 |
| 人工介入率 | 发生非计划人工纠正或接管的任务数 ÷ 运行任务数 | 必要审批单独计时，区分业务控制与能力缺陷 |
| 节省工时 | 同类任务原人工耗时减去使用 Agent 后的操作、复核与返工耗时 | 报告中位数、任务量和计算成本 |
| 新专家构建成本 | 从确定验收样例到首次通过验收的人时、新增工具与 Skill 数 | 观察已有能力是否降低新增场景的开发成本 |
| 证据可追溯率 | 能定位到有效数据或出处的关键结论数 ÷ 抽检关键结论数 | 同时复核结论正确率与不当因果陈述 |
| 监控有效性 | 精确率为真实异常告警数 ÷ 已核实告警数，召回率为检出异常数 ÷ 已标注异常数 | 按事件去重，独立跟踪漏报、误报和发现耗时 |
| 运行与安全 | 每任务费用、端到端耗时 P95、越权次数、重复外部动作数 | 按场景、宿主和版本分组，安全问题单独处理 |

分母为零时标记为暂无样本。报告同时给出统计周期、样本量、排除项和版本。未执行的用例不能计为通过。

**如何决定是否再次拆分**　固定宿主、模型、数据快照、权限与验收口径，用同一组脱敏任务对比两版目录。若还没有可执行的旧版，就用人工标注的期望路径作基准，分别记录设计评审和实测结果。当一个 Skill 的不同分支长期需要独立维护、权限或验收集时，考虑拆分。若入口减少后误选和重复调用上升、关键质量检查遗漏或任务成功率下降，回查具体分支，恢复必要边界。

### 8.3 一次变更如何验证

1. **契约测试**　校验工具名唯一、Schema 合法、Skill 依赖可解析、模板权限最小化、旧客户端仍可使用受支持版本。
2. **计算与边界测试**　对固定样本校验数值、时区、单位、缺失、零分母、重复用户、跨期口径与关联基数。
3. **端到端回放**　使用脱敏快照和隔离的交付目标，比较任务结果、证据、成本及应停止的位置。包含不允许执行的反例。
4. **人工抽检**　分析师复核方法适用性、结论强度和业务表达，业务负责人确认行动建议与风险。留出一组未用于调优的历史任务评估泛化能力。
5. **发布与回滚**　先对小范围用户开放。若出现越权、错误外发或关键数值回归，停用受影响版本并核对已执行动作。修复后将失败案例纳入长期回归。

首轮评审优先确认试点指标、权威数据源、数据访问范围、三类样例任务与负责人。其余能力以真实任务覆盖情况和失败记录决定后续投入。
