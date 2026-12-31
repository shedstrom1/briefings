# AI News Briefing — December 30, 2026, catch-up retry

Window: December 30, 2026, 07:01 EST → December 30, 2026, 19:51 EST. The previous completed fire was 07:00 (its report ended at 07:01); the 12:00 execution failed as interrupted and the 17:00 fire had no run record. New items only; the underlying event date governs.

## TL;DR

- The New York Times reports that SpaceX engineers covertly used Anthropic models to train Grok for more than a year; Musk says access was restored after a “tainted data” dispute.
- inclusionAI released LLaDA3.0-Air-Preview open weights in-window: a 125B-class vision-language MoE with self-speculative decoding, MIT weights, and a roughly 233 GiB snapshot.
- Uni-Merge’s Embodied-9in1 checkpoint received official GGUF packages, while Uni-merge added InvSpec/PythaFold solvers and pre-merge audit tooling.
- US agencies named specific cryptographic algorithms for accelerated post-quantum migration; CISA added eight KEV entries, four of them PaperCut flaws.

## Models and local inference

**inclusionAI releases LLaDA3.0-Air-Preview with open weights**

Event date: the repository skeleton was created at 2026-12-30 08:16:34 UTC (03:16:34 EST), before this window. The qualifying release phase was the large-folder weights upload at 2026-12-30 13:37:20 UTC (08:37:20 EST), followed by model-card updates through 15:12:43 UTC (10:12:43 EST).

LLaDA3.0-Air-Preview is a vision-language model built on Ling-3.2-Air (124B-A5.5B MoE), with block-diffusion drafting and a single autoregressive verification pass rather than a separate draft model. The card reports Self-Spec end-to-end speedups of 3.27× on general tasks, 2.44× on agentic tasks and 2.58× on vision-language tasks, plus benchmark scores including 93.33 on AIME 2026, 86.11 on GPQA Diamond and 73.03 on Terminal-Bench 2.1; these are publisher-supplied results, not independent evaluations. The weights are released under MIT with third-party notices, and the full snapshot is about 233 GiB.

**Why it matters:** This is a substantial open-weight vision-language release with a new decoding approach, but it is a multi-GPU data-center model rather than a consumer-GPU release.

No quantized consumer-GPU package was included in the release card.

- Source: Hugging Face, LLaDA3.0-Air-Preview model card, December 30, 2026: https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview
- Source: Hugging Face commit history, initial commit 2026-12-30 08:16:34 UTC and weights upload 2026-12-30 13:37:20 UTC: https://huggingface.co/api/models/inclusionAI/LLaDA3.0-Air-Preview/commits/main
- Source: inclusionAI project page, LLaDA3.0-Air-Preview: https://www.inclusion-ai.org/LLaDA3.0/

**Uni-Merge Embodied-9in1 adds official GGUF packages**

Event date: official Q4_K_M and Q8_0 GGUF artifacts were added at 2026-12-30 13:14:40 UTC (08:14:40 EST) and 13:55:23 UTC (08:55:23 EST), with the model card updated at 13:55:31 UTC. The BF16 weight shards had been uploaded earlier at 08:21–10:19 UTC (03:21–05:19 EST), before this window; this is a packaging release, not a new base-model announcement.

The approximately 10B-parameter checkpoint merges nine screened multimodal specialists into Qwen3.5-9B using CalibFlow, without retraining. The card lists a 6.14 GiB Q4_K_M GGUF, a 9.12 GiB Q8_0 GGUF and an 875.6 MiB FP16 vision projector; its reported accuracy gains and held-out perplexity checks are self-published.

**Why it matters:** Official GGUF artifacts make the merged embodied-vision checkpoint more accessible to llama.cpp, Ollama and LM Studio workflows.

