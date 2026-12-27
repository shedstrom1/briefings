# AI Hardware & Local Models Brief — December 27, 2026

Window: 2026-12-27 12:45 EST → 17:45 EST (17:45–22:45 UTC). New items only; the original event date governs.

## TL;DR
- Unsloth Studio lets Gemma-4 chat memory grow on memory-constrained DGX Spark systems, with writes improving 2.6–11× in the reported test; Qwen4 long-prompt prefill also improves 7%.
- WaveCut's OrbitQuant packages bring NemoChonk Nano to a 39.5 GB one-file package and Qwen4-35B-A3B to 21.4 GB, with measured accuracy and hardware-fit caveats.
- Radeon GGUF prompt evaluation reaches up to 7× faster on R9700-class cards, while 4-bit LoRA training reaches 19% faster.
- zLLM's 1.5B 3-bit checkpoint reaches 189.8 tok/s on a 6 GB RTX 4050; foudryx's Pulse Pro targets a 422B model on 16 GB GPUs with host/NVMe streaming, but full-residency and multimodal claims remain unverified.

## AI hardware and silicon
No new AI hardware/silicon announcement was verified in this window. The SK hynix HBM4E 8-high 32GB mass-production item was already in the 07:45 ledger and is suppressed, not re-listed.

## Model releases
**Just missed the window: Ling-3.3-flash**
Event: Hugging Face `createdAt` 2026-12-24 06:30:25 UTC; Ant Group's official announcement was 2026-12-26. The 560B-total/25B-active multimodal MoE supports a 1M-token context under MIT, with recipes for 8× H200/B200 or 4× GB300. It is not counted as an in-window item because the weights and announcement predate this window.

Local inference: 8× 141GB-class H200/B200 or 4× GB300; not consumer hardware.

Source: Hugging Face API, createdAt 2026-12-24 06:30:25 UTC — https://huggingface.co/api/models/inclusionAI/Ling-3.3-flash
Source: Ant Group/BusinessWire, 2026-12-26 — https://www.businesswire.com/news/home/20261225944009/en/Ant-Group-Open-Sources-Ling-3.3-flash-with-Major-Agentic-Gains-and-Up-to-2.75x-Throughput-at-the-Same-Model-Scale

## Community spins and quantizations
**WaveCut: NemoChonk Nano OrbitQuant STQ 3-bit**
Event: Hugging Face `createdAt` 2026-12-27 21:50:07 UTC (16:50:07 EST). The 39.5 GB one-file NInfer-all package (36.79 GiB model with vision and MTP) quantizes routed experts to about 3 bits/weight. The card reports KL 0.0199 versus 0.052 for IQ3_XXS and 95.4% same-first-choice; on an RTX 4090 with experts in RAM it measured 183.2 tok/s with drafts / 123.1 without at a 4.1K prompt, and 182.0/120.2 at 64K.

Why it matters: this brings the 95B MoE to a 24GB-class GPU with host-resident experts. Only NInfer-all reads the package, and task benchmarks were not run.

Local inference: 24GB card with experts in RAM (31.6 GiB); 16GB class requires host/SSD offload (not measured); 48GB can hold all experts (unmeasured).

Source: Hugging Face model card, createdAt 2026-12-27 21:50:07 UTC — https://huggingface.co/WaveCut/NemoChonk-Nano-95B-A7B-OrbitQuant-STQ-3bit-NInfer-all
Source: Hugging Face API timestamp — https://huggingface.co/api/models/WaveCut/NemoChonk-Nano-95B-A7B-OrbitQuant-STQ-3bit-NInfer-all

**foudryx: NemoChonk Flash Pulse Pro 109GiB targets 16GB GPUs with host/NVMe streaming**
Event: Hugging Face `createdAt` 2026-12-27 20:14:42 UTC (15:14:42 EST). The 107.28 GiB text / 108.86 GiB with bundled vision package claims 14.15 GiB ready / 14.59 GiB peak VRAM on one 16GB NVIDIA GPU with `k_hot=24`. Full 512/512 expert residency would require >128 GiB VRAM, so auto mode streams cold experts from NVMe or ≥192 GB host RAM. The card explicitly says live Flash vision/HMLM/sparse-128K execution is not yet verified; 4K text baselines were measured on RTX 4060 Ti 16GB.

Why it matters: a 422B/24B-active MoE can be attempted on 16GB-class hardware with host streaming, but full-residency and multimodal claims remain unverified. The runtime is PolyForm Noncommercial.

Local inference: 16GB GPU + 64–128GB RAM/NVMe; 192GB+ host RAM for preload; not full residency on 16GB.

