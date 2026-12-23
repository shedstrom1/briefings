# AI Hardware & Local Models Brief — 2026-12-23 17:45 EST

Window: 2026-12-23 12:45 → 17:45 EST (17:45 → 22:45 UTC). New items only; the underlying event date governs.

## TL;DR
- **OXIL v0.2.6** ships an M5 startup-deadlock fix and direct packed-weight QGEMM path; contributor-reported microbenchmarks reach 2.6× on M5 Pro.
- **cfkydev/GLM-5.4-DGX-Spark** publishes a two-track 2× DGX Spark recipe: a ~206 GiB EXL3 track or a 384 GiB MXFP4+DFlash2 track across two 256 GiB unified-memory systems.
- **abacusai/Qwen4-35B-A3B-Faithful** reports Vectara hallucination rate falling from 5.49% to 0.60%, while GSM8K moves 195→196; its BF16 footprint is about 114 GB.
- **Biwin M350A** is a Gen4 NVMe SSD aimed at local AI model storage, with up to 7,400/6,600 MB/s read/write and 1 TB/2 TB capacities.
- **vLLM #76066** reports 3.1–4.5× fused MoE AllReduce+RMSNorm and 1.1–2.3× MTP verify gains on Blackwell Ultra GB300 systems.

## AI hardware and silicon

**Biwin M350A PCIe Gen 4 SSD targets local AI model storage**  
Event: announced 2026-12-23; TechPowerUp article at 16:11 EST. Biwin describes the M350A as its first AI-focused drive, scheduled for introduction in January at CES 2027. It targets users running large AI models locally, with up to 7,400 MB/s sequential read and 6,600 MB/s write, in 1 TB and 2 TB capacities; pricing was not yet known.  
**Why it matters:** Faster NVMe storage can help local inference workloads that offload large MoE weights or KV cache, but there is no independent throughput, price, or availability data yet.  
**Local inference:** 1–2 TB NVMe storage for model weights/KV cache; this is storage, not a VRAM accelerator, and no consumer price is available.  
Source: TechPowerUp, “Biwin Reveals M350A PCIe Gen 4 SSD Ahead of CES 2027,” 2026-12-23 16:11 EST — https://www.techpowerup.com/356084/biwin-reveals-m350a-pcie-gen-4-ssd-ahead-of-ces-2027  
Source: TechPowerUp News Archive timestamp — https://www.techpowerup.com/news-archive?month=1226

**TrendForce cuts 2027 AI-server shipment growth to 28–29%**  
Event: 2026-12-23 15:30 EST. TrendForce research cited by TechPowerUp lowers its forecast for global AI-server shipment growth to 28–29% YoY in 2027 and approximately 8% in 2028. The revision cites tighter U.S. export controls and component supply imbalances, with further downward revisions possible if risks escalate.  
**Why it matters:** This is a server-class supply and procurement signal, particularly for accelerator and component availability; it is not a local-inference benchmark.  
**Local inference:** Affects DGX/server procurement and HBM/component supply; no direct effect on an RTX 5060 Ti 16GB or Apple Silicon setup is claimed.  
Source: TechPowerUp press release, “2027 AI Server Shipment Growth Forecast Cut to 28-29% Amid Tighter U.S. Export Controls and Component Supply Imbalances,” 2026-12-23 15:30 EST — https://www.techpowerup.com/356083/2027-ai-server-shipment-growth-forecast-cut-to-28-29-amid-tighter-u-s-export-controls-and-component-supply-imbalances  
Source: TechPowerUp News Archive timestamp — https://www.techpowerup.com/news-archive?month=1226

## Model releases

**abacusai/Qwen4-35B-A3B-Faithful fine-tune targets hallucination reduction**  
Event: Hugging Face createdAt 2026-12-23 20:04:24 UTC (15:04:24 EST). This Apache-2.0 fine-tune/Dial merge of Qwen4-35B-A3B rescales MLP down_proj weights in 40 decoder layers (80 weight groups). On the public Vectara 1,006-document set, the author reports hallucination rate falling from 5.49% to 0.60% (paired −4.90 points), answer rate remaining 100%, and GSM8K moving 195→196; FACTS grounding rises 41.1→58.3, while summaries are about 9% shorter.  
**Why it matters:** This is a useful grounded-agent fine-tune, but the completeness tradeoff and large footprint mean it should be evaluated rather than assumed to replace the base model.  
**Local inference:** 56.82B parameters; BF16 totalFileSize is 113.65 GB (about 105.8 GiB). It fits a 128 GB unified-memory class before KV cache, or 2×96 GB GPUs; it is not a 16 GB-card model.  
Source: Hugging Face model card — https://huggingface.co/abacusai/Qwen4-35B-A3B-Faithful  
Source: Hugging Face API createdAt 2026-12-23T20:04:24Z — https://huggingface.co/api/models/abacusai/Qwen4-35B-A3B-Faithful

