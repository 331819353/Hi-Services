# RUL-06　试算、回放与差异报告

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/rule.yaml)

## 如何定位政策调整影响了谁？

冻结主体清单和事实批次，按照相同分片分别执行两版政策。以主体为键对齐原判定与新判定，统计迁入、迁出、保持和未知，保留首个不同条款。

变更事实和变更政策分两次对照。重放时禁用真实分发。校验所有分片均完成且每个主体只有一个去向后再发布汇总。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者 | 政策审核、受控审计、问题调查 |
| 输入 → 输出 | 固定样本、版本对或原判定 → `ValidationReport`、反例与差异记录 |
| 配置与边界 | 控制对照集合、证据版本、批次完整性、输出范围和保留期。试算不写正式资格或事件 |
| 核对记录 | [`rule_validation_report`](../data-model.md#table-rule-validation-report) · [`rule_evaluation`](../data-model.md#table-rule-evaluation) |
| 协作模块 | [RUL-02 版本解析](version-selection.md) · [CP08 评测与变更](../../../platform/capabilities/evaluation.md) |
| 主责入口 | [`rule.validate`](../contracts/README.md#validate) |

## 从逐条判定到影响人数

下表使用相同人群、同一事实包和业务时点。主动切换政策的试算必须保留候选和对照版本两个标签。

| 旧版结果 | 新版符合 | 新版不符合 | 新版未知 | 合计 |
| --- | ---: | ---: | ---: | ---: |
| 符合 | 2 | 0 | 0 | 2 |
| 不符合 | 2 | 3 | 0 | 5 |
| 未知 | 0 | 0 | 1 | 1 |
| 合计 | 4 | 3 | 1 | 8 |

若另有冲突或范围外记录，单列相应行列并核对总人数。影响分析同时报告“新增、流失、保持、未定”，保留各状态的稳定主体集合。只比较两列总数可能漏掉同等规模的流入和流出。批量执行只在全部计划分片返回、聚合键一致、成功和未定项可对账后出具完整统计。

## 验收方法

把领券冷却期从 30 天改为 7 天，逐人核实可领从 2 人增至 4 人，U08 仍为未知。多交一次分片不应增加总人数。

**关联检查**　[RUL-T01](../acceptance.md#check-rul-t01) · [RUL-T05](../acceptance.md#check-rul-t05) · [RUL-T06](../acceptance.md#check-rul-t06)