- Source: Hugging Face, Uni-Merge-Qwen3.5-9B-Embodied-9in1 model card: https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-9B-Embodied-9in1
- Source: Hugging Face commit history, Q4_K_M 2026-12-30 13:14:40 UTC and Q8_0 13:55:23 UTC: https://huggingface.co/api/models/inclusionAI/Uni-Merge-Qwen3.5-9B-Embodied-9in1/commits/main
- Source: GitHub, inclusionAI/Uni-merge toolkit: https://github.com/inclusionAI/Uni-merge

**Update on previously reported: Mistral 5 Flash receives a four-node Flare core**

Event date: the community package was created at 2026-12-30 22:24:39 UTC (17:24:39 EST), and its performance-card commit was made at 23:08:30 UTC (18:08:30 EST). Later weight uploads after the window ended were not counted.

This is an update on ledger entry `mistral-5-nemochonk`, not a new base-model release. The publisher describes a Flare runtime core for Mistral 5 Flash Preview (422B total/24.1B active), tensor-parallel across four GB10 nodes over RoCE, with a custom fork binary and a roughly 242 GiB final package. Reported single-run figures include 81 tokens/s for code generation, about 60 tokens/s for prose and about 3,750 tokens/s prefill for a 16,384-token prompt.

**Local inference:** Publisher measurements are single-run and not independently validated; the custom binary and RoCE topology are material deployment constraints.

- Source: Hugging Face API metadata, createdAt 2026-12-30 22:24:39 UTC: https://huggingface.co/api/models/ciprianv/nemochonk-flash-422b-a24b-flare-gb10-tp4
- Source: Hugging Face commit history, performance card 2026-12-30 23:08:30 UTC: https://huggingface.co/api/models/ciprianv/nemochonk-flash-422b-a24b-flare-gb10-tp4/commits/main
- Source: GitHub, `ciprianveg/gb10-hyperflare` branch `nemochonk-gb10-tp4`: https://github.com/ciprianveg/gb10-hyperflare/tree/nemochonk-gb10-tp4
- Source: Hugging Face, base Mistral 5 Flash Preview model card, initial release December 17: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview

### Also noted

- **NVIDIA adds a BF16 mmproj artifact to Nemotron 3.5 Bolt E2B** — Event date: commit `e665aaf` uploaded `mmproj-e2b-bf16.gguf` at 2026-12-30 21:54:31 UTC (16:54:31 EST), about 0.92 GiB. This is a new artifact on an existing repository, not a new base model; the card still describes text-only inputs, so multimodal behavior should be validated before relying on it. Source: https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB/commits/main

## Agent tools

**Uni-merge adds InvSpec/PythaFold solvers and pre-merge audit tooling**

Event date: commit `ee4d6a9` integrated InvSpec (RDR-8) and zero-Gram PythaFold at 2026-12-30 15:39:18 UTC (10:39:18 EST), changing 41 files. A later commit `a7df845` added a six-gate expert pre-merge audit skill, CLIs and solver router at 23:06:44 UTC (18:06:44 EST).

The toolkit supports training-free merging of dense and sparse-MoE LLM/MLLM checkpoints, including Qwen and Gemma families, with zero-copy hybrid loading and calibration workflows. The README advertises 19 solvers and performance claims such as 23–35× faster solves than `eigh`; those figures are publisher-supplied and were not independently benchmarked here.

**Why it matters:** The new solvers and audit gates target reproducibility, licensing review and resource-heavy merging in local model-building pipelines.

- Source: GitHub, commit `ee4d6a9`, InvSpec/PythaFold integration, 2026-12-30 15:39:18 UTC: https://github.com/inclusionAI/Uni-merge/commit/ee4d6a9936e7853b5d40c41509b6a93d788095d3
- Source: GitHub, commit `a7df845`, pre-merge audit skill and solver router, 2026-12-30 23:06:44 UTC: https://github.com/inclusionAI/Uni-merge/commit/a7df84543a0bdd92a4887f44e6de9dd1f5728cc3
- Source: GitHub, inclusionAI/Uni-merge README: https://github.com/inclusionAI/Uni-merge

## AI security and governance

**NYT: SpaceX covertly used Anthropic models to train Grok for over a year**

