# 语义服务的架构与业务流程

[文档首页](../../README.md) / [全部服务](../README.md) / [语义服务](README.md)　　[数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/semantic.yaml) · [语义包与计划](../../engineering/service.md#semantic)

<a id="case"></a>

## 从一场经营复盘开始

### 把一句话变成可核对的业务问题

澄川零售通过 App 和小程序销售商品。客户可以跨渠道购买，同一订单可以分次支付，一笔支付也可能分次退款。会员中心负责统一客户身份，订单系统记录下单渠道和收货地址，支付系统记录资金流水，数仓每天更新经营看板。

7 月初，华东负责人看到 6 月看板上的新客支付金额下降，向经营分析 Agent 提问。

> 上个月华东新客支付金额为什么下降了？是新客少了，还是每人买得少了？哪个渠道变化最大？

如果只把“华东、新客、支付金额”替换成列名，三位分析师可能交出三份不同结果。先让业务方确认以下差异。上线时，有明确报表上下文和已发布定义的部分可直接引用并展示。缺少依据且会改变结果的选项由 Skill 发起澄清。

| 需要确认的词 | 可能的理解 | 本次复盘采用的定义 |
| --- | --- | --- |
| 上个月、下降 | 环比、同比、滚动 30 天 | 2026 年 6 月对比 5 月，两个完整自然月，比较月总额，另注明天数差异 |
| 华东 | 注册地、常住地、订单收货地 | 取支付成功时订单收货地快照，按当时生效的大区划分筛选华东 |
| 新客 | 刚注册、首次在华东购买、首次在全企业支付 | 按统一客户 ID，在全企业全部地区和渠道首次有效支付的自然月内为新客 |
| 新客支付金额 | 只计第一笔、首月全部支付、退款后净额 | 计入首月内符合华东条件的**每笔**有效支付，人民币毛额，不扣退款 |
| 每人买多少 | 平均每单、平均每位客户 | 同一范围新客支付金额除以去重的新客支付人数 |
| 渠道 | 广告触点、下单入口、支付方式 | 每笔支付归属于订单创建时唯一的下单入口，未知入口单列 |

下文将“全企业首次有效支付所在的自然月”简称为**首付月**。所有业务时间按 `Asia/Shanghai` 解释。基期为 `[2026-05-01, 2026-06-01)`，本期为 `[2026-06-01, 2026-07-01)`，边界均为当地零点。示例数据截止时刻为 `2026-07-08T00:00:00+08:00`，只采用该时刻前可见的事实和身份版本。日期筛选限制计入金额的流水，计算首次支付需要更早的历史。

**区分三个时点**　交易发生时间决定归属月和关联时的业务角色，`as_of` 限定当时实际可见的事实与身份更正，发布包的生效区间决定采用哪版定义。三者都按左闭右开处理。若 7 月 9 日补入一笔 4 月付款，7 月 8 日的原版复盘仍用原快照，修订版另行回算。只检查 `paid_at` 无法判断一笔迟到流水当时是否可见。

同一企业的[客户净额对账](../data/architecture.md#case)采用 4 月 2 日至 6 月 30 日的支付、7 月 1 日批次和截至 7 月 1 日零时前的成功退款。两个样本的毛额都恰好为 730 元。窗口和批次均不同，对账时需先对齐范围、身份版本和来源快照，不能直接复用结果。

### 先用三位客户检验理解

| 客户 | 可见业务事实 | 6 月华东如何处理 |
| --- | --- | --- |
| C5 | 6 月 1 日在华南首次支付，3 日在华东 App 支付 100 元，8 日在华东小程序支付 80 元 | 首次有效支付月为 6 月。计 180 元，整体 1 人，两个渠道各 1 人。华南那笔只参与首付判定 |
| C8 | 4 月在华南已支付，6 月首次在华东支付 200 元 | 属于老客，计 0 元。先筛华东或只读 5、6 月会误计 200 元 |
| C6 | 5 月有一笔测试支付和一笔失败支付，6 月在华东首次有效支付 50 元 | 前两笔不影响首付月，计 50 元、1 人 |

**最重要的顺序**　先用完整历史确定“这个人在哪个月成为新客”，再看“这个月有哪些支付属于华东”。如果用户只能查询华东汇总，服务可以在授权范围内使用已认证的全局首付月标签。没有这样的标签或合法计算路径时，应说明无法判断，不能把“华东首次可见”当成“全企业首次”。

<a id="models"></a>

## 四个模型如何协作

### 每个模型回答一个问题

| 模型 | 本例要回答的问题 | 维护的资产 | 交给下一环节的内容 |
| --- | --- | --- | --- |
| 本体模型 | 谁付了哪笔钱？支付和订单是什么关系？ | 业务域、对象、实体、属性、事件、关系、定义性规则 | 稳定的标识、事实含义、关系基数、时间与约束 |
| 分析模型 | 按谁去重？如何分月、分渠道并汇总？ | 分析过程、事实粒度、度量、维度、指标、依赖、适用范围 | 与表名无关的指标定义、合法切分和重算规则 |
| 推理模型 | 给定这些事实能推出什么？哪些结论证据不足？ | 可执行的推导规则、成立条件、优先顺序、解释与冲突处理 | 派生条件、可走的关系路径、允许的计算及拒绝理由 |
| 数据映射模型 | 哪个物理来源能无损地回答问题？ | 实体和字段绑定、取值转换、关联、粒度、版本、覆盖范围、预聚合能力 | 有条件可用的物理实现、来源限制和血缘 |

本体与分析描述业务含义。映射把含义落实到数据。推理横跨三者，检查条件并给出推导依据。**四个模型可以共用一套目录和一个发布流程**，初期用版本化文件、关系表和确定性校验器就能实现。只有需要复杂关系遍历时才考虑专门的图存储或推理引擎。

```mermaid
flowchart TB
    O["本体模型<br/>实体、事件与业务关系"] --> A["分析模型<br/>指标、维度与粒度"]
    O --> R["推理模型<br/>判断前提与推导约束"]
    O --> M["数据映射模型<br/>绑定字段与候选来源"]
    A --> R
    A --> M
    W["数仓目录与来源契约"] --> M
    M -->|"来源能力"| R
    R -->|"可用路径与依据"| P["语义查询规划器"]
    M -->|"候选实现"| P
    U["已澄清的查询意图"] --> P
    P -->|"逻辑计划与候选映射"| C["数据服务计算运行时<br/>物理规划与编译"]
    C -->|"数据服务签发计划引用<br/>语义工具转交"| D["数据服务鉴权执行"]
    D --> V["质量检查与分析"]
    classDef model fill:#E5F3F3,stroke:#177875,color:#0B3A3D
    class O,A,M,R model
```

图中箭头表示依赖。设计时可以从现有报表反查业务定义，再补本体缺口。运行时规划器只读取已发布的兼容版本，先核对意图、口径与权限，再选择实现。语义服务可以解释“如何判断 C5 是新客”，数据服务在受控数据上执行对应表达式。

### 用同一笔业务串起四个模型

| 业务词 | 本体中定位 | 分析中使用 | 推理时核对 | 映射时绑定 |
| --- | --- | --- | --- | --- |
| 新客 | 客户、有效支付、付款人关系 | `is_new_in_paid_month` 过滤条件 | 同一身份版本，全局首次支付月等于本笔支付月 | 经认证的首付月标签，或在获准的完整支付历史上取最早时间 |
| 华东 | 订单收货地快照、城市属于大区 | `ship_region_at_pay` 角色维度 | 支付时点恰好命中一条城市到大区关系 | 流水快照城市键与历史区划，或同版已固化大区键 |
| 支付金额 | 一笔支付的实收金额 | `paid_amount` 度量汇总，叠加新客条件 | 支付键唯一、单位相同、关联无重复 | 明细金额分值或同口径汇总分值 |
| 渠道 | 支付关联订单，订单有创建入口 | `order_channel` 分组 | 一笔支付归属一个入口，一位客户可跨入口 | 下单入口码对照表或已标准化的渠道列 |

对象、指标和字段均通过稳定 ID 关联。一个对象可以支撑多项指标，一项指标可以引用多个对象，也可以有多份物理实现。增加新的数仓汇总表通常只需补映射和等价性测试，业务定义保持原版本。

### 模型怎样成为可以调用的服务

以“新增一个按首付月统计的新客指标”为例，团队需要完成三类工作。

1. **建立定义**　分析师在术语目录登记别名和反例，选择付款人、成功事件与首付时间。数仓工程师确认可用来源，FDE 把定义写入领域包并用工具链检查公式依赖、推导前提和映射。业务负责人审定口径后发布。
2. **解析和规划**　Agent 把业务问题交给检索与解析工具。语义服务将已确认的词义组合成包含指标、分组、过滤和时间范围的逻辑请求，限定允许的映射、连接顺序约束、聚合规则与目标粒度。数据服务从中选择具体来源与引擎，完成物理规划和编译，签发只读计划引用。语义工具把这份引用转交给调用方。
3. **解释和维护**　规划器说明选表和拒绝下钻的理由。运行记录把口径、计划和快照连起来。身份合并、区划变更或上游补数时，负责人沿依赖关系查找需要重算的报表。

四个模型提供这些步骤共同使用的定义。服务端负责检查和编译，Skill 组织业务任务。模型建设和发布权限与运行时查询权限分开，避免一次自然语言取数请求改动全团队的指标。

<a id="walkthrough"></a>

## 端到端复盘　华东新客支付金额为何下降

### 跟踪一次运行

以下为目标流程的模拟记录。固定 `run_east_07`，本次业务输入采用[复盘场景](#case)已确认的口径。基础数据和计算方法见[附录 A](#fixture)。

| 步骤 | 实际判断和工具 | 交付或停止条件 |
| --- | --- | --- |
| 1. 确认口径 | [`metric-query`](../../skills/README.md#S01) 找到 `new_paid_amount@1` 和 `new_paying_customer_count@1`。读取人均金额公式，明确付款人、首付月、支付时大区和下单入口 | 保留定义与选项。若用户要“第一次在华东购买”，需重新匹配定义 |
| 2. 选择分解 | [`semantic.get_metric_relationship`](contracts/README.md#get_metric_relationship) 给出人数 × 人均金额及按渠道分组两条路径 | 确定需要月整体和月 × 渠道两份结果，渠道人数不能替代整体人数 |
| 3. 生成计划 | [`semantic.generate_query`](contracts/README.md#generate_query) 协同数据运行时选定客户日汇总，分别转交数据服务签发的 `q_east_total` 和 `q_east_channel` | 两份计划共享 `sg_east_07`，绑定相同首付标签、身份版本、区划和批次。本次直接取目标粒度，无需额外加工 |
| 4. 执行与检查 | 两次 [`data.query`](../data/contracts/README.md#query) 注册 `ds_east_total@1`、`ds_east_channel@1`。核对两者实际快照均为 `snap_east_07`，[`quality.check_readiness`](../quality/contracts/README.md#check_readiness) 检查时效和全部分区，[`quality.validate_dataset`](../quality/contracts/README.md#validate_dataset) 分别检查键和单位 | 核对月整体 2 行、月渠道 4 行，并为两个结果绑定有效质量记录。任何必需分区缺失即阻断 |
| 5. 核算变化 | [`metric-analysis`](../../skills/README.md#S03) 按正式定义组织人均值计算，[`analytics.trend`](../analytics/contracts/README.md#trend) 比较月总额，[`quality.validate_calculation`](../quality/contracts/README.md#validate_calculation) 复核金额、分母和单位 | 记录 `analysis_ref`、两期数值、差额和相对变化。契约中的金额为整数分并带 `currency`，展示为元 |
| 6. 验证贡献 | [`attribution-analysis`](../../skills/README.md#S07) 调用 [`analytics.attribution`](../analytics/contracts/README.md#attribution) 做两种独立分解。[`quality.validate_calculation`](../quality/contracts/README.md#validate_calculation) 核对控制总量、分母和残差 | 两种方法各自对齐总差额。若数值不符则先对账 |
| 7. 形成复盘 | 按授权与可用能力查询业务事件，报告草稿绑定 `evidence_refs`，[`quality.verify_evidence`](../quality/contracts/README.md#verify_evidence) 核对数字与出处 | 标注本例没有投放、流量和实验资料。输出贡献与待核实问题，不触发通知 |

[公共协议中的趋势示例](../../platform/contracts/README.md#contracts) 的 [`analytics.trend`](../analytics/contracts/README.md#trend) v1 示例契约限于自然日比率。本例采用[分析服务的 v2 月度金额契约与报文](../analytics/contracts/README.md#mcp)。分析服务基于 `ds_east_total@1` 生成记录 `an_east_month@1`，其中 `delta_minor` 为 −7000，`currency` 为 `CNY`，即减少 70 元，相对变化为 −0.175。[比较方法](../analytics/capabilities/descriptive.md#trend)要求保留 5 月 31 天、6 月 30 天的限制，不能直接解释成日均支付变化。禁止将金额传给百分点字段 `delta_pp`。若宿主只注册了日比率版本，应在启动前识别不兼容，仍可交付已校验的月度取数结果。

### 核对基础数字

| 月份 | 粒度 | 新客支付金额（元） | 新客支付人数 | 人均支付金额（元/人） |
| --- | --- | ---: | ---: | ---: |
| 5 月 | 华东整体 | 400 | 4 | 100 |
| 5 月 | App | 260 | 3 | 86.67 |
| 5 月 | 小程序 | 140 | 2 | 70 |
| 6 月 | 华东整体 | 330 | 3 | 110 |
| 6 月 | App | 150 | 2 | 75 |
| 6 月 | 小程序 | 180 | 2 | 90 |

以上为模拟小样本，用于检查逻辑。表内金额按元展示，契约和数据集里的金额是整数分并带 `currency: CNY`，400 元记为 40000。对外发布还需检查接收人范围和最小分组规则。若某一渠道须隐藏，而从总额减去其他渠道即可推算该值，需要联动隐藏相关合计或合并分组，不能把被抑制值当作零。

5 月 C1、6 月 C5 分别在两个入口支付。因此 5 月人数为 `3 + 2 − 1 = 4`，6 月为 `2 + 2 − 1 = 3`。报表中的人均金额只在展示时舍入。整体人均值用总金额除以整体去重人数，直接平均各渠道均值会改变分母。

### 用两种方法验证同一个差额

**整体变化**　6 月对比 5 月减少 `330 − 400 = −70` 元，相对变化 `−70 / 400 = −17.5%`。人数减少 1 人，人均金额增加 10 元。5 月 31 天、6 月 30 天，这里比较完整月总额，不等同于日均经营表现。

**按人数和人均金额分解**　采用对称分解法，将两因素共同变化的部分平均分摊。记基期为 0，本期为 1，A 为金额，N 为人数，U 为人均金额。两期人数均大于零。

| 分量 | 计算 | 金额贡献 |
| --- | --- | ---: |
| 人数变化 | `(N₁ − N₀) × (U₀ + U₁) / 2 = (3 − 4) × 105` | −105 元 |
| 人均金额变化 | `(U₁ − U₀) × (N₀ + N₁) / 2 = (110 − 100) × 3.5` | +35 元 |
| 核对 | `−105 + 35 = −70` | 残差 0 元 |

**按下单渠道分解**　每笔支付只属于一个入口。App 贡献 `150 − 260 = −110` 元，小程序贡献 `180 − 140 = +40` 元，两项合计 −70 元。两种分解从不同角度解释同一个差额，不能把四项再相加。仅凭这两张汇总表也无法判定减少的客户来自哪个渠道，需另定义互斥获客归属并核对客户迁移。

### 交给业务负责人的示例回答

> 6 月华东新客支付金额为 330 元，较 5 月减少 70 元，下降 17.5%。新客从 4 人降至 3 人，按两期平均人均金额折算，拉低支付额 105 元。人均支付金额从 100 元升至 110 元，抵消了其中 35 元。
>
> 按下单入口看，App 减少 110 元，小程序增加 40 元。建议先核查 App 的获客流量和首付转化，并检查是否有用户转向小程序。现有数据只能定位金额变化，无法确认获客下降或渠道迁移的原因。
>
> 本次按全企业首次有效支付月识别新客，统计其当月在华东收货的全部有效支付，未扣除退款。比较完整自然月总额，数据截至 7 月 8 日零时。

这份答案可以追溯到具体证据。金额与人数关联两份数据集和快照，分解关联分析记录和独立计算复核，口径关联发布包，建议标为待核实。展示层仅向有权受众提供相应引用。

<a id="flow"></a>

## 从定义注册到受控计划

### 第二套口径如何接入相同模块

门店缺货率的业务定义由库存负责人批准。商品主数据提供日末营业与在售范围，库存系统提供可用量，组织目录提供日末有效的门店组归属。下面是一个发布包的配置片段，表达测量所需的范围和前提。物理表和访问凭据归数据服务，质量阈值另行登记。

```yaml
release: inventory@2026.06.1
effective_from: "2026-06-01T00:00:00+08:00"
metric_ref: stockout_rate@1
owner_ref: inventory_operations
scope_ref: pilot_stores@1
time_zone: Asia/Shanghai
time_role: day_close
population:
  definition_ref: open_listed_store_sku@1
  grain: [business_date, store_id, sku_id]
  membership: effective_at_day_close
measure:
  kind: rate
  numerator: {ref: stockout_pairs@1, op: count_if, field: available_qty, comparison: eq, value: 0}
  denominator: {ref: eligible_pairs@1, op: count_population}
  zero_denominator: undefined
  aggregate: ratio_of_components
dimension:
  ref: store_group@1
  role: store_group_at_close
  cardinality: exactly_one
  members: [urban, county]
mapping:
  ref: stock_daily_mapping@1
  asset_ref: asset_stock_group_day@1
  grain: [business_date, store_group]
  required_fields: [stockout_pairs, eligible_pairs]
  prerequisites: [closed_inventory, unique_store_sku, complete_population]
  prohibited_rollups: [sum_daily_stock, average_group_rates]
```

映射通过 `asset_ref` 单向引用数据资产。资产登记里没有指回映射的字段，需要从资产查受影响的映射时读 [CP06 索引](../../platform/capabilities/lineage.md#lineage)。

`inventory@2026.06.1` 是语义发布包。[平台登记的 `release_stock_review@1`](../../platform/capabilities/registry.md#registry) 再将其中的 `stockout_rate@1`、`stock_daily_mapping@1` 与分析方法、检查集和工具版本绑定。平台的评测环境只对模拟外部目标生效。

这里的 `day_close` 取该业务日最后一个获权威确认、覆盖至次日零点前的冻结状态。清单和分组必须与这个时点一致。不能用次日当前值回填，也不能拿日内最后一笔变动替代已确认的闭合状态。缺记录、负量、未闭合或有效版本冲突会影响正式结果，交给[质量服务](../quality/architecture.md#flow)独立检查。

| 共享模块 | 首付月支付或访客转化 | 门店缺货 | 新增适配器的判据 |
| --- | --- | --- | --- |
| [SEMANTIC-01](capabilities/definition-registry.md) | 客户、支付事件、身份策略和首付标签 | 门店、SKU、在售资格和日末状态 | 新对象可直接登记。外部主数据发布格式不能解析时增加导入适配 |
| [SEMANTIC-02](capabilities/term-resolution.md) | “华东”需明确收货地或注册地 | “城市”表示门店组成员 `urban`，也可能指行政区划 | 别名与成员变动走配置。新的受控成员字典协议才需适配 |
| [SEMANTIC-03](capabilities/inference.md) | 支付时收货地映射，首付依赖全企业历史 | 日末有效门店与商品、日末门店组归属 | 角色和时点可配置。跨体系实体匹配没有可信身份映射时，先补充身份来源 |
| [SEMANTIC-04](capabilities/measure-planning.md) | 入口金额可加，新客人数跨入口不可加。访客日转化按分子分母汇总 | 当日组别互斥时可加总对数，不能平均比率或跨日相加库存 | 未支持的估计方法交分析服务。只有确需新度量代数时扩充类型和规划校验 |
| [SEMANTIC-05](capabilities/mapping.md) | 月整体可用认证 ADS，整体与渠道需同一能去重的基础集 | 优先认证组日表，明细回算需完整在售清单和库存键 | 资产、粒度和字段换绑走等价评审。后端缺少时间或精度语义时交数据服务适配 |
| [SEMANTIC-06](capabilities/logical-plan.md) | 按月、按月与渠道两个独立请求共享约束 | 两个不连续完整自然日，共享日末口径，按组返回分子分母 | 参数或过滤变动重新规划。新增 IR 操作或结果类型要评审契约兼容性 |

### 检索、消歧和计划生成的执行顺序

1. **固定范围。** 从可信上下文取得主体、委托、用途、策略版本、时限及预算。先过滤可见目录，再按[可见代次和生效日](capabilities/definition-registry.md#release)锁定发布包。事实的 `as_of` 不授权调用方改写定义的可见历史。若一个日期集合跨越两个不兼容版本，返回 `DEFINITION_VERSION_MISMATCH`。允许分段查询时，结果必须分段标识。
2. **解析术语。** 保留原词，统一空白与已批准的同义词。标准名优先于别名与主题命中，稳定 ID 仅用于稳定分页。多个候选会改变粒度、归属或单位时，指标搜索返回可见列表，由 Skill 澄清。维度或实体解析返回 `NEEDS_CLARIFICATION` 与可披露差异。一个词只对应一个可见对象仍须核对角色是否满足业务问题。
3. **求可行路径。** 从事实粒度沿角色正确、身份和时间兼容的边搜索。记录已访问的“节点版本、时间角色、粒度”以避免在业务关系环中循环。跨一对多边时需有批准的重组或分摊路径。没有分配依据时不能把上层金额直接累加。
4. **推导可加性。** 先展开指标依赖，检查单位、分母、去重键和时间角色，再推导分组合计。在售键组成分母，日末可用量为零的子集组成分子。整日分母为零时比率未定义。授权日历内某组经确认没有营业在售组合时，[保留零计数的控制行](../processing/architecture.md#flow)，该组比率同样未定义。应有组合缺少库存记录属于数据缺失，不能沿用空组处理。保留原始分子分母供分析复算，不把四舍五入后的比率作为源值。
5. **筛选候选。** 核对来源契约的预过滤、保留键、粒度、允许维度、单位与历史证明。只保留可按同一业务定义复现的映射。若认证结果不含底层键，需要同快照的获准控制证据，不能从四个汇总数推断完整性。
6. **提交绑定。** 先登记 `logical_plan_ref`，再向 [DATA-02](../data/README.md#modules) 发送 `LogicalPlan`、`CandidateSet`、实际读取时需满足的检查项和执行边界。DATA-02 签发并保存 `query_ref`，期限、吊销和失效只在数据侧判定。语义服务收到后只记下 `logical_plan_ref` 与 `query_ref` 的关联以及发布版本、映射和输出单位，原样转交 `query_ref`。生成计划不提前签发质量通过记录。
7. **执行前复核。** [`data.query`](../data/contracts/README.md#query) 重新检查当前授权、计划状态与预算。发布包变更后，语义服务发布 `semantic.definition.changed`，数据侧把引用旧版本的计划标为失效。实际读取产生 `snapshot_ref`。同一计划组的两个结果必须核对实际清单，若漂移则停止合并。发布包生效、资产可见或计划存在均不能独立证明已读取完整数据。

**模板分支。** 取数模板由[数据服务 DATA-02 登记](../data/data-model.md#table-data-query-template)，是 `definition` 类引用 `query_template_ref`，调用方用 `platform.list_refs` 发现获准版本。语义服务只按模板登记的参数名、类型、范围和必填项做绑定，拒绝重名参数、未知过滤、额外分组、表达式或任意列名。模板固定资产边界和用途，未认证的原始投影不能作为指标。明细模板不一定对应语义发布包和映射，这条路径的响应不要求 `release` 与 `mapping_ref`。模板与自由组合的指标请求互斥，二者经过同一物理规划与执行授权。

<a id="fixture"></a>

## 附录 A　用 16 条模拟流水复算

以下 SQL 可在 SQLite 中独立执行，无需建表。假设样本包含截至本次截止时刻的完整历史，付款人已统一，支付键、付款人键和金额非空，成功事件已去重，地区和渠道均按正确角色解析。实际计划必须在同一快照上验证这些前提。`event_at` 是上海当地的事件时间，成功行对应支付成功时刻。`EAST`、`SOUTH` 分别表示华东、华南，`APP`、`MINI` 分别表示 App、小程序，`ALL` 是示例专用合计标记。

```sql
WITH ledger(payment_id, payer_id, event_at, region, channel, amount_minor, status, is_test) AS (
  VALUES
    ('P01','C1','2026-05-03 10:00:00','EAST', 'APP', 10000,'SUCCESS',0),
    ('P02','C1','2026-05-04 10:00:00','EAST', 'MINI', 4000,'SUCCESS',0),
    ('P03','C2','2026-05-10 10:00:00','EAST', 'APP', 10000,'SUCCESS',0),
    ('P04','C3','2026-05-15 10:00:00','EAST', 'APP',  6000,'SUCCESS',0),
    ('P05','C4','2026-05-31 23:59:59','EAST', 'MINI',10000,'SUCCESS',0),
    ('P06','C5','2026-06-01 08:00:00','SOUTH','APP',  3000,'SUCCESS',0),
    ('P07','C5','2026-06-03 10:00:00','EAST', 'APP', 10000,'SUCCESS',0),
    ('P08','C5','2026-06-08 10:00:00','EAST', 'MINI', 8000,'SUCCESS',0),
    ('P09','C6','2026-06-10 10:00:00','EAST', 'APP',  5000,'SUCCESS',0),
    ('P10','C7','2026-06-25 10:00:00','EAST', 'MINI',10000,'SUCCESS',0),
    ('P11','C8','2026-04-09 10:00:00','SOUTH','APP',  5000,'SUCCESS',0),
    ('P12','C8','2026-06-12 10:00:00','EAST', 'APP', 20000,'SUCCESS',0),
    ('P13','C6','2026-05-06 10:00:00','EAST', 'APP',  2000,'SUCCESS',1),
    ('P14','C6','2026-05-07 10:00:00','EAST', 'MINI', 3000,'FAILED', 0),
    ('P15','C4','2026-06-01 00:00:00','EAST', 'APP',  7000,'SUCCESS',0),
    ('P16','C9','2026-07-01 00:00:00','EAST', 'APP',  9000,'SUCCESS',0)
),
valid AS (
  SELECT payment_id, payer_id, event_at, region, channel, amount_minor,
         substr(event_at, 1, 7) AS paid_month
  FROM ledger
  WHERE status = 'SUCCESS' AND is_test = 0 AND amount_minor > 0
    AND event_at < '2026-07-08 00:00:00'
),
first_paid AS (
  -- 先在全历史、全地区、全渠道确定每个付款人的首付月
  SELECT payer_id, substr(MIN(event_at), 1, 7) AS first_month
  FROM valid
  GROUP BY payer_id
),
east_new AS (
  SELECT p.*
  FROM valid AS p
  JOIN first_paid AS f ON f.payer_id = p.payer_id
  WHERE p.paid_month = f.first_month
    AND p.event_at >= '2026-05-01 00:00:00'
    AND p.event_at <  '2026-07-01 00:00:00'
    AND p.region = 'EAST'
),
rollups AS (
  -- 在两种目标粒度分别去重
  SELECT paid_month, 'ALL' AS channel, SUM(amount_minor) AS amount_minor,
         COUNT(DISTINCT payer_id) AS customers
  FROM east_new
  GROUP BY paid_month
  UNION ALL
  SELECT paid_month, channel, SUM(amount_minor), COUNT(DISTINCT payer_id)
  FROM east_new
  GROUP BY paid_month, channel
)
SELECT paid_month, channel, amount_minor / 100.0 AS amount_yuan, customers,
       ROUND(amount_minor / 100.0 / NULLIF(customers, 0), 2) AS avg_yuan
FROM rollups
ORDER BY paid_month, channel;
```

预期命中 P01 至 P05、P07 至 P10 共 9 笔，输出[复盘基础数字](#walkthrough)的 6 行。P06 和 P11 只参与首付判断。P12 与 P15 属于老客，P13、P14 非有效支付，P16 在区间右端点。生产环境应绑定参数、使用定点金额，并在允许补零前验证该月数据完整。缺行不自动代表零交易。

**两种故意算错的验证方法**

- 将华东筛选提前到 `first_paid` 内，C8 会被误判为 6 月新客，6 月金额从 330 元变成 530 元。
- 直接将 6 月两个渠道的人数相加会得到 4 人，人均金额变为 82.50 元。正确值是 3 人和 110 元。这个错误甚至会把人均金额的增长解释为下降。
