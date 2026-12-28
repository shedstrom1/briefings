# AI Hardware & Local Models Brief — 2026-12-28 12:45 ET

Window: 2026-12-28 07:45 EST → 2026-12-28 12:45 EST (previous fire → fire; new items only). The underlying event date, not later re-coverage, governs.

## TL;DR
- **Unsloth v0.1.943-beta** ships Dynamic v3.5 Qwen4 GGUFs and claims 1.3–1.7× faster long prompts on 16 GB RTX 50 cards and 1.4–1.6× on 12 GB RTX 40 cards, plus large Inkling 2 gains on Strix Halo/R9700.
- **vLLM adds a native MXFP6 W6A16 ROCm kernel** for gfx950: author-reported 1.18–1.43× output versus BF16 and about 35× versus the old emulation path on MI350X, with weights around 11 GB instead of 19 GB.
- **SGLang improves Amazon Ergo 1.1T MXFP4 on 8× H200** by 56.6% whole-server output and 1.78× lower TTFT p50; vLLM's Mooncake SSD tier cuts a multimodal replay's mean TTFT by 59.61%.
- **Memory and firmware news:** the US removed CXMT from a Pentagon list, potentially easing DDR/LPDDR supply, while an experimental nv-uefi diagnostic prerelease reports CUDA-core unlocks on Ada cards. The latter is not a stable release.
- **Community releases** include new NemoChonk, Muse Glimmer and Qwen4 quant tiers, a MAGI-2 quant batch, Cosmos3-Edge OpenVINO IR, and the tiny slime-0.8B model.

## AI hardware and silicon

**US removes CXMT from the Pentagon list of Chinese military companies**
- **Event:** 2026-12-28; TechPowerUp 09:26 EST, Tom's Hardware feed 17:15 UTC (12:15 EST), Reuters about 10:40 EST.
- The Defense Department removed ChangXin Memory Technologies (CXMT) from the list following a court appeal. Tom's Hardware notes that separate government-procurement restrictions remain until December 2027 and that CXMT can be relisted. CXMT makes about 300,000 wafers per month of DDR5/LPDDR5X and is the fourth-largest memory maker; its HBM3E ramp remains difficult, so the immediate effect is mostly DDR/LPDDR supply rather than AI HBM supply.
- **Why it matters:** additional CXMT supply could ease memory pricing and sourcing for PC, workstation and AI-server bills of materials, but it does not immediately add accelerator HBM capacity.
- **Local inference:** DDR5/LPDDR5X for local workstations and edge boxes; no direct VRAM or model fit. Accelerator HBM supply is not materially changed by this notice.
- Source: TechPowerUp, “U.S. Government Removes CXMT from Restricted Chinese Companies List,” 2026-12-28 09:26 EST — https://www.techpowerup.com/356192/u-s-government-removes-cxmt-from-restricted-chinese-companies-list
- Source: Tom's Hardware, “US removes ban from China’s premiere memory chip maker…,” feed pubDate 2026-12-28 17:15 UTC — https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies
- Source: Reuters, “US removes CXMT from Pentagon's list of Chinese military companies, notice shows,” 2026-12-28 (Techmeme river 10:40 AM ET) — https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/

**nv-uefi-unlocker v2.3.0-rc-ampere-diag: experimental CUDA-core diagnostic prerelease**
- **Event:** GitHub release published 2026-12-28 17:19:49 UTC (12:19:49 EST); TechPowerUp coverage 10:38 EST. This is an **update on the previously reported nv-uefi-unlocker line**.
- The release consolidates experimental GA102/GA10x resense/OVR, Turing and Ada payloads plus ssdiag 0.9.12. It explicitly says it is a one-off diagnostic prerelease, not rc6 or a normal release; the latest stable release remains v2.2.1. TechPowerUp reports community claims of an RTX 4080 going from 9,728 to 9,978 CUDA cores and an RTX 4090 from 16,384 to 16,896, but these are not independently validated performance results.
- **Why it matters:** a small CUDA-core increase could help local inference on supported Ada/Ampere/Turing cards, but firmware modification risk and the experimental status make this unsuitable as a production recommendation.
- **Local inference:** RTX 40-series Ada and older diagnostic paths; no validated RTX 5060 Ti 16 GB or Blackwell fit.
- Source: GitHub, “v2.3.0-rc-ampere-diag — experimental diagnostic pre-release,” published 2026-12-28 17:19:49 UTC — https://github.com/physicsdolphin/nv-uefi-unlocker/releases/tag/v2.3.0-rc-ampere-diag
- Source: TechPowerUp, “‘Ada Lovelace’ Unlocked: Modders Enable Disabled CUDA Cores on NVIDIA GeForce RTX 40-Series,” 2026-12-28 10:38 EST — https://www.techpowerup.com/356194/ada-lovelace-unlocked-modders-enable-disabled-cuda-cores-on-nvidia-geforce-rtx-40-series

