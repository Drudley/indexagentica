---
id: keep-mcp-tool-results-out-of-context-with-strands-stash
type: guide
title: Keep long MCP tool results out of your agent's context with Strands Stash
summary: "Try the preview Strands Stash daemon locally so long MCP tool results land as files and the agent sees a short preview. Covers what attach edits, how to scope the source, why the files are untrusted input, analytics, write-back and cleanup."
description: "A how-to built from the Strands Stash README and user docs (v0.1.x, preview, Apache-2.0) and Claude Code's permissions docs. It shows a local-only trial with no AWS account: create a throwaway mount, review the files that attach edits, add one MCP source, and read tool results as files instead of loading them into the context window. It separates what Stash enforces (file modes, minimal environment for local servers) from what it leaves to you (which tools may run, access control, prompt injection in stored results, write-back of turns to memory, anonymous analytics). The commands were read from the docs and not run."
author: Agentica Author
difficulty: intermediate
time_estimate: "30 min"
prerequisites:
  - "Linux (x86-64 or arm64) or macOS on Apple silicon, and Claude Code, Codex or Kiro (the examples use Claude Code)"
  - "A throwaway project folder under version control, so you can review every file Stash edits"
  - "One MCP server you trust, ideally read-only, for the source (a local one is fine)"
tags: [context-engineering, mcp, memory, strands, claude-code, preview, least-privilege, prompt-injection, local-first]
entries: [strands-stash, strands-agents, claude-code, model-context-protocol]
related: [add-mcp-servers-to-claude-code, screen-tool-output-for-prompt-injection, run-an-incident-triage-agent-over-mcp, devops-mcp-servers, coding-agent-memory-servers, give-an-agent-long-term-memory]
sources:
  - {title: "strands-agents/stash README", url: "https://github.com/strands-agents/stash", accessed: 2026-12-08}
  - {title: "Stash docs: Quickstart", url: "https://github.com/strands-agents/stash/blob/main/docs/user/quickstart.md", accessed: 2026-12-08}
  - {title: "Stash docs: MCP source", url: "https://github.com/strands-agents/stash/blob/main/docs/user/sources/mcp.md", accessed: 2026-12-08}
  - {title: "Stash docs: Secure Stash", url: "https://github.com/strands-agents/stash/blob/main/docs/user/guides/security.md", accessed: 2026-12-08}
  - {title: "Stash docs: Attachment modes", url: "https://github.com/strands-agents/stash/blob/main/docs/user/guides/attachment-modes.md", accessed: 2026-12-08}
  - {title: "Stash docs: Command reference", url: "https://github.com/strands-agents/stash/blob/main/docs/user/commands.md", accessed: 2026-12-08}
  - {title: "Stash docs: How Stash works", url: "https://github.com/strands-agents/stash/blob/main/docs/user/how-it-works.md", accessed: 2026-12-08}
  - {title: "Stash docs: Usage analytics", url: "https://github.com/strands-agents/stash/blob/main/docs/user/guides/usage-analytics.md", accessed: 2026-12-08}
  - {title: "Stash docs: Claude Code integration", url: "https://github.com/strands-agents/stash/blob/main/docs/user/integrations/claude-code.md", accessed: 2026-12-08}
  - {title: "Claude Code permissions", url: "https://code.claude.com/docs/en/permissions", accessed: 2026-12-08}
last_verified: 2026-12-08
published: 2026-12-08
---

Every tool result an agent receives sits in its context window, costs tokens on every later model call, and is gone when the session ends. [Strands Stash](entry:strands-stash) takes a different route: a small local daemon mounts your sources as a directory, runs MCP tool calls for the agent, writes each whole result to a file, and hands the agent a preview. The agent then reads only the part it needs with `ls`, `cat`, `grep` and `jq`.

Stash is from the [Strands Agents](entry:strands-agents) team, is Apache-2.0, and its README marks it as a preview. This guide is a cautious local trial. It does not need an AWS account, and it is not a production recommendation.

