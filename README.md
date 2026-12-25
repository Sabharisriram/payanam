# Payanam

**An AI road-trip planner for South India that re-plans for where you'll be, not where you were.**

Payanam ("journey" in Tamil) plans multi-day road trips with real, named stops, lets you change the plan by voice while driving, and re-suggests places ahead of your projected position when a stop slips.

- **Mobile:** React Native (Expo SDK 54), Android
- **Web:** React + Vite
- **Backend:** Node.js + Express, PostgreSQL on Supabase
- **AI:** Gemini 2.5 Flash, with a fallback chain to 2.0 Flash and 1.5 Flash
- **Maps:** OpenStreetMap, Nominatim, OSRM and Leaflet. No paid map APIs.

## What it does

| Feature | How |
|---|---|
| Multi-day itineraries | Gemini generates each day separately. Three modes with fixed stop budgets: `essential` (meals only), `sightseeing` (meals, attractions and a stay), `customized` (built around places you name). |
| Real places only | The prompt requires named South Indian places and carries bad/good examples, with a separate field for the geocoding query so every stop resolves to coordinates. |
| Voice editing | Say "Hi Payanam", then speak a change. The transcript is sent to Gemini, which returns a typed action (`update_time` or `change_place`) that is applied to the database and the open screen. |
| Location-aware re-planning | When a stop is pushed later, the backend projects the current GPS fix forward along the bearing to the destination (speed × time, great-circle math) and searches for places near that future point. |
| In-app map | Leaflet in a WebView with OSM tiles, an OSRM route line, numbered pins, and a deep link to Google Maps for turn-by-turn. |
| Live trip | GPS tracking with a proximity check that prompts for a quick review when you arrive at a stop. |

## Architecture

```
Mobile (Expo) ─┐
               ├─► Express API ─► Gemini planner (2.5 → 2.0 → 1.5 fallback)
Web (Vite)  ───┘        │                │
                        │                └─► Nominatim geocoding
                        ├─► Supabase Postgres (users, trips, trip_stops, places, reviews, trip_locations)
                        └─► Dead-reckoning ─► nearby places ahead of the car
```

## Engineering notes

- **Dead-reckoning before searching.** `calcFuturePosition` in `backend/src/services/gemini.js` computes the forward azimuth from the current fix to the destination and projects speed × time along it, so suggestions land ahead of the car instead of behind it.
- **Speech recognition in a hidden WebView.** The browser speech API runs inside an invisible `react-native-webview` and talks to React Native over `postMessage`. This gives a wake-word loop and voice commands in Expo Go with no native module.
- **Model fallback on 503.** `generateWithRetry` walks `gemini-2.5-flash → 2.0-flash → 1.5-flash`, so an overloaded model degrades quality slightly instead of failing the trip.
- **Idempotent auto-migrations.** `backend/src/models/db.js` runs `ALTER TABLE ... IF NOT EXISTS` on every server start, so schema changes ship with the code.

## Run it locally

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
DATABASE_URL=postgresql://...        # Supabase connection string
GEMINI_API_KEY=your_gemini_key
JWT_SECRET=a_long_random_string
PORT=5000
```

```bash
npm run dev
```

The schema is in `database/schema.sql`, with sample data in `database/seed.sql`.

### 2. Web

```bash
cd web
npm install
npm run dev        # http://localhost:5173
```

### 3. Mobile

```bash
cd mobile
npm install
cp .env.example .env    # set EXPO_PUBLIC_API_URL to your machine's LAN address, port 5000
npm start               # scan the QR code with Expo Go
```

## API

All trip routes require a JWT from `/api/auth/login`.

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create an account, get a token |
| POST | `/api/trips` | Create a trip |
| GET | `/api/trips`, `/api/trips/:id` | List trips, fetch one |
| POST | `/api/trips/:id/plan` | Generate the itinerary |
| GET | `/api/trips/:id/stops` | Stops grouped by day |
| POST | `/api/trips/:id/voice-command` | Apply a spoken change |
| POST | `/api/trips/:id/stops/:stopId/quick-review` | Review on arrival |
| PATCH | `/api/trips/:id/stops/:stopId/proximity-visited` | Mark a stop visited by GPS |
| PATCH | `/api/trips/:id/complete` | Finish the trip |
| DELETE | `/api/trips/:id` | Delete a trip |

## Author

**Sabhari Sriram** · [GitHub](https://github.com/Sabharisriram) · [LinkedIn](https://www.linkedin.com/in/sabhari-sriram)
