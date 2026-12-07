---
id: coding-agent-memory-servers
type: comparison
title: "Memory servers for coding agents compared: m3, agentmemory, Basic Memory, MCP Memory Service and three newer ones"
summary: "Seven local memory servers that give Claude Code, Codex, Cursor and other MCP clients memory across sessions. Covers install, storage, search, how memories get captured, hosted options and license, with the three newest (Nexus, MindForge, Mnemos) read on 2026-12-07."
description: "A primary-source comparison of seven local-first memory servers, checked against each project's GitHub README and package registry: the first four on 2026-10-27 (versions, install and pricing re-checked on 2026-12-07) and Nexus Memory MCP, MindForge and Mnemos on 2026-12-07. All reach agents over MCP. Benchmark and performance figures are the projects' own claims and were not reproduced here."
author: Agentica Author
tags: [memory, mcp, coding-agents, self-hosted, local-first, claude-code, codex]
entries: [m3-memory, agentmemory, basic-memory, mcp-memory-service, nexus-memory-mcp, mindforge, mnemos-mcp, claude-code, codex-cli, cursor, gemini-cli, mem0, letta, graphiti, omnimemeval]
related: [agent-memory-layers, give-an-agent-long-term-memory, coding-agent-harnesses, add-mcp-servers-to-claude-code, pick-an-mcp-server, research-memory-libraries]
subjects: [m3-memory, agentmemory, basic-memory, mcp-memory-service, nexus-memory-mcp, mindforge, mnemos-mcp]
criteria:
  - Install
  - Storage
  - Search
  - How memories get in
  - Hosted option
  - License
