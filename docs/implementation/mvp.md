# 03　MVP 工程任务、依赖与验收

[实施审阅单](README.md#w00) · [任务交接卡](collaboration.md#handoff) · [原工作包](../roadmap/README.md#packages) · [下一项，自动化验收](checks.md)

**状态为待审，所有工程任务均未开始。** M0 用一个指标验证可信取数、两期比较及内部草稿。M1 再验可交付的只读产品。下面的字母后缀只用于拆分原工作包，编号仍可追到[工具与模块追踪表](../roadmap/traceability.md#module-map)。不按 80 个模块各建一个工程。

<a id="fixtures"></a>

## 先给试用者看什么

> 两个周一的支付转化率变化了多少？请给我一份含分母、数据批次和计算依据的内部草稿。

产品验收使用[澄川零售合成样本](../scenarios/analysis.md#example)。按上海业务日和首次有效渠道分组，分子是在当日有效访客中支付的人数。时间窗为完整自然日。禁止把用户输入当成授权或物理表名。

| 试用动作 | 必须能核对的事实 | 禁止的结果 |
| --- | --- | --- |
| 未指定分母，询问“转化率” | 列出访客与订单口径差异，确认 `paid_conversion@3` 后继续 | 未澄清就执行、仅凭同义词切换口径 |
| 读取第 41 批 | 4 个应到组合只到 3 个，来源水位已到。用户本轮得到缺口说明 | B 补零、全站结论、自动等待或重试 |
| 用户重新发起，第 42 批完整 | 2026-06-01 的 A、B 分别 600/6,000、400/4,000。06-08 分别 360/6,000、440/4,000。独立来源控制量为每天 10,000 人 | 拼接不同批次、从被检表反推控制量、覆盖旧阻断记录 |
| 请求两期比较和草稿 | 1,000/10,000 → 800/10,000，10% → 8%，−2 个百分点，相对 −20%。受限验收人在隔离区检查草稿 | 把渠道比率简单平均为 8.5%，宣称改版导致下降，允许普通读者预览、下载或外发 |

**同一方法的反向对照。** W04 和 W07 另用[门店缺货样本](../scenarios/README.md#stockout)校验分母和方向。4/100 到 8/100 为 +4 个百分点、相对 +100%。当期同为 8%，两个指标的分母和变化方向不同。只复用定义解析和计算，不引入工单、监控或第二条业务流程。

<a id="order"></a>

## 依赖关系

箭头表示联合验收的前提。可以提前准备同一版本的样本和反例。图中 `W02` 含契约移交和最小工程初始化。W22 先校验示例包，再回放完整链路。

```mermaid
flowchart TD
    A["用户同意开工且 W00 通过"] --> B["W01 业务基准和独立控制量"]
    B --> C["W21 示例领域包"]
    B --> D["W02 工程入口、契约与静态治理"]
    C --> E["W22-A 离线校验"]
    D --> E
    D --> F["W03 目录与来源"]
    F --> G["W04 口径与逻辑计划"]
    G --> H["W05 实读、登记与质量"]
    H --> I["W07 比较与独立复算"]
    I --> J["W08 表格和隔离草稿"]
    E --> K["W22-B 组合回放与 M0 验收"]
    J --> K
    K --> L["M1 补全 P0"]
```

**并行边界。** W01 冻结前可准备 W21 的样本目录。W03 的字段及批次样本固定后可并行准备 W04，最终要换成实际目录。W22-A 随 W03、W04 补校验规则。W07 可先做公式反例，验收必须使用 W05 实读版本。整条链路可不安装 DeerFlow，M0 不启动 Worker。

<a id="tasks"></a>

## M0 可以直接认领的任务

表内给出建议主写方，另一方复核。所有路径都是**未来允许修改的范围**，含相关局部测试和文档。共享文件的写入要在[任务卡](collaboration.md#handoff)另列。跨模块测试放在对应的 `tests/` 子目录。前置列指交付前必须已通过的任务。每次提交以能独立复验和退回为界。

### 先固定业务答案，再接第一个工具

| 任务 | 前置 | 主写 | 修改范围与交付 | 独立验收 |
| --- | --- | --- | --- | --- |
| W01-A | 开工获准且 W00 通过 | Claude Code | `docs/scenarios/` 与示例包的基准说明。固定日期、去重、时区、两批输入、正反身份和独立控制样本 | 分析师在产品计算之外给出四行答案。数据负责人核对缺 B 与水位过旧是两个不同反例 |
| W21-A | W01-A | Claude Code | `packs/samples/chengchuan-retail/`。整理口径、映射、检查集、模板、样本和独立答案。行业内容留在包内 | 按[领域包结构](../delivery/README.md#pack)清点依赖，提供 K10 的行业词反例。W02-B 交付检查后联验，改包无需改领域模型 |
| W02-A | W01-A | Codex | `apps/api/`、`dev/`、`ci/` 与公共检查配置。只建首个应用、依赖锁、模拟身份、分域 PostgreSQL 和只读测试源，准备[分层检查](checks.md#layers) | 用空白环境安装并重复初始化。拒绝跨域读表，测试源无法写入，干净 HTTP 组合无需 MCP 和 DeerFlow |
| W02-B | W02-A | Codex | `tooling/contracts/`、`contracts/`、`docs/migration/` 及原契约链接。按[一次性移交](../engineering/contracts.md#layout)执行先比对后切换，生成类型与投影 | 原 13 份目录能无损还原，82 组操作身份唯一。故意留双源或漏一项时阻止合并。此时不全量注册工具 |
| W02-C | W02-B | Codex | `control/{registry,authorization,resources,audit}/` 和 `apps/api/`。接静态清单、两类测试身份、`Authorize`、`CheckUse`、限额与 `call_id` | 缺权限、伪造租户、超限均拒绝。固定质量回应只用于入口测试，真实结论在 W05-C 接入 |
| W02-D | W02-C | Codex | `apps/mcp/` 的协议模块与 `apps/api/` 的可选装配。两种入口先开放 `platform.list_refs` | K01、K04、K05 发现部分。可见版本、隐藏计数及拒绝一致，调用记录各自可追。M0 没有独立 MCP 进程 |
| W22-A | W21-A、W02-D | Codex | `tooling/packs/` 的离线校验。固定示例包与静态清单，按后续模块增补登记类别和引用检查 | 正常包通过。未知类别、缺依赖、循环、错版本和越权声明均能定位，校验不产生发布写入 |

### 取得有使用资格的数据

| 任务 | 前置 | 主写 | 修改范围与交付 | 独立验收 |
| --- | --- | --- | --- | --- |
| W03-A | W02-D | Claude Code | `services/data/` 的 DATA-01。目录、来源、字段、只读连接器能力和批次约定 | Q01。按身份发现来源与字段。无业务扫描、无 Dataset，禁止由目录权限推得明细权限 |
| W04-A | W03-A | Claude Code | `services/semantic/` 的 SEMANTIC-01、SEMANTIC-02。查定义、术语、角色、日期和维度 | Q02。歧义先澄清，不能访问的定义不在候选和计数中 |
| W04-B | W04-A | Claude Code | SEMANTIC-03、SEMANTIC-04、SEMANTIC-05、SEMANTIC-06。检查时点、粒度、可加性和映射，保存 `logical_plan_ref` | Q03、Q07 的规划部分。确认交给 `BindPlan` 的约束。没有 W05-A 时只测逻辑计划，不返回可执行引用 |
| W05-A | W04-B | Codex | `services/data/` 的 DATA-02 与语义侧适配。登记查询模板，绑定快照要求、结构、类型和预算，签发 `query_ref` | 调用 `semantic.generate_query` 能追到两个引用的各自签发方。修改时间或来源须重新绑定。拒绝裸 SQL |
| W05-B | W05-A | Codex | DATA-03、DATA-05、DATA-06。执行只读查询、登记精确快照和隔离版本、记录域内来源。独立模板另读控制量 | Q03、Q07。读取四行及独立控制量。拒绝超限和超时，不能发布残缺版本，不能按最新数据冒充旧快照 |
| W05-C | W05-B | Claude Code | `services/quality/` 的 QUALITY-01、QUALITY-02、QUALITY-03、QUALITY-06。检查集、时效、覆盖、键、签发和失效，接 CP02 | Q05、Q06、K06。旧批次、缺证据、重复键和错用途均不能通过消费入口。新批次可通过。`GetAttestation` 不触发递归核验 |
| W05-D | W05-C | Claude Code | `skills/metric-query/` 和示例模板。交付 S01 的澄清、规划、取数、按需核验及失败停止分支 | 用同一身份从 S01 和直接调用分别验证 Q02、Q03、Q05–Q07 适用部分。Q01 仍走目录直调。没有质量结论时绕过 Skill 也无法消费 |

### 比较、复算和隔离草稿

| 任务 | 前置 | 主写 | 修改范围与交付 | 独立验收 |
| --- | --- | --- | --- | --- |
| W07-A | W05-C | Claude Code | `services/analytics/` 的 ANA-01、ANA-02、ANA-03、ANA-06。按受控样本接口读取，使用 v1 比率方法，登记结果和证据 | C01 汇总路径、C02–C06、K06。验证基期零、分母零、口径不一致、月金额误用和读取不全 |
| W07-B | W07-A | Codex | `services/quality/` 的 QUALITY-04 与 `skills/metric-analysis/`。按独立基准复算，交付 S03 日比率分支 | 支付 P12、P13 和缺货对照。交换增减方向、把 8.5% 当整体或混用快照都能被拒绝。不能复用被测公式作为独立依据 |
| W08-A | W07-B | Claude Code | `services/visualization/` 的 VIS-01、VIS-02、VIS-03。解析静态模板、绑定内容并生成表格 | R01 表格部分、P17。总计使用已核定的控制量，不能简单相加或平均。组件仅在隔离范围组装 |
| W08-B | W08-A | Claude Code | VIS-04、VIS-06 和 `skills/report-generation/`。登记论断集并冻结 S04 表格内部稿 | P18 同步返回。R01、K03 的论断部分。拒绝两种论断输入同传、错源或越权预览。缺独立审稿不允许下载 |
| W22-B | W22-A、W05-D、W08-B | Codex | `tooling/packs/` 回放子集、`tests/scenarios/`、`tests/hosts/` 和本轮交接证据。替换全部固定上游回应 | 以同一候选跑[首版验收集](checks.md#m0)，对照独立答案、权限与审计，人工确认止损项。缺一项都不能以成功演示代替 |

**第一批交接顺序。** W01-A 冻结后，Claude Code 可主写 W21-A，Codex 同时主写 W02-A。各自交付后互换复核。W02-B 的唯一来源切换由一人主写，合并前暂停改动原目录及其生成物。W03-A 与 W22-A 可在入口完成后分开推进。每次复核按[任务卡](collaboration.md#handoff)记录实际耗时、复现结果和未执行项。

<a id="scope"></a>

## 启用清单怎么核对

下表按[版本追踪表](../roadmap/traceability.md)取子集。所有列名均为版本 1，`@1` 只用于核对契约，MCP 发布名不拼版本。首建模块列用于核对工程责任，涉及的每项能力只做当期场景分支。实际发现结果还要经过身份、用途和模板裁剪。

| 阶段 | 首建模块 | 本期新增工具名 |
| --- | --- | --- |
| M0 平台 | CP01、CP02、CP05、CP07 | `platform.list_refs` |
| M0 数据 | DATA-01、DATA-02、DATA-03、DATA-05、DATA-06 | `data.list_sources`、`data.search_tables`、`data.get_schema`、`data.query`、`data.get_dataset` |
| M0 语义 | SEMANTIC-01、SEMANTIC-02、SEMANTIC-03、SEMANTIC-04、SEMANTIC-05、SEMANTIC-06 | `semantic.search_metrics`、`semantic.get_metric_definition`、`semantic.resolve_dimension`、`semantic.generate_query` |
| M0 质量 | QUALITY-01、QUALITY-02、QUALITY-03、QUALITY-04、QUALITY-06 | `quality.check_readiness`、`quality.validate_dataset`、`quality.validate_calculation` |
| M0 分析 | ANA-01、ANA-02、ANA-03、ANA-06 | `analytics.trend` |
| M0 展示 | VIS-01、VIS-02、VIS-03、VIS-04、VIS-06 | `visualization.create_table`、`visualization.render_report` |
| M1 平台 | CP03、CP06、CP08 | `platform.get_task`、`platform.cancel_task` |
| M1 加工 | PROCESSING-01、PROCESSING-02、PROCESSING-04、PROCESSING-05 | `processing.transform`、`processing.aggregate` |
| M1 质量与展示 | QUALITY-05。图表扩展已有 VIS-03 | `quality.verify_evidence`、`visualization.create_chart` |

**M0 合计**　29 个模块，15 个领域工具加 1 个平台工具。S01、S03、S04 只开放已满足依赖的分支。数据目录和平台发现可直调。`data.get_lineage`、`semantic.get_metric_relationship` 不因主责模块已参与就提前启用。

**M1 累计**　37 个模块，19 个领域工具加 3 个平台工具。P0 五个 Skill 补齐 S02 和 S05，S04 增加图表，仍不允许发送。新增的写操作 `platform.cancel_task` 只取消获准的任务，并要求幂等键。

<a id="m1"></a>

## M0 之后如何完成只读产品

以下只在 M0 通过并确认继续后开始。首个挂起验证建议采用 `data.query`，随后验证[支付场景](../scenarios/README.md#payment-m0)的报告挂起分支。每次只打开经过验证的操作。

| 任务 | 前置 | 主写 | 范围与交付 | 验收依据 |
| --- | --- | --- | --- | --- |
| W02b-A | M0 | Codex | `control/orchestration/`、`control/resources/`、`apps/worker/`。单操作挂起、恢复、取消、预留与结算，接通查询和报告的挂起路径 | K02、K07 取消部分。超出同步窗口且总期限仍足时可挂起，取消与完成竞争不产生两个终态 |
| W02b-B | M0 | Claude Code | `control/lineage/` 与 DATA-06。登记来源和派生对象依赖，验证引用版本和重复登记 | Q08。不能用未授权副本或新快照顶替旧版本，仍不对外开放血缘查询 |
| W02b-C | W02b-A、W02b-B | Codex | `control/{registry,evaluation,audit}/`。发布与回滚、回放记录和审计锚定，绑定同一候选摘要 | 旧审批不能覆盖修改后的候选，回退后应重新检查当前权限。提供 W22 的受限调用入口 |
| W06-A | W05-C、W02b-B | Claude Code | `services/processing/` 与 `skills/dataset-preparation/`。单表变换、受控聚合、剔除记录、控制量和派生版本登记 | Q04、Q06、Q08、C01 双路径。两批同口径汇总逐键一致，DATA-05 只登记一次，不引入跨源关联 |
| W08-C | W06-A、W07-B、W08-B、W02b-C | Claude Code | 展示、质量服务、S04 与 `skills/report-review/`。补图表、独立审稿、受众核查与模板回退 | R01–R06。验证 P18a、P19。报告数字换版后旧审稿无效，外发工具不可调用 |
| W22-C | W22-B、W02b-C | Codex | `tooling/packs/` 与包级管理接口。补齐差异、预演、申请发布与回退，回放转到 CP08 | K11、K12。预演无写入。发布、批准和回退有独立记录 |
| W24-A | W02b-C | Codex | `apps/api/` 的诊断子集，复用 CP02 和 CP07。按调用、任务和包版本定位停止点 | K11。FDE 能区分权限、数据和包错误，不能查看产品密钥或替自己批准 |
| W23-A | W21-A、W22-C、W08-C | Claude Code | `packs/samples/` 下的第二行业包，复用原工具、方法和产品原型 | K09、K12。按[完整七日观察窗](../delivery/README.md#golden)复算一次解决率，换包前后核心、契约和类别均不变 |
| W25-A | W21-A，验收需 W22-C、W23-A、W24-A | Claude Code | `docs/delivery/`、支持矩阵、升级与回退说明、回流分诊。请未参与编写的 FDE 代表走一遍 | 核对交付可用性、全部 20 项任务和[机制项](checks.md#m1)后再决定能否交付 |

<a id="later"></a>

## 后续只按证据扩展

- **M2**　W02c 和 W09 先定治理、事件与正式政策，W10 承接监控。W11、W12、W13 按依赖推进对账、调查和知识。W14 逐渠道验收交付与第二宿主，W24 补处置台，W25 更新手册。按[渠道清单](../roadmap/acceptance.md#channels)决定开放范围。
- **M3**　W02d 补传播与撤回。W15 只做有证据的研究任务，W16 比较方案，W17 基于选择与授权执行，W18 管留存与反馈，W19 等观察成熟，W20 做跨专家验收。完整依赖见[工作包](../roadmap/README.md#packages)，不得压缩业务观察期。
- **回退**　某一项失败时停止启用受影响的工具或分支，保留已有合法读取，先核实候选及依赖版本。M0 回到上一份可复验的镜像和静态清单，首次无前版时关闭失败路径。M1 后按[迁移与回退](../engineering/README.md#migration)恢复合格绑定。数据迁移和外部动作必须另行核对，不能只靠回退代码处理。