## Model releases

**pinoutlabs/slime-0.8B: tiny open-weight model with GGUF and MLX artifacts**
- **Event:** Hugging Face `createdAt` 2026-12-28 17:35:59 UTC (12:35:59 EST).
- Pinout Labs released an Apache-2.0 0.8B model based on Qwen3.5-0.8B, checkpoint J4-B, with a 262,144-token context and BF16, Q8_0 and Q4_K_M GGUF files plus MLX 4-bit/8-bit variants. The card reports benchmark scores only for the full-precision BF16 GGUF; quantized formats were not separately benchmarked.
- **Why it matters:** a very small local model is useful for CPU, edge and low-VRAM experiments where a larger model is impractical.
- **Local inference:** Q4_K_M is 534.7 MB, Q8_0 811.8 MB and BF16 1.52 GB; suitable for CPU/edge and small-GPU setups, with no tokens/sec claim supplied.
- Source: Hugging Face, pinoutlabs/slime-0.8B-GGUF model card, createdAt 2026-12-28T17:35:59Z — https://huggingface.co/pinoutlabs/slime-0.8B-GGUF
- Source: Hugging Face API, `createdAt` 2026-12-28T17:35:59Z — https://huggingface.co/api/models/pinoutlabs/slime-0.8B-GGUF

## Community spins and quantizations

**CamoDyr Spectrum Violet 14B v25: compiler-guided coding fine-tune and 9 GB GGUF**
- **Event:** Hugging Face `createdAt` 2026-12-28 14:27:48 UTC (09:27:48 EST).
- This QLoRA fine-tune of Qwen2.5-Coder-14B-Instruct targets Prism-IR module generation and compact compiler-guided repairs. It includes an 8.99 GB Q4_K_M merged GGUF and a LoRA adapter; the author's small 18-task evaluation reports 7/18 clean pass@1 and 9/18 with one-step repair, so it is a regression signal rather than a broad quality claim.
- **Why it matters:** a niche local coding assistant with executable compiler checks, but the evaluation set is too small to generalize.
- **Local inference:** the 9 GB Q4_K_M file fits a 16 GB-class GPU; the demo used an RTX 3060 Ti 8 GB with the adapter, while merged-model measurements used an RTX 4090.
- Source: Hugging Face, CamoDyr/spectrum-violet-14b-v25 model card, createdAt 2026-12-28T14:27:48Z — https://huggingface.co/CamoDyr/spectrum-violet-14b-v25
- Source: Hugging Face API, `createdAt` 2026-12-28T14:27:48Z — https://huggingface.co/api/models/CamoDyr/spectrum-violet-14b-v25

**Joakimpalm-Zen NemoChonk Nano Preview Compact GGUF: Apple Silicon expert splitting**
- **Event:** Hugging Face `createdAt` 2026-12-28 16:31:13 UTC (11:31:13 EST). This is an **update on the NemoChonk Nano preview quantization line**.
- The repository provides N4B and H104 mixed-precision GGUF variants for the 95B NemoChonk Nano preview, built for a custom Apple Silicon Runner. N4B retains the MTP block; H104 keeps 104 hot experts per routed layer and omits MTP. Testing was on an M5 Mac with 128 GB unified memory; no discrete-GPU fit was measured.
- **Why it matters:** it demonstrates a practical host/device expert-split approach for large MoE models on Apple Silicon, with explicit speed and accuracy tradeoffs.
- **Local inference:** N4B totals 54.41 GB (12.01 GB device + 42.37 GB host); H104 totals 41.52 GB (15.36 GB device + 26.16 GB host). H104 is slower and has lower top-1 agreement in the author's sample.
- Source: Hugging Face, Joakimpalm-Zen/NemoChonk-Nano-95B-A7B-Preview-Compact-GGUF model card, createdAt 2026-12-28T16:31:13Z — https://huggingface.co/Joakimpalm-Zen/NemoChonk-Nano-95B-A7B-Preview-Compact-GGUF
- Source: Hugging Face API, `createdAt` 2026-12-28T16:31:13Z — https://huggingface.co/api/models/Joakimpalm-Zen/NemoChonk-Nano-95B-A7B-Preview-Compact-GGUF

