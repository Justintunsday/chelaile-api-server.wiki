# Chelaile API Wiki

`chelaile-api-server` exposes Chelaile realtime transit capabilities as a **read-only HTTP JSON API**:
line stops, realtime arrivals, nearby stops, keyword search, route geometry, and bus/metro journey planning. No login or account is required.

- Hosted services (previously verified): Cloudflare Workers <https://ts-api.tundrey.com> | Vercel <https://chelaile-api-server.vercel.app>
- Source repository: <https://github.com/Justintunsday/chelaile-api-server>
- Full reference: <https://chelaile-api-docs.tundrey.com/API.html> (GitHub Pages origin: <https://justintunsday.github.io/chelaile-api-server/API.html>)
- Static data (jsDelivr): <https://cdn.jsdelivr.net/gh/Justintunsday/chelaile-api-server@main/data/cities.json>

## Get started in 30 seconds

```bash
# Health check
curl "https://ts-api.tundrey.com/v1/health"

# Search for bus 71 in Shanghai.
curl "https://ts-api.tundrey.com/v1/search?city_id=034&keyword=71"

# Check when bus 71 will arrive at Xizang Middle Road.
curl "https://ts-api.tundrey.com/v1/lines/realtime?city_id=034&line_id=21283603183&target_order=2&station_id=021-15232&lat=31.2304&lng=121.4737"
```

Open the URLs in a browser to view the JSON responses.

## Endpoint overview

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/health` | Liveness probe |
| `GET /v1/cities` | Supported cities (12 popular by default in the example; `hot_only=false` for all 480 in that snapshot) |
| `GET /v1/cities/config` | City refresh intervals and display settings |
| `GET /v1/reverse-geocode` | WGS-84 coordinates → address in Chinese |
| `GET /v1/my-location` | City-level IP geolocation |
| `GET /v1/search` | Keyword search across lines, stops, and POIs |
| `GET /v1/search/more` | Paginated additional results for a category |
| `GET /v1/stops/nearby` | Nearby stops and realtime arrivals |
| `GET /v1/stops/detail` | All lines at a stop, live buses, and nearby metro services |
| `GET /v1/lines/detail` | Complete stop list and current buses (metro lines unsupported) |
| `GET /v1/lines/route` | Route geometry for maps |
| `GET /v1/lines/realtime` | Realtime ETA at a target stop |
| `GET /v1/lines/buses` | Nearest arriving buses |
| `GET /v1/lines/timetable` | Individual departure times, where available |
| `GET /v1/lines/refresh` | Batch refresh of (line, stop) pairs |
| `GET /v1/transit/plan` | Bus and metro journey planning |

All endpoints use `/v1`, accept `GET`, and return UTF-8 JSON. `GET /` returns the endpoint index.

## Two common workflows

**Check when your bus will arrive**

1. `GET /v1/stops/nearby?city_id=034&lat=<WGS-latitude>&lng=<WGS-longitude>&limit=5`
2. Read `lineId`, `targetOrder`, and `targetStationId` from `stops[].lines[]`.
3. `GET /v1/lines/realtime?city_id=034&line_id=...&target_order=...&station_id=...&lat=...&lng=...`
4. Read the nearest bus's `buses[].eta.travelTime` (seconds) or `eta.displayTime` (`HH:MM`).

**Plan a journey**

1. `GET /v1/search?city_id=034&keyword=<destination-name>`; read `pois[0].lat/lng` (GCJ-02).
2. `GET /v1/transit/plan?city_id=034&origin_name=...&origin_lat=...&origin_lng=...&dest_name=...&dest_lat=...&dest_lng=...&strategy=0`

## Wiki contents

- [Quick start](Quick-Start): call hosted services, run locally, or deploy.
- [API reference](API-Reference): parameters, examples, and response structures for all endpoints.
- [Coordinates and fields](Coordinates-and-Fields): WGS-84/GCJ-02, ETA, crowding, and IDs.
- [Deployment and operations](Deployment): environment variables, data hosting, and deployment platforms.
- [FAQ](FAQ): 502/504 errors, metro lines, cold starts, and more.
- [MCP service](MCP): use MCP clients such as Claude.
