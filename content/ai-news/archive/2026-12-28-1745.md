# AI News Briefing — 2026-12-28 17:00 EST

**Window:** 2026-12-28 12:00–17:00 EST (17:00–22:00 UTC), anchored to the 17:00 ET fire. New items only; updates on previously reported events are labeled.

## TL;DR

- **NVIDIA's Dory2.0-4B is now available as an official NVFP4 GGUF package** (~4.64 GB, up to 256K context), a small-footprint local-inference option; engine support is still via PR/branch until upstream merges.
- **AWS launched Bedrock Managed Agents for OpenAI (preview)** in four regions, and **WEX disclosed a production MCP gateway** handling about 14.2 million requests and 994,000 tool calls across nearly 6,500 staff and agents.
- **Reflection reports Beam 1.0 FP8/NVFP4 serving the full 1M-token context on four B300 GPUs instead of eight in BF16**; this is an update on the previously reported Beam/NVFP4 engine work, with new benchmark numbers.
- **RedClaw v0.1.0** and the **Aligned Institute's OWASP LLM/NIST procurement kit** add practical agent red-teaming and AI-governance tooling.

## Models and local inference

**NVIDIA Dory2.0-4B NVFP4 GGUF — new official deployment artifact**  
Event date: 2026-12-28 (HF API `createdAt` 18:57:24 UTC). NVIDIA published the 4B looped hybrid GDP/attention model with Elastic Latent Recurrence and per-request loop counts from 1–4; the new GGUF package is the NVFP4 version for llama.cpp. The model card lists up to 256K context, last-loop KV caching, self-speculative decoding, and an OpenMDW-1.1 license. The base NVFP4 weights date to December 22, so this is a new packaging release, not a newly trained base model.
Source: Hugging Face model card, release date 2026-12-28 — https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF  
Source: Hugging Face API, `createdAt` 2026-12-28T18:57:24Z — https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF  
Source: NVIDIA blog, base-model background dated 2026-12-22 — https://research.nvidia.com/labs/nemotron/dory2.0/

**Update on previously reported Beam 1.0/NVFP4 engine work (Dec. 5 ledger): Reflection publishes inference-efficiency results**  
Event date: 2026-12-28. Reflection says its open FP8 and NVFP4 Beam 1.0 checkpoints serve the full 1 million-token context on four NVIDIA B300 GPUs, versus eight for BF16; weights fall from 934 GiB to 469 GiB (FP8) and about 274 GiB (NVFP4), with median benchmark retention of 99.93% and 98.98% across 22 benchmarks. Reflection also reports a DFlash2 speculative drafter giving 1.96–3.03x faster single-request decoding and engine-specific gains in SGLang, vLLM, and TokenSpeed. These are Reflection's own measurements, not independent reproductions. **Local inference:** the result is about serving efficiency on large NVIDIA systems, not a consumer-GPU model release.  
Source: Reflection AI, “Serving Beam 1.0 inference efficiency,” 2026-12-28 — https://reflection.ai/blog/beam-inference-efficiency  
Source: MLQ.ai, 2026-12-28 21:21 UTC — https://mlq.ai/news/reflection-says-beam-10-now-serves-its-1m-context-on-half-the-gpus/

**Update on previously reported Kintsugi2 (Dec. 26 ledger): new community GGUF quantizations**  
Event date: 2026-12-28 (HF API `createdAt` 21:19:38 UTC). mradermacher published Q2_K (25.7 GB), Q4_K_S (35.3 GB), and Q8_0 (60.4 GB) GGUF packages for the Kintsugi2-35B-A3B multimodal MoE, plus multimodal projectors. This is a new deployment option on the already-reported base model, not a new base-model release.
Source: Hugging Face model page, 2026-12-28 — https://huggingface.co/mradermacher/Kintsugi2-35B-A3B-GGUF  
Source: Hugging Face API, `createdAt` 2026-12-28T21:19:38Z — https://huggingface.co/api/models/mradermacher/Kintsugi2-35B-A3B-GGUF

