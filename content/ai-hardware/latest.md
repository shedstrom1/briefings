# AI Hardware & Local Models Brief — Ideogram Opens the 4.6 Dev Weights; llama.cpp and vLLM Ship In-Window Waves

Window: 2026-12-09 12:45 → 17:45 EST (previous fire → this fire). New-items-only; the event date anchors each item, and the reported.md ledger is the dedupe gate.

TL;DR
- Ideogram released open weights for 4.6 Dev, a 9.3B image generation/editing model that runs on a single 24GB GPU. The 4-bit tier is 14GB, so a 16GB card like the RTX 5060 Ti can hold the weights with a small context budget. A day-0 community quant wave (GGUF, MLX, FineQuant, sdnq) landed within hours, and ComfyUI v0.48.0 ships support.
- llama.cpp cut eight builds (b13107–b13132) in-window, headlined by an OpenCL decomposed-flash-attention and bin-FA selection improvement (#34148); the wave also packages Dec 8–9 optimizations for Inkling-2-Mini (Hexagon/CUDA), Vulkan GCN i/K-quant matmul, and SYCL NVFP4 decode.
- vLLM's in-window merge wave adds Cohere Transcribe 2.0, KV offloading for Qwen3.6-35B-A3B, and ROCm W4A16 split-K tiling for gfx950 (MI300/MI350 class).
- ComfyUI v0.48.0 released in-window, bundling previously-reported Ideogram 4.6 support, AMD spark attention, a Direct3D-V3 backend, and MiniMax-H3 VRAM chunking.
- No new silicon this window. The hardware day is quiet: a fall-launched RTX Spark laptop review is in-window re-coverage and is excluded by the window rule.

## Model releases

**Ideogram opens the weights of 4.6 Dev — a 9.3B open image-editing model for a single 24GB GPU**
Event date: 2026-12-09 (launch announcement ~13:23 EST; Hugging Face quant wave 13:01–17:21 EST)

Ideogram released 4.6 Dev as open weights: a 9.3B-parameter image generation and editing model (bf16 38GB, fp8 21GB, nf4 14GB) built for precise, one-instruction-at-a-time edits, with a permissive license that is free for businesses earning under $1M/year. It reads prompts through a Qwen3-VL-8B-Instruct text encoder (joining hidden states from 13 intermediate layers) and topped Rapidata's Multi-step Image Edit leaderboard dated Dec 8. This is distinct from the Nov 19 hosted-only Ideogram 4.6 — 4.6 Dev is the downloadable, locally-runnable release. A day-0 community quant wave landed within hours: GGUF ladders (prithivMLmods, Abiray, leejet, molbal), an MLX 8-bit (Sawfwair), FineQuant-for-ComfyUI (StudioYebisu-ship-it), sdnq dynamic 4/8-bit (OzzyGT), Mixed-INT quants (PotatoForge), and a TurboTime variant (akhaliq). ComfyUI v0.48.0, released in-window, adds Ideogram 4.6 support (#18322) for local workflows.

Why it matters: this is the first truly open, permissively-licensed weights from Ideogram, and it puts a leaderboard-topping image editor on consumer hardware. The edit-then-keep-the-rest behavior plus a local MLX/GGUF path means precise image editing no longer requires a hosted API.

Local inference: all quantized tiers are specified for a single 24GB GPU. The nf4 tier (14GB) is the smallest — a 16GB card such as the RTX 5060 Ti can hold the weights with only a small context budget; fp8 (21GB) fits a 24GB card (3090/4090); bf16 (38GB) needs 40GB+ (RTX PRO 6000 / DGX Spark class) or CPU offload. The Sawfwair MLX 8-bit targets Apple Silicon.

Sources:
- "Ideogram 4.6 Dev: Open-Weights Image Editing Model," Ideogram, dated 2026-12-09 — https://ideogram.ai/models/4.6-dev/
- "Ideogram 4.6 Dev: Open-Weights Image Editing Model," Hacker News, 2026-12-09 15:04 EST (story 50828051) — https://news.ycombinator.com/item?id=50828051
- Hugging Face day-0 quant wave (createdAt in-window, sweep-verified): prithivMLmods/Ideogram-4.6-dev-GGUF (20:23Z), Abiray/Ideogram-4.6-dev-GGUF (18:38Z, 5 likes), PotatoForge/Ideogram-4.6-dev-Mixed-INT-Quants (18:32Z), akhaliq/Ideogram-4.6-dev-TurboTime (19:45Z), Sawfwair/Ideogram-4.6-dev-MLX-8bit (22:21Z) — https://huggingface.co/models?search=Ideogram-4.6-dev
- Code + ComfyUI integration: https://github.com/ideogram-oss/ideogram4.6 ; ComfyUI v0.48.0 #18322 — https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0

## Inference software and benchmarks

**llama.cpp ships b13107–b13132 (8 builds), headlined by an OpenCL flash-attention improvement**
Event date: 2026-12-09 (release tags published 14:16–17:07 EST)

llama.cpp cut eight release builds in-window (b13107, b13111, b13115, b13120, b13121, b13122, b13129, b13132). The standout in-window change is #34148, "opencl: improve decomposed FA and bin FA selection" (committed 19:11Z / 14:11 EST), which sharpens the OpenCL flash-attention path used by AMD and Intel GPUs. The wave also packages Dec 8–9 backend work carried into these builds: Inkling-2-Mini Hexagon and CUDA relative-position-bias fusions (#34144, #33726), a Vulkan GCN large-tile i/K-quant matmul (#33784), Vulkan topk_moe expert-selection optimization (#33170), and a SYCL NVFP4 decode-only optimization (#32981). The previous fire reported b13099–b13104, so this is a new build wave.

Why it matters: llama.cpp is the default local-inference path for consumer and edge GPUs, and these merges widen fast, low-VRAM coverage across OpenCL (AMD/Intel), Vulkan (GCN), SYCL, and Hexagon (Qualcomm/edge) backends — the same class of hardware the brief tracks.

Local inference: targets consumer/edge GPUs across NVIDIA CUDA, AMD/Intel OpenCL+Vulkan+SYCL, Apple Metal, and Qualcomm Hexagon; the OpenCL and Vulkan GCN work directly benefits AMD/Intel cards in the 8–16GB class.

Sources:
- llama.cpp releases b13107–b13132, published 2026-12-09 19:16–22:07 UTC — https://github.com/ggml-org/llama.cpp/releases
- Commit #34148 (OpenCL decomposed/bin FA selection), 2026-12-09 19:11Z — https://github.com/ggml-org/llama.cpp/pull/34148

**vLLM in-window merge wave: Cohere Transcribe 2.0, Qwen3.6-35B-A3B KV offload, ROCm W4A16 for gfx950**
Event date: 2026-12-09 (commits 12:54–17:44 EST)

vLLM merged a 22-commit wave in-window. Notable additions: native Cohere Transcribe 2.0 model support (#73094, 18:11Z), KV offloading enabled for Qwen3.6-35B-A3B (#72834, 18:24Z), ROCm split-K and shape-based tiles for Triton W4A16 on gfx950 (#62736, 20:13Z), an AMD dflash2 sliding-window draft-page fit for the hybrid page (#70677, 22:44Z), completion of the packed-MXFP4 transition to the mxfp4 oracle (#56523), and a batch-invariance fix for processed logprobs (#68569). (The TieredOffloading benchmark #67504 in this sweep was already reported by the 12:45 fire and is not re-listed.)

Why it matters: vLLM is the production serving stack for larger open-weight models, and these merges extend it to a new speech/transcription model, offload a 35B MoE for lower-VRAM serving, and tune AMD MI300/MI350-class W4A16 and speculative-decode paths.

Local inference: the Qwen3.6-35B-A3B KV-offload path targets running a 35B MoE with reduced VRAM by offloading KV; the gfx950 W4A16 and dflash2 work targets AMD MI300/MI350 datacenter GPUs.

Sources:
- vLLM commits in-window, 2026-12-09 — https://github.com/vllm-project/vllm/commits/main (PRs #73094, #72834, #62736, #70677, #56523, #68569)

## Also noted

- ComfyUI v0.48.0 released in-window (2026-12-09 15:37 EST), bundling previously-reported work: Ideogram 4.6 support (#18322), spark attention on NVIDIA and AMD (#18308/#18307/#17988), a Direct3D-V3 backend (#18144), MiniMax-H3 peak-VRAM MLP chunking (#18298), and a ByteDance Seed TTS 3.0 node (#18292). The constituent PRs were reported by the 07:59 and 12:45 fires; the release tag is the new in-window artifact. — https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0
- SGLang and Ollama shipped incremental in-window commits but no new releases: SGLang default decoder SWA bounded-replay for DeepSeek-V4.1 PD prefill on ROCm (#55088), an SM120/SM121 QSA kernel fallback (#55679), and DFlash draft-KV graph capture (#55462); Ollama added SM103 to Windows x64 (#20328) and mlxrunner batched-decode improvements (#20333), plus Qwen4 "off" reasoning-effort handling (#20185). — https://github.com/sgl-project/sglang/commits/main ; https://github.com/ollama/ollama/commits/main

## Coverage notes

- Verified this run: 3 report units (Ideogram 4.6 Dev lead read in full; llama.cpp build wave; vLLM merge wave) + 2 also-noted items (ComfyUI v0.48.0; SGLang/Ollama incremental). 0 new silicon launches in-window.
- Ledger dedupe: ~25 candidates suppressed as already-reported or out-of-window — the entire Qwen4-35B-A3B quant/ablit/EXL3/NVFP4 ecosystem wave (base reported Dec 4; ecosystem wave Dec 8 17:45; quants Dec 9 07:59), Inkling-2-Small/Gemma-4 heretic-cyber clusters, Cohere Transcribe 2.0 base GGUF (Dec 7), vLLM TieredOffloading #67504 (12:45 fire), ComfyUI Ideogram 4.6 / spark-attention / Direct3D-V3 / MiniMax-H3 PRs (07:59 and 12:45 fires), TRT-LLM v1.4.0rc6 (published 10:19 EST, pre-window; already reported), and the llama.cpp b13099–b13104 wave (12:45 fire).
- Excluded by the window rule (out-of-window event, in-window re-coverage): UK AISI "Kimi K3.1 Pro comparable to Claude Mythos 5 on cyber ranges" (blog dated Dec 8; Kimi K3.1 Pro already reported Oct 23/Nov 4–5); StorageReview/ServeTheHome/CNET reviews of the Dell XPS 16 Creator Edition RTX Spark N1X laptop (product launched Oct 7 Dell / Oct 29 StorageReview; the Dec 9 STH review is fresh coverage of a fall launch); offstage/macos-agent-9b Apache-2.0 MLX CUA model (blog/audit dated Dec 8, updated Dec 9; in-window HN surfacing is re-coverage, 1 point).
- Excluded as out-of-scope: Tinker Serving public beta (Thinking Machines Lab, Dec 9 — a cloud-hosted serving API, not local/self-hosted); Vercel "State of Production AI in 2026" (Dec 9 — industry adoption/economics report on cloud AI-gateway token share, no hardware/local-model tie); RDNA5/GFX13 Mesa enablement (Phoronix, Dec 9 — graphics-driver news, no AI-inference angle); retail SSD shipments -19% / NAND spot -20% (consumer storage market, and the NAND-price story is already footnoted in the ledger); NVIDIA governance, ASML export controls, Brazil 7,200-petaflop supercomputer (policy/national-DC, out-of-scope).
- Index status: r/LocalLLaMA dead (anonymous Atom 404 + 429 rate-limit, both lanes); VideoCardz feed fetch-failed; The Register hardware RSS fetch-failed; web_search ~30% fail (DDGS no-results on some queries); HF createdAt sweep returned 1000 records covering the full window (oldest 16:15Z, in-window count 699) but the base Ideogram/offstage repos 400 on the API (gated — license acceptance required), so their exact slugs are cited from the vendor page and the sweep-verified quant repos instead; GitHub commit payloads under the 40k cap.
- No "Just missed the window" footnotes this edition (the near-window candidates — AISI Dec 8, offstage Dec 8 — are already-reported-model re-coverage, not fresh near-miss items).
