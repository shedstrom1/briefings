# AI Hardware & Local Models Brief — 2026-12-31 12:46 EST

Window: **2026-12-31 07:45 EST → 2026-12-31 12:46 EST** (previous fire → helper-verified now; UTC 12:45 → 17:46). New items only; original disclosure dates and the `reported.md` ledger govern.

## TL;DR

- **Lead — SGLang’s SM120 NVFP4 MoE fix is directly relevant to RTX 5060 Ti-class hardware.** It guards paged/host-expert routing and a zero-slot shared-memory bug; the PR includes an RTX 5060 Ti smoke test and review reports of patched behavior on RTX PRO 6000 and RTX 5090.
- **A stable inference wave landed:** llama.cpp **v1.3.0** and Unsloth **v0.1.945-beta** add host-offload, context, and hardware-specific performance changes. SGLang also merged tuned A100 Qwen4 MoE configs and a Blackwell MiniMax NVFP4 KV-index optimization.
- **Local model options expanded:** Agnes 3.1 Flash received day-0 GGUF conversions, DreamLite2 received an Apple-silicon MLX port, and IteraCompute published MXFP4 and NVFP4 Gemma 4 26B-A4B checkpoints. Hardware fit ranges from Apple Silicon/mobile to 24 GB consumer GPUs and 128 GB unified-memory systems.
- **Community benchmark:** Nightwatch reports **70–80 tokens/s** on a 24 GB M4 Mac mini using Qwen3.6-35B-A3B Q2, Splash, and the Pi harness for scoped coding work; these are author-reported results, not a quality evaluation.
- **No new hardware/silicon event was verified in this window.** Several tempting articles were pre-window re-coverages and were excluded rather than padded into the brief.

## AI hardware and silicon

**No verified new hardware or silicon items in the window.**

High-NA curvilinear interconnects and GIGABYTE AI TOP ATOM coverage were reviewed but excluded because the underlying disclosures predate this window; see Coverage notes.

## Model releases

**SupraLabs releases Supra2.7-Nano, a from-scratch hybrid research base trained on an RTX 5060 Ti**

Event date: **2026-12-31 14:57:27 UTC** (HF `createdAt` and initial commit; weights followed at 15:03:13 UTC).

Supra2.7-Nano has **498,512 parameters** and an 8-layer 7:1 hybrid architecture: seven Mamba-3 SSM layers and one Qwen3 attention layer, with a byte-level tokenizer. The card says it was trained from scratch for about two hours (61,035 steps) on one **RTX 5060 Ti 16 GB**, using Apache-2.0 weights. It is a research base, not an instruction-tuned assistant, and the card explicitly warns that it is not suitable for reliable text generation.

**Why it matters:** this is a small but concrete architecture/data-mix experiment with a directly relevant consumer-GPU training story; it is not a general-purpose local model release.

**Local inference:** approximately 2 MB of BF16 weights; runs on an RTX 5060 Ti 16 GB or CPU, but only for research architecture experiments.

Source: SupraLabs, “Supra2.7-Nano,” HF `createdAt` 2026-12-31T14:57:27Z — https://huggingface.co/SupraLabs/Supra2.7-Nano  
Source: SupraLabs model API and commit history, initial commit 2026-12-31T14:57:27Z, weights commit 2026-12-31T15:03:13Z — https://huggingface.co/api/models/SupraLabs/Supra2.7-Nano and https://huggingface.co/api/models/SupraLabs/Supra2.7-Nano/commits/main

## Community spins and quantizations

**Update on previously reported Agnes 3.1 Flash: day-0 GGUF conversions with vision and MTP**

Event date: **Preyazz `createdAt` 2026-12-31 14:36:25 UTC**, initial release commit 14:41:53 UTC; **analogalok `createdAt` 14:41:47 UTC**, weights commit 14:54:05 UTC. The base Agnes-AI/Agnes-3.1-Flash weights were created at 09:49:16 UTC and were already reported in the 07:45 edition; only this new packaging phase is counted.

Preyazz provides IQ4_XS (**33.3 GiB**) and Q4_K_M (**36.1 GiB**) packages plus F16/BF16 vision encoders. Its card reports roughly 23 GiB of MoE weights in VRAM with a 10.5 GiB host-resident n-gram table, KLD 0.0286/0.0340 versus Q8_0 for the two formats, and full 1M-context operation on 128 GB unified memory at about 40.2 tokens/s at 1M tokens. analogalok provides a stock-mainline Q4_K_M package (**35.08 GiB**) with cached-MoE serving options for 24 GB and 8 GB cards when host RAM is available.

