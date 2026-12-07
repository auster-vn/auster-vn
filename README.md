# Chau Phu Tran

I build data products for the Vietnamese tech job market and for local weather analysis. My work spans data ingestion, analytical modeling, APIs and interactive maps. [Portfolio](https://auster-vn.github.io/)

## Featured projects

**[JobRadar VN](https://github.com/auster-vn/JobRadar)** turns tech job postings into comparable salary ranges and skill trends. I use Python to normalize listings, dbt to build analytics tables and XGBoost to estimate salary ranges. [Try the demo](https://jobradar-demo.vercel.app/) · [Architecture](https://github.com/auster-vn/JobRadar/blob/main/docs/architecture.md)

**[GeoWeather](https://github.com/auster-vn/geoWeather)** maps local weather observations and answers follow-up questions in Vietnamese about a selected location. H3 indexes observations by area, PostGIS and TimescaleDB store spatial and time-series data, and WebSocket updates feed a MapLibre map.

## Project stats

| Project | Result | What was measured |
| --- | --- | --- |
| JobRadar VN | 11.88% model error vs. 19.27% baseline | Mean absolute percentage error on a frozen TopCV holdout of 69 rows across 6 segments. The baseline uses the training median. [Evaluation](https://github.com/auster-vn/JobRadar/blob/main/docs/completion_audit.md) |
| JobRadar VN | 32 of 32 dbt nodes passed | Build result recorded in the project’s [completion audit](https://github.com/auster-vn/JobRadar/blob/main/docs/completion_audit.md). |
| GeoWeather | 4 map resolutions | H3 levels 4 through 7 let the map change detail with zoom. [Implementation overview](https://github.com/auster-vn/geoWeather#readme) |

## Skills in practice

| Area | What I use it for |
| --- | --- |
| Data engineering | Python, SQL, PostgreSQL and dbt for ingestion, normalization and analytics in JobRadar. |
| Applied ML | XGBoost quantile regression for salary estimates and holdout evaluation against a simple baseline. |
| Geospatial systems | H3, PostGIS and TimescaleDB for indexing locations, querying nearby observations and storing weather history. |
| APIs and visualization | FastAPI for data services, Redis and WebSockets for weather updates, and MapLibre GL for the interactive map. |

Other work includes [NutriLens AI](https://github.com/auster-vn/NutriLens-AI) for nutrition questions with cited sources and [Spotify AI Pipeline](https://github.com/auster-vn/Spotify-AI-Pipeline) for listening-history analytics.
