# AI Hardware & Local Models Brief — December 24 Evening

**Window:** 2026-12-24 12:46 EST → 2026-12-24 17:46 EST (previous completed fire → helper now; new items only)

**TL;DR**
- Apple's 24GB iMac M6 runs Qwen4 and Glimmer 1.5 with Splash and SSD expert streaming; 3-bit MoE works on Metal, while 4-bit still hits memory pressure.
- NOCA 1.2 E2B brings a small computer-use model and day-one GGUF to 4–8GB GPUs, with improved safety/loop metrics but mixed task results.
- FEVM's FNPH1 reaches retail from $1,599 with Panther Lake, Arc B390 and OCuLink for external-GPU inference.
- Unsloth lands Radeon INT8 LoRA, native GGUF LoRA and Wan 2.2 5B memory reductions; llama.cpp and vLLM also merge OpenCL and multimodal changes.

## AI hardware and silicon

**FEVM FNPH1 reaches retail from $1,599 with Panther Lake and OCuLink** — 2026-12-24 13:48 EST
FEVM's FNPH1 is now listed by MinixPC from $1,599 for the 32GB model without an SSD, $1,699 with 1TB and $1,799 with 2TB; the 64GB version starts at $2,099 and reaches $2,699 with 4TB. It uses a Core Ultra X7 358H with 12 Xe3 graphics cores, 32/64GB soldered LPDDR5X-8533/9600, a 19.5mm chassis and OCuLink, 10GbE/2.5GbE and Wi-Fi 7. This is a new retail availability/pricing event, not the system's earlier November disclosure.
**Why it matters:** A thin Panther Lake box with OCuLink gives local-AI buyers an integrated-graphics option and a direct path to an external GPU; the 64GB/2TB configuration is $200 below the comparable Khadas Mind Pro listed by VideoCardz.
**Local inference:** Integrated Arc B390 graphics, 32/64GB unified memory, or OCuLink for an external GPU; from $1,599.
Source: VideoCardz, 2026-12-24 18:48 GMT (13:48 EST), https://videocardz.com/newz/fevms-2cm-thick-panther-lake-mini-pc-launches-at-1599-with-32gb-memory
Source: SFFGeek, 2026-11-15 06:46 (earlier hardware coverage), https://sffgeek.com/2026/11/15/fevm-fnph1-panther-lake-mini-pc/

**Apple iMac M6 24GB runs Qwen4 and Glimmer 1.5 with Splash and SSD expert streaming** — 2026-12-24 13:00:12 EST
ServeTheHome tested a 12-core CPU/12-core GPU iMac with 24GB unified memory. Qwen4-35B-A3B 3-bit ran on Metal; 4-bit could not run entirely on Metal and used the CPU for experts in the first eight layers, with variable speed. Splash 1.9.0 with DFlash2 streamed routed experts and the n-gram table from SSD and was much faster, especially with 4-bit; Glimmer 1.5 30B also showed shorter 8K prefill waits and strong decode with Splash.
**Why it matters:** This is a new hardware benchmark, not a new model release. It shows that 24GB Apple Silicon can run newer local models with SSD expert streaming, but MoE memory pressure remains a constraint.
**Local inference:** 24GB unified M6 iMac; Qwen4-35B-A3B 3/4-bit and Muse Glimmer 1.5 30B with llama.cpp b13007, Splash 1.9.0/DFlash2 and oMLX.
Source: ServeTheHome, 2026-12-24 18:00:12 UTC (13:00:12 EST), https://www.servethehome.com/running-qwen4-35b-a3b-and-meta-glimmer-1-5-on-the-apple-imac-m6-24gb/
Source: ServeTheHome WP API timestamp, https://www.servethehome.com/wp-json/wp/v2/posts?search=Qwen4

## Model releases

**NOCA 1.2 E2B adds a small computer-use model and day-one GGUF** — 2026-12-24 15:45:57–15:46:25 EST
The full weights and GGUF appeared within 28 seconds of each other. NOCA 1.2 E2B is an about-5B-parameter image-text model built on NOCA 1.0/Gemma 4 E2B, licensed CC BY-NC 4.0. The recommended UD-Q4_K_XL is 3.10GB plus a 986MB vision projector and targets 4–8GB GPUs; it is the first NOCA E2B release to pass the ≤5% false-refusal target on both core desktop (4.17%) and hard tests (3.23%), with loop-tracking failures down 89.7% versus NOCA 1.0. Results are mixed: hard-test completion rose from 23.9% to 34.6%, but core desktop/browser completion fell from 61.0% to 45.1%.
**Why it matters:** This is a small local GUI-agent option with better safety and loop metrics, but not a uniform task-quality improvement. The optional SoloSpec sidecar measured 0.70–0.89×, so stock n-gram suffix lookup is the safer default.
**Local inference:** 3.10GB UD-Q4_K_XL plus 0.986GB mmproj on 4–8GB GPUs or laptops; full BF16 weights are also available.
Source: balllvin/NOCA-1.2-E2B, createdAt 2026-12-24T20:46:25Z, https://huggingface.co/balllvin/NOCA-1.2-E2B
Source: balllvin/NOCA-1.2-E2B-GGUF, createdAt 2026-12-24T20:45:57Z, https://huggingface.co/balllvin/NOCA-1.2-E2B-GGUF
Source: HF API, https://huggingface.co/api/models/balllvin/NOCA-1.2-E2B and https://huggingface.co/api/models/balllvin/NOCA-1.2-E2B-GGUF

