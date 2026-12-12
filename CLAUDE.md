# Project guide

Executing a plan from `plans/`? First read and follow `PLAN-EXECUTION-PROTOCOL.md`. Its rules override the plan's own protocol.

## Project

Invoice dashboard from the Next.js App Router Course. Next.js 16 (App Router), React 19, next-auth 5.0.0-beta.32, `@neondatabase/serverless`, Tailwind 4, Zod 4. Tailwind has no JS config: theme and plugins are in `app/ui/global.css`.

## Commands

Node 24 (`.nvmrc`), npm.

- `npm run dev`: dev server
- `npm run build` / `npm start`: build / serve
- `npm run lint`: eslint (next/core-web-vitals)
- `npm run prettier` / `npm run prettier:check`: format / check
- `npm run seed`: create and fill DB tables

No test framework or test script.

## Environment

Needs `POSTGRES_URL` (Neon Postgres) and `AUTH_SECRET` (next-auth). `npm run seed` runs through `dotenvx run`, which reads `.env` only, not `.env.local`.

## Architecture

Data flow:

- Reads: async Server Components call `app/lib/data.ts`, which runs raw SQL via the `sql` tag from `app/lib/db.ts` (returns row array). No ORM: row types in `app/lib/definitions.ts` are hand-written.
- Writes: Server Actions in `app/lib/actions.ts` validate `FormData` with Zod, run SQL, then `revalidatePath` and `redirect`. Keep `redirect` outside `try/catch` (it throws).
- Forms: client components use `useActionState` with the `State` type (field errors + message). IDs passed via `action.bind(null, id)`.
- Caching: most fetch functions call `await connection()` to opt out of static rendering.
- `fetchRevenue` has a deliberate 3 s delay (streaming demo).

Rendering and URL state:

- Slow sections: `<Suspense>` with fallbacks from `app/ui/skeletons.tsx`. Route group `app/dashboard/(overview)` limits `loading.tsx` to the dashboard home.
- Invoice search and pagination live in URL params `query` and `page`. Client components update the URL, the server page reads `searchParams`. The table's `Suspense` is keyed on both so the skeleton reappears.
- The `WHERE` clause is duplicated in `fetchFilteredInvoices` and `fetchInvoicesPages`. Change both together.

Auth:

- `auth.config.ts`: edge-safe config with the `authorized` callback. `/dashboard/*` needs login. Logged-in users on other matched routes go to `/dashboard`.
- `proxy.ts` (formerly middleware) uses only that config.
- `auth.ts` adds the Credentials provider with `bcrypt` and DB access. Keep it out of the proxy bundle.
- Server Actions do not check the session.

## Pitfalls

- Money is integer cents. Actions multiply form input by 100. `formatCurrency` and `fetchInvoiceById` divide by 100. The multiplication is not rounded, so some decimals give a non-integer that the `INT` column rejects.
- `scripts/seed.ts` is not idempotent for invoices: inserted without `id`, so each run adds duplicates.
- `app/dashboard/customers/page.tsx` is a placeholder. `fetchFilteredCustomers` and `app/ui/customers/table.tsx` already exist.
- Import with the `@/` alias (repo root).
