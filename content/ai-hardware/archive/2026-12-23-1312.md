# AI Hardware & Local Models Brief — 2026-12-23 12:45 EST

Window: 2026-12-23 07:45 EST → 2026-12-23 12:45 EST (previous fire → now; UTC 12:45 → 17:45).

## TL;DR
- Panmnesia and AMD are exploring CXL-based, multi-rack memory pooling; the Fusion Switch is pre-release silicon.
- Ruskin and RuskInfer 0.2.0 are stable, non-prerelease releases for low-VRAM MoE training and serving.
- GLM-5.4 gets in-window community NVFP4, ablation, and draft-model releases, plus vLLM/SGLang serving recipes.
- No new base-weight release was verified in-window; several hardware stories were prior-day re-coverage and were suppressed.

## AI hardware and silicon

**Panmnesia and AMD announce CXL-based memory expansion for AI data centers** — 2026-12-23 (TechPowerUp 12:01 EST)
Panmnesia says it will collaborate with AMD on CXL-based memory expansion using its PCIe 6.4-CXL 3.2 Fusion Switch and AMD EPYC processors. The switch can bridge CXL/PCIe devices and create a shared memory pool across racks, with port-based routing for flexible topologies. The Fusion Switch is pre-release silicon; AMD's EPYC 9006 series supports CXL 3.1, and no shipping product or performance figures were announced.
Why it matters: CXL memory pooling could ease capacity and bandwidth constraints for large MoE models and KV caches, but this is an early infrastructure announcement rather than a deployable consumer product.
Local inference: targets multi-rack AI servers and host-memory/CXL offload; it does not directly change an RTX 5060 Ti 16GB setup.
Source: Panmnesia, 23 Dec 2026 — https://panmnesia.com/news/en/2026-12-23-panmnesia-amd-eng/
Source: TechPowerUp timestamped syndication, 23 Dec 2026 12:01 EST — https://www.techpowerup.com/news-tags/CXL

## Model releases

No new base-weight release was verified in this window. The GLM-5.4 MXFP8/BF16 initial HF commit was 06:21 EST, before the window; the 09:42 EST HN thread was re-coverage. Community quant and spin updates are below.

## Community spins and quantizations

**RadixArk releases GLM-5.4 NVFP4 quant — update on previously reported GLM-5.4** — 2026-12-23 07:49 EST
The initial weights commit landed at 12:49:04 UTC. RadixArk's experts-only W4A4 NVFP4 checkpoint is 434.18 GiB across 282 shards; the card describes the 754B-class GLM-5.4 MoE with about 42B physical active parameters (56B compute-equivalent) and 1M context. It lists validation on 8× B300/GB300 and a 2×4 GB300 recipe.
Why it matters: the checkpoint is substantially smaller than the BF16 and MXFP8 versions, making large-model local serving more feasible on Blackwell clusters, though it remains far beyond a single consumer card.
Local inference: 434.18 GiB checkpoint; requires a multi-GPU cluster, not an RTX 5060 Ti 16GB or DGX Spark-class device.
Source: RadixArk/GLM-5.4-NVFP4 model card, release date 23 Dec 2026 — https://huggingface.co/RadixArk/GLM-5.4-NVFP4
Source: HF commits API, initial release commit 23 Dec 2026 12:49:04 UTC (07:49 EST) — https://huggingface.co/api/models/RadixArk/GLM-5.4-NVFP4/commits/main?limit=5

**OpenUncensored ships a GLM-5.4 directional-ablation variant** — 2026-12-23 09:17 EST
The new HF repository contains the full approximately 780 GB MXFP8 weights (about 727 GiB), with 29 tensors changed in 22 of 282 files. The card describes a directional ablation and reports ordinary-prompt KL 0.07 and MMLU 91.7% versus 92.8% for the stock model; it was tested on 4× B300 with vLLM.
Why it matters: this is a community weight edit, not an official Z.ai release, and it illustrates how quickly the GLM-5.4 ecosystem is producing modified checkpoints that need separate quality and safety evaluation.
Local inference: same approximately 780 GB / 727 GiB footprint as the MXFP8 base; tested on 4× B300, not consumer hardware.
Source: OpenUncensored/GLM-5.4-Uncensored model card, 23 Dec 2026 — https://huggingface.co/OpenUncensored/GLM-5.4-Uncensored
Source: HF API createdAt 23 Dec 2026 14:17:48 UTC (09:17 EST) — https://huggingface.co/api/models/OpenUncensored/GLM-5.4-Uncensored

