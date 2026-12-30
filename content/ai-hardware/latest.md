# AI Hardware & Local Models Brief — 2026-12-30 07:46 EST

Window: **2026-12-29 17:46 EST → 2026-12-30 07:46 EST** (previous completed fire; scheduled 17:45/07:45 slots). New items only; the underlying event date governs.

## TL;DR

- **Frore AirJet Mini G3 / PAK 5C-G3** brings solid-state active cooling to thin AI notebooks and edge devices: 10 W at 24 dBA for Mini G3 and 60 W at 32 dBA for the PAK module.
- **SK Hynix’s €6.53B ($6.94B) ASML DUV order** secures lithography capacity over two years through 2028 for AI-driven memory production.
- **Ollama now ships CUDA machine code**, cutting cold starts to seconds on DGX Spark, Jetson AGX Thor and RTX PRO 6000 while shrinking installers.
- **GPU Pipeline v0.4.0** adds model chaining, cancellation and memory-pressure controls for Apple Silicon; vLLM, SGLang, TensorRT-LLM, llama.cpp and Unsloth also landed hardware-specific inference improvements.

## AI hardware and silicon

**Frore AirJet Mini G3 and PAK 5C-G3 target silent, sustained AI notebooks**

Event date: 2026-12-30 06:26 EST (PR Newswire); TechPowerUp followed at 06:58 EST.

Frore’s Mini G3 measures 27 × 41.5 × 2.75 mm and removes 10 W of heat at 24 dBA with 2,000 Pa back pressure (over 10× a fan). The accompanying PAK 5C-G3 is a 112 × 68 × 11.2 mm self-contained module rated for 60 W at 32 dBA. Frore says the first ultra-thin notebooks using Mini G3 will arrive at CES 2027; the release also demonstrates LiquidJet cooling for a 2,300 W NVIDIA Rubin and LiquidJet Diamond at 770 W/cm² with up to 22 °C lower GPU-die temperature.

**Why it matters:** sustained agentic/local inference needs thermal headroom, not just a fast SoC. Solid-state cooling can keep thin, fanless designs from throttling under sustained workloads.

**Local inference:** targets ultra-thin AI notebooks, mini-PCs, tablets and edge-AI devices; this is a thermal platform, not model weights.

Source: Frore Systems / PR Newswire, “Frore Systems Unveils AirJet Mini G3, Unleashing Performance for Ultra-Thin, Silent AI Notebooks,” 2026-12-30 06:26 ET — https://www.prnewswire.com/news-releases/frore-systems-unveils-airjet-mini-g3-unleashing-performance-for-ultra-thin-silent-ai-notebooks-302976190.html  
Source: TechPowerUp, same announcement, 2026-12-30 06:58 EST — https://www.techpowerup.com/356257/frore-systems-unveils-airjet-mini-g3-unleashing-performance-for-ultra-thin-silent-ai-notebooks

**SK Hynix commits €6.53B to ASML DUV capacity through 2028**

Event date: 2026-12-30 regulatory filing; Reuters syndicated copy timestamped 05:32 EST.

SK Hynix agreed to buy DUV lithography equipment from ASML for €6.53B ($6.94B; BusinessKorea calculates 9.3135 trillion won) over roughly two years, with installment payments as each tool arrives and final delivery scheduled for 2028-12-31. The amount includes machinery, installation and modification work. Reuters says the capacity expansion supports AI data-center chips and a new Yongin factory planned for early next year; an Omdia analyst cited by Reuters estimates the purchase covers about 200,000 wafers/month.

**Why it matters:** this is a memory-supply and lithography lead-time story, not a consumer GPU launch. It affects HBM/server-DRAM capacity and the hardware roadmap behind AI inference clusters.

**Local inference:** data-center memory and lithography supply rather than a local device; relevant to workstation/rack inference planning and HBM/server-DRAM availability.

