[← Back to portfolio](../../README.md)

# Sona – Personal AI Assistant

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-WPF%20%2F%20.NET-512BD4?logo=dotnet&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-backend-000000?logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-vision-5C3EE8?logo=opencv&logoColor=white)
![Status](https://img.shields.io/badge/status-active%20development-orange)
![Type](https://img.shields.io/badge/project-individual-blue)

Sona is a personal desktop AI assistant for Windows, written mainly in Python with a C# WPF desktop host. Beyond conversation, it maintains persistent memory, observes the state of the computer (system resources, processes, files, foreground application, session and power state), can see through a USB camera (face detection and recognition of enrolled people), and decides when – and whether – to speak up on its own.

The project is an exercise in **architecture and engineering discipline** as much as AI: ~90,000 lines of application code across 20+ modules with strict ownership boundaries, a frozen foundation, fail-soft presentation layers, privacy gates around anything that could leave the PC, and a test suite of about 4,460 tests (~92,000 lines).

> Actively developed. This repository contains documentation only; the source code is private. Feature status is stated explicitly below – planned work is labelled as planned.

---

## Overview

| | |
|---|---|
| **Type** | Local desktop assistant (Python/Flask backend; browser UI or C# WPF desktop host) |
| **Platform** | Windows 10/11, Python 3.12, .NET (WPF + WebView2) |
| **AI services** | OpenAI API for language generation, speech transcription and explicitly requested screen interpretation; ElevenLabs for speech output |
| **Runs locally** | Orchestration, routing, natural-language interpretation, memory, all awareness collectors, face detection/recognition, OCR-based screen pre-screening, proactive decisions, tests |
| **Size** | ≈ 90k lines of application code; 150 test modules (≈ 92k lines) |

"Local-first" here means that state, memory, observation and decision-making live on the user's machine and that cloud calls are limited to generation, transcription and speech. It does **not** mean that Sona works fully offline: without an OpenAI key, conversational answers are unavailable (Sona reports this rather than pretending).

## Objectives

1. Build an assistant that understands the state of the user's computer, not only the conversation.
2. Keep memory, observation and decisions on the user's machine, with clear boundaries around cloud services.
3. Make every feature fail-soft and truthful about its own availability.
4. Keep a large, growing code base maintainable through strict module ownership and automated tests.

## Problem Statement

General chat assistants answer questions but know nothing about the user's computer, cannot remember context across sessions in a controlled way, and either never act on their own or interrupt carelessly. Sona explores how to build an assistant that is aware of its environment and acts proactively **while staying truthful about what it can do, respecting privacy, and never letting a feature failure break the core conversation.**

## Architecture

```mermaid
flowchart TB
    WPF["C# WPF desktop host<br/>(WebView2, starts & supervises backend)"] --> UI
    UI["Web UI / Mini Sona<br/>(Flask + browser / WebView)"] --> SC
    VOICE["Voice<br/>(mic capture → transcription)"] --> SC
    SC["SonaController<br/>main orchestration & lifecycle"]
    SC --> NLM["Natural Language Module<br/>deterministic interpretation"]
    SC --> ROUTER["Router<br/>local capability selection"]
    SC --> CIS["Contextual Intelligence System<br/>context collection & prioritisation"]
    SC --> MEM["Memory<br/>persistent memory & archives"]
    SC --> REASON["Reasoning & Decision<br/>mode detection, prompt building"]
    SC --> CORE["Core<br/>LLM generation"]
    ROUTER --> AW["Awareness<br/>system · process · filesystem · session/power<br/>browser · web · screen · camera"]
    CIS --> AW
    SC -->|response persisted first| SFC["SonaFeatureController<br/>feature lifecycle & presentation"]
    SFC --> PERS["Personality · Emotion · Expression<br/>(presentation-only, fail-soft)"]
    SFC --> CAM["Camera / vision worker<br/>(separate process)"]
    SFC --> PRO["Proactive engine → Delivery coordinator<br/>interruption policy · feed · speech"]
    PERS --> OUT["Display / TTS"]
```

Key rules the architecture enforces (from the project's permanent development rules):
- **Two controllers, separate jobs.** `SonaController` owns orchestration and lifecycle; `SonaFeatureController` owns newer features and presentation. Feature code lives in its own modules rather than growing the main controller.
- **One owner per responsibility:** NLM interprets, Router selects execution, CIS contextualises, Awareness observes, Memory persists, Core generates.
- **Persist before presenting.** The generated response is stored *before* personality/emotion layers touch the displayed text, so presentation can never alter the record.
- **Fail-soft presentation.** Personality, emotion and expression can fail without blocking the underlying response.
- **Presentation never changes facts, routing, authorization, safety, privacy, memory truthfulness or capability truthfulness.**
- **Frozen foundation.** Completed foundation modules are only reopened for a demonstrated integration defect, with explicit authorisation.

Details: [docs/architecture.md](docs/architecture.md).

## Feature Status

### Implemented and covered by automated tests
| Area | What exists |
|---|---|
| Conversation | Multi-conversation storage, restoration on restart, bounded active context, earlier-turn retrieval, conversation summaries |
| Memory | Persistent memory with structured memory commands, automatic memory, local archives and historical retrieval, subject/recency handling, backups (local Git and optional Google Drive) |
| Natural language & routing | Deterministic, side-effect-free interpreter producing immutable interpretation results; local routing of filesystem requests without calling the AI |
| Contextual intelligence | Context collection, activity interpretation, situation synthesis, prioritisation; context planner deciding which awareness domains a request needs |
| Reasoning | Message- and conversation-level decision detection; reasoning-mode prompt generation |
| System awareness | CPU, RAM, disk, network, hardware info, running processes and resource usage (psutil) |
| Session & power awareness | Idle time (GetLastInputInfo), lock state, AC/battery status, suspend detection, presentation detection (Win32 via ctypes) |
| Filesystem awareness | Read-only, on-demand search of user locations and drives; never modifies, moves or indexes files |
| Application awareness | Foreground window and application identity, with consent and exclusion rules |
| Web awareness | Web search with source handling and grounding checks so answers do not claim searches that did not happen |
| Camera awareness | USB camera source, separate vision worker process, object detection (NanoDet), face detection (YuNet), face features (SFace), enrolled-identity matching, scene state, quality gates, live preview |
| Screen awareness | Explicit screen requests with consent, mandatory and user exclusions, local OCR pre-screening (Windows OCR), pre-upload privacy gate, redaction of screen evidence from history |
| Capability truth | A registry that answers "what can Sona do right now?" from live providers, so Sona does not claim unavailable abilities |
| Proactive pipeline | Observe → interpret → decide loop, central interruption policy (cooldowns, hourly caps), delivery planning, in-app feed and speech channels, master "Proactive Mode" switch (off by default) |
| Personality & emotion | Presentation-only personality, bounded transient emotion state and expression policy, behind the feature controller |
| Notifications & voice | PySide6 desktop notifications; microphone capture, transcription, speech output with output-health monitoring |
| Desktop host (C#) | WPF application (.NET, WebView2) that starts the Python backend as a child process, waits for it to become healthy, displays the UI, forwards runtime output, handles early exits and startup aborts, and shuts the backend down on close |
| Reliability | Vision worker supervision with heartbeats, hang detection, bounded restart back-off and restart limits; shutdown ordering |

### Partially implemented / experimental
| Area | Status |
|---|---|
| Communication (email) | Account registry, credential vault, OAuth runtime, ID-token (OIDC/JWKS) verification and verification-email enrollment are implemented and unit-tested with a fake provider; a live-account verification harness exists. End-to-end use with a real account was not verified for this portfolio. |
| Agency (acting on the user's behalf) | Task ledger, authorization grants and environment contracts exist as a foundation; no general autonomous actions are enabled |
| Learning evidence | Passive, validated collection of interaction evidence to local storage; **no learning or model training** uses it yet |
| Identity | Stable identity metadata exists; full runtime identity integration is deferred by design (it would require changing the frozen core) |
| Face enrollment | Works for the current session only; templates are intentionally kept in memory and never persisted |

### Planned (not implemented)
- Autonomous periodic screen observation with guaranteed screenshot deletion.
- Continuous single-conversation architecture with long-context optimisation.
- Self-maintenance: self-inspection, diagnosis and *authorised* self-repair with tests and rollback.
- Final integration of identity, emotion, UI and voice expression (orb/waveform mood).

## Technologies

| Area | Technologies |
|---|---|
| Language & runtime | Python 3.12, Windows |
| Backend / UI | Flask, HTML/CSS/JavaScript, PySide6 notifications, PyWebView launcher |
| Desktop host | C#, WPF, .NET, Microsoft WebView2 (≈ 1,800 lines) |
| AI services | OpenAI API (chat generation, `gpt-4o-mini-transcribe` transcription, vision for approved screen requests), ElevenLabs TTS |
| Computer vision | OpenCV (`FaceDetectorYN` with YuNet, `FaceRecognizerSF` with SFace, DNN NanoDet-Plus), model files verified by SHA-256 |
| System integration | psutil, mss, Win32 APIs via `ctypes`, Windows OCR via WinRT |
| Audio | sounddevice, soundfile, NumPy |
| Security | `cryptography` (RS256/JWKS verification), credential vault, HMAC-bound verification |
| Testing | pytest / unittest, custom isolation harness, manual cross-process and live-hardware harnesses |

## Engineering Highlights

**Separate-process vision worker.** The camera pipeline runs in its own Python interpreter (not `multiprocessing`, which would re-import the whole backend), communicating over a validated JSON protocol. A supervisor treats missing heartbeats as a hang and kills the worker, restarts after unexpected exits with bounded back-off (1 s, 2 s, 4 s), lets the camera state machine veto a restart, reports when the restart limit is reached, and the worker exits by itself if the backend dies.

**Two-language process lifecycle.** The C# desktop host owns the backend's process lifetime: it passes its own process ID to the backend (so the backend can verify which windows are Sona's own), polls the backend until it is ready, offers a controlled startup-abort path, keeps draining the child's output even if the UI fails, and waits a bounded time for a clean shutdown.

**Face recognition that prefers "unknown".** Matching requires both a cosine-similarity threshold (0.45, calibrated on live data where impostors peaked at 0.37) and a margin over every other enrolled identity; identities are confirmed over time per track, tolerate brief face loss, and downgrade only on repeated contradicting evidence. Recognition is perception only – it grants no permissions.

**Privacy gates around the cloud boundary.** A screenshot leaves the PC only through a pre-upload gate that records the exact bytes approved (SHA-256), re-checks the foreground window, applies mandatory exclusions (e.g. password managers, Sona's own windows), and screens the image locally with Windows OCR first.

**Truthfulness as a tested property.** Dedicated test groups check that Sona does not claim capabilities it lacks, searches it did not perform, or hardware it cannot access, and that offline states are reported honestly.

**Test isolation.** A `conftest.py` import hook runs modules that derive paths from `__file__` inside a throwaway runtime root, so tests can never read or modify real memory, conversations, identity or preferences – and it fails closed if isolation cannot be guaranteed.

## Development Methodology

- **Phased development** with a tracker: foundation → personality & identity → emotion & expression → visual awareness → conversation architecture → proactive behaviour → self-maintenance.
- **Audit before change.** Each change starts with an audit of the actual repository; ownership changes require explicit approval.
- **Evidence-driven debugging.** Issues are reproduced with instrumented harnesses (e.g. foreground-window transition logs, microphone validation runs with preflight and live stages) before fixes are made.
- **Regression discipline.** After each change: focused tests, relevant regression tests, compile checks, and verification that frozen files and empty package `__init__.py` files are unchanged.
- **Mutation-informed testing.** For the email-enrollment verification harness (several repeated cycles) and for screen-content screening, mutation campaigns – deliberately breaking one check and confirming a test fails – were used to find checks that were only covered indirectly, and dedicated tests were added for them. (No mutation-testing library is part of the project's dependencies.)

## Testing and Validation

| Item | Value |
|---|---|
| Test modules | 150 (plus manual and live-hardware harnesses) |
| Collected tests | 4,462 (many with additional subtests) |
| Latest run (December 2026) | **0 failures, 0 errors**; a handful of tests skipped (hardware/environment-dependent) |

The latest run was performed during portfolio preparation on an isolated copy of the code base without API keys or personal data. The full-suite run covered ≈ 90 % of the tests before a 25-minute time limit; the remaining test files were then run separately (621 tests and ≈ 1,560 subtests, all passing). Browser-based tests (startup restoration, retry, polling concurrency) are the slowest, at up to ≈ 20 s each.

Live-hardware checks (microphone validation with preflight and live phases, foreground-window transition logging) are run manually through dedicated harnesses; their raw logs are kept private.

## Limitations

- **Depends on cloud AI for conversation.** Generation, transcription and screen interpretation use the OpenAI API; speech output uses ElevenLabs.
- **Windows only.** Session/power awareness, OCR, foreground observation and notifications rely on Windows APIs.
- **Single-user, single-machine.** No multi-device sync; face enrollment does not persist between sessions.
- **Proactive behaviour is conservative by design** – off by default and limited to an in-app feed and speech.
- **No installer or distributable release.** The Python backend runs from source; the WPF host is built locally.
- **Main controller size.** `SonaController` remains large (≈ 7,700 lines); newer work is routed through the feature controller to avoid growing it further.

## My Contributions

Sona is an individual project. All commits in its private repository come from a single author account, and the architecture, development rules and phase tracker are my own work. I designed the modular architecture and the module boundaries, implemented the Python backend and the C# WPF desktop host, and wrote and maintain the test suite and validation harnesses.

**AI-assisted development:** AI coding tools were used as assistants for writing and implementing code and for checking and reviewing code. They did not independently design, develop or manage the project.

## Screenshots

Screenshots are not yet included: the running application shows conversation history, file names and camera images, which would need to be sanitised first.

## Credits

Designed and developed by Mikko Erron C. Briones. Uses the OpenAI and ElevenLabs APIs and OpenCV Zoo models (YuNet, SFace, NanoDet-Plus) under their respective licenses.