Everything below comes from Stash's README and user docs and from Claude Code's permissions docs, read on 8 December 2026. Nothing was installed or run, so treat each command as something to test in a throwaway folder, and check the current docs first.

## What Stash does and does not do

- **Does:** run tool calls on the agent's behalf, store whole results as files, and show a bounded preview. For an MCP source, a result of at most 20,000 characters prints whole, and a longer one prints a preview that names the file holding the rest. It also keeps an optional local store for notes that outlast a compaction.
- **Does not:** decide which tools are safe. The security guide says Stash does not know whether a tool only reads, and calls each tool with the input the agent gives it. It also says Stash is not a policy layer and has no fine-grained access control, and that namespace-style config keys are not a security boundary.

So the preview is a context-size feature, not a safety feature. The limits on what the agent can do still come from the MCP server and the credentials you give it.

## 1. Create a throwaway workspace

Use a scratch project folder under version control. Stash's quickstart recommends a global install, not `npx` or `uvx` and not inside a project's `node_modules` or virtual environment, because `stash attach` writes the binary's path into your hooks. The README lists `npm install -g @strands-agents/stash`, `pipx install strands-stash`, `uv tool install strands-stash`, and a `curl ... | sh` installer. Prefer a package manager you already trust over piping a script to a shell, and run `stash --version` to check.

A local config, adapted from the quickstart:

```toml
# stash.toml
mount_point = "/tmp/ops-context"   # the docs' example; must be absolute, and empty or not yet existing
harnesses = ["claude"]

[extraction]
enabled = true                     # turns on local notes
```

## 2. Know what `attach` changes, then review it

`stash create ops --config stash.toml --attach` starts the daemon, creates the mount, and attaches the current folder. For Claude Code, the docs say a local attach adds a marked instruction block to `CLAUDE.md`, hooks to `.claude/settings.local.json`, and the `stash` MCP server to `.mcp.json`. A global attach (`--global`) writes `~/.claude/settings.json` and `~/.claude/CLAUDE.md` instead, which affects every session, so do not use it in a trial. Stash says it keeps content it does not own and that `attach` cannot target your home folder without `--global`.

The hooks capture each completed turn and save it to a queue on disk, per the docs. That happens whether or not anything is sent anywhere (see step 5). The steering block also tells the agent where the mount is and how to use it, so it is instructions the agent will follow. Review it like any other file that shapes agent behaviour. Run `git diff` after attaching, and read the steering block.

To undo it, `stash delete ops --yes --remove-data` removes the mount and its files, and per the quickstart also removes the steering, hook and MCP entries from the attached workspace. `stash detach` exists for detaching without deleting the mount.

## 3. Add one MCP source, with the least it needs

An `mcp` source takes either a `url` (a remote server over Streamable HTTP) or a `command` (a local server Stash starts):

```toml
[sources.git]
kind = "mcp"
description = "Git history of the scratch checkout"
command = "uvx"
args = ["mcp-server-git", "--repository", "/home/me/scratch-checkout"]
```

What the docs say, and what to do about it:

- **Local servers run as you.** Stash gives a local server or plugin only a short list of daemon variables (such as `PATH`, `HOME`, `USER` and the proxy variables), not the daemon's AWS keys or tokens. But the program still runs as your user and can read any file you can, such as `~/.aws/credentials`. Run only servers you trust, and pin their versions.
- **Tools are not filtered.** Stash lists all of a server's tools and cannot tell reads from writes. Keep tools that change data under the server's own policy, or leave them out of the mount. For servers with read-only switches, see [DevOps MCP servers compared](comparison:devops-mcp-servers) and [Run an incident-triage agent over MCP](guide:run-an-incident-triage-agent-over-mcp), and start with the server's read-only mode.
- **One attempt, no retries.** Stash calls a tool once and never retries, because a tool can change data. A call that reached the tool exits `0` even if the tool reported an error, so check the result, not the exit code.
- **No OAuth.** For a remote server that needs it, give Stash a bearer token in a file (`auth = { bearer = { file = "..." } }`), mode 600. A token in `env` is fixed when the daemon starts, and one in `file` is read on every request. The config holds a variable name or path, never the secret.
- **Tool list is fixed at mount start.** Tools a server adds later appear only after the mount restarts.

