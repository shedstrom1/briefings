# AI News Briefing — Sunday, November 29, 2026 (07:00 EST)

**Window:** 2026-11-28 17:00 EST → 2026-11-29 07:00 EST (14-hour overnight sweep; new items only, deduped against the reported ledger).

**TL;DR**
- No closed-weight or open-weight model was first disclosed inside this window. The week's biggest open-weight release — DeepSeekMath-V2 — landed Nov 27 and earns the single "Just missed" footnote.
- OpenClaw shipped two stable releases overnight (v2026.11.11, then v2026.11.12), the second hardening agent concurrency, encrypted messaging, scheduled-task outcomes and credential boundaries.
- Inference engines kept pace with in-window housekeeping: llama.cpp b12843/b12844, ~13 vLLM merges (MiniCPM5-15B support, RDNA4 Octave KV), ~29 SGLang merges (Inkling-2 DSpark verify attention).
- DeepSeek pushed November updates to four open-source Ascend 950 operators — FlashMLA, DeepGEMM-Ascend, DeepEP-Ascend and DeepSelect.
- Security/governance: no new major development was first disclosed in-window. Two retroactive, low-severity llama.cpp CVE records were logged; both bugs were fixed releases ago.

## Models and local inference

**DeepSeek updates four open-source operators for the Ascend 950**
*Event date: 2026-11-29 (in-window)*

AIGC News, citing Pandaily, reported on Nov 29 that DeepSeek posted November updates to four open-source components targeting Huawei's Ascend 950: FlashMLA, DeepGEMM-Ascend, DeepEP-Ascend and DeepSelect. The performance figures are self-reported inside the repositories, and the report does not establish that the updates improve production throughput or lower cost per token. This follows the longer-running DeepSeek-on-Ascend software effort rather than a new model release.

**Why it matters:** The Ascend operator stack is the practical blocker to running DeepSeek-family models on non-NVIDIA silicon.

- Source: AIGC News, "Reportedly: DeepSeek Updates Four Open-Source Operators for Ascend 950" — 2026-11-29 — https://aigc.news/events/walker-s3-2026-11-29-c1df0690/ (site index) and https://aigc.news/

**llama.cpp, vLLM and SGLang ship overnight patches — no version bump**
*Event dates: 2026-11-28 17:30 EST → 2026-11-29 07:00 EST (in-window)*

