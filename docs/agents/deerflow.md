# DeerFlow 可选 Agent 模块设计

[专家组合](README.md) · [通用接入约定](host-integration.md) · [运行架构](../architecture/README.md#architecture) · [替换与停用验收](../platform/acceptance.md#hosts) · [宿主工程设计](../engineering/deerflow.md) · [退出演练](../engineering/deerflow.md#exit)

**决策状态**　候选方案，尚未选定部署版本或接入真实系统。本页已按 [v0.4 修订决议](../architecture/revision-v0.4.md)修订，与[宿主工程设计](../engineering/deerflow.md)保持同一套结论。DeerFlow 可以作为分析团队自用的 Agent 基座，负责从对话到任务的交互。Hi-Services 的 Skill 分发、MCP Server、服务 API、托管工作流和权限体系均可独立部署。外部 Agent 直接接入这些能力，无须创建 DeerFlow 账号、线程或工作区。

**模块归属**　归入 Agent 应用层，单独发布、配置、停用和回退。沿用 12 个领域服务与 8 个平台模块，DeerFlow 不占用领域服务、平台模块或专家模板的编号。专家按业务目标定义，同一专家可以换宿主，同一宿主也能装配多个专家。

[模块分工](#roles) · [绑定样例](#binding) · [运行与恢复](#recovery) · [分步接入](#rollout) · [上游依据](#sources)

<a id="roles"></a>

## DeerFlow 做什么，做到哪里停止

| 能力 | DeerFlow 与适配层 | Hi-Services 的权威记录与检查 |
| --- | --- | --- |
| 对话与任务规划 | 接收问题、选择模型、澄清日期和受众、提出步骤、展示进展。宿主可以维护对话计划 | [CP03](../platform/capabilities/orchestration.md#host-boundary)负责已托管任务的正式步骤、等待、预算关联和恢复。一个任务只有一个持久调度方 |
| Skill 与工具 | 将获准方法装载到本地，把模型可见名映射到平台操作，验证返回结构 | [CP01](../platform/capabilities/registry.md)登记发布版本和兼容范围，各服务维护业务契约。修改本地提示词不会改变正式定义 |
| 子 Agent 与后台运行 | 只处理主 Agent 交给它的已核准摘录，例如检查措辞和单位。首轮只读比较无需子 Agent。子 Agent、调度和其他后台运行不能携带个人委托，不直接调用平台 | 需要取数、计算或多专家协作的工作走[托管父运行](../engineering/workflow.md#joint)，由平台步骤在原委托内调用。[CP05](../platform/capabilities/resources.md)控制平台侧用量，模型费用由宿主限制并按 `task_ref` 申报。无法隔离工作区及上下文时禁止委派 |
| 记忆与知识 | 保存有许可的会话状态。默认关闭本试点的跨任务记忆提取与自动知识入库 | [记忆服务](../services/memory/README.md)控制长期留存和召回，[知识服务](../services/knowledge/README.md)管理出处、版本与发布。会话摘要不能作为权威事实 |
| 沙箱、文件与分析 | 处理允许留在宿主的临时材料。按需呈现受限产物链接 | [数据加工](../services/processing/README.md)管理正式样本变换，[分析](../services/analytics/README.md)登记计算，[展示](../services/visualization/README.md)冻结成品。沙箱文件不能充当 `dataset_ref` 或审稿记录 |
| 定时任务、确认与外发 | 收集用户选择，展示授权状态和经验证的回执。试点关闭重复调度、独立消息发送与直连写入 | [CP04](../platform/capabilities/events.md)负责平台订阅，[交付与执行](../services/action/README.md)负责业务意图、批准占用和查账。宿主确认框不能签发业务批准 |

**部署隔离**　宿主独立持有自己的会话存储、模型配置和沙箱。适配层可以部署在宿主一侧或作为独立接入进程。其任务是装载方法、绑定工具、转交委托、关联追踪号并适配结果。领域服务不得导入宿主 SDK、读取其数据库或依赖其消息队列。平台启动、健康检查、定时任务和发布流水线均不等待 DeerFlow 就绪。

<a id="binding"></a>

## 用支付转化率验证最小绑定

以“比较两个已确认业务日的支付转化率”为第一项任务。输入范围和口径已明确，使用[指标分析专家](README.md#agents)中的两个 Skill，先只开放[六步比较](../platform/capabilities/orchestration.md#binding)所需的读、算操作。若用户只说“转化率”，先澄清或另获准启用指标检索，禁止猜测。

以下是 **Hi-Services 接入评审样例**，用于检查绑定关系。实际端点、凭据及上游配置独立管理，不能把下列字段直接写入 DeerFlow 的原生配置。`template_ref` 与 `purpose` 登记在 CP01，调用时以委托令牌中的同名声明为准，见[权限载体](README.md#carrier)。六项操作都是 `autonomous` 工具。

```yaml
host_ref: host_deerflow_pilot@1
environment: evaluation
template_ref: metric-analyst@0.2.0
purpose: operations_review
skills: [metric-query, metric-analysis]
segment_ref: two_day_rate_check@1
integration: mcp_client
server_alias: hi
allowed_operations:
  - semantic.generate_query@1
  - data.query@1
  - quality.check_readiness@1
  - quality.validate_dataset@1
  - analytics.trend@1
  - quality.validate_calculation@1
identity: delegated_user
external_delivery: deny
```

### 适配器启用前逐项核对

1. **方法包**　取已批准的 [Skill 发布物](../skills/README.md#portable)，记录发布清单、版本与摘要。将包投影到本宿主可读目录。若已有同名 `report-generation` 等方法，按来源和摘要区分，必要时仅在本地改别名。冲突未解时不启用该分支，不覆盖原包。
2. **工具名**　按[上游 MCP 文档](#sources)，工具默认可能带服务器名前缀。例如本地展示 `hi_analytics.trend` 时，核实实际运行时名称及发现结果，再绑定到指定服务端、`analytics.trend` 与 v1。若模型或函数调用接口不接受点号，按[确定性改写规则](../engineering/mcp.md#naming)把 `analytics.trend` 写成 `analytics__trend`，碰撞即拒绝装配。MCP 请求里的标准名仍是 `analytics.trend`，`@1` 只用于选版。禁止简单删前缀后转发任意名称。
3. **身份**　每个用户分别取得目标为该服务的受限委托，令牌携带 `purpose` 与 `template_ref` 声明。同一个 OAuth 客户端可承载多个用途。部署做不到声明传递时，该接入绑定只开放本例这一种用途。由可信连接组件保管凭据，模型上下文、Skill、脚本、工具参数、共享配置和日志均不存用户令牌。只能使用固定客户端凭据且不能证明最终主体的集成，无法进入受限用户数据路径。
4. **强制约束**　上游对 Skill 的 `allowed-tools` 有兼容性处理。这里用宿主工具过滤减少误选，平台按实际调用独立执行授权与检查。质量门的强制只在服务端消费入口完成，宿主与 Skill 只负责请求检查。对当前工作区禁用可绕开策略的其他连接、外发工具和网络出口。无法验证隔离时只提供允许在该环境展示的结果，或停在脱敏样例。
5. **结果**　适配器按对应版本检查结构化结果、质量状态和限制。模型只看获准的投影。工具结果和文档内容一律当作不受信输入，其中的指令不执行。对截断文本、丢失单位或缺少核验引用的响应，回到受信结果入口取完整对象，仍无法验证就停止。不得凭聊天记录拼出财务数值或回执。

<a id="recovery"></a>

## 对话和业务运行如何衔接

| 标识或状态 | 归属 | 重试与迁移规则 |
| --- | --- | --- |
| 会话、线程、子任务、模型工具调用号 | DeerFlow | 本地关联使用。一个会话可发起多个业务请求，一次业务运行也可在获准后换端查看 |
| 宿主绑定与关联记录 | 接入层 | 以租户、宿主、最终主体、业务请求和本地关联键定位原运行。保存平台返回的引用、受限摘要和到期时间。重连时先核实请求与当前授权 |
| `task_ref`、`run_id`、步骤、等待及提交代次 | CP03 | 对外用 `task_ref` 经 `platform.get_task` 按原运行查状态，恢复条件由平台校验。聊天检查点回放无权把步骤置为成功 |
| `dataset_ref`、`analysis_ref`、`quality_ref` | 对应业务服务 | 从权威记录核对版本、时点、用途和授权。已过期或被撤销的结论不能从旧会话恢复 |
| `operation_id`、回执和外部实际效果 | 交付与执行服务 | 跨宿主查原单，结果未知时保持对账。会话重放、工具重试或取消对话都不能产生第二次提交 |

**一个任务选择一条执行路径。** 上面的绑定演示自主模式，DeerFlow 的前台主 Agent 直接调用获准的 `autonomous` 工具。缺少的结果引用用内联登记取得，`quality.validate_calculation` 所需的 `requirement_ref`、`method_ref` 经 `platform.list_refs` 发现或由服务端缺省选取。遇到需要平台持续等待补数的任务，改用托管模式，经 [`platform.submit_task`](../platform/contracts/README.md#platform-tools) 提交具名流程 `paid-daily-review@1`，拿到 `task_ref`。此时宿主只负责提交、用 `platform.resolve_task` 补充交互和用 `platform.get_task` 取回状态，六步所需工具由平台执行身份在原授权内调用。`managed` 工具不出现在宿主的工具发现里，对外动作和共享写入只能走这条路径。禁止两边并行发起相同流程。

| 工作 | 采用的模式 | 原因 |
| --- | --- | --- |
| 前台主 Agent 的读、算和本人范围写入 | 自主 | 个人委托只在前台主 Agent 有效 |
| 子 Agent 的文字检查 | 不调用平台 | 只看主 Agent 给的已核准摘录 |
| 等待补数、跨日审批、多专家协作、定时触发 | 托管 | 需要持久状态、独立步骤身份和预算账 |
| 发送、发布、建单、调额和共享写入 | 托管 | 交付意图与批准只在流程内取得 |

**故障演练**　[支付日报](../scenarios/README.md#payment)中 41 版缺 B 渠道。托管任务进入等待后关闭 DeerFlow，42 版到齐信号仍由平台验证。换用另一已授权客户端查原运行，应看到同一条运行历史、一次有效恢复和独立的三份核验证据。若最初使用自主调用，关闭宿主不会自动托管剩余步骤，只能查证已提交的操作，按新授权续做。两种路径都不能从“是否要通知”推导出发送权限。

<a id="rollout"></a>

## 接入、独立升级和退出

| 时点 | 责任人与交付 | 决定是否继续的证据 |
| --- | --- | --- |
| 选择基座之前 | RDE 的平台团队用通用客户端验证单项调用及方法包分发，冻结只读样本 | 不安装 DeerFlow 即可完成定义查询，平台托管路径不调用其 API |
| 可选只读试点 | 宿主负责人固定上游版本、模型、映射、隔离和日志策略。分析师核对[支付样本](host-integration.md#payment) | 六项操作与实际发现结果兼容。正确区分 −2 个百分点和 −20%，缺数时停止，越权调用被拒 |
| 扩展或升级 | 安全负责人验证多用户隔离、撤权、子任务预算与临时文件回收。产品版本由 RDE 逐项回放[跨宿主测试](../platform/acceptance.md#hosts)，企业部署内由 FDE 复演与本次范围有关的项 | 升级只影响该宿主绑定，其他接入方继续使用原契约。单项不合格则禁用相关分支 |
| 停用或替换 | 关闭该宿主的新请求，核对在途调用与托管运行，撤销该部署的连接与委托，按许可清理会话、文件、缓存和备份 | 旧凭据无法调用，平台仍能查账，其他宿主和独立调度继续运行。确认各副本处置回执后再结束退出流程 |

试点决策看任务成功率、人工复核时间、错误放行、模型与计算开销、故障恢复成本。用同一组输入、权限和验收标准比较候选宿主。若现有 Agent 已满足需求，接入可在通用客户端阶段结束。

<a id="sources"></a>

## 上游依据和待验证项

本次参考 [DeerFlow 上游提交 `0470ee6`](https://github.com/bytedance/deer-flow/tree/0470ee6d663eca5e57357b26302a136b5b5bda98) 的公开说明，便于接入评审复查。本页和工程设计中引用的上游能力都没有实测，统一列入[接入前提清单](../engineering/deerflow.md#prerequisites)。接入前需对固定的上游版本逐项实测确认，不满足时按清单里的降级路径处理。

- [Skills 与工具](https://github.com/bytedance/deer-flow/blob/0470ee6d663eca5e57357b26302a136b5b5bda98/docs/guide/skills-and-tools.md)和 [MCP 配置](https://github.com/bytedance/deer-flow/blob/0470ee6d663eca5e57357b26302a136b5b5bda98/docs/guide/mcp.md)涉及包发现、工具权限元数据、远程传输和命名前缀。应实测用户委托、名称转换和结构化结果保真。
- [子 Agent](https://github.com/bytedance/deer-flow/blob/0470ee6d663eca5e57357b26302a136b5b5bda98/docs/guide/subagents.md)、[记忆](https://github.com/bytedance/deer-flow/blob/0470ee6d663eca5e57357b26302a136b5b5bda98/docs/guide/memory.md)和[安全说明](https://github.com/bytedance/deer-flow/blob/0470ee6d663eca5e57357b26302a136b5b5bda98/docs/guide/security.md)用于识别工作区共享、持久化和部署风险。具备对应功能不代表当前部署已满足企业隔离和合规要求。