## Community spins and quantizations

**cfkydev/GLM-5.4-DGX-Spark: two-track 2× Spark deployment recipe**  
Event: Hugging Face createdAt 2026-12-23 22:40:29 UTC (17:40:29 EST). This code-and-patches repository targets zai-org/GLM-5.4 (754B Loop Transformer) on 2× NVIDIA DGX Spark (GB10 sm_121, 256 GiB unified memory, 200GbE RoCE v2). Track 1 serves RadixArk/GLM-5.4-MXFP4-FP8 (384 GiB) plus Inferact/GLM-5.4-DFlash2 through SGLang TP=2/EP=1 with a hotness profile; Track 2 is an EXL3 recipe of about 206 GiB (103 GiB/Spark), with looped layers at 2.5 bpw, outer layers at 2.0 bpw, attention/dense/shared experts at 4.0 bpw, and lm_head at 6.0 bpw.  
**Why it matters:** This is a distinct MXFP4-FP8/EXL3 deployment recipe, not a repeat of the ledgered NVFP4 checkpoint. It provides a concrete multi-node Spark path, but requires custom patches and model downloads rather than being a ready-to-run single-GPU package.  
**Local inference:** 2× DGX Spark with 256 GiB unified memory each; Track 2 is about 206 GiB total and leaves about 38 GiB headroom in the stated 244 GiB usable memory. Track 1 uses a 384 GiB model across two nodes; neither is suitable for a 16 GB RTX card.  
Source: Hugging Face repository — https://huggingface.co/cfkydev/GLM-5.4-DGX-Spark  
Source: Hugging Face API createdAt 2026-12-23T22:40:29Z — https://huggingface.co/api/models/cfkydev/GLM-5.4-DGX-Spark

**thisbrain standalone MLX MTP head for Qwen4-35B-A3B**  
Event: Hugging Face createdAt 2026-12-23 17:48:49 UTC (12:48:49 EST). This 510 MB MLX head contains 76 mtp.* tensors copied from mlx-community/Qwen4-35B-A3B-oQ4e-mtp and can be paired with an MLX copy that lacks the head. The author reports M5 Max 128 GB 8-bit throughput moving from 40.3/36.9/36.9 to 53.9/48.1/48.5 tok/s (1.34/1.30/1.31×), with 72–80% guesses kept; Mac Studio 4-bit moves from 48.9/44.6/45.0 to 60.6/54.4/53.2 tok/s (1.24/1.22/1.18×).  
**Why it matters:** A small companion can improve speculative decoding without re-quantizing the base model; these are author-reported results, not an independent benchmark.  
**Local inference:** Apple Silicon MLX; the 510 MB head is added to a base 4-bit or 8-bit pack, with measurements on M5 Max 128 GB and Mac Studio 64 GB.  
Source: Hugging Face model card — https://huggingface.co/thisbrain/Qwen4-35B-A3B-MTP-head-MLX  
Source: Hugging Face API createdAt 2026-12-23T17:48:49Z — https://huggingface.co/api/models/thisbrain/Qwen4-35B-A3B-MTP-head-MLX

**AtomicChat GLM-5.4 GSQ-RCO IQ1_M GGUF**  
Event: Hugging Face createdAt 2026-12-23 18:06:56 UTC (13:06:56 EST). This experimental text-only quantization of zai-org/GLM-5.4-BF16 (743B parameters) contains five IQ1_M GGUF files totaling 185.00 GB; 75 routed MoE blocks share a 167.98 GB expert budget. It requires llama.cpp PR #35707 GLM Loop support and was tested by the author on eight 40 GB A100s. Initial checks found top-token agreement of 6/8 for the reference and 8/8 for the RCO build, KL of 0.071 for the reference versus 0.241 for this build on two prefixes, and 53/64 on an MMLU subset with thinking disabled.  
**Why it matters:** This is a large GLM-5.4 GGUF option, but the quality and offload caveats are substantial; the proposed 12 GB GPU plus 32/64 GB RAM and NVMe offload is unverified.  
**Local inference:** 185 GB download; tested on eight 40 GB A100s, not a 16 GB-card model without extensive offload.  
Source: Hugging Face model card — https://huggingface.co/AtomicChat/GLM-5.4-GSQ-RCO-GGUF  
Source: Hugging Face API createdAt 2026-12-23T18:06:56Z — https://huggingface.co/api/models/AtomicChat/GLM-5.4-GSQ-RCO-GGUF

