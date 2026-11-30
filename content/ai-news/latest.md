# AI News Briefing — Anthropic hits the brakes, a tiny document VLM lands, and Apple licenses the news

**Window: 2026-11-30 07:00 → 12:13 EST (previous fire → now; new items only)**

## TL;DR
- **Anthropic is deliberately slowing its own frontier:** Dario Amodei says the next model's pretraining slips from November to January, 100+ staff move to safety work, and he calls for binding US law including a 60–90-day "speed limit" on recursive self-improvement.
- **A genuinely local, open document model landed:** IBM released Granite Docling V2 in 500M and 2B Apache-2.0 sizes — 18.49 pages/sec for the small one on a single H100, with day-0 vLLM/MLX support.
- **"Weights as code" went front-page:** a researcher showed Gemini 4 writing a compiler that fills 97% of an LLM's weights as frozen lookup tables, with only 103M parameters trained on top.
- **Two governance items moved:** Nvidia formally expanded its export-control compliance arm (three new security execs under Huang, Fleet Intelligence mandatory for non-US neoclouds), and the UK PM confirmed last week's DWP outage was an "AI-enabled" attack.
- **Apple licensed the newsroom** — AP, BBC, CNN, WaPo and others now ground Siri AI answers with linked, up-to-date reporting.

## AI security and governance

**Anthropic delays its next frontier model to January and asks Congress for a legal "control rod"**
*Event date: 2026-11-30 (Amodei essay published 10:32 AM ET)*

In "We Must Pace the Frontier, Part 2," Dario Amodei said Anthropic has pushed pretraining of its next-generation model by at least six weeks, from November to January, to improve weight security and alignment — and will extend the pause if progress is insufficient. More than 100 technical staff from pretraining, RL and inference are being reassigned to safety, monitoring and safeguards; the company says its own models found and fixed more than 18,000 internal vulnerabilities. Amodei also disclosed an experimental 14-day hold before a new frontier model can be used to improve its successor, and laid out five principles for binding law: mandatory risk assessments, government testing with halt power, embedded evaluators with near-employee access, a 60–90-day RSI "speed limit," and capability-threshold pacing overseen by a specialized agency (CAISSI). He rejected liability shields and backed tighter China chip controls. Critics quoted by TechCrunch say Anthropic's lobbying record points the other way.

**Why it matters:** This is the first major post from Amodei since Anthropic's Nasdaq debut, and it converts "pace the frontier" from a slogan into a concrete — if provisional — operational delay at a leading lab. Whether it holds through January, and whether Congress adopts any of it, is now a live marker for the whole frontier-race debate.

- Source: CNBC, "Anthropic delays next AI model pretraining until January, Amodei says in new safety post" (2026-11-30 10:32 AM ET) — https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html
- Source: TechCrunch, "Anthropic delays its next AI model as Amodei calls for laws to slow the frontier" (2026-11-30) — https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/
- Source: THE DECODER, "Anthropic pauses frontier model releases and shifts over 100 staff to safety" (2026-11-30) — https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/

**Update — Nvidia stands up a compliance arm and makes Fleet Intelligence mandatory abroad**
*Event date: 2026-11-30 (company announcement; in-window Reuters/TechCrunch coverage)*

Nvidia said Monday it will create three senior security roles — a chief compliance officer, a chief security officer and a VP of global intelligence/national security — all reporting to CEO Jensen Huang, and deploy new chip-tracking technology to police how its advanced accelerators are exported and used. TechCrunch reports the program will also require every non-US "neocloud" customer to run Fleet Intelligence, Nvidia's open-source GPU-activity monitoring tool, as a condition of NCP status. This is a material escalation of the end-customer vetting and remote-access curbs already tracked in this briefing.

**Why it matters:** It closes the loop between the export rules (BIS remote-access IFR, the 51%-non-Chinese verbal rule) and actual enforcement at the hardware layer — with a named owner inside Nvidia and telemetry on deployed GPUs.

- Source: Reuters, "Nvidia puts new compliance chief under CEO Huang" (2026-11-30) — https://www.reuters.com/technology/nvidia-deploy-tracking-tools-curb-chip-smuggling-2026-11-30/
- Source: TechCrunch, "Nvidia tightens chip controls with new hires and tracking requirements" (2026-11-30) — https://techcrunch.com/2026/11/30/nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements/
- Source: NVIDIA investor relations, "NVIDIA Announces Expanded National Security and Export Controls Compliance Programs" (2026-11-30) — https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Expanded-National-Security-and-Export-Controls-Compliance-Programs/default.aspx