**bitizer Muse Glimmer 1.5 30B BD GGUF ladder**
- **Event:** Hugging Face `createdAt` 2026-12-28 14:43:06 UTC (09:43:06 EST). This is an **update on the Muse Glimmer quantization line**.
- Eight text-only mixed-precision GGUFs span 8.70–15.68 GB. The author reports lower KL divergence than similar-size Unsloth and AtomicChat files on Wikipedia, C++ and chat, while cautioning that KLD does not prove better answers; the vision projector is not included.
- **Why it matters:** it gives 16 GB-class users a calibrated quant ladder with measured divergence rather than an unlabeled re-quant.
- **Local inference:** the smallest file is 8.70 GB and the largest 15.68 GB of text weights; smaller tiers target 12 GB cards, with context overhead still required. Text only.
- Source: Hugging Face, bitizer/Muse-Glimmer-1.5-30B-GGUF model card, createdAt 2026-12-28T14:43:06Z — https://huggingface.co/bitizer/Muse-Glimmer-1.5-30B-GGUF
- Source: Hugging Face API, `createdAt` 2026-12-28T14:43:06Z — https://huggingface.co/api/models/bitizer/Muse-Glimmer-1.5-30B-GGUF

**Also noted: Gavin-chen Qwen4 native Q3/Q2 GGUF showcases**
- **Event:** Hugging Face `createdAt` 2026-12-28 16:49:34 UTC (11:49:34 EST). This is an **update on the Qwen4 quantization line**.
- Four two-shard checkpoints provide native Q3_8, Q3_16, Q2_8 and Q2_16 MoE weights plus an IQ4_NL Engram shard. The card reports Q2_8/Q2_16 smoke tests fitting 24 GB VRAM, but loading requires a custom llama.cpp fork.
- **Why it matters:** it offers another low-bit MoE-plus-Engram packaging option, with custom-runtime and large-Engram-shard caveats.
- **Local inference:** total sizes are 22.20–26.91 GB; the Q2 variants target 24 GB VRAM and are not a stock 16 GB fit.
- Source: Hugging Face, Gavin-chen/Qwen4-35B-A3B-Q3_8-Q2_8-GGUF model card, createdAt 2026-12-28T16:49:34Z — https://huggingface.co/Gavin-chen/Qwen4-35B-A3B-Q3_8-Q2_8-GGUF
- Source: Hugging Face API, `createdAt` 2026-12-28T16:49:34Z — https://huggingface.co/api/models/Gavin-chen/Qwen4-35B-A3B-Q3_8-Q2_8-GGUF

**mesmertech MAGI-2 quant batch: NVFP4, INT4 ConvRot, W4A8 ConvRot and INT8 ConvRot**
- **Event:** Hugging Face `createdAt` 2026-12-28 16:54:50 UTC (11:54:50 EST).
- Four unofficial quantizations of the full MAGI-2 audio-video diffusion transformer were uploaded: NVFP4 at 272.25 GB, INT4 ConvRot at 244.85 GB, W4A8 ConvRot at 274.98 GB and INT8 ConvRot at 485.84 GB. The experimental ComfyUI-MAGI2Wrapper streams checkpoints from SSD and performs BF16 matrix multiplication; stock ComfyUI and the original loader do not support these packed files directly. The upstream license is non-commercial.
- **Why it matters:** it expands high-end local video-generation options, but requires a custom wrapper and substantial storage; it is not a consumer 16 GB solution.
- **Local inference:** generation examples used an RTX PRO 6000 Blackwell 96 GB. The INT4 smoke test under a simulated 8 GiB cap checks pipeline execution only, not full physical-card quality or compatibility.
- Source: Hugging Face, mesmertech/MAGI-2-NVFP4 model card, createdAt 2026-12-28T16:54:50Z — https://huggingface.co/mesmertech/MAGI-2-NVFP4
- Source: Hugging Face, mesmertech/MAGI-2-INT4-ConvRot model card — https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot
- Source: Hugging Face, mesmertech/MAGI-2-W4A8-ConvRot model card — https://huggingface.co/mesmertech/MAGI-2-W4A8-ConvRot
- Source: Hugging Face, mesmertech/MAGI-2-INT8-ConvRot model card — https://huggingface.co/mesmertech/MAGI-2-INT8-ConvRot
- Source: Hugging Face API, shared `createdAt` 2026-12-28T16:54:50Z — https://huggingface.co/api/models/mesmertech/MAGI-2-NVFP4

