# DATA-04　文件读取与受限探查

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/data.yaml)

## 同一文件怎样兼顾解析和预览？

用文件版本、字节摘要、解析配置及工作表锁定一次读取。先验证实际格式、解压规模和编码，再按照列契约解析。日期、金额和前导零均保留原值来源。

异常记录按工作表、行号、列和原因单列，敏感原值只保留在受控区域。预览先裁列和脱敏再截行，返回采样范围与截断信号。完整解析也须经质量核实才可对账。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | 用户或质量流程指定 `FileVersionRef`、`ParseProfile`，或已授权对象与 `PreviewSpec` |
| 输出与验收责任 | `ParseReceipt` 与受限数据集，或标有采样范围、截断与脱敏的 `PreviewPage` |
| 主要隔离边界 | 解析错误保留位置与计数。禁止自动更正业务值，预览不参与正式计算 |
| 核对记录 | [`data_asset`](../data-model.md#table-data-asset) · [`data_execution`](../data-model.md#table-data-execution) · [`data_dataset`](../data-model.md#table-data-dataset) |
| 协作模块 | [DATA-01 来源与资产目录](catalog.md) · [QUALITY-03 结构、键和覆盖](../../quality/capabilities/dataset-validation.md) |
| 主责入口 | [`data.read_file`](../contracts/README.md#read_file) |

<a id="boundary"></a>

## 按原始单元格确定业务键

解析配置固定工作表、表头行、字段位置、编码、数据类型和缺失值规则。先检查规范化列名是否重复，再解析整行。要求原始文本的订单号只接受文本单元格。数值 123 配合显示格式 00000 显示为 00123 时，不能仅凭格式认定其与文本订单号 00123 相同。只有契约已明确固定宽度且可证明无精度损失，才可按该规则转换。公式单元格不得用未经验证的缓存值代替原始对账金额。

表头冲突或缺表时拒绝整次解析。可定位到单行的错误保留全部列级原因，按原始行号只计一次异常。表头、尾部控制总计行和纯空白行按登记规则另行计量，不能靠“最后一行像合计”自行删除。缺少可靠行边界时整体拒绝，不猜测业务行总数。文件预览与正式解析分别核验，源端分页续读见 [DATA-03](query-executor.md)。

## 解析核对

[`data.read_file`](../contracts/README.md#read_file) 固定文件版本、解析策略和工作表。只读取允许的结构，禁用活动内容、外链和宏。先核对“输入业务行 = 解析行 + 异常行”，空文件、漏表和部分解析分别记录。异常行非零时返回受限的 `diagnostics_ref`。完整解析结束并登记后仍须核验，关键异常未解除时禁止正式消费。

## 验收方法

预览由 [DATA-05](dataset.md) 在已有版本上鉴权后请求，`data.read_file` 没有预览参数。`data.get_dataset` 可请求授权列和行数上限，返回短期 `preview_ref`，不能使用它替代完整的 `dataset_ref`。

同一工作簿中两个工作表都含“金额”，缺工作表名时停止。选定表后，首行为文本订单号 00123 与有效金额，第二行为带前导零格式的数值 123 与非法金额。使用要求文本键且允许隔离异常的契约，应得输入 2、成功 1、异常 1、诊断 2 条。即使登记为 `READY`，仍不能进行完整财务对账。重放预览不得登记为两行完整数据。

**关联检查**　[D01](../acceptance.md#check-d01) · [D06](../acceptance.md#check-d06)
