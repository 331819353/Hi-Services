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

## 分页一致性与解析核对

 分页接口需要稳定游标、页序、唯一键、预计总量和结束证据。重复页必须先核对同页内容，重放期间数据变化则拒绝混用。[`data.read_file`](../contracts/README.md#read_file) 固定文件版本、解析策略和工作表。只读取允许的结构，禁用活动内容、外链和宏。先核对“输入业务行 = 解析行 + 异常行”，空文件、漏表和部分解析分别记录。若输出了完整的解析清单和异常记录，登记的仍是待核验版本，存在关键异常时禁止正式消费。

## 验收方法

核对[文件请求和异常行约定](../contracts/README.md#read_file)，同时检查预览与正式读取是否使用不同的发布条件。

同一工作簿中两个工作表都含“金额”，缺工作表名时停止。选定表后两条记录一条非法，核对输入 2、成功 1、异常 1。重放预览不得登记为两行完整数据。

**关联检查**　[D01](../acceptance.md#check-d01) · [D06](../acceptance.md#check-d06)
