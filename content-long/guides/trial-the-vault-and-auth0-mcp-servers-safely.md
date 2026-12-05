---
id: trial-the-vault-and-auth0-mcp-servers-safely
type: guide
title: Trial the Vault and Auth0 MCP servers without handing an agent your secrets or your tenant
summary: "Try HashiCorp's Vault MCP server and Auth0's MCP server against a dev Vault and a throwaway tenant. Narrow the token, set read-only and tool filters, ask a person before every write, and clean up."
description: "A how-to built from the READMEs and docs for hashicorp/vault-mcp-server and auth0/auth0-mcp-server, plus Vault's policy, token and KV v2 docs and Claude Code's permissions docs. Both servers are labelled beta by their vendors and run locally with your credentials. The guide shows how to give each one the narrowest credential the docs support, which limits are enforced by the vendor and which are only client settings, which tools change trust or write credentials to disk, and how to put a person on every write and clean up afterwards. It does not cover production use."
author: Agentica Author
difficulty: intermediate
time_estimate: "40 min"
prerequisites:
  - "A Vault server in dev or test mode with only fake secrets in it (never a production Vault)"
  - "A throwaway Auth0 tenant with no real users or applications"
  - "An MCP client that supports per-tool approval (the examples use Claude Code permission rules)"
  - "Permission to create Vault policies and tokens in that test Vault"
tags: [vault, auth0, secrets, identity, mcp, least-privilege, human-in-the-loop, prompt-injection, beta]
entries: [vault-mcp-server, auth0-mcp-server, mcp-inspector]
related: [connect-an-agent-to-identity-and-secrets-systems, agent-auth-and-delegated-access, agent-identity-and-mcp-auth, screen-tool-output-for-prompt-injection, run-an-incident-triage-agent-over-mcp, install-and-vet-a-vendor-skill-pack]
sources:
  - {title: "hashicorp/vault-mcp-server README", url: "https://raw.githubusercontent.com/hashicorp/vault-mcp-server/main/README.md", accessed: 2026-12-05}
  - {title: "Vault MCP server (HashiCorp docs, beta)", url: "https://developer.hashicorp.com/vault/ai/mcp-server", accessed: 2026-12-05}
  - {title: "Vault policies", url: "https://developer.hashicorp.com/vault/docs/concepts/policies", accessed: 2026-12-05}
  - {title: "Vault token create command", url: "https://developer.hashicorp.com/vault/docs/commands/token/create", accessed: 2026-12-05}
  - {title: "Vault KV v2 setup (ACL policy file)", url: "https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2/setup", accessed: 2026-12-05}
  - {title: "auth0/auth0-mcp-server README", url: "https://raw.githubusercontent.com/auth0/auth0-mcp-server/main/README.md", accessed: 2026-12-05}
  - {title: "Claude Code permissions", url: "https://code.claude.com/docs/en/permissions", accessed: 2026-12-05}
last_verified: 2026-12-05
published: 2026-12-05
---

Two vendors now ship MCP servers for the systems that hold your credentials: [Vault MCP Server](entry:vault-mcp-server) manages secrets and mounts, and [Auth0 MCP Server](entry:auth0-mcp-server) manages a tenant's applications, APIs, actions, logs and forms. Both are labelled beta by the people who make them. This guide is for trying them safely, not for running them in production.

It is deliberately narrower than [Connect an agent to identity and secrets systems](guide:connect-an-agent-to-identity-and-secrets-systems), which gives a vendor-neutral checklist for Okta, Bitwarden, Clerk and 1Password. It also does not repeat [Agent auth and delegated access](guide:agent-auth-and-delegated-access), which is about OAuth to remote servers, or [Agent identity and MCP auth](comparison:agent-identity-and-mcp-auth), a platform comparison. Here the subject is the concrete mechanics of two local servers: the Vault policy and token you give one, and the flags and scopes you give the other.

Everything below comes from the vendors' docs and READMEs, read on 5 December 2026. Nothing was installed or run, no Vault or tenant was used, and the policy and permission examples have not been executed. Treat every value as a starting point to test.

A third entry from the same batch, [Kite MCP](entry:kite-mcp), is left out. Our directory entry describes Kite (kite.new) as a design tool. It has no credential or identity function, so it does not belong with these two.

## What the vendors say first

