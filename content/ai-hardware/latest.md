# AI Hardware & Local Models Brief — 2026-12-30 20:33 EST (catch-up retry)

Window: **2026-12-30 07:45 EST → 2026-12-30 20:33 EST** — catch-up retry for the failed 12:45 EST edition; previous completed fire → helper-verified now. New items only; underlying event dates and the `reported.md` ledger govern.

## TL;DR

- **vLLM #79062** enables full CUDA graphs for non-causal NVFP4 drafts on SM10x. The author's GB300 TP4 table rises from 183 to 447 tok/s at one user and 564 to 1,081 tok/s at four users; real-draft acceptance is essentially unchanged (4.59 → 4.58).
- **Innosilicon's first public specification report** claims a commercial DRAM-on-Logic processor with up to 32 TB/s of memory bandwidth. The customer, application and memory configuration are undisclosed, and the figure is not independently verified.
- **Community quantization remains active:** a 12 GB Muse-Glimmer EXL3 package, a 10.1 GB Qwen3.8 LayerFit MLX build, Arete-27B NVFP4, and an aligned Ling-3.3 DSpark drafter all have primary model cards and hardware-fit notes.
- **llama.cpp adds native DFly2 drafting for HY4 Flash**, while an Unsloth mapped-file prompt-chain change improves long-prompt reads on 12 GB NVIDIA cards. Both include author-measured, hardware-specific caveats.
- **Lambda reports early CPO latency results** (3.8% small-scale, 10.1% large-cluster), updating the previously reported CPO deployment story; NVIDIA's open-source Nouveau/NVK stack remains around 60% of proprietary driver performance in Phoronix's year-end tests.

## AI hardware and silicon

**Innosilicon reports a commercial DRAM-on-Logic processor with a claimed 32 TB/s memory subsystem**

Event date: first public specification report, 2026-12-30 13:20 UTC (08:20 EST). The physical demonstration was at TSMC's 2026-11-24 OIP Ecosystem Workshop; that earlier phase is excluded.

Tom's Hardware says Innosilicon displayed what appears to be one of the industry's first commercial DRAM-on-Logic implementations, with multiple DRAM dies stacked directly on a compute die. The company told Tom's that it was an actual product, but did not identify the customer, application or memory configuration. The claimed up-to-32 TB/s figure is described as equivalent to 16 HBM4 stacks at 8 GT/s; Tom's explicitly questions whether it could be a typo, and no independent benchmark was disclosed.

**Why it matters:** vertical memory integration could reduce memory-access latency and energy while freeing die area, but bonding yield, pre-bond DRAM testing and thermal constraints remain unresolved. This is a specification claim to investigate, not a shipping specification for capacity planning.

**Local inference:** data-center accelerator/IP rather than a local GPU or model; no consumer VRAM, price or availability target was disclosed.

Source: Tom's Hardware, “China's Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s,” 2026-12-30 13:20 UTC — https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps  
Source: TMCnet, “DRAM-on-Logic Chip Claims 32 TB/s of Memory Bandwidth,” 2026-12-30 (date-only corroboration; notes the 2026-11-24 workshop and lack of independent verification) — https://insight.tmcnet.com/insight/dram-on-logic-chip-claims-32-tbs-of-memory-bandwidth-03ec31  
Source: migovi, “Innosilicon demos commercial 32 TB/s DRAM-on-Logic chip,” 2026-12-30 (syndicated/secondary coverage) — https://migovi.com/en/innosilicon-trinh-dien-chip-dram-on-logic/

**Update on previously reported Lambda/NVIDIA CPO cluster: early latency measurements**

Event date: 2026-12-30 13:11 UTC (08:11 EST). This is an update on ledger entry `2026-11-16 | ServeTheHome/NVIDIA/Lambda | lambda-nvidia-photonics-cpo-quebec`, not a claim that CPO launched in this window.

