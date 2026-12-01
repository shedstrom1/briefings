# AI Hardware & Local Models Brief — Gorgon Halo Gets Real, a Tiny Hybrid SLM, and a Quant Wave

Window: 2026-11-30 14:23 EST → 2026-11-30 18:12 EST (previous fire → now). ET-anchored via the clock helper. New-items-only; deduped against the machine-maintained ledger.

- **First hands-on review of AMD "Gorgon Halo" landed**: the GMKtec EVO-X5 Pro pairs a Ryzen AI Max+ PRO 495 with 192GB of LPDDR5X-8533 — 50% more memory than Strix Halo and more than NVIDIA's GB10/DGX Spark can offer — in a 330W mini-PC aimed squarely at local inference.
- **A genuine from-scratch tiny model appeared**: Nothing Up's Ned Kelly 7M is a fully receipted 6.97M-parameter hybrid Attention + Mamba-2 browser tool-caller (27MB float32) that the authors say beats models 13–23× larger on their own tool-use harness.
- **Quant wave on the 27B class**: a 3-bit MLX build of the 124B Ling-3.2-air VLM, a Qwen3.8-27B visual-code VLM ladder, and a sub-1GB native VLM quant all landed inside the window.
- **Inference stacks kept moving**: llama.cpp cut two builds (b12868/b12870) with LFM3 folded-weight and OpenCL scaled-MM work; vLLM added Rubin K=64 MMA for DeepSeek-V4.1; SGLang turned on TENT RDMA by default; TensorRT-LLM sped up Kimi-Linear expert loading.

## AI hardware and silicon

**First Gorgon Halo system review: GMKtec EVO-X5 Pro pushes a 192GB Ryzen AI Max+ PRO 495 mini-PC**
Event date: 2026-11-30 (review published 23:00 UTC = 18:00 EST, in-window). ServeTheHome's first hands-on with AMD's Ryzen AI Max+ PRO 495 ("Gorgon Halo") confirms the mid-generation Strix Halo refresh: 16 Zen 5 cores at 3.1/5.2GHz, a 40CU RDNA 3.5 Radeon 8065S at 3.0GHz, and a 55 TOPS XDNA 2 NPU. The headline change is memory — 256-bit LPDDR5X-8533 at 273GB/s (up from 8000/256GB/s), validated to 192GB (8×24GB), a 50% jump over Strix Halo's 128GB. GMKtec pairs it with dual Realtek 10GbE, a pair of third-party USB4v2 80Gbps ports, three M.2 slots (up to 24TB), a fingerprint reader, dTPM and a 330W external brick. The reviewer ran it under both Windows 11 Pro and Ubuntu 26.04 (their "AgentSTH V7" runs). Note the bandwidth/capacity trade-off: capacity rose 50% but bandwidth only ~7%, so a fully populated box reads memory slowly relative to its size — MoE models, which activate only a fraction of weights, remain the sweet spot.
Why it matters: Gorgon Halo is the first credible answer to "more VRAM than DGX Spark at a fraction of the cost." At 192GB unified memory it can hold 300B+ parameter models at low quantization, and STH explicitly notes it offers more memory than NVIDIA's GB10-based Spark machines. The added 10GbE and 80Gbps USB4 also make multi-box clustering plausible without a switch.
Local inference: a 192GB unified-memory mini-PC class device (40CU RDNA 3.5 iGPU, 273GB/s, 330W); target is large MoE models at 3–4 bit, e.g. 300B-class DeepSeek/Qwen spins, all on-system RAM with no discrete GPU.
Source: ServeTheHome — "GMKtec EVO-X5 Pro Review 192GB AMD Gorgon Halo Arrives with 10GbE" (2026-11-30 18:00 EST): https://www.servethehome.com/gmktec-evo-x5-pro-review-192gb-amd-gorgon-halo-arrives-with-10gbe/

## Model releases

