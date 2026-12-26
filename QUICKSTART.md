# 客户端与编程 CLI 快速配置指南

所有客户端统一使用控制台 [api.aionxe.com](https://api.aionxe.com) 创建的 `sk-` 令牌。

---

## 1. Cherry Studio

1. 打开 Cherry Studio → 左下角 **设置 → 模型服务**。
2. 选择 **OpenAI**（或新增自定义 OpenAI 兼容服务商）。
3. 填写：
   - **API 密钥**：`sk-你的密钥`
   - **API 地址**：`https://api.aionxe.com/v1`（末尾必须带 `/v1`）
4. 点击 **获取模型** 或手动添加常用模型（如 `gpt-4o-mini`、`claude-sonnet-4-5`、`gemini-2.5-pro` 等）。
5. 点击 **检查** 验证连通性。

---

## 2. Cursor

1. 打开 Cursor → **Settings → Models**。
2. 在 **OpenAI API Key** 中填入 `sk-你的密钥`。
3. 开启 **Override OpenAI Base URL**，填入：
   ```text
   https://api.aionxe.com/v1
   ```
4. 点击 **Verify**，勾选你需要使用的模型即可。

---

## 3. Claude Code（Anthropic 原生协议）

> **注意**：`ANTHROPIC_BASE_URL` **不要**加 `/v1`。

**macOS / Linux：**
```bash
export ANTHROPIC_BASE_URL="https://api.aionxe.com"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
claude
```

**Windows PowerShell：**
```powershell
$env:ANTHROPIC_BASE_URL = "https://api.aionxe.com"
$env:ANTHROPIC_AUTH_TOKEN = "sk-你的密钥"
claude
```

---

## 4. Gemini CLI（Google 原生协议）

> **注意**：不要加 `/v1` 或 `/v1beta`。

```bash
export GOOGLE_GEMINI_BASE_URL="https://api.aionxe.com"
export GEMINI_API_KEY="sk-你的密钥"
gemini
```

---

## 5. ChatBox

1. 打开 ChatBox → **设置 → 模型提供方**。
2. 选择 **OpenAI API 兼容**。
3. 填入：
   - **API Host**：`https://api.aionxe.com`
   - **API 路径**：`/v1/chat/completions`（若软件只提供单一 Base URL 输入框，则填 `https://api.aionxe.com/v1`）
   - **API Key**：`sk-你的密钥`

---

## 6. 更多官方配置示例

完整文档与最新模型列表请访问：
- 官方文档：https://api.aionxe.com/docs/
- 模型广场：https://api.aionxe.com/pricing
- 返回首页：[README.md](./README.md)
