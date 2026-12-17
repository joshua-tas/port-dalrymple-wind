# Port Dalrymple wind

**Live site: <https://joshua-tas.github.io/port-dalrymple-wind/>**

Live wind map for Port Dalrymple and the Tamar River, Tasmania (Low Head, George Town, Bell Bay, Launceston): an arrow for every station pointing downwind, the speed in knots above it, coloured white → blue (14 kn) → red (28+ kn).
Tap a station for the average, gust and direction with a 24-hour and a last-hour graph. Layers can be switched on and off from the **Layers** button.
It also shows the Low Head tide gauge (measured against predicted height).

On an iPhone: open the link in Safari → Share → **Add to Home Screen** for a full-screen app.

## Data sources

| Layer | Source | Access | Update |
|---|---|---|---|
| TasPorts wind – Low Head, Port Admin, Berth 6, Long Reach | [TasPorts Bell Bay](https://metocean.tasports.com.au/bellbay-standby) (REMS API) | live in the browser | ~1 min |
| Low Head tide gauge | TasPorts Bell Bay | live in the browser | ~10 min |
| BOM stations – Low Head, Launceston (Ti Tree Bend), Launceston Airport | [Bureau of Meteorology](https://www.bom.gov.au/tas/observations/tasall.shtml) | fetched by the Action | half-hourly |
| Open-Meteo wind model grid (7 points) | [Open-Meteo](https://open-meteo.com/) | live in the browser | hourly (model) |

Not included: Bell Bay has no current meters; the TasPorts "Low Head BOM" feed duplicates the BOM station; Weather Underground needs a personal API key.
TasPorts station positions were read from the TasPorts Bell Bay map page; BOM positions are approximate.

Readings are the property of the organisations above; this project only displays them. Model layers are estimates, not measurements.

## How it works

- Static site (`index.html`, no server). Everything specific to this place is in [`config/site.json`](config/site.json): stations, positions, map centre, time zone.
- A GitHub Action ([`update-wind.yml`](.github/workflows/update-wind.yml)) samples the sources about every 5 minutes. It runs for ~55 minutes and then starts itself again; the 30-minute cron line is only a safety net.
- Sources that block browsers (e.g. BOM) are fetched by the Action into `data/*.json`; sources with open access are read live in the browser.

## Historical data

Every reading is stored in [`data/log/`](data/log/) as one CSV per local day (`YYYY-MM-DD.csv`, time zone Australia/Hobart for the day boundary):

`time_utc,source,id,name,lat,lon,kn,gust_kn,dir_deg`

Direction is where the wind blows **from**, in degrees. Sources: `bom`, `rems_wind`, `rems_tide` (the `kn` column holds the measured height in metres and `gust_kn` the predicted height), `openmeteo` (model). Rows are de-duplicated, so gaps fill in when a source catches up. The Layers panel on the site lists the days and links to each file.

## Run locally

```
python3 -m http.server 8000      # then open http://127.0.0.1:8000
bash scripts/log-data.sh         # fetch + log once (needs curl and jq)
```

## Other sites in this family

- [Corio Bay wind](https://joshua-tas.github.io/corio-bay-wind/) – Geelong, Victoria
- [Derwent / Hobart wind](https://joshua-tas.github.io/derwent-wind/) – Tasmania
- [Port Phillip wind](https://joshua-tas.github.io/port-phillip-wind/) – Port Phillip Bay, Victoria
