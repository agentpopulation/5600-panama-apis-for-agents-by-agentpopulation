<p align="center"><img src="assets/banner.svg" width="100%" alt="Panama: 5,650 API endpoints for AI agents. agentpopulation.com."></p>

# Panama API endpoints

**5,650 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 37 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Panama_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,650.

Selection rule: rows where `country` is `PA` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Panama_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,650 |
| `data/Panama_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Panama_API_Services_AgentPopulation.csv` | 37 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Universidad Tecnológica de Panamá (ArcGIS Online) | services6.arcgis.com | 1,951 |
| Universidad de Panamá (ArcGIS Online) | services6.arcgis.com | 1,747 |
| Mercadeo Técnico - Esri Panamá (ArcGIS Online) | services6.arcgis.com | 390 |
| Florida State University - Panama (ArcGIS Online) | services8.arcgis.com | 320 |
| Esri Panamá Programa de Educación (ArcGIS Online) | services7.arcgis.com | 268 |
| London & Regional Panama (ArcGIS Online) | services9.arcgis.com | 181 |
| Servicios de Entrenamiento Esri Panamá, S.A. (ArcGIS Online) | services3.arcgis.com | 105 |
| Esri Panamá ONG´s, Agencias Globales y Banca Multilat. (ArcGIS Online) | services5.arcgis.com | 93 |
| Semillero de Innovación Geográfica del Istmo de Panamá (ArcGIS Online) | services5.arcgis.com | 76 |
| ASEC, Inc. (ArcGIS Online) | services8.arcgis.com | 67 |

## Examples

- [Reporte de agua Panama](https://services6.arcgis.com/g8UFRtSVbIQ13QqQ/arcgis/rest/services/Reporte_de_agua_Panama/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Tecnológica de Panamá (ArcGIS Online) · 2026-12-17
- [CORRG SAN MIGUELITO](https://services6.arcgis.com/g8UFRtSVbIQ13QqQ/arcgis/rest/services/Mapa_e_Inventario_de_Instalaciones_Deportivas_San_Miguelito_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Tecnológica de Panamá (ArcGIS Online) · 2026-12-17
- [Talleres Módulo SIG - Club Ecológico fieldworker](https://services7.arcgis.com/BBr2ruK5unTgrH8y/arcgis/rest/services/survey123_b6d396b880474385b77a217f681635d6_fieldworker/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri Panamá Programa de Educación (ArcGIS Online) · 2026-12-17
- [Soná](https://services6.arcgis.com/g8UFRtSVbIQ13QqQ/arcgis/rest/services/DATA_SON%C3%81/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Tecnológica de Panamá (ArcGIS Online) · 2026-12-17
- [BARRIOS POBLADOS](https://services6.arcgis.com/g8UFRtSVbIQ13QqQ/arcgis/rest/services/mapa_de_barrios_guadalupe/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Universidad Tecnológica de Panamá (ArcGIS Online) · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,650.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
