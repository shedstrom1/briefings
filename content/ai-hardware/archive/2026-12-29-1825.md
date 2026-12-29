# AI Hardware & Local Models Brief — December 29, 2026, 17:45 ET

Window: **2026-12-29 12:45 EST → 2026-12-29 17:46 EST** (previous fire → helper now; **17:45:00–22:46:00 UTC**). New items only: the underlying event date, not article freshness, governs.

## TL;DR

- **No new silicon launch was verified.** Most hardware coverage was pre-window re-coverage; the Intel Explorer Island/Xe5 rumor is footnoted as a near miss.
- **Gray Coder One 14B** adds an Apache-2.0 Qiskit coding fine-tune as both a LoRA adapter and merged BF16 weights. The author reports 127/265 Qiskit HumanEval tasks versus 102 for IBM's 14B model, with important eval caveats.
- **Unsloth** makes Windows RTX 50 decode CUDA graphs the default and fixes FP8 first-answer stalls on RTX/DGX Spark. Author benchmarks show large latency reductions, but not every card was tested.
- **HalfWit** and **Muse Distilled** add a tiny NemoChonk adapter and a 9B GGUF/iMatrix ladder. Their headline metrics are author-reported and need independent reproduction.
- **vLLM** lands Nemotron Shortcut expert-overlap and Mistral5 SparseMQA DCP/draft-graph improvements aimed at GB200/GB300 serving.

## AI hardware and silicon

**No new verified hardware or silicon items were first disclosed inside this window.** Several prominent hardware stories were excluded because the original announcement or leak predates the window; see Coverage notes.

## Model releases

**Gray Coder One 14B: Qiskit coding fine-tune ships as LoRA and merged BF16 weights**  
Event: **2026-12-29** — LoRA adapter at **20:59:04 UTC (15:59 EST)**; merged BF16 checkpoint at **21:19:44 UTC (16:19 EST)**.

Gray Area Labs fine-tuned Qwen2.5-Coder-14B-Instruct for current Qiskit 2.x using supervised fine-tuning followed by execution-checked rejection sampling on 2× RTX A6000 GPUs (about 2.4M training tokens and 6 GPU-hours). The release includes a roughly 562 MB LoRA adapter and a roughly 29.5 GB merged BF16 checkpoint (14.77B parameters), under Apache-2.0. In the author's GrayBench Qiskit HumanEval harness, Gray Coder One solved **127/265** tasks versus **102** for IBM's 14B Qiskit model and **82** for the base instruct model; the author says the three-seed mean of 124.3 is the fairer recipe estimate and that weak-test sensitivity and general Python gains were not significant.

**Why it matters:** this gives local quantum-coding users a reproducible fine-tune path and both adapter and merged-weight deployment options. The benchmark is the author's own harness, not an independent leaderboard result.

**Local inference:** the merged 14B BF16 checkpoint is about **29.5 GB**, so use a 32 GB+ GPU or host offload; the LoRA adapter can be applied to the base model with PEFT or vLLM LoRA support. Training used **2× RTX A6000**.

Source: Gray Coder One LoRA (Hugging Face), created 2026-12-29T20:59:04Z — https://huggingface.co/GrayArea-Labs/Gray-Coder-One-14B-LoRA  
Source: Gray Coder One merged BF16 (Hugging Face), created 2026-12-29T21:19:44Z — https://huggingface.co/GrayArea-Labs/Gray-Coder-One-14B

## Community spins and quantizations

**HalfWit: a 156.7 KB zero-training adapter tries to stop NemoChonk Nano overthinking**  
Event: **2026-12-29 22:42:48 UTC (17:42:48 EST)**, inside the window by 3 minutes 12 seconds.

CommonSensei publishes a rank-1 weight-space adapter for Mistral's NemoChonk-Nano-95B-A7B-Preview, editing shared-expert MLP matrices in 11 of 40 layers without gradient training. The model card claims **99.0% bit-exact top-1 fidelity after reasoning**, 65–70% native MTP acceptance, and Terminal-Bench 2.1 results of **9/10 versus 8/10** for stock, with **2.43× fewer output tokens** and **1.74× faster wall-clock time** on an Apple M2 Max 64 GB. These are author-reported results, not independent reproductions; the small evaluation and unusual fidelity claims warrant caution.

