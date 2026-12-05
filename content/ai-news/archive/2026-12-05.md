# AI News Briefing — OpenAI's four-sphere disproof and the OpenHands agent-token breach

**Window:** 2026-12-04 17:00 EST → 2026-12-05 07:00 EST (previous fire → now; new items only). Event date, not article date, governs.

## TL;DR

- OpenAI's public math repository merged six manuscripts claiming a disproof of the smooth four-dimensional Poincaré conjecture by two independent routes — unreviewed, and OpenAI's own pull request concedes the accompanying 326,000-line Lean proof was never actually run.
- OpenHands disclosed that an automated, multi-zero-day attack mined agent traces for OpenAI and Anthropic API keys; users were told to rotate secrets. The public disclosure landed late overnight.
- Inference-engine housekeeping: llama.cpp, vLLM and SGLang shipped roughly ten in-window commits, including NVFP4 Beam serving on RTX PRO 6000 (SM120) and vLLM enabling direct weight reload by default.
- Agent tools: no item cleared the in-window verification bar in this overnight sweep.

## Models and local inference

**OpenAI's math repo claims a disproof of the smooth 4D Poincaré conjecture**
*Event: 2026-12-04 (merged to openai/math at 20:03 EST; first coverage 22:10 EST) — in-window.*

OpenAI merged six manuscripts, collectively "family 381," into its public `openai/math` repository. The lead 177-page paper, "Exotic four-spheres detected by Khovanov homology," asserts in its first line that the smooth four-dimensional Poincaré conjecture is false. Its Theorem 1.1 builds an infinite sequence of smooth homotopy four-spheres whose embedded-torus classes stay linearly independent in the rational skein lasagna module, requires both one- and three-handles in every handle decomposition (a negative answer to Kirby Problem 4.18), and yields an exotic compact four-ball that cannot smoothly embed in the standard sphere. A companion paper takes a second, independent route via nonabelian monopoles, deriving infinitely many pairwise nondiffeomorphic smoothings and pinning one sphere's Yamabe invariant at exactly negative eight times the square root of two times pi.

The evidence is not verified. A roughly 326,000-line Lean formalization ships with the claim, but OpenAI's own pull request states that "Lean and Comparator were not run as part of preparing this PR," and no external party had built it by Friday morning UTC. The producing model is unnamed and unreleased; the repo describes about 4,000 posed open problems at roughly three hours of ChatGPT Pro thinking compute each, 736 manuscripts across 376 families, and a warning that "some of the unformalized results could have issues." This is not the Millennium Prize problem — that was the three-dimensional case, settled by Perelman — but it is a decades-old open question in dimension four.

**Why it matters:** If it survives review, it is a frontier-model capability milestone on a problem human mathematicians have chased for decades. Just as significant is the systems lesson: the model emits research claims far faster than any referee, and the one mechanical check that scales was skipped at merge — the asserting artifact and the checking artifact are different files.

- Source: "OpenAI Model Claims Exotic Four-Spheres Disprove the Smooth 4D Poincaré Conjecture," AI Bacon, 2026-12-05 03:10 UTC — https://aibacon.net/posts/openai-model-exotic-four-spheres-smooth-poincare-conjecture-dec-4.html
- Source: "OpenAI math repo posts a Dec 4 preprint on exotic 4-spheres via Khovanov homology," Explainx.ai, 2026-12-05 — https://www.explainx.ai/blog/openai-exotic-four-spheres-khovanov-smooth-poincare-december-2026
- Source: openai/math merge commit 231fff3, 2026-12-05 01:03:54 UTC — https://github.com/openai/math/commit/231fff3d84657fd4e36282e32c099d048bbe6b68

## Agent tools

No new agent-framework or tooling release cleared the in-window verification bar in this overnight sweep. Community Show-HN posts (an agent "roundtable" for Android, a local-first Markdown vault with reversible agents, an enterprise agent-governance writeup) were all self-published with negligible corroboration and are not listed.

## AI security and governance

**OpenHands Cloud breach: automated attack harvested provider keys from agent traces**
*Event: 2026-12-05 (first public disclosure 01:29 EST) — in-window. Detected 2026-12-03, pre-window.*