**Ned Kelly 7M: a fully open, from-scratch 6.97M-parameter hybrid browser tool-caller**
Event date: 2026-11-30 (HF repo created 23:02 UTC = 18:02 EST, in-window). Australian non-profit Nothing Up released Ned Kelly 7M, a 6,972,896-parameter parallel Attention + Mamba-2 hybrid (8 layers × 192 width, 4 heads/head_dim 48 with QK-norm + RoPE, Mamba-2 d_state 16, tied embeddings, 4,096-token context). It was pretrained from scratch on 7.13B tokens (1,022 tok/param) plus a 467M-token two-seed "aims-decay" soup; the authors publish every corpus title, source, rights line and SHA-256, and claim 0% Falcon distillation and 0% unprovenanced text. Weighing 27MB in float32 (verified 0.000000 max logit diff vs native weights), it targets browser-local tool calling over a five-tool ontology plus seven-level Australian content classification. On their own harness they report task-bpb 0.5459 and when2call accuracy 0.4685, versus 13–23× larger open models (Falcon-TC-90M, SmolLM2-135M, Pythia-160M) scoring worse; RBAC/restraint compliance is 1.00. License CC BY-NC 4.0 (weights/corpus), Apache-2.0 code.
Why it matters: most "tiny models" in this brief are distills or prunes of larger parents. This is a from-scratch, fully audited model that delegates facts to tools instead of memorizing them — a credible template for on-device agents where provenance and a hard non-commercial license matter. Treat the benchmark numbers as author-run.
Local inference: 27MB float32 — runs in a browser tab with no GPU at all; effectively zero VRAM, single-digit megabytes of RAM.
Source: Hugging Face — nothing-up/Ned-Kelly-7M (2026-11-30 18:02 EST): https://huggingface.co/nothing-up/Ned-Kelly-7M
Source: model card README: https://huggingface.co/nothing-up/Ned-Kelly-7M/raw/main/README.md

## Community spins and quantizations

**3-bit MLX build of the 124B Ling-3.2-air multimodal MoE for Apple Silicon**
Event date: 2026-11-30 (HF repo created 23:00 UTC = 18:00 EST, in-window). studio-rizi uploaded Ling-3.2-Air-MLX-oQ3e, an oQ3e 3-bit MLX/OMLX conversion of inclusionAI's Ling-3.2-air (BailingMoeV3-VL architecture, ~124.8B parameters across 11 shards, ~57.5GB used storage). It keeps vision (image-text-to-text), the unified thinking/tool-calling chat template and the MIT license of the base (base weights were noted in the ledger in November). An imatrix summary ships with the quant.
Why it matters: a 124B-class vision MoE at 3-bit is one of the largest Apple-Silicon-ready multimodal builds available; it puts a long-context VLM within reach of a high-memory Mac rather than a datacenter GPU.
Local inference: ~57GB on-disk 3-bit weights → needs a 64GB+ unified-memory Apple Silicon machine (M-series Max/Ultra); no discrete GPU.
Source: Hugging Face — studio-rizi/Ling-3.2-Air-MLX-oQ3e (2026-11-30 18:00 EST): https://huggingface.co/studio-rizi/Ling-3.2-Air-MLX-oQ3e

**Cave-Code-Amethyst: a Qwen3.8-27B visual-reasoning coding VLM gets a GGUF ladder**
Event date: 2026-11-30 (HF repos created 22:21 UTC = 17:21 EST, in-window). inzox released Cave-Code-Amethyst, a visual-reasoning/code-generation VLM fine-tune of Qwen3.8-27B, alongside an imatrix GGUF ladder (Q2_K_XL, Q4_K_M, Q6_K) built from Unsloth's imatrix. It is tagged for image and video understanding, 262,144-token context, and the Qwen3.5/qwen35 GGUF architecture.
Why it matters: it extends the well-supported 27B Qwen3.8 base — already a workhorse on 16–24GB cards — into a vision-plus-code role with standard llama.cpp-compatible quants, so it drops into existing local stacks without new tooling.
Local inference: 27B class; Q4_K_M ~16–17GB and Q6_K ~22GB → comfortable on a 24GB card (RTX 4090 / 5060 Ti 16GB for the smallest tier with offload); 262K context is memory-hungry in KV cache.
Source: Hugging Face — inzox/Cave-Code-Amethyst-GGUF (2026-11-30 17:21 EST): https://huggingface.co/inzox/Cave-Code-Amethyst-GGUF

**JOSIE-3-0.8B-OSS GGUF: a sub-gigabyte native vision-language model**
Event date: 2026-11-30 (HF repo created 22:09 UTC = 17:09 EST, in-window). treesoft-si quantized josie-labs' native 0.8B vision-language model into a full GGUF ladder (BF16, Q4_K_M, Q5_K_M, Q6_K, Q8_0) with an F16 mmproj, 262,144-token context, Apache-2.0. The model is a self-styled private, uncensored local assistant created by Gökdeniz Gülmez.
Why it matters: a native (not adapted) VLM at 0.8B with a vision projector and long context is a practical edge/CPU-class choice for on-device image Q&A where there is no GPU to spare.
Local inference: Q4_K_M well under 1GB; runs on CPU or any GPU with essentially no VRAM requirement; mmproj adds a small vision tower.
Source: Hugging Face — treesoft-si/josie-3-0.8b-gguf (2026-11-30 17:09 EST): https://huggingface.co/treesoft-si/josie-3-0.8b-gguf

