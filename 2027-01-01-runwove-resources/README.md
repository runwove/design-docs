# Runwove 的五类资源与组合方式

2027-01-01 · 资源分工与演进方向已确定。清单字段、资源名和工具特性均为设计示例，尚未发布或实测。

[设计总览](../2026-12-31-runwove-platform-design/README.md) · [视频工作流清单](../2026-12-31-runwove-host-first/workflow-spec.md) · [工作台协作](../2026-12-31-runwove-host-first/workbench.md) · [权限边界](../2026-12-31-runwove-platform-design/05-trust.md)

## 谁负责什么

| 资源 | `kind` | 作者定义 | 视频制作示例 |
| --- | --- | --- | --- |
| Workflow | `workflow` | 任务目标、输入输出、阶段、依赖、审核和返工方式 | 从选题到交付成片 |
| Skill | `skill` | 给工作台使用的专业方法、示例和模板 | 如何断句、怎样检查读音 |
| Capability | `capability` | 可版本化的调用契约，规定输入、输出、行为和可选特性 | `speech.synthesize` 接受文稿，返回音频 |
| Tool | `tool` | 实现一种或多种能力的可执行操作 | MiniMax 配音工具、本地 FFmpeg 封装 |
| Provider | `provider` | 服务接入方式、账号配置和凭据使用规则 | MiniMax 服务连接，供配音、克隆等工具复用 |

以“先听第一段”为例，当前会话按工作流找到待审稿，参考配音 Skill 处理停顿，向 Local 请求语音合成。Local 根据项目绑定选择工具，检查用户批准的文本和费用。工具通过 Provider 使用获准账号，音频由 Local 登记后回到会话。克隆新音色与合成整片都需要各自的授权。

```mermaid
flowchart LR
    H[当前会话与入口 Skill] --> W[视频工作流]
    W -->|按阶段读取| S[配音 Skill]
    W -->|声明需求| C[speech.synthesize]
    C -->|Local 匹配并绑定| T[配音工具]
    T -->|使用已授权连接| P[MiniMax Provider]
    T -->|登记试听文件| A[本地项目]
    A -->|展示产物| H
```

一个能力可以有多个工具实现，一个工具可以实现多个能力。工具可以封装 HTTP、内置操作、本地 CLI、受控脚本、MCP 或宿主已开放的操作。多个工具可共用一个 Provider，纯本地工具可以独立运行。用户在本机创建的连接和凭据属于用户，发布 Provider 包只分发接入实现和配置声明。

官方入口 Skill 在 `runwove/skills` 单独维护。领域 Skill 保留原生 `SKILL.md` 和相对资源路径，可直接内置，也可由导入器补齐包元数据。工作台按需读取，不全局安装每个领域 Skill。Skill 可以建议使用某种能力，不能决定执行权限。

## 同一套清单，三种复用方式

五类包共用 `runwove.yaml`、版本、来源校验、依赖解析、权限检查和分发机制。目录或 ZIP 的根清单用 `schemaVersion` 标记格式，用 `kind` 选择校验规则。公开版本以发布者命名空间、`name` 和 `version` 定位，校验实际类型及内容摘要。Capability 是可引用的契约，用户安装的是实现它的工具。

**按能力选择（通用工作流首选）。** 作者声明必须满足的条件，可推荐实现。下面的别名直接使用能力 ID。需要多个同类绑定时可用其他别名，另填 `capability` 指明 ID。

```yaml
requires:
  capabilities:
    speech.synthesize:
      version: ^1.0.0
      features: [custom-voice, word-timestamps]
      recommended: ["@runwove/minimax-speech"]
```

**包内附带。** 直接引用包内路径，适合作者自用的模板、技能和专用工具。读取入口时不执行脚本。

```yaml
skills:
  writing: ./skills/writing/SKILL.md
tools:
  render:
    entry: ./tools/render.ts
    runtime: node
```

若要独立发布写稿 Skill，可用以下清单指向原有入口。其他工作流只需引用这个版本。

```yaml
schemaVersion: 1
kind: skill
name: video-writing
version: 1.0.0
entry: ./SKILL.md
```

**依赖已发布资源。** 在独立发布开放后，按类型和别名引用精确版本。只有依赖特定实现时才用 `tool` 限定绑定。此时仍要校验契约、特性和权限。下例为另一种配音方案，不能与上面的同名别名重复声明。

