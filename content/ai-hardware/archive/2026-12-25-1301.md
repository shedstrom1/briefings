# AI Hardware & Local Models Brief — December 25, 2026, 12:46 EST

Window: **2026-12-25 07:46 EST → 2026-12-25 12:46 EST** (end exclusive; UTC 2026-12-25T12:46:00Z → 2026-12-25T17:46:00Z). New items only; the underlying event date governs, not a later article or repost.

## TL;DR

- **Unsloth Radeon GRPO:** one-launch LoRA kernels cut a Gemma 4 E2B GGUF training step from 28.8s to 9.8s on Radeon 8060S; R9700 also improved.
- **Inkling 2 and Mistral 5:** ROCm prompt reading rose up to 2.89x on Strix Halo, while SGLang cut Mistral 5 B300 prefill TTFT from 132.1ms to 44.6ms.
- **Packed-expert correctness fixes:** Unsloth merged NVFP4/MXFP8 load/save fixes just before the window closed, preventing vLLM load failures and wrong answers.
- **Community quantizations:** a repaired NVFP4T-Q4_K Unbound build targets RTX 5090, and a 48-layer MiMiMo GGUF targets M4 Pro; a small Gemma 4 MTP drafter also landed.
- **10 verified report units** (6 lead + 4 also-noted). No new AI hardware/silicon or new base-weight model release was verified in the window.

## AI hardware and silicon

No new AI hardware/silicon item was verified inside the window. Vendor newsrooms and the hardware indexes checked did not produce a qualifying in-window announcement.

## Model releases

No new base-weight model release was verified inside the window. Ling-3.3-flash weights predate the window; only its new serving recipes are included below. The llm-jp-4.2 base, FP8, GGUF and EAGLE-3 repositories were created December 22–23, so the December 25 NII page does not establish a new in-window model disclosure.

## Community spins and quantizations

