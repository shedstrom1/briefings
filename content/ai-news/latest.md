# AI News Briefing — December 29, 2026, 12:00 ET fire

Window: December 29, 2026, 07:00–12:01 ET (12:00–17:01 UTC). New items only; previously reported events are excluded unless explicitly marked as an update.

## TL;DR

- Google/Alphabet disclosed that an attacker stole code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon from a standalone testing environment; Google reported no evidence of model tampering or access to customer, user, or training data.
- SimeronAI open-sourced three compact Marlin models and the `marlin-kv` library, including a 2.6 GB Marlin-4B with GGUF/Ollama support and vendor-reported 114.9 tok/s on Apple M4 Max.
- The incoming House Energy and Commerce Committee announced a February 9 AI-safety hearing with Dario Amodei, Sam Altman, Sundar Pichai, Mark Zuckerberg, and Elon Musk.
- Lusor shipped two mobile-agent CLI updates with new iOS/Android controls and permission-prompt hardening; FastAPI 0.170.3 landed a streaming-endpoint fix.
- Updates on previously footnoted events: Anthropic expanded its Umber Finch disclosure, and Lava published fuller technical details on the Ansible Galaxy breach.

## Models and local inference

**Marlin-4B, Marlin-9B, and Marlin-4B-Dory open weights**
Event date: December 29, 2026 — initial Hugging Face release commits at 15:11:54–55 UTC (10:11 ET); GitHub initial release push at 15:21 UTC (10:21 ET); HN launch at 15:45 UTC (10:45 ET).

SimeronAI open-sourced the `marlin-kv` PyTorch library and three models: Marlin-4B (2.6 GB Q4_K_M, with a 2.0 GB IQ3_M option), Marlin-9B (5.3 GB), and Marlin-4B-Dory. The vendor reports Marlin-4B at 114.9 tok/s on Apple M4 Max and a 66.0% six-exam average, compared with 63.9% for Gemma 3 12B and 63.4% for Mistral Small 24B in its own harness. Marlin-9B reports 62.1% on GPQA Diamond and 90.8% on HumanEval at 2.6× decode; Marlin-4B-Dory, trained only on NVIDIA Dory 2.0-4B outputs, reports MATH-500 rising from 21.4% to 70.0% and HumanEval from 81.7% to 88.4%. GGUFs, Ollama/llama.cpp instructions, a browser demo, and raw evaluation logs are included.

Why it matters: these are unusually small, fast local models with several runtime paths.

Local inference: direct relevance through Ollama, llama.cpp, LM Studio, PocketPal, and browser/Colab options.

Source: SimeronAI, “Marlin: Parameter-free recurrent KV memory for looped language models,” initial release, December 29, 2026 — https://github.com/simeronAI/marlin
Source: Hugging Face, Marlin-4B initial release commit, December 29, 2026, 15:11:54 UTC — https://huggingface.co/api/models/SimeronAI/Marlin-4B/commits/main
Source: Hugging Face, Marlin-9B initial release commit, December 29, 2026, 15:11:55 UTC — https://huggingface.co/api/models/SimeronAI/Marlin-9B/commits/main
Source: Hugging Face, Marlin-4B-Dory initial release commit, December 29, 2026, 15:11:55 UTC — https://huggingface.co/api/models/SimeronAI/Marlin-4B-Dory/commits/main
Source: Hacker News, “Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s,” December 29, 2026, 15:45:09 UTC — https://news.ycombinator.com/item?id=51105330
Source: r/ollama, “Marlin-4B (2.6 GB) runs in one line with Ollama,” December 29, 2026 — https://www.reddit.com/r/ollama/comments/1ywje7x/marlin4b_26_gb_runs_in_one_line_with_ollama/

## Agent tools

**Lusor v0.7.21–v0.7.22: mobile-agent CLI controls and permission hardening**
Event date: December 29, 2026 — v0.7.21 published at 14:07:51 UTC (09:07 ET); v0.7.22 published at 14:46:00 UTC (09:46 ET).

Lusor shipped two mobile-agent CLI releases. v0.7.21 adds iOS WebDriverAgent URL opening, an Omarchy plugin, Android popup capture, and Korean/Chinese/Japanese scrape fixes. v0.7.22 adds a Google Maps Android guide and CLI 0.2.11 with an Android permission-prompt typing guard, `lusor doctor --check-input`, Android `uiautomator dump --windows` popup capture, iOS WDA `POST /inputs/open_url`, faster synthesized iOS typing, host-side app-skill preloading, and CJK scrape fixes.

Why it matters: for teams using agents to operate real phones, these changes improve device control and reduce the chance of blind typing accepting a permission dialog. This is a tooling and security release, not a new model or a claim of benchmark improvement.

Local inference: relevant to local/real-device agent workflows; no model weights or GPU inference claim is involved.

Source: Lusor, v0.7.21 release, December 29, 2026, 14:07:51 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.21
Source: Lusor, v0.7.22 release, December 29, 2026, 14:46:00 UTC — https://github.com/lusor-ai/lusor/releases/tag/v0.7.22
Source: DevHunt Daily, “Lusor adds cloud iPhone and Android agents for mobile app automation,” December 29, 2026 (daily index; exact release times above) — https://devhunt.org/news/2026-12-29

