# AI Hardware & Local Models Brief — December 29, 2026

Window: December 29, 2026 07:45 EST → December 29, 2026 12:46 EST (12:45–17:46 UTC; previous fire → helper time).

**TL;DR**
- **Unsloth FP8 kernels** cut first-token latency by up to about 2× and raise generation by up to about 30% on RTX 5060 Ti and RTX 4060 Ti, with bit-equal outputs in the tested cases.
- **vLLM** fixes non-causal NVFP4 speculative decoding and adds an opt-in A4W4 MegaMoE activation path for DeepSeek-V4.1-Flash on MI355X; the author reports lower TTFT but mixed accuracy results.
- **SGLang** ships a faster FP32 LiteTopK prefill kernel (1.03–1.21× on B300), while **vLLM WeightVault** cuts a 4× GB200 warm-restart load from 368.23 s to 61.19 s.
- **Community releases** include the InnoSpark education fine-tune and new OptiQ/EXL3 quant tiers for Sage, MAGI-2, Hy4.1 and Ling-3.3, spanning Apple Silicon, RTX cards and DGX Spark.

## AI hardware and silicon

No new hardware or silicon announcement was verified as first disclosed inside this window. The hardware stories surfaced were re-coverage of pre-window disclosures and are not counted as new items.

### Just missed the window — GEEKOM local-AI cluster and mini-PCs
- **December 29, 2026, 07:30 ET (12:30 UTC), 15 minutes before the window opened.** GEEKOM announced a CES 2027 local-AI showcase built around four A10 Mega Mini PCs, each with an AMD Ryzen AI Max+ 495, Radeon 8065S graphics and 192 GB of unified memory, suitable in the vendor's words for models exceeding 100B parameters in suitable configurations. The A10 Ultra adds an 80 W performance mode and replaceable LPCAMM2 memory up to 8,533 MT/s; the GeekBook G16 Mega offers up to 128 GB, and the Intel-based P14 Ultra pairs Core Ultra X7 358H/Arc B390 with 64 GB.
- **Why it matters:** this is a concrete local-inference cluster and upgradeable-memory direction, not a cloud API launch. It also shows mini-PC vendors competing on unified-memory capacity and serviceability for self-hosted models.
- **Local inference:** four A10 Mega systems at 192 GB unified memory each; A10 Ultra at 80 W with LPCAMM2-8533; GeekBook G16 up to 128 GB; P14 Ultra with Intel Arc B390 and 64 GB. Pricing and availability were not announced.
- Source: GEEKOM, PRNewswire, published December 29, 2026, 07:30 ET — https://www.prnewswire.com/news-releases/geekom-to-showcase-a-new-era-of-local-ai-at-ces-2027-302975782.html
- Source: Morningstar syndicated copy of the same PRNewswire release, December 29, 2026, 07:30 ET — https://www.morningstar.com/news/pr-newswire/20261229cn27358/geekom-to-showcase-a-new-era-of-local-ai-at-ces-2027
- Source: TechPowerUp independent coverage, December 29, 2026 (archive listing Today 08:47; PRNewswire timestamp governs the window) — https://www.techpowerup.com/356218/geekom-to-showcase-a-new-era-of-local-ai-at-ces-2027

## Model releases

No new official open-weight base-model release was verified in this window. InnoSpark below is a community fine-tune, not an official base-model launch.

## Community spins and quantizations

### **InnoSpark3.3-27B-1230: open education fine-tune with SVG question generation**
- **December 29, 2026, 14:10:31 UTC (09:10 EST).** The Apache-2.0 checkpoint is a 27B education model built on Qwen3.8-27B using SFT, multi-stage RL and on-policy distillation. Its card reports EduBench rising from 8.96 to 9.31, InnoBench knowledge-explanation success from 33.33% to 100%, and AIME-2026 Avg@8 from 90.83 to 95.83; GPQA-Diamond slightly declines from 88.89 to 88.38. Version 3.3 adds SVG question generation, with the composite SVG score rising from 82.04 to 82.93.
- **Why it matters:** this is a usable open-weight tutoring fine-tune with evaluation results and a model card, rather than an undated checkpoint dump. The education-specific gains come with a small general-capability tradeoff that deployers should test.
- **Local inference:** approximately 27.36B parameters and 55.6 GB of BF16 weights on disk; full residency needs roughly 64 GB or more of GPU/unified memory. A 48 GB class card requires offload or a quantized tier. Transformers or vLLM with `trust_remote_code` is supported; no quantized tier is included in the card.
- Source: Hugging Face model API, createdAt 2026-12-29T14:10:31Z — https://huggingface.co/api/models/sii-research/InnoSpark3.3-27B-1230
- Source: InnoSpark3.3-27B-1230 model card — https://huggingface.co/sii-research/InnoSpark3.3-27B-1230/raw/main/README.md

