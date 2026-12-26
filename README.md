# AionXe API 聚合网关 — 多模型统一接入平台（星澜算枢 / `api.aionxe.com` & `aionxe.com`）

<p align="center">
  <img src="./assets/banner.jpg" alt="AionXe 星澜算枢 — 多模型 AI 接口聚合网关" width="100%" />
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://api.aionxe.com/?utm_source=github"><img src="https://img.shields.io/badge/控制台-api.aionxe.com-10b981?style=for-the-badge" alt="控制台" /></a>
  <a href="https://api.aionxe.com/guide"><img src="https://img.shields.io/badge/官方指南-星澜算枢-0f172a?style=for-the-badge" alt="官方指南" /></a>
  <a href="https://api.aionxe.com/pricing?utm_source=github"><img src="https://img.shields.io/badge/模型广场-公开透明定价-2563eb?style=for-the-badge" alt="公开定价" /></a>
  <a href="https://api.aionxe.com/docs/"><img src="https://img.shields.io/badge/开发文档-三协议接入-6366f1?style=for-the-badge" alt="开发文档" /></a>
</p>

<p align="center">
  <strong>一个账号，一把 <code>sk-</code> 密钥，原生打通 OpenAI · Claude · Gemini · DeepSeek 全系能力。</strong><br/>
  面向 AI 编程工具、桌面效率客户端、多模态创作与团队生产应用的一站式接口网关。
</p>

---

## 为什么选择 AionXe，而不是分别折腾多家平台？

| 对比维度 | 分散注册多家官方平台 | **AionXe 星澜算枢（`api.aionxe.com`）** |
| :--- | :--- | :--- |
| **账号与密钥** | 多套账号、多张账单、多把密钥反复切换 | **一个账号、一把 `sk-` 密钥** 统一调用主流模型 |
| **协议兼容性** | 不同厂商接口格式各异，换模型要改代码 | **原生兼容 OpenAI / Claude / Gemini 三协议**，改地址即切 |
| **成本透明度** | 账单分散难对账，容易超额扣费 | **模型广场公开单价 + 使用日志逐笔核对 Token** |
| **安全与风控** | 密钥外泄即失控，难限制单项目用量 | **令牌限额、模型/IP 白名单、2FA 与 Passkey 登录** |
| **多模态能力** | 对话、绘图、视频、音乐需分别对接接口 | **统一网关支持文本、推理与音视频异步任务** |
| **试错成本** | 门槛高，先绑卡/充值才能跑通 | **内置网页游乐场零代码测试 + 新用户免费体验金** |

---

## 具体能做什么？（核心场景与产品力）

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💻 AI 编程与 Agent 工作流</h3>
      原生适配 <strong>Cursor</strong>、<strong>Claude Code</strong>、<strong>Codex CLI</strong>、<strong>Gemini CLI</strong>、<strong>Cline</strong>、<strong>Roo Code</strong>。写代码、重构、排查 Bug 时可在顶级推理模型与高性价比快模型间自由切换，无需反复改环境配置。
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ 桌面客户端与日常办公</h3>
      开箱兼容 <strong>Cherry Studio</strong>、<strong>ChatBox</strong>、<strong>NextChat</strong>、<strong>LobeChat</strong>。注册后无需写一行代码，直接打开控制台「聊天 → 游乐场」即可对比不同模型的回答质量与响应速度。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 多模态创作与异步任务</h3>
      除文本对话与长上下文推理外，还支持<strong>绘图、视频、音乐</strong>等异步任务接口，提供统一的提交、状态查询与用量统计能力，方便快速构建 AI 内容与创意工具。
    </td>
    <td width="50%" valign="top">
      <h3>🏢 团队协作与生产级应用</h3>
      支持按项目/成员独立发放 <code>sk-</code> 令牌，精细配置<strong>额度上限、分组权限、模型白名单与 IP 白名单</strong>；配合按量、按次与动态分档计费，成本清晰可控、审计有据。
    </td>
  </tr>
</table>

---

## 工作原理一览

```mermaid
flowchart LR
  subgraph Clients["你的客户端与应用"]
    C1["Cursor / Cline / Claude Code"]
    C2["Cherry Studio / ChatBox"]
    C3["Python / Node.js / cURL"]
    C4["网页游乐场（零代码）"]
  end

  subgraph Gateway["AionXe 星澜算枢网关 (api.aionxe.com)"]
    G1["统一鉴权与风控<br/>(sk- 密钥 · 限额 · 白名单)"]
    G2["三协议原生适配<br/>OpenAI · Claude · Gemini"]
    G3["实时日志与透明计费"]
  end

  subgraph Models["主流模型生态"]
    M1["OpenAI（GPT / o 系列）"]
    M2["Anthropic（Claude）"]
    M3["Google（Gemini）"]
    M4["DeepSeek 与多模态"]
  end

  C1 --> G1
  C2 --> G1
  C3 --> G1
  C4 --> G1
  G1 --> G2 --> M1 & M2 & M3 & M4
  G2 --> G3
```

