# Hi-Services 研发共同指引

Claude Code 和 Codex 共用本文件。仓库设计文档使用简体中文。先看[实施审阅单](docs/implementation/README.md)，再按任务选择相关设计，避免把整个文档库复制进上下文。

## 当前阶段

仓库处于方案审阅阶段。用户要求先审阅文档，再实施项目代码。当前可以维护设计、契约说明、示例及研发指引，开展只读或仓库外的离线核验。工程初始化、契约迁移、依赖安装、应用、测试程序、CI 和部署配置留待获准开工。开工依据与需求校准见 [W00](docs/implementation/README.md#w00)。阶段变化后同步更新本段和可用命令。

## 接到任务时

1. 先用 `git status --short --branch` 和 `git rev-parse HEAD` 核对工作目录、分支和基准。保留既有修改，交接时带上未提交差异和新增文件。按当次任务确认提交、推送和目标分支。
2. 找出[工作包和验收结果](docs/implementation/mvp.md#tasks)、[模块归属](docs/roadmap/traceability.md#module-map)及对应的服务能力页。按[交接卡](docs/implementation/collaboration.md#handoff)确认可写范围、独立答案、拒绝例、主写方和复核方。
3. 同一修改点只指定一个写入方。并行工作使用隔离副本。复核方先据原任务确定预期，再验证同一候选。没有实际使用另一工具时，如实记录复核状态。

## 按变化选资料

| 涉及内容 | 先读 |
| --- | --- |
| 技术栈、目录、依赖、部署 | [技术决策](docs/implementation/technology.md) · [工程总览](docs/engineering/README.md#dependencies) |
| 操作字段、引用、版本、错误 | [统一契约](docs/engineering/contracts.md#source) · [平台协议](docs/platform/contracts/README.md) · 对应服务的契约目录 |
| 服务交接、身份、质量与状态 | [服务分层](docs/engineering/service.md#layers) · [Control](docs/engineering/control.md#context) · [主责裁决](docs/architecture/revision-v0.4.md#owners) |
| 工具、方法和宿主 | [MCP](docs/engineering/mcp.md) · [Skill 依赖](docs/engineering/skills.md#dependencies) · [DeerFlow](docs/engineering/deerflow.md) · [工作流](docs/engineering/workflow.md) |
| 示例与交付 | [示例场景](docs/scenarios/README.md) · [领域包边界](docs/delivery/README.md#extension) · [验收用例](docs/roadmap/acceptance.md) |

## 守住产品边界

- 当前契约来源为 `docs/services/<domain>/contracts/*.yaml` 与 `docs/platform/contracts/`。按[一次性移交](docs/engineering/contracts.md#layout)切换后只维护新来源。API、MCP 和测试投影共用定义，Skill 引用已发布能力。
- 领域服务拥有数据、计算和写入。MCP 只适配协议，CP02 在消费入口强制授权与质量许可。托管操作不向宿主开放。DeerFlow 可替换，Claude Code 与 Codex 不成为产品运行依赖。
- 行业定义留在示例领域包。只使用允许的脱敏需求、合成数据和隔离身份。企业内容、密钥与生产凭据不进入产品仓库、开发提示或检查记录。
- 修改公开行为时，联查提供方、消费方、版本、样本、故障路径、追踪表和回退方式。只改本任务需要的部分，不为通过检查而改掉独立答案或绕过失败条件。

## 检查和交回

当前可执行 `git diff --check`、`git diff --cached --check` 与 `git status --short --untracked-files=all`。前两项不覆盖未跟踪文件，新增 Markdown 另查格式、相对链接、锚点和示例。变更契约或样本时按[设计核验范围](docs/roadmap/verification.md#preflight)复验并记录实际结果。

[自动化验收设计](docs/implementation/checks.md)描述后续检查，当前没有仓库级自动化入口。交接时报告改动范围、实际运行过的检查、失败或待验证项、候选版本及回退方式。区分文档检查、模拟回放、运行实测与人工批准。
