# 质量服务的建设与验收

[文档首页](../../README.md) / [全部服务](../README.md) / [质量服务](README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [契约 YAML](contracts/quality.yaml) · [版本追踪](../../roadmap/traceability.md#quality)

先以业务案例确定可交付结果，再用[工程检查](#acceptance)核对异常分支。表内的模块编号可回到各能力的处理步骤。跨服务行为另见[端到端业务验收](../../roadmap/acceptance.md)。

<a id="roadmap"></a>

## 建设与验收

| 阶段 | 交付范围 | 核验责任 |
| --- | --- | --- |
| P0 | 四个检查工具、版本化要求与记录、供 `CheckUse` 读取的 `GetAttestation`、同对象同用途的结论复用、受限问题定位、人工复核和基本失效处理 | 数据负责人提供独立控制量，分析师与 RDE 回放两日趋势、未评估、缺数与错误报告 |
| P1 | 跨源对账、批次差异定位、关联与样本核验、报告导出检查、补数传播、监控恢复 | 财务与分析师核对两单和 90 天两个独立基准，治理负责人验证受众变更和已发版本修订 |
| P2 | 跨域影响传播、复杂方法的独立复现、按风险制定抽样与人工审查、检查规模和成本治理 | 平台、安全及业务负责人验收高影响决策证据、跨域授权、故障恢复与覆盖评估 |

| 编号 | 故障或回放 | 预期结果 |
| --- | --- | --- |
| Q01 | 水位覆盖但缺 B，随后换成分区齐全但水位不足 | 两次都阻断，时效与完整性分开给出失败证据 |
| Q02 | `READY`、空检查数组、检查超时、旧记录过期 | 不按通过处理。仅保留获准诊断，不能正式消费或外发 |
| Q03 | 可选说明缺失，存在允许内用的策略 | 仅限指定范围的 `WARN`，提示可见。不扩展到预算审批或转发 |
| Q04 | 08:20 的残缺快照补齐 | 新快照形成有效新记录，旧版本仍不能被描述为 08:20 已齐备 |
| Q05 | 同一访客跨两渠道、明细复算与认证日表偏离、A/B 均值误用、分母为零、百分点写成百分比 | 各自在归属、计算或展示环节拦截，保留能成立的独立结果 |
| Q06 | 同一合计下有 +1 元、−1 元的两单差异 | 对账指出两个冲突键、绝对差合计 2 元，禁止以总差额零通过 |
| Q07 | 重复关联实付，或将累计净额与七日净额对比 | 前者定位 +120 元的第一处偏差，后者先阻断不可比结论 |
| Q08 | 补录早期首付导致客户重分类 | 保留原 695 元记录，新批次复核 645 元，追溯受影响的报告和动作 |
| Q09 | 仅登记改版事件却声称已证明原因，或实验区间跨零却确认提升 | 允许逐项审查和降级改写，原未经支持的因果结论不能发布 |
| Q10 | 产物文字正确但图表、隐藏页、备注或受众不符 | 阻断实际目标版本，按需脱敏或重制，重验全部相关位置 |
| Q11 | 检查完成后撤权、审批对象与待发文件不同、迟到的旧修订再次到达 | 拒绝不合规访问或发送，历史事件不覆盖最新状态 |
| Q12 | 外部 Agent 从检查结果枚举内部客户或查看未授权差异键 | 响应、诊断、审计查询与样本均执行访问裁剪，无敏感对象泄露 |
| Q13 | Skill 漏掉源就绪检查，直接把 `READY` 的数据集交给分析或报告 | 消费入口经 `CheckUse` 返回 `QUALITY_BLOCKED` 并列出缺项。补请求检查后同一调用放行 |
| Q14 | 同一快照、用途和受众在有效期内重复调用 `quality.check_readiness` | 返回同一 `quality_ref`，`reused` 为 `true`，只有一次签发事件。撤销后再调用生成新记录 |
| Q15 | 传入不在允许集合内的宽松 `requirement_ref`，或不传 | 前者返回 `REQUIREMENT_CONFLICT`。后者由服务端选取，响应返回实际采用的版本 |
| Q16 | 权威清单证明缺 B 渠道，来源级水位读不到 | 返回 `BLOCK`，分项只有覆盖一项，水位列入 `unevaluated_items`。清单也读不到时返回 `EVIDENCE_UNAVAILABLE`，不形成结论 |

持续评估至少记录四类指标。必检覆盖率按交付对象与适用检查项统计，缺项和过期不能从分母剔除。误放以独立复查发现的错误放行为依据，误拦以确认合格却被阻断的案例为依据，二者分别披露复核样本和抽样偏差。另记录从更正事件到阻止受影响交付的时长，以及完成补检的耗时和成本。不能仅凭高通过率判断质量水平。

<a id="acceptance"></a>

## 分阶段验收

| 编号与阶段 | 注入条件 | 必须观察到的结果 |
| --- | --- | --- |
| <a id="check-q01"></a>Q01　P0<br>[QUALITY-01](capabilities/requirements.md) · [QUALITY-02](capabilities/readiness.md) | `snap_paid_41` 水位通过、分区 3/4，或分区完整但水位不足 | 两次均阻断，分项原因不同。补齐后 `snap_paid_42` 另做检查，旧观测不变 |
| <a id="check-q02"></a>Q02　P0<br>[QUALITY-01](capabilities/requirements.md) · [QUALITY-06](capabilities/validity.md) | 把总体 `PASS` 与分项 `BLOCK` 一起返回，或把 `WARN` 的限制删掉 | 输出契约拒绝。`READY` 未检查不可正式消费 |
| <a id="check-q03"></a>Q03　P0<br>[QUALITY-03](capabilities/dataset-validation.md) | 缺货状态少一行、负量、日末重复或应有店群不互斥 | 对应键和权威范围不合格。真实可用量等于零且证据完整时才计为缺货 |
| <a id="check-q04"></a>Q04　P0<br>[QUALITY-04](capabilities/reconciliation.md) · [QUALITY-05](capabilities/evidence-review.md) | 首日缺货对为零，或应有对数为零，或改版事实被写成原因 | 相对变化、比率分别按适用条件为空并说明。没有因果证据时阻断该主张 |
| <a id="check-q04a"></a>Q04a　P0<br>[QUALITY-04](capabilities/reconciliation.md) | 当期本应为 8/100，分析却返回 4/50，两者比率均为 8% | 分子和分母复核逐项 `BLOCK`，禁止沿用 100 对的政策资格。仅比率相等不足以通过 |
| <a id="check-q04b"></a>Q04b　P0<br>[QUALITY-02](capabilities/readiness.md) · [QUALITY-03](capabilities/dataset-validation.md) | 两个日期分区都已关闭，城市重复一次、县域缺一次，恰好仍返回四行 | 物理分区 2/2，独立应发布单元实有 3/4，整体阻断。不能从四行推断齐备 |
| <a id="check-q05"></a>Q05　P1<br>[QUALITY-04](capabilities/reconciliation.md) | 财务逐单金额正负差抵消，或两侧截止不可比 | 前者保留 2 个冲突键及 200 分绝对差，后者不生成可比较差额 |
| <a id="check-q06"></a>Q06　P1<br>[QUALITY-05](capabilities/evidence-review.md) | 导出后隐藏页多出明细、工单队列改变或正文写成“已补货” | 新文件或工单证据不能通过，原有计算在有效条件内仍可用 |
| <a id="check-q07"></a>Q07　P1<br>[QUALITY-05](capabilities/evidence-review.md) · [QUALITY-06](capabilities/validity.md) | 成品已审后撤权，撤销事件延迟，旧审核结果迟到 | 交付前以权威状态拒绝，旧状态不能复活已撤回记录 |
| <a id="check-q08"></a>Q08　P2<br>[QUALITY-01](capabilities/requirements.md) · [QUALITY-04](capabilities/reconciliation.md) | 候选预算表漏一组不可行方案，或模型评估窗口使用未来事实 | 不能批准完整最优性或回测结论，独立复核需要重新构建基准 |
| <a id="check-q09"></a>Q09　P2<br>[QUALITY-03](capabilities/dataset-validation.md) · [QUALITY-06](capabilities/validity.md) | 分片重复、估算超预算或检查进程崩溃 | 分片不重复计入，不用抽样替代必需全量，恢复后同一核验操作最多提交一份记录 |

发布验收分别统计必检覆盖、独立复核发现的误放和误拦、失效通知与停止使用的间隔、补检时延及成本。业务方确认误差与适用范围，质量负责人签收正反例，平台负责人核验权限、并发和恢复。
