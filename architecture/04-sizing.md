# 04 — Hardware Sizing

## Windows Desktop: RTX 3060 12GB + 32GB RAM

### VRAM Budget

```
Total VRAM:                    12,288 MB
OS / display overhead:          ~500 MB
Available for inference:      ~11,788 MB

Allocation strategy:
  LLM model (primary):        5,000-6,000 MB  (Q4_K_M 7-8B)
  LLM KV cache (8K ctx):        500-800 MB
  Whisper STT (small):           ~460 MB
  Piper TTS:                     ~0 MB  (CPU only, ~50MB RAM)
  ─────────────────────────────────────
  Total used:                 ~6,000-7,300 MB
  Headroom:                   ~4,500-5,800 MB
```

**Key insight**: With ~5-6GB headroom after loading the primary LLM + Whisper, you can:
- Keep both LLM and STT loaded simultaneously (no swapping)
- Bump to a 13B Q4 model (~7.5GB) if you run STT on CPU instead
- Never need to offload to system RAM

### Model Options (Ranked by Quality/Fit)

| Model | Params | Quant | VRAM | Ctx | tok/s (est.) | Best For |
|---|---|---|---|---|---|---|
| **Llama 3.1 8B Instruct** | 8B | Q4_K_M | ~5.0 GB | 8192 | 35-45 | General assistant, tool use |
| **Mistral 7B v0.3 Instruct** | 7B | Q4_K_M | ~4.5 GB | 8192 | 40-50 | Fast general, good at following instructions |
| **Qwen 2.5 7B Instruct** | 7B | Q4_K_M | ~4.5 GB | 8192 | 40-50 | Multilingual (Arabic support) |
| **DeepSeek Coder V2 Lite** | 6.7B | Q4_K_M | ~4.2 GB | 8192 | 40-50 | Code-specific tasks |
| **Phi-3 Mini 3.8B** | 3.8B | Q4_K_M | ~2.5 GB | 4096 | 60-70 | Quick one-shot replies, low latency |
| **Llama 3.1 70B** | 70B | Q4_K_M | ~40 GB | — | — | **Does NOT fit** — included for reference |

### Recommended Default Configuration

```yaml
# Primary model: best general quality that fits
primary_model:
  name: "llama3.1:8b-instruct-q4_K_M"
  vram: 5000  # MB
  context: 8192
  use: "general assistant, tool calling"

# Fast model: for quick confirmations, classification
fast_model:
  name: "phi3:mini-q4_K_M"
  vram: 2500  # MB  
  context: 4096
  use: "routing decisions, yes/no, classification"
  note: "Can coexist with primary model in VRAM"

# Code model: swap in when task_type == CODE_ASSIST
code_model:
  name: "deepseek-coder-v2:lite-q4_K_M"
  vram: 4200  # MB
  context: 8192
  use: "code generation, code review"
  note: "Swap with primary model (same VRAM tier)"

# STT model
stt_model:
  name: "whisper-small"
  vram: 460  # MB (can coexist with any LLM above)
  use: "speech-to-text"

# TTS: CPU only
tts:
  name: "piper"
  ram: 50  # MB (negligible)
  use: "text-to-speech, runs on CPU"
```

### Concurrent Load Profile

```
Scenario: Voice conversation (STT + LLM + TTS simultaneous)

  GPU: Whisper STT (460MB) + Llama 3.1 8B (5000MB) = 5460 MB  ✅ fits
  CPU: Piper TTS + NATS + Orchestrator                         ✅ light
  RAM: ~4 GB total (orchestrator, NATS, OS services)            ✅ fine in 32GB

Scenario: Code assistance (LLM only, larger context)

  GPU: DeepSeek Coder 6.7B (4200MB) + KV cache (16K ctx ~1.5GB) = 5700 MB  ✅ fits
  CPU: Orchestrator + tool execution                             ✅ light

Scenario: STT + LLM + Whisper all at once (peak)

  GPU: 5460 MB  ✅
  CPU: orchestrator + NATS + Piper TTS ≈ 2-3 GB RAM
  System RAM: 32 GB - 4 GB = 28 GB free for tools, file ops, etc.
```

### Thermal/Power Notes

- RTX 3060 TDP: 170W. Sustained inference is fine; not a thermal concern in a desktop.
- The i9-14th gen can boost aggressively but LLM serving is GPU-bound; CPU stays cool.

