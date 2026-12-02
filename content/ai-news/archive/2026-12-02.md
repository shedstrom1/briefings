# AI News Briefing — December 2, 2026 (07:00 ET)

**Window:** 2026-12-01 17:00 EST → 2026-12-02 07:00 EST (previous fire → now; new-items-only, event date anchors an item). This was an overnight sweep and it was genuinely thin: the day's headline launches all broke before 17:00 EST and are handled as footnotes, not re-listed.

**TL;DR**
- Jensen Huang conceded **under oath** that some Nvidia AI chips were diverted to China — reversing years of denials, after more than 11 hours of closed-door House questioning. (Update on a long-reported saga.)
- Z.ai opened the **GLM-5.4 API on December 2** at GLM-5.3 prices — 1,048,576-token context, no open weights confirmed. (Update on the November 23 release.)
- London's **Sones** launched a "multiplayer" personal agent that coordinates with another user's agent under per-user disclosure rules, alongside a roughly $1 million pre-seed.
- The **EU AI Act Article 50(2)** machine-readable marking grace period ends today for generative systems already on the EU market.

## AI security and governance

**Jensen Huang admits under oath that some Nvidia chips were diverted to China — a reversal (Update on previously reported)**
Event date: late December 1 / early December 2 ET. Rep. Gregory Meeks (D-N.Y.), ranking member on Foreign Affairs, said in a statement late Tuesday that Huang "admitted under oath that he now agrees that some NVIDIA chips had been diverted to China, which was not the case when he made prior statements denying diversion." That contradicts his prepared remarks, in which he said Nvidia had not sold to any customer he believed was diverting chips and that "Megaspeed did not divert chips to China, to the best of my knowledge." House China Select chair John Moolenaar said Huang "dropped his longstanding argument that chip smuggling is 'fake news.'" Secretary of State Marco Rubio said Nvidia will fully cooperate with any diversion investigation. Huang also acknowledged he regularly deletes text messages and committed to preserving them going forward.
**Why it matters:** This is a material change in position on the central question of the long-running Megaspeed/Huang saga — from categorical denial to under-oath concession — and it lands days after his reinstatement as CEO. It sharpens the case for the export-control legislation Moolenaar said Huang had begun to moderate his opposition to.
**Task relevance:** Governance and export-control enforcement, not a model release; no local-inference consequence.
Source: Bloomberg, "Huang Says Nvidia Chips Were Diverted to China, Reversing Denials," 2026-12-02 03:57 UTC (10:57 PM EST Dec 1) — https://www.bloomberg.com/news/articles/2026-12-02/jensen-huang-admits-nvidia-ai-chips-were-diverted-to-china
Source: CNBC, "Jensen Huang admitted that Nvidia chips had been diverted to China, lawmakers say," 2026-12-02 05:11 EST — https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-chips-china-testimony.html
Source: Bloomberg Law, "Huang Says Nvidia Chips Diverted to China, Reversing Denials," 2026-12-02 — https://news.bloomberglaw.com/artificial-intelligence/huang-says-nvidia-chips-diverted-to-china-reversing-denials-2

**EU AI Act Article 50(2) marking grace period expires today (December 2)**
Event date: December 2, 2026 — the deadline takes effect in-window. Generative AI systems placed on the EU market before August 2, 2026 lose the Digital Omnibus transitional window and must mark synthetic audio, image, video and text output in a machine-readable, "effective, interoperable, robust and reliable" format. The other Article 50 duties — chatbot disclosure, emotion-recognition notice, and deployer deepfake labeling — have carried no extension and have been enforceable since August 2. Non-compliance falls under the general penalty tier: up to €15 million or 3% of worldwide annual turnover. Signatories to the Transparency Code of Practice must stand up interoperable watermark detection by February 2, 2027.
**Why it matters:** The common misreading was that the Digital Omnibus paused Article 50 wholesale; it did not. Organizations that assumed the marking grace period also covered chatbot or deepfake disclosure have been out of compliance since August.
**Task relevance:** Governance/compliance milestone. No direct local-inference or connection.
Source: Cloud Security Alliance, "EU AI Act Watermarking Grace Period Ends December 2026," 2026-09-21 (deadline confirmed in-window) — https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-article50-watermarking-deadline/
Source: CASRAI, "EU AI Act: what applies from 2 December 2026," 2026-12-01 — https://casrai.org/news/eu-ai-act-2-december-2026-obligations-article-50
Source: AIToolsRecap, "AI News, 2 December 2026: Four Stories," 2026-12-02 — https://aitoolsrecap.com/Blog/ai-news-december-02-2026

## Models and local inference

