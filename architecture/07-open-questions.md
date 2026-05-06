# 07 — Open Questions

These are decisions that must be made by the project owner before or during implementation. Each question has a recommendation, but the final call depends on personal priorities and constraints.

---

## Q1: Default Mode

**Question**: What should the default routing mode be on first launch?

| Option | Trade-off |
|---|---|
| `LOCAL_ONLY` | Maximum privacy; user must opt into cloud. May frustrate users who expect cloud quality. |
| `AUTO_FAILOVER` | Best UX — smart routing with privacy guardrails. Requires cloud API keys to be configured. |
| `CLOUD_PREFERRED` | Best quality; treats local as fallback. Privacy-conscious users must manually switch. |

**Recommendation**: `AUTO_FAILOVER` — it respects privacy classification (SENSITIVE/SECRET stay local) while giving the best experience for non-sensitive tasks. First-run wizard should explain modes and let user choose.

**Decision needed**: _______________

---

## Q2: Allowed Cloud Providers

**Question**: Which cloud providers are acceptable? This affects data residency, cost, and capability.

| Provider | Data Policy (API tier) | Notes |
|---|---|---|
| **Anthropic** | Not used for training (API). No long-term retention option. | Best tool use. Your existing provider. |
| **OpenAI** | Not used for training (API). 30-day retention by default, opt-out available. | Broad model range. |
| **Google (Gemini)** | Not used for training (paid API). Data retained for abuse monitoring. | Long context. Multimodal. |
| **Deepgram** | SOC 2 compliant. Data deleted after processing (API tier). | STT specialist. |
| **ElevenLabs** | Data retained for voice model. Opt-out available. | TTS specialist. |

**Recommendation**: Start with **Anthropic** (LLM) + **Deepgram** (STT) + **Piper local** (TTS, no cloud TTS initially). Add others only if needed.

**Decision needed**: _______________

---

## Q3: Monthly Cloud Budget

**Question**: What is the maximum acceptable monthly spend on cloud APIs?

| Budget Tier | Approximate Usage |
|---|---|
| **$0 (local only)** | No cloud. Viable but reduced quality. |
| **$5-10/month** | ~50-100 Haiku calls/day or ~10-20 Sonnet calls/day. Light cloud use for quality-critical tasks. |
| **$20-50/month** | Heavy cloud use. Most general conversations routed to cloud. |
| **$100+/month** | Unlimited cloud; local only as fallback. |

**Recommendation**: Start with a **$20/month** cap. This covers moderate cloud use with Haiku for routine tasks and Sonnet for complex ones. Adjust after first month of real usage data.

**Decision needed**: _______________

---

## Q4: Cloud Data Retention Tolerance

**Question**: What is the maximum acceptable data retention by cloud providers?

| Option | Implication |
|---|---|
| **Zero retention** | Only providers that delete data immediately after processing. Limits options. |
| **≤30 days** | Most API-tier providers qualify. Standard for abuse monitoring. |
| **Provider default** | Accept whatever the provider's policy is. Easiest but least private. |

**Recommendation**: **≤30 days with opt-out where available**. This covers Anthropic and OpenAI API tiers. Reject providers that retain data for training on any tier.

**Decision needed**: _______________

---

## Q5: "Always Local for Code" Rule

**Question**: Should source code always be processed locally, regardless of mode?

| Option | Trade-off |
|---|---|
| **Yes, always local** | Maximum code privacy. Cloud models (which are better at code) can't help. |
| **Local by default, cloud opt-in per session** | Balanced. User explicitly says "I'm OK sending this code to Claude." |
| **Auto-classify per file** | Public repos → OK for cloud; private repos → local. Complex to implement. |

**Recommendation**: **Local by default, cloud opt-in per session**. Source code auto-classifies as `SENSITIVE`, which routes local. User can downgrade a session to `INTERNAL` if they want cloud code help, with a one-time confirmation: "This session's code will be sent to [provider]. Their retention policy is [X]. Continue?"

**Decision needed**: _______________

---

## Q6: Wake Word vs PTT-Only

**Question**: Should the system support always-listening wake word detection?

