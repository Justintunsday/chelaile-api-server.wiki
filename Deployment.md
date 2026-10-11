# Deployment and operations

## Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8787` | Listening port (often supplied automatically by cloud platforms) |
| `HOST` | `0.0.0.0` | Bind address |
| `CORS_ORIGIN` | `*` | Allowed origins, comma-separated; `*` allows all |
| `API_KEY` | Unset | When set, `/v1/*` requires `X-API-Key`, Bearer authentication, or `?key=` |
| `RATE_LIMIT_PER_MINUTE` | `0` (disabled) | Maximum requests per IP per minute |
| `DATA_DIR` | `./data` | Local dataset directory |
| `DATA_BASE_URL` | Unset | GitHub/jsDelivr dataset directory URL, without a trailing slash |
| `CITIES_CACHE_TTL_MS` | `21600000` (6h) | In-memory city dataset cache duration; `0` disables caching |
| `LOG_REQUESTS` | `true` | Access logging switch |

Example: Vercel project → Settings → Environment Variables → Production:

```text
DATA_BASE_URL=https://cdn.jsdelivr.net/gh/Justintunsday/chelaile-api-server@main/data
```

## Hosting static data on GitHub

Infrequently changing data such as the city list is stored in `data/cities.json` and synchronized daily at `03:17 UTC`
by GitHub Actions, with three retries, a city-count drop safeguard, and no commits for unchanged data. Loading priority:

```text
Memory cache (CITIES_CACHE_TTL_MS)
  └─ 1. DATA_BASE_URL (GitHub / jsDelivr, if configured)
  └─ 2. Local file DATA_DIR/cities.json
  └─ 3. Upstream /wwd/ncitylist (fallback)
```

- `GET /v1/cities?live=true` bypasses caches and queries the upstream, returning `origin: upstream`.
- Manual sync: `npm run sync-data`; bypass the drop safeguard: `bun scripts/sync-data.ts --force`.
- Before the first workflow run, open **Settings → Actions → General → Workflow permissions**
  and select **Read and write permissions**.

`data/cities.json` format:

```json
{
  "updatedAt": "2026-09-14T08:54:05.173Z",
  "source": "chelaile:/wwd/ncitylist",
  "count": 480,
  "cities": [
    { "cityId": "027", "cityName": "北京", "pinyin": "BeiJing", "supportSubway": true, "hot": true }
  ]
}
```

Dataset URLs for other deployments:

```text
https://cdn.jsdelivr.net/gh/Justintunsday/chelaile-api-server@main/data
https://raw.githubusercontent.com/Justintunsday/chelaile-api-server/main/data
```

## Deployment options

### Cloudflare Workers (no cold starts; custom domain for mainland access)

The `worker/` directory reuses the Node version's business logic for signing, decryption, and field normalization,
with Workers `fetch` for transport. Existing deployment: <https://ts-api.tundrey.com>.

The custom domain is declared in `worker/wrangler.toml`:

```toml
[[routes]]
pattern = "ts-api.tundrey.com"
custom_domain = true
```

```bash
npx wrangler login
npx wrangler deploy -c worker/wrangler.toml
```

After deployment, open Cloudflare Dashboard → **Workers & Pages → chelaile-api → Settings → Domains & Routes**
and bind a domain managed by Cloudflare. Use a custom domain for mainland access, where `*.workers.dev` is blocked.

- Local testing: `npm run dev:worker` (default `http://127.0.0.1:8787`).
- Environment variables: set `DATA_BASE_URL` and `CORS_ORIGIN` under `[vars]` in `worker/wrangler.toml`;
  set `API_KEY` with `npx wrangler secret put API_KEY -c worker/wrangler.toml`.
- Notes:
  - `wrangler.toml` enables `nodejs_compat` and `brotli_content_encoding`; missing the latter may cause large responses to hang.
  - The original deployment notes specify a free-plan CPU limit of 10 ms per request; city caches and in-memory rate limits are per isolate, not shared between instances.
  - Mainland traffic uses overseas Cloudflare locations (e.g. Hong Kong/western US), with documented latency of about 50–300 ms; a mainland VPS can offer more stable connectivity.

### Vercel (previously verified deployment)

1. Open <https://vercel.com/new> and import `Justintunsday/chelaile-api-server`.
2. `vercel.json` declares **Services + container**, builds Dockerfile, and forwards all paths; no manual Framework Preset setting is needed.
3. Add `DATA_BASE_URL` to Production environment variables (see above).
4. Deploy. The resulting URL looks like `https://chelaile-api-server.vercel.app`.
5. Verify: `curl https://<your-domain>/v1/health`.

> Hosted instance: <https://chelaile-api-server.vercel.app>
>
> If deployed without Git integration (e.g. CLI only), subsequent pushes will not update the deployment automatically.
> Run `vercel --prod` or connect the repository under Settings → Git.

### Render

Blueprint deployment: <https://render.com/deploy?repo=https://github.com/Justintunsday/chelaile-api-server>

`render.yaml` configures Docker, the free plan, Singapore, `healthCheckPath=/v1/health`, and
`DATA_BASE_URL`. The original deployment notes describe **card verification** with a temporary $1 authorization,
sleep after 15 minutes of inactivity on the free plan, and cold starts of about 30–60 seconds. Check current platform terms before deploying.

### Railway

New Project → Deploy from GitHub repo → select the repository. `railway.json` configures Docker builds and health checks.

### Docker / VPS

```bash
docker build -t chelaile-api .
docker run -d --name chelaile-api -p 8787:8787 \
  -e DATA_BASE_URL="https://cdn.jsdelivr.net/gh/Justintunsday/chelaile-api-server@main/data" \
  -e API_KEY="your-secret" \
  chelaile-api
```

Or run directly with Node:

```bash
npm ci && npm run build
PORT=8787 DATA_BASE_URL="..." npm start
```

Use systemd/pm2 for process management and Nginx as a reverse proxy, forwarding `X-Forwarded-For`:

```nginx
location / {
    proxy_pass http://127.0.0.1:8787;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

### GitHub Codespaces (temporary testing)

Open Code → Codespaces, run `npm ci && npm run build && npm start`, then set port 8787 to
Public for a temporary public URL. Codespaces sleeps and has free-usage limits; use it for testing.

## Why Pages and Actions cannot run the API directly

- **Pages** hosts static files only and cannot call `web.chelaile.net.cn`, sign requests with MD5, or decrypt with AES.
- **Actions** cannot expose a permanent public port; runners are discarded when jobs finish.

This repository uses Pages for documentation and Actions for scheduled dataset synchronization. Deploy the API
to a platform that can run Node or Docker.

- Documentation site (Cloudflare Workers proxy for GitHub Pages, accessible from mainland China): <https://chelaile-api-docs.tundrey.com/>
- Documentation origin: <https://justintunsday.github.io/chelaile-api-server/>

## Post-deployment checks

1. `GET /v1/health` → `status: ok`
2. `GET /v1/cities` → `origin: github` (with `DATA_BASE_URL`) or `file`.
3. `GET /v1/search?city_id=034&keyword=71` → returns `name: "71"`.
4. `GET /v1/lines/detail?city_id=034&line_id=21283603183` → `stationsNum: 24`
5. `POST /v1/health` → `405`；`GET /v1/nope` → `404`
