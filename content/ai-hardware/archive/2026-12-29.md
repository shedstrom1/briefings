# AI Hardware & Local Models Brief — December 29, 2026

Window: December 28, 2026 17:45 ET → December 29, 2026 07:45 ET

**TL;DR**
- **NimbleChonk v1.2.1** runs full native MXFP4 Mistral 5 Nano 95B-A7B on a single RTX 5070 Ti 16 GB — up to 213.4 tok/s decode, 3,184 tok/s prefill, 512K context.
- **Moore Threads MTT S180** lands with 96 GB VRAM and up to 920 TFLOPS dense AI compute — a gaming-branded card with local-inference-sized memory.
- **NemoChonk Nano FITQ2 GGUF** packs the 95B model to 42.36 GiB for a 128 GB unified-memory desktop via the Annul engine.
- **MAGI-2-Q2** squeezes a 965 GB video model to 135 GB on one 48 GB RTX 4090.
- **vLLM Ergo TP8 decode** and **SGLang Qwen4 precompile** merged — both aimed at Blackwell-class serving speed.

## AI hardware and silicon

### Moore Threads MTT S180: 96 GB VRAM, 920 TFLOPS dense AI
- **December 29, 2026** — TechPowerUp reported Moore Threads' new dual-tile MTT S180: 57.6 TFLOPS FP32, up to 920 TFLOPS dense AI compute, 96 GB of VRAM on a 768-bit bus at 9.6 Gbps per lane (920 GB/s combined), three DisplayPorts + HDMI, 12V-2x6 power, triple-slot vapor-chamber cooling. No performance figures beyond theoretical throughput.
- **Why it matters:** 96 GB of VRAM is local-inference territory — it fits weights that need a datacenter card on a single PCIe card. The memory looks LPDDR-based rather than GDDR, which matters for cost and power.
- **Local inference:** 96 GB VRAM class — single-card residency for large MoE weights; no benchmarks yet.
- Source: TechPowerUp, published December 29, 2026, 05:29 — https://www.techpowerup.com/356217/moore-threads-announces-mtt-s180-gaming-gpu-with-96-gb-of-video-memory

## Inference software and benchmarks

### NimbleChonk v1.2.1: native MXFP4 Mistral 5 Nano on one 16 GB GPU
- **December 29, 2026** — hamb1y's C++20/CUDA/AVX-512 engine shipped v1.2.1 (09:10 UTC) after v1.2.0 (05:33 UTC). On an RTX 5070 Ti 16 GB + Ryzen 9 9900X + 30 GiB DDR5, it runs full native MXFP4 Mistral 5 Nano 95B-A7B (51.4 GiB weights, all 14,336 routed experts) at up to 213.4 tok/s warm decode, 3,184 tok/s BF16 Tensor Core prefill, 512K context, with a radix/NVMe cache claiming 99.98% hit rate and CPU Pixtral vision at 0 MiB GPU VRAM.
- **Why it matters:** It keeps experts at full MXFP4 instead of requantizing to 2–3 bits, and avoids mmap page-cache thrash — the two usual reasons single-card MoE serving collapses. Blackwell-only, Linux-only.
- **Local inference:** RTX 5070 Ti 16 GB + 30–32 GB RAM; also a 12 GB GPU preset at 142.5 tok/s.
- Sources: GitHub releases, v1.2.1 published 2026-12-29T09:10:38Z — https://github.com/hamb1y/nimblechonk/releases/tag/v1.2.1 ; repo benchmarks — https://github.com/hamb1y/nimblechonk ; r/LocalLLM thread — https://www.reddit.com/r/LocalLLM/comments/1ywe6dw/nimblechonk_mistral_5_nano_mxfp4_1503k_tps_dp/

### vLLM #78632: Ergo TP8 specialized decode
- **December 29, 2026** — merged 09:28 UTC. TP8 splits each expert across all 8 ranks, removing the TEP8 rank-imbalance wait; up to 324 tokens/step with MXFP8 shared experts (36 requests × 8 DSpark draft tokens) and 128 with BF16 shared experts. Also fixes a TP8 startup crash (expert id -1 padding).
- **Why it matters:** Ergo's specialized decode previously only supported TEP8 on main; TP8 is the path to higher batch throughput on 8-GPU Blackwell nodes.
- **Local inference:** 8-GPU Blackwell (GB200-class) serving; not a single-card feature.
- Source: vLLM PR #78632, merged December 29, 2026, 09:28 — https://github.com/vllm-project/vllm/pull/78632

