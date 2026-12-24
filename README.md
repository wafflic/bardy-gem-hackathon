# SESH (𓏞) & BARDY — Grand Egyptian Museum Companion

> **Special Prize Winner (Extreme Effort)** — Grand Egyptian Museum (GEM) Hackathon, 4th Edition (*"Your GEM, Your Way"*)  
> **Team:** `HACK 723` · **Live Demo:** [gem-hack-723.netlify.app](https://gem-hack-723.netlify.app) · **Replit Mirror:** [maak-gem.replit.app](https://maak-gem.replit.app)

---

## Why This Exists

The **Grand Egyptian Museum** houses **50,000+ artifacts** and over **7 hours** of recommended halls—behind thick granite walls that kill mobile signal. Most AI tour guides guess, hallucinate facts, and go silent offline.

Our contrarian bet: **we use math, not AI.**

- **0 hallucinations by design** — every fact is pre-verified from official GEM sources; the deterministic matching engine only selects *which* facts, for *which* visitor, in *which* order.
- **`<5ms` matching** across **24 visitor dimensions** (culture, career, hobbies, pace).
- **100% offline-first** — works in airplane mode inside granite halls, with **$0 cloud AI cost per visitor**.

---

## Key Features

- **24-Dimension Deterministic Matcher (`lib/artifactMatchingEngine.ts`, `lib/personalBridges.ts`)**  
  Personalizes the route and narrative bridges around each visitor's background (e.g., matching an architect directly to *Khufu's Boat*: 1,224 pieces of cedar, zero nails).
- **Photo-Hop Landmark Navigation & 3D Isometric Map (`components/PhotoHopNavigator.tsx`, `components/IsometricGemMap3D.tsx`)**  
  Real landmark photos instead of a lost blue dot, with UWB indoor-positioning adapter (`components/PrecisionUwbFinder.tsx`, `lib/hereAdapter.ts`) and 1-tap rerouting when kids get tired, hungry, or galleries get crowded.
- **Family Mode ("Eyes Up, Phones Down") (`components/FamilyCrewGameCard.tsx`, `lib/assignedKings.ts`)**  
  Assigns every family member their own king to hunt down, Eye-Spy riddles, and a final vote so groups stay engaged with each other instead of staring at screens.
- **7 Physical Replica Stations (`components/PhysicalStationCard.tsx`, `components/LimestonePolish.tsx`)**  
  Interactive tactile companions—including polishing virtual limestone dust off Ramesses II's cartouche—aligned with real touchable replicas.
- **BARDY Collectible & "My GEM Wrapped" (`components/GlowingBardyPapyrus.tsx`, `lib/papyrusPrintPng.ts`, `lib/hieroglyphs.ts`)**  
  Generates a 1-of-1, printable hieroglyphic papyrus souvenir summarizing the visitor's route and discoveries.
- **Bilingual EN / AR & PWA Ready (`lib/i18n.tsx`, `public/sw.js`, `public/manifest.json`)**  
  Ships as a static Next.js export with a service worker for instant offline caching.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, static export to `out/`), React 19, TypeScript 5
- **Styling:** Tailwind CSS 4
- **Architecture:** Deterministic client-side matching & routing engine (`lib/`), zero runtime LLM/cloud API dependencies
- **Verification:** Automated test suites (`scripts/verify.mjs`, `scripts/verify-bardy.mjs`)
- **Deployment:** Netlify (`netlify.toml`) & Replit

---

## Project Structure

```text
app/          Next.js App Router pages (/, /journey, /map, /ask, /scroll)
components/   Interactive UI modules (3D map, photo-hop, BARDY papyrus, limestone polish, etc.)
data/         Curated, verified GEM dataset & zone profiles
lib/          24D matching engine, routing, hieroglyphs, i18n, PNG export, UWB adapter
public/       PWA manifest, service worker, images, interactive pitch & demo HTML pages
scripts/      Verification & regression test scripts
```

---

## Running Locally

```bash
npm install
npm run dev      # http://localhost:3000
```

Verify tests, linting, and static production build:

```bash
npm test
npm run lint
npm run build    # exports static site to out/
```

---

## Demo Screenshots & Event Photos

> _Placeholder — to be populated with selected GEM Hackathon event photos and live UI screenshots._

---

## Team (`HACK 723`)

Built for the **Grand Egyptian Museum Hackathon — 4th Edition** (December 2026).  
Co-presented in the Finals by **Zeiad Zeineldin** & **Abdelrahman** (alongside Team `HACK 723`).

*Note: This repository is a clean showcase copy of the final hackathon build (`wafflic/maak-gem` @ `1803c88`).*