---

## macOS Laptop: CPU-Only Fallback

### When macOS Hub Activates
- Windows desktop is sleeping, off, or unreachable
- User is away from home with laptop only
- User explicitly routes to Mac

### CPU Inference Profile (Intel i9 8-core, 64GB RAM)

The Mac has no usable GPU for inference (Intel UHD 630 ≈ 1.5GB shared, no ML framework support). All inference is **CPU-bound using system RAM**.

| Model | Params | Quant | RAM | Ctx | tok/s (est.) | Viable? |
|---|---|---|---|---|---|---|
| **Phi-3 Mini 3.8B** | 3.8B | Q4_K_M | ~2.5 GB | 4096 | 8-12 | ✅ Best option — usable speed |
| **Mistral 7B** | 7B | Q4_K_M | ~4.5 GB | 4096 | 4-6 | ⚠️ Slow but acceptable for text |
| **Llama 3.1 8B** | 8B | Q4_K_M | ~5.0 GB | 4096 | 3-5 | ⚠️ Slow, reduced context recommended |
| **Any 13B+** | 13B+ | — | 8+ GB | — | 1-3 | ❌ Too slow for interactive use |

### Recommended macOS Configuration

```yaml
# CPU-only mode: optimize for responsiveness over quality
primary_model:
  name: "phi3:mini-q4_K_M"
  ram: 2500  # MB
  context: 4096
  expected_speed: "8-12 tok/s"
  note: "Best speed/quality ratio on CPU. Acceptable for voice."

fallback_model:
  name: "mistral:7b-instruct-q4_K_M"
  ram: 4500
  context: 4096
  expected_speed: "4-6 tok/s"
  note: "Use only for text chat where latency is less critical"

stt:
  name: "whisper-tiny"  # tiny, not small — CPU speed matters
  ram: 150  # MB
  expected_speed: "~real-time on 8 cores"
  note: "Accuracy lower than small; acceptable for English voice commands"

tts:
  name: "piper"
  ram: 50
  expected_speed: "well above real-time on CPU"
```

### Mac Degradation Notice

When Mac takes over as hub, the user sees:

```
⚠️ Running on macOS (CPU only)
  Model: Phi-3 Mini 3.8B — faster but less capable
  STT: Whisper tiny — may mishear complex words
  Speed: ~10 tok/s (vs ~40 on Windows GPU)
  
  Tip: Start your Windows PC for full capability.
```

---

## Android Phone: Thin Client

### On-Device Compute
The Vivo V29e has a Snapdragon 778G (or equivalent mid-range SoC). Running LLMs on-device is technically possible but:

- **Battery drain**: Continuous inference destroys battery life
- **Speed**: Even a 1B model runs at ~5 tok/s on mobile — poor voice UX
- **Storage**: Models consume 2-5GB of phone storage

### Recommendation: Pure Thin Client

The phone does NOT run inference. It handles:

| Function | On-Device | Size |
|---|---|---|
| Audio capture (Opus encode) | Yes | Built-in |
| Audio playback | Yes | Built-in |
| NATS client | Yes | ~2 MB |
| Offline message queue | Yes | SQLite, ~1 MB |
| mDNS discovery | Yes | ~0.5 MB |
| UI (Jetpack Compose) | Yes | ~10 MB |

### Offline Pocket Mode (Future)

If the phone has no hub connectivity:
- Queue voice memos as audio files
- Display "No hub available — messages will send when connected"
- Optionally: run Whisper tiny on-device for local transcription-only (no LLM response)
- This is **Phase 3** scope

---

## Summary: Device Capability Matrix

| Capability | Windows (GPU) | macOS (CPU) | Android (Client) |
|---|---|---|---|
| LLM Inference | ✅ 8B @ 40 tok/s | ⚠️ 3.8B @ 10 tok/s | ❌ |
| STT | ✅ Whisper small | ⚠️ Whisper tiny | ❌ (relay to hub) |
| TTS | ✅ Piper | ✅ Piper | ✅ Playback only |
| Orchestrator | ✅ Primary | ✅ Fallback | ❌ |
| Tool Execution | ✅ Full | ✅ Mac-local tools | ❌ |
| NATS Role | Server | Leaf/Server | Client |
| Recommended For | Primary hub | Portable fallback | Voice I/O + UI |
