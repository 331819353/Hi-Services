# QUALITY-03　结构、键和覆盖

[文档首页](../../../README.md) / [全部服务](../../README.md) / [质量服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/quality.yaml)

## 同样四行是否覆盖了同样的业务键？

先核声明结构、类型和粒度，再比较目标键集与观察键集。分别输出重复、缺失、清单外键和非法计量，计算底层控制合计并记录核对来源。

无法完整扫描时只给已检查范围。抽检若不满足本次证据要求，不能签发完整性通过。分片重试按同一输入和分片身份去重。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 取数、加工与独立结果生产方提交 `DatasetRef` 及匹配的输入范围 |
| 输出与独立责任 | `DatasetObservations` 比对类型、键集、空值、单位、合理区间、控制量和排除原因 |
| 证据不足时 | 汇总证据不足以验证逐户去重时，补取受控证明或限制交付 |
| 核对记录 | [`quality_observation`](../data-model.md#table-quality-observation) · [`quality_record`](../data-model.md#table-quality-record) · [`quality_dependency`](../data-model.md#table-quality-dependency) |
| 协作模块 | [DATA-05 数据集登记与生命周期](../../data/capabilities/dataset.md) · [PROCESSING-05 控制量、提交与保存](../../processing/capabilities/result-registration.md) |
| 主责入口 | [`quality.validate_dataset`](../contracts/README.md#validate_dataset) |

<a id="calculation"></a>

## 验证数据集与复核计算

### 三层证据各自能证明什么

| 层次 | 验证方法 | 尚不能证明什么 |
| --- | --- | --- |
| 结构与键 | 结构、字段类型、单位、空值、唯一性、外键及完整读取 | 四行全部存在，仍可能把渠道分错或把支付笔数当人数 |
| 业务控制量 | 用来源负责人独立维护的访客清单、支付人清单或已批准控制表核对人数、键集和覆盖 | 总人数相同，仍可能交换了两组访客，或各处误差相互抵消 |
| 逻辑与数值 | 由独立复核表达式、账本或固定基准逐步复算，逐键、分组、总体交叉比较 | 公式正确不能单独排除采样偏差或证明改版导致变化 |

独立性按要证明的风险判断。复核算术可以从相同的已核验四行重新求和，复核人数定义则需要适当粒度的权威控制量、可信分组证明或获准明细。将同一查询包一层再运行，无法排除共同口径错误。两个报表若共享同一段错误变换，也不能互证。无法获得必要证据时列明验证到哪一层，限制交付结论。

### 四行日表如何验

[`quality.validate_dataset`](../contracts/README.md#validate_dataset) 对 `ds_paid_by_channel_42` 验证两日各两个渠道，每个 `business_date × first_visit_channel` 唯一，人数为非负整数，分子不超过分母，未混入整体合计。将两日的渠道合计与同一窗口内全量去重有效访客、其中支付访客的独立控制量核对，分别为 10,000 / 1,000 和 10,000 / 800。

四行汇总无法直接证明每位访客只出现一次。上游必须提供可核验的首渠道归属证据。具备授权时从完整访客清单核对“业务日 × 访客”的唯一归属、覆盖与支付子集。仅有汇总权限时，可使用可信上游按同一输入生成的逐日重复数、遗漏数和归属合法性证明，要求关键违例为零。既无该证明也无明细核验资格时，禁止声称全站去重与渠道贡献已获验证。

**P0 等价验证。** 对[已去重的访客日样本](../../processing/architecture.md#conversion)，按相同业务日和首次渠道重新汇总每组行数及支付标志，逐键核对四行认证日表。复算与认证日表共享上游时，只验证聚合等价性。全量访客覆盖和身份判定仍依赖独立证据。此项在固定基准上以数据集和计算检查完成，跨系统差异定位在 P1 扩展。

## 验收方法

复制城市组、删除县域组，仍有四行。应检出一个重复和一个缺失，且唯一发布单元只有三个，不能以行数相等判通过。

**关联检查**　[Q03](../acceptance.md#check-q03) · [Q04b](../acceptance.md#check-q04b) · [Q09](../acceptance.md#check-q09)
