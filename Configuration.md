# Configuration

TaskFlow is configured via a `.env` file at the project root. Start from the template:

```bash
cp .env.example .env
```

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Your Google Gemini API key, used by the `@google/genai` integration for the app's AI-assisted features (e.g. voice-to-text processing). Originally auto-injected by AI Studio's Secrets panel when built there — for self-hosting, set this manually. |
| `APP_URL` | Yes | The public URL where the app is hosted. Used for self-referential links, OAuth callbacks, and API endpoints. Originally auto-injected with a Cloud Run service URL by AI Studio — for self-hosting, set this to your externally-reachable URL (e.g. behind your reverse proxy/Cloudflare). |

> Note: this repo was originally scaffolded via Google AI Studio, which explains why `.env.example` describes these two variables in terms of AI Studio's runtime injection. For a self-hosted deployment on your own infrastructure, treat both as plain environment variables you set yourself before running `npm run start`.

## Where configuration is consumed

- Loaded server-side via `dotenv` in `server.ts`.
- `GEMINI_API_KEY` is passed through to the `@google/genai` client for Gemini API calls.
- `APP_URL` is used anywhere the app needs to construct an absolute URL back to itself.

## Suggested additions for self-hosting

If you're deploying this outside AI Studio (e.g. on your own Ubuntu server behind HAProxy/Cloudflare), consider extending `.env` with anything currently hardcoded that you want to vary by environment — for example:

- Session/auth secret(s), if/when session-based auth is added beyond the current bcrypt password hashing
- Port binding, if you want the Express server to listen on something other than its default
- Any future database connection string, if TaskFlow moves off its current data layer

Document any variables you add here so the wiki stays in sync with `.env.example`.