**UK PM calls last week's DWP outage an "AI-enabled" attack, warns on control of frontier systems**
*Event date: 2026-11-30 (confirmation reported ~1–2h before this fire)*

Prime Minister Andy Burnham confirmed that the cyberattack that knocked the Department for Work and Pensions — which runs state pensions and benefits — offline last week was "AI-enabled," and said "humans have to remain in control," drawing a line in the sand. He separately warned that frontier capabilities risk outpacing human control, citing an AISI finding that recursive self-improvement has accelerated in recent months. The Incident left people unable to file new claims while agencies investigated.

**Why it matters:** A sitting G7 government naming a real, disruptive attack as AI-enabled — and pairing it with an RSI warning — moves the "AI in the kill chain" argument from vendor reports into ministerial accountability.

- Source: BBC, "DWP cyber attack likely carried out using AI, says Burnham" (2026-11-30) — https://www.bbc.co.uk/news/articles/cm0evxd9x850o
- Source: The Independent, "Burnham confirms DWP cyber attack was AI-enabled" (2026-11-30) — https://www.independent.co.uk/news/uk/home-news/dwp-cyber-attack-ai-burnham-b3093984.html

## Models and local inference

**IBM ships Granite Docling V2 — two small Apache-2.0 document VLMs that run on your own GPU**
*Event date: 2026-11-30 (Hugging Face blog, ~3h before this fire)*

IBM's Docling team released 500M and 2B compact vision-language models that convert a page image directly into DocLang, a structured markup that preserves element type, position and reading order — ready to export to Markdown, HTML or JSON for RAG and agents. The 2B model is the most accurate (95.8% page-content 1-NED over 20,502 pages across ten benchmarks); the 500M uses a density router to spend 256 vision tokens per tile only on dense pages and hits 18.49 pages/sec on one H100 with multi-token prediction. Both are Apache 2.0 and run through Transformers, vLLM, MLX-VLM (Apple silicon) and Docling; note IBM's revised scoring makes its numbers non-comparable to the original benchmark leaderboards, and table/formula handling is still a weak spot.

**Why it matters:** Document conversion is the unglamorous on-ramp for most local RAG stacks. A 500M–2B Apache model with day-0 vLLM/MLX support is exactly the kind of small, auditable component that keeps the whole pipeline on consumer or edge hardware instead of a hosted OCR API.

- Source: Hugging Face (IBM Granite), "Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion" (2026-11-30) — https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
- Source: Unite.AI, "IBM Releases Granite Docling V2 for Structured Document Conversion" (2026-11-30) — https://www.unite.ai/ibm-releases-granite-docling-v2-for-structured-document-conversion/

**"Gemini wrote the weights": 97% of a model's bytes built as code, no gradient step**
*Event date: 2026-11-30 (HN front page, ~4h before this fire)*

Researcher Youngseong Kim published wtable-lm, in which a compiler designed by Gemini 4 Neon turns corpus statistics from 31.8B FineWeb-Edu tokens into 7.96 GiB of frozen sparse lookup tables — over 97% of the model's stored bytes — and only a 103M-parameter network is trained on top. On held-out documents the hybrid reaches word-level perplexity 46.4 versus 52.1 for a parameter-matched baseline (an 11% relative gain); an edit layer recalls 99.9% of 10,000 sequential factual edits with negligible perplexity drift, where LoRA/fine-tuning recall at most 36.3%. It's self-published and unverified, and lands in the same weight-space-programming lane the briefing has been tracking for weeks.

**Why it matters:** If it reproduces, it reframes "pretraining" as compiling a corpus into memory tables — shifting cost from GPU-hours to offline code generation, and making facts editable without full fine-tuning. The HN thread's lively argument about models discouraging ML research is a separate, unresolved claim.

**Local inference:** A 103M-parameter backbone over frozen tables is small enough to run locally; the project code is public (github.com/Kim-Ai-gpu/wtable-lm), but treat the headline numbers as author-reported.

- Source: Hacker News, "I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)" (2026-11-30, 345 points) — https://news.ycombinator.com/item?id=50699217
- Source: Tech Bytes, "A developer built an LLM where Gemini 4 wrote the initial weights as code" (2026-11-30) — https://techbytes.app/posts/i-built-an-llm-where-gemini-4-wrote-the-initial/

