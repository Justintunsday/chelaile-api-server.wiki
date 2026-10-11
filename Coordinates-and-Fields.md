# Coordinates and fields

## Coordinate systems (important)

Endpoints require different coordinate systems. Using the wrong one can shift results by hundreds of meters.

| Coordinate system | Usage |
| --- | --- |
| **WGS-84** | Inputs to `/v1/stops/nearby`, `/v1/lines/realtime`, `/v1/lines/detail` (optional lat/lng), and `/v1/reverse-geocode`; `stations[].lat/lng` and `wgsLat/wgsLng` are WGS-84 |
| **GCJ-02** | Inputs to `/v1/transit/plan`; `pois[].lat/lng` returned by `/v1/search` are GCJ-02 |

- Phone GPS and browser Geolocation provide **WGS-84**.
- Amap and Tencent Maps typically use **GCJ-02**.
- Most returned coordinate objects include `gpsType` (`"wgs"` or `"gcj"`); check it to identify the coordinate system.

Common request sequences:

1. Current user location (WGS) → `/v1/stops/nearby` → find lines and stops.
2. Destination name → `/v1/search` → read `pois[].lat/lng` (GCJ) → `/v1/transit/plan`.

## Common fields

| Field | Meaning |
| --- | --- |
| `capacity` | Crowding: `0` uncrowded, `1` moderate, `2` crowded |
| `arrivalTime` | Arrival Unix timestamp in milliseconds; `-1` means unknown |
| `travelTime` | Seconds remaining until the target stop; `-1` means unknown |
| `eta` | `{ travelTime, arrivalTime, displayTime? }`; only populated for the nearest bus heading to the target stop |
| `displayTime` | Upstream estimated arrival display time in `HH:MM` format |
| `distance` / `distanceToDest` / `distanceToWaitStn` | Distance in meters; omitted in some responses |
| `status` | Upstream line status: `等待发车` (waiting to depart), `不在运营时间` (outside operating hours), or empty (running normally) |
| `firstTime` / `lastTime` | First / last departure (`HH:MM`, Beijing time) |
| `preArrivalTime` | Estimated departure time when no live bus is available but departure is imminent |
| `lineType` | Transit segment type: `0` bus, `1` metro |
| `isSubway` | Whether this is a metro line |
| `mode` | Timetable mode: `scheduled` / `interval` / `special` / `unknown` |

## Understanding IDs

| Name | Meaning | Usage |
| --- | --- | --- |
| `cityId` | City ID, e.g. `034` | All city-specific endpoints |
| `lineId` | Direction-specific line ID, e.g. `21283603183` | `/v1/lines/*` endpoints |
| `sId` | Line/stop instance ID, e.g. `021-15232` | `station_id` in `/v1/lines/realtime` |
| `physicalStId` | Physical platform ID (a long hexadecimal string) | `physical_st_id` in `/v1/stops/detail` |
| `namesakeStId` | ID grouping stops with the same name | Optional parameter in `/v1/stops/detail` |
| `targetOrder` | Waiting stop order along the line | `/v1/lines/realtime`, `/v1/lines/buses`, `/v1/lines/refresh` |
| `lineNo` | Internal upstream identifier, e.g. `r95817` | **Usually not needed**; timetables require the passenger-facing `name` (e.g. `71`) |

Use `/v1/search` to find line and stop IDs, and `/v1/stops/nearby` or `/v1/lines/detail` to obtain the stop order needed for realtime queries.

## Known behavior and limitations

1. **Only the nearest bus has an ETA**: other buses still include position, speed, and crowding, but `eta` is `null`.
2. **Metro lines are unsupported by `/v1/lines/detail`**: it returns `empty: true` and `hint`. For metro information, use:
   - `metros` in `/v1/stops/detail` (line names only, no schedules).
   - `subwayLines[].directions` in `/v1/stops/nearby` (includes first/last departures).
   - `/v1/transit/plan` (journey planning).
3. **Most timetables use `interval`**: many Shanghai lines run at fixed intervals; missing individual departure times is expected.
4. **`/v1/lines/route` may omit a terminus marker**: `stopCount` can be one less than `stationsNum` from `/v1/lines/detail`; route drawing is unaffected. Use `/v1/lines/detail` for the authoritative stop list.
5. **Coverage depends on the upstream city dataset**: `/v1/my-location` includes a `warning` for IPs outside China.
6. **Times use Beijing time (UTC+8)**; the upstream does not provide other timezones.
