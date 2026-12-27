# AI Hardware & Local Models Brief — 2026-12-27 12:45 ET

Window: 2026-12-27 07:45 EST → 2026-12-27 12:45 EST (previous fire → this fire; new items only).

**TL;DR**
- MoEngine is a new quality-first NVIDIA Blackwell local inference engine with direct safetensors serving and hybrid VRAM+RAM MoE offload.
- llama.cpp b13733 adds opt-in BF16 activations for Qwen3.5/Qwen4 MoE; b13734 fixes a CUDA <=12.6 unroll bug.
- Bill09219's QAT MLX family targets 16/24GB Macs with SSD-streamed PLE; Agent-Venus gets a LayerFit MLX ladder for Apple Silicon.
- Also: 10GB Ampere Muse Glimmer quants, a 24–32GB FITQ2 5.0bpw tier, and new mini-vllm/LiteAI projects.

## AI hardware and silicon

No new AI hardware/silicon announcement was verified in this window. The Nvidia hardware-rental story was traced to a December 22 No Priors episode, and the SK hynix HBM4E item was already reported at 07:45; neither is re-listed.

## Model releases

No new base-weight model family was verified. In-window Hugging Face uploads of DeepSeek-V4.1-Flash-1214, GLM-5.4 and NemoChonk Nano were re-uploads of previously reported families and were suppressed.

## Community spins and quantizations

**Bill09219 Qwen4 QAT MLX 2.6-bit and 3.5-bit target 16/24GB Macs**
Event date: 2026-12-27; HF createdAt 07:53:33 EST (3.5-bit) and 07:54:59 EST (2.6-bit).
This is a new post-trained QAT/MLX family, not a base-model release. The 2.6-bit build has a 13.56GB multimodal backbone and 25.08GB total with SSD-streamed PLE; the 3.5-bit build has a 17.24GB backbone and 28.76GB total. The cards report 147.2 tok/s on a 16GB cap and 39.0 tok/s on an 8GB cap for 2.6-bit, and 170.8 tok/s on M5 Pro plus 80.4 tok/s on a physical M5 24GB for 3.5-bit; these are author-reported, not independently reproduced.
Why it matters: aggressive QAT plus SSD expert streaming makes a 35B MoE practical on small Apple Silicon Macs, but the 2.6-bit tier trades away some hard coding performance and requires the Splash runtime and a DFlash2 drafter.
Local inference: 16GB and 8GB Apple Silicon Macs with SSD PLE for 2.6-bit; 24GB Mac for 3.5-bit. Requires Splash >=1.8.1 (tested on 1.9.2).
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-2.6bit-MLX
Source: Hugging Face API, createdAt 2026-12-27T12:54:59Z — https://huggingface.co/api/models/Bill09219/Qwen4-35B-A3B-QAT-2.6bit-MLX
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/Bill09219/Qwen4-35B-A3B-QAT-3.5bit-MLX
Source: Hugging Face API, createdAt 2026-12-27T12:53:33Z — https://huggingface.co/api/models/Bill09219/Qwen4-35B-A3B-QAT-3.5bit-MLX

**Update on previously reported Agent-Venus GGUF: LayerFit MLX ladder for Apple Silicon**
Event date: 2026-12-27; HF createdAt 09:36:43–10:51:03 EST.
NetProjects released 2.5-, 3-, 4-, 5-, 6- and 8-bit MLX builds of Agent-Venus-35BA3B. Downloads range from 27.8GB (2.5-bit) to 62.0GB (8-bit); the 12.8GB n-gram table is memory-mapped. Against BF16, the 2.5-bit card reports 72.8% top-1 on plain text/code and 85.4% on chat, while 4-bit reports 87.1% and 94.9%, respectively.
Why it matters: this is a material new quant family on the previously reported Agent-Venus line, giving the agent/computer-use model a low-bit Apple Silicon path. The 2.5-bit tier is the most aggressive and has the largest fidelity loss; 3–4-bit is the better fidelity/size compromise.
Local inference: Apple Silicon MLX/oMLX, with SSD offload for the n-gram table; requires the Qwen4 runtime/oMLX 0.8.7 or the included runner.
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/netprojects/Agent-Venus-35BA3B-LayerFit-MLX-2.5bit
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/netprojects/Agent-Venus-35BA3B-LayerFit-MLX-4bit
Source: Hugging Face API, createdAt 2026-12-27T14:36:43Z — https://huggingface.co/api/models/netprojects/Agent-Venus-35BA3B-LayerFit-MLX-8bit
Source: Hugging Face API, createdAt 2026-12-27T15:51:03Z — https://huggingface.co/api/models/netprojects/Agent-Venus-35BA3B-LayerFit-MLX-6bit

