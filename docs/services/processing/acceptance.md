# 数据加工服务的建设与验收

[文档首页](../../README.md) / [全部服务](../README.md) / [数据加工服务](README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [契约 YAML](contracts/processing.yaml) · [版本追踪](../../roadmap/traceability.md#processing)

先以业务案例确定可交付结果，再用[工程检查](#acceptance)核对异常分支。表内的模块编号可回到各能力的处理步骤。跨服务行为另见[端到端业务验收](../../roadmap/acceptance.md)。

<a id="roadmap"></a>

## 建设阶段与验收

| 阶段 | 交付 | 验收责任 |
| --- | --- | --- |
| P0 | 单源类型化转换、按合法分组合计、临时派生版本、逐步控制量及独立复核 | RDE 与指标负责人从已去重访客日明细汇总得到四行渠道数据，核对两天的分子和分母，验证禁止比例平均、缺数拒绝和同版本重试 |
| P1 | 关联、规则去重、透视、显式保存与独立对账 | 财务、实验和治理负责人验证七日净额、成熟分母、跨用途拒绝与权限撤回，比较执行后端等价性 |
| P2 | 受控跨源交换、已审核 Python 转换与长任务恢复 | 平台及安全负责人核验隔离、资源、取消、输出审计、回收与重放。仅在既有算子无法覆盖且审核可控时开放代码执行 |

| 验收编号 | 测试与预期 |
| --- | --- |
| T01 | 直接匹配两笔退款会出现三行和 32,000 分实付，应在该步骤拦截。正确路径为两单、17,000 分净额 |
| T02 | 在 6 月 8 日 10:00 追加成功退款。此时距 P1 支付恰满 168 小时，净额不变。若只缺 P2 对应退款分区，禁止整批补零 |
| T03 | 将 R1 金额改为空或负值，令两笔合计超过原支付，或把 R2 时间改到 P1 之前，任一异常均阻止发布净额。两笔等额但支付键不同的支付均保留 |
| T04 | 同一支付事件重投不改变业务总量。相同版本金额冲突时禁止自动选最新投递 |
| T05 | 一对多合法展开需重设输出键。重复 P1 且丢失 P2 即使总行数仍为 2，仍须拦截 |
| T06 | 认证日表与访客日样本的四个分组逐键相符。访客同日跨 A、B 且支付两次，仅首次有效访问渠道记一个分母和一个分子。无分母时不输出整体比率 |
| T07 | 实验保留两组各 1,000 人及 200、220 位回访者。删除未回访者、跨组重复或观察不完整均不得交给检验 |
| T08 | 同一 `idempotency_key` 的保存请求反复提交，只出现一个财务复核副本，临时母本另计。Agent 直调 `processing.create_dataset` 因 `mode: managed` 被接入层拒绝。更改内容后沿用旧请求、越权续期或把财务样本共享给经营均被拒绝 |
| T09 | 输入快照变化、非等价时区或空键匹配差异会触发重新规划或停止。不可移动数据留在获准环境内 |
| T10 | Python 审核失效、申请联网、资源超限、输出多出敏感列或执行中断，不产生可用版本，清理结果可追踪 |
| T11 | 透视新增未批准列、同一单元重复、宽度超限时拒绝，来源缺失不能显示为业务零 |

<a id="acceptance"></a>

## 分阶段验收

| 编号与阶段 | 输入或故障 | 预期结果 |
| --- | --- | --- |
| <a id="check-p01"></a>P01　P0<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-02](capabilities/transform.md) | 已去重访客日样本按业务日与首渠道汇总 | 输出 4 行，两个业务日分别为 1,000/10,000 和 800/10,000。认证表已满足时跳过重组 |
| <a id="check-p02"></a>P02　P0<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-02](capabilities/transform.md) | `steps` 混入关联或自由脚本，同一步同时给 `predicate_ref` 与内联 `predicate`，行数平衡时仍有一条非法排除 | 前两者结构拒绝，后者业务核验阻断。保留不合规原因。合法的内联谓词登记为一次性定义并在 `inline_definitions` 返回 |
| <a id="check-p03"></a>P03　P1<br>[PROCESSING-02](capabilities/transform.md) · [PROCESSING-03](capabilities/join.md) · [PROCESSING-05](capabilities/result-registration.md) | 重复 P1 同时遗漏 P2，或按金额去重两笔同额收款 | 行数可能相同，但键与金额核验失败。正确七日净额 17,000 分 |
| <a id="check-p04"></a>P04　P1<br>[PROCESSING-03](capabilities/join.md) | 库存某应有键缺行、存在负量、两个有效值，或状态未闭合 | 各自阻断。不会把缺行标记为缺货或从应有分母剔除 |
| <a id="check-p04a"></a>P04a　P1<br>[PROCESSING-04](capabilities/aggregate.md) | 当日全县停业，对照组故意漏一条仍在售商品的库存 | 前者保留县域 0/0 控制行，后者阻断。撤掉清单闭合证据后不得自动补零 |
| <a id="check-p05"></a>P05　P1<br>[PROCESSING-03](capabilities/join.md) | `kind=inner` 配 `keep_with_flag`，或一对多展开未给依据 | 契约拒绝。声明合法展开后仍须验证新键与上级金额使用限制 |
| <a id="check-p06"></a>P06　P1<br>[PROCESSING-04](capabilities/aggregate.md) | 透视库存组别出现新增列或列别名重复 | 超出获准列集时拒绝。正常宽表两行，城市列为 2、5，县域列为 2、3 |
| <a id="check-p07"></a>P07　P1<br>[PROCESSING-05](capabilities/result-registration.md) | 重放保存操作、修订保留范围、数据集登记响应丢失 | 原保存操作成功一次，返回的版本与母本不同且变换引用相同。范围变更重新核准，响应丢失先对账。提交清单后崩溃时版本停在 `REGISTERING`，超时转 `QUARANTINED`，恢复后补交确认才转 `READY` |
| <a id="check-p08"></a>P08　P2<br>[PROCESSING-06](capabilities/sandbox.md) | 转换包被撤销、运行超限或输出额外敏感列 | 无可消费结果，具备终止、隔离与残片清理证据 |
| <a id="check-p09"></a>P09　P2<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-06](capabilities/sandbox.md) | 跨平台引擎把空键相互匹配，或改变金额精度 | 不能证明等价时拒绝该执行路径，不允许移动未批准的数据 |

验收以固定快照、独立控制量、权限身份和失败注入记录共同签收。业务方确认保留集合，工程负责人确认关联和恢复，质量负责人独立验证样本覆盖与守恒。
