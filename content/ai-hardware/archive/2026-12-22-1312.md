# AI Hardware & Local Models Brief — 2026-12-22 12:45 EST

Window: 2026-12-22 07:45 EST → 2026-12-22 12:45 EST (previous fire → current fire; America/New_York).

## TL;DR
- Longsys launched a pluggable LPDIMM memory module for edge AI devices, and Qualcomm's Adreno 2026.12.1 driver package fixes a reported LLM performance regression on Snapdragon X2.
- NVIDIA's official Dory2.0-4B GGUF conversion, Polyvorn Vorn-1.1-3B, and a preliminary QwenMix3.8-9B distillation expand the local-model options.
- New Qwen4 and Muse Glimmer quant/adapter tiers target RTX 5060 Ti 16GB and Apple M4 16GB class machines.
- Magnitude 0.3.49, a vLLM CPU-offload fix, llama.cpp Vulkan optimizations, and The Register's Rambler Bench change local inference and benchmarking.

## AI hardware and silicon

**Longsys launches LPDIMM for edge AI inference devices** — 2026-12-22 (primary launch page; Tom's Hardware at 12:20 EST)
Longsys says its first LPDIMM is a pluggable LPDDR5/5X module with a SODIMM-compatible form factor for next-generation laptops, high-performance mini PCs, and edge AI inference devices. Compared with standard DDR5 SODIMM, the vendor claims approximately 60% lower operating power, approximately 20% higher performance, and approximately 20% lower system cost by reducing the number of DRAM chips from eight to as few as one.
**Why it matters:** A pluggable, upgradeable low-power memory module could change memory choices for edge inference and mini-PC designs; these are vendor claims, not independent benchmarks.
**Local inference:** Targets edge AI inference devices, laptops, and high-performance mini PCs; no specific GPU or VRAM requirement is stated.
Source: Longsys, “Just One DRAM Chip Is Enough! Longsys Launches Its First LPDIMM,” 2026-12-22 — https://www.longsys.com/about-longsys/news/7763.html
Source: Tom's Hardware, 2026-12-22 17:20 UTC (12:20 EST) — https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules

**Qualcomm releases Adreno 2026.12.1 GPU drivers for Snapdragon X and X2** — 2026-12-22 17:00 GMT (12:00 EST)
The package includes driver 31.0.187.1 for first-generation Snapdragon X systems and 32.0.187.1 for Snapdragon X2 systems, with the same installer. Qualcomm says it fixed a reported LLM performance degradation on Snapdragon X2; the release also contains gaming and application stability fixes, while some anti-cheat and external-monitor issues remain.
**Why it matters:** This is a driver-level fix that can affect local LLM performance on Windows on ARM; Qualcomm provides no benchmark numbers in the release notes quoted by VideoCardz.
**Local inference:** Snapdragon X/X2 Windows on ARM laptops with Adreno GPUs; no VRAM sizing change is implied.
Source: VideoCardz, “Qualcomm releases Adreno 2026.12.1 GPU drivers for Snapdragon X and X2,” 2026-12-22 17:00 GMT — https://videocardz.com/newz/qualcomm-releases-adreno-2026-12-1-gpu-drivers-for-snapdragon-x-and-x2

## Model releases

**Polyvorn Vorn-1.1-3B brings Turkish vocabulary surgery and coding gains** — Hugging Face createdAt 2026-12-22 13:39:30 UTC (08:39 EST)
Vorn 1.1 is the first major Turkish language and coding upgrade to Vorn 1.0, adding T10240 Turkish vocabulary surgery, bilingual continued pre-training, hybrid-`<think>` SFT, and on-policy SimPO. The card reports Turkish token fertility down 39.67%, MBPP+ at 80.7% versus 73.0%, and HumanEval+ preserved at 84.1%; GGUF files range from 2.40 to 3.19 GiB. It inherits an uncensored Nanbeige derivative, and the card warns that it is not globally safety-aligned.
**Why it matters:** This is a compact looped dense transformer with substantial Turkish and coding changes; the benchmark figures are author-reported.
**Local inference:** Q4_K_M is 2.40 GiB for 4–6 GB VRAM, Q5_K_M is 2.78 GiB for 6 GB VRAM, and Q6_K is 3.19 GiB for 6–8 GB+ GPUs; llama.cpp b13368 or newer is required.
Source: Hugging Face model card, 2026-12-22 — https://huggingface.co/Polyvorn/Vorn-1.1-3B
Source: Hugging Face API, createdAt 2026-12-22T13:39:30Z — https://huggingface.co/api/models/Polyvorn/Vorn-1.1-3B

**QwenMix3.8-9B is a preliminary 9B distillation toward Qwen3.8-27B** — Hugging Face createdAt 2026-12-22 14:31:57 UTC (09:31 EST)
bigattichouse distilled Qwen3.5-9B toward Qwen3.8-27B using a rank-64 LoRA on every linear layer, then merged the adapter into BF16 weights. The card reports KL to the teacher of 0.090 versus 0.258 for the base, tool-call exact match of 0.86, and MMLU of 0.785 versus 0.820; the full evaluation is still preliminary and no quantized builds have been published.
**Why it matters:** It attempts to bring Qwen3.8 reasoning-effort and tool-call behavior to a 9B model without the 27B model's knowledge, so it is a research release rather than a drop-in replacement.
**Local inference:** About 19 GB of GPU memory in BF16; the card recommends 6-bit or higher after GGUF conversion, targeting a 24 GB+ GPU or slow CPU execution.
Source: Hugging Face model card, preliminary release December 2026 — https://huggingface.co/bigattichouse/QwenMix3.8-9B
Source: Hugging Face API, createdAt 2026-12-22T14:31:57Z — https://huggingface.co/api/models/bigattichouse/QwenMix3.8-9B

## Community spins and quantizations

**NVIDIA publishes an official Dory2.0-4B GGUF conversion** — GGUF createdAt 2026-12-22 16:14:25 UTC (11:14 EST); BF16 checkpoint created 2026-12-20 (pre-window)
NVIDIA published a BF16 GGUF export of Dory2.0-4B for llama.cpp. The 4B looped hybrid GDP/attention model supports one to four loops per request, last-loop KV caching, and self-speculative decoding; the card reports AIME25 rising from 74.8 to 94.6 and SWE-bench Verified from 47.1 to 65.5 between one and four loops. The BF16 checkpoint repository was created on December 20, so this item is the in-window GGUF conversion, not a new base-weight release.
**Why it matters:** A single checkpoint can trade compute for accuracy while keeping the attention KV cache at the one-loop footprint; official GGUF makes local testing easier, although upstream engine support remains branch/draft based.
**Local inference:** The BF16 GGUF is about 8.24 GB on disk (approximately 7.7 GiB), suitable for 8–16 GB class GPUs or Macs with KV headroom; 256K context is supported, but Dory-enabled engine branches are required.
Source: Hugging Face GGUF model card, release date 2026-12-22 — https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
Source: Hugging Face API, createdAt 2026-12-22T16:14:25Z — https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
Source: Hugging Face BF16 API, createdAt 2026-12-20T00:56:37Z (pre-window checkpoint context) — https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

**Update on previously reported Qwen4 family: chronic-frolic UD-Q4_K_M** — Hugging Face createdAt 2026-12-22 12:54:08 UTC (07:54 EST)
This independent build replaces 78 tensors in unsloth's UD-Q4_K_M with quantized OpenUncensored BF16 weights. The card reports mean KLD of 0.0334 versus 0.0610 for OpenUncensored Q4_K_M (45% less divergence), a 35.2 GB file, and updated MTP drafter acceptance of 58.8% on neutral prompts versus 49.5%. On an RTX 5060 Ti 16GB, the author reports about 30 tok/s in llama.cpp with experts in RAM and 65–84 tok/s on short prompts, or about 71 tok/s at 300k tokens, in Strata.
**Why it matters:** This is a new quant tier on the previously reported `Qwen4-35B-A3B-Uncensored-v2-GGUF` line (ledger 2026-12-05), with direct 16 GB hardware measurements; the KL sample is small and testing used one machine.
**Local inference:** A 35.2 GB GGUF plus a 0.9 GB vision projector; RTX 5060 Ti 16GB with 32 GB RAM and CPU offload for the per-layer token table, with Strata `vram_elastic` needed for the expert cache.
Source: Hugging Face model card, 2026-12-22 — https://huggingface.co/chronic-frolic/Qwen4-35B-A3B-OpenUncensored-UD-Q4_K_M-GGUF
Source: Hugging Face API, createdAt 2026-12-22T12:54:08Z — https://huggingface.co/api/models/chronic-frolic/Qwen4-35B-A3B-OpenUncensored-UD-Q4_K_M-GGUF

**Update on previously reported Muse Glimmer family: laravi Abliterated IQ2_M** — Hugging Face createdAt 2026-12-22 16:35:46 UTC (11:35 EST)
laravi released a 9.17 GiB IQ2_M GGUF of Muse Glimmer 1.5 30B with Tri-Projected abliteration, ORPO, and a full-layer importance matrix, plus a 1.47 GiB DFlash2 drafter and 1.20 GiB vision projector. The author reports Apple M4 16GB results of 14.75 tok/s for tool use and 22.57 tok/s with DFlash2, a 50,646-token live context, and zero added swap at 16k; these are author-reported results, not independent benchmarks.
**Why it matters:** This is a new quant/adapter tier on the previously reported `muse-glimmer-1.5-30b` (2026-12-18) and `muse-glimmer-1.5-derivative-wave-1219` (2026-12-19) lines, aimed at 16 GB Apple Silicon.
**Local inference:** The 9.17 GiB main file plus 1.47 GiB drafter and 1.20 GiB vision projector targets Apple M4/M1/M2/M3 machines with 16 GB unified memory; 8 GB Macs are not recommended.
Source: Hugging Face model card, 2026-12-22 — https://huggingface.co/laravi/Muse-Glimmer-1.5-30B-Abliterated-IQ2_M-GGUF
Source: Hugging Face API, createdAt 2026-12-22T16:35:46Z — https://huggingface.co/api/models/laravi/Muse-Glimmer-1.5-30B-Abliterated-IQ2_M-GGUF

**Update on previously reported Muse Glimmer family: m4ck SoloSpec Polish** — Hugging Face createdAt 2026-12-22 13:03:17 UTC (08:03 EST)
m4ck continued oneiron-dev's SoloSpec drafting adapter mostly on Polish text. On one RTX 5070 Ti with Basalt, the author reports code at 107.1→126.4 tok/s (+18.0%), Polish essays at 78.5→91.0 tok/s (+15.9%), Polish analysis at 121.8→139.4 tok/s (+14.4%), and English articles at 81.6→87.3 tok/s (+7.0%), with identical outputs in the tested runs. It requires a SoloSpec-capable engine and must not be loaded as a plain LoRA.
**Why it matters:** This is a new drafting adapter on the previously reported Muse Glimmer family; it changes speed rather than quality, and the samples are small single runs.
**Local inference:** RTX 5070 Ti with a Basalt SoloSpec port and the base model pack; no new base weights are included.
Source: Hugging Face model card, 2026-12-22 — https://huggingface.co/m4ck/Muse-Glimmer-1.5-30B-SoloSpec-Polish
Source: Hugging Face API, createdAt 2026-12-22T13:03:17Z — https://huggingface.co/api/models/m4ck/Muse-Glimmer-1.5-30B-SoloSpec-Polish

## Inference software and benchmarks

**Update on previously reported Magnitude cli@0.3.48: cli@0.3.49** — GitHub release 2026-12-22 12:58:15 UTC (07:58 EST)
Magnitude 0.3.49 fixes remaining Qualcomm Adreno X2-90 Vulkan miscompilation and 1,024-thread workgroup hangs, a Metal 3 attention_prefill nonfinite bug, unified-memory live-record overwrite, and partial-bank MTP/drafter yield issues. It also includes resizable workspace and appearance settings and shutdown fixes.
**Why it matters:** This is an update on the previously reported `cli@0.3.48` from the 2026-12-22 07:45 fire, with hardware-specific correctness fixes rather than a new model.
**Local inference:** Windows ARM64 Snapdragon X2-90 Adreno, Apple Silicon Metal, and AMD/Intel Vulkan; no new VRAM requirement.
Source: GitHub release `@magnitudedev/cli@0.3.49`, 2026-12-22 12:58:15 UTC — https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev/cli%400.3.49

**vLLM #71712 keeps CPU-offloaded Engram/PLE shards off the GPU** — merged 2026-12-22 15:25 UTC (10:25 EST)
The merged PR changes fastsafetensors loading so Engram/PLE shards are mmap'd into CPU memory when `engram_config.cpu_offload=True`, instead of staging them in GPU HBM. Author validation on 2x L4 TP2 with a 13 GiB shard went from CUDA OOM to passing with approximately 1.5 MiB peak GPU VRAM; unit tests passed.
**Why it matters:** This prevents load-time OOM for large MoE/Engram checkpoints on memory-constrained GPUs; it is a main-branch merge, not a stable release.
**Local inference:** Helps 16–24 GB GPU systems running DeepSeek-V4.1-Flash or Qwen4Exp PLE with CPU offload; no model weights change.
Source: GitHub PR #71712, merged 2026-12-22 — https://github.com/vllm-project/vllm/pull/71712

**llama.cpp Vulkan get_rows and NVIDIA shader-compile optimizations** — commits 2026-12-22 08:32–08:33 EST
Commit 869eb962 (#34419) adds short-row and vec4 get_rows pipelines; it reports RTX 5090 time dropping from 9.01 to 2.68 µs and RTX 4070 from 26.97 to 5.05 µs for a Qwen4 QSA shape, with up to +5.7% long-context decode. Commit f157f868 (#35036) disables spirv-opt by default on the NVIDIA proprietary driver; reported model-load shader compile time drops from 2047 to 400 ms for Qwen4 Q4_K, from 936 to 220 ms for gpt-oss-20b, and from 1901 to 404 ms for Inkling 2 Mini.
**Why it matters:** These are Vulkan/NVIDIA performance and startup improvements without changing model weights; some mat-vec cases regress, so benchmark your workload.
**Local inference:** RTX 50xx/40xx Vulkan and the NVIDIA proprietary driver, especially for Qwen4 QSA long-context inference and local model loading.
Source: GitHub commit 869eb962, 2026-12-22 13:33:39 UTC — https://github.com/ggml-org/llama.cpp/commit/869eb962
Source: GitHub commit f157f868, 2026-12-22 13:32:59 UTC — https://github.com/ggml-org/llama.cpp/commit/f157f868

**The Register introduces Rambler Bench** — published 2026-12-22 15:00 UTC (10:00 EST)
Rambler Bench adds CPU, battery, and AI suites for workstations and notebooks. AI inference uses gpt-oss 20B and Gemma-3 4B at 4-bit on CPU with llama.cpp, Whisper.cpp transcription, and an agentic coding benchmark with eight Terminal Bench 2.1 problems measuring TTFT, TPOT, throughput, and time to completion; prefix caching and speculative decoding are included.
**Why it matters:** This is a new independent benchmark methodology for local AI hardware, rather than fixed 256-token chatbot runs; first results are expected in future reviews.
**Local inference:** CPU-based LLM inference and AI workstations/notebooks; no specific VRAM requirement.
Source: The Register, published 2026-12-22 15:00 UTC — https://www.theregister.com/systems/2026/12/22/why-and-how-the-register-created-new-hardware-benchmarks-to-test-cpus-laptops-and-workstations-for-the-ai-age/5318029

## Coverage notes
- Verified 12 report units: 2 hardware/silicon, 2 model releases, 4 community/quant items (including 3 updates on previously reported families), and 4 inference/benchmark items (including 1 update on Magnitude 0.3.48). No just-missed footnotes this run.
- Ledger dedupe: 6 explicit candidates suppressed as already reported — KTransformers v0.7.3, Magnitude cli@0.3.48, jesdga95 #3981/#4013/#4016, and the repeat SGLang v1.0.1 missed footnote. New quant/adapter tiers on Qwen4/Muse Glimmer families were included only as updates naming prior ledger entries.
- Sources swept: Techmeme river, The Register Atom/article, Tom's Hardware feed/article, VideoCardz, Longsys primary newsroom, Hugging Face API (1,000-record createdAt sweep; 846 in-window records, boundary reached), GitHub releases/commits for llama.cpp/vLLM/SGLang/Magnitude, and HN Algolia. Reddit r/LocalLLaMA search returned HTTP 404; no additional in-window community item was verified from HN.
- Excluded as out-of-window or out-of-scope: the custom-AI-chip/HBM forecast (underlying DigiTimes report dated 2026-10-19), the GIGABYTE AERO AION RTX Spark article (07:28 EST, before the window), and routine nightly CI-bot prereleases. Partner-content pieces were not counted as news events.
- Voice is disabled fleet-wide; no audio was rendered.
