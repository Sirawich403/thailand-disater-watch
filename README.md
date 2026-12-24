# Thailand Disaster Watch

A web app that brings flood, rain, PM2.5 and wildfire information for Thailand together on one map, with an AI chat assistant and a water-level forecasting API.

> **Demo project.** Some data is simulated (see [Data sources](#data-sources)). Do not use it for real emergency decisions.

<!-- Add a screenshot here: ![Dashboard](docs/screenshot.png) -->

## Features

- **Disaster map:** water levels, rainfall, air quality and fire points
- **My Province and Ranking pages:** conditions by province
- **AI chat assistant:** finds data that matches the places in a question and adds it to the Gemini prompt
- **Water-level forecast API:** 12-hour forecast with Prophet, plus a risk level for each station
- **Fire spread estimate:** a rule-based model using wind, humidity and fire intensity
- **Community reports:** saved in Supabase

## Architecture

```mermaid
flowchart LR
  A[ThaiWater, WAQI, NASA] --> B[Nuxt server API]
  B --> C[Vue dashboard]
  B --> D[AI chat with Gemini]
  D --> C
  B <--> F[(Supabase reports)]
  B --> E[Flask forecast API with Prophet]
```

The forecast API currently runs as a separate service. The dashboard does not call it yet.

## Data sources

| Data | Source | Status |
|---|---|---|
| Water level and rainfall | ThaiWater | Live. Water level falls back to simulated data if the API fails |
| Air quality | WAQI | Live |
| World fires | NASA FIRMS | Live |
| Fires in Thailand | Sample data | Simulated |
| Station history used for forecasts | Sample data | Simulated |

## Getting started

### Web app

```bash
git clone https://github.com/Sirawich403/thailand-disater-watch.git
cd thailand-disater-watch/frontend
npm install
```

Create `frontend/.env`:

```env
SUPABASE_URL=
SUPABASE_KEY=
FIRMS_MAP_KEY=
OPENWEATHER_API_KEY=
AQICN_API_TOKEN=
GEMINI_API_TOKEN=
```

Then run:

```bash
npm run dev
```

Open http://localhost:3000

### Forecast API

In a second terminal, from the project root:

```bash
cd ai-engine
pip install -r requirements.txt
python app.py
```

With the web app running, try http://localhost:5000/predict/S002

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/predict/<station_id>` | Forecast for S001, S002 or S003 |
| POST | `/predict` | Forecast from your own data |

## Known limitations

- Forecast accuracy has not been measured against real water-level data.
- The `confidence` value is a fixed formula based on hours ahead. It is not a probability from the model.
- The fire spread model is a simple heuristic and its wind direction handling needs correcting.
- The chat assistant can describe an area as normal when no data was found.

## Next steps

- [ ] Backtest forecasts and report MAE and RMSE against a simple baseline
- [ ] Connect the dashboard to the forecast API
- [ ] Make the assistant say "no data" when nothing was found
- [ ] Correct the wind direction
- [ ] Add Docker
