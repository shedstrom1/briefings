# AI Hardware & Local Models Brief — Sunday quiet: Rust MoE engine puts 35B on 6 GB; 21-commit wave, zero tags

**Window:** 2026-12-13 08:23 → 12:45 EST (13:23Z → 17:45Z) · previous fire 2026-12-13 08:23 EST (07:45 slot ran late)

**TL;DR**
- **rustico**: a new Apache-2.0 Rust inference engine surfaced on HN in-window — Qwen4-35B-A3B (35B MoE) at 34-38 tok/s decode on a 6 GB RTX 3060 Laptop GPU + 38 GB RAM, experts tiered VRAM→RAM→NVMe, 1.43× llama.cpp decode at 64k context. Repo created Dec 11 (pre-window, zero traction then); first public surfacing + active push in-window.
- **Stack wave (quiet)**: 21 in-window commits — SGLang 10, llama.cpp 5, vLLM 4, TensorRT-LLM 2; Ollama/ComfyUI/MLX 0; zero release tags across the checked repos.
- **HF churn thin**: 902 new repos in-window (exhaustive sweep, both boundaries reached), max 6 likes, download counters lagging at ~0 — hobby-grade only; standouts bundled below.
- **Zero verified silicon events, zero new base weights.** SMIC "5-6 years behind TSMC" re-coverage suppressed (underlying Tencent interview ~Dec 12, pre-window; 08:23 fire judged interview-not-event).

## AI hardware and silicon

**No verified in-window items.** Sunday was quiet on silicon: no launches, no driver/firmware capability changes, no MLPerf drops, no DGX Spark / mini-PC / board-class announcements in-window across Tom's Hardware, ServeTheHome, wccftech, VideoCardz, TechPowerUp, Phoronix, The Register, and vendor newsrooms.

What was checked and why nothing qualified:
- Tom's Hardware in-window (08:23→12:45 EST): Uniformation S10 resin printer review, Cybercab Miami launch, Sony proprietary-SSD workaround, Kyiv air-defense game built with Claude Code, China 1,010-drone swarm drill — all out of scope. The 08:30 EST SMIC co-founder piece ("five or six years behind TSMC") is in-window as a publication but re-reports a Tencent News interview from ~Dec 12; the 08:23 fire already judged it interview-not-event, and the event date (interview) anchors outside the window — suppressed, not re-listed.
- ServeTheHome: nothing newer than Dec 12 23:33 UTC (Dynatron J23 cooler — already suppressed out-of-scope).
- wccftech homepage: GUNNIR MXM Arc Pro B70 (footnoted Dec 12 — never again), Core Ultra 9 4950K Geekbench (reported Dec 8), RDNA5 Mesa 27.0 patches (gaming-driver, suppressed pattern), China 2D-memory startup piece (article dated Dec 11, pre-window), AMD/NVIDIA GPU-share revenue story (gaming market) — nothing in-window and in-scope.
- VideoCardz: Cloudflare "Access block" (2-strike → dead). TechPowerUp RSS: known-404. Phoronix: feed endpoints return HTML, 0 items (2 attempts). The Register: .atom empty + /datasheet 404. NVIDIA blog: latest Dec 10. AMD/Intel newsroom RSS: 404.

## Model releases

**No new base weights in-window.** The exhaustive HF createdAt sweep found 902 repos created inside the window (1,000 records fetched; coverage 12:53Z→17:47Z straddles both boundaries; newest in-window batch through 17:45Z): every one is a quantization, fine-tune, merge, or derivative of an already-reported base. Max 6 likes; download counters lag at ~0 minutes after creation, so likes is the only usable traction signal. The HF trending API (recovered this fire, was down at 08:23) shows only pre-window/reported orgs and bases (Qwen, unsloth, AtomicChat, ISTA-DASLab, ideogram-ai, CohereLabs, Nanbeige, ACE-Music, baidu); the in-window AmphionLive entry (238 likes, lastModified 13:02Z) is a dataset, not a model release — the org's newest model repo is Dec 5.

