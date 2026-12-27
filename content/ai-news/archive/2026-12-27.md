# AI News Briefing — December 27, 2026, 07:00 ET

Window: 2026-12-26 17:00 EST → 2026-12-27 07:00 EST (previous fire → fire; new items only).

## TL;DR

- InclusionAI published an Apache-2.0 Uni-Merge Qwen4 checkpoint with BF16 and official GGUF weights, created inside the window.
- SK hynix began early mass production of 8-High 32GB HBM4E, with >16Gbps per pin and >20% better power efficiency than HBM4.
- Miser merged DLP and spend-control hardening in-window; this is a development update, not a tagged release.
- No additional new stable agent-framework release or AI governance item met the bar; CrewAI 1.15.55 was already footnoted, and several other leads were pre-window re-coverage.

## Models and local inference

**InclusionAI publishes an Apache-2.0 Uni-Merge Qwen4 checkpoint with BF16 and GGUF weights**

Event date: 2026-12-26 20:32 EST (Hugging Face `createdAt` 2026-12-27T01:32:28Z; GGUF repository 04:32:20Z).

InclusionAI published `Uni-Merge-Qwen4-35B-A3B-General-10in1`, a 56.8B-parameter BF16 checkpoint (the card rounds this to 57B) that fuses 10 Apache-2.0 specialists from Qwen4-35B-A3B using CalibFlow, with zero retraining or inference overhead. The repository includes official Q8_0 (55.33 GiB) and Q4_K_M (41.10 GiB) GGUF weights plus an 857.6 MiB vision projector. Publisher-reported gains include SecEval 60.6→78.0, C-Eval 59.8→76.1 and MATH-500 79.6→83.0; these figures were not independently reproduced.

**Why it matters:** A training-free merge packages multiple specialist capabilities into one openly licensed checkpoint, and the official GGUF files make local deployment more practical.

Sources:
- Hugging Face model card, 2026-12-27; API `createdAt` 2026-12-27T01:32:28Z — https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1
- Hugging Face API metadata and file list — https://huggingface.co/api/models/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1
- InclusionAI Uni-merge collection/project — https://huggingface.co/collections/inclusionAI/uni-merge and https://www.inclusion-ai.org/Uni-merge/
- CalibFlow paper, submitted 2026-12-23 (method background) — https://arxiv.org/abs/2612.38977

**SK hynix begins early mass production of 8-High 32GB HBM4E**

Event date: 2026-12-26 18:55 EST (Financial News timestamp 2026-12-27 08:55:26 KST; SK hynix newsroom dated Dec27).

SK hynix completed HBM4E and started mass production of the 8-High 32GB stack for qualification with global customers. The product exceeds 16Gbps per pin and improves power efficiency by more than 20% over HBM4, using 1c 10nm-class DRAM, a 12nm base die and Advanced MR-MUF. SK hynix moved production ahead of schedule as demand shifted toward 32GB 8-High products.

**Why it matters:** Early volume HBM4E supply affects AI accelerator performance, power and memory availability.

Sources:
- SK hynix Newsroom, December 27, 2026 — https://news.skhynix.com/en/mass-production-hbm4e/
- Financial News, input 2026-12-27 08:55:26 (KST) — https://en.fnnews.com/news/202612270847156633

## Agent tools

**Also noted: Miser hardens DLP and spend controls (development, not a release)**

Event date: 2026-12-27 01:20–02:13 EST (GitHub commits 06:20:04Z and 07:13:33Z).

Miser merged changes to reserve conservatively for capped chat requests, settle against reported usage, meter the Jev classifier and expose judge status. It also added an opt-in bounded queue for large DLP input scans and waits for a verdict before forwarding in enforce mode. No tagged release was published; the earlier PDF attachment/OCR merges were pre-window and are excluded.

**Why it matters:** These are gateway-level controls for self-hosted AI agents, relevant to secret leakage, cost governance and safe local inference.

Sources:
- GitHub commit `f565532`, 2026-12-27T06:20:04Z — https://github.com/rShetty/miser/commit/f565532722342d404f5042e7202c34650c2f3909
- GitHub commit `da56fa0`, 2026-12-27T07:13:33Z — https://github.com/rShetty/miser/commit/da56fa07642150b4d31f1c968b6629118402b12f
- Community discovery: HN Algolia item 51071605, 2026-12-27T08:05:41Z — https://hn.algolia.com/api/v1/items/51071605

## AI security and governance

No new in-window policy, incident or governance item met the verification bar.

**Just missed the window — Caixin report on AI-assisted payment-account intrusions**

Event date: original report 2026-12-26 23:11 Beijing (10:11 EST), before the window; the latest attacks occurred on the night of Dec24.

Caixin reported that 50+ third-party payment institutions had settlement accounts on bank-enterprise direct-connect ports intruded using AI tools, with one company losing several million yuan. Attackers exploited ERP/OA vulnerabilities, modified code and sent transfer instructions; most victims used Kingdee or Yonyou systems. In-window Reuters/MLQ coverage does not make the underlying event new.

**Why it matters:** The report describes AI-assisted intrusion into financial payment rails, but it is excluded from the new-item count because the original report and attacks predate the window.

Sources:
- NetEase syndication, 2026-12-26 23:11:04 Beijing — https://www.163.com/dy/article/LF42RUK105568W0A.html
- MLQ.ai, Dec27 8:14 AM — https://mlq.ai/news/hackers-reportedly-used-ai-to-break-into-50-plus-chinese-payment-firms/
- Reuters, Dec27 dateline — https://www.reuters.com/legal/government/ai-powered-hack-hits-over-50-chinese-payment-firms-caixin-reports-2026-12-27/

## Coverage notes

- Verified in-window events: 3 (one open-weight model release, one hardware announcement, one tooling development update). One pre-window footnote is not counted.
- Discovery: 40 leads/index entries reviewed across 20+ outlets/indexes, including Techmeme, Hugging Face, GitHub, HN Algolia, BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, CISA, The Register, TechPowerUp, VideoCardz, ServeTheHome, Tom's Hardware, FT, Reuters, MLQ, NetEase and FNNews. Reddit anonymous feeds returned 404; HN and other community lanes were walked.
- Ledger dedupe: 9 candidates suppressed as already reported, including repeat `missed:` footnotes.
- Dead ends: The Register's in-window HPC article could not be resolved (short ID 404; exact-headline search found no canonical URL). Several other leads were rejected because the underlying disclosure predated the window or because they were CI prereleases/tag-only tags. No independent outlet coverage was found for the Uni-Merge checkpoint; its benchmark figures are publisher-reported.