Lambda says it began fielding NVIDIA Quantum-X CPO switches earlier this year. The Register reports early Lambda testing with a 3.8% latency reduction at small scale, growing to 10.1% in larger clusters; NVIDIA claims up to 3.5× power efficiency and 10× resilience versus pluggable optics. A 800 Gbps pluggable can draw about 30 W, or 4.3 kW across a 115.2 Tbps switch, while CPO can consolidate a failure into dozens of ports and still lacks years of production history.

**Why it matters:** the new measurements update the power/latency case for large AI training and inference fabrics, but do not make CPO a homelab or single-GPU optimization.

**Local inference:** Lambda GB300 NVL72 and Vera Rubin NVL144-class clusters; no single-device local-inference target.

Source: The Register, “Less power, less complexity, less latency: Lambda sings praise for CPO switching,” 2026-12-30 13:11 UTC — https://www.theregister.com/networks/2026/12/30/less-power-less-complexity-less-latency-lambda-sings-praise-for-cpo-switching/5318365  
Source: Lambda, “Silicon Photonics for AI Clusters: Performance, Scale, Reliability, and Efficiency,” 2025-11-21 (background on Lambda's CPO deployment) — https://lambda.com/blog/silicon-photonics-for-ai-clusters-performance  
Source: NVIDIA Technical Blog, “Scaling AI Factories with Co-Packaged Optics for Better Power Efficiency,” 2025-08-18 (background on the 3.5×/10×/1.3× claims) — https://developer.nvidia.com/blog/scaling-ai-factories-with-co-packaged-optics-for-better-power-efficiency/

**Open-source Nouveau/NVK reaches only about 60% of NVIDIA's proprietary Linux driver performance**

Event date: Phoronix, 2026-12-30 13:45 EST (18:45 UTC).

Phoronix tested Linux 7.4, Mesa 26.3.2 and NVIDIA 620.73.04 on RTX 4080 and RTX 5080. The open Nouveau+NVK stack reached 61% of the proprietary R620 result on the 4080 and 59% on the 5080; Vulkan ray tracing is incomplete and the Nova kernel driver is not yet an end-user option. These are gaming/graphics benchmarks, not AI token-throughput measurements.

**Why it matters:** open-source NVIDIA drivers are still not a drop-in replacement for the proprietary stack used for CUDA/AI workloads. The result is relevant to Linux packaging and driver choice, not evidence of an AI speedup.

**Local inference:** RTX 4080/5080 on Linux; no tokens/sec AI result is claimed.

Source: Phoronix, “Open-Source Nouveau + NVK Around 60% The Performance Of NVIDIA's Driver For 2026,” 2026-12-30 13:45 EST — https://www.phoronix.com/review/nvidia-nouveau-eoy2026 and https://www.phoronix.com/review/nvidia-nouveau-eoy2026/5  
Source: TechPowerUp, “Open-Source NVIDIA Nouveu Drivers on Linux Reach 60% Performance Parity with Proprietary Counterparts,” 2026-12-30 (secondary coverage) — https://www.techpowerup.com/356272/open-source-nvidia-nouveu-drivers-on-linux-reach-60-performance-parity-with-proprietary-counterparts

## Model releases

**TheCodahr Skeewy-27B gets a full GGUF ladder for the writing-style fine-tune**

Event date: quantization repository created 2026-12-31 00:19:14 UTC (2026-12-30 19:19:14 EST). The base fine-tune was created 2026-12-29 13:07:06 UTC (08:07:06 EST), so only the in-window quantization phase is counted.

Bartowski provides imatrix GGUFs from Q2_K (10.74 GB) through Q8_0 (29.05 GB), plus BF16, multimodal projector files and MTP layers. Q4_K_M is 17.38 GB and IQ2_XXS is 8.79 GB. The base card is CC BY-NC and explicitly documents hallucinations and coding regressions, so this is a niche writing-style spin rather than a general quality upgrade.

**Why it matters:** the ladder makes the fine-tune testable on consumer GPUs without BF16's roughly 55 GB footprint; the base card's quality caveats still need independent evaluation.

**Local inference:** Q4_K_M targets a roughly 24 GB GPU; IQ2_XXS fits a 16 GB class card with limited headroom or host-RAM offload. MTP and mmproj files are included.

Source: bartowski, “TheCodahr_Skeewy-27B-GGUF,” created 2026-12-31 00:19:14 UTC — https://huggingface.co/bartowski/TheCodahr_Skeewy-27B-GGUF and https://huggingface.co/api/models/bartowski/TheCodahr_Skeewy-27B-GGUF  
Source: TheCodahr, “Skeewy-27B” base model card, created 2026-12-29 13:07:06 UTC — https://huggingface.co/TheCodahr/Skeewy-27B and https://huggingface.co/api/models/TheCodahr/Skeewy-27B

## Community spins and quantizations

**Update on previously reported Muse-Glimmer-1.5-30B: MLP6 12 GB EXL3 package**

Event date: Hugging Face `createdAt` 2026-12-31 01:23:54 UTC (2026-12-30 20:23:54 EST). This is an update on ledger entry `2026-12-28 | HF/bitizer | Muse-Glimmer-1.5-30B-BD-GGUF`.

The independent community release assembles Honkware source quantizations into an EXL3 package with a 2.56-bit-per-weight decoder and 5-bit output head: 106 shards totaling 13.04 GB on disk. In text mode it loaded 8.284 GiB of target weights in VRAM plus 2.505 GiB of embeddings in pinned host RAM and retained 262,144 KV positions. On an RTX 4070 Ti 12 GB it measured 141.47 tok/s versus 136.31 tok/s for Honkware 2.5 H6; top-1 agreement was 89.691% versus 89.434%, and GPQA Diamond was 177/198 versus 174/198, with the card emphasizing sampling uncertainty and untested full-window quality/speed.

**Why it matters:** module selection may help 12–16 GB local inference, but the speed and quality deltas are author-measured rather than independently reproduced.

**Local inference:** tested on RTX 4070 Ti 12 GB; relevant to the 16 GB class, but not a claimed RTX 5060 Ti benchmark.

Source: mxritzgt, “Muse Glimmer 1.5 30B · Muse Plus MLP 6,” created 2026-12-31 01:23:54 UTC — https://huggingface.co/mxritzgt/Muse-Glimmer-1.5-30B-EXL3-2.56bpw-H5-12GB and https://huggingface.co/api/models/mxritzgt/Muse-Glimmer-1.5-30B-EXL3-2.56bpw-H5-12GB  
Source: upstream `meta-models/Muse-Glimmer-1.5-30B` model API, created 2026-12-10 (background) — https://huggingface.co/api/models/meta-models/Muse-Glimmer-1.5-30B

**Update on previously reported Arete-27B: NVFP4 cuts the artifact to 18.39 GiB**

Event date: Hugging Face `createdAt` 2026-12-30 15:46:20 UTC (10:46:20 EST). This is an update on ledger entry `2026-11-06 | Nous Research/HF | Arete-27B`.

IteraCompute's compressed-tensors W4A16 NVFP4 build reduces the upstream BF16 artifact from 50.96 GiB to 18.39 GiB (63.9% smaller), quantizing 400 LLM matrices while preserving the vision encoder, DeltaNet gates, embeddings, `lm_head` and norms in BF16 (5.64 GiB). The card reports 20.461 dB mean weight-reconstruction SQNR, but explicitly leaves end-to-end reasoning and multimodal quality for validation in the target vLLM/Transformers runtime.

**Why it matters:** it makes a 27B model practical on one workstation GPU without pretending the quantization is quality-neutral.

**Local inference:** the card targets one 24 GB RTX 4090 or one 32 GB RTX 5090; the upstream BF16 model needs 2×32 GB or 80 GB class memory.

Source: IteraCompute, “Arete-27B — NVFP4,” created 2026-12-30 15:46:20 UTC — https://huggingface.co/IteraCompute/Arete-27B-NVFP4 and https://huggingface.co/api/models/IteraCompute/Arete-27B-NVFP4  
Source: NousResearch, “Arete-27B” upstream card/API, created 2026-11-06 — https://huggingface.co/NousResearch/Arete-27B and https://huggingface.co/api/models/NousResearch/Arete-27B

**Update on the LayerFit TCQ family: Qwen3.8-27B 2.5-bit MLX build**

Event date: Hugging Face `createdAt` 2026-12-30 19:48:58 UTC (14:48:58 EST). This extends the previously reported LayerFit family; the related ledger entry is `2026-12-30 07:46 | HF/netprojects | gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-4bit`.

Netprojects' download is 10.1 GB, of which the text model is 9.1 GB (8.49 GiB), averaging 2.71 bits per weight with the vision tower retained in BF16 and image/tool support included. The card reports KL 0.0713, 88.2% same-next-token agreement and GSM8K 192/200; on an M5 Max with 128 GB it measured 34–36 tok/s decode and 414–710 prompt tok/s, with 13.7 GB peak memory at a 4,096-token prompt.

**Why it matters:** it brings a dense 27B vision-language model to Apple Silicon with measured fidelity and memory tradeoffs rather than an unverified quantization claim.

**Local inference:** recommended for 24 GB or larger Apple Silicon Macs; 16 GB is a stretch (12.1 GB short-prompt peak with tuned prefill), and the speed figures are from an M5 Max 128 GB.

Source: netprojects, “Qwen3.8-27B for Apple Silicon (MLX, 2.5-bit LayerFit TCQ),” created 2026-12-30 19:48:58 UTC — https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-2.5bit and https://huggingface.co/api/models/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-2.5bit

**Update on previously reported Ling-3.3-flash-exlr8: aligned DSpark drafter**

Event date: Hugging Face `createdAt` 2026-12-30 16:40:42 UTC (11:40:42 EST). This is an update on ledger entry `2026-12-29 | Hugging Face/kindlingai | Ling-3.3-flash-exlr8`.

The EXLR8 v4 K3 package quantizes three DSpark MoE draft layers, with 128 routed experts per layer at 3.0 bits per weight and a target-aligned dense override for taps 55, 63 and 71; storage is 3.84 GB. Alignment checks report greedy acceptance length 3.2471 → 3.2495, ground-truth acceptance 3.0615 → 3.0669, and mean Markov KL 4.3073 → 4.2974.

**Why it matters:** it pairs a speculative drafter with the existing 4.50-bit-per-weight Ling target instead of treating draft and target as unrelated quantizations; the measurements are card-reported, not independent.

**Local inference:** the draft is 3.84 GB. The target `k4p5-mxfp8` manifest is for 4× DGX Spark TP=4, 1M context, eight slots and FP8 KV; `bit265-mxfp8` targets 2× DGX Spark. A matching target and custom Trellis runtime are required.

Source: kindlingai, “Ling-3.3-Flash DSpark Drafter - EXLR8 v4 (K3),” created 2026-12-30 16:40:42 UTC — https://huggingface.co/kindlingai/ling-3.3-flash-dspark-exlr8 and https://huggingface.co/api/models/kindlingai/ling-3.3-flash-dspark-exlr8  
Source: kindlingai, “Ling-3.3-Flash - EXLR8 v4” target card/API — https://huggingface.co/kindlingai/ling-3.3-flash-exlr8 and https://huggingface.co/api/models/kindlingai/ling-3.3-flash-exlr8

## Inference software and benchmarks

**vLLM enables full CUDA graphs for non-causal NVFP4 drafts on SM10x**

Event date: PR #79062 merged 2026-12-30 14:01:36 UTC (09:01:36 EST).

The PR changes FlashInfer metadata to report `UNIFORM_BATCH` for non-causal attention with NVFP4 KV on SM10x/TRTLLM-gen, avoiding the eager-draft fallback while leaving variable-length capture off. The author's GB300 TP4 table rises from 183 to 447 tok/s at one user and from 564 to 1,081 tok/s at four users; adding FlashInfer #11576 gives 467 and 1,125 tok/s respectively. Real-draft acceptance length was 4.59 → 4.58, so the speed comes from graph capture rather than better draft quality; the speed table uses synthetic acceptance rates.

**Why it matters:** it removes per-draft launch overhead on Blackwell and can improve long-context speculative serving, but only for uniform draft batches and the specified backend/configuration.

**Local inference:** GB300 TP4 / SM10x Blackwell with NVFP4 KV and the TRTLLM-gen paged backend; relevant to DGX Spark/RTX PRO-class systems, not a universal consumer-GPU speedup.

Source: vLLM PR #79062, merged 2026-12-30 14:01:36 UTC — https://github.com/vllm-project/vllm/pull/79062 and https://api.github.com/repos/vllm-project/vllm/pulls/79062

**llama.cpp adds native DFly2 drafting for HY4 Flash**

Event date: PR #35929 merged 2026-12-30 19:11:12 UTC (14:11:12 EST).

The PR adds experimental schema-1 `hy_v4_next_dfly` sidecar support, sharing the target's embeddings, output head and selected MLA rows and avoiding checkpoint conversion. It supports greedy proposals and unquantized target KV. On one RTX PRO 6000 Blackwell, four slots with five proposals increased aggregate throughput from 201.26 to 282.27 tok/s (1.40×), with 9/12 exact target matches; the workload is small and exact agreement remains open.

**Why it matters:** it brings DFly2 speculative decoding to another open-weight family on workstation Blackwell, but the implementation is experimental and target/draft-specific.

**Local inference:** one RTX PRO 6000 Blackwell, CUDA 13.5, F16 KV, Q3_K_L target with CPU Engram; this is not a claimed RTX 5060 Ti result.

Source: llama.cpp PR #35929, merged 2026-12-30 19:11:12 UTC — https://github.com/ggml-org/llama.cpp/pull/35929 and https://api.github.com/repos/ggml-org/llama.cpp/pulls/35929

**Update on the Unsloth Qwen4 prompt-read line: mapped-file prompt chain on 12 GB NVIDIA cards**

Event date: PR #28813 merged 2026-12-31 00:31:14 UTC (2026-12-30 19:31:14 EST). This is an update on ledger entry `2026-12-30 07:46 | GitHub/Unsloth | PR-28544+28555`.

The PR sets existing llama.cpp switches for memory-mapped UD-Q4_K_XL+MTP models and increases prompt-read throughput by 1.23–1.45× on Linux PCs with about 32 GB of RAM. RTX 5070 examples include 8K prompts at 2,590 → 3,525 tok/s, 32K at 2,515 → 3,556 and 60K at 2,684 → 3,887; RTX 3060 examples are about 1.23–1.26×. Writing speed, memory use and disk reads were unchanged in the author's tests.

**Why it matters:** it improves long-prompt prefill on small NVIDIA cards without changing weights, but only measured on Linux 12 GB cards with enough RAM to lock experts; no Windows, WSL2, RTX 40, 10 GB or IQ3_XXS claim is made.

**Local inference:** RTX 5070/3060 12 GB class with about 32 GB of system RAM; not directly tested on an RTX 5060 Ti 16 GB.

Source: Unsloth PR #28813, merged 2026-12-31 00:31:14 UTC — https://github.com/unslothai/unsloth/pull/28813 and https://api.github.com/repos/unslothai/unsloth/pulls/28813

**Update on DeepSeek-V4.1-Flash-1214 BVT/Flare: in-window FLARE runtime package**

Event date: FLARE package created 2026-12-30 15:27:24 UTC (10:27:24 EST). The underlying checkpoint was created 11:07:19 UTC (06:07:19 EST), before the window. This is an update on ledger entry `2026-12-25 | HF/local-inference-lab | flare-bvt33-pair8k-2.60bpw`; only the in-window FLARE integration is counted.

The FLARE `gb202-tp2-dcp2` package targets 2× RTX PRO 6000 Blackwell 96 GB with C=32, 9,378,816 pure-VRAM KV tokens (8.0 GiB) and a 371.01 GiB package. The card reports Tetris coding at 420.14/406.56 tok/s average (582.8 peak), cold prefill at 27,954 → 33,085 tok/s, and C32 decode at 2,094.2/2,084.9 tok/s. These are custom CuTeDSL/FLARE, author-reported results, not stock-vLLM measurements.

**Why it matters:** it extends the previously reported BVT line with a new serving integration and larger KV pool; it is not a new base-weight release.

**Local inference:** 2× RTX PRO 6000 Blackwell 96 GB, TP2/DCP2, Flare v0.7.8+; the underlying weights phase is pre-window.

Source: local-inference-lab, “DeepSeek-V4.1-Flash-1214 BVT HYB-INT8 (PoC) 2.52 bpw for Flare,” created 2026-12-30 15:27:24 UTC — https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-BVT-HYB-INT8-PoC-2.52bpw-FLARE and https://huggingface.co/api/models/local-inference-lab/DeepSeek-V4.1-Flash-1214-BVT-HYB-INT8-PoC-2.52bpw-FLARE  
Source: voipmonitor, standalone BVT HYB-INT8 checkpoint/card, created 2026-12-30 11:07:19 UTC (pre-window weights phase) — https://huggingface.co/voipmonitor/DeepSeek-V4.1-Flash-1214-BVT-HYB-INT8-PoC-2.52bpw and https://huggingface.co/api/models/voipmonitor/DeepSeek-V4.1-Flash-1214-BVT-HYB-INT8-PoC-2.52bpw

## Also noted

**Wavlink WL-UTD62M Thunderbolt 5 dock review** — Event date: Tom's Hardware, 2026-12-30 16:00 UTC (11:00 EST). The 15-port dock has a 180 W adapter, 140 W host output, 2.5 GbE and an internal M.2 slot supporting up to 8 TB PCIe 4.0 SSDs; Tom's measured 5,559.9 MB/s sequential reads and 4,157.5 MB/s writes, with about $389 street pricing. **Local inference:** useful storage/network expansion for a local inference workstation, not an AI accelerator or model item. Source: https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review

## Coverage notes

- **Verified count:** 12 main report units (5 new and 7 explicitly labelled updates) plus 1 also-noted item = **13 report units total**. No “Just missed the window” footnotes were added.
- **Ledger dedupe:** 8 explicit candidates were suppressed as already reported or repeat-footnoted: Frore AirJet Mini G3, SK hynix ASML DUV, Uni-Merge 10-in-1 NVFP4, GLM-5.4 vLLM support, DT-OCR-1.0 GGUF/i1, Moore Threads S180 96 GB, Intel Explorer Island Xe5, and GEEKOM local-AI CES 2027. Seven prior-line candidates were retained only as labelled updates: Lambda CPO, Muse Glimmer MLP6, Arete NVFP4, LayerFit TCQ, Ling DSpark, Unsloth prompt-read, and DeepSeek FLARE. No repeat `missed:` footnotes were suppressed or added.
- **Window/phase exclusions:** LastKV-Qwen4-Preview and its GitHub repository were created before the window (`createdAt` 2026-12-30 00:01:34 UTC and 04:50:30 UTC respectively, both December 29 ET), so the in-window Tom's write-up is re-coverage. GIGABYTE AI TOP ATOM 64 GB was published at 05:30 ET, and the Broadcom/Frore 3,000 W article at 12:40 UTC (07:40 EST), both before the window. Innosilicon's physical 2026-11-24 workshop phase is excluded; only the first public specification report on December 30 is counted.
- **Catalog and community coverage:** the Hugging Face sweep fetched 3,000 newest records and found 2,241 with `createdAt` in the window; empty skeletons and low-signal uploads were rejected, including XiaoyunMiss/Kimi-K3.2-Flash-XD-GGUF and CreeJee/Swift-Qwen4-35B-A3B-Unified-Radiance. Later `netprojects` 3-bit/4-bit repositories created after the 20:33 EST endpoint were excluded. HN Algolia was swept; Reddit r/LocalLLaMA anonymous Atom and JSON fallback both returned HTTP 404. VideoCardz raw fetch returned 403, while its search/river results were used only as leads. ServeTheHome's index was checked and produced no additional verified in-window item.
- **Evidence caveat:** author-reported quantization and inference numbers are labelled as such and were not independently reproduced. Gaming-only, cybersecurity-only and empty-repository items were excluded rather than padded into the brief.