Source: SK hynix Inc., Form 6-K, “Decision on Acquisition of Property, Plant and Equipment,” decision date 2026-12-30 — https://www.sec.gov/Archives/edgar/data/2120882/000119312526513909/d525747d6k.htm  
Source: SK Hynix DART tangible-asset acquisition filing, 2026-12-30 — https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261230801171  
Source: Reuters, “SK Hynix to buy $6.9 billion worth of DUV chipmaking tools from ASML,” 2026-12-30 (ET timestamp confirmed via syndicated copy at 05:32 EST) — https://www.reuters.com/business/autos-transportation/sk-hynix-buy-69-billion-worth-duv-chipmaking-tools-asml-2026-12-30/
Source: BusinessKorea, “SK hynix to Acquire 9.3-Trillion-Won ASML DUV Equipment,” 2026-12-30 — https://www.businesskorea.co.kr/news/articleView.html?idxno=285021  
Source: Chosun Biz, “SK hynix to buy 9.3 trillion won in DUV equipment from ASML,” 2026-12-30 — https://biz.chosun.com/en/en-it/2026/12/30/HNPSE6I4BRB5RMQ5O3QGJGBTTI/

## Model releases

**Rai-150M-Base: a small open-weight Romanian/English base preview**

Event date: Hugging Face `createdAt` 2026-12-30 07:29:53 EST (12:29:53 UTC).

Rai-150M-Base is a 150M-body, 239.9M-total-parameter dense Qwen3 checkpoint with tied 96k embeddings, trained from scratch on 3.0B reference tokens in about 6.4 hours on one H100 SXM. It is Apache-2.0 and explicitly a raw next-token predictor for completion and BPB/perplexity auditing, not an instruction-following chat model; BF16 safetensors and a quantized ONNX file are included.

**Why it matters:** a genuinely small from-scratch research checkpoint for language-model audits and edge experiments, rather than another large closed API release.

**Local inference:** approximately 0.48 GB BF16 or the smaller ONNX artifact; runs on CPU or a small GPU. The instruct chat version is a separate future release.

Source: Hugging Face model card and API metadata, “Rai-150M-Base,” created 2026-12-30 07:29:53 EST — https://huggingface.co/rai-llm/rai-150m-base and https://huggingface.co/api/models/rai-llm/rai-150m-base

**Update on previously reported GLM-5.4: native vLLM support merged**

Event date: vLLM PR #77220 merged 2026-12-29 23:06 EST (2026-12-30 04:06 UTC).

The PR adds GLM-5.4’s middle-block architecture, DSA sparse MLA, vision encoder and MTP head, plus native MXFP8 checkpoint loading, FlashInfer sparse MLA with NVFP4 KV, specialized TP decode, PCP/DCP and pipeline-parallel prefill, NIXL xPyD/Mooncake Store support and MegaMoE for DP+EP. This is serving support for the already-reported GLM-5.4 family, not a new weights release.

**Why it matters:** it makes the existing large MoE usable on supported serving stacks with quantized KV and disaggregated-serving options.

**Local inference:** supported serving clusters; the PR does not state a single-consumer-GPU VRAM requirement.

Source: vLLM PR #77220, merged 2026-12-30 04:06 UTC — https://github.com/vllm-project/vllm/pull/77220 and https://api.github.com/repos/vllm-project/vllm/pulls/77220

## Community spins and quantizations

**Update on previously reported Uni-Merge 10-in-1: NVFP4 + FP8 PLE**

Event date: Hugging Face `createdAt` 2026-12-30 07:38:08 EST (12:38:08 UTC).

IteraCompute’s compressed-tensors NVFP4 W4A16 plus FP8-E4M3 PLE build reduces the inclusionAI Uni-Merge artifact from 105.84 GiB to 41.93 GiB: 22.86 GiB of GPU weights and a 19.07 GiB FP8 PLE table. It preserves vision, MTP, MoE routers, shared-expert gates, DeltaNet state gates, embeddings, lm_head and norms in BF16. The card reports 20.477 dB mean reconstruction SQNR and SHA256/NaN/Inf checks, but explicitly leaves downstream coding, agentic and multimodal quality for validation in the target vLLM/SGLang runtime.

