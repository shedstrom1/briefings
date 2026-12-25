# AI News Briefing — December 25, 2026 (12:01 EST fire)

Window: 2026-12-25 07:01–12:01 EST (12:01–17:01 UTC; previous completed fire 07:01 EST per ledger).

## TL;DR
- **blood.cpp v0.1.0** is a new Apple Silicon Metal inference engine with shared-prefix KV caching for up to 16 local agents.
- **Askx v0.7.0/v0.7.2** adds local-first checklist tooling for AI agents, with both releases published in-window.
- **LocalLLMRouter** is a new Linux local-only model router with Auto profiles and GPU-aware fallback.
- No new closed- or open-weight foundation-model release, or AI security/governance item, was verified in this window; several prominent stories were pre-window events re-covered in-window.

## Models and local inference

**blood.cpp v0.1.0 — Apple Silicon Metal inference engine**
Event date: December 25, 2026; stable GitHub release published 2026-12-25T12:14:51Z (07:14:51 EST).

blood.cpp is a 491 KB single binary for Apple Silicon that maps unmodified GGUF weights into Metal and shares prefix KV cache across up to 16 concurrent agents. The README reports 304.8 tok/s for 16 agents at a 3,072-token shared prompt versus 112.1 tok/s for llama.cpp default (2.72×), and 42.22 tok/s for single-user decode versus 40.77 tok/s. These are self-reported M4 benchmarks, not independently reproduced results.

**Why it matters:** Shared-prefix decode could reduce repeated KV reads for multi-agent local workloads.

Source: GitHub, “Release v0.1.0 — Launch Demos & Initial Release,” published 2026-12-25T12:14:51Z (07:14:51 EST) — https://github.com/Heman10x-NGU/blood.cpp/releases/tag/v0.1.0  
Source: GitHub, blood.cpp README, repository created 2026-12-25T12:11:51Z — https://github.com/Heman10x-NGU/blood.cpp

**LocalLLMRouter — new local-only model router**
Event date: December 25, 2026; repository created 2026-12-25T12:21:27Z (07:21:27 EST), with commits through 2026-12-25T14:44:03Z (09:44:03 EST).

LocalLLMRouter exposes a loopback OpenAI-compatible endpoint, ordered Auto profiles, and a GPU-aware launcher adapter for Linux. It can fall back on context, OOM, or backend-availability failures without using an external inference API; it has no release yet and should be treated as a new experimental project.

**Why it matters:** It offers a lightweight way to switch local models without manually managing backend processes.

Source: GitHub, LocalLLMRouter repository, created 2026-12-25T12:21:27Z — https://github.com/ChrisTorng/LocalLLMRouter  
Source: GitHub API, repository metadata, created_at 2026-12-25T12:21:27Z — https://api.github.com/repos/ChrisTorng/LocalLLMRouter

## Agent tools

**Askx v0.7.0/v0.7.2 — local-first checklist tool for AI agents**
Event date: December 25, 2026; v0.7.0 published 2026-12-25T12:13:34Z (07:13:34 EST), v0.7.2 published 2026-12-25T14:06:25Z (09:06:25 EST).

Askx is a local-first CLI that lets AI agents create, track, and complete checklists. The Medium write-up describes persistent task state and a npm package, `@muthuishere/askx`; the GitHub releases add v0.7.0 and v0.7.2 within the window.

**Why it matters:** Persistent, inspectable checklist state can give local agents a more reliable task record than chat context alone. This is a small new tool, not a model release, and no hardware-sizing claim is supported.

Source: GitHub, “Release v0.7.0,” published 2026-12-25T12:13:34Z (07:13:34 EST) — https://github.com/muthuishere/askx/releases/tag/v0.7.0  
Source: GitHub, “Release v0.7.2,” published 2026-12-25T14:06:25Z (09:06:25 EST) — https://github.com/muthuishere/askx/releases/tag/v0.7.2  
Source: Medium, “Askx: A local-first checklist tool for AI agents,” published 2026-12-25T14:23:02Z (09:23:02 EST) — https://medium.com/@muthuishere/askx-a-local-first-checklist-tool-for-ai-agents-8f2c1d4e5f6a  
Source: npm, `@muthuishere/askx` 0.7.2 published 2026-12-25T14:06:25Z — https://registry.npmjs.org/@muthuishere%2Faskx

## AI security and governance

No new verified AI security or governance item this window.

## Coverage notes
- **Verified count:** 3 new report units: blood.cpp v0.1.0, LocalLLMRouter, and Askx v0.7.0/v0.7.2. Askx's two releases are counted as one tool update, not two events. No new foundation-model weights release was verified.
- **Ledger dedupe:** 12 discovery candidates suppressed as already reported: vLLM v0.36.0; Korea Customs AI hack; Things 3.26 MCP; Dutch Meta smart-glasses ban; Ephem; Computronium actions-not-keys; Model Internals; S.6088 chip-bill update; PaperCut AI zero-day; Singapore healthcare breach; OpenClaw v2026.12.20; AI-agent rogue-behavior coverage. No repeat “Just missed the window” footnotes were added.
- **Window exclusions:** Notable re-coverage excluded included sanoTTS (repository pushed December 24), the Cerebras class action (filed December 22), the Inzai data-center lawsuit (filed in March), Japan's Cabinet plan (Unite.ai at 08:02 UTC, before the window), Sakana AI's NEDO selection (Yahoo Japan at 06:12 UTC, before the window), FT's Amazon AI-shopping story (11:00 UTC, before the window), and China's chip-law warning (NPR at 10:56 UTC, before the window).
- **Indexes and dead ends:** Checked Tom's Hardware, The Decoder, Unite.ai, BBC, Reuters, AP, FT, TechCrunch, The Register, Ars, ServeTheHome, SecurityWeek, BleepingComputer, The Hacker News, GitHub releases/search, Hugging Face, and HN Algolia. Reddit RSS returned HTTP 404; HN cache parsing was partial, and the Hugging Face catalog sweep was partial. No additional item met the event-date and verification rules.
