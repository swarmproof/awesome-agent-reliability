# RESEARCH — Annotated Field Survey (2026)

> The raw material for **awesome-agent-reliability**. Every candidate entry found via live web research, grouped by section, each with a URL, an honest note, a proposed tag, and a **keep / cut / hold** judgment against the quality bar (see `ARCHITECTURE.md §Inclusion criteria`).
>
> **Research window:** July 2026. **Method:** live web search + source inspection.
> **Tag legend:** `maintained` = actively developed software you can run today · `research` = paper, dataset, or standard (the artifact is knowledge, not a running tool) · `commercial` = product with a paid core (may have an OSS component).
> **Honesty note:** Swarm Proof's own tools (stampede, mockworld, mcp-probe, costbomb, exactly-once, agent-postmortems) are evaluated against the *same* bar as everyone else and tagged identically. Where a competitor is stronger, this survey says so.

---

## How to read the judgments

- **KEEP** — meets the bar: real, reachable, relevant, and adds something the section doesn't already have.
- **HOLD** — plausibly worthy but needs verification (activity, canonical URL, or de-duplication) before it ships.
- **CUT** — fails the bar: listicle/SEO page, dead/unmaintained, redundant, or not actually about agent *reliability*.

A recurring **CUT** class this cycle: the field is drowning in "Top N AI Agent Evaluation Frameworks 2026" SEO content farms (morphllm, futureagi, getmaxim, techsy, etc.). These are **not** entries — they are noise the list exists to replace. They are cited below only as evidence of what was surveyed, never as list entries.

---

## 1. Foundations
*Papers and writing that frame what "agent reliability" even means. Bias toward primary sources (arXiv, first-party engineering blogs) over commentary.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| Anthropic — *Building Effective Agents* | https://www.anthropic.com/research/building-effective-agents | `research` | The canonical "keep it simple, composable patterns over frameworks" piece (Dec 2024). Frames reliability as an architecture choice, not a bolt-on. Most-cited foundational read in the space. | **KEEP** |
| Anthropic — *Writing Tools for AI Agents* | https://www.anthropic.com/engineering/writing-tools-for-agents | `research` | Sep 2025. Argues the agent-computer interface (tool design) is where reliability is won or lost. Directly relevant; pairs with the above. | **KEEP** |
| *Why Do Multi-Agent LLM Systems Fail?* (MAST taxonomy) | https://arxiv.org/abs/2503.13657 · code: https://github.com/multi-agent-systems-failure-taxonomy/MAST · data: https://huggingface.co/datasets/mcemri/MAST-Data | `research` | NeurIPS 2025. 14 failure modes across 3 categories (specification, inter-agent misalignment, task verification) from 200+ traces / 7 frameworks. Reports 41–86.7% failure rates. The single best empirical taxonomy; ships with an annotated dataset. | **KEEP** |
| Microsoft AI Red Team — *Taxonomy of Failure Modes in Agentic AI Systems* | https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/Taxonomy-of-Failure-Modes-in-Agentic-AI-Systems-v2-0.pdf | `research` | Originally Apr 2025, updated Jun 2026 with a year of red-teaming. Security-flavored taxonomy (agent compromise, injection, impersonation, flow manipulation, memory poisoning). Complements MAST from the adversarial side. | **KEEP** |
| *Failure Modes in LLM Systems: A System-Level Taxonomy for Reliable AI Applications* | https://arxiv.org/abs/2511.19933 | `research` | Nov 2025. System-level (not just model-level) taxonomy — the right altitude for reliability engineering. | **KEEP** |
| *Characterizing Faults in Agentic AI: A Taxonomy of Types, Symptoms, and Root Causes* | https://arxiv.org/html/2603.06847v1 | `research` | Mar 2026. Symptom→root-cause mapping; useful for post-mortem writers. Slight overlap with MAST — keep both, note the difference (this one is fault-diagnosis oriented). | **KEEP** |
| *How Coding Agents Fail Their Users* (20,574 real sessions) | https://arxiv.org/pdf/2605.29442 | `research` | May 2026. Large-scale empirical study of developer–agent misalignment. Concrete, data-driven, domain-specific (coding agents). | **KEEP** |
| MIT AI Risk Repository | https://airisk.mit.edu | `research` | Living meta-database of AI risks with a taxonomy; also tracks incidents (see §8). Foundational reference for framing risk categories. | **KEEP** (cross-listed) |
| *Silent Failure in LLM Agent Systems: The Entropy Principle* | https://arxiv.org/pdf/2606.08162 | `research` | Jun 2026. Provocative framing (disorder as inevitable) but thinner empirical grounding than MAST. | **HOLD** — verify citations/reception before listing; risk of being a hot-take preprint. |
| *AgentRx: Diagnosing AI Agent Failures from Execution Trajectories* | https://arxiv.org/pdf/2602.02475 | `research` | Feb 2026. Trajectory-based diagnosis. Interesting but leans toward a specific method; may fit Evaluation better than Foundations. | **HOLD** |
| SSRN — *Why AI Agents Fail: A Taxonomy…* (Vadlamudi) | https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6572478 | `research` | Redundant with stronger peer-reviewed taxonomies (MAST, Microsoft). SSRN working paper, unclear review status. | **CUT** — redundant, weaker provenance. |

**Section verdict:** 8 KEEP, 2 HOLD, 1 CUT. Strong, primary-source-heavy foundation.

---

