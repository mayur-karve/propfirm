# Prop Firm Wise

A Next.js site for comparing prop trading firms. The brand in the app is Prop Firm Wise, with the catalog, compare view, and marketing sections in this repository.

The homepage is a firm browser: announcement bar, category navigation, firm grid, features, community, and a newsletter block. Firm data lives in `src/data/firms.js`. A Google Sheet sync can refresh plans; setup notes are in `scripts/SHEET-SYNC-SETUP.md`.

## Features

- Firm catalog with search and asset filters
- Head-to-head compare page at `/compare-firms`
- Alternate demo layouts at `/demo` and `/demo-2`
- `GET /api/firms` with `search`, `asset`, `page`, and `per_page`
- `GET /api/firms/[slug]` for one firm
- `POST /api/sync-firms`, which accepts a sheet push when `SYNC_SECRET` is set

The site renders from the static catalog without that secret.

## Stack

- Next.js 16 (App Router) and React 19
- JavaScript
- Tailwind CSS 4
- Framer Motion and anime.js

## Getting started

Use Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Useful data scripts:

```bash
npm run validate:firms
npm run sync:firms
npm run data:firms
```
