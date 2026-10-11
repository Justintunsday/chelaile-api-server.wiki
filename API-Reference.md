# API reference

- Base URL (replace with your domain for self-hosted deployments): `https://ts-api.tundrey.com`
- All endpoints use `GET` and return UTF-8 JSON.
- Endpoint index: `GET /` or `GET /v1`
- Times use Beijing time (UTC+8); distances are in meters and durations in seconds.
- Chinese place names, line names, and status values in examples are preserved as returned by the upstream.

## General conventions

### Authentication (optional)

Disabled by default. If `API_KEY` is set during deployment, all `/v1/*` requests must include one of these credentials:

| Method | Example |
| --- | --- |
| `X-API-Key` header | `curl -H "X-API-Key: <key>" ...` |
| Bearer Token | `curl -H "Authorization: Bearer <key>" ...` |
| Query parameter | `curl "...?key=<key>"` |

### Error format

```json
{
  "error": {
    "code": "invalid_params",
    "message": "One or more request parameters are invalid.",
    "details": [{ "param": "lat", "message": "must be a decimal number, e.g. '31.230416'" }]
  }
}
```

| HTTP | code | Description |
| --- | --- | --- |
| 400 | `invalid_params` | Missing, malformed, or out-of-range parameters |
| 401 | `unauthorized` | API key authentication is enabled, but the key is missing or invalid |
| 403 | `origin_not_allowed` | Origin is not in the CORS allowlist |
| 404 | `not_found` | Unknown path |
| 405 | `method_not_allowed` | Method other than GET/HEAD/OPTIONS |
| 429 | `rate_limited` | Rate limit exceeded (response includes `Retry-After: 60`) |
| 502 | `upstream_error` | Unexpected or unparseable upstream response |
| 504 | `upstream_timeout` | Upstream timeout (15 seconds by default) |

### CORS and rate limiting

- `Access-Control-Allow-Origin: *` allows browser clients to call the API by default.
- Optional per-IP rate limiting is available through `RATE_LIMIT_PER_MINUTE`.

### Caching

| Endpoint | `Cache-Control` |
| --- | --- |
| `/v1/cities` | `public, max-age=3600` (`no-store` when `live=true`) |
| `/v1/cities/config` | `public, max-age=600` |
| `/v1/reverse-geocode` | `public, max-age=86400` |
| `/v1/lines/route` | `public, max-age=86400` |
| `/v1/lines/timetable` | `public, max-age=3600` |
| Realtime endpoints | `no-store` |

See [Coordinates and fields](Coordinates-and-Fields) for WGS-84/GCJ-02 conventions and field meanings.

---

## Basic information

### GET /v1/health

Liveness probe. No parameters.

```json
{
  "status": "ok",
  "name": "chelaile-api",
  "version": "2.0.0",
  "time": "2026-09-14T11:00:00.000Z",
  "uptimeSeconds": 42
}
```

### GET /v1/cities

