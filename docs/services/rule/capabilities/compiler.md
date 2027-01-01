# RUL-01　政策编译与静态检查

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/rule.yaml)

## 政策什么时候可以送审？

把条件拆为带事实角色和类型的表达式，逐项核对允许的运算符、单位、空值分支和来源。把常量边界、优先级、例外和未命中出口纳入编译产物。

固定编译环境和事实契约版本。若两个同优先级的条款可以同时命中却给出相斥决定，要求编制人明确冲突处理，再重新生成验证样本。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者 | 编制流程、验证任务 |
| 输入 → 输出 | `RuleDraft`、`FactSchema`、`OperatorCatalog` → `CompiledRule` 或逐条诊断 |
| 配置与边界 | 锁定字段类型、运算符版本、行为表、未知和冲突策略。禁止任意脚本、SQL、网络操作和运行时动态取数 |
| 核对记录 | [`rule_version`](../data-model.md#table-rule-version) · [`rule_fact_binding`](../data-model.md#table-rule-fact-binding) |
| 协作模块 | [RUL-02 版本解析](version-selection.md) · [CP01 能力目录与发布](../../../platform/capabilities/registry.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 政策版本示例

以下为可读的政策元数据节选。条款和运算符为受控声明，不能在政策中调用外部系统或执行任意脚本。

```yaml
rule_ref: coupon_repeat@2
owner: 复购运营负责人
scope:
  campaign: repeat_2026
  coupon_group: return_visit
  population: registered_customer
business_time_zone: Asia/Shanghai
effective_from: "2026-07-15T00:00:00+08:00"
effective_to_exclusive: "2026-09-01T00:00:00+08:00"
published_at: "2026-07-14T16:00:00+08:00"
requires:
  segment_ref: high_value@1
  identity_ref: unified_customer@2
  claim_ref: successful_claim@1
  exclusion_ref: repeat_exclusion@1
cooldown:
  unit: elapsed_hour
  minimum: 168
resolution:
  hard_deny: [R10]
  ordered_gates: [R20, R30]
  final_allow: R40
  missing_required: UNKNOWN
  unresolved: CONFLICT
```

`coupon_repeat@1` 的有效期为 6 月 1 日零时至 7 月 15 日零时之前，间隔为 720 小时。新版自 7 月 15 日零时起适用，间隔为 168 小时。上表表示这次发布完成后可见的生效日历。生效日历的变更另行保存修订历史。

冷却期按实际经过的小时计算。若业务改为“第七个自然日零时起可领取”，应重新定义日历和边界测试。两种口径在 U05 这类样本上会产生不同结论。

<a id="config"></a>

## 从业务参数到可以审核的政策

事实类型、适用时点和缺失处理由[RUL-03 事实核验与绑定](fact-binding.md)约束。以下用缺货预警替换领券场景，检查两种政策能否使用同一组编译和发布规则。

## 可替换的缺货率预警配置

下例是登记给编译器的业务定义。登记内容不含租户身份、授权断言或实际事实。数值常量由编译器按声明类型解析，禁止自动跨单位换算。假定该政策已批准自 6 月 1 日起用于试点店群。

```yaml
rule_ref: stockout_high@1
scenario: stockout_warning
owner_ref: inventory_operations
scope_ref: pilot_stores@1
object_kind: store_group_cohort
input_contract_ref: stockout_period_pair@1
metric_ref: stockout_rate@1
operator_catalog_ref: policy_core@1
time_zone: Asia/Shanghai
effective_from: "2026-06-01T00:00:00+08:00"
binding:
  baseline_count: {source: approved_counts.baseline_denominator, type: integer, unit: pair}
  current_count: {source: approved_counts.current_denominator, type: integer, unit: pair}
  current: {source: approved_comparison.current, type: decimal, unit: ratio}
  delta_pp: {source: approved_comparison.delta_pp, type: decimal, unit: pp}
precedence: FIRST_APPLICABLE
unresolved_input: UNKNOWN
clauses:
  - id: Z01
    when:
      any:
        - {field: baseline_count, op: EQ, value: 0}
        - {field: current_count, op: EQ, value: 0}
    status: UNKNOWN
    reason: ZERO_DENOMINATOR
  - id: Z02
    when:
      any:
        - {field: baseline_count, op: LT, value: 100}
        - {field: current_count, op: LT, value: 100}
    outcome: INSUFFICIENT_BASE
  - id: Z03
    when:
      all:
        - {field: current, op: GE, value: 0.08}
        - {field: delta_pp, op: GE, value: 3}
    outcome: WARNING
    reason: HIGH_AND_RISING
otherwise: NORMAL
```

本例 `business_at` 取 6 月 9 日 09:00 的分级时点，业务输入仍是 6 月 1 日与 8 日两个完整自然日。`approved_counts` 指向分析记录所依据的两期分母控制量，`approved_comparison` 指向获准的计算记录。运行时按 `facts_ref` 中固定的版本解析这两个别名，不在求值过程中重新取最新表。前置质量必须通过，才允许对合法零分母返回 `UNKNOWN`，理由码统一为 `ZERO_DENOMINATOR`，与分析和监控服务一致。基期值为零而分母有效是另一种情形，理由码为 `ZERO_BASELINE`。当分母过小时，在比较比率前终止为样本不足。缺失的必需字段不能落入 `otherwise`。

<a id="boundary"></a>

### 编译时验证先后关系

`Z01` 和 `Z02` 可以同时命中。对 `FIRST_APPLICABLE`，编译器保存批准过的有序条款 ID，并为每条计算“本条为真且所有前置条款均为假”的可达范围。把分母按 0、1 至 99、至少 100 分段，先检查分支是否可达，再用边界事实验证出口。未知值另外测试，不能用假值代替。对尚不能证明的条件保留未覆盖项，由政策负责人处理。

例如把 `Z02` 排到 `Z01` 前，零分母也会先命中小于 100 的条件。编译诊断应同时定位两条，指出 `Z01` 已不可达，并给出基期 0 对、当期 100 对的反例。此稿不得送审。顺序正确时，同一输入应为 `UNKNOWN`，基期换成 1 对才是 `INSUFFICIENT_BASE`。编译摘要包含顺序、阈值类型和比较方式，调整顺序须重审。

## 不同行业条件如何复用

| 变化 | 保持不变 | 替换配置或增加的依赖 |
| --- | --- | --- |
| 支付转化率下降预警 | RUL-01 至 [RUL-04](evaluation.md) 可比两期、样本前置、确定性分级，[RUL-06](replay.md) 回放 | 使用 `paid_conversion@3`、`paid_drop@1`，分母单位改为有效访客，最低 5,000。按未舍入差值依次检查 `≤ −2` 严重、`≤ −1` 预警、`< −0.5` 观察，否则正常 |
| 门店缺货率上升预警 | 同一套版本解析、输入检查、分支和回放 | 换为上述双条件。不因风险方向不同新增告警工具。是否建工单由订阅、审批和交付决定 |
| 同类券冷却期从 30 天改为 7 天 | 相同的类型绑定和真值逻辑 | 使用领券事实、硬性禁发优先和经过小时数。仅替换 `720` 为 `168` 也需生成政策新版本 |
| 风险排序、预算硬约束 | 复用版本选择、主体、质量、审计和 [RUL-05](scoring.md) 的类型化输出 | 评分卡交付每项贡献。预算政策交付边界、变量和单位。若未来需要新的评分函数，须单独登记算法、精度和反例 |

## 编译和发布检查

1. 对每个字段要求来源、类型、单位、可空语义、业务时间角色和访问等级。定义自引用、跨层循环、同名歧义、跨币种直接比较和读取未声明字段均不能进入审核。
2. 条件节点只允许一个组合方式，`all`、`any` 非空，`not` 只有一个子条件。叶节点限定为目录中的类型化比较、集合包含或有效时间条件。只允许已登记的常量及字段间比较。树深、节点数、集合规模和每批主体数受版本化配额限制。
3. `FIRST_APPLICABLE` 的顺序是已批准列表顺序，严格边界与宽松边界分别验证。硬性禁发和例外要指定覆盖对象。发现永远无法到达的条件、未声明的并列矛盾或输出类型不符时拒绝，不能让文件行序隐式决定优先级。
4. 本域维护内容状态 `DRAFT → IN_REVIEW → APPROVED`，平台 CP01 维护生效状态 `ACTIVE → RETIRED`。驳回回到草拟流程，提交后修改创建新版本。任何非终态可进入 `REVOKED`。本域登记适用日历、编译摘要、审核结论和回放报告。`APPROVED` 尚未生效时不得正式命中。
5. 回滚通过获准的新日历切换到仍合法的稳定定义。若旧版本已终止，按相同内容另发新版本。紧急撤销先阻断新的正式使用，再通知监控、决策和未执行的交付请求。旧动作单独查证和补救。

## 验收方法

给“上升至少 3 个百分点”误配比率单位，编译阶段即报告字段和单位错误。改正后用恰好达到阈值及低于阈值的两组样本核对。

**关联检查**　[RUL-T02](../acceptance.md#check-rul-t02) · [RUL-T06](../acceptance.md#check-rul-t06)
