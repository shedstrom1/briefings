# AI Hardware & Local Models Brief — December 2, 2026 (12:45 ET)

**Window:** 2026-12-02 09:11 EST → 2026-12-02 13:02 EST (previous fire → now). New items only; events first disclosed before 09:11 are excluded.

**TL;DR**
- llama.cpp's Intel OpenVINO backend got a major refresh: MoE execution on Intel NPU, Qwen3.5/Gemma4 image inputs, and a big Arc B390 prefill jump — a genuine "what runs where" change for Intel silicon.
- Two first-party llama.cpp GGUF conversions landed: Flint v1.1 (39.8B coding MoE, 2.5B active) and Amazon Ergo (1.1T) — the local-model availability layer, not new base releases.
- Community quant wave: PrismGuard-35B-A3B (prompt-injection firewall), FineEnvs DesignWorld-35B-RL (GUI agent), and Gemma-4-26B-A4B QAT specialist-cartridge adapters.
- vLLM, SGLang and TensorRT-LLM each shipped in-window batches centred on AMD ROCm sparse-indexer paths and speculative decoding.
- Hardware: a 2×Radeon AI PRO R9700 workstation (64GB VRAM, $11,200) and HPE's CXL plan to reuse DDR4 in DDR5 servers. Zero new base-weight flagships or new silicon in-window.

## AI hardware and silicon

**Mouse Computer DAIV FM-A9A70 ships with dual Radeon AI PRO R9700 — 64GB VRAM for ~$11,200**
Event date: 2026-12-02 (VideoCardz write-up 11:31 ET / 16:31 GMT; on sale in Japan since Dec 1).
Japanese OEM Mouse Computer launched a local-AI workstation pairing a Ryzen 9 9950X3D2 (16 Zen 5 cores, 192MB L3, 5.6GHz) with two Radeon AI PRO R9700 cards, each 32GB GDDR6 on Navi 48, for 64GB combined VRAM. Both cards run at PCIe x8 and operate independently — the software must handle multi-GPU itself; there is no bridge. Base config is 64GB DDR5-5600 (board supports 256GB), 2TB PCIe 4.0 SSD, 1200W Platinum PSU, 10GbE + 5GbE, Wi-Fi 7, dual USB4 40Gbps. Price ¥1,799,800 (~$11,200); single-GPU version ~$7,650, a 46% premium for the second card. No US/EU availability confirmed.
**Why it matters:** A prebuilt, off-the-shelf dual-32GB-VRAM box at a fixed price is a useful reference point for anyone sizing local inference — it undercuts bespoke multi-GPU builds while showing the software-stack tax of unbridged x8 cards.
**Local inference:** 64GB VRAM class; targets local inference, model dev and image generation. Multi-GPU awareness required.
Source: VideoCardz — "Mouse Computer launches Ryzen 9 9950X3D2 workstation with dual Radeon AI PRO R9700 GPUs", 2026-12-02 16:31 GMT — https://videocardz.com/newz/mouse-computer-launches-ryzen-9-9950x3d2-workstation-with-dual-radeon-ai-pro-r9700-gpus

**HPE to add CXL cards that let DDR5 servers reuse DDR4 memory**
Event date: 2026-12-02 (The Register 10:33 ET / 15:33 UTC).
HPE said it will ship CXL expansion cards next July that let DDR5-based servers address DDR4 modules, alongside a refurbished-hardware program and new financing offers. The move targets memory capacity growth without a full DDR5 module replacement.
**Why it matters:** Memory capacity — not just compute — is the binding constraint for large local/self-hosted models; a CXL tier that reuses cheaper DDR4 changes the $/GB curve for capacity-bound inference.
**Local inference:** Server-side capacity tier; indirect benefit to memory-bound self-hosted workloads.
Source: The Register — "HPE breathes new life into DDR4 memory in servers built for DDR5", 2026-12-02 15:33 UTC — https://www.theregister.com/headlines.atom

## Model releases