## Inference software and benchmarks

**llama.cpp ships b12868 and b12870 with LFM3 folded-weight and OpenCL scaled-MM work**
Event date: 2026-11-30 (releases 19:39 and 21:26 UTC = 14:39 and 16:26 EST, in-window). Two builds went out inside the window. Merged PRs include #33387 "allow prism.hadamard folded weights for LFM3" (22:58 UTC), #33240 "opencl: support scaled mm" (22:39 UTC) — which brings scaled mixed-matrix support to the OpenCL backend — and #33378, a gguf-py fix preventing alignment-padding round-trip amplification (22:28 UTC). The v1.1.0 tag remains the current version marker; these are rolling builds, not a new semantic release.
Why it matters: LFM3 folded-weight support unlocks the Prism/Bonsai-style ternary re-parameterizations in stock llama.cpp, and OpenCL scaled MM widens scaled-quant support to AMD/Intel OpenCL devices that lack the CUDA/Metal fast paths.
Local inference: benefits CPU/Apple Silicon (LFM3 folded ternary) and OpenCL GPUs (RDNA/Arc) running quantized models; no new VRAM floor, but wider hardware coverage for 2–4 bit quants.
Source: GitHub — ggml-org/llama.cpp releases (2026-11-30): https://github.com/ggml-org/llama.cpp/releases
Source: PR #33387: https://github.com/ggml-org/llama.cpp/pull/33387

**vLLM adds Rubin K=64 block-scaled MMA for DeepSeek-V4.1 and breakable CUDA graphs for MXFP4**
Event date: 2026-11-30 (commits 19:24–22:33 UTC = 14:24–17:33 EST, in-window). #70867 switches DeepSeek-V4.1 specialized-decode routed-expert GEMMs to Rubin's K=64 block-scaled MMA; #68467 lets MXFP4 models use breakable CUDA graphs under batch-invariant mode; #64676 rejects DRAM watermarks that prevented MORI from evicting KV (a fix for offload pressure). Also in-window: Qwen3-VL video placeholder fix (#70521) and a Transformers-backend embedding cleanup (#69934). A KV-connector change that polls for finished transfers (#69701, 23:16 UTC) arrived just after the window and is left out.
Why it matters: Rubin-specific MMA and MXFP4 graph capture are throughput work for blackwell-class servers, but the MORI/DRAM-watermark fix directly helps owners running KV offload on consumer machines — a stuck watermark could pin host memory and starve decode.
Local inference: MORI/KV-offload fix benefits 16–24GB GPUs with host-RAM KV spill; the Rubin/MXFP4 items are server-side (B300/GB200) and not a consumer win today.
Source: GitHub — vllm-project/vllm commits (2026-11-30): https://github.com/vllm-project/vllm/commits/main

**SGLang enables TENT RDMA by default and adds a JIT DSA-indexer prefill kernel**
Event date: 2026-11-30 (commits 22:42–23:10 UTC = 17:42–18:10 EST, in-window). #52946 turns on TENT "closest_tier_only" RDMA for disaggregated serving by default; #33891 uses a JIT kernel for the DSA indexer layer-first load in HiCache; #49708 encodes large compressed PNG outputs in parallel strips for diffusion serving; #53535 adds motubrain2 diffusion model support. Smaller fixes touched hf3fs partial-L3 hits (#51431) and MiniCPM-V loader attributes (#50277).
Why it matters: default-on TENT RDMA lowers the bar for prefill/decode disaggregation over commodity fabric, and the DSA-indexer JIT trims prefill latency on long-context MoE serving — both are the kind of interconnect/kernel changes that decide whether a homelab cluster is worth wiring up.
Local inference: disaggregation/RDMA items target multi-node setups (10GbE/RoCE or better); the diffusion PNG and JIT-indexer changes help single-GPU serving of image models and long-context moes respectively.
Source: GitHub — sgl-project/sglang commits (2026-11-30): https://github.com/sgl-project/sglang/commits/main

