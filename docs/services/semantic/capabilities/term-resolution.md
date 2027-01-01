# SEMANTIC-02　术语检索与角色解析

[文档首页](../../../README.md) / [全部服务](../../README.md) / [语义服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/semantic.yaml)

## “华东新客”应该按什么地区解释？

先按权限、业务域、语言、生效日期检索别名。把“华东”拆为标准地区成员与地区角色两个独立判断，命中成员不代表位置角色已确定。

返回可见候选、匹配依据和仍需确认的字段。缺角色或存在同等有效的定义时保留歧义，不能自动选最高分候选继续取数。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | 取数或知识查询传入 `TermRequest`，包含用户用语、业务域、角色、日期及用途 |
| 返回值和职责 | `Resolution` 列出可见候选、匹配依据、标准成员码、角色和澄清项 |
| 必须停止的情况 | 不可消除的歧义保留候选，不得取排序第一项出计划 |
| 核对记录 | [`semantic_term`](../data-model.md#table-semantic-term) · [`semantic_object`](../data-model.md#table-semantic-object) |
| 协作模块 | [SEMANTIC-01 定义目录与发布](definition-registry.md) · [SEMANTIC-03 关系与时点推导](inference.md) |
| 主责入口 | [`semantic.search_metrics`](../contracts/README.md#search_metrics) · [`semantic.resolve_dimension`](../contracts/README.md#resolve_dimension) · [`semantic.resolve_entity`](../contracts/README.md#resolve_entity) |

## 术语已命中时如何决定下一步

以“查华东新客支付金额”为例，保存请求原词、候选定义版本、匹配来源、已确认的角色及待确认问题。候选只来自本次用途允许访问的定义。字段别名可以帮助查找，不能决定首购范围。

| 当前可确认的信息 | 处理 | 交给下一步的内容 |
| --- | --- | --- |
| 用户给了指标 ID 和生效日期 | 直接核验版本、适用域和可用维度 | 指标引用、可选角色，不再做模糊匹配 |
| “华东”存在多个角色 | 列出获准的收货地、注册地等选项，询问业务含义 | 仅保留候选，不生成 `query_ref` |
| 确认收货大区和全企业首付 | 核对交易时点的地区角色与首付观察范围 | 标准成员、角色和时点约束，供关系推导与粒度检查使用 |
| 同一词在当前授权下没有候选 | 返回可调整的业务域或日期，记录内部拒绝依据 | 不泄露隐藏定义名称、候选数量或物理表 |

<a id="boundary"></a>

**把解析结果交给过滤器**　`semantic.search_metrics` 返回候选列表，是否需要继续问业务方由 Skill 判断。维度和实体解析才有 `RESOLVED` 与 `NEEDS_CLARIFICATION` 状态。后者只列可披露且会改变业务含义的选项。同一标准角色的两个别名归并后只算一个选项。授权后只剩一种角色仍不代表用户已选它。缺证据时由 Skill 先请业务方明确所指角色，不借隐藏候选构造选项。

`semantic.resolve_dimension` 同时服务按维度分组和按成员过滤。仅要求分组时，已解析的维度、角色和路径即可继续。请求带 `member` 时，宿主必须将请求和响应成对校验，要求同一发布包、同一角色、唯一标准 `member_code` 及完整业务日期覆盖。`RESOLVED` 响应必填 `member_code`。请求带 `member` 时它是唯一的标准成员码，请求只要求分组时它是 `null`。无法确定成员时不得返回 `RESOLVED`。请求带了成员而响应的 `member_code` 为 `null`，按契约异常停止，不能省略过滤条件。若指定成员在有效范围内确无匹配，返回 `DEFINITION_UNAVAILABLE`，对无权对象不披露额外信息。

单次解析只接受一个 `business_date`。跨月请求按已批准的成员有效期分段核实，不能把 6 月 8 日的解析结果直接套用两个月。若期间标准码改变，须有已登记的等价映射，或分段查询并明确口径差异。更换主体、用途、定义版本或业务时点后，重新验证已选择的角色及成员。即使文字相同，也不能将另一项目的澄清结果直接带入。

## 验收方法

同名地区同时适用于注册地、收货地。用户只确认成员时仍需澄清。选定收货地后，应只将该角色对应的关系交给路径推导。

模拟用户已指定“支付时收货大区为华东”，响应只含 `ship_region_at_pay@2` 与路径，`member_code` 为 `null` 或缺失，没有 `EAST`。本次不得调用 `semantic.generate_query`，否则会误把华南 P06 加入华东金额。改成“按收货大区分组”后，不要求指定成员。

**关联检查**　[S02](../acceptance.md#check-s02) · [S03](../acceptance.md#check-s03)
