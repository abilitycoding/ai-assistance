# 01 — Reference Architecture

## High-Level Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LOCUS SYSTEM                                 │
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────────────┐  │
│  │ Android  │    │  macOS   │    │     Windows Desktop          │  │
│  │  Client  │    │  Client  │    │  ┌────────────────────────┐  │  │
│  │          │    │  + CPU   │    │  │   Orchestrator Hub     │  │  │
│  │ PTT Mic  │    │  Fallback│    │  │  ┌──────────────────┐  │  │  │
│  │ UI Shell │    │  Hub     │    │  │  │  Routing Policy  │  │  │  │
│  │ TTS Out  │    │          │    │  │  │  Engine          │  │  │  │
│  └────┬─────┘    └────┬─────┘    │  │  └──────────────────┘  │  │  │
│       │               │          │  │  ┌──────────────────┐  │  │  │
│       │   LAN/Tailscale│          │  │  │  Agent/Tool      │  │  │  │
│       └───────┬───────┘          │  │  │  Executor        │  │  │  │
│               │                  │  │  └──────────────────┘  │  │  │
│               ▼                  │  │  ┌──────────────────┐  │  │  │
│  ┌────────────────────────┐      │  │  │  Session/State   │  │  │  │
│  │   Message Bus (NATS)   │◄────►│  │  │  Manager         │  │  │  │
│  └────────────────────────┘      │  │  └──────────────────┘  │  │  │
│               │                  │  └────────────────────────┘  │  │
│               ▼                  │  ┌────────────────────────┐  │  │
│  ┌────────────────────────┐      │  │  Local Inference      │  │  │
│  │     Backend Layer      │      │  │  ┌──────┐ ┌────────┐  │  │  │
│  │  ┌──────┐  ┌────────┐ │      │  │  │Ollama│ │Whisper │  │  │  │
│  │  │ LLM  │  │ Voice  │ │      │  │  │ LLM  │ │ STT    │  │  │  │
│  │  │Router│  │ Router │ │      │  │  └──────┘ └────────┘  │  │  │
│  │  └──┬───┘  └───┬────┘ │      │  │  ┌──────┐             │  │  │
│  │     │          │      │      │  │  │Piper │             │  │  │
│  │     ▼          ▼      │      │  │  │ TTS  │             │  │  │
│  │  ┌──────┐  ┌────────┐ │      │  │  └──────┘             │  │  │
│  │  │Local │  │Local   │ │      │  └────────────────────────┘  │  │
│  │  │ LLM  │  │STT/TTS │ │      └──────────────────────────────┘  │
│  │  └──────┘  └────────┘ │                                        │
│  │  ┌──────┐  ┌────────┐ │      ┌──────────────────────────────┐  │
│  │  │Cloud │  │Cloud   │ │      │   Shared Storage (SQLite)    │  │
│  │  │ LLM  │  │STT/TTS │ │      │   + Encrypted Sync          │  │
│  │  └──────┘  └────────┘ │      └──────────────────────────────┘  │
│  └────────────────────────┘                                        │
└─────────────────────────────────────────────────────────────────────┘
```

## Flow: LAN Offline (LOCAL_ONLY)

```mermaid
sequenceDiagram
    participant Phone as Android (PTT)
    participant Bus as NATS (LAN)
    participant Hub as Windows Hub
    participant LLM as Ollama (RTX 3060)
    participant STT as Whisper.cpp
    participant TTS as Piper TTS

    Phone->>Bus: audio_chunk (opus-encoded)
    Bus->>Hub: route to orchestrator
    Hub->>STT: transcribe(audio)
    STT-->>Hub: text transcript
    Hub->>Hub: Routing Policy → LOCAL_ONLY
    Hub->>LLM: generate(prompt, tools)
    LLM-->>Hub: response + tool_calls
    Hub->>Hub: Safety gate check
    alt Tool requires confirmation
        Hub->>Bus: confirm_request → Phone
        Phone-->>Bus: user_confirm(yes)
        Bus->>Hub: confirmed
    end
    Hub->>Hub: Execute tool
    Hub->>TTS: synthesize(response_text)
    TTS-->>Hub: audio_out
    Hub->>Bus: audio_response → Phone
    Bus->>Phone: play audio
