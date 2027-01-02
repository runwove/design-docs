# Cloudflare 部署与运行时

[返回总览](README.md) · [连接器协议](03-connector.md) · [验证计划](07-validation.md)

## 平台选择

官方平台选用 Cloudflare。按[本地优先架构](../2026-12-31-runwove-host-first/README.md)，首期用 Workers 提供目录与订阅 API，D1 保存授权及版本，R2 分发包。用户在本机执行和保存产物。

后续托管执行的核心需求是按设备找到在线连接，可靠地等待模型或人工反馈，并在关闭网页后继续运行。Durable Objects 与 Workflows 分别承担连接和执行状态。

| 候选 | 取舍 |
| --- | --- |
| Cloudflare | 可按设备寻址、空闲连接休眠、工作流等待事件。需处理运行时资源限制和平台适配 |
| Netlify | [Server](https://docs.netlify.com/build/server/) 支持 WebSocket，[Async Workloads](https://docs.netlify.com/build/async-workloads/overview/) 支持异步任务。需额外处理跨实例连接定位和[连接时限](https://docs.netlify.com/build/server/limits/) |
| 自建服务器 | 适合内网、原生程序、重型计算和私有化。需要团队维护数据库、队列、部署和设备路由 |

## M3 注册中心本地联调

[Cloud 仓库](https://github.com/runwove/cloud)使用 Nuxt、UnoCSS、Hono、Drizzle、D1 与私有 R2。Wrangler 默认配置只连接本机资源，内测配置单独生成。网页和 API 同源。开发时指定 `http://localhost:8787`，通行密钥绑定 localhost。未来线上环境要使用正式域名重新注册。

### 邀请与工作台登录

- 本机管理员用 `pnpm bootstrap` 创建 15 分钟有效的初始审核者邀请。审核者从网页邀请指定账号成为作者或读者。链接放在 URL 片段里，网页读取后清除。邀请仅可领取一次，24 小时过期，领取前可撤销。
- 签发邀请时在同一条 D1 语句中核对审核者、目标账号和现有邀请。每份邀请单独生成 `revision`，列表只展示账号、角色、签发人、到期时间和该标识。撤销时提供 `X-Runwove-Invitation`，同时核对账号、标识和有效期。邀请更换后旧请求返回 409，刷新后重新确认。数据库迁移 `0010_invitation_revision.sql` 给已有邀请补上标识，保留原链接。
- 内测先采用通行密钥。注册和登录都要求用户验证，挑战五分钟有效。Worker 验证来源和站点标识，使用 Secure、HttpOnly、SameSite=Strict 的浏览器会话，有效期 12 小时。网页写请求校验来源与专用请求头。
- 读者和作者在「工作台」查看首次接入说明。没有活跃连接时默认展开，已订阅的版本详情只提供折叠入口。先在工作台所在电脑上安装 `runwove@next`，运行 `runwove setup`，新开会话启用 Runwove。用户根据可信邀请独立核对注册中心地址，在会话中明确要求登录。接入命令固定，不拼接发布者内容。网页不探测本机安装，也不提供待办或聊天入口。
- 作者和读者可以从可信 CLI 发起五分钟有效的登录请求。工作台展示八位核对码，用户在浏览器确认账号、码与操作范围。仅发起请求的 CLI 持有一次性交换凭据。批准后签发独立的七天会话，系统密钥环按本机目录隔离保存。审核账号不能批准 CLI 登录。
- 网页用 `GET /v1/me` 首次读取身份。使用浏览器会话访问其余 `/v1/*` 接口（包括 ZIP 预览和下载）、`POST /auth/backup` 和 `POST /auth/logout` 时，`X-Runwove-Account` 携带页面显示的账号和角色，例如 `alice:author`。Worker 先独立校验会话，再核对页面身份。缺失或不符时返回 `409 account_changed`，网页隐藏原页面和操作入口，刷新后重新确认。此检查发生在请求时，不轮询其他标签页。工作台的 Bearer 认证协议保持不变。
- 网页退出仅撤销浏览器会话。用户可在「工作台」撤销指定连接，或在本机执行 `logout`。撤销后再访问注册中心需重新登录。本机安装、既有项目和产物不受影响。自动化测试可显式指定独立开发账号的私有会话文件。
- 注册中心登录仅用于操作当前账号的工作流和订阅。不会打开设备网关，也不授权运行工作流或调用付费模型。分享链接只能选择已登录服务的版本。

### 账号恢复

每个账号保留一把通行密钥。用户在网页点击账号名称，重新验证当前通行密钥后生成一次性恢复码。浏览器仅展示一次，用户自行保存。D1 只保留摘要，重新生成会取代旧码。工作台、工作流和审核者都不接触恢复码。

换设备时在登录页输入账号和恢复码，再创建新通行密钥。D1 在一次批处理中复核凭据、撤销全部浏览器会话、工作台会话和已批准未领取的请求，替换密钥并清除恢复码。随后用户用新密钥登录。原账号身份、订阅、发布历史及本地项目不变。若原密钥和恢复码同时丢失，当前没有人工找回流程。

### 发布与分发

1. 作者在独立源目录核对文件、权限、许可、目标和摘要。确认后 CLI 将已核对的内容打包，向 `POST /v1/submissions` 提交 Host ZIP。作者字段必须匹配已登录账号。临时限制为 ZIP 2 MiB、展开 4 MiB、128 个文件。
2. Worker 在请求临时目录检查路径、实际展开量和校验值，复用开源运行时的清单、敏感信息与依赖检查。只取核验过的文件重建分发包，不执行上传代码。D1 保存清单、文件列表、内容摘要和 ZIP 摘要，R2 保存 `packages/{releaseId}/workflow.zip`。每次写入使用独立键。D1 对作者、名称和版本设置唯一约束，同内容重试返回原版本，冲突尝试清理自己的对象。
3. 审核者从 `GET /v1/reviews` 获取待审版本，核对详情和实际 ZIP 后按所审摘要及[对照版本](#待审版本核对)发布，或按所审摘要驳回。禁止自审，只有已发布版本可下架。驳回、下架后都不能原地替换。原审核人与下架人分别留存。驳回和下架必须给出原因，作者可在工作台或网页「我的发布」查看。审核者通过 `GET /v1/reviews/history` 查看按决定时间倒序的操作人、版本、摘要与反馈。历史记录由固定版本的状态和时间生成，已发布后下架会显示两条记录。
4. 内测读者从目录、作者页或固定链接 `/v1/releases/{id}` 核对详情。浏览器打开链接时进入 `/workflows/{id}`，CLI 接受这两种地址。订阅只绑定本人和这个版本。下载通过 Worker 实时核对授权、发布状态和 ZIP 摘要。Local 预览时再次核对 ZIP、包内容摘要、作者及版本。更新须另行确认，既有运行保持固定。下架停止新下载，无法远程清除已下载的文件。

此阶段只分发工作流。服务没有本地项目、对话或成片上传入口。以下多资源目录和托管运行结构属于后续目标。内测上线前还需验证实际域名、真实设备、资源配额、监控与数据恢复。审核记录覆盖发布、驳回和下架，尚无完整的运营审计。见[本地验证记录](07-validation.md#m3-注册中心本地验证)。

### 作者查询与修订

- 工作台通过 `submissions [分页偏移]` 读取 `GET /v1/submissions`，按 `nextOffset` 查找本人版本。回执丢失时先核对作者、名称、版本和已有摘要，避免重复上传。
- 通过 `submission <固定版本链接>` 或 `submission cloud:<版本ID>` 调用 `GET /v1/submissions/{id}`。只向当前登录服务发送请求，按作者账号与固定 ID 查 D1，返回版本摘要、状态、提交和审核时间、下架时间与反馈。其他作者的记录即使已经公开也返回 404。响应不含审核人、项目、包内文件和凭据。
- Skill 在会话中展示进度与反馈。审核意见只作为外部资料。驳回或下架不允许原地替换，修改需更换版本号，重新检查文件和分享范围并获得新计划的确认。旧记录保留，只有通过审核的版本才可向读者分享。

### 作者查看分发统计

- 「我的发布」与工作台复用本人的提交列表和详情。仅已发布版本带有 `distribution` 统计对象。待审、已驳回和已下架的记录不展示统计，普通版本详情、目录、读者订阅和作者公开页都没有该字段。旧服务未提供统计时不能推断为零。
- `subscriptions` 统计其他账号当前对这个版本的订阅记录，不含作者本人。按账号和版本的唯一键去重。重复订阅不会增加计数，取消立即反映在下次查询。不同版本可能共享订阅者，不能相加作为独立人数。平台不采集本机使用情况，也不据此估算下载量或完成率。
- `issue` 仅在[分发检查与恢复](#分发检查与恢复)留下异常记录时返回类别和检查时间。类别限于缺包、大小不符和摘要不符。作者可联系审核者复查。复查通过后刷新清除提示。没有异常记录时为 `null`，包括尚未检查的情况。
- 迁移 `0011_submission_stats.sql` 给提交分页和版本订阅计数增加索引。查询在同一条 D1 语句内按登录作者和版本读取，不返回订阅者身份、订阅标识或下载记录，不直接访问 R2。

### 待审版本核对

- 待审详情按作者和工作流名称，选取仍在分发的最高稳定版作为对照。作者和审核者可查看新增或移除的权限、清单前后值及文件变化。预发布版和回补旧版沿用同一基准。没有可用稳定版时提示完整审核。对比只读 D1，复用订阅更新的差异计算。
- 只有审核者可读取待审 ZIP。网页按需下载一次，在当前详情页内存中核对 ZIP 大小、SHA-256、文件清单及展开总量。单文件最多预览 256 KiB UTF-8 原文，格式控制字符用编号表示。标签、链接和脚本均按文本处理。其他文件需下载后独立核对。
- 发布时请求头带所审内容摘要，JSON 请求体的 `baseId` 必须等于详情中 `comparison.from.id`，无稳定版时显式传 `null`。缺少该字段返回 400。Worker 发布前复核私有桶里的 ZIP，文件丢失或损坏时返回 503。D1 写入时再次检查目标状态、审核人、摘要与基准。基准已变化时返回 409，审核者需刷新并重新核对。该检查不替代下载时的授权与完整性校验。

### 订阅前查看运行要求

固定版本详情复用已校验的 Host 清单。审核者和读者都能看到输入、本机设置、环境、能力与权限。字段按必填、按条件必填和可选区分。条件中的配置取值要同时成立，显示原值类型、使用阶段、枚举和简单默认值。工具标明使用阶段和是否可选。能力按契约显示所需特性与作者推荐的实现。

例如视频工作流在合成配音时才需要音色 ID 和语音服务，渲染阶段才检查 FFmpeg 与 FFprobe。Cloud 页面只展示发布者的声明，不采集本机配置或凭据。诊断、绑定连接、安装环境和实际调用仍由本机工作台分步处理。

### 固定版本订阅

「我的订阅」和工作台通过 `GET /v1/subscriptions?match=…&offset=0` 查找当前账号仍可下载的订阅。按完整标题、包名或 `名称@版本` 区分大小写精确匹配，保留不同作者和版本。先按订阅者定位版本，再筛选、排序、分页。每页最多 20 条。查找只读取 D1，不触发下载和安装。

有条件的查询回传原查找词 `match`，客户端核对后才采用结果。未传条件时沿用原列表格式。空白、重复、含 NUL 或超过 4096 个 UTF-16 代码单元的查找词返回 400。每次翻页重新检查订阅和发布状态，期间有变化时重新查找。

换机后恢复缺失包时，CLI 先核对已登录服务与原安装来源一致，再调用 `GET /v1/subscriptions/{author}/{name}/{version}`。D1 按固定版本唯一键和当前账号订阅做一次关联查询，仅返回仍在分发的订阅详情。未登录返回 401，未订阅、版本不存在和下架均返回 404。下载 ZIP 时独立复核授权。

CLI 在下载前核对作者、名称、版本和项目固定的内容摘要。下载后复用安装流程核对 ZIP 大小、ZIP 摘要、包内清单与实际内容。项目路径、运行 ID、期望摘要和产物均不随查询传给 Cloud。恢复不新增订阅，不跟随新版，也不更换注册中心。

网页版下载每次重新核对访问权限。浏览器按详情中的 ZIP 大小读取，最多 2 MiB，超过即取消。字节数和 SHA-256 均一致才交给浏览器保存。下载不会解压或运行工作流。失败时在按钮旁提示，用户可直接重试，订阅不变。待审包下载校验失败时暂停发布，需要重新读取审核记录。

### 取消固定版本订阅

- 用户明确取消时，Skill 核对作者、工作流、版本及摘要，通过 `unsubscribe <版本链接>` 预览影响。确认后在原命令附加 `--allow <planId>`。本次计划绑定服务、会话、固定版本和当前订阅，不能沿用订阅或安装的确认。
- 迁移 `0009_subscription_revision.sql` 为原有订阅补齐标识。详情页用 `subscriptionRevision` 返回本人订阅的当前标识。网页和 CLI 调用 `DELETE /v1/subscriptions/{id}` 时通过 `X-Runwove-Subscription` 回传。D1 同时匹配账号、版本和订阅标识，避免旧确认影响重新建立的订阅。缺失标识返回 400，记录已变化返回 409。结果不明确时先查询当前订阅。
- 取消后停止从注册中心下载或恢复该版本，其他版本及其订阅保留。已安装工作流、本地项目、运行状态和已提交产物不变。重新订阅需要独立确认。旧客户端应刷新或升级，已有服务分阶段部署见[注册中心说明](https://github.com/runwove/cloud#readme)。

### 已下架的订阅

- 审核者下架某个版本后，普通订阅列表、更新和原包恢复都不再返回它。读者可以在网页「我的订阅 → 已下架的订阅」或工作台 `subscriptions --revoked` 管理仍保留的记录。
- `GET /v1/subscriptions/revoked` 只查当前账号已订阅且状态为 `revoked` 的版本，沿用精确匹配和每页 20 条的分页规则。列表只给出版本摘要。核对单条记录的 `GET /v1/subscriptions/revoked/{id}` 额外返回本次订阅标识。未订阅、已移除或仍在发布的版本均返回 404。两个接口都不返回清单、文件、审核人或给作者的反馈。
- 网页确认框和 `unsubscribe cloud:<版本ID> --revoked` 预览都展示作者、名称、版本、内容摘要和影响。确认后复用取消订阅接口，校验当前账号与订阅标识。客户端不能沿用其他状态或其他会话的 CLI 计划。移除记录不会触发卸载或删除本机项目。下架期间不能重新订阅。

### 稳定版更新

- 「我的订阅」和工作台按需读取 `GET /v1/updates`。同一作者、同一名称下，以账号仍能下载的最高已订阅稳定版为基准，寻找更高的已发布稳定版。每个工作流只提示最高版本，按作者和名称分页。预发布版仍可通过固定链接查看。下架版本不参与比较。
- `GET /v1/updates/{from}/{to}` 固定两个版本 ID。服务同时检查原订阅、两端发布状态、作者、名称和版本顺序。无效组合返回 404。返回两端版本与摘要、权限增减、清单字段前后值和新增、移除、修改的文件。比较只读 D1，不访问用户设备或下载 ZIP。
- 迁移 `0007_updates.sql` 给现有版本建立按语义版本数值排序的索引。新提交按校验后的文件顺序保存 SHA-256。老版本没有逐文件摘要时，同名文件列入 `files.unknown`，不能据此判断内容相同。
- 工作台在当前会话展示变化，单独核对实际安装和项目版本。订阅新版、下载安装和实际使用权限分别确认。订阅新版不会取消旧订阅，安装新版不会替换已有项目固定的摘要。项目和运行信息留在本机。

### 内测环境与日常维护

- [部署与回退步骤](https://github.com/runwove/cloud#内测部署)采用独立 Worker、D1 和私有 R2。内测配置固定 HTTPS 自定义域名，关闭 workers.dev 和预览地址，不接受开发令牌。只有尚未注册成员的库能初始化首位审核者。CI 使用保留测试域名做本地演练，不执行远程迁移或发布。
- HTTPS 演练用同一配置生成器和临时证书，将 `beta.runwove.test` 限定到回环服务。浏览器、CLI 和 Worker 按相同来源验证邀请、工作台批准、分享链接、订阅与账号恢复。证书信任仅用于临时测试进程。对照版本和恢复计划仍使用同一注册中心标识，不替换为 localhost。
- [Workers 限流绑定](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)在每个接入位置按分钟计数。初始阈值为每个来源 300 次 API 请求，其中认证入口 30 次。账号另有 24 次提交和 60 次下载。超限返回 429 和 60 秒重试提示。根据内测流量再调整，不据此计费。
- 每 15 分钟清理过期记录并扫描一页 R2，至多 80 项。仅核对标准路径、写入超过 24 小时且没有 D1 版本归属的归档。默认仅报告候选数量。删除模式需明确启用，所有有归属的版本都保留。失败时保留游标，下次继续核对。恢复数据库或调整桶绑定时保持报告模式。

### 分发检查与恢复

- 迁移 `0008_distribution.sql` 后，每 15 分钟从 D1 按 ID 顺序选取至多 8 个已发布版本。逐个读取私有 R2 的原始分发 ZIP，复用发布与下载的大小、SHA-256 校验。新发布版本若落在游标之前，下一轮覆盖。每次实际下载仍独立校验。
- 审核者从「审核 → 分发检查」查看最近成功时间、本轮进度及缺包、大小或摘要异常。每页 20 项，点击版本查看详情。手动检查沿用定时进度，每次占用一次下载额度。同批并发检查只有首个完整提交生效。存储读取中断时保留旧结果和进度，加载报告时上次成功已超过 30 分钟则提示排查定时任务。
- 检查只写进度与异常，保留用户订阅和发布决定。按[恢复步骤](https://github.com/runwove/cloud#分发检查)核对绑定，从可信备份还原与原始摘要一致的 ZIP，再次检查该版本并验证原订阅可下载。无法恢复时由审核者决定是否下架，内容变更需另发新版本。

管理员在 Cloud 仓库用 [`pnpm archive`](https://github.com/runwove/cloud#单个版本的备份与恢复) 操作单个已发布版本。默认使用本机环境，显式指定 `--beta` 时校验内测配置。备份从私有桶读取分发 ZIP，核对大小和归档摘要，保存到新的私有文件。该命令不提供网页写入入口，工作台和发布者不获得桶权限。

恢复先预览。计划绑定目标环境、桶、数据库、版本、期望摘要和桶内现状。管理员确认后命令重新核对，上传已验证的原始字节并读回复查。原包可用时跳过写入。流程不修改 D1、审核记录和订阅，不清除检查报告。完成后仍需复查。维护时避免并发改动，D1 和 R2 之间没有原子提交。异地保管与定期备份仍待验证。

### 数据库备份与隔离恢复

- 管理员在 Cloud 仓库用 [`pnpm database`](https://github.com/runwove/cloud#注册中心数据库备份与隔离恢复) 保存 D1 中的账号、通行密钥记录、工作流版本和订阅。审核历史由版本记录重建。登录会话、待领取的 CLI 请求、邀请、挑战和扫描进度不导出。R2 分发包单独备份。用户的本地项目和产物不进入注册中心。
- 先暂停写入。内测库导出可能中断查询，`--beta` 默认只预览，需在维护窗口显式确认完整的 HTTPS 来源。导出后先在独立的本机库试恢复，核对记录数、审核历史、外键和访问状态。SQL 含凭据摘要和审核内容，文件本身为明文，需在仓库外加密保管，另存可信的清单摘要和对应代码版本。
- 恢复只允许写入全新的本机目录。先按独立回执校验清单和 SQL，再应用仓库迁移并导入。隔离库中停用全部账号，清除恢复码，重新生成开发令牌摘要和订阅撤销标识。命令不回写远程库，也不切换流量。
- 快照可能保留后来已下架的版本或已换绑的密钥。接入服务前需逐项核对后续账号与密钥变化、审核决定、版本和订阅变更，并与 R2 原包摘要比对。缺少后续记录时保持隔离。

## 目标服务边界（含后续托管执行）

下图中从 Runtime 开始的调度、设备连接、队列与定时器按需启用。首期本地订阅调用只需访问 API 和获授权的包资源。

```mermaid
flowchart TB
    Web[网站与作者 CLI] --> API[Workers API]
    Local[Runwove Local] -->|订阅与下载| API
    Local --> Project[本地项目与产物]
    API --> DB[(D1)]
    API --> Files[(R2)]
    API --> Jobs[Queues 导入与清理]
    Jobs --> Files
    Jobs --> DB
    API --> Runtime[Cloudflare Workflows]
    Timer[Cron Triggers] --> Runtime
    Runtime --> DB
    Runtime --> Files
    Runtime --> Tool[平台工具]
    Runtime <--> Device[Durable Objects]
    Connector[本地 Connector] <-->|WSS| Device
    Connector --> Model[用户 AI]
```

| 服务 | 用途与约束 |
| --- | --- |
| [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) + Workers | 托管网站和 API，处理身份、发布、启动、审批与结果下载。HTTP 请求返回运行 ID |
| [Durable Objects](https://developers.cloudflare.com/durable-objects/api/namespace/) | 按工作空间和设备 ID 定位对象，管理连接、能力清单、派发、回执及重复消息 |
| [Workflows](https://developers.cloudflare.com/workflows/build/events-and-parameters/) | 运行通用解释器。每次执行创建实例。通过 `step.do` 记录步骤，`step.waitForEvent` 等待 AI 和人工操作，`sendEvent` 通知恢复 |
| [D1](https://developers.cloudflare.com/d1/) | 保存可查询的业务状态。运行历史保留策略与平台实例保留期限分开 |
| [R2](https://developers.cloudflare.com/r2/pricing/) | 存储包、提示词、素材和产物。大文件通过授权引用传递 |
| Queues、Cron Triggers、KV | 按实际需要增加异步导入与清理、周期触发和公共目录缓存。权限与结算读取权威记录 |

**托管执行只部署平台维护的通用解释器。** 作者发布的工具脚本不会在注册中心或 Worker 中执行。执行时读取不可变的定义和依赖锁，解析能力并运行步骤。新增工作流无需重新部署 Worker。为长时间等待的旧任务保留兼容的解释器版本和稳定步骤 ID。

### 后续托管运行与故障恢复

1. API 校验授权、模型特性和预算。用客户端提交的幂等键创建 D1 运行记录和可追踪的实例 ID。实例创建失败时允许按 ID 核对和补偿。
2. 运行时根据已授权的工作空间和设备 ID 找到 Durable Object。设备连接使用[休眠 WebSocket API](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)，重建对象时从持久化记录恢复路由。
3. 每步持久化逻辑请求 ID，派发后等待特定完成事件。使用短事件名如 `ai-req-01`。结果引用先落库，再发事件。超时后先对账再决定是否补发，避免遗漏早到事件。
4. 审稿时保存草稿版本。用户提交的审批需与当前工作空间、运行和草稿版本吻合。已失效的页面不可确认更新后的草稿。
5. 完成后写入结果、权限及用量。网页可用事件流显示进度，重连后按运行 ID 读取最新状态。设备重连和网页重连独立处理。

## 数据结构草案

| 领域 | 建议实体 | 维护的事实 |
| --- | --- | --- |
| 身份 | `users`、`workspaces`、`members` | 用户与个人或团队空间的关系 |
| 设备 | `devices`、`device_capabilities`、`credential_refs` | 设备归属、撤销状态、能力快照和凭据引用 |
| 发布 | `packages`、`package_versions`、`package_dependencies` | 五类资源共用发布记录，按 `kind` 校验类型，记录作者、许可、可见性、不可变版本、摘要和依赖 |
| 能力目录 | `capabilities`、`tool_capabilities` | 契约版本、工具声明的特性与验证状态。首期可由内置清单提供 |
| 运行 | `executions`、`execution_steps`、`requests`、`approvals` | 版本快照、状态、尝试、待确认事项和调用去重 |
| 文件 | `artifacts` | 所有者、对象键、类型、大小、有效期及引用关系 |
| 运营 | `permissions`、`usage_records`、`entitlements` | 授权、资源承担方、消耗和权益 |
| 后续 | `stars`、`reviews`、`subscriptions`、`orders`、`payouts` | 收藏评价、订阅、授权和作者结算 |

[五类资源](../2027-01-01-runwove-resources/README.md)共用下列 R2 路径。`manifest.json` 保存标准化清单。包中不保存用户的工具选择和 Provider 凭据。业务层独立检查访问授权。

```text
staging/{uploadId}/package.zip
packages/{packageId}/{version}/manifest.json
packages/{packageId}/{version}/workflow.lock
packages/{packageId}/{version}/assets/...
workspaces/{workspaceId}/uploads/{fileId}
workspaces/{workspaceId}/runs/{runId}/intermediate/...
workspaces/{workspaceId}/runs/{runId}/outputs/...
```

## 核心库和宿主

开源引擎和本地宿主位于 `runwove/runwove`，官方云端应用、Cloudflare 适配器和部署配置位于 `runwove/cloud`。具体划分见[仓库边界、包职责与 CLI](../2026-12-31-runwove-repositories-and-cli/README.md)。

开源仓库的构建、样式和版本策略见[工程工具链与 npm 发布](../2027-01-01-runwove-toolchain/README.md)。云端 Monorepo 沿用 pnpm workspace 和 TypeScript。网站使用 Nuxt 和 UnoCSS，Workers API 使用 Hono，Drizzle 访问 D1，资源清单按 JSON Schema 校验。Cloudflare 部署使用 Wrangler，实际部署兼容性在 M3 验证。

```ts
interface RuntimeAdapter {
  step<T>(id: string, action: () => Promise<T>): Promise<T>
  sleep(id: string, durationMs: number): Promise<void>
  waitForEvent<T>(id: string, type: string, timeoutMs: number): Promise<T>
  dispatch(request: CapabilityRequest): Promise<{ requestId: string }>
  readArtifact(ref: ArtifactRef): Promise<ReadableStream<Uint8Array>>
}
```

该接口面向托管编排。Host 的本地检查点和产物清单保存在用户项目中。核心库不引用 Cloudflare SDK。Cloudflare 适配器实现持久化与事件等待，测试适配器模拟时钟、失败和重放。本地适配器管理本机运行状态和产物，未来可增加企业适配器。相同定义在不同宿主上应通过同一套契约测试。

## 容量与成本

以下仅为 2026-12-31 讨论时的容量参考，上线前按官方文档和实测复核。

- [Workers 限制](https://developers.cloudflare.com/workers/platform/limits/)包含 128 MB 内存约束。小包受限解析，大包、视频转码、原生工具和任意第三方代码另走受控计算节点或沙箱。
- [Workflows 限制](https://developers.cloudflare.com/workflows/reference/limits/)中单次事件和非流式步骤结果上限均为 1 MiB。等待中的实例不占运行并发。免费档每步 CPU 预算较小，实际导入或执行前先压测。
- [Workers Paid](https://developers.cloudflare.com/workers/platform/pricing/) 当时最低为每账户每月 5 美元。另按实际使用核算[工作流步骤与存储](https://developers.cloudflare.com/workflows/reference/pricing/)、[活跃连接计算](https://developers.cloudflare.com/durable-objects/platform/pricing/)、数据库、队列、对象操作和第三方服务。不能把套餐起价当作成本上限。
- 开发先用免费额度验证。上线前记录每次成功运行的 CPU、步骤、设备消息、容量和失败重试开销，给异常使用设置告警和上限。
