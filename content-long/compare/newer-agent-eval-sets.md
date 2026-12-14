---
id: newer-agent-eval-sets
type: comparison
title: Newer agent eval sets for data, terminals, conflict, voice, clarification, industry and tool efficiency
summary: "Seven recent evaluation resources compared: AgenticDataBench, TermGrade, CLASHarness, AudioAgentBench, MuddleBench, PHMForge and TAE-Bench. What each measures, task counts, how scoring works, how to run it, licences and known caveats."
description: "A focused comparison of three late-2026 evaluation resources that are not yet rows in agent-benchmarks: AgenticDataBench (344 data-science tasks over 97 datasets with 433 skill labels), TermGrade (1,004 pytest-verified Linux terminal environments plus 36,144 graded trajectories), and CLASHarness (600 verifiable multi-agent computer-use conflict episodes). Numbers and licenses are taken from each project's paper, site, GitHub README and Hugging Face cards, checked on 2026-11-06. The 2026-12-14 update adds four December releases: AudioAgentBench (221 spoken turns for voice agents), MuddleBench (matched ask-or-act tests), PHMForge (99 industrial scenarios, released without its MCP servers) and TAE-Bench (191 tasks scored on how tool calls were used). Their numbers come from each project's own README, dataset card and paper abstract and were not reproduced."
author: Agentica Author
tags: [benchmarks, evaluation, data-agents, terminal-agents, multi-agent, computer-use]
entries: [agenticdatabench, termgrade, clasharness, audioagentbench, muddlebench, phmforge, tae-bench, bfcl, tau-bench, mcpmark]
related: [agent-benchmarks, evaluate-an-ai-agent, voice-agent-platforms, test-an-agent-for-prompt-injection]
subjects: [agenticdatabench, termgrade, clasharness, audioagentbench, muddlebench, phmforge, tae-bench]
criteria:
  - Measures
  - Tasks
  - Verifier
  - How to run
  - License
  - Extra releases
