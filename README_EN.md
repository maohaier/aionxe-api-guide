# Skip Overseas Signups & Big Prepayments — AionXe: Web Chat from `¥28.8/mo` · Pay-As-You-Go API Gateway

<p align="center">
  <img src="./assets/banner.jpg" alt="AionXe — Monthly Web Chat Subscriptions & Multi-Model AI API Gateway" width="100%" />
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/Web%20Chat%20Plans-¥28.8%2Fmo+-2563eb?style=for-the-badge" alt="AIONXE CHAT" /></a>
  <a href="https://api.aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/API%20Gateway-Pay%20As%20You%20Go-10b981?style=for-the-badge" alt="AionXe API Gateway" /></a>
  <a href="https://api.aionxe.com/en/guide#contact"><img src="https://img.shields.io/badge/New%20Users-Free%20Trial%20Credits-f59e0b?style=for-the-badge" alt="Trial Credits" /></a>
  <a href="https://api.aionxe.com/docs/"><img src="https://img.shields.io/badge/API%20Docs-3%20Protocols-6366f1?style=for-the-badge" alt="API Docs" /></a>
</p>

<p align="center">
  <strong>We're a growing platform — no hype, no fake numbers. Just one promise: claim free trial credits to test your real workflow first, then pay as you go only when you're happy.</strong>
</p>

---

## Step 1: Pick the Right Product in 1 Second (Two Separate Platforms)

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💬 Product 1: Monthly Web Chat Subscriptions</h3>
      <p><strong>Site: <a href="https://aionxe.com/?utm_source=github">aionxe.com</a> (AIONXE CHAT)</strong></p>
      <ul>
        <li><strong>Best for</strong>: Everyday writing, learning, and office chat — <strong>zero API key or client setup</strong></li>
        <li><strong>Pricing</strong>: Flat monthly plans <strong>¥28.8 – ¥63 / mo</strong> (~30% off with Dual Flagship bundle)</li>
        <li><strong>How it works</strong>: Open <code>/chat</code> in your browser; 16 interface languages & dark/light mode</li>
        <li><strong>Note</strong>: Text chat only; file & image attachments are not yet supported</li>
      </ul>
      <p><a href="https://aionxe.com/?utm_source=github"><strong>👉 View plans on aionxe.com</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Product 2: Developer API Gateway</h3>
      <p><strong>Site: <a href="https://api.aionxe.com/?utm_source=github">api.aionxe.com</a> (AionXeRelay / 星澜算枢)</strong></p>
      <ul>
        <li><strong>Best for</strong>: Developers, <strong>Cursor / Claude Code / Cherry Studio</strong> users & teams</li>
        <li><strong>Pricing</strong>: <strong>Pay-as-you-go</strong> (token-based / per-request / tiered — no large prepayments)</li>
        <li><strong>How it works</strong>: One <code>sk-</code> key with native OpenAI / Claude / Gemini protocols</li>
        <li><strong>Scope</strong>: Chat, reasoning, coding, plus async image / video / audio APIs</li>
      </ul>
      <p><a href="https://api.aionxe.com/?utm_source=github"><strong>👉 Start on api.aionxe.com</strong></a></p>
    </td>
  </tr>
</table>

---

## Our Honest New-Platform Policy

The first question any developer asks about a newer platform is: **"What if I top up too much and it disappears?"**  
We get it — and we won't make up fake user counts. Here are 4 concrete ways we lower your risk:

| Your Concern | Our Straightforward Approach |
| :--- | :--- |
| **Afraid it won't work well** | **Test before paying**: Register and message WeChat/QQ below for a free trial credit code. Test directly in Cursor / Claude Code / Cherry Studio first. |
| **Afraid of big prepayments** | **Pay as you go**: No forced annual plans or large deposits. We recommend **small, on-demand top-ups** to minimize risk. |
| **Afraid of hidden fees** | **Per-request logs**: Every API call logs the model, token count, and exact deduction in real time under Usage Logs. |
| **Afraid of leaked keys** | **Fine-grained controls**: Per-token quota caps, model allowlists, IP allowlists, 2FA (TOTP), and Passkey login. |

---

## Pricing (Honest & Up-to-Date)

### 1. `aionxe.com` Monthly Web Chat Plans (Flat Monthly Rate)

| Plan Series | Tier & Price | Included Quota (subject to live site) | Notes |
| :--- | :--- | :--- | :--- |
| **GPT Plus** | Plus **¥28.8 / mo** | GPT-4o (40 times / 3h), GPT-5.6 (20 times / 3h) | File/image attachments not yet supported |
| **GPT Plus** | Max **¥48.8 / mo** | GPT-4o (80 times / 3h), GPT-5.6 (40 times / 3h) | File/image attachments not yet supported |
| **Claude Pro** | Pro **¥28.8 / mo** | Claude 3.5 Sonnet (45 times / 5h), Claude 4.8 (20 times / 5h) | File/image attachments not yet supported |
| **Claude Pro** | Max **¥50 / mo** | Claude 3.5 Sonnet (100 times / 5h), Claude 4.8 (40 times / 5h) | File/image attachments not yet supported |
| **Dual Flagship** | Pro Bundle **¥38.5 / mo** | All GPT Plus (Plus) + Claude Pro (Pro) benefits | ~30% off — best value |
| **Dual Flagship** | Max Bundle **¥63 / mo** | All GPT Plus (Max) + Claude Pro (Max) benefits | ~30% off — heavy users |