**Why it matters:** if replicated, it could reduce reasoning-loop timeouts without retraining or replacing the base weights. A supplied MLX patch script can apply the adapter to local quantized checkpoints.

**Local inference:** author-tested on **Apple M2 Max 64 GB / MLX** at about 50–56 tok/s; PEFT/vLLM BF16/FP8 GPU paths are also documented. The underlying 95B model still requires substantial memory or expert offload.

Source: HalfWit model card (Hugging Face), created 2026-12-29T22:42:48Z — https://huggingface.co/commonsensei/NemoChonk-Nano-95B-A7B-HalfWit  
Source: HalfWit HF API metadata, createdAt 2026-12-29T22:42:48Z — https://huggingface.co/api/models/commonsensei/NemoChonk-Nano-95B-A7B-HalfWit

**Qwen3.5-9B Muse Distilled gets static and iMatrix GGUF ladders**  
Event: the fine-tune dates to **2026-12-27 (pre-window)**; the new in-window events are the **static GGUF ladder at 18:38:01 UTC (13:38 EST)** and **i1 ladder at 18:49:01 UTC (13:49 EST)**.

nphearum's independent QLoRA fine-tune distills Muse-Glimmer-1.5-30B reasoning and tool traces into Qwen3.5-9B. mradermacher now provides static quants from **Q2_K 4.0 GB through Q8_0 9.6 GB**, plus i1 quants from **IQ1_S 3.0 GB through i1-Q6_K 7.5 GB**, and vision mmproj files. The base card reports GSM8K **73→94**, MBPP **64→70**, and well-formed tool calls **100→99**, but explicitly says only the math gain is clearly larger than chance and that real-bug and agent gains are small.

**Why it matters:** this is a new quantization event for a small vision-capable local coding/math/agent model, not a new base-model release this window. The many tiers make it easier to choose a memory/quality point.

**Local inference:** 9B model; static **Q4_K_M 5.8 GB** or i1 **Q4_K_M 5.8 GB** plus roughly 1 GB mmproj fits 8 GB-class cards with headroom and 16 GB cards comfortably. Runs through llama.cpp, Ollama, LM Studio and similar local servers.

Source: Muse Distilled base model card (Hugging Face), created 2026-12-27 — https://huggingface.co/nphearum/Qwen3.5-9B-Muse-Distilled  
Source: Muse Distilled static GGUF (mradermacher), created 2026-12-29T18:38:01Z — https://huggingface.co/mradermacher/Qwen3.5-9B-Muse-Distilled-GGUF  
Source: Muse Distilled i1 GGUF (mradermacher), created 2026-12-29T18:49:01Z — https://huggingface.co/mradermacher/Qwen3.5-9B-Muse-Distilled-i1-GGUF

## Inference software and benchmarks

