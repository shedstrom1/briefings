# AI Hardware & Local Models Brief — December 25, 2026

Window: 2026-12-25 12:46 EST → 17:45 EST (previous completed fire 12:46; scheduled 12:45 slot).

**TL;DR**
- llama.cpp merged an Adreno OpenCL optimization for Qwen4 prefill and narrow matmuls: +24.5% pp512 on Adreno X2-90, with smaller decode gains.
- SGLang enabled Hopper KL-VAE fast paths, cutting FLUX.2-klein 2048px end-to-end latency 5.329% on one H200; Mamba-cache and DFlash fixes also landed.
- Chatporteur v0.3.0 adds images, dictation, LoRA adapters and a local API to Mistral 5 Nano/Flash on a 48 GB Mac.
- Community uploads include a 24 GB Mac Nano assembly (34 tok/s at 125K context, quality unmeasured), a 3.67 GB Ling-3.3 DSpark drafter, and a 1.10 GB Senbonzakura LFM3 Q4_K_M.

## AI hardware and silicon

No verified new hardware/silicon item in this window.

## Model releases

No new base-weight model release verified in this window.

## Community spins and quantizations

**MoScale Mistral 5 Nano 95B on a 24 GB Mac — update on previously reported NemoChonk-Nano family (ledger: `nemochonk-mistral5-nano-flash`)**
Event: 2026-12-25 16:15:06 EST (Hugging Face createdAt 21:15:06 UTC).
A new GGUF assembly keeps the trunk in memory and streams 1–2 bit routed experts from SSD. The card reports 34.0 tok/s at 125K context with 11.5 GB of experts resident on an M5 MacBook Pro with 24 GB, and 30.2 tok/s at 247.4K context. It requires the custom `nano-24gb` Splash branch and `get_experts.py`; the quality loss from the low-bit experts has not been measured.
**Why it matters:** This is a hardware-fit experiment for a 95B MoE on a 24 GB Mac, not a drop-in stock llama.cpp or LM Studio result.
**Local inference:** 24 GB Apple Silicon Mac, approximately 18 GB engine memory with 11.5 GB of experts resident; custom engine required.
Source: Hugging Face model card and API (createdAt 2026-12-25T21:15:06Z) — https://huggingface.co/MoScale/Mistral-5-Nano-95B-Uncensored-24GB-Mac and https://huggingface.co/api/models/MoScale/Mistral-5-Nano-95B-Uncensored-24GB-Mac

**V3sr Ling-3.3-flash DSpark drafter GGUF — update on previously reported Ling-3.3-flash recipes (ledger: `ling-3.3-flash-recipes`)**
Event: 2026-12-25 13:24:12 EST (Hugging Face createdAt 18:24:12 UTC).
A new standalone three-layer MoE + MLA DSpark speculative drafter GGUF for inclusionAI/Ling-3.3-flash, converted through chonk.cpp with schema validation. Q4_K_M is 3.67 GB and is recommended for a 24 GB single GPU; Q8_0 is 6.37 GB and BF16 is 11.98 GB. Pair it with `V3sr/Ling-3.3-flash-chonk-GGUF` using `--spec-type draft-dspark`.
**Why it matters:** A small drafter can add speculative decoding to a 24 GB-class local setup without loading the full model as the draft.
**Local inference:** Q4_K_M 3.67 GB, recommended 24 GB single GPU; pair with the main Ling GGUF.
Source: Hugging Face model card and API (createdAt 2026-12-25T18:24:12Z) — https://huggingface.co/V3sr/Ling-3.3-flash-dspark-chonk-GGUF and https://huggingface.co/api/models/V3sr/Ling-3.3-flash-dspark-chonk-GGUF

## Inference software and benchmarks

**llama.cpp Adreno OpenCL optimization for Qwen4 prefill and narrow matmuls**
Event: 2026-12-25 16:19:29 EST (merged 21:19:29 UTC).
PR #35464 routes Qwen4-35B-A3B's 260×8192 hyper-connection projections and narrow q4_0/q5_0 weights to tuned OpenCL kernels, using split-K, per-column GEMV and SSM_CONV tiling. On Adreno X2-90, Q4_0 `llama-bench -fa 1` median of three rounds: pp512 409.7 → 510.0 tok/s (+24.5%), pp512 at d4096 123.1 → 128.6 (+4.5%), and tg128 29.69 → 30.33 (+2.2%). Adreno 850 microbenchmarks show SSM_CONV up to 11.5× and MUL_MAT up to 5.9×; the author reports unchanged accuracy in KL/perplexity checks.
**Why it matters:** This improves prefill and speculative verification on Adreno without changing model weights, directly affecting Snapdragon X2/Adreno local inference.
**Local inference:** Adreno X2-90, 850 and 840 OpenCL; Qwen4-35B-A3B Q4_0. No consumer-VRAM claim is made in the PR.
Source: llama.cpp PR #35464, merged 2026-12-25T21:19:29Z — https://github.com/ggml-org/llama.cpp/pull/35464 and https://api.github.com/repos/ggml-org/llama.cpp/pulls/35464

**SGLang Hopper KL-VAE fast paths for FLUX.2-klein**
Event: 2026-12-25 16:40:32 EST (merged 21:40:32 UTC).
PR #61591 lowers SM90 gates for vectorized conv-bias and wide-head attention and adds 8192×8192 tile selection with an OOM fallback. On one NVIDIA H200 SXM, FLUX.2-klein-4B at 2048×2048 had full HTTP E2E median latency of 1,393.82 → 1,319.54 ms (-5.329%); the decoding stage fell from 166.55 → 93.10 ms (1.79×). At 1024×1024, E2E latency fell 3.252%. Peak VRAM was 28,279 MiB.
**Why it matters:** This brings Hopper local image generation closer to Blackwell fast paths while preserving the exact-quality mode.
**Local inference:** One NVIDIA H200 SXM SM90 with 143.8 GiB HBM3e; peak 28.3 GB, so this is not a 16 GB-card configuration.
Source: SGLang PR #61591, merged 2026-12-25T21:40:32Z — https://github.com/sgl-project/sglang/pull/61591 and https://api.github.com/repos/sgl-project/sglang/pulls/61591

