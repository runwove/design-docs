# Runwove 工程工具链与 npm 发布

2027-01-01 · 工程选型。供初始化开源 Monorepo 时使用。依赖版本记录本次核对结果，实际初始化或升级时重新查询 npm 的 `latest`。

[设计总览](../2026-12-31-runwove-platform-design/README.md) · [仓库与包职责](../2026-12-31-runwove-repositories-and-cli/README.md)

## 工具分工

- 参考 Flash Share 的 pnpm workspace、ESM、递归构建与统一升版。库和 CLI 使用 [obuild](https://github.com/unjs/obuild) 构建。各包按自己的入口生成产物，核对 `exports`、类型声明和 CLI 的 `bin`。
- 本地 Web 沿用 Flash Share 的 Vue 3、Vite 和 vue-tsc，样式使用 [UnoCSS](https://unocss.dev/integrations/vite)。在应用的 Vite 配置注册 `unocss/vite`，在浏览器入口引入 `virtual:uno.css`。若共用组件从工作区源码引入，构建时也要检查组件样式是否生成。
- 参考 Draft Flow、视频工作流和 Synra 文档站的开发习惯，采用 ESLint、`@antfu/eslint-config`、esno、simple-git-hooks 和 nano-staged。测试使用 Vitest。只引入工程所需依赖，媒体处理和具体服务 SDK 由使用它们的包声明。
- npm 发布沿用 Flash Share 的 [bumpp](https://github.com/made-in-common/bumpp) 和 GitHub Actions 分工。Runwove 用户执行的 `runwove publish` 只向工作流注册中心发布资源。

## 应用与数据层

| 范围 | 选型与用途 |
| --- | --- |
| 本地 Web 与共享组件 | Vue 3、Vite、UnoCSS、Reka UI。浏览器由本地服务提供页面和 API |
| 云端网站与 API | Nuxt、UnoCSS、Hono。云端 API 部署在 Cloudflare Workers，本地 API 也采用 Hono |
| 持久化 | 本机 SQLite 索引和云端 D1 使用 Drizzle。项目可迁移数据保留为 Markdown、YAML 与 JSON，云端包和文件使用 R2 |
| 清单与协议 | JSON Schema 描述可验证的格式，配套 TypeScript 类型。作者可写 YAML，解析后按同一份 Schema 校验 |
| 测试与文档 | Vitest 做单元测试，Playwright 验证浏览器流程，VitePress 构建开发文档，GitHub Actions 执行 CI 和发包 |

按里程碑引入各模块依赖。下方清单只列出本次最小样例使用的依赖，Nuxt、Reka UI、Hono、Drizzle、Playwright 和 VitePress 等在对应模块初始化时再核对最新稳定版与兼容性。

## 依赖版本

TypeScript 在根目录和所有直接声明它的子包中精确锁定为 `6.0.3`。其他直接开发依赖取最新稳定版，加 `^`，提交 `pnpm-lock.yaml`。根目录 `packageManager` 记录本次选用的精确工具版本 `pnpm@12.31.0`。工作流作者为工具环境声明的 pnpm 版本单独管理。

根目录的开发依赖建议如下。

```json
{
  "devDependencies": {
    "@antfu/eslint-config": "^11.0.0",
    "@types/node": "^26.6.12",
    "bumpp": "^12.3.0",
    "eslint": "^10.17.0",
    "esno": "^4.8.0",
    "jiti": "^2.7.0",
    "nano-staged": "^1.0.2",
    "obuild": "^0.4.46",
    "simple-git-hooks": "^2.14.0",
    "typescript": "6.0.3",
    "vitest": "^5.1.2"
  }
}
```

本地 Web 应用单独管理 Vue 和前端开发依赖。

```json
{
  "dependencies": {
    "vue": "^3.5.49"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.1.2",
    "typescript": "6.0.3",
    "unocss": "^66.15.0",
    "vite": "^8.4.6",
    "vue-tsc": "^3.4.5"
  }
}
```

## 开发与发布流程

| 命令 | 行为 |
| --- | --- |
| `pnpm lint` / `pnpm lint:fix` | 执行 ESLint，提交前由 simple-git-hooks 调用 nano-staged 检查暂存文件 |
| `pnpm typecheck` | 递归执行各包的类型检查，库和 CLI 运行 `tsc --noEmit`，Vue 应用运行 `vue-tsc --noEmit` |
| `pnpm test` | 执行 `vitest run` |
| `pnpm check` | 顺序执行类型检查、Lint 和测试 |
| `pnpm build` | 用 `pnpm -r run build` 调度，分别执行 obuild 和 Web 构建 |
| `pnpm skill:sync <完整提交SHA> [技能仓库路径]` | 从本地技能仓库同步已审核的三个文件和版本记录 |
| `pnpm package:preview` | 递归构建，核对四个 npm 包，校验 CLI 内置的固定版 Skill，生成安装说明和依赖锁，在临时目录验证首次安装与恢复 |
| `pnpm smoke:author` | 临时工程静态导入、调试界面、MCP 协作、打包、重装与运行技能校验 |
| `pnpm smoke:package` | 构建后在 Linux 临时注册表中验证 dlx 按发布通道启动、离线技能安装、重复接入、示例安装、订阅查询、CLI 与 MCP 查找 |
| `pnpm release` | 由 bumpp 的递归配置统一更新根、应用及四个包的版本，签名提交并推送签名标签 |

[日常检查](https://github.com/runwove/runwove/blob/main/.github/workflows/checks.yaml)在主分支和拉取请求上运行。Node.js 24、26 分别按锁文件安装依赖，执行检查、构建、MCP 和独立安装测试。Node.js 24 还验证本机设置、临时界面、桌面唤起与作者流程。pnpm 版本仅从根目录的 `packageManager` 读取。

[发布流程](https://github.com/runwove/runwove/blob/main/.github/workflows/release.yaml)只由 `v*` 标签触发。复用日常检查后，在单独的发布任务重建并检查包内容。拒绝占位版本 `0.0.0`、标签与版本不一致、工作区版本不一致、公开包集合变化、运行依赖指向私有包和意外文件。四个包均核对 MIT 声明及许可文件。执行 `pnpm -r publish --access public --no-git-checks --tag "$tag"`，预发布版本用 `next`，稳定版本用 `latest`。

### 入口技能版本和分发

官方入口 Skill 在 [runwove/skills](https://github.com/runwove/skills) 独立维护。维护者先审核目标提交，再在主仓库执行 `pnpm skill:sync <完整提交SHA>`。默认读取同级 `../skills`，按指定 Git 提交取出三份普通文档，忽略工作目录改动和附带脚本。原有快照或锁文件已修改时停止。核对 `packages/cli/skill/` 与[版本记录](https://github.com/runwove/runwove/blob/main/packages/cli/src/skill-lock.json)的差异后一起提交。版本记录包含来源提交和统一 LF 换行后的逐文件 SHA-256。

CLI 包只附带 `SKILL.md`、`references/local-cli.md` 和 `references/local-mcp.md` 三份入口技能文档，启动脚本由安装命令在用户本机生成。工作流 ZIP 仍只携带该工作流声明的专业技能。[预览构建](https://github.com/runwove/runwove/blob/main/scripts/preview.ts)直接复用 CLI 内的快照。设置 `RUNWOVE_SKILL_SOURCE` 可额外核对本机技能目录。常规构建和安装均无需连接技能仓库，首次获取 npm 依赖可能需要联网。

### npm 受信发布

[首次发布](https://github.com/runwove/runwove/commit/4a950e7)由维护者手动完成，bumpp 同步版本到 `0.0.1`，没有推送版本标签。[runwove](https://www.npmjs.com/package/runwove)、[@runwove/schema](https://www.npmjs.com/package/@runwove/schema)、[@runwove/runtime-local](https://www.npmjs.com/package/@runwove/runtime-local)、[@runwove/mcp](https://www.npmjs.com/package/@runwove/mcp) 均为公开包。

四个包已逐一配置 [npm Trusted Publisher](https://docs.npmjs.com/trusted-publishers/)。GitHub Actions 仓库为 `runwove/runwove`，工作流文件名为 `release.yaml`，不绑定 Environment。npm 返回的权限包含直接发布和暂存发布。可执行 `npm trust list <包名> --json` 检查 `type`、`file`、`repository` 和 `permissions`。变更工作流文件名或仓库时，同步核对四个包的配置。

只有发布任务申请 OIDC 身份令牌。2027-01-02 首次通过[受信发布工作流](https://github.com/runwove/runwove/actions/runs/53244217465)发布签名标签 `v0.1.0-beta.0`。同日通过[第二次受信发布](https://github.com/runwove/runwove/actions/runs/53264594272)将四个包的 `next` 更新到 `0.1.0-beta.1`。[第三次受信发布](https://github.com/runwove/runwove/actions/runs/53299299580)对应签名标签 `v0.1.0-beta.2`，四个公开包同步发布到 `next`，`latest` 保留在 `0.0.1`。发布 CLI 不会部署 Cloud 服务。

发布后逐包核对来源提交、发布证明、版本标签和下载文件的 SHA-512。公共注册表的包与依赖索引可能先后生效，待四个包均可查询后，用全新缓存分别运行 `pnpm dlx runwove@next --version` 和 `pnpm dlx runwove --version`。另用独立用户目录安装目标版本，验证随包技能和订阅下载流程。

## 最小样例验证

2027-01-01 在 Linux x64、Node.js 26.13.0 和 pnpm 12.31.0 下，用临时项目验证上述依赖组合。依赖安装时禁用了生命周期脚本，未验证 Git 钩子安装。

- obuild 生成 `index.mjs` 和 `index.d.mts`，Node.js 能导入并调用导出函数。
- `vue-tsc --noEmit`、ESLint 和 Vitest 通过。ESLint 的上游样式插件提示三条规则已弃用，未影响检查结果。
- Vite 成功构建 Vue 单文件组件，产物 CSS 包含 UnoCSS 生成的文字颜色和字重。
- 在独立样例中禁用提交、打标签和推送后，bumpp 将根包和两个子包从 `0.0.1` 同步更新到 `0.0.2`。尚未运行正式发布工作流。
