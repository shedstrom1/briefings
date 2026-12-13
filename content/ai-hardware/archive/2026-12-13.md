# AI Hardware & Local Models Brief — Dec 13: 35B MoE at 125 tok/s on a single 16 GB card; 1-bit Swift on 12 GB GPUs

**Window:** 2026-12-12 17:45 → 2026-12-13 08:23 EST (UTC Dec 12 22:45 → Dec 13 13:23). Previous fire: Dec 12 19:23 (catch-up). A quiet Sunday-overnight window for silicon — but the 16 GB-class local-inference ecosystem did the talking: three verified Qwen4-ecosystem quant items, 85 inference-stack commits, and 2,297 new Hugging Face repos (exhaustive sweep).

**TL;DR**

- **Update on the Dec 7/8 Unbound ledger entries:** kpetzr published a single-file MXFP8 "Basalt v2" pack of Qwen4-35B-A3B-Unbound v1.3 with the DFlash2 drafter + MTP head embedded — measured on one RTX 5070 Ti 16 GB + 62 GB RAM: **125.1 tok/s decode across the full 125K window**, 11.4K tok/s prefill, 14.7 GiB VRAM. 4,011 downloads in ~7 hours.
- **QUASAR-QAT** — a new quantization-aware-training effort (arXiv:2608.13966) — released a 12-tier QAT GGUF ladder of Swift-Qwen4-35B-A3B: the only **9.74 GB 1-bit IQ1_S** tier (12 GB GPUs / 16 GB Macs), claims **−7% to −36% KLD** vs every public Swift quant at matched size, and Q4_K_M (21.54 GB) matches BF16 reasoning (GPQA-D 81.3% vs 79.8%).
- **mradermacher** shipped a 17-tier imatrix ladder for FahadPrimeX-HexaQwen4-28B-A3B — a Qwen4-exp fine-tune whose base repo (Dec 9) was tiny and unreported: IQ1_M 19.1 GB → Q6_K 45.3 GB, **1,968 downloads in ~5 hours**.
- **Inference stacks:** 85 commits overnight across llama.cpp/vLLM/SGLang/TensorRT-LLM/Ollama/ComfyUI with zero release tags — vLLM takes KV-offload store copies off the host critical path; SGLang lands Mistral-Large-4 fast paths, DSpark MXFP4-on-NVFP4 for DeepSeek-V4.1, and H20 Triton configs for Qwen4-35B-A3B; llama.cpp mtmd gains Phonon TTS support.
- **Silicon:** no verified new launches in-window. In-window re-coverages (Huawei 4096-DQ HBM, Baidu B300 stash, Meta Muse Charm, Intel 4970K BFC) all anchor to pre-window events and were suppressed per the ledger.

## AI hardware and silicon

No verified in-window silicon disclosures — a quiet Sunday-overnight window, and no MLPerf drops. The in-window press re-coverages all anchor to events that pre-date the window and were suppressed under the ledger rule: Huawei's 4096-DQ custom HBM (Tom's Hardware, Dec 13 08:05 EST; underlying IEEE ISSCC draft-agenda disclosure Nov 23 + Bloomberg Nov 26 — a whole-file ledger grep confirms it was never reported, so this is an out-of-window event, not a repeat), Baidu's scrubbed 6,144× B300-class leak (Tom's, Dec 13 07:05 EST; already footnoted at the Dec 12 fire — footnote used, never again), Meta's Muse Charm keychain AI device (CNX Software, Dec 12 23:00 EST; launched Dec 1–3), and the Intel Core Ultra 9 4970K BFC leak (Tom's article Dec 12 10:40 EST — pre-window itself; gaming-focused, no AI angle). One borderline river item — Bloomberg's report (Dec 13 01:20 EST) that Huawei's Ascend AI-chip shipments topped 1M units in 2026 — was not chased: the underlying Huawei statement predates or coincides with window start, the 1M figure was already circulating by Dec 12, and the ledger tracks Ascend milestones (Dec 2).

*Local inference:* N/A — no verified in-window hardware events.

## Model releases

