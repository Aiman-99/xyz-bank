# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.
For what the app does, see [README.md](README.md); for why it is built this
way, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Layout

npm workspaces monorepo, Node.js 20+, TypeScript, ESM (`"type": "module"`).

```
server/src
  app.ts          Entry point (Vercel imports this file - see "Deployment" below)
  create-app.ts   createApp(db): middleware, /api routes, static frontend
  routes/         HTTP layer: parse + validate input, call a service
  services/       Business rules + SQL (accounts.ts, customers.ts)
  db/             Db interface (pg or PGlite), schema.ts, seed.ts
  money.ts        Amount parsing/formatting (integer minor units)
  validation.ts   Zod schemas and field limits
  auth.ts         JWT signing/verification, role guards
  errors.ts       AppError + the single error handler
server/test       Vitest + Supertest suites
client/src        React 19 + Vite app (Login, CustomerView, ManagerView, api.ts)
```

The client build is written to `server/public` (generated, not committed).

## Commands

Run from the repository root:

| Task | Command |
| ---- | ------- |
| Install | `npm install` |
| Dev (API :3000 + web :5173) | `npm run dev` |
| Tests | `npm test` |
| Type check | `npm run typecheck` |
| Production build | `npm run build` then `npm start` |

No database is needed locally: without `DATABASE_URL` the server and tests use
embedded Postgres (PGlite). To run tests against a real Postgres set
`TEST_DATABASE_URL` - **this truncates every table**, so never point it at
production.

Before finishing a change, run `npm run typecheck` and `npm test`; both must pass.

## Rules that must not be broken

These are the assessment's core requirements. Keep them intact and covered by tests.

1. **Money is integers.** Amounts are `BIGINT` minor units (cents) in the
   database and plain integers in code. Never use `parseFloat`, `Number()` on
   a decimal string, or float arithmetic for money. Convert only through
   `parseAmount` / `formatMinor` in `server/src/money.ts`.
2. **Business rules live on the server.** The client only shapes input; the API
   re-validates everything. Never accept a balance, currency, transaction type
   or timestamp from the client.
3. **One SQL statement per money movement.** Deposit and withdraw in
   `services/accounts.ts` are a single `WITH moved AS (UPDATE ...) INSERT ...`
   statement. Do not split this into "read balance, then write" in application
   code - that reintroduces the overdraft race. The overdraft check
   (`balance >= $amount`) and the ownership check (`customer_id = $owner`)
   belong in that `WHERE` clause.
4. **Transactions are immutable.** A database trigger rejects `UPDATE`/`DELETE`
   on `transactions`. Do not remove it or work around it; corrections are new
   ledger rows.
5. **Keep the constraints.** `CHECK (balance >= 0)`, the currency check
   (`Dollar`, `Pound`, `Rupee` only - required by the brief), and `amount > 0`.
6. **Roles come from the signed token only.** Every `/manager/*` route needs
   `requireManager`; every customer route is scoped by the token's customer id.
   Another customer's account returns **404**, not 403.
7. **Errors are explicit.** Throw `AppError` with a code; responses keep the
   shape `{ "error": { "code", "message", "details?" } }`. Insufficient funds
   is `422 INSUFFICIENT_FUNDS`; the balance cap is `422 BALANCE_LIMIT`.
8. **Customer delete is a soft delete** (`deleted_at`) so ledger rows survive.

Limits (keep server and client in sync): one transaction at most
1,000,000,000.00, balance at most 1,000,000,000,000.00, names 50 chars,
post code 12, search 50.

## Schema changes

`server/src/db/schema.ts` is an idempotent script run on first request, under
an advisory lock. Changes must stay idempotent (`IF NOT EXISTS`, guarded `DO`
blocks) because it runs against existing production data. There is no
migration tool.

## Deployment (Vercel + Neon)

- Vercel's Root Directory is `server`; `server/vercel.json` installs from the
  root and builds the client first.
- **`server/src/app.ts` must import `express` and `export default` the app.**
  Vercel detects the Express entry by that file name and shape; renaming it or
  exporting something else breaks the deployment with "Invalid export".
- On Vercel the app must not call `listen()`; `app.ts` only listens when
  `VERCEL` is not set.
- `index.html` is sent with `Cache-Control: no-store` (see `create-app.ts`).
  Keep that: Vercel's fixed file timestamps otherwise cause stale 304s and a
  blank page after deploys. Missing `/assets/*` files must return 404, not the
  HTML page.

## Secrets

`DATABASE_URL` and `JWT_SECRET` live only in Vercel's environment settings (and
a local, git-ignored `.env`). Never commit them or put them in docs, tests or
code. `.env.example` holds placeholders only.

## Style

- TypeScript strict; ESM imports use the `.js` extension (`./money.js`).
- Validate request input with Zod in `validation.ts`; keep SQL parameterised.
- Add or update tests in `server/test` with every behaviour change -
  especially anything touching money, auth or concurrency.
- Keep the client minimal: no state library or router; it renders what the API returns.