## 2. Evaluation
*Tools that test the **agent** — its outputs and its trajectory (the chain of reasoning + tool calls).*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| agentevals | https://github.com/langchain-ai/agentevals | `maintained` | LangChain's open evaluators for agent trajectories and final outputs; trajectory match (strict/unordered/subset/superset) + LLM-as-judge. Framework-agnostic. Already in current README. | **KEEP** |
| DeepEval | https://github.com/confident-ai/deepeval | `maintained` | Open-source "pytest for LLMs" — 30+ metrics incl. tool-call accuracy, task completion. OSS core; Confident AI is the paid platform. Tag the OSS repo `maintained`, note the commercial layer. | **KEEP** |
| Ragas | https://github.com/explodinggradients/ragas | `maintained` | Started as the RAG-eval standard; now ships agent metrics (Agent Goal Accuracy, Tool Call Accuracy). Experiments-first workflow. | **KEEP** |
| Arize Phoenix | https://github.com/Arize-ai/phoenix | `maintained` | OSS observability + eval built on OpenTelemetry/OpenInference; 50+ evaluators, full trace of the agent reasoning loop. Strong self-hostable option. Cross-cuts §6 (cost/obs). | **KEEP** |
| LangWatch | https://github.com/langwatch/langwatch | `maintained` | OSS-core eval + monitoring; UI-driven eval building for non-engineers. Commercial cloud tier. Tag `maintained`, note commercial cloud. | **KEEP** |
| LangSmith | https://www.langchain.com/langsmith | `commercial` | Best-in-class framework-native trajectory eval for LangChain/LangGraph users; closed platform. Honest tag: `commercial`. Include — it's genuinely the strongest for LangGraph shops. | **KEEP** |
| Braintrust | https://www.braintrust.dev | `commercial` | Eval + prompt-iteration platform; widely used. Include as a `commercial` option; no OSS core. | **KEEP** |
| Galileo | https://v2docs.galileo.ai/ | `commercial` | Agentic tracing + eval; enterprise. Overlaps Braintrust/LangSmith. Include one line, `commercial`. | **HOLD** — include only if it adds a distinct capability vs Braintrust; avoid a wall of look-alike commercial platforms. |
| Maxim AI / Future AGI / Morph | — | — | Surfaced only via their own SEO listicles; products exist but signal is marketing, not adoption. | **CUT** — insufficient independent signal this cycle. |

**Section verdict:** Core OSS trio (agentevals, DeepEval, Ragas) + Phoenix + LangWatch are unambiguous KEEPs. Cap commercial entries at ~3 clearly-differentiated ones to avoid vendor sprawl.

---

## 3. Simulation & stress-testing
*Tools that test **the agent through interaction** — simulated users, adversarial populations, and the environment the agent operates in. The line vs Evaluation: eval scores a run; simulation *generates* the runs (and the pressure).*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| tau-bench / τ-bench | https://github.com/sierra-research/tau-bench | `research` | Princeton + Sierra. LLM user-simulator + tool APIs + policy docs; introduced `pass^k` (consistency across repeats) — a reliability metric, not just a capability one. Both a benchmark (§7) and a simulation *framework*. Cross-list. | **KEEP** |
| τ²-bench | https://github.com/sierra-research/tau2-bench | `research` | 2026 successor: dual-control, voice + knowledge-retrieval domains, 38+ model entries. Cross-lists to §7. | **KEEP** |
| IntellAgent | https://github.com/plurai-ai/intellagent | `maintained` | Plurai. Builds synthetic test suites from policy graphs; simulates thousands of realistic edge-case conversations to surface hidden failure points. Uses τ-bench as gold standard. Best OSS "simulate to break it" tool found. | **KEEP** |
| stampede (Swarm Proof) | `swarmproof/stampede` *(private until launch)* | `maintained` | Generates realistic + adversarial agent *populations* against your MCP server / API / protocol. Distinct from τ-bench (which simulates *users* against an agent) — stampede simulates *agents* against a *system*. Honest note: earlier-stage than τ-bench; complementary, not a replacement. | **HOLD** *(parked & set private 2026-12-11 until launch)* |
| mockworld (Swarm Proof) | `swarmproof/mockworld` *(private until launch)* | `maintained` | High-fidelity fake services (Stripe/Gmail/exchange) as instant MCP servers for safe agent testing. Fills a real gap: safe *environments*, not just scorers. | **HOLD** *(parked & set private 2026-12-11 until launch)* |
| *Mind the Sim2Real Gap in User Simulation for Agentic Tasks* | https://arxiv.org/pdf/2603.11245 | `research` | Mar 2026. Important caveat on user-simulation validity — good "read before you trust your sim" citation. Could live in Foundations or here. | **HOLD** — decide placement; likely a short pointer here. |

**Section verdict:** Clean section. Key editorial call: cross-list τ-bench/τ²-bench between here and Benchmarks with a one-line disambiguation so readers aren't confused about the overlap.

---

## 4. Security
*Answering "is this server/agent malicious, vulnerable, or exploitable?" Two layers: **static/config scanning** (pre-deploy) and **red-teaming / runtime guardrails**.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| mcp-scan → Snyk Agent Scan | https://github.com/snyk/agent-scan (formerly https://github.com/invariantlabs-ai/mcp-scan) | `maintained` | The de-facto MCP config scanner (tool poisoning, rug pulls, cross-origin/shadowing, prompt injection). Invariant Labs → acquired by Snyk; repo renamed `agent-scan`. **Honesty note:** list the new canonical URL, note the rename so old links resolve. | **KEEP** |
| Cisco mcp-scanner | https://github.com/cisco-ai-defense/mcp-scanner | `maintained` | Three engines (YARA, LLM-as-judge, Cisco AI Defense API) usable independently. Already in README. | **KEEP** |
| Invariant Guardrails | https://github.com/invariantlabs-ai/invariant | `maintained` | Rule-based runtime guardrail/proxy layer between app and MCP/LLM; the *runtime* counterpart to static scanning. | **KEEP** |
| mcp-audit | https://appsecsanta.com/mcp-audit (Apache-2.0 scanner) | `maintained` | Fully offline/deterministic config scanner; cross-server attack-path graphs, 89 Semgrep rules, OWASP MCP Top 10 mapping. Verify canonical GitHub URL before listing. | **HOLD** — confirm repo URL + license/activity. |
| garak | https://github.com/NVIDIA/garak | `maintained` | NVIDIA's LLM vulnerability scanner; 37+ probe modules (encoding attacks, GCG suffixes, package hallucination, prompt injection). Model-layer red-teaming. | **KEEP** |
| PyRIT | https://github.com/Azure/PyRIT | `maintained` | Microsoft AI Red Team's toolkit; multi-turn orchestrated attacks (Crescendo, TAP, Skeleton Key), multimodal. Application/agent-layer. | **KEEP** |
| promptfoo | https://github.com/promptfoo/promptfoo | `maintained` | YAML-defined red-team + eval, CI/CD-native, OWASP mapping. Acquired by OpenAI (Mar 2026) but kept MIT-licensed — note this honestly. Straddles eval + security; place in Security (red-team) with a cross-ref. | **KEEP** |

