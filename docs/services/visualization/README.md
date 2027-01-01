# 展示服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/visualization.yaml) · [本服务逐项评审](../../architecture/capability-review.md#visualization)

> **状态**　v0.1 设计提案，配套[总架构 v0.3](../../architecture/README.md#visualization)。面向运营负责人、分析师、报告审核人和 RDE。沿用澄川零售的虚构数据，所有版本号均为评审示例。契约与入口已按 [v0.4 修订决议](../../architecture/revision-v0.4.md)更新。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

展示服务负责让一个已验证的业务结果在不同媒介中读起来含义一致，让读者能找到关键数字的原始依据。**每一版内容必须能回答三个问题**。数字对应哪个范围，结论由什么支持，谁可以看到这一版。

支付转化率和门店缺货率都可能是 8%。前者从 10% 降到 8%，后者从 4% 升到 8%。经营团队需要分别看到访客人数和门店与 SKU 的配对数。门店还需要知道谁判定了预警、要查什么。图表、报告、看板、摘要与工单共用一条证据路径，让读者可以从任一数值回到它的来源、单位和范围。

**业务专题**　[日报样例](architecture.md#case) · [职责](#boundary) · [展示模型](data-model.md#model) · [选图与表达](capabilities/components.md#design) · [看板与导出](capabilities/composition.md#artifact)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [VIS-01 模板目录](capabilities/template-registry.md) | 同一个模板能否用于不同业务？ | 内部协作 |
| [VIS-02 内容绑定](capabilities/evidence-binding.md) | 如何从报告的一句话定位到来源？ | 内部协作 |
| [VIS-03 图表与表格](capabilities/components.md) | 分页和图表怎样保持同一合计？ | [`visualization.create_chart`](contracts/README.md#create_chart) · [`visualization.create_table`](contracts/README.md#create_table) |
| [VIS-04 内容组合](capabilities/composition.md) | 看板刷新时怎样避免混入旧批次？ | [`visualization.render_report`](contracts/README.md#render_report) · [`visualization.create_dashboard`](contracts/README.md#create_dashboard) |
| [VIS-05 文件适配与检查](capabilities/export.md) | 导出的文件多出了什么信息？ | [`visualization.export`](contracts/README.md#export) |
| [VIS-06 产物与访问](capabilities/artifact-access.md) | 冻结产物之后还能否阻止读取？ | 受信查看器，见[管理接口](contracts/README.md#admin) |

**入口一览**　五个工具都是 `compute`、`autonomous`。论断集由 `render_report` 接受内联 `claims` 并登记。消息正文和工单正文也由 `render_report` 生成，输出 `body_ref`。预览、下载和分页续读走受信查看器，工具只返回 `viewer_ref`。看板默认视图指针由交付的发布动作结案后更新。

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#visualization) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundary"></a>

## 展示服务与上下游的职责

| 需求 | 谁决定或生产 | 展示服务的责任 |
| --- | --- | --- |
| “整体转化率怎么算” | 语义定义分母、去重、时间角色。加工按计划整理样本，分析完成比较 | 展示已核验的 8%。拒绝对 6% 和 11% 求简单平均 |
| “按日还是按订单看退款” | 语义选时间角色，加工统一支付与退款粒度，数据服务保留快照 | 标注日期角色、金额单位和观察期，避免把不同口径画成连续序列 |
| “为什么下降” | 分析判断证据强度，知识提供变更原文，作者提出假设和建议 | 事实、估计、假设和建议分区呈现，保留限制语 |
| “这些话有依据吗” | 质量服务逐项检查，审核人判断表达和决策风险 | 提供结论位置、图表单元格、模板版本、证据路径和可见范围 |
| “把看板发给全公司” | 平台鉴权和审批，交付服务处理目标、发布与回执 | 提供精确内容版本、授权预览和发布前检查所需清单 |
| “明早 9 点刷新” | 调度器触发编排，数据与分析重做必要步骤 | 用新数据产生新版本，保留旧版的截止时间 |

展示层可以调整单位格式、排序已给出的类别、换行、分页和布局。新增分组、筛选后重算分母、补缺失日期、跨表关联、生成 Top N 的“其他”项都需要上游明确结果。把数值四舍五入后相加不具有业务含义。

接口名用于内部拆工。展示团队维护模板与渲染适配器，业务负责人审核术语、精度、缺数提示和用途，数据与分析负责人登记允许投影的字段和证据，质量团队独立核验最终版本，交付团队核对目标系统及执行许可。一个版本的内容只能有一个登记方。

## 复用与扩展的判断标准

| 模块 | 支付日报 | 门店排查 | 需要研发扩展的情形 |
| --- | --- | --- | --- |
| [VIS-01](capabilities/template-registry.md) | `daily_conversion@2`、`daily_summary@1` | `stock_ticket@1` | 新插槽需要尚不存在的单位或证据类型。单纯改标题和顺序只发布模板 |
| [VIS-02](capabilities/evidence-binding.md) | 按访客与渠道绑定来源 | 按门店与 SKU 组合、门店组及正式规则绑定来源 | 新分析结构需增加受控字段投影，先明确证据和可见范围 |
| [VIS-03](capabilities/components.md) | 两日对照柱图与渠道表 | 可选两日对照图和店群表，工单本身无需图表 | 现有图形不能表达配对区间时扩展图形与等价表格 |
| [VIS-04](capabilities/composition.md) | 报告、摘要或已核准看板 | 固定正文，另有核准需求时可做看板 | 新媒介无法由段落、图表或纯文本组成时扩展内容结构 |
| [VIS-05](capabilities/export.md) | HTML、工作簿与消息检查 | 纯文本字节与必备段落检查 | 新办公格式需专门编码器、内容检查及回读能力。新增消息渠道的发送适配由交付服务负责 |
| [VIS-06](capabilities/artifact-access.md) | 报告、摘要、文件独立留证 | 工单内容与目标回执分别留证 | 新存储区域需适配访问控制、加密和清理。增加受众只变更策略与内容版本 |
