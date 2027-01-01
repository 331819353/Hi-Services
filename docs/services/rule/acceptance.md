# 规则服务的建设与验收

[文档首页](../../README.md) / [全部服务](../README.md) / [规则服务](README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [契约 YAML](contracts/rule.yaml) · [版本追踪](../../roadmap/traceability.md#rule)

先以业务案例确定可交付结果，再用[工程检查](#acceptance)核对异常分支。表内的模块编号可回到各能力的处理步骤。跨服务行为另见[端到端业务验收](../../roadmap/acceptance.md)。

<a id="roadmap"></a>

## 分阶段建设与验收

| 阶段 | 责任与范围 | 进入下一步的依据 |
| --- | --- | --- |
| P0 依赖准备 | 业务负责人梳理定义与政策，数据工程师证明冷却历史范围，RDE 约定事实和版本契约 | 单靠语义与质量能力可完成基础取数，不依赖独立政策判定 |
| P1 试算与监控 | 首先支持政策读取、结构验证、候选匹配和最终判定，接入正式预警分级 | 两版差异可逐人解释，缺数不放行，回放不重复执行，监控等级可重算 |
| P2 决策与复盘 | 接入固定评分卡、跨域预算约束、长期修订历史和决策证据 | 每条约束能追到政策，执行前重新核验，评分与预测分开复核 |

### 设计验收样本

样本编号用 `RUL-S` 前缀，与模块编号 `RUL-01` 至 `RUL-06` 区分。

| 样本编号 | 主责模块 | 用例 | 应验证的结果 |
| --- | --- | --- | --- |
| RUL-S01 | [RUL-06](capabilities/replay.md) | 固定样本，30 天改 7 天 | 高价值人数均为 7。资格由 2 增至 4，新增 U01、U04，U08 保持未知 |
| RUL-S02 | [RUL-04](capabilities/evaluation.md) | 精度与边界 | U04 满 168 小时准入，U05 差 1 秒不准入，U06 满 720 小时两版都符合 |
| RUL-S03 | [RUL-04](capabilities/evaluation.md) | 硬排除覆盖 | U07 同时命中 R10 和 R40，正式结果拒绝，保留覆盖原因 |
| RUL-S04 | [RUL-04](capabilities/evaluation.md) | 冲突与未知 | 无裁决的互斥命中返回冲突。排除项缺失不得自动允许 |
| RUL-S05 | [RUL-03](capabilities/fact-binding.md) | 分区与身份问题 | 缺分区或批次主键系统性错配阻断整批。仅个体历史无法映射时保留未知，不能改为未领取 |
| RUL-S06 | [RUL-02](capabilities/version-selection.md) | 政策边界 | 7 月 14 日 23:59:59 选旧版，7 月 15 日零时选新版。未来发布的追溯修订不改变原回放 |
| RUL-S07 | [RUL-02](capabilities/version-selection.md) | 运行模式与并发 | 试算和重放均不能触发交付。并发领取在目标侧最多核销一次配额并记录最终结果 |
| RUL-S08 | [RUL-05](capabilities/scoring.md) | 预警判定 | 10% 变 8% 命中严重等级。分母 4,999 触发样本不足，零分母返回未知 |
| RUL-S09 | [RUL-05](capabilities/scoring.md) | 评分与预算 | 得分为 68。S 6 万、F 2 万的承压值为 854，低于 900，应拒绝 |
| RUL-S10 | [RUL-02](capabilities/version-selection.md) | 权限与回滚 | 受限调用者不能取得排除名单、草案或发布能力。回滚后原执行记录仍可审计 |

表内条件为设计示例。实际政策、生效机制、阈值和审批人须由相应业务方确认。上线验收需要再验证真实历史覆盖、并发控制和授权，不可将手算通过当成生产验收。

### 初始目标值

下列门槛是设计期的初始目标，**待 W00 产品需求校准和首批交付的现场条件确定后修订**。

| 度量 | 初始目标 | 适用阶段 |
| --- | --- | --- |
| 上表样本的判定与手算一致率 | 100% | P1、P2 |
| 同一规范化输入重复求值得到的 `evaluation_ref` 数 | 1 | P1 |
| 历史判定按原版本重放的一致率 | 100%，无法还原时必须明示差异 | P1 |
| 未知或冲突被输出为准入的次数 | 0 | P1 |
| 试算或重放触发对外动作的次数 | 0 | P1 |
| 单主体 `rule.evaluate` 的 p95 响应时间 | 不超过 1 秒 | P1 |
| 1 万主体批量判定的完成时间 | 不超过 10 分钟，超出同步期限时 2 秒内返回挂起结果 | P1 |
| 政策撤销到新正式请求被拒绝的时间 | 不超过 1 分钟 | P1 |

<a id="acceptance"></a>

## 研发验收清单

| 编号 | 输入或故障 | 通过依据 |
| --- | --- | --- |
| <a id="check-rul-t01"></a>RUL-T01<br>[RUL-04](capabilities/evaluation.md) · [RUL-06](capabilities/replay.md) | 同一份领券事实分别输入 30 天、7 天政策 | 高价值均 7 人。资格 2 人变 4 人，U08 保持未知。U07 同时命中禁发与候选准入，最终拒绝 |
| <a id="check-rul-t02"></a>RUL-T02<br>[RUL-01](capabilities/compiler.md) · [RUL-04](capabilities/evaluation.md) | 缺货率由 4% 到 8%，另试 6% 到 8%、3% 到 7% | 只有首组同时通过比率和百分点门槛。5% 到 8% 恰达双边界也要预警 |
| <a id="check-rul-t03"></a>RUL-T03<br>[RUL-03](capabilities/fact-binding.md) · [RUL-05](capabilities/scoring.md) | 任一期分母改为 99、0，另试缺一整店的库存记录 | 前两者分别为样本不足、未知。缺记录时先质量阻断，不能进入 Z03 |
| <a id="check-rul-t04"></a>RUL-T04<br>[RUL-04](capabilities/evaluation.md) | 外部宿主提交正式模式、虚假主体或多余授权字段 | 多余字段在 Schema 层拒绝。即使模式格式合法，服务端仍拒绝无权正式判定 |
| <a id="check-rul-t05"></a>RUL-T05<br>[RUL-06](capabilities/replay.md) | 对照批次遗漏一片，随后重复完成另一片 | 不发布错误变化矩阵。已完成分片不重复计数，补齐后主体数量和去向守恒 |
| <a id="check-rul-t06"></a>RUL-T06<br>[RUL-01](capabilities/compiler.md) · [RUL-02](capabilities/version-selection.md) · [RUL-06](capabilities/replay.md) | 并发发布两个相同区间版本，再撤销胜出版本 | 相同日历修订只提交一次。新正式请求不能沿用撤销内容，历史回放不触发投递 |
| <a id="check-rul-t07"></a>RUL-T07<br>[RUL-05](capabilities/scoring.md) | 评分卡分项为 80、50，另一组缺资金分项 | 第一组总分 68。第二组不重新分配权重。预算单独核验，不由评分代替 |
| <a id="check-rul-t08"></a>RUL-T08<br>[RUL-03](capabilities/fact-binding.md) | 既无事实引用也无内联绑定，两者同时提供，同时提供单主体和主体集合，或状态未知却返回准入 | 四种报文均违反契约。复购券原始单客报文仍可用。合法的内联绑定登记事实包并返回 `facts_ref`，重复提交返回同一引用 |
| <a id="check-rul-t09"></a>RUL-T09<br>[RUL-02](capabilities/version-selection.md) | 同一主体换入新事实，账本已有旧批次 | 规范化输入摘要不同，生成新判定并保留前后依据，旧判定不被覆盖。托管步骤沿用原步骤键却换了内容时，平台以 `IDEMPOTENCY_CONFLICT` 拒绝 |

建议先完成编译、绑定和单项判定，再支持固定样本批次与历史对照，最后接入评分和预算约束。业务人员审核准入反例，平台团队验证跨租户、版本切换和恢复，RDE 负责规则与[监控](../monitoring/architecture.md#flow)、[交付](../action/architecture.md#flow)的契约联调，并验证规则不回调监控、事实包无回指。
