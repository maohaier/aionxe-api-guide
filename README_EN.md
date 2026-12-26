# AionXe API Gateway — Unified Multi-Model AI API Platform (`api.aionxe.com` & `aionxe.com`)

<p align="center">
  <img src="./assets/banner.jpg" alt="AionXe Unified Multi-Model AI API Gateway" width="100%" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://api.aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/Console-api.aionxe.com-10b981?style=for-the-badge" alt="Console" /></a>
  <a href="https://api.aionxe.com/en/guide"><img src="https://img.shields.io/badge/Official_Guide-AionXeRelay-0f172a?style=for-the-badge" alt="Guide" /></a>
  <a href="https://api.aionxe.com/pricing?utm_source=github"><img src="https://img.shields.io/badge/Pricing-Transparent_Billing-2563eb?style=for-the-badge" alt="Pricing" /></a>
  <a href="https://api.aionxe.com/docs/en/"><img src="https://img.shields.io/badge/Docs-API_Reference-6366f1?style=for-the-badge" alt="Docs" /></a>
</p>

<p align="center">
  <strong>One account. One <code>sk-</code> key. Native compatibility with OpenAI, Claude, Gemini, and DeepSeek.</strong><br/>
  Built for AI coding workflows, desktop clients, multimodal generation, and production engineering teams.
</p>

---

## Why AionXe Instead of Managing Multiple Providers?

| Pain Point | Separate Provider Accounts | **AionXe (`api.aionxe.com`)** |
| :--- | :--- | :--- |
| **Account & Key Setup** | Multiple signups, separate cards, isolated keys | **One account, one `sk-` key** across all major models |
| **Protocol Differences** | Rewrite SDK code for each provider | **Native OpenAI, Claude & Gemini protocols** — drop-in switch |
| **Cost Visibility** | Scattered bills across dashboards | **Public pricing table + per-request real-time token logs** |
| **Security & Control** | Shared raw keys with hard-to-cap spend | **Per-token quota caps, model/IP allowlists, 2FA & Passkey** |
| **Multimodal & Async Jobs** | Separate APIs for chat, image, video, audio | **Unified gateway** for chat, reasoning, image, video & music tasks |
| **Onboarding Risk** | High upfront commitment | **Built-in Web Playground + free trial credits for new users** |

---

## What Can You Build & Run With AionXe?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💻 AI Coding &amp; Agent Workflows</h3>
      Drop-in backend for <strong>Cursor</strong>, <strong>Claude Code</strong>, <strong>Codex CLI</strong>, <strong>Gemini CLI</strong>, <strong>Cline</strong>, and <strong>Roo Code</strong>. Switch between flagship reasoning and fast coding models without touching your workflow.
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ Desktop &amp; Personal Productivity</h3>
      Ready out of the box for <strong>Cherry Studio</strong>, <strong>ChatBox</strong>, <strong>NextChat</strong>, and <strong>LobeChat</strong>. Test prompts instantly in the zero-code <strong>Web Playground</strong> right after signing in.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Multimodal Creation &amp; Async Tasks</h3>
      Unified endpoints for text generation, code completion, image generation, video generation, and audio/music async workflows—with real-time status polling and usage tracking.
    </td>
    <td width="50%" valign="top">
      <h3>🏢 Production Apps &amp; Team Operations</h3>
      Issue scoped API tokens per project or teammate with hard spend limits, model allowlists, IP restrictions, and live call logs—complete with 2FA (TOTP) and Passkey security.
    </td>
  </tr>
</table>

---

## Architecture Overview

```mermaid
flowchart LR
  subgraph Clients["Your Tools & Apps"]
    C1["Cursor / Cline / Claude Code"]
    C2["Cherry Studio / ChatBox"]
    C3["Python / Node.js / cURL"]
    C4["Web Playground"]
  end

  subgraph Gateway["AionXe API Gateway (api.aionxe.com)"]
    G1["Unified Auth & Rate Control<br/>(sk- key · quotas · allowlists)"]
    G2["Protocol Adapter<br/>OpenAI · Claude · Gemini"]
    G3["Real-time Logs & Billing"]
  end

  subgraph Models["Upstream AI Models"]
    M1["OpenAI (GPT / o-series)"]
    M2["Anthropic (Claude)"]
    M3["Google (Gemini)"]
    M4["DeepSeek & Multimodal"]
  end

  C1 --> G1
  C2 --> G1
  C3 --> G1
  C4 --> G1
  G1 --> G2 --> M1 & M2 & M3 & M4
  G2 --> G3
```