Event date: The New York Times published the report on December 30, updated at 1:35 p.m. ET; Techmeme’s river carried it at 10:45 a.m. ET, inside the window.

The Times says SpaceX and Tesla engineers were cut off from Anthropic models after Anthropic complained about their use, and that SpaceX engineers had used Claude and other models to improve Grok for more than a year, finding workarounds when access was restricted. Musk told Reuters that the dispute concerned “tainted data,” that access was restored within a few days, and that Tesla had signed a long-term agreement; Reuters notes that distillation is prohibited by the terms of service of most leading AI developers.

**Why it matters:** The report is a new allegation about cross-lab distillation and access enforcement, with direct implications for model provenance, terms-of-service enforcement and the SpaceX–Anthropic commercial relationship.

- Source: The New York Times, “How Elon Musk Copied Anthropic’s A.I. and Got Caught,” December 30, 2026, updated 1:35 p.m. ET: https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html
- Source: Reuters, “Musk says he cut off Anthropic at SpaceX, Tesla over ‘tainted data’ dispute,” December 30, 2026: https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/

**Anthropic says it foiled intrusion attempts similar to Google’s AI breach**

Event date: Reuters reported on December 30; Techmeme’s river carried the item at 2:05 p.m. ET, inside the window.

A source familiar with the matter said Anthropic detected and foiled attempts to break into its systems similar to those disclosed by Google, with no impact to source code, customer or employee data, models or model weights. Reuters could not establish whether the same actor was responsible for Google’s intrusion and the attempted break-in at Anthropic.

**Why it matters:** This is a separate attempted-intrusion report, not a repeat of Google’s already ledgered code theft; it reinforces the need for AI-lab counterintelligence and model-IP protection.

- Source: Reuters, “Anthropic saw unsuccessful hacking attempts around same time as Google AI breach, source says,” December 30, 2026: https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/
- Source: Bloomberg Law, “Anthropic Foiled Hacks Similar to Google AI Breach: Reuters”: https://news.bloomberglaw.com/ip-law/anthropic-foiled-hacks-similar-to-google-ai-breach-reuters

**Update on previously reported: US agencies name algorithms for accelerated PQC migration**

Event date: the ODNI, ONCD, NSA, CISA and NIST joint statement is dated December 30, 2026; Reuters reported it in-window at 5:30 p.m. ET (Techmeme river timestamp).

This is a material update on ledger entries `missed:NSA-CISA-ONCD-crypto-statement` and `joint-crypto-statement`, not a new threat assessment. The follow-up names DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and prime-field elliptic-curve cryptography other than P-384/P-521—including P-256 and Ed25519—for accelerated migration to NIST post-quantum standards. It calls for immediate mitigation of DSA, deprecated DH groups and pairing-based cryptography, while an administration official told Reuters that the new detail did not mean the threat had escalated since December 2.

**Why it matters:** The statement gives organizations a concrete migration priority list after months of speculation, affecting P-256-based web security, Ed25519 and legacy systems.

- Source: NSA/ODNI/ONCD/CISA/NIST, “USG Follow-Up Joint Statement on Post-Quantum Cryptography,” December 30, 2026: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/
- Source: Reuters, “After weeks of speculation, NSA identifies vulnerable cryptographic algorithms,” December 30, 2026: https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/

**CISA adds eight KEV entries; four are PaperCut updates**

Event date: CISA’s alert is dated December 30, 2026. The KEV JSON reports `catalogVersion: 2026.12.30`, `dateReleased: 2026-12-30T15:51:05Z` (10:51:05 EST), `count: 1882`, and eight entries with `dateAdded: 2026-12-30`.

The batch contains three Trellix HX Console CVEs (CVE-2026-13403, CVE-2026-107101, CVE-2026-107105), one Broadcom VMware vCenter CVE (CVE-2026-149566), and four PaperCut NG/MF CVEs (CVE-2026-94182, CVE-2026-160616, CVE-2026-160618, CVE-2026-160619). The PaperCut additions are a material update on ledger entry `papercut-ng-mf-ai-zero-day`; they are not four separate new briefing events. The other four additions are included here only to reconcile the single CISA batch.

