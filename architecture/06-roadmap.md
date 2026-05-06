# 06 — Roadmap

## Phase Overview

```
Phase 1: MVP (Local Core)         ──  8-10 weeks
Phase 2: Beta (Hybrid + Polish)   ──  6-8 weeks  
Phase 3: RC (Multi-device + Hardening) ──  6-8 weeks
                                      ─────────
                                      ~20-26 weeks total
```

---

## Phase 1: MVP — "It Works Offline"

**Goal**: Windows hub + Android client over LAN, fully local inference, voice in/out, basic tool execution.

### Deliverables

| # | Component | Details |
|---|---|---|
| 1.1 | **Ollama setup** | Install, configure Llama 3.1 8B Q4_K_M on RTX 3060. OpenAI-compatible API verified. |
| 1.2 | **Whisper.cpp STT** | `whisper-small` model on GPU. REST API wrapper. |
| 1.3 | **Piper TTS** | CPU-based. Selected English voice. REST API wrapper. |
| 1.4 | **Orchestrator core** | Python (FastAPI). Routes audio → STT → LLM → TTS → audio. Session state in SQLite. |
| 1.5 | **NATS server** | Standalone on Windows. mTLS configured. Subject schema defined. |
| 1.6 | **Android client (PTT)** | Kotlin. PTT button → Opus capture → NATS publish. Receive audio → playback. Status bar (backend indicator). |
| 1.7 | **Tool executor (basic)** | 3 tools: `read_file`, `list_directory`, `run_shell` (sandboxed). Safety levels enforced. Confirmation modal on phone. |
| 1.8 | **Audit logger** | SQLite-based per-turn audit log. Backend, model, latency, tools used. |

### Acceptance Tests — Phase 1

| Test ID | Scenario | Pass Criteria |
|---|---|---|
| **AT-1.1** | **Offline boot** | With internet cable unplugged and Wi-Fi to internet off: start Windows hub, connect phone over LAN. User says "Hello, what can you do?" via PTT. Gets voice response within 5 seconds. Audit log shows `backend: local-ollama`. |
| **AT-1.2** | **Voice round-trip** | PTT → speak → release. Response plays on phone speaker. Transcript visible in chat UI. Latency < 6 seconds end-to-end. |
| **AT-1.3** | **Tool confirmation** | Ask "delete file test.txt". Confirmation dialog appears on phone. User denies. File is NOT deleted. Audit log shows `tools_confirmed: false`. |
| **AT-1.4** | **Tool execution** | Ask "read the contents of README.md". No confirmation needed (READ_ONLY). Response includes file contents. |
| **AT-1.5** | **Session persistence** | Have a 3-turn conversation. Kill orchestrator. Restart. Previous turns visible in chat history. |

---

## Phase 2: Beta — "Cloud When You Want It"

**Goal**: Add cloud backends, routing policy engine, privacy classification, macOS fallback hub.

### Deliverables

| # | Component | Details |
|---|---|---|
| 2.1 | **LLM Router** | Interface with local + cloud backends. Anthropic Claude + OpenAI GPT-4o. Provider abstraction. |
| 2.2 | **Voice Router** | Interface for STT/TTS with local + cloud paths. Deepgram STT, OpenAI TTS as cloud options. |
| 2.3 | **Routing Policy Engine** | Evaluates connectivity, privacy class, user preference, cost, latency. Returns backend decision. |
| 2.4 | **Privacy classifier** | Auto-classifies turns as PUBLIC/INTERNAL/SENSITIVE/SECRET. User override. Session-level lock. |
| 2.5 | **Connectivity probe** | Periodic health checks. Detects internet loss/restoration. Updates routing policy. |
| 2.6 | **Redaction engine** | Strips secrets, internal IPs, paths before cloud routing. Testable with known patterns. |
| 2.7 | **macOS fallback hub** | Ollama CPU (Phi-3 Mini), Whisper tiny, Piper. NATS leaf node. Heartbeat-based promotion. |
| 2.8 | **UI enhancements** | Backend indicator per turn (☁️/💻). Mode selector. Cost counter. Privacy class display. |
| 2.9 | **API key management** | OS keychain integration. Per-provider key storage. Rotation reminders. |
| 2.10 | **Cost tracking** | Per-turn cost calculation for cloud calls. Daily/monthly budget with alert threshold. |

### Acceptance Tests — Phase 2

