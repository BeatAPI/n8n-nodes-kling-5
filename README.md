<p align="center">
  <img src="assets/banner.svg" alt="n8n-nodes-kling-5 by BeatAPI" width="100%" />
</p>

# n8n-nodes-kling-5 — Kling 5.0 / Kling 5 n8n Community Node (by BeatAPI)

[![CI](https://github.com/BeatAPI/n8n-nodes-kling-5/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/n8n-nodes-kling-5/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/n8n-nodes-kling-5?style=flat-square&color=1258ff)](https://github.com/BeatAPI/n8n-nodes-kling-5/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/kling-v4-api)
[![n8n Community Node](https://img.shields.io/badge/n8n-Community%20Node-ff6d5a?style=flat-square)](https://github.com/BeatAPI/n8n-nodes-kling-5)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** Kuaishou has not released a public Kling 5.0 API yet. This repository does not invent Kling 5 specs: it exposes production-ready BeatAPI integrations targeting live **Kling v4** (`kling-v4`) and **Kling v4 Flash** (`kling-v4-flash`) today, with a configurable `BEATAPI_MODEL` override for immediate Day-0 upgrade.

Automate **Kling 5.0 / Kling 5** (`kling-v4`) generation pipelines directly inside **n8n** with automatic `Idempotency-Key` headers, built-in asynchronous polling, a single **BeatAPI API** Bearer credential, and a ready-to-import workflow JSON template.

- **Live Model Page & Playground:** [beatapi.io/kling-v4-api](https://beatapi.io/kling-v4-api)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["n8n Trigger & Workflow Items"] --> B["BeatAPI Kling 5 n8n Node"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=kling-v4"| D["POST /v1/videos/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["MP4 Video URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Supported Operations

| Operation | BeatAPI Endpoint | Description |
| --- | --- | --- |
| **Generate Video** (`generate`) | `POST /v1/videos/tasks` | Create a 3–30s clip (720p/1080p) from text or optional reference video URL. |
| **Get Task Result** (`getTask`) | `GET /v1/tasks/{task_id}` | Fetch status, output MP4 URL, and usage billing for an existing task ID. |

## Build & Install in Self-Hosted n8n

```bash
git clone https://github.com/BeatAPI/n8n-nodes-kling-5.git
cd n8n-nodes-kling-5
npm install
npm run build
node tests/verify-package.mjs
```

Link or install into your n8n custom nodes folder (`~/.n8n/custom`), then restart n8n:

```bash
mkdir -p ~/.n8n/custom && cd ~/.n8n/custom
npm install /path/to/n8n-nodes-kling-5
```

## Credentials Setup

1. Create a BeatAPI API key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys).
2. In n8n, go to **Credentials → New Credential → BeatAPI API**.
3. Paste your Bearer API key (Gateway Base URL defaults to `https://api.beatapi.io`).
4. Click **Test** — n8n verifies the credential live against `GET /v1/usage`.

## Ready-to-Import n8n Workflows

- **Zero-Install Native HTTP Workflow (n8n Cloud & Self-Hosted):** Import [`workflows/kling-5-native-http-workflow.json`](workflows/kling-5-native-http-workflow.json) with standard **HTTP Bearer Auth** credentials and built-in retry/polling.
- **Community Node Template:**

Import [`workflows/quickstart-workflow.json`](workflows/quickstart-workflow.json) directly inside n8n (**Workflows → Import from File**), select your **BeatAPI API** credential, and click **Execute Workflow**.

## Production Prompt & Workflow Cookbook (Kling v4 / Kling 5 Watchlist)

Live `kling-v4` stands out for **physical motion realism**, **up to 10 keyframe references**, and **bundled native audio**:

### Recipe 1: Multi-Keyframe Storyboard Continuity
- Supply sequential keyframe URLs via `images` (up to 10) and describe the camera arc between beats:
  > *"Smooth crane movement transitioning from the wide harbor establishing keyframe into a tight portrait of the captain stepping onto the wet deck, authentic gull cries and harbor bell."*
- **Critical Contract Rule:** When passing `images` to `kling-v4`, **omit `aspect_ratio`** (the gateway derives framing from the input image; our clients strip it automatically so you never hit HTTP 422).

### Recipe 2: Subject + Voice Anchoring (`@image_1`, `@video_1`, `@voice_1`)
- Kling v4 uses underscore citation tags (`@image_1`, `@video_1`, `@voice_1`) rather than unseparated indices:
  > *"Keep the chef from `@image_1` plating pasta in a warm trattoria kitchen, matching the handheld push-in of `@video_1` and spoken cadence of `@voice_1`."*

### Recipe 3: Flash-First Rapid Prototyping
- Draft motion timing at `kling-v4-flash` 720p (**$0.0799/sec**, nearly half the cost of standard `kling-v4` 720p at `$0.15/sec`), then upgrade hero clips to `kling-v4` 1080p.

## Why Use BeatAPI for Kling 5?

| Capability | BeatAPI (`kling-v4`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 720p (kling-v4): **$0.15**/s · 1080p (kling-v4): **$0.23**/s · 720p (kling-v4-flash): **$0.0799**/s | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Includes native audio with pay-as-you-go per-second billing and automatic refunds on failed jobs | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks video, image, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `720p (kling-v4)` | **$0.15** / second | $1.20 per 8s clip (native audio included) |
| `1080p (kling-v4)` | **$0.23** / second | $1.84 per 8s clip (native audio included) |
| `720p (kling-v4-flash)` | **$0.0799** / second | $0.6392 per 8s clip (fast tier) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/videos/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `kling-v4` (selectable live models: `kling-v4`, `kling-v4-flash`, `kling-3`)
- Important contract rule: **do not send `aspect_ratio` when `images` is provided** on Kling v4 (aspect ratio is inherited from the input image; our clients handle this automatically).
- Supports 3–30 second clips in 720p/1080p with native audio and up to 10 keyframes / 10 reference images + 5 videos + 3 voices (`@image_1`, `@video_1`, `@voice_1`).
- Use `kling-v4-flash` for high-volume drafts at `$0.0799/sec` (720p).

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Do not send `aspect_ratio` alongside `images` on Kling v4; verify duration/resolution bounds. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is Kling 5.0 / Kling 5 officially released yet?
No. Kuaishou (Kling AI) has not launched a confirmed public `kling-5` API endpoint yet. Rather than shipping fake placeholders, this n8n community node runs today against BeatAPI’s live **`kling-v4`** production route and lets you switch on Day 0 via `BEATAPI_MODEL`.

### 2. How much does it cost to run Kling 5 via BeatAPI?
Live Kling v4 on BeatAPI: 720p $0.15/s ($1.20/8s) · 1080p $0.23/s ($1.84/8s); Flash 720p $0.0799/s ($0.64/8s). There is no monthly seat subscription—you only pay for succeeded output seconds.

### 3. How do I switch models when a new Kling 5 model ID launches?
Set `BEATAPI_MODEL=<new-model-id>` (or pass the `model` parameter directly in your n8n community node). Because BeatAPI normalizes `POST /v1/videos/tasks` and `GET /v1/tasks/{task_id}`, your integration keeps working without rewriting request or polling logic.

### 4. Does this support reference images, videos, audio, and watermark-free output?
Yes. Live `kling-v4` accepts up to **10 reference images**, **5 reference videos**, and **3 audio files** (@image_1, @video_1, @voice_1) with resolutions up to **1080p** and clean watermark-free MP4 output.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Does the n8n node handle asynchronous polling automatically?
Yes. Leave **Wait Until Completed** enabled to poll `GET /v1/tasks/{task_id}` respecting `poll_after_seconds` until the final media URL is ready, or disable it to return immediately with `task_id` for webhook/split-batch flows.

## Related BeatAPI Projects

- **Kling 4.0 API Pricing Breakdown:** [beatapi.io/blog/kling-4-0-api-pricing](https://beatapi.io/blog/kling-4-0-api-pricing)
- **Kling 4.0 Release Deep Dive:** [beatapi.io/blog/kling-4-release](https://beatapi.io/blog/kling-4-release)
- **Live BeatAPI Model Page & Playground:** [beatapi.io/kling-v4-api](https://beatapi.io/kling-v4-api)
- **Kling 4.0 Flash API:** [beatapi.io/kling-v4-flash-api](https://beatapi.io/kling-v4-flash-api)
- **BeatAPI Model Directory:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/kling-5-mcp](https://github.com/BeatAPI/kling-5-mcp)
- **ComfyUI Custom Nodes:** [BeatAPI/kling-5-comfyui](https://github.com/BeatAPI/kling-5-comfyui)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/kling-5-api](https://github.com/BeatAPI/kling-5-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