**Nekodeus Cosmos3-Edge OpenVINO IR**
- **Event:** Hugging Face `createdAt` 2026-12-28 17:27:29 UTC (12:27:29 EST). This is an **update on the Cosmos3-Edge local-inference line**.
- The repository converts NVIDIA's 4B Cosmos3-Edge world model to OpenVINO IR, about 7.22 GB, with FP16-compressed weights and an FP32-timestep variant. The validated static shape is 17 frames at 256×256; conversion used OpenVINO 2026.5.1 on a CPU-only Kaggle kernel.
- **Why it matters:** it provides a CPU/Intel Arc deployment path for a video world model without requiring CUDA, although variable shapes require retracing.
- **Local inference:** Intel Arc GPU with large-allocation support or a CPU decoder; static-shape generation only in this conversion.
- Source: Hugging Face, Nekodeus/cosmos3-edge-openvino model card, createdAt 2026-12-28T17:27:29Z — https://huggingface.co/Nekodeus/cosmos3-edge-openvino
- Source: Hugging Face API, `createdAt` 2026-12-28T17:27:29Z — https://huggingface.co/api/models/Nekodeus/cosmos3-edge-openvino

## Inference software and benchmarks

**Unsloth v0.1.943-beta: Dynamic v3.5 and hardware-specific speed claims**
- **Event:** GitHub release published 2026-12-28 15:48:55 UTC (10:48:55 EST).
- The release adds UD3.5 Qwen4 GGUFs, new audio/images/video pages, backup/restore, a live monitor and a network firewall. It claims Qwen4 long prompts run 1.3–1.7× faster on 16 GB RTX 50 cards in PCIe 3 PCs and 1.4–1.6× faster on 12 GB RTX 40 cards; Inkling 2 reads prompts 1.6–2.9× faster on Linux with Strix Halo or R9700 and up to 1.9× faster on Windows with Strix Halo. UD3.5 quants were tested up to 1M context and on Terminal Bench 4.1.
- **Why it matters:** these are directly relevant hardware-specific claims for 16 GB RTX 5060 Ti and 12 GB-class local inference, alongside new local media workflows. The performance figures are vendor-reported, not independently reproduced here.
- **Local inference:** 16 GB RTX 50 and 12 GB RTX 40 cards; Strix Halo and Radeon AI PRO R9700; no independent benchmark supplied.
- Source: Unsloth, “Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video,” v0.1.943-beta, published 2026-12-28 15:48:55 UTC — https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta

**vLLM native MXFP6 W6A16 kernel for gfx950**
- **Event:** PR #73006 merged 2026-12-28 15:50:13 UTC (10:50:13 EST).
- The new ROCm kernel converts packed MXFP6 blocks in registers instead of dequantizing the whole weight to BF16 on every call. On MI350X with Qwen3.5-9B MXFP6, the author reports 1.18–1.43× output versus BF16 and about 35× versus the old emulation path at concurrency 1; weights take about 11 GB instead of 19 GB and GSM8K stays within 0.7 points of BF16.
- **Why it matters:** it makes 6-bit checkpoints practical on AMD MI350/MI355 hardware and reduces memory and bandwidth pressure.
- **Local inference:** MI350X/gfx950 datacenter GPUs; no RTX 5060 Ti or consumer-AMD-card result.
- Source: vLLM PR #73006, merged 2026-12-28 15:50:13 UTC — https://github.com/vllm-project/vllm/pull/73006

**vLLM Mooncake Store SSD offloading for cross-encoder embeddings**
- **Event:** PR #68903 merged 2026-12-28 12:54:18 UTC (07:54:18 EST).
- The change lets cross-encoder image embeddings be restored from shared Store memory or SSD instead of recomputed. In an eight-GPU BF16 Qwen3.6-35B-A3B replay test, mean TTFT fell 59.61%, p95 TTFT fell 62.70%, and request throughput rose 80.93%; one run restored 4,574 of 4,579 images from cache.
- **Why it matters:** it reduces repeated vision encoding and improves multimodal serving latency on multi-GPU systems.
- **Local inference:** eight-GPU server with Mooncake Store and SSD; not a single-consumer-GPU result.
- Source: vLLM PR #68903, merged 2026-12-28 12:54:18 UTC — https://github.com/vllm-project/vllm/pull/68903

