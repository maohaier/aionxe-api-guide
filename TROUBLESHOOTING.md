# 常见报错与排障手册

遇到调用失败时，可对照下表快速定位原因。完整状态码说明见 [api.aionxe.com/docs/support/status-codes](https://api.aionxe.com/docs/support/status-codes)。

| HTTP 状态码 | 常见原因 | 排查与解决方法 |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | API Key 填写错误、含多余空格、或令牌已禁用/过期 | 重新从 [api.aionxe.com](https://api.aionxe.com)「API 令牌」复制完整 `sk-` 密钥，确认状态为启用 |
| **`403 Forbidden`** | 当前令牌分组无权调用该模型，或触发 IP/模型白名单 | 检查令牌绑定的分组与「模型白名单 / IP 白名单」设置 |
| **`404 Not Found`** | Base URL 末尾多加或少加了 `/v1`，或模型名拼写有误 | OpenAI 兼容填 `https://api.aionxe.com/v1`；Claude Code / Gemini CLI 填 `https://api.aionxe.com`（不加 `/v1`） |
| **`429 Too Many Requests`** | 请求并发过高、超过限流阈值或额度不足 | 降低并发、加指数退避重试，或在「钱包」核对剩余额度 |
| **`502` / `503`** | 上游模型节点短暂波动或超时 | 开启流式输出（`stream: true`），适当增大客户端超时时间，或切换备用分组 |

---

## 排查小贴士

1. **先用游乐场验证**：如果控制台「聊天 → 游乐场」可以正常回复，说明账号与模型本身正常，问题通常出在本地客户端的 Base URL 或模型名配置。
2. **核对使用日志**：每次调用在控制台「使用日志」都会记录请求模型、Token 消耗与状态，方便精准定位。
3. **需要人工协助**：请访问 [api.aionxe.com/guide#contact](https://api.aionxe.com/guide#contact) 获取最新客服方式。
