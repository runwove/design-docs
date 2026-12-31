# Runwove 开源与闭源仓库、包职责和 CLI

2026-12-31 · 已确认的产品边界与命令规划 · 实施前

[返回平台设计总览](../2026-12-31-runwove-platform-design/README.md)

**Runwove Local 可以独立使用。** 用户通过 `pnpm dlx runwove` 启动本地 Web 应用，无需注册、登录、配对设备或连接 Runwove Cloud。用户主动执行 `connect` 时，才将本机选定的能力提供给云端工作流。

采用开放核心模式。开源库负责定义、执行和调试工作流，官方云端复用同一套实现，提供托管、分发、协作和交易服务。这样既能让开发者将工作流嵌入自己的应用，也能让普通用户直接在本地使用。

本次决定取代初版中把云端应用放在主仓库、仅在平台解压工作流包和将本地运行环境留到后续的规划。下列仓库可见性是目标配置，包名和命令是设计约定，不代表已经建库、发布或上线。

## 1. 仓库边界

| GitHub 仓库 | 可见性与结构 | 本地目录 | 交付内容 |
| --- | --- | --- | --- |
| `runwove/runwove` | 公开，Monorepo | `runwove/runwove/` | 开源框架、CLI、Connector、Runwove Local、开发文档和示例 |
| `runwove/cloud` | 私有，Monorepo | `runwove/cloud/` | 官方网站、云端运行服务、设备网关、市场和商业系统 |
| `runwove/design-docs` | 私有，普通仓库 | `runwove/ai-docs/design-docs/` | 产品设计、架构决策、协议草案、商业化和阶段验证记录 |

项目组根目录 `runwove/` 仅容纳子目录。两个 Monorepo 各自维护工作区、依赖、构建、测试和版本。设计记录不参与构建。稳定后的公开格式、协议和使用指南随开源仓库发布，使用者无需访问私有文档。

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
| `@runwove/core` | `packages/core` | 定义工作流、步骤、能力、资源引用、运行上下文及错误类型，保持宿主无关 |
| `@runwove/schema` | `packages/schema` | 解析 YAML 和 JSON，检查格式版本、字段类型与引用，生成规范化定义和可定位的错误 |
| `@runwove/runtime` | `packages/runtime` | 解释工作流，处理步骤顺序、数据传递、子流程、等待、重试和取消，定义宿主适配接口 |
| `@runwove/runtime-local` | `packages/runtime-local` | 实现本地运行时，加载本地包和资源，管理本地状态、审批与产物，调度本机 Provider 和工具 |
| `@runwove/sdk` | `packages/sdk` | 面向作者和集成开发者提供工作流、Skill、工具的定义与测试接口，例如 `defineWorkflow` |
| `@runwove/protocol` | `packages/protocol` | 定义设备注册、能力上报、调用、回执、取消、重连和版本协商的消息格式 |
| `@runwove/connector` | `packages/connector` | 建立设备连接，校验本地授权，调用允许的能力并回传结果。设备端无需接收整份云端工作流 |
| `@runwove/client` | `packages/client` | 封装平台 HTTP API，包括认证、工作流发布与查询、启动运行和读取状态，供 CLI 和第三方应用调用 |
| `@runwove/ui` | `packages/ui` | 提供通用表单、参数编辑、进度、人工审批和结果展示组件，供本地与云端复用 |
| `@runwove/mcp` | `packages/mcp` | 将 MCP 工具映射为受控能力，也支持将选定工作流暴露为 MCP 工具 |
| `@runwove/provider-openai` | `providers/openai` | 适配 OpenAI 兼容接口，支持配置服务地址、凭据和模型，转换请求与响应 |
| `@runwove/provider-ollama` | `providers/ollama` | 发现和调用用户配置的 Ollama 模型，映射模型特性和结果 |
| `@runwove/provider-anthropic` | `providers/anthropic` | 适配 Anthropic 模型接口，转换消息、工具调用和用量数据 |
| `@runwove/tools` | `packages/tools` | 提供数据转换、模板、Markdown、受限文件与 HTTP 等基础工具，执行时服从宿主授权 |
| `local` | `apps/local` | Runwove Local 的 Web 界面和本地服务，提供导入、配置、运行、审阅、调试和导出 |
| `docs` | `apps/docs` | 面向使用者和开发者发布入门教程、工作流规范、CLI、SDK 和协议文档 |
| `examples` | `examples/` | 维护可运行的样例工作流、示例输入和预期结果，用于教学及回归测试 |

**SDK 和 Client 的选择**：在自己的程序中定义工作流用 SDK，嵌入执行用 Runtime，调用已部署平台的服务用 Client。编写或执行纯本地工作流不要求初始化 Client。