## Community spins and quantizations

**Churn bundle — 902 in-window repos, nothing above hobby grade (max 6 likes).** Sunday's HF river is quant/finetune churn on already-reported bases; the standouts, with honest timestamps:

- **SC117/Swift-Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF** (created 09:21 EST, 6 likes — top in-window by likes): Swift-Qwen4 abliterated × GSQ-RCO quant churn continues (base wave reported Dec 11; QUASAR-QAT ladder reported in the 08:23 fire). https://huggingface.co/SC117/Swift-Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF
- **prithivMLmods/NuExtract3-MTP-GGUF** (11:22 EST): MTP-flavored GGUF of numind/NuExtract3 — the established (Apr 2026, 405 likes / 22.6k downloads) document-extraction VLM (Qwen3.5-based image-text-to-text, OCR/markdown). An MTP head enables speculative decoding in llama.cpp-class runtimes. https://huggingface.co/prithivMLmods/NuExtract3-MTP-GGUF
- **SharkQuant/Swift-Qwen4-35B-A3B-XeBit4.9** (12:42 EST — 3 minutes before window close): XeBit-format quant tagged xe-serve / intel-arc / battlemage / b70 — the Swift-Qwen4 base paired with Intel's Arc Pro B70 (32 GB) inference card via xe-serve. 0 likes / 0 downloads at creation; too new to judge traction. https://huggingface.co/SharkQuant/Swift-Qwen4-35B-A3B-XeBit4.9
- **dhyabi/Qwen4-35B-A3B-1GB-GGUF** (09:50 EST, 1 like): a "1GB"-tier imatrix GGUF claim on Qwen4-35B-A3B — extreme low-memory experiment, unverified, named for completeness. https://huggingface.co/dhyabi/Qwen4-35B-A3B-1GB-GGUF
- **flintglass/Gemma-4-26B-A4B-PrismDiff (+ Multilingual)** (12:40-12:44 EST): code-review / git-diff / bug-detection variant on Gemma-4-26B-A4B-it — Prism-series churn (series reported Dec 1/2/7); 0 likes. https://huggingface.co/flintglass/Gemma-4-26B-A4B-PrismDiff
- **mradermacher/ZAYA1.5-8B-Diffusion-i1-GGUF** (12:14 EST): i1 imatrix ladder on ZAYA1.5-8B-Diffusion (base GGUF wave reported Dec 11). https://huggingface.co/mradermacher/ZAYA1.5-8B-Diffusion-i1-GGUF
- Hobby tier noted but not promoted: MrZrX/G-2_BSnA (from-scratch GPT-2 on Wikipedia, MIT, 2 likes), BuildWithAdrian/Mynah-4B (Qwen3.5-4B tweet-style FT, 2 likes), ImLinze/Canto-0.6B (Qwen3-Embedding-0.6B MLX code retriever), RaspizdAI/petuh-2.1 (Russian llama SLM FT), NBYB/SeoraAI-ABLE-7.1, IvmeLabs/Ivme4-Koyot-Preview (no tags/license).

*Local inference:* the bundle tracks the reported bases' hardware fit — Swift-Qwen4-35B-A3B quants span 9.74 GB (IQ1_S, 12 GB GPU / 16 GB Mac class) to 38.61 GB (Q8_0) per the 08:23 fire's QUASAR ladder; NuExtract3-MTP and the Gemma-4-26B-A4B PrismDiff variant target consumer-GPU / llama.cpp-class runtimes; XeBit4.9 targets Intel Arc Pro B70 (32 GB, Battlemage) via xe-serve.

## Inference software and benchmarks

**rustico — Rust MoE engine: 35B at 34-38 tok/s on a 6 GB laptop GPU (first public surfacing in-window)**