| Test ID | Scenario | Pass Criteria |
|---|---|---|
| **AT-2.1** | **Cloud routing** | Set mode to `CLOUD_PREFERRED`. Ask a general question. Response served by cloud backend. Audit log shows `backend: cloud-anthropic`. UI shows ☁️. |
| **AT-2.2** | **Privacy block** | Paste source code into chat (auto-classified SENSITIVE). System routes to local even in `CLOUD_PREFERRED` mode. Audit log shows `routing_reason: privacy_class=SENSITIVE`. |
| **AT-2.3** | **Mid-session internet drop** | Start in `AUTO_FAILOVER` with cloud active. Unplug ethernet. Next turn: system detects offline within 15 seconds, routes to local. UI shows "Switched to local." Response still delivered. |
| **AT-2.4** | **Mid-session internet return** | Continue from AT-2.3. Plug ethernet back in. Within 30 seconds, UI shows "Internet restored." Next turn uses cloud (if task is PUBLIC/INTERNAL). No historical turns re-sent to cloud. |
| **AT-2.5** | **Mac failover** | Shut down Windows PC. Within 60 seconds, macOS hub promotes. Phone reconnects. Ask a question — response comes from Mac (Phi-3 Mini). UI shows degradation notice. |
| **AT-2.6** | **Cost cap** | Set daily budget to $0.01. Make cloud calls until budget hit. System blocks cloud and routes to local. UI shows "Daily cloud budget reached." |
| **AT-2.7** | **Redaction** | In `CLOUD_PREFERRED` mode, send a message containing "my API key is sk-abc123". Redaction engine strips the key before cloud send. Audit log shows redaction event. |
| **AT-2.8** | **CLOUD_DISABLED mode** | Set `CLOUD_DISABLED`. Verify API keys are not loaded into process memory (inspect /proc or process memory). All turns route local. Mode persists across restart. |

---

## Phase 3: RC — "Polished Multi-Device"

**Goal**: Tailscale remote access, wake word (optional), expanded tools, hardened security, on-device STT for phone.

### Deliverables

| # | Component | Details |
|---|---|---|
| 3.1 | **Tailscale integration** | Phone ↔ hub works over Tailscale when away from home. Same NATS topology, different network path. |
| 3.2 | **Wake word (optional)** | On-phone wake word detection (e.g., "Hey Locus") using openWakeWord or Porcupine. Secondary confirmation for tool calls. |
| 3.3 | **Expanded tool set** | Web search, calendar, email draft, clipboard, screenshot, system info. Each classified by safety level. |
| 3.4 | **MCP compatibility layer** | Expose tools via MCP protocol for interop with external agent frameworks. |
| 3.5 | **Phone offline mode** | On-device Whisper tiny for transcription-only when no hub available. Queued messages send on reconnect. |
| 3.6 | **Security hardening** | Penetration test LAN attack surface. Audit NKey rotation. Rate limiting on NATS. Session timeout enforcement. |
| 3.7 | **Multi-language support** | Qwen 2.5 7B for Arabic support. Language detection in STT. TTS voice selection per language. |
| 3.8 | **Desktop UI (optional)** | Electron or native tray app for Windows/Mac. Chat interface + settings. Alternative to phone-only interaction. |
| 3.9 | **Conversation sync** | Encrypted sync of conversation history between devices via LAN (SQLite replication). Never touches cloud. |

### Acceptance Tests — Phase 3

| Test ID | Scenario | Pass Criteria |
|---|---|---|
| **AT-3.1** | **Remote access** | Phone on cellular (not home Wi-Fi). Connect via Tailscale. PTT voice round-trip works. Latency < 3 seconds over good cellular. |
| **AT-3.2** | **Phone offline queue** | Phone has no network. User records 3 voice memos via PTT. Phone shows "Queued (3)". Phone reconnects to hub. Messages process in order. Responses delivered. |
| **AT-3.3** | **Tool expansion** | Ask "search the web for Python 3.13 release date". Web search tool executes (READ_ONLY, no confirmation). Correct result returned. |
| **AT-3.4** | **End-to-end security** | Run nmap on LAN. Only expected ports open (NATS TLS port). Attempt connection without valid NKey — rejected. Attempt with expired certificate — rejected. |
| **AT-3.5** | **Conversation sync** | Have conversation on phone. Open Mac client. Same conversation visible. Close phone. Continue conversation on Mac. Re-open phone — all turns synced. |

---

## Milestone Summary

```
Week 0-2:   Ollama + Whisper + Piper running on Windows. Manual CLI test.
Week 3-4:   Orchestrator routes audio→STT→LLM→TTS→audio. NATS running.
Week 5-7:   Android app: PTT, NATS client, basic UI. E2E voice works.
Week 8-10:  Tools, safety gate, audit log. AT-1.x pass. → MVP ✓

Week 11-13: Cloud backends wired. LLM/Voice routers. Routing policy engine.
Week 14-16: Privacy classifier, redaction, connectivity probe. Cost tracking.
Week 17-18: macOS fallback hub. UI polish. AT-2.x pass. → Beta ✓

Week 19-21: Tailscale. Expanded tools. MCP layer. Phone offline.
Week 22-24: Security hardening. Multi-language. Desktop UI.
Week 25-26: AT-3.x pass. Bug fixes. → RC ✓
```

---

## Non-Goals (Explicitly Out of Scope)

- **iOS client** — not in scope until demand justifies Flutter migration
- **Multi-user** — this is a personal assistant, single-user only
- **Cloud-hosted hub** — hub runs on user's hardware; no managed cloud deployment
- **Training / fine-tuning** — use off-the-shelf models; no custom training pipeline
- **Real-time video** — audio and text only
