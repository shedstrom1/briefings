# AI Hardware & Local Models Brief — 2026-12-22 07:45 ET

Window: 2026-12-21 17:45 EST → 2026-12-22 07:45 EST (2026-12-21T22:45:00Z → 2026-12-22T12:45:00Z). New items only; the underlying event date governs.

## TL;DR

- Shanghai AI Laboratory released **Sage-A1.5-27B** open weights with a day-0 Q4_K_M GGUF; the Q4 repo is about 16.8 GB on disk.
- **Strata 0.2.38** adds out-of-box Muse Glimmer 1.5 30B support across consumer GPUs, including reported RTX 5060 Ti 16GB results.
- Reuters reports **more than 2 million Intel Crescent Island** purchase commitments in China; Samsung also made the **Exynos 2700** official with AI matrix/NPU upgrades.
- KTransformers, Magnitude, and new Basalt community rows add heterogeneous-inference fixes and consumer-GPU benchmark data.

## AI hardware and silicon

**Intel Crescent Island: more than 2 million China purchase commitments**  
Event: 2026-12-22 01:33 EST (Reuters; TechPowerUp followed at 03:40 EST).

Reuters reports that ByteDance, Alibaba, and Tencent are among customers committed to buy more than 2 million Intel Crescent Island chips, potentially worth $16–22 billion; one source said no firm orders had been placed. Intel is reportedly pricing the chips at $8,000–$11,000, can supply more than 500,000 annually, targets 1 million a year, and expects mass production in Q2 2027. TechPowerUp describes the D270 with 32 Xe3P cores, 256 XMX engines, 32 MB of unified L2 cache, and up to 480 GB of LPDDR5X in partner configurations (160 GB in Intel-branded cards).

**Why it matters:** Intel is pitching Crescent Island as an alternative to NVIDIA's RTX Pro 5500 in China, but export controls, uncertain order binding, and supply-versus-demand remain constraints.

**Local inference:** Data-center inference accelerator, not a consumer/local-inference device; 160–480 GB LPDDR5X depending on configuration, with mass production expected in Q2 2027.

Source: Reuters, “EXCLUSIVE: Intel wins major China AI chip commitments as Nvidia falters,” published 2026-12-22 01:33 EST (timestamp confirmed by MarketScreener) — https://www.reuters.com/world/china/intel-wins-major-china-ai-chip-commitments-nvidia-falters-2026-12-22/
Source: MarketScreener syndication, published 2026-12-22 01:33 am EST — https://www.marketscreener.com/news/intel-wins-commitments-in-china-for-more-than-2-million-crescent-island-ai-chips-according-to-a-sou-ce7850d3df88f121
Source: TechPowerUp, published 2026-12-22 08:40:57 UTC — https://www.techpowerup.com/356035/chinese-hyperscalers-order-two-million-intel-crescent-island-gpus-worth-usd-20-billion
Source: StockAnalysis, published 2026-12-22 04:55 AM ET — https://stockanalysis.com/news/intel-china-ai-chip-commitments-crescent-island/

**Samsung Exynos 2700 goes official with AI matrix and NPU upgrades**  
Event: 2026-12-22 05:47 EST (VideoCardz 10:47 GMT).

Samsung's official product page lists a second-generation 2nm SoC with a 40K MAC NPU rated up to 33% better performance and 50% better efficiency, CPU gains up to 19% with 38% better efficiency, and an Xclipse 970 GPU with up to 33% better performance and 40% better efficiency. It also lists dedicated WMMA matrix acceleration with up to 4x computational throughput, ENSS 2.0, and Side-by-Side packaging with up to 20% lower thermal resistance. Notebookcheck reports LPDDR5X rather than LPDDR6 and an expected Galaxy S27 debut in early 2027; the performance figures are Samsung's internal comparisons against Exynos 2600.

**Why it matters:** Two SME2 matrix units and dedicated WMMA hardware could improve on-device agentic AI, but Samsung does not confirm AMD/RDNA5 graphics and the figures are not independently verified here.

**Local inference:** Mobile SoC for Galaxy S27-class devices in early 2027; on-device NPU/GPU with LPDDR5X, with no desktop VRAM figure supplied.

Source: VideoCardz, published 2026-12-22 10:47 GMT — https://videocardz.com/newz/samsung-announces-exynos-2700-mobile-soc-makes-no-mention-of-amd-rdna5-graphics
Source: Samsung Semiconductor, Exynos 2700 official specifications (accessed 2026-12-22) — https://semiconductor.samsung.com/processor/mobile-processor/exynos-2700/
Source: Notebookcheck, published 2026-12-22 — https://www.notebookcheck.net/Exynos-2700-goes-official-Samsung-claims-up-to-33-higher-GPU-performance.1485887.0.html

