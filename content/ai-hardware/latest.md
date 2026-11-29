# AI Hardware & Local Models Brief — Nov 29, 2026 (Evening)

**Window:** 2026-11-29 12:56 → 17:45 EST (the delayed midday fire → evening fire, 5 hours). New items only; the reported-ledger dedupe gate was applied.

**TL;DR**
- A quiet Cyber Monday afternoon: no new silicon, no new base-weight releases, and no major new community quants inside the window — the mainstream hardware outlets ran nothing but deal posts.
- The real movement was in the inference stacks: SGLang fused the diffusion UMT5 text-encoder bias lookup, cutting text-encode time ~21% on one RTX PRO 6000 with byte-identical video output.
- llama.cpp landed three local-relevant fixes in one window — a loud warning for per-channel FP8 weights silently dequantized at convert time, a Qwen3-Omni deepstack fix that finally allows combined audio+video, and a ROCm VMM hang fix for R9700-class cards.
- TensorRT-LLM patched a Blackwell/Rubin SM107 split-K GEMM synchronization race in GLM-5.2 that could hand back TMEM before the epilogue read its accumulator.
- The mradermacher imatrix ladder continued with six small-model GGUF tiers; the more interesting NVFP4/abliterated uploads all landed after the 17:45 wall and were excluded.

## Inference software and benchmarks

**SGLang fuses UMT5 relative-bias lookup and masking for diffusion (RTX PRO 6000)**
Event date: 2026-11-29 (merged 14:14 ET; commit f101650).
SGLang PR #53917 computes the 2L−1 relative-position bucket indices once per UMT5 forward instead of rebuilding a padded attention bias for each of 24 layers, then uses one Triton launch per layer to look up the learned weights and write the masked bias straight into the layout attention consumes. On one RTX PRO 6000 Blackwell (SM120), Wan2.1-T2V-1.3B at 512×320/17 frames/12 steps: mean HTTP latency fell 1003.82→996.09 ms (~0.78%), text-encode time 34.49→27.22 ms (~21%), with byte-identical MP4 output across all eight measured videos. The 24-layer bias materialization kernel alone dropped from 3.251 ms to a 0.914 ms fused pass. The optimization is scoped to the unsharded, unquantized CUDA BF16 path; sharded encoder attention takes the fallback.
**Why it matters:** UMT5 is the text encoder behind Wan2.1/2.2 local video generation; this is a measured, hardware-specific speedup that survives byte-identical output checks — a genuine win for single-GPU video workflows rather than a synthetic microbenchmark.
**Local inference:** Targets one RTX PRO 6000 Blackwell Server Edition (96GB class, SM120); peak reserved memory ~16.4 GB in the tested config. Token-constrained encoder work, not a VRAM-footprint change.
Source: SGLang PR #53917, "Fuse UMT5 relative bias lookup and masking" — merged 2026-11-29 19:14:56 UTC — https://github.com/sgl-project/sglang/pull/53917

**llama.cpp now warns when FP8 weights are silently dequantized at convert time**
Event date: 2026-11-29 (merged 13:36 ET; commit 6c83d2e).
llama.cpp PR #33312 adds one warning per conversion when `--outtype auto` drops per-channel FP8 scales because the model class has no scale transform for them — reporting the count, the converter class, and the first affected weight (e.g. `model.layers.0.self_attn.q_proj.weight`). Previously this fallback was silent, so the unexpectedly larger GGUF was a surprise; 38 conversion tests pass and the updated test now fails without the change. The fallback behavior itself is unchanged, and unfused experts with per-channel scales get the same warning.
**Why it matters:** FP8→GGUF conversion quietly inflating file size is a common source of "why won't this fit on my card?" confusion; surfacing it makes VRAM sizing predictable for 8-bit local models.
**Local inference:** Affects anyone converting FP8 checkpoints to GGUF for 16–24 GB consumer cards or Apple Silicon; no runtime speed change — visibility into the on-disk footprint.
Source: llama.cpp PR #33312, "warn when per-channel FP8 weights are dequantized" — merged 2026-11-29 18:36:44 UTC — https://github.com/ggml-org/llama.cpp/pull/33312