Source: Hugging Face model card, createdAt 2026-12-27 20:14:42 UTC — https://huggingface.co/foudryx/NemoChonk-Flash-422B-Preview-Pulse-Pro-109GiB
Source: Hugging Face API timestamp — https://huggingface.co/api/models/foudryx/NemoChonk-Flash-422B-Preview-Pulse-Pro-109GiB

**zLLM: Qwen2.5-1.5B 3-bit checkpoint**
Event: Hugging Face `createdAt` 2026-12-27 18:40:43 UTC (13:40:43 EST). The 775.22 MiB zero-QAT SmoothQuant + Block-128 Hadamard + GPTQ bp3 checkpoint has WikiText-2 PPL 14.04 versus BF16 12.35. On RTX 4050 6GB, zllm-run measured 189.81 tok/s at tg64 (197.2 peak) versus llama.cpp's 144.56; CPU measured 44.31 tok/s. The GitHub project also reports 15.5× document-QA prefill improvement on RTX 4050 and 18.4× on CPU.

Why it matters: a small local model gets meaningful speed and memory gains without a CUDA Toolkit, at the cost of higher perplexity.

Local inference: 6GB NVIDIA GPU or CPU laptop; 775 MiB RAM/VRAM.

Source: Hugging Face model card, createdAt 2026-12-27 18:40:43 UTC — https://huggingface.co/xabarquti/Qwen2.5-1.5B-Instruct-zLLM
Source: zLLM GitHub project — https://github.com/MuhammadSadiyev/zllm

**Ling-3.3-flash: FITQ2 2.01bpw and 4.01bpw quant tiers**
Event: Hugging Face `createdAt` 2026-12-27 20:49:00 UTC (15:49 EST) for 2.01bpw and 20:04:08 UTC (15:04 EST) for 4.01bpw. New CuteAFD-only FITQ2 packages quantize the 560B/25B-active Ling-3.3-flash to 2.01bpw (141.65 GiB total GPU weights, 152.19 GB on disk) and 4.01bpw (271.34 GiB, 291.45 GB on disk), with TP=1/2 and block-128 dynamic A8 activation. Standard Transformers/vLLM cannot load these repositories directly.

Why it matters: large-model clusters get much smaller weight footprints, but CuteAFD and capacity planning are required; this is not a single DGX Spark package.

Local inference: TP=1/2; 2.01bpw is ~141.65 GiB and 4.01bpw ~271.34 GiB, so plan around 2× 141GB-class GPUs or host offload; no consumer-GPU fit is claimed.

Source: 2.01bpw model card, createdAt 2026-12-27 20:49:00 UTC — https://huggingface.co/wrldsuksgo2mars/Ling-3.3-flash-FITQ2-2bpw
Source: 4.01bpw model card, createdAt 2026-12-27 20:04:08 UTC — https://huggingface.co/wrldsuksgo2mars/Ling-3.3-flash-FITQ2-4bpw
Source: Hugging Face API timestamps — https://huggingface.co/api/models/wrldsuksgo2mars/Ling-3.3-flash-FITQ2-2bpw and https://huggingface.co/api/models/wrldsuksgo2mars/Ling-3.3-flash-FITQ2-4bpw

**WaveCut: Qwen4-35B-A3B OrbitQuant STQ 4.5-bit**
Event: Hugging Face `createdAt` 2026-12-27 20:10:32 UTC (15:10:32 EST). The 21.4 GB one-file NInfer-all package (19.92 GiB model plus 38.15 GiB n-gram table) targets accuracy at size. The card reports KL 0.0331 versus 0.0334 for Unsloth UD-Q4_K_M and 94.96% versus 95.04% same-first-choice. On RTX 4090 24GB it holds 131,072 tokens with images/drafts (about 0.5 GiB free), or 262,144 tokens without images using int8 KV; it is 35–37% slower without drafts and 17% slower on long prompts.

Why it matters: competitive accuracy at smaller size, but not a speed win; only NInfer-all reads it.

Local inference: RTX 4090 24GB; 16GB with host expert residency not measured.

Source: Hugging Face model card, createdAt 2026-12-27 20:10:32 UTC — https://huggingface.co/WaveCut/Qwen4-35B-A3B-OrbitQuant-STQ-4.5bit-NInfer-all
Source: Hugging Face API timestamp — https://huggingface.co/api/models/WaveCut/Qwen4-35B-A3B-OrbitQuant-STQ-4.5bit-NInfer-all

**Muse Glimmer 1.5: NVFP4/MXFP8 QAD checkpoint (work in progress)**
Event: Hugging Face `createdAt` 2026-12-27 19:27:26 UTC (14:27:26 EST). The 23.67 GB ModelOpt QAD checkpoint uses NVFP4 text MLPs and MXFP8 attention/vision, with FP8 KV scales. The card reports KLD 0.04693 versus 0.08900 for Meta NVFP4 on eval-400 and 0.10401 versus 0.42775 on tools-eval-200; SGLang GB300 tests are included, but full three-way benchmarks are still pending and the card is marked WIP.

