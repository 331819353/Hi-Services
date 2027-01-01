# 语义服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/semantic.yaml) · [本服务逐项评审](../../architecture/capability-review.md#semantic)

> **版本**　v0.2 设计提案，配套 [Hi-Services 架构设计 v0.3 · 语义服务](../../architecture/README.md#semantic)。面向分析师、业务负责人、数仓工程师、RDE 和 Agent 接入方。企业、表名、版本、数据与接口报文均为设计示例，未连接生产系统。本目录已按 [v0.4 修订决议](../../architecture/revision-v0.4.md#owners) 修订，契约为目录 v0.2。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

语义服务让不同 Agent 对同一个业务问题使用相同的对象、口径和取数依据。它交付**可解释的业务定义和受控查询计划引用**。语义服务决定哪些计算与来源在业务上成立，[数据服务中的计算运行时](../data/capabilities/query-planner.md#compute)负责物理绑定、编译和受控执行。质量服务核对结果，分析服务解释变化。

本文用一家多渠道零售企业的月度经营复盘贯穿设计。读完后应能沿一笔支付追踪它为何被计入、在哪张表上能算、谁能查询，以及哪个工具负责回答下一步问题。

输入可以是一个术语、一版指标或一个数据服务登记的取数模板。服务先决定请求能否表达为可核验的计算，再向数据运行时提交逻辑计划和候选映射。**`query_ref` 由数据服务 DATA-02 签发并保存，`semantic.generate_query` 只把它转交给调用方。** 语义服务保存 `logical_plan_ref` 及其与 `query_ref` 的关联，不保存计划的有效状态。物理绑定、编译、执行、到期、吊销和实际快照都在数据侧。用户只想查定义时，无需进入执行链路。

**业务专题**　[业务问题](architecture.md#case) · [四个模型](architecture.md#models) · [本体](capabilities/inference.md#ontology) · [分析](capabilities/measure-planning.md#analytical) · [推理](capabilities/inference.md#inference) · [数据映射](capabilities/mapping.md#mapping) · [模型发布](capabilities/definition-registry.md#release) · [Skills 与 Agent](contracts/README.md#skills) · [业务复盘](architecture.md#walkthrough) · [可复算样例](architecture.md#fixture)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [SEMANTIC-01 定义目录与发布](capabilities/definition-registry.md) | 如何避免发布半套口径？ | [`semantic.get_metric_definition`](contracts/README.md#get_metric_definition) |
| [SEMANTIC-02 术语检索与角色解析](capabilities/term-resolution.md) | “华东新客”应该按什么地区解释？ | [`semantic.search_metrics`](contracts/README.md#search_metrics) · [`semantic.resolve_dimension`](contracts/README.md#resolve_dimension) · [`semantic.resolve_entity`](contracts/README.md#resolve_entity) |
| [SEMANTIC-03 关系与时点推导](capabilities/inference.md) | 如何解释一条业务关系在当时是否成立？ | 内部协作 |
| [SEMANTIC-04 粒度与度量分解](capabilities/measure-planning.md) | 能否从渠道明细直接加出整体？ | [`semantic.get_metric_relationship`](contracts/README.md#get_metric_relationship) |
| [SEMANTIC-05 映射匹配](capabilities/mapping.md) | 哪些预汇总能替代交易明细？ | 内部协作 |
| [SEMANTIC-06 逻辑计划与解释](capabilities/logical-plan.md) | 逻辑计划在什么位置交给数据服务？ | [`semantic.generate_query`](contracts/README.md#generate_query) |

模块接口由语义服务内部或受信的管理流程调用。类型名用于约定输入输出，模块可以独立编写契约测试，无需拆成独立部署单元。

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#semantic) · [故障与边界检查](acceptance.md#acceptance)

## 哪些内容必须分开维护

- 语义目录只存实体**类型**、身份策略、角色与受控映射。解析“付款人”可以得到业务角色，查询“这位客户是谁、支付多少”仍走数据授权。关系可达不表示有权读取。
- 推理使用有前提的定义规则。首付月由全局首付与支付月份推得，是否给新客发券由规则服务判断。指标依赖解释计算式，贡献分解和因果判断由分析服务完成。
- 映射声明来源能保留什么信息。**引用是单向的**，语义映射引用 `asset_ref`，数据资产不保存 `mapping_ref` 或语义对象引用，从资产反查映射经 [CP06 索引](../../platform/capabilities/lineage.md#lineage)。实际可读列、源端限制和最新授权取自数据服务，不能依据过期的语义副本扩大范围。业务表达式只能引用登记字段和有类型的操作。
- 依赖当前策略和授权的发现结果只在同一可见范围内复用。对无权发现的术语和资产，响应、候选总数、纠错建议及分页游标都不能泄露隐藏对象。
- 取数模板归数据服务登记，引用名为 `query_template_ref`。语义服务只校验并绑定模板参数，不保存模板内容。
- 发布包激活、回滚或撤销后发布事件 `semantic.definition.changed`。数据服务据此使引用旧版本的计划失效，语义服务不直接改写数据侧的计划状态。
