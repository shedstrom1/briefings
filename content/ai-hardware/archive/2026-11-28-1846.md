# AI Hardware & Local Models Brief — SC26 RISC-V test silicon, faster tokenization and diffusion parallelism

**Window:** 2026-11-28 12:45 → 17:45 EST (previous fire → now). Five-hour Saturday-afternoon window; new items only.

- **NextSilicon showed its Arbel RISC-V server test chip at SC26** — a 5 nm, 2.5 GHz host CPU spun out of its Maverick-2 dataflow accelerator; the company expects a shipping part would need 64–128 cores and >3 GHz.
- **llama.cpp merged a tokenization rewrite** that cuts llama-bpe tokenize time 40% on a ~180 KB text (qwen2 −18%, command-r −14%), with all 15 tokenizer tests passing.
- **vLLM made DeepSelect the default prefill top-k ranker on SM100**: 1.71–7.31× faster top-k on B200 and 3.4–5.3% lower median TTFT on 2×B300 with DeepSeek-V4.1-Flash.
- **SGLang added pipeline parallelism for diffusion DiTs** — `--pp-size P` cuts per-GPU DiT weights to ~1/P and denoise time 22–26% on Wan2.1/2.2, with bit-identical output.
- **No new open-weight model or community quant landed inside the window**: the HF creation feed only showed uploads timestamped after the 22:45 UTC close.

## AI hardware and silicon

**NextSilicon shows Arbel RISC-V test chip at SC26**
*Event date: 2026-11-28 (ServeTheHome, 15:52 EST — in window).* At the SC26 booth ServeTheHome photographed NextSilicon's Arbel on a carrier test board (marker-numbered "34"), not a shipping product. The part began as the serial control processor for the company's Maverick-2 dataflow accelerator and was spun out as a standalone server CPU: 5 nm TSMC, 2.5 GHz, 10-wide issue, 480-entry reorder buffer, 64 KB L1I, 1 MB L2 and 2 MB L3 per core, RVV vector support, with CXL and DDR5. NextSilicon's own target for a shipping version is at least 64–128 cores beyond 3 GHz; at SC26 the die was under glass on a test board.
*Why it matters:* It is a second, general-purpose CPU path from a vendor otherwise known for dataflow/HBM accelerator silicon — a RISC-V host for the AI/HPC socket rather than another inference ASIC. Real availability looks like 2028, so this is a roadmap sighting, not a purchasable part.
*Local inference:* Server/host-class silicon only — no workstation, DGX Spark or 16 GB GPU fit; its relevance is as the control/host CPU beside a dataflow accelerator, not as a local inference device.
Source: "NextSilicon Arbel RISC-V CPU Shown at SC26," ServeTheHome (2026-11-28 20:52 UTC / 15:52 EST) — https://www.servethehome.com/nextsilicon-arbel-risc-v-cpu-shown-at-sc26/

## Model releases

No open-weight model release, license change or locally relevant closed release was first disclosed inside this window. The only in-window "model" chatter was re-coverage of already-reported items (see Coverage notes).

## Community spins and quantizations

No GGUF, GPTQ, MLX or NVFP4 community upload cleared the in-window bar. The Hugging Face creation feed's first relevant entries (e.g. `jabbatheduck/GLM-5.3-Flash-NVFP4-Basalt`, `eatorres510/Qwen3-30B-A3B-MLX-EITS-3-6bit`) are timestamped 23:01 UTC or later — after the 17:45 EST / 22:45 UTC window close — and are therefore out of window.

## Inference software and benchmarks

