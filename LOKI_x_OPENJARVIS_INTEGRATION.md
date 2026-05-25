# Loki × OpenJarvis 2 — Integration Plan

**One internal AI system, built from two halves.**
Version 1.0 · May 24, 2026 · Status: Draft for build

---

## 1. Summary

You have two projects that are, in effect, two halves of the same product.

**Loki 2.0** is a *specification and a face*. It is a thorough PRD (`Loki_PRD_v1.md`)
describing a voice-first personal AI that controls your machine, plus React/HTML
prototypes of the interface — most importantly the particle "voice orb". What it
does **not** have is a working backend: there is no engine, no tool runtime, no
memory store. It is design intent.

**OpenJarvis 2** is a *working body and brain*. It is a large, real local-first AI
framework: LLM engines with cloud fallback, ~40 tools, ~25 connectors, a security
and approval layer, memory, a scheduler, an agent orchestrator, an MCP client and
server, and an OpenAI-compatible HTTP API. What it lacks is the polished,
voice-first, "talk to a glowing orb" experience the Loki PRD describes — its
current desktop surface is a plain text overlay.

So the integration is not a 50/50 code merge. It is a **composition**:

> **OpenJarvis 2 becomes the engine and body. Loki 2.0 provides the face
> (the voice bubble) and the product roadmap (the PRD). The Loki PRD is the
> spec; OpenJarvis 2 is ~80% of the implementation that already satisfies it.**

The combined system is referred to here as **Loki** (the product identity from the
governing PRD); "Jarvis" survives as the voice persona and the wake-word style.

---

## 2. Architecture of the merged system

```
┌──────────────────────────────────────────────────────────────┐
│  Loki Bubble  (loki-bubble/index.html)                        │
│  Particle orb · voice in/out · streaming response bubble      │
│  — the "face", from Loki 2.0                                  │
└───────────────┬──────────────────────────────────────────────┘
                │  HTTP — OpenAI-compatible
                │  /v1/chat/completions · /v1/models · /v1/speech
┌───────────────▼──────────────────────────────────────────────┐
│  OpenJarvis 2  server  (src/openjarvis/server)                │
│  routes.py · api_routes.py · approval_routes.py · ws_bridge   │
├──────────────────────────────────────────────────────────────┤
│  Orchestrator / agents   →  Tool registry (~40 tools)         │
│  engine/ (Ollama→cloud)  →  connectors/ (~25: gcal, gmail …)  │
│  memory + knowledge      →  security/ (policy, audit, taint)  │
│  scheduler · mcp · a2a   →  speech/ (Whisper STT, Kokoro TTS) │
│  — the "brain + body", from OpenJarvis 2                      │
└──────────────────────────────────────────────────────────────┘
```

The contract between the two halves is the HTTP API OpenJarvis 2 already serves
(default `127.0.0.1:8000`). The bubble never imports OpenJarvis Python — it is a
pure client. That keeps the merge clean: the face can be rebuilt, embedded in
Tauri, or replaced without touching the engine.

---

## 3. Loki PRD → OpenJarvis 2 capability map

Each row is a Loki PRD requirement matched to what OpenJarvis 2 already provides.
**Status:** ✅ exists · 🟡 partial / needs wiring · 🔴 gap to build.

### 3.1 Intelligence (PRD §6)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Local LLM, no API key (Ollama) | `engine/ollama.py` | ✅ |
| Optional cloud upgrade (Claude/GPT) | `engine/cloud.py`, `engine/litellm.py` | ✅ |
| 3-tier routing (Fast/Brain/Deep) | `engine/multi.py` + complexity analysis in `server/routes.py` | ✅ |
| Cost controls, daily/monthly limits | `server/cost_calculator.py`, `savings.py`, `/v1/budget` router | ✅ |
| Multi-agent decompose → execute → QA | `agents/orchestrator.py`, `manager.py`, `executor.py`, `research_loop.py` | ✅ |
| Static + dynamic system prompt | `prompt/`, `agents/prompt_loader.py` | 🟡 wire Loki persona |

### 3.2 Voice (PRD §5)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Speech-to-text (Whisper / Moonshine) | `speech/faster_whisper.py`, `openai_whisper.py`; `POST /v1/speech/transcribe` | ✅ |
| Neural TTS (Kokoro) | `speech/kokoro_tts.py`, `cartesia_tts.py` | 🟡 no HTTP route yet |
| Wake word ("Hey Loki") | — | 🔴 add OpenWakeWord |
| EN/VI bilingual voice | speech backends are locale-aware; bubble handles UI/lang switch | 🟡 |

