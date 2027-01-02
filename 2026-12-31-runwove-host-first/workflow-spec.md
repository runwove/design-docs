# 工作流包规范 v1 草案

[架构总览](README.md) · [五类资源与组合方式](../2027-01-01-runwove-resources/README.md) · [会话协作](workbench.md) · [Pipeline 示例](../2026-12-31-runwove-platform-design/02-workflow.md)

工作流是可安装、可版本化、具有输入与交付约定的工作方法。作者负责说明运行所需的环境、用户要提供的内容、执行方式及预期结果。使用者决定安装到哪里、使用哪些服务和允许访问哪些资源。

## 从已有工程起草工作流

作者在会话里指定原工程与目标，工作台核对可信 CLI 实际支持的命令。使用 `runwove import <原工程> --output <新目录> --name <包名> --json` 预览。默认以当前目录为原工程、同级的 `<工程目录名>-workflow` 为新目录。已有包走 `validate` 或 `dev`，下游用户安装已封装的工作流走 `install`。

1. **识别线索**。只看根目录的 `AGENTS.md`、`CLAUDE.md`、`README.md`、`package.json`，`scripts/` 直接子文件、包清单指向的有限脚本入口和 `.agents/skills/<别名>/SKILL.md`。不递归遍历素材目录，不读取环境变量值或 `.env`，不安装依赖、不执行原工程代码、不联网。跳过链接和特殊文件。
2. **预览**。`found` 给出候选项和警告。`files` 是文件名与待写入内容的完整映射，`saved` 为假。Node.js 版本范围可进入环境声明，工具先列为可选。pnpm 版本只作参考。常见环境变量引用仅保留标识，少量已知普通配置生成为字符串，其他按私密字段处理。没有默认值，作者需复核作用域和必填条件。静态匹配可能漏掉动态引用或命中注释。
3. **确认保存**。作者核对来源、目录、字段、权限和技能后，工作台向相同命令追加 `--allow <planId>`。Local 重新读取候选文件，核对路径、内容摘要与生成结果。输出父目录必须存在。禁止覆盖现有目标、写回原工程或导入含 `.runwove` 的目录。先在同级临时目录验证完整草稿，再移入新目录并返回 `saved: true`。
4. **补全与试跑**。初始草稿以 `goal` 为输入，包含方案和交付两个阶段。每个合法的技能别名有独立占位文件。原文、脚本、依赖和权限不会自动迁移。作者与工作台将允许分享的方法改写为专业步骤，替换或移除占位内容，确定具体交付物和审核点。先用 `dev <目录> --once --input goal=测试目标` 检查，再调试、校验、试跑和打包。发布前逐项核对包内文件。

当前实现每个枚举目录最多 512 项、单文件读取上限 512 KiB、候选内容合计上限 4 MiB、技能最多 32 项、脚本候选最多 128 项、配置候选最多 64 项。这些是作者导入时的限制，独立于工作流包格式。

## 文件约定

```text
video-production/
├── runwove.yaml             # Local 读取的包清单
├── WORKFLOW.md              # Host 读取的协作指引
├── README.md                # 用户说明、外部服务和费用
├── LICENSE
├── skills/
│   ├── writing/SKILL.md
│   └── narration/SKILL.md
├── views/setup.yaml         # 可选的参数界面
├── tools/render.ts          # 经过授权的本地工具
├── templates/分镜.md
├── assets/
├── package.json
├── pnpm-lock.yaml           # 工具依赖锁
└── workflow.lock            # 锁定显式资源依赖及传递依赖
```

以目录开发，也可以打成标准 ZIP，根目录直接包含一个 `runwove.yaml`。包内路径相对清单解析。`WORKFLOW.md` 描述阶段、完成条件、用户介入和返工方式。`SKILL.md` 描述当前阶段用到的专业做法。官方 Runwove Skill 单独安装，不复制到每个工作流里。

### 工作流和运行产物的边界

作者从独立源目录打包工作流，只选择清单、协作指引、已声明的技能、界面、工具、模板、静态资源和必要的说明与锁文件。禁止将用户项目目录当作工作流源目录。`artifacts` 和 `outputs` 描述产物规格，不是打包时选取文件的规则。

每次运行的输入、文稿、分镜、成片 MP4 和审阅记录保存在用户本机。工作台按项目提供本地预览和交付，工作流发布、更新和订阅均不携带这些数据。视频流程以交付本机成片为终点。其他工作流如有独立的文件归档需求，须声明归档能力，由用户明确发起和选择文件，归档结果也不进入工作流包。

### 打包前检查

