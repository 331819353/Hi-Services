# VIS-04　内容组合

[文档首页](../../../README.md) / [全部服务](../../README.md) / [展示服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/visualization.yaml)

## 看板刷新时怎样避免混入旧批次？

为一次筛选生成视图版本与组件清单，锁定统一窗口和可见范围。按必需、可选分类收集组件，交叉核对总数、单位、口径和正文引用。

仅在本版必需组件均通过后切换可见视图。迟到结果不能倒退新视图。保留旧版需明确其截止并重验权限，否则停用旧版。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 报告、看板和获准正文流程调用 `composeReport`、`composeDashboard` 或内部 `renderBody` |
| 输入 → 产出 | 模板、绑定、组件、视图批次 → `Document`、`View` 或 `Body` |
| 必须守住的边界 | 锁定论断及版面位置。正文只生成内容，不选择接收人、不建工单、不发消息 |
| 核对记录 | [`visualization_view`](../data-model.md#table-visualization-view) · [`visualization_binding`](../data-model.md#table-visualization-binding) |
| 协作模块 | [VIS-03 图表与表格](components.md) · [VIS-06 产物与访问](artifact-access.md) |
| 主责入口 | [`visualization.render_report`](../contracts/README.md#render_report) · [`visualization.create_dashboard`](../contracts/README.md#create_dashboard) |

<a id="artifact"></a>

## 看板、导出与内容变更

### 看板如何避免“同屏不同数”

1. **定义视图**　登记组件所需口径、允许的筛选项与值域、刷新策略、统一时区和可忍受的水位差。默认冻结为一套已审的视图版本。
2. **区分显示操作与业务选择**　只切换颜色或展开已授权的行，可在本版查看器内完成。将全站切为渠道 A 会改变分母，按该范围取已有核验结果，或发起新计划。未经批准的筛选值不能进入查询。
3. **冻结刷新批次**　每个组件都带窗口、输入及质量记录。跨组件要做比较时必须满足同批可比条件，按整版替换。个别组件超时仅可继续展示仍获授权、时效与质量均合格且标明截止时间的旧版，条件失效则下线。不能拼装成“最新”合计。
4. **共享动态视图**　固定快照授权只覆盖当次内容。长期看板另需受众、筛选、敏感级别和刷新边界的持续授权。每次刷新重新鉴权、校验、记录版本，超范围时暂停更新。
5. **防止推断**　由平台和数据策略处理最小群组、相邻查询差分及互补抑制。对小群体显示“受限”时，同时检查合计、脚注、筛选组合、下载与历史快照是否可反推。风险不可解时缩小展示范围。

## 验收方法

新批次的表格先到，图表超时，随后旧图返回。不可拼出一张新表配旧图的看板。重试成功后检查全部组件来自同一视图版本。

**关联检查**　[VIS-T04](../acceptance.md#check-vis-t04) · [VIS-T07](../acceptance.md#check-vis-t07)
