# AI Hardware & Local Models Brief — Fujitsu PHOTON 10×, Ergo on 8× DGX Spark, Qwen4 NPU Quants

**Window: 2026-12-04 13:14 EST → 2026-12-04 18:06 EST** (17:45 fire, running late; previous fire → now)

- **Fujitsu claims ~10× transformer-inference throughput** with its Kozuchi PHOTON architecture, which converts open-weight models into a hierarchical form; it also trained a Japan-developed PHOTON 35B A3B that it says beats Gemma 4 26B A4B across 26 benchmarks.
- **ServeTheHome got Amazon's 1.1T Ergo running on an 8× GB10 (DGX Spark) cluster** — 15.5–18.9 tok/s decode, ~890–1080 tok/s input, a 524K-token prompt in ~9m50s — after a 512GB Mac Studio couldn't hold it.
- **Allwinner's V883** pairs a 4 TOPS INT8 NPU with five RISC-V cores and 4K AI-ISP for industrial vision, and **Minisforum cut the 192GB MS-S1 Max** (Ryzen AI Max+ 495) from $7,399 to $6,599 while swapping in the non-Pro APU.
- **Qwen4 community quants moved to hardware-specific territory**: a Hexagon-NPU Q4_0 build needing 48GB+ Snapdragon, a DFlash2 speculative-decode draft, and an NVFP4 decensored quant hitting ~56 tok/s on DGX Spark.

## AI hardware and silicon

**Fujitsu Kozuchi PHOTON: ~10× inference throughput via open-weight model conversion** (event: 2026-12-04)
Fujitsu announced Kozuchi PHOTON, an architecture that restructures any transformer-based open-weight model into hierarchical "meaningful units" to cut inference compute and memory. In Fujitsu's own GPU tests (one PRIMERGY GX2580 M8s node, 4 of 8 NVIDIA B300s, 15:1 input:output, 90% KV-cache hit rate), converting Laguna S 2.1 (118B) yielded 11.4× inference throughput at ~1M-token long-document workloads and Inkling 2 Small (594B) 9.3×; the headline is "~10×." Fujitsu also trained PHOTON 35B A3B from scratch, scoring a 56.5% geometric mean over 26 benchmarks vs Gemma 4 26B A4B's 37.6%, and says the technique can collapse a ten-GPU-server coding workload to one. These are vendor-reported PoC numbers; customer trials began December 4.
- Why it matters: it targets the inference-cost wall directly — if it generalizes beyond Fujitsu's stack, it changes how much hardware a given open-weight model needs.
- Local inference: conversion applies to open-weight checkpoints; measured on 4× B300, with Fujitsu pledging future validation on its many-core, SVE2-equipped MONAKA CPU. No weights or converted artifacts have been published yet.
- Source: Fujitsu Newsroom, "Fujitsu accelerates transformer-based LLMs up to 10x with new AI architecture and model conversion technology," 2026-12-04 — https://global.fujitsu/en-global/pr/news/2026/12/04-02
- Source (surfacing): Hacker News, 2026-12-04 14:56 EST — https://news.ycombinator.com/item?id=50765976

**Allwinner V883: 4 TOPS INT8 NPU industrial-vision SoC** (event: 2026-12-04)
CNX Software detailed the V883, a five-core RISC-V vision SoC (quad XuanTie C907 at 1.8 GHz plus a 600 MHz E907 MCU) with a 4 TOPS INT8 NPU, 4K@30 AI-ISP, and interfaces for up to 16 HD cameras and two HD displays. A pin-compatible V883M variant drops to a 3 TOPS NPU. Allwinner is pitching it with ThunderWorkbench, an AI-assisted driver/tuning toolchain; SBCWiki found the extra V883M detail.
- Why it matters: another low-power edge NPU option for multi-camera on-device inference, with the toolchain story aimed at shortening bring-up.
- Local inference: embedded, 32-bit DDR3/LPDDR4X class, −40 to +85 °C; edge-camera class, not a workstation GPU target.
- Source: CNX Software, "Allwinner V883 SoC features five RISC-V cores and a 4 TOPS NPU for industrial 4K AI vision applications," 2026-12-04 — https://www.cnx-software.com/2026/12/04/allwinner-v883-soc-features-five-risc-v-cores-and-a-4-tops-npu-for-industrial-4k-ai-vision-applications/

**Minisforum cuts 192GB Ryzen AI Max+ 495 mini PC to $6,599, swaps in non-Pro APU** (event: 2026-12-04 15:59 EST)
TechPowerUp reports Minisforum's MS-S1 Max line now offers the Ryzen AI Max+ 495 (non-Pro) alongside the Pro 495, with the 192GB unified-memory / 2TB-SSD config dropping from as high as $7,399 to $6,599 on Minisforum's shop. The chassis uses phase-change cooling for a claimed 160 W peak / 120 W sustained on the Radeon 8060S iGPU, with dual 10 GbE, dual USB4 V2 (80 Gbps), and a vacant PCIe Gen4 x4 slot.
- Why it matters: price/perf movement on a 192GB unified-memory local-AI box matters for anyone sizing big-quant or long-context inference without discrete VRAM.
- Local inference: up to ~160GB allocatable to the iGPU; desktop-class, expandable storage/network — a DGX-Spark-adjacent price point.
- Source: TechPowerUp (Cpt.Jank), 2026-12-04 15:59 EST — https://www.techpowerup.com/355501/minisforum-swaps-out-ryzen-ai-max-pro-495-and-drops-price-on-ryzen-ai-max-495-mini-pc

