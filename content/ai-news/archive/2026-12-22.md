# AI News Briefing — December 22, 2026, 07:00 ET

**Window:** 2026-12-21 17:00 EST → 2026-12-22 07:00 EST (previous fire → this fire; new items only).

**TL;DR**
- **SGLang v1.0.1** is a major serving release: 2,256 PRs, new model recipes, training-free loop inference, and online NVFP4 quantization for dense models.
- **Coding-agent tooling moved:** Antigravity CLI 1.6.2 adds rewind and permission fixes; OpenCode v2.6.7 expands Persistent mode and session export; OpenClaw publishes an extended-stable update.
- **Kimi K3.2 Flash** launches with a 1M-token context and image/video inputs at $0.30/$1.20 per million tokens; weights are still forthcoming.
- **Governance and security:** Anthropic reports its first 14-day RSI speed-limit pilot cut targeted capabilities research to 0.3%; Microsoft Perception adds ARTEX defense playbooks; UK officials explore allied sovereign-AI efforts.

## Models and local inference

**SGLang v1.0.1 — major serving release with new model support and quantization paths**  
Event date: 2026-12-22 00:08 EST (published 05:08 UTC).

SGLang says v1.0.1 contains 2,256 PRs from 485 contributors and adds recipes for Qwen4-35B-A3B, Mistral Large 4, Inkling 2 Small/Mini, Hy4, Amazon Ergo, and others. It requires PyTorch 2.15 for CUDA 13.4, changes Docker repository layout, and introduces `--training-free-loop` for running middle layers more than once without retraining; the release notes report a 7.6-point AIME 2025 gain for gpt-oss-20b at low reasoning effort with about 40% more reasoning tokens. `--quantization nvfp4_online` now works on dense BF16/FP8 checkpoints without pre-conversion; the notes cite Qwen3.6-27B decoding 1.8× faster on one B300 and using 19 GB instead of 51 GB. Image/video models can load community GGUF and ComfyUI FP8 files, and one NVIDIA image supports Blackwell and Rubin.

**Why it matters:** This is a substantial local-inference upgrade, not just a version bump: model coverage, quantization, and serving defaults all change. The CUDA 13.4/PyTorch 2.15 floor and renamed flags also make an upgrade canary important.

Source: SGLang v1.0.1 release notes — 2026-12-22 05:08 UTC — https://github.com/sgl-project/sglang/releases/tag/v1.0.1  
Source: SGLang v1.0.1 upgrade audit — 2026-12-22 — https://dev.to/wolfsea2357/sglang-v101-upgrade-audit-pytorch-215-and-cuda-134-floor-16-upgrade-notes-new-docker-repos-4ij2  
Source: lmsysorg/sglang Docker tags — v1.0.1 — https://hub.docker.com/r/lmsysorg/sglang/tags

**Kimi K3.2 Flash — first Flash-tier model, with weights still pending**  
Event date: 2026-12-21 21:09 EST (official launch post; blog dated 2026-12-22).

Moonshot introduces K3.2 Flash as a smaller, faster, lower-cost model with a 1M-token context window and native image/video input. It is available in Kimi Work, Kimi Code, Kimi.ai, and the Kimi app; API pricing is $0.30 per million input tokens and $1.20 per million output tokens, with cached input at $0.006. Moonshot says API access and open weights will arrive in coming weeks, and that the model has been optimized on Huawei Ascend 950DT and T-Head Zhenwu M890. It also flags over-explaining, overthinking at Max effort, and occasional scope overreach.

**Why it matters:** K3.2 Flash is aimed at high-volume document processing, browser use, research extraction, and parallel subagent execution alongside K3.1 Pro. Artificial Analysis independently scores it 43 on the Intelligence Index, with 1,747 Elo on AA-Briefcase, FrontierPhysics at 10%, and FrontierCode-AA 2.0 at 30%, but notes 277K output tokens per index task (3.4× K3.1 Pro).

