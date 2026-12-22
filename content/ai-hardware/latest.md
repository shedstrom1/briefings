# AI Hardware & Local Models Brief — 2026-12-22 17:45 EST

Window: 2026-12-22 12:45–17:45 EST (17:45–22:45 UTC). New items only; the underlying event date anchors each item.

- **TL;DR:** MSI launched an AI-ready Panther Lake/Arc B390 laptop with up to 50 NPU TOPS. A 3B tool-calling model and several large-model quantization/serving recipes arrived on Hugging Face. llama.cpp and vLLM merged substantive FP8, Inkling, and speculative-decoding improvements.

## AI hardware and silicon

**MSI Cyborg 15 C3M — Panther Lake with Arc B390 and a 50-TOPS NPU**
Event date: 2026-12-22; VideoCardz at 18:31 GMT (13:31 EST), TechPowerUp at 21:31 UTC (16:31 EST).
MSI introduced the Cyborg 15 C3M with up to a Core Ultra X7 358H, 16 CPU cores, Arc B390 graphics with 12 Xe3 cores, and up to 64GB of soldered LPDDR5X-7500. MSI's product page specifies up to 50 NPU TOPS and Copilot+ PC support; VideoCardz reports a European retailer listing of about €1,606 for a 32GB configuration.
**Why it matters:** This is a portable AI-hardware option with an NPU and integrated Arc graphics rather than a discrete GPU. The gaming frame-rate claims use XeSS and 4x Multi-Frame Generation, so they are not local-inference benchmarks.
**Local inference:** Up to 64GB RAM, a 50-TOPS NPU, and Arc B390; suitable for small local models, but no tok/s or VRAM benchmark was published.
Source: VideoCardz, “MSI launches gaming laptop with Panther Lake 12-core Xe3 graphics and no dGPU,” 2026-12-22 18:31 GMT — https://videocardz.com/newz/msi-launches-gaming-laptop-with-panther-lake-12-core-xe3-graphics-and-no-dgpu
Source: TechPowerUp, “MSI Launches Intel Arc B390-Powered Gaming Laptop,” 2026-12-22 21:31 UTC — https://www.techpowerup.com/356050/msi-launches-intel-arc-b390-powered-gaming-laptop
Source: MSI, “Cyborg 15 C3M – Cyber Up!” product page, 2026-12-22 — https://www.msi.com/Laptop/Cyborg-15-C3MX/Overview

## Model releases

**Sentovara Sentinel-3Bv5 — a 3B tool-calling model with GGUF builds**
Event date: Hugging Face createdAt 2026-12-22T21:03:37Z (16:03:37 EST); GGUF repo createdAt 21:10:43Z (16:10:43 EST).
Sentinel-3Bv5 is a 3.075B-parameter Apache-2.0 fine-tune of Sentinel-3Bv4.1/SmolLM3 aimed at multi-step tool calling. The GGUF repo provides Q4_K_M at 1.92GB and Q8_0 at 3.28GB; the card says both were tested in Ollama and llama.cpp, while long conversations remain the hard case.
**Why it matters:** It is a small local-agent model that can run without a large GPU, but the BFCL results are Sentovara's own runs rather than an independent leaderboard result.
**Local inference:** Q4_K_M 1.92GB or Q8_0 3.28GB; laptop CPU or a 16GB-class GPU is sufficient for the weights.
Source: Hugging Face, “Sentovara/Sentinel-3Bv5,” createdAt 2026-12-22T21:03:37Z — https://huggingface.co/Sentovara/Sentinel-3Bv5
Source: Hugging Face, “Sentovara/Sentinel-3Bv5-GGUF,” createdAt 2026-12-22T21:10:43Z — https://huggingface.co/Sentovara/Sentinel-3Bv5-GGUF
Timestamp: HF API — https://huggingface.co/api/models/Sentovara/Sentinel-3Bv5

## Community spins and quantizations