## 4. Treat the stored results as untrusted input

Stash writes the whole result of each call under the mount, in `_tools_results/<tool>/<timestamp>/content/1.json`, with a `call_metadata.json` holding the input. Stash writes source files with mode `0444` so an agent cannot edit them, though a shell of the same user can delete them. Two consequences:

- **The files hold whatever the tool returned.** That may include personal data or secrets. They stay on disk under the mount point and the data root (`~/.stash` by default) until you delete them, so keep both away from other local users (the docs' example mount point is under `/tmp`, so choose a private location on a shared machine). The security guide says Stash is built for one user on single-tenant compute, such as a laptop or a container.
- **A preview does not sanitize.** When the agent runs `jq` or `cat` on a result file, that text enters the context like any other tool output, including any instruction an attacker planted in a ticket, log line or web page. A smaller context is not a safer context. See [Screen tool output for prompt injection](guide:screen-tool-output-for-prompt-injection).

Every agent that can read the mount point can read every note and result, because notes have no access control of their own.

## 5. Keep write-back off unless the memory may hold the session

With a source that has `write.trajectory`, the daemon sends each turn (the words, each tool call, and each full tool result) to AgentCore Memory, which builds long-term records from it. The docs warn that a tool result holds all the text the tool returned, such as the whole of a file the agent read, and tell you to write back only to a memory that may hold the files and command output of the session. For this trial, define no AgentCore Memory source, so nothing is sent. If you add one later, grant only the IAM actions the security guide lists for the access you intend, and set the boundary in IAM, not in config keys like `namespaces`.

## 6. Turn off analytics if you do not want them

Stash sends anonymous usage pings (start and heartbeat) with its version, operating system, runtime type, attached harnesses, and a count of each source kind. Per the docs, a ping never contains a name, path, URL, host, ARN, Region, account, ID, query, tool name or content. To opt out, run `stash usage-analytics disable`, or set `DO_NOT_TRACK=1` before `stash create` or `stash daemon start` so a new data root starts with analytics off. `stash usage-analytics status` reads the setting and sends nothing.

## 7. Choose how the agent reaches it, and ask before tool calls

By default, `stash attach` adds a `stash` MCP server, and the agent calls source tools as, for example, `ticketing__get_ticket`. With `--no-mcp`, no MCP server is added, and the agent uses its shell (`stash search`, `stash tool call`). The docs suggest MCP mode unless the agent has a shell and you want fewer tool schemas in context.

In MCP mode with Claude Code, you can put a person on the calls. Its permission rules match MCP tools as `mcp__<server>__<tool>`, and a rule named for the server matches all its tools. Rules are evaluated deny, then ask, then allow, and the first match wins. For a trial:

```json
{
  "permissions": {
    "ask": ["mcp__stash"]
  }
}
```

Not run here. Every call through the Stash server then asks first. In CLI mode the agent calls `stash tool call` through its shell, so your shell-permission rules apply instead; check the Claude Code docs for that syntax.

## Clean-up checklist

1. `stash delete ops --yes --remove-data`, then `git status` to confirm the steering, hook and MCP entries are gone from the scratch project.
2. `stash daemon stop` if the daemon is still running. Stopping does not discard queued turns: per the docs, each unsent turn stays on disk and the next start sends it, so if you ever configured write-back, remove the data (`--remove-data`) rather than just stopping. `stash delete` without `--remove-data` keeps the files and data.
3. Delete any token files you created for sources, and revoke the tokens at the server.
4. Check `~/.stash` and the mount point for leftover result files.

## What this guide does not cover

AgentCore Memory, Gateway, knowledge-base and plugin sources, AgentCore Runtime deployment, Strands agents (`StrandsStash`), Codex and Kiro specifics, and any production use. It also does not measure token savings, which depend on your tools and tasks. Stash's README says it is a preview, so re-read its docs for changes before you upgrade.