**CyprienDubois Basalt Vision pack for Qwen4-35B-A3B**  
Event: Hugging Face createdAt 2026-12-23 18:13:47 UTC (13:13:47 EST). The 59.55 GB Basalt v2 pack combines IQ3_XXS experts, BF16 PLE, a vision projector, and RadixArk DFlash2 for Basalt-RTX40 v0.3.16 sm_89. The author reports 25/25 synthetic vision cases across 3/3 repetitions, 6/6 long-context canaries, and text regression checks; the stated host/VRAM envelope is a 32 GB host with an RTX 4070 Ti 12 GB, 512K context, minimum free VRAM of 923–931 MiB, and about 8 GB host MemAvailable.  
**Why it matters:** It adds vision and long-context/speculative decoding to an RTX 40-class pack, but it is an experimental unsigned fork and the 12 GB receipt is not independent.  
**Local inference:** RTX 4070 Ti 12 GB plus 32 GB host RAM with offload; the 59.6 GB pack is not a 16 GB-card-alone package.  
Source: Hugging Face model card — https://huggingface.co/CyprienDubois/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-DFlash2-Basalt-Vision  
Source: Hugging Face API createdAt 2026-12-23T18:13:47Z — https://huggingface.co/api/models/CyprienDubois/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-DFlash2-Basalt-Vision

**wasifb ThinkingCap AutoRound W4A16**  
Event: Hugging Face createdAt 2026-12-23 19:40:40 UTC (14:40:40 EST). This 43.0 GB-on-disk checkpoint contains 22.5 GB of weights and a 20.5 GB FP8 n-gram table, using INT4 experts, INT8 projections, BF16 other weights, and FP8 PLE. The author reports one 24 GB GPU with a vLLM Qwen4 image and no MTP, or two RTX 3090s in TP2 at 131K context. In 150-task checks, thinking-off scored 119/126 and thinking-on 126/136; tool calls scored 29/30, while narration-heavy runs scored 1/30 versus 8/30 for the INT4 projection variant; no speed was measured for this checkpoint.  
**Why it matters:** This new ThinkingCap tier targets reduced self-narration and 24 GB serving, but quality and throughput tradeoffs need independent testing.  
**Local inference:** One 24 GB GPU (RTX 3090/4090 class) without MTP; 2×RTX 3090 for 131K context, with the 20.5 GB PLE eligible for offload.  
Source: Hugging Face model card — https://huggingface.co/wasifb/ThinkingCap-Qwen4-35B-A3B-AutoRound-W4A16  
Source: Hugging Face API createdAt 2026-12-23T19:40:40Z — https://huggingface.co/api/models/wasifb/ThinkingCap-Qwen4-35B-A3B-AutoRound-W4A16

**netprojects FP4 Local GGUF conversion**  
Event: Hugging Face createdAt 2026-12-23 20:37:19 UTC (15:37:19 EST). This 34.1 GB GGUF conversion of NVIDIA’s Qwen4-35B-A3B-FP4-Local preserves NVFP4 values, uses Q8_0 for 8-bit parts, and includes a 0.9 GB mmproj. The author reports working text, images, and tool calls, plus 84 tok/s output and 2,327 tok/s prefill for a 2,048-token prompt on MacBook Pro M5 Max Metal. NVIDIA’s published original-versus-FP4 scores include GPQA 86.53→85.77, IFBench 51.90→53.21, MMMU-Pro 73.66→72.68, SciCode 45.58→45.97, AA-LCR 82.41→82.81, and Terminal Bench 2.1 83.71→84.27.  
**Why it matters:** It makes NVIDIA’s FP4 local checkpoint accessible to llama.cpp/Metal workflows; the throughput numbers are author-reported and hardware-specific.  
**Local inference:** 34.1 GB GGUF plus a 0.9 GB projector; M5 Max Metal was measured, while a 48 GB-class GPU or host offload is needed—16 GB requires offload.  
Source: Hugging Face model card — https://huggingface.co/netprojects/Qwen4-35B-A3B-FP4-Local-GGUF  
Source: Hugging Face API createdAt 2026-12-23T20:37:19Z — https://huggingface.co/api/models/netprojects/Qwen4-35B-A3B-FP4-Local-GGUF