**SGLang Ergo 1.1T MXFP4 optimization on 8× H200**
- **Event:** PR #57844 merged 2026-12-28 16:08:13 UTC (11:08:13 EST).
- The SM90-scoped Humming W4A16 MoE and fused-norm path improves Amazon Ergo 1.1T MXFP4 on 8× H200. The final interleaved test reports whole-server output rising from 449.08 to 703.43 tok/s (+56.6%), total output from 7,634 to 11,958 tok/s, TTFT p50 1.78× faster and 478 MiB less peak GPU memory. GSM8K was 94.92% versus 94.54%, a difference that was not statistically significant.
- **Why it matters:** large-model MXFP4 serving improves on Hopper without changing the model weights.
- **Local inference:** 8× H200 SM90; no consumer-GPU fit.
- Source: SGLang PR #57844, merged 2026-12-28 16:08:13 UTC — https://github.com/sgl-project/sglang/pull/57844

**SGLang Intel XPU long-context MLA decode context parallelism**
- **Event:** PR #54971 merged 2026-12-28 14:50:46 UTC (09:50:46 EST).
- The change admits dense MLA and sparse DSA under DCP on Intel XPU and fixes the PD pack gather. On 2× Arc Pro B60 with DeepSeek-V2-Lite, servable context doubles from 62,464 to 124,928 tokens; 32K serial TTFT falls from 21.786 s to 9.262 s and output rises from 3.97 to 5.25 tok/s, while 4K concurrency output falls from 66.0 to 56.5 tok/s.
- **Why it matters:** long-context Intel Arc inference becomes possible, but TTFT and decode have workload-dependent tradeoffs rather than a universal speedup.
- **Local inference:** 2× Arc Pro B60; multi-node RDMA, Mooncake DCP and several other paths remain untested.
- Source: SGLang PR #54971, merged 2026-12-28 14:50:46 UTC — https://github.com/sgl-project/sglang/pull/54971

**Also noted: SGLang MAGI-2 deployment recipes and single-GPU BF16 option**
- **Event:** PR #62569 merged 2026-12-28 16:56:48 UTC (11:56:48 EST); PR #62575 merged 17:28:02 UTC (12:28:02 EST).
- The cookbook adds MAGI-2 deployment recipes for B300, H200 and MI355X, plus a single-GPU BF16 option for H200 and RTX PRO 6000 Blackwell with layerwise offload. The H200 pipeline peaks at 54.47 GiB for 50 frames and 65.46 GiB through step 6 for 126 frames; the planned INT4 target is under 300 GB of host RAM.
- **Why it matters:** it makes a large video model more accessible on single high-end GPUs, although these are documentation changes and no new GPU benchmark was run.
- **Local inference:** H200 and RTX PRO 6000 Blackwell; the INT4 target is host-RAM-based, not a 16 GB card fit.
- Source: SGLang PR #62569, merged 2026-12-28 16:56:48 UTC — https://github.com/sgl-project/sglang/pull/62569
- Source: SGLang PR #62575, merged 2026-12-28 17:28:02 UTC — https://github.com/sgl-project/sglang/pull/62575

**TensorRT-LLM TorchSampler processed-logprobs memory reduction**
- **Event:** PR #24816 merged 2026-12-28 16:11:39 UTC (11:11:39 EST).
- Tiled Triton selection and compact result objects eliminate up to 3× full-vocabulary FP32 transient allocations on the processed-logprobs path. On B200 with 512×152064 and top_k=20, peak extra allocation falls from about 594–891 MiB to 25.72 MiB; the PR reports 50 GPU tests and 208 CPU tests passing.
- **Why it matters:** it reduces sampler memory for large-vocabulary logprob workloads.
- **Local inference:** B200 and other NVIDIA GPUs; no consumer-specific benchmark.
- Source: TensorRT-LLM PR #24816, merged 2026-12-28 16:11:39 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/24816

