# ACQN Sub2API 配合 CC Switch 调用 Claude Code

本文介绍如何让 Claude Code 通过 CC Switch 调用 ACQN Sub2API 中转站中的 GPT 模型。

ACQN 中转站只提供 OpenAI 格式，Claude Code 原生使用 Anthropic Messages 格式，因此不能把 Claude Code 直接指向中转站。正确方式是让 CC Switch 在本机完成双向协议转换。

## 一、调用链路

```text
Claude Code
    ↓ Anthropic Messages 请求
CC Switch 本地代理（默认 http://127.0.0.1:15721）
    ↓ 转换为 OpenAI Responses 或 Chat Completions
ACQN Sub2API（https://api.acqn.net/v1）
    ↓ OpenAI 格式响应
CC Switch 转换回 Anthropic 响应
    ↓
Claude Code
```

关键配置如下：

| 项目 | 内容 |
| --- | --- |
| 中转站 OpenAI Base URL | `https://api.acqn.net/v1` |
| CC Switch 供应商 Base URL | `https://api.acqn.net` |
| 推荐 API 格式 | `OpenAI Responses API（需转换）` |
| 兼容 API 格式 | `OpenAI Chat Completions（需转换）` |
| 认证字段 | `ANTHROPIC_AUTH_TOKEN` |
| CC Switch 本地代理 | 必须开启 |
| Claude 应用接管 | 必须开启 |

> **不要在 Claude Code 的配置中直接填写 `https://api.acqn.net/v1`。** Claude Code 不会自动把 Anthropic 请求转换成 OpenAI 请求，必须经过 CC Switch 本地代理。

## 二、准备工作

开始前请准备：

