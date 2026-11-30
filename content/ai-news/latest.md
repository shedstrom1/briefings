# AI News Briefing — Monday, November 30, 2026 (07:00 EST)

**Window:** 2026-11-29 17:00 EST → 2026-11-30 07:00 EST (14-hour overnight sweep; new items only, deduped against the reported-item ledger).

## TL;DR

- **The first LLM that never sees your prompt went on public trial.** Belfort Labs released Bel-0, a research preview that runs an 8B Llama 3.1 entirely under fully homomorphic encryption on eight B200s — around 2 tokens/second and 600× the cost of plaintext inference.
- **AWS opened re:Invent with an agent-first office suite.** Quick Docs, Quick Sheets and Quick Slides let people and agents co-edit the same file, with hybrid on-device/cloud inference on upcoming HP AI PCs.
- **AWS also shipped SageMaker AI optimizer**, an agent that builds the eval set, ranks candidate models on one leaderboard, tunes the shortlisted ones and watches live traffic after deploy.
- **Overnight model/engine activity was housekeeping.** llama.cpp, vLLM and SGLang merged in-window kernel and recipe fixes; Ollama was quiet. No qualifying new open-weight model landed inside the window.

---

## Models and local inference

**llama.cpp, vLLM and SGLang ship overnight kernel and recipe fixes** — Event date: 2026-11-29/30 (in-window commits, 22:00 UTC → 12:00 UTC).
SGLang added MiniCPM5-15B-A2.5B support, Inkling-2-Mini on MI35x, ERNIE 5.5 serving and DSA dense prefill on SM120; Ollama had no in-window release.
**Local inference:** These are topology/kernel improvements, not a downloadable model; expect them in the next tagged engine releases.
Source: github.com/ggml-org/llama.cpp commit 81a22ceb, 2026-11-30 11:53 UTC — https://github.com/ggml-org/llama.cpp/commit/81a22ceb ; github.com/vllm-project/vllm commit 43b5a758, 2026-11-30 09:03 UTC — https://github.com/vllm-project/vllm/commit/43b5a758 ; github.com/sgl-project/sglang commit 4550d0d6, 2026-11-30 08:24 UTC — https://github.com/sgl-project/sglang/commit/4550d0d6

**A from-scratch 1B model, documented end to end (self-published)** — Event date: surfaced in-window via HN, 2026-11-30 02:01 UTC.
A developer posted a write-up of "Malama," a 1B-parameter model trained from scratch on ~100B tokens using the GLM tokenizer plus Kimi Delta Attention alongside full attention, followed by SFT and RL on coding problems with Qwen3-30B-A3B-generated reasoning traces. The author calls it deliberately undertrained and competitive only on HumanEval/MBPP for its size. The post's own date is not stated, so this is community-reported, not an independently dated launch.
**Why it matters:** Useful as a candid end-to-end training log — the finding that scraped EU-document text made the model worse is a concrete data-quality lesson.
**Local inference:** Trained on an 8×H100 box; not a deploy-oriented release.
Source: marginalintelligence.com, undated — https://www.marginalintelligence.com/posts/malama-model ; HN item 50694793, 2026-11-30 02:01 UTC — https://news.ycombinator.com/item?id=50694793

---

## Agent tools

**AWS launches Quick Docs, Sheets and Slides — an agent-first office suite** — Event date: 2026-11-30 (Amazon blog 2026-11-30; CNBC 03:01 EST).
At re:Invent, AWS added three AI-native productivity apps inside AWS Quick: documents, spreadsheets and presentations built so employees and agents edit the same file, with a distinct agent cursor, tracked edits, a knowledge graph and per-file changelog. Quick Sheets runs 500+ spreadsheet functions on an in-memory columnar engine. AWS also added a seven-industry catalog of specialized agents/plugins/connectors, a proactive assistant, voice mode and a Kiro coding integration; HP will ship native versions using hybrid inference that keeps routine work on-device and sends complex requests to the cloud. Quick Docs previews in December, Sheets and Slides in January 2027.
**Why it matters:** This is a direct challenge to Microsoft 365 and Google Workspace, and the first mainstream suite designed around agents as co-editors rather than bolt-on chat.
**Local inference:** The HP hybrid-inference path is the on-device hook — routine work runs locally, only hard requests go to cloud.
Source: aboutamazon.com, Jigar Thakkar, 2026-11-30 — https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work ; cnbc.com, Jordan Novet, 2026-11-30 03:01 EST — https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html