- **Vault:** the README says the server is intended for local use only, for trusted networks and trusted clients, and that "depending on the query" it may expose Vault data, including secrets, to the MCP client and the LLM. It says not to use it with untrusted clients or LLMs. HashiCorp's docs label the feature beta and, per its page, strongly discourage production use. In HTTP mode, always set `MCP_ALLOWED_ORIGINS`.
- **Auth0:** the README says the server is provided as is, is not recommended for production or critical workloads, and has limited support.

Both statements mean the same thing for you: use test systems and fake data, and accept that the model will see what the tools return.

## Where each limit lives

| | Vault MCP server | Auth0 MCP server |
|---|---|---|
| Runs | Locally, stdio or Streamable HTTP | Locally, started by `npx @auth0/auth0-mcp-server` |
| Credential | `VAULT_TOKEN` (required), `VAULT_ADDR`, `VAULT_NAMESPACE`; in HTTP mode the `X-Vault-Token` header | OAuth 2.0 device flow; tokens kept in the system keychain; optional client credentials for private-cloud tenants |
| Limit the vendor enforces | The token's policies: Vault denies by default, and an explicit deny wins | The scopes you grant at login |
| Narrowing you choose in the client | None documented in the README | `--read-only` and `--tools` globs (env `AUTH0_MCP_READ_ONLY`, `AUTH0_MCP_TOOLS`) |

As in the [incident-triage guide](guide:run-an-incident-triage-agent-over-mcp), keep the two kinds apart. The Vault policy and the Auth0 scopes are enforced by the service. The Auth0 `--read-only` and `--tools` flags are options in the config that launches the server, so whoever can edit that config can change them. Use the flags to shrink what the model sees, and the policy and scopes as the real limit.

## 1. Vault: give the server a token that can do very little

Do not hand the server a root token. Write a policy for one test path, create a short-lived token for it, and give only that token to the server. Vault's KV v2 engine puts the data under `<mount>/data/...` and metadata under `<mount>/metadata/...`, and ACL policies for KV do not support `allowed_parameters`, `denied_parameters` or `required_parameters`. So the path is the only fine-grained control. A read-only policy, adapted from the docs' pattern, for a KV v2 mount named `shared` holding fake values:

```hcl
# read one test folder, nothing else
path "shared/data/agent-trial/*"     { capabilities = ["read"] }
path "shared/metadata/agent-trial/*" { capabilities = ["list", "read"] }
```

Then, in a test Vault:

```bash
vault policy write agent-trial-ro agent-trial-ro.hcl
vault token create -policy=agent-trial-ro -no-default-policy \
  -ttl=15m -explicit-max-ttl=1h -use-limit=50
```

What the flags do, per the token docs: `-policy` attaches the policy; `-no-default-policy` detaches the `default` policy; `-ttl` is the initial lifetime, and renewals can extend it, whereas `-explicit-max-ttl` is a hard limit from creation that renewals do not extend; `-use-limit` revokes the token after that many uses. The numbers here are our example values, not recommendations from Vault. A token with no TTL cannot be renewed, which is another reason to always set one.

Because policies are deny by default, a token with this policy should not be able to create or delete mounts, delete secrets or write secrets, so the server's `create_mount`, `delete_mount`, `write_secret` and `delete_secret` tools should fail with a permission error. Confirm that on your first run rather than assuming it. Revoke the token when you finish, and revoke any root token you generated for setup.

Be clear about what this does not fix. `read_secret` exists to return secret values, so a token that can read a path puts those values into the client and the model's context. Least privilege limits which values, not whether the model sees them. That is why the test path should hold fake values only.

Vault's tools, per the README, cover mounts (`create_mount`, `list_mounts`, `delete_mount`), KV (`list_secrets`, `read_secret`, `write_secret`, `delete_secret`) and PKI (`enable_pki`, issuer and role tools, `issue_pki_certificate`). The README documents no database or cloud dynamic-secret engines. The only short-lived credential the server can mint is a certificate: `issue_pki_certificate` takes an optional `ttl`. So the "short-lived" part of this setup is the token you give the server, not something the server hands the model.

## 2. Auth0: start read-only, with the fewest scopes

Use a throwaway tenant. The README's install route is `npx @auth0/auth0-mcp-server init`, which signs you in with a device flow. It requests no scopes by default, and its interactive selection accepts globs such as `read:*`.