No new first-party base weights in-window. The exhaustive Hugging Face `createdAt` sweep (2,297 new repos across the window, both boundaries reached) shows the top non-quant repos are L1–L2 hobby/edge projects; no base release targets DGX-Spark or 16 GB-class hardware. Five gated-base families returned HTTP 401 on base-repo fetches and are logged as leads, not items: zenlm/zen7 (incl. zen7-mini-35b-a3b-GGUF, D1,034), Coot-AI coot-1.0 (nano/mini/pro, Qwen3.5-based tool-calling), EMT ANTARES-3.1-Supernova, WonseokJayJung ZERA-35B (L10), and Aitherium AitherZeal-35B-v2.1-PTQ1_0-MoTE (ternary; Aitherium was footnoted Dec 5 — never again). Established bases kept drawing quant waves: DeepSeek-V4-Flash (base Apr 2026, 2,361 likes) picked up a new GGUF repo with 16,620 downloads in under 10 hours, and Tencent Hy4-flash (base Nov 17) drew four in-window quant repos — both folded into the bundle below.

*Local inference:* N/A — no verified in-window base releases.

## Community spins and quantizations

**Update on previously reported (Dec 7/8 Unbound entries): single-file MXFP8 Basalt pack runs Qwen4-35B-A3B-Unbound v1.3 at 125 tok/s on a 16 GB card** — event Dec 12 20:34 EST (repo created 01:34 UTC Dec 13)

kpetzr published a single-file 8-bit MXFP8 `.basalt` v2 pack (57.623 GiB, SHA-256 verified, 19/19 internal section hashes OK) of nokeep's Qwen4-35B-A3B-Unbound v1.3 agentic fine-tune, converted directly from BF16 with the official jesdga95/basalt converter and shipped with the RadixArk DFlash2 speculative drafter plus v1.3 `mtp.*` tensors embedded — routed experts MXFP8 (layers 0–39), dense projections Q8_0, PLE n-gram table Q8_0, LM head INT8. Measured on a single RTX 5070 Ti 16 GB (SM120a Blackwell) + 62 GiB host RAM under Basalt v0.7.3 (256K int8 elastic KV, `--ple-io direct`, vision off): 40 s cold load, 14.7 GiB VRAM + 20.2 GiB host RAM with zero SSD expert spillover, 7,836 tok/s prefill at 16K prompt, 416.0 tok/s structured/code decode (DFlash2 acceptance 94.5%, avg draft length 6.72), and the headline number — **125.1 tok/s decode across a full 125,281-token window** with an 11,424 tok/s prompt read (11.0 s) and 5/5 needle recall. 4,011 downloads in the first ~7 hours.

Why it matters: the strongest "what runs where" datapoint of the window — a 35B-A3B MoE with an embedded spec-drafter holding full 125K context above 120 tok/s on one consumer 16 GB card plus system RAM, exactly the 5060 Ti/5070 Ti 16 GB tier. MXFP8 conversion from BF16 is deterministic rounding (no calibration set), preserving the full v1.3 agentic tuning while enabling native Blackwell FP8 tensor-core prefill — and 94.5% structured-drafter acceptance shows embedded speculative decoding is now a shipping quant practice, not a lab trick.

Local inference: RTX 5070 Ti / 4080 / 5080-class 16 GB cards with 32–64 GiB system RAM; `--ple-io direct` keeps the Q8_0 n-gram table out of host RAM, `--vision off` frees ~1.6 GiB VRAM for the expert cache. Apache-2.0 weights (Unbound v1.3 + Qwen4 base + DFlash2 drafter), MIT converter/runtime.

Source: kpetzr/Qwen4-35B-A3B-Unbound-MXFP8-Basalt model card, Hugging Face — repo created 2026-12-13T01:34Z (Dec 12 20:34 EST), 4,011 downloads last month: https://huggingface.co/kpetzr/Qwen4-35B-A3B-Unbound-MXFP8-Basalt

**QUASAR-QAT's 12-tier QAT ladder puts a 1-bit Swift-Qwen4 on 12 GB GPUs and 16 GB Macs** — event Dec 12 22:19 EST (repo created 03:19 UTC Dec 13; card dated 2026-12-13)