## Model releases

**Sage-A1.5-27B open weights + day-0 Q4_K_M GGUF**  
Event: 2026-12-21 22:58 EST (HF createdAt 2026-12-22T03:58:31Z); Q4_K_M GGUF at 23:19 EST (04:19:40Z).

Shanghai AI Laboratory released a dense 27-billion-parameter Apache-2.0 model built on Qwen3.8-27B and Sage-A1.5, with agentic subagents, verification mode, and tool use. The model card reports GAIA 93.2, MatTools 59.1, MLE-Lite 77.3, and first place among comparable models on 10 of 18 benchmarks; these are lab-reported results. The HF API lists approximately 55.6 GB of files for the base repository and approximately 16.8 GB for the Q4_K_M GGUF repository.

**Why it matters:** This is a new open-weight scientific/agentic model with an immediate GGUF quant, rather than a weights-only release.

**Local inference:** The base repository is about 55.6 GB of files; Q4_K_M is about 16.8 GB on disk, so target a 24–32 GB GPU or DGX Spark/CPU offload. A 16 GB RTX 5060 Ti is not a clean full-VRAM fit.

Source: HF API, createdAt 2026-12-22T03:58:31Z — https://huggingface.co/api/models/InternScience/Sage-A1.5-27B
Source: Sage-A1.5-27B model card — https://huggingface.co/InternScience/Sage-A1.5-27B
Source: HF API for Q4_K_M GGUF, createdAt 2026-12-22T04:19:40Z — https://huggingface.co/api/models/InternScience/Sage-A1.5-27B-Q4_K_M-GGUF
Source: Q4_K_M GGUF model card — https://huggingface.co/InternScience/Sage-A1.5-27B-Q4_K_M-GGUF

## Community spins and quantizations

**Supra2.7-M3-Base: 100M pure-Mamba base model**  
Event: 2026-12-22 05:14 EST (HF createdAt 2026-12-22T10:14:14Z).

SupraLabs released an Apache-2.0 Mamba3 SISO model with 102,114,624 parameters, 12 blocks, a 262,144-token training context, pure state-space processing without attention layers, and a fixed recurrent state of about 9 MiB. The card reports 204 MB of BF16 weights (408 MB FP32), reference decoding at 1,540 tok/s prefill and 64 tok/s decode on a 4 GB GTX 750, and training on one RTX PRO 6000 Blackwell 96 GB. It is base-only with no instruction tuning; its reported mean score of 39.01 trails Supra2.6-Pro-Base at 42.45.

**Why it matters:** The constant-state architecture is interesting for tiny local experiments, but it is not a general assistant and long-context recall is only partial at 32k–64k.

**Local inference:** 204 MB BF16 or 408 MB FP32; the reference used 423 MB peak VRAM on a 4 GB GTX 750, with a fixed 9.25 MiB state and no KV cache.

Source: HF API, createdAt 2026-12-22T10:14:14Z — https://huggingface.co/api/models/SupraLabs/Supra2.7-M3-Base
Source: Supra2.7-M3-Base model card — https://huggingface.co/SupraLabs/Supra2.7-M3-Base

**Update on previously reported LFM2.5 CPU routing: AMD publishes W4A16 and W8A8 checkpoints**  
Event: 2026-12-21 20:51 EST for W8A8 and 21:18 EST for W4A16 (HF createdAt 2026-12-22T01:51:52Z and 02:18:34Z).

AMD published official LLM Compressor checkpoints for LiquidAI's LFM2.5-24B-A2B: W4A16 is 11.9 GiB (about 73% smaller) and W8A8 is 22.6 GiB (about 49% smaller). The cards report GSM8K recovery of 98.19% and 100.66% versus BF16, with vLLM 0.35.0, ZenDNN 6.2.0, and ZenTorch 2.14.0.5; W4A16 requires `VLLM_CPU_INT4_W4A8=1`.

**Why it matters:** These are material new quant tiers for the previously reported LFM2.5 CPU-routing work (ledger 2026-11-28), giving AMD EPYC users official CPU-only MoE options.

**Local inference:** AMD EPYC CPU inference only, not GPU inference; 11.9 GiB or 22.6 GiB on disk, with no VRAM requirement.