```yaml
dependencies:
  skills:
    writing: "@imba97/video-writing@1.0.0"
  tools:
    narration: "@runwove/minimax-speech@1.0.0"
  workflows:
    cover: "@imba97/video-cover-production@1.0.0"
requires:
  capabilities:
    speech.synthesize:
      version: ^1.0.0
      features: [custom-voice, word-timestamps]
      tool: narration
```

`dependencies.packages` 继续表示代码依赖清单和包管理器锁文件。Runwove 资源按 `skills`、`tools`、`workflows`、`providers`、`capabilities` 分组。同类资源的别名在包内和外部依赖之间必须唯一。拒绝重名、类型不符、越界和循环引用。推荐项不自动加入依赖。

## 一次能力匹配

以下三个清单节选演示同一次调用。官方定义通用能力 ID，第三方能力使用作者命名空间。能力契约的版本与实现包版本独立演进。

```yaml
schemaVersion: 1
kind: capability
name: speech.synthesize
version: 1.0.0
inputs:
  text: { type: string, required: true }
  voice: { type: string, required: false }
  speed: { type: number, required: false }
outputs:
  audio: { type: file }
  duration: { type: number, unit: seconds }
features:
  custom-voice:
    description: 使用已激活的个人音色，调用时须提供 voice
  word-timestamps:
    outputs:
      words: { type: array, items: { text: string, start: number, end: number }, unit: seconds }
```

```yaml
schemaVersion: 1
kind: tool
name: minimax-speech
version: 1.0.0
dependencies:
  providers:
    minimax: "@runwove/minimax@1.0.0"
provides:
  speech.synthesize:
    version: 1.0.0
    features: [custom-voice, word-timestamps]
    provider: minimax
    entry: ./src/synthesize.ts
```

```yaml
schemaVersion: 1
kind: provider
name: minimax
version: 1.0.0
config:
  apiKey:
    type: secret
    scope: user
    title: MiniMax API Key
    required: true
```

1. Local 先读取项目固定的实现。新建项目时检查已安装工具，按能力 ID、契约版本范围、全部必需特性和作者的显式限制筛选。还要核对选定模型的实际支持情况。能生成音频但缺少词级时间戳的工具无法满足此例。
2. 有多个候选时优先复用用户已选且仍获授权的实现。选择不明确时展示来源、费用和数据去向。没有匹配项时说明缺口，提供兼容的推荐项和安装计划。首期仅核对已知实现，完整目录自动匹配后置。
3. 进入配音前再检查连接和音色。选择 MiniMax 时，本地配置页按 Provider 声明请求 Key，工作台只看到是否就绪。已有连接可复用，每个工作流的调用范围分别授权。关闭配音时跳过该能力及其配置。
4. 调用前检查权限和费用。结果按契约校验，包括启用特性要求的输出。缺少时间戳时报告不兼容，保留回执和已有音频，不能自动改用其他服务重试付费调用。

### 哪些内容跟随包，哪些留在项目

| 位置 | 保存内容 |
| --- | --- |
| 作者的清单和 `workflow.lock` | 能力要求、显式依赖及其传递依赖的精确版本和摘要。契约范围不等于工具版本范围 |
| 本地项目 | 工作流固定版本、实际选用的契约与工具版本、实现摘要、模型选择、连接引用、产物和回执 |
| 本机凭据存储 | 账号秘密值和授权记录。迁移到其他设备时重新绑定，不随工作流或项目 ZIP 导出 |

恢复时先核对原绑定。实现下架、授权失效或用户主动换工具时，列出差异和受影响产物，重新确认后再继续。更换配音工具可能需要重新选音色、复核字幕和时间轴，已确认的文稿可保留。

## 开放顺序

| 阶段 | 范围 |
| --- | --- |
| 1 · 验证视频工作流 | Host 工作流、领域 Skill、内置工具及少量官方能力与 Provider。先用模拟回执验证绑定、审阅和恢复 |
| 2 · 独立分发 | 开放 Skill、Tool、Provider 独立发布、安装、授权和依赖锁定 |
| 3 · 组合与发现 | 支持第三方能力标准、跨目录自动匹配与工作流组合。能力目录列出契约、兼容工具和验证情况 |
| 4 · 商业授权 | 按资源提供许可、交易和作者收益。能力契约暂不单独收费 |

资源共用注册中心。用户可以按用途查找工作流、技能、工具和服务，开发者可按契约查找实现。上述顺序描述资源支持范围，执行模式见[架构决策](../2026-12-31-runwove-host-first/README.md)，商业化另按[五期路线](../2026-12-31-runwove-platform-design/06-business.md)评估。
