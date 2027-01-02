# 工具版本、模块、工作包和验收追踪

[文档首页](../README.md)　　[工作包](README.md) · [产品验收](acceptance.md) · [设计核验](verification.md) · [服务目录](../services/README.md) · [契约移交](../engineering/contracts.md#layout) · [方法包依赖](../engineering/skills.md#catalog)

> **工程规格 v0.2**　场景团队可从一个工具找到对应的领域模块、建设工作与验收入口。共 76 个领域工具、77 组领域契约，另有 5 个平台工具，覆盖原 24 个 Skill、45 个业务用例和 v0.4 新增的 8 个机制验收项，v0.5 另增 4 个行业中立与交付面验收项。全部 80 个模块另有到工作包和阶段的映射。下表是追踪关系，结果仍待真实系统验收。

[服务目录](../services/README.md) · [工作包 W00–W25](README.md#packages) · [面向 FDE 的产品面](#product-surface) · [平台工具](#platform) · [具名流程](#workflows) · [候选工具](#candidates) · [模块映射](#module-map) · [Skill 编号](../skills/README.md#skills) · [业务验收编号](acceptance.md) · [三条联调样例](../scenarios/README.md)

**读法**　每行仅标首建工作包。W00、W01 和 W20 负责产品需求校准、基准和综合验收，不单独占用工具。W21 至 W25 是[面向 FDE 的产品面](#product-surface)，同样不占用工具。W02 及其后续部分 W02b、W02c 首建 5 个平台工具，W02d 不占用工具。任务列中的 S 编号按[工程依赖](../engineering/skills.md#catalog)含条件核验分支标注，编号与 [Skill 登记表](../skills/README.md#registry)一一对应，机器引用写作 `机器名@主版本`，例如 S01 即 `metric-query@1`，另有受控的直接调用、宿主检查和正式流程。单独授权的目录探查可以辅助取数或加工，不会因此成为该 Skill 的默认工具。关联业务用例可验证正常行为或应拒绝的边界，不能据此提前开放后续阶段的能力。例如 R06 用来验证只读任务不能发送。C06 对 v1 验证拒绝月度金额，对 v2 追加相容报文。S23 是 P2 的可选使用方，只有跨期且可比才按指标类型选对应版本。同窗预算与实投不用趋势工具。S13 可消费授权文件解析的结果，文件读取本身在流程中单独授权。

**操作模式**　按[修订决议 M1](../architecture/revision-v0.4.md#modes) 标注。`autonomous` 表示获准宿主可以直接调用。`managed` 表示只能由托管任务中的受信步骤调用，不向宿主的工具发现暴露。全部执行工具，以及 `monitoring.create_monitor`、`monitoring.subscribe_event`、`monitoring.disable_monitor`、`knowledge.publish_case`、`processing.create_dataset` 和 `memory.save_verified_case` 为 `managed`，共 12 组。其余 65 组领域契约和 5 个平台工具为 `autonomous`。托管模式工具的“任务或入口”列所写的 Skill，指该 Skill 说明何时提交对应的具名流程，不表示宿主直接调用。

**候选**　任务列带“候选”的工具没有场景和 Skill 驱动，[待 W00 证据确认](#candidates)。

**编号范围**　业务验收 Q、C、R、B、D 来自原验收计划，K 是 v0.4 新增的[契约与控制机制验收](acceptance.md#mechanisms)，K09 至 K12 是 v0.5 新增的[行业中立与交付面验收](acceptance.md#neutrality)。B11 与 B12 按[已启用渠道的子项](acceptance.md#channels)验收。末列以场景名区分样例步骤，编号只在各自文件内有效。“单项”表示借助对应 YAML 的 `example` 联调，可加领域反例，不要求把全部方法塞入三条场景。工具名后 @1、@2 为平台版本标注，实际调用使用原名。

[数据](#data) · [语义](#semantic) · [规则](#rule) · [数据加工](#processing) · [分析](#analytics) · [展示](#visualization) · [知识](#knowledge) · [质量](#quality) · [监控](#monitoring) · [决策](#decision) · [交付与执行](#action) · [记忆与反馈](#memory) · [平台工具](#platform)

<a id="data"></a>

## 数据

[工程模块](../services/data/README.md#modules) · [逐项契约](../services/data/contracts/data.yaml) · [领域反例](../services/data/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="data.list_sources-v1"></a>[`data.list_sources@1`](../services/data/contracts/README.md#list_sources) | P0 读 | autonomous | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.search_tables-v1"></a>[`data.search_tables@1`](../services/data/contracts/README.md#search_tables) | P0 读 | autonomous | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.get_schema-v1"></a>[`data.get_schema@1`](../services/data/contracts/README.md#get_schema) | P0 读 | autonomous | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.query-v1"></a>[`data.query@1`](../services/data/contracts/README.md#query) | P0 算 | autonomous | [DATA-03](../services/data/capabilities/query-executor.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01) | [Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07)、[Q08](acceptance.md#Q08) | [库存 S07](../scenarios/stockout.yaml)、[支付 P08](../scenarios/payment.yaml) |
| <a id="data.get_dataset-v1"></a>[`data.get_dataset@1`](../services/data/contracts/README.md#get_dataset) | P0 读 | autonomous | [DATA-05](../services/data/capabilities/dataset.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01) | [Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07)、[Q08](acceptance.md#Q08) | [库存 S10](../scenarios/stockout.yaml) |
| <a id="data.get_lineage-v1"></a>[`data.get_lineage@1`](../services/data/contracts/README.md#get_lineage) | P1 读 | autonomous | [DATA-06](../services/data/capabilities/lineage.md) | [W11](README.md#W11) | [S13](../skills/README.md#S13)／直接 | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.read_file-v1"></a>[`data.read_file@1`](../services/data/contracts/README.md#read_file) | P1 算 | autonomous | [DATA-04](../services/data/capabilities/file-reader.md) | [W11](README.md#W11) | 直接 · [候选](#candidates) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/data/contracts/data.yaml) |

<a id="semantic"></a>

## 语义

[工程模块](../services/semantic/README.md#modules) · [逐项契约](../services/semantic/contracts/semantic.yaml) · [领域反例](../services/semantic/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="semantic.search_metrics-v1"></a>[`semantic.search_metrics@1`](../services/semantic/contracts/README.md#search_metrics) | P0 读 | autonomous | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S04](../scenarios/stockout.yaml) |
| <a id="semantic.get_metric_definition-v1"></a>[`semantic.get_metric_definition@1`](../services/semantic/contracts/README.md#get_metric_definition) | P0 读 | autonomous | [SEMANTIC-01](../services/semantic/capabilities/definition-registry.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S05](../scenarios/stockout.yaml) |
| <a id="semantic.resolve_dimension-v1"></a>[`semantic.resolve_dimension@1`](../services/semantic/contracts/README.md#resolve_dimension) | P0 算 | autonomous | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [单项](../services/semantic/contracts/semantic.yaml) |
| <a id="semantic.generate_query-v1"></a>[`semantic.generate_query@1`](../services/semantic/contracts/README.md#generate_query) | P0 算 | autonomous | [SEMANTIC-06](../services/semantic/capabilities/logical-plan.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S06](../scenarios/stockout.yaml)、[支付 P07](../scenarios/payment.yaml) |
| <a id="semantic.resolve_entity-v1"></a>[`semantic.resolve_entity@1`](../services/semantic/contracts/README.md#resolve_entity) | P1 读 | autonomous | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W12](README.md#W12) | 直接 · [候选](#candidates) | [B14](acceptance.md#B14) | [单项](../services/semantic/contracts/semantic.yaml) |
| <a id="semantic.get_metric_relationship-v1"></a>[`semantic.get_metric_relationship@1`](../services/semantic/contracts/README.md#get_metric_relationship) | P1 读 | autonomous | [SEMANTIC-04](../services/semantic/capabilities/measure-planning.md) | [W12](README.md#W12) | [S07](../skills/README.md#S07) | [B02](acceptance.md#B02) | [单项](../services/semantic/contracts/semantic.yaml) |

<a id="rule"></a>

## 规则

[工程模块](../services/rule/README.md#modules) · [逐项契约](../services/rule/contracts/rule.yaml) · [领域反例](../services/rule/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="rule.get-v1"></a>[`rule.get@1`](../services/rule/contracts/README.md#get) | P1 读 | autonomous | [RUL-02](../services/rule/capabilities/version-selection.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [库存 S14](../scenarios/stockout.yaml) |
| <a id="rule.validate-v1"></a>[`rule.validate@1`](../services/rule/contracts/README.md#validate) | P1 算 | autonomous | [RUL-06](../services/rule/capabilities/replay.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [单项](../services/rule/contracts/rule.yaml) |
| <a id="rule.match-v1"></a>[`rule.match@1`](../services/rule/contracts/README.md#match) | P1 算 | autonomous | [RUL-04](../services/rule/capabilities/evaluation.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [单项](../services/rule/contracts/rule.yaml) |
| <a id="rule.evaluate-v1"></a>[`rule.evaluate@1`](../services/rule/contracts/README.md#evaluate) | P1 算 | autonomous | [RUL-04](../services/rule/capabilities/evaluation.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) [S22](../skills/README.md#S22) | [B01](acceptance.md#B01)、[B10](acceptance.md#B10)、[D06](acceptance.md#D06)、[D11](acceptance.md#D11) | [库存 S16](../scenarios/stockout.yaml)、[支付 P15](../scenarios/payment.yaml)、[投放 C01a](../scenarios/campaign.yaml)、[投放 C06](../scenarios/campaign.yaml)、[投放 C14](../scenarios/campaign.yaml) |
| <a id="rule.calculate_score-v1"></a>[`rule.calculate_score@1`](../services/rule/contracts/README.md#calculate_score) | P2 算 | autonomous | [RUL-05](../services/rule/capabilities/scoring.md) | [W15](README.md#W15) | 直接 · [候选](#candidates) | [D09](acceptance.md#D09) | [单项](../services/rule/contracts/rule.yaml) |

<a id="processing"></a>

## 数据加工

[工程模块](../services/processing/README.md#modules) · [逐项契约](../services/processing/contracts/processing.yaml) · [领域反例](../services/processing/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="processing.transform-v1"></a>[`processing.transform@1`](../services/processing/contracts/README.md#transform) | P0 算 | autonomous | [PROCESSING-02](../services/processing/capabilities/transform.md) | [W06](README.md#W06) | [S02](../skills/README.md#S02) | [Q04](acceptance.md#Q04)、[Q06](acceptance.md#Q06) | [库存 S28](../scenarios/stockout.yaml) |
| <a id="processing.aggregate-v1"></a>[`processing.aggregate@1`](../services/processing/contracts/README.md#aggregate) | P0 算 | autonomous | [PROCESSING-04](../services/processing/capabilities/aggregate.md) | [W06](README.md#W06) | [S02](../skills/README.md#S02) | [Q04](acceptance.md#Q04)、[Q06](acceptance.md#Q06) | [库存 S30](../scenarios/stockout.yaml) |
| <a id="processing.join-v1"></a>[`processing.join@1`](../services/processing/contracts/README.md#join) | P1 算 | autonomous | [PROCESSING-03](../services/processing/capabilities/join.md) | [W11](README.md#W11) | [S02](../skills/README.md#S02) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [库存 S26](../scenarios/stockout.yaml) |
| <a id="processing.pivot-v1"></a>[`processing.pivot@1`](../services/processing/contracts/README.md#pivot) | P1 算 | autonomous | [PROCESSING-04](../services/processing/capabilities/aggregate.md) | [W11](README.md#W11) | [S02](../skills/README.md#S02) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/processing/contracts/processing.yaml) |
| <a id="processing.create_dataset-v1"></a>[`processing.create_dataset@1`](../services/processing/contracts/README.md#create_dataset) | P1 写 | managed | [PROCESSING-05](../services/processing/capabilities/result-registration.md) | [W11](README.md#W11) | 直接 · [候选](#candidates) | [B08](acceptance.md#B08) | [单项](../services/processing/contracts/processing.yaml) |
| <a id="processing.run_python-v1"></a>[`processing.run_python@1`](../services/processing/contracts/README.md#run_python) | P2 算 | autonomous | [PROCESSING-06](../services/processing/capabilities/sandbox.md) | [W15](README.md#W15) | 受控流程 · [候选](#candidates) | [D09](acceptance.md#D09) | [单项](../services/processing/contracts/processing.yaml) |

<a id="analytics"></a>

## 分析

[工程模块](../services/analytics/README.md#modules) · [逐项契约](../services/analytics/contracts/analytics.yaml) · [领域反例](../services/analytics/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="analytics.trend-v1"></a>[`analytics.trend@1`](../services/analytics/contracts/README.md#trend) | P0 算 | autonomous | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W07](README.md#W07) | [S03](../skills/README.md#S03) [S23](../skills/README.md#S23) | [C01](acceptance.md#C01)、[C02](acceptance.md#C02)、[C03](acceptance.md#C03)、[C04](acceptance.md#C04)、[C05](acceptance.md#C05)、[C06](acceptance.md#C06)、[D07](acceptance.md#D07) | [库存 S11](../scenarios/stockout.yaml)、[支付 P12](../scenarios/payment.yaml) |
| <a id="analytics.trend-v2"></a>[`analytics.trend@2`](../services/analytics/contracts/README.md#trend) | P1 算 | autonomous | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S03](../skills/README.md#S03) [S23](../skills/README.md#S23) | [C06](acceptance.md#C06)、[B14](acceptance.md#B14)、[D07](acceptance.md#D07) | [投放 C17](../scenarios/campaign.yaml) |
| <a id="analytics.attribution-v1"></a>[`analytics.attribution@1`](../services/analytics/contracts/README.md#attribution) | P1 算 | autonomous | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S07](../skills/README.md#S07) | [B02](acceptance.md#B02) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.funnel-v1"></a>[`analytics.funnel@1`](../services/analytics/contracts/README.md#funnel) | P1 算 | autonomous | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S08](../skills/README.md#S08) | [B03](acceptance.md#B03) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.retention-v1"></a>[`analytics.retention@1`](../services/analytics/contracts/README.md#retention) | P1 算 | autonomous | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S09](../skills/README.md#S09) | [B04](acceptance.md#B04) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.correlation-v1"></a>[`analytics.correlation@1`](../services/analytics/contracts/README.md#correlation) | P1 算 | autonomous | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S10](../skills/README.md#S10) | [B05](acceptance.md#B05) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.regression-v1"></a>[`analytics.regression@1`](../services/analytics/contracts/README.md#regression) | P1 算 | autonomous | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S10](../skills/README.md#S10) | [B05](acceptance.md#B05) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.hypothesis_test-v1"></a>[`analytics.hypothesis_test@1`](../services/analytics/contracts/README.md#hypothesis_test) | P1 算 | autonomous | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S11](../skills/README.md#S11) | [B06](acceptance.md#B06) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.causal_inference-v1"></a>[`analytics.causal_inference@1`](../services/analytics/contracts/README.md#causal_inference) | P2 算 | autonomous | [ANA-04](../services/analytics/capabilities/inference.md) | [W15](README.md#W15) | [S17](../skills/README.md#S17) | [D01](acceptance.md#D01) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.forecast-v1"></a>[`analytics.forecast@1`](../services/analytics/contracts/README.md#forecast) | P2 算 | autonomous | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S18](../skills/README.md#S18) | [D02](acceptance.md#D02) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.segment-v1"></a>[`analytics.segment@1`](../services/analytics/contracts/README.md#segment) | P2 算 | autonomous | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S19](../skills/README.md#S19) | [D03](acceptance.md#D03) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.text_topics-v1"></a>[`analytics.text_topics@1`](../services/analytics/contracts/README.md#text_topics) | P2 算 | autonomous | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S20](../skills/README.md#S20) | [D04](acceptance.md#D04) | [单项](../services/analytics/contracts/analytics.yaml) |

<a id="visualization"></a>

## 展示

[工程模块](../services/visualization/README.md#modules) · [逐项契约](../services/visualization/contracts/visualization.yaml) · [领域反例](../services/visualization/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="visualization.create_chart-v1"></a>[`visualization.create_chart@1`](../services/visualization/contracts/README.md#create_chart) | P0 算 | autonomous | [VIS-03](../services/visualization/capabilities/components.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [单项](../services/visualization/contracts/visualization.yaml) |
| <a id="visualization.create_table-v1"></a>[`visualization.create_table@1`](../services/visualization/contracts/README.md#create_table) | P0 算 | autonomous | [VIS-03](../services/visualization/capabilities/components.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [支付 P17](../scenarios/payment.yaml) |
| <a id="visualization.render_report-v1"></a>[`visualization.render_report@1`](../services/visualization/contracts/README.md#render_report) | P0 算 | autonomous | [VIS-04](../services/visualization/capabilities/composition.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [库存 S19](../scenarios/stockout.yaml)、[支付 P18](../scenarios/payment.yaml)、[支付 P20](../scenarios/payment.yaml) |
| <a id="visualization.create_dashboard-v1"></a>[`visualization.create_dashboard@1`](../services/visualization/contracts/README.md#create_dashboard) | P1 算 | autonomous | [VIS-04](../services/visualization/capabilities/composition.md) | [W14](README.md#W14) | [S04](../skills/README.md#S04) | [B12](acceptance.md#B12) | [单项](../services/visualization/contracts/visualization.yaml) |
| <a id="visualization.export-v1"></a>[`visualization.export@1`](../services/visualization/contracts/README.md#export) | P1 算 | autonomous | [VIS-05](../services/visualization/capabilities/export.md) | [W14](README.md#W14) | 直接 · [候选](#candidates) | [B11](acceptance.md#B11)、[B12](acceptance.md#B12) | [单项](../services/visualization/contracts/visualization.yaml) |

<a id="knowledge"></a>

## 知识

[工程模块](../services/knowledge/README.md#modules) · [逐项契约](../services/knowledge/contracts/knowledge.yaml) · [领域反例](../services/knowledge/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="knowledge.search-v1"></a>[`knowledge.search@1`](../services/knowledge/contracts/README.md#search) | P1 读 | autonomous | [KNOW-03](../services/knowledge/capabilities/retrieval.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [单项](../services/knowledge/contracts/knowledge.yaml) |
| <a id="knowledge.retrieve_document-v1"></a>[`knowledge.retrieve_document@1`](../services/knowledge/contracts/README.md#retrieve_document) | P1 读 | autonomous | [KNOW-04](../services/knowledge/capabilities/citations.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [支付 P27](../scenarios/payment.yaml) |
| <a id="knowledge.get_business_context-v1"></a>[`knowledge.get_business_context@1`](../services/knowledge/contracts/README.md#get_business_context) | P1 读 | autonomous | [KNOW-05](../services/knowledge/capabilities/timeline.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [单项](../services/knowledge/contracts/knowledge.yaml) |
| <a id="knowledge.get_event_history-v1"></a>[`knowledge.get_event_history@1`](../services/knowledge/contracts/README.md#get_event_history) | P1 读 | autonomous | [KNOW-05](../services/knowledge/capabilities/timeline.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [支付 P26](../scenarios/payment.yaml) |
| <a id="knowledge.publish_case-v1"></a>[`knowledge.publish_case@1`](../services/knowledge/contracts/README.md#publish_case) | P2 写 | managed | [KNOW-06](../services/knowledge/capabilities/publication.md) | [W19](README.md#W19) | [S24](../skills/README.md#S24)／受控流程 | [D08](acceptance.md#D08) | [投放 C23](../scenarios/campaign.yaml) |

<a id="quality"></a>

## 质量

[工程模块](../services/quality/README.md#modules) · [逐项契约](../services/quality/contracts/quality.yaml) · [领域反例](../services/quality/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="quality.check_readiness-v1"></a>[`quality.check_readiness@1`](../services/quality/contracts/README.md#check_readiness) | P0 算 | autonomous | [QUALITY-02](../services/quality/capabilities/readiness.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01)／按需核验 | [Q03](acceptance.md#Q03)、[Q05](acceptance.md#Q05)、[Q06](acceptance.md#Q06)、[Q08](acceptance.md#Q08) | [库存 S08](../scenarios/stockout.yaml)、[支付 P02](../scenarios/payment.yaml)、[支付 P09](../scenarios/payment.yaml) |
| <a id="quality.validate_dataset-v1"></a>[`quality.validate_dataset@1`](../services/quality/contracts/README.md#validate_dataset) | P0 算 | autonomous | [QUALITY-03](../services/quality/capabilities/dataset-validation.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01) [S02](../skills/README.md#S02) [S22](../skills/README.md#S22)／按需核验 | [Q03](acceptance.md#Q03)、[Q05](acceptance.md#Q05)、[Q06](acceptance.md#Q06)、[Q08](acceptance.md#Q08) | [库存 S09](../scenarios/stockout.yaml)、[库存 S27](../scenarios/stockout.yaml)、[库存 S29](../scenarios/stockout.yaml)、[库存 S31](../scenarios/stockout.yaml)、[支付 P10](../scenarios/payment.yaml)、[投放 C04](../scenarios/campaign.yaml) |
| <a id="quality.validate_calculation-v1"></a>[`quality.validate_calculation@1`](../services/quality/contracts/README.md#validate_calculation) | P0 算 | autonomous | [QUALITY-04](../services/quality/capabilities/reconciliation.md) | [W07](README.md#W07) | [S03](../skills/README.md#S03) [S05](../skills/README.md#S05) [S07](../skills/README.md#S07) [S22](../skills/README.md#S22) [S23](../skills/README.md#S23) | [C01](acceptance.md#C01)、[C02](acceptance.md#C02)、[C03](acceptance.md#C03)、[C04](acceptance.md#C04)、[C05](acceptance.md#C05)、[D06](acceptance.md#D06) | [库存 S12](../scenarios/stockout.yaml)、[支付 P13](../scenarios/payment.yaml)、[投放 C05](../scenarios/campaign.yaml)、[投放 C18](../scenarios/campaign.yaml) |
| <a id="quality.verify_evidence-v1"></a>[`quality.verify_evidence@1`](../services/quality/contracts/README.md#verify_evidence) | P0 算 | autonomous | [QUALITY-05](../services/quality/capabilities/evidence-review.md) | [W08](README.md#W08) | [S05](../skills/README.md#S05)／宿主检查 | [R01](acceptance.md#R01)、[R03](acceptance.md#R03)、[R05](acceptance.md#R05)、[R06](acceptance.md#R06)、[B11](acceptance.md#B11) | [库存 S20](../scenarios/stockout.yaml)、[支付 P19](../scenarios/payment.yaml)、[支付 P21](../scenarios/payment.yaml) |
| <a id="quality.reconcile_metrics-v1"></a>[`quality.reconcile_metrics@1`](../services/quality/contracts/README.md#reconcile_metrics) | P1 算 | autonomous | [QUALITY-04](../services/quality/capabilities/reconciliation.md) | [W11](README.md#W11) | [S13](../skills/README.md#S13) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [库存 S32](../scenarios/stockout.yaml) |

<a id="monitoring"></a>

## 监控

[工程模块](../services/monitoring/README.md#modules) · [逐项契约](../services/monitoring/contracts/monitoring.yaml) · [领域反例](../services/monitoring/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="monitoring.create_monitor-v1"></a>[`monitoring.create_monitor@1`](../services/monitoring/contracts/README.md#create_monitor) | P1 写 | managed | [MON-01](../services/monitoring/capabilities/window.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [库存 S01](../scenarios/stockout.yaml) |
| <a id="monitoring.subscribe_event-v1"></a>[`monitoring.subscribe_event@1`](../services/monitoring/contracts/README.md#subscribe_event) | P1 写 | managed | [MON-05](../services/monitoring/capabilities/subscription.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [库存 S03](../scenarios/stockout.yaml) |
| <a id="monitoring.disable_monitor-v1"></a>[`monitoring.disable_monitor@1`](../services/monitoring/contracts/README.md#disable_monitor) | P1 写 | managed | [MON-01](../services/monitoring/capabilities/window.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [单项](../services/monitoring/contracts/monitoring.yaml) |
| <a id="monitoring.detect_anomaly-v1"></a>[`monitoring.detect_anomaly@1`](../services/monitoring/contracts/README.md#detect_anomaly) | P1 算 | autonomous | [MON-03](../services/monitoring/capabilities/detection.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [单项](../services/monitoring/contracts/monitoring.yaml) |
| <a id="monitoring.get_alerts-v1"></a>[`monitoring.get_alerts@1`](../services/monitoring/contracts/README.md#get_alerts) | P1 读 | autonomous | [MON-04](../services/monitoring/capabilities/incident.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [库存 S24](../scenarios/stockout.yaml) |
| <a id="monitoring.get_metric_status-v1"></a>[`monitoring.get_metric_status@1`](../services/monitoring/contracts/README.md#get_metric_status) | P1 读 | autonomous | [MON-02](../services/monitoring/capabilities/observation.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [支付 P04](../scenarios/payment.yaml) |
| <a id="monitoring.detect_change_point-v1"></a>[`monitoring.detect_change_point@1`](../services/monitoring/contracts/README.md#detect_change_point) | P2 算 | autonomous | [MON-03](../services/monitoring/capabilities/detection.md) | [W15](README.md#W15) | [S15](../skills/README.md#S15) · [候选](#candidates) | [D09](acceptance.md#D09) | [单项](../services/monitoring/contracts/monitoring.yaml) |

<a id="decision"></a>

## 决策

[工程模块](../services/decision/README.md#modules) · [逐项契约](../services/decision/contracts/decision.yaml) · [领域反例](../services/decision/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="decision.simulate-v1"></a>[`decision.simulate@1`](../services/decision/contracts/README.md#simulate) | P2 算 | autonomous | [DEC-03](../services/decision/capabilities/simulation.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C02](../scenarios/campaign.yaml) |
| <a id="decision.optimize-v1"></a>[`decision.optimize@1`](../services/decision/contracts/README.md#optimize) | P2 算 | autonomous | [DEC-04](../services/decision/capabilities/optimization.md) | [W16](README.md#W16) | [S22](../skills/README.md#S22) | [D06](acceptance.md#D06)、[D11](acceptance.md#D11) | [投放 C03](../scenarios/campaign.yaml) |
| <a id="decision.evaluate_roi-v1"></a>[`decision.evaluate_roi@1`](../services/decision/contracts/README.md#evaluate_roi) | P2 算 | autonomous | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C07](../scenarios/campaign.yaml)、[投放 C09](../scenarios/campaign.yaml) |
| <a id="decision.evaluate_risk-v1"></a>[`decision.evaluate_risk@1`](../services/decision/contracts/README.md#evaluate_risk) | P2 算 | autonomous | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C08](../scenarios/campaign.yaml)、[投放 C10](../scenarios/campaign.yaml) |
| <a id="decision.compare_strategies-v1"></a>[`decision.compare_strategies@1`](../services/decision/contracts/README.md#compare_strategies) | P2 算 | autonomous | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C11](../scenarios/campaign.yaml) |

<a id="action"></a>

## 交付与执行

[工程模块](../services/action/README.md#modules) · [逐项契约](../services/action/contracts/action.yaml) · [领域反例](../services/action/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="action.send_message-v1"></a>[`action.send_message@1`](../services/action/contracts/README.md#send_message) | P1 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) | [B11](acceptance.md#B11)、[R06](acceptance.md#R06) | [支付 P23](../scenarios/payment.yaml) |
| <a id="action.publish_report-v1"></a>[`action.publish_report@1`](../services/action/contracts/README.md#publish_report) | P1 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) | [B11](acceptance.md#B11)、[R06](acceptance.md#R06) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.create_ticket-v1"></a>[`action.create_ticket@1`](../services/action/contracts/README.md#create_ticket) | P1 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 | [B12](acceptance.md#B12) | [库存 S22](../scenarios/stockout.yaml) |
| <a id="action.create_task-v1"></a>[`action.create_task@1`](../services/action/contracts/README.md#create_task) | P1 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 · [候选](#candidates) | [B12](acceptance.md#B12) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.update_document-v1"></a>[`action.update_document@1`](../services/action/contracts/README.md#update_document) | P1 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 · [候选](#candidates) | [B12](acceptance.md#B12) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.get_task_status-v1"></a>[`action.get_task_status@1`](../services/action/contracts/README.md#get_task_status) | P1 读 | autonomous | [ACT-05](../services/action/capabilities/reconciliation.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) [S23](../skills/README.md#S23) | [B11](acceptance.md#B11)、[B12](acceptance.md#B12)、[D07](acceptance.md#D07)、[D11](acceptance.md#D11) | [库存 S23](../scenarios/stockout.yaml)、[支付 P24](../scenarios/payment.yaml)、[支付 P25](../scenarios/payment.yaml)、[投放 C16](../scenarios/campaign.yaml) |
| <a id="action.trigger_workflow-v1"></a>[`action.trigger_workflow@1`](../services/action/contracts/README.md#trigger_workflow) | P2 执行 | managed | [ACT-04](../services/action/capabilities/dispatch.md) | [W17](README.md#W17) | 受控流程 | [D11](acceptance.md#D11) | [投放 C15](../scenarios/campaign.yaml) |

<a id="memory"></a>

## 记忆与反馈

[工程模块](../services/memory/README.md#modules) · [逐项契约](../services/memory/contracts/memory.yaml) · [领域反例](../services/memory/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="memory.save_context-v1"></a>[`memory.save_context@1`](../services/memory/contracts/README.md#save_context) | P2 写 | autonomous | [MEM-02](../services/memory/capabilities/context.md) | [W18](README.md#W18) | 直接 · [候选](#candidates) | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.retrieve_context-v1"></a>[`memory.retrieve_context@1`](../services/memory/contracts/README.md#retrieve_context) | P2 读 | autonomous | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 · [候选](#candidates) | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.get_analysis_history-v1"></a>[`memory.get_analysis_history@1`](../services/memory/contracts/README.md#get_analysis_history) | P2 读 | autonomous | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 · [候选](#candidates) | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.get_user_preference-v1"></a>[`memory.get_user_preference@1`](../services/memory/contracts/README.md#get_user_preference) | P2 读 | autonomous | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 · [候选](#candidates) | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.record_feedback-v1"></a>[`memory.record_feedback@1`](../services/memory/contracts/README.md#record_feedback) | P2 写 | autonomous | [MEM-04](../services/memory/capabilities/feedback.md) | [W18](README.md#W18) | 直接 · [候选](#candidates) | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.track_outcome-v1"></a>[`memory.track_outcome@1`](../services/memory/contracts/README.md#track_outcome) | P2 写 | autonomous | [MEM-05](../services/memory/capabilities/outcome.md) | [W19](README.md#W19) | [S23](../skills/README.md#S23) | [D07](acceptance.md#D07) | [投放 C19](../scenarios/campaign.yaml) |
| <a id="memory.save_verified_case-v1"></a>[`memory.save_verified_case@1`](../services/memory/contracts/README.md#save_verified_case) | P2 写 | managed | [MEM-06](../services/memory/capabilities/case-governance.md) | [W19](README.md#W19) | [S24](../skills/README.md#S24) | [D08](acceptance.md#D08) | [投放 C21](../scenarios/campaign.yaml) |

<a id="platform"></a>

## 平台工具

[平台模块](../platform/README.md#modules) · [逐项契约](../platform/contracts/platform.yaml) · [平台契约页](../platform/contracts/README.md#platform-tools) · [执行模式的裁决](../architecture/revision-v0.4.md#modes)

平台工具不计入 76 个领域工具。它们是宿主发现定义版本、查询挂起操作和委托托管流程的入口，本身都是自主模式。

| 名称与版本 | 首发及操作 | 操作模式 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="platform.list_refs-v1"></a>`platform.list_refs@1` | P0 读 | autonomous | [CP01](../platform/capabilities/registry.md) | [W02](README.md#W02) | 直接 | [K01](acceptance.md#K01) | [单项](../platform/contracts/platform.yaml)，三份场景未调用 |
| <a id="platform.get_task-v1"></a>`platform.get_task@1` | P0 读 | autonomous | [CP03](../platform/capabilities/orchestration.md) | [W02b](README.md#W02b) | 直接 | [K02](acceptance.md#K02)、[K08](acceptance.md#K08) | [库存 S07a、S20b](../scenarios/stockout.yaml)、[支付 P18a](../scenarios/payment.yaml)、[投放 C03a、C11b](../scenarios/campaign.yaml) |
| <a id="platform.cancel_task-v1"></a>`platform.cancel_task@1` | P0 写 | autonomous | [CP03](../platform/capabilities/orchestration.md) | [W02b](README.md#W02b) | 直接 | [K02](acceptance.md#K02)、[K07](acceptance.md#K07) | [单项](../platform/contracts/platform.yaml)，三份场景未调用 |
| <a id="platform.submit_task-v1"></a>`platform.submit_task@1` | P1 写 | autonomous | [CP03](../platform/capabilities/orchestration.md) | [W02c](README.md#W02c) | 直接，提交[登记的具名流程](#workflows) | [K07](acceptance.md#K07)、[K08](acceptance.md#K08) | [库存 S00、S18a](../scenarios/stockout.yaml)、[支付 P00、P21a](../scenarios/payment.yaml)、[投放 C11a、C19a、C21a](../scenarios/campaign.yaml) |
| <a id="platform.resolve_task-v1"></a>`platform.resolve_task@1` | P1 写 | autonomous | [CP03](../platform/capabilities/orchestration.md) | [W02c](README.md#W02c) | 直接 | [K07](acceptance.md#K07)、[K08](acceptance.md#K08) | [投放 C11c](../scenarios/campaign.yaml) |

`platform.get_task` 与 `platform.cancel_task` 属于 P0，在 M1 随首个 `async_capable` 工具启用挂起路径时交付。M0 只交付 `platform.list_refs`。三份场景共 13 次平台工具调用，其中 `platform.submit_task` 7 次、`platform.get_task` 5 次、`platform.resolve_task` 1 次。`platform.list_refs` 与 `platform.cancel_task` 没有场景步骤，按契约 `example` 单项联调。三个写工具必带 `idempotency_key`，所以都挂 K07。

<a id="workflows"></a>

## 具名流程到场景、工作包和阶段

具名流程的权威清单是[具名流程登记表](../engineering/workflow.md#registry)，共 11 个，登记类别 `platform.workflow`。下表只追踪它们落到哪条场景、由哪个工作包首建、在哪个阶段放行。Skill 列用[Skill 登记表](../skills/README.md#registry)的主版本引用。全部流程都依赖 [W02c](README.md#W02c) 交付的多步流程与 `platform.submit_task`。

| 具名流程 | `skill_refs` | 场景步骤 | 首建包 | 依赖包 | 阶段与里程碑 | 验收 |
| --- | --- | --- | --- | --- | --- | --- |
| `paid-daily-review@1` | `metric-query@1`、`metric-analysis@1` | [支付 P00–P13](../scenarios/payment.yaml)，运行 `review` | [W02c](README.md#W02c) | [W05](README.md#W05)、[W07](README.md#W07) | P1，M2 | [K08](acceptance.md#K08) |
| `paid-daily-evaluation@1` | `alert-triage@1` | [支付 P03–P16](../scenarios/payment.yaml)，运行 `monitor` | [W10](README.md#W10) | [W09](README.md#W09)、[W02c](README.md#W02c) | P1，M2 | [B10](acceptance.md#B10) |
| `approved-report-delivery@1` | `report-delivery@1` | [支付 P21a–P23](../scenarios/payment.yaml)，运行 `delivery` | [W14](README.md#W14) | [W08](README.md#W08)、[W02c](README.md#W02c) | P1，M2 | [K08](acceptance.md#K08)、[B11](acceptance.md#B11) |
| `east-new-customer-review@1` | `metric-query@1`、`metric-analysis@1`、`attribution-analysis@1`、`report-generation@1`、`report-review@1` | 未进场景，见[月报](../engineering/workflow.md#month) | [W12](README.md#W12) | [W08](README.md#W08)、[W02c](README.md#W02c) | P1，M2 | [K08](acceptance.md#K08)、[B02](acceptance.md#B02)、[B14](acceptance.md#B14) |
| `stock-monitor-setup@1` | `monitor-setup@1` | [库存 S00–S03](../scenarios/stockout.yaml)，运行 `setup` | [W10](README.md#W10) | [W02c](README.md#W02c) | P1，M2 | [K08](acceptance.md#K08)、[B09](acceptance.md#B09) |
| `stock-daily-evaluation@1` | `alert-triage@1` | [库存 S13–S18、S24](../scenarios/stockout.yaml)，运行 `monitor` | [W10](README.md#W10) | [W09](README.md#W09)、[W02c](README.md#W02c) | P1，M2 | [B10](acceptance.md#B10) |
| `stock-investigation-ticket@1` | `alert-triage@1` | [库存 S18a–S23](../scenarios/stockout.yaml)，运行 `ticket` | [W14](README.md#W14) | [W10](README.md#W10)、[W02c](README.md#W02c) | P1，M2 | [K08](acceptance.md#K08)、[B12](acceptance.md#B12) |
| `budget-joint-planning@1` | `demand-forecasting@1`、`rule-validation@1`、`scenario-analysis@1`、`strategy-optimization@1`、`report-generation@1`、`report-review@1` | 未进场景，见[联合规划](../engineering/workflow.md#joint) | [W20](README.md#W20) | [W15](README.md#W15)、[W16](README.md#W16) | P2，M3 | [K08](acceptance.md#K08)、[D11](acceptance.md#D11) |
| `budget-limit-apply@1` | 无 | [投放 C11a–C16](../scenarios/campaign.yaml)，运行 `execute` | [W17](README.md#W17) | [W16](README.md#W16)、[W14](README.md#W14) | P2，M3 | [K08](acceptance.md#K08)、[D11](acceptance.md#D11) |
| `case-candidate-curation@1` | `case-curation@1` | [投放 C19a–C21](../scenarios/campaign.yaml)，运行 `curate` | [W19](README.md#W19) | [W18](README.md#W18) | P2，M3 | [K08](acceptance.md#K08)、[D08](acceptance.md#D08) |
| `case-publication@1` | `case-curation@1` | [投放 C21a–C23](../scenarios/campaign.yaml)，运行 `publish` | [W19](README.md#W19) | [W13](README.md#W13) | P2，M3 | [K08](acceptance.md#K08)、[D08](acceptance.md#D08) |

两个日常判定流程由日历触发，不经 `platform.submit_task`，所以不挂 K08。`paid-daily-review@1` 的流程骨架随 W02c 首建，取数与比较步骤复用 W05、W07 的 P0 交付。三份场景用到其中 9 个流程，另 2 个没有场景步骤，按所列验收单项联调。

<a id="candidates"></a>

## 候选工具，待 W00 证据确认

下列 14 个工具首发在 P1 或 P2，既没有出现在三条联调场景中，也没有 Skill 把它作为必需分支，或者只有一项补充验收。它们的契约保留在目录中，标为**候选，待 W00 证据确认**。[W00](README.md#W00) 的产品需求校准给出使用频率和真实样例后，才决定建设、合并或移出。证据来自 FDE 与首批企业的需求，以及各次交付的现场复盘回流。确认之前不排期，不注册。

| 服务 | 候选工具 | 保留在目录中的理由 | W00 需要给出的证据 |
| --- | --- | --- | --- |
| 数据 | `data.read_file` | 财务对账可能以登记文件为输入 | FDE 与首批企业的需求中以文件为输入的比例和文件类型 |
| 语义 | `semantic.resolve_entity` | 跨粒度复盘需要解析实体角色 | 需要单独解析实体的请求，能否由指标与维度解析覆盖 |
| 规则 | `rule.calculate_score` | 固定权重评分卡 | 真实使用评分卡的业务政策 |
| 数据加工 | `processing.create_dataset`、`processing.run_python` | 保存共享数据集，执行已审代码 | 跨任务复用派生数据集的频率。参数化变换无法表达的加工需求 |
| 展示 | `visualization.export` | 导出办公文件 | 真实交付中文件附件的比例和格式 |
| 监控 | `monitoring.detect_change_point` | 长期趋势的变化点 | 值班工单中需要判断长期变化的请求 |
| 交付与执行 | `action.create_task`、`action.update_document` | 个人任务与共享文档渠道 | 企业是否启用这两类渠道及其回执能力 |
| 记忆与反馈 | `memory.save_context`、`memory.retrieve_context`、`memory.get_analysis_history`、`memory.get_user_preference`、`memory.record_feedback` | 跨任务保留上下文、偏好和反馈 | 跨任务复用的真实收益，保存许可和保留期限是否明确 |

此外，按[修订决议 G1](../architecture/revision-v0.4.md#product)，W00 通过前全部 P1 与 P2 详设都是候选。上表是其中证据最弱的部分，即使 W00 通过也要逐项确认。

<a id="module-map"></a>

## 模块到工作包和阶段的映射

上面各表从工具出发，只能看到有公开工具的模块。这张表从模块出发，覆盖全部 80 个模块，即 12 个领域服务的 72 个模块和 8 个平台模块。72 个领域模块中有 47 个是公开工具的主模块，另外 25 个是没有公开工具的内部协作模块，它们由同服务的工具、内部接口、事件或管理流程驱动，同样需要归属到工作包。

**读法**　“首建包”是模块第一次交付可用实现的工作包，“扩展包”是后续增加能力的工作包。“首建里程碑与阶段”按首建包所在的[里程碑](README.md#sequence)给出。按最早可用子集记里程碑。W08 的内部草稿在 M0，独立审稿在 M1。内部能力先于公开操作时，以本表安排内部实现，公开时间看上方工具行。说明列标为候选的，对应工具[待 W00 证据确认](#candidates)，模块的相应部分随之保持候选。

| 模块 | 服务 | 类型 | 首建包 | 扩展包 | 首建里程碑与阶段 | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| [DATA-01 来源与资产目录](../services/data/capabilities/catalog.md) | 数据 | 公开工具主模块 | [W03](README.md#W03) | — | M0，P0 | 目录类工具的主模块 |
| [DATA-02 物理规划与编译](../services/data/capabilities/query-planner.md) | 数据 | 内部协作 | [W05](README.md#W05) | [W11](README.md#W11) | M0，P0 | 内部协作。签发并保存 `query_ref`，登记取数模板。由 `semantic.generate_query` 与 `data.query` 驱动 |
| [DATA-03 读取执行与快照](../services/data/capabilities/query-executor.md) | 数据 | 公开工具主模块 | [W05](README.md#W05) | — | M0，P0 | `data.query` 的主模块 |
| [DATA-04 文件读取与受限探查](../services/data/capabilities/file-reader.md) | 数据 | 公开工具主模块 | [W11](README.md#W11) | — | M2，P1 | `data.read_file` 的主模块，候选 |
| [DATA-05 数据集登记与生命周期](../services/data/capabilities/dataset.md) | 数据 | 公开工具主模块 | [W05](README.md#W05) | [W06](README.md#W06)、[W11](README.md#W11) | M0，P0 | 数据集版本的唯一登记方。W06 起登记派生版本 |
| [DATA-06 血缘与影响查找](../services/data/capabilities/lineage.md) | 数据 | 公开工具主模块 | [W05](README.md#W05) | [W02b](README.md#W02b)、[W11](README.md#W11) | M0，P0 | 只维护数据域内依赖并向 CP06 提供。M0 记录域内来源，M1 向 CP06 登记，M2 才开放血缘查询 |
| [SEMANTIC-01 定义目录与发布](../services/semantic/capabilities/definition-registry.md) | 语义 | 公开工具主模块 | [W04](README.md#W04) | — | M0，P0 | 定义内容状态归本模块，生效状态读自 CP01 |
| [SEMANTIC-02 术语检索与角色解析](../services/semantic/capabilities/term-resolution.md) | 语义 | 公开工具主模块 | [W04](README.md#W04) | [W12](README.md#W12) | M0，P0 | W12 增加 `semantic.resolve_entity`，候选 |
| [SEMANTIC-03 关系与时点推导](../services/semantic/capabilities/inference.md) | 语义 | 内部协作 | [W04](README.md#W04) | [W12](README.md#W12) | M0，P0 | 内部协作。由 SEMANTIC-06 的计划生成驱动 |
| [SEMANTIC-04 粒度与度量分解](../services/semantic/capabilities/measure-planning.md) | 语义 | 公开工具主模块 | [W04](README.md#W04) | [W12](README.md#W12) | M0，P0 | M0 用于粒度与可加性判断。公开工具 `semantic.get_metric_relationship` 在 W12 |
| [SEMANTIC-05 映射匹配](../services/semantic/capabilities/mapping.md) | 语义 | 内部协作 | [W04](README.md#W04) | — | M0，P0 | 内部协作。映射单向引用数据资产，由 SEMANTIC-06 驱动 |
| [SEMANTIC-06 逻辑计划与解释](../services/semantic/capabilities/logical-plan.md) | 语义 | 公开工具主模块 | [W04](README.md#W04) | — | M0，P0 | 保存 `logical_plan_ref` 及其与 `query_ref` 的关联 |
| [RUL-01 政策编译与静态检查](../services/rule/capabilities/compiler.md) | 规则 | 内部协作 | [W09](README.md#W09) | — | M2，P1 | 内部协作。由政策发布的管理流程驱动 |
| [RUL-02 版本解析](../services/rule/capabilities/version-selection.md) | 规则 | 公开工具主模块 | [W09](README.md#W09) | — | M2，P1 | `rule.get` 的主模块 |
| [RUL-03 事实核验与绑定](../services/rule/capabilities/fact-binding.md) | 规则 | 内部协作 | [W09](README.md#W09) | — | M2，P1 | 内部协作。登记内联的事实包并返回 `facts_ref`，由 `rule.match`、`rule.evaluate` 驱动 |
| [RUL-04 条款求值与裁决](../services/rule/capabilities/evaluation.md) | 规则 | 公开工具主模块 | [W09](README.md#W09) | [W10](README.md#W10)、[W16](README.md#W16) | M2，P1 | 公开工具与内部接口 `EvaluateBatch` 是同一用例的两个投影 |
| [RUL-05 评分与约束交付](../services/rule/capabilities/scoring.md) | 规则 | 公开工具主模块 | [W09](README.md#W09) | [W15](README.md#W15)、[W16](README.md#W16) | M2，P1 | W09 交付分级政策。约束集在 W16 被决策消费。`rule.calculate_score` 在 W15，候选 |
| [RUL-06 试算、回放与差异报告](../services/rule/capabilities/replay.md) | 规则 | 公开工具主模块 | [W09](README.md#W09) | — | M2，P1 | `rule.validate` 的主模块 |
| [PROCESSING-01 样本契约与计划校验](../services/processing/capabilities/plan-validation.md) | 数据加工 | 内部协作 | [W06](README.md#W06) | [W11](README.md#W11) | M1，P0 | 内部协作。由各变换工具在执行前驱动 |
| [PROCESSING-02 单表转换与去重](../services/processing/capabilities/transform.md) | 数据加工 | 公开工具主模块 | [W06](README.md#W06) | — | M1，P0 | `processing.transform` 的主模块 |
| [PROCESSING-03 关系匹配](../services/processing/capabilities/join.md) | 数据加工 | 公开工具主模块 | [W11](README.md#W11) | — | M2，P1 | `processing.join` 的主模块 |
| [PROCESSING-04 聚合与透视](../services/processing/capabilities/aggregate.md) | 数据加工 | 公开工具主模块 | [W06](README.md#W06) | [W11](README.md#W11) | M1，P0 | W11 增加透视 |
| [PROCESSING-05 控制量、提交与保存](../services/processing/capabilities/result-registration.md) | 数据加工 | 公开工具主模块 | [W06](README.md#W06) | [W11](README.md#W11) | M1，P0 | W06 做控制量与提交，版本交 DATA-05 登记。W11 增加 `processing.create_dataset`，候选 |
| [PROCESSING-06 受控代码转换](../services/processing/capabilities/sandbox.md) | 数据加工 | 公开工具主模块 | [W15](README.md#W15) | — | M3，P2 | `processing.run_python` 的主模块，候选 |
| [ANA-01 方法目录](../services/analytics/capabilities/method-registry.md) | 分析 | 内部协作 | [W07](README.md#W07) | [W12](README.md#W12)、[W15](README.md#W15) | M0，P0 | 内部协作。统计方法版本的主人，登记内联的研究设计。监控的检测方法也在这里定版 |
| [ANA-02 绑定与检查](../services/analytics/capabilities/sample-binding.md) | 分析 | 内部协作 | [W07](README.md#W07) | [W12](README.md#W12) | M0，P0 | 内部协作。由各分析工具在计算前驱动 |
| [ANA-03 描述与路径计算](../services/analytics/capabilities/descriptive.md) | 分析 | 公开工具主模块 | [W07](README.md#W07) | [W12](README.md#W12) | M0，P0 | W07 交付 `analytics.trend` v1，W12 交付 v2 与归因、漏斗、留存 |
| [ANA-04 估计与推断](../services/analytics/capabilities/inference.md) | 分析 | 公开工具主模块 | [W12](README.md#W12) | [W15](README.md#W15) | M2，P1 | W15 增加因果评估 |
| [ANA-05 模型执行](../services/analytics/capabilities/model-execution.md) | 分析 | 公开工具主模块 | [W15](README.md#W15) | — | M3，P2 | 预测、分群和文本主题 |
| [ANA-06 结果与证据](../services/analytics/capabilities/evidence.md) | 分析 | 内部协作 | [W07](README.md#W07) | [W12](README.md#W12)、[W15](README.md#W15) | M0，P0 | 内部协作。登记 `analysis_ref` 与证据，由各分析工具驱动 |
| [VIS-01 模板目录](../services/visualization/capabilities/template-registry.md) | 展示 | 内部协作 | [W08](README.md#W08) | — | M0，P0 | 内部协作。未指定模板时按产物类型选默认模板。M0 只解析静态清单中的指定或默认模板。M1 补版本回退 |
| [VIS-02 内容绑定](../services/visualization/capabilities/evidence-binding.md) | 展示 | 内部协作 | [W08](README.md#W08) | — | M0，P0 | 内部协作。由渲染工具驱动。M0 草稿子集即需要 |
| [VIS-03 图表与表格](../services/visualization/capabilities/components.md) | 展示 | 公开工具主模块 | [W08](README.md#W08) | — | M0，P0 | 表格在 M0 草稿子集，图表在 M1 |
| [VIS-04 内容组合](../services/visualization/capabilities/composition.md) | 展示 | 公开工具主模块 | [W08](README.md#W08) | [W14](README.md#W14) | M0，P0 | 登记内联的论断集。内部草稿在 M0 草稿子集，看板在 W14 |
| [VIS-05 文件适配与检查](../services/visualization/capabilities/export.md) | 展示 | 公开工具主模块 | [W14](README.md#W14) | — | M2，P1 | `visualization.export` 的主模块，候选 |
| [VIS-06 产物与访问](../services/visualization/capabilities/artifact-access.md) | 展示 | 内部协作 | [W08](README.md#W08) | [W14](README.md#W14)、[W02d](README.md#W02d) | M0，P0 | 内部协作。M0 保存隔离稿并控制访问。M2 起订阅撤回事件并回报 |
| [KNOW-01 来源同步](../services/knowledge/capabilities/source-sync.md) | 知识 | 内部协作 | [W13](README.md#W13) | — | M2，P1 | 内部协作。由来源的同步任务驱动 |
| [KNOW-02 内容解析与索引](../services/knowledge/capabilities/indexing.md) | 知识 | 内部协作 | [W13](README.md#W13) | — | M2，P1 | 内部协作。由同步结果驱动 |
| [KNOW-03 可见候选检索](../services/knowledge/capabilities/retrieval.md) | 知识 | 公开工具主模块 | [W13](README.md#W13) | — | M2，P1 | `knowledge.search` 的主模块 |
| [KNOW-04 引用解析](../services/knowledge/capabilities/citations.md) | 知识 | 公开工具主模块 | [W13](README.md#W13) | — | M2，P1 | `knowledge.retrieve_document` 的主模块 |
| [KNOW-05 事实与事件](../services/knowledge/capabilities/timeline.md) | 知识 | 公开工具主模块 | [W13](README.md#W13) | — | M2，P1 | 业务背景与事件历史 |
| [KNOW-06 案例发布与撤回](../services/knowledge/capabilities/publication.md) | 知识 | 公开工具主模块 | [W19](README.md#W19) | — | M3，P2 | 订阅 `memory.case.withdrawn` 并回报 |
| [QUALITY-01 检查集选择](../services/quality/capabilities/requirements.md) | 质量 | 内部协作 | [W05](README.md#W05) | [W07](README.md#W07)、[W08](README.md#W08) | M0，P0 | 内部协作。由各质量工具在检查前驱动 |
| [QUALITY-02 来源就绪](../services/quality/capabilities/readiness.md) | 质量 | 公开工具主模块 | [W05](README.md#W05) | — | M0，P0 | `quality.check_readiness` 的主模块 |
| [QUALITY-03 结构、键和覆盖](../services/quality/capabilities/dataset-validation.md) | 质量 | 公开工具主模块 | [W05](README.md#W05) | — | M0，P0 | `quality.validate_dataset` 的主模块 |
| [QUALITY-04 独立复算与对账](../services/quality/capabilities/reconciliation.md) | 质量 | 公开工具主模块 | [W07](README.md#W07) | [W11](README.md#W11) | M0，P0 | W11 增加跨源对账 |
| [QUALITY-05 成品证据与受众](../services/quality/capabilities/evidence-review.md) | 质量 | 公开工具主模块 | [W08](README.md#W08) | [W14](README.md#W14) | M1，P0 | 独立审稿在 M1 |
| [QUALITY-06 判定、适用性与撤销](../services/quality/capabilities/validity.md) | 质量 | 内部协作 | [W05](README.md#W05) | — | M0，P0 | 内部协作。签发与撤销结论，提供 `GetAttestation` 供 CP02 的 `CheckUse` 读取 |
| [MON-01 定义与窗口](../services/monitoring/capabilities/window.md) | 监控 | 公开工具主模块 | [W10](README.md#W10) | — | M2，P1 | 创建与停用监控为托管模式 |
| [MON-02 观测与完整性](../services/monitoring/capabilities/observation.md) | 监控 | 公开工具主模块 | [W10](README.md#W10) | — | M2，P1 | `monitoring.get_metric_status` 的主模块 |
| [MON-03 检测与分级](../services/monitoring/capabilities/detection.md) | 监控 | 公开工具主模块 | [W10](README.md#W10) | [W15](README.md#W15) | M2，P1 | 只保存方法引用和检测运行记录。变化点在 W15，候选 |
| [MON-04 事故与恢复](../services/monitoring/capabilities/incident.md) | 监控 | 公开工具主模块 | [W10](README.md#W10) | — | M2，P1 | `monitoring.get_alerts` 的主模块 |
| [MON-05 订阅与路由](../services/monitoring/capabilities/subscription.md) | 监控 | 公开工具主模块 | [W10](README.md#W10) | [W14](README.md#W14) | M2，P1 | 订阅为托管模式。外发另验 W14 |
| [MON-06 补数与更正](../services/monitoring/capabilities/corrections.md) | 监控 | 内部协作 | [W10](README.md#W10) | — | M2，P1 | 内部协作。由补数事件和更正流程驱动 |
| [DEC-01 问题登记和绑定](../services/decision/capabilities/problem.md) | 决策 | 内部协作 | [W16](README.md#W16) | — | M3，P2 | 内部协作。登记内联的问题版本并返回 `problem_ref` |
| [DEC-02 约束与判定](../services/decision/capabilities/constraints.md) | 决策 | 内部协作 | [W16](README.md#W16) | [W17](README.md#W17) | M3，P2 | 内部协作。只把规则产出的约束集投影为求解器形式 |
| [DEC-03 情景计算](../services/decision/capabilities/simulation.md) | 决策 | 公开工具主模块 | [W16](README.md#W16) | — | M3，P2 | `decision.simulate` 的主模块 |
| [DEC-04 候选生成与优化](../services/decision/capabilities/optimization.md) | 决策 | 公开工具主模块 | [W16](README.md#W16) | — | M3，P2 | 返回 `search_ref` |
| [DEC-05 财务、风险与比较](../services/decision/capabilities/assessment.md) | 决策 | 公开工具主模块 | [W16](README.md#W16) | — | M3，P2 | 返回建议 `decision_ref` |
| [DEC-06 方案登记与复核](../services/decision/capabilities/decision-record.md) | 决策 | 内部协作 | [W16](README.md#W16) | [W17](README.md#W17) | M3，P2 | 内部协作。登记业务选择 `choice_ref`，经人工处置入口驱动 |
| [ACT-01 目标能力目录](../services/action/capabilities/target-registry.md) | 交付与执行 | 内部协作 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | 内部协作。按渠道登记目标能力 |
| [ACT-02 意图与授权核验](../services/action/capabilities/command-validation.md) | 交付与执行 | 内部协作 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | 内部协作。经 `RegisterIntent` 登记并保存 `intent_ref`，由受信步骤驱动 |
| [ACT-03 操作登记与并发](../services/action/capabilities/operation-ledger.md) | 交付与执行 | 内部协作 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | 内部协作。一次性批准的占用入口 |
| [ACT-04 目标提交](../services/action/capabilities/dispatch.md) | 交付与执行 | 公开工具主模块 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | 全部执行工具为托管模式。按已启用渠道逐个交付 |
| [ACT-05 回执与对账](../services/action/capabilities/reconciliation.md) | 交付与执行 | 公开工具主模块 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | `action.get_task_status` 的主模块 |
| [ACT-06 撤权与补救](../services/action/capabilities/remediation.md) | 交付与执行 | 内部协作 | [W14](README.md#W14) | [W17](README.md#W17) | M2，P1 | 内部协作。由撤权事件和更正流程驱动 |
| [MEM-01 留存与复用许可](../services/memory/capabilities/retention.md) | 记忆与反馈 | 内部协作 | [W18](README.md#W18) | — | M3，P2 | 内部协作。自主写入的留存许可由它按策略判定 |
| [MEM-02 摘要与显式偏好](../services/memory/capabilities/context.md) | 记忆与反馈 | 公开工具主模块 | [W18](README.md#W18) | — | M3，P2 | 候选 |
| [MEM-03 召回与历史索引](../services/memory/capabilities/recall.md) | 记忆与反馈 | 公开工具主模块 | [W18](README.md#W18) | — | M3，P2 | 候选 |
| [MEM-04 反馈与处置](../services/memory/capabilities/feedback.md) | 记忆与反馈 | 公开工具主模块 | [W18](README.md#W18) | — | M3，P2 | 候选 |
| [MEM-05 措施复盘](../services/memory/capabilities/outcome.md) | 记忆与反馈 | 公开工具主模块 | [W19](README.md#W19) | — | M3，P2 | `memory.track_outcome` 的主模块 |
| [MEM-06 候选与撤回](../services/memory/capabilities/case-governance.md) | 记忆与反馈 | 公开工具主模块 | [W19](README.md#W19) | [W02d](README.md#W02d) | M3，P2 | 发布 `memory.case.withdrawn`。登记共享案例候选为托管模式 |
| [CP01 能力目录与发布](../platform/capabilities/registry.md) | 平台 | 平台模块 | [W02](README.md#W02) | [W02b](README.md#W02b)、[W02c](README.md#W02c)、[W22](README.md#W22) | M0，P0 | M0 为静态清单与 `platform.list_refs`。M1 增加发布与回滚。拥有定义的生效状态。W22 增加包级校验、预演与发布的管理接口 |
| [CP02 身份与授权](../platform/capabilities/authorization.md) | 平台 | 平台模块 | [W02](README.md#W02) | [W02c](README.md#W02c)、[W24](README.md#W24) | M0，P0 | M0 为入口流水线、`Authorize` 与 `CheckUse`。M2 增加审批占用账。接入层属于本模块。W24 增加 FDE 身份在受限管理接口上的权限边界 |
| [CP03 任务编排](../platform/capabilities/orchestration.md) | 平台 | 平台模块 | [W02b](README.md#W02b) | [W02c](README.md#W02c)、[W20](README.md#W20) | M1，P0 | M0 不引入。M1 为单个操作的任务记录与 `platform.get_task`、`platform.cancel_task`。M2 增加多步流程与 `platform.submit_task`、`platform.resolve_task` |
| [CP04 调度与事件](../platform/capabilities/events.md) | 平台 | 平台模块 | [W10](README.md#W10) | [W02d](README.md#W02d) | M2，P1 | M2 随监控引入。拥有投递协议与收件去重，各域持有本域 Outbox |
| [CP05 计算与资源](../platform/capabilities/resources.md) | 平台 | 平台模块 | [W02](README.md#W02) | [W02b](README.md#W02b)、[W20](README.md#W20) | M0，P0 | M0 为静态限额。M1 增加预留与结算 |
| [CP06 对象与血缘](../platform/capabilities/lineage.md) | 平台 | 平台模块 | [W02b](README.md#W02b) | [W02c](README.md#W02c)、[W02d](README.md#W02d) | M1，P0 | M0 不引入。M1 随首个派生数据集引入。唯一的跨域血缘索引 |
| [CP07 审计与运行观测](../platform/capabilities/audit.md) | 平台 | 平台模块 | [W02](README.md#W02) | [W02b](README.md#W02b)、[W02c](README.md#W02c)、[W24](README.md#W24) | M0，P0 | M0 为调用记录与 `call_id`。M2 增加组合披露台账。W24 增加面向 FDE 的诊断视图 |
| [CP08 评测与变更](../platform/capabilities/evaluation.md) | 平台 | 平台模块 | [W02b](README.md#W02b) | [W02c](README.md#W02c)、[W02d](README.md#W02d)、[W22](README.md#W22) | M1，P0 | M0 不引入。M1 为回放评测。M3 拥有评测集及样本处置。W22 的领域包回放复用它的回放入口 |

[W00](README.md#W00)、[W01](README.md#W01) 和 [W20](README.md#W20) 分别负责产品需求校准、基准样本和综合验收，不首建模块。

<a id="product-surface"></a>

## 面向 FDE 的产品面到模块和验收

[W21 至 W25](README.md#product-surface) 不首建模块，也不新增工具。它们落在已有平台模块、工程工具和文档上，下表给出对应关系。依据是[产品与交付分层 D10](../architecture/revision-v0.4.md#delivery)。

| 工作包 | 主要落在哪里 | 扩展的模块 | 里程碑 | 产品验收 |
| --- | --- | --- | --- | --- |
| [W21](README.md#W21) 示例领域包与行业中立检查 | 产品仓库的示例领域包目录。[契约检查](../engineering/contracts.md#neutrality)的行业词检查 | 不扩展模块。示例内容从产品核心移出 | M0 | [K10](acceptance.md#K10) |
| [W22](README.md#W22) 领域包工具链 | 工程工具 `tooling/packs/`，见[工程目录](../engineering/README.md#layout)。[工具链设计](../delivery/README.md#toolchain) | [CP01](../platform/capabilities/registry.md) 的包级管理接口与兼容范围检查。[CP08](../platform/capabilities/evaluation.md) 的回放入口从 M1 启用，M0 直调并人工对照基准 | M0 校验与回放子集，M1 其余 | [K11](acceptance.md#K11)、[K12](acceptance.md#K12) |
| [W23](README.md#W23) 第二示例领域包 | 产品仓库的示例领域包目录 | 不扩展模块。发现的行业假设回到所属模块修正 | M1 放行前 | [K09](acceptance.md#K09) |
| [W24](README.md#W24) 管理接口、处置台与诊断观测 | `hi-api` 的受限管理接口和处置台，见[人工处置入口](../platform/README.md#manual) | [CP02](../platform/capabilities/authorization.md) 的 FDE 权限边界。[CP07](../platform/capabilities/audit.md) 的诊断视图。[CP03](../platform/capabilities/orchestration.md) 的等待与接管入口 | M1 诊断子集，M2 处置台 | [K11](acceptance.md#K11)、[K08](acceptance.md#K08) |
| [W25](README.md#W25) 交付文档与需求回流 | [交付与领域包](../delivery/README.md)及其后续指南。[候选清单](#candidates)接收回流结论 | 不扩展模块 | M1 起，每个里程碑更新 | 产品指标中的工具链可用性与分诊时效，见[成功指标](README.md#targets) |
