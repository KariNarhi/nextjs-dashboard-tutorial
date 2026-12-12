# Acme Invoice Dashboard

Invoice dashboard built while following the [Next.js App Router Course](https://nextjs.org/learn).

## Features

- Email and password login; `/dashboard` pages require it
- Overview with total cards, a 12-month revenue chart and the five latest invoices
- Invoice list with search and pagination, both kept in the URL
- Create, edit and delete invoices, with form validation on create and edit
- Loading skeletons while data streams in

Limitations:

- The Customers page is a placeholder
- The revenue chart has a deliberate 3 second delay to demonstrate streaming
- The invoice Server Actions do not check the session themselves

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router)
- [React](https://react.dev) 19
- [TypeScript](https://www.typescriptlang.org) 6
- [Tailwind CSS](https://tailwindcss.com) 4
- [Auth.js (next-auth)](https://authjs.dev) 5 beta
- [Neon Postgres](https://neon.com) via `@neondatabase/serverless`
- [Zod](https://zod.dev) 4

## Getting started

Requirements: Node.js 22.18 or newer (`.nvmrc` selects 24), npm and a Neon Postgres database.

```sh
npm install
cp .env.example .env
```

Fill in `.env` (see [Environment variables](#environment-variables)), then create the tables, add the sample data and start the dev server:

```sh
npm run seed
npm run dev
```

Open <http://localhost:3000> and log in with the sample user `user@nextmail.com` / `123456`.

> Run `npm run seed` only once. Each further run adds duplicate invoices.

## Scripts

| Script                   | Description                                    |
| ------------------------ | ---------------------------------------------- |
| `npm run dev`            | Start the development server                   |
| `npm run build`          | Create a production build                      |
| `npm start`              | Serve the production build                     |
| `npm run lint`           | Run ESLint                                     |
| `npm run prettier`       | Format files with Prettier                     |
| `npm run prettier:check` | Check formatting                               |
| `npm run seed`           | Create the database tables and add sample data |

## Project structure

```
app/
  dashboard/         Overview, invoices and customers pages
  login/             Login page
  lib/
    actions.ts       Server Actions (writes and login)
    data.ts          SQL queries (reads)
    db.ts            Database client
    definitions.ts   Row types
  ui/                Components and global.css (Tailwind theme)
scripts/seed.ts      Database seeding
auth.config.ts       Route protection rules
auth.ts              Credentials login
proxy.ts             Applies the route protection
```

Server Components read through `app/lib/data.ts`. Forms write through Server Actions in `app/lib/actions.ts`.

## Environment variables

| Variable       | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| `POSTGRES_URL` | Neon Postgres connection string                             |
| `AUTH_SECRET`  | Secret for Auth.js. Generate with `openssl rand -base64 32` |

Put them in `.env`. `npm run seed` does not read `.env.local`.