Source: Kimi K3.2 Flash tech blog — 2026-12-22 — https://www.kimi.ai/blog/kimi-k3-2-flash  
Source: Moonshot launch post — 2026-12-21 21:09 EST (decoded from status ID) — https://x.com/Kimi_Moonshot/status/2135195945151471724  
Source: Artificial Analysis, Kimi K3.2 Flash scores 43 — 2026-12-21 — https://artificialanalysis.ai/articles/kimi-k3-2-flash

**Update on previously reported: Opus 5.6 takes the Artificial Analysis Intelligence Index #1**  
Event date: 2026-12-21 18:01 EST (Techmeme river; article dated Dec 21). Ledger: `opus-sonnet-5-6`.

Artificial Analysis gives Opus 5.6 (max) 65 points, up 10 from Opus 5.5 and 3 above Fable 5.2. Opus 5.6 (xhigh) matches Fable 5.2 (max) at about 10% of the cost per task ($3.35 versus $32.63); Sonnet 5.6 (max) scores 59. The new numbers include Terminal-Bench 4.1 at 73% and AutomationBench-AA at 92%, but AA-Briefcase falls to 1,758 Elo from 1,789 and GDP.pdf results are mixed.

**Why it matters:** These are new independent benchmark results on the already-reported Opus/Sonnet launch, not a new model release. The cost-per-task improvement is substantial, but the agentic-knowledge-work regression is a useful counterweight. Both models remain closed-weight API products.

Source: Artificial Analysis, Opus 5.6 and Sonnet 5.6 — 2026-12-21 — https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6  
Source: Techmeme river, Opus 5.6 index item — 2026-12-21 6:01 PM ET — https://www.techmeme.com/river

## Agent tools

**Antigravity CLI 1.6.2 — rewind, plugin review, and stronger permission behavior**  
Event date: 2026-12-22 02:01 EST (published 07:01 UTC).

Google adds `/rewind` and `/undo`, plus double-Esc rewind for remote-agent sessions, allowing a conversation to return to an earlier message while preserving the prompt draft if rewind fails. `/plugin` now shows a plugin's hooks and commands before installation or enablement, and subagents can use any Gemini model enabled in the model picker. A saved `allow` rule no longer overrides an `ask` rule for the same target; strict mode also prompts for browser downloads with a saved allow rule. The release includes MCP OAuth metadata/redirect validation, plugin symlink confinement, and fixes for permission rules and file edits.

**Why it matters:** Remote-agent control and approval behavior are the headline changes: users can rewind work and inspect what a plugin will execute before trusting it. This is an agent-tooling release, not a new model or a local-inference engine update.

Source: Antigravity CLI 1.6.2 release — 2026-12-22 07:01 UTC — https://github.com/google-antigravity/antigravity-cli/releases/tag/1.6.2  
Source: Havoptic Antigravity CLI changelog — 2026-12-22 — https://www.havoptic.com/tools/antigravity-cli

**OpenCode v2.6.7 — Persistent mode on more models, transcript export, and MCP fixes**  
Event date: 2026-12-22 05:06 EST (published 10:06 UTC).

OpenCode expands the `Persistent` variant to more Responses API models, keeping an agent working through a task to a verified result. It adds Markdown/JSON session export from Desktop and OpenCode Web, inline HTML previews, and a screen-reader mode. Core changes include Azure OpenAI and Google Vertex support for `decision()`/`decisions`, removal of the opt-in `env_secrets` experiment, and MCP OAuth refresh handling that preserves sessions while invalidating refused credentials. The release also contains extensive desktop, TUI, and performance fixes.

**Why it matters:** Persistent execution and portable transcripts make long-running coding agents easier to operate and audit.

Source: OpenCode v2.6.7 release — 2026-12-22 10:06 UTC — https://github.com/anomalyco/opencode/releases/tag/v2.6.7  
Source: Havoptic OpenCode v2.6.7 release notes — 2026-12-22 — https://www.havoptic.com/r/opencode-2.6.7

