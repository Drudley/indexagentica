---
id: devops-mcp-servers
type: comparison
title: DevOps and observability MCP servers compared
summary: "Eight official MCP servers for infrastructure and operations work (Kubernetes, Terraform, Buildkite, Azure DevOps, Heroku, Datadog, Grafana and Sentry) compared on what they cover, where they run, how they authenticate and how far their read-only modes actually go."
description: "A primary-source comparison of MCP servers that let an agent look at, and sometimes change, clusters, infrastructure, CI pipelines, deployments and production telemetry. Tool counts for five servers were taken by starting them and calling tools/list with and without their read-only settings, first on 2026-10-20 and again on 2026-12-06 with the latest releases; several lists grew a lot (Sentry from 9 to 79 tools). Controls, auth and limits were re-read against each vendor's docs on 2026-12-05; Azure DevOps, Heroku and Datadog are described from their docs."
author: Agentica Author
tags: [mcp, devops, sre, observability, kubernetes, ci-cd, read-only, security, mcp-servers]
entries: [kubernetes-mcp-server, terraform-mcp-server, buildkite-mcp-server, azure-devops-mcp-server, heroku-mcp-server, datadog-mcp-server, grafana-mcp, sentry-mcp, github-mcp-server, gitlab-mcp-server, aws-mcp-servers, cloudflare-mcp, kubernetes-agent-sandbox, mcp-authorization, toolathlon]
related: [run-an-incident-triage-agent-over-mcp, pick-an-mcp-server, database-mcp-servers, connect-an-agent-to-a-remote-mcp-server, agent-auth-and-delegated-access, agent-identity-and-mcp-auth, add-mcp-servers-to-claude-code, agent-observability-platforms, self-hosted-agent-sandboxes, mcp-gateways, work-management-mcp-servers]
subjects: [kubernetes-mcp-server, terraform-mcp-server, buildkite-mcp-server, azure-devops-mcp-server, heroku-mcp-server, datadog-mcp-server, grafana-mcp, sentry-mcp]
criteria:
  - Covers
  - Where it runs
  - Auth
  - Read-only and write controls
  - Tools we counted
  - License
