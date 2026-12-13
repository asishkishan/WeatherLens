# Atmos360 — Beyond the Forecast
A static, responsive classroom weather dashboard. All files are in the root. No dependencies, server, API key or database. Default city Mumbai; all weather values fetched from APIs, not hardcoded.

## Deploy
1. Extract the ZIP. Create a GitHub repository and upload index.html, style.css, app.js, README.md and vercel.json to its root.
2. In Vercel select Add New > Project and import the repository. Framework: Other. Root: ./ . Output: . (or leave the static default). No build or install command. No environment variables.
3. Deploy. Open the HTTPS URL and search a city, choose the correct match, and check its report. GPS requires permission and HTTPS/localhost.

## Free API integration (already configured in app.js)
- https://open-meteo.com/en/docs — forecast endpoint api.open-meteo.com/v1/forecast
- https://open-meteo.com/en/docs/geocoding-api — geocoding-api.open-meteo.com/v1/search
- https://open-meteo.com/en/docs/air-quality-api — air-quality-api.open-meteo.com/v1/air-quality
- Wikipedia and Wikimedia Commons Action APIs for city photos, with coordinate checks, free-license filtering and author/license/source link. Unavailable photos fall back to a gradient; not every city has a usable photo. Images are not current weather photographs.
No account or key is necessary for the Open-Meteo non-commercial free tier; check https://open-meteo.com/en/terms for limits and terms (up to 10,000 calls/day, additional limits apply). Attribution: Open-Meteo and CAMS ENSEMBLE; photo attribution in the UI. Data is model-derived, not a live sensor feed. The app requests fresh data on city selection, manual refresh and every 15 minutes while visible. If refresh fails, earlier in-memory values are marked stale. AQI may be unavailable. No official weather warnings.

## Features
City and postal-code search with disambiguation; GPS; temperature units; favorites stored on this browser; 24-hour and 7-day forecasts; temperature trend; daily rain bars; AQI and PM; sunrise and sunset times; rule-based guidance; city comparison; CSV and PNG current-weather card; rain/snow animations and reduced-motion support. CSV always uses Celsius. PNG is a summary card, not a full-page screenshot. GPS uses coordinates rather than reverse geocoding. No historical weather, radar map or official alerts in this release.

## Customize
Edit CSS variables in style.css; default location and refresh interval in app.js; branding in index.html. All APIs are browser-side HTTPS requests. No secrets should be added to this repository. Third-party services receive the searched location or coordinates. Browser storage saves favorites and last location locally.

## Test after deploying
Check city search (including same-name locations), GPS permission denied, units, saved cities, comparison, exports, network failures, photos and mobile layout. API calls depend on external provider availability and limits.
