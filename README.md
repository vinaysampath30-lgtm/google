<div align="center">
# Pixel Christmas Apocalypse
 
**THE LAST CHRISTMAS BEFORE THE GLITCH.**
 
A dark, editorial, glitch-styled single-page showcase for a 2026 holiday campaign — a "corrupted" digital Christmas told through a knitted-sweater collection, a greeting card, and the AI + Photoshop workflow behind it.
 
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-11-2596BE?logo=trpc&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
 
[Overview](#overview) · [Demo](#demo-video) · [Sections](#page-sections) · [Quick Start](#quick-start) · [Assets](#replacing-the-placeholder-artwork) · [Architecture](#architecture) · [Testing](#testing) · [Deploy](#docker)
 
</div>
---
 
## Overview
 
Pixel Christmas Apocalypse is a one-page campaign site with a cinematic, magazine-style layout: Playfair Display headlines, DM Mono labels, a near-black canvas (`#080808`) with crimson, emerald and electric-blue accents, film grain, scanlines and drifting "pixel dust".
 
The visible product is a **static-feeling React front end** (one route, `/`). It sits on a **full-stack starter** (Express + tRPC + Drizzle/MySQL + OAuth session handling) that is wired up but not yet used by the page itself — it is ready if you want to add accounts, uploads or a database later.
 
> **Design principle:** let the artwork be the hero. Every image has a clearly labelled, editable slot, so nothing placeholder is passed off as final project imagery.
 
## Demo video
 
[![Watch the Pixel Christmas Apocalypse video](docs/demo-thumbnail.jpg)](docs/pixel-christmas-apocalypse.mp4)
 
*Click the image to play the 2 min 50 s film (1920×1080, H.264, ~25 MB) — `docs/pixel-christmas-apocalypse.mp4`.*
 
> **Tip for GitHub:** relative `.mp4` links open the file rather than playing inline. To get an inline player, drag the video into the README editor on github.com and paste the `user-attachments` URL it generates on its own line.
 
## What it demonstrates
 
| Area | Implementation |
|---|---|
| Editorial visual language | Playfair Display / DM Sans / DM Mono, CSS custom-property palette, outlined hero type, glitch titles |
| Atmosphere | Film-grain overlay, animated scan line over a blueprint grid, floating `PixelDust` particles, glowing pixel trees |
| CSS-drawn artwork | `SweaterArtwork` renders four sweater variants (`tree`, `santa`, `snow`, `sleeves`) entirely from DOM + CSS — no image files needed |
| Gallery | Four-item collection rail with hover zoom, full-screen modal, prev/next arrows and wrap-around navigation |
| Asset slots | `AssetSlot` and per-item `assetPath` expose the exact file path each real image should be dropped at |
| Process timeline | Five-step "Behind the Pixels" story with a screenshot slot per step |
| Interface sound | Optional, off by default — Web Audio oscillator clicks/selects plus a seven-note holiday motif; no audio files |
| Motion & access | `IntersectionObserver` scroll reveals, custom cursor ring, `prefers-reduced-motion` support, `aria-*` labels, 44 px touch targets on mobile |
| Responsive design | Breakpoints at 900 px and 680 px, collapsible mobile menu, safe-area insets |
| Platform plumbing | tRPC API, cookie sessions (JWT via `jose`), OAuth callback, S3-compatible storage helpers, health endpoint |
 
## Page sections
 
| # | Section | Anchor | What's in it |
|---|---|---|---|
| — | Hero | `#top` | "THE LAST CHRISTMAS BEFORE THE GLITCH.", CTAs, scroll cue, sweater artwork |
| 01 | The Story | `#story` | "When Christmas meets the digital apocalypse." with a pixel-tree stage |
| 02 | The Collection | `#collection` | Four sweater fragments — *Pixel Tree*, *Glitched Santa*, *Digital Snowstorm*, *Chaos Sleeves* |
| 03 | The Human Survivor | — | "The Last Survivor." portrait slot |
| 04 | The Final Greeting Card | `#card` | "Reboot your holiday spirit." card preview with full-artwork modal |
| 05 | Behind the Pixels | `#process` | Idea → Nano Banana → Refinement → Photoshop → Final Creation |
| 06 | The Technology | — | Google Nano Banana and Adobe Photoshop cards |
| — | Final CTA | — | "Christmas has glitched. Your imagination hasn't." |
 
## Quick start
 
**Requirements:** Node.js 22 and pnpm 10.18 (the repo pins `pnpm@10.18.0`).
 
```bash
pnpm install
pnpm dev            # http://localhost:3000  (honors PORT)
```
 
| Command | Purpose |
|---|---|
| `pnpm dev` | Express + Vite dev server with hot reload |
| `pnpm dev:static` | Vite only (front end, no API), strict port |
| `pnpm build` | Build client to `dist/public/` and bundle server to `dist/index.js` |
| `pnpm build:static` | Build the client only |
| `pnpm start` | Run the production build |
| `pnpm check` | TypeScript type-check |
| `pnpm test` | Run Vitest |
| `pnpm format` | Prettier |
| `pnpm db:push` | Generate and apply new Drizzle migrations |
| `pnpm db:migrate` | Apply checked-in migrations |
 
The landing page itself needs **no database and no environment variables**. Those are only needed if you use the auth/storage features.
 
## Replacing the placeholder artwork
 
The zip ships **without** image files; the page renders CSS-drawn stand-ins and shows the target path on each slot. Create `client/public/assets/` and add your final images using these names:
 
| Slot | Path |
|---|---|
| Hero / Pixel Tree sweater | `/assets/sweater-front.webp` |
| Glitched Santa close-up | `/assets/sweater-santa-closeup.webp` |
| Digital Snowstorm texture | `/assets/sweater-texture.webp` |
| Chaos Sleeves | `/assets/sweater-sleeves.webp` |
| The Last Survivor portrait | `/assets/last-survivor.webp` |
| Process step 1–5 | `/assets/process-01-idea.webp`, `process-02-nano-banana.webp`, `process-03-refinement.webp`, `process-04-photoshop.webp`, `process-05-final.webp` |
 
> The paths are defined in `client/src/pages/Home.tsx` (`galleryItems`, the process array and the `AssetSlot` for the portrait). The components currently draw the placeholder; swap them to `<img src=…>` when your files are in place.
 
## Core design numbers
 
| Contract | Value |
|---|---|
| Route count | 2 (`/` and `/404`) |
| Gallery items | 4 |
| Process steps | 5 |
| Page sections | 8 (hero, 6 content sections, final CTA) |
| Palette | ink `#080808` · paper `#f4f1ea` · crimson `#d71938` · emerald `#087a48` · blue `#39bfff` · silver `#c7c7c7` |
| Fonts | Playfair Display · DM Sans · DM Mono (Google Fonts) |
| Responsive breakpoints | 900 px, 680 px |
| Default port | `3000` |
| Request body limit | 50 MB |
| Prebuilt UI primitives | 53 shadcn/Radix components in `client/src/components/ui/` |
 
## Architecture
 
```mermaid
flowchart LR
  B[Browser] --> V[Vite + React 19]
  V --> H[Home.tsx<br/>single page]
  V --> T[tRPC client]
  T -->|/api/trpc| E[Express server]
  E --> R[appRouter<br/>system · auth]
  E --> O[OAuth callback]
  E --> S[Static files<br/>dist/public]
  R --> D[(MySQL via Drizzle)]
  E --> ST[S3-compatible storage helpers]
```
 
```
client/
  index.html            SEO + OpenGraph meta, theme-color
  src/
    pages/Home.tsx      the whole campaign page (all sections, gallery modal, sound)
    index.css           design tokens, layout, animations, responsive + reduced-motion rules
    components/ui/      shadcn/Radix primitives (mostly unused by Home)
    contexts/           ThemeProvider (dark by default)
    lib/trpc.ts         typed tRPC client
  public/manus-routes.json   route manifest served for the platform
server/
  _core/                Express bootstrap, tRPC, OAuth, cookies, env, Vite dev middleware, LLM/image/voice/map helpers
  routers.ts            appRouter: system.* and auth.me / auth.logout
  db.ts, storage.ts     user persistence and S3 storage helpers
drizzle/                schema (users table) + migrations
shared/                 constants and error types shared by client and server
```
 
**API surface:** `GET /api/health`, `GET /api/platform/config.js` (public runtime config only), OAuth callback under `/api/oauth/`, and tRPC at `/api/trpc` (`system.health`, `system.notifyOwner` for admins, `auth.me`, `auth.logout`).
 
**Security notes:** only a named whitelist of values reaches the browser (`publicConfig.ts`); the Vite dev server denies dotfiles, certificates and debug logs; secrets stay server-side.
 
## Configuration
 
Only needed for the auth, storage and AI helpers; all are read at use time.
 
| Variable | Purpose |
|---|---|
| `PORT` | Server port (default 3000) |
| `DATABASE_URL` | MySQL connection string for Drizzle |
| `MANUS_PROJECT_ID`, `MANUS_JWT_SECRET` | App identity and session signing |
| `MANUS_OAUTH_API_URL`, `MANUS_OAUTH_PORTAL_URL` | Login flow |
| `MANUS_API_URL`, `MANUS_API_KEY`, `MANUS_API_BROWSER_KEY` | Platform services (storage, LLM, etc.) |
| `OWNER_OPEN_ID` | Optional owner hint for admin role |
 
## Testing
 
```bash
pnpm test    # vitest run
pnpm check   # tsc --noEmit
```
 
Two suites live in `server/`: `auth.logout.test.ts` (session cookie is cleared) and `platform.test.ts` (public-config whitelist, storage helpers and signed URLs, secure cookies, session binding and max-age).
 
## Docker
 
```bash
docker build -t pixelxmas .
docker run -p 3000:3000 pixelxmas
```
 
The image uses `node:22-bookworm-slim`, installs with a frozen lockfile, runs `pnpm build`, and starts `node dist/index.js` on port 3000.
 
## Tech stack
 
React 19 · TypeScript 5.9 · Vite 7 · Tailwind CSS 4 · wouter · lucide-react · Radix UI · TanStack Query · tRPC 11 · Express 4 · Drizzle ORM + MySQL · jose · Zod · Vitest · pnpm
 
## Credits
 
Created with Google Nano Banana (image generation and refinement) and Adobe Photoshop (selections, masks, layers, typography). Built on the Manus `web-db-user` starter template.
 
## License
 
MIT
 
