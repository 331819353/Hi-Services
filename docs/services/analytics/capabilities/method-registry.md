# ANA-01　方法目录

[文档首页](../../../README.md) / [全部服务](../../README.md) / [分析服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/analytics.yaml)

## 同名工具如何选择不同统计方法？

先根据工具主版本筛选方法，再以任务、度量类别、业务日历和批准用途约束候选。把分母定义、缺失策略和输出单位作为兼容条件，保留选版依据。

同一请求有多个有效方法且差异影响解释时，先明确比较目标。升级方法必须重新登记适配和基准，历史记录保留原方法。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方和内部接口 | 评审发布流程登记方法，工具入口调用 `resolveMethod`。三个推断工具的内联 `study` 由 `registerStudy` 校验并登记 |
| 输入 → 产出 | 工具与契约版本、问题类型、指标类型、批准用途 → `MethodSpec` |
| 边界 | 解析唯一有效版本。禁止模型临时提供公式、代码或训练环境 |
| 核对记录 | [`analysis_method`](../data-model.md#table-analysis-method) · [`analysis_model_release`](../data-model.md#table-analysis-model-release) · [`analysis_study`](../data-model.md#table-analysis-study) · [`analysis_definition`](../data-model.md#table-analysis-definition) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [ANA-02 绑定与检查](sample-binding.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 分析方法的发布单元

方法注册表用于选择和回放经评审的计算。每条记录至少包含以下字段。

| 记录 | 必需内容 | 发布前核对 |
| --- | --- | --- |
| 方法身份 | 方法 ID、版本、适用问题、维护人、允许的指标和数据级别 | 可追溯到分析负责人，旧版能够回放或声明限制 |
| 输入约定 | 统计单位、分组、去重键、时间、缺失和删失处理、样本构造要求 | 变换后行数、单位和筛选与研究对象一致 |
| 估计与假设 | 计算公式、估计目标、假设、诊断项、失效处置、允许的结论 | 在已知答案和反例上同时验证，不能只检验程序能否出数 |
| 运行可复现性 | 依赖环境、参数、随机种子、模型及特征版本、运行预算 | 对确定性结果指定精度，对随机结果指定重现和稳定性标准 |
| 输出与治理 | 单位、区间、限制、可见范围、有效期、业务复核要求 | 过期或撤回的方法禁止新任务选用，历史结果保留版本 |

方法版本和指标版本分开。将渠道贡献从份额差切换为结构分解需要新方法记录。把按支付人数统计改为按订单数统计则需要新的语义定义。相同数据集可以回答多个问题，每次分析保留自己的基准和结论。

**受控模板也可登记描述性记录。** [8 月获客复盘](../../decision/architecture.md#review)只有一个业务期。预先评审的模板绑定实际生效额度、已结算流水和归属人数，服务端按批准公式核算 `78,000 / 80,000 = 97.5%` 的额度使用率。分析服务登记 `an_budget_aug_observed@1`，通过计算复核后方可使用。公开入口是 [`analytics.trend` v2 的单期汇总](../contracts/README.md#trend-single)，`method_ref` 指这份模板登记的方法版本。[`outcome-review`](../../../skills/README.md#S23) 只引用这份证据，不需要虚构另一个月份来凑两期比较。模板的输入、公式、诊断、权限与版本一并受控，Agent 无权自填 `analysis_ref` 或调用任意表达式。

<a id="detection"></a>

### 检测方法也登记在这里

统计方法版本只有一个目录。监控服务使用的稳健偏离 `median_mad@1` 和单变化点 `single_break_sse@1` 同样是本目录的方法记录，`contracts` 列出 `monitoring.detect_anomaly@1` 或 `monitoring.detect_change_point@1`，并固定损失量纲、尺度系数和并列规则。监控服务只保存对 `method_ref` 的引用、本域的检测参数绑定和检测运行记录，不另建方法表。依据见[对象主责 O14](../../../architecture/revision-v0.4.md#owners)。

<a id="study"></a>

### 研究设计的内联登记

`analytics.regression`、`analytics.hypothesis_test` 和 `analytics.causal_inference` 接受 `study_ref` 或内联 `study`，两者互斥。`registerStudy` 核对估计对象、分配与分析单位、设计类别与所选方法相容，规范化后按摘要登记到 `analysis_study`，输出返回 `study_ref`。相同内容再次提交返回原引用。请求参数与已登记设计不一致时返回 `DESIGN_MISMATCH`，不按请求改写设计。

### 发现与变更通知

方法、模型和分析定义都是 `definition` 类引用，调用方用 `platform.list_refs` 按类别发现获准版本。版本生效、停用或撤销后发布 `analytics.method.changed`，监控与决策据此重验绑定。

## 方法配置样例

下例把日比率比较拆成可复用方法和单次数据绑定。字段名仅示意，物理列由已授权结果结构解析。原始整数计数可相加的前提，是同一日内各组互斥且完整。

```yaml
method:
  method_ref: rate_difference@1
  contracts: [analytics.trend@1, analytics.trend@2]
  measure_kind: rate
  accepted_periods: [calendar_day]
  statistical_scope: distinct_within_window
  roles:
    window: local_date
    group: category
    numerator: nonnegative_integer
    denominator: nonnegative_integer
  constraints:
    subset_numerator: true
    rollup: sum_disjoint_counts_then_divide
    require_partition_proof: true
    zero_denominator: null_with_reason
    zero_baseline: null_relative_with_reason
  output:
    delta_pp: pp
    relative_change: ratio
binding:
  metric_ref: paid_conversion@3
  dataset_ref: ds_paid_by_channel_42
  statistical_unit: visitor_day
  columns:
    window: business_date
    group: first_visit_channel
    numerator: paying_visitors
    denominator: valid_visitors
  unique_key: [business_date, first_visit_channel]
  time_zone: Asia/Shanghai
  source_quality_ref: qr_paid_source_42
  dataset_quality_ref: qr_paid_keys_42
```

这段配置由服务端解析，不能作为 `analytics.trend@1` 的扩展参数提交。只有目标粒度的整体结果时，使用获准的直接读取绑定，不再叠加渠道合计。若整体与分组同时输入，分别作为核对量和计算明细，禁止一起汇总。

<a id="boundary"></a>

### 工具支持自然月，日方法能否跟着扩展

`resolveMethod` 对工具、方法和绑定分别检查粒度。上例 `contracts` 表示允许接入的报文版本，`accepted_periods` 只含自然日。v2 的月比率请求须选择已批准的月方法，由绑定证明使用月内去重集合。不能把 `visitor_day` 当成月内唯一访客。没有相容方法就返回 `WINDOW_MISMATCH`，不按字段齐全程度选取日方法。

例如另一个指标要求当月有效访客中当月支付的人数占比。某月只有两个有效访问日，甲两日均访问，乙仅第二日访问，甲第一日支付一次。按月去重转化率为 1/2，累加日访客算出 1/3。只给两行日计数时须拒绝月去重请求。若具备月度去重结果、批准方法和覆盖证明，复核值应为 50%。以访客日为分母的另一项指标需要单独定义。

## 验收方法

将月度金额 400 元与 330 元提交给日比率版时拒绝。选择支持金额的版本后应交付 `delta_minor = −7000`、`currency = CNY`，即 −70 元，不能显示为百分点。

**关联检查**　[ANA-T01](../acceptance.md#check-ana-t01) · [ANA-T02](../acceptance.md#check-ana-t02)
