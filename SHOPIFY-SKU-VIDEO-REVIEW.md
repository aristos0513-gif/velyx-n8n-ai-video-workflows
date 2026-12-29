# Shopify single-SKU video draft and human review

This is a design example for connecting one Shopify product variant to the repository's existing n8n video workflow. It does not add Shopify nodes or an integration to the supplied workflow. No Shopify store, product, credential, Velyx API, or generated video was used for this example.

## What the template does today

The repository workflow collects a prompt, model, and aspect ratio in an n8n form, submits one five-second video task to Velyx, waits 30 seconds between status checks, and routes success, failure, or the ten-check polling limit. It returns fields such as `task_id`, video URL, requested/executed model, and billing fields when the API response includes them.

It does **not** read Shopify products, look up SKUs, write product media or metafields, call a Shopify API, or provide an approval queue. Those parts below are a proposed manual or separately configured integration. Follow [FIRST-CALL.md](./FIRST-CALL.md) for Velyx credentials, current prices, and the safe first-run process before connecting a real generation request.

## Design the one-SKU record

Use a stable Shopify variant ID as the identity when available, with SKU as a human-readable label. A SKU can be blank or duplicated; do not assume it uniquely identifies a variant. The Shopify Admin GraphQL API exposes variant data including SKU, and its `productVariants` query supports searching by SKU. See Shopify's [productVariants query](https://shopify.dev/docs/api/admin-graphql/latest/queries/productVariants) and [ProductVariant object](https://shopify.dev/docs/api/admin-graphql/latest/objects/ProductVariant).

For a manual pilot, copy the product title, variant ID, SKU, and source product image URL from Shopify Admin into an n8n form or an internal tracking sheet. This repository's existing form has no fields for these values, so add and map them yourself in a workflow copy. Keep the Shopify Admin API credential out of prompts and exported workflow JSON; if you later automate reads, configure the needed Shopify app and least-privilege access according to Shopify's [access scopes documentation](https://shopify.dev/docs/api/usage/access-scopes).

Suggested tracking columns (the sample values are fictional):

```csv
shopify_variant_gid,sku,product_title,run_id,task_id,requested_model,status,video_url,charged_credits,review_status,reviewer,reviewed_at
gid://shopify/ProductVariant/900000000001,DEMO-MUG-01,Demo Ceramic Mug,run-demo-001,vid_demo_001,kling-4.0-flash,queued,,pending,pending,,
```

Keep one record per intended render. Store the n8n execution ID or a locally assigned `run_id` with the returned `task_id`; never create a second generation just because a browser tab closed or a polling run timed out.

## Precheck cost before a render

Before submitting, check the current model and five-second price in the [Velyx API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=shopify_sku_cost_check) and confirm available/reserved credits in the Velyx Console. The workflow hardcodes a five-second duration, and its dropdown can contain model IDs that later become aliases or unavailable. Set a one-job budget and get approval for that amount. A task submission may reserve credits; importing, editing, and reviewing mock data do not need to submit a task.

## Model the asynchronous lifecycle with mock data

The following is illustrative only. IDs, status payloads, and credit values are fabricated. Do not paste it into a live generation endpoint.

1. Start from one tracked variant, for example `DEMO-MUG-01`, and create local `run-demo-001` with status `not_submitted`.
2. For a real, budget-approved run only, submit exactly once and save the returned `task_id` against the same variant ID and run ID. Mock acceptance: `{"task_id":"vid_demo_001","status":"queued"}`.
3. Poll the same `task_id` and update the existing tracking row: mock status sequence `queued` → `processing` → `succeeded`. Do not create a new row or generation for each poll.
4. On mock success, attach a fictional `https://example.invalid/demo.mp4` to the review record and set `review_status` to `pending`. Do not write it to Shopify yet.
5. A reviewer checks product resemblance, rights, artifacts, text/logos, and destination requirements; records approve/reject plus reviewer and timestamp. Only an approved result is eligible for a separately configured Shopify write.

For offline verification, feed these fabricated status objects into a copy of the status-routing/output portion of the workflow or simply walk the state table below without executing HTTP nodes. Mock fixtures should exercise `queued` / `processing` to `succeeded`, `failed`, and ten checks still pending. Verify each fixture maps to the expected route and leaves the Shopify write step disabled. This is a proposed verification procedure, not a claim that this guide's mock fixtures were run in n8n.

| Mock case | Expected tracking action |
| --- | --- |
| `queued`, then `processing`, then `succeeded` | Update the same row; set review to `pending`; retain the task ID. |
| `failed` | Record failure and inspect the ledger before deciding whether a new, separately approved run is needed. |
| Still processing after ten checks | Mark `poll_timeout`, preserve task ID, and reconcile that task later; do not resubmit. |
| Create request timed out before task ID was displayed | Mark `submission_unknown`; reconcile via the existing execution/account/support records before any new POST. |

## Reconcile timeouts and prevent duplicate charges

The workflow's ten-check timeout is a local polling limit, not proof that the provider stopped rendering. Preserve the original `task_id`, check the same task again later, and compare the Velyx account ledger with the run record before considering another generation. If the create request's outcome is unknown and no task ID was captured, check the n8n execution record and contact service support as needed; do not blindly retry the POST. The Velyx service's current behavior and billing rules are described in its [API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=shopify_sku_async).

## Avoid Shopify writeback loops

Keep the first version read-only with respect to Shopify and make review manual. If you later configure a Shopify write, use a separate, explicit approval-triggered workflow, restrict it to the intended product/variant, and store a write marker or approved asset ID in your job record. Do not let a product update event trigger generation when that event was caused by your own video write. Filter events to meaningful source-field changes, ignore changes to the output field/marker, and deduplicate webhook deliveries by event ID or another stable event key before processing. Shopify's [webhook documentation](https://shopify.dev/docs/apps/build/webhooks) covers webhook subscriptions and delivery; the loop filter and idempotency logic remain your implementation responsibility.

The provided n8n template has no Shopify write node, webhook subscription, write marker, or deduplication logic. This guide does not claim Shopify upload or metafield write behavior has been implemented or tested.

## Links and references

- [Velyx first-call and credential guide](./FIRST-CALL.md)
- [Shopify productVariants query](https://shopify.dev/docs/api/admin-graphql/latest/queries/productVariants)
- [Shopify access scopes](https://shopify.dev/docs/api/usage/access-scopes)
- [Shopify webhooks](https://shopify.dev/docs/apps/build/webhooks)