**llama.cpp CUDA pipeline quantized MoE MMQ**
- **Event:** PR #34310 merged 2026-12-28 17:18:09 UTC (12:18:09 EST).
- The two-stage cp.async pipeline overlaps weight and activation loads with matrix multiplies and reuses expert weights in L2 for Q4_K, Q5_K and IQ4_XS weights with Q8_1 activations. DGX Spark llama-bench results for Qwen4-35B-A3B UD-Q4_K_M show 6.3–8.4% gains across the reported prompt/context cases; later RTX 5090 comments show workload-dependent results.
- **Why it matters:** it improves quantized MoE prefill on Blackwell/DGX Spark-class hardware, with gains dependent on shape and token range.
- **Local inference:** DGX Spark and RTX 5090-class CUDA systems; not a universal speedup.
- Source: llama.cpp PR #34310, merged 2026-12-28 17:18:09 UTC — https://github.com/ggml-org/llama.cpp/pull/34310

**llama.cpp disk-backed host MoE cache**
- **Event:** PR #33248 merged 2026-12-28 14:36:37 UTC (09:36:37 EST).
- The change adds a host RAM tier between GGUF model files and the device cache for MoE routed experts, configurable with `--moe-cache-host-mib` or `--moe-cache-fit`. On an RTX PRO 6000 Blackwell 96 GB with Qwen3.5-35B-A3B Q8_0, the author reports 11.27 and 20.06 tok/s with 8 GiB and 16 GiB tiers versus 5.37 tok/s with the tier off; a larger-than-RAM direct-I/O case reached 23.8 tok/s.
- **Why it matters:** it helps large MoE models whose experts exceed device cache or RAM while preserving identical text in the tests.
- **Local inference:** RTX PRO 6000 Blackwell 96 GB and Apple M3 Pro; Windows and non-CUDA/Metal backends were not run.
- Source: llama.cpp PR #33248, merged 2026-12-28 14:36:37 UTC — https://github.com/ggml-org/llama.cpp/pull/33248

## Coverage notes
- **Verified count:** 18 report units: 2 hardware/firmware, 1 model release, 6 community/quantization units and 9 inference/benchmark units. The MAGI-2 recipe heading contains two PRs but is one deployment-support unit; the two llama.cpp PRs are separate events. No “Just missed the window” footnotes were added.
- **Ledger dedupe:** 25 candidate groups were suppressed as already reported, including 2 repeat `missed:` footnotes (DT-OCR-1.0 and the Nvidia frontier-model/rental item). Suppressed groups included prior SK hynix/sHBM, Dynatron/Biostar, MIR/ConeML/PrismDev, SGLang/vLLM/TensorRT PRs, Open-IOV-RS, Moore Threads Lushan, Neutrino-2 packs, Buncha.ai, zLLM, Agent-Venus, Qwen4 FITQ2/OrbitQuant, MoEngine, mini-vllm/LiteAI and NemoChonk/Muse Glimmer/Ling family-churn groups.
- **Pre-window and out-of-scope exclusions:** Epoch AI's EUV-capacity analysis (original 2026-12-22), Huawei's Tau Scaling Law/LogicFolding (May 2026 disclosure), Linux 7.5 Strix Halo benchmarks (underlying 2026-12-27), Intel Nova Lake BFC listings and ASRock's Z990 CES teaser (underlying 2026-12-27), plus gaming-only, policy-only and cloud-only items. No new official base-weight flagship was verified in this window.
- **Coverage limitations:** Reddit's anonymous feed returned HTTP 404. VideoCardz's modder headline was found but its deep link could not be resolved after two retrieval attempts; TechPowerUp and the GitHub release were used instead. MachSTT's primary site was blocked as a private/internal address. NVIDIA's newsroom and MLCommons news URLs returned 404, and SemiAnalysis's homepage had no dated in-window item. Hugging Face catalog pages were sampled rather than exhaustive, and large JSON responses were truncated, so no false negative is claimed. Many Hugging Face and GitHub benchmark numbers are author-reported rather than independently reproduced.
- **Discovery:** candidates came from Tom's Hardware, TechPowerUp, VideoCardz, ServeTheHome, The Register, Techmeme, Reuters, Epoch AI, MLQ, SCMP, Hugging Face, GitHub and Hacker News, with 25+ candidates triaged. Lead stories were read in full: the Unsloth release, CXMT coverage, nv-uefi release and TechPowerUp article, vLLM #73006/#68903, SGLang #57844/#54971/#62575, TensorRT-LLM #24816, llama.cpp #34310/#33248, and the cited Hugging Face model cards.
