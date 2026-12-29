# n8n AI Video Generation Workflow (Kling 4.0, Hailuo 3.0, Vidu Q3 & Wan 3.0)

An **n8n workflow template** for submitting a five-second video generation job through [Velyx's unified API](https://velyxcloud.com/?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=intro) and polling for its result. It uses built-in n8n nodes, offers eight model dropdown options, and includes explicit success, failure and polling-limit branches. See the validation status below before using it with a live account.

### Workflow routing

```mermaid
graph TD
    Form["Video Prompt Form"]
    Submit["Create Video (Velyx)"]
    Wait["Wait 30s"]
    Status["Check Status (Velyx)"]
    Route["Route by Status"]
    Output["Format Video Output"]
    Fail["Stop on Failure"]
    Limit["Stop on Timeout"]
    Form --> Submit
    Submit --> Wait
    Wait --> Status
    Status --> Route
    Route -->|Succeeded| Output
    Route -->|Failed| Fail
    Route -->|Timeout| Limit
    Route -->|Other status before limit| Wait
```

Diagram based on the maintained workflow JSON, not an execution screenshot. The limit is ten status checks, not a hard wall-clock deadline; the workflow has not been validated against the live API.

## Why This Workflow?

Asynchronous video APIs need a clear job ID, a bounded polling loop and predictable handling of success and failure. This template provides a starting point:

- **One API, eight model options:** The form offers Kling 4.0, Hailuo 3.0, Vidu Q3 and Wan 3.0 options using the same request endpoint. Check the current API model availability before running.
- **Provider routing and billing:** See the [official API documentation](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=api_reference) for current behavior. The workflow does not itself implement provider failover, retry a submission automatically, or calculate refunds. Verify actual charged credits in your own account.
- **Polling guard (`Switch` node):** Waits 30 seconds before each status check and routes to `Succeeded`, `Failed`, or `Timeout` after at most ten checks. Ten waits total about five minutes; HTTP request duration and execution overhead are additional. The guard is not a hard five-minute wall-clock timeout.
- **Video result:** On a successful task, the workflow returns the provider's video URL. Confirm the returned URL and access/retention requirements before relying on it for downstream automation.
- **Structured output:** The `Format Video Output` node maps `video_url`, `task_id`, `requested_model`, `executed_model`, `charged_credits`, and `refunded_diff_credits`. A missing credit field is not evidence that the job was free or refunded.

## Current models and cost check

Model IDs, supported durations and credit prices can change. The workflow currently submits a five-second request and exposes the model options embedded in its form; check the [current Velyx model catalog and billing rules](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=model_cost_check) before choosing a model. The catalog lists `wan-3.0` and `wan-3.0-prime` as legacy aliases for `happywan` and `happywan-prime`; use the model IDs currently documented by Velyx when editing the form. Do not treat old estimates in screenshots, copied workflows or posts as a quote.

## Setup

1. **Get an API Key**
   Sign in to the developer console via **[velyxcloud.com](https://velyxcloud.com/?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=account_setup)** and create an account API key. Video generation can consume credits; do not assume a test key or a test run is free.

2. **Import the Workflow into n8n**
   - Download [`velyx-ai-video-generator.json`](./velyx-ai-video-generator.json) from this repository.
   - Use this maintained file, not the historical six-node export named `Generate AI Videos with Kling 4.0, Hailuo, Vidu & Wan (Velyx API).json`. The legacy export has no bounded status loop and is retained for reference only; do not execute it.
   - In n8n, open a new workflow, click the top-right **`...`** menu → **Import from File** (or copy the JSON and press `Cmd/Ctrl + V` directly on the canvas).

3. **Configure Header Auth Credential**
   - Create a new **Header Auth** credential in n8n:
     - **Name:** `Authorization`
     - **Value:** `Bearer YOUR_VELYX_API_KEY`
   - Select this credential in both **`Create Video (Velyx)`** and **`Check Status (Velyx)`** nodes.
   - Keep **Follow Redirects** disabled on both HTTP Request nodes. If you imported an earlier copy, update the two node options or re-import the latest template before attaching your credential. Use the documented HTTPS endpoint; investigate unexpected redirects rather than following them.

4. **Run It**
   - Review the model and credit requirements first. Click **Execute workflow**, fill out the popup form (Prompt, Model, Aspect Ratio), and check the returned task status and result. Do not resubmit automatically if a submission's outcome is uncertain.

## Validation status

The published workflow JSON was imported successfully, inactive and without credentials, in a local n8n 2.50.20 instance. Five separate offline fixture workflows, using synthetic responses and the template's routing/output/error nodes, exercised success on the third and tenth poll, failure, a pending job reaching the tenth poll, and a success response without the two mapped billing fields (both fields returned `null` in that fixture). The original live workflow was **not executed**: no real API requests, provider generation, account balances, or real billing were tested. These are local import and control-flow checks, not official n8n verification or a production guarantee.

The current template also explicitly disables HTTP redirects and cross-origin credential forwarding on both request nodes. In separate localhost-only checks using a synthetic Header Auth credential, both guarded requests stopped at a redirect without contacting its destination; an ordinary status request succeeded and a simulated rate-limit response and timeout stopped without retry. No Velyx endpoint, real credentials, or paid generation was used.

## Before your first video generation

Follow the [English first-call, credential safety and cost precheck guide](./FIRST-CALL.md). It covers the current request flow, a read-only balance check, one-job operation, and recovery when a submission or poll is interrupted. For current parameters, model support and pricing, use the [official API documentation](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=first_call_docs). The API docs are the source to recheck before each run; examples in this repository are not a live quote or service guarantee.

## 日本語ガイド / Japanese guide

[動画生成APIの非同期処理：task_id・ポーリング・タイムアウトの実装ガイド](./ASYNC-VIDEO-API-JA.md) — Pythonで既存ジョブを確認する方法と、二重生成・レート制限時の処理例。

## 한국어 가이드 / Korean guide

[쇼핑몰·광고팀을 위한 5초 상품 B-roll 제작 및 검수 가이드](./KOREAN-N8N-PRODUCT-VIDEO-REVIEW.md) — 타임아웃, 실패 처리, 사람의 승인, 소재당 비용 측정.

## E-commerce use case

For short product-scene B-roll, see the [three product video prompt recipes and review checklist](./PRODUCT-VIDEO-RECIPES.md), including a suggested approval queue before downstream publishing.

For a Shopify single-SKU workflow design with mock task states, manual review, cost precheck, timeout reconciliation, and safeguards against writeback loops, see [Shopify single-SKU video draft and human review](./SHOPIFY-SKU-VIDEO-REVIEW.md). Shopify lookup and writeback are not included in the current template.

## Troubleshooting and production checks

See the [asynchronous video workflow troubleshooting guide](./TROUBLESHOOTING.md) for credential setup, polling limits, failure handling, duplicate-job prevention and downstream automation checks.

## Example Output (`Format Video Output`)

Illustrative output shape only. The URL, identifiers and credit values are fictional, not a live render, current quote or refund promise:

```json
{
  "video_url": "https://example.invalid/fixture.mp4",
  "task_id": "fixture-task-001",
  "requested_model": "kling-4.0-flash",
  "executed_model": "hailuo-3.0-lite",
  "charged_credits": 26,
  "refunded_diff_credits": 34
}
```
