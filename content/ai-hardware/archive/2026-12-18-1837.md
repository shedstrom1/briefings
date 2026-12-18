# AI Hardware & Local Models Brief — Fri Dec 18, 2026 (17:45 ET fire)

**Window:** 2026-12-18 12:47 → 17:45 EST (previous fire → current fire; abuts the 12:45 slot)

**TL;DR**
- **Meta launched Muse Glimmer 1.5** — a dense 30B, Apache-2.0, natively multimodal open-weight model that beats Claude Haiku 5.5 on Terminal-Bench 4.1 and runs on a 32GB Mac or a single RTX 4090; day-0 GGUF/MLX/FP8 quants and llama.cpp vision support landed within hours.
- **chonk.cpp hit the Show HN front page (153 points)** — a llama.cpp fork decoding Mistral 5 Nano (95B) at 107.9 tok/s on one 24GB RTX 3090 + 64GB RAM; v1.1 prefill is 3.6–4.2× faster than v1.
- **OpenAI × Etched published model-written inference kernels** — OpenAI models optimized a Kimi-K3 Gated MLA kernel to 97% of roofline in 28 hours on Etched silicon absent from their training data, and lifted DeepSeek-V3.1 decode up to +116%.
- **Evening engine wave** — llama.cpp cut b13467/b13468 plus 13 commits (Adreno 850 OpenCL MoE, ARM SVE q4_k, RDNA3/4 sparse attention); SGLang 18, TRT-LLM 9 (Inkling 2 MXFP8 experts), vLLM 8 (Qwen4Exp DSpark/DFlash spec-decode).
- **Community churn** — new NemoChonk quant tiers, an insight-2 medical lab-results LoRA family on the NemoChonk base, OpenSkydive-9B desktop-control VLM, and foton-tts-1, a 100M-param CPU-only TTS.

## Model releases

**Meta Muse Glimmer 1.5 — 30B dense open-weight, Haiku-class coding on consumer GPUs**

Event date: December 18, 2026 (Meta announcement decoded to ~16:16 EST via tweet id; The New Stack coverage 16:00 EST; official HF card updated in-window, 140 likes at fetch).

Meta shipped Muse Glimmer 1.5, a dense 30B multimodal (image + video input) open-weight model under Apache 2.0, pitched as the best locally deployable model of its size. On Meta-provided benchmarks (Glimmer 1.0 tested at high, 1.5 at xhigh): DeepSWE 1.1 jumps from 4.4 to 74.1 — versus Qwen4-35B-A3B at 63.0 and Thinking Machines' Inkling 2 Mini at 48.2; Terminal-Bench 4.1 scores 34.9, edging Claude Haiku 5.5 (33.3) and GPT-6 Luna (12.6); the Artificial Analysis Intelligence Index hits 34 (up from 6 for Glimmer 1.0) using ~89M output tokens versus ~175M for Qwen4-35B-A3B. FrontierCode-AA 2.0: 26.2, narrowly past Luna (25.2), though Haiku 5.5 still leads at 34.9. Muse Spark Open (816B/42B-active) trails on every cited benchmark (AA Index 25, Terminal-Bench 8.1).

The launch pairs INT4 and NVFP4 4-bit checkpoints and DFlash-2 draft models for speculative decoding with a new open-source inference engine, muse-inference, for Apple Silicon, NVIDIA and AMD — local HTTP server, tool calling, multi-session, three-command setup. Meta also cites llama.cpp and ExecuTorch runtimes, vLLM/SGLang serving, TorchTitan fine-tuning, and a 4-bit KV cache that stretches a 1M-token context onto a 32GB machine.

Why it matters: this is the strongest open-weight coding/agentic package yet aimed squarely at single-consumer-GPU and 32GB-Mac hardware — Haiku-class Terminal-Bench performance at Apache 2.0 collapses the cost of local agentic coding, and the token-efficiency angle (~89M vs ~175M output tokens on the AA suite) matters for anyone paying per-token on rented GPUs.

