# incident-triage-agent

An LLM agent that triages production incidents the way an on-call SRE does: it reads the alert, gathers context across Prometheus/Loki, the Kubernetes/OpenShift control plane, and the cloud account, reasons about the likely cause, and recommends the runbook most likely to resolve it — with a confidence score and the evidence it used. A human stays in the loop on the final call.

Built with [LangGraph](https://langchain-ai.github.io/langgraph/), the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), and the Anthropic Claude API.

> This is a public, synthetic-data reimplementation of an AI-assisted triage workflow I built for a regulated multicloud SaaS platform. No proprietary data, runbooks, or infrastructure details are included — everything here runs against generated sample telemetry.

---

## The problem

When a production alert fires, the expensive part usually isn't the fix — it's the *context gathering* before the fix. An engineer pivots across the metrics dashboard, the log aggregator, `kubectl`/`oc`, and the cloud console, reconstructing what changed and which of a hundred runbooks applies. For recurring incidents this is pure toil, and it stretches MTTR for no good reason.

`incident-triage-agent` automates the first pass: it does the cross-system evidence collection, proposes a hypothesis, and points to a runbook — so the engineer starts from a briefed position instead of a blank terminal. **The agent recommends; it does not act.**

## What it does

Given an incoming alert, the agent:

1. **Ingests** the alert and its firing context (Prometheus alert + correlated Loki logs).
2. **Gathers context** through MCP tools across three layers:
   - **Telemetry** — metrics and logs around the alert window.
   - **Cluster state** — Kubernetes/OpenShift pod status, events, and resource conditions.
   - **Cloud state** — relevant managed-service and networking state (e.g. database, VPC).
3. **Reasons** over the assembled evidence with Claude to form a ranked hypothesis.
4. **Recommends** the best-matching runbook, with a confidence score and a citation of the signals that drove the decision.
5. **Defers** to a human for validation and execution.

## Architecture

```
                        ┌────────────────────────────┐
 Prometheus / Loki ───▶ │   Alert ingestion          │
                        └─────────────┬──────────────┘
                                      │  normalized Incident
                                      ▼
                        ┌────────────────────────────┐       MCP tool layer
                        │   LangGraph triage flow     │ ──▶   ├─ runbook_search
                        │                             │ ◀──   ├─ cluster_state (k8s/OpenShift)
                        │  ingest → gather_context →  │       └─ cloud_state   (AWS-style)
                        │  hypothesize → recommend    │
                        └─────────────┬──────────────┘
                                      │  recommendation + confidence + evidence
                                      ▼
                        ┌────────────────────────────┐
                        │   Human-in-the-loop review  │
                        └────────────────────────────┘
```

Orchestration is a LangGraph state machine; each context source is an independent MCP server, so tools are composable and testable in isolation. The reasoning node runs on the Claude API. See [`DESIGN.md`](./DESIGN.md) for the state graph, tool contracts, and eval design.

## Tech stack

| Layer            | Choice                                              |
|------------------|-----------------------------------------------------|
| Orchestration    | LangGraph                                           |
| Tool interface   | Model Context Protocol (MCP)                         |
| Reasoning        | Anthropic Claude API                                |
| Telemetry source | Synthetic Prometheus alerts + Loki log samples      |
| Language         | Python 3.11+                                         |

## Roadmap

| Milestone | Scope                                                              | Status   |
|-----------|--------------------------------------------------------------------|----------|
| **M1**    | Repo, README, design doc, milestone roadmap                        | ✅ Done   |
| **M2**    | MCP server exposing runbook search over a sample runbook corpus    | Planned  |
| **M3**    | Alert ingestion from sample Prometheus/Loki data                   | Planned  |
| **M4**    | LangGraph triage flow: alert → context → hypothesis → runbook      | Planned  |
| **M5**    | Eval harness: does it pick the right runbook on labeled scenarios? | Planned  |
| **M6**    | Write-up + walkthrough                                             | Planned  |

## Getting started

> Scaffolding lands in M2. Today the repo is the design and the roadmap.

```bash
# planned
git clone https://github.com/JoeshuaDiaz95/incident-triage-agent.git
cd incident-triage-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export ANTHROPIC_API_KEY=sk-...   # reasoning backend
```

## Planned repo layout

```
incident-triage-agent/
├── README.md
├── DESIGN.md
├── agent/                 # LangGraph triage flow (M4)
├── mcp_servers/
│   ├── runbook_search/    # M2
│   ├── cluster_state/     # M3 / M4
│   └── cloud_state/       # M3 / M4
├── data/                  # synthetic alerts, logs, runbooks (M3)
└── evals/                 # labeled scenarios + harness (M5)
```

## License

MIT — see `LICENSE`.
