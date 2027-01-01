# VIS-05　文件适配与检查

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 导出的文件多出了什么信息？

从已冻结内容和目标受众生成格式专用投影。写出后用独立读取路径核对页数、行列、公式类型、隐藏内容、脚注和内嵌对象，关联文件位置与来源。

编码和回读任一环节丢失必要限制、改变计量精度或附带未授权字段，均隔离候选文件。报告获准与文件获准分别记录。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 导出入口调用 `encodeOffice`，全部格式在冻结前调用 `inspectContent` |
| 输入 → 产出 | 文档或视图、文件要求、受众 → 字节、内容检查和位置映射 |
| 必须守住的边界 | 按实际产物检查可见与隐藏内容、格式、安全和可读性。无权给出独立业务复核结论 |
| 核对记录 | [`visualization_job`](../data-model.md#table-visualization-job) · [`visualization_artifact`](../data-model.md#table-visualization-artifact) |
| 协作模块 | [VIS-02 内容绑定](evidence-binding.md) · [QUALITY-05 成品证据与受众](../../quality/capabilities/evidence-review.md) |
| 主责入口 | [`visualization.export`](../contracts/README.md#export) |

## 导出是一份独立产物

原报告到办公文件的变换可能改变精度、展示上下文和可见字段。先核对源版与受众，再核对渲染后的实际字节。文件只能经受控下载或交付渠道访问。

| 目标 | 文件检查 | 不通过时 |
| --- | --- | --- |
| Excel | 计数字段和金额类型、百分比格式、时间与时区、长编号按文本保留。文本不得被解析成公式，禁止宏、外部连接、缓存明细和越权隐藏页 | 隔离文件。修复模板并重新生成版本 |
| PowerPoint | 关键限制语与正文同页，检查图表内嵌工作簿、裁剪区域、备注、批注、作者信息和链接 | 删除未授权信息，核验新版本的正文和附属对象 |
| 两者共用 | 按证据映射逐项比对关键值与单位，校验内容摘要、可下载人、文件权限、有效期和水印 | 缺少检查时不给下载链接，源报告仍按其自身状态使用 |

`qr_paid_report_42` 只检查报告。`file_paid_0608_xlsx@1` 的文件检查和 `qr_paid_export_42` 均针对最终文件。换成 PPT 后不沿用 Excel 的检查或外发凭据。若用户仅申请导出，结束于授权下载。交付给经营群详见[交付与执行服务](../../action/architecture.md#case)。

## 验收方法

工作簿添加一个含客户标识的隐藏页。即使可见单元格与原报告一致也不得开放下载。修复后新文件须重新核验证据。

**关联检查**　[VIS-T05](../acceptance.md#check-vis-t05) · [VIS-T08](../acceptance.md#check-vis-t08)
