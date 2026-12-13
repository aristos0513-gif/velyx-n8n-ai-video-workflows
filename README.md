# 🎬 n8n AI Video Generator Workflows (Kling 4.0, Hailuo, Vidu & Wan)

[![n8n Workflow](https://img.shields.io/badge/n8n-Workflow%20Template-FF6D5A?logo=n8n&logoColor=white)](https://velyxcloud.com/?ref=github_n8n)
[![Models](https://img.shields.io/badge/Models-Kling%204.0%20%7C%20Hailuo%20%7C%20Vidu%20%7C%20Wan-blue)](https://velyxcloud.com/?ref=github_n8n)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A zero-dependency, production-ready **n8n workflow template** to generate cinema-grade AI videos using **Kling 4.0, Hailuo, Vidu, and Wan** through a single unified API endpoint (**[Velyx](https://velyxcloud.com/?ref=github_n8n)**).

![n8n Workflow Canvas](./workflow-canvas.png)

---

## ✨ Why Use This Workflow?

Integrating multiple AI video models in n8n usually requires separate API keys, custom payload schemas, manual retry logic, and handling expiring upstream video URLs. This workflow solves all of them out of the box:

- **One Endpoint, 4+ Video Models:** Switch between `kling-4.0-flash`, `kling-4.0-pro`, `hailuo`, `vidu`, and `wan` directly from a built-in n8n Form dropdown.
- **Automatic Provider Failover & Fair Billing:** If a primary model is congested, the gateway automatically routes your request to an available fallback model and refunds any credit difference.
- **Permanent Cloudflare R2 URLs:** Finished `.mp4` files are delivered via persistent CDN links (`media.velyxcloud.com`), so downstream nodes (Slack, Notion, Google Drive, or social schedulers) never break due to expired URLs.
- **Safe JSON Escaping:** Uses `JSON.stringify()` in the HTTP Request body so multi-line prompts or special characters never trigger JSON syntax errors.

---

## 🏗️ How It Works

1. **Video Prompt Form (`Form Trigger`):** Collects `Prompt`, `Model`, and `Aspect Ratio` (`16:9`, `9:16`, `1:1`) via a clean web form—no Google Sheets or third-party OAuth required.
2. **Create Video (`HTTP Request`):** Sends a `POST` request to `https://api.velyxcloud.com/v1/videos/generations` and returns a `task_id`.
3. **Wait 30s (`Wait`):** Pauses execution while the video renders asynchronously.
4. **Check Status (`HTTP Request`):** Polls `GET /v1/videos/generations/{task_id}` for the latest job status.
5. **Is Completed? (`IF`):** Routes back to **Wait 30s** until `status` equals `succeeded`, then outputs the permanent `video_url` on the `true` branch.

---

## 🚀 Quick Setup (2 Minutes)

### 1. Get a Free Velyx API Key
Sign up at **[velyxcloud.com](https://velyxcloud.com/?ref=github_n8n)** and generate an API key from your dashboard.

### 2. Import the Workflow into n8n
1. Download [`velyx-ai-video-generator.json`](./velyx-ai-video-generator.json) from this repository (or copy its raw JSON).
2. Open your n8n canvas and press **`Cmd + V`** (macOS) or **`Ctrl + V`** (Windows/Linux) to import all nodes.

### 3. Configure Header Auth Credentials
1. In n8n, create a new **Header Auth** credential:
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_VELYX_API_KEY`
2. Attach this credential to both **`Create Video (Velyx)`** and **`Check Status (Velyx)`** nodes.

### 4. Run & Generate
Click **Execute workflow**, fill in the popup form with your prompt, and grab your permanent `.mp4` link from the `true` branch of **`Is Completed?`**.

---

## 💡 Customization Ideas

- **Batch Video Production:** Replace the **Video Prompt Form** with a **Google Sheets**, **Airtable**, or **Notion** trigger to generate videos in bulk from a content calendar.
- **Auto-Publishing Pipeline:** Connect **Slack**, **Telegram**, **Google Drive**, or a social media scheduler to the `true` branch of **Is Completed?** to automatically deliver finished videos.

---

## 📄 License

MIT License — feel free to fork, modify, and use in commercial automation pipelines.
