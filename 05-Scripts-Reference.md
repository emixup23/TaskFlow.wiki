# Scripts Reference

All scripts are defined in `package.json` and run via `npm run <script>` (or `bun run <script>`).

| Script | Command | What it does |
|---|---|---|
| `dev` | `tsx server.ts` | Runs the Express server directly via `tsx`, for local development. |
| `build` | `vite build && esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs` | Two-step production build: Vite builds the frontend, esbuild bundles the Express server into `dist/server.cjs`. |
| `start` | `node dist/server.cjs` | Runs the bundled production server. Requires `npm run build` to have been run first. |
| `preview` | `vite preview` | Serves the built frontend locally for a quick production-build sanity check (frontend only — doesn't run the API). |
| `lint` | `tsc --noEmit` | Type-checks the whole project without emitting output. There's no ESLint config in this repo, so this is your main static-analysis step. |
| `clean` | `rm -rf dist server.js` | Removes build artifacts. |

## Typical workflows

**Local development:**
```bash
npm install
cp .env.example .env   # then fill in GEMINI_API_KEY / APP_URL
npm run dev
```

**Production build & run:**
```bash
npm install
npm run build
npm run start
```

**Before committing:**
```bash
npm run lint
```
