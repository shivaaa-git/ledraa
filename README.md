# Ledra

Accounting and Indian tax/GST notice drafting workspace built with SvelteKit, Drizzle ORM, Better Auth, and PostgreSQL.

## Features

- **Tax & GST Notice Reply Drafter (`/draft-reply`):**
  - Supports **Section 143(1) Intimation**, **Section 148 Reassessment**, **GST ASMT-10**, **Section 139(9) Defective Return**, and custom notices.
  - Generates citation-backed draft replies via NVIDIA NIM (`google/gemma-2-2b-it`).
- **Workspace UI:**
  - Built with **Svelte 5 / SvelteKit**, Tailwind CSS v4, Three.js backgrounds, and interactive document previews.
- **Auth & Persistence:**
  - **PostgreSQL + Drizzle ORM** schema management with **Better Auth** sessions and waitlist onboarding (`/join-waitlist`).

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend & SSR** | SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS v4 |
| **Database & ORM** | PostgreSQL, Drizzle ORM, `drizzle-kit` |
| **Authentication** | Better Auth |
| **Drafting API** | NVIDIA NIM API (`google/gemma-2-2b-it`) |
| **Visuals** | Three.js, tsParticles, GLSL Shaders |

## Local Setup

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/shivaaa-git/ledraa.git
cd ledraa
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```
Fill in `DATABASE_URL`, `BETTER_AUTH_SECRET`, and `NVIDIA_API_KEY` inside `.env`.

### 3. Start Database & Push Schema
```bash
npm run db:start
npm run db:push
```

### 4. Run Development Server
```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

## Scripts

- `npm run check`: Run `svelte-kit sync` and `svelte-check` type validation
- `npm run lint`: Run Prettier and ESLint checks
- `npm run build`: Build production bundle

## License

MIT License. See [LICENSE](LICENSE).

## Contributors

- [Shiva Kumar](https://github.com/shivaaa-git)
- [Adi](https://github.com/Adiiii-i)