**Also noted — in-window inference-engine merges**  
Event dates: 2026-12-28. vLLM #77578 merged NIXL pull-based partial DCP at 17:18:59 UTC; SGLang #62575 added a single-GPU BF16 MAGI-2 recipe at 19:42:18 UTC and #62327 added W4A16_NVFP4 dispatch at 18:57:39 UTC; llama.cpp #35945 added a Vulkan FP8 KV “lightning indexer” at 21:47:48 UTC. These are separate from the earlier MiniCPM-o and engine merges already in the ledger.  
Source: vLLM PR #77578 — https://github.com/vllm-project/vllm/pull/77578  
Source: SGLang PR #62575 — https://github.com/sgl-project/sglang/pull/62575  
Source: SGLang PR #62327 — https://github.com/sgl-project/sglang/pull/62327  
Source: llama.cpp PR #35945 — https://github.com/ggml-org/llama.cpp/pull/35945

## Agent tools

**AWS launches Bedrock Managed Agents for OpenAI (preview)**  
Event date: 2026-12-28 (AWS feed 17:08:11 UTC). BMA runs OpenAI's Codex agent loop as a managed Bedrock capability in us-east-1, us-east-2, us-west-2, and ap-south-1, with durable session state, context compaction, optional parallel subagents, reusable skills, and mid-turn steering/cancellation. It uses IAM/SigV4 rather than OpenAI API keys, supports remote MCP or customer-controlled execution, and has no additional BMA fee during preview; inference and attached AWS services are billed normally. **Why it matters:** it reduces the orchestration and identity plumbing needed to run long-running agents in AWS.  
Source: AWS Machine Learning Blog feed, 2026-12-28 17:08:11 UTC — https://aws.amazon.com/blogs/machine-learning/feed/  
Source: MLQ.ai, 2026-12-28 17:21 UTC — https://mlq.ai/news/aws-launches-bedrock-managed-agents-for-openai-in-4-regions/

**WEX and AWS disclose a production identity-aware MCP gateway on Bedrock AgentCore**  
Event date: 2026-12-28 (AWS feed 18:05:17 UTC). Nearly 6,500 WEX employees and internal agents route enterprise tool calls through 20+ domain gateways; in the 90 days ending December 1, production handled about 14.2 million MCP requests and 994,000 tool calls, including 691,000 tool calls in the final 30 days. WEX reports zero AgentCore gateway system errors, about 2.6% client-side errors, Okta/OIDC and on-behalf-of token exchange, Lambda identity-header stripping, Cedar policy evaluation, and per-user downstream credentials. **Why it matters:** it is a concrete production pattern for attributable agent actions in regulated environments.  
Source: AWS Machine Learning Blog feed, 2026-12-28 18:05:17 UTC — https://aws.amazon.com/blogs/machine-learning/feed/  
Source: MLQ.ai, 2026-12-28 20:41 UTC — https://mlq.ai/news/wex-logs-142m-mcp-requests-on-aws-bedrock-agentcore-across-6500-staff/

**OpenAI Codex Cloud adds live iPhone/iPad app previews**  
Event date: 2026-12-28 (9to5Mac 10:52 am PT / 18:52 UTC). Plus, Pro, and Business users with Codex Cloud access can describe an iOS app on desktop or mobile and interact with a browser-based preview alongside chat, without Xcode setup. The preview supports a subset of SwiftUI; compiling, signing, and installing a native app still requires a Mac with Xcode.  
Source: 9to5Mac, 2026-12-28 10:52 am PT — https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/  
Source: The Next Web, 2026-12-28 — https://thenextweb.com/news/openai-codex-cloud-iphone-apps-without-xcode  
Source: OpenAI community announcement — https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446

**Update on previously reported Pydantic AI development (Dec. 28 07:00/12:00 PR entries): v2.85.0 stable release**  
Event date: 2026-12-28 17:07:56 UTC. The release includes deferred capabilities/MCP skills, run-scoped state across compaction, subagent task control, Bedrock GPT-6.3 Astra support, Codex global instructions, and security fixes for sticky shared directories, tool limits, and git-push approval. It is a stable-release update on the already-ledgered Pydantic AI hardening work.  
Source: GitHub release v2.85.0, 2026-12-28 17:07:56 UTC — https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0

