# Weather Application (React)

Front-end weather app built with React, using the [OpenWeatherMap](https://openweathermap.org/) API.

## Features

- **Current Weather** — Search by city or ZIP for current conditions, feels-like, humidity, wind, pressure, visibility.
- **Weather History** — Not included in OpenWeatherMap’s free plan; the app shows an explanation and links to upgrade.
- **Forecast** — 5-day forecast (3-hour steps) with daily min/max and conditions.
- **More (API)** — Sunrise and sunset from current weather.

## How to get the OpenWeatherMap API key

1. **Sign up**  
   Go to **[https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up)** and create an account (email + password).

2. **Verify your email**  
   Open the confirmation email from OpenWeatherMap and click the link to verify.

3. **Get your API key**  
   - Log in at **[https://home.openweathermap.org](https://home.openweathermap.org)**  
   - Open **API keys**: [https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)  
   - You’ll see your default key (or create a new one).  
   - **Copy** the key (long string like `a1b2c3d4e5f6...`).

4. **Use it in this app**  
   - In the project folder, copy `.env.example` to `.env`.  
   - Open `.env` and set:
     ```env
     VITE_WEATHER_API_KEY=paste_your_copied_key_here
     ```
   - Save the file and restart the app (`npm run dev`).

The free plan allows about **1,000 calls per day** and includes current weather and 5-day forecast.

## Setup (short)

1. Get your key from [openweathermap.org/api_keys](https://home.openweathermap.org/api_keys) (after sign-up and email verification).
2. Copy `.env.example` to `.env` and set `VITE_WEATHER_API_KEY=your_key`.
3. Run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the URL shown (e.g. http://localhost:5173).

## Build

```bash
npm run build
```

Output is in the `dist` folder. Set `VITE_WEATHER_API_KEY` in your build environment (e.g. CI or hosting) so the key is embedded at build time.