### SGLang #62699: Qwen4 prefill kernels precompiled before serving
- **December 29, 2026** — merged. Startup now precompiles index-scorer, paged-prefill, and per-batch-shape Triton kernels that serving previously compiled on first request. On one GB300 with an empty kernel cache, first-request latency fell from 1.38 s → 0.07 s (1,025 tokens) and 6.81 s → 0.18 s (12,098 tokens).
- **Why it matters:** First-request stalls are a real serving cost for long-context Qwen4 workloads; precompilation moves that cost to startup.
- **Local inference:** GB300-class serving; single-GPU Qwen4 users see the same cold-compile pattern in principle.
- Source: SGLang PR #62699, merged December 29, 2026 — https://github.com/sgl-project/sglang/pull/62699

### llama.cpp b13800
- **December 29, 2026** — release b13800 published 12:18 UTC, carrying ggml-cpu AMX buffer free (#34909). Windows x64 CUDA 13, Vulkan, and SYCL builds included.
- **Why it matters:** Routine daily build; no headline perf change in this release.
- **Local inference:** All platforms; CUDA 13.5 builds for NVIDIA.
- Source: llama.cpp release b13800, published 2026-12-29T12:18:43Z — https://github.com/ggml-org/llama.cpp/releases/tag/b13800

## Community spins and quantizations

### nbKPS NemoChonk Nano FITQ2 GGUF (update on previously reported NemoChonk Nano line)
- **December 29, 2026** — new FITQ2 pack of mistralai/NemoChonk-Nano-95B-A7B-Preview: 42.36 GiB GGUF (dense trunk packed to 8-bit, 512 routed experts at average 3.4732 bits), plus the maker's vision tower and MTP drafter. Served by Annul (C++20, direct GPU, no ROCm/HIP/CUDA runtime/PyTorch). Author vouches only up to 32K context tested; 1M trained window untested.
- **Why it matters:** A 42 GiB single file moves a 95B model from H100/H200 territory to a 128 GB unified-memory desktop.
- **Local inference:** 128 GB unified-memory desktop (Apple Silicon class); not llama.cpp-compatible.
- Source: Hugging Face, created 2026-12-29T05:01:00Z — https://huggingface.co/nbKPS/NemoChonk-Nano-95B-FITQ2-GGUF

### MAGI-2-Q2: 965 GB → 135 GB on one 48 GB RTX 4090
- **December 29, 2026** — huangserva's 2-bit routed-expert quant of MAGI-2: 41 shards, 134.78 GB total, tested on one 48 GiB RTX 4090 + 123.46 GiB RAM. A 65-frame 848×480 clip took 1,243 s cold (771 s load/verify) and 411 s warm. Weights were still uploading at publish; 2-bit quality visibly degrades (noodles balloon, framing shifts).
- **Why it matters:** Shows a video-diffusion model fitting on a single consumer card, but the caveats are heavy — single prompt tested, non-commercial license.
- **Local inference:** RTX 4090 48 GB + ~97 GiB free system RAM; patch-built engine required.
- Source: Hugging Face, created 2026-12-29T06:47:29Z — https://huggingface.co/huangserva/MAGI-2-Q2

### Context-or-Weights Qwen3-8B MLX 4-bit
- **December 29, 2026** — xiongwilee's tool-agent fine-tune of Qwen3-8B (LoRA trained on Apple M5 Pro) released as MLX 4-bit. On 192 unseen-rule tasks it scored 49.0% vs 52.1% for the bf16 LoRA — a small 4-bit penalty on a narrow synthetic benchmark.
- **Why it matters:** A clean, honest local-quantization data point: 4-bit MLX costs ~3 points on unseen rules, not a collapse.
- **Local inference:** Apple Silicon MLX, 4-bit; base Qwen3-8B.
- Source: Hugging Face, created 2026-12-29T01:34:45Z — https://huggingface.co/xiongwilee/context-or-weights-qwen3-8b-mlx-4bit

## Just missed the window

- **Linux 7.5 DRM graphics drivers** (Phoronix, December 28, 2026, 08:24 EST — pre-window): RDNA5/GFX13 enablement, Crescent Island stable, AIE4 NPU support.

## Coverage notes

- **Verified: 8 items** (3 hardware/software leads, 3 community spins, 2 additional software items).
- Ledger dedupe: 1 suppression (NemoChonk Nano base model, reported December 26 — this run's nbKPS pack logged as an update, not a new base-model item).
- Dead ends: vLLM #78472 (MXFP4 MegaMoE) — merge time not confirmed in-window, dropped; llama.cpp #36129/#36177 — merge times ambiguous, dropped; Intel Xe5/Explorer Island (WCCF) — source tweets dated December 28 afternoon, pre-window, not footnoted.
- Reddit r/LocalLLM thread fetch 404'd via the anonymous feed; NimbleChonk claims rest on the GitHub repo/release pages.
- HF catalog sweep was lastModified-sorted, not created-sorted; several in-window repos were training checkpoints, not models — excluded.
