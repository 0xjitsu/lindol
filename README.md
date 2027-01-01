<div align="center">

# 🌏 Lindol · Quakes near me

**"May lindol ba malapit sa akin?" Recent earthquakes near any Philippine city, with magnitude, depth, distance and time in PHT.**


[![Open the live app](https://img.shields.io/badge/open-live_app-2f81f7?style=for-the-badge&labelColor=0d1117)](https://lindol-one.vercel.app)
<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square&labelColor=0d1117)](LICENSE)
[![Data](https://img.shields.io/badge/USGS-1f6feb?style=flat-square&labelColor=0d1117)](https://earthquake.usgs.gov/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&labelColor=0d1117)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&labelColor=0d1117)](https://vitejs.dev)
[![Public good](https://img.shields.io/badge/public--good-0b7d70?style=flat-square&labelColor=0d1117)](#-how-to-use)
[![Philippines](https://img.shields.io/badge/Philippines-0038A8?style=flat-square&labelColor=0d1117)](#-how-to-use)
[![English and Tagalog](https://img.shields.io/badge/EN_%2F_Tagalog-f0a500?style=flat-square&labelColor=0d1117)](#-how-to-use)

[▶️ Preview](#preview) · [📸 Screenshots](#-screenshots) · [🚀 How to Use](#-how-to-use) · [🤖 For AI Agents](#-for-ai-agents)

</div>

<a id="preview"></a>

## ▶️ Preview

<div align="center">

<img src="docs/media/showcase.gif" width="800" alt="Animated tour of Lindol: picking a city, changing radius, period and minimum magnitude, and the earthquake list with the Duck, Cover and Hold card.">

</div>

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/desktop.jpg" alt="Lindol on desktop: city search, radius, period and minimum magnitude controls, and the earthquake list."></td>
    <td align="center" width="50%"><img src="docs/media/mobile.jpg" width="240" alt="Lindol on a phone, with the city and filter controls stacked."></td>
  </tr>
  <tr>
    <td align="center"><b>🔎 Find quakes near you</b><br><sub>Pick a city, radius, period and minimum magnitude.</sub></td>
    <td align="center"><b>📱 Made for phones</b><br><sub>Mobile-first layout with an English / Tagalog toggle.</sub></td>
  </tr>
</table>

---

## Lindol

**"May lindol ba malapit sa akin?"** A free, public-good web tool that lists recent earthquakes near any Philippine city: magnitude (with type), depth, distance and compass direction from the city, and time in **PHT** (Asia/Manila, UTC+8). It also has a short **Duck, Cover and Hold** card and a clear link to **PHIVOLCS** for official bulletins and tsunami advisories. English and Tagalog.

**For:** households, schools, and newcomers to the Philippines.

Live: https://lindol-one.vercel.app

## Not an official source
**Lindol is not an official source and is not a warning system.** For official earthquake bulletins and tsunami advisories, follow [PHIVOLCS](https://www.phivolcs.dost.gov.ph/) ([earthquake information](https://earthquake.phivolcs.dost.gov.ph/), [tsunami advisories](https://tsunami.phivolcs.dost.gov.ph/)). Lindol links to PHIVOLCS and does not scrape or republish its data. In an emergency call **911**.

## Data and attribution
Earthquake data: **U.S. Geological Survey (USGS) Earthquake Hazards Program**, public domain, https://earthquake.usgs.gov/. The browser calls the [USGS FDSN Event web service](https://earthquake.usgs.gov/fdsnws/event/1/) directly (no key, no proxy, no server). Distance and direction are computed on your device (haversine). Your last city, controls and last successful result are kept in `localStorage` only. "Use my location" runs only after you tap it, the coordinates never leave your device and are not stored.

The explainer text (`src/data/explainers.json`) and safety steps (`src/data/safety.json`) each cite a source URL; the smoke test fails if one is missing.

## Limits
- The USGS catalogue is global. It can be incomplete for small quakes in the Philippines, and its magnitudes, depths and locations can differ from PHIVOLCS figures for the same event.
- Magnitude is the size of the quake, not the shaking you felt. Lindol shows no intensity estimates, felt reports, damage predictions or aftershock odds.
- USGS can take minutes or longer to publish an event. Data refreshes on demand and at most every 5 minutes while the tab is visible.
- A quiet week is reported as empty. If a longer period at the same radius has a quake, the page names the closest one and offers that period. The radius stays put. A larger radius is offered only when the longer period is empty too.
- Safety steps and explainers are in English only (quoted from the cited sources); the interface toggle translates the rest.

## Develop
```
npm ci
npm run dev       # local dev server
npm run lint      # eslint + tsc + vitest unit tests
npm run build     # outputs dist/
npm run smoke     # static asset/data checks + headless Chromium at 375x812 and 1280x800 (USGS mocked from tests/fixtures)
scripts/check-live.sh https://lindol-one.vercel.app   # verify a deployed URL
```
`npm run smoke` installs Chromium through Playwright if it is missing and fails (never skips) if the browser cannot run.

## Verified with Kane CLI

[Kane CLI](https://www.testmuai.com/docs/kane-cli-introduction) runs the plain-English flows in `kane/flows/` in real Chrome against a deployed URL. `npm run verify -- <url>` prints pass or fail and writes `docs/kane/agent-feedback.md`. A Cursor stop hook and a Claude Code Stop hook send that file back to the agent when a flow fails. The fast mocked check is still `npm run smoke`.

Both flows passed on the PR preview after the quiet-week fix (2026-11-26 07:43Z, Kane CLI 0.10.9, saved `kane-cli login`, exit 0, `overall_status` `passed`). That run is [docs/kane/caught-empty-radius.md](docs/kane/caught-empty-radius.md).

Sign in with `kane-cli login --oauth`, or set `LT_USERNAME` and `LT_ACCESS_KEY`. Details and the demo script are in [docs/kane/README.md](docs/kane/README.md).

The link-preview assets in `public/og/` (`image.png`, `preview.mp4`) are rendered from fixture data by `npm run build && node scripts/make-og.mjs` (needs ffmpeg) and committed.

## Add a city
Edit `src/data/cities.json` and add an object with the same shape: `{"name": "Tacloban", "region": "Leyte", "lat": 11.2543, "lon": 124.9632}`. Names must be unique and lat/lon must fall within the Philippines (about lat 4.5 to 21.5, lon 116 to 127); the smoke test checks this. The list was copied from the sibling tool [Hangin](https://github.com/0xjitsu/hangin) (MIT, same author).

## Support
Donate: https://github.com/sponsors/0xjitsu <!-- TODO: placeholder until Berna picks an account; set DONATE_URL in src/main.ts to '' to hide -->

## License
MIT

## 🚀 How to Use

### ⚡ Quick Start

```bash
git clone https://github.com/0xjitsu/lindol.git
cd lindol
npm ci
npm run dev       # local dev server
```
Or just open the live app: https://lindol-one.vercel.app

### 🧭 Workflows

1. 🏙️ **Pick your city.** Type a Philippine city, or tap **Use my location** (it only runs after you tap it, and the coordinates stay on your device).
2. 🎚️ **Narrow the search.** Choose the radius, the period and the minimum magnitude.
3. 📋 **Read the list.** Each quake shows magnitude, depth, distance and compass direction from your city, and the time in PHT.
4. 🦺 **Know what to do.** Read the **Duck, Cover and Hold** card, and follow PHIVOLCS for official bulletins and tsunami advisories.

## 🤖 For AI Agents

- Start with this README, especially **Not an official source**, **Data and attribution** and **Limits**.
- City list: `src/data/cities.json`. Explainers: `src/data/explainers.json`. Safety steps: `src/data/safety.json`. Each cited entry needs a source URL; `npm run smoke` fails otherwise.
- Checks: `npm run lint`, `npm run build`, `npm run smoke`.
- README media lives in `docs/media/` (showcase GIF and screenshots).

<div align="center">

**Know what shook near you. 🌏**

Made by [Berna Misa](https://github.com/0xjitsu)

</div>
