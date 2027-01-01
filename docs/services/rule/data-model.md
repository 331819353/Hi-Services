# 规则服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [规则服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/rule.yaml)

<a id="model"></a>

## 政策与事实模型

### 统一对象

| 对象 | 标识或内容 | 核心约束 |
| --- | --- | --- |
| 政策定义 | 策略 ID、用途、业务负责人、租户、适用对象、冲突策略 | 一个用途有明确的最终裁决方，多个政策必须先定义组合方式 |
| 政策版本 `rule_ref` | 版本、适用场景、业务生效区间、发布时间、规则条目、输入契约、输出枚举、审批及变更说明 | 引用锁定不可变内容，允许新版本替代，保留历史。内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本域，生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 读自 CP01 |
| 条款 | 稳定条款 ID、条件、结果、优先级、例外、理由码 | 引用字段和表达式类型，禁止依赖文件行序或字符串排序 |
| 事实包 `facts_ref` | 主体、业务时点、口径版本、数据或分析引用、实际快照、事实值或受控列、覆盖状态、质量记录、用途 | **主人是规则服务 RUL-03**。由内联 `fact_bindings` 登记，内容不可改，补证生成新版本。每个事实能追溯到来源，保留未知及其原因，按用途最小化。事实值仍由原生产者计算和保存，事实包只存引用、投影和核验结论 |
| 判定 `evaluation_ref` | 场景、主体、业务时间、执行时间、政策、事实、求值器版本、模式、命中与被覆盖条款、输出和限制 | 正式判定与试算、重放分别保存，不许可把结果改标为正式 |
| 验证报告 | 候选与对照版本、样本清单、结构检查、差异矩阵、反例、复核人 | 不具有发布或执行效力 |
| 评分结果 | 评分卡、输入特征版本、分项、映射、权重、精度、总分和限制 | 固定政策分值与预测模型估计分开登记 |
| 约束集 `constraint_set_ref` | 政策版本、事实包、变量、单位、上下界、步长、联合约束、适用环境、条款来源 | **规则服务是唯一产出方**。决策服务只把它投影为求解器形式，不另建约束。约束集不含余量数值 |

<a id="storage"></a>

## 领域记录、唯一性和事务

下文所有逻辑键均以 `tenant_id` 为首列。标识指向精确内容，一条业务标识可对应多份历史版本。跨服务引用保存稳定 ID 和必要的完整性摘要，受限原始数据由原生产者管理。

| 记录 | 逻辑主键 | 唯一约束与关键索引 | 写入时机 |
| --- | --- | --- | --- |
| <a id="table-rule-version"></a>`rule_version` 政策版本<br>[RUL-01](capabilities/compiler.md) · [RUL-02](capabilities/version-selection.md) · [RUL-05](capabilities/scoring.md) | 政策 ID、版本号 | `rule_ref` 唯一。按场景、负责人和输入契约检索 | 编译成功后登记来源摘要与编译版本。内容不可覆盖 |
| <a id="table-rule-calendar"></a>`rule_calendar` 生效日历<br>[RUL-02](capabilities/version-selection.md) | 政策 ID、裁决用途、日历修订、标准化作用域、区间序号 | 按作用域、可知时间、业务区间查找。相同裁决层级的当前有效区间不得重叠 | 发布、撤销、追溯更正均追加修订，保留旧日历 |
| <a id="table-rule-fact-binding"></a>`rule_fact_binding` 事实绑定<br>[RUL-01](capabilities/compiler.md) · [RUL-03](capabilities/fact-binding.md) | 绑定 ID | 事实包版本、输入契约、主体范围、分析时点及授权范围摘要可定位同一绑定 | 通过来源核验后保存投影、别名、单位和依赖清单。复用前重新鉴权 |
| <a id="table-rule-fact-package"></a>`rule_fact_package` 事实包<br>[RUL-03](capabilities/fact-binding.md) | `facts_ref` | 规范化绑定摘要、用途和授权范围唯一，相同内容返回原引用。按来源引用建反向索引，供失效传播 | 内联 `fact_bindings` 通过逐项鉴权和质量许可后登记。保存来源类别与引用、角色、字段、快照、质量记录、覆盖状态和有效期。来源失效时标记不可复用并发布 `rule.evaluation.invalidated` |
| <a id="table-rule-constraint-set"></a>`rule_constraint_set` 约束集<br>[RUL-05](capabilities/scoring.md) | `constraint_set_ref` | 政策版本、事实包和场景唯一。按 `rule_ref` 反查 | `rule.evaluate` 返回 `CONSTRAINTS` 时登记。每项有 `constraint_id`、条款、比较运算、阈值、单位、依赖变量和适用环境。金额阈值用最小货币单位整数并带币种 |
| <a id="table-rule-evaluation"></a>`rule_evaluation` 判定批次<br>[RUL-03](capabilities/fact-binding.md) · [RUL-04](capabilities/evaluation.md) · [RUL-06](capabilities/replay.md) | `evaluation_ref` | 规范化输入摘要、调用方授权域、模式和评估分支唯一。托管步骤另存步骤键，同键异摘要由平台按 `IDEMPOTENCY_CONFLICT` 拒绝 | 接受请求时登记，分片全部齐备后一次发布结果清单 |
| <a id="table-rule-evaluation-item"></a>`rule_evaluation_item` 判定明细<br>[RUL-04](capabilities/evaluation.md) · [RUL-05](capabilities/scoring.md) | 判定批次、场景、标准主体键 | 同一批次每个对象最多一条权威结果。按状态和理由码聚合 | 分片暂存结果与证据，正式可读性由批次提交状态控制。评分明细以 `score_ref` 唯一定位原始分项及未舍入总分 |
| <a id="table-rule-validation-report"></a>`rule_validation_report` 验证记录<br>[RUL-06](capabilities/replay.md) | 验证 ID | 按政策对、样本版本、校验集和时间检索 | 保留校验范围、状态和诊断。完整对照才冻结差异矩阵，未完成记录不发放矩阵引用 |

### 三个必须守住的提交边界

1. **发布**　按逻辑政策与裁决用途串行校验共用日历修订，校验范围含可能相交的作用域及其成员版本。核实精确审批、区间、跨层覆盖关系和依赖仍有效后，在同一提交中写入新日历、当前指针和待通知变更。并发发布只能有一个命中原修订，另一个重新比较差异。发布事件由平台转发。
2. **求值**　先登记输入与可重试身份，再处理固定分片。分片可独立重试，提交时校验执行权、主体集合、重复键、版本摘要和行数。公开工具和内部接口都按规范化输入摘要去重，摘要相同返回原判定，摘要不同生成新判定并保留旧判定。多版本试算的对照与候选分支各有自己的判定。
3. **读取**　批次未完整提交时只向获准的排错人员开放缺口。授权撤销、政策停用或证据失效时先停止正式复用，保留允许留存的历史记录。原判定可作为审计证据，重新执行资格仍需最新核验。

### 定义类引用的发现

政策版本和评分卡版本都保存在 `rule_version`，在 CP01 登记的类别分别是 `rule.policy` 和 `rule.scorecard`。调用方用 `platform.list_refs` 按类别发现获准版本。事实包和约束集是 `result` 类引用，只由本服务的工具产生，不经发布流程。