llama.cpp published b12843 at 22:30 UTC (17:30 EST) and b12844 at 10:02 UTC (05:02 EST); the intervening commits let `llama-perplexity --kl-divergence` honor `--chunks` (#32257) and fix a Gemma 4 12B model-size label (#33275). The prior build, b12842 (21:59 UTC, one minute before the window), was already reported in the 17:00 fire. vLLM recorded roughly 13 in-window merges, led by MiniCPM5-15B-A2.5B support (#69127), ROCm Octave KV on RDNA4 (#67844), MRV2/Mamba2 CUDA-graph input fusion (#65182), and dynamic EPLB for DeepSeek-V4.1 via AITER MegaMoE (#70258), plus Kimi-K3.1-Pro MI325X TP8 and Mistral Large 4 MI325X recipes. SGLang merged roughly 29 in-window changes, including Inkling-2 Hopper DSpark verify attention (#53096), SM120 rowwise FP8 GEMMs (#51610), MiniMax-H3 diffusion work and Ascend A5 index-KV sharing for DeepSeek-V4.1 (#53222). Ollama's only in-window change was a Go toolchain/dependency update (#19992).

**Why it matters:** This is routine maintenance, not a release — no new GGUF format, no version bump, no new model family day-zero.

- Source: GitHub llama.cpp releases API — b12843 2026-11-28T22:30:41Z, b12844 2026-11-29T10:02:53Z — https://github.com/ggml-org/llama.cpp/releases
- Source: GitHub vLLM merged-PR events — 2026-11-28T22:02Z → 2026-11-29T11:15Z — https://github.com/vllm-project/vllm/pulls?q=is%3Apr+is%3Amerged
- Source: GitHub SGLang merged-PR events — 2026-11-28T22:02Z → 2026-11-29T10:58Z — https://github.com/sgl-project/sglang/pulls?q=is%3Apr+is%3Amerged

## Agent tools

**OpenClaw ships two stable releases in one overnight window**
*Event dates: 2026-11-28 19:48 EST (v2026.11.11) and 2026-11-28 23:53 EST (v2026.11.12)*

v2026.11.11 landed at 00:48 UTC — 134 commits, 100 pull requests, 40 contributors — as a reliability patch across updates, backups, Docker Compose, Doctor recovery, model catalogs, messaging and Web UI; it also sizes compaction payloads by serialized size and applies the configured timeout, and stops containerized Gateways sticking on stale locks after a crash. Five hours later v2026.11.12 followed, fixing a race where a second message sent mid-run could drop the first request's reply (#206412), keeping reused Codex workers from letting a stale notification finish a new turn (#206014/#206080), restoring first-encrypted-message delivery on Matrix after a Gateway restart, and making scheduled tasks stop reporting success when the model merely printed a tool call (#206441). It adds GPT-6.1 Terra support (#207047) and tightens credential boundaries — IMAP From checked against the sender allowlist, credential limits on assistant media URLs, and rejection of special-use IPv6 destinations.

**Why it matters:** Two stable agent-runtime releases inside seven hours is unusual, and the content is operational rather than cosmetic: concurrency correctness, truthful task outcomes and credential scoping are exactly the failure modes that bite long-running local agents. Anyone pinned to v2026.11.10 or earlier has a concrete, low-risk upgrade path.

- Source: OpenClaw release notes, v2026.11.11 — 2026-11-29T00:48:37Z — https://docs.openclaw.ai/releases/2026.11.11
- Source: OpenClaw release notes, v2026.11.12 — 2026-11-29T05:53:09Z — https://github.com/OpenClaw/OpenClaw/releases/tag/v2026.11.12
- Source: Freedom.Tech, "openclaw 2026.11.12" — 2026-11-29 — https://freedom.tech/posts/2026-11-29-openclaw-2026-11-12/

## AI security and governance

**No new major development was first disclosed in this window.** The in-window river was dominated by re-coverage of earlier events (see Coverage notes). The only new security-tagged records were retrospective.

**Two retroactive llama.cpp CVE records logged — both already fixed**
*Event date: NVD published 2026-11-28 (date only, no time; an AI-CVE river dated them 2026-11-29)*

NVD recorded CVE-2026-138094 (numeric-truncation in `ggml_acc_impl`, CVSS 4.8 MEDIUM, local-only, affects llama.cpp through 0.6.0, fixed in 0.7.0) and CVE-2026-138092 (integer overflow in `ggml_roll`, CVSS 4.8 MEDIUM, local-only, affects through 0.8.0, fixed in 0.9.0). Both are VulDB-enriched, local-attack-only entries for bugs patched multiple releases ago; neither represents a new exposure for anyone on llama.cpp 1.x.

**Why it matters:** A hygiene note for anyone pinned to a pre-0.9.0 build. No active exploitation, no KEV addition and no severity change was reported in-window.

- Source: NVD, CVE-2026-138094 — published 2026-11-28 — https://nvd.nist.gov/vuln/detail/CVE-2026-138094
- Source: NVD, CVE-2026-138092 — published 2026-11-28 — https://nvd.nist.gov/vuln/detail/CVE-2026-138092

### Also noted
- UBTech's Walker S3 industrial humanoid was reported Nov 29 by IT Home with 2,070 TOPS onboard compute and a 59.3 kg frame; the underlying reveal dates to Nov 26, specs are vendor-reported, and it sits outside the core model/agent scope — https://aigc.news/events/walker-s3-2026-11-29-c1df0690/
- Tencent set a Nov 30 unveiling for its Chatterfly voice assistant in a Nov 29 report — a scheduled teaser, not a release — https://aigc.news/

### Just missed the window
- **DeepSeekMath-V2 (released Nov 27, ~2h before the window opened):** Apache-2.0, 685B MoE on a DeepSeek-V3.2-Exp-Base, 5/6 problems at IMO 2025 gold level and 118/120 on Putnam 2024, using a self-verifying generator/verifier/meta-verifier stack. Coverage spiked Nov 28 around 15:00 EST, just outside the window — https://aiweekly.co/alerts/deepseek-ships-math-v2-first-open-weight-imo-gold-model

### Coverage notes
- **Verified count:** 3 new in-window items (one open-source software update, one engine-housekeeping bundle, one two-release agent-runtime event) plus one "Just missed" footnote. This is a thin 14-hour overnight window; the brief is short by design, not padded.
- **Dedupe gate:** ~12 candidates were suppressed as already reported or out-of-window. Largest: the 24KB assembly-OS Qwen3 story (already in the ledger as `bare-metal-qwen06-54pct` on 11-26); Simon Willison's code-driven-illustrations post (logged 11-28 17:00); DeepSeekMath-V2 and the AISI monitor study (events Nov 27 and Nov 23); Google's 110K-GPU SpaceX lease, US Army nine-base RFP, LAUSD Google-AI block and Robbyant's LingBot open-source (all disclosed before 17:00 EST Nov 28); Wells Fargo agent-liability terms (effective Nov 24).
- **Dead ends / limitations:** Reddit's community lane was unavailable (anonymous Atom feed HTTP 404 plus a 429 throttle). The web-search backend intermittently returned no results, so discovery leaned on timestamped rivers and direct fetches. A Cloud Security Alliance write-up of CVE-2026-99312 (KVM/AMD guest-to-host RAM exposure in AI-agent sandboxes) and a Nature piece on the "AI cracked encryption" rumour both 404'd on fetch — two strikes each, logged and not chased. NVD's two CVE pages carry date-only publication stamps, so their in-window status is inferred from an aggregator rather than an exact timestamp. No index was confirmed down.
