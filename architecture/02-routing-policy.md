# 02 — Routing Policy Engine

## Policy Engine Inputs

The routing policy engine evaluates every request against these inputs:

```
┌─────────────────────────────────────────────┐
│            ROUTING POLICY ENGINE            │
│                                             │
│  Inputs:                                    │
│  ┌───────────────────────────────────────┐  │
│  │ 1. connectivity_state                 │  │
│  │    ONLINE | DEGRADED | OFFLINE        │  │
│  │                                       │  │
│  │ 2. user_preference                    │  │
│  │    Mode override set by user          │  │
│  │                                       │  │
│  │ 3. task_type                          │  │
│  │    VOICE_CHAT | CODE_ASSIST |         │  │
│  │    FILE_OP | WEB_SEARCH | GENERAL     │  │
│  │                                       │  │
│  │ 4. privacy_class                      │  │
│  │    PUBLIC | INTERNAL | SENSITIVE |    │  │
│  │    SECRET                             │  │
│  │                                       │  │
│  │ 5. cost_budget                        │  │
│  │    Remaining $ for billing period     │  │
│  │                                       │  │
│  │ 6. latency_slo                        │  │
│  │    Target response time (ms)          │  │
│  │                                       │  │
│  │ 7. local_capacity                     │  │
│  │    GPU available? Queue depth?        │  │
│  │    CPU fallback viable?               │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  Output: BackendDecision                    │
│  {                                          │
│    llm_backend:  LOCAL | CLOUD_<provider>   │
│    stt_backend:  LOCAL | CLOUD_<provider>   │
│    tts_backend:  LOCAL | CLOUD_<provider>   │
│    fallback_chain: [ordered alternatives]   │
│    reason: string (for audit log)           │
│  }                                          │
└─────────────────────────────────────────────┘
```

## Modes

| Mode | Description | When Active |
|---|---|---|
| `LOCAL_ONLY` | All inference local. No network calls to cloud APIs. | User explicitly sets; or internet absent and user hasn't pre-authorized cloud. |
| `CLOUD_PREFERRED` | Use cloud when available for speed/quality; local as fallback. | User explicitly opts in; non-sensitive workloads. |
| `AUTO_FAILOVER` | Start with best available (usually cloud for quality); auto-switch on failure. | **Default mode**. Respects privacy class — sensitive data still stays local. |
| `CLOUD_DISABLED` | Like `LOCAL_ONLY` but persists across restarts. Cloud API keys are not loaded into memory. | User sets when doing sensitive work for extended periods. |

### Mode Transition Rules

```
                    user_set("local")
    ┌──────────────────────────────────┐
    │                                  ▼
┌───┴────────┐   internet_lost   ┌──────────┐
│   AUTO_    │──────────────────►│  LOCAL_   │
│  FAILOVER  │◄──────────────────│   ONLY    │
│  (default) │   internet_back   │           │
└───┬────────┘   + was auto      └──────────┘
    │                                  ▲
    │  user_set("cloud")               │
    ▼                                  │
┌────────────┐   user_set("local")     │
│   CLOUD_   │─────────────────────────┘
│  PREFERRED │
└────────────┘

    user_set("disable_cloud") → CLOUD_DISABLED (sticky)
    user_set("enable_cloud")  → AUTO_FAILOVER
```

## Privacy Classification

Every session and every message can carry a privacy class. The class determines what backends are eligible.

| Privacy Class | Allowed Backends | Examples |
|---|---|---|
| `PUBLIC` | Local, any cloud | "What's the weather?", general knowledge questions |
| `INTERNAL` | Local, cloud with data-processing agreement (DPA) | Work documents, calendar management |
| `SENSITIVE` | Local only; cloud only with explicit per-turn consent | Source code, credentials-adjacent, personal health |
| `SECRET` | Local only; never cloud | API keys, passwords, private keys, financial records |

### Auto-Classification Rules

```yaml
privacy_rules:
  # File content patterns → SECRET
  - match: "content contains regex:(API_KEY|SECRET|PASSWORD|PRIVATE KEY|BEGIN RSA)"
    classify: SECRET
    
  # Source code files → SENSITIVE by default
  - match: "task references files matching *.py|*.ts|*.go|*.rs|*.java"
    classify: SENSITIVE
    
  # General voice chat → PUBLIC
  - match: "task_type == VOICE_CHAT and no file references"
    classify: PUBLIC
    
  # Default
  - match: "*"
    classify: INTERNAL
```

Users can override upward (mark PUBLIC as SENSITIVE) but not downward (cannot mark SECRET as PUBLIC).

## Fallback Rules

### Rule 1: Cloud Timeout → Local

```
IF cloud_backend.latency > latency_slo OR cloud_backend.error:
  LOG "Cloud unavailable: {reason}. Falling back to local."
  NOTIFY user: "⚡ Switched to local model"
  ROUTE to local_backend
  SET session.fallback_active = true
```

### Rule 2: Local OOM/Overloaded → Cloud (if permitted)

```
IF local_backend.error == OOM OR local_backend.queue_depth > 3:
  IF privacy_class IN (PUBLIC, INTERNAL) AND mode != LOCAL_ONLY:
    LOG "Local overloaded. Routing to cloud."
    NOTIFY user: "☁️ Using cloud — local is busy"
    ROUTE to cloud_backend
  ELSE:
    QUEUE request (wait for local capacity)
    NOTIFY user: "⏳ Waiting for local capacity (privacy restrictions prevent cloud use)"
```

