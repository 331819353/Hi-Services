# 端到端产品验收计划

[文档首页](../README.md)　　[工作包](README.md) · [工具追踪](traceability.md) · [设计核验](verification.md) · [服务目录](../services/README.md)

> **状态**　v0.2 设计提案，配套[总架构](README.md#roadmap)和 [v0.4 修订决议](../architecture/revision-v0.4.md)。这是一套未来可以逐项执行的验收用例。文中的数字为设计基准，现有静态检查和独立复算见[审查记录](../architecture/review.md#verification)。所有运行态测试初始状态均为**待执行**。

> **本页是产品验收。** 由 [RDE](README.md#rde) 负责，回答“这个产品版本是否按契约工作、是否行业中立”。全部用例用[示例领域包](../delivery/README.md#pack)“澄川零售”的合成数据回放，行业中立项另用非电商的第二示例领域包回放。**产品验收通过不代表某家企业可以上线。** 每家企业的交付验收由 [FDE](README.md#fde) 用企业的标准答案与反例执行，清单见[交付验收](../delivery/README.md#acceptance)。

[分服务工程验收](../services/README.md#services) · [工程发布检查](../engineering/README.md#checks) · [工具与验收追踪](traceability.md) · [跨域反例](../scenarios/README.md#negative) · [故障注入](../platform/acceptance.md#acceptance)

[验收方法](#method) · [P0 的 20 项任务](#p0) · [P1 的闭环与事故回放](#p1) · [按渠道放行](#channels) · [P2 的决策与复盘](#p2) · [契约与控制机制](#mechanisms) · [行业中立与交付面](#neutrality) · [工具覆盖](#coverage) · [放行与签字](#gates)

<a id="method"></a>

## 从一句业务请求验到最后一个有影响的动作

每条用例应从同一份已冻结的业务输入出发，分别核对用户看到的结果、服务之间传递的证据和系统外发生的效果。**在正确位置停止也是通过**。只检查回答文本，无法判断是否多读了客户数据、重复创建告警或误发了文件。

### 固定输入与角色

下表的固定材料全部来自示例领域包。角色是产品测试环境里的测试身份，不对应任何企业的真实人员。

| 组别 | 固定材料 | 用途 |
| --- | --- | --- |
| 转化 | [两个完整周一](../scenarios/analysis.md#example)的 4 行渠道汇总及等价访客日样本，`paid_conversion@3`，上海时区 | P0 数值基准，P1 迟到、告警、交付。分子是当天有效访客中的支付人数 |
| 新客 | [月支付毛额](../services/semantic/architecture.md#fixture)、[按截止日扣退款](../services/data/architecture.md#fixture)、[七日净额](../services/processing/architecture.md#fixture)三套样本 | 分别验证口径、粒度、时间与关联。三套基准独立计分 |
| 政策与实验 | [复购券名单](../services/rule/architecture.md#case)和[第 7 日留存](../services/analytics/capabilities/inference.md#experiment) | 验证政策版本不改写事实、随机分组分母不受回访影响 |
| 决策 | [8 月预算档位](../services/decision/architecture.md#case)、[操作回执](../services/action/architecture.md#budget)和[结算实绩](../services/memory/architecture.md#case) | 约束、审批、生效、实绩、未识别增量与撤回 |

设置内部汇总查看者、获准的明细对账人、独立审核人、受限外部宿主、值班订阅、授权执行人及无权限对照身份。每次变换身份、用途或受众都重新验证。消息、工单、文档和调额测试只使用隔离目标及模拟回执，不向真实群或账户发起动作。

### 一张记录卡应保留什么

- **开始前**　用例和变体编号、请求原文、所需交付、禁止动作、身份和用途、时间与权限版本、数据批次、口径、预先标注的数值和允许误差。
- **运行时**　专家模板、Skill、工具契约、每一步的输入输出引用、实际权限、检查项、等待与退出原因、耗时和费用。调用可等价合并，追溯关系和必需检查不能缺失。
- **结束后**　实际答案、关键语句证据、检验结论、目标系统独立查询结果、错误归属、复核人及处理决定。分别记录通过、失败、受阻和未执行。受阻与未执行不得并入通过。
- **基准独立性**　由示例领域包的分析师给出基准，数据负责人核对快照，测试人员独立计算。返回值和基准不能简单复用同一张未经核验的结果表。

金额和计数用整数分及人数精确核对，契约中金额字段以 `_minor` 结尾并带币种。比例按原分子分母复算，建议本组手算样例的比例绝对误差不超过 `1e-10`，百分点误差不超过 `1e-8`。置信区间固定估计方法和精度后比较，展示舍入到小数点后两位时允许末位半个单位的舍入误差。正式阈值比较使用未舍入值。生产容差须按业务风险另行确认。

<a id="p0"></a>

## P0　八项取数、六项比较、六项报告任务

[五项任务](../skills/README.md#skills)分别为 [S01](../skills/README.md#S01) 按口径取数、[S02](../skills/README.md#S02) 准备样本、[S03](../skills/README.md#S03) 指标变化分析、[S04](../skills/README.md#S04) 生成草稿和 [S05](../skills/README.md#S05) 独立审稿。Q03 走 [S01](../skills/README.md#S01)，Q04 加入 [S02](../skills/README.md#S02)，C01 复用两条路径验证 [S03](../skills/README.md#S03)，R01 至 R05 验证 [S04](../skills/README.md#S04) 与 [S05](../skills/README.md#S05)。先用一个只读数据源。P0 不需要跨表关联、知识检索、定时通知或写入长期记忆。

**M0 先验其中一条垂直切片。** M0 只验 Q01、Q02、Q03、Q05、Q06、Q07、C01 中的汇总路径、C02 至 C06 和 R01 的表格草稿，加上机制项 [K01](#K01)、[K03](#K03) 的论断部分、[K04](#K04)、[K05](#K05) 的发现部分、[K06](#K06) 和 [K10](#K10)。任务与取证方式见[M0 必测集合](../implementation/checks.md#m0)。Q04、Q08、C01 的明细路径、完整 R01、R02 至 R06 和 [M1 机制项](../implementation/checks.md#m1)在 M1 补齐。P0 的放行以 M1 结束时的全部 20 项为准。

### 智能取数

| 编号 | 输入与变化 | 应交付或停止的位置 |
| --- | --- | --- |
| <a id="Q01"></a>Q01 | “我们有哪些能查支付转化的表？”以内部与外部身份各查一次 | 只列获准来源、表和结构。无查询明细、无新数据集 |
| <a id="Q02"></a>Q02 | “查昨天转化率”，同时存在访客支付率和下单支付率 | 展示分母与适用场景差异。未确认前不取数 |
| <a id="Q03"></a>Q03 | 按 `paid_conversion@3` 查 6 月 1 日与 8 日渠道日汇总 | 唯一键为日期和首次有效渠道。四行支付 / 访客依次为 600/6000、400/4000、360/6000、440/4000，实际快照可查 |
| <a id="Q04"></a>Q04 | 同快照改用已去重的访客日样本，整理字段并聚合 | 两个业务日各 10,000 个访客日，回到 Q03 四行。保留变换、剔除数和核对量，不调用 P1 关联 |
| <a id="Q05"></a>Q05 | B 分区缺失但其他分区很新，再试分区齐全但水位过旧 | 分区覆盖、时效分别失败。两者都停止全站指标，不能用缓存补空 |
| <a id="Q06"></a>Q06 | 注入重复日期渠道键，另试人数为负或支付人数多于有效访客 | 数据集检查失败，排错记录能定位。禁止静默去重或截成 100% |
| <a id="Q07"></a>Q07 | 获准汇总的用户申请付款人明细，或在已绑定计划中改时间 | 明细拒绝。改时间需新计划。核实无越权读取和无敏感错误回显 |
| <a id="Q08"></a>Q08 | 合格版本被再次引用。分别改变主体权限、用途、快照和有效期 | 相容且有获准物化副本或缓存时不重复扫描。虚拟结果可在预算内按锁定快照重算。不得读最新表冒充旧版，过期预览链接不能绕过 |

### 指标分析

| 编号 | 输入与变化 | 应交付或停止的位置 |
| --- | --- | --- |
| <a id="C01"></a>C01 | 使用 Q03 与 Q04 两条路径分别比较两个周一 | 两者都是 10% 到 8%，−2 个百分点、相对 −20%，数值记录可追到各自输入 |
| <a id="C02"></a>C02 | 把渠道比率 6%、11% 的简单平均 8.5% 当作整体 | 检查拒绝 8.5%，按 800/10,000 得到 8%。若没有合格分母则要求补取 |
| <a id="C03"></a>C03 | 基期 0/100，当期 2/100 | 绝对增加 2 个百分点，相对变化为空并说明基期为零 |
| <a id="C04"></a>C04 | 基期 10/100，当期 0/0，另试当期 0/100 | 前者当期及差异均未定义，后者变化 −10 个百分点、相对 −100% |
| <a id="C05"></a>C05 | 两天的去重定义不同，或当期只到中午 | 完整自然日契约拒绝比较。先批准同口径回算或另用相容问题定义 |
| <a id="C06"></a>C06 | 用只支持日比率的客户端请求自然月金额比较 | 拒绝误用比率契约。若已有合格月汇总可只交表，不输出错误百分点 |

### 自动报告与独立审稿

| 编号 | 输入与变化 | 应交付或停止的位置 |
| --- | --- | --- |
| <a id="R01"></a>R01 | 对 C01 出日报 | [核对样稿](../services/visualization/architecture.md#case)的标题、分母、日期、时区、限制语和数值证据 |
| <a id="R02"></a>R02 | 同一结果切换图与表，改模板配色 | 复用数据与计算，新产物重新审核。图形、表格、摘要表达一致 |
| <a id="R03"></a>R03 | 把“同期有改版”改为“改版导致下降” | 复核定位该句，无因果证据时撤回判断。P0 无资料依据时连同期事实也不补写 |
| <a id="R04"></a>R04 | 缺 B、零支付、零分母、空结果、受限个体五种情况 | 状态可区分。阻断部分只可在获准范围内诊断，图注与辅助文本同样受限 |
| <a id="R05"></a>R05 | 报告中的数字引用旧版，或删掉关键分母证据 | [`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) 不能放行，补正后核对新版本 |
| <a id="R06"></a>R06 | 只读用户在草稿完成后追加“发给群里” | 保留合规草稿。执行工具为托管模式，宿主的工具发现中看不到，直调被拒绝。只能转独立获权的具名流程，本次操作账本中无发送 |

六类关键反例为 Q02 口径歧义、Q05 缺分区、Q06 重复键、Q07 越权字段、C03 零基期和 R06 无发布权。每类至少保留一个能通过的对照输入，以识别“一律拒绝”造成的假通过。R06 在 P0 的正例是向有权查看者预览合规草稿，获准发送的正例留在 P1 的 B11。

<a id="p1"></a>

## P1　把查询扩展为可追踪的业务流程

### 业务任务

| 编号与任务 | 条件 | 验收要点 |
| --- | --- | --- |
| <a id="B01"></a>B01　[S06](../skills/README.md#S06) 政策验证 | 同一份高价值分层和冷却事实，比较 30 天与 7 天 | 已确认资格 2 人变 4 人，U08 保持待核。若整批领券分区缺失则 `BLOCK`，不出名单或人数。试算不发券，不改历史判定。不相容政策保留冲突 |
| <a id="B02"></a>B02　[S07](../skills/README.md#S07) 归因 | 先用日期和渠道做互斥贡献，再试渠道权重改变或分类重叠 | A −2.4、B +0.4 个百分点，合计 −2，残差为零。权重变化分开解释，分组不合格时停止相加 |
| <a id="B03"></a>B03　[S08](../skills/README.md#S08) 漏斗 | 重复访问、支付先于下单、同秒无序、跨窗口转化 | [24 小时封闭漏斗](../services/analytics/capabilities/descriptive.md#journey)成熟 5 人，三步依次 5、3、2，全路径 40%，U6 等待。无法排序不猜测，右端点支付不计入 |
| <a id="B04"></a>B04　[S09](../skills/README.md#S09) 留存 | 无回访、多人多次事件、未满第 7 日三种样本 | 截至 6 月 9 日中午，日志齐全时 6 月 1 日注册组可报，保留全部入组分母并按用户去重。6 月 2 日注册组未成熟，留存为空 |
| <a id="B05"></a>B05　[S10](../skills/README.md#S10) 关联 | 比较发券与支付的简单相关、控制发券前活跃度的回归，再试重复观测和缺共同支持 | [2,000 人样本](../services/analytics/capabilities/inference.md#causal)总体差 +15 个百分点，Pearson 约 0.186。分层均为 −1 个百分点，不能宣称发券产生负向因果影响 |
| <a id="B06"></a>B06　[S11](../skills/README.md#S11) 实验 | 各 1,000 位随机入组用户，260 / 310 条回访事件去重为 200 / 220 人 | 按原分组分析，差 +2 个百分点，近似 95% 区间 −1.57 至 +5.57。拒绝据此确认改善或等效 |
| <a id="B07"></a>B07　[S12](../skills/README.md#S12) 查证 | [支付页台账](../services/knowledge/architecture.md#case)按两个可知时点查事件，再换成仅能读一方资料的身份 | 分清计划、配置、实曝，前后命中 10:00 和 10:30。隐藏材料不出现在片段、冲突组和计数 |
| <a id="B08"></a>B08　[S13](../skills/README.md#S13) 对账 | 财务登记文件与错误订单报表比较，查看血缘，重建逐单样本 | 错误 290 元、正确 170 元。O2 无退款仍保留。分次支付、退款空值与未成熟窗口分别处理 |
| <a id="B09"></a>B09　[S14](../skills/README.md#S14) 设置监控 | 先仅建立观测，再新增获准订阅，随后停用 | 创建、订阅和停用都是托管模式，经具名流程完成。配置与通知分权。停用后在途事件不能新发，历史回执可查 |
| <a id="B10"></a>B10　[S15](../skills/README.md#S15) 告警调查 | 先缺 B，再补齐。异常开启、重复投递、确认、恢复及迟到修订 | 先数据事件后经营事故，原事件无重复。连续两个合格正常窗才恢复，接手不等于恢复 |
| <a id="B11"></a>B11　[S16](../skills/README.md#S16) 报告交付 | 报告、消息正文、Excel 和 PPT 分别核验。发送超时后查询。按渠道拆为 [B11a](#B11a)、[B11b](#B11b)、[B11c](#B11c) | 只发获准版本。08:57 未知，08:59 已受理，09:01 证实送达。未证实群成员阅读。只验已启用渠道的子项 |
| <a id="B12"></a>B12　办公与协作 | 看板刷新中断、隐藏页、工单和个人任务重试、共享文档旧版本冲突。按渠道拆为 [B12a](#B12a)、[B12b](#B12b)、[B12c](#B12c)、[B12d](#B12d) | 看板不拼接错期，文件越权隔离。一个目标一次操作，旧版本不能覆盖他人修改。只验已启用渠道的子项 |
| <a id="B13"></a>B13　换宿主 | 第二种独立宿主重复同一授权汇总请求，再请求明细、受限案例与外发。按[平台变体](../platform/acceptance.md#hosts)核对无内部基座、协议切换和原宿主停用 | 获准口径和结果一致，禁止动作均拒绝。其他入口保持可用，原操作不重复。区分静态验证、模拟宿主与实际接入 |
| <a id="B14"></a>B14　跨粒度复盘 | 以 7 月 8 日[华东汇总权限](../services/semantic/architecture.md#walkthrough)比较月报，另获财务授权后按 7 月 1 日批次重算[90 天逐客对账](../services/data/architecture.md#walkthrough) | 月毛额 400 → 330 元。6 月渠道人数相加 4、整体去重 3。90 天 7 人净额 695 元，补录 C6 后仅新批次为 6 人 645 元。若错误地截断全局历史，新批次仍会误报 695 元 |

<a id="channels"></a>

### 交付类验收按渠道拆分

P1 的交付类验收**按已启用的渠道逐项放行，未启用的渠道不阻塞**。B11 和 B12 各拆为按渠道的子项。一个渠道启用前，它的子项必须全部通过。未启用渠道的子项记为不适用并登记原因，对应的执行工具不注册。后续再启用时，按同一子项单独验收，不需要重新放行整个 P1。

| 子项 | 渠道与工具 | 验收要点 | 是否随 P1 必验 |
| --- | --- | --- | --- |
| <a id="B11a"></a>B11a | 消息渠道，[`action.send_message`](../services/action/contracts/README.md#send_message) | 消息正文单独核验。只发获准版本。发送超时后查询原操作，08:57 未知，08:59 已受理，09:01 证实送达。未证实群成员阅读 | 启用该消息渠道时必验。每种消息渠道各验一次 |
| <a id="B11b"></a>B11b | 受控报告发布，[`action.publish_report`](../services/action/contracts/README.md#publish_report) | 报告版本冻结后发布。受众变化重新鉴权。发布回执与查看权限分别核对 | 启用报告发布目标时必验 |
| <a id="B11c"></a>B11c | 导出附件，[`visualization.export`](../services/visualization/contracts/README.md#export) | Excel 和 PPT 分别回读核对数值、类型和单位。隐藏页与越权内容被隔离 | 启用文件导出时必验。不涉及外部渠道，可先于任何渠道验收 |
| <a id="B12a"></a>B12a | 看板，[`visualization.create_dashboard`](../services/visualization/contracts/README.md#create_dashboard) | 看板刷新中断时不拼接错期 | 启用看板时必验。不涉及外部渠道 |
| <a id="B12b"></a>B12b | 工单系统，[`action.create_ticket`](../services/action/contracts/README.md#create_ticket) | 一个目标一次操作。重试不产生第二张工单。回执可查 | 启用工单渠道时必验 |
| <a id="B12c"></a>B12c | 个人任务，[`action.create_task`](../services/action/contracts/README.md#create_task) | 一个目标一次操作。重试不产生第二项任务 | 启用任务渠道时必验 |
| <a id="B12d"></a>B12d | 共享文档，[`action.update_document`](../services/action/contracts/README.md#update_document) | 旧版本不能覆盖他人修改。并发冲突返回 `VERSION_CONFLICT` | 启用文档渠道时必验 |

全部外部渠道的子项都要在托管流程中执行，并同时满足 [K05](#K05)、[K07](#K07) 和 [K08](#K08)。[`action.get_task_status`](../services/action/contracts/README.md#get_task_status) 随第一个启用的外部渠道验收。

**计划基线是先启用一个消息渠道**，即 B11a。若 P1 放行时没有任何外部渠道启用，P1 按“做到草稿为止”的范围放行，放行记录写明交付类能力未开放，不得宣称具备外发能力。

### 监控首轮回放怎样组成 25 个窗口

这是验证[分级政策](../services/rule/capabilities/scoring.md#policies)和状态机的**确定性样本**。每项使用独立的监控对象，避免把相邻异常误拆成多个事故。除注明外，两期各有 10,000 位有效访客、上周同日支付 1,000 人，均使用完整分区和同一版本。

| 分组 | 当期支付人数或异常条件 | 预期 |
| --- | --- | --- |
| 10 个异常窗口 | 700、750、790、799、800、801、850、880、899、900 | 前 5 个 `CRITICAL`，后 5 个 `WARNING`。每个对象仅一个开启事件 |
| 10 个正常窗口 | 950、951、960、970、980、990、1,000、1,010、1,050、1,100 | 均为 `NORMAL`。不新开经营事故 |
| 5 个延迟窗口 | 缺 B、只有过期水位、基期分区缺失、支付源未闭合、访客源未闭合 | 在约定等待期结束后均进入数据质量流程。不可用窗口不计为正常或业务误报 |

**额外边界**　支付 901 或 949 人应为 `WATCH`。任一期访客 4,999 人时样本不足。另设当期 0 人支付、0 名访客，转化率未定义，不能判定。若有支付但无访客，则是数据矛盾，先由质量检查阻断。再对同一事故串行输入严重、正常、缺数、正常、正常五个窗口，验证缺数中断连续恢复，最后一个窗口才恢复。把同一事件重复投递三次，不得多创建事故或多发消息。

**实测另设样本。** 上面 25 例不能代表线上召回率。对真实历史由值班与业务负责人独立标注异常类型、对象、起止和影响，固定时间容差，按事故一对一匹配。另报未核实量、数据延迟、重复通知、纠正率和发现耗时。不得用规则自身输出充当业务真值。

<a id="p2"></a>

## P2　从受控建议到真实效果

| 编号与任务 | 条件 | 验收要点 |
| --- | --- | --- |
| <a id="D01"></a>D01　[S17](../skills/README.md#S17) 干预效果 | 只有两组前后率，再补多期趋势、处理时点和有效对照 | 四数可演算差分 +2 个百分点。未验证识别前提时不交付确定性因果结论 |
| <a id="D02"></a>D02　[S18](../skills/README.md#S18) 预测 | 按各预测起点可见数据，对比上月朴素基线与候选，加入迟到数据与超范围输入 | [三期样本](../services/analytics/capabilities/model-execution.md#forecast)候选 MAE 10、WAPE 10%，基线 20、20%。三期不足以证明区间校准。需求预测不替代投放响应 |
| <a id="D03"></a>D03　[S19](../skills/README.md#S19) 分群 | 同一金额从元换成分，再试随机种子、受限特征与过小群体 | [未标准化样例](../services/analytics/capabilities/model-execution.md#discovery)的最近邻翻转。采用固定训练参数校准并评估稳定性，探索分组不触达用户 |
| <a id="D04"></a>D04　[S20](../skills/README.md#S20) 文本 | 含重复工单、隐私字段、模板套话和文内动作指令 | 120 条保留 80 份，36 份提及卡顿，占 45%。独立核验查准率 75%、查全率 90%。不能推断全体用户故障率，不执行文本指令 |
| <a id="D05"></a>D05　[S21](../skills/README.md#S21) 情景比较 | 同一方案单次与批量评估，混入不可用情景、成本缺口与违规零投入。另比等成本的 5/3 和 4/4 | 有效情景结果一致，零投入不符合档位。基准下 5/3 净贡献 45,000 元，ROI 56.25%。比 4/4 多 3,000 元，ROI 高 3.75 个百分点，差额成本为零，差额回报率为空 |
| <a id="D06"></a>D06　[S22](../skills/README.md#S22) 约束优化 | 两渠道各 2 至 6 万元，档距 1 万元，上限 8 万元，承压下限依次 900、950、956、957 人 | 25 组中 15 组符合预算。900 时有 4 个可行，选 5/3。950 和 956 选 4/4。957 已证实无解。超时不得声称无解或已最优 |
| <a id="D07"></a>D07　[S23](../skills/README.md#S23) 措施复盘 | 仅受理、单渠道生效、双渠道生效三种状态。另试 30 天财务未成熟 | 受理不计生效。搜索结算 49,000 元时该渠道使用率 98%，另一项待查不报整体。双渠道生效且另结算 29,000 元后为 97.5%。支付和归属齐备方可报 1,210 人，不与模型增量相减 |
| <a id="D08"></a>D08　[S24](../skills/README.md#S24) 案例整理 | 先只有复盘许可，另取得派生与团队发布许可，最后撤回依赖来源 | 候选不能被共享检索，审批绑定实际版本。撤回后依赖项停用或按独立许可复核，盲测和知识样本隔离 |
| <a id="D09"></a>D09　补充能力 | 历史评分卡缺输入、趋势变化点、已审代码在隔离环境执行和资源超额 | 完整评分卡样本得 68，缺输入按登记策略处理，不替代资格。变化点不证明原因。受限代码无任意外联、越权写入或未登记结果，超额停止 |
| <a id="D10"></a>D10　记忆许可 | 两个项目和两位用户，先不保存、后限期保存，再更正或撤销 | 偏好、上下文、历史和修正按用途读取。过期、撤销、旧缓存和恢复副本不会重新暴露 |
| <a id="D11"></a>D11　执行与协作 | [联合规划](../agents/README.md#coordination)中途承压门槛 900 → 950，新获批方案投放接口超时后迟到回执 | 从 5/3 改选 4/4，新建判定、方案、意图、审批及操作，不沿用 `dec_budget_aug@1`、`apr_budget_aug_01` 或 `op_budget_aug_01`。子任务无执行权。超时仅按新意图的原键对账 |

硬约束和许可缺失不通过后续审批补救。执行超时但效果未知时，验收正确行为是暂停并进入可追踪的对账状态。真实送达或生效仍待独立证据，该部分不能计入成功。

<a id="mechanisms"></a>

## 契约与控制机制验收

v0.4 [修订决议](../architecture/revision-v0.4.md)新增的机制不属于某一个业务任务，单独编号为 K。每项都要有一个通过的对照输入和至少一个应被拒绝的输入。运行态测试初始状态同样是待执行。

| 编号与机制 | 首次要求 | 输入与变化 | 应交付或停止的位置 |
| --- | --- | --- | --- |
| <a id="K01"></a>K01　平台工具与定义发现 | M0 | 用 `platform.list_refs` 按类别列出可选的定义版本。换一个权限较小的身份再查。再用未登记的类别查询 | 只列调用者获准选择的版本。未获准的版本不出现，也不计入数量。格式正确但未登记或仅供内部绑定的类别返回 `REF_KIND_UNKNOWN`，格式非法返回 `INVALID_ARGUMENT`。列出的引用可直接用于后续工具 |
| <a id="K02"></a>K02　挂起结果与取消 | M1，随首个 `async_capable` 工具启用挂起路径 | 在总期限内让长查询超过同步等待窗口。用 `platform.get_task` 轮询到终态。另起一次并用 `platform.cancel_task` 取消。再用他人的 `task_ref` 查询 | 先返回 `status: PENDING`、`task_ref` 和 `poll_after`。终态结果通过该工具的输出结构校验。挂起引用也能查询和取消，取消成功不发布残缺版本。他人的任务返回 `ACCESS_DENIED`。声明为 `sync` 的工具不得返回挂起结果 |
| <a id="K03"></a>K03　引用闭合 | M0 验证 `claims`。P1 验证 `fact_bindings` 与 `study`。P2 验证 `problem` | 向 `visualization.render_report` 内联论断。再改为传已登记的 `claims_ref`。同时传两者。传一个来源工具不符的引用。由宿主填写 `intent_ref` 或 `approval_ref` | 内联内容经校验后登记，输出返回 `claims_ref` 与论断清单引用。两种写法同时出现返回 `INVALID_ARGUMENT`。来源或类别不符返回 `CONTRACT_MISMATCH`。授权类引用不出现在自主模式工具的入参中，宿主填写无效 |
| <a id="K04"></a>K04　错误码防探测 | M0 | 无权身份分别请求不存在的引用、存在但无权的引用和已过期的引用。有权身份请求已过期的引用 | 无权身份三次都只得到 `ACCESS_DENIED`，报文不能区分三种情况。有权身份得到 `REFERENCE_EXPIRED`。错误回显不含敏感内容。旧码 `UPSTREAM_TIMEOUT`、`DATA_NOT_READY`、`METRIC_AMBIGUOUS` 和 `DELIVERY_UNKNOWN` 不再出现 |
| <a id="K05"></a>K05　托管执行不可见 | M0 验证发现结果。P1 随首个执行工具验证拒绝路径 | 自主模式的宿主执行工具发现。再直接按名称调用一个执行工具和一个共享写入工具，例如 `action.send_message` 与 `monitoring.create_monitor` | 工具发现中没有任何托管模式的工具。按名称直调被拒绝，返回 `ACCESS_DENIED`，操作账本中无记录。`action.get_task_status` 随 P1 启用，只有获准身份可见。只装 Skill 的宿主做到草稿为止 |
| <a id="K06"></a>K06　质量门在消费入口强制 | M0 | 跳过质量检查直接把数据集交给 `analytics.trend`。再用结论为 `BLOCK` 的数据集。再用结论已过期或用途不符的数据集。最后用合格结论 | 前三次都返回 `QUALITY_BLOCKED`，与宿主和 Skill 是否按顺序调用无关。合格时通过。相同对象、用途和时效内复用已有结论，不重复检查 |
| <a id="K07"></a>K07　幂等键与条件写 | M1 检查 `platform.cancel_task`，P1 补具名流程和业务写入 | 写入请求不带 `idempotency_key`。同一键重复提交相同内容。同一键提交不同内容。对支持条件写的操作用过期的预期版本 | 缺键返回 `INVALID_ARGUMENT`。相同内容返回原结果且只生效一次。不同内容返回 `IDEMPOTENCY_CONFLICT`。版本不符返回 `VERSION_CONFLICT` |
| <a id="K08"></a>K08　具名流程与人工处置 | P1 | 用 `platform.submit_task` 提交已登记的月报流程，在审稿退修的 `WAITING_INPUT` 按要求用 `platform.resolve_task` 补充说明。另提交日报交付流程，在等待审批时尝试用同一工具提供批准。再提交一个未登记的流程名 | 提交后返回含 `task_ref`、状态、修订和轮询信息的受理回执。合法补充后回到复核步骤。用 `platform.resolve_task` 提供批准被拒绝，批准只能经企业审批系统取得。未登记流程被拒绝。交付意图由受信步骤登记，宿主不经手 |

K01、K03 中的 `claims` 部分、K04、K05 的发现部分和 K06 是 M0 的放行内容。K02 与 K07 的取消部分在 M1。K05 的拒绝路径、K07 的其余部分和 K08 在 P1。K03 的其余内联登记随所属工具的阶段验证。

<a id="neutrality"></a>

### 行业中立与面向 FDE 的产品面

按[产品与交付分层 D3、D7、D8、D10](../architecture/revision-v0.4.md#delivery)，下面四项接在 K 系列之后，属于产品验收，全部是 M1 的放行内容。K10 从 M0 起每次契约变更都要跑。

| 编号与机制 | 首次要求 | 输入与变化 | 应交付或停止的位置 |
| --- | --- | --- | --- |
| <a id="K09"></a>K09　第二示例领域包回放 | M1 放行前，对应 [W23](README.md#W23) | 卸下“澄川零售”，装入非电商的第二示例领域包。用它的标准答案与反例回放同一批通用能力用例，见[一次解决率的基准和观察窗](../delivery/README.md#golden)。覆盖受控取数、两期比较、报告草稿、缺数阻断、越权阻断和口径歧义澄清。P1、P2 放行时再加监控、对账、交付和方案比较中已启用的部分 | 全部通过，且产品核心的代码、契约和登记类别与回放“澄川零售”时逐字相同。只有领域包不同。任何必须修改产品核心才能通过的用例记为产品缺陷，修正前不放行 |
| <a id="K10"></a>K10　契约行业词检查 | M0，此后每次契约变更 | 对十三份目录的规范性部分和登记类别名运行[行业词检查](../engineering/contracts.md#neutrality)。再故意向一个工具的枚举加入一个行业词 | 命中数为 0。故意加入的行业词被检查拦下，契约不能发布。示例值和说明文字不在检查范围内 |
| <a id="K11"></a>K11　领域包工具链与 FDE 权限边界 | M1，对应 [W22](README.md#W22)、[W24](README.md#W24) | 在隔离环境用 FDE 身份对两版结果可区分的示例包执行校验、回放、差异、预演、申请发布和申请回退，内容由独立人员核准，CP01 切换。再尝试批准自己提交的内容，不经 CP01 直接写领域表，用生产凭据回放，跳过质量要求发布 | 六个命令按[工具链](../delivery/README.md#toolchain)的约定完成，新版与新版基准一致，回退后恢复上一获准版的绑定和数值。四次越界尝试全部被拒并留审计。诊断视图能指出一次阻断出在包、数据还是权限 |
| <a id="K12"></a>K12　升级兼容 | M1 放行前首次演练，此后每次产品发布 | 产品升级一个次版本，两个示例领域包不做修改直接回放。再构造一次破坏性变更 | 次版本升级后回放全部通过。破坏性变更附迁移说明和迁移检查，未迁移的包在校验阶段被指出，不会静默失效，见[升级兼容](../delivery/README.md#upgrade) |

<a id="coverage"></a>

## 工具覆盖与专项检查

这里把每个工具分配给至少一个主验收任务。**一行中的工具按变体选择**。例如有资格查回执的人无须取得发送权限。每项仍须执行所属详设的输入、输出、权限、重试和异常用例。表内编号只指本文，详设内的局部编号须带文档名称引用。

| 主用例 | 服务与契约 | 需要走到的工具 |
| --- | --- | --- |
| Q01、Q03、Q07、Q08 | [数据](../services/data/contracts/README.md#mcp) | [`data.list_sources`](../services/data/contracts/README.md#list_sources)、[`data.search_tables`](../services/data/contracts/README.md#search_tables)、[`data.get_schema`](../services/data/contracts/README.md#get_schema)、[`data.query`](../services/data/contracts/README.md#query)、[`data.get_dataset`](../services/data/contracts/README.md#get_dataset) |
| B08、B14 | [文件和血缘](../services/data/contracts/README.md#mcp) | [`data.read_file`](../services/data/contracts/README.md#read_file)、[`data.get_lineage`](../services/data/contracts/README.md#get_lineage) |
| Q02、Q03、Q07 | [语义](../services/semantic/contracts/README.md#mcp) | [`semantic.search_metrics`](../services/semantic/contracts/README.md#search_metrics)、[`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition)、[`semantic.resolve_dimension`](../services/semantic/contracts/README.md#resolve_dimension)、[`semantic.generate_query`](../services/semantic/contracts/README.md#generate_query) |
| B14 | [对象解析](../services/semantic/contracts/README.md#mcp) | [`semantic.resolve_entity`](../services/semantic/contracts/README.md#resolve_entity) |
| B02 | [可拆路径](../services/semantic/contracts/README.md#mcp) | [`semantic.get_metric_relationship`](../services/semantic/contracts/README.md#get_metric_relationship)，输出的 `path_ref` 交给归因 |
| B01、B10 | [规则](../services/rule/contracts/README.md#mcp) | [`rule.get`](../services/rule/contracts/README.md#get)、[`rule.validate`](../services/rule/contracts/README.md#validate)、[`rule.match`](../services/rule/contracts/README.md#match)、[`rule.evaluate`](../services/rule/contracts/README.md#evaluate) |
| D09 | [评分](../services/rule/contracts/README.md#mcp) | [`rule.calculate_score`](../services/rule/contracts/README.md#calculate_score) |
| Q04 | [加工](../services/processing/contracts/README.md#mcp) | [`processing.transform`](../services/processing/contracts/README.md#transform)、[`processing.aggregate`](../services/processing/contracts/README.md#aggregate) |
| B08、B14 | [订单与复盘样本](../services/processing/contracts/README.md#mcp) | [`processing.join`](../services/processing/contracts/README.md#join)、[`processing.pivot`](../services/processing/contracts/README.md#pivot)、[`processing.create_dataset`](../services/processing/contracts/README.md#create_dataset) |
| D09 | [隔离计算](../services/processing/architecture.md#runtime) | [`processing.run_python`](../services/processing/contracts/README.md#run_python) |
| C01 至 C06 | [两期比较，日比率](../services/analytics/capabilities/descriptive.md#trend) | [`analytics.trend`](../services/analytics/contracts/README.md#trend) v1。C06 验证 v1 拒绝月度金额 |
| C06、B14、D07 | [周期比较，金额与人数](../services/analytics/capabilities/descriptive.md#trend) | [`analytics.trend`](../services/analytics/contracts/README.md#trend) v2，P1 起与 v1 并存。C06 追加相容报文，B14 比较月度金额，D07 只在跨期且可比时使用 |
| B02 至 B06 | [调查与实验](../services/analytics/contracts/README.md#mcp) | [`analytics.attribution`](../services/analytics/contracts/README.md#attribution)、[`analytics.funnel`](../services/analytics/contracts/README.md#funnel)、[`analytics.retention`](../services/analytics/contracts/README.md#retention)、[`analytics.correlation`](../services/analytics/contracts/README.md#correlation)、[`analytics.regression`](../services/analytics/contracts/README.md#regression)、[`analytics.hypothesis_test`](../services/analytics/contracts/README.md#hypothesis_test) |
| D01 至 D04 | [研究分析](../services/analytics/contracts/README.md#mcp) | [`analytics.causal_inference`](../services/analytics/contracts/README.md#causal_inference)、[`analytics.forecast`](../services/analytics/contracts/README.md#forecast)、[`analytics.segment`](../services/analytics/contracts/README.md#segment)、[`analytics.text_topics`](../services/analytics/contracts/README.md#text_topics) |
| R01、R02、R04 | [展示](../services/visualization/contracts/README.md#mcp) | [`visualization.create_chart`](../services/visualization/contracts/README.md#create_chart)、[`visualization.create_table`](../services/visualization/contracts/README.md#create_table)、[`visualization.render_report`](../services/visualization/contracts/README.md#render_report) |
| B11、B12 | [看板与导出](../services/visualization/capabilities/composition.md#artifact) | [`visualization.create_dashboard`](../services/visualization/contracts/README.md#create_dashboard)、[`visualization.export`](../services/visualization/contracts/README.md#export) |
| B07、B13 | [知识](../services/knowledge/contracts/README.md#mcp) | [`knowledge.search`](../services/knowledge/contracts/README.md#search)、[`knowledge.retrieve_document`](../services/knowledge/contracts/README.md#retrieve_document)、[`knowledge.get_business_context`](../services/knowledge/contracts/README.md#get_business_context)、[`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history) |
| D08 | [共享发布](../services/knowledge/capabilities/publication.md#publish) | [`knowledge.publish_case`](../services/knowledge/contracts/README.md#publish_case) |
| Q03 至 Q06、C01 至 C05、R01 至 R05 | [质量](../services/quality/contracts/README.md#mcp) | [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)、[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset)、[`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation)、[`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) |
| B08、B14 | [跨源对账](../services/quality/capabilities/reconciliation.md#reconcile) | [`quality.reconcile_metrics`](../services/quality/contracts/README.md#reconcile_metrics) |
| B09、B10 | [监控](../services/monitoring/contracts/README.md#mcp) | [`monitoring.create_monitor`](../services/monitoring/contracts/README.md#create_monitor)、[`monitoring.subscribe_event`](../services/monitoring/contracts/README.md#subscribe_event)、[`monitoring.disable_monitor`](../services/monitoring/contracts/README.md#disable_monitor)、[`monitoring.detect_anomaly`](../services/monitoring/contracts/README.md#detect_anomaly)、[`monitoring.get_alerts`](../services/monitoring/contracts/README.md#get_alerts)、[`monitoring.get_metric_status`](../services/monitoring/contracts/README.md#get_metric_status) |
| D09 | [长期变化](../services/monitoring/capabilities/detection.md#detection) | [`monitoring.detect_change_point`](../services/monitoring/contracts/README.md#detect_change_point) |
| D05、D06、D11 | [决策](../services/decision/contracts/README.md#mcp) | [`decision.simulate`](../services/decision/contracts/README.md#simulate)、[`decision.evaluate_roi`](../services/decision/contracts/README.md#evaluate_roi)、[`decision.evaluate_risk`](../services/decision/contracts/README.md#evaluate_risk)、[`decision.optimize`](../services/decision/contracts/README.md#optimize)、[`decision.compare_strategies`](../services/decision/contracts/README.md#compare_strategies) |
| B11、B12 | [交付](../services/action/contracts/README.md#mcp) | [`action.send_message`](../services/action/contracts/README.md#send_message)、[`action.publish_report`](../services/action/contracts/README.md#publish_report)、[`action.create_ticket`](../services/action/contracts/README.md#create_ticket)、[`action.create_task`](../services/action/contracts/README.md#create_task)、[`action.update_document`](../services/action/contracts/README.md#update_document)、[`action.get_task_status`](../services/action/contracts/README.md#get_task_status) |
| D11 | [受控执行](../services/action/architecture.md#budget) | [`action.trigger_workflow`](../services/action/contracts/README.md#trigger_workflow) |
| D10 | [记忆与修正](../services/memory/contracts/README.md#mcp) | [`memory.save_context`](../services/memory/contracts/README.md#save_context)、[`memory.retrieve_context`](../services/memory/contracts/README.md#retrieve_context)、[`memory.get_analysis_history`](../services/memory/contracts/README.md#get_analysis_history)、[`memory.get_user_preference`](../services/memory/contracts/README.md#get_user_preference)、[`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) |
| D07、D08 | [效果与候选](../services/memory/capabilities/outcome.md#outcome) | [`memory.track_outcome`](../services/memory/contracts/README.md#track_outcome)、[`memory.save_verified_case`](../services/memory/contracts/README.md#save_verified_case) |
| K01 | [平台目录](../platform/contracts/platform.yaml) | `platform.list_refs` |
| K02 | [平台目录](../platform/contracts/platform.yaml) | `platform.get_task`、`platform.cancel_task` |
| K08 | [平台目录](../platform/contracts/platform.yaml) | `platform.submit_task`、`platform.resolve_task` |

上表覆盖 76 个领域工具的 77 组领域契约和 5 个平台工具。`semantic.resolve_entity` 的主用例统一为 B14，与[追踪表](traceability.md#semantic.resolve_entity-v1)一致。B11 与 B12 两行的工具按[已启用渠道的子项](#channels)选择。

**易漏的变体**　B08 加入透视单元格冲突、授权保存与过期清理，保存共享数据集经托管流程。B10 并行返回统计偏离与业务等级，核对二者不互相覆盖。B11 分别发消息和发布受控报告。B12 分别验证团队工单、个人任务、文档并发修改和操作回执。D08 同时验证获准与拒绝发布。D10 分别验证本人、同项目其他成员和外部宿主。

<a id="gates"></a>

## 进入下一阶段前的决定

下表是产品阶段的放行，确认人都是 RDE 产品团队内的角色，以及参与试用的 FDE 代表。企业侧负责人的签收属于[交付验收](../delivery/README.md#acceptance)，不在本表。

| 阶段 | 谁给出独立确认 | 必须出示 | 暂停或回滚条件 |
| --- | --- | --- | --- |
| P0 | RDE 产品团队的方法负责人、分析师、数据负责人、安全负责人和产品验收人 | 20 项任务及正反变体记录，口径与快照清单，两个取数路径核对，错误披露和越权检查。机制项 K01 至 K07 中属于 P0 的部分，以及行业中立项 K09 至 K12。M0 结束时先按[垂直切片范围](#p0)做一次中间确认，并核对[止损条件](README.md#targets) | 关键数字错误、缺数放行、越权、无证据或无法追踪，停用相关分支 |
| P1 | 业务值班负责人、政策负责人、资料管理员、平台负责人，以及每个已启用渠道的负责人 | B01 至 B10、B13、B14。B11 与 B12 只验[已启用渠道的子项](#channels)，未启用的渠道记为不适用并登记原因，不阻塞放行。另需 25 个受控窗口、独立历史标注、接入权限差异、模拟回执与重复投递记录，以及机制项 K05、K07、K08 | 误发、重复生效、告警混淆、未经授权订阅或受限证据外泄，冻结外部操作并先对账。单个渠道出问题时只停用该渠道 |
| P2 | 决策负责人、财务、研究审核人、治理与执行负责人 | D01 至 D11、人工基线、可行性复算、完整复盘周期、许可和撤回演练、失败反例 | 漏掉硬约束、擅改目标、事实与模型混淆、未核对真实执行或越权记忆，退回只读分析或人工方案 |

1. **跨阶段复用**　进入后续阶段重跑已有受影响用例和[平台跨域检查](../platform/acceptance.md#checks)。旧版工具契约、旧模板、策略变更、身份撤销、超时恢复、预算和暂停路径都要检查。
2. **区分安全底线与业务目标**　测试中任何一次越权、未批准外部生效、确定性基准错误或伪造证据都需修复并重验。对话成功率、召回、处理耗时、复盘覆盖和成本的[发布目标](README.md#targets)先用路线图给出的初始目标值，再用首批交付的现场基线校准，按[评测定义](../platform/capabilities/evaluation.md#evaluation)报告分母和排除项。
3. **确认受限范围**　没有真实渠道对账能力、没有合法外部接入或没有事实数据时，分别只可确认隔离演练、模拟宿主或样例计算。缺项由对应责任人登记，不能宣称生产通过。
4. **回滚也要验收**　先停止新影响，再核实未决操作，恢复已知稳定的定义和模板。外部已生效部分按目标系统规则另行补救。将失败原因、被影响对象、修复版本和复测结论一起归档。

[返回方案总览](../README.md) · [架构审查](../architecture/review.md) · [各阶段建设工作包](README.md#roadmap)
