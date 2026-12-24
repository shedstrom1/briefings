# AI Hardware & Local Models Brief — December 24 Midday

**Window:** 2026-12-24 10:06 EST → 2026-12-24 12:46 EST (previous completed fire → now; new items only)

**TL;DR**
- Loyal Puli 1.5 adds a 7.6 GB TQ1_G GGUF with a required llama.cpp patch, plus an Apple Silicon `puli_mlx.py` runner; M5 Max 48 GB results are 40.7 tok/s for TQ1_G and 54 tok/s for the packed runner.
- SGLang merges Mistral 5 Nano/Flash support and a block-16 FP4 KV-cache path that avoids full-pool dequantization; B300/H200 author benchmarks show large gains.
- vLLM's GLM-5.4 recipe adds H200 FP8 default and Blackwell NVFP4 variants; llama.cpp improves RTX Spark Vulkan memory placement, while Unsloth adds packed NVFP4 GGUF training and an R9700 MTP speedup.

## AI hardware and silicon
No new hardware/silicon event met both the event-date and ledger gates. The Arm Hackintosh/AMD Metal-driver story is footnoted below because its primary publication was six minutes before the window.

## Model releases
**Update on previously reported: Loyal Puli 1.5 adds TQ1_G GGUF and an Apple Silicon runner** — 2026-12-24 10:23–10:29 EST
Loyal added `Loyal-Puli-1.5-30B-TQ1_G.gguf` and `llama.cpp-puli-tq1g.patch` at 10:23:12 EST, then added `puli_mlx.py` for Apple silicon at 10:29:08 EST. TQ1_G is 7.6 GB, retains 99.4% of the 16-bit model's top tokens with mean KL 0.0002, and requires the patch; the standard Q4_K_M–Q8_0 files had appeared earlier and are not counted as new. On an M5 Max with 48 GB, TQ1_G generated 40.7 tok/s and prefilled 771 tok/s; the packed Mac runner generated 54 tok/s with 9.6 GB peak memory.
**Why it matters:** This is a material update to the 10:06 edition's Loyal Puli 1.5 entry: it brings the 27.85B ternary model to a small GGUF and a Mac-native path without unpacking to 16 bits.
**Local inference:** Patched llama.cpp b13449 with CPU/Apple Metal kernels for TQ1_G; `puli_mlx.py` on Apple silicon. The packed runner also supports one CUDA GPU; vLLM requires unpacking and about 56 GB free disk.
Source: Loyal AI GGUF card, TQ1_G commit 2026-12-24T15:23:12Z, https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF
Source: Loyal AI base card, Mac-runner commit 2026-12-24T15:29:08Z, https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B
Source: HF commit API, https://huggingface.co/api/models/LoyalAI/Loyal-Puli-1.5-30B-GGUF/commits/main and https://huggingface.co/api/models/LoyalAI/Loyal-Puli-1.5-30B/commits/main

## Community spins and quantizations
**AtomicChat releases a 58.8 MB Hermes Agent LoRA for Muse Glimmer 1.5 30B** — 2026-12-24 10:20:36 EST (HF createdAt 15:20:36Z; last modified 10:35:20 EST)
AtomicChat trained a rank-32 adapter on 640 scripted English/Russian demonstrations for file and coding tasks. Its six-task pilot was mixed: base and adapter each solved 3/6 but failed different tasks; the 46.2% output-token reduction applies only to three selected reruns, not a general advantage.
**Why it matters:** The adapter is a small local tool-calling option, but the card does not establish a success-rate improvement.
**Local inference:** 58.8 MB GGUF adapter with the 7.95 GB Atomic Chat GGUF base in llama.cpp, or PEFT weights with the BF16 base; trained on one NVIDIA GH200.
Source: AtomicChat HF card/API, createdAt 2026-12-24T15:20:36Z, https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Hermes-Agent-LoRA

