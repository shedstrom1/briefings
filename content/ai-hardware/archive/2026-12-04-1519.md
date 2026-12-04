# AI Hardware & Local Models Brief — Intel Arc Pro B65 Super, Qwen4 Lands on 4GB Cards

**Window:** 2026-12-04 08:42 EST → 2026-12-04 13:14 EST (midday fire, ~4.5h)

**TL;DR**
- **Intel launched the Arc Pro B65 Super** workstation GPU at 09:34 EST: same 20 Xe2 cores and 32GB as the B65, but 2.75 GHz / 260 W and a claimed 91% of the B70's AI-inference performance.
- **Qwen4 (reported this morning) is now running across the whole local-VRAM ladder** — a 4.125-bpw TurboQuant tier, a GPU-free CPU quant, and a Strata fork that puts a 35B MoE on a 4 GB laptop card — all from new in-window uploads.
- **vLLM merged native Qwen4 MoE support** (12:23 EST) plus load-time NVFP4 planning; **llama.cpp tuned its Vulkan flash-attention for RDNA3/4** at 13:04 EST.
- **Two novel quantization schemes** — `qsa-kit` (bolt-on sparse attention for any GGUF) and the Synchopate "drop-in engram" trunks — change what existing models can do without retraining.
- No new base-weight flagship was first-disclosed in this window; the model section is community spins only.

## AI hardware and silicon

**Intel launches Arc Pro B65 Super: 32GB, 2.75 GHz, 91% of B70 AI inference for workstation builds** — Event date: 2026-12-04 (09:34 EST). Intel added a higher-clocked variant of its Arc Pro B65 workstation GPU, keeping the 20 Xe2 cores, 160 XMX engines and 32GB GDDR6 on a 256-bit bus at 608 GB/s, but raising boost clock from 2.4 to 2.75 GHz and board power from 200 to 260 W. Intel's own benchmark suite puts the card at up to 91% of the Arc Pro B70's AI-inference performance despite the B70's 32 Xe2 cores and 256 XMX engines — a clock-and-power play, not a silicon change. Cards ship through AIB partners starting December 3; ASUS already has a UGen 32GB blower model, and pricing is partner-dependent (the standard B65 listed around $910–$1,450).
- **Why it matters:** It targets the exact 32GB single-card slot where 27B-class and now 35B-A3B models fit, offering a cheaper route to B70-class inference throughput. The 91% figure is a vendor claim on a specific inference suite, not a general workstation or gaming result.
- **Local inference:** 32GB VRAM class, ~608 GB/s; a single card holds Qwen3.8-27B / Qwen4-35B-A3B class models at 4-bit, and Intel promotes 4-card scaling for larger MoEs.
- Source: "Intel Launches Arc Pro B65 Super Workstation Graphics Card", TechPowerUp, 2026-12-04 09:34 EST — https://www.techpowerup.com/355482/intel-launches-arc-pro-b65-super-workstation-graphics-card
- Source: "Intel Arc Pro B65 Super Pushes Boost Clock To 2.75 GHz…", Wccftech, 2026-12-04 09:53 EST — https://wccftech.com/intel-launches-arc-pro-b65-super/

## Model releases

No new open-weight flagship was first-disclosed in this window. Qwen4-35B-A3B, its first-party GGUFs and day-0 recipes were already reported in the 08:42 and earlier fires; only community spins on those weights (below) are new here.

## Community spins and quantizations

