# AirLens

**Which is the most livable city in Vietnam in terms of air quality?**

An interactive dashboard of hourly PM2.5 and weather for nine Vietnamese cities (Hanoi, Ho Chi Minh City, Hai Phong, Da Nang, Can Tho, Hue, Dong Nai, Quang Ninh, Bac Ninh), `2023-01-01` to `2026-11-30`, Vietnam time (`UTC+7`). Values are modelled output (CAMS, ECMWF), not street sensors.

## How to run

You need Python 3. The dashboard has no dependencies and no build step, and its data is already in `data/dashboard/`.

```bash
git clone https://github.com/oct1st68/Airlens.git
cd Airlens
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Use a local server: opening `index.html` as a `file://` page does not work because the browser blocks the data requests.

Click **Guided tour** in the header for a walkthrough.

### Rebuild the data (optional)

Step 01 downloads from the Open-Meteo APIs, so it needs internet. Run from the project root:

```bash
pip install -r requirements.txt
python3 scripts/01_collect_data.py
python3 scripts/02_inspect_raw.py
python3 scripts/03_clean_merge.py
python3 scripts/04_process_stats.py
python3 scripts/05_export_dashboard.py
```

### Tests

```bash
pytest
```

## Project layout

```text
index.html        page
front/            dashboard code (see front/README.md)
scripts/          data pipeline, steps 01 to 05
data/dashboard/   CSVs the dashboard reads
data/raw, clean, processed/   pipeline stages
docs/             source notes and data reports
tests/            pipeline tests
```

## Data

Air quality: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) (Copernicus CAMS). Weather: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ECMWF reanalysis). Open-Meteo data is CC BY 4.0. Province outlines: Nguyễn Duy Liêm (2025), Vietnam GIS Data.
