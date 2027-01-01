# AI Hardware & Local Models Brief — 2027-01-01 12:45 EST

Window: 2027-01-01 07:45 → 2027-01-01 12:45 EST (previous fire → now). New-items-only; previously reported events are suppressed via the ledger.

- **llama.cpp MoE prefill kernel** landed for Q4_K/Q5_K experts, with measured gains up to +25.6% on RTX 3090 and +8.4% on DGX Spark.
- **vLLM ROCm int4 W4A16 fast path** cut GLM-4.7-Flash TTFT to ~148–150 ms on Radeon AI PRO R9700.
- **SGLang MAGI-2** gained NVLink EP2/EP4/EP8 direct exchange plus Blackwell refiner fast paths, with several kernel speedups above 5×.
- **Unsloth** improved 12 GB local inference for Inkling 2 Mini and Qwen4-35B-A3B on RTX 40/50 and RTX 30 cards.
- **New local quants**: River-1 EXLR8, Agnes 3.1 Pro NVFP4, Nemotron decision LoRA, Burg-Mantis GGUF, and Qwen3.5-2B EXL3 tiers.

## AI hardware and silicon

No new primary hardware announcement was verified in this window. The hardware-relevant news below is inference performance on existing GPUs: RTX 3090/4090/5090, DGX Spark GB10, Radeon AI PRO R9700, and 12 GB RTX 30/40/50 cards.

## Inference software and benchmarks

### **llama.cpp CUDA MoE MMQ kernel for Q4_K/Q5_K experts**
Event date: 2027-01-01 11:05 ET (merged 16:05:27Z).
A new CUDA `MUL_MAT_ID` kernel loads expert weights directly into registers, overlaps next-K loads with current MMAs, and fuses gate/up with GLU. On Qwen3.6-35B-A3B Q4_K_S, prompt throughput rose from 3,485 to 4,377 tok/s at ubatch 256 on RTX 3090 (+25.6%) and from 17,546 to 18,584 tok/s at ubatch 4096 on RTX 5090 (+5.9%); on DGX Spark, Qwen4-35B-A3B Q4_K_M rose from 2,804 to 3,042 tok/s at ubatch 2048 (+8.5%). Perplexity stayed within noise (6.894 → 6.897).
Why it matters: MoE prefill is often weight-load bound; this kernel targets exactly that bottleneck without changing GGUF layout.
Local inference: discrete Ampere/Blackwell and DGX Spark; Q4_K/Q5_K experts, ≥512 values/row; tested on RTX 3090/4090/5090 and DGX Spark.
Source: GitHub ggml-org/llama.cpp PR #36297 — merged 2027-01-01T16:05:27Z — https://github.com/ggml-org/llama.cpp/pull/36297

### **vLLM ROCm int4 W4A16 group-aligned fast path**
Event date: 2027-01-01 09:46 ET (merged 14:46:18Z).
vLLM added a group-aligned int4 W4A16 path in `fused_moe_kernel_gptq_awq` for ROCm gfx12x/gfx1100. On Radeon AI PRO R9700 (gfx1201), kernel time fell from 1,439 µs to 637 µs at M=32 (2.26×) and from 4,655 µs to 2,604 µs at M=2048 (1.80×). Serving QuantTrio/GLM-4.7-Flash-AWQ cut median TTFT from 204–211 ms to 148–150 ms and raised concurrency-32 output from 240–249 to 331–348 tok/s.
Why it matters: int4 MoE serving on AMD ROCm was paying repeated per-element dequantization; factoring scale/zero-point out of the K-loop is a real local-inference gain.
Local inference: Radeon AI PRO R9700 32GB and Radeon PRO W7900 class; GLM-4.7-Flash AWQ.
Source: GitHub vllm-project/vllm PR #74496 — merged 2027-01-01T14:46:18Z — https://github.com/vllm-project/vllm/pull/74496