**Update on previously reported Muse Glimmer 1.5: 10GB Ampere Quality and Compact GGUFs**
Event date: 2026-12-27; HF createdAt 10:33:52 EST.
jakeatx released two Muse Glimmer 1.5 30B quant families for 10GB Ampere GPUs. Quality uses 8.18GiB of on-GPU weights plus 1.33GiB of host embeddings (9.53GiB total); Compact uses 7.45GiB on-GPU plus 1.33GiB host embeddings and a 746MiB DFlash2 drafter (8.80GiB total). The Compact card reports 45.4 tok/s at 50K context and 38.6 tok/s at 250K on an RTX 3080, or 62.7 tok/s with the drafter at 100K; these are author-reported.
Why it matters: this brings the 30B multimodal model to a 10GB GPU class, but it is not a stock-llama.cpp drop-in. Both builds require llamAmpere v0.9.4 or newer and use Ampere-specific formats.
Local inference: 10GB Ampere cards such as RTX 3080, with host RAM for embeddings and optional DFlash2; no 16GB-card claim is needed for these builds.
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/jakeatx/Muse-Glimmer-1.5-30B-ATX-10GB-Quality-GGUF
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/jakeatx/Muse-Glimmer-1.5-30B-ATX-10GB-Compact-GGUF
Source: Hugging Face API, createdAt 2026-12-27T15:33:52Z — https://huggingface.co/api/models/jakeatx/Muse-Glimmer-1.5-30B-ATX-10GB-Quality-GGUF

**Update on previously reported FITQ2 line: Qwen4 5.0bpw near-lossless tier**
Event date: 2026-12-27; HF createdAt 12:42:10 EST.
karwin7664 released a 5.00bpw FITQ2 checkpoint of Qwen4-35B-A3B with 22.03GiB of total GPU weights, a 38.15GiB exact host Engram table and 60.23GiB total repository size. The card reports 0.02061 mean KL over 94,347 scored tokens, 95.86% top-1 and 99.92% top-5 agreement, and perplexity 2.3911 → 2.3877 versus BF16.
Why it matters: this is a new quant tier on the previously reported FITQ2 2.75bpw line, aimed at near-lossless serving rather than the smallest footprint. Native FITQ2 inference support is still targeting v1.1; the converter and verifier are available now.
Local inference: 24–32GB+ VRAM GPUs with 48–64GB+ host RAM; conversion was performed on one RTX PRO 6000 96GB. Requires the CUDAXceed/FITQ2 toolchain.
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw
Source: Hugging Face API, createdAt 2026-12-27T17:42:10Z — https://huggingface.co/api/models/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw

**Also noted: update on previously reported GSQ-RCO GGUF — NInfer-all package for a 16GB card**
Event date: 2026-12-27; HF createdAt 12:28:25 EST.
roofkid packaged ISTA-DASLab's Muse Glimmer 1.5 30B GSQ-RCO IQ3_S text, vision tower and DFlash2 drafter into one 15.89GiB NInfer-all file. The shipped profile targets a 16GB card, 167,936-token context, int8 KV and host-resident embeddings. The card's 92.80 versus 93.93 task-average figures are source measurements from ISTA, not repeated in NInfer.
Why it matters: this is a new runtime package on the previously reported GSQ-RCO line, combining text, vision and drafting in one artifact for a 16GB GPU. It requires a current NInfer-all build or the supplied Docker image.
Local inference: one 16GB NVIDIA card, with host memory for the token table and additional memory for vision when needed.
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/roofkid/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_S-NInfer-all
Source: Hugging Face API, createdAt 2026-12-27T17:28:25Z — https://huggingface.co/api/models/roofkid/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_S-NInfer-all

## Inference software and benchmarks

**MoEngine: new quality-first NVIDIA Blackwell local inference engine**
Event date: 2026-12-27; GitHub createdAt 10:01:42 EST.
SchizoDev/MoEngine is a new C++20/CUDA engine for Blackwell sm_120/sm_121 that serves official Hugging Face safetensors checkpoints directly. It supports NemoChonk, Qwen4, Muse Glimmer and Hy4.1-flash, with native MXFP4/FP8 paths, CUDA graphs, and hybrid VRAM+RAM MoE offload that keeps hot experts on the GPU and streams cold experts from page-locked RAM. The README emphasizes quality-first defaults and says core output is not promised to be bitwise identical.
Why it matters: this is a new local engine aimed at the same Blackwell class as RTX 50-series and DGX Spark systems, with a direct-checkpoint path and MoE host offload. It is early: there are no releases yet, and the repository declares MITNC-1.0 rather than MIT, so the license should be reviewed before commercial use.
Local inference: NVIDIA Blackwell sm_120/sm_121; no RTX 5060 Ti benchmark is claimed in the README, and no AMD support is claimed.
Source: GitHub repository, created 2026-12-27 15:01:42 UTC — https://github.com/SchizoDev/MoEngine
Source: GitHub API, createdAt 2026-12-27T15:01:42Z — https://api.github.com/repos/SchizoDev/MoEngine

