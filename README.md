# Argus

### Agentic operating system for data teams.

![Status](https://img.shields.io/badge/status-V0%20in%20progress-orange)
![Version](https://img.shields.io/badge/version-V0%20MVP-blue)
![Stack](https://img.shields.io/badge/stack-LangGraph%20%7C%20Airflow%20%7C%20dbt%20%7C%20Neo4j%20%7C%20Qdrant-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## What Is Argus

Argus is an operational intelligence layer that runs on top of your existing data stack — Airflow, dbt, Delta Lake, Great Expectations — and makes it self-aware.

Named after Argus Panoptes of Greek mythology, the all-seeing giant with a hundred eyes, Argus watches everything in your data ecosystem simultaneously. When something breaks, it diagnoses the root cause, traces lineage through a knowledge graph, searches historical incidents, and proposes a precise fix — in under 60 seconds. When an engineer has a question, it answers from indexed documentation, runbooks, and past failures — with citations.

It does not replace your stack. It gives your stack a reasoning layer.

---

## The Problem

Every data team runs the same loop: Airflow DAGs execute on schedule, dbt transforms data through layers, Great Expectations checks quality — and when something breaks at 3am, a senior engineer manually reads logs, traces lineage across three tools, searches Confluence, and figures out the fix. That process takes 30–90 minutes and depends entirely on tribal knowledge.

Argus closes that loop with agents.

---

## Roadmap

| Version | Theme | What It Adds | Status |
|---|---|---|---|
| **V0 — MVP** | Vertical Slice | Reliability Agent + Knowledge Agent + full RCA demo | 🔄 Building |
| **V1 — Intelligence Layer** | Proactive Awareness | Data Quality Agent + schema drift detection + expanded retrieval | 📋 Planned |
| **V2 — Autonomous Ops** | Self-Healing | Auto-remediation + Ingestion Agent + Transform Agent | 📋 Planned |
| **V3 — Platform Interfaces** | External Access | MCP Server + REST API + production deployment | 📋 Planned |

> **Build philosophy:** A polished vertical slice is more valuable than an incomplete platform. V0 is fully demonstrable. Each version adds a coherent layer on top of a working foundation — exactly how production systems at real companies evolve.

---

## V0 — MVP: The Vertical Slice

### The Demo

One workflow. Everything V0 is built around.

```flow
1.  Airflow DAG fails (ingestion_dag, 3am)
          ↓
2.  Reliability Agent detects failure via Airflow REST API
          ↓
3.  Reads and parses task logs → extracts error signature
          ↓
4.  Classifies failure type  (connectivity / data / code / resource)
          ↓
5.  Traverses Neo4j lineage graph
    raw_events → stg_pull_requests → fct_pull_requests
          ↓
6.  Searches Qdrant for similar historical incidents + SO answers
          ↓
7.  Consults Knowledge Agent → retrieves relevant documentation
          ↓
8.  Produces structured diagnosis with citations
          ↓
9.  Presents to engineer: [Approve Rerun] [Apply Fix] [Escalate]
          ↓
10. Human approves → action taken → audit trail written to Postgres
    Full LangSmith trace visible end-to-end
```

**End-to-end latency target: under 60 seconds from failure detection to diagnosis delivery.**

---

### Architecture

```flow
┌──────────────────────────────────────────────────┐
│              Docker Compose (local)              │
│                                                  │
│  ┌──────────────┐   ┌──────────────────────────┐ │
│  │  Streamlit   │   │  Airflow  (port 8080)    │ │
│  │  Web UI      │   │  ingestion_dag           │ │
│  │  (port 8501) │   │  transform_dag           │ │
│  │  SSE stream  │   │  monitor_dag             │ │
│  └──────┬───────┘   └────────────┬─────────────┘ │
│         │                        │               │
│  ┌──────▼────────────────────────▼─────────────┐ │
│  │          LangGraph Agent Runtime            │ │
│  │  ┌──────────────────┐  ┌─────────────────┐  │ │
│  │  │ Reliability      │  │ Knowledge       │  │ │
│  │  │ Agent            │◄─┤ Agent           │  │ │
│  │  │ (Pipeline Bot)   │  │ (Wiki Bot)      │  │ │
│  │  └──────────────────┘  └─────────────────┘  │ │
│  └─────────────────────────────────────────────┘ │
│                        │                         │
│  ┌─────────────────────▼───────────────────────┐ │
│  │              Knowledge Layer                │ │
│  │  Qdrant · Neo4j · Postgres                  │ │
│  └─────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

No cloud infrastructure in V0. No Modal, no Kubernetes, no managed services. Runs on a laptop.

---

### V0 Agents

**Reliability Agent** — the pipeline bot

Activated when a DAG fails. Reads logs, classifies the failure, traverses lineage, searches for known fixes, proposes remediation, and waits for human approval before taking any action.

| Tool | What it does |
|---|---|
| `get_dag_run_status()` | Airflow REST API — DAG and task state |
| `get_task_logs()` | Airflow logs API — raw task output |
| `classify_failure_type()` | LLM classification — connectivity / data / code / resource |
| `get_lineage()` | Neo4j — upstream dependency traversal |
| `search_incidents()` | Qdrant — similar historical failures |
| `consult_knowledge_agent()` | Delegates to Knowledge Agent for fix documentation |
| `propose_remediation()` | Structured output: cause + fix + citations |
| `log_audit_trail()` | Postgres — every decision recorded |

Human-in-the-loop interrupt is mandatory before any write action. No agent takes autonomous action in V0.

---

**Knowledge Agent** — the wiki bot

Answers questions about the data ecosystem using indexed documentation. Called directly by engineers. Also called as a sub-agent by the Reliability Agent when it needs fix documentation.

| Tool | What it does |
|---|---|
| `search_documentation()` | Qdrant semantic search over docs + SO |
| `search_historical_incidents()` | Incident index — past failures and resolutions |
| `get_model_docs()` | dbt manifest + schema.yml lookup |
| `cite_sources()` | Formatted citations: source, URL, chunk |

---

### V0 Data Sources

Real, public, freely available. No proprietary data.

| Source | Scope for V0 | Volume |
|---|---|---|
| GitHub Archive | 2–3 days, 2 repos (`apache/airflow`, `dbt-core/dbt-core`) | ~500MB, ~2M events |
| Apache Airflow Docs | 20–30 key pages (operators, configuration, error handling) | ~50 documents |
| Stack Overflow dump | 100–500 Q&A pairs tagged `apache-airflow` + `dbt` | ~500 pairs |
| dbt manifest.json | Generated from the local project (2 staging + 1 mart) | Auto-generated |
| Airflow metadata | Live DAG run history from running instance | Self-generating |

**Qdrant target: ~50K vectors.** Sufficient to demonstrate meaningful retrieval quality.

---

### V0 dbt Project

```
models/
├── staging/
│   ├── stg_github_events.sql       # raw → normalized events
│   └── stg_pull_requests.sql       # PRs filtered to merged only
└── marts/
    └── fct_pull_requests.sql       # final fact table
```

Three models. Enough for real lineage. Enough for `dbt test` to produce failures that the Reliability Agent can diagnose.

---

### V0 Airflow DAGs

```
dags/
├── ingestion_dag.py    # fetch GitHub Archive → raw_events
├── transform_dag.py    # run dbt models
└── monitor_dag.py      # poll Airflow API → trigger Reliability Agent on failure
```

The `monitor_dag` is what makes Argus self-activating — it watches the other DAGs and fires the Reliability Agent on any failure automatically, without waiting for an engineer to notice.

---

### V0 Neo4j Lineage Graph

Small but real. Built from the dbt manifest and Airflow metadata.

```cypher
(Dag {id: "ingestion_dag"})-[:HAS_TASK]->(Task {id: "fetch_events"})
(Task)-[:PRODUCES]->(Table {name: "raw_events"})
(DbtModel {name: "stg_pull_requests"})-[:READS_FROM]->(Table {name: "raw_events"})
(DbtModel {name: "fct_pull_requests"})-[:DEPENDS_ON]->(DbtModel {name: "stg_pull_requests"})

// Failure context
(DagRun)-[:HAD_FAILURE]->(TaskRun)-[:CAUSED_BY]->(ErrorPattern)
(ErrorPattern)-[:DOCUMENTED_IN]->(DocPage)
(SoAnswer)-[:RESOLVES]->(ErrorPattern)
```

Three hops of lineage is enough to demonstrate the value. Every diagnosis traversal extends the graph.

---

### Runtime Characteristics

| Characteristic | Target | Mechanism |
|---|---|---|
| Retrieval latency | < 2 seconds | Qdrant HNSW with payload filtering |
| Diagnosis workflow | < 60 seconds end-to-end | Async tool execution via LangGraph |
| UI responsiveness | Real-time | Server-sent events (SSE) streaming to Streamlit |
| Repeated lineage queries | < 500ms | Neo4j query result caching for hot paths |
| Vector index updates | Incremental | Only re-embed changed or new documents |
| Agent state | Persistent | LangGraph SqliteSaver → Postgres in V0 |

Argus is designed for operational latency, not batch processing. An engineer waiting 60 seconds for a diagnosis is acceptable. An engineer waiting 10 minutes is not.

---

### Governance and Safety

Argus is designed for enterprise data environments where autonomous actions carry real risk.

| Control | Implementation |
|---|---|
| Human approval | All state-changing actions (rerun, patch, escalate) require explicit engineer confirmation |
| Audit trail | Every agent decision logged: agent, tool, input, output, decision, outcome, timestamp |
| Tool isolation | Read-only retrieval tools are structurally separate from write tools — no agent calls both in a single step |
| Permission scoping | Reliability Agent has write-adjacent tools. Knowledge Agent has read-only tools. Supervisor cannot write. |
| Transparency | Every LangSmith trace is linked in the Streamlit UI — engineer can see every step the agent took |
| Future roadmap | RBAC per agent role + PII-aware retrieval filtering (V2+) |

No agent takes autonomous action in V0. The human-in-the-loop interrupt is not configurable — it is structural.

---

### Evaluation Layer

The differentiator. Most portfolio projects skip evaluation entirely.

**RAGAS — Knowledge Agent**

| Metric | Target | Dataset |
|---|---|---|
| Faithfulness | ≥ 0.85 | 20-question golden QA set |
| Answer Relevancy | ≥ 0.80 | " |
| Context Recall | ≥ 0.75 | " |

Runs on every commit via GitHub Actions. Pull request fails if any metric drops below threshold.

**LLM Judge — Reliability Agent**

Three synthetic failure scenarios with known ground-truth root causes. Claude grades each diagnosis 1–5 on: correct root cause, actionable fix, citations present, conciseness. Calibrated against human labels before production use.

**Audit Trail**

Every agent action logged to Postgres. Visible in the Streamlit sidebar. The paper trail that makes this feel like a production system rather than a demo.

---

### V0 Tech Stack

| Layer | Technology | Role |
|---|---|---|
| Agent runtime | LangGraph (StateGraph + SqliteSaver) | Stateful orchestration, human-in-the-loop |
| LLM | Claude Sonnet (Anthropic API) | Reasoning + tool use |
| LLM (local) | Ollama (Llama 3.1 8B) | Zero-cost development |
| Vector store | Qdrant (Docker) | Semantic retrieval, hybrid search |
| Knowledge graph | Neo4j (Docker) | Pipeline lineage + doc relationship graph |
| Orchestration | Apache Airflow (Docker) | Scheduling, real DAG metadata |
| Transformation | dbt Core | SQL models, lineage via manifest.json |
| Data quality | Great Expectations (1 suite) | DQ awareness in diagnosis |
| Tracing | LangSmith | Full agent observability |
| RAG evals | RAGAS | Automated retrieval quality scoring |
| Agent evals | LLM Judge | Diagnosis quality calibration |
| UI | Streamlit + SSE | Real-time reasoning stream |
| State + audit | Postgres (Docker) | LangGraph state + decision log |
| Embeddings | all-MiniLM-L6-v2 | Local 384-dim, zero cost |
| Infra | Docker Compose | Single command, runs on any machine |

---

### V0 Build Timeline

| Week | Focus | Deliverable |
|---|---|---|
| **1** | Infrastructure + data | Docker Compose running. 3 Airflow DAGs active. GitHub Archive loaded. dbt models running. Synthetic failing DAG scripted. |
| **2** | Reliability Agent | Agent reads logs, classifies failure, searches Qdrant. End-to-end response working. |
| **3** | Neo4j + Knowledge Agent + UI | Lineage graph loaded from dbt manifest. Knowledge Agent answering questions. Streamlit shows agent reasoning stream. |
| **4** | Observability + evaluation | LangSmith tracing active. RAGAS evals on 20-question golden set. LLM Judge calibrated on 3 scenarios. Audit trail in Postgres. |
| **5** | Polish + demo + publish | Failure scenarios scripted and reproducible. 3-minute screen recording. GitHub repo public. Blog post published. |

---

### Build in Public Timeline

Argus is being built incrementally and documented publicly. You do not need to wait for a finished product to follow along.

| Milestone | What Gets Published |
|---|---|
| End of Week 1 | Blog post: "Building Argus — an AI reliability layer for data platforms" |
| End of Week 2 | Demo clip: log parsing + failure classification in action |
| End of Week 3 | Demo clip: Neo4j lineage traversal + Knowledge Agent Q&A |
| End of Week 4 | Demo clip: evaluation dashboards + LangSmith traces |
| End of Week 5 | Full V0 release: public repo + demo video + LinkedIn write-up |

---

### What V0 Demonstrates

| Skill | Where It Shows |
|---|---|
| LangGraph multi-agent orchestration | Reliability + Knowledge agents + human-in-the-loop |
| Production RAG with automated evals | Qdrant retrieval + RAGAS scoring on golden dataset |
| Knowledge graph for lineage | Neo4j traversal in every diagnosis |
| LLM evaluation (LLM Judge) | Calibrated quality scoring on diagnosis output |
| Apache Airflow | 3 real DAGs + REST API integration + metadata extraction |
| dbt | 3 models + manifest.json lineage parsing |
| Human-in-the-loop design | Structural approval before any write action |
| Observability | LangSmith traces linked in UI for every agent run |
| Audit trail | Full decision log in Postgres — enterprise-grade paper trail |
| Evaluation infrastructure | RAGAS + LLM Judge + CI threshold gates |

---

## V1 — Intelligence Layer

**Core addition:** Data Quality Agent + schema drift detection

The Reliability Agent currently reacts to failures. V1 adds proactive quality awareness — surfacing problems before they cascade into pipeline failures.

**New agent — Quality Agent:**
- Runs Great Expectations suites after each dbt run
- Detects new or removed fields in GitHub Archive payloads (schema drift) before data is written
- Writes structured DQ reports to Postgres
- Reliability Agent gains `search_dq_results()` — links quality violations to downstream lineage impact

**Data expansion:** 2 weeks of GitHub Archive, 4 repos, ~5M events. Bronze/Silver storage separation introduced.

**New dbt models:** 2 additional staging models, 1 intermediate model.

---

## V2 — Autonomous Ops

**Core addition:** Auto-remediation for safe failure types + agentic ingestion and transformation

V2 gives Argus limited autonomy — for a narrow, well-defined class of failures where autonomous action is safe.

**Auto-remediation logic:**

```
Failure detected
      ↓
classify_failure_type(logs)
      ↓
connectivity (refused · timeout · DNS · 503/502)
  → AUTO: trigger_rerun(delay=120s, retries=1) → log to audit trail
  → if retry fails → escalate to human with full context

all other types (data · code · resource · upstream)
  → human approval required — unchanged from V0
```

Why this boundary: connectivity failures are stateless and idempotent. Code and data failures are not — rerunning without a fix wastes resources and masks the root cause.

**Ingestion Agent:** Airflow tasks become thin wrappers. The Ingestion Agent executes within each task, making decisions a static script cannot: incremental load detection, missing file handling, schema drift pre-write.

**Transform Agent:** Runs dbt selectively based on what changed upstream. Full Bronze / Silver / Gold medallion.

**Data expansion:** 6 months, 20 repos, ~200M events, ~50GB raw.

---

## V3 — Platform Interfaces

**Core addition:** MCP Server + REST API + production deployment

V3 opens Argus to external consumers — any MCP-compatible client (Claude Code, Cursor, other agents) can interact with the full Argus capability surface.

**MCP Server — 8 exposed tools:**

```python
diagnose_pipeline_failure(dag_id, run_id)
get_data_lineage(model_name)
answer_data_question(query)
get_pipeline_health(environment)
suggest_optimization(pipeline_id)
explain_schema_drift(table, version)
query_knowledge_graph(cypher)
run_data_quality_check(suite_name)
```

**REST API:** FastAPI layer with OpenAPI docs auto-generated. Programmatic access for CI pipelines and external systems.

**Production deployment:** Modal for serverless agent serving. GitHub Actions CI/CD: lint → RAGAS regression → LLM Judge threshold check → deploy.

> *Note: MCP can be pulled forward to V1 if Anthropic or Databricks applications are prioritised during the application window. The server itself is a 2-week build.*

---

## Repository Structure (V0)

```
argus/
├── README.md
├── docker-compose.yml           # Airflow + Qdrant + Neo4j + Postgres
├── pyproject.toml               # Poetry
├── .env.example
│
├── agents/
│   ├── supervisor.py            # intent classification + routing
│   ├── reliability_agent.py     # diagnosis + remediation
│   └── knowledge_agent.py       # documentation Q&A
│
├── tools/
│   ├── airflow_tools.py         # DAG status, task logs
│   ├── qdrant_tools.py          # semantic search
│   ├── neo4j_tools.py           # lineage traversal
│   ├── dbt_tools.py             # manifest.json parser
│   └── audit_tools.py           # Postgres audit trail writes
│
├── ingestion/
│   ├── gharchive_loader.py      # fetch 2–3 days GH Archive
│   ├── doc_loader.py            # 20–30 Airflow docs → Qdrant
│   └── so_loader.py             # 100–500 SO Q&As → Qdrant
│
├── dags/
│   ├── ingestion_dag.py
│   ├── transform_dag.py
│   └── monitor_dag.py
│
├── dbt/
│   └── models/
│       ├── staging/
│       │   ├── stg_github_events.sql
│       │   └── stg_pull_requests.sql
│       └── marts/
│           └── fct_pull_requests.sql
│
├── graph/
│   ├── schema.cypher
│   └── lineage_loader.py        # dbt manifest → Neo4j
│
├── evals/
│   ├── ragas/
│   │   ├── golden_dataset.json  # 20 Q&A pairs
│   │   └── run_evals.py
│   └── llm_judge/
│       ├── failure_scenarios.json
│       ├── rubric.py
│       └── calibrate.py
│
├── ui/
│   └── app.py                   # Streamlit + SSE reasoning stream
│
├── scripts/
│   └── inject_failure.py        # reproducible demo scenario injector
│
└── tests/
    ├── unit/
    └── integration/
```

---

## Local Setup

```bash
# Clone
git clone https://github.com/nikhilappasani/argus
cd argus

# Environment
cp .env.example .env
# Required: ANTHROPIC_API_KEY, LANGSMITH_API_KEY

# Start all services (one command)
docker compose up -d
# Airflow :8080  ·  Qdrant :6333  ·  Neo4j :7474  ·  Postgres :5432

# Load data (~10 minutes for MVP subset)
python ingestion/gharchive_loader.py --days 3 --repos apache/airflow dbt-core/dbt-core
python ingestion/doc_loader.py --pages 30
python ingestion/so_loader.py --count 500

# Build dbt models + lineage graph
cd dbt && dbt run && dbt test && cd ..
python graph/lineage_loader.py

# Run evaluations (validates retrieval quality before using agents)
python evals/ragas/run_evals.py

# Launch UI
streamlit run ui/app.py
# Open http://localhost:8501

# Trigger the demo scenario
python scripts/inject_failure.py --dag ingestion_dag
# Watch the Reliability Agent diagnose it live in the UI
```

---

## Failure Scenarios (V0 Calibration Dataset)

Three deterministic scenarios. Each has a scripted injector for reproducible demos.

| # | What Fails | Type | Root Cause | Expected Output |
|---|---|---|---|---|
| 1 | `ingestion_dag` → `fetch_events` task | Connectivity | GitHub Archive source unreachable (simulated 503) | Retry recommendation, connectivity classification |
| 2 | `fct_pull_requests` row count drops | Data quality | `merged_at` null for open PRs — filter missing in `stg_pull_requests` | SQL fix: `WHERE merged=true` with SO citation |
| 3 | `transform_dag` fails at staging | Upstream dependency | `ingestion_dag` failed prior run — `raw_events` partition empty | Wait-for-upstream or rerun ingestion recommendation |

---

## Build Status

| Component | V0 Status |
|---|---|
| Docker Compose + services | ⬜ Not started |
| GitHub Archive ingestion | ⬜ Not started |
| dbt models (2 staging + 1 mart) | ⬜ Not started |
| Qdrant doc index | ⬜ Not started |
| Neo4j lineage graph | ⬜ Not started |
| Reliability Agent | ⬜ Not started |
| Knowledge Agent | ⬜ Not started |
| Streamlit UI + SSE | ⬜ Not started |
| LangSmith tracing | ⬜ Not started |
| RAGAS evals | ⬜ Not started |
| LLM Judge calibration | ⬜ Not started |
| Audit trail (Postgres) | ⬜ Not started |
| Failure scenario injectors | ⬜ Not started |
| 3-min demo video | ⬜ Not started |

**V0 target: November 2026**

---

## Author

**Nikhil Appasani** — Data Engineer → Staff Data + AI Engineer  
10 years DE experience · Azure · Databricks · Airflow · dbt · LangGraph · Neo4j · Qdrant  
Targeting Staff-level Data + AI Engineering roles · June 2027

---

*Argus sees everything in your data platform. Every pipeline run. Every failure. Every document. Every fix.*
