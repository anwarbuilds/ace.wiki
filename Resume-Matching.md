# Resume Matching

Matching is **lexical**, over a curated 96-skill vocabulary with an alias
table. Embeddings were considered and rejected.

The reason is not performance. It is that a ranking which cannot tell you
*why* it ranked something is not actionable when the output is "spend an
hour writing a cover letter". A lexical match produces matched, related
and missing lists that you can act on directly. It is also deterministic,
so ranks cannot drift between runs, and free.

---

## How a score is produced

```mermaid
flowchart LR
    R["Resume PDF"] --> X["Extract skills<br/>96-term vocabulary<br/>+ alias table"]
    J["Posting description"] --> Y["Extract requirements"]
    X --> M{"For each<br/>requirement"}
    Y --> M
    M -->|"named outright"| F["Full credit"]
    M -->|"one hop in the<br/>relatedness graph"| P["Partial credit · 0.5"]
    M -->|"neither"| Z["Missing"]
    F --> S["Score 0-100"]
    P --> S
    Z --> S

    style S fill:#c9a227,color:#231633
```

A posting needs at least **3 recognised requirements** to be scored at
all. Below that the denominator is too small for a percentage to mean
anything, and the posting is shown as *"Not scored, description
unavailable"* rather than as a zero.

---

## Version 2: partial credit

v1 recognised exact names only, so a posting asking for "scalability" and
a resume evidencing "distributed systems" scored as a total miss. Two
separate things were wrong, not one.

**The vocabulary was the wrong shape.** Postings describe *qualities*
more than technologies. "Scalable" appeared in 158 of 250 sampled
descriptions and was not recognised at all. Fifteen concept skills were
added: scalability, high availability, low latency, caching,
event-driven, stream processing, data modeling, API design,
infrastructure as code, experimentation, information retrieval,
recommendation systems, and others.

**Relatedness did not exist.** `RELATED_SKILL_PAIRS` is now a
hand-curated graph of 79 pairs. A requirement met by a related skill
earns `RELATED_SKILL_CREDIT` (0.5) instead of 0.

### Four properties that keep partial credit honest

Each is pinned by a test.

1. **Matched and related lists are disjoint**, so one requirement cannot
   be credited twice.
2. **Adjacency never outranks naming the skill outright.**
3. **The graph is read one hop only.** Transitivity would make pandas
   evidence of FastAPI by way of Python.
4. **The graph is symmetric and validated at import.** A pair naming an
   unknown skill raises immediately rather than silently never matching.

---

## Re-scoring re-extracts from stored resume text

Skills are extracted at upload time, so after the vocabulary grows, a
stored resume under-reports what it evidences and every later score
inherits the gap.

This was not hypothetical. Re-extraction gained the live resume
`distributed systems`, without which the flagship case above could not
have worked.

`algorithm_version` exists on each score row for the same reason
`rule_version` exists on evaluations: derived data with no staleness
signal looks authoritative forever.

---

## Measured effect of v2

| | v1 | v2 |
|---|---|---|
| Scored postings | 6,743 | 8,284 |
| Rows earning partial credit | 0 | 10,172 |
| Top 20 newly ranked there | — | 12 |
| Median score | 53 | 50 |

The median **fell**, and that is the right outcome. Recognising more
requirements also enlarges the denominator, so scores got more honest
rather than worse.

---

## Explaining a score to the user

The API returns `related_evidence` pairs — for example *"scalability, via
distributed systems"* — computed at read time from the same graph the
scorer used.

Deliberately derived rather than stored: if the explanation were
persisted, it could drift from the rules that actually produced the
score, and an explanation that contradicts its own score is worse than no
explanation.

---

## Tiers

| Tier | Threshold |
|---|---|
| HIGH | 70+ |
| MEDIUM | 45-69 |
| MINIMAL | below 45 |
| Not scored | fewer than 3 recognised requirements |

**"Not scored" is a designed state, not an absence.** It renders with a
dotted rail and the words *"Not scored, description unavailable"*.
Rendering it as `0`, a dash, or grey would read as "bad match", which is a
lie about what the system knows. 693 of the current queue sit in this
state, almost all of them from the browse-only lane.
