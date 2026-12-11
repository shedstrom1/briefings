# AI Hardware & Local Models Brief — December 11, 2026 (12:45 ET fire)

**Window:** 2026-12-11 10:20 → 12:45 EST. The previous fire was the 10:20 watchdog catch-up (which swept 2026-12-10 17:45 → 2026-12-11 10:20); this run covers the 10:20 → 12:45 slot only. New-items-only; the ledger at `scripts/ai_hardware_brief/reported.md` is the dedupe gate.

**TL;DR**
- Cloudflare Research open-sourced **Infire**, its Rust inference engine, under Apache-2.0 — claiming up to ~44% faster prefill and ~14% faster decode than SGLang 0.5.18 on Kimi K2.7 Code across 8× H200, built on disaggregated prefill/decode over RDMA (Mooncake transfer engine, FP8 KV).
- Inference stacks kept merging through the window: llama.cpp picked up an **OpenVINO 2026.5.1** update (Intel GPU + NPU improvements), vLLM added Qwen4Exp lm_head LoRA + ROCm AWQ routing, TensorRT-LLM registered hot torch.library ops via fast_custom_op, and ComfyUI added **ACE Music V1 Flash** + Seed3D 3.0 support.
- bartowski dropped a day-0 imatrix GGUF ladder for **SWE-at-Scale-SFT**, a coding/agent VLM whose base landed Dec 7.
- No in-window AI-hardware launch and no new open base weights; the window's notable hardware item (ServeTheHome's Arc Pro B70 review) published pre-window and is footnoted below.

---

## Inference software and benchmarks

**Cloudflare open-sources Infire — Rust inference engine with disaggregated prefill/decode** *(announced 2026-12-11; blog + HN)*

