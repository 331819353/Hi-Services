# SEMANTIC-06　逻辑计划与解释

[文档首页](../../../README.md) / [全部服务](../../README.md) / [语义服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/semantic.yaml)

## 逻辑计划在什么位置交给数据服务？

先区分指标请求与已登记明细模板，校验窗口和过滤角色。将路径证明、聚合顺序、候选约束和输出粒度组成有类型的计划。

只在物理绑定成功后交付计划引用。更换日期、来源要求或口径须重新解析。对外解释可用范围与限制，隐藏未获准的物理信息。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | 业务工具传入 `MetricRequest` 或 `TemplateRequest`，调用数据服务受控规划接口 |
| 返回值和职责 | `LogicalPlan` 明确类型化节点、参数、输出与约束。接收物理规划结果，返回 `QueryReceipt` 及可披露的依据 |
| 必须停止的情况 | 绑定失败、输入变更或预约过期，不能拿旧计划执行新条件 |
| 核对记录 | [`semantic_plan`](../data-model.md#table-semantic-plan) · [`semantic_release`](../data-model.md#table-semantic-release) |
| 协作模块 | [SEMANTIC-05 映射匹配](mapping.md) · [DATA-02 物理规划与编译](../../data/capabilities/query-planner.md) |
| 主责入口 | [`semantic.generate_query`](../contracts/README.md#generate_query) |

## 计划的幂等、失效与性能

同一请求按 `run_id`、`step_id` 与固定请求键定位记录，另比对发布包与规范参数。重新提交同一参数时先找回原绑定状态。提交响应丢失从数据运行时按逻辑计划身份核实，不能让重复绑定生成互相漂移的计划组。业务问题切换版本、快照或用途时，新建受审步骤并保留差异。计划过期只能按当前授权重新规划，不能延长原快照许可。

目录分页上限 50 条，指标与分组数量、过滤值个数按[工具契约](../contracts/semantic.yaml)限制。路径扩展深度和候选数由获准规划预算约束，测试可取深度 6、候选 32。超过上限返回范围不足或成本错误，不能把未搜索完解释为“没有可行路径”。缓存键至少绑定租户、域、可见范围、用途、策略、发布、日期与参数。仅共享已批准定义和可行性证明，读取真实数据仍需快照、权限与质量复核。

## 验收方法

把两个离散周一误改成一个连续八日窗口。即使起止日一样也不得沿用原计划。核对重新绑定后的参数摘要与原版不同。

**关联检查**　[S03](../acceptance.md#check-s03) · [S04](../acceptance.md#check-s04) · [S07](../acceptance.md#check-s07)