### Rule 3: Never Leak Local-Only Content

```
IF session.privacy_class IN (SENSITIVE, SECRET):
  BLOCK all cloud backends
  IF cloud_backend selected by any path:
    ABORT request
    LOG SECURITY "Attempted cloud routing of {privacy_class} data — blocked"
    NOTIFY user: "🔒 Blocked: this content cannot be sent to cloud"
```

### Rule 4: Reconnection Behavior

```
IF connectivity_state transitions OFFLINE → ONLINE:
  DO NOT automatically re-send any buffered local-only turns to cloud
  NOTIFY user: "Internet restored. Cloud backends available."
  IF mode was AUTO_FAILOVER before disconnect:
    RESTORE mode to AUTO_FAILOVER
    # Next NEW turn may use cloud; historical turns stay local
```

## Data Residency & Redaction

### What Can Leave the Device

| Data Type | Can Send to Cloud? | Condition |
|---|---|---|
| Voice audio (raw) | Yes | If using cloud STT; privacy_class ≤ INTERNAL |
| Transcribed text | Yes | If using cloud LLM; privacy_class ≤ INTERNAL |
| File contents | No (default) | Only if user explicitly attaches + privacy_class ≤ INTERNAL |
| Tool outputs | No (default) | Only summary/excerpt if user opts in |
| API keys / secrets | **Never** | Hard block, no override |
| Conversation history | Local only | Synced between devices via encrypted local sync, never to cloud |

### Session Labeling

Every session carries metadata:

```json
{
  "session_id": "uuid-v4",
  "created_at": "2026-05-06T10:00:00Z",
  "device_origin": "android-phone",
  "mode": "AUTO_FAILOVER",
  "privacy_class": "INTERNAL",
  "backends_used": ["local-ollama", "cloud-anthropic"],
  "turns": [
    {
      "turn_id": 1,
      "backend": "local-ollama",
      "model": "llama3-8b-q4_K_M",
      "latency_ms": 2100,
      "privacy_class": "INTERNAL"
    },
    {
      "turn_id": 2,
      "backend": "cloud-anthropic",
      "model": "claude-sonnet-4-6",
      "latency_ms": 890,
      "privacy_class": "PUBLIC"
    }
  ]
}
```

### Redaction Before Cloud

When routing to cloud, a redaction pass runs:

```
REDACT patterns:
  - IP addresses (internal RFC1918 ranges)
  - File paths containing username directories
  - Environment variable values
  - Anything matching SECRET classification regex
  
REPLACE with: [REDACTED:type]
LOG: redaction report (what was stripped, not the content)
```

## Auth & Key Management

### Cloud API Keys

```
Storage: OS keychain (Windows Credential Manager / macOS Keychain)
  - NEVER in plaintext config files
  - NEVER in environment variables (loaded at runtime from keychain)
  - NEVER synced between devices (each device has its own key copy)

Rotation:
  - Alert after 90 days
  - Support multiple keys per provider (for rotation overlap)
  
Access:
  - Only the orchestrator process reads keys
  - Keys are held in memory only while cloud mode is active
  - In CLOUD_DISABLED mode: keys are NOT loaded into process memory
```

### Local Model Files

```
Storage: Local filesystem, standard Ollama/model directories
  - No authentication needed (local only)
  - Integrity: SHA256 checksums verified on first load
  - Models are NOT synced to cloud
```

### Inter-Device Auth (LAN)

```
Transport: mTLS over LAN
  - Self-signed CA generated at setup
  - Each device gets a client certificate
  - Certificates pinned (no external CA dependency)
  
NATS auth:
  - NKey-based authentication
  - Separate credentials per device
  - Revocable without regenerating CA
```

## Observability

### Per-Turn Audit Log

Every inference turn produces an audit entry:

```json
{
  "timestamp": "2026-05-06T10:05:23Z",
  "turn_id": "uuid",
  "session_id": "uuid",
  "backend_type": "local",
  "backend_id": "ollama-windows",
  "model": "llama3-8b-q4_K_M",
  "routing_reason": "privacy_class=SENSITIVE; mode=AUTO_FAILOVER → forced local",
  "latency_ms": 2100,
  "tokens_in": 342,
  "tokens_out": 156,
  "fallback_triggered": false,
  "tools_invoked": ["read_file"],
  "tools_confirmed": true,
  "privacy_class": "SENSITIVE",
  "cost_usd": 0.00,
  "error": null
}
```

### What Is NOT Logged

- Prompt content (unless user enables debug logging)
- API keys or auth tokens
- Raw audio
- File contents accessed by tools

### Dashboard Indicators (UI)

The client UI shows at all times:

```
┌─────────────────────────────┐
│  🟢 Local (llama3-8b)      │  ← current backend
│  Mode: AUTO_FAILOVER       │  ← current mode
│  Internet: ✓ Online        │  ← connectivity
│  Privacy: INTERNAL         │  ← session privacy class
│  Cost today: $0.12         │  ← cloud spend
└─────────────────────────────┘
```
