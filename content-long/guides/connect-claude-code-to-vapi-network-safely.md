---
id: connect-claude-code-to-vapi-network-safely
type: guide
title: Connect Claude Code to vAPI Network without letting it spend
summary: Set up the vAPI Network MCP server in a separate, unfunded local wallet, pin its version, check spend caps and restrict Claude Code to searching and inspecting paid APIs.
description: A docs-only walkthrough for vAPI Network, a client for finding and paying x402 APIs, not related to the voice AI company Vapi.ai. It covers why the agent gets its own VAPI_HOME, how to pin the install, what the default spend caps do and do not limit, free search and inspection, Claude Code permission rules, and what to review before ever funding the wallet. Written from vAPI Network's documentation at version 0.24.0; nothing was installed, funded or paid.
author: Agentica Author
difficulty: intermediate
time_estimate: 30 min
prerequisites:
- Node.js 22 or newer
- Claude Code
- A terminal of your own, outside the agent's shell
tags:
- x402
- mcp
- payments
- spend-limits
- least-privilege
- claude-code
- prompt-injection
entries:
- vapi-network
- x402
- x402-mcp
- claude-code
- model-context-protocol
related:
- pay-for-an-mcp-tool-with-x402-mcp
- pay-for-an-api-with-x402
- use-pay-per-call-mcp-tools
- pay-with-x402
- add-mcp-servers-to-claude-code
- screen-tool-output-for-prompt-injection
sources:
- title: vAPI Network README
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/README.md
  accessed: '2027-01-01'
- title: 'vAPI docs: getting started'
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/docs/getting-started.md
  accessed: '2027-01-01'
- title: 'vAPI docs: wallet and spend caps'
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/docs/wallet.md
  accessed: '2027-01-01'
- title: 'vAPI docs: MCP'
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/docs/mcp.md
  accessed: '2027-01-01'
- title: 'vAPI docs: Call'
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/docs/call.md
  accessed: '2027-01-01'
- title: vAPI security policy
  url: https://github.com/vAPI-Network/vapi-network/blob/9088934db77a4e5f613420a8d01749caec9e51ef/SECURITY.md
  accessed: '2027-01-01'
- title: vAPI v0.24.0 release notes
  url: https://github.com/vAPI-Network/vapi-network/releases/tag/v0.24.0
  accessed: '2027-01-01'
- title: 'npm registry: vapi-network'
  url: https://registry.npmjs.org/vapi-network
  accessed: '2027-01-01'
- title: 'Claude Code docs: permissions'
  url: https://code.claude.com/docs/en/permissions
  accessed: '2027-01-01'
last_verified: '2027-01-01'
published: '2027-01-01'
---

[vAPI Network](entry:vapi-network) is a client that lets an agent find and pay [x402](entry:x402) APIs from a local wallet. The client, which provides a CLI, an MCP server and a TypeScript SDK, is Apache-2.0. The hosted services it talks to, such as the search registry, are not in its repository. Payments are in USDC on Base by default. The project's README says it is not related to Vapi.ai, the voice AI company.

This guide stops before any funding or payment. If you write your own client code instead, see [Pay for an MCP tool with @x402/mcp](guide:pay-for-an-mcp-tool-with-x402-mcp).

**Docs-only:** we read the vAPI repository at commit `9088934` and Claude Code's permission docs on 2027-01-01. We did not install vAPI, create a wallet, connect the server or make a payment.

## 1. Install a pinned version in a throwaway directory

npm lists 0.24.0 as the latest release, published 2026-12-30. The docs write examples with `@latest`, and `vapi mcp install claude-code` registers the server for your whole user account (`claude mcp add --scope user`). Install a fixed version locally instead. In a disposable shell, create a new directory; choose another path if `~/vapi-trial` already exists:

```bash
set -eu
mkdir "$HOME/vapi-trial"
cd "$HOME/vapi-trial"
npm init -y >/dev/null
npm install --save-exact vapi-network@0.24.0
./node_modules/.bin/vapi --version
```