作者试跑完成后，由工作台在当前会话执行 `pack <源目录> --check --json`，列出实际入包的相对路径 `files`、未压缩总字节数 `bytes` 和内容摘要 `digest`。与安装预览使用同一种按路径和内容计算的摘要。检查不写 ZIP、不安装依赖、不执行作者脚本、不访问网络。日常调试仍允许未完善的技能。

- `ready` 为假时退出码为 2。根据 `findings` 提示路径、问题类别和修正方法。检查空技能、仍保留导入占位说明的技能、超过工作台 256 KiB 读取上限的技能，以及当前本地依赖准备不支持的清单和锁文件。后续阶段的依赖一并检查。
- 检查范围包括显式引用的文件和自动收录的根目录 `README.md`、`LICENSE`、`workflow.lock`。检测到常见明文凭据或私钥标记时，每个文件只返回首次命中的行号，不返回原文。修正后重新检查。规则可能漏检或误报，作者还需核对文件名、正文、媒体和分发许可，不能把用户产物写进资源声明。
- 工作台按作者意图执行 `pack <源目录> --output <新ZIP> --allow <digest>`。摘要变化后重新展示清单。直接打包可省略摘要，同样检查写入快照的内容。检查失败、已有同名输出或超过 ZIP 大小上限均不交付新包。命令或数据错误和生成失败使用退出码 1。
- 完成后在会话返回本机文件路径。公开发布是单独操作，需要另外检查身份、许可、命名空间和权限。

### 可选界面

`views` 将 ID 映射到 `views/` 下的 YAML 文件，使用平台组件。界面只能绑定已声明字段和本次运行的指定产物。组件、生命周期及提交边界见[按需交互与发布者界面](../2027-01-01-runwove-local-web/README.md)。

### 作者调试

