# KNOW-06　案例发布与撤回

[文档首页](../../../README.md) / [全部服务](../../README.md) / [知识服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/knowledge.yaml)

## 团队案例何时才可被检索？

匹配经审核候选的正文、适用范围、截止和受众，核实每项派生许可。登记文档版本并投递索引任务，另记首次可查时点。

索引失败按原文档身份恢复。撤回时先停读，沿依赖追踪索引、摘要与引用副本。没有独立保留依据的派生版本也进入处理清单。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用入口及输入 | `RegisterPublication(candidate, review, audience, interval)`、`WithdrawEdition` |
| 产物 | 共享版本、受限来源关系、索引状态和失效通知 |
| 复用边界 | 复用受审候选，单独核验分享许可。拒绝将个人记忆或未复核文案直接入库 |
| 核对记录 | [`know_publication`](../data-model.md#table-know-publication) · [`know_edition`](../data-model.md#table-know-edition) · [`know_access_change`](../data-model.md#table-know-access-change) |
| 协作模块 | [MEM-06 候选与撤回](../../memory/capabilities/case-governance.md) · [CP06 对象与血缘](../../../platform/capabilities/lineage.md) |
| 主责入口 | [`knowledge.publish_case`](../contracts/README.md#publish_case) |

<a id="publish"></a>

## 审核案例如何进入共享知识

以 8 月投放复盘为例。团队希望下次有人询问“投放实际新增了多少人”时，能找到一条说明归属与增量差异的案例。

| 步骤 | 责任与产物 | 不得跳过的条件 |
| --- | --- | --- |
| 1. 核实 | 复盘人核实实投账单、执行回执和描述性分析，关联受限复盘 `out_budget_aug@1` | 保留观察事实与无法识别的效果。用户主张不等于核验证据 |
| 2. 编辑 | 另获派生许可后，负责人移除客户、渠道账户和未获共享许可的数字，补全适用人群与反例，以 [`memory.save_verified_case`](../../memory/contracts/README.md#save_verified_case) 登记 `case_budget_aug@1` | 旧内容有修订时先冻结新的候选版本，核验引用和脱敏结果 |
| 3. 审批 | 领域负责人和资料治理人确认发布版本、用途、可见范围、最晚复核日和撤回责任 | 审批绑定实际内容。无重分发授权时只保留内部候选 |
| 4. 发布 | 获权流程以 [`knowledge.publish_case`](../contracts/README.md#publish_case) 登记 `doc_budget_review@1`，保存候选、审核和来源关系 | 同键同内容返回同一版本。同键不同内容拒绝。登记与索引可用性分别记录 |
| 5. 维护 | 来源更新、结论被推翻或授权撤销后，暂停检索、清理副本、追踪被引用处 | 纠错形成新版，保留允许留存的修订关系，不在旧引用下换文 |

案例可以说明“用归属人数直接减模型增量会误判”，不能成为下月投放响应函数。面向更广受众的脱敏案例还需有允许独立传播的授权和可核验的替代出处。仅去掉姓名不会自动解除上游用途限制。

## 案例发布的提交点

1. 复盘只获准原用途时，`out_budget_aug@1` 不能提交发布。另取得派生许可，核对范围、来源、独立引用与脱敏结果，由[记忆服务的候选管理](../../memory/capabilities/case-governance.md#case-release)登记 `case_budget_aug@1`。
2. 领域负责人和资料治理人核验精确正文、使用人群、用途、失效日和撤回路径。`apr_budget_case_01` 登记这一整组批准依据。案例样例正文见[记忆的候选说明](../../memory/capabilities/case-governance.md#case-release)。正文摘要仅用于一致性比对，批准还要匹配全部约束。
3. 重新检查候选版本和当前许可，依[平台占用规约](../../../platform/capabilities/authorization.md#checks-and-approval)取得与待发布请求对应的唯一批准绑定，在发布事务中登记幂等键、绑定凭据、文档版本、依赖与待建索引事件。相同请求重提时复核当前可见性，仅返回同一份 `doc_budget_review@1` 的获准登记事实，不能借旧批准恢复共享。不同受众、正文、期限或用途需要新的审核。并发重复键依唯一约束核对，不能重复消费批准。
4. 索引任务完成后才允许在生效区间内检索。索引切换和每次读取前均要重核来源的撤权状态与衍生条目的独立许可。`PENDING` 表示已登记未可查，`QUARANTINED` 表示需处理，`SEARCHABLE` 仍受访问政策限制。索引故障重建原版本，不能重新发布一份同名条目。取证时返回获准的独立出处，不能借 `provenance_ref` 打开受限底稿。

<a id="boundary"></a>

## 已获批准但尚未可查时如何撤回

记忆服务负责内部候选，知识服务负责正式发布版本，平台保留依赖和批准占用。`WithdrawEdition` 先按文档与预期代次禁止新读取，事务内登记原因、受影响的版本、撤销代次及后续索引清理。原文撤权由 [来源同步](source-sync.md#boundary) 立即封禁，不能等待发布复核完成。

1. 批准占用已成功、登记结果未知时，按原批准分项和发布请求查证。若能确认登记未提交，复核当前许可后才继续原请求。确认已提交只返回仍获准的登记信息，禁止重新占用或创建另一文档。
2. 发布资格和建索引进度分别保存。建索引进程提交时比较发布代次及当前撤销状态。若稿件已撤回，拒绝迟到的可查切换，清理孤立副本并记录处理回执。旧请求不能恢复开放。
3. 若撤回的是受限底稿，只有已获独立传播授权、内容仍有可核实的独立出处且通过复核的衍生稿才能继续使用。不能判断时先停用。若证据表明结论有误，即使许可仍在也须更正内容并重新审批。

模拟 C23 登记后发生撤回，再投递原建索引成功事件。预期仍只有一个发布版本，可见条目为零，清理清单可回查。

## 验收方法

登记成功后立即中断建索引进程，同一请求重试只返回原登记。恢复前不可宣称已经可查，恢复后仍要验证实际读者权限。

**关联检查**　[KX07](../acceptance.md#check-kx07) · [KX08](../acceptance.md#check-kx08)
