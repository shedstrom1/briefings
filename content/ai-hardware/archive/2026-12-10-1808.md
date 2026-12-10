# AI Hardware & Local Models Brief — December 10, 2026 (17:45 EST fire)

**Window:** 2026-12-10 13:03 → 17:45 EST (previous fire → this fire). New items only; deduped against the ever-reported ledger.

**TL;DR**
- InterpreticAI's GALA-6 re-implementation of Inkling-2-Mini claims a 6.55x KV-cache compression (18 → 2.75 KiB/token) and a 1,048,576-token context with image input on a single RTX 3090 — W4A16 GPTQ and NVFP4 tiers, Apache-2.0, author-reported.
- Quiet hardware window: no new silicon, GPU, or device announcements landed inside the window; Tom's/STH in-window items were out-of-scope or already reported.
- The afternoon belonged to the inference stacks: vLLM merged the MI355X Kimi-K3.1 disaggregated-inference stack, SGLang added an NVLink vocab-parallel LM head and an SM100 tcgen05 ReplaySSM verify kernel, llama.cpp landed Hexagon IQ4_XS and macOS moe-cache direct I/O.
- HF afternoon quant wave: 690 new public repos in-window (full-coverage sweep), led by Ideogram-4.6 mflux tiers, Looped-Qwen4 GGUF/MLX tiers, a 91GB GLM-5.3-Flash EXL3 build, and a fresh Nanbeige4.3-3B uncensored/MLX cluster.

## AI hardware and silicon

No verified in-window items. The 13:03→17:45 EST slot (US Wednesday afternoon) carried no new GPU, accelerator, memory, or device announcements: Tom's Hardware's only in-window posts were out-of-scope (Cloudflare DNS resolver, a hacking story), ServeTheHome had nothing newer than Dec 9, and VideoCardz's feed remained captcha-blocked. The window's hardware-adjacent news (HP Zen 6 mobile timeline, Rapidus/Nvidia digital twin, memory-fulfillment figures) was already reported by earlier fires today.

## Model releases

No new base weights in-window. Qwen4-35B-A3B, Amazon Ergo, Inkling-2-Mini, Ideogram-4.6-dev, Nanbeige4.3-3B, MedGemma-2 and Cohere Transcribe 2.0 all remain as previously reported — their in-window activity is quant and spin tiers, below.

## Community spins and quantizations

**GALA-6: a 6.55x KV-cache-compressed Inkling-2-Mini claiming 1M-token context on one RTX 3090** — event date 2026-12-10 (repos created 17:05–17:07 EST)

INTERPRETIC AI released GALA-6, a re-implementation and re-release of Thinking Machines' Inkling-2-Mini that claims to cut the full-attention KV cache from 18 KiB to 2.75 KiB per token (6.55x). The W4A16 GPTQ build (group size 128) stores routed experts as INT4 for 24 GB GPUs and, per the model card, serves a 1,048,576-token context with image input and the DSpark draft model on a single RTX 3090; a companion NVFP4 tier targets 50-series/Spark-class hardware. Apache-2.0.

Why it matters: KV cache — not weights — is what caps context on consumer cards. A 6.55x compression that holds accuracy would put million-token sessions, with vision, on used 24 GB hardware. The 1M-context-on-a-3090 claim is author-reported and unreplicated; treat it as a strong lead, not a verified result.

Local inference: W4A16 GPTQ tier = 24 GB class (RTX 3090/4090; demoed on a 3090); NVFP4 tier = RTX 50-series / DGX Spark class.

Source: InterpreticAI/GALA-6-W4A16-GPTQ model card, created 2026-12-10T22:07:06Z — https://huggingface.co/InterpreticAI/GALA-6-W4A16-GPTQ ; InterpreticAI/GALA-6-NVFP4, created 2026-12-10T22:05:51Z — https://huggingface.co/InterpreticAI/GALA-6-NVFP4