**Why it matters:** it makes a 57B-class merged MoE more feasible on workstation GPUs without pretending the quantization is quality-neutral.

**Local inference:** card targets one 32 GB RTX 5090 or 48 GB workstation GPU, or 24 GB with host PLE offload; use a runtime that supports compressed-tensors NVFP4 and PLE.

Source: IteraCompute model card and API metadata, created 2026-12-30 07:38:08 EST — https://huggingface.co/IteraCompute/Uni-Merge-Qwen4-35B-A3B-General-10in1-NVFP4 and https://huggingface.co/api/models/IteraCompute/Uni-Merge-Qwen4-35B-A3B-General-10in1-NVFP4  
Source: upstream inclusionAI Uni-Merge card — https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1

**Update on previously footnoted DT-OCR-1.0: static and iMatrix GGUF ladders**

Event date: static GGUF `createdAt` 2026-12-30 07:11:19 EST; i1 GGUF `createdAt` 07:19:11 EST.

The 853M/0.8B Qwen3.5 OCR vision-language model now has static Q8_0 (0.81 GB), Q6_K (0.69 GB), Q5_K_M (0.64 GB) and Q4_K_M (0.60 GB) files plus a 0.12 GB mmproj. The separate i1 ladder provides IQ4_NL (0.58 GB), IQ4_XS (0.57 GB) and IQ3_M (0.52 GB). Both are Apache-2.0 and intended for Ollama, llama.cpp, LM Studio, Jan and Open WebUI. These are new quantization tiers for the previously footnoted base model, not a new base-model release.

**Why it matters:** sub-1 GB local OCR/document parsing is practical on small GPUs and edge devices for offline text, table and formula extraction.

**Local inference:** roughly 0.5–0.8 GB of weights plus mmproj and KV-cache headroom; suitable for small-GPU or CPU/edge inference.

Source: GGUFVault static card and API metadata, created 2026-12-30 07:11:19 EST — https://huggingface.co/ggufvault/DT-OCR-1.0-GGUF and https://huggingface.co/api/models/ggufvault/DT-OCR-1.0-GGUF  
Source: GGUFVault i1 card and API metadata, created 2026-12-30 07:19:11 EST — https://huggingface.co/ggufvault/DT-OCR-1.0-i1-GGUF and https://huggingface.co/api/models/ggufvault/DT-OCR-1.0-i1-GGUF  
Source: upstream DT-OCR-1.0 card — https://huggingface.co/inclusionAI/DT-OCR-1.0

**Netprojects Gemma 4 26B-A4B LayerFit TCQ MLX 4-bit**

Event date: Hugging Face `createdAt` 2026-12-30 04:43:01 EST (09:43:01 UTC).

This is a 4-bit MLX build for Apple Silicon with a 14.4 GB download and a 13.3 GB/12.34 GiB text model; experts are 4 bits and the whole text model averages 4.20 bits, while the vision tower stays BF16. The author reports KL 0.0432, 92.8% same-next-token agreement, GSM8K 192/200, and on an M5 Max 128 GB machine 115–126 output tok/s and 1,232–3,843 prompt tok/s with 16.4 GB peak memory at a 4,096-token prompt. It requires MLX-VLM or oMLX with trust-remote-code enabled; it is not an LM Studio/Ollama/llama.cpp package.

**Why it matters:** it brings a multimodal MoE to Apple Silicon through a custom decoder, but the headline metrics are author-run and need independent validation.

**Local inference:** Mac with 24 GB or more unified memory recommended; measured on M5 Max 128 GB with 16.4 GB peak at 4K context.

Source: Netprojects model card and API metadata, created 2026-12-30 04:43:01 EST — https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-4bit and https://huggingface.co/api/models/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-4bit

**MiniCPM5-15B-A2.5B FITQ2 3.5bpw**

Event date: Hugging Face `createdAt` 2026-12-30 06:30:02 EST (11:30:02 UTC).

