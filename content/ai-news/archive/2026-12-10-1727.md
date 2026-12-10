# AI News Briefing — December 10, 2026, 17:00 EST

**Window:** December 10, 2026, 12:00 → 17:00 EST (5-hour afternoon window; previous fire 12:00). New-items-only per ledger dedupe.

**TL;DR:**
- Google released **Gemini Transcribe 1** and **Gemini Transcribe Live 1**, its first Gemini Audio models under a new naming scheme — batch transcription up to 8 hours with word-level timestamps across 93 languages, plus streaming live transcription for 8 kHz telephony ranking #1 on Voice Arena WER. API-only; no open weights.
- **Instinct** expanded beyond iMessage: launched its first standalone app and added Android messaging, Signal/Telegram, and commerce integrations (DoorDash, Fandango), per a Bloomberg interview with CEO Noah Shinn (3:00 PM ET). Updates the 12:00-fire RCS-partnership report.
- Engine repos active in-window: vLLM 13 merges (including a security JSON-library swap), SGLang 10 merges, llama.cpp 9 commits but no new release tag; Ollama quiet. Three significant out-of-window events footnoted: USCyberCOM breach, Getty's UK appeal loss, RBI's voluntary AI framework.

## Models and local inference

**Gemini Transcribe 1 + Gemini Transcribe Live 1 — Google's first Gemini Audio models under new naming**
*December 10, 2026 (blog dated Dec 10; HN catch 12:17 PM ET, 314 points)*

Google announced two speech-to-text models. **Gemini Transcribe 1** (batch) handles pre-recorded audio up to 8 hours with word-level timestamps, up to 8-speaker separation on recordings under 15 minutes, 93 languages, custom vocabulary biasing (up to 1,000 terms), and automatic language tagging; it runs ~30% faster than Gemini 3.5 Transcribe and achieves 2.2% non-streaming WER on Artificial Analysis (down from 2.6%). **Gemini Transcribe Live 1** (streaming) targets real-time voice agents and 8 kHz telephony, supports 88 languages, and ranks #1 on Voice Arena for streaming WER and entity accuracy with 2.6% streaming WER (#3 overall); it leads the Simple Voice Queries benchmark across 12 locales. Both are available via Gemini API, Google AI Studio, and Gemini for business; consumer rollout includes the Gemini app, YouTube auto-captions (all videos including Shorts), Chrome, and Google Antigravity. Real-time platforms Pipecat, Agora, LiveKit, and Stream are already integrating Live 1.

**Why it matters:** This is Google's first dedicated transcription family under the new "Gemini Audio" naming, a direct play in the speech-to-text space where open-weight alternatives have gained traction (Cohere Transcribe 2, reported Dec 7; NVIDIA Nemotron-3.5-Transcribe). The 8-hour batch cap, 93-language support, and 1,000-term custom vocabulary target contact centers, media, and compliance workflows. But it's API-only — no weights released — so local/self-hosted transcription remains limited to open-weight models.

*Source: Google Blog, "Accurate, robust transcription for real-world audio," Dec 10, 2026 (Parisa Haghani, Anton Beckerman). https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (HN 50841026, 314 points, 12:17 PM ET)*

## Agent tools

**Instinct launches standalone app, expands to Android and third-party messaging (Update on previously reported: instinct-google-messages-rcs)**
*December 10, 2026, 3:00 PM ET (Bloomberg interview, 8:00 PM UTC)*

Instinct, the personal AI agent startup (raised $1B at $10B valuation in September), is expanding beyond its iMessage roots. Per CEO Noah Shinn in a Bloomberg interview, Instinct is launching its first standalone app, adding support for Google's Android messaging program, and extending to third-party apps like Signal and Telegram. The company is also adding commerce integrations (DoorDash, Fandango) and beginning revenue-share agreements with commerce partners. Shinn said delivery costs have dropped dramatically as usage grows, and the service remains free for users. This updates the 12:00-fire report on Instinct's Google Messages RCS partnership (TechCrunch, ~12:00 ET).

**Why it matters:** Instinct's expansion from a single-platform (iMessage) agent to a multi-platform + standalone app strategy signals maturation of the personal AI agent space. The revenue-share model (commerce partners paying Instinct) is a distinct monetization approach from subscription. But the broad app/device access that makes Instinct useful also raises privacy/security concerns (TechCrunch, Aug 24).