## Community spins and quantizations

**Uni-Merge DomainMix 16in1 gets a Q6_K GGUF for local inference** — 2026-12-24 16:48:19 EST
The Q6_K GGUF conversion appeared in-window; the original about-5B-parameter checkpoint was created on 2026-12-22 at 20:45:17 EST, so this is a community quant artifact, not a new base release. Uni-Merge combines 16 open specialists through CADS-Flow with zero retraining or inference overhead; its card reports MATH-500 50.4→79.0, MMLU 57.0→83.0, GSM8K 75.4→94.0 and MMMU 40.4→56.3. The license is `other` because upstream terms, including OCRia-1 restrictions, are inherited.
**Why it matters:** This is a training-free way to combine general and vertical specialists into one local model, but license inheritance and vision packaging need review.
**Local inference:** Q6_K GGUF is about 3.56GB with 262K context, suitable for small-GPU/CPU class inference; the conversion card does not list a separate vision projector, so multimodal use is unverified.
Source: inclusionAI/Uni-Merge-Qwen3.5-4B-DomainMix-16in1, createdAt 2026-12-23T01:45:17Z (2026-12-22 20:45:17 EST), https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-4B-DomainMix-16in1
Source: rpatel622 Q6_K GGUF, createdAt 2026-12-24T21:48:19Z, https://huggingface.co/rpatel622/Uni-Merge-Qwen3.5-4B-DomainMix-16in1-Q6_K-GGUF
Source: HF API, https://huggingface.co/api/models/rpatel622/Uni-Merge-Qwen3.5-4B-DomainMix-16in1-Q6_K-GGUF

## Inference software and benchmarks

