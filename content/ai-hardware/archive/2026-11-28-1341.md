# AI Hardware & Local Models Brief — Saturday 28 November 2026, 12:45 ET

**Window:** 2026-11-28 07:45 → 12:45 EST (previous fire → this fire; 5 hours; UTC 12:45→17:45). Fire-anchored; event dates, not article freshness, govern inclusion.

**TL;DR**
- **ramgod** went public on HN: a C++ layer over llama.cpp that streams MoE experts from SSD, running gpt-oss-20b (11.6 GB) and Qwen3-30B-A3B (18.6 GB) at 3.5–3.7 tok/s on a stock **8 GB M1 Mac** — 3.2–5.1× llama.cpp, where the default engine cannot load either model at all.
- **llama.cpp** merged an AMD HIP warp-level sum-reduction path (up to **1.18× decode on MI100** across a broad model sweep) and a Metal ADD-chain batch-size fix that removes an allocator crash on Apple Silicon.
- **vLLM** landed a ROCm wave: MiniMax M3/M3.1 memory-footprint KV offload for mono decode, a Gemma-4 D=512 segmented-attention extension, and a UMBP remote-object fetch optimization.
- **SGLang** merged paged-experts runners that sum top-k outputs themselves and a Mooncake KV-lease refinement; **TensorRT-LLM** removed 13 legacy compatibility import paths in a flagged breaking change.
- No new silicon announcement or open-weight release was first disclosed in the window. The TrendForce DRAM price-turn forecast landed Nov 27 — see "Just missed the window."

## Inference software and benchmarks

### **ramgod: MoE models larger than RAM run on an 8 GB Mac at 3.2–5.1× llama.cpp**
**Event date:** 2026-11-28 (Show HN posting 11:02 ET; repository first public 2026-11-27).

Ri4dH posted ramgod, a C++ wrapper that keeps llama.cpp doing the math but controls *when* expert weights move from SSD into RAM. It hooks llama.cpp's per-layer `ffn_moe_topk` router output, reads selected experts in 8 parallel 4 MB zero-copy chunks (`F_RDADVISE`, skipping resident pages via `mincore`), predicts the next layer's experts from the current hidden state (87–89% hit rate) and prefetches during compute, then pre-faults and `mlock`s the most-used experts. On an 8 GB M1 running macOS 26, gpt-oss-20b Q4_K_M (11.6 GB) hits **3.66 tok/s vs 0.72** for best-found llama.cpp settings (5.1×), and Qwen3-30B-A3B Q4_K_M (18.6 GB) hits **3.54 vs 1.12 tok/s** (3.2×); llama.cpp defaults fail with out-of-memory on both. Prompt processing also improves (2.6 s vs 11 s on a 13-token prompt).

**Why it matters:** it trades a small speed penalty against keeping 4-bit quality instead of dropping to a 2–3-bit quant that fits in 8 GB. It is niche by design — on a 16 GB+ Mac with the whole model resident, plain llama.cpp is faster. License is PolyForm Noncommercial 1.0 and it is built against llama.cpp 1.0.0 (Homebrew build 12359); internals are version-sensitive.

**Local inference:** Apple Silicon Mac (tested 8 GB M1, macOS 26), any GGUF MoE whose graph exposes `ffn_moe_topk` (gpt-oss-20b, Qwen3-30B-A3B tested); macOS-only, ~6.4–15 GB models larger than RAM, SSD bandwidth-bound.

Source: Show HN, "Ramgod – Run MoE LLMs bigger than RAM on an 8GB Mac, 3-5x llama.cpp," posted 2026-11-28 16:02 UTC — https://news.ycombinator.com/item?id=50678956 ; project README, https://github.com/Ri4dH/ramgod

### **llama.cpp: AMD HIP warp-reduce sum path gives up to 1.18× decode on MI100**
**Event date:** 2026-11-28 (merged 14:28 UTC / 09:28 ET).

