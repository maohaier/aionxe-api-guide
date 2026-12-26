# AionXe 双产品使用指南：网页对话订阅（`aionxe.com`）与 API 聚合网关（`api.aionxe.com`）

<p align="center">
  <img src="./assets/banner.jpg" alt="AionXe — 网页对话订阅与多模型 API 聚合网关" width="100%" />
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/网页对话订阅-aionxe.com-2563eb?style=for-the-badge" alt="AIONXE CHAT" /></a>
  <a href="https://api.aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/开发者API网关-api.aionxe.com-10b981?style=for-the-badge" alt="AionXe API Gateway" /></a>
  <a href="https://api.aionxe.com/guide"><img src="https://img.shields.io/badge/官方指南-星澜算枢-0f172a?style=for-the-badge" alt="星澜算枢" /></a>
  <a href="https://api.aionxe.com/docs/"><img src="https://img.shields.io/badge/开发文档-三协议接入-6366f1?style=for-the-badge" alt="开发文档" /></a>
</p>

<p align="center">
  <strong>先选对产品，再开始使用：我们提供两款完全独立的 AI 产品，分别面向「日常网页对话用户」与「开发者 / 编程工具用户」。</strong>
</p>

---

## 一眼分清两个产品（不要选错）

| 对比维度 | **产品一：`aionxe.com`（AIONXE CHAT）** | **产品二：`api.aionxe.com`（星澜算枢 API 网关）** |
| :--- | :--- | :--- |
| **一句话定位** | **开箱即用的网页版 AI 对话包月订阅** | **面向开发者与工具的多模型 API 聚合网关** |
| **适合人群** | 办公、写作、学习、日常提问，**不想折腾配置**的用户 | 开发者、**Cursor / Claude Code / Cherry Studio** 用户与研发团队 |
| **使用方式** | 浏览器打开即聊（`/chat`），支持 16 种界面语言与深浅色主题 | 创建 `sk-` 密钥，填入客户端、CLI 或代码 SDK 调用 |
| **计费方式** | **包月固定价（¥28.8–¥63/月）**，按 3 小时 / 5 小时次数额度使用 | **按量 / 按次 / 动态分档计费**，用多少扣多少，日志逐笔可查 |
| **能力范围** | 网页纯文本对话（GPT / Claude 系列；**暂不支持文件与图片附件**） | 原生兼容 OpenAI / Claude / Gemini 三协议 + 绘图/视频/音乐异步任务 |
| **直达入口** | 👉 [aionxe.com](https://aionxe.com/?utm_source=github) | 👉 [api.aionxe.com](https://api.aionxe.com/?utm_source=github) |

---

## 产品一：`aionxe.com` — AIONXE CHAT（网页对话包月订阅版）

如果你只是想**打开浏览器就直接用上 GPT 和 Claude 对话**，不想申请海外账号、不想折腾 API Key 或客户端配置，直接选 **`aionxe.com`**：

- **零配置即开即用**：注册登录后进入 `/chat` 即可对话，支持 16 种语言切换与深浅色主题。
- **套餐价格透明（包月固定费用）**：

| 套餐系列 | 档位与月费 | 包含额度（以官网实时展示为准） | 备注 |
| :--- | :--- | :--- | :--- |
| **GPT Plus** | Plus **¥28.8 / 月** | GPT-4o（40 次 / 3h）、GPT-5.6（20 次 / 3h） | 暂不支持文件与图片附件 |
| **GPT Plus** | Max **¥48.8 / 月** | GPT-4o（80 次 / 3h）、GPT-5.6（40 次 / 3h） | 暂不支持文件与图片附件 |
| **Claude Pro** | Pro **¥28.8 / 月** | Claude 3.5 Sonnet（45 次 / 5h）、Claude 4.8（20 次 / 5h） | 暂不支持文件与图片附件 |
| **Claude Pro** | Max **¥50 / 月** | Claude 3.5 Sonnet（100 次 / 5h）、Claude 4.8（40 次 / 5h） | 暂不支持文件与图片附件 |
| **Dual Flagship 双旗舰** | Pro 合集 **¥38.5 / 月** | 同时包含 **GPT Plus (Plus) + Claude Pro (Pro)** 全部权益 | 约 7 折，性价比最高 |
| **Dual Flagship 双旗舰** | Max 合集 **¥63 / 月** | 同时包含 **GPT Plus (Max) + Claude Pro (Max)** 全部权益 | 约 7 折，高频重度首选 |

> 立即前往：[https://aionxe.com](https://aionxe.com/?utm_source=github)

---

## 产品二：`api.aionxe.com` — 星澜算枢（开发者多模型 API 聚合网关）

如果你需要在 **Cursor、Claude Code、Codex CLI、Gemini CLI、Cherry Studio、ChatBox** 或自己的代码/产品里调用大模型 API，或者希望按真实用量弹性付费、需要多模态异步接口，请使用 **`api.aionxe.com`**：

### 核心能力与产品力
<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💻 AI 编程与 Agent 工作流</h3>
      原生适配 <strong>Cursor</strong>、<strong>Claude Code</strong>、<strong>Codex CLI</strong>、<strong>Gemini CLI</strong>、<strong>Cline</strong>、<strong>Roo Code</strong>。一行 Base URL 接入，自由切换顶级推理模型与高性价比快模型。
    </td>
    <td width="50%" valign="top">
      <h3>🔌 三协议原生兼容</h3>
      同时支持 <strong>OpenAI（Chat / Responses）</strong>、<strong>Claude Messages</strong>、<strong>Gemini v1beta</strong>，几乎零代码改动迁移现有项目。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 多模态与异步任务</h3>
      除文本对话与推理外，支持<strong>绘图、视频、音乐</strong>等异步任务接口与实时状态查询；控制台内置「聊天 → 游乐场」可零代码测试。
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ 透明计费与安全治理</h3>
      「模型广场」公开单价，「使用日志」逐笔核对 Token 与扣费；支持令牌额度上限、模型/IP 白名单、2FA 与 Passkey。
    </td>
  </tr>
</table>

### API 网关架构一览

```mermaid
flowchart LR
  subgraph Clients["客户端与研发工具"]
    C1["Cursor / Claude Code / Cline"]
    C2["Cherry Studio / ChatBox"]
    C3["Python / Node.js / cURL"]
    C4["控制台游乐场"]
  end

  subgraph Gateway["星澜算枢 API 网关 (api.aionxe.com)"]
    G1["统一 sk- 鉴权 · 限额 · 白名单"]
    G2["三协议适配：OpenAI / Claude / Gemini"]
    G3["实时日志与按量透明计费"]
  end

  subgraph Models["模型生态"]
    M1["OpenAI（GPT / o 系列）"]
    M2["Anthropic（Claude）"]
    M3["Google（Gemini）"]
    M4["DeepSeek / 绘图 / 音视频"]
  end

  C1 & C2 & C3 & C4 --> G1 --> G2 --> M1 & M2 & M3 & M4
  G2 --> G3
```

### 1 分钟接入 `api.aionxe.com`（4 步）
1. **注册登录**：[https://api.aionxe.com](https://api.aionxe.com/?utm_source=github)（支持邮箱、第三方快捷登录与 Passkey）。
2. **先测试再充值**：可在「聊天 → 游乐场」体验，或在下方联系客服领取**新用户测试体验金兑换码**。
3. **创建 `sk-` 令牌**：进入「API 令牌 → 添加」，选择分组并按需配置限额与白名单。
4. **按表填写 Base URL（避免 `404`）**：

| 接入场景 / 工具 | Base URL（接口地址） | 填写规则 |
| :--- | :--- | :--- |
| **OpenAI 兼容客户端 / SDK**（Cursor、Cherry Studio、ChatBox、Cline） | `https://api.aionxe.com/v1` | 末尾 **必须带** `/v1` |
| **Claude Code / Anthropic 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` |
| **Gemini CLI / Google 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` 或 `/v1beta` |

### 代码调用示例

**cURL**
```bash
curl https://api.aionxe.com/v1/chat/completions \
  -H "Authorization: Bearer sk-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"你好，请用一句话介绍自己"}]}'
```

**Python（`openai` SDK）**
```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-你的密钥",
    base_url="https://api.aionxe.com/v1",
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "用三点说明统一 AI 网关的好处"}],
)
print(resp.choices[0].message.content)
```

**Claude Code**
```bash
export ANTHROPIC_BASE_URL="https://api.aionxe.com"
export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"
claude
```

---

## 常见问题（FAQ）

<details>
<summary><strong>1. 我该选 <code>aionxe.com</code> 还是 <code>api.aionxe.com</code>？</strong></summary>
只想在网页里直接聊天、不折腾客户端和代码 → 选 <strong><code>aionxe.com</code></strong>（包月订阅，¥28.8/月起）；<br/>
需要接 Cursor、Claude Code、Cherry Studio、代码 SDK、或想按量弹性付费 / 用多模态异步接口 → 选 <strong><code>api.aionxe.com</code></strong>（星澜算枢 API 网关）。
</details>

<details>
<summary><strong>2. 两个平台的账号和额度是互通的吗？</strong></summary>
它们是两款独立产品，计费模型不同（网页包月订阅 vs API 按量/按次计费），账号与额度各自独立管理，请根据使用场景对应入口登录。
</details>

<details>
<summary><strong>3. <code>aionxe.com</code> 的网页对话支持上传文件和图片吗？</strong></summary>
根据当前页面说明，<code>aionxe.com</code> 网页订阅版目前暂不支持文件与图片附件；如需多模态或更灵活的客户端能力（如 Cherry Studio），建议使用 <code>api.aionxe.com</code>。
</details>

<details>
<summary><strong>4. API 网关可以先免费测试再充值吗？</strong></summary>
可以。注册 <code>api.aionxe.com</code> 后，联系下方客服即可领取测试体验金兑换码，满意后再按需充值。
</details>

---

## 延伸文档与客服支持

- 📘 **客户端与 CLI 配置全攻略**：[QUICKSTART.md](./QUICKSTART.md)（仅适用于 `api.aionxe.com`）
- 🛠️ **常见 HTTP 报错与排障手册**：[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
- 🌐 **官方入口**：
  - 网页对话包月订阅：[aionxe.com](https://aionxe.com/?utm_source=github)
  - API 网关控制台：[api.aionxe.com](https://api.aionxe.com/?utm_source=github)
  - 星澜算枢简介与二维码：[api.aionxe.com/guide](https://api.aionxe.com/guide)
  - 完整 API 文档：[api.aionxe.com/docs/](https://api.aionxe.com/docs/)
  - 模型广场与实时价格：[api.aionxe.com/pricing](https://api.aionxe.com/pricing?utm_source=github)
- 🎁 **新用户体验金 & 技术支持**：微信 `AIONXE_COM` ｜ QQ `3543526085`
- **品牌检索词**：`星澜算枢` / `AionXeAPI指南` / `AionXeRelay`