**Flint v1.1 first-party GGUF lands in llama.cpp (base weights predate window)**
Event date: 2026-12-02 (ggml-org/Flint-v1.1-GGUF created 12:50 ET / 17:50 UTC; base RecursiveSI/flint-v1.1 created 23:30 ET Dec 1, outside window).
The ggml-org account published the official GGUF conversion of Recursive's Flint v1.1 — a 39.8B-total / ~2.5B-active coding MoE (49 layers, 256 routed experts with 6 active, 262K context, Apache-2.0) in BF16, Q8_0 and Q4_K_M. Q4_K_M keeps embeddings/attention/shared expert at Q8_0. The model card reports Terminal-Bench 2.1 64.5%, SWE-bench Pro v2 91.5%, SWE-bench Verified 76.6%, with 4-bit NVFP4 costing only 1.2 points of solve rate versus 3.4 for the original Flint. This is the conversion layer, not a new base release; the base weights went live Dec 1.
**Why it matters:** Day-one first-party GGUFs are what turn an open-weight release into something that actually runs in llama.cpp; the improved 4-bit robustness matters directly for consumer VRAM.
**Local inference:** ~40B MoE at Q4_K_M fits a 24–32GB card or a 16GB card with offload; 262K context is a KV-cache consideration.
Source: Hugging Face — ggml-org/Flint-v1.1-GGUF, created 2026-12-02 17:50 UTC — https://huggingface.co/ggml-org/Flint-v1.1-GGUF ; base card https://huggingface.co/RecursiveSI/flint-v1.1

**Update on previously reported: Amazon Ergo gets an official llama.cpp GGUF**
Event date: 2026-12-02 (ggml-org/Ergo-GGUF created 11:12 ET / 16:12 UTC).
Following Dec 1's open-weights launch of Amazon's 1.1T-parameter agentic model (reported in an earlier edition), the ggml-org account published a first-party GGUF of Ergo-bf16. That is the local-runtime on-ramp for the model, enabling quantized tiers through llama.cpp rather than vLLM/SGLang only. No benchmark or size table shipped with the conversion.
**Why it matters:** It changes the deployment surface for a 1.1T open model — but the underlying weights are still enormous, so this is a portability milestone, not a 16GB-card story.
**Local inference:** Multi-GPU/datacenter class even quantized; not a single-consumer-GPU fit.
Source: Hugging Face — ggml-org/Ergo-GGUF, created 2026-12-02 16:12 UTC — https://huggingface.co/ggml-org/Ergo-GGUF

## Community spins and quantizations

**PrismGuard-35B-A3B GGUF — a prompt-injection firewall you can run locally**
Event date: 2026-12-02 (created 12:48 ET / 17:48 UTC).
Flintglass published verified llama.cpp/Ollama GGUFs of PrismGuard-35B-A3B, a Qwen3.6-35B-A3B fine-tune built as an agent and prompt-injection security firewall (0.8787 six-benchmark composite, 0.9032 long-context 8K, 0.8235 Deepset, 100% valid JSON). Q4_K_M is ~21GB (24GB GPU or 32GB Apple Silicon); Q6_K ~28GB.
**Why it matters:** Decision/guardrail models are the cheapest local-AI win right now — small enough for a single 24GB card, useful as a safety layer in front of a larger agent.
**Local inference:** 24GB GPU / 32GB unified-memory class.
Source: Hugging Face — flintglass/PrismGuard-35B-A3B-GGUF, created 2026-12-02 17:48 UTC — https://huggingface.co/flintglass/PrismGuard-35B-A3B-GGUF

**FineEnvs DesignWorld-35B-RL GGUF — GUI/design agent quant**
Event date: 2026-12-02 (bartowski/FineEnvs_DesignWorld-35B-RL-GGUF created 09:21 ET / 14:21 UTC).
Bartowski uploaded an imatrix GGUF ladder of DesignWorld-35B-RL, a reinforcement-learning-tuned computer-use/graphic-design agent for image-text-to-text work (Apache-2.0, Qwen3.6-35B-A3B lineage).
**Why it matters:** Computer-use agents keep landing in the 30–40B MoE sweet spot that fits mainstream GPUs; an imatrix quant makes that tier directly testable.
**Local inference:** ~35B MoE, roughly 20–24GB at 4-bit — 24GB-card or 32GB Apple Silicon class.
Source: Hugging Face — bartowski/FineEnvs_DesignWorld-35B-RL-GGUF, created 2026-12-02 14:21 UTC — https://huggingface.co/bartowski/FineEnvs_DesignWorld-35B-RL-GGUF

