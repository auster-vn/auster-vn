<h1 align="center">Chau Phu Tran</h1>
<p align="center"><strong>Data engineering · Applied machine learning · Geospatial systems</strong></p>
<p align="center"><a href="https://auster-vn.github.io/">Portfolio</a> · <a href="https://jobradar-demo.vercel.app/">JobRadar demo</a></p>

I turn Vietnamese job listings into salary benchmarks and weather observations into maps you can query in Vietnamese.

## Selected projects

### [JobRadar VN](https://github.com/auster-vn/JobRadar) · Tech salaries and hiring trends

Job titles and salary ranges vary across Vietnamese job boards. JobRadar normalizes the listings so people can compare pay for similar roles and see which skills employers ask for.

- **Salary estimates.** On 69 held-out TopCV records across six segments, the XGBoost model achieved **11.88% mean absolute percentage error**, compared with **19.27%** for the training-median baseline. [Evaluation and limitations](https://github.com/auster-vn/JobRadar/blob/main/docs/completion_audit.md)
- **Analytics pipeline.** All **32 dbt nodes** passed in the documented build that produces the market analytics tables. [Architecture](https://github.com/auster-vn/JobRadar/blob/main/docs/architecture.md)

### [GeoWeather](https://github.com/auster-vn/geoWeather) · Local weather and interactive maps

Select a location to see nearby weather observations, then ask a follow-up question in Vietnamese. The assistant keeps track of the location while the map receives updates over WebSockets.

- **Spatial indexing.** The API calculates H3 cells at **resolutions 4 and 7** for each location lookup. [Weather API](https://github.com/auster-vn/geoWeather/blob/main/apps/api/routers/weather.py)
- **Regional trends.** The streaming job groups observations into **one-hour windows** by resolution-4 cell, so a region can be compared over time. [Aggregation logic](https://github.com/auster-vn/geoWeather/blob/main/services/streaming/jobs/aggregate_job.py)

## Skills in practice

| Area | Tools | Application |
| --- | --- | --- |
| Data engineering | Python, SQL, dbt | Normalize job postings and build tables for salary and skill trends. |
| Applied ML | XGBoost | Estimate salary ranges with quantile regression and evaluate them on held-out listings. |
| Geospatial analytics | H3, PostGIS, TimescaleDB | Find nearby observations and aggregate weather by area and hour. |
| APIs and maps | FastAPI, Redis, WebSockets, MapLibre GL | Serve location queries and stream weather updates to an interactive map. |

**Other projects** · [NutriLens AI](https://github.com/auster-vn/NutriLens-AI) for food-label analysis and nutrition answers with citations · [Spotify AI Pipeline](https://github.com/auster-vn/Spotify-AI-Pipeline) for listening-history analytics and playlist search.
