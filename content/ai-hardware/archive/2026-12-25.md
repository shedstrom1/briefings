# AI Hardware & Local Models Brief — December 25, 2026, 07:46 EST

Window: **2026-12-24 17:46 EST → 2026-12-25 07:46 EST** (end exclusive; UTC 2026-12-24T22:46Z → 2026-12-25T12:46Z). New items only; the underlying event date governs, not a later article or repost.

## TL;DR

- **vLLM v0.36.0** published with Qwen4 MoE support across NVIDIA, ROCm and Intel XPU, DGX Spark recipes, FP8/NVFP4 KV-cache paths, and large Hopper/ROCm decode gains.
- **Unsloth #26470** reports 3–8× faster DeepSeek-V4.1 generation on an RTX 4090, but the measurement uses a reduced 8-layer/16-expert LoRA configuration, not the full 384-expert model.
- **local-inference-lab Flare BVT33 PAIR8K 2.60bpw** is a new full-384-expert DeepSeek-V4.1-Flash quant for 2× RTX PRO 6000 96GB systems, requiring the Flare runtime.
- **SGLang #61143** adds FP8 vision-encoder quantization across VLM families, with measured memory and throughput gains on RTX PRO 6000 96GB.
- **13 verified events** are included (4 lead + 9 also-noted). No new AI hardware/silicon item was verified inside the window.

## Inference software and benchmarks

