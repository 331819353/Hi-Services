# 数据加工服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/processing.yaml) · [本服务逐项评审](../../architecture/capability-review.md#processing)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 数据加工服务](../../architecture/README.md#processing)。面向分析师、数仓工程师、财务与实验负责人、RDE 和 Agent 接入方。数据、编号和契约均为示例。本目录已按 [v0.4 修订决议](../../architecture/revision-v0.4.md#owners) 修订，契约为目录 v0.2。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

加工服务把已获授权的数据集组织成回答问题所需的样本。它需要解释**每行代表谁、哪些记录进出样本、关联前后金额和人数为什么变化**。交付物包括派生数据集 `dataset_ref`、变换记录 `transform_ref` 和可独立核对的过程控制量。

**主责分界。** 加工服务拥有变换计划、运行记录和控制量。派生数据集的版本由[数据服务 DATA-05](../data/capabilities/dataset.md#registration) 唯一登记，`dataset_ref` 由它分配，加工服务提交输出清单后才进入 `READY`。跨域血缘由加工服务在提交后登记到 CP06。质量门的强制不在这里，由下游消费入口经 `CheckUse` 完成。

先声明**必须保留的主集合、每行代表什么、允许多少匹配、金额或人数应如何守恒**，再选择变换。每个独立交付的加工结果有 `dataset_ref` 与 `transform_ref`。受信执行器复用[统一数据运行时](../data/README.md#modules)，来源凭据、SQL 方言与快照保留由数据服务管理。

**业务专题**　[七日净额](architecture.md#case) · [职责判断](#boundaries) · [变换记录](data-model.md#contract) · [算子约束](capabilities/transform.md#operators) · [渠道转化](architecture.md#conversion) · [实验样本](architecture.md#experiment) · [执行与隔离](architecture.md#runtime) · [保存与回收](capabilities/result-registration.md#lifecycle) · [Skills](contracts/README.md#skills) · [复算](architecture.md#fixture)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [PROCESSING-01 样本契约与计划校验](capabilities/plan-validation.md) | 计划里哪些变化必须由业务方确认？ | 内部协作 |
| [PROCESSING-02 单表转换与去重](capabilities/transform.md) | 怎么区别业务重复和两笔同额支付？ | [`processing.transform`](contracts/README.md#transform) |
| [PROCESSING-03 关系匹配](capabilities/join.md) | 如何在关联前识别金额放大？ | [`processing.join`](contracts/README.md#join) |
| [PROCESSING-04 聚合与透视](capabilities/aggregate.md) | 如何把没有观测和值为零分开？ | [`processing.aggregate`](contracts/README.md#aggregate) · [`processing.pivot`](contracts/README.md#pivot) |
| [PROCESSING-05 控制量、提交与保存](capabilities/result-registration.md) | 如何在登记请求超时后安全恢复？ | [`processing.create_dataset`](contracts/README.md#create_dataset) |
| [PROCESSING-06 受控代码转换](capabilities/sandbox.md) | 怎样放行特殊转换的产物？ | [`processing.run_python`](contracts/README.md#run_python) |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#processing) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundaries"></a>

## 哪些请求需要加工

| 请求的验收依据 | 主责方 | 加工服务的动作 |
| --- | --- | --- |
| 用正式指标查看既有日表，或已登记查询能够直接得到目标粒度 | 语义限定定义和可用映射，数据负责计划执行与登记 | 跳过。查询内部可以包含多表关联和预聚合 |
| 把两个已有数据集重新匹配，交付从未登记过的财务样本 | 加工 | 固定输入、目标键与守恒条件，生成变换和派生版本 |
| 什么是有效订单、首付月、首次有效渠道或退款观察窗 | 语义 | 引用已批准口径。一次任务的临时条件单独标识，不自动纳入企业标准 |
| 退款超额是否要人工审批，哪一档触发预警 | 规则 | 只提供获准事实。需要复用判定结果时读取有版本的判定记录 |
| 因何下降、留存差异是否可信、模型训练如何评估 | 分析 | 准备符合抽样设计的行、分子分母和证据。分析维护假设、方法版本与推断 |
| 是否有重复订单，能否据此正式出报表 | 质量 | 记录自身约束和异常。独立核验通过并重新授权后才可交付 |
| 只把行列互换便于阅读，或金额分换算成元显示 | 展示 | 跳过。若下游需要新的有键宽表，再由加工交付 |

**分析或决策表的归属。** [数据集管理器](../data/capabilities/dataset.md#dataset)可登记分析服务生成的预测明细和决策服务生成的候选清单。方法和结果仍由对应服务负责。仅当另一项业务任务要重新关联、筛选或重组这些表，才交给加工服务形成新的 `transform_ref`。方法结果的登记、独立样本加工和持久化保存分别授权。

**两次任务的分界。** 第一次把渠道实验名册与回访日志联接，是样本构造。团队将其固化为共有口径时，业务负责人先确认定义与适用场景，数仓或数据负责人验证来源和刷新，语义登记映射并通过等价回放。之后可走认证查询。保存派生 Dataset 只增加获准的复用路径，不会自动将其变成正式指标或数仓资产。

## 共用处理形态与不可复用的业务假设

| 模块 | 七日退款或支付转化 | 门店日末缺货 |
| --- | --- | --- |
| [PROCESSING-01](capabilities/plan-validation.md) | 保留全部成熟支付，或者已去重的访客日 | 保留闭合时点全部营业且在售的门店商品对 |
| [PROCESSING-02](capabilities/transform.md) | 已证明重投的支付按来源事件版本折叠，退款按原支付窗口归属 | 统一库存单位与日历，依据权威快照版本识别日末状态。冲突状态不得取任意一行 |
| [PROCESSING-03](capabilities/join.md) | 一笔支付最多匹配一条按支付汇总的退款，允许确实无退款 | 每个应有门店商品对必须匹配恰好一条同日库存，缺行阻断 |
| [PROCESSING-04](capabilities/aggregate.md) | 支付标记求和，访客日计数。仅当输入互斥才可汇总人数 | 零可用量标记求和，在售对计数。期末库存不可跨日累加 |
| [PROCESSING-05](capabilities/result-registration.md) | 检查支付键集、分值、退款与净额，需跨任务财务复查时单独保存 | 核验每个组的应有键集、缺货对数和分母，后续只需汇总时不交付门店明细 |
| [PROCESSING-06](capabilities/sandbox.md) | 既有受审的收单渠道特殊格式转换 | 既有受审的仓储设备计量编码转换。不能把门店缺行当作可由脚本推测的库存 |

同形态的两个任务可以共享校验器、逻辑算子与控制量记录。某次任务的 `no_match`、去重键和窗口由对应定义批准。跨场景复制“无匹配就填零”会把数据缺失伪装成业务状态。
