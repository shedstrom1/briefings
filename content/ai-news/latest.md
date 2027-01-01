# AI News Briefing — New York RAISE Act Takes Effect

Window: 2026-12-31 17:00 EST → 2027-01-01 07:00 EST

- **New York's RAISE Act takes effect Jan 1**: frontier developers must report critical safety incidents within 72 hours and publish transparency reports; six large developers (Anthropic, Google, Meta, Microsoft, OpenAI, SpaceX) already registered, per Reuters/Hochul statement.
- **Anthropic audit pledge**: CTO Rahul Patil says Anthropic will audit data collection and vendor relationships after two privacy incidents, publish privacy principles, and cut unnecessary data collection.
- **Datadog partner-network breach resolved**: leaked employee credentials exposed a partner API key, organization settings and user contact info; Datadog says issue remediated, other customers unaffected.
- **Local inference engines keep shipping**: llama.cpp b13877–b13880, vLLM and SGLang main-branch commits, and five Ollama commits landed in-window (OpenCL/Adreno, KV-offload, SM120/SM110, MAGI-2 diffusion).

## AI security and governance

**New York RAISE Act takes effect — 72-hour critical-incident reporting**
Event date: Jan 1, 2027 (Reuters published ~06:30 EST, Jan 1)

Governor Kathy Hochul said frontier AI developers operating in New York must report critical safety incidents to a state agency within 72 hours and publish transparency reports when they release new or substantially different models. A critical incident is narrowly defined — theft/tampering with model weights causing death or injury, loss of control causing death or injury, harm from a catastrophic risk (death/serious injury of >50 people or >$1B damage), or a model deceiving its developer to evade controls. Developers above $500M annual revenue must publish safety frameworks and file quarterly catastrophic-risk assessments. Reuters lists Anthropic, Alphabet/Google, Meta, Microsoft, OpenAI and SpaceX as already registered. First-violation penalties reach $1M, later violations $3M.

Why it matters: This is the first US state regime forcing timely, public incident reporting from frontier labs, shifting from voluntary safety pledges to enforceable deadlines. CASRAI's Dec 31 analysis found the public list must include developer names, while incident reports and quarterly risk summaries stay exempt from public-records law — transparency on who filed, opacity on what happened.

Source: Reuters, "New York's AI safety law takes effect, requiring developers to report critical incidents within 72 hours", Jan 1, 2027 (published ~06:30 EST), https://www.reuters.com/legal/litigation/new-yorks-ai-safety-law-takes-effect-requiring-developers-report-critical-2027-01-01/
Source: CASRAI, "New York says four of 'big six' AI firms have registered under its safety law", Dec 31, 2026, https://casrai.org/news/new-york-raise-act-four-of-six-ai-firms-registered-list-names-january-2027/

**Anthropic pledges data/vender audit after two privacy incidents**
Event date: Jan 1, 2027 (Reuters published ~02:45 EST, Jan 1; Patil post Thursday Dec 31)

CTO Rahul Patil posted that Anthropic found mistakes reviewing user-privacy practices and anti-fraud systems, apologized for handling and delays in informing users, and will audit data collection practices and vendor relationships, publish privacy principles, eliminate unnecessary data collection and add staffing/infrastructure. Reuters frames it against Google's Gemini code theft and Mistral's separate incident this week.

Why it matters: A public audit commitment is a stronger signal than a vague apology — if Anthropic publishes vendor-review findings, it sets a template other labs may copy. The unspecified nature of the two incidents limits assessment until principles/findings appear.

Source: Reuters, "Anthropic to audit data practices, vendor ties after privacy incidents", Jan 1, 2027 (published ~02:45 EST), https://www.reuters.com/business/anthropic-audit-data-practices-vendor-ties-after-privacy-incidents-2027-01-01/

**Datadog resolves partner-network breach from leaked employee credentials**
Event date: Dec 31, 2026 (Reuters published ~18:45 EST, Dec 31; updated ~22:45 EST)

Datadog said an employee's leaked credentials led an unauthorized party to use a stored application key to access a partner's API keys, organization settings and user contact information via the Datadog Partner Network. The company said the issue was identified and remediated and other systems/customers remain unaffected; The Information first reported it from a partner security notice.