## Inference software and benchmarks
**SGLang fuses block-16 FP4 KV-cache decode and row-selective extend** — merged 2026-12-24 10:45:58 EST (#60612)
The change stops dequantizing the entire KV pool on every decode/extend step and instead uses fused Triton decode and active-row gather/dequant kernels. On H200 NVL, the author reports up to 277× decode speedup in a synthetic long-context case and 19.9× cached-prefix extend p50 improvement in a Qwen3-0.6B server test; CUDA graph capture memory fell by 10.38 GB. These are author-reported, workload-specific results, not a general model speedup.
**Why it matters:** FP4-MX KV caches can now scale with active sequence length rather than total pool capacity, reducing memory and latency for long-context serving.
**Local inference:** NVIDIA H200 NVL and B300 SXM6 AC; non-MLA `fp4_mx_block16` pools. E4M3 compressed-QSA and DCP paths remain on existing code.
Source: SGLang PR #60612, merged 2026-12-24T15:45:58Z, https://github.com/sgl-project/sglang/pull/60612

**SGLang adds Mistral 5 Nano and Flash support** — merged 2026-12-24 11:42:12 EST (#60501)
SGLang now supports NemoChonk-Nano-95B-A7B and NemoChonk-Flash-422B-A24B with Nemotron Shortcut reuse, Sparse MQA, MXFP4 routed experts and fused Blackwell kernels, including 1M context and MTP. On B300 SXM6 AC, the author reports Nano TP1 at 402.5 tok/s (614.8 with MTP3) and Flash TP4 at 329.1 tok/s (519.3 with MTP3).
**Why it matters:** This gives self-hosted Mistral 5 users a native SGLang path with Blackwell-specific attention and MoE kernels rather than a generic fallback.
**Local inference:** Nano on one Blackwell GPU (B300 TP1); Flash on four Blackwell GPUs (TP4). Not tested on RTX 5060 Ti or DGX Spark in this PR.
Source: SGLang PR #60501, merged 2026-12-24T16:42:12Z, https://github.com/sgl-project/sglang/pull/60501

**Update on previously reported: vLLM GLM-5.4 recipe adds H200 FP8 and Blackwell NVFP4** — merged 2026-12-24 11:26:46 EST (#77499)
The `glm54` image/recipe now defaults Hopper to `zai-org/GLM-5.4-FP8`, adds 8× H200 TP8, and offers `Inferact/GLM-5.4-NVFP4` on SM100/SM103 with a 529 GB VRAM minimum. On 8× H200, FP8 at concurrency 64 produced 1,386 output tok/s versus 1,215 for MXFP8+Humming and 1,105 for MXFP8+Marlin; FP8 KV increased capacity from 335K to 568K tokens but reduced high-concurrency throughput.
**Why it matters:** This is an update to the previously reported GLM-5.4 deployment recipes, adding a faster Hopper default and a Blackwell quantization option without changing the base model.
**Local inference:** 8× H200 TP8 for FP8; GB200/GB300 TP4 trays for NVFP4, with DFlash2/MTP validation. Datacenter-class, not a consumer-GPU recipe.
Source: vLLM PR #77499, merged 2026-12-24T16:26:46Z, https://github.com/vllm-project/vllm/pull/77499

**llama.cpp improves Vulkan memory placement on RTX Spark** — merged 2026-12-24 10:55:29 EST (#35049)
The Vulkan backend can use GPU-only system memory without host-coherent penalties when device-local memory is exhausted on RTX Spark Windows. With Qwen3.8-27B UD-Q4_K_M, the author reports +11.72% pp512 and +29.71% tg64 on a card with 4 GB dedicated GPU memory. The final edit removed DGX Spark changes after regression measurements, so this is not a DGX Spark fix.
**Why it matters:** Better UMA memory-type selection can improve local inference on RTX Spark/N1X without changing the model.
**Local inference:** RTX Spark Windows/N1X with Vulkan; DGX Spark changes were removed from the final PR.
Source: llama.cpp PR #35049, merged 2026-12-24T15:55:29Z, https://github.com/ggml-org/llama.cpp/pull/35049

**Unsloth enables packed NVFP4 GGUF loading and training for dense models** — merged 2026-12-24 12:35:50 EST (#25997)
The loader now preserves NVFP4 weights instead of converting them to 16-bit, including ModelOpt `.input_scale` handling, merging, saving and GGUF export. On an RTX 3090 with Muse Glimmer 1.5 30B LoRA r=16 at 4,096 tokens/step, NVFP4 took 11.18 s/step with 22.4 GiB peak allocated memory, close to UD-Q4_K_XL's 11.00 s and 21.5 GiB.
**Why it matters:** Dense NVFP4 GGUFs can remain packed during local fine-tuning instead of losing their memory advantage.
**Local inference:** RTX 3090 and CPU; AMD cards, offload_layers and GRPO were not proven in the PR.
Source: Unsloth PR #25997, merged 2026-12-24T17:35:50Z, https://github.com/unslothai/unsloth/pull/25997

**Unsloth adds an R9700 MTP speedup for Qwen3.8-27B** — merged 2026-12-24 11:54:08 EST (#25993)
Studio enables `GGML_HIP_MMVQ_WIDE` and `GGML_HIP_MMVQ_MULTI` for Qwen3.8-27B and matching MTP files on Linux with a gfx1201 card and the whole model resident. Qwen3.8-27B UD-Q4_K_XL on one Radeon AI PRO R9700 improved from 49.9 to 56.1 tok/s on short prompts and 58.2 to 64.6 tok/s in chat, about 11% faster overall.
**Why it matters:** This is a model-specific ROCm kernel path for MTP drafting on a 32 GB Radeon AI card.
**Local inference:** Radeon AI PRO R9700 (gfx1201), Linux, whole model on card; requires llama.cpp after `b13656-mix-852f67f`. Windows, RX 9070 and other quants were not measured.
Source: Unsloth PR #25993, merged 2026-12-24T16:54:08Z, https://github.com/unslothai/unsloth/pull/25993

## Just missed the window
- **Arm Hackintosh with AMD RDNA3 Metal driver and LLM benchmarks** — published 2026-12-24 09:00 -0600 = 10:00 EST, six minutes before the window; HN re-surfaced it at 10:42 EST, which does not make the event in-window. Jeff Geerling's Thelio Astra/Ampere Altra Max setup uses the custom Windfall Metal driver for AMD RDNA3; an RX 580 on a Pi 5 beat the base M4 Mac mini on smaller LLMs such as Llama 3.2 3B, and an RX 6700 XT in the Astra beat an M4 Pro in Metal compute. **Local inference:** custom Arm macOS + AMD Metal driver; llama-bench also covered Qwen4 35B A3B. Source: Jeff Geerling article, https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/; RSS timestamp, https://www.jeffgeerling.com/rss.xml; HN re-coverage, https://news.ycombinator.com/item?id=51039008

## Coverage notes
- **Verified:** 8 in-window report units (6 new + 2 updates), each with an in-window commit, merge or HF upload timestamp. One additional pre-window footnote is not counted.
- **Ledger dedupe:** 8 candidates suppressed as already reported/repeat-missed; 2 were reported as updates (Loyal Puli 1.5 and GLM-5.4), and 6 were re-coverage/repeat-missed exclusions (Muse Glimmer base, Qwen4 base, NemoChonk base, Hy4.1 base, Ollama v0.40.26-rc1, SGLang v1.0.1).
- **Dead ends/limits:** Reddit anonymous feed returned HTTP 404 on doctor and search. HF global API sweeps were partial because of the 40 KB cache cap; targeted official-org and community-author sweeps were used. HN GPU/local-LLM results were walked; no additional in-scope item passed the gate. TechPowerUp's JUPITER outage and chip-tool import stories, Tom's Hardware/Register/ServeTheHome items, and vendor newsrooms had no new in-scope event in this window. Web search had intermittent DDGS timeouts with paid fallback.
