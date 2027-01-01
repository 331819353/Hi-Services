# 知识服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/knowledge.yaml) · [本服务逐项评审](../../architecture/capability-review.md#knowledge)

> **状态**　v0.1 设计提案，配套[总架构 v0.3](../../architecture/README.md#knowledge)。面向业务知识负责人、分析师、资料管理员与 RDE。下列发布记录、时间与访问范围均为虚构示例。契约与入口已按 [v0.4 修订决议](../../architecture/revision-v0.4.md)更新。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

运营问“支付页是不是改过，能否解释渠道 A 转化下降”。知识服务负责还原**何事、何时、对谁、根据哪一版材料、当时是否已知**。对事件与转化的关系，仍需分析服务检验暴露、样本与对照。

同事问“昨天支付页是不是全量上线”，需要核对**配置范围、实际生效时刻、台账与简报是否一致**。门店问“缺货是否和锁库有关”，同一条查询路径能找出当天覆盖哪些门店的锁库登记。两次都只交付有出处的线索。实际曝光、可售库存和影响估计分别需要数据与分析证据。

**业务专题**　[支付页变更](architecture.md#case) · [职责边界](#boundary) · [知识对象](data-model.md#models) · [检索与冲突](capabilities/indexing.md#retrieval) · [安全与治理](capabilities/citations.md#governance) · [案例发布](capabilities/publication.md#publish)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [KNOW-01 来源同步](capabilities/source-sync.md) | 同步中断后从哪里继续？ | 内部协作 |
| [KNOW-02 内容解析与索引](capabilities/indexing.md) | 分片怎样保留表格的上下文与权限？ | 内部协作 |
| [KNOW-03 可见候选检索](capabilities/retrieval.md) | 搜索时何时才能合并候选？ | [`knowledge.search`](contracts/README.md#search) |
| [KNOW-04 引用解析](capabilities/citations.md) | 引用能否还原到原版原句？ | [`knowledge.retrieve_document`](contracts/README.md#retrieve_document) |
| [KNOW-05 事实与事件](capabilities/timeline.md) | 两条记录是在讲同一件事吗？ | [`knowledge.get_business_context`](contracts/README.md#get_business_context) · [`knowledge.get_event_history`](contracts/README.md#get_event_history) |
| [KNOW-06 案例发布与撤回](capabilities/publication.md) | 团队案例何时才可被检索？ | [`knowledge.publish_case`](contracts/README.md#publish_case) |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#knowledge) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundary"></a>

## 哪些问题归知识服务

| 问题 | 主责 | 与知识服务的接口 |
| --- | --- | --- |
| 新客和支付转化率按哪版定义 | [语义服务](../semantic/README.md) | 说明文档可帮助定位定义，最终以登记的 `metric_ref`、生效时间和维度约束为准 |
| 降多少需要告警，谁有资格领券 | [规则服务](../rule/README.md) | 查政策原文和修订原因。适用性、优先级与正式判定交给规则服务 |
| 昨天哪个版本对哪些用户生效 | 产品发布系统、数据和知识 | 知识返还登记事件与出处，数据查实际曝光和有效访客，分析验证差异 |
| 如何做实验，是否达到了推广条件 | [分析服务](../analytics/README.md)与业务负责人 | 检索经过审核的方法和局限，统计计算与建议由对应方法完成 |
| 这份材料能否支持报告中的话 | [质量服务](../quality/README.md)与审核人 | 提供精确版本、片段定位、原文、冲突和授权状态 |
| “上次复盘我记得是渠道配置” | [记忆与反馈服务](../memory/README.md) | 个人记忆是排查线索。只有有据可查、经审核和授权的经验才能进入共享案例 |
| 哪个报告已发给经营群 | [交付与执行服务](../action/README.md) | 报告可作为资料入库。交付事实必须来自目标系统回执 |

知识服务也可收录企业已有的培训手册、合同解释、问答、外部公开研究和既有复盘。对访问许可、有效期、地域、适用人群和是否允许再分发分别建模。向企业资料库发布一条获准案例由知识服务负责，向外部渠道传播另走交付服务。

公共的身份、版本、质量凭据与审计接入[平台模块](../../platform/README.md#modules)。[KNOW-01](capabilities/source-sync.md)、02 由受信后台驱动。撤回、冲突裁决和来源接入需管理权限，走[管理接口](contracts/README.md#admin)，不向普通 Agent 开放。四个读工具为 `autonomous`，`knowledge.publish_case` 影响共享对象，为 `managed`。知识服务依赖记忆服务读取案例候选，记忆服务不调用知识服务，案例撤回经事件 `memory.case.withdrawn` 到达。写知识库不触发群消息。
