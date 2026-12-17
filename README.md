<h1 align="center">✈️ TrackIndia 🚆</h1>

<p align="center">
  <b>Live flight and train tracking across India, on animated maps.</b><br/>
  Positions, speed, altitude and ETAs stream over WebSockets every few seconds, with station timelines, delay alerts and a mission-control dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/tests-151%20passing-7cf5c8" alt="151 tests passing" />
</p>

<p align="center">
  <img src="docs/screenshots/dashboard.webp" alt="Mission Control dashboard with live flights and trains on a map of India" width="900" />
</p>

## What it does

- **Flight tracker:** 51 domestic flights with live position, altitude, speed, heading and delay. Search by flight number, airline or city, filter by status (en route, boarding, delayed and more), and follow one flight's progress bar from departure to arrival.
- **Train tracker:** 32 trains across Vande Bharat, Rajdhani, Shatabdi, Duronto and other services. Filter by type and status, and see speed, occupancy, coaches, delay and the next station.
- **Mission Control:** one dashboard with live counts, every vehicle on one map, a real-time activity feed, and the busiest airports and stations.
- **Real-time by design:** the server pushes updates over Socket.io (flights every 5 s, trains every 3 s). Clients can join a room for a single flight or train and only get its updates.
- **Real data when you have a key:** set a FlightAware AeroAPI key and flights come from the real API. Without one, or if the API fails, it falls back to the built-in simulation automatically, so the app always runs.

## Screens

<p align="center">
  <img src="docs/screenshots/flights.webp" alt="Flight tracker: list of flights with filters and the selected flight's route on the map" width="49%" />
  <img src="docs/screenshots/trains.webp" alt="Train tracker: filters by train type and status, with the selected train's route" width="49%" />
</p>
<p align="center">
  <img src="docs/screenshots/home.webp" alt="TrackIndia landing page" width="70%" />
</p>

## Architecture

```
┌──────────────── frontend (React 19 + Vite) ────────────────┐
│ Home · Flights · Trains · Mission Control                   │
│ Leaflet maps · Recharts · Framer Motion · Zustand store     │
└───────────────┬───────────────────────────┬────────────────┘
        REST (axios)                 WebSocket (socket.io-client)
                │                           │
┌───────────────▼───────────────────────────▼────────────────┐
│ backend (Node.js + Express 5 + Socket.io)                   │
│ /api/flights  /api/flights/:id                              │
│ /api/trains   /api/trains/:id                               │
│ /api/dashboard/summary                                      │
│ simulation engines: flights tick every 5 s, trains every 3 s │
│ FlightAware AeroAPI (optional) → mock fallback              │
└────────────────────────────────────────────────────────────┘
```

## Run it locally

```bash
# 1. backend  → http://localhost:3001
cd backend
cp .env.example .env        # FLIGHTAWARE_API_KEY can stay empty
npm install
npm run dev

# 2. frontend → http://localhost:5173
cd ../frontend
npm install
npm run dev
```

The frontend reads `VITE_API_URL` and `VITE_SOCKET_URL` and defaults to `http://localhost:3001`.

## Tests

```bash
cd backend && npm test      # 93 tests: unit, API integration and user-scenario (UAT) suites
cd frontend && npm test     # 58 tests: flight and train search and filtering
```

| Suite | What it covers |
|---|---|
| `backend/tests/unit` | Flight and train services |
| `backend/tests/integration` | `/api/flights`, `/api/trains`, `/api/dashboard` |
| `backend/tests/uat` | End-to-end user scenarios |
| `frontend/src/__tests__` | Search and filters for flights and trains |

## Project layout

```
backend/
  server.js            Express app + Socket.io
  routes/ controllers/ services/
  simulation/          flightEngine.js, trainEngine.js
  sockets/             room joins and broadcasts
frontend/src/
  pages/               HomePage, FlightsPage, TrainsPage, DashboardPage
  maps/                FlightMap, TrainMap, map helpers
  hooks/useSocket.js   live updates
  store/               Zustand state
```

---

<p align="center"><sub>Made by <a href="https://github.com/Eclipse27">Rajat Pandey</a> · <a href="https://portfolio-xi-liart-19.vercel.app">portfolio</a></sub></p>
