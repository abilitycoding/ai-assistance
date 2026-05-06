# Hybrid Personal AI Assistant — Architecture Overview

**Codename**: *Locus* (Latin: "place" — the assistant that works wherever you are)

**Version**: 0.1-draft | **Date**: 2026-05-06

---

## Executive Summary

Locus is a multi-device, hybrid-cloud personal AI assistant with voice and agent capabilities. It operates in four modes—`LOCAL_ONLY`, `CLOUD_PREFERRED`, `AUTO_FAILOVER`, `CLOUD_DISABLED`—with privacy-first defaults: all data stays local unless the user explicitly opts into cloud routing. The system degrades gracefully across network conditions, device availability, and compute capacity.

## Guiding Principles

1. **Privacy by default** — data is local-first; cloud is opt-in per session or per task class.
2. **Transparent routing** — the user always knows which backend (local/cloud) handled each turn.
3. **Graceful degradation** — losing internet, losing the GPU node, or losing the phone should never crash the system; it should narrow capabilities and inform the user.
4. **Provider-swappable** — every external service (LLM, STT, TTS, transport) sits behind an abstraction. No vendor lock-in at the core.
5. **Human-in-the-loop for risk** — destructive or irreversible actions require explicit confirmation. The safety gate is not bypassable by the model.

## Device Roles

| Device | Role | Key Constraint |
|---|---|---|
| **Windows Desktop** (i9-14th, 32GB, RTX 3060 12GB) | **GPU Compute Node** — runs local LLM serving, local STT/TTS, orchestrator hub | VRAM-limited to ~7B-13B quantized models |
| **macOS Laptop** (i9 8-core, 64GB, Intel UHD 630) | **CPU Fallback Hub** — can run orchestrator + small models CPU-only when desktop is off/sleeping | No usable GPU; CPU inference only (slow but viable for ≤7B) |
| **Android Phone** (Vivo V29e-class) | **Thin Client** — mic input, speaker output, UI, push-to-talk; minimal on-device compute | LAN-dependent for full features; basic offline queuing only |

## Document Map

| Document | Contents |
|---|---|
| [01-architecture.md](01-architecture.md) | Reference architecture diagrams, component flows |
| [02-routing-policy.md](02-routing-policy.md) | Routing policy engine, modes, fallback rules, data residency |
| [03-components.md](03-components.md) | Component options for STT, TTS, LLM, orchestration, transport |
| [04-sizing.md](04-sizing.md) | Hardware sizing for RTX 3060 + CPU-only Mac path |
| [05-threat-model.md](05-threat-model.md) | Security threat model and mitigations |
| [06-roadmap.md](06-roadmap.md) | Phased roadmap with acceptance tests |
| [07-open-questions.md](07-open-questions.md) | Decisions the owner must make |
