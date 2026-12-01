# AI Hardware & Local Models Brief — December 1, 2026 (5:45 PM ET)

**Window:** 2026-12-01 13:59 → 17:45 EST (previous fire → this fire; UTC 18:59 → 22:45). New-items-only; everything already in the reported.md ledger is suppressed.

- llama.cpp lands a Qualcomm Hexagon NPU fix that cuts IQ2_XXS gather lane collisions from ~48 to ~3 on heavily pruned expert layers, plus a Pascal DP4A decode tune worth +4.5% geomean on GTX 10xx/P40/P4.
- vLLM fixes KV-offload canonical storage so replicated GQA heads are counted once, letting a KV cache persist and be reused across tensor-parallel sizes; SGLang makes DFly speculative decoding honor grammar and custom logit processors.
- PrismML's Ternary Bonsai 2.5 27B ships as a 5.93 GB / 1.76 bpw Apache-2.0 GGUF that runs on stock llama.cpp with FP16-level tool calling and ~280–300 tok/s on RTX 5090/PRO 6000 and H200/B200.
- A full-weight ARA abliteration of Inkling-2-Mini drops refusals 99/100 → 4/100 at KL 0.0456 with the 20 GB footprint and reasoning intact; a WSP tool-call edit of SenseNova-Loop-9B and imatrix quants of AllenAI's DR-Tulu2-4B round out the quant wave.
- No new AI silicon flagship was disclosed in-window; the AMD Ryzen 8000 "95-series" refresh is a 100 MHz clock-cut re-skin whose NPU was already present in the 8700G.

## AI hardware and silicon

Nothing with a genuine in-window AI-capability change was verified this cycle. The only new silicon-shaped item was a desktop APU re-skin; it is noted below rather than promoted.

**AMD expands Ryzen 8000 with seven "95-series" Zen 4 APUs (8695G / 8595G / 8695F …)**
Event date: 2026-12-01 (~16:20 ET). AMD put product pages up for seven new AM5 desktop SKUs built on the same 2024 "Phoenix" silicon. The Ryzen 7 8695G keeps 8 cores/16 threads and Radeon 780M graphics but drops 100 MHz (5.0 vs 5.1 GHz); the 8695F/8395F ship with iGPU disabled. The 8695G is described as bundling an NPU, but independent commenters note the 8700G already had one — this is a clock-trim re-skin, not a new NPU generation, and no pricing was given.
**Why it matters:** It does not change what local AI hardware can do; it only reshuffles the low-end Zen 4 desktop stack.
**Local inference:** Desktop AM5 APU class; Radeon 780M iGPU + existing XDNA NPU, no new AI capability tier.
Source: "AMD Expands Ryzen 8000 With Ryzen 7 8695G and Six More Zen 4 SKUs," TechPowerUp, 2026-12-01 16:20 ET — https://www.techpowerup.com/
Source: "AMD launches new Ryzen 8000 APUs for the AM5 socket," Tom's Hardware, 2026-12-01 — https://www.tomshardware.com/pc-components/cpus/amd-launches-new-ryzen-8000-apus-for-the-am5-socket-ryzen-7-8695g-includes-eight-zen-4-cores-radeon-780m-igpu-and-npu

## Model releases

No new base-weight flagship was first-disclosed inside this window. (Amazon Ergo was reported at the 13:59 fire; the NVIDIA Nemotron-4 family at the 09:14 fire — both suppressed as already reported.) The only in-window "new weights" activity was community quantizations of existing bases, below.

## Community spins and quantizations

**Ternary Bonsai 2.5 27B — 1.76 bpw, 5.93 GB, FP16-level agentic tool calling**
Event date: 2026-12-01 (~17:27 ET; repo created 22:26:58Z). PrismML's agentic release keeps Qwen3.8-27B's hybrid-attention architecture in a ternary g128 blockwise-Hadamard format: 1.76 bits/weight, 5.93 GB against 53.8 GB FP16 (~9× smaller). Across τ²-Bench, τ³-Bench, BFCL v3/v4 and AppWorld it averages 77.2 vs 77.7 for FP16; agentic coding rises to 90% of FP16 (SWE-bench Verified 75.6, Terminal-Bench 2.1 60.1, DeepSWE 27.0). MTP variants add a draft head for 1.5–1.8× faster decode; Apache-2.0.
**Why it matters:** It is the strongest sub-10 GB agentic model measured here and beats GSQ-RCO IQ3_XXS — which is 1.7× larger — on tool calling. A 27B agent that fits in single-card and laptop VRAM changes the local-agent cost curve.
**Local inference:** Q2_0 files run on stock llama.cpp (CUDA/Metal/CPU/SYCL); ~300 tok/s on H200/B200 and >280 tok/s on RTX PRO 6000 / RTX 5060-Ti-class 16 GB cards, 262K ctx, a phone/Hexagon-NPU path measured but not yet released.
Source: "Ternary Bonsai 2.5 27B — GGUF," Hugging Face model card, 2026-12-01 22:26 UTC — https://huggingface.co/emee-ai/Ternary-Bonsai-2.5-27B-GGUF