This FITQ2 checkpoint of openbmb/MiniCPM5-15B-A2.5B has an effective 3.66 bpw and 6.669 GiB of GPU weights (7.168 GB on disk), with native TP=1/TP=2 compatibility. The author reports forward KLD 0.02489, top-1/top-5 token match of 94.90%/99.92%, 0.0517% high-confidence flips and perplexity moving from 3.172 to 3.185; `fitq verify` passed 13,382 tensors across seven source files.

**Why it matters:** it is a compact MoE quantization with a detailed integrity and evaluation receipt, useful where a FITQ-compatible loader is available.

**Local inference:** about 6.67 GiB of GPU weights plus KV/runtime overhead; the card’s total-memory buckets are approximately 9.5–10 GB, so a small workstation GPU or host-offload setup is the target.

Source: delirious6423 model card and API metadata, created 2026-12-30 06:30:02 EST — https://huggingface.co/delirious6423/MiniCPM5-15B-FITQ2-3.5bpw and https://huggingface.co/api/models/delirious6423/MiniCPM5-15B-FITQ2-3.5bpw

## Inference software and benchmarks

**GPU Pipeline v0.4.0 adds multi-step local inference to Apple Silicon**

Event date: stable v0.4.0 published 2026-12-30 02:44:59 EST (07:44:59 UTC); v0.3.3 was published earlier in this window at 2026-12-29 23:02:19 EST. Show HN submission 51114539 was posted at 2026-12-29 23:51:47 EST.

v0.4.0 (build 5) adds local discovery of GGUF, MLX and Core ML entries, model chaining under one request ID, cancellation from Python or Swift for queued jobs and active chains, and memory-pressure monitoring that can pause new loads and resume or time out waiting jobs. The signed/notarized installer requires macOS 14 or later on Apple Silicon. The README’s M4 Max scheduler benchmarks report 120 requests in 25.61 s versus 50.35 s FIFO (model loads 84→40, 1.97×), and 200 jobs across five models in 96.03 s versus 197.35 s (2.05×); these are scheduling results with real models and synthetic workloads, not general token-throughput claims.

**Why it matters:** fewer model reloads and explicit multi-step job control are directly useful for local agent pipelines on one Mac.

**Local inference:** Apple Silicon M4 Max/M5-class Macs, macOS 14+, using llama.cpp Metal or MLX; the current service keeps one model runtime resident at a time.

Source: GPU Pipeline v0.4.0 release and API metadata, published 2026-12-30 07:44:59 UTC — https://github.com/allengeer/gpupipeline/releases/tag/v0.4.0 and https://api.github.com/repos/allengeer/gpupipeline/releases/tags/v0.4.0  
Source: GPU Pipeline README — https://github.com/allengeer/gpupipeline  
Source: Hacker News Show HN 51114539, 2026-12-29 23:51:47 EST — https://news.ycombinator.com/item?id=51114539

**Ollama ships precompiled CUDA machine code, slashing cold starts**

Event date: PR #21027 merged 2026-12-29 17:49:49 EST (22:49:49 UTC).

CUDA 12’s duplicated kernels and CUDA 13’s PTX-JIT kernels now ship as machine code. The Linux x64 download is 343 MB smaller and the Windows installer 287 MB smaller; the first CUDA 13 start on an RTX 4060 Ti drops from 50 seconds to 3 seconds. On DGX Spark, `qwen3.5:2b` model load falls from 32.77 s to 2.64 s and first request from 51.17 s to 3.08 s. Jetson AGX Thor `qwen2.5:0.5b` load falls from 36.72 s to 2.19 s and first request from 93.70 s to 2.45 s; RTX PRO 6000 Blackwell load falls from 32.91 s to 2.02 s and first request from 83.65 s to 2.13 s. The PR reports identical generated text and embeddings and unchanged steady-state inference speed; the 81 GB `qwen3.5:122b-a10b` model was not benchmarked.

**Why it matters:** cold-start JIT compilation is a real tax on DGX Spark, Jetson, Blackwell workstations and consumer cards, and this removes it without changing steady-state throughput.