## Inference software and benchmarks

**OXIL v0.2.6: M5 packed-weight QGEMM and startup fix**  
Event: GitHub release published 2026-12-23 18:41:38 UTC (13:41:38 EST). OXIL v0.2.6 fixes an M5 startup deadlock present in v0.2.4/v0.2.5 and integrates the direct packed-weight uint4b/uint8 NAX QGEMM path, M=2 router fix, and split-vocabulary lm_head argmax changes. Release notes report up to 1.5–2.6× faster cold-pool QGEMM and 29% faster fused lm_head argmax on M5 Pro/Max; PR #50 includes M5 Pro microbenchmarks such as 4-bit K=N=2048, M=2 improving from 0.031 to 0.012 ms (2.58×), and 14 FP64 parity tests.  
**Why it matters:** This is a meaningful Apple Silicon inference optimization, but the numbers are contributor-reported microbenchmarks rather than end-to-end tok/s. The Mistral 5 Lite pack mentioned in the notes was published in v0.2.5 at 11:24 EST, before this window, and is not counted as a new item.  
**Local inference:** Apple Silicon M1–M6 / Metal 4; measurements are on M5 Pro/Max and M1 Max 64 GB, relevant to 36–64 GB Macs rather than NVIDIA VRAM.  
Source: GitHub release v0.2.6, published 2026-12-23T18:41:38Z — https://github.com/zach0028/oxil/releases/tag/v0.2.6  
Source: GitHub release API timestamp — https://api.github.com/repos/zach0028/oxil/releases/tags/v0.2.6  
Source: PR #50 benchmarks — https://github.com/zach0028/oxil/pull/50  
Source: Issue #51 startup deadlock — https://github.com/zach0028/oxil/issues/51

**vLLM #76066: Mistral 5 Blackwell Ultra MoE/MTP optimizations**  
Event: merged 2026-12-23 19:07:40 UTC (14:07:40 EST). The PR adds SM103 Triton tuning, fused routed-expert TP AllReduce+RMSNorm, and GDP MTP verify glue for the Mistral 5 NVIDIA path on Blackwell Ultra (SM103/GB300). The author reports 3.1–4.5× per-call speedup on 4×GB300 TP4, 1.1–2.3× on the 64-layer GDN verify step, and up to 1.53× large-prefill tuning, with bitwise-exact checks reported.  
**Why it matters:** These are significant server-class MoE and speculative-decoding gains, but they require a vLLM build and are not a consumer-GPU change.  
**Local inference:** 4×GB300 / B300-class Blackwell Ultra servers; no direct RTX 5060 Ti or DGX Spark benefit is claimed.  
Source: GitHub PR #76066 — https://github.com/vllm-project/vllm/pull/76066  
Source: GitHub API merged_at 2026-12-23T19:07:40Z — https://api.github.com/repos/vllm-project/vllm/pulls/76066

**SGLang #60336: multimodal Qwen MTP M-RoPE fix**  
Event: merged 2026-12-23 20:38:52 UTC (15:38:52 EST). The fix makes Qwen 3.5/Qwen 4 MTP draft models pass 3D M-RoPE positions instead of 1D positions on image and video inputs. The author reports about 2–3% multi-image decode throughput improvement and up to 4% MTP draft acceptance length on Qwen4-35B-A3B; tests on two H800s with FP8 TP2 NEXTN included DocVQA scores of 98.16% at 8 pages/request and 96.31% at 16 pages/request.  
**Why it matters:** This is a correctness fix for multimodal speculative decoding with modest author-reported speed gains, relevant to local vision agents.  
**Local inference:** Tested on 2×H800 with Qwen4-35B-A3B-FP8 TP2; no consumer-VRAM benchmark is provided.  
Source: GitHub PR #60336 — https://github.com/sgl-project/sglang/pull/60336  
Source: GitHub API merged_at 2026-12-23T20:38:52Z — https://api.github.com/repos/sgl-project/sglang/pulls/60336

