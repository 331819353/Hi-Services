# 工具版本、模块、工作包和验收追踪

[文档首页](../README.md)　　[工作包](README.md) · [业务验收](acceptance.md) · [设计核验](verification.md) · [服务目录](../services/README.md) · [契约移交](../engineering/contracts.md#layout) · [方法包依赖](../engineering/skills.md#catalog)

> **工程规格 v0.1**　场景团队可从一个工具找到对应的领域模块、建设工作与验收入口。共 76 个逻辑名称、77 组契约，覆盖原 24 个 Skill 和 45 个业务用例。下表是追踪关系，结果仍待真实系统验收。

[服务目录](../services/README.md) · [工作包 W01–W20](README.md#packages) · [Skill 编号](../skills/README.md#skills) · [业务验收编号](acceptance.md) · [三条联调样例](../scenarios/README.md)

**读法**　每行仅标首建工作包。W01、W02 和 W20 负责基准、平台和综合验收，不单独占用工具。任务列中的 S 编号按[Skill 业务契约](../skills/README.md#skills)直接列出的工具分支标注，另有受控的直接调用、宿主检查和正式流程。单独授权的目录探查可以辅助取数或加工，不会因此成为该 Skill 的默认工具。关联业务用例可验证正常行为或应拒绝的边界，不能据此提前开放后续阶段的能力。例如 R06 用来验证只读任务不能发送。C06 对 v1 验证拒绝月度金额，对 v2 追加相容报文。S23 是 P2 的可选使用方，只有跨期且可比才按指标类型选对应版本。同窗预算与实投不用趋势工具。S13 可消费授权文件解析的结果，文件读取本身在流程中单独授权。

**编号范围**　业务验收 Q、C、R、B、D 来自原验收计划。末列以场景名区分样例步骤，编号只在各自文件内有效。“单项”表示借助对应 YAML 的 `example` 联调，可加领域反例，不要求把全部方法塞入三条场景。工具名后 @1、@2 为平台版本标注，实际调用使用原名。

[数据](#data) · [语义](#semantic) · [规则](#rule) · [数据加工](#processing) · [分析](#analytics) · [展示](#visualization) · [知识](#knowledge) · [质量](#quality) · [监控](#monitoring) · [决策](#decision) · [交付与执行](#action) · [记忆与反馈](#memory)

<a id="data"></a>

## 数据

[工程模块](../services/data/README.md#modules) · [逐项契约](../services/data/contracts/data.yaml) · [领域反例](../services/data/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="data.list_sources-v1"></a>[`data.list_sources@1`](../services/data/contracts/README.md#list_sources) | P0 读 | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.search_tables-v1"></a>[`data.search_tables@1`](../services/data/contracts/README.md#search_tables) | P0 读 | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.get_schema-v1"></a>[`data.get_schema@1`](../services/data/contracts/README.md#get_schema) | P0 读 | [DATA-01](../services/data/capabilities/catalog.md) | [W03](README.md#W03) | 直接 | [Q01](acceptance.md#Q01) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.query-v1"></a>[`data.query@1`](../services/data/contracts/README.md#query) | P0 算 | [DATA-03](../services/data/capabilities/query-executor.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01) | [Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07)、[Q08](acceptance.md#Q08) | [库存 S07](../scenarios/stockout.yaml)、[支付 P08](../scenarios/payment.yaml) |
| <a id="data.get_dataset-v1"></a>[`data.get_dataset@1`](../services/data/contracts/README.md#get_dataset) | P0 读 | [DATA-05](../services/data/capabilities/dataset.md) | [W05](README.md#W05) | [S01](../skills/README.md#S01) | [Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07)、[Q08](acceptance.md#Q08) | [库存 S10](../scenarios/stockout.yaml) |
| <a id="data.get_lineage-v1"></a>[`data.get_lineage@1`](../services/data/contracts/README.md#get_lineage) | P1 读 | [DATA-06](../services/data/capabilities/lineage.md) | [W11](README.md#W11) | [S13](../skills/README.md#S13)／直接 | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/data/contracts/data.yaml) |
| <a id="data.read_file-v1"></a>[`data.read_file@1`](../services/data/contracts/README.md#read_file) | P1 算 | [DATA-04](../services/data/capabilities/file-reader.md) | [W11](README.md#W11) | 直接 | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/data/contracts/data.yaml) |

<a id="semantic"></a>

## 语义

[工程模块](../services/semantic/README.md#modules) · [逐项契约](../services/semantic/contracts/semantic.yaml) · [领域反例](../services/semantic/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="semantic.search_metrics-v1"></a>[`semantic.search_metrics@1`](../services/semantic/contracts/README.md#search_metrics) | P0 读 | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S04](../scenarios/stockout.yaml) |
| <a id="semantic.get_metric_definition-v1"></a>[`semantic.get_metric_definition@1`](../services/semantic/contracts/README.md#get_metric_definition) | P0 读 | [SEMANTIC-01](../services/semantic/capabilities/definition-registry.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S05](../scenarios/stockout.yaml) |
| <a id="semantic.resolve_dimension-v1"></a>[`semantic.resolve_dimension@1`](../services/semantic/contracts/README.md#resolve_dimension) | P0 算 | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [单项](../services/semantic/contracts/semantic.yaml) |
| <a id="semantic.generate_query-v1"></a>[`semantic.generate_query@1`](../services/semantic/contracts/README.md#generate_query) | P0 算 | [SEMANTIC-06](../services/semantic/capabilities/logical-plan.md) | [W04](README.md#W04) | [S01](../skills/README.md#S01) | [Q02](acceptance.md#Q02)、[Q03](acceptance.md#Q03)、[Q07](acceptance.md#Q07) | [库存 S06](../scenarios/stockout.yaml)、[支付 P07](../scenarios/payment.yaml) |
| <a id="semantic.resolve_entity-v1"></a>[`semantic.resolve_entity@1`](../services/semantic/contracts/README.md#resolve_entity) | P1 读 | [SEMANTIC-02](../services/semantic/capabilities/term-resolution.md) | [W12](README.md#W12) | 直接 | [B13](acceptance.md#B13)、[B14](acceptance.md#B14) | [单项](../services/semantic/contracts/semantic.yaml) |
| <a id="semantic.get_metric_relationship-v1"></a>[`semantic.get_metric_relationship@1`](../services/semantic/contracts/README.md#get_metric_relationship) | P1 读 | [SEMANTIC-04](../services/semantic/capabilities/measure-planning.md) | [W12](README.md#W12) | [S07](../skills/README.md#S07) | [B02](acceptance.md#B02) | [单项](../services/semantic/contracts/semantic.yaml) |

<a id="rule"></a>

## 规则

[工程模块](../services/rule/README.md#modules) · [逐项契约](../services/rule/contracts/rule.yaml) · [领域反例](../services/rule/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="rule.get-v1"></a>[`rule.get@1`](../services/rule/contracts/README.md#get) | P1 读 | [RUL-02](../services/rule/capabilities/version-selection.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [库存 S14](../scenarios/stockout.yaml) |
| <a id="rule.validate-v1"></a>[`rule.validate@1`](../services/rule/contracts/README.md#validate) | P1 算 | [RUL-06](../services/rule/capabilities/replay.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [单项](../services/rule/contracts/rule.yaml) |
| <a id="rule.match-v1"></a>[`rule.match@1`](../services/rule/contracts/README.md#match) | P1 算 | [RUL-04](../services/rule/capabilities/evaluation.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) | [B01](acceptance.md#B01) | [单项](../services/rule/contracts/rule.yaml) |
| <a id="rule.evaluate-v1"></a>[`rule.evaluate@1`](../services/rule/contracts/README.md#evaluate) | P1 算 | [RUL-04](../services/rule/capabilities/evaluation.md) | [W09](README.md#W09) | [S06](../skills/README.md#S06) [S22](../skills/README.md#S22) | [B01](acceptance.md#B01)、[B10](acceptance.md#B10)、[D06](acceptance.md#D06)、[D11](acceptance.md#D11) | [库存 S16](../scenarios/stockout.yaml)、[支付 P15](../scenarios/payment.yaml)、[投放 C06](../scenarios/campaign.yaml)、[投放 C14](../scenarios/campaign.yaml) |
| <a id="rule.calculate_score-v1"></a>[`rule.calculate_score@1`](../services/rule/contracts/README.md#calculate_score) | P2 算 | [RUL-05](../services/rule/capabilities/scoring.md) | [W15](README.md#W15) | 直接 | [D09](acceptance.md#D09) | [单项](../services/rule/contracts/rule.yaml) |

<a id="processing"></a>

## 数据加工

[工程模块](../services/processing/README.md#modules) · [逐项契约](../services/processing/contracts/processing.yaml) · [领域反例](../services/processing/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="processing.transform-v1"></a>[`processing.transform@1`](../services/processing/contracts/README.md#transform) | P0 算 | [PROCESSING-02](../services/processing/capabilities/transform.md) | [W06](README.md#W06) | [S02](../skills/README.md#S02) | [Q04](acceptance.md#Q04)、[Q06](acceptance.md#Q06) | [库存 S28](../scenarios/stockout.yaml) |
| <a id="processing.aggregate-v1"></a>[`processing.aggregate@1`](../services/processing/contracts/README.md#aggregate) | P0 算 | [PROCESSING-04](../services/processing/capabilities/aggregate.md) | [W06](README.md#W06) | [S02](../skills/README.md#S02) | [Q04](acceptance.md#Q04)、[Q06](acceptance.md#Q06) | [库存 S30](../scenarios/stockout.yaml) |
| <a id="processing.join-v1"></a>[`processing.join@1`](../services/processing/contracts/README.md#join) | P1 算 | [PROCESSING-03](../services/processing/capabilities/join.md) | [W11](README.md#W11) | [S02](../skills/README.md#S02) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [库存 S26](../scenarios/stockout.yaml) |
| <a id="processing.pivot-v1"></a>[`processing.pivot@1`](../services/processing/contracts/README.md#pivot) | P1 算 | [PROCESSING-04](../services/processing/capabilities/aggregate.md) | [W11](README.md#W11) | [S02](../skills/README.md#S02) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [单项](../services/processing/contracts/processing.yaml) |
| <a id="processing.create_dataset-v1"></a>[`processing.create_dataset@1`](../services/processing/contracts/README.md#create_dataset) | P1 写 | [PROCESSING-05](../services/processing/capabilities/result-registration.md) | [W11](README.md#W11) | 直接 | [B08](acceptance.md#B08) | [单项](../services/processing/contracts/processing.yaml) |
| <a id="processing.run_python-v1"></a>[`processing.run_python@1`](../services/processing/contracts/README.md#run_python) | P2 算 | [PROCESSING-06](../services/processing/capabilities/sandbox.md) | [W15](README.md#W15) | 受控流程 | [D09](acceptance.md#D09) | [单项](../services/processing/contracts/processing.yaml) |

<a id="analytics"></a>

## 分析

[工程模块](../services/analytics/README.md#modules) · [逐项契约](../services/analytics/contracts/analytics.yaml) · [领域反例](../services/analytics/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="analytics.trend-v1"></a>[`analytics.trend@1`](../services/analytics/contracts/README.md#trend) | P0 算 | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W07](README.md#W07) | [S03](../skills/README.md#S03) [S23](../skills/README.md#S23) | [C01](acceptance.md#C01)、[C02](acceptance.md#C02)、[C03](acceptance.md#C03)、[C04](acceptance.md#C04)、[C05](acceptance.md#C05)、[C06](acceptance.md#C06)、[D07](acceptance.md#D07) | [库存 S11](../scenarios/stockout.yaml)、[支付 P12](../scenarios/payment.yaml) |
| <a id="analytics.trend-v2"></a>[`analytics.trend@2`](../services/analytics/contracts/README.md#trend) | P1 算 | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S03](../skills/README.md#S03) [S23](../skills/README.md#S23) | [C06](acceptance.md#C06)、[B14](acceptance.md#B14)、[D07](acceptance.md#D07) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.attribution-v1"></a>[`analytics.attribution@1`](../services/analytics/contracts/README.md#attribution) | P1 算 | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S07](../skills/README.md#S07) | [B02](acceptance.md#B02) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.funnel-v1"></a>[`analytics.funnel@1`](../services/analytics/contracts/README.md#funnel) | P1 算 | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S08](../skills/README.md#S08) | [B03](acceptance.md#B03) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.retention-v1"></a>[`analytics.retention@1`](../services/analytics/contracts/README.md#retention) | P1 算 | [ANA-03](../services/analytics/capabilities/descriptive.md) | [W12](README.md#W12) | [S09](../skills/README.md#S09) | [B04](acceptance.md#B04) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.correlation-v1"></a>[`analytics.correlation@1`](../services/analytics/contracts/README.md#correlation) | P1 算 | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S10](../skills/README.md#S10) | [B05](acceptance.md#B05) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.regression-v1"></a>[`analytics.regression@1`](../services/analytics/contracts/README.md#regression) | P1 算 | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S10](../skills/README.md#S10) | [B05](acceptance.md#B05) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.hypothesis_test-v1"></a>[`analytics.hypothesis_test@1`](../services/analytics/contracts/README.md#hypothesis_test) | P1 算 | [ANA-04](../services/analytics/capabilities/inference.md) | [W12](README.md#W12) | [S11](../skills/README.md#S11) | [B06](acceptance.md#B06) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.causal_inference-v1"></a>[`analytics.causal_inference@1`](../services/analytics/contracts/README.md#causal_inference) | P2 算 | [ANA-04](../services/analytics/capabilities/inference.md) | [W15](README.md#W15) | [S17](../skills/README.md#S17) | [D01](acceptance.md#D01) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.forecast-v1"></a>[`analytics.forecast@1`](../services/analytics/contracts/README.md#forecast) | P2 算 | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S18](../skills/README.md#S18) | [D02](acceptance.md#D02) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.segment-v1"></a>[`analytics.segment@1`](../services/analytics/contracts/README.md#segment) | P2 算 | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S19](../skills/README.md#S19) | [D03](acceptance.md#D03) | [单项](../services/analytics/contracts/analytics.yaml) |
| <a id="analytics.text_topics-v1"></a>[`analytics.text_topics@1`](../services/analytics/contracts/README.md#text_topics) | P2 算 | [ANA-05](../services/analytics/capabilities/model-execution.md) | [W15](README.md#W15) | [S20](../skills/README.md#S20) | [D04](acceptance.md#D04) | [单项](../services/analytics/contracts/analytics.yaml) |

<a id="visualization"></a>

## 展示

[工程模块](../services/visualization/README.md#modules) · [逐项契约](../services/visualization/contracts/visualization.yaml) · [领域反例](../services/visualization/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="visualization.create_chart-v1"></a>[`visualization.create_chart@1`](../services/visualization/contracts/README.md#create_chart) | P0 算 | [VIS-03](../services/visualization/capabilities/components.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [单项](../services/visualization/contracts/visualization.yaml) |
| <a id="visualization.create_table-v1"></a>[`visualization.create_table@1`](../services/visualization/contracts/README.md#create_table) | P0 算 | [VIS-03](../services/visualization/capabilities/components.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [支付 P17](../scenarios/payment.yaml) |
| <a id="visualization.render_report-v1"></a>[`visualization.render_report@1`](../services/visualization/contracts/README.md#render_report) | P0 算 | [VIS-04](../services/visualization/capabilities/composition.md) | [W08](README.md#W08) | [S04](../skills/README.md#S04) | [R01](acceptance.md#R01)、[R02](acceptance.md#R02)、[R04](acceptance.md#R04) | [支付 P18](../scenarios/payment.yaml) |
| <a id="visualization.create_dashboard-v1"></a>[`visualization.create_dashboard@1`](../services/visualization/contracts/README.md#create_dashboard) | P1 算 | [VIS-04](../services/visualization/capabilities/composition.md) | [W14](README.md#W14) | [S04](../skills/README.md#S04) | [B12](acceptance.md#B12) | [单项](../services/visualization/contracts/visualization.yaml) |
| <a id="visualization.export-v1"></a>[`visualization.export@1`](../services/visualization/contracts/README.md#export) | P1 算 | [VIS-05](../services/visualization/capabilities/export.md) | [W14](README.md#W14) | 直接 | [B11](acceptance.md#B11)、[B12](acceptance.md#B12) | [单项](../services/visualization/contracts/visualization.yaml) |

<a id="knowledge"></a>

## 知识

[工程模块](../services/knowledge/README.md#modules) · [逐项契约](../services/knowledge/contracts/knowledge.yaml) · [领域反例](../services/knowledge/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="knowledge.search-v1"></a>[`knowledge.search@1`](../services/knowledge/contracts/README.md#search) | P1 读 | [KNOW-03](../services/knowledge/capabilities/retrieval.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [单项](../services/knowledge/contracts/knowledge.yaml) |
| <a id="knowledge.retrieve_document-v1"></a>[`knowledge.retrieve_document@1`](../services/knowledge/contracts/README.md#retrieve_document) | P1 读 | [KNOW-04](../services/knowledge/capabilities/citations.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [支付 P27](../scenarios/payment.yaml) |
| <a id="knowledge.get_business_context-v1"></a>[`knowledge.get_business_context@1`](../services/knowledge/contracts/README.md#get_business_context) | P1 读 | [KNOW-05](../services/knowledge/capabilities/timeline.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [单项](../services/knowledge/contracts/knowledge.yaml) |
| <a id="knowledge.get_event_history-v1"></a>[`knowledge.get_event_history@1`](../services/knowledge/contracts/README.md#get_event_history) | P1 读 | [KNOW-05](../services/knowledge/capabilities/timeline.md) | [W13](README.md#W13) | [S12](../skills/README.md#S12) | [B07](acceptance.md#B07)、[B13](acceptance.md#B13) | [支付 P26](../scenarios/payment.yaml) |
| <a id="knowledge.publish_case-v1"></a>[`knowledge.publish_case@1`](../services/knowledge/contracts/README.md#publish_case) | P2 写 | [KNOW-06](../services/knowledge/capabilities/publication.md) | [W19](README.md#W19) | [S24](../skills/README.md#S24)／受控流程 | [D08](acceptance.md#D08) | [投放 C23](../scenarios/campaign.yaml) |

<a id="quality"></a>

## 质量

[工程模块](../services/quality/README.md#modules) · [逐项契约](../services/quality/contracts/quality.yaml) · [领域反例](../services/quality/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="quality.check_readiness-v1"></a>[`quality.check_readiness@1`](../services/quality/contracts/README.md#check_readiness) | P0 算 | [QUALITY-02](../services/quality/capabilities/readiness.md) | [W05](README.md#W05) | 宿主检查 | [Q03](acceptance.md#Q03)、[Q05](acceptance.md#Q05)、[Q06](acceptance.md#Q06)、[Q08](acceptance.md#Q08) | [库存 S08](../scenarios/stockout.yaml)、[支付 P02](../scenarios/payment.yaml)、[支付 P09](../scenarios/payment.yaml) |
| <a id="quality.validate_dataset-v1"></a>[`quality.validate_dataset@1`](../services/quality/contracts/README.md#validate_dataset) | P0 算 | [QUALITY-03](../services/quality/capabilities/dataset-validation.md) | [W05](README.md#W05) | 宿主检查 | [Q03](acceptance.md#Q03)、[Q05](acceptance.md#Q05)、[Q06](acceptance.md#Q06)、[Q08](acceptance.md#Q08) | [库存 S09](../scenarios/stockout.yaml)、[库存 S27](../scenarios/stockout.yaml)、[库存 S29](../scenarios/stockout.yaml)、[库存 S31](../scenarios/stockout.yaml)、[支付 P10](../scenarios/payment.yaml)、[投放 C04](../scenarios/campaign.yaml) |
| <a id="quality.validate_calculation-v1"></a>[`quality.validate_calculation@1`](../services/quality/contracts/README.md#validate_calculation) | P0 算 | [QUALITY-04](../services/quality/capabilities/reconciliation.md) | [W07](README.md#W07) | [S03](../skills/README.md#S03) [S05](../skills/README.md#S05) | [C01](acceptance.md#C01)、[C02](acceptance.md#C02)、[C03](acceptance.md#C03)、[C04](acceptance.md#C04)、[C05](acceptance.md#C05)、[D06](acceptance.md#D06) | [库存 S12](../scenarios/stockout.yaml)、[支付 P13](../scenarios/payment.yaml)、[投放 C05](../scenarios/campaign.yaml)、[投放 C18](../scenarios/campaign.yaml) |
| <a id="quality.verify_evidence-v1"></a>[`quality.verify_evidence@1`](../services/quality/contracts/README.md#verify_evidence) | P0 算 | [QUALITY-05](../services/quality/capabilities/evidence-review.md) | [W08](README.md#W08) | [S05](../skills/README.md#S05)／宿主检查 | [R01](acceptance.md#R01)、[R03](acceptance.md#R03)、[R05](acceptance.md#R05)、[R06](acceptance.md#R06)、[B11](acceptance.md#B11) | [库存 S20](../scenarios/stockout.yaml)、[支付 P19](../scenarios/payment.yaml)、[支付 P21](../scenarios/payment.yaml) |
| <a id="quality.reconcile_metrics-v1"></a>[`quality.reconcile_metrics@1`](../services/quality/contracts/README.md#reconcile_metrics) | P1 算 | [QUALITY-04](../services/quality/capabilities/reconciliation.md) | [W11](README.md#W11) | [S13](../skills/README.md#S13) | [B08](acceptance.md#B08)、[B14](acceptance.md#B14) | [库存 S32](../scenarios/stockout.yaml) |

<a id="monitoring"></a>

## 监控

[工程模块](../services/monitoring/README.md#modules) · [逐项契约](../services/monitoring/contracts/monitoring.yaml) · [领域反例](../services/monitoring/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="monitoring.create_monitor-v1"></a>[`monitoring.create_monitor@1`](../services/monitoring/contracts/README.md#create_monitor) | P1 写 | [MON-01](../services/monitoring/capabilities/window.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [库存 S01](../scenarios/stockout.yaml) |
| <a id="monitoring.subscribe_event-v1"></a>[`monitoring.subscribe_event@1`](../services/monitoring/contracts/README.md#subscribe_event) | P1 写 | [MON-05](../services/monitoring/capabilities/subscription.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [库存 S03](../scenarios/stockout.yaml) |
| <a id="monitoring.disable_monitor-v1"></a>[`monitoring.disable_monitor@1`](../services/monitoring/contracts/README.md#disable_monitor) | P1 写 | [MON-01](../services/monitoring/capabilities/window.md) | [W10](README.md#W10) | [S14](../skills/README.md#S14) | [B09](acceptance.md#B09) | [单项](../services/monitoring/contracts/monitoring.yaml) |
| <a id="monitoring.detect_anomaly-v1"></a>[`monitoring.detect_anomaly@1`](../services/monitoring/contracts/README.md#detect_anomaly) | P1 算 | [MON-03](../services/monitoring/capabilities/detection.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [单项](../services/monitoring/contracts/monitoring.yaml) |
| <a id="monitoring.get_alerts-v1"></a>[`monitoring.get_alerts@1`](../services/monitoring/contracts/README.md#get_alerts) | P1 读 | [MON-04](../services/monitoring/capabilities/incident.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [库存 S24](../scenarios/stockout.yaml) |
| <a id="monitoring.get_metric_status-v1"></a>[`monitoring.get_metric_status@1`](../services/monitoring/contracts/README.md#get_metric_status) | P1 读 | [MON-02](../services/monitoring/capabilities/observation.md) | [W10](README.md#W10) | [S15](../skills/README.md#S15) | [B10](acceptance.md#B10) | [支付 P04](../scenarios/payment.yaml) |
| <a id="monitoring.detect_change_point-v1"></a>[`monitoring.detect_change_point@1`](../services/monitoring/contracts/README.md#detect_change_point) | P2 算 | [MON-03](../services/monitoring/capabilities/detection.md) | [W15](README.md#W15) | [S15](../skills/README.md#S15) | [D09](acceptance.md#D09) | [单项](../services/monitoring/contracts/monitoring.yaml) |

<a id="decision"></a>

## 决策

[工程模块](../services/decision/README.md#modules) · [逐项契约](../services/decision/contracts/decision.yaml) · [领域反例](../services/decision/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="decision.simulate-v1"></a>[`decision.simulate@1`](../services/decision/contracts/README.md#simulate) | P2 算 | [DEC-03](../services/decision/capabilities/simulation.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C02](../scenarios/campaign.yaml) |
| <a id="decision.optimize-v1"></a>[`decision.optimize@1`](../services/decision/contracts/README.md#optimize) | P2 算 | [DEC-04](../services/decision/capabilities/optimization.md) | [W16](README.md#W16) | [S22](../skills/README.md#S22) | [D06](acceptance.md#D06)、[D11](acceptance.md#D11) | [投放 C03](../scenarios/campaign.yaml) |
| <a id="decision.evaluate_roi-v1"></a>[`decision.evaluate_roi@1`](../services/decision/contracts/README.md#evaluate_roi) | P2 算 | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C07](../scenarios/campaign.yaml)、[投放 C09](../scenarios/campaign.yaml) |
| <a id="decision.evaluate_risk-v1"></a>[`decision.evaluate_risk@1`](../services/decision/contracts/README.md#evaluate_risk) | P2 算 | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C08](../scenarios/campaign.yaml)、[投放 C10](../scenarios/campaign.yaml) |
| <a id="decision.compare_strategies-v1"></a>[`decision.compare_strategies@1`](../services/decision/contracts/README.md#compare_strategies) | P2 算 | [DEC-05](../services/decision/capabilities/assessment.md) | [W16](README.md#W16) | [S21](../skills/README.md#S21) | [D05](acceptance.md#D05)、[D06](acceptance.md#D06) | [投放 C11](../scenarios/campaign.yaml) |

<a id="action"></a>

## 交付与执行

[工程模块](../services/action/README.md#modules) · [逐项契约](../services/action/contracts/action.yaml) · [领域反例](../services/action/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="action.send_message-v1"></a>[`action.send_message@1`](../services/action/contracts/README.md#send_message) | P1 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) | [B11](acceptance.md#B11)、[R06](acceptance.md#R06) | [支付 P23](../scenarios/payment.yaml) |
| <a id="action.publish_report-v1"></a>[`action.publish_report@1`](../services/action/contracts/README.md#publish_report) | P1 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) | [B11](acceptance.md#B11)、[R06](acceptance.md#R06) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.create_ticket-v1"></a>[`action.create_ticket@1`](../services/action/contracts/README.md#create_ticket) | P1 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 | [B12](acceptance.md#B12) | [库存 S22](../scenarios/stockout.yaml) |
| <a id="action.create_task-v1"></a>[`action.create_task@1`](../services/action/contracts/README.md#create_task) | P1 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 | [B12](acceptance.md#B12) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.update_document-v1"></a>[`action.update_document@1`](../services/action/contracts/README.md#update_document) | P1 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W14](README.md#W14) | 受控流程 | [B12](acceptance.md#B12) | [单项](../services/action/contracts/action.yaml) |
| <a id="action.get_task_status-v1"></a>[`action.get_task_status@1`](../services/action/contracts/README.md#get_task_status) | P1 读 | [ACT-05](../services/action/capabilities/reconciliation.md) | [W14](README.md#W14) | [S16](../skills/README.md#S16) [S23](../skills/README.md#S23) | [B11](acceptance.md#B11)、[B12](acceptance.md#B12)、[D07](acceptance.md#D07)、[D11](acceptance.md#D11) | [库存 S23](../scenarios/stockout.yaml)、[支付 P24](../scenarios/payment.yaml)、[支付 P25](../scenarios/payment.yaml)、[投放 C16](../scenarios/campaign.yaml) |
| <a id="action.trigger_workflow-v1"></a>[`action.trigger_workflow@1`](../services/action/contracts/README.md#trigger_workflow) | P2 执行 | [ACT-04](../services/action/capabilities/dispatch.md) | [W17](README.md#W17) | 受控流程 | [D11](acceptance.md#D11) | [投放 C15](../scenarios/campaign.yaml) |

<a id="memory"></a>

## 记忆与反馈

[工程模块](../services/memory/README.md#modules) · [逐项契约](../services/memory/contracts/memory.yaml) · [领域反例](../services/memory/acceptance.md#acceptance)

| 名称与版本 | 首发及操作 | 主模块 | 首建包 | 任务或入口 | 业务验收 | 场景步骤 |
| --- | --- | --- | --- | --- | --- | --- |
| <a id="memory.save_context-v1"></a>[`memory.save_context@1`](../services/memory/contracts/README.md#save_context) | P2 写 | [MEM-02](../services/memory/capabilities/context.md) | [W18](README.md#W18) | 直接 | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.retrieve_context-v1"></a>[`memory.retrieve_context@1`](../services/memory/contracts/README.md#retrieve_context) | P2 读 | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.get_analysis_history-v1"></a>[`memory.get_analysis_history@1`](../services/memory/contracts/README.md#get_analysis_history) | P2 读 | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.get_user_preference-v1"></a>[`memory.get_user_preference@1`](../services/memory/contracts/README.md#get_user_preference) | P2 读 | [MEM-03](../services/memory/capabilities/recall.md) | [W18](README.md#W18) | 直接 | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.record_feedback-v1"></a>[`memory.record_feedback@1`](../services/memory/contracts/README.md#record_feedback) | P2 写 | [MEM-04](../services/memory/capabilities/feedback.md) | [W18](README.md#W18) | 直接 | [D10](acceptance.md#D10) | [单项](../services/memory/contracts/memory.yaml) |
| <a id="memory.track_outcome-v1"></a>[`memory.track_outcome@1`](../services/memory/contracts/README.md#track_outcome) | P2 写 | [MEM-05](../services/memory/capabilities/outcome.md) | [W19](README.md#W19) | [S23](../skills/README.md#S23) | [D07](acceptance.md#D07) | [投放 C19](../scenarios/campaign.yaml) |
| <a id="memory.save_verified_case-v1"></a>[`memory.save_verified_case@1`](../services/memory/contracts/README.md#save_verified_case) | P2 写 | [MEM-06](../services/memory/capabilities/case-governance.md) | [W19](README.md#W19) | [S24](../skills/README.md#S24) | [D08](acceptance.md#D08) | [投放 C21](../scenarios/campaign.yaml) |
