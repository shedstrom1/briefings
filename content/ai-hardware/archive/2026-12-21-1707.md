# AI Hardware & Local Models Brief

**Window:** 2026-12-21 08:16 → 14:34 EST (previous fire → this fire)
**Verified items:** 5 report units (1 lead release, 4 inference-software waves) + 1 also-noted community item. No new AI silicon, GPU, or base-model releases fell in this window.

## TL;DR

- **Strata 0.2.37** shipped mid-morning with a fleet-wide Qwen4-35B-A3B speedup table: up to 2.58× on an RTX PRO 6000, 3.72× prefill on an Arc Pro B70, and 128K–1M-context multi-slot runs verified bit-exact.
- **llama.cpp** nightlies b13576–b13581 added `--kv-offload-dir` for sparse-attention K/V in a mapped file and DFlash 2 cleanup.
- **SGLang** landed an SM100/SM103 JIT MXFP4 prefill MoE kernel for Kimi-K3.1 and native Amazon-FAR Ora support; **vLLM** unified NVFP4 linear-kernel selection and added ModelOpt NVFP4 routed-expert support for Amazon Ergo.
- **Unsloth Studio** extended KV-tail lending to 16 GB CUDA/ROCm cards and dropped the DSpark drafter for a 24 GB DeepSeek-V4.1-Flash expert-first plan.
- **Olivares AI** appeared on Hacker News as a Linux server hosting local models (Ollama/vLLM/llama.cpp) beside coding CLIs.

## Inference software and benchmarks

### Strata 0.2.37 — Qwen4-35B-A3B fleet-wide performance release

**Event date:** 2026-12-21, published 13:16 EST

Strata 0.2.37 is a performance, long-context, and concurrency release for Qwen4-35B-A3B across NVIDIA CUDA (Blackwell through Pascal plus DGX Spark GB10), AMD HIP (RDNA4/RDNA3/RDNA3.5/RDNA2), Intel Arc SYCL (Battlemage), and Apple Silicon. Headline author-measured gains include RTX 5090 `struct_long` decode 900.6 → 1,210.2 tok/s (+34.4%) and 32K prefill 18,132 → 24,576 tok/s; RTX PRO 6000 plain/DF2 writing 91.1/174.5 → 234.6/414.3 tok/s (2.58×/2.37×); Arc Pro B70 4K/32K prefill 1,542/1,652 → 5,086/6,143 tok/s (3.30×/3.72×). Long-context soak runs claim 512K contexts at 15,535 PP / 596.1 TG on an RTX 5090 and C64 multi-slot at 721.4 tok/s aggregate, all with zero env vars, zero OOMs, and bit-exact DFlash 2 parity. New features include universal CPU-miss MoE spill across C1–C64, auto KV-spill with a 4-tier host-pin ceiling, and a `<23 GB` discrete-NVIDIA CPU-vision default reclaiming ~1.5 GiB VRAM.

**Why it matters:** This is the first Strata release in this window with a full cross-vendor measured table rather than single-rig claims, and the 12 GB WDDM unlock (RTX 5070 Compact-v3 CLI prefill 6.41×) directly affects the 12–16 GB class most local users run.

**Local inference:** Targets Qwen4-35B-A3B on 6 GB–96 GB NVIDIA GPUs, RDNA2–RDNA4 AMD, Arc B580/B70 32 GB, and Apple M1–M5 Max; 128K–1M contexts demonstrated on 12 GB cards with host-RAM spill.

Source: Strata release v0.2.37, published 2026-12-21 18:16 UTC (13:16 EST) — https://github.com/Niko1221/Strata/releases/tag/v0.2.37

### llama.cpp nightlies b13576–b13581 — sparse-attention K/V offload to a mapped file

**Event date:** 2026-12-21, builds 10:47–12:59 EST

