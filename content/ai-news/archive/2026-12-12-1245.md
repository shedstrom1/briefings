# AI News Briefing — Sat Dec 12, 2026 (07:00–12:00 EST): Thin Window, 0 New Substantive Disclosures

**Window:** 2026-12-12 07:00 → 12:00 EST (5-hour Saturday-morning stretch; END = fire time, START = previous 07:00 fire).

**TL;DR**
- Thin window: **no new, first-disclosed AI-model / agent-tooling / AI-security-and-governance items** landed in-window that aren't already in the reported ledger or outside it. Verified substantive-new count: **0**.
- The week's majors — OpenAI GPT-6.3 Astra (Dec 11), Trump NSPM-19 cyber memo (Dec 11), Anthropic "Model 7" Risk-Report upgrade (Dec 10), Maryland AI-attack state of emergency (Dec 11), DeepSeek $250B Shanghai-IPO report (Dec 10) — were reported by prior fires or fall outside the window; the ledger dedupe gate suppressed ~15 already-reported candidates.
- Only genuine in-window activity was routine inference-engine housekeeping (llama.cpp / vLLM / SGLang commits — see below) plus minor self-published Show-HN tools on the HN river.

## Models and local inference
- **No new open- or closed-weight model release was first disclosed in-window.** Recent open-weight drops — Amazon Ergo (Dec 1), Qwen4-35B-A3B (Dec 4), Kakao Kanana-2-o-1.3b (Dec 11), Cloudflare Clef 2 (Dec 11) — are all ledgered or out-of-window.
- **Also noted — inference-engine commits (verified via GitHub; in-window Dec 12 12:05–16:59 UTC; no versioned release tag):** llama.cpp 5 commits — llama4 RoPE-pattern/all-RoPE layout fix (#33758), ggml-et alloc-size fix (#34292), Hexagon norm-GLU mm fusion (#34467), HIP signed-Q8 preservation (#33585), RDNA3 mmf cutoff 8→14 columns (#34229); vLLM 7 commits — Hopper batch-invariant matmul fallback (#67376), GLM indexer key-norm compile fix (#58979), OOV multimodal logprobs (#66083), sampler ones-tensor perf (#71490), DeepSeek-V4 prefill JIT fix (#72578), ROCm skinny-GEMM→libtorch-stable (#70002), structured-outputs first-token fix (#71180); SGLang 5 in-window commits (titles not pulled). Ollama quiet (no release since v0.40.22, Dec 5). *Local-inference note:* the RDNA3 mmf and ROCm skinny-GEMM work is relevant to AMD-based local boxes; the llama4 RoPE and Hexagon fusion commits extend local model support. No runtime upgrade is warranted this window (no release tag landed).

## Agent tools
- **No new agent-framework/tooling release was first disclosed in-window.** The HN community river surfaced only minor self-published Show-HN projects ("agent-hardware" virtual-peripheral testing for agents; "Agent Instincts" judgment reflexes for coding agents — both 1–3 points, self-published), which are not lead-worthy and were not independently verified beyond their repos.

## AI security and governance
- **No new AI-security or governance disclosure was first disclosed in-window.** The in-window Techmeme/HN flow was re-coverage of ledgered stories (NSPM-19, Anthropic Risk Report / "Model 7", Maryland AI-attack emergency, NSA-encryption briefings, Copyright-Office stopgap, soft-nationalization) or out-of-window Dec 9–11 items (NIST SI RMF 2.0 draft Dec 9; Commerce quantum-computing export rule Dec 11; White House industry-funded AI-safety-institute review Dec 11; OECD AI-at-work survey Dec 11). None are re-listed, per the ledger rule.

## Coverage notes
- **Verified substantive-new items: 0** (counting unit: first-disclosed in-window events). Stated, not padded.
- **Ledger dedupe:** ~15 candidates suppressed as already-reported — NSPM-19; Anthropic Risk Report / Model 7; Maryland AI-attack emergency; OpenAI Q4-revenue / GPT-6.2-Astra / IPO-optimism; GPT-6.3 Astra; Newsom AI EO; cryptography-letter; Copyright-Office stopgap provision; soft-nationalization; NSA-billions / DOD-$2B; Google–Mercor pause; Kanana-2-o-1.3b; Cloudflare Clef 2; OpenClaw v2026.12.10 + Codex rust-v0.177.3; Inkling 2 Mini Base. A further ~10 candidates were out-of-window (Dec 9–11) and correctly **not** backfilled — NIST SI RMF 2.0; OECD AI-at-work survey; OpenAI hardware-reveal delay to 2027; White House safety-institute review; Commerce quantum-export rule; ACE Music v1 Flash (open-weight local music model, Dec 11); Chainalysis/Gen Labs; Huawei Ascend 1M-shipment milestone; DeepSeek $250B IPO; Texas ERCOT grid delays.
- **Dead ends / limitations:** Reddit community lane was 403-blocked on both `reddit.com/r/LocalLLaMA/new.json` and `old.reddit.com` (captcha / firecrawl gateway) — walked via the HN river instead. HN river (search_by_date, in-window) parsed in full; it yielded only minor self-published tools. This is a genuine 5-hour Saturday stretch; no major US AI disclosure is expected inside it.
- **No "Just missed the window" footnotes this run** — the out-of-window items are ≥1 day old (not near-misses), and backfilling them would stretch the sacred window.
