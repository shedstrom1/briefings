# AI Hardware & Local Models Brief — INTELLECT-4 284B MoE opens under MIT; Ollama cuts v0.40.25-rc0

**Window:** 2026-12-18 17:45 EST → 2026-12-19 07:45 EST (this run's fire time; previous fire 2026-12-18 17:45). New-items-only brief — events already reported by prior fires are suppressed (see Coverage notes).

**TL;DR**
- **Prime Intellect released INTELLECT-4**, an open 284B-parameter Mixture-of-Experts model (13B active) with a 1M-token context, MIT license, and a natively-trained recursive-language-model (RLM) design for long-running agentic work; 81.0 on Terminal-Bench, vLLM day-0 recipe merged in-window.
- **Muse Glimmer 1.5 30B** (base reported Dec 18) drew a **167-repo overnight derivative/quant wave** — bartowski and mrfakename GGUFs, refusal-direction, uncensored, KLDQ-v4, Basalt, Radiance, VAL-APEX tiers, and MLX-4bit ports.
- **Ollama cut v0.40.25-rc0** (first rc since v0.40.24 stable), adding Muse Glimmer 1.5 support and a llama.cpp b13494 bump while bundling the NemoChonk (Mistral 5) trunk import.
- **Engine merge wave:** llama.cpp 21 commits + 12 prerelease tags (b13489–b13509), vLLM 23, SGLang 34, TensorRT-LLM 27 — highlights include the vk-evolve AMD RDNA flash-attention PR merging upstream, a Blackwell GLM 5.3 Flash +32.2% decode kernel, and FlashInfer MegaMoE landing on Rubin.
- **AI hardware/silicon was quiet** in the overnight Fri→Sat window; two pre-window releases (Loyal Pack-of-Pups, NVIDIA Cascade-3) are flagged as just-missed footnotes.

## Model releases

**Prime Intellect releases INTELLECT-4 — open 284B MoE, 13B active, 1M context, MIT**
*Event date: Dec 18, 2026 (announcement blog + X post). HF weights repo registered Dec 17 23:49 EST (staged); main-branch commit Dec 18 22:58 EST.*

Prime Intellect released INTELLECT-4, a 284B-parameter Mixture-of-Experts model with 13B active parameters and a 1M-token context window, trained natively as a recursive language model (RLM) for long-running agentic work — delegating subtasks and writing resumable summaries. Weights are out under an MIT license with the post-training stack open-sourced, and the lab reports 81.0 on Terminal-Bench. A free Prime Agent tier is offered, which collects traces intended to train the successor INTELLECT-4.1. vLLM merged a day-0 launch recipe (#75484) in-window, and coverage clustered Dec 18 evening–Dec 19 (The Defiant, PakTechStan, ReadMex) plus an HN post at 00:40 EST.

*Why it matters:* A frontier-scale (284B / 13B-active) open-weight MoE with a 1M context and a permissive MIT license is a strong substrate for self-hosted agents; the RLM design plus open post-training stack targets reproducible open agentic post-training rather than a one-off checkpoint.

*Local inference:* The launch recipe calls for multiple data-center GPUs (per The Defiant). 284B total parameters means roughly ~150 GB of weights at 4-bit — multi-GPU server class or heavy SSD-streaming MoE offload; the 13B active parameters keep per-token compute modest, but the full expert set must be resident or streamed. Not single-consumer-GPU.

Source: Prime Intellect — "Introducing INTELLECT-4" (blog, Dec 18, 2026): https://www.primeintellect.ai/blog/intellect-4
Source: The Defiant — "Prime Intellect Releases INTELLECT-4 With Open Weights" (~Dec 19 00:10 EST): https://thedefiant.io/frontier/ai/prime-intellect-releases-intellect-4-with-open-weights
Source: Hugging Face — PrimeIntellect/INTELLECT-4: https://huggingface.co/PrimeIntellect/INTELLECT-4
Source: vLLM — launch recipe PR #75484 (merged in-window): https://github.com/vllm-project/vllm/pull/75484

## Community spins and quantizations

**Update on previously reported — Muse Glimmer 1.5 30B (ledger: muse-glimmer-1.5-30b, Dec 18 17:45 fire): overnight derivative/quant wave, 167 new HF repos**
*Event window: Dec 18 17:47 EST → Dec 19 07:06 EST (post-boundary churn; the pre-17:45 day-0 GGUF wave was reported by the Dec 18 17:45 fire).*

The 30B multimodal Muse Glimmer 1.5 base, reported at launch in the previous fire, attracted a large overnight derivative wave inside this window: 167 new Hugging Face repos. The most-used/most-liked include mrfakename's abliterated GGUF (L6, 9,164 downloads, 17:47 EST), bartowski's standard GGUF (L5, 9,774 downloads, 18:23 EST), joaoalvarenga's uncensored GGUF (L18, 3,642 downloads, 20:58 EST), Akahsizrr's KLDQ-v4 GGUF (L10, 2,181 downloads), alesha-pro's refusal-direction variant (L24), jesdga's Basalt (L12), plus IsValorum's VAL-APEX MiniPlus/NanoPlus tiers, DavidAU's Dystopia Fine-Tune TWO, mlx-community's MLX-4bit and PokeBench's oQe-9.2G MLX ports, and a litert-community build.

*Why it matters:* A 167-repo overnight spin wave (quants, abliterations, uncensored/refusal-direction variants, MLX ports) signals strong community adoption of the base and broad quant coverage for VRAM-constrained hardware within a day of launch.

*Local inference:* 30B-class base; 4-bit GGUF quants (~16-18 GB) target 16-24 GB consumer GPUs (RTX 4090 24 GB / RTX 5060 Ti 16 GB tight); MLX-4bit and oQe ports target Apple Silicon unified memory (32 GB+); KLDQ/Basalt/Radiance/VAL-APEX tiers offer finer VRAM/quality trade-offs.

Source: Hugging Face — top in-window derivative repos (created/likes/downloads via HF API): https://huggingface.co/bartowski/Muse-Glimmer-1.5-30B-GGUF · https://huggingface.co/mrfakename/Muse-Glimmer-1.5-30B-abliterated-GGUF · https://huggingface.co/alesha-pro/Muse-Glimmer-1.5-30B-refusal-direction · https://huggingface.co/joaoalvarenga/Muse-Glimmer-1.5-30B-GGUF-uncensored

**Also noted — NemoChonk family overnight quant tiers (57 new HF repos)**
The recently-reported NemoChonk MoE family (Nano 95B-A7B, Flash 422B-A24B; Mistral 5-based) picked up 57 overnight quant/spin repos: turboderp's exl3 (L11), TensorFold's DFlash2 (L6), KeyAI-LLM's Abliterated oQ3e/oQ3.5e/oQ4e-mtp tiers, Tangenius IQ3_XXS-Radiance, Xylolabs GSQ-RCO GGUF (1,658 downloads), tekosML Flash EXL3 1.90 bpw, and precisit MLX mixed 3.52/4.42 bpw builds.
*Local inference:* Nano 95B-A7B tiers (~2-4 bpw) target high-VRAM consumer/pro GPUs and Apple Silicon with offload; Flash 422B-A24B is multi-GPU/server class.

Source: Hugging Face — https://huggingface.co/turboderp/NemoChonk-Nano-95B-A7B-Preview-exl3 · https://huggingface.co/Xylolabs/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF

## Inference software and benchmarks

**Ollama cuts v0.40.25-rc0 — adds Muse Glimmer 1.5, bundles NemoChonk (Mistral 5) import**
*Event date: Dec 19, 2026, 04:09 EST (prerelease tag published).*

Ollama published its first release candidate toward v0.40.25 (tag v0.40.25-rc0, 04:09 EST), the first rc since v0.40.24 stable (reported in the previous fire). The rc adds first-class Muse Glimmer 1.5 support (#20680) and bumps llama.cpp to b13494 (#20676), while bundling previously-merged work: the NemoChonk (Mistral 5) quantized-trunk import for the Apple MLX runner (#20649), headless-Linux sign-in (#20662), mlxrunner draft-next-block (#20590), and a control-token tokenization fix (#20661).

*Why it matters:* It keeps Ollama's model catalog current with the two hottest recent open releases (Muse Glimmer 1.5, NemoChonk/Mistral 5) and continues hardening the Apple MLX runner (draft-next-block, NemoChonk trunk import) — relevant for Mac-local inference.

*Local inference:* Ollama targets consumer CUDA/Metal and the Apple MLX runner; the rc extends support to Muse Glimmer 1.5 (30B-class, 16-24 GB GPUs / Apple Silicon) and NemoChonk quantized trunks on Apple Silicon.

Source: GitHub — ollama/ollama release v0.40.25-rc0 (Dec 19, 2026 04:09 EST): https://github.com/ollama/ollama/releases/tag/v0.40.25-rc0
Source: GitHub — compare v0.40.24...v0.40.25-rc0: https://github.com/ollama/ollama/compare/v0.40.24...v0.40.25-rc0

**Engine merge wave — llama.cpp / vLLM / SGLang / TensorRT-LLM (in-window)**
*Event window: Dec 18 17:45 EST → Dec 19 07:45 EST.*

Default-branch merge activity across the four major inference stacks in-window: llama.cpp 21 commits + 12 prerelease tags (b13489–b13509), vLLM 23, SGLang 34, TensorRT-LLM 27; ComfyUI 1, transformers 1, MLX 0. Hardware-fit highlights:
- **llama.cpp:** the vk-evolve AMD RDNA scalar flash-attention optimization (#34153) merged upstream — a material update on the Dec 11 report that the PR was "upstream-bound"; CUDA few-row MMQ for MXFP4 (#34768); Muse Glimmer multimodal fixes (BF16 accumulation #35195, video frame sampling #35170); OpenCL group-norm fusion fix (#35169); MCP settings UI (#35112).
- **vLLM:** day-0 INTELLECT-4 recipe (#75484); GLM 5.3 Flash TP8 specialized-decode kernel on Blackwell, +32.2% E2E throughput; Cloudflare/clef-2 on /v1/systemone (#74504); "Mistral Large 5" renamed to "Mistral 5" (#75716).
- **SGLang:** MiniMax-H3 audio-VAE NPU optimization (#58724); Muse Glimmer 1.5 cookbook (#59497); FlashInfer MegaMoE enabled on Rubin (#57345); jinaocr model support (#49952); native web_search/web_fetch for all models on /v1/responses (#57387).
- **TensorRT-LLM:** MiniMax-M3.1-Flash sm103 DEP16/DEP32 generation ModelCore (#24035); async NIXL remote I/O pool for KVCM2 (#24240); Model Streamer checkpoint loading (#20781); XQA exact int8→bf16 KV conversion (#22779).

*Why it matters:* Steady upstreaming of quantized-KV, MoE, and vendor-specific (RDNA/Blackwell/Rubin/NPU/Ascend) kernels — the RDNA flash-attention merge and MXFP4 MMQ directly widen what runs efficiently on AMD Radeon and newer NVIDIA parts.

*Local inference:* RDNA flash-attention → AMD Radeon; MXFP4 MMQ + Blackwell GLM decode → RTX Blackwell / datacenter B-series; MegaMoE on Rubin → next-gen NVIDIA; MiniMax-M3.1-Flash sm103 → Blackwell.

Source: GitHub — ggml-org/llama.cpp: https://github.com/ggml-org/llama.cpp · vllm-project/vllm: https://github.com/vllm-project/vllm · sgl-project/sglang: https://github.com/sgl-project/sglang · NVIDIA/TensorRT-LLM: https://github.com/NVIDIA/TensorRT-LLM

## AI hardware and silicon

Quiet this window. No new GPU, NPU, accelerator, HBM, DGX Spark / box-class, or single-board AI hardware announcements surfaced inside the overnight Fri→Sat window across Tom's Hardware, VideoCardz, TechPowerUp, ServeTheHome, The Register, or vendor newsrooms. (The Lemire Zen 6c memory-level-parallelism post and the Nvidia ~$5/GPU-hour leasing re-coverage both re-surfaced in-window but are already-reported events — see Coverage notes.)

## Just missed the window

- **Loyal AI "Pack-of-Pups"** — a 35B MoE ternary model based on Qwen4-35B-A3B (~16 GB; ternary weights with SSD-streaming for a few-GB active footprint), demonstrated running on consumer hardware including a MacBook Pro M5 Max and even an Apple Watch Ultra 4. Blog + HF weights dated Dec 17, 2026 (pre-window); re-surfaced on HN at 04:25 EST Dec 19 (1 point). Never previously reported. Source: https://loyal.ai/packofpups · https://huggingface.co/LoyalAI/Pack-of-Pups
- **NVIDIA Nemotron-Labs-Cascade-3-30B-A3B** — a 30B MoE (3B active) open-weight base (163 likes at check), released Dec 18, 2026 00:31 EST (~17h before window start; pre-window). An in-window derivative wave followed (12 MLX-4bit/8bit, oQ8e/oQ6e/oQ4e/oQ3.5e, GGUF, FiskQ, Heretic repos, Dec 19 00:06–07:15 EST). Never previously reported. Source (derivative example): https://huggingface.co/dsif2012/Nemotron-Labs-Cascade-3-30B-A3B-MLX-8bit

## Coverage notes

- **Verified items this run:** 4 report units (3 new: INTELLECT-4, Ollama v0.40.25-rc0, engine merge wave; 1 update: Muse Glimmer 1.5 derivative wave) + 1 also-noted (NemoChonk overnight tiers) + 2 first-time just-missed footnotes (Pack-of-Pups, Cascade-3). Zero re-listed events.
- **Ledger dedupe:** ~7 candidates suppressed as already-reported — Zen 6c MLP (Lemire; HN 50963370 re-surfaced Dec 19 04:34 EST; ledger zen6c-mlp, Dec 18 12:45 fire), Nvidia ~$5/GPU-hour leasing (Tom's Hardware Dec 18 / qz.com Dec 17 "AI Compute Partnership"; ledgered "Nvidia leasing Dec 11"), Muse Glimmer 1.5 base launch (Dec 18 17:45 fire — derivative wave reported as an update instead), NemoChonk base/family (Dec 17-18 fires — overnight tiers noted as churn), Ollama v0.40.24 stable (Dec 18 17:45 fire), llama.cpp b13467/b13468 (Dec 18 17:45 fire), vLLM clef-2 base (Dec 14 lcpp report). Plus ~4 excluded as out-of-window/out-of-scope: AMD Hyperloom expansion (Dec 15, pre-window, never previously reported — too far outside to footnote), Intel Xe3 +12.6% Linux (Dec 17, gaming-focused), Nvidia-Intel $5B RTX chiplets (Sept 2025, old), and the Pack-of-Pups / Cascade-3 bases (footnoted above).
- **Indexes swept:** Hugging Face createdAt sweep (2,396 in-window repos, full coverage to boundary), HN Algolia river (200 stories), GitHub commit/tag waves for llama.cpp, vLLM, SGLang, TensorRT-LLM, Ollama, ComfyUI, transformers, MLX.
- **Dead ends / thin leads (not pursued):** CDX Fold "Show HN" (Apple Silicon MLX memory-folding tool; in-window HN 2 points, but the product page carries no release date and claims are vendor-reported — rejected as undated); a bare-metal Ring-0 Rust LLM engine Show HN (repo behind a bot-wall, 2 points); a "Scalable MatMul-free language modeling on neuromorphic hardware" Nature paper (HN 1 point, publication date unverified); SYEDSHAAZ/Synapse-1-28B (2 likes, card not read). r/LocalLLaMA remains a standing 403 dead end. The Tom's Hardware Nvidia-leasing URL and a runtimewire INTELLECT-4 URL both 404'd (neither needed — deduped/corroborated elsewhere).
- **Hardware/silicon was thin** (overnight Fri→Sat window); the brief is model- and inference-software-weighted this run.