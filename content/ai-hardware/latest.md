# AI Hardware & Local Models Brief — Dec 5, 2026 evening

**Window: 2026-12-05 12:47 → 17:45 EST** (previous fire 12:47 covered 08:48→12:47; this is a new-items-only edition).

- A clean-room sub-1-bit distillation of Qwen4-35B-A3B runs natively at **0.736 bits per routed-expert weight** in **5.01 GiB of GPU-resident weights** — served on a single DGX Spark via a custom binary low-rank kernel, but it loses broadly to the 1.75-bit teacher distill (171 vs 250 agentic tasks).
- Zellige's **BasinKV for Qwen4** rides Qwen4's trained QSA indexer to fit **256K context inside 21.8 GiB on a 24 GB L4** (stock llama.cpp OOMs at 32K) and beats stock decode **+14.7%** on A100 and MI300X — an update on the previously footnoted BasinKV offload project.
- mradermacher shipped an in-window quant wave: **Qwen4-35B-A3B OBLITERATED/RP-Uncensored**, a **Moonlight-16B-A3B ablit i1** ladder down to 5.2 GB, **Apertus-Nash-8B**, and MiniCPM5-15B-A2.5B imatrix tiers.
- Engine waves: llama.cpp's **Hexagon Gated Delta Net optimization**, vLLM's **MRV2 drafter-sync fix + RDNA3 W4A16 MoE prefill + Nemotron-3.5-Transcribe ReplaySSM**, and SGLang's **NPU KV offload + suffix-only disaggregation cache**.

## Community spins and quantizations

**Sub-1-bit Qwen4 runs natively at 0.736 bpw in ~5 GiB of VRAM — and honestly isn't good enough yet**
Event date: 2026-12-05 (research post; surfaced to HN 16:25 EST, in-window). Aitherium's "chapter three" distills Qwen4-35B-A3B down to 0.736 bits per routed-expert weight using a clean-room LittleBit-2 recipe (joint-ITQ rotation + dual-SVID init + forward-KL distillation), factoring each expert into two binary low-rank matrices. A custom binary low-rank tensor type in its awzeal engine serves the weights natively — no expansion to FP16 — matching an FP64 reference to ~3e-7 relative error. It passes 171/343 agentic tasks vs 250/345 for the 1.75-bit v2 distill and 204/341 for the original, with broad losses in multi-turn context (24→13) and reasoning (58→39). Decode on DGX Spark was 16.4–24.9 tok/s on a busy shared GPU (lower bound, not comparable across columns). Training cost $231 on one rented 8×A100 node. Vendor self-report; the kernel is not yet in the public awzeal-core repo.
**Why it matters:** This is a real, measured sub-1-bit MoE that loads without dequantizing — a meaningful VRAM-floor data point even though the authors say it isn't shippable. It shows how far 35B-A3B class models can be squeezed onto small local hardware, and where the quality cliff sits.
**Local inference:** ~5.01 GiB GPU-resident weights on a single DGX Spark; binary low-rank kernel (private awzeal engine), not RTX 5060 Ti / stock llama.cpp compatible.
Source: Aitherium, "Sub-1-Bit Qwen4-35B-A3B: It Runs Natively at 0.74 Bits. It Isn't Good Enough Yet" (2026-12-05) — https://blog.aitherium.com/blog/sub-1-bit-qwen4-35b-littlebit2-awzeal
Source: Hacker News (story 50777996, 21:25 UTC) — https://news.ycombinator.com/item?id=50777996