Cloudflare Research released Infire, the high-performance Rust inference engine it built for Workers AI, as an Apache-2.0 reference implementation (`github.com/cloudflareresearch/infire`). Infire splits prefill and decode onto separate GPU servers connected over RDMA using the Mooncake transfer engine, with FP8-only KV-cache transfer. Cloudflare reports up to ~44% faster prefill and ~14% faster decode than SGLang 0.5.18 on Kimi K2.7 Code across 8× H200 (TP4/PP2 prefill, TP8/PP1 decode), and says p90 time-per-token fell roughly 3× after Workers AI moved to disaggregated serving. It ships a Python API (synchronous + polling) and requires CUDA ≥ 13.0. Cloudflare frames it as a research reference, not production-ready, and notes it is a generation behind SGLang/vLLM on new-model support (Kimi K3.1 Pro's 2.8T-parameter jump landed mid-write).

*Why it matters:* a large operator publishing a clean, memory-safe Rust engine with concrete disaggregated-serving numbers gives the open-source inference ecosystem a non-Python benchmark and a reference for prefill/decode disaggregation beyond vLLM and SGLang.

*Local inference:* data-center class — the reference targets 8× H200 with RDMA interconnect and Mooncake; it is self-hostable but not a consumer/local-device engine. Relevant to homelab builders as an architectural reference (RDMA KV transfer, FP8 KV, PD split), not as a drop-in local runtime.

*Source:* Cloudflare Blog — "Open-sourcing Infire: Lessons from building an inference engine in Rust," 2026-12-11, https://blog.cloudflare.com/open-sourcing-infire/ ; HN story 50854982 (2026-12-11 11:07 EST), https://github.com/cloudflareresearch/infire (Apache-2.0, Rust).

**Inference-stack merge wave (in-window commits)** — llama.cpp / vLLM / TensorRT-LLM / ComfyUI / SGLang

llama.cpp merged 7 commits (10:25–12:43 EST), headlined by an **OpenVINO 2026.5.1** update (#34374) with Intel GPU and NPU improvements — a point update on the OpenVINO 2026.5 NPU integration reported Dec 2 — plus a DSpark anchor-perf fix (#34357), a Chatterbox mtmd heap-overwrite fix (#33812), an OpenCL Adreno ELU Taylor-series fix (#34338), and jinja/lfm2/RVV cleanups. vLLM merged 5 commits including **lm_head LoRA on Qwen4Exp** (#73121), ROCm AWQ linear routing (#55098), and an Eagle2.5-VL / Llama-Nemotron-Nano-VL image-tiling fix (#73407). TensorRT-LLM registered hot torch.library custom ops via **fast_custom_op** (#22395, a decode/prefill perf path) and completed declarative recurrent-state metadata for disaggregated serving (#23120). ComfyUI added **ACE Music V1 Flash** support (#18379, merged 12:24 EST) and ByteDance Seed3D 3.0 partner nodes (#18374); SGLang landed a single dsv4 candidate-scheme fix (#49784). No release tags shipped in-window (llama.cpp b13171 and vLLM v0.35.0 predate it).

*Why it matters:* the steady merge flow is where hardware fit actually changes — OpenVINO NPU gains move Intel Arc/NPU local inference, Qwen4Exp lm_head LoRA extends the Qwen4 ecosystem on vLLM, and fast_custom_op is a TensorRT-LLM decode-path speedup.

*Local inference:* OpenVINO 2026.5.1 targets Intel CPU/GPU/NPU (Arc + Core Ultra NPU) for GGUF inference; the rest are engine-internal perf/compat merges.

*Source:* GitHub commit logs fetched in-window (merged 2026-12-11 15:20–17:45 UTC) — ggml-org/llama.cpp (#34374, #34357, #33812, #34338, #34382, #34407, #34094); vllm-project/vllm (#73121, #55098, #73407, #72602, #72488); NVIDIA/TensorRT-LLM (#22395, #23120); Comfy-Org/ComfyUI (#18379, #18374); sgl-project/sglang (#49784).

## Community spins and quantizations

**bartowski: SWE-at-Scale-SFT day-0 GGUF ladder** *(2026-12-11 11:57 EST)*

Trusted quantizer bartowski published an imatrix GGUF ladder for **SWE-at-Scale-SFT**, an image-text-to-text coding/agent model whose base landed on the hub Dec 7. Standard bartowski tiers; runs on consumer CUDA and Apple Silicon via llama.cpp.

*Why it matters:* day-0 GGUFs from a trusted quantizer are the fastest path for local builders to run new agent/VLM weights on their own hardware.

*Local inference:* GGUF imatrix tiers → llama.cpp on consumer GPUs (roughly 8–24 GB class depending on quant) and Apple Silicon.

*Source:* Hugging Face — bartowski/SWE-at-Scale_SWE-at-Scale-SFT-GGUF, created 2026-12-11 16:57 UTC, https://huggingface.co/bartowski/SWE-at-Scale_SWE-at-Scale-SFT-GGUF ; base SWE-at-Scale/SWE-at-Scale-SFT (2026-12-07).

## Model releases

No new open-weight base model was disclosed in-window. (SenseNova's MT-Forcing weights repo appeared at the window's edge, but the underlying method dates to an October 2026 paper — see Coverage notes.)

## AI hardware and silicon

No in-window AI-hardware launch, driver branch, or availability shift was verified. The window's notable hardware item — ServeTheHome's Intel Arc Pro B70 workstation-inference review — published 2026-12-10 19:09 EST (pre-window, inside the prior fire's slot) and is footnoted below.

## Also noted

- **SenseNova MT-Forcing** (Apache-2.0): multi-turn image-editing weights for SenseNova U1.5 8B MoT landed on HF (repo created 2026-12-11 12:40 EST), ComfyUI-compatible (PR #18021), 35.07 GB BF16 checkpoint. The underlying method is an October 2026 paper (arXiv 2610.25404), so this is a weights follow-up rather than a new disclosure. 35 GB BF16 → 48 GB+ VRAM class or heavy quantization. https://huggingface.co/sensenova/MT-Forcing

## Just missed the window

- **ServeTheHome: Intel Arc Pro B70 Review — "Fighting For Workstation Inference"** *(published 2026-12-10 19:09 EST, ~15 h pre-window; fell in the prior fire's slot but went unreported)*. The B70 (32 GB GDDR6, ~$1,299–1,800 street) is a key workstation-inference card for the local-AI community; STH benchmarks it against RTX 5090-class silicon. https://www.servethehome.com/intel-arc-pro-b70-review-fighting-for-workstation-inference/
- **IEEE approves P802.3dj — 1.6 Terabit Ethernet** *(The Register, 2026-12-11 00:57 EST, ~9.4 h pre-window)*. The 1.6 TbE standard (200 Gbps/lane × 8 lanes) targets AI-cluster interconnect; Cisco, Broadcom, NVIDIA and Dell already ship 1.6 TbE-capable silicon, and analysts warn it forces a distributed-switching topology reset. https://www.theregister.com/networks/2026/12/11/newly-approved-p8023dj-standard-spins-ethernet-to-16-terabits-per-second/5316002

## Coverage notes

- **Verified this window:** 1 lead (Cloudflare Infire, read in full), 1 inference-stack merge roundup (llama.cpp / vLLM / TensorRT-LLM / ComfyUI / SGLang), 1 community quant (bartowski SWE-at-Scale-SFT), 1 also-noted (SenseNova MT-Forcing), 2 one-time "just missed" footnotes (STH Arc Pro B70 review; IEEE P802.3dj). Counting unit = report items; the merge roundup counts as one unit despite spanning five repos.
- **Ledger dedupe:** ~14 candidates suppressed as already-reported or saturated waves — the Qwen4-35B-A3B quant/heretic/Deckard cluster (heavily reported Dec 4–11; incl. Tileward TWHX4 and mradermacher Heavy-Deckard), ISTA-DASLab Qwen4 GSQ-RCO GGUF (repo 2026-12-05, HN in-window re-coverage only), Nanbeige4.3-3B / Inkling-2-Mini / Nemotron quant ladders (covered Dec 8–11), Nova Lake-S 4970K Geekbench (Nov 25 / Dec 8), TensorFlow maintenance-mode (ruled out-of-scope at the 10:20 fire), Proton Lumo Code (product, not infra — Dec 10), Muse Ember 1.1 (closed API — Dec 8).
- **Out-of-window / out-of-scope:** DDR5/DDR4 spot-price-decline article (RespawnFirst, 2026-12-10 — prior-day, and the memory-supercycle narrative is already footnoted Dec 9 / reported Dec 10); NVIDIA governance cluster (Huang testimony / regional-cloud / Megaspeed — out-of-scope); Volkswagen custom-chip (Bloomberg, pre-window, automotive); RTX 3070 Ti restart, Reflex 2, RDNA5 SGPR, TEAMGROUP DDR5-10400, Unreal Engine 5.9 (gaming, no AI angle); Magenta RealTime 3 / GPT-6.3-Astra leaker / no-backprop paper (re-coverage, rumor, or old arXiv).
- **Dead / degraded lanes:** r/LocalLLaMA new.rss returned HTTP 404 (lane dead, consistent with recent fires); VideoCardz homepage captcha-blocked; HN river governance-heavy with few local-AI stories; HF createdAt sweep returned ~1000 records covering the full window (15:20–17:45 UTC) — partial confidence on very-low-engagement uploads.
- No MLPerf drops, no in-window release tags, no new silicon. Thin-window edition — the items above are the complete verified set.