**YTan2000 ships two bespoke Qwen4 quant formats — TQT and FNT-512 — with the MTP draft baked in** — Event date: 2026-12-04 (12:58 EST). The repo quantizes Qwen4-35B-A3B to TurboQuant Trellis (TQT, 4.125 bpw, 31.36 GB, KLD 0.0580 vs BF16) and FNT-512 (TQ_XS, ~3.1 bpw, 27.19 GB, KLD 0.1074), both using Hadamard rotation before low-bit quantization and both embedding the native IQ4 MTP draft layer plus a 40,960-token pruned draft vocabulary. The custom `TQT` (type 306) and `FNT-512` tensor types require tqLLM 2.0.0+ and will not load in stock llama.cpp, Ollama or LM Studio; Apache-2.0.
- **Why it matters:** A new quantizer family with published KLD figures, and the built-in MTP drafter means speculative decoding works without a separate draft file.
- **Local inference:** TQ_XS targets 16 GB V100 / 24 GB GPUs; with `--qsa-from 4096` the TQT tier reaches 256K context on a single 24 GB RTX 3090 or Apple Silicon Mac.
- Source: HF model card "YTan2000/Qwen4.0-35B-A3B-TQ", created 2026-12-04 17:58 UTC — https://huggingface.co/YTan2000/Qwen4.0-35B-A3B-TQ

**Synchopate's MaxQ line runs Qwen4-35B-A3B with zero GPU, using swappable "engram" shards** — Event date: 2026-12-04 (12:42 EST). A donor-free GGUF lineup (Q8-Smart, MaxQ-32GB, MaxQ-24GB) built for commodity 24/32/64 GB CPU workstations, paired with llama-modchip v3.3.0. The trick is a modular `--ple` engram shard (MXFP4, SignedQ2_0, or a custom VQ3_64 type) that gets around Qwen4's 160M×128 PLE table being unquantizable by standard QK_K=256 K-quants; the 2.01 GB standalone MTP file is folded into `blk.40`, saving 0.8–1.1 GB and enabling RouteCrack 2.0 speculative decoding. Most trunks run on unmodified llama.cpp (b12981+); the 24 GB / VQ3_64 tier needs llama-modchip. Not loadable in Ollama or LM Studio.
- **Why it matters:** It is a concrete path to running the day's flagship MoE on RAM alone, with published SHA-256 checksums and explicit runtime caveats.
- **Local inference:** 24 GB / 32 GB / 64 GB system RAM, no GPU required for two of the three trunks; the 24 GB tier needs the custom-modchip runtime.
- Source: HF model card "Synchopate/Qwen4-35B-A3B-MaxQ-GGUF", created 2026-12-04 17:42 UTC — https://huggingface.co/Synchopate/Qwen4-35B-A3B-MaxQ-GGUF

**ANTRUhub's 4gbVramStrata puts a 35B/40B MoE on a 4 GB laptop GPU** — Event date: 2026-12-04 (12:37 EST). An MIT-licensed Strata fork (v0.1.67, snapshot dated today on branch `feat/qwen4-1m-context`) that keeps the whole model in system RAM and streams only the hottest expert slice over PCIe into a 4 GB card, with the CPU computing what will not fit. Reference hardware is an RTX 3050 Laptop 4 GB + Ryzen 5 5500U + 32 GB DDR4-3200; the project says every speed number comes from eight runs on a quiet machine with an append-only log, and that a route-tail skip alone is worth 13–16% of decode on the small card. It is software, not weights.
- **Why it matters:** It pushes the floor for Qwen4-class 1M-context MoEs below the 16 GB cards most local-AI advice assumes.
- **Local inference:** 4 GB VRAM + 32 GB RAM minimum; expert streaming over PCIe 3.0 with three measured memory tiers (VRAM ~150 GB/s, RAM ~45 GB/s, PCIe 6–8 GB/s).
- Source: HF model card "ANTRUhub/4gbVramStrata", created 2026-12-04 17:37 UTC — https://huggingface.co/ANTRUhub/4gbVramStrata