1. 已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)。
2. 已安装最新版 [CC Switch](https://github.com/farion1231/cc-switch/releases/latest)。
3. 已从 ACQN 中转站后台创建 API Key。
4. 已确认 API Key 所属分组可以调用至少一个 GPT 模型。

API Key 通常以 `sk-` 开头。不要把 API Key 发送到聊天群、截图、代码仓库或公开日志中。

## 三、添加 Claude Code 供应商

1. 打开 CC Switch。
2. 在顶部应用列表中选择 **Claude Code**。
3. 点击右上角的 **+**。
4. 选择添加应用专属供应商。
5. 预设选择 **自定义**。
6. 填写以下配置。

| 配置项 | 填写内容 |
| --- | --- |
| 名称 | `ACQN GPT` |
| API Key | 中转站后台生成的 API Key |
| Base URL / 端点地址 | `https://api.acqn.net` |
| API 格式 | `OpenAI Responses API（需转换）` |
| 认证字段 | `ANTHROPIC_AUTH_TOKEN` |
| 完整 URL 端点模式 | 关闭 |

这里填写的是地址前缀。CC Switch 会根据 API 格式自动请求：

```text
https://api.acqn.net/v1/responses
```

如果中转站中的目标模型不支持 Responses API，则把 API 格式改为：

```text
OpenAI Chat Completions（需转换）
```

CC Switch 随后会请求：

```text
https://api.acqn.net/v1/chat/completions
```

两种格式都需要本地代理和 Claude 应用接管。对于 GPT-5、Codex 或其他原生支持 Responses API 的模型，优先使用 Responses API；只有在 Responses 调用报端点或协议不支持时，才切换到 Chat Completions。

## 四、配置 GPT 模型映射

填写 API Key 和 Base URL 后，点击模型输入框旁的 **获取模型**。CC Switch 会尝试访问：

```text
https://api.acqn.net/v1/models
```

模型 ID 以中转站后台或接口实际返回为准。不要根据网页显示名称猜测模型 ID。

因为 Claude Code 会按不同任务请求 Sonnet、Opus、Haiku、Fable 等角色模型，而中转站只有 GPT 模型，所以必须建立模型映射。

建议把所有角色映射到同一个确认可用的 GPT 模型：

| CC Switch 字段 | 填写内容 |
| --- | --- |
| 默认模型 / 兜底模型 | 实际可用的 GPT 模型 ID |
| Sonnet 模型 | 同一个 GPT 模型 ID |
| Opus 模型 | 同一个 GPT 模型 ID |
| Haiku 模型 | 同一个 GPT 模型 ID |
| Fable 模型 | 同一个 GPT 模型 ID |

例如，中转站模型列表中实际返回的模型 ID 是 `你的GPT模型ID`，则所有模型字段都填写：

```text
你的GPT模型ID
```

这样 Claude Code 发出的主对话、后台子任务、快速任务和高级任务都会被 CC Switch 改写为中转站实际存在的 GPT 模型，避免出现 `model not found`。

## 五、保存并启用供应商

1. 点击 **保存**。
2. 返回 Claude Code 供应商列表。
3. 找到 `ACQN GPT`。
4. 点击供应商卡片上的 **启用**。

此时只是选中了上游供应商，协议转换还没有开始。接下来必须启动本地代理。

## 六、启动本地代理并接管 Claude

1. 点击 CC Switch 主界面右上角的 **Proxy / 代理** 按钮。
2. 点击 **启动代理**。
3. 确认代理地址为：

   ```text
   http://127.0.0.1:15721
   ```

4. 在应用接管列表中打开 **Claude** 开关。
5. 确认代理状态正常，并且当前 Claude 供应商显示为 `ACQN GPT`。

开启 Claude 接管后，CC Switch 会备份 Claude Code 原配置，并把 Claude Code 的 Base URL 临时改为本地代理：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:15721"
  }
}
```

这是正常现象。真实的中转站地址、API Key、API 格式和模型映射由 CC Switch 保存并用于转发。

> 使用 Claude Code 期间必须保持 CC Switch 运行、本地代理已启动、Claude 接管已开启。关闭代理后，OpenAI 格式转换将停止。

## 七、测试 Claude Code

关闭已有的 Claude Code 进程，然后打开一个新终端，在无敏感内容的临时目录中运行：

```powershell
claude
```

进入 Claude Code 后发送：

```text
只回复：连接成功
```

能够正常返回内容，说明以下环节均已生效：

- Claude Code 已连接 CC Switch 本地代理。
- Claude 应用接管已启用。
- Anthropic 请求已转换为 OpenAI 请求。
- API Key 和 GPT 模型有效。
- OpenAI 响应已转换回 Claude Code 可识别的格式。

## 八、直接测试中转站

如果 Claude Code 调用失败，可以先绕过 CC Switch，直接测试中转站的 OpenAI 接口。

### 方法一：测试 Responses API

将模型 ID 改为中转站实际开放的 GPT 模型：

```powershell
$apiKey = "sk-你的API-Key"
$model = "你的GPT模型ID"
$headers = @{
  "Authorization" = "Bearer $apiKey"
}
$body = @{
  model = $model
  input = "只回复 OK"
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri "https://api.acqn.net/v1/responses" `
  -Method Post `
  -Headers $headers `
  -ContentType "application/json" `
  -Body $body
```

如果该请求成功，CC Switch 中应选择 `OpenAI Responses API（需转换）`。

### 方法二：测试 Chat Completions

```powershell
$apiKey = "sk-你的API-Key"
$model = "你的GPT模型ID"
$headers = @{
  "Authorization" = "Bearer $apiKey"
}
$body = @{
  model = $model
  messages = @(
    @{
      role = "user"
      content = "只回复 OK"
    }
  )
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri "https://api.acqn.net/v1/chat/completions" `
  -Method Post `
  -Headers $headers `
  -ContentType "application/json" `
  -Body $body
```

如果 Responses 失败而 Chat Completions 成功，CC Switch 中应选择 `OpenAI Chat Completions（需转换）`。

## 九、常见问题

### 1. Claude Code 仍然请求 `/v1/messages`

Claude Code 向 CC Switch 本地代理请求 `/v1/messages` 是正常的。需要检查的是 CC Switch 向中转站发出的上游请求：

- Responses 模式应请求 `https://api.acqn.net/v1/responses`。
- Chat Completions 模式应请求 `https://api.acqn.net/v1/chat/completions`。

可以在 CC Switch 代理面板中开启日志进行确认。

### 2. 中转站收到的是 Anthropic 格式

原因通常是没有完成协议转换。

检查：

- 供应商 API 格式不能选择 `Anthropic Messages（原生）`。
- CC Switch 本地代理必须处于运行状态。
- 代理面板中的 Claude 应用接管必须开启。
- 当前启用的 Claude 供应商必须是 `ACQN GPT`。

### 3. 返回 404

检查上游请求地址：

- Responses：`https://api.acqn.net/v1/responses`
- Chat Completions：`https://api.acqn.net/v1/chat/completions`

供应商 Base URL 建议填写 `https://api.acqn.net`，并关闭完整 URL 端点模式。

### 4. 返回 `401` 或 `INVALID_API_KEY`

检查：

- API Key 是否完整，前后是否带有空格或换行。
- 使用的是 ACQN 中转站 API Key，而不是 Claude 官方 Key 或登录密码。
- API Key 是否已被删除、禁用或过期。
- 认证字段是否选择 `ANTHROPIC_AUTH_TOKEN`，以便上游使用 `Authorization: Bearer`。

### 5. 返回 `model not found` 或 `invalid model`

原因通常是模型 ID 不存在，或者某个 Claude 角色仍在使用原始 Claude 模型名。

处理：

1. 从中转站后台复制准确的 GPT 模型 ID。
2. 检查默认、Sonnet、Opus、Haiku、Fable 全部模型映射。
3. 重新保存并启用供应商。

### 6. Responses API 不可用

先使用本文中的 Responses 命令直接测试。如果返回端点不支持、协议不兼容或目标模型不支持 Responses，请把 CC Switch 的 API 格式改为 `OpenAI Chat Completions（需转换）`，然后重新启用供应商。

### 7. 返回 `402`、余额不足或额度不足

登录中转站后台检查余额、套餐有效期、API Key 分组权限和模型倍率。

### 8. 返回 `429`、并发限制或速率限制

当前请求数、RPM、TPM 或账户并发已达到限制。等待正在运行的任务结束后重试，或调整中转站的额度和并发配置。

### 9. 本地连接被拒绝或代理无法启动

检查：

- CC Switch 是否仍在运行。
- 本地代理是否已启动。
- `15721` 端口是否被其他程序占用。
- 修改代理端口后，是否先保存再重新启动代理。

### 10. 普通聊天可用，但工具调用失败

确认目标 GPT 模型和中转通道支持 Tool Calling、流式响应以及所选 OpenAI 协议。Responses 与 Chat Completions 的工具调用结构不同，遇到兼容问题时可以切换另一种 API 格式测试。

## 十、安全提示

- 使用中转站时，请求内容会经过中转服务。处理私有代码、凭据或商业数据前，请确认其隐私政策和日志保留规则。
- 不要把 API Key 写入项目源码、提交到 Git，或粘贴到公开问题中。
- API Key 泄露后应立即在中转站后台删除并重新创建。
- 建议为不同设备或成员分别创建 API Key，便于停用、限额和审计。
- CC Switch 本地代理建议仅监听 `127.0.0.1`，不要无必要地开放到局域网。

## 参考资料

- [CC Switch：添加供应商与 API 格式](https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/zh/2-providers/2.1-add.md)
- [CC Switch：代理服务与格式转换](https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/zh/4-proxy/4.1-service.md)
- [CC Switch：代理功能指南](https://github.com/farion1231/cc-switch/blob/main/docs/guides/proxy-guide-zh.md)
- [Sub2API 项目说明](https://github.com/Wei-Shaw/sub2api/blob/main/README_CN.md)

