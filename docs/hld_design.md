# High-Level Design (HLD): Local Voice AI

## 1. Document Purpose

This document explains how **local-voice-ai** works end-to-end: process supervision, LiveKit WebRTC signaling, the voice agent pipeline (STT → LLM → TTS), and the Next.js frontend. It is intended for developers onboarding to the repo or planning extensions (cloud swap-ins, custom agents, new providers).

---

## 2. Executive Summary

**Local Voice AI** is a self-contained, privacy-oriented voice assistant that runs entirely in one Docker container (or bare-metal via `python -m local_voice_ai serve`). A single Python **supervisor** process orchestrates:

| Layer | Technology | Role |
|-------|------------|------|
| Signaling & media | **LiveKit Server** | WebRTC rooms, participant tracks, agent dispatch |
| Orchestration | **LiveKit Agents** worker | Real-time voice loop: VAD, turn detection, STT/LLM/TTS |
| Speech-to-text | Nemotron or Whisper | OpenAI-compatible HTTP API on loopback |
| LLM | llama.cpp (`llama-server`) | OpenAI-compatible chat completions |
| Text-to-speech | Kokoro | OpenAI-compatible `/v1/audio/speech` |
| Web UI | Next.js (static export) | Browser client via `@livekit/components-react` |
| Token & status API | FastAPI (in supervisor) | JWT minting, startup progress, static file serving |

All inference services communicate over **`127.0.0.1`** inside the container. Only four ports are exposed externally: **8080** (web), **7880/7881/7882** (LiveKit WebRTC, when managed locally).

---

## 3. System Context

```mermaid
C4Context
    title System Context — Local Voice AI

    Person(user, "User", "Speaks via browser microphone")
    System(lva, "Local Voice AI Container", "Supervisor + LiveKit + STT + LLM + TTS + Agent + Web UI")

    Rel(user, lva, "HTTPS/WSS + WebRTC", "8080, 7880-7882")

    System_Ext(lkcloud, "LiveKit Cloud", "Optional external signaling")
    System_Ext(openai, "OpenAI / Remote APIs", "Optional external LLM/STT/TTS")

    Rel(lva, lkcloud, "WSS", "if LIVEKIT_URL is external")
    Rel(lva, openai, "HTTPS", "if base URLs are external")
```

Each backend service can be **replaced by a remote endpoint** via environment variables. When a base URL is non-loopback, the supervisor **skips spawning** that local child (`manage_*` flags auto-derived from URL).

---

## 4. Logical Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser (Frontend)"]
        UI[Next.js UI]
        LKC[livekit-client SDK]
        UI --> LKC
    end

    subgraph Supervisor["Python Supervisor Process"]
        API[FastAPI :8080]
        SUP[Supervisor]
        API --- SUP
    end

    subgraph Children["Managed Child Processes"]
        LKS[livekit-server :7880]
        LLM[llama-server :11434]
        STT[Nemotron/Whisper :8000]
        TTS[Kokoro :8880]
        AGT[Agent Worker]
    end

    Browser -->|"GET /*, /api/status"| API
    Browser -->|"POST /api/connection-details"| API
    Browser <-->|"WebRTC media + data"| LKS

    SUP --> LKS
    SUP --> LLM
    SUP --> STT
    SUP --> TTS
    SUP --> AGT

    AGT <-->|"WSS signaling"| LKS
    AGT --> STT
    AGT --> LLM
    AGT --> TTS
    AGT <-->|"WebRTC audio tracks"| LKS
