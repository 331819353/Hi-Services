# VIS-06　产物与访问

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 冻结产物之后还能否阻止读取？

将最终字节、绑定清单和实际受众关联为不可替换的版本，先校验暂存对象再登记。访问时重验对象状态、策略代次、目标身份及证据有效性。

同一任务重复回包只允许一个产物被采用。撤销时使索引、缓存与访问凭据失效，并发布 `visualization.artifact.withdrawn`，由交付服务 ACT-06 订阅后核查已对外交付的副本。本模块不调用交付服务。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 所有出口调用 `freezeArtifact`。质量复核器通过内部只读接口 `openArtifact` 读取。读者的预览、下载和分页续读只经受信查看器，即[管理接口](../contracts/README.md#admin) `OpenViewer`，它在服务端调用 `openArtifact` |
| 输入 → 产出 | 内容、证据清单、受众、来源、检查 → `artifact_ref`、`viewer_ref` 与受控访问状态 |
| 必须守住的边界 | 冻结不可变对象，分离复核、下载和交付许可。查看、下载、发布时重新鉴权 |
| 核对记录 | [`visualization_artifact`](../data-model.md#table-visualization-artifact) · [`visualization_access_event`](../data-model.md#table-visualization-access-event) |
| 协作模块 | [QUALITY-05 成品证据与受众](../../quality/capabilities/evidence-review.md) · [ACT-02 意图与授权核验](../../action/capabilities/command-validation.md) |
| 调用范围 | 冻结由五个公开工具触发。查看走管理接口，不新增 MCP 工具。撤回与默认视图切换由事件触发，见[状态迁移入口](../contracts/README.md#transitions) |

## 哪些工作可以复用

| 改动 | 可复用 | 需要重新确认 |
| --- | --- | --- |
| 修改模板配色或语句 | 原始数值、证据和未过期的输入检查 | 新版布局、证据覆盖、可读性和适用的授权 |
| 新增渠道贡献结论 | 同口径同快照且已验证的分子分母 | 新的贡献计算、残差核对、论断和新报告 |
| 迟到退款改变净额 | 仍有效的口径和未受影响的资料 | 快照、样本、计算、图表和相关文件。通知已收到旧版的受影响受众需单独授权 |
| 同版给另一团队 | 可获授权的相同内容块 | 核查受众与来源相容性，冻结面向新受众的清单和授权，必要时另做脱敏版再审核。不得只转发旧链接 |
| 证据到期或撤回 | 允许留存的审计元数据 | 暂停新交付，标出受影响内容，必要时撤下或更正。已离线的副本另行追踪 |

## 冻结事务、独立复核与故障恢复

| 时点 | 本服务提交的记录 | 并发或失败时的处理 |
| --- | --- | --- |
| 领取任务 | 按受控输入摘要取得任务租约，预留字节、页数和时长预算 | 同输入并发复用任务。计算工具按规范化输入摘要去重，改参即另一项任务，不返回 `IDEMPOTENCY_CONFLICT`。租约代次过旧的执行者不得提交 |
| 写入候选 | 先写隔离对象区，按实际字节验证内容摘要和位置清单 | 检查失败、任务取消、超时或孤儿对象由清理任务回收。对象区禁止直接寻址和公开访问 |
| 冻结事务 | 重验期限、授权和依赖，条件更新任务，一次写产物、绑定、清单指针、依赖及待投记录 | 若提交结果未知，先按任务与产出角色查库。事务已提交则返回原引用，否则在有效租约下重试。暂存成功不代表可见 |
| 独立复核 | 质量服务按产物版本和实际受众复核，结果作为独立关联登记 | 重复事件只消费一次，过期检查或错版检查不解锁。新内容版本重新检查。复核退回不能修改被冻结的正文 |
| 切换视图 | 入口是事件 `action.operation.settled`，效果为 `REPORT_PUBLISHED` 且产物是看板视图。整批通过后校验批次顺序和当前头修订号，原子更新默认视图，发布 `visualization.view.promoted` | `create_dashboard` 不切换默认视图。较晚返回的旧批次只保留历史，不覆盖新批次。重试冲突先读取当前头与有效性 |
| 打开或下载 | 受信查看器凭 `viewer_ref` 解析精确版本，实时验权、检查有效质量记录、使用目的和限制，发放短期、限主体的访问凭据。表格续读的游标也在查看器内签发 | 资源端读取时再次校验，撤权后缓存和旧链接均失效。长流量下载按分段重验，不能承诺收回已经合法下载的本地副本 |

`content_check=PASS` 表示本地格式与内容安全检查通过。工具在冻结时返回的 `evidence_check=PENDING` 表示独立复核待完成。质量结论按[平台质量闸门](../../../platform/capabilities/authorization.md#checks-and-approval)处理。工具输出的 `download_allowed` 在冻结时恒为 `false`，下载资格在查看器内按当前结论判定。重试原任务可返回首次冻结结果，实时状态另由授权查看器或管理接口 `GetArtifactStatus` 查询，禁止拿首次状态当下载凭据。`viewer_ref` 是入口标识，不是地址，不含凭据。任何时候都不能用一份主体的访问结果为另一个主体放行。

<a id="boundary"></a>

### 一次撤回影响多份产物

撤回的入口是事件或管理接口 `WithdrawArtifact`。事件包括上游证据失效、授权撤销、`memory.case.withdrawn`、`knowledge.case.withdrawn` 和 `knowledge.edition.withdrawn`。本服务只订阅，不回调来源服务，处理进度经 CP06 的失效进度回报。

先在权限或证据的权威记录上登记失效版本与生效时点。查看器实时核对依赖链上的有效性，无法确认时暂停访问，不能等后台逐项清理。接收事件时用来源和事件号去重，在同一事务登记待处理范围和遍历进度。沿父版及来源反向索引分页查找受影响的产物，按产物和撤回范围逐项登记处置，再推进进度。冻结新内容时也要校验该失效版本，防止遍历期间新增漏项。

以撤回 `rpt_paid_0608@1` 为例，摘要 `body_paid_daily@1` 引用该报告，工作簿 `file_paid_0608_xlsx@1` 从该报告导出。处理完报告后进程退出，两个派生产物的新访问仍应立即被拒。恢复时只补缺失处置，三份产物各有一笔对应的撤回记录。每份产物停读后各发一条 `visualization.artifact.withdrawn`，交付服务据此核查已送达的摘要和文件。重复事件不能多写，迟到的旧版通过记录不能解除撤回。只撤销某位成员的访问权时，作用范围仅限该成员及其凭据。

<a id="erasure"></a>

## 删除与撤回的本域执行

删除与撤回由平台治理流程受理，本服务不自行受理。VIS-06 实现本域的 `ApplyErasure`，入口是事件 `platform.erasure.requested`，按 `erasure_ref` 与目标对象幂等，重复到达返回原处置结果。

| 事项 | 约定 |
| --- | --- |
| 删什么 | 产物版本的字节、导出件、查看器缓存与访问凭据、论断集，以及绑定清单中的内容。先停读，再清理 |
| 保留什么 | 产物头，即 `artifact_ref`、内容摘要、受众与撤回原因，另有 `visualization_access_event` 的访问事实摘要 |
| 怎样回报 | 逐项向 CP06 的[处置项](../../../platform/capabilities/lineage.md#erasure)回报 `DONE`、`RETAINED` 或 `PENDING`。`RETAINED` 给出合法保留依据与隔离方式，`PENDING` 给出预计完成时间。处置事实经 `AppendAudit` 留证 |
| 下游派生 | 受影响的产物撤回并发布 `visualization.artifact.withdrawn`。已对外送达的副本由交付服务 ACT-06 核查并提补救，本模块不调用交付服务。跨域的派生对象由 CP06 沿依赖边展开处置项，本模块不直接通知下游服务 |

## 验收方法

甲在授权内取得链接后移出群组。旧链接、预览、缩略图和下载均不得恢复访问。已送达的副本另行记录处置结果。

**关联检查**　[VIS-T06](../acceptance.md#check-vis-t06) · [VIS-T08](../acceptance.md#check-vis-t08) · [VIS-T09](../acceptance.md#check-vis-t09)
