# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) v18+ recommended
- npm, or [bun](https://bun.sh/) — a `bun.lock` is included in the repo, so either works
- A Google Gemini API key (for the AI-assisted features)

## 1. Clone the repository

```bash
git clone https://github.com/emixup23/TaskFlow.git
cd TaskFlow
```

## 2. Install dependencies

```bash
npm install
```

or, with bun:

```bash
bun install
```

## 3. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Then fill in your own values. At minimum you'll need a `GEMINI_API_KEY`. See [[Configuration]] for the full list of variables and what they do.

## 4. Run in development mode

```bash
npm run dev
```

This starts the Express server (`server.ts`) via `tsx`, which serves the app in dev mode.

## 5. Build for production

```bash
npm run build
```

This runs two steps:
1. `vite build` — builds the frontend
2. `esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs` — bundles the backend into `dist/`

## 6. Run the production build

```bash
npm run start
```

This runs `node dist/server.cjs` — the bundled production server.

## Other useful commands

| Command | What it does |
|---|---|
| `npm run preview` | Preview the production frontend build locally |
| `npm run lint` | Type-check the project (`tsc --noEmit`) — no ESLint config in this repo, this is a type-check only |
| `npm run clean` | Removes build output (`dist/`, `server.js`) |

For the full picture of what each script does under the hood, see [[Scripts Reference]].

## Notes for a self-hosted deployment

Since TaskFlow ships as a single Express server serving the built frontend, a typical self-hosted setup looks like:

1. `npm run build` on the server (or in CI, then copy `dist/` over)
2. Set `.env` with production values (`GEMINI_API_KEY`, `APP_URL` pointed at your public URL)
3. Run `npm run start`, ideally behind a process manager (pm2, systemd) and a reverse proxy (nginx/HAProxy) for TLS termination
4. If you're running this behind Cloudflare or your own reverse proxy, make sure `APP_URL` reflects the externally-reachable URL, since it's used for self-referential links and API endpoints

> The repo doesn't currently ship a `Dockerfile` or `docker-compose.yml` at the root — if you've containerized this locally, consider committing that setup here (e.g. under a `docker/` directory) and documenting the exposed port and any volumes on this page.
