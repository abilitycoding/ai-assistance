# 08 — Backend Abstractions

## LLM Router

The LLM Router is the single entry point for all language model requests. It consults the Routing Policy Engine and dispatches to the appropriate backend.

### Interface

```python
from dataclasses import dataclass
from enum import Enum
from typing import AsyncIterator, Protocol


class BackendType(Enum):
    LOCAL_OLLAMA = "local-ollama"
    CLOUD_ANTHROPIC = "cloud-anthropic"
    CLOUD_OPENAI = "cloud-openai"
    CLOUD_GOOGLE = "cloud-google"


@dataclass
class ModelInfo:
    backend: BackendType
    model_id: str            # e.g. "llama3.1:8b-instruct-q4_K_M"
    context_window: int      # tokens
    supports_tools: bool
    supports_vision: bool
    cost_per_1k_input: float   # USD, 0.0 for local
    cost_per_1k_output: float


@dataclass
class Message:
    role: str       # "system" | "user" | "assistant" | "tool"
    content: str
    tool_call_id: str | None = None
    tool_calls: list[dict] | None = None


@dataclass
class GenerateChunk:
    text: str | None = None
    tool_call: dict | None = None        # partial tool call
    finish_reason: str | None = None     # "stop" | "tool_use"
    usage: dict | None = None            # {"input_tokens": N, "output_tokens": N}


class LlmBackend(Protocol):
    """Interface that every LLM backend must implement."""

    async def generate(
        self,
        messages: list[Message],
        tools: list[dict] | None = None,
        temperature: float = 0.7,
        max_tokens: int = 4096,
    ) -> AsyncIterator[GenerateChunk]: ...

    def model_info(self) -> ModelInfo: ...

    async def health(self) -> bool: ...


class LlmRouter:
    """Routes LLM requests to the appropriate backend based on policy."""

    def __init__(
        self,
        backends: dict[BackendType, LlmBackend],
        policy_engine: "RoutingPolicyEngine",
    ):
        self.backends = backends
        self.policy = policy_engine

    async def generate(
        self,
        messages: list[Message],
        tools: list[dict] | None = None,
        session: "Session" = None,
        **kwargs,
    ) -> AsyncIterator[GenerateChunk]:
        # 1. Evaluate routing decision
        decision = await self.policy.evaluate(
            task_type=session.task_type if session else "GENERAL",
            privacy_class=session.privacy_class if session else "INTERNAL",
            connectivity=await self._probe_connectivity(),
            user_mode=session.mode if session else "AUTO_FAILOVER",
        )

        # 2. Select backend
        backend = self.backends.get(decision.llm_backend)
        fallback_chain = [self.backends[b] for b in decision.fallback_chain]

        # 3. Attempt primary, fall back if needed
        try:
            async for chunk in backend.generate(messages, tools, **kwargs):
                yield chunk
        except (TimeoutError, ConnectionError, RuntimeError) as e:
            # Log fallback event
            for fb in fallback_chain:
                if await fb.health():
                    async for chunk in fb.generate(messages, tools, **kwargs):
                        yield chunk
                    return
            raise RuntimeError("All backends unavailable") from e
```

### Policy Table: LLM Routing

```
┌─────────────┬──────────────┬────────────┬────────────────────────────┐
│ Mode        │ Privacy      │ Internet   │ LLM Backend                │
├─────────────┼──────────────┼────────────┼────────────────────────────┤
│ LOCAL_ONLY  │ any          │ any        │ local-ollama               │
│ CLOUD_DIS.  │ any          │ any        │ local-ollama               │
│             │              │            │                            │
│ AUTO_FAIL.  │ SECRET       │ any        │ local-ollama               │
│ AUTO_FAIL.  │ SENSITIVE    │ any        │ local-ollama               │
│ AUTO_FAIL.  │ INTERNAL     │ ONLINE     │ cloud-anthropic            │
│             │              │            │   fallback: local-ollama   │
│ AUTO_FAIL.  │ INTERNAL     │ OFFLINE    │ local-ollama               │
│ AUTO_FAIL.  │ PUBLIC       │ ONLINE     │ cloud-anthropic            │
│             │              │            │   fallback: local-ollama   │
│ AUTO_FAIL.  │ PUBLIC       │ OFFLINE    │ local-ollama               │
│             │              │            │                            │
│ CLOUD_PREF  │ SECRET       │ any        │ local-ollama (hard block)  │
│ CLOUD_PREF  │ SENSITIVE    │ any        │ local-ollama (hard block)  │
│ CLOUD_PREF  │ INTERNAL     │ ONLINE     │ cloud-anthropic            │
│ CLOUD_PREF  │ INTERNAL     │ OFFLINE    │ local-ollama               │
│ CLOUD_PREF  │ PUBLIC       │ ONLINE     │ cloud-anthropic            │
│ CLOUD_PREF  │ PUBLIC       │ OFFLINE    │ local-ollama               │
└─────────────┴──────────────┴────────────┴────────────────────────────┘

Cloud provider selection (when cloud is chosen):
  - budget_remaining > 50%  → claude-sonnet-4-6 (best quality)
  - budget_remaining > 20%  → claude-haiku-4-5 (cost-efficient)
  - budget_remaining ≤ 20%  → local-ollama (preserve budget)
  - task_type == CODE_ASSIST → cloud: claude-sonnet-4-6 (if allowed)
  - task_type == VOICE_CHAT  → cloud: claude-haiku-4-5 (speed priority)
```