A new Apache-2.0 Rust inference engine, **rustico**, surfaced on HN in-window (Dec 13, 11:31 EST, item 50878309) and took an active development push the same morning (09:48 EST). It targets Mixture-of-Experts models on consumer GPUs by tiering weights: hot experts in an LFU VRAM cache, the rest computed from system RAM (AVX2/AVX-512), with a 20 GiB NVMe "Engram" table read on demand. On an RTX 3060 Laptop 6 GB + 38 GB DDR4 running a GSQ-RCO-IQ3_XXS quant of Qwen4-35B-A3B, the author reports 34-38 tok/s decode from 4k to 64k context, 64k tokens resident in 5.4 GB VRAM, 9/9 needle-in-a-haystack at 16k/32k/64k, and 1.43× llama.cpp decode at 64k on the same machine; a tiered prefix cache cuts 7k-token-prefix first-token latency from 23 s to 4 s. Memory layout: ~2.1-2.7 GiB VRAM hot-expert cache + 0.65 GB quantized KV at 64k; ~32 GB RAM for routed experts/embeddings.

Honest dating: the repo was created Dec 11, 15:25 EST (pre-window; it slipped through the Dec 11 17:45 fire with zero traction — 4 stars, no coverage). The in-window events are the HN surfacing and the active push; this is first in-window visibility, not a new release. Disclosed limits (author): single model only (Qwen4-35B-A3B, GGUF arch `qwen4exp`), Linux x86-64, v0.1.0, Vulkan/SYCL experimental, no ROCm, speculative decoding off by default (no speedup on the test hardware), 12 GB config unmeasured. All numbers author-reported, single source.

Sources: HN https://news.ycombinator.com/item?id=50878309 (Dec 13 16:31Z); project page https://emanuelepaiano.github.io/rustico/en/index.html; repo https://github.com/emanuelepaiano/rustico (created Dec 11 20:25Z, pushed Dec 13 14:48Z, 4 stars, Apache-2.0).

*Local inference:* targets the 6-8 GB laptop-GPU class (RTX 3060 Laptop 6 GB + 32-38 GB system RAM); the RAM/NVMe tiering runs the same direction as KTransformers/llama.cpp MoE offload, packaged as a single-purpose Rust engine with a published memory layout.

**Merge wave — 21 commits across the stack, zero release tags (Sunday-quiet)**

Window-filtered commit sweep (13:23Z→17:45Z) across seven repos: SGLang 10, llama.cpp 5, vLLM 4, TensorRT-LLM 2, Ollama 0, ComfyUI 0, MLX 0. No release tags — latest remain llama.cpp b13171 (Dec 11), vLLM v0.35.0 (Dec 8), SGLang v1.0.0 (Dec 4), Ollama v0.40.22 (Dec 5), TensorRT-LLM v1.4.0rc6 (Dec 9), ComfyUI v0.48.0 (Dec 9); ktransformers last v0.7.2 (Oct 15); llamafile repo 404 (known).

