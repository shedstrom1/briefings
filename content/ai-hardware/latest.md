# AI Hardware & Local Models Brief — GPU Shipment Slump, AI-Kernel Race Audit, and a Busy Overnight Inference Engine Wave

**Window:** 2026-12-04 17:45 EST → 2026-12-05 08:48 EST (previous fire → now; new-items-only, deduped against the reported ledger).

- **GPU demand hits the consumer market:** desktop AIB graphics-card shipments fell 9.9% quarter-over-quarter to 11.2 million in Q3 2026, with Jon Peddie Research blaming AI-driven memory and component cost inflation — Nvidia ~89%, AMD ~9%.
- **AI-written GPU kernels audited:** a correctness study of model-written megakernels found 14 of 31 test-passing kernels carry data races under the PTX memory model, and 7 fail an adversarial correctness check — none fails on today's hardware.
- **Overnight engine wave:** llama.cpp landed RDMA over InfiniBand/iWARP for multi-node RPC; vLLM and SGLang added new Qwen4 and NVFP4 consumer-card paths; TensorRT-LLM targeted Qwen3.8-27B NVFP4 at 24GB-class SM120.
- **Zero new base-weight releases and zero verified in-window community quants** (the Hugging Face creation feed was entirely post-fire; r/LocalLLaMA returned 404 on both lanes).

## AI hardware and silicon

