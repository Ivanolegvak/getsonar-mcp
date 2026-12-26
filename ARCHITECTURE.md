# getsonar-mcp — internal architecture

User-facing setup lives in [README.md](./README.md). This doc is the
internal map: what each module does, the OAuth flow, the two transport
entry points, and which file backs which install path.

> **Audience:** maintainers and anyone debugging a tool dispatch, OAuth
> callback, or Render deployment. New users should not need this — the
> README is the install + config surface.

---

## Module layout

```
mcp-server/
├── README.md              ─ user-facing: install, config, tools (also the PyPI page)
├── ARCHITECTURE.md        ─ this doc
├── DIRECTORIES.md         ─ release + MCP directory listing runbook (internal: not in the public mirror)
├── server.json            ─ official MCP Registry entry (mcp-publisher)
├── manifest.json          ─ MCPB bundle manifest (Claude Desktop one-click; manifest 0.4, server type uv)
├── mcpb_server.py         ─ stdio entry the MCPB bundle runs (uv run --frozen, bundled source)
├── (icon)                 ─ 512x512 PNG for the MCPB bundle and the Claude plugin listing (see below)
├── claude-plugin/         ─ the Claude plugin (Claude directory "Plugin bundle", plugin path claude-plugin):
│                            .claude-plugin/plugin.json, .mcp.json (the hosted remote server, http, OAuth,
│                            see mcp-remote/), README.md, and the icon (symlink here, a copy in the mirror)
├── smithery.yaml          ─ classic stdio config (old Smithery format, read by Glama; Smithery closed 2026-10-31)
├── glama.json             ─ Glama maintainer claim
├── tests/                 ─ stdio smoke test against a fake API + formatter tests (uv run pytest)
├── scripts/               ─ snapshot-public-mirror.sh (public source mirror)
├── server.py              ─ legacy entry point (Render Dockerfile target)
├── oauth.py               ─ OAuth 2.0 server (Anthropic MCP directory)
├── pyproject.toml         ─ PyPI package metadata (`getsonar-mcp`)
├── requirements.txt       ─ runtime deps for the legacy server.py path
├── Dockerfile             ─ container image (CMD: stdio `python -m getsonar_mcp` since 0.3.3)
└── src/
    └── getsonar_mcp/
        ├── __init__.py        ─ package version + public surface
        ├── __main__.py        ─ stdio transport entry (uvx getsonar-mcp)
        ├── http_server.py     ─ Streamable-HTTP transport entry
        ├── tools.py           ─ MCP tool registrations (the 7 tools)
        └── client.py          ─ HTTP client + response formatters
```

The icon file sits at the folder root as icon.png. It is named in plain
text here, not in the tree above: the Claude directory holds for review a plugin whose
docs put a bundled image's path in a code block or backticks.

**Two transports, one tool definition.** `tools.py:register_tools()` is
called from BOTH `__main__.py` (stdio) and `http_server.py` (HTTP). The
client (`client.py`) is also shared. So tool behaviour is identical
across `uvx getsonar-mcp`, the hosted Render instance, and direct
Python-module invocation.

---

## Two entry points — when to use which

| Path | File | Transport | Used by |
|---|---|---|---|
| `uvx getsonar-mcp` | `src/getsonar_mcp/__main__.py` | **stdio** | Claude Desktop, Claude Code, Cursor, Windsurf, Continue.dev — local installs |
| `python -m getsonar_mcp.http_server` | `src/getsonar_mcp/http_server.py` | **Streamable HTTP** | Self-hosted, single user, `127.0.0.1` by default (the hosted multi-user server is `mcp-remote/`) |
| `uv run --frozen mcpb_server.py` | `mcp-server/mcpb_server.py` | **stdio** | The MCPB bundle (Claude Desktop extension), running the source it ships |
| `python server.py` | `mcp-server/server.py` | Streamable HTTP (legacy) | Shim kept for anyone still running the pre-0.3.3 Dockerfile `CMD ["python", "server.py"]`; same safety rules as `http_server` |

