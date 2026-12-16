# AI Hardware & Local Models Brief (catch-up): Qualcomm's Qwen4 On-Device Batch; vLLM Rust Frontend Default

**Window: 2026-12-15 17:24 → 21:03 EST** — previous recorded fire → this fire. Watchdog catch-up retry of the missed 17:45 slot (no run was recorded for 17:45); window anchored to the 17:24 fire, the last one that produced ledger entries.

**TL;DR**
- Qualcomm published five official Hugging Face repos (19:44–19:46 EST): pre-exported **Qwen4-35B-A3B** (Unsloth UD-Q4_K_M GGUF for GenieX, Qualcomm's llama.cpp-based runtime), Qwen3.5-4B/9B, Qwen3-Embedding-0.6B and Cosmos-Reason2-2B — on-device deployment assets for Qualcomm devices via AI Hub Workbench.
- vLLM merged a 17-commit wave: `VLLM_USE_RUST_FRONTEND` defaults to `auto` (#72769), Ergo mono-decode megakernel lands on ROCm (#74493) with an MI355X AgentX recipe (#74750), Octave KV enabled on gfx1150 (#72214), FlashInfer fused DCP all-reduce for MLA (#69006).
- llama.cpp shipped three release builds **b13356–b13358** (17:43–18:19 EST): contiguous CUDA tiles per MoE expert (#34805), mtmd F16 K/V attention cast (#34737), SpacemiT cross-build CI split (#34763).
- Every tracked stack was active in-window: SGLang 12 commits (NPU FP8 sparse-KV offload, SwiGLU fusion, linear-attention hooks), Ollama 5 (mlxrunner Clef 2, inkling2 prefill split), TensorRT-LLM 6, ComfyUI 2, MLX 2.
- Community: DavidAU opened a new **Dystopia** family on Qwen3.5-9B (3 repos); the 1214/Qwen4 derivative churn added oQh-3.37bpw MLX, REAP-256E EXL3-2.9bpw, Engram-FITQ-4.0bpw, W2A16 QAD and lossless WARMIND FLARE GB202 tiers. Just missed the window: SemiAnalysis' Jalapeño AgentX 17×-perf/W claim (14:34 EST), Tom's CXL state-of-play (17:11 EST), Superheat's dual-RTX-4090 water-heater server (15:03 EST).

## AI hardware and silicon

**Qualcomm puts Qwen4-35B-A3B, Qwen3.5 and Cosmos-Reason2 in its official on-device catalog** — Dec 15, 19:44–19:46 EST

Five new `qualcomm/*` Hugging Face repos appeared within two minutes of each other: Qwen4-35B-A3B (Apache-2.0), Qwen3.5-4B, Qwen3.5-9B, Qwen3-Embedding-0.6B and Cosmos-Reason2-2B — all tagged for Android/Qualcomm-device deployment. The Qwen4 card ships a pre-exported Unsloth Dynamic UD-Q4_K_M GGUF (2 shards) targeting **GenieX**, Qualcomm's llama.cpp-based on-device runtime, with device-specific assets and performance metrics via AI Hub Workbench and hosted Qualcomm devices. The 35B-A3B card cites Alibaba's Gated DeltaNet linear+sparse attention MoE — 35B total / 3B active parameters, text+image input, 1,048,576-token native context.

Why it matters: Qualcomm's first-party catalog now spans frontier-class open MoE (Qwen4-35B-A3B) and NVIDIA's Cosmos-Reason2 physical-AI reasoning model in llama.cpp GGUF form — a distribution channel that skips per-vendor export friction, and the GenieX path means the same GGUF ecosystem as desktop llama.cpp reaches Snapdragon-class silicon.

Local inference: targets Snapdragon-class Qualcomm devices (AI Hub hosted hardware + GenieX quickstart); the deployable unit for the 35B-A3B MoE is the UD-Q4_K_M GGUF — device-class targets, not 16GB desktop GPUs.

Source: HF API `createdAt` + model card (fetched) — https://huggingface.co/qualcomm/Qwen4-35B-A3B (created 2026-12-15 19:44:21 EST), https://huggingface.co/qualcomm/Qwen3.5-4B, https://huggingface.co/qualcomm/Qwen3.5-9B (19:44 EST), https://huggingface.co/qualcomm/Qwen3-Embedding-0.6B, https://huggingface.co/qualcomm/Cosmos-Reason2-2B (created 19:46:04 EST).

## Model releases

No new first-party open-weight base releases were disclosed in-window. The HF `createdAt` sweep ran FULL coverage (1,000 records scanned, page extended past window start; 574 repos created in-window; 211 base/notable, 153 quant/churn). The notable tier was the Qualcomm catalog batch above plus the DavidAU family below; the remainder is derivative churn. A quiet evening for base weights — consistent with the US-evening / Asia-pre-dawn window.

## Community spins and quantizations

**DavidAU opens the "Dystopia" line on Qwen3.5-9B** — Dec 15–16, 19:24–19:29 EST

Three repos: Qwen3.5-9B-Dystopia-MAX-A-Uncensored-Heretic, -MAX-B-Uncensored-Heretic and Dystopia-EL-Uncensored-Heretic (safetensors; each at L1 within minutes of upload). It extends DavidAU's Heretic (abliteration-lineage) pattern from the November 40B family down to the 9B Qwen3.5 base.

Why it matters: DavidAU is a named community-spin source, and the 9B base is the sweet spot for 16GB-class rigs — three cuts (MAX-A/MAX-B/EL) landing together suggests a tuned series rather than a one-off.

Local inference: Qwen3.5-9B base — 16GB VRAM class at common quant sizes (repos ship safetensors; GGUFs typically follow).

Source: https://huggingface.co/DavidAU/Qwen3.5-9B-Dystopia-MAX-A-Uncensored-Heretic (+ `/DavidAU/Qwen3.5-9B-Dystopia-MAX-B-Uncensored-Heretic`, `/DavidAU/Qwen3.5-9B-Dystopia-EL-Uncensored-Heretic`), created 19:24–19:29 EST.

**Quant/churn bundle — new tiers since the 17:24 fire** (all `createdAt` in-window; HF full sweep)

- *DeepSeek V4.1 Flash 1214 derivatives:* oQh 3.37bpw MLX (Hygaard, L1 — Apple Silicon), REAP-256E-pruned EXL3 2.9bpw (kryat — ExLlamaV3), Engram-FITQ 4.0bpw trellis (karwin7664), lossless CSF TP2-offload WARMIND FLARE for GB202/DGX-Spark class (jcartu), Applied-Ontology HLUT4 (kapitoshkina-ai).
- *Qwen4-35B-A3B derivatives:* NVFP4/MXFP8 Basalt heretic multilingual merge (Acro748), Unbound v1.4 Q5-K-M Basalt w/ dflash2 (jdmsadfS), abliterated W4A16 Merlin for vLLM (halt95), G1-OPD QAD W2A16/W4A16 vLLM+MLX (gc558), FP8/NVFP4 re-ships (capyctl), PLE-free 15GB MLX (Jakevin), SelfForge-35B MLX 3bit (joshuaswarren, L1), SwiftCut weight-editing LoRA FP16/MLX-4bit (cowWhySo).
- *NPU/accelerator ports:* Xylolabs A.X-3.1-Light Mobilint MLA100 (NPU-quantized — a further wave after today's Hexagon batch), Qwen3.8-27B NInfer int8 with dspine/dflash2 speculative decoding (zjwan461).
- *Also:* gemma-4-E2B DE-EN vocab-pruned GGUF (Elias27M), Swift1.5 Qwen3.8-Flash-Next 3.55bpw autoround/GPTQ/marlin (Beling86), cloudmini-3.3 FP8 gemma4 multimodal (waddie), H3-Image reference-fidelity ComfyUI LoRA (Wolf3119), Qwen3-TTS-12Hz ONNX ports (iNdioNicarao).

Why it matters: the 1214 quant ladder keeps descending (new 2.9–3.4bpw tiers across EXL3/MLX/trellis formats) while Qwen4 churn moves to 2-bit W2A16/QAD and PLE-free Apple Silicon fits — both widen what runs on 16GB and unified-memory class hardware.

Local inference: EXL3 REAP tier targets consumer NVIDIA via ExLlamaV3; MLX tiers target Apple Silicon 16–32GB; W2A16 tiers target vLLM serving; the WARMIND lossless FLARE tier targets GB202/DGX-Spark-class offload.

Source: Hugging Face (createdAt sweep, full coverage) — e.g. https://huggingface.co/Hygaard/DeepSeek-V4.1-Flash-1214-oQh-3.37bpw-MLX, https://huggingface.co/kryat/DeepSeek-V4.1-Flash-1214-REAP-256E-EXL3-2.9bpw, https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw, https://huggingface.co/jcartu/WARMIND-1214-Lossless-CSF-TP2-Offload-DUO-FLARE-gb202, https://huggingface.co/Xylolabs/A.X-3.1-Light-Mobilint-MLA100 (all created 17:24–21:03 EST).

## Inference software and benchmarks

**vLLM: Rust frontend flips to default-auto; Ergo megakernel lands on ROCm — 17-commit wave** — Dec 15–16, 17:51–20:56 EST

#72769 (merged 18:39:01 EST) sets `VLLM_USE_RUST_FRONTEND` default to `auto` — the Rust request path becomes the default where supported, capping weeks of parity work. #74493 adds a mono-decode megakernel for Ergo on ROCm (`--monokernel`), and #74750 follows with an Ergo MI355X AgentX recipe on amd_kernels routes + monokernel image. Also in-window: #72214 enables Octave KV on gfx1150, #69006 adds opt-in FlashInfer fused DCP A2A + LSE combine for MLA, #73156 overlaps DBO all-reduce with expert parallelism on one DP rank, #67584 MegaMoE route picking, FlashInfer bumped to 0.7.7 (#73425), GLM-5.3 video-token budget fix (#74551), InterpolatedPosEmbedCache Triton fusion (#70768), Ascend CI re-enabled (#65633).

Why it matters: default-auto Rust FE is the milestone — production vLLM serving shifts onto the Rust frontend path; the Ergo megakernel + MI355X AgentX recipe show ROCm decode-kernel investment concentrating on Amazon's open-weight line.

Local inference: gfx1150 (AMD next-gen iGPU/APU class) gains Octave KV; MI355X AgentX recipe for AMD datacenter; MLA/DCP fusions affect multi-GPU serving.

Source: GitHub commits API, https://github.com/vllm-project/vllm — 17 merges 22:51Z–01:56Z (17:51–20:56 EST); PR numbers inline.

**llama.cpp: b13356–b13358 release wave — three builds in 36 minutes** — Dec 15, 17:43–18:19 EST

Continuing the b13338–b13355 wave reported at the 17:24 fire, three releases published in-window (22:43:51Z / 23:00:21Z / 23:19:42Z). The b13355→b13358 diff is 3 commits: #34805 keeps MUL_MAT_ID tiles contiguous per expert on CUDA (grouped-GEMM locality for MoE decode), #34737 casts mtmd F32 K/V to F16 before attention permutation (multimodal path), #34763 splits the SpacemiT cross-build workflow with PR triggers (RISC-V). No master merges landed in-window (commit-date basis) — the builds picked up late-afternoon commits.

Why it matters: per-expert tile contiguity is a targeted MoE CUDA memory-locality win — directly relevant to Qwen4/DSv4.1-style MoE on consumer NVIDIA; the mtmd K/V cast cleans up multimodal attention; SpacemiT CI work keeps the RISC-V backend building.

Local inference: CUDA MoE decode (RTX 16GB class), llama.cpp multimodal (vision/audio), SpacemiT RISC-V SBCs.

Source: GitHub releases API + compare `b13355...b13358`, https://github.com/ggml-org/llama.cpp/releases.

**SGLang: 12 commits — NPU FP8 sparse-KV offload, linear-attention hooks, AMD verify-row tuning** — Dec 15–16, 17:26–20:40 EST

#55892 adds FP8 sparse-KV offload on NPU arch35; #56222 fuses clamped SwiGLU (`npu_clipped_swiglu`) for MoE/GLM-5 and fixes an NPU ViT compile crash; #50991 publishes extra_buffer hooks + docs for registered linear-attention backends and #51225 captures full prefill CUDA graphs for them; #56302 runs the muse-spark target QKV projection at 129–256 verify rows on hipBLASLt BF16; #56548 folds the KDA ReplaySSM checkpoint with a V-major tile on HIP; #43603 adds a public weight-offloader factory + post-load hook; #48679 adds per-request scheduler time stats. CI: the kernel-version bot-bump workflow was removed (#58554).

Why it matters: the NPU backend gains FP8 sparse-KV offload and fused SwiGLU in the same window Qualcomm expanded its device catalog — accelerator-side serving stacks maturing in parallel; public linear-attention hooks matter for Gated DeltaNet-style models (Qwen4 class).

Local inference: NPU accelerator class (arch35), AMD Instinct via hipBLASLt/HIP paths, MoE weight-offload plumbing.

Source: GitHub commits API, https://github.com/sgl-project/sglang — 12 merges 22:26Z–01:40Z.

**Ollama: 5 commits — mlxrunner gains Cloudflare Clef 2; inkling2 prefill split** — Dec 15–16, 17:55–20:54 EST

#20436 adds Cloudflare Clef 2 support to the MLX runner (Apple Silicon path — the same Clef-2 line llama.cpp merged Dec 14); #20546 splits inkling2 long-prefill attention into 4,096-key launches and #20545 speeds up short products; #20507 preserves gemma4 tool parameters named after schema keywords; #20493 aligns DeepSeek V4.1 publisher templates (merged 20:54:15 EST, right at the window close). No new release — v0.40.23-rc0 was already reported Dec 14.

Why it matters: Clef 2 kernels in mlxrunner extend the Apple Silicon decode story; the 4,096-key prefill split bounds long-context prefill memory spikes.

Local inference: Apple Silicon MLX runner; inkling2-family long-context prefill.

Source: GitHub commits API, https://github.com/ollama/ollama — 5 merges 22:55Z–01:54Z.

**TensorRT-LLM: 6 commits — VisualGen FA4 2-CTA selection on SM 107; KV-pool sizing fix** — Dec 15–16, 17:50–20:37 EST

#23964 chooses the 2-CTA FA4 forward per call in VisualGen (MiniMax-H3 asks for it on SM 107); #21544 splits openai_protocol into a lazy-facade package by API; #23686 drops invalid ZeroMqQueue frames instead of crashing receive loops; #24042 forwards and scrubs OVERRIDE_QUANT_ALGO in MpiPoolSession; #22476 sizes kept KV-pool extents so rebalancing cannot outgrow them; #23984 documents precomputed image/video embeddings next to prompt_embeds. The v1.4.0rc7 tag was already reported at the 11:14 fire.

Why it matters: per-call 2-CTA FA4 selection is an image/video-generation perf lever on Blackwell SM 107; the KV-pool extent fix protects multi-GPU rebalance paths.

Local inference: TRT-LLM-native Blackwell (SM 107) serving; MiniMax-H3 image/video generation.

Source: GitHub commits API, https://github.com/NVIDIA/TensorRT-LLM — 6 merges 22:50Z–01:37Z.

**Minor: ComfyUI 2 commits, MLX 2 fixes** — Dec 15–16, 17:45–20:49 EST

ComfyUI: #18478 adds LTX Layout-to-Render + AlphaGen masks (Partner Nodes video workflow), #18480 switches BertTokenizer/ByT5Tokenizer to use tokenizers directly. (The v0.49.1 tag commit is 02:51Z Dec 15 — pre-window; no new release in-window.) MLX: #5128 fixes retry + task leak after allocation failures, #5134 fixes setitem/.at[] when integers mix with arrays.

Local inference: ComfyUI video workflows (LTX); Apple Silicon MLX correctness.

Source: GitHub commits API, https://github.com/comfyanonymous/ComfyUI and https://github.com/ml-explore/mlx.

## Just missed the window (one-time footnotes)

- **SemiAnalysis: OpenAI's Jalapeño ASIC claims up to 17× perf/W vs Vera Rubin NVL72 on AgentX** — disclosed Dec 15 at 14:34:43 EST (X status 2132922319513239687, snowflake-decoded): first Jalapeño in-house chip submitted to the agentic-inference benchmark, tested on Meta's Muse Spark Open 816B. Surfaced on HN at 18:57 EST (in-window) but the disclosure predates the window. https://twitter.com/semianalysis_/status/2132922319513239687 · https://news.ycombinator.com/item?id=50912671
- **Tom's Hardware: the state of CXL play in 2026** — published Dec 15 at 17:11:52 EST, 12 minutes before window start (missed by the 17:24 fire): CXL memory expansion in production at Meta, preview at Microsoft, Alibaba Cloud pooled memory in limited release; still no certified switches. https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment
- **Tom's Hardware: Superheat I2C dual-RTX-4090 "AI water heater"** — published Dec 15 at 15:03:56 EST: prototype server generates inference tokens while heating home water; $799/month + deposit with token resale offsetting, CES 2027 debut. https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform

## Coverage notes

- **Verified: 9 report units** (1 vendor-catalog lead, 1 tag wave, 4 engine commit waves, 1 minor bundle, 1 community family, 1 quant-churn bundle) **+ 3 one-time footnotes**. Zero new base-model releases — stated, not padded.
- **Ledger dedupe:** ~14 candidates suppressed as already reported (Nvidia China halt, Hygon DCU-4G, Samsung HBM4E, cmp170hx rack, Ergo $499 laptop, Magnitude DSV4.1 consumer GPUs, ASUS QN10, RTX 3070 Ti, TRT-LLM v1.4.0rc7, Ollama v0.40.23-rc0, ComfyUI v0.49.x, SGLang v1.0.0 — verified Dec 4, vLLM v0.36.0rc0 — verified 02:03 EST Dec 15 pre-window, lcpp b13338–b13355 wave). Repeat footnotes honored, not re-used: Samsung CPO (17:24 run), kextcache lcpp-vs-ollama (earlier today).
- **Out-of-scope suppressions (~46):** finance (Nvidia payment terms, Cloudflare $8.6B Dec-8 agreement, Mistral €229M loan, AI selloff), policy/funding (open-models petition to Congress — 271p top HN item, Pentagon $50B compute request), security (vCenter SSO key theft, GPT-6 Cyber Nginx RCE, OpenClaw/Intune), opinion/evergreen (Peak Nvidia, chipstrat, semihub IEDM DRAM/HBM guide, itsfoss HF-decentralization listicle, Fei-Fei Li, lowendmac), research/environment (NOx-from-space, MIT satellite pollution, Simons creativity study, hospital closures), non-AI (Rtings TV firmware, Vanta layoffs, Meta/Gaza), closed-model chatter (GPT-6.3 Astra shredder, FactorioBench tweet, Skydive explainer), thin tools (airglide, HashGentic, Second Read, mash, herdr, Teleon), market-research PR wires (AI GPU chip market, GDDR7), aggregators (llmbenchmark, nbkomputer, Slicast), SiliconANGLE GSA Awards ceremony piece (~19:00 EST — snippet only, importance gate, not fetched), pre-window Tom's/wccftech feed items (Nvidia pronunciation, Rapidus digital twins, Anthropic agents 8:1, Antigravity SSD wear, Shield TV leak, UFS 5.0, Nova Lake H910, AMD GPU CVEs, CES keynotes), Nomura/Huawei Ascend (SCMP 10:00 SGT — pre-window), Soniox Omnio (closed real-time voice API).
- **Indexes:** HF `createdAt` sweep FULL (1,000 records; 574 in-window). HN Algolia: 127 in-window stories, 49 candidates. GitHub commits/releases API: exact in-window enumeration across 7 stacks. **Reddit: dead** — r/LocalLLaMA new.rss + old.reddit JSON both 403 via gateway (two-strike, consistent with ledger). ServeTheHome + Wccftech river extraction returned no usable rows this run (gateway); covered via search instead. VideoCardz dead (Cloudflare), TechPowerUp RSS 404 (ledger).
- **Window note:** catch-up retry of the missed 17:45 slot; window start anchored to the 17:24 fire (last ledger entry). Three items disclosed inside the previous run's window (11:14–17:24) that it did not report surfaced in this run's searches — Jalapeño AgentX claim (14:34 EST), Superheat (15:03 EST), CXL state-of-play (17:11 EST) — all footnoted above, once.
