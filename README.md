# ✨ Ledra — The Agent-Native Accounting & Tax Notice Workspace

**Ledra** (`ledraa`) is an AI-powered workspace designed for Indian Chartered Accountants and tax professionals to analyze tax notices, draft structured replies with statutory citations, and manage client workflows in one modern interface.

---

## ✨ Features

- **AI Tax & GST Notice Reply Drafter (`/draft-reply`):**
  - Supports **Section 143(1) Intimation**, **Section 148 Reassessment**, **GST ASMT-10**, **Section 139(9) Defective Return**, and custom notices.
  - Generates structured, citation-backed drafts using NVIDIA NIM (`google/gemma-2-2b-it`) with statutory guardrails.
- **Interactive Workspace UI:**
  - Built with **Svelte 5 / SvelteKit**, Tailwind CSS v4, custom Three.js / shader hero backgrounds, and interactive document previews.
- **Auth, Waitlist & Persistence:**
  - **PostgreSQL + Drizzle ORM** schema management alongside **Better Auth** session authentication and waitlist onboarding (`/join-waitlist`).

---

## 🧩 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend & SSR** | SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS v4 |
| **Database & ORM** | PostgreSQL, Drizzle ORM, `drizzle-kit` |
| **Authentication** | Better Auth |
| **AI Drafting** | NVIDIA NIM API (`google/gemma-2-2b-it`) |
| **Visuals** | Three.js, tsParticles, Custom GLSL Shaders |

---

## 🚀 Local Setup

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

### 3. Start PostgreSQL & Push Schema
```bash
npm run db:start
npm run db:push
```

### 4. Run Development Server
```bash
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## 🧪 Scripts

- `npm run check` — Run `svelte-kit sync` & `svelte-check` type validation
- `npm run lint` — Run Prettier & ESLint checks
- `npm run build` — Build production bundle

---

## 👤 Author

Built by **Shiva** ([shivaaa-git](https://github.com/shivaaa-git)).
