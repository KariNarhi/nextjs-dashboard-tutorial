# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Invoice dashboard built along the [Next.js App Router Course](https://nextjs.org/learn). Next.js 14.0.2 (App Router), React 18.2, next-auth 5.0.0-beta.4, `@vercel/postgres`, Tailwind 3, Zod. Check APIs against these versions, not current releases (for example, forms use `useFormState` from `react-dom`).

## Commands

Node 18 (`.nvmrc`), npm.

```bash
npm install
npm run dev             # dev server
npm run build           # production build
npm start               # serve the build
npm run lint            # next lint (next/core-web-vitals)
npm run prettier        # format everything in place
npm run prettier:check
npm run seed            # create and fill the database tables
```

There is no test framework or test script.

## Environment

The app needs a Postgres database reachable by `@vercel/postgres` (`POSTGRES_URL` and related variables) and `AUTH_SECRET` for next-auth. `npm run seed` loads variables through `dotenv/config`, which reads `.env` only, not `.env.local`.

## Architecture

### Data flow

- Reads: async Server Components call functions in `app/lib/data.ts`, which run raw SQL through the `sql` tagged template. There is no ORM, so row types in `app/lib/definitions.ts` are maintained by hand.
- Writes: Server Actions in `app/lib/actions.ts` validate `FormData` with Zod, run SQL, then call `revalidatePath` and `redirect`. Keep `redirect` outside `try/catch`, because it works by throwing.
- Forms: client components use `useFormState` with the `State` type (field errors plus message). Record IDs are passed with `action.bind(null, id)`.
- Caching: most fetch functions call `noStore()` to opt out of static rendering.
- `fetchRevenue` has a deliberate 3 second delay to demonstrate streaming.

### Rendering and URL state

- Slow sections are wrapped in `<Suspense>` with fallbacks from `app/ui/skeletons.tsx`. The `app/dashboard/(overview)` route group limits `loading.tsx` to the dashboard home page.
- Invoice search and pagination state lives in the `query` and `page` URL search params. Client components update the URL and the server page reads `searchParams`. The table's `Suspense` is keyed on both values so the skeleton shows again.
- The `WHERE` clause is duplicated in `fetchFilteredInvoices` and `fetchInvoicesPages`. Change both together.

### Authentication

- `auth.config.ts` holds the edge-safe config, including the `authorized` callback: `/dashboard/*` requires login, and logged-in users on other matched routes are redirected to `/dashboard`.
- `middleware.ts` uses only that config. `auth.ts` adds the Credentials provider with `bcrypt` and database access, which must stay out of the middleware bundle.
- Server Actions in `actions.ts` do not check the session themselves.

## Conventions and pitfalls

- Money is stored as integer cents. Actions multiply form input by 100, `formatCurrency` and `fetchInvoiceById` divide by 100. The multiplication is not rounded, so some decimal amounts can produce a non-integer value that the `INT` column rejects.
- `scripts/seed.js` is not idempotent for invoices: they are inserted without an `id`, so every run adds duplicates.
- `app/dashboard/customers/page.tsx` is still a placeholder, although `fetchFilteredCustomers` and `app/ui/customers/table.tsx` already exist.
- Import with the `@/` alias, which maps to the repository root.