**Z.ai opens the GLM-5.4 API at GLM-5.3 prices (Update on previously reported)**
Event date: December 2, 2026. The API for GLM-5.4 — first reported in these briefs on November 23 as a Loop Transformer flagship shipping on Z.ai's Coding Plan with "weights/API pending safety" — is now open on the Z.ai API platform at GLM-5.3 pricing. OpenRouter lists it at $0.40 per million input tokens and $2.464 per million output, with a 1,048,576-token context window and 131,072-token maximum output. No open-weight release is confirmed; the model remains API-only.
**Why it matters:** It resolves the open question from the November 23 launch about general API availability, at unchanged (GLM-5.3) rates.
Source: OpenRouter, "GLM 5.4 — API Pricing & Providers," in-window listing — https://openrouter.ai/z-ai/glm-5.4
Source: Z.ai developer docs, "GLM-5.4 Overview" — https://docs.z.ai/guides/llm/glm-5.4
Source: cellcog.ai, "GLM-5.4: API Now Open at GLM-5.3 Prices, What Is Confirmed," notes API opened 2026-12-02 — https://cellcog.ai/blog/glm-5-4/
Source: Hacker News, "GLM-5.4 API Now Available on Z.ai API Platform," 2026-12-02 ~02:00 EST — https://news.ycombinator.com/item?id=50726600

## Agent tools

**Sones launches a "multiplayer" personal agent that coordinates with other users' agents**
Event date: evening of December 1 / December 2 ET. London startup Sones (founders Max Derevy and Axel Talmet) launched a personal assistant that reaches users over iMessage, WhatsApp or phone, works across email and calendars, and — via a separate service — exchanges only permission-approved information with another user's agent so two people can plan together without handing over raw calendars or spending details. It raised a €920,600 (~$1 million) pre-seed led by Future Present, with Riverside Ventures and PayPal/Google/Databricks executives participating. Sones says the agent is free and has 10,000+ users, but did not say how many are active or have tried the shared-task feature; permission duration and disclosure review were not specified.
**Why it matters:** It is a concrete attempt at agent-to-agent coordination with per-user disclosure boundaries — the interoperability problem most personal-assistant launches sidestep. The unspecified permission semantics are the open risk.
**Task relevance:** Agent tooling
Source: EU-Startups, "Exclusive: London's Sones raises €920.6k and launches multiplayer personal AI agent," 2026-12-01 ~19:00 EST — https://www.eu-startups.com/2026/12/exclusive-londons-sones-raises-e920-6k-and-launches-multiplayer-personal-ai-agent-that-acts-on-users-behalf/
Source: Unite.AI, "Sones Launches a Personal AI Agent That Can Coordinate With Other Agents," 2026-12-02 — https://www.unite.ai/sones-personal-ai-agent-shared-tasks/
Source: Dealroom, "Sones raises €921,000 pre-Seed," 2026-12-02 — https://dealroom.co/news/177884-sones-raises-921-000-pre-seed-for-a-personal-ai-agent-that-acts-for-you/

## Also noted

- Troupekit, an open-source Rust framework for LLM agents that resume after a crash, surfaced on Hacker News in-window; self-published, unverified. Source: https://news.ycombinator.com/item?id=50726942 (2026-12-02 ~04:20 EST).

## Just missed the window

- AISI / NCSC "Zero Energy" cyber range: GPT-6 Astra and GPT-6.2 Astra solved the hardest simulated-network compromise with no planted path, and NCSC warned of "a major step change in AI's offensive cyber capability." Primary publications dated December 1 (pre-window); in-window re-posts do not pull it in. https://www.ncsc.gov.uk/sites/default/files/2026-12/A-major-step-change-in-AIs-offensive-cyber-capability-demands-a-response.pdf
- Microsoft FreeHand agent harness: arXiv paper (2612.02442) submitted 2026-12-01 18:59 UTC — about 13:59 EST, three hours before the window — beats first-party harnesses 11/11 at 49% lower cost. https://arxiv.org/abs/2612.02442
- Cerebras + NVIDIA multiyear disaggregated-inference collaboration (GB300 prefill, CS-3 decode, Dynamo/KVPortal): announced 2026-12-01 05:00 ET, pre-window. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference
- Artificial Analysis Safety Index (launches alongside an enterprise model-risk taxonomy with NVIDIA/Microsoft): dated 2026-12-01, pre-window. https://artificialanalysis.ai/articles/artificial-analysis-safety-index

## Coverage notes

- **Verified count: 4 qualifying items** (2 new items — Sones launch, EU marking deadline taking effect; 2 material updates on previously reported events — Huang diversion admission, GLM-5.4 API opening). Plus 1 also-noted and 4 "just missed" footnotes. Counting unit = underlying event, deduped across outlets. No new open-weight or local-inference model release occurred in-window.
- **Ledger dedupe: ~22 candidates suppressed as already reported**, including repeat coverage of Ergo, Kyber Galaxy, CellGemma, DR Tulu 2, Nemotron 4, Muse Charm, the re:Invent Garman keynote/AWS-Daybreak expansion, Apple Siri 94% limits, Docker Sandboxes CVE-2026-136998, and ~8 continuing-saga updates (Megaspeed/Huang, Anthropic S-1, crypto saga, NEXCOL/DWP). No prior "Just missed" footnote was repeated.
- **Dead ends:** Voxtral Transcribe 3 and HPE agentic-AI controls were confirmed as December 1 daytime disclosures and dropped; the AISI blog deep link 404'd (index confirmation used instead).
- **Index availability:** Reddit's anonymous feeds returned 404/429 and one aggregator (trckrai) was network-blocked; discovery leaned on Hacker News' timestamped river, four daily AI digests and multi-angle search. No item was included on a snippet alone.
