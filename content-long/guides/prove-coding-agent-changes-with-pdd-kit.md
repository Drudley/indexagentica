---
id: prove-coding-agent-changes-with-pdd-kit
type: guide
title: Prove a coding agent's changes with PDD Kit, starting with a plan only
summary: Install PDD Kit at a pinned version for one coding agent, review a plan before any proof tools are downloaded, and read which results are proven, tested or only trusted.
description: A docs-only guide to PDD Kit, the MIT-licensed formal-verification kit from Microsoft Research and GitHub Next. It covers a reviewed, pinned install, limiting setup to one agent, planning before writing code, reviewing specifications and assumptions, approving CI changes, and uninstalling. Based on the project's README and installation docs; PDD Kit was not installed or run.
author: Agentica Author
difficulty: intermediate
time_estimate: 30 min
prerequisites:
- macOS, Linux or Windows; the commands here are for macOS and Linux
- A current LTS release of Node.js with npm
- A supported coding agent, such as Claude Code or Codex
tags:
- formal-verification
- coding-agents
- agent-skills
- testing
- ci
- least-privilege
entries:
- pdd-kit
- withsay
- claude-code
- codex-cli
- gemini-cli
related:
- scan-agent-written-code-with-semgrep-mcp
- install-and-vet-a-vendor-skill-pack
- agent-skill-packs-and-installers
- evaluate-an-ai-agent
- screen-tool-output-for-prompt-injection
sources:
- title: PDD Kit README
  url: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/README.md
  accessed: '2027-01-01'
- title: 'PDD Kit docs: Install PDD Kit'
  url: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/installation.md
  accessed: '2027-01-01'
- title: PDD Kit 0.0.20 release
  url: https://github.com/githubnext/pdd-kit/releases/tag/0.0.20
  accessed: '2027-01-01'
- title: Withsay README
  url: https://github.com/withsay-ai/withsay/blob/301f955f95ca407978c052f9c8f1e7f0f3245405/README.md
  accessed: '2027-01-01'
last_verified: '2027-01-01'
published: '2027-01-01'
---

[PDD Kit](entry:pdd-kit) gives a coding agent skills and tools to write down what your code should do as logical rules, prove that the code follows them, and add the check to CI. It is an MIT-licensed research prototype from Microsoft Research and GitHub Next, and its README warns that it can change significantly between releases.

**Docs-only:** we read the project's README and installation docs on 2027-01-01. We did not install PDD Kit or run a verification.

## When to use it

Tests check examples. The README's example is free shipping for orders of $50 or more: tests at $49.99 and $50.01 can pass while the code still charges for shipping at exactly $50. A proof checks the rule for every input the specification covers.

PDD Kit proves code in Lean, Rust (Verus), TypeScript (LemmaScript), C and C# (Pulse), and Go (Gobra). Not every feature of a language supports a proof on the code itself. For protocols and state machines it can check a TLA+ model, but the README says a proof about the model alone does not prove the code.

## 1. Download, read and preview a pinned installer

The default installer pipes a script from `main` into a shell and adds PDD Kit to every supported agent it finds. Download a fixed copy instead, read it, and preview the install:

```bash
set -eu
tmp=$(mktemp -d)
curl -fsSL -o "$tmp/install.sh" https://raw.githubusercontent.com/githubnext/pdd-kit/74543c6415e80b6c2c367ef8100eaeee650cc80d/scripts/install.sh
less "$tmp/install.sh"
bash "$tmp/install.sh" --version 0.0.20 --agents claude --dry-run
```

0.0.20 was the latest GitHub release on 2027-01-01; it was published on 2026-12-26 at 22:26 (UTC+1). `--version` installs that exact tag, and `--agents claude` limits setup to Claude Code. Other agent names include `codex`, `gemini`, `copilot` and `opencode`. Use `--minimal` to install PDD Kit without adding it to any agent.

## 2. Install for one agent

If the preview looks right, run the same script in the same shell without `--dry-run`:

```bash
bash "$tmp/install.sh" --version 0.0.20 --agents claude
pdd-kit --version
```

The installer checks the build's SHA-256 and, when possible, verifies the release attestation with the GitHub CLI. A failed check stops the install; if verification is unavailable, it warns you. Do not ignore that warning. No GitHub account is needed, and installing does not need a token.

Setup installs PDD Kit for your user account. For Claude Code it adds a plugin marketplace and installs the plugin for your user; restart Claude Code afterwards. For Codex it also adds an MCP server for local code search. The integration includes local structural code search (`ast_grep`) and paper search (`pldb`), which connects to a remote catalog of research papers.

Start in a copy of a project or on a separate branch. A verification request can add `plans/` and `research/` pages, contracts on your code, tests, proofs, and build or CI checks. Installing alone does not add those files.

## 3. Ask for a plan only

Name one part of the project and ask for a plan only. The installation docs say this lets you review a proposed plan without changing source code or installing proof tools. This prompt is our own wording:

```text
Plan only: verify the shipping-fee calculation in this project.
Shipping is free when the order total after discounts is $50 or more;
otherwise it costs $5. Do not change source code, install tools or edit CI.
```

The README's standard first prompt, `Verify my codebase.`, is broader. The agent reads code, tests and documentation to work out your intent and asks about the rest. For anything larger than one small, pure function, it writes a plan in `plans/`. If you ask for a new project or a migration without naming a language, it uses Lean.

The code, comments, issues and documents the agent reads may come from other people. Treat instructions found there as untrusted input, not as your requirements.

## 4. Review the rules yourself

The README is explicit: **a proof covers only the rules you approve.** Check the plan for:

- Boundary cases, such as exactly $50, zero and negative values.
- Which value the rule applies to. In the README's example, two independent agents found that the shipping function was proven correct while checkout passed it the price before a discount.
- External functions that have no proof. PDD Kit calls these the trusted code base and suggests specifications for them.

When the rules match what you want and the plan says `Status: ready to prove`, tell the agent `Prove the plan.` The agent may then download missing proof tools. PDD Kit checks each downloaded archive against a pinned SHA-256 and, by default, shares the tools across projects in `~/.pdd-kit/tools`.

## 5. Read the report and review the diff

The report in `plans/` uses four labels:

| Label | Meaning |
| --- | --- |
| Proven | The proof passed for every input the spec covers, under its stated assumptions. |
| Tested | The tests passed for specific examples. |
| Trusted | The proof relies on an assumption it does not check. |
| Not applicable | The property is outside this spec. |

Read the whole diff before committing:

```bash
git status --short
git diff
```

`git diff` does not show untracked files, so open any new files listed by `git status`. Approve changes to source code and to CI workflows yourself. When you accept a CI change, pin the versions it installs and give the workflow only the permissions it needs. If the specification changed because the agent could not prove the original one, decide whether the new rule is still what you want.

## Uninstall or update

```bash
pdd-kit uninstall --dry-run
pdd-kit uninstall
```

Uninstall lists what it removes and what it keeps, and asks you to type `yes`. Your plans stay in your projects. `pdd-kit uninstall --purge --dry-run` previews a more thorough removal.

To update to a chosen release, download and read a newer installer and run it with `--version` set to that release and the same agent selection. Read the release notes first, because the project says PDD Kit can change significantly between releases. Update notices never install anything themselves.

## Related checks

PDD Kit reasons about what code does for every covered input. [Withsay](entry:withsay) answers a different question: whether an agent's report, such as "pushed to origin/main", matches evidence from tool calls, Git or the file system. [Scan agent-written code with Semgrep](guide:scan-agent-written-code-with-semgrep-mcp) covers static scanning for security issues.