**Native-MXFP4 NemoChonk Nano for 24GB Apple Silicon**
Event date: Hugging Face createdAt 2026-12-22T21:04:45Z (16:04:45 EST).
The scasella91 pack preserves 44.625GiB of routed experts byte-for-byte in native MXFP4 and packs the dense trunk to MLX q6/q8, totaling 48.88GiB. It requires the custom `mlx-paged-moe` runtime rather than stock MLX or llama.cpp; the card reports a 24GB M4 Pro result of 214.2 tok/s prefill and 8.12 tok/s decode at 4K, versus 17.7/6.39 tok/s for a 2-bit GGUF comparison.
**Why it matters:** It avoids re-quantizing the experts down to 2 bits on a 24GB Mac, but SSD paging and the custom runtime are significant caveats; 16GB Macs were not live-benchmarked.
**Local inference:** Apple Silicon with 24GB+ unified memory and about 49GiB free SSD space; tested on a 24GB M4 Pro.
Source: Hugging Face, “NemoChonk-Nano-95B-A7B-Preview — NVMe-Paged Native-MXFP4 for Apple Silicon MLX,” createdAt 2026-12-22T21:04:45Z — https://huggingface.co/scasella91/NemoChonk-Nano-95B-A7B-Preview-mlx-paged-mxfp4
Timestamp: HF API — https://huggingface.co/api/models/scasella91/NemoChonk-Nano-95B-A7B-Preview-mlx-paged-mxfp4

**Qwen3.5 122B-A10B W5A16 Humming checkpoint for one RTX PRO 6000**
Event date: Hugging Face createdAt 2026-12-22T18:27:45Z (13:27:45 EST).
The maykef checkpoint is an 84.9GB mixed-precision conversion of Qwen3.5-122B-A10B that runs on one NVIDIA RTX PRO 6000 Blackwell 96GB using stock vLLM and Humming kernels. The author reports 122.5 tok/s decode with a 512-token prompt, 3.33 J per decoded token, and a 0.15% perplexity increase versus BF16; the card also says NVFP4 is better for long prompts and concurrency and leaves more memory for context.
**Why it matters:** It puts a very large MoE on a single 96GB card, but it is a workload-specific tradeoff rather than a universal speed win.
**Local inference:** RTX PRO 6000 Blackwell 96GB; 78.4GiB resident weights in text-only mode and a 32K-token launcher limit.
Source: Hugging Face, “Qwen3.5-122B-A10B-W5A16-Humming,” createdAt 2026-12-22T18:27:45Z — https://huggingface.co/maykef/Qwen3.5-122B-A10B-W5A16-Humming
Timestamp: HF API — https://huggingface.co/api/models/maykef/Qwen3.5-122B-A10B-W5A16-Humming

**Muse Glimmer 1.5 30B agentic-coding serving recipe for RTX PRO 6000 or DGX Spark**
Event date: Hugging Face createdAt 2026-12-22T18:52:52Z (13:52:52 EST).
The diffbot repository is a community vLLM serving stack using NVFP4 feed-forward layers, FP8 attention, and a DFlash2 drafter. The author reports 2.24x and 1.74x faster agentic-coding sessions on one RTX PRO 6000 and one DGX Spark respectively, with KL divergence of 0.0433–0.0448 to BF16; these are author-reported replay results, not an independent benchmark.
**Why it matters:** It targets long-context coding agents on a single card or GB10, but it is a recipe and requires Docker with CUDA 13 rather than new weights.
**Local inference:** One RTX PRO 6000 Blackwell 96GB (524K context) or one DGX Spark (1M context).
Source: Hugging Face, “Muse Glimmer 1.5 30B for agentic coding on one RTX PRO 6000 or one DGX Spark,” createdAt 2026-12-22T18:52:52Z — https://huggingface.co/diffbot/Muse-Glimmer-1.5-30B
Timestamp: HF API — https://huggingface.co/api/models/diffbot/Muse-Glimmer-1.5-30B

**Update on previously reported FITQ work: Qwen4 35B-A3B FITQ2 3bpw mixed**
Event date: Hugging Face createdAt 2026-12-22T19:04:15Z (14:04:15 EST).
This is a new FITQ2 mixed-precision tier on the previously reported FITQ quantization line (ledger: 2026-12-08 karwin7664 VX-Qwen4 FITQ ladder). The checkpoint reduces active text-mode GPU weights to 13.48GiB on Apple M5 Ultra/TensorFold, but the card reports only 1.62 tok/s decode for this 3bpw mixed build and recommends the 4bpw sibling for interactive serving.
**Why it matters:** It is a material new quant tier with a 31.2% smaller GPU footprint than EXL3 4bpw, but the speed and quality tradeoff is substantial.
**Local inference:** Apple M5 Ultra with the custom TensorFold branch; 13.48GiB GPU weights plus 38.15GiB of host-mmap'd PLE tables.
Source: Hugging Face, “Qwen4-35B-A3B-FITQ2-3bpw-mixed,” createdAt 2026-12-22T19:04:15Z — https://huggingface.co/BobClawblaw/Qwen4-35B-A3B-FITQ2-3bpw-mixed
Timestamp: HF API — https://huggingface.co/api/models/BobClawblaw/Qwen4-35B-A3B-FITQ2-3bpw-mixed

