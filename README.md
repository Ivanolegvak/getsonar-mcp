<!-- mcp-name: report.getsonar/sonar-mcp -->

# getsonar-mcp

[![PyPI version](https://img.shields.io/pypi/v/getsonar-mcp.svg)](https://pypi.org/project/getsonar-mcp/)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-4f46e5)](https://registry.modelcontextprotocol.io/v0/servers?search=report.getsonar/sonar-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Getsonar Mcp on AI Agents Listing](https://aiagentslisting.com/getsonar-mcp/badge.svg?claim=da803e32c22464740a0b0b1eec240924)](https://aiagentslisting.com/mcp/getsonar-mcp)

MCP server for [SONAR](https://getsonar.report/integrations?utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4): **KYB due diligence on vendors, partners and resellers**, callable from your AI assistant.

Ask Claude, Cursor or Windsurf whether a company exists and is in good standing, or to screen it, and it gets back the company register record, sanctions and PEP matches, offshore-leak records and adverse media, each finding naming the kind of source it came from.

> SONAR is a due-diligence aid built on public records. It is **not** a regulated AML/KYC provider and its output is not a compliance decision: a human reviews the findings.

## Features

- **Company register lookup**: a search of the company register, live or from SONAR's regularly refreshed copy (more than 40 countries; in some of them only LEI records, so a miss there means "no LEI record"; PL, BE, BR and CA by number only; every US state but California): exists or not, active, good standing, legal form, address, VAT number, previous names, officers and filings where the register publishes them. €0.01 only when the company is found. A new account's one free lookup gives the name, number, status and legal form only
- **Company registers in the KYB check**: national company registers in many countries for legal name, number, status, address, and officers and owners where the register publishes them (many registers publish no owners)
- **Sanctions and PEP screening**: eight sanctions lists (among them the US, EU, UN, UK and Swiss lists) and PEP data
- **Offshore-leak records**: Panama, Paradise and Pandora Papers, Bahamas Leaks
- **UK regulatory records**: financial regulator, disqualified directors and insolvency notices
- **Adverse media**: news, complaints and reviews from up to 10 years back
- **Three call shapes**: a register lookup (the quickest), structured screening findings (the tools poll the API's 202 + poll URL for you) or a full written report (async, can take several minutes)

Works with **Claude.ai**, **Claude Desktop**, **Claude Code**, **Cursor**, **Codex CLI**, **Windsurf**, **VS Code** and any other [Model Context Protocol](https://modelcontextprotocol.io) client. Listed in the official MCP Registry as `report.getsonar/sonar-mcp`.

## Pricing

The API is pay per call:

| Call | Price |
|---|---|
| Company lookup (`company_lookup`, `company_officers`) | €0.01 when the company is found, free when not; a new account's first one found is free |
| `/findings` (`kyb_findings`, `adverse_media`) | €0.50 |
| `/run` (`kyb_run_submit`) | €6.00 |
| `check_report_status`, `account_balance` | free |

**Your first company found is free**: one free lookup per account, with the name, number, status and legal form only (no address, dates, directors, officers or owners). Every other call is paid from a prepaid balance: top up from €5 at [getsonar.report/developer/keys](https://getsonar.report/developer/keys?from=mcp&utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4). The web app's prices are on [getsonar.report/pricing](https://getsonar.report/pricing?utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4).

## Installation

There are two ways to connect. Use the hosted server where your client supports it.

- **Hosted server (recommended)**: `https://sonar-mcp.sonar-mcp-remote.workers.dev/mcp` (Streamable HTTP). Nothing to install and no API key in any file. The first time your client connects it opens a browser window: select **Continue** on the consent page, sign in to your SONAR account (or sign up) and confirm with **Connect**. SONAR then creates an API key for that connection (named "MCP connector: <app>", listed and revocable under [Developer → API keys](https://getsonar.report/developer/keys)) and the client keeps only an OAuth token. Same seven tools, same prices.
- **Local server**: `uvx getsonar-mcp` runs on your computer over stdio with your API key in `SONAR_API_KEY`. Use it for clients without remote sign-in, or to keep the key under your own control.

For the local server, get an API key:

1. Sign up at [getsonar.report](https://getsonar.report/?utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4)
2. Open [Developer → API keys](https://getsonar.report/developer/keys?from=mcp&utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4)
3. Click **Create API Key** and copy the `sk-sonar-...` key

The local server needs [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (it provides `uvx`); `uvx getsonar-mcp` fetches and runs the latest release. With pipx instead: `pipx install getsonar-mcp`, then use `getsonar-mcp` as the command.

### Claude Desktop and Claude.ai

Hosted: in Claude (web or Desktop) open **Customize > Connectors**, click **+ Add**, then **Add custom connector**. Name it `SONAR`, paste the URL below, click **Continue** through the authentication settings, then **Add**, and sign in when asked.

```text
https://sonar-mcp.sonar-mcp-remote.workers.dev/mcp
```

On Team and Enterprise plans an owner adds it first under **Organization settings > Connectors**; members then click **Connect**. The Free plan allows one custom connector.

Local alternative: download `sonar-kyb.mcpb` from the latest [GitHub release](https://github.com/Ivanolegvak/getsonar-mcp/releases), double-click it (or drag it into Claude Desktop, or **Settings > Extensions > Advanced settings > Install Extension...**) and paste your API key when asked. Claude Desktop stores the key in the system keychain and sets up Python with uv itself.

Or by hand: edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "sonar": {
      "command": "uvx",
      "args": ["getsonar-mcp"],
      "env": {
        "SONAR_API_KEY": "sk-sonar-YOUR_KEY_HERE"
      }
    }
  }
}
```

Restart Claude Desktop. The seven SONAR tools appear in the tools menu. If they don't, Claude Desktop may not find `uvx` on its PATH: replace `"uvx"` with the full path that `which uvx` prints (e.g. `/Users/you/.local/bin/uvx`).

### Claude Code

Hosted:

```bash
claude mcp add --transport http sonar https://sonar-mcp.sonar-mcp-remote.workers.dev/mcp
```

Then run `/mcp` in Claude Code, select `sonar` and sign in. Add `--scope user` to make it available in every project.

Local alternative:

```bash
claude mcp add sonar --env SONAR_API_KEY=sk-sonar-YOUR_KEY_HERE -- uvx getsonar-mcp
```

Check either with `claude mcp list`.

### Claude plugin

The `getsonar-kyb` Claude plugin (the `claude-plugin/` folder of this repository: `.claude-plugin/plugin.json` and `.mcp.json`) packages the hosted server above: it runs nothing on your computer and needs no API key or `uv`. In claude.ai and Cowork, connect it from the plugin's **Connectors** tab; Claude Code connects directly (check with `/mcp`).

### Cursor

Local server (the hosted server does not accept Cursor's sign-in address yet): edit `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "sonar": {
      "command": "uvx",
      "args": ["getsonar-mcp"],
      "env": {
        "SONAR_API_KEY": "sk-sonar-YOUR_KEY_HERE"
      }
    }
  }
}
```

### Codex CLI

Hosted:

```bash
codex mcp add sonar --url https://sonar-mcp.sonar-mcp-remote.workers.dev/mcp
```

Codex opens the sign-in page itself; to sign in again later, run `codex mcp login sonar`. The command writes this to `~/.codex/config.toml`, which you can also edit by hand:

```toml
[mcp_servers.sonar]
url = "https://sonar-mcp.sonar-mcp-remote.workers.dev/mcp"
```

### Windsurf

Local server (Windsurf's sign-in for remote servers is not confirmed with SONAR yet): edit `~/.codeium/windsurf/mcp_config.json` (or Windsurf Settings → Cascade → MCP servers → View raw config):

```json
{
  "mcpServers": {
    "sonar": {
      "command": "uvx",
      "args": ["getsonar-mcp"],
      "env": {
        "SONAR_API_KEY": "sk-sonar-YOUR_KEY_HERE"
      }
    }
  }
}
```

### VS Code

Local server (the hosted server does not accept VS Code's sign-in addresses yet): create `.vscode/mcp.json` in your project. VS Code asks for the key when the server first starts, so it stays out of the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "sonar-api-key",
      "description": "SONAR API key (sk-sonar-...)",
      "password": true
    }
  ],
  "servers": {
    "sonar": {
      "type": "stdio",
      "command": "uvx",
      "args": ["getsonar-mcp"],
      "env": {
        "SONAR_API_KEY": "${input:sonar-api-key}"
      }
    }
  }
}
```

### Other clients

Gemini CLI, Zed, Continue.dev, Cline and other clients run the local server with the same command, args and env; see your client's MCP docs for where the config lives.

## Configuration (local server)

| Variable | Default | Purpose |
|---|---|---|
| `SONAR_API_KEY` | (required) | Your `sk-sonar-...` API key (or an `sk-sonar-test-...` sandbox key, see below) |
| `SONAR_API_BASE` | `https://api.getsonar.report` | Override for staging or self-hosted SONAR |
| `SONAR_API_TIMEOUT` | `120` | Per-request timeout in seconds |
| `SONAR_MCP_LOG_LEVEL` | `INFO` | `DEBUG` for verbose logs (stderr) |

### Self-hosted HTTP transport

`getsonar-mcp-http` serves the same tools over Streamable HTTP for one user, using the `SONAR_API_KEY` it was started with. It listens on `127.0.0.1:8080` only and rejects requests whose `Host` or browser `Origin` is not local. To listen on another address you must pass `--allow-remote` (or `SONAR_MCP_ALLOW_REMOTE=1`) and set `SONAR_MCP_HTTP_TOKEN` (32+ characters); clients then send `Authorization: Bearer <token>`. `MCP_ALLOWED_HOSTS` and `MCP_ALLOWED_ORIGINS` (comma-separated) add names to the allowlists. For most setups use stdio (above) or the hosted server, which signs you in with OAuth.

## Tools

| Tool | What it does | Price |
|---|---|---|
| `company_lookup` | Register check: does the company exist, is it active and in good standing | €0.01 if found |
| `company_officers` | A company's officers from its register, current and former | €0.01 if found |
| `kyb_findings` | KYB screening: sanctions, PEP, owners where the register publishes them, adverse media and the register | €0.50 |
| `kyb_run_submit` | Submit a full KYB report, returns a `run_id` | €6.00 |
| `adverse_media` | Negative news, complaints and reviews | €0.50 |
| `check_report_status` | Poll a report submitted with `kyb_run_submit` | free |
| `account_balance` | Balance, free calls and free lookups remaining | free |

All tools return Markdown for the model to read. Which one to use:

- "Does this company exist / is it registered / is it active?": `company_lookup` (€0.01)
- "Who are its directors?": `company_lookup` with `include: ["officers"]`, or `company_officers` (€0.01)
- "Screen it for sanctions, PEP, offshore leaks or bad press": `kyb_findings` (€0.50)
- "Give me a full written KYB report": `kyb_run_submit` then `check_report_status` (€6.00)

### `company_lookup`

Input:

```json
{ "country": "GB", "company_name": "Tesco PLC", "include": ["officers", "filings"] }
```

`country` (ISO code) is required, plus `company_name` or `registration_number` (a number is matched exactly and decides alone; PL, BE and BR take a number only). `state` is required for the US: every state but California (NY, CO, OR, CT, TX, PA, FL, IA, DC read by SONAR; the others through a data partner, which can take up to a minute). `include` is optional and adds nothing to the price of a paid lookup: `officers` (GB, CZ, SK, NO, FR) and `filings` (GB, FR) of the found company. The free lookup gives neither.

The name rule is strict: case, punctuation, accents and the spelling of the legal form are set aside, any other difference is another company, so a look-alike name is `NOT_FOUND`.

Output: a headline, then the API's full JSON answer (every field, nothing dropped):

```markdown
# Company lookup: Tesco PLC (GB): **FOUND**
- TESCO PLC (00445790): active (register: active)
- Good standing: yes (active, no default or insolvency marker on the register)
- Charged: €0.01 · Free lookups left: 0

Full answer:
{"query": ..., "status": "FOUND", "matches": [{"name": "TESCO PLC", "good_standing": true, "officers": [...], "filings": [...], ...}], "truncated": null, "coverage_note": null, ...}
```

`good_standing` is `false` when the company is closed or the register marks a default or insolvency (GB: accounts or confirmation statement overdue, strike-off pending), and `null` where the register publishes no such markers. `truncated: true` (FR) means the register holds more companies of the name than it returned: search by number. `coverage_note` (US) says what the state register holds, so a `NOT_FOUND` reads for what it is.

On the free lookup the paid fields are `null` with the reason `paid_only`, and the headline carries a "Free lookup" line that says what is left out.

### `company_officers`

Input:

```json
{ "country": "GB", "registration_number": "00445790" }
```

Output: a headline (current and former officer counts, price) and the full JSON: name, role, person or company, `appointed_on`, `resigned_on`. GB, CZ, SK, NO, FR. Priced like a lookup. If your one free lookup pays for the call, no officers and no counts are returned; the headline says so.

### `kyb_findings`

Input:

```json
{ "company_name": "Tesco PLC", "website": "https://www.tesco.com", "country": "GB", "registration_number": "00445790" }
```

`company_name` is required. Pass `country` (and `state` for the US): without it no company register is searched and the answer says `NOT_SEARCHED`. `registration_number` and `vat_number` are optional. `website` is optional but strongly recommended: it separates the company from unrelated ones sharing the name.

Output (abridged, values illustrative):

```markdown
# KYB Screening: Tesco PLC
Sources checked: 42 · Processing time: 41250ms

## Company register: **FOUND** (GB)
- Registered name: TESCO PLC
- Number: 00445790
- Status: active
- Good standing: yes (active, no default or insolvency marker on the register)

**Found data**: corporate_registration, directors_officers, adverse_media
**Checked, clean** (the check ran and returned nothing about the company): sanctions_screening, offshore_leaks

## Corporate Registration (confidence: HIGH)
- **TESCO PLC (00445790), active**
  Public limited company
  Source: company_register
```

Each finding names the kind of source (`company_register`, `sanctions_lists`, `offshore_records`, `news_search`, ...); news articles keep their link.

### `kyb_run_submit`

Input: same as `kyb_findings`. Output:

```markdown
Report submitted.
- Run ID: `3f6c...`
- Status: pending
- Estimated time: 90 seconds

Call `check_report_status` with run_id='3f6c...' and agent_type='kyb-diligence' in 30-60 seconds to get the result.
```

### `check_report_status`

Input:

```json
{ "run_id": "3f6c...", "agent_type": "kyb-diligence" }
```

`agent_type` is `kyb-diligence` (default) or `adverse-media`. While the report runs it answers `Report status: running. Still processing, check again in 15-30 seconds.`; when done it returns a compact summary: overall verdict and risk level, company details, a PASS / REVIEW / FLAG table of checks, risk flags, directors and sanctions coverage.

### `adverse_media`

Input: same as `kyb_findings`. Output: the same Markdown shape as `kyb_findings`, limited to news, complaints and review sites (no sanctions or PEP screening).

### `account_balance`

Input: none. Output:

```markdown
# Account usage: 2026-11
- Calls this month: **0**
- Free trial calls remaining: **0** (new accounts get none)
- Pre-paid balance: **€5.00**
- Free company lookups remaining: **1** (spent only when a lookup finds the company)
```

## Example prompts

> "Is Tesco PLC an active UK company in good standing? Who are its directors?"

The model calls `company_lookup` with `country: "GB"` and `include: ["officers"]`: one call, €0.01.

> "Run a KYB check on Tesco PLC (tesco.com) and tell me if anything needs a closer look."

The model calls `kyb_findings`, reads the structured findings and points out sanctions, register or adverse-media hits with their kind of source.

> "Get a full KYB report on Wise Payments Limited and summarise it when it's done."

The model calls `kyb_run_submit`, then `check_report_status` until the report is complete.

> "What is my balance, and is my free lookup still there?"

The model calls `account_balance`.

## Verify your install

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) starts the server and lists its tools:

```bash
SONAR_API_KEY=sk-sonar-YOUR_KEY_HERE npx @modelcontextprotocol/inspector uvx getsonar-mcp
```

Listing tools works without a key; calling one needs a valid key.

## Test without paying (sandbox key)

Create a test key (`sk-sonar-test-...`) on [Developer → API keys](https://getsonar.report/developer/keys?from=mcp&utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4) and put it in `SONAR_API_KEY`. It answers `company_lookup`, `company_officers` and `account_balance` with fixed, made-up scenarios, never calls a register and is never charged:

| `company_name` | Number | Answer |
|---|---|---|
| SONAR Sandbox Found Ltd | 1 | FOUND, active |
| SONAR Sandbox Dissolved Ltd | 2 | FOUND, inactive |
| SONAR Sandbox Ambiguous Ltd | | AMBIGUOUS |
| SONAR Sandbox Unavailable Ltd | 3 | 503, register unavailable |
| anything else | any other | NOT_FOUND |

The number must still be in the country's format (for GB, `00000001`). A test key cannot run `kyb_findings`, `adverse_media` or `kyb_run_submit` (403 `SANDBOX_KEY`).

## Use the API without MCP

The MCP server is a thin client over the SONAR REST API. To call it directly:

```bash
export SONAR_API_KEY=sk-sonar-YOUR_KEY_HERE

# Register lookup: €0.01 when found, free when not. Your first one found is free,
# without officers, address or dates
curl -X POST 'https://api.getsonar.report/v1/companies/lookup' \
  -H "X-API-Key: $SONAR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"country":"GB","company_name":"Tesco PLC","include":["officers"]}'

# Structured findings: €0.50. 200 within ?wait= s (default 120),
# else 202 {"job_id", "poll_url"}: GET the poll_url until 200
curl -X POST 'https://api.getsonar.report/v1/agents/kyb-diligence/findings' \
  -H "X-API-Key: $SONAR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"company_name":"Tesco PLC","website":"https://www.tesco.com","country":"GB"}'

# Full report: async, can take several minutes, €6.00; returns {"run_id": ..., "status": "pending"}
curl -X POST 'https://api.getsonar.report/v1/agents/kyb-diligence/run' \
  -H "X-API-Key: $SONAR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"company_name":"Tesco PLC","website":"https://www.tesco.com"}'

# Poll until status is "completed"
curl 'https://api.getsonar.report/v1/agents/kyb-diligence/run/RUN_ID' -H "X-API-Key: $SONAR_API_KEY"

# Free public link to the finished report (no key needed to open it); DELETE revokes it
curl -X POST 'https://api.getsonar.report/v1/agents/kyb-diligence/run/RUN_ID/share' -H "X-API-Key: $SONAR_API_KEY"

# Usage, balance and free lookups left
curl 'https://api.getsonar.report/v1/usage' -H "X-API-Key: $SONAR_API_KEY"
```

Agents: `kyb-diligence` (registers, sanctions, PEP, owners where the register publishes them, adverse media) and `adverse-media` (negative news only). The `website` field must be an `http://` or `https://` URL. Full OpenAPI spec: [api.getsonar.report/docs](https://api.getsonar.report/docs). Developer guide: [getsonar.report/developers](https://getsonar.report/developers?utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4).

## Troubleshooting

**Tools don't appear** (local server): check the config file is valid JSON, restart the client, and run `uvx --version` in a terminal to confirm `uv` is installed.

**Hosted server asks you to sign in again**: the connection's "MCP connector" key was deleted under Developer → API keys, or the client dropped its token. Sign in again from the client (Claude Code: `/mcp`; Codex: `codex mcp login sonar`).

**`401 Unauthorized`**: `SONAR_API_KEY` is missing or wrong. Check it at [getsonar.report/developer/keys](https://getsonar.report/developer/keys?from=mcp&utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4).

**`402 Payment Required`**: your balance is too low (a new account has one free lookup and no free call). Top up from €5 at [getsonar.report/developer/keys](https://getsonar.report/developer/keys?from=mcp&utm_source=mcp-readme&utm_medium=directory&utm_campaign=mcp-2026q4).

**`403 SANDBOX_KEY`**: a test key only runs `company_lookup`, `company_officers` and `account_balance`. Use a live key for screening and reports.

**`429`**: rate limit. `kyb_findings`, `adverse_media` and `kyb_run_submit` allow 10 calls a minute per key by default; lookups allow at least 120.

**`registry_match: NOT_SEARCHED`** in `kyb_findings`: pass `country` (and `state` for the US).

**Timeouts**: raise `SONAR_API_TIMEOUT`. A full report can take several minutes; poll with `check_report_status` rather than waiting on one call.

**`uvx getsonar-mcp` runs an old version**: uvx caches environments. Run `uvx getsonar-mcp@latest` once, or `uv cache clean getsonar-mcp`.

**Wrong company in the results**: pass `country` and `registration_number` (or `website`). Short brand names collide with unrelated companies in news search; SONAR drops those collisions when it knows the domain.

## Development

```bash
uv sync
uv run pytest        # stdio smoke test and formatter tests against a fake API, no network
```

Maintainers: [ARCHITECTURE.md](./ARCHITECTURE.md) covers the module layout and the stdio / HTTP transports. More about SONAR: [getsonar.report](https://getsonar.report).

## Privacy Policy

The full policy is at [getsonar.report/privacy](https://getsonar.report/privacy). For this server in short:

- **What it collects and sends**: the arguments of each tool call (company name, country, registration number, website, VAT number, run IDs) and your `SONAR_API_KEY`, sent over HTTPS to the SONAR API at `api.getsonar.report` (or the `SONAR_API_BASE` you set). Nothing goes to any other destination, and there is no telemetry.
- **Hosted server (connectors and the Claude plugin)**: your client sends the same tool arguments to the hosted server at `sonar-mcp.sonar-mcp-remote.workers.dev` (a Cloudflare Worker run by SONAR), which forwards them to `api.getsonar.report` with the API key created when you connected. The Worker keeps only OAuth records (client registrations, grants and hashed tokens; the connection's key is stored encrypted inside the grant) and no report data. Revoking the "MCP connector" key under Developer → API keys disconnects it.
- **Use and storage**: the API uses them to answer the call, bill it to your balance and keep your report history; the server itself writes nothing to disk and logs only to stderr. Claude Desktop keeps the API key in the system keychain (one-click .mcpb install; with a manual claude_desktop_config.json the key is stored in that file).
- **Third parties**: to answer a call SONAR queries public sources (company registers, sanctions and PEP lists, ICIJ Offshore Leaks, news search) about the company you asked about, and shares personal data only with the providers on its [Subprocessors](https://getsonar.report/legal/subprocessors) page. SONAR does not sell personal data.
- **Retention**: Retention follows the [privacy policy](https://getsonar.report/privacy). Deleting your SONAR account deletes your reports, keys and usage records at once; the policy lists the exceptions (tax records, backups).
- **Contact**: ivan@getsonar.report.

## Support

Email **ivan@getsonar.report** or open an issue on [GitHub](https://github.com/Ivanolegvak/getsonar-mcp/issues).

## License

MIT, see [LICENSE](LICENSE).
