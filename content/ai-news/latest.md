# AI News Briefing — Dec 11 2026: Kakao's on-device omnimodal drop · OpenAI's first China unit · the open-weight rules fight

**Window: 2026-12-10 17:00 → 2026-12-11 07:00 EST (overnight, 14 hours).** New items only — the event date anchors each entry, not article freshness. Deduped against the `reported.md` ledger; a thin overnight window produced few clean in-window disclosures, so this brief is deliberately lean rather than padded.

**TL;DR**
- Kakao open-sourced **Kanana-2-o-1.3b**, a ~1.53B on-device omnimodal model (text+image+audio → text) that ships with 4-bit and DFlash2 speculative-decoding checkpoints built for phones/edge.
- OpenAI established its **first wholly-owned mainland China subsidiary** — Aolian (Shanghai) Supply Chain Management — to support its consumer-hardware supply chain while ChatGPT stays unavailable in China.
- POLITICO obtained records of a **Sept 28 call where Nvidia and Microsoft lobbyists rallied Meta, Amazon, Palantir and SpaceXSI** to block new open-weight AI rules — just as Jensen Huang faces renewed congressional scrutiny.
- AI-infrastructure friction: India's **$200B+** data-center buildout faces a protest movement, and Texas grid operator ERCOT delayed **18 AI projects (~11 GW)** the same day Rowan paused a $4.2B Temple build.

## Models and local inference

**Kakao open-sources Kanana-2-o-1.3b, a ~1.53B on-device omnimodal model**
*Event date: 2026-12-11 (Hugging Face model card; Korean-media coverage lands Dec 10 evening EST).*
Kakao released the weights of Kanana-2-o-1.3b, a compact omnimodal model that takes text, images and audio together in a single request and answers in text. It totals ~1.53B parameters (1.29B LLM + 98.7M vision encoder + 122M audio encoder + projectors), handles Korean and English, and performs streaming speech-to-text/translation, multi-speaker ASR (up to 7 speakers / 20 minutes), and tool calling through the standard OpenAI `tools` interface. Kakao also shipped a 4-bit (w4a16) checkpoint at roughly a third of the memory plus a ~259M DFlash2 draft model for speculative decoding, under the KananaOpenLicense (commercial use with conditions). On Kakao's internal 52-item eval it beats Naver's HyperCLOVAX-SEED-Omni-8B on Korean image understanding (74.1) and Krafton's Raon-Speech-9B on Korean audio (65.6), and scores 93.36 on KoOCRBench.

**Why it matters:** This is exactly the priority profile — a small, open-weight, genuinely on-device model — and notably it ships with the local-inference toolchain baked in (w4a16 quantization + a DFlash2 draft for speculative decoding), a signal that edge/omnimodal models are getting the same inference optimizations as frontier ones.

**Local inference:** Runs on-device so data never leaves the phone; the w4a16 4-bit branch cuts memory to ~⅓ and the DFlash2 draft enables speculative decoding — the two practical knobs for running omnimodal models on constrained/local hardware.

Sources:
- Hugging Face — *kakaocorp/kanana-2-o-1.3b* model card, "2026-12-11: Released the kanana-2-o-1.3b model weights" — https://huggingface.co/kakaocorp/kanana-2-o-1.3b
- Daily AI Brief — "Kakao open-sources Kanana-2-o-1.3b, an on-device model for text, image and audio," Dec 11 — https://dailyaibrief.com/news/kakao-kanana-2-o-1-3b-on-device-omnimodal-open-source-nxqNk3Qv
- FNNews (Korea) — "Kakao Releases Lightweight Open-Source AI That Can See and Hear," Dec 11 — https://en.fnnews.com/news/202612110917598367

## Agent tools

