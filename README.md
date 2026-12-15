# ClauseWise AI

Complex Documents. Clear Decisions. A Next.js app that explains bills, contracts and agreements in plain language.

## Run locally

```bash
pnpm install
vercel env pull   # or set AI_GATEWAY_API_KEY in .env.local
pnpm dev
```

Open http://localhost:3000

## Deploy

Import this repository in Vercel. The AI call uses the Vercel AI Gateway (`google/gemini-3.5-flash`).
