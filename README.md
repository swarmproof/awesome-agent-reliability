# Awesome Agent Reliability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!--lint disable double-link-->
<!-- double-link is disabled by design: entries that legitimately span two sections are
     cross-listed with the SAME canonical URL (ADR-003 in docs/ARCHITECTURE.md).
     Accidental duplicate URLs are still caught by scripts/format-lint.mjs, which
     enforces a cross-list allowlist. -->

> A curated, ruthlessly honest map of the field: papers, tools, benchmarks, incidents, and standards for building agents that don't break.

The agent-reliability space is fragmenting fast — eval tools, sim tools, security scanners, checkpointing, benchmarks — with no canonical map, and a rising tide of SEO listicles pretending to be one. This is the honest map. Entries are included on merit and omitted when weak, **including the maintainer's own tools**, which appear only where they earn it, are labeled like everything else, and are ranked below stronger alternatives where that's the truth. A self-serving awesome-list is worthless; an honest one is authority.

**Tags:** `maintained` (runnable, actively developed) · `research` (paper / dataset / spec) · `commercial` (closed, paid). See [`docs/ARCHITECTURE.md`](https://github.com/swarmproof/awesome-agent-reliability/blob/main/docs/ARCHITECTURE.md) for the tagging rubric and inclusion criteria.

*Last full editorial refresh: 2026-08 (targeted updates 2026-12; links checked weekly by CI).*

```text
                     TEST THE AGENT                 HARDEN THE SUBSTRATE
                (does it do the right thing?)   (does the system survive it?)
   ──────────────────────────────────────────────────────────────────────────
   KNOWLEDGE     Foundations                     Standards
   (research)    Benchmarks                      Incidents & post-mortems
   ──────────────────────────────────────────────────────────────────────────
   PRACTICE      Evaluation                      Security & isolation
   (tools)       Simulation & stress-testing     Checkpointing & recovery
                                                  Cost & economics
                                                  Tooling (MCP quality & ops)
```

## Contents

- [Failure-mode index](#failure-mode-index)
- [Foundations](#foundations)
- [Evaluation](#evaluation)
- [Simulation & stress-testing](#simulation--stress-testing)
- [Security](#security)
- [Checkpointing & recovery](#checkpointing--recovery)
- [Cost & economics](#cost--economics)
- [Benchmarks](#benchmarks)
- [Incidents & post-mortems](#incidents--post-mortems)
- [Standards](#standards)
- [Tooling (MCP quality & ops)](#tooling-mcp-quality--ops)

## Failure-mode index

Debugging a specific failure? Jump to the sections and tools that address it — failure classes drawn from the taxonomies in [Foundations](#foundations).

| If your agent…                                        | Look at                                                                | Representative entries                                                              |
| ----------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| loops forever / never terminates                      | [Cost](#cost--economics), [Checkpointing](#checkpointing--recovery)    | LiteLLM (budget caps), costbomb (stress-testing), step limits in LangGraph/Temporal |
| is vulnerable to prompt injection or tool poisoning   | [Security](#security)                                                  | Snyk Agent Scan, garak, PyRIT, LlamaFirewall, AgentDojo                             |
| executes untrusted code or escapes its workspace      | [Security](#security), [Tooling](#tooling-mcp-quality--ops)            | E2B, OpenSandbox, Daytona, ToolHive                                                 |
| repeats side-effects on retry (double charge / email) | [Checkpointing](#checkpointing--recovery)                              | Temporal, Restate, DBOS, exactly-once (idempotency)                                 |
| blows up spend / denial-of-wallet                     | [Cost](#cost--economics)                                               | LiteLLM (enforcement), Langfuse (observability), costbomb (stress-testing)          |
| completes the task but violates policy                | [Evaluation](#evaluation), [Benchmarks](#benchmarks)                   | trajectory evaluators, τ-bench (pass^k)                                             |
| gives inconsistent results run-to-run                 | [Benchmarks](#benchmarks), [Simulation](#simulation--stress-testing)   | τ-bench (pass^k), CAR-bench, IntellAgent                                            |
| crashes or is preempted mid-run                       | [Checkpointing](#checkpointing--recovery)                              | LangGraph, Temporal, DBOS, Inngest                                                  |
| can't be observed / debugged after the fact           | [Evaluation](#evaluation), [Standards](#standards)                     | Phoenix, Langfuse, Opik, OpenTelemetry GenAI                                        |
| misbehaves as a multi-agent system                    | [Foundations](#foundations), [Simulation](#simulation--stress-testing) | MAST, "Don't Build Multi-Agents", IntellAgent                                       |

## Foundations

*Papers and writing that frame what "agent reliability" even means — failure taxonomies, design principles, evaluation theory.*

- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - the canonical case for simple, composable patterns over heavy frameworks; frames reliability as an architecture choice. `research`.
- [Writing Tools for AI Agents](https://www.anthropic.com/engineering/writing-tools-for-agents) - argues the agent-computer (tool) interface is where reliability is won or lost. `research`.
- [How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) - production post-mortem of multi-agent failure modes (runaway subagents, endless search) and the prompt/eval fixes. `research`.
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) - Cognition's production case (from building Devin) for single-threaded, context-sharing agents over multi-agent setups. `research`.
- [Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666) - ICML 2026; 12 reliability metrics (consistency, robustness, predictability, safety); finds reliability lags accuracy on GAIA. `research`.
- [Why Do Multi-Agent LLM Systems Fail? (MAST)](https://arxiv.org/abs/2503.13657) - NeurIPS 2025; 14 empirical failure modes across 3 categories from 1,600+ traces / 7 frameworks. Ships a [dataset](https://huggingface.co/datasets/mcemri/MAST-Data) and [code](https://github.com/multi-agent-systems-failure-taxonomy/MAST). `research`.
- [Taxonomy of Failure Modes in Agentic AI Systems](https://www.microsoft.com/en-us/security/blog/2026/06/04/updating-taxonomy-failure-modes-agentic-ai-systems-year-red-teaming-taught-us/) - Microsoft AI Red Team; security-flavored taxonomy (compromise, injection, impersonation, memory poisoning), updated with a year of red-teaming. `research`.
- [Failure Modes in LLM Systems: A System-Level Taxonomy](https://arxiv.org/abs/2511.19933) - system-level (not just model-level) taxonomy — the right altitude for reliability engineering. `research`.
- [Characterizing Faults in Agentic AI](https://arxiv.org/abs/2603.06847) - types, symptoms, and root causes; fault-diagnosis oriented, useful for post-mortem writers. `research`.
- [How Coding Agents Fail Their Users](https://arxiv.org/abs/2605.29442) - large-scale analysis of developer-agent misalignment across 20,574 real sessions. `research`.

## Evaluation

*Tools that **score** an agent's outputs and trajectory. (Eval scores a run; [Simulation](#simulation--stress-testing) generates the runs.)*

- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - UK AI Security Institute's eval framework: agent scaffolds, tool use, multi-turn, model-graded scoring — a full harness, not just metrics. `maintained`.
- [DeepEval](https://github.com/confident-ai/deepeval) - "pytest for LLMs"; 30+ metrics incl. tool-call accuracy and task completion (OSS core; Confident AI is the paid platform). `maintained`.
- [Opik](https://github.com/comet-ml/opik) - eval + tracing for agentic workflows; LLM-as-judge metrics, self-hostable (Comet is the paid cloud). Overlaps Phoenix. `maintained`.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - self-hostable observability + eval on OpenTelemetry; 50+ evaluators over the full agent reasoning loop (ELv2 source-available). `maintained`.
- [promptfoo](https://github.com/promptfoo/promptfoo) - YAML/CLI eval + red-team gate teams wire into CI; the common PR-time eval harness. Also in [Security](#security). `maintained`.
- [agentevals](https://github.com/langchain-ai/agentevals) - open evaluators for agent trajectories; trajectory match (strict/unordered/subset/superset) + LLM-as-judge. LangGraph-ecosystem helper. `maintained`.
- [LangWatch](https://github.com/langwatch/langwatch) - OSS-core eval + monitoring with UI-driven eval building for non-engineers (commercial cloud tier). `maintained`.
- [Hurdle](https://github.com/togethercomputer/hurdle) - compares Claude Code and Codex across repeated product tasks with trace scoring; API guards require Together's sandbox. `maintained`.
- [LangSmith](https://www.langchain.com/langsmith) - framework-native trajectory eval for LangChain/LangGraph users; closed platform. `commercial`.
- [Braintrust](https://www.braintrust.dev) - eval + prompt-iteration platform; the common paid choice once teams outgrow local testing. `commercial`.

**Choosing one:** Inspect AI or DeepEval for a code-first harness you wire into CI; Phoenix or Opik when you want tracing and eval together, self-hosted; promptfoo for YAML/CLI eval gates; LangSmith or Braintrust for a managed platform.

## Simulation & stress-testing

*Tools that **generate** interactions, populations, or environments to pressure-test agents.*

- [IntellAgent](https://github.com/plurai-ai/intellagent) - builds synthetic test suites from policy graphs; simulates thousands of realistic edge-case conversations to surface hidden failures. `maintained`.
- [τ-bench](https://github.com/sierra-research/tau-bench) - LLM user-simulator + tool APIs + policy docs; introduced `pass^k` (consistency across repeats). Also a [benchmark](#benchmarks). `research`.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) - dual-control successor with voice + knowledge domains; the repo now also ships τ³-bench (banking RAG domain, full-duplex voice). Also a [benchmark](#benchmarks). `research`.
- [tau2-faults](https://github.com/ankitgoelcmu/tau2-faults) - injects tool faults into τ²-bench and checks replayed state against live state on airline and retail tasks. `maintained`.
- [Strands Evals](https://github.com/strands-agents/evals) - agent eval SDK with adaptive simulated users (ActorSimulator) + deterministic fault injection (ChaosPlugin: timeouts, corruption). Early. `maintained`.
- [stampede](https://github.com/swarmproof/stampede) - simulates realistic and adversarial agent populations against MCP servers or APIs (agents→system); early-stage. `maintained`.
- [mockworld](https://github.com/swarmproof/mockworld) - high-fidelity fake services (Stripe/Gmail/exchange) as instant MCP servers for safe agent testing. `maintained`.

**Choosing one:** IntellAgent for synthetic policy-graph user conversations; τ-bench/τ²-bench (or tau2-faults) for standardized multi-turn benchmarks; Strands Evals for fault injection in Python; stampede for agent-population load against APIs/MCP; mockworld for safe fake services.

## Security

*"Is this server/agent malicious, vulnerable, or exploitable?"*

#### Scanners (static / config)

- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - the de-facto MCP config scanner: tool poisoning, rug pulls, cross-origin/shadowing, prompt injection *(formerly Invariant Labs `mcp-scan`; acquired by Snyk)*. `maintained`.
- [Cisco mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) - three engines (YARA, LLM-as-judge, Cisco AI Defense API) usable independently. `maintained`.

#### Red-teaming & runtime guardrails

- [promptfoo](https://github.com/promptfoo/promptfoo) - YAML-defined red-team + eval, CI/CD-native, OWASP mapping *(acquired by OpenAI, still MIT-licensed)*. Also in [Evaluation](#evaluation). `maintained`.
- [garak](https://github.com/NVIDIA/garak) - NVIDIA's LLM vulnerability scanner; 37+ probe modules (encoding attacks, GCG suffixes, package hallucination, prompt injection). `maintained`.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft AI Red Team toolkit; multi-turn orchestrated attacks (Crescendo, TAP, Skeleton Key), multimodal *(moved from the archived Azure/PyRIT)*. `maintained`.
- [ContextForge MCP Gateway](https://github.com/IBM/mcp-context-forge) - IBM gateway/proxy in front of MCP/A2A/REST; centralized auth + plugin-based guardrails (PII, policy), FIPS/STIG hardening. `maintained`.
- [LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) - Meta's agent guardrail: PromptGuard 2 injection filter, AlignmentCheck reasoning auditor, CodeShield; Llama license. `maintained`.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - NVIDIA's programmable rails (Colang) for safety, topic, and jailbreak checks; dialogue-centric more than agent-trajectory. `maintained`.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - input/output validation with a hub of reusable validators (PII, toxicity, structure); a validation layer, not red-teaming. `maintained`.
- [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) - Microsoft's cross-framework policy kernel intercepting tool calls/messages/delegations; covers the OWASP Agentic Top 10. Public Preview. `maintained`.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - fixed benchmark of prompt-injection attacks + defenses for tool-using agents. Also a [benchmark](#benchmarks). `research`.

#### Execution isolation (sandboxes)

- [E2B](https://github.com/e2b-dev/E2B) - Firecracker microVMs isolating kernel and filesystem with configurable network access; OSS + managed cloud. `maintained`.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Linux Foundation AAIF multi-runtime sandbox (Docker/Kubernetes: gVisor, Kata, Firecracker); Docker defaults to host networking unless configured. `maintained`.
- [Daytona](https://github.com/daytonaio/daytona) - stateful code sandboxes; hosted v2 uses hardware-isolated VMs, while older/self-hosted runtimes vary by class. `maintained`.

**Choosing one:** garak or PyRIT for pre-ship red-teaming; LlamaFirewall, NeMo Guardrails, or Guardrails AI for per-app runtime filtering; ContextForge or Agent Governance Toolkit for a centralized policy gateway; E2B for Firecracker microVMs, OpenSandbox for self-hosted multi-runtime isolation (configure network mode), or Daytona for hosted v2 VM workspaces; AgentDojo to benchmark injection robustness.

## Checkpointing & recovery

*Surviving crashes, retries, and replays without corruption or double side-effects.*

- [LangGraph](https://github.com/langchain-ai/langgraph) - agent-native checkpointing: saves graph state per superstep, threads, human-in-the-loop pauses; protects against application-level failure. `maintained`.
- [Temporal](https://github.com/temporalio/temporal) - durable workflow engine; protects against infrastructure-level failure (crashes, partitions, preemption). OSS core + Temporal Cloud. `maintained`.
- [Inngest](https://github.com/inngest/inngest) - event-driven durable step functions with built-in flow control (concurrency, throttling, rate limits). SDKs Apache-2.0; server SSPL. `maintained`.
- [Cloudflare Agents SDK](https://github.com/cloudflare/agents) - per-agent durable state via Durable Objects; MIT SDK, but runs only on Cloudflare's platform. `maintained`.
- [Vercel Workflow DevKit](https://github.com/vercel/workflow) - TypeScript SDK for durable, crash-safe agents with suspend/resume state; Apache-2.0, runs on any Node host. `maintained`.
- [DBOS](https://github.com/dbos-inc/dbos-transact-py) - durable execution backed by PostgreSQL; inherently durable without explicit checkpoint instrumentation. `maintained`.
- [Restate](https://github.com/restatedev/restate) - journal-based durability; `ctx.run` durable steps, built-in KV state, durable timers, idempotency keys, awakeables. Lighter than Temporal. `maintained`.
- [exactly-once](https://github.com/swarmproof/exactly-once) - focused idempotency middleware so agent side-effects fire once; narrower than a full durable-execution engine. `maintained`.

**Choosing one:** Temporal for battle-tested scale; DBOS if you already run PostgreSQL; Restate for a light journal-based runtime; Inngest for event-driven serverless flow control; LangGraph for checkpointing native to the agent graph; Cloudflare Agents or Vercel Workflow if you're already on those platforms; exactly-once as a narrow idempotency layer alongside any of them.

## Cost & economics

*Keeping agents from spending unbounded money.*

#### Observability of spend

- [Langfuse](https://github.com/langfuse/langfuse) - span-tracing observability for multi-step agent debugging; self-hostable or managed *(acquired by ClickHouse, still MIT)*. `maintained`.
- [Helicone](https://github.com/Helicone/helicone) - proxy-layer observability; one-line integration, automatic cost tracking, zero markup. Best for simpler chains / lower spend. `maintained`.

#### Proactive cost defense

- [LiteLLM](https://github.com/BerriAI/litellm) - widely used LLM gateway with fail-closed budget caps and RPM/TPM limits; avoid affected releases/tags from [Mar](https://docs.litellm.ai/blog/security-townhall-updates) and [Oct 2026](https://docs.litellm.ai/blog/security-incident-oct-21-2026) supply-chain advisories. `maintained`.
- [costbomb](https://github.com/swarmproof/costbomb) - denial-of-wallet fuzzing to find runaway-spend inputs and gate CI; complements enforcement gateways. `maintained`.

**Choosing one:** Langfuse for full trace + cost debugging across multi-step agents; Helicone for quick proxy-layer spend tracking; LiteLLM for hard fail-closed budget enforcement (check advisories before adopting or upgrading); costbomb for pre-ship denial-of-wallet stress-testing.

## Benchmarks

*Fixed task sets for comparing agents, framed by a reliability lens (consistency, policy adherence) — not just capability.*

- [τ-bench](https://github.com/sierra-research/tau-bench) - policy adherence + `pass^k` consistency; the most reliability-relevant benchmark (a task completed but policy-violating = fail). Also in [Simulation](#simulation--stress-testing). `research`.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) - dual-control successor to τ-bench (agent and user both act); now ships τ³-bench (banking RAG, full-duplex voice). Also in [Simulation](#simulation--stress-testing). `research`.
- [METR HCAST / Time Horizons](https://metr.org) - the longest task an agent finishes 50% of the time — a distinctive reliability-over-time framing. `research`.
- [CAR-bench](https://arxiv.org/abs/2601.22027) - `pass^k` consistency + limit-awareness (does the agent know what it can't do?); 248 tasks, AgentBeats-integrated. Early. `research`.
- [LiveMCP-101](https://arxiv.org/abs/2508.15760) - 101 real queries needing coordinated multi-MCP-tool use; frontier models score <60%; identifies 7 failure modes. `research`.
- [LiveMCPBench](https://icip-cas.github.io/LiveMCPBench/) - navigating a large MCP toolset; note: tasks are relatively simple (~2.7 tool calls avg). `research`.
- [MCPBench](https://github.com/modelscope/MCPBench) - evaluates MCP servers (Web Search / DB / GAIA) on accuracy, latency, and token cost; harness dormant since Apr 2025. `research`.
- [MCP-SafetyBench](https://arxiv.org/abs/2512.15163) - safety evaluation of LLMs against real-world MCP servers; bridges benchmarks and security. `research`.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - prompt-injection attacks + defenses on tool-using agents; 97 tasks / 629 security cases (ETH Zurich, NeurIPS 2024). Also in [Security](#security). `research`.
- [SWE-bench](https://github.com/princeton-nlp/SWE-bench) - real GitHub bug-fixes; the coding-agent standard (Verified split saturated at the frontier). `research`.
- [SWE-bench Pro](https://github.com/scaleapi/SWE-bench_Pro-os) - Scale AI's multi-file coding benchmark (642 public V2 tasks across Go/Python/JS/TS, including the `HARD-51` subset); complements saturated SWE-bench Verified. `research`.
- [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) - versioned CLI tasks in Docker containers with end-state verification via Harbor (e.g., `terminal-bench@2.0`); [paper](https://arxiv.org/abs/2601.11868). `maintained`.
- [Vending-Bench](https://arxiv.org/abs/2502.15840) - Andon Labs 365-day simulated business benchmark measuring long-horizon operational coherence and behavioral drift. `research`.
- [GAIA](https://arxiv.org/abs/2311.12983) - general-assistant tasks across three difficulty levels (Level 3 still hard); dataset access now login-gated on HF. `research`.
- [WebArena](https://github.com/web-arena-x/webarena) - multi-step browser tasks in realistic web environments. `research`.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) - EMNLP 2026; 152 everyday tasks on live websites, graded by final-request interception; public leaderboard + traces. `maintained`.
- [OSWorld](https://github.com/xlang-ai/OSWorld) - computer-use on a real desktop; hard and un-saturated. `research`.
- [EC²-Bench (EC2-Bench)](https://arxiv.org/abs/2610.17816) - measures completion and cloud cost on 128 digital-workspace tasks, with privacy exposure scored on 100. `research`.

**Choosing one:** τ-bench/τ²-bench or CAR-bench for policy adherence and `pass^k` consistency; AgentDojo or MCP-SafetyBench for injection/tool security; SWE-bench Pro or Terminal-Bench for coding/CLI reliability; Vending-Bench or METR Time Horizons for long-horizon coherence; EC²-Bench for cost and privacy.

## Incidents & post-mortems

*Structured records of real agent failures in the wild.*

- [AI Incident Database (AIID)](https://incidentdatabase.ai) - Responsible AI Collaborative; the canonical public incident corpus (~800–900 incidents). News-sourced; lacks agent activity logs/tooling detail. `maintained`.
- [OECD AI Incidents & Hazards Monitor](https://oecd.ai/en/incidents) - ~5,000–7,000 incident-reports from news monitoring; policy-grade. `maintained`.
- [AIAAIC Repository](https://www.aiaaic.org) - independent repository of AI, algorithmic & automation incidents and controversies. `maintained`.
- [MIT AI Risk Repository](https://airisk.mit.edu) - living risk taxonomy + incident tracking. `research`.
- [METR Documented AI Agent Incidents](https://metr.org/agent-incidents/) - corpus of agents acting against user intent, scored on overreach + deception; 44 incidents as of May 2026. `research`.
- [Incident Analysis for AI Agents](https://arxiv.org/abs/2508.14231) - argues existing databases miss agent-specific detail (logs, tools) — the case for agent-native corpora. `research`.
- [agent-postmortems](https://github.com/swarmproof/agent-postmortems) - structured agent-only failure database and reporting schema with activity-level detail; narrower than AIID/OECD/AIAAIC. `maintained`.

## Standards

*The specs — protocol, security top-10s, and telemetry conventions.*

- [Model Context Protocol — Specification](https://modelcontextprotocol.io/specification) - model-to-tool protocol hosted under the Linux Foundation's AAIF (link tracks the latest revision). `maintained`.
- [Agent2Agent (A2A) Protocol](https://a2a-protocol.org) - agent-to-agent discovery, delegation, and messaging spec (separate project hosted under Linux Foundation's AAIF); signed Agent Cards. `research`.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) - first dedicated Top-10 for MCP (token mismanagement, scope creep, tool poisoning, supply chain); still draft/beta. `research`.
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - model-layer risks (prompt injection, data poisoning); the de-facto LLM-risk checklist scanners map to. `research`.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - autonomous-agent-behavior risks (ASI01–ASI10), finalized Dec 2025. `research`.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - risk-management framework; NIST agent-standards initiative began Feb 2026. Governance-side more than engineering-side. `research`.
- [CSA AI Controls Matrix (AICM)](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) - 243 control objectives / 18 domains; maps to ISO 42001 and NIST AI RMF. Compliance/audit-side. `research`.
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) - spans/metrics for GenAI + MCP; the convention major observability vendors converge on. Development status. `maintained`.
- [NSA — MCP Security guidance (CSI)](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf) - government guidance on securing MCP (site blocks non-browser clients; loads in a browser). `research`.

## Tooling (MCP quality & ops)

*Quality and reliability tooling for the systems agents depend on.*

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - official visual + CLI tester/debugger for MCP servers; CLI mode runs protocol-compliance checks in CI. `maintained`.
- [ToolHive](https://github.com/stacklok/toolhive) - runs and secures MCP servers: container isolation, OIDC/OAuth gateway proxy, access policy, audit logs; local or K8s. `maintained`.
- [Official MCP Registry](https://github.com/modelcontextprotocol/registry) - canonical open metadata registry for MCP servers (provenance, discovery); ~9,600 servers, in preview. `maintained`.
- [mcp-probe](https://github.com/swarmproof/mcp-probe) - quality suite for MCP servers (contract, legibility, cost, performance). `maintained`.

**Choosing one:** MCP Inspector for interactive debugging and protocol-compliance checks; ToolHive to run and isolate MCP servers in production; Official MCP Registry for server discovery and provenance; mcp-probe for automated contract, legibility, and cost checks.

## Contributing

PRs welcome — see [`CONTRIBUTING.md`](https://github.com/swarmproof/awesome-agent-reliability/blob/main/CONTRIBUTING.md). Quality bar (full criteria in [`docs/ARCHITECTURE.md`](https://github.com/swarmproof/awesome-agent-reliability/blob/main/docs/ARCHITECTURE.md)): **real · reachable · relevant · non-redundant · honestly described.** One line per entry: `[name](url) - honest one-line description. \`tag\`.` Listicles and marketing pages are rejected. Dead links checked weekly via CI; editorial curation refreshed periodically.

*Part of the [Swarm Proof toolkit](https://github.com/swarmproof).*