**Rogo raises $400M Series E at $3.75B for AI agents on Wall Street**
*Event date: 2026-12-10 (announced Thursday; TechCrunch coverage 5:10 PM ET).*
Rogo, which builds AI agents for investment banks and asset managers, raised a $400M Series E at a $3.75B valuation co-led by Bessemer Venture Partners and General Catalyst, the company announced Thursday. It passes $100M ARR, and the round is nearly double the $2B Bloomberg reported in April (Kleiner Perkins' $160M Series D); Rogo says adoption accelerated after launching Felix, its AI agent for financial research, analysis, models, memos and diligence.

**Why it matters:** A signal that "AI agents for finance" is consolidating into a few well-capitalized platform vendors rather than point tools — $100M ARR eight months after a $2B round shows Wall Street moving from pilots to firmwide rollouts.

Sources:
- TechCrunch — "AI fintech Rogo hits $3.75B valuation 8 months after its last mega-raise," Dec 10 — https://techcrunch.com/2026/12/10/ai-fintech-rogo-hits-3-75b-valuation-8-months-after-its-last-mega-raise/
- Axios Pro — "Rogo raises $400M in Series E at a $3.75B valuation," Dec 10 — https://www.axios.com/pro/fintech-deals/2026/12/10/rogo-400-million-series-e

## AI security and governance

**OpenAI sets up its first wholly-owned mainland China subsidiary**
*Event date: 2026-12-11 (Caijing reported Friday; Reuters/Straits Times/TechNode Dec 11).*
OpenAI established Aolian (Shanghai) Supply Chain Management Co. Ltd., registered Oct 12 in Shanghai's free-trade zone with RMB 500,000 capital, wholly owned by OAI International, Inc. (OpenAI Group PBC), with VP of tax and trade Stephen Anthony Bonovich as legal representative. Its listed business scope covers supply-chain management, software development, industrial design and sales of electronics and machinery — a local corporate presence as OpenAI pushes into consumer hardware (it acquired Jony Ive's io Products for $6.5B in 2025 and has enlisted Luxshare to assemble a pocket AI device, per The Information). ChatGPT remains unavailable in mainland China.

**Why it matters:** It sharpens OpenAI's delicate China dual-track — building a China-based hardware supply chain while keeping ChatGPT out of China and publicly accusing Chinese labs (DeepSeek) of distilling its models. The entity is supply-chain/hardware, not a model release or a ChatGPT opening.

Sources:
- The Straits Times (Reuters) — "OpenAI sets up first mainland China subsidiary as it expands into consumer hardware," Dec 11 — https://www.straitstimes.com/business/companies-markets/openai-sets-up-first-mainland-china-subsidiary-as-it-expands-into-consumer-hardware
- TechNode — "OpenAI establishes first China subsidiary in Shanghai for supply chain and hardware business" (citing Caijing), Dec 11 — https://technode.com/2026/12/11/openai-establishes-first-china-subsidiary-in-shanghai-for-supply-chain-and-hardware-business/

**POLITICO: Inside Nvidia and Microsoft's fight against open-weight AI rules**
*Event date: 2026-12-10 (POLITICO "Decoded"; HN front page 10:02 PM ET Dec 10).*
POLITICO obtained records (transcripts and emails) of a Sept 28 call organized by Nvidia chief lobbyist Bruce Andrews and Microsoft government affairs lead Fred Humphries, with dozens of top tech lobbyists from Meta, Amazon, Palantir, SpaceXSI and others, all aimed at staving off new rules on open-weight AI. Andrews warned that Congress, the states and possibly the Trump administration will try to regulate open-weight models: "I do not think we are done with attempts to undercut open weights... There are companies with too much money on the line for this to just go away easily." The disclosure lands as Jensen Huang faces renewed congressional scrutiny after testifying to the Intelligence Committee this week.

**Why it matters:** It documents coordinated industry lobbying behind open-weight AI regulation at the exact moment the Nvidia 10-Q/investigations saga and the SAFE AI Act / open-weight KYC (TRACE Act) debates are live — and it shows Nvidia and Microsoft publicly at odds with the open-weight ecosystem they also serve. This deepens the ledger's Nvidia-10Q/Huang saga but is a distinct new disclosure.