```

## Flow: Online Hybrid (AUTO_FAILOVER)

```mermaid
sequenceDiagram
    participant Phone as Android (PTT)
    participant Bus as NATS (LAN)
    participant Hub as Windows Hub
    participant Policy as Routing Policy
    participant Cloud as Cloud API
    participant Local as Local Inference

    Phone->>Bus: audio_chunk
    Bus->>Hub: route to orchestrator

    Hub->>Policy: evaluate(task_type, privacy_class, connectivity, user_pref)
    Policy-->>Hub: decision: CLOUD (latency OK, non-sensitive)

    Hub->>Cloud: STT + LLM request
    
    alt Cloud responds within SLO (3s)
        Cloud-->>Hub: response
    else Cloud timeout / error
        Hub->>Policy: fallback triggered
        Policy-->>Hub: reroute → LOCAL
        Hub->>Local: STT + LLM request
        Local-->>Hub: response (slower, smaller model)
        Hub->>Hub: notify_user("Switched to local — internet unavailable")
    end
    
    Hub->>Hub: Safety gate + tool execution
    Hub->>Phone: response (audio + text)
```

## Flow: Mid-Session Internet Drop

```mermaid
sequenceDiagram
    participant Hub as Orchestrator
    participant Probe as Connectivity Probe
    participant Policy as Routing Policy
    participant Cloud as Cloud API
    participant Local as Local Inference

    Note over Probe: Periodic health check (10s interval)
    Probe->>Cloud: HEAD https://api.anthropic.com/health
    Cloud-->>Probe: timeout / unreachable
    Probe->>Policy: connectivity_state = OFFLINE
    Policy->>Hub: mode_change(AUTO_FAILOVER → LOCAL_ONLY)
    Hub->>Hub: Log: "Internet lost at T+42s. Switching to local."
    Hub->>Hub: Notify user via status indicator

    Note over Hub: Subsequent turns use local inference

    Note over Probe: Later...
    Probe->>Cloud: HEAD https://api.anthropic.com/health
    Cloud-->>Probe: 200 OK
    Probe->>Policy: connectivity_state = ONLINE
    Policy->>Hub: mode_change(LOCAL_ONLY → AUTO_FAILOVER)
    Hub->>Hub: Notify user: "Internet restored. Cloud available."
    Note over Hub: Next turn may use cloud (per policy)
```

## Hub Failover: Windows Off → macOS Takes Over

```
┌─────────────────┐        ┌─────────────────┐
│  Windows Hub    │        │  macOS Standby   │
│  (primary)      │        │  Hub             │
│                 │        │                  │
│  NATS server    │  LAN   │  NATS client     │
│  Ollama (GPU)   │◄──────►│  Ollama (CPU)    │
│  Orchestrator   │        │  Orchestrator    │
│  (active)       │        │  (standby)       │
└────────┬────────┘        └────────┬─────────┘
         │                          │
         │  heartbeat timeout       │
         │  (30s no response)       │
         ▼                          ▼
┌─────────────────┐        ┌─────────────────┐
│  Windows Hub    │        │  macOS Hub       │
│  (OFFLINE)      │        │  (PROMOTED)      │
│                 │        │                  │
│                 │        │  NATS server     │
│                 │        │  Ollama (CPU)    │
│                 │        │  Orchestrator    │
│                 │        │  (active, degraded)│
└─────────────────┘        └─────────────────┘

Degraded capabilities:
  - LLM: CPU inference only (slow, ≤7B model)
  - STT: Whisper tiny/base (real-time on 8 cores)
  - TTS: Piper (CPU, fast enough)
  - Tools: Local filesystem tools work; GPU-dependent tools unavailable
```

## Component Registry

Each component registers with the orchestrator on startup:

```yaml
# Example component registration
component:
  id: "llm-local-ollama"
  type: "llm_backend"
  device: "windows-desktop"
  capabilities:
    models: ["mistral-7b-q4", "llama3-8b-q4", "deepseek-coder-6.7b-q4"]
    max_context: 8192
    gpu_vram_available: 10240  # MB (12GB - OS overhead)
  health_endpoint: "http://192.168.1.100:11434/api/tags"
  priority: 1  # lower = preferred
```