**Update on previously reported OpenClaw (v2026.12.20, Dec. 24 ledger): extended-stable v2026.11.35**  
Event date: 2026-12-28 20:28:40 UTC. This gateway-only extended-stable/LTS line carries critical security, reliability, and performance fixes plus new model support, including Claude Opus/Sonnet 5.6, Kimi Code K3.2 Flash, local Ollama fallback, and SQLite WAL avoidance on affected Docker Desktop/Mac bind mounts. It is not the latest 2026.12.x line.  
Source: GitHub release v2026.11.35, 2026-12-28 20:28:40 UTC — https://github.com/openclaw/openclaw/releases/tag/v2026.11.35

**AI-OFFICE v5.3.0 — “Make it prove it”**  
Event date: 2026-12-28 19:28:10 UTC. The release adds `/ai-office:run` with `--maxagents`, `--maxtotal`, and `--gate`, enforced by hooks for Claude Code, plus a plugin-marketplace install path. It fixes hook relative paths and the unowned `npx ai-office` package, and removes old hook commands and vendored skills.  
Source: GitHub release v5.3.0, 2026-12-28 19:28:10 UTC — https://github.com/SOCRAMbt/AI-OFFICE/releases/tag/v5.3.0

**Kalino v0.2.3 — Windows fix release**  
Event date: 2026-12-28 18:38:54 UTC. The open-source Skydive alternative fixes Windows listening stopping with OS error 997 and `kalino stop` failing; macOS/Linux behavior is unchanged from 0.2.2.  
Source: GitHub release v0.2.3, 2026-12-28 18:38:54 UTC — https://github.com/anycua/kalino/releases/tag/v0.2.3

**FastAPI 0.170.0 and 0.170.1**  
Event dates: 2026-12-28 17:03:34 UTC and 18:22:16 UTC. 0.170.0 adds automatic HEAD support for GET routes and PyPI release attestations; 0.170.1 fixes Content-Length for 205 Reset Content responses. Both releases also point to FastAPI's official coding-agent skill.  
Source: GitHub release 0.170.0 — https://github.com/fastapi/fastapi/releases/tag/0.170.0  
Source: GitHub release 0.170.1 — https://github.com/fastapi/fastapi/releases/tag/0.170.1

## AI security and governance

**RedClaw v0.1.0 — the red team for AI agents**  
Event date: 2026-12-28 19:24:06 UTC. The first public release is an AGPL-3.0 AI-native pentesting engine for agent systems, covering direct/indirect prompt injection, data exfiltration, tool misuse, memory poisoning, agent-to-agent attacks, and transaction abuse. It uses signed deny-by-default scopes, a kill switch, hash-chained evidence, and SAST/DAST/API/identity checks; the release notes describe proof-of-exploit canaries and an Ed25519-signed scope.  
Source: GitHub release v0.1.0, 2026-12-28 19:24:06 UTC — https://github.com/1clawAI/redclaw/releases/tag/v0.1.0  
Source: HN launch discussion, 2026-12-28 20:32:51 UTC — https://news.ycombinator.com/item?id=51093775

**Aligned Institute publishes an OWASP LLM v2.0 / NIST AI 600-1 vendor-procurement kit and CLI**  
Event date: 2026-12-28 (repo `createdAt` 17:55:25 UTC). The MIT-licensed, zero-dependency Python kit maps 30 controls across OWASP LLM Top 10 v2.0, MITRE ATLAS, NIST AI RMF 1.0/AI 600-1, and cyber-insurance/E&O requirements. It distinguishes VERIFIED_EMPIRICAL, SELF_ATTESTED, UNKNOWN, and FAIL statuses and scores self-attestation risk rather than treating checkbox compliance as proof. **Why it matters:** it gives CISOs, procurement teams, and underwriters a repeatable way to test vendor claims.  
Source: GitHub repository, created 2026-12-28T17:55:25Z — https://github.com/Aligned-Institute/owasp-llm-procurement-checklist