*Source: Bloomberg, "Popular AI Agent Instinct Expands from iMessage to Android and Own App," Dec 10, 2026, 8:00 PM UTC (3:00 PM ET), Natasha Mascarenhas + Mark Gurman. https://www.bloomberg.com/news/articles/2026-12-10/popular-ai-agent-instinct-expands-from-imessage-to-android-and-own-app*

## Also noted

- **Engine merges in-window (12:00–17:00 EST):** vLLM 13 merges — notable: #73410 [Security] Replace orjson with meteorjson, #73429 [Recipe] Add Zyphra/ZAYA1.5-8B-Diffusion, #73428 Kimi-K3.1-Pro GB300 AgentX presets, #72928 Ergo MXFP4xBlockFP8 Humming on Hopper, #71685 NIXL PP Mamba/SSM hybrids. SGLang 10 merges — #55730 pd versioned control-plane wire format on NIXL, #55046 gdn SM100 tcgen05 kernel for ReplaySSM verify, #55025 lm_head NVLink subgroup vocab-parallel. llama.cpp 9 in-window commits (server service mode #31489, Dspark Spark2.5 support #34316, hexagon IQ4_XS #34280, moe-cache direct io macOS #34226) but no new release tag (last: b13146, 16:20 UTC, pre-window). Ollama quiet (last: v0.40.22-rc1, Dec 5).

## Just missed the window

- **USCyberCOM breached; Air Force restricts Platform One over Chinese-made code** — NBC News reported Dec 10, 11:32 AM EST (28 min pre-window) that a foreign adversary breached two internal US Cyber Command networks; separately, the Air Force restricted access to Platform One after AI company American Intelligence discovered Chinese-made code (disclosed to military ~November). The Pentagon ordered software development systems offline pending new security requirements. In-window follow-ups: Forbes (~14:00 ET), Newsweek (~16:00 ET), IBTimes (~16:00 ET). https://www.nbcnews.com/politics/national-security/new-cyber-incidents-targeted-defense-department-systems-sources-say-rcna613881
- **Getty Images loses UK Court of Appeal against Stability AI** — England and Wales Court of Appeal dismissed Getty's appeal on Dec 10 (judgment handed down Thursday morning UK; TNW coverage 14:31 UTC = 09:31 EST, pre-window), ruling Stable Diffusion is not an "infringing copy" because it stores none of Getty's photographs, and import/distribution provisions cover only tangible objects. Upholds Nov 2025 High Court ruling. UK's most closely watched generative AI copyright test. https://thenextweb.com/news/getty-images-stability-ai-uk-appeal-stable-diffusion
- **RBI issues voluntary AI framework (RAAI Guidance 2026)** — Reserve Bank of India issued a voluntary framework for responsible AI adoption across banks, NBFCs, fintechs, and AI developers on Dec 10 (Thursday, IST morning = overnight EST, pre-window), calling for board-approved AI strategies, human oversight, kill switches, and risk controls; signals possible formal regulation as adoption grows. 33 outlets carried it. https://economictimes.indiatimes.com/news/economy/policy/rbi-seeks-human-oversight-kill-switches-as-lenders-embrace-artificial-intelligence/articleshow/136621212.cms

## Coverage notes

- **Ledger dedup (candidates suppressed as already reported):** update-aware-reasoning (OpenAI, Dec 8 — HN re-surface Dec 10 4:49 PM ET, suppressed per ledger), TRACE Act (Gottheimer/Moolenaar — already footnoted missed Dec 9 12:00 fire, HN re-surface Dec 10 4:21 PM ET, suppressed), Mazda/OpenAI Astra automotive design (OpenAI blog Dec 9 — Neuron digest Dec 10 re-coverage, out of window), Apollo Research "Scheming Assessments" (published Dec 9 — HN re-surface Dec 10 3:07 PM ET, out of window), EU AI Office "Evaluating AI Models for Harmful Manipulation" (EC page last-updated Dec 9 — HN re-surface Dec 10 1:14 PM ET, out of window).
- **No open-weight model releases surfaced in-window.** Engine merge activity (vLLM/SGLang/llama.cpp) is the main local-inference story; no new model weights released December 10 12:00–17:00 EST.
- **Thin in-window day.** 2 substantive items (Gemini Transcribe lead + Instinct update) plus engine also-noted. Three significant out-of-window events footnoted. Never padded per skill rules.
- **Dead ends / limitations:** execute_code blocked in cron (parsed engine JSON via script file per skill guidance). Bloomberg article paywalled but extract returned key details. No in-window open-weight model releases found via HF/papers or engine repos.
