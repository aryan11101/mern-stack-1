# Express Backend

A blank Node.js Express backend ready for adding API routes and server-side functionality.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/api-server/src/app.ts` — Express application and middleware
- `artifacts/api-server/src/index.ts` — server startup and port handling
- `artifacts/api-server/src/lib/mongo.ts` — MongoDB connection setup
- `artifacts/api-server/src/models/item.ts` — Mongoose Item model
- `artifacts/api-server/src/scripts/seed-items.ts` — repeatable sample data seeder
- `artifacts/api-server/src/routes/` — API route modules
- `artifacts/api-server/src/routes/health.ts` — health check endpoint
- `artifacts/api-server/src/routes/items.ts` — items collection endpoint

## Architecture decisions

- The API is served under `/api` so it can be routed cleanly alongside future frontend artifacts.
- The server requires `PORT` from its managed runtime instead of hardcoding a development port.
- Pino is used for structured request and server logging.
- MongoDB credentials are provided through the `MONGO_URI` secret and never stored in source code.

## Product

This is an Express backend with a MongoDB-backed `Item` model. It exposes a health check at `/api/healthz` and returns all items from `GET /api/items`.

## User preferences

No preferences recorded.

## Gotchas

- Use the managed API Server workflow to run the backend so the required port and routing environment are provided.
- The server connects to MongoDB before it begins listening for requests.
- MongoDB Atlas must allow this environment's IP address in its Network Access allowlist.
- Run `pnpm --filter @workspace/api-server run seed:items` to add or update the three sample items.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
