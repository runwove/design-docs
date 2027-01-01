# 工作台如何运行和继续工作流

[架构总览](README.md) · [工作流规范](workflow-spec.md) · [权限边界](../2026-12-31-runwove-platform-design/05-trust.md)

用户说“执行视频制作工作流”，工作台应先说明找到的作者、版本与项目，随后只在需要用户提供信息、授权或审阅结果时打断。所有用户可见产物都回到发起任务的会话。

## 接入角色

- **Runwove Skill** 是工作台的一次性安装入口，维护在 `runwove/skills`。它负责引导工作台如何使用 Local，按需读取工作流和已解析的专业技能。
- **工作流包** 定义创作流程，可以内置领域技能或引用独立发布的版本。订阅更多工作流时，无需把它们的 Skill 全局安装到工作台。
- **CLI 与 MCP** 访问同一个本地运行时。优先使用宿主已经支持的接口，避免同时派发两次。只有 CLI 时也要能按项目 ID 查询状态和提交结果。
- **Connector** 供云端任务访问已授权设备能力。与当前会话调用 Local 的方向相反，首期不需要启动它。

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
    H->>U: 确认试音范围和预计费用
    U-->>H: 只批准第一段
    H->>L: 请求第一段试音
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
| 当前会话协作，首选 | 会话通过 MCP 或 CLI 领取任务、回交结果 | 复用用户对话和当前项目上下文。会话退出时保留检查点 |
| 工作台调用独立工作流 | 会话启动本地 Pipeline，运行时调用选定工具，按需使用已授权的 Provider 连接 | 需要另外配置的模型或工具必须事先展示 |
| 外部调度独立 Agent，后续 | 运行时通过授权适配器新建任务 | 对接 Codex Exec、SDK 或 WorkBuddy 官方接口。不能假设独立任务能访问现有对话 |

适配参考：[Codex MCP](https://developers.openai.com/codex/mcp/)、[Codex 非交互任务](https://developers.openai.com/codex/noninteractive/)、[WorkBuddy 连接器](https://wb.tencentbuddy.com/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector)、[WorkBuddy Open API](https://open.workbuddy.cn/docs/openapi)。接入时分别验证可用权限、工作区访问、媒体呈现和连续调用行为。工作台订阅能否用于外部调度不能预设。

## CLI 与 MCP 共用的操作语义

以下为 MCP 工具名建议，CLI 提供对应操作时沿用相同的结果结构。Local 只返回当前用户有权访问的内容。

| 操作 | 行为 |
| --- | --- |
| `workflow_search` / `workflow_get` | 优先项目固定版本、本地安装和已订阅项。名称冲突时展示作者和版本，未命中时不自动安装市场同名包 |
| `workflow_prepare` | 返回环境差异、能力缺口、候选工具、Provider 就绪状态和所需权限。安装批准绑定包摘要和计划，计划变化重新确认 |
| `workflow_run` | 校验项目和输入，创建运行，返回当前任务或阻塞原因。新建、继续同一项目必须区分 |
| `workflow_status` / `workflow_resume` | 查询或恢复当前修订的待办项。用户反馈和审批显式绑定产物版本 |
| `workflow_submit` | 工作台回交结构化结果或产物引用。Local 校验并落盘后返回下一步和最新修订号 |
| `workflow_result` / `workflow_cancel` | 读取产物清单或取消剩余工作。取消不清理已交付文件 |
| `skill_get` | 按当前阶段的别名读取已授权的内置或锁定版本技能 |

工作台只从 Local 获取当前项目可用的实现。多个兼容工具且没有明确选择时，列出服务、费用和数据去向。无兼容工具时说明缺失特性，不擅自换服务。匹配规则见[五类资源与组合方式](../2027-01-01-runwove-resources/README.md)。

工作台主动发起工具调用，Local 返回结果后结束本次请求。需要 AI 时返回 `waiting_host`，直到工作台主动提交。需要用户决定时返回 `waiting_user`。不要假设 MCP 会主动控制对话、自动连续执行或绕开宿主审批。

### 领取与交回示例

```json
{
  "runId": "run-42",
  "projectId": "flash-share",
  "status": "waiting_host",
  "stageId": "script",
  "requestId": "req-17",
  "revision": 3,
  "task": {
    "instructions": "根据已确认素材生成口播稿，向用户展示。",
    "skill": "writing",
    "expectedArtifact": "script"
  }
}
```

```json
{
  "runId": "run-42",
  "stageId": "script",
  "requestId": "req-17",
  "revision": 3,
  "artifacts": [
    {
      "id": "script-v1",
      "kind": "markdown",
      "title": "第一版口播稿",
      "path": "文稿.md",
      "mimeType": "text/markdown",
      "requiresReview": true
    }
  ]
}
```

身份由本地连接与已授权工作区确定，消息中的 ID 不能替代权限检查。Local 校验路径在项目范围内、文件存在且类型匹配，然后将状态更新到下一修订。相同请求和结果重复提交时返回原回执。旧修订提交不同内容时拒绝覆盖，要求重新读取状态。

## 会话展示与恢复

| 产物 | 在会话中优先展示 | 不能直接展示时 |
| --- | --- | --- |
| 资料、文稿、分镜 | 正文或分段摘要和原文链接 | 可打开的 Markdown 文件 |
| 图片、封面 | 内嵌图片及版本 | 工作台可访问的本地预览 |
| 音频、视频 | 试听或播放预览 | 本地播放器链接、工作台可读的文件路径 |
| 项目 ZIP、导出文件 | 文件名、格式、大小、下载入口 | 明确的交付目录和文件名 |

所有交付和待审核产物进入项目清单。临时缓存、密钥和调试日志不作为会话产物。远程工作台无法访问本机路径时提示限制，取得授权后才能转存或上传。

关闭会话时，已落盘的阶段和产物保留。切换工作台后，按项目 ID 重新授权项目目录，读取工作流版本、已确认稿、待审产物和最后一次调用状态。修改第一句时标记关联配音、字幕、画面时间轴和成片待复核，未受影响的素材继续使用。付费调用回执丢失时先对账，无法确认则等待用户决定，禁止盲目重试。
