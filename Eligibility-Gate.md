# The Eligibility Gate

The gate answers exactly one question: **should you apply to this?**

It is a pure function. No wall-clock reads, no network calls, no
randomness. That is not stylistic — it is what makes the entire
61,711-posting corpus re-evaluable after a rule change, which is a thing
that actually happens rather than a theoretical nicety.

Current rule version: **`2026-09-11-v29`**

---

## The governing principle

> **Silence is not rejection.**

Missing sponsorship, experience or location information is *unknown*,
never disqualifying. Only an explicit blocker rejects.

This is measured, not philosophical. Of 437 sampled postings, exactly
**3** stated sponsorship availability positively. A gate that required
proof of sponsorship would return an empty list forever.

The same logic covers experience and location. A terse startup posting
that states no experience bar at all is frequently open to a new
graduate, so excluding it would cost real opportunities in exchange for a
tidier list.

---

## Decision order

```mermaid
flowchart LR
    IN(["CanonicalJob"]) --> F{"Role family"}
    F -->|"not targeted"| R
    F -->|"SWE · AI/ML · FDE"| G{"Geography"}
    G -->|"explicitly non-US"| R
    G -->|"US, Remote-US,<br/>or unstated"| S{"Seniority"}
    S -->|"senior title<br/>or level 4+"| R
    S -->|"otherwise"| E{"Experience"}
    E -->|"4+ years required"| R
    E -->|"0-3, or unstated"| B{"Hard blockers"}
    B -->|"found"| R["REJECT<br/>stored, never deleted"]
    B -->|"none"| P(["PASS"])

    style R fill:#c0392b,color:#fff
    style P fill:#2ea44f,color:#fff
```

Order matters. Cheap title checks run before anything that needs the
description, which is what makes predicated detail fetching possible on
Workday and SmartRecruiters (see [Source Adapters](Source-Adapters)).

---

## Role families

| Family | Priority | Examples |
|---|---|---|
| `SOFTWARE_ENGINEERING` | Primary | Software Engineer, SDE, Backend, Platform, Infrastructure, Full-Stack, Distributed Systems, Founding Engineer |
| `AI_ML_ENGINEERING` | Primary | ML Engineer, Applied AI, LLM Engineer, AI Infrastructure, ML Platform, AI Research Engineer |
| `FORWARD_DEPLOYED_ENGINEERING` | Secondary | Forward Deployed Engineer / Software Engineer / AI Engineer |
| `OTHER` | Rejected | Everything else |

---

## Hard blockers

Each of these rejects outright, because each is a statement the employer
made rather than an absence.

- Explicit US-citizenship or US-person requirement
- Explicit security-clearance requirement
- Explicitly no sponsorship, now or in future
- PhD required or PhD-targeted (**preferred** is not a rejection)
- Outside US and not Remote-US
- Senior, Staff, Principal, Lead, Manager, Director, or numeric level 4+
- Four or more years of experience required
- Internship (`INCLUDE_INTERNSHIPS` flag, off since 2026-09-06)
- Hardware or embedded role
- Security-team role
- C/C++ as the only stated language

---

## Experience rules, and how they were wrong

The extractor was reading almost nothing for a long time, and the bug was
invisible because a posting with no extracted requirement simply passed.

**A whitelist of adjectives.** The pattern required one of a fixed set of
words between "years" and "experience", so all of these matched nothing at
all and passed with no requirement recorded:

```
5+ years backend software engineering experience
7+ years distributed systems experience
8+ years in roles such as...
```

Any few words are now allowed. The company-bio cases it must *not* match
are pinned by tests: "Clay spent 18 years at Google", "transforming
computing for more than 25 years".

**A range's ceiling was ignored.** "2 to 10+ years" recorded a floor of
two, which is correct for pass-or-reject, and then called the role early
career, which is not. A range reaching past the maximum no longer counts
as early career.

Measured before shipping: 33 senior roles removed, 5 early-career
mislabels corrected, out of 778.

**Numeric career levels are a seniority signal** (v16). Netflix writes
seniority only in the title — "Software Engineer 4", "Engineer (L5)" — and
66 of its 67 initially-qualifying postings never stated years at all. Both
forms are anchored deliberately: a bare `L[4-9]` would also match "L4
autonomous driving" and "L7 load balancer", where the number is a domain
term, and a bare trailing digit would read "Engineer, 8 to 12 months" as
level 8. Measured against the corpus before shipping: 85 of 31,323 active
titles matched and none were passing.

---

## Signals, which are not filters

Everything the gate attaches after `PASS` orders the queue. None of it
removes anything.

| Signal | Set by | Live |
|---|---|---|
| `is_early_career` | New grad, junior, associate, entry level, rotational, "Engineer I", or ≤2 years | 388 |
| `is_new_grad` | Title only: new grad, recent graduate, university hire, campus, graduate programme | 103 |
| `requirements_verified` | False when the posting text was never readable | 661 verified |

Two flags exist where one would be simpler because they answer different
questions. `is_early_career` is deliberately wide; `is_new_grad` is
deliberately narrow and reads the **title only**, because a description
mentioning that new grads are welcome is a weaker claim than a title
announcing it, and this flag exists to be trusted without opening the
posting.

---

## Scope rules that are preference, not blocker

Two exclusions reflect an explicit user preference rather than something
the posting states.

**Hardware and embedded**

```
hardware title       -> reject (decisive)
3+ hardware markers  -> reject (description-only path)
1-2 mentions         -> keep   (a passing mention is not the job)
```

Title signals are decisive because a hardware title reliably states what
the job is. The description path requires several distinct signals so an
ML or platform role that merely mentions embedded targets stays in scope.
Markers match on word boundaries including simple plurals, because naive
substring matching reads "uart" inside "Stuart".

**C/C++ only**

```
C or C++ stated, nothing else    -> reject
C or C++ plus any other language -> keep
no language stated               -> keep (silence is not rejection)
```

Detection of "other" languages is deliberately generous, because a false
positive there *keeps* a job, which matches the recall-first stance. Short
ambiguous tokens (`Go`, `R`) are matched case-sensitively so ordinary
prose does not register as a language.

**Ambiguous country codes.** `CA` is California in a US address and Canada
in an international one. Explicit non-US country signals are checked
*before* the US-state match, so "Ottawa, ON, CA" is excluded while
"Ontario, California" is not.

---

## Changing a rule safely

```bash
# 1. Edit the rule in backend/app/intelligence/eligibility.py
# 2. Bump ELIGIBILITY_RULE_VERSION so stored decisions read as stale
# 3. See what it would touch, writing nothing
python -m backend.scripts.backfill_job_evaluations

# 4. Apply it across the corpus
python -m backend.scripts.backfill_job_evaluations --apply
```

The most recent full re-evaluation rewrote 50,795 stored decisions in a
single pass and left nothing stale.

> **Do not skip the version bump.** A rule change without one leaves every
> stored row in place, still looking authoritative, and the only symptom
> is that new rules appear to do nothing.
