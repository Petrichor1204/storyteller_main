# Storyteller Main

Monorepo for The Infinite Storyteller:

- `infinite-storyteller`: Cloudflare Worker game engine using Durable Objects and the Cloudflare AI binding.
- `storyteller-ui`: React + Vite web client.

The UI calls the worker at `http://localhost:8787` during local development.

## Prerequisites

- Node.js + npm
- Cloudflare Wrangler CLI (installed via `npm install` in the backend)
- A Cloudflare account with Workers + AI enabled for running the AI model

## Quick Start (Local Dev)

1. Start the worker (API)
```powershell
cd c:\Users\esikk\projects\storyteller_main\infinite-storyteller
npm install
npm run dev
```

2. Start the UI
```powershell
cd c:\Users\esikk\projects\storyteller_main\storyteller-ui
npm install
npm run dev
```

3. Open the UI (Vite prints the URL, typically `http://localhost:5173`).

## Scripts

Backend (`infinite-storyteller`)

- `npm run dev`: Run the Worker locally via Wrangler.
- `npm run deploy`: Deploy the Worker.
- `npm test`: Run unit tests (Vitest).
- `npm run cf-typegen`: Generate Cloudflare types.

Frontend (`storyteller-ui`)

- `npm run dev`: Start the Vite dev server.
- `npm run build`: Type-check and build.
- `npm run lint`: Lint the UI.
- `npm run preview`: Preview the production build locally.

## Notes

- The backend uses a Durable Object (`GameSession`) to store game state per session.
- CORS is enabled in the worker to allow the UI to call it in dev.
- The AI model is configured in `infinite-storyteller/wrangler.jsonc`.