PR #32215 replaces the HIP sum-reduction operator's `ds_permute_*` LDS-bridge path with warp-level `__builtin_amdgcn_mov_dpp`, handling GCN/CDNA half-wave reductions and working from gfx803 onward on any HIP version. The author's MI100 table shows consistent decode gains — llama 8B Q4_K_M 58.85→67.09 tok/s (1.14×), several Q2_K_M/Q3_K_M/Q4_K_M variants 1.14–1.18×, lfm2 MoE Q8_0 1.08× — with prefill essentially flat. A separate PR, #33217 (merged 15:42 UTC / 10:42 ET), keeps Metal's ADD-chain fusion independent of batch size so the graph node order no longer shifts with the microbatch; it fixes a scheduler reallocation failure under `GGML_SCHED_DEBUG_REALLOC`, reproduced on a Mac Studio M5 Ultra with a Nemotron-H dense model.

**Why it matters:** the HIP change is a rare cross-device, no-repack speedup for older AMD cards (GCN-era hardware included), and the Metal fix removes a real crash path for Apple Silicon users running debug builds.

**Local inference:** AMD GPUs gfx803+ incl. MI100 (HIP/ROCm); Apple Silicon Macs (Metal) for the ADD-chain fix. Model-size independent.

Source: llama.cpp PR #32215, merged 2026-11-28 14:28:55 UTC — https://github.com/ggml-org/llama.cpp/pull/32215 ; PR #33217, merged 2026-11-28 15:42:17 UTC — https://github.com/ggml-org/llama.cpp/pull/33217

### **vLLM ROCm wave: MiniMax KV offload, Gemma-4 D=512 attention, UMBP remote-object fetch**
**Event date:** 2026-11-28 (merges 14:08–15:11 UTC / 08:08–10:11 ET).

Four PRs merged in the window. #68646 enables UMBP (unified memory buffer pool) KV-cache offloading with MiniMax M3 and M3.1 **mono decode** on ROCm — large-MoE serving that keeps KV off GPU memory. #62666 extends `ROCM_SEGMENTED_ATTN` to head dimension D=512 for Gemma 4. #67943 cuts UMBP traffic by asking peer ranks only about objects rank 0 actually holds. #69143 defers Nemotron diffusion prompt logprobs until the first token-bearing output, fixing a scheduler assertion in pipeline-parallel mode (validated on RTX PRO 5000 72 GB Blackwell); diffusion PP>1 is now explicitly rejected rather than silently breaking.

**Why it matters:** the MiniMax M3 family is one of the heaviest open MoE stacks to serve locally; making its mono-decode KV offload work on AMD is a practical capacity unlock, and the Gemma-4 D=512 kernel widens ROCm attention coverage.

**Local inference:** AMD ROCm (MI-series, RDNA); #69143 validated on NVIDIA RTX PRO 5000 72 GB. Serving-side, not single-GPU desktop-focused.

Source: vLLM PRs #68646 (14:42 UTC), #62666 (14:08 UTC), #67943 (14:11 UTC), #69143 (15:11 UTC), 2026-11-28 — https://github.com/vllm-project/vllm/pull/68646 , https://github.com/vllm-project/vllm/pull/62666 , https://github.com/vllm-project/vllm/pull/67943 , https://github.com/vllm-project/vllm/pull/69143

### **SGLang: paged-experts self-summing runners and Mooncake KV restore-window leasing**
**Event date:** 2026-11-28 (merges 15:55–17:38 UTC / 10:55–12:38 ET).

PR #53398 adds runners that sum the top-k expert outputs themselves inside the paged-experts path, removing a host-side reduction step for offloaded experts. #53586 changes Mooncake KV lookups to lease only the restore windows actually needed, rather than a broader range, reducing contention on remote KV. #37449 redacts media payloads from loader error messages (multimodal), and #53781 sets an explicit 128-token page size in the Qwen3.5 HiCache file-backend test so storage flushes complete inside the deferred-flush timeout.

**Why it matters:** both performance PRs lower the overhead of expert- and KV-offload serving — the exact paths that make large MoE models fit on consumer or heterogeneous hardware.

**Local inference:** expert-offload and remote-KV serving setups (HiCache/Mooncake); no single-GPU consumer number published in these PRs.

Source: SGLang PRs #53398 (17:25 UTC), #53586 (15:55 UTC), #37449 (17:10 UTC), #53781 (17:38 UTC), 2026-11-28 — https://github.com/sgl-project/sglang/pull/53398 , https://github.com/sgl-project/sglang/pull/53586 , https://github.com/sgl-project/sglang/pull/37449 , https://github.com/sgl-project/sglang/pull/53781