**Desktop GPU shipments drop 9.9% in Q3 2026 as AI-driven memory costs price out buyers**
*Event date: 2026-12-04 (article posted 20:08 ET).*
Jon Peddie Research reports worldwide desktop add-in-board shipments fell to 11.2 million units in Q3, down 9.9% from Q2's 12.5 million (the highest since early 2022) and 6.6% year-over-year — an unusual decline in a seasonally strong quarter. Nvidia still holds roughly 89% share (down 0.7 points), AMD gained 0.65 points to ~9%, and Intel sits near 2%. JPR attributes the drop to memory and component prices that surged as AI demand absorbed supply, pushing card and PC prices past what buyers would pay, and forecasts a -9.1% CAGR through 2028 (44.8M → 33.6M units).
**Why it matters:** This is the clearest evidence yet that the AI memory squeeze is now contracting the consumer GPU pool that local inference depends on — the same 16GB–32GB cards people buy for DGX-Spark-class and 5060-Ti-class inference. Expect continued price/availability pressure into 2027 rather than a restock-driven dip.
**Local inference:** All VRAM classes affected; a shrinking AIB pool and high DRAM/NAND prices mean 16GB and 24GB cards (RTX 5060 Ti 16GB, RTX 4090, Arc Pro B-series) stay expensive and scarce.
Sources: [TechPowerUp — Graphics Card Shipments Drop 9.9% in Q3 2026](https://www.techpowerup.com/355500/graphics-card-shipments-drop-9-9-in-q3-2026-as-buyers-pull-back-amd-gains-ground) (2026-12-04 20:08 ET); [Jon Peddie Research — Q3'26 AIB shipments](https://www.jonpeddie.com/news/q326-pc-graphics-add-in-board-shipments-decreased-9-9-from-last-quarter-to-11-2-million-units-with-a-cagr-to-2028-of-9-1/) (primary data); [Yahoo Finance — Nvidia loses ground to AMD](https://finance.yahoo.com/technology/articles/nvidia-loses-ground-amd-graphics-160600984.html) (secondary, 2026-12-04).

## Model releases

No new base-weight model release was first disclosed inside this window. The Qwen4 open-weight line (Qwen4-35B-A3B), MedGemma-2 and Xing4.1-Preview were all covered in earlier fires; nothing new qualified here.

## Community spins and quantizations

No in-window item verified. The Hugging Face model-creation feed returned only uploads timestamped after the 08:48 ET fire time (excluded as out-of-window), and both r/LocalLLaMA routes (search.rss and new.rss) returned 404. No padding.

## Inference software and benchmarks

**Audit: 14 of 31 test-passing AI-written GPU megakernels have PTX data races**
*Event date: surfaced 2026-12-04 (HN post 18:36 ET).*
The syncsan study examined every public model-written kernel it could find that passes its tests and synchronizes across thread blocks. Of 31 qualifying kernels — overwhelmingly 2026 megakernel work such as Kimi-Linear decode kernels on kernelbench.com Mega — 14 have a data race under the PTX memory model: 10 are missing a release/acquire at a cross-block handoff, 4 reuse a shared-memory buffer with no barrier. Returning stale values at the racing loads made the benchmark's own correctness check fail in 7 cases while the control passed. Named kernels include GLM 5.2/5.3, Claude Fable 5.x, Muse Spark 1.3, Ergo 1.0, DeepSeek Flash, Gemini 4 Neon/Carbon, GPT-5.6 Sol and GPT-6 Astra Pro. The authors stress none produced wrong answers on current hardware; correctness depends on ordering PTX does not promise.
**Why it matters:** As texture of AI-generated kernels shifts from single-block operators to cross-block megakernels, a latent class of test-passing-but-formally-wrong code is arriving in the stacks that serve local and workstation inference. A one-line `__threadfence()` / `ld.acquire` fix resolves the cross-block cases; the finding argues for formal PTX-model checks in kernel-generation pipelines.
**Local inference:** Graded on H100, B200 and RTX PRO 6000; the correctness issue is architecture-wide, not a VRAM-class concern.
Sources: [syncsan — Data races in AI-written GPU kernels that pass their tests](https://github.com/ShreshthRajan/syncsan/blob/main/docs/findings/ai-kernels.md) (primary findings, read in full); [Hacker News discussion](https://news.ycombinator.com/item?id=50768396) (2026-12-04 18:36 ET).

**llama.cpp overnight builds — RDMA multi-node RPC and Gemma4 tensor-parallel fix**
*Event date: 2026-12-05 (merges 05:26–08:06 ET).*
A batch of in-window merges adds an `rdma_cm` setup path for InfiniBand and iWARP to llama.cpp's RPC backend (#28494), opening true RDMA fabric to multi-node CPU/GPU offload. A Gemma4 fix (#33659) places assistant (MTP) attention heads with the target KV under `-sm tensor`, removing a FLASH_ATTN_EXT assert that broke tensor-parallel draft heads. Other merges: an early token crop before gate/o_proj in the last layer for five gated-attention architectures (#33734), qwen35 d2t draft-vocabulary trim for MTP speculative decoding (#29143), a generic/arch-specific split of FP8 `f8_e4m3` on CPU (#33714), and `mtmd: enforce no_realloc` (#33377) to kill a NaN leak from uninitialized padding tensors.
**Why it matters:** RDMA on RPC is a real clustering unlock for homelab inference — low-latency remote expert/KV access off commodity IB/iWARP rather than TCP — and the Gemma4 fix keeps speculative decoding intact under tensor parallelism.
**Local inference:** Multi-node and single-box; Gemma4 MTP and qwen35 drafts benefit 16GB/24GB cards and DGX Spark.
Sources: [llama.cpp commits](https://github.com/ggml-org/llama.cpp/commits/master) (#28494 05:37 ET, #33659 06:06 ET, #33734 05:31 ET, #29143 05:28 ET, #33714 05:26 ET, #33377 08:06 ET).

**vLLM overnight wave — Qwen4 on consumer SM8x, B200 recipe, in-process RL weight transfer**
*Event date: 2026-12-05 (merges 05:38–08:40 ET).*
Highlights: a Qwen4Exp kernel runs the HC up+gate-mix Triton path from 32 tokens on SM8x (#71906), and "one tile per stream plus scalar injection" in `hc_combine_norm` (#72079) — both pull Qwen4 onto Ampere/Ada consumer silicon. A verified B200 recipe for Qwen4-35B-A3B shipped (#72007). New routed-experts-with-decode-context-parallelism support (#70954) and an in-process weight-transfer backend for RL trainers (#71809) round out the wave, alongside a Qwen3.5 block-FP8-into-RMSNorm quant fusion (#70028).
**Why it matters:** Qwen4 tuning is moving down-stack from B200 datacenter parts to SM8x gaming cards — directly relevant to anyone running the newly open 35B-A3B weights at home.
**Local inference:** SM8x (RTX 30/40-series) and B200; Qwen4-35B-A3B in FP8/NVFP4 fits 24GB–80GB depending on quant.
Sources: [vLLM commits](https://github.com/vllm-project/vllm/commits/main) (#72079 08:40 ET, #71809 07:13 ET, #70954 06:37 ET, #71906 06:02 ET, #72007 06:01 ET, #70028 05:44 ET).

**SGLang overnight wave — NVFP4 Beam on RTX PRO 6000, dual online quant formats**
*Event date: 2026-12-05 (merges 00:36–06:15 ET).*
SGLang added serving for NVFP4 Beam on the RTX PRO 6000 / SM120 (#52910) and a quantization feature that routes named layers to a second online quant format (#48900) — a mixed-precision path. A performance merge moves gpt-oss onto a Marlin MXFP4 MoE runner on SM90 with block-sharded tensor parallelism (#54712); a Qwen4 cookbook sets `--reasoning-parser` and `--tool-call-parser` to auto (#55222). Disaggregation overlap-decode tracing (#55446) and a diffusion single-GPU communication-avoidance fix (#55433) also landed.
**Why it matters:** NVFP4 serving on a workstation card and per-layer mixed quant are exactly the levers that let a 24GB–96GB local box stretch its VRAM budget on NVFP4-weight models.
**Local inference:** RTX PRO 6000 (SM120) and H100/B200 (SM90); NVFP4/MXFP4 quant tiers.
Sources: [SGLang commits](https://github.com/sgl-project/sglang/commits/main) (#52910 06:15 ET, #48900 00:57 ET, #54712 00:22 ET, #55222 02:41 ET, #55446 01:09 ET, #55433 00:52 ET).

**TensorRT-LLM overnight wave — Qwen3.8-27B NVFP4 targeted at 24GB SM120**
*Event date: 2026-12-04/05 (merges 22:47 ET → 06:33 ET).*
A modeling_v2 target for Qwen3.8-27B-NVFP4 on sm_120 tp1 (#22204) brings the popular 27B class to RTX 50-series / DGX-Spark-class Blackwell silicon. Other merges restrict CuteDSL NVFP4 FC1 output zeroing to dense all-to-all layouts (#23330), retire MiniMax-H3 Modeling V1 in favour of DeCo-Attention on V2 (#23013), and improve V2 Mamba GPU-quota error reporting (#22127).
**Why it matters:** A first-party NVFP4 target for the 27B class on SM120 is a concrete signal that the locally popular 27B models are getting optimized Blackwell paths, not just Hopper ones.
**Local inference:** sm_120 (RTX 50-series, DGX Spark); Qwen3.8-27B NVFP4 at 24GB-class.
Sources: [TensorRT-LLM commits](https://github.com/NVIDIA/TensorRT-LLM/commits/main) (#22204 00:36 ET, #23330 04:33 ET, #23013 22:47 ET, #22127 06:01 ET).

**Ollama — persistent MLX conversation caches and EmbeddingGemma 2 image budget**
*Event date: 2026-12-04 (merges 18:07–18:15 ET).*
Two Apple-Silicon-side changes: `mlxrunner` now persists inactive conversation caches — saving completed checkpoints and restoring them after memory reclamation, model switching or runner restart (#19745) — and a fix gives EmbeddingGemma 2 vision inputs the reference 280-token budget instead of llama-server's 70–1120 token default (#20157).
**Why it matters:** Cache persistence cuts repeated prefill on long-running local Mac servers; the image-budget fix keeps embedding quality consistent with the reference processor.
**Local inference:** Apple Silicon via MLX; relevant to Mac-hosted local serving.
Sources: [Ollama commits](https://github.com/ollama/ollama/commits/main) (#19745 18:07 ET, #20157 18:15 ET).

## Also noted

- **PC shipments seen falling to a 2005 low in 2027** — IDC forecasts -13.9% in 2026 (255M units) and another -11.2% in 2027 on the memory crisis (TechPowerUp, 2026-12-04 18:55 ET). [Source](https://www.techpowerup.com/rss/news/).
- **AI-assisted VBIOS unlock of a hidden RTX 3050 power cap** — SkatterBencher used Claude-crafted CUDA tools to locate a 37.5 W VBIOS row, reaching 2036 MHz — published 10:00 ET 4 Dec, before this window (see just-missed footnote).

## Just missed the window (footnoted once)

- **RTX 3050 hidden 37.5 W VBIOS limit via AI-built CUDA tools** — Tom's Hardware, published 2026-12-04 10:00 ET, ~7h45m before window open. [Source](https://www.tomshardware.com/pc-components/gpus/overclocker-uses-claude-to-crack-a-three-year-old-rtx-3050-bottleneck-ai-built-cuda-tools-expose-a-hidden-37-5-w-vbios-power-limit).

## Coverage notes

Verified report units: 7 (1 hardware lead, 1 benchmark/correctness lead, 5 inference-engine roundups) plus 1 just-missed footnote; 0 new base-weight releases, 0 in-window community quants. Ledger dedupe suppressed all previously reported Qwen4 open-weight/quant/recipe items and prior engine waves from the 12-04 fires. Sources: JPR, TechPowerUp, Yahoo Finance, syncsan/HN, and the five upstream engine repos (llama.cpp, vLLM, SGLang, TensorRT-LLM, Ollama), each with exact in-window commit timestamps. Dead/unavailable lanes: r/LocalLLaMA (search.rss and new.rss both 404), Hugging Face creation feed (all uploads post-fire, excluded), web_search backend failed several queries (feeds/APIs used instead), VideoCardz feed failed fetch, TechPowerUp/Register deep-link guesses 404 (cited to in-window feed entries or working URLs). No padding with out-of-window material.