**Inkling-2-Mini-Heretic — full-weight ARA abliteration, 20 GB, reasoning preserved**
Event date: 2026-12-01 (~17:43 ET; base repo 22:43:04Z, GGUF 22:43:38Z). darrellbest applied Heretic's Arbitrary-Rank Ablation to the attention output projections of layers 6–22, replacing 17 matrices while leaving the NVFP4/MXFP8 experts, vision tower, DSpark/MTP head and loop controllers byte-identical to the official checkpoint. Direct-answer refusals fall 99/100 → 4/100 at KL 0.0456; with thinking on, 100/100 → 9/100, and MATH-500 levels 4–5 held at 30/40 vs the original 29/40. Same 20 GB footprint as the base.
**Why it matters:** Looped, gated-attention models needed two Heretic changes (editing the gated inner linear, fitting looped matrices against all three passes); this is a clean template for abliterating that architecture class without a re-quant.
**Local inference:** Base NVFP4/MXFP8 layout at 20 GB runs anywhere the original does (vLLM/SGLang/transformers); GGUF tiers 17.5–52 GB for llama.cpp, MXFP8 29 GB for non-FP4 GPUs, MLX-8bit 18 GB for Apple Silicon.
Source: "Inkling 2 Mini Heretic (ARA)," Hugging Face model card, 2026-12-01 22:43 UTC — https://huggingface.co/darrellbest/Inkling-2-Mini-Heretic

**SenseNova-Loop-9B Weight-Space-Programming GGUF**
Event date: 2026-12-01 (~17:40 ET; repo 22:40:49Z). jstarks applied weight-space programming to SenseNova's looped 9B reasoning model as a LoRA-style tool-call edit, distributed as GGUF. Apache-2.0.
**Why it matters:** WSP edits keep accumulating on looped/hybrid reasoning models — no retraining, small VRAM cost — as a cheaper alternative to fine-tuning behavior in.
**Local inference:** GGUF, ~9B class, CPU/GPU via llama.cpp; tool-call/reasoning use.
Source: "SenseNova-Loop-9B-Weight-Space-Programming," Hugging Face, 2026-12-01 22:40 UTC — https://huggingface.co/jstarks/SenseNova-Loop-9B-Weight-Space-Programming

**bartowski imatrix quants of AllenAI DR-Tulu2-4B (deep-research agent)**
Event date: 2026-12-01 (~15:25 ET; repo 20:25:47Z). imatrix GGUF ladder built with llama.cpp b12843 of the RL fine-tune of Qwen3.5-4B that does multi-turn search + web-reading tool calls before a short answer or long report. Q4_K_M is 2.74 GB, Q8_0 4.48 GB, BF16 8.42 GB; no speculative-decoding head.
**Why it matters:** A 2.74 GB tool-calling research agent brings autonomous search workflows to 4 GB-class GPUs and Apple Silicon.
**Local inference:** 2.74–8.42 GB GGUF; runs on 4 GB+ VRAM or unified memory via llama.cpp.
Source: "bartowski/allenai_DR-Tulu2-4B-GGUF," Hugging Face, 2026-12-01 20:25 UTC — https://huggingface.co/bartowski/allenai_DR-Tulu2-4B-GGUF

## Inference software and benchmarks

