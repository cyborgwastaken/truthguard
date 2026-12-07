# TruthGuard Backlog and Work Order

Source of truth for the GitHub Project board. Each row becomes one issue.

Tickets have **no fixed owners**: anyone can take any ticket once it is **Ready**, after checking nobody else
has claimed it (see [.github/CONTRIBUTING.md](../.github/CONTRIBUTING.md), section 4). The role of a ticket is the
area of the code it touches; the source of truth for tickets is `OPS/github/create_backlog.py` and the board.

## Roles (areas of the code)

| Role | Covers | Step-by-step doc |
|---|---|---|
| **1 Backend and Database** | API, ingestion, database, persistence | [role-1](roles/role-1-backend-database.md) |
| **2 Retrieval and AI Pipeline** | Ingestion, retriever, synthesizer, orchestrator | [role-2](roles/role-2-retrieval-ai.md) |
| **3 Verification** | Critic, resolver, evidence links, trust report | [role-3](roles/role-3-verification.md) |
| **4 Frontend** | React UI | [role-4](roles/role-4-frontend.md) |
| **5 Data, Evaluation and Demo** | Corpus, benchmark, baseline RAG, docs, demo | [role-5](roles/role-5-data-eval-demo.md) |

## Board columns

`Backlog` → `Ready` → `In progress` → `In review` → `Done`

- Wave 1 issues start in **Ready**; Wave 2 and later start in **Backlog** and move to Ready when their dependencies are Done.
- Done = merged PR, tests passing, acceptance criteria met.

## Wave 0: Scaffold (done)

| ID | Ticket | Status |
|---|---|---|
| T00 | Repo scaffold, shared schemas, `/health` | Done |

## Wave 1: Foundation

| ID | Ticket | Role | Depends on |
|---|---|---|---|
| T01 | Fictional corpus: 15–30 docs covering superseded, unresolved-conflict, insufficient-evidence, hard-negative cases, with expected labels | 5 | T00 |
| T02 | Ingestion: normalize text, chunk with stable IDs and offsets, content hash | 2 | T00 |
| T03 | Postgres in Docker Compose, SQLAlchemy models, migrations for Document/Chunk/Answer/Claim/EvidenceLink | 1 | T00 |
| T04 | Frontend scaffold: Vite + React + TS, API client, layout shell, health check | 4 | T00 |
| T05 | Resolver rules design doc: supersession, effective dates, authority, abstention (no code yet) | 3 | T00 |

## Wave 2: Core pipeline (starts when Wave 1 is Done)

| ID | Ticket | Role | Depends on |
|---|---|---|---|
| T06 | `POST/GET /documents` wired to ingestion and DB | 1 | T02, T03 |
| T07 | Keyword/full-text retriever returning ranked passages with metadata | 2 | T02, T03 |
| T08 | Synthesizer: claim-level answer with citation IDs, Pydantic-validated, retry once | 2 | T07 |
| T09 | Resolver engine: deterministic supersession, date and authority rules, three statuses | 3 | T05 |
| T10 | Baseline RAG implementation (retrieve + answer, no critic) | 5 | T07 |
| T11 | Chat UI and document list/upload page | 4 | T04, T06 |

## Wave 3: Verification (starts when Wave 2 is Done)

| ID | Ticket | Role | Depends on |
|---|---|---|---|
| T12 | Critic agent: contradictions, staleness, unsupported claims, each with evidence refs | 3 | T08 |
| T13 | Orchestrator: retrieve → synthesize → critic → resolve, with explicit failure states | 2 | T08, T09, T12 |
| T14 | `POST /questions` and `GET /answers/{id}` with persistence | 1 | T13 |
| T15 | Evidence graph assembler and `GET /answers/{id}/evidence-graph` | 3 | T12, T14 |
| T16 | Benchmark dataset v1 (labeled cases) and metric functions | 5 | T01, T10 |
| T17 | Answer view: citations, source passage viewer, conflict comparison | 4 | T11, T14 |

## Wave 4: Showcase (starts when Wave 3 is Done)

| ID | Ticket | Role | Depends on |
|---|---|---|---|
| T18 | Trust report builder and `GET /answers/{id}/trust-report` with documented formulas | 3 | T15 |
| T19 | Benchmark runner (3 configs) and `POST /evaluations/runs` | 5 | T13, T16 |
| T20 | Evidence graph UI | 4 | T15, T17 |
| T21 | Trust report panel | 4 | T18 |
| T22 | Benchmark dashboard | 4 | T19 |
| T23 | Prompt-injection hardening: treat retrieved text as untrusted, add tests | 2 | T13 |
| T24 | Persist evaluation runs, per-case results, and run history | 1 | T19 |

## Wave 5: Demo readiness

| ID | Ticket | Role | Depends on |
|---|---|---|---|
| T25 | Run benchmark, record real results, write evaluation methodology doc | 5 | T19 |
| T26 | Loading/error states, version/date metadata display | 4 | T20, T21 |
| T27 | Setup docs, one-command Docker start, architecture doc | 1 | T24 |
| T28 | Demo script, rehearsal, fallback recording | 5 | T25, T26 |

## Post-hackathon (Backlog; discuss the approach on the issue first)

| ID | Ticket |
|---|---|
| T29 | Counterfactual verification |
| T30 | Human review workflow with auth and audit log |
| T31 | Continuous monitoring and change-impact reports |