**Section verdict:** Strongest-populated section in the field. Editorial structure: split into **"Scanners (static/config)"** and **"Red-teaming & runtime guardrails"** subheads — the field has clearly bifurcated.

---

## 5. Checkpointing & recovery
*Surviving crashes, retries, and replays without corruption or double side-effects. This is where "durable execution" and "idempotency" live.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| LangGraph (persistence/checkpointers) | https://github.com/langchain-ai/langgraph | `maintained` | Agent-native checkpointing: saves graph state per superstep, threads, human-in-the-loop pauses. Protects against *application-level* failure (bad branches, HITL). | **KEEP** |
| Temporal | https://github.com/temporalio/temporal | `maintained` | Durable workflow engine; protects against *infrastructure-level* failure (crashes, partitions, preemption). OSS core + Temporal Cloud (`commercial` tier — note it). The heavyweight standard. | **KEEP** |
| Restate | https://github.com/restatedev/restate | `maintained` | Journal-based durability; `ctx.run` durable steps, built-in KV state, durable timers, idempotency keys, awakeables. Lighter-weight than Temporal; strong fit for agents. | **KEEP** |
| DBOS | https://github.com/dbos-inc/dbos-transact-py | `maintained` | Durable execution backed by Postgres; "inherently durable without explicit checkpoint instrumentation." Lowest-ceremony option. | **KEEP** |
| exactly-once (Swarm Proof) | https://github.com/swarmproof/exactly-once | `maintained` | Idempotency middleware so agent side-effects (payments, emails, txs) fire once. **Honesty note:** narrower scope than Temporal/Restate/DBOS — it's a focused idempotency layer, *not* a full workflow engine. Positioned as complementary. Already in README. | **KEEP** |
| Inngest | https://github.com/inngest/inngest | `maintained` | Durable functions / event-driven workflows; increasingly used for agents. | **HOLD** — verify agent-reliability relevance vs general job queue framing. |
| Hatchet | https://github.com/hatchet-dev/hatchet | `maintained` | Distributed task queue with durability; similar HOLD rationale. | **HOLD** |

**Section verdict:** The Temporal/Restate/DBOS trio + LangGraph gives readers the full spectrum (infra-level → app-level durability). Frame exactly-once honestly as the narrow idempotency piece, not a peer of Temporal.

---

## 6. Cost & economics
*Keeping agents from spending unbounded money — observability of spend, plus proactive denial-of-wallet defense.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| Helicone | https://github.com/Helicone/helicone | `maintained` | Proxy-layer observability; one-line integration, automatic cost tracking, zero markup. Fastest setup; best for simpler chains / lower spend. OSS + cloud. | **KEEP** |
| Langfuse | https://github.com/langfuse/langfuse | `maintained` | Span-tracing observability; strong for multi-step agent debugging. OSS-core, self-hostable (compliance) or managed. The default for mid-scale agents. | **KEEP** |
| costbomb (Swarm Proof) | https://github.com/swarmproof/costbomb | `maintained` | Denial-of-wallet *fuzzing* — finds inputs that blow up your bill; gates CI on spend. **Distinct category:** proactive/offensive, not observability. No direct competitor found — genuinely fills a gap. Already in README. | **KEEP** |
| LangSmith | (see §2) | `commercial` | Also does cost tracking; already listed under Evaluation. Cross-ref, don't duplicate. | **KEEP** (cross-ref only) |
| Portkey | https://github.com/Portkey-AI/gateway | `maintained` | AI gateway with cost tracking + routing/failover; zero markup. Adds a routing/reliability angle. | **HOLD** — verify agent-reliability framing vs pure gateway. |
| Arize Phoenix | (see §2) | `maintained` | Also tracks cost/tokens per trace. Cross-ref. | **KEEP** (cross-ref only) |

**Section verdict:** Split "Observability of spend" (Helicone, Langfuse) from "Proactive cost defense" (costbomb) — the honest framing that keeps costbomb from looking like a me-too Helicone.

---

## 7. Benchmarks
*Fixed task sets for comparing agents/models — with a reliability lens (consistency, policy adherence), not just raw capability.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| SWE-bench (+ Verified) | https://github.com/princeton-nlp/SWE-bench | `research` | Real GitHub bug-fixes; the coding-agent standard. Frontier ~87% (Verified) as of Apr 2026 — note saturation. | **KEEP** |
| GAIA | https://huggingface.co/datasets/gaia-benchmark/GAIA | `research` | General-assistant tasks, 3 difficulty levels; Level 3 still hard. | **KEEP** |
| WebArena | https://github.com/web-arena-x/webarena | `research` | Multi-step browser tasks in realistic web environments. | **KEEP** |
| OSWorld | https://github.com/xlang-ai/OSWorld | `research` | Computer-use on a real desktop; hard, un-saturated. | **KEEP** |
| τ-bench / τ²-bench | https://github.com/sierra-research/tau2-bench | `research` | Policy-adherence + `pass^k` consistency — the most *reliability-relevant* benchmark (a task done that violates policy = fail). Cross-listed from §3. | **KEEP** |
| METR HCAST / Time Horizons | https://metr.org | `research` | Longest task an agent finishes 50% of the time — a distinctive reliability-over-time framing. | **KEEP** |
| LiveMCP-101 | https://arxiv.org/abs/2508.15760 | `research` | 101 real queries needing coordinated multi-MCP-tool use; parallel reference-agent eval; frontier <60% success; 7 failure modes identified. Directly agent-reliability-relevant. | **KEEP** |
| LiveMCPBench | https://icip-cas.github.io/LiveMCPBench/ | `research` | "Ocean of MCP tools" navigation; note: tasks relatively simple (~2.7 tool calls avg) — say so honestly. | **KEEP** |
| MCPBench | https://github.com/modelscope/MCPBench | `maintained` | ModelScope's MCP-server eval (Web Search / DB / GAIA) on accuracy, latency, token cost. Runnable harness → `maintained`. | **KEEP** |
| MCP-SafetyBench | https://arxiv.org/pdf/2512.15163 | `research` | Dec 2025. Safety eval of LLMs against real-world MCP servers. Bridges Benchmarks ↔ Security. | **KEEP** |
| AgentBench | (paper) | `research` | Multi-environment agent benchmark; somewhat superseded by newer suites. | **HOLD** — include only if still maintained/relevant vs the above. |
| "AI Agent Benchmarks 2026" listicles (benchmarkingagents.com, layer3labs, decodethefuture) | — | — | Aggregator/SEO pages, not benchmarks. | **CUT** |

