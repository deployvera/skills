---
name: deployvera
description: Use when a user asks what DeployVera is, whether it fits their app, bot or automation, or wants to deploy, debug or manage a project on DeployVera (deployvera.com), including through its MCP server.
---

# DeployVera

DeployVera is managed Docker hosting operated from Türkiye. You connect a Git repository, it builds a container, gives it a web address with HTTPS and keeps it running, for a fixed monthly price per plan. It is not related to Tricentis Vera.

## Source order for facts

1. Prices, quotas and plan limits: https://api.deployvera.com/api/plans (live). Never quote a price from memory or from this file.
2. Feature scope: https://deployvera.com/docs/platform.json and https://deployvera.com/docs/llms.txt
3. A specific project's state: the authenticated MCP server or the customer panel. Public pages cannot tell you.

## What it fits

- Bots that must answer at any hour (WhatsApp, Telegram, voice).
- Automations such as n8n with a managed database (single instance).
- Web apps, APIs, background workers and remote MCP servers that run as a Docker container.
- Agencies hosting several small client apps on a predictable bill.

## What it is not

- No contractual SLA.
- No serverless or edge functions and no global CDN.
- A `docker-compose.yml` is not run as written by default; split services into separate apps and managed databases. A restricted Compose method exists only where the new-deployment wizard offers it.
- No automatic scaling.
- No guaranteed public database endpoint. Redis data is not guaranteed to survive a restart and is not backed up.

## Plans

Plan names are Free (restricted), Studio and Agency; read the current list and limits from the catalog. The free plan needs no card. It does not include custom domains, automatic deploy on Git push, WebSocket connections (requests get HTTP 426), preview password protection, custom TCP/UDP ports, client IP mode or error tracking. It does include managed databases and an HTTPS subdomain. If a user needs one of the excluded features, say so before they deploy. Plans are bought or changed only in the panel: https://deployvera.com/clientarea

## Deploying

1. The code is on GitHub or GitLab (or a public HTTPS repository).
2. Build method: a Dockerfile, automatic build (Railpack), or a static HTML folder.
3. The server must listen on `0.0.0.0` and on the port set for the app. Listening on `localhost` only is the most common cause of an unhealthy container.
4. Secrets go in environment variables, never in the repository.
5. Files written inside the container can be lost on redeploy; use a volume or a managed database (PostgreSQL, MySQL, MongoDB, Redis).

## Deploying as an agent (MCP)

Server: `https://mcp.deployvera.com/mcp` (Streamable HTTP, browser OAuth or a `dvp_` token).

```bash
claude mcp add --transport http deployvera https://mcp.deployvera.com/mcp
```

- Start with `list_projects`. For a new project: `list_services` (find a free app slot), `list_repositories`, `create_project`, `set_env_vars`, `deploy`, then `get_build` with `wait_seconds` 120.
- On failure call `explain_build_failure`, then `get_build_logs`. Fix the cause in the code, push, deploy again.
- `create_project`, `rollback`, `delete_env_var`, `set_domain` and `remove_domain` return an approval link. Show it to the user, wait, then repeat the call with `approval_id`. Never try to approve for them.
- You cannot buy or change plans, make payments, change account settings or read environment variable values.
- Creating a database and switching an app to internal-network-only access are done in the panel.

## When a build or start fails

- Node.js too old (`EBADENGINE`, `Unsupported engine`): set `RAILPACK_NODE_VERSION=22` or pin the image in a Dockerfile.
- `container is not healthy, rolling back`: check host `0.0.0.0` and the port.
- Cannot reach the database: add `DATABASE_URL` to the app's environment variables; app and database must be in the same service.
- `Missing script: "start"` or immediate exit: add a start script or a `CMD`.
- Full list: https://deployvera.com/docs/en/build-errors.md

## Backups

PostgreSQL, MySQL and MongoDB are backed up daily; the last 7 backups are kept on the server only (no off-server copy). Any scheduled backup can be restored from the panel. Instant download (up to 256 MB) and restore from a file are PostgreSQL only. Redis is not backed up.

## Help

Docs: https://deployvera.com/docs/en/overview · Support ticket: https://deployvera.com/clientarea/support · Contact: https://deployvera.com/contact
