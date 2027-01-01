# 数据服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/data.yaml) · [本服务逐项评审](../../architecture/capability-review.md#data)

> **版本**　v0.2 设计提案，配套 [Hi-Services 架构设计 v0.3 · 数据服务](../../architecture/README.md#data) 和 [语义服务详细设计](../semantic/README.md)。面向分析师、RDE、数仓工程师、数据治理人员和 Agent 接入方。企业、数据、批次、配置和接口报文均为示例。附录可在 SQLite 独立复算，生产接入和权限策略需另行验证。本目录已按 [v0.4 修订决议](../../architecture/revision-v0.4.md#owners) 修订，契约为目录 v0.2。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

数据服务负责让获准的使用者**找到合适的数据，按指定版本取到正确范围的记录，并把结果交给下一步使用**。它管理数据源、资产目录、查询执行和数据集版本，保存每次读取的依据。语义服务明确统计口径，加工服务设计新变换，质量服务独立检查结果。

本文沿用澄川零售的华东新客复盘，跟踪一条从用户提问到客户级对账表的完整路径。只想了解业务结果，可先读[业务场景](architecture.md#case)和[对账复盘](architecture.md#walkthrough)。设计接口和编排流程，可从[取数路径](capabilities/query-planner.md#planning)和[工具契约](contracts/README.md#mcp)开始。

每次正式读取应能说明读的是哪一版、为什么允许读取、发生故障时是否已经产生结果，以及什么条件下可以再次使用。**查询计划、执行尝试、源快照和结果版本各有独立身份。** 只有同一请求的重试才能找回原执行，跨任务复用另做匹配。

四个对象的主人在这里。**`query_ref` 由 DATA-02 签发并保存**，到期和吊销只在数据侧。**取数模板由 DATA-02 登记**为 `query_template_ref`。**数据集版本由 DATA-05 唯一登记**，加工等生产方提交清单后才进入 `READY`。**跨域血缘以 CP06 为唯一索引**，DATA-06 只维护数据域内的依赖并提供给 CP06。

**业务专题**　[业务场景](architecture.md#case) · [职责边界](#boundaries) · [资产与元数据](data-model.md#catalog) · [取数路径](capabilities/query-planner.md#planning) · [统一计算框架](capabilities/query-planner.md#compute) · [Dataset 契约](capabilities/dataset.md#dataset) · [复用与回收](capabilities/dataset.md#lifecycle) · [安全与质量](architecture.md#governance) · [Skills 与 Agent](contracts/README.md#skills) · [对账复盘](architecture.md#walkthrough) · [可复算 SQL](architecture.md#fixture)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [DATA-01 来源与资产目录](capabilities/catalog.md) | 登记后，哪些人能发现这张表？ | [`data.list_sources`](contracts/README.md#list_sources) · [`data.search_tables`](contracts/README.md#search_tables) · [`data.get_schema`](contracts/README.md#get_schema) |
| [DATA-02 物理规划与编译](capabilities/query-planner.md) | 怎样验证下推保持业务含义？ | 内部协作 |
| [DATA-03 读取执行与快照](capabilities/query-executor.md) | 源端已接收但本地没有任务号怎么办？ | [`data.query`](contracts/README.md#query) |
| [DATA-04 文件读取与受限探查](capabilities/file-reader.md) | 同一文件怎样兼顾解析和预览？ | [`data.read_file`](contracts/README.md#read_file) |
| [DATA-05 数据集登记与生命周期](capabilities/dataset.md) | 什么情况下返回已有的结果版本？ | [`data.get_dataset`](contracts/README.md#get_dataset) |
| [DATA-06 血缘与影响查找](capabilities/lineage.md) | 一笔退款更正会影响哪些报告？ | [`data.get_lineage`](contracts/README.md#get_lineage) |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#data) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundaries"></a>

## 服务边界和内部模块

### 一条请求由谁负责

| 参与方 | 负责的判断或动作 | 交付物 |
| --- | --- | --- |
| Agent、Skill 与可信宿主 | 明确交付对象和时间边界，澄清歧义，决定是否复用，按权限组织调用，需要时请求质量检查。不承担质量门的强制责任 | 结构化意图、任务步骤。托管任务另有 `run_id`，直调没有 |
| 语义服务 | 解释首付月、收货大区和退款归属，确定合法粒度、指标定义与候选映射 | 口径引用、语义逻辑计划 `logical_plan_ref`。[`semantic.generate_query`](../semantic/contracts/README.md#generate_query) 转交数据服务签发的 `query_ref` |
| 数据服务 | 发现获准资产，在合格候选中选择可执行来源，签发和保存查询计划，控制读取，登记快照和全部数据集版本。在读取与预览入口调用 CP02 `CheckUse` 强制使用许可 | `query_ref`、`snapshot_ref`、`dataset_ref`、执行记录 |
| 数据加工服务 | 为新样本设计去重、预聚合、关联和空值处理，记录粒度变化及核对量。派生版本交 DATA-05 登记 | 变换计划、`transform_ref` 和运行记录。派生 `dataset_ref` 由数据服务分配 |
| 统一计算框架 | 验证逻辑算子、绑定物理字段、规划执行位置、生成参数化 SQL 或其他执行表达式 | 受控执行计划。初期由数据服务承载运行时 |
| 数据库或计算引擎 | 根据统计信息与资源生成实际执行计划，调度扫描、关联、聚合并返回结果 | 结果流、执行状态、实际用量 |
| 质量服务 | 独立检查时效、分区覆盖、键、金额和证据，签发结论。不负责强制 | `quality_ref` 与 `PASS`、`WARN` 或 `BLOCK` |
| 分析与展示服务 | 选择基准和分析方法，形成有依据的解释及报告 | `analysis_ref`、`artifact_ref` 和证据引用 |

**同一个 Join 可以出现在不同任务中。** 查询已经登记的支付净额口径时，数据服务直接执行完整计划。分析师第一次提出将多次退款合成一笔、再关联会员等级生成复用样本时，由加工服务维护变换。两个任务都能编译为一条 SQL。是否需要加工记录取决于谁定义了新变换、交付什么结果，详见[总架构的职责判断](../../architecture/README.md#data-boundaries)和[加工服务的案例](../processing/architecture.md#case)。

### 一次对账的分工和贯穿全程的控制

| 对账环节 | 内部职责 | 本次对账的例子 |
| --- | --- | --- |
| 数据源与连接器 | 接入已有数仓、数据库、文件库、业务 API，发现读取能力和限制 | 找到能提供同批次支付、退款和首付标签的只读连接 |
| 数据资产目录 | 对接元数据平台，登记物理对象、键、负责人和更新规则。不保存语义映射或语义对象的引用，反查经 CP06 | 找到保留原支付 ID 的明细资产 |
| 数据探查 | 提供受限预览、字段分布、空值及唯一值等基础统计，标明采样范围 | 发现一个支付 ID 对应多条退款，提示关联风险 |
| 查询规划与执行 | 选择来源、估算成本、绑定参数、执行、取消、追踪查询 | 把已确认的预聚合和左关联下推数仓 |
| 数据集管理 | 登记数据集版本、存储方式、访问范围、复用条件及保留期 | 交付每位付款人一行的净额表 |
| 数据域血缘 | 维护数据域内的来源、字段和快照依赖并提供给 CP06。跨域查询读取 CP06 索引 | 从 C5 的净额追到 P07、P08 和两笔退款 |

**权限与安全**覆盖发现、规划、执行、预览、复用和交付。**资源与成本**覆盖扫描量、并发、时长、输出量、物化存储和重试。所有入口执行同一组服务端约束，质量使用许可也在其中，由消费入口调用 `CheckUse` 一处完成。数据探查报告“客户键缺失率为 3%”，是否合格由质量服务判定，变化原因交给分析服务调查。