---

## 平台入口导航

| 入口 | 地址 | 用途说明 |
| :--- | :--- | :--- |
| **AionXe 主站** | [aionxe.com](https://aionxe.com) | 产品门户与服务总入口 |
| **API 聚合网关控制台** | [api.aionxe.com](https://api.aionxe.com/?utm_source=github) | 注册登录、创建 `sk-` 令牌、网页游乐场、用量日志与充值 |
| **官方系统简介（中文）** | [api.aionxe.com/guide](https://api.aionxe.com/guide) | 星澜算枢 — 产品能力全景、价格说明与新用户测试额度 |
| **Official Guide（English）** | [api.aionxe.com/en/guide](https://api.aionxe.com/en/guide) | AionXeRelay — Unified AI API Gateway Guide |
| **模型广场与透明价格** | [api.aionxe.com/pricing](https://api.aionxe.com/pricing?utm_source=github) | 公开查看各模型分组单价与计费方式 |
| **完整开发者文档** | [api.aionxe.com/docs/](https://api.aionxe.com/docs/) | 协议规范、客户端教程、状态码表与安全配置 |

---

## 1 分钟跑通（4 步极简上手）

1. **注册登录**：访问 [api.aionxe.com](https://api.aionxe.com/?utm_source=github)（支持邮箱注册、第三方快捷登录与 Passkey）。
2. **先测试再充值**：打开「聊天 → 游乐场」零代码体验，或在下方联系客服领取**新用户测试体验金兑换码**。
3. **创建密钥**：进入「API 令牌 → 添加」，选择对应分组，按需设置额度上限、模型或 IP 白名单。
4. **填入 Base URL 开用**：严格对照下表填写地址，避免因 `/v1` 后缀差异出现 `404`。

### Base URL 防 `404` 对照表（必看）

| 接入场景 / 工具 | Base URL（接口地址） | 填写规则 |
| :--- | :--- | :--- |
| **OpenAI 兼容客户端 / SDK**（Cursor、Cherry Studio、ChatBox、Cline） | `https://api.aionxe.com/v1` | 末尾 **必须带** `/v1` |
| **Claude Code / Anthropic 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` |
| **Gemini CLI / Google 原生 SDK** | `https://api.aionxe.com` | **不要加** `/v1` 或 `/v1beta` |

### 即复制即用代码示例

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

**Node.js（`openai` SDK）**
```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "sk-你的密钥",
  baseURL: "https://api.aionxe.com/v1",
});

const resp = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "你好，测试连通性" }],
});
console.log(resp.choices[0].message.content);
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
<summary><strong>1. 可以先免费测试效果，再决定是否充值吗？</strong></summary>
可以。注册 <code>api.aionxe.com</code> 后，可通过下方联系方式领取新用户测试体验金兑换码，直接在 Cursor、Claude Code、Cherry Studio 或网页游乐场实测多轮，满意后再按需充值。
</details>

<details>
<summary><strong>2. 为什么客户端配置好之后提示 404？</strong></summary>
绝大多数情况是 Base URL 末尾的 <code>/v1</code> 多写或少写。OpenAI 兼容工具填 <code>https://api.aionxe.com/v1</code>；Claude Code 与 Gemini CLI 填 <code>https://api.aionxe.com</code>（不加 <code>/v1</code>）。
</details>

<details>
<summary><strong>3. 计费是否透明？会不会有隐藏扣费？</strong></summary>
不会。所有模型分组单价均在 <a href="https://api.aionxe.com/pricing">模型广场</a> 公开展示（支持按量、按次与动态分档计费），每次请求的模型、Token 消耗与费用都会实时记录在控制台「使用日志」。
</details>

<details>
<summary><strong>4. 团队或生产环境如何保证密钥安全？</strong></summary>
建议按项目独立创建 <code>sk-</code> 令牌，并开启额度上限、模型白名单与 IP 白名单；账号层面支持 2FA（TOTP）与 Passkey 双重保护。
</details>

---

## 延伸文档与新用户福利

- 📘 [客户端与编程 CLI 配置全攻略](./QUICKSTART.md)（Cherry Studio、Cursor、Claude Code、Gemini CLI、ChatBox）
- 🛠️ [常见报错与排障手册](./TROUBLESHOOTING.md)（`401` / `403` / `404` / `429` / `502`/`503`）
- 🎁 **新用户专属福利 & 技术支持**：注册后联系客服可领**测试体验金兑换码**，并协助排查客户端接入问题。
  - 官方联系页与二维码：[api.aionxe.com/guide#contact](https://api.aionxe.com/guide#contact)
  - **微信**：`AIONXE_COM` ｜ **QQ**：`3543526085`
  - **品牌检索词**：`星澜算枢` / `AionXeAPI指南` / `AionXeRelay`