**vLLM v0.36.0 — broad hardware support and decode performance** — published 2026-12-25 05:21:27 EST. The stable release contains 1,055 commits from 427 contributors (107 new). It adds Qwen4 MoE support across NVIDIA, AMD ROCm and Intel XPU with NVFP4 and DGX Spark recipes; native FP8-KV attention on Hopper SM90; NVFP4 KV cache; and the CAKE attention backend. Release notes report +11.8–12.0% end-to-end throughput for GLM-5.3-Flash specialized decode on Hopper, 1.1–3.4× end-to-end throughput for Humming WNA16 linear, and ~3× faster exact Triton top-k/top-p sampling. ROCm 10.1 moves to PyTorch 2.14 and AITER 0.1.31.post1, with Qwen4 persistent FlyDSL monokernel decode/MTP and RDNA INT8 `lm_head` quantization. Legacy `gptq_gemm`/`ExllamaLinearKernel` are replaced by Humming, the gRPC Render service is removed, and combining EPLB with LoRA now fails fast at startup.
**Why it matters:** This is a broad local-inference platform update, not just a model bump: it changes which GPUs, CPUs and quantization paths are available and includes DGX Spark/GB10-oriented recipes.
**Local inference:** CUDA 13.2, ROCm 10.1, Intel XPU and CPU builds are provided. Relevant targets include DGX Spark/GB10, RTX/Blackwell and Hopper H100 systems, AMD MI350/MI355 and RDNA cards, Intel Arc Pro B70, and CPU-only deployments; model VRAM fit depends on the selected model and quantization.
Source: [vLLM v0.36.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) — published 2026-12-25T10:21:27Z (05:21:27 EST).
Source: [GitHub release API](https://api.github.com/repos/vllm-project/vllm/releases/tags/v0.36.0) — `published_at` 2026-12-25T10:21:27Z; `prerelease: false`.

**Unsloth #26470 — DeepSeek-V4.1 generation 3–8× faster in the tested configuration** — merged 2026-12-25 07:28:36 EST. On an RTX 4090, Unsloth reports 3× faster generation at 128 new tokens and 8× at 512 new tokens: a four-answer test moved from 8.9s to 2.85s at 128 tokens and from 80.4s to 10.35s at 512 tokens; GRPO with four 256-token answers moved from 23.6s to 5.2s. The measurement uses DeepSeek-V4.1-Flash cut to 8 real layers and 16 of 384 experts with LoRA, after compilation; the full 384-expert model and other GPUs were not tested.
**Why it matters:** The gain comes from CUDA-graph and KV-cache work that reduces Python launch overhead, so it is relevant to local generation and RL, but it should not be read as a full-model benchmark.
**Local inference:** Tested on Linux with an RTX 4090 24GB and a reduced DeepSeek-V4.1-Flash LoRA configuration; full-model and non-NVIDIA results remain unverified.
Source: [Unsloth PR #26470](https://github.com/unslothai/unsloth/pull/26470) — merged 2026-12-25T12:28:36Z (07:28:36 EST).

**SGLang #61143 — FP8 vision-encoder quantization across VLM families** — merged 2026-12-24 18:45:00 EST. On a single RTX PRO 6000 96GiB running Qwen3.6-35B-A3B with FP8 KV cache and a 65K context, the change reduces static weights by 410MiB per rank and increases KV capacity by 42,188 tokens. Isolated ViT latency falls from 57.90ms to 50.67ms per image at batch size 1 (−12.5%), while end-to-end request throughput rises 2.1–7.3% depending on the model; accuracy is 111/120 versus 112/120 for BF16. An escape hatch retains BF16 vision weights.
**Why it matters:** It reduces vision-encoder memory pressure and improves VLM throughput on Blackwell without requiring a new model checkpoint.
**Local inference:** Measured on one RTX PRO 6000 96GB with Qwen3.6-35B-A3B; the PR supports FP8 vision quantization across VLM families, with BF16 fallback.
Source: [SGLang PR #61143](https://github.com/sgl-project/sglang/pull/61143) — merged 2026-12-24T23:45:00Z (18:45:00 EST).

**Also noted — llama.cpp #32486: Xe2 deep-context decode arms** — merged 2026-12-24 19:07:05 EST. The SYCL change adds F16-KV and re-tiled Q8_0 decode arms for `fattn-dpas` on Xe2. On an Arc Pro B70 at 131K context, Q8_0 decode rises from 18.24 to 20.08 tok/s (+10.1%) and F16 from 14.63 to 15.96 tok/s (+9.1%); the Thomson MoE case improves 20.2% for Q8_0 and 61.9% for F16, while prefill is unchanged. The path is environment-gated and the default is unchanged.
**Why it matters:** It improves long-context decode on Intel Arc Pro B70/B60-class hardware without changing the default backend.
**Local inference:** Arc Pro B70/B60, Qwen3.8-27B UD-Q4_K_XL and Thomson-1.0-Small at 131K context; SYCL environment required.
Source: [llama.cpp PR #32486](https://github.com/ggml-org/llama.cpp/pull/32486) — merged 2026-12-25T00:07:05Z (2026-12-24 19:07:05 EST).

**Also noted — llama.cpp #35708: SYCL SOFT_MAX correctness fix** — merged 2026-12-24 22:55:44 EST. The fix corrects the local-memory size calculation in SYCL SOFT_MAX, which could produce wrong results for row widths including 496 and 1000 on Arc Pro B70/B580. The PR adds extra tests; 251/251 pass with the fix, while the master branch fails the new cases.
**Why it matters:** This is a correctness fix for Intel Arc local inference, not a performance feature; it prevents silent numerical errors in affected SYCL workloads.
**Local inference:** Arc Pro B70/B580 with the SYCL backend; affected row widths include 496 and 1000.
Source: [llama.cpp PR #35708](https://github.com/ggml-org/llama.cpp/pull/35708) — merged 2026-12-25T03:55:44Z (2026-12-24 22:55:44 EST).

**Also noted — Unsloth #26398: unpacked GGUF models load faster** — merged 2026-12-25 06:11:15 EST. Unsloth decodes weights in large pieces on the CPU or GPU where available. Llama 3.2 1B Q4_K_M CPU load times fall from 12.5/10.9s to 7.1/6.1s on Linux and from 23.9/22.0s to 11.8/12.8s on Windows; RTX 4090 load falls from 8.2s to 4.3s when decoded on the card, or to 5.7s on CPU. Qwen3 1.7B falls from 9.8s to 4.2s on the card, with identical hashes across 23 GGUF types.
**Why it matters:** Faster loading reduces startup time for local GGUF workflows without changing model weights or peak GPU memory.
**Local inference:** CPU and RTX 4090, especially small GGUF models such as Llama 3.2 1B and Qwen3 1.7B.
Source: [Unsloth PR #26398](https://github.com/unslothai/unsloth/pull/26398) — merged 2026-12-25T11:11:15Z (06:11:15 EST).

**Also noted — Unsloth #26399: Radeon GGUF training 12–13% faster per step** — merged 2026-12-25 06:13:05 EST. Packing a model loaded from GGUF reduces training time per step by 12–13% on Radeon: Radeon 8060S improves from 396ms to 344ms and R9700 from 484ms to 427ms in the reported Qwen3-0.6B Q4_K_M SFT test. NVIDIA T4 also improves, but the headline gain is for Radeon.
**Why it matters:** It makes local fine-tuning from GGUF checkpoints more practical on Radeon hardware.
**Local inference/training:** Radeon 8060S gfx1151 and AI PRO R9700, Qwen3-0.6B Q4_K_M SFT.
Source: [Unsloth PR #26399](https://github.com/unslothai/unsloth/pull/26399) — merged 2026-12-25T11:13:05Z (06:13:05 EST).

**Also noted — Unsloth #26341: Qwen4 on 8GB NVIDIA cards writes 8–29% faster** — merged 2026-12-25 02:49:48 EST. On Linux with 8GB NVIDIA cards and 64GB RAM, Qwen4-35B-A3B UD-IQ3_XXS writing improves 1.08× on PCIe 3 x16 and 1.29× on PCIe 4 x16; prompt reading improves 1.13–1.28×. First token after a short prompt is 50–110ms later, and the expert cache falls from 4.1GB to 2.9GB.
**Why it matters:** It improves small-GPU local inference and reduces expert-cache memory, although the first-token latency tradeoff should be considered for interactive use.
**Local inference:** Linux, 8GB NVIDIA cards, 64GB RAM, Qwen4-35B-A3B UD-IQ3_XXS; Windows, Radeon and other quant types were not tested.
Source: [Unsloth PR #26341](https://github.com/unslothai/unsloth/pull/26341) — merged 2026-12-25T07:49:48Z (02:49:48 EST).

## Community spins and quantizations

**local-inference-lab Flare BVT33 PAIR8K 2.60bpw — update on previously reported DeepSeek-V4.1-Flash-1214** — HF created 2026-12-25 02:06:41 EST. This is a 2.600bpw BVT v3.3 PAIR8K package with all 384 routed experts and vision, totaling 372.64GiB. On 2× RTX PRO 6000 96GB (gb202-tp2-dcp2), it reports 4.31M KV tokens, 31.8K–32K prefill, and 403.9–408.1 tok/s coding average; OOD15 KL is 0.02582 with top-1 93.12%, and the 82/82 soak passed. Non-DCP results are 421.5–426.2 tok/s. It requires the Flare runtime and is not a Transformers, vLLM, SGLang or llama.cpp package.
**Why it matters:** This is a new extreme-compression tier for the previously reported DeepSeek-V4.1-Flash-1214, aimed at multi-GPU Blackwell local inference rather than a 16GB single-GPU setup.
**Local inference:** 2× RTX PRO 6000 96GB SM120 with Flare ≥0.7.7/0.7.8 and DCP=2; 372.64GiB package, so not a 5060 Ti 16GB target.
Source: [Hugging Face model card](https://huggingface.co/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE-BVT33-PAIR8K-2.60bpw) — createdAt 2026-12-25T07:06:41Z (02:06:41 EST).
Source: [Hugging Face API](https://huggingface.co/api/models/local-inference-lab/DeepSeek-V4.1-Flash-1214-FLARE-BVT33-PAIR8K-2.60bpw) — createdAt 2026-12-25T07:06:41Z.

**Also noted — Neutrino-2 Pascal CUDA port** — repository created 2026-12-25 00:43:16 EST; HN submission 01:08:54 EST. The unofficial `sameer-manek/neutrino2-pascal-cuda` repo adds CUDA kernels for Neutrino-2 on a GTX 1080 Ti 11GB at 150W. It reports 46 tok/s without drafting, about 50 tok/s for prose and 60–70 tok/s for code with drafting, 128K context, and 9.0GB GPU memory; a 122K-token prompt generated at 20.9 tok/s with 252 tok/s prefill. Q8_0 KV cache uses 1,470MiB at 64K versus 2,768MiB for F16, with KL 0.0035 versus 0.0031. The base Neutrino-2 model was created on December 23, so this is a new port, not a new base-model release.
**Why it matters:** It shows a path to run the compressed Neutrino-2 model on older Pascal cards, but it is experimental and requires Linux, CUDA 12 and custom kernels.
**Local inference:** GTX 1080 Ti 11GB at 150W, 16GB RAM, Ubuntu 26.04; unofficial and not production-ready.
Source: [GitHub repository](https://github.com/sameer-manek/neutrino2-pascal-cuda) — createdAt 2026-12-25T05:43:16Z (00:43:16 EST).
Source: [Hacker News item 51046629](https://news.ycombinator.com/item?id=51046629) — submitted 2026-12-25T06:08:54Z (01:08:54 EST).

**Also noted — Hynt Qwen3-ASR-Enhanced-0.6B** — HF created 2026-12-25 05:10:43 EST. This 782.4M-parameter BF16 fine-tune (1.56GB file) is trained on 30 languages. It reduces non-speech hallucination from 43.09% to 1.45%, improves Vietnamese WER from 11.88 to 9.07 and CER from 7.18 to 5.73, and changes the average WER across the other 29 languages from 23.84 to 23.38. Training was one epoch on a single RTX 3090 24GB for about a week.
**Why it matters:** The large hallucination reduction is useful for local ASR on silence and noise, while the multilingual average changes only modestly.
**Local inference:** Small ASR model suitable for CPU/edge deployment or a 24GB GPU; base architecture is Qwen3-ASR-0.6B.
Source: [Hugging Face model card](https://huggingface.co/hynt/Qwen3-ASR-Enhanced-0.6B) — createdAt 2026-12-25T10:10:43Z (05:10:43 EST).
Source: [Hugging Face API](https://huggingface.co/api/models/hynt/Qwen3-ASR-Enhanced-0.6B) — createdAt 2026-12-25T10:10:43Z.

**Also noted — mradermacher Infinite-Horizon-26B-A4B-i1-GGUF** — HF created 2026-12-25 06:21:58 EST. This is a new imatrix GGUF ladder for the pre-window Sorihon/Infinite-Horizon-26B-A4B base (created 2026-12-23 18:38:40 EST), not a new base-model release. The 26B Gemma4 merge has IQ1_M through Q6_K tiers, a 262K context, and a separate vision `mmproj` in the static repository. Reported file sizes include IQ3_XXS 11.7GB, Q4_K_M 17.3GB and Q6_K 23.3GB.
**Why it matters:** It gives local users a new quantization ladder for a 26B merge, with small tiers that can fit 16GB-class systems and larger tiers for 24GB+ cards.
**Local inference:** IQ3_XXS 11.7GB fits a 16GB-class GPU; Q4_K_M 17.3GB needs 24GB or offload; Q6_K 23.3GB needs 24GB+.
Source: [Hugging Face quant repository](https://huggingface.co/mradermacher/Infinite-Horizon-26B-A4B-i1-GGUF) — createdAt 2026-12-25T11:21:58Z (06:21:58 EST).
Source: [Base model API](https://huggingface.co/api/models/Sorihon/Infinite-Horizon-26B-A4B) — createdAt 2026-12-23T23:38:40Z (pre-window).

## Model releases

**Also noted — Heronetic 1 Nano Preview** — HF created 2026-12-24 21:50:43 EST; release article dated December 24. Heronetic 1 Nano Preview is a 218.1M-parameter base model with 37.0M weights multiplied per token, 16 layers, 2,048-token context and a 440MB weights file. It uses DeepEmbed and n-gram tables, was pretrained on 20B positions (approximately 50B tokens), and reports HellaSwag 35.48, ARC-Easy 45.45, PIQA 63.66 and Intelligence Index v1 18.45. It is Apache-2.0, but requires `trust_remote_code=True`; it is a base preview with no post-training and quantized versions coming soon.
**Why it matters:** Most parameters sit in embedding tables, which may enable low-latency or edge inference, but this is a small preview rather than a chat-tuned model.
**Local inference:** 440MB BF16 file, suitable for CPU or a small GPU with 2K context; no GGUF quantization is available yet.
Source: [Hugging Face model card](https://huggingface.co/Heronetic/heronetic-1-nano-preview) — createdAt 2026-12-25T02:50:43Z (2026-12-24 21:50:43 EST).
Source: [Heronetic release article](https://heronetic.com/articles/heronetic-1-nano-preview/) — December 24, 2026.

## AI hardware and silicon

No new AI hardware/silicon item was verified inside the window. The GMKtec CES tease was timestamped exactly at the 07:46 EST end boundary and was not counted under the end-exclusive window.

## Coverage notes

- **Verified count:** 13 report units (4 lead + 9 also-noted); no “Just missed the window” footnotes.
- **Ledger dedupe:** 4 discovery candidates were suppressed as already reported: STH iMac M6 24GB, FEVM FNPH1 retail, Tom’s memory-LTA re-coverage, and the MINIX EU738 repeat missed footnote. No additional repeat missed footnotes were used.
- The Cerebras lawsuit was not counted because the complaint is dated December 22, before the window; the in-window Tom’s Hardware article does not pull the underlying event into the window.
- `EmberSprix/SecOps-Agent-35B-A3B-GGUF` was excluded because its model card embeds remote download-and-execute chat-template content. BeaverAI/Amuse-Glummer-30B-v1g-GGUF, moegago/oogway-46b-a7b and verycoololiver/8GB had no model card and were not verified.
- Reddit r/LocalLLaMA returned HTTP 404 on both RSS and JSON fallback. AMD’s newsroom was cookie-walled; NVIDIA, Intel, Qualcomm and Apple newsrooms showed no in-window announcements. ServeTheHome’s WP API returned no posts in the window, and llm-stats returned 404 content.
- The Hugging Face `createdAt` sweep was partial because of the 40KB cache cap: 1,487 unique records were parsed, including 1,430 created in-window; targeted model cards and APIs were used to verify leads.