**llama.cpp fixes Qwen3-Omni deepstack so a single model can use audio and video together**
Event date: 2026-11-29 (merged 13:54 ET; commit f6d944f).
PR #33041 aligns the Qwen3-Omni thinker and mmproj on the vision deepstack path: a mmproj with `v.deepstack.*` needs a thinker with `n_deepstack_layers = 3`, and zero-padding the audio rows makes them neutral to the thinker's deepstack `ggml_add`. It also relaxes the load-time embedding check to `n_embd_v == n_embd_a * (1 + n_deepstack_layers)`. Qwen2.5-Omni and LFM3 combos are unaffected. Caveat: thinker GGUFs converted before this change carry `num_deepstack_layers = 0` and must be reconverted or they will fail with a text-model/mmproj mismatch.
**Why it matters:** It removes a converter-level mismatch that blocked combined audio+video handling in llama.cpp's multimodal path, and comes with an in-tree automated diff review that confirmed the zero-padding approach is semantically correct.
**Local inference:** Qwen3-Omni via llama.cpp `mtmd` on ggml backends (CUDA/Metal/Vulkan); reconversion required for existing thinker GGUFs.
Source: llama.cpp PR #33041, "mtmd: fix qwen3omni deepstack allow audio and video" — merged 2026-11-29 18:54:32 UTC — https://github.com/ggml-org/llama.cpp/pull/33041

**llama.cpp kills a ROCm VMM hang on R9700-class GPUs**
Event date: 2026-11-29 (merged 13:19 ET; commit 84250b8).
PR #33227 fixes a `CU_CHECK` macro in `vendors/hip.h` that declared a local variable `err`; when `ggml_cuda_pool_vmm::alloc` called `CU_CHECK(err)`, the shadowing produced undefined behavior that LLVM optimized into an infinite loop. Reproduced on Gentoo with LLVM 23.1.6 + ROCm 10.2 on a gfx1201 (Radeon AI PRO R9700) with VMM enabled — the report is that `test-backend-ops -o ADD` hangs without the patch and passes 180/180 with it. The macro variable is renamed to `err_` to match the CUDA version; this also clears a clang `-Wuninitialized` warning.
**Why it matters:** A hard hang at model load on AMD's 32 GB R9700 — a card featured repeatedly in this brief — had a one-variable root cause and a clean fix.
**Local inference:** AMD gfx1201 / Radeon AI PRO R9700 32 GB with ROCm 10.2 and VMM on; consumer RDNA3/4 HIP builds with LLVM 23 benefit too.
Source: llama.cpp PR #33227, "hip: fix CU_CHECK macro shadowing causing infinite loop with VMM" — merged 2026-11-29 18:19:13 UTC — https://github.com/ggml-org/llama.cpp/pull/33227

**TensorRT-LLM patches an SM107 split-K GEMM race in GLM-5.2**
Event date: 2026-11-29 (merged 16:13 ET; commit 8e4da0c).
TRT-LLM PR #21845 fixes two ordering gaps in the GLM-5.2 low-latency NVFP4 split-K GEMMs for sm_107: the MMA warp could issue `tcgen05.dealloc` before epilogue warps finished loading the accumulator, and cluster-scope-released mailbox/amax barriers were being acquired at CTA scope. The fix adds a phase-0 wait before the MMA warp's release arrival and a relaxed cluster-scope poll plus acquire fence before peer reads — the same corrections FlashInfer applied upstream (flashinfer-ai#7443). Arithmetic and public APIs are unchanged. Caveat from the PR's own QA: all nine launcher variants compile for sm_107a, but no sm_107 device was available, so no runtime behavioral test result exists.
**Why it matters:** Correctness fix on Blackwell/Rubin-class hardware for a low-latency path — but unvalidated on real silicon, so treat as "merged, awaiting hardware confirmation."
**Local inference:** Data-center SM107 (Vera Rubin / GB300-class) NVFP4 serving, not consumer GPUs; no VRAM-class change.
Source: NVIDIA TensorRT-LLM PR #21845, "Fix TMEM release ordering and cluster-scope mailbox waits in GLM-5.2 SM107 low-M split-K GEMMs" — merged 2026-11-29 21:13:38 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/21845