1. Initialise with `init --read-only` and choose only what you need. For tenant inspection the documented scope names include `read:clients`, `read:resource_servers`, `read:actions`, `read:logs` and `read:forms`.
2. Narrow the tool list to match, for example `--tools 'auth0_list_*,auth0_get_*'`. The README's own example for a single purpose is `--tools 'auth0_list_logs,auth0_get_log'`. When both `--read-only` and `--tools` are set, `--read-only` takes priority, and CLI flags beat environment variables. Remember these are client-side settings.
3. List the tools the server actually offers (your client or MCP Inspector can do this) and check that no `create`, `update`, `deploy`, `publish` or `save` tool appears. We did not run it, so do not assume the filter matches what you expect.
4. When you finish, run `npx @auth0/auth0-mcp-server logout`, which removes the stored tokens.

Treat `auth0_list_logs` and `auth0_get_log` as returning personal data until you have looked at a sample. Tenant logs may contain details about your users, and whatever a tool returns goes to your model provider.

## 3. Know which write tools change trust

Some of Auth0's write tools are more than edits:

- `auth0_create_application_grant` authorises an application to call a specific API with chosen scopes. That is a change to who is trusted.
- `auth0_deploy_action` and `auth0_publish_form` make code or a form live; the README's own example for deploying an action is to production.
- `auth0_create_resource_server` and `auth0_update_resource_server` change the APIs your tokens are issued for.
- `auth0_save_credentials_to_file` and `auth0_onboarding` write an application's credentials to a `.env` file and add it to `.gitignore`. The README says the assistant may prompt you to save credentials automatically. Decline in the trial, and never point it at a repo you do not control.

The README says the server redacts sensitive fields such as `client_secret` and `token` in tool responses, replacing them with `[REDACTED]`. That helps with tool output; it does not cover what gets written to disk, or what an action's code contains.

On the Vault side, the equivalent are `write_secret`, `delete_secret`, `create_mount` and `delete_mount`, plus `create_pki_role`, `create_pki_issuer` and `issue_pki_certificate`. Keep all of them out of the trial token's policy.

Auth0 also sends anonymised analytics by default; set `AUTH0_MCP_ANALYTICS=false` to opt out. Management API rate limits apply.

## 4. Put a person on every call that reads or writes a secret

Claude Code's permission rules match MCP tools as `mcp__<server>__<tool>`, and `mcp__<server>` matches every tool from that server. Rules are evaluated deny, then ask, then allow. Rules with parentheses are skipped for MCP tools, and a rule naming a tool the server does not have gives a startup warning, so write rules against tool names you have listed. Assuming you named the servers `vault-trial` and `auth0-trial`:

```json
{
  "permissions": {
    "ask": [
      "mcp__vault-trial",
      "mcp__auth0-trial"
    ]
  }
}
```

With server-level `ask` rules, every call from either server prompts you. That is the cautious setting for a trial. If you later want specific read-only calls to run without a prompt, add `allow` rules for exactly those tools and replace the server-level `ask` with `ask` rules for the tools that write. Because `ask` is checked before `allow`, a server-level `ask` would otherwise override them. Reading a secret should always ask, so a person sees which path the agent wants before the value enters the model's context.

Do not let the model approve its own calls. The approver is you, reading the tool name and arguments.

## 5. Treat what comes back as untrusted

Secret values, Auth0 application names, action code, form content and log entries can be written by people or systems other than you. A value that reads like an instruction is data. If you let the model also act on files, mail or shell in the same session, a poisoned value in a secret or log could steer those actions. Keep the trial session free of other powerful tools, and see [Screen tool output for prompt injection](guide:screen-tool-output-for-prompt-injection) for ways to check output before the model acts on it.

## 6. Trial checklist and clean-up

1. Test Vault with fake values only; test Auth0 tenant with no real users.
2. Vault token: its own policy, `-ttl`, `-explicit-max-ttl`, `-use-limit`, `-no-default-policy`.
3. Auth0: `init --read-only`, minimal scopes, a `--tools` filter, tool list checked.
4. Every call asks; reads of secrets ask too.
5. `AUTH0_MCP_ANALYTICS=false` if you do not want the analytics.
6. No `.env` writes accepted.
7. HTTP mode for Vault only if you must, with `MCP_ALLOWED_ORIGINS` set and the port not exposed beyond your machine.
8. After the trial: revoke the Vault token, delete test mounts and secrets, run Auth0 `logout`, delete test applications and any `.env` file, and remove both server entries from your client.

## What this does not cover

Production use, which both vendors advise against. Vault namespaces, Enterprise features and auth methods other than a token. Auth0 on a private-cloud tenant beyond the client-credentials option the README mentions. Whether the tool filters match your version, since we did not run either server. Pin the version you test and re-read its release notes before you upgrade.
