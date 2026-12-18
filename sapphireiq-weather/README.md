# SapphireIQ Weather Application

**Student:** Rudra Bhullar  
**Domain:** Frontend  
**Project type:** Weather dashboard

## Overview

A responsive weather dashboard built with React, Vite, Material UI and the OpenWeatherMap REST API. Users can search for a city and view current weather conditions and a five-day forecast.

## Tech stack

- React 19 and Vite
- Material UI and MUI Icons
- JavaScript (ES modules) and CSS
- OpenWeatherMap Current Weather and 5 Day / 3 Hour Forecast APIs

## Features implemented

- City search with controlled input and minimum two-character validation
- Default city lookup on application start
- Current temperature, feels-like temperature, daily minimum/maximum, humidity, wind, pressure and visibility
- Five-day forecast
- Celsius/Fahrenheit display toggle
- Weather-condition icons and temperature-based styling
- Loading indicator and contextual API/network error messages
- Responsive Material UI layout

## Project structure

```text
sapphireiq-weather/
├── public/
├── src/
│   ├── components/
│   │   ├── Forecast.jsx
│   │   ├── InfoBox.jsx
│   │   └── SearchBox.jsx
│   ├── App.jsx
│   ├── WeatherApp.jsx
│   ├── index.css
│   ├── main.jsx
│   └── weather.js
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md
```

## Getting started

Prerequisites: Node.js version compatible with the Vite version in `package.json`, and npm.

```bash
git clone https://github.com/rudraism19/Realtime-Weather-App-Sapphire-IQ.git
cd Realtime-Weather-App-Sapphire-IQ/sapphireiq-weather
npm install
```

Create an OpenWeatherMap account and obtain an API key from https://home.openweathermap.org/api_keys. Copy `.env.example` to `.env` and set:

```env
VITE_OPENWEATHER_API_KEY=your_actual_api_key
```

Then run:

```bash
npm run dev
```

## Build and lint

```bash
npm run lint
npm run build
npm run preview
```

## Application architecture

- **WeatherApp.jsx:** owns weather, forecast, loading, error, temperature-unit and timestamp state; loads the default city and passes data to child components.
- **SearchBox.jsx:** controlled city input, validation and search callback.
- **weather.js:** API requests, JSON parsing, response normalization and HTTP/network error handling.
- **InfoBox.jsx:** reusable current-weather display.
- **Forecast.jsx:** forecast list display.
- **App.jsx:** backward-compatible re-export of WeatherApp.

## Learning modules

1. MUI fundamentals and component variants.
2. Controlled search input, event handling and validation.
3. Fetch API, async/await, JSON parsing and API error handling.
4. Reusable prop-driven weather card.
5. State lifting, callbacks, default city lookup and last-updated timestamp.
6. Conditional rendering, loading/error feedback, weather icons and temperature conversion.

## Environment variables

| Variable | Purpose |
|---|---|
| `VITE_OPENWEATHER_API_KEY` | OpenWeatherMap API key |

Never commit the real `.env` file. Vite exposes `VITE_*` variables in the client bundle, so this key is visible to users. For production, proxy requests through a backend and apply rate limits.

## API reference

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/data/2.5/weather` | Current weather by city |
| GET | `/data/2.5/forecast` | Five-day / three-hour forecast |

Both endpoints are called on the OpenWeatherMap host using metric units.

## Tests and quality checks

No automated unit or browser test suite is currently included. Run `npm run lint` and `npm run build`. Manually test valid and invalid city searches, missing/invalid API keys, network errors, loading state, temperature conversion and responsive layouts at 375px, 768px and desktop widths.

## Deployment

Deploy this application directory to Vercel or Netlify. Set the build command to `npm run build`, output directory to `dist`, and configure `VITE_OPENWEATHER_API_KEY` in the hosting dashboard.

**Live URL:** Not verified. Add the actual tested deployment URL before submission.

## Screenshots

Screenshots are not currently stored in this repository. Capture genuine desktop, tablet and mobile screenshots from the running application before final submission.

## Known limitations

- The API key is client-visible because this is a Vite frontend-only learning project.
- Weather data depends on OpenWeatherMap availability, API-key activation and rate limits.
- No automated tests are included.
- Deployment and cross-device browser checks must be completed before submission.
