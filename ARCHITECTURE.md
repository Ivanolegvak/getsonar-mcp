# getsonar-mcp: architecture

How this client is put together, for anyone reading or changing the code.
Setup, configuration, tools and prices are in [README.md](./README.md).

## What it is

A thin MCP client for the public SONAR API. Each tool call becomes one or more
HTTPS requests to `https://api.getsonar.report` (or the `SONAR_API_BASE` you
set), sent with your `SONAR_API_KEY`, and the answer comes back to the model as
Markdown. The package stores nothing. The API is documented at
[api.getsonar.report/docs](https://api.getsonar.report/docs).

## Module layout

| Path | What it does |
|---|---|
| `src/getsonar_mcp/tools.py` | The 7 MCP tools, their titles and hints, and the server instructions |
| `src/getsonar_mcp/client.py` | The HTTP client and the Markdown formatters |
| `src/getsonar_mcp/__main__.py` | stdio entry point |
| `src/getsonar_mcp/http_server.py` | Streamable HTTP entry point |
| `mcpb_server.py`, `manifest.json` | The Claude Desktop extension bundle |
| `claude-plugin/` | The Claude plugin, which connects to the hosted server |
| `server.json`, `glama.json`, `smithery.yaml` | Directory listings |
| `server.py`, `oauth.py` | Older entry point and OAuth helper, kept for compatibility |
| `Dockerfile` | Container image, starts the stdio server |
| `tests/` | Tests against a fake API, no network |

## Transports

`register_tools()` in `tools.py` is called by both entry points, so the tools
behave the same on either transport.

| Command | Transport | Use it for |
|---|---|---|
| `uvx getsonar-mcp` | stdio | Local clients: Claude Desktop, Claude Code, Cursor and others |
| `python -m getsonar_mcp.http_server` | Streamable HTTP | Self-hosting for one user |

On stdio, logs go to stderr, because any extra line on stdout breaks the
protocol.

The HTTP server listens on `127.0.0.1` and always checks the `Host` and
`Origin` headers. It refuses to start on any other address without
`--allow-remote` (or `SONAR_MCP_ALLOW_REMOTE=1`) and a bearer token of 32 or
more characters in `SONAR_MCP_HTTP_TOKEN`. The README lists the settings.

## How the tools call the API

| Tool | Endpoint |
|---|---|
| `company_lookup` | `POST /v1/companies/lookup` |
| `company_officers` | `GET /v1/companies/{country}/{number}/officers` |
| `kyb_findings` | `POST /v1/agents/kyb-diligence/findings` |
| `adverse_media` | `POST /v1/agents/adverse-media/findings` |
| `kyb_run_submit` | `POST /v1/agents/kyb-diligence/run` |
| `check_report_status` | `GET /v1/agents/{agent}/run/{run_id}` |
| `account_balance` | `GET /v1/usage` |

- The two findings tools wait for the result. If the API answers 202, the
  client polls the `poll_url` it returned.
- `kyb_run_submit` returns a `run_id` at once. Poll it with
  `check_report_status`.
- API errors come back to the model as text, with the API's code and reason.
- Tools that cost €0.50 or more per call are not marked read-only, so clients
  can ask before each call.

## Development

```bash
uv sync
uv run pytest
```
