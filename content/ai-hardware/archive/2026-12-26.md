# AI Hardware & Local Models Brief — 2026-12-26 07:45 EST

Window: 2026-12-25 17:45 EST → 2026-12-26 07:45 EST (2026-12-25 22:45Z → 2026-12-26 12:45Z). New items only; the event date governs, not a later re-coverage.

## TL;DR

- **NemoChonk Nano gets two new MXFP4 GGUF tiers:** a 49.85 GiB Q8_0-XL and a 40.99 GiB IQ2_S, built on a 128 GB Strix Halo and targeting 1M context; the smaller tier is aimed at 48 GB GPUs or 64 GB systems.
- **Hy4.1 Flash gets an all-in-one uncensored pack:** a runtime refusal-control vector, DFly2.1 drafter, ExpertNet offload predictor, NVMe Engram streaming, and 1×/2×/4× 24 GB GPU presets.
- **Qwen4 gets two local-inference spins:** OXIL Lite is a 9.24 GiB preview for 16 GB Apple Silicon, while NumaroQ Basalt adds Blackwell NVFP4 and IQ tiers with explicit RTX 5060 Ti/5070 Ti/5080/5090 guidance.
- **Inference software moved on Intel and AMD:** llama.cpp enabled XMX ESIMD paths on Panther Lake/Wildcat Lake (PR benchmark: +46.1% at pp512), SGLang fused the gfx950 FP4 indexer/MLA KV path (+4.9% AgentX throughput), and vLLM/TensorRT-LLM merged Ergo and vision-encoder cache changes.

## AI hardware and silicon

**Just missed the window — ADATA AI Scaler / CES 2027 (original disclosure 2026-12-23)**

ADATA's official CES 2027 announcement, dated December 23, describes TRUSTA's AI Scaler Toolkit: enterprise SSDs and DDR5 RDIMM are combined with vLLM KV-cache offload to SSD, and a Strata-based XPG X701 workstation is said to run models larger than five times the GPU's memory by dynamically allocating GPU memory, DRAM, and SSD. The vendor's test note specifically used a single NVIDIA GeForce RTX 5060 Ti 16 GB on Ubuntu 24.04 to run Qwen3.8-Flash-Next (125B, approximately 85 GB) at more than 5× available VRAM. This is an out-of-window footnote, not a new in-window item; TechPowerUp re-covered it on December 26.

**Why it matters:** SSD-backed KV cache and memory tiering directly affect what fits on a 16 GB local-inference card, although the vendor numbers are internal tests and actual performance depends on the model and workload.

**Local inference:** RTX 5060 Ti 16 GB class; AI Scaler targets GPU memory + DRAM + SSD tiering, with vLLM KV-cache offload and a Strata workstation configuration.

Source: ADATA, “ADATA Showcases AI Innovations at CES 2027,” 2026-12-23, https://www.adata.com/us/news/1369/
Source: TechPowerUp, “ADATA Showcases AI Innovations at CES 2027,” re-coverage 2026-12-26, https://www.techpowerup.com/356127/adata-showcases-ai-innovations-at-ces-2027

No new in-window silicon, GPU, NPU, HBM, or workstation announcement was verified.

## Model releases

No new official open-weight base-model release was verified in the window. Official-organization sweeps found no new base checkpoint; the items below are community derivatives, fine-tunes, drafts, and quantizations.

## Community spins and quantizations

**NemoChonk-Nano-95B-A7B-Preview — two MXFP4 GGUF tiers (update on the previously reported NemoChonk-Nano family)**

Event: 2026-12-26 12:22:11 UTC (07:22:11 EST).

The new repository contains MXFP4-Q8_0-XL (49.85 GiB) and MXFP4-IQ2_S (40.99 GiB), built with llama.cpp b13468/b13526 on a 128 GB LPDDR5X AMD Strix Halo (Ryzen AI MAX+ 395, Radeon 8060S) running Windows 11. The 95B MoE model has about 7B active parameters per token, text and image input, and a native 1,048,576-token context. The card reports 59.8 GiB of GPU memory at 512K context for Q8_0-XL plus about 2.5 GiB for the projector, and 42.7 GiB at 64K for IQ2_S plus the projector; measured decode was 28 tok/s after a 600-token prompt, 25 at 64K, 21 at 262K, and 12.5 at 1.04M tokens on a 45 W performance limit.

**Why it matters:** This gives Strix Halo/Windows users a long-context MXFP4 option and a smaller IQ2_S route for 48 GB GPUs or 64 GB systems. The measurements are author-reported, not an independent replication.

