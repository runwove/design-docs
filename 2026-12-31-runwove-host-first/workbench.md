# 工作台如何运行和继续工作流

[架构总览](README.md) · [工作流规范](workflow-spec.md) · [权限边界](../2026-12-31-runwove-platform-design/05-trust.md)

用户说“执行视频制作工作流”，工作台应先说明找到的作者、版本与项目，随后只在需要用户提供信息、授权或审阅结果时打断。所有用户可见产物都回到发起任务的会话。

## 接入角色

- **Runwove Skill** 是工作台的一次性安装入口，维护在 `runwove/skills`。它负责引导工作台如何使用 Local，按需读取工作流和已解析的专业技能。
- **工作流包** 定义创作流程，可以内置领域技能或引用独立发布的版本。订阅更多工作流时，无需把它们的 Skill 全局安装到工作台。
- **CLI 与 MCP** 访问同一个本地运行时。默认用 CLI，宿主已有 MCP 时可复用，避免同时派发两次。只有 CLI 时也要能按项目 ID 查询状态和提交结果。
- **Connector** 供云端任务访问已授权设备能力。与当前会话调用 Local 的方向相反，首期不需要启动它。

日常操作在会话内完成，无需配置 MCP、复制续做提示词或查看第二个待办列表。遇到复杂参数或媒体选择时，Skill 可请求[按需交互与发布者界面](../2027-01-01-runwove-local-web/README.md)，等待本机回执再查询同一运行。

## 首次接入工作台

使用 npm 内测版时，执行 `npm install --global runwove@next`，核对 `runwove --version` 后执行 `runwove setup`。从 `0.1.0-beta.3` 起支持单独安装 WorkBuddy 入口和只读检查。

