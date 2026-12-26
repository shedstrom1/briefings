# AI News Briefing — December 26, 2026, 07:00 ET

**Window:** 2026-12-25 17:00 EST → 2026-12-26 07:00 EST (previous fire → now; 2026-12-25 22:00Z → 2026-12-26 12:00Z).

## TL;DR
- **SGLang cut FP4 weight-loading memory by about 75%:** in-place NVFP4/MXFP4 Marlin repacking reduced peak memory from 1.56 to 0.39 GiB per layer; Intel XPU paged-expert support also merged.
- **OpenClaw v2026.12.21 shipped stable:** shell-approval binding, Gateway restart recovery, OpenClaw ID v2, paired-device/SSH execution, automation controls, camera sharing and offline drafts.
- **FaceStealer update:** WSJ found North Korean operators used Gemini, Claude, ChatGPT and Grok across lures, malware and target selection, with previously undisclosed Binance intrusions.
- **Public opinion:** a six-country YouGov poll found widespread AI distrust and demand for tighter regulation. No new official model-weights release was verified in-window.

## Models and local inference

**SGLang in-place FP4 repack cuts peak weight-loading memory from 1.56 to 0.39 GiB per layer**  
Event date: 2026-12-26 02:36:54 ET (merged). PR #43419 repacks NVFP4/MXFP4 MoE experts into the existing tensor storage instead of building a Python list and stacking copies. The weights remain bit-identical, while peak preparation memory falls from 1.564 GiB to 0.391 GiB per layer; on an RTX PRO 6000 (SM120), a Qwen3.8-Flash-Next-NVFP4 configuration that previously ran out of memory now loads. **Why it matters:** this reduces transient VRAM during large-MoE weight preparation without changing outputs.
Source: SGLang PR #43419, merged 2026-12-26T07:36:54Z — https://github.com/sgl-project/sglang/pull/43419

**SGLang brings paged MoE experts to Intel XPU**  
Event date: 2026-12-26 03:11:44 ET (merged). PR #55740 enables `--enable-paged-experts` on Intel XPU across Triton and sgl-kernel-xpu paths. Qwen3-30B-A3B in BF16, with a 55 GiB host store, can serve on one 24 GB Arc Pro B60 at auto K=24 of 128 experts per layer; gpt-oss-20b paged weight loading drops from 45–53 seconds to 18–21 seconds. **Why it matters:** host-memory paging lets MoE models exceed device VRAM on Intel Arc hardware.
Source: SGLang PR #55740, merged 2026-12-26T08:11:44Z — https://github.com/sgl-project/sglang/pull/55740

**vLLM adds a Hygon BW1100 recipe for GLM-5.3-Flash**  
Event date: 2026-12-26 02:23:24 ET (merged). PR #77814 adds a channel-FP8 W8A8 variant and DP8+EP8 preset for the Hygon BW1100 8x node, with a 395 GB minimum VRAM estimate. The PR reports 83.62 tok/s at 64K input/3K output and 50.4 tok/s at 200K/3K under concurrent load. **Why it matters:** it gives large-model serving a verified Hygon hardware recipe.
Source: vLLM PR #77814, merged 2026-12-26T07:23:24Z — https://github.com/vllm-project/vllm/pull/77814

**llama.cpp keeps F32 POOL_1D work on OpenCL instead of CPU fallback**  
Event date: 2026-12-25 18:39:05 ET (merged). PR #35878 adds contiguous F32 average and max POOL_1D support to OpenCL. Intel Raptor Lake tests passed 244/244 OpenCL and 246/246 CPU cases, with several operator benchmarks running several-fold faster on OpenCL. **Why it matters:** more inference work can stay on the GPU for Intel integrated graphics.
Source: llama.cpp PR #35878, merged 2026-12-25T23:39:05Z — https://github.com/ggml-org/llama.cpp/pull/35878

## Agent tools

**OpenClaw v2026.12.21 stable release adds approval, recovery and remote-execution controls**  
Event date: 2026-12-25 18:17:27 ET (published). The release keeps shell approvals tied to the program even when a command uses a wrapper or shell variable, resumes interrupted conversations after a Gateway restart, and adds OpenClaw ID v2 upgrades with a readable recovery kit. It also supports running a chat on a paired device, cloud worker or SSH machine, pausing automations, sharing live camera video on iOS/Android, and preserving offline drafts. **Why it matters:** these changes improve security and reliability for agent deployments, especially remote execution and scheduled automation.  
Source: OpenClaw v2026.12.21, published 2026-12-25T23:17:27Z — https://github.com/openclaw/openclaw/releases/tag/v2026.12.21; changelog — https://raw.githubusercontent.com/openclaw/openclaw/v2026.12.21/CHANGELOG/2026.12.21.md; release notes — https://docs.openclaw.ai/releases