**Why it matters:** The PaperCut entries extend the previously reported AI-assisted zero-day line into CISA’s KEV catalog, while the batch also adds Trellix and VMware remediation priorities.

- Source: CISA, “CISA Adds Eight Known Exploited Vulnerabilities to Catalog,” release date December 30, 2026: https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog
- Source: CISA KEV JSON, catalogVersion 2026.12.30, dateReleased 2026-12-30T15:51:05Z: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

### Also noted

- **DEATH BETS Act signed into law** — Event date: Politico reported the signing on December 30, 2026; Techmeme’s river timestamp was 12:05 p.m. ET, inside the window. The law prohibits CFTC-registered entities from listing prediction-market contracts tied to terrorism, assassination, war, US military operations or an individual’s death. Source: Politico, “Trump signs ban on prediction market death bets”: https://www.politico.com/news/2026/12/30/trump-signs-ban-on-prediction-market-death-bets-01231024

## Just missed the window

- **Redwood Research: “Could Chinese IP theft destroy the US AI lead?”** — The page’s `article:published_time` is 2026-12-30T01:59:35Z (December 29, 20:59:35 EST), before this window. The speculative analysis argues that stolen code, data pipelines and algorithmic secrets could let China catch up faster than weight theft alone; it is footnoted once as `missed:redwood-ip-theft-dec29`, not counted as a new item. Source: https://www.redwoodresearch.org/blog/could-chinese-ip-theft-destroy-the

## Coverage notes

The CISA item is one batch of eight CVEs, not eight separate report units; the footnote is excluded from the count.
- **Ledger dedupe:** 8 candidate events were suppressed as already reported: Google Gemini code theft (`google-gemini-code-exfiltration`), the February AI CEO hearing (`house-ai-ceo-hearing-feb9`), Umber Finch (`missed:anthropic-umber-finch-scanner` and its update), Ansible Galaxy (`missed:ansible-galaxy-breach` and its update), PaperCut (`papercut-ng-mf-ai-zero-day`), Mistral Vibe (`missed:mistral-vibe-november`), Ling-3.3-flash (`missed:ling-3-3-flash`), and Caixin/payment AI attacks (`missed:caixin-payment-ai-attacks`). Material updates on the NSA crypto saga, Mistral 5 NemoChonk and PaperCut were listed as updates rather than new items.
- **Notable exclusions:** Microsoft/Inflection’s 2027 prediction was re-covered by Reuters but Techmeme’s river placed the original post at 4:10 a.m. ET, before the window; the NEJM AI editorial was published December 23; the Apache Software Foundation notice concerned a December 8 incident and a December 21 notice; Futurism’s Meta article relied on legal documents unsealed earlier; Google’s Gemini code theft was already ledgered. Qwen-Image-3.5’s primary blog is date-only December 29 and no reliable original in-window timestamp was found, so it was not promoted. HN leads for MoltBunker and Reakpoint were not promoted because their pages did not provide a verifiable launch timestamp and their claims were self-published.
- **Release sweep:** No stable GA release was found in the GitHub release sweep for vLLM, SGLang, llama.cpp, Ollama, OpenClaw, Pydantic AI, OpenCode, CrewAI, Claude Code or Antigravity CLI. Automated prereleases (including llama.cpp b13833–b13844 and an OpenCode native preview) were excluded as news.
- **Retrieval limitations:** Reddit’s anonymous feed returned HTTP 404 for both doctor and search. Politico raw metadata returned 403 and its guessed RSS endpoints returned 404; the Politico item uses the fetched article plus Techmeme’s river timestamp. One Techmeme story deep link returned 404. The Hugging Face catalog sweep covered 300 recently modified records plus official-organization lists and is partial, not exhaustive; it contained numerous duplicate or low-quality repositories that were not promoted. No independent English-language outlet coverage was found for the LLaDA3.0-Air-Preview or Uni-Merge Embodied packaging items.