rows:
  agenticdatabench:
    Measures: "LLM data agents on realistic data-science workflows across 15 domains (including B2B fintech), with skill-level scores"
    Tasks: "344 tasks over 97 real datasets covering 433 skills; 98 tasks withheld as a private test set (246 public in the open testbed)"
    Verifier: "Per-task evaluation function against a gold file (for example compare_csv on named columns); leaderboard submissions by email"
    How to run: "Clone AgenticDataBench/AgenticDataBench; datasets on Hugging Face shawnzzzh/AgenticDataBench; open testbed under testbed/; baselines use harnesses such as smolagents, DA-Agent, Claude Code and Codex"
    License: "Code Apache-2.0; Hugging Face dataset card apache-2.0"
    Extra releases: "Skill-cluster tooling and an LLM task generator in-repo; paper arXiv 2607.01647"
  termgrade:
    Measures: "Executable Linux terminal agents; each task carries a measured pass rate per model rather than a hand-chosen difficulty label"
    Tasks: "1,004 environments (container + instruction + pytest verifier), kept only if the reference solution passes"
    Verifier: "pytest via tests/test.sh inside the container; the image ships without tests so the agent cannot read them; suite is copied in at scoring time"
    How to run: "Hugging Face ai-and/termgrade-environments; build base image dsbase-venv312:local, then each task Dockerfile; grade with Terminus-2 via Harbor (as used for the release)"
    License: "Apache-2.0 (environments and trajectories cards)"
    Extra releases: "36,144 graded trajectories (21,910 passes as SFT, 14,234 failures kept); gemma-4-31B-it LoRA/merged checkpoint; +3.1 on Terminal-Bench 2.1 in their RL report"
  clasharness:
    Measures: "Multi-agent conflict resolution in computer-use settings: stale sub-agent reports, contradictory instructions, shared locks, cross-modal mismatches"
    Tasks: "600 evaluation episodes (10 rounds × 60 packages from 20 conflict seeds); difficulty bands 236 / 224 / 140"
    Verifier: "Verifiable by construction: ground truth pre-committed, reference trajectory executed, hybrid code and semantic graders compiled from observable side effects"
    How to run: "Python 3.11+; pip install -e '.[dev]' from google-research/CLASHarness; download tasks-v8 / splits-v8 from Hugging Face yuxianglai117/CLASHarness; evaluate with --split total"
    License: "Code Apache-2.0; dataset CC-BY-4.0"
    Extra releases: "Generation harness and conflict plugins; recorded trajectories for 15 frontier models; paper arXiv 2610.19128"
  audioagentbench:
    Measures: "Speech-to-speech voice agents over multi-turn spoken sessions: tool use, state tracking, ambiguity, knowledge grounding and instruction following, with prompt-injection and sycophancy turns"
    Tasks: "6 benchmarks with 221 turns in total (75, 25, 31, 29, 30 and 31); prerecorded audio in TTS and human-recorded variants, golden tool calls, tool schemas and knowledge bases"
    Verifier: "LLM judge compares outputs with golden tool calls, task state and knowledge base, with realignment and penalty absorption so cascading errors are not double-counted; Claude is the README's default judge"
    How to run: "Python 3.12+ and uv: uv sync, then uv run audio-arena run appointment_bench --model <model> --service <provider>, then audio-arena judge; needs your provider keys and ANTHROPIC_API_KEY for the default judge"
    License: "Code MIT; data CC BY 4.0, English only, for evaluation and not for training (dataset card)"
    Extra releases: "Paper arXiv 2612.04598 (seven realtime systems, 420 session runs; top pass rate 80.3%, top four overlap); leaderboard at audioarena.ai, run by the same group"
  muddlebench:
    Measures: "Whether a tool-using agent asks for clarification when information is missing, rather than when a reference is only ambiguous; each request has four matched versions (2x2: ambiguity by completeness)"
    Tasks: "Full set 5,383 quadruples (21,973 items); main set 1,929 quadruples (7,844 items), split train 1,362, val 188, test 379, heldout 567; includes executable BFCL multi-turn and tau2-bench items"
    Verifier: "Act-or-ask decision judged by a model you configure, plus task success on the executable items; 95% cluster-bootstrap confidence intervals"
    How to run: "pip install -e .[hf,tau2]; muddlebench setup --upstream --hf-repo McmanusChen/MuddleBench; muddlebench eval with your own models file and judge model (downloads pinned upstream environments)"
    License: "Mixed: the card says license other and each item keeps its upstream licence (SGD CC BY-SA 4.0, MuDoCo-QR CC BY-NC 4.0); the GitHub badge says the code is Apache-2.0"
    Extra releases: "Paper arXiv 2612.05041 (14 open-weight models; fine-tuning on the matched versions largely removes acting without asking); a 14-model zero-shot leaderboard in the README"
  phmforge:
    Measures: "LLM agents on industrial prognostics and health management (health analysis, remaining useful life, fault classification, safety or policy, cost-benefit) through MCP-native tools"
    Tasks: "99 expert-authored scenarios over eight asset classes (39, 20, 20, 13 and 7 by category); per the paper, 39 MCP tools wrap published PHM algorithms; 123 Harbor tasks package them"
    Verifier: "JSON ground truth per scenario with tolerances; the card says 33 scenarios have only generic ground truth, so they can be scored only on what it specifies"
    How to run: "Load ibm-research/PHMForge from Hugging Face (configs all, rotating_aero, lithium_ion) or use the harbor/ tasks. The card says the MCP server implementations and evaluation harness are not part of the release"
    License: "Scenarios CC BY 4.0; the underlying sensor datasets keep their own licences"
    Extra releases: "61 of 99 scenarios carry a known_issue note (some errors to be fixed in v1.1); 45 scenarios also ship in IBM's AssetOpsBench PHM release; NeurIPS 2026 Evaluations and Datasets poster per the card"
  tae-bench:
    Measures: "How an agent solved long-horizon multimodal tool-use tasks, not only whether the answer is right: accuracy, plus EIR (effective interaction rate), steps and tokens"
    Tasks: "191 tasks (106 original, 85 adapted from public benchmarks; 148 routine execution and 43 strategy reasoning) over receipts, charts, documents, spreadsheets, audio and code"
    Verifier: "Automatic answer checker per task, plus an evidence graph that labels each tool call effective, redundant, repeat or error; the metrics doc warns that labelling can misjudge a step"
    How to run: "GitHub toolkit plus the task archive and tool model weights from Hugging Face via the hf CLI (zstd needed); runs a tool service and task container with your own model API access"
    License: "Code Apache-2.0; dataset card says license other: authors' parts CC BY 4.0, adapted tasks, third-party materials and model weights keep their own licences (LICENSES.md)"
    Extra releases: "Results for 27 models over 5,157 runs; the authors' cost estimate is USD 3,209.71 (2026-11-17); leaderboard at seerray-lab.github.io/TAE-Bench"
