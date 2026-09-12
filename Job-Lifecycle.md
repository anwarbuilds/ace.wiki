# Job Lifecycle and Persistence

Persistence answers one question — **what changed?** — and deliberately
does not answer whether anything should be surfaced. That belongs to the
[gate](Eligibility-Gate).

---

## Identity is not content

```
identity  =  (source, source_account, external_id)     never changes
content   =  SHA-256 of the normalised posting          changes freely
```

Separating the two is what makes a retitled posting an `UPDATED` rather
than a new job plus a false closure. Collapse them and every copy edit
on the employer's side looks like a role closing and a different one
opening, which destroys both the queue and the application history
attached to it.

---

## States

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NEW: first seen in a snapshot
    NEW --> UNCHANGED: hash matches
    NEW --> UPDATED: hash differs
    UNCHANGED --> UPDATED: hash differs
    UPDATED --> UNCHANGED: hash matches
    UNCHANGED --> CLOSED: absent from a trusted snapshot
    UPDATED --> CLOSED: absent from a trusted snapshot
    CLOSED --> REOPENED: present again
    REOPENED --> UNCHANGED: hash matches
    REOPENED --> UPDATED: hash differs
```

`first_seen_at` is written **once**, on first discovery, and never touched
again by re-observation. `repository.py` updates only `last_seen_at` on an
existing record, so the field genuinely ages rather than resetting on
every poll. Anything keyed on detection age depends on this.

---

## A snapshot is authoritative, and that cuts both ways

Anything absent from a snapshot is treated as closed. That is the whole
mechanism for detecting closures, and it is also the reason two things are
refused outright.

**An empty snapshot is never trusted.** An unexpectedly empty ATS response
is far more likely to be an upstream failure than every job at that
company closing simultaneously.

**A partial result is never returned.** Amazon once returned a 504 on page
ten of a twenty-page walk. Returning the nine good pages would have marked
hundreds of live jobs closed — far worse than failing the poll outright.

Paginating adapters therefore retry transient failures (429, 500, 502,
503, 504, connection errors) a bounded number of times with jittered
backoff, honouring `Retry-After` up to a cap.

> A **404 is never retried.** It is a real answer about a board that no
> longer exists, and retrying it would hide a catalog problem behind a
> slow poll.

---

## Shallow postings

Workday, SmartRecruiters and Eightfold return a cheap list and require a
separate request per posting for the description. Fetching all of them is
prohibitive: one SmartRecruiters source took 949 seconds for 1,631
postings.

Details are now fetched **only for titles the gate would keep**, using the
real gate rather than a copy of it that could drift. That source now takes
18 seconds and 91 detail requests.

Every listed posting is still emitted, **including the skipped ones**,
because the snapshot is authoritative for lifecycle: omitting them would
mark live jobs closed on every poll. Skipped postings carry an empty
description, which is safe because the predicate only skips what the gate
already rejects on title, and self-healing because a later rule change
makes the next poll fetch the detail, change the content hash, and
re-evaluate in full.

---

## Freshness, and why baseline suppression was removed

The first design suppressed all alerts on a source's first poll. That
meant a company discovered today, with an excellent role posted yesterday,
would never surface. It was removed.

What replaced it is a freshness policy rather than a suppression:

| Observation | Baseline | Rule |
|---|---|---|
| `NEW` | yes | Must also be posted within the freshness window |
| `NEW` | no | Always surfaceable — it demonstrably appeared after a prior snapshot |
| `REOPENED` | any | Always surfaceable — reopening is current evidence |
| `UPDATED` | any | Must be posted within the freshness window |

A source is baseline **exactly once, ever**, so the caution costs one poll
per company for the lifetime of that company.

Crucially, a posting held back by freshness is **still persisted, still
active, and still searchable**. Freshness governs attention, never
inclusion.

---

## Conditional HTTP

452 sources replay the HTTP validator (`ETag` / `Last-Modified`) from
their previous poll, so an unchanged board answers `304` with no body and
the entire download and diff are skipped. 449 of them did so within the
last two hours.

Measured before wiring this up: **75 MB per full cycle, roughly 21 GB a
day** at a five-minute cadence, almost all of it byte-identical.

Two sources cannot use it. Workday lists via `POST`, and Amazon generates
its search response per request.

A `304` means the list is byte-identical, so nothing was added, edited or
closed. Only the success markers move.

> **The safety valve.** A provider returning a stale validator could keep
> answering `304` forever and ACE would go quietly out of date — the
> failure this system is least able to notice, because silence produces no
> error. Every source is therefore fetched unconditionally at least once
> every six hours, which bounds how long a bad validator can hide changes.

---

## Duplicate postings

A company that lists one role in four cities produces four postings with
character-identical titles. They are genuinely distinct openings and are
kept as such, but the queue collapses them under one row with a "N similar
openings" affordance, because four identical lines read as a rendering bug
rather than as four cities.

This matters beyond display. When importing an application tracker, a row
naming that title is genuinely ambiguous, and the importer reports it as
ambiguous rather than picking one. See [Decision Log](Decision-Log).