**Engine housekeeping (local inference):** In-window commits to the mainstream engines — llama.cpp merged an experimental HRX backend, gguf rejection of NUL-byte tensor names, server tool-command job isolation and a Qwen3-ASR transcription-context fix; vLLM landed a security fix bounding scoring text before tokenization (#69939), KV-offload LRU stall removal (#69540), and a cuDNN-FP8-ViT restriction on SM12x; SGLang shipped diffusion/multimodal perf work and docs for its Iris Content Guard. No versioned GA release in-window. (Source: GitHub commit APIs, 2026-11-30 12:00–17:13 UTC.)

## Agent tools

**Apple licenses the newsroom to ground Siri AI — with source links**
*Event date: 2026-11-30 (Apple newsroom; Reuters ~10:00 ET)*

Apple announced commercial partnerships with a broad set of publishers — Associated Press, The Atlantic, ABC, Axios, BBC, CNN, Condé Nast, The Guardian, The Washington Post, USA Today Co. and many more — to feed past and real-time reporting into Siri AI's world-knowledge answers. Responses will carry links back to the referenced source. Siri AI remains in beta on iOS/iPadOS/macOS 27.2 in six languages, is unavailable in the EU, and Techmeme reports Apple will pay publishers from a pool based on how much of their content is used.

**Why it matters:** It's a licensing-shaped answer to the "where do agents get fresh, trustworthy facts" problem — and a template other assistants may copy as grounding content becomes a paid input rather than a free scrape.

- Source: Apple Newsroom, "Apple partners with news organisations to expand access to news content in Siri AI responses" (2026-11-30) — https://www.apple.com/uk/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/
- Source: Reuters, "Apple taps news publishers to power responses from Siri AI" (2026-11-30) — https://www.reuters.com/business/retail-consumer/apple-taps-news-publishers-power-responses-siri-ai-2026-11-30/

**Also noted**
- StepFun claimed the stealth model "HungerG" (free on OpenCode/Qoder) as an early test build of Step 5; chairman Yin Qi says it shares Step 5 Preview's architecture but no release date, price, licence or benchmarks were given. Teaser, not a release. (Sulat AI, 2026-11-30 — https://news.sulat.com/2026/11/30/stepfun-hungerg/)
- Google's internal roadmap to turn Search into a proactive "personal knowledge agent" that acts for users was detailed in a Business Insider exclusive (2026-11-30) — see just-missed footnote.

## Just missed the window
- Business Insider's scoop on Google's "personal knowledge agent" roadmap for Search (published 05:45 ET, ~75 minutes before this window opened) — an interesting agent-strategy read, but out of window and not previously footnoted. https://www.businessinsider.com/google-search-ai-personal-knowledge-agent-vision-2026-11

## Coverage notes
- **Verified in-window items:** 7 substantive (Anthropic pacing essay; Nvidia compliance escalation; UK DWP "AI-enabled" attack; Granite Docling V2; wtable-lm weights-as-code; Apple–publisher Siri grounding; in-window engine housekeeping) plus 2 one-liners/footnotes.
- **Sources:** Anthropic lead read in full across CNBC, TechCrunch and THE DECODER; Granite Docling V2 read in full at the Hugging Face technical post and a second independent write-up; wtable-lm read in full at HN and Tech Bytes; Nvidia read in full via Reuters/TechCrunch/press release; Apple via Apple Newsroom. Discovery spanned release trackers (LM Market Cap, No Code MBA, thehype), Techmeme river, Hacker News' timestamped river, targeted multi-angle searches and the GitHub commit APIs.
- **Dedupe gate:** Roughly 12 candidates were suppressed as already reported or already-footnoted — Bel-0, AWS Quick Docs/Sheets/Slides, SageMaker AI optimizer, Malama-1B and the 11:30 engine wave (all 07:00 fire today); the Cryptography Incident Review Group and Aaronson crypto thread (11/26 & 11/29); the Jensen Huang reinstatement/testimony saga; Trump's "Super Intelligence" push; LA schools disabling Google AI summaries; the Claude-sabotage claims; and the Nvidia board-overhaul chatter. Two near-misses (ByteDance Seed Audio 1.5, dated Nov 30 but with no ET timestamp that could be pinned to this window) were excluded rather than padded in.
- **Dead ends / limitations:** web_search (DuckDuckGo) failed intermittently; Reuters direct fetches are auth-walled but were corroborated via primary press releases and other outlets; the Reddit anonymous lane was dead this fire (rate-limit → 404), so community-color came from the HN river instead. No result padded the report.
