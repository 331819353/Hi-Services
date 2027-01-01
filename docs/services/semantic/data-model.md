# 语义服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [语义服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/semantic.yaml)

<a id="storage"></a>

## 定义、关系与发布包的存储模型

### 逻辑表与约束

下表主键、外键和索引均带 `tenant_id` 前缀，表中省略。托管任务中的计划另记[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`。直调没有运行记录，只有服务端生成的 `call_id`。计划按规范化输入摘要去重，不因重试更换。`ref` 指不可变版本，`id` 指逻辑对象。时间区间均为左闭右开，币种、单位、时区与分组键按声明类型保存。对象版本一经批准不得覆盖。

| 逻辑表 | 逻辑主键和主要字段 | 约束或访问索引 |
| --- | --- | --- |
| <a id="table-semantic-object"></a>`semantic_object`<br>[SEMANTIC-01](capabilities/definition-registry.md) · [SEMANTIC-02](capabilities/term-resolution.md) · [SEMANTIC-03](capabilities/inference.md) · [SEMANTIC-04](capabilities/measure-planning.md) | `object_ref`，含 `object_id`、版本、类型、所属子域、定义、负责人、读策略引用、内容状态 | `(object_id, version)` 唯一。按类型、主域、主题检索。公式保存类型化表达式树。类型 `metric`、`dimension`、`entity`、`domain`、`topic`、`population`、`relation`、`time_window` 在 CP01 登记为 `semantic.<类型>` 类别，供 `platform.list_refs` 发现 |
| <a id="table-semantic-term"></a>`semantic_term`<br>[SEMANTIC-02](capabilities/term-resolution.md) | `(object_ref, locale, normalized_term, role)`，原文、标准名或别名、域、排序依据 | 同一别名可指多个角色。索引 `(locale, normalized_term, domain)`，候选再按可见权限裁剪 |
| <a id="table-semantic-edge"></a>`semantic_edge`<br>[SEMANTIC-03](capabilities/inference.md) · [SEMANTIC-04](capabilities/measure-planning.md) | `edge_ref`，起止对象版本、边类型、基数、时间角色、合法连接键、映射及适用条件。维度路径和已批准的指标分解路径另有稳定的 `path_ref` | 正向索引 `(source_ref, edge_type)`，反向索引 `target_ref`。业务关系允许环，公式依赖禁止环。时态边记录关系身份、修订和撤销的字段映射，实际修订仍由源端提供 |
| <a id="table-semantic-mapping"></a>`semantic_mapping`<br>[SEMANTIC-05](capabilities/mapping.md) | `mapping_ref`，所引用的 `asset_ref` 与资产契约版本、逻辑粒度、固定过滤、单位换算、能力、允许用途、等价验证依据 | 引用单向，由映射指向资产，数据侧不保存反向字段。按 `(asset_ref, schema_version)` 及物理对象版本反查影响，并把这条边登记到 CP06。证明限定交付键和适用过滤。按指标和粒度查候选，不能只比较字段名 |
| <a id="table-semantic-release-item"></a><a id="table-semantic-release"></a>`semantic_release` 与 `semantic_release_item`<br>[SEMANTIC-01](capabilities/definition-registry.md) · [SEMANTIC-05](capabilities/mapping.md) · [SEMANTIC-06](capabilities/logical-plan.md) | 发布头 `release_ref`，发布项 `(release_ref, item_kind, item_id)`，绑定单一条目版本及依赖 | 一个发布包内同种逻辑项只取一个版本。按条目版本反查包与受影响计划 |
| <a id="table-semantic-release-activation"></a>`semantic_release_activation`<br>[SEMANTIC-01](capabilities/definition-registry.md) | `(scope_id, activation_revision, valid_from)`，截止、发布引用、批准记录、可见起点、激活提交顺序 | 每个激活代次是一份完整时间表，代内有效区间不得重叠。按作用域、可见起点及代次降序定位当时可见的时间表，再按业务日检索 |
| <a id="table-semantic-plan"></a>`semantic_plan`<br>[SEMANTIC-06](capabilities/logical-plan.md) | `logical_plan_ref`，规范化请求摘要、发布包或 `query_template_ref`、输出契约、候选、推导依据、计划组、共同范围摘要、分支标识、绑定关联状态、关联的 `query_ref` | `(调用者范围, 请求摘要)` 唯一。按 `query_ref` 和依赖版本反查。只存数据服务签发的引用，**不保存计划的期限、吊销或失效状态**，也不保存执行凭据 |

关系的“每笔支付至多匹配一个区域”是契约声明。真实客户归并历史和区划区间位于数据源。定义校验检查已声明的时点规则，执行后按原快照复核实际键和覆盖。仅定义表中的唯一索引不能证明源数据达标。

<a id="states"></a>

## 状态与迁移入口

### `semantic_plan` 的绑定关联

`query_ref` 的有效状态归[数据服务的 `data_plan`](../data/data-model.md#states)。这里只记录逻辑计划是否已经关联到一份数据侧计划。

| 状态 | 含义 |
| --- | --- |
| `PENDING_BINDING` | 逻辑计划已登记，尚未取得数据侧的绑定结果 |
| `BOUND` | 已记下 DATA-02 签发的 `query_ref` |
| `BINDING_FAILED` | DATA-02 拒绝绑定，或在期限内没有可核实的结果 |

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `PENDING_BINDING` | 公开工具 `semantic.generate_query` |
| `PENDING_BINDING` → `BOUND` | 公开工具 `semantic.generate_query` 的同一次调用收到 DATA-02 的绑定结果。响应丢失时由对账计时器按逻辑计划身份向 DATA-02 核实后补记 |
| `PENDING_BINDING` → `BINDING_FAILED` | 同一次调用收到拒绝。无结果时由对账计时器在绑定期限到达后落定 |

`BOUND` 与 `BINDING_FAILED` 都是终态。计划到期、被吊销或因定义变更失效时，这张表不变，调用方在 `data.query` 处得到 `REFERENCE_EXPIRED` 或 `PLAN_EXPIRED`，再重新调用 `semantic.generate_query` 得到新的逻辑计划。

### 定义内容与生效状态

按 [O9](../../architecture/revision-v0.4.md#owners)，语义服务只拥有内容状态，生效状态读自 CP01。

| 状态 | 主人 | 迁移与触发入口 |
| --- | --- | --- |
| `DRAFT` → `IN_REVIEW` | 语义 | 管理接口 `SubmitRelease` |
| `IN_REVIEW` → `DRAFT` | 语义 | 管理接口 `ReturnRelease`，退回后在新修订上继续编辑 |
| `IN_REVIEW` → `APPROVED` | 语义 | 管理接口 `ApproveRelease`，校验依赖闭合、无环和等价证明后提交 |
| `APPROVED` → `ACTIVE` | CP01 | 管理接口 `ActivateRelease` 调 CP01 登记激活代次。成功后语义服务发布 `semantic.definition.changed` |
| `ACTIVE` → `RETIRED` | CP01 | 新代次激活事件 `platform.definition.activated` 使旧版本退役，或到达 `effective_to` 的计时器 |
| `ACTIVE`、`RETIRED` → `REVOKED` | CP01 | 管理接口 `RevokeRelease`。语义服务发布 `change_kind=REVOKED` 的变更事件 |

管理接口见[契约页](contracts/README.md#admin)。`semantic.get_metric_definition` 返回的 `activation_state` 取自 CP01 的当前登记。
