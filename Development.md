# Development

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Frontend   │────▶│   Backend    │────▶│  TS Server      │
│  React SPA   │     │  Express API │     │  WebQuery HTTP  │
│  nginx :80   │     │  Node :3001  │     │  SSH (events)   │
└──────────────┘     └──────┬───────┘     └─────────────────┘
                            │
                     ┌──────┴───────┐
                     │   SQLite     │
                     │   (Prisma)   │
                     └──────────────┘
                            │
                     ┌──────┴───────┐
                     │   Sidecar    │
                     │  Go/Pion     │
                     │  WebRTC :9800│
                     └──────────────┘

Public:  /widget/:token  ──▶  SVG / PNG / JSON (no auth)
```

Four packages in a pnpm monorepo:

| Package | Description |
|---------|-------------|
| `@ts6/common` | Shared types, constants, utilities |
| `@ts6/backend` | Express API, WebQuery client, bot engine, voice bots, widgets |
| `@ts6/frontend` | React SPA with Vite, TailwindCSS, shadcn/ui |
| `sidecar` | Go WebRTC media relay (Pion) for video streaming |

**The backend proxies every TeamSpeak API call.** The frontend never has direct access to API keys or server credentials — they are stored encrypted and never sent to the browser, which is also why credential fields in the UI appear blank when editing.

## Tech stack

**Frontend** — React 19, Vite, TailwindCSS, shadcn/ui, TanStack Query + Table, React Flow, Recharts, Zustand

**Backend** — Node.js, Express, Prisma (SQLite), JWT authentication, WebQuery HTTP client, SSH event listener

**Voice/audio** — a custom TS3 voice protocol client over UDP, Opus encoding, FFmpeg, yt-dlp

**Video streaming** — Go sidecar using Pion WebRTC v4, with RTCP Sender Reports for A/V sync

## Running it locally

Requires Node.js 24+ and pnpm 9+.

```bash
pnpm install
pnpm dev
```

That starts backend and frontend in parallel — backend on `:3001`, frontend on `:5173` via the Vite dev server.

## Database

Prisma with SQLite. On first run:

```bash
cd packages/backend
npx prisma db push
```

The Docker images do this automatically on startup, so it is only needed when running directly from source.

## How changes are documented

Every user-visible change is recorded in the [Changelog](https://github.com/DomeNinchen/ts6forkmanager/blob/main/CHANGELOG.md), in the order it shipped, usually including the reasoning behind it and anything that was ruled out along the way. It is the best starting point for understanding *why* something is built the way it is — several entries document TeamSpeak server behaviour that is either undocumented or documented incorrectly elsewhere.

Backend, frontend and sidecar each carry their own independent version number, bumped whenever that component changes.

***
v0.3, last edited 17.09.2026