```

### 4.1 Single-Process Supervisor Pattern

Entry point: `python -m local_voice_ai serve` (`local_voice_ai/__main__.py`).

The supervisor (`local_voice_ai/supervisor.py`):

1. Spawns all `ChildSpec` processes in parallel.
2. Prefixes child stdout/stderr into the parent log.
3. Polls each child's `ready_url` until HTTP success (or marks ready immediately if none).
4. Restarts crashed children with linear backoff (max 5 restarts).
5. Propagates **SIGTERM/SIGINT** for coordinated shutdown.

**Startup order nuance:** FastAPI starts **before** children finish loading models so the frontend can poll `/api/status` during long first-boot downloads.

---

## 5. Component Deep Dive

### 5.1 LiveKit Server (`livekit-server`)

**What LiveKit is:** An open-source **Selective Forwarding Unit (SFU)** and signaling server. It does not process AI — it routes real-time audio/video/data between participants (browser user + agent worker) over **WebRTC**.

**In this project:**

| Port | Protocol | Purpose |
|------|----------|---------|
| 7880 | WebSocket (HTTP upgrade) | Signaling: join room, publish/subscribe tracks |
| 7881 | TCP | WebRTC ICE/TCP fallback |
| 7882 | UDP | WebRTC media (preferred) |

Spawned with `--dev` mode and pinned ICE via `--node-ip` (default `127.0.0.1`) so browsers on the Docker host can complete media negotiation.

**Skipped when:** `LIVEKIT_URL` points to LiveKit Cloud (`wss://*.livekit.cloud`) — `manage_livekit=false`.

**Key concepts:**

- **Room** — isolated session; a new random room name is minted per call.
- **Participant** — browser user or agent worker, each with identity + JWT grants.
- **Track** — microphone audio published by user; agent publishes TTS audio back.
- **Agent dispatch** — JWT can include `RoomConfiguration.agents[]` so LiveKit assigns a registered agent worker to the room.

### 5.2 LiveKit Agents Worker (`local_voice_ai/agent.py`)

**What LiveKit Agents is:** A Python framework that runs an **agent worker** connected to LiveKit. When a room needs an agent, LiveKit dispatches a **job**; the worker creates an `AgentSession` that wires STT, LLM, TTS, VAD, and turn detection into a conversational loop.

**Worker lifecycle:**

```mermaid
sequenceDiagram
    participant LK as LiveKit Server
    participant AW as Agent Worker
    participant S as AgentSession

    AW->>LK: Register worker (connect on startup)
    Note over LK: User joins room via JWT with agent dispatch
    LK->>AW: Dispatch job (new room)
    AW->>S: Create AgentSession(STT, LLM, TTS, VAD, turn_detector)
    AW->>S: session.start(Assistant, room)
    AW->>LK: ctx.connect() — join room as agent participant
    S->>S: Listen → transcribe → LLM → synthesize → publish audio
```

**Plugins used:**

| Plugin | Backend | Config |
|--------|---------|--------|
| `openai.STT` | Nemotron or Whisper server | `STT_BASE_URL`, `STT_MODEL` |
| `openai.LLM` | llama-server | `LLAMA_BASE_URL`, `LLAMA_MODEL` |
| `openai.TTS` | Kokoro (`model="tts-1"` selects wire protocol) | `TTS_BASE_URL`, `TTS_VOICE` |
| `silero.VAD` | Preloaded in `prewarm()` | On-device |
| `MultilingualModel` | Turn detector | End-of-utterance detection |

**Assistant agent:** `Assistant` class with system instructions + optional `@function_tool` (e.g. `multiply_numbers`).

**Preemptive generation:** `preemptive_generation=True` — LLM starts generating before the user fully finishes speaking (lower latency).

**Wake word mode (`WAKE_WORD=1`):**

1. Agent joins with `session.input.set_audio_enabled(False)` (deaf).
2. Listens to user's mic via `rtc.AudioStream` + ONNX `WakeWordModel` ("hey livekit").
3. On detection, enables input and sends a greeting via `session.generate_reply()`.

### 5.3 Inference Services (Loopback HTTP)

All expose **OpenAI-compatible** APIs so LiveKit's `openai.*` plugins work without custom adapters.

#### STT — Nemotron (default) or Whisper

- **Nemotron:** `local_voice_ai/services/nemotron/server.py` — NVIDIA streaming ASR via NeMo, port **8000**.
- **Whisper:** `local_voice_ai/services/whisper/server.py` — faster-whisper, same port.
- Selected by `STT_PROVIDER=nemotron|whisper`.

#### LLM — llama.cpp

- Binary: `llama-server` on **11434**.
- Default model: Gemma 4 E2B (QAT 4-bit GGUF from Hugging Face).
- `--reasoning off` — reasoning tokens would add dead air before TTS.
- GPU: `LLAMA_N_GPU_LAYERS` (999 = full offload in GPU compose overlay).

#### TTS — Kokoro