New quantizer QUASAR-QAT — paper arXiv:2608.13966, "Lowering the Loss Floor of Quantization-Aware Training with Loss-Aware Reconstruction" — published quantization-aware GGUFs of ukisai/Swift-Qwen4-35B-A3B (the reasoning-efficiency fine-tune this ledger reported Dec 11; up to ~50% fewer thinking tokens), spanning 9.74 GB to 38.61 GB across 12 tiers (IQ1_S → Q8_0). Vendor-measured full-vocab KL divergence against the 67.4 GB BF16 reference on identical chunks: it claims to outperform every public Swift-Qwen4 GGUF at every matched size — −7% to −36% KLD across three protocols (Wiki-512/Wiki-2048/Chat) against both ukisai repos — including the only 9.74 GB 1-bit IQ1_S release anywhere (8.94 GB VRAM, 173.9 tok/s, GPQA-Diamond 62.6% at 6.9× compression). The Q4_K_M tier (21.54 GB, 3.1× smaller) matches BF16 reasoning: 81.3% GPQA-Diamond vs 79.8%, 79.2% AIME 2025 avg@4 vs 80.0%, 90.2% HumanEval+ — beating same-size ukisai IQ4_NL on all three. Every tier embeds the Dec-7 MTP draft head and a root vision `mmproj` (BF16 903 MB / Q8_0 614 MB), pre-pairs a 0 GB-VRAM SSD n-gram PLE split (11.52 GB IQ4_NL for 1–4-bit tiers, 21.76 GB Q8_0 for 5–8-bit — instead of a mandatory 40.96 GB), and uses 100% standard GGML quant types: zero custom kernels, native Metal/CUDA/Vulkan/CPU speed. 1,521 downloads and 11 likes in ~10 hours.

Why it matters: QAT quants with a published loss-floor methodology are challenging post-training quantization at the small end, and the ladder's explicit hardware-fit map — 12 GB GPU (3060/4070) → IQ1_S; 16 GB (4080/5080) → IQ3_XXS (15.52 GB, 80.3% GPQA-D); 24 GB (3090/4090) → Q4_K_M; 32 GB (5090) → Q5_K_M; 48 GB+ → Q6_K/Q8_0 — is the clearest tier-per-card guidance published for this base. Embedded MTP heads and 0 GB PLE splits becoming standard release furniture says speculative decoding and n-gram tables are now first-class citizens of quantization, not add-ons.

Local inference: 135.4–173.9 tok/s decode and 4,990–6,247 tok/s prefill measured on an RTX 6000 Ada (llama-bench −p 512 −n 128 −ngl 99); per-tier fit from 12 GB VRAM to 48 GB GPUs / 64 GB unified-memory Macs. Apache-2.0 inherited; one-click via `ollama run hf.co/QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF:Q4_K_M` or `llama-server -hf` with `--spec-type draft-mtp`.

Source: QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF model card, Hugging Face — repo created 2026-12-13T03:19Z (Dec 12 22:19 EST): https://huggingface.co/QUASAR-QAT/Swift-Qwen4-35B-A3B-GGUF
Source (base context): ukisai/Swift-Qwen4-35B-A3B — ledger entry Dec 11 (Basalt wave); base repo created 2026-12-07T18:55Z, 353 likes.

**mradermacher's 17-tier imatrix ladder for FahadPrimeX-HexaQwen4-28B-A3B** — event Dec 12 22:03 EST (repo created 03:03 UTC Dec 13)

