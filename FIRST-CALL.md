# First Velyx video call from n8n

This guide covers one text-to-video job with the repository's n8n workflow. Importing the JSON and configuring credentials do not submit a video job. Clicking **Execute workflow** and submitting the form sends a generation request, which may reserve credits. There is no free-render assumption.

## 1. Check the live model and budget

Before opening n8n, check the [official API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=first_call_docs) for currently supported model IDs, duration limits, request fields and credit billing. The template submits a five-second clip. Its form includes the IDs bundled in the JSON; the docs currently identify `wan-3.0` and `wan-3.0-prime` as legacy aliases for `happywan` and `happywan-prime`. If a form choice is unavailable or no longer desired, edit the dropdown to match the current catalog before execution.

Check available and reserved credits in the Velyx Console. The docs also describe `GET /v1/account` as a read-only account and ledger check; it does not create a video job. Compare available credits with the selected model and five-second duration in the current catalog, and set a budget for this single run. The docs describe credits as reserved at submission and captured on success; they describe automatic refunds for failed or policy-rejected renders. Confirm the actual ledger result for your task rather than relying on a general policy description. A submission can incur a charge even if your local n8n execution later times out.

## 2. Import and store the key as an n8n credential

1. Download `velyx-ai-video-generator.json` from this repository and import it into n8n. Leave the workflow inactive while configuring it.
2. In n8n, create a **Header Auth** credential with header name `Authorization` and value `Bearer YOUR_VELYX_API_KEY`.
3. Select that credential in both **Create Video (Velyx)** and **Check Status (Velyx)**.
4. Keep the key in n8n's credential store. Do not paste it into a form field, workflow expression, JSON export, screenshot, prompt, source control, or shared execution log. Restrict who can view or use the credential and rotate/revoke it if it is exposed. The [official authentication docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=authentication) specify Bearer token authentication and advise keeping keys server-side.
5. Leave redirects disabled on both HTTP Request nodes as configured by the current template. If an imported copy has redirects enabled, disable them before attaching the credential.

## 3. Submit one job and record its task ID

Review the prompt, selected model and aspect ratio, then submit once. The workflow sends a five-second text-to-video request to `POST /v1/videos/generations`. Per the [API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=create_task), the endpoint returns `202 Accepted` with a `task_id` when the job is accepted; that response is not a completed video. Save the task ID and the n8n execution link or timestamp so you can reconcile the job.

The template checks the same task ID after 30-second waits, for up to ten status checks. That is a local polling limit of about five minutes plus request and execution time, not a provider cancellation or a guarantee that rendering finishes in five minutes. On success, review the video URL and output fields, including requested model, executed model and actual charged credits when returned. Confirm the media is accessible and appropriate before passing it to downstream nodes.

## 4. Handle errors without creating duplicate jobs

| Result | Action |
| --- | --- |
| `401` | Check that both HTTP nodes use the correct, active Header Auth credential. Never reveal the key while debugging. |
| `402` | Stop and recheck available credits and the current model cost. Do not automatically top up. |
| `403` or `451` | Stop and check the account or region guidance with Velyx support. Do not try to bypass an access restriction. |
| `404` | Verify the task ID and that the status node uses the ID returned by the create node. |
| `429` | Stop new submissions and let existing jobs finish; check current concurrency guidance. |
| `5xx`, connection timeout, or unclear create result | Keep the execution details and task ID if available. The request may have been accepted even if n8n did not show the response. Reconcile the job in the console or with support before considering another POST. |
| Polling limit reached | Keep the original task ID and check that task again later. A local timeout does not prove the render stopped. |
| `failed` task | Record the task ID and error, then verify the ledger before deciding whether to submit a new job. |
| Missing or inaccessible video URL | Inspect the terminal task response and verify access before sending it to another service. |

The workflow does not automatically retry a generation POST, and its status switch handles job states rather than every HTTP transport error. Avoid adding automatic POST retries: an uncertain first submission can otherwise become a duplicate job. The repository's [troubleshooting guide](./TROUBLESHOOTING.md) has additional checks for polling and downstream handling.

## Official links

- [Velyx API docs](https://velyxcloud.com/docs?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=api_reference)
- [Velyx developer platform](https://velyxcloud.com/?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=developer_platform)
- [Velyx n8n workflow overview](https://velyxcloud.com/n8n-ai-video-workflow?ref=github_n8n&utm_source=github&utm_medium=referral&utm_campaign=n8n_readme_activation&utm_content=workflow_guide)

