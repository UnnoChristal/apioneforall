<div align="center">

# API之家（apioneforall）

**官方定价 8 折起 · 聚合 670+ 主流大模型的三协议原生 API 网关**

[![Website](https://img.shields.io/badge/控制台入口-api.apioneforall.shop-2563EB?style=for-the-badge)](https://api.apioneforall.shop)
[![Models](https://img.shields.io/badge/在线模型-677%2B-0EA5E9?style=for-the-badge)](https://api.apioneforall.shop)
[![Protocols](https://img.shields.io/badge/原生协议-OpenAI%20%7C%20Anthropic%20%7C%20Gemini-10B981?style=for-the-badge)](#三协议原生支持)
[![Pricing](https://img.shields.io/badge/透明计费-官方定价%208%20折起-F59E0B?style=for-the-badge)](#计费与充值说明)

<p>一个 <code>sk-</code> 令牌统一接入 OpenAI、Anthropic、Google Gemini、DeepSeek、Qwen、GLM、Kimi、xAI 等主流模型<br/>按实际 Token 透明扣费 · 无月租捆绑 · 余额长期有效 · 内置增强版网页游乐场</p>

<img src="./assets/01-overview.png" alt="API之家 核心概览" width="680" />

</div>

---

## 核心特性

1. **三协议原生直通，拒绝强转丢失特性**
   - **OpenAI 兼容协议**：同时支持 `/v1/chat/completions` 与 `/v1/responses`，适配主流编程插件、桌面客户端与标准 SDK。
   - **Anthropic 原生协议**：支持 `/v1/messages`，完整兼容工具调用、长上下文与 Prompt Caching 缓存读写计费，适配 Claude Code 等开发工具。
   - **Google Gemini 原生协议**：为 Gemini 系列拆分独立原生渠道直通 `/v1beta`，完整保留思考签名（`thoughtSignature`）、流式 SSE 输出与多模态输入，同时兼容 OpenAI 格式调用。
2. **模型丰富且持续自动同步**
   - 在线覆盖 **670+ 模型**，涵盖前沿对话、代码工程、深度推理、多模态视觉与图像生成场景，后台每日自动同步上游新模型与元数据。
3. **增强版网页游乐场，开箱即测**
   - 无需编写代码即可在控制台直接切换多模型对话调试，内置**图片/文档附件上传**与**一键联网搜索**开关。
4. **账单透明 & 多令牌精细管控**
   - 每次调用精确记录输入、输出、缓存 Token 与扣费明细，全部模型倍率在控制台价格页实时公开可核对；
   - 支持自由创建多枚独立 `sk-` 令牌，分别设置额度上限与允许调用的模型范围，降低密钥泄露风险。

---

## 三协议原生支持

<div align="center">
  <img src="./assets/02-protocols.png" alt="三协议原生兼容" width="680" />
</div>

| 协议类型 | 接口端点 | 鉴权请求头 | 典型适配工具 |
|---|---|---|---|
| **OpenAI Chat / Responses** | `https://api.apioneforall.shop/v1/chat/completions`<br/>`https://api.apioneforall.shop/v1/responses` | `Authorization: Bearer sk-xxx` | Cherry Studio、Cursor、Cline、Continue、NextChat、Dify、OpenAI SDK |
| **Anthropic Messages** | `https://api.apioneforall.shop/v1/messages` | `x-api-key: sk-xxx`<br/>`anthropic-version: 2023-06-01` | Claude Code、Anthropic SDK、各类 IDE 编程助手 |
| **Google Gemini 原生** | `https://api.apioneforall.shop/v1beta/models/{model}:generateContent`<br/>`https://api.apioneforall.shop/v1beta/models/{model}:streamGenerateContent?alt=sse` | `x-goog-api-key: sk-xxx` | Gemini 官方 SDK、支持 Gemini 原生协议的桌面客户端与 Agent 框架 |

---

## 主流模型覆盖速览

全站实时在线 **677 个模型**，以下列出部分主力型号示例（完整列表与实时倍率可在控制台「模型价格」页或通过 `GET /v1/models` 查看）：

| 厂商 / 系列 | 代表模型 ID（示例） | 典型场景 |
|---|---|---|
| **Anthropic (Claude)** | `claude-fable-5-2`、`claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5` | 复杂代码工程、长程 Agent、架构设计与文档精校 |
| **OpenAI (GPT / o 系列)** | `gpt-6.2-astra`、`gpt-6.2-sol`、`gpt-6.1-sol`、`gpt-5-codex`、`o3-pro`、`gpt-4o` | 通用推理、全栈编程、Responses API 工作流 |
| **Google (Gemini)** | `gemini-4-neon`、`gemini-4-carbon`、`gemini-4-argon`、`gemini-4-hydrogen`、`gemini-3.8-flash` | 1M 长上下文、多模态理解、原生 `/v1beta` 思考链 |
| **DeepSeek** | `deepseek-v4-pro`、`deepseek-v4-flash` | 高性价比中文推理、代码补全与批量处理 |
| **Qwen / GLM / Kimi / xAI** | `qwen4-max`、`glm-5`、`kimi-k3.1-pro`、`grok-4` | 中文长文本、办公写作、多模型交叉验证 |

---

## 快速接入指南

> 在 [https://api.apioneforall.shop](https://api.apioneforall.shop) 注册登录后，进入「令牌管理」创建一枚 `sk-` 开头的 API Key，将下方示例中的 `sk-your-api-key` 替换为你的真实令牌即可。

### 1. OpenAI SDK（Python）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.apioneforall.shop/v1",
    api_key="sk-your-api-key",
)

resp = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "用三句话介绍 API 网关的作用"}],
)
print(resp.choices[0].message.content)
```

### 2. Anthropic 原生协议 / Claude Code

在终端设置环境变量即可直接接入 Claude Code 或 Anthropic SDK：

```bash
export ANTHROPIC_BASE_URL="https://api.apioneforall.shop"
export ANTHROPIC_AUTH_TOKEN="sk-your-api-key"
```

或使用 `curl` 直接调用 `/v1/messages`：

```bash
curl https://api.apioneforall.shop/v1/messages \
  -H "x-api-key: sk-your-api-key" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 512,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### 3. Google Gemini 原生协议（`/v1beta`）

```bash
curl "https://api.apioneforall.shop/v1beta/models/gemini-4-neon:generateContent" \
  -H "x-goog-api-key: sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "用一句话介绍你自己"}]}]
  }'
```

*(流式请求将 `:generateContent` 替换为 `:streamGenerateContent?alt=sse` 即可；如需使用 OpenAI 兼容格式调用 Gemini 模型，直接请求 `/v1/chat/completions` 同样支持。)*

### 4. 主流桌面客户端 / 插件配置

| 客户端 | 接口地址（Base URL / API Host） | 协议选择 |
|---|---|---|
| **Cherry Studio** | `https://api.apioneforall.shop`（OpenAI 通道会自动补全 `/v1`） | OpenAI / Anthropic / Gemini 均支持 |
| **Cursor / Cline / Continue** | `https://api.apioneforall.shop/v1` | OpenAI Compatible |
| **Dify / NextChat / Chatbox** | `https://api.apioneforall.shop/v1` | OpenAI API |

---

## 内置网页游乐场与控制台

<div align="center">
  <img src="./assets/03-playground.png" alt="网页游乐场与控制台" width="680" />
</div>

- **图片与文档附件**：游乐场支持直接上传图片及常见文档，快速测试多模态与长文本能力。
- **一键联网搜索**：对话界面可随时开启实时联网检索，补充时效信息。
- **实时用量对账**：日志页完整展示每次请求的模型名、输入/输出/缓存 Token 数、耗时与实际扣费额度。

---

## 计费与充值说明

<div align="center">
  <img src="./assets/04-pricing-quickstart.png" alt="透明计费与快速接入" width="680" />
</div>

- **价格优势**：**官方定价 8 折起**，按实际 Token 消耗结算，无固定月租、无隐形加价。
- **公开倍率表**：全部 670+ 模型的输入、输出与缓存倍率均可在控制台「模型价格」页实时核对。
- **长期有效**：账户余额不设月抛清零期限，低频自用与高频研发都适用；建议新用户先小额试用，验证速度与稳定性满意后再按需充值。
- **查询可用模型**：调用 `GET https://api.apioneforall.shop/v1/models`（携带 `Authorization: Bearer sk-your-api-key`）即可获取完整可用模型 ID 列表。

---

## 常见问题（FAQ）

**Q：支持哪些客户端和编程语言？**
支持所有遵循 OpenAI、Anthropic 或 Google Gemini 标准 HTTP/SSE 协议的客户端与 SDK（Python、Node.js、Go、Java 等均可无缝接入）。

**Q：请求失败会扣费吗？**
不会。上游返回报错或未产生有效 Token 消耗的失败请求不计费。

**Q：如何保障账号与 API Key 安全？**
控制台支持开启双因素认证（2FA）与人机验证保护；建议为不同项目创建独立 `sk-` 令牌并设置额度上限和允许的模型列表，避免把主令牌硬编码到公开代码仓库。

---

## 合规与使用声明

- 本服务为多模型 API 接口技术聚合转发，**不出售任何第三方平台成品账号**。
- 请妥善保管个人账号与 API Key，避免多人共享或公开发布导致额度盗刷。
- 请严格遵守相关法律法规及上游模型服务商的使用规范，**禁止用于任何违法违规、自动化恶意滥用或模型蒸馏场景**。