## Just missed the window (pre-window disclosures; not counted as new items)

- **Kinahan cartel / NVIDIA AI-chip allegation:** Extra.ie's original report was 2026-12-28 07:56 UTC (02:56 EST), before the window; Tom's Hardware later covered it at 17:35 UTC. Alleged bribery of a senior NVIDIA employee for AI chips remains an allegation, not a proven finding.  
  Source: Extra.ie, 2026-12-28 07:56 UTC — https://extra.ie/2026/12/28/news/kinahans-after-nvidia-ai-chips  
  Source: Tom's Hardware, later coverage — https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia
- **CXMT removed from the Pentagon Section 1260H list:** the Federal Register public-inspection document was filed at 13:45 UTC (08:45 EST), before the window, with publication scheduled for December 29; Reuters and TechPowerUp carried later coverage.  
  Source: Federal Register public inspection, filed 2026-12-28 13:45 UTC — https://www.federalregister.gov/public-inspection/2026-26493/removal-of-designated-chinese-military-company  
  Source: Reuters, later coverage — https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/
- **Anthropic removed the Claude Desktop “Umber Finch” device-inspection scanner:** BleepingComputer reported it at 10:23 am ET (15:23 UTC), before the window; the scanner had been described as collecting device information.  
  Source: BleepingComputer, 2026-12-28 10:23 am ET — https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- **Ansible Galaxy outage confirmed as a security incident:** the Ansible forum update was 14:20 UTC (09:20 EST), before the window; Lava says a zero-day was exploited on December 7 and reported to Red Hat on December 26. No affected collection or malicious update has been confirmed.  
  Source: MLQ.ai, 2026-12-28 18:41 UTC — https://mlq.ai/news/ansible-galaxy-outage-was-a-security-breach-via-a-zero-day-researchers-say/
- **Cursor partial outage began before the window:** the incident started at 13:53 UTC (08:53 EST) and affected the IDE, Cloud Agents, Automations, and Grok Bot; MLQ.ai's later article was 17:21 UTC. It is an ongoing/pre-window incident, not a new in-window disclosure.  
  Source: MLQ.ai, 2026-12-28 17:21 UTC — https://mlq.ai/news/cursor-suffers-major-outage-across-6-ide-and-grok-build-services/

## Coverage notes

- **Verified:** 14 event units — 10 new items and 4 updates on previously reported events (Beam, Kintsugi2, Pydantic AI, OpenClaw). The five “Just missed” footnotes are excluded from that count.
- **Ledger dedupe:** 14 candidates were suppressed as already reported, including repeat missed footnotes: Kintsugi2 base (Dec. 26), Beam/NVFP4 engine work (Dec. 5), OpenClaw v2026.12.20 (Dec. 24), Pydantic AI PR groups from Dec. 28 07:00/12:00, vLLM MiniCPM-o PR-76852, China draft AI law, Hinton open-weight ban, Mistral Vibe incident, Uni-Merge-Qwen4, NemoChonk, Agent-Venus, Muse Glimmer, and the Megaspeed entity-list update.
- **Excluded by event-date/prerelease rules:** OpenClaw beta.2/beta.3 and llama.cpp b13762/b13760 nightly tags; FastAPI 0.169.0 (Dec. 27); KVBits paper (Dec. 24); India MeitY consultation paper (Dec. 24); Vim GHSA-f7c2-f595-5frh (Dec. 27); and gpucc (repo created Dec. 25). THN and SecurityWeek feeds produced no additional verified in-window AI items after dedupe.
- **Retrieval limitations:** Reddit search/listing returned 404/429 and was not chased further; HN's epoch-filtered query returned zero records, so the broader HN river was used. Tom's Hardware traffic-light and Starlink article slugs could not be resolved after two retrieval attempts and were dropped under the two-strike rule.
