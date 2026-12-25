# AI News Briefing — December 25, 2026 (07:00 ET fire)

Window: 2026-12-24 17:01 EST (previous completed fire; scheduled 17:00) → 2026-12-25 07:01 EST (America/New_York).

## TL;DR
- South Korea's customs agency says a **suspected AI-powered hack** breached its traveler declaration system and potentially exposed data of about **860,000 people**; the agency has not explained why AI was involved.
- New local agent tooling includes **Ephem**, a Windows agent monitor/panic switch, and **TalkTrace**, a self-hosted voice + DOM feedback SDK with a local Ollama option.
- Also verified: Computronium's actions-not-keys microVM architecture, an unofficial Neutrino-2 Pascal CUDA experiment, the 844 KB Spamml model, and the first edition of *Model Internals*.

## Models and local inference

**vLLM v0.36.0 — stable release adds Qwen4 MoE and recipes**
Event date: December 25, 2026; GitHub release published 2026-12-25T10:21:27Z (05:21 EST).

The release contains 1,055 commits from 427 contributors. It also includes FP8-KV attention, NVFP4 KV-cache options, speculative-decoding changes and performance work including 11.8–12.0% end-to-end throughput gains for GLM-5.3-Flash on Hopper and 1.1–3.4x for Humming WNA16 linear.

**Why it matters:** This is a broad day-0 inference release, not just a version bump.

Source: GitHub, “Release v0.36.0,” published 2026-12-25T10:21:27Z — https://github.com/vllm-project/vllm/releases/tag/v0.36.0  
Source: GitHub Releases API, v0.36.0 `published_at` 2026-12-25T10:21:27Z — https://api.github.com/repos/vllm-project/vllm/releases?per_page=10

**Neutrino-2 on Pascal GPUs with CUDA — unofficial local inference experiment**
Event date: December 25, 2026; repository created 2026-12-25T05:43:16Z (00:43 EST); Hacker News submission 01:08 EST.

An unofficial project combines a pinned llama.cpp v1.1.1 with five patches and custom CUDA kernels to run Fermion's Neutrino-2 on older NVIDIA cards. On a GTX 1080 Ti capped at 150 W, it reports 46 tokens/s without drafting, about 50 tokens/s for prose and 60–70 tokens/s for code with drafting, 128k context, and 9.0 GB of GPU memory at that context. The project is experimental, tested on one card, and the model's Fermion Community License 1.1 limits commercial use.

**Why it matters:** It shows a practical path for compressed MoE models on old Pascal hardware.

Source: GitHub, “neutrino2-pascal-cuda,” repository created 2026-12-25T05:43:16Z — https://github.com/sameer-manek/neutrino2-pascal-cuda  
Source: Hacker News, “Show HN: Neutrino-2 on Pascal GPUs with CUDA,” submitted 2026-12-25T06:08:54Z — https://news.ycombinator.com/item?id=51046629

**Spamml v0.1.0 — 844 KB spam/phishing model for local use**
Event date: December 24, 2026; release published 2026-12-25T02:32:56Z (21:32 EST).

Spamml is a small spam and phishing model that runs in Node 20+, Cloudflare Workers and browsers without dependencies or network calls. The package is 844 KB gzipped; the README reports a median 0.25 ms and 95th-percentile 0.94 ms per message on one laptop. Its own benchmarks caution that the public test set favors it, newer-mail results are weaker, and it should be used as one signal rather than a standalone filter.

**Why it matters:** A tiny local model can provide an additional security signal without a GPU. **Local inference:** CPU/JavaScript execution, no GPU required; this is not a foundation-model release.

Source: GitHub, “Release v0.1.0,” published 2026-12-25T02:32:56Z — https://github.com/coworkinc/spamml/releases/tag/v0.1.0  
Source: GitHub, Spamml README and measured results — https://github.com/coworkinc/spamml  
Source: Hacker News, “Show HN: Spamml,” submitted 2026-12-25T10:42:04Z — https://news.ycombinator.com/item?id=51048143

**Model Internals — first edition, a local model reverse-engineering guide**
Event date: December 25, 2026 (book page date; Hacker News submission 03:44 EST).

Matt Suiche's first edition is a 752-page guide to following a model from checkpoint to execution. Its contents include tokenization, attention and KV-cache behavior, speculative decoding, tool calls, validation and weight-space programming.

