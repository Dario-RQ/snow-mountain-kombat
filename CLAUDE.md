# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Snow Mountain Kombat** — a single-file HTML page that serves as a fun ladder/pool tracker. A group of 16 people bet on which date a snow mountain will melt. The page displays them as Mortal Kombat-style "fighters" in a tower, with animated "fatality" effects when someone's date passes.

There is no build system, no dependencies, no package manager. Open `mockup-tower-v3.html` directly in a browser.

## Architecture

Everything lives in one file: `mockup-tower-v3.html`

- **CSS** (inline `<style>`) — MK-themed dark aesthetic, mountain scene background built with CSS shapes, all animations (fatality slam, glow, flash, ticker scroll)
- **HTML** — Static fighter roster hardcoded as `.portrait-slot` divs inside `.tower-col`
- **JS** (inline `<script>`) — `triggerFatality(name)` / `closeFatality()`, plus keyboard dismiss; fatality images are listed in `FATALITY_IMAGES[]`
- **Assets** — `Fatalities/` folder holds images shown in the fatality overlay

## Key Data to Update

| What | Where |
|------|-------|
| Fighter list (name, date, status) | `.portrait-slot` divs in `.tower-col` |
| Stats (fighters count, fallen count, next date, days up) | `.stat-n` spans in the left panel |
| Status pill text | `.snow-status` div |
| Ticker messages | `.ticker-inner` span |
| Fatality images | `FATALITY_IMAGES[]` array in `<script>` |

## Fighter Slot States

- **`next-up`** class on `.portrait-slot` — glowing gold frame, "► Next Up" badge, clicking triggers fatality animation
- **`eliminated`** class on `.portrait-slot` — greyed out, strikethrough name, ✕ overlay
- Default (no class) — normal alive state, green "Alive" badge

Badge classes: `badge-alive` (green), `badge-next` (pulsing yellow), `badge-dead` (red).

Avatar background colors are set via `.av-1` through `.av-16` utility classes on `.avatar-img`.