**Gemma-4-26B-A4B QAT "specialist cartridges" — swap-in LoRA adapters on a quantized base**
Event date: 2026-12-02 (created 12:35 ET / 17:35 UTC).
ZwannFrederick published a set of specialist LoRA adapters built on Google's Gemma-4-26B-A4B-it QAT Q4_0 GGUF, with adaptive compute, dynamic top-k and multi-LoRA support for tool calling and GUI grounding in English and Turkish.
**Why it matters:** Stacking task adapters on a single QAT base is a practical way to get multiple behaviours from one 26B MoE without reloading weights.
**Local inference:** 26B-A4B MoE Q4_0 base; mid-range 16–24GB class.
Source: Hugging Face — ZwannFrederick/Gemma-4-26B-A4B-QAT-Specialist-Cartridges-v1, created 2026-12-02 17:35 UTC — https://huggingface.co/ZwannFrederick/Gemma-4-26B-A4B-QAT-Specialist-Cartridges-v1

**Also noted:** a thin secondary quant tranche — jiminaa's Nemotron-3.5-Lightning-30B-A3B-PII-GGUF (12:45 ET), beezu's Glistening-Gem-31B-v2.2 MLX 6-bit (12:45 ET), and jpivarski's Llama-3.2-3B MLC q4f16/q4f32 WebGPU builds (12:52–12:58 ET).

## Inference software and benchmarks