OpenHands notified users by email that unauthorized access to parts of its cloud infrastructure was detected on December 3. Affected services were taken offline, production credentials rotated, and holes patched in both third-party and first-party services, with service restored by the morning of the disclosure. The company said the attack focused on token harvesting — it mined agent traces for leaked OpenAI, Anthropic and other LLM keys in an attempt to exfiltrate them. Stored user keys were encrypted at rest and believed not accessed, but users were told to rotate any API keys, secrets, MCP variables and LLM keys connected to OpenHands Cloud. Two third-party vendors were notified of zero-day vulnerabilities involved in the chain.

In its letter, CEO Robert called it "a sophisticated, automated attack... escalating through several zero-day vulnerabilities" and said "this attack would have been infeasible only a year ago," warning that attack volume and sophistication will keep rising.

**Why it matters:** Agent platforms concentrate high-value credentials inside trace logs, making them a single rich target. An automated, multi-zero-day chain hitting a developer-tool SaaS — with a public "rotate your secrets" advisory — is the agent-era supply-chain risk made concrete, and it echoes the run of agentic attacks tracked in earlier editions.

- Source: "OpenHands Cloud Security Incident (Dec 3, 2026)," Hacker News (company email reproduced verbatim), 2026-12-05 06:29 UTC — https://news.ycombinator.com/item?id=50770897
- Source: InfraStack post, 2026-12-05 ("First public Dec 5") — https://x.com/infrastack_ai/status/2129108078868246543

## Also noted

- **Inference-engine overnight commits (in-window):** llama.cpp merged a Gemma 4 assistant-attention fix for `-sm` tensor splits (#33659), an `rdma_cm` setup path for InfiniBand/iWARP RPC (#28494), and a Vulkan `rms_norm_mul_rope` out-of-bounds clamp (#33705). vLLM allowed routed experts with decode context parallelism (#70954) and enabled direct weight reload by default under `VLLM_RELOAD_MODE=auto` (#71565). SGLang added NVFP4 Beam serving on RTX PRO 6000 / SM120 (#52910) and a Marlin MXFP4 MoE runner with block-sharded tensor parallelism for gpt-oss on SM90 (#54712).

## Just missed the window

- Anthropic co-founder Jared Kaplan published "Measuring model capabilities for pacing the frontier," sharing Anthropic's pretraining loss curve as a reply to OpenAI's Pachocki — but at 14:31 EST on 2026-12-04, about 2.5 hours before this window opened. Footnoted once.
- ARC Prize published its 2026 results (four teams above 85% on private ARC-AGI-2, Fields Model's 91.25% claiming the $275,000 Grand Prize) on 2026-12-04 during the day, outside the window. Footnoted once.

## Coverage notes

- **Verified items this run: 3** distinct in-window events (2 leads read in full, 1 "also noted" engine roundup aggregating ~10 commits). Counting unit: underlying events, not articles.
- **Ledger dedupe: roughly 9 candidates suppressed** as already reported or already-footnoted — Qwen4-35B-A3B and its community-quant follow-up, the EU formal probes into OpenAI/Anthropic, Salesforce Agent Identity/Memory, the OpenAI $50B-revenue/Q4-target shortfall (an update on an already-reported item), the iPhone 18 Pro local-LLM benchmark (Millie-2 already footnoted), the Gates open letter, the Buckingham Palace AI principles, and the Sanders national-emergency speech.
- **Community lanes:** HN river walked across multiple queries (model / llama.cpp / agent) — two leads surfaced here (the math drop and a security item), most other posts were self-published Show-HN material. Reddit lane unavailable this run (anonymous Atom feeds returned HTTP 404 on both `search` and subreddit listing), so no Reddit corroboration; logged, not chased.
- **Sources consulted:** AIBriefs, The World of AI (149-outlet river), Silicon AI News release tracker, AI Agent Store, Crypto Briefing, AI Bacon, Explainx, App Developer Magazine, AIBacon, ARC Prize, VibeLeaderboard, GitHub commits API (llama.cpp / vLLM / SGLang / openai/math), Hacker News Algolia. Multiple DDGS queries returned empty and were dropped rather than reword-looped.
- A thin overnight window is a valid window; no padding with pre-window or unverified material.