## Community spins and quantizations

**mradermacher imatrix (i1) ladder — six small-model GGUF tiers**
Event date: 2026-11-29 (18:18–22:11 ET).
Six i1/imatrix GGUF uploads landed in-window, all sub-2B-class: Qwen3.5-0.8B-Uncensored-Peymandc-V2 (22:11 UTC), S5-nano-heretic (21:36, an imatrix tier of the already-reported abliterated Maritaca hybrid-attention VLM), OCC-RAG-2B (20:48, grounded-QA/structured-output), alder-1.6b and alder-1.6b-base (20:01/18:18, a from-scratch Qwen3 reasoning/tool-calling SLM from UDGALabs), and LetsVoice-Privacy-1.7B (19:11, on-device PII/voice masking). No quality numbers or new base weights accompanied them.
**Why it matters:** Steady cadence of edge-class imatrix quants — the 0.8–2B tiers are the ones that fit phones and 4 GB-class devices — but nothing here is a headlining release.
**Local inference:** 0.8–2B models, typically well under 2 GB at low-bit GGUF; targets phones, Raspberry Pi 5, and sub-8 GB GPUs.
Source: mradermacher HF model index (createdAt 18:18–22:11 UTC) — e.g. https://huggingface.co/mradermacher/Qwen3.5-0.8B-Uncensored-Peymandc-V2-i1-GGUF and https://huggingface.co/mradermacher/S5-nano-heretic-i1-GGUF

**Also noted (minor in-window merges):** llama.cpp vendored cpp-httplib 0.69.0 (18:18 UTC, PR #33310); SGLang isolated muse-spark vision encoding from language sequence parallelism (16:08 UTC, #53890) plus three CI-only fixes; Ollama's MLX runner now keeps a chat's restore points unless memory is short (13:03 UTC, #20012); ComfyUI updated its recommended Python versions (16:31 UTC, #18052).

## Model releases

No new base-weight model releases were first disclosed inside this window. The llm-releases/local-LLMs tracker's newest dated entries (Sage-Med-Preview, GigaChat 4 37B-A4B, Mellum2.1 Instruct — all Nov 27) and the trending HF list (Inkling-2-Mini, Ternary-Bonsai-2.5, ERNIE-5.5-Flash-Preview) are all prior-fire items already in the ledger.

## AI hardware and silicon

No new AI silicon, driver branch, or price/availability event was verified in-window. VideoCardz, TechPowerUp, ServeTheHome, Tom's Hardware, The Register, and Techmeme's Nov 29 rivers carried Cyber Monday deal posts and general industry items (Blackwell smuggling analysis, neocloud chip-allocation reporting) with no in-window hardware first-disclosure in scope.

## Coverage notes

- **Verified in-window items: 5 lead + 1 grouped quant ladder + 1 minor-merge roundup (10 report units total).** Counting unit: distinct underlying events/commits with an in-window timestamp and a fetched source.
- **Dedupe:** 0 items re-listed from the ledger; candidates suppressed as already-reported/out-of-window included the $974M Nvidia-chip-smuggling analysis (cases date to 2025–Oct 1 2026, so the event predates the window despite a Nov 29 publish — out of scope and a re-coverage), the Nov 27 llm-releases base models, and the post-22:45Z Tenet/Raon-1-mini/NVFP4 quant uploads.
- **Dead/empty lanes:** r/LocalLLaMA (anonymous Atom 404 + 429 rate limit — dead this run); vLLM (zero commits and zero merged PRs in-window); Hugging Face trending API worked; HF newest-model stream worked; GitHub commit + merged-PR rivers worked for llama.cpp, SGLang, TensorRT-LLM, Ollama, ComfyUI.
- No "Just missed the window" footnote added this run (the once-ever footnotes were already spent on earlier candidates).
- A thin Sunday is a valid day: the report is deliberately short because the window genuinely was.