## Also noted

**Gurawin Ternary Bonsai 2.5 27B Thai GGUF patch** — Event: Hugging Face createdAt 2026-12-23 22:25:12 UTC (17:25:12 EST). The Hadamard-aligned Rank-3 weight-space readout repair is reported to reduce unintended Chinese/foreign-script leakage from 31/100 to 0/100 for PTQ1_0 and from 24/100 to 0/100 for PQ2_0. Files are 7.31 GB (PTQ1_0) and 8.51 GB (PQ2_0) plus a 629 MB vision projector; RX 9070 XT 16 GB Vulkan speeds are reported as 63.14→57.20 and 59.01→53.21 tok/s before/after. **Why it matters:** A language-specific quality patch with a throughput cost and a small author-reported test. **Local inference:** 7.3–8.5 GB GGUF plus 0.63 GB projector; fits a 16 GB RX 9070 XT or 8–16 GB class with vision, with MTP intact. Source: https://huggingface.co/Gurawin/Ternary-Bonsai-2.5-27B-TH-GGUF (API createdAt 2026-12-23T22:25:12Z: https://huggingface.co/api/models/Gurawin/Ternary-Bonsai-2.5-27B-TH-GGUF)

**TensorRT-LLM #24597: DirectGrpcServer v1.4 parity and hardening** — Event: merged 2026-12-23 22:38:38 UTC (17:38:38 EST). The PR aligns DirectGrpcServer to engine.v1 v1.4, hardens control RPCs, compacts EgressRow from 192 B to 128 B, fixes fatal drain behavior, and deduplicates shared helpers; the author reports 592 passed and 3 skipped CUDA-only tests. **Why it matters:** This is server-side direct-gRPC reliability/protocol work, not a hardware performance milestone. **Local inference:** TensorRT-LLM direct-gRPC server deployments; no specific consumer VRAM target. Source: https://github.com/NVIDIA/TensorRT-LLM/pull/24597 (API merged_at 2026-12-23T22:38:38Z: https://api.github.com/repos/NVIDIA/TensorRT-LLM/pulls/24597)

**llama.cpp #35717: Vulkan FA shared-array alignment fix** — Event: merged 2026-12-23 21:06:51 UTC (16:06:51 EST). The PR keeps unused FA shared arrays 16-byte aligned to address CI device loss or hangs around MLA models. The PR body says it could not be reproduced on an RTX PRO 6000 with driver 620 and was pending GB10 runner driver 580 confirmation; FLASH_ATTN_EXT passed 6421/6421 with coopmat2 disabled. **Why it matters:** Potentially relevant to Vulkan/MLA stability, but reproduction is incomplete. **Local inference:** Vulkan/NVIDIA RTX PRO 6000 and GB10 runners; no consumer throughput claim. Source: https://github.com/ggml-org/llama.cpp/pull/35717 (API merged_at 2026-12-23T21:06:51Z: https://api.github.com/repos/ggml-org/llama.cpp/pulls/35717)

## Coverage notes
- **15 verified report units:** 12 new and 3 updates; 0 just-missed footnotes. Updates are the cfkydev GLM-5.4 deployment recipe, the thisbrain Qwen4 MLX MTP companion, and the wasifb ThinkingCap tier.
- **Ledger dedupe:** 12 candidates suppressed as already reported or pre-window re-coverage (7 ledger matches and 5 pre-window re-coverages): Panmnesia CXL; GLM-5.4 NVFP4, Uncensored, and DFlash2-MXFP8; SGLang #60943; vLLM #77221; Intel 4950K; MINISFORUM G1 Pro-392; InfiniteGPU My PCs; Skyfall; Arlen-1; and MimicScribe Parakeet. Repeat “just missed” footnotes: 0.
- Reddit’s anonymous feed returned HTTP 404 and no OAuth credentials were available, so r/LocalLLaMA could not be swept. TechPowerUp `/news/` returned 404; the December archive was used instead.
- VideoCardz article timestamps placed the G1 Pro-392 and 4950K items before the window; the NVIDIA App screenshot-write item was out of scope. Hugging Face cached API coverage was partial (50 in-window records parsed), and several community releases have primary-source-only corroboration.
