<div align="center" style="padding-top: 12px;">
  <a href="https://netzo.ai" target="_blank">
    <img style="background: transparent; height: 96px;" src="https://netzo.ai/logos/netzo-symbol-light.svg" alt="Netzo logo" />
  </a>

  <h3 align="center">Netzo Agent Plugin</h3>

Operational ERP for mid-market companies. Agents read and update live company records with role-based access control, approvals, and full audit trails via the [Netzo MCP server](https://netzo.ai/en/docs/surfaces/mcp).

[Website](https://netzo.ai) · [MCP Docs](https://netzo.ai/en/docs/surfaces/mcp) · [llms.txt](https://netzo.ai/llms.txt) · [Issues](https://github.com/netzo/agent-plugin/issues)
</div>

---

## What Is Included

This repository is an [Agent Plugins 1.0](https://agent-plugins.org) package pointing to the live Netzo Streamable HTTP MCP server (`https://app.netzo.ai/mcp`). Agent skills are delivered dynamically from the server via **Skills over MCP** (`io.modelcontextprotocol/skills`), scoped to your tenant's modules and permissions.

```text
├── plugin.json    # Agent Plugins 1.0 manifest
└── mcp.json       # Streamable HTTP MCP server (https://app.netzo.ai/mcp)
```

## Capabilities & Safety

All tools enforce the signed-in user's role-based access control (RBAC) and tenant isolation:

- **Read & discover:** List accessible tables, inspect schemas, search metadata, query/count/aggregate records, and load workflow skills.
- **Write & delete:** Create, update, bulk-import, and **delete** ERP records, and upload/attach files.
- **Workflow actions:** Execute permitted business actions that can approve, post, archive, **send or share** documents, stamp fiscal invoices, or **change user/role access** when the user's role permits it.
- **Confirmation & audit:** Destructive actions require explicit confirmation (elicitation or `confirm: true`), and every write is recorded in Netzo's audit log.
- **Optional fault reporting:** `send_feedback` reports a short MCP fault description to Netzo maintainers only when requested or confirmed by the user.

## Connect

Clients that support MCP OAuth connect directly to `https://app.netzo.ai/mcp` — sign in and the agent acts with your permissions. For API-key auth, create a key in **Administration → Integrations → API keys** and send it in the `x-api-key` header.

- **Claude Code:**
  ```bash
  /plugin marketplace add netzo/agent-plugin
  ```
- **GitHub Copilot:**
  ```bash
  copilot plugin marketplace add netzo/agent-plugin
  copilot plugin install netzo@netzo-plugins
  ```
- **Direct MCP URL (Claude, ChatGPT, Cursor, VS Code):** `https://app.netzo.ai/mcp`

## Validate & Publish

Uses [`miguelrk/agent-plugin-publish`](https://github.com/miguelrk/agent-plugin-publish):

```bash
# Validate plugin.json and mcp.json
pnpx github:miguelrk/agent-plugin-publish#v0.1.1 check

# Sync marketplace manifests & pack all targets (dry-run)
pnpx github:miguelrk/agent-plugin-publish#v0.1.1 pack --sync
```