**Section verdict:** Rich section. Lead with the reliability-relevant ones (τ-bench `pass^k`, METR time-horizons, LiveMCP-101) rather than the capability leaderboards, to keep the *reliability* framing.

---

## 8. Incidents & post-mortems
*Structured records of real agent failures in the wild — the empirical bedrock of the field.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| AI Incident Database (AIID) | https://incidentdatabase.ai | `maintained` | Responsible AI Collaborative. ~800–900 incidents through Q1 2026; the canonical public incident corpus. Note: news-sourced, lacks agent activity logs/tooling detail. | **KEEP** |
| OECD AI Incidents & Hazards Monitor (AIM) | https://oecd.ai/en/incidents | `maintained` | ~5,000–7,000 incident-reports from news monitoring; policy-grade. | **KEEP** |
| AIAAIC Repository | https://www.aiaaic.org | `maintained` | Independent repository of AI, algorithmic & automation incidents/controversies; widely cited. | **KEEP** |
| MIT AI Risk Repository | https://airisk.mit.edu | `research` | Risk taxonomy + incident tracking; cross-listed from Foundations. | **KEEP** |
| agent-postmortems (Swarm Proof) | https://github.com/swarmproof/agent-postmortems | `maintained` | Structured DB of *agent-specific* failures + a reporting standard. **Honest positioning:** the generalist databases above are broader and larger; agent-postmortems is narrower and deeper (agent-only, structured schema, activity-level detail the generalists explicitly lack). List it *below* AIID/OECD/AIAAIC, not above. | **KEEP** *(briefly CUT 2026-07-15 while the repo was private; restored same day when it went public again)* |
| *Incident Analysis for AI Agents* | https://arxiv.org/pdf/2508.14231 | `research` | Aug 2025. Argues existing DBs miss agent-specific detail (logs, tools) — the intellectual case for agent-postmortems' existence. Good honest cross-cite. | **KEEP** |
| *Open Problems in AI Incident Governance* | https://arxiv.org/html/2607.05163 | `research` | Jul 2026. Governance framing; useful pointer. | **HOLD** |

**Section verdict:** Use the generalist databases for broader coverage and the agent-specific collection for structured execution details.

---

## 9. Standards
*Specs, security top-10s, and telemetry conventions that make agent systems legible and interoperable.*

| Entry | URL | Tag | Note | Judgment |
|---|---|---|---|---|
| Model Context Protocol — Specification | https://modelcontextprotocol.io/specification/2025-11-25 | `maintained` | The protocol nearly every entry here assumes. Pin to the dated spec revision. | **KEEP** |
| OWASP MCP Top 10 | https://owasp.org/www-project-mcp-top-10/ · https://github.com/OWASP/www-project-mcp-top-10 | `maintained` | First dedicated Top-10 for MCP (token mismanagement, scope creep, tool poisoning, supply chain, etc.). Beta in 2026. | **KEEP** |
| OWASP Top 10 for LLM Applications | https://genai.owasp.org | `maintained` | Model-layer risks (prompt injection, data poisoning). Foundational. | **KEEP** |
| OWASP Top 10 for Agentic Applications | https://genai.owasp.org | `maintained` | Finalized Dec 2025; autonomous-agent-behavior risks + a guide for third-party MCP servers. | **KEEP** |
| NIST AI RMF (+ AI Agent Standards Initiative) | https://www.nist.gov/itl/ai-risk-management-framework | `maintained` | Risk-management framework; NIST agent-standards initiative began Feb 2026. | **KEEP** |
| CSA AI Controls Matrix (AICM) | https://cloudsecurityalliance.org/artifacts/ai-controls-matrix | `maintained` | 243 control objectives / 18 domains; maps to ISO 42001, NIST AI RMF. Enterprise bridge. | **KEEP** |
| OpenTelemetry GenAI Semantic Conventions | https://github.com/open-telemetry/semantic-conventions | `maintained` | Emerging standard for agent telemetry (agents, tasks, tools, memory spans). The observability *lingua franca* — Datadog/Honeycomb/New Relic + LangChain/CrewAI/AutoGen converging on it. | **KEEP** |
| NSA — MCP Security guidance (CSI) | https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf | `research` | Government guidance PDF; authoritative pointer. | **KEEP** |
| CSA — Agentic MCP Security Best Practices v1 | https://labs.cloudsecurityalliance.org/agentic/agentic-mcp-security-best-practices-v1/ | `research` | Practitioner best-practices. | **HOLD** — verify stability of URL. |
| mcp-probe (Swarm Proof) | `swarmproof/mcp-probe` *(private until launch)* | `maintained` | Quality suite for MCP servers (contract, legibility, cost, performance). **Placement fix:** originally under "Standards" — moved to Tooling. | **HOLD** *(parked & set private 2026-12-11 until launch)* |

**Section verdict:** The current README conflates "standards" (specs) with "tooling for the systems agents depend on." Split them (see ARCHITECTURE.md). Standards = the specs; mcp-probe moves to a tooling section.

---

## Discovered gaps & notable finds

- **Snyk consolidation:** Invariant Labs' `mcp-scan` is now `snyk/agent-scan`; the security-scanner subfield is consolidating under Snyk. List the new URL, keep the old as a note so inbound links resolve.
- **promptfoo → OpenAI (Mar 2026), still MIT** — a "commercial acquisition, OSS preserved" case worth tagging honestly (`maintained`, note ownership).
- **The reliability-relevant benchmark metrics** — `pass^k` (τ-bench) and METR time-horizons — are the ones worth foregrounding; most "agent benchmark" coverage foregrounds capability leaderboards instead. Editorial opportunity to be the list that frames benchmarks by *reliability*.
- **A genuine white space** confirmed for two Swarm Proof tools: **costbomb** (no direct denial-of-wallet-fuzzing competitor found) and **mockworld** (few safe high-fidelity mock-service-as-MCP options). These earn their place on merit, not brand.
- **Content-farm saturation** is severe in Evaluation and Benchmarks. The list's value is partly *defensive*: a trustworthy human-curated map against SEO noise.