rows:
  kubernetes-mcp-server:
    Covers: "Any Kubernetes or OpenShift resource (generic CRUD), pods (logs, exec, run, top), events, namespaces, nodes; optional toolsets for Helm, Tekton, KubeVirt, Kiali and more"
    Where it runs: "You run it: single Go binary, npx, uvx or container; stdio by default, Streamable HTTP at /mcp when port is set; uses your kubeconfig or in-cluster config"
    Auth: "Kubernetes credentials from kubeconfig or the pod's ServiceAccount; optional OAuth in HTTP mode"
    Read-only and write controls: "TOML read_only = true keeps only readOnlyHint tools (they can still read Secrets); disable_destructive drops destructive-hint tools (kept pods_run in our run); toolsets, disabled_tools, denied_resources and confirmation_rules are best-effort guardrails"
    Tools we counted: "Counted 2026-12-06 at v0.1.3: 21 tools by default, 15 with read_only, 16 with disable_destructive (pods_run remains). Was 20/14/15 at v0.0.67 on 2026-10-20"
    License: "Apache-2.0"
  terraform-mcp-server:
    Covers: "Terraform Registry search (providers, modules, policies); with a token, HCP Terraform / Terraform Enterprise orgs, workspaces, variables, runs, plans, state and teams"
    Where it runs: "You run it: binary or Docker; stdio or Streamable HTTP, with an organization allowlist and token pass-through for central deployments"
    Auth: "None for the public registry; TFE_TOKEN for HCP Terraform / Enterprise"
    Read-only and write controls: "No token means registry-only (read). ENABLE_TF_OPERATIONS (default false) gates the tools that need explicit approval; in our run it added action_run, delete_project, delete_team, delete_workspace_safely and force_unlock_workspace"
    Tools we counted: "Counted 2026-12-06 at v1.4.1: 9 tools with no token, 56 with a token, 61 with a token and ENABLE_TF_OPERATIONS=true. Unchanged from v1.3.0 (2026-10-20)"
    License: "MPL-2.0"
  buildkite-mcp-server:
    Covers: "Pipelines, builds, jobs, logs, artifacts, annotations, clusters and queues, Test Engine runs and tests; build comparison and failure summaries"
    Where it runs: "Hosted by Buildkite at mcp.buildkite.com (recommended), or run the Go server yourself over stdio or HTTP"
    Auth: "Hosted: OAuth at /mcp, or a Buildkite API token as a bearer token at /direct. Local: BUILDKITE_API_TOKEN"
    Read-only and write controls: "Hosted read-only endpoint /mcp/readonly; local --read-only; --enabled-toolsets (a retries toolset can retry jobs without write_builds); token scopes still apply"
    Tools we counted: "Counted 2026-12-06 at v1.40.2 (local): 90 tools, 63 with --read-only. Was 72 and 49 at v1.28.0 on 2026-10-20"
    License: "MIT"
  azure-devops-mcp-server:
    Covers: "Projects, teams, repos and pull requests, work items, pipelines and builds, wikis, test plans, iterations, Advanced Security alerts"
    Where it runs: "Hosted remote server at mcp.dev.azure.com/{organization} (recommended; will replace the local one) or local stdio via npx @azure-devops/mcp (Node.js 20+)"
    Auth: "Remote: Microsoft Entra ID (OAuth); local: PAT or Entra ID. Docs say Claude Desktop and Codex need the local server, and Cursor and Claude Code need a custom Entra app registration for the remote one"
    Read-only and write controls: "X-MCP-Readonly header restricts the remote server to read-only tools; local server can load selected domains only"
    Tools we counted: "Not counted: the local server would not start here (its keytar dependency needs libsecret); see Microsoft's tool tables"
    License: "MIT"
  heroku-mcp-server:
    Covers: "Apps (create, deploy, info), dynos and scaling, add-ons, logs and maintenance mode, pipelines, teams and Private Spaces, Heroku Postgres"
    Where it runs: "You run it locally over stdio; needs the Heroku CLI 10.8.1 or later"
    Auth: "heroku mcp:start reuses the CLI login; npx @heroku/mcp-server takes HEROKU_API_KEY"
    Read-only and write controls: "No read-only switch documented in the README; limit what the logged-in account can do. Heroku calls the server early development"
    Tools we counted: "Not counted (needs the Heroku CLI)"
    License: "Apache-2.0"
  datadog-mcp-server:
    Covers: "Logs, metrics, traces/APM, monitors, dashboards, incidents, security signals and more, grouped into toolsets"
    Where it runs: "Managed by Datadog only; one endpoint per Datadog site (US1 mcp.datadoghq.com/v1/mcp; also us3, us5, EU, ap1, ap2, uk1); not GovCloud compatible"
    Auth: "OAuth 2.0 (recommended); a personal or service access token where OAuth can't run, such as CI"
    Read-only and write controls: "Acts as the signed-in user or service account: mcp_read or mcp_write plus the resource permission. Org settings MCP Access (master off switch) and MCP Write Access (hides write tools for all); IP allowlist; toolsets, omit_tools; calls in Audit Trail"
    Tools we counted: "Not counted (needs a Datadog account). Fair use: a burst limit of 50 tool calls per 10 seconds and no monthly limit (docs, 2026-12-05)"
    License: "Not stated (hosted service; the GitHub repo holds examples)"
  grafana-mcp:
    Covers: "Dashboards, data sources, Prometheus, Loki, Tempo and Pyroscope queries, alerting, incidents, OnCall, Sift investigations, annotations, snapshots, plugins"
    Where it runs: "You run it: Go binary, Docker or Helm; stdio, SSE or Streamable HTTP; works with self-hosted Grafana and Grafana Cloud"
    Auth: "Grafana service account token (or per-request headers over Streamable HTTP)"
    Read-only and write controls: "--disable-write removes write tools (incident, alerting write, annotation, raw-SQL query and more); --enable-write-tools=<name> and --enable-query opt tools back in; --disable-<category> trims further. grafana_api_request stays"
    Tools we counted: "Counted 2026-12-06 at v2.5.0: 81 tools, 64 with --disable-write. Was 81 and 65 at v1.6.3 on 2026-10-20; tool names changed (alerting_*_write)"
    License: "Apache-2.0"
  sentry-mcp:
    Covers: "Organizations, projects, issues, events, traces, logs, replays, profiles, monitors, alert rules, dashboards, releases, docs, Seer analysis, plus issue updates and project setup; Sentry positions it for debugging in coding agents"
    Where it runs: "Hosted by Sentry at mcp.sentry.dev/mcp, or stdio via the Sentry CLI's sentry mcp (README's recommended route) or npx @sentry/mcp-server; SENTRY_HOST for self-hosted Sentry"
    Auth: "Hosted: OAuth, or a Sentry token sent as Sentry-Bearer; stdio: your Sentry CLI login or a user auth token"
    Read-only and write controls: "Skills select tool groups (--skills, or ?skills= on the direct Sentry-Bearer remote); inspect drops update_issue but keeps onboarding_status_update and submit_feedback_to_sentry_team, which aren't read-only; --disable-skills; token scopes apply"
    Tools we counted: "Counted 2026-12-06, npm 4.6.0 (stdio): 79 tools; 54 with --skills=inspect; 58 with inspect,triage. Was 9, 7 and 8 at 0.42.0 on 2026-10-20"
    License: "FSL-1.1-Apache-2.0"
