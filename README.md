# Atmos · Weather

> Know the atoms around you.

Atmos is a single-page, map-first weather lookup. Search any city — or tap one of ten popular cities — and get the current conditions with a plain-English verdict on the map. No accounts, no forecasts, no clutter.

**Live:** https://atmos-weather-rho-navy.vercel.app

![Atmos Weather](https://img.shields.io/badge/WeatherAPI.com-live-34a853) ![Static](https://img.shields.io/badge/static-no%20build-15241b) ![Deploy](https://img.shields.io/badge/Vercel-production-000000)

## What it does

- **One search, one answer.** Current temperature, feels-like, condition, local city time and the API condition icon.
- **A human verdict.** A mood pill turns temperature, humidity and wind into a "what should I wear?" line before you have to read a single number.
- **A map locator.** The pin bubble shows the temperature, condition, precipitation and humidity where you searched.
- **Developer view.** The exact WeatherAPI response in Formatted JSON (2-space indent) and Raw JSON (minified), each scrollable and copyable.
- **Premium map-first UI.** Google Maps-inspired greens, red pin and blue water, with a gold-to-purple brand accent and glass panels.
- **No build step, no framework, no backend, no storage.** One `index.html` and a browser-side `fetch`.

## Popular cities

Mumbai · Delhi · Bengaluru · Hyderabad · Chennai · Kolkata · Pune · Ahmedabad · New York · London

Mumbai loads on first visit. Tapping a chip writes the city into the search field and marks the chip active; typing a search clears the active chip.

> **Delhi note:** WeatherAPI resolves the bare query `Delhi` to Delhi, Ontario (Canada). Because Atmos is built first for Indian metros, the app sends `Delhi, India` for a bare "Delhi" query. A specific query such as `Delhi, Ontario` or `Delhi, Canada` still resolves to Canada.

## Weather mood rules

`getMood(tempC, humidity, windKph)` checks these rules top to bottom and returns the first match. It uses the unrounded `temp_c`, `humidity` and `wind_kph`; condition text, rain, UV and day/night are intentionally ignored.

| # | Rule | Emoji | Label |
|---|------|-------|-------|
| 1 | temp ≥ 36°C | 🔥 | Scorching Mode |
| 2 | temp ≤ 8°C | 🥶 | Freeze Frame |
| 3 | 20–28°C AND humidity < 60% AND wind < 15 kph | 😎 | Blissful & Breezy |
| 4 | humidity ≥ 80% | 💦 | Sticky Situation |
| 5 | wind ≥ 30 kph | 🌪️ | Wild & Windy |
| 6 | temp > 28°C | ☀️ | Warm & Sunny |
| 7 | temp < 20°C | 🧥 | Cool & Crisp |
| 8 | anything else | 🙂 | Mild Mood |

The card rounds temperature for display, so 35.6°C reads `36°C` but correctly gets "Warm & Sunny", not "Scorching Mode".

## API

```http
GET https://api.weatherapi.com/v1/current.json?key=<WEATHER_API_KEY>&q=<city>
```

- `key` — WeatherAPI.com key (client-side by design for this static demo).
- `q` — trimmed and URL-encoded city text. `aqi` and `lang` are not sent.
- One request per search or chip tap. Nothing is cached.
- The API key in `index.html` is a client-side WeatherAPI key; use your own free key if you fork this project. Free keys include 100,000 calls/month.

### States

| State | What the user sees |
|-------|--------------------|
| Loading | Gold spinner + "Fetching weather for {city}…"; card, locator and JSON hidden |
| Success | Card animates in; locator and JSON tabs appear; status hidden |
| API error | Red API message (e.g. "No matching location found."); no retry button |
| Network / bad response | Red "Network error — could not reach the weather service." |

## Run locally

No build step:

```bash
# any static file server works
npx serve .
# or
npx http-server -p 4173
```

Open `http://localhost:4173`.

## Deploy

This repo is deployed as a static Vercel project. From the repo root:

```bash
npx vercel --prod
```

Or import the GitHub repo `Manjit-Kour/weather-app` in Vercel with:

- Framework preset: **Other**
- Build command: **none**
- Output directory: **/** (repo root)

## Project structure

```text
index.html       markup, styles, map artwork and app script
vercel.json      security headers
.env             local tokens/keys (git-ignored, never deployed)
.env.example     env template
.vercelignore    keeps local secrets and docs out of deployments
```

## Local secrets

Tokens and keys for local tooling live in `.env` (ignored by Git and Vercel):

```env
WEATHER_API_KEY=...
GITHUB_TOKEN=...
VERCEL_TOKEN=...
```

`index.html` contains only the WeatherAPI client key required for the static browser call. Never commit `.env` or personal access tokens.

## Attribution

Powered by [WeatherAPI.com](https://www.weatherapi.com/) · Not a real credit score, just vibes.
