# 🌍 TravelBuddy

Plan your trips with confidence — get real-time weather, local time, currency exchange rates, 30-day forecasts, and nearby landmarks for **any city in the world**.

🔗 **Live Demo:** [https://travelbuddy-o6ku.onrender.com](https://travelbuddy-o6ku.onrender.com)

---

## Features

- 🔎 **Search by city name** — worldwide support (Tokyo, Toronto, Mumbai, etc.)
- 🌤️ **Current Weather Info** — temperature, humidity, wind speed, and more
- 🕒 **Timezone & Population** — basic city info with real-time data
- 💱 **Currency Exchange Rate** — shows rate from local currency to CAD
- 📅 **30-Day Forecast** — extended future weather data (OpenWeatherMap)
- 🏛️ **Nearby Landmarks** — highlights popular places around the city

---

## Tech Stack

- **Backend:** Node.js, Express
- **Templating Engine:** Pug
- **Styling:** CSS (responsive and modern UI)
- **APIs Used:**
  - 🌍 [GeoDB Cities API](https://rapidapi.com/wirefreethought/api/geodb-cities/)
  - 🌤️ [OpenWeatherMap API](https://openweathermap.org/)
  - 💱 [Apilayer Exchange Rates API](https://apilayer.com/marketplace/exchangerates_data-api)
  - 📍 [Geoapify Places API](https://www.geoapify.com/places-api)

---

## How It Works

1. User enters a city name.
2. The app fetches:
   - City info using **GeoDB**
   - Current weather + 30-day forecast from **OpenWeatherMap**
   - Currency exchange to CAD using **Apilayer**
   - Local landmarks via **Geoapify**
3. All data is displayed beautifully in one result dashboard.

---

## .env Configuration

Copy `.env.example` to `.env` and add your own API keys. `.env` is ignored by Git, so real keys stay on your computer.

```env
# 🌤 OpenWeatherMap API Key
WEATHER_API_KEY=your_openweathermap_key

# 🌍 GeoDB Cities API via RapidAPI
RAPIDAPI_KEY=your_rapidapi_key

# 💱 Exchange Rate API (via Apilayer)
EXCHANGE_API_KEY=your_apilayer_key

# 📍 Geoapify API Key (for landmarks)
GEOAPIFY_KEY=your_geoapify_key
```

## Clone the repository

```bash
git clone https://github.com/oyemahak/travelbuddy.git
cd travelbuddy

# Install dependencies
npm install

# Copy the example file, then add your API keys to .env
cp .env.example .env

# Start the server
npm start

# Visit http://localhost:3000
```

## Contact

Made with 💙 by [Mahak Patel](https://www.linkedin.com/in/mahak-patel-167640150)

Feel free to connect or reach out via:

- ✉️ Email: [mahakpateluux@gmail.com](mailto:mahakpateluux@gmail.com)
- 🌐 Portfolio: [https://mahak-patel.vercel.app](https://mahak-patel.vercel.app)
- 📱 Phone: +1 (647) 285-9293

## 📬 Contact

Made with 💙 by [Mahak Patel](https://www.linkedin.com/in/mahak-patel-167640150)

Feel free to connect or reach out via:

- ✉️ Email: [mahakpateluux@gmail.com](mailto:mahakpateluux@gmail.com)