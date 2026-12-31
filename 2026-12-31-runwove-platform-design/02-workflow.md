# 工作流格式与分发

[返回总览](README.md) · Workflow Specification 设计草案

工作流的最小单元是可以接受输入、执行一组步骤并返回结果的定义。作者可以独立发布它，也可以在另一个工作流中把它当成一个步骤。输入和输出是复用边界，内部提示词和文件结构可以随版本调整。

## 一个可独立阅读的单文件示例

```yaml
schemaVersion: 1
name: video-script
version: 1.0.0
title: 视频口播稿
description: 根据主题和素材写一版可审阅的口播稿
license: MIT
inputs:
  topic:
    type: string
    title: 主题
    required: true
  material:
    type: string
    title: 参考素材
    required: true
requires:
  writing:
    capability: ai.chat
    features: [text]
permissions:
  inference: [writing]
steps:
  - id: draft
    uses: ai.chat
    binding: writing
    with:
      system: 只根据用户提供的素材写口播稿。缺失的事实标记为待核实。
      prompt: |
        主题：{{ inputs.topic }}
        素材：{{ inputs.material }}
  - id: review
    uses: human.review
    with:
      text: "{{ steps.draft.text }}"
outputs:
  script:
    type: string
    value: "{{ steps.review.text }}"
```

假定用户传入主题“局域网文件分享”和一段已验证的操作步骤。`draft` 返回草稿，`review` 展示可编辑文本。用户确认后，`script` 是最终确认的文字。用户拒绝时，本次运行终止，不导出草稿。平台可将文本直接导出为 Markdown。示例中的许可证仅用于说明字段。

## 作者交付哪些文件

一个 YAML 可以完成简单任务。需要多份提示词、样式或子工作流时，使用项目目录，ZIP 根目录直接包含 `workflow.yaml`。

```text
video-kit/
├── workflow.yaml
├── README.md
├── LICENSE
├── skills/writing/SKILL.md
├── prompts/outline.md
├── workflows/research.yaml
├── schemas/material.json
├── assets/template.html
└── examples/input.json
```

| 字段 | 规则建议 |
| --- | --- |
| `schemaVersion`、`name`、`version` | 格式版本独立于内容版本。作者命名空间由平台根据登录身份确定 |
| `title`、`description`、`license` | 公开发布要求说明用途和许可。作者身份、发布时间由服务端填充 |
| `inputs`、`outputs` | 声明类型和字段，可补充默认值、枚举、必填项、表单提示。文件值采用资源引用 |
| `requires`、`permissions` | 声明能力、模型特性与权限。没有需求也应显式声明空集合 |
| `steps` | 步骤 ID 唯一且稳定。每步声明操作、数据来源及必要的能力绑定 |
| `skills`、`dependencies` | 可选，引用包内 Skill、子工作流或注册中心版本 |
| `triggers`、`settings` | 可选，后续支持自动触发和用户偏好。安装时不自动启用计划任务 |
| 文档、示例、图标、模板 | 可选，限制类型和大小。文件仅按声明的用途读取 |

## 组合已有工作流

下面是父工作流的局部定义。父流程先整理素材，再运行已发布的写稿工作流。父流程需要提供匹配的输入、能力绑定和授权。

```yaml
dependencies:
  script: "@author/video-script@1.0.0"
steps:
  - id: research
    uses: ./workflows/research.yaml
    with:
      material: "{{ inputs.material }}"
  - id: write
    uses: workflow.call
    with:
      workflow: script
      inputs:
        topic: "{{ inputs.topic }}"
        material: "{{ steps.research.summary }}"
outputs:
  article:
    type: string
    value: "{{ steps.write.script }}"
```

- 发布时检查输入输出类型、未声明的能力、循环依赖、递归深度和引用权限。父流程显式映射输入，子流程只获得运行所需字段。
- 平台生成 `workflow.lock`，包含依赖的精确版本、内容摘要和传递依赖。首期可只支持精确版本，后续允许作者在源文件写版本范围。
- 升级依赖需生成新版本、展示权限差异并重新授权。已下架的高风险依赖允许被紧急禁用，运行时给出具体原因，禁止静默换版。
- `{{ ... }}` 只允许访问输入和已完成步骤的公开字段。整字段引用保留类型，字符串插值只接收标量。禁止执行任意 JavaScript、访问环境变量或递归解析素材中的表达式。

## 开发、发布、存储、执行

| 阶段 | 形式 | 负责方 |
| --- | --- | --- |
| 开发 | 单个 YAML 或目录 | 作者用编辑器、CLI 或 SDK 编写 |
| 分发 | YAML、标准 ZIP，未来支持 Git 导入 | 作者上传，平台接收 |
| 入库 | 标准化 JSON、依赖锁和分离的资源 | 平台校验后发布不可变版本 |
| 执行 | 固定版本的计划及按需读取的资源 | Runtime 解释执行，Connector 收到单次能力请求 |

**云端发布时由注册中心解压，Connector 只处理单次能力请求。** 上传进入私有暂存区，校验包结构、文件和依赖后再提交发布记录。任何一步失败都不产生可见版本，临时资源按期清理。相同内容可复用解析结果。大包转隔离任务或明确拒绝。详见[安全边界](05-trust.md)。

云端步骤需要本地处理资源时，只提供该步有权使用的资源引用及短期访问授权。用户也可在 Runwove Local 独立导入 YAML 或 ZIP，由本地运行时校验并加载。两种模式沿用 ZIP 扩展名。

## 执行语义

- 依赖按上下游关系执行。首期顺序执行，支持子流程、人工等待和失败恢复。并行、条件、循环、批处理逐步增加，并限制最大展开步数。
- 运行固定定义、锁文件、输入快照和能力绑定。平台记录运行 ID、步骤路径、尝试次数、结果引用与用量。
- 等待 AI 和人工审批时持久化状态。重试网络错误前先核对已有结果。拒绝授权、参数错误和预算耗尽均需停止或等待处理。
- 取消后不再调度后续步骤。已发送的模型请求尽力取消，已产生费用和已完成的外部操作需要明确告知。
- 局部重跑创建带来源的执行分支。仅复用未受影响且仍有权访问的结果。外部发布、付款等副作用不得从缓存重放。

## 编程接口演进

默认命令 `pnpm dlx runwove` 启动本地 Web 应用。子命令和联网要求见[仓库边界、包职责与 CLI](../2026-12-31-runwove-repositories-and-cli/README.md)。TypeScript SDK 计划提供 `defineWorkflow`、`defineSkill`、`defineTool`。声明式部分可编译为同一份执行计划，任意用户代码需要独立沙箱。首期 YAML 执行器不加载上传的脚本。