**Local inference:** DGX Spark GB10, Jetson AGX Thor/Orin, RTX PRO 6000 Blackwell Server Edition, and the RTX/Pascal/Maxwell cards explicitly tested in the PR.

Source: Ollama PR #21027, merged 2026-12-29 22:49:49 UTC — https://github.com/ollama/ollama/pull/21027 and https://api.github.com/repos/ollama/ollama/pulls/21027

**vLLM enables DFlash2 Triton kernels on Intel XPU**

Event date: PR #72147 merged 2026-12-30 06:36:54 EST (11:36:54 UTC).

The PR routes `grouped_conv` and `score_edges` to Triton on Intel XPU instead of falling back to Python implementations. On an Intel Arc Pro B70, the grouped-convolution test passed 10/10 and the score-edge test 16/16; the microbenchmark drops grouped-convolution latency from 53.0 µs to 11.9 µs and score-edge latency from 71.8 µs to 15.1 µs, a lossless 468 µs/step reduction.

**Why it matters:** speculative decoding gets a concrete speedup on Intel Arc Pro hardware without changing the draft computation.

**Local inference:** Intel Arc Pro B70 XPU with Qwen4-35B-A3B-DFlash2 shapes.

Source: vLLM PR #72147, merged 2026-12-30 11:36:54 UTC — https://github.com/vllm-project/vllm/pull/72147 and https://api.github.com/repos/vllm-project/vllm/pulls/72147

**SGLang adds an Intel AMX linear-attention backend**

Event date: PR #62804 merged 2026-12-30 00:29 EST (05:29 UTC).

SGLang optimizes GDN/KDA prefill, decode and MTP verification on Intel Xeon AMX/AVX-512 and registers `intel_amx` as the default non-ARM64 CPU linear-attention backend. Microbenchmarks report 1.293× geomean for GDN prefill (1.570× with in-place output) and 1.117× for KDA prefill. In the end-to-end Qwen3.8-27B W4A16 TP2 test, single-request 2K prefill rises from 676.5 to 955.4 tok/s (1.412×), 4K batch prefill from 721.0 to 1,196.5 tok/s (1.660×), and mean TTFT falls from 7,180.87 ms to 4,427.32 ms (1.622×); the Mamba test suite passed 26/26.

**Why it matters:** it improves CPU-only linear-attention serving on Xeon systems, where there is no GPU to offload to.

**Local inference:** Intel Xeon 40-core/one-NUMA-node BF16 test system; CPU-only local inference.

Source: SGLang PR #62804, merged 2026-12-30 05:29 UTC — https://github.com/sgl-project/sglang/pull/62804 and https://api.github.com/repos/sgl-project/sglang/pulls/62804

**SGLang cuts GLM-5.3-Flash prefill/decode overhead on MI300X**

Event date: PR #59785 merged 2026-12-30 06:35 EST (11:35 UTC).

On four MI300X (gfx942, TP4+EP4, FP8) systems, SGLang uses AITER’s FlyDSL `fp8_mqa_logits` for the k-pool DSA prefill indexer and removes 130 decode kernel launches (2,066→1,936). The PR reports first-token latency for a 130K cached plus 2,500-new-token request improving from 323 ms to 235 ms and KDA target-verify recurrence improving from 19.8 µs to 9.8 µs. The author also documents that commit 1 is not bit-exact, that some long-context accuracy groups fluctuate, and that MI325X and the final merged head were not validated.

**Why it matters:** fewer launches and a faster indexer help AMD Instinct serving, but the long-context accuracy caveat deserves attention before production use.

**Local inference:** four MI300X gfx942 cards in TP4+EP4 FP8 mode running GLM-5.3-Flash AgentX.

Source: SGLang PR #59785, merged 2026-12-30 11:35 UTC — https://github.com/sgl-project/sglang/pull/59785 and https://api.github.com/repos/sgl-project/sglang/pulls/59785

**TensorRT-LLM wires Nemotron Shortcut Blackwell ops and MTP fast paths**

Event date: PR #24018 merged 2026-12-30 06:40:39 EST (11:40:39 UTC).