- **llama.cpp**: CUDA `mm_ids_helper` specialization for `n_expert_used == 1` (#34581 — MoE decode path); CUDA constant-V load for unpadded head dims (#33161); Vulkan bfloat16 `conv_2d_dw` (#34476); multi-device AllReduce test harness (#34574); CI ccache bump.
- **SGLang**: a five-commit diffusion-fix cluster (auto residency on cold Hub caches #55145, local media paths #57139, mixed-dtype component copies #57424, layerwise parking #57558, Ulysses copy-engine gating #57586); fused-FP8 QKV/KV-cache reserved-slot-0 write skip (#57045); mamba prompt-tail checkpoint preservation after prefix forks (#54989); DP-attention eager-prefill headroom (#57689); cookbook reorg (#54831); NPU docs for DeepSeek-V4-Flash/V4.1-Flash DSpark Compact + HiCache deployment (#45554).
- **vLLM**: KV-offload deferred-async-load manager-lock fix (#73862); SleepMode post-load state isolation from the weights pool (#73765); multimodal image-decode-option hashing (#67561); hybrid-model packed-block-size test (#74028).
- **TensorRT-LLM**: `prompt_embeds` support with `generation_first` disaggregated serving (#23657); CI waiver (#23883).

Why it matters: a correctness-and-fix Sunday — the SGLang diffusion cluster and the vLLM KV-offload/SleepMode fixes are stability work rather than hardware-fit changes; llama.cpp #34581 (single-active-expert MoE specialization) and the SGLang NPU deployment docs are the only items with a direct hardware-fit angle.

Sources: GitHub commit APIs, window-filtered (since=2026-12-13T13:23:00Z, until=2026-12-13T17:45:00Z): https://github.com/ggml-org/llama.cpp/commits/master · https://github.com/vllm-project/vllm · https://github.com/sgl-project/sglang · https://github.com/NVIDIA/TensorRT-LLM

*Local inference:* no hardware-fit changes beyond the items above; #34581 targets MoE decode on CUDA (single-expert-per-token path, Qwen4-35B-A3B class on consumer cards), #57045 fixes FP8 KV-cache correctness for SGLang serving, #45554 documents Ascend/NPU deployment for DeepSeek-V4-Flash.

## Coverage notes

- **Verified count: 3 report units** (1 community/inference-engine item read in full — rustico; 1 merge-wave roundup; 1 quant-churn bundle) **+ 0 footnotes this fire**; 0 hardware items; 0 new base weights; 0 re-listed.
- **Ledger dedupe: ~25 candidate families suppressed** as already-reported / pre-window / out-of-scope — main ones: SMIC-TSMC interview re-coverage (08:23-fire judgment; event anchor ~Dec 12), Huawei 4096-bit HBM (Tom's 08:05 EST pre-window + ISSCC anchor), Baidu 6,144× B300 (footnoted Dec 12 — never again), GUNNIR MXM B70 (footnoted Dec 12 — never again), Core Ultra 9 4950K Geekbench (reported Dec 8), RDNA5 GFX13/Mesa (gaming-driver pattern), China 2D-memory startup (Dec 11 pre-window), AMD/NVIDIA GPU-share (gaming market), Swift-Qwen4 / Prism / ZAYA1.5 / uncensored-heretic clusters (bases reported Dec 1-12; in-window variants folded into the bundle above), AmphionLive (dataset trending; model repo Dec 5), ACE-Music (footnoted in 08:23 fire — never again; HoppouAI encoder derivative), CreeJee multilingual-fix (reported 08:23; Basalt variant folded), Word-1.0-WebGPU / AI-hacking-game / Cybercab / Sony SSD / 3D printer / drone swarm (out of scope), Nscale Monarch Compute Campus + policy/DC cluster (out of scope), Dynatron J23 (out of scope), Seagate sold-out (reported Dec 9-10), NVIDIA blog (latest Dec 10), Techmeme (nothing in-scope in-window), ktransformers v0.7.2 (Oct 15), prior daily merge waves.
- **Dead ends:** VideoCardz Cloudflare "Access block" (2-strike → dead); old.reddit r/LocalLLaMA 403 + www.reddit.com JSON blocked; TechPowerUp RSS known-404; Phoronix feed endpoints return HTML (2 attempts); The Register .atom empty + /datasheet 404; wccftech/CNX/TechSpot feeds empty; AMD + Intel newsroom RSS 404; llamafile repo 404; HF download counters lagging (~0 minutes after creation) — likes used as the traction signal instead.
- **Sweeps:** HF createdAt exhaustive (902 in-window repos, both boundaries reached); HN Algolia 222 in-window stories (8 keyword matches, all ≤5 points beyond rustico); GitHub commit APIs window-filtered across 7 repos; GitHub new-repo search (Dec 12-13) — no in-window launches of note (most relevant repos created Dec 12, pre-window); web_search local backend flaky (DDGS "No results found" on several queries, paid fallback on others).
- Audio disabled fleet-wide (--no-audio); email-only delivery.