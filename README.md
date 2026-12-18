# KubePilot

**An autonomous, multi-agent, self-healing platform for Kubernetes.**

KubePilot watches one or more Kubernetes clusters, detects failing workloads and nodes, finds the root cause with an LLM investigator, plans a fix, has it reviewed by an independent Guardian agent and a deterministic policy engine, executes it (or asks a human), verifies the result, and learns from every outcome.

It works with any cluster reachable through a `kubectl` context (AKS, kind, minikube, EKS, GKE, on-prem), so it is not tied to one cloud provider.

> PFE (end-of-studies) project — ISAMM, built during an internship at BigApps.

---

## Table of contents

- [How it works in 30 seconds](#how-it-works-in-30-seconds)
- [Architecture](#architecture)
- [The fleet cycle: detect → classify → dispatch](#the-fleet-cycle-detect--classify--dispatch)
- [The remediation workflow (LangGraph)](#the-remediation-workflow-langgraph)
- [The agents](#the-agents)
- [Safety model](#safety-model)
- [Memory and learning](#memory-and-learning)
- [Background checks: security and capacity](#background-checks-security-and-capacity)
- [Dashboard and API](#dashboard-and-api)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Testing, benchmarks and chaos](#testing-benchmarks-and-chaos)
- [Observability and debugging](#observability-and-debugging)

---

## How it works in 30 seconds

1. Every `CYCLE_INTERVAL_MS` (30 s by default), the **Orchestrator** collects pods, nodes and events from every configured cluster.
2. An LLM **classifies** them into incidents (type, scope, severity, `SIMPLE` / `COMPLEX`). Deterministic checks then correct any misclassification.
3. Incidents are **deduplicated, grouped and queued** in Redis, then dispatched to parallel workflows with per-resource locks.
4. Each workflow runs a **LangGraph state machine**: Fast Path or Investigator → Planner → Guardian → Policy → Executor → Reflexion.
5. Risky or non-reversible actions wait for **human approval**. After 3 failed attempts the incident is **escalated**.
6. The **Reflection** agent stores every outcome in episodic memory (MongoDB + Qdrant) and derives rules that make future decisions better.

---

## Architecture

```mermaid
flowchart TB
    subgraph UI["Interface"]
        DASH["React dashboard<br/>(dashboard-ui)"]
        CHAT["Ops chat<br/>(LLM + kubectl tools)"]
    end

    subgraph API["API server (Express)"]
        REST["REST routes<br/>approvals, escalations, issues,<br/>security, capacity, RBAC, policies…"]
        SSE["SSE live streams<br/>logs, workflows, notifications"]
        AUTH["Auth + RBAC<br/>admin / scoped users"]
    end

    subgraph CORE["Agent pipeline"]
        ORCH["Orchestrator<br/>(fleet cycle)"]
        GRAPH["LangGraph workflow<br/>FastPath · Investigator · Planner<br/>Guardian · Policy · Executor · Reflexion"]
        BG["Background engines<br/>security · capacity · connectivity"]
    end

    subgraph MEM["Memory & learning"]
        REDIS[("Redis<br/>short-term memory<br/>dedup · queue · locks")]
        MONGO[("MongoDB<br/>audit · history · episodes<br/>users · escalations")]
        QDRANT[("Qdrant<br/>semantic episodic memory")]
    end

    subgraph INFRA["Infrastructure"]
        K8S["Kubernetes clusters<br/>(any kubectl context)"]
        PROM["Prometheus / Grafana"]
        LLM["LLM provider<br/>(OpenAI-compatible)"]
        NOTIF["Slack · Teams · Email"]
    end

    DASH --> REST
    DASH <-.-> SSE
    CHAT --> REST
    REST --> AUTH
    REST --> CORE
    ORCH --> GRAPH
    ORCH --> BG
    GRAPH --> REDIS
    GRAPH --> MONGO
    GRAPH --> QDRANT
    ORCH --> K8S
    GRAPH --> K8S
    BG --> K8S
    GRAPH --> PROM
    GRAPH --> LLM
    ORCH --> LLM
    CORE --> NOTIF
```

| Layer | Role | Main code |
|---|---|---|
| Interface | Dashboard, approvals, live workflows, chat | `dashboard-ui/` |
| API server | REST + SSE, auth, rate limiting, notifications | `src/api/` |
| Agent pipeline | Orchestrator, LangGraph workflow, background engines | `src/agents/`, `src/orchestrator/` |
| Safety | Policy engine, risk engine, circuit breaker, fallback planner | `src/policy/`, `src/risk/`, `src/resilience/` |
| Memory & learning | Short-term (Redis), episodic (MongoDB + Qdrant), rules | `src/memory/` |
| Infrastructure | `kubectl` / Helm / Kubernetes client, Prometheus | `src/tools/`, `src/monitoring/` |

---

## The fleet cycle: detect → classify → dispatch

The `OrchestratorAgent` (`src/agents/orchestratorAgent.js`) runs a guarded loop. Only one cycle runs at a time.

```mermaid
sequenceDiagram
    autonumber
    participant O as Orchestrator
    participant K as Clusters
    participant L as LLM classifier
    participant R as Redis (short memory)
    participant W as LangGraph workflows

    O->>K: Gather pods, nodes, events (up to CLUSTER_CONCURRENCY clusters in parallel)
    O->>O: Group signals by namespace
    O->>L: Classify each namespace + node set
    L-->>O: Incidents (type, scope, severity, SIMPLE/COMPLEX)
    O->>O: Deterministic corrections<br/>(wrong scope, wrong cluster, missing deployment,<br/>over-called SIMPLE → COMPLEX)
    O->>R: Dedup, skip resources already escalated or silenced
    O->>R: Resolve dispatch keys (correlated incidents share a group)
    O->>R: Enqueue groups by priority (severity score)
    O->>R: Dequeue up to ISSUE_CONCURRENCY groups
    O->>R: Acquire per-resource lock
    O->>W: runWorkflow(group)
    W-->>R: Release lock when finished
```

Points worth noting:

- **Classification is double-checked.** The LLM classifies, then code verifies. For example, an incident is only `SIMPLE` if it is pod-scoped and the sibling/controller checks pass. Node and cluster incidents are always `COMPLEX`.
- **Correlated incidents are handled together.** Incidents with the same correlation tag in a namespace are pinned to one dispatch key for 30 minutes, so one workflow fixes the shared root cause instead of several workflows fighting each other.
- **No double work.** Redis provides dedup, a priority queue and per-resource locks. If Redis is unreachable, nothing is dispatched (this is fail-safe on purpose).

---

## The remediation workflow (LangGraph)

Each dispatched group runs through a compiled `StateGraph` defined in `src/orchestrator/graph.js`. The same graph can be opened in **LangGraph Studio** (`npm run studio`).

```mermaid
stateDiagram-v2
    [*] --> FastPath: 1 incident, SIMPLE
    [*] --> Investigator: COMPLEX or several incidents

    FastPath --> Planner: evidence sufficient
    FastPath --> Investigator: escalate (seed evidence passed on)

    Investigator --> Planner

    Planner --> Guardian: plan has commands
    Planner --> Reflexion: all steps are no-op
    Planner --> Investigator: plan blocked

    Guardian --> Policy

    Policy --> Executor: approved (or human-approved)
    Policy --> Investigator: rejected, retry with feedback
    Policy --> Reflexion: escalated / blocked / nothing left

    Executor --> Reflexion: verified fixed
    Executor --> Investigator: not fixed, retry with failure context

    Reflexion --> [*]
```

The workflow state (`WorkflowState`) carries the incidents, the RCA report, the plan, per-step items, the attempt counter, `blockReason` and `lastAttemptFailure`. Each retry loop sends the Investigator **why the last attempt failed**, so it re-diagnoses instead of repeating itself. The loop is bounded by `MAX_FIX_ATTEMPTS = 3`.

### Example: a crash-looping pod

1. The Orchestrator classifies `CrashLoopBackOff` on `checkout-api` as `COMPLEX`, `high` severity.
2. The **Investigator** pulls logs, events and controller history across layers. It finds `OOMKilled` (exit 137) and sets the root cause layer to `application` with high confidence.
3. The **Planner** proposes `increase_memory` on the Deployment (reversible, `MEDIUM` risk).
4. The **Guardian** checks that the command actually addresses an OOM (a plain restart would be rejected) and approves.
5. **Policy** validates the command against the allowed action set and blast-radius rules. It runs in dry-run mode unless live execution is enabled.
6. The **Executor** applies the fix and waits until the resource is healthy.
7. **Reflexion** stores the episode. Next time a similar OOM appears, the Guardian sees what worked.

---

## The agents

| Agent | File | What it does |
|---|---|---|
| **Orchestrator** | `agents/orchestratorAgent.js` | Fleet cycle: gather signals, classify incidents, dedup, group, prioritize, dispatch. |
| **Fast Path** | `agents/fastPath.js` | Cheap diagnosis for simple, isolated pod incidents. Escalates to the full Investigator when the evidence is not enough. |
| **Investigator** | `agents/investigator.js`, `investigatorAgent.js` | Tool-using RCA agent. Runs sanitized, read-only `kubectl` commands and reports root cause, confidence and per-layer findings across 11 layers. |
| **Planner** | `agents/planner.js`, `plannerAgent.js` | Turns the RCA into ordered steps (action, command, risk, reversibility). Uses the deterministic fallback planner when the LLM is down. |
| **Guardian** | `agents/guardianAgent.js` | Independent reviewer, optionally on a separate model/key. Verdicts: `APPROVE`, `MODIFY`, `REJECT`, `DELEGATE_HUMAN`. Stricter on `staging` and `production` tiers. Fails closed. |
| **Policy engine** | `policy/policyEngine.js` | Deterministic rules that LLMs cannot override (see [Safety model](#safety-model)). |
| **Executor** | `agents/executor.js` | Runs approved steps, verifies health afterwards, rolls back what succeeded if a later step fails. |
| **Reflection** | `agents/reflectionAgent.js` | Post-mortem of each workflow. Feeds episodic memory and the rule engine, and gives context to the Guardian. |
| **Root-cause fit assessor** | `agents/rootCauseFitAssessor.js` | Advisory check that the proposed action can really address the root cause. |

### The 11 investigation layers

The Investigator classifies findings into canonical layers so that fixes target the cause and not the symptom:

```mermaid
flowchart LR
    A[application<br/>logs, crashes, exit codes] --- B[image<br/>pull errors, registry, tags]
    B --- C[pod<br/>lifecycle, probes, restarts]
    C --- D[controller<br/>Deployments, StatefulSets]
    D --- E[network<br/>Services, DNS, ingress, CNI]
    E --- F[storage<br/>PV/PVC, mounts, capacity]
    F --- G[config<br/>ConfigMaps, Secrets, env]
    G --- H[rbac<br/>roles, bindings, SAs]
    H --- I[node<br/>pressure, taints, kubelet]
    I --- J[api<br/>API server, admission]
    J --- K[cloud<br/>provider resources, quotas]
```

Supporting analyzers feed the agents with signals: `podAnalyzer`, `nodeAnalyzer`, `eventAnalyzer` (with persistence thresholds), `clusterAnalyzer`, `nodeHotspotCorrelator`, `changeCorrelationEngine` and `nodeConditions`.

---

## Safety model

KubePilot is built so that **no single LLM decision can change a cluster on its own**. Every action passes several independent gates:

```mermaid
flowchart TD
    P[Planner step] --> G{Guardian<br/>LLM review}
    G -- REJECT --> RI[Re-investigate<br/>or escalate after 3 attempts]
    G -- DELEGATE_HUMAN --> ESC[Immediate escalation]
    G -- APPROVE / MODIFY --> PE{Policy engine<br/>deterministic rules}
    PE -- rejected --> RI
    PE -- approved --> RK{Risk HIGH?<br/>Guardian asks approval?<br/>Not reversible?}
    RK -- yes --> HA{Human approval<br/>dashboard}
    HA -- denied / timeout --> BLK[Blocked + audited]
    HA -- approved --> EX
    RK -- no --> EX[Executor<br/>dry-run unless live enabled]
    EX --> V{Verified healthy?}
    V -- no --> RB[Rollback succeeded steps<br/>retry with failure context]
    V -- yes --> OK[Fixed ✓]
```

**Policy rules** (examples from `src/policy/policyEngine.js`):

- Only a fixed action set is allowed: `restart`, `rollback`, `scale_down`, `increase_memory`, `delete_pod`, `noop`, `cordon_node`, `drain_node`, `uncordon_node`.
- Commands are sanitized (no shell characters, balanced quotes, no empty commands).
- Never delete a Deployment, Namespace or similar resource automatically (blast-radius floor).
- No `--force` deletes. No deleting controller-owned pods (they come back). No mutating Job pods.
- No `delete_pod` on bare pods (nothing would recreate them), so escalate instead.
- If a recent deployment change is detected, only a rollback is allowed (change correlation).
- Nodes: never drain a control-plane node, respect PodDisruptionBudgets, block repeated drain attempts.

**Other safety features:**

- **Dry-run by default.** `ALLOW_LIVE_KUBECTL_EXECUTION` must be set to `true` on purpose to mutate a real cluster.
- **Human-in-the-loop.** HIGH risk, non-reversible, or Guardian-flagged steps wait for approval in the dashboard.
- **Escalation.** After 3 failed attempts, or on `DELEGATE_HUMAN`, the incident goes to the escalation queue with its RCA, with a 30-minute cooldown.
- **LLM circuit breaker + fallback planner.** If the LLM keeps failing, the circuit opens and a deterministic planner takes over (`FALLBACK_ENABLED`).
- **Audit trail.** Every blocked, approved and executed action is written to the audit log in MongoDB.
- **Silences.** Operators can silence known issues so they are not re-dispatched.

---

## Memory and learning

```mermaid
flowchart LR
    WF[Workflow outcome] --> REF[Reflection agent]
    REF --> EP[(Episodic memory<br/>MongoDB + Qdrant)]
    REF -- failure --> RE[Rule engine<br/>repeated-failure patterns]
    RE --> RULES[(Learned rules)]
    EP -- structural + semantic matches --> GUARD[Guardian context]
    RULES --> GUARD
    ST[(Short memory<br/>Redis)] -- attempt counts,<br/>incident stages --> GRAPH[Next workflow]
```

| Memory | Store | Used for |
|---|---|---|
| Short-term | Redis (`memory/shortMemory.js`) | Dedup, dispatch groups, priority queue, resource locks, attempt counters, incident stage |
| Episodic | MongoDB + Qdrant (`memory/episodicMemory.js`, `vectorStore.js`) | Past incidents with fingerprint, actions taken and outcome; similarity search with embeddings |
| Rules | `memory/ruleEngine.js` | Patterns of repeated failures, so the same wrong fix is not tried again |
| Temporal | `memory/temporal.js` | Recent event history per resource |

Qdrant is optional. Without it, episodic memory and learned rules are disabled and everything else keeps working.

---

## Background checks: security and capacity

Besides incident remediation, each cycle can run background engines (`src/agents/backgroundChecks.js`), each behind its own feature flag:

| Engine | Flag | Detects |
|---|---|---|
| Connectivity alerts | `CONNECTIVITY_ALERTS_ENABLED` | Unreachable clusters |
| Capacity forecast | `CAPACITY_FORECAST_ENABLED` | Resource trends (EWMA / weighted linear regression) and headroom exhaustion |
| RBAC drift | `RBAC_DRIFT_ENABLED` | RBAC changes compared to a baseline |
| RBAC posture | `RBAC_POSTURE_ENABLED` | Over-privileged roles, risky bindings |
| Workload hardening | `WORKLOAD_HARDENING_ENABLED` | Privileged containers, missing security context, etc. |
| Network exposure | `NETWORK_EXPOSURE_ENABLED` | Publicly exposed services, missing NetworkPolicies |
| Secrets hygiene | `SECRETS_HYGIENE_ENABLED` | Secret handling issues |

Findings are shown on the Security, Hardening, Network, Secrets, RBAC and Capacity pages of the dashboard.

---

## Dashboard and API

The React dashboard (`dashboard-ui/`, Vite) talks to the Express API (`src/api/server.js`) over REST and Server-Sent Events.

**Pages:** Dashboard · Live workflow · Issues · Escalations · History · Agents · Cluster health · Capacity · Autoscaling · Security · Hardening · Network · Secrets · RBAC · RBAC sync · Policies · Chat · Notifications settings · Users · Profile · Extensions.

**Main features:**

- **Approval queue** with the AI-generated RCA, the proposed command and the Guardian's note.
- **Live workflow view**: follow each incident node by node as it moves through the graph.
- **Escalations**: claim, assign and resolve incidents the agents could not fix.
- **Ops chat**: an LLM assistant with tools such as `get_pod_logs`, `describe_pod`, `get_pod_events`, `list_pods`, `get_node_status`, `query_prometheus` and `get_escalations`.
- **Users and permissions**: `admin` role plus users scoped by cluster and namespace, synced with Kubernetes RBAC.
- **Notifications**: in-app, Slack, Microsoft Teams and email. Channel secrets are encrypted with AES-256-GCM.

---

## Project structure

```txt
kubepilot/
├── index.js                 # Entry point: config, DB, API server, Prometheus forward, agent loop
├── langgraph.json           # LangGraph Studio config (graph: src/orchestrator/graph.js)
├── config/
│   └── clusters.yaml        # Clusters to manage (name, kube context, tier, namespaces)
├── src/
│   ├── agents/              # Orchestrator, FastPath, Investigator, Planner, Guardian,
│   │                        # Executor, Reflection, analyzers, security/capacity engines
│   ├── orchestrator/        # LangGraph StateGraph, schemas, issue keys
│   ├── policy/              # Deterministic policy engine + action risk params
│   ├── risk/                # Risk scoring
│   ├── resilience/          # LLM circuit breaker, fallback planner
│   ├── memory/              # Redis short memory, episodic memory, Qdrant, rule engine
│   ├── monitoring/          # Prometheus client, workflow/incident tracers, metrics
│   ├── api/                 # Express server, routes, stores, middleware (auth, SSE, rate limit)
│   ├── services/            # Chat, notifications, users, permissions, RBAC sync, capacity
│   ├── tools/               # kubectl, Helm, Kubernetes client, pod health checks
│   ├── db/                  # MongoDB connection and models
│   └── audit/               # Audit logger
├── dashboard-ui/            # React + Vite dashboard
├── benchmark/               # Benchmark runner, scenarios, results
├── chaos/                   # Chaos Mesh experiments (pod-kill, cpu/memory stress, network delay)
├── demo/                    # Demo workloads
└── scripts/                 # Start/stop, monitoring install, verification and test scripts
```

---

## Getting started

### Requirements

- Node.js ≥ 20
- `kubectl` and Helm
- A Kubernetes cluster (minikube or kind work for local testing)
- MongoDB (required)
- Redis (required for dispatching; without it no incident is dispatched)
- Qdrant (optional, for episodic memory)
- An OpenAI-compatible LLM endpoint and API key

### 1. Install

```bash
git clone https://github.com/chedlyklaa/kubepilot.git
cd kubepilot
npm install
cd dashboard-ui && npm install && cd ..
```

### 2. Configure

```bash
cp .env.example .env
# Fill in at least: MONGODB_URI, OPENAI_API_KEY, OPENAI_MODEL, NOTIFICATION_SECRET
# Generate NOTIFICATION_SECRET with: openssl rand -hex 32
```

List the clusters to manage in `config/clusters.yaml`:

```yaml
clusters:
  - name: minikube
    context: minikube      # any context from `kubectl config get-contexts`
    tier: dev              # dev | staging | production (Guardian strictness)
    namespaces:
      - '*'
```

For AKS, fetch the context first with `az aks get-credentials --resource-group <rg> --name <cluster>`.

### 3. Start the local stack (optional)

```bash
./scripts/start.sh               # minikube, Qdrant, Redis, Prometheus + Grafana
./scripts/start.sh --no-monitoring
```

If `PROMETHEUS_URL` points to localhost, KubePilot port-forwards Prometheus automatically and installs `kube-prometheus-stack` with Helm if the `monitoring` namespace is missing.

### 4. Run

```bash
npm run dev                      # API + autonomous agent loop (nodemon)
npm start                        # same, without reload

cd dashboard-ui && npm run dev   # dashboard on http://localhost:5173
```

Other modes:

```bash
node index.js --task "why is checkout-api restarting?" --cluster minikube   # one-off task
npm run benchmark                                                          # benchmark mode
npm run studio                                                             # LangGraph Studio
```

---

## Configuration

All variables are documented in `.env.example`. The most important ones:

| Variable | Default | Meaning |
|---|---|---|
| `CYCLE_INTERVAL_MS` | `30000` | Time between fleet cycles |
| `CLUSTER_CONCURRENCY` | `3` | Clusters scanned in parallel |
| `ISSUE_CONCURRENCY` | `3` | Workflows running in parallel |
| `ALLOW_LIVE_KUBECTL_EXECUTION` | `false` | `false` = dry-run. Only set `true` on purpose |
| `FALLBACK_ENABLED` | `true` | Deterministic planner when the LLM circuit is open |
| `CHANGE_CORRELATION_ENABLED` | `false` | Force rollback when a recent rollout caused the issue |
| `CAPACITY_FORECAST_ENABLED` | `false` | Capacity forecasting engine |
| `GUARDIAN_API_KEY` / `GUARDIAN_MODEL` | falls back to `OPENAI_*` | Separate model for the Guardian |
| `EVENT_MIN_COUNT`, `EVENT_RECENT_WINDOW_MS` | `3`, `120000` | Event persistence thresholds (avoid reacting to one-off events) |
| `NODE_CPU_SAT_THRESHOLD`, `NODE_MEM_SAT_THRESHOLD` | `0.90` | Node saturation thresholds |
| `LANGCHAIN_TRACING_V2` | `false` | LangSmith tracing per graph node |

> ⚠️ KubePilot is meant for test and demo clusters. Do not enable live execution on production clusters.

---

## Testing, benchmarks and chaos

```bash
npm test                 # Vitest unit tests (graph routing, policy, guardian, planner, memory…)
npm run benchmark        # Scenario benchmark (benchmark/scenarios/scenarios.yaml)
```

- **Benchmark** (`benchmark/`): injects real failure scenarios (crash loops, bad config, image errors, cascades, rollbacks, isolation and more) and scores detection, precision on healthy resources, correct actions, resolution rate and latency. Results are saved in `benchmark/results/`.
- **Chaos experiments** (`chaos/`): Chaos Mesh manifests for pod-kill, CPU stress, memory stress and network delay.
- **Verification scripts** (`scripts/verify-*.js`, `scripts/test-*.js`): targeted checks such as Guardian fail-closed behaviour, dry-run execution, fast-path bounded evidence and orchestrator classification. There is also a 20-related-incidents stress test.

---

## Observability and debugging

- **Workflow traces**: every run is saved with per-node timing and token usage (`monitoring/workflowTracer.js`) and shown live in the dashboard.
- **Per-pod decision tracer**: `logs/<workflowId>.jsonl`, explored with `node scripts/trace-cli.js` (`trace pod` / `trace incident`).
- **Short memory inspection**: `node scripts/shortmemory-cli.js`.
- **LangGraph Studio + LangSmith**: visual graph debugging and per-node tracing.
- **Prometheus / Grafana**: cluster metrics, also used by the Investigator and the ops chat.

---

## Author

**Mohamed Chedly Klaa** — software engineering graduate, ISAMM
PFE project carried out at BigApps · [LinkedIn](https://www.linkedin.com/in/chedly-klaa/) · [GitHub](https://github.com/chedlyklaa)
