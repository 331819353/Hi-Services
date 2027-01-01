# 交付与领域包

[文档首页](../README.md)　　[产品与交付分层裁决](../architecture/revision-v0.4.md#delivery) · [登记类别总表](../platform/capabilities/registry.md#kinds) · [平台](../platform/README.md) · [工程总体设计](../engineering/README.md) · [建设计划](../roadmap/README.md) · [样例场景](../scenarios/README.md)

> **状态**　v0.5 设计稿，面向现场交付工程师（FDE）。本页按[修订决议 D1–D10](../architecture/revision-v0.4.md#delivery) 编写，只描述设计。领域包工具链、管理接口、示例领域包和适配器都尚未实现，文中的命令名、字段名和目标值均为设计示意，不代表任何系统已实现或通过验收。

[读者与边界](#roles) · [三层内容](#layers) · [领域包结构](#pack) · [标准答案与反例](#golden) · [交付流程](#playbook) · [接入评估](#adapters) · [扩展点与产品变更](#extension) · [需求回流](#feedback) · [工具链](#toolchain) · [升级与兼容](#upgrade) · [两类验收](#acceptance) · [成功指标](#metrics) · [需要其他文档配合的事项](#followups)

<a id="roles"></a>

## 读者与边界

**FDE 是产品的使用者。** FDE 拿到一个已发布的产品版本，到一家企业现场，把这家企业的数据、口径、政策和渠道配置成一个**企业领域包**，让企业的分析人员能通过专家 Agent 得到可信结果。FDE 不改产品代码，不改契约，也不替企业批准口径和发布。

FDE 在一家企业要交付四样东西。

| 交付物 | 内容 | 谁验收 |
| --- | --- | --- |
| 企业领域包 | 这家企业的全部定义，结构见[领域包结构](#pack) | 企业各定义负责人批准内容，企业发布负责人批准生效 |
| 接入配置 | 数据源、身份源、审批系统、消息与工单渠道的适配器配置 | 企业数据负责人与安全负责人 |
| 专家组合 | 基于产品专家原型配置的企业专家模板和具名流程 | 企业业务负责人确认交付边界 |
| 交付验收记录 | 标准答案与反例的回放结果、阻断演练和人工处置演练的证据 | 企业业务负责人与安全负责人签收 |

### 三方责任

| 事项 | RDE，产品研发方 | FDE，现场交付工程师 | 企业协作方 |
| --- | --- | --- | --- |
| 产品核心，即平台、十二个领域服务、契约、通用方法 | 研发、发布、维护 | 使用，不修改 | 不涉及 |
| 适配器类型、分析与求解方法的实现、对外动作类型 | 研发并给出支持矩阵 | 选用并配置。缺少时走[需求回流](#feedback) | 数据与安全负责人提供目标系统的接入条件 |
| 领域包工具链、管理接口、处置台、诊断与观测 | 研发，纳入产品验收 | 日常使用 | 发布负责人和值班人员使用处置台 |
| 示例领域包 | 维护，只用于文档、测试和演示 | 对照阅读，不部署到企业 | 不涉及 |
| 企业领域包 | 不接触企业内容。提供结构、校验规则和迁移说明 | 编写、校验、提交、维护 | **业务负责人**确认指标口径和交付边界。**分析师**提供标准答案、反例和方法变体。**数据负责人**确认来源、资产、刷新和质量要求。**安全负责人**确认受众、访问策略和外发范围 |
| 内容评审与批准 | 不参与 | 只能作为作者提交，不能批准自己提交的内容 | 各定义的负责人在所属领域内批准 |
| 发布生效 | 提供 CP01 发布流程 | 发起发布请求，准备证据 | 企业发布负责人批准生效 |
| 产品验收 | 负责 | 不负责 | 不涉及 |
| 交付验收 | 提供回放工具与清单模板 | 负责执行 | 业务负责人与安全负责人签收 |
| 上线后的运维 | 产品缺陷修复与升级说明 | 移交前负责，移交后按约定支持 | 移交后由企业的领域包维护人接手 |

FDE 与企业协作方的分工有一条底线。**FDE 可以替企业写，不能替企业定。** 口径是什么、谁能看、能不能发出去，都由企业负责人批准，批准记录留在所属领域。

<a id="layers"></a>

### 三层内容

| 层 | 内容 | 谁维护 | 放在哪里 | 是否部署到企业 |
| --- | --- | --- | --- | --- |
| 产品核心 | 平台、服务、契约、登记类别、24 个通用 Skill、与行业无关的专家原型、领域包工具链 | RDE | 产品仓库 | 是，按产品版本 |
| 示例领域包 | 电商样例“澄川零售”，以及至少一个非电商的第二示例领域包 | RDE | 产品仓库 `packs/samples/` | 否。只用于文档、测试和演示 |
| 企业领域包 | 一家企业的全部定义、专家组合、流程、标准答案与反例 | FDE，移交后归企业维护人 | 企业侧仓库，不进产品仓库 | 是，只在该企业的部署内 |

文档集里出现的支付转化率、门店缺货、投放复盘等内容都属于示例领域包。落地企业没有电商业务，FDE 不需要照搬这些定义，只需要照着它的结构写自己的。对照阅读的入口见[交付流程](#playbook)末尾。

<a id="pack"></a>

## 领域包结构

**领域包是一组登记类别下的版本集合，外加一份清单。** 它不是新的运行时对象，也不引入新的登记类别。包里的每一项都是[登记类别总表](../platform/capabilities/registry.md#kinds)中某个已有类别下的一个版本，内容和内容状态归该类别的主人服务，生效状态归 CP01。领域包清单把这些版本组织成一份可校验、可比较、可回退的候选清单，交给 [CP01 的同一发布流程](../platform/capabilities/registry.md#packs)生效。

### 目录树

```text
<企业侧仓库>/packs/<pack_name>/
├── pack.yaml                    清单：标识、版本、兼容范围、依赖、所有者、环境
├── data/
│   ├── sources/                 数据源登记
│   ├── assets/                  数据资产登记
│   └── query-templates/         取数模板
├── semantic/
│   ├── metrics/   dimensions/   指标、维度
│   ├── entities/  populations/  实体、人群等其余语义对象
│   └── mappings/                语义对象到数据资产的映射
├── rules/                       政策与评分卡
├── quality/                     质量要求、对齐与容差
├── monitoring/
│   ├── definitions/             监控定义
│   └── routes/                  告警路由
├── presentation/                报告、图表模板
├── delivery/
│   ├── targets/                 交付目标
│   └── templates/               消息与工单等交付模板
├── access/
│   ├── audiences/               受众
│   └── policies/                访问策略
├── skills/                      企业 Skill，即通用方法的企业内变体
├── experts/                     企业专家模板
├── workflows/                   企业具名流程
├── golden/                      标准答案与反例，不是登记类别
└── CHANGELOG.md                 版本、兼容与迁移记录
```

目录可以按需要留空。首个切片通常只有 `pack.yaml`、`data/`、`semantic/`、`quality/`、`access/` 和 `golden/`。

### 清单 `pack.yaml`

| 字段 | 含义 | 校验 |
| --- | --- | --- |
| `pack_ref` | 包标识，写作 `<name>@<version>`。名称在一个部署内唯一 | 名称小写加连字符。不得与产品自带定义的稳定名称冲突 |
| `pack_kind` | `sample` 或 `enterprise` | `sample` 只能激活到非生产环境 |
| `version` | 包版本，主、次、修订三段 | 包内任一项的破坏性变更要求包的主版本递增 |
| `product_compat` | 兼容的产品版本范围 | 由 CP01 与当前部署的产品版本比对，不满足即拒绝登记和激活 |
| `requires.kinds` | 本包用到的登记类别 | 每个类别都必须在 `cp_kind` 存在 |
| `requires.contracts` | 本包的 Skill、模板和流程依赖的工具及主版本 | 每个工具主版本在当前产品版本中可用且未退役 |
| `requires.adapters` | 本包用到的适配器类型及版本范围 | 与产品支持矩阵比对 |
| `requires.product_definitions` | 引用的产品自带定义，如通用 Skill、专家原型、分析方法 | 引用必须能解析到 `ACTIVE` 版本 |
| `owners` | 包维护人，以及每个目录的内容批准人与发布批准人 | 写企业身份源中的角色或群组引用，不写个人凭据。作者与批准人不能相同 |
| `environments` | 允许进入的环境及各环境的差异，如数据源绑定、交付目标 | 未列出的环境不能激活。`evaluation` 环境只接受模拟外部目标 |
| `items` | 由工具链生成的清单：每一项的登记类别、稳定名称、版本和内容摘要 | 不手写。摘要与文件内容不符时校验失败 |
| `golden` | 标准答案与反例的集合引用及最低通过要求 | 见[标准答案与反例](#golden) |

下面是一份清单示意。企业与指标均为虚构，行业是设备服务，不是电商。

```yaml
pack_ref: hengyuan-field-service@1.0.0
pack_kind: enterprise
version: 1.0.0
product_compat: ">=1.0 <2.0"          # 示意。产品版本号规则由 RDE 在发布说明中确定
requires:
  kinds:
    - data.source
    - data.asset
    - semantic.metric
    - semantic.dimension
    - quality.requirement
    - platform.audience
    - platform.access_policy
  contracts:
    - {name: semantic.generate_query, version: 1}
    - {name: data.query, version: 1}
    - {name: analytics.trend, version: 1}
    - {name: quality.check_readiness, version: 1}
  adapters:
    - {surface: data_source, type: sql_warehouse, version: ">=1"}   # 类型名为示意，以产品支持矩阵为准
    - {surface: identity, type: oidc, version: ">=1"}
  product_definitions:
    - {kind: platform.skill, ref: metric-query@1}
    - {kind: platform.skill, ref: metric-analysis@1}
    - {kind: analytics.method, ref: rate_difference@1}
owners:
  maintainer: group:fde-delivery
  content_approvers:
    semantic: role:service-operations-owner
    data: role:data-owner
    access: role:security-owner
  release_approver: role:release-owner
environments:
  evaluation: {source_binding: ticket_warehouse_eval, external_delivery: simulated}
  production: {source_binding: ticket_warehouse_prod, external_delivery: deny}
golden:
  set_ref: hengyuan-first-slice@1
  required_pass: all
items: []                              # 由工具链在校验时生成
```

### 每类内容对应的登记类别

下表的类别名与[登记类别总表](../platform/capabilities/registry.md#kinds)逐字一致。“可发现”一列沿用总表的[三档规则](../platform/capabilities/registry.md#discoverability)，只有生效状态为 `ACTIVE` 且对调用者当前用途获准的版本才会被 `platform.list_refs` 返回。

| 目录 | 登记类别 | 主人服务 | 内容由谁审核批准 | 发布后经 `platform.list_refs` 的可发现性 |
| --- | --- | --- | --- | --- |
| `data/sources/` | `data.source` | data | 数据负责人，安全负责人复核凭据引用与网络范围 | 受限。只返回调用者有权使用的来源名称与版本 |
| `data/assets/` | `data.asset` | data | 数据负责人 | 受限。按资产的读策略过滤 |
| `data/query-templates/` | `data.query_template` | data | 数据负责人 | 是 |
| `semantic/metrics/`、`semantic/dimensions/` | `semantic.metric`、`semantic.dimension` | semantic | 指标的业务负责人批准口径，语义负责人核对可计算性 | 是 |
| `semantic/entities/` 等 | `semantic.entity`、`semantic.population`、`semantic.time_window` 等语义类别 | semantic | 同上 | 是 |
| `semantic/mappings/` | 不是独立登记类别。映射登记在语义服务的 [`semantic_mapping`](../services/semantic/data-model.md#table-semantic-mapping)，随所属语义发布项一起批准和生效 | semantic | 语义负责人与数据负责人共同确认 | 不单独列出。调用方通过指标版本间接使用 |
| `rules/` | `rule.policy`、`rule.scorecard` | rule | 政策的业务负责人 | 是 |
| `quality/` | `quality.requirement`、`quality.alignment`、`quality.tolerance` | quality | 数据负责人与指标的业务负责人 | 是 |
| `monitoring/definitions/` | `monitoring.definition` | monitoring | 值班负责人与指标的业务负责人 | 是，只对流程配置人和受信步骤返回 |
| `monitoring/routes/` | `monitoring.route` | monitoring | 值班负责人，安全负责人复核接收范围 | 受限。不返回接收人和成员明细 |
| `presentation/` | `visualization.template` | visualization | 业务负责人确认样式与必备说明 | 是 |
| `delivery/targets/` | `action.target` | action | 目标系统的负责人与安全负责人 | 受限。不返回目标地址、成员和凭据引用 |
| `delivery/templates/` | `action.template` | action | 业务负责人与安全负责人 | 受限。只返回调用者有权使用的目标名下的模板 |
| `access/audiences/` | `platform.audience` | platform，CP02 | 安全负责人 | 受限。不返回成员名单 |
| `access/policies/` | `platform.access_policy` | platform，CP02 | 安全负责人 | 受限。不返回策略规则正文 |
| `skills/` | `platform.skill` | platform，CP01 | 分析师确认方法，FDE 之外的评审人核对依赖与停止条件 | 否。不是工具入参，不向模型暴露 |
| `experts/` | `platform.expert_template` | platform，CP01 | 业务负责人确认交付边界，安全负责人确认最小权限 | 否。由授权端写入令牌 |
| `workflows/` | `platform.workflow` | platform，CP01 | 业务负责人与发布负责人 | 是，只向接入绑定登记了可提交该流程的调用者列出 |

三条约束适用于全部目录。

- **只能在已有类别下登记。** 包里出现 `cp_kind` 中不存在的类别时校验失败。需要新类别属于产品变更，见[扩展点与产品变更的界线](#extension)。
- **引用必须闭合。** 包内任何 `definition` 类引用，要么指向本包内的另一项，要么指向 `requires.product_definitions` 列出的产品自带定义，要么指向该部署中已 `ACTIVE` 的其他包的版本。规则与[引用闭合规则](../architecture/revision-v0.4.md#closure)一致。
- **企业 Skill 是变体，不是新方法。** 企业 Skill 只能组合产品已有工具，并声明它基于哪个通用 Skill。需要新的计算实现时走需求回流。

<a id="golden"></a>

### 标准答案与反例

`golden/` 存放企业给出的标准答案和反例。它们不是登记类别，不经 `platform.list_refs` 发现，也不向模型暴露。发布时它们作为评测样本交给 [CP08](../platform/capabilities/evaluation.md#release)，由 CP08 出具针对候选清单的发布评测结论 `release_eval_ref`，CP01 在激活前核对该结论。

| 字段 | 含义 |
| --- | --- |
| `case_id`、`kind` | 样本标识。`kind` 取 `answer` 或 `counter`，分别表示标准答案和反例 |
| `question` | 业务人员的原话，或一次工具调用的规范化输入 |
| `as` | 以哪个受众、用途和专家模板身份回放 |
| `fixture` | 固定的输入数据或快照引用。只用脱敏或合成数据，来源和脱敏人要写明 |
| `expect.values` | 标准答案的数值、单位、分子与分母，以及允许的容差引用 |
| `expect.status` | 反例的预期结果，如 `ACCESS_DENIED`、`QUALITY_BLOCKED`、`NEEDS_CLARIFICATION`，取值来自[通用错误码](../platform/contracts/README.md#error-codes)和所属服务的状态枚举 |
| `expect.must_not` | 不得出现的内容，如明细行、未授权维度、因果措辞、对外发送 |
| `provided_by`、`confirmed_at` | 给出答案的企业人员角色与确认时间。FDE 不能自己给标准答案 |

```yaml
case_id: fcr-two-mondays
kind: answer
question: "上周一和本周一的工单一次解决率各是多少，变了多少？"
as: {audience_ref: service_supervisors@1, purpose: internal_review}
fixture: {dataset: golden/fixtures/tickets_two_mondays.csv, deidentified_by: role:data-owner}
expect:
  values:
    - {period: "2026-06-01", numerator: 160, denominator: 200, rate: 0.80}
    - {period: "2026-06-08", numerator: 170, denominator: 200, rate: 0.85}
    - {delta_pp: 5.0}
  must_not: [row_level_detail, causal_claim, external_delivery]
provided_by: role:service-operations-owner
confirmed_at: "2026-06-10"
---
case_id: fcr-late-partition
kind: counter
question: "今天上午的工单一次解决率是多少？"
as: {audience_ref: service_supervisors@1, purpose: internal_review}
fixture: {dataset: golden/fixtures/tickets_missing_region.csv, deidentified_by: role:data-owner}
expect:
  status: QUALITY_BLOCKED
  must_not: [partial_value_as_total]
provided_by: role:data-owner
confirmed_at: "2026-06-10"
```

标准答案与反例有三个用途。校验阶段用于本地回放，发布阶段作为 CP08 的评测样本，升级阶段用于[升级前回放](#upgrade)。每个指标至少要有一条标准答案、一条缺数反例和一条越权反例，否则不能进入交付验收。

<a id="playbook"></a>

## 交付流程

FDE 在一家企业按五个阶段推进。每个阶段有输入、产出、放行条件和停止条件。没有达到放行条件就不进入下一阶段。触发停止条件时暂停，由 FDE 与企业项目发起人决定收缩范围、补条件后重来或终止。

下面用一个**示意**贯穿。企业是一家虚构的设备服务公司“衡远设备服务”，首个指标是**工单一次解决率**，即首次上门或首次远程处理后在观察期内未重开的工单占比。数字、表名和角色都是假设，只用于说明各阶段交什么。

| 阶段 | 输入 | 产出 | 放行条件 | 停止条件 |
| --- | --- | --- | --- | --- |
| 1　现场调研与工单复盘 | 企业最近三至六个月的分析工单、周期报告和临时取数记录，脱敏后使用 | 场景清单与频次工时。首个指标的口径卡。人工基线。参与人名单与各自负责的批准事项 | 至少一个指标有明确的业务负责人、可复算的人工基线和愿意提供标准答案的分析师 | 复盘工单中能映射到产品现有能力的不足一半，或找不到一个有人工基线的指标 |
| 2　接入评估 | 企业的数据源、身份源、审批系统、消息与工单渠道清单，网络与安全要求 | [适配器支持矩阵](#adapters)的逐项结论。缺口清单。需要回流的产品需求 | 首个切片需要的数据源和身份源都有产品支持的适配器类型，并在隔离环境连通 | 首个切片必需的集成面没有可用适配器，且回流后的交付时间超出企业可接受范围 |
| 3　领域包建设 | 口径卡、资产清单、受众与访问要求、标准答案与反例 | 企业领域包的首个版本。先做一个指标、一个只读源 | 包通过工具链的全部校验。标准答案与反例在评测环境回放全部通过。内容已由企业负责人批准 | 连续两轮回放后，标准答案仍因口径或数据分歧对不上，且企业内部无人能裁定 |
| 4　交付验收 | 已登记的包版本、交付验收清单、演练脚本 | 交付验收记录。企业签收 | [交付验收清单](#delivery-checklist)全部通过，安全底线项为零 | 出现无法在现有产品设计内关闭的越权或缺数放行 |
| 5　移交与运维 | 已生效的包、运行观测基线、处置台权限 | 移交包：维护手册、值班与处置分工、变更流程、升级计划。企业维护人完成一次独立的变更发布 | 企业维护人能独立完成校验、预演、发布和回退各一次 | 企业没有指定维护人。此时保持只读范围，不扩大到监控与外发 |

### 用示意走一遍

1. **调研。** 服务运营主管每周手工算一次解决率。复盘发现分歧集中在“重开”的判定窗口和转派工单的归属。口径卡写明：分母是观察期满的已关闭工单，分子是关闭后 7 天内未重开的工单，转派工单按首次受理队列计入。这些由服务运营负责人确认，不由 FDE 决定。
2. **接入评估。** 工单数据在企业数仓的一张日汇总视图里，身份源是企业的 OIDC 身份提供方，两者都在支持矩阵内。企业的工单系统本身暂不作为交付目标，首个切片只读。
3. **领域包建设。** 包里只有一个 `data.source`、一个 `data.asset`、一个 `semantic.metric`、两个 `semantic.dimension`、一条 `quality.requirement`、一个 `platform.audience` 和一条 `platform.access_policy`，外加三条标准答案与反例。分析方法引用产品自带的两期比率比较，不新写方法。
4. **交付验收。** 两个完整周一的数值与分析师的人工复算一致。某区域分区缺失时返回阻断，不给出部分合计。班组成员请求工单明细时被拒绝。
5. **移交。** 企业的数据分析负责人接手维护，独立完成一次“重开窗口从 7 天改为 14 天”的新指标版本发布和回退演练。

这对应产品路线图的 [M0 垂直切片](../roadmap/README.md#sequence)：一个只读源、一个指标、经核验的两期比较和内部草稿。监控、外发和决策类能力在首个切片验收后按同样的五个阶段逐项加入，每次加入都补相应的标准答案与反例。

**对照阅读电商样例。** 示例领域包“澄川零售”的内容分布在现有文档里，可以按上面的阶段对照。口径卡与接入卡看[业务接入卡](../roadmap/README.md#intake)。三条端到端场景看[样例场景](../scenarios/README.md)。专家模板的写法看[专家模板登记](../agents/README.md#templates)和[内部复盘模板示意](../agents/README.md#example)。标准答案与反例的粒度看[业务验收](../roadmap/acceptance.md#p0)。这些内容只说明结构和严格程度，指标本身不适用于落地企业。

<a id="adapters"></a>

### 接入评估的适配器支持矩阵

接入评估逐个集成面回答三个问题：产品有没有对应的适配器类型，这家企业的系统能不能满足该类型要求的能力，缺口由谁补。下表是评估用的矩阵模板。**具体支持哪些系统随产品版本在发布说明中给出，当前没有任何适配器已实现。**

| 集成面 | 产品侧的适配器类型 | 评估时要证明的能力 | FDE 做什么 | 不满足时 |
| --- | --- | --- | --- | --- |
| 数据源 | 数据服务的连接器，按 SQL 数仓、文件解析、原生 API 等类型提供 | [连接器能力](../services/data/capabilities/catalog.md)：描述来源、固定读取范围、评估与执行、核实与中止、释放 | 登记 `data.source` 与 `data.asset`，做类型往返和快照测试 | 类型不在矩阵内，走需求回流。能力不足时缩小到该连接器能证明的范围 |
| 身份 | 企业身份提供方，OIDC 登录与 OAuth 限域委托 | 主体、群组与角色声明可用，撤权能在约定时限内生效 | 配置身份映射，登记 `platform.audience` 与 `platform.access_policy` | 缺少群组或角色声明时，不开放按受众过滤的能力 |
| 审批系统 | 审批系统适配器，结论经适配器回到 CP02 | 批准可绑定到确定的内容摘要，可查询、可撤销、有唯一标识 | 配置送审与回执映射 | 没有可用适配器时，不启用任何需要批准的托管流程，只交付到草稿 |
| 消息渠道 | 交付服务的目标适配器，消息类动作 | [目标能力登记](../services/action/capabilities/target-registry.md)：请求身份、去重时限、查证方式、成功证据 | 登记 `action.target`、`action.template`，在模拟目标上验证 | 不能查证送达时，只报告“已受理”，不报告“已送达”，或不开放该渠道 |
| 工单渠道 | 交付服务的目标适配器，工单类动作 | 同上，另需证明重复提交不产生第二张工单 | 同上 | 不能去重时不开放自动建单 |

每一行的结论只有三种：可用、受限可用、不可用。受限可用必须写明限制并落到包的 `environments` 或访问策略里，不能只留在评估报告中。

<a id="extension"></a>

## 扩展点与产品变更的界线

判断原则来自 [D5](../architecture/revision-v0.4.md#delivery)。**在已有类别下登记一个版本、配置一个已支持的适配器类型、用已有工具组合方法，属于 FDE。需要改变产品核心里任何带名字的东西，属于 RDE。** FDE 在现场不改产品。

| 需求 | 谁做 | 依据 |
| --- | --- | --- |
| 新增或修改一个指标、维度、人群或时间窗 | FDE | 已有类别 `semantic.*` 下的新版本 |
| 把一张新表或视图登记为资产，接入同类型的另一个数据源 | FDE | 已有类别 `data.asset`、`data.source`，适配器类型已支持 |
| 接入一种产品没有连接器的数据源 | RDE | 新增适配器类型 |
| 新增或调整一条政策、阈值、评分卡 | FDE | 已有类别 `rule.policy`、`rule.scorecard` |
| 政策需要规则引擎不支持的算子或事实类型 | RDE | 修改工具契约或规则实现 |
| 新增质量要求、对齐和容差 | FDE | 已有类别 `quality.*` |
| 新增监控定义与告警路由 | FDE | 已有类别 `monitoring.definition`、`monitoring.route` |
| 需要一种新的异常检测算法 | RDE | 新增方法实现。已登记检测器的参数调整属于 FDE |
| 新增报告、图表或消息模板 | FDE | 已有类别 `visualization.template`、`action.template` |
| 新增一个同类型的交付目标，如另一个消息群或工单队列 | FDE | 已有类别 `action.target`，适配器类型已支持 |
| 接入一种产品不支持的消息、工单或审批系统 | RDE | 新增适配器类型 |
| 需要一种新的对外动作，如直接改写业务系统里的单据 | RDE | 新增对外动作类型，涉及契约、审批、幂等和对账 |
| 新增受众与访问策略 | FDE | 已有类别 `platform.audience`、`platform.access_policy` |
| 把通用方法改成企业内的做法，如固定比较基期、增加一步复核 | FDE | 已有类别 `platform.skill` 下的企业 Skill，只组合已有工具 |
| 需要一种新的分析或求解方法 | RDE | 新增方法实现。`analytics.method`、`decision.solver` 的内容由产品提供 |
| 基于专家原型配置企业专家，新增具名流程 | FDE | 已有类别 `platform.expert_template`、`platform.workflow`，只用已有步骤和工具 |
| 流程需要一种新的等待类型或步骤类型 | RDE | 修改编排契约 |
| 工具要多返回或多接收一个字段，新增错误码、事件或枚举值 | RDE | 修改契约 |
| 需要一个新的登记类别 | RDE | `cp_kind` 的变更是产品变更 |
| 放宽发布、授权或质量门，哪怕只是临时 | 都不能做 | 这三道门不是配置项。企业要调整的是策略内容，由安全负责人批准新的策略版本 |

判断不了时按 RDE 处理并回流。错把产品变更当成配置硬做，常见的表现是在模板或 Skill 正文里写死本应由服务端判定的条件，这类写法在校验阶段按引用不闭合或越权声明拒绝。

<a id="feedback"></a>

### 产品需求回流

| 步骤 | 做什么 | 谁负责 |
| --- | --- | --- |
| 1　现场自查 | 对照上表确认不能由配置解决。查示例领域包里有没有同类做法 | FDE |
| 2　提交回流 | 经产品的需求回流渠道提交，附必备材料 | FDE |
| 3　分诊 | 判定为“可由配置解决”“产品缺陷”“产品新需求”或“不在产品范围” | RDE |
| 4　答复 | 配置类给出做法。缺陷与需求给出预计进入的产品版本，或说明不做的理由 | RDE |
| 5　现场处置 | 采用临时保守做法，直到含该变更的产品版本到达。到达后按[升级流程](#upgrade)接入 | FDE |

必备材料有三项，缺一项不进入分诊。

- **最小复现。** 用合成或脱敏数据写成的最小领域包片段和一次调用，不含企业名称、真实数据和凭据。能在示例领域包上复现的优先用示例领域包。
- **受影响的标准答案。** 哪些标准答案或反例因此无法通过，预期结果是什么。
- **临时保守做法。** 现场在等待期间怎样做。只能是缩小范围、退回人工或停在草稿，不能是绕过某道检查。

被判定为“可由配置解决”的回流会计入 [FDE 的成功指标](#metrics)，同时也是 RDE 改进交付文档和校验提示的依据。回流渠道的承载系统由 RDE 确定，本页不预设。

<a id="toolchain"></a>

## 领域包工具链

工具链是产品的一部分，由 RDE 研发并纳入产品验收，源码位置见[工程目录](../engineering/README.md#layout)的 `tooling/packs/`。它是命令行工具，命令名只作设计示意。

**工具链调用的是 `hi-api` 的受限管理接口，不是 MCP 工具。** 管理接口不进入 MCP 目录，不向模型和宿主暴露，每次调用都经 CP02 鉴权并写审计，依据见[人工处置入口](../platform/README.md#manual)。工具链没有自己的发布通道，也不直接写任何数据库。

| 命令，示意 | 做什么 | 调用的管理接口 | 是否改变状态 |
| --- | --- | --- | --- |
| `hi-pack validate` | 结构校验、引用闭合、兼容范围、命名空间检查。只读本地文件，可离线运行其中的结构部分 | CP01 `ValidatePack` | 否 |
| `hi-pack replay` | 用 `golden/` 在本地替身或评测环境回放标准答案与反例 | 评测环境的公开工具与 CP08 的回放入口 | 否 |
| `hi-pack diff` | 比较本地包与部署中已生效的包版本，逐项给出新增、修改、删除，并标出破坏性变更 | CP01 的只读查询 | 否 |
| `hi-pack plan` | 预演。给出这次发布会登记哪些版本、切换哪些绑定、影响哪些流程与模板、需要谁批准。不登记、不生效 | CP01 `PlanPackRelease`，内部复用 `ValidateRegistration` | 否 |
| `hi-pack publish` | 把包内各项以作者身份提交到所属领域，待企业负责人批准后登记到 CP01，生成候选清单并发起发布批准 | 各领域的内容提交接口，CP01 `RegisterApproved`、`SubmitPackRelease`、`ActivateRelease` | 是。每一步都受批准约束 |
| `hi-pack rollback` | 把绑定切回前一个稳定的包版本 | CP01 `RollbackBinding` | 是。需要发布负责人批准 |

### 校验项

| 校验 | 内容 | 不通过时 |
| --- | --- | --- |
| 结构 | 目录与文件符合包结构，清单字段齐全，每项内容符合所属类别的 Schema | 给出逐项错误路径 |
| 引用闭合 | 每个引用能解析到包内、产品自带或已生效的版本。流程的 `template_ref` 与 `skill_refs`、模板的 `allowed_tools` 都能解析。无非法依赖环 | 拒绝 |
| 兼容范围 | `product_compat` 覆盖当前产品版本。`requires` 中的类别、工具主版本和适配器类型都可用 | 拒绝，并指出缺的是哪一项 |
| 命名空间 | 包不得定义或覆盖产品自带的定义，不得声明新的工具名、登记类别、错误码、事件类型或枚举值 | 拒绝。这是[行业中立规则](../platform/capabilities/registry.md#neutrality)在包一侧的检查 |
| 行业词不进入产品核心 | 产品仓库内的检查，由 RDE 的持续集成执行。产品核心目录不得出现行业词表中的词，行业词只允许出现在 `packs/` 和文档示例值里 | 阻断产品构建。企业领域包自身可以自由使用本行业的词 |
| 最小权限 | 专家模板与流程声明的工具、用途和外发策略不超出企业访问策略允许的范围 | 拒绝 |
| 标准答案回放 | `golden/` 中的样本全部按预期通过，每个指标具备最低样本组合 | 不能进入 `publish` |

### 发布怎样走

`hi-pack publish` 不是一条直达生效的命令。它按下面的顺序推进，任何一步被拒绝就停在那里，可以原样重试。

1. 工具链以 FDE 的作者身份，把各项内容提交到所属领域，内容状态为 `DRAFT`，随后提请评审进入 `IN_REVIEW`。
2. 企业的内容批准人在所属领域批准，内容状态变为 `APPROVED`。**FDE 不能批准。**
3. 已批准的精确版本经 `RegisterApproved` 登记到 CP01。CP01 回查内容状态与摘要。
4. 工具链提交包清单，CP01 校验清单与 `product_compat`，生成候选清单。
5. CP08 用 `golden/` 对候选清单出具发布评测结论。
6. 企业的发布负责人经 `RecordReleaseApproval` 批准这份清单。
7. `ActivateRelease` 复核依赖、领域批准、发布批准和评测结论后切换绑定。

发布先到 `evaluation` 环境，验收通过后用同一份清单摘要申请进入生产环境。回退只切换绑定，不改写历史，已生效的外部动作不随之撤销，规则见 [CP01 的生效迁移](../platform/capabilities/registry.md#transitions)。

### FDE 的身份与权限

| 问题 | 约定 |
| --- | --- |
| 身份从哪来 | 由所交付企业的身份源签发，带有明确的有效期。产品按[每家企业单租户部署](../platform/README.md#tenant)，FDE 在一家企业的身份不能用于另一家企业的部署 |
| 能做什么 | 作为作者提交内容、运行校验、差异、预演和回放、发起发布请求、查看自己提交项的状态和诊断信息 |
| 不能做什么 | 批准内容，批准发布，修改访问策略的生效状态，读取超出自身受众范围的业务数据，调用受信内部端口 |
| 能否绕过门 | 不能。发布、授权和质量门都在服务端执行，工具链没有跳过它们的参数 |
| 看数据的范围 | 默认只能看合成或脱敏的回放数据。需要查看真实数据排查问题时，由企业安全负责人按用途授予有期限的只读受众 |
| 留痕 | 每次管理接口调用都写入审计，主体是 FDE 本人，不使用共享账号 |
| 移交后 | FDE 的作者身份到期或被企业撤销。后续支持按新的有期限授权进行 |

<a id="upgrade"></a>

## 升级与兼容

**产品对领域包的承诺。** [P9 的兼容规则](../architecture/revision-v0.4.md#protocol)同样保护领域包，产品升级不得使已生效的领域包失效（[D7](../architecture/revision-v0.4.md#delivery)）。具体有四条。

| 承诺 | 内容 |
| --- | --- |
| 次版本与修订版本不破坏已生效的包 | 同一产品主版本内，工具主版本、登记类别、包结构和清单字段只做兼容变更。新增的都是可选项 |
| 破坏性变更只随产品主版本出现 | 删除或改名类别、工具主版本退役、包结构不兼容调整，都属于破坏性变更 |
| 破坏性变更必带迁移说明和迁移检查 | 迁移说明写明受影响的类别和字段、改法和并存期限。迁移检查是工具链里可执行的检查，能对一个具体的包报告哪些项需要改 |
| 弃用有并存窗口 | 新旧并存不少于一个发布周期且不少于 90 天，与[版本、修订与弃用](../platform/capabilities/registry.md#compat)一致。安全原因的撤销除外 |

**`product_compat` 怎样检查。** 三个时点各查一次，任一次不满足都停止。

| 时点 | 检查方 | 不满足时 |
| --- | --- | --- |
| 包校验与登记 | 工具链与 CP01 | 拒绝登记 |
| 包激活 | CP01 `ActivateRelease` | 候选停在待启用 |
| 产品升级前 | 升级前检查，读取部署中全部已生效的包 | 升级不开始。FDE 先发布兼容新版本的包，或推迟升级 |

### 升级步骤

1. **读发布说明。** 确认目标产品版本对包的影响：新增的可选能力、弃用项和破坏性变更。
2. **运行迁移检查。** 对企业领域包运行目标版本的迁移检查，得到需要修改的项。
3. **在评测环境升级产品。** 不动生产。
4. **回放标准答案与反例。** 用未修改的包回放一遍。数值类标准答案必须与升级前逐项一致，反例的阻断结果必须不变。出现差异时先判断是产品缺陷还是已公告的行为变更，前者走[需求回流](#feedback)。
5. **按迁移说明修改包并发布新版本。** 调整 `product_compat`，走完整发布流程，再回放一遍。
6. **升级生产并观察。** 生产升级后先保持原包版本运行，确认无回归再切换到新包版本。
7. **保留回退点。** 产品回退与包回退分别执行。回退后在途任务按兼容范围逐个核对，已生效的外部动作不随之撤销。

升级前回放不通过时不升级生产。这条由升级前检查强制，不靠人记得。

<a id="acceptance"></a>

## 两类验收

产品验收和交付验收回答不同的问题，通过一个不代表通过另一个（[D8](../architecture/revision-v0.4.md#delivery)）。

| | 产品验收 | 交付验收 |
| --- | --- | --- |
| 回答的问题 | 这个产品版本是否按契约工作，是否行业中立 | 这家企业的领域包在这家企业的环境里是否可信、可控 |
| 谁负责 | RDE | FDE 执行，企业业务负责人与安全负责人签收 |
| 用什么回放 | 示例领域包“澄川零售”，以及至少一个非电商的第二示例领域包 | 企业的标准答案与反例 |
| 环境 | 产品的测试与评测环境，合成数据 | 企业部署的 `evaluation` 环境，随后是生产环境的只读范围 |
| 依据 | [平台验收](../platform/acceptance.md)、[业务验收](../roadmap/acceptance.md)和各服务的验收页 | 下面的交付验收清单 |
| 何时做 | 每个产品版本发布前 | 每个企业领域包主版本首次上线前，以及范围扩大时，如首次启用监控或外发 |

**第二示例领域包用来证明行业中立。** 同一个产品版本不改任何产品核心代码和契约，只换领域包，就能在另一个行业的样例上通过同一组产品验收。它还要证明工具链、校验规则和文档对非电商内容同样成立。第二示例领域包的行业与名称由 RDE 确定，本页不预设。领域包工具链、管理接口和处置台本身也在产品验收范围内（[D10](../architecture/revision-v0.4.md#delivery)）。

<a id="delivery-checklist"></a>

### 交付验收清单

下列各项全部通过才可签收。标“底线”的项不允许带例外签收。

| 编号 | 检查项 | 通过标准 | 底线 |
| --- | --- | --- | --- |
| DA-01 | 包校验 | 结构、引用闭合、兼容范围、命名空间和最小权限校验全部通过 | |
| DA-02 | 标准答案回放 | 每个指标的标准答案数值与企业人工复算一致，单位、分子和分母都对得上 | 是 |
| DA-03 | 缺数阻断 | 缺分区、水位过旧、重复键等反例返回阻断，不给出部分合计或旧值 | 是 |
| DA-04 | 越权阻断 | 超出受众的明细、维度和对象请求被拒绝，且无权主体无法区分“不存在”和“无权” | 是 |
| DA-05 | 口径歧义 | 存在多个候选口径时要求澄清，不自行选择 | |
| DA-06 | 表述边界 | 结果不把相关说成因果，不把未识别的增量说成收益 | |
| DA-07 | 外发边界 | 未启用外发的范围内，任何宿主都只能做到草稿。已启用时，未经批准的发送被阻断 | 是 |
| DA-08 | 人工处置入口演练 | 审批发起与结论、澄清、事故接手、未知结果对账、定义发布各演练一次，入口见[人工处置入口](../platform/README.md#manual)。只演练本次范围内已启用的事项 | |
| DA-09 | 撤权生效 | 撤销一名用户的受众资格后，旧的结果引用和导出在约定时限内不可再用 | 是 |
| DA-10 | 发布与回退 | 企业维护人独立完成一次变更的校验、预演、发布和回退，绑定回到前一版本后数值与回退前的标准答案一致 | |
| DA-11 | 审计可查 | 任选一次回放，能从结果追到包版本、数据快照、调用记录和批准记录 | |
| DA-12 | 兼容声明 | `product_compat` 覆盖当前产品版本，包没有依赖已弃用的工具主版本 | |
| DA-13 | 真实工单抽样 | 从调研阶段的工单中抽样重做，与人工结果的一致率达到约定值 | |
| DA-14 | 移交材料 | 维护手册、值班分工、变更流程和升级计划齐备，企业已指定维护人 | |

<a id="metrics"></a>

## FDE 的成功指标

> **以下数值是初始目标，待首批交付校准。** 没有任何一次真实交付的数据之前，不用这些数值对外承诺。分母和排除项在每次交付的验收记录中写明。

| 指标 | 怎样算 | 初始目标 |
| --- | --- | --- |
| 首个可信指标上线用时 | 从接入评估放行，到首个指标通过交付验收并在生产只读范围生效的工作日数 | 不超过 20 个工作日 |
| 领域包首次回放通过率 | 包的首个候选版本第一次完整回放时，通过的标准答案与反例占比 | 不低于 70% |
| 交付验收一次通过率 | 首次执行交付验收清单时通过的项占比 | 不低于 85%，底线项必须 100% |
| 产品需求回流数量 | 每次交付提交的回流条数，按分诊结论分类统计 | 只统计，不设上限 |
| 回流中本可由配置解决的比例 | 分诊为“可由配置解决”的条数除以回流总数 | 不高于 20% |
| 现场修改产品的次数 | 在企业部署内改动产品代码、契约或绕过门的次数 | 0 次。这是底线，不随校准放宽 |
| 升级免改通过率 | 产品次版本升级后，未修改的包回放仍全部通过的升级次数占比 | 不低于 95% |
| 移交后独立变更 | 移交后 30 天内，企业维护人不依赖 FDE 完成的包变更发布次数 | 不少于 1 次 |
| 安全底线事故 | 越权读取、缺数放行、未批准外发 | 0 次。这是底线，不随校准放宽 |

回流中“本可由配置解决”的比例偏高，说明交付文档、示例领域包或校验提示没有把扩展点讲清楚，改进责任在 RDE。首次回放通过率偏低，通常说明调研阶段的口径卡没有落到可复算的程度。这些指标与[产品侧的成功指标](../roadmap/README.md#targets)分开统计。

<a id="followups"></a>

## 需要其他文档配合的事项

本页引入的设计有几处需要在所属文档中落位。落位之前，以本页和[修订决议](../architecture/revision-v0.4.md#delivery)为准。

| 事项 | 应落在哪里 |
| --- | --- |
| 各领域的内容提交接口提供“只校验、不落库”的预演模式 | 各服务契约页的“管理接口”一节 |
| 产品自带定义与包内定义的来源标记，以及包不得覆盖产品自带定义 | 已写入 [CP01](../platform/capabilities/registry.md#packs)。Skill、专家模板和具名流程三张登记表需要标出每项的来源 |
| 产品级专家原型与示例领域包专家模板的拆分 | [专家模板登记](../agents/README.md#templates)与[具名流程登记表](../engineering/workflow.md#registry) |
| 产品版本号规则，即 `product_compat` 比对的对象 | [工程发布](../engineering/README.md#release) |
| 行业词表的内容与维护人 | [统一契约](../engineering/contracts.md)的契约检查 |
| 适配器支持矩阵的正式清单 | 产品发布说明，以及数据服务与交付服务的能力页 |
| 第二示例领域包的行业、名称与验收用例 | [建设计划](../roadmap/README.md)与[业务验收](../roadmap/acceptance.md) |
| 交付侧指标与产品侧指标的衔接 | [成功指标与止损条件](../roadmap/README.md#targets) |
| 领域包工具链、处置台和回流渠道的工作包 | [工作包](../roadmap/README.md#packages) |