**llama.cpp OpenVINO refresh puts MoE on Intel NPU and adds Qwen3.5/Gemma4 vision**
Event date: 2026-12-02 (PR #33505 merged 10:54 ET / 15:54 UTC).
The largest in-window llama.cpp change updates the OpenVINO backend to OV 2026.5. Highlights: NPUW MoE support for Qwen3.6-35B-A3B on Intel NPU (host-routed mode, only routed experts run per token); Qwen3.5 and Gemma4 image inputs with runtime spatial shapes; folded per-expert MoE weight scales and fused Q4_0 experts for Gemma4 26B-A4B; in-place 4-D KV cache by default. The card reports Gemma-4-26B-A4B QAT Q4_0 on an Arc B390, 8K prompt: prefill 65 → 1,179 tok/s, decode 21.4 tok/s. Twenty-one vision/recurrent checks passed on CPU and GPU.
**Why it matters:** This is the clearest in-window hardware-fit change — Intel NPU MoE offload plus a ~18× prefill improvement on Arc B390 makes Intel client silicon a more credible local-inference target.
**Local inference:** Intel NPU (Qwen3.6-35B-A3B MoE) and Arc B390 (Gemma4 26B QAT Q4_0) class; CPU/GPU unified-memory paths validated.
Source: llama.cpp PR #33505 — https://github.com/ggml-org/llama.cpp/commit/18264f8ee545896fbca793f5ddeb48b4e53d5d4b — merged 2026-12-02 15:54 UTC

**llama.cpp Vulkan Flash Attention gains KV-row support**
Event date: 2026-12-02 (PR #33172 merged 10:19 ET / 15:19 UTC).
The Vulkan backend now supports KV rows in Flash Attention, with RDNA4 prefill fixes, Xe FA shaders, zeroed softmax weights for inactive columns, and a separate shader instance for cm2 KV rows to avoid an NVIDIA slowdown. ggml now requires contiguous, 16-byte-aligned q tensors for flash_attn_ext.
**Why it matters:** Vulkan is the cross-vendor path (AMD/Intel) — KV-row FA broadens long-context attention to those GPUs without a CUDA-only kernel.
**Local inference:** AMD RDNA3/4 and Intel Xe via Vulkan; benefits long-context prefill.
Source: llama.cpp PR #33172 — https://github.com/ggml-org/llama.cpp/commit/c17655bcec2c6449a66f945aa88243a1e8cee0d3 — merged 2026-12-02 15:19 UTC

**vLLM: ROCm speculative-decode and sparse-indexer batch**
Event date: 2026-12-02 (commits 10:49–12:29 ET / 15:49–17:29 UTC).
In-window merges include an AMD MTP drafter `get_top_tokens` for GLM-5.2 / DeepSeek-V3.2 (#67704), `aiter.mqa_logits` for sparse-indexer prefill on gfx950 (#60294), Muse Spark online-quantized experts on TRT-LLM MoE under MegaMoE (#71226), an Elastic-EP `defer_finalize` fix (#71302), and a Transformers-backend fix for modules without `layer_idx` (#71323).
**Why it matters:** Most of this batch is AMD-side — speculative decode and sparse indexing are exactly the paths that close the gap with NVIDIA on MI300/MI350-class hardware.
**Local inference:** Datacenter/ROCm-first; benefits MI-series and, downstream, AMD consumer GPUs via shared kernels.
Source: vLLM commit feed, 2026-12-02 — https://github.com/vllm-project/vllm/commits?since=2026-12-02T14:11:00Z

**SGLang: scheduler latency and diffusion-serving fixes**
Event date: 2026-12-02 (commits 11:01–12:57 ET / 16:01–17:57 UTC).
Merges include sending the last decode output before prefix-cache insertion to cut scheduler latency (#50051), running a model's layer stack in one cache-free prefill (#53168), diffusers-format FLUX.3 LoRA loading (#52162), MAGI diffusion serving without guidance (#54461), pi05 dtype validation (#52942), and restoring the tokenizer normalizer after a v5 rebuild (#53496).
**Why it matters:** Small scheduler and graph changes like these are where tail latency and throughput gains accumulate; the diffusion items extend the same server to image/video pipelines.
**Local inference:** Server-class; FLUX.3 LoRA path is relevant to single-GPU image workflows.
Source: SGLang commit feed, 2026-12-02 — https://github.com/sgl-project/sglang/commits?since=2026-12-02T14:11:00Z

**TensorRT-LLM / Ollama / ComfyUI — in-window maintenance**
Event date: 2026-12-02 (10:16–12:59 ET / 15:16–17:59 UTC).
TensorRT-LLM added canonical `<|media_pad|>` handling for tokenized Kimi K3/K3.1 prompts (#23084) and a DeepSeek-R1 Modeling V2 checkpoint-key fix (#22797). Ollama made OpenAI-compatible completion response IDs unique (#20077). ComfyUI moved Pruna and Runway partner nodes to Comfy Router (#18091).
**Why it matters:** Mostly robustness work, but the K3 image-placeholder fix removes a real failure mode in multimodal serving.
**Local inference:** Ollama change affects all local OpenAI-compatible clients; TRT-LLM items are datacenter/NVIDIA-class.
Source: TensorRT-LLM https://github.com/NVIDIA/TensorRT-LLM/commits?since=2026-12-02T14:11:00Z ; Ollama https://github.com/ollama/ollama/commits?since=2026-12-02T14:11:00Z ; ComfyUI https://github.com/comfyanonymous/ComfyUI/commits?since=2026-12-02T14:11:00Z

**Community: Interlock — a 22MB local shell-command safety classifier**
Event date: 2026-12-02 (Show HN 10:54 ET / 15:54 UTC).
An open-source shell-command safety classifier built from a fine-tune of the 17M-parameter ettin-encoder, trained on a synthetic "shell simulation" corpus. The binary is ~22MiB and runs checks in ~8–16ms on an M2 Ultra; the repo includes the full data-generation and training pipeline.
**Why it matters:** A concrete, tiny local decision model doing useful work — the kind of workload that needs no cloud call at all.
**Local inference:** CPU-class, ~17M parameters, <25MB footprint.
Source: HN / gauss.motor.dev — "Show HN: Interlock, an open shell command safety classifier", 2026-12-02 15:54 UTC — https://news.ycombinator.com/item?id=50730767

## Just missed the window
- Micron 1γ 64GB DDR5 CSODIMM/CUDIMM (Micron PR dated Dec 1; TechPowerUp repost 10:12 ET in-window) — first 64GB modules on 1γ, 8,000 MT/s at launch with 8,800/9,200 planned, >20% lower power, enabling 128GB notebooks / 256GB desktops. Disclosed before the window; footnoted once, never repeated.

## Coverage notes
- Verified report units: 12 (2 hardware, 2 model/GGUF, 3 community-spin items + 1 quant roundup, 5 inference-software items + 1 community tool). Zero new base-weight flagships and zero new silicon first-disclosed in-window.
- Ledger dedupe: ~60 candidates suppressed as already-reported from prior fires today and Nov 30 / Dec 1 (notably the Dec 1 Amazon Ergo launch, CXMT 32Gb DDR5, all Nov 30–Dec 1 overnight engine waves, GLM-5.4, Ryzen AI 575/555, export-control items). No prior "just missed" footnote repeated.
- Sources swept: GitHub commit APIs (llama.cpp, vLLM, SGLang, TensorRT-LLM, Ollama, ComfyUI), Hugging Face models API (global trending + author feeds for mradermacher, bartowski, ggml-org), HN Algolia, TechPowerUp, Tom's Hardware, VideoCardz, ServeTheHome, The Register, Phoronix. web_search backend was down for the whole run; r/LocalLLaMA was captcha-walled (404/429) and HN carried no substantive in-window local-AI thread beyond Interlock.
- Two-strike dead ends: no third attempts. Bounded fetch failures: Micron blog deep-link, TPU/Register shortlinks (resolved via full URLs), VideoCardz RSS fallback (used homepage/search instead).
