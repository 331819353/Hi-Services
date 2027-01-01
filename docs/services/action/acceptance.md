# 交付与执行服务的建设与验收

[文档首页](../../README.md) / [全部服务](../README.md) / [交付与执行服务](README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [契约 YAML](contracts/action.yaml) · [版本追踪](../../roadmap/traceability.md#action)

设计验收样本使用 A01 至 A12 编号，与模块编号 ACT-01 至 ACT-06 区分。先以业务案例确定可交付结果，再用[工程检查](#acceptance)核对异常分支。表内的模块编号可回到各能力的处理步骤。跨服务行为另见[端到端业务验收](../../roadmap/acceptance.md)。

<a id="roadmap"></a>

## 分阶段建设与验收

| 阶段 | 范围 | 验收条件 |
| --- | --- | --- |
| P0 准备 | 明确产物、审批、质量和访问契约，整理可手工核对的案例 | 只读报告能清楚区分受控预览和外发。无执行权限的模板不能提交 |
| P1 交付 | 先接入一个能提供所需证据的消息渠道，再覆盖发布、工单、任务和文档更新，独立开放只读状态查询 | 6 个 P1 工具和 [`report-delivery`](../../skills/README.md#S16) 的授权、重复提交、超时、停订与更正可验证 |
| P2 受控业务动作 | 结合政策、决策和受控工作流，按渠道核实配置与实绩，联动措施复盘 | 审批、额度占用、部分生效、补偿与 [`outcome-review`](../../skills/README.md#S23) 在同一证据链中可解释 |

### 设计验收用例

| 样本编号 | 主责模块 | 用例 | 应验证的结果 |
| --- | --- | --- | --- |
| A01 | [ACT-02](capabilities/command-validation.md) | 只导出或询问建议 | 没有任何消息、发布或工作流执行。只读 Agent 在服务端同样被限制 |
| A02 | [ACT-02](capabilities/command-validation.md) | 审批后内容或受众改变 | 新正文、新附件、第 13 名群成员、外部空间继承权限均触发重查，旧批准不能直接使用 |
| A03 | [ACT-02](capabilities/command-validation.md) | 数据与政策门槛 | `BLOCK`、证据过期、未经允许的 `WARN` 及预算试算均不能进入执行 |
| A04 | [ACT-03](capabilities/operation-ledger.md) | 重复任务和并发 | 同一业务请求跨运行、换幂等键或多 Agent 并发仍映射到一个操作。同键改载荷被拒绝 |
| A05 | [ACT-05](capabilities/reconciliation.md) | 提交后断线 | `UNKNOWN` → `ACCEPTED` → `SUCCEEDED`，三次观察对应同一操作，未重复发送 |
| A06 | [ACT-05](capabilities/reconciliation.md) | 回执迟到、重复或伪造 | 晚到受理不覆盖送达，重复事件不增加效果，伪造和无法匹配的回调不推进状态 |
| A07 | [ACT-05](capabilities/reconciliation.md) | 三项分发 | 一成功、一拒绝、一未知时整体未知。两成功、一拒绝时部分成功，只为拒绝项另行评估补救 |
| A08 | [ACT-06](capabilities/remediation.md) | 撤权或停订 | 未发部分立即停止，在途部分继续由授权角色对账，已发部分评估实际可撤回范围 |
| A09 | [ACT-04](capabilities/dispatch.md) | 共享文档并发 | 预期旧版本失效时拒绝覆盖。恢复原文也要基于当前版本重新审核 |
| A10 | [ACT-04](capabilities/dispatch.md) | 预算与实绩 | 仅受理不能记生效。50,000 加 30,000 元为配置额，78,000 元为实投。归属 1,210 人不直接与模型增量作差 |
| A11 | [ACT-01](capabilities/target-registry.md) | 目标无可靠幂等与查询 | 高影响动作不能无人值守执行。未知结果不能通过换业务键重发 |
| A12 | [ACT-06](capabilities/remediation.md) | 已发结论更正 | 8% 修订为 8.3% 后保留原证据，另行核准更正范围与内容，不覆盖送达历史 |

### 监控与审计要求

按业务请求和目标分项统计应交付数、按时满足条件数、明确失败数、未知数量及最长时长、重复外部效果数和未经授权动作数。统计定时日报时将缺数、审批等待、提交故障和送达延迟分别归因。不能只按请求返回成功率验收。

审计保留审批与撤销、内容摘要、授权检查、每次尝试、外部凭据、人工处置和更正关系。敏感受众与原始回执按最小权限和保留策略隔离。上线前需用真实渠道的受理语义、去重时限、撤回能力和权限继承行为验证假设。以上报文与手算用于评审，不能代替真实的渠道验收。

<a id="acceptance"></a>

## 研发验收

| 编号 | 注入条件 | 预期 |
| --- | --- | --- |
| <a id="check-act-t01"></a>ACT-T01<br>[ACT-02](capabilities/command-validation.md) | 只读专家取得已核验的群消息或工单正文，试图直接请求执行，或自行填写 `intent_ref` 与 `approval_ref` | 执行工具不在宿主的工具发现中，直调被服务端拒绝。内容具备证据不等于有执行授权 |
| <a id="check-act-t02"></a>ACT-T02<br>[ACT-03](capabilities/operation-ledger.md) | 同一事件重复出现并由两个工作进程处理，另一次请求换幂等键。再让批准占用迟迟不返回 | 原业务身份只对应一次工单效果。换键返回 `DUPLICATE_INTENT`，审批次数不会重复消耗。占用未决时返回 `PENDING_CLAIM` 和命令标识，没有操作号，也没有提交 |
| <a id="check-act-t03"></a>ACT-T03<br>[ACT-01](capabilities/target-registry.md) · [ACT-02](capabilities/command-validation.md) | 队列出现新成员或工单默认通知其他群 | 受众超出批准范围，停止提交。对隐式通知无法约束的适配器拒绝上线 |
| <a id="check-act-t04"></a>ACT-T04<br>[ACT-04](capabilities/dispatch.md) · [ACT-05](capabilities/reconciliation.md) | 群消息提交超时，先查到受理后查到送达，两条回调再倒序重放 | 只用原操作，最终送达不回退，未多发。旧工作进程不能重新获得提交权 |
| <a id="check-act-t05"></a>ACT-T05<br>[ACT-05](capabilities/reconciliation.md) · [ACT-06](capabilities/remediation.md) | 三个目标一成功、一失败、一未知。未知项超过自动对账时限后由对账角色经管理接口提交结论 | 整体先未知再部分完成。超时只发 `action.operation.escalated`，状态不变。人工结论带证据引用并发出 `action.operation.settled`。仅失败项接受另行批准的补救 |
| <a id="check-act-t06"></a>ACT-T06<br>[ACT-02](capabilities/command-validation.md) · [ACT-04](capabilities/dispatch.md) | 政策改为承压至少 950 人或账户版本改变 | 旧 5 万加 3 万方案不提交，不能自动换成各 4 万。审批和正式判定需重新取得 |
| <a id="check-act-t07"></a>ACT-T07<br>[ACT-05](capabilities/reconciliation.md) | 工单确认创建，库存仍为零。预算只返回流程编号 | 仅能确认工单创建，补货结果未知。预算仍在受理阶段，不计生效 |
| <a id="check-act-t08"></a>ACT-T08<br>[ACT-06](capabilities/remediation.md) | 已发链接撤权、请求取消但远端可能仍在处理 | 先停止新读取和复用。用独立授权查证影响，原用户不得借状态查询获取敏感内容 |
| <a id="check-act-t09"></a>ACT-T09<br>[ACT-01](capabilities/target-registry.md) · [ACT-04](capabilities/dispatch.md) | 目标不支持可靠查证，或发生主账本不完整的恢复 | 冻结高影响自动操作。保留可核实的未决记录，不通过重放恢复外部副作用 |
| <a id="check-act-t10"></a>ACT-T10<br>[ACT-03](capabilities/operation-ledger.md) | 同时提供两个查账键，缺少审批、幂等键、工单标题或期望旧版，成功结果缺回执，未知状态允许重新提交，`PENDING_CLAIM` 带操作号 | 均由 Schema 拒绝。格式合法但批准已撤销的请求由服务端拒绝 |

建议先验收模拟消息与只读查证，再复用同一操作账本接入工单。预算流程另验原子占用和部分生效。每个目标实测其幂等时限、错误语义、对账权限与撤权时效，才能确认可支持的自动化范围。
