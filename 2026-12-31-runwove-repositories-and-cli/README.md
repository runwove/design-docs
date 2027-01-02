# Runwove 开源与闭源仓库、包职责和 CLI

2026-12-31 · 已确认的产品边界与命令规划 · 实施前

[返回平台设计总览](../2026-12-31-runwove-platform-design/README.md) · [工程工具链与 npm 发布](../2027-01-01-runwove-toolchain/README.md)

当前执行顺序见[本地优先架构](../2026-12-31-runwove-host-first/README.md)。Host 为 P0，Pipeline 为 P1，Hybrid 为 P2。独立的 `runwove/skills` 提供统一会话入口。云端调度和设备 Connector 延后。

**Runwove Local 可以独立使用。** 用户在工作台中通过 Skill 调用本地 CLI，无需注册、登录、配对设备或连接 Runwove Cloud。用户主动执行 `connect` 时，才将本机选定的能力提供给云端工作流。

采用开放核心模式。开源库负责定义、执行和调试工作流，官方云端先提供注册、订阅、分发与更新，后续按需增加托管、协作和交易服务。这样既能让开发者将工作流嵌入自己的应用，也能让普通用户直接在本地使用。

本次决定取代初版中把云端应用放在主仓库、仅在平台解压工作流包和将本地运行环境留到后续的规划。下列仓库可见性是目标配置，包名和命令是设计约定，不代表已经建库、发布或上线。

## 1. 仓库边界

| GitHub 仓库 | 可见性与结构 | 本地目录 | 交付内容 |
| --- | --- | --- | --- |
| `runwove/runwove` | 公开，Monorepo | `runwove/runwove/` | 开源框架、CLI、Connector、Runwove Local、开发文档和示例 |
| `runwove/skills` | 公开，独立技能仓库 | `runwove/skills/` | 官方 `skills/runwove/SKILL.md`、宿主接入指引与协作约定 |
| `runwove/cloud` | 私有，Monorepo | `runwove/cloud/` | 官方网站、云端运行服务、设备网关、市场和商业系统 |
| `runwove/design-docs` | 私有，普通仓库 | `runwove/ai-docs/design-docs/` | 产品设计、架构决策、协议草案、商业化和阶段验证记录 |

项目组根目录 `runwove/` 仅容纳子目录。两个 Monorepo 各自维护工作区、依赖、构建、测试和版本。设计记录不参与构建。稳定后的公开格式、协议和使用指南随开源仓库发布，使用者无需访问私有文档。

入口技能只使用公开 CLI / MCP 契约，不复制运行时。各作者的写稿、配音等专业技能随工作流包维护。主仓库与技能仓库应能独立更新，接入前检查实际接口能力。

### 依赖方向

- **云端依赖开源包。** Cloud 通过版本化的 `@runwove/*` 公共接口复用引擎、协议和 UI。开源仓库不得导入 `@runwove-cloud/*`，也不能要求开发者拥有私有仓库权限或官方服务密钥。
- **共享行为，分开实现宿主。** 工作流格式、步骤语义和错误定义由开源库维护。本地文件、运行状态与 Cloudflare 持久化分别由两个宿主实现。同一份工作流在能力相同的环境下应通过相同的契约测试。
- **包和应用分开管理。** `runwove` 是公开的 CLI 裸包名，`@runwove/*` 是开源库命名空间。`@runwove-cloud/*` 是闭源工作区内部包名，设为 `private: true`，排除在公开发布任务之外。应用名和目录名不表示要注册同名 npm 包。
- **本地联调可覆盖依赖。** 开发时可以临时链接相邻仓库，正式构建按版本和锁文件安装。公开仓库应能单独克隆、安装、测试、构建和发布。

## 2. 开源仓库 `runwove/runwove`

按职责列出目标模块。目录是建议映射，实际拆包可以随实现进度逐步进行。