**`qsa-kit` grafts Qwen sparse attention onto an existing GGUF without retraining** — Event date: 2026-12-04 (12:33 EST). A toolkit that copies a GGUF unchanged, adds FP32 indexer weights trained against the model's own attention maps, and writes the metadata a patched llama.cpp needs. The patch extends the qwen35 block-sparse CUDA kernel to head dimensions 64/128/256 and enables QSA for llama, qwen2, qwen3 and qwen35 on CUDA and CPU; `LLAMA_QSA_DENSE=1` restores full attention on the same file. It ships pretrained indexers for Ternary-Bonsai-2.5-27B; Apache-2.0 toolkit, MIT patch.
- **Why it matters:** Sparse attention becomes a bolt-on for existing local models rather than an architecture you must train in, with a documented fallback.
- **Local inference:** Applies to any GGUF of the four supported architectures; adds small FP32 indexer tensors, no re-quantization of base weights.
- Source: HF model card "sahenjp/qsa-kit", created 2026-12-04 17:33 UTC — https://huggingface.co/sahenjp/qsa-kit

**fajardc applies GSQ-RCO end-to-end tuning to Inkling-2-Mini** — Event date: 2026-12-04 (12:59 EST). A single 11.60 GB (10.80 GiB) IQ3_S GGUF at 3.56 bpw over 26.07B weights, built by one person on a home desktop (Ryzen 9 5900X, 64 GB RAM, RTX 3090 + 3070 Ti). It follows ISTA/DAS Lab's RCO allocation at 3.50 bpw, then uses GSQ (Gumbel-Softmax Quantization) refined against Hessians from 393,216 tokens and a final end-to-end tune of block scales, norms and routers against BF16 outputs. 1M context; vision needs ISTA's separate mmproj; Apache-2.0.
- **Why it matters:** A reproducible low-bit recipe for a looped reasoning MoE that fits comfortably on one 16 GB card.
- **Local inference:** 11.6 GB weights — 16 GB GPU class; 1M-token context; DSpark draft GGUF available separately.
- Source: HF model card "fajardc/Inkling-2-Mini-GSQ-RCO-GGUF", created 2026-12-04 17:59 UTC — https://huggingface.co/fajardc/Inkling-2-Mini-GSQ-RCO-GGUF

*Also noted (community, all created in-window):* attention-is-all-i-want's Qwen4-35B-A3B-Uncensored-MSA (09:55 EST) and Qwara's Qwen4 Unsloth-abliterated GGUF are fresh abliteration spins on today's flagship; mradermacher's Mzansi-Qwen3.5-2B (09:53 EST) is a South-African multilingual quant; Cold-ServeLabs' Kessan-15B-A2.5B (12:42 EST) is a Japanese-finance MiniCPM5 quant; Cudecnik's Qwen3.8-Flash-Next steering matrix (13:13 EST) adds activation-steering control vectors. Several other Qwen4 uploads (ds41 base, cvgro Heretic, anik-jha 16GB REAP) landed after the 13:14 wall and are excluded.

## Inference software and benchmarks

**vLLM lands native Qwen4 MoE support and load-time NVFP4 planning** — Event date: 2026-12-04 (12:23–13:13 EST). In-window merges include #71659 "Add Qwen4 MoE" (12:23 EST, with AMD co-authors), #64766 which plans b12x NVFP4 W4A16 linear token counts at load time (13:13 EST), #65254 MegaMoE NVFP4 per-scale loading, #63800 routing AITER Triton MXFP4 MoE over local experts under EP, plus Gemma4 MTP KV-sharing targets (#71205), NVFP4 loading under NVIDIA Confidential Computing (#69945) and a Kimi-K3 thinking-effort 400-vs-500 fix (#69623).
- **Why it matters:** Native Qwen4 MoE support in vLLM closes the loop on this morning's open-weight release; the NVFP4 fixes are the practical path to serving it at low precision on Blackwell-class hardware.
- **Local inference:** Qwen4 MoE serving is datacenter-first (FP8 ~40 GB + host-resident n-gram table); the NVFP4 paths target SM100/SM110 and ROCm EP configurations.
- Source: vLLM commit feed, 2026-12-04 12:23–13:13 EST — https://github.com/vllm-project/vllm/commits/main/