**HF afternoon quant wave: 690 new public repos, Qwen4/Inkling/Nanbeige tiers lead** — event date 2026-12-10 (13:03–17:45 EST window; full-coverage sweep)

The full HF sweep (limit=1000; 690 repos created in-window, GGUF-tagged search fully covers the window with 70 repos) shows the spin machinery running hot. OsaurusAI shipped mflux 4/6/8-bit MLX tiers of Ideogram-4.6-dev (update on the Dec 9 launch); jayyun98 posted GGUF/FP8/BF16/MLX-8bit tiers of the Looped-Qwen4-35B-A3B recurrent-depth adapter — a 24.4 MB zero-LoRA between-pass recurrence bridge that is bit-identical to stock at T=1, now at 481 likes and trending, with the GGUF built on the Synchopate MaxQ base for llama.cpp/modchip use; tekosML posted a 91 GB EXL3 tier of GLM-5.3-Flash (MIT); zviratko posted an abliterated oQ6h-MTP MLX trellis quant of Qwen4-35B-A3B; degenmeowster posted a Qwen3.8-Flash-Next NVFP4 GGUF; OceanZ posted DFly2-KV variants of Qwen4 and Inkling-2-Mini; hyukudan posted Strix rotation-LUT tiers for Qwen4 and Inkling-2-Mini; master-is-six and Xylolabs posted a fresh Nanbeige4.3-3B RP-Uncensored GGUF plus MLX 4/6/8-bit cluster. Mradermacher's ladder covered IteraCoder-Adaptive 0.8B/2B/4B, PromptMate, Gemma-4-31B-JP-VanillaChan-v3, a Nemotron agent-context reranker GGUF (base repo gated), medgemma-1.5-4b abliterated, Tamil/Tanglish retrieval embeddings (thedal-v1), and Nejtron-50M/100M base models. Also in-window: agibeliver's GigaChat4-37B abliterated GGUF, luvette's ZAYA1.5-8B-Diffusion abliterated GGUF (base Dec 9), coffeecatai's Cohere Transcribe 2.0-nano GGUF, and BH-Language-AI's Bosnian Qwen3.5-9B decision-model merge.

Why it matters: the community is saturating the reported base models with hardware-specific tiers (Strix rotation-LUTs, MaxQ/modchip GGUFs, mflux MLX image tiers) within hours of launch — the quant ecosystem, not the labs, is where consumer-hardware fit is decided.

Local inference: tiers span 8GB-class laptop GPUs (Nanbeige/Nejtron small models), 24 GB cards (Qwen4/Inkling quants), 91 GB EXL3 (GLM-5.3-Flash, 5090/multi-GPU class), and Apple Silicon MLX tiers throughout.

Source: HF API createdAt sweep, 2026-12-10T18:03–22:49Z, limit=1000 (690 in-window; GGUF search full-window coverage) — https://huggingface.co/models?sort=createdAt ; representative repos: https://huggingface.co/OsaurusAI/Ideogram-4.6-dev-mflux-8bit , https://huggingface.co/jayyun98/Looped-Qwen4-35B-A3B-GGUF , https://huggingface.co/tekosML/GLM-5.3-Flash-EXL3-91GB , https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B

## Inference software and benchmarks

**Merge wave: vLLM's MI355X Kimi-K3.1 disaggregated stack, SGLang's NVLink LM head + SM100 verify kernel, llama.cpp's Hexagon IQ4_XS + macOS moe-cache direct I/O** — event date 2026-12-10 (merges 13:03–17:45 EST)

