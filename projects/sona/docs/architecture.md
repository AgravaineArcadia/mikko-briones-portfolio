[← Back to Sona](../README.md)

# Sona Architecture

## 1. Module map

| Module | Responsibility | Notes |
|---|---|---|
| `app/sona_controller` | Main orchestration and lifecycle: receives a message, consults NLM, Router, CIS, Memory and Awareness, builds request evidence, calls Core, persists the response | Frozen foundation |
| `app/sona_feature_controller` | Lifecycle and presentation of newer features (camera, screen help, proactive mode, personality/emotion, notifications) | Where new features attach |
| `sona_core` | Prompt assembly and LLM generation; identity prompt | Frozen |
| `natural_language` | Deterministic interpretation of user intent into immutable result objects; takes a caller-supplied capability snapshot and never probes the machine | No side effects |
| `app/sona_router` | Decides whether a request can be served by a local capability (e.g. filesystem) without the AI pipeline | |
| `contextual_intelligence` (CIS) | Collects awareness, conversation, memory and temporal context; interprets activity; synthesises the situation; prioritises what goes into the prompt | |
| `awareness` | Observation only: system status, hardware, processes, filesystem, session/power, foreground application, browser, web search, screen, camera | Never modifies the system |
| `memory` | Persistent memory, automatic memory, structured commands, archives, historical retrieval, backups | Independent of Core to avoid circular imports |
| `conversation` | Conversation storage, restoration, active-context builder, summaries | |
| `reasoning` | Detects decision/reasoning requests and builds mode-specific prompts | |
| `personality` | Presentation-only personality, transient emotion state, expression policy | Fail-soft, after persistence |
| `capabilities` | Capability registry: live, provider-backed answer to "what can Sona do now?" | |
| `proactive` | Observe → interpret → decide loop and situation rules | Off by default |
| `delivery` | Single entry point for reaching the user: re-validation, interruption policy, channel planning, feed and speech channels | |
| `agency` | Task ledger, authorization grants, environment contracts, consent for observation | Foundation |
| `communication` | Accounts, credential vault, OAuth, ID-token verification, email enrollment | In progress |
| `voice` | Microphone capture, transcription, speech output | |
| `notifications` | PySide6 desktop notifications | |
| `web` | Flask server, request guard, desktop host/launcher; browser UI and Mini Sona | Adapter only – no intelligence |
| `sona_desktopapp` (C#) | WPF + WebView2 desktop host: starts, monitors and stops the Python backend, displays the UI | ≈ 1,800 lines of C# |
| `machine_learning` | Passive, validated learning-evidence collection | No learning yet |
| `developer_module` | Terminal interface to the real pipeline for debugging | |

## 2. Request flow

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web UI
    participant C as SonaController
    participant N as NLM
    participant R as Router
    participant X as CIS / Awareness / Memory
    participant K as Core (LLM)
    participant F as SonaFeatureController
    U->>W: message
    W->>C: process(message)
    C->>N: interpret (deterministic)
    alt local capability (e.g. file lookup)
        C->>R: route
        R->>X: read-only observation
        R-->>C: result + execution receipt
    else needs generation
        C->>X: gather context the request needs
        C->>K: prompt with context + capability truth
        K-->>C: response
    end
    C->>C: normalise and persist response
    C->>F: present_response()
    F->>F: personality / expression (fail-soft)
    F-->>W: display text (+ optional TTS)
```

## 3. Camera / vision subsystem

```mermaid
flowchart LR
    subgraph Backend process
        SVC[Visual awareness service] <--> SUP[Vision supervisor]
        SM[Camera state machine] --> SUP
        ID[(In-memory identity store)]
    end
    subgraph Worker process
        SRC[USB camera source] --> Q[Quality / enhancement]
        Q --> DET[NanoDet objects] --> TRK[Tracker]
        Q --> FD[YuNet face detection] --> FF[SFace features] --> MATCH[Identity matching<br/>threshold + margin + temporal confirmation]
        TRK --> EV[Visual events / scene]
        MATCH --> EV
    end
    SUP <-->|"validated JSON over pipe<br/>heartbeats"| EV
    ID -->|templates| MATCH
```

- Supervisor: heartbeat timeout → kill; unexpected exit → restart after 1 s / 2 s / 4 s if the state machine agrees; restart limit reported; explicit stop sends a stop command, then kills if needed.
- Model files are verified by SHA-256 before loading; a missing or altered model disables only identity, not the rest of vision.
- Face templates never leave the backend except to the worker; nothing is written to disk.

## 4. Proactive pipeline

```mermaid
flowchart LR
    OBS[Observations<br/>session, system, screen, camera] --> INT[Interpret situations]
    INT --> DEC[Decision engine<br/>confidence, situation rules]
    DEC --> DC[Delivery coordinator]
    DC --> REV{"Still true?<br/>evidence fresh?"}
    REV -- no --> DROP[Withdraw]
    REV -- yes --> POL{"Interruption policy<br/>30-min cooldown per kind,<br/>max 3 per hour, 1 spoken,<br/>focus / quiet / formal holds"}
    POL -- defer --> DC
    POL -- allow --> CH[Feed channel / speech channel]
```

Every proactive source goes through the same coordinator; none decides on its own when to interrupt. The master Proactive Mode switch is off by default and each sub-feature needs its own preference and permission.

## 5. Privacy boundaries

| Boundary | Mechanism |
|---|---|
| Screen → cloud | Explicit request + consent, exclusion policy (browsers, password managers, Sona's own windows, user exclusions), local OCR screening, SHA-256-bound approval of the exact image bytes, foreground re-check |
| Screen → history | Screen evidence redacted from conversation history and learning evidence |
| Camera → anywhere | Face features stay in memory; identity is perception only, never authentication |
| Filesystem → prompt | Private paths sanitised from historical messages sent to the model |
| Tests → real data | Import-hook isolation; fails closed |

## 6. Development phases (from the project tracker)

| Phase | Status |
|---|---|
| 1. Foundation (core, memory, NLM, CIS, router, controllers, awareness, notifications, voice, web/desktop app, persistence, developer module, regression & security audit, backup/recovery) | Complete, frozen |
| 2. Personality & identity | In progress (presentation layer done; runtime identity deferred) |
| 3. Emotion & expression | State model and expression policy implemented; UI/voice expression pending |
| 4. Autonomous visual observation | Planned |
| 5. Continuous personal conversation architecture | Partly implemented (restoration, active context, history retrieval, summaries) |
| 6. Proactive behaviour | Pipeline implemented, conservative defaults |
| 7. Self-maintenance | Planned |
| 8. Final integration | Planned |

Later work items in the code base (camera awareness, screen privacy, capability truth, communication) carry their own stage labels; the table above reflects the tracker's phase grouping, which predates some of them.
