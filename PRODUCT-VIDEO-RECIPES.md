# n8n AI product video workflow: three B-roll recipes for e-commerce

A practical guide from the VelyxCloud team for e-commerce developers and agencies who need short, reusable product-scene clips. It uses the [existing importable n8n workflow](./velyx-ai-video-generator.json); it is not a new workflow or a claim that the sample prompts have been rendered.

## What the current template accepts

The form exposes **Prompt**, **Model** and **Aspect Ratio**. It sends a text-to-video request with a 5-second duration and returns a task ID, then checks status until success, failure or timeout. Choose a currently supported model and inspect its current credit cost before submitting a render. The form does not accept a product reference image or automatically publish to an ad platform.

Use it for concept footage and generic B-roll. For exact SKU appearance, logos or regulated product claims, use a separately verified image-to-video or licensed product-footage workflow and review the result against the source asset.

## Three starting prompts

These are example prompt inputs, not samples of actual output. Select one ratio in the workflow form; keep a single shot and a simple motion for the first test.

| Use case | Aspect ratio | Prompt |
| --- | --- | --- |
| Vertical Reel or Short | 9:16 | A plain unbranded ceramic mug on a pale oak table, morning window light, slow camera push-in, small wisps of steam, clean background, no text or logos, one continuous shot. |
| Square catalog teaser | 1:1 | A simple unbranded kraft-paper gift box on a soft neutral studio surface, gentle side light, slow camera arc, restrained shadows, blank clean packaging, no readable lettering. |
| Landscape website hero | 16:9 | A tidy minimalist desk arrangement with a blank notebook and unbranded pen, soft afternoon light, slow left-to-right camera glide, empty space on the right for a headline, no text. |

## Start with one asset, not a batch

1. Import the [workflow JSON](./velyx-ai-video-generator.json) and configure your own Header Auth credential in both HTTP Request nodes. See the [setup guide](./README.md).
2. Paste one prompt into the form, choose one model and ratio, then run **one** budget-approved video job.
3. Use the returned status and task ID to track the job. Only a terminal success with a usable media URL is ready for review.

Record the model actually used and the actual credit charge, rather than assuming the requested model or advertised estimate was the final result.

## Add a human review gate before publishing

Use one row per draft in a sheet or database with these columns:

```csv
asset_id,prompt,aspect_ratio,requested_model,task_id,status,video_url,executed_model,charged_credits,approval,review_notes
```

This is a suggested downstream tracking structure, not a built-in spreadsheet or live integration. Keep the status switch and failure/timeout branches in the original template. Route only completed jobs into an approval queue; turn on publishing only after approval.

Review each clip for product accuracy, brand rights, platform aspect ratio, visual artifacts, unintended text or logos, and any claims that could mislead customers. Generic generated imagery should not be presented as proof of an actual product's properties or performance.

For failed jobs and polling limits, use the [troubleshooting guide](./TROUBLESHOOTING.md). The current workflow is a text-to-video starting point, and no live renders were performed for this guide.

## Get started

[Open the Velyx developer platform](https://velyxcloud.com/?ref=github_n8n_product_video&utm_source=github&utm_medium=referral&utm_campaign=product_video_recipes) to view current model availability and credit details. [API documentation](https://velyxcloud.com/docs?ref=github_n8n_product_video&utm_source=github&utm_medium=referral&utm_campaign=product_video_recipes) has the current request contract.
