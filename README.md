# LearnHub on Vercel

1. `npx vercel --prod` in this folder (or push to GitHub and import in Vercel).
2. Add env var `AI_GATEWAY_API_KEY` (Vercel AI Gateway key); optional `AI_MODEL`.
3. Add domain `learn.ravikkharwar.in` in Project Settings > Domains and create the DNS record Vercel shows.

Without the key the site still works; the AI Guide falls back to its built-in offline guide.
