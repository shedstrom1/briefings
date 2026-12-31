# AI News Briefing — December 31, 2026 (17:00 ET fire)

Window: 2026-12-31 12:23 ET → 2026-12-31 17:00 ET (previous fire → now).

## TL;DR
- llama.cpp shipped four pre-release builds (b13871–b13876) with SYCL, Vulkan, Jinja and multimodal fixes.
- vLLM merged 12 KV-offload / performance fixes, including Nemotron Shortcut prefill fusion and a spec-decode bug fix.
- SGLang merged 11 performance and diffusion fixes, including AMD gfx950 GEMM tuning and Blackwell SM103 kernels.
- Pydantic AI merged two dependency/harness hygiene fixes; no versioned release in window.

## Models and local inference

### **llama.cpp b13871–b13876: four in-window builds**
Event date: 2026-12-31 (published 17:36–18:47 UTC).

b13871 bound decoded image dimensions in the mtmd helper (#35120); b13874 fixed a Xe2 constant in the int8 cooperative-matmul Vulkan shader (#36405); b13875 added `le` test and comparison aliases to Jinja filters (#36435); b13876 stopped the SYCL DPAS flash-attention kernel at the end of each grouped K/V row list (#36074). All four are pre-release builds with signed GitHub attestations and full platform asset lists.

Why it matters: These are the incremental local-inference fixes that keep llama.cpp usable on Vulkan, SYCL and multimodal paths — the mtmd bound and Xe2 shader fix are correctness guards, not features. No new model or v1.3.1 release landed in this window (v1.3.0 published 14:33 UTC, before the window).

Local inference: Directly relevant — llama.cpp is the primary CPU/GPU local engine; the SYCL DPAS and Vulkan fixes affect Intel Arc / Xe2 and SYCL hosts, and mtmd bounds protect vision-model serving.

Source: Release b13876 — https://github.com/ggml-org/llama.cpp/releases/tag/b13876 (published 2026-12-31T18:47:34Z)
Source: Release b13875 — https://github.com/ggml-org/llama.cpp/releases/tag/b13875 (published 2026-12-31T18:26:55Z)
Source: Release b13874 — https://github.com/ggml-org/llama.cpp/releases/tag/b13874 (published 2026-12-31T18:10:31Z)
Source: Release b13871 — https://github.com/ggml-org/llama.cpp/releases/tag/b13871 (published 2026-12-31T17:36:03Z)

### **vLLM: 12 KV-offload / performance merges**
Event date: 2026-12-31 (closed 17:39–20:41 UTC).

The batch is dominated by KV-offload work: #79317 records transfer metrics in OffloadingStats, #79155 removes `is_landing` and claims demanded keys directly in `_claim_fetch`, #79134 fixes wrong output when a Mamba state is loaded past a hit, #79021 skips store-trigger evaluation until the next chunk boundary, and #57506 keeps CPU rows alive after store-handler shutdown. #77301 overlaps the one-sided all-to-all and fuses the GDP prefill convolution for Nemotron Shortcut, and #76906 clears padded input IDs before standalone draft decode.

Why it matters: KV-offload correctness (Mamba state, sliding-window boundary, promotion accounting) is the kind of bug that silently corrupts long-context serving; the batch is a stability pass, not a headline feature.

Source: PR #79317 — https://github.com/vllm-project/vllm/pull/79317 (closed 2026-12-31T19:12:30Z)
Source: PR #79155 — https://github.com/vllm-project/vllm/pull/79155 (closed 2026-12-31T19:08:35Z)
Source: PR #77301 — https://github.com/vllm-project/vllm/pull/77301 (closed 2026-12-31T18:06:17Z)
Source: PR #76906 — https://github.com/vllm-project/vllm/pull/76906 (closed 2026-12-31T20:41:28Z)

### **SGLang: 11 performance / diffusion merges**
Event date: 2026-12-31 (closed 17:27–21:32 UTC).

AMD gfx950 BF16 GEMM tuning landed for gpt-oss TP4 (#63671) and muse-spark TP2 (#63664); SM103 kernels reduced partial waves in fused NVFP4 SwiGLU GEMM (#61747) and pipelined small-batch BF16 GQA decode on Blackwell (#61058). Diffusion work includes non-expert LoRA support for MAGI-2 (#63132), Hopper SM90 strided LTX-2 QK-Norm+RoPE fix (#61618), and a DeepSeek-V4 TopKSplit path on non-cluster CUDA GPUs (#61060).

Why it matters: This is a hardware-tuning pass for AMD MI355X and NVIDIA Blackwell/SM103, plus diffusion-serving features — useful for local and cluster inference, with no new model release attached.

Local inference: gfx950 and SM103 tuning directly affects RTX 50-series / Blackwell and AMD Instinct hosts running SGLang.

Source: PR #63671 — https://github.com/sgl-project/sglang/pull/63671 (closed 2026-12-31T19:17:48Z)
Source: PR #61747 — https://github.com/sgl-project/sglang/pull/61747 (closed 2026-12-31T20:04:13Z)
Source: PR #61058 — https://github.com/sgl-project/sglang/pull/61058 (closed 2026-12-31T20:49:22Z)
Source: PR #63132 — https://github.com/sgl-project/sglang/pull/63132 (closed 2026-12-31T17:28:08Z)

## Agent tools

### Also noted
- **Pydantic AI merged two hygiene PRs** — #20920 raised locked `docutils`, `pyarrow` and `e2b` to clear Dependabot alerts; #20776 excluded `smolmachines` 1.46.0 from the harness `smol` extra. No versioned release in window.
Source: PR #20920 — https://github.com/pydantic/pydantic-ai/pull/20920 (closed 2026-12-31T19:58:36Z)

## AI security and governance

No verified in-window items. The Guardian's Dec 31 piece on Google's Gemini-for-kids consent rollout re-covers the Dec 16 FTC $1B COPPA settlement already footnoted as `missed:ftc-google-1b-coppa` — suppressed as a repeat.

## Coverage notes
- Verified count: 3 lead items (llama.cpp build batch, vLLM merge batch, SGLang merge batch) + 1 also-noted item.
- Ledger dedupe: 1 candidate suppressed as already reported (Guardian FTC/Google re-coverage).
- Dead ends: Grok 5 / Artificial Analysis page states only "Released December 2026" with no in-window date — excluded after two retrieval attempts. Three merges closed 17:18–17:22 UTC (vLLM #78273, #79286; SGLang #55543) fell before the 12:23 ET window start and were excluded from counts.
- Window was anchored once from now_et.py at 2026-12-31 17:00 EST; start taken from the previous completed fire heading (12:23).
