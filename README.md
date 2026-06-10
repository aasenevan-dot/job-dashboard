# Job Research Dashboard

A self-contained HTML job-search dashboard served by a small Express app, ready to deploy on [Render](https://render.com).

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000

## Deploy on Render

This repo includes a `render.yaml` blueprint, so deployment is one click:

1. Push this repo to GitHub (already done: `aasenevan-dot/job-dashboard`).
2. In Render, choose **New → Blueprint** and point it at this repo, **or** create a **New → Web Service** with:
   - **Build command:** `npm install`
   - **Start command:** `npm start`
3. Render assigns a `PORT` env var automatically; the server reads it.

The site is served from `index.html`.