### **Sage-A1.5-27B-OptiQ-4bit: MLX mixed-precision quant with MTP and vision**
- **December 29, 2026, 17:23:27 UTC (12:23 EST).** This OptiQ quant of InternScience/Sage-A1.5-27B is 20.7 GB on disk, with 237 layers at 4-bit and 261 at 8-bit, plus the MTP speculation head and a BF16 vision tower. The bit allocation is reused from Qwen3.8-27B-OptiQ-4bit because the architectures match; the card explicitly says this Sage model was not benchmarked.
- **Why it matters:** it makes a scientific/agent-oriented 27B model practical on Apple Silicon without PyTorch or a cloud dependency, while preserving vision and speculative decoding. The lack of a model-specific quality measurement is an important caveat.
- **Local inference:** Apple Silicon MLX, approximately 20.7 GB of weights; a 24–32 GB unified-memory machine is the practical fit, leaving headroom for KV cache and the vision tower. The card provides `optiq serve` and LM Studio instructions.
- Source: Hugging Face model API, createdAt 2026-12-29T17:23:27Z — https://huggingface.co/api/models/mlx-community/Sage-A1.5-27B-OptiQ-4bit
- Source: Sage-A1.5-27B-OptiQ-4bit model card — https://huggingface.co/mlx-community/Sage-A1.5-27B-OptiQ-4bit/raw/main/README.md

### **MAGI-2-EXL3-6.13bpw: 368 GiB video-model quant for four DGX Spark nodes**
- **December 29, 2026, 14:41:17 UTC (09:41 EST).** This unofficial mixed-bit EXL3 quant of Sand AI's 482B MAGI-2 reduces the checkpoint from 899 GiB BF16 to 368 GiB and pre-shards it across four ranks for memory-resident inference on four DGX Spark nodes. Routed MoE matrices use K=6 or K=7 (average 6.1296 bits/weight), while dense multimodal layers and several projections remain BF16; the card reports 96.12 GiB allocated per node and a custom loader requirement. It is non-commercial licensed and has no end-to-end BF16 comparison.
- **Why it matters:** this is a meaningful step toward running a very large video-diffusion model on GB10-class unified memory, but it is not a stock Transformers, diffusers or EXL3 load and should not be treated as a consumer-GPU release.
- **Local inference:** four NVIDIA DGX Spark GB10 nodes with 128 GB unified memory per node, using the card's custom `mix64/MAGI-2-4x-DGX-Spark` inference code. The card reports 40.3–42.0 s loads and 96.12 GiB allocated per node.
- Source: Hugging Face model API, createdAt 2026-12-29T14:41:17Z — https://huggingface.co/api/models/alpha-x-ai/MAGI-2-EXL3-6.13bpw
- Source: MAGI-2-EXL3-6.13bpw model card — https://huggingface.co/alpha-x-ai/MAGI-2-EXL3-6.13bpw/raw/main/README.md