### **SGLang MAGI-2 NVLink direct expert exchange and Blackwell refiner paths**
Event date: 2027-01-01 11:16 ET (merged 16:16:33Z).
Four MAGI-2 optimizations landed: NVLink direct EP2/EP4/EP8 exchange generalized from SM90-only, per-stream MoE workspace reuse, asymmetric Cache-DiT split-KV, and Blackwell refiner/TurboVAE fast paths. On 4×GB300, NVLink EP4 gather+scatter+MLP fell from 5.018 ms to 2.512 ms (2.00×); FA4 asymmetric split-KV fell from 0.945 ms to 0.175 ms (5.40×); refiner `qk_norm_rope` fell from 2.259 ms to 0.138 ms (16.37×). End-to-end 10s fp8 Cache-DiT latency fell from 132.66s to 130.86s, and 5s speech from 43.46s to 40.65s.
Why it matters: MAGI-2 is a large diffusion/video model; direct NVLink expert exchange plus Blackwell JIT unlocks change multi-GPU diffusion serving.
Local inference: 4×GB300 / Hopper and Blackwell SM90/SM100/SM103/SM120; multi-GPU, not single-card.
Source: GitHub sgl-project/sglang PR #63622 — merged 2027-01-01T16:16:33Z — https://github.com/sgl-project/sglang/pull/63622

### **SGLang MAGI-2 paged FA4 refiner attention on B300**
Event date: 2027-01-01 11:42 ET (merged 16:42:24Z).
The Preview refiner now uses paged FA4 for BF16 inference on SM103 with 16-token pages. In a 4×B300 1080p test, refiner attention fell from 67.71 ms/call (FlexAttention) to 21.09 ms/call; pipeline time fell from 52.82s to 39.73s, with 55.47 dB PSNR vs FlexAttention on the test clip.
Why it matters: diffusion attention was a bottleneck; paged FA4 is a drop-in refiner path with no new flag.
Local inference: 4×B300 (SM103) diffusion serving; not a single-GPU local model.
Source: GitHub sgl-project/sglang PR #63853 — merged 2027-01-01T16:42:24Z — https://github.com/sgl-project/sglang/pull/63853

### **Unsloth Inkling 2 Mini expert-cache launch on 12 GB RTX 40/50**
Event date: 2027-01-01 12:41 ET (merged 17:41:13Z).
Studio now reserves context memory at start and lends unused space to the expert cache, raising on-card experts from 6.0 GB to 8.1–8.3 GB. On RTX 5070, Inkling 2 Mini UD-Q3_K_XL writing rose 1.09–1.19× and prompt reading 1.11–1.20×; on RTX 4070 (PCIe 3), writing rose 1.13–1.19× and prompts 1.14–1.20×. Context stayed ~155,000 tokens.
Why it matters: 12 GB cards are the common local-inference tier; more expert cache directly raises decode/prefill without disk offload.
Local inference: 12 GB RTX 4070/5070 class, native Linux, UD-Q3_K_XL, PCIe 3 x16 or PCIe 4 x8.
Source: GitHub unslothai/unsloth PR #29561 — merged 2027-01-01T17:41:13Z — https://github.com/unslothai/unsloth/pull/29561

### **Unsloth Qwen4-35B-A3B fix for 12 GB RTX 30 PCIe 3.0**
Event date: 2027-01-01 12:20 ET (merged 17:20:39Z).
Studio stopped CPU-computing missing experts when the model file is mapped on 12 GB RTX 30 cards behind PCIe 3.0/4.0 x8. On RTX 3080 Ti 250W, Qwen4-35B-A3B UD-Q4_K_XL prompt throughput rose from 1,315 tok/s (8K) to 2,078 tok/s (1.58×) and from 1,390 tok/s (64K) to 2,402 tok/s (1.73×); writing rose from 79.8 to 97.7 tok/s for short texts.
Why it matters: this removes a slow mapped-file/CPU-miss combination introduced in v0.1.945-beta.
Local inference: RTX 3060/3080/3080 Ti/A2000 12 GB, 27 GiB+ free RAM, native Linux.
Source: GitHub unslothai/unsloth PR #29559 — merged 2027-01-01T17:20:39Z — https://github.com/unslothai/unsloth/pull/29559

## Model releases

### **River-1 EXLR8-Discovery**
Event date: 2027-01-01 10:32 ET (created 15:32:43Z).
A new quantized MoE package for River-1 Base with EXLR8 format, adapter bank, and research tags (arXiv 2611.26157). The repo ships 254 landing shards plus per-layer expert banks and a `river_reader` package; storage used is ~126.6 GB.
Why it matters: EXLR8 is a distinct expert-bank layout, not a plain GGUF; it may matter for large MoE local serving if the reader path is supported.
Local inference: large multi-GPU / host-RAM class (126.6 GB used storage); not a 16 GB single-card model.
Source: Hugging Face jeweled/River-1-EXLR8-Discovery — created 2027-01-01T15:32:43Z — https://huggingface.co/jeweled/River-1-EXLR8-Discovery

