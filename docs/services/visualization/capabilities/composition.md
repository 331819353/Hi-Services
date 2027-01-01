# VIS-04　内容组合

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 看板刷新时怎样避免混入旧批次？

为一次筛选生成视图版本与组件清单，锁定统一窗口和可见范围。按必需、可选分类收集组件，交叉核对总数、单位、口径和正文引用。

仅在本版必需组件均通过后切换可见视图。迟到结果不能倒退新视图。保留旧版需明确其截止并重验权限，否则停用旧版。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 公开工具进入后分别调用 `composeReport`、`composeDashboard` 和 `renderBody`。`renderBody` 对应 `render_report` 的 `message_body`、`ticket_body` 模式，不再是只供内部流程的旁路 |
| 输入 → 产出 | 模板、绑定、组件、内联论断、视图批次 → `Document`、`View` 或 `Body`，并登记 `claims_ref`、`batch_ref` |
| 必须守住的边界 | 锁定论断及版面位置。正文只生成内容，不选择接收人、不建工单、不发消息。看板只产出定义版本和视图版本，不更新默认视图指针 |
| 核对记录 | [`visualization_view`](../data-model.md#table-visualization-view) · [`visualization_binding`](../data-model.md#table-visualization-binding) |
| 协作模块 | [VIS-03 图表与表格](components.md) · [VIS-06 产物与访问](artifact-access.md) |
| 主责入口 | [`visualization.render_report`](../contracts/README.md#render_report) · [`visualization.create_dashboard`](../contracts/README.md#create_dashboard) |

<a id="artifact"></a>

<a id="boundary"></a>

## 同一份日报内如何接收待核组件

[支付场景 P17–P19](../../../scenarios/payment.yaml)里，渠道表是同一份日报的中间产物。只有受信计划事前声明了这条依赖，且运行、主体、用途、受众、授权投影和证据版本相符，才能申请隔离组合。展示服务核实组件 `content_check=PASS`、源数据和计算检查有效，按组合用途取得 `CheckUse=ALLOW` 后，在隔离区读取冻结的表格。不能用独立预览时收到的 `WAIT` 作为组合许可。

按组件清单将单元格、合计、文字、限制语及其来源逐项映射到整稿位置，记录嵌入组件版本和摘要。整稿只使用已嵌入的内容，不能借链接访问尚未单独复核的组件。缺一项映射、来源失效或出现明确阻断，暂停整稿使用。`render_report` 登记内联论断得到 `claims_paid_daily_42@1`。[独立核验](../../quality/capabilities/evidence-review.md)以输出的 `claim_manifest_ref`，即 `map_paid_report_42`，为整稿清单，用 `review_paid_embedded_cells_42` 核对嵌入表格的位置、隐藏信息与总计来源。复核通过后，只能为该版报告继续判断权限。单独打开表格、另做看板或跨任务复用须另有该组件适用的独立检查。

## 看板与内容变更

### 看板如何避免“同屏不同数”

1. **定义视图**　登记组件所需口径、允许的筛选项与值域、刷新策略、统一时区和可忍受的水位差。默认冻结为一套已审的视图版本。
2. **区分显示操作与业务选择**　只切换颜色或展开已授权的行，可在本版查看器内完成。将全站切为渠道 A 会改变分母，按该范围取已有核验结果，或发起新计划。未经批准的筛选值不能进入查询。
3. **冻结刷新批次**　每个组件都带窗口、输入及质量记录。跨组件要做比较时必须满足同批可比条件，按整版生成新视图版本。读者默认看到哪一版由发布决定，见下文。个别组件超时仅可继续展示仍获授权、时效与质量均合格且标明截止时间的旧版，条件失效则下线。不能拼装成“最新”合计。
4. **共享动态视图**　固定快照授权只覆盖当次内容。长期看板另需受众、筛选、敏感级别和刷新边界的持续授权。每次刷新重新鉴权、校验、记录版本，超范围时暂停更新。
5. **防止推断**　由平台和数据策略处理最小群组、相邻查询差分及互补抑制。对小群体显示“受限”时，同时检查合计、脚注、筛选组合、下载与历史快照是否可反推。风险不可解时缩小展示范围。

### 新视图何时成为默认视图

`visualization.create_dashboard` 是计算工具，只产出有版本的看板定义和本次固定视图，输出的 `default_view_updated` 恒为 `false`。未发布的视图只能由有权者凭 `viewer_ref` 预览。要让它成为某个范围的默认视图，须经 [`action.publish_report`](../../action/contracts/README.md#publish_report) 把视图 `artifact_ref` 发布到获准空间。操作结案后交付服务发布 `action.operation.settled`，[VIS-06](artifact-access.md) 订阅该事件，校验批次顺序和头修订号后更新默认视图指针。这样改变读者所见的动作有意图、批准和回执，计算工具不产生对外可见的副作用。

### 哪些组件允许暂缺

`definition_ref` 固定槽位、布局、依赖和可选项的缺失文案。`batch_ref` 绑定本次筛选后的来源，首次由调用方内联提交 `batch`（窗口、水位、快照和质量引用），VIS-04 校验后登记并返回引用。`filter_contract_ref` 是经治理发布的定义版本。把请求中的每个 `component_ref` 配到唯一槽位，逐一检查范围和版本，缺少必填项不能靠缩小布局过关。刷新时保留定义，只替换此次经核验的组件引用并冻结到新视图清单。

从标题、关键指标、限制语和必需组件出发，沿引用逐项标记依赖。原标为可选的组件一旦支撑必需内容，也须到齐。存在环或找不到声明的槽位，拒绝该定义。只有事前允许省略、无必需内容引用的组件，才能在整版复核前换成缺失说明，禁止拿上次的组件补位。

例如主标题写“渠道 A 本日支付 360 人”，唯一证据在可选的渠道表内。即使全站 800 人已核准，缺表也不能切换默认视图。改用独立绑定全站控制量的标题，且模板允许渠道表缺席时，新版可标明渠道明细暂缺并单独送审。两个版本均不能从 800 人推算渠道 A。

## 验收方法

新批次的表格先到，必需图表超时，随后旧图返回。不可拼出一张新表配旧图的看板。重试成功后检查全部组件来自同一视图版本。

**关联检查**　[VIS-T04](../acceptance.md#check-vis-t04) · [VIS-T07](../acceptance.md#check-vis-t07)
