# AI Hardware & Local Models Brief — Dec 10, 2026: Inference-Stack Waves, Thin Hardware Window

**Window:** 2026-12-09 17:45 EST → 2026-12-10 08:16 EST (07:45 slot running late; previous 17:45 fire → now). New-items-only; ledger `reported.md` dedupe applied.

**TL;DR**

- An inference-stack commit wave dominates an otherwise quiet window: **llama.cpp** (3 builds + 21 commits), **vLLM** (65), **SGLang** (82), **TensorRT-LLM** (37) — heavy Qwen4-35B-A3B, DeepSeek-V4.1/DSpark, ROCm and Vulkan work. No new release tags on vLLM/SGLang/TRT-LLM/Ollama/ComfyUI in-window.
- The **hardware lane is thin**: the two significant AI-silicon stories — Broadcom Q4 (AI semi revenue +245% to $22.3B, Tan's custom-XPU thesis) and Rapidus DREAM (Nvidia digital-twin fab) — were both disclosed **pre-window** (Dec 8-9) and are footnoted once.
- **No new flagship open-weight base model** was first-disclosed in-window; the community-quant lane is routine (mradermacher i1 ladder; Qwen4 / Ideogram day-0 quants of already-reported bases).
- In-window hardware traffic was aggregate memory/foundry market commentary (TrendForce 3Q26 foundry record; DIGITIMES ~60%-fulfillment report) — not promoted to discrete items.

---

## Inference software and benchmarks

**llama.cpp — builds b13141 / b13144 / b13145 + 21-commit wave** · Dec 10 (builds 10:40 / 12:31 / 12:54 UTC; commits since 2026-12-09T22:45Z)

Three builds shipped in-window atop a 21-commit wave. A large **Vulkan** batch landed: Q4_0 KV dequant+transpose fast path for flash attention (#30738), coopmat enabled on Intel Alchemist dGPU (#32706), bf16 ROPE/FILL + fusions (#34028), round-robin split-K sliding-window attention balancing (#32585), and an Intel Xe q8/q4 KV FA kernel (#30641). **qwen4exp** gained QSA selection through K/V row lists (#33007) and PLE conv via `ggml_conv_2d_dw_direct` (#34164). RISC-V picked up RVV F16/F8_E4M3 dot products (#33440); RDNA2 got Q4_K/Q5_K MMVQ-to-MMQ crossover tuning (#34209). b13144 adds DSV4 `hc_pre`/`hc_post` BF16 (CPU+CUDA) + CUDA REPEAT (#34062); b13145 adds deepseek41 prompt-processing optimization + DSpark model support (#33578). Also: a separate host weight copy per split (#33256) and ggml-et integer-code quantized block scales for subnormal FP16 (#33694).

**Why it matters:** the Vulkan/RDNA2/RVV tuning broadens AMD + Intel + iGPU local-inference paths, while the DSpark + deepseek41 prompt-processing work accelerates DeepSeek-V4.1 speculative decoding — directly changing what runs on consumer GPUs.

**Local inference:** consumer-GPU focus throughout — RDNA2 MMQ tuning, Intel Alchemist/Xe Vulkan coopmat, and per-split host weight copies aid multi-GPU/high-VRAM local loading.

Source: ggml-org/llama.cpp releases b13141/b13144/b13145 (2026-12-10 10:40/12:31/12:54 UTC) + commit wave since 2026-12-09T22:45Z — https://github.com/ggml-org/llama.cpp/releases

**vLLM — 65-commit wave (no release)** · Dec 9-10 (commits 2026-12-09T22:45Z → 2026-12-10T13:16Z)

A **Rust Frontend** batch (decision reads on the requested DP rank #73312, answer-constraint/tool-grammar guard #73313, streamed-delta disconnect logging #73310, pre-v11 Mistral tool-calling parity #72919, Flint + ERNIE-5.5-Flash `rust_frontend` drop #73336). **Qwen4Exp** gained SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B (#73269) and an offloaded PLE table pinned at exact size (#59848). **ROCm** now runs QSA FP8 K/V sparse attention as FP8 MFMA on gfx942/gfx950 (#69266). **Ergo** got a size-adaptive MoE path — TRT-LLM MoE below 288 tokens, MegaMoE on the same MXFP4 weights above (#72649). Plus Gemma-4 Hopper batch-invariant matmul tuning (#72989), Mooncake KV transfers via a backend interface + TENT (#64486), KV-offload lease/latency fixes, and a BlockPool CoW-hazard fix (#69899).

**Why it matters:** Qwen4-35B-A3B gains single-card Ada-class GEMM plans, ROCm QSA FP8 sparse attention lands on MI300/MI355-class silicon, and Ergo's dual MoE path improves MXFP4 serving efficiency — all shifting the hardware-fit curve for local/self-hosted serving.

**Local inference:** SM89 (Ada/RTX 40-class) TP=1 Qwen4-35B-A3B plans; gfx942/gfx950 (MI300X/MI355X) FP8 sparse attention.

Source: vllm-project/vllm commit wave, 65 commits 2026-12-09T22:45Z→2026-12-10T13:16Z — https://github.com/vllm-project/vllm/commits/main

**SGLang — 82-commit wave (no release)** · Dec 9-10 (commits 2026-12-09T22:45Z → 2026-12-10T13:16Z)

flashinfer-autotune now uses per-rank managed v2 stores across nodes (#56376); a cookbook adds a **Marlin MoE runner for Qwen3.6-35B-A3B NVFP4 on RTX Spark** (#54858). A cluster of **AMD diffusion** perf work landed (ROCm Wan VAE Conv3d as native BF16 #53042, Wan BF16 head-dim-128 attention routed to MHA v4 #53047, opt-in FP32 Triton LayerNorm scale/shift #53044), alongside reduced Marlin alignment launches for medium decode batches (#50718) and an **AMD DFlash draft split-KV sliding-window verify kernel** (#46648). LTX-2 DiT now streams in auto mode when it does not fit the GPU (#54062); plus mem_cache fused-draft sharing, linear-attn verify writer rows, a KDA state-pool fix, and checkpoint KV-release hold.

**Why it matters:** the RTX Spark Marlin recipe puts a 35B-A3B NVFP4 model on NVIDIA's 128GB-unified local-AI box, and the AMD diffusion + DFlash kernels materially advance ROCm local video/inference.

**Local inference:** RTX Spark (GB10/N1X, 128GB unified LPDDR5X, ~1 PFLOPS FP4) for Qwen3.6-35B-A3B NVFP4; gfx942/950 ROCm diffusion + DFlash; LTX-2 auto-streaming for sub-GPU-fit video models.

Source: sgl-project/sglang commit wave, 82 commits 2026-12-09T22:45Z→2026-12-10T13:16Z — https://github.com/sgl-project/sglang/commits/main

**TensorRT-LLM — 37-commit wave (no release; v1.4.0rc6 tag itself pre-window)** · Dec 9-10 (commits 2026-12-09T22:45Z → 2026-12-10T13:16Z)

**DeepSeek-V4.1** got a DSpark draft with a vocabulary-split head, stage-0 token table, Markov chain and draft MoE (#22371). Disagg NIXL added progress delay, UCX workers, NUMA affinity and DRAM coalescing in transferAgent (#23311). VisualGen gained streaming sessions (#21831); Nemotron shortcut model support landed in Modeling V2 (#22978); Mooncake pool pages now store through the KV cold-page codec (#22566). Plus a Kimi-K3 tool parser fix for missing close tags (#21112), Kimi K3.1 Pro MXFP4 GB300 post-merge perf-sanity cases (#23355), improved Qwen3.8 reasoning/tool parsers + effort forwarding (#23556), `prompt_embeds` on trtllm-serve (#22844), and native NCCL pipeline send/recv tracing (#20858).

**Why it matters:** the DSpark draft-head redesign and NIXL disagg NUMA/DRAM work target DeepSeek-V4.1 serving efficiency on Blackwell/GB300 — the recipes here inform how large MoE models get served as local/edge stacks mature.

**Local inference:** Blackwell/GB300 serving recipes (TRT-LLM) feed the local-stack tuning pipeline; DSpark draft heads reduce decode cost on high-VRAM cards.

Source: NVIDIA/TensorRT-LLM commit wave, 37 commits 2026-12-09T22:45Z→2026-12-10T13:16Z — https://github.com/NVIDIA/TensorRT-LLM/commits/main

**Ollama (7 commits) + ComfyUI (5 commits) — minor wave** · Dec 9-10

Ollama: incomplete chat/generate stream reporting (#20109), MLX Metal tensor-op kernel build fallback (#20280), DeepSeek developer messages + mmap pressure handling (#20331), inkling2/dflash kernels with no fallback now declined (#20329), and stream read-error preservation (#20330). ComfyUI: BFL **FLUX 3.1 Video** partner nodes (#18352), frontend bumped to 1.61.17 (#18239), a temporary Turing-GPU ideogram crash workaround (#18347), and SaveLoRA reporting/numbering fixes (#18341). No release tags in-window (Ollama v0.40.22-rc and ComfyUI v0.48.0 both pre-window/already-reported).

**Why it matters:** Ollama's MLX hardening improves Apple-Silicon local-inference reliability; ComfyUI adds FLUX 3.1 Video nodes and fixes Turing ideogram crashes.

**Local inference:** Apple-Silicon MLX runner (Ollama) and Turing/RTX-20-series ideogram stability (ComfyUI).

Source: ollama/ollama (7 commits) + Comfy-Org/ComfyUI (5 commits), 2026-12-09T22:45Z→2026-12-10T13:16Z — https://github.com/ollama/ollama/commits/main · https://github.com/Comfy-Org/ComfyUI/commits/main

---

## AI hardware and silicon

**Thin window.** The two significant AI-silicon stories were disclosed pre-window and are footnoted below. In-window hardware traffic was aggregate memory/foundry market commentary, not discrete product events.

**Memory supply: makers fulfilling ~60% of orders, 2027 price crash unlikely** · Dec 10 (Wccftech 08:10 EST, in-window)

Citing a fresh DIGITIMES report and TrendForce, Wccftech reports memory makers are fulfilling only ~60% of orders despite weakening consumer demand, with AI-infrastructure buildout keeping supply structurally tight and manufacturer inventory low; industry sources expect shortages to persist through 2027. TrendForce expects DRAM undersupplied with contract increases moderating (PC DRAM +13-18% QoQ in Q4'26), stabilizing H2'27 and potentially declining in 2028 — while NAND enters a downward cycle. The spot/contract distinction matters: distributor inventory sell-offs (NAND spot -20% in a week) do not translate to production-line abundance.

**Why it matters:** memory price/availability is the dominant cost driver for local-AI hardware (VRAM, unified memory, and system RAM all tie to DRAM/NAND pricing); a sustained shortage through 2027 keeps 16GB-class cards and 128GB unified boxes expensive.

**Local inference:** directly affects VRAM/unified-memory/RAM pricing for every local-AI tier (RTX 5060 Ti 16GB, DGX/RTX Spark 128GB, Strix Halo).

Source: Wccftech, "RAMageddon Isn't Over Yet: Memory Makers Are Reportedly Fulfilling Only 60% Of Orders…", Sebastian Castellanos, 2026-12-10 08:10 EST — https://wccftech.com/ramageddon-isnt-over-yet-memory-makers-are-reportedly-fulfilling-only-60-of-orders-with-a-major-price-crash-unlikely-in-2027/

*Not promoted to items (aggregate/weak):* TrendForce's 3Q26 top-ten foundry revenue record ($60.94B, +13.9% QoQ, AI peripheral-IC demand — TechPowerUp, Dec 10 05:06) and a report that HP is weighing CXMT DDR/LPDDR for China-market PCs (TechPowerUp, Dec 10 06:37 — PC-memory sourcing, not AI accelerator memory).

---

## Community spins and quantizations

Routine window — not promoted beyond this note. The **mradermacher** i1 imatrix ladder continues (~25 GGUF repos in-window: raiw-text-rewriter-9b, flipper-one-assistant-gpt-oss-120b, Nanbeige4.3-3B-Abliterated, Darwin-35B-ZTC-ColdWeight, ScaleEarth, mai_replier-9b-rp, LFM3-1.7B-RP, Polite agent-security DPO, Super-Vision-Ministral3-8B, Noctorne-12B, stet-9b, Mage-VL, and more — mostly 0-1 likes, quants of existing bases). The **Qwen4-35B-A3B** community wave continues off the Dec 4 base (MLX iq6/iq8, Cyber-UD GGUF, Genesis-Hermes IQ4_XS, Unbound-MTPv6-FITQ-4bpw, abliterated/OBLITERATED tiers, danielhanchen bnb-4bit-fp8ngram); **Ideogram-4.6-dev** day-0 quants (Comfy-GGUF, MLX 8-bit) follow the Dec 9 base. No standout new merge / distill / record-quant tier. (HF createdAt sweep partial — ~1000-record cap reached back only ~5.5h of the 14.5h window.)

---

## Model releases

No new flagship open-weight base model was first-disclosed in-window. The recent base releases — Qwen4-35B-A3B (Dec 4), Amazon Ergo (Dec 1), Ideogram-4.6-dev (Dec 9), GLM-5.4 (Dec 2), MiniMax-M4 (Dec 3), Nanbeige4.3-3B (Dec 8) — all predate this window and are already in the ledger. In-window HF activity is community quants/spins of those bases (above). Qwen-SVG (unified vision-language-audio generation via pure code) was disclosed Dec 8-9 with **no weights released** (GitHub repo carries only a tech-report PDF + README) — out-of-window and not a local-runnable release.

---

## Just missed the window

*(footnoted once, never again)*

- **Broadcom Q4 FY2026 — AI chip sales +245% to $22.3B; Tan's custom-XPU thesis.** Broadcom beat with revenue $35.44B (+97% YoY), AI chip sales +245% YoY to $22.3B (vs $21.3B est), FY27 AI-revenue guidance raised to $125B (from $115B), and a $20B buyback. On the call CEO Hock Tan argued general-purpose GPUs are unaffordable for AI labs versus efficient custom XPUs ("sparse cores" bypass zero-multiplies). Disclosed Dec 9 (press release after close; conference call 2:00 PM PT = 5:00 PM EST) — roughly 45-105 min before this window's 17:45 EST start. In-window re-coverage: The Register (Dec 10 02:29 EST), CNBC (updated 18:12 EST Dec 9), HN. — missed: Broadcom Q4 FY2026 custom-XPU thesis (pre-window Dec 9).
  Source: CNBC, "Broadcom beats on earnings…AI chip sales soar 245%", Ari Levy, 2026-12-09 (updated 18:12 EST) — https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html · The Register, "Broadcom thinks AI labs can't afford to run GPUs…", Simon Sharwood, 2026-12-10 07:29 UTC — https://www.theregister.com/systems/2026/12/10/broadcom-thinks-ai-labs-cant-afford-to-run-gpus-because-custom-chips-are-more-efficient/5315779
- **Rapidus DREAM — Nvidia-powered digital-twin fab.** State-backed Japanese foundry Rapidus unveiled the "Rapidus DREAM" (Digital Reinvention Engine for Autonomous Manufacturing) digital-twin/AI platform for its IIM-1 Chitose (Hokkaido) 2nm fab, built with Nvidia (Omniverse libraries), aiming to bring chips to market 3-4x faster than TSMC via a "twin-first" approach — a first for chipmaking. Announced Dec 8 (PR Newswire / rapidus.inc "UPDATE: 2026.12.08") at SEMICON Japan (opened Dec 9, Tokyo) — pre-window. In-window re-coverage: Tom's Hardware / Yahoo Tech (Dec 10 06:00 EST), Japan Times (Dec 9), TrendForce (Dec 9). — missed: Rapidus DREAM Nvidia digital-twin fab (Dec 8 pre-window).
  Source: Tom's Hardware / Yahoo Tech (Jowi Morales), "Rapidus teams up with Nvidia to challenge TSMC", 2026-12-10 11:00 UTC — https://tech.yahoo.com/computing/articles/rapidus-teams-nvidia-challenge-tsmc-110000922.html · PR Newswire, "Rapidus Unveils Digital Twin Integration Platform", 2026-12-08 — https://www.prnewswire.com/news-releases/rapidus-unveils-digital-twin-integration-platform-302961028.html

---

## Coverage notes

- **Verified report units: 6** (4 inference-engine waves — llama.cpp, vLLM, SGLang, TensorRT-LLM; 1 Ollama/ComfyUI minor wave; 1 memory-supply also-noted) **+ 2 once-only footnotes** (Broadcom, Rapidus). Counting unit = discrete report items, reconciled against the canonical manifest below.
- **Ledger dedupe:** 0 re-listed. Suppressed as already-reported / pre-window / out-of-scope (~15): TRT-LLM v1.4.0rc6 tag (pre-window), ComfyUI v0.48.0 tag (reported Dec 9), Ideogram-4.6-dev base (reported Dec 9), Qwen4-35B-A3B base (reported Dec 4), MFlashKV (footnoted Dec 9), Marvell AEC (footnoted Dec 8), Dell XPS 16 RTX Spark review (excluded Dec 9), Arc Pro B65 Super / ASUS UGen (reported Dec 4), prior engine waves (Dec 9 17:45 fire). Out-of-scope excluded: NVIDIA Reflex 2 (gaming latency), RTX 3070 Ti production restart (gaming supply), AMD RDNA5/GFX13 SGPR+shared-memory driver intel (pre-release architecture; consistent with prior RDNA5-GFX13-Mesa exclusion), China 0.1nm X-ray CD-SAXS (Nov 14 study, in-window re-coverage), Intel 3-node capacity / 18A conversion (foundry manufacturing, Dec 9 remarks), NVIDIA governance/SEC/Huang-salary cluster, OpenAI Jalapeño A0→B0 skepticism (Dec 9 pre-window analysis), SpaceX Colossus 3 zoning / Nscale pause / Hawley data-center moratorium (policy).
- **Lanes:** r/LocalLLaMA dead (404 new.rss + captcha); VideoCardz captcha-blocked on feed (homepage via search only); HN river swept (569 in-window stories, keyword-filtered — no substantive new local-AI hardware/model stories beyond the footnotes); HF createdAt sweep partial (~1000-record cap, ~5.5h of the 14.5h window); web_search ~30% fail (DDGS no-results); Techmeme all NVIDIA-governance (out-of-scope); Tom's/Register/STH/TPU/Wccftech feeds healthy.
- **Thin day:** the hardware and model-release lanes were genuinely quiet in-window; substance concentrated in the inference-stack commit waves. Report written and delivered regardless (≥1 verified item). Hero image skipped (no single org/hardware-recognizable lead; inference-software-led window — avoiding generic stock art per banner law).

### Canonical event manifest (reconciled)

| # | Event key | Original date | Class | Placement |
|---|-----------|--------------|-------|-----------|
| 1 | llama.cpp b13141/144/145 + commit wave | 2026-12-10 | new | lead (inference-software) |
| 2 | vLLM 65-commit wave | 2026-12-09/10 | new | lead (inference-software) |
| 3 | SGLang 82-commit wave | 2026-12-09/10 | new | lead (inference-software) |
| 4 | TensorRT-LLM 37-commit wave | 2026-12-09/10 | new | lead (inference-software) |
| 5 | Ollama + ComfyUI minor wave | 2026-12-09/10 | new | also-noted (inference-software) |
| 6 | Memory ~60%-fulfillment / 2027 outlook | 2026-12-10 | new | also-noted (hardware/memory) |
| 7 | Broadcom Q4 FY2026 custom-XPU | 2026-12-09 | pre-window | footnote (missed:) |
| 8 | Rapidus DREAM digital-twin fab | 2026-12-08 | pre-window | footnote (missed:) |
| — | Community quant ladder (mradermacher/Qwen4/Ideogram) | 2026-12-10 | routine | coverage note (not a unit) |
| — | No new flagship base model | — | none | stated |

**Totals:** 6 verified report units + 2 once-only footnotes; 0 new-vs-update double-counts; footnotes excluded from the qualifying-email count per manifest rules.