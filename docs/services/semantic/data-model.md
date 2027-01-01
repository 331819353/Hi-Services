# 语义服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [语义服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/semantic.yaml)

<a id="storage"></a>

## 定义、关系与发布包的存储模型

### 逻辑表与约束

下表主键、外键和索引均带 `tenant_id` 前缀，表中省略。运行期的计划和任务关联还带[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，请求键不因尝试更换。`ref` 指不可变版本，`id` 指逻辑对象。时间区间均为左闭右开，币种、单位、时区与分组键按声明类型保存。对象版本一经批准不得覆盖。

| 逻辑表 | 逻辑主键和主要字段 | 约束或访问索引 |
| --- | --- | --- |
| <a id="table-semantic-object"></a>`semantic_object`<br>[SEMANTIC-01](capabilities/definition-registry.md) · [SEMANTIC-02](capabilities/term-resolution.md) · [SEMANTIC-03](capabilities/inference.md) · [SEMANTIC-04](capabilities/measure-planning.md) | `object_ref`，含 `object_id`、版本、类型、所属子域、定义、负责人、读策略引用 | `(object_id, version)` 唯一。按类型、主域、主题检索。公式保存类型化表达式树 |
| <a id="table-semantic-term"></a>`semantic_term`<br>[SEMANTIC-02](capabilities/term-resolution.md) | `(object_ref, locale, normalized_term, role)`，原文、标准名或别名、域、排序依据 | 同一别名可指多个角色。索引 `(locale, normalized_term, domain)`，候选再按可见权限裁剪 |
| <a id="table-semantic-edge"></a>`semantic_edge`<br>[SEMANTIC-03](capabilities/inference.md) · [SEMANTIC-04](capabilities/measure-planning.md) | `edge_ref`，起止对象版本、边类型、基数、时间角色、合法连接键、映射及适用条件 | 正向索引 `(source_ref, edge_type)`，反向索引 `target_ref`。业务关系允许环，公式依赖禁止环。时态边记录关系身份、修订和撤销的字段映射，实际修订仍由源端提供 |
| <a id="table-semantic-mapping"></a>`semantic_mapping`<br>[SEMANTIC-05](capabilities/mapping.md) | `mapping_ref`，资产契约、逻辑粒度、固定过滤、单位换算、能力、允许用途、等价验证依据 | 按 `(asset_ref, schema_version)` 及物理对象版本反查影响。证明限定交付键和适用过滤。按指标和粒度查候选，不能只比较字段名 |
| <a id="table-semantic-release-item"></a><a id="table-semantic-release"></a>`semantic_release` 与 `semantic_release_item`<br>[SEMANTIC-01](capabilities/definition-registry.md) · [SEMANTIC-05](capabilities/mapping.md) · [SEMANTIC-06](capabilities/logical-plan.md) | 发布头 `release_ref`，发布项 `(release_ref, item_kind, item_id)`，绑定单一条目版本及依赖 | 一个发布包内同种逻辑项只取一个版本。按条目版本反查包与受影响计划 |
| <a id="table-semantic-release-activation"></a>`semantic_release_activation`<br>[SEMANTIC-01](capabilities/definition-registry.md) | `(scope_id, activation_revision, valid_from)`，截止、发布引用、批准记录、可见起点、激活提交顺序 | 每个激活代次是一份完整时间表，代内有效区间不得重叠。按作用域、可见起点及代次降序定位当时可见的时间表，再按业务日检索 |
| <a id="table-semantic-plan"></a>`semantic_plan`<br>[SEMANTIC-06](capabilities/logical-plan.md) | `logical_plan_ref`，请求摘要、发布包、输出契约、候选、推导依据、计划组、共同范围摘要、分支标识、绑定状态与期限 | `(run_id, step_id, request_key)` 唯一。按 `query_ref` 和依赖版本反查。只存数据运行时的引用，不保存执行凭据 |

关系的“每笔支付至多匹配一个区域”是契约声明。真实客户归并历史和区划区间位于数据源。定义校验检查已声明的时点规则，执行后按原快照复核实际键和覆盖。仅定义表中的唯一索引不能证明源数据达标。