**Local inference:** 128 GB Strix Halo; IQ2_S is intended for 48 GB GPUs or 64 GB systems, while Q8_0-XL needs roughly 60–67 GB of GPU memory at long context.

Source: bitlamas/NemoChonk-Nano-95B-A7B-Preview-GGUF, first upload 2026-12-26 12:22:11 UTC, https://huggingface.co/bitlamas/NemoChonk-Nano-95B-A7B-Preview-GGUF

**Hy4.1-Flash-Uncensored — runtime refusal control plus offload and drafter pack (update on the previously reported Hy4.1-flash-GGUF+EXL3 line)**

Event: 2026-12-26 12:28:52 UTC (07:28:52 EST).

This all-in-one repository pairs unmodified Hy4.1-Flash GGUF sizes with a 42-layer rank-3 refusal-control vector (1.6 MB), a lossless DFly2.1 speculative drafter (908 MB), an ExpertNet offload predictor, and direct NVMe Engram streaming that the card says saves about 59 GB of system RAM. It includes 1×, 2×, and 4× 24 GB GPU launch presets. The card claims up to 160 tok/s on consumer 24 GB GPUs; its RTX 3090 table reports Maya-XS-8GB at 28.7 tok/s short generation and 34.8 tok/s at 256K on one card, 128.8/138.8 tok/s on two cards, and 115.0/160.0 tok/s on four cards.

**Why it matters:** The refusal vector can be enabled or disabled at runtime without changing weights, while NVMe Engram streaming and expert offload make the 224B MoE more practical on consumer rigs. These are author-reported results and require the custom Strata CUDA runtime (sm_86, sm_89, or sm_120).

**Local inference:** One 24 GB GPU plus 64 GB RAM and NVMe for Maya-XS-8GB or Maya-S; two or four 24 GB GPUs for full-VRAM configurations; 128 GB+ unified memory for the larger trunks.

Source: alesha-pro/Hy4.1-Flash-Uncensored, created 2026-12-26 12:28:52 UTC, https://huggingface.co/alesha-pro/Hy4.1-Flash-Uncensored

**Qwen4-OXIL-Lite — 9.24 GiB preview for 16 GB Apple Silicon (new spin on the previously reported Qwen4 quant line)**

Event: 2026-12-26 12:13:25 UTC (07:13:25 EST).

Preview v1 (FITQ 1.0) is a 9.24 GiB (9.92 GB) quantization of Qwen4-35B-A3B, with 256→136 routed experts, a 64-expert MTP head, teacher Forward-KL LoRA recovery, and QSA sparse-indexer optimization. The card targets 16 GB Apple Silicon Macs with OXIL ≥0.2.12 and reports 79.9–83.4 tok/s decode and 632–665 tok/s prefill on an M1 Max 64 GB, plus 51.6–53.3 tok/s at 267.9K context with +0.0 MB swap under 16 GB and 24 GB memory caps. It also reports HumanEval+ 65.2%, MBPP+ 67.5%, and MATH-500 52/100 on the first 100, while warning about high-reasoning loops and reduced quality in non-EN/FR/ZH languages.

**Why it matters:** This brings a 35B-A3B MoE into the 16 GB Mac class with long-context coding capability, but it is explicitly a preview with quality tradeoffs and a v2 upgrade in progress.

**Local inference:** 16 GB Apple Silicon M1–M6 with OXIL ≥0.2.12; the card reports about 7 GiB GPU residency plus mmap PLE under a 16 GB cap.

Source: oxil-engine/Qwen4-OXIL-Lite, created 2026-12-26 12:13:25 UTC, https://huggingface.co/oxil-engine/Qwen4-OXIL-Lite

**NumaroQ Basalt — seven Blackwell quantization tiers (update on the previously reported Qwen4 Basalt line)**

Event: 2026-12-25 22:48:13 UTC (17:48:13 EST).

NumaroQ provides single-file `.basalt` v2 quantizations of Qwen4-35B-A3B for Basalt v0.11.0+ on NVIDIA Blackwell sm_120: NVFP4, Q4_K_M, IQ4_XS, IQ3_S, IQ2_S, IQ2_XS, and IQ1_M. The files include the vision tower, RadixArk DFlash2 block drafter, Qwen4 MTP drafter, and an IQ4_NL n-gram table that can be streamed from SSD or kept in system RAM. On an RTX PRO 6000 Blackwell, the card reports NVFP4 at 34.25 GB with 16.88 GiB of expert VRAM, 38,248 tok/s prefill, and DFlash2 decode of 625.9/1,293.1/519.5 tok/s (convolution/structured/prose); Q4_K_M is 38.15 GB with 19.27 GiB of experts and −29.6% KLD versus the jesdga NVFP4 reference.