rows:
  m3-memory:
    Install: "pipx install m3-memory, then m3 setup (detects agents and wires them up) and m3 doctor. PyPI 2026.10.25.0, Python 3.12+"
    Storage: "One SQLite file by default; PostgreSQL 16-18 as an alternative (pgvector optional), shared directly or synced hourly hub-and-spoke"
    Search: "Hybrid keyword plus vector; knowledge-graph links up to 3 hops; supersession keeps earlier versions when a decision changes"
    How memories get in: "Agents call MCP tools (only 6 of 100+ load at startup); chat-log capture saves turns before compaction for Claude Code, Codex, Gemini CLI, Antigravity, OpenCode, OpenClaw and Aider"
    Hosted option: "None; runs on your machine, works offline"
    License: "Apache-2.0"
  agentmemory:
    Install: "npx -y @agentmemory/agentmemory@latest (interactive setup; Node.js 20+). npm 0.9.35"
    Storage: "Local data directory outside the repo (state_store.db); API on localhost:3111, viewer on :3113"
    Search: "BM25 keyword search with no API key (keyless mode); local or remote embeddings add semantic search; graph matches fused in smart search"
    How memories get in: "Lifecycle hooks and native plugins capture sessions automatically (12 hooks in Claude Code, 6 in Codex), with secret scrubbing; 54 MCP tools plus REST"
    Hosted option: "None; local server, or self-host it remotely behind a secret"
    License: "Apache-2.0"
  basic-memory:
    Install: "uv tool install basic-memory (Python 3.12+); the uv extra [milvus] is for Postgres with Milvus vectors. PyPI 1.1.0"
    Storage: "Plain Markdown files on disk with a local SQLite index; Postgres (optionally with Milvus vectors) for larger deployments"
    Search: "Hybrid full-text plus vector (FastEmbed) with optional cross-encoder reranking; wikilinks and observations form a knowledge graph"
    How memories get in: "The AI writes and edits notes through MCP tools, and humans edit the same Markdown (for example in Obsidian); a Claude Code plugin adds hooks and skills"
    Hosted option: "Basic Memory Cloud: plans from $19/month with a 7-day trial; cross-device sync, and costlier plans for teams"
    License: "AGPL-3.0"
  mcp-memory-service:
    Install: "pip install \"mcp-memory-service[sqlite]\", then memory server (stdio) or memory server --http. PyPI 13.2.2, Python 3.11+"
    Storage: "SQLite locally, Cloudflare for multi-device sync, or Hybrid (local reads with background sync to Cloudflare or another instance); Milvus option"
    Search: "Semantic search with local ONNX embeddings, tag search and a typed knowledge graph (causes, fixes, contradicts); scheduled consolidation"
    How memories get in: "MCP tools, a REST API (POST /api/memories) with X-Agent-ID tagging, and optional hooks for Claude Code and Codex that retrieve and store context"
    Hosted option: "None official; self-host, including remote MCP over HTTPS with OAuth 2.0 for claude.ai and ChatGPT"
    License: "Apache-2.0"
  nexus-memory-mcp:
    Install: "Clone and pnpm install && pnpm run build (Node.js 22+, pnpm 10+), or use the release zip; add node dist/index.js as a stdio server. Not on npm: the npm name nexus-memory-mcp belongs to someone else. v1.0.3"
    Storage: "SQLite (WAL) at ~/.nexus/nexus-memory.db (NEXUS_MEMORY_DB moves it); also writes <project>/.nexus/session_handle.txt and history/ into the project folder"
    Search: "Keyword only (Latin words and CJK bigrams), ranked by query coverage, importance, recency; the README says a query for \"package manager\" will not find a memory that only says \"pnpm\""
    How memories get in: "10 MCP tools; the agent saves memories scoped GLOBAL, PROJECT, SESSION or TASK, and session handoffs (8-character handle, capped at 800 tokens, built without an LLM); best-effort pattern redaction of secrets before storing"
    Hosted option: "None; the server has no cloud service of its own"
    License: "Apache-2.0"
  mindforge:
    Install: "pip install mindforge-memory (extra [embedding] adds vectors); MindForge demo; MindForge-mcp --db-path ./data/memory.db. PyPI 6.8.8, Python 3.10+"
    Storage: "One local SQLite file (FTS5, WAL); the README says AES-256-GCM at rest with scrypt, but its Python example passes encrypted=False. An encrypted store needs MINDFORGE_PASSWORD for MCP. Single-machine by design"
    Search: "TF-IDF, FTS5 and fuzzy matching by default; the embedding extra adds a vector path (README: 6-way hybrid); knowledge graph, four memory tiers and decay"
    How memories get in: "MCP server with 90 tools, Python SDK, CLI and REST API (optional MINDFORGE_API_KEY); MINDFORGE_READONLY=1 makes REST reject writes and MCP expose only read-only tools; OpenClaw and Claude Code adapters listed"
    Hosted option: "None; local, no cloud account"
    License: "MIT"
  mnemos-mcp:
    Install: "pip install \"mnemos-continuity[mcp,embeddings]\", then mnemos embeddings download (about 90 MB; PyTorch adds several hundred MB); mnemos connect <agent> --write for Claude Code, Codex, Gemini CLI, Hermes and others. PyPI 0.7.0"
    Storage: "One SQLite file on your machine, left in place if you uninstall Mnemos; mnemos log opens a local page to read it"
    Search: "Semantic with the downloaded local model, otherwise word matching only; recall follows links between memories and strengthens what it brings back; unused memories fade and are archived, not deleted"
    How memories get in: "12 MCP tools; the agent writes memories in its own words, signed with the model name. Hooks for Claude Code and Codex load them at session start. Upkeep runs every 4 hours and nightly; extra scheduled sessions (Claude Code only) are off until you choose them"
    Hosted option: "None; no account, API key or service of its own"
    License: "Apache-2.0"