mradermacher shipped i1 (imatrix) GGUF quants of FahadPrimeX-HexaQwen4-28B-A3B — a qwen4exp-architecture fine-tune of Qwen/Qwen4-35B-A3B whose base repo was created Dec 9 and is tiny (0 likes, 82 downloads; pre-window, unreported at the time). The ladder runs from IQ1_M 19.1 GB (mradermacher's own note: "mostly desperate") through Q6_K 45.3 GB, with Q4_K_S 30.8 GB flagged "optimal size/speed/quality" and Q4_K_M 31.8 GB "fast, recommended"; it is a vision model, with mmproj files in the static-quant sibling repo. 1,968 downloads in the first ~5 hours.

Why it matters: the download velocity — ~2,000 in 5 hours against a base repo with 82 lifetime downloads — is this window's clearest signal that the Qwen4-exp 28B-A3B variant finds an audience the moment standard imatrix quants land: the mradermacher ladder functions as a distribution event for small bases. The model page lists 48B parameters under architecture qwen4exp, consistent with the PLE n-gram table inflating total params well beyond the 28B-A3B naming.

Local inference: IQ1_M–IQ2 tiers (19–22 GB) for 24 GB cards; Q4_K_S/M (30.8/31.8 GB) for 40–48 GB GPUs or unified-memory Macs; static quants + mmproj in the sibling repo (…-GGUF).

Source: mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-i1-GGUF model card, Hugging Face — repo created 2026-12-13T03:03Z (Dec 12 22:03 EST), 1,968 downloads last month: https://huggingface.co/mradermacher/FahadPrimeX-HexaQwen4-28B-A3B-i1-GGUF

**In-window quant wave (bundle)** — the exhaustive HF sweep logged 2,297 new repos in-window; quant-relevant highlights (timestamps + download counts sweep-verified via the HF API; cards not individually fetched):

- **Update on the Dec 8 karwin7664 FITQ ledger entry:** VoltaXceed VTQ ladder refresh — 7+ new repos in-window (05:57–09:31 UTC), 2.2–5.1 bpw tiers tagged VTQ; successor to the Dec 8 zero-imatrix FITQ-128 ladder (Korean Qwen4-35B-A3B, 64K Hangul vocab, official Dec-7 MTP e45bb95 embedded).
- **Uncensored-Qwen4 churn continues:** mikeirvo/Qwen4-35B-A3B-Uncensored-GGUF D2,421 (created 4 minutes after window start, Dec 12 17:49 EST); cluster pattern reported Dec 4/7/9/12.
- **mradermacher Neona-Rocinante-12B-65-35-GGUF** D1,812 (Dec 12 18:50 EST) — new-family ladder.
- **ljingjing/deepseek-v4-gguf** D16,620 in under 10 hours (Dec 12 22:47 EST) against the established DeepSeek-V4-Flash base (Apr 2026, L2,361) — a quant wave on an old base, likely trending-driven.
- **flintglass Prism agent-tier expansion** (series reported Dec 1/2/7): PrismMCP-Clean-27B D770, Gemma-4-E4B-PrismParse D945, PrismCite D765, PrismVerify-Clean D755, PrismTool-Inkling D709, PrismExtract-4B D532.
- **Tenstorrent open-accelerator wave:** Xylolabs tt-models — gemma-4-12B-it and medgemma-2-26B-A4B-it tagged `bfp4,blackhole,p150` (Dec 13 06:34 EST), Nanbeige4.3-3B Tensix BFP8/BFP4, plus the NVFP4 factory ladder; conjugate-lab Inkling-2-Mini-Uncensored-TT-2xP150a (vLLM on 2× P150a).
- **Mobile-NPU / Hexagon-QNN wave:** MOSS-Image on Snapdragon 8 Elite/Gen5 via QNN (sebekblessing moss-base-qnn-8elite), kanana-2 ASR on QNN HTP v81 (JunhoKang), epicrealism-cast-npu SD IP-adapter across 8gen2→elitegen5 (latentdivergence), HexPiston-Qwen4 DFlash2 for Android (egavrin) — phone-NPU inference as a shipping pattern.
- **Apple ANE/CoreAI port wave** (alexpospekhov; Dec 1 jbilcke/timestral pattern continues): Nemotron Embed/Rerank/Vision/PageElements, Kumo Forecast, Cosmos-Embed, EGM-4B, StormScope GOES/NSRDB, cBottle, FourCastNet3-MLX — on-device Apple-ecosystem models.
- **oneiron-dev DFlash2/DSpark draft-GGUF factory:** 10+ targets in-window (Qwen3-14B, Qwen3.5-4B, Qwen3.6-35B, Nanbeige4.3-3B, Ornith-1.5-35B/9B, gemma-4-26B-A4B, Muse-Glimmer-30B, MiniCPM5-2B/15B, MiniCPM-V-4.7-35B) — speculative-drafter GGUFs becoming a product category.
- **Swift-Qwen4 churn after the Dec 11 wave:** luispabon SHI4 Vulkan build D901, CreeJee GSQ-RCO multilingual-fix D950, mradermacher i1 D889; TizzyT566 ships a DeepSeek-V4.1-Flash-1017 NVFP4-GGUF tier (NVFP4 format in GGUF distribution).
- **Small-model wave:** Yiriru gemma-4-E4B/E2B pure GGUF D756/D811, h4ruka Vega-31B-it-v2-SimPO (Japanese RP, gemma4 base) D705, dendriteholdings Ingot-XXIII-9B-Q2 D911, jimmy77733 NOUS-3B D762, MrBubbaJ Bubba1.7b (LFM3-based) D619, Ali787 pawlet-models D857; Bilge-9B Turkish churn continues (pattern reported Nov 11/Dec 11).

*Local inference:* the bundle spans the full fit spectrum — 12–16 GB GGUF tiers, 24 GB Prism tiers, Tenstorrent P150a racks (open accelerator), phone NPUs (Snapdragon 8 Elite/Gen5, Hexagon), Apple ANE/CoreAI, and VRAM+host-RAM hybrid packs.

## Inference software and benchmarks

**85 commits overnight across the inference stacks; zero release tags in-window** — events Dec 12 17:45 → Dec 13 08:23 EST; commit timestamps verified via the GitHub API (primary source). Two commits that landed minutes after window close (llama.cpp #34574 at 13:24 UTC, vLLM #67561 at 13:25 UTC) are excluded per the window rule.

**llama.cpp (13 in-window; no release since b13171, Dec 11):** mtmd gains Phonon TTS model support (#34439, 06:33 EST) — the Gradium Phonon on-device TTS family (reported Oct 20) now runs through the standard multimodal path; SYCL lightning-indexer VEC/XMX optimization (#31313) for Intel GPUs; dflash mrope section generation (#34486) and a qwen4 ple_n_heads sanity check (#29286); a GGML_HEXAGON_STUB build mode for host-side backend testing; server Responses tool-call completion fix (#31638); PNM/TGA restored to the wuffs image vendor (#34512).

**vLLM (21 in-window; no release since v0.35.0, Dec 8):** the KV-offload tiering cluster continues — #71301 takes store copies off the host critical path (the set's perf headline), plus CPU-tier KV-hint outcome counting (#73835, #73369), drain partial-store sizing (#73777), HiSparse KV-layout matching for non-MLA models (#73213), namespace-cache dtype derivation (#56928), and pending-commit release on zero-hit lookups (#73351); MultiConnector piecewise prefix loading (#54240); gptq_gemm and ExllamaLinearKernel removed (#73517); ROCm Qwen4Exp PLE table pinned at exact size (#72527); Qwen GatedDeltaNet batch invariance (#69488); a ROCm Muse Spark monokernel pass (compile launchers once, fail-stop on peer timeouts); DeepseekV32Model skips unbuilt indexer weights (#68970).

**SGLang (42 in-window — the busiest stack; no release since v1.0.0, Dec 4):** mistral-large-4 model fast paths with tiled SSMax, KV-sharing pipeline stages, and mixed NVFP4/FP8 experts; DSpark draft MXFP4 experts served on NVFP4 DeepSeek-V4.1 for SM90/SM120 (#55712); AMD DSA MXFP4 latent KV encoder + Triton sparse-MLA readers (#54178); H20 Triton 3.8.0 MoE configs for Qwen4-35B-A3B FP8/BF16 TP1/2/4 (#56573) — first-class configs for the China-market 96 GB card; the MLA prefill CUDA-graph capture series 1/6–3/6 (#55301, #55303, and one with a truncated sweep number); nemotron_decision packed-read speedup on Blackwell (#52625); minimax NVFP4 MegaMoE inputs routed and staged in one launch (#56354); kimi-k3 shared-expert DWDP on pure-TP prefill (#54663); Ascend Mooncake device-init fix (#55560); Kimi-K2.5/K3 image preprocessing kept on GPU under ROCm (#56165); gemma4 FA4 image masks scoped to sliding-window layers (#51884).

**TensorRT-LLM (6 in-window; no release since v1.4.0rc6, Dec 9):** Cosmos3 Nano Sim Bimanual — chunked causal video generation driven by an action trajectory; MiniMax-H3 FA4 tail split + gate_up work slots + per-request row-timestep plan (#23845); CuTe DSL HardwareInfo occupancy queries now ensure an active CUDA context.

**Ollama (1 in-window):** mlxrunner Qwen MoE routed-expert Metal kernels (#20340, Dec 12 22:44 EST) — Apple-silicon Qwen MoE expert kernels on the MLX runner path. Both recent releases (v0.40.22 Dec 5, v0.40.21 Dec 4) are pre-window.

**ComfyUI (2 in-window; no release since v0.48.0, Dec 9):** avoids useless weight dequantization in some cases (#18415); SAM3 Detect node face-detection fix (#18394).

MLX (0 commits since v0.32.5, Nov 25) and ktransformers (0 since v0.7.2, Oct 15) were quiet; turboderp/exllamav3 returns HTTP 404 on both releases and commits (repo renamed/moved — coverage limitation).

Why it matters: the commit mix shows where local serving is heading — KV offload to host RAM (vLLM) and compact n-gram PLE splits (QUASAR) are the two mechanisms keeping 35B-class MoE models on 16 GB cards; MXFP4/FP8 mixed-precision expert serving (SGLang #55712 and the Mistral-Large-4 fast paths) is converging on Blackwell consumer + Hopper; and the H20/Ascend/ROCm configs show the stacks tuning for China-market silicon and AMD/Ascend installs in parallel with CUDA.

Local inference: #71301 (vLLM KV-offload) targets host-RAM-tiered deployments — DGX Spark/GB10-class boxes and 16 GB cards with deep system RAM; #56573 targets the H20 96 GB card; #20340 targets Apple-silicon Metal; the Hexagon/QNN items target phone NPUs.

Source: GitHub REST API releases+commits sweep across ggml-org/llama.cpp, vllm-project/vllm, sgl-project/sglang, NVIDIA/TensorRT-LLM, ollama/ollama, comfyanonymous/ComfyUI, ml-explore/mlx, kvcache-ai/ktransformers — fetched Dec 13 ~08:30 EST; commit authorship timestamps as listed above: https://github.com/ggml-org/llama.cpp/commits/master , https://github.com/vllm-project/vllm/commits/main , https://github.com/sgl-project/sglang/commits/main

## Just missed the window

- **ACE-Music/V1-Flash** open-weight text-to-song: weights landed Dec 11 04:24 UTC — ~42 h before window start (HF repo now L507 / D3,428; GH repo 1,713 stars). In-window activity only: an HN front-page thread at 32 points (Dec 13 04:30 EST), app release v0.1.2 (Dec 13 03:16 EST), and repo pushes. Card claims (read in full at the Dec 12 fire): looped transformer on a Qwen3.5 2B base, up to 10 min of 48 kHz stereo in 30 languages, first audio in 4.4 s on an RTX 5090 / 10.7 s on an M5 Max, runs down to 8 GB laptop GPUs; WildSongBench index 83.28. Apache-2.0 source, weights under the ACE Music v1 Flash Community License. Footnoted once, never again.

## Coverage notes

- **Verified count:** 5 report units (1 update item on the Unbound line, 2 new community-spin items, 1 quant-wave bundle, 1 merge-wave roundup) + 1 just-missed footnote. Zero hardware items and zero base-model releases this window — stated, not padded.
- **Ledger dedupe:** ~30 candidates suppressed as already-reported / footnoted / out-of-window / out-of-scope, including 1 repeat-coverage suppression chain (Baidu B30Z — Dec 12 footnote used) and 0 repeat footnotes. Full suppression list in the ledger fire section below.
- **Sweeps run:** HF `createdAt` river (exhaustive — 2,297 in-window repos, both boundaries reached; the trending API remains down), HN Algolia `search_by_date` (370 in-window stories; weekend-thin — top local-AI item was ACE Music at 32 points), GitHub API releases+commits across 9 stack repos, Techmeme river, Tom's Hardware / ServeTheHome / CNX Software feeds, and 6 multi-angle web searches.
- **Dead ends (two-strike rule):** VideoCardz feed → Cloudflare block (Request ID a51aca609f0738ce); old.reddit r/LocalLLaMA RSS → 403; TechPowerUp RSS → known-404 pattern, not retried; turboderp/exllamav3 GitHub API → 404 (repo moved); five gated HF base repos → 401; three SGLang/TRT-LLM PR numbers truncated in the sweep output are cited by title only rather than guessed.
- **Audio disabled fleet-wide (--no-audio); email-only delivery per job config.**