**Muse-Glimmer-1.5-30B-Unbound NVFP4T-Q4_K — repaired Blackwell NVFP4 GGUF** — created 2026-12-25 11:41:28 EST. The1905/Icepick preserved Meta's QAT codes while changing only 2.4% of 4-bit codes across the 104 abliterated matrices. The main file is 14.61 GiB; with the DFlash-2 drafter and vision projector it uses 17.9 GiB, and the card recommends ~21+ GB free VRAM for 131K context on a single 32 GB RTX 5090. On RTX 5090/Icepick, prompt reading rose from 4,309 to 9,935 tok/s (+131%), while plain chat generation fell 4% and coding tasks stayed at 273/292. The Unbound base was created December 20, so this is a new quant package, not a new base model; it is uncensored and needs a moderation layer.
**Why it matters:** This is a Blackwell-native quant tier for the Unbound weights, not a new checkpoint. It targets RTX 5090/Blackwell rather than 16 GB cards.
**Local inference:** Single RTX 5090 (SM120) with Icepick/llama.cpp NVFP4; 14.61 GiB main model, 17.9 GiB with companions, ~21+ GB free VRAM recommended for 131K context.
Source: [Hugging Face model card](https://huggingface.co/the1905/Muse-Glimmer-1.5-30B-Unbound-NVFP4-GGUF) — createdAt 2026-12-25T16:41:28Z (11:41:28 EST).
Source: [Hugging Face API](https://huggingface.co/api/models/the1905/Muse-Glimmer-1.5-30B-Unbound-NVFP4-GGUF) — createdAt 2026-12-25T16:41:28Z.
Source: [Unbound base API](https://huggingface.co/api/models/nokeepai/Muse-Glimmer-1.5-30B-Unbound) — base createdAt 2026-12-20T19:09:00Z (pre-window).

**Qwen4-35B-A3B-loop-MiMiMo-uncensored-SpeedD3-v2-GGUF — 48-layer Apple Silicon spin** — created 2026-12-25 10:12:59 EST. Jakevin released a 48-layer uncensored MiMiMo GGUF with expert-tied looped layers, a native MTP head, a Q1_0 PLE table and a BF16 vision projector. The two GGUF splits total 18.18 GB, plus a 902.8 MB vision projector, and it runs natively in stock llama.cpp b12973+. On M4 Pro 64 GB, the card reports 509.27 tok/s prefill at 512 tokens and 43.27 tok/s generation at 128 tokens, with MMLU-STEM 74%, ARC-C 93%, MC-400 83.5% and 0/32 refusals. The BF16 base was created at 06:11:27 EST, before the window, so this is a new quant/spin rather than a new base model.
**Why it matters:** It gives Apple Silicon users a larger 48-layer option with MTP and vision, but the uncensored/abliterated variant needs the same moderation caution.
**Local inference:** M4 Pro 64 GB unified memory; 18.18 GB of GGUF splits plus 0.90 GB vision projector, suitable for 24 GB+ Apple Silicon rather than a 16 GB GPU.
Source: [Hugging Face model card](https://huggingface.co/Jakevin/Qwen4-35B-A3B-loop-MiMiMo-uncensored-SpeedD3-v2-GGUF) — createdAt 2026-12-25T15:12:59Z (10:12:59 EST).
Source: [Hugging Face API](https://huggingface.co/api/models/Jakevin/Qwen4-35B-A3B-loop-MiMiMo-uncensored-SpeedD3-v2-GGUF) — createdAt 2026-12-25T15:12:59Z.
Source: [BF16 base API](https://huggingface.co/api/models/Jakevin/Qwen4-35B-A3B-loop-MiMiMo-BF16) — base createdAt 2026-12-25T11:11:27Z (06:11:27 EST, pre-window).

**Gemma-4-26B-A4B MTP D-PACE v3 balanced-65K Q4_0 drafter** — created 2026-12-25 12:39:47 EST. Scientist42 released a 277 MiB lossless MTP drafter for Gemma-4-26B-A4B-it, using a balanced 65,536-row vocabulary map to reduce German out-of-vocabulary rate from 15.23% to 2.73% without increasing VRAM. On a single RTX 3090 24 GB, K=3 gave 1.49x at 128 tokens and 1.25x at 57.3K tokens, with TVD=0 and bit-exact parity in the reported tests. The absolute tok/s figures use a custom llama.cpp fork; stock upstream is slower and has a long-context KV caveat, so use K=3 and draft-KV windowing for contexts above ~28K.
**Why it matters:** This is a small drafter, not a new target model; it can improve speculative decoding on 24 GB NVIDIA cards while preserving the output distribution.
**Local inference:** RTX 3090 24 GB with `unsloth/gemma-4-26B-A4B-it-qat-GGUF` UD-Q4_K_XL; 277 MiB drafter plus an optional 37 MiB sidecar.
Source: [Hugging Face model card](https://huggingface.co/Scientist42/gemma-4-26B-A4B-it-mtp-dpace-v3-bal65k-Q4_0-GGUF) — createdAt 2026-12-25T17:39:47Z (12:39:47 EST).
Source: [Hugging Face API](https://huggingface.co/api/models/Scientist42/gemma-4-26B-A4B-it-mtp-dpace-v3-bal65k-Q4_0-GGUF) — createdAt 2026-12-25T17:39:47Z.

## Inference software and benchmarks

**Unsloth #26555 — Radeon GRPO up to 3x faster with GGUF** — merged 2026-12-25 11:55:29 EST. Unsloth now routes PEFT LoRA layers through one-launch Radeon kernels for models without their own generation code, including Gemma 3/4, Qwen4 and vision models. On Radeon 8060S Linux, Gemma 4 E2B GGUF Q4_K_M GRPO with four 256-token answers dropped from 28.8s to 9.8s (generation 27.2→8.2s); R9700 4-bit improved from ~20.0/20.3s to 16.6/16.9s. RX 9000 was not measured, and the before/after comparison includes a related 16-bit kernel change.
**Why it matters:** This can materially reduce local fine-tuning/RL step time on Radeon, especially GGUF, but the largest gain is author-reported on one card of each type.
**Local inference:** Linux Radeon 8060S gfx1151 and AI PRO R9700; Gemma 4 E2B and other FastModel LoRA workloads; NVIDIA is unaffected.
Source: [Unsloth PR #26555](https://github.com/unslothai/unsloth/pull/26555) — merged 2026-12-25T16:55:29Z (11:55:29 EST).
Source: [GitHub API](https://api.github.com/repos/unslothai/unsloth/pulls/26555) — merged_at 2026-12-25T16:55:29Z.

**Unsloth #26512 — Inkling 2 prompt reading 1.6–2.9x faster on Strix Halo and R9700** — merged 2026-12-25 11:05:15 EST. Unsloth Studio on Linux enables new ROCm prompt kernels for Inkling 2 when the whole model fits on one GPU with F16 KV. With public llama.cpp build b13683-mix-ca6b126, Inkling-2-Mini UD-Q4_K_XL prompt reading rose from 538 to 1,229 tok/s at 8K on 128 GB Strix Halo (2.29x), and from 390 to 1,125 tok/s at 32K (2.89x); R9700 gains were 1.57–1.78x. Writing-step latency stayed essentially flat, and compute buffers shrank substantially.
**Why it matters:** This improves long-prompt prefill on Strix Halo and R9700 without changing decode speed, but requires Linux, a compatible build and the full model on GPU; 16 GB cards keep the old path.
**Local inference:** 128 GB Strix Halo (Ryzen AI Max/gfx1151) and R9700 32 GB; Inkling-2-Mini UD-Q4_K_XL; Linux only, F16 KV, compatible llama.cpp build.
Source: [Unsloth PR #26512](https://github.com/unslothai/unsloth/pull/26512) — merged 2026-12-25T16:05:15Z (11:05:15 EST).
Source: [GitHub API](https://api.github.com/repos/unslothai/unsloth/pulls/26512) — merged_at 2026-12-25T16:05:15Z.

**SGLang #60502 — Mistral Large 5 prefill and draft CUDA graphs** — merged 2026-12-25 11:12:23 EST. SGLang adds text-only breakable prefill CUDA graphs and Sparse MQA draft-extend/multi-step draft graph variants for Mistral Large 5, while retaining eager fallback for multimodal batches. On one NVIDIA B300 SXM6 with FP8 KV, Nano TP1 B=1 TTFT fell from 132.1ms to 44.6ms (3.0x), and B=16 throughput rose from 793 to 3,182 tok/s; MTP3 draft-extend reached 15/15 graph replays. These are author-reported B300 measurements, not consumer-GPU results.
**Why it matters:** It reduces Python launch overhead for Mistral 5 prefill and EAGLE MTP on Blackwell, with multimodal fallback preserved.
**Local inference:** NVIDIA B300 SXM6, Nano TP1 and MTP3 with FP8 KV; no RTX 5060 Ti or AMD benchmark is claimed in this PR.
Source: [SGLang PR #60502](https://github.com/sgl-project/sglang/pull/60502) — merged 2026-12-25T16:12:23Z (11:12:23 EST).
Source: [GitHub API](https://api.github.com/repos/sgl-project/sglang/pulls/60502) — merged_at 2026-12-25T16:12:23Z.

**Unsloth #26616 — NVFP4/MXFP8 experts save as vLLM-readable 16-bit checkpoints** — merged 2026-12-25 12:45:37 EST, 23 seconds before the window closed. Unsloth now writes NVFP4/MXFP8 expert models as ordinary 16-bit checkpoints that vLLM can read, instead of packed tensors with stale quantization metadata. The fix addresses vLLM load failures for NVFP4 and silently wrong answers for MXFP8 after LoRA merge/save, and also corrects related GGUF export. On RTX 5060 Ti with tiny random Qwen3 MoE models, vLLM log-probability error dropped to near zero; full-size models and GGUF files made from these models were not tested.
**Why it matters:** This is a correctness fix for local Blackwell workflows, especially after LoRA merging; it prevents wrong outputs rather than merely improving speed.
**Local inference:** Tested on RTX 5060 Ti 16 GB with tiny Qwen3 MoE models and vLLM 0.36.0; full-size validation remains pending.
Source: [Unsloth PR #26616](https://github.com/unslothai/unsloth/pull/26616) — merged 2026-12-25T17:45:37Z (12:45:37 EST).
Source: [GitHub API](https://api.github.com/repos/unslothai/unsloth/pulls/26616) — merged_at 2026-12-25T17:45:37Z.

**Also noted — Unsloth #26588: NVIDIA DeepSeek V4/V4.1 NVFP4 repos load with their own experts** — merged 2026-12-25 12:44:57 EST. Unsloth fixes loading of NVIDIA's NVFP4 DeepSeek-V4-Flash, V4.1-Flash and V4.1-Flash-1017 repositories by presenting their experts in the original MXFP4 format. This addresses random experts in all 43 layers of V4 and size mismatches in V4.1; eight random experts per repo (72 tensors) were checked against the originals. A full ~429 GB V4.1 repo and a GPU run were not tested.
**Why it matters:** It restores correct loading of NVIDIA's NVFP4 DeepSeek checkpoints, but validation is still limited to tensor checks and small models.
**Local inference:** NVIDIA NVFP4 DeepSeek V4/V4.1 checkpoints on Blackwell; full-size 429 GB V4.1 not validated; no consumer-GPU benchmark.
Source: [Unsloth PR #26588](https://github.com/unslothai/unsloth/pull/26588) — merged 2026-12-25T17:44:57Z (12:44:57 EST).
Source: [GitHub API](https://api.github.com/repos/unslothai/unsloth/pulls/26588) — merged_at 2026-12-25T17:44:57Z.

**Also noted — Ling-3.3-flash serving recipes land in vLLM and SGLang** — vLLM #77850 merged 2026-12-25 08:03:22 EST; SGLang #61528 merged 07:46:54 EST and #61557 merged 10:26:08 EST. The changes add Ling-3.3-flash serving recipes/cookbooks with CSA, block-FP8 weights, 1M context and optional DSpark. SGLang reports 4x GB300 TP4 standard vs DSpark GSM8K 96.66% vs 96.51%, and 1.36x geometric-mean throughput; at 1K input/concurrency 32, aggregate output rose from 1,776 to 2,105.6 tok/s. The model weights were created December 24, so this is an inference-support update, not a new model release.
**Why it matters:** It makes a large multimodal MoE easier to deploy on GB300/H200/B300, but the verified configuration is 4x GB300 TP4; 8x B200/H200 recipes remain unverified in SGLang.
**Local inference:** 4x GB300 TP4 or 8x 141 GB-class GPUs (H200/B200); FP8 weights ~566.7 GB total file size; not a 5060 Ti target.
Source: [vLLM PR #77850](https://github.com/vllm-project/vllm/pull/77850) — merged 2026-12-25T13:03:22Z (08:03:22 EST).
Source: [SGLang PR #61528](https://github.com/sgl-project/sglang/pull/61528) — merged 2026-12-25T12:46:54Z (07:46:54 EST).
Source: [SGLang PR #61557](https://github.com/sgl-project/sglang/pull/61557) — merged 2026-12-25T15:26:08Z (10:26:08 EST).
Source: [Ling-3.3-flash model card](https://huggingface.co/inclusionAI/Ling-3.3-flash) — weights createdAt 2026-12-24T06:30:25Z (pre-window).

**Also noted — VisualJJ adds local Qwen4 coding on 16 GB MacBooks** — Show HN posted 2026-12-25 11:37:16 EST. The author says VisualJJ now integrates local Qwen4-35B-A3B through its Fx harness and Splash inference engine, with sandboxed agent workspaces and no permission prompts. The post reports ~30 tok/s at 128K context using ~10 GB unified memory on M3+ Macs, with UD-IQ2_XXS ~25 GB model files. VisualJJ is free for personal use but not open-source, and these are author-reported results.
**Why it matters:** It is a new app-level route to long-running local coding agents on low-memory Macs, rather than a new inference engine or model release.
**Local inference:** Apple Silicon M3+ 16 GB MacBook; ~10 GB unified memory for the reported setup; UD-IQ2_XXS ~25 GB download.
Source: [Hacker News item 51051134](https://hn.algolia.com/api/v1/items/51051134) — created_at 2026-12-25T16:37:16Z (11:37:16 EST).
Source: [VisualJJ](https://www.visualjj.com/) — product page fetched; local-model support is described in the HN post.

## Coverage notes

- **Verified count:** 10 report units (6 lead + 4 also-noted); no “Just missed the window” footnotes.
- **Ledger dedupe:** 2 candidates suppressed as already reported/repeat missed: LoyalAI/loyal-6gb (reported 2026-12-16) and Apple FLiTo (repeat missed footnote from 2026-12-21).
- Pre-window re-coverage was not counted as new: llm-jp-4.2 base/FP8/GGUF/EAGLE-3 repos (created December 22–23; dataset API checks failed), Veda 0.2.0 (release published December 22), and edama-petit (created December 14; lastModified before the window). Inference Cooperative is shared/cloud infrastructure and is out of scope.
- The Hugging Face createdAt sweep was partial because of the ~40 KB cache cap; targeted model cards and APIs were used to verify the included items. Reddit r/LocalLLaMA returned HTTP 404 on both the anonymous feed and JSON fallback. Several site searches were flaky, and the Tom's sanoTTS QR-code article could not be resolved to a fetchable article URL, so it was not included.
