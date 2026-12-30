# AI News Briefing — December 29, 2026, 17:00 ET edition (catch-up retry)

Window: December 29, 2026, 12:01–20:06 ET (17:01 UTC–December 30, 01:06 UTC). This is a catch-up retry of the missed 17:00 edition, using the previous completed fire as the start. New items only; previously reported events are excluded unless explicitly marked as an update or footnote.

## TL;DR

- **Ouroboros released a 64GB STQ-2.25 community pack for Tencent Hy4.1-flash**, pairing a 50.29 GiB weight file with a 59.01 GiB Engram table for a 16GB Blackwell GPU plus 64GB system RAM. Its RTX 5080 results are self-reported, not independent validation or an official Tencent release.
- **LGTEAMai published Nano 1.4-Fast 1229**, a 594.3M-parameter English/Russian open-weight checkpoint with BF16 weights and F16, Q8_0 and Q4_K_M GGUFs under Apache-2.0.
- **Fiche launched** a MIT-licensed, self-hosted archive for AI chats and coding-agent sessions, with Docker Compose and Home Assistant deployment options and localhost-only defaults.
- **FastAPI 0.170.4 and Lusor v0.7.23–v0.7.27** landed stable API and mobile-agent reliability updates.

## Models and local inference

**Ouroboros releases a 64GB STQ-2.25 pack for Tencent Hy4.1-flash**

Event date: December 29, 2026 — Hugging Face repository initial commit at 22:58:20 UTC (17:58:20 ET); weight uploads at 23:03–23:04 UTC; benchmark/report commits through 00:48 UTC, all inside the window.

The community package contains `Ouroboros-Hy4.1-flash-64GB-STQ-2.25.basalt` (50.29 GiB) and `hy41-engram-e4m3.bin` (59.01 GiB) for the 220B-parameter Hy4.1-flash MoE. The model card reports 83.4 tok/s aggregate decode (86.8 warmed), a 110.2 tok/s structured peak and 2,081.6 tok/s for 16K prefill on an RTX 5080 16GB with 64GB DDR5 and split NVMe storage, with 0% SSD expert spill claimed. It also reports 80.40% top-1 agreement with BF16, mean KLD 0.40297, 90% on GPQA-Diamond and AIME 2026, and 80% on LiveCodeBench v6; these are community-reported measurements, not independent benchmark validation.

Why it matters: the pack demonstrates a host-RAM plus fast-NVMe tiering approach for running a very large MoE model on a 16GB GPU, but it requires the custom Nest-LLM/Basalt engine, 64GB system RAM and suitable SSDs. The quality trade-off is material: the report puts WikiText-2 perplexity at 1.1593× BF16, GPQA-Diamond 2.76 points below the cited BF16 reference and LiveCodeBench v6 3.05 points below it.

Local inference: directly relevant to 16GB Blackwell-class local inference with substantial host RAM and NVMe.

Source: Hugging Face, Ouroboros Hy4.1-flash 220B STQ-2.25 64GB model card and repository metadata, initial commit December 29, 2026, 22:58:20 UTC — https://huggingface.co/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB
Source: Hugging Face API, model metadata and commit history, December 29–30, 2026 — https://huggingface.co/api/models/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB and https://huggingface.co/api/models/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB/commits/main
Source: Ouroboros, Quantization Degradation Report, generated December 29, 2026, 23:04:41 UTC — https://huggingface.co/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB/raw/main/HY41_STQ225_DEGRADATION_REPORT.md
Source: Ouroboros, LiveCodeBench v6 report, generated December 30, 2026, 00:25:14 UTC — https://huggingface.co/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB/raw/main/HY41_STQ225_LCBV6_REPORT.md
Source: GitHub, Nest-LLM engine and hardware-recipe hub, December 2026 — https://github.com/ouroborosofficial/Nest-LLM

**LGTEAMai Nano 1.4-Fast 1229: compact bilingual open weights**

Event date: December 29, 2026 — base repository initial commit at 22:50:25 UTC (17:50:25 ET), weight upload at 23:00:13 UTC; GGUF repository initial commit at 22:57:37 UTC and file upload at 23:11:24 UTC.

Nano 1.4-Fast 1229 is a 594.3M-parameter LlamaForCausalLM checkpoint for English and Russian with an 8,192-token context and adaptive `<think>...</think>` reasoning, released under Apache-2.0. The BF16 safetensors file is about 1.19GB; the GGUF package includes F16 (1,137.4 MiB), Q8_0 (606.1 MiB) and Q4_K_M (440.6 MiB) files. The model card reports ARC-Easy 53.2%, ARC-Challenge 31.2%, HellaSwag 37.6%, PIQA 66.2%, SciQ 88.3%, Winogrande 53.4% and NMAC v1.0 60.0%; these metrics are self-reported, and training data, tokenizer internals and recipes are not disclosed.