- `local_voice_ai/services/kokoro/server.py` on **8880**.
- `POST /v1/audio/speech` returns raw audio bytes.
- Default voice: `af_nova`.

### 5.4 FastAPI Web Layer (`local_voice_ai/api.py`)

Runs **in-process** inside the supervisor (not a separate child).

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/connection-details` | POST | Mint LiveKit JWT + room metadata |
| `/api/status` | GET | Per-child readiness for startup splash |
| `/healthz` | GET | Docker healthcheck |
| `/*` | GET | Static Next.js export (when `FRONTEND_DIR` set) |

**Token minting flow:**

1. Generate random `room_name` and `participant_identity`.
2. Build `AccessToken` with `VideoGrants` (join, publish, subscribe).
3. Optionally attach `RoomConfiguration` with `agent_name` for dispatch.
4. Return `{ serverUrl, roomName, participantToken, participantName }`.

### 5.5 Frontend (Next.js)

Static export served by FastAPI in production; `pnpm dev` for local UI development.

**Key files:**

| File | Role |
|------|------|
| `components/app/app.tsx` | `useSession` + `SessionProvider` from LiveKit React |
| `components/app/view-controller.tsx` | Welcome ↔ Session view switch |
| `hooks/useStackStatus.ts` | Polls `/api/status` until stack ready |
| `components/app/session-view.tsx` | In-call UI: transcript, control bar, tile layout |

**Connection flow in browser:**

1. User opens `http://localhost:8080`.
2. `useStackStatus` polls until all children report `ready`.
3. User clicks **Start call** → `session.start()`.
4. `TokenSource.endpoint('/api/connection-details')` fetches JWT.
5. `livekit-client` connects to LiveKit, publishes mic, subscribes to agent audio.
6. `RoomAudioRenderer` plays agent TTS; `StartAudio` handles browser autoplay policy.

---

## 6. End-to-End Voice Conversation Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User Browser
    participant API as FastAPI
    participant LK as LiveKit Server
    participant AG as Agent Worker
    participant STT as STT Server
    participant LLM as llama-server
    participant TTS as Kokoro

    U->>API: POST /api/connection-details
    API-->>U: JWT + roomName + serverUrl
    U->>LK: WebRTC connect (signaling + media)
    LK->>AG: Dispatch agent job for room
    AG->>LK: Agent joins room
    AG->>U: Initial greeting (TTS audio track)

    loop Conversation turn
        U->>LK: Publish microphone audio
        LK->>AG: Forward user audio track
        AG->>AG: VAD + turn detection
        AG->>STT: Audio → transcript (streaming)
        STT-->>AG: Text
        AG->>LLM: Chat completion (with history)
        LLM-->>AG: Response text
        AG->>TTS: POST /v1/audio/speech
        TTS-->>AG: Audio bytes
        AG->>LK: Publish agent audio track
        LK->>U: Play TTS in browser
    end
```

**Latency optimizations:**

- Streaming STT (Nemotron streaming model).
- Preemptive LLM generation before turn ends.
- Local loopback HTTP (no network hop for inference).
- Silero VAD filters silence before STT.

---

## 7. Startup & Shutdown Lifecycle

```mermaid
stateDiagram-v2
    [*] --> WebServerStart: python -m local_voice_ai serve
    WebServerStart --> SpawnChildren: FastAPI listening on :8080
    SpawnChildren --> PollReady: livekit, llama, stt, tts, agent
    PollReady --> Ready: All readiness probes pass
    PollReady --> PollReady: Frontend polls /api/status
    Ready --> Running: Banner "local-voice-ai is ready"
    Running --> Shutdown: SIGTERM / SIGINT / child fatal
    Shutdown --> [*]: Terminate children, stop FastAPI
```

**Readiness probes:**

| Child | Probe |
|-------|-------|
| livekit | None (assumed ready after spawn; 30s timeout) |
| llama | `GET /v1/models` (up to 900s for first download) |
| nemotron/whisper | `GET /health` |
| kokoro | `GET /v1/models` |
| agent | None (registers with LiveKit asynchronously) |

---

## 8. Deployment Topologies

### 8.1 All-Local (Default Docker)

Everything managed by supervisor; models cached in `/models` volume.

### 8.2 Hybrid / Cloud Swap-In

| Goal | Environment |
|------|-------------|
| LiveKit Cloud | `LIVEKIT_URL=wss://…`, cloud API key/secret |
| OpenAI LLM | `LLAMA_BASE_URL=https://api.openai.com/v1`, `LLAMA_API_KEY=sk-…` |
| Remote STT/TTS | `STT_BASE_URL=…`, `TTS_BASE_URL=…` |

When URL is non-loopback → `manage_*=false` → child not spawned.

### 8.3 GPU (NVIDIA)

`docker-compose.gpu.yml` overlay: CUDA llama.cpp image, CUDA PyTorch, `LLAMA_N_GPU_LAYERS=999`.

### 8.4 Apple Silicon Bare-Metal

Docker on macOS has no Metal; run `python -m local_voice_ai serve` natively for MPS/GPU llama.cpp.

---

## 9. Configuration Model

Central config: `Config.from_env()` in `local_voice_ai/config.py`.

**Auto-managed detection:** `_is_loopback(url)` — if `LIVEKIT_URL`, `LLAMA_BASE_URL`, etc. point off-machine, local subprocess is skipped unless `MANAGE_*` overrides.

**Agent env passthrough:** `cfg.agent_env()` injects STT/LLM/TTS URLs into the agent child.

---

## 10. Network & Port Matrix

| Service | Bind | Exposed | Protocol |
|---------|------|---------|----------|
| FastAPI | 0.0.0.0:8080 | Yes | HTTP |
| livekit-server | 0.0.0.0:7880 | Yes | WebSocket |
| WebRTC TCP | 7881 | Yes | TCP |
| WebRTC UDP | 7882 | Yes | UDP |
| llama-server | 127.0.0.1:11434 | No | HTTP |
| STT | 127.0.0.1:8000 | No | HTTP |
| Kokoro | 127.0.0.1:8880 | No | HTTP |

Inference ports are **not** published — only the agent worker (inside the container) calls them.

---

## 11. Project Structure Map

```
local-voice-ai/
├── local_voice_ai/
│   ├── __main__.py      # serve | download-models | console
│   ├── supervisor.py    # Child process lifecycle
│   ├── config.py        # Env-driven configuration
│   ├── api.py           # Token minting + static frontend
│   ├── agent.py         # LiveKit Agents worker
│   ├── wakeword.py      # Optional "hey livekit" gate
│   └── services/
│       ├── nemotron/server.py
│       ├── whisper/server.py
│       └── kokoro/server.py
├── frontend/            # Next.js → static export
├── docker-compose.yml
├── Dockerfile
└── tests/
```

---

## 12. Extension Points

1. **Custom tools** — Add `@function_tool` methods on `Assistant` in `agent.py`.
2. **Different LLM** — Change `LLAMA_HF_REPO` or point `LLAMA_BASE_URL` at any OpenAI-compatible API.
3. **Different voices** — `TTS_VOICE` (Kokoro voice id).
4. **Wake word** — `WAKE_WORD=1`, tune `WAKE_WORD_THRESHOLD`.
5. **Agent name dispatch** — Set `agentName` in frontend `app-config.ts` for named worker routing.
6. **Console mode** — `python -m local_voice_ai console` for terminal testing without browser.

---

## 13. Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Single supervisor, multiple children | One container, one `docker compose up`, predictable lifecycle |
| OpenAI-compatible HTTP for STT/LLM/TTS | Reuse LiveKit `openai.*` plugins; easy cloud swap |
| FastAPI before children ready | UX: startup splash with download progress |
| Loopback-only inference | Security: models not exposed outside container |
| Static Next.js export | Single port 8080 serves UI + API in production |
| Agent as separate child | LiveKit Agents CLI expects its own process; isolates crashes |
| `--reasoning off` on llama | Voice UX requires immediate speakable tokens |

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **SFU** | Selective Forwarding Unit — forwards media streams without mixing |
| **WebRTC** | Browser real-time protocol for audio/video |
| **ICE** | Interactive Connectivity Establishment — NAT traversal for WebRTC |
| **VAD** | Voice Activity Detection — detects speech vs silence |
| **Turn detection** | Detects when the user finished speaking |
| **Agent dispatch** | LiveKit assigns a registered agent worker to a room |
| **JWT grant** | Token permissions (join room, publish, subscribe) |