Why it matters: potential fidelity improvement at a similar footprint, but it is not a finished release; validate before production.

Local inference: 24GB-class Blackwell GPU with careful KV; measured on GB300.

Source: Hugging Face model card, createdAt 2026-12-27 19:27:26 UTC — https://huggingface.co/original-el8/Muse-Glimmer-1.5-30B-NVFP4-MXFP8-QAD
Source: Hugging Face API timestamp — https://huggingface.co/api/models/original-el8/Muse-Glimmer-1.5-30B-NVFP4-MXFP8-QAD

**Muse Glimmer DFlash2: mixed Q2_K/Q4_K draft quant**
Event: Hugging Face `createdAt` 2026-12-27 22:20:29 UTC (17:20:29 EST). The 1,042.64 MiB mixed-precision DFlash2 draft cuts 445.6 MiB (-29.9%) versus uniform Q4_0 without an imatrix. On RX 9060 XT 16GB, mean accepted length was 2.56 at 1K versus 2.67 for Q4_0, and 3.21 at 4K; draft latency rises slightly.

Why it matters: frees VRAM for long-context target models on 16GB cards with modest acceptance loss.

Local inference: RX 9060 XT 16GB / other 16GB-class GPUs; draft only, not standalone.

Source: Hugging Face model card, createdAt 2026-12-27 22:20:29 UTC — https://huggingface.co/kdrapel/Muse-Glimmer-1.5-30B-DFlash2-Q2_Q4_K
Source: Hugging Face API timestamp — https://huggingface.co/api/models/kdrapel/Muse-Glimmer-1.5-30B-DFlash2-Q2_Q4_K

## Inference software and benchmarks
**Unsloth Studio: DGX Spark shared-RAM chat memory grows; Qwen4 prefill improves**
Event: PR #27542 merged 2026-12-27 20:28:03 UTC (15:28:03 EST); PR #27539 merged 20:05:57 UTC (15:05:57 EST). #27542 lets Gemma-4 chat memory start at 8,192 tokens and grow on shared-RAM Linux GPUs when free RAM is tight. On DGX Spark with 19.5 GiB free, 162,560-token context, four chats and drafter, writes improved 2.6–11× (for example 3.0→20.4/28.2/30.6 tok/s and 2.9→15.2/24.3/21.4). #27539 gives Qwen4-35B-A3B a 4,096 microbatch on DGX Spark, raising 8K/32K prompt prefill from 2,817/2,767 to 3,016/2,948 tok/s (+7%) at full 1,048,576 context.

Why it matters: avoids disk reloads and improves long-context local serving without changing model quality. #27542 is gated to supported shared-RAM chips and memory-constrained launches; Qwen4 is not enabled by default there.

Local inference: DGX Spark GB10 128GB; Strix Halo gained only 1.14/1.07× in #27542; #27539 requires ≥6.5 GiB free RAM, Windows unchanged.

Source: Unsloth PR #27542, merged 2026-12-27 20:28:03 UTC — https://github.com/unslothai/unsloth/pull/27542
Source: Unsloth PR #27539, merged 2026-12-27 20:05:57 UTC — https://github.com/unslothai/unsloth/pull/27539

**Unsloth: Radeon GGUF prefill up to 7× faster; 4-bit LoRA training up to 19% faster**
Event: PR #27529 merged 2026-12-27 20:00:14 UTC (15:00:14 EST); PR #27535 merged 19:40:46 UTC (14:40:46 EST). #27529 moves packed GGUF prompt evaluation onto training kernels on R9700/RX 9070/RX 9060 XT/8060S. Qwen3 4B Q4_K_M prompt times on R9700 fell from 283→57 ms at 16 tokens, 297→65 ms at 256, and 439→223 ms at 2,047; small LoRA updates are preserved. #27535 rounds the base product and LoRA once on R9700/RX 9070, with Gemma 4 E2B 4-bit rank-8 steps 425→344 ms at 512 tokens (~19%) and 1,285→1,186 ms at 2,048 (~8%).

Why it matters: large prefill and training gains on AMD local hardware. The 8060S keeps the old order and can be slower; NVIDIA is untouched.

Local inference: R9700/RX 9070/RX 9060 XT/8060S, ROCm 7.14/PyTorch 2.11; 16GB-class Radeon cards.

Source: Unsloth PR #27529, merged 2026-12-27 20:00:14 UTC — https://github.com/unslothai/unsloth/pull/27529
Source: Unsloth PR #27535, merged 2026-12-27 19:40:46 UTC — https://github.com/unslothai/unsloth/pull/27535