**systalyze publishes a GLM-5.4 DFlash2 MXFP8 draft** — 2026-12-23 12:28 EST
The new repository contains a 2.4B-parameter BF16 draft of approximately 4.8 GB, with recommended draft length 5 (up to 7) and SGLang/vLLM commands plus Blackwell attention/KV options. It is a draft for GLM-5.4, not a standalone replacement model.
Why it matters: day-0 speculative-decoding support can improve decode for the new Loop model when the target weights are being served.
Local inference: the draft itself is about 4.8 GB, but the target GLM-5.4 still requires a large GPU cluster; this is not a 16GB standalone model.
Source: systalyze/GLM-5.4-DFlash2-MXFP8 model card, 23 Dec 2026 — https://huggingface.co/systalyze/GLM-5.4-DFlash2-MXFP8
Source: HF API createdAt 23 Dec 2026 17:28:50 UTC (12:28 EST) — https://huggingface.co/api/models/systalyze/GLM-5.4-DFlash2-MXFP8

## Inference software and benchmarks

**Ruskin and RuskInfer 0.2.0 stable releases target low-VRAM MoE training and serving** — 2026-12-23
RuskInfer v0.2.0 was published at 13:50:12 UTC (08:50 EST), and Ruskin v0.2.0 at 14:39:50 UTC (09:39 EST); both are non-prerelease releases. Ruskin adds faster Qwen4 training, a standard preset, an Unsloth head-to-head, and adapter interop; RuskInfer adds the standard preset and native GGUF LoRA serving for Qwen4, Inkling 2, and Qwen3.5. Author-reported benchmarks include Colab L4 4-bit Qwen4 training in 10.1 minutes versus Unsloth's 17.1 minutes, and RTX 4060 8GB Qwen4 serving at 72.8 tok/s for the standard preset versus 50.9 tok/s for tuned llama.cpp.
Why it matters: stable releases make GGUF MoE fine-tuning and serving more accessible on small NVIDIA GPUs, while the README is explicit that Linux/WSL2 is required and large models still need substantial RAM or NVMe streaming.
Local inference: documented for 6–8GB+ through 24–80GB NVIDIA GPUs, Turing through Blackwell; a 16GB Blackwell card is within the supported class, but the cited benchmarks are RTX 4060 8GB and Colab L4, not a 5060 Ti. Native Windows, macOS, and AMD ROCm are unsupported.
Source: RuskInfer v0.2.0 release, published 23 Dec 2026 13:50:12 UTC — https://api.github.com/repos/williamkgmartin/ruskinfer/releases/tags/v0.2.0
Source: Ruskin v0.2.0 release, published 23 Dec 2026 14:39:50 UTC — https://api.github.com/repos/williamkgmartin/ruskin/releases/tags/v0.2.0
Source: RuskInfer README benchmarks — https://raw.githubusercontent.com/williamkgmartin/ruskinfer/main/README.md

**GLM-5.4 serving recipes land in vLLM and SGLang — update on previously reported GLM-5.4** — 2026-12-23
SGLang PR #60943 merged at 13:32:55 UTC (08:32 EST) and adds 81 recipes across 11 hardware choices, including NVIDIA B300/GB300/B200/GB200, H200/H100, AMD MI350X/MI355X, TPU7x, and T-HEAD Zhenwu; 58 are marked verified and 23 not verified. vLLM PR #77221 merged at 13:43:57 UTC (08:43 EST) and adds an MXFP8 recipe for Blackwell and AMD Instinct MI350X/MI355X, with dedicated GLM-5.4 images and hardware overrides. The recipes cover the 754B, 1M-context model and the RadixArk NVFP4 quant.
Why it matters: day-0 serving support for the Loop architecture and multiple quant formats reduces deployment friction; the base weights were pre-window, so these are new software updates rather than a new base release.
Local inference: targets data-center GPUs, TPUs, and PPUs; no consumer 16GB-card support is claimed.
Source: SGLang PR #60943, merged 23 Dec 2026 13:32:55 UTC — https://github.com/sgl-project/sglang/pull/60943
Source: vLLM PR #77221, merged 23 Dec 2026 13:43:57 UTC — https://github.com/vllm-project/vllm/pull/77221

## Coverage notes
- Verified: 6 report units — 1 hardware/interconnect, 0 new base-weight releases, 3 community spins/quants, and 2 inference-software units; 4 new + 2 updates. The Ruskin/RuskInfer item is one companion-release unit.
- Ledger/window dedupe: 10 candidates suppressed as already-reported or pre-window re-coverage, including GLM-5.4 base weights and the prior-day Muse Glimmer benchmark. No repeat `missed:` footnotes were emitted.
- Sources swept: TechPowerUp, Tom's Hardware, The Register, VideoCardz, ServeTheHome, Techmeme, HN Algolia, GitHub releases/PRs, Hugging Face, PyPI, Olares, and Baseten.
- Limitations: Reddit anonymous Atom returned HTTP 404; the ROCm compatibility tracker fetch was blocked; some search providers timed out. llama.cpp b13660–b13665 were automated prereleases and were not counted as news. No stable vLLM, SGLang, Ollama, or TensorRT-LLM release was verified in-window.