**TensorRT-LLM speeds up Kimi-Linear expert loading and adds VisualGen quantization exclusions**
Event date: 2026-11-30 (commits 21:25–22:08 UTC = 16:25–17:08 EST, in-window). #21588 reads Kimi-Linear expert shards with pread into pinned host buffers — a decode-path performance change for MoE experts staged from host; #22120 adds layer/step quantization exclusions for VisualGen. The rest of the window was documentation: ITL formula alignment, a custom-checkpoint-loader template, and Cosmos3 generator/Reasoner serving docs.
Why it matters: pinned-buffer pread is a concrete host-to-GPU staging optimization that reduces stall when experts live in host RAM — the same pattern that matters on memory-constrained single-GPU boxes — though here it is qualified for NVIDIA's server flow.
Local inference: Kimi-Linear/VisualGen are datacenter-targeted; the technique is informative for host-offloaded MoE on 16–24GB cards but not directly usable on a GeForce without a TRT-LLM build.
Source: GitHub — NVIDIA/TensorRT-LLM commits (2026-11-30): https://github.com/NVIDIA/TensorRT-LLM/commits/main

## Also noted

- **Ternary-Bonsai-2.5-27B-GGUF (nokkela-ai, 22:23 UTC)** — a region-EU mirror/repack of the already-reported prism-ml 2-bit ternary Qwen3.8-27B build (PQ2_0/PTQ1_0/Q2_0 + MTP + mmproj, ~6.8–7.3GB, 262K context); no new claims, so not re-listed as a new item.
- **Qwen3.8-27B-GGUF (postrational, 23:57 UTC)** and **Inkling-2-Mini-pi-adapted APEX-I ladders (IsValorum, 23:43–23:47 UTC)** — created after the 18:12 EST window close and excluded.

## Just missed the window

- **NVIDIA expands national-security / export-control compliance programs** (NVIDIA newsroom, dated 2026-11-30; VideoCardz 14:14 EST, ~9 min before window open). Includes making Fleet Intelligence GPU-location verification mandatory for non-US neoclouds (already >100,000 datacenter GPUs covered), implementing the Commerce remote-access rules worldwide, and new Chief Compliance/Security Officer and VP Global Intelligence roles. It has a genuine hardware angle (GPU location verification and remote-access enforcement on AI accelerators) but was disclosed in the morning ET, outside this window, and follows multiple export-control items already in the ledger — footnoted once, never re-listed. Source: https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs

## Coverage notes

Verified 10 report units in-window: 1 hardware review, 1 from-scratch model release, 3 community quant/spin items, 4 inference-stack waves (llama.cpp, vLLM, SGLang, TensorRT-LLM), and 1 just-missed footnote (footnoted once, never again). Sources: ServeTheHome, NVIDIA newsroom, VideoCardz, Hugging Face model cards/Hub API, GitHub commit/release feeds for llama.cpp / vLLM / SGLang / TensorRT-LLM, and the HN Algolia river. Lead stories read in full (GMKtec review spec/topology/architecture pages; Ned Kelly card). Numbers are from primary sources (vendor spec table, HF model metadata/gguf config, GitHub commit titles); benchmark results that are author-run are labeled as such.

Dedupe: prior-fire and prior-day ledger candidates suppressed as already reported — notably the nvdriver/Rust NVIDIA driver story (08:55 fire), the Ryzen AI 9 575/555 and Radeon 940M/960M Medusa Point leaks and Ryzen AIR naming (08:55/14:23 fires and footnotes), Silicon Motion MGX (14:23 fire), bartowski ZwZ2-27B and mradermacher qwen3-1.7b-lovecraft (14:23 fire), vLLM #70342 Inkling2 batch-sharded sampling (reported and pre-window), and the long-running export-control/CEO threads. Roughly a dozen additional model/upload candidates were out-of-window or pre-window (HF createdAt before 19:23 UTC or after 23:12 UTC) and were not listed.

Limitations: r/LocalLLaMA remains dead this run (search.rss 404 via the reddit-reading skill; direct .json fetch hit a captcha wall) — the community lane was covered via HN Algolia and the HF Hub API instead. HN river had no substantive in-window local-AI stories (only a "self-hosted Arm Reference" repo and unrelated Apple/iPad posts). HF `createdAt` sorting is capped near 40–100 records per query, so the quant sweep is partial, not exhaustive; no new base-weight flagship releases were found in-window. Web search was intermittently empty (DDG fallback unavailable), so discovery leaned on direct index/river fetches. No padding with stale material.
