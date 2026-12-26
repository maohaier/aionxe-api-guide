# AionXe API Gateway 使用指南（星澜算枢 / `api.aionxe.com` & `aionxe.com`）

[![Official Guide](https://img.shields.io/badge/Guide-api.aionxe.com%2Fguide-059669)](https://api.aionxe.com/guide)
[![API Docs](https://img.shields.io/badge/Docs-api.aionxe.com%2Fdocs-0f172a)](https://api.aionxe.com/docs/)
[![Main Site](https://img.shields.io/badge/Platform-aionxe.com-2563eb)](https://aionxe.com)

> **一个账号、一把 `sk-` 密钥，统一调用 OpenAI、Claude、Gemini 等主流大模型。**  
> 本仓库提供 **AionXe (`aionxe.com`)** 与 **AionXe API 聚合网关 (`api.aionxe.com`，中文检索词：星澜算枢)** 的完整接入教程、防 404 Base URL 对照表与常见排障手册。

## 平台导航（快速访问）

| 平台 / 入口 | 地址 | 说明 |
| :--- | :--- | :--- |
| **AionXe 主站** | https://aionxe.com | 产品门户与服务入口 |
| **API 聚合网关控制台** | https://api.aionxe.com | 注册登录、创建 `sk-` API 令牌、网页游乐场、使用日志与透明计费 |
| **官方系统简介页（国内直连）** | https://api.aionxe.com/guide | 新手快速了解平台能力、定价说明与测试额度领取方式 |
| **完整官方文档** | https://api.aionxe.com/docs/ | 接口协议、客户端配置、错误码表与安全规范 |
| **模型广场与透明价格** | https://api.aionxe.com/pricing | 实时查看各模型分组单价与计费方式 |
| **English Guide** | https://api.aionxe.com/en/guide | Unified multi-model AI API gateway guide (AionXeRelay) |

> **提示**：如部分网络环境下访问 GitHub 较慢，可直接访问国内直连说明页 [api.aionxe.com/guide](https://api.aionxe.com/guide) 或 [api.aionxe.com/docs/](https://api.aionxe.com/docs/)。

## 核心能力

- **三协议原生兼容**：支持 **OpenAI（Chat / Responses）**、**Claude Messages**、**Gemini v1beta**，以及绘图 / 视频 / 音乐等异步任务接口。
- **零代码上手**：登录后即可在控制台「聊天 → 游乐场」直接对话测试模型效果与响应速度。
- **主流客户端 & 编程 CLI 全兼容**：开箱适配 **Cursor、Claude Code、Cherry Studio、ChatBox、Codex CLI、Gemini CLI**。
- **账单透明可控**：公开展示单价与使用日志；支持令牌限额、模型/IP 白名单、2FA 与 Passkey。

## Base URL 防 404 对照表（必看）

| 接入场景 / 工具 | Base URL（接口地址） | 填写注意事项 |
| :--- | :--- | :--- |
| **OpenAI 兼容客户端 / SDK**（Cherry Studio、ChatBox、Cursor 等） | `https://api.aionxe.com/v1` | 末尾 **必须带** `/v1` |
| **Claude Code / Anthropic 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` |
| **Gemini CLI / Google 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` 或 `/v1beta` |

## 代码调用示例

### cURL
```bash
curl https://api.aionxe.com/v1/chat/completions \
  -H "Authorization: Bearer sk-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"你好"}]}'
```

### Python（openai SDK）
```python
from openai import OpenAI
client = OpenAI(api_key="sk-你的密钥", base_url="https://api.aionxe.com/v1")
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

### Claude Code
```bash
export ANTHROPIC_BASE_URL=https://api.aionxe.com
export ANTHROPIC_AUTH_TOKEN=sk-你的密钥
claude
```

## 交流与技术支持
- 接入排障或申请测试体验金：https://api.aionxe.com/guide#contact
- 微信：`AIONXE_COM` ｜ QQ：`3543526085`
- 专属检索词：`星澜算枢` / `AionXeAPI指南` / `AionXeRelay`
