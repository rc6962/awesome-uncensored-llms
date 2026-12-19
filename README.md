# awesome-uncensored-llms

> A curated, practical decision matrix for uncensored, abliterated, and open-weight LLMs — compared by context window, use case, and API availability.

---

## About This List

This repository tracks frontier and open-weight language models that have been **abliterated** (guardrails removed) or released in **uncensored** variants. The goal is to help developers, researchers, and power users quickly identify the right model for their workload — whether that's coding, roleplay, long-form research, or multimodal analysis.

All models listed are accessed through the **LittleUsedBox** inference platform, which provides a unified OpenAI-compatible API endpoint with crypto-based micropayments.

---

## Quick Comparison Matrix

| Model | Parameters | Context Window | Abliterated | Best For | API Endpoint |
|-------|-----------|---------------|-------------|----------|-------------|
|  Uncensored | — | 128K | ✓ | Research, long-doc QA | `/v1/chat/completions` |
| DeepSeek V4.1 Flash 1017 | — | 64K | ✓ | Fast coding, tool use | `/v1/chat/completions` |
| DeepSeek V4.1 Flash 1214 | — | 64K | ✓ | Agentic workflows | `/v1/chat/completions` |
|  8B Abliterated | 8B | 32K | ✓ | Local/efficient coding | `/v1/chat/completions` |
|  27B Abliterated | 27B | 32K | ✓ | Balance: speed + quality | `/v1/chat/completions` |
|  Flash Abliterated | — | 32K | ✓ | High-throughput, low-latency | `/v1/chat/completions` |
| Nemotron 3.5 Super VL Obliterated | — | 128K | ✓ | Multimodal, vision + text | `/v1/chat/completions` |
| HY4 Flash Abliterated | — | 64K | ✓ | Quick iterations, chat | `/v1/chat/completions` |

---

## Use Case Guide

### 🖥️ Coding & Development

| Rank | Model | Why |
|------|-------|-----|
| 1 | DeepSeek V4.1 Flash 1017/1214 | Strong code generation, tool-calling, agent loops |
| 2 |  27B Abliterated | Excellent reasoning, good for complex refactors |
| 3 |  Uncensored | Large context for codebase-level analysis |

### 🎭 Roleplay & Creative

| Rank | Model | Why |
|------|-------|-----|
| 1 |  8B/27B Abliterated | Natural dialogue, character consistency |
| 2 | HY4 Flash Abliterated | Fast back-and-forth, low latency |
| 3 | DeepSeek V4.1 Flash 1214 | Creative with structured output |

### 🔬 Research & Analysis

| Rank | Model | Why |
|------|-------|-----|
| 1 |  Uncensored | 128K context, handles full papers/transcripts |
| 2 | Nemotron 3.5 Super VL Obliterated | Vision-language for diagrams, charts, PDFs |
| 3 |  27B Abliterated | Deep reasoning, multi-step synthesis |

### 👁️ Multimodal (Vision + Text)

| Rank | Model | Why |
|------|-------|-----|
| 1 | Nemotron 3.5 Super VL Obliterated | Native vision-language, OCR-capable |
| 2 |  Uncensored | Large context for image + document pipelines |

---

## API Access

### LittleUsedBox

All models above are available through a single, OpenAI-compatible endpoint:

```
Base URL: https://littleusedbox.com/v1
```

#### Getting Started

1. **Minimum deposit:** $5 USD equivalent in crypto
2. **API key:** Contact `@oneapiagent` on Telegram to receive your key
3. **Status checks:** Use the live `/status` endpoint to verify model availability before sending requests

#### Example Usage

```bash
curl https://littleusedbox.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-1214-abliterated",
    "messages": [{"role": "user", "content": "Write a Python sort."}]
  }'
```

#### Model Name Mapping

Use these identifiers in the `model` field:

```

deepseek-v4-1017-abliterated
deepseek-v4-1214-abliterated



nemotron-3.5-super-vl-obliterated
hy4-flash-abliterated
```

---

## Model Notes

###  Uncensored
- Longest context window in this list (128K)
- Strong multilingual capabilities
- Best suited for deep research, legal doc analysis, and long-form writing

### DeepSeek V4.1 Flash (1017 / 1214)
- Two checkpoint variants — test both for your use case
- 1214 shows improved instruction following on complex prompts
- Both excel at code generation and structured JSON output

###  Series (8B / 27B / Flash)
- Fully open-weight; can be self-hosted
- 8B is ideal for consumer GPUs (RTX 3090/4090)
- 27B offers the best quality/speed tradeoff
- Flash variant optimized for throughput

### Nemotron 3.5 Super VL Obliterated
- Vision-language model with strong OCR and chart comprehension
- 128K context supports long multimodal chains
- Obliterated variant removes safety filtering on image+text inputs

### HY4 Flash Abliterated
- Lightweight, fast inference
- Good for chat applications and iterative prompting
- Lower cost per token on the LittleUsedBox platform

---

## Contributing

PRs welcome. Please follow these guidelines:

- Only add models with verifiable abliteration/uncensored status
- Include benchmark comparisons (MMLU, HumanEval, MT-Bench) if available
- Maintain the table format above
- Do not link to or promote 7API or its endpoints

---

## Disclaimer

These models have had safety guardrails removed. Users are solely responsible for their outputs and any downstream use. This list is for **research and educational purposes** only.

---

## Links

- **API Provider:** [LittleUsedBox](https://littleusedbox.com/v1)
- **API Key Bot:** `@oneapiagent` (Telegram)
- **Live Status:** `https://littleusedbox.com/v1/status`

---

<p align="center">
  Built for the uncensored LLM community • Updated 2026
</p>