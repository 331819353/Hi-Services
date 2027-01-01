# PROCESSING-05　控制量、提交与保存

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据加工服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/processing.yaml)

## 如何在登记请求超时后安全恢复？

先持久化任务、输出槽位、输入版本及控制量，验证通过后将不可变输出清单交数据服务登记。数据集版本只登记在数据服务，本模块保存它的引用和提交进度。记录实际返回的派生引用与本次变换依据。

若回包丢失，按生产请求键与槽位查已有登记。内容摘要冲突时不得覆盖。显式保存须另核对目标空间、审批、可见范围和保留上限。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与输入类型 | 变换执行器交付 `ObservedControls`、暂存输出与 `TransformRun`。保存流程另提供 `SaveRequest` |
| 返回对象 | `TransformReceipt`、新派生版本及其适用期限。保留原输入和变换证据 |
| 可由配置改变的部分 | 按键或全量的守恒要求、原因分类、保存位置策略与期限上限 |
| 核对记录 | [`processing_run`](../data-model.md#table-processing-run) · [`processing_control`](../data-model.md#table-processing-control) · [`processing_output`](../data-model.md#table-processing-output) · [`processing_save`](../data-model.md#table-processing-save) |
| 协作模块 | [DATA-05 数据集登记与生命周期](../../data/capabilities/dataset.md) · [QUALITY-03 结构、键和覆盖](../../quality/capabilities/dataset-validation.md) |
| 主责入口 | [`processing.create_dataset`](../contracts/README.md#create_dataset) |

<a id="lifecycle"></a>

## 临时派生结果与显式保存

### 是否需要 `processing.create_dataset`

| 使用方式 | 登记与存储 | 准入要求 |
| --- | --- | --- |
| 一个工具内部的过滤、标记与中间聚合 | 执行节点和控制量，按引擎需要临时落盘 | 禁止将引擎临时路径交给 Agent |
| 另一个步骤要核验或使用逐单结果 | 经 DATA-05 自动登记 `ds_order_7d_tmp@1` 等受限临时派生版本，关联 `transform_ref` | 清单提交且本域确认后才标 `READY`。下一业务步骤的入口经 `CheckUse` 核对有效检查记录和用途 |
| 财务在获准期限内要多次复查、跨运行共享 | P1 显式保存，生成 `ds_order_7d_review@1`，固定母本、变换、核验依据、范围及保留期 | 单独校验写入、共享与保留资格。新版本经核对后放行，母本不被改写 |
| 同类需求反复出现，需成为团队标准日报来源 | 另行进入资产治理和语义发布 | 需指定资产责任人、刷新、质量标准、口径和兼容方式 |

**物化与保存分开判断。** 临时版本因输入难以重放或后续要复核，也可以物化。长期复用必须有合法且可靠的存储或重放依据。共享副本与原内容一致时可由管理器复用底层存储，但逻辑引用、授权、期限和审计仍要分别登记。保存时重新核验副本内容、引用关系、用途及新范围。若仅复制等价内容，沿用原始变换依据并单独记录保存操作。若改了筛选条件、粒度或字段值，先产生新的变换记录和派生版本。旧检查可作为上游证据，不能直接套在另一个版本上。

**继承限制。** 派生结果继承所有输入适用的用途、脱敏、驻留、保留及撤回义务。受众取可见范围的交集，保留不得超过适用上限。财务明细转经营汇总需要获准的目的和受控聚合路径，另验最小分组、差分风险及接收范围。没有相应授权时应按经营口径从可用来源另取。上游临时副本的清理时刻与数据本身的法定保留限制分别记录，不能靠反复保存延长许可。

<a id="boundary"></a>

### 自动登记与保存为何需要两个操作标识

[数据集管理器](../../data/data-model.md#table-data-dataset)按生产方、请求键和输出槽位判重。同一生产方的请求键要区分操作种类。自动登记使用变换标识，显式保存则使用独立的保存标识。两者共享原始 `transform_ref` 作血缘依据，不能共用提交键。

| 动作 | 内部请求键与槽位 | 唯一目标 |
| --- | --- | --- |
| 生成逐单结果 | `transform:tr_order_7d@1`、`main` | `ds_order_7d_tmp@1` |
| 保存给财务复核 | `save:save_order_7d_01`、`main` | `ds_order_7d_review@1` |

保存标识由服务按调用者范围和入参里的 `idempotency_key` 首次分配，发起登记前持久化。`processing.create_dataset` 是 `managed` 工具，只在托管流程的受信步骤中调用。冻结母本版本与内容摘要、目标空间、用途、访问策略、获准期限及输出契约。按同一请求重试若其中一项变化，返回 `IDEMPOTENCY_CONFLICT`。新的合法保存意图另行授权，不覆盖之前的版本。

## 失败时能否再次执行

1. 服务端按调用者范围和规范化入参摘要固定请求身份。加工服务在本地事务里创建运行、输入清单和预算引用，并调用 DATA-05 的 `ReserveDataset` 预留输出版本。同一请求重试沿用原身份，`attempt_id` 只用于区分执行尝试。改变输入或变换参数就是一次新的调用。
2. 接收后端结果时，先验证当前执行租约和实际快照，再将控制量与暂存摘要一并保存。失败保留诊断，阻止登记可用输出。不能因为保留行数正确就跳过键集验证。
3. 控制量满足约束后，按上表的操作身份和输出槽位调用 `SubmitManifest`，数据集进入 `REGISTERING`，此时不可消费。服务间不假设共享事务。提交超时先按登记身份对账，已提交则沿用原预留。
4. 加工服务先在本地一个事务内写入变换记录与控制量，再调用 `CommitDataset`，数据集才进入 `READY`。确认成功后，本地事务把运行置为 `COMMITTED` 并写入 `processing.transform.completed` 事件。确认可重复调用。加工服务迟迟不确认时，数据侧计时器把版本移入 `QUARANTINED`，数据服务不回调加工服务。提交后加工服务调用 CP06 `RegisterEdges` 登记输出与各输入的边。完整协议见[数据集登记](../../data/capabilities/dataset.md#registration)，运行状态见[状态与迁移入口](../data-model.md#states)。
5. `READY` 之后，[`quality.validate_dataset`](../../quality/contracts/README.md#validate_dataset) 对实际输出独立检查，需要业务金额或比率时追加 [`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation)。检查由 Skill 请求、质量服务签发，消费入口经 `CheckUse` 强制。
6. 取消超时先核实引擎终态，再释放配额。终态未知时运行记为 `UNKNOWN`，工具返回[挂起结果](../contracts/README.md#async)。登记完成后如已撤权，仍需在服务内部完成对账，不能向原调用方重放受限回执。清理失败记录补偿任务，只回收本次暂存或合法到期的自有副本。

<a id="erasure"></a>

## 删除与撤回的本域执行

删除与撤回由平台治理流程受理，本服务不自行受理。PROCESSING-05 实现本域的 `ApplyErasure`，入口是事件 `platform.erasure.requested`，按 `erasure_ref` 与目标对象幂等，重复到达返回原处置结果。

| 事项 | 约定 |
| --- | --- |
| 删什么 | 变换运行的暂存输出、控制量明细中含目标键的部分、输入输出登记和保存操作记录。PROCESSING-06 的沙箱暂存区一并清理。先停读，再清理 |
| 保留什么 | 运行头、变换依据与控制量摘要，用来说明派生版本曾如何产生 |
| 怎样回报 | 逐项向 CP06 的[处置项](../../../platform/capabilities/lineage.md#erasure)回报 `DONE`、`RETAINED` 或 `PENDING`。`RETAINED` 给出合法保留依据与隔离方式，`PENDING` 给出预计完成时间。处置事实经 `AppendAudit` 留证 |
| 下游派生 | 派生数据集版本本身由 DATA-05 处置，本模块只核对 `transform_ref` 关联的输出已进入数据侧的处置项。在途运行停止登记，不新建事件类型。跨域的派生对象由 CP06 沿依赖边展开处置项，本模块不直接通知下游服务 |

## 验收方法

模拟财务保存已提交，工作进程在本地记录回执前退出。重试只补齐 `save_order_7d_01` 的回执。目录中应有一个临时母本和一个财务复核版本，保留期分别计算。用同一请求把期限从 6 月 16 日改为 17 日应拒绝，原期限不变。

**关联检查**　[P07](../acceptance.md#check-p07) · [P03](../acceptance.md#check-p03)