Lists supported cities. Reads a static dataset (GitHub/jsDelivr or a local file) by default to avoid upstream requests.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hot_only` | boolean | `true` | Popular cities only (12 in the example dataset); `false` returns all 480 in that snapshot |
| `live` | boolean | `false` | When `true`, bypass the dataset and query the upstream directly |

Boolean parameters accept `true/false` and `1/0`.

```json
{
  "origin": "github",
  "updatedAt": "2026-09-14T08:54:05.173Z",
  "hotOnly": true,
  "count": 12,
  "total": 480,
  "cities": [
    { "cityId": "034", "cityName": "上海", "pinyin": "ShangHai", "supportSubway": true, "hot": true }
  ]
}
```

`origin` values: `github` (CDN/repository), `file` (local file), or `upstream` (live upstream).

### GET /v1/cities/config

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID, e.g. `034` |

```json
{
  "maxInterval": 30,
  "arrivingStationLimitSeconds": 180,
  "busDisplayConfig": { "lineDetail": "time#order#distance", "other": "time#order" }
}
```

---

## Geolocation

### GET /v1/reverse-geocode

WGS-84 latitude/longitude → address in Chinese.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number string | Yes | WGS-84 latitude |
| `lng` | number string | Yes | WGS-84 longitude |

```json
{
  "formatted": "上海市黄浦区南京东路街道延安高架路凯迪拉克·上海音乐厅",
  "province": "上海市",
  "city": "上海市",
  "district": "黄浦区",
  "township": "南京东路街道",
  "citycode": "021",
  "adcode": "310101"
}
```

### GET /v1/my-location

Estimates location by IP at city-level precision (about 10 km).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | No | IP to look up; when omitted, uses the **server egress IP**. Mainland-hosted servers give the most useful results |

```json
{
  "lat": 31.2222, "lng": 121.4581, "gpsType": "wgs",
  "city": "上海", "region": "上海市", "country": "中国",
  "ip": "116.236.0.1", "isp": "China Telecom",
  "precision": "city-level (~10 km); not suitable for stop-level queries",
  "inChina": true
}
```

IPs outside China return `inChina: false` and a `warning`.

---

## Search

### GET /v1/search

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `keyword` | string | Yes | Search term, e.g. `71`, `71路` (bus 71), `地铁2号线` (metro line 2), or `陆家嘴` (Lujiazui) |

```json
{
  "highlightKey": "71",
  "lines": [
    {
      "name": "71", "lineNo": "r95817", "isSubway": false,
      "directions": [
        { "direction": 0, "lineId": "21283603183", "startSn": "延安东路外滩", "endSn": "申昆路枢纽站" },
        { "direction": 1, "lineId": "21283603182", "startSn": "申昆路枢纽站", "endSn": "延安东路外滩" }
      ],
      "lineId": "21283603183", "direction": 0, "startSn": "延安东路外滩", "endSn": "申昆路枢纽站"
    }
  ],
  "stations": [
    {
      "sId": "021-15232", "sn": "西藏中路",
      "lat": 31.231006, "lng": 121.474316, "gpsType": "wgs",
      "physicalStId": "2868ecd4156f42b4b4cd38bfbd5dcb00",
      "namesakeStId": "c2bd23ef55aa0701976b156087099c9c",
      "isSubway": false
    }
  ],
  "pois": [
    { "name": "71路", "address": "中山东一路", "tag": "公交线路", "district": "黄浦区", "lat": 31.233021, "lng": 121.49073, "gpsType": "gcj" }
  ]
}
```

Key points:

- Both line directions are grouped in `directions[]`; top-level `lineId/direction/startSn/endSn` are compatibility fields for direction 0.
- `stations[].lat/lng` use WGS-84; `pois[].lat/lng` use GCJ-02.
- Lines with `isSubway: true` are unsupported by `/v1/lines/detail` (returns `empty: true`); use `/v1/stops/detail` or `/v1/transit/plan`.

### GET /v1/search/more

Accepts the same parameters as `/v1/search`, plus:

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"1" \| "2" \| "3"` | `"1"` | `1` more lines, `2` more stops, `3` more POIs |

---

## Stops

### GET /v1/stops/nearby

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `city_id` | string | Yes | | City ID |
| `lat` / `lng` | number string | Yes | | WGS-84 coordinates |
| `limit` | integer | No | `5` | Number of nearest stops, from 1 to 20 |

```json
{
  "stops": [
    {
      "sId": "021-15232", "sn": "西藏中路", "distance": 87, "isSubway": false,
      "physicalStId": "2868ecd4156f42b4b4cd38bfbd5dcb00",
      "namesakeStId": "c2bd23ef55aa0701976b156087099c9c",
      "lines": [
        {
          "lineId": "21283603183", "name": "71", "direction": 0, "endSn": "申昆路枢纽站",
          "status": "", "targetOrder": 2, "targetStationId": "021-15232",
          "buses": [
            { "busId": "021-15232-1", "order": 2, "arrivalTime": 1779070466055, "travelTime": 90, "distanceToDest": 881, "capacity": 0 }
          ]
        }
      ],
      "subwayLines": []
    }
  ]
}
```