### **Hy4.1-flash-EXL3-3.0bpw-dense6bpw: one checkpoint for Metal and DGX Spark**
- **December 29, 2026, 16:17:31 UTC (11:17 EST).** This universal EXL3 quant of Tencent Hy4.1-flash uses 3.0 bits/weight for routed experts and a 6-bit dense backbone/Engram layout, producing a 111.76 GiB checkpoint with the vision tower kept BF16. The card reports 70.1 tok/s speculative decode on one Apple M5 Ultra 512 GB and about 30 tok/s on two DGX Spark nodes, with 128K context and custom TensorFold engine recipes. It inherits the Tencent Hy license.
- **Why it matters:** a single download can target both Apple Metal and NVIDIA SM12.1, which is unusual for a large MoE checkpoint. The custom engine and license terms matter as much as the quantization numbers.
- **Local inference:** one Apple M5 Ultra 512 GB (about 65 GiB wired) or two DGX Spark 128 GB nodes in TP=2 RoCE (about 38.90 GiB model plus 25.8 GiB resident Engram per rank). Requires the card's TensorFold/engine branch.
- Source: Hugging Face model API, createdAt 2026-12-29T16:17:31Z — https://huggingface.co/api/models/BobClawblaw/Hy4.1-flash-EXL3-3.0bpw-dense6bpw
- Source: Hy4.1-flash-EXL3-3.0bpw-dense6bpw model card — https://huggingface.co/BobClawblaw/Hy4.1-flash-EXL3-3.0bpw-dense6bpw/raw/main/README.md

### **Ling-3.3-flash-exlr8: all 34,816 routed experts at 4.50 bits/weight**
- **December 29, 2026, 16:57:28 UTC (11:57 EST).** This EXLR8 v4 quant of inclusionAI/Ling-3.3-flash quantizes every routed expert at 4.50 bits/weight with calibrated side-vector overlays and a pre-packed native MXFP8 dense shard. The card reports 4K multi-domain KL of 0.0384 and a 128K agentic probe on four DGX Spark nodes, and recommends a TP=4, 1M-context configuration. It inherits the MIT license.
- **Why it matters:** this is a complete, explicitly scoped quant ladder for a 560B/25B-active multimodal MoE, with integrity checksums and a recommended serving configuration. It is aimed at multi-node DGX Spark deployments rather than a single consumer card.
- **Local inference:** four DGX Spark GB10 nodes in TP=4 with FP8 KV and up to 1M context; the card also provides a custom dense-dtype path. Use the supplied manifests and SHA256SUMS.
- Source: Hugging Face model API, createdAt 2026-12-29T16:57:28Z — https://huggingface.co/api/models/kindlingai/ling-3.3-flash-exlr8
- Source: Ling-3.3-flash-exlr8 model card — https://huggingface.co/kindlingai/ling-3.3-flash-exlr8/raw/main/README.md

## Inference software and benchmarks

### **Unsloth FP8: first token up to 2× faster, generation up to 30% faster**
- **December 29, 2026, merged 16:17:32 UTC (11:17 EST).** PR #27875 caches the optional-package probe and replaces separate scale lookup, input quantization and multiplication launches with two launches on supported RTX 40/50 cards. On RTX 5060 Ti, Qwen3-0.6B first-token latency falls from 112 ms to 51 ms at 100 tokens and from 172 ms to 113 ms at 4,000 tokens, while generation rises from 153 to 174 tok/s; Qwen3.5-0.8B rises from 138 to 172 tok/s and Gemma 3 270M from 273 to 322 tok/s. The card reports bit-equal outputs in the tested cases; Windows and AMD paths are unchanged.
- **Why it matters:** this directly improves FP8 local inference on 16 GB-class cards, especially TTFT for agent workloads, without changing the weights. The speedup is hardware- and path-specific rather than a universal benchmark claim.
- **Local inference:** RTX 5060 Ti 16 GB and RTX 4060 Ti 8 GB measured; supported paths also include RTX 40/L4 and RTX 50/RTX PRO 6000 class cards. H100/B200 and Windows FP8-row multiplication were not timed.
- Source: Unsloth PR #27875, merged 2026-12-29T16:17:32Z — https://github.com/unslothai/unsloth/pull/27875

### **vLLM #78783: non-causal NVFP4 speculative decoding works on SM100**
- **December 29, 2026, merged 14:47:31 UTC (09:47 EST).** The PR routes non-causal DFlash-family attention over NVFP4 KV through the TRTLLM-gen context kernel instead of raising `NotImplementedError`, including dense and symmetric sliding-window cases. Eight new tests pass and the full attention test file reports 191 passed/30 skipped; the GB300 end-to-end run starts with acceptance lengths of 4.64 for dense drafting and 3.34 for the 64-token window case.
- **Why it matters:** this unblocks speculative decoding with NVFP4 KV on Blackwell, which is important for long-context local and cluster serving where KV-cache precision and draft acceptance interact.
- **Local inference:** GB300/SM100 Blackwell with FlashInfer and NVFP4 KV; this is a cluster/datacenter path, not a single-consumer-card feature.
- Source: vLLM PR #78783, merged 2026-12-29T14:47:31Z — https://github.com/vllm-project/vllm/pull/78783

