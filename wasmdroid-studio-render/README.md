# WasmDroid Studio — Render Deployment Guide

This package contains everything needed to deploy **WasmDroid Studio** to [Render](https://render.com) as a Static Site or Web Service.

## Quick Deploy to Render

1. Push the contents of this archive to a **GitHub** or **GitLab** repository.
2. Log in to your [Render Dashboard](https://dashboard.render.com/).
3. Click **New +** -> **Blueprint** (to use the included `render.yaml` automatically) OR choose **Static Site**:
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `dist`
4. *(Optional)* Add your Firebase environment variables under the **Environment** tab (see `.env.example`). If omitted, WasmDroid Studio automatically runs with an instant local IndexedDB/LocalStorage authentication and profile engine so every feature works out-of-the-box.

## Local Development

```bash
npm install
npm run dev
```