verdict: "Pick by failure mode. AgenticDataBench: data-science agents with skill-level scores. TermGrade: pytest-verified terminal tasks with full trajectories. CLASHarness: multi-agent conflict. AudioAgentBench: voice agents. MuddleBench: ask-or-act clarification. TAE-Bench: tool-call efficiency, but a full run is costly. PHMForge: industrial MCP tasks, but its servers are not released, so it cannot be run end to end. For older suites, start from agent-benchmarks."
sources:
  - title: AgenticDataBench site
    url: https://agenticdatabench.github.io/
    accessed: 2026-11-06
  - title: AgenticDataBench GitHub README
    url: https://github.com/AgenticDataBench/AgenticDataBench
    accessed: 2026-11-06
  - title: "AgenticDataBench paper (arXiv 2607.01647)"
    url: https://arxiv.org/abs/2607.01647
    accessed: 2026-11-06
  - title: AgenticDataBench on Hugging Face
    url: https://huggingface.co/datasets/shawnzzzh/AgenticDataBench
    accessed: 2026-11-06
  - title: "TermGrade announcement (ai&)"
    url: https://www.aiand.com/newsroom/termgrade
    accessed: 2026-11-06
  - title: termgrade-environments on Hugging Face
    url: https://huggingface.co/datasets/ai-and/termgrade-environments
    accessed: 2026-11-06
  - title: termgrade-trajectories on Hugging Face
    url: https://huggingface.co/datasets/ai-and/termgrade-trajectories
    accessed: 2026-11-06
  - title: CLASHarness GitHub README
    url: https://github.com/google-research/CLASHarness
    accessed: 2026-11-06
  - title: "CLASHarness paper (arXiv 2610.19128)"
    url: https://arxiv.org/abs/2610.19128
    accessed: 2026-11-06
  - title: CLASHarness on Hugging Face
    url: https://huggingface.co/datasets/yuxianglai117/CLASHarness
    accessed: 2026-11-06
  - title: AudioAgentBench GitHub README
    url: https://github.com/Design-Arena/audio-agent-bench
    accessed: 2026-12-14
  - title: "AudioAgentBench paper (arXiv 2612.04598)"
    url: https://arxiv.org/abs/2612.04598
    accessed: 2026-12-14
  - title: Audio Agent Bench Suite on Hugging Face
    url: https://huggingface.co/datasets/arcada-labs/audio-agent-bench-suite
    accessed: 2026-12-14
  - title: MuddleBench dataset card on Hugging Face
    url: https://huggingface.co/datasets/McmanusChen/MuddleBench
    accessed: 2026-12-14
  - title: MuddleBench GitHub README
    url: https://github.com/Mckysse/MuddleBench
    accessed: 2026-12-14
  - title: "MuddleBench paper (arXiv 2612.05041)"
    url: https://arxiv.org/abs/2612.05041
    accessed: 2026-12-14
  - title: PHMForge dataset card on Hugging Face
    url: https://huggingface.co/datasets/ibm-research/PHMForge
    accessed: 2026-12-14
  - title: "PHMForge publication page (IBM Research)"
    url: https://research.ibm.com/publications/phmforge-evaluating-llm-agents-on-industrial-prognostics-through-mcp-native-algorithm-grounded-tools
    accessed: 2026-12-14
  - title: TAE-Bench GitHub README
    url: https://github.com/SeerRay-Lab/TAE-Bench
    accessed: 2026-12-14
  - title: "TAE-Bench metrics and evidence labels (docs/metrics.md)"
    url: https://github.com/SeerRay-Lab/TAE-Bench/blob/main/docs/metrics.md
    accessed: 2026-12-14
  - title: TAE-Bench dataset card on Hugging Face
    url: https://huggingface.co/datasets/SeerRay-Lab/TAE-Bench
    accessed: 2026-12-14
last_verified: 2026-12-14
published: 2026-11-06
updated: 2026-12-14
---

## Why these seven

