BITETIME AUSTRALIA — BUILD 2

INCLUDED
- Mobile-first installable PWA shell for Android/Samsung.
- Australia-wide place search and optional device GPS.
- Seven-day hourly weather forecast: wind, pressure, rain probability.
- Seven-day marine forecast where model data is available: wave height, swell, swell period, modelled sea-level height (tide trend), sea-surface temperature and current speed.
- Ten species-specific heuristic scores and a next-24-hour excellent-window finder.
- Excellent-only (85/100+) notification when the app is open and a forecast is refreshed.
- Service worker and manifest for home-screen installation/offline app shell.

IMPORTANT DATA LIMITATIONS
- Marine API tide trend is inferred from modelled sea_level_height_msl change. It is NOT an official high/low tide prediction and may be inaccurate close to shore. Do not use for navigation.
- For official Australian port tide predictions, consult the Bureau of Meteorology: https://www.bom.gov.au/australia/tides/
- Open-Meteo documents marine wave, sea-level, current and sea-surface-temperature variables here: https://open-meteo.com/en/docs/marine-weather-api
- Scores are heuristic condition indicators, not scientifically validated catch probabilities. Species preferences vary by region, season, habitat, technique and local regulations.
- Forecast marine coverage may be unavailable at inland locations or some coastal grid cells. Missing marine data caps scores below Excellent rather than treating missing data as favourable.
- Notifications in this build are foreground-only. Reliable notifications while the app is closed require HTTPS hosting, a push subscription flow, server-side scheduled checks, and a push provider/service worker integration.
- No native APK or Play Store package is included. This is a PWA starter that can be installed from a deployed HTTPS site in Chrome on Android.

INSTALL
1. Deploy the contents of this folder to an HTTPS static host (for example Cloudflare Pages, Netlify or GitHub Pages).
2. Open the deployed HTTPS address in Chrome on the Samsung.
3. Use Chrome menu > Install app (or Add to Home screen).
4. Allow notifications if desired. In this build they are only evaluated while the app is open and checking a forecast.

DATA ENDPOINTS
- Geocoding: https://geocoding-api.open-meteo.com
- Weather: https://api.open-meteo.com
- Marine: https://marine-api.open-meteo.com
- Official Australian tide predictions: https://www.bom.gov.au/australia/tides/

Open-Meteo requires attribution to Open-Meteo and the underlying data providers. Review current terms before public/commercial release.
