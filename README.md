# Double AIgents DSAR MCP server

[![Double AIgents DSAR MCP server](https://glama.ai/mcp/servers/JimmyBoy-Git/doubleaigents-dsar-mcp/badges/score.svg)](https://glama.ai/mcp/servers/JimmyBoy-Git/doubleaigents-dsar-mcp) [![Double AIgents DSAR MCP connector](https://glama.ai/mcp/connectors/com.doubleaigents.www/dsar/badges/score.svg)](https://glama.ai/mcp/connectors/com.doubleaigents.www/dsar)

A public, read-only [MCP](https://modelcontextprotocol.io) server for GDPR subject access requests (DSARs) and personal data breaches, for the UK, the EU and Switzerland.

**Endpoint (Streamable HTTP, no auth, no key):** `https://www.doubleaigents.com/api/mcp`
**Official MCP registry:** `com.doubleaigents.www/dsar`

## Tools

| Tool | What it does |
|---|---|
| `dsar_deadline` | Due date for a subject access request (UK GDPR Art 12A, EU GDPR Art 12(3), Swiss revFADP), with extension rules |
| `breach_clock` | 72-hour breach notification deadline (UK/EU Art 33), to the hour; Swiss rule |
| `dsar_letter_template` | Acknowledgement, extension and clarification letters, UK/EU/CH wording |
| `dsar_quote` | Fixed price for an outsourced DSAR by page count (GBP/EUR/CHF) |
| `dsar_service_info` | What the Double AIgents DSAR service covers |
| `dsar_request_scoping` | How to start a request (returns a mailto link; stores nothing) |
| `breach_triage` | Likely reportability of a breach (unlikely / borderline / likely / high risk), with reasons and the 72-hour deadline |
| `ai_tool_check` | DPIA screening and EU AI Act risk flags for an AI tool, with sources |
| `hr_retention` | How long to keep 14 common UK HR records, with the legal source |
| `dsar_search_checklist` | Where to search for an employee DSAR |

General information, not legal advice. The controller decides.

## Use it

Claude Code:

```bash
claude mcp add --transport http doubleaigents-dsar https://www.doubleaigents.com/api/mcp
```

Any MCP client that supports Streamable HTTP: point it at the endpoint above.

## Try it on Glama

The server is listed on [Glama](https://glama.ai/mcp/servers/JimmyBoy-Git/doubleaigents-dsar-mcp). There you can browse its tools and check its quality score, or test it online in the [MCP Inspector](https://glama.ai/mcp/inspector) before you add it to your client.

Also listed in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.doubleaigents.www/dsar) and on [plug.directory](https://plug.directory/servers/com.doubleaigents.www/dsar).

## Who runs it

Double AIgents does fixed-price DSAR redaction and CCTV redaction for UK employers, HR teams and law firms: we search, redact third-party data, apply exemptions with written reasons and check every pack twice. [See the service](https://www.doubleaigents.com/subject-access-request-redaction-uk).

## Privacy

Stateless. No storage, no accounts. Usage is counted as one log line per call (time, method, tool name, success); no arguments, IP addresses or user agents are logged.

## Code

`api/mcp.ts` (the Vercel serverless function) and `src/lib/dpTools.ts` (the shared rules, also used by the free tools page at https://www.doubleaigents.com/free-tools) are mirrored from our site. No dependencies.

## About

[Double AIgents Ltd](https://www.doubleaigents.com), registered in England and Wales, company no. 17513072, ICO registration ZC272947. Contact: james@doubleaigents.com.

MIT licence.