`server.py` is a 25-line shim that imports `http_server.main()`. No SONAR
deployment runs it (`render.yaml` has no MCP service); since 0.3.3 the
Dockerfile starts stdio. New
deployments should target `python -m getsonar_mcp.http_server`
directly.

---

## File-by-file

### `src/getsonar_mcp/__init__.py`
Exports `__version__` (read by PyPI installers) and surfaces the
`register_tools` function. Nothing else lives here on purpose — keeps
the import-time surface tiny so tool registration is the only side
effect.

### `src/getsonar_mcp/__main__.py`
Stdio entry. Three responsibilities:
- `_setup_logging()` — log to stderr so MCP-protocol stdout stays
  clean. (Any log line on stdout corrupts the protocol stream.)
- `main()` — instantiate `FastMCP(SERVER_NAME, instructions=SERVER_INSTRUCTIONS)`
  (both from `tools.py`), call `register_tools()`, call `mcp.run()` which
  blocks on stdio.
- Module-level `if __name__ == "__main__": main()` — what `python -m
  getsonar_mcp` and `uvx getsonar-mcp` resolve to.

### `src/getsonar_mcp/http_server.py`
HTTP entry, self-hosted and single user (every request spends the one
`SONAR_API_KEY`; the multi-user hosted server is `mcp-remote/`).
`load_config()` reads `--host` / `--port` / `--allow-remote` and the env vars
below; `build_server(cfg)` builds the same FastMCP instance with `host` /
`port` and `transport_security` (Host / Origin allowlists, always on);
`build_app(cfg)` wraps the Streamable HTTP app in `BearerTokenMiddleware`
when `SONAR_MCP_HTTP_TOKEN` is set; `main()` serves it with uvicorn.
Since 0.3.3 (private report of the 0.3.2 defaults): binds `127.0.0.1` by
default, and a non-loopback bind refuses to start without both
`SONAR_MCP_ALLOW_REMOTE=1` (or `--allow-remote`) and a token of 32+
characters. Tests: `tests/test_http_security.py`.

### `src/getsonar_mcp/tools.py`
Where the 7 MCP tools are defined and registered (0.3.3):

