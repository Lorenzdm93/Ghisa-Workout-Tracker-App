<p align="center">
  <img src="./banner.svg" alt="GHISA — fast, local-first workout tracking" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/build-none%20needed-F97316?style=flat-square" alt="No build" />
  <img src="https://img.shields.io/badge/single%20file-index.html-26272B?style=flat-square" alt="Single file" />
  <img src="https://img.shields.io/badge/React-18-38BDF8?style=flat-square" alt="React 18" />
  <img src="https://img.shields.io/badge/storage-localStorage-34D399?style=flat-square" alt="localStorage" />
  <img src="https://img.shields.io/badge/license-MIT-8E9095?style=flat-square" alt="MIT" />
</p>

<p align="center"><b>GHISA</b> is a fast, mobile-first workout tracker built for one-thumb logging.<br/>No accounts, no build step, no server — your data lives on your device.</p>

<p align="center"><a href="https://lorenzdm93.github.io/Ghisa-Workout-Tracker-App/"><b>▶ Live demo</b></a> · replace <code>YOUR-USERNAME</code> after you deploy</p>

---

## Features

- **Templates** — reusable routines (Push / Pull / Legs seeded), fully editable, or start an empty workout.
- **One-tap set logging** — every set shows your previous performance and auto-fills it on tap, so a repeat set is a single press.
- **Auto rest timer** — starts on set completion, configurable (off → 3 min), with ±15s and skip.
- **Supersets & set types** — link exercises into colour-coded supersets; tap a set number to cycle normal → warm-up → drop → failure.
- **PR detection** — heaviest weight, best estimated 1RM, most reps, plus an all-time volume PR flagged when you finish.
- **1RM calculator** — Epley formula with a full percentage table (1–12 reps).
- **Exercise history** — per-exercise progression charts (estimated 1RM or volume) and a full set log.
- **Dashboard** — week / month / year / all-time stats: workouts, sets, reps, total volume, weekly streak, average duration, and an 8-week volume chart.
- **Searchable library** — ~40 built-in exercises plus your own custom ones.
- **Polished dark UI** — large touch targets, spring animations, haptics on mobile, and reduced-motion support.

Tap **Generate sample data** (empty dashboard or Settings) to explore with a populated history.

## Deploy to GitHub Pages

1. Create a new repository, e.g. `ghisa`.
2. Add **`index.html`**, **`banner.svg`** and **`README.md`** (drag them into the repo's web uploader, or commit and push).
3. Go to **Settings → Pages → Source: _Deploy from a branch_**, pick **`main`** and folder **`/ (root)`**, then **Save**.
4. After ~1 minute your app is live at `https://YOUR-USERNAME.github.io/ghisa/`.

> Only `index.html` is required for the app to run — the React component, styles and data are all inlined into that one file.

## How it works

`index.html` is fully self-contained. It loads React, Recharts and lucide-react from the [esm.sh](https://esm.sh) CDN via an import map, transforms the JSX in the browser with Babel Standalone, and styles the UI with the Tailwind Play CDN. There is no bundler and nothing to install.

State lives in a small React context store, and **all persistence goes through a single storage adapter** (`window.storage`, backed by `localStorage` in this build). That indirection is deliberate: to add cloud sync, replace the adapter with a Supabase or Firebase client and the rest of the app is unchanged.

> The original component targets React + TypeScript + Tailwind + shadcn/ui + Framer Motion + Zustand. This zero-build deployment keeps the same architecture but hand-rolls the animations in CSS and uses a lightweight context store in place of Zustand, so it runs from a single static file with no toolchain.

## Data & privacy

Everything is stored locally in your browser's `localStorage` on the device you use. Nothing is uploaded anywhere. Clearing the site's data (or the browser) will erase your history, so treat it as device-local until you wire up sync.

## Project structure

```
index.html    # the whole app — self-contained, this is what GitHub Pages serves
banner.svg    # README banner
ghisa.jsx     # (optional) the raw React source, for editing/reference
README.md
```

## License

MIT — do whatever you like. Built for personal use; no warranty.