Why it matters: this is a very small open-weight bilingual assistant with actual weights and several runtime formats, lowering the barrier for local experimentation. The benchmark improvements over the earlier Nano 1.4-Fast checkpoint need independent replication before they are used for production decisions.

Source: Hugging Face, LGTEAMai Nano 1.4-Fast 1229 model card, initial commit December 29, 2026, 22:50:25 UTC — https://huggingface.co/LGTEAMai/Nano-1.4-Fast-1229
Source: Hugging Face API, base model metadata and commits, December 29, 2026 — https://huggingface.co/api/models/LGTEAMai/Nano-1.4-Fast-1229 and https://huggingface.co/api/models/LGTEAMai/Nano-1.4-Fast-1229/commits/main
Source: Hugging Face, Nano 1.4-Fast 1229 GGUF package, initial commit December 29, 2026, 22:57:37 UTC — https://huggingface.co/LGTEAMai/Nano-1.4-Fast-1229-GGUF
Source: Hugging Face API, GGUF metadata and commits, December 29, 2026 — https://huggingface.co/api/models/LGTEAMai/Nano-1.4-Fast-1229-GGUF and https://huggingface.co/api/models/LGTEAMai/Nano-1.4-Fast-1229-GGUF/commits/main

## Agent tools

**Fiche: self-hosted archive for AI chats and coding agents**

Event date: December 29, 2026 — GitHub repository created at 19:39:31 UTC (14:39:31 ET); Show HN submission at 19:53:18 UTC (14:53:18 ET).

Fiche is a MIT-licensed, roughly 1,000-line Python and 700-line JavaScript application that imports exports from Claude, ChatGPT, Grok, DeepSeek, Gemini, Claude Code, Codex and pi into a local SQLite full-text-search archive. It offers Docker Compose and a Home Assistant app, keeps the archive on the user's machine, binds to localhost by default and makes no external requests. It preserves chats deleted at the provider and supports filtering by month, project, model, source and size; known limits include loose Gemini prompts, no Mistral importer and large tool outputs that are not searchable.

Why it matters: this addresses data portability and provider lock-in for agent users, particularly with Claude Code's 30-day session deletion. It is a local archive, not a security audit, and should not be exposed to the public internet without appropriate access controls.

Local inference: self-hosted on the user's own machine; no model weights or GPU inference benchmark is involved.

Source: GitHub, ameesme/fiche repository and metadata, created December 29, 2026, 19:39:31 UTC — https://github.com/ameesme/fiche
Source: Hacker News, “Show HN: Self-hosted archive for all your AI chats, instantly searchable,” December 29, 2026, 19:53:18 UTC — https://news.ycombinator.com/item?id=51108949
Source: Hacker News Algolia item API, story 51108949, created_at 2026-12-29T19:53:18Z — https://hn.algolia.com/api/v1/items/51108949

**FastAPI 0.170.4: PEP 695 dependency-alias fix**

Event date: December 29, 2026, 23:06:02 UTC (18:06:02 ET).