**llama.cpp tunes Vulkan flash-attention for RDNA3/4 and hardens OpenVINO NPU support** — Event date: 2026-12-04 (13:04 EST). Builds after v1.1.1 include #33683, a tuned Vulkan flash-attention "flip" shader for RDNA3/4 large ubatches (13:04 EST), #33652 bringing OpenVINO CI fixes, new models, NPU improvements and Q2_0 support, plus a workaround for misplaced `layernorm_rms_eps` metadata (#33693), a GPT-2/StableLM conversion fix after the generator migration (#33677) and optimized s390x CPU kernels (#33260).
- **Why it matters:** AMD Vulkan and Intel NPU users get directly usable throughput and compatibility improvements in the stock build.
- **Local inference:** Vulkan RDNA3/4 (e.g. RX 9070/7900 class) large-batch prefill/decode; OpenVINO NPU and CPU; no discrete NVIDIA GPU needed.
- Source: llama.cpp commit feed, 2026-12-04 13:04 EST and earlier in-window — https://github.com/ggml-org/llama.cpp/commits/master/

**SGLang fuses Kimi-K3 and KDA decode paths; TRT-LLM adds VisualGen FP8** — Event date: 2026-12-04 (12:21–12:39 EST). SGLang merged #54866 (SM107 MTP decode-verify and ReplaySSM fold, 12:39 EST) and #54542 (fused cluster-per-token Lamport AR + residual + attention-residual + RMSNorm for Kimi-K3, 12:37 EST), plus KVShard-over-Mooncake storage (#46943) and linker-layer pipeline parallelism (#53143). TensorRT-LLM added a VisualGen warp FP8 per-token quant tactic with a cache-miss fix (#22652, 12:21 EST) and PyTorch-inference workflow annotations (#20856). Ollama had no in-window commits.
- **Why it matters:** Continued per-kernel optimization on Blackwell's SM107 and Kimi-K3, with KV offload to shared storage for longer contexts.
- **Local inference:** SM107 (Blackwell/Rubin) and ROCm datacenter paths; KVShard/Mooncake target multi-node KV tiers rather than single-GPU desktops.
- Source: SGLang commit feed — https://github.com/sgl-project/sglang/commits/main/ ; TensorRT-LLM commit feed — https://github.com/NVIDIA/TensorRT-LLM/commits/main/

## Just missed the window

None this run. (An overclocker used Claude to find a hidden 37.5 W VBIOS limit on an RTX 3050 — Tom's Hardware published it at 05:00 EST, well before this window, and HN resurfaced it at 10:44 EST; it stays out.)

## Coverage notes

- **Verified report units:** 14 — 1 hardware lead (Intel B65 Super), 0 new base-weight releases, 6 community/quant units, 4 inference-software units, 3 also-noted community items. No audio or email was suppressed; report written and delivered.
- **Dedupe:** ~10 candidates suppressed as already-reported from the 08:42 and earlier fires — Qwen4 base release, its first-party GGUFs and day-0 recipes, Qwen4 arch support (Transformers #51678 / llama.cpp #33626), V-Color 128GB RDIMM, YMTC NAND-overtake, and the Qwen4 recipe #71737. Five Qwen4 quant uploads created 18:19–18:42 UTC were past the 18:14 UTC wall and excluded. No repeat "just-missed" footnotes.
- **Out-of-scope/out-of-window:** Intel Foundry equity-investment chatter (finance), Ryzen 5 7525U rebadge (no AI silicon), the Jensen Huang chip-smuggling hearing and Chinese-satellite A800 story (policy), GIGABYTE IITSEC demo (08:25 EST, pre-window), enterprise-SSD roadmap roundup (08:00 EST, pre-window).
- **Lane health:** web_search backend down all run; discovery ran on Tom's Hardware, TechPowerUp, ServeTheHome, The Register, HN/Algolia, HF model API and the GitHub commit APIs (Bing HTML used only to resolve article URLs). r/LocalLLaMA dead (captcha), VideoCardz feed failed, Register hardware feed 404; HF createdAt is capped around 100 records so the community sweep is partial. Leading stories read in full from multiple independent sources.
