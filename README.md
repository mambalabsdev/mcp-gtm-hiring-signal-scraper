# GTM Hiring Signal Scraper MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-gtm-hiring-signal-scraper-e5bb8a5e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-gtm-hiring-signal-scraper-e5bb8a5e)

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-gtm-hiring-signal-scraper/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-gtm-hiring-signal-scraper) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-gtm-hiring-signal-scraper%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-gtm-hiring-signal-scraper&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-gtm-hiring-signal-scraper)](https://www.npmjs.com/package/@mambalabsdev/mcp-gtm-hiring-signal-scraper) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-gtm-hiring-signal-scraper)](https://www.npmjs.com/package/@mambalabsdev/mcp-gtm-hiring-signal-scraper) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-gtm-hiring-signal-scraper)](https://github.com/mambalabsdev/mcp-gtm-hiring-signal-scraper/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-gtm-hiring-signal-scraper) <a href="https://serverdex.io/server/com-mambabuilt-mcp-gtm-hiring-signal-scraper?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="GTM Hiring Signal Scraper: listed on Serverdex" width="123" height="40" loading="lazy"></a>

<a href="https://mcprush.com/to/gtm-hiring-signal-scraper-mcp?ref=badge"><img width="380" height="200" src="https://mcprush.com/badge/gtm-hiring-signal-scraper-mcp/card.svg" alt="Gtm Hiring Signal Scraper MCP server" /></a>

An MCP server that detects go-to-market hiring activity from company career pages. It wraps the Mamba Labs GTM Hiring Signal Scraper on Apify and returns Clay-ready flat JSON to any MCP client.

![GTM Hiring Signal Scraper output sample](docs/screenshots/gtm-hiring-signal-scraper.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Inputs](#inputs)
- [Output](#output)
- [Example output](#example-output)
- [Features](#features)
- [Full actor documentation](#full-actor-documentation)
- [Mamba Labs GTM Suite](#mamba-labs-gtm-suite)
- [License](#license)

## What it does

Give it a company domain and it scans that company's job board for sales, marketing, and revenue operations roles across Greenhouse, Lever, Ashby, Workable, SmartRecruiters and Personio. You get back one row that reads how hard that company is hiring for go-to-market and who it is hiring: leaders, managers, or individual contributors, split by function, ready to drop into Clay, a CRM, or an AI agent workflow. All of the scraping runs on Apify. This package is a thin client that calls the actor and hands back the result.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config:

```json
{
  "mcpServers": {
    "mamba-gtm-hiring": {
      "command": "npx",
      "args": ["-y", "@mambalabsdev/mcp-gtm-hiring-signal-scraper"],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Get your token at https://console.apify.com/account/integrations, paste it in, and restart Claude Desktop. The `scan_gtm_hiring_signals` tool will be available.

## Prerequisites

- Node.js 18 or newer
- An Apify account with an API token

## Example prompts

- "Check if stripe.com is hiring for go-to-market roles right now."
- "Scan openai.com for sales and revenue operations job postings."
- "Is datadoghq.com ramping up GTM hiring? Use the GTM hiring scanner."
- "Pull the GTM hiring signal for figma.com and list which roles are open."
- "Scan stripe.com, figma.com, and notion.so for GTM hiring in one batch."

## Inputs

- `domain` (required): the bare company domain, no `https://` and no trailing slash. Example: `stripe.com`
- `role_filter` (optional): accepted but not applied in the current actor build; every GTM role is classified. Read `gtm_function_mix_json` for one function.
- `ats_slug` (optional): override the ATS board slug when it differs from the domain. Example: `clay.com` uses `claylabs` on Ashby.
- `domains` (optional): a list of bare domains scanned in one run when `mode` is `batch`, one row per company. `domain` is still required by the schema, so pass the first domain there too.
- `mode` (optional): `single` (default) scores `domain`; `batch` scores every entry in `domains`; `velocity` compares this run against `previous_gtm_role_count` and `previous_run_date` to report role changes since the last run.
- `include_role_details` (optional): when true, adds the full per role array (title, department, location, URL). Default false.
- `previous_gtm_role_count` (optional): the GTM role count from your previous run for this domain. Used in velocity mode to compute the delta, which is what makes a scheduled run cheap.
- `previous_run_date` (optional): ISO date of your previous run for this domain, for example `2026-07-15`. Used in velocity mode to report the days between runs.
- `previous_gtm_roles_detected` (optional): the `gtm_roles_detected` value from your previous run. Unlocks `change_detected`, `new_gtm_roles`, and `removed_gtm_roles`.
- `max_charge_usd` (optional): a cost cap in USD for this run. The actor stops before an item that could take its charges past this amount. Omit it to rely on the maximum cost per run set in Apify.

## Output

The tool returns the actor's flat JSON for the scanned company. Fields include the detected ATS platform, the count of open GTM roles, the matched role titles and their categories, a seniority read, and the role mix: `gtm_leader_roles`, `gtm_manager_roles`, `gtm_ic_roles`, `gtm_function_mix_json`, and `gtm_primary_function`. Companies on an ATS outside those six come back with a null platform, null counts, `degraded: true`, and no error. See the Apify Store page for the full output schema.

## Example output

```json
{
  "domain": "stripe.com",
  "company_name": "stripe",
  "gtm_hiring_signal": true,
  "ats_platform": "greenhouse",
  "gtm_role_count": 12,
  "signal_strength": "high",
  "top_gtm_role": "Head of Revenue",
  "gtm_leader_roles": 2,
  "gtm_manager_roles": 3,
  "gtm_ic_roles": 7,
  "gtm_primary_function": "sales",
  "career_page_url": "https://job-boards.greenhouse.io/stripe",
  "run_date": "2026-05-28"
}
```

## Features

- Cascading ATS detection: Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Personio
- GTM role filtering with 3-tier signal strength (high, medium, low)
- Flat JSON output designed for Clay column mapping
- Role mix per company: leaders, managers, and individual contributors, by function
- Optional ats_slug input
- Batch mode (`domains`) and velocity mode for scheduled runs

## Pricing

Price per event on the Apify FREE plan, from the live pricing record; paid Apify plans pay less per event.

| Event | Price (USD) |
| --- | --- |
| result (`apify-default-dataset-item`) | 0.05 |
| Actor Start (`apify-actor-start`) | 0.00005 |

## Full actor documentation

This server is a thin client and holds no scraping logic. For the complete input and output reference, pricing, and run history, see the Apify Store page:

https://apify.com/mambalabs/gtm-hiring-signal-scraper

---

## Mamba Labs GTM Suite

This server is one of 103 Mamba Labs MCP servers, each a thin client for one Mamba Labs actor on Apify. Every actor returns flat, Clay-ready rows that join on the company domain.

- Browse every server: https://mambabuilt.com/servers
- Browse every actor on the Apify Store: https://apify.com/mambalabs

> Built by [Mamba Labs](https://mambabuilt.com) | [npm](https://www.npmjs.com/org/mambalabsdev) | [Apify Store](https://apify.com/mambalabs)

## License

MIT

Built by Mamba Labs. https://apify.com/mambalabs