**In-window quant wave: Qwen4 ablits, Moonlight-16B i1, Apertus-Nash-8B, MiniCPM5 tiers**
Event date: 2026-12-05, HF uploads 13:30–17:29 EST (in-window). mradermacher posted Qwen4-35B-A3B-OBLITERATED (Q2_K 25.3 GB → Q8_0 59.5 GB, 56B-param qwen4exp, 0.7 GB mmproj) and Qwen4-35B-A3B-RP-Uncensored; a Moonlight-16B-A3B-Instruct-OBLITERATED-BF16 imatrix ladder from 5.2 GB (IQ1_S) to 14.4 GB (Q6_K); Apertus-Nash-8B static + i1 (Q4_K_M 5.5 GB, 9B params, Apache-2.0, Swiss-AI Apertus-v1.5-8B reasoning/math finetune); and MiniCPM5-15B-A2.5B-Base i1. Also noted: badoot's gemma-4-26b-a4b-zero-trust GGUF (22:26 UTC), a tool-use/agent-safety quantized spin.
**Why it matters:** Day-0 GGUF coverage keeps fresh open-weight and abliterated spins runnable on consumer VRAM within hours — the Qwen4 35B-A3B ladder spans roughly 25–60 GB, so a 24 GB card needs a Q2/Q3 tier while 48 GB+ handles Q4_K_M.
**Local inference:** Qwen4-35B-A3B quants ~25–60 GB (24 GB / 48 GB+ VRAM tiers); Moonlight-16B i1 5.2–14.4 GB (8–16 GB cards); Apertus-Nash-8B 3.6–9.3 GB (8 GB class).
Source: HF mradermacher/Qwen4-35B-A3B-OBLITERATED-GGUF — https://huggingface.co/mradermacher/Qwen4-35B-A3B-OBLITERATED-GGUF
Source: HF mradermacher/Moonlight-16B-A3B-Instruct-OBLITERATED-BF16-v1-i1-GGUF — https://huggingface.co/mradermacher/Moonlight-16B-A3B-Instruct-OBLITERATED-BF16-v1-i1-GGUF
Source: HF mradermacher/Apertus-Nash-8B-GGUF — https://huggingface.co/mradermacher/Apertus-Nash-8B-GGUF

## Inference software and benchmarks

**Update on previously reported: BasinKV for Qwen4 — 256K on a 24 GB GPU, +14.7% decode**
Event date: 2026-12-05 (new Qwen4 support page and benchmarks; surfaced to HN 13:05 EST, in-window). This is a material update to the BasinKV sparse-KV-offload project footnoted on 2026-12-02. Zellige now rides Qwen4's trained Query-Sparse Attention indexer (4-token pooling, top-2048 selection) behind a fixed GPU CLOCK working set, keeping pooled FP16 keys on device and streaming pinned host INT8 KV over zero-copy PCIe UVA. On an ECC 24 GB L4 it holds 21.8 GiB flat from 1K to 256K (43.6 tok/s decode, 1,433 tok/s prefill) where stock llama.cpp OOMs at 32K; on A100-80GB 256K decode is 77.1 vs 67.2 tok/s (+14.7%) at 7.2 GiB less VRAM, and on MI300X 89.8 vs 78.3 tok/s (+14.7%). INT8 KV is critical: WHT-INT4 collapsed 18-turn coding from 15/18 to 6/18 because Qwen4's unnormalized V carries 6.1× channel outliers. Self-reported; raw logs published.
**Why it matters:** Long-context Qwen4 inference is now practical on a 24 GB card — the ECC L4 has *less* usable memory than a consumer 3090/4090 — and the A100/MI300X results show the offload can be faster than stock, not just smaller.
**Local inference:** 24 GB L4 (256K, ~21.8 GiB peak with 1 CPU-offloaded MoE layer); 24 GB RTX 3090/4090; A100-80GB and MI300X. llama.cpp API v12; SGLang/vLLM V1 QSA integration planned.
Source: Zellige AI, "BasinKV for Qwen4: 256K Context on a 24 GB GPU" (2026-12-05) — https://zellige.ai/research/basinkv-qwen4
Source: Hacker News (story 50776096, 18:05 UTC) — https://news.ycombinator.com/item?id=50776096

**llama.cpp in-window builds: Hexagon Gated Delta Net optimization, folded-quant model list**
Event date: 2026-12-05, commits 14:59–17:22 EST (builds b13018/b13019/b13023; in-window commits). #33831 optimizes the Qualcomm Hexagon Gated Delta Net path and improves fusion; #33753 unifies the model list with folded quants and adds microphone dictation; #33795 switches the suggested-MCP icon and #33805 fixes Safari mic warm-up prompting.
**Why it matters:** Gated Delta Net is the recurrent-attention layer in Qwen4's 30 GDN layers; a faster Hexagon path directly benefits Snapdragon X / on-device Windows ARM inference.
**Local inference:** Snapdragon X Hexagon NPU (Gated Delta Net); general llama.cpp builds across backends.
Source: https://github.com/ggml-org/llama.cpp/commit/7258196b (hexagon GDN, 22:22 UTC) and https://github.com/ggml-org/llama.cpp/commit/0c8a9726 (folded quants, 20:04 UTC)

