# Lennert Van Hoyweghen

I build plain-file AI coding workflows, local Linux/Wayland/ROCm tools, and open engineering labs for developers who want verifiable systems they can inspect with `cat`, diff in `git`, and run on their own hardware.

## Flagship Proof

- **Experiment — [Would Your Tests Catch This? (Mutation Testing Lab)](https://lennertvhoy.github.io/Lenny_Guides/interactive/mutation-testing-lab/)**
  *Problem:* AI-authored tests stay green while real boundary bugs ship because author and verifier share the same blind spots.
  *Outcome:* Zero-dependency browser lab injecting real mutants into green suites so you watch weak assertions pass, then compare independent verifiers live.

- **Implementation — [ProjectState_Template](https://github.com/lennertvhoy/ProjectState_Template) & [rocm-gpu-tts](https://github.com/lennertvhoy/rocm-gpu-tts)**
  *Problem:* Long agent sessions drift off-spec while local GPU daemons either lock VRAM or rely on cloud APIs.
  *Outcome:* Four-file repo workflow (`PROJECT.md`, `STATE.yaml`, hooks, receipts) alongside a socket-activated AMD ROCm neural TTS daemon (`~20 ms` CLI dispatch) with VRAM admission guards.

- **Teaching & Almanac — [Lenny Guides](https://lennertvhoy.github.io/Lenny_Guides/) & [*The Last Light*](https://lennertvhoy.github.io/Lenny_Guides/book/)**
  *Problem:* Hard-won lessons on agent reliability, spaced repetition, and local systems disappear into chat logs.
  *Outcome:* 55+ English guides, 14 Dutch flagship pages, a Symptom-First Diagnostic Index, five browser labs, and a free 22-chapter open book (~134k words, CC BY-SA 4.0).

## Measured Field Evidence

- **`408:1` context-resending tax & `0/3 → 3/3` hook retention** — Replayed a 623-turn, 153M-token session meltdown and moved rules from prompt prose into host hooks so constraints survive compaction ([Postmortem Museum](https://lennertvhoy.github.io/Lenny_Guides/prompts/agent-failure-modes/) · [ProjectState Guide](https://lennertvhoy.github.io/Lenny_Guides/workflows/projectstate/)).
- **`17-word` median steering turn across `129` sessions** — Mined `566` real human turns across three coding CLIs into 13 surgical steering moves with 5-minute exercises ([Field Prompting Techniques](https://lennertvhoy.github.io/Lenny_Guides/prompts/field-prompting-techniques/)).

## Current Investigation

**Dec 2026 — Verification Engineering & Tor-Routed Consumer-GPU Agents:** Breaking author/verifier blind-spot correlation ([The Correlated Verifier Problem](https://lennertvhoy.github.io/Lenny_Guides/prompts/correlated-verifier-problem/)) while running isolated, Tor-only local model agents on consumer GPUs ([Field Notes](https://lennertvhoy.github.io/field-notes/tor-routed-agent/)).

---

[Hub](https://lennertvhoy.github.io/) · [Builder's Almanac](https://lennertvhoy.github.io/Lenny_Guides/) · [Diagnostic Index](https://lennertvhoy.github.io/Lenny_Guides/diagnostics/) · [Field Notes](https://lennertvhoy.github.io/field-notes/) · [Atom Feed](https://lennertvhoy.github.io/feed.xml)
