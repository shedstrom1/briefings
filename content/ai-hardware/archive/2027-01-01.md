# AI Hardware & Local Models Brief — January 1, 2027

Window: December 31, 2026 17:45 EST → January 1, 2027 07:45 EST (14-hour window; previous fire 17:45 → this fire 07:45).

- **Unsloth Studio launch tuning landed for small-card local inference**: NemoChonk-Nano-95B on 10–12 GB NVIDIA cards gained up to 2.8× decode and 3.7–4.2× prompt-read speed; Qwen4-35B-A3B on a 12 GB card in a 32 GB PC gained a 65,536-token Auto context (from 32,768), and Muse Glimmer gained longer context on 24 GB RTX 40 cards and ~1.2× decode on an RTX 5090.
- **Blackwell diffusion work merged in SGLang**: SM120 CuTe-DSL persistent BF16 GEMM/Linear+GELU paths for Wan models, and direct Hugging Face loading for MAGI-2 Base checkpoints and companion codecs.
- **Hardware gates widened**: vLLM admitted NVIDIA Thor (sm_110) into SM100-family builds and runtime gates; llama.cpp increased Vulkan matmul split-k on Intel Xe2; TensorRT-LLM added Mistral 5 Flash checkpoint plumbing.
- **New local packs**: ThaiLLM-30B fine-tune, Muse Glimmer 1.5 30B oQ2h trellis pack (13.30 GiB, Apple Silicon/oMLX only), and Z-Image Base GGUF conversion for stable-diffusion.cpp.

## AI hardware and silicon

### NVIDIA Thor (sm_110) admitted to vLLM SM100-family gates
**Event date:** January 1, 2027 (merged 03:11 EST / 08:11 UTC).

