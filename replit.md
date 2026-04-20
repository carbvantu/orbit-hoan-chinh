# Workspace

## Overview

pnpm workspace monorepo using TypeScript. The main product is ORBIT Automation Platform, a Vietnamese SaaS-style operations dashboard for managing short-video publishing schedules, account profiles, worker queues, realtime logs, comments, and AI caption generation.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Frontend**: React + Vite
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **AI**: Gemini via Replit AI Integrations
- **Build**: esbuild (CJS bundle for API), Vite for web

## Artifacts

- `artifacts/api-server` — shared Express API mounted under `/api`
- `artifacts/orbit-automation` — ORBIT web dashboard mounted at `/`
- `artifacts/mockup-sandbox` — design canvas sandbox mounted at `/__mockup`

## ORBIT Backend

The ORBIT API contract lives in `lib/api-spec/openapi.yaml` and generates React Query hooks plus Zod validators. Backend routes are implemented in `artifacts/api-server/src/routes/orbit.ts`.

Core ORBIT endpoints:

- `GET /api/orbit/dashboard`
- `GET/POST /api/orbit/accounts`
- `GET/POST /api/orbit/schedules`
- `PATCH /api/orbit/schedules/:id`
- `GET /api/orbit/tasks`
- `POST /api/orbit/tasks/:id/retry`
- `GET /api/orbit/logs`
- `GET /api/orbit/comments`
- `POST /api/orbit/generate-caption`

Database tables are defined in `lib/db/src/schema/orbit.ts` and seed demo records on first ORBIT API request if empty.

## ORBIT Frontend

The web dashboard uses a shared language provider in `artifacts/orbit-automation/src/lib/i18n.tsx`. The sidebar includes a language selector with Vietnamese as the default language and English as an alternate language. The selected language is saved to local storage and applied to the document language attribute.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/orbit-automation run dev` — run ORBIT frontend locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