---

## Voice Router

The Voice Router handles both STT and TTS, applying the same routing policy pattern.

### Interface

```python
@dataclass
class TranscriptChunk:
    text: str
    is_final: bool
    confidence: float
    language: str | None = None


@dataclass
class AudioSegment:
    data: bytes          # PCM or Opus-encoded audio
    sample_rate: int     # e.g. 16000
    channels: int        # 1 (mono)
    format: str          # "pcm_s16le" | "opus"


class SttBackend(Protocol):
    """Speech-to-text backend interface."""

    async def transcribe(
        self, audio: AsyncIterator[AudioSegment]
    ) -> AsyncIterator[TranscriptChunk]: ...

    async def health(self) -> bool: ...

    def supported_languages(self) -> list[str]: ...


class TtsBackend(Protocol):
    """Text-to-speech backend interface."""

    async def synthesize(
        self, text: str, voice_id: str = "default"
    ) -> AsyncIterator[AudioSegment]: ...

    async def health(self) -> bool: ...

    def available_voices(self) -> list[dict]: ...


class VoiceRouter:
    """Routes STT/TTS requests based on policy."""

    def __init__(
        self,
        stt_backends: dict[BackendType, SttBackend],
        tts_backends: dict[BackendType, TtsBackend],
        policy_engine: "RoutingPolicyEngine",
    ):
        self.stt_backends = stt_backends
        self.tts_backends = tts_backends
        self.policy = policy_engine

    async def transcribe(
        self,
        audio: AsyncIterator[AudioSegment],
        session: "Session",
    ) -> AsyncIterator[TranscriptChunk]:
        decision = await self.policy.evaluate(
            task_type="VOICE_STT",
            privacy_class=session.privacy_class,
            connectivity=await self._probe_connectivity(),
            user_mode=session.mode,
        )
        backend = self.stt_backends[decision.stt_backend]
        async for chunk in backend.transcribe(audio):
            yield chunk

    async def synthesize(
        self,
        text: str,
        session: "Session",
        voice_id: str = "default",
    ) -> AsyncIterator[AudioSegment]:
        decision = await self.policy.evaluate(
            task_type="VOICE_TTS",
            privacy_class=session.privacy_class,
            connectivity=await self._probe_connectivity(),
            user_mode=session.mode,
        )
        backend = self.tts_backends[decision.tts_backend]
        async for segment in backend.synthesize(text, voice_id):
            yield segment
```

### Policy Table: Voice Routing

```
┌─────────────┬──────────────┬────────────┬─────────────────┬─────────────────┐
│ Mode        │ Privacy      │ Internet   │ STT Backend     │ TTS Backend     │
├─────────────┼──────────────┼────────────┼─────────────────┼─────────────────┤
│ LOCAL_ONLY  │ any          │ any        │ whisper-local   │ piper-local     │
│ CLOUD_DIS.  │ any          │ any        │ whisper-local   │ piper-local     │
│             │              │            │                 │                 │
│ AUTO_FAIL.  │ SENSITIVE+   │ any        │ whisper-local   │ piper-local     │
│ AUTO_FAIL.  │ INTERNAL     │ ONLINE     │ deepgram-cloud  │ piper-local*    │
│ AUTO_FAIL.  │ INTERNAL     │ OFFLINE    │ whisper-local   │ piper-local     │
│ AUTO_FAIL.  │ PUBLIC       │ ONLINE     │ deepgram-cloud  │ piper-local*    │
│ AUTO_FAIL.  │ PUBLIC       │ OFFLINE    │ whisper-local   │ piper-local     │
│             │              │            │                 │                 │
│ CLOUD_PREF  │ SENSITIVE+   │ any        │ whisper-local   │ piper-local     │
│ CLOUD_PREF  │ ≤INTERNAL    │ ONLINE     │ deepgram-cloud  │ piper-local*    │
│ CLOUD_PREF  │ ≤INTERNAL    │ OFFLINE    │ whisper-local   │ piper-local     │
└─────────────┴──────────────┴────────────┴─────────────────┴─────────────────┘

* TTS defaults to piper-local even with cloud available because:
  1. Piper is fast enough (real-time on CPU)
  2. TTS doesn't carry sensitive input data (it speaks the response, not the user's query)
  3. Cloud TTS (ElevenLabs) is expensive
  4. Exception: if user explicitly enables cloud TTS for voice quality
```