Why it matters: A single leaked credential reaching partner API keys shows why least-privilege, short-lived keys and partner-network segmentation matter — especially as AI agents multiply stored keys across vendors. No customer impact is claimed, but the partner exposure is the risk.

Source: Reuters, "Cybersecurity firm Datadog says partner network issue resolved after leaked employee credentials", Dec 31, 2026 (published ~18:45 EST), https://www.reuters.com/technology/hackers-breached-datadog-system-accessed-partner-data-information-reports-2026-12-31/

## Models and local inference

**Local inference engine wave: llama.cpp, vLLM, SGLang, Ollama**
Event date: Jan 1, 2027 (commits/releases 00:12–11:56 UTC, Jan 1 = 19:12–06:56 EST)

llama.cpp shipped b13877 (02:49 UTC), b13879 (03:09 UTC) and b13880 (04:15 UTC), including OpenCL Adreno q4_0 GEMM parent-buffer fix (#36357), per-topology graph arenas (#31156), UTF-8 kernel embedding (#36367) and GQA-2 flash-attention decode speedup (#36408). vLLM landed at least 10 main-branch commits in-window — KV-offload batching/backpressure fixes (#79362, #78797, #78591, #78508), SM110/Thor gating (#76913) and MRV2 CUDA-graph shape matching (#78041). SGLang landed at least 10 — MAGI-2 diffusion FP8 Ulysses fixes (#55917), Inkling-2 MXFP8 KV cache (#63369), SM120 CuTe-DSL BF16 GEMM (#63734) and Qwen3.5 fused Q/K norm kernel (#47779). Ollama added five commits including agent tool-result retention (#21166) and macOS Move-to-Applications upgrade fix (#21183). Pydantic AI had no in-window commits.

Local inference: Sources support practical local-inference relevance — llama.cpp OpenCL/Adreno and vLLM SM110/Thor gating, SGLang SM120/Inkling-2 MXFP8 paths. No new frontier open-weight release was verified in-window (Grok 5 / River-1-Base disclosures predate the window; see footnotes).

Source: GitHub, ggml-org/llama.cpp releases b13877/b13879/b13880, Jan 1, 2027, https://github.com/ggml-org/llama.cpp/releases
Source: GitHub, vllm-project/vllm commits since 2026-12-31T22:00Z, Jan 1, 2027, https://github.com/vllm-project/vllm/commits
Source: GitHub, sgl-project/sglang commits since 2026-12-31T22:00Z, Jan 1, 2027, https://github.com/sgl-project/sglang/commits
Source: GitHub, ollama/ollama commits since 2026-12-31T22:00Z, Jan 1, 2027, https://github.com/ollama/ollama/commits

## Just missed the window

- **Grok 5 beta** — Musk X post 01:01 UTC Dec 31 (20:01 EST Dec 30) preceded the window; SpaceXSI page dated Dec 31. https://spacexsi.com/news/grok-5
- **River-1-Base** — HF "Initial release" commit 12:30 UTC Dec 31 (07:30 EST), pre-window; license-only commits followed in-window. https://river.ai/river-1-base
- **Virginia cyber emergency** — Reuters published ~15:50 EST Dec 31, pre-window. https://www.reuters.com/legal/government/virginia-governor-declares-state-emergency-response-escalating-cyber-threats-2026-12-31/

## Coverage notes

Verified: 4 items (NY RAISE Act, Anthropic audit, Datadog breach, local-inference engine wave). Ledger dedupe: 2 candidates suppressed as already reported / pre-window — Agnes 3.1 Flash/Pro (ledger missed:agnes-3-1, Dec 31 12:23 fire) and Xing4.1-Flash (ledger missed:xing4-1-flash). Grok 5 / River-1-Base were not previously footnoted, so footnoted once here. Dead ends: CASRAI Dec 31 analyses were date-only with no time anchor for the 14-hour window; NSA joint-statement coverage was Dec 30 and already in the Dec 30 19:51 ledger. No new frontier open-weight release was verified in-window.
