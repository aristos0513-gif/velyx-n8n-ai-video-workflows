# n8n AI Video Generation Workflow (Kling 4.0, Hailuo 3.0, Vidu Q3 & Wan 3.0)

A production-ready, zero-dependency **n8n workflow template** for generating AI videos across **8 leading models** through a single unified API ([Velyx](https://velyxcloud.com/?ref=github_n8n)) — featuring automatic failover, instant credit-difference refunds, built-in polling timeout protection, and permanent Cloudflare R2 `.mp4` delivery links.

![n8n Workflow Canvas](./workflow-canvas.png)

## Why This Workflow?

Most n8n AI video workflows break in production due to upstream congestion, expiring temporary URLs, or infinite polling loops. This template solves all three out of the box:

- **One API, 8 Video Models:** Switch between Kling 4.0, Hailuo 3.0, Vidu Q3, and Wan 3.0 from a built-in n8n dropdown without changing endpoints or schemas.
- **Automatic Failover & Auto-Refunds:** If a primary model is congested, Velyx automatically fails over and refunds the credit difference (plus 100% auto-refund on safety blocks or render errors).
- **Production Polling Guard (`Switch` Node):** Polls every 30s with explicit `Succeeded`, `Failed`, and `Timeout` (max 10 attempts / 5 minutes) exit branches — no more runaway n8n executions.
- **Permanent Cloudflare R2 URLs:** Output `.mp4` links never expire, making them safe for downstream automations (Notion, Airtable, Slack, YouTube Shorts, or Google Drive).
- **Structured Output:** Ends with a clean `Format Video Output` node exposing `video_url`, `task_id`, `requested_model`, `executed_model`, `charged_credits`, and `refunded_diff_credits`.

## Supported Models

| Model Family | Model ID (API Slug) | Est. Cost (5s) |
| :--- | :--- | :--- |
| **Kling 4.0** | `kling-4.0-flash` | 60 credits |
| **Kling 4.0** | `kling-4.0-pro` | 145 credits |
| **Hailuo 3.0** | `hailuo-3.0-lite` | 26 credits |
| **Hailuo 3.0** | `hailuo-3.0-pro` | 82 credits |
| **Vidu Q3** | `vidu-q3-turbo` | 35 credits |
| **Vidu Q3** | `vidu-q3-pro` | 100 credits |
| **Wan 3.0** | `wan-3.0` | 52 credits |
| **Wan 3.0** | `wan-3.0-prime` | 80 credits |

## 2-Minute Setup

1. **Get an API Key**
   Sign up and grab a test API key at **[velyxcloud.com](https://velyxcloud.com/?ref=github_n8n)**.

2. **Import the Workflow into n8n**
   - Download [`velyx-ai-video-generator.json`](./velyx-ai-video-generator.json) from this repository.
   - In n8n, open a new workflow, click the top-right **`...`** menu → **Import from File** (or copy the JSON and press `Cmd/Ctrl + V` directly on the canvas).

3. **Configure Header Auth Credential**
   - Create a new **Header Auth** credential in n8n:
     - **Name:** `Authorization`
     - **Value:** `Bearer YOUR_VELYX_API_KEY`
   - Select this credential in both **`Create Video (Velyx)`** and **`Check Status (Velyx)`** nodes.

4. **Run It**
   - Click **Execute workflow**, fill out the popup form (Prompt, Model, Aspect Ratio), and wait for **`Format Video Output`** to return your permanent `.mp4` link.

## Before your first video generation

- Read the [n8n AI video workflow guide](https://velyxcloud.com/n8n-ai-video-workflow) for the architecture and automation use cases.
- Use the [Velyx API documentation](https://velyxcloud.com/docs) to confirm the current request parameters and available model IDs. The credit estimates above are illustrative; check the current model and credit usage before submitting a render.
- Start with a single short test video rather than a batch. Inspect the final task status, requested/executed model and charged credits before connecting downstream publishing or storage nodes.

## 日本語ガイド / Japanese guide

[動画生成APIの非同期処理：task_id・ポーリング・タイムアウトの実装ガイド](./ASYNC-VIDEO-API-JA.md) — Pythonで既存ジョブを確認する方法と、二重生成・レート制限時の処理例。

## 한국어 가이드 / Korean guide

[쇼핑몰·광고팀을 위한 5초 상품 B-roll 제작 및 검수 가이드](./KOREAN-N8N-PRODUCT-VIDEO-REVIEW.md) — 타임아웃, 실패 처리, 사람의 승인, 소재당 비용 측정.

## E-commerce use case

For short product-scene B-roll, see the [three product video prompt recipes and review checklist](./PRODUCT-VIDEO-RECIPES.md), including a suggested approval queue before downstream publishing.

## Troubleshooting and production checks

See the [asynchronous video workflow troubleshooting guide](./TROUBLESHOOTING.md) for credential setup, polling limits, failure handling, duplicate-job prevention and downstream automation checks.

## Example Output (`Format Video Output`)

Illustrative response shape (not a live render result):

```json
{
  "video_url": "https://media.velyxcloud.com/v/vid_c417ed447c.mp4",
  "task_id": "vid_c417ed447c",
  "requested_model": "kling-4.0-flash",
  "executed_model": "hailuo-3.0-lite",
  "charged_credits": 26,
  "refunded_diff_credits": 34
}
```