## Sources (representative — full URLs inline above)
- https://arxiv.org/abs/2503.13657 (MAST) · https://github.com/multi-agent-systems-failure-taxonomy/MAST
- https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/Taxonomy-of-Failure-Modes-in-Agentic-AI-Systems-v2-0.pdf
- https://www.anthropic.com/research/building-effective-agents · https://www.anthropic.com/engineering/writing-tools-for-agents
- https://github.com/langchain-ai/agentevals · https://github.com/confident-ai/deepeval · https://github.com/explodinggradients/ragas · https://github.com/Arize-ai/phoenix · https://github.com/langwatch/langwatch
- https://github.com/plurai-ai/intellagent · https://github.com/sierra-research/tau-bench · https://github.com/sierra-research/tau2-bench
- https://github.com/snyk/agent-scan · https://github.com/cisco-ai-defense/mcp-scanner · https://github.com/invariantlabs-ai/invariant · https://github.com/NVIDIA/garak · https://github.com/Azure/PyRIT · https://github.com/promptfoo/promptfoo
- https://github.com/langchain-ai/langgraph · https://github.com/temporalio/temporal · https://github.com/restatedev/restate · https://github.com/dbos-inc/dbos-transact-py
- https://github.com/Helicone/helicone · https://github.com/langfuse/langfuse
- https://github.com/princeton-nlp/SWE-bench · https://huggingface.co/datasets/gaia-benchmark/GAIA · https://github.com/web-arena-x/webarena · https://github.com/xlang-ai/OSWorld · https://arxiv.org/abs/2508.15760 · https://github.com/modelscope/MCPBench · https://arxiv.org/pdf/2512.15163
- https://incidentdatabase.ai · https://oecd.ai/en/incidents · https://www.aiaaic.org · https://airisk.mit.edu · https://arxiv.org/pdf/2508.14231
- https://modelcontextprotocol.io/specification/2025-11-25 · https://owasp.org/www-project-mcp-top-10/ · https://genai.owasp.org · https://www.nist.gov/itl/ai-risk-management-framework · https://github.com/open-telemetry/semantic-conventions

---

# 2026-07 Refresh Addendum — adoption-weighted verification pass

> Method: five parallel research passes (one per section cluster), July 14 2026. Every existing entry re-verified live (HTTP status; GitHub API `pushed_at`/`archived`; PyPI/npm downloads where meaningful). Curation re-weighted toward **practitioner adoption** — what agent engineers demonstrably run in production — per maintainer direction. Every URL added below was independently re-fetched (26/26 OK) before merging.

## Corrections to existing entries (defects found)

