# AionXe Dual-Product Guide: Web Chat Subscriptions (`aionxe.com`) & API Gateway (`api.aionxe.com`)

<p align="center">
  <img src="./assets/banner.jpg" alt="AionXe — Web Chat Subscriptions & Multi-Model AI API Gateway" width="100%" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/Web%20Chat%20Plans-aionxe.com-2563eb?style=for-the-badge" alt="AIONXE CHAT" /></a>
  <a href="https://api.aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/Developer%20API%20Gateway-api.aionxe.com-10b981?style=for-the-badge" alt="AionXe API Gateway" /></a>
  <a href="https://api.aionxe.com/en/guide"><img src="https://img.shields.io/badge/Official%20Guide-AionXeRelay-0f172a?style=for-the-badge" alt="AionXeRelay" /></a>
  <a href="https://api.aionxe.com/docs/"><img src="https://img.shields.io/badge/API%20Docs-3%20Protocols-6366f1?style=for-the-badge" alt="API Docs" /></a>
</p>

<p align="center">
  <strong>Pick the right product first: we offer two completely separate AI products — one for everyday web chat users, and one for developers and coding tools.</strong>
</p>

---

## Two Products at a Glance (Don't Mix Them Up)

| Aspect | **Product 1: `aionxe.com` (AIONXE CHAT)** | **Product 2: `api.aionxe.com` (AionXe / AionXeRelay API Gateway)** |
| :--- | :--- | :--- |
| **Positioning** | **Ready-to-use monthly web chat subscriptions** | **Multi-model API gateway for developers & tools** |
| **Best For** | Writing, learning, research, and daily chat **without setup** | Developers, **Cursor / Claude Code / Cherry Studio** users & teams |
| **How You Use It** | Open browser and chat (`/chat`), 16 UI languages & dark mode | Create an `sk-` API key and plug it into clients, CLIs, or SDKs |
| **Billing Model** | **Flat monthly plans (¥28.8–¥63/mo)** with 3h / 5h message quotas | **Pay-as-you-go / per-request / tiered**, logged per request |
| **Capabilities** | Web text chat (GPT / Claude; **file & image attachments not yet supported**) | Native OpenAI / Claude / Gemini APIs + async image / video / audio tasks |
| **Direct Link** | 👉 [aionxe.com](https://aionxe.com/?utm_source=github) | 👉 [api.aionxe.com](https://api.aionxe.com/?utm_source=github) |

---

## Product 1: `aionxe.com` — AIONXE CHAT (Monthly Web Chat Subscriptions)

If you simply want to **open a browser and chat with GPT and Claude** — skipping overseas registration, API keys, and client configuration — choose **`aionxe.com`**:

- **Zero setup**: Sign up, log in, and chat directly at `/chat` with 16 interface languages and dark/light theme support.
- **Transparent flat monthly pricing**:

| Plan Series | Tier & Price | Included Quota (subject to live site) | Notes |
| :--- | :--- | :--- | :--- |
| **GPT Plus** | Plus **¥28.8 / mo** | GPT-4o (40 times / 3h), GPT-5.6 (20 times / 3h) | File and image attachments not yet supported |
| **GPT Plus** | Max **¥48.8 / mo** | GPT-4o (80 times / 3h), GPT-5.6 (40 times / 3h) | File and image attachments not yet supported |
| **Claude Pro** | Pro **¥28.8 / mo** | Claude 3.5 Sonnet (45 times / 5h), Claude 4.8 (20 times / 5h) | File and image attachments not yet supported |
| **Claude Pro** | Max **¥50 / mo** | Claude 3.5 Sonnet (100 times / 5h), Claude 4.8 (40 times / 5h) | File and image attachments not yet supported |
| **Dual Flagship** | Pro Bundle **¥38.5 / mo** | Includes all **GPT Plus (Plus) + Claude Pro (Pro)** benefits | ~30% off — best value bundle |
| **Dual Flagship** | Max Bundle **¥63 / mo** | Includes all **GPT Plus (Max) + Claude Pro (Max)** benefits | ~30% off — best for heavy users |

> Visit now: [https://aionxe.com](https://aionxe.com/?utm_source=github)

---

## Product 2: `api.aionxe.com` — AionXeRelay (Developer Multi-Model API Gateway)

If you need to call AI models from **Cursor, Claude Code, Codex CLI, Gemini CLI, Cherry Studio, ChatBox**, or your own code/products — or want flexible pay-as-you-go billing and async multimodal APIs — use **`api.aionxe.com`**:

### Core Capabilities
<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💻 AI Coding & Agent Workflows</h3>
      Works natively with <strong>Cursor</strong>, <strong>Claude Code</strong>, <strong>Codex CLI</strong>, <strong>Gemini CLI</strong>, <strong>Cline</strong>, and <strong>Roo Code</strong>. One Base URL lets you switch between flagship reasoning and fast cost-effective models.
    </td>
    <td width="50%" valign="top">
      <h3>🔌 Three Native Protocols</h3>
      Supports <strong>OpenAI (Chat / Responses)</strong>, <strong>Claude Messages</strong>, and <strong>Gemini v1beta</strong> so you can migrate existing projects with minimal code changes.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Multimodal & Async Tasks</h3>
      Beyond chat and reasoning, supports asynchronous <strong>image, video, and music</strong> generation APIs with status polling — plus a built-in web Playground for no-code testing.
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Transparent Billing & Security</h3>
      Public pricing on the Model Plaza and per-request token logs under Usage Logs. Supports quota caps, model/IP allowlists, 2FA, and Passkey login.
    </td>
  </tr>
</table>

### API Gateway Architecture

```mermaid
flowchart LR
  subgraph Clients["Clients & Dev Tools"]
    C1["Cursor / Claude Code / Cline"]
    C2["Cherry Studio / ChatBox"]
    C3["Python / Node.js / cURL"]
    C4["Console Playground"]
  end

  subgraph Gateway["AionXeRelay API Gateway (api.aionxe.com)"]
    G1["Unified sk- Auth · Quotas · Allowlists"]
    G2["3 Protocols: OpenAI / Claude / Gemini"]
    G3["Real-Time Logs & Transparent Billing"]
  end

  subgraph Models["Model Ecosystem"]
    M1["OpenAI (GPT / o-series)"]
    M2["Anthropic (Claude)"]
    M3["Google (Gemini)"]
    M4["DeepSeek / Image / Video / Audio"]
  end

  C1 & C2 & C3 & C4 --> G1 --> G2 --> M1 & M2 & M3 & M4
  G2 --> G3
```

### 1-Minute Quick Start (`api.aionxe.com`)
1. **Sign up**: [https://api.aionxe.com](https://api.aionxe.com/?utm_source=github) (email, OAuth, and Passkey supported).
2. **Test before paying**: Try the web Playground, or contact support below for **free trial credits**.
3. **Create an `sk-` token**: Go to **API Tokens → Add**, pick a group, and set quota caps or allowlists as needed.
4. **Use the exact Base URL below (avoid `404`)**:

| Scenario / Tool | Base URL | Rule |
| :--- | :--- | :--- |
| **OpenAI-compatible clients / SDKs** (Cursor, Cherry Studio, ChatBox, Cline) | `https://api.aionxe.com/v1` | **Must include** `/v1` |
| **Claude Code / Anthropic native SDK** | `https://api.aionxe.com` | **Do NOT add** `/v1` |
| **Gemini CLI / Google native SDK** | `https://api.aionxe.com` | **Do NOT add** `/v1` or `/v1beta` |

### Code Examples

**cURL**
```bash
curl https://api.aionxe.com/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hello in one sentence."}]}'
```

**Python (`openai` SDK)**
```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-YOUR_KEY",
    base_url="https://api.aionxe.com/v1",
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "List three benefits of a unified AI gateway."}],
)
print(resp.choices[0].message.content)
```

**Claude Code**
```bash
export ANTHROPIC_BASE_URL="https://api.aionxe.com"
export ANTHROPIC_AUTH_TOKEN="sk-YOUR_KEY"
claude
```

---

## FAQ

<details>
<summary><strong>1. Should I choose <code>aionxe.com</code> or <code>api.aionxe.com</code>?</strong></summary>
If you just want to chat in a browser with zero setup → choose <strong><code>aionxe.com</code></strong> (monthly subscription from ¥28.8/mo).<br/>
If you need Cursor, Claude Code, Cherry Studio, SDK integration, pay-as-you-go billing, or async multimodal APIs → choose <strong><code>api.aionxe.com</code></strong> (AionXeRelay API Gateway).
</details>

<details>
<summary><strong>2. Are accounts and balances shared between the two platforms?</strong></summary>
No. They are two separate products with different billing models (flat monthly web chat subscription vs. pay-as-you-go API gateway). Accounts and balances are managed independently.
</details>

<details>
<summary><strong>3. Does <code>aionxe.com</code> support file or image uploads?</strong></summary>
Not currently. As noted on the live subscription page, file and image attachments are not yet supported on <code>aionxe.com</code>. For multimodal workflows or richer client features (e.g., Cherry Studio), use <code>api.aionxe.com</code>.
</details>

<details>
<summary><strong>4. Can I test the API gateway before topping up?</strong></summary>
Yes. After registering at <code>api.aionxe.com</code>, contact support below to claim free trial credits before deciding to top up.
</details>

---

## Further Docs & Support

- 📘 **Client & CLI Setup Guide**: [QUICKSTART.md](./QUICKSTART.md) (for `api.aionxe.com` only)
- 🛠️ **HTTP Error & Troubleshooting Guide**: [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
- 🌐 **Official Links**:
  - Monthly Web Chat Subscriptions: [aionxe.com](https://aionxe.com/?utm_source=github)
  - API Gateway Console: [api.aionxe.com](https://api.aionxe.com/?utm_source=github)
  - Official Guide & Contact: [api.aionxe.com/en/guide](https://api.aionxe.com/en/guide)
  - Full API Docs: [api.aionxe.com/docs/](https://api.aionxe.com/docs/)
  - Model Plaza & Live Pricing: [api.aionxe.com/pricing](https://api.aionxe.com/pricing?utm_source=github)
- 🎁 **Trial Credits & Technical Support**: WeChat `AIONXE_COM` ｜ QQ `3543526085`
- **Brand Identifiers**: `AionXeRelay` / `星澜算枢` / `AionXeAPI指南`