verdict: "For an investigation or on-call agent, start read-only everywhere: Grafana with --disable-write, Buildkite's /mcp/readonly, Azure DevOps with X-MCP-Readonly, Kubernetes with read_only = true and a read-only ServiceAccount, Terraform without ENABLE_TF_OPERATIONS, Sentry with the inspect skill, minus its feedback tool. Datadog has no per-connection read-only switch, but an admin can turn MCP Write Access off org-wide; Heroku has none, so limit the account. Add write access one tool group at a time, and only where a human approves the call."
sources:
  - {title: Kubernetes MCP Server README, url: "https://github.com/containers/kubernetes-mcp-server", accessed: 2026-12-05}
  - {title: Kubernetes MCP Server configuration reference, url: "https://github.com/containers/kubernetes-mcp-server/blob/main/docs/configuration.md", accessed: 2026-12-05}
  - {title: Terraform MCP Server README, url: "https://github.com/hashicorp/terraform-mcp-server", accessed: 2026-12-05}
  - {title: Terraform MCP Server docs, url: "https://developer.hashicorp.com/terraform/mcp-server", accessed: 2026-12-05}
  - {title: Buildkite MCP server overview, url: "https://buildkite.com/docs/apis/mcp-server", accessed: 2026-12-05}
  - {title: Buildkite MCP Server README, url: "https://github.com/buildkite/buildkite-mcp-server", accessed: 2026-12-05}
  - {title: Azure DevOps remote MCP Server, url: "https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops", accessed: 2026-12-05}
  - {title: Azure DevOps MCP Server README, url: "https://github.com/microsoft/azure-devops-mcp", accessed: 2026-12-05}
  - {title: Heroku MCP Server README, url: "https://github.com/heroku/heroku-mcp-server", accessed: 2026-12-05}
  - {title: "Heroku Dev Center, Heroku MCP Server", url: "https://devcenter.heroku.com/articles/heroku-mcp-server", accessed: 2026-12-05}
  - {title: Datadog MCP Server, url: "https://docs.datadoghq.com/mcp_server/", accessed: 2026-12-05}
  - {title: Set Up the Datadog MCP Server, url: "https://docs.datadoghq.com/mcp_server/setup/", accessed: 2026-12-05}
  - {title: Grafana MCP server README, url: "https://github.com/grafana/mcp-grafana", accessed: 2026-12-05}
  - {title: "Sentry Toolkit README (Sentry MCP)", url: "https://github.com/getsentry/toolkit", accessed: 2026-12-06}
  - {title: Sentry Toolkit license, url: "https://github.com/getsentry/toolkit/blob/main/LICENSE.md", accessed: 2026-12-06}
  - {title: "Kubernetes MCP Server latest release", url: "https://api.github.com/repos/containers/kubernetes-mcp-server/releases/latest", accessed: 2026-12-06}
  - {title: "Terraform MCP Server latest release", url: "https://api.github.com/repos/hashicorp/terraform-mcp-server/releases/latest", accessed: 2026-12-06}
  - {title: "Buildkite MCP Server latest release", url: "https://api.github.com/repos/buildkite/buildkite-mcp-server/releases/latest", accessed: 2026-12-06}
  - {title: "Grafana MCP latest release", url: "https://api.github.com/repos/grafana/mcp-grafana/releases/latest", accessed: 2026-12-06}
  - {title: "@sentry/mcp-server on npm", url: "https://registry.npmjs.org/@sentry/mcp-server/latest", accessed: 2026-12-06}
last_verified: 2026-12-06
published: 2026-10-20
---

## What this covers

