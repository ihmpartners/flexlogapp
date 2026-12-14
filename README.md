# Flex Log app

The phone app for Flex Log: an offline PWA for logging delivery shifts (parcels, pay, mileage and fuel).

This repo holds the app only. Accounts, billing, cloud sync and the database are in the API repo, **[flextrack](https://github.com/ihmpartners/flextrack)**.

## Setup

You need Node.js 18+ and a free Cloudflare account. Deploy the API from flextrack first, so you know its address.

1. In `public/config.js`, set `window.FLEXLOG_API` to the API Worker's address, for example `https://flex-log.yourname.workers.dev`.
2. Install and deploy:

```bash
npm install
npx wrangler login
npm run deploy -- "First release"
```

3. Copy the app's address (for example `https://flexlogapp.yourname.workers.dev`) into `APP_ORIGIN` in flextrack's `wrangler.toml`, and redeploy the API. The API only accepts requests from that address, and sends Stripe checkout back to it.

## Releasing new code

```bash
npm run deploy -- "What changed, shown in the update bar"
npm run deploy -- --minor "Bigger change"
```

Each deploy bumps `VERSION` in `public/sw.js`, so open apps show an "Update available" bar with your note.

## Running it locally

Run the API with `npm run dev` in flextrack (port 8787). Then set `window.FLEXLOG_API` to `http://localhost:8787`, set flextrack's `APP_ORIGIN` to `http://localhost:8788`, and run `npm run dev` here.

## Code map

| Piece | Where |
|---|---|
| App, local storage, sync, account screen | `public/app.js`, `public/index.html` |
| API address | `public/config.js` |
| Offline caching and update detection | `public/sw.js` |
| Version bump on release | `scripts/release.mjs` |