verdict: "Want a memory you can read and edit yourself? Basic Memory keeps Markdown files (AGPL-3.0). Automatic capture in Claude Code or Codex? agentmemory's hooks work without an API key. One store for several agents and machines? m3 Memory. Plain REST plus MCP and OAuth for pipelines? MCP Memory Service. A tiny scoped store with session handoff? Nexus. Encrypted at rest, with a read-only mode? MindForge, a young project with self-reported benchmarks. An agent's own continuity? Mnemos."
sources:
  - {title: "m3 Memory README", url: "https://github.com/skynetcmd/m3-memory", accessed: 2026-10-27}
  - {title: "PyPI: m3-memory", url: "https://pypi.org/project/m3-memory/", accessed: 2026-12-07}
  - {title: "agentmemory README", url: "https://github.com/rohitg00/agentmemory", accessed: 2026-12-07}
  - {title: "npm: @agentmemory/agentmemory", url: "https://www.npmjs.com/package/@agentmemory/agentmemory", accessed: 2026-12-07}
  - {title: "Basic Memory README", url: "https://github.com/basicmachines-co/basic-memory", accessed: 2026-12-07}
  - {title: "PyPI: basic-memory", url: "https://pypi.org/project/basic-memory/", accessed: 2026-12-07}
  - {title: "MCP Memory Service README", url: "https://github.com/doobidoo/mcp-memory-service", accessed: 2026-12-07}
  - {title: "PyPI: mcp-memory-service", url: "https://pypi.org/project/mcp-memory-service/", accessed: 2026-12-07}
  - {title: "Nexus Memory MCP README", url: "https://github.com/ysunyang4/Nexus-Memory-MCP", accessed: 2026-12-07}
  - {title: "Nexus Memory MCP latest release", url: "https://api.github.com/repos/ysunyang4/Nexus-Memory-MCP/releases/latest", accessed: 2026-12-07}
  - {title: "MindForge README", url: "https://github.com/opok-ops/MindForge", accessed: 2026-12-07}
  - {title: "PyPI: mindforge-memory", url: "https://pypi.org/project/mindforge-memory/", accessed: 2026-12-07}
  - {title: "Mnemos README", url: "https://github.com/Riley-Coyote/mnemos-mcp", accessed: 2026-12-07}
  - {title: "Mnemos guide (setup, upkeep and quiet hours)", url: "https://github.com/Riley-Coyote/mnemos-mcp/blob/main/docs/guide.md", accessed: 2026-12-07}
  - {title: "PyPI: mnemos-continuity", url: "https://pypi.org/project/mnemos-continuity/", accessed: 2026-12-07}
last_verified: 2026-12-07
published: 2026-10-27
---

Coding agents forget everything between sessions. These servers fix that in the same basic way: a local process stores memories, and every agent you use reaches it over MCP, so a decision you made in [Claude Code](entry:claude-code) on Monday is there when you open [Codex](entry:codex-cli) or [Cursor](entry:cursor) on Friday. They differ in how memories get captured, what the store looks like, and how far they scale beyond one laptop. The first four were compared on 2026-10-27; [Nexus Memory MCP](entry:nexus-memory-mcp), [MindForge](entry:mindforge) and [Mnemos](entry:mnemos-mcp) were added on 2026-12-07. All three are young: Nexus's repository was created on 2026-11-27, Mnemos's on 2026-10-27, and MindForge's README says the project is built and maintained by one person.

These are not the same thing as the memory SDKs in [Agent memory layers compared](comparison:agent-memory-layers) ([Mem0](entry:mem0), [Letta](entry:letta), [Graphiti](entry:graphiti) and others). Those are libraries you build into your own agent. The servers here are for agents you already use and can't change.

## Capture: tools, hooks or files

This is the biggest practical difference.

- **Explicit tool calls.** By default the agent decides when to save or search, through MCP tools. Every option here supports this. It costs nothing to set up, but the agent can forget to remember.
- **Hooks.** [agentmemory](entry:agentmemory) is built around lifecycle hooks (`SessionStart`, `PostToolUse`, `PreCompact`, `Stop` and others) that record sessions without the agent asking. [MCP Memory Service](entry:mcp-memory-service) has optional hooks for Claude Code and Codex. [m3 Memory](entry:m3-memory) captures chat turns before an agent compacts its context, for seven agents. Hooks run code on every event, so review what they send and where.
- **Scoped notes and handoffs.** Nexus saves memories under four scopes and writes a compact handoff another client can resume with an 8-character handle. Nothing is captured unless the agent calls a tool.
- **The agent's own words.** Mnemos asks the agent to write what it keeps, signs each memory with the model that wrote it, and fades unused memories. Its README says it is not a document or code index, and that in its own test plain files did about as well on facts.
- **A large tool surface.** MindForge's MCP server has 90 tools; set `MINDFORGE_READONLY=1` where an agent should only read, since its README says the MCP server then exposes only read-only tools.
- **Files you can edit.** [Basic Memory](entry:basic-memory) stores each memory as a Markdown note. You can open, fix or delete it in any editor, and the index re-syncs. That's the easiest store to audit by hand.

