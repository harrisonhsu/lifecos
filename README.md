# Annuity / IQ — US Life Annuity & CLO Dashboard

Interactive dashboard covering US Life annuity products, 2025 market share, CLO holdings, and NAIC RBC impact analysis. Single-file static app — zero build step.

## What's inside

**6 tabs:**
- **Products** — annuity product comparison matrix (Legacy VA, RILA, FA, FIA)
- **Market share** — sortable, searchable 2025 sales table with category filters
- **Companies** — filterable card grid with coverage tags
- **CLO holdings** — life insurer BSL and private credit CLO exposure (Barclays · YE25)
- **RBC impact** — NAIC proposal scenarios with pro-forma RBC ratios per company
- **Insights** — narrative themes with supporting charts

**Interactivity:**
- Click any company row or card → side drawer with full annuity + CLO + RBC profile
- Sort, filter, search across every table
- Three RBC scenarios (rating-based, realistic, punitive)
- BSL ↔ private credit toggle
- Light / dark theme

## Data sources

- Annuity sales & product profiles: **Jefferies** (April 2026)
- CLO holdings & RBC scenarios: **Barclays** (March 2026)

## Deploy to Vercel

### Easiest path — Vercel CLI

```bash
npm i -g vercel
cd path/to/this/folder
vercel
```

Press enter through the prompts (defaults work). You'll get a live URL in ~20 seconds.

### Push updates later

```bash
vercel --prod
```

### Alternative — GitHub + Vercel

1. Push this folder to a new GitHub repo
2. Visit [vercel.com/new](https://vercel.com/new) → Import Git Repository → pick the repo
3. Click Deploy

## Local preview

```bash
python3 -m http.server 8000
# http://localhost:8000
```

Or just open `index.html` directly in a browser.

## Stack

Vanilla HTML/CSS/JS. Chart.js via CDN. Geist + Geist Mono fonts via Google Fonts. No build step, no npm install, no dependencies to manage.