**Why it matters:** this makes the previously reported large Agnes Flash model usable in more local GGUF workflows while preserving vision and Multi-Token Prediction. One packager needs a small converter patch; the other targets recent mainline llama.cpp. The memory and speed figures are community measurements, not independently reproduced benchmarks.

**Local inference:** 24–32 GB GPU class with 32–64 GB host RAM for cached/offloaded MoE serving; 128 GB unified memory for the reported full 1M-context setup. A 16 GB RTX 5060 Ti is not a full-residency fit.

Source: Preyazz, “Agnes-3.1-Flash-GGUF,” HF `createdAt` 2026-12-31T14:36:25Z — https://huggingface.co/Preyazz/Agnes-3.1-Flash-GGUF and https://huggingface.co/api/models/Preyazz/Agnes-3.1-Flash-GGUF  
Source: analogalok, “Agnes-3.1-Flash (GGUF — Stock Mainline llama.cpp),” HF `createdAt` 2026-12-31T14:41:47Z — https://huggingface.co/analogalok/Agnes-3.1-Flash-GGUF and https://huggingface.co/api/models/analogalok/Agnes-3.1-Flash-GGUF  
Source: Agnes-AI base model API, `createdAt` 2026-12-31T09:49:16Z — https://huggingface.co/api/models/Agnes-AI/Agnes-3.1-Flash

**DreamLite2 gets a native Apple-silicon MLX port with measured M5 Max timings**

Event date: **2026-12-31 14:05:39 UTC** (HF `createdAt`; weights commit 14:07:23 UTC). The underlying ByteDance/DreamLite2 repository was created on **2026-12-30**, so only the new MLX packaging/running phase is in-window.

VisualInference supplies Mobile and Base BF16 MLX weights, a local runner, and benchmark files: approximately **2.30 GB for one variant or 3.07 GB for both**. The card reports M5 Max median image times of **0.228 s for Mobile at 1024×1024** with fast attention (0.303 s original) and **1.592 s for Base** (1.831 s original). The weights use a custom layout rather than standard ComfyUI checkpoints, and the model weights remain **CC BY-NC 4.0 / noncommercial**.

**Why it matters:** this is a concrete on-device image-generation option for Apple Silicon, with reproducible timings and no PyTorch or Diffusers runtime requirement; it is a port of an existing model, not a new base release.

**Local inference:** Apple silicon running MLX; M5 Max was the measured device, with roughly 2.3 GB for Mobile or 3.1 GB for both variants before examples.

Source: VisualInference, “DreamLite2 MLX,” HF `createdAt` 2026-12-31T14:05:39Z — https://huggingface.co/VisualInference/DreamLite2-MLX and https://huggingface.co/api/models/VisualInference/DreamLite2-MLX  
Source: ByteDance base model API, `createdAt` 2026-12-30T12:01:33Z — https://huggingface.co/api/models/ByteDance/DreamLite2

**IteraCompute publishes OCP MXFP4 Gemma 4 26B-A4B for 24 GB consumer GPUs**

Event date: **2026-12-31 17:39:39 UTC** (HF `createdAt`; validated checkpoint upload commit 17:43:01 UTC).

This is a structurally verified **OCP MXFP4 compressed-tensors W4A16, group-32** quantization of Google’s Gemma 4 26B-A4B. The card reduces the checkpoint from **48.07 GiB BF16 to 14.58 GiB (−69.7%)**, while preserving the vision tower, MoE routers, embeddings, and norms in BF16. Its reported **19.009 dB mean weight-reconstruction SQNR** is a weight-only metric; the card explicitly says GPU serving quality still needs separate validation.

**Why it matters:** it is a concrete 4-bit route to run the 26B-A4B vision-language MoE on one consumer GPU, but the 16 GB RTX 5060 Ti does not have enough headroom for the stated target.

**Local inference:** one **24 GB-class GPU** (RTX 3090/4090/L4 or compatible Blackwell/ROCm setup) with vLLM compressed-tensors; not a 16 GB card.

Source: IteraCompute, “gemma-4-26B-A4B — OCP MXFP4,” HF `createdAt` 2026-12-31T17:39:39Z — https://huggingface.co/IteraCompute/gemma-4-26B-A4B-MXFP4 and https://huggingface.co/api/models/IteraCompute/gemma-4-26B-A4B-MXFP4  
Source: Google base model API — https://huggingface.co/api/models/google/gemma-4-26B-A4B

**IteraCompute publishes NVFP4 Gemma 4 26B-A4B for Ampere through Blackwell**

Event date: **2026-12-31 17:03:34 UTC** (HF `createdAt`; validated checkpoint upload commit 17:07:01 UTC).