The in-window nightly wave (b13576 at 10:47 EST through b13581 at 12:59 EST) includes a substantive change: `--kv-offload-dir` keeps the K/V of sparse-attention layers in a mapped file (#34174, committed 10:00 EST), alongside a token-aware Muse Glimmer/Spark chat parser (#35283), DFlash 2 redundant-copy removal (#35371), and Qwen3-ASR language handling in `/v1/audio/transcriptions` (#34309). The wave also carried routine UI/vocab fixes (DeepSeek digit splitting, AFMOE/SUPERBPE/TINY_AYA/LAGUNA pre-tokenization).

**Why it matters:** Sparse-attention models increasingly keep long contexts by evicting K/V; a mapped-file KV tier is the kind of offload primitive that lets 12–16 GB cards hold longer sessions without paging experts.

**Local inference:** llama.cpp targets CPU/GPU local inference on CUDA, Vulkan, Metal, OpenCL, and Hexagon; `--kv-offload-dir` benefits sparse-attention models on 8–24 GB cards with ample host RAM.

Source: llama.cpp releases b13576–b13581, published 2026-12-21 15:47–17:59 UTC (10:47–12:59 EST) — https://github.com/ggml-org/llama.cpp/releases/tag/b13581

### SGLang — SM100/SM103 MXFP4 prefill MoE kernel and Amazon-FAR Ora support

**Event date:** 2026-12-21, merges 13:31–13:34 EST

SGLang merged a JIT CUDA prefill routed-MoE kernel (`mxfp4_prefill_moe`) for SM100/SM103 targeting Kimi-K3.1 MXFP4 weights × MXFP8 activations, opt-in behind `SGLANG_USE_CUDA_MXFP4_PREFILL_MOE` (#59662, merged 13:31 EST). In the same hour it added native support for Amazon-FAR Ora, a real-time omni action model based on Qwen3.5-9B with Gated DeltaNet + full-attention VLM layers and a DFlash 2 drafter, covering all six official checkpoints (BF16/FP8/NVFP4, with and without the drafter) (#59852, merged 13:34 EST).

**Why it matters:** MXFP4 prefill is the path to running Kimi-K3.1-class MoE at decode-adjacent cost on Blackwell/Hopper-class parts, and Ora is the first Amazon robotics VLA with day-late (not day-0) SGLang support — the base checkpoints date to Dec 15.

**Local inference:** SGLang on SM100/SM103 GPUs (RTX 5090/PRO 6000, B300 class) for Kimi-K3.1; Ora 9B fits 16–24 GB cards at FP8/NVFP4.

Source: SGLang PR #59662, merged 2026-12-21 18:31 UTC (13:31 EST) — https://github.com/sgl-project/sglang/pull/59662
Source: SGLang PR #59852, merged 2026-12-21 18:34 UTC (13:34 EST) — https://github.com/sgl-project/sglang/pull/59852

### vLLM — NVFP4 linear-kernel selection by activation key; Ergo NVFP4 routed experts

**Event date:** 2026-12-21, merges 13:08–14:06 EST

vLLM merged a refactor making NVFP4 linear kernels selectable by activation quant key, matching the MXFP4/MXFP8 selectors and rejecting unsupported weight×activation schemes (#74257, merged 14:06 EST). Earlier in the window it added ModelOpt NVFP4 routed-expert support for NVIDIA's Amazon-FMR Ergo checkpoint, exposing expert IDs so per-expert RMSNorm can be applied before combining expert outputs (#74387, merged 13:08 EST).

**Why it matters:** Ergo is a 1.1T-class MoE whose NVFP4 checkpoint only becomes servable once the expert-norm path exists; the NVFP4 selector unification removes a class of silent mis-quantization in mixed-precision serving.

**Local inference:** vLLM on Blackwell-class GPUs (SM120/SM103) for Ergo NVFP4 and other ModelOpt checkpoints; 24 GB+ cards for single-GPU NVFP4 MoE serving.

Source: vLLM PR #74257, merged 2026-12-21 19:06 UTC (14:06 EST) — https://github.com/vllm-project/vllm/pull/74257
Source: vLLM PR #74387, merged 2026-12-21 18:08 UTC (13:08 EST) — https://github.com/vllm-project/vllm/pull/74387

### Unsloth Studio — 16 GB KV-tail lending and 24 GB DeepSeek-V4.1-Flash expert-first plan

**Event date:** 2026-12-21, merges 10:37 and 12:09 EST

Unsloth Studio extended `LLAMA_KV_LEND` KV-tail lending to the 16 GB class on CUDA and ROCm for Gemma 4 and Qwen4, measured on an RTX 5060 Ti 16 GB and an RX 9060 XT 16 GB (#24802, merged 10:37 EST). Separately, Studio now drops the 7.4 GiB DSpark drafter on a 24 GB card (RTX 4090, 252 GB RAM) in favor of an expert-first plan for DeepSeek-V4.1-Flash-1214 UD-IQ1_S, matching the existing 32 GB behavior (#24828, merged 12:09 EST).

**Why it matters:** Both changes target the exact hardware class most local users have — 16 GB and 24 GB cards — by trading drafter/draft overhead for expert residency and longer effective context.

**Local inference:** RTX 5060 Ti 16 GB / RX 9060 XT 16 GB for Gemma 4 and Qwen4; RTX 4090 24 GB + large host RAM for DeepSeek-V4.1-Flash-1214.

Source: Unsloth PR #24802, merged 2026-12-21 15:37 UTC (10:37 EST) — https://github.com/unslothai/unsloth/pull/24802
Source: Unsloth PR #24828, merged 2026-12-21 17:09 UTC (12:09 EST) — https://github.com/unslothai/unsloth/pull/24828

## Also noted

- **Olivares AI** — Show HN at 10:18 EST (story 50991787, 1 point): a single Go binary with a web console that runs unmodified coding CLIs (Claude Code, Codex, OpenCode, etc.) and local models (Ollama, vLLM, llama.cpp) on one Linux server, with encrypted provider keys and unprivileged namespaces. Local-inference relevance is real but thin; the post is author self-promotion with no benchmarks. Source: Hacker News, 2026-12-21 15:18 UTC (10:18 EST) — https://news.ycombinator.com/item?id=50991787

## Coverage notes

- **Verified count:** 5 report units + 1 also-noted item, all fetched and timestamp-verified inside the window (13:16–19:34 UTC). Zero hardware/silicon or base-model releases were verified in-window.
- **Ledger dedupe:** ~6 candidates suppressed as already reported (PALIT XTR Station 395/ELITE, qsa-glimmer-kvqsa, Unsloth v0.1.940-beta, nemosand v0.1.0, Electra-Micro GGUF, Muse-Glimmer EXL3 KFC — all from the 08:16 fire). Post-window items seen during the run (llama.cpp commits 19:44–20:15 UTC, vLLM #74770/#65233, HF lastModified 21:xx UTC) were excluded by the window rule.
- **Dead ends:** Basalt had only routine commits in-window (no release); HF `lastModified` sweep returned post-window churn only; HN `search_by_date` rejected the date-range parameters and was worked around with unfiltered date-ordered queries. No new footnotes this run.