**llama.cpp b13733 adds opt-in BF16 activations; b13734 fixes a CUDA <=12.6 unroll bug**
Event date: 2026-12-27; b13733 published 09:53:51 EST and b13734 published 12:43:45 EST.
b13733 adds `--act-type bf16` and related graph changes for Qwen3.5, Qwen3.5 MoE and Qwen4exp, keeping gated-delta-net gates/state and the MTP head in F32 where required. b13734 works around an nvcc <=12.6 issue that drops `#pragma unroll` after a discarded `if constexpr` branch by inserting a no-op statement.
Why it matters: this gives local users a precision option for newer MoE architectures, while the follow-up is a targeted CUDA compiler compatibility fix. The release notes do not provide a throughput benchmark, so no speedup is claimed.
Local inference: CUDA builds for Windows and Linux, targeting Qwen3.5/Qwen4 MoE on supported GPUs; b13734 specifically affects nvcc <=12.6 builds.
Source: GitHub release b13733, published 2026-12-27 14:53:51 UTC — https://github.com/ggml-org/llama.cpp/releases/tag/b13733
Source: GitHub API, published_at 2026-12-27T14:53:51Z — https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/b13733
Source: GitHub release b13734, published 2026-12-27 17:43:45 UTC — https://github.com/ggml-org/llama.cpp/releases/tag/b13734
Source: GitHub API, published_at 2026-12-27T17:43:45Z — https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/b13734

**Also noted: mini-vllm, an experimental Triton PagedAttention engine**
Event date: 2026-12-27; GitHub createdAt 11:37:09 EST.
hutaoao2021/mini-vllm is an approximately 850-line Python/PyTorch engine with custom Triton PagedAttention, continuous batching and automatic prefix caching. The README reports 456 tok/s versus 57.4 tok/s for Hugging Face static batching at concurrency 32 on an RTX 5060 8GB with Qwen1.5-1.8B, and a 4.04x throughput gain from prefix caching; these are author-reported results on a small model.
Why it matters: this is an early proof of concept for low-VRAM serving, not a production engine. It currently targets Qwen1.5/2/2.5 checkpoints and has no license declared in the repository metadata.
Local inference: RTX 5060 8GB and other NVIDIA GPUs with Triton support; small Qwen checkpoints, not a 16GB-card or large-MoE claim.
Source: GitHub repository, created 2026-12-27 16:37:09 UTC — https://github.com/hutaoao2021/mini-vllm
Source: GitHub API, createdAt 2026-12-27T16:37:09Z — https://api.github.com/repos/hutaoao2021/mini-vllm

**Also noted: LiteAI v0.1.2-beta, a local Ollama client for modest Windows laptops**
Event date: 2026-12-27; repository createdAt 11:34:13 EST and v0.1.2-beta published 11:35:34 EST.
primeadarsh/LiteAI is an unsigned-beta Windows desktop client for local Ollama inference and document retrieval. Its low-memory mode targets an 8GB laptop; the release notes report 14.1 tok/s and 3.340 seconds to first content on a 1.5B Q4_K_M Qwen sample, with Ollama and model weights downloaded separately.
Why it matters: this is a new local-AI interface for small machines, but it is an unsigned beta with unverified MSI lifecycle and cloud-generation paths. It should not be treated as a production release.
Local inference: Windows 10/11 x64 with 8GB RAM and Intel UHD Graphics; local Ollama and model weights are separate downloads.
Source: GitHub repository, created 2026-12-27 16:34:13 UTC — https://github.com/primeadarsh/LiteAI
Source: GitHub release v0.1.2-beta, published 2026-12-27 16:35:34 UTC — https://github.com/primeadarsh/LiteAI/releases/tag/v0.1.2-beta
Source: GitHub API, published_at 2026-12-27T16:35:34Z — https://api.github.com/repos/primeadarsh/LiteAI/releases/499763662

## Coverage notes

- 9 verified report units: 6 main items and 3 also-noted items. No new AI hardware/silicon announcement and no new base-weight model family was verified in the window.
- Ledger dedupe: 22 candidate groups suppressed as already reported, pre-window, or re-coverage, including 2 repeat “Just missed” footnotes (Moore Threads Lushan and ADATA CES 2027). Breakdown: 6 previous-fire ledger items, 2 repeat missed footnotes, 10 pre-window re-coverages and 4 base-model re-uploads. No new footnotes were added.
- Discovery covered 25+ candidates across Techmeme, TechPowerUp, Tom's Hardware, ServeTheHome, The Register, VideoCardz, Hugging Face, GitHub, Hacker News, Apple Podcasts and IEEE Spectrum. The Hugging Face catalog pass was targeted/partial, not exhaustive; GitHub repository search and the HN river were also walked.
- Notable dead ends: Reddit r/LocalLLaMA anonymous feed returned HTTP 404. The Tom's Hardware Asus motherboard article URL could not be resolved from the feed, and r.jina.ai/browser retrieval was blocked. davetha's GLM Radiance repo was upload-in-progress with no weights; eidonix and SuperBliss had no model card; MintoBHT contained post-window December 28 updates and was not used.
