# Awesome Agent Reliability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!--lint disable double-link-->
<!-- The contents and failure-mode index intentionally link to the same sections.
     format-lint rejects duplicate external entry URLs. -->

<a href="https://github.com/swarmproof/awesome-agent-reliability#readme"><img align="right" width="104" src="media/logo.svg" alt="Awesome Agent Reliability logo"></a>

> Reliability engineering for autonomous AI agents: evaluating, stress-testing, recovering, and hardening production systems.

The agent-reliability space is fragmenting fast — eval tools, sim tools, security scanners, checkpointing, benchmarks — with no canonical map, and a rising tide of SEO listicles pretending to be one. This is the honest map. Entries are included on merit and omitted when weak, **including the maintainer's own tools**, which appear only where they earn it, are labeled like everything else, and are ranked below stronger alternatives where that's the truth. A self-serving awesome-list is worthless; an honest one is authority.

**Tags:** `maintained` (runnable, actively developed) · `research` (paper / dataset / spec) · `commercial` (closed, paid). See [`docs/ARCHITECTURE.md`](https://github.com/swarmproof/awesome-agent-reliability/blob/main/docs/ARCHITECTURE.md) for the tagging rubric and inclusion criteria.

*Last full editorial refresh: 2026-12. Links checked weekly by CI.*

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
| executes untrusted code or escapes its workspace      | [Security](#security), [Tooling](#tooling-mcp-quality--ops)            | E2B, OpenSandbox, ToolHive                                                          |
| repeats side-effects on retry (double charge / email) | [Checkpointing](#checkpointing--recovery)                              | Temporal, Restate, DBOS, exactly-once (idempotency)                                 |
| blows up spend / denial-of-wallet                     | [Cost](#cost--economics)                                               | LiteLLM (enforcement), Langfuse (observability), costbomb (stress-testing)          |
| completes the task but violates policy                | [Evaluation](#evaluation), [Benchmarks](#benchmarks)                   | trajectory evaluators, τ-bench (pass^k)                                             |
| passes offline evals but regresses in rollout         | [Foundations](#foundations), [Evaluation](#evaluation)                 | Shopify Flow (staged rollout and production checks)                                 |
| produces plausible work without evidence it succeeded | [Foundations](#foundations)                                            | Spotify Honk (independent build and test checks)                                    |
| gives inconsistent results run-to-run                 | [Benchmarks](#benchmarks), [Simulation](#simulation--stress-testing)   | τ-bench (pass^k), CAR-bench, IntellAgent                                            |
| crashes or is preempted mid-run                       | [Checkpointing](#checkpointing--recovery)                              | LangGraph, Temporal, DBOS, Inngest                                                  |
| can't be observed / debugged after the fact           | [Evaluation](#evaluation), [Standards](#standards)                     | Phoenix, Langfuse, Opik, OpenTelemetry GenAI                                        |
| misbehaves as a multi-agent system                    | [Foundations](#foundations), [Simulation](#simulation--stress-testing) | MAST, "Don't Build Multi-Agents", IntellAgent                                       |

## Foundations

*Papers and writing that frame what "agent reliability" even means — failure taxonomies, design principles, evaluation theory.*

- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - The canonical case for simple, composable patterns over heavy frameworks; frames reliability as an architecture choice. `research`.
- [Writing Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents) - Argues the agent-computer (tool) interface is where reliability is won or lost. `research`.
- [How We Built Our Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system) - Production post-mortem of multi-agent failure modes (runaway subagents, endless search) and the prompt/eval fixes. `research`.
- [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Anthropic's blueprint for agent evals: tasks vs. trials, transcript vs. outcome grading, capability vs. regression suites, and `pass^k`. `research`.
- [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) - Practitioner guide to error analysis, trace review, and calibrating binary pass/fail LLM judges on real production logs. `research`.
- [Who Validates the Validators? (EvalGen)](https://arxiv.org/abs/2404.12272) - Studies how evaluation criteria drift and how to align generated graders with human labels. `research`.
- [Lessons from 12 Evals](https://eugeneyan.com/writing/public-evals) - Eugene Yan compares how tasks, harnesses, graders, and metrics shape public benchmark results. `research`.
- [The Lethal Trifecta for AI Agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Threat model showing why combining private data, untrusted content, and external communication requires architectural isolation. `research`.
- [Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813) - Google DeepMind/ETH Zurich design separating control flow from untrusted data via capability tracking rather than text filters. `research`.
- [Learned Behavior as Ambient Authority](https://arxiv.org/abs/2612.07857) - Studies privacy regression during benign agent learning; context-bound artifact selection prevents learned-state drift outside learning support, at a transfer cost (preprint). `research`.
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) - Cognition's production case (from building Devin) for single-threaded, context-sharing agents over multi-agent setups. `research`.
- [Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666) - ICML 2026; 12 reliability metrics (consistency, robustness, predictability, safety); finds reliability lags accuracy on GAIA. `research`.
- [Why Do Multi-Agent LLM Systems Fail? (MAST)](https://arxiv.org/abs/2503.13657) - NeurIPS 2025; 14 empirical failure modes across 3 categories from 1,600+ traces / 7 frameworks. Ships a [dataset](https://huggingface.co/datasets/mcemri/MAST-Data) and [code](https://github.com/multi-agent-systems-failure-taxonomy/MAST). `research`.
- [Taxonomy of Failure Modes in Agentic AI Systems](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/Taxonomy-of-Failure-Modes-in-Agentic-AI-Systems-v2-0.pdf) - Microsoft AI Red Team’s v2 taxonomy, informed by a year of assessments of deployed agentic systems. `research`.
- [Failure Modes in LLM Systems: A System-Level Taxonomy](https://arxiv.org/abs/2511.19933) - System-level (not just model-level) taxonomy — the right altitude for reliability engineering. `research`.
- [Characterizing Faults in Agentic AI](https://arxiv.org/abs/2603.06847) - Types, symptoms, and root causes; fault-diagnosis oriented, useful for post-mortem writers. `research`.
- [How Coding Agents Fail Their Users](https://arxiv.org/abs/2605.29442) - Large-scale analysis of developer-agent misalignment across 20,574 real sessions. `research`.
- [Spotify — Honk Verification Loops](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) - Describes independent build and test checks and a scope judge before a coding agent opens a PR. `research`.
- [Shopify — Fine-Tuning the Flow Agent](https://shopify.engineering/fine-tuning-agent-shopify-flow) - Reports offline benchmark parity followed by 35% lower workflow activation during a 1% rollout. `research`.

## Evaluation

*Tools that **score** an agent's outputs and trajectory. (Eval scores a run; [Simulation](#simulation--stress-testing) generates the runs.)*

- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - UK AI Security Institute's eval framework: agent scaffolds, tool use, multi-turn, model-graded scoring — a full harness, not just metrics. `maintained`.
- [Inspect Hawk](https://github.com/METR/hawk) - Runs Inspect AI evaluations at scale for METR, with isolated workers and centralized results. Deploys on AWS and Kubernetes. `maintained`.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style LLM evaluation; 30+ metrics incl. tool-call accuracy and task completion (OSS core; Confident AI is the paid platform). `maintained`.
- [Opik](https://github.com/comet-ml/opik) - Eval + tracing for agentic workflows; LLM-as-judge metrics, self-hostable (Comet is the paid cloud). Overlaps Phoenix. `maintained`.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Self-hostable observability + eval on OpenTelemetry; 50+ evaluators over the full agent reasoning loop (ELv2 source-available). `maintained`.
- [Pydantic Evals](https://github.com/pydantic/pydantic-ai/tree/main/pydantic_evals) - Code-first, type-safe Python eval framework for agent trajectories and tool calls with OpenTelemetry integration. `maintained`.
- [agentevals](https://github.com/langchain-ai/agentevals) - Open evaluators for agent trajectories; trajectory match (strict/unordered/subset/superset) + LLM-as-judge. LangGraph-ecosystem helper. `maintained`.
- [LangWatch](https://github.com/langwatch/langwatch) - OSS-core eval + monitoring with UI-driven eval building for non-engineers (commercial cloud tier). `maintained`.
- [Hurdle](https://github.com/togethercomputer/hurdle) - Compares Claude Code and Codex across repeated product tasks with trace scoring; API guards require Together's sandbox. `maintained`.
- [NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) - Multi-tier evaluator for agent skills and plugins: static security/loading checks, overlap detection, and live sandbox lift/cost trials. Experimental; skill-specific. `maintained`.
- [agentest](https://github.com/srpadmanabhuni/agentest) - Deterministic offline checks on recorded agent traces (wrong tool args, skipped approvals); no LLM judge; no-evidence checks report n/a. `maintained`.
- [LangSmith](https://www.langchain.com/langsmith/observability) - Framework-native trajectory eval for LangChain/LangGraph users; closed platform. `commercial`.
- [Braintrust](https://www.braintrust.dev) - Eval + prompt-iteration platform; the common paid choice once teams outgrow local testing. `commercial`.

For YAML-based evals in CI, see promptfoo in Security.

**Choosing one:** Inspect AI, DeepEval, or Pydantic Evals for code-first evals in CI; Inspect Hawk for running Inspect on AWS; NVIDIA SkillEvaluator when evaluating agent skill folders; Phoenix or Opik when you want tracing and eval together, self-hosted; promptfoo for YAML/CLI eval gates; LangSmith or Braintrust for a managed platform.

## Simulation & stress-testing

*Tools that **generate** interactions, populations, or environments to pressure-test agents.*

- [IntellAgent](https://github.com/plurai-ai/intellagent) - Builds synthetic test suites from policy graphs; simulates thousands of realistic edge-case conversations to surface hidden failures. `maintained`.
- [tau2-faults](https://github.com/ankitgoelcmu/tau2-faults) - Injects tool faults into τ²-bench and checks replayed state against live state on airline and retail tasks. `maintained`.
- [Strands Evals](https://github.com/strands-agents/evals) - Agent eval SDK with adaptive simulated users (ActorSimulator) + deterministic fault injection (ChaosPlugin: timeouts, corruption). Early. `maintained`.
- [NVIDIA AIPerf](https://github.com/ai-dynamo/aiperf) - Replays multi-turn traffic traces to measure inference serving performance and tail latency. `maintained`.
- [Stripe Forge](https://github.com/stripe/forge) - Simulates requirements discovery with a role-playing developer and grades resulting code. Early, with 69 Stripe integration cases. `maintained`.

For standardized tasks and policy adherence, see τ-bench and τ²-bench in Benchmarks.

**Choosing one:** IntellAgent for synthetic policy-graph user conversations; τ-bench/τ²-bench (or tau2-faults) for standardized multi-turn benchmarks; Strands Evals for fault injection in Python; AIPerf for inference load replay; Stripe Forge for simulated Stripe integration requirements.

## Security

*"Is this server/agent malicious, vulnerable, or exploitable?"*

#### Scanners (static / config)

- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - The de-facto MCP config scanner: tool poisoning, rug pulls, cross-origin/shadowing, prompt injection *(formerly Invariant Labs `mcp-scan`; acquired by Snyk)*. `maintained`.
- [Cisco mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) - Three engines (YARA, LLM-as-judge, Cisco AI Defense API) usable independently. `maintained`.

#### Red-teaming & runtime guardrails

- [promptfoo](https://github.com/promptfoo/promptfoo) - YAML-defined red-team + eval, CI/CD-native, OWASP mapping *(acquired by OpenAI, still MIT-licensed)*. `maintained`.
- [garak](https://github.com/NVIDIA/garak) - NVIDIA's LLM vulnerability scanner; 37+ probe modules (encoding attacks, GCG suffixes, package hallucination, prompt injection). `maintained`.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft AI Red Team toolkit; multi-turn orchestrated attacks (Crescendo, TAP, Skeleton Key), multimodal *(moved from the archived Azure/PyRIT)*. `maintained`.
- [ContextForge MCP Gateway](https://github.com/IBM/mcp-context-forge) - IBM gateway/proxy in front of MCP/A2A/REST; centralized auth + plugin-based guardrails (PII, policy), FIPS/STIG hardening. `maintained`.
- [agentgateway](https://github.com/agentgateway/agentgateway) - Linux Foundation AAIF proxy/gateway for MCP and A2A security, traffic governance, and telemetry across multi-agent systems. `maintained`.
- [LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) - Meta's agent guardrail: PromptGuard 2 injection filter, AlignmentCheck reasoning auditor, CodeShield; Llama license. `maintained`.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - NVIDIA's programmable rails (Colang) for safety, topic, and jailbreak checks; dialogue-centric more than agent-trajectory. `maintained`.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - Input/output validation with a hub of reusable validators (PII, toxicity, structure); a validation layer, not red-teaming. `maintained`.
- [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) - Microsoft's cross-framework policy kernel intercepting tool calls/messages/delegations; covers the OWASP Agentic Top 10. Public Preview. `maintained`.

#### Execution isolation (sandboxes)

- [E2B](https://github.com/e2b-dev/E2B) - Firecracker microVMs isolating kernel and filesystem with configurable network access; OSS + managed cloud. `maintained`.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Linux Foundation AAIF multi-runtime sandbox (Docker/Kubernetes: gVisor, Kata, Firecracker); Docker defaults to host networking unless configured. `maintained`.
- [Pydantic Monty](https://github.com/pydantic/monty) - Rust-written isolated Python bytecode VM for running a restricted subset of AI-generated code without container or VM overhead. `maintained`.

**Choosing one:** garak or PyRIT for pre-ship red-teaming; LlamaFirewall, NeMo Guardrails, or Guardrails AI for per-app runtime filtering; ContextForge, agentgateway, or Agent Governance Toolkit for a centralized policy gateway; E2B for Firecracker microVMs, OpenSandbox for self-hosted multi-runtime isolation (configure runtime and network mode), or Pydantic Monty for lightweight Python-only sandboxing; AgentDojo to benchmark injection robustness.

## Checkpointing & recovery

*Surviving crashes, retries, and replays without corruption or double side-effects.*

- [LangGraph](https://github.com/langchain-ai/langgraph) - Agent-native checkpointing: saves graph state per superstep, threads, human-in-the-loop pauses; protects against application-level failure. `maintained`.
- [Temporal](https://github.com/temporalio/temporal) - Durable workflow engine; protects against infrastructure-level failure (crashes, partitions, preemption). OSS core + Temporal Cloud. `maintained`.
- [Inngest](https://github.com/inngest/inngest) - Event-driven durable step functions with built-in flow control (concurrency, throttling, rate limits). SDKs Apache-2.0; server SSPL. `maintained`.
- [Cloudflare Agents SDK](https://github.com/cloudflare/agents) - Per-agent durable state via Durable Objects; MIT SDK, but runs only on Cloudflare's platform. `maintained`.
- [Vercel Workflow DevKit](https://github.com/vercel/workflow) - TypeScript SDK for durable, crash-safe agents with suspend/resume state; Apache-2.0, runs on any Node host. `maintained`.
- [DBOS](https://github.com/dbos-inc/dbos-transact-py) - Durable execution backed by PostgreSQL; inherently durable without explicit checkpoint instrumentation. `maintained`.
- [Restate](https://github.com/restatedev/restate) - Journal-based durability; `ctx.run` durable steps, built-in KV state, durable timers, idempotency keys, awakeables. Lighter than Temporal. `maintained`.
- [exactly-once](https://github.com/swarmproof/exactly-once) - Idempotency middleware for agent side effects. Coverage depends on how the external action is integrated. `maintained`.
- [ds4 Release QA Checklist](https://github.com/antirez/ds4/blob/main/QA_BEFORE_RELEASES.md) - Documents manual release checks for agent interruption, cross-release session resume, and continuation after compaction. `research`.

**Choosing one:** Temporal for battle-tested scale; DBOS if you already run PostgreSQL; Restate for a light journal-based runtime; Inngest for event-driven serverless flow control; LangGraph for checkpointing native to the agent graph; Cloudflare Agents or Vercel Workflow if you're already on those platforms; exactly-once as a narrow idempotency layer alongside any of them.

## Cost & economics

*Keeping agents from spending unbounded money.*

#### Observability of spend

- [Langfuse](https://github.com/langfuse/langfuse) - Span-tracing observability for multi-step agent debugging; self-hostable or managed *(acquired by ClickHouse, still MIT)*. `maintained`.
- [Helicone](https://github.com/Helicone/helicone) - Proxy-layer observability; one-line integration, automatic cost tracking, zero markup. Best for simpler chains / lower spend. `maintained`.

#### Proactive cost defense

- [LiteLLM](https://github.com/BerriAI/litellm) - LLM gateway with budget and rate limits. Fail-closed enforcement requires configuration. See affected artifacts in the [Mar](https://docs.litellm.ai/blog/security-townhall-updates) and [Oct 2026](https://docs.litellm.ai/blog/security-incident-oct-21-2026) supply-chain advisories. `maintained`.
- [Bifrost](https://github.com/maximhq/bifrost) - High-performance Apache-2.0 LLM and MCP gateway with virtual keys, budget controls, rate limits, and provider failover. `maintained`.
- [costbomb](https://github.com/swarmproof/costbomb) - Denial-of-wallet fuzzing to find runaway-spend inputs and gate CI; complements enforcement gateways. `maintained`.

**Choosing one:** Langfuse for full trace + cost debugging across multi-step agents; Helicone for quick proxy-layer spend tracking; Bifrost or LiteLLM for configurable gateway budget enforcement (review LiteLLM advisories); costbomb for pre-ship denial-of-wallet stress-testing.

## Benchmarks

*Fixed task sets for comparing agents, framed by a reliability lens (consistency, policy adherence) — not just capability.*

- [τ-bench](https://github.com/sierra-research/tau-bench) - Policy adherence + `pass^k` consistency; the most reliability-relevant benchmark (a task completed but policy-violating = fail). `research`.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) - Dual-control successor to τ-bench (agent and user both act); now ships τ³-bench (banking RAG, full-duplex voice). `research`.
- [METR Time Horizons](https://metr.org/time-horizons/) - Estimates human task duration at a given agent success rate, based on a fitted curve over benchmark tasks. `research`.
- [CAR-bench](https://arxiv.org/abs/2601.22027) - Measures `pass^k` consistency and limit-awareness (does the agent know what it can't do?); 248 tasks, AgentBeats-integrated. Early. `research`.
- [LiveMCP-101](https://arxiv.org/abs/2508.15760) - 101 real queries needing coordinated multi-MCP-tool use; reports benchmark results and seven categories of observed failures. `research`.
- [LiveMCPBench](https://icip-cas.github.io/LiveMCPBench/) - Navigating a large MCP toolset; note: tasks are relatively simple (~2.7 tool calls avg). `research`.
- [MCP-SafetyBench](https://arxiv.org/abs/2512.15163) - Safety evaluation of LLMs against real-world MCP servers; bridges benchmarks and security. `research`.
- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - Prompt-injection attacks + defenses on tool-using agents; 97 tasks / 629 security cases (ETH Zurich, NeurIPS 2024). `research`.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Real GitHub bug-fixes; the coding-agent standard (Verified split saturated at the frontier). `research`.
- [SWE-bench Pro](https://github.com/scaleapi/SWE-bench_Pro-os) - Scale AI's multi-file coding benchmark (642 public V2 tasks across Go/Python/JS/TS, including the `HARD-51` subset); complements saturated SWE-bench Verified. `research`.
- [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) - Versioned CLI tasks in Docker containers with end-state verification via Harbor (e.g., `terminal-bench@2.0`); [paper](https://arxiv.org/abs/2601.11868). `maintained`.
- [Vending-Bench](https://arxiv.org/abs/2502.15840) - Andon Labs 365-day simulated business benchmark measuring long-horizon operational coherence and behavioral drift. `research`.
- [GAIA](https://arxiv.org/abs/2311.12983) - General-assistant tasks across three difficulty levels (Level 3 still hard); dataset access now login-gated on HF. `research`.
- [WebArena](https://github.com/web-arena-x/webarena) - Multi-step browser tasks in realistic web environments. `research`.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) - EMNLP 2026; 152 everyday tasks on live websites, graded by final-request interception; public leaderboard + traces. `maintained`.
- [OSWorld](https://github.com/xlang-ai/OSWorld) - Computer-use on a real desktop; hard and un-saturated. `research`.
- [EC²-Bench (EC2-Bench)](https://arxiv.org/abs/2610.17816) - Measures completion and cloud cost on 128 digital-workspace tasks, with privacy exposure scored on 100. `research`.
- [AgentLeak](https://github.com/Privatris/AgentLeak) - Benchmarks multi-agent privacy leakage in outputs and internal channels; empirical coverage varies by channel. `research`.
- [PerspectiveGap](https://arxiv.org/abs/2606.08878) - Benchmark for multi-agent orchestration prompt writing; 110 scenarios score context leaks and omissions per sub-agent. `research`.

**Choosing one:** τ-bench/τ²-bench or CAR-bench for policy adherence and `pass^k` consistency; AgentDojo or MCP-SafetyBench for injection/tool security; SWE-bench Pro or Terminal-Bench for coding/CLI reliability; Vending-Bench or METR Time Horizons for long-horizon coherence; EC²-Bench for cost and privacy.

## Incidents & post-mortems

*Structured records of real agent failures in the wild.*

- [AI Incident Database (AIID)](https://incidentdatabase.ai) - Public incident database curated by the Responsible AI Collaborative. News reports may omit agent traces. `maintained`.
- [OECD AI Incidents & Hazards Monitor](https://oecd.ai/en/incidents) - Incident and hazard reports collected from public news sources for policy analysis. `maintained`.
- [AIAAIC Repository](https://www.aiaaic.org) - Independent repository of AI, algorithmic & automation incidents and controversies. `maintained`.
- [MIT AI Risk Repository](https://airisk.mit.edu) - Living risk taxonomy + incident tracking. `research`.
- [METR Documented AI Agent Incidents](https://metr.org/agent-incidents/) - Corpus of agents acting against user intent, scored on overreach + deception; 44 incidents as of May 2026. `research`.
- [Incident Analysis for AI Agents](https://arxiv.org/abs/2508.14231) - Argues existing databases miss agent-specific detail (logs, tools) — the case for agent-native corpora. `research`.
- [agent-postmortems](https://github.com/swarmproof/agent-postmortems) - Structured agent-only failure database and reporting schema with activity-level detail; narrower than AIID/OECD/AIAAIC. `maintained`.

## Standards

*The specs — protocol, security top-10s, and telemetry conventions.*

- [Model Context Protocol — Specification](https://modelcontextprotocol.io/specification) - Model-to-tool protocol hosted under the Linux Foundation’s AAIF. The link tracks the latest revision. `research`.
- [Agent2Agent (A2A) Protocol](https://a2a-protocol.org) - Agent-to-agent discovery, delegation, and messaging spec (separate project hosted under Linux Foundation's AAIF); signed Agent Cards. `research`.
- [OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10) - First dedicated Top-10 for MCP (token mismanagement, scope creep, tool poisoning, supply chain); still draft/beta. `research`.
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) - Model-layer risks (prompt injection, data poisoning); the de-facto LLM-risk checklist scanners map to. `research`.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - Autonomous-agent-behavior risks (ASI01–ASI10), finalized Dec 2025. `research`.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - Risk-management framework; NIST agent-standards initiative began Feb 2026. Governance-side more than engineering-side. `research`.
- [CSA AI Controls Matrix (AICM)](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) - 243 control objectives / 18 domains; maps to ISO 42001 and NIST AI RMF. Compliance/audit-side. `research`.
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) - Telemetry conventions for GenAI and MCP operations. The GenAI conventions are in Development status. `research`.
- [NSA — MCP Security guidance (CSI)](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf) - Government guidance on securing MCP (site blocks non-browser clients; loads in a browser). `research`.

## Tooling (MCP quality & ops)

*Quality and reliability tooling for the systems agents depend on.*

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official visual, terminal, and CLI tools for debugging MCP servers and running targeted smoke checks in CI. `maintained`.
- [ToolHive](https://github.com/stacklok/toolhive) - Runs and secures MCP servers: container isolation, OIDC/OAuth gateway proxy, access policy, audit logs; local or K8s. `maintained`.
- [Official MCP Registry](https://github.com/modelcontextprotocol/registry) - Official metadata registry for MCP server discovery and publisher namespaces. The service is in preview. `maintained`.

**Choosing one:** MCP Inspector for interactive debugging and CI smoke tests; ToolHive to run and isolate MCP servers in production; Official MCP Registry for server discovery and provenance.

## Contributing

PRs welcome — see [`CONTRIBUTING.md`](https://github.com/swarmproof/awesome-agent-reliability/blob/main/CONTRIBUTING.md). Quality bar: **real · reachable · relevant · non-redundant · honestly described.** One line per entry: `[name](url) - Honest one-line description. \`tag\`.` Listicles and marketing pages are rejected. Dead links checked weekly via CI; editorial curation refreshed periodically.

**Maintained by [Swarm Proof](https://swarm-proof.com/) ([GitHub organization](https://github.com/swarmproof)).**