**AWS ships SageMaker AI optimizer, an agent that picks, tunes and monitors the model** — Event date: 2026-11-30.
An AI agent turns a described use case into evaluation criteria, builds a held-out test set, ranks candidates — including the team's current model — on one leaderboard, then runs prompt optimization, hyperparameter tuning, SFT, RFT or DPO until one meets quality/latency/cost targets. It spans Bedrock and SageMaker models, including open-weight Llama, Qwen and Gemma, and later scores live traffic for quality drift. It works from SageMaker Studio or Claude, Codex and Kiro, in US East and US West only; AWS claims "months to days" with no independent benchmark or stated pricing.
**Why it matters:** Putting the incumbent model and cheaper open-weight candidates on one scorecard is a practical way to decide whether self-hosting or switching actually pays.
**Local inference:** The leaderboard explicitly includes open-weight options, useful when comparing a self-hosted candidate against a hosted API.
Source: dailyaibrief.com, 2026-11-30 — https://dailyaibrief.com/news/aws-adds-agent-guided-model-optimization-to-sagemaker-ai-6Jm92bfO ; letsdatascience.com, 2026-11-30 — https://letsdatascience.com/news/amazon-sagemaker-ai-launches-agent-guided-optimizer-for-eval-72065965

---

## AI security and governance

**Bel-0: the first LLM that runs entirely on encrypted data, in public trial** — Event date: 2026-11-30 (Belfort press release; WIRED 03:00 ET). LEAD STORY.
Belgian startup Belfort Labs (spun out of KU Leuven's COSIC crypto lab) released a three-day research preview of Bel-0, which runs Meta's open-weight Llama 3.1 8B under fully homomorphic encryption on eight NVIDIA B200s. The client encrypts the prompt, all 32 transformer layers — including attention, feed-forward, normalization and next-token selection — compute on ciphertext, and only the client holds the decrypt key; the server never sees plaintext. Belfort reports 4.8 s to first token and ~1.7–2 tokens/s (about 70× slower than plaintext), a 513-token combined cap, no conversation memory, and cost roughly 600× (Wired) to 2,000× (Unite.AI) plaintext; next-token output differed from the float64 reference in 0.028% of 304,061 generated tokens. The preview uses one shared published evaluation key (~45 GB), so it is test-data-only, and per-user keys are a roadmap item. Bel-1/Bel-2 and custom FHE hardware are targets for 2029, not measured results.
**Why it matters:** It is the first working demonstration that a real transformer can do encrypted inference end to end — a third practical privacy path alongside local models and TEEs — but today's speed, cost and shared-key model make it a research milestone, not a production option.
**Local inference:** Johns Hopkins cryptographer Matthew Green frames FHE as complementary to, not a replacement for, locally hosted models; Belfort's own long-term bet is that encrypted cloud beats buying GPUs "for the basement," an unproven claim.
Source: belfortlabs.com press release, 2026-11-30 — https://belfortlabs.com/blog/bel-0 ; wired.com, Andy Greenberg, 2026-11-30 03:00 ET — https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ ; unite.ai, 2026-11-30 — https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/

**Also noted:** CVE-2026-138444 — CHGNet ≤0.4.2 insecure deserialization (CVSS 8.4, CWE-502): `CHGNet.from_file()` calls `torch.load(weights_only=False)`, so a crafted `.pth.tar` checkpoint executes code on load. A model-file supply-chain risk for anyone loading third-party science-model weights. (NVD published 11/29 without a time, so it cannot be placed inside this window with certainty — see coverage notes.) Source: nvd.nist.gov, 2026-11-29 — https://nvd.nist.gov/vuln/detail/CVE-2026-138444

---

## Just missed the window

- **China Telecom Xing4.1-Preview NVFP4** — an updated 285B/17B-active open-weight MoE checkpoint was re-covered on 30 Nov, but the HF repository's weight upload dates to 24 Nov and the only in-window commits are README edits (29 Nov 15:01 UTC, pre-window). The underlying disclosure predates the window, so it is not listed as a new item. Source: https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4 ; https://openmodelweights.com/news/china-telecom-xing41-preview-nvfp4-open-weights-20261130/

## Coverage notes

- **Verified items this run:** 4 full items (Bel-0; AWS Quick; SageMaker AI optimizer; engine roundup) plus 1 self-published community item (Malama) and 1 just-missed footnote. Every item's page was fetched and read; leading items (Bel-0, AWS Quick) were read in full and cross-checked against 2–4 independent sources.
- **Ledger dedupe:** ~9 candidates suppressed as already reported or out-of-window — chiefly the Cryptography Incident Review Group / Anthropic crypto result (already in the 11/29 17:00 entry; the "does not concern RSA" claim remains unconfirmed rumor, not a material development), Google Workspace MCP GA (24 Nov), Kenya ODPC AI guidance (signed 11 Nov), AISIN on-device AI SoC (2–5 Nov), AidenAI $32M Series A (22–24 Nov), the resurfaced 2025 Anthropic "long-running agent harnesses" post, the Claude Sonnet 4.5 retirement / Gemini ID reroute deprecation dates, and the ThreatAft weekly recap of prior-week items.
- **Unavailable lanes:** Reddit's anonymous feed (both `search.rss` and `sub .rss`) returned 404 — logged, not retried. HN, GitHub commit APIs, Techmeme, HF Daily Papers and six model-release trackers were reachable.
- **Thin-window caveat:** This is a Sunday-evening-to-Monday-morning window; no qualifying new closed- or open-weight model release or major security disclosure originated inside it. The report does not pad with re-covered stories.