**Update on previously reported Unsloth RTX 50 performance work (ledger PR #27875): Windows decode CUDA graphs are now default**  
Event: **merged 2026-12-29 21:34:22 UTC (16:34 EST)**.

PR #28189 records the decode step once as a CUDA graph and plays it back for each token on Windows x64 compute-capability 12.0 cards. The author reports **2.5–12× faster** `generate()` and Studio chat on an RTX 5090, including faster first answers and same-token checks. The default is off for other NVIDIA cards, AMD and ARM64; the PR also documents memory-reserve and rounding caveats.

**Why it matters:** this brings Linux-style decode-graph performance to Windows RTX 50 local inference, but only the RTX 5090 was benchmarked; RTX 5060 Ti and other cards still need validation.

**Local inference:** Windows x64 RTX 50 (compute capability 12.0), author-tested on **RTX 5090**; this is not a measured RTX 5060 Ti result.

Source: Unsloth PR #28189, merged 2026-12-29T21:34:22Z — https://github.com/unslothai/unsloth/pull/28189

**Unsloth fixes FP8 first-answer stalls on RTX Spark and DGX Spark**  
Event: **merged 2026-12-29 21:59:23 UTC (16:59 EST)**.

PR #28199 replaces per-shape torchao kernel search with a fixed kernel choice on Spark's compute-capability 12.1 chip. On RTX Spark Windows ARM64, Qwen3-0.6B FP8-block first answers fall from **113.8 s to 1.7 s** and **115.6 s to 0.8 s**. Later decode times and logits are unchanged in the author's tests; DGX Spark Linux uses block mode but was not measured, and the first training step can be slower.

**Why it matters:** this removes multi-minute cold-start stalls for FP8 local models on GB10-class devices, directly relevant to DGX Spark and RTX Spark users.

**Local inference:** **RTX Spark Windows ARM64 measured**; DGX Spark Linux block-FP8 path unmeasured; other GPU families keep their existing kernels.

Source: Unsloth PR #28199, merged 2026-12-29T21:59:23Z — https://github.com/unslothai/unsloth/pull/28199

**Update on previously reported Nemotron Shortcut work (ledger PR #68198): vLLM overlaps MoE experts with attention and fixes draft-prefill masking**  
Event: **merged 2026-12-29 17:58:11 UTC (12:58 EST)**.

PR #77512 scopes draft-row masking and overlaps routed experts with attention under expert parallelism. In author AIPerf tests on **4× GB300 DP4+EP at concurrency 336**, output throughput rose **5.9% per GPU**, median tokens/s/user rose **5.2%**, and p90 TTFT fell **10.2%**. GB200 results were smaller or mixed.

**Why it matters:** this improves large multi-GPU speculative decoding and first-token latency; it is not a consumer-GPU optimization.

**Local inference:** **GB200/GB300 DP/EP clusters**; no consumer VRAM fit claimed.

Source: vLLM PR #77512, merged 2026-12-29T17:58:11Z — https://github.com/vllm-project/vllm/pull/77512

**Also noted: vLLM adds Mistral5 SparseMQA DCP ShardQ and fused draft CUDA graphs**  
Event: **merged 2026-12-29 18:25:37 UTC (13:25 EST)**.

PR #77292 generalizes DCP ShardQ to single-KV-head non-MLA SparseMQA, fuses multi-step draft metadata updates and avoids alignment recompiles. The author reports **1.54–3.34× single-layer speedup** over Pure DCP on long prefills across 4× GB300 TP4/DCP4, saving **21–107 ms/step** across 12 sparse layers. Draft acceptance was 2.40 versus 2.37, and alignment output parity was bitwise.

**Why it matters:** this targets long-context Mistral5 serving on GB300. The large numbers are kernel-level author benchmarks, not an end-to-end consumer speedup.

**Local inference:** **4× GB300 SM103 TP4/DCP4** author-tested; single-GPU end-to-end draft-graph gain was neutral in the author's test.

Source: vLLM PR #77292, merged 2026-12-29T18:25:37Z — https://github.com/vllm-project/vllm/pull/77292

**Also noted: update on llama.cpp few-row MMQ work (ledger PR #30605): HIP kernel ported to CDNA and RDNA**  
Event: **merged 2026-12-29 17:49:16 UTC (12:49 EST)**.

PR #33411 rewrites mmq-few for CDNA, ports it to RDNA and adds MXFP4 support. Author benchmarks show mostly parity with selected gains—up to **1.30×** on AI PRO R9700 for granite Q8_0 at microbatch 8 and **1.18×** on RX 7900 XTX at microbatch 16—but many cases are approximately 1.00× or regressions.

**Why it matters:** this broadens AMD few-row quantized kernels; the result is workload-dependent rather than a universal speedup. A CUDA SASS comparison in the PR found no NVIDIA regression.

**Local inference:** author-tested on **AMD Instinct MI100, RX 7900 XTX and Radeon AI PRO R9700**.

Source: llama.cpp PR #33411, merged 2026-12-29T17:49:16Z — https://github.com/ggml-org/llama.cpp/pull/33411

**Also noted: Unsloth fixes MLP-only LoRA on stacked-expert MoE models**  
Event: **merged 2026-12-29 22:06:11 UTC (17:06 EST)**.

PR #28201 makes MLP-only LoRA fall back to stacked experts when no linear layer matches, fixing `No layers to finetune` failures on gpt-oss and most MoE models since Transformers 5. Across 4,840 tiny-model cases, **574** that previously stopped now train, while existing successful paths are unchanged. Large-GPU training and vLLM generation were not tested.

**Why it matters:** this unblocks expert-only fine-tuning for local MoE workflows, but validation is limited to CPU tiny models.

**Local inference:** CPU tiny-model tests; full-size MoE GPU training and vLLM generation remain untested.

Source: Unsloth PR #28201, merged 2026-12-29T22:06:11Z — https://github.com/unslothai/unsloth/pull/28201

**Also noted: SGLang router unifies chat rendering and tokenization on sglang-processor**  
Event: **merged 2026-12-29 19:57:32 UTC (14:57 EST)**.

PR #60388 removes duplicated Jinja and Kimi chunking from sgl-router, adds fail-closed parser compatibility checks and cache-only Hugging Face fallback, and forwards `input_ids` only for matching fleets. The author reports **819 sglang-server and 282 sgl-router tests passing**; there is no hardware performance claim.

**Why it matters:** this reduces prompt/token drift between router and backend workers, improving serving consistency more than raw speed.

**Local inference:** SGLang router deployments on any backend; no VRAM or tokens/sec change claimed.

Source: SGLang PR #60388, merged 2026-12-29T19:57:32Z — https://github.com/sgl-project/sglang/pull/60388

## Just missed the window

**Intel Explorer Island / Xe5 rumor**  
The original VideoCardz disclosure was **2026-12-29 16:34 GMT (11:34 EST)**, before the 12:45 EST window start. TechPowerUp re-covered it at **12:57 EST (17:57 UTC)**, inside the window, but that does not pull the underlying leak forward. Jaykihn claims Intel could use Xe5 on 18A-P for Explorer Island in 2028; this remains an **unconfirmed rumor**, not an Intel announcement.

**Local inference:** data-center accelerator roadmap only; no consumer VRAM, price or availability was announced.

Source: VideoCardz, published 2026-12-29T16:34:12Z — https://videocardz.com/newz/intel-xe5-architecture-reportedly-coming-in-2028-with-explorer-island-xe3pv3-for-razor-lake-ax  
Source: TechPowerUp, re-covered 2026-12-29 12:57 EST — https://www.techpowerup.com/356229/intel-explorer-island-data-center-gpu-reportedly-jumps-to-xe5-could-arrive-in-2028

## Coverage notes

- **Reconciled 33 candidates:** **10 verified report units** (1 model release, 2 community/quant items, 7 inference-software items), **5 ledger-dedupe suppressions** (including 1 repeat `missed:` footnote), **17 other pre-window/out-of-scope/unverified exclusions**, and **1 new just-missed footnote**. Gray Coder is one event with two milestones; Inkling static+i1 is one suppressed quant-family event.
- **Ledger dedupe suppressed:** Moore Threads S180; the Inkling-2-Mini static+i1 quant family; the GEEKOM CES local-AI cluster (repeat missed footnote); nv-uefi/CUDA-core unlock re-coverage; and Buncha.ai router.
- **Notable exclusions and dead ends:** INNO3D's anniversary card (official INNO3D announcement Dec 16 and Hardware Busters Dec 28, not new); Musk/SpaceXSI pricing denial (X status decoded to 05:33 UTC, pre-window); the Nemotron 4 rumor (X status decoded to 16:45 UTC, pre-window and unverified); the Qwen4 dual-2080 matrix repo (created 11:48 UTC, pre-window); and multiple gaming-only laptop/GPU stories.
- **Collection limitations:** Reddit's anonymous feed returned **HTTP 404**, so r/LocalLLaMA could not be swept. NVIDIA newsroom/blog URLs returned 404. ServeTheHome had no new in-window items. Hugging Face was high-volume and several uploads had no model card or primary claims to verify.
- **Fresh negative checks at 18:20 EST:** official Hugging Face org feeds for **mistralai, Qwen, nvidia, thinkingmachines and google** showed no new `createdAt` inside the window; recent `lastModified` touches were older/cosmetic. The global catalog was high-volume and is marked partial, not exhaustive.
- Voice is disabled for this edition; no audio was rendered.
