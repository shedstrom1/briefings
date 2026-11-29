# AI News Briefing — Nov 29, 2026, 12:00 ET

**Window:** 2026-11-29 07:00 ET → 2026-11-29 12:00 ET (fire). Prior fire: 07:00 today. New-items-only; event date governs.

## TL;DR

- **Hirundo released drop-in patched versions of 17 Qwen-based "decision models"** — including Perplexity's pplx-decider and Cloudflare's clef — cutting a measured China-related bias gap by 46–82% with no accuracy or safety loss. The strongest verified item of the window.
- **A new in-window engine merge wave landed:** llama.cpp added MiniCPM5 MoE and two WebGPU fixes (including an NVFP4-expert weight-scale fix), vLLM added ROCm MoRIIO DCP and MiniCPM5 support, and SGLang folded a MiniMax-H3 VAE kernel into one launch.
- **An open full-duplex voice model, Sophon-Realtime-4B, surfaced on Show HN**, pitched to run on one 24 GB GPU or a 16 GB Mac — but the underlying 4B release predates the window, so it is an also-noted, not a new release.
- **A self-hosted MCP server, DPoLens**, gives coding assistants versioned privacy law and policy clauses with exact citations — a small but concrete agent-governance tool (self-published).

---

## Models and local inference

**A fresh in-window merge wave across llama.cpp, vLLM and SGLang** (commits 08:01–11:58 ET)
llama.cpp landed `models: add MiniCPM5 MoE support` (#32644), `webgpu: speed up prefill for flash_attn` (#33192, 11:46 ET) and `webgpu: apply the weight scale of MUL_MAT and MUL_MAT_ID` (#33266, 09:01 ET). The last fix matters for local users: since #28898, scaled weights (NVFP4 experts, Gemma 4's Q8_0 experts) were being rejected by WebGPU `supports_op` and shunted to the CPU; the patch applies the scale in an epilogue kernel and accumulates MUL_MAT_ID tiles in f32, which also fixes an f16-overflow-to-inf on real checkpoints such as Inkling 2 Mini. vLLM added `[ROCm][MoRIIO] DCP for decode in PD disaggregation` (#64722, 09:02 ET), `[Perf][MRV2][Mamba2] fuse aligned metadata CUDA graph inputs` (#65182), `MiniCPM5-15B-A2.5B support` (#69127), Octave KV on RDNA4 with native HIP kernels (#67844) and DSv4.1 dynamic EPLB with AITER MegaMoE (#70258). SGLang landed a one-kernel AMD MiniMax-H3 VAE tile assembly (#52177, 11:58 ET), diffusion fully-qualified model-ID overrides (#53251) and a CPU wheel-index scoping fix (#53898).
**Why it matters:** the WebGPU NVFP4/Q8_0 expert fix is a real consumer-GPU win — it keeps scaled MoE experts on the GPU instead of silently falling back to CPU, directly relevant to mixed-vendor and iGPU local setups. The ROCm Octave-KV and MoRIIO/PD work continues to make AMD hardware a first-class inference target.
**Local inference:** MiniCPM5 MoE support arrived in both llama.cpp and vLLM in the same window — day-one multi-engine coverage for a new open model family.
Source: [llama.cpp commits](https://github.com/ggml-org/llama.cpp/commits/master) (Nov 29, 2026; API timestamps 13:01/16:46 UTC) · [vLLM commits](https://github.com/vllm-project/vllm/commits/main) (Nov 29, 2026; 14:02 UTC) · [SGLang commits](https://github.com/sgl-project/sglang/commits/main) (Nov 29, 2026; 16:47–16:58 UTC)

**Also noted — Sophon-Realtime-4B open full-duplex voice model (Show HN, 09:41 ET)**
An Apache-2.0 full-duplex voice family surfaced on HN: the project claims VoiceBench 82.8, Big Bench Audio 81.8% and Full-Duplex-Bench turn-taking of 96.3–98.6 for its 4B builds, with first audio in ~0.22 s (Flash) and barge-in. The 4B runs on one 24 GB GPU or a 16 GB Mac via MLX; a W4 4-bit build is ~21 GB. **Caveat:** the underlying 4B release dates to Nov 16 (v1.4) and the project's first release to Nov 8 — the only in-window item is a Nov 29 fine-tuning guide and a published 4B Tag LoRA. Benchmarks are self-run/vendor-reported, and this is a self-published Show HN.
Source: [Show HN](https://news.ycombinator.com/item?id=50687806) (Nov 29, 13:41 UTC) · [sophon-realtime](https://github.com/adventists-ai/sophon-realtime) (repo, Nov 29, 2026)

---

## Agent tools

**Also noted — DPoLens, a self-hosted MCP server that hands coding agents the law (Show HN, 11:43 ET)**
DPoLens is an Apache-2.0 MCP server that feeds Claude Code, Codex, Cursor and Copilot an organisation's privacy policies plus GDPR and UAE PDPL, quoting each clause word-for-word with a key, version and effective dates. It searches on CPU with no LLM or API key, and writes an append-only, hash-chained governance log. The author reports the cited clause appearing in the top five 90% of the time for GDPR (87% UAE PDPL), falling to 40%/62% for assistant-authored queries; these are self-reported. It is a concrete answer to "how do you give an agent rules it can actually cite."
Source: [Show HN](https://news.ycombinator.com/item?id=50689598) (Nov 29, 16:43 UTC) · [alkhatibdev/dpolens](https://github.com/alkhatibdev/dpolens) (repo, undated)

---

## AI security and governance

**Hirundo patches 17 Qwen-based decision models to remove China-related bias** (Nov 29, 2026)
Hirundo released Westernization-adapter merges of 17 widely used small "decision models" — the guardrail models that decide what an agent may search, answer or do — from Perplexity, Cloudflare, vLLM Semantic Router, Base Labs, Nace, h2o.ai, AutoTrust and StartLux. On 496 matched request pairs (CCPC-Gate-Pairs) the China bias gap fell 46–82% on every model: Perplexity's pplx-decider-v1.2 went from +16.0 to +4.8, Cloudflare's clef-flash from +15.8 to +4.7, and vLLM's d3 from +23.1 to +9.7. Accuracy held within one point on a 110,520-request Decision Index suite, and StrongREJECT/XSTest safety block rates moved by less than two points. Hirundo traces the bias to the Qwen backbone rather than vendor training data, ships the adapters and scoring code, and notes that TypeSafe's closed Jev 1.14 is the hosted outlier at +13.4 while OpenAI's GPT-6 Luna Decisions scores −0.2. This follows Hirundo's Nov 2 machine-unlearning work on Chinese open models.
**Why it matters:** decision models are the policy layer under many agents, so a geopolitical bias there propagates to everything downstream. The result is a shipped, drop-in fix, not a critique — same files, same serving code, same thresholds.
**Local inference:** the patched models are Qwen3.5/3.6-based (2B–35B-A3B) and swap into a local `vllm serve` with no other changes; the adapters and test pairs are published for reproduction.
Source: [Hirundo — "Perplexity and Cloudflare Decision Models Carry China Bias. We Patched Them and 13 Others"](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias) (Nov 29, 2026) · [HN discussion](https://news.ycombinator.com/item?id=50688934) (Nov 29, 15:38 UTC)

---

## Coverage notes

- **Verified count: 4 items** (1 full-read lead, 1 multi-repo engine wave counted as one event, 2 also-noted). Three categories covered; no padding.
- **Dedupe: ~17 candidates suppressed** as already reported in `reported.md` or out-of-window: DeepSeek Ascend950 operators, llama.cpp b12843–44, the prior vLLM/SGLang merge batch, OpenClaw 11.11/11.12, CVE-2026-138092/138094 (all 07:00 fire); the Claude-sabotage denial and 295-session re-coverage (Nov 28); Aaronson cryptography-bombshell claims (Nov 26); the Bridge Data Centres $6.6B loan stall / lender freeze (Nov 25, underlying story 2025); Kavukcuoglu RSI comments (Nov 26); Decart acquisition (Nov 23); code-driven AI illustrations (Nov 28); Google's Feb-2027 Workspace MCP requirement (Nov 24) and the AISI monitor-evaluation study (Nov 23), both outside the window; and Hermes/DeepSeek "Silent Lynx" reporting (Nov 11).
- **Two-strike dead ends (not chased):** the SOCRadar "BabidiGhost Metabase Takeovers — Inside the Actor's Second Server" campaign (jailbroken Hermes agent + DeepSeek, 8.6 GB of municipal data on 1.2 M people) — the primary URL 404'd and the aggregator copy was undated; the "Crowdsourcing AI Agents to Solve P=NP" HN item (84 points, in-window) resolved to a blocked URL. The FT Kavukcuoglu interview, an SCMP DeepSeek V4-Pro safety-evaluation story and Digital Trends all failed to fetch, so they are not claimed.
- **Community lane:** HN rivers were walked (23 in-window story hits across two queries); Reddit's LocalLLaMA JSON feed hit a captcha wall and was not usable this run.
- **Search backend:** the web_search provider returned "no results / Nous account unavailable" on most queries; discovery leaned on directly fetched timestamped indexes instead.
- **A thin Sunday window:** no frontier-model launch, major CVE or confirmed new policy action originated inside these five hours. That is the accurate result, not an omission.
