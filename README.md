# SmartShop

A shopping list that works with no signal, then syncs when you're back online.

## What it does

Add items by typing or by voice. Your lists save on the device first, so the app never waits on the network. Sign in and a sync queue sends changes up with retry and conflict detection. Sign out and your local lists stay put.

## How it's built

| Part | Choice |
|---|---|
| App | React, Vite, TypeScript, installable as a PWA |
| Storage | IndexedDB on the device, with an outgoing change queue |
| Accounts and sync | Supabase free tier, owner-only row level security on every table |
| Android | Capacitor, with a GitHub Actions workflow for a debug APK |

## Run it

```bash
npm install
cp .env.example .env.local   # optional: Supabase URL and anon key for accounts
npm run dev
```

Every build run is logged in `docs/BUILD_HISTORY.md` with its version, tests and known limits. Status: development preview, version 0.4.0.

Built by [Simeon Fabowale-Makinde](https://simeonfab.com).
