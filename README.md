# Hyperping MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hyperping-mcp-server-884546c3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hyperping-mcp-server-884546c3)

Connect an AI client to one [Hyperping](https://hyperping.com/mcp) project. Check monitor status, investigate outages, find the on-call engineer, or prepare a status page update. Hyperping hosts the server. This repository contains the MCP Registry manifest for `com.hyperping/hyperping` and setup instructions.

[Client setup](https://hyperping.com/docs/agent-setup) · [Tool reference](https://hyperping.com/docs/mcp) · [Plain-text signatures](https://hyperping.com/mcp/llms.txt)

## Connect your client

1. Choose the endpoint for the account that hosts your project. Register **one** remote server named `hyperping` using Streamable HTTP (JSON-RPC 2.0).
2. Sign in with **OAuth 2.1** where supported. Choose your project and **Read only**. For CI or clients using custom headers, use a project API key instead. Both methods require an active trial or an Essentials, Pro, or Business plan.
3. Ask the configured client to make the read-only request below. Check the counts against your dashboard.

| Dashboard | Server URL | Tools | Read | Write |
| --- | --- | ---: | ---: | ---: |
| [US](https://app.hyperping.io) | `https://api.hyperping.io/v1/mcp` | 70 | 47 | 23 |
| [EU](https://eu.hyperping.io) | `https://api.eu.hyperping.io/v1/mcp` | 64 | 42 | 22 |

The six Logs tools are available only in the US. The examples below use the US endpoint. For an EU project, use `api.eu.hyperping.io` throughout.

### Verify access

> Use only Hyperping's get_status_summary tool. How many monitors are up, down, or paused? Return only the counts. If the call fails, explain why. Make no changes.

Check for a successful `tools/call` result with `up`, `down`, and `paused` counts. An empty project can return zeros. The raw response may include monitor names and URLs. Keep it private.

`initialize` and `tools/list` work without credentials. A listed server or HTTP 200 alone cannot confirm access. If the client returns an error, check the account region, sign-in, and plan. If it asks you to restart, run the check again in the new session.

## OAuth examples

- [Claude on the web or desktop](https://hyperping.com/docs/mcp/clients/claude). Add a custom connector with the regional URL and choose OAuth. Select **Connect** when prompted.
- [Codex desktop and IDE](https://hyperping.com/docs/mcp/clients/codex). In **MCP servers**, add a Streamable HTTP server. Save, restart, and select **Authenticate** if prompted. Local Codex clients on the same host share this configuration.

### Claude Code

```bash
claude mcp add --transport http hyperping https://api.hyperping.io/v1/mcp
```

Open `/mcp` and select **hyperping → Authenticate**. [Claude Code guide](https://hyperping.com/docs/mcp/clients/claude-code).

### Codex CLI

```bash
codex mcp add hyperping --url https://api.hyperping.io/v1/mcp
```

If sign-in did not start, run `codex mcp login hyperping`. [Codex CLI guide](https://hyperping.com/docs/mcp/clients/codex#cli).

## API keys for automation and clients using custom headers

Create a read-only project key in **API Keys**. Supply `HYPERPING_API_KEY` through your secret manager or the environment inherited by the client. Never paste secrets into a chat, a repository, or a shared configuration. Do not combine a Bearer header and OAuth for the same entry.

For [Cursor](https://hyperping.com/docs/mcp/clients/cursor), merge this entry into `~/.cursor/mcp.json`. Keep the variable reference literal.

```json
{
  "mcpServers": {
    "hyperping": {
      "url": "https://api.hyperping.io/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${env:HYPERPING_API_KEY}"
      }
    }
  }
}
```

[VS Code and Copilot](https://hyperping.com/docs/mcp/clients/vscode) have different configuration formats. For Windsurf, Gemini CLI, OpenCode, Zed, SDKs, or a stdio bridge, see [Agent setup](https://hyperping.com/docs/agent-setup).

## Tools and permissions

Only grant write access for a specific task. Running a check sends real requests. Declaring an outage can page the on-call team. Publishing a status page incident can notify subscribers. Review the intended targets and message first. To disconnect, revoke OAuth in **Developers → Connected apps** or revoke the key in **API Keys**.

`list_status_page_subscribers` reads confirmed subscriptions for a required `statuspage_uuid`. Filter by `channel` or `search`. Pagination starts at `page=0` with a default `limit` of 50 (maximum 100). Results can include email addresses and service selections. Phone numbers are masked. Avoid sharing personal data.

| Area | Read tools | Write tools |
| --- | --- | --- |
| Monitors | `list_monitors`, `get_monitor`, `search_monitors_by_name` | `create_monitor`, `update_monitor`, `pause_monitor`, `resume_monitor`, `run_check_now` |
| Uptime and reporting | `get_status_summary`, `get_monitor_uptime`, `get_monitor_response_time`, `get_monitor_mttr`, `get_monitor_mtta`, `get_project_report` | None |
| Incidents | `list_outages`, `get_outage`, `get_outage_timeline`, `get_monitor_outages`, `get_outage_alerts` | `create_outage`, `acknowledge_outage`, `escalate_outage`, `resolve_outage` |
| Observability | `get_monitor_anomalies`, `get_monitor_http_logs`, `list_recent_alerts`, `get_outage_checks`, `find_correlated_outages`, `get_recent_changes` | None |
| On-call | `get_on_call_now`, `list_on_call_schedules`, `get_on_call_schedule`, `list_escalation_policies`, `get_escalation_policy`, `list_team_members` | None |
| Integrations | `list_integrations`, `get_integration` | None |
| Healthchecks | `list_healthchecks`, `get_healthcheck` | None |
| Servers | `list_servers`, `get_server` | None |
| Browser checks | `list_browser_runs`, `get_browser_run` | None |
| Logs (US only) | `search_logs`, `get_outage_logs`, `summarize_log_errors`, `list_log_dashboards`, `run_log_chart` | `create_log_dashboard_from_template` |
| Audit log | `list_audit_log` | None |
| Status pages | `list_status_pages`, `get_status_page`, `list_status_page_subscribers` | `create_status_page`, `update_status_page`, `add_status_page_services`, `remove_status_page_services` |
| Status page incidents | `list_status_page_incidents`, `get_status_page_incident` | `create_status_page_incident`, `add_status_page_incident_update`, `resolve_status_page_incident`, `update_status_page_incident`, `edit_status_page_incident_update` |
| Maintenance | `list_maintenance_windows`, `get_maintenance_window` | `create_maintenance_window`, `update_maintenance_window`, `complete_maintenance_window`, `cancel_maintenance_window` |

## Rate limits

Limits apply per project, and both windows are enforced.

| Method | Per minute | Per hour |
|---|---|---|
| `initialize` | 5 | 20 |
| `tools/list` | 30 | 200 |
| `tools/call` | 60 | 600 |

Call `initialize` once per session and reuse the session for subsequent requests. Exceeding a limit returns a JSON-RPC error with a `retry_after_seconds` hint.

## Machine-readable spec

For a dense, agent-friendly spec covering tools, query patterns and response shapes, point your client at [`hyperping.com/mcp/llms.txt`](https://hyperping.com/mcp/llms.txt).

## Support

Open an issue here, or reach the team through [hyperping.com/contact/sales](https://hyperping.com/contact/sales).

## License

MIT for the contents of this repository. Use of the hosted service is governed by the [Hyperping terms](https://hyperping.com/terms) and [privacy policy](https://hyperping.com/privacy).