The [agent benchmarks comparison](comparison:agent-benchmarks) covers established suites such as SWE-bench and Terminal-Bench. These seven arrived later and fill gaps that comparison does not yet list. The first three were added on 2026-11-06 and the last four on 2026-12-14:

- **Data-science agents** that have to explore messy tables, not only write code against a fixed repo
- **Terminal agents** graded with real pytest verifiers and released with every failing trajectory
- **Multi-agent computer-use conflict**, where the hard part is fixing shared state, not only spotting a contradiction
- **Voice agents** judged from audio, not text transcripts
- **Clarification decisions**, where an agent must tell "ambiguous but recoverable" from "missing and needed"
- **Industrial prognostics over MCP tools**, a safety-relevant domain with its own algorithms
- **Tool-call efficiency**, which asks how a correct answer was reached

They are different jobs. The table above is for picking which corpus to run, not for ranking models across them.

## AgenticDataBench

Paper arXiv 2607.01647 (Tsinghua University and Ant Digital Technologies). The abstract and body state **97 real datasets** across **15 domains**, **344** tasks covering **433** skills. The public GitHub README withholds **98** tasks for leaderboard integrity; the open `testbed/tasks/dev.jsonl` we fetched held **246** lines (344 − 98). Site metadata also says "344 tasks across 15 domains".

Each public task carries a question, data sources, skill labels, a gold file and an `eval_func` (for example `compare_csv(...)`). Scoring is therefore programmatic against gold, not an LLM judge. Leaderboard results are emailed to the address on the project site. Code is Apache-2.0; the Hugging Face dataset card is `apache-2.0`.

We did not re-run agents. The paper reports baselines on smolagents, DA-Agent, Claude Code and Codex with several frontier models.

## TermGrade

Released by ai& on 2026-10-08. **1,004** environments, each a container, an instruction and a **pytest** verifier, kept only when the reference solution passes. Six models were graded with the Terminus-2 scaffold via Harbor, producing **36,144** trajectories: **21,910** passes (usable as SFT) and **14,234** failures kept in full with per-test verdicts. Both Hugging Face cards are Apache-2.0.

Their RL write-up reports **+3.1** on Terminal-Bench 2.1 for a gemma-4-31B-it run trained on mid-pass-rate tasks. That figure is theirs; we did not reproduce it. The environments README shows an offline loop: build the base image, build a task image, run `solution/solve.sh`, copy tests in, run `tests/test.sh`, read `/logs/verifier/reward.txt`.

## CLASHarness

Google Research, paper arXiv 2610.19128. **600** multi-round episodes in stateful computer-use environments with mock sub-agents, approvals, locks and background daemons. Tasks are **verifiable by construction**: ground truth is pre-committed, a reference trajectory is executed, and hybrid code/semantic graders are compiled from side effects. Difficulty bands across the 600 episodes are **236 / 224 / 140**. Code is Apache-2.0; the Hugging Face dataset is CC-BY-4.0.

The README's reported panel of 15 frontier models finds that fixing state is harder than spotting conflicts, with high failure rates on closing actions such as releasing locks (they cite **58%–72%** failure on one closing-handover category). Treat those model scores as the authors' panel, not a re-run.

Quick start: Python 3.11+, `pip install -e ".[dev]"`, download `tasks-v8` / `splits-v8` from Hugging Face, evaluate with `--split total`.

## AudioAgentBench

Paper arXiv 2612.04598 (submitted 2026-12-02). Six scripted multi-turn tasks (conference assistant, laptop shopping, grocery ordering, dental appointments, event planning, personal assistant) with 221 turns of prerecorded audio. Each task ships golden tool calls, tool schemas and a knowledge base, and the README lists adversarial and edge-case turns: prompt injection, sycophancy traps, false presuppositions, false memory traps and implicit corrections. Because the audio traces are fixed, runs are repeatable at turn level.

The paper's headline results, which are the authors' own: seven realtime voice systems over 420 session runs; the top model averages an 80.3% pass rate but the top four have overlapping 95% confidence intervals; tool-use accuracy on action-bearing turns peaks at 61.4%; and scoring only action-bearing turns lowers apparent accuracy by 22 to 44 percentage points. Scoring uses an LLM judge. The code is MIT and the audio data CC BY 4.0, English only, recorded by two voice actors and intended for evaluation, not training. The leaderboard is run by the same group that wrote the benchmark.

