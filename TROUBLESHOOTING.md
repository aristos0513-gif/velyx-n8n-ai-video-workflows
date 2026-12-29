# Troubleshooting asynchronous AI video generation in n8n

This guide is maintained by the VelyxCloud team. It describes the workflow in [velyx-ai-video-generator.json](./velyx-ai-video-generator.json) and practical checks you can use with other asynchronous video APIs as well. The node mapping below is based on the exported workflow; it is not a live service availability or performance test.

## 1. Import and configure the workflow

- Import the JSON in an inactive workflow. Set up an HTTP Header Auth credential named `Authorization` with the value `Bearer YOUR_API_KEY`. Select the credential in both Velyx HTTP Request nodes. Never put the real key into exported workflow JSON or screenshots.
- Fill the form with a short permitted prompt, one model and an aspect ratio. The exported request fixes duration to 5 seconds. Check current credit pricing, supported model IDs and available credits in the [official API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=troubleshooting_cost_check) and Velyx Console before running a billable request. The template submits a five-second job; estimates copied from old workflow versions are not a current quote.
- Start with one test, rather than a batch, and record the task ID and actual credit charge.

## 2. Follow the task, not just the initial HTTP response

The creation request returns a task ID. A successful HTTP response on the creation request does not mean the video has rendered. The workflow passes the task ID to the status request, waits between polls, and routes the result by state:

| Observed result | Node / next step |
| --- | --- |
| `succeeded` | Format Video Output; inspect `video_url` and task ID |
| `failed` | Stop on Failure; inspect the reported error code |
| Not terminal, fewer than 10 polling attempts | Wait 30s, then check the same task again |
| Not terminal at the polling limit | Stop on Timeout |

The exported workflow limits its status-check loop to ten attempts, nominally five minutes plus request time. A local polling timeout is not proof that a provider stopped rendering. Check the original task status and billing before submitting a new generation request.

## 3. Diagnose common failures

| Symptom | What to check |
| --- | --- |
| Authentication error | Verify that both HTTP nodes use the same authorized credential; do not print the key |
| No task ID | Inspect the creation response and node error; don't begin a poll with an empty ID |
| Repeated processing status | Confirm the same task ID is used at each poll; check the existing task after the local timeout |
| Rate limit or temporary transport failure | Review the actual response and retry guidance. Avoid blindly retrying a generation POST, which can create duplicate jobs or charges |
| Failed or safety-blocked task | Preserve the task ID and error code; check the current billing/refund policy and actual transaction |
| Missing or unavailable video URL | Inspect the terminal response and test that the expected media can be retrieved before passing it to another application |

HTTP transport errors may stop an HTTP Request node before the status switch runs; the current workflow handles terminal job states but does not implement a separate HTTP-error retry branch. Add explicit error handling if you need resilient batch operation.

## 4. Prepare downstream automation

Use the returned task ID as the durable reference for each rendered asset. Keep the requested model separate from the executed model, since a retry or provider fallback could change what actually ran. Record the actual charged and refunded credits rather than assuming every render costs the initial estimate.

For a spreadsheet-based batch, track one row per input: internal row ID, submission timestamp, task ID, last status, media URL, requested/executed model and actual credits. Submit only rows that have not already been accepted. After a timeout, reconcile the known task before considering a new submission.

Before connecting a social publishing node, confirm that the media is accessible, expected, and approved for that destination. Keep publishing disabled during your first test.

## 5. Test before production

Run one normal job under an approved test budget. Separately check the failure and timeout paths with synthetic status responses in a copy of the workflow. Do not repeatedly generate videos just to exercise errors. Review that the success path captures the documented fields, and that failure and timeout paths stop without triggering downstream publishing.

For the importable example and first-run steps, see [FIRST-CALL.md](./FIRST-CALL.md) and the [workflow README](./README.md). Official endpoint behavior and current prices are documented in the [Velyx API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=troubleshooting_api_docs).