本机预览版包含四个本地 npm 包与依赖锁。固定版官方 Skill 随 CLI 包提供。用户决定在当前账号安装入口技能后，在准备保留的预览目录执行以下命令。

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm run setup:skill
```

- 首步下载第三方依赖。第二步使用 `runwove setup`，离线验证 CLI 包内的三份 Markdown 后安装到 `~/.agents/skills/runwove`。[Codex](https://developers.openai.com/codex/skills/) 和 [OpenCode](https://opencode.ai/docs/skills/) 都支持此用户级位置。只使用 CLI 或已有 MCP 的用户可以跳过技能安装。
- 使用 WorkBuddy 时先核对是否已加载 Runwove。需要单独安装时，执行 `runwove setup --host workbuddy`。预览目录的第二条命令换为 `pnpm exec runwove setup --host workbuddy`。该选项只操作[WorkBuddy 用户技能目录](https://wb.tencentbuddy.com/docs/workbuddy/From-Beginner-to-Expert-Guide/FAQ)下的 `~/.workbuddy/skills/runwove`，不修改默认入口。两处使用相同的技能快照和 CLI，共用同一数据目录中的项目，分别升级。
- 在支持的 CLI 中用 `runwove setup --check` 或 `runwove setup --host workbuddy --check` 只读验证入口。显示「已就绪」时检查通过。加 `--json` 获取状态。`ready` 表示文件、目录结构、版本和 CLI 路径匹配。未安装、需要切换或不能识别时分别返回 `missing`、`upgrade_available` 或 `unrecognized`，退出码为 2。检查不会启动已有脚本。工作台是否识别和启用技能，仍需在新会话确认。
- 已通过其他方式稳定安装 CLI 时，直接执行 `runwove setup`。也可通过 `--source <本地目录>` 提供同一版本。两种方式都按 CLI 固定的 SHA-256 校验入口及 CLI、MCP 参考文档。缺失或不匹配时停止，不联网下载替换内容。位置由当前用户主目录决定，拒绝链接和不同的同名技能。临时目录在技能搜索目录之外，准备完整后一次移入。
- CLI 在技能下生成 `scripts/runwove.mjs`，指向当前 CLI。工作台按已加载技能的位置解析启动脚本，无需用户手传路径。不要从会话工作目录猜测脚本位置。安装不改 MCP 配置、工作流或项目。临时 dlx 缓存可能被清理，日常使用应保留稳定安装目录。
- 相同文件与 CLI 再次安装返回 `ready`，首次成功返回 `installed`。发现其他版本或迁移目录时，普通安装停止。更新流程见下节。移出入口技能会保留已有项目与产物。
- 用户第一次想写一篇短文时，可在会话说「用内置主题短文示例，新建雨天散步项目，先给我看提纲」。从 `0.1.0-beta.4` 起，用 `install builtin:field-notes --json` 预览。只需读写项目目录。确认安装后按完整 `ref` 和内容摘要创建项目，继续时按项目名找回修订和意见。npm `0.1.0-beta.3` 仍按[首次试用指南](https://github.com/runwove/runwove/blob/main/docs/first-workflow.md)生成模板或使用已有 ZIP。
- 内置示例与本地导入共用本机安装记录。同名同版本且摘要相同时可复用，内容不符时不覆盖，也不改用同名云端包。支持内置短文的 CLI 同时允许 `mcp --source` 和 `restore --source` 指定两种内置示例。恢复时必须匹配项目绑定，不能把云端订阅改为本机来源。
- 用户点名内置视频示例时，先用 `install builtin:video-production --json` 核对安装计划，得到用户同意后附加 `--allow <planId>`。导入的来源与辅助页面使用的内置包一致。首次使用后按项目名继续，仍需核对版本、摘要、运行和修订。

## 更新入口技能

在准备长期保留的新版 CLI 所在位置先运行 `runwove setup`。当命令识别出可更新的旧技能，用户决定切换后，执行 `runwove setup --upgrade`。本机预览目录使用 `pnpm exec runwove setup --upgrade`。更新 WorkBuddy 时使用 `setup --host workbuddy --upgrade`。无需联网或修改 MCP。首发版 CLI 没有升级命令，新代码能迁移该版本安装的技能。

1. 比对安装目录、三份 Markdown 的摘要与启动脚本格式。旧安装的文档必须同时匹配同一已知版本。维护者执行 `pnpm skill:sync` 时保留历史版本和摘要。仅用旧记录辨认现有安装，新来源仍须通过当前固定版本校验。旧启动脚本只作文本检查，不导入旧 CLI。
2. 识别出本地修改、额外文件、符号链接、非标准启动脚本或未知版本时停止，请用户自行移出目录备份。启动脚本格式检查无法证明旧路径的来源。只从用户认可的新 CLI 执行切换。
3. 在技能搜索目录外准备新目录，旧目录移入对应用户目录中的 `.runwove-backup-*/runwove` 后再次检查，再把新目录移入目标。成功返回 `upgraded`、新版本和路径、`previous` 与 `backup`。备份不含 CLI 本体，恢复旧版需要原 CLI 路径仍可用。切换后新开会话。
4. 两次目录移动之间有短暂空档。切换失败时尝试复原。若检测到其他程序占用了目标，保留两份目录并报告备份位置。若进程中途退出且目标缺失，可核对上述备份目录并将所选的 `runwove` 移回原入口对应的 `skills/runwove`。

## 视频制作示例

```mermaid
sequenceDiagram
    actor U as 用户
    participant H as 当前会话与 Runwove Skill
    participant L as Runwove Local
    participant C as Cloud 注册中心
    participant T as 本地工具与配音服务
    U->>H: 执行视频制作工作流，介绍 Flash Share
    H->>L: 查找订阅、已安装版本和当前项目
    opt 缺少指定版本且允许下载
        L->>C: 核对订阅，取固定版本及摘要
        C-->>L: 包与版本元数据
        L->>L: 校验并解压到暂存区
    end
    opt 需要安装或新增权限
        L-->>H: 依赖、能力缺口、候选工具和授权清单
        H->>U: 展示安装计划
        U-->>H: 确认选定范围
        H->>L: 按计划安装并验证
    end
    L-->>H: 入口指引、配置状态、当前阶段
    H->>U: 在会话展示文稿与分镜
    U-->>H: 确认稿件，开始试音
    opt 配音配置缺失
        H-->>U: 打开本地配置入口
        U->>L: 绑定 MiniMax 密钥和音色
        L-->>H: 仅返回配置就绪状态
    end
    H->>U: 建议第一段试音原文
    L-->>U: 本机平台页展示接收方、原文、音色和预计费用
    U->>L: 只批准第一段
    L->>T: 发送已授权的文本和音色参数
    T-->>L: 音频及调用回执
    L-->>H: 已保存的产物引用和修订号
    H-->>U: 展示可试听音频
    U->>H: 第一句改一下，其他部分不动
    H->>L: 保存新稿，列出受影响的产物
    L-->>H: 第一段待重做，保留其他已确认结果
