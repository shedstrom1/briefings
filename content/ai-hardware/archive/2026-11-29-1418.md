# AI Hardware & Local Models Brief — MiniCPM5 MoE Lands in llama.cpp; LLaDA-Image Turbo FP8 Cuts 18.6 GiB

**Window: 2026-11-29 08:38 → 12:56 EST (previous fire 08:38 was the late 07:45 slot). New-items-only, deduped against the reported ledger.**

- llama.cpp merged native **MiniCPM5 MoE** GGUF support (12:38 EST), adding gated GQA, dense + routed/shared experts and DSpark draft support — the 15B-A2.5B MoE now runs locally in GGUF at Q4_K_M/Q8_0.
- SGLang merged one-GPU serving of **LLaDA-Image Turbo FP8** (11:48 EST): peak device memory drops 51,793 → 32,751 MiB (−18.6 GiB) with near-identical GenEval/OCR scores on one H200.
- llama.cpp landed a **WebGPU flash-attention prefill speedup** (11:46 EST), and vLLM added **MoRIIO DCP for PD-disaggregated decode** on AMD ROCm (09:02 EST).
- Community spins: imatrix GGUFs of **Eternity-AI-4B** and **Luth-2-0.8B-abliterated**, an uncensored **DSv4.1-Flash GSQ-RCO** ablation, and a from-scratch MIT tiny model, **Loom-Tapestry-4.5**.
- **No new AI silicon, driver or price disclosure** first-published in this window — stated plainly below, not padded.

## AI hardware and silicon

