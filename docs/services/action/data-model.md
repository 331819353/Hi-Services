# 交付与执行服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [交付与执行服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/action.yaml)

<a id="model"></a>

## 从业务意图到目标回执

### 核心对象

| 对象 | 关键信息 | 约束 |
| --- | --- | --- |
| 业务意图 `intent_ref` | 提交方、可信发起人或有效订阅、租户、目的、业务请求标识、时间范围、动作、目标、成功条件、与原操作的补救或更正关系 | ACT-02 是唯一登记和保存方，编排器是提交方，入口为内部接口 [`RegisterIntent`](contracts/README.md#internal)。一个批准范围内的独立业务请求。换模型、运行或重试不形成新意图 |
| 载荷清单 | 确切 `artifact_ref` 或 `choice_ref`、正文 `body_ref` 与附件、工单标题、受控证据链接 `evidence_link_ref`、参数、预期旧版本、模板版本、内容摘要、证据 | 提交内容从清单解析，禁止临时生成和替换 |
| 受众快照 `audience_ref` | 组织、群或空间稳定 ID、成员或权限快照、数据分级、查看与下载策略、有效期 | 群名、展示名和任意链接不足以证明接收范围 |
| 审批 `approval_ref` | 意图与清单摘要、授权主体、审批人、允许的动作和渠道、目标、金额、有效期、限制和撤销状态 | 企业审批系统签发，平台核验。一次性批准由 ACT-03 经 `ApprovalClaimPort` 占用。调用者不得自报“已批准” |
| 命令 `command_ref` | 意图、批准分项、两把请求键、规范化摘要、占用进度 | 批准占用确认之前只有命令，没有操作。对外状态为 `PENDING_CLAIM` |
| 操作 `operation_id` | 意图、绑定审批、业务幂等键、动作、目标及分项、当前状态、期限、责任人 | 占用确认后、任何可能产生外部业务效果的提交之前登记，重试和对账共用 |
| 尝试 | 操作、提交单元、尝试序号、执行权、调用时刻、目标幂等键、外部请求 ID 与结果 | 每一次可能产生外部效果的提交均可追踪，查询尝试单列 |
| 回执 `receipt_ref` | 来源、目标对象、外部事件 ID、时间、原始状态、实际范围、证据强度与校验信息 | 逐条追加、允许迟到，状态变化由受信适配器根据有效证据更新 |
| 已确认生效范围 `confirmed_scope_ref` | 原操作、已证实生效的目标分项、生效期间、实际参数或金额、所依据的回执 | ACT-04 记逐项实际效果，ACT-05 对账结案时登记。只在 `SUCCEEDED` 或 `PARTIAL` 产生。`PARTIAL` 时只含已生效分项。经 `action.get_task_status` 返回，供措施复盘引用 |
| 补救与更正 | 原意图、原操作、受影响目标、补救类型、理由、人工决定、新意图和新证据 | 提案由事件触发，决定经[管理接口](contracts/README.md#admin)写入，新意图经 `RegisterIntent` 登记并带原操作关系。既有事实不删除，不将补救覆盖成原操作从未发生 |

<a id="storage"></a>

## 操作记录和提交边界

### 逻辑表和唯一约束

每个主键、业务键、索引和跨表关联均带 `tenant_id`，以下省略。评审、测试与生产的业务身份和连接分开。外部凭据由获准连接器解析，表内只保留受控引用。

`definition` 类引用在本域的对应对象如下。目标 `target_ref` 与工单项目 `project_ref` 的登记类别是 `action.target`，目标流程 `target_workflow_ref` 的登记类别是 `action.target_workflow`，两者都是 `action_target_version` 的版本。交付模板 `template_ref` 的登记类别是 `action.template`，保存在独立的表 [`action_template_version`](#table-action-template-version)，归属某个目标能力版本，按目标、模板 ID 和版本唯一。监控订阅引用的就是这一类别。它与展示服务的 `visualization.template`、专家模板的 `platform.expert_template` 不通用。

| 表 | 逻辑主键 | 唯一性及常用索引 | 维护规则 |
| --- | --- | --- | --- |
| <a id="table-action-target-version"></a>`action_target_version`<br>[ACT-01](capabilities/target-registry.md) · [ACT-02](capabilities/command-validation.md) · [ACT-04](capabilities/dispatch.md) | 目标 ID、能力版本 | 环境、适配器和允许动作可检索 | 绑定授权方式、回执语义和查询限额。旧操作仍按登记时的成功条件核实 |
| <a id="table-action-template-version"></a>`action_template_version`<br>[ACT-01](capabilities/target-registry.md) · [ACT-02](capabilities/command-validation.md) | 目标 ID、模板 ID、模板版本 | 同一目标下模板 ID 与版本唯一。按目标能力版本、动作和渠道类型检索。外键指向 `action_target_version` | 保存正文与标题的插槽结构、允许的变量及类型、渠道限制、内容摘要、负责人和内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED`。版本不可变，修改另起版本。只有 ACT-01 经管理接口 `SubmitTargetCapability`、`ReviewTargetCapability` 写入，作者与批准人分离。`APPROVED` 的版本登记到 CP01 类别 `action.template`，生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 读自 CP01，本表不另存。所属目标能力版本被撤销时模板随之不可选 |
| <a id="table-action-intent"></a>`action_intent`<br>[ACT-02](capabilities/command-validation.md) | `intent_ref`，稳定意图 ID 与版本 | 环境、授权域、业务请求、动作、逻辑目标和用途唯一。提交方请求键单独唯一 | 保存提交方、清单摘要、成功条件和与原操作的关系。内容变化形成新版本，旧版本不可覆盖。只有 ACT-02 写入 |
| <a id="table-action-command"></a>`action_command`<br>[ACT-02](capabilities/command-validation.md) · [ACT-03](capabilities/operation-ledger.md) | 命令 ID | 环境、授权域、业务请求、动作、逻辑目标和用途唯一。环境与授权域内的 `idempotency_key` 单独唯一 | 先冻结意图、分项、内容摘要、受众、条件和批准。占用未决时对外为 `PENDING_CLAIM`。按原键恢复待占用命令，单独追加权威占用依据。占用被拒时命令作废，不建操作 |
| <a id="table-action-operation"></a>`action_operation`<br>[ACT-03](capabilities/operation-ledger.md) · [ACT-05](capabilities/reconciliation.md) | `operation_id` | 命令 ID 唯一。两类请求键经命令反查，不能为同一命令另开操作 | 确认占用后与分项及待发记录同时建立。保存状态、已核实范围、待处理数、到期、下次核对和行版本 |
| <a id="table-action-item"></a>`action_item`<br>[ACT-03](capabilities/operation-ledger.md) · [ACT-04](capabilities/dispatch.md) · [ACT-05](capabilities/reconciliation.md) · [ACT-06](capabilities/remediation.md) | 操作、目标分项键 | 每项归入唯一提交单元。按未决状态及检查时刻索引 | 每个独立核验的效果单独记账。同一群会话通常只有一项，不能虚构成员级确认 |
| <a id="table-action-submission"></a>`action_submission`<br>[ACT-04](capabilities/dispatch.md) | 操作、提交单元 | 按目标实际防重域唯一约束外部幂等键，本例为环境、目标账户、动作与外部键 | 冻结成员分项、预期前版、执行代次和目标键。普通消息一项一组，预算原子切换两项一组 |
| <a id="table-action-attempt"></a>`action_attempt`<br>[ACT-04](capabilities/dispatch.md) | 操作、提交单元、尝试序号 | 索引执行租约、渠道请求 ID、提交时间 | 发送前持久化尝试，提交、查证和取消分开，单项查证另记目标分项。过时工作进程不能领取下一次提交 |
| <a id="table-action-receipt"></a>`action_receipt`<br>[ACT-05](capabilities/reconciliation.md) · [ACT-06](capabilities/remediation.md) | `receipt_ref` | 环境、渠道、账户、外部事件 ID 唯一。同号异载荷隔离。无事件编号时使用认证的目标对象、版本、证据类别和摘要去重 | 追加原始状态、归一化证据及影响范围，原始凭证按权限隔离 |
| <a id="table-action-receipt-item"></a>`action_receipt_item`<br>[ACT-05](capabilities/reconciliation.md) | 回执、操作、分项 | 按分项反查已核实的来源和版本。约束分项属于该回执匹配的操作 | 记录证据位置、实际金额与效果。原始回执只存一份，按覆盖范围分别关联 |
| <a id="table-action-confirmed-scope"></a>`action_confirmed_scope`<br>[ACT-04](capabilities/dispatch.md) · [ACT-05](capabilities/reconciliation.md#confirmed-scope) | `confirmed_scope_ref`，范围 ID 与版本 | 同一操作在一次结案下唯一。按操作和分项反查。约束每个分项都有 `action_receipt_item` 的已核实记录 | 保存操作、分项清单、生效期间、实际参数或金额、回执清单和内容摘要。版本不可变，后续更正另起版本并保留原版 |
| <a id="table-action-remedy"></a>`action_remedy`<br>[ACT-06](capabilities/remediation.md) | 补救请求 ID | 原操作、目标分项、纠错依据版本、补救类型唯一。按原分项和补救类型核对当前提案修订 | 保存实际影响、人工决定和新意图。多次通知同一纠错事件只产生一项待办 |