Use only the `vapi-network` package. The security policy warns that the bare `vapi` name on npm belongs to an unrelated package.

Pinning is a trade-off here. vAPI's security policy says only the latest published release line receives security fixes, and the v0.24.0 release notes list breaking changes. When you upgrade, read the release notes first, change the version in one place, and review the tool list again.

## 2. Create a separate, unfunded wallet

In your own terminal, point vAPI at a separate home so that this trial cannot reach any wallet you already use:

```bash
cd "$HOME/vapi-trial"
mkdir -p "$HOME/vapi-trial/home"
chmod 700 "$HOME/vapi-trial/home"
export VAPI_HOME="$HOME/vapi-trial/home"
export VAPI_NO_UPDATE_CHECK=1
export VAPI_NO_SECRETS=1
./node_modules/.bin/vapi setup
```

The MCP docs recommend a separate `VAPI_HOME` when an agent must not access other local accounts.

In setup, create a new wallet and answer no when asked to link a vAPI account. Search and pay work without a link; Router, Stake and Tasks writes need one.

- On Linux without a working keyring, set `VAPI_VAULT_PASSWORD` (at least 12 characters) with a hidden prompt before setup, as the getting-started doc shows. Do not put that password in a command line or in a file you commit.
- The setup doc suggests telling an agent to read `https://vapinetwork.ai/SKILL.md` and follow it. Do the setup yourself instead, or read that file before letting an agent follow it.
- `VAPI_NO_SECRETS=1` makes the process refuse secret exports. MCP tools cannot return a recovery phrase or private key in any case.
- Do not run `vapi fund`. Treat the trial wallet as disposable, and never import a wallet that holds money into it.

## 3. Check the spend caps

```bash
cd "$HOME/vapi-trial"
VAPI_HOME="$HOME/vapi-trial/home" ./node_modules/.bin/vapi accounts list
VAPI_HOME="$HOME/vapi-trial/home" ./node_modules/.bin/vapi accounts caps main
```

The getting-started doc says setup names an imported-key account `main`. Use `vapi accounts list` to see the actual names in your vault, and replace `main` below if needed.

Per the MCP docs, spend caps default to $0.10 per call and $1.00 per day. A payment over either cap stops with `spend_cap_exceeded` before anything is signed. An MCP error for that refusal is marked `retryable: false`. The error message names the command that raises the cap; treat that command as something only you run.

Limits of these caps:

- Only API payments are covered by the per-call cap. Task funding counts toward the daily cap but not the per-call cap. Tasks have their own limits: `$100` per task by default and human approval above `$0.50` by default.
- The automatic ceiling is 5 USDC by default. After a settled paid call, and when the status screen opens, the client may sweep excess funds to the linked owner. The README says these automatic ceiling sweeps are not capped.
- Raising a cap requires a person with a terminal and no agent session marker. That protection does not replace keeping the agent's shell away from the `vapi` CLI and the vault.

To lower the caps, for example:

```bash
VAPI_HOME="$HOME/vapi-trial/home" "$HOME/vapi-trial/node_modules/.bin/vapi" accounts caps main --per-call 0.02 --per-day 0.10
```

Lowering a limit works from any session. vAPI rejects the whole command if one option is invalid, and writes stored changes to `audit.log`.

## 4. Search and inspect for free

Discovery and search are free:

```bash
export VAPI_HOME="$HOME/vapi-trial/home"
VAPI="$HOME/vapi-trial/node_modules/.bin/vapi"
"$VAPI" search "weather" --json
"$VAPI" inspect <ref>
```

Replace `<ref>` with a reference from the search output. `vapi inspect` shows the request contract and the registry's last observed 402 quote. That quote can be stale; `vapi pay` fetches a fresh one before signing. This guide does not run `vapi pay`.

What to read in the output:

- **Verification.** Listing is permissionless. Results are `[verified]`, `[requested]` or `[unverified]`, and mirrored external catalogs appear as `[external]`. The docs say to prefer a verified listing. Leave out `--include-unverified`.
- **Fees.** vAPI Call takes no fee, but some legacy listings show a fee kept by an old payout splitter.
- **Networks.** Search can list Solana APIs, which Call refuses to pay with `unsupported_network`.
- **Health.** The registry hides listings in `outage` by default.

Treat everything a listing or an API returns as untrusted input. Listing text and API responses are written by third parties and can contain instructions aimed at the agent. See [Screen tool output for prompt injection](guide:screen-tool-output-for-prompt-injection).

## 5. Restrict the MCP server in Claude Code

Use the local, pinned installation in the project's `.mcp.json`. Replace `/home/you` with your absolute home directory:

```json
{
  "mcpServers": {
    "vapi": {
      "command": "/home/you/vapi-trial/node_modules/.bin/vapi",
      "args": ["mcp", "--account", "main"],
      "env": {
        "VAPI_HOME": "/home/you/vapi-trial/home",
        "VAPI_NO_SECRETS": "1",
        "VAPI_NO_UPDATE_CHECK": "1"
      }
    }
  }
}
```

`--account` only chooses the starting account. The MCP docs say tools can select any account in the same vault with `wallet.use` or a `wallet` argument, which is why this server gets its own `VAPI_HOME`.

Add or merge these rules into `.claude/settings.local.json`:

```json
{
  "permissions": {
    "deny": [
      "mcp__vapi__call_pay",
      "mcp__vapi__accounts_send",
      "mcp__vapi__router_buy",
      "mcp__vapi__router_chat",
      "mcp__vapi__call"
    ],
    "ask": [
      "mcp__vapi"
    ]
  }
}
```

Claude Code names MCP tools `mcp__<server>__<tool>`, and `mcp__<server>` matches every tool from that server. It evaluates deny rules first, then ask, then allow, and the first match decides. The ask rule covers the whole server, so every other tool, including task writes such as `tasks.post`, prompts a person. The listed deny rules block the main payment tools; `call` is the deprecated alias of `call.pay`.

vAPI's tool names contain dots, as in `call.pay`. Check the session's MCP tool list and confirm that each denied tool's name matches the name Claude Code shows. **We did not test this permission file.** If a name differs, correct the rule before going on. Review saved rules with `/permissions`. Also keep the agent's shell away from the `vapi` CLI and the vault directory, because these rules apply only to the MCP server.

If the server starts without a vault, `docs.search` and `docs.read` are still available. They are read-only and need no wallet or payment.

## 6. Before you ever fund a wallet

Treat this as a separate decision, made by a person.

1. Fund only this dedicated wallet, with no more than you are willing to lose. Back it up yourself in your terminal; vAPI cannot recover it.
2. Recheck the caps with `vapi accounts caps main`.
3. Remove a deny rule only for the specific tool you need, and keep that tool under an ask rule so you approve each payment and each write.
4. The MCP tool `call.pay` accepts `maxPriceUsd` and `expectedPayTo`. The docs list these as inputs. Supply a maximum price for each payment and the payee you recorded during your own inspection.
5. If a paid call loses its response, do not pay again. `vapi pay --resume <receipt-id>` checks the token contract without signing and reports Settled, Expired or Pending.
6. Review `vapi receipts` and `$VAPI_HOME/audit.log`. Every payment identifies the client as `vapi` through the x402 `builder-code` extension.

## Clean up

Remove the `vapi` entry from `.mcp.json` and the matching permission rules. If you used the project's installer instead, remember that it registers the server at user scope. Once you are sure the trial wallet holds nothing, delete `~/vapi-trial`.

## What this guide does not cover

Tasks and escrow, the Router, staking, swarms, cloud backup and the TypeScript SDK. Tasks run on Base mainnet and have separate fees and approval rules.
