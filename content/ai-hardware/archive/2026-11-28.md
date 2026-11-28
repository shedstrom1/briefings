# AI Hardware & Local Models Brief — Heretic archived; RDNA3.5 WMMA and Qwen4 kernels land overnight

**Window:** 2026-11-27 17:45 EST → 2026-11-28 07:45 EST (previous fire → this fire; new-items-only, event-date anchored). A weekend overnight window: vendor silicon PR was thin, so the verified items come from the community-tool, quant, and inference-stack lanes.

**TL;DR**
- **Heretic is finished.** The maintainer of the canonical open-weight abliteration tool posted "Farewell," archived the repo, and named no successor — a real change for the community uncensoring/quant ecosystem.
- **llama.cpp merged native RDNA3.5 WMMA few-row MMQ** (#32224): Qwen3.8-27B Q4_K_M on a Radeon 8060S went 70.2 → 92.7 tok/s (1.32×) on the 8-row speculative-verify batch.
- **vLLM added DeepSeek-V3 routing to x86 int4/int8 MoE experts** so LFM2.5-24B-A2B runs on an AMX Xeon with no GPU, plus FP8 QSA for Qwen4-Exp and Inkling-2 expert GEMMs on Rubin SM107.
- **SGLang fused the Qwen4-Exp hyper-connection norm on MI355X** and added a one-token answer-on-prefill path; TensorRT-LLM merged a one-kernel Kimi K3.1 MoE tail at TP8.
- **An overnight quant wave** brought persona-neuron steering spins of Qwen3.5-4B, Tenet Unslop-v3 MoE ladders, and a 270M FunctionGemma on-device function-caller.

## Community spins and quantizations

**Heretic's maintainer ends the project and archives the repository** — Event date: Nov 28, 2026 (issue opened 05:21 EST).
Philipp Emanuel Weidmann (p-e-w) posted a "Farewell" issue saying his journey has ended and that he is archiving the repo in its current, high-quality state to stop issue and PR spam. He deliberately names no successor and suggests contributors organize on Discord or Matrix and decide whether to continue without him. Heretic is the best-known abliteration tool for stripping refusals from open-weight models, and its output underlies a large share of the community's "heretic"/uncensored quants; the post reached the HN front page (260 points).
**Why it matters:** The tool that seeds a large slice of the uncensored-spin ecosystem now has no named maintainer — forks and coordination are left to the community, and downstream quant series that depend on Heretic-derived checkpoints lose their upstream.
**Local inference:** This is local-model tooling, not a model; Heretic-derived GGUFs of Qwen3.5-4B/27B, Gemma-4, Ling-3.2-air and GLM-5.3 run on 8–32 GB consumer cards or Apple Silicon.
Source: GitHub issue #601, "Farewell" — 2026-11-28 05:21 EST — https://github.com/p-e-w/heretic/issues/601
Source: HN thread (260 points) — 2026-11-28 06:42 EST — https://news.ycombinator.com/item?id=50676672

**Overnight quant ladder: persona-neuron steering, Tenet Unslop-v3, and edge function-calling** — Event date: Nov 27–28, 2026 (21:07 EST → 07:01 EST).
mradermacher pushed imatrix GGUF tiers of drjoshcsimmons's "persona-neuron" Qwen3.5-4B spins (Infatuation, Narcissist, Mystic) — mechanistic-interpretability/steering models that steer persona through specific neurons — alongside a full ladder of mr-andrey-isachenko's Tenet agentic MoEs (26B on Inkling-2, 30B on GLM-4.7, 35B on Qwen3.6; Unslop-v3, Apache-2.0), abliteration spins of gemma-4-12B-it and Ling-3.2-air (MIT), a Latvian Inkling-2-Mini tier, and a 270M FunctionGemma fine-tune for on-device function calling. bartowski added a Qwen3.5-4B CalibForge VLM ladder.
**Why it matters:** Neuron-level persona steering is a distinct alternative to RLHF/DPO fine-tunes for local models, and the Tenet ladder brings fresh agentic MoEs to the 24 GB-and-under crowd within hours of their bases.
**Local inference:** The 4B personas and 270M FunctionGemma fit in roughly 1–4 GB (phone, Pi, or CPU-only); the Tenet 26–35B MoEs land in the IQ2/IQ4 range (~14–24 GB), suitable for a single 24 GB card or 32 GB Apple Silicon; the Inkling-2-Mini tiers span the usual ~8–27 GB GGUF range.
Source: HF mradermacher/Qwen3.5-4B-Persona-Infatuation-GGUF — 2026-11-27 21:41 EST — https://huggingface.co/mradermacher/Qwen3.5-4B-Persona-Infatuation-GGUF
Source: HF mradermacher/Tenet-30B-A3B-GLM4.7-Unslop-v3-i1-GGUF — 2026-11-28 02:28 EST — https://huggingface.co/mradermacher/Tenet-30B-A3B-GLM4.7-Unslop-v3-i1-GGUF
Source: HF mradermacher/kritha-functiongemma-270m-finetuned-GGUF — 2026-11-27 21:07 EST — https://huggingface.co/mradermacher/kritha-functiongemma-270m-finetuned-GGUF
Source: HF bartowski/openharness_Qwen3.5-4B-CalibForge500-E5-20261125-GGUF — 2026-11-27 20:34 EST — https://huggingface.co/bartowski/openharness_Qwen3.5-4B-CalibForge500-E5-20261125-GGUF

## Inference software and benchmarks

**llama.cpp: native RDNA3.5 WMMA few-row MMQ lands** — Event date: Nov 28, 2026 (merged 07:27 EST).
PR #32224 adds `mul_mat_q_few_wmma`, a separate kernel built on the RDNA3 16×16×16 int8 WMMA for Q4_K/Q5_K/Q6_K/IQ4_NL, tuned on a Radeon 8060S (gfx1151, ROCm 7.2). On Qwen3.8-27B UD-Q4_K_M the 8-row batch — the shape of a 7-draft speculative-verify pass — went 70.2 → 92.7 tok/s (1.32×); other batch sizes were roughly flat. The same window merged #33186 (expand Inkling-2 tau after embeddings), #32983 (TP can assign data to a single device), and #33157 (agent-prompt rework).
**Why it matters:** It is a native WMMA path for RDNA3.5 consumer APUs aimed squarely at speculative-decode verification, the batch shape local multi-draft setups spend most of their time in.
**Local inference:** Targets Radeon 8060S / Strix Halo-class iGPUs on ROCm 7.2; the 27B Q4_K_M test fits in ~16–24 GB.
Source: GitHub PR #32224 — 2026-11-28 07:27 EST — https://github.com/ggml-org/llama.cpp/pull/32224
Source: GitHub PR #33186 — 2026-11-28 05:09 EST — https://github.com/ggml-org/llama.cpp/pull/33186
Source: GitHub PR #32983 — 2026-11-28 07:26 EST — https://github.com/ggml-org/llama.cpp/pull/32983

**vLLM: DeepSeek-V3 routing for x86 MoE, FP8 QSA for Qwen4-Exp, Inkling-2 on Rubin** — Event date: Nov 27–28, 2026 (00:21 EST → 05:46 EST).
PR #69889 adds DeepSeekV3 routing (sigmoid + e_score_correction_bias + grouped top-k) to the x86 int4/int8 CPU MoE backends, so LFM2.5-24B-A2B W8A8/W4A16 now loads and runs on an AMX Xeon Platinum 8592+ with no GPU; 5-shot GSM8K was 0.8500 (W8A8) and 0.8275 (W4A16) against 0.8375 for BF16. #70349 moves Qwen4-Exp's QSA attention to FP8 Q with an FP8 KV cache; #70185 enables Inkling-2 expert GEMMs on Rubin SM107; #70253 supports 16-token verify windows for fused GDN MTP.
**Why it matters:** CPU-only MoE inference gains a mainstream router, and the Qwen4-Exp / Inkling-2 serving paths shift toward FP8 on both current and next-generation NVIDIA silicon.
**Local inference:** #69889 is CPU-only (AMX Xeon) for LFM2.5-24B-A2B — roughly 24 GB at W8A8, ~12–14 GB at W4A16; the SM107/Rubin items are datacenter-class (not consumer 16 GB hardware).
Source: GitHub PR #69889 — 2026-11-28 02:14 EST — https://github.com/vllm-project/vllm/pull/69889
Source: GitHub PR #70349 — 2026-11-28 04:53 EST — https://github.com/vllm-project/vllm/pull/70349
Source: GitHub PR #70185 — 2026-11-28 05:46 EST — https://github.com/vllm-project/vllm/pull/70185
Source: GitHub PR #70253 — 2026-11-28 00:21 EST — https://github.com/vllm-project/vllm/pull/70253

**SGLang: fused Qwen4-Exp hyper-connection norm on MI355X, one-token answer-on-prefill** — Event date: Nov 27–28, 2026 (23:44 EST → 04:59 EST).
PR #48648 folds the per-branch RMSNorm and inject GEMV into the hyper-connection mix in FlyDSL for Qwen3.8-Flash-Next decode (≤128 rows, gfx950/MI355X), holding GSM8K at 96.3% versus 96.6% unfused. #53321 answers a one-token PD request on prefill alone; #52743 adds a TLX kernel backend for AMD; #53659 replays all-beam decode batches as CUDA graphs. The wider overnight wave covered NPU, diffusion and Rust-frontend hardening.
**Why it matters:** AMD's ROCm path keeps gaining decode-specific kernel fusion for the same architectural motifs (hyper-connections, attention residuals) now showing up in locally runnable models.
**Local inference:** #48648 is MI355X/gfx950 datacenter; one-token PD and CUDA-graph beam search apply to any NVIDIA GPU, and these FlyDSL fusion patterns typically migrate down to consumer RDNA cards over subsequent releases.
Source: GitHub PR #48648 — 2026-11-28 04:51 EST — https://github.com/sgl-project/sglang/pull/48648
Source: GitHub PR #53321 — 2026-11-28 04:59 EST — https://github.com/sgl-project/sglang/pull/53321
Source: GitHub PR #52743 — 2026-11-28 01:22 EST — https://github.com/sgl-project/sglang/pull/52743
Source: GitHub PR #53659 — 2026-11-27 23:44 EST — https://github.com/sgl-project/sglang/pull/53659

**TensorRT-LLM: one-kernel Kimi K3.1 MoE tail and MiniMax-M3 sparse KV offload** — Event date: Nov 27–28, 2026 (18:29 EST → 07:33 EST).
PR #22967 merges a one-kernel fused MoE tail for up to 8 tokens at TP8 for Kimi K3.1; #22410 adds MiniMax-M3 sparse KV offload; #22663 moves MegaMoE SM107 generation-phase defaults onto the decode scheduler; #22587 captures VisualGen transformer blocks as CUDA graphs with Cache-DiT. The wave also reworked per-rank KernelBuilder/autotuner builds.
**Why it matters:** Continues the vendor-optimizer trend of collapse-to-one-kernel decode tails and explicit KV offload — the same techniques local serving engines adopt a few releases later.
**Local inference:** These targets are Blackwell/Rubin-class datacenter, not 16 GB consumer cards; the fused-tail and KV-offload patterns are what eventually filter into single-GPU local stacks.
Source: GitHub PR #22967 — 2026-11-27 18:29 EST — https://github.com/NVIDIA/TensorRT-LLM/pull/22967
Source: GitHub PR #22410 — 2026-11-28 02:33 EST — https://github.com/NVIDIA/TensorRT-LLM/pull/22410

## Model releases

No new base open-weight checkpoint was first disclosed inside this window; the in-window arrivals are the community spins listed above. No closed release with local/quantization or hardware-sizing relevance landed in the window either.

## AI hardware and silicon

No new vendor silicon disclosure landed in this weekend overnight window — the overnight hardware feeds were dominated by Black Friday pricing and gaming-CPU leaks. The only in-window silicon item is a rumor, listed below; it has no AI-silicon/NPU angle and is not treated as a lead.

**Also noted**
- Intel Razor Lake-S 12 P-core die leak — 120 MB bLLC, four low-power E-cores (16 total), ~140 mm² on Intel 18A-P, 2028, Core Ultra 5000 / LGA1954; an update on the previously reported Razor Lake line, but no NPU or AI-silicon claim. (VideoCardz, 06:57 EST) — https://videocardz.com/newz/intel-reportedly-preparing-razor-lake-s-cpu-with-12-p-cores-and-120mb-of-cache

## Just missed the window

- A 24 KB pure x86-64 assembly OS (asm-llm-os.elf) that boots Qwen3-0.6B in 74–94 ms and beat native llama.cpp by 31–54% on an EPYC 7642 (1/4/8/16 threads). The project was shared on Nov 25 (pre-window) and picked up by Tom's Hardware in-window; disclosed before the window, so footnoted once here and never again. (Tom's Hardware, 2026-11-28 07:00 EST) — https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster

## Coverage notes

- **Verified: 6 in-window items** (1 community-tool, 1 quant wave, 4 inference-stack merge waves), plus 1 just-missed footnote and 1 also-noted hardware rumor. Counted as underlying events, not articles; 20+ candidate pages across 8+ outlets were harvested, with ~40 GitHub PR merges inside the window.
- **Ledger dedupe: 12 candidates suppressed as already reported** (Razor Lake-AX MoP/MoB, RDNA5 Linux 7.5, LFM3-1.7B-Looped GGUF, China-AI-PCB, TSMC ADK, Kioxia GP2, Inkling-2-Mini base/Unsloth GGUF, Ternary-Bonsai-2.5, DaisyRose-27B, Ling-3.2-air, LingSante-3.1-air-VL, Mellum2.1 GGUF); no previously-used "just missed" footnote was re-raised.
- **Out-of-window exclusions:** Google DeepCrossAttention (research blog dated Nov 23, resurfaced on HN in-window — event date governs), Kioxia/NVIDIA SCADA SSD-HBM expansion (Nov 26), Intel Moon Lake die (pre-window 08:11 EST Nov 27).
- **Dead ends / limits:** Reddit both lanes returned HTTP 404 this run (search.rss and .rss listing) per the skill's two-strike rule; the HF trending HTML page failed to fetch, so trending was read through the Hub API; DuckDuckGo returned intermittent "No results found"; several Tom's URL guesses 404'd until the exact-headline search resolved the canonical link; the ComfyUI search query returned a 422.
