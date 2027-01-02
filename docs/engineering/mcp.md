# MCP Server 工程架构详细设计

[文档首页](../README.md) · [工程总览](README.md) · [统一契约](contracts.md) · [外部接入](../agents/host-integration.md#paths) · [平台分派](../platform/contracts/README.md#dispatch) · [宿主映射](deerflow.md#mapping)

**设计范围**　MCP Server 的形态是一个纯协议层的 `hi-mcp` 加一个承载领域模块的 `hi-api`。`hi-mcp` 只做协议转换并把请求交给 `hi-api`。鉴权、选版、质量许可和预算属于 CP02 提供的入口流水线，由 `hi-api` 装配。各服务维护自己的操作契约，平台审核可用版本。MCP 可独立发版及扩容，将来按权限、网络与故障影响范围拆分部署。

**修订依据**　本页已按 [v0.4 修订决议](../architecture/revision-v0.4.md)修订。目录规模为 76 个领域工具、77 组领域契约，另有 5 个平台工具。工具分 `autonomous` 与 `managed` 两种模式，`managed` 工具不向宿主的工具发现暴露。与决议冲突的表述以决议为准。

[部署取舍](#boundary) · [协议版本](#protocol) · [目录](#layout) · [契约生成](#generate) · [注册](#register) · [发现与选版](#discovery) · [名称改写](#naming) · [身份](#trust) · [风险与准入](#guard) · [完整调用](#call) · [组合](#composition) · [错误与重试](#errors) · [断线与取消](#cancel) · [部署与发布](#deployment) · [运维](#operations) · [验收与依据](#acceptance)

<a id="boundary"></a>

## 统一入口与分域工具目录

“华东 6 月新客支付金额为什么下降？”可能要查语义、取数、核验、计算及生成报告。现有月报模板允许 15 个工具，分属 5 个服务。只比较两个已知期间的标准六步也会跨 4 个服务。

可统一维护的部分包括协议、身份校验、错误处理与版本发现。是否共用执行环境，则取决于凭据、可达网络、审计及可接受的故障范围。

| 选项 | 优点 | 对华东月报的代价与适用条件 |
| --- | --- | --- |
| 共用一套 Server，按领域加载工具 | 统一选版、授权入口与追踪。客户端配置少 | 入口故障会同时影响多域。首期适用，须隔离各域连接池、队列及配额 |
| 每个 Service 自建 Server | 领域可独立替换协议与网络边界 | 完整模板牵涉 5 个端点或额外聚合层。适合已独立经营、无法共用身份或网络的服务 |
| 共用程序、按信任范围拆部署 | 不同服务账号、授权受众、连接与故障范围，沿用同一套契约生成流程 | 需要分别配置及验收。对外合作、正式发送或隔离计算有强制边界时优先采用 |

### 按任务裁剪工具清单

| 范围 | 工具数／服务数 | 工具描述数组大小 |
| --- | --- | --- |
| 全目录取每个名称一版，趋势取 v2 | 76／12 | 272,602 B |
| P0 阶段可建设的集合 | 19／6 | 71,353 B |
| 华东月报模板授权上限 | 15／5 | 58,697 B |
| 已确定口径的月金额比较 | 6／4 | 32,785 B |
| 已确定口径的日比率比较 | 6／4 | 26,853 B |
| 独立查一个指标的定义 | 1／1 | 3,092 B |

以 `name`、`description`、`inputSchema`、`outputSchema` 产生紧凑 UTF-8 JSON 数组。按目录最终业务输出计算，名称取原名，不转义中文，去掉分隔符两侧空白。未计 `_meta`、挂起分支、外层报文、压缩和分页。月报用趋势 v2，两个六步样本用相同的[比较步骤](skills.md#daily)并分别选版。这是规格大小，模型使用量、调用延迟和流量仍需实测。全目录一行只作体积基准，各阶段的可建设集合也不能直接当成授权集合。表中只统计领域工具，五个平台工具另计。全目录里的 `managed` 工具不进入任何宿主的发现结果，宿主实际可见的上限小于 76。

**不额外堆一层转发**　若已有不可替换的领域 MCP，先验证租户、版本和错误对照，以明确来源接入。对本平台新服务，沿用服务 API，避免同时维护十二套协议端及一层 MCP 聚合器。

**拆分判断**　能用配额和专用后端解除的压力，先在该层处理。若共享入口会取得不兼容的凭据，或隔离后仍影响其他区域的服务目标，分开部署。法规要求隔离时首日就分开。

<a id="protocol"></a>

## 协议版本以实测为准，首期只维护一代入口

本方案不预先指定 MCP 协议版本。**协议版本以接入时 SDK 与宿主实际支持的已发布版本为准，首期只维护一代协议入口。** 选定时在发布清单里登记协议版本、SDK 版本和已验收的宿主组合。下表对照两代规范的行为差异，供选定时参考。表中的版本号、方法名和错误码均未经验证，本页其余位置出现的 `2026-07-28` 只是示意。

| 行为 | 无会话的一代，示意为 2026-07-28 | 先协商的一代，示意为 2025-11-25 |
| --- | --- | --- |
| 启动 | 服务端必须实现 `server/discover`，客户端可先查或直接请求 | `initialize` 协商后送 `notifications/initialized` |
| 协议状态 | 每次请求携带版本及客户端能力，无协议会话。工具清单可按授权变化 | 依协商版本处理。若核发会话识别，按规格传回。每次 HTTP 都重验授权 |
| 远端传输 | 一个 Streamable HTTP POST 端点，回 JSON 或 SSE。请求头与正文一致 | Streamable HTTP 协商后按旧规格处理 POST、GET 及可选会话 |
| 清单刷新 | `server/discover` 和 `tools/list` 完成结果须提供缓存提示。需要推送才另开 `subscriptions/listen` | 只在已宣告支持时处理清单变更通知 |
| 取消 | HTTP 客户端断开即视为取消当前请求。stdio 用 `notifications/cancelled` | HTTP 断线不自行解读为取消。依该代的取消通知处理 |
| 工具结果 | 本方案使用 `resultType: complete`。成功结果按所选输出结构验收 | 沿用该版结果封装，保留相同业务对象 |

### 接入政策

1. **先核对宿主，再定版本**　对 Python SDK、DeerFlow 和外部客户端逐对验收，选出首批宿主都实际支持的一代已发布协议，只实现这一代的 `/mcp` 入口。未验证前不得宣称已支持。
2. **第二代入口是后续决定**　出现必须接入而只支持另一代的宿主时，再评审是否增加第二个入口。增加时用另一个主机名提供，明确登记可用宿主和受众，两代共用操作目录和分派规则。避免将任意 400 错误解读成自动降版的要求。
3. **先启用工具**　只提供发现、列举和调用。先不宣告订阅、资源、提示词、互动补参或协议自带的任务扩充。长操作用平台的挂起结果和 `platform.get_task`，见[取消与长操作](#cancel)，不依赖协议的任务能力。宿主要补问时由自己的交互流程处理。

**不要混用报文**　按所选一代的规范处理协议元数据，这由 MCP 客户端负责。无论是否先做发现，直接列举或调用也要完整验证同一份授权。

**副本一致性**　不依连接或同一连接上的先前调用改变工具集合。两个副本接到相同授权和相同有效目录时，应提供相同、排序稳定的结果。

<a id="layout"></a>

## 工程目录与导入边界

```text
apps/mcp/
├── pyproject.toml   uv.lock   Containerfile
├── src/hi_mcp/
│   ├── bootstrap/                 身份、依赖注入、启动和排空
│   ├── protocol/                  所选一代协议的报文、错误与能力
│   ├── transports/                Streamable HTTP 与受管 stdio
│   ├── catalog/                   制品索引、加载及原子切换
│   ├── discovery/                 授权视图、排序、分页
│   ├── invocation/                解析、验证、分派、结果校验
│   ├── ports/                     授权、目录、调用和观测接口
│   └── adapters/                  控制与受控 API 客户端
└── tests/                         并发、断线、协议及跨版本
```

`contracts/projections/mcp/` 只保存协议映射。`tooling/contracts/` 消费[唯一契约来源](contracts.md#source)生成工具制品。运行进程加载经核验的目录及必要的 `packages/contract-types/`、`packages/service-client/`。部署描述归 `deploy/platform/mcp/`，环境差异归 `deploy/environments/`。

### 三条能在评审中判断的依赖规则

- `protocol` 只做报文转换。`discovery` 和 `invocation` 依赖本包端口，把授权视图与分派交给 `hi-api` 的入口流水线，自己不做授权判定。入口流水线是 CP02 的一部分，放在 `control/authorization/entry/`，不是第九个控制模块。启动器才选定 SDK、传输及平台实现。避免让领域方法依赖 MCP SDK。
- `hi-mcp` 不能导入领域私有程序、ORM、数仓驱动或 DeerFlow。`hi-api` 及服务之间不经 MCP 回调。`SKILL.md` 由宿主加载。
- 建议沿用 Python、uv 和官方 SDK。以保留原 Schema 和结构化结果为前提。优先选低阶清单与调用处理器，避免逐工具手写装饰器再推导字段。

<a id="generate"></a>

## 从操作条目生成工具描述

投影的最小单位是一项操作的一个主版本。今天可直接使用 `docs/services/analytics/contracts/analytics.yaml` 的 `tools[]`。正式工程启动后逐域移交到 `contracts/operations/`，每项始终只有一份可编辑的字段定义。

### 从 analytics.trend 的 v2 条目开始

| 来源 | 转换结果 | 平台另须核实的事 |
| --- | --- | --- |
| `name`、`version` | 索引键为 `(analytics.trend, 2)`。对外 `name` 为 `analytics.trend` | 主版本、精确修订、兼容宿主和选版条件 |
| `description` | 使用已审查的工具说明，叙明两个日历窗口及变化量 | 内部作业指令、权限及服务位置 |
| `inputSchema` | 保留日期窗口、必填项、列举和封闭对象 | 正式服务另验顺序、完整月份、用途及样本资格 |
| `outputSchema` | 同一份输出约束供 MCP 与 OpenAPI 使用 | 金额的 `delta_minor` 和比率的 `delta_pp` 互斥，须完整保留条件。金额用最小货币单位的整数并带 `currency` |
| `example`、`errors` | 产生正例及失败验收依据，经审查后加入反例 | 服务诊断与外部失败码映射 |
| `module`、`phase`、`operation` | 建立归属、建设阶段与风险审核索引 | 不得据此直接授权。需另验 `readOnlyHint` 等提示是否符合实际副作用 |
| `mode`、`execution`、`refs` | `managed` 工具不生成面向宿主的发现条目。按启用路径投影挂起结果。`refs` 的公开部分写入 `_meta`，描述只提示调用方可以提供的来源 | `authorization` 类引用只出现在 `managed` 工具。受信步骤及内部绑定不下发，服务端按完整契约检查 |

### 构建时要挡住哪些问题

1. **目录**　安全解析 YAML，拒绝重复键。依 `catalog.schema.json` 验证，另查名称前缀、模块归属和跨文件联合唯一性。工具名称按大小写精确比对。
2. **业务对象**　分别验输入、输出 Schema 及示例。采用 Draft 2020-12，明确验证日期和时区。拒绝未知远端 `$ref`，限制引用深度、结构大小、正则与组合分支成本。
3. **跨入口**　55 组既有版本含组合或条件限制。沿用同一组反例测试原文、MCP 描述和 OpenAPI。宿主无法保留条件时，只开放已验证的替代入口或停用该分支。
4. **引用与模式**　每个以 `_ref`、`_refs`、`_id` 结尾的输入字段都在 `refs` 中声明类别和来源，缺声明即失败。所有 `write` 与 `execute` 工具的输入必填 `idempotency_key`。工具的 `errors` 只列领域码，通用码隐含适用。
5. **名称**　按[名称改写](#naming)的规则预先生成 `service__tool` 映射并检查可逆性，标准名自身含 `__` 即失败。

**交付形式**　建议按领域交付 `tools.json`、`manifest.json` 和测试报告。清单记录修订、依赖、生成器版本及各文件摘要。部署地址、批准和范围在发布时另行绑定。结构性投影可以自动化，方法、风险和业务反例仍由人负责。

<a id="register"></a>

## 契约登记、提供方绑定和运行加载

把契约登记、服务绑定和 MCP 工具发现分开，可以让服务先部署、工具后开放。`tools/list` 只查询可用工具。注册走平台发布流程，MCP 规格没有 `tools/register`。

```text
领域提交条目 → 生成候选工具 → CP08 回放 → CP01 核准并启用
                                            ↓
服务端事先登记能力与路由  ←── 校验兼容性 ── 版本清单
                                            ↓
hi-mcp 加载本地唯读索引 → 每次授权筛选 → tools/list 或 tools/call
```

### 可以放在发布清单的内部绑定示例

```yaml
binding_ref: bind_east_month@1
release_ref: release_east_review@1
generation: 12
tool: analytics.trend
version: 2
revision_ref: trend_v2_r3
descriptor_ref: mcp_trend_v2_r3
route_ref: route_analytics_trend_v2
allowed_templates: [east-new-customer-review@1.0]
allowed_purposes: [regional_operations]
```

这是内部记录节选。完整记录还需环境、获准宿主、受众、授权、数据分级、成本、时限、质量条件、内容摘要及退回点。`route_ref` 解析到固定的服务操作。接入方不能上传网址或类别名称。

### 注册、加载与启用如何配合

1. **领域注册**　服务团队提交候选修订。平台验证新旧消费方和发布范围，服务提供方先证明能履行该精确契约。
2. **平台启用**　CP08 回放固定候选。CP01 核对批准和副本预载结果后，以预期代次启用并记录变更。缺提供方、重复绑定或来源摘要不符就不启用。
3. **入口加载**　每个副本校验候选制品与路由清单，完整准备后一次替换索引。由 SDK 的清单和调用处理器共用该索引。新代次尚未就绪的副本不得服务该代次。

**程序中的注册点**　每个协议适配器只注册清单与调用处理器。加载时建立“名称、主版本、修订 → 描述、验证器、受控路由”索引。禁止扫描所有服务方法后直接开放。

<a id="discovery"></a>

## 一次授权视图只暴露一个同名版本

`tools/list` 回答在这份授权下可以发现什么。`tools/call` 要重新确认当下是否可以对指定对象做这件事。客户端即使已知名称、跳过发现步骤，仍受同样的检查。

### 以两个 Agent 同时使用同名工具为例

| 当次有效的授权 | 发现时的结构 | 调用时的处置 |
| --- | --- | --- |
| 日报分析，批准 v1 | `baseline_date`、`current_date` | 只接受上海时区的自然日比率。10% → 8% 为 −2 个百分点 |
| 华东月报，批准 v2 | `baseline_window`、`current_window`、`measure_kind` 等 | 验月金额前提。400 → 330 元返回 −70 元 |
| 只准查指标定义 | 只有 `semantic.get_metric_definition` | 不披露趋势工具。直接猜名称也无法调用 |
| 月报需要 v2，既有客户端只获准 v1 | 不启用该模板 | 可另走获准的汇总查询，明示未做月比较 |

### 精确选版放在哪里

- **登记**　[专家模板](../agents/README.md#templates)及它与用途的绑定登记在 CP01。接入绑定写明该宿主可用的模板、用途和可提交的具名流程。
- **授权时**　授权端依已验证的宿主、租户、主体和兼容性，核对主体能否以该用途使用该模板，把 `purpose` 与 `template_ref` 两项声明写入委托令牌。没有模板的单项直调 `template_ref` 为空，按最小单项清单处理。CP01 选定唯一发布组合。
- **请求时**　CP02 的入口流水线以令牌中的声明为准，取模板工具上限、用途绑定、主体权限、部署允许清单和当前策略的交集，再去掉 `managed` 工具。同一令牌内同名只留一版。需要两版时换取另一组声明的令牌，不必另建 OAuth 客户端。无解或多解都不猜版本。
- **同一客户端多个用途**　一个 OAuth 客户端可以承载多个用途，每个用途换取各自声明的令牌，不按用途增加客户端或安装项。做不到声明传递的宿主，在 CP01 把接入绑定固定为单一用途和单一模板，只开放这一种。
- **换版时**　新授权可指向新代次。旧授权只准继续其仍有效的原修订。退役、撤权及安全停用各自判定。禁止因新副本上线，在旧请求背后直接替换字段含义。

### 分页、缓存与清单变更

按标准名称排序，`nextCursor` 绑定授权范围、目录修订、位置与期限。过期或跨范围请求拒绝并重新列举。空字符串也可能是合法游标。所选协议支持缓存提示时，完成结果建议先用 `cacheScope: private`、`ttlMs: 0`，跨授权不得共用。内部只共用不可变描述，时效提示不能延长权限。

**避免并发污染**　两个请求可落到任意副本。每次从唯读索引产生独立视图，不更改全域 SDK 工具表。若宿主限制名称字符，按下一节的确定性规则改写。用来源区分同名入口，碰撞即拒绝装配。

领域工具自身的分页统一用 `limit` 与 `cursor`，游标失效或不属于本次查询时返回 `CURSOR_INVALID`。协议层的 `nextCursor` 只用于工具清单。

<a id="naming"></a>

## 带点号的工具名在函数调用宿主上怎样改写

标准工具名是 `service.tool`，例如 `analytics.trend`、`platform.submit_task`。不少函数调用接口只接受字母、数字、下划线和连字符，点号会被拒绝或被模型悄悄改掉。改写用一条确定性规则，不靠各宿主自行约定。

| 规则 | 内容 |
| --- | --- |
| 标准名的形状 | 恰好一个点号。点号两侧只含小写字母、数字和单个下划线，不以下划线开头或结尾，不含连续两个下划线。契约构建时检查 |
| 正向映射 | 把点号换成两个下划线。`analytics.trend` 写成 `analytics__trend`，`semantic.get_metric_definition` 写成 `semantic__get_metric_definition` |
| 反向映射 | 在首个 `__` 处切开，前段是服务名，后段是工具名。因标准名不含 `__`，映射一一对应 |
| 宿主前缀 | 宿主自动加的服务器前缀不属于映射。适配器登记确切前缀，反向时先精确剥离登记过的前缀，再做反向映射。不按猜测删前缀 |
| 碰撞 | 改写后的名称与同一可见集合里的任何其他工具相同，含宿主本地工具和其他 MCP 服务端的工具，或反向映射得不到唯一的已登记标准名，拒绝装配这组工具。不靠调整加载顺序修复 |
| 长度 | 改写后超过宿主的名称长度上限时拒绝装配，不截断 |
| 线上报文 | `tools/call` 的 `name` 始终是标准名。改写只存在于模型可见的函数名与适配器之间 |
| 版本 | 名称不带主版本后缀。版本由令牌声明和发布绑定选定 |

映射表由 `tooling/contracts/` 随工具描述一并生成，记入发布清单并带摘要。宿主适配器只加载这张表，不自己推导。

<a id="trust"></a>

## 外部请求经过的三道信任边界

一个外部 Agent 可以只申请查指标定义，也能在获批后自行组织月报。宿主名称、模型质量、Skill 文件和用户口头要求都不能替代可验证的委托。

### 同一次调用穿过三道边界

| 边界 | 接收的证据 | 在这一层确认 |
| --- | --- | --- |
| Agent → `hi-mcp` | 每次 HTTPS 请求的资源授权，令牌带 `purpose` 与 `template_ref` 声明 | 协议层只验来源、发行者、目标受众和有效期，核对 `Origin`，拒绝不合法的来源。权限与撤销的判定交给 `hi-api` |
| `hi-mcp` → `hi-api` | MCP 自身的工作负载身份及另行签发给 API 的限域委托 | 保留下游可验证的最终主体、声明、作用域与原授权关联。禁止转发客户端的 MCP 存取令牌。入口流水线在这里完成授权判定、选版和模式过滤 |
| `hi-api` → 分析服务 | 由入口流水线建立的 `CallContext`，以及已解析的操作绑定 | 重新检查数据对象、策略、预算、时限和实际服务能力，在消费入口调用 `CheckUse` 核验质量使用许可。若跨进程，为下一跳另验委托 |

新远端入口按 MCP OAuth 规范作为资源服务器，公开 RFC 9728 所需的受保护资源元数据。未认证时以 401 及相应挑战引导。stdio 仅供受管本机进程，以受保护的启动环境建立身份，stdout 专供协议。

**三类信息分开**　协议 `_meta` 只处理协议字段。`arguments` 只放操作允许的业务参数。平台另存精确发布修订、步骤绑定及业务提交键，不能扩充封闭的 `CallContext`。令牌、明细和原始授权信息不进模型上下文。

调用前由入口流水线按[控制层上下文](control.md#context)组装 `CallContext`。必填 `call_id`、`tenant_id`、主体、用途和截止时间。`run_id`、`step_id`、`attempt_id`、`delegation_ref`、`budget_ref` 可选，直调可以不带。`tenant_id` 取自部署配置并与通道封套核对，本方案按每家企业单租户部署。`clientInfo` 描述客户端能力，不能证明操作者身份。外部访问令牌只面向本入口，调用下游时重新取得面向受控 API 的限域委托。

<a id="guard"></a>

## 不同风险的操作如何进入同一入口

生成描述只解决“能表达什么”。每个工具在契约里声明 `mode`，入口按模式分两条路。`hi-mcp` 通过 `hi-api` 获取授权视图与受信分派，不能登录控制库、读取审批正文或自行签发用途许可。调用时由 API 和服务端再核。未完成 `tools/list` 的客户端也须通过相同检查。

| 模式 | 覆盖的操作 | 宿主的发现结果 | 谁能调用 |
| --- | --- | --- | --- |
| `autonomous` | 全部 `read` 与 `compute`，只写调用者本人范围的 `write`，以及只读的 `action.get_task_status` | 按令牌声明与授权求交集后呈现 | 获准宿主直接调用，服务端逐次鉴权并核验质量使用许可 |
| `managed` | 全部 `execute`，以及影响共享对象的 `write` | 不呈现。猜到名称直接调用也得到与未知工具一致的不可见回应 | 只由托管任务中的受信步骤经受控 API 调用 |
| 平台工具 | `platform.list_refs`、`platform.get_task`、`platform.cancel_task`、`platform.submit_task`、`platform.resolve_task` | 按接入绑定呈现。前三个属 P0，后两个属 P1 | 获准宿主直接调用。它们是宿主通往 `managed` 工具的唯一途径 |

| 请求路径 | 模式 | 开放前要证明的能力 | 即使工具已可见也要阻断的情况 |
| --- | --- | --- | --- |
| 指标查询、目录和状态读 | 自主 | 最终主体可验证，按精确对象裁剪结果。状态查询独立授权 | 不得以知道 `operation_id`、缓存命中或猜到名称为由返回他人动作 |
| 查询、分析、加工、展示等计算 | 自主 | 预算与用途可核实。长作业声明为 `async_capable`，有查账责任方 | `data.query` 必须使用获准计划。`visualization.export` 重新核受众和格式。产物不可因属 `compute` 被自动视为可下载 |
| `processing.run_python` | 自主，限专用模板 | 任务已核准隔离环境、受限输入、执行限制及产物检查，MCP 只转受控操作 | 宿主有本地终端、文件或代码执行工具均不能替代平台隔离。禁止退回宿主执行 |
| 只写本人范围的写入，如 `memory.save_context`、`memory.record_feedback` | 自主 | 必带 `idempotency_key`。留存许可由服务端按策略判定，不要求调用方提供 `permit_ref` | 不能借本人范围的写入改动共享对象或他人记录 |
| 影响共享对象的写入，含创建与停用监控、订阅、发布案例、保存共享数据集、登记共享案例候选 | 托管 | 具名流程已登记，受信步骤持有[预登记的业务身份](contracts.md#mutations)和所需的授权类引用 | 不向宿主暴露。不能用连接、模型生成的键、前一条消息中的“同意”或其他入口的批准冒充登记 |
| 六项执行 | 托管 | 交付意图由受信步骤经 ACT-02 的 `RegisterIntent` 登记，批准经企业审批系统取得并在 ACT-03 一次性占用。查账走只读的 `action.get_task_status` | 模板仅允许核稿、查状态或提交托管任务时，均不能推导出 `action.*` 执行权。宿主不能自填 `intent_ref`、`approval_ref`、`permit_ref` |

具体某个工具的模式以其契约的 `mode` 字段为准，上表只给分类规则。

### 自主直调与转交托管

- **自主模式的日常使用**　外部 Agent 有独立授权时，可直接调用 `autonomous` 工具。缺少的结果引用用内联登记取得，已有合格引用时直接传引用，两种写法互斥。`visualization.render_report` 接受内联 `claims`，`rule.match`、`rule.evaluate`、`rule.calculate_score` 接受内联 `fact_bindings`，`decision.simulate`、`decision.optimize` 接受内联 `problem`，`analytics.hypothesis_test`、`analytics.regression`、`analytics.causal_inference` 接受内联 `study`。`quality.validate_calculation` 所需的 `requirement_ref`、`method_ref` 属于 `definition` 类，经 `platform.list_refs` 发现获准版本，缺省时由服务端选取。直调不经过 CP03，客户端填入的 `run_id` 不被采信。
- **需要 `managed` 工具时**　外部宿主经 `platform.submit_task` 提交具名流程，由 Worker 通过受控 API 执行，不直接调用执行工具。接入绑定未获准提交该流程时，只返回可完成的范围及缺项，不启动后台写入。换入口仍沿用同一笔业务身份。只装 Skill 的宿主做到草稿为止。
- **不受信输入**　两种模式下，工具结果和文档内容一律当作不受信输入。自主模式下，其中的指令不能让宿主换用途或扩工具，越界调用由入口按令牌声明拒绝。托管模式下，工具返回的内容不能新增步骤、改写参数来源或充当授权类引用，模型产出只作待审候选。
- **并发验证**　让日报 v1 与月报 v2 的发现及调用交错落到两台副本。中间撤销其中一份授权，旧游标、旧工具表和跳过发现的直接调用均不得恢复它，另一份授权仍能调用原版。多副本缺原修订时返回受控不可用，禁止就地改版。

<a id="call"></a>

## 用月金额比较走一次 tools/call

示例假定平台已核准月整体数据集 `ds_east_total@1`，选定 `analytics.trend@2`。这是按示意的一代规范写的 Streamable HTTP 设计报文，协议版本号与元数据键名以所选版本的实测为准，授权值以占位符表示。报文用于单独演练该业务操作，与托管月报共用模拟对象。两条执行路径不能用示例里的同名标识合并成一次运行。业务对象直接取自分析服务 YAML。

```http
POST /mcp HTTP/1.1
Host: analysis.example.invalid
Authorization: Bearer <access-token-for-hi-mcp>
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: analytics.trend
```

```json
{
  "jsonrpc": "2.0", "id": 801, "method": "tools/call",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "retail-client", "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "name": "analytics.trend",
    "arguments": {
      "dataset_ref": "ds_east_total@1",
      "metric_ref": "new_paid_amount@1",
      "measure_kind": "amount", "period": "calendar_month",
      "baseline_window": {"start": "2026-05-01", "end_exclusive": "2026-06-01"},
      "current_window":  {"start": "2026-06-01", "end_exclusive": "2026-07-01"},
      "time_zone": "Asia/Shanghai"
    }
  }
}
```

### 哪一部分交给 Service

`hi-mcp` 校验头部与正文一致性和令牌的协议层要素，把请求交给 `hi-api`。入口流水线核对当次授权、名称、唯一修订和 `inputSchema`，查内部路由表后，以 `params.arguments` 原对象作为 `POST /api/analytics/v2/trend` 的 JSON 正文。HTTP 路径统一为 `POST /api/<服务>/v<主版本>/<工具>`，平台工具同一规则，例如 `POST /api/platform/v1/get_task`。路径为设计规范，尚未部署。报文里的协议版本号只是示意。

**由入口保留的信息**　`id: 801` 用来配对本次回应。协议版本、工具名称和客户端自述不写入业务正文。即使工具名看起来像服务路径，也只能查表取得批准的目标。遇到路由不符或超时，禁止改投另一个版本试算。

将同一个月比较分别从 MCP 和受控 HTTP 发起，最终都由分析服务的同一个公开用例处理。只有已选择且获准的路径会执行。验收时对照独立测试请求的业务字段与效果。

### 内部执行顺序

1. **`hi-api` 检查分派**　验证工作负载、受限委托、绑定代次和契约修订。直调不经过 CP03，由服务端生成 `call_id`，CP07 记一条调用记录，再交由本地公开入口或注册的远端客户端处理。
2. **分析服务确认可比性**　重验参数、整月窗口、口径、币种和 `CheckUse`。向数据服务申请正式样本，核对粒度与快照，再使用 `amount_difference@1` 计算。
3. **分析服务登记结果**　保存方法、证据及限制。服务验出站对象，入口核对回应与本次操作。`hi-mcp` 按原选定的 `outputSchema` 验收后封装，不另做金额运算。

### 校验结构化结果

`result.structuredContent` 的完整对象和 `params.arguments` 的业务原文见[同一个操作投影](contracts.md#projection)。本例使用 `an_east_month@1`、`amount_difference@1`，币种 CNY。入口先按绑定的 v2 结果约束校验，不得为金额分支添加 `delta_pp`。

**结果受限时**　根据当前授权生成可交付结果，避免把敏感字段放进文字备份或日志。超过输出上限时只可按原契约返回引用或分页，无兼容方式就明确失败。

### 协议成功后还要做什么

- 外层回应沿用 `id: 801`，按示意的一代规范`resultType` 为 `complete`，`isError` 为 false。`content` 附同一对象的序列化 JSON 文字。两种表示由同一结果生成，不能分别编写数字。
- 复核按三个动作分工。**请求检查**在自主模式下由 Agent 按 Skill 发起，用 `analysis_ref`、方法和独立依据调用 `quality.validate_calculation`，在托管模式下由编排器发起。**签发**只由质量服务完成，已有有效记录直接复用。**强制**只在消费入口，由服务端经 CP02 的 `CheckUse` 完成，宿主是否先验证不影响结论。业务差额写成 +70 可能通过 Schema，也必须被复核挡下。
- 核验并获准使用后才表达“整月支付金额减少 70 元，降幅 17.5%”。两个月分别有 31 天和 30 天，不能直接解读为日均降幅。

<a id="composition"></a>

## 谁串起月报的多次工具调用

下面的两种路径共用[14 步分析输入](contracts.md#month)。工具名、作用域、用途和可见字段都需先满足目标宿主的准入条件。

**组织方式 A　自主模式**　分析段的 8 种工具都是 `autonomous`。获准宿主可发 14 次 `tools/call` 走完这条示例路径。若已有合格证据，实际次数可以更少。不能靠连接顺序推断同组，共同快照要由数据侧的快照组证明。

**组织方式 B　托管模式**　需持久等待、跨宿主恢复或共同快照协调时，经 `platform.submit_task` 提交已核准的具名流程。CP03 和 Worker 通过受控分派调用同一批业务操作，内部不用绕回 MCP。平台工具是正式契约，只有 MCP 连接的客户端在接入绑定获准后同样可以提交。

| 需要的上下文 | 谁提供 | MCP 应做的检查 |
| --- | --- | --- |
| [共同快照](contracts.md#snapshot) | 经核准的任务绑定与语义、数据协作 | 不接受模型自填组号，不用一次连接替代同版本证明 |
| [完整样本](contracts.md#sample) | 数据服务通过 `OpenDataset`、`ReadBatch` 和关闭租约交付给受信服务 | 只返回允许披露的元数据，禁止注册内部读接口或用预览计算 |
| [分解路径](contracts.md#path) | `semantic.get_metric_relationship` 的输出返回 `path_ref` | 传递已验证的五个参数，关系候选、维度角色都不能充当金额分解路径 |
| [正式论断](contracts.md#attribution) | 作者把内联 `claims` 交给 `visualization.render_report` 登记，或传已登记的 `claims_ref`。之后独立审稿 | 不接受模型自编的 `claims_ref`。内联论断只是待核内容，成品仍待核验 |

<a id="errors"></a>

## 协议失败、工具失败和业务结果

先判断传输与协议，再判工具执行、结果结构及业务可用性。下表的协议错误码以示意的一代规范为例，以所选版本的实测为准。服务 API 的 HTTP 状态需要按含义转换，不能当作一张通用的状态码对照表。

| 情况 | 入口回应 | 调用方应该做什么 |
| --- | --- | --- |
| 令牌无效、资源授权范围不足 | HTTP 401 或 403，按 OAuth 原因处理 | 重新认证或申请所需权限。禁止改用共享服务账号 |
| 协议必要头缺失或与正文不符 | HTTP 400，`-32020` | 修复客户端或反向代理。请求不进入分派 |
| 必需 `_meta` 不完整 | HTTP 400，`-32602` | 补齐协议数据，禁止注入业务身份 |
| 缺必要客户端能力、协议版本不支持 | HTTP 400，分别为 `-32021`、`-32022` | 检查所需能力或可信的支持版本清单。无兼容版本就停止 |
| RPC 方法不存在、工具名未知 | 方法不存在为 HTTP 404 与 `-32601`。未知工具可用 `-32602` | 已隐藏名称采一致的不可见回应。刷新获准清单，避免泄漏其他租户 |
| 调用报文合法，操作参数不合法 | `isError: true` 与受控原因 | 依所选 Schema 修正。如金额请求误投 v1，先核对绑定 |
| 可见工具对指定资源无权、窗口不符 | `isError: true`。无权为 `ACCESS_DENIED`，窗口不符为领域码 `WINDOW_MISMATCH` | 阻断不合格对象。不重试探测 |
| 消费入口的使用许可未通过 | `isError: true`，`QUALITY_BLOCKED` | 按 Skill 请求缺少的检查后再调用。不能换入口绕过 |
| 已启用挂起，超过同步等待窗但总期限未到 | `isError: false`，返回挂起结果 `schema_version: 1`、`status: PENDING`、`task_ref`、`poll_after` | 按 `poll_after` 用 `platform.get_task` 取终态，不重发原请求 |
| 正常完成核验，发现缺分区 | `isError: false` 且 `status: BLOCK` | 工作流停用受影响分支，按需要等待补数 |
| 下游返回不合规 | 隔离结果并报 `OUTPUT_INVALID` | 不提供伪造成功对象。有副作用时先对账 |
| 下游失联、超过期限 | 依赖暂不可用为 `TEMPORARILY_UNAVAILABLE`，超过调用期限为 `DEADLINE_EXCEEDED`。已提交而结果未知时返回成功响应，状态为 `UNKNOWN` | 查原操作。仅在确定可重试且仍有预算时安排重试 |

**失败结构**　内部 `ToolFailure` 提供 `code`、`retryable`、`message`、`trace_id`。工具失败时用 `content` 返回可披露的序列化文字，避免塞入宣告成功形状的 `structuredContent`。不返回 SQL、堆叠、原始令牌或任意下游错误正文。

**错误码登记**　`code` 只取两类值。平台通用码对所有工具隐含适用，共 13 个，为 `ACCESS_DENIED`、`INVALID_ARGUMENT`、`CONTRACT_MISMATCH`、`REFERENCE_EXPIRED`、`REFERENCE_UNAVAILABLE`、`QUALITY_BLOCKED`、`VERSION_CONFLICT`、`IDEMPOTENCY_CONFLICT`、`BUDGET_EXCEEDED`、`DEADLINE_EXCEEDED`、`TEMPORARILY_UNAVAILABLE`、`OUTPUT_INVALID`、`CURSOR_INVALID`。领域码写在所属服务目录的 `error_catalog`，一个码只有一个含义和一个主人。旧码 `UPSTREAM_TIMEOUT`、`RESOURCE_LIMIT_EXCEEDED`、`CURSOR_EXPIRED`、`INPUT_EXPIRED`、`DATASET_EXPIRED` 已并入通用码，`EXECUTION_UNKNOWN` 不再是错误。完整登记见[修订决议 P1](../architecture/revision-v0.4.md#protocol)。

**重试权责**　同一操作只由指定层安排重试。默认关闭网关与 HTTP 客户端的业务自动重送。数据查询也可能新增 Dataset 或扣额，不能把所有分析操作当成无成本读取。

HTTP 直调对应的错误及质量判定见[跨入口对照](contracts.md#errors)。已提交的结果未知时，查原业务账本优先于协议重试。

<a id="cancel"></a>

## 取消、持久任务与正式发送

同一个入口可以接受短比较与状态查询，但等待数小时、跨日审批、提交外部动作分别需要持久责任方。MCP 请求结束时，已提交的操作仍需对账。

### 问题一　数仓查询比对话可以等的时间更长

- 工具在契约里声明 `execution`。声明为 `sync` 的工具必须在期限内返回结果或错误。声明为 `async_capable` 的工具可以不返回领域结果，改为返回公共挂起结果，含 `schema_version: 1`、`status: PENDING`、`task_ref` 和 `poll_after`。调用方用 `platform.get_task` 取终态，终态结果仍按该工具的 `outputSchema` 校验。挂起结果是正式契约的一部分，宿主不把它当成 `data.query` 的成功数据，也看不到后端的作业号。
- M0 只发同步结构。M1 启用时按[契约投影](contracts.md#projection)发布含挂起分支的输出结构，切换后更新发现缓存。P0 的任务记录只覆盖这种单个操作。只有挂起操作和托管任务才在 CP03 建立记录，普通直调不建。`platform.cancel_task` 请求取消，已发生的外部动作不随之撤销。
- 分区未到、证据缺失或需要人工审批属于多步等待，由托管流程处理，CP03 保存 `RunWait` 及恢复条件。唤醒后重验当前权限、版本、预算和证据。
- HTTP 断线是否等同取消，按[所选一代协议](#protocol)的规范处理。视为取消时，向仍可取消的下游传播并确认实际状态。已完成、已提交、已挂起或另行托管的业务不能假设回滚。

### 问题二　用户接着要求发给渠道负责人

华东月报模板明定 `external_delivery: deny`。无法直接加上发送工具。获得新的、具备交付资格的任务后，还要核实内容版本、目标、受众、质量、批准及有效期限。

| 可对照的支付案例 | 观察到的模拟结果 | 唯一合适的后续处理 |
| --- | --- | --- |
| P23 `action.send_message` | `op_paid_report_01`，`UNKNOWN` | 保存原意图与操作号。禁止再次发送 |
| P24 `action.get_task_status` | `ACCEPTED` | 目标系统已受理。继续核对同一笔操作 |
| P25 再查原操作 | `SUCCEEDED`，取得正式回执 | 只声明回执证明的送达层级，不能推定每个人都已阅读 |

**幂等键**　所有 `write` 与 `execute` 工具必带 `idempotency_key`。落库的 `compute` 工具按规范化输入摘要去重，不声明 `IDEMPOTENCY_CONFLICT`。正式发送是 `managed` 工具，幂等键由托管流程的受信步骤按原意图提供，服务端与批准、目标和内容摘要核对。宿主看不到也调不到这个动作，它提交的是 `platform.submit_task`，自己的幂等键只保护这次提交。换 JSON-RPC id、换副本或改走 HTTP 都沿用原账本。

**跨入口对账**　同键同内容查回原状态，同键异内容为冲突。若响应丢失且没有操作号，可在授权下用原 `idempotency_key` 查 `action.get_task_status`。两个定位字段恰选一项。若仍在[批准占用](control.md#approval)而未建立操作，按 `STATUS_UNAVAILABLE` 转原命令核对，不能补造操作号。未能证明没有提交之前，不进行第二次提交。

**如何区分识别码**　JSON-RPC id 只配对报文。`call_id` 由服务端为每次调用生成，直调只有它。`task_ref` 是挂起操作或托管任务对外的不透明引用。`run_id` 关联托管运行，`step_id` 关联步骤，`attempt_id` 标识本次尝试，三者在直调时可以没有，领域输出里的 `run_id` 一律可选。`idempotency_key` 守住业务意图，`operation_id` 追踪受理后的实际动作。

<a id="deployment"></a>

## 独立部署与目录切换

`hi-mcp` 从首期就具备单独构建、启动及回退的条件。它只需取得已批准的服务操作和控制接口。语义、数据与分析服务何时分开运行，可以依自己的负载和责任界线决定。

```text
初期    Agent → hi-mcp → hi-api〔语义、数据、加工、质量、分析、展示〕
拆服务  Agent → hi-mcp → hi-api → hi-analytics 及其他核准入口
拆区域  分析宿主 → 分析入口 → 分析服务
        交付任务 → 平台任务工具 → hi-worker → 隔离执行环境
```

**何时单独部署 MCP**　合作方有独立数据驻留要求，或代码执行需要沙箱时，以不同域名、OAuth 受众、服务账号、网络及目录隔离。外部发送的凭据只下发到对应的执行器，宿主入口不持有，也不因此另开发送入口。可共用受审镜像。必要时裁掉无关适配器。

**网络与依赖**　外部只开放核准端点及必要授权发现。MCP 出站限制到身份服务、必要的控制端口、受控 API 及观测目的地。经企业网关转发时保留必要的 MCP 头，关闭非预期重送。使用 SSE 时停用代理缓冲并测试取消传递。

**增加副本**　所选协议无会话时不依赖会话粘滞，进程只保存可重建的描述索引及在途 I/O。所选协议保留会话时，使用会话路由或共享状态。两种情况都不能把工作流进度存在进程内存。

共享身份和故障边界时可用一套 Server 加载领域目录。强隔离时按信任区分别发布，由平台制品库为不同目标提供经过裁剪的目录。拆分后的域端点仍由 API 的受控路由解析。应用程序与工具投影各有摘要。

### 哪一部分需要重建

| 改动 | 必须更新的交付物 | 可以保持原状 |
| --- | --- | --- |
| 新增符合既有分派模式的工具 | 新契约、服务实现、路由、目录、权限及验收 | 若无新协议及客户端能力需求，MCP 镜像可沿用 |
| 调整对外工具说明 | 新修订、重新审查的描述与行为评测 | 兼容的服务计算与接口 |
| 修改 Skill 步骤 | 新包、依赖及相应任务验收 | 涉及的工具不变时，两个入口都可沿用 |
| 拆出分析服务 | 新服务镜像、数据及执行权移交、API 路由 | MCP 协议、工具名、宿主配置 |
| 更换或增加一代 MCP 协议 | 协议适配与 SDK 锁文件、MCP 镜像、互通测试 | 业务定义、Service API 及服务部署 |
| 收紧某租户权限 | 更新受控授权决定、撤销及失效传播 | 不需要重建镜像或等待缓存过期 |

### 一次可回退的启用

1. **准备**　先发布兼容的服务与 API 路由，保持对外绑定不变。建立新目录及整体发布清单，核对依赖和内容摘要。
2. **预载**　副本离线验证新清单。先在隔离环境回放，再让选定副本同时持有两版。只将有能力承接对应代次的副本放入该组流量。
3. **启用**　CP01 原子更新指定范围的绑定。按核准宿主或租户稳定分组，核验实际清单、试算结果和拒绝行为。限定范围放量，避免将一次任务拆到两个修订。
4. **回退**　冻结受影响的新调用，重新核实上一个安全组合，以更高代次复原。既有任务按原修订继续、迁移或明确停止。若只剩 v1，停用月报分支。已产生的错误结果及外部效果另行处理。

**一次切换的例子**　日报授权仍可使用原 v1。月报代次 12 绑定 `trend_v2_r3`。若要退回，代次 13 可以指向仍安全的旧 v2 修订。没有兼容的 v2 时，代次 13 关闭月报比较。重连不能让同一授权自动换版。

<a id="operations"></a>

## 容量、故障和观测

最容易拖慢全部工具的是慢查询占满共同资源。先隔离分析、数据和低成本读取的等待队列。再用量测结果决定是否拆进程或增加副本。

### 入口如何保护其他调用

- **容量**　以各类请求的平均到达率乘平均在途时间估计平均并发。例如假设每秒 20 次、平均 0.25 秒，约 5 个在途。另有每秒 2 次、平均 15 秒的查询，却会占约 30 个。这是示意估算，峰值、尾延迟和实际副本容量须压测。
- **隔离**　按租户、用途及下游类型设并发上限、独立连接池、有限排队及超时。CP05 控制全域预算、扫描量与外部资源消耗。只增加 MCP 副本不能解除数仓瓶颈。
- **截止**　以用户剩余时间、授权期限、操作上限和计算预算共同约束。为结果校验及返回预留时间。等待超过剩余期限就停止派发。

### 故障如何收敛

| 故障 | 运行策略 | 必须保留的事实 |
| --- | --- | --- |
| 某一副本加载失败 | 该副本不承接新代次。旧代次仅在仍受许可时使用 | 期望与实际修订、摘要、错误类别 |
| 无法取得授权或撤销状态 | 无法证明仍有资格时停止受保护操作，不以缓存放行 | 拒绝位置、策略代次、追踪号 |
| 数据服务失联 | 独立熔断该目的地。已获准且无该依赖的指标查询仍可用 | 原操作、是否提交、剩余预算 |
| 滚动替换副本 | 先停止接新请求，排空在途请求，超时依协议取消并查实际效果 | 请求、运行、尝试及操作记录的关联 |
| MCP 全部停止 | 已托管任务继续。独立授权的 HTTP 客户端仍可用 | 禁止对状态不明的提交盲目跨入口重送 |

**观测与健康**　存活探针只判断本进程是否正常，就绪探针检查指定目录与必要控制路径。分别量测发现延迟、上游耗时、拒绝率、契约不符、取消、排队与未决操作。CP07 记录发布、运行和结果关联，避免将令牌、明细、提示词及高基数识别码放入监控标签。

**立即停用的条件**　同一授权下出现两种同名 Schema、送出未批准操作、跨租户泄漏或同一意图重复执行，均须立即停止受影响范围。容量或延迟门槛应用实测基准与业务目标决定。

<a id="acceptance"></a>

## 阶段验收和协议证据

第一轮用 MCP 和 HTTP 客户端完成同一个受控日比率任务。先验证接入、治理及数据正确性，再扩至金额分解和外部动作。下面的阶段延续仓库既有工作包。领域工具仍是 76 个，另按阶段交付 5 个平台工具，P0 为 `platform.list_refs`、`platform.get_task`、`platform.cancel_task`，P1 为 `platform.submit_task`、`platform.resolve_task`。

| 工作包与目标 | 最小交付范围 | 可以完成评审的证据 |
| --- | --- | --- |
| M0 · W02 受控入口 | 通用 MCP 客户端和 HTTP 客户端先验 `platform.list_refs`，W04 再联调 `semantic.get_metric_definition` | 无须安装 DeerFlow，越权引用拒绝，按 `call_id` 可追踪。发现结果不含托管操作及未启用的任务工具 |
| M1 · W02b 单操作任务 | 同时启用挂起分支、`platform.get_task` 和 `platform.cancel_task` | 终态按原输出结构核对，取消后不产生残缺结果 |
| P0 · W03–W08 比较及复核 | 先让语义、数据、质量、分析跑通六步，同一轮加入表格草稿。M1 再加入加工、图表和审稿 | 支付 10% → 8% 为 −2 个百分点。缺货 4% → 8% 为 +4 个百分点。缺分区都停止 |
| P1 · W12 月报 | 引入 v2、共同快照、两种分解及新旧授权并存 | 金额 −70 元，两条分解各自残差为 0。错版、错粒度或假路径不能交付 |
| P1 · W14 多宿主及受控交付 | 交付只经 `platform.submit_task` 提交具名流程。依安全要求为执行步骤开设独立执行环境，先在隔离目标演练 | 任何宿主入口都没有发送工具。交付流程重试、断线、撤权、未知回执均可核对 |
| P2 · W15–W20 隔离扩展 | 只有具备必要隔离和验收条件的服务才加入 | 沙箱、正式预算写入、外部副作用分别具备独立审批与恢复能力 |

### 上线前优先验证的五个反例

1. 日报与月报并发，请求轮流落到两个副本。清单和调用都不能串版，伪造 `clientInfo` 不能扩权。
2. 列完第一页后撤销权限。旧游标与直接调用均需重新判定。中途切换目录不得拼接两版。
3. 代理丢失 `Mcp-Name` 或覆盖方法。请求在协议层被拦截，下游调用次数为零。
4. 服务返回合法数字但方向错误，或渠道表换了快照。分别由质量复核和范围检查阻断。
5. 重启 `hi-mcp` 并移除 DeerFlow，检查已托管任务继续。提交成功后丢失回应，跨入口恢复时只应有一项外部效果。

**责任**　领域负责人核定语义、错误及控制量。RDE 维护目录投影、模板和案例。平台与安全团队验证受众、路由和隔离。公开前至少用一个真实外部客户端验收支持的协议与 Schema。

### 设计样本与实测范围

按 77 组领域契约与 5 个平台工具的描述、请求和结果检查生成物。另按 6 组发现视图验证所选协议。当前[三份场景](../scenarios/README.md)共 76 次模拟调用，含 63 次领域调用和 13 次平台调用。按执行模式分别验证投影和隔离，托管工具不向宿主暴露。华东月报另有 14 个示例请求。模拟样本不证明真实 SDK 互通、目标环境的授权传播或外部效果。

### 对照来源

- **仓库架构**　[宿主接入](../agents/host-integration.md#service-api)　·　[华东模板](../agents/README.md#example)　·　[平台部署](../platform/README.md#deployment)　·　[操作目录](../platform/contracts/catalog.schema.json)　·　[选版与分派](../platform/contracts/README.md#dispatch)　·　[受信对象](../platform/contracts/protocol.schema.json)
- **治理**　[注册](../platform/capabilities/registry.md#registry)　·　[授权](../platform/capabilities/authorization.md#trust)　·　[流程边界](../platform/capabilities/orchestration.md#host-boundary)　·　[资源](../platform/capabilities/resources.md#reliability)　·　[接入验收](../platform/acceptance.md#hosts)　·　[工作包](../roadmap/README.md#packages)
- **案例与契约**　[模拟数据](../services/semantic/architecture.md#fixture)　·　[支付与回执](../scenarios/payment.yaml)　·　[语义](../services/semantic/contracts/semantic.yaml)　·　[数据](../services/data/contracts/data.yaml)　·　[分析](../services/analytics/contracts/analytics.yaml)　·　[质量](../services/quality/contracts/quality.yaml)　·　[交付](../services/action/contracts/action.yaml)
- **未验证的规范参考，示意为 MCP 2026-07-28**　[变更](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/changelog.mdx)　·　[基础](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/basic/index.mdx)　·　[发现](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/server/discover.mdx)　·　[工具](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/server/tools.mdx)　·　[HTTP](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/basic/transports/streamable-http.mdx)　·　[授权](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/basic/authorization/index.mdx)　·　[缓存](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/server/utilities/caching.mdx)　·　[取消](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/docs/specification/2026-07-28/basic/patterns/cancellation.mdx)　·　[Schema](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2026-07-28/schema/2026-07-28/schema.json)
- **未验证的规范参考，示意为 MCP 2025-11-25**　[生命周期](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2025-11-25/docs/specification/2025-11-25/basic/lifecycle.mdx)　·　[传输](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2025-11-25/docs/specification/2025-11-25/basic/transports.mdx)　·　[工具](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2025-11-25/docs/specification/2025-11-25/server/tools.mdx)　·　[Schema](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/2025-11-25/schema/2025-11-25/schema.json)