### Also noted (hardware)
- ASUS unveiled the UGen Arc Pro B65 Super 32GB custom card — 20 Xe2 cores, ECC GDDR6, dual-slot blower, 2,750 MHz (14.6% above the 2,400 MHz reference) — a new AIB implementation of the previously reported Arc Pro B65 Super (TechPowerUp, 2026-12-04 15:45 EST).

## Model releases

No new first-party base-weight flagship was disclosed inside this window. The Qwen4-35B-A3B family, MedGemma 2, and Amazon Ergo were all reported in earlier fires; today's activity is community quantization and benchmarking of those weights (below), not a new release. Fujitsu's PHOTON 35B A3B (above) was announced but its weights were not published.

## Community spins and quantizations

**Qwen4-35B-A3B quants go hardware-specific: Hexagon NPU, DFlash2 draft, NVFP4** (events: 2026-12-04 15:15–17:45 EST)
The post-release Qwen4 quant wave turned toward specific accelerators in this window. `expedient-ai/CTRL-35B-A3B-NPU-Preview` (20:34Z) is a Qwen4-35B-A3B history-QA VLM finetune packed as a Q4_0 GGUF (36.2GB) in the two block formats llama.cpp's Hexagon HTP kernels implement, with the 20B n-gram engram kept in IQ4_NL on CPU; it needs a 48GB+ Snapdragon X system and has not yet been benchmarked on hardware. `linsonkurian/Qwen4-35B-A3B-Dflash2-GGUF` (22:40Z) converts the RadixArk DFlash2 checkpoint into a 0.4B BF16 speculative-decode draft sidecar (block size 8, `--spec-draft-n-max 7`). `BelleBall123/Qwen4-35B-A3B-heretic-NVFP4-GGUF` (20:15Z) abliterates Qwen4 (83→2 refusals/100, KL 0.036) and quantizes routed experts to NVFP4 at 43.8GB with MTP kept, reporting ~56 tok/s on a DGX Spark.
- Why it matters: these are examples of quantization targeting a particular silicon path (Hexagon NPU, NVFP4, speculative decode) rather than generic GGUF ladders — the hardware fit is the point.
- Local inference: 48GB+ Snapdragon X for the NPU build; ~44GB for the NVFP4 build; the DFlash2 draft is a companion to a Qwen4 target on ordinary local GPUs.
- Source: Hugging Face model cards — https://huggingface.co/expedient-ai/CTRL-35B-A3B-NPU-Preview ; https://huggingface.co/linsonkurian/Qwen4-35B-A3B-Dflash2-GGUF ; https://huggingface.co/BelleBall123/Qwen4-35B-A3B-heretic-NVFP4-GGUF

**Broader Qwen4 quant cluster** (events: 2026-12-04 15:34–17:45 EST)
A wider cluster of Qwen4-35B-A3B spins landed in-window: `soyaakinohara/...-Uncensored-ja-fixed-MXFP4-GGUF` (19:49Z, 3 likes), `FreedomAISVR`'s MTP-NVFP4 and MTP-MXFP4-MoE builds (20:08Z), `Aurealibe`/`PersonneAdmin` OBLITERATED GGUFs, `InterpreticAI` Uncensored-v2 IQ3_XXS/Q8_0 tiers, and abliterated/refusal-projection LoRAs. `Xylolabs` posted GGUFs of MedGemma 2 26B-A4B and E4B (22:15–23:05Z), and `mradermacher` added imatrix tiers (Mzansi-Qwen3.5-4B, OpenFrogNano-4B, Neuron-27B).
- Why it matters: breadth, not a single breakout — the community is saturating the new 35B MoE with every format and alignment spin.
- Local inference: mostly 24–48GB-class GGUF tiers; Nvidia/AMD GPUs and Apple Silicon via llama.cpp/MLX.
- Source: Hugging Face models API, created 18:14–23:06Z (partial, ~60-record cap) — https://huggingface.co/api/models?filter=gguf&sort=createdAt&direction=-1&limit=60

## Inference software and benchmarks

