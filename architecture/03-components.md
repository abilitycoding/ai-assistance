# 03 — Component Options

## STT (Speech-to-Text)

### Local Options

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Whisper.cpp** | Fast, battle-tested, CUDA support, many model sizes. `tiny` runs real-time on CPU; `small`/`medium` leverage GPU. | Not streaming-native (chunked). English-optimized; multilingual OK but not great for Arabic. | **Primary choice** — `small` model on GPU (~460MB VRAM), `tiny` on CPU fallback. |
| **faster-whisper** (CTranslate2) | 4x faster than vanilla Whisper, lower VRAM via int8. Streaming-capable with VAD. | Python dependency; slightly more complex deployment than whisper.cpp. | **Strong alternative** — use if Python is already in the stack. |
| **Vosk** | Truly streaming, very lightweight, offline-native. | Lower accuracy than Whisper. Limited model selection. | Fallback for ultra-constrained devices; not primary. |

### Cloud Options

| Option | Pros | Cons |
|---|---|---|
| **Deepgram** | Fast streaming, good accuracy, reasonable pricing ($0.0043/min). WebSocket API. | Vendor lock-in; data leaves device. |
| **OpenAI Whisper API** | Same Whisper model quality; simple REST API. | Not streaming; 25MB file limit; OpenAI data policies. |
| **Google Cloud STT** | Streaming, multilingual, Speaker diarization. | Complex pricing; Google data policies. |

**Abstraction**: `SttBackend` interface — `transcribe(audio_stream) → AsyncIterator<TranscriptChunk>`

---

## TTS (Text-to-Speech)

### Local Options

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Piper** | Very fast CPU inference (~RT on Raspberry Pi, effortless on i9). VITS-based, natural-sounding. Many voices. ~50MB per voice. | Limited voice cloning. Quality below cloud providers. | **Primary choice** — fast, lightweight, good enough for assistant UX. |
| **Coqui TTS (XTTS v2)** | Voice cloning, multi-language, very natural. GPU-accelerated. | ~2GB VRAM; slower than Piper; project maintenance uncertain. | Use if voice quality is critical and VRAM budget allows. |
| **eSpeak-ng** | Tiny, universal, robotic. | Unacceptable quality for primary use. | Emergency fallback only. |

### Cloud Options

| Option | Pros | Cons |
|---|---|---|
| **ElevenLabs** | Best quality, voice cloning, streaming. | Expensive ($0.18/1K chars); vendor lock-in. |
| **OpenAI TTS** | Good quality, simple API, reasonable cost. | Limited voices; not streaming. |
| **Google Cloud TTS** | WaveNet/Neural2 voices, streaming, SSML support. | Pricing complexity; Google data policies. |

**Abstraction**: `TtsBackend` interface — `synthesize(text, voice_id) → AudioStream`

---

## LLM (Large Language Model)

### Local Serving

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Ollama** | Dead simple setup, model management, OpenAI-compatible API. CUDA support. Auto-quantization. | Limited batching; no speculative decoding; single-model default. | **Primary choice** — simplicity wins for single-user system. |
| **llama.cpp server** | Maximum control, latest optimizations, speculative decoding. Flash attention. | Manual model management; more ops burden. | Use directly only if Ollama's overhead is measurable. |
| **vLLM** | Production-grade, PagedAttention, high throughput. | Overkill for single-user; higher VRAM overhead; Linux-first (Windows WSL2 needed). | Not recommended for this use case. |

### Cloud Providers

| Provider | Models | Pricing (approx input/output per 1M tokens) | Notes |
|---|---|---|---|
| **Anthropic** | Claude Sonnet 4.6, Claude Haiku 4.5 | $3/$15 (Sonnet), $0.80/$4 (Haiku) | Strong tool use; prompt caching. |
| **OpenAI** | GPT-4o, GPT-4o-mini | $2.50/$10 (4o), $0.15/$0.60 (mini) | Broad ecosystem. |
| **Google** | Gemini 2.5 Pro/Flash | $1.25/$10 (Pro), $0.15/$0.60 (Flash) | Long context; multimodal. |

**Abstraction**: `LlmBackend` interface:

```python
class LlmBackend(Protocol):
    async def generate(
        self,
        messages: list[Message],
        tools: list[ToolDef] | None = None,
        temperature: float = 0.7,
        max_tokens: int = 4096,
    ) -> AsyncIterator[GenerateChunk]:
        """Stream response chunks including tool calls."""
        ...
    
    def model_info(self) -> ModelInfo:
        """Return model name, context window, capabilities."""
        ...
    
    async def health(self) -> bool:
        """Check if backend is available."""
        ...
```

### Model Sizing for RTX 3060 12GB

See [04-sizing.md](04-sizing.md) for detailed analysis. Summary:

| Model | Quantization | VRAM | Context | Speed (tok/s) | Use Case |
|---|---|---|---|---|---|
| Llama 3 8B | Q4_K_M | ~5.0 GB | 8192 | ~35-45 | General assistant |
| Mistral 7B v0.3 | Q4_K_M | ~4.5 GB | 8192 | ~40-50 | General, fast |
| DeepSeek Coder 6.7B | Q4_K_M | ~4.2 GB | 8192 | ~40-50 | Code tasks |
| Phi-3 Mini 3.8B | Q4_K_M | ~2.5 GB | 4096 | ~60-70 | Quick replies |

---

