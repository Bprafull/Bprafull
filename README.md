# Prafull B

### Applied AI engineer. Agent systems, guardrails, and measured results.

I build AI agents that survive production: the framing, the sizing, the guardrails, the evaluation, the controlled release, and then living with the system after go-live.

11 years in enterprise technology, 7 of them in automation centres of excellence. Since March 2026 I have been building and shipping my own agent systems, in public, with the numbers attached.

**Currently open to Applied AI and forward-deployed engineering roles.**

---

## What I work on

- **Agent architecture.** Single-agent and supervisor/worker topologies, tool and function calling, MCP tool servers, checkpointing and resumable runs, human-in-the-loop review gates.
- **Guardrails outside the model.** Input checks for injection and PII, tool-level role allow lists and idempotency, output checks that reject fabricated citations and unmasked data.
- **Evaluation as a build step.** Golden datasets, LLM-as-a-judge with rubrics, recall and leak-rate reporting, p50/p95 latency and cost per run, wired into CI.
- **Enterprise integration.** REST and OAuth 2.0, Salesforce, ServiceNow, Dataverse, SAP, Workday, SharePoint, Microsoft 365, and Workato recipes in production.

## Featured work

### [Plug-and-play AI agent control plane](https://github.com/Bprafull/plug-and-play-ai-agents)

Each agent ships as a modular pack with its manifest, prompts, tools, graph, policy docs and evaluation cases, so a new department agent goes live without waiting on the platform team.

- Three layers of permission enforced outside the model, backed by SQLite checkpoints and LangGraph interrupts for human review.
- A 25-case evaluation reporting Recall@3, RBAC leak rate, citation grounding, trajectory accuracy, p50/p95 latency and cost per run.
- Runs in CI and exposed over FastMCP, so it can be called from Claude Code or VS Code.
- Reproducible from a clean clone: 41 tests pass in under ten seconds, and the offline evaluation reruns to 45 of 45 checks.

`Python` `LangGraph` `FastAPI` `LanceDB` `FastMCP` `Pydantic v2` `GitHub Actions`

### [Evidence-gated research agent for drug repurposing](https://github.com/Bprafull/AI_lifesciences-drug-repurposing-agent)

Retrieval that prefers a local index and only reaches live PubMed when confidence drops below a measured threshold.

- **100% citation grounding, zero fabricated identifiers, 1.0 abstention accuracy** across 15 golden cases in 5 regimes.
- Failure made deterministic rather than model-dependent: broad drug classes and unverified citations are blocked in code.
- Benchmarked with a cross-model LLM judge (mean 2.60), with the weaker results published: the static shortlist hits 61.5% as live literature moves, and dual-pass judge agreement falls to 62.5% when a free router swaps models between passes.

`Python` `ChromaDB` `PubMed E-utilities` `ClinicalTrials.gov` `openFDA FAERS`

### Where LLM pipelines actually fail: two empirical studies

- [Silent data fabrication study](https://github.com/Bprafull/safety-for-silent-data-fabrication-study): across 36 extraction calls, a strict required-field schema produced plausible values in 3 of 6 corrupted cases. A nullable schema with an explicit escalation field produced nothing at all.
- [JSON schema safety study](https://github.com/Bprafull/safety-checks-json-schema-study): on unsafe prompts, refusal was 50% in free form and 100% under a strict schema, with no rise in over-refusal on benign borderline prompts.
- Methodology, prompt pairs, a blind QA audit and Clopper-Pearson intervals are published so the guardrail claims rest on measurement rather than preference.

### [Enterprise AI integration recipes](https://github.com/Bprafull/it-support-copilot-rag-guardrails-using-workato)

An omnichannel IT support copilot on a hub and spoke model: one callable recipe does the PII scrubbing, Confluence retrieval and model inference, reachable from Slack, Teams, Jira Service Management and ServiceNow.

Two sibling recipes: Zendesk to Salesforce incident orchestration completing in under 2 seconds, and Salesforce access provisioning with an immutable audit row and Slack notification.

These three repositories are the design record: architecture notes, event schema, screenshots and the webhook test script. The recipes themselves run inside Workato, so the repo documents the system rather than shipping runnable code.

`Workato` `LLM inference` `Salesforce` `Slack` `Confluence`

## Also built prototypes

- **[Sales Ops AI Agent](https://github.com/Bprafull/Sales_Ops_AI_Agent)**: an LLM agent for a B2B sales team, wrapped in the machinery that makes it safe to run. Versioned prompts and configs stamped on every run, input/tool/output guardrails in plain Python, a 13-task scenario suite plus a 16-pair golden set, human approval that `send_email` cannot bypass, one JSON trace per run and a monitoring dashboard. 15 tests. It is not deployed, and the README says so under Known limitations.
- **[AI Architect Agent](https://github.com/Bprafull/ai-architect-agent)**: takes a plain-English requirement to a sized agent architecture. Every traffic, token, prompt-cache, latency and monthly TCO figure is computed deterministically in Python before any LLM call, then a stack builder applies compatibility guardrails and exports an executive blueprint and a runnable starter repo from Jinja templates. 47 tests.
- **[Mini research multi-agent](https://github.com/Bprafull/Ai_mini_research_multi-agent)**: a four-step LangChain pipeline (search, read, write, critic) built to practise LCEL handoffs across a CLI and a Streamlit UI. A learning piece, and labelled as one.

Across the repositories above, 103 tests pass from a clean clone with no API key and no network access.

## Before this

- **CAI Info India, Software Engineer (Intelligent Automation).** Built an invoice processing system for a US trailer manufacturer running ~16,000 invoices a month across four unattended robots, cutting processing time by 70%. Delivered end to end with the client's CIO and engineering team, and found a duplication bug that could have paid vendors twice at that volume.
- **VMware, Senior Business Analyst, Automation CoE.** Designed and supported a 300-automation estate, wrote the reusable component library and delivery templates reused on 18+ projects, and cut recurring service request tickets by ~40% through root-cause automation.

## Stack

| Area | Tools |
| :--- | :--- |
| Agent engineering | Python, FastAPI, Pydantic v2, LangGraph, FastMCP and MCP tool servers, ChromaDB, LanceDB, SQLite checkpointing, GitHub Actions |
| Models and evaluation | OpenAI and OpenRouter in production, prompt versioning, LLM-as-a-judge, golden datasets, citation grounding, tracing, cost per run |
| Enterprise integration | REST and JSON, OAuth 2.0, Salesforce, ServiceNow, Dataverse and Dynamics 365, SAP, Workday, Active Directory, SSO and SAML, Azure Blob, SharePoint, Microsoft 365, Workato |
| Automation platforms | UiPath Studio and Orchestrator, REFramework, Document Understanding, Integration Service, UiPath Insights, VBA, VB.NET |
| Data | SQL, pandas, NumPy, Tableau, Power BI and DAX, Looker |

## Elsewhere

- LinkedIn: [linkedin.com/in/prafull-b-1544775b](https://www.linkedin.com/in/prafull-b-1544775b/)
- Email: prafull.b1989@gmail.com

---

*Every project above ships with its methodology and its weaker results included. The point is not that the systems work. The point is that you can check.*