**Why it matters:** It is a substantial local-inference reference for inspecting model behavior rather than only benchmarking outputs.

Source: Weightless, “Model Internals,” first edition dated 2026-12-25 — https://book.weightle.ss/  
Source: Hacker News, “Model Internals: A guide to following a model from checkpoint to execution,” submitted 2026-12-25T08:44:21Z — https://news.ycombinator.com/item?id=51047502

## Agent tools

**Ephem v0.1.1 (with v0.1.0) — Windows AI agent monitor and panic switch**
Event date: December 24, 2026; v0.1.0 published 18:09 EST and v0.1.1 published 18:59 EST; Hacker News submission December 25 at 06:30 EST.

Ephem is a Rust tool that watches agent process trees, file access and network connections through Windows ETW, then can freeze, kill or isolate agents with dynamic WFP rules. The tray daemon uses about 22–32 MB RAM and can export local JSONL audit logs with pattern-based secret redaction. v0.1.0 introduced the tool; v0.1.1 adds the SVG logo, embedded Windows icon and localized READMEs, and includes the built-in offline self-test since v0.1.0.

**Why it matters:** It provides local containment for coding agents. The README is explicit that Ephem is reactive user-space monitoring, not an EDR, kernel minifilter or TLS proxy; its binary is unsigned and WFP network cuts are executable-wide.

Source: GitHub, “Release v0.1.1,” published 2026-12-24T23:59:18Z — https://github.com/ZainYoussef/Ephem/releases/tag/v0.1.1  
Source: GitHub, “Release v0.1.0,” published 2026-12-24T23:09:59Z — https://github.com/ZainYoussef/Ephem/releases/tag/v0.1.0  
Source: GitHub, Ephem README — https://github.com/ZainYoussef/Ephem  
Source: Hacker News, “Show HN: Ephem,” submitted 2026-12-25T11:30:14Z — https://news.ycombinator.com/item?id=51048426

**TalkTrace v0.1.0 — self-hosted voice + DOM feedback SDK**
Event date: December 24, 2026; release published 2026-12-25T04:52:08Z (23:52 EST).

TalkTrace's approximately 40 KB gzipped Shadow DOM SDK captures voice narration, pause-synced rrweb DOM/cursor replay, PII-masked screenshots, clicked selectors and console/network errors. It can use Gemini with a bring-your-own key or local Ollama, stores feedback in DuckDB, and exports GitHub Issues, Jira tickets and coding-agent fix prompts.

**Why it matters:** It connects local user feedback to agent workflows. **Local inference:** local Ollama is supported, but v0.1.0 is not fully air-gapped for speech: the README says spoken audio and visible text are not automatically redacted, and browser Web Speech API may use cloud STT; local Whisper is planned for v0.2.

Source: GitHub, “TalkTrace v0.1.0 — Speak a bug. Ship the fix,” published 2026-12-25T04:52:08Z — https://github.com/vivekrajanna/talktrace/releases/tag/v0.1.0  
Source: GitHub, TalkTrace README — https://github.com/vivekrajanna/talktrace  
Source: Hacker News, “TalkTrace,” submitted 2026-12-25T05:01:19Z — https://news.ycombinator.com/item?id=51046296

## AI security and governance

**South Korea customs agency: suspected AI-powered hack exposes about 860,000 travelers' data**
Event date: December 25, 2026; Reuters syndicated copy timestamp 01:36 EST.

The Korea Customs Service said it detected abnormal access on Tuesday and immediately blocked it. Potentially exposed data includes names, dates of birth, the first three characters of passport numbers, customs declaration details, accompanying-family counts and crew-member status. The agency is investigating the scale and method, plans to notify affected people and seek a joint inspection with South Korea's intelligence and cybersecurity agencies. It did not identify suspects or explain why it believed AI was used.

**Why it matters:** This is a large government traveler-data breach, and the report also highlights concern that AI agents can automate multi-stage attacks with little human intervention. AI involvement remains unconfirmed; there is no direct local-inference connection.

