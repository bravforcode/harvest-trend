# Harvest Trend (รู้ทันราคา)

A mobile web app that tells Thai farmers whether to sell now, wait, or sell quickly, for their province and crop. It covers all 77 provinces and 25 major crops, including durian, rubber, cassava, rice, sugarcane and oil palm.

It won 1st Place for idea, prototype and pitching at the EEC-SDG Hackathon & Pitching 2026 (Track 5, Smart Agriculture and Food Security), where I led the team.

<p align="center">
  <img src="public/og-image.png" alt="Harvest Trend app preview" width="640">
</p>

## How a farmer uses it

1. Pick a province by search, by region, or with GPS.
2. Pick a crop. Crops grown widely in that province are shown first.
3. Read the advice: **sell now**, **wait**, or **sell soon**, with the reasons behind it, a confidence level, and a label showing where each number came from.

That takes two taps. Prices the app could not fetch are always marked as simulated data, never shown as real.

## The verdict engine

The advice comes from plain code, not a language model, so every step can be checked. It weighs four signals:

| Signal | Weight | Source |
| --- | --- | --- |
| Price momentum | 40% | Farm-gate prices from the Bank of Thailand, fetched by `/api/prices` |
| Seasonal supply | 25% | A production calendar for the 25 crops |
| Harvest timing | 20% | Harvest windows per province |
| Weather | 15% | Provincial weather data |

## Features

- **Price chart:** the last 26 weeks plus a 4-week projection.
- **Price map:** a heatmap by province and nearby prices.
- **Price alerts:** set a target price and get a Web Push notification when a daily cron job sees it reached.
- **LINE bot:** type something like "ราคา ระยอง ทุเรียน" (price, Rayong, durian) in the LINE official account and get a reply card. LINE Login syncs a watchlist across devices.
- **Cost calculator** for working out profit before selling.
- **Farmer price reports:** farmers can share the price they actually got. No GPS is stored.
- **Works offline** as a PWA, including inside the LINE and Facebook in-app browsers.
- **Thai and English**, adjustable text size, skip link, visible focus, reduced-motion support, 44px tap targets, and 4.5:1 contrast.

## Tech stack

React and TypeScript on Vite, Leaflet for maps, Supabase for watchlists and price reports, Vercel serverless functions in `api/`, and Vercel Blob storage.

| Endpoint | What it does |
| --- | --- |
| `GET /api/prices?province=&crop=` | Bank of Thailand prices, with simulated data clearly labelled |
| `POST /api/line-webhook` | Answers price questions in LINE |
| `GET /api/line-login` | LINE Login OAuth |
| `POST /api/push` | Sends a Web Push notification |
| `GET /api/push-check` | Daily cron that checks price targets |
| `POST /api/watch-sync` | Syncs the watchlist with Supabase |

The government open data portal (data.go.th) blocks Vercel's datacenter IPs, so `api/prices.js` retries and falls back to other sources.

## Run it locally

```bash
npm install
npm run dev
npm test     # five Node test suites: prices, LINE bot, UI contract, CKAN mirror, watchlist sync
npm run build
```

The app is local first. Every environment variable below is optional.

| Variable | Used by |
| --- | --- |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Client sync of watchlists and reports |
| `VITE_VAPID_PUBLIC_KEY` | The alert toggle in the client |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Serverless API only, never the client |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | `api/push.js` |
| `LINE_CHANNEL_SECRET`, `LINE_CHANNEL_ACCESS_TOKEN` | `api/line-webhook.js` |
| `LINE_LOGIN_CHANNEL_ID`, `LINE_LOGIN_CHANNEL_SECRET` | `api/line-login.js` |

Supabase row-level security is the main access control, so the service role key stays on the server.

Setup guides: [LINE Login](docs/LINE-LOGIN-SETUP.md), [Web Push](docs/PUSH-SETUP.md), [Supabase](docs/SUPABASE-SETUP.md). Generate VAPID keys with `node scripts/gen-vapid.mjs` and set the LINE rich menu with `scripts/set-rich-menu.mjs`.

## Deploy

```bash
vercel deploy --prod
```

`vercel.json` sets up the daily `/api/push-check` cron. Add secrets with `vercel env add <NAME> production`.

## Note

The app gives information to help a decision. It is not financial advice.

Third-party component notices are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

## License

No license has been chosen yet, so all rights are reserved. Ask before reusing the code.
