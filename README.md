# AYMA OS

Smart-city operations dashboard: live energy, environmental sensor and network status for city nodes, with AI-validated alerts.

**Live demo:** https://aymaeg.vercel.app (admin login required)

## What it does

- Battery and PV input gauge with an hours-to-autonomy estimate
- Environmental readings from ESP32 nodes: temperature, gas, motion, sound, distance
- Network resilience view for the hybrid link (cellular booster, P2P Li-Fi, HF emergency link) with a failover simulation
- Alert validation through a Gemini-backed model, to cut false alarms
- CapEx overview per node
- Admin authentication with Firebase Auth

## Stack

Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Firebase (Firestore and Auth), Genkit with Gemini, Recharts, Leaflet.

## Run locally

```
npm install
npm run dev        # http://localhost:9002
```

You need your own Firebase project config in `.env.local` (Firebase console, project settings). No secrets are committed to this repo.

## Docs

`docs/blueprint.md` holds the product spec and the design guidelines.