### **TensorRT-LLM removes 13 compatibility import shims in flagged breaking change**
**Event date:** 2026-11-28 (merged 13:43 UTC / 08:43 ET).

PR #22257 deletes 13 legacy forwarding modules left in place during the code-layout epic — including `tensorrt_llm._torch.attention_backend`, `tensorrt_llm.executor.ray_executor`, `lora_helper` and `lora_manager`. Importing any removed path now raises `ImportError`, and pickles that reference those modules (notably `LoraConfig` pickled under `lora_helper`) can no longer be deserialized and must be recreated; `LoraConfig` is now exported from `tensorrt_llm.llmapi`. The 1.4 release notes list every path and its replacement.

**Why it matters:** a real compatibility break for anyone with saved LoRA artifacts or scripts written against 1.2/1.3 import paths — worth checking before upgrading to 1.4.

**Local inference:** affects TensorRT-LLM 1.4 users on any backend (VisualGen and LoRA paths called out); no VRAM or speed change.

Source: TensorRT-LLM PR #22257, merged 2026-11-28 13:43:39 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/22257

## Model releases
No open-weight release, license change, or locally relevant closed-model event was first disclosed inside this window. HF's in-window uploads were routine community fine-tunes already covered at the 07:45 fire; nothing met the new-item bar.

## Community spins and quantizations
No qualifying new quant tier or merge appeared in the window that was not already in the reported ledger. HF's timestamped upload stream (mradermacher, bartowski, unsloth) showed no new record-quant or trending spin inside 07:45–12:45 ET.

## AI hardware and silicon
No new GPU, NPU, accelerator, memory, driver, or pricing announcement was first disclosed in the window. Weekend outlet feeds (Tom's Hardware, TechPowerUp, ServeTheHome, The Register, VideoCardz) carried deal coverage and re-reports of Nov 25–27 stories, all out-of-window by event date.

## Just missed the window
- **TrendForce: DRAM contract prices to turn in 4Q27, declines widen in 2028.** The underlying research note is dated **2026-11-27** (Taiwan time), outside this window; Tom's Hardware re-reported it in-window at 12:20 ET. Base case: conventional DRAM contract-price growth converges through 2027, with server shipment growth possibly decelerating by 2027 as US midterm-election outcomes and a scaling-back of NVIDIA circular financing cloud demand. Source: TrendForce press release, 2026-11-27 — https://www.trendforce.com/presscenter/news/20261127-13327.html . Footnoted once; never repeat.

## Coverage notes
- **6 verified in-window items** (counting unit: underlying events) across 5 independent lanes: HN Show HN, GitHub (llama.cpp, vLLM, SGLang, TensorRT-LLM), Hacker News river, and the hardware-outlet index feeds. Leading stories were read in full (ramgod README, the llama.cpp/vLLM/TensorRT-LLM PR bodies).
- **~20 candidates suppressed** as already reported or out-of-window by event date — chiefly the 07:45-fire entries (heretic-farewell, the overnight quant ladder and persona-neuron spins, llama.cpp RDNA3.5 WMMA, the vLLM DeepSeek-V3 CPU-routing wave, SGLang Qwen4Exp HC, the TensorRT-LLM K3.1 tail wave, Razor Lake-S 12P) plus Nov 25–27 carryovers (Caveman 72 GB mining-rig build — source thread Nov 25; NariQ Qwen3.8-27B quants — Nov 23; AMD-specific llama.cpp fork — Nov 26; RDNA5 Linux 7.5 and Razor Lake-AX — Nov 27). Nov 28 items with no AI-silicon angle (Intel Moon Lake die-size leak, GTA VI PC-port GPU claims, Cyber Monday GPU/laptop deals) were excluded as out-of-scope.
- **Lane limitations:** r/LocalLLaMA was unavailable — the reddit-reading skill's anonymous Atom backend returned HTTP 404 on all three planned calls (doctor confirms no OAuth credentials), so the community lane was walked via HN Algolia rivers (keyword and exact-window numeric-filter sweeps) instead. VideoCardz's RSS endpoint failed via web_extract; the site homepage was read directly. Web search (DuckDuckGo backend) returned stale or empty results for most news queries and was not used as evidence.
- A thin Saturday is a valid Saturday: no padding with adjacent-day or unverified material.