**Local inference:** 30B dense — INT4/NVFP4 weights in the ~15–17GB class. Comfortable on 24GB cards: an RTX 4090 handles 512K context, or the full 1M with the vision encoder offloaded to CPU. Meta quotes ~50 tok/s on an M5 Max and ~250 tok/s on an RTX 5090 (160–180 tok/s even at 128K input); 16GB cards (RTX 5060 Ti class) are tight — partial offload or a smaller quant needed; 32GB unified-memory Macs run the full 1M-token context with the 4-bit KV cache.

Day-0 community wave, all in-window (HF createdAt): ggml-org official GGUF (16:32 EST), unsloth GGUF (17:10 EST, likes 19→23 during window) + safetensors (16:44), OpenUncensored (16:39), AtomicChat GGUF + uncensored GGUF (17:33), Duckets MLX-4bit (17:09), latentport LPCompact/LPCombine (17:16/17:29), abdulaziz-almalki FP8 (17:23). llama.cpp merged Glimmer 1.5 vision+video support (#35153) at 16:20 EST — day-0.

Sources:
- Meta AI Research blog, "Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models", Dec 18, 2026 — https://research.meta.ai/blog/muse-glimmer-1-5
- The New Stack (Frederic Lardinois), "Meta's Muse Glimmer 1.5 lets you run a Haiku-level coding model locally on your Mac", Dec 18, 2026 4:00 PM EST — https://thenewstack.io/meta-muse-glimmer-1-5-local/
- HF model card meta-models/Muse-Glimmer-1.5-30B (apache-2.0; updated in-window) — https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- HN items: 50957517 (dev.meta.ai, 170 pts, 16:24 EST), 50957468 (blog, 32 pts, 16:21 EST), 50957324 (HF card, 29 pts, 16:09 EST), 50958268 (The New Stack, 2 pts, 17:27 EST)

Note: the HF repo was created Dec 10 (staged pre-window); the launch event — announcement, public weights wave, press coverage — is Dec 18, in-window. Glimmer 1.0 (Aug 9) is a distinct prior release already in the ledger.

## AI hardware and silicon

**OpenAI × Etched — model-written kernels push an inference ASIC to 97% of roofline**

Event date: December 18, 2026 (OpenAI page date; publication time not stated on the page — the in-window anchor is HN surfacing at 17:33 EST plus the first Wayback capture at 17:34 EST).

OpenAI and Etched demonstrated that OpenAI's models can automatically develop and optimize inference kernels for a silicon architecture absent from their training data. Given Etched's programming-model documentation, the models built a numerically accurate Kimi-K3 Gated MLA kernel and optimized it to 97% of estimated roofline in 28 hours. Starting from an already engineer-optimized Kimi-K3-2.8T implementation, the models raised prefill throughput per chip by 14.2% in 30 hours, with outputs scoring above 0.999 cosine similarity to the original. For DeepSeek-V3.1 671B decode they improved performance +27% at C=1, +49% at C=16, and +116% at C=256; the Kimi KDA decode kernel gained 21.25% over an engineer-optimized baseline at C=8. OpenAI says it will keep collaborating with Etched "as they scale into mass production" of their first-gen system.

Why it matters: kernel porting for new accelerators has historically taken teams weeks to months; AI-written kernels reaching near-roofline in hours collapses that cost. For inference-ASIC vendors courting model-lab workloads this is a credibility signal, and "generalization across heterogeneous compute platforms" is emerging as a measurable model capability.

**Local inference:** datacenter-class (Etched transformer ASIC + frontier OpenAI models); no consumer-hardware path this window — relevant to the inference-chip landscape and to AI-generated kernel tooling that could later reach open stacks.

Sources:
- OpenAI, "From better models to faster inference with Etched", Dec 18, 2026 — https://openai.com/index/faster-inference-with-etched/
- HN item 50958342, Dec 18 17:33 EST, 2 pts — https://news.ycombinator.com/item?id=50958342
- Wayback first capture, Dec 18 17:34:29 EST — http://web.archive.org/web/20261218223429/https://openai.com/index/faster-inference-with-etched/

## Inference software and benchmarks

**chonk.cpp — Mistral 5 Nano (95B) at 107.9 tok/s on one RTX 3090 (Show HN, 153 points)**

Event date: December 18, 2026 — Show HN posted 14:57 EST (153 points, 56 comments at count); v1.1 numbers posted in-thread in-window. The repo (V3sr/chonk.cpp) was created 05:16 EST the same morning — pre-window; the in-window event is the public Show HN launch plus the v1.1 release.

Author V3sr published chonk.cpp, a llama.cpp patch set (CUDA MoE hot-expert cache, async PCIe prefetch, compact GDP3 recurrent state, MTP-2 rollback) that decodes Mistral 5 Nano (NemoChonk-Nano-95B-A7B-Preview) at a median 107.92 tok/s on one 24GB RTX 3090 with 64GB DDR5 (Ryzen 9 9950X3D2, Windows 11). The Q8_0-MXFP4 GGUF is 49.72 GiB: dense trunk at Q8_0, all 56 routed experts left in Mistral's native MXFP4 — 44.6 GiB pinned in system RAM with 12.2 GiB of GPU expert cache, 21.88 GiB peak VRAM. Stock llama.cpp static offload managed 28.00 tok/s cold on a short Python task; chonk.cpp reached 93.09 cold / 99.41 warm (3.32×/3.55×). v1.1 prefill runs 3.6–4.2× v1 across 4K/16K/32K (32K: 412.51 → 1,625.37 tok/s), with decode +9.6% at 16K (72.42 → 79.39) and +17.3% at 32K (67.63 → 79.33); Q6_K hit 1,605.17 tok/s cold on 4K of mixed prose (2.55 s prefill). Output quality held: WikiText-2 perplexity 5.7456 (+0.17% vs official BF16-MXFP4), mean KLD 0.00211, 98.125% top-1 agreement. Eight simultaneous requests totaled 209.08 tok/s; warm code-edit decode hit 158.34 tok/s.

Upstream status: llama.cpp PR #35101 open (CUDA lightning-indexer precision), five more patches staged for one-at-a-time upstreaming, and a vLLM patch on hold at #75326. A Colab G4 notebook targets a 96GB RTX PRO 6000 Blackwell.

Why it matters: a 95B-class MoE decoding at 100+ tok/s on a five-year-old consumer GPU plus system RAM makes Haiku-class local serving viable on used-market hardware, and the expert-prefetch pattern (start PCIe transfers while the mixer still runs) is directly transferable to other MoE offload stacks — which is why the upstreaming path matters more than the fork.

**Local inference:** 24GB GPU (RTX 3090/4090 class) + 64GB system RAM is the sweet spot — the 44.6 GiB MXFP4 expert pool needs pinned RAM; 32GB-RAM machines must drop to smaller expert quants. An HN commenter reported ~70 tok/s on a 4090. Not a 16GB-card story.

Sources:
- GitHub V3sr/chonk.cpp (README: v1.1 patch, benchmarks, output checks) — https://github.com/V3sr/chonk.cpp
- Show HN, Dec 18 14:57 EST, 153 pts / 56 comments — https://news.ycombinator.com/item?id=50956530
- Reddit r/LocalLLM cross-post — https://www.reddit.com/r/LocalLLM/comments/1ynts9y/
- Upstream PR llama.cpp #35101 — https://github.com/ggml-org/llama.cpp/pull/35101

**Engine wave — llama.cpp b13467/b13468 + 56 in-window commits across 8 repos**

Exact-window gh api sweeps (2026-12-18T17:47:00Z → 22:45:38Z):
- **llama.cpp**: 13 commits + 2 prerelease tags — b13467 (13:56 EST, test-backend-ops split per op group, #35075) and b13468 (17:00 EST, jinja dictsort fix returning list of tuples, #35099). Highlights: OpenCL dp4a MoE GEMMs + Adreno 850 MoE + f16/bf16 experts (#30181, 16:53 EST); ARM SVE q4_k gemv port (#27470); CUDA/HIP sparse-tile FA mask kernels tuned for RDNA3/4 + CDNA1 (#32741); dedicated pre-tokenizer regex engine replacing std::regex (#35021, 17:27 EST). Glimmer 1.5 day-0 vision+video support (#35153, 16:20 EST) is itemized under Model releases.
- **SGLang**: 18 commits — sgl-router fixes (#56970, #59363, #59483, #59484), FlashInfer SWA full-CG prefill buffers (#57821), diffusion batch (#59178/#59139/#58535/#58969).
- **TensorRT-LLM**: 9 commits — Inkling 2 MXFP8 experts on block-scaled MMAs (#24053, 17:27 EST); 8×H200 ModelExpress Qwen3.5 MoE TP4 (#24038).
- **vLLM**: 8 commits — Qwen4Exp DSpark/DFlash speculative decoding with auxiliary hidden states (#72364), EPLB FlashInfer MegaMoE on SM107 (#71844), Kimi-K3.1-Pro B300 PD preset restore (#75066), KV-offload finish-time checkpoints (#70835), Gemma4 MTP swap fix (#56936).
- **Ollama**: 2 commits — mlxrunner NemoChonk (Mistral 5) quantized trunk import (#20649, 13:29 EST): first-party Apple-Silicon runner support for the Dec-17-reported model family; headless Linux sign-in skip (#20662).
- **ComfyUI**: 4 — OpenAI nodes migrated to Comfy Router (#18552), MiniMax H3 tile-row batching (#18572). **transformers**: 2 — triton MoE router hub kernels for CUDA (#51757). **MLX**: 0.

Why it matters: steady-state engine progress with two hardware-relevant threads — the Adreno 850 OpenCL MoE work keeps pushing local inference onto Snapdragon-X2-class mobile silicon, and Ollama's NemoChonk trunk import closes the gap between the Dec-17 model launch and the default Apple-Silicon runtime.

**Local inference:** Adreno 850 = Snapdragon X2-elite-class laptops/phones; SM107 = Blackwell consumer/pro; B300 = datacenter.

Sources: GitHub commit + release sweeps via `gh api` for ggml-org/llama.cpp, sgl-project/sglang, NVIDIA/TensorRT-LLM, vllm-project/vllm, ollama/ollama, ml-explore/mlx, comfyanonymous/ComfyUI, huggingface/transformers (exact window above).

## Community spins and quantizations (also noted)

All in-window HF createdAt unless noted; sub-threshold individually, bundled per ledger precedent:
- **NemoChonk-Nano-95B new quant tiers** (on the Dec-17-reported base): anik-jha 32GB-GGUF (17:23 EST), L3Digital Heretic-Basalt (15:08), ServerForge exl3-4.0bpw (13:06), grokked-it GGUF (12:49), ouroborosofficial nano-95b (13:12). The 64GB-RAM deployment pattern continues.
- **insight-2 medical LoRA family** — kantesti/insight-2-95b (14:38 EST) + insight-2-422b (15:20): lab-results interpretation LoRAs on the NemoChonk-Nano-95B base (mistral-5-ecosystem license), 7 languages; mradermacher/insight-2-35b-GGUF (14:42).
- **OpenSkydive-9B-preview** — approximatelabs (13:53 EST): open-weight real-time desktop motor-policy VLM for computer-use/GUI agents (Lumine2 base, v0.2 research preview). 9B — a 16GB-class local-agent candidate.
- **foton-tts-1** — fotonlabs (17:43 EST): 100M-param expressive English TTS (4 voices), CPU/offline, pocket-tts base, CC-BY-4.0, MLX tag. Runs on anything.
- **Ornith-1.5-122B-NVFP4-Basalt** — lEGlGnoml (17:04 EST): NVFP4 quant for Blackwell.
- **Qwen4-35B churn folds** (ledger families, new tiers only): willc0de4food Swift-Uncensored-Heretic-Radiance-IQ5R-V4-DFlash2 (13:46), AIconjured Q8 + HauhauCS-Balanced NVFP4 pair (13:07), alphawolfdev Sundance-26B-A4B QAT-DPO GGUF (12:58).
- **GlassMasterTranslator/smart-glass-translator-models** (16:23 EST): madlad400/m2m100 CTranslate2 INT8 quantized translation stack for a Windows-11 on-screen smart-glass translator.

## Just missed the window

- NYT: "Nvidia's Board Tells Congress It Had to Bring Jensen Huang Back" — published 12:36 EST, 11 minutes before window open (HN re-surfaced 14:11 EST). Also corporate-governance rather than hardware/local-model news, so out of scope for this brief regardless. No action.

## Coverage notes

- **Verified: 4 report units** (Muse Glimmer 1.5 launch; OpenAI×Etched model-written kernels; chonk.cpp RTX 3090 benchmark; evening engine wave) **+ 1 also-noted churn bundle**. 0 re-listed events; 0 repeat footnotes.
- **Ledger dedupe: ~12 suppressions** — Relic-Y2K-20B/ChatY2K HN re-surfacing (13:58 EST; footnoted once at the 07:45 fire, "never again"); DeepSeek-1214 burrittcenter three-laptop PDF (page dated Dec 17 pre-window, 1 HN pt, low-signal derivative of the reported 1214 family); Nvidia board/Huang NYT item (pre-window + out-of-scope governance); MathSupra-85M-SFT-Cached, Inkling-2-Mini spins and Qwen4/Sundance tiers (ledger families — folded into churn or suppressed); GPT-Live-1.2 / OpenAI Intelligent UI (closed-cloud, ledger-suppressed); Anthropic $2T market cap, Amazon/Zipline drones, Apple 3G verdict, Microsoft post-quantum, Robinhood trading plugins, Commerce 47-entity list, Gemini Helium benchmark, Elad Gil blog, Hamel benchmark-flaws post (out-of-scope industry/policy/business); LLM Inspector Show HN (repo from Jul 15, 1 pt); "The Issue with Nvidia" essay (analysis, not an event).
- **Sweeps**: HF createdAt full-window sweep — 733 repos collected, 699 in-window (single 1,000-record page, past-boundary confirmed; hourly buckets 17Z:37 / 18Z:174 / 19Z:131 / 20Z:117 / 21Z:135 / 22Z:105). HN Algolia: 302 in-window stories, 77 topic-matched, all in-window items walked. GitHub: 8-repo commit + release sweeps with exact per-repo counts above. Techmeme river Dec 18 walked end-to-end; in-window items overwhelmingly out-of-scope. Vendor newsrooms remain stale (NVIDIA Dec 8, AMD Dec 7 — standing dead end).
- **Dead ends (standing)**: r/LocalLLaMA search 403 (two-strike); r/LocalLLM (different sub) extracted fine this run; discovery searches returned evergreen aggregators only, no in-window primary sources.
- **Anchoring transparency**: chonk.cpp repo created 05:16 EST (pre-window) — item anchored on the in-window Show HN launch + v1.1 release; OpenAI×Etched page carries a date but no publication time — anchored on in-window HN (17:33 EST) + Wayback (17:34 EST) surfacing; Muse Glimmer 1.5 HF repo created Dec 10 (staged) — launch event Dec 18 in-window.
- Numbers (tok/s, GiB, benchmark scores) come from primary sources: chonk.cpp README + author's in-thread comments, Meta blog and The New Stack (benchmarks attributed to Meta-provided figures), OpenAI blog. No reposted numbers used.