**OpenClaw v2026.11.34 — gateway-only extended-stable update**  
Event date: 2026-12-21 18:55 EST (published 23:55 UTC).

OpenClaw describes v2026.11.34 as a gateway-only `extended-stable` release, its LTS-equivalent channel: end-of-November code plus critical security, reliability, and performance fixes and new model support. Highlights include safer configuration/credential resets that protect workspace files and agent databases, Google AI Ultra sign-in, GPT-6.3 Astra through existing routes, Gemini Helium, Mistral 5 Flash/Nano, and voice/media support. The release notes say the latest version at the time was 2026.12.17.

**Why it matters:** This gives deployments a stable update path with security fixes while the main line continues moving. It is an agent-runtime release, not a new foundation model.

Source: OpenClaw v2026.11.34 release — 2026-12-21 23:55 UTC — https://github.com/openclaw/openclaw/releases/tag/v2026.11.34

**Claude Code v2.1.355 — routine reliability update**  
Event date: 2026-12-22 00:55 EST (published 05:55 UTC).

The release notes contain only “Bug fixes and reliability improvements,” with no detailed feature changelog. Havoptic independently lists the same December 22 release.

**Why it matters:** This is maintenance rather than a major agent-framework feature; no specific local-inference change is documented.

Source: Claude Code v2.1.355 release metadata — 2026-12-22 05:55 UTC — https://api.github.com/repos/anthropics/claude-code/releases/tags/v2.1.355  
Source: Havoptic Claude Code v2.1.355 — 2026-12-22 — https://www.havoptic.com/r/claude-code-2.1.355

**Pickle raises $73M Series A as its AI agent passes 1M monthly users**  
Event date: 2026-12-22 00:31 EST (Bloomberg, 05:31 UTC).

Pickle, the startup behind South Korea's popular AI assistant, raised $73M from investors including Altos Ventures and HongShan, with DSC Investment, Bass Ventures, Krew Capital, Three Body Partners, Y Combinator, and NFX also participating. Seoul Economic Daily reports growth from about 40,000 beta users to roughly 1M monthly active users in about two months. Pickle says its agent handles phone calls, reservations, inquiries, and shopping across websites and apps, with user approval required for actions.

**Why it matters:** This is a business/adoption milestone for an agentic assistant rather than a framework release. The reported harness connects multiple models and execution tools, and the company says it is investing in privacy and secure integrations.

Source: Bloomberg, Pickle raises $73M — 2026-12-22 05:31 UTC — https://www.bloomberg.com/news/articles/2026-12-22/ai-agent-pickle-fund-capital-korea-altos-ventures-hongshan  
Source: Seoul Economic Daily, Pickle raises $73M — published 2026-12-22 15:47:33 — https://en.sedaily.com/business/2026/12/22/ai-assistant-startup-pickle-raises-73-million  
Source: Korea Herald, Pickle passes 1M users — 2026-12-22 16:12:10 — https://biz.heraldcorp.com/article/10977613

## AI security and governance

**Update on previously reported: Anthropic's first 14-day RSI speed-limit pilot reports 0.3% targeted research use**  
Event date: 2026-12-21 20:53 EST (secondary report; primary page dated Dec 21). Ledger: `anthropic-pace-frontier-2` and `anthropic-safeguards-pretraining-block`.

Anthropic says Model 8 finished training on December 3 and spent its first 14-day waiting period under a policy that allowed safety work but blocked capabilities research. It estimates 0.3% of Model 8's compute-measured usage went to the targeted capabilities work, versus roughly 12% for Model 7 in its first 14 days—about a 98% reduction. The policy covered compute multipliers, training-speed work, RL environments/data for capabilities, and directing other models to do that work; staff and AI agents enforced it, with generally minor unintentional violations. Anthropic also says it could not reliably keep results from allowed math/science work out of later training data and lifted that restriction after the waiting period.