vLLM merged support admitting sm_110 (Thor) into SM100-family build and runtime gates, porting prior sm_110 admission onto current main. The change adds CUDA 13.0 arch keys for DeepGEMM/FlashMLA, fixes a non-portable cluster-16 gate in cooperative_topk.cu (sm_110 caps clusters below 16 CTAs), and adds sm_101a (Thor's pre-CUDA-13 name) to CUDA 12.9 builds. Live validation was reported on an NVIDIA DGX Thor with CUDA 13.2: health/model endpoints returned 200 and needle retrieval at 4K/16K succeeded.

**Why it matters:** Thor-class devices become first-class vLLM targets rather than requiring aliasing or falling back to generic paths, which matters for local/small-cluster Blackwell-adjacent hardware.

**Local inference:** DGX Thor / SM110-class NVIDIA hardware; requires FlashMLA sm110a runtime admission. No VRAM figure was stated in the PR.

Source: vLLM PR #76913, merged Jan 1, 2027 08:11 UTC — https://github.com/vllm-project/vllm/pull/76913

### llama.cpp: more Vulkan matmul split-k on Intel Xe2
**Event date:** January 1, 2027 (merged 07:27 EST / 12:27 UTC).

llama.cpp merged a Vulkan matmul split-k heuristic change for Intel devices with coopmat, scaling by subgroup count as flash attention already does. On an Arc Pro B70 (Xe2), Qwen4-35B-A3B Q4_K_M pp512 rose from 3,283 to 3,440 tok/s; Qwen3.8-27B Q4_K_M was within noise (1,139→1,143 tok/s). Individual MUL_MAT operations improved substantially on Xe2 in several bf16/q6_K shapes, while Arc A770 (Xe1) showed no measurable pp512 change.

**Why it matters:** Integrated/Intel discrete GPUs get better matmul occupancy for shapes with few output tiles, even when headline model throughput gains are modest.

**Local inference:** Intel Arc Pro B70 and Arc A770-class Vulkan hardware; Qwen4/Qwen3.8 Q4_K_M tested. No price stated.

Source: llama.cpp PR #36411, merged Jan 1, 2027 12:27 UTC — https://github.com/ggml-org/llama.cpp/pull/36411

## Model releases

### KordAI ThaiLLM-30B fine-tune
**Event date:** January 1, 2027 (repo created 07:34 EST / 12:34 UTC).

KordAI published a fine-tuned ThaiLLM-30B based on ThaiLLM/ThaiLLM-30B, described as a 31B-parameter BF16 qwen3_moe model trained with Unsloth and Hugging Face TRL. The card does not state benchmark scores or quantization tiers.

**Why it matters:** A new MoE fine-tune in the Qwen3-MoE family enters the local-model ecosystem, but the lack of evaluation/quant data limits immediate local adoption.

**Local inference:** BF16 safetensors, ~31B parameters — datacenter-class GPU memory for full BF16; quantization would be needed for 16–24 GB cards. No quant pack was linked on the fetched page.

Source: Hugging Face, created Jan 1, 2027 12:34 UTC — https://huggingface.co/KordAI/ThaiLLM-30B

## Community spins and quantizations

### Muse Glimmer 1.5 30B oQ2h trellis pack (Apple Silicon)
**Event date:** December 31, 2026 (repo created 20:59 EST / Jan 1, 2027 01:59 UTC).

pier0u published Muse-Glimmer-1.5-30B-oQ2h, a pure-trellis oQh level-2 quantization of Meta's Muse-Glimmer-1.5-30B. The pack is 13.30 GiB in 4 shards, measured at 2.838 bpw, with vision tower/adapter/projection kept in bfloat16. Author-reported decode at 16k low was 26.2 tok/s across three reps, with held-out KL 0.0379 and top-1 92.6%. It requires oMLX v0.8.10.dev2 or later and is Metal-only.

**Why it matters:** This is the family's lowest-quality vision-working rung and fastest measured decode in the family, making it a speed-first Apple Silicon option rather than a quality-first one.

**Local inference:** Apple Silicon only via oMLX; 13.30 GiB pack, Metal trellis kernels. No NVIDIA/CUDA support claimed.

Source: Hugging Face, created Jan 1, 2027 01:59 UTC — https://huggingface.co/pier0u/Muse-Glimmer-1.5-30B-oQ2h

### Z-Image Base GGUF for stable-diffusion.cpp
**Event date:** January 1, 2027 (repo created 07:38 EST / 12:38 UTC).

kascade published an unofficial GGUF conversion of Tongyi-MAI Z-Image Base (6.15B single-stream DiT). Diffusion weights are offered as Q8_0 (6.54 GB) and Q4_K (3.47 GB), with Qwen3-4B text encoder GGUFs at Q8_0 (4.27 GB) and Q4_K (2.26 GB), plus a 0.34 GB VAE. The card states that fp16-only devices need `--diffusion-fa --linear-scale 0.001953125 --attn-scale 0.001953125` to avoid white-image overflow; on Intel Arc B370 iGPU/Vulkan, Q8_0 ran 512×512 in about 113 s total.

**Why it matters:** A local image model gains a ggml/stable-diffusion.cpp path, including integrated-GPU use, provided the overflow-avoidance flags are used.

**Local inference:** stable-diffusion.cpp on Vulkan/CUDA/Metal/CPU; Q4_K diffusion + Q4_K encoder total about 5.73 GB before VAE. Intel Arc iGPU tested with 32 GB RAM.

Source: Hugging Face, created Jan 1, 2027 12:38 UTC — https://huggingface.co/kascade/z-image-base-gguf

## Inference software and benchmarks

### Unsloth Studio: NemoChonk on 10–12 GB NVIDIA cards
**Event date:** January 1, 2027 (merged 06:02 EST / 11:02 UTC).

Unsloth merged a launch change that replaces the MTP drafter with an expert cache on 10 GB and lower-free-memory 12 GB NVIDIA cards under Linux. On a 10 GB-class test (RTX 3090 held at 9,872 MiB free, 64 GB RAM PC), NemoChonk-Nano-95B UD-IQ2_XXS decode rose from 35.0/28.7 to 95.9/95.6 tok/s and prompt reads from 465/474 to 1,721 tok/s at 8K. The PR reports gains up to 2.8× decode and 3.7–4.2× prompt-read speed at the same context.

**Why it matters:** Small-card local inference was bottlenecked by experts falling back to CPU when the drafter took VRAM; this launch restores expert-cache residency without changing context or chats.

**Local inference:** 10–12 GB NVIDIA cards under Linux, ~52,000 MiB+ free RAM; UD-IQ2_XXS. Real RTX 3080 was not tested.

Source: Unsloth PR #29442, merged Jan 1, 2027 11:02 UTC — https://github.com/unslothai/unsloth/pull/29442

### Unsloth Studio: Qwen4 65,536-token context on 12 GB / 32 GB
**Event date:** January 1, 2027 (merged 06:04 EST / 11:04 UTC).

Unsloth merged a Linux launch change giving Qwen4-35B-A3B UD-Q4_K_XL a 65,536-token Auto context instead of 32,768 when 10,241–11,519 MiB of a 12 GB card are free in a 32 GB PC. On an RTX 3060 PCIe 3 x16 test, prompt reads were about 1.55–1.58× faster at 8K–31K; decode was 1.04–1.06× for short/8K/16K chats and 0.985× after a 31K prompt.

**Why it matters:** A practical context upgrade for desktop/shared-GPU 12 GB setups, with a small decode penalty at very long prompts.

**Local inference:** 12 GB NVIDIA card, 32 GB RAM PC, Linux, UD-Q4_K_XL, one chat. RTX 40/50 12 GB cards with this little free memory were not measured.

Source: Unsloth PR #29455, merged Jan 1, 2027 11:04 UTC — https://github.com/unslothai/unsloth/pull/29455

### Unsloth Studio: Muse Glimmer longer context on 24 GB RTX 40
**Event date:** January 1, 2027 (merged 06:00 EST / 11:00 UTC).

Unsloth merged a launch change raising Muse Glimmer 1.5 30B UD-Q4_K_XL context on RTX 4090/RTX 4500 Ada under Linux from 193,792 to 334,592 tokens at 23,400 MiB free, and from 231,936 to 378,624 at 24,000 MiB free. Measured decode and prompt reads were essentially unchanged (0.997–1.001× single-chat writing; 1.01× at 8K/32K reads), with first-word latency for pictures rising by about 0.1–0.2 s.

**Why it matters:** Long-context local use on 24 GB cards gets much more headroom without a measured speed cost, at a small vision-latency price.

**Local inference:** RTX 4090 / RTX 4500 Ada, Linux, UD-Q4_K_XL, ≥23,400 MiB free VRAM. Windows/WSL2 unchanged.

Source: Unsloth PR #29445, merged Jan 1, 2027 11:00 UTC — https://github.com/unslothai/unsloth/pull/29445

### Unsloth Studio: Muse Glimmer ~1.2× decode on RTX 5090 with DFlash tree
**Event date:** January 1, 2027 (merged 07:31 EST / 12:31 UTC).

Unsloth merged a Linux RTX 5090 launch change using a DFlash tree drafter (`LLAMA_SPEC_TREE_N=32`) and Q4U layout. On a real RTX 5090, Muse-Glimmer-1.5-30B UD-Q4_K_XL decode rose from 174.7 to 195.2 tok/s for a short temp-0 question and from 144.4 to 178.2 tok/s after 16K tokens; prompt reads were unchanged. KL divergence against no-drafter was reported as 0.00023 with the tree versus 0.00026 before.

**Why it matters:** Speculative decoding gains extend to the RTX 5090 launch path for Muse Glimmer without changing context, chats, or memory.

**Local inference:** Native Linux, one RTX 5090, UD-Q4_K_XL with Q4_K_M DFlash drafter. Other cards/Windows/WSL2 unchanged.

Source: Unsloth PR #29443, merged Jan 1, 2027 12:31 UTC — https://github.com/unslothai/unsloth/pull/29443

### Unsloth Studio: Qwen4 1.07× on whole-model RTX A6000
**Event date:** January 1, 2027 (merged 06:35 EST / 11:35 UTC).

Unsloth merged kernel switches for Qwen4-35B-A3B UD-Q4_K_XL fitting whole on a 48 GB RTX A6000. Decode rose from 140 to 150 tok/s for a short chat and from 135 to 146 tok/s after a 16K prompt; prompt reads were unchanged at 8K/32K/58K. Context, drafter, and all other settings stayed the same.

**Why it matters:** A small but measured decode gain for a whole-model 48 GB professional-card setup, without changing launch parameters.

**Local inference:** RTX A6000 (48 GB, PCIe 4.0 x16), Linux, UD-Q4_K_XL, 784,384-token context. A40 was not measured; RTX 6000 Ada unchanged.

Source: Unsloth PR #29453, merged Jan 1, 2027 11:35 UTC — https://github.com/unslothai/unsloth/pull/29453

### SGLang: SM120 CuTe-DSL BF16 GEMM/Linear+GELU for Wan
**Event date:** January 1, 2027 (merged 03:22 EST / 08:22 UTC).

SGLang merged hardware-gated SM120 (188 SM) CuTe-DSL persistent BF16 GEMM and fused Linear+GELU dispatch for WanTransformer3DModel, covering Wan2.1-T2V-1.3B, Wan2.2-5B, and Wan2.1/2.2-14B. On an RTX PRO 6000 Blackwell, end-to-end Wan2.1-T2V-1.3B generation improved by 2.62% at 832×480 49 frames and 1.67% at 81 frames; a fused QKV block test improved by 9.33% with cosine similarity 0.9999932 against a pure FP32 oracle.

**Why it matters:** Blackwell diffusion serving gets a narrower but verified GEMM path for Wan models, with automatic fallback for LoRA, quantized weights, TP>1, hooks, autograd, torch.compile, and unwarmed CUDA graphs.

**Local inference:** SM120 Blackwell, RTX PRO 6000 tested; BF16. No single-card VRAM figure was stated.

Source: SGLang PR #63734, merged Jan 1, 2027 08:22 UTC — https://github.com/sgl-project/sglang/pull/63734

### SGLang: MAGI-2 direct Hugging Face loading
**Event date:** January 1, 2027 (merged 06:44 EST / 11:44 UTC).

SGLang merged direct Hugging Face loading for MAGI-2 Base (`sand-ai/MAGI-2`, `RadixArk/MAGI-2-INT4`, `mesmertech/MAGI-2-NVFP4`), removing the need to hand-assemble a local directory with six manual downloads. It resolves companion components from explicit `--component-paths.*`, local directories, or official companion repos, and fixes `--component-paths.dense` handling.

**Why it matters:** MAGI-2 local serving becomes much less fragile to set up, especially for INT4/NVFP4 variants.

**Local inference:** GPU serving via SGLang; INT4/NVFP4 variants target lower-memory hardware, but no specific card/VRAM benchmark was stated in the PR.

Source: SGLang PR #63736, merged Jan 1, 2027 11:44 UTC — https://github.com/sgl-project/sglang/pull/63736

### TensorRT-LLM: Mistral 5 Flash checkpoint plumbing
**Event date:** December 31, 2026 (merged 20:38 EST / Jan 1, 2027 01:38 UTC).

TensorRT-LLM merged prerequisite plumbing for Mistral 5 Flash (`mistral_5_flash` / `mistralai/NemoChonk-Flash-422B-A24B-Preview`), including config registration, Mistral-native params.json loading, MXFP4 routed-expert quant handling, multimodal input dispatch, and reasoning/tool parsers. This is explicitly split ahead of a follow-up Modeling V2 implementation PR (#24972), so full model serving support is not yet complete in this merge.

**Why it matters:** A large MoE multimodal model gets the loader/config foundation needed for TensorRT-LLM serving, but users should not treat this merge alone as complete support.

**Local inference:** NVIDIA TensorRT-LLM serving; 422B-A24B model class requires datacenter/cluster GPU memory. No VRAM benchmark was stated.

Source: TensorRT-LLM PR #24966, merged Jan 1, 2027 01:38 UTC — https://github.com/NVIDIA/TensorRT-LLM/pull/24966

## Also noted

- **Unsloth PR #29465** (merged 06:24 EST / 11:24 UTC) fixed `load_in_fp8` for 16-bit DeepSeek-V4.1 and Hy-V4. Source: https://github.com/unslothai/unsloth/pull/29465
- **Unsloth PR #29444** (merged 05:44 EST / 10:44 UTC) restored loading/training for MoE models exported in block FP8 on Transformers 5. Source: https://github.com/unslothai/unsloth/pull/29444

## Coverage notes

- Verified items: 11 (9 main + 2 also-noted).
- Sources used: GitHub PR pages (Unsloth, SGLang, vLLM, TensorRT-LLM, llama.cpp) and Hugging Face model pages.
- Ledger dedupe: 1 explicit suppression — no re-listing of previously reported Dec 31 items (e.g. Agnes 3.1 Flash, Muse Glimmer EXL3, NemoChonk context work) even where related PRs appeared in the same search window.
- Dead ends / limitations: broad web searches returned mostly stale or generic results; HF lastModified screening was partial and some repos updated after the fire time were excluded. No Just missed the window footnotes this run.
- No hardware-price or vendor-announcement items were verified inside the window; the verified set is dominated by inference-engine merges and local model packs.
