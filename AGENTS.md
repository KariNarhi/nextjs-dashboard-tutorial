# AGENTS.md

## Plan Execution Protocol (`.opencode/plans/*.md`)

When told to execute a plan file from `.opencode/plans/`, follow these rules exactly. If the plan's own Execution Protocol section differs, these rules win.

1. **One step at a time:** Find the first heading that starts with `## [ ] Step`. Ignore steps marked `[x]` and all later steps until the current step passes.
2. **No exploration:** Read only the plan file and the current step's Target File. Every path, import and code block you need is in the step. Do not search the codebase.
3. **Single-file scope:** Edit only the current step's Target File, plus the plan file for state tracking. A step with `Type: Command` and `Target File: none` runs its one command and edits no file.
4. **Exact edits:** Apply FIND / REPLACE blocks verbatim. If a FIND text is not in the Target File, do not guess: go to rule 6, circuit breaker.
5. **Verification:** After the edit or command, run the step's Verification Command exactly. Compare the result with its Expected Result.
6. **State tracking and loop:**
   - **Pass:** In the plan file, replace `## [ ] Step N:` with `## [x] Step N:`. Delete any `**BLOCKED:**` note under that step. Continue with the next `## [ ] Step`.
   - **Fail:** Fix only the Target File and run the Verification Command again, at most 2 times.
   - **Circuit breaker:** If it still fails, stop immediately and do not start the next step. Under the failed step in the plan file, add `**BLOCKED:** <one-line summary>`, followed by at most 20 lines of command output. Then ask the user for help.
   - **Resume:** When the user says to continue, retry the first `## [ ] Step` from rule 1, including a blocked step.
7. **Completion:** When no `## [ ] Step` heading remains, reply "Plan complete", list the completed work in at most 3 bullet points, and stop.

## Repository Context

### Project Overview

Next.js App Router Course Starter template.

### Key Commands

- `npm run dev`: Start development server.
- `npm run build`: Production build.
- `npm run start`: Production server.
- `npm run lint`: Linting.
- `npm run prettier`: Format code.
- `npm run seed`: Seed database using `@neondatabase/serverless`.

### Data Seeding

- **Command:** `npm run seed`
- **Mechanism:** `node -r dotenv/config ./scripts/seed.ts`
- **Database:** Neon Postgres (`@neondatabase/serverless`).
- **Seeded Schema:**
  - `users`: `id` (UUID), `name` (VARCHAR), `email` (TEXT, unique), `password` (TEXT, bcrypt hashed).
  - `customers`: `id` (UUID), `name` (VARCHAR), `email` (VARCHAR), `image_url` (VARCHAR).
  - `invoices`: `customer_id` (UUID), `amount` (INT), `status` ('pending'|'paid'), `date` (DATE).
  - `revenue`: `month` (VARCHAR), `revenue` (INT).

### Critical Files

- `app/lib/placeholder-data.ts`: Source data for seeding.
- `scripts/seed.ts`: Database seeding logic.
- `auth.ts` / `auth.config.ts`: NextAuth configuration.
- `proxy.ts`: Next.js proxy (formerly middleware) for routing/auth.
- `package.json`: Contains project dependencies and scripts.

### Tech Stack

- **Framework:** Next.js (App Router).
- **Auth:** NextAuth.
- **Database:** Neon Postgres.
- **Styling:** Tailwind CSS, PostCSS.
- **Runtime:** Node.js (>= 22.18.0).
