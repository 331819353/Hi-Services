# DATA-03　读取执行与快照

[文档首页](../../../README.md) / [全部服务](../../README.md) / [数据服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/data.yaml)

## 源端已接收但本地没有任务号怎么办？

发起前保存提交标识、预算预留与执行代次。连接超时后先用提交标识反查，若源端尚不能给出明确答复，保留预留并进入对账。此时执行记录为 `UNKNOWN`，工具向调用方返回[挂起结果](../contracts/README.md#async)，任务处于 `WAITING_RECONCILIATION`，不返回错误，也不返回部分数据。

按页号和分区清单确认无丢页、重页或截断。只有当前代次能采用已核实的清单。旧进程可上报回执，但不能重复提交或覆盖结果。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方及输入类型 | [`data.query`](../contracts/README.md#query) 或受信变换运行提交 `ExecutionRequest`，接收后端任务回执 |
| 输出与验收责任 | `ExecutionReceipt`、`SnapshotManifest` 和暂存输出。保留实际扫描量、终态、环境与复现限制 |
| 主要隔离边界 | 统一做运行前授权、快照核实、配额保留和任务对账。未确认终态不重复提交 |
| 核对记录 | [`data_execution`](../data-model.md#table-data-execution) · [`data_attempt`](../data-model.md#table-data-attempt) · [`data_snapshot`](../data-model.md#table-data-snapshot) · [`data_snapshot_group`](../data-model.md#table-data-snapshot-group) · [`data_snapshot_item`](../data-model.md#table-data-snapshot-item) · [`data_result_page`](../data-model.md#table-data-result-page) |
| 协作模块 | [DATA-02 物理规划与编译](query-planner.md) · [DATA-05 数据集登记与生命周期](dataset.md) |
| 主责入口 | [`data.query`](../contracts/README.md#query) |

## 如何保证两次读取可比较

同名批次的分区可能被覆盖。`required_batch` 记录期望批次，`snapshot_group_ref` 表达一组计划必须共享的输入约束，`snapshot_ref` 指向实际读取的不可变版本清单。清单逐源记录对象与结构版本、快照或文件版本、分区集合、水位、读取时间、身份和区划版本以及精确重放能力。

- **同源多查询**　[月报整体与渠道计划](../../semantic/contracts/README.md#mcp)使用同一组 `sg_east_07`。运行时固定同一事务视图、时间旅行版本或一致物化输入。核对实际清单后才可跨结果计算。某一分区被替换时返回 `SNAPSHOT_MISMATCH`，不能只更新其中一份结果。
- **多源查询**　本例要求首付标签、支付、退款的版本符合核准的批次清单，证明各自的有效期及预期分区覆盖。引擎或 API 无法实现跨源原子读取时，逐源固定可验证的版本并确认业务上允许的时间偏差。未约定偏差时不能凭“都在今天更新”作正式对账。
- **没有可重读快照**　保留水位和读取时间，注明只能追溯。若能在一次一致读取中获准物化结果，可核对该版本内容，但不能承诺还原源端全部事实。无法保证输入一致时，停止依赖一致快照的任务。

<a id="boundary"></a>

## 恢复分页读取时，怎样证明没有丢行

一次真实读取把结果修订绑定到后端任务及快照。首个输入游标使用约定的起点标识。每页核实序号、游标连续性、稳定排序键和内容摘要，先把字节写入隔离区，再将该页清单与下一游标放在同一事务中确认。恢复者从最后一次已确认位置续读。重复页只有在修订、内容和下一游标均一致时才可跳过，页号相同而内容变化时隔离该次结果并报 `SNAPSHOT_MISMATCH`。游标过期且不能恢复同一视图时报告 `SNAPSHOT_UNAVAILABLE`，重新规划完整读取。

`max_rows` 是上限。读取恰好达到上限时，仍需源端的终止证据和已约定的控制量，不能以“没有继续请求”证明完整。若源端只支持继续读才能探知末页，须在预算中预留探查成本。确认仍有明细而上限已尽时以 `BUDGET_EXCEEDED` 停止。独立的源分区、水位和业务完整性仍由质量服务检查。

<a id="source-controls"></a>

## 源表控制总量怎样产出

计划绑定的取数模板用途为 `control_total` 时，本模块在同一次执行、同一份快照上按模板逐项计算控制量，结果以名称、单位、值的三元组写入 `controls`，金额用最小货币单位并带币种。某项在源端无法确定时值为空，不补零。

| 环节 | 约定 |
| --- | --- |
| 触发 | 只看计划绑定的模板用途，调用方不能用参数要求任意计划产出控制量 |
| 绑定 | 控制量绑定 `query_template_ref`、参数摘要、`snapshot_ref` 和 `execution_id`，与 `dataset_ref` 在同一目录事务内由 [DATA-05](dataset.md#source-controls) 登记为 [`data_control_set`](../data-model.md#table-data-control-set) |
| 输出 | [`data.query`](../contracts/README.md#source-controls) 返回 `controls_ref` 与 `controls`。其他计划不返回这两个字段 |
| 独立性依据 | 登记的来源类别为 `SOURCE`，依赖只有源快照，没有变换步骤。质量服务据此与加工侧控制量区分，见[来源独立性](../../quality/capabilities/reconciliation.md#independence) |

源表控制总量只证明源端在该快照的总量。它和被检数据集的快照不一致时，质量服务按快照不符处理，不能拿来对账。

## 哪些操作必须一起提交

1. **提交前。** 以受信操作标识领取执行记录，比较请求摘要，登记资源预留引用与待提交状态。同标识不同请求拒绝。跨任务复用不能依赖这个标识。
2. **在引擎外执行。** 提交状态与服务端令牌先持久化，再调用连接器。后端读写与本地目录没有共同事务。响应丢失先查令牌与任务号，不能确认时执行记录置为 `UNKNOWN`，由对账计时器继续核实，超过对账期限后由值班人员经[管理接口](../contracts/README.md#admin) `ResolveExecution` 落定。
3. **完成时。** 先校验暂存对象可读、全部页结束、内容摘要、结构和快照清单。仅当前租约持有者可提交，迟到尝试的孤立副本进入清理清单。按交付责任选择以下一种路径。
   - 查询交付由管理器在一次目录事务内写入输出身份、可用副本、最小依赖边、实际快照、资源结算依据、执行终态和提交事件，将 `CREATING` 经 `REGISTERING` 改为 `READY`，两步在同一事务内完成。
   - 代加工服务执行时只确认后端终态、资源结算依据和受限暂存回执。由 [PROCESSING-05](../../processing/capabilities/result-registration.md) 核实控制量后按[两阶段登记协议](dataset.md#registration)提交清单并确认。后端成功但退款关联放大金额时，仍应记录实际消耗，目录中不得多出一份可用派生结果。
4. **核验后。** 受限质量身份可核验待检版本。正式消费入口经 `CheckUse` 单独读取最新权限、质量记录、时效与用途。质量撤销不会改写数据内容，历史交付依然能定位当时的证据。
5. **停止使用。** 到期先停止新读并撤销缓存索引，按保留和合法依赖处理 `EXPIRED`、`ARCHIVED` 与 `DELETED`。写入失败落 `FAILED` 并回收自有残片。撤权优先于租约，未清理完成不能出具删除完成证明。

## 并发和容量边界

`data.query` 声明 `execution: async_capable`。期限内未完成时返回挂起结果，调用方用 `platform.get_task` 取终态，用 `platform.cancel_task` 请求取消。执行状态的全集和每条迁移的触发入口见[状态与迁移入口](../data-model.md#states)。

请求身份与尝试号分开，提交前保留扫描、并发和输出额度。父步骤已划出的预算不能被多个分支重复占用。命中硬上限后停止读取并核实中止状态，不能通过截断凑出完整结果。恢复程序按[运行控制规范](../../../platform/capabilities/orchestration.md#control)查原任务与清单。已提交则在重验权限后返回同一结果，确证失败后按剩余预算重试。

## 验收方法

丢弃首次提交响应并让租约过期。恢复者应找回同一个后端任务。并发接收两次完成信号后只有一份被采用的结果和一次用量结算。

将 4 行门店汇总分两页读取，第二页写完但续读事务未提交时崩溃。重放相同第二页仍只登记 4 行。若第二页附有第三页游标且已知尚有记录，上限也为 4，不能返回 `complete=true` 或可用数据集。

**关联检查**　[D03](../acceptance.md#check-d03) · [D04](../acceptance.md#check-d04) · [D08](../acceptance.md#check-d08)