---

## Routing Policy Engine

```python
@dataclass
class RoutingDecision:
    llm_backend: BackendType
    stt_backend: BackendType
    tts_backend: BackendType
    fallback_chain: list[BackendType]
    reason: str               # human-readable routing justification
    redaction_required: bool  # whether to run redaction before cloud send


@dataclass
class ConnectivityState:
    internet: str       # "ONLINE" | "DEGRADED" | "OFFLINE"
    lan: str            # "CONNECTED" | "DISCONNECTED"
    latency_ms: int     # last measured cloud API latency
    last_check: float   # timestamp


class RoutingPolicyEngine:
    """Evaluates routing policy based on all inputs."""

    def __init__(self, config: dict):
        self.mode: str = config.get("default_mode", "AUTO_FAILOVER")
        self.budget_remaining: float = config.get("monthly_budget", 20.0)
        self.latency_slo_ms: int = config.get("latency_slo_ms", 3000)

    async def evaluate(
        self,
        task_type: str,
        privacy_class: str,
        connectivity: ConnectivityState,
        user_mode: str | None = None,
    ) -> RoutingDecision:
        mode = user_mode or self.mode

        # Hard blocks first
        if mode in ("LOCAL_ONLY", "CLOUD_DISABLED"):
            return self._local_only_decision("mode is {mode}")

        if privacy_class in ("SECRET", "SENSITIVE"):
            return self._local_only_decision(
                f"privacy_class={privacy_class} blocks cloud"
            )

        if connectivity.internet == "OFFLINE":
            return self._local_only_decision("internet offline")

        if self.budget_remaining <= 0:
            return self._local_only_decision("budget exhausted")

        # Cloud is available and permitted
        return RoutingDecision(
            llm_backend=self._select_cloud_llm(task_type),
            stt_backend=BackendType.CLOUD_DEEPGRAM,
            tts_backend=BackendType.LOCAL_PIPER,  # default local
            fallback_chain=[BackendType.LOCAL_OLLAMA],
            reason=f"cloud available; mode={mode}; privacy={privacy_class}",
            redaction_required=True,
        )

    def _local_only_decision(self, reason: str) -> RoutingDecision:
        return RoutingDecision(
            llm_backend=BackendType.LOCAL_OLLAMA,
            stt_backend=BackendType.LOCAL_WHISPER,
            tts_backend=BackendType.LOCAL_PIPER,
            fallback_chain=[],
            reason=reason,
            redaction_required=False,
        )

    def _select_cloud_llm(self, task_type: str) -> BackendType:
        # Simple heuristic; extend as needed
        if self.budget_remaining > self.monthly_budget * 0.5:
            return BackendType.CLOUD_ANTHROPIC  # Sonnet quality
        return BackendType.CLOUD_ANTHROPIC  # Haiku for cost
```

---

## Example: Full Request Flow

```
User presses PTT → speaks "Refactor the auth module to use async" → releases PTT

1. Phone captures audio → Opus encode → NATS publish (locus.audio.in)

2. Hub receives audio → VoiceRouter.transcribe()
   Policy: task unknown yet, privacy=session default (INTERNAL), internet=ONLINE
   → STT: deepgram-cloud (fast, streaming)
   → Transcript: "Refactor the auth module to use async"

3. Hub classifies:
   - task_type: CODE_ASSIST (mentions "refactor", "module")
   - privacy_class: SENSITIVE (code-related)

4. Hub → LLMRouter.generate()
   Policy: privacy=SENSITIVE → LOCAL_ONLY forced
   → LLM: local-ollama (llama3.1:8b)
   
5. LLM returns: tool_call(read_file, path="src/auth.py")
   Safety level: READ_ONLY → execute immediately

6. LLM returns: tool_call(write_file, path="src/auth.py", content="...")
   Safety level: WRITE → confirmation required
   Hub → NATS (locus.control.confirm) → Phone
   Phone shows: "Write to src/auth.py? [Allow] [Deny]"
   User taps Allow → NATS → Hub → execute

7. LLM returns final response text
   Hub → VoiceRouter.synthesize()
   → TTS: piper-local (always local for TTS)
   
8. Audio → NATS (locus.audio.out) → Phone → playback

9. Audit log entry:
   {
     stt_backend: "cloud-deepgram",    ← audio was non-sensitive (voice, not code content)
     llm_backend: "local-ollama",      ← code task forced local
     tts_backend: "local-piper",
     tools: ["read_file", "write_file"],
     write_file_confirmed: true,
     privacy_class: "SENSITIVE",
     cost_usd: 0.003                   ← only STT had cloud cost
   }
```