| Entry | Defect | Fix applied |
|---|---|---|
| PyRIT | README pointed at `Azure/PyRIT` — **archived 2026-03-25**; live repo is `microsoft/PyRIT` (357 merged PRs/60d) | URL updated + provenance note |
| Ragas | Org renamed: `explodinggradients` → `vibrantlabsai` (Vibrant Labs; OSS core retained, now their flagship commercial product) | URL updated + provenance note |
| GAIA | HF dataset page now **login-gated** — fails criterion 2 (reachable) | Re-linked to public arXiv page (2311.12983) + gating noted |
| MAST | Line said "200+ traces"; paper says **1,600+** | Corrected |
| MCPBench | Harness dormant since 2025-04 (~14 months) — `maintained` no longer true (§4 staleness rule) | Re-tagged `research` + dormancy noted |
| SWE-bench | Verified split now saturated (95.5% top score, July 2026) | "near-saturated" → "saturated" |
| OTel GenAI conventions | Content moved to `semantic-conventions-genai` repo (old URL is a silent redirect stub CI can't catch) | URL updated; "memory spans" claim softened (unverified) |
| OWASP Agentic Top 10 | Entry linked generic org root (duplicate URL with LLM Top 10 entry) | Deep-linked to the canonical resource page |
| OWASP MCP Top 10 | Still draft/beta v0.1 (Phase 3 pilot) — line didn't say so | Limitation added |
| MCP spec | Pinned revision link (2025-11-25) goes stale; 2026-07-28 revision finalizes in ~2 weeks | Re-pointed to revision-agnostic `/specification` root |

## CUT at this refresh

| Entry | Reason |
|---|---|
| **Invariant Guardrails** (was listed, Security) | OSS repo frozen since 2026-01 (0 PRs/issues in 6 months); development moved into Snyk's commercial platform. `maintained` tag was no longer a true promise (§4 staleness). Clearest famous-vs-used case found. |

## ADDED (all passed the five-criteria bar; adoption evidence retained)

**Foundations:** Anthropic *How We Built Our Multi-Agent Research System* (production failure-mode post-mortem; very high citation) · Cognition *Don't Build Multi-Agents* (the canonical architecture counterpoint) · *Towards a Science of AI Agent Reliability* (ICML 2026; 12 reliability metrics).
**Evaluation:** Inspect AI (UK AISI; **9.3M PyPI dl/mo — highest of any dedicated eval tool checked**) · Opik (3.6M dl/mo; overlap with Phoenix noted in-line) · promptfoo cross-listed from Security (npm 1.57M dl/mo; the common CI eval gate). Section reordered by real adoption (agentevals, 307k dl/mo, moved down from first).
**Simulation:** Strands Evals (only entry with deterministic fault injection — ChaosPlugin; early, 159★, noted).
**Security:** ContextForge MCP Gateway (IBM; 320 merged PRs/60d) · LlamaFirewall (Meta; agent-specific AlignmentCheck; judged on production use + PyPI, not repo velocity — public repo is a periodic dump) · NeMo Guardrails (134 merged PRs/60d; moved repo `NVIDIA-NeMo/Guardrails`) · Guardrails AI (widely deployed validation layer; velocity cooling — ranked last of the four).
**Checkpointing:** Inngest (4.85M npm + 1.15M PyPI dl/mo; server SSPL noted) · Cloudflare Agents SDK (3.7M npm dl/mo; platform lock noted) · Vercel Workflow DevKit (2.2M npm dl/mo; Apache-2.0, portable). Section reordered by adoption; Restate (238k PyPI) ranked below DBOS.
**Cost:** LiteLLM (~20M+ PyPI dl/day; hard fail-closed budget caps — fills the enforcement gap). Langfuse moved above Helicone (note: Helicone's tiny PyPI count is a measurement artifact — it deploys as a proxy URL swap).
**Benchmarks:** CAR-bench (ACL 2026; pass^k lineage + limit-awareness; early adoption noted).
**Incidents:** METR Documented AI Agent Incidents (44 incidents; distinct misalignment/deception scoring).
**Standards:** A2A Protocol v1.0 (Linux Foundation; 24.8k★; hype-vs-deployment gap noted in-line).
**Tooling:** MCP Inspector (10.4k★; de-facto "Postman for MCP") · ToolHive (Stacklok; production MCP ops) · Official MCP Registry (~9,600 servers; preview noted). Honesty ordering: all three above mcp-probe (0★, own tool).

## HOLD (plausible, parked with reasons — re-judge next refresh)

- **Hatchet** — adoption ≈ DBOS (1.23M PyPI + 737k npm) but overlaps DBOS (Postgres durability) and Temporal (orchestration); queue-first niche didn't clear non-redundancy. Closest miss this cycle.
- **Portkey Gateway** — real (12.4k★) but an order of magnitude below LiteLLM on the same budget-cap axis.
- **CaMeL (Google DeepMind)** — influential injection-defense *design* (354★, repo quiet since 2025-06); cited everywhere, deployed nowhere. Candidate as `research` design pattern only.
- **Galileo Agent Control** — Apache-2.0 runtime guardrails spun out of Galileo (275★); not independently verified by the security pass. Vet next cycle.
- **Docker MCP Gateway** — real OSS CLI but the managed feature is invite-only; gated availability weakens "runnable."
- **Microsoft MCP Gateway** — narrower than ToolHive (K8s session routing); add only if the ops shelf broadens.
- **τ³-bench** — successor release spotted; not yet independently verified.
- Foundations papers below the citation bar this cycle: *Beyond pass@1* (2603.29231), *Safety-benchmark consistency survey* (2605.16282), *JourneyBench* (2601.00596), *When Errors Become Narratives* (2606.14589), *On the Reliability of Computer Use Agents* (2604.17849), *HORIZON / Long-Horizon Task Mirage* (2604.11978), *SWE Atlas* (2605.08366).

## CUT on the bar (documented so they aren't re-surveyed)

- **Galileo (Evaluation, was HOLD)** — commercial cap binding (LangSmith + Braintrust fill the slots); platform is a category look-alike; its distinct artifact is the OSS Agent Control (see HOLD).
- **mcp-audit / APIsec (Security, was HOLD)** — real and technically distinct (AI-BOM, client-side config scan) but 0 PRs/issues in 60 days, last push 2026-05-12: announced, not adopted.
- **CSA agentic best-practices (Standards, was HOLD)** — no discrete ratified spec with a stable URL (program + blog notes); redundant with the listed AICM.
- **Inngest/Hatchet as a pair-HOLD** — resolved: Inngest ADDED, Hatchet HELD (above).
- **Weave** (970k dl/mo; redundant with Phoenix/Opik lane, no distinct reliability capability) · **MLflow GenAI eval** (platform feature, too broad) · **OpenAI Evals** (benchmark registry, slowing; not a trajectory evaluator) · **LiteLLM-as-evaluator** (it's a gateway; listed under Cost instead) · **Golem** (18 PyPI dl/mo — marketing-strong, usage-absent; BSL) · **Resonate** (2.2k dl/mo; redundant with Restate) · **OpenRouter spend caps** (account feature, not a deployable tool) · **Rebuff, LLM Guard** (archived; ProtectAI absorbed into Palo Alto) · **Lasso mcp-gateway** (dormant since Jan 2026) · **mcpo** (plain proxy, no guardrails) · **Lakera Guard, Prompt Security** (commercial marketing pages; cap + redundancy) · **ARE Incident Database** (vendor-run with disclosed COI — entries classified by whether the vendor's product stops them; fails neutrality without a caveat the entry can't carry) · **ISO/IEC 42001 agent guidance** (paywalled — fails reachable) · **EU AI Act GPAI Code** (model-scoped, not agent-reliability) · **NCCoE agent-identity paper** (draft, no ratified spec) · **individual Replit/PocketOS incident news articles** (news coverage, not structured primary sources; the structured records live in AIID) · **h5i-dev/awesome-ai-agent-incidents & similar** (non-canonical aggregators).

## 2026-08 additions

| Entry | Section | Judgment |
|---|---|---|
| ClawBench (TIGER-AI-Lab) | Benchmarks | **KEEP** — first community PR (#5). EMNLP 2026 Findings, arXiv 2604.08523, 601★/43 forks in ~4 months, active harness, public HF leaderboard + trace datasets. Distinct: live-website evaluation with final-request interception (WebArena uses sandboxed replicas; OSWorld is desktop). Maintainer fixes at merge: canonical org URL (repo transferred from the author's personal account), tag `research`→`maintained` (actively maintained harness per §4 edge rule), task count 153→152 (matches the shipping corpus per the project's own footnote). |

## 2026-08 refresh — staleness & link pass (2026-08-28)

- **Link pass:** 83/84 URLs resolve (the exception is nsa.gov's WAF, excluded with a dated note; verified in a browser).
- **Staleness sweep:** all 39 GitHub-hosted `maintained` entries checked via API (`pushed_at`, `archived`). 38 active within the window; none archived.
- **CUT: Ragas** — dormant on all axes: last commit 2026-02-24, last PyPI release 2026-01-13 (~7 months). Same pattern and same treatment as Invariant Guardrails in July (OSS frozen after a commercial pivot — Vibrant Labs). Still widely installed, but `maintained` must stay a true promise and no other tag fits a dormant tool. Restore if OSS development resumes.

## 2026-08 refresh — checklist outcomes (2026-08-28)

- **MCP spec**: 2026-07-28 revision finalized (stateless core, sessions removed); the revision-agnostic `/specification` link resolves to it. No entry change.
- **promptfoo provenance**: CORROBORATED — OpenAI announced the acquisition 2026-03-09 (openai.com/index/openai-to-acquire-promptfoo/); license still MIT via API. Entry note stands; caveat retired.
- **τ³-bench**: ships inside the τ²-bench repo (banking knowledge-retrieval domain, full-duplex voice, 75+ task fixes; sierra.ai research page). Both τ²-bench entry lines updated; no new entry (same canonical URL).
- **ADDED — Agent Governance Toolkit** (microsoft/agent-governance-toolkit, 6.1k★, MIT, PyPI/npm/NuGet): cross-framework policy control plane; covers OWASP Agentic Top 10. Distinct category (centralized control plane vs our per-app guardrail libraries). Public Preview + early adoption (npm ~14k/mo) noted; placed last in guardrails per adoption honesty.
- **ADDED — AgentDojo** (ethz-spylab/agentdojo, 776★, NeurIPS 2024 D&B): canonical prompt-injection benchmark for tool-using agents (97 tasks / 629 security cases). Distinct from garak/PyRIT (toolkits, not fixed benchmarks). Cross-listed Benchmarks ↔ Security.
- **HOLD — Hatchet** (strongest hold): adoption surged (PyPI 1.49M/mo, npm 1.11M/mo — now exceeds DBOS) and release velocity is high, but the July objection was redundancy (criterion 4) in a 7-engine section, unchanged. Flip to KEEP next cycle if the trend holds and a distinct capability emerges.
- **HOLD — Galileo Agent Control** (agentcontrol/agent-control, 300★, confirmed Galileo's vendor-neutral Apache-2.0 release): real and active, but head-to-head redundant with AGT in the control-plane category; AGT is the stronger pick (6.1k★, broader surface).
- **HOLD — Who&When** (ag2ai/Agents_Failure_Attribution, 385★, ICML 2025 Spotlight): failure *attribution* benchmark, distinct from MAST's taxonomy; below the adoption bar this cycle.
- **Adjacent list** (yzhao062/awesome-auditable-ai): live but partly self-promotional (owner's micro-repos skipped). Mined AgentDojo + AGT + Who&When from it. Rejected: AgenTracer, Aegis, agent-audit, TraceElephant, ReliabilityBench (redundant or no adoption).
- **New since mid-July**: nothing else cleared the practitioner bar (early papers logged: 2608.13867, 2604.16706, 2606.25819, MAESTRO 2601.00481).

## Notes for next refresh (2026-09)

- **Hatchet** — flip-watch: if adoption keeps compounding, the redundancy call should be re-litigated in its favor.
- **AGT** — Public Preview: check GA status and adoption (npm/PyPI trend); revisit its last-place guardrails ranking.
- **Ragas** — restore if OSS development resumes (was cut 2026-08: dormant since Feb, commercial pivot).
- **Who&When / Galileo Agent Control** — re-judge on adoption.
- **τ³-bench** — watch for a standalone repo/paper (currently inside tau2-bench).
- **MCP spec** — next revision cadence; the `/specification` root link self-updates but verify.
- **agent-postmortems** — verify that the published incident corpus remains accessible.
- nsa.gov / nist.gov / media.defense.gov / ssrn.com / metr.org block automated checkers (bot policy, not rot) — excluded in `lychee.toml`; verify in a browser each refresh.

---

## 2026-12 targeted credibility & coverage update (2026-12-09)

> Note: this is a targeted credibility, provenance, and coverage update — **not** a full GitHub API staleness sweep of all `maintained` entries. The README freshness marker reflects this explicitly (`Last full editorial refresh: 2026-08; targeted updates 2026-12; links checked weekly by CI`).

### Credibility & provenance fixes
- **LiteLLM**: added inline links to the [March 2026](https://docs.litellm.ai/blog/security-townhall-updates) (PyPI `1.82.7/8`) and [October 2026](https://docs.litellm.ai/blog/security-incident-oct-21-2026) (`1.107.0` + Docker tags) supply-chain advisories, advising readers to avoid affected releases/tags.
- **Langfuse**: added ClickHouse acquisition provenance (Jan 2026, still MIT) for consistency with promptfoo and Snyk Agent Scan.
- **MCP & A2A**: updated governance notes to reflect that both are separate projects hosted under the Linux Foundation's Agentic AI Foundation (AAIF).
- **OpenTelemetry GenAI**: updated maturity label from `Experimental` to OTel's formal `Development` status.
- **Hurdle** (merged in PR #16): moved below `agentevals` and `LangWatch` per adoption-weighted ordering; Guardian + Together Sandbox boundary verified.
- **ADR-006 honesty pass**: reordered `exactly-once` behind Temporal/Restate/DBOS in the Failure-mode index, added explicit role labels in the spend row (`LiteLLM` enforcement, `Langfuse` observability, `costbomb` stress-testing), and tightened Swarm Proof descriptions (`stampede`, `exactly-once`, `costbomb`, `agent-postmortems`) to ≤ 140 chars.
- **Canonical URLs**: normalized 4 arXiv `/pdf/` and `/html/v1` links to `/abs/<id>` per `ARCHITECTURE.md` §3.

### Coverage additions
- **Security → Execution isolation (sandboxes):** added **E2B** (`e2b-dev/E2B`, Firecracker microVMs with configurable network access), **OpenSandbox** (`opensandbox-group/OpenSandbox`, AAIF multi-runtime Docker/Kubernetes with gVisor/Kata/Firecracker; Docker defaults to host networking unless configured), and **Daytona** (`daytonaio/daytona`, hosted v2 hardware-isolated VMs; older/self-hosted runtimes vary by class) to cover OWASP ASI05 (Unexpected Code Execution).
- **Benchmarks:** added **SWE-bench Pro** (`scaleapi/SWE-bench_Pro-os`, 642 public V2 multi-file tasks across Go/Python/JS/TS, including the `HARD-51` subset), **Terminal-Bench** (`harbor-framework/terminal-bench`, versioned CLI/Docker datasets via Harbor such as `terminal-bench@2.0`), and **Vending-Bench** (`arxiv:2502.15840`, 365-day long-horizon operational coherence and behavioral drift).
- **Community PRs merged prior to this pass:** **tau2-faults** (PR #14, Simulation) and **EC²-Bench** (PR #12, Benchmarks).

### Upstream submission prep

- **MCPBench** moved out of the active README shortlist. The benchmark remains documented in this survey, and the public repository last recorded a push on 2025-09-03.


## 2026-12 full editorial refresh (2026-12-11)

- **Inventory:** reviewed all 86 primary entries across ten sections before changes. HTTP checks returned 200 for 84 URLs, with two automated-client 403s. The Microsoft taxonomy and NSA guidance were corroborated on their publishers’ public sites. The Microsoft entry now links to the official taxonomy PDF, which returned 200. GitHub metadata was checked for all 52 GitHub destinations, including archival status and recent activity. These are source and maintenance checks. They do not certify runtime behavior or adoption.
- **Archived implementation:** moved Daytona out of the active list. Its linked open-source repository is archived, and its [maintenance notice](https://github.com/daytonaio/daytona) says core development moved to a private codebase. The hosted product is a separate artifact.
- **Maintenance watch:** agentevals and IntellAgent remain available. Their recent public activity is lower than most maintained entries, and releases and functional changes should be rechecked at the next pass.
- **Canonical sources:** updated redirected Anthropic, LangSmith, SWE-bench, and OWASP links. Linked METR directly to the [Time Horizons methodology](https://metr.org/time-horizons/).
- **Claim corrections:** METR uses human task duration and a fitted success curve. [LiteLLM budget enforcement](https://docs.litellm.ai/docs/proxy/budgets) depends on configuration. [MCP Inspector](https://github.com/modelcontextprotocol/inspector/blob/main/docs/cli-smoke-testing.md) provides targeted smoke tests. Removed volatile counts and classified the MCP and OpenTelemetry specifications as research artifacts.
- **Swarm Proof pre-launch trim (2026-12-11):** removed `stampede`, `mockworld`, and `mcp-probe` from the active list and set those three repositories private until launch (parked as `HOLD` above). Retained `agent-postmortems`, `exactly-once`, and `costbomb`.
- **Practitioner & 2026 innovation pass (2026-12-12):** added four high-citation Foundations pieces (Anthropic *Demystifying Evals for AI Agents*, Hamel Husain *Your AI Product Needs Evals*, Simon Willison *The Lethal Trifecta*, and Google DeepMind/ETH Zurich *CaMeL* — promoted from July `HOLD`) plus four actively maintained tools verified via GitHub API: **Pydantic Evals** (`pydantic/pydantic-ai`, 21.7k★, MIT), **Pydantic Monty** (`pydantic/monty`, 9.3k★, MIT, Rust Python bytecode VM isolation), **Bifrost** (`maximhq/bifrost`, 10.4k★, Apache-2.0, LLM + MCP budget gateway), and **agentgateway** (`agentgateway/agentgateway`, 6.8k★, Apache-2.0, Linux Foundation AAIF MCP/A2A security proxy). **Laminar** (`lmnr-ai/lmnr`, 3.6k★) reviewed and parked as `HOLD` due to overlap with Phoenix/Opik/Langfuse.
- **Active shortlist:** 90 entries after the 2026-12-12 additions. Historical rows above retain the findings and judgments from their original dates.

## 2026-12 practitioner workflows and reliability tooling (2026-12-12)

- **Inspect Hawk — KEEP (Evaluation):** METR uses Hawk to run Inspect evaluation grids on cloud infrastructure. Inspect supplies tasks and scorers. Hawk adds isolated workers, credential handling, and a results warehouse. The reference deployment uses AWS and Kubernetes. [Hawk documentation](https://hawk.metr.org/).
- **NVIDIA AIPerf — KEEP (Simulation & stress-testing):** Shopify describes replaying production workload traces with synthetic text. This tests serving behavior under realistic load. Agent behavior and task correctness require separate evaluation. [Shopify engineering writeup](https://shopify.engineering/open-model-task-experts).
- **Stripe Forge — KEEP (Simulation & stress-testing):** A role-playing developer answers an agent’s questions. A separate grader evaluates the conversation and resulting code. The early public corpus contains 69 Stripe integration cases. [Stripe methodology](https://stripe.dev/blog/stripe-integration-evals-methodology).
- **ds4 Release QA Checklist — KEEP (Checkpointing & recovery):** Salvatore Sanfilippo publishes a project-specific checklist covering interruptions, sessions saved by a previous release, and recovery after context compaction.
- **Honk Verification Loops — KEEP (Foundations):** Spotify combines independent build and test checks with a separate scope judge. Its [migration writeup](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4) notes that owning teams had to test manually where repositories lacked build-time tests.
- **Fine-Tuning the Flow Agent — KEEP (Foundations):** Shopify reports offline benchmark parity followed by 35% lower merchant workflow activation versus its prompt-based baseline at 1% traffic. Activation is a product signal that also reflects merchant behavior.
- **Who Validates the Validators? — KEEP (Foundations):** Shreya Shankar and coauthors study criteria drift and use human grades to compare generated evaluators. This complements the existing guide to deriving evals from observed failures.
- **Lessons from 12 Evals — KEEP (Foundations):** Eugene Yan compares public evaluations by tasks, harnesses, graders, and metrics to show what their scores do and do not support.
- **Failure-mode index:** added separate routes for rollout regressions after offline evals pass and for agent work that lacks verification evidence.

- **NVIDIA SkillEvaluator — KEEP (Evaluation, 2026-12-14):** Apache-2.0 (4.96k★, active). Distinct three-tier target: evaluates agent skill/plugin folders via static security and harness-loading checks, semantic overlap detection, and live sandbox trials measuring skill lift and token cost. Experimental and skill-specific; pair with a general eval harness.
- **MLflow GenAI & TruLens — HOLD (2026-12-14):** Re-checked during the 16-framework eval comparison. MLflow GenAI adds self-hosted trace-to-dataset and judge-alignment calibration (still broad platform scope); TruLens (`truera/trulens`, 3.7k★, MIT) remains primarily RAG-triad feedback functions overlapping DeepEval/Phoenix/Opik.
