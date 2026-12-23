# AI News Briefing — December 23, 2026, 17:00 ET

Window: 2026-12-23 12:00–17:00 EST (previous fire → now; new items only).

- **Hermes Agent v1.1.0** adds a Python plugin SDK beta, multi-step computer use, faster voice/compaction, and stricter skill and permission controls; it also adds Inkling 2 Mini as a local choice for 16 GB GPUs.
- **Baseten** publishes prefill-only serving engineering for five open decision models (2B–31B), targeting 30–100 ms decisions with horizontal scaling.
- **DoiT's** 11-model, 1,320-attempt test finds code graphs cut navigation inference cost by 18.6–24.9%, but patch cost per pass rises.
- **OpenAI** posts detailed federal AI agency principles, including capability limits and inspection; this is an update to the December 15 pitch.
- **Just missed:** a critical LiteLLM proxy_admin/custom_code chain disclosed December 18 and re-covered today.

## Models and local inference

**Baseten details prefill-only inference for open decision models** — Event date: 2026-12-23 12:06 EST (published 17:06:31 UTC).

Baseten published a production serving guide for its open decision-model family: bison-1 (31B), mammoth-1 (27B), groundhog-1 (26B A4B MoE), elephant-1 (9B), and joey-1 (2B). The key serving change is that decision models use only prefill—there is no decode phase—so the decision is produced directly from prefill. Baseten says block-bidirectional attention prevents normal KV-cache reuse, but processing the state once per request avoids state_tokens × question_count cost; production targets are 30–100 ms with single H100/B200 FP8 and horizontal scaling.

**Why it matters:** Decision models used for routing, navigation, and labeling have different inference economics from generative LLMs.

**Local inference:** Weights can be downloaded for self-hosting.

Source: Baseten, Philip Kiely, published 2026-12-23T17:06:31Z, https://www.baseten.co/blog/inference-engineering-for-decision-models/

## Agent tools

**Hermes Agent v1.1.0 — The Marquee Release** — Event date: 2026-12-23 15:36 EST (GitHub release 20:36:48 UTC).

The release adds the `hermes_sdk` Python plugin SDK beta, multi-step computer use (up to 16 clicks/keystrokes), voice chat with first words in 1.2–2.2 seconds, background compaction in about 0.1 seconds, goals up to 250 turns, remote machines, and per-tool allow/ask/deny controls. It also removes skills.sh and ClawHub as skill sources and refuses revoked skills, with several security-relevant default changes.

**Why it matters:** This is a broad agent-platform update, not just a feature bump: plugin extensibility, computer-use autonomy, and permission hardening all change together. The release notes explicitly add Inkling 2 Mini as a new local choice for 16 GB GPUs and say local-model engines download only when needed.

Source: NousResearch/hermes-agent, GitHub release v1.1.0, published 2026-12-23T20:36:48Z, https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0

**DoiT tests code graphs for AI coding-agent inference costs** — Event date: 2026-12-23 14:12 EST (published 19:12:04.976Z; modified 20:48:03.809Z).

Across 11 models and 1,320 attempts, an optional code graph made finding and tracing code 18.6–24.9% cheaper per correct answer. For patches, file search cost $10.2794 for 110 passing patches versus $9.8626 for 100 with the graph—9.34¢ versus 9.86¢ per pass, a 5.5% increase.

**Why it matters:** Code graphs help navigation more than editing. The result argues for using graphs selectively for dependency tracing rather than assuming they reduce every agent workload's inference bill.

Source: DoiT, Vadim Solovey, published 2026-12-23T19:12:04.976Z, https://www.doit.com/blog/code-graphs-cut-inference-costs

**Hookclamp: zero-dependency deterministic guardrails for coding agents** — Event date: repository created 2026-12-23 16:34 EST (21:34:25Z); HN submission 16:59 EST.

Hookclamp is a pure Node.js ESM project with dual-runtime hooks for Antigravity and Claude Code, read/write/git boundaries, compact verification gates, documentation parity checks, and fail-closed open-core export. It is MIT-licensed and has no runtime dependencies or telemetry.

**Why it matters:** It is a small local option for deterministic agent policy enforcement without adding a dependency stack.

Source: minh27ten/hookclamp, repository created 2026-12-23T21:34:25Z, https://github.com/minh27ten/hookclamp
Source: Hacker News, submitted 2026-12-23T21:59:38Z, https://news.ycombinator.com/item?id=51029505

**RigLock v0.2.1: local-first agent orchestration and guardrails** — Event date: 2026-12-23 12:56 EST (GitHub release 17:56:41Z).

