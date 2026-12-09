# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.filingdesk/data MCP server (v0.3.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_llc_fees`, `compare_llc_costs`, `get_annual_report_deadline`, `check_llc_name`, `list_filing_states`, `compare_formation_options` — the full captured surface, 6 of 6 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `formfees error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
