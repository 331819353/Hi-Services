# 监控服务的建设与验收

[文档首页](../../README.md) / [全部服务](../README.md) / [监控服务](README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [契约 YAML](contracts/monitoring.yaml) · [版本追踪](../../roadmap/traceability.md#monitoring)

先以业务案例确定可交付结果，再用[工程检查](#acceptance)核对异常分支。表内的模块编号可回到各能力的处理步骤。跨服务行为另见[端到端业务验收](../../roadmap/acceptance.md)。

<a id="roadmap"></a>

## 分阶段建设与验收

| 阶段 | 业务与工程范围 | 验收门槛 |
| --- | --- | --- |
| P0 准备 | 从按需分析整理口径、历史快照、质量证据、正常与异常标注、责任人和业务日历 | 两期变化可以独立重算，明确哪些数据缺口会阻断，不依赖常驻监控 |
| P1 日监控 | 先做隔离回放，再做不外发的正式观察，最后在一个经授权的渠道开放订阅 | 6 个 P1 工具、两个 Skill、审批、停用、来源告警与恢复链路可核验 |
| P2 长期变化 | 加入变化点、基线更新审查、跨周期复盘和策略比较 | 候选变化有持续性证据，异常日不会污染训练基线，历史结论可按版本解释 |

### 设计用例

样本编号用 `MON-S` 前缀，与模块编号 `MON-01` 至 `MON-06` 区分。

| 样本编号 | 主责模块 | 用例 | 验收预期 |
| --- | --- | --- | --- |
| MON-S01 | [MON-02](capabilities/observation.md) | 08:20 缺 B、08:45 补齐 | 先产生数据问题，后得到一次有效 `CRITICAL`。全站从未发布为 6% |
| MON-S02 | [MON-03](capabilities/detection.md) | 分母与单位 | 4,999 为样本不足，0 为未知。−2 个百分点触发严重，−20% 不直接送入百分点阈值 |
| MON-S03 | [MON-04](capabilities/incident.md) | 重复和并发 | 同一窗口重复处理、多个消费者同时读取，只创建一个开启事件。重试不增加正常窗口数 |
| MON-S04 | [MON-05](capabilities/subscription.md) | 延迟与乱序 | 晚到旧快照不覆盖新版。撤销先被消费时，迟到的开启消息不再发送 |
| MON-S05 | [MON-04](capabilities/incident.md) | 跨日恢复 | 9.6%、9.7% 对各自 10% 基期可恢复。插入受阻窗口后须重新核对连续性 |
| MON-S06 | [MON-06](capabilities/corrections.md) | 补数与更正 | 830 人降级，980 人推翻唯一异常，基期 900 人也会触发重算。留存原回执 |
| MON-S07 | [MON-04](capabilities/incident.md) | 确认与抑制 | 已送达仍可能无人接手，确认超时按策略升级。静默期间继续观察，恢复时不批量补发 |
| MON-S08 | [MON-01](capabilities/window.md) | 版本切换与停用 | 同一业务窗只有一个正式责任版本。撤销订阅或停用后新通知为零，在途继续对账 |
| MON-S09 | [MON-03](capabilities/detection.md) | 算法限制 | 仅两个日期不出历史显著性，八点样例偏差约 −8.99。零尺度和不够长的后段返回限制 |
| MON-S10 | [MON-06](capabilities/corrections.md) | 回放与越权 | 试算、审计回放、未获准配置写入及仅询问建议时，外部动作均为零 |

### 如何衡量试点效果

按总架构至少准备 10 个已标注业务异常、10 个正常窗口和 5 个数据延迟案例。事先固定标注、业务对象、容许检测时差与事故合并规则。在独立评估集上先按稳定事故标识合并开启、升级与提醒，再按业务对象和时间范围一对一匹配标注事故与检测事故。精确率为匹配数除以已核实的检测事故数，召回率为匹配数除以已标注的事故数。分母为零时记为不可计算，未核实数量及原因另列。

例如 10 起已标注异常中检出 8 起，另有 2 起核实为误报，假设其余窗口均完成核验，精确率和召回率均为 80%。同一事故多提醒 3 次不改变本次检出数。另报资料不全的比例、数据问题误触发经营告警数、重复通知数和未经授权外发数。

分别记录从窗口结束到来源齐备、从齐备到发现、从发现到接手、从批准到确认送达的耗时。仍未接手、尚未恢复或回执未知的事故单列数量和持续时间。下表是设计期的初始目标。上线前由业务方根据漏报代价、值班负担和观测周期确定可接受的阈值，不能把以上算例当作真实运行指标。

### 初始目标值

下列门槛是设计期的初始目标，**待 W00 产品需求校准和首批交付的现场条件确定后修订**。

| 度量 | 初始目标 | 适用阶段 |
| --- | --- | --- |
| 已标注业务异常的召回率 | 不低于 80% | P1 |
| 开启事故的精确率 | 不低于 80% | P1 |
| 数据延迟被误报为经营告警的次数 | 0 | P1 |
| 同一事故同一事件的重复通知数 | 0 | P1 |
| 未经授权或停用后的外发次数 | 0 | P1 |
| 来源齐备到完成判定的时间 | p95 不超过 10 分钟 | P1 |
| `monitoring.get_metric_status` 与 `monitoring.get_alerts` 的响应时间 | p95 不超过 1 秒 | P1 |
| 按 `as_of` 查询历史状态的可重现率 | 100%，归档到期时明确不可重现 | P1 |
| 严重事故在确认期限内被接手的比例 | 不低于 90%，仅作观察指标 | P1 |

<a id="acceptance"></a>

## 研发验收

| 编号 | 场景 | 预期 |
| --- | --- | --- |
| <a id="check-mon-t01"></a>MON-T01<br>[MON-01](capabilities/window.md) · [MON-02](capabilities/observation.md) · [MON-04](capabilities/incident.md) | 两个授权任务同时重跑 6 月 8 日支付转化率，首批缺 B | 只形成一次数据延迟事故，补齐后 10% 到 8% 单独开启一次严重事故 |
| <a id="check-mon-t02"></a>MON-T02<br>[MON-03](capabilities/detection.md) · [MON-05](capabilities/subscription.md) | 使用试点店群配置，按 4/100 到 8/100 计算，重复投递开启事件三次 | 仅一个 `WARNING` 事故和一个获准工单候选。独立批准后最多对应一个目标工单 |
| <a id="check-mon-t03"></a>MON-T03<br>[MON-02](capabilities/observation.md) | 只有库存为零、库存字段为空、应到行缺失、库存为负 | 只有完整且值为零的组合计入缺货。其他情况阻断相关窗口，不能用零填充 |
| <a id="check-mon-t04"></a>MON-T04<br>[MON-04](capabilities/incident.md) | 连续输入严重、正常、缺数、正常、正常 | 最后一个窗口才恢复。相同正常窗多次重试不提前恢复 |
| <a id="check-mon-t05"></a>MON-T05<br>[MON-05](capabilities/subscription.md) · [MON-06](capabilities/corrections.md) | 先收到撤销，再收到迟到的开启消息 | 阻止过时事件外发。原操作未查明时保持对账，不能重建动作 |
| <a id="check-mon-t06"></a>MON-T06<br>[MON-01](capabilities/window.md) · [MON-05](capabilities/subscription.md) | 先启动观察，再加订阅，排队期间撤销订阅 | 观测仍进行，未发动作停止。停用监控后已提交操作继续核实 |
| <a id="check-mon-t07"></a>MON-T07<br>[MON-03](capabilities/detection.md) | 8 个历史点的偏离示例、常数序列、16 日分段样例、最短两段均为 7 天却只有 8 天历史 | 得分约 −8.99、无有效尺度、第 9 天候选、历史不足。若当期恰在下界，按 `ABS_GE` 输出 `LOW` |
| <a id="check-mon-t08"></a>MON-T08<br>[MON-01](capabilities/window.md) · [MON-06](capabilities/corrections.md) | 超时补跑、修改负责版本、以重放任务伪造正式事件 | 原窗口按原版本，授权与当前有效性重查。重放不产生产线动作 |
| <a id="check-mon-t09"></a>MON-T09<br>[MON-03](capabilities/detection.md) | 传入空事件列表、负惩罚、错误时间格式、未判定但给出经营等级 | Schema 拒绝。区间倒置或先后事实冲突由服务端再拒绝 |
| <a id="check-mon-t10"></a>MON-T10<br>[MON-04](capabilities/incident.md) | 对照[迁移表](capabilities/incident.md#transitions)逐条触发，另试表外迁移，如直接把 `OPEN` 改为 `RESOLVED` | 每条迁移只能由登记的入口推进并发布对应事件。表外迁移被拒绝。负责人变更后回到 `OPEN` 并重新计时 |
| <a id="check-mon-t11"></a>MON-T11<br>[MON-01](capabilities/window.md) | 对 `APPROVED` 的版本请求 `RETIRE`，对 `ACTIVE` 的版本分别请求 `RETIRE` 和 `REVOKE`，直调三个写工具 | 第一项被 Schema 拒绝。后两项分别得到 `RETIRED` 与 `REVOKED` 并返回 `handoff_ref`。托管任务之外的调用被拒绝 |
| <a id="check-mon-t12"></a>MON-T12<br>[MON-02](capabilities/observation.md) | 金额型指标查询状态，规则分别返回 `NOT_APPLICABLE` 和非零分母的 `UNKNOWN` | 金额以 `_minor` 整数和币种返回。两种规则结果均为 `INCOMPARABLE`，原因分别为 `RULE_NOT_APPLICABLE` 和 `FACT_UNKNOWN`，不计为恢复窗 |

先由值班团队核验只观测不通知的流程，再用隔离接收端核查事件和状态，最后验证更正、停用与恢复。监控质量按实际事故一对一匹配，独立标注业务异常并报告误报、漏报和未核实范围。重复通知另计。