**llama.cpp: unicode tokenization rewritten, llama-bpe tokenize time down 40%**
*Event date: 2026-11-28 (PR #33164 merged 16:28 EST — in window).* PR #33164 removes two redundant UTF-8 conversions and a per-byte string copy from the tokenizer path: `unicode_byte_encoding_process()` now encodes already-valid UTF-8 bytes directly, `unicode_regex_split()` appends in place via a shared `unicode_cpt_to_utf8(cpt, out)` helper, and `unicode_byte_to_utf8()` returns a const reference. Median tokenize time on ~180 KB of text fell from 9.98 to 5.99 ms for llama-bpe (−40%), 20.00 → 16.39 ms for qwen2 (−18%), 23.16 → 19.87 ms for command-r (−14%), with gemma-4 −4% and deepseek-llm −5%; all 15 `test-tokenizer-0` CTest cases pass.
*Why it matters:* Tokenization is a fixed cost paid on every prompt and every processed document; on long-context and RAG-style workloads a 40% cut shows up before the first token is generated, on every backend. It is a host-side change, so it helps CPU-only rigs as much as GPU servers.
*Local inference:* Applies to all hardware (CPU, CUDA, Metal, Vulkan, SYCL) — a front-end speedup, not a VRAM-class change; largest wins are llama-bpe/qwen2/command-r vocabularies.
Source: "unicode : speed up tokenization," ggml-org/llama.cpp PR #33164 (merged 2026-11-28 21:28 UTC / 16:28 EST) — https://github.com/ggml-org/llama.cpp/pull/33164

**vLLM: DeepSelect becomes default prefill top-k ranker on SM100**
*Event date: 2026-11-28 (PR #66352 merged 13:33 EST — in window).* PR #66352 makes the `auto` sparse-indexer backend rank BF16 prefill logits with DeepSelect on SM100/SM103 instead of converting to FP32 and calling `top_k_per_row_prefill`; decode, explicit backends and batch-invariant mode are unchanged, and NaN rows now get −1 on the dense path. On DeepSeek-V4.1-Flash, TP2 on 2×B300 with an MXFP4 indexer cache, median TTFT for 8,064 new tokens after a 512K prefix hit dropped 3.4–5.3% across four rounds; prefill top-k on real logits ran 1.71–7.31× faster on B200 across 4K–1M keys per row, with GSM8K and passkey retrieval unchanged.
*Why it matters:* It is a default-on change, so existing Blackwell serving stacks pick up lower long-prefix TTFT without a config edit — directly relevant to agentic and long-context workloads where prefill dominates.
*Local inference:* NVIDIA SM100/SM103 only (B200/B300-class datacenter GPUs); no RTX 5060 Ti 16 GB or DGX Spark benefit — this is a Blackwell-server path.
Source: "[Perf][DSA] Rank BF16 prefill indexer logits with DeepSelect by default on SM100," vllm-project/vllm PR #66352 (merged 2026-11-28 18:33 UTC / 13:33 EST) — https://github.com/vllm-project/vllm/pull/66352

**SGLang: pipeline parallelism for diffusion DiTs cuts per-GPU weights and denoise time**
*Event date: 2026-11-28 (PR #53704 merged 17:23 EST — in window).* PR #53704 adds `--pp-size P`, splitting a diffusion transformer's repeated blocks into P contiguous stages so each GPU loads only its own blocks (~1/P of DiT weights) and only the residual stream crosses a stage boundary once per forward. On H200 with Wan2.1 T2V 1.3B, denoise time fell 4,442 → 3,269 ms at PP3 (−26%); Wan2.2 TI2V 5B went 9,048 → 6,732 ms (−26%), with PP2 at −22/−23%, all outputs bit-identical (matching md5). The win comes from overlapping the two serial CFG branches; Wan2.1/Wan2.2 are the only DiTs opted in so far, and combining PP with SP/TP/CFG or across nodes is not yet tested.
*Why it matters:* It gives large video/image DiTs an option that keeps per-block communication inside a node and lets a model that will not fit one GPU run across several — a hardware-fit change rather than a kernel tweak. For models that do fit, CFG or sequence parallelism remains the better latency tool.
*Local inference:* Multi-GPU H200-class (validated single node, PyTorch 2.14.1+cu130); not a single-consumer-GPU path — aimed at diffusion DiTs whose weights exceed one GPU.
Source: "[Feat] diffusion: Split the DiT across pipeline-parallel stages," sgl-project/sglang PR #53704 (merged 2026-11-28 22:23 UTC / 17:23 EST) — https://github.com/sgl-project/sglang/pull/53704

**Also noted (in-window merges, minor):**
- llama.cpp: `cpp-httplib` vendor update to 0.68.0 (#33259, 16:28 EST) and `--chunks` honored with `llama-perplexity --kl-divergence` (#32257, 17:03 EST). *Local inference:* build/dependency and benchmark-tool fixes, all backends.
- vLLM: special tokens treated as plain text in DeepSeek-V4.1 messages (#68468, 16:06 EST) and multimodal processor cache kept across a keep-pause (#70421, 15:41 EST). *Local inference:* correctness/caching fixes, all hardware.
- SGLang: PixelUMM token RMSNorm fused on SM120 (#53765, 17:02 EST), per-request diffusion batching policies (#53247, 13:54 EST), batch-invariant mHC pre for GLM-5.3 and MiniMax sparse-attention decode on ROCm (#49812/#46397, 16:19–16:25 EST), Apple MPS Unlimited-OCR v2 KV-pool sizing (#48932, 12:58 EST), and streaming ASR transcription tests (#22731, 17:03 EST). *Local inference:* SM120 Blackwell, ROCm, and Apple Silicon respectively.
- Sources: https://github.com/ggml-org/llama.cpp/pull/33259 , https://github.com/ggml-org/llama.cpp/pull/32257 , https://github.com/vllm-project/vllm/pull/68468 , https://github.com/vllm-project/vllm/pull/70421 , https://github.com/sgl-project/sglang/pull/53765 , https://github.com/sgl-project/sglang/pull/53247 , https://github.com/sgl-project/sglang/pull/49812 , https://github.com/sgl-project/sglang/pull/46397 , https://github.com/sgl-project/sglang/pull/48932 , https://github.com/sgl-project/sglang/pull/22731

## Coverage notes

- **Verified count: 4 lead items + 10 in-window minor merges**, all with in-window source timestamps and full-text reads of the four leads. Counting unit = distinct underlying events/PRs, one entry per event. Zero verified model releases and zero verified community spins this window — a genuine Saturday lull, not a gap to pad.
- **Ledger dedupe:** at least 7 candidates suppressed as already-reported or already-footnoted — Razor Lake-S 12P/120 MB bLLC (re-reported by TechPowerUp at 16:26), DRAM price turn 4Q27 (footnote already used at 12:45), Kioxia GP2 18M IOPS (reported 11-26), B300 Huaqiangbei rack (reported 11-25), 24 KB assembly OS (footnote already used at 07:45), the ceo-transition WSJ profile, and ASUS 8 GB budget-PC RAM (reported 11-23). No new "Just missed the window" footnote was added.
- **Dead ends / limitations:** r/LocalLLaMA was unavailable this run (anonymous `.rss` returned 404 and search hit 429/404 on four chains) — logged, not treated as a negative finding. Hacker News river and targeted `gguf`/`llama.cpp` queries surfaced no in-window AI-hardware story. The HF creation feed was capped at ~30 records, all post-window, so a deeper in-window quant sweep was not possible. TensorRT-LLM, Ollama and ComfyUI had zero in-window commits. VideoCardz/Techmeme/The Register carried no in-window AI-hardware disclosure (their hardware items were pre-window or out of scope).
- A pre-window Tom's Hardware piece ("Caveman" 72 GB VRAM mining-rig pooling, 09:00 EST) fell outside the window and was not included.