**Unsloth keeps Radeon INT8 image models on LoRA loads** — merged 2026-12-24 14:13:07 EST (#25985)
Selecting a LoRA no longer forces Auto to drop the ready-made INT8 file on Radeon cards. On an RX 9060 XT 16GB, FLUX.3 Klein later pictures with LoRA dropped from 25.6s to 12.5s; on Ryzen AI Max gfx1151, Qwen-Image-2.1 load with LoRA fell from 88–97s to 9–12s on Windows and from 15s to 4–5s on Linux, with only the LoRA downloaded instead of 14.2GB.
**Why it matters:** This avoids 16-bit fallback, repeated INT8 builds and large downloads on 16GB RDNA and Strix Halo systems; Z-Image remains an exception.
**Local inference:** RX 9060 XT/9070/9070 XT 16GB and Ryzen AI Max gfx1151; Linux and Windows with the Auto planner.
Source: Unsloth PR #25985, merged 2026-12-24T19:13:07Z, https://github.com/unslothai/unsloth/pull/25985

**Unsloth enables LoRAs on Qwen-Image and Krea 2 GGUFs without a GPU** — merged 2026-12-24 14:15:07 EST (#25988)
Native sd.cpp now accepts LoRAs for Qwen-Image, Qwen-Image-Edit and Krea 2 GGUFs, including 4-step Lightning adapters that were previously refused. On a 4-core/31GB CPU, Qwen-Image 2512 Q4_K_M with Lightning took 11.8 minutes for a sharp 4-step image; the old path errored, and the default 50-step guidance would take about 3.6 hours. Vulkan Radeon 8060S also worked, with 9.4s versus 7.5s without LoRA.
**Why it matters:** This brings Lightning LoRA image editing to CPU-only and native-engine setups; Qwen-Image-Layered and MiniMax-H3-Image remain unsupported.
**Local inference:** CPU-only/native sd.cpp and Vulkan Radeon 8060S; this is not a CUDA-only feature.
Source: Unsloth PR #25988, merged 2026-12-24T19:15:07Z, https://github.com/unslothai/unsloth/pull/25988

**Unsloth cuts Wan 2.2 5B video memory by 1.4–2.8 GiB** — merged 2026-12-24 17:45:06 EST (#26085)
The change stores one timestep row per frame instead of per token piece. On Radeon 8060S at 1280x704 for 5 seconds, guidance-off peak step memory fell from 3,055 to 1,564 MiB and guidance-on from 5,829 to 3,000 MiB, with identical output and essentially unchanged time. An RTX 2070 8GB was calculated to have about 1GB free versus 140MiB, but NVIDIA was not tested and the initial 7GiB precheck remains.
**Why it matters:** This makes Wan 2.2 5B more plausible on 8GB-class cards, especially Radeon/Strix Halo, but NVIDIA validation is still pending.
**Local inference:** Radeon 8060S/Ryzen AI Max 16-bit; RTX 2070 8GB calculated only.
Source: Unsloth PR #26085, merged 2026-12-24T22:45:06Z, https://github.com/unslothai/unsloth/pull/26085

### Also noted

- **Unsloth Radeon 4-bit generation uses rocBLAS** — merged 2026-12-24 13:22:21 EST (#26001). On Radeon 8060S, Qwen3-0.6B 4-bit SFT improved from 406 to 376ms, packed SFT from 498 to 455ms and DPO from 482 to 447ms; 16-bit, NVIDIA and Windows are unchanged. **Local inference:** Radeon 8060S ROCm 7.13, 4/8-bit models. Source: https://github.com/unslothai/unsloth/pull/26001 (merged 2026-12-24T18:22:21Z)
- **llama.cpp adds OpenCL F32 POOL_2D** — merged 2026-12-24 15:38:04 EST (#35763). This keeps Gemma 4 vision pooling on OpenCL instead of CPU fallback; final Adreno 850/840/619 tests were 129/75/1255us versus CPU 1.9/2.1/4.0ms, although some max-pool cases remain slower. **Local inference:** Intel Raptor Lake and Qualcomm Adreno 840/850/619 OpenCL. Source: https://github.com/ggml-org/llama.cpp/pull/35763 (merged 2026-12-24T20:38:04Z)
- **llama.cpp adds OpenCL Q8_0 GET_ROWS** — merged 2026-12-24 17:07:34 EST (#32204). This enables stable-diffusion.cpp Q8_0 embeddings to run completely on OpenCL; X2-90 GET_ROWS went from 46 to 55 OK with MUL_MAT 3195/3195 unchanged. **Local inference:** Qualcomm X2-90 OpenCL, stable-diffusion.cpp Q8_0. Source: https://github.com/ggml-org/llama.cpp/pull/32204 (merged 2026-12-24T22:07:34Z)
- **vLLM removes ERNIE-4.5-VL MoE routing sync** — merged 2026-12-24 14:07:50 EST (#75577). This removes the remaining GPU↔CPU sync for image prefill, but the author measured 0.5–1.3% slower end-to-end, so it is a synchronization/correctness change, not a speedup. **Local inference:** ERNIE-4.5-VL-28B-A3B with images, PP=1/2; no consumer-GPU benchmark. Source: https://github.com/vllm-project/vllm/pull/75577 (merged 2026-12-24T19:07:50Z)

## Just missed the window

- **MINIX EU738-AI Ultra** — X post 2026-12-24 10:04:41 EST (article 09:59 EST), before this window. The $2,499 Panther Lake mini PC has a Core Ultra X7 358H, Arc B390 with 12 Xe3 cores, 64GB LPDDR5X, OCuLink and a 3.8-inch status display. **Local inference:** integrated Arc B390/NPU with OCuLink for an external GPU. Source: VideoCardz, 2026-12-24 14:59 GMT, https://videocardz.com/newz/minix-launches-2499-panther-lake-mini-pc-with-64gb-ram-and-a-3-8-inch-display; X status, https://x.com/VideoCardz/status/2136115853032648940

## Coverage notes

- **Verified:** 11 in-window events (7 full report units + 4 also-noted); 1 just-missed footnote is not counted. 34 candidates were reviewed across VideoCardz, ServeTheHome, Hugging Face, GitHub, Tom's Hardware, TechPowerUp, Techmeme, HN and Reddit.
- **Ledger dedupe:** 1 candidate was suppressed as already reported (Tom's 7-year memory LTA, matching `samsung-skhynix-lta-seven-years-2033`); 0 repeat missed footnotes. Previously reported Qwen4/Glimmer model launches were not re-listed; the iMac item is a new hardware benchmark.
- **Boundary/dead ends:** The MINIX footnote was used once. LOGOS i1 and Hy4.1 Defused SAGE were excluded because their lastModified timestamps fell after 17:46 EST despite in-window creation. Reddit search.rss returned HTTP 404 (doctor and search). The HF global API sweep was partial because of the 40KB cache cap; targeted model cards and APIs were used. No stable inference-stack release landed in-window; llama.cpp tags were prerelease. STH numeric charts could not be OCR'd, so that item uses qualitative findings and hardware specs. Web search had intermittent DDGS timeouts with paid fallback.