### 2. `api.aionxe.com` API Gateway Billing
- Supports transparent **token-based, per-request, and tiered billing** — pay only for what you use with small on-demand top-ups.
- To keep pricing accurate and synced with live channels, **live model group rates are viewed after signing in to [api.aionxe.com](https://api.aionxe.com/?utm_source=github) in Model Plaza (`/pricing`)** (no stale hardcoded quotes).
- **Recommended test flow**: Sign up → claim free trial credit code → run 10 minutes of real requests → check exact cost in Usage Logs → top up only what you need.

---

## `api.aionxe.com` Architecture

```mermaid
flowchart LR
  subgraph Clients["Clients & Dev Tools"]
    C1["Cursor / Claude Code / Cline"]
    C2["Cherry Studio / ChatBox"]
    C3["Python / Node.js / cURL"]
  end

  subgraph Gateway["AionXeRelay API Gateway (api.aionxe.com)"]
    G1["Unified sk- Auth · Quotas · Allowlists"]
    G2["3 Protocols: OpenAI / Claude / Gemini"]
    G3["Real-Time Logs & Billing"]
  end

  subgraph Models["Model Ecosystem"]
    M1["OpenAI (GPT / o-series)"]
    M2["Anthropic (Claude)"]
    M3["Google (Gemini)"]
    M4["DeepSeek / Image / Video / Audio"]
  end

  C1 & C2 & C3 --> G1 --> G2 --> M1 & M2 & M3 & M4
  G2 --> G3
```

---

## 30-Second Quick Start (`api.aionxe.com`)

1. **Sign up**: [https://api.aionxe.com](https://api.aionxe.com/?utm_source=github) (email / OAuth / Passkey).
2. **Claim trial credits**: Contact WeChat/QQ below for a free trial code and redeem it in Wallet.
3. **Create a key**: Go to **API Tokens → Add**, pick a group, and set quota/allowlist limits as needed.
4. **Use the right Base URL (avoid `404`)**:

| Scenario / Tool | Base URL | Rule |
| :--- | :--- | :--- |
| **OpenAI-compatible clients / SDKs** (Cursor, Cherry Studio, ChatBox, Cline) | `https://api.aionxe.com/v1` | **Must include** `/v1` |
| **Claude Code / Anthropic native SDK** | `https://api.aionxe.com` | **Do NOT add** `/v1` |
| **Gemini CLI / Google native SDK** | `https://api.aionxe.com` | **Do NOT add** `/v1` or `/v1beta` |

### Copy-Paste Examples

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
    messages=[{"role": "user", "content": "Hello, ping test."}],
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
<summary><strong>1. You're a newer platform — how do I protect my balance?</strong></summary>
We're honest about being a growing platform. That's why we never push large deposits or annual lock-ins — <strong>top up small amounts on demand</strong> after testing your real workflow with free trial credits.
</details>

<details>
<summary><strong>2. Are accounts shared between <code>aionxe.com</code> and <code>api.aionxe.com</code>?</strong></summary>
No. <code>aionxe.com</code> is monthly web chat subscriptions (¥28.8–¥63/mo), while <code>api.aionxe.com</code> is a pay-as-you-go developer API gateway. Accounts and balances are separate.
</details>

<details>
<summary><strong>3. Does <code>aionxe.com</code> support file or image uploads?</strong></summary>
Not currently. File and image attachments are not yet supported on the web subscription site; for richer client and model flexibility, use <code>api.aionxe.com</code> with Cherry Studio or Cursor.
</details>

<details>
<summary><strong>4. Why do I get a 404 error after setup?</strong></summary>
90% of the time it's a trailing <code>/v1</code> mismatch: OpenAI-compatible tools use <code>https://api.aionxe.com/v1</code>; Claude Code and Gemini CLI use <code>https://api.aionxe.com</code> (no <code>/v1</code>).
</details>

---

## Trial Credits & Full Documentation

- 🎁 **Free Trial Credits & Setup Help**: [api.aionxe.com/en/guide#contact](https://api.aionxe.com/en/guide#contact)
  - **WeChat**: `AIONXE_COM` ｜ **QQ**: `3543526085`
- 📖 **Full Official Docs**: [api.aionxe.com/docs/](https://api.aionxe.com/docs/)
- **Brand Identifiers**: `AionXeRelay` / `星澜算枢` / `AionXeAPI指南`