The integration PR wires eight sibling PRs plus #23857 into Nemotron Shortcut: NVFP4/FP8 pre-quantization, DEP4 NVLink collectives, GDP replay, sparse attention, MTP fast paths and SM90/PP2/SM107 compatibility guards. The author reports 4x GB300 validation, including GSM8K 92.76%, acceptance length 2.8525 and a >4,096-token sparse-passkey pass. In the DS TB4.1 1M-context trace, the c=384 optimized stack reaches 4,144.96 output tok/s/GPU at 51.26 TPS/user versus 3,614.23 at 41.90 TPS/user before refactoring (+14.68%); these are author-reported results and the PR includes review caveats.

**Why it matters:** the changes target large-MoE and speculative-serving gains on Blackwell/GB300 racks rather than a consumer-GPU sizing claim.

**Local inference:** four GB300 SM103 cards in DEP4 configuration with 1M-context traces; no single-consumer-VRAM requirement is stated.

Source: TensorRT-LLM PR #24018, merged 2026-12-30 11:40:39 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/24018 and https://api.github.com/repos/NVIDIA/TensorRT-LLM/pulls/24018

**llama.cpp OpenVINO adds NPU vision input and CPU offload**

Event date: PR #36281 merged 2026-12-30 03:36:18 EST (08:36:18 UTC).

The OpenVINO update adds Gemma 4 E2B and Qwen3-VL 4B image input on NPU, DFlash/DSpark/EAGLE3 draft support on CPU and GPU, a preview CPU-offload path for `-ngl`, `--n-cpu-moe`, `--cpu-moe`, `--fit` and `-ot`, f32/bf16 KV cache, and NPU MoE chunk-size selection with an opt-in lean recurrent decode state. Commit notes report Qwen3.6-35B-A3B prefill about 11% faster at 1,024 tokens and 4% faster at 8,192 tokens with dynamic chunk selection; the PR also includes multiple correctness fixes.

**Why it matters:** it broadens NPU/OpenVINO local inference and multimodal support on Intel NPU and edge systems.

**Local inference:** Intel NPU/OpenVINO with CPU/GPU offload; exact model support is listed in the PR.

Source: llama.cpp PR #36281, merged 2026-12-30 08:36:18 UTC — https://github.com/ggml-org/llama.cpp/pull/36281 and https://api.github.com/repos/ggml-org/llama.cpp/pulls/36281

**Unsloth packed-GGUF training and Qwen4 prompt-read improvements**

Event date: PR #28544 merged 2026-12-30 05:42:04 EST; PR #28555 merged 06:13:38 EST.

PR #28544 keeps frozen expert/linear outputs in host RAM during gradient checkpointing for packed-GGUF models even when every layer is on the card. In NemoChonk tests on an RTX 3060 12 GB, whole runs were 21% and 19% faster, and a settled 2,048-token step fell from 2.29 s to 1.74 s, using about 3.8 GB of host RAM. PR #28555 tries a 1,024-token prompt read before falling back to 512 on a 24 GB RTX 40 card when 2,048 does not fit. On an RTX 4090 with UD-IQ3_XXS and a 98,304-token context, 8K prefill improved 1.317× (about 7,270→9,560 tok/s), 31.6K prefill 1.327× and 60K prefill 1.326×; writing was 1.009× and two-chat throughput 0.992×. The author reports KLD 0.0134 and +0.17% perplexity, with Windows/WSL2 and other cards unchanged.

**Why it matters:** these are hardware-specific gains for local fine-tuning and long-prompt serving on consumer GPUs, not universal speedups.

**Local inference:** RTX 3060 12 GB for the training test; RTX 4090/24 GB RTX 40 class with UD-IQ3_XXS and native Linux for the prompt-read test.

Source: Unsloth PR #28544, merged 2026-12-30 10:42:04 UTC — https://github.com/unslothai/unsloth/pull/28544 and https://api.github.com/repos/unslothai/unsloth/pulls/28544  
Source: Unsloth PR #28555, merged 2026-12-30 11:13:38 UTC — https://github.com/unslothai/unsloth/pull/28555 and https://api.github.com/repos/unslothai/unsloth/pulls/28555