### **vLLM #74869: opt-in A4W4 MegaMoE activations on MI355X**
- **December 29, 2026, merged 15:07:11 UTC (10:07 EST).** The PR makes `--quantization-config.moe.activation mxfp4` select A4W4 for DeepSeek-V4.1-Flash MegaMoE while leaving the speculative draft at A8W4. In the author's two-node, 16× MI355X A/B run, mean TTFT falls from 2,487 ms to 2,181 ms (−12.3%) and p90 from 4,929 ms to 4,131 ms (−16.2%), with total throughput up 0.9%; the card's aggregated accuracy comparison is mixed (GSM8K +0.38 pp, GPQA-Diamond −0.88 pp), and the end-to-end flag itself was not run.
- **Why it matters:** A4W4 roughly halves dispatched activation bytes and can reduce prefill latency on AMD's large MoE models, but the quality and deployment tradeoffs need independent validation.
- **Local inference:** two nodes with eight MI355X GPUs each (16 total), using AITER MegaMoE and FP8 KV; not a consumer-GPU configuration.
- Source: vLLM PR #74869, merged 2026-12-29T15:07:11Z — https://github.com/vllm-project/vllm/pull/74869

### **SGLang #62202: faster FP32 LiteTopK prefill candidate selection**
- **December 29, 2026, merged 14:42:28 UTC (09:42 EST).** The kernel replaces the TMA buffer with a 3×2048-element ring, uses a 32-bit merging histogram and raises occupancy from 5 to 6 CTAs/SM while reducing dynamic SMEM from 43.14 KB to 34.94 KB. On B300, NCU time falls from 79.52 µs to 74.85 µs (1.06×), and interleaved cold-L2 CUDA-graph captures show 1.03–1.21× speedups across the tested shapes.
- **Why it matters:** faster candidate top-k selection reduces long-context FP8 prefill/indexing cost and therefore TTFT on NVIDIA Blackwell systems.
- **Local inference:** NVIDIA B300 SXM6, sm_103a, CUDA 13.4; Blackwell datacenter serving rather than a single-card consumer setup.
- Source: SGLang PR #62202, merged 2026-12-29T14:42:28Z — https://github.com/sgl-project/sglang/pull/62202

### Also noted — inference software and benchmarks

