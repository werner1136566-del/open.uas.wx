# open.uas.wx

A lightweight, mobile-first Progressive Web App (PWA) for drone and UAS flight weather planning—focused on hourly **Forecast**, multi-altitude **Wind Profile**, **Map Pin Drop**, and **Wind Compass & Stats**.

---

## How the Forecast Backend Works

`open.uas.wx` has **no custom backend server, proxy, or proprietary weather database**. Everything runs client-side in your browser and pulls data directly from public, scientific weather and space-weather APIs over HTTPS.

### 1. Primary Weather & Altitude Data (Open-Meteo)

All atmospheric, wind, precipitation, cloud, and visibility data comes directly from the **Open-Meteo Forecast API**:

```text
https://api.open-meteo.com/v1/forecast
```

When you select a location (via GPS, search, or map pin drop), the app requests 7 days of hourly data (`wind_speed_unit=ms`, `timezone=auto`) for these exact variables:

| Category | API Variables Requested |
| :--- | :--- |
| **Wind Speed & Direction** | `wind_speed_10m`, `wind_speed_80m`, `wind_speed_120m`, `wind_speed_180m` + matching `wind_direction_*` |
| **Surface Gusts** | `wind_gusts_10m` |
| **Temperature** | `temperature_2m`, `temperature_80m`, `temperature_120m`, `temperature_180m` |
| **Precipitation** | `precipitation_probability` (%), `precipitation` (mm/h), `weather_code` (WMO code) |
| **Sky & Visibility** | `cloud_cover` (%), `visibility` (meters, converted to km) |

#### Selectable Weather Models
Using the model selector in the top bar, you can switch between four Open-Meteo model feeds at any time:

- **Auto (`best_match`)**: Open-Meteo's automatic blend, which selects the highest-resolution model available for your coordinates and forecast lead time.
- **ECMWF (`ecmwf_ifs025`)**: European Centre for Medium-Range Weather Forecasts IFS global model.
- **GFS (`gfs_seamless`)**: NOAA Global Forecast System.
- **ICON (`icon_seamless`)**: DWD (German Weather Service) ICON model.

---

### 2. How Altitude Wind, Gusts & Temperature Are Calculated

Because numerical weather models output data at fixed heights (`2m/10m`, `80m`, `120m`, `180m`) rather than every drone altitude (`ground` to `915m`), `open.uas.wx` computes intermediate heights (`15m`, `23m`, `30m`, `45m`, `50m`, `60m`, `75m`, `90m`, `150m`, `230m`, `305m`, etc.) as follows:

1. **Between `10m` and `180m` (Direct Model Interpolation)**
   - Wind speed and temperature are linearly interpolated between the nearest Open-Meteo model levels (`10m ↔ 80m ↔ 120m ↔ 180m`).
   - Wind direction uses shortest-arc angular interpolation so directions wrapping across `360° / 0°` never jump the wrong way.
2. **Below `10m` (`ground` to `10m`)**
   - Wind speed tapers smoothly from `0.72 × wind_10m` at ground level up to `1.0 × wind_10m` at `10m`, using `temperature_2m` and `wind_direction_10m`.
3. **Above `180m` (`180m` to `915m`)**
   - Wind speed is extrapolated using the standard **Hellman power law** (`wind_180m × (alt / 180)^0.14`).
   - Temperature decreases using the standard atmospheric lapse rate (`-0.65°C` per `100m` above `180m`).
4. **Gusts at Altitude**
   - Surface gust factor is derived directly from Open-Meteo (`gustRatio = wind_gusts_10m / wind_speed_10m`, clamped between `1.15` and `2.10`).
   - At higher altitudes, mechanical surface turbulence diminishes slightly, modeled as:
     `gust = wind × (1 + (gustRatio - 1) × max(0.55, 1 - altM / 900))`.
5. **Wind Direction Convention (`From` vs `To`)**
   - Meteorological APIs report the direction wind is blowing **from** (`0°` = North, `90°` = East, `180°` = South, `270°` = West).
   - Table arrows (`↓`, `↖`, etc.) and the Compass Rose arrowhead point in the direction the wind is blowing **to** (`(degFrom + 180°) % 360°`). The Compass card explicitly labels both `From` and `To`.

---

### 3. Geomagnetic Kp Index (NOAA SWPC)

The **Kp** column is fetched directly from the **NOAA Space Weather Prediction Center (SWPC)**:

```text
https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json
```

NOAA publishes Kp in 3-hour UTC blocks, which `open.uas.wx` maps to each forecast hour.

---

### 4. Location Search, Reverse Geocoding & Map Tiles

- **Place & City Search**: [Open-Meteo Geocoding API](https://geocoding-api.open-meteo.com/v1/search)
- **Reverse Geocoding (GPS & Map Pin Drop)**: [Komoot Photon](https://photon.komoot.io/reverse)
- **Interactive Map Tiles**: Esri ArcGIS Online (`World_Street_Map` and `World_Imagery` MapServer tiles) rendered with Leaflet.

---

### 5. Offline Fallback Mode

If your device has no internet connection or an API endpoint is temporarily unreachable, the status dot next to `open.uas.wx` turns **amber** and the status bar displays `(offline model)` so you never mistake simulated fallback data for a live forecast. When live data loads successfully, the dot is **green** and the status bar shows `Source: <Model> (Live)`.

---

## Verifying Accuracy Yourself

If you want to audit or cross-check any number shown in the app:

1. **Inspect the Raw API Payload**: Open your browser's Developer Tools (`F12` → **Network** tab) and reload or pick a pin. You can inspect the exact JSON returned by `api.open-meteo.com` and `services.swpc.noaa.gov` with zero server-side modification.
2. **Cross-Check by Model**: Switch `open.uas.wx` to **ECMWF**, **GFS**, or **ICON** and compare directly against [Windy](https://www.windy.com/) or [Open-Meteo](https://open-meteo.com/en/docs) using the same model and coordinates.
3. **Check NOAA Kp Directly**: Compare the Kp column against the [NOAA SWPC Planetary K-index](https://www.spaceweather.gov/products/planetary-k-index) page.

---

## Hosting on GitHub Pages (PWA)

1. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png` to the root of a public GitHub repository.
2. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. Open your GitHub Pages URL on Android (Chrome) or Desktop to install it as a standalone web app, or use **Share → Add to Home Screen** on iOS Safari.