---

## Platform Directory

| Resource | URL | Description |
| :--- | :--- | :--- |
| **AionXe Portal** | [aionxe.com](https://aionxe.com) | Main product site and service portal |
| **API Console** | [api.aionxe.com](https://api.aionxe.com/?utm_source=github) | Sign in, create `sk-` keys, Web Playground, billing & logs |
| **Official Overview (EN)** | [api.aionxe.com/en/guide](https://api.aionxe.com/en/guide) | Complete feature overview, Base URL table & trial credit guide |
| **Official Overview (中文)** | [api.aionxe.com/guide](https://api.aionxe.com/guide) | 星澜算枢 — 中文官方简介与接入指南 |
| **Model Pricing** | [api.aionxe.com/pricing](https://api.aionxe.com/pricing?utm_source=github) | Public per-model group rates and billing modes |
| **Developer Docs** | [api.aionxe.com/docs/en/](https://api.aionxe.com/docs/en/) | Full protocol specs, client setup, status codes & security |

---

## Quick Start in 60 Seconds

1. **Create an account** at [api.aionxe.com](https://api.aionxe.com/?utm_source=github) (email, OAuth, or Passkey).
2. **Test immediately** in **Chat → Playground** with zero code, or claim free trial credits below.
3. **Create an `sk-` API token** in **API Tokens → Add** (optionally set spend cap, model allowlist, or IP allowlist).
4. **Paste the matching Base URL** from the table below to avoid `404` errors.

### Base URL Quick Reference (Avoid `404`)

| Client / SDK | Base URL | Rule |
| :--- | :--- | :--- |
| **OpenAI-compatible clients & SDKs** (Cursor, Cherry Studio, ChatBox, Cline) | `https://api.aionxe.com/v1` | **Must include** `/v1` |
| **Claude Code / Anthropic native SDK** | `https://api.aionxe.com` | **Do NOT** append `/v1` |
| **Gemini CLI / Google native SDK** | `https://api.aionxe.com` | **Do NOT** append `/v1` or `/v1beta` |

### Copy-Paste Examples

**cURL**
```bash
curl https://api.aionxe.com/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hello!"}]}'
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
    messages=[{"role": "user", "content": "Write a haiku about clean APIs."}],
)
print(resp.choices[0].message.content)
```

**Node.js (`openai` SDK)**
```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "sk-YOUR_KEY",
  baseURL: "https://api.aionxe.com/v1",
});

const resp = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "Hello from Node.js!" }],
});
console.log(resp.choices[0].message.content);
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
<summary><strong>1. Can I test before topping up?</strong></summary>
Yes. After registering at <code>api.aionxe.com</code>, contact support (see below) to claim free trial credits and verify speed, stability, and pricing across Cursor, Claude Code, or the Web Playground.
</details>

<details>
<summary><strong>2. Why do I get a 404 error when configuring my client?</strong></summary>
Almost always caused by a trailing <code>/v1</code> mismatch. OpenAI-compatible tools need <code>https://api.aionxe.com/v1</code>, while Claude Code and Gemini CLI require <code>https://api.aionxe.com</code> without <code>/v1</code>.
</details>

<details>
<summary><strong>3. How is billing calculated?</strong></summary>
Public group rates are listed on <a href="https://api.aionxe.com/pricing">Model Pricing</a> (pay-as-you-go token, per-call, or dynamic tiered billing). Every request appears in real time under <strong>Usage Logs</strong>.
</details>

<details>
<summary><strong>4. How do I protect my API keys in production?</strong></summary>
Use separate <code>sk-</code> tokens per app with quota caps, model allowlists, and IP allowlists, and enable 2FA or Passkey on your account.
</details>

---

## Guides & Support

- 📘 [Client & CLI Setup Guide](./QUICKSTART.md)
- 🛠️ [Troubleshooting & HTTP Status Codes](./TROUBLESHOOTING.md)
- 🎁 **Free Trial Credits & Technical Support**: [api.aionxe.com/en/guide#contact](https://api.aionxe.com/en/guide#contact)
  - **WeChat**: `AIONXE_COM` ｜ **QQ**: `3543526085`
  - **Identifiers**: `AionXeRelay` / `星澜算枢` / `AionXeAPI指南`