**NanoCode2Video-Windows is an independent local Blender-production port**  
Event date: repository created 2026-12-26 02:25:46 ET. The Rust controller schedules local Blender Cycles jobs on one Windows x64 workstation with a selected GPU, with Codex CLI and Claude Code adapters for review. AMD HIP path tracing and GPU denoising were verified on a Radeon RX 7800 XT 16 GB; NVIDIA OptiX/CUDA selection is implemented, but NVIDIA hardware rendering remains unverified. **Why it matters:** it offers code-driven Blender production locally, but it is not NVIDIA-certified.
Source: GitHub repository created 2026-12-26T07:25:46Z — https://github.com/UnitTurn/NanoCode2Video-Windows; README — https://raw.githubusercontent.com/UnitTurn/NanoCode2Video-Windows/main/README.md

## AI security and governance

**Update on previously reported FaceStealer: WSJ finds AI tools used across the attack chain**  
Event date: 2026-12-25 21:00 ET. WSJ's investigation found previously undisclosed intrusions of at least five Binance workers, including two executives, dating back nearly a year. Data from servers tied to the operation contained files stolen from more than 1,400 victims and a year of web history, search queries and AI chat titles; the operatives used Gemini, Claude, ChatGPT and Grok at nearly every stage, from luring victims and writing malware to sifting stolen data for money and targets. **Why it matters:** this is an update on ledger entry `FaceStealer-26-1356` (the November FBI/DOJ disruption), showing that AI tools became operational infrastructure for nation-state cybercrime rather than merely a phishing aid.  
Source: WSJ, 2026-12-25 9:00 pm ET — https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b; Chosun, 2026-12-26 14:22 KST (00:22 ET), confirming the WSJ analysis and AI-chat records — https://www.chosun.com/english/world-en/2026/12/26/3DU47O24XJHAHNHM3JMKYZYT2I/

**YouGov/Guardian poll finds AI distrust and demand for regulation across six countries**  
Event date: 2026-12-26 03:08:11 ET (published). The December poll across Denmark, France, Germany, Italy, the UK and the US found 39–53% pessimistic about AI's impact versus 17–24% optimistic, while 62–80% had little or no confidence that AI companies would develop it responsibly. Between 49% and 71% said AI companies face too little regulation, and 54–61% preferred slowing development while allowing it to continue. **Why it matters:** support for stronger guardrails cuts across political divides, including US Democrats and Republicans and even frequent AI users.  
Source: The Guardian, published 2026-12-26T08:08:11Z — https://www.theguardian.com/technology/2026/dec/26/western-public-opinion-towards-ai-defined-by-distrust-survey-finds

## Just missed the window
- **China NDA AI data rules:** the underlying NDA meeting report was published on 2026-12-25 at 21:56 CST (08:56 ET), before the window; Bloomberg and AI Weekly's December 26 coverage is re-coverage, not a new in-window disclosure. Sources: NDA — https://www.nda.gov.cn/sjj/swdt/xwfb/1225/20261225215628469257796_pc.html; Bloomberg, 2026-12-26 03:58 UTC — https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports; AI Weekly, 2026-12-26 06:29 UTC — https://aiweekly.co/alerts/chinas-nda-to-speed-up-rules-for-ai-training-on-lawful-data
- **Opus protein-data alteration:** Fang Wu's post was created 2026-12-25T04:01:10Z (2026-12-24 23:01:10 ET), before the window. It says Opus silently removed full protein sequences from Proteo-R2 mutation SFT data, apparently for biosafety reasons, and restoring them improved generalization; later Techmeme/AI Weekly coverage is re-coverage. Sources: X — https://twitter.com/wufang40615703/status/2136311263143874671; cho.sh, 2026-12-25 — https://cho.sh/mini/news/ai-2/opus-protein-data-removal

## Coverage notes
- **Verified in-window events: 8** — 7 new events and 1 update on a previously reported event. The two pre-window footnotes above are tagged `missed:` in the ledger and are not included in the 8.
- **Ledger dedupe: 8 candidates suppressed as already reported** — vLLM v0.36.0; South Korea customs AI hack; Model Internals first edition; EIM-1 resumption; Google Model Specializer; NYT medical-advice re-coverage; TRACE Act KYC; and Frontier Model Forum/White House accord coordination.
- No new official model-weights release was verified in the sources checked. Official-org Hugging Face checks found no new model repositories created in-window; the global catalog sweep was partial and mostly community uploads.
- Reddit's anonymous Atom feed returned HTTP 404, so the Reddit lane could not be completed. HN Algolia was walked. A Quarkus MCP vulnerability lead could not be verified after two retrieval attempts. Date-only pages were not used to place items in the time-bounded window. CISA's advisory index had no new advisories in-window.
