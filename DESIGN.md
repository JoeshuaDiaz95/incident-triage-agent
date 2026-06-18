# Design — incident-triage-agent

This document describes the architecture, component contracts, and evaluation approach. It is the source of truth for the M2–M6 build.

## Context and motivation

In production SRE work, the latency between an alert firing and a human forming a working hypothesis is dominated by cross-system context assembly: metrics, logs, cluster state, and cloud state each live behind a different tool. For recurring incident classes, that assembly is deterministic enough to automate — freeing the engineer to validate and act rather than gather.

This project reimplements that first-pass triage as a composable agent, using only synthetic data, so the design can be shared publicly.

## Goals

- From a single alert, produce a ranked hypothesis and a recommended runbook, with cited evidence and a confidence score.
- Keep each context source independent and individually testable (one MCP server per source).
- Keep a human in the loop: the agent recommends, never executes.
- Be measurable: every change is judged against a labeled eval set, not vibes.

## Non-goals

- Auto-remediation or closed-loop control.
- Integration with real clusters or cloud accounts (synthetic data only).
- A general-purpose chatbot. The surface area is incident triage.

## Architecture

### Orchestration: LangGraph state machine

State flows through four nodes:

1. **`ingest`** — normalize the incoming alert and correlated logs into a typed `Incident` object.
2. **`gather_context`** — fan out to the MCP tool layer; collect telemetry, cluster, and cloud evidence into the incident's context bundle.
3. **`hypothesize`** — Claude reasons over the bundle and produces a ranked list of candidate causes with the signals that support each.
4. **`recommend`** — match the top hypothesis to the runbook corpus, attach a confidence score and evidence citations, and emit the recommendation.

Shared state is a typed `Incident` record that accumulates fields as it moves through the graph, so each node is pure with respect to that state and unit-testable on its own.

### Tool layer: MCP servers

| Server           | Tool(s)                          | Returns                                    |
|------------------|----------------------------------|--------------------------------------------|
| `runbook_search` | `search(query) -> [runbook]`     | Ranked runbook matches with snippets       |
| `cluster_state`  | `pods`, `events`, `conditions`   | k8s/OpenShift state around the namespace   |
| `cloud_state`    | `service_status`, `network`      | Managed-service and networking state       |

Each server is a standalone MCP process; the agent is a client. Nothing in the reasoning loop knows *how* a given tool fetches its data, so a synthetic backend today can be swapped for a real one later without touching the graph. This boundary is the main design bet: it keeps the agent honest about depending only on tool contracts, not implementations.

### Reasoning: Claude API

Claude is the reasoning node. The `hypothesize` prompt requires the model to (a) cite the specific signals it used, (b) rank alternatives rather than commit to one, and (c) express low confidence when evidence is thin. The point is an **auditable** output: the human reviewer gets a hypothesis with its supporting evidence attached, not an opaque verdict.

## Data (synthetic)

- **Alerts** — generated Prometheus alert payloads across a small set of incident classes (e.g. resource exhaustion, crash-looping workload, dependency/connection failure, stuck finalizer/cleanup).
- **Logs** — Loki-style log snippets correlated to each alert window.
- **Cluster/cloud state** — fixtures representing pod/event/condition and managed-service/network state for each scenario.
- **Runbooks** — a small synthetic corpus, each keyed to an incident class.

All data is fabricated for demonstration. No proprietary runbooks, telemetry, or topology are included.

## Evaluation (M5)

The agent is only as good as its runbook hit rate. The eval set is a list of labeled scenarios — each pairs a synthetic alert (+ its context fixtures) with the *correct* runbook. The harness runs the full graph per scenario and scores:

- **Top-1 accuracy** — did it recommend the right runbook?
- **Top-k recall** — was the right runbook in its ranked candidates?
- **Calibration** — when it was confident, was it right? (high-confidence misses are the dangerous failure mode)

This turns "the agent feels smart" into a number that moves when the prompt, tools, or model change.

## Risks and limitations

- **Hallucinated confidence.** Mitigated by requiring evidence citations and abstention, and by tracking calibration in evals. Human-in-the-loop is the backstop.
- **Context gaps.** If a tool returns thin or missing data, the agent must degrade to low confidence rather than guess; eval scenarios include sparse-context cases to enforce this.
- **Synthetic ≠ production.** The data is illustrative; the value on display is the architecture and the eval discipline, not production accuracy numbers.

## Build sequence

- **M2** — `runbook_search` MCP server over the sample corpus; standalone, testable.
- **M3** — alert ingestion + the `cluster_state` / `cloud_state` fixtures and servers.
- **M4** — wire the four-node LangGraph flow end to end.
- **M5** — the eval harness and the labeled scenario set.
- **M6** — write-up and walkthrough.