### **Agnes 3.1 Pro NVFP4 (update on previously reported Agnes 3.1 Pro)**
Event date: 2027-01-01 11:01 ET (created 16:01:19Z).
A new NVFP4 quantized package for Agnes-3.1-Pro (Qwen4Exp MoE, vision, SGLang/DGX Spark/Blackwell tags). Storage used is ~87.4 GB across 139 safetensors shards.
Why it matters: NVFP4 is the Blackwell-friendly quant tier for a large Qwen4Exp model; this is a new quant, not the base release reported Dec 31.
Local inference: Blackwell/DGX Spark multi-GPU class; ~87.4 GB storage, not a 16 GB card.
Source: Hugging Face sojufx/Agnes-3.1-Pro-NVFP4 — created 2027-01-01T16:01:19Z — https://huggingface.co/sojufx/Agnes-3.1-Pro-NVFP4

## Community spins and quantizations

### **Nemotron 3.5 Decision 8B PayDispute LoRA**
Event date: 2027-01-01 11:31 ET (created 16:31:51Z).
A QLoRA fine-tune of NVIDIA Nemotron 3.5 Decision 8B BF16 for payment/chargeback decisions, with PayDispute-Decision-1.0 dataset and structured-output tags. The adapter is ~358 MB.
Why it matters: decision-model LoRAs are cheap to test locally; this one targets fintech dispute classification.
Local inference: 8B base + ~358 MB adapter; fits 16 GB VRAM class with Q4/Q5 base.
Source: Hugging Face quartzap1/Nemotron-3.5-Decision-8B-PayDispute-LoRA — created 2027-01-01T16:31:51Z — https://huggingface.co/quartzap1/Nemotron-3.5-Decision-8B-PayDispute-LoRA

### **Burg-Mantis 4B GGUF**
Event date: 2027-01-01 12:24 ET (created 17:24:47Z).
A new GGUF of Burg-Mantis 4B Omni VLM (Mirage-based), Q4_K_M file 2.28 GB, 8,192 context, MIT license, with vision encoder and Ollama Modelfile.
Why it matters: small VLM GGUFs are easy local tests; 2.28 GB fits most consumer GPUs.
Local inference: 4B Q4_K_M, ~2.3 GB file; fits 8–16 GB VRAM.
Source: Hugging Face ObscuroStudio/Burg-Mantis-4B-GGUF — created 2027-01-01T17:24:47Z — https://huggingface.co/ObscuroStudio/Burg-Mantis-4B-GGUF

### **Qwen3.5-2B Uncensored EXL3 tiers (8.0/7.0/6.0/5.0 bpw)**
Event date: 2027-01-01 11:54 ET (8.0bpw created 16:54:27Z; 7.0/6.0/5.0bpw created 16:49–16:52Z).
Xylolabs published a 4-tier EXL3 ladder of Qwen3.5-2B (Apache-2.0 base, gated uncensored). The 8.0bpw package has ~3.35 GB used storage and includes accuracy-by-size and KL plots.
Why it matters: EXL3 tiers let users trade bits for speed on small models; the 5–8 bpw range is useful for 8–16 GB cards.
Local inference: EXL3/ExLlamaV3, 2B model; fits 8 GB VRAM class at lower bpw.
Source: Hugging Face Xylolabs/Qwen3.5-2B-Uncensored-EXL3-8.0bpw — created 2027-01-01T16:54:27Z — https://huggingface.co/Xylolabs/Qwen3.5-2B-Uncensored-EXL3-8.0bpw

## Also noted

- **llama.cpp HIP/CUDA get_rows one-thread-per-value** — merged 2027-01-01T16:13:21Z for rows up to 32 values; minor kernel change. Source: https://github.com/ggml-org/llama.cpp/pull/36253

## Coverage notes

- Verified: 12 report units (11 main + 1 also-noted).
- Ledger dedupe: 1 explicit suppression (Agnes 3.1 Pro base was already reported Dec 31; only the new NVFP4 quant is listed as an update). Other Unsloth PRs from the 07:45 fire were not re-listed.
- HF catalog sweep was partial (lastModified pagination, expand timestamps); many minor repos were screened but not all were read in full.
- No new primary hardware/silicon announcement was verified in-window; hardware coverage is inference performance on existing GPUs.
- No missed-window footnotes this run.