FastAPI 0.170.4 is a stable patch release fixing PEP 695 dependency aliases wrapped in `Annotated` (PR #17068). The release notes also link the official `library-skills` skill for coding agents; PyPI metadata requires Python 3.11 or newer and includes the MCP extra `fastmcp-slim[server]>=4.2.11`.

Why it matters: this is a small correctness fix for API schemas and agent tooling rather than a major framework feature. Teams using annotated dependency aliases should take the patch; there is no new model or local-inference claim.

Source: FastAPI, Release 0.170.4, December 29, 2026, 23:06:02 UTC — https://github.com/fastapi/fastapi/releases/tag/0.170.4
Source: PyPI, FastAPI 0.170.4 metadata, December 29, 2026 — https://pypi.org/pypi/fastapi/0.170.4/json

**Lusor v0.7.23–v0.7.27: mobile-agent reliability wave**

Event date: December 29, 2026 — v0.7.23 at 17:31:18 UTC, v0.7.24 at 18:01:35 UTC, v0.7.25 at 20:17:30 UTC, v0.7.26 at 22:16:27 UTC and v0.7.27 at 23:13:18 UTC (12:31–18:13 ET).

The five releases fix iOS chunked-typing duplication, Android targeted-fill overwrites, short iOS idle waits, dual-display screenshot and HID touch routing, snapshot continuity checks, long Android text chunking and live display-size queries. These are device-control reliability fixes for phone-cli and mobile agents, not model releases.

Why it matters: the changes reduce blind typing and wrong-display actions in real-device agent workflows. They are relevant to teams operating Android and iOS devices through agents, although they do not add a new model or GPU inference capability.

Source: Lusor v0.7.23, December 29, 2026, 17:31:18 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.23
Source: Lusor v0.7.24, December 29, 2026, 18:01:35 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.24
Source: Lusor v0.7.25, December 29, 2026, 20:17:30 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.25
Source: Lusor v0.7.26, December 29, 2026, 22:16:27 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.26
Source: Lusor v0.7.27, December 29, 2026, 23:13:18 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.27

## AI security and governance

**No new AI-specific security or governance event qualified as a new item in this window.**

The security coverage found was either already in the ledger or had an underlying disclosure/fix before the window. One infrastructure CVE is footnoted below rather than counted as a new event.

### Just missed the window

**CVE-2026-157840 “ConfusedTCP” — footnote only**

Event date: the CVE record's `datePublished` is December 29, 2026, 11:53:21 UTC (06:53:21 ET), before the window started. The detailed oss-security post is dated December 29, 19:01:59 UTC (14:01:59 ET), inside the window, but that later post does not pull the underlying event into the new-items brief. The upstream fix was in Linux 7.4 on December 20, with stable 7.3.11 and 6.18.71 also fixed; 6.12, 6.6 and 6.1 had no patch at disclosure.

ConfusedTCP is a remote, unauthenticated Linux IP/TCP type-confusion flaw that can cause kernel memory corruption and panic, with remote code execution demonstrated only under laboratory conditions. It is infrastructure security for Linux inference hosts, not an AI-model vulnerability; affected hosts should check vendor patch status and the published mitigations.

Source: Openwall oss-security, CVE-2026-157840 “ConfusedTCP,” Date header December 29, 2026, 14:01:59 -0500 — https://www.openwall.com/lists/oss-security/2026/12/29/9
Source: CVE Program, CVE-2026-157840 metadata, `datePublished` 2026-12-29T11:53:21.738Z — https://cveawg.mitre.org/api/cve/CVE-2026-157840
Source: CVE Record, CVE-2026-157840, updated December 29, 2026 — https://www.cve.org/CVERecord?id=CVE-2026-157840
Source: Daily CyberSecurity, independent corroboration, December 30, 2026 — https://securityonline.info/confusedtcp-cve-2026-157840-linux/

## Coverage notes

- Verified count: 5 distinct events (2 model/local-inference releases or packages and 3 agent-tooling releases), plus 1 “Just missed the window” footnote (ConfusedTCP), which is excluded from the qualifying count. No padding.
- Ledger dedupe: 5 event candidates were suppressed as already reported: Google/Gemini code exfiltration, the House AI CEO hearing, the Umber Finch scanner/update, the Ansible Galaxy breach/details and PaperCut NG/MF zero-day/patches. No previous `missed:` footnote was repeated; ConfusedTCP is the one new footnote added to the ledger.
- Pre-window and boundary exclusions checked: Moore Threads S180 (VideoCardz 07:28 GMT = 02:28 ET), Opus 5.6 data retention (December 21/22 changelog and December 24 reporting), Objective-See's December 28 Umber Finch analysis, the Langlands repository and verification page (created 06:10 UTC and updated 15:31 UTC), Learner-1 (December 22), Business Insider's European-provider story (10:30 UTC = 05:30 ET), the Signal podcast (December 17), and Livewire GHSA-cj62-77f8-5j8p (published 03:31 UTC; v4.4.14 released 02:40 UTC). ConfusedTCP is footnoted because its CVE publication preceded the window and its fix was December 20.
- Additional boundary checks: the Ciru Mistral 5 Nano CVQ repository's initial-release commit was 2026-12-30T01:08:14Z (20:08:14 ET), after the 20:06 ET window end, so repository creation alone did not qualify it. MiniCPM-o 5.5 and LLaDA3.0-Live had README-only changes in-window, not new weights. MPGek Parakeet was explicitly an unmodified copy of an existing export. `keptn` and `ciprianv` entries had no weight files.
- Stable-release checks found no new in-window vLLM, SGLang, Ollama, OpenClaw, ComfyUI or Codex release. llama.cpp b138xx builds were prereleases. OpenClaw v2026.12.23, OpenCode v2.7.0 and Pydantic AI v2.85.0 were pre-window.
- CISA KEV reconciliation: catalogVersion 2026.12.29, dateReleased 2026-12-29T17:48:43.0698Z, count 1874. The cached feed yielded 21 parsed records; visible `dateAdded=2026-12-29` entries were Validator, pluginsGLPI, GLPI and CAREL, with no AI-specific item promoted. SonicWall, Movable Type and Rocket Software were `dateAdded=2026-12-28`; ServiceNow AI Platform was 2026-12-22. The cache was partial, so this is not an exhaustive negative claim.
Reddit doctor and the JSON fallback both returned HTTP 404; no Reddit items were included.
- Dead ends and limitations: the FT follow-up on the Gemini code theft remained paywalled after two retrieval attempts and was not promoted. The Information smugglers URL returned unrelated content. AegisAgent's primary repository was not resolved. `lgteamai.xyz` was blocked, so the Hugging Face primary model card and API were used instead. The global Hugging Face catalog was noisy and paginated; community mirrors and quantizations were promoted only when a distinct in-window initial release and actual weight files were confirmed.