```

没有密钥时，可以先写稿、做分镜，或关闭自动配音。试音通过后，整片配音、渲染、审片、导出和公开投稿按各自授权范围继续。批准试音不能推导出批准整片付费或对外发布。

## 三种工作台接法

| 方式 | 调用方向 | 适用范围 |
| --- | --- | --- |
| 当前会话协作，首选 | 会话通过 CLI 或已有 MCP 领取任务、回交结果 | 复用用户对话和当前项目上下文。会话退出时保留检查点 |
| 工作台调用独立工作流 | 会话启动本地 Pipeline，运行时调用选定工具，按需使用已授权的 Provider 连接 | 需要另外配置的模型或工具必须事先展示 |
| 外部调度独立 Agent，后续 | 运行时通过授权适配器新建任务 | 对接 Codex Exec、SDK 或 WorkBuddy 官方接口。不能假设独立任务能访问现有对话 |

适配参考：[Codex MCP](https://developers.openai.com/codex/mcp/)、[Codex 非交互任务](https://developers.openai.com/codex/noninteractive/)、[WorkBuddy 连接器](https://wb.tencentbuddy.com/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector)、[WorkBuddy Open API](https://open.workbuddy.cn/docs/openapi)。接入时分别验证可用权限、工作区访问、媒体呈现和连续调用行为。工作台订阅能否用于外部调度不能预设。

## CLI 与 MCP 共用的操作语义

[CLI 操作](https://github.com/runwove/skills/blob/main/skills/runwove/references/local-cli.md)覆盖常规流程。用 `project list`、`status` 找回进度，`configure` 补普通参数，`submit` 回交产物。按需使用 `view` 时由命令固定本次修订并等待回执。

**用户点名已订阅工作流时**，先核对登录来源和账号。支持 `--match` 的 CLI 可执行 `subscriptions --match 视频制作 --json`。只发送用户明确指定的完整标题、包名或名称加版本，任务描述、项目路径和会话内容留在本机。若 `nextOffset` 为 20，继续执行 `subscriptions --match 视频制作 20 --json`，直到末页。旧 CLI 或服务未确认查找条件时，使用无筛选的 `subscriptions` 逐页核对。

查到多个候选时按作者、名称、版本和摘要请用户选择。不能根据本机已有安装或最高版本代替用户选择。没有匹配的订阅时停止，不自动替换来源。查询本地项目无需访问注册中心。

**准备使用订阅时**，若 CLI 帮助列出 `subscriptions --local`，在上述查询和翻页命令中加上 `--local`。该参数仅在客户端生效，仍需联网查询本人订阅。每页最多 20 项，按当前服务、作者、包名和版本定位本机安装目录。只读取对应安装记录，忽略服务端提供的本机状态。查找不会下载包、执行脚本、读取用户项目或发送本机安装信息。已下架的订阅不参与匹配。

- `local.status` 为 `matched` 时，安装记录的来源和摘要均相符。按所选订阅的 `digest` 和返回的完整 `local.ref` 调用 `inspect local:<ref> --digest <摘要> --json` 校验实际文件。核对成功后，用相同标识和摘要启动。
- `missing` 表示没有该来源的安装。用固定版本链接或 `install cloud:<版本ID>` 预览，另行确认。遇到 `conflict`（摘要不符）或 `unreadable`（记录不可用）时停止，不自动覆盖、卸载或改用同名包。
- npm `0.1.0-beta.4` 及更早版本仍用 `list --json` 核对注册中心、作者、名称、版本和完整摘要。仅本机导入或其他服务分发的相同内容不能直接代替该订阅。

**用户查找或取消已下架的订阅时**，通过 `subscriptions --revoked --json` 单独查找，可按同样规则指定 `--match` 和分页偏移。核对来源、作者、名称、版本和摘要。明确要移除记录时，先用 `unsubscribe cloud:<版本ID> --revoked --json` 预览，再经用户确认追加本次 `--allow <计划ID>`。下架记录不能用来下载安装。本机已有项目和文件保留。旧 CLI 可引导用户到网页「我的订阅 → 已下架的订阅」。

**用户点名已安装工作流时**，先区分新建与续做。续做沿用项目固定的包和运行。新建按以下方式查找和核对。

1. 用 `list [查找词] --json` 或 `workflow_search` 精确匹配标题、名称或名称加版本。比如「主题短文」可以找到 `field-notes@0.1.0`。列出同名包的注册中心来源、作者声明、版本和摘要，请用户选择。标题和作者不能证明来源，也不能作为权限依据。
2. 列表读取来源记录和清单，跳过包内附件。清单缺失、无效或与安装位置不符时，按标识查找会返回 `unreadable`。用 `inspect local:<ref> --json` 或 `workflow_get` 完整校验所选包，对照 `workflow.digest`，依据清单确认输入、配置、权限与交付要求。阶段正文仍由当前任务提供。
3. 列表和安装回执中的 `ref` 包含来源后缀。CLI 使用 `local:<ref>`，MCP 原样传入 `ref`。已有项目按状态中的 `workflowRef` 选择安装。新运行用 `run local:<ref> --digest <完整摘要>` 或 `workflow_run`。用户手动调用 CLI 时摘要可选，入口 Skill 在支持的版本上应传入。即使同名同版本重新安装，内容变化后也要重新核对。旧 CLI 仅提供未筛选的标识列表，以实际帮助为准。

### 分阶段收集参数

在支持摘要核对的版本中，选择安装项后，CLI 的 `inspect`、`doctor`、`run` 都传入同一份 `local:<ref>` 和 `--digest <完整摘要>`。MCP 的 `workflow_get`、`workflow_prepare`、`workflow_run` 同样沿用原始 `ref` 与 `digest`。如果安装被替换，先重新展示候选供用户选择，不能删除摘要重试。预览导入计划时仍然无参数调用 `workflow_prepare`。

启动前用 `doctor local:<ref> --json` 的 `parameters` 或带 `ref` 的 `workflow_prepare` 的 `diagnostics.parameters` 读取字段清单。每项给出 `field`、`title`、`type`、适用的 `stage`、`private`、`need` 和 `source`，不回显参数值。

- `need` 为当前必填 `now`、其他阶段必填 `later`、可选 `optional` 或条件未启用 `inactive`。改变配置后重新预检。`later` 只表示属于其他阶段，不能据此推断执行顺序。
- `source` 区分本次传入 `provided`、本机已保存 `saved`、作者默认值 `default` 和缺失 `missing`。只询问当前必填且缺失的普通字段。私密字段引导至本机配置。工具、依赖或能力仍可能阻塞运行，继续检查 `findings` 与 `ready`。
- 续做以 `status` 或 `workflow_status` 为准。进入正文阶段再按需用 `configure --input audience=新手` 或 `workflow_configure` 补齐目标读者。遵守[输入与审批约束](workflow-spec.md)，使用最新修订和请求标识。旧版本没有字段清单时读取清单和诊断。旧版拒绝补填时保留原运行，说明原因。

### 文本参数与原生参数

- CLI 的 `dev`、`doctor`、`run`、`configure` 将每个 `key=value` 作为一个参数，只在第一个等号处分隔。启动和预检按选中的工作流清单读取，续做按项目固定版本读取。禁止传递未声明、私密或重复字段。
- 文本、文件和目录即使看起来像 JSON 也按文本处理。传入显式 JSON 字符串时解码一层，兼容旧版调用。原文含首尾双引号时，将包含引号的整段文字按 JSON 字符串编码一次。数字、整数、布尔值、数组和对象使用 JSON，再按清单检查类型和取值范围。
- MCP 和浏览器直接传入原生值。例如标题用字符串 `"2027"`，语速用数字 `1.2`。命令行输入在运行时解码后才参与变更校验和请求回执比对。重复请求要保留原字段、顺序、修订号和请求标识。

### MCP 工具与项目范围

以下工具名适用于可选的 MCP 接入。用 `runwove mcp` 启动 stdio 服务。[工具和配置](https://github.com/runwove/runwove/blob/main/packages/mcp/README.md)与 [Skill 操作指引](https://github.com/runwove/skills/blob/main/skills/runwove/references/local-mcp.md)分别维护。当前默认范围是本机数据目录下 `projects/` 的直属已登记项目。启动时显式传 `--project` 可改为单一既有项目。宿主通过自己的文件能力创作，工具不开放任意路径读取、通用命令执行或在线订阅。

| 操作 | 行为 |
| --- | --- |
| `workflow_search` / `workflow_get` | 优先项目固定版本和本地安装，订阅查询使用已登录的 CLI。名称冲突时展示作者和版本，未命中时不自动安装市场同名包 |
| `workflow_prepare` | 返回环境差异、能力缺口、候选工具、Provider 就绪状态和所需权限。仅启动时指定了 `--source` 才能预览安装源并用 `workflow_install` 执行。安装批准绑定包摘要和计划，计划变化重新确认 |
| `environment_plan` / `environment_prepare` | 通过固定版本查询本机依赖。缺失或损坏时单独展示依赖列表、pnpm、网络源和本机目录。用户同意后携带对应计划 ID 执行，完成后重新读取运行状态 |
| `workflow_run` | 校验项目和输入，创建运行，返回当前任务或阻塞原因。新建、继续同一项目必须区分 |
| `workflow_recovery` | 缺包时使用原 `projectId`，只读检查当前范围内的项目路径、运行、修订和工作流来源。无任务正文、输入或安装权限 |
| `project_recent` | 仅按用户要求列出当前连接范围内最近修改的项目摘要。按项目 ID 选定后重新核对状态，见[按近期修改找回项目](../2027-01-01-runwove-local/README.md#按近期修改找回项目) |
| `workflow_status` / `workflow_resume` | 查询或恢复当前修订的待办项。用户反馈和审批显式绑定产物版本 |
| `workflow_submit` | 工作台回交项目内相对路径和产物 ID，Local 校验文件和快照后返回待审修订号 |
| `workflow_review` | 把用户的决定绑定到 `pending.id` 和 `pending.revision`。拒绝错版、过期或已改动的审批 |
| `project_memory_keys` / `project_memory_get` | 仅在已授权项目内列出偏好名称或按名称读取一条，后者返回原值与 `etag` |
| `project_memory_set` / `project_memory_remove` | 用户明确要求长期保存或删除时，用同一项目、名称与 `ifMatch` 核对后修改。偏好不推进运行 |
| `workflow_configure_preview` | 在当前修订只读核对参数、条件变化和需要复核的产物 |
| `workflow_configure` / `workflow_stage` | 更新普通参数或切换当前阶段 |
| `workflow_pause` / `workflow_finish` | 保存暂停状态或检查交付条件并结束 |
| `artifact_repair_plan` / `artifact_repair` | 用户确认项目、修订和方向后，以当前工作文件或已校验快照补回缺失的另一份。不覆盖文件，不改变审阅结果 |
| `artifact_reuse` | 使用当前运行的四个标识，另传 `sourceRunId`、`sourceRevision`、`id`、`path` 和可选的 `from`，将[历史快照作为本轮待审稿](../2027-01-01-runwove-local/README.md#在当前项目复用历史产物) |
| `artifact_get` / `artifact_impact` | 按修订读取已校验的小型文本快照，或查询返工影响 |
| `workflow_result` / `workflow_cancel` | 读取产物清单或取消剩余工作。取消不清理已交付文件 |
| `skill_get` | 按当前阶段的别名读取已授权的内置或锁定版本技能 |

工作台只从 Local 获取当前项目可用的实现。多个兼容工具且没有明确选择时，列出服务、费用和数据去向。无兼容工具时说明缺失特性，不擅自换服务。匹配规则见[五类资源与组合方式](../2027-01-01-runwove-resources/README.md)。

工作台主动发起工具调用，Local 返回结果后结束本次请求。需要 AI 时返回 `waiting_host`，直到工作台主动提交。需要用户决定时返回 `waiting_user`。不要假设 MCP 会主动控制对话、自动连续执行或绕开宿主审批。

### 本机试音的交接

用户希望添加 MiniMax 连接时，Skill 调用 `provider add minimax --json` 唤起独立的本机页面。密钥仅在平台页面输入。保存后核对连接标识与本机可读状态。会话通过 `status` 或 `workflow_status` 查询能力需求、候选、固定的连接 ID 和当前生效的绑定。

1. 需要授权时调用 `provider bind`。用户在平台的本机页面核对项目与连接。收到 `authorized` 后重新读取修订与请求 ID。此时不发送文稿。
2. 进入 `narration` 且用户需要试听时，从 `speech` 读取能力别名和可用产物，按已审文稿位置调用 `provider sample`。Local 展示实际片段、音色、发送范围和估算费用，等待用户单独确认。
3. 回到原会话查询同一运行。收到 `sampled` 后核对 `pending` 并展示音频，等待审阅。取消或过期只结束当前交互。收到 `check_required` 或回执丢失时先查状态。`unresolved` 表示须人工核对服务记录，禁止自动重发。
4. 用户要核对时，用最新修订和请求 ID 调用 `provider reconcile`。收到 `acknowledged` 后确认同一运行已解除等待。若用户保留等待或未决记录仍在，暂停推进。核对不代表试音通过。

MCP 仅查询相关状态。唤起[内置确认页](../2027-01-01-runwove-local-web/README.md#项目授权与单次试音)需要已授权访问同一项目的可信 CLI。两者均不接收密钥参数，也不代用户确认。详见[服务连接与授权](../2027-01-01-runwove-local/README.md#本机服务连接与授权)。

### 领取与交回示例

`workflow_status` 返回值节选如下。工作台只使用实际返回的标识和修订。

```json
{
  "projectId": "fa632d30-484d-4d2d-ac99-dcd528a71aae",
  "runId": "222f18fe-221c-48f2-ac2e-68ac115b26af",
  "status": "waiting_host",
  "stageId": "script",
  "requestId": "db3f601c-835f-43c8-bbf5-86340fb7ad2e",
  "revision": 3,
  "task": {
    "instructions": "根据已确认素材生成口播稿，向用户展示。",
    "stages": ["script", "storyboard", "narration", "render"],
    "skills": ["writing"],
    "expectedArtifacts": ["script"]
  }
}
```

宿主先保存本机文件，再将以下参数交给 `workflow_submit`。每次只登记一份待审产物。

```json
{
  "projectId": "fa632d30-484d-4d2d-ac99-dcd528a71aae",
  "runId": "222f18fe-221c-48f2-ac2e-68ac115b26af",
  "requestId": "db3f601c-835f-43c8-bbf5-86340fb7ad2e",
  "revision": 3,
  "id": "script",
  "path": "文稿.md"
}
```

先展示新回执中的待审内容，用户确认后才调用 `workflow_review`。使用最新的四个运行标识字段，另传 `id`、`artifactRevision` 和 `decision`。暂停和恢复会改变运行修订号，审核目标仍取 `pending.revision`。如果已在 Web 完成审阅，会话直接刷新状态。

身份由本地连接与已授权工作区确定，消息中的 ID 不能替代权限检查。Local 校验路径在项目范围内、文件存在且类型匹配，然后将状态更新到下一修订。相同请求和结果重复提交时返回原回执。旧修订提交不同内容时拒绝覆盖，要求重新读取状态。

## 恢复项目所需的工作流包

1. 用户已自行迁移完整项目时，工作台在获准的目录执行 `project index <目录>`。用户明确要求[批量找回本机项目](../2027-01-01-runwove-local/README.md#批量补登记项目)且 CLI 支持时，用 `project reindex` 预览，确认后再补登记。选定项目后先核对 `status --verify`。提示缺包时，使用 `workflow_recovery` 或 `restore --project <目录> --json` 读取当前运行固定的版本。未校验原包前不读取任务指令。
2. CLI 默认离线。原包可用时直接核对进度。缺包时先检查本机卸载保留的副本。普通导入允许用户指定原目录或 ZIP。带注册中心来源时，征得联网同意并核对可信服务与当前账号后才查询[固定版本订阅](../2026-12-31-runwove-platform-design/04-cloudflare.md#固定版本订阅)。
3. 在当前会话展示项目、来源、作者、版本、摘要、安装权限和环境缺项。用户确认后再安装。恢复计划只适用于本次来源、项目路径、运行和修订，联网时还绑定当前登录会话。包、项目或会话发生变化时重新预览。
4. 安装后重新校验原运行与产物，保留暂停和待审状态。若当前工作台没有获准访问该项目的 CLI，停止安装，不扩大 MCP 范围。恢复无需打开 Local Web。

## 会话展示与恢复

项目搬迁后，`status --verify` 和 `workflow_status` 同时核对当前待审和已确认的工作文件与快照。校验问题见 `artifactIssues`。仅在一份缺失、另一份与登记大小和摘要一致时可补回。用 `artifact repair <产物ID> --at <产物修订号> --run <运行ID>` 或对应的 MCP 预览工具核对计划。由用户确认后，CLI 追加 `--allow <计划ID>`，MCP 传入 `planId`。目录或运行修订变化时需重新预览。

恢复只在本机执行，先写入独立临时文件，确认大小和摘要后才在缺失路径创建文件。现有文件、缺失的父目录和链接均不能自动处理。恢复后重读状态，保留当前运行、待审对象和原审批。旧版本和归档运行通过历史命令按需读取。

| 产物 | 在会话中优先展示 | 不能直接展示时 |
| --- | --- | --- |
| 资料、文稿、分镜 | 正文或分段摘要和原文链接 | 可打开的 Markdown 文件 |
| 图片、封面 | 内嵌图片及版本 | 工作台可访问的本地预览 |
| 音频、视频 | 试听或播放预览 | 本地播放器链接、工作台可读的文件路径 |
| 项目 ZIP、导出文件 | 文件名、格式、大小、下载入口 | 明确的交付目录和文件名 |

所有交付和待审核产物进入项目清单。临时缓存、密钥和调试日志不作为会话产物。远程工作台无法访问本机路径时提示限制，取得授权后才能转存或上传。

退回意见随本机产物修订保存。工作台按运行 ID、产物 ID 和修订号读取快照及 `artifact.feedback`。Local Web 只在选中该修订时展示意见。当前运行的顶层 `feedback` 仅在最后一次提交被退回、且属于当前阶段时提供。切到别的阶段或提交新版后不再提示旧意见。历史意见不能作为新版审批或付费授权。

关闭会话时，已落盘的阶段和产物保留。切换工作台后，按项目 ID 重新授权项目目录，读取工作流版本、已确认稿、待审产物和最后一次调用状态。修改第一句时标记关联配音、字幕、画面时间轴和成片待复核，未受影响的素材继续使用。付费调用回执丢失时先对账，无法确认则等待用户决定，禁止盲目重试。