| 包或应用 | 建议目录 | 职责 |
| --- | --- | --- |
| `runwove` | `packages/cli` | 提供同名可执行文件，解析参数，启动本地 Web 或分派子命令，统一终端输出和退出状态 |
| `@runwove/core` | `packages/core` | 定义五类资源、步骤、能力契约、资源引用、运行上下文及错误类型，保持宿主无关 |
| `@runwove/schema` | `packages/schema` | 解析 YAML 和 JSON，按 `kind` 检查格式版本、字段类型与引用，生成规范化定义和可定位的错误 |
| `@runwove/runtime` | `packages/runtime` | 先处理会话任务领取、提交、检查点与恢复；再支持步骤编排、子流程、重试和取消 |
| `@runwove/runtime-local` | `packages/runtime-local` | 实现本地运行时，管理包安装和环境预检，保存项目、审批与产物，按契约匹配工具并绑定已授权的 Provider 连接 |
| `@runwove/sdk` | `packages/sdk` | 面向作者和集成开发者提供五类资源的定义与测试接口，例如 `defineWorkflow` |
| `@runwove/protocol` | `packages/protocol` | 定义设备注册、能力上报、调用、回执、取消、重连和版本协商的消息格式 |
| `@runwove/connector` | `packages/connector` | 建立设备连接，校验本地授权，调用允许的能力并回传结果。设备端无需接收整份云端工作流 |
| `@runwove/client` | `packages/client` | 封装平台 HTTP API，包括认证、订阅同步、版本下载与发布，后续支持托管运行和读取状态，供 CLI 和第三方应用调用 |
| `@runwove/ui` | `packages/ui` | 提供通用表单、参数编辑、进度、人工审批和结果展示组件，供本地与云端复用 |
| `@runwove/mcp` | `packages/mcp` | 为已接入 MCP 的工作台提供查找、准备、运行、交回结果和恢复操作。后续将外部 MCP 工具映射为受控能力 |
| `@runwove/provider-openai` | `providers/openai` | 适配 OpenAI 兼容接口，支持配置服务地址、凭据和模型，转换请求与响应 |
| `@runwove/provider-ollama` | `providers/ollama` | 发现和调用用户配置的 Ollama 模型，映射模型特性和结果 |
| `@runwove/provider-anthropic` | `providers/anthropic` | 适配 Anthropic 模型接口，转换消息、工具调用和用量数据 |
| `@runwove/tools` | `packages/tools` | 提供数据转换、模板、Markdown、受限文件与 HTTP 等基础工具，执行时服从宿主授权 |
| `local` | `apps/local` | Runwove Local 的 Web 界面和本地服务，按需提供设置、授权、声明式界面、预览和开发调试，保留辅助管理 |
| `docs` | `apps/docs` | 面向使用者和开发者发布入门教程、工作流规范、CLI、SDK 和协议文档 |
| `examples` | `examples/` | 维护可运行的样例工作流、示例输入和预期结果，用于教学及回归测试 |

资源包与 npm 工程包分别管理。一个内置适配器可以同时提供服务接入和可调用的工具。独立资源按 `runwove.yaml` 的 `kind` 识别，无需按资源类型新增仓库。分工和分期见[五类资源与组合方式](../2027-01-01-runwove-resources/README.md)。

**SDK 和 Client 的选择**：在自己的程序中定义工作流用 SDK，嵌入执行用 Runtime，调用已部署平台的服务用 Client。编写或执行纯本地工作流不要求初始化 Client。

## 3. 闭源仓库 `runwove/cloud`

首期优先完成订阅、注册中心和下载所需的 Web、API、认证、版本与存储。以下是目标模块，设备网关、云端执行和商业化服务按需启用。

| 包或应用 | 建议目录 | 职责 |
| --- | --- | --- |
| `web` | `apps/web` | 官方网站、工作流市场、运行页面、个人工作空间和创作中心 |
| `admin` | `apps/admin` | 运营后台，管理审核、举报、下架、用户支持和审计查询 |
| `api` | `apps/api` | 平台 HTTP 入口，校验身份与参数，调用业务包，向 Client 返回稳定的接口结果 |
| `gateway` | `apps/gateway` | 通过 Durable Objects 管理设备配对、连接、在线状态、能力路由和响应转发，遵循公开协议 |
| `executor` | `apps/executor` | 启动和恢复 Cloudflare Workflows 实例，加载指定工作流版本，组合云端适配器和开源执行引擎 |
| `@runwove-cloud/runtime` | `packages/runtime` | 将引擎的步骤、持久化、等待事件、资源读取和能力调用映射到 Cloudflare 服务 |
| `@runwove-cloud/database` | `packages/database` | 管理 D1 数据模型、迁移、查询和工作空间数据访问边界 |
| `@runwove-cloud/auth` | `packages/auth` | 用户认证、会话、组织成员、设备身份和访问授权 |
| `@runwove-cloud/storage` | `packages/storage` | 管理 R2 资源的上传、访问授权、引用、保留及清理 |
| `@runwove-cloud/registry` | `packages/registry` | 按开放顺序接收五类资源包，校验类型、命名空间和依赖，保存不可变版本、依赖锁与能力索引 |
| `@runwove-cloud/scheduler` | `packages/scheduler` | 管理定时任务、触发去重、并发、配额和任务派发 |
| `@runwove-cloud/marketplace` | `packages/marketplace` | 负责目录展示、搜索、收藏评价、上架、订单和购买后的使用授权 |
| `@runwove-cloud/billing` | `packages/billing` | 管理订阅、套餐权益、资源计量、扣费、退款和作者结算 |
| `@runwove-cloud/analytics` | `packages/analytics` | 汇总运行成功率、耗时、用量、成本和创作者统计，默认不采集输入正文 |
| `@runwove-cloud/ui` | `packages/ui` | 在通用 UI 之上实现市场、组织、订阅、交易和运营专用组件 |

