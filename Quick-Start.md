# Quick start

## Option 1: Call a hosted service

Hosted URLs (all endpoints were verified in the original guide):

```text
Cloudflare Workers (recommended; no cold starts): https://ts-api.tundrey.com
Vercel                              : https://chelaile-api-server.vercel.app
```

```bash
curl "https://ts-api.tundrey.com/v1/cities"
```

```json
{
  "origin": "github",
  "updatedAt": "2026-09-14T08:54:05.173Z",
  "hotOnly": true,
  "count": 12,
  "total": 480,
  "cities": [
    { "cityId": "027", "cityName": "北京", "pinyin": "BeiJing", "supportSubway": true, "hot": true },
    { "cityId": "034", "cityName": "上海", "pinyin": "ShangHai", "supportSubway": true, "hot": true }
  ]
}
```

> Authentication is disabled by default. Self-host and set `API_KEY` if needed; see [Deployment and operations](Deployment).

## Option 2: Run locally

Requires Node.js 18 or later.

```bash
git clone https://github.com/Justintunsday/chelaile-api-server.git
cd chelaile-api-server
npm install
npm run build
npm start
# chelaile-api v2.0.0 listening on http://0.0.0.0:8787
```

Test:

```bash
curl "http://127.0.0.1:8787/v1/health"
curl "http://127.0.0.1:8787/v1/search?city_id=034&keyword=71"
```

- The city list is read from `data/cities.json` by default without network access.
- Realtime endpoints call `web.chelaile.net.cn`; that domain must be reachable.
- Use `npm run dev` for hot reload during development.

## Option 3: Docker

```bash
docker build -t chelaile-api .
docker run -d --name chelaile-api -p 8787:8787 chelaile-api
```

## Option 4: Deploy from the repository to a cloud platform

| Platform | Action | Notes |
| --- | --- | --- |
| Cloudflare Workers | `npx wrangler deploy -c worker/wrangler.toml` | No cold starts; bind a custom domain for mainland access (`*.workers.dev` is unavailable there) |
| Vercel | Import this repository at <https://vercel.com/new> | `vercel.json` declares Services + container; set `DATA_BASE_URL` |
| Render | <https://render.com/deploy?repo=https://github.com/Justintunsday/chelaile-api-server> | Reads `render.yaml`; the documented free plan requires card verification |
| Railway | New Project → Deploy from GitHub repo | Reads `railway.json` automatically |
| VPS | `npm ci && npm run build && npm start` | Manage with systemd/pm2 |

See [Deployment and operations](Deployment) for detailed steps.

## Common requests

**Find a city ID**

```bash
curl "https://ts-api.tundrey.com/v1/cities?hot_only=false"
```

**Search lines, stops, and POIs**

```bash
curl "https://ts-api.tundrey.com/v1/search?city_id=034&keyword=陆家嘴"
```

**Nearby stops and realtime arrivals**

```bash
curl "https://ts-api.tundrey.com/v1/stops/nearby?city_id=034&lat=31.2304&lng=121.4737&limit=3"
```

**Line details: first/last departures, fares, all stops, and current buses**

```bash
curl "https://ts-api.tundrey.com/v1/lines/detail?city_id=034&line_id=21283603183"
```

**Journey planning (GCJ-02 coordinates)**

```bash
curl "https://ts-api.tundrey.com/v1/transit/plan?city_id=034&origin_name=人民广场&origin_lat=31.233021&origin_lng=121.49073&dest_name=虹桥火车站&dest_lat=31.197&dest_lng=121.327&strategy=0"
```

Next: [API reference](API-Reference) for all endpoints and parameters.
