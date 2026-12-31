# Ledra

SvelteKit 2 + PostgreSQL workspace prototype for Indian Chartered Accountants to draft responses to Income Tax and GST notices, collect early-access waitlist signups, and preview workflow automation.

## Implemented vs. Prototype Scope

- **Working Notice Reply Drafter (`/draft-reply` -> `POST /api/draft-reply`):** Validates notice categories (`Section 143(1)`, `Section 148`, `GST ASMT-10`, `Section 139(9)`, custom) and calls NVIDIA NIM (`google/gemma-2-2b-it` via `NVIDIA_API_KEY`) to return structured JSON summaries, citation confidence tags, and a draft letter for human review.
- **Database & Auth (`src/lib/server/db`, `src/lib/server/auth.ts`):** Drizzle ORM PostgreSQL schema and Better Auth configuration powering `/join-waitlist` (`POST /api/waitlist`) with duplicate-email handling. (`/demo/better-auth` remains from the initial SvelteKit scaffold.)
- **Landing & Preview Modules (`src/lib/components/landing/`):** Static/interactive UI mockups illustrating GST filing, TDS, and Form 3CD workflows not yet backed by live filing endpoints.

## Running Locally

Requires Node.js and Docker (or a local PostgreSQL instance).

```bash
git clone https://github.com/shivaaa-git/ledraa.git
cd ledraa
npm install

cp .env.example .env
# Populate DATABASE_URL, BETTER_AUTH_SECRET, and NVIDIA_API_KEY

npm run db:start   # PostgreSQL via compose.yaml
npm run db:push    # Push Drizzle schema
npm run dev        # http://localhost:5173
```

## Verification Scripts

```bash
npm run check      # svelte-kit sync && svelte-check
npm run lint       # prettier --check . && eslint .
npm run build      # Vite production build
```

Built with [Adi](https://github.com/Adiiii-i). Distributed under the [MIT License](LICENSE).