## Also noted

- **DeepSeek-V4.1 DSpark FITQ draft (Recipe B)** — HF `createdAt` 2026-12-30 06:27:03 EST: a 5.19 GiB FITQ v1.0.5 draft with t3 routed experts and t4 dense/shared/attention tensors. The author reports 32/32 target parity on a 4x CMP 170HX TP2×PP2 setup, acceptance 2.725 versus 2.715, about 1.69 GiB less PP1 load per card and KV blocks increasing from 9,911 to 25,835. It requires a custom FITQ loader rather than standard Transformers. **Local inference:** multi-GPU CMP/GB300-class validation; custom vLLM FITQ plugin required. Source: https://huggingface.co/kmike84/deepseek-v4.1-1214-dspark-fitq-t3t4 and https://huggingface.co/api/models/kmike84/deepseek-v4.1-1214-dspark-fitq-t3t4
- **LFM2.5-VL-450M static GGUF ladder** — HF `createdAt` 2026-12-30 07:41:05 EST: Q8_0 0.38 GB, Q6_K 0.31 GB, Q5_K_M 0.28 GB and Q4_K_M 0.25 GB plus mmproj, for the 449M LiquidAI vision-language model. **Local inference:** sub-GB edge VLM for Ollama/llama.cpp/LM Studio/Jan/Open WebUI; license is `other`, so review the upstream terms. Source: https://huggingface.co/ggufvault/LFM2.5-VL-450M-GGUF and https://huggingface.co/api/models/ggufvault/LFM2.5-VL-450M-GGUF

## Coverage notes

- **Verified report units:** 16 main items plus 2 also-noted items = **18 report units**. The main items comprise 2 hardware, 2 model-release/update, 4 community-spin/quantization and 8 inference-software/benchmark units; the Unsloth entry contains two distinct PRs and the GPU Pipeline entry contains two stable release milestones. No padding or out-of-window re-coverage is counted.
- **Ledger dedupe:** 3 candidates were suppressed as already reported or pre-window re-coverage: the Uni-Merge base event (new NVFP4 tier is reported explicitly as an update), DT-OCR-1.0 (new quant tiers are reported as an update on the earlier `missed:` footnote), and GLM-5.4 (new vLLM support is reported as an update). Additional suppressed candidates included the GIGABYTE AI TOP ATOM 64 GB re-post (underlying October availability), Broadcom/Frore LiquidJet (underlying 2026-12-28 disclosure), ServeTheHome Azure HDv2 photo walkaround (SC26 sighting predates the window), Moore Threads S180 gaming benchmark (already ledgered/pure gaming), Intel Core Ultra 9 4990X leak (no AI-specific angle), and the IBM POWER9/V100 HN re-surface (repository update preceded the window). Cloud-only procurement/API stories, including Google/Nvidia chip-volume and Oracle/Jalapeño items, were considered but excluded as out of scope.
- **Just missed the window:** none. No new `missed:` footnote was added; repeat footnotes are prohibited by the ledger rule.
- **Sources and coverage:** broad discovery used TechPowerUp, Tom’s Hardware feeds, ServeTheHome, The Register, VideoCardz, Techmeme, Hacker News/Algolia, GitHub releases/commits/PRs, Hugging Face `createdAt` pages and r/LocalLLaMA. At least 5 independent outlets/sources were checked. Leading hardware and software items were read in full; model cards and PR text were fetched for the included items.
- **Limitations:** r/LocalLLaMA anonymous Atom and JSON fallback both returned HTTP 404, so Reddit coverage is a documented dead end. The Hugging Face `createdAt` sweep was partial: pages 0–900 covered approximately 08:47–12:51 UTC on 2026-12-30; earlier portions of the window were not exhaustively swept. Many new repos were empty skeletons or low-signal uploads. GitHub nightly `llama.cpp` tags were treated as prereleases, not stable news. Some author-reported benchmarks are not independently reproduced; those claims are labeled as such.
