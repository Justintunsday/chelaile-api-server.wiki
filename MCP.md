# MCP service

Alongside the HTTP API, this repository retains the original MCP (stdio) service for Claude Code, Claude Desktop,
Cursor, and other MCP-compatible clients.

## Start the service

```bash
npm install && npm run build
npm run start:mcp     # Equivalent to node dist/index.js.
```

Register in Claude Code:

```bash
claude mcp add chelaile -- node /path/to/chelaile-api-server/dist/index.js
```

Or add the following configuration to your MCP client (for Claude Code project configuration, use `.mcp.json`):

```json
{
  "mcpServers": {
    "chelaile": {
      "command": "node",
      "args": ["/path/to/chelaile-api-server/dist/index.js"]
    }
  }
}
```

## Tools (15)

| MCP tool | HTTP endpoint |
| --- | --- |
| `bus_list_cities` | `GET /v1/cities` |
| `bus_get_city_config` | `GET /v1/cities/config` |
| `bus_get_my_location` | `GET /v1/my-location` |
| `bus_reverse_geocode` | `GET /v1/reverse-geocode` |
| `bus_search` | `GET /v1/search` |
| `bus_search_more` | `GET /v1/search/more` |
| `bus_get_nearby_stops` | `GET /v1/stops/nearby` |
| `bus_get_stop_detail` | `GET /v1/stops/detail` |
| `bus_get_line_detail` | `GET /v1/lines/detail` |
| `bus_get_line_route` | `GET /v1/lines/route` |
| `bus_get_line_realtime` | `GET /v1/lines/realtime` |
| `bus_list_line_buses` | `GET /v1/lines/buses` |
| `bus_get_timetable` | `GET /v1/lines/timetable` |
| `bus_refresh_lines` | `GET /v1/lines/refresh` |
| `bus_plan_transit` | `GET /v1/transit/plan` |

Every tool supports `response_format: "markdown" | "json"` (default: markdown).

> For programmatic data access, the HTTP API ([API reference](API-Reference)) is simpler.
> MCP is intended for integration with language-model clients.
