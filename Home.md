# TaskFlow Wiki

TaskFlow is a collaborative task management platform with gamification, role-based access control (RBAC), customizable workflows, activity audit logs, and administrator analytics.

It's a self-hosted, single-repo application: a React + TypeScript frontend built with Vite, served alongside an Express/TypeScript backend that also integrates Google's Gemini API for AI-assisted features.

## Quick Links

| Page | What's in it |
|---|---|
| [[Getting Started]] | Cloning, installing, environment setup, dev/build/run commands |
| [[Architecture]] | Project structure, frontend/backend layout, tech stack |
| [[Features]] | Task management, gamification, chat, meetings, tickets, admin tools |
| [[Configuration]] | Environment variables and what they control |
| [[Scripts Reference]] | Every `npm run` script and what it does |
| [[Contributing]] | How to propose changes |

## At a Glance

- **Frontend:** React 19 + TypeScript, Vite 6, Tailwind CSS 4, D3.js (analytics), Motion (animations), Lucide React (icons), Prism.js (syntax highlighting), canvas-confetti (gamification effects)
- **Backend:** Express (`server.ts`, run via `tsx`), bcryptjs (password hashing), `@google/genai` (Gemini API), dotenv
- **Tooling:** TypeScript, ESBuild, Autoprefixer
- **Package manager:** npm, or bun (a `bun.lock` is included)
- **License:** MIT

## Core Feature Areas

TaskFlow bundles several modules under one app shell:

- **Task & workflow management** — Kanban board, table view, timeline view, daily tasks, filters, tagging, batch task creation
- **Gamification** — XP progression, level-up celebrations, an "Adventure Path" progression tab, Kudos-based peer rewards, confetti effects
- **Team collaboration** — chat/messenger with comments, direct messages, channels, meetings with scheduling and detail views
- **Admin & governance** — role-based access control, user management, audit logs, backup/restore, theming, form builder, a relationship graph view, and a ticketing system
- **Productivity extras** — a notepad view, an in-app code editor tab, and voice-to-text input

See [[Features]] for a fuller breakdown of what each area does.

## Repository

- Source: https://github.com/emixup23/TaskFlow
- License: MIT (see `LICENSE` in the repo root)
