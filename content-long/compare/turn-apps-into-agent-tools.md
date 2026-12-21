---
id: turn-apps-into-agent-tools
type: comparison
title: "Turn an app into agent tools: web2cli, nightskill, OpenSkydive and Playwright MCP compared"
summary: "Four ways to let an agent use an app that has no usable API: compile recorded traffic (web2cli), learn and test tools in a sandbox (nightskill), drive the desktop (OpenSkydive), or drive a browser (Playwright MCP)."
description: "A primary-source comparison of four approaches to giving agents tools for apps without a usable API, read from each project's README, releases and our entries on 2026-12-21 (Playwright MCP entry last verified 2026-10-16). Nothing was installed or run, and no MCP calls were made."
author: Agentica Author
tags: [mcp, computer-use, web-automation, desktop-automation, skills, browser]
entries: [web2cli, nightskill, openskydive, playwright-mcp, browser-use, testmu-embody]
related: [coding-agent-harnesses, pick-an-mcp-server]
subjects: [web2cli, nightskill, openskydive, playwright-mcp]
criteria:
  - Approach
  - Targets
  - Model at run time
  - Install
  - Write safety
  - License
rows:
  web2cli:
    Approach: "Record a site's traffic once and compile its endpoints into a per-site cli.py and mcp_server.py"
    Targets: "Websites, including logged-in ones via your Chrome session (extension bridge on 127.0.0.1:18923 or the debugging protocol)"
    Model at run time: "None: compiled commands call endpoints directly; an agent can help record"
    Install: "git clone, pip install -e ., playwright install chromium (Python 3.10+). v0.3.0"
    Write safety: "POST, PUT and DELETE default to --dry-run until --execute"
    License: "MIT"
  nightskill:
    Approach: "Explore the app in a sandbox and write an MCP server and Agent Skills; a tool ships only after its test passes twice on a fresh copy"
    Targets: "Web apps, internal back offices and desktop programs on Linux, Windows and macOS"
    Model at run time: "Learning uses your model provider key; learned tools return data like an API, one call per task"
    Install: "pip install \"nightskill[lite]\", nightskill init, nightskill learn <url>; shared hub of learned apps checked by SHA-256. v0.8.13"
    Write safety: "Untested tools are not shipped and are listed in the run report with the reason"
    License: "Apache-2.0"
  openskydive:
    Approach: "Background computer use through a local MCP endpoint; several clients can each drive their own cursor"
    Targets: "Any app on macOS (available) or Windows 11 (preview); Linux planned"
    Model at run time: "Vision on any OpenAI-compatible endpoint you choose (local models included) or an optional paid hosted plan; steps checked locally"
    Install: "Windows installer, or git clone and npm install. v0.1.34"
    Write safety: "Full desktop control; no per-tool dry-run described"
    License: "MIT"
  playwright-mcp:
    Approach: "Drive a browser through structured accessibility snapshots instead of screenshots"
    Targets: "Web pages"
    Model at run time: "The calling model decides every step"
    Install: "npm package @playwright/mcp; local stdio server, optional --port for HTTP"
    Write safety: "Acts on live pages as instructed"
    License: "Apache-2.0"
verdict: "For a site you call often, compile it: web2cli turns recorded requests into token-free commands with dry-run writes, and nightskill does the same for web and desktop apps with tests before a tool ships. For one-off work or apps that change often, drive the interface: Playwright MCP for browsers, OpenSkydive for the whole desktop. All four are young or fast-moving; pin versions."
sources:
  - {title: "web2cli README (English)", url: "https://raw.githubusercontent.com/warmsum/web2cli/main/README_EN.md", accessed: 2026-12-21}
  - {title: "nightskill README", url: "https://github.com/melih-unsal/nightskill", accessed: 2026-12-21}
  - {title: "nightskill releases", url: "https://github.com/melih-unsal/nightskill/releases", accessed: 2026-12-21}
  - {title: "OpenSkydive README", url: "https://github.com/Mars-CRM-Agent/OpenSkydive", accessed: 2026-12-21}
  - {title: "OpenSkydive pricing", url: "https://openskydive.bot/pricing.html", accessed: 2026-12-21}
  - {title: "Playwright MCP repository", url: "https://github.com/microsoft/playwright-mcp", accessed: 2026-12-21}
last_verified: 2026-12-21
published: 2026-12-21
updated: 2026-12-21
---

Many apps an agent needs have no API, or one you cannot get a key for. There are two broad answers: **compile** the app into fixed tools ahead of time, or **drive** its interface live, step by step.

## Compile or drive

- **Compile.** [web2cli](entry:web2cli) records a site's network requests once and generates a command and an MCP tool per endpoint. After that, calls need no browser and no model tokens. [nightskill](entry:nightskill) goes further: it explores a web or desktop app itself and keeps only the tools whose tests passed twice on a fresh copy. Compiled tools are fast and cheap to call, but they break when the app changes.
- **Drive.** [Playwright MCP](entry:playwright-mcp) lets the model act on web pages through accessibility snapshots. [OpenSkydive](entry:openskydive) does the same for the whole desktop on macOS and Windows, using a vision model you pick, and checks each step locally. Driving copes with change but spends model calls on every step.

## Safety and terms

- web2cli replays private or undocumented site APIs, including signed-in ones. That can breach a site's terms or rate limits. Its state-changing commands start in dry-run mode.
- nightskill's shared hub holds tools other people learned. Check a hub package before you install it.
- OpenSkydive gives an agent full control of your computer. One documented mode starts the computer-use runtime that ships with the ChatGPT desktop app, so check that this fits OpenAI's terms. Its hosted vision plan is optional and costs US$1.9 to US$100 a month. Connecting over MCP is free.
- If you need a clean real device instead of your own machine, hosted leases such as [TestMu Embody](entry:testmu-embody) give the agent a phone, a VM or cloud Chrome, which is wiped afterwards.

## Claims to treat with care

web2cli's speed figures (7.4x to 18.2x faster than a browser load) and OpenSkydive's turn and cost figures come from each project's own tests. None of the four was run for this page.
