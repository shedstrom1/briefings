# AI News Briefing — Labs Confirm Crypto Flaws, MI6 Urges AI Hotlines

Window: 2026-12-05 07:00 → 12:33 EST (12:00 fire; previous-fire → now; new-items-only). All times ET.

**TL;DR**
- **Update:** Anthropic and OpenAI jointly confirmed that researchers testing *unreleased* models separately found weaknesses in internet cryptography; both pull their own post-quantum migration forward to H1 2027.
- UK MI6 chief Blaise Metreweli, speaking at the Doha Forum, urged West–China AI crisis hotlines and mandatory pre-release independent testing, warning of "broad, complex cyber disruption."
- No closed- or open-weight model and no new agent framework was first-disclosed inside the window — the only fresh tooling was inference-engine housekeeping and a small Show HN security demo.

## Models and local inference

No qualifying release. Every model tracker checked (LLM-Releases, llm-stats, Silicon AI News, The Open Weights) lists the newest dated entries as December 4 — Qwen4-35B-A3B, Tinsel Alpha and Nemotron 3.5 Bolt E2B — all from the prior fire's window and/or already in the reported ledger. The morning's heavy Qwen4 benchmark discussion is community re-coverage of that December 4 release, not a new event.

## Agent tools

No new agent framework or tooling was first-disclosed in-window. OpenAI's **mcpfs** (an Apache-2.0 Rust workspace that mounts MCP servers as a read-only Linux filesystem via FUSE or vhost-user virtio-fs) reached the HN front page at 08:06, but explainx and the repo history date the release to December 1. Mistral **Vibe** resurfaced at 10:38, but that product is the May 2026 Le Chat rebrand with a November desktop app. Both are out-of-window re-coverage, so neither is listed as a new item.

## AI security and governance

**Update on previously reported — Anthropic and OpenAI jointly confirm the crypto weaknesses and accelerate their own migration** (event date: December 5, 2026)
In a coordinated statement published by both labs, Anthropic and OpenAI confirmed that researchers testing unreleased models *separately* found weaknesses "in some of the cryptography that protects the internet." They stress the flaws are in the underlying mathematics, have always existed, pose no immediate public threat, and do not affect NIST post-quantum standards. The new, reportable element is the labs' own public confirmation and commitment: both are pulling migration of their systems from several years out to the **first half of 2027**, restricting access to the findings, tightening safeguards on capable models, and withholding methods and timelines. White House SI Force chair Jay Clayton said the administration coordinated with the companies. This updates the ledger's long-running PQC saga (PQC-8-company-pledge / NSA-CISA-ONCD-crypto-statement); it is not a fresh break.
Why it matters: the two labs move from "reported a disclosure" to named owners of the finding with a dated deadline for their own stacks — a concrete signal to defenders on how fast to run post-quantum migration. No local-inference impact; this is infrastructure and policy.
Sources: OpenAI, "Joint statement from OpenAI and Anthropic on recent advances in cryptography," Dec 5, 2026 — https://openai.com/index/joint-statement-recent-advances-cryptography/ ; Anthropic, "Joint statement from Anthropic and OpenAI on recent advances in cryptography," Dec 5, 2026 — https://www.anthropic.com/news/joint-statement-cryptography ; Unite.ai, Dec 5, 2026 — https://www.unite.ai/anthropic-and-openai-move-up-post-quantum-migration-after-ai-discoveries/ ; Techmeme river (12:35 PM) — https://www.techmeme.com/river

**MI6 chief calls for AI crisis hotlines with China and pre-release testing** (event date: December 5, 2026)
Speaking at the 24th Doha Forum, MI6 chief Blaise Metreweli said the world should expect "a period of broad, complex cyber disruption" as defenders race to patch AI-discovered vulnerabilities, and called for crisis hotlines and incident reporting between the West and China. She asked frontier developers — open-weight labs included — to open models to independent evaluators before release ("released models cannot be recalled … a one-way door"), put defenders first (the UK AISI gets roughly 0.004% of global AI spend), and keep a human at the decision point. She called recursive self-improvement "imminent" and welcomed the King's Dumfries House Principles published Friday.
Why it matters: it is a major intelligence service putting concrete, testable demands — pre-release eval access and hotlines — on the same agenda the labs are setting, and it ties directly to the week's AI-found crypto flaws. No local-inference angle.
Sources: The Next Web, "MI6 chief wants crisis hotlines with China and AI testing before release," Dec 5, 2026, 5:30 PM GMT (12:30 PM ET) — https://thenextweb.com/news/mi6-chief-ai-crisis-hotlines-china-testing-before-release ; Bloomberg via Techmeme (11:01 AM) — https://www.bloomberg.com/news/articles/2026-12-05/mi6-chief-urges-ai-crisis-hotlines-for-unprecedented-danger

## Also noted
- Inference-engine housekeeping inside the window: llama.cpp b13016 (11:19) and Ollama v0.40.22-rc0 (11:41); vLLM quiet. No human-tagged non-prerelease release. (GitHub releases.)
- Show HN, 07:51: "Post-quantum secure boot for the ESP32 and Pico 2" — a small self-published demo, in-window but unverified. https://github.com/microtun/microtun-boot

## Just missed the window
- OpenSSH switches ssh-keygen's default key from ed25519 to ECDSA NIST P-384 — OpenBSD commit dated Dec 3, mirrored to GitHub at 04:43 ET (pre-window); HN surge 07:51. https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8
- SGLang ships v1.0.0 — a non-prerelease 1.0, published Dec 4 17:25 ET (prior fire's window). https://github.com/sgl-project/sglang/releases
- OpenAI researcher Vie McCoy resigns over "permanent human disempowerment," to pursue Coevolution — X post dated Dec 4. https://x.com/viemccoy/status/2128999039001915859

## Coverage notes
Verified in-window items: **2** (1 update on a reported event + 1 new), both in AI security and governance; **0** new models and **0** new agent tools first-disclosed in the window. Ledger dedupe: roughly **17** candidates were suppressed as already reported or as out-of-window re-coverage (Qwen4-35B-A3B, MiniMax M4, FLUX 3.1/FLUNG-8B, MedGemma 2, Nemotron Bolt E2B, Tinsel Alpha, DoorDash breach, ARTEX/FBI autonomous-AI warning, NEXCOL Canada, the earlier PQC-pledge entries, Anthropic pacing/Kaplan, Gemini-4 distillation, OpenEMR exploitation, mcpfs, Mistral Vibe, exotic-four-spheres, OpenHands breach). No repeat "Just missed" footnote was reused; items above are footnoted for the first time. Dead ends logged, not chased: the Reddit lane (both `search.rss` and `sub .rss` returned 404 on the anonymous Atom backend) and the Bloomberg/India Today article fetches (paywall/TLS failures) — corroborated via TNW and Techmeme instead. Window anchored once from the helper at 12:33; not re-stretched after the clock advanced.
