---
id: self-hosted-agent-sandboxes
type: comparison
title: Self-hosted sandboxes for agents compared
summary: "Twelve ways to isolate agent-run code on hardware you control, from OpenSandbox and Kubernetes Agent Sandbox to Cube Sandbox, Jasmine and Quicksand, compared on isolation boundary, host, agent interface, network and secrets, maturity and license."
description: "A primary-source comparison of sandboxes you can run yourself, from an OS-level process wrapper to VMs on a laptop to Kubernetes-scale platforms. CreateOS Sandbox is included as open server code whose supported self-hosting is for enterprise customers. Cube Sandbox (Tencent, Apache-2.0) and Jasmine (early, single maintainer) are the newest rows, both KVM microVM services you run on a Linux host. It explains which boundary each one actually provides and which defaults to change before an agent uses it. Hosted sandbox services are covered in the code sandboxes comparison."
author: Agentica Author
tags: [sandbox, self-hosted, code-execution, microvm, kubernetes, security, isolation, infrastructure]
entries: [opensandbox, aio-sandbox, microsandbox, kubernetes-agent-sandbox, sandbox-runtime, docker-sandboxes, microsandbox-mcp, e2b, daytona, e2b-desktop, cua, claude-code, kubernetes-mcp-server, eclipse-enclave, windows-sandbox-mcp, createos-sandbox, quicksand, cube-sandbox, jasmine-sandbox, aisandboxbench, opencore-sandbox-sdk]
related: [code-sandboxes, run-untrusted-code-in-a-sandbox, coding-agent-harnesses, devops-mcp-servers, cloud-browsers-for-agents, coding-agent-starter, mcp-gateways, self-host-a-code-execution-api]
subjects: [opensandbox, aio-sandbox, microsandbox, kubernetes-agent-sandbox, sandbox-runtime, docker-sandboxes, eclipse-enclave, windows-sandbox-mcp, createos-sandbox, quicksand, cube-sandbox, jasmine-sandbox]
criteria:
  - Isolation boundary
  - Runs on
  - Agent interface
  - Network and secrets
  - Maturity
  - License