**llama.cpp — Hexagon IQ2_XXS grid-gather replication for pruned MoE experts (PR #33407)**
Event date: 2026-12-01 (~15:29 ET; merged 20:29Z). IQ2_XXS weights decode through a halfword vgather of a 256-entry grid table in VTCM; lanes hitting the same address serialize. Pruned rows (block scale d=0) all store grid index 0 — in Nemotron 3.5 Bolt's blk.3.ffn_up_exps, 77% of blocks are pruned and a typical gather puts ~48 of 64 lanes on one address (vs ~3 unpruned). The fix stores the 512-byte table 16 times in VTCM (~8.3 KB), each copy offset so lanes collide ~3 per copy, with a runtime `GGML_HEXAGON_IQ2XXS_GRID_COPIES` selector (default 16). The gather is shared by HVX, HMX F16 and HMX W8A8 paths.
**Why it matters:** It removes a critical-path stall on every IQ2_XXS decode on Snapdragon Hexagon NPUs specifically for the sparse/pruned expert models that are common now.
**Local inference:** Qualcomm Hexagon / Snapdragon NPU class; IQ2_XXS GGUF, no host-side change.
Source: ggml-org/llama.cpp PR #33407, merged 2026-12-01 20:29 UTC — https://github.com/ggml-org/llama.cpp/pull/33407

**llama.cpp — Pascal DP4A MMVQ nwarps (PR #25479)**
Event date: 2026-12-01 (~15:25 ET; merged 20:25Z). Adds a dedicated MMVQ parameter table forcompute-capability 6.1/6.2 Pascal DP4A GPUs (GTX 10xx, P40, P4), using 2 warps instead of 4 for single-column MMVQ (single-token decode, single-token MoE, `-ub 1` prefill). Paired llama-bench runs on a GTX 1060 6 GB show +2.0–14.2% single-token decode across quants, geomean +4.53%, with no measurable batched-prefill regression.
**Why it matters:** Cheap used Pascal cards are a mainstay of homelab inference; a free, upstream decode gain extends their useful life.
**Local inference:** Pascal (GTX 10xx/P40/P4) 6 GB+ class; Q4_0–Q8_0 GGUF single-token decode.
Source: ggml-org/llama.cpp PR #25479, merged 2026-12-01 20:25 UTC — https://github.com/ggml-org/llama.cpp/pull/25479

**vLLM — deduplicate replicated GQA heads in KV-offload canonical storage (PR #62160)**
Event date: 2026-12-01 (~15:23 ET; merged 20:23Z). Canonical tiering storage was sized by physical TP ranks, so when TP exceeds the number of KV heads the replicated GQA caches could not be persisted and reused. The fix counts unique KV-head copies rather than TP ranks, keeps worker mmap population inside the deduplicated row, and preserves default CPU offload, noncanonical layouts and MLA replication semantics. Validation: 241 passed / 13 skipped across five macOS CPU suites (a separate shared-region suite failed identically on main and PR due to missing /dev/shm on macOS — not a clean result; Linux not rerun).
**Why it matters:** Offloaded KV caches become portable across TP configurations, which matters for long-context and disaggregated serving on memory-constrained local boxes.
**Local inference:** Any vLLM host using CPU/disk KV offload; GQA models at TP > KV-head count.
Source: vllm-project/vllm PR #62160, merged 2026-12-01 20:23 UTC — https://github.com/vllm-project/vllm/pull/62160

**SGLang — DFly speculative decoding now verifies grammar and custom logit processors (PR #54409)**
Event date: 2026-12-01 (~17:29 ET; merged 22:29Z). DFly previously passed no host verify tree to `VerifyStep.adjust`, so a batch with a grammar skipped its vocabulary mask and a custom logit processor failed an assert; the scheduler also rejected explicit grammar params. The fix builds a `HostVerifyTree` from DFly's candidates, commits state from each request's last committed row, and lets `json_schema`/`regex`/`ebnf`/`structural_tag` through.
**Why it matters:** Structured output and constrained decoding — essential for local agents — now work with DFly instead of being silently dropped or rejected.
**Local inference:** Any SGLang deployment using DFly with structured output; no specific GPU class.
Source: sgl-project/sglang PR #54409, merged 2026-12-01 22:29 UTC — https://github.com/sgl-project/sglang/pull/54409

**TensorRT-LLM — HALO-Q' MoE load-balancing kernel and Wan 2.2 FP8 fusions on Rubin (PRs #21373, #20836)**
Event date: 2026-12-01 (~17:13 ET; both merged 22:13Z). HALO-Q' moves expert load-balancing planning into registers for EP > 8 and repairs only quota pairs that can move it, with warp-based helper coloring; planner unit tests target B200 and GR100, a four-GPU dynamic-EPLB test targets GB200/GB300 (gains author-reported; test execution status unavailable). A separate perf PR wires Wan 2.2 video diffusion to static-FP8 block fusions and per-tensor FP8 dense attention on Rubin SM107, with cuDNN FP8 paths for cross-attention.
**Why it matters:** Both are Rubin/Blackwell-specific throughput work — MoE expert balance and video-diffusion FP8 — that define what those accelerators can sustain.
**Local inference:** Blackwell/Rubin datacenter class (SM107/B200/GB200/GB300); not consumer hardware.
Source: NVIDIA/TensorRT-LLM PR #21373 — https://github.com/NVIDIA/TensorRT-LLM/pull/21373
Source: NVIDIA/TensorRT-LLM PR #20836, merged 2026-12-01 22:13 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/20836

**Ollama — Gemma 4 tool-call JSON repair (PR #20049)**
Event date: 2026-12-01 (~17:43 ET; merged 22:43Z). Using Codex against local `gemma4:e2b`, two turns ended with no reply because the model closed a `questions` array before the object inside it and omitted a `}`; Gemma4Parser's existing repairs missed it. The fix inserts the missing brace before an array-closing `]` and only uses the result if it then parses as JSON.
**Why it matters:** A small parser fix that prevents silent tool-call failures for one of the most used local models.
**Local inference:** `gemma4:e2b` and sibling Gemma-4 tool-calling builds on Ollama.
Source: ollama/ollama PR #20049, merged 2026-12-01 22:43 UTC — https://github.com/ollama/ollama/pull/20049

## Also noted

- **llama.cpp PR #33354** (20:31Z) adds `clef-omni` model architecture, deriving from `llama_model_qwen3vlmoe` — https://github.com/ggml-org/llama.cpp/pull/33354
- **Xylolabs gemma-4-E4B / E2B MLX-8bit** (22:41–22:43Z) — Apple Silicon 8-bit MLX tiers of Gemma-4 — https://huggingface.co/Xylolabs/gemma-4-E4B-MLX-8bit
- **flintglass PrismEmbed-0.6B-GGUF and Inkling-2-Mini-PrismCode-GGUF** (22:01Z / 21:29Z) — small embedding and coding-agent GGUF tiers — https://huggingface.co/flintglass/PrismEmbed-0.6B-GGUF
- **Amida-AI Shikigami-594B-A17B-GGUF** (21:50Z) — GGUF of a 594B/17B-active MoE — https://huggingface.co/Amida-AI/Shikigami-594B-A17B-GGUF
- **vLLM PR #71118** (19:40Z) — Ergo recipe moved to the official `vllm/vllm-openai:amazon-fmr-ergo` image (follow-up to the already-reported Amazon Ergo item) — https://github.com/vllm-project/vllm/pull/71118

## Just missed the window

- "Local LLMs as grammar checkers" (meboki, HN 22:12Z) — 401-case test: Qwen3.5-4B / Gemma-4-E4B score F0.5 0.897/0.890 vs cloud 0.963 (GPT-6 Luna) / 0.943 (Haiku 5.5), 4.6–7.3 points behind; local ran Q4 GGUF on M2 Max via llama.cpp. Underlying page dated Nov 30, so event predates this window — https://meboki.com/local-llm-grammar-benchmark

## Coverage notes

- **Verified: 14 in-window report units** — 1 marginal hardware re-skin, 0 new base-model releases, 5 community quants (2 leads read in full), 6 inference-software merges (3 leads read in full), 5 also-noted, 1 just-missed footnote.
- **Ledger dedupe:** ~15 candidates suppressed as already reported from the 09:14 and 13:59 fires (Nemotron-4 family, Kyber/GTC space, EKA-1, Whittle-9B, CXMT 32Gb DDR5, BIM NanoNode, GIGAIPC CoreUltra3, Amazon Ergo + Trainium3-SRAM + ASUS XA-P8N-E2X, vLLM/SGLang Ergo day-0, prior quant ladders and merge waves); no just-missed footnote was repeated.
- **No new AI silicon flagship** was first-disclosed in-window; the only silicon item was the Ryzen 8000 re-skin, included with its AI-relevance caveat.
- **Lane status:** r/LocalLLaMA dead (search.rss and new.rss both 404 / 429 fallback); Hugging Face `trending` page failed, used the models API (`createdAt`, `author=`, `filter=gguf`) instead — capped near 40 records per query, so the quant sweep is partial; HN river worked. Web search backend returned no results for several AI-hardware/model queries; GitHub merged-PR search and direct page fetches were used instead.
- Two-strike dead ends: none pursued past two attempts. Numbers above come from primary sources (PR bodies, model cards, vendor pages); all timestamps checked against the 13:59→17:45 EST window.