Source: HF API for W8A8, createdAt 2026-12-22T01:51:52Z — https://huggingface.co/api/models/amd/LFM2.5-24B-A2B-w8a8-llmcompressor
Source: W8A8 model card — https://huggingface.co/amd/LFM2.5-24B-A2B-w8a8-llmcompressor
Source: HF API for W4A16, createdAt 2026-12-22T02:18:34Z — https://huggingface.co/api/models/amd/LFM2.5-24B-A2B-w4a16-llmcompressor
Source: W4A16 model card — https://huggingface.co/amd/LFM2.5-24B-A2B-w4a16-llmcompressor

## Inference software and benchmarks

**Strata 0.2.38 adds out-of-box Muse Glimmer 1.5 30B support**  
Event: 2026-12-22 03:24 EST (GitHub published 2026-12-22T08:24:13Z).

Strata's release adds full support for Meta Muse-Glimmer 1.5 30B across NVIDIA, AMD, Intel Arc, and Apple Silicon M1–M5, with official GSQ-RCO and Unsloth quants, DFlash-2 drafting, vision/thinking modes, and automatic GPU memory tuning. The release notes report RTX 5060 Ti 16GB GSQ-RCO-IQ2_XS/IQ3_S plain speeds of 42/34 tok/s and normal chat/code speeds of 64/58 tok/s; DGX Spark 122 GB reports 15/11 tok/s plain.

**Why it matters:** This is a one-click local deployment path for a 30B model on consumer hardware, with hardware-specific measurements; the numbers are vendor-reported rather than independent benchmarks.

**Local inference:** RTX 5060 Ti 16GB with IQ2_XS/IQ3_S (42/34 plain tok/s; 64/58 normal chat/code); DGX Spark 122 GB (15/11 plain tok/s).

Source: GitHub release, published 2026-12-22T08:24:13Z — https://github.com/Niko1221/Strata/releases/tag/v0.2.38

**KTransformers v0.7.3 adds Qwen4 inference and on-demand expert loading**  
Event: 2026-12-22 01:57 EST (GitHub published 2026-12-22T06:57:58Z).

Version 0.7.3 enables on-demand expert loading by default for eligible BF16 fine-tuning and adds Qwen4-35B-A3B text inference with CPU routed experts and a GPU shared expert, plus CUDA Graphs at batch sizes 1, 2, 4, and 8. The release notes report Qwen4 BF16 on one RTX 5090 with 22 CPU threads improving from 15.73 to 37.57 output tok/s (FP8: 15.03 to 36.69), and add Intel Panther Lake XMX/NPU and Arm/Ascend training support.

**Why it matters:** Heterogeneous CPU/GPU MoE inference and fine-tuning can change what fits on a single GPU; the quoted Qwen4 numbers are RTX 5090 results, not 5060 Ti results.

**Local inference:** Single RTX 5090 with CPU offload in the release measurements; a 5060 Ti 16GB setup would require CPU expert offload and is not directly benchmarked here.

Source: GitHub release, published 2026-12-22T06:57:58Z — https://github.com/kvcache-ai/ktransformers/releases/tag/v0.7.3

**Magnitude 0.3.48 fixes Adreno X2-90 and AMD Vulkan compute paths**  
Event: 2026-12-21 17:54 EST (GitHub published 2026-12-21T22:54:23Z; assets uploaded 22:52–22:54Z).