**Why it matters:** This is the first reported empirical result from the waiting-period approach, and it shows both the potential and the gray areas: safety work can improve capabilities indirectly, and agent-mediated results are hard to trace. It is an update on the previously reported RSI hold, not a new model release.

Source: Anthropic, Piloting a speed limit on AI self-improvement — 2026-12-21 — https://www.anthropic.com/news/piloting-a-speed-limit  
Source: Interesting Engineering, Anthropic's 14-day model pause — 2026-12-21 8:53 PM EST — https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement

**Microsoft Perception adds ARTEX hunting, investigation, and remediation playbooks**  
Event date: 2026-12-21 21:00 EST (feed pubDate 2026-12-22 02:00 UTC); preview starts December 22.

Microsoft says it is expanding Perception with preview playbooks and agents for authorized web penetration testing, threat hunting, triage/investigation, and incident remediation. The new capabilities include Run web pen test, Protect web app, Hunt for a threat, Triage alert, Investigate attack, and Remediate incident, with agents operating under separate least-privilege identities and review records. Microsoft reports 12,551 publicly accessible hosts potentially associated with ARTEX and variants across 71 countries between October 1 and December 21; it cautions that this is hosting infrastructure, not a count of attacks or affected organizations. Eligible Microsoft 365 E7/E5 customers new to Perception can use a 30-day trial with up to $6,000 in usage when signing up by January 31, 2027.

**Why it matters:** Microsoft is moving from detection toward automated hunting and remediation for agentic offensive frameworks. The agents are designed to support analyst review rather than replace it, which is important for dual-use security tooling.

Source: Microsoft Security Blog, Meeting the pace of AI-powered attacks — feed pubDate 2026-12-22 02:00 UTC — https://www.microsoft.com/en-us/security/blog/feed/  
Source: Microsoft Security Blog article — 2026-12-22 — https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/  
Source: Technology Record, Microsoft adds agentic security tools — 2026-12-22 — https://www.technologyrecord.com/article/microsoft-adds-agentic-security-tools-to-counter-artex-attacks

**UK officials explore allied sovereign-AI model efforts**  
Event date: 2026-12-22 00:31 EST (FT World News post decoded; article dated Dec 22).

The Financial Times reports that British officials are exploring collaborations with countries including Germany, France, South Korea, Japan, and Canada to build sovereign AI models, with a near-frontier effort sometimes nicknamed “BritGPT.” The reported obstacles are cost, compute, and copyright: the UK has about 2 GW of capacity and targets 6 GW by 2030, while Anthropic alone is expected to reach about 3.5 GW; one expert puts a capable open-weight model at roughly £100M. PM Andy Burnham has called for control over models underpinning critical functions, and officials say private capital and allies will be needed.

**Why it matters:** This is a new policy direction toward multinational sovereign-AI efforts and potentially open-weight models, rather than a model release. Copyright and compute constraints remain central to whether a British frontier model is feasible.

Source: Financial Times, UK looks to allies to help build sovereign AI models — 2026-12-22 — https://www.ft.com/content/b1b2bd97-792b-4b3d-a47e-8a11ec4811cc  
Source: Resultsense via Financial Times, UK allies and BritGPT — 2026-12-22 — https://www.resultsense.com/news/2026-12-22-uk-allies-sovereign-ai-models-britgpt/  
Source: Dealroom syndication — 2026-12-22 — https://dealroom.co/news/other-11zffgv-uk-looks-to-allies-to-help-build-sovereign-ai-models/  
Source: FT World News post — 2026-12-22 00:31 EST (decoded) — https://x.com/ftworldnews/status/2135246838030549186

**MopMonk-DS-1.0-Preview — Tophant formally claims ownership and controlled access**  
Event date: 2026-12-22 02:23–02:27 EST (README commits); official attribution note dated Dec 21. Underlying model/benchmark dates are Nov 24–28 and are not counted as new.