RigLock v0.2.1 packages local-first multi-model orchestration, cold-start anti-self-approval, and 0-token Git guardrails for coding agents. Its sample benchmark reports a 4.49x maximum and 6.63x mean prompt-byte ratio versus an un-sliced baseline, with zero human interventions and zero coordinator tokens; those figures are sample-only.

**Why it matters:** It is a local-first option for deterministic agent orchestration and self-approval prevention, with zero telemetry by default.

Source: Wilson1030/RigLock, GitHub release v0.2.1, published 2026-12-23T17:56:41Z, https://github.com/Wilson1030/RigLock/releases/tag/v0.2.1

**z0 v0.5.1: startup plugin-field fix** — Event date: 2026-12-23 13:31 EST (GitHub release 18:31:24Z).

z0 v0.5.1 is a small fix release of the root module. It corrects the startup error that names the field of `z0.Plugin` to change (`Plugin.Name`, `Plugin.Handler`, `Plugin.Pages`, and others), which had named options that no longer exist, such as `WithHandler`. There are no API or migration changes, and the `contrib` modules remain at v0.5.0.

**Why it matters:** This is a user-facing configuration fix for the Go/PostgreSQL agent framework; the first public v0.5.0 release was earlier in the day and is outside this window.

Source: agentum-cloud/z0, GitHub release v0.5.1, published 2026-12-23T18:31:24Z, https://github.com/agentum-cloud/z0/releases/tag/v0.5.1

## AI security and governance

**Update on previously reported: OpenAI details federal AI agency principles** — Event date: 2026-12-23 15:56 EST (X post 20:56:00.567Z). Ledger entry: `openai-agency-pitch` (2026-12-15).

OpenAI's principles say a federal agency should focus exclusively on the handful of companies developing the most advanced AI systems and only on systems reasonably capable of causing catastrophic harm. It should set common capability limits with safety-case requirements for advancing beyond them, inspect development with safeguards for evaluator objectivity, and eventually limit how smart AI can be relative to people. OpenAI also favors a national framework over state-by-state rules and eventual international standards.

**Why it matters:** This is a material update to the December 15 agency pitch: it adds a dual mandate of safety and access, explicit capability ceilings, and inspection authority.

Source: Sam Altman (@sama), X post, 2026-12-23 15:56 EST, https://x.com/sama/status/2135841878721589325
Source: Associated Press via DC News Now, prior pitch, 2026-12-15 12:20 EST, https://www.dcnewsnow.com/news/tech-news/ap-technology/ap-openais-leaders-are-pushing-for-a-new-federal-agency-to-regulate-ai-tech/

**Just missed the window: LiteLLM critical proxy_admin/custom_code chain** — Event date: 2026-12-18; re-covered in-window on 2026-12-23 at 12:33 EST.

GHSA-pr9m-xfj5-j534 (critical unauthenticated proxy_admin takeover via failed-authentication spend-log query injection) and GHSA-w3rf-r5cc-8jcg (authenticated spend-log query injection to proxy_admin and custom_code sandbox escape) were published December 18. HN re-covered them today as a combined arbitrary-code-execution path in the wild. Patched versions are 1.108.21/1.111.1 for the unauthenticated path and 1.108.33/1.112.9/1.113.7/1.114.1 for the authenticated chain.

Source: GitHub Advisory GHSA-pr9m-xfj5-j534, published 2026-12-18, https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534
Source: GitHub Advisory GHSA-w3rf-r5cc-8jcg, published 2026-12-18, https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg
Source: Hacker News re-coverage, 2026-12-23T17:33:10Z, https://news.ycombinator.com/item?id=51026157

## Coverage notes

- Verified entries: 8 total — 7 in-window entries (6 new and 1 update) plus 1 missed footnote. Counting unit: report entries, not source URLs.
- Ledger dedupe: 12 candidates suppressed as already reported — InfraTrust Pulse, Semafor open-source coalition, Redwood/METR update, four engine PRs (llama.cpp PR-34944 and PR-35512, vLLM PR-75909, SGLang PR-60906), Muse Realtime Voice, Nvidia chip ownership/revenue share, two METR assessments, and the Axios/Zhang encryption re-coverage.
- In-window re-coverages of pre-window disclosures were excluded and are not included in the verified count.
- Discovery spanned Techmeme, HN Algolia, GitHub releases/APIs, Hugging Face, CISA, BleepingComputer, and first-party blogs. Reddit's anonymous feed returned HTTP 404; no Reddit items were verified. Several candidate pages were blocked or date-only and were not counted. GitHub bot CI prereleases were excluded; human-tagged in-window releases included Hermes v1.1.0, RigLock v0.2.1, and z0 v0.5.1.