No new GPU/NPU/accelerator, HBM, driver-branch, interconnect or price/availability disclosure was first published inside this window. The across-outlet sweep (Tom's Hardware, VideoCardz, TechPowerUp, ServeTheHome, The Register, SemiAnalysis, vendor newsrooms) surfaced only gaming-side or earlier-week items. This is a Sunday lull, not a coverage gap.

## Inference software and benchmarks

**llama.cpp adds native MiniCPM5 MoE support (GGUF + DSpark)** — Event date: 2026-11-29 12:38 EST (PR #32644 merged 17:38:42 UTC).
Eight commits landed full GGUF inference for the MiniCPM5 MoE architecture: gated GQA, the leading dense FFN layer, routed and shared experts, and per-layer inputs that let the model use the existing DSpark speculative-decoding path. HF-to-GGUF conversion is included. Validation on one H800 80GB passed ordinary and DSpark generation at BF16, Q8_0 and Q4_K_M (the latter a mixed-precision file with Q6_K/F32 tensors); DSpark draft tokens were produced and accepted at every tested precision, plus chat, tokenizer and Chinese/code regressions. Note: vLLM's native MiniCPM5 support was reported in the prior fire; this is the llama.cpp stack gaining the same capability.
- Why it matters: a 15B-total / 2.5B-active MoE with a draft head is exactly the local-agent shape, and landing it in stock llama.cpp (not a fork) means CPU/Metal/CUDA/Vulkan users get it immediately.
- Local inference: model is **MiniCPM5-15B-A2.5B**; validated at Q4_K_M and Q8_0 on a single **80GB H800**. At 4-bit the weights are roughly 9–11 GB — comfortably inside 16GB cards (incl. RTX 5060 Ti 16GB) and Apple Silicon, with DSpark speculative decoding available.
- Source: "models: add MiniCPM5 MoE support (#32644)", llama.cpp GitHub PR, merged 2026-11-29 17:38 UTC — https://github.com/ggml-org/llama.cpp/pull/32644

**SGLang serves LLaDA-Image Turbo FP8 on one GPU, cutting ~18.6 GiB** — Event date: 2026-11-29 11:48 EST (PR #43654 merged 16:48:58 UTC).
SGLang now loads inclusionAI's pre-quantized `inclusionAI/LLaDA-Image-Turbo-FP8` from its own quantization metadata: 128×128-block FP8 DiT weights with dynamic activation scales, with the text encoder quantizing only routed experts (attention, shared experts and dense MLPs stay BF16). On one H200 at 1024×1024, median T2I latency falls 0.5791 → 0.4900 s and edit 1.4271 → 1.1925 s, while peak device memory drops 51,793 → 32,751 MiB. GenEval is 0.8250 → 0.8175 and CVTG-2K OCR 0.8236 → 0.8225 (essentially flat); the FP8 Base checkpoint is deliberately refused because its published weights lose ~0.03 word accuracy even dequantized. Caveat: FP8 DeepGEMM kernel warm-up takes ~10–13 min on an empty cache.
- Why it matters: a diffusion image pipeline that fits in ~33 GiB instead of ~52 GiB moves from 80GB-datacenter territory onto 40–48GB cards, with measured quality parity.
- Local inference: **~32.7 GiB peak** on 1×H200 — fits a 40GB/48GB card (A6000/L40S/RTX 6000 class); not a 16GB card, and explicit transformer offload is refused.
- Source: "[Feat] diffusion: Serve the LLaDA-Image Turbo FP8 checkpoint on one GPU (#43654)", SGLang GitHub PR, merged 2026-11-29 16:48 UTC — https://github.com/sgl-project/sglang/pull/43654

**llama.cpp WebGPU flash-attention prefill speedup** — Event date: 2026-11-29 11:46 EST (PR #33192 merged 16:46:09 UTC).
A WebGPU change accelerates prefill for flash attention, following the in-window weight-scale epilogue work reported at the previous fire (PR #33266). It extends the browser/GPU-offload path where prompt processing has lagged native CUDA/Metal.
- Why it matters: WebGPU is the route to running these models in-browser and on non-NVIDIA GPUs; prefill is the bottleneck for long-context and agentic prompts.
- Local inference: targets the **WebGPU backend** (browser or any Vulkan/DX12/Metal GPU); no fixed VRAM class, benefits long-prompt workloads on consumer GPUs.
- Source: "webgpu: speed up prefill for flash_attn (#33192)", llama.cpp GitHub commit, 2026-11-29 16:46 UTC — https://github.com/ggml-org/llama.cpp/commit/33192

**vLLM adds MoRIIO DCP for PD-disaggregated decode on AMD ROCm** — Event date: 2026-11-29 09:02 EST (PR #64722 merged 14:02:37 UTC).
vLLM gained decode-context-parallel (DCP) support for the decode instance in prefill/decode-disaggregated serving using MoRI WRITE mode, on the ROCm/MoRIIO path. It lets the decode side of a disaggregated deployment context-parallelize KV across AMD GPUs.
- Why it matters: PD disaggregation is the standard way to scale long-context decode; this closes a ROCm-specific gap so MI300/MI355-class pools can use the same topology as NVIDIA.
- Local inference: datacenter/multi-GPU **AMD MI300/MI355-class** path, not a single-consumer-GPU feature; relevant to ROCm homelabs with multiple cards.
- Source: "[ROCm][MoRIIO] Support DCP for decode instance in PD disaggregated serving with MoRI WRITE mode (#64722)", vLLM GitHub commit, 2026-11-29 14:02 UTC — https://github.com/vllm-project/vllm/pull/64722

**Also noted (in-window merges):** SGLang rust-server gained Qwen3-VL video on `/generate` and chat (PR #51156, 12:22 EST) plus a Python multimodal-processor fallback (#51622, 12:52 EST); an AMD MiniMax-H3 VAE tile-assembly kernel (#52177, 11:58 EST); diffusion fixes for Z-Image Ulysses layout (#49879, 11:34 EST), pi05 last-layer output skip (#53795, 11:51 EST), pi05 camera layout (#53792, 11:52 EST) and capping Apple Silicon memory reporting at the Metal working set (#29949, 11:55 EST); camera-conditioned HY-Nomas replay from breakable CUDA graphs (#53629, 09:37 EST). TensorRT-LLM widened the NVFP4 MoE input-permute copy (#22602, 11:38 EST). All merged 13:38–17:56 UTC; each is a targeted kernel/serving fix rather than a new model or hardware capability.

## Model releases

No new open-weight base model was first published inside this window. The in-window model-family activity is community fine-tunes, abliterations and quantizations, below.

## Community spins and quantizations

**Eternity-AI-4B i1 imatrix GGUF (mradermacher)** — Event date: 2026-11-29 10:55 EST (HF createdAt 15:55:09 UTC).
An imatrix-quantized GGUF of `Muthu88/Eternity-AI-4B`, a Qwen3.5-4B-based agentic/long-context/tool-calling model with bilingual English–Tamil support, uncensored, Apache-2.0. Part of a pair with the 9B sibling uploaded earlier in the morning.
- Why it matters: small on-device agent models with tool calling and non-English coverage are the sweet spot for 16GB-class local hardware.
- Local inference: **4B class** — a few GB at Q4/IQ quant, runs on 8GB+ GPUs or Apple Silicon.
- Source: mradermacher/Eternity-AI-4B-i1-GGUF, Hugging Face, created 2026-11-29 15:55 UTC — https://huggingface.co/mradermacher/Eternity-AI-4B-i1-GGUF

**DSv4.1-Flash-1017 Uncensored GSQ-RCO GGUF (slklhf)** — Event date: 2026-11-29 09:52 EST (HF createdAt 14:52:26 UTC).
A refusal-direction ablation (abliteration) of the ISTA-DASLab `DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF` quant, tagged for Strata expert-streaming, MIT-licensed. Follows the ongoing GSQ-RCO community quant line.
- Why it matters: continues the community's half-expert-pruned, low-bpw DSv4.1-Flash work aimed at running a ~748B MoE off consumer VRAM + host RAM.
- Local inference: **~748B MoE at ~2-bit GSQ-RCO** — requiresexpert offload (Strata/ik_llama.cpp), tens of GB system RAM plus a GPU, not a single-card load.
- Source: slklhf/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF, Hugging Face, created 2026-11-29 14:52 UTC — https://huggingface.co/slklhf/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF

**Luth-2-0.8B-abliterated i1 GGUF and Loom-Tapestry-4.5** — Event dates: 2026-11-29 10:31 EST and 12:49 EST.
`Luth-2-0.8B-abliterated-i1-GGUF` (mradermacher) is a French/edge imatrix quant of a Qwen-based 0.8B trained on post-training SFT+RL data (Apache-2.0). `textilelabs/Loom-Tapestry-4.5` is a from-scratch MIT tiny model in the Loom-Crucible family, trained with Muon, shipped with GGUF and an agent/tool-use harness for on-device use.
- Why it matters: sub-1B and tiny from-scratch models keep expanding what runs fully offline on phones, Raspberry Pi and browsers.
- Local inference: **0.8B–4B class**, sub-1 GB to a few GB — phones, Pi, browsers, 4–8GB cards.
- Source: https://huggingface.co/mradermacher/Luth-2-0.8B-abliterated-i1-GGUF (created 15:31 UTC) and https://huggingface.co/textilelabs/Loom-Tapestry-4.5 (created 17:49 UTC) — Hugging Face.

**Also noted (in-window HF uploads):** mradermacher/Inkling-2-Mini-Cyber-GGUF (abliterated Inkling2 MoE, 12:49 EST); mithulaartigala/Qwen3.5-9b-pro-GGUF (09:53 EST); Ozeg/Quill-Qwen3-Game-AI-0.6B-v0.1.1 (09:55 EST); samkslin/granite-4.0-1b-soc-finetuned (12:35 EST); pranil00/ONIX-Phi-3-mini-4k-instruct-GGUF (12:32 EST) and ONIX-granite-20b-code-instruct-8k-GGUF (09:56 EST); Rayyer220/hedgeschool-dates (12:47 EST).

## Just missed the window

- **Veltra**, a custom C++20 CPU MoE inference engine (hand-written AVX2/AVX-512/NEON kernels, spec-decode, OpenAI-compatible server) hit Show HN at 11:34 EST, inside the window, but the repo was created 2026-11-27 14:36 UTC and its benchmarks are dated 27 November — the disclosure predates this window. Its Zen-2 Ryzen 9 3900 numbers (Qwen3-30B-A3B: +15–45% decode, +47–64% prefill vs llama.cpp, 9.7 GiB vs 13.6 GiB peak RAM) are reported by the author and the measured `.vlt` model file is not published. Footnoted once, never again. https://github.com/MrRetslav/veltra-public

## Coverage notes

- **Verified in-window items: 14** — 4 lead merge events (llama.cpp ×2, SGLang, vLLM) + 8 "also noted" in-window merges + 4 community-spin items counted within the spins section (2 lead + 2 paired; the extra quant ladder is listed but not separately counted). Zero new silicon items; zero new base-model releases.
- **Ledger dedupe: 12 candidates suppressed as already reported**, all from the 08:38 fire which had already swept the overnight wave (llama.cpp #33266 weight-scale epilogue, #33275 gemma4 label; vLLM #65958 K3.1-Pro recipe, #69127 MiniCPM5 native; TRT-LLM #22660, #19848; SGLang #52400, #53713/#53645; bartowski GameDojo-4B, Ateron GemClone; mradermacher S5-nano-heretic). 5 more suppressed as out-of-window re-surfacing or out-of-scope (Sophon-Realtime-4B Show HN — 4B model dates to 11-16; bare-metal llm.asm OS and 24KB-OS story — already footnoted 11-28; Gigabyte GCC/RGB gaming-performance story — no AI angle; The Register network-gear lead times — article dated 11-27).
- **Lane status:** r/LocalLLaMA dead this run (anonymous `.rss` 404 + 429 throttle — logged, not chased per the skill); Hugging Face `/trending` fetch failed, substituted with the timestamped HF models API (GGUF/author sorts). GitHub commit streams, HN Algolia rivers and multi-angle web search were live.
- Counting unit = distinct underlying event; syndicated copies and same-event PRs collapsed. No padding with stale or adjacent-day material.
