# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

An educational, single-player, browser-based escape-room game that teaches how an LLM works across five interactive "layers": **Tokenization → Embedding → Attention → Token Generation → Prompt Engineering**. 10-minute timer, five keys. Built for a live classroom (up to ~60 students, each on their own device). All UI copy is Persian (RTL); write new user-facing strings in Persian to match.

## Commands

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm run start    # serve production build
npm run lint     # next lint
```

There is no test suite. The game is fully playable on first run with **no external services or images** — missing API keys, images, and audio all degrade gracefully to built-in fallbacks.

## Environment

Copy `.env.example` to `.env.local`. Only Layer 5 (Prompt Engineering) uses a model, resolved by priority in [app/api/oracle/route.ts](app/api/oracle/route.ts):

1. `OPENROUTER_API_KEY` (+ optional `OPENROUTER_MODEL`) — preferred. Iterates a chain of free models, auto-failing over to the next on HTTP 429 to spread classroom load.
2. `ANTHROPIC_API_KEY` — used only if no OpenRouter key. Calls the Anthropic SDK.
3. Neither set — **offline mode**: a local evaluator (`promptCoversRequirements`) checks the prompt for the required conditions and returns a canned `fallbackPoem`, so the game is always completable.

## Architecture

Next.js 15 (App Router) · React 19 · TypeScript (strict) · Tailwind · Framer Motion · Tone.js · Zustand. Path alias `@/*` maps to the repo root.

**Content is data, not code.** All game text, puzzle definitions, correct answers, hints, and narration live in [lib/puzzles.ts](lib/puzzles.ts) as typed exports (one section per layer). To change a puzzle's content or answer, edit this file — the puzzle components read from it. Global constants also live here: `TOTAL_TIME_SECONDS`, `HINT_PENALTY_SECONDS`, `MAX_HINTS_PER_LAYER`.

**Single source of game state:** [lib/store.ts](lib/store.ts) — a Zustand store persisted to `localStorage` (key `hatef-escape-room`). `phase` is `intro | playing | win | lose`. Key design point: the timer is derived, not counted down — the store persists `startTimestamp` + `penaltySeconds`, and `remainingSeconds()` computes elapsed time from `Date.now()`. This makes the timer survive page refreshes. [Timer.tsx](components/Timer.tsx) polls `remainingSeconds()` every second and triggers `loseGame()` at zero.

**Flow:**
- [app/page.tsx](app/page.tsx) — home/intro. [app/game/page.tsx](app/game/page.tsx) — the game; redirects back to `/` if entered without a started game (guards direct `/game` navigation), and switches on `phase` to render Win/Lose screens.
- [components/LayerShell.tsx](components/LayerShell.tsx) wraps every layer with a three-stage sequence: `intro` (Hatef narration) → `puzzle` → `outro` (key reveal + teaching note). Each `Layer{N}*` puzzle component is a render-prop child that calls `onSolved()` when solved; LayerShell then advances to `outro`, and its `HatefSpeech onDone` calls `store.solveLayer(id)` to move to the next layer (or win on layer 5).
- Puzzle components live in [components/puzzles/](components/puzzles/), one per layer, each self-contained and reading its data from `lib/puzzles.ts`.

**Layer 5 is the only server round-trip.** [components/puzzles/Layer5Prompt.tsx](components/puzzles/Layer5Prompt.tsx) POSTs the player's prompt to `/api/oracle`. The route generates a Persian poem and judges it against the acrostic requirement ("رها") using shared logic in [lib/acrostic.ts](lib/acrostic.ts) (`checkAcrostic` for model output, `promptCoversRequirements` for offline prompt-only checking). The response carries `mode: "live" | "offline"`.

**Audio** ([lib/audio.ts](lib/audio.ts)) is fully generative via Tone.js (ambient pad + arpeggio + SFX), started only after first user interaction (browser autoplay policy). If `public/audio/ambient.mp3` exists it plays that instead. `updateTension()` raises tempo as time runs low. All audio is wrapped in try/catch so failures never break the game.

**Visuals:** [components/SceneBackground.tsx](components/SceneBackground.tsx) attempts a per-scene `public/images/{name}.png` and falls back to a CSS gradient on image error. Custom Tailwind theme (ink/cyanGlow/amberGlow/dangerGlow colors, glow shadows, `pulseGlow`/`flicker`/`scan`/`float` animations) is in [tailwind.config.ts](tailwind.config.ts). RTL and the Vazirmatn font are set on `<html>` in [app/layout.tsx](app/layout.tsx).

**Scoring** ([lib/scoring.ts](lib/scoring.ts)): base per-layer score + time bonus − hint penalty. `toFa()` converts digits to Persian numerals and `formatTime()` formats the clock — use these for any numbers shown to the user.

## Conventions

- Fallbacks are load-bearing, not optional. Preserve the "always completable / always runnable" guarantee: never make a puzzle depend on an API key, image, or audio file being present.
- Puzzle content and answers belong in `lib/puzzles.ts`; keep components free of hardcoded copy.
- User-facing text and code comments in this repo are Persian — follow suit.
