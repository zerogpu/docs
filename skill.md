---
name: herogpu
description: Use when building AI applications that need text generation,
  classification, extraction, embeddings, audio transcription, or moderation.
  Reach for herogpu when you need cost-efficient inference at scale, want to
  batch process requests, or need to integrate with frameworks like LangChain,
  LiteLLM, or Vercel AI SDK.
metadata:
  version: "1.0"
---

# Herogpu Skill

## Product summary

Herogpu is a distributed inference network that routes AI workloads to idle compute across edge devices, servers, and cloud infrastructure. Access 30+ models for text generation, classification, extraction, embeddings, audio, and video through a single OpenAI-compatible API at `https://api.herogpu.com/v1`. Authentication uses `x-api-key` header or `Authorization: Bearer` token. Key files: API keys stored in [herogpu dashboard](https://platform.herogpu.com/dashboard); JSONL files for batch processing; environment variables for credentials. Official SDKs available for Python, JavaScript, Go, Ruby, and Rust. Integrations with LiteLLM, LangChain, Vercel AI SDK, OpenClaw, and MCP servers.

**API base URL:** `https://api.herogpu.com/v1`

**Primary docs:** https://docs.herogpu.com

## When to use

- **Real-time inference**: Call `/v1/chat/completions` or `/v1/responses` for immediate responses on text generation, classification, or extraction tasks.
- **Batch processing**: Use the Batch API when processing 100+ requests without needing real-time responses; saves cost and avoids per-request rate limits.
- **Cost optimization**: Route high-volume, repetitive tasks (classification, extraction, moderation) to nano models (the ZLM classifiers, `zlm-v1-moderation-edge`, `llama-3.2-3b-instruct-fast`) instead of frontier models.
- **Multi-model workflows**: Combine task-specific models (e.g., `zlm-v1-signal-extract` for signal extraction, `zlm-v1-iab-classify-edge` for IAB classification) in a single pipeline.
- **Audio/speech**: Transcribe audio with Whisper-Tiny or generate speech with Chatterbox.
- **Framework integration**: Use herogpu as a provider in LangChain agents, LiteLLM proxy, Vercel AI SDK, or MCP servers.

## Quick reference

### Authentication

| Method | Header | Example |
|--------|--------|---------|
| API Key | `x-api-key` | `-H "x-api-key: $HEROGPU_API_KEY"` |
| Bearer Token | `Authorization` | `-H "Authorization: Bearer $HEROGPU_API_KEY"` |
| Project scope | `x-project-id` | `-H "x-project-id: proj_123"` (optional) |

### API Endpoints

| Endpoint | Purpose | Authentication |
|----------|---------|-----------------|
| `POST /v1/responses` | Text generation (Responses API) | `x-api-key` or Bearer |
| `POST /v1/chat/completions` | Chat completions (OpenAI-compatible) | `x-api-key` or Bearer |
| `POST /v1/embeddings` | Generate embeddings | `x-api-key` or Bearer |
| `POST /v1/moderations` | Content moderation | `x-api-key` or Bearer |
| `POST /v1/systemone` | Decision questions on the ZLM classifiers | `x-api-key` or Bearer |
| `POST /v1/audio/transcriptions` | Speech-to-text | `x-api-key` or Bearer |
| `POST /v1/audio/speech` | Text-to-speech | `x-api-key` or Bearer |
| `POST /v1/files` | Upload batch input JSONL | `x-api-key` only |
| `POST /v1/batches` | Create batch job | `x-api-key` only |
| `GET /v1/batches/{id}` | Poll batch status | `x-api-key` only |
| `GET /v1/files/{id}/content` | Download batch results | `x-api-key` only |

### Model Selection by Task

| Task | Recommended Models | Cost | Speed |
|------|-------------------|------|-------|
| **Text Generation** | `gpt-6-luna`, `glm-5.3-flash`, `deepseek-v4.1-flash` | $0.10/1M input | Fast |
| **Classification** | `zlm-v1-iab-classify-edge`, `zlm-v2-iab-classify-edge-enriched`, `zlm-v1-iab-domain-classifier` | $0.02–$0.04/1M input | Very fast |
| **Extraction** | `zlm-v1-signal-extract` | $0.02/1M input | Very fast |
| **Routing/Decisions** | `zlm-v1-tool-decisions`, the ZLM classifiers on System One | $0.02–$0.04/1M input | Fastest |
| **Moderation** | `zlm-v1-moderation-edge` | $0.04/1M input | Very fast |
| **Embeddings** | `all-minilm-l6-v2`, `bge-small-en-v1.5` | $0.004/1M input | Very fast |
| **Speech-to-Text** | `whisper-tiny` | $0.02/min audio | Fast |
| **Text-to-Speech** | `chatterbox-nano`, `chatterbox` | $0.01–$0.015/min output | Fast |

### Environment Variables

```bash
export HEROGPU_API_KEY="zgpu-api-..."
```

### SDK Installation

```bash
# Python
pip install zerogpu-api
# or use OpenAI SDK
pip install openai

# JavaScript
npm install zerogpu-api
# or use OpenAI SDK
npm install openai

# Go, Ruby, Rust: see integrations/sdk/{language}
```

## Decision guidance

### When to use Responses API vs Chat Completions

| Scenario | Use Responses API | Use Chat Completions |
|----------|-------------------|----------------------|
| Simple text input, single output | ✓ | — |
| Multi-turn conversation with message history | — | ✓ |
| Tool calling / function calling | — | ✓ |
| Classification/extraction with structured output | ✓ | ✓ (either works) |
| Streaming responses | — | ✓ |

### When to use Batch API vs Real-time API

| Factor | Real-time API | Batch API |
|--------|---------------|-----------|
| Response time needed | < 1 minute | Can wait 24 hours |
| Volume | 1–100 requests | 100–50,000 requests |
| Cost | Standard per-request pricing | ~50% discount |
| Rate limits | Per-request limits apply | No per-request limits |
| Latency tolerance | Low | High |
| Use case | Chat, agents, live apps | Data processing, bulk analysis |

### When to use Task-Specific Models vs General Models

| Scenario | Task-Specific | General Model |
|----------|---------------|---------------|
| Classification with predefined labels | ✓ ZLM classifiers | — |
| Routing decisions (yes/no/choice) | ✓ ZLM classifiers on System One | — |
| Signal and keyword extraction | ✓ `zlm-v1-signal-extract` | — |
| Free-form text generation | — | ✓ GPT-6-Luna, GLM-5.3 |
| Complex reasoning | — | ✓ Deepseek-V4.1 |
| Cost-sensitive, high-volume work | ✓ Nano models | — |

## Workflow

### 1. Real-time Inference (Chat Completions)

1. **Get credentials**: Log into [herogpu dashboard](https://platform.herogpu.com/dashboard), copy API key and choose a model.
2. **Set environment**: `export HEROGPU_API_KEY="your-key"`
3. **Pick endpoint**: Use `/v1/chat/completions` for OpenAI-compatible requests.
4. **Build request**: Include `model`, `messages` array with `role` and `content`.
5. **Send request**: POST to `https://api.herogpu.com/v1/chat/completions` with `x-api-key` header.
6. **Parse response**: Extract `choices[0].message.content` for the model's reply; check `usage` for token counts.
7. **Handle errors**: 401 = missing/invalid key, 429 = rate limit (retry with backoff), 5xx = server error (retry).

### 2. Batch Processing (Bulk Inference)

1. **Prepare data**: Create JSONL file with one request per line; each line has `custom_id`, `method: "POST"`, `url: "/v1/chat/completions"`, and `body` with model and messages.
2. **Validate JSONL**: Ensure `custom_id` is unique per line, no line exceeds 1 MB, ≤ 50,000 lines, and the file is ≤ 100 MB (the Files API upload limit); split larger jobs across files.
3. **Upload file**: POST to `/v1/files` with `purpose=batch` and the JSONL file; save the returned `file_id`.
4. **Create batch**: POST to `/v1/batches` with `input_file_id`, `endpoint: "/v1/chat/completions"`, and `completion_window: "24h"`.
5. **Poll status**: GET `/v1/batches/{batch_id}` every 30 seconds until `status` is `completed`, `failed`, `expired`, or `cancelled`.
6. **Download results**: When complete, GET `/v1/files/{output_file_id}/content` to download output JSONL.
7. **Match results**: Parse output JSONL; each line has `custom_id` (match to input), `response.body` (the model's reply), and `response.status_code`.
8. **Handle errors**: If `error_file_id` is set, download it; partition errors by `error.code` (invalid_request_error = fix input, internal_error = retry, batch_expired = resubmit).

### 3. Classification/Extraction with Task-Specific Models

1. **Choose model**: Pick a ZLM classifier based on task (`zlm-v1-iab-classify-edge` or `zlm-v2-iab-classify-edge-enriched` for IAB categories from text, `zlm-v1-iab-domain-classifier` for a bare domain, `zlm-v1-signal-extract` for topics, keywords and intent).
2. **Prepare input**: On Chat Completions, put the text in a user message. `zlm-v1-signal-extract` also takes `categories` (for example `["signals"]`) and an optional `max_keywords`.
3. **Send request**: POST to `/v1/chat/completions` or `/v1/responses`. For yes/no, choice and rubric questions, POST `state` and `questions` to `/v1/systemone` instead.
4. **Parse output**: the classifier's result comes back in `choices[0].message.content`; System One returns structured answers keyed by question name.
5. **Verify**: Check token usage to confirm billing: `usage.prompt_tokens` and `usage.completion_tokens` on Chat Completions; `usage.input_tokens` on System One, where `output_tokens` is always 0.

### 4. Integration with Frameworks

1. **LiteLLM**: Install `litellm`, set `ZEROGPU_API_KEY` (LiteLLM reads this name), call `litellm.completion(model="zerogpu/<model-id>", messages=[...])`.
2. **LangChain**: Use herogpu tools from `langchain_zerogpu` (reads `ZEROGPU_API_KEY`) for classification, extraction, PII redaction.
3. **Vercel AI SDK**: Install `@zerogpu/ai-sdk-provider`, create provider with `baseURL` and `apiKey`, use in `generateText()`.
4. **MCP**: Connect Claude Desktop or other MCP clients to the herogpu MCP server for tool-based access.

## Common gotchas

- **API key in source control**: Store keys in environment variables or secret managers, never commit them. Use `export HEROGPU_API_KEY="..."` or `.env` files with `.gitignore`.
- **Missing `x-api-key` header**: Batch and Files endpoints require `x-api-key` only; Bearer token is not accepted. Always use `-H "x-api-key: ..."` for batch operations.
- **Duplicate `custom_id` in batch**: Each line in a batch JSONL must have a unique `custom_id`. Duplicates cause a 400 error at batch creation time.
- **Streaming not supported in batch**: Set `stream: false` (or omit it) in batch request bodies. `stream: true` is rejected.
- **Output order not preserved**: Batch output JSONL lines are not in input order. Always match results by `custom_id`, not by line position.
- **Rate limit retries**: On 429, wait at least the `Retry-After` header seconds before retrying. Use exponential backoff (1s, 2s, 4s, ...).
- **Model context window limits**: Check each model's max tokens (e.g., `llama-3.1-8b-instruct-fast` = 131,072 tokens). Inputs exceeding this are truncated or error depending on model config.
- **Batch expiration**: Batches expire after 24 hours. If not complete by then, status becomes `expired` and remaining lines are not processed.
- **Classification model input format**: On Chat Completions, the ZLM classifiers read the text from a user message; there are no top-level `text` or `labels` fields.
- **Cached prompt tokens**: Some models support prompt caching. Check `usage.prompt_tokens_details.cache_read_tokens` to verify caching is working.

## Verification checklist

Before submitting work with herogpu:

- [ ] API key is set in environment variables, not hardcoded.
- [ ] Correct endpoint chosen: `/v1/chat/completions` for chat, `/v1/responses` for simple text, `/v1/systemone` for decision questions.
- [ ] Model ID is valid and matches the task (e.g., a ZLM classifier for classification, not a text-generation model).
- [ ] Request body is valid JSON and includes required fields (`model`, `messages` or `input`).
- [ ] For batch: JSONL is valid (one JSON object per line), `custom_id` is unique per line, no line exceeds 1 MB.
- [ ] For batch: `url` field matches the `endpoint` parameter exactly (e.g., both are `/v1/chat/completions`).
- [ ] Authentication header is present (`x-api-key` or `Authorization: Bearer`).
- [ ] Error handling covers 401 (auth), 429 (rate limit), and 5xx (server error) with appropriate retry logic.
- [ ] For batch: polling loop checks `status` and stops when terminal (completed, failed, expired, cancelled).
- [ ] For batch: results are matched to inputs by `custom_id`, not by line order.
- [ ] Token usage is logged or monitored to track costs.
- [ ] Sensitive data (API keys, PII) is not logged or exposed in error messages.

## Resources

**Comprehensive navigation**: https://docs.herogpu.com/llms.txt

**Critical documentation**:
- [Quickstart](https://docs.herogpu.com/docs/quickstart) — First API call in minutes
- [Model Catalog](https://docs.herogpu.com/docs/model-catalog) — Browse models, pricing, and capabilities
- [Batch API Guide](https://docs.herogpu.com/docs/batch/index) — Bulk processing, JSONL format, error handling

---

> For additional documentation and navigation, see: https://docs.herogpu.com/llms.txt