**Why it matters:** This gives Blackwell users several fidelity and size choices, including SSD-resident n-gram tables. The benchmarks are author-reported on the same RTX PRO 6000 setup.

**Local inference:** RTX PRO 6000/5090/4500 for NVFP4 or Q4_K_M; RTX 5070 Ti/5080 16 GB for IQ3_S or IQ2_S; RTX 5070 12 GB for IQ2_XS or IQ1_M.

Source: Numaro/Qwen4-35B-A3B-NumaroQ-Basalt, created 2026-12-25 22:48:13 UTC, https://huggingface.co/Numaro/Qwen4-35B-A3B-NumaroQ-Basalt

**Also noted — Gemma-4-31B-it-DSpine draft model**

Event: 2026-12-26 11:02:07 UTC (06:02:07 EST).

This is a DSpine adjacent-causal block-parallel speculative draft model for google/gemma-4-31B-it, distilled for dmlx native Metal (`is_dspine=1`) and compatible with the Tencent DSpine checkpoint contract. It uses five causal GQA layers, a code bridge with rank 512, head top-k 16, and block size 8, trained with two-pass distillation. The repository contains 2.85B BF16 parameters (about 5.70 GB total file size); the card does not provide throughput measurements.

**Why it matters:** A small draft model can reduce the cost of speculative decoding on Apple Silicon, but this is a new community draft rather than an independently validated speedup.

**Local inference:** Apple Silicon MLX/dmlx; 2.85B draft weights, approximately 5.7 GB.

Source: zouyee/gemma-4-31B-it-DSpine, created 2026-12-26 11:02:07 UTC, https://huggingface.co/zouyee/gemma-4-31B-it-DSpine

**Also noted — experimental Gemma-4-E4B LiteRT-LM conversion**

Event: 2026-12-26 12:26:15 UTC (07:26:15 EST).

This experimental conversion packages Gemma-4-E4B QAT int4 as a 4.79 GB LiteRT-LM file with int4 block-32 weights, int8 KV cache and official scales (224 MB at 8,192 context), plus an MTP drafter copied from the official litert-community model for a different weight version. The card says it passed only a short server-CPU test, measured about 1.45× letters per second with MTP, and has not been tested on a phone GPU.

**Why it matters:** It is an early edge/mobile packaging experiment, not a final or phone-validated release.

**Local inference:** LiteRT-LM on a server CPU or edge device; phone-GPU support is untested.

Source: suriem-apps/gemma-4-E4B-it-qat-mtp-kv8-TESTE-litertlm, created 2026-12-26 12:26:15 UTC, https://huggingface.co/suriem-apps/gemma-4-E4B-it-qat-mtp-kv8-TESTE-litertlm

## Inference software and benchmarks

**llama.cpp #35073 — XMX ESIMD enabled on Panther Lake and Wildcat Lake**

Merged: 2026-12-26 09:03:03 UTC (04:03:03 EST), commit `9835ebd`.

The PR adds `intel_gpu_ptl_h`, `intel_gpu_ptl_u`, and `intel_gpu_wcl` to the XMX supported-architecture list, enabling ESIMD XMX paths that were previously skipped on these Xe3 GPUs. On a Panther Lake-H 96 CU test system, the card reports Qwen3.6-35B-A3B UD-Q4_K_M pp512 improving from 655.59 to 958.05 tok/s (+46.1%), pp16/pp32 +34.8%, and tg64 +2.0%; all XMX-supported quant correctness tests passed.

**Why it matters:** This unlocks wide-batch GEMM, MMVQ, and fused Gate/Up GLU paths on Intel Panther Lake and Wildcat Lake iGPUs, directly affecting local inference on those platforms.

**Local inference:** Intel Panther Lake-H and Wildcat Lake Xe3 graphics using SYCL XMX; no additional VRAM requirement beyond the existing iGPU.

Source: ggml-org/llama.cpp PR #35073, merged 2026-12-26 09:03:03 UTC, https://github.com/ggml-org/llama.cpp/pull/35073

**vLLM #75274 — ROCm Ergo strided-q verification and warm-up fix**

Merged: 2026-12-26 12:37:51 UTC (07:37:51 EST), commit `9fb640b`.

