# Fishy Trainer 🐟 — Vercel deployment

Static site, no build step needed. `index.html` is the whole game.

## Deploy (easiest: Vercel CLI)
1. Install: `npm i -g vercel`
2. In this folder run: `vercel` (log in, accept defaults) → then `vercel --prod`

## Or via GitHub
1. Push this folder to a GitHub repo
2. vercel.com → Add New… → Project → import the repo
3. Framework preset: "Other", no build command, output dir: leave empty → Deploy

## Custom domain
Project → Settings → Domains → add your domain.
- Apex domain (example.com): A record → 76.76.21.21
- Subdomain (quiz.example.com): CNAME → cname.vercel-dns.com
Vercel shows the exact records to set at your DNS provider.

## Note
Mistake pools are stored in the browser (localStorage) per domain —
progress from the local file won't carry over, and each device/browser
keeps its own pools.
