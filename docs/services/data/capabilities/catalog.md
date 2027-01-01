# DATA-01　来源与资产目录

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/data.yaml)

## 登记后，哪些人能发现这张表？

连接器先固定来源标识和原生对象键，再按元数据修订生成资产版本。将声明主键、实测唯一性和采样时间分别登记，避免把一次探查结果当作长期约束。

按用途先筛来源、表、列与可见属性，再对可见集合排序、计数、分页。结构漂移时保留旧描述供审计，冻结依赖旧结构的新绑定。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | 取数、语义、质量读取 `DiscoveryRequest`，接入管理员登记 `SourceProfile`、`AssetVersion` |
| 输出与验收责任 | `VisibleCatalogPage`、`SchemaDescriptor`、`SourceCapabilities`。标明结构、能力、限制、登记约束与实测来源 |
| 主要隔离边界 | 可发现、可内部计算、可投影、可导出分别授权。目录不返回连接串或凭据 |
| 核对记录 | [`data_source`](../data-model.md#table-data-source) · [`data_asset`](../data-model.md#table-data-asset) · [`data_object_version`](../data-model.md#table-data-object-version) · [`data_asset_binding`](../data-model.md#table-data-asset-binding) |
| 协作模块 | [SEMANTIC-05 映射匹配](../../semantic/capabilities/mapping.md) · [DATA-02 物理规划与编译](query-planner.md) |
| 主责入口 | [`data.list_sources`](../contracts/README.md#list_sources) · [`data.search_tables`](../contracts/README.md#search_tables) · [`data.get_schema`](../contracts/README.md#get_schema) |

<a id="boundary"></a>

## 同一物理对象如何支撑多项资产

来源负责人将 `source_ref`、原生对象键、创建代次和结构修订绑定为 `object_ref`。同一对象可以同时支撑财务逐笔资产与经营汇总资产。每份绑定分别记录字段投影、必须执行的行限制、认证范围和用途。用户同时可发现两份资产，仍须选用一条完整获准的路径，不能从一份取得客户列、从另一份取得更宽的业务范围。`data.get_schema` 只返回当前上下文内可共同披露的内容，隐藏列涉及的复合键也一并隐藏，不把其余列误报为唯一键。

若源端删除后按原名重建，原生对象键或创建代次变化即生成新对象版本。连接器无法辨认重建时，先暂停受影响的绑定，由来源负责人核对对象履历。新对象须分别重验各资产承诺，[数据规划器](query-planner.md)不得通过同名查找替换旧绑定。可重放的历史快照按原身份独立核验。

## 资产登记示例

```yaml
asset_ref: asset_payment_success@3
source_id: DS001
source_ref: DS001@1
object_ref: trade_dw.dwd_payment_success@5
owner: 交易数仓团队
grain: [payment_id]
unique_keys: [[payment_id]]
event_time: paid_at
time_zone: Asia/Shanghai
unit: {amount_minor: {unit: minor_unit, currency: CNY}}
guarantees: [successful_event, unified_payer_id, ship_region_at_payment]
required_filters: [exclude_test, positive_amount]
refresh: daily
classification: customer_level
access_policy_ref: policy_trade_read@2
```

`source_id` 是企业数仓的稳定标识，`source_ref` 是绑定这份资产时使用的来源版本。成功事件表仍可能包含测试支付。`guarantees` 表明来源已保证的条件，`required_filters` 提醒规划器落实剩余条件。正式谓词以语义定义为准。若无法证明源端已应用某项条件，又缺少现场判断需要的字段，应淘汰该来源。

## 给不同来源提供一致的读取契约

| 来源 | 读取时登记的证据 | 必须处理的例外 |
| --- | --- | --- |
| 数仓和业务库 | 实际表版本、事务快照或分区、水位、时区、引擎查询 ID | 只读事务、扫描上限、分区缺失、结构变化 |
| 业务 API | 批次令牌或截止时间、游标、已读页数、请求标识、源端控制总量 | 限流、重复页、翻页中数据变化。缺少一致性保证时标注限制，不能宣称精确重放 |
| Excel、CSV 等登记文件 | 文件版本、工作表、表头、编码、类型约定、异常行位置和数量 | 使用登记引用，禁止任意路径和未经授权的网址。解析失败行需明确报告，业务清洗另建变换 |
| 已有 Dataset | 精确版本、授权范围、实际存储可读性、依赖和质量记录 | 过期、撤权、快照不可重放或粒度不够时重新评估 |

每个连接器声明支持的过滤、聚合、关联、窗口、分页、成本预估、取消和快照能力。无法下推的操作可移到获准的计算环境。缺少安全的执行路径时返回具体缺项，不隐式拉取全部明细。

## 连接器应提供哪些能力

来源接入按以下操作签订内部契约。元数据发现只访问允许的目录视图。运行时才会使用短期授权解析连接凭据。文件解析器和原生 API 客户端可实现不同的能力子集，规划前必须显式声明。

| 操作组 | 输入与返回 | 对接时的证明 |
| --- | --- | --- |
| 描述来源 | 目录版本与范围 → 结构版本、时区、精度、分页与可下推算子 | 声明类型与实际读值一致，未知字段按受限处理，分类缺失不默认公开 |
| 固定读取范围 | 授权资产集、业务截止和计划组 → 可固定的快照标识或不能重放的条件 | 多次读取的分区清单、版本和可见事实可比较。批次标签不能替代事务视图 |
| 评估与执行 | 已验证的参数化计划 → 预估成本、提交令牌、后端任务号、结果页和实际用量 | 估算与实测分别留存。最小实现也需识别全量结束、截断、重页和源端错误 |
| 核实与中止 | 稳定提交身份或已知任务号 → 运行、已完成、失败、取消或仍未知的依据 | 不支持主动取消时必须具备可执行的源端上限，否则拒绝需要硬上限的任务 |
| 释放 | 本次读取持有的快照租约、游标与暂存对象 → 释放结果和残留清单 | 可重复释放，不删除正式源表和其他任务的副本 |

## 登记一项新的日末库存资产

数仓负责人提供真实来源、键、刷新与闭合依据，数据治理人员确认分级、保留和用途。连接器维护人通过类型往返、时间精度、快照、取消和实际成本测试后，按[平台注册和版本流程](../../../platform/capabilities/registry.md#registry)送审、激活。接入配置只允许引用受信连接和限额，不接受模型自填连接信息。语义负责人另行登记[可用映射](../../semantic/architecture.md#flow)，映射单向引用这里的 `asset_ref`。资产登记不保存 `mapping_ref` 或语义对象引用，两边不互嵌版本。要从资产查有哪些映射受影响，读 [CP06 索引](../../../platform/capabilities/lineage.md#lineage)。

```yaml
source_ref: wh_retail@3
connector_ref: warehouse_readonly@2
capabilities: [projection, filter, aggregate, join, snapshot, estimate, cancel]
snapshot_mode: fixed_partition_manifest
asset:
  asset_ref: asset_stock_group_day@1
  object_ref: stock_group_day_view@1
  schema_version: stock_group_schema@1
  scope_ref: pilot_stores@1
  grain: [business_date, store_group]
  partition_keys: [business_date]
  measure_units: {stockout_pairs: pair, eligible_pairs: pair}
  closure_proof_ref: store_stock_day_close@1
limits:
  max_scan_bytes: 1048576
  timeout_seconds: 60
  max_rows: 100
  max_preview_rows: 10
```

示例只读一张小型认证视图。上限是试点配置，不能套用到全部数仓查询。能力声明以已验证的连接器版本为准。新增资产沿用原协议和类型时可只换配置。接入不支持稳定分页、时区类型或中止语义的新系统时，先补适配与故障测试。无法提供必需保证的来源只进入受限探查，不能默认为正式路径。

| 模块 | 支付或退款 | 库存与门店 | 何时需要新增适配 |
| --- | --- | --- | --- |
| DATA-01 | 登记支付成功表、首付标签、成功退款和财务清单 | 登记分组视图、在售资格和日末冻结清单 | 新的目录协议、字段类型或外部分级体系无法由现有映射表达 |
| [DATA-02](query-planner.md) | 按支付键预聚合退款并保留无退款支付 | 取两个完整自然日的组别与计数，不对跨日库存求和 | 后端缺少等价时点、连接或精度语义，须补方言或获准的替代路径 |
| [DATA-03](query-executor.md) | 三个来源按同一输入要求读取，登记实际清单 | 核实指定两日权威版本、闭合和在售批次 | 新的事务视图、快照租约、分页、任务核实或成本核算机制 |
| [DATA-04](file-reader.md) | 按登记的 Excel 工作表读取逐单基准，保留订单号前导零 | 可读取门店签字确认的闭店文件，不能代替权威业务快照 | 格式、编码或安全隔离要求超出现有读取器能力 |
| [DATA-05](dataset.md) | 对账明细只给财务，经营汇总另验用途 | 试点组别结果供经营复盘，补货清单另行最小化 | 存储后端无法证明保留、删除、隔离或不可变版本时先实现存储适配 |
| [DATA-06](lineage.md) | 从客户净额反查付款、退款和首付版本 | 从 `calc_stock_08` 反查两日计数、库存来源和在售资格 | 外部血缘来源有独特对象身份或增量协议，需先统一引用与变更语义 |

## 验收方法

给甲开放库存汇总，乙另有明细权限。两人同词搜索，甲的总数和下一页均不得暴露明细。撤销乙权限后，旧游标也不能取回明细。

再以同名同列的库存视图替换原视图，唯一差异是新视图只覆盖城市店。旧计划不能读入新对象，返回 `SCHEMA_CHANGED`。新对象在城市范围认证通过后，仍不能满足全试点的供给承诺。

**关联检查**　[D01](../acceptance.md#check-d01) · [D08](../acceptance.md#check-d08)