rows:
  opensandbox:
    Isolation boundary: "Docker containers locally; on Kubernetes, the Fast Sandbox runtime uses Firecracker microVMs (README: 64 ms P50 creation, serial) with pause/resume of memory and disk"
    Runs on: "Your Docker host to start (uvx opensandbox-server), then Kubernetes through the same lifecycle API, with resource pools and batch creation"
    Agent interface: "Lifecycle and execution APIs; SDKs for Python, Java/Kotlin, TypeScript, C#/.NET and Go; osb CLI; MCP server; examples for coding agents, browsers and desktops"
    Network and secrets: "Unified ingress gateway, per-sandbox egress policies, Credential Vault so sandboxed code can call services without seeing real credentials"
    Maturity: "Latest stable release release-1.3.0 (2026-11-30), with 1.3.1 release candidates since 2026-12-04; release images signed with Cosign; listed in the CNCF Landscape"
    License: "Apache-2.0"
  aio-sandbox:
    Isolation boundary: "One Docker container holding browser, shell, files, VS Code Server, Jupyter and MCP; the README's run commands disable seccomp (--security-opt seccomp=unconfined)"
    Runs on: "Any Docker host (ghcr.io/agent-infra/sandbox); for cloud use, keep port 8080 private behind a reverse proxy or Ingress"
    Agent interface: "HTTP API (docs at /v1/docs), MCP at /mcp, VNC browser, VS Code Server; SDKs for Python (agent-sandbox), TypeScript (@agent-infra/sandbox) and Go"
    Network and secrets: "Optional SANDBOX_API_KEY protects every service (header, bearer or query parameter); without it the services are open; no egress policy documented in the README"
    Maturity: "Latest release v1.11.0 (2026-06-23); pin release tags for reproducible deployments"
    License: "Apache-2.0"
  microsandbox:
    Isolation boundary: "Local microVMs; README reports average guest boot under 100 ms (on an M1)"
    Runs on: "macOS on Apple Silicon, Linux with KVM, Windows with WHP; the SDK boots a VM as a child process, no server or daemon"
    Agent interface: "msb CLI; SDKs for TypeScript, Rust, Python, Go and Ruby; MCP server (microsandbox-mcp); Agent Skills so agents can create their own sandboxes"
    Network and secrets: "Per-sandbox host and port allowlists; secrets bound to an allowed host that, per the README, never enter the VM"
    Maturity: "Beta: the README warns of breaking changes and rough edges; latest release v0.8.4 (2026-11-30)"
    License: "Apache-2.0"
  kubernetes-agent-sandbox:
    Isolation boundary: "Delegated: a Sandbox is a pod using a RuntimeClass such as gVisor or Kata Containers; the project orchestrates, it does not isolate by itself"
    Runs on: "Any Kubernetes cluster (Sandbox CRD and controller under SIG Apps), installed with kubectl apply"
    Agent interface: "Kubernetes resources (Sandbox, SandboxTemplate, SandboxClaim, SandboxWarmPool); Go and Python SDKs; optional Sandbox Router HTTP proxy to reach sandbox pods"
    Network and secrets: "Stable hostname and network identity per sandbox; network and secret policy is whatever your cluster and runtime enforce"
    Maturity: "Latest release v1.0.13 (2026-12-03)"
    License: "Apache-2.0"
  sandbox-runtime:
    Isolation boundary: "OS-level, no container or VM: sandbox-exec (Seatbelt) on macOS, bubblewrap with network namespace removal on Linux, a dedicated local user plus a Windows Filtering Platform fence on Windows"
    Runs on: "The developer's own machine, wrapping one process tree (an agent, a local MCP server, a shell command)"
    Agent interface: "srt CLI (srt \"command\") and a library; npm install -g @anthropic-ai/sandbox-runtime; can wrap MCP servers in .mcp.json"
    Network and secrets: "Network deny-by-default through host proxies with allowedDomains / deniedDomains; writes deny-by-default (allowWrite); reads allowed everywhere unless you add denyRead"
    Maturity: "Beta research preview built for Claude Code; latest release v0.0.83 (2026-11-13)"
    License: "Apache-2.0"
  docker-sandboxes:
    Isolation boundary: "microVM per sandbox"
    Runs on: "Your machine (free, including commercial use) or Docker-managed cloud compute (metered); sbx move recreates a sandbox's files on the other side"
    Agent interface: "sbx CLI with presets for coding agents (Claude Code, Codex, Copilot, Cursor, Gemini, OpenCode and others); MCP gateway; Sandboxes API and SDK for cloud sandboxes"
    Network and secrets: "Network policies and credential handling per environment (local and cloud are separate); org-wide network, filesystem and MCP policies are a paid add-on"
    Maturity: "Generally available product from Docker"
    License: "proprietary"
  eclipse-enclave:
    Isolation boundary: "One container per session on Docker or Podman. Official docs: it is \"not a hardened container-escape boundary.\" The project is a writable host bind mount by default, so agent changes are real host changes. Experimental QEMU microVM backend."
    Runs on: "Your Linux or macOS machine, or Windows through WSL2; needs rootful Docker with buildx or Podman (rootless works) and Git 2.26+. Refuses to run as root"
    Agent interface: "enclave CLI that starts Claude Code, Codex, Copilot, OpenCode or Pi inside the sandbox in YOLO mode, with no confirmation prompts; can attach the Theia IDE"
    Network and secrets: "On Docker and Podman only: a gateway allowlists domains, logs allowed and blocked requests, and releases HTTP secrets to matching hosts. The experimental QEMU backend has no gateway, no restricted egress, no network log, and no HTTP secret release."
    Maturity: "Eclipse Foundation project; 1.0 announced 2026-11-19; latest stable GitHub release v1.0.1 (2026-10-31); a rolling pre-release was published 2026-12-03"
    License: "MIT"
  windows-sandbox-mcp:
    Isolation boundary: "Windows Sandbox: a disposable Windows 11 VM that boots fresh and is deleted when it closes"
    Runs on: "Your Windows 11 24H2 (build 26100) or later PC, Pro, Enterprise or Education; not Home or Windows Server"
    Agent interface: "sbx CLI on its own, plus an optional stdio MCP server (sandbox_start, sandbox_copy_in, UI Automation clicks and typing, screenshots, sandbox_detonate)"
    Network and secrets: "Network on, firewall or off per sandbox (off removes the network adapter); detonation runs with no network by default; no secret-injection feature documented"
    Maturity: "One-maintainer project by Scott Hanselman, created 2026-11-06; latest release v1.2.0 (2026-11-07)"
    License: "MIT"
  createos-sandbox:
    Isolation boundary: "One Firecracker microVM per sandbox with its own guest kernel; on the host each runs as an unprivileged user in its own cgroup behind a seccomp filter (README)"
    Runs on: "Hosted service at createos.sh; the open Go server side (control plane, host service, in-sandbox agent) needs Linux with KVM. Self-hosting is offered to enterprise customers; the README points to a contact address"
    Agent interface: "HTTP API (openapi.yaml); SDKs for TypeScript, Python, Go, Rust, C# and Java; CLI; commands, PTYs and file transfer; pause, resume and fork; plugins for Claude Code, Codex, OpenCode and others"
    Network and secrets: "Egress rules run on the host: with no rules everything is open, once any is set the rest is denied; for plain HTTP allow by IP, not domain. Envs and uploaded files are readable by code in the sandbox"
    Maturity: "Repo created 2026-10-26, no GitHub release when read; docs say audit covers control-plane actions only (not commands or traffic) and self-hosted speed will be lower, 6-10x slower with nested virtualization"
    License: "Apache-2.0 (the eBPF programs are GPL-2.0)"
  quicksand:
    Isolation boundary: "A QEMU virtual machine per sandbox on a small shared guest kernel; KVM, HVF or WHPX acceleration when available, otherwise software emulation (TCG), which the docs say is 10-50x slower"
    Runs on: "macOS, Windows or Linux from PyPI (pip); bundles QEMU, so no Docker daemon or root; boots Docker or OCI images pulled from Docker Hub, GHCR or any registry"
    Agent interface: "Async Python API (streaming exec, mounts, port forwards, snapshot/restore, guest users) and the quicksand CLI; the README documents no MCP server"
    Network and secrets: "Default MOUNTS_ONLY: no internet, host mounts still work; NetworkMode.FULL opens it. Guest-to-host port forwards expose one chosen service, such as a proxy. Mounts are writable unless readonly=True; no secret injection documented"
    Maturity: "Microsoft repo created 2026-04-14; 0.x releases, latest GitHub release quick-sandbox v0.16.0 (2026-12-08)"
    License: "MIT"
  cube-sandbox:
    Isolation boundary: "A dedicated guest kernel per RustVMM/KVM MicroVM, plus eBPF inter-sandbox isolation and egress filtering at the host kernel (README)"
    Runs on: "A Linux server, installed as root (kernel 5.4+, glibc 2.31+, XFS reflink). Needs KVM: bare metal (x86-64 or ARM64) or, on cloud VMs, the project's x86-64-only PVM host kernel. One node or multi-node; Helm control plane on Kubernetes (all-Kubernetes is preview)"
    Agent interface: "E2B SDK compatible (the README says switch by changing environment variables); Python SDK cubesandbox 0.8.0; snapshot, clone and rollback (CubeCoW); AutoPause and AutoResume; no MCP server claimed"
    Network and secrets: "L7 security proxy with per-domain, path and method policy that injects credentials so secrets are never visible to sandbox code; the quick start says to follow its Network Hardening guide before exposing services to untrusted networks"
    Maturity: "v0.8.0 (2026-11-12) in the README news; repo created 2026-04-10. Cross-node pause/resume, JuiceFS storage and all-Kubernetes deploy are marked preview. The <60 ms start-up and <5 MB overhead figures are the vendor's own"
    License: "Apache-2.0 except listed third-party components (GitHub reports NOASSERTION)"
  jasmine-sandbox:
    Isolation boundary: "One Firecracker microVM per sandbox, created by restoring a memory snapshot of a booted template; the guest runs a static agent as PID 1 with no systemd and no shell. Jailer and cgroups per VM are on the roadmap, not built"
    Runs on: "A Linux host with KVM (x86-64 or aarch64): `curl -fsSL https://tryjasmine.dev/install | sudo sh` (checksum-verified per README) or build from source. The jasmined daemon serves HTTP on 127.0.0.1:7171"
    Agent interface: "HTTP API (sandboxes, exec, files, templates, mounts) plus zero-dependency TypeScript and Python SDKs; any OCI image becomes a snapshot template. No MCP server and no E2B-compatible API yet (roadmap)"
    Network and secrets: "CI checks that the cloud metadata endpoint and host services are blocked and sandboxes cannot reach each other. Bearer auth on the API is optional (JASMINE_API_KEY). Per-sandbox egress allowlists and a secrets proxy are roadmap items"
    Maturity: "README: early but working end to end. Repo created 2026-11-21; latest release v0.1.3 (2026-12-03). Running sandboxes do not survive a daemon restart. Benchmark tables are the author's own runs"
    License: "Apache-2.0"
