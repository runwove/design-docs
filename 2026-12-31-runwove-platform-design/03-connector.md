# 云端调度扩展：能力与连接器

[返回总览](README.md) · Capability Specification 与 Connector Protocol 草案

## 云端接入方式

首期采用[工作台协作](../2026-12-31-runwove-host-first/workbench.md)。当前会话可承担智能任务，Local 也可通过工具使用已配置的 Provider。下面仅描述未来由云端发起的调用，无需为运行本地工作流启动 Connector。

[npmx 的 CLI](https://github.com/npmx-dev/npmx.dev/blob/main/cli/src/cli.ts) 在本地启动服务，网页通过带凭据的请求访问[限定的 npm 操作](https://github.com/npmx-dev/npmx.dev/blob/main/cli/src/server.ts)。Runwove 借鉴它的启动体验。为了支持跨设备和关闭网页后继续执行，建议由 Connector 主动建立到平台的 WSS 连接。

| 接法 | 使用方式 | 约束与取舍 |
| --- | --- | --- |
| Connector 主动连接平台 | 可选云端方案。用户电脑调用本地模型或自行配置的 API | 设备需要在线；云端参与转发输入和结果 |
| 浏览器直连本地 HTTP | 云端网页直连本机的备选方案 | 受[本地网络访问权限](https://developer.chrome.com/blog/local-network-access)及[页面生命周期](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)影响 |
| 服务端托管用户授权 | 用户授权平台使用其模型额度 | 适合无人值守任务，需凭据托管、撤销和预算机制。可参考 [OpenRouter OAuth](https://openrouter.ai/docs/guides/overview/auth/oauth) |
| 远程自建模型 | 通过用户控制的适配器访问远程推理服务 | 明确网络边界、认证、可用性和费用归属 |

## 首次配对云端设备

目标命令为 `pnpm dlx runwove connect`，目前仅为交互设计。建议采用类似 [OAuth 设备授权流程](https://www.rfc-editor.org/rfc/rfc8628.html) 的配对方式。

1. CLI 申请短期设备配对会话，显示验证网址和短码，长凭据保留在设备端。
2. 用户在已登录的浏览器确认工作空间、设备名和允许提供的能力。配对码一次性使用，过期或拒绝即失效。
3. Connector 获得可撤销的设备身份，建立 WSS 连接并上报协议版本、模型和可用能力。凭据不放在公开链接、日志或工作流定义中。
4. 网站显示在线状态和可运行的工作流。后续可在手机上选择已配对电脑。解绑立即拒绝新任务并撤销连接凭据。

## 能力契约

与本地共用[五类资源与组合方式](../2027-01-01-runwove-resources/README.md)。设备只上报获准工具实际支持的契约版本和特性。Tool 执行操作，Provider 提供服务连接。平台按工作流要求筛选，设备按用户绑定再次检查。上报工具和服务标识时不发送凭据。

```json
{
  "protocolVersion": 1,
  "deviceId": "device-01",
  "capabilities": [
    {
      "id": "ai.chat",
      "version": "1.0.0",
      "tool": "local-chat",
      "provider": "local-model",
      "models": [
        { "id": "writer", "features": ["text", "structured-output"] }
      ]
    }
  ]
}
```

每类能力另定义请求和响应 Schema、权限、超时、是否支持流式输出与取消、用量统计和副作用。平台依据工作空间、权限、在线状态、特性和用户选择筛选设备。找不到兼容实现时，执行前说明缺口。

**模型和 Agent 分开。** 模型提供 `generate`，输出文本、结构化结果或工具调用建议。Agent 的 `execute` 可能访问文件和工具，必须单独声明并授权。Connector 原型可先接一个可控的本地模型，如 [Ollama](https://docs.ollama.com/api/chat)，再增加兼容 API。Codex、Claude Code、MCP 服务和其他本地能力需要分别验证接口、账号授权及隔离方式。个人订阅是否能用于第三方任务不能预设。

## 从请求到恢复

```mermaid
sequenceDiagram
    participant U as 浏览器
    participant W as 工作流运行时
    participant D as 设备 Durable Object
    participant C as Connector
    U->>W: 选择版本、设备和模型，确认预算
    W->>D: 持久化并派发 draft 请求
    D->>C: invoke
    C-->>D: accepted
    Note over W: 等待该次推理结果
    C-->>D: result 或 error
    D->>W: 持久化结果并发送完成事件
    W->>U: 展示可编辑草稿
    U->>W: 确认审稿
    W-->>U: 返回 Markdown 产物
```

一次派发的最小示意如下，平台从登录会话校验工作空间和设备归属。模型密钥由 Connector 本地读取。

```json
{
  "type": "invoke",
  "runId": "run-01",
  "stepId": "draft",
  "requestId": "req-01",
  "capability": "ai.chat",
  "model": "writer",
  "timeoutMs": 120000,
  "payload": {
    "messages": [
      { "role": "system", "content": "只使用提供的素材，缺失事实标记为待核实。" },
      { "role": "user", "content": "主题：局域网文件分享。素材：用户选择文件后获得局域网链接。" }
    ]
  }
}
```

| 消息或情况 | 双方行为 |
| --- | --- |
| `register` / `heartbeat` | 注册能力、协商版本、更新在线状态。尽量减少会唤醒休眠对象的心跳 |
| `invoke` / `accepted` | 派发前保存请求。设备按 `requestId` 去重，确认接收后再执行 |
| `progress` / `result` / `error` | 进度可合并。结果先持久化，再通知工作流并应答设备。过大的结果只传引用 |
| `cancel` / 超时 | 停止调度并尽力取消。迟到结果只用于核对状态，不推进已结束任务 |
| 设备断线 | 恢复后对账进行中和已完成的请求。原请求重发沿用 ID；用户明确重跑才分配新 ID |
| 完成事件早到或重复 | 以持久化记录为准。进入等待前查已有结果，通知失败可重发，消费时核对运行、步骤、请求和终态 |
| 已调用模型但响应丢失 | 标记结果未知。优先查询 Provider 状态，无法确认时提醒可能重复计费，由用户决定是否重试 |

初期状态建议为 `queued → running → waiting_device / waiting_ai / waiting_user → running → succeeded`，另有 `failed`、`cancelled`、`expired` 终态。设备离线时可等待重连、主动换绑或取消。切换到其他模型或付费云端必须取得适用授权。

## 连接器的边界

Connector 的首版只开放用户显式选择的推理能力。Connector 不解释 YAML，不解压 ZIP，不接收通用 shell 指令。后续允许扩展文件、Git、FFmpeg 或本地 MCP 时，以单独插件注册能力，设备侧独立检查授权。平台公共计算节点可以复用协议，但身份、队列和数据范围必须与个人设备隔离。
