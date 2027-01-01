# KNOW-01　来源同步

[文档首页](../../../README.md) / [全部服务](../../README.md) / [知识服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/knowledge.yaml)

## 同步中断后从哪里继续？

为每个来源分别跟踪正文修订和授权变更，按来源主键与原修订定位版本。先写内容、权限快照和变更记录，全部确认后推进对应水位。

遇到同一修订号对应不同内容时隔离并要求来源核实。权限收紧优先阻止访问，不能让旧索引的可见性取代当前来源授权。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用入口及输入 | `PullChanges(source_ref, checkpoint, limit)` |
| 产物 | 新版本、撤销和删除清单，正文与权限水位 |
| 复用边界 | 可换文库、台账或公告适配器。必须能查权威版本、范围和删除状态 |
| 核对记录 | [`know_source`](../data-model.md#table-know-source) · [`know_document`](../data-model.md#table-know-document) · [`know_edition`](../data-model.md#table-know-edition) · [`know_access_change`](../data-model.md#table-know-access-change) |
| 协作模块 | [CP02 身份与授权](../../../platform/capabilities/authorization.md) · [KNOW-02 内容解析与索引](indexing.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

<a id="config"></a>

## 受信来源与配置样例

来源管理端在[通用发布流程](../../../platform/capabilities/registry.md#registry)中调用 `ValidateSource`。先抽查增量读取、重复版本、撤销、离线时鉴权、时区、解析质量、引用短摘和可见元数据，再由资料负责人绑定明确的事实类型。示例阈值用于评审，需按来源协议调整。

```yaml
source_ref: release_register
source_contract_ref: release_log@1
owner_ref: checkout_release_owner
object_ref: checkout_page
key_fields: [release_id, revision]
change_order: [source_sequence, release_id]
event_type: release
event_kind: configuration
effective_from_field: activated_at
time_zone: Asia/Shanghai
field_mapping:
  channel_code: dimension_members.channel
  platform: dimension_members.client
  target_ratio: configured_fraction
ratio_unit: fraction
authoritative_for: [configured_scope, activated_at]
forbidden_inferences: [actual_exposure, causal_effect]
access_check: live
allowed_projection: [title, approved_extract, release_scope]
max_quote_chars: 320
retain_table_headers: true
parse_profile_ref: release_sheet@1
retraction_handler_ref: source_revoke@1
```

门店试点换用 `stock_change_log`、`inventory_pilot`、`inventory_hold` 和授权范围 `urban_hold_subset@1`。取 6 月 8 日 21:00 起生效、21:05 可检索的临时锁库配置，取证位置为 `cit_stock_ops_08_row3`。若已有结构化台账适配器支持相同版本和权限机制，只改映射。若新平台不给独立修订号，则以受控的内容版本和稳定原键派生修订，经同步对账证明可追溯。无法核实历史变化时只提供当前视角。

以下为跨模块交接。KNOW-01 负责来源登记、同步与对原件撤权的立即封禁。索引启用、事实裁决、已发布版本的撤回由表内对应模块处理。

| 受限内部操作 | 入参和并发控制 | 返回 |
| --- | --- | --- |
| `RegisterSource`（管理接口） | 候选来源合同、凭据引用、访问测试和责任人 | 草稿版本及缺项。凭据只存在连接器 |
| `SyncBatch` | 来源、上游位置、预计本地代次、最多条数 | 已暂存的版本、游标和隔离项。失败保留最后连续确认位置 |
| [`ActivateIndex`](indexing.md#boundary) | 已核对的批次、最新权限水位和当前代次 | 新可见代次，冲突时重新加载变更，不能倒退权限 |
| [`ResolveConflict`](timeline.md#boundary)（管理接口） | 冲突组修订、责任人、原始证据、裁决范围、生效和可知时点 | 追加裁决版本，发布 `knowledge.conflict.resolved`。可只裁决部分范围。不能删去原记录 |
| [`WithdrawEdition`](publication.md#boundary)（事件、计时器或管理接口） | 版本、原因、影响范围、预期代次 | 立即停止相关使用并产生清理、复核和更正清单，发布 `knowledge.case.withdrawn` 或 `knowledge.edition.withdrawn` |

<a id="boundary"></a>

## 正文有缺口时，权限收紧不能排队等待

每个来源版本和分区独立保存内容连续位置、权限已核实位置与待处理撤回。原件采集成功不等于可检索，首次可查时间由 [KNOW-02](indexing.md#boundary) 记录。数据服务可提供连接和授权读取，但不决定材料的证据类型、可转载范围或可知时间。

1. 有连续序号时，按来源定义的顺序暂存，先校验稳定主键、版本及内容，再按预期代次确认连续位置。只有更新时间时，使用含稳定次键的游标、重叠窗口及周期全量对账。缺失删除信号且不能实时核权的来源，不允许持久共享索引。
2. 对权限收紧或删除先建立不可访问标记，再处理正文缺口。较早到达的正文或旧授权快照不能清除此标记。恢复共享需要权威端更新的明确许可和对当前版本的重新核实。来源只支持实时鉴权时，源不可达即停止返回受限内容。
3. 同号异文隔离受影响版本，保留原件证据与异常供责任人核实。来源对账未完成时不得将受影响条目解释为当前有效。

**演练**　已确认到 40，先收到 42 的撤权，后补 41 的正文。内容连续位置可先停 40，权限限制立即生效。补齐后即便重建了旧文档也不能重新查出。

## 验收方法

重复投递两次同版发布单，再投递一份同号异文。目录只保留一个原始版本和一条待核异常，争议内容暂停使用。中途重启不重复建文档。

**关联检查**　[KX01](../acceptance.md#check-kx01) · [KX06](../acceptance.md#check-kx06)