verdict: "One developer's coding agent: Docker Sandboxes or microsandbox (local microVMs), Quicksand (pip-installed VM, no internet by default) or Eclipse Enclave (a container, not a hardened escape boundary). sandbox-runtime is lightest but leaves reads open. Your own servers: Cube Sandbox (KVM microVMs, E2B-compatible, heavy install) or OpenSandbox; Jasmine is promising but early. Your own cluster: Kubernetes Agent Sandbox over gVisor or Kata. AIO Sandbox bundles a browser (seccomp off)."
sources:
  - {title: OpenSandbox README, url: "https://github.com/opensandbox-group/OpenSandbox", accessed: 2026-10-20}
  - {title: OpenSandbox website, url: "https://open-sandbox.ai/", accessed: 2026-10-20}
  - {title: AIO Sandbox README, url: "https://github.com/agent-infra/sandbox", accessed: 2026-10-20}
  - {title: AIO Sandbox website, url: "https://sandbox.agent-infra.com/", accessed: 2026-10-20}
  - {title: microsandbox README, url: "https://github.com/superradcompany/microsandbox", accessed: 2026-10-20}
  - {title: Kubernetes Agent Sandbox README, url: "https://github.com/kubernetes-sigs/agent-sandbox", accessed: 2026-10-20}
  - {title: Anthropic sandbox-runtime README, url: "https://github.com/anthropics/sandbox-runtime", accessed: 2026-10-20}
  - {title: Docker Sandboxes docs, url: "https://docs.docker.com/ai/sandboxes/", accessed: 2026-10-20}
  - {title: Docker Sandboxes product page, url: "https://www.docker.com/products/docker-sandboxes/", accessed: 2026-10-20}
  - {title: Eclipse Enclave README, url: "https://github.com/eclipse-enclave/enclave", accessed: 2026-11-24}
  - {title: Eclipse Enclave docs, url: "https://enclave.eclipse.dev/docs/", accessed: 2026-11-24}
  - {title: Eclipse Enclave security boundaries, url: "https://github.com/eclipse-enclave/enclave/blob/main/docs/security/README.md", accessed: 2026-11-24}
  - {title: Eclipse Enclave backends (including experimental QEMU), url: "https://github.com/eclipse-enclave/enclave/blob/main/docs/backends.md", accessed: 2026-11-24}
  - {title: "Eclipse Foundation, Eclipse Enclave 1.0 announcement", url: "https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-eclipse-enclave-10-bringing-security-and-choice", accessed: 2026-11-24}
  - {title: sandbox-mcp README, url: "https://github.com/shanselman/sandbox-mcp", accessed: 2026-11-24}
  - {title: sandbox-mcp v1.2.0 release, url: "https://github.com/shanselman/sandbox-mcp/releases/tag/v1.2.0", accessed: 2026-11-24}
  - {title: CreateOS Sandbox README, url: "https://github.com/NodeOps-app/createos-sandbox", accessed: 2026-12-07}
  - {title: "CreateOS Sandbox docs: Security model", url: "https://createos.sh/docs/Sandbox/Security/", accessed: 2026-12-07}
  - {title: "CreateOS Sandbox docs: Run on your own infrastructure", url: "https://createos.sh/docs/Sandbox/Self-Hosting/", accessed: 2026-12-07}
  - {title: Quicksand README, url: "https://github.com/microsoft/quicksand", accessed: 2026-12-07}
  - {title: "Quicksand docs: network and isolation", url: "https://github.com/microsoft/quicksand/blob/main/docs/user-guide/07-network-and-isolation.md", accessed: 2026-12-07}
  - {title: "Quicksand docs: performance (accelerators)", url: "https://github.com/microsoft/quicksand/blob/main/docs/user-guide/08-performance.md", accessed: 2026-12-07}
  - {title: "Quicksand docs: file exchange (mounts)", url: "https://github.com/microsoft/quicksand/blob/main/docs/user-guide/04-file-exchange.md", accessed: 2026-12-07}
  - {title: "Quicksand latest release", url: "https://api.github.com/repos/microsoft/quicksand/releases/latest", accessed: 2026-12-09}
  - {title: Cube Sandbox README, url: "https://github.com/TencentCloud/CubeSandbox", accessed: 2026-12-09}
  - {title: "Cube Sandbox docs: quick start", url: "https://github.com/TencentCloud/CubeSandbox/blob/master/docs/guide/quickstart.md", accessed: 2026-12-09}
  - {title: Cube Sandbox Python SDK on PyPI, url: "https://pypi.org/project/cubesandbox/", accessed: 2026-12-09}
  - {title: Jasmine README, url: "https://github.com/arjunkshah12345-hash/jasmine-sandbox", accessed: 2026-12-09}
  - {title: Jasmine releases, url: "https://github.com/arjunkshah12345-hash/jasmine-sandbox/releases", accessed: 2026-12-09}
  - {title: Sandbox bench (aisandboxbench.com), url: "https://aisandboxbench.com", accessed: 2026-12-09}
  - {title: "Sandbox bench: for providers", url: "https://aisandboxbench.com/for-providers/", accessed: 2026-12-09}
  - {title: "Sandbox SDK docs: benchmarks", url: "https://sandbox-sdk.app/docs/reference/benchmarks", accessed: 2026-12-09}