1. `runwove init [目录]` 生成以提纲和短文为例的最小 Host 模板。可以初始化已有目录，遇到重名文件、同名符号链接或用户项目目录会停止，不覆盖原文件。
2. `runwove dev [目录]` 读取源包并启动单独的本地工作台。页面显示当前阶段指引、输入和配置、产物规格、将要安装的文件与权限以及校验日志。监听清单和已声明文件，编辑出错时暂停创建。表单修改仅重新做环境和参数检查。命令行可用 `--once --json` 读取一次检查结果。
3. 确认调试时重新核对计划和包内容。调试目录按源目录的真实路径分开，调试版本按包摘要固定。作者可以反复修改同一个清单版本，旧项目继续使用之前的快照。工作台负责生成实际文件，CLI 与 MCP 通过调试服务给出的 `RUNWOVE_HOME` 访问调试项目。选取后续阶段不能替代必需的上游交付。
4. 退出后保留本地调试项目。按[打包前检查](#打包前检查)核对后，从原始源目录执行 `pack`，使用清单中的正式版本，用户的本地安装与调试版本互不覆盖。

## 示例：视频制作

下例演示清单字段，引用的文件由作者提供。配音要求工具支持个人音色和词级时间戳，推荐 MiniMax 工具，允许用户选择满足相同要求的实现。示例使用已激活的个人音色，创建新克隆音色应有独立的素材授权、配置和付费确认。

```yaml
schemaVersion: 1
kind: workflow
name: video-production
version: 1.0.0
title: 视频制作工作流
description: 在当前工作台完成写稿、试音、审片和交付
license: MIT
runtime:
  mode: host
entry: ./WORKFLOW.md

environment:
  node: ">=24"
  packageManager: pnpm@12.14.0
  tools:
    - { name: ffmpeg, required: true, stage: render }
    - { name: ffprobe, required: true, stage: render }
dependencies:
  packages:
    manifest: ./package.json
    lockfile: ./pnpm-lock.yaml

skills:
  writing: ./skills/writing/SKILL.md
  narration: ./skills/narration/SKILL.md
tools:
  render:
    entry: ./tools/render.ts
    runtime: node

requires:
  capabilities:
    speech.synthesize:
      version: ^1.0.0
      features: [custom-voice, word-timestamps]
      recommended: ["@runwove/minimax-speech"]
      requiredWhen: { voiceMode: synthesize }
      stage: narration

config:
  creatorName:
    type: string
    scope: user
    title: 创作者名称
    required: false
  voiceMode:
    type: string
    scope: project
    title: 配音方式
    enum: [synthesize, none]
    default: synthesize
  voiceId:
    type: string
    scope: project
    title: 已激活的音色 ID
    requiredWhen: { voiceMode: synthesize }
    stage: narration
  voiceSpeed:
    type: number
    scope: workflow
    title: 配音语速
    default: 1.2
  outputDirectory:
    type: directory
    scope: project
    title: 视频输出目录
    required: false

inputs:
  topic: { type: string, title: 视频主题, required: true }
  material: { type: string, title: 参考素材, required: false }
permissions:
  filesystem:
    read: [user-selected, project]
    write: [project]
  tools: [render]
  capabilities: [speech.synthesize]
artifacts:
  script: { type: markdown, title: 视频文稿 }
  storyboard: { type: markdown, title: 分镜 }
  voicePreview: { type: audio, title: 配音试听, required: false }
  cover: { type: image, title: 封面 }
  preview: { type: video, title: 审片预览 }
  final: { type: video, title: 成片 }
outputs:
  video: { type: file, artifact: final }
```

对应的 `WORKFLOW.md` 由作者用自然语言编写。下面是与清单配套的节选。

```markdown
# 视频制作

## script
根据 topic 和已有素材，用 writing 技能整理文稿。把文稿展示在会话里，
确认后再做分镜。信息不足时先向用户核实。

## storyboard
提供分镜总览，标出缺失素材，确认后再进入配音。

## narration
关闭配音时跳过本阶段。核对语音合成工具、账号就绪状态与音色，
说明试音范围与预计费用。获准后只试第一段，在当前会话交付 voicePreview。
用户认可音色且批准整片费用后，再处理余下部分。

## render
检查 FFmpeg 和 FFprobe，调用获准的 render 工具。展示封面和审片预览。
确认后交付本机的 final 文件和保存路径。修改文稿时先列出受影响的音频和画面。
公开投稿另行授权。
```

阶段 ID 供界面、配置和进度记录引用。此处采用稳定的二级标题作为 Host 指引约定。自然语言不具备权限控制能力。安装、付费、文件访问和发布检查由实际执行端落实。

## 字段与校验

| 字段 | 规则 |
| --- | --- |
| `schemaVersion`、`kind`、`name` | 包清单必填，工作流使用 `kind: workflow`。规范版本和内容版本分离。命名空间由发布者登录身份确定 |
| `version`、`title`、`description`、`license` | 本地开发时可选，公开发布前补齐。`author`、`icon`、`tags` 为展示元数据 |
| `runtime.mode` | 包清单必填，取 `host`、`pipeline` 或 `hybrid`。宿主不支持时应提示缺少的能力 |
| `entry` / `steps` | Host 必须提供包内 Markdown 入口。Pipeline 以步骤为准。Hybrid 通过显式 `host.task` 指向局部指引。避免同一执行有两套控制逻辑 |
| `environment`、`dependencies.packages` | 系统工具、运行时、包管理器、安装所需清单与锁文件。指定阶段时允许延后检查 |
| `dependencies` 下的 `skills`、`tools`、`workflows`、`providers`、`capabilities` | 按类型引用独立资源。外部依赖锁定精确版本，子工作流也可用包内路径。递归解析后写入 `workflow.lock`，拒绝循环和越界引用 |
| `skills`、`tools`、`resources` | 按别名映射包内技能、可执行工具和静态资源。内容与执行权限分开 |
| `config`、`inputs` | 作者声明长期配置与本次输入。工作台可以从对话提取输入，Local 验证后再用 |
| `requires.capabilities` | 以能力 ID 或别名声明契约版本和必需特性。`recommended` 推荐工具，`tool` 指定必须使用的工具别名。支持 `stage` 和 `requiredWhen` |
| `permissions` | 声明最大请求范围。调用能力时需另外核对选定实现请求的权限、网络目的地和用户授权 |
| `artifacts`、`outputs` | 前者列出过程中会交付和审阅的文件或内容，后者是调用方可依赖的稳定结果。输出引用须存在且类型兼容 |
| `limits`、`onError`、`ui` | 可选，分别描述预算、失败策略和呈现偏好。不得放宽宿主限制 |

简单 Pipeline 可直接用一个 YAML 或等价 JSON 文件，单文件含 `steps` 且无 `entry` 时可推断 `kind: workflow` 和 Pipeline 模式。对早期 `workflow.yaml` 使用单文件读取方式。旧版子流程别名规范化为 `dependencies.workflows`。多文件包只认根清单，避免双入口。Markdown 单文件转单次 AI 任务、TypeScript SDK 编译和 Git 依赖留待后续讨论。

### 配置生命周期

| 声明 | 范围 | 示例 |
| --- | --- | --- |
| `config` + `scope: user` | 个人配置，跨包复用需要逐包授权 | 服务凭据引用、创作者名称 |
| `config` + `scope: workflow` | 该用户对这个工作流的长期偏好 | 语速、配音模型 |
| `config` + `scope: project` | 某一个创作项目 | 画幅、输出目录、使用的音色 |
| `inputs` | 单次运行 | 视频主题、本次修改要求 |

- 每个配置项声明类型、作用域和用户可读标题。支持 `description`、`default`、`enum`、范围校验、`required` 和 `requiredWhen`。未指定必填规则时默认可选，条件必填与无条件必填不能同时声明。
- `inputs` 与 `config` 均可用 `stage` 声明所需阶段。未声明阶段的必填项在所有阶段检查。作者应把多个阶段共用的输入留作共享输入。例如 `audience: { type: string, title: 目标读者, required: true, stage: write }` 表示提纲不依赖读者选择。若提纲也依赖读者，应去掉 `stage`。
- 有待审产物时先完成审阅。存在有效审批时，禁止改动共享输入或已有有效审批的阶段输入。其他阶段的专属输入仍可补充。重复传入相同的值不算改动。一次请求同时包含受限变更和其他输入或配置时，整次拒绝。配置变更按影响范围使对应产物及其下游审批失效。
- 当 `voiceMode` 为 `synthesize` 时，`narration` 阶段需要语音合成能力和音色 ID。关闭配音后跳过两项检查。条件只读取已解析的普通配置，拒绝未知字段、循环条件和脚本表达式。启动时可预告后续缺项，只阻塞当前依赖它的阶段。
- 普通类型可使用 `string`、`number`、`integer`、`boolean`、`array`、`object`。文件和目录由用户选择。`secret`、`credential`、`provider` 分别表示本地密钥、授权凭据引用和服务绑定。
- 选择明确值后依次考虑本次授权的覆盖值、对应作用域已保存的值和作者默认值。秘密值禁止静态默认值、模板插值和回显。`env` 只指定获准工具调用时的变量名，不赋予脚本读取全局环境或整个配置文件的权利。
- [本机实现](../2027-01-01-runwove-local/README.md#工作流默认配置)支持用户主动把项目中的工作流级普通值存为当前固定版本的新项目默认值。更换版本或安装来源需要重新选择。个人配置跨包复用仍待实现。
- 作者定义配置要求。示例中 `voiceId` 和 `voiceSpeed` 分别映射到合成请求的 `voice` 和 `speed`。选择 MiniMax 后，Local 根据 Provider 声明检查必填的 API Key，允许复用已授权的连接。若作者限定某个服务，可指定工具依赖，并声明对应的 `provider` 类型配置。
- 优先通过可信 Provider 代理访问 MiniMax。若工具必须直接读取密钥，应在授权前说明具体工具、版本及用途。密钥仅经本地安全入口填写，不进入模型上下文、配置快照、日志、工作流 ZIP 和项目备份。已配置与授权可用分别判断。

## 安装与升级

1. **解析来源**。按作者、包名、固定版本和摘要命中缓存。订阅下载需有效授权。校验来源与注册中心摘要，用户自行导入的包显式标注来源。
2. **安全暂存**。下载后检查路径、数量、类型和展开体积，再安全解压。读取清单不运行脚本。校验入口、引用、锁文件和权限。详见[安全边界](../2026-12-31-runwove-platform-design/05-trust.md)。
3. **预检环境**。先按能力契约和必需特性筛选工具，检查项目绑定，未匹配时说明缺口。识别已满足项、可隔离安装项、需用户处理的系统工具、可推迟的服务配置。展示安装来源、版本、磁盘影响、脚本及权限。缺 FFmpeg 时可先完成文稿。
4. **受控安装**。确认后按锁文件准备包专属环境，默认禁用任意安装钩子。系统级变更、需要额外授权的脚本分别确认。无法限制权限时停止该操作，禁止让模型直接执行来自包的任意安装命令。
5. **激活与回滚**。验证运行环境后再切换版本。失败保留旧版及项目。升级前展示新增权限、依赖和配置差异，凭据不可自动转授。安装成功不代表用户批准试音、整片配音或发布。

### 产物和输出

每个输出选择 `artifact` 或 `value` 之一。Host 在交付前检查要求的产物和审阅状态。流程中间产物也要在会话中展示。支持文本、Markdown、图片、音频、视频、压缩包等类型，实际文件登记 ID、修订号、相对路径、MIME、所属阶段和上游输入。重做时保留原版，失效审批不得复用。消息格式见[工作台协作协议](workbench.md)。