### 3.3 Tools & actions (PRD §7)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Filesystem (read/write/move/search) | `tools/file_read.py`, `file_write.py`, `storage_tools.py` | ✅ |
| Shell with safety guards | `tools/shell_exec.py`, `security/subprocess_sandbox.py` | ✅ |
| Screenshot / screen OCR | `tools/image_tool.py` | 🟡 OCR path to confirm |
| Web search & fetch | `tools/web_search.py`, `http_request.py` | ✅ |
| Browser automation | `tools/browser.py`, `browser_axtree.py` | ✅ |
| Calendar (Google) | `connectors/gcalendar.py` | ✅ |
| Email (Gmail / Outlook) | `connectors/gmail.py`, `gmail_imap.py`, `outlook.py` | ✅ |
| Notes | `connectors/apple_notes.py`, `obsidian.py`, `notion.py` | ✅ |
| Weather | `connectors/weather.py` | ✅ |
| Memory tools | `tools/memory_manage.py`, `knowledge_search.py` | ✅ |
| Coding / delegate to CLI | `tools/code_interpreter.py`, `agents/claude_code.py` | ✅ |
| **Stripe (revenue, refunds)** | — | 🔴 gap — add connector or MCP server |

### 3.4 Risk tiers & security (PRD §7.2, §12)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Tiered permissions (T0–T4) | `security/capabilities.py`, `severity_policy.py`, `boundary.py` | 🟡 map to T0–T4 |
| Confirmation flow (T2/T3) | `tools/approval_store.py`, `server/approval_routes.py` | ✅ |
| Protected paths / blocked commands | `security/file_policy.py`, `subprocess_sandbox.py` | ✅ |
| Prompt-injection / third-party flag | `security/injection_scanner.py`, `taint.py` | ✅ |
| Audit trail | `security/audit.py` | ✅ |
| Credential storage | `connectors/oauth.py`, `core/credentials.py`, `security/credential_stripper.py` | ✅ |

### 3.5 Memory (PRD §8)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Conversation history + FTS | `tools/storage/`, session store | ✅ |
| Explicit facts / preferences | `tools/user_profile_manage.py`, `memory_manage.py` | ✅ |
| Semantic / vector retrieval | `connectors/embeddings.py`, `embedding_store.py`, `hybrid_search.py` | ✅ |
| Context enrichment per request | `inject_context` (called in `server/routes.py`) | ✅ |

### 3.6 Desktop, frontend, settings (PRD §9–11)

| PRD requirement | OpenJarvis 2 | Status |
|---|---|---|
| Tauri desktop shell | `frontend/src-tauri/` + new `loki` window | ✅ **done — Phase 1** |
| System tray · global hotkey | tray item + Ctrl+Alt+L wired in `lib.rs` | ✅ **done — Phase 1** |
| Voice orb UI | `loki-bubble/index.html` | ✅ **done** |
| Settings panel, theming, i18n | bubble has settings; Loki `loki-i18n.jsx` for full app | 🟡 |
| Proactive suggestions / scheduling | `scheduler/`, `agents/proactive_agent.py`, `morning_digest.py` | ✅ |

**Headline:** of the Loki PRD's surface area, roughly **80% already exists** in
OpenJarvis 2. The real work is *wiring and packaging*, not building an engine.

---

## 4. Gaps to close

Three of the four original gaps are now closed (Phases 1 and 2). What remains:

**1. Stripe.** The PRD wants revenue, charges, disputes and refunds; OpenJarvis 2
has no Stripe connector. Add one under `connectors/stripe.py` (read-only scope by
default; refunds gated at the T3 tier), or attach Stripe's MCP server through the
existing `mcp/` client. *Effort: medium.*

**2. Explicit T0–T4 risk tiers.** OpenJarvis 2 has the security primitives
(`security/capabilities.py`, `severity_policy.py`, approvals); they still need to
be mapped onto the PRD's named tiers and surfaced as confirm/undo cards in the
bubble. *Effort: medium.*

**Closed since v1.0 of this plan:**

- ~~Wake word~~ → `speech/wake_word.py` (openWakeWord, "Hey Jarvis") + the
  `/v1/wake/*` event channel — **Phase 2**.
