# 🌦️ Vue Weather App

A reactive single-page application (SPA) built with **Vue.js** that fetches the user’s geolocation from their IP address and displays current weather conditions and a 5-day forecast. The app leverages **Abstract API** for IP geolocation and **OpenWeatherMap API** for weather data.

---

## 🚀 Features

- **Reactive SPA with Vue.js**
  - Built with Vue’s reactivity system for seamless updates
  - Uses conditional rendering to show loading states and error handling
- **Geolocation via Abstract API**
  - Retrieves the user’s latitude, longitude, city, state/province, and country
- **Weather Data via OpenWeatherMap**
  - Current weather conditions:
    - Human-readable timestamp
    - Temperature (°F)
    - Daily high and low temperatures
    - Sky conditions (clear, cloudy, rainy, etc.)
    - Humidity (%)
    - Pressure (hPa)
  - 5-day / 3-hour forecast:
    - 40 forecast blocks with full weather data
    - Clickable forecast states: **likely**, **unlikely**, **neutral**
    - Real-time counter of forecast states (always totals 40)
- **Robust Error Handling**
  - Promise chaining with graceful error messages
  - Handles API/network failures
- **UI/UX Enhancements**
  - Visual feedback with distinct styles for forecast states
  - Dynamic loading messages during API requests
  - Works on both Chrome and Firefox

---

## 🛠️ Tech Stack

- **Frontend**: Vue.js (SPA, lifecycle hooks, reactivity system)
- **APIs**:
  - [Abstract API](https://www.abstractapi.com/ip-geolocation-api) – IP Geolocation
  - [OpenWeatherMap](https://openweathermap.org/api) – Current Weather & Forecast
- **Other**:
  - Fetch API for async requests
  - Promise chaining (no callback hell)
  - HTML & CSS for layout and styling

---

## Run the Program
- Simply download the project from github and open `script.js` in a web browser!