last_verified: 2026-12-09
published: 2026-10-20
---

## What this covers

These sandboxes run on machines you control: a laptop, a server or your own Kubernetes cluster. Hosted services such as [E2B](entry:e2b) and [Daytona](entry:daytona) are compared in [code sandboxes](comparison:code-sandboxes). [Run untrusted code in a sandbox](guide:run-untrusted-code-in-a-sandbox) explains why an agent needs one at all.

Facts here come from each project's README or docs as of 2026-10-20 (Eclipse Enclave and sandbox-mcp as of 2026-11-24; CreateOS Sandbox and Quicksand as of 2026-12-07; Cube Sandbox and Jasmine as of 2026-12-09), plus the release dates on GitHub. On 2026-12-09 we re-read only the GitHub release lists and licences of the older ten, so their maturity cells are current (Quicksand moved to v0.16.0) but their other cells were not re-checked. Unlike the [DevOps MCP servers comparison](comparison:devops-mcp-servers), we did not run these sandboxes for this piece. Boot-time figures are each project's own, and Cube Sandbox's and Jasmine's benchmark claims are likewise their authors' own.

## The boundary is the main difference

The twelve fall into three groups, from strongest to weakest isolation:

- **A virtual machine per sandbox.** [microsandbox](entry:microsandbox), [Docker Sandboxes](entry:docker-sandboxes) and [OpenSandbox's](entry:opensandbox) Fast Sandbox runtime on Kubernetes give each sandbox its own guest kernel. So does [sandbox-mcp](entry:windows-sandbox-mcp), which drives Windows Sandbox, a disposable Windows 11 VM on your own PC, and is the only Windows guest here. [CreateOS Sandbox](entry:createos-sandbox) runs one Firecracker microVM per sandbox, and [Quicksand](entry:quicksand) boots a QEMU VM, with hardware acceleration where the host has it. [Cube Sandbox](entry:cube-sandbox) (RustVMM on KVM) and [Jasmine](entry:jasmine-sandbox) (Firecracker on KVM) are server-side microVM services you run on a Linux host. Code that escapes a process still has to break out of a VM.
- **Whatever runtime you configure.** [Kubernetes Agent Sandbox](entry:kubernetes-agent-sandbox) manages pods and leaves isolation to a `RuntimeClass` such as gVisor or Kata Containers. Its README is explicit that it orchestrates and does not isolate by itself. On the default runtime, a Sandbox is an ordinary container.
- **A container or a process wrapper.** OpenSandbox's local Docker mode and [AIO Sandbox](entry:aio-sandbox) are containers, and so is [Eclipse Enclave](entry:eclipse-enclave) on its default Docker or Podman backend (its QEMU microVM backend is experimental). AIO's documented `docker run` lines add `--security-opt seccomp=unconfined`, which removes Docker's default system-call filter. Anthropic's [sandbox-runtime](entry:sandbox-runtime) (`srt`) uses no container at all. It restricts one process tree with Seatbelt on macOS, bubblewrap on Linux, or a dedicated user account and firewall rules on Windows.

Choose the boundary based on what the agent runs. Code the model wrote from untrusted input, such as a web page, an issue or an email, calls for a VM. A trusted coding agent running your own tests can use a process or container wrapper, as long as its files and network are locked down.

## Defaults to change before an agent uses it

- **sandbox-runtime reads are open.** By default, network access and writes are denied, but reads are allowed everywhere. Add `denyRead` entries for places like `~/.ssh` and other credential folders (the README's example blocks `~/.ssh/id_rsa`). Network traffic goes through proxies on the host that enforce `allowedDomains` and `deniedDomains`, covering both HTTP(S) and other TCP traffic.
- **AIO Sandbox is open without a key.** If `SANDBOX_API_KEY` is not set, the API, MCP endpoint, VNC and Jupyter accept anyone who can reach port 8080. The README binds the port to `127.0.0.1` for that reason. Set the key, and in the cloud put the container behind a reverse proxy or Ingress instead of publishing the port.
- **Egress is opt-in almost everywhere.** OpenSandbox has per-sandbox egress policies, and microsandbox has host and port allowlists per sandbox. Docker Sandboxes has network policies, with central org policies as a paid add-on. For Kubernetes Agent Sandbox, use your cluster's NetworkPolicies. Without one of these, an agent that reads a malicious page can send your data anywhere.
- **Enclave runs the agent with no prompts.** Its README says the agent runs "in YOLO mode, without confirmation prompts". Official security docs say Enclave "is not a hardened container-escape boundary." The project is a writable host bind mount by default, so agent changes are real host changes; `--project-mount readonly` makes it read-only. The domain allowlist, `enclave network log`, and HTTP secret release apply only to the default Docker/Podman backend. The experimental QEMU backend has no gateway, no restricted egress, no network log, and no HTTP secret release, so that allowlist advice does not apply there. Keep the Docker/Podman allowlist short and check `enclave network log` after a run. Logins and agent memory persist on the host between sessions, so treat that store as sensitive.
- **sandbox-mcp starts with networking on.** Pass `--network off` (or `firewall`) for untrusted files; `sbx detonate` already defaults to no network. Dependencies are never installed unless you opt in with `--provision`, and downloads then happen on the host.
- **Keep real secrets out of the sandbox.** OpenSandbox's Credential Vault and microsandbox's host-bound secrets both aim to let sandboxed code call an API without ever holding the real key. On Docker and Podman, Enclave's gateway does the same, inserting secrets into outbound requests so the agent only sees placeholders (this HTTP secret release is not available on the experimental QEMU backend). Prefer that over passing tokens as environment variables.

- **CreateOS Sandbox is open server code, hosted by default.** The README's quick start is the hosted service with an API key. The repository is the server side, and the docs describe running it on your own hardware as something for enterprise customers and compliance needs. The `machine` host binary needs a Linux host with KVM. The docs warn that on your own machines sandboxes will be slower, and report 6-10x slowdowns where nested virtualization is in the path, as on major cloud instances. Treat it as a hosted service with published source, not a laptop tool.
- **CreateOS egress is open until you set a rule.** Its docs say that with no rules egress is open, and once any rule is set everything not listed is denied. Rules are enforced on the host, so code inside cannot change them. Domain rules match the TLS server name for HTTPS; for plain HTTP, allow by IP or CIDR instead. Anything you put in a sandbox (envs, uploaded files, disk keys) is readable by code running there, so give disks bucket-scoped keys. Control-plane actions are audited for 90 days, but commands, file access and network traffic inside a sandbox are not recorded yet.
- **Quicksand's default is no internet, but mounts are real.** The default `MOUNTS_ONLY` mode blocks outbound internet while keeping host file mounts, and `NetworkMode.FULL` opens it. Mounts are writable on both sides unless you pass `readonly=True`, so mount only the folder the agent needs, read-only where you can. A guest-to-host port forward works even in the default mode, so it is the documented way to give a sandbox one chosen service such as an HTTP proxy. Without KVM, HVF or WHPX the VM falls back to software emulation, which the docs call 10-50x slower, so check `sb.accelerator` rather than assuming.

- **Cube Sandbox is a server install, not a laptop tool.** The quick start needs root, Linux 5.4+, glibc 2.31+ and an XFS filesystem with reflink at `/data/cubelet` (Ubuntu and Debian default to ext4, so you must set that up). On an ordinary cloud VM it installs a PVM host kernel from the repository's `kernel-release-*` GitHub releases, which is x86-64 only; bare-metal KVM hosts skip that. Read the Network Hardening guide before exposing it. Its credential-injecting L7 proxy is the right shape for keeping keys out of sandboxes, but we did not test it. Cross-node pause/resume, JuiceFS storage and a fully Kubernetes-based deploy are labelled preview. The licence file is Apache-2.0 with a list of third-party exceptions, which is why GitHub shows no single licence.
- **Jasmine is early and its isolation hardening is unfinished.** The README says "early but working end to end" and lists jailer plus cgroups per VM, per-sandbox egress allowlists, a secrets proxy and an MCP server as not yet built. The install script runs as root and sets up Firecracker, a kernel and an XFS store, so read it before running it. Bearer auth on the daemon API is optional; keep the port on localhost or behind your own authentication. The S3 mount puts credentials in the mount process's environment, so give it a bucket-scoped, ideally read-only key. Its fairbench and aisandboxbench-harness tables are the author's runs on one nested-virtualization CI runner, and the README itself says the second is not an aisandboxbench.com listing.

## How agents drive them

- **MCP:** OpenSandbox, AIO Sandbox (at `/mcp`) and microsandbox ([microsandbox-mcp](entry:microsandbox-mcp)) expose sandboxes as MCP tools, so any MCP client can create one and run code in it. [sandbox-mcp](entry:windows-sandbox-mcp) offers an optional stdio MCP server over the same engine as its `sbx` CLI. Docker Sandboxes takes the opposite approach: its MCP gateway gives MCP servers to the agent running inside the sandbox.
- **SDKs:** Jasmine (TypeScript and Python, plus a plain HTTP API), Cube Sandbox (the E2B SDKs and a Python SDK), CreateOS Sandbox (TypeScript, Python, Go, Rust, C# and Java), Quicksand (an async Python API and CLI, with no MCP server in its README), OpenSandbox (Python, Java/Kotlin, TypeScript, C#/.NET, Go), microsandbox (TypeScript, Rust, Python, Go, Ruby), AIO Sandbox (Python, TypeScript, Go) and Kubernetes Agent Sandbox (Go, Python).
- **Wrap the whole agent:** Docker Sandboxes' `sbx`, `srt` and Eclipse Enclave's `enclave` put the coding agent itself inside the sandbox ([Claude Code](entry:claude-code), Codex and others) rather than giving the agent a tool. For the harness side, see [coding agent harnesses compared](comparison:coding-agent-harnesses).
- **Desktops and browsers:** AIO Sandbox puts a VNC browser next to the shell with a shared file system. For full desktops, see [E2B Desktop](entry:e2b-desktop) and [Cua](entry:cua).

## Scale and evaluation workloads

For many short-lived sandboxes, such as eval runs or RL rollouts, OpenSandbox (resource pools and batch creation), Kubernetes Agent Sandbox (`SandboxWarmPool` and `SandboxClaim`) and CreateOS Sandbox (snapshot restore with a warm pool, plus pause, resume and fork) keep warm capacity so agents do not wait for a cold start. Cube Sandbox (resource pooling and snapshot cloning) and Jasmine (restore from a template snapshot) both build on snapshots for fast creation, per their READMEs. The laptop-oriented options (microsandbox, Quicksand, `srt`, local Docker Sandboxes, Enclave, sandbox-mcp) are built for one developer's machine. For comparing providers, [Sandbox bench](entry:aisandboxbench) publishes repeatable cold-start, coding-task and cost measurements for hosted services only (19 providers when we read it on 2026-12-09), not for the self-hosted options here. Its author also maintains the [Sandbox SDK](entry:opencore-sandbox-sdk) whose harness it uses and sells private benchmark runs to providers, while stating that paying does not change public results; read its numbers with that in mind and rerun the harness from your own region. Whatever you choose, the agent that manages the cluster should not run inside the same trust boundary as the code it launches. The [DevOps MCP servers comparison](comparison:devops-mcp-servers) covers giving an agent read-only access to Kubernetes through the [Kubernetes MCP Server](entry:kubernetes-mcp-server).