## 3. 闭源仓库 `runwove/cloud`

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
| `@runwove-cloud/registry` | `packages/registry` | 接收发布包，校验命名空间和依赖，保存不可变版本、依赖锁与资源索引 |
| `@runwove-cloud/scheduler` | `packages/scheduler` | 管理定时任务、触发去重、并发、配额和任务派发 |
| `@runwove-cloud/marketplace` | `packages/marketplace` | 负责目录展示、搜索、收藏评价、上架、订单和购买后的使用授权 |
| `@runwove-cloud/billing` | `packages/billing` | 管理订阅、套餐权益、资源计量、扣费、退款和作者结算 |
| `@runwove-cloud/analytics` | `packages/analytics` | 汇总运行成功率、耗时、用量、成本和创作者统计，默认不采集输入正文 |
| `@runwove-cloud/ui` | `packages/ui` | 在通用 UI 之上实现市场、组织、订阅、交易和运营专用组件 |

`infrastructure/cloudflare/` 存放云端部署配置和资源绑定。服务密钥由部署环境注入。发布版本由 Registry 管理，市场上架和购买由 Marketplace 管理，费用与分成由 Billing 管理。免费工作流可以通过分享链接直接运行，无需经过交易流程。

## 4. CLI 命令规划

统一入口为 npm 包 `runwove`。下表描述发布后的目标体验，示例使用 `pnpm dlx`。首轮包含默认启动和下列七个子命令。

| 命令 | 行为和可见结果 | 需要连接平台 |
| --- | --- | --- |
| `pnpm dlx runwove` | 启动本地服务，输出浏览器访问地址，进入 Runwove Local。可导入工作流、配置模型并执行 | 否 |
| `pnpm dlx runwove connect` | 启动 Connector，显示配对入口，用户授权后上报所选能力并保持连接 | 是，目标设备网关 |
| `pnpm dlx runwove init` | 在本地初始化工作流项目，生成 `workflow.yaml` 和示例输入 | 否 |
| `pnpm dlx runwove dev` | 对当前工作流项目启动开发调试环境，查看步骤输入输出、日志和校验错误 | 否 |
| `pnpm dlx runwove run workflow.yaml` | 从终端执行指定工作流，显示结果或产物位置，无需打开 Web 页面 | 否 |
| `pnpm dlx runwove validate` | 校验当前项目的定义、输入输出、能力声明与本地引用，报告文件和字段，不触发推理 | 否 |
| `pnpm dlx runwove pack` | 校验并打包当前项目，输出可分发的 ZIP，排除凭据、历史和临时产物 | 否 |
| `pnpm dlx runwove publish` | 通过 Client 向目标注册中心提交校验后的版本，返回版本标识和分享链接 | 是，目标注册中心 |

### 使用路径

- **使用者**：在任意目录执行无参数命令即可打开本地应用，不要求已有项目。选择 YAML 或 ZIP，配置模型，运行、审阅并下载产物。
- **作者**：`init → dev → validate → run → pack` 都能在本地完成。需要分享时再执行 `publish`。发布不自动开启设备连接。
- **云端使用者**：执行 `connect` 后在平台选择工作流和已授权设备。配对只授予选中的能力，不自动上传本地项目、历史记录或模型密钥。

“无需连接平台”指不依赖 Runwove Cloud 账号或服务。首次通过 `pnpm dlx` 获取包、访问远程模型和调用网络工具仍可能需要联网。若要完全离线，需提前准备 CLI、模型、依赖和资源。

早期草案提到的 `test` 命令、其他注册中心的配置参数、非交互输入和退出码细节留待 CLI 规范确定。工作流测试能力可以先由 SDK 和样例提供。

## 5. 本地与云端的执行边界

| 任务 | Runwove Local | Runwove Cloud |
| --- | --- | --- |
| 加载工作流 | 本地运行时读取 YAML 或安全展开 ZIP | 注册中心在发布时校验并展开，执行时加载固定版本 |
| 解释步骤 | 开源引擎 + 本地适配器 | 同一开源引擎 + 私有 Cloudflare 适配器 |
| 使用用户模型 | 直接调用本机配置的 Provider | 网关向 Connector 发送单次授权请求，设备调用 Provider |
| 运行状态与产物 | 由本地服务管理 | 由工作流实例、D1 和 R2 管理 |
| 身份与权限 | 本机用户控制模型、工具和文件访问范围 | 工作空间授权、设备端再次检查、配额与审计 |

两种导入路径均遵守[文件与代码隔离规则](../2026-12-31-runwove-platform-design/05-trust.md)。`connect` 模式下的 Connector 不负责解压、解析或运行云端工作流包。本地模式只在用户主动选择导入时读取文件。两种模式都不默认执行包内任意代码。

## 6. 验证边界

1. 单独克隆公开仓库，在没有私有依赖、云端密钥和平台账户的环境完成安装、测试与构建。
2. 用预装 CLI、本地模型和自包含示例，在无法访问 Runwove Cloud 时启动本地 Web，导入 YAML 和等价 ZIP，确认两条路径都能生成并导出结果。
3. 用同一份样例与固定模拟模型，在本地及云端运行，比较步骤顺序、审批状态、输出结构和错误码。
4. 只执行 `connect` 时，验证云端可派发已授权推理请求，设备不会下载完整工作流包。撤销配对后不再接受新任务。
5. 检查 `pack` 的文件清单及公开发布清单，确保它们分别排除用户凭据和私有工作区包。

开源许可证、商标规则、工作流作者授权和云端服务条款需要分别确定。各模块属于目标规划，首期可以按实际需要逐步拆包。