| Option | Trade-off |
|---|---|
| **PTT only** | No ambient listening. Simple. No false activations. |
| **Wake word on phone** | Convenient hands-free. Always-listening raises privacy concerns. Battery impact. |
| **Wake word on hub** | Desktop mic always listening. Privacy concern in home environment. |

**Recommendation**: **PTT only for MVP and Beta**. Wake word as opt-in in Phase 3, on phone only, using on-device detection (no audio leaves phone until wake word triggers). Wake word must be followed by confirmation for any tool call.

**Decision needed**: _______________

---

## Q7: Conversation Sync Scope

**Question**: How should conversation history sync between devices?

| Option | Trade-off |
|---|---|
| **No sync** | Each device has its own history. Simple. Can't continue conversation across devices. |
| **LAN-only sync** | SQLite replication over NATS. Works at home. History unavailable when devices separated. |
| **Encrypted cloud sync** | Available everywhere. But conversation data touches cloud storage (even if encrypted). |

**Recommendation**: **LAN-only sync** (Phase 3). Conversations replicate between hub devices (Windows ↔ Mac) via NATS JetStream. Phone syncs when on LAN. No cloud sync — this preserves the "conversations never leave your devices" guarantee.

**Decision needed**: _______________

---

## Q8: Primary Programming Language

**Question**: What language for the orchestrator and backend services?

| Option | Trade-off |
|---|---|
| **Python** | Fastest to prototype. Best ML/AI library ecosystem. FastAPI is production-grade. Async support. | 
| **Go** | Better performance. Easy cross-compilation. Smaller binaries. Less ML ecosystem. |
| **Rust** | Best performance. Memory safety. Steep learning curve. Slower development. |
| **TypeScript** | Good for full-stack if desktop UI is Electron. Less ML ecosystem. |

**Recommendation**: **Python** (FastAPI + asyncio). Reasons:
- Ollama, Whisper, Piper all have Python bindings or REST APIs
- NATS has a mature Python client (nats-py)
- Fastest path to MVP
- Performance is not the bottleneck (inference is)
- Move to Go/Rust only if Python becomes a measurable bottleneck

**Decision needed**: _______________

---

## Q9: Desktop UI

**Question**: Is a desktop UI needed, or is phone-only interaction sufficient?

| Option | Trade-off |
|---|---|
| **Phone only** | Simpler. Phone is always on hand. Text interaction for desktop via terminal/CLI. |
| **Phone + Web UI** | Serve a web UI from the hub. Works on any browser. No native app to maintain. |
| **Phone + Native tray app** | Best integration (hotkeys, clipboard, notifications). More development effort. |

**Recommendation**: **Phone + Web UI** for Beta. A simple web interface served by the FastAPI orchestrator. Accessible from any browser on the LAN. Native tray app only if web UI proves insufficient.

**Decision needed**: _______________

---

## Q10: Model Update Strategy

**Question**: How should local models be updated when better versions release?

| Option | Trade-off |
|---|---|
| **Manual** | User runs `ollama pull` when they want. Full control, no surprises. |
| **Notify + approve** | System checks for updates weekly, notifies user, downloads on approval. |
| **Auto-update** | Download and swap in new model versions automatically. Risk of breaking changes. |

**Recommendation**: **Notify + approve**. Weekly check against Ollama model registry. Show notification: "Llama 3.2 8B available (↑ quality, same VRAM). Update?" Download in background, swap on next restart.

**Decision needed**: _______________

---

## Decision Summary

| # | Question | Recommendation | Your Decision |
|---|---|---|---|
| Q1 | Default mode | `AUTO_FAILOVER` | |
| Q2 | Cloud providers | Anthropic + Deepgram | |
| Q3 | Monthly budget | $20/month | |
| Q4 | Max retention | ≤30 days, opt-out | |
| Q5 | Code routing | Local default, cloud opt-in per session | |
| Q6 | Wake word | PTT only until Phase 3 | |
| Q7 | Conversation sync | LAN-only | |
| Q8 | Language | Python (FastAPI) | |
| Q9 | Desktop UI | Web UI from hub | |
| Q10 | Model updates | Notify + approve | |