Tophant's repository now says MopMonk-DS-1.0-Preview and MopMonk Agent are developed and maintained by Tophant, first introduced anonymously on November 27, with controlled access for verified enterprises, researchers, and academic labs through the Cyber Driver Program. The model is built on DeepSeek-V4.1-Flash (552B total, 8B/16B active) using domain continuous pre-training and supervised fine-tuning. The Hacker News reports 211 of 869 ExploitGym targets solved (24.3%, a 58% relative improvement over the base model's 15.3%), while the repository says BF16/FP32 serving is used because MXFP4/FP8 requantization reduced causally validated success from 49.33% to 42.67%.

**Why it matters:** The in-window event is formal attribution and controlled access, not the original model or benchmark. It also illustrates the dual-use governance issue and a serving tradeoff: higher precision preserves exploitation reliability but increases serving cost. **Local inference:** the report recommends BF16/FP32 on Hopper, not a consumer-GPU quantization path.

Source: MopMonk-DS-1.0-Preview repository and official attribution note — commits 2026-12-22 07:23/07:27 UTC — https://github.com/MopMonkAI/MopMonk-DS-1.0-Preview  
Source: The Hacker News, Tophant's MopMonk security LLM — 2026-12-22 — https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html  
Source: ExploitGym leaderboard — https://www.cybergym.io/exploitgym/

## Just missed the window

- **Google Antigravity mobile apps:** native Android/iOS apps for managing local or remote agents, reviewing diffs, and approving actions launched at 2026-12-21 15:22 EST, before the window. Sources: How-To Geek — 2026-12-21 3:22 PM EST — https://www.howtogeek.com/google-antigravity-android-ios-mobile-launch/ ; 9to5Google — 2026-12-21 8:52 AM PT — https://9to5google.com/2026/12/21/google-antigravity-android-iphone/ ; primary blog — 2026-12-21 — https://antigravity.google/blog/antigravity-mobile/
- **SubQ Savant 1.5:** the proprietary 4M-context coding model was announced at 2026-12-21 14:21 EST (official Artificial Analysis post decoded), before the window. Sources: Subquadratic — 2026-12-21 — https://subq.ai/subq-savant-1-5 ; Artificial Analysis — 2026-12-21 — https://artificialanalysis.ai/articles/subq-savant-1-5 ; post — https://x.com/ArtificialAnlys/status/2135093414777757718
- **Mistral Voxtral 3.1:** four audio models entered public preview at 2026-12-21 15:28 EST (official Mistral post decoded), before the window. Sources: Mistral release notes — 2026-12-21 — https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family ; post — https://x.com/MistralAI/status/2135110060615356871

## Coverage notes

- **Verified:** 12 underlying events (10 new + 2 updates), plus 3 pre-window footnotes. Counting unit is the underlying event, not the number of articles.
- **Ledger dedupe:** 23 candidates were suppressed as already reported, including repeat “Just missed” footnotes and prior engine waves.
- **Open-weight check:** no new official open-weight model release was verified in-window. K3.2 Flash weights are explicitly forthcoming; official Hugging Face organization checks showed earlier `createdAt` dates. The global lastModified catalog was partial after truncation (7 records parsed), so this is not an exhaustive negative.
- **Community/index limitations:** Reddit anonymous search and sub listing returned HTTP 404 and then 429; HN Algolia was walked. Casimirlab was blocked as private/internal. FT pages were paywalled and were corroborated with syndication and timestamped posts. CISA's advisories index showed no new in-window AI-specific advisory (latest listed item was Dec 18).
- **Excluded as pre-window re-coverage:** Ivanti ITSM, ClickDimensions, the Bloomberg cyber-capacity trend, the Modat Portugal campaign, and the TRMNL MCP disclosure. Lovable 2026.12.22 was seen only as a date-only third-party tracker entry and was not included without an exact in-window timestamp.