Use `lines[].lineId`, `lines[].targetOrder`, and `lines[].targetStationId` directly with `/v1/lines/realtime`.

### GET /v1/stops/detail

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `physical_st_id` | string | Yes | From `/v1/stops/nearby` or `/v1/search` |
| `namesake_st_id` | string | No | From the same source; recommended |
| `first_line_id` | string | No | Highlight a particular line |
| `lat` / `lng` | number string | No | Include to receive `distance` |

```json
{
  "stations": [
    {
      "sId": "021-15232", "sn": "西藏中路", "lat": 31.231006, "lng": 121.474316,
      "lines": [
        {
          "lineId": "21283603183", "name": "71", "direction": 0,
          "startSn": "延安东路外滩", "endSn": "申昆路枢纽站",
          "firstTime": "05:30", "lastTime": "23:30", "price": "2元",
          "targetOrder": 2, "buses": []
        }
      ],
      "metros": [{ "name": "地铁2号线", "lineNo": "2号线", "color": "140,194,32" }]
    }
  ]
}
```

Multiple `stations[]` entries indicate that a stop name corresponds to several physical platforms.

---

## Lines

### GET /v1/lines/detail

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `line_id` | string | Yes | Line ID (from `/v1/search`) |
| `lat` / `lng` | number string | No | WGS-84; optional |

```json
{
  "line": {
    "lineId": "21283603183", "name": "71", "lineNo": "r95817", "direction": 0,
    "startSn": "延安东路外滩", "endSn": "申昆路枢纽站",
    "firstTime": "05:30", "lastTime": "23:30", "price": "2元", "stationsNum": 24
  },
  "stations": [
    { "order": 1, "sId": "...", "sn": "延安东路外滩", "wgsLat": 31.23, "wgsLng": 121.49, "physicalStId": "...", "namesakeStId": "...", "metros": [] }
  ],
  "buses": [
    { "busId": "...", "order": 2, "lat": 31.23, "lng": 121.47, "speed": 5.7, "capacity": 0 }
  ],
  "reverseDirection": {
    "lineId": "21283603182", "startSn": "申昆路枢纽站", "endSn": "延安东路外滩",
    "firstTime": "04:30", "lastTime": "22:30", "price": "2元"
  },
  "depDesc": "...", "preArrivalTime": "...", "targetOrder": 24
}
```

Metro lines return `empty: true` and `hint`. Use `/v1/stops/detail` or `/v1/transit/plan` instead of retrying.

### GET /v1/lines/route

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `line_id` | string | Yes | Line ID |
| `include_shape` | boolean | `false` | `false`: stop markers only (about 25 points); `true`: all shape points (about 400–500) |

```json
{ "pointCount": 480, "stopCount": 23, "points": [{ "lat": 31.23, "lng": 121.49, "stopOrder": 1 }] }
```

### GET /v1/lines/realtime

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `line_id` | string | Yes | Line ID |
| `target_order` | integer string | Yes | Waiting stop order along the line |
| `station_id` | string | Yes | Waiting stop `sId` |
| `lat` / `lng` | number string | Yes | WGS-84; use stop coordinates if the user location is unknown |

```json
{
  "line": { "lineId": "21283603183", "name": "71", "direction": 0, "endSn": "申昆路枢纽站" },
  "targetOrder": 2,
  "realData": true,
  "buses": [
    { "busId": "...", "licence": "沪A12345", "order": 2, "lat": 31.23, "lng": 121.47, "speed": 5.7, "capacity": 0, "distanceToWaitStn": 90,
      "eta": { "travelTime": 25, "arrivalTime": 1779070466055, "displayTime": "10:14" } },
    { "busId": "...", "order": 3, "lat": 31.24, "lng": 121.46, "speed": 3, "capacity": 0, "eta": null }
  ],
  "note": "..."
}
```