The NVFP4 variant uses **W4A16, group-16, FP8 E4M3 block scales plus an FP32 global scale**, reducing the same 48.07 GiB BF16 checkpoint to **15.29 GiB (−68.2%)**. It reports **20.467 dB mean weight-reconstruction SQNR**, again with the explicit caveat that this is not an end-to-end serving-quality benchmark.

**Why it matters:** NVFP4 gives vLLM/Marlin users another 4-bit option for the Gemma 4 MoE, but actual quality and KV-cache headroom must be tested on the target card.

**Local inference:** one **24 GB-class GPU** across Ampere/Ada/Hopper/Blackwell with vLLM Marlin; not a 16 GB RTX 5060 Ti deployment without additional validation.

Source: IteraCompute, “gemma-4-26B-A4B — NVFP4,” HF `createdAt` 2026-12-31T17:03:34Z — https://huggingface.co/IteraCompute/gemma-4-26B-A4B-NVFP4 and https://huggingface.co/api/models/IteraCompute/gemma-4-26B-A4B-NVFP4  
Source: Google base model API — https://huggingface.co/api/models/google/gemma-4-26B-A4B

## Inference software and benchmarks

**Lead: SGLang guards the SM120 NVFP4 MoE fast path for paged experts and zero-slot batches**

Event date: **PR #60357 merged 2026-12-31 14:33:16 UTC** (opened 2026-12-22; only the in-window merge is counted).

The PR adds dispatch guards for paged host experts and router-weight placement, fixes the fake custom-op signature, and moves zero-slot expert/count reads inside the active-route guard to remove uninitialized shared-memory access. The author compiled the SM120 kernels with zero spill stores/loads and ran an **RTX 5060 Ti** smoke test with all routes dropped, producing exact zero output without a CUDA error. Review comments also report patched tests passing on RTX PRO 6000 and RTX 5090 after failures on mixed resident/host-expert routing.

**Why it matters:** this is a correctness fix for NVFP4 MoE serving with host/offloaded experts, not merely a speed tweak. It is directly relevant to SM120 consumer and workstation cards, although the large error figures in review comments are community tests rather than a controlled upstream benchmark.

**Local inference:** NVIDIA **SM120**, including RTX 5060 Ti, RTX 5090, and RTX PRO 6000, for NVFP4 MoE with paged/host experts.

Source: SGLang PR #60357, merged 2026-12-31T14:33:16Z — https://github.com/sgl-project/sglang/pull/60357 and https://api.github.com/repos/sgl-project/sglang/pulls/60357

**llama.cpp v1.3.0 is a stable release with disk-backed MoE caching and broader local-model support**

Event date: **release published 2026-12-31 14:33:09 UTC**; previous stable v1.2.0 was published 2026-12-16.

The release notes add a disk-backed host MoE-cache tier with warmup and automatic fitting, mapped-file sparse-KV offload, BF16 activations, persistent server prompt caching, shared-prefix/preemption scheduling, and support for models including NemoChonk Nano/Flash, Muse Glimmer 1.5, GLM-5.4, MiniCPM-o 5.5, Granite Docling V2, and HY4 Flash DFly2. It also updates ggml to v1.4.0 and adds backend-specific CUDA, HIP, Metal, Vulkan, OpenCL, SYCL, and WebGPU changes. The tag is the in-window event; individual model-support PRs bundled in the release are not counted as separate new disclosures.

**Why it matters:** host-tier MoE caching and sparse-KV offload can change what fits on integrated-memory and memory-constrained machines, while the stable tag gives local users a single release to adopt.

**Local inference:** CPU/GPU backends including integrated-memory systems and host-offload setups; no single tokens/sec claim is made in the release notes.

Source: ggml-org, “llama.cpp v1.3.0,” published 2026-12-31T14:33:09Z — https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0 and https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/v1.3.0  
Source: previous stable v1.2.0 API, published 2026-12-16T10:52:54Z — https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/v1.2.0

**Unsloth v0.1.945-beta adds 131K Qwen4 context on 12 GB NVIDIA cards and more hardware-specific speedups**

Event date: **release published 2026-12-31 13:18:42 UTC**; previous v0.1.944-beta was published 2026-12-30.

The release highlights up to **131,072 tokens** of Qwen4 context on 12 GB NVIDIA GPUs with at least 48 GB system RAM, prompt reads **1.23–1.45× faster** on 12 GB NVIDIA Linux systems with 32 GB RAM, and Qwen4 UD-Q4_K_M long-chat reads **3–8× faster** on 16 GB Radeon GPUs under Windows. It also claims Muse Glimmer 1.5 replies **2.2× faster** on a 24 GB RTX 40 card also running a display under Linux, plus NemoChonk prompt-read and training improvements. These are release-author measurements, not independent benchmarks.

