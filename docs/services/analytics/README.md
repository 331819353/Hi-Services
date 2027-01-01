# 分析服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/analytics.yaml) · [本服务逐项评审](../../architecture/capability-review.md#analytics)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 分析服务](../../architecture/README.md#analytics)。面向 RDE、FDE、Agent 接入方，以及企业的业务负责人、分析师和数据工程师。文中数字用于手算和契约评审，均为模拟样例。尚无生产模型训练、实盘预测或线上实验结果。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

> **v0.4 修订**　本目录已按[v0.4 修订决议](../../architecture/revision-v0.4.md)更新。研究设计改为内联登记，模型训练与发布明确为治理流程，金额统一为最小货币单位整数，检测方法归本服务方法目录，`analytics.causal_inference` 可附按档位的响应曲线。

分析服务接收有权限、口径和质量依据的数据集，交付一份带方法、结果、限制与证据的 **分析记录**。使用者应能查明比较了什么、以谁为统计单位、得到了多大差异、结论最多能支持哪一步行动。

**首期先保证数字算对、表达准确、证据可查。** 在澄川零售的支付案例中，P0 可回答“下降了多少”，P1 可回答“差额集中在哪个渠道”。要确认改版的影响还须取得可识别的实验或观察研究证据。若业务目标转成“预算怎么调”，交给[决策服务](../decision/architecture.md#case)。

同一个比率比较方法可以接收支付转化率，也可以接收履约及时率。它需要知道分母代表谁、分子从哪个集合取得、哪些分组可以相加、窗口是否已完整。业务指标通过语义定义和字段绑定提供这些答案。统计方法负责在前提成立时计算变化，并记录结论可以支持什么判断。

本文给出 RDE 产品团队内的方法负责人、数据工程师与领域服务工程师可以分别认领的设计单元。方法的实现属于产品核心，FDE 在领域包里只选用方法、绑定输入角色和提供参数。方法假设的业务含义和独立算例见[分析服务详设](architecture.md#contract)。

**业务专题**　[业务问题](architecture.md#case) · [责任与记录](architecture.md#contract) · [指标比较](capabilities/descriptive.md#trend) · [贡献分解](capabilities/descriptive.md#attribution) · [漏斗与留存](capabilities/descriptive.md#journey) · [随机实验](capabilities/inference.md#experiment) · [关联与因果](capabilities/inference.md#causal) · [需求预测](capabilities/model-execution.md#forecast) · [分群与文本](capabilities/model-execution.md#discovery) · [Skills 与治理](contracts/README.md#skills)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [ANA-01 方法目录](capabilities/method-registry.md) | 同名工具如何选择不同统计方法？ | 内部协作。登记三个推断工具内联的研究设计 |
| [ANA-02 绑定与检查](capabilities/sample-binding.md) | 如何判断两份样本能否共用一次分析？ | 内部协作 |
| [ANA-03 描述与路径计算](capabilities/descriptive.md) | 比较、拆解和路径统计如何共享控制量？ | [`analytics.trend`](contracts/README.md#trend) · [`analytics.attribution`](contracts/README.md#attribution) · [`analytics.funnel`](contracts/README.md#funnel) · [`analytics.retention`](contracts/README.md#retention) |
| [ANA-04 估计与推断](capabilities/inference.md) | 什么时候可以交付带区间的估计？ | [`analytics.correlation`](contracts/README.md#correlation) · [`analytics.regression`](contracts/README.md#regression) · [`analytics.hypothesis_test`](contracts/README.md#hypothesis_test) · [`analytics.causal_inference`](contracts/README.md#causal_inference) |
| [ANA-05 模型执行](capabilities/model-execution.md) | 如何避免把未来的信息带进模型？ | [`analytics.forecast`](contracts/README.md#forecast) · [`analytics.segment`](contracts/README.md#segment) · [`analytics.text_topics`](contracts/README.md#text_topics) |
| [ANA-06 结果与证据](capabilities/evidence.md) | 如何让另一位分析师复核同一数字？ | 内部协作 |

模块名和接口名只用于服务内部设计。宿主继续按公开 MCP 名称调用。模块中的类型为逻辑结构，可随实现技术选择存储和传输方式。

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#analytics) · [故障与边界检查](acceptance.md#acceptance)

**依赖方向**　[ANA-01](capabilities/method-registry.md) 与 [ANA-02](capabilities/sample-binding.md) 是共同入口。正常请求按方法选 [ANA-03](capabilities/descriptive.md)、04、05 中的一项，计算完成后进入 [ANA-06](capabilities/evidence.md)。推断可以复用内部计数器，但统计单位、效果与标准误仍由研究设计决定。若训练要依赖另一项已完成的研究，固定其分析引用并重验适用范围，不递归加载原 Agent。

## 工程任务如何切分

- **分析负责人**提交方法说明、支持的输入粒度、预定诊断、允许的结论、失效处置、数值精度及有已知答案的反例。数据负责人提供样本、可比期、身份映射和独立控制量。
- **RDE 的领域服务工程师**维护输入角色及版本适配，确保任一受支持的字段名都能绑定到方法需要的角色。执行器按登记的方法读取受控数据句柄，只有经过校验的结构化结果可登记。
- **独立复核人**使用相同版本数据和独立计算依据，验证样本是否合格、数字是否可复算。专业评审再判断研究假设与结论强度。仅复算公式不能证明分组随机或因果识别成立。
