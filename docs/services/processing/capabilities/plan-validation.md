# PROCESSING-01　样本契约与计划校验

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/processing.yaml)

## 计划里哪些变化必须由业务方确认？

从输入版本提取键、粒度、单位和保留集合，逐步推导字段可见性与行数关系。每个删除、展开和新增默认值的节点均绑定已核准理由。

只有语义、权限和成本约束都能保持时才允许合并下推。冻结前保存每步预期键与控制量，不能用执行结果反向定义这些约束。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 样本准备流程或任一加工入口提交 `InputManifest[]`、`OutputContract` 和 `TransformSpec`。`TransformSpec` 有两个来源，工具入参里的 `spec_ref` 指向已批准的变换说明，或由本次入参直接构成一次性说明 |
| 返回对象 | `ValidatedPlan` 固定粒度、依赖、受限表达式和检查点，再送数据运行时 |
| 可由配置改变的部分 | 主集合、目标粒度、输入角色、允许取用字段、空值与失败策略 |
| 核对记录 | [`processing_spec`](../data-model.md#table-processing-spec) · [`processing_step`](../data-model.md#table-processing-step) · [`processing_input`](../data-model.md#table-processing-input) |
| 协作模块 | [SEMANTIC-04 粒度与度量分解](../../semantic/capabilities/measure-planning.md) · [DATA-02 物理规划与编译](../../data/capabilities/query-planner.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 如何注册和激活配置

语义负责人确定哪些事件有效、按哪个时点归属、单位与去重范围。来源负责人提供输入契约、实际键和完整性证据。加工研发将这些规则绑定到受限操作和清晰的输出条件。质量负责人另行批准独立核验基准。下例用于复核认证店群日表，不与原数据集共用结果身份。

```yaml
spec_ref: stock_group_rebuild@1
metric_ref: stockout_rate@1
time_zone: Asia/Shanghai
population_ref: open_listed_store_sku@1
roles:
  population: {asset_contract: eligible_store_sku_day@1, retention: all}
  observation: {asset_contract: closed_stock_day@1, state: closed}
match:
  keys: [business_date, store_id, sku_id]
  kind: left
  cardinality: one_to_one
  unmatched: reject
  quantity: {field: available_qty, nullable: false, minimum: 0}
derive:
  formula_ref: zero_available_indicator@1
  output: is_stockout
  values: [0, 1]
aggregate:
  group_by: [business_date, store_group]
  empty_group: verified_zero
  population_ref: calendar_store_group@1
  proof_role: independent_population_closure
  measures:
    - {fn: sum, field: is_stockout, alias: stockout_pairs, unit: pair, null_policy: reject}
    - {fn: count_rows, alias: eligible_pairs, unit: pair}
controls:
  preserved_key_set: population
  unique_membership: store_group
  expected_scope_ref: pilot_stores@1
  comparison_ref: stock_group_control@1
```

`spec_ref` 标识稳定方法，是 `definition` 类引用，类别 `processing.spec`。四个算类工具都可以带它，服务端核对本次入参没有超出这份说明批准的步骤、键和检查项。不带 `spec_ref` 的一次性任务同样经过本模块，粒度、键、预期基数和可加性依据全部取自入参，内联表达式先登记为一次性定义再编入计划。运行时另绑实际输入、日期、快照和授权，不能把这次的 100 对当成下月固定分母。配置按[平台发布流程](../../../platform/capabilities/registry.md#registry)提交、冻结、复核、批准、激活与退役。登记校验分三步。先检查表达式、类型和引用是否可解析，再对固定快照回放正反例，最后核对旧版和新版的键、金额、未命中及排除差异。任何改变业务集合、时间含义或空值解释的修改都需要新版本及责任方确认。

<a id="boundary"></a>

### 哪些问题能在执行前发现

预检先把每个角色绑定到可见的精确版本。按业务日、可知截止、授权范围和快照逐项验证，不能按表名替换。例中 `independent_population_closure` 要解析到能证明两日全部试点门店范围的 `ctrl_store_sku_08`。仅证明城市组的清单，或同一业务日但在本次可知截止后才产生的修订，都不能作本次补零依据。绑定结果随输入清单保存。

计划能证明关联键包含业务日、门店和商品，也能拒绝未经批准的内关联。它无法据此断定当日实际在售的键都出现了。把每个业务日的左右键差集、重复键及组别唯一性编译为执行检查点，先验证再汇总。对账失败保留受限诊断，后续步骤不能复用本次输出。

## 步骤与资源上限

每次转换最多 64 个步骤，关联键最多 16 对，单次透视最多 256 个派生列。实际执行取声明、平台授权与剩余资源的可用交集。对关联先估计每键行数乘积和高频键规模，对宽表估计行数乘列数和字段宽度。预算不足时停止或返回可核准的替代粒度，禁止静默截断、抽样或缩短窗口。跨平台移动还有单独的地域、字段和字节限制。

## 验收方法

去掉 `business_date` 后，同一商品在两天的观测会互相匹配，预检拒绝。恢复完整键，再将 6 月 8 日县域的一条库存替换成同组另一条的重投。两日仍有 200 行，执行核对须发现 1 个缺键和 1 个重键，不能登记四行汇总。

**关联检查**　[P01](../acceptance.md#check-p01) · [P02](../acceptance.md#check-p02) · [P09](../acceptance.md#check-p09)
