# Architecture

ACE is two processes over one database. The scheduler writes the world as
it is; the web application writes only what you decide about it. Neither
can do the other's job, and that separation is load-bearing.

---

## Layers

| Layer | Module | Responsibility |
|---|---|---|
| Adapters | `app/adapters/` | Provider-specific fetch to `CanonicalJob`. **No eligibility knowledge.** |
| Runners | `app/runners/` | Composition. Injects gate-derived predicates into adapters |
| Scheduling | `app/scheduling/` | Cadence, dispatch, one transaction per poll |
| Persistence | `app/persistence/` | Lifecycle diff, content hashing. **Never commits** — callers own transactions |
| Intelligence | `app/intelligence/` | The eligibility gate and role classifier. **Pure functions** |
| Evaluation | `app/evaluation/` | Applies gate plus freshness to a snapshot |
| Matching | `app/matching/` | Resume parsing, skill extraction, scoring |
| Discovery | `app/discovery/` | Finds new ATS accounts from public sources |
| Coverage | `app/coverage/` | The owned company list and the recall benchmark |
| Applications | `app/applications/` | Tracker sheet import and export |
| Answers | `app/answers/` | What each application question is, and the wordings forms use |
| API | `app/api/` | FastAPI plus a single-file vanilla-JS client |

---

## The three hard boundaries

```mermaid
flowchart TB
    subgraph W["Writes postings and evaluations"]
        SCHED["Scheduler process"]
    end
    subgraph R["Writes only your decisions"]
        WEB["Web application"]
    end

    SCHED -->|"jobs, evaluations,<br/>scores, lifecycle"| DB[("PostgreSQL")]
    WEB -->|"marks, answers,<br/>imported history, resume"| DB
    DB --> WEB

    ATS["Employer ATS"] --> SCHED
    WEB -.->|"never"| ATS

    style ATS fill:#4a3a10,color:#fff
    style DB fill:#4169E1,color:#fff
```

1. **Network I/O never happens inside a database transaction.** A slow
   employer must not hold a row lock.
2. **Eligibility rules never appear inside provider code.** An adapter
   that knew what "senior" meant would drift from the gate the moment
   either changed.
3. **The web application never fetches from an ATS.** If it could, it
   would become a second, divergent account of what exists out there.

The phrase "read-only web app" has narrowed over time and is worth
stating precisely: the API writes what the *user* decides — marks,
answers, imported history, an uploaded resume — and never writes a
posting or an evaluation.

---

## Derived versus authoritative

This is the single most useful distinction in the schema.

```mermaid
flowchart LR
    subgraph D["Derived · rebuildable at any time"]
        E["job_evaluations<br/>content_hash + rule_version"]
        S["job_resume_scores<br/>algorithm_version"]
    end
    subgraph A["Authoritative · entered by hand, never recomputed"]
        M["job_marks<br/>saved · reviewed · dismissed · applied"]
        AN["application_answers"]
        H["history_entries"]
    end
    J[("jobs")] --> D
    J --> A

    style D fill:#1e3a5f,color:#fff
    style A fill:#1e4620,color:#fff
```

Derived tables carry the version of the logic that produced them, so
staleness is **detectable** rather than silently wrong. Dropping them
costs a rebuild and nothing else, which is exactly why eligibility does
not live as a column on `JobRecord`.

`job_marks` cannot be recomputed from anything. A re-score must never
touch it.

---

## Why the scheduler polls concurrently

Sources are independent: different hosts, different rows, one transaction
each. They are polled **six at a time**.

Sequential polling let one slow employer block every source queued behind
it. The concurrency cap sits well below the database pool size and is a
limit on politeness toward someone else's careers site, not a throughput
target.

A registered source is picked up **within a cycle**, no restart required:
the scheduler re-reads `job_sources` between cycles and logs
`scheduler_sources_reloaded` when the list changes.

---

## A discovery run is not a scheduler cycle

Measured live, 38 of roughly 65 cycles polled a single source. Grouping
the user-facing activity feed by cycle would have produced dozens of
entries holding one job each.

A **discovery run** is instead opened when a cycle finds new jobs, and
extended while further discoveries arrive within 20 minutes. That
reproduces what a person means by "this morning's pull" without inventing
a schedule the scheduler does not have. Cycles that find nothing create
no run.

Jobs are attached by *claiming* those first seen inside the run's window,
rather than threading a session id down through five layers of domain code
that do not care about presentation. This is safe because the scheduler is
the only writer of new jobs and cycles do not overlap.

`last_poll_at` is read from source state, not from runs: a poll that found
nothing is still a poll, and answering "when did you last look" with the
last time something turned up would imply ACE had stopped.
