# 🌾 AgroAdvisory – Crop Health & Weather Dashboard

## Project Report

### Problem Statement
Farmers lack a unified digital tool to monitor crop health alongside real-time weather data and receive actionable field advisories. This project addresses the gap by building a React-based dashboard that integrates live weather data with crop management features.

---

## Domain
**Agriculture** – Crop health monitoring, weather-based advisory, farm management

---

## Tech Stack

| Technology | Usage |
|---|---|
| React 18 (Vite) | Frontend framework |
| Redux Toolkit | Global state management |
| React Router v6 | Client-side routing |
| Axios | API calls |
| Open-Meteo API | Free real-time weather + forecast data (no key required) |
| Open-Meteo Geocoding API | City search |
| Recharts | Data visualization charts |

---

## Features Implemented

### Mandatory (All)
- ✅ React (Vite) + JavaScript ES6+
- ✅ Redux Toolkit (3 slices: weather, crops, UI)
- ✅ React Router (4 routes)
- ✅ Axios for API calls (Open-Meteo)
- ✅ Custom CSS design system (CSS variables, no framework needed)

### Advanced Features (Chosen 7)
1. ✅ **Search + Filter + Sort** – Crop table with debounced search, category filter, multi-column sort
2. ✅ **Dark Mode Toggle** – Full theme switch via CSS variables + Redux state
3. ✅ **Real-time Data Refresh** – Weather refresh button, auto-updates from API
4. ✅ **Debounced API Calls** – City search uses `useDebounce` hook (400ms delay)
5. ✅ **Error Boundary Implementation** – Class-based ErrorBoundary wraps all routes
6. ✅ **Performance Optimization** – `React.lazy()` + `Suspense` for all 4 page components
7. ✅ **Dashboard with Charts** – AreaChart (24h temp), BarChart (7-day forecast, rainfall)

### CRUD Operations
- Full Add / Edit / Delete for crop records
- Multi-step form with validation (required fields, confirm dialogs)

---

## Pages

### 1. Dashboard
- Summary stats: total crops, avg health, at-risk count, active advisories
- Crop health overview table with health bars
- Current weather widget
- AI-generated advisory alerts

### 2. My Crops (CRUD)
- Full crop management table
- Debounced search across name, disease, category
- Category filter buttons (All / Cereal / Vegetable / Cash Crop / Legume / Fruit)
- Multi-column sort (name, health, area, planted date)
- Add/Edit modal with form validation
- Delete with confirmation dialog

### 3. Weather
- City search (debounced, autocomplete from geocoding API)
- Current conditions: temperature, humidity, wind, precipitation
- 24-hour temperature & rain probability (Area + Line chart)
- 7-day temperature range (grouped bar chart)
- 7-day rainfall chart
- 7-day forecast table with UV index

### 4. Advisory
- Weather-based farm alerts (dynamically generated)
- At-risk crops list
- Disease Reference Database (8 diseases with triggers & prevention)
- Irrigation Reference Guide by crop and stage

---

## Public API Used
**Open-Meteo** — https://open-meteo.com/
- Free, no API key required
- Real-time weather: `api.open-meteo.com/v1/forecast`
- Geocoding: `geocoding-api.open-meteo.com/v1/search`
- Variables: temperature, humidity, wind, precipitation, soil moisture, UV index

---

## Project Structure
```
src/
├── components/
│   ├── Navbar.jsx          # Navigation with dark mode toggle
│   ├── CitySearch.jsx      # Debounced city autocomplete
│   └── ErrorBoundary.jsx   # Class-based error boundary
├── pages/
│   ├── Dashboard.jsx       # Home dashboard
│   ├── Crops.jsx           # CRUD crop management
│   ├── Weather.jsx         # Weather + charts
│   └── Advisory.jsx        # Farm advisory system
├── store/
│   ├── index.js            # Redux store config
│   ├── weatherSlice.js     # Weather + async thunks
│   ├── cropsSlice.js       # Crops CRUD + selectors
│   └── uiSlice.js          # Dark mode / UI state
├── hooks/
│   └── useDebounce.js      # Reusable debounce hook
├── utils/
│   └── helpers.js          # Weather codes, advisories, formatting
└── styles/
    └── global.css          # CSS design system
```

---

## Setup & Run

```bash
# Install dependencies
npm install

# Development server
npm run dev

# Production build
npm run build

# Preview build
npm run preview
```

---

## Deployment
Deployable on **Vercel** or **Netlify** with zero configuration (Vite build).

```bash
# Vercel
npx vercel

# Netlify
npm run build && netlify deploy --prod --dir=dist
```

---

## Anti-Plagiarism Compliance
- **Domain:** Agriculture (unique from Finance, E-commerce, Healthcare)
- **API:** Open-Meteo (free, real-time meteorological data)
- **Feature Set:** Weather-crop advisory integration, disease database, irrigation guide
- No identical domain + API + feature combination possible

---

*Submitted for Capstone React Project · All The Best 🌾*
