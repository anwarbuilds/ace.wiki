# Source Adapters

An adapter has exactly one job: turn a provider's payload into a
`CanonicalJob`. It knows nothing about eligibility. If an adapter ever
needs to know what "senior" means, the design has gone wrong.

---

## The nine integrations

| Provider | Accounts | Description available | Conditional HTTP | Notes |
|---|---|---|---|---|
| Greenhouse | 200 | Full, in the listing | Yes | The most common board. Cheapest to poll. |
| Ashby | 197 | Full, in the listing | Yes | Second most common. |
| Lever | 38 | Full, in the listing | Yes | |
| Workday | 17 | Per-posting detail call | **No** — lists via `POST` | Multi-tenant. 20 postings per page, hard cap. |
| SmartRecruiters | 15 | Per-posting detail call | Yes | Verifies best: every posting carries `company.name` written by the employer. |
| Eightfold | 1 | Per-posting detail call | **No** — response embeds per-request session fields | Netflix. Multi-tenant but most tenants return 403. |
| Eightfold PCS | 1 | Per-posting detail call | No | Second API generation of the same platform. |
| Amazon | 1 | In the search result | **No** — generated per request | A search index, not a board. |
| Simplify feed | 2 | **None** | Yes | Curated new-grad list. Browse-only. |

---

## Poll cadence

Cadence is per source row in `job_sources.poll_interval_seconds`, read
from the database each cycle, so changing one takes effect without a
restart.

| Interval | Sources | Rationale |
|---|---|---|
| 5 minutes | 114 | The active core: companies worth knowing about immediately |
| 15 minutes | 214 | The broad middle |
| 30 minutes | 14 | Workday tenants and the curated feed. Enterprise employers do not post often enough to need more |
| 1 hour | 2 | Eightfold |
| 24 hours | 128 | Long tail, plus Amazon's search index |

---

## Workday

Workday hosts each employer on its own tenant, which is why a single
adapter unlocks a large share of the enterprise market rather than one
company at a time.

```
https://{tenant}.{wd}.myworkdayjobs.com/{site}

POST /wday/cxs/{tenant}/{site}/jobs       list, 20 per page
GET  /wday/cxs/{tenant}/{site}{path}      one posting, with description
```

Configuration needs both halves of the identity **and** the host, because
the data-centre number differs per tenant and cannot be derived:

```
source_account   nvidia/NVIDIAExternalCareerSite
source_host      nvidia.wd5.myworkdayjobs.com
```

Zendesk is `wd1`, BigCommerce is `wd12`. There is no pattern. This is why
a Workday tenant is only ever read off a company's own careers page and
never guessed.

**Listing is expensive, detail is not.** Workday caps a page at twenty
postings regardless of the requested limit, so a 2,000-posting tenant
costs 100 list requests before any description is read. Server-side
`searchText` cannot narrow this — it behaves as a fuzzy OR, and searching
"software engineer" against a 2,000-posting tenant still returns 1,719
results, so filtering there would be both ineffective and lossy.

| Measure | Effect |
|---|---|
| Concurrent page fetching, capped at 4 | Intel: 173s to 11s |
| Detail fetched only for titles the gate keeps | NVIDIA: 72 detail requests instead of 2,000 |

Only **title** rules apply at list time, because Workday reports
list-level location as prose such as "2 Locations".

---

## Amazon

A search index rather than a board. The adapter walks `sort=recent`
newest-first and stops once a page predates the horizon, so a routine poll
costs a handful of requests rather than the full ten thousand.

Its requirements live in `basic_qualifications` and
`preferred_qualifications` rather than the description, so all three
fields are joined before evaluation. An adapter that read only
`description` would see no requirements at all and pass everything.

---

## Eightfold

The adapter is written against **Eightfold**, not Netflix, because
Eightfold is multi-tenant. Other tenants were probed: Chegg and Micron
return 403, so Netflix is the only open one today, but adding another is a
catalog row rather than a module.

It cannot use conditional HTTP, because the search response embeds
per-request session fields, so the body differs even when the postings do
not.

**There are two API generations and ACE originally knew one.** The second,
`eightfold_pcsx`, is a separate adapter rather than a branch inside the
first, because a single adapter guessing which generation it was talking
to would fail silently against the wrong one.

---

## The curated feed, and what it cannot do

SimplifyJobs publishes openly-licensed GitHub lists of new-graduate
postings. They cover exactly what direct polling cannot reach:

```
lifeattiktok.com    jobs.bytedance.com    www.tesla.com
jobs.apple.com      oraclecloud.com       careers.amd.com
```

The feed carries **no description**, so every rule that reads requirement
text cannot fire. Two things keep that honest rather than merely lax:

1. The feed is already curated to new-grad roles, so the population is
   pre-narrowed to the target.
2. Structured fields the feed *does* carry are rendered into the
   description as plain sentences, so the existing gate evaluates them
   through its normal rules rather than a second code path that could
   drift. A posting marked "Does Not Offer Sponsorship" becomes a sentence
   the sponsorship rule already recognises.

The lane is scoped to postings ACE cannot reach directly: an entry whose
URL resolves to a supported ATS is **skipped**, because that employer
belongs in the source catalog where the full description is available.
This prevents both duplication and under-vetting.

Postings from this lane are marked `UNVERIFIED` in the interface and sort
below verified ones.

---

## Why Apple, Google, Meta and Microsoft are absent

Each verdict was measured, not assumed.

| Employer | Verdict |
|---|---|
| **Netflix** | **Adapted.** Eightfold ATS with an open JSON route. |
| **Apple** | Its API answers automated requests with bot-protection responses (436, then a redirect). **Working around an access control was rejected as an approach.** Covered through the curated feed instead. |
| **Google** | Not adaptable. `careers.google.com/api/v3` returns 404; the jobs page is 1.25 MB of client-rendered HTML with no JSON-LD on search or detail pages. |
| **Meta** | Not adaptable without defeating protections. The GraphQL route needs a POST with session tokens; the page is client-rendered and its `ld+json` carries no JobPosting. Not bypassed, per the Apple precedent. |
| **Microsoft** | Blocked by Microsoft's own TLS misconfiguration: `gcsservices.careers.microsoft.com` presents a certificate valid only for `*.azureedge.net`. **Disabling verification would expose every ACE request to interception, so it is refused.** May fix itself on their side; worth re-checking. |

---

## One fetch path per provider

There were once two ways to fetch Greenhouse: the dispatcher, and an older
runner used only by a diagnostic script. When adapters changed to return
three values, the unused path still did `tuple(jobs)` and produced a
three-element tuple whose first element was a list instead of a job.
Silently wrong, no exception, no log line. Its tests missed it because
they used fake fetchers.

The duplicate path is deleted, and `test_adapter_contract.py` now checks
the **real** adapter functions, so adapter shape and dispatcher
expectation cannot drift apart again.

---

## Adding an adapter

1. Write `app/adapters/<provider>.py` returning `CanonicalJob` objects.
   No eligibility knowledge.
2. Register the `SourceType` and wire the dispatcher.
3. Add it to `test_adapter_contract.py` — against the real function, not
   a fake.
4. Insert a `job_sources` row. The scheduler picks it up within a cycle.

> **A catalog row that cannot be parsed is skipped with a warning, not
> fatal.** Registering a `SourceType` the running image did not know about
> once crashed the scheduler on every restart, and `restart:
> unless-stopped` dutifully restarted it into the same crash for an hour.
> One unpollable source is not a reason to stop polling the other 471.