**FastAPI 0.170.3: streaming-endpoint fix and coding-agent skill link**
Event date: December 29, 2026, 15:48:53 UTC (10:48:53 ET).

FastAPI 0.170.3 is a stable patch release fixing `Annotated` return types for streaming endpoints (PR #17065). Its release notes also link an official `library-skills` skill for coding agents; the PyPI metadata includes the `mcp` extra with `fastmcp-slim[server]>=4.2.11`.

Why it matters: a small but useful update for API teams exposing agent/MCP tooling. It is a bug fix, not a new MCP framework or a major feature release.

Source: FastAPI, “Release 0.170.3,” December 29, 2026, 15:48:53 UTC — https://github.com/fastapi/fastapi/releases/tag/0.170.3
Source: PyPI, FastAPI 0.170.3 metadata, December 29, 2026 — https://pypi.org/pypi/fastapi/0.170.3/json

## AI security and governance

**Google/Alphabet discloses Gemini 4 code theft from a testing environment**
Event date: intrusion on December 24–25, 2026; Alphabet’s Form 8-K and Google’s disclosure are dated December 29, 2026 (BleepingComputer 10:00 AM ET; Techmeme 9:52 AM ET).

Alphabet said an attacker exploited a vulnerability involving an employee credential to enter a standalone cloud testing environment and obtain copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon. Google blocked the attacker’s access and said there were no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. It also said it had seen no indication that the perpetrator accessed other models, including unreleased next-generation offerings. The 8-K does not identify the exploited vulnerability or how much code was stolen, and Google did not say whether AI tools were used in the attack.

Why it matters: this is a direct model-IP exfiltration disclosure, not just a generic cloud breach. It matters for model/code protection, anti-distillation controls, and incident response across AI labs; the lack of detail about the credential flaw limits independent assessment.

Source: Google, “Unauthorized exfiltration from a testing environment,” December 29, 2026 — https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
Source: Alphabet Inc., Form 8-K, Item 1.05, signed December 29, 2026 (earliest event reported December 24) — https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm
Source: BleepingComputer, “Google confirms hackers stole Gemini 4 AI model code in breach,” December 29, 2026, 10:00 AM ET — https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/

**House AI CEOs named for February 9 safety hearing**
Event date: December 29, 2026 — witness lineup announced (The Hill 11:05 AM ET; Time 11:19 AM ET; Bloomberg 11:03 AM EST).

Incoming House Energy and Commerce Committee chair Frank Pallone announced that Dario Amodei (Anthropic), Sam Altman (OpenAI), Sundar Pichai (Alphabet), Mark Zuckerberg (Meta), and Elon Musk (SpaceX) will testify on February 9. Pallone said Congress intends to establish “strong, enforceable guardrails” and hear directly from frontier AI leaders. The committee had previously noticed a hearing but had not announced this lineup; the five executives are expected to appear together for the first time.

Why it matters: this creates a concrete oversight forum for model safety, rogue agents, cybersecurity, and possible regulation as Democrats take control of Congress. It is a witness announcement, not a new law or a finding of wrongdoing.

Source: The Hill, “Altman, Musk, Zuckerberg to appear before House panel,” December 29, 2026, 11:05 AM ET — https://thehill.com/policy/technology/6305857-ai-ceos-to-testify-congress/
Source: CNBC, “House Democrats call Musk, Amodei, Altman, Zuckerberg to testify in February,” December 29, 2026 — https://www.cnbc.com/2026/12/29/house-democrats-ai-hearing-musk-altman-zuckerberg.html
Source: Time, “Democrats Set Blockbuster Hearing With Musk, Altman, Amodei, Zuckerberg Testifying,” December 29, 2026, 11:19 AM ET — https://time.com/article/2026/12/29/democrats-set-blockbuster-hearing-with-musk-altman-amodei-zuckerberg-testifying/
Source: Bloomberg, “Musk, Altman, Zuckerberg, Amodei to Testify at House AI Hearing,” December 29, 2026, 11:03 AM EST (updated 11:34 AM) — https://www.bloomberg.com/news/articles/2026-12-29/musk-altman-pichai-and-amodei-to-sit-for-house-ai-hearing

**Update on previously reported: Anthropic’s Umber Finch scanner**
Event date: original scanner/removal was December 28 (ledger `missed:anthropic-umber-finch-scanner`); new statement and reporting are December 29, 2026 (BleepingComputer 09:43 AM ET; Axios 11:50 AM ET).

Anthropic said the Umber Finch device-fingerprinting test ran from December 15–27 on fewer than 10% of Free, Pro, Max, and Ultra accounts. It collected device identifiers, hardware and OS details, VPN/proxy status, and other host information. The company said the code was broader than necessary, did not read chats, documents, or typed input, and is deleting collected data; similar functionality was disabled in iOS and Android apps. Addy Osmani apologized, and Axios reported that the tool could count key presses, check screen locks, and check Windows antivirus settings without an opt-out.

Why it matters: this is a material update to the previously footnoted scanner event: it expands the scope, data categories, mobile coverage, and company apology. It reinforces the need for explicit disclosure, data minimization, and user control around device telemetry.

Source: BleepingComputer, “Hidden Claude Code data collector used on less than 10% of users,” December 29, 2026, 09:43 AM ET — https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/
Source: Axios, “Claude users erupt over secret Anthropic tracking tool,” December 29, 2026, 11:50 AM ET (Techmeme timestamp) — https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool

**Update on previously reported: Ansible Galaxy full technical details**
Event date: attack on December 7; Lava discovery/report on December 26; Ansible confirmation on December 28; fuller technical details and reporting on December 29, 2026 (BleepingComputer 07:28 AM ET; SecurityWeek 08:00 AM ET).

Lava said attackers exploited a zero-day in Galaxy’s import worker and uploaded six collections within 16 minutes, exposing 31 Galaxy API tokens, 62 GitHub user tokens, the production database password, an AWS key pair, and other secrets. Logs counted 38,215 user accounts, 6,686 API tokens, and 20,432 linked GitHub accounts. Red Hat/Ansible kept Galaxy offline, rotated credentials, and invalidated sessions. StepSecurity found no malicious changes in 1,026 collection versions preserved in public mirrors, while cautioning that tampering cannot be ruled out.

Why it matters: this is a material update to the previously footnoted Ansible Galaxy breach: it adds concrete forensic counts and remediation guidance for CI/CD and AI infrastructure automation. Users should audit collections downloaded since December 7 and rotate GitHub/Galaxy credentials.

Source: Lava, “Lava Uncovers Breach of Ansible’s Official Registry,” December 28, 2026, updated December 29 with full technical details — https://lava.security/blog/ansible-galaxy-compromise
Source: Ansible Community Forum, “Galaxy.ansible.com currently down,” updated December 28, 2026, 14:20 UTC (original containment notice) — https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041
Source: BleepingComputer, “Red Hat takes Ansible Galaxy offline following security breach,” December 29, 2026, 07:28 AM ET — https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/
Source: SecurityWeek, “Red Hat Investigating Ansible Galaxy Hack,” December 29, 2026, 08:00 AM ET — https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/
Source: The Next Web, “Ansible Galaxy ‘will remain offline’ after breach,” December 28, 2026, 6:13 PM GMT (background/corroboration) — https://thenextweb.com/news/ansible-galaxy-breach-lava-security-red-hat-offline

## Coverage notes

- Verified count: 7 distinct events (5 new, 2 updates): 4 lead items (Marlin, Google disclosure, House hearing, Lusor), 1 also-noted release (FastAPI), and 2 updates (Umber Finch, Ansible Galaxy). No “Just missed the window” footnotes.
- Ledger dedupe: 3 ledger-matched candidates were suppressed as new items (the original Umber Finch removal, original Ansible Galaxy breach, and PaperCut NG/MF zero-day). Two were included only as updates under the exception (Umber Finch and Ansible Galaxy); no repeat missed footnotes.
- Pre-window exclusions checked: MAGI-2 weights (Hugging Face commit December 28, 15:57 UTC); LLaDA3.0-Live init models (December 29, 08:30 UTC = 03:30 ET); Kanti Tiny initial weights (December 27; `kanti-tiny.safetensors` last commit December 27); OpenCode v2.7.0 (08:51 UTC = 03:51 ET); OpenClaw v2026.12.23 (06:20 UTC = 01:20 ET); UI-TARS CVE-2026-81735 (Pluto December 28, CVE August 27, VulnCheck KEV December 26); PaperCut 26.0.8/25.0.15 (official release December 28, 23:00 UTC = 18:00 ET); Wyoming’s declaration (December 28); MiniMax’s cybersecurity announcement (Monday, December 28); Sony’s policy change (effective September 29).
- Release checks: no new stable vLLM, SGLang, Ollama, OpenClaw, ComfyUI, or Codex release was confirmed in-window. llama.cpp b13805 was a prerelease and was excluded. OpenCode v2.7.0 and FastAPI 0.170.2 were pre-window; FastAPI 0.170.3 is counted.
- HN-only launches without a dated primary in-window release were not promoted: Substate, MinefieldBench, Frisco, Notations, and Rupert. MinefieldBench is self-published and its benchmark claims lack independent corroboration.
- Indexes/outlets swept: Techmeme river, BleepingComputer, The Hacker News, SecurityWeek, HN Algolia, DevHunt, AF.net, BenchLM, The Open Weights, CISA advisories/KEV, Hugging Face official-org catalogs, GitHub releases, arXiv, and primary vendor pages.
- Coverage limitations: Reddit’s anonymous backend failed both doctor and fallback with HTTP 404. The SEC `/ix` URL failed once, but the alternate SEC Archives URL succeeded. One guessed THN URL returned 404; the actual search-returned URL was fetched. `kantiai.com` was blocked by the fetcher, so GitHub/Hugging Face primary pages were used instead.