The PR passes the strided q view to `amd_kernels verify_fp8kv`, avoiding a copy before each of 16 global-layer verification calls, and warms every power of two up to 64 requests so the 32–64-request combine is compiled before use on 256 CUs. The PR reports D32 step p50 of 27.644→27.524 ms and D8 of 15.024→14.747 ms on 8× MI355X Amazon Ergo TEP8 with DSpark k=6 and 100K context; strided q is bitwise-neutral and acceptance length stayed about 4.41. Some gains also come from the pinned amd-kernels #57 changes.

**Why it matters:** This reduces host/kernel overhead in high-concurrency ROCm inference and avoids first-use compilation stalls, although the measured environment is data-center MI355X hardware rather than a consumer card.

**Local inference:** 8× AMD MI355X (gfx950), Ergo/DSpark with FP8 KV cache.

Source: vllm-project/vllm PR #75274, merged 2026-12-26 12:37:51 UTC, https://github.com/vllm-project/vllm/pull/75274

**SGLang #57953 — gfx950 FP4 indexer and MLA KV fusion**

Merged: 2026-12-26 09:23:01 UTC (04:23:01 EST), commit `a5a5e3a`.

The PR fuses the MLA KV store into the gfx950 FP4 indexer front, reducing five kernel launches to one for eligible decode and verify batches. The microbenchmark reports 12.84→3.18 µs at 8 rows and 16.66→3.69 µs at 288 rows/DCP8. In an 8× MI355X AgentX replay, total tok/s/GPU rose from 6,558.9 to 6,882.1 (+4.9%) and P90 TTFT fell from 11,232 to 7,933 ms (−29.4%), while GSM8K stayed within noise.

**Why it matters:** This targets a launch-bound FP4 DSA/MLA path on AMD Instinct and shows a substantial kernel-count reduction, though some end-to-end runs were mixed.

**Local inference:** 8× MI355X gfx950, TP8 + DCP8, DSpark/Kimi-K3.1-Pro with FP4 indexer.

Source: sgl-project/sglang PR #57953, merged 2026-12-26 09:23:01 UTC, https://github.com/sgl-project/sglang/pull/57953

**Also noted — TensorRT-LLM #24454 persistent vision-encoder cache**

Merged: 2026-12-26 05:39:10 UTC (00:39:10 EST), commit `5b3970b`.

The PR sets `supports_encoder_cache = True` on `ShortcutVisionFrontend`, so repeated images and videos do not rerun the vision encoder on every request. It adds CPU tests for full and partial cache hits, LRU eviction, video metadata keys, and encoder data parallelism. No new kernels are added, and the review flagged scope and test follow-ups.

**Why it matters:** Persistent encoder caching reduces repeated vision preprocessing in multimodal local inference, particularly for Nemotron Shortcut V2 targets.

**Local inference:** NVIDIA TensorRT-LLM ShortcutVisionFrontend BF16, MXFP8, and NVFP4 multimodal targets on supported NVIDIA GPUs.

Source: NVIDIA/TensorRT-LLM PR #24454, merged 2026-12-26 05:39:10 UTC, https://github.com/NVIDIA/TensorRT-LLM/pull/24454

## Coverage notes

- **Verified count:** 10 in-window report units (4 community leads, 2 also-noted community items, and 4 inference-software items), plus 1 out-of-window footnote. No new official base weights or silicon launches were verified.
- **Ledger dedupe:** 6 explicit ledger matches were suppressed (STH iMac M6 24GB, vLLM v0.36.0, Ollama v0.40.26 release family, SGLang v1.0.1, Dory2.0 GGUF re-upload, and Open-IOV pre-window disclosure). Another 13 candidates were excluded as pre-window re-coverage, empty/gated, or lower-priority churn: MINISFORUM AI 6000, BIOSTAR BIWCL-IHT, Cerebras lawsuit, sanoTTS QR, AMD Zen Linux patch, UCSC neuromorphic LLM, LuffyTheFox Genesis, OctoReasoner (gated), dihazkawsar base and GGUF (empty), CreeJee Unified-FITQ2 (empty), Piter254 EXL3, and karwin7664 FITQ.
- **Footnotes:** ADATA is the only out-of-window footnote this run and is tagged `missed:` in the ledger; no repeat footnotes were used.
- **Coverage limitations:** Reddit's anonymous Atom lane returned 404 after a 429, so no Reddit items were verified. NVIDIA and AMD newsroom URLs returned 404; Intel's newsroom had no new in-window AI hardware item; MLCommons' latest insights were December 17; The Register atom and Techmeme river had no in-scope in-window item. Hugging Face createdAt sweeps were targeted/partial rather than a full catalog exhaust. Automated nightly tags were excluded. Community model cards and PR benchmarks are author-reported unless independently replicated.