**Amazon Ergo 1.1T on an 8× GB10 cluster: 15.5–18.9 tok/s decode, 524K-token prompt in ~9m50s** (event: 2026-12-04 14:00 EST)
ServeTheHome ran Amazon's 1.1T-parameter, 55B-active open-weight MoE on an 8× NVIDIA GB10 (DGX Spark) cluster with ~1TB effective memory, using the Arm64 vLLM image with official MXFP4 Ergo and BF16 DSpark checkpoints held on NAS. With the supported draft model, decode landed at 15.5–18.9 tok/s and input at ~890–1080 tok/s; a 524,000-token test finished in ~9m50s. A Mac Studio M5 Ultra 512GB plus a 256GB Studio over Thunderbolt only managed 10–11 tok/s and could not fit the MLX conversion — a direct DGX-Spark-class win for very large MoEs.
- Why it matters: a concrete, reproducible local-hardware ceiling for the largest open MoEs — and a note that even $46K of Mac Studio cannot match the GB10 cluster here. (Ergo itself was reported 2026-12-01; this is a new in-window benchmark.)
- Local inference: 8× GB10 / ~1TB aggregate; sub-20 tok/s decode — usable for infrastructure-agent tasks, not interactive.
- Source: ServeTheHome (Patrick Kennedy), "Amazon Ergo 1.1T MoE Model Running on the 8x NVIDIA GB10 Cluster," 2026-12-04 14:00 EST — https://www.servethehome.com/amazon-ergo-1-1t-moe-model-running-on-the-8x-nvidia-gb10-cluster/

**SEMQ AI Reproducibility Index: self-hosted embeddings hold at FP32, collapse at BF16** (event: 2026-12-04 15:46 EST)
The Register covered SEMQ Group's AI Reproducibility Index, an initial benchmark of 14 embedding models (5 hosted, 9 self-hosted). Self-hosted models hit 100% output agreement at FP32, but dropped to near-zero agreement when switched to BF16; hosted models varied widely (Gemini Embedding 001 100%, OpenAI text-embedding-3-large 84.5%, Mistral Embed 69.9%, Voyage-4-large 50%, Cohere Embed v4 16.9%). SEMQ's point is that consistency is a property of the serving stack, not simply of self-hosting.
- Why it matters: directly relevant to anyone running local embedding/RAG stacks — precision choice can silently change retrieval behavior even when "self-hosted."
- Local inference: on-prem embedding servers; the FP32-vs-BF16 finding is a hardware/precision decision with reproducibility consequences.
- Source: The Register (Thomas Claburn), 2026-12-04 15:46 EST — https://www.theregister.com/ai-and-ml/2026/12/04/researchers-try-and-pin-down-exactly-how-fickle-ai-is-with-its-changing-answers/5314777

**Inference-engine merge wave (in-window commits)** (events: 2026-12-04 18:14–23:06Z)
- llama.cpp: Hexagon FlashAttention optimizations and MatMul quant-scale follow-up (#33741, 22:14Z), fused GLU + W8A8 rescale matmul optimization (#33581, 19:14Z), chat media tagging via jinja bitmask (#33555), qwen3-coder named `tool_choice` (#33701).
- vLLM: Qwen4Exp small-M HC up/gate/mix kernel on SM120 (#71783, 22:55Z), AITER bumped to 0.1.30.post2 (#69442), MiniMax-M3.1 ROCm Mono decode over NVFP4 K/V/index caches (#69734), SM90 FP8-KV attention on native FA4 (#63139).
- SGLang: `inkling2` routed-quant rcp kernel (#52630), Nemotron 3.5 Parse support (#47500), DSA prefill split by rows across head-sharded ranks / ShardQ (#53167), loading community GGUF transformers by checkpoint name (#55205).
- TensorRT-LLM: MiniMax-M3 SM103 fullgraph prefill support (#23090).
- Ollama: Qwen4 reasoning-effort levels in renderers (#20178), Inkling 2 Mini Metal speedup (#20127).
- Why it matters: Qwen4, DFlash2-style spec decode, Hexagon/NPU and NVFP4 paths are being hardened across all major engines the day after the weights landed.
- Local inference: consumer-GPU and NPU-friendly paths (SM120, ROCm R9700/Strix Halo CI, Hexagon HTP) plus datacenter SM90/SM103.
- Source: GitHub commit APIs — https://github.com/ggml-org/llama.cpp/commits , https://github.com/vllm-project/vllm/commits , https://github.com/sgl-project/sglang/commits , https://github.com/NVIDIA/TensorRT-LLM/commits , https://github.com/ollama/ollama/commits

## Coverage notes

9 verified report units (2 hardware leads, 1 hardware also-noted, 1 benchmark lead, 3 community-quant/ladder roundups, 1 reproducibility benchmark, 1 engine-merge roundup); 0 re-listed. Ledger dedupe suppressed ~12 as already reported from the 08:42 and 13:14 fires (Qwen4 base + first-party GGUFs + day-0 recipes, Qwen4 ablit cluster, Arc Pro B65 Super reference, V-Color 128GB RDIMM, YMTC NAND) plus the previously reported Ergo and MedGemma 2 base weights. No new base-weight flagship and no just-missed footnotes this run. r/LocalLLaMA lane dead (both `search.rss` and `sub` .rss returned 404); web_search flaky (several queries failed); VideoCardz feed failed to fetch; HF `createdAt` list capped near 60 records (partial); Techmeme river dominated by NVIDIA CEO/governance/export-control items, out of scope. Fujitsu's performance claims are vendor-only — no independent second source found in-window.