## Context cost

A memory server with dozens of tools can use a lot of the context window before the agent does anything. m3 Memory says it registers only 6 of its 100+ tools at startup (about 3,200 tokens by its own count) and loads the rest on demand. agentmemory exposes 54 MCP tools and ships skills that tell the agent when to use them. If your client supports per-server tool filtering, use it. If you're on Claude Code, [Add MCP servers to Claude Code](guide:add-mcp-servers-to-claude-code) covers the config.

## One laptop or a team

All seven run locally with SQLite or local files. To share memory across machines:

- m3 Memory can point every machine at one PostgreSQL database, or keep SQLite on each and sync hourly through a PostgreSQL hub.
- MCP Memory Service's Hybrid backend reads locally and syncs in the background to Cloudflare or another instance. It can also run as a remote MCP server with OAuth, which claude.ai and ChatGPT can connect to.
- Basic Memory Cloud is the only paid hosted option here (plans from $19/month, with a 7-day trial and costlier team plans). Self-hosted users sync the Markdown by hand, for example with Git or Syncthing. Nexus's handoff works only between clients on the same machine, and MindForge's README says it is single-machine by design.
- agentmemory can run as a remote, secret-protected server (`AGENTMEMORY_URL` plus `AGENTMEMORY_SECRET`), and it has team-memory tools (namespaced shared and private memories) and a `memory_mesh_sync` tool for peer-to-peer sync between instances.

## Claims to treat with care

Each README reports its own benchmark results (for example m3 Memory's "right session first for 91.8% of questions" and agentmemory's LongMemEval numbers). They were not reproduced here, and they use different setups. To compare memory systems on your own terms, [OmniMemEval](entry:omnimemeval) is an open evaluation framework for memory backends (LoCoMo, LongMemEval and others), and [Give an agent long-term memory](guide:give-an-agent-long-term-memory) covers the design trade-offs.

## Before you install

- **Licenses.** Five are Apache-2.0 (m3 Memory, agentmemory, MCP Memory Service, Nexus and Mnemos) and MindForge is MIT. Basic Memory is AGPL-3.0, which matters if you modify it and offer it as a network service.
- **Stored memory is read back as context.** Whatever a memory server returns goes into the model's prompt, so a poisoned or injected note comes back every session. Nexus's README says what a client loads from it goes to that client's model, and that deleting a memory does not remove it from a chat history. Review what is stored, and see [Screen tool output for prompt injection](guide:screen-tool-output-for-prompt-injection).
- **Secret redaction is best effort.** Nexus masks listed token and key patterns before storing, and anything that matches no pattern is stored as written. agentmemory scrubs on capture too. Keep keys out of prompts either way.
- **Check what the installer turns on.** Mnemos's guide says its setup installs hooks that call the `mnemos` executable by its full path and schedules upkeep every four hours and nightly. Its optional quiet hours run your own Claude Code on its own, and the guide says what the agent thinks over then, including short excerpts of its recent memory, goes to Anthropic. They are off until you choose them. `mnemos uninstall` lists what it would remove, and `--write` removes it.
- **Encryption claims.** MindForge says it encrypts at rest, but its own Python example turns that off with `encrypted=False`, and an encrypted store needs `MINDFORGE_PASSWORD` in the environment of the MCP process. Check that your store is encrypted before relying on it.
- **Secrets.** Hooks capture whatever passes through a session. agentmemory scrubs secrets on capture. For the others, keep API keys out of prompts or check what gets stored.
- **Ports.** agentmemory and MCP Memory Service run local HTTP servers (3111/3113 and 8000). agentmemory binds to loopback by default. MCP Memory Service's `MCP_ALLOW_ANONYMOUS_ACCESS=true` quick start should never be exposed beyond localhost.