`infrastructure/cloudflare/` 存放云端部署配置和资源绑定。服务密钥由部署环境注入。发布版本由 Registry 管理，市场上架和购买由 Marketplace 管理，费用与分成由 Billing 管理。免费工作流可以通过分享链接直接运行，无需经过交易流程。

## 4. CLI 命令规划

统一入口为 npm 包 `runwove`。下表描述发布后的目标体验，示例使用 `pnpm dlx`。日常协作均应能从 CLI 完成。密钥和付费确认保留在平台内置页面。M1 先验证 CLI 与当前会话协作，M2 增加本地 Web、MCP 与打包发布工具，M3 接通云端注册中心。`connect` 留给后续托管调度。

| 命令 | 行为和可见结果 | 需要连接平台 |
| --- | --- | --- |
| `pnpm dlx runwove` | 打开本机设置，日常会话无需启动 | 否 |
| `runwove setup [--source 技能目录]` | 从稳定 CLI 安装[工作台入口技能](../2026-12-31-runwove-host-first/workbench.md#首次接入工作台)，固定启动脚本位置 | 否，默认校验 CLI 内置的技能快照 |
| `runwove setup --host workbuddy` | 仅安装到 WorkBuddy 用户技能目录。检查、更新该入口时保留此参数 | 否 |
| `runwove setup --check [--json]` | 只读核对所选入口的目录、技能版本和启动路径。未就绪时退出码为 2 | 否 |
| `runwove setup --upgrade` | [更新入口技能](../2026-12-31-runwove-host-first/workbench.md#更新入口技能)或切换到新 CLI 路径，保留原目录备份 | 否 |
| `runwove install builtin:field-notes` | 预览内置主题短文示例，确认后安装。首次试用无需生成模板或寻找 ZIP。从 `0.1.0-beta.4` 起支持 | 否 |
| `pnpm dlx runwove install builtin:video-production` | 预览内置视频示例，确认计划后才安装 | 否 |
| `pnpm dlx runwove view <ID> --project <目录> --json` | 为当前阶段临时打开一个声明式界面，返回交互结果 | 否 |
| `pnpm dlx runwove mcp` | 启动本地 MCP Server，供工作台查找、准备和继续工作流 | 否，订阅同步与下载按需联网 |
| `pnpm dlx runwove connect` | 启动 Connector，显示配对入口，用户授权后上报所选能力并保持连接 | 是，目标设备网关 |
| `pnpm dlx runwove init [目录] [--name 名称] [--author 账号名] [--license 许可]` | 本机生成 `runwove.yaml` 和 `WORKFLOW.md`，保留已有文件。作者和许可分别可选，按作者确认的值写入，无默认值，无需登录 | 否 |
| `pnpm dlx runwove dev [目录]` | 查看阶段指引、输入、预期产物、校验结果与日志，可从选定阶段创建调试项目。加 `--once` 单次检查后退出 | 否 |
| `pnpm dlx runwove install <source>` | 从目录、ZIP 或已授权的注册中心准备资源，安装前核对来源和变更计划 | 仅远程来源需要 |
| `pnpm dlx runwove prepare local:名称@版本` | 预览已安装版本的依赖清单与写入位置，确认后附加 `--allow <planId>`。已就绪直接复用 | 否，准备缺失依赖时访问公共 npm 源 |
| `runwove prune local:<ref> --json` | 预览同版本修复后留下的旧依赖缓存，列出当前环境、已登记项目、候选和跳过项。另行确认永久删除后追加 `--allow <planId>` | 否 |
| `runwove list [查找词] --json` | 列出本机工作流。按标题、名称或名称加版本精确查找，同名候选全部保留 | 否 |
| `runwove inspect local:名称@版本 --json` | 校验所选包的完整摘要，返回工作流标识、清单、阶段和本机已保存的新项目默认值 | 否 |
| `runwove defaults save <字段> --project <目录>` | 预览将该项目中的工作流级普通配置保存为此来源和版本的默认值，确认后附加 `--allow <计划ID>` | 否 |
| `runwove defaults remove <字段> --project <目录>` | 预览移除同一范围的默认值，确认后附加 `--allow <计划ID>` | 否 |
| `pnpm dlx runwove provider add minimax --json` | 临时打开平台连接页，用户在本机填写 Key，保存后只返回状态和连接 ID | 否 |
| `pnpm dlx runwove provider bind <能力别名> <连接ID>` | 带项目、修订和请求 ID 打开独立授权页。授权不发送文稿 | 否 |
| `pnpm dlx runwove provider sample <能力别名> <音频产物ID> --from <文稿ID> --line <行号>` | 带项目、修订和请求 ID 打开[单次确认页](../2027-01-01-runwove-local-web/README.md#项目授权与单次试音)。可用 `--start` 和 `--length` 选择片段 | 否，确认后直连服务商 |
| `pnpm dlx runwove provider reconcile` | 带项目、修订和请求 ID 打开[试音回执核对页](../2027-01-01-runwove-local-web/README.md#试音中断后的核对)，解除等待不重发 | 否 |
| `pnpm dlx runwove provider list` | 查看本机连接、凭据可读状态和授权数量。录入密钥和单次付费试音通过本机 Web 完成 | 否 |
| `pnpm dlx runwove doctor` | 检查工具环境、能力、授权、配置和文件完整性，区分当前阻塞与后续缺项 | 否 |
| `runwove run local:<ref> --new-project 名称 --digest 摘要` | 在本机项目库创建并启动，返回项目路径。使用已核对的完整安装标识与摘要 | 否 |
| `pnpm dlx runwove project create flash-share` | 在自选目录创建项目，首次运行时核对工作流绑定 | 否 |
| `runwove project recent [数量]` | 只读查询本机项目库中有运行的最近项目，默认 5 项，最多 20 项。选定后按项目 ID 复核 | 否 |
| `runwove project list 名称` | 按完整项目名或项目 ID 查找本机记录，核对可用目录 | 否 |
| `runwove project index <目录>` | 重新登记用户指定的单个项目 | 否 |
| `runwove project reindex` | 预览本机项目库缺少的索引记录，确认全部候选后加 `--allow <计划ID>` | 否 |
| `runwove run local:名称@版本 --project 目录 --digest 摘要` | 启动已核对的本机版本。工作台传入完整摘要，内容变化时停止。云端作者在订阅和安装时核对 | 否 |
| `pnpm dlx runwove status` | 查看当前项目、运行、待审产物与阻塞原因 | 否 |
| `runwove resume --project 目录 --revision 修订 --request 请求ID` | 仅恢复已暂停的运行。用 `status --verify` 核对版本并取得最新修订和请求 ID | 否 |
| `pnpm dlx runwove import [工程] [--output 新目录] [--name 名称]` | 预览工程线索和完整草稿。作者确认后附加 `--allow <planId>` 保存 | 否 |
| `pnpm dlx runwove run runwove.yaml` | 执行指定清单，需要会话时返回待接手任务。单文件 Pipeline 也可用 `run workflow.yaml` | 否 |
| `pnpm dlx runwove validate` | 校验当前项目的定义、输入输出、能力声明与本地引用，报告文件和字段，不触发推理 | 否 |
| `pnpm dlx runwove pack <源目录> --check` | [打包前检查](../2026-12-31-runwove-host-first/workflow-spec.md#打包前检查)，返回入包文件、总大小、内容摘要与问题位置 | 否 |
| `pnpm dlx runwove pack <源目录> --output <新ZIP>` | 重新检查独立工作流源目录，生成本地 ZIP。可附加 `--allow <digest>` 绑定已核对的内容 | 否 |
| `runwove login <可信来源> --json` | 自动打开浏览器，在会话展示首行 `pending` 的核对码，等待用户批准和 `connected` 回执 | 是 |
| `runwove whoami` | 向注册中心核对当前来源、账号和角色 | 是 |
| `runwove logout` | 撤销当前工作台连接并清理本机登录记录，保留工作流与项目 | 有有效会话时需要 |
| `runwove publish <源目录>` | 本机核对目标、作者、许可、文件与摘要。确认后附加 `--allow <planId>` 提交审核，返回状态和固定版本链接 | 仅确认时上传 |
| `runwove submissions [分页偏移]` | 查询本人提交的版本、进度、固定链接和已发布版本的分发统计，按 nextOffset 翻页 | 只读联网 |
| `runwove submission <版本链接>` | 查看本人固定版本的审核反馈或已发布版本的订阅数与分发包异常，也接受 cloud:版本ID | 只读联网 |
| `runwove catalog [分页偏移] [--author 账号名] [--match 查找词]` | 查找目录或作者页的已发布版本，返回固定链接、摘要和推荐标记。不会订阅或下载 | 只读联网 |
| `runwove subscribe <版本链接>` | 读取已发布版本，确认后附加 `--allow <planId>` 订阅 | 是 |
| `runwove unsubscribe <版本链接>` | 预览本人固定版本的取消范围，确认后附加 `--allow <planId>`。保留本机安装和项目 | 是 |
| `runwove subscriptions [分页偏移]` | 返回本人可下载的固定版本与下一页偏移 | 是 |
| `runwove subscriptions --match <查找词> [分页偏移]` | 精确查找本人订阅，支持完整标题、包名和名称加版本，翻页时保留条件 | 只读联网 |
| `runwove subscriptions --revoked [分页偏移]` | 仅查本人已下架的订阅，可配合 `--match` 使用 | 只读联网 |
| `runwove unsubscribe cloud:<版本ID> --revoked` | 预览移除已下架订阅记录，确认后附加 `--allow <计划ID>`。保留本地安装和项目 | 是 |
| `runwove updates [分页偏移]` | 只读查询账号订阅的[稳定版更新](../2026-12-31-runwove-platform-design/04-cloudflare.md#稳定版更新)，不上传本机安装列表 | 是 |
| `runwove compare cloud:<原版本ID> cloud:<目标版本ID>` | 只读核对两端摘要、权限、清单与文件变化。基准版本须仍在本账号订阅中 | 是 |
| `runwove restore --project <目录> [--source <原包>]` | 离线检查项目固定的包，缺失时预览卸载副本或指定的本地包。确认后附加 `--allow <planId>` | 否 |
| `runwove restore --project <目录> --registry` | 从原订阅预览缺失包，确认时重新核对并下载。只安装匹配原摘要的包，不改变项目进度 | 缺包时需要 |
| `runwove install <版本链接>` | 复用当前注册中心的固定版本链接。未订阅时不下载，确认安装时保留原链接并追加 `--allow <planId>`。旧 CLI 用下一行命令 | 是 |
| `runwove install cloud:<版本ID>` | 下载已订阅版本并预览，另行确认安装。启动仍用本地标识和完整摘要 | 是 |

[注册中心本地联调](../2026-12-31-runwove-platform-design/04-cloudflare.md#m3-注册中心本地联调)可用源码 CLI 或 npm 预发布版本。`0.1.0-beta.0` 支持分页订阅列表，`0.1.0-beta.1` 支持按名称查找订阅，`0.1.0-beta.2` 支持查找目录和从固定链接安装。`0.1.0-beta.3` 增加 WorkBuddy 入口、入口检查、按项目名新建与接力、产物检查和修复。`0.1.0-beta.4` 增加内置短文示例、最近项目、项目批量补登记和本机工作流默认设置。协议先由 CLI 内部模块实现，稳定后再提取到 `@runwove/client`。提交、订阅和安装分别绑定会话与预览计划，切换账号后需重新确认。Local 按注册中心和作者隔离同名安装。优先使用查找结果的完整 `ref` 代替命令示例中的名称@版本，保留 CLI 的 `local:` 前缀。短标识有歧义时停止并让用户选择。

### 同一份本地状态

官方 Skill 优先调用 CLI，按需复用已有 MCP，本地 Web 使用 Local API。各入口复用运行时的依赖解析、环境诊断、授权、项目、记忆与产物服务。工作台仅能执行终端命令时，CLI 也须覆盖任务领取、回交结果、确认、取消和恢复。返回字段和冲突处理与[工作台协议](../2026-12-31-runwove-host-first/workbench.md)一致，具体参数仍需验证。项目范围见[本地项目、运行与记忆](../2027-01-01-runwove-local/README.md)。

### 作者开发与导入

- `init` 建立工作流源码目录，`project create` 建立使用者的创作项目。安装已经封装的目录或 ZIP 使用 `install`。
- `import` 用于[从已有工程起草工作流](../2026-12-31-runwove-host-first/workflow-spec.md#从已有工程起草工作流)。按已知路径静态提取声明候选，只在原工程之外生成新文件。
- `dev` 直接读取本地源码，修改指引、技能或工具后重新校验再试跑，无需反复打包。工具或权限发生变化时重新检查授权，已安装版本继续保持只读。
- 更新前对比新增或移除的技能、工具、配置、依赖和权限。单独提示网络访问、费用和凭据范围变化，明确哪些项目仍锁定旧版本。

### 使用路径

- **工作台用户**：安装一次 Runwove Skill，在会话点名工作流。Skill 经 CLI 或 MCP 调用 Local。运行本地包无需 `connect`。

- **使用者**在会话中提供普通输入、审阅产物并完成交付。无参数命令用于本机配置，特殊交互由 Skill 按需打开。
- **作者**：用 `init` 从模板创建，或用 `import` 从现有工程起草。补充业务流程后在本地完成调试、校验、试跑和打包。需要分享时再执行 `publish`。发布不自动开启设备连接。
- **云端使用者**：执行 `connect` 后在平台选择工作流和已授权设备。配对只授予选中的能力，不自动上传本地项目、历史记录或模型密钥。

“无需连接平台”指不依赖 Runwove Cloud 账号或服务。首次通过 `pnpm dlx` 获取包、访问远程模型和调用网络工具仍可能需要联网。若要完全离线，需提前准备 CLI、模型、依赖和资源。

自动安装工作台集成的 `install codex`、`install workbuddy`、`agents` 以及早期草案提到的 `test` 命令、其他注册中心的配置参数、非交互输入和退出码细节留待 CLI 规范确定。工作流测试能力可以先由 SDK 和样例提供。

## 5. 本地与云端的执行边界

下表右列仅指后续托管执行。仅同步订阅和下载时，Cloud 不参与步骤执行。

| 任务 | Runwove Local | Runwove Cloud |
| --- | --- | --- |
| 加载工作流 | 本地运行时读取 YAML 或安全展开 ZIP | 注册中心在发布时校验并展开，执行时加载固定版本 |
| 解释步骤 | 开源引擎 + 本地适配器 | 同一开源引擎 + 私有 Cloudflare 适配器 |
| 使用用户模型 | Host 复用当前会话，外部能力按需调用 Provider | 网关向 Connector 发送单次授权请求，设备调用 Provider |
| 运行状态与产物 | 由本地服务管理 | 由工作流实例、D1 和 R2 管理 |
| 身份与权限 | 本机用户控制模型、工具和文件访问范围 | 工作空间授权、设备端再次检查、配额与审计 |

两种导入路径均遵守[文件与代码隔离规则](../2026-12-31-runwove-platform-design/05-trust.md)。`connect` 模式下的 Connector 不负责解压、解析或运行云端工作流包。Local 在用户导入或执行已订阅版本时校验并加载包。两种模式都不默认执行包内任意代码。

## 6. 验证边界

1. 单独克隆公开仓库，在没有私有依赖、云端密钥和平台账户的环境完成安装、测试与构建。
2. 用预装 CLI、本地模型和自包含示例，断开 Runwove Cloud，通过 CLI 导入工作流目录和等价 ZIP，在会话内生成和交付结果。另验本机设置及按需界面。
3. 验证 Host 项目退出会话后可继续。托管执行上线后，用同一份样例与固定模拟模型，在本地及云端运行，比较步骤顺序、审批状态、输出结构和错误码。
4. 设备网关上线后，只执行 `connect` 时，验证云端可派发已授权推理请求，设备不会下载完整工作流包。撤销配对后不再接受新任务。
5. 检查 `pack --check` 和实际 ZIP 的文件与内容摘要一致。用模拟凭据验证阻断和脱敏，人工核对误收录的用户资料。单独验证 npm 发布清单不含私有工作区包。

主仓库及首批四个公开包 `runwove`、`@runwove/schema`、`@runwove/runtime-local`、`@runwove/mcp` 使用 [MIT](https://github.com/runwove/runwove/blob/main/LICENSE)。仓库根与本地 Web 应用保持私有包标记，Web 构建结果随 CLI 分发。其他仓库、商标规则、第三方工作流授权和云端服务条款分别确定。各模块属于目标规划，首期可以按实际需要逐步拆包。
