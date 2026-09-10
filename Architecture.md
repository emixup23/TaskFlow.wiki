# Architecture

## Project structure

```
TaskFlow/
├── public/              # Static assets
├── src/                 # Application source code
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   ├── types.ts
│   ├── api/             # Client-side API layer (calls to the Express backend / Gemini)
│   ├── assets/          # Images, icons, static resources used by components
│   ├── components/      # All React UI components (see below)
│   ├── constants/        # Shared constants (e.g. storageKeys.ts)
│   ├── context/         # React context providers (app-wide state)
│   ├── data/            # Static/demo data
│   ├── hooks/            # Custom React hooks (e.g. useGlobalKeyboardShortcuts.ts)
│   └── utils/            # Utility/helper functions
├── assets/.aistudio     # Project assets (AI Studio scaffold artifacts)
├── server.ts            # Express backend entry point
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript configuration
├── .env.example         # Environment variable template
└── package.json
```

## Frontend

- **React 19 + TypeScript**, bootstrapped and bundled with **Vite 6**.
- **Tailwind CSS 4** for styling.
- **D3.js** powers the admin analytics visualizations.
- **Motion** handles UI animations (level-up modals, transitions).
- **Lucide React** supplies the icon set (alongside a custom `src/components/icons` directory for bespoke SVG icons).
- **Prism.js** provides syntax highlighting, used by the in-app code editor tab.
- **canvas-confetti** drives the celebratory effects tied to gamification events (level-ups, kudos).

The component tree under `src/components/` is organized by feature area rather than by type, including dedicated subdirectories: `adventure/`, `chat/`, `common/`, `forms/`, `icons/`, `modals/`, `notepad/`, `providers/`, and `workspace/`.

Top-level views/components include the Kanban board, table view, timeline view, daily tasks view, admin dashboard, gamification view, chat view, meetings view, ticket system view, notepad view, form builder view, relationship graph view, audit log view, backup/restore view, and user/access management views. See [[04 Features]] for what each does.

## Backend

- A single **Express** server defined in `server.ts`, run directly via `tsx` in development and bundled with **esbuild** for production (`dist/server.cjs`).
- **bcryptjs** handles password hashing for authentication.
- **`@google/genai`** integrates the Google Gemini API — used for the app's AI-assisted features (e.g. voice-to-text processing, AI-generated content/suggestions).
- **dotenv** loads environment configuration from `.env`.

Because the frontend build and backend bundle are both produced by `npm run build`, the Express server is responsible for serving the built frontend assets in production as well as handling API routes — a single-process deployment model, which keeps self-hosting simple (one Node process to run and reverse-proxy).

## State & data

- **`src/context/`** holds React context providers for app-wide state (likely auth/session, gamification state, theming — worth documenting the specific providers here once you're ready to detail them).
- **`src/constants/storageKeys.ts`** centralizes keys used for persisted client-side storage.
- **`src/data/`** holds static or seed/demo data, consistent with the app's "Remove Demo Data" admin feature.

## Notable cross-cutting features

- **RBAC** — enforced via `ProtectedRoute.tsx` and an `AccessDeniedView.tsx` / `AccessManagerView.tsx` pair, with `UserManagementView.tsx` / `UserManagementModal.tsx` for administering roles.
- **Audit logging** — `AuditLogView.tsx` surfaces a history of actions across the platform.
- **Theming** — `ThemeEditorModal.tsx` allows customizing the app's look, tying into the Tailwind-based styling system.
- **Backup/restore** — `BackupRestoreView.tsx` gives admins a way to export/import platform state.

## Where to go next

- [[Features]] for a functional walkthrough of each module
- [[Configuration]] for environment variables
- [[Getting Started]] for running this locally or self-hosted