**Why it matters:** the context increase and prompt-read changes make longer local Qwen4 sessions more practical on small cards without changing the weights; the Radeon and display-sharing claims are platform-specific.

**Local inference:** 12 GB NVIDIA + 48 GB RAM for 131K context; 12 GB NVIDIA + 32 GB RAM for the Linux prompt-read claim; 16 GB Radeon Windows and 24 GB RTX 40 Linux for the respective author-reported gains.

Source: Unsloth, “Creative Studio Fixes + Faster Qwen4,” published 2026-12-31T13:18:42Z — https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta and https://api.github.com/repos/unslothai/unsloth/releases/tags/v0.1.945-beta  
Source: previous release v0.1.944-beta API, published 2026-12-30T13:15:14Z — https://api.github.com/repos/unslothai/unsloth/releases/tags/v0.1.944-beta

**SGLang adds tuned A100 MoE configs for Qwen4-35B-A3B**

Event date: **PR #57186 merged 2026-12-31 14:23:20 UTC** (opened 2026-12-11; earlier tuning work is not a separate event).

The config-only PR adds six BF16 Triton 3.8.0 fused-MoE configurations for **A100-SXM4 80 GB and 40 GB**, covering TP=1/2/4 and E=256 models including Qwen4-35B-A3B. Every configuration was filtered so it is no slower than the default on the tested routing distributions. On a 2× A100-80 GB streaming test, the author reports prefill-heavy throughput rising from **14,486.5 to 17,036.3 tokens/s (+17.6%)**, mean TTFT falling from **2,011.8 to 1,426.6 ms (−29.1%)**, and end-to-end latency falling **15.0%**.

**Why it matters:** this removes a default-config fallback penalty for A100 users serving Qwen4 and related E=256 MoE models; the result is hardware- and workload-specific, not a consumer-GPU claim.

**Local inference:** NVIDIA **A100-SXM4 40/80 GB**, TP=1/2/4, BF16 Qwen4-35B-A3B and related E=256 MoE models.

Source: SGLang PR #57186, merged 2026-12-31T14:23:20Z — https://github.com/sgl-project/sglang/pull/57186 and https://api.github.com/repos/sgl-project/sglang/pulls/57186

**SGLang vectorizes MiniMax NVFP4 KV-index stores on Blackwell**

Event date: **PR #63407 merged 2026-12-31 14:39:10 UTC** (opened 2026-12-31 02:39:42 UTC).

The PR replaces scalar loads, integer divisions, software FP8 conversions, and byte-at-a-time scale stores with vectorized loads, hardware PTX conversions, fast modulo/division, and packed coalesced stores for the MiniMax NVFP4 KV-index writer. It reports **99/99 bit-exact parity tests** and B200 kernel-latency improvements of up to approximately **2.3×** across the tested shapes.

**Why it matters:** this reduces KV-cache write overhead for MiniMax NVFP4 serving on Blackwell; the measurements are kernel-level author benchmarks, not an end-to-end tokens/sec guarantee.

**Local inference:** NVIDIA **B200 / SM100/SM103** running MiniMax NVFP4 with the affected KV-index path; datacenter rather than consumer hardware.

Source: SGLang PR #63407, merged 2026-12-31T14:39:10Z — https://github.com/sgl-project/sglang/pull/63407 and https://api.github.com/repos/sgl-project/sglang/pulls/63407

**SGLang adds non-expert LoRA support to MAGI-2 diffusion models**

Event date: **PR #63132 merged 2026-12-31 17:28:08 UTC** (opened 2026-12-30). The MAGI-2 base model predates this window; only the software support is new.

The PR adds merged and dynamic non-expert LoRA execution for MAGI-2 Base, Preview, and Refiner, including per-modality adapters, tensor-parallel slicing, multi-LoRA stacking, FP8/NPU dynamic-only guards, and explicit rejection of MoE expert/router targets. The author reports MI350X verification and **181 passing checks** in the final merge run.

**Why it matters:** this enables serving-time and post-training LoRA updates for a local video-generation stack without requiring expert/router adapters; it is a software capability update, not a new MAGI-2 weight release.

**Local inference:** MAGI-2 Base/Preview/Refiner on AMD MI350X/ROCm or compatible NVIDIA setups, with large-GPU memory requirements for the base models.

Source: SGLang PR #63132, merged 2026-12-31T17:28:08Z — https://github.com/sgl-project/sglang/pull/63132 and https://api.github.com/repos/sgl-project/sglang/pulls/63132