GitHub merge search for the window returned 14 vLLM PRs, 14 SGLang PRs and 7 llama.cpp commits. vLLM's headline merge is #71055, integrating the MI355X disaggregated-inference stack for Kimi-K3.1 (merged 17:41 EST), alongside #72928 running Ergo's MXFP4×BlockFP8 experts with Humming on Hopper, #73171 adding Strix Halo and R9700 attention-kernel CI lanes, #68199 allowing Mamba/SSM hybrids under pipeline-parallel pull mode, and #72685 reading prompt embeddings from pinned host memory via UVA. SGLang landed #55025 an NVLink subgroup vocab-parallel LM head, #55046 an SM100 tcgen05 kernel for ReplaySSM verification, #55730 a versioned control-plane wire format over NIXL, #52590 ERNIE-5.5 FlashIndexer head selection with a HALOps prefill top-k, and #56547 64-bit-offset sparse-MLA KV rows on gfx950. llama.cpp added Hexagon IQ4_XS support (#34280), moe-cache direct I/O on macOS (#34226), vectorized Hexagon f32 dequant scale loads (#34257), and server-mode enforcement of --models-max/--models-memory-margin (#34328). No new release tags in-window from Ollama (v0.40.22-rc1, Dec 5), TensorRT-LLM (v1.4.0rc6, Dec 9) or ComfyUI (v0.48.0, Dec 9) — all previously reported.

Why it matters: steady consolidation of the disaggregated prefill/decode and expert-offload paths that make big-MoE serving viable on AMD MI355X, Strix Halo and consumer multi-GPU rigs — the same machinery local users ride through llama.cpp's moe-cache and Hexagon quant lanes.

Local inference: llama.cpp's macOS moe-cache direct I/O (#34226) lets Apple Silicon unified-memory rigs stream MoE experts from disk without reload penalty; Hexagon IQ4_XS (#34280) targets Snapdragon X-class NPUs.

Source: GitHub merged-PR search + commits API, window 2026-12-10T18:03–22:45Z — https://github.com/vllm-project/vllm/pull/71055 , https://github.com/sgl-project/sglang/pull/55025 , https://github.com/ggml-org/llama.cpp/pull/34280

## Also noted

- **EmperoAI/mesa-p1** (created 17:22 EST): decision-model feature-extraction build on Yandex's AliceAI-Foundation-80B-A3B-Base, 2 likes, non-standard license — early and unverified. https://huggingface.co/EmperoAI/mesa-p1
- **glossia/Rambley-Exp-10m-OWT-Ascend** (created 17:10 EST): 10M-parameter SLM tagged for Huawei Ascend 910C, CC-BY-SA-4.0 — a rare non-NVIDIA local-inference upload. https://huggingface.co/glossia/Rambley-Exp-10m-OWT-Ascend

## Coverage notes

- 4 verified report units (1 community-spin lead read in full, 1 quant-wave roundup, 1 inference-software roundup, 1 also-noted bundle); 0 hardware/silicon items, 0 new base weights, 0 footnotes.
- Ledger dedupe: ~20 candidates suppressed as already-reported or part of reported lines (Qwen4-35B-A3B base + ablit/uncensored/Strata/Basalt/GSQ-RCO/MaxQ cluster updates, Ergo, Inkling-2-Mini base + heretic cluster, Ideogram-4.6-dev base + day-0 quants, Nanbeige4.3-3B base + first quants, MedGemma-2, Cohere Transcribe 2.0 base, ZAYA1.5 base, Kvark-Sparkle 2.1 line, Ollama v0.40.22-rc1, TRT-LLM v1.4.0rc6, ComfyUI v0.48.0, llama.cpp b13141–b13145, prior engine waves). Out of scope: the NVIDIA governance cluster (Huang testimony, smuggling/export-fines coverage, the FT chip-rental story). Out of window: HP Zen 6 mobile, Rapidus/Nvidia twin, Dell XPS 16 RTX Spark, memory-fulfillment item, Olmo/TPU (all covered by earlier fires today).
- Indexes: HF createdAt sweep FULL window coverage (690 in-window repos; GGUF search 70/70 in-window); GitHub merged-PR search + commits API exact; Tom's RSS in-window items reviewed (out-of-scope only); ServeTheHome feed nothing newer than Dec 9; VideoCardz captcha-blocked; r/LocalLLaMA dead (403); HN river thin (no in-window local-AI stories); Techmeme all NVIDIA governance; web_search ~30% fail.
- GALA-6 claims are author-reported (model card), unreplicated.
