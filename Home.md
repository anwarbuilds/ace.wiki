# ACE Engineering Wiki

> The README is the front door. This is the reference behind it: why each
> part works the way it does, what was tried and abandoned, and what will
> break if you change it without reading first.

ACE is a personal career-intelligence pipeline. It polls 472 employer job
boards on a five-minute cadence, applies a deterministic eligibility gate,
scores what survives against a resume, and presents the result as a
finishable queue. A companion Chrome extension fills the application form
at the other end.

---

## Start here

| If you want to | Read |
|---|---|
| Understand the shape of the system | [Architecture](Architecture) |
| Know why a posting was kept or dropped | [Eligibility Gate](Eligibility-Gate) |
| Understand `NEW` / `UPDATED` / `CLOSED` | [Job Lifecycle](Job-Lifecycle) |
| Add or debug a job board integration | [Source Adapters](Source-Adapters) |
| Understand a match score | [Resume Matching](Resume-Matching) |
| Find out why a company is missing | [Coverage and Discovery](Coverage-and-Discovery) |
| Work on the autofill extension | [Chrome Extension](Chrome-Extension) |
| Deploy, migrate, or fix something at 2am | [Operations](Operations) |
| Know why a decision was made | [Decision Log](Decision-Log) |

---

## The system in one picture

```mermaid
flowchart LR
    ATS["472 employer boards"] ==> SCHED["Scheduler<br/>poll · normalise · diff"]
    SCHED ==> GATE["Eligibility gate<br/>deterministic, pure"]
    GATE ==> DB[("PostgreSQL")]
    DB ==> WEB["Web queue"]
    DB ==> EXT["Autofill extension"]

    style GATE fill:#c9a227,color:#231633
    style DB fill:#4169E1,color:#fff
```

---

## The seven invariants

Every one of these exists because breaking it caused a traced failure.
They are listed in full, with the incidents behind them, in the
[Decision Log](Decision-Log).

1. **The gate decides inclusion. Nothing else does.** Score and freshness
   affect ordering only.
2. **Silence is not rejection.** Unknown is never disqualifying.
3. **Identity and content are separate.** A retitled posting is an update,
   not a death and a birth.
4. **Never mass-close from one bad response.** An empty snapshot is
   refused as authoritative.
5. **Evaluation is reproducible.** No clock, no network, no randomness
   inside the gate.
6. **The apply link is always the employer's own posting.**
7. **Store everything, show little.** Rejections are retained so rule
   changes can be replayed.

---

## Current shape

| | |
|---|---|
| Sources polled | 472 across 9 integrations |
| Postings tracked | 61,711 seen · 56,302 open |
| Employers | 1,015 |
| Passing the gate | 989 |
| Eligibility rule version | `2026-09-11-v29` |
| Schema revision | Alembic `0028` |
| Tests | 706 Python · 89 matcher cases |
| Running since | 2026-08-29 |
