# Open Engineering Knowledge Base & Workshop

Welcome to an open collection of **field notes**, **interactive engineering labs**, **repo-native AI workflows**, **local Linux / Wayland / ROCm tools**, and **hands-on teaching systems** built to inspect, test, and borrow.

> **Start exploring:** [Open Engineering Workshop Hub](https://lennertvhoy.github.io/) · [Lenny Guides — Builder's Almanac](https://lennertvhoy.github.io/Lenny_Guides/) · [Field Notes](https://lennertvhoy.github.io/field-notes/) · [*The Last Light* (Book)](https://lennertvhoy.github.io/Lenny_Guides/book/) · [StatePort](https://lennertvhoy.github.io/StatePort-Site/)

---

## Interactive Labs, Field Notes & *The Last Light*

Zero-dependency browser tools and open writing grounded in measured workflows and real postmortems:

| Resource | What you can explore | Link |
|---|---|---|
| **Context-Burn & Quota Simulator** | Reproduce coordinator token-burn traps, multi-fork spikes, telemetry lag, and checkpoint guards | [Open Lab 01](https://lennertvhoy.github.io/Lenny_Guides/interactive/context-burn-simulator/) |
| **FSRS-5 Readiness Visualizer** | Inspect 19-parameter FSRS-5 memory decay, conservative mastery gates, and 400-day clock offsets | [Open Lab 02](https://lennertvhoy.github.io/Lenny_Guides/interactive/fsrs-readiness-visualizer/) |
| **Delegation & Compute Router** | Pick the cheapest safe execution lane by stakes, reversibility, and privacy, then copy a scoped brief | [Open Lab 03](https://lennertvhoy.github.io/Lenny_Guides/interactive/delegation-router/) |
| **2022–2026 Builder Timeline** | Filter 30+ dated milestones and receipts from 2023 subnetting scripts to local ROCm tools | [Open Lab 04](https://lennertvhoy.github.io/Lenny_Guides/interactive/timeline/) |
| **3D Aim Benchmark** | Playable browser Pointer Lock benchmark paired with `wayland-raw-accel` curves | [Open Benchmark](https://lennertvhoy.github.io/wayland-raw-accel/) |
| **Sumi-Cosmos Pass Explorer** | Scrub 1:1 across 3D Blender relief passes, ink washes, sacred geometry, and 4K composition | [Open Explorer](https://lennertvhoy.github.io/sumi-cosmos/) |
| ***The Last Light*** | Open 22-chapter book (~134k words + 7 appendices) on cognitive debt, verification, and conscious delegation | [Read the Book](https://lennertvhoy.github.io/Lenny_Guides/book/) |
| **Field Notes** | Self-contained static HTML writeups on local AI, agents, and systems — starting with [An Autonomous, Tor-Routed AI Agent on a Consumer GPU](https://lennertvhoy.github.io/field-notes/tor-routed-agent/) | [Read Field Notes](https://lennertvhoy.github.io/field-notes/) |
| **Field Prompting Techniques** | 13 mined agent-steering moves from 129 sessions (17-word median turn) — surgical 10–35 word steering (incl. zero-tool frontier consultant) with 5-min exercises | [Read Field Guide](https://lennertvhoy.github.io/Lenny_Guides/prompts/field-prompting-techniques/) |

---

## Active Open-Source Repositories (17)

### AI Agent Systems & Repo-Native Workflows

Keep state inspectable in Git, verify real journeys, and keep humans in the decision loop.

| Repository | What it does | Field Guide |
|---|---|---|
| [ProjectState_Template](https://github.com/lennertvhoy/ProjectState_Template) | 4-file outcome-first repo workflow (`PROJECT.md`, `STATE.yaml`, `AGENTS.md`, `evidence/`), host hooks, and external journey receipts | [ProjectState v6](https://lennertvhoy.github.io/Lenny_Guides/workflows/projectstate/) |
| [StudyState_Template](https://github.com/lennertvhoy/StudyState_Template) | Repo-native AI study brain in plain Markdown/YAML with FSRS-5 spaced repetition and conservative readiness grading | [StudyState](https://lennertvhoy.github.io/Lenny_Guides/workflows/studystate/) |
| [cognitionstate-template](https://github.com/lennertvhoy/cognitionstate-template) | Deterministic hexagonal Python cognitive-cycle runtime with typed YAML contracts and strict epistemic boundaries | [CognitionState](https://lennertvhoy.github.io/Lenny_Guides/workflows/cognitionstate/) |
| [StatePort-Source](https://github.com/lennertvhoy/StatePort-Source) | Local open-core platform (AGPL-3.0) compiling repo-native StateSpec apps into task-scoped context with approvals & receipts | [Secret Hygiene & Exports](https://lennertvhoy.github.io/Lenny_Guides/safety/secret-hygiene-and-exports/) |
| [StatePort-Site](https://github.com/lennertvhoy/StatePort-Site) | Static public documentation, tutorials, and signed alpha release record ([live site](https://lennertvhoy.github.io/StatePort-Site/)) | [Secret Hygiene & Exports](https://lennertvhoy.github.io/Lenny_Guides/safety/secret-hygiene-and-exports/) |
| [SupportPlane](https://github.com/lennertvhoy/SupportPlane) | Governed AI support cockpit for IT teams — policy gates, approvals, audit trails, and self-hosted K8s sandbox | [Wave Orchestration](https://lennertvhoy.github.io/Lenny_Guides/workflows/wave-orchestration/) |

### Linux, Wayland & Local AI Tooling

Small, auditable tools built to run locally without cloud lock-in, telemetry, or out-of-tree kernel modules.

| Repository | What it does | Field Guide |
|---|---|---|
| [wayland-raw-accel](https://github.com/lennertvhoy/wayland-raw-accel) | Fail-safe C `evdev` → `uinput` mouse acceleration proxy for Wayland + [3D Canvas aim benchmark](https://lennertvhoy.github.io/wayland-raw-accel/) | [Wayland Raw Accel & Input](https://lennertvhoy.github.io/Lenny_Guides/linux/wayland-raw-accel-and-input/) |
| [krita-mcp](https://github.com/lennertvhoy/krita-mcp) | Zero-dependency stdlib 26-tool MCP server and Krita 6 Qt6 Unix-socket bridge plugin with a SHA-1 undo journal | [Building Zero-Dep MCP Servers](https://lennertvhoy.github.io/Lenny_Guides/local-ai/building-zero-dep-mcp-servers/) |
| [rocm-gpu-tts](https://github.com/lennertvhoy/rocm-gpu-tts) | Socket-activated AMD ROCm / CUDA VoxCPM2 neural TTS daemon (`~20 ms` CLI), SpeechML normalizer & VRAM admission guard | [ROCm Local TTS & VRAM](https://lennertvhoy.github.io/Lenny_Guides/local-ai/rocm-local-tts-and-vram/) |
| [omarchy-warm-catppuccin-theme](https://github.com/lennertvhoy/omarchy-warm-catppuccin-theme) | Warm, restrained Catppuccin Mocha palette variant for the Omarchy Linux desktop | [Arch & Omarchy Daily Driver](https://lennertvhoy.github.io/Lenny_Guides/linux/arch-omarchy-daily-driver/) |

### Research, Creative Engineering & Teaching

| Repository | What it does | Field Guide |
|---|---|---|
| [boundary-chess-engine](https://github.com/lennertvhoy/boundary-chess-engine) | Rust Infinite Chess engine studying artificial boundaries, king escape topology, and static containment certificates (`AGPL-3.0`) | [Ideas & Open Problems](https://lennertvhoy.github.io/Lenny_Guides/ideas/ideas-and-open-problems/) |
| [sumi-cosmos](https://github.com/lennertvhoy/sumi-cosmos) | Headless Blender + procedural Python pipeline turning 3D architectural relief passes into 4K *sumi-e* ink artwork ([pass explorer](https://lennertvhoy.github.io/sumi-cosmos/)) | [Builder's Almanac](https://lennertvhoy.github.io/Lenny_Guides/) |
| [LenniesAmazingCIDRConverter](https://github.com/lennertvhoy/LenniesAmazingCIDRConverter) | Step-by-step IPv4 subnetting and VLSM PowerShell 7 CLI (`-Check`) built for networking labs (Dutch) | [Builder Timeline](https://lennertvhoy.github.io/Lenny_Guides/interactive/timeline/) |

### Knowledge Base, Field Notes & Hub

| Repository | Role in the ecosystem | Live Link |
|---|---|---|
| [Lenny_Guides](https://github.com/lennertvhoy/Lenny_Guides) | Bilingual (EN/NL) 25-dimension Builder's Almanac, 4 interactive browser labs, and *The Last Light* | [lennertvhoy.github.io/Lenny_Guides](https://lennertvhoy.github.io/Lenny_Guides/) |
| [field-notes](https://github.com/lennertvhoy/field-notes) | Zero-tracking static HTML field notes on local AI, agents, and systems ([Tor-Routed AI Agent](https://lennertvhoy.github.io/field-notes/tor-routed-agent/)) | [lennertvhoy.github.io/field-notes](https://lennertvhoy.github.io/field-notes/) |
| [lennertvhoy.github.io](https://github.com/lennertvhoy/lennertvhoy.github.io) | Vanilla HTML/CSS/JS Workshop Hub with interactive System Map, `Ctrl+K` search, and full tool catalog | [lennertvhoy.github.io](https://lennertvhoy.github.io/) |
| [lennertvhoy](https://github.com/lennertvhoy/lennertvhoy) | This GitHub profile index mapping visitors into the workshop, labs, book, and active tools | [Profile](https://github.com/lennertvhoy) |

---

## Workshop Principles

- **Plain files over black boxes** — if state can be read with `cat` and diffed in `git`, it stays understandable six months later.
- **Verifiable runs beat green summaries** — execute the real path, record receipts, and verify artifacts independently.
- **Local-first by default** — run on your own hardware, fail safely when stopped, and keep ownership of your files.
- **Honest limits** — state clearly what is measured, what is still experimental, and what a tool explicitly does *not* prove.