**Unsloth Studio: Muse Glimmer 1.5 30B ~1.4× faster on RTX 3090**
Event: PR #27498 merged 2026-12-27 18:14:08 UTC (13:14:08 EST). The launch planner now enables draft trees with DFlash for picture and one-or-two-chat launches that previously missed them. On RTX 3090 with UD-Q4_K_XL, DFlash, 256K context and pictures, writing rose 122.8→178.0 tok/s (1.42×), four-turn chat 117.0→201.4 (1.53×), and two chats 140.7→187.0 (1.46×); one/two slots improved about 1.44–1.45×.

Why it matters: restores expected draft-tree performance for multimodal and parallel local chats. Accuracy was not rerun for these launches; the prior KLD was 0.0003.

Local inference: RTX 3090 24GB Linux; one/two parallel chats.

Source: Unsloth PR #27498, merged 2026-12-27 18:14:08 UTC — https://github.com/unslothai/unsloth/pull/27498

**SGLang: opt-in PP copy-engine transport**
Event: PR #56649 merged 2026-12-27 21:39:27 UTC (16:39:27 EST). The new `PPCopyEngineTransport` moves pipeline-parallel tensor messages over copy engines instead of NCCL, selected with `--pp-transport-backend copy_engine`; `auto` remains NCCL. It requires CUDA and all PP ranks in one NVLink domain, and reserves 2×512 MiB per rank. GB300 tests show prefill +0.4–2.2%, and with async depth 1, stage-0 period -8.5% and TTFT -11% at p50; accuracy gates passed.

Why it matters: reduces SM occupancy from NCCL receives and can help multi-GPU pipeline serving, but it is not a universal win and larger deployments may be capacity-neutral.

Local inference: GB300 NVL72 / multi-GPU PP; H100/H200 not measured.

Source: SGLang PR #56649, merged 2026-12-27 21:39:27 UTC — https://github.com/sgl-project/sglang/pull/56649

**vLLM: per-layer TP/PCP/DCP parallelism groups**
Event: PR #71466 merged 2026-12-27 22:03:28 UTC (17:03:28 EST). New parallelism groups let layers override TP, PCP and DCP sizes, unifying ShardQ, query replication and indexer-only DCP. Parameters, layout and memory matched `main` across 48 configurations; `-pcp.q_proj 4` cut GLM-5.3 mean TTFT 13% but median ITL rose 11% and weights/GPU rose 1.2 GiB.

Why it matters: fine-grained parallelism can be tuned per layer, but tradeoffs are workload-specific; ROCm was not measured.

Local inference: H200/Blackwell multi-GPU; not a consumer single-GPU change.

Source: vLLM PR #71466, merged 2026-12-27 22:03:28 UTC — https://github.com/vllm-project/vllm/pull/71466

## Coverage notes
- Verified: 12 in-window report units (5 inference-software/benchmark units and 7 community-spin/quantization units), plus 1 just-missed footnote. Counting unit: each grouped PR pair counts as one unit; the QAD item is explicitly WIP.
- Ledger dedupe: 12 candidate groups suppressed as already reported, including SK hynix HBM4E, Neutrino-2, Ling-3.3 recipes/Basalt/dspark, Open-IOV-RS, and prior NemoChonk/Glimmer/Qwen4/DeepSeek/Inkling quant waves. One new just-missed footnote was added for the Ling-3.3-flash base release.
- Sources swept: Tom's Hardware RSS/category, ServeTheHome homepage/feed/AI/accelerators, TechPowerUp December archive, VideoCardz home/AI topic, The Register Atom, NVIDIA and AMD newsrooms, Techmeme river, The Open Weights, HN Algolia in-window queries, GitHub releases and merged-PR searches for llama.cpp/vLLM/SGLang/Ollama/Unsloth, and Hugging Face catalog `createdAt` pages.
- No stable inference-stack release was verified in-window: llama.cpp b13735 was a bot prerelease; vLLM v0.36.0 was Dec 25, SGLang v1.0.1 Dec 22, Ollama v0.40.26 Dec 24, Basalt v0.11.0 Dec 23, Strata v0.2.44 Dec 25, MLX v0.33.0 Dec 18, and TensorRT-LLM rc8 Dec 21.
- Dead ends/exclusions: Mike Ayles' GeForce2 article is dated Dec 8 (HN re-coverage does not make it in-window); OpenCores is undated; the OCR evaluation page returned no content; ivp5 ds4m1 is incomplete; chida82's API shows no GGUF file; sanoTTS is out-of-window. Reddit's anonymous feed returned 404/429, so no Reddit items were verified.