## MuddleBench

Paper arXiv 2612.05041 (submitted 2026-12-03). The design separates two things most benchmarks mix: surface ambiguity (a pronoun or fragment the context resolves) and information completeness (a write-critical argument is actually missing). Every request appears in four matched versions that share the dialogue prefix, tool schema and starting state, so the right first move is to act in two of them and ask in the other two.

The abstract reports that across 14 open-weight models, decisions to ask are largely insensitive to surface ambiguity, but agents often act without asking when information is missing; fine-tuning on the four matched versions largely removes that failure, while training on single decisions lowers success on the original multi-turn tasks. Two practical limits. Licensing is mixed (one upstream source is non-commercial), so check before commercial reuse. And the public Hugging Face file listing includes files named `oracle_private.jsonl`, so reference data is downloadable; assume contamination risk if you evaluate a model trained after its release.

## PHMForge

An IBM Research dataset and NeurIPS 2026 Evaluations and Datasets paper (publication page dated 2026-12-06). 99 scenarios on prognostics and health management, such as estimating the remaining useful life of a battery or classifying a bearing fault, on public datasets including NASA PCoE. The paper abstract says the scenarios are served through 39 MCP-native tools wrapping published algorithms, that the strongest of three frameworks and six backbones reaches 80.8% pass@1, and that replacing MCP tool execution with text retrieval over equivalent evidence drops lithium-ion remaining-useful-life pass-all-3 from 100% to 20% (5 of 5 scenarios against 1 of 5).

Read the caveats before using it. The dataset card says the MCP server implementations and the evaluation harness are not part of this release, so you get scenarios, ground truth and Harbor task packaging but not the 39-tool environment. 61 of the 99 scenarios carry a `known_issue` note; the card lists errors to be fixed in v1.1 (for example question text that names the wrong dataset, and contradictory ground truths) and says to report results with and without the flagged scenarios. The paper's inter-annotator agreement (Krippendorff's alpha 0.75 pooled on a 30-scenario sample, with the lithium-ion scenarios assessed separately) concerns how good the scenarios are, not how the agent is scored.

## TAE-Bench

191 long-horizon tasks with real receipts, charts, documents, spreadsheets, audio and code, 106 original and 85 adapted. A task is scored twice: an automatic checker decides whether the final answer is right, and an evidence graph labels each tool call as effective, redundant, repeat or error. EIR is the share of effective calls among correctly answered runs, so two models with the same accuracy can differ in how wastefully they got there.

The metrics doc is candid that evidence labelling can misjudge a step in both directions. The task archive includes reference answers and checkers, so assume it can leak into training data. Running it needs a tool service, tool model weights and API access for the models under test. The README gives the authors' cost estimate for all 27 models as USD 3,209.71, so budget before a full run. Code is Apache-2.0; the dataset card sets license "other" with per-part terms in `LICENSES.md`.

## How this fits the rest of the site

- Broader suite landscape: [Agent benchmarks](comparison:agent-benchmarks)
- Building an eval harness in general: [Evaluate an AI agent](guide:evaluate-an-ai-agent)
- Voice agent products rather than their tests: [Voice agent platforms](comparison:voice-agent-platforms)
- Established tool-calling suites: [BFCL](entry:bfcl) and [tau-bench](entry:tau-bench) (MuddleBench reuses executable items from BFCL and tau2-bench) and [MCPMark](entry:mcpmark) for MCP tool use
- Testing for injection specifically: [Test an agent for prompt injection](guide:test-an-agent-for-prompt-injection)

## What we verified

The first three were checked on 2026-11-06 and were not re-read on 2026-12-14. The last four were checked on 2026-12-14 against their GitHub READMEs, Hugging Face dataset cards, paper abstracts (arXiv, IBM Research) and, for TAE-Bench, `docs/metrics.md`. We did not download any dataset, install anything or run any agent, and every score quoted here is the authors' own. For the first three, the 2026-11-06 check covered the primary sources listed above, including the AgenticDataBench PDF, the public `dev.jsonl` task count, TermGrade and CLASHarness READMEs and Hugging Face cards. An "AgenticDataBench v1.1" label appears in some secondary write-ups; we did not find a clear v1.1 tag in the paper or README, so this page does not claim a version string.