| Tool | Endpoint | Price |
|---|---|---|
| `company_lookup` | `POST /v1/companies/lookup` (`country`, `company_name` / `registration_number`, `state`, `include`) | €0.01 when found (a new account's first one free) |
| `company_officers` | `GET /v1/companies/{country}/{number}/officers` | €0.01 when found |
| `kyb_findings` | `POST /v1/agents/kyb-diligence/findings?wait=` then `GET /v1/agents/findings/{job_id}` on 202 | €0.50 |
| `kyb_run_submit` | `POST /v1/agents/kyb-diligence/run` (async, returns `run_id`) | €6.00 |
| `adverse_media` | `POST /v1/agents/adverse-media/findings` (same 202 polling) | €0.50 |
| `check_report_status` | `GET /v1/agents/{agent}/run/{run_id}` | free |
| `account_balance` | `GET /v1/usage` | free |

`kyb_findings` and `kyb_run_submit` send the KYB identifiers (`country`,
`state`, `registration_number`, `vat_number`) only when given; without
`country` the API searches no register (`registry_match.status`
NOT_SEARCHED). The lookup tools render a short headline and then the API's
full JSON, so new response fields reach the model without a release.
`DELETE /v1/companies/lookup(s)` is deliberately not a tool (destructive,
account admin, not an agent task).

Every tool sets a top-level `title` (MCP 2025-06-18) and the same title in
`annotations` (older clients read it there), plus `readOnlyHint`,
`destructiveHint` (always false: nothing deletes or overwrites user data) and
`openWorldHint`. The Claude Connectors Directory requires a title and a
read-only or destructive hint on every tool; `tests/test_stdio_smoke.py`
checks it. Operator decision 2026-11-21: tools that charge EUR 0.50 or more
per call (`kyb_findings`, `adverse_media`, `kyb_run_submit`) are
`readOnlyHint: false` and `idempotentHint: false`, and their descriptions say
"Charges EUR X per call to your SONAR balance.", so clients ask before each
call. The EUR 0.01 lookups (`company_lookup`, `company_officers`) and the
free tools stay read-only; the lookups state their price too. The smoke test
asserts this split.

The competitive-intelligence tools were removed in 0.2.0 (CI frozen; see
`SONAR_DECISIONS/ci_sa_freeze.md` in the main repo).

`register_tools()` plus three constants are public: `SERVER_NAME`,
`SERVER_INSTRUCTIONS` (sent to the client at initialize) and
`TOOL_NAMES` (the catalogue the smoke test, `manifest.json` and the
frontend /developers page are checked against).

### `src/getsonar_mcp/client.py`
HTTP layer + response formatters. Main functions:

| Function | Purpose |
|---|---|
| `get_api_base()` | Reads `SONAR_API_BASE` env var, defaults to `https://api.getsonar.report`. |
| `get_default_timeout()` | Reads `SONAR_API_TIMEOUT`, defaults to 120s. |
| `get_api_key_from_env()` | Reads `SONAR_API_KEY`, raises if missing. |
| `call_sonar(method, path, ...)` | The single HTTP entry: every tool routes through here. Async. Errors come back as `{"error": True, "status", "message"}` with the API's code and reason in the message. |
| `call_findings(path, api_key, body)` | POST /findings with `?wait=`, then polls the 202 `poll_url` (5 min budget). |
| `format_findings(result, title)` | Markdown for `*_findings`: `registry_match`, field statuses, `ubo_graph`, findings with `sources[].provider` (the kind of source). |
| `format_lookup(result)` / `format_officers(result)` | Headline (status, good standing, `truncated`, `coverage_note`, price) plus the full JSON. |
| `format_run_started(result, agent_type)` | Markdown response when a run is submitted. |
| `format_run_status(result)` | Markdown response when polling completes. |

These response formatters are why both transports show identical output
to Claude — the Markdown is composed once and served either way.

### `oauth.py`
OAuth 2.0 authorization code flow, required by Anthropic's MCP
directory. The flow:

```
   ┌──────────┐    1. authorize?client_id=...    ┌──────────────┐
   │  Claude  │ ───────────────────────────────► │  oauth.py    │
   │ Desktop/ │                                   │  endpoints   │
   │  Web     │ ◄─── 2. redirect to SONAR ─────── │              │
   └──────────┘                                   └──────────────┘
        │                                                 ▲
        │  3. user logs in at getsonar.report             │
        ▼                                                 │
   ┌──────────────────────────────────────────────────────┘
   │  4. issue_auth_code(api_key, redirect_uri)
   │  5. callback?code=...&state=...
   ▼
   ┌──────────┐    6. token?code=...              ┌──────────────┐
   │  Claude  │ ───────────────────────────────► │  oauth.py    │
   │  client  │ ◄─── 7. {access_token: sonar_at_  │ exchange_..  │
   └──────────┘                                   └──────────────┘
        │
        │  8. tools.py.call_sonar() with Bearer token
        ▼
   ┌────────────────────┐
   │  api.getsonar.     │
   │  report/v1/...     │
   └────────────────────┘
```

Six functions:

| Function | Step in flow |
|---|---|
| `create_authorization_url()` | Step 2 — builds the redirect URL to SONAR's login |
| `issue_auth_code()` | Step 4 — issues a 10-min one-time code after user approves |
| `exchange_code_for_token()` | Step 7 — swaps the code for a 30-day access token |
| `validate_token()` | Per-request — checks Bearer token, returns the SONAR API key |
| `revoke_token()` | Logout — deletes the token from the in-memory store |
| `_sign(data)` | HMAC helper — shared signing key from `OAUTH_SECRET` env |

**Superseded in purpose (2026-11-21):** the hosted OAuth server for Claude and
ChatGPT connectors is the Cloudflare Worker in `mcp-remote/` of the main repo
(`SONAR_DECISIONS/remote_mcp_cloudflare.md`). Its tool catalogue is generated
from this package (`mcp-remote/scripts/export_spec.py`) and
`tests/test_remote_spec_sync.py` fails when that export is stale, so re-run
it after changing a tool, price, description or formatter here.

**State storage:** in-memory only (`_auth_codes` and `_access_tokens`
dicts). Fine for single-instance Render deploys; **needs to move to
Redis or Postgres before any horizontal scale-out.** Tokens last 30
days; auth codes 10 minutes.

**Allowed callbacks** are hard-coded to the four Anthropic-mandated
URLs (localhost:6274 + claude.ai/.com `/api/mcp/auth_callback`). Adding
custom callbacks for self-hosted clients requires editing
`ALLOWED_CALLBACKS` in source.

### `server.py` (legacy)
25-line shim. Adds `src/` to `sys.path` and re-exports
`http_server.main()`. Why it exists: the original `Dockerfile` line
`CMD ["python", "server.py"]` is what the deployed Render image runs.
Removing it would break the live deployment without a coordinated
Dockerfile change. New deployments should bypass it and target
`python -m getsonar_mcp.http_server` directly; keep `server.py` until
the next Render deploy cycle.

---

## Configuration matrix

| Env var | Default | Read by | Purpose |
|---|---|---|---|
| `SONAR_API_KEY` | (required) | `client.py:get_api_key_from_env` | Bearer token for the SONAR API |
| `SONAR_API_BASE` | `https://api.getsonar.report` | `client.py:get_api_base` | Override for staging / self-hosted |
| `SONAR_API_TIMEOUT` | `120` | `client.py:get_default_timeout` | Per-request timeout in seconds |
| `SONAR_MCP_LOG_LEVEL` | `INFO` | `__main__.py:_setup_logging` | `DEBUG` for verbose dispatch |
| `MCP_HOST` | `127.0.0.1` | `http_server.py` | HTTP transport bind address (non-loopback needs the two rows below) |
| `SONAR_MCP_ALLOW_REMOTE` | off | `http_server.py` | `1` allows a non-loopback bind (same as `--allow-remote`) |
| `SONAR_MCP_HTTP_TOKEN` | (none) | `http_server.py` | Bearer token, 32+ chars; required beyond loopback, enforced whenever set |
| `MCP_ALLOWED_HOSTS` | (loopback only) | `http_server.py` | Extra allowed `Host` values, comma-separated (`name:*` = any port) |
| `MCP_ALLOWED_ORIGINS` | (loopback only) | `http_server.py` | Extra allowed browser `Origin` values, comma-separated |
| `PORT` | `8080` | `http_server.py` | HTTP transport port |
| `OAUTH_SECRET` | random per-process | `oauth.py:_sign` | HMAC signing key for codes/tokens |
| `SONAR_APP_URL` | `https://getsonar.report` | `oauth.py:create_authorization_url` | OAuth landing page host |

The first four ship with documented defaults (see README); the bottom
four are deployment-internal and only matter when you run the HTTP
transport.

---

## Cross-references

- **User-facing setup:** [README.md](./README.md)
- **Pricing model:** the source of truth for `/run` and `/findings`
  costs is the SONAR pricing page (`/pricing` on getsonar.report).
  Both this doc and `tools.py` reflect that model: €6.00 / `/run`,
  €0.50 / `/findings`, €0.01 per company found by a lookup (a new account's
  first one free); no free findings or report call since 2026-12-13.
- **SONAR backend internals:** see `docs/SONAR_TECHNICAL_OVERVIEW.md` (path
  from the repo root). The MCP server is a thin client over the public
  SONAR API; the heavy lifting (OSINT collection, Haiku→Sonnet
  pipeline, Postgres job-queue worker) all lives in the FastAPI
  backend, not here.
- **OAuth config in production:** the four allowed callback URLs are
  fixed by Anthropic's MCP directory requirements; do not edit
  without coordinating with the directory listing.
