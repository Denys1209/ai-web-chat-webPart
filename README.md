# AI Web Chat — Web Interface (`ai-web-chat-webPart`)

The **Next.js + TypeScript** frontend for **[AI Web Chat](https://github.com/Denys1209/AI-web-chat)** — a fully local, vision-capable LLM chat application powered by **Gemma 4**, an ASP.NET Core Web API, and a Python gRPC inference server.

> **Backend & Inference Repository:** [Denys1209/AI-web-chat](https://github.com/Denys1209/AI-web-chat) · **YouTube Series:** [@blackFoxiCode](https://www.youtube.com/@blackFoxiCode)

---

## Features

- **Authentication:** User registration (`/register`) and JWT-backed sign-in (`/login`) with protected conversation routes.
- **Multi-Thread Chat History:** Create, switch between, and revisit persistent conversations (`/user/threads` and `/user/threads/[id]`).
- **Token-by-Token Streaming:** Consumes Server-Sent Events (SSE) from the ASP.NET Core backend for real-time streamed responses.
- **Vision / Image Attachments:** Upload images (`JPEG`, `PNG`, `WebP`) alongside prompts to ask the local Gemma 4 model about photos.
- **Modern Accessible UI:** Built with **Next.js App Router**, **shadcn/ui**, **Base UI**, **Tailwind CSS**, and **Lucide Icons**.

---

## Routes

| Route | Purpose |
| :--- | :--- |
| `/` | Landing / entry redirect |
| `/login` | User sign-in page |
| `/register` | New account registration page |
| `/user/threads` | Authenticated user's conversation list |
| `/user/threads/[id]` | Active chat thread with SSE streaming and image attachments |

---

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **UI & Styling:** shadcn/ui, `@base-ui/react`, Tailwind CSS, `class-variance-authority`, Lucide Icons

---

## Getting Started

Make sure the **[AI-web-chat](https://github.com/Denys1209/AI-web-chat)** Python gRPC server (`localhost:50051`) and ASP.NET Core Web API (`localhost:5000`) are running first.

```bash
git clone https://github.com/Denys1209/ai-web-chat-webPart.git
cd ai-web-chat-webPart
npm install
npm run dev
```

Open **`http://localhost:3000`** in your browser.
