# 知识服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [知识服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/knowledge.yaml)

<a id="models"></a>

## 文档、片段、事件和事实怎样关联

### 保留出处的最小模型

| 对象 | 最小字段 | 核心约束 |
| --- | --- | --- |
| 来源登记 | 来源系统、负责人、权威范围、连接、访问策略、同步方式、水位和保留政策 | 只有被登记且允许处理的资料能进入索引。原系统仍是权威来源 |
| 文档 `document_ref` | 稳定文档标识、不可变版本、类型、作者或机构、原文位置、内容摘要、发布时间、可知时间、生命周期 | 修订生成新版。链接只是位置，不能代替版本 |
| 片段 `citation_ref` | 文档版本、页或章节、段落或表格行列、原文范围、短摘录、单位、上下文和访问标签 | 字段上方的表头、脚注、否定和例外与引用一起返回 |
| 业务事件 | 来源事件号、事件修订、类型、计划或实况、适用对象、业务区间、知悉区间、状态、支持片段 | 多份资料描述同一事件时保留各自说法、变更关系和不确定项 |
| 背景事实 | 主体、关系、客体、范围、适用时间、证据与冲突组 | 区分原文、结构化提取和人工认定。自动提取不能提升来源权威性 |
| 案例与方法 | 类型、场景、前提、方法版本、反例、适用边界、复核和失效时间 | 案例指回 `case_ref` 与批准版本，候选内容经记忆服务的只读接口读取。方法文档指回分析方法或 Skill 版本 |

```mermaid
flowchart TB
    A["受管来源"] --> B["文档版本"]
    B --> C["可定位片段"]
    C --> D["事件修订"]
    C --> E["背景事实与冲突"]
    D --> F["按时点和权限回答"]
    E --> F
    F --> G["受众证据复核"]
    H["核验过的案例候选"] --> I{"获准共享？"}
    I -->|是| B
    I -->|否| J["退回或到期删除"]
```

<a id="storage"></a>

## 数据结构、唯一性和访问路径

以下逻辑键与索引均包含 `tenant_id`。原文存放在获准的受管位置。解析器记录读取版本、定位算法、文本编码及内容摘要，文档版本不可覆盖。可知区间的终点可由替代关系计算，避免修改历史正文。

| 逻辑表 | 主键、字段和约束 | 用途或索引 |
| --- | --- | --- |
| <a id="table-know-source"></a>`know_source`<br>[KNOW-01](capabilities/source-sync.md) | 来源版本，适用对象、可证明的事实、ACL 解析方式、使用许可、撤回方式、内容与权限各自的连续位置、待核缺口和当前撤销代次 | 按来源及有效期选择同步政策。水位更新使用预期代次。来源是 `definition` 类对象，登记类别 `knowledge.source`，`source_refs` 经 `platform.list_refs` 发现 |
| <a id="table-know-document"></a>`know_document`<br>[KNOW-01](capabilities/source-sync.md) | 稳定文档 ID，来源与原主键唯一，类别、所属域和责任人 | 按来源主键合并重复和迟到通知 |
| <a id="table-know-edition"></a>`know_edition`<br>[KNOW-01](capabilities/source-sync.md) · [KNOW-02](capabilities/indexing.md) · [KNOW-04](capabilities/citations.md) · [KNOW-06](capabilities/publication.md) | `document_ref`，原修订号、摘要、内容引用、索引可查时间、访问策略、替代关系、状态 | 文档和原修订唯一。相同原修订内容异常变化时隔离。按文档及可知时间检索 |
| <a id="table-know-passage"></a>`know_passage`<br>[KNOW-02](capabilities/indexing.md) · [KNOW-03](capabilities/retrieval.md) · [KNOW-04](capabilities/citations.md) | `citation_ref`，文档版本、结构路径、原文偏移、规范化版本与区间映射、表头与脚注、校验摘要、权限段 | 同一版和定位条件唯一，索引不改变引用身份。跨权限边界分段记录 |
| <a id="table-know-fact"></a>`know_fact`<br>[KNOW-05](capabilities/timeline.md) | `fact_ref`，对象、字段、证据类型、结构化值、单位、适用范围、时间精度、出处、原始来源链 | 按对象、类型和有效期及可知期检索。转载不增加独立证据数量 |
| <a id="table-know-event-revision"></a>`know_event_revision`<br>[KNOW-05](capabilities/timeline.md) | `source_event_ref`，来源稳定事件键、修订号、事件大类与子类、范围、发生或持续区间、可知期、引用 | 来源、稳定键及修订唯一。相同事件同一时点至多一条可用修订 |
| <a id="table-know-conflict"></a>`know_conflict`<br>[KNOW-05](capabilities/timeline.md) | 冲突组及修订，比较对象、相交范围、字段、各方引用、状态、已裁决与未裁决范围、裁决依据及时间 | 状态为 `PENDING_OWNER_REVIEW`、`PARTIALLY_RESOLVED`、`RESOLVED`。裁决经管理接口 `ResolveConflict` 追加。反查参与的事实，当前读者不可见的冲突不能靠返回元数据泄露 |
| <a id="table-know-index-batch"></a>`know_index_batch`<br>[KNOW-02](capabilities/indexing.md) · [KNOW-03](capabilities/retrieval.md) | 来源、索引代次、解析与排序版本、水位、清单摘要、失败清单、发布状态 | 逐通道保存必需性和精确批次，分片就绪并验权后条件切换，旧批次保留到游标或回放时限 |
| <a id="table-know-publication"></a>`know_publication`<br>[KNOW-06](capabilities/publication.md) | 发布标识、候选、内容摘要、批准、受众、有效期、文档版本、独立来源关系、发布资格与撤销代次、索引状态、请求与批准占用引用 | 授权范围内请求键唯一，案例版本与同一发布范围防重复。按依赖与截止查撤回。对外的 `index_state` 为 `PENDING`、`SEARCHABLE`、`QUARANTINED`、`WITHDRAWN`、`EXPIRED`。登记与撤回时同一事务写入待投的 `knowledge.case.published`、`knowledge.case.withdrawn` |
| <a id="table-know-access-change"></a>`know_access_change`<br>[KNOW-01](capabilities/source-sync.md) · [KNOW-03](capabilities/retrieval.md) · [KNOW-06](capabilities/publication.md) | 事件 ID、对象、失效代次、待处理副本、确认时间、例外 | 按待清除位置和最晚时刻追踪。访问决定先于物理清理失效。`memory.case.withdrawn` 等来源事件按事件标识去重后登记在此，处理进度经 CP06 的失效进度回报 |

**时间与状态**　来源的版本号给出替代关系，可检索时间表示系统能证明的首次可见。历史批次今天才补录，不能只凭文件日期把 `known_from` 倒填到过去。晚到的旧修订如果已被取代，留存来源和登记记录，不切回现行版本。生产可见性按已发布的索引代次、当前权限、用途、撤销与可知期同时判定。
