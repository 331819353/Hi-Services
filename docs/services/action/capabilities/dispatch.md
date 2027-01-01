# ACT-04　目标提交

[文档首页](../../../README.md) / [全部服务](../../README.md) / [交付与执行服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/action.yaml)

## 切断连接时怎样确定下一步？

领取单个待提交分项并验证当前代次、授权、意图和目标版本。先落本次尝试与目标幂等键，提交时携带支持的前版条件，避免并发覆盖。

不在本地事务里等待远端。连接中断且不确定是否接收时标记待对账，冻结重新提交。若要求同时生效，目标必须支持整体变更或经过批准的中间状态。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与内部入口 | 有效执行者调用 `DispatchItem` |
| 输入 → 输出 | 已登记分项、最新授权与执行权 → `AttemptResult` |
| 版本与约束 | 按渠道解析受限凭据，附目标幂等键和条件写入要求。记录实际提交阶段，远端调用在事务外 |
| 核对记录 | [`action_item`](../data-model.md#table-action-item) · [`action_attempt`](../data-model.md#table-action-attempt) · [`action_target_version`](../data-model.md#table-action-target-version) |
| 协作模块 | [ACT-03 操作登记与并发](operation-ledger.md) · [ACT-05 回执与对账](reconciliation.md) |
| 主责入口 | [`action.send_message`](../contracts/README.md#send_message) · [`action.publish_report`](../contracts/README.md#publish_report) · [`action.create_ticket`](../contracts/README.md#create_ticket) · [`action.create_task`](../contracts/README.md#create_task) · [`action.update_document`](../contracts/README.md#update_document) · [`action.trigger_workflow`](../contracts/README.md#trigger_workflow) |

## 先落账，再提交

```mermaid
flowchart TB
    I["已批准意图与不可变清单"] --> G{"核对授权、质量与业务身份"}
    G -->|不满足| X["停止或退回复核"]
    G -->|相同请求已登记| Q["读取原操作与回执"]
    G -->|新请求| L["登记操作、分项和待发记录"]
    L --> C["领取有效执行权<br/>重验权限与前提"]
    C --> T["记录尝试后提交到受限目标"]
    T -->|确认受理| A["ACCEPTED"]
    T -->|结果不明| U["UNKNOWN"]
    T -->|已获确定结果| R["按目标逐项核验"]
    U --> Q
    A --> Q
    Q -->|有新证据| R
    Q -->|仍无定论| H["保留原状态并转对账"]
    R --> F["更新操作和回执<br/>记录已证实的效果"]
```

1. 服务在一致的存储事务内登记业务请求、唯一幂等映射、目标分项和待发记录。若登记未完成，不能提交到渠道。只有当前持有有效执行权的工作进程可以领取并推进分项。
2. 提交前再次核实授权与内容，记录尝试和即将提交的外部业务键。对每个可独立产生效果的目标分项复用相同的目标幂等键。另一次尝试不得取得新的业务身份。
3. 进程在远端接收后、本地记录响应前退出时，新进程看到未完成的提交必须先查证。执行权过期只能阻止旧进程继续更新本地状态，无法单独阻止已经发出的外部请求。
4. 若目标既不支持幂等，也没有可信业务键、查询、回调或其他查证途径，无法证明外部效果只发生一次。高影响动作禁止无人值守提交，低风险场景先由负责人明确人工对账和可能的损失。

## 验收方法

预算目标在两项提交之间可能出现超额且仅支持独立写入。未核准中间状态时两项都不能提交，不能指望事后补偿恢复安全。

**关联检查**　[ACT-T04](../acceptance.md#check-act-t04) · [ACT-T06](../acceptance.md#check-act-t06) · [ACT-T09](../acceptance.md#check-act-t09)