**Nightwatch benchmarks a practical Qwen3.6 + Splash + Pi setup on consumer Macs**

Event date: **RSS `pubDate` 2026-12-31 13:59:34 UTC**; HN item **51132881** was submitted at 14:04:36 UTC.

Nightwatch reports **70–80 tokens/s** on a 2024 Mac mini with an **M4 CPU and 24 GB RAM**, using Splash desktop, the Pi coding harness, and Qwen3.6-35B-A3B at Q2 quantization for simple coding and refactoring. It reports 13–15 GB of system memory use and 10–20 GB of disk writes per day; a 2025 MacBook Air with M4 and 16 GB managed about **25 tokens/s** with roughly 8 GB used. The author explicitly frames the result as a supplement for scoped work, not a replacement for frontier subscriptions, and does not provide a systematic output-quality evaluation.

**Why it matters:** this is a useful real-world data point for local coding on consumer Apple hardware, but the model is older than Qwen4 and the throughput numbers are author-reported rather than independently reproduced.

**Local inference:** Apple M4 with 24 GB or 16 GB unified memory, Splash/LM Studio Metal runtime, Q2_K_XL main model plus DFlash2 draft; author-reported throughput.

Source: Nightwatch Cybersecurity, “Good Enough Local Inference on Mac,” RSS `pubDate` 2026-12-31T13:59:34Z — https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/ and https://wwws.nightwatchcybersecurity.com/feed/  
Source: HN item 51132881, created 2026-12-31T14:04:36Z — https://hn.algolia.com/api/v1/items/51132881

## Also noted

No additional items were promoted. The HN neuro-symbolic microkernel Show HN and SGLang #63403 were reviewed but left out for the evidence reasons in Coverage notes.

## Coverage notes

- **Verified count:** **12 report units** — 6 inference software/release/merge items, 1 community Mac benchmark, 1 new research base model, and 4 community quantization/port items. **0 hardware/silicon items and 0 “Just missed the window” footnotes.**
- **Ledger dedupe:** **5 candidate groups suppressed** as already reported or repeat-footnoted: 3 exact/near-exact ledger matches (Agnes 3.1 Flash/Pro base, Xing4.1 family, and the Nouveau/NVK driver benchmark) plus 2 repeat missed-footnote families (GIGABYTE AERO/ATOM re-coverage and GEEKOM CES 2027). Agnes was retained only as an explicitly labelled update on the earlier base release; no repeat `missed:` footnote was added.
- **Window and phase exclusions:** High-NA curvilinear interconnects were originally disclosed at IEDM on **2026-12-14**, so the Tom’s Hardware 2026-12-31 article is re-coverage. GIGABYTE AI TOP ATOM 64 GB was originally announced **2026-11-10**. DreamLite2’s base weights are **2026-12-30**; only its new MLX port is included. Kandinsky3D-geo (Dec 25), Mundus Dev (Dec 28), and Xing4.1-Flash (Dec 30) were not treated as new in-window base releases.
- **Not promoted after inspection:** UraionLabs/Uraion-2.0-35B and its GGUF repository were upload-in-progress skeletons with no model weights at fetch. AiLabsPython/Noxara-2.5-Pro has weights but its card says independent-specialist training was not performed and initialization is bit-identical to the base. isasarica/Atlas had artifacts but gated commit history was unavailable and its card carried an older date. SGLang #63403 landed a kernel with no serving caller, so it was not counted as a serving-performance improvement; reverted SGLang PRs were excluded.
- **Coverage limitations and dead ends:** VideoCardz’s feed was blocked, and the GEEKOM Panther Lake teaser could not be resolved to a fetchable article after homepage/raw-link and exact-headline attempts. Reddit r/LocalLLaMA’s anonymous feed returned HTTP 404 after the rate-limit wait. TechPowerUp RSS supplied date-only discovery entries, not exact in-window timestamps. The HN neuro-symbolic microkernel Show HN was not promoted because it covers five fictional scenarios with author-only compliance claims.
- **Research breadth:** Tom’s Hardware feed, VideoCardz river/article, TechPowerUp archive and RSS, ServeTheHome, The Register Atom, Techmeme river, OpenWeights, LLM-stats, vendor/MLCommons searches, a **910-record in-window Hugging Face createdAt sweep**, GitHub merged-PR and release sweeps, HN Algolia, and the Reddit attempt. Lead stories were read in full: llama.cpp and Unsloth release notes, SGLang PRs #57186/#60357/#63407/#63132, the Nightwatch article/RSS/HN item, and the included HF cards/API/commit histories. Where no independent outlet covered an item, only primary or community sources are cited; author-reported numbers are labelled as such.
