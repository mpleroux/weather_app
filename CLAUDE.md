# Weather App

A personal weather app built to learn Vue.js 3, Nuxt 4, Nuxt UI, and TypeScript,
inspired by weather apps like Weather Underground.

## Tech Stack

| Concern | Choice |
| --- | --- |
| Framework | Vue.js 3 + Nuxt 4 |
| UI components | Nuxt UI v4 |
| Styling | Tailwind CSS v4 (via Nuxt UI) |
| Weather data | Open-Meteo (no API key required) |
| Geocoding | Open-Meteo Geocoding API (no API key required) |
| Reverse geocoding | Nominatim / OpenStreetMap (no API key required) |
| Radar maps | RainViewer API + Leaflet.js (no API key required) |
| Base maps | CARTO Dark Matter (dark, API key required) / OpenStreetMap (light) |
| State | Nuxt `useState` + `localStorage` |
| Routing | Nuxt file-based routing |

## Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start development server at <http://localhost:3000> |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Run ESLint with auto-fix |

After editing `.env`, restart `npm run dev`. Nuxt only reads it at startup.

## Project Structure

```text
app/
  assets/
    css/
      main.css                  # Tailwind v4 + Nuxt UI imports, custom component classes
  components/
    AppNav.vue                  # Sidebar/mobile nav links
    CitySearch.vue              # Search input with geolocation detect button
    CurrentConditions.vue       # Current temp, weather icon, city name
    DailyForecast.vue           # 7-day forecast card
    DarkModeToggle.vue          # Light/dark mode toggle button
    HourlyForecast.vue          # 24-hour forecast strip
    MeteoIcon.vue               # Monochrome Meteocons icon via CSS mask
    SettingRow.vue              # Labelled button group row for settings page
    WeatherDetails.vue          # Detail metrics grid (humidity, wind, pressure, etc.)
    WeatherIcon.vue             # Color/monochrome Meteocons weather icon
  composables/
    useCitySearch.ts            # Autocomplete search against Open-Meteo geocoding
    useIsDark.ts                # Reactive boolean for current color mode
    useLastLocation.ts          # Persists last-viewed lat/lon to localStorage
    useLocationDisplay.ts       # Reverse geocodes lat/lon to display name via Nominatim
    useSavedCities.ts           # Persists list of visited cities to localStorage
    useUnits.ts                 # All unit preferences (temp, wind, pressure, precip, distance)
    useWeatherData.ts           # Fetches Open-Meteo forecast data
    useWmoCode.ts               # Maps WMO weather codes to descriptions and Meteocons icon names
  layouts/
    default.vue                 # App shell: sidebar nav (desktop), mobile nav header, slot
  pages/
    index.vue                   # Redirects to last city or shows city search
    settings.vue                # Unit preferences (temp, wind, pressure, precip, distance)
    radar.vue                   # Leaflet map with RainViewer radar overlay
    weather/
      [city].vue                # Main weather view — current, hourly, daily, details
  app.vue                       # Root component, wraps app in <UApp> with toaster config
  app.config.ts                 # Nuxt UI theme configuration
public/
  favicon.svg                   # Meteocons partly-cloudy-day icon
  apple-touch-icon.png          # 180×180 PNG for iOS home screen
  meteocons/
    fill/                       # Full-color Meteocons SVGs (used in dark mode)
    monochrome/                 # Monochrome Meteocons SVGs (used in light mode via CSS mask)
.env.example                    # Required env vars (copy to .env)
nuxt.config.ts
```

## Key Conventions

- Use the **Composition API** with `<script setup>` syntax exclusively — never Options API
- Use **TypeScript** throughout — no `any`, no error suppression
- Use **Nuxt UI** components (prefixed `U`) for all UI elements where possible
- Fetch all API data with `useAsyncData` (not `useFetch`)
- Store shared reactive state with Nuxt `useState`, persisted to `localStorage`
- Color mode (light/dark) managed via Nuxt UI's `useColorMode()`
- Use **Tailwind v4 syntax** — never v3 shorthand aliases
- All non-trivial TypeScript should have intent-based comments

## APIs

### Weather + Geocoding (Open-Meteo)

- Forecast: `https://api.open-meteo.com/v1/forecast`
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Both free, no API key required
- Note: `pressure_msl` and `visibility` are always returned in hPa/meters regardless of unit params — converted client-side in `useUnits`

### Reverse Geocoding (Nominatim)

- `https://nominatim.openstreetmap.org/reverse`
- Converts lat/lon to city/state/country for display
- No API key required

### Radar (RainViewer)

- Map index: `https://api.rainviewer.com/public/weather-maps.json`
- Returns `host` and `radar.past[]` (array of ~13 frames at 10-min intervals)
- Tile URL format: `{host}{path}/256/{z}/{x}/{y}/2/1_1.png`
- No API key required
- Free tier supports up to zoom level 7

### Base Maps (CARTO / OpenStreetMap)

- Dark mode: `https://basemaps.cartocdn.com/rastertiles/dark_all/{z}/{x}/{y}.png?key=...`
- Light mode: `https://tile.openstreetmap.org/{z}/{x}/{y}.png` (no key)
- CARTO key comes from `NUXT_PUBLIC_CARTO_KEY` → `runtimeConfig.public.cartoKey`
- Never hardcode the key. The default in `nuxt.config.ts` stays `""`
- Two keys: a localhost key in `.env`, and a production key restricted to the Netlify domain, set in Netlify's environment variables
- Requests without a key return "API key required" tiles; wrong-domain keys return 403
- Attribution "© OpenStreetMap contributors © CARTO" is required on the map

### Icons (Meteocons)

- Static SVGs stored in `public/meteocons/`
- `fill/` variants used in dark mode (rendered as `<img>`)
- `monochrome/` variants used in light mode (colored via CSS mask technique)

## Learning Goals

This is a learning project. The user types all code themselves. The primary goals are:

- Learn Vue 3 Composition API (`ref`, `computed`, `watch`, composables)
- Learn Nuxt 4 patterns (`useAsyncData`, `useState`, file-based routing, layouts)
- Learn Nuxt UI component library
- Practice Tailwind CSS v4
- Learn TypeScript
