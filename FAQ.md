# FAQ

## Why do I get 502 `upstream_error` or 504 `upstream_timeout`?

The upstream `web.chelaile.net.cn` can be unstable. `504` means a request exceeded the 15-second timeout; retrying usually helps.
`502` means the upstream returned an unexpected structure. Include `error.message` when reporting the issue.

## Why does `/v1/lines/detail` return `empty: true`?

The line is usually a metro line (unsupported by this endpoint) or no longer operating. Follow the response `hint` and use
`/v1/stops/detail` for metro/stop line information or `/v1/transit/plan` for journey planning.

## Why do most buses in `/v1/lines/realtime` have `eta: null`?

Only the **nearest bus** heading to the target stop gets an ETA prediction. Other buses still include position, speed, and crowding.
This is upstream behavior. Use `buses.find(b => b.eta)` to select the bus with an ETA.

## How do `sId`, `physicalStId`, `namesakeStId`, and `targetOrder` differ?

- `sId`: line/stop instance ID for realtime queries (`station_id`).
- `physicalStId`: physical platform ID for stop details.
- `namesakeStId`: ID grouping stops with the same name; optional for stop details.
- `targetOrder`: stop order along a line.

Find line/stop IDs through `/v1/search`, then get the required stop order through `/v1/stops/nearby` or `/v1/lines/detail`.

## Why does transit planning use GCJ-02 while other endpoints use WGS-84?

This follows the upstream API. `pois[].lat/lng` from `/v1/search` already use GCJ-02 and can be passed to
`/v1/transit/plan`; `stations[].lat/lng` use WGS-84 for nearby stops and realtime queries.

## Why is `/v1/my-location` inaccurate?

IP geolocation is only city-level, and VPNs/proxies locate the egress IP. Without `ip`, the result locates the
**server egress IP**, so mainland-hosted servers give the most useful results.

## Why does `/v1/lines/timetable` return `mode: interval` without individual departures?

The upstream provides intervals rather than individual departures for most lines, especially in Shanghai. For first/last departures and fares, use
`firstTime`, `lastTime`, and `price` from `/v1/lines/detail`.

## Why are cold starts slow?

- The original Render deployment notes describe sleep after 15 minutes of inactivity and cold starts of about 30–60 seconds on the free plan.
- Vercel container services usually stay running, but the first request after a long idle period may be slower.
- Cloudflare Workers has no cold starts (recommended in the original guide).
- Hosted instance: <https://ts-api.tundrey.com>

## How can I enable authentication to prevent abuse?

Set `API_KEY=<your-random-secret>` on your deployment platform and restart. All `/v1/*` requests then require:

```http
X-API-Key: <API_KEY>
```

Or use `Authorization: Bearer <API_KEY>` or `?key=<API_KEY>`.

## Can GitHub Pages or Actions act as the server?

Pages serves static files only, and Actions has no permanent public port. Deploy to Vercel, Render,
Railway, a VPS, or another platform that runs Node/Docker. See [Deployment and operations](Deployment).

## Why are only 12 cities returned?

The default response includes popular cities only. To request the full city list (480 in the example snapshot):

```bash
curl "https://ts-api.tundrey.com/v1/cities?hot_only=false"
```

## Can I use this data commercially?

Data comes from Chelaile public interfaces. This project adapts the protocol for learning and research. Follow the upstream terms of service
and avoid high-frequency scraping and commercial use.

## More questions?

- Full documentation: <https://chelaile-api-docs.tundrey.com/API.html>
- Source and issues: <https://github.com/Justintunsday/chelaile-api-server>
