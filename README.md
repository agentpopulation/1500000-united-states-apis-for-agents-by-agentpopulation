<p align="center"><img src="assets/banner.svg" width="100%" alt="United States: 1,525,945 API endpoints for AI agents. agentpopulation.com."></p>

# United States API endpoints

**1,525,945 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 6,801 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/United_States_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,525,945.

Selection rule: rows where `country` is `US` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/United_States_API_Endpoints_AgentPopulation_part01.csv.gz` | 500,000 |
| `data/United_States_API_Endpoints_AgentPopulation_part02.csv.gz` | 500,000 |
| `data/United_States_API_Endpoints_AgentPopulation_part03.csv.gz` | 500,000 |
| `data/United_States_API_Endpoints_AgentPopulation_part04.csv.gz` | 25,945 |
| `data/United_States_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/United_States_API_Services_AgentPopulation.csv` | 6,801 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| University of Illinois (ArcGIS Online) | services.arcgis.com | 17,717 |
| Indiana University (ArcGIS Online) | services.arcgis.com | 17,360 |
| University of Arizona GIS (ArcGIS Online) | services1.arcgis.com | 17,323 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 17,193 |
| Virginia Tech (ArcGIS Online) | services2.arcgis.com | 17,070 |
| Austin Community College GIS (ArcGIS Online) | services.arcgis.com | 16,247 |
| Clemson University (ArcGIS Online) | services1.arcgis.com | 15,630 |
| University of California, Santa Barbara (ArcGIS Online) | services1.arcgis.com | 15,167 |
| Arizona State University (ArcGIS Online) | services3.arcgis.com | 15,019 |
| Temple University (ArcGIS Online) | services.arcgis.com | 13,754 |

## Examples

- [BLM CA Wilderness Study Areas](https://gis.blm.gov/caarcgis/rest/services/NCL/BLM_CA_WildernessStudyAreas/FeatureServer/0/metadata) · gis.blm.gov · 2026-12-16
- [Aviation Emissions by Country](https://services5.arcgis.com/JNsV9gwtc6W7wYcK/arcgis/rest/services/Aviation%20Emissions%20by%20Country/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Keene State College Geography (ArcGIS Online) · 2026-12-17
- [StateBoundaries Project](https://services1.arcgis.com/kkX9mRo34fTGAX96/arcgis/rest/services/CHIP_CDC_Addressed_Public_Health_Emergencies_WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University of Wisconsin-Stevens Point (ArcGIS Online) · 2026-12-18
- [30 min DrivingTraffic SamNuunAlabamaSt](https://services1.arcgis.com/Ug5xGQbHsD8zuZzM/arcgis/rest/services/Current_Amtrak_Stations_WFL1/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Georgia Association of Regional Commissions (ArcGIS Online) · 2026-12-19
- [Cancelled Projects](https://data.cityofnewyork.us/api/v3/views/cwqt-nvfg/query.json?accessType=DOWNLOAD) · data.cityofnewyork.us · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,471,553, csv 26,241, xml 20,853, geojson 7,232, gbfs 64, gtfs 2.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
