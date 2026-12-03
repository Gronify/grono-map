# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

npm-workspaces + Turborepo monorepo: an AI-assisted map app. Users describe what they want in natural language; the API turns it into an Overpass QL query (Gemini via LangChain), runs it against the public Overpass API, and the web app renders results on a Leaflet map.

- `apps/api` — NestJS 11 + TypeORM + PostgreSQL/PostGIS (based on the brocoders nestjs-boilerplate; see `apps/api/README.md`). Global prefix `/api/v1`, default port 3001.
- `apps/web` — Next.js 15 (Turbopack, React 19), Tailwind, shadcn/Radix, react-leaflet.
- `packages/typescript-config` — shared tsconfigs (base/nest/next).

## Commands

Run from repo root (Turbo) unless noted:

- `npm run dev` / `dev:api` / `dev:web` — dev servers
- `npm run build`, `npm run lint`, `npm run test`, `npm run test:e2e`
- `npm run format` — prettier
- `npm run migration:run:api`, `npm run seed:api`
- Single API test: `npm run test -w api -- path/to/file.spec.ts` (or `-t "name"`)
- Migrations (in `apps/api`): `npm run migration:generate -- src/database/migrations/Name`, `migration:create`, `migration:revert`
- Hygen scaffolding (in `apps/api`): `npm run generate:resource:relational`, `add:property:to-relational`, `seed:create:relational` — templates live in `apps/api/.hygen`
- Web has no test script; its lint is `next lint`.

Infra: `docker-compose.yaml` at root provides postgres (postgis, data dir bind-mounted at `./db` — never edit/commit it), redis, maildev, api, and adminer (`--profile tools`). Root `.env` (see `.env.example`) feeds compose; API env template is `apps/api/env-example-relational`. Web needs `NEXT_PUBLIC_API_HOST` (e.g. `http://localhost:3001/api/v1`).

Git hooks (husky): pre-commit runs `npm run lint`; commit messages are checked by commitlint (conventional commits, e.g. `feat:`, `refactor:`).

## API architecture

Feature modules under `apps/api/src` follow the boilerplate's hexagonal layout: `domain/` (plain classes) → `dto/` → `infrastructure/persistence/` (abstract repository + `relational/` TypeORM entities, mappers, repositories). New resources should be generated with Hygen rather than hand-written.

Project-specific domain modules: `map-queries`, `markers`, `tags`, `comments`, `social`, `redis`.

Key flow in `map-queries`:
- `MapQueriesService` holds a LangChain `RunnableSequence` (prompt → `ChatGoogleGenerativeAI`, provided by `gemini.provider.ts`) that emits a single-line Overpass QL query. The prompt enforces a strict format with `around:radius,lat,lon`.
- `fetchOverpassData` calls Overpass via `overpassFetch` (retries 429/502/503/504 and non-JSON 200s, alternating `overpass-api.de` and `overpass.openstreetmap.fr`; a descriptive `User-Agent` is required or Overpass returns 406). It forces `out center;` so ways/relations carry coordinates in the same response; `enrichOverpassElementsBatch` (node/way lookups) is only a fallback for elements without a center.
- The LLM is never given coordinates: it writes `LAT,LON` and `normalizeOverpassQuery` rewrites every `(around:R,…)` clause with the real lat/lon.
- Controller endpoints beyond CRUD: `ai/generate-overpass-query`, `ai/generate-and-fetch-overpass-query`, `create-from-osm`, `around-point`.
- Config: `map-query.config.ts` requires `AI_API_KEY` and `AI_MODEL_NAME` (validated at boot; default model `gemini-2.5-flash`).

Config is typed through `AllConfigType` (`src/config/config.type.ts`); each module has a `config/*.config.ts` using `registerAs` + `validateConfig`. Other boilerplate pieces: auth (email/Google/Facebook, JWT, sessions), roles/statuses, files (S3 / local), mailer, i18n.

Container startup (`startup.relational.dev.sh`) waits for postgres, runs migrations and seeds, then starts prod build.

## Web architecture

Feature-Sliced-Design-style layout in `apps/web/src`: `app` (Next routes) → `pages` (page compositions, e.g. `map-page`) → `widgets` (`Map`, `login-dialog`) → `features` (`auth`, `send-overpass-query`) → `entities` → `shared` (`api` axios client using `API_URL`, `components`, `lib`, `config`). Import downward only; each slice exposes an `index.ts`.
