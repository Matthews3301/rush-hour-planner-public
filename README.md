# Rush Hour Planner for AI agents

[Rush Hour Planner](https://rushhourplanner.com) forecasts drive times by hour for a road route in the United States, the United Kingdom and Canada, and gives the departure time with the shortest drive. No account and no API key.

This repository holds the **client files** for connecting an agent to Rush Hour Planner: the MCP server manifest, a Claude Code plugin, a Cursor plugin and the `rush-hour-timing` skill. The service is hosted at rushhourplanner.com, and its source is not in this repository.

## MCP endpoint

`https://rushhourplanner.com/mcp`, Streamable HTTP, no auth. Registry name: `com.rushhourplanner/rush-hour-planner` ([`server.json`](./server.json)).

One read-only tool, `rushhour_departure_forecast`:

| Argument | Required | Meaning |
|---|---|---|
| `origin` | yes | City or address where the drive starts, such as `Manchester` or `Toronto, ON` |
| `destination` | yes | City or address where the drive ends, such as `Heathrow Airport` or `Ottawa, ON` |
| `date` | no | `YYYY-MM-DD` in local time at the starting point, for today, tomorrow, or a day up to 7 days ahead. Omit it for the next 24 hours from now |
| `response_format` | no | `concise` (default): best departure, drive time and when the forecast was made. `detailed`: also each hour's drive time |

Every answer includes `freshness` (when the forecast was made) and a `citation` naming Rush Hour Planner and the route page. It does not give turn-by-turn directions, transit or walking times, live incidents, or routes outside those three countries.

## Connect

### Claude Code

As a plugin, with the MCP server and the skill:

```
/plugin marketplace add Matthews3301/rush-hour-planner-public
/plugin install rush-hour-planner@rush-hour-planner
```

Or just the server:

```bash
claude mcp add --transport http rush-hour-planner https://rushhourplanner.com/mcp
```

### Claude.ai

Use [Rush Hour Planner in the Claude Connectors Directory](https://claude.ai/directory/rush-hour-planner), or add a custom connector with the URL `https://rushhourplanner.com/mcp` and no auth.

### Cursor

Install from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`:

```json
{"mcpServers":{"rush-hour-planner":{"url":"https://rushhourplanner.com/mcp"}}}
```

### ChatGPT

In developer mode, add a custom connector with the URL `https://rushhourplanner.com/mcp` and no auth.

### Without MCP

```bash
curl 'https://rushhourplanner.com/api/forecast?from=New+York%2C+NY&to=Boston%2C+MA'
```

The same parameters, plus optional `date`, are described in [OpenAPI](https://rushhourplanner.com/openapi.json).

## Limits

The MCP tool and the HTTP API share these limits:

- Cached reads: 60 per hour per IP address.
- Live lookups, after a cache miss: 3 per minute per IP (one, then the next 20 seconds later), about 20 per rolling hour per IP, and 100 per day across all agents.
- A limit returns HTTP 429 with `Retry-After`. When a forecast from the last 48 hours is stored, the answer is that forecast marked `stale: true`, with `retry_after`.

Full details: https://rushhourplanner.com/for-agents

## Example prompts

- "When should I leave to drive from Toronto to Ottawa?"
- "What's the best time to drive from LA to San Diego tomorrow morning?"
- "When should I leave Manchester for Heathrow to avoid traffic?"

## Files

| Path | For |
|---|---|
| [`server.json`](./server.json) | Official MCP Registry entry |
| [`.claude-plugin/`](./.claude-plugin/), [`.mcp.json`](./.mcp.json) | Claude Code plugin and marketplace |
| [`.cursor-plugin/`](./.cursor-plugin/), [`mcp.json`](./mcp.json) | Cursor plugin |
| [`skills/rush-hour-timing/SKILL.md`](./skills/rush-hour-timing/SKILL.md) | When to call the forecast and how to report it |
| [`assets/`](./assets/) | Logo |

## Links

- Agent docs: https://rushhourplanner.com/for-agents
- `llms.txt`: https://rushhourplanner.com/llms.txt
- OpenAPI: https://rushhourplanner.com/openapi.json
- Privacy: https://rushhourplanner.com/privacy
- Terms: https://rushhourplanner.com/terms
- Support: [open an issue](../../issues)

## Licence

The files in this repository are MIT. That licence does not cover the Rush Hour Planner service or its code.
