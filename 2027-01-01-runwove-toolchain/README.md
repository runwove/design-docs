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

| 命令 | 计划行为 |
| --- | --- |
| `pnpm lint` / `pnpm lint:fix` | 执行 ESLint，提交前由 simple-git-hooks 调用 nano-staged 检查暂存文件 |
| `pnpm typecheck` | 递归执行各包的类型检查，库和 CLI 运行 `tsc --noEmit`，Vue 应用运行 `vue-tsc --noEmit` |
| `pnpm test` | 执行 `vitest run` |
| `pnpm check` | 顺序执行类型检查、Lint 和测试 |
| `pnpm build` | 用 `pnpm -r run build` 调度，分别执行 obuild 和 Web 构建 |
| `pnpm release` | 用 `bumpp -r` 统一更新版本，确认版本变更后提交并推送版本标签 |

发布工作流由 `v*` 标签触发。CI 按锁文件安装，执行检查和构建，核对待发布 npm 包内容，再执行 `pnpm -r publish --access public --no-git-checks`。仓库根、内部应用和不对外发布的包设为 `private: true`。普通分支推送不发布 npm 包。首次正式发布前还需要验证 npm 授权、版本标签和从打包产物启动 CLI 的完整流程。

## 最小样例验证

2027-01-01 在 Linux x64、Node.js 26.13.0 和 pnpm 12.31.0 下，用临时项目验证上述依赖组合。依赖安装时禁用了生命周期脚本，未验证 Git 钩子安装。

- obuild 生成 `index.mjs` 和 `index.d.mts`，Node.js 能导入并调用导出函数。
- `vue-tsc --noEmit`、ESLint 和 Vitest 通过。ESLint 的上游样式插件提示三条规则已弃用，未影响检查结果。
- Vite 成功构建 Vue 单文件组件，产物 CSS 包含 UnoCSS 生成的文字颜色和字重。
- 在独立样例中禁用提交、打标签和推送后，bumpp 将根包和两个子包从 `0.0.1` 同步更新到 `0.0.2`。尚未运行正式发布工作流。