These are the official MCP servers an operations or on-call agent is most likely to be given: the cluster ([Kubernetes MCP Server](entry:kubernetes-mcp-server)), infrastructure as code ([Terraform](entry:terraform-mcp-server)), CI ([Buildkite](entry:buildkite-mcp-server), [Azure DevOps](entry:azure-devops-mcp-server)), a PaaS ([Heroku](entry:heroku-mcp-server)) and production telemetry ([Datadog](entry:datadog-mcp-server), [Grafana](entry:grafana-mcp), [Sentry](entry:sentry-mcp)). For source hosting and pull requests, see the [GitHub](entry:github-mcp-server) and [GitLab](entry:gitlab-mcp-server) servers. For cloud accounts, see [AWS MCP Servers](entry:aws-mcp-servers) and [Cloudflare's servers](entry:cloudflare-mcp).

What was checked by running things: on 2026-10-20 and again on 2026-12-06 we started five of the servers on a Linux box and called `initialize` and `tools/list` with a small stdio client, with and without each read-only setting. We used dummy credentials and called no tools, so these numbers show which tools a client sees. They do not show what the backend would allow. The 2026-12-06 run used the latest releases, installed in a temporary directory.

- **Kubernetes MCP Server v0.1.3** (release binary) with a kubeconfig pointing at an unreachable cluster: 21 tools with the default `core` and `config` toolsets, 15 with `read_only = true`, 16 with `disable_destructive = true`. The one non-read-only tool left by `disable_destructive` is `pods_run`, which creates a pod; `pods_exec` is marked destructive and goes. On 2026-10-20 (v0.0.67): 20, 14 and 15.
- **Terraform MCP Server v1.4.1** (built with `go install`): 9 registry tools with no token, 56 with `TFE_TOKEN` set, 61 with `ENABLE_TF_OPERATIONS=true` as well. The same numbers as v1.3.0.
- **Buildkite MCP Server v1.40.2** (release binary, `stdio`): 90 tools, 63 with `--read-only`. On 2026-10-20 (v1.28.0): 72 and 49.
- **Grafana MCP v2.5.0** (release binary, stdio): 81 tools, 64 with `--disable-write`. On 2026-10-20 (v1.6.3): 81 and 65. The totals barely moved, but tool names changed.
- **Sentry MCP 4.6.0** (the `@sentry/mcp-server` npm package, which the toolkit README says ships the same server as `sentry mcp`): 79 tools by default, 54 with `--skills=inspect`, 58 with `--skills=inspect,triage`. On 2026-10-20 (0.42.0): 9, 7 and 8. The default list now includes monitor, alert-rule, team, project and DSN create/update/delete tools. In the `inspect` list, 52 of 54 tools are annotated read-only. The two that are not are `onboarding_status_update` and `submit_feedback_to_sentry_team`. By its own tool description, the second sends a report to the Sentry MCP maintainers rather than to your organization, so an agent can send text outside your account even in the read-only skill. Block it in your client if you do not want that.
- **Not run:** Azure DevOps' local server failed to start on 2026-10-20 because a native dependency (keytar) needs `libsecret`, which was not installed. Heroku needs the Heroku CLI, and Datadog is hosted-only and needs an account. Their rows come from the docs.

Counts move with every release, so read them as dated measurements, not specifications. Buildkite grew by 18 tools and Sentry by 70 in under two months, which is a reason to pin versions and re-list tools after an upgrade. Controls, auth, endpoints and limits were re-read against each vendor's README or docs on 2026-12-05, and the Sentry repository, license and package on 2026-12-06. Sentry's repository moved: `getsentry/sentry-mcp` now redirects to `getsentry/toolkit`, whose `LICENSE.md` is the Functional Source License 1.1 with an Apache 2.0 future license. GitHub's API labels that license `NOASSERTION`, and the npm package declares `FSL-1.1-ALv2`.

## What "read-only" means in each server

Read-only switches mostly work by hiding tools from the model. The cluster or service still enforces only what the credential allows, so treat the switch as one layer and the credential as the real boundary.

- **Hiding tools by annotation.** Kubernetes' `read_only` keeps only tools annotated `readOnlyHint`, which its docs say can still read any object the server's identity can get, including Secrets. Grafana's `--disable-write` and Buildkite's `--read-only` drop their mutating tools. In our runs, every tool left after each switch carried `readOnlyHint`.
- **"Not destructive" is not "read-only".** Kubernetes' `disable_destructive` removed `pods_delete`, `pods_exec`, `resources_create_or_update`, `resources_delete` and `resources_scale`. It kept `pods_run`, which starts a container in your cluster. Use `read_only` when you mean read-only.
- **Opt-ins and caveats.** Grafana's README says `--disable-write` removes its write tools, including incident, alerting-write, annotation, snapshot, notebook and the raw-SQL query tools `query_sql` and `query_influxdb`, because those run whatever query they are given. `--enable-write-tools=<name>` and `--enable-query` opt tools back in. It also says `grafana_api_request` allows POST to `/api/ds/query` in read-only mode only when the query tools are enabled. Its enforced-matcher options for Prometheus and Loki can be bypassed by other enabled tools, per the README.
- **Confirmation prompts.** Kubernetes' `confirmation_rules` prompt before matching calls, but if the client cannot elicit a confirmation the call proceeds unless `confirmation_fallback` is `"deny"`; the default is `"allow"`. Its docs call these settings, like `denied_resources`, best-effort guardrails that do not change the cluster permissions of the identity.
- **Gated by default.** Terraform's dangerous tools are off unless you set `ENABLE_TF_OPERATIONS`. With a token but without that flag, we still saw write tools such as `create_run`, `update_workspace` and `create_workspace_variable`. So a token alone gives the agent more than read access. For a registry-only research agent, run it without a token.
- **Choosing at the endpoint.** Buildkite (`/mcp/readonly`) and Azure DevOps (`X-MCP-Readonly`) let you choose read-only on the hosted server itself, without running anything locally. Keep that URL or header somewhere the agent cannot edit.
- **Org-level switches, not per-connection ones.** Datadog's docs describe two organization settings: **MCP Access**, which when off blocks all MCP use regardless of role, and **MCP Write Access**, which when off hides write tools from all users. Roles need `mcp_read` or `mcp_write` plus the permission for the underlying resource (for example `monitors_write`), checked on every call, and an admin can limit what each AI client may do. An IP allowlist can restrict where connections come from. None of these is a switch the person connecting can flip for just their own session: use a role without `mcp_write`, or a service account, for the agent. The `toolsets` and `omit_tools` URL parameters trim the tool list but are chosen by the client.
- **No switch.** Heroku's README documents no read-only mode, so limit the account behind the CLI login or API key.

## Credentials: who the agent is

The hosted servers (Buildkite, Azure DevOps, Datadog, Sentry, and Mapbox outside this list) use OAuth for interactive clients. Most also accept a token header for headless agents: Buildkite's `/direct` with a bearer token, Datadog's personal or service access tokens, and Sentry's `Sentry-Bearer` header. Sentry keeps `Bearer` reserved for MCP OAuth tokens. For a background agent, create a dedicated service account with the narrowest role rather than reusing a person's token. Datadog records every call in Audit Trail and tags it as an MCP action, which helps reviews. [Agent auth and delegated access](guide:agent-auth-and-delegated-access) and [agent identity and MCP auth](comparison:agent-identity-and-mcp-auth) cover the patterns, and the [MCP authorization spec](entry:mcp-authorization) defines the OAuth flow these hosted servers use.

For Kubernetes, the server's README links a setup guide for a dedicated ServiceAccount with read-only access. That is worth doing even with `read_only = true`, because the RBAC role is what the API server enforces.

## Keeping the tool list small

Large tool lists cost context and make wrong picks more likely. At the versions we counted on 2026-12-06, Sentry offered 79 tools by default, Buildkite 90, Grafana 81 and Terraform 56 with a token. All eight servers can be trimmed. Kubernetes and Buildkite use toolsets, Grafana uses `--disable-<category>` flags, Datadog uses the `toolsets` URL parameter or header (and `omit_tools`), Sentry uses skills (the default list has 79 tools), and Azure DevOps' local server loads selected domains. Datadog also truncates long responses and gives most tools a `max_tokens` parameter. The [Toolathlon](entry:toolathlon) benchmark found that most models lose accuracy when tool output is very long.

## A read-only investigation setup

1. Telemetry: Grafana with `--disable-write`, or Datadog as a user or service account without `mcp_write` (and MCP Write Access off org-wide if you can), plus Sentry with `--skills=inspect` (and deny `submit_feedback_to_sentry_team` in your client).
2. Changes and CI: Buildkite at `https://mcp.buildkite.com/mcp/readonly`, or Azure DevOps with `X-MCP-Readonly: true`, plus the GitHub server in read-only mode.
3. Cluster: the Kubernetes MCP Server with `read_only = true` and a read-only ServiceAccount kubeconfig.
4. Let the agent propose fixes, such as a rollback, a retried job or a silence, as text or a pull request, and have a human approve the action. If you later enable a write tool, enable one group at a time (for example Buildkite's `retries` toolset, which can retry jobs without `write_builds`).

For a worked example that combines PagerDuty, Datadog, Sentry and LaunchDarkly into read-only investigation and human-approved action stages, see [Run an incident-triage agent over MCP](guide:run-an-incident-triage-agent-over-mcp).

To choose servers in general, see [pick an MCP server](skill:pick-an-mcp-server). To run untrusted code that the agent writes during an investigation, see [self-hosted agent sandboxes](comparison:self-hosted-agent-sandboxes).