Sources:
- POLITICO (Brendan Bordelon) — "'Too much money on the line': Inside Nvidia and Microsoft's fight against open-weight AI rules," Dec 10 — https://www.politico.com/news/2026/12/10/nvidia-microsoft-tech-execs-against-new-ai-rules-01203888
- Hacker News (community amplification, front page) — story 50848000 / discussion 50847856, Dec 10 — https://news.ycombinator.com/item?id=50848000

## Also noted
- **India's $200B+ AI data-center buildout faces protests** — Bloomberg (Dec 11, 2:05 AM ET): a growing protest movement in Thane and Visakhapatnam threatens the Amazon / Google / Reliance (Ambani) / Adani buildout. https://www.bloomberg.com/news/features/2026-12-11/budding-protests-risk-india-s-shot-at-being-ai-data-center-giant
- **Rowan paused a $4.2B Texas data-center build; ERCOT delayed 18 AI projects (~11 GW)** — per Bloomberg (Dec 10, 9:45 PM ET), Rowan Digital halted a 300 MW Temple project after a state-ordered grid audit (Gov. Abbott) delayed its connection; ERCOT delayed 18 AI-related projects the same day. https://letsdatascience.com/news/rowan-digital-pauses-texas-data-center-build-amid-grid-audit-74693669
- **Inference engines (local):** llama.cpp shipped three in-window CI builds — b13170 (RPC custom-ops server-crash fix #34302), b13171 (Vulkan LIGHTNING_INDEXER on non-fp16 devices #33937), b13186 (OpenCL q4_K gate/up GLU fix); no human-tagged release. Ollama's v0.40.22 GA tag is timestamped in-window (Dec 11 05:31 UTC) but was already logged in the Dec 9 ledger — deduped, not re-listed.

## Coverage notes
- **Verified:** 6 listed items (3 leads + 1 agent-tools + 2 also-noted infra) plus 1 engine-build composite line. Lead stories (Kakao, OpenAI Shanghai, Nvidia/Microsoft) were read in full; second sources are cited where coverage exists.
- **Ledger dedupe:** 15 candidates suppressed as already-reported via `reported.md` — Ollama v0.40.22 GA, Anthropic pretraining-misalignment (HN re-surface), USCYBERCOM breach, Gemini Transcribe 1/Live 1, Instinct standalone app, Meta Muse integrations, Meta Edits Plus, Google AI Ultra pilot, Nvidia B300 black-market, Amodei TIME Person of the Year, BFL–Mimic, Tacit Labs, Conduct, UK AISI drafts, Axios NSA-safety-offices. No repeat "Just missed" footnotes this run.
- **Out-of-window / not listed (event date precedes the window, or timing unverifiable):** F5 BIG-IP APM + AI Guardrails/AI Red Team zero-days (CVE-2026-145717, CVE-2026-144435) — disclosed Dec 9, CISA KEV Tue Dec 9, BleepingComputer re-covered Dec 11; Grafana O11y-1 Flash + Gavel-1 open-weight/decision models — Dec 10 press release, aggregators place it midday (pre-window); LlamaIndex OCRia-nano-1.5 (32M-parameter CPU OCR) — Dec 10, date-only timestamp; Jeff Klingner Google resignation — Business Insider Dec 10 1:22 PM ET (pre-window); Salesforce–Noma Security ~$1.6–1.7B talks — Calcalist/CTech Dec 10 midday (pre-window); Australia AI-fueled bank cyberattacks — NYT Dec 11 re-coverage of Dec 8–9 attacks.
- **Dead ends / low-confidence:** "Claude hid its thinking in a made-up language" (applescoop.org via HN) — unverified source, not pursued; "500 papers report randomly generated numbers as data" — meta-science, out of scope; GitHub "4,300 internal repos breached (May)" — non-AI security.
- **Indexes/lanes:** Techmeme river ✓, HN Algolia ✓, BleepingComputer ✓, GitHub releases atom ✓. **Reddit r/LocalLLaMA anonymous feed returned 404 this run (lane unavailable)** — logged as unavailable, not treated as a negative finding.
- Thin overnight window (14h): few clean in-window disclosures for the model / agent / security-governance scope; nothing was stretched across the boundary to fill it.