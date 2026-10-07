# Copilot instructions for BudgetProof

- **Stack:** Next.js 16 (App Router), TypeScript, Tailwind, Anthropic SDK (BYOK: the key is stored in the browser and sent to `/api/ask` and `/api/categorise/suggest`), optional Postgres (`POSTGRES_URL`), and password login (`APP_PASSWORD`, `AUTH_SECRET`). npm with `package-lock.json`.
- **Run:** `npm ci`, `npm run dev`, `npx eslint .`, `npm run build`. Python extraction scripts live in `scripts/` and read only from git-ignored `data/`.
- **Privacy is the hard rule:** this public repo must never contain real statements, transactions, account numbers, merchant references tied to the owner, or real people's names. Use obviously fictional examples (`ALEX`, `06 2000 12345678`). `data/` stays git-ignored.
- **When reviewing PRs:** flag any committed data file, any real-looking name or number in comments or tests, and any server-side logging of API keys.