Magnitude 0.3.48 fixes Vulkan `compute_numerics` and single-view shader compilation failures on Qualcomm Adreno X2-90 GPUs (issue #688), including a probe revision bump and shader interface changes. It also removes Windows AMDVLK/LLPC compute shader hazards across 25 Qwen3.6/Qwen4 MoE, projection, routing, recurrent, attention, drafting, and normalization kernel families (#716), and disqualifies GPUs that fail mandatory floor probes so they can fall back to a healthy GPU or CPU.

**Why it matters:** These are capability fixes for local inference on Qualcomm Adreno and AMD Vulkan hardware, not just cosmetic changes.

**Local inference:** Windows ARM64 Adreno X2-90 and AMD RDNA/LLPC Vulkan systems; no new VRAM requirement, but affected model loads may now work or fall back cleanly.

Source: GitHub release, published 2026-12-21T22:54:23Z — https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev/cli%400.3.48
Source: Adreno X2-90 issue #688 — https://github.com/magnitudedev/magnitude/issues/688
Source: AMD Vulkan issue #716 — https://github.com/magnitudedev/magnitude/issues/716

**Basalt #3981: Qwen4 STQ 2.750bpw on RTX 5060 Ti 16GB**  
Event: merged 2026-12-22 02:12 EST (2026-12-22T07:12:37Z).

A community-submitted Basalt row covers the florian862-art STQ 2.750bpw-12GB pack (PAIR1 v8, STQ_P1_N48), with all experts in VRAM on one 16 GB card and the built-in DFlash2 drafter. The PR reports decode at 330.0 tok/s (conv 189.4, struct 439.5, prose 166.5), prefill at 3,922.8 tok/s for 16K and 5,443.5 tok/s for 64K.

**Why it matters:** This adds a public 16 GB consumer-GPU data point for a 35B-A3B MoE quant; it is community-submitted rather than an independent benchmark.

**Local inference:** RTX 5060 Ti 16GB with all experts in VRAM; 330 tok/s decode reported.

Source: GitHub PR #3981, merged 2026-12-22T07:12:37Z — https://github.com/jesdga95/basalt/pull/3981

**Also noted — Basalt #4013: Qwen4 STQ 2.75bpw on RTX 5060 Laptop GPU 8GB**  
Event: merged 2026-12-22 07:27 EST (2026-12-22T12:27:35Z).

A community row was added for an i9-14900HX/31 GB Linux system using Basalt 0.9.0. The PR body provides no throughput figures, only validation that the benchmark JSON passed.

**Why it matters:** This extends the public benchmark set to an 8 GB laptop GPU, but without numbers it is a coverage data point rather than a performance claim.

**Local inference:** RTX 5060 Laptop GPU 8GB; no tok/s figure supplied.

Source: GitHub PR #4013, merged 2026-12-22T12:27:35Z — https://github.com/jesdga95/basalt/pull/4013

**Basalt #4016: Mistral-5-Nano MXFP4 on RTX 5060 Ti 16GB**  
Event: merged 2026-12-22 07:43 EST (2026-12-22T12:43:12Z).

A community-submitted Basalt v0.10.0 row covers Mistral-5-Nano MXFP4 with int8 KV on Windows, using the community-1 preset on an RTX 5060 Ti 16GB (180 W), Core Ultra 9 285K, and 191 GiB RAM. The PR reports decode at 123.6 tok/s, prefill at 3,790.8 tok/s for 16K and 4,078.6 tok/s for 64K; validation scripts passed.

**Why it matters:** This adds a new Mistral-5-Nano MXFP4 consumer-GPU benchmark point at the edge of the fire window.

**Local inference:** RTX 5060 Ti 16GB; 123.6 tok/s decode reported.

Source: GitHub PR #4016, merged 2026-12-22T12:43:12Z — https://github.com/jesdga95/basalt/pull/4016

## Just missed the window

- **SGLang v1.0.1 — tag/commit pre-window; not counted as a new item.** The GitHub tag object and commit are dated 2026-12-19T00:26:50Z (2026-12-18 19:26 EST), while the release object was published 2026-12-22T05:08:06Z (00:08 EST). The release notes include PyTorch 2.15/CUDA 13.4, training-free loop, NVFP4 online quantization, and GGUF/ComfyUI FP8 loading, but the underlying tag predates this window. Source: GitHub release, published 2026-12-22T05:08:06Z — https://github.com/sgl-project/sglang/releases/tag/v1.0.1 ; tag API `repos/sgl-project/sglang/git/ref/tags/v1.0.1` (tagger 2026-12-19T00:26:50Z).

## Coverage notes

- Verified: 11 report units (2 hardware, 1 model release, 2 community/base/quant, 6 inference/benchmark), comprising 10 new items and 1 update on previously reported LFM2.5 CPU routing. The SGLang footnote is not counted.
- Ledger dedupe: 11 candidates suppressed as already reported (8 prior report units + 3 repeat missed footnotes). One new missed footnote was added for SGLang v1.0.1.
- Window exclusions: AMD EPYC 9006 SP8 primary blog was 2026-12-21T08:57-08:00; Neutree page time was 2026-12-21T00:00Z; Vals RSS was 2026-12-21T12:00Z; Phonon-small's original publication was 2026-12-15; HP/GIGABYTE RTX Spark X posts decoded to 2026-12-21 13:43/15:40 UTC. These were not counted as new in-window items.
- Coverage limitations: r/LocalLLaMA anonymous Atom returned 429 then 404; HN/HF/GitHub sweeps and the outlets above were used instead. Some vendor benchmark figures are self-reported and are labeled as such.