## Orchestration / Agent Framework

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Custom Python (FastAPI + asyncio)** | Full control, minimal dependencies, easy to debug. Wrap LLM/Voice routers directly. | Must build tool execution, state management, safety layer from scratch. | **Primary choice** — the orchestrator is the core differentiator; own it. |
| **LangGraph** | Built-in state machines, tool routing, checkpointing. | Heavy dependency; abstractions may fight hybrid routing needs. | Too opinionated for this use case. |
| **Semantic Kernel** | Microsoft-backed, .NET/Python, multi-provider. | Enterprise-oriented; overhead. | Not recommended. |

### Agent/Tool Executor

The tool layer implements an **MCP-inspired** surface:

```python
class ToolRegistry:
    """Register and execute tools with safety classification."""
    
    tools: dict[str, ToolDef]
    
    def register(self, tool: ToolDef) -> None: ...
    
    async def execute(
        self, 
        tool_name: str, 
        args: dict,
        safety_level: SafetyLevel,  # READ_ONLY, WRITE, DESTRUCTIVE
        session: Session,
    ) -> ToolResult:
        """
        Execute tool with safety gate.
        DESTRUCTIVE tools ALWAYS require user confirmation.
        WRITE tools require confirmation unless user has pre-approved the class.
        READ_ONLY tools execute immediately.
        """
        ...
```

**Safety levels**:

| Level | Examples | Confirmation |
|---|---|---|
| `READ_ONLY` | Read file, list directory, search, web lookup | None |
| `WRITE` | Write file, create directory, send message draft | Configurable (default: confirm) |
| `DESTRUCTIVE` | Delete file, run shell command, send email, git push | **Always confirm** |

---

## Message Bus

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **NATS** | Lightweight (~15MB), embedded mode, pub/sub + request/reply, JetStream for persistence. Native TLS + auth. | Another process to manage. | **Primary choice** — purpose-built for this pattern. |
| **ZeroMQ** | Library (no separate process), very fast. | No built-in persistence, auth, or discovery. | Too low-level for multi-device. |
| **MQTT (Mosquitto)** | IoT-proven, tiny, great for constrained devices. | Less suited for request/reply patterns. | Good alternative if NATS feels heavy. |
| **gRPC direct** | No bus needed; point-to-point. | Tight coupling; harder to add devices; no pub/sub. | Avoid for multi-device. |

### NATS Topology

```
Windows Desktop:
  - NATS server (embedded in orchestrator or standalone)
  - Subjects:
    - locus.audio.in          (phone → hub: raw audio)
    - locus.audio.out         (hub → phone: TTS audio)
    - locus.text.in           (any client → hub: text input)
    - locus.text.out          (hub → clients: text response)
    - locus.control.confirm   (hub → client: confirmation request)
    - locus.control.response  (client → hub: confirmation response)
    - locus.system.health     (heartbeats, status)
    - locus.system.mode       (mode changes, notifications)

macOS Standby:
  - NATS leaf node (connects to Windows NATS)
  - Subscribes to locus.system.health
  - On Windows heartbeat timeout → promotes to server
```

---

## Mobile Client Approach

| Approach | Pros | Cons | Recommendation |
|---|---|---|---|
| **Native Android (Kotlin)** | Best mic/audio access, background services, PTT via hardware button, notification integration. | Platform-specific; more dev effort. | **Primary choice** for MVP — voice UX needs native audio APIs. |
| **Flutter** | Cross-platform (future iOS); single codebase. | Audio/background service support less mature. Dart ecosystem. | Consider for Beta if iOS becomes a target. |
| **PWA + WebSocket** | Zero install; works on any device with a browser. | No hardware button PTT; limited background audio; no push when closed. | Supplement, not primary — good for quick web access. |

### Android Client Architecture

```
┌─────────────────────────────┐
│  Android Client             │
│                             │
│  ┌───────────────────────┐  │
│  │  UI Layer (Compose)   │  │
│  │  - Chat view          │  │
│  │  - Status bar         │  │
│  │  - Confirmation modal │  │
│  └──────────┬────────────┘  │
│             │               │
│  ┌──────────▼────────────┐  │
│  │  Audio Engine         │  │
│  │  - PTT capture        │  │
│  │  - Opus encode        │  │
│  │  - TTS playback       │  │
│  └──────────┬────────────┘  │
│             │               │
│  ┌──────────▼────────────┐  │
│  │  Transport Layer      │  │
│  │  - NATS client        │  │
│  │  - mDNS hub discovery │  │
│  │  - Tailscale (opt.)   │  │
│  │  - Offline queue      │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

---

## Transport: LAN + Optional Remote

### LAN (Primary)

- **mDNS/DNS-SD** for hub discovery (phone finds Windows/Mac hub automatically)
- **NATS** over LAN with mTLS
- Latency: <5ms within home Wi-Fi

### Remote (Optional, Internet Required)

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Tailscale** | Zero-config VPN, WireGuard-based, NAT traversal, device auth. Free for personal use (up to 3 users). | Requires Tailscale account; depends on coordination server for initial connection. | **Primary choice** — trivially makes LAN topology work remotely. |
| **WireGuard (self-hosted)** | No third-party dependency; full control. | Manual NAT traversal; dynamic DNS needed; more setup. | For advanced users who want zero third-party. |
| **Cloudflare Tunnel** | HTTP/WebSocket tunnel; no port forwarding. | HTTP-only (would need to wrap NATS in WebSocket). | Too constraining. |

**Justification for Tailscale**: It makes the phone ↔ hub connection work identically whether you're at home or remote. The NATS client on the phone connects to the hub's Tailscale IP, which works on LAN (direct) or remotely (via relay/NAT traversal). No architecture changes needed for remote access — it's just another network path.