- ~~TTS HTTP route~~ → `POST /v1/audio/speech` (Kokoro, in `server/audio_routes.py`)
  — **Phase 2**.
- ~~Desktop packaging~~ → the `loki` window, tray item and Ctrl+Alt+L global
  hotkey in `frontend/src-tauri/` — **Phase 1**.

Everything else in the PRD is a matter of connecting parts that already exist.

---

## 5. The merged system — what was built

`loki-bubble/index.html` is the face of the merge: the Loki PRD's "Voice View"
(the hero mode) as a standalone, dependency-free module talking to OpenJarvis 2.
A canvas particle orb (idle/listening/thinking/speaking/error in the PRD colour
tokens), voice in and out, a streaming response bubble — no chat box.

**Phase 1 — desktop integration** wired the bubble into the real Tauri shell at
`frontend/src-tauri/`: a transparent, always-on-top `loki` window, a
**Ctrl+Alt+L** global hotkey and a tray item to summon it, a capability file,
and a build step (`frontend/scripts/sync-loki-bubble.mjs`) that copies the
canonical bubble into the app. Because the Tauri WebView2 runtime has no
SpeechRecognition, the bubble also gained a server-STT path that records the mic
and posts to `/v1/speech/transcribe`.

**Phase 2 — voice pipeline to PRD grade** added `server/audio_routes.py`
(`POST /v1/audio/speech`, OpenAI-compatible, backed by local **Kokoro** — the
British-male `bm_george` "Jarvis" voice) and `speech/wake_word.py` (an
**openWakeWord** "Hey Jarvis" detector). The detector and the bubble are joined
by the `/v1/wake/*` event channel, so the wake word works even inside the
desktop app. The bubble uses the neural voice when available and falls back to
browser speech otherwise.

Everything is **additive** — the existing `desktop/src-tauri/src/overlay.html`
and the OpenJarvis dashboard are untouched. See `loki-bubble/README.md` to run it.

---

## 6. Phased roadmap

The Loki PRD's own 20-week roadmap (§14) is sound; this re-sequences it for a
codebase that already has the engine.

**Phase 0 — Bubble + API. ✅ done.**
Voice bubble built; runs against `jarvis serve` (or `ollama serve`). Streaming,
voice in, voice out verified end to end.

**Phase 1 — Desktop shell. ✅ done.** The bubble is a `loki` window in
`frontend/src-tauri/`: transparent, always-on-top, summoned by a **Ctrl+Alt+L**
global hotkey and a tray item. A server-STT fallback keeps voice input working
inside WebView2. *(Remaining: a fully managed Python sidecar — the dashboard
already auto-boots the backend.)*

**Phase 2 — Voice pipeline to PRD grade. ✅ done.** `POST /v1/audio/speech`
(Kokoro neural voice) and an openWakeWord "Hey Jarvis" detector with the
`/v1/wake/*` event channel. The bubble uses server STT + neural TTS, with
browser speech as a fallback.

**Phase 3 — Make Loki act. ✅ done.** Added `POST /v1/loki/chat` — it runs the
tool-using orchestrator agent (the full tool registry: file write, shell, code
interpreter, web search, …) via the existing `AgentStreamBridge` and streams the
result. The bubble auto-detects this endpoint and uses it, so Loki now *does*
things instead of only describing them. *(Remaining for a later pass: mapping
`security/` policy onto the PRD's explicit T0–T4 tiers and surfacing T2/T3
approvals as confirm/undo cards in the bubble.)*

**Phase 4 — Integrations.** Confirm OAuth flows for Calendar/Gmail/Notes from the
bubble's settings; add the Stripe connector; wire proactive suggestions from
`scheduler/` into bubble notifications.

**Phase 5 — Polish.** EN/VI parity, onboarding, theming, cost dashboard, packaged
`.dmg`/installer, auto-update.

---

## 7. Configuration notes

The bubble defaults to `http://127.0.0.1:8000` — OpenJarvis 2's default server
host/port (`ServerConfig`, `core/config.py`). If you change the server port,
update it in the bubble's Settings panel.

For the bubble loaded from `file://` or a different origin, the OpenJarvis 2
server must allow CORS for `/v1/*`, or the bubble must be served from the same
origin. Running it via `python3 -m http.server` from `loki-bubble/` is the
simplest dev setup.

---

*Companion files: `Loki_PRD_v1.md` (the spec) · `loki-bubble/` (the face) ·
this document (the bridge).*
