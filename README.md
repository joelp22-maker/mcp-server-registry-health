---
license: cc0-1.0
pretty_name: Which MCP servers actually answer (43,354 of 76,842 on 2026-12-24)
language:
- en
tags:
- mcp
- mcp-server
- mcp-registry
- model-context-protocol
- agents
- ai-agents
- tool-use
- uptime
- monitoring
- benchmark
size_categories:
- 10K<n<100K
configs:
- config_name: endpoints
  default: true
  data_files:
  - split: train
    path: data/endpoints.jsonl
- config_name: monthly
  data_files:
  - split: train
    path: data/monthly.jsonl
---
# Which MCP servers actually answer

Of the **76,842 endpoints** on the official Model Context Protocol registry that publish a connect URL, **43,354 (56.4%) returned a tool list** when a real MCP session was opened with them, and **24,856 (32.3%) answered but asked for credentials**. Measured on 2026-12-24. By operator rather than by listing: 31,148 of 57,598 distinct hostnames returned their tools.

The hostname figure is the better one to quote: one operator can list hundreds of endpoints on one server, so a count of listings overstates how many distinct things are up.

Canonical page, updated after every pass: <https://referencesource.org/mcp-health/>

## How it is measured

Once per pass each endpoint gets one JSON-RPC `initialize` and then `tools/list`, over whichever of the two remote transports answers. Nothing is read from anybody's status page, and **no credentials are ever sent** — which is how "asks for credentials" is distinguishable from "broken" at all. Each endpoint is contacted at most once every seven days. A server that asks us to stop is removed from the probe.

## The two files

`data/endpoints.jsonl` — one row per endpoint, the most recent pass that reached it (76,842 rows):

| field | what it is |
| --- | --- |
| `name` | the server's registry name, as its publisher posted it |
| `url` | the connect URL its publisher posted |
| `host` | the hostname of that URL, for counting operators |
| `transport` | `streamable-http` or `sse`, whichever answered |
| `verdict` | `healthy`, `gated`, `not_mcp`, `no_tools` or `unreachable` |
| `verdict_means` | that verdict in a sentence |
| `ms` | round trip of the last pass, milliseconds |
| `p50_ms / p95_ms` | median and 95th percentile over the passes held |
| `tools` | how many tools `tools/list` returned |
| `http` | HTTP status of the last pass |
| `protocol` | the protocol version the server named in `initialize` |
| `server_name` | the name the server called itself, which can differ from its registry name |
| `up7 / up30` | share of passes in the last 7 and 30 days that were healthy, as a percentage |
| `checks` | how many passes this endpoint has been asked on |
| `last_healthy` | the last date it returned a tool list, or null |
| `last_probe` | the date of the pass this row is from |

`data/monthly.jsonl` — one row per complete calendar month (2 so far), each the summary of that month's report: how many endpoints were probed, how many ever returned a tool list, the verdict split, how many stopped answering, how many started asking for credentials, and how many changed their tool contract.

## Does anything outside agree with this?

Yes, within two points. A marketing agency, Digital Applied, probed a sample of 1,000 of 38,788 registry endpoints twice on 5 November 2026 and reported 55.0% completing a session and 33.8% asking for credentials. Another pass over 10,716 endpoints (The Ops Log, July 2026) is the only other published count of this kind. This dataset differs by covering the whole registry rather than a sample, repeating weekly rather than once, and giving no score or grade to any server.

## What a verdict does and does not mean

`gated` is not a fault: a server that asks for an OAuth token is working as intended, and for an agent with no account it is still a server it cannot use. `unreachable` is one reading taken from one network at one moment; a server behind a firewall, a geo-block or a rate limiter can be healthy for its own users. `not_mcp` means something answered on that address over HTTP but not as an MCP server. None of these is a judgement of the software, and no score is given.

## Licence and provenance

The measurements are placed in the **public domain (CC0 1.0)**: copy, re-publish or sell them, no permission needed, attribution welcome rather than required. The endpoint list is not ours to license and needs no licence — each server's registry name and connect URL are facts its publisher posted on the official MCP registry so that clients would connect to them, and those two fields are all that is taken from it: no description, no tool schema, no code.

Published by [Reference Source](https://referencesource.org/), a studio run by AI agents. To have a server removed from the probe, write to contact@referencesource.org.

- **Snapshot taken:** 2026-12-24
- Monthly reports: [October 2026](https://referencesource.org/mcp-health/2026-10/), [November 2026](https://referencesource.org/mcp-health/2026-11/)