- **vLLM #76924 — zero-CUDA WeightVault L1 cache, merged 16:03:10 UTC (11:03 EST).** The preload daemon is replaced by a zero-CUDA VMM/memfd vault. On 4× GB200 with DeepSeek-V4.1-Flash (475.25 GiB), warm-restart `/health` falls from 859.36 s cold to 461.37 s (−46.3%), and `load_model` from 368.23 s to 61.19 s (6.02×), with exact greedy output and the vault releasing to 0 MiB/GPU on stop. **Local inference:** 4× GB200 TP=4/EP=4; the vault holds 72,730 MiB/GPU with zero CUDA contexts. Source: https://github.com/vllm-project/vllm/pull/76924
- **SGLang #62363 — Ling compressed sparse attention and DSpark verification, merged 16:46:26 UTC (11:46 EST).** The change stores compressed FP8 index keys in DSA pages, keeps unfinished causal blocks with request rows and commits accepted tokens after DSpark verification. CPU tests pass, but live CUDA execution, network transfer and end-to-end serving remain unverified, so this is a feature lead rather than a measured production win. **Local inference:** Ling-3.3-family models and DSpark; CPU-tested only at this stage. Source: https://github.com/sgl-project/sglang/pull/62363
- **Unsloth #28026 — Windows Radeon long-prompt buffer fix, merged 14:56:18 UTC (09:56 EST).** The change limits retained freed VRAM and reserves more driver-visible memory for Qwen4 UD-Q4_K_XL on 16 GB Radeon cards under Windows ROCm. The author reports 3.2–3.8× prompt-read improvements in the imitation, but explicitly says there was no real Windows card test; the runs used a Linux R9700 constrained to 16 GB. **Local inference:** 16 GB Radeon/Windows ROCm class, with the simulation caveat. Source: https://github.com/unslothai/unsloth/pull/28026
- **Unsloth #28051 — Intel Core Ultra 200 thread-count fix, merged 16:39:01 UTC (11:39 EST).** Studio now passes the correct performance-core count on Linux hybrid Intel CPUs without hyper-threading instead of letting llama.cpp halve it. On a Core Ultra 7 265, CPU-resident models show prompt processing rising from 60.1 to 117.5 tok/s at 2K and 54.8 to 107.8 tok/s at 8K for Qwen3.5-9B, with similar gains for Qwen3.6-35B-A3B. **Local inference:** Intel Core Ultra 200-class CPUs and CPU-resident models; GPU-resident models should see no change. Source: https://github.com/unslothai/unsloth/pull/28051
- **Unsloth #28009 — Muse Glimmer skips empty KV blocks, merged 13:54:30 UTC (08:54 EST).** The non-vLLM generation path no longer reads unused reserved cache blocks, reducing time per token by 4–21% on the tested RTX 3090/4090/5090 and A100 configurations. The test used random weights and 12 of 52 layers, so it is an implementation lead rather than a full-model benchmark. **Local inference:** RTX 30/40/50 and A100 class cards; H100 and more than four prompts were not measured. Source: https://github.com/unslothai/unsloth/pull/28009
- **Unsloth #28102 — offloaded frozen-layer training skip, merged 17:45:25 UTC (12:45:25 EST, 35 seconds before the window ended).** With `offload_layers` plus `finetune_last_n_layers`, training no longer runs backward through frozen layers below the LoRA. On an RTX 3060 12 GB with real-size random weights, a Qwen4-35B-A3B step falls from 2.00 s to 0.91 s and copied traffic from 23.8 to 14.2 GiB; gradients are reported as equivalent within run-to-run variation. **Local inference:** RTX 3060 12 GB and similar offloaded LoRA training setups; multi-process training was not measured. Source: https://github.com/unslothai/unsloth/pull/28102

## Coverage notes

- **Verified: 15 in-window report units** — 4 lead inference-software items, 4 additional inference-software items, 2 further Unsloth items and 5 community model/quant items. One additional pre-window footnote (GEEKOM) is excluded from that count.
- **Ledger dedupe count: 11 candidate groups suppressed** (1 already-reported nv-uefi event + 10 pre-window/re-coverage groups); 3 further HF candidates excluded as incomplete/unverified; 0 repeat `missed:` footnotes. The previous 07:45 edition and `reported.md` were checked before searching. Suppressed as already reported or pre-window re-coverage: the nv-uefi/CUDA-unlock line (including the in-window Tom's article), Intel Xe5/Explorer Island (Jaykihn tweet dated December 28), VZMORE AX9 Max Gen 2 (TechPowerUp original dated December 28), MTT X500 (08:10 GMT), MINISFORUM AI 6000 (page header December 25), TSMC price-hike coverage (Neowin 09:30 UTC), Kanti TTS (HF createdAt December 27), Pronunciada v2.0.0 (release December 28 21:30 UTC), Stem Fission (HF createdAt December 24), gpucc (Tom's 11:00 UTC), and ROG Ally FrameGen (Reddit says 3 days ago). The GEEKOM footnote is new and tagged `missed:` for this run.
- **GitHub method:** items were counted by `merged_at` inside the window, not by PR opening date; earlier discussion is excluded. HF items were counted by `createdAt` inside the window; later `lastModified` edits were not treated as new events.
- **Not itemized:** ZedHez Basalt packs explicitly say weights are actively uploading and instruct users not to download until the final card/SHA256SUMS is published; IHaBiS/MAGI-2-FITQ has zero storage and only `.gitattributes`; RogueWeights LoomCore cards describe research-only extractions that are not standalone fluent models. These were excluded rather than presented as finished releases.
- **Indexes and dead ends:** NVIDIA, AMD, Intel, Qualcomm and Apple newsrooms showed no new in-window hardware announcement; MLCommons `/news/` returned 404; ServeTheHome's current rail was stale; VideoCardz feed/API was blocked after the homepage was read; Reddit's anonymous feed returned HTTP 404. HN and GitHub rivers supplied the community and merge leads. No items were padded from undated aggregator pages.
