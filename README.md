# Grenada — OpenStreetMap places and cities

The named places and the cities of **Grenada** (GD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,193 places in 1 part(s) of this repository
- 145 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 44 transport stops and 2 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **8 towns** and 137 smaller settlements, 145 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Calivigny | town | 12.0167 | -61.7249 |
| Gouyave | town | 12.1665 | -61.7297 |
| Grand Anse | town | 12.0240 | -61.7571 |
| Grenville | town | 12.1228 | -61.6225 |
| Hillsborough | town | 12.4833 | -61.4568 |
| Sauteurs | town | 12.2251 | -61.6380 |
| St. George's | town | 12.0535 | -61.7518 |
| Victoria | town | 12.1952 | -61.7051 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