**Chatporteur v0.3.0 for Mistral 5 Nano and Flash on a 48 GB Mac**
Event: 2026-12-25 17:28:41 EST (GitHub release published 22:28:41 UTC).
The release adds images, dictation, LoRA adapters, a local OpenAI/Anthropic API, longer context (about 270,000 tokens on a 48 GB Mac), and faster Flash long-prompt reads (about 45 seconds for three pages versus more than three minutes earlier). On the author's M4 Pro test prompt, Nano writes about 54 tokens/s and Flash about 9 tokens/s; only 48 GB Macs were tested. The README lists Nano at 36.1 GiB installed/40 GiB free disk and Flash at 99.4 GiB/110 GiB.
**Why it matters:** This turns Mistral 5 Nano/Flash into a usable local Mac app with multimodal input and an agent API, rather than only a benchmark.
**Local inference:** Apple Silicon Mac with 48 GB unified memory; Nano needs 40 GiB free disk and Flash 110 GiB, with experimental SSD streaming for Flash.
Source: Chatporteur v0.3.0, published 2026-12-25T22:28:41Z — https://github.com/blaneart/chatporteur/releases/tag/v0.3.0 and https://api.github.com/repos/blaneart/chatporteur/releases/tags/v0.3.0
Source: Show HN, 2026-12-25T22:35:29Z — https://news.ycombinator.com/item?id=51054669

### Also noted

- **SGLang Mamba host-slot reclaim** — Event: 2026-12-25 14:11:22 EST (PR #57437 merged 19:11:22 UTC). The fix reclaims duplicate Mamba host slots after HiCache load-back, preventing eviction of the only copy of an ancestor. The author reports output-throughput improvements on MI350X TP1 with Qwen3.5-0.8B but explicitly says the measurements do not isolate the eviction change. **Why it matters:** host-memory cache correctness under pressure. **Local inference:** MI350X/HiCache host-memory path, not a consumer-GPU claim. Source: https://github.com/sgl-project/sglang/pull/57437 and https://api.github.com/repos/sgl-project/sglang/pulls/57437
- **SGLang DFlash grouped-convolution startup fix** — Event: 2026-12-25 13:45:40 EST (PR #61380 merged 18:45:40 UTC). The fix addresses an `AttributeError` after #60271 removed `DFlashGroupedConv.fused`, affecting Muse Spark, Kimi-K3.1, GLM-5.3 and LiLiCorr, and restores server startup on NVIDIA B300/H100 and AMD. **Why it matters:** unblocks DFlash deployments. **Local inference:** DFlash on B300/H100 and AMD; no new VRAM requirement. Source: https://github.com/sgl-project/sglang/pull/61380 and https://api.github.com/repos/sgl-project/sglang/pulls/61380
- **Senbonzakura LFM3-1.7B GGUF** — Event: 2026-12-25 17:43:01 EST (Hugging Face createdAt 22:43:01 UTC). A new GGUF ladder for the abliterated LFM3-1.7B includes Q4_K_M 1.10 GB, Q5_K_M 1.26 GB, Q8_0 1.85 GB and F16 3.47 GB, with 262K context. The card reports full-model harmful refusal of 0.6% versus 21.4% for the original and mean drift of 0.135 nats; Q4_K_M harmful refusal is 1.2%, but the other quantized copies were not measured. **Why it matters:** a small local model with explicit fidelity caveats. **Local inference:** Q4_K_M 1.10 GB, runnable through llama.cpp, Ollama or LM Studio on CPU or a small GPU. Source: https://huggingface.co/senbonzakura-ai/LFM3-1.7B-Senbonzakura-Abliterated-GGUF and https://huggingface.co/api/models/senbonzakura-ai/LFM3-1.7B-Senbonzakura-Abliterated-GGUF

## Coverage notes

- Verified count: **8 report units** (5 full items and 3 also-noted items); 0 new base-weight releases and 0 hardware/silicon items.
- Ledger dedupe count: **2 exact candidates suppressed as already reported** — `the1905/Muse-Glimmer-1.5-30B-Unbound-NVFP4-GGUF` and `Scientist42/gemma-4-26B-A4B-it-mtp-dpace-v3-bal65k-Q4_0-GGUF`, both present in the 12:46 ledger.
- Pre-window re-coverages excluded and not counted as items or footnotes: Rogue v0.1.1 (published 2026-12-24 21:43 UTC), Cloudflare TEPD (2026-12-23), Atlas (version 1.0 four days earlier), VideoCardz AI 6000 (13:30 GMT) and GMKtec (12:46 GMT).
- SuperBolt's dual-GB10 card was not counted: its benchmark JSON is dated 2026-12-22 and its hardware summary shows RTX 3090/5090 rather than the claimed 2× GB10 setup.
- Discovery used Techmeme, Tom's Hardware, TechPowerUp, ServeTheHome, The Register, VideoCardz, Phoronix, HN Algolia, Hugging Face createdAt pagination through skip=1200, and GitHub PR/release APIs. Routine HF uploads were not individually verified. Reddit's anonymous feed returned HTTP 404; SemiAnalysis timed out; the NVIDIA newsroom URL returned 404; AMD's latest newsroom item was December 18. No independent outlet coverage was found for the GitHub/HF items beyond the Chatporteur HN post; primary sources are cited.
