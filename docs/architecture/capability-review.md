# 80 项通用能力逐项评审与复核清单

[文档首页](../README.md) · [总体架构](README.md) · [架构决策与风险](review.md) · [业务场景](../scenarios/README.md) · [v0.4 修订决议](revision-v0.4.md) · [核验记录](../roadmap/verification.md#module-audit) · [八份工程设计评审](../engineering/README.md#review) · [领域包映射](../engineering/service.md#layout) · [逐模块交接](../engineering/service.md#handoffs) · [控制写权](../engineering/control.md#scopes) · [控制端口](../engineering/control.md#ports)

**结论**　保留 12 个领域服务的 72 个模块和 8 个平台模块。本轮最影响业务的缺口集中在服务交接处。即使每一步都返回成功，仍可能把错组的金额交给财务、让过期批准触发发送，或把未决回执记成经营成果。修订把业务含义、可使用范围和外部效果分别落到可查的责任记录上，沿用 24 个任务型 Skill 和 76 个领域工具名称。v0.4 另增 5 个平台工具，并按[修订决议](revision-v0.4.md)改正引用来源、执行模式和对象主责。80 个模块的编号、名称和分类计数不变。

**查阅方式**　以 `73efe91` 的设计稿为对照，每个模块选一项有业务后果的问题，记录原有风险、设计裁决及复核条件。点击模块可直接定位修订段落。分类按主要成因互斥计数，一项设计可能同时涉及多个风险。表中金额和日期均取自模拟业务或明确标出的变体，验收列描述期望行为。实际验证范围见[静态核验](../roadmap/verification.md#module-audit)。受 v0.4 裁决影响的 36 个模块，在“设计裁决”列末尾以“v0.4 另定”补充，部分在验收条件列补充可观察的行为。各模块的工作包与阶段归属见[模块映射](../roadmap/traceability.md#module-map)。

[优先验证的交接](#gates) · [逐项清单](#modules) · [契约与试点限制](#readiness)

<a id="gates"></a>

## 六个必须能停下来的业务步骤

| 业务试验 | 谁交付什么 | 何时停止，怎样恢复 |
| --- | --- | --- |
| [华东新客退款](../services/data/architecture.md#fixture)遇到跨期更正 | [SEMANTIC-04](../services/semantic/capabilities/measure-planning.md#boundary) 确定统计窗口和归属，[DATA-02](../services/data/capabilities/query-planner.md#boundary) 把口径编译为受控查询，[DATA-06](../services/data/capabilities/lineage.md#boundary) 查影响范围 | 把一笔成功退款改到支付前必须阻断净额。另把边界的 R4 前移一秒，累计净额从 695 变为 687 元，七日口径与支付毛额不变。两种变体分别从原样本开始 |
| [门店缺货 S04–S12](../scenarios/README.md#stockout)仍显示 8/100 | [PROCESSING-01](../services/processing/capabilities/plan-validation.md#boundary) 声明样本，[QUALITY-03](../services/quality/capabilities/dataset-validation.md#boundary) 核对实际键集，[ANA-02](../services/analytics/capabilities/sample-binding.md#boundary) 检查凭据是否覆盖本次分析 | 用一条重复记录顶替应在售的店品，明细仍有 200 行。缺键和重键应可定位，补齐后重验，原告警不能直接用于新样本 |
| [支付日报 P01–P13](../scenarios/README.md#payment)来源晚到 | [QUALITY-02](../services/quality/capabilities/readiness.md#boundary) 判断就绪，[MON-02](../services/monitoring/capabilities/observation.md#boundary) 记来源事故，[CP03](../platform/capabilities/orchestration.md#boundary) 控制恢复与汇合 | 41 版仅到 3/4，即使水位满足也不判经营下降。42 版补齐后，复用同一业务请求，重新绑定受影响分支。核清后才可比较 10% 与 8% |
| [支付日报 P17–P25](../scenarios/payment.yaml)待核表格进入日报 | [VIS-04](../services/visualization/capabilities/composition.md#boundary) 在隔离任务内组合，[QUALITY-05](../services/quality/capabilities/evidence-review.md#boundary) 验最终位置，[CP02](../platform/capabilities/authorization.md#boundary) 查授权和批准，[ACT-05](../services/action/capabilities/reconciliation.md#boundary) 查外部效果 | P19 通过只覆盖冻结报告。P21 再核消息，临发变更受众则停发。提交后丢响应只查原操作，受理仍须等送达证据 |
| [投放 C01–C16](../scenarios/README.md#campaign)从推荐转为执行 | [DEC-04](../services/decision/capabilities/optimization.md#boundary) 保留候选覆盖，[RUL-04](../services/rule/capabilities/evaluation.md#boundary) 绑定事实裁决，[DEC-06](../services/decision/capabilities/decision-record.md#boundary) 登记选择，[ACT-04](../services/action/capabilities/dispatch.md#boundary) 执行获准参数 | C06 只能试算，C14 重取正式依据。另演练将 4 万和 4 万调成 5 万和 3 万，任一串行次序都会超支或低于 900 人。若要求全程达标，目标端无法整体切换就禁止提交 |
| [复盘 C17–C23](../scenarios/campaign.yaml)进入共享资料 | [MEM-05](../services/memory/capabilities/outcome.md#boundary) 核实执行范围，[KNOW-06](../services/knowledge/capabilities/publication.md#boundary) 控制发布，[MEM-06](../services/memory/capabilities/case-governance.md#boundary) 追踪撤回，[CP08](../platform/capabilities/evaluation.md#boundary) 检查评测样本 | 使用率 97.5% 有证据，1,210 个归属用户不能证明增量。发布后索引仍待建，撤权先停止读取，旧索引完成也不能恢复。评测用例另验授权 |

**交接时分别确认含义、证据、许可与效果**　先由领域负责人说明数字含义和输入范围，再由核验方说明证据能支持什么结论。消费入口核对当前主体、用途、受众及所需批准。已尝试对外操作时，须按目标端的可信证据核实成功、失败或部分生效。Agent 串接这些步骤，不能自行补造前置事实。

<a id="modules"></a>

## 逐项清单

**交叉 13 项**指多方重复裁决或遗漏交接，**边界 17 项**指适用范围或责任归属不清，**遗漏 15 项**指缺少分支或受影响对象，**一致性 15 项**指不同模型、示例或规则互相矛盾，**可实施性 20 项**指在并发、恢复或真实数据下缺少可执行判据。

[平台共用能力](#platform) · [语义服务](#semantic) · [数据服务](#data) · [数据加工服务](#processing) · [质量服务](#quality)

[分析服务](#analytics) · [规则服务](#rule) · [监控服务](#monitoring) · [决策服务](#decision) · [展示服务](#visualization)

[交付与执行服务](#action) · [知识服务](#knowledge) · [记忆与反馈服务](#memory)

<a id="platform"></a>

### 平台共用能力

[服务设计](../platform/README.md) · [验收设计](../platform/acceptance.md)　　平台控制跨域使用条件，领域系统对本域事实负责。审查发布、等待、重试与追责时，先找出每个状态由谁提交，确认一次重试没有多出一份业务效果。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [CP01 能力目录与发布](../platform/capabilities/registry.md#boundary)<br>一致性 | 只按业务生效日解析发布版本，历史运行可能选到后来登记的定义 | 按可知时间、环境、适用域和流量组固定生效清单。v0.4 另定定义的生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 只归本模块，内容评审状态归领域，定义版本经 `platform.list_refs` 发现 | 七月追溯修订后，六月原视角仍得 A，获准重算才用 B。`platform.list_refs` 只列调用者获准选择的版本，领域工具返回的生效状态与本模块一致 |
| [CP02 身份与授权](../platform/capabilities/authorization.md#boundary)<br>交叉 | 访问权、检查证据和业务批准可能被当作同一份放行凭据 | 分开核实三项决定，按最终受众和组合披露风险再检查。v0.4 另定接入层是本模块的入口流水线。质量门的强制只在消费入口经 `CheckUse` 完成，并单向读取质量服务的 `GetAttestation`。授权判定、使用许可和审批占用分为三组表与端口 | 批准原群后新增一人即停发，跨宿主相减可识别单人的结果也受限。跳过质量检查直调消费工具返回 `QUALITY_BLOCKED`，同一批准只被占用一次 |
| [CP03 任务编排](../platform/capabilities/orchestration.md#boundary)<br>可实施性 | 补数、取消和超时可能同时恢复等待，汇合时还会混入旧分支 | 按运行及等待版本裁决，变更依赖后重建受影响的计划分支。v0.4 另定直调不经过本模块，只有托管任务和挂起操作建立记录。首期基线为 PostgreSQL 任务表、事务型 Outbox 和独立 Worker，业务语义端口与引擎适配端口分开 | 新渠道明细不能配旧总计，重复唤醒最多产生一代新计划。挂起操作返回 `PENDING` 与 `task_ref`，经 `platform.get_task` 取得的终态通过原工具的输出校验 |
| [CP04 调度与事件](../platform/capabilities/events.md#boundary)<br>边界 | 筛选后的事件流没有连续修订，消费者可能永久等待或跳过漏投 | 分别记录传输进度、权威修订和订阅范围，核实缺口后再推进。v0.4 另定各域在本域库内持有 Outbox，本模块只拥有投递协议与收件去重。事件类型登记在各服务目录的 `events` | 收到修订三要先证实二仅为内部备注，同号异文隔离且不重复通知。投递至少一次，同一排序键内按修订号有序，消费方按事件标识去重 |
| [CP05 计算与资源](../platform/capabilities/resources.md#boundary)<br>可实施性 | 累加后端累计读数会重复计费，提前归还预留可能超额 | 按作业与周期计量增量，区分并发槽位、待结费用和业务资金 | 以 GiB 计，已结 2、预留 6，累计读数 2、3、3 后已结 5、待结 3 |
| [CP06 对象与血缘](../platform/capabilities/lineage.md#boundary)<br>遗漏 | 撤回完成后才到达的依赖关系可能漏掉派生物和新受众 | 注册时核对父版本，按目标和新增范围继续处置。v0.4 另定本模块是唯一的跨域血缘索引，由生产方提交后登记，数据域内依赖由 DATA-06 提供 | 迟到报告及缩略图均拒读，新发现一组接收人仅补这一组 |
| [CP07 审计与运行观测](../platform/capabilities/audit.md#boundary)<br>边界 | 运行创建前的拒绝缺少审计对象，远端最大序号还可能掩盖漏归档 | 入口记录最少必要事实，归档用连续水位，本地不可持久时停提交。v0.4 另定单项直调由本模块记一条调用记录并生成 `call_id`，访问记录和组合披露台账归本模块 | 顺序 41、43、43、42 先停在 41，补齐才到 43，不虚构运行号。直调没有 `run_id` 也能按 `call_id` 追到主体、用途和结果 |
| [CP08 评测与变更](../platform/capabilities/evaluation.md#boundary)<br>交叉 | 评测成绩和启用权限混合，跳过隔离试验仍可能显示全通过 | 评测绑定完整必测集和发布范围，CP01 单独核实后启用。v0.4 另定评测集及样本处置归本模块，记忆服务只发撤回事件 | 外发拒绝项未测时 19/20 为不完整，更换目标后原评测不适用。收到 `memory.case.withdrawn` 后回报处理进度，未回报不计为已清除 |

<a id="semantic"></a>

### 语义服务

[服务设计](../services/semantic/README.md) · [验收设计](../services/semantic/acceptance.md)　　口径、成员归属和计算粒度必须能从业务问题追到查询计划。复用 DWS 或 ADS 时，证明应覆盖本次筛选和下钻所需的最细粒度。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [SEMANTIC-01 定义目录与发布](../services/semantic/capabilities/definition-registry.md#boundary)<br>一致性 | 追溯修订与业务生效日重叠时，旧报表可能误取新定义 | 先锁定可知截止对应的完整激活代次，再按业务日选版。v0.4 另定本模块只拥有定义内容的 `DRAFT`、`IN_REVIEW`、`APPROVED`，生效状态读自 CP01 | 七月九日追溯修订不改变八日复盘，跨版回算另验许可 |
| [SEMANTIC-02 术语检索与角色解析](../services/semantic/capabilities/term-resolution.md#boundary)<br>边界 | 成员过滤与维度分组共用响应，缺失成员码可能扩大范围 | 按原请求校验返回的角色和成员码，区分分组与成员筛选 | 华东过滤缺 EAST 时停止，纯收货大区分组仍可继续 |
| [SEMANTIC-03 关系与时点推导](../services/semantic/capabilities/inference.md#boundary)<br>可实施性 | 先按支付时间筛关系会遗漏缩短原区间的更正记录 | 先按可见截止应用替换与撤销，再按事件时点核实唯一归属 | 区划调整零点命中新区，缺新区时未知，旧区不得重新生效 |
| [SEMANTIC-04 粒度与度量分解](../services/semantic/capabilities/measure-planning.md#boundary)<br>边界 | 没有明确客户月门槛施加在逐笔、客户还是渠道汇总层 | 按客户月求达标集合再筛原支付，分母保留筛选前全体 | 月门槛 150 元只选 C5，双渠道合计 180 元，占比 180/330 |
| [SEMANTIC-05 映射匹配](../services/semantic/capabilities/mapping.md#boundary)<br>遗漏 | 只核实月总额会放行互相抵消的渠道错分和未经证明的下钻 | 按最细承诺键验证映射，限定证明范围及对象版本。v0.4 另定映射单向引用 `asset_ref`，数据资产不内嵌映射，反查经 CP06 | 两渠道分别错记正负十元，即使总额相同也不得用于拆解 |
| [SEMANTIC-06 逻辑计划与解释](../services/semantic/capabilities/logical-plan.md#boundary)<br>交叉 | 共用输入快照无法证明整体与渠道分支筛选集合一致 | 计划组先比较共同业务范围，再由执行器核对实际快照。v0.4 另定语义只保存 `logical_plan_ref` 及其与 `query_ref` 的关联，`query_ref` 由数据侧签发 | 渠道支路独加 App 条件时阻断合并，不能解释整体变化。定义变更事件到达后，相关 `query_ref` 在数据侧失效，语义侧不另存计划状态 |

<a id="data"></a>

### 数据服务

[服务设计](../services/data/README.md) · [验收设计](../services/data/acceptance.md)　　资产承诺、物理对象和数据集版本分别管理。拿到一页、读完上游、登记为可引用数据集是三个可以独立失败的步骤。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [DATA-01 来源与资产目录](../services/data/capabilities/catalog.md#boundary)<br>一致性 | 原生对象与资产共用唯一约束，无法安全表达同表多份供给 | 分离物理对象代次和资产绑定，独立核实用途与承诺。v0.4 另定资产不内嵌 `mapping_ref` 或语义引用 | 同名视图重建后旧绑定失效，城市认证不能覆盖全试点 |
| [DATA-02 物理规划与编译](../services/data/capabilities/query-planner.md#boundary)<br>遗漏 | 先筛退款窗口会把早于原支付的成功退款误作未发生 | 匹配后先验证时间有效，再筛右开截止并保留异常键。v0.4 另定本模块签发并保存 `query_ref`，吊销和到期只在数据侧。取数模板登记为 `query_template_ref` | R2 提前到支付前阻断净额，落在截止点则 C5 净额 160 元。同一 `query_ref` 只有数据侧一份状态，明细模板路径不要求发布清单和映射引用 |
| [DATA-03 读取执行与快照](../services/data/capabilities/query-executor.md#boundary)<br>可实施性 | 接收页与续读点分离会重复计数，行数等于上限难辨截断 | 同事务登记页清单与游标，独立要求源端结束证据 | 第二页重投仍为四行，确认尚有第三页时不得签出完整版本 |
| [DATA-04 文件读取与受限探查](../services/data/capabilities/file-reader.md#boundary)<br>边界 | 表格显示样式可能伪造业务键，多列异常可能重复扣行 | 区分原生单元格类型和显示值，按源行计数并留列级诊断 | 数值伪装文本编号且金额错误，异常行一条、诊断两条 |
| [DATA-05 数据集登记与生命周期](../services/data/capabilities/dataset.md#boundary)<br>可实施性 | 回收和续用并发时仅凭位置删除，迟到请求可能误删新版 | 按修订号关闭新读，核实共享占用并按物理代次清理。v0.4 另定本模块是数据集版本的唯一登记方，增加 `REGISTERING` 与 `QUARANTINED` | 旧删除回执丢失重试，同名路径下新代次仍能正常读取。生产方清单未提交的版本停在 `REGISTERING`，不能被消费 |
| [DATA-06 血缘与影响查找](../services/data/capabilities/lineage.md#boundary)<br>遗漏 | 只跟踪命中行会漏掉从截止点外改到窗口内的退款 | 登记未命中与筛选依赖，按更正前后范围反查受影响版本。v0.4 另定本模块只维护数据域内依赖并向 CP06 提供，`data.get_lineage` 读取 CP06 索引，访问记录归 CP07 | R4 前移一秒使累计净额变为 687 元，七日净额和毛额不变 |

<a id="processing"></a>

### 数据加工服务

[服务设计](../services/processing/README.md) · [验收设计](../services/processing/acceptance.md)　　加工定义输入如何变成新样本，复用数据服务的物理执行能力。核查每笔输入最终保留、折叠、排除或隔离到哪里，验证登记只发生一次。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [PROCESSING-01 样本契约与计划校验](../services/processing/capabilities/plan-validation.md#boundary)<br>边界 | 把运行时真实键缺失当成静态预检即可证明的事实 | 预检绑定角色、时点及闭合证据，执行按日核对两侧键集 | 去掉日期预检失败，二百行中一缺一重须在汇总前阻断 |
| [PROCESSING-02 单表转换与去重](../services/processing/capabilities/transform.md#boundary)<br>遗漏 | 单表行数守恒缺少折叠项，筛选还可能隐藏同版冲突 | 筛选前比对完整载荷，按原始投递首次退出步骤归类 | 五条投递保留两条，排除、隔离和折叠各一条，停止正式交付 |
| [PROCESSING-03 关系匹配](../services/processing/capabilities/join.md#boundary)<br>一致性 | 简单要求右侧键唯一会拒绝同一城市多段有效区划 | 可见修订生效后按事件定位历史区间，逐笔核对唯一归属 | 零点前后分属两区，旧区间多留一秒导致双重命中即阻断 |
| [PROCESSING-04 聚合与透视](../services/processing/capabilities/aggregate.md#boundary)<br>遗漏 | 透视只看非空数量和总数，无法发现店群列被调换 | 区分明细缺值与空组，按批准映射反向核对逐格原值 | 城市五对与县域三对互换后合计仍为八，须定位两个差异 |
| [PROCESSING-05 控制量、提交与保存](../services/processing/capabilities/result-registration.md#boundary)<br>交叉 | 自动登记与另存共用变换标识时，易将财务副本指回母本 | 按操作种类区分稳定登记键，另存单独冻结目标和期限。v0.4 另定加工只拥有变换计划和运行记录，派生版本经 DATA-05 登记。`processing.create_dataset` 为托管模式 | 保存回执丢失后仅有母本和一份副本，相同意图改期限拒绝。宿主的工具发现中没有 `processing.create_dataset` |
| [PROCESSING-06 受控代码转换](../services/processing/capabilities/sandbox.md#boundary)<br>可实施性 | 结构与退出码正确仍可能换算错商品，登记前审批也会失效 | 进程外按审核样本逐键复算，登记时再验批准与撤销代次 | 两种商品合计四十八件但分项不符，或提交前撤销，均隔离 |

<a id="quality"></a>

### 质量服务

[服务设计](../services/quality/README.md) · [验收设计](../services/quality/acceptance.md)　　质量人员独立签发检查事实。受众改变、证据失效或适用范围缩小时，由使用方重新申请决定，不能直接沿用上一份通过记录。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [QUALITY-01 检查集选择](../services/quality/capabilities/requirements.md#boundary)<br>边界 | 探索容差可能被沿用到财务，重复检查又可能被误当作完整覆盖 | 逐项合并强制要求，按用途和精度核实已有证据 | 净额差一分可满足探索要求，财务零容差仍阻断 |
| [QUALITY-02 来源就绪](../services/quality/capabilities/readiness.md#boundary)<br>交叉 | 物理分区齐备与发布单元完整被混用，缺水位时容易套用执行时间 | 区分真实观察水位、分区清单与预期发布单元，键归属交给结构检查 | 水位已达但缺一天的 B 渠道仍记 3/4，补齐后核实新快照 |
| [QUALITY-03 结构、键和覆盖](../services/quality/capabilities/dataset-validation.md#boundary)<br>遗漏 | 控制总量与行数一致仍可能把成员分到错误组 | 按权威成员键和角色对照归属，分开报告缺失、重复与错组 | 两位付款人交换渠道后四行总量不变，仍需定位两个错组 |
| [QUALITY-04 独立复算与对账](../services/quality/capabilities/reconciliation.md#boundary)<br>一致性 | 比较方可指回基准，或利用多组差额相互抵消 | 解析真实版本并逐对逐键计算，记录可独立验证的范围 | 两单各差 +100 分和 −100 分，净差为零但绝对差合计 200 分，联合对账阻断 |
| [QUALITY-05 成品证据与受众](../services/quality/capabilities/evidence-review.md#boundary)<br>交叉 | 核过计算或报告容易被误用为已核过最终消息和接收人 | 复核冻结成品的每处主张、嵌入组件、渠道转换和实际受众 | 日报通过后消息截断限定词仍要拦截，原渠道表不能单独外发 |
| [QUALITY-06 判定、适用性与撤销](../services/quality/capabilities/validity.md#boundary)<br>可实施性 | 部分替代或迟到撤销可能让旧的全量凭据重新可用 | 按范围关闭旧依据，提交与消费均核对权威修订，明确冲突处理。v0.4 另定本模块只签发和撤销结论，并提供只读内部接口 `GetAttestation`。质量服务自身的调用只用 `Authorize` | A 撤销、B 独立复检通过时仅可按授权用 B，全站请求仍拒绝 |

<a id="analytics"></a>

### 分析服务

[服务设计](../services/analytics/README.md) · [验收设计](../services/analytics/acceptance.md)　　方法必须说明适用样本与可支持的结论。重点核查分母、连续事件的归属、预测当时能看到的输入，以及分批结果能否被安全引用。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [ANA-01 方法目录](../services/analytics/capabilities/method-registry.md#boundary)<br>边界 | 日比率方法兼容第二版契约，可能被误用于月去重 | 方法声明生效粒度，按窗口另验去重范围和证据。v0.4 另定统计方法版本只归本模块，监控的检测方法也在此定版。内联的 `study` 由本模块登记并返回 `study_ref` | 两天三条访客日仅两人，缺月去重拒算，有证明得 50% |
| [ANA-02 绑定与检查](../services/analytics/capabilities/sample-binding.md#boundary)<br>交叉 | 试点门店替换一对库存记录仍能通过分组总量核对 | 逐日核验质量凭据的键集合、有效范围和分组归属 | 下架商品顶替在售商品，虽仍为 8/100 却因多缺各一对阻断 |
| [ANA-03 描述与路径计算](../services/analytics/capabilities/descriptive.md#boundary)<br>可实施性 | 同一访客多次下单，逐步取首次事件会漏掉后续付款 | 保留各订单可达前缀，按同键和有效顺序取首条完成路径 | 第二单支付仍为 5 → 3 → 2，改付未提交订单仅 1 人完成 |
| [ANA-04 估计与推断](../services/analytics/capabilities/inference.md#boundary)<br>一致性 | 检验能选单侧，区间却要求有限双端，方向未绑定 | 固定处理减对照及双侧区间，单侧置信限拒绝套用 | 预设右尾约 0.1361，事后将原双侧研究改方向被拒绝 |
| [ANA-05 模型执行](../services/analytics/capabilities/model-execution.md#boundary)<br>遗漏 | 月前预测引用上月终值作基线，可能使用事后才发布的数据 | 基线锁定预测当时可见的快报，另存事后核准的真值 | 五月快报 110 终值 120 迟发，六月基线误差 30，三期合计 50 |
| [ANA-06 结果与证据](../services/analytics/capabilities/evidence.md#boundary)<br>可实施性 | 预测与回测分批登记中断后可能跨尝试拼接结果 | 以计划、执行代次和角色登记，全部齐备才原子提交清单 | 第二份失败时零份公开，迟到文件不能混入新代次成功结果 |

<a id="rule"></a>

### 规则服务

[服务设计](../services/rule/README.md) · [验收设计](../services/rule/acceptance.md)　　语义声明“事实如何定义”，政策负责人决定“依据这些事实如何裁决”。评分、历史回放、模拟比选和正式判定分别保存，后续操作按用途取证。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [RUL-01 政策编译与静态检查](../services/rule/capabilities/compiler.md#boundary)<br>可实施性 | 缺货规则的零分母与小样本条件相交，调序可能吞掉未知分支 | 按已批准顺序验证每条可达范围，编译摘要锁定顺序 | 基期零对命中未知，改为一对才报样本不足，调序稿拒审 |
| [RUL-02 版本解析](../services/rule/capabilities/version-selection.md#boundary)<br>边界 | 地区与渠道分别发布重叠政策时可能同时覆盖同一客户 | 按政策和裁决用途共享日历修订，核实成员交集与覆盖顺序 | 两笔同修订发布仅一笔成功，旧判断仍可查原日历 |
| [RUL-03 事实核验与绑定](../services/rule/capabilities/fact-binding.md#boundary)<br>遗漏 | 仅有近期无领取证明，原事实状态无法区分两版冷却资格 | 单列无领取证明的覆盖区间、主体和同类券范围。v0.4 另定内联的 `fact_bindings` 由本模块校验并登记事实包，返回 `facts_ref` | 连续七天无领取只通过七天政策，少一秒则仍未知。同时传 `facts_ref` 与 `fact_bindings` 被拒绝 |
| [RUL-04 条款求值与裁决](../services/rule/capabilities/evaluation.md#boundary)<br>一致性 | 硬禁发状态未知时，未说明如何保留其他已知拒绝理由 | 按例外能否推翻已知结论裁决，区分未知与短路未求值。v0.4 另定公开工具 `rule.evaluate` 与内部接口 `EvaluateBatch` 是同一用例的两个投影，规则不回调监控 | 已知分层不符可拒绝，不得虚构禁发命中或放行候选 |
| [RUL-05 评分与约束交付](../services/rule/capabilities/scoring.md#boundary)<br>交叉 | 评分结果如何进入后续规则不清，易用显示分值判门槛 | 新事实绑定评分凭据与未舍入分项，按原精度判定。v0.4 另定约束集 `constraint_set_ref` 只由规则服务产出 | 总分 64.994 显示 65.0 仍不命中，恰为 65 才命中 |
| [RUL-06 试算、回放与差异报告](../services/rule/capabilities/replay.md#boundary)<br>一致性 | 对照验证未完成仍可携带矩阵，新增已知者易误计政策影响 | 仅完整有效对照返回矩阵，按两侧确定性分互斥人群 | 补证后新版五人符合，双侧已知且改变资格仍仅两人 |

<a id="monitoring"></a>

### 监控服务

[服务设计](../services/monitoring/README.md) · [验收设计](../services/monitoring/acceptance.md)　　先固定要观察的业务窗口，再区分缺数、指标不可比和经营异常。事故修订、订阅投递、外部动作各有自己的状态和去重依据。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [MON-01 定义与窗口](../services/monitoring/capabilities/window.md#boundary)<br>一致性 | 模块按定义版本生成窗口身份，与数据模型唯一键相冲突 | 按逻辑监控和业务边界登记，改日历另查重叠与空档。v0.4 另定创建与停用监控为托管模式 | 零点切版后次晨仍跑旧窗，提前十八小时切换被拒 |
| [MON-02 观测与完整性](../services/monitoring/capabilities/observation.md#boundary)<br>边界 | 合法空样本、缺分区和质量接口超时缺少明确状态映射 | 按截止时已提交观测和事故修订分别读取，再映射原因 | 零分母不可比，缺分区受阻，历史查询不见未来接手 |
| [MON-03 检测与分级](../services/monitoring/capabilities/detection.md#boundary)<br>可实施性 | 变化点惩罚未锁定平方单位，切换比率会改变检测结论 | 方法登记残差与损失单位，误差和惩罚同比例换算。v0.4 另定检测方法版本归分析服务的方法目录，本模块只保存引用和检测运行记录 | 改善九对惩罚四选第九日，惩罚恰为九不报变化 |
| [MON-04 事故与恢复](../services/monitoring/capabilities/incident.md#boundary)<br>遗漏 | 接手提交与超时升级并发时，过时提醒可能继续发出 | 按确认轮次与事故修订核实，发送前复核接手状态 | 接手先提交则无超时事件，后提交也抑制未发催办 |
| [MON-05 订阅与路由](../services/monitoring/capabilities/subscription.md#boundary)<br>交叉 | 只订阅开启的消费者无法区分漏投与未订阅的后续修订 | 按原选定范围核对事故事件，隔离同号异载荷副本。v0.4 另定订阅为托管模式，经具名流程完成 | 撤销后迟到的开启不建单，未订阅修订不造成永久等待 |
| [MON-06 补数与更正](../services/monitoring/capabilities/corrections.md#boundary)<br>可实施性 | 七日更正未区分源日与被影响业务日，也缺少并发提交条件 | 按各观测窗判断追溯范围，提交前比对输入及事故修订 | 八日超期转人工，十五日作为下游仍须改判预警 |

<a id="decision"></a>

### 决策服务

[服务设计](../services/decision/README.md) · [验收设计](../services/decision/acceptance.md)　　决策负责在获准约束内评估备选项，业务负责人记录选择。可行、最优、已选、已批和已生效分别需要证据。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [DEC-01 问题登记和绑定](../services/decision/capabilities/problem.md#boundary)<br>边界 | 账户余额没有区分追加与替换，重复扣占用会误判无解 | 冻结台账口径，仅加回能原子替换的已占用部分。v0.4 另定内联的 `problem` 由本模块登记问题版本并返回 `problem_ref` | 上限 8 万、可替换 6 万、余额 1 万时只能配 7 万，承压最高 866 人 |
| [DEC-02 约束与判定](../services/decision/capabilities/constraints.md#boundary)<br>交叉 | 计划事实尚无候选，不能单独证明所选档位合规 | 条款解析、派生候选事实、执行前正式核验分别绑定。v0.4 另定本模块只把规则产出的约束集投影为求解器形式，不另建约束 | 5 万和 3 万单项试算达标不代表有执行权，6 万和 2 万少 46 人须拦截 |
| [DEC-03 情景计算](../services/decision/capabilities/simulation.md#boundary)<br>一致性 | 重复返回基准分片也能凑齐数量，遗漏承压情景 | 按请求键和环境集合逐项核对，复用计算但保留每个请求键 | 收到两条基准一条乐观仍不能完成，补齐承压后恢复 930 人 |
| [DEC-04 候选生成与优化](../services/decision/capabilities/optimization.md#boundary)<br>可实施性 | 恢复分片只看总行数，或只证明主目标就声称最优 | 检查组合键分区和覆盖证明，逐级核验并列决胜。v0.4 另定 `decision.optimize` 返回 `search_ref`，不代表建议或选择 | 漏掉 5 万和 3 万、重复 4 万和 4 万，虽有 25 行仍无法证明最优，补齐才证实 1,250 人 |
| [DEC-05 财务、风险与比较](../services/decision/capabilities/assessment.md#boundary)<br>边界 | 不同对照下成本正负及多条风险联合概率缺少计算说明 | 按本方案减对照计算三项金额，联合违约按样本并集。v0.4 另定 `decision.compare_strategies` 返回的 `decision_ref` 表示建议，承压余量只在 `decision.evaluate_risk` 计算一次 | 同额净贡献多 3000 元而差额回报为空，旧草案对照标负成本 |
| [DEC-06 方案登记与复核](../services/decision/capabilities/decision-record.md#boundary)<br>遗漏 | 建议中的推荐项可能被误当成业务选择并沿用旧审批 | 独立记录获选项和前一代次，冲突操作先查原账。v0.4 另定业务选择登记为 `choice_ref`，执行入口只接受 `choice_ref` | 并发选 5 万和 3 万与 4 万和 4 万只有一项生效，旧批准不能绑定另一项。用 `search_ref` 或 `decision_ref` 请求执行被拒绝 |

<a id="visualization"></a>

### 展示服务

[服务设计](../services/visualization/README.md) · [验收设计](../services/visualization/acceptance.md)　　展示对实际呈现给读者的每处数字和文案负责，覆盖正文、图形、替代文本和导出格式。成品核验与发送授权按具体版本另行判断。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [VIS-01 模板目录](../services/visualization/capabilities/template-registry.md#boundary)<br>边界 | 必填相对变化遇到基期为零会制造误报或阻塞有效工单 | 区分基期分子为零与分母为零，仅在明确原因时显示替代文案。v0.4 另定未指定 `template_ref` 时由服务端按产物类型选默认模板 | 由 0/100 升至 8/100 仍预警，若基期 0/0 则不得套用工单 |
| [VIS-02 内容绑定](../services/visualization/capabilities/evidence-binding.md#boundary)<br>遗漏 | 只从论断清单检查正文，可能漏掉复制错期的无障碍摘要 | 从实际成品反查每个位置并核对绑定、原值及格式 | 正文当期 8% 而摘要仍写 10% 时阻断，即便基期恰为 10% |
| [VIS-03 图表与表格](../services/visualization/capabilities/components.md#boundary)<br>可实施性 | 图形能同时省略两个系列参数，同一天多行竞争同一位置 | 按横轴原键和系列键核对唯一性，禁止覆盖或擅自汇总 | 两日两渠道正常显示四个标记，移除渠道系列时拒绝作图 |
| [VIS-04 内容组合](../services/visualization/capabilities/composition.md#boundary)<br>交叉 | 待核渠道表进入日报排版与独立组件先复核的要求冲突 | 限定同一授权任务内隔离组合，整稿逐位置覆盖嵌入证据。v0.4 另定内联的 `claims` 由本模块登记论断集，返回 `claims_ref` 与论断清单引用 | 整稿复核通过不解锁原表，单独打开或跨任务仍须独立检查 |
| [VIS-05 文件适配与检查](../services/visualization/capabilities/export.md#boundary)<br>一致性 | 工作簿回读数值相同，仍可能把百分点误显示为百分比 | 分别核对单元格原值、类型和按目标格式显示的单位 | 数值负 2 错显为负 200% 时文件隔离，报告仍按原权限使用 |
| [VIS-06 产物与访问](../services/visualization/capabilities/artifact-access.md#boundary)<br>可实施性 | 以事件号全局去重会漏掉同一撤回事件的多个派生产物 | 接收事件与逐项处置分开去重，实时检查依赖并记录进度。v0.4 另定本模块订阅 `memory.case.withdrawn` 并回报处理进度 | 撤回报告后中断，摘要和工作簿即刻拒读，恢复后三项各记一次 |

<a id="action"></a>

### 交付与执行服务

[服务设计](../services/action/README.md) · [验收设计](../services/action/acceptance.md)　　先问目标系统能证明何种效果，再决定允许哪种提交。登记、批准占用、发出请求、确认效果和补救应能逐项核对。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [ACT-01 目标能力目录](../services/action/capabilities/target-registry.md#boundary)<br>边界 | 工单成功条件未明确核实独立证据链接及标题 | 按目标能否核实每个获批字段准入，单独核对链接指向 | 同名工单链接被改指最新页，查明偏差后记部分完成 |
| [ACT-02 意图与授权核验](../services/action/capabilities/command-validation.md#boundary)<br>交叉 | 审批已占用后排队，依赖先过期可能被误作仍有提交权 | 按最早期限和现行撤销状态复查授权、内容与披露范围。v0.4 另定交付意图由本模块经 `RegisterIntent` 登记和保存，编排器只是提交方，模型和宿主不能填写 `intent_ref` | 正文核验先到期停止，补检时批准已到期仍零提交 |
| [ACT-03 操作登记与并发](../services/action/capabilities/operation-ledger.md#boundary)<br>可实施性 | 跨库批准已扣但操作尚未落账，重复请求可能再次占用 | 先按双键登记命令，由唯一占用方绑定并按原请求恢复。v0.4 另定全部消费入口汇聚到本模块，首期由 CP02 的审批占用账原子占用，经 `ApprovalClaimPort` 可切换到企业审批系统 | 批准响应丢失后只补登记一次，两键错绑不消耗次数 |
| [ACT-04 目标提交](../services/action/capabilities/dispatch.md#boundary)<br>一致性 | 按分项独立提交会让要求同时生效的预算产生违规中间态 | 同组共用一次条件提交和目标键，分别核实渠道效果。v0.4 另定全部执行工具为托管模式，按已启用渠道逐个放行 | 各 4 万切到 5 万与 3 万，先调一边会超额或只剩 846 人，拒绝拆写。自主模式的宿主发现不到执行工具，按名称直调被拒绝 |
| [ACT-05 回执与对账](../services/action/capabilities/reconciliation.md#boundary)<br>遗漏 | 一份预算回执覆盖多个渠道，单一外部事件号难逐项归并 | 原始证据一次登记并关联多个分项，同号异载荷隔离 | 重复回执仍只计八万元，第二份同号异金额触发对账 |
| [ACT-06 撤权与补救](../services/action/capabilities/remediation.md#boundary)<br>可实施性 | 连续更正与旧事件重投可能产生多份补救并发出旧数字 | 依据纠错版本去重，按原操作与目标复核当前提案 | 9.8% 版本替代 8.3%，旧修订重到不恢复待发旧稿 |

<a id="knowledge"></a>

### 知识服务

[服务设计](../services/knowledge/README.md) · [验收设计](../services/knowledge/acceptance.md)　　知识服务把可见资料转为有出处和适用时间的证据。同步、可查、可以引用、已核实四个结论分别取证。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [KNOW-01 来源同步](../services/knowledge/capabilities/source-sync.md#boundary)<br>遗漏 | 正文补齐前若顺序等待，已撤权内容仍能被检索 | 内容同步和权限核实分别推进，收紧权限立即封禁 | 先到撤权 42 再到正文 41，补齐后旧文仍不可查 |
| [KNOW-02 内容解析与索引](../services/knowledge/capabilities/indexing.md#boundary)<br>可实施性 | 词项与向量索引分批切换，命中可能指向不同版原文 | 按批次隔离构建，核实所有必需通道再切换读取指针 | 词项到批次八、必需向量仍为七时不得发布八或混读 |
| [KNOW-03 可见候选检索](../services/knowledge/capabilities/retrieval.md#boundary)<br>边界 | 来源同步完成容易被解释为已搜全相关证据 | 区分同步范围、候选截断和原文查证，否定结论需覆盖证明 | 更正公告排第 101 时不能据前 100 条声称无更正 |
| [KNOW-04 引用解析](../services/knowledge/capabilities/citations.md#boundary)<br>一致性 | 按长度截取可能丢失否定词，多个短摘还会合计超限 | 固定原文版本和定位单位，核实语义完整性及整次摘录额度 | 只能将“并未全量”截为“全量”时拒绝引用 |
| [KNOW-05 事实与事件](../services/knowledge/capabilities/timeline.md#boundary)<br>一致性 | 先按业务窗口筛选可能让被更正的旧事实再次命中 | 先按可知截止确定修订，再检验业务时间交集 | 同一时段按九日证据命中，十日查到生效时间后移则不命中 |
| [KNOW-06 案例发布与撤回](../services/knowledge/capabilities/publication.md#boundary)<br>可实施性 | 案例已获批但索引尚未完成，迟到任务可能恢复撤回内容 | 停用发布版本后核对在途任务、批准占用和派生副本。v0.4 另定知识依赖记忆，反向不调用。撤回经事件 `memory.case.withdrawn` 到达。`knowledge.publish_case` 为托管模式 | 发布后立即撤回再补交旧索引结果，读者仍查不到原文 |

<a id="memory"></a>

### 记忆与反馈服务

[服务设计](../services/memory/README.md) · [验收设计](../services/memory/acceptance.md)　　记忆与反馈服务保留获准的上下文、意见和复盘依据。更正由原责任域完成，案例发布与评测复用各自核对新增用途。

| 模块与主类 | 原有风险 | 设计裁决 | 可观察的验收条件 |
| --- | --- | --- | --- |
| [MEM-01 留存与复用许可](../services/memory/capabilities/retention.md#boundary)<br>边界 | 许可服务超时时，先写不可见正文也可能违反保存约束 | 落盘、派生和召回分别取证，保留期取适用上限中的最短值 | 没有保存依据时正文零写入，请求九十天而只许可七天则七天到期 |
| [MEM-02 摘要与显式偏好](../services/memory/capabilities/context.md#boundary)<br>可实施性 | 偏好首次创建、并发修改及重试混在一起会覆盖新值 | 按偏好字段独立定版，先查原请求再核对前版 | 甲提交第三版后重试返回原结果，乙仍基于第二版修改应冲突 |
| [MEM-03 召回与历史索引](../services/memory/capabilities/recall.md#boundary)<br>一致性 | 历史索引可见时间、当前显式偏好与现行许可混用 | 历史检索同时核对当时已知与今天可读，翻页重验权限 | 八日运行十日才入索引，九日视角查不到，撤权后旧游标失效 |
| [MEM-04 反馈与处置](../services/memory/capabilities/feedback.md#boundary)<br>交叉 | 多位读者反馈同一错误，可能多次更正并向相同受众重复发送 | 独立受理、共用受限核查，原领域更正，交付服务另核通知意图 | 两条异议分别可追踪，695 元纠正为 645 元只生成一个更正版本 |
| [MEM-05 措施复盘](../services/memory/capabilities/outcome.md#boundary)<br>边界 | 受理、部分执行、费用成熟和策略增量容易被记为同一个成功 | 每个操作和观察目标分别绑定核实范围、观察期与证据 | 实投 7.8 万除以 8 万得 97.5%，仅搜索确认实施时按其范围算 98%，增量仍未知 |
| [MEM-06 候选与撤回](../services/memory/capabilities/case-governance.md#boundary)<br>遗漏 | 只清理在线记忆会漏掉案例、评测和离线副本 | 按请求、目标、位置和处置代次跟踪，各责任方独立回执。v0.4 另定记忆不调用知识和评测，只发布 `memory.case.withdrawn`。删除与撤回由平台治理流程受理，各领域经 `ApplyErasure` 回报。登记共享案例候选为托管模式 | 两项清理、一项隔离保留、一项未确认时不能报告全部删除 |

<a id="readiness"></a>

## 契约与试点限制

v0.4 对契约与试点范围的裁决见[修订决议](revision-v0.4.md)，其中[契约目录 v0.2 的字段](revision-v0.4.md#catalog)和[修订后要通过的核对](revision-v0.4.md#checks)适用于十二份领域目录和平台目录。

**兼容性**　工具名保留。**在 CP01 出现首个生产激活记录之前，各工具的 v1 可以就地修订，不为未上线的 v1 保留兼容**，也不为此新增主版本。[`analytics.trend`](../services/analytics/contracts/README.md#trend) 的 v1 与 v2 并存关系保留。下表是 v0.3 评审时对四个服务的收紧，v0.4 又按契约目录 v0.2 对全部目录补充 `mode`、`execution`、`refs`、`error_catalog` 和 `events`，两者都属于就地修订。

首个生产激活之后按[修订决议 P9](revision-v0.4.md#protocol) 执行。输入严格，拒绝未知字段。输出对消费方宽容，新增可选输出字段是兼容变更，记入工具的 `revision`。删除字段、收紧输入或改变语义需要新的主版本。弃用先发通知，新旧版本并存不少于一个发布周期且不少于 90 天，调用量归零或到期后退役。若届时已有外部宿主依赖旧版本，先运行原有报文和边界反例，把不兼容调用方纳入迁移计划，并按[发布机制](../platform/capabilities/registry.md)登记并存期。

| 需更新的契约 | 需要拦住的旧行为 | 仍需业务层核实的内容 |
| --- | --- | --- |
| [分析](../services/analytics/contracts/analytics.yaml) | 预测输出超过 366 期或分群数量超过 128。预测的领域错误补列 `WINDOW_MISMATCH`，该码的主人是分析服务 | 对应请求值、预测截止、训练样本与结果证据 |
| [规则](../services/rule/contracts/rule.yaml) | 无效或未完成的对照返回差异矩阵，评分携带完全相同的重复明细 | 评分项业务键唯一，两侧未知人群的归属 |
| [监控](../services/monitoring/contracts/monitoring.yaml) | 无点时标零尺度、不可比时填入计量值、零基线仍填相对变化 | 各条件是否适用，缺失和真实零值的区分，是否可触发事故 |
| [交付与执行](../services/action/contracts/action.yaml) | 刚登记就携带目标回执或流程实例 | 回执是否可信，获批的每个目标字段是否实际生效 |

**试点顺序**　按[建设计划](../roadmap/README.md)先完成产品需求校准 W00，再用 M0 的一条垂直切片验证只读取数与比较，之后开放受控交付，最后按目标能力决定是否启用写操作。共享写入和全部对外动作只走托管流程，交付类能力按已启用的渠道逐个放行。下面三项需业务和技术负责人共同提供可查证据。

| 开放前 | 需由谁出示什么 | 证据不足时的范围 |
| --- | --- | --- |
| 复用跨域或汇总数据 | 数据负责人提供历史修订、快照和撤销能力。口径负责人签认粒度与独立基准，质量负责人复算错组与跨期更正 | 仅在可证明的范围试用，不能提升为全量结论或正式对账 |
| 跨受众传递结论 | 安全负责人核验跨宿主组合披露、撤权时延和读时复查。业务负责人确认最终受众和内容 | 暂停相应外发与共享。保留仍有许可的隔离结果 |
| 向外部系统写入或复用结果 | 目标系统负责人验证幂等、整组生效、实际回执与补救。资料负责人另核留存、索引和评测用途 | 无法满足全程约束时只交付建议。已提交但结果未知时查原单。复用许可不充分时停止派生 |

[回到各模块](#modules) · [跨服务故障变体](../scenarios/README.md#negative) · [试点待决项](../roadmap/README.md#decisions)