Only the **nearest bus** heading to the target stop gets an `eta`; `eta: null` for other buses is expected.

### GET /v1/lines/buses

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` / `line_id` | string | Yes | City / line ID |
| `target_order` | integer string | Yes | Waiting stop order |
| `station_name` | string | Yes | Waiting stop name |

```json
{
  "targetOrder": 2,
  "buses": [
    { "busId": "...", "licence": "沪A12345", "order": 2, "lat": 31.23, "lng": 121.47, "speed": 8.2, "capacity": 0,
      "nextStop": "西藏中路", "eta": { "travelTime": 214, "arrivalTime": 1779070686000, "displayTime": "10:18" } }
  ]
}
```

### GET /v1/lines/timetable

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` / `line_id` | string | Yes | City / line ID |
| `line_no` | string | Yes | Passenger-facing short name (`search.lines[].name`, e.g. `71`), **not** the internal `r95817` |
| `direction` | `"0" \| "1"` | Yes | Direction |

```json
{
  "line": { "lineId": "21283603183", "name": "71", "direction": 0, "startSn": "...", "endSn": "..." },
  "timeTableType": 2,
  "mode": "interval",
  "timetable": null,
  "note": "This line runs at a fixed interval — ..."
}
```

`mode`: `scheduled` (individual departures), `interval` (fixed intervals), `special`, or `unknown`.
Prefer `/v1/lines/detail` for first and last departures.

### GET /v1/lines/refresh

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `line_stn` | string | Yes | Tuples `lineId,stopId,nextId,targetOrder`, separated by `;`; `nextId` may be empty. At most 10 tuples are recommended |

```bash
curl "https://ts-api.tundrey.com/v1/lines/refresh?city_id=034&line_stn=21283603183,021-15232,,2;21283604388,021-8685,,4"
```

```json
{
  "lines": [
    {
      "line": { "lineId": "21283603183", "name": "71", "direction": 0, "endSn": "申昆路枢纽站" },
      "depDesc": "10分钟后发车",
      "buses": [{ "busId": "...", "order": 2, "capacity": 0, "distanceToDest": 881, "eta": { "travelTime": 221, "arrivalTime": 1779070466055 } }]
    }
  ]
}
```

---

## Transit planning

### GET /v1/transit/plan

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | string | Yes | City ID |
| `origin_name` / `dest_name` | string | Yes | Origin / destination name (for display) |
| `origin_lat` / `origin_lng` | number string | Yes | Origin coordinates, **GCJ-02** |
| `dest_lat` / `dest_lng` | number string | Yes | Destination coordinates, **GCJ-02** |
| `strategy` | `"0" \| "1" \| "2" \| "3"` | No | `0` recommended (default, includes metro), `1` fewer transfers, `2` less walking, `3` shortest time (upstream often excludes metro alternatives) |

```json
{
  "origin": "121.49073,31.233021",
  "destination": "121.327,31.197",
  "distance": 17982,
  "plans": [
    {
      "duration": 3056, "walkingDistance": 1466, "distance": 19086, "tag": "直达", "transitCount": 1,
      "segments": [
        { "type": "walking", "distance": 837, "duration": 717 },
        { "type": "bus", "name": "地铁2号线", "lineType": 1, "departureStop": "人民广场", "arrivalStop": "虹桥2号航站楼",
          "viaStops": 8, "duration": 1800, "distance": 17620, "startTime": "05:37", "endTime": "23:30" }
      ]
    }
  ]
}
```

`lineType`: `0` bus, `1` metro.

Further reading: [Coordinates and fields](Coordinates-and-Fields), [FAQ](FAQ).