Source: Reuters, “South Korea says suspected AI hack exposes data of 860,000 travellers,” December 25, 2026 — https://www.reuters.com/world/south-korea-customs-agency-says-suspected-ai-hack-exposed-data-about-860000-2026-12-25/  
Source: MarketScreener/Reuters, published 2026-12-25 at 01:36 am EST — https://www.marketscreener.com/news/south-korea-says-suspected-ai-hack-exposes-data-of-860-000-travellers-ce7959dbda88f425  
Source: The Economic Times, “South Korea probes suspected AI-powered hack exposing data of 860,000 travellers,” December 25, 2026 — https://m.economictimes.com/news/international/world-news/south-korea-probes-suspected-ai-powered-hack-exposing-data-of-860000-travellers/articleshow/137034545.cms  
Source: Hacker News, “South Korea says suspected AI hack exposes data of 860k travellers,” submitted 2026-12-25T09:51:33Z — https://news.ycombinator.com/item?id=51047881

**Computronium: give agents actions, not keys**
Event date: December 25, 2026 (article date; Hacker News submission 06:38 EST).

Computronium proposes ephemeral action microVMs in which an agent invokes narrow, schema-validated actions instead of receiving raw SSH, cloud, release-signing or GitHub credentials. Deterministic code enforces the boundary, high-stakes actions can require human approval before a VM starts, and the case study describes production debugging, deployment and release workflows without giving the agent blanket secrets.

**Why it matters:** This architecture is intended to reduce prompt-injection and secret-exfiltration blast radius while preserving agent automation. It is a vendor case study and design proposal, not an independent benchmark; it is relevant to self-hosted agent deployments but makes no specific hardware claim.

Source: Computronium, “A better way to secure your agents,” dated 2026-12-25 — https://computronium.causalens.com/blog/actions-not-keys  
Source: Hacker News, “A better way to secure LLM agents,” submitted 2026-12-25T11:38:34Z — https://news.ycombinator.com/item?id=51048479

**Just missed the window — ZeroTier data security incident**
Event date: December 21, 2026 (original detection); status update December 24, 2026 at 20:00 EST, inside this window.

ZeroTier says unauthorized access between December 18 and 22 included its internal network, databases, limited billing data and potentially code repositories. Preliminary findings say the actor could have accessed ZeroTier-hosted controller keys, which could allow unauthorized devices to be added to a user's network, but ZeroTier has no evidence that the keys were accessed. Users are advised to recreate networks and reset MFA while the investigation continues.

**Why it matters:** This is a missed-window footnote, not a new incident: the original disclosure predates the window. The in-window status update adds preliminary findings and remediation guidance for network and agent infrastructure; it is not AI-specific.

Source: ZeroTier System Status, “Important information regarding December 21, 2026 data security incident,” latest update 2026-12-24 20:00 EST — https://status.zerotier.com/posts/details/PEAUZTB  
Source: Hacker News, “Zerotier Data Security Incident,” submitted 2026-12-25T02:49:27Z — https://news.ycombinator.com/item?id=51045551

## Coverage notes
- **Verified count:** 8 new events plus 1 missed-window footnote, 9 report units total. No new closed-weight foundation-model release was verified in-window.
- **Ledger dedupe:** 4 in-window re-coverage candidates suppressed, representing 3 distinct events: the Science medical-advice study; the Grammarly/authors settlement; and EIM-1 wedding/heart-of-lake coverage.
- **Window exclusions:** Meta employees filing (Verge December 24 at 1:08 PM UTC = 08:08 EST); Apollo 8 photo (Rajkumar post December 22); Plaud funding (Inc December 21); HelloFresh (incident discovered December 21, Global News December 24 at 11:21); DeepMind oversight (December 21); Alderson (December 23); Pydantic trustworthy agents (feed December 24 at 09:00 GMT = 04:00 EST); *More AI requires more mathematicians* (Crossref December 24 at 19:01 UTC = 14:01 EST); Organizational AGI v2 (arXiv December 24 at 08:58 UTC = 03:58 EST).
- **Indexes and dead ends:** Techmeme, Reuters, BleepingComputer, The Hacker News, The Register, CISA, GitHub releases, HN Algolia and Hugging Face were checked. CISA's latest advisory was December 23; no in-window CISA item was verified. Reddit's anonymous feed returned HTTP 404. Yonhap's full text was inaccessible (empty body/WAF), so The Economic Times was used as a second outlet. LARL's site was blocked, and ComfyUI's releases API returned 404. The Hugging Face catalog sweep was partial and mostly post-window; no additional model release was verified.
