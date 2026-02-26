# 🆓 Free LLM API Resources

> A curated, up-to-date list of free and trial LLM inference APIs — with rate limits, model lists, and gotchas all in one place.

[![Last Updated](https://img.shields.io/badge/Last%20Updated-Feb%202026-blue?style=flat-square)](.)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](.)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

> [!WARNING]
> Please don't abuse these services — overuse may cause providers to remove their free tiers.

> [!NOTE]
> This list only includes **legitimate** providers. Services that reverse-engineer chatbots or violate ToS are explicitly excluded.

---

## 📋 Table of Contents

- [Quick Comparison](#-quick-comparison)
- [Free Providers (No Credit Card)](#-free-providers-no-credit-card-required)
  - [OpenRouter](#openrouter)
  - [Google AI Studio](#google-ai-studio)
  - [Groq](#groq)
  - [Cerebras](#cerebras)
  - [NVIDIA NIM](#nvidia-nim)
  - [Mistral La Plateforme](#mistral-la-plateforme)
  - [Mistral Codestral](#mistral-codestral)
  - [Cohere](#cohere)
  - [HuggingFace Inference Providers](#huggingface-inference-providers)
  - [GitHub Models](#github-models)
  - [Cloudflare Workers AI](#cloudflare-workers-ai)
  - [Vercel AI Gateway](#vercel-ai-gateway)
  - [Google Cloud Vertex AI](#google-cloud-vertex-ai)
- [Trial Credit Providers](#-trial-credit-providers)
- [Legend](#-legend)

---

## ⚡ Quick Comparison

Use this to pick the right provider at a glance.

| Provider | Free Tier | Best For | OpenAI Compatible | Data Training | Phone Required |
|---|---|---|:---:|:---:|:---:|
| [OpenRouter](#openrouter) | 50 req/day | Variety of models | ✅ | ❌ | ❌ |
| [Google AI Studio](#google-ai-studio) | 20–14,400 req/day | Gemini & Gemma | ❌ | ⚠️ Outside EU/EEA | ❌ |
| [Groq](#groq) | 1K–14.4K req/day | Ultra-fast inference | ✅ | ❌ | ❌ |
| [Cerebras](#cerebras) | 14,400 req/day | Large model throughput | ✅ | ❌ | ❌ |
| [NVIDIA NIM](#nvidia-nim) | 40 req/min | Open model variety | ✅ | ❌ | ✅ |
| [Mistral La Plateforme](#mistral-la-plateforme) | 1B tokens/month | Mistral models | ✅ | ⚠️ Opt-in required | ✅ |
| [Mistral Codestral](#mistral-codestral) | 2K req/day | Code generation | ✅ | ❌ | ✅ |
| [Cohere](#cohere) | 1K req/month | Command R+ | ✅ | ❌ | ❌ |
| [HuggingFace](#huggingface-inference-providers) | $0.10/month credit | Thousands of models | ❌ | ❌ | ❌ |
| [GitHub Models](#github-models) | Varies by Copilot tier | GPT-4o, Llama, Phi | ✅ | ❌ | ❌ |
| [Cloudflare Workers AI](#cloudflare-workers-ai) | 10K neurons/day | Edge inference | ✅ | ❌ | ❌ |
| [Vercel AI Gateway](#vercel-ai-gateway) | $5/month | Multi-provider routing | ✅ | ❌ | ❌ |
| [Google Cloud Vertex AI](#google-cloud-vertex-ai) | Preview (free) | Llama on GCP | ❌ | ❌ | ❌ |

---

## 🆓 Free Providers (No Credit Card Required)

---

### OpenRouter

🔗 https://openrouter.ai

The largest aggregator of free models. All free models share a **single daily quota**.

**Rate Limits:**
| Tier | Requests/min | Requests/day |
|---|---|---|
| Default (free) | 20 | 50 |
| With $10 lifetime topup | 20 | 1,000 |

> [!TIP]
> Adding just **$10 once** increases your daily limit by **20×** (50 → 1,000 req/day).

**Free Models Available:**

| Model | Notes |
|---|---|
| [Gemma 3 4B / 12B / 27B Instruct](https://openrouter.ai/google/gemma-3-27b-it:free) | Google's latest Gemma 3 family |
| [Llama 3.1 405B Instruct](https://openrouter.ai/meta-llama/llama-3.1-405b-instruct:free) | Massive Meta model |
| [Llama 3.2 3B Instruct](https://openrouter.ai/meta-llama/llama-3.2-3b-instruct:free) | Lightweight, fast |
| [Llama 3.3 70B Instruct](https://openrouter.ai/meta-llama/llama-3.3-70b-instruct:free) | Strong general-purpose |
| [Mistral Small 3.1 24B Instruct](https://openrouter.ai/mistralai/mistral-small-3.1-24b-instruct:free) | Efficient Mistral model |
| [DeepSeek R1 0528](https://openrouter.ai/deepseek/deepseek-r1-0528:free) | Reasoning model |
| [Kimi K2](https://openrouter.ai/moonshotai/kimi-k2:free) | MoE reasoning model |
| [Qwen 2.5 VL 7B Instruct](https://openrouter.ai/qwen/qwen-2.5-vl-7b-instruct:free) | Vision + Language |
| [Qwen3 4B](https://openrouter.ai/qwen/qwen3-4b:free) | Compact Qwen3 |
| [Qwen3 Coder](https://openrouter.ai/qwen/qwen3-coder:free) | Coding specialist |
| [Hermes 3 Llama 3.1 405B](https://openrouter.ai/nousresearch/hermes-3-llama-3.1-405b:free) | Nous fine-tune |
| [GPT-OSS 20B / 120B](https://openrouter.ai/openai/gpt-oss-120b:free) | OpenAI open weights |

<details>
<summary>View all free models (30+)</summary>

- [allenai/molmo-2-8b:free](https://openrouter.ai/allenai/molmo-2-8b:free)
- [arcee-ai/trinity-large-preview:free](https://openrouter.ai/arcee-ai/trinity-large-preview:free)
- [arcee-ai/trinity-mini:free](https://openrouter.ai/arcee-ai/trinity-mini:free)
- [cognitivecomputations/dolphin-mistral-24b-venice-edition:free](https://openrouter.ai/cognitivecomputations/dolphin-mistral-24b-venice-edition:free)
- [google/gemma-3n-e2b-it:free](https://openrouter.ai/google/gemma-3n-e2b-it:free)
- [google/gemma-3n-e4b-it:free](https://openrouter.ai/google/gemma-3n-e4b-it:free)
- [liquid/lfm-2.5-1.2b-instruct:free](https://openrouter.ai/liquid/lfm-2.5-1.2b-instruct:free)
- [liquid/lfm-2.5-1.2b-thinking:free](https://openrouter.ai/liquid/lfm-2.5-1.2b-thinking:free)
- [nvidia/nemotron-3-nano-30b-a3b:free](https://openrouter.ai/nvidia/nemotron-3-nano-30b-a3b:free)
- [nvidia/nemotron-nano-12b-v2-vl:free](https://openrouter.ai/nvidia/nemotron-nano-12b-v2-vl:free)
- [nvidia/nemotron-nano-9b-v2:free](https://openrouter.ai/nvidia/nemotron-nano-9b-v2:free)
- [qwen/qwen3-next-80b-a3b-instruct:free](https://openrouter.ai/qwen/qwen3-next-80b-a3b-instruct:free)
- [tngtech/deepseek-r1t-chimera:free](https://openrouter.ai/tngtech/deepseek-r1t-chimera:free)
- [tngtech/deepseek-r1t2-chimera:free](https://openrouter.ai/tngtech/deepseek-r1t2-chimera:free)
- [tngtech/tng-r1t-chimera:free](https://openrouter.ai/tngtech/tng-r1t-chimera:free)
- [upstage/solar-pro-3:free](https://openrouter.ai/upstage/solar-pro-3:free)
- [z-ai/glm-4.5-air:free](https://openrouter.ai/z-ai/glm-4.5-air:free)

</details>

---

### Google AI Studio

🔗 https://aistudio.google.com

> [!WARNING]
> **Data Training:** When used **outside the UK, CH, EEA, or EU**, your data may be used to train Google's models.

**Rate Limits by Model:**

| Model | Tokens/min | Requests/day | Requests/min |
|---|---|---|---|
| Gemini 2.5 Flash | 250,000 | 20 | 5 |
| Gemini 2.5 Flash-Lite | 250,000 | 20 | 10 |
| Gemini 3 Flash | 250,000 | 20 | 5 |
| Gemma 3 27B Instruct | 15,000 | 14,400 | 30 |
| Gemma 3 12B Instruct | 15,000 | 14,400 | 30 |
| Gemma 3 4B Instruct | 15,000 | 14,400 | 30 |
| Gemma 3 1B Instruct | 15,000 | 14,400 | 30 |

> [!TIP]
> **Gemma models** have much higher request limits (14,400/day vs 20/day for Gemini). Great for high-volume use cases that don't need Gemini's full capability.

---

### Groq

🔗 https://console.groq.com

Extremely fast inference using custom LPU hardware. OpenAI-compatible API.

**Rate Limits by Model:**

| Model | Requests/day | Tokens/min |
|---|---|---|
| **Llama 3.1 8B** | 14,400 | 6,000 |
| **Allam 2 7B** | 7,000 | 6,000 |
| **Llama 3.3 70B** | 1,000 | 12,000 |
| **Llama 4 Maverick 17B 128E** | 1,000 | 6,000 |
| **Llama 4 Scout Instruct** | 1,000 | 30,000 |
| **DeepSeek R1 (via Groq)** | — | — |
| Kimi K2 Instruct | 1,000 | 10,000 |
| Qwen3 32B | 1,000 | 6,000 |
| GPT-OSS 20B | 1,000 | 8,000 |
| GPT-OSS 120B | 1,000 | 8,000 |
| groq/compound | 250 | 70,000 |
| groq/compound-mini | 250 | 70,000 |
| Llama Guard 4 12B | 14,400 | 15,000 |
| Whisper Large v3 | 2,000 req/day | 7,200 audio-sec/min |
| Whisper Large v3 Turbo | 2,000 req/day | 7,200 audio-sec/min |

Also includes: `canopylabs/orpheus-arabic-saudi`, `canopylabs/orpheus-v1-english`, `meta-llama/llama-prompt-guard-2-22m`, `meta-llama/llama-prompt-guard-2-86m`

---

### Cerebras

🔗 https://cloud.cerebras.ai

High-throughput inference on Cerebras Wafer-Scale hardware. OpenAI-compatible API.

**Rate Limits by Model:**

| Model | Req/min | Tokens/min | Req/hour | Tokens/hour | Req/day | Tokens/day |
|---|---|---|---|---|---|---|
| gpt-oss-120b | 30 | 60,000 | 900 | 1,000,000 | 14,400 | 1,000,000 |
| Qwen 3 235B A22B Instruct | 30 | 60,000 | 900 | 1,000,000 | 14,400 | 1,000,000 |
| Llama 3.3 70B | 30 | 64,000 | 900 | 1,000,000 | 14,400 | 1,000,000 |
| Qwen 3 32B | 30 | 64,000 | 900 | 1,000,000 | 14,400 | 1,000,000 |
| Llama 3.1 8B | 30 | 60,000 | 900 | 1,000,000 | 14,400 | 1,000,000 |
| Z.ai GLM-4.6 | 10 | 60,000 | 100 | 100,000 | 100 | 1,000,000 |

---

### NVIDIA NIM

🔗 https://build.nvidia.com/explore/discover

Access to a wide variety of open models. Note that models are often context-window limited.

> [!NOTE]
> **Phone number verification required.**

**Limits:** 40 requests/minute (global, across all models)

**Available Models:** [Browse all models →](https://build.nvidia.com/models)

---

### Mistral (La Plateforme)

🔗 https://console.mistral.ai

Access to both open and proprietary Mistral models. OpenAI-compatible API.

> [!IMPORTANT]
> - **Data Training:** Free tier (Experiment plan) requires **opting in to data training**.
> - **Phone number verification required.**

**Rate Limits (per-model):**

| Limit | Value |
|---|---|
| Requests/second | 1 |
| Tokens/minute | 500,000 |
| Tokens/month | 1,000,000,000 (1B) |

**Models:** [Full models overview →](https://docs.mistral.ai/getting-started/models/models_overview/)

---

### Mistral (Codestral)

🔗 https://codestral.mistral.ai

A separate, free API endpoint specifically for the Codestral code generation model.

> [!NOTE]
> - **Phone number verification required.**
> - Monthly subscription-based but currently free.

**Rate Limits:**

| Limit | Value |
|---|---|
| Requests/minute | 30 |
| Requests/day | 2,000 |

**Model:** Codestral (latest)

---

### Cohere

🔗 https://cohere.com

OpenAI-compatible API. All models share a common monthly quota.

**Rate Limits:**

| Limit | Value |
|---|---|
| Requests/minute | 20 |
| Requests/month | 1,000 |

**Available Models:**

| Model | Type |
|---|---|
| command-a-03-2025 | Chat / Instruction |
| command-a-reasoning-08-2025 | Reasoning |
| command-a-translate-08-2025 | Translation |
| command-a-vision-07-2025 | Vision |
| command-r-08-2024 | RAG-optimized |
| command-r-plus-08-2024 | RAG-optimized (large) |
| command-r7b-12-2024 | Lightweight |
| command-r7b-arabic-02-2025 | Arabic language |
| c4ai-aya-expanse-8b / 32b | Multilingual |
| c4ai-aya-vision-8b / 32b | Vision + Multilingual |

---

### HuggingFace Inference Providers

🔗 https://huggingface.co/docs/inference-providers/en/index

Access to thousands of community and official models. Serverless inference is limited to models **under 10GB** (some popular larger models are also supported).

**Free Credits:** [$0.10/month](https://huggingface.co/docs/inference-providers/en/pricing) — shared across all inference providers (Together AI, Fireworks, etc.)

> [!TIP]
> Best used for quick prototyping with niche or specialized models not available on other providers.

---

### GitHub Models

🔗 https://github.com/marketplace/models

Access to top-tier commercial models (GPT-4o, o3, etc.) through your GitHub account. Rate limits scale with your **GitHub Copilot** subscription tier.

> [!IMPORTANT]
> Input/output token limits per request are **extremely restrictive** — not suitable for long-context tasks.

**Rate Limits:** [See full limits by Copilot tier →](https://docs.github.com/en/github-models/prototyping-with-ai-models#rate-limits)

**Available Models:**

<details>
<summary>View all GitHub Models (40+)</summary>

| Model | Provider |
|---|---|
| GPT-4o, GPT-4o mini | OpenAI |
| GPT-4.1, GPT-4.1-mini, GPT-4.1-nano | OpenAI |
| o1, o1-mini, o1-preview | OpenAI |
| o3, o3-mini, o4-mini | OpenAI |
| gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-chat | OpenAI |
| OpenAI Text Embedding 3 (large/small) | OpenAI |
| DeepSeek-R1, DeepSeek-R1-0528, DeepSeek-V3-0324 | DeepSeek |
| MAI-DS-R1 | Microsoft |
| Llama 4 Maverick 17B 128E, Llama 4 Scout 17B 16E | Meta |
| Llama 3.1 405B / 8B Instruct | Meta |
| Llama 3.2 11B / 90B Vision | Meta |
| Llama 3.3 70B Instruct | Meta |
| Phi-4, Phi-4-mini, Phi-4-multimodal | Microsoft |
| Phi-4-mini-reasoning, Phi-4-reasoning | Microsoft |
| Mistral Small 3.1, Ministral 3B, Mistral Medium 3 | Mistral |
| Codestral 25.01 | Mistral |
| Grok 3, Grok 3 Mini | xAI |
| Cohere Command A, Command R, Command R+ | Cohere |
| AI21 Jamba 1.5 Large | AI21 |

</details>

---

### Cloudflare Workers AI

🔗 https://developers.cloudflare.com/workers-ai

Run inference at the edge via Cloudflare's global network. Billed in "neurons" (Cloudflare's compute unit).

**Free Allocation:** [10,000 neurons/day](https://developers.cloudflare.com/workers-ai/platform/pricing/#free-allocation)

**Available Models:**

<details>
<summary>View all Cloudflare Workers AI models (50+)</summary>

| Model | Notes |
|---|---|
| Llama 3.3 70B Instruct (FP8) | |
| Llama 4 Scout Instruct | |
| Llama 3.2 11B Vision Instruct | Vision |
| Llama 3.2 3B / 1B Instruct | Lightweight |
| Llama 3.1 8B Instruct (AWQ/FP8) | |
| Llama 3 8B Instruct (AWQ) | |
| Llama 2 7B / 13B Chat | Legacy |
| Gemma 3 12B Instruct | |
| Gemma 7B Instruct | |
| Gemma 2B Instruct (LoRA) | |
| Mistral 7B Instruct v0.1/v0.2 | |
| Mistral Small 3.1 24B Instruct | |
| Qwen 2.5 Coder 32B Instruct | Coding |
| Qwen QwQ 32B | Reasoning |
| Qwen 1.5 0.5B / 1.8B / 7B / 14B Chat | Various sizes |
| DeepSeek R1 Distill Qwen 32B | Reasoning |
| Hermes 2 Pro Mistral 7B | |
| OpenChat 3.5 0106 | |
| Phi-2 | Microsoft |
| SQLCoder 7B 2 | SQL specialist |
| Starling LM 7B Beta | |
| TinyLlama 1.1B Chat v1.0 | Ultra-lightweight |
| Zephyr 7B Beta (AWQ) | |
| @cf/openai/gpt-oss-120b | OpenAI open weights |
| @cf/openai/gpt-oss-20b | OpenAI open weights |
| @cf/qwen/qwen3-30b-a3b-fp8 | |
| @cf/aisingapore/gemma-sea-lion-v4-27b-it | SEA languages |
| @cf/ibm-granite/granite-4.0-h-micro | IBM Granite |
| Falcom 7B Instruct | |
| Neural Chat 7B v3.1 (AWQ) | |
| OpenHermes 2.5 Mistral 7B (AWQ) | |
| Una Cybertron 7B v2 (BF16) | |
| Discolm German 7B v1 (AWQ) | German language |
| Deepseek Coder 6.7B Base/Instruct (AWQ) | Coding |
| Deepseek Math 7B Instruct | Math |

</details>

---

### Vercel AI Gateway

🔗 https://vercel.com/docs/ai-gateway

Routes requests to various AI providers. Useful if you're already on Vercel.

**Free Credits:** [$5/month](https://vercel.com/docs/ai-gateway/pricing)

**Supported Providers:** OpenAI, Anthropic, Google, Groq, and more — [see full list →](https://vercel.com/docs/ai-gateway)

---

### Google Cloud Vertex AI

🔗 https://console.cloud.google.com/vertex-ai/model-garden

> [!WARNING]
> Google Cloud has **very strict payment verification** requirements. A valid credit card must be on file even for free tier usage.

**Free Models (Preview):**

| Model | Rate Limit | Notes |
|---|---|---|
| [Llama 3.2 90B Vision Instruct](https://console.cloud.google.com/vertex-ai/publishers/meta/model-garden/llama-3-2-90b-vision-instruct-maas) | 30 req/min | Free during preview |
| [Llama 3.1 70B Instruct](https://console.cloud.google.com/vertex-ai/publishers/meta/model-garden/llama-3-1-405b-instruct-maas) | 60 req/min | Free during preview |
| [Llama 3.1 8B Instruct](https://console.cloud.google.com/vertex-ai/publishers/meta/model-garden/llama-3-1-405b-instruct-maas) | 60 req/min | Free during preview |

---

## 💳 Trial Credit Providers

These providers give you a small credit on sign-up — great for testing before committing.

| Provider | Credits | Expiry | Notable Models | Requirements |
|---|---|---|---|---|
| [Fireworks](https://fireworks.ai/) | $1 | — | Various open models | — |
| [Baseten](https://app.baseten.co/) | $30 | — | Any (pay-per-compute) | — |
| [Nebius](https://studio.nebius.com/) | $1 | — | Various open models | — |
| [Novita](https://novita.ai/) | $0.50 | 1 year | Various open models | — |
| [AI21](https://studio.ai21.com/) | $10 | 3 months | Jamba family | — |
| [Upstage](https://console.upstage.ai/) | $10 | 3 months | Solar Pro / Mini | — |
| [NLP Cloud](https://nlpcloud.com/) | $15 | — | Various open models | ☎️ Phone number |
| [Alibaba Cloud Model Studio](https://bailian.console.alibabacloud.com/) | 1M tokens/model | — | Qwen family | — |
| [Modal](https://modal.com) | $5/month (free) or $30/month (with payment) | Monthly | Any (pay-per-compute) | — |
| [Inference.net](https://inference.net) | $1 + $25 (email survey) | — | Various open models | — |
| [Hyperbolic](https://app.hyperbolic.xyz/) | $1 | — | DeepSeek, Llama, Qwen | — |
| [SambaNova Cloud](https://cloud.sambanova.ai/) | $5 | 3 months | DeepSeek, Llama, Qwen | — |
| [Scaleway Generative APIs](https://console.scaleway.com/generative-api/models) | 1M free tokens | — | Mistral, Llama, DeepSeek | — |

### Notable Trial Provider Details

<details>
<summary>Hyperbolic — Full model list</summary>

- DeepSeek V3, V3 0324
- deepseek-ai/deepseek-r1-0528
- Llama 3.1 405B Base / Instruct
- Llama 3.1 70B / 8B Instruct
- Llama 3.2 3B Instruct
- Llama 3.3 70B Instruct
- Pixtral 12B (2409)
- Qwen QwQ 32B
- Qwen2.5 72B / 7B Instruct
- Qwen2.5 Coder 32B Instruct
- Qwen2.5 VL 72B / 7B Instruct
- openai/gpt-oss-120b, gpt-oss-120b-turbo, gpt-oss-20b
- qwen/qwen3-235b-a22b
- qwen/qwen3-235b-a22b-instruct-2507
- qwen/qwen3-coder-480b-a35b-instruct
- qwen/qwen3-next-80b-a3b-instruct / thinking

</details>

<details>
<summary>SambaNova Cloud — Full model list</summary>

- Llama 3.1 8B
- Llama 3.3 70B
- Llama-4-Maverick-17B-128E-Instruct
- Qwen3-235B, Qwen3-32B
- DeepSeek-R1-0528, DeepSeek-R1-Distill-Llama-70B
- DeepSeek-V3-0324, DeepSeek-V3.1, DeepSeek-V3.2
- deepseek-ai/DeepSeek-V3.1-Terminus
- E5-Mistral-7B-Instruct (embeddings)
- openai/gpt-oss-120b
- Whisper-Large-v3

</details>

<details>
<summary>Scaleway Generative APIs — Full model list</summary>

- Llama 3.1 8B Instruct
- Llama 3.3 70B Instruct
- Gemma 3 27B Instruct
- DeepSeek R1 Distill Llama 70B
- Mistral Nemo 2407
- Pixtral 12B (2409)
- mistral-small-3.2-24b-instruct-2506
- devstral-2-123b-instruct-2512
- gpt-oss-120b
- qwen3-235b-a22b-instruct-2507
- qwen3-coder-30b-a3b-instruct
- qwen3-embedding-8b
- holo2-30b-a3b
- voxtral-small-24b-2507
- BGE-Multilingual-Gemma2 (embeddings)
- Whisper Large v3

</details>

---

## 🔑 Legend

| Symbol | Meaning |
|---|---|
| ✅ | Supported / Yes |
| ❌ | Not supported / No |
| ⚠️ | Conditional / Warning |
| ☎️ | Phone number required |
| OpenAI Compatible | API is compatible with the OpenAI SDK (`openai` Python package, etc.) |
| Data Training | Your prompts may be used to train models |

---

## 🤝 Contributing

Spotted something outdated or missing? PRs are welcome!

1. Fork this repo
2. Update the relevant section in `README.md`
3. Open a PR with a brief description of what changed

Please include a source link when adding new providers or updating rate limits.

---

## ⭐ Credits

Original list by [cheahjs/free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources). This fork adds improved formatting, a quick comparison table, structured rate limit tables, and collapsible model lists.

---

*Last updated: February 2026*
