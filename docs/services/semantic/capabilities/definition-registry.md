# SEMANTIC-01　定义目录与发布

[文档首页](../../../README.md) / [全部服务](../../README.md) / [语义服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/semantic.yaml)

## 如何避免发布半套口径？

把指标、别名、关系、公式、日历和映射归入同一候选清单，校验依赖闭合、循环与审批范围。记录业务生效和系统可知两个时间。

以预期激活代次切换绑定，缓存键带发布版本。未切换成功的草稿不可参与检索。撤销时先阻止新绑定，再对引用原版的任务逐一核实。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | 指标管理流程提交 `ReleaseDraft`，其他模块按 `ReleaseRef` 读取 |
| 返回值和职责 | `ReleaseManifest` 固定对象、术语、公式、关系、映射、日历与依赖的精确版本 |
| 必须停止的情况 | 依赖缺失、循环引用、有效期冲突或未通过审批 |
| 核对记录 | [`semantic_object`](../data-model.md#table-semantic-object) · [`semantic_release_item`](../data-model.md#table-semantic-release-item) · [`semantic_release_activation`](../data-model.md#table-semantic-release-activation) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [SEMANTIC-06 逻辑计划与解释](logical-plan.md) |
| 主责入口 | [`semantic.get_metric_definition`](../contracts/README.md#get_metric_definition) |

<a id="release"></a>

## 模型资产、发布与版本管理

### 设计时维护什么

| 资产 | 建议保存的字段 | 主要维护人 |
| --- | --- | --- |
| 业务域和术语 | 稳定 ID、父域、负责人、别名、排除含义、示例、可见范围 | 业务负责人、分析师 |
| 实体、事件和关系 | 身份键、属性类型、角色、关系端点、基数、业务时间、有效期、约束 | 业务建模人员、数据工程师 |
| 事实、维度和指标 | 粒度、度量、去重键、过滤、公式、可加性、维度角色、单位、分母策略、主责域、适用主题 | 指标负责人 |
| 推理规则 | 规则引用、输入类型、前提、结果、冲突处理、解释模板、反例 | 企业分析师、FDE |
| 映射与来源契约 | 逻辑引用、源结构版本、键、表达式、固定过滤、聚合能力、授权要求、水位要求、血缘 | 数仓工程师 |
| 发布清单 | 精确依赖版本、业务生效区间、发布时间、审核记录、变更说明、基准样例、上个稳定版本 | 语义服务维护人 |

建议先把定义存入受版本控制的目录，通过校验后发布不可变版本。运行时加载索引和受控表达式，禁止把任意文本当作 SQL。下面节选一个发布包，示范四个模型如何通过引用对齐。`@1` 表示某项资产的版本，发布包可同时固定多个不同版本的资产。

```yaml
release: retail@2026.05.1
published_at: "2026-04-30T16:00:00+08:00"
effective_from: "2026-05-01T00:00:00+08:00"
time_zone: Asia/Shanghai
ontology:
  fact_event: payment_succeeded@1
  key: payment_id
  payer_role: payer_customer@2
  identity_policy: unified_customer@2
  predicate: valid_payment@1
analytical:
  metric_ref: new_paid_amount@1
  owner_domain: trade.payment
  topics: [growth, channel_operations]
  base_metric: paid_amount@1
  where: is_new_in_paid_month@1
  time_role: paid_at
  unit: CNY
  dimensions: [paid_month@1, ship_region_at_pay@2, order_channel@1]
inference:
  id: is_new_in_paid_month@1
  requires: [valid_payment@1, unified_customer@2, global_first_paid_month@1]
  expression:
    op: eq
    left: {field: global_first_paid_month}
    right: {field: paid_month}
  unknown: block
mapping:
  id: customer_day@3
  source: dws_customer_pay_day
  grain: [payer_customer_id, paid_day, ship_region_at_pay, order_channel]
  prefiltered_by: valid_payment@1
  first_month_ref: global_first_paid_month@1
  amount_column: paid_minor
  storage_unit: minor_unit
  currency: CNY
  distinct_key: payer_customer_id
  supports: [new_paid_amount@1, new_paying_customer_count@1]
```

清单只节选了金额指标，人数、维度及 `global_first_paid_month@1` 等被引用资产需要在同一发布包中可解析。`expression` 是受限的类型化表达式，不能执行自由文本。逻辑键 `payer_customer_id` 在明细样例中绑定 `payer_id`。若只是局部账号且未统一身份，不满足去重条件。分析师维护首付月的含义，数仓工程师负责证明首付月列符合该含义。业务生效期限制哪个版本可用于报告，计算首付所依赖的历史可以早于发布包生效日。

### 发布、回算和审计

1. **提交与评审**　收集正反例及可核对的基准结果。业务负责人批准口径，数据负责人确认物理来源和权限，FDE 用领域包工具链校验依赖无环、类型匹配、关系基数、映射粒度和兼容性。示例领域包的定义由 RDE 按同一流程提交。
2. **对照验证**　固定数据截止时刻、身份快照和区划版本，对获准的明细、汇总、月报进行对账。金额按分、人数按整数比较。差异未解释前不把候选表标为等价来源。
3. **发布与锁定**　校验通过后整体发布，防止新指标引用尚未生效的映射。运行开始时绑定发布包、工具契约和 Skill 版本，计划同时记录参数、来源版本、可用期限及执行限制。执行时另存实际 `snapshot_ref`。同一截止时间本身不能保证两个来源属于同一批次。
4. **处理变更**　假设 7 月启用“仅首笔支付”口径。并存的新概念应另建指标 ID。替换既有口径时发布新版本并标明生效日。跨期比较须明确用同版回算或分段展示，无法回算时不输出同口径环比。
5. **补数与回滚**　迟到的 4 月支付可能把 6 月新客改为老客。依赖索引要从首付标签追到受影响的月份、指标、缓存和报告。新快照重算，旧报告保留原证据和修订说明。回滚发布指针不会自动撤销已发送报告。

复现已发布报告时，按原报告固定的定义、审批、映射和快照查证。用新定义重算历史时，需有可回算范围、变更原因与责任人确认，并保留原版。发布包尚未在原报告时点发布，或无法还原当时可见的资料时，新结果只能标记为事后回算。

缓存键至少区分租户、主体可见范围、使用目的、授权版本、发布包、查询参数和来源快照。每次读取仍需鉴权。源快照过期时说明只能核对定义和当时结果，无法承诺完全重放。正式发布、回滚、修改映射走受控管理流程，面向分析 Agent 的只读工具不提供写入口。

## 变更与并发

状态分两段，各有一个主人。语义服务拥有内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED`。[CP01](../../../platform/capabilities/registry.md#registry) 拥有生效状态 `ACTIVE`、`RETIRED`、`REVOKED`，工具返回的生效状态读自 CP01。退回时创建修订草案，已提交的审查版本继续保留。紧急撤销使用 `REVOKED`。状态转换以批准的发布包为界，不允许只激活公式而遗漏配套映射。每条迁移的触发入口见[状态与迁移入口](../data-model.md#states)，人工操作经[管理接口](../contracts/README.md#admin)完成。

1. 业务建模人员在独立草案上编辑。提交带上读取时的修订号。若已被他人更新，返回差异并重新评审，不能用整包覆盖并发变更。
2. 评审冻结草案，生成依赖闭包、单元与粒度校验、有效期检查、正反例回放和获准来源的等价证明。复核对象或摘要改变后原批准不适用。物理来源契约由数据负责人提供，业务负责人确认含义及历史回算范围。
3. 激活时在同一事务内比较当前发布指针，写入新激活区间、完整条目清单和变更通知。只有全部条目可解析才向 CP01 登记新的激活代次。变更通知即事件 `semantic.definition.changed`，经本域 Outbox 与激活记录同事务写入，载荷列出作用域、激活代次、变更类型和受影响的对象版本。数据服务据此使引用旧版本的查询计划失效。通知按发布与修订号去重，检索索引尚未就绪时读取同版目录或明确暂不可用。
4. 在途查询固定原发布包并受撤销与现行权限约束。回滚通过新的激活记录指向已批准旧包，不删除新版审计。模型定义有误时暂停受影响计划和下游使用，重新校验后发布新版本。

**区分三个时间。** 事件时间决定支付归属和关系生效，信息截止限制当时能看到的事实与关系，发布时点限制当时可采用的定义。重放旧报告固定三个条件和实际快照。以新口径回算历史必须有准许覆盖该期间的依据，跨版本窗口不能自动拼接。

<a id="boundary"></a>

### 生效日期和可知截止不一致时选哪一版

每次激活保存该作用域的完整生效区间表及可见起点。旧区间表仍可按原代次读取。按逻辑指标查定义时，先取本次允许查看的最后一代已提交区间表，再按业务日命中唯一一个左闭右开区间。普通查询以运行固定的发布记录为准，原样重放以原报告保存的代次为准。回算历史时可以保留原事实截止而使用新批准的定义。当前代次有空档就报告 `DEFINITION_UNAVAILABLE`，不能回退到更早一代补空档。出现重叠则拒绝激活。两次激活恰在同一时间戳时，以提交代次和该次读取固定的可见上界确定顺序。

指定精确 `metric_ref` 时只核对该版本。若同时传入业务日，应核对它在该日的适用性，冲突时返回 `DEFINITION_VERSION_MISMATCH`，不改选同名指标。查询历史定义供解释与准许该版本参与新计算分别判断。被撤销版本在审计权限内仍可解释，不因回放历史而恢复生产资格。历史验证由受控上下文固定可知截止和当时发布清单，不能用调用者传入的事实截止替代发布记录。

<a id="erasure"></a>

## 删除与撤回的本域执行

删除与撤回由平台治理流程受理，本服务不自行受理。SEMANTIC-01 实现本域的 `ApplyErasure`，入口是事件 `platform.erasure.requested`，按 `erasure_ref` 与目标对象幂等，重复到达返回原处置结果。

| 事项 | 约定 |
| --- | --- |
| 删什么 | SEMANTIC-06 的逻辑计划及其参数值、SEMANTIC-02 术语与别名中涉及目标对象的条目、定义草稿里的示例值。先停读，再清理 |
| 保留什么 | 发布包清单、激活记录和已发布定义的不可变内容。已发布定义不因删除请求改写，确需撤销时仍走管理接口 `RevokeRelease`，由 CP01 改变生效状态 |
| 怎样回报 | 逐项向 CP06 的[处置项](../../../platform/capabilities/lineage.md#erasure)回报 `DONE`、`RETAINED` 或 `PENDING`。`RETAINED` 给出合法保留依据与隔离方式，`PENDING` 给出预计完成时间。处置事实经 `AppendAudit` 留证 |
| 下游派生 | 逻辑计划对应的 `query_ref` 由数据服务处置。只有发生撤销时才发布 `semantic.definition.changed`，删除本身不新增事件。跨域的派生对象由 CP06 沿依赖边展开处置项，本模块不直接通知下游服务 |

## 验收方法

两名维护者同时以同一前版发布不同定义，只有一套清单可生效。读取同一个发布包中的指标和映射，不允许出现新公式配旧输入列。

假设 7 月 9 日批准一份自 6 月 1 日起追溯生效的修订。7 月 8 日已发布的复盘重放仍取原版，7 月 10 日授权回算才可取修订版。若同一张跨月图要求 5 月和 6 月同口径，但修订未获准回算 5 月，不生成同版环比。

**关联检查**　[S01](../acceptance.md#check-s01) · [S06](../acceptance.md#check-s06)