## Inference software and benchmarks

**llama.cpp b13638 nightly carries FP8/HIP and Inkling OUT_PROD improvements**
Event date: release published 2026-12-22T21:04:11Z (16:04:11 EST); this is a prerelease nightly, with the substantive PRs merged on 2026-12-22.
PR #33149 optimizes HIP FP8/UE4M3 decode; the author reports up to +90.5% for FP8 MUL_MAT at n=1 on RX 7800 XT and +12.5% pp512 in llama-bench. PR #35255 uses OUT_PROD for Inkling depth mix; the card reports Inkling 2 Mini Q4_K_M on RTX 5090 CUDA improving from 163.8 to 166.6 tok/s decode and 4,483 to 4,609 tok/s prefill.
**Why it matters:** These are meaningful AMD FP8 and Inkling 2 performance changes, but they are in a nightly prerelease and #33149 documents a NaN-encoding caveat.
**Local inference:** RX 7800 XT, Radeon PRO W7900, Instinct MI300X, and RTX 5090; use the nightly only if you need these changes.
Source: GitHub, llama.cpp release b13638, published 2026-12-22T21:04:11Z — https://github.com/ggml-org/llama.cpp/releases/tag/b13638
Source: GitHub PR #33149, merged 2026-12-22 — https://github.com/ggml-org/llama.cpp/pull/33149
Source: GitHub PR #35255, merged 2026-12-22 — https://github.com/ggml-org/llama.cpp/pull/35255

**vLLM #74608 — adaptive verification prices KV reads separately**
Event date: merged 2026-12-22; commit timestamp 2026-12-22T20:47:52Z (15:47:52 EST).
The change profiles target-forward and KV-read costs separately so adaptive verification does not overprice drafts at long contexts. The author reports +14% to +21% throughput at 32–128 requests in flight on Qwen3-8B with DSpark/XPress on GB200, with 7 of 7 DSpark drafts verified instead of 3.3–3.8; the output distribution is unchanged.
**Why it matters:** It improves speculative-decoding cost modeling for long-context serving, but the measured gains are specific to GB200 and the tested workloads.
**Local inference:** GB200 multi-GPU serving; relevant to large local inference clusters rather than a single small GPU.
Source: GitHub PR #74608, merged 2026-12-22 — https://github.com/vllm-project/vllm/pull/74608

**Also noted — vLLM #70040/#76939 and SGLang #58151**
Event date: merged 2026-12-22.
vLLM #70040 fixes `packed_modules_mapping` for quantized draft models, and #76939 adds the RedHatAI/Ergo-NVFP4 recipe with TP8/EP8 and a vLLM 0.36.0+ floor. SGLang #58151 removes JIT top-k v1 and routes CUDA sparse-attention top-k to v2.
**Why it matters:** These changes fix draft loading, expose another validated recipe, and simplify the sparse-attention path; they are merge-wave items rather than a new stable release.
**Local inference:** RTX 4090 validation for #70040, 8x B200 for the Ergo recipe, and CUDA sparse-attention users for SGLang.
Source: GitHub PR #70040 — https://github.com/vllm-project/vllm/pull/70040
Source: GitHub PR #76939 — https://github.com/vllm-project/vllm/pull/76939
Source: GitHub PR #58151 — https://github.com/sgl-project/sglang/pull/58151

## Coverage notes

- Verified **9 report units**: 1 hardware, 1 model, 4 community/quant, and 3 inference/benchmark units = **8 new + 1 update**.
- **Ledger dedupe: 13 repeat candidates suppressed as already reported**, including 3 repeat “missed” footnote candidates: Exynos 2700; Adreno 2026.12.1; Muse-Glimmer GSQ-RCO, SoloSpec Polish, and EXL3 KFC; DeepSeek 1214 quant wave; WARMIND gb202; Nemotron Cascade-3; EmbeddingGemma Biomed; NemoChonk overnight tiers; Nemotron Dory2.0 GGUF; SGLang v1.0.1; and KTransformers v0.7.3.
- In-window re-coverage of A30X, Minisforum Ryzen 500, and the OpenEvals Local LLM Leaderboard was not counted because the underlying disclosures predate this window. Old-card/re-upload candidates including Eris-A0, Nekyia Mugen, and PrismCloud v4 were also excluded as new releases.
- Reddit's anonymous doctor, sub-new, and search endpoints returned HTTP 404. The Llamad page was blocked as a private/internal network address. The HF createdAt sweep parsed 981 records and reached the window start, but routine low-signal uploads were not individually read; HN targeted queries were used for the community lane.