**vLLM in-window wave: MRV2 drafter sync, RDNA3 W4A16 MoE prefill, Nemotron-3.5-Transcribe**
Event date: 2026-12-05, ~10 commits 15:09–17:40 EST. #69905 makes the MRV2 step output wait for the drafter on KV producers/receivers (spec-decode correctness); #72089 adds a WMMA prefill path for RDNA3 W4A16 MoE (consumer AMD); #65520 adds ReplaySSM support for Nemotron-3.5-Transcribe; #63134 shares one NIXL agent across elastic-EP reconfigurations for MI355 scaling; #70926 fixes an out-of-bounds M-RoPE read in Hy4 breakable CUDA graphs. Multiple CI/ROCm fixes round out the wave.
**Why it matters:** The RDNA3 W4A16 MoE path and the MRV2 spec-decode fix both change what consumer AMD and multi-GPU setups can run reliably; ReplaySSM extends the stack to recurrent/ASR models.
**Local inference:** RDNA3 (RX 7000-series) consumer GPUs; MI355 multi-GPU; Hopper/Blackwell for Hy4 graph capture.
Source: https://github.com/vllm-project/vllm/commit/2dffb157 (RDNA3 W4A16 MoE, 20:09 UTC) and https://github.com/vllm-project/vllm/commit/eebc0751 (MRV2 drafter sync, 22:40 UTC)

**SGLang in-window wave: NPU KV offload, suffix-only disaggregation cache, spec-decode streaming**
Event date: 2026-12-05, ~15 commits 13:07–16:11 EST. #47383 adds native LIM and CopySFA KV offload for NPU; #55452 adds suffix-only block scales and a prompt-only decode radix cache for disaggregation; #55540 streams a queued speculative-decode result from the sampling barrier; #47340 supports Nemotron 3.5 Rerank multimodal reranking; #55265 adds LingBot-VLA-2.0 diffusion support, plus a large PD/mem-cache reliability series.
**Why it matters:** NPU KV offload and prompt-only decode caching are exactly the primitives that let long-context and PD-disaggregated serving fit in limited local or edge memory.
**Local inference:** NPU backends (KV offload); disaggregated multi-GPU serving; VLM/robotics diffusion workloads.
Source: https://github.com/sgl-project/sglang/commit/291fbfcc (NPU KV offload, 21:11 UTC) and https://github.com/sgl-project/sglang/commit/4ce5e714 (suffix-only block scales, 20:41 UTC)

## Just missed the window

- Ollama v0.40.22-rc0 was published at 11:41 EST (16:41 UTC), about 66 minutes before the window opened; not previously reported, footnoted once here.

## Coverage notes

- **6 verified report units** (2 leads read in full, 1 quant roundup, 3 engine-merge roundups) + 1 also-noted tier + 1 one-time footnote. New base-weight flagship: none in-window. In-window hardware/silicon launch: none — the ServeTheHome Arc Pro B65 Super piece (13:00 EST) is re-coverage of the 12-04 launch and is suppressed.
- **Dedupe:** suppressed as already-reported (~14): Qwen4-35B-A3B-Uncensored-v2-GGUF and Kvark-Sparkle-2.0 / PhoneAgent / MiniCPM5-i1 / Sico-GUI-9B-i1 tiers (all in the 12:47 fire ledger), Arc Pro B65 Super + ASUS UGen, AIB Q3 shipments, PC-shipment forecasts, Allwinner V883, V-Color 128 GB RDIMM, YMTC NAND, and the prior engine waves; the BasinKV launch footnote is explicitly named as an update, not re-listed.
- **Lane health:** r/LocalLLaMA dead (search.rss 404 + 429, both lanes); web_search backend flaky (roughly half of queries failed); VideoCardz/Wccftech feeds failed to fetch; Hugging Face createdAt feed capped near 100 records/query (partial); TPU/Register/Tom's/CNX/STH feeds healthy but yielded no new in-window AI-silicon item; only 0 commits for TRT-LLM and Ollama in-window (Ollama rc0 landed pre-window).
- No padding with stale or adjacent-day material; counts derive from the manifest above.
