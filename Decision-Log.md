# Decision Log

Decisions that shaped the system, and the incidents behind them. **Do not
silently reverse these.** If one looks wrong, raise it.

The full narrative record lives in `docs/ACE-KNOWLEDGE.md` in the
repository; this page is the index of the ones with the longest reach.

---

## Product shape

**Email was removed entirely** *(2026-09-06)*
ACE originally sent digest emails. The web application is the only surface
now, and the whole notification subsystem was deleted: outbox, digests,
SMTP, delivery worker, roughly 4,000 lines of code and tests. The
`notification_outbox` and `notification_digests` tables remain in the
database as history, with no code behind them.

**The gate is binary: PASS or REJECT** *(2026-09-05)*
There was a `STRETCH` tier. It was removed because the user wants one list
meaning "apply to this", not tiers to reason about. Three-year roles
became plain `PASS`.

**Internships excluded** *(2026-09-06)*
Controlled by `INCLUDE_INTERNSHIPS` in `eligibility.py` — a flag rather
than deleted code, because search strategy changes more often than code
should. Removed 1,250 postings.

**Unlabelled roles are included**
A terse posting stating no experience bar and never saying "new grad" is
frequently open to one. Excluding them was tried and reversed. The
early-career signal is kept for **ordering**, not exclusion.

**Old postings hide, they are never deleted** *(2026-09-07)*
Asked to "delete jobs older than 15 days", the two readings were offered
explicitly rather than guessed at, because they are not close: hard
deletion would break skills-gap analysis and resume statistics (both read
the full historical set) and would make URL-based application matching
fail for anything purged. The non-destructive reading was chosen, keyed on
**detection time** rather than `posted_at`, since most postings have no
trustworthy publish date. It is **off by default**.

---

## Interface

**The queue is the primary page**
A queue implies an end, and a finishable list is the point. Rejected: a
Sessions page (a session is a grouping of the feed, not a place), a Today
page (755 of 777 jobs were "today", so it would hold 97% of the queue),
and an Applied page as a *destination* (it is an annotation, and building
one starts the slide into becoming an ATS).

**Sorts combine, and say so in words** *(2026-09-07, revised 2026-09-11)*
Up to three keys, applied in order. Turning a sort on makes it **primary**,
the way clicking a column header does — appending it instead put "Not
applied first" third, where it only broke ties and looked broken.

The numbered badges were later read as decoration, so they now read
`1st` / `2nd` / `3rd` over a plain-English line stating the combination.
But the badge was never the real bug: an applied row was being re-inserted
at position one on **every** load, because the hold that keeps a
just-marked row visible for one load was cleared only on navigation. The
sort had worked correctly all along and was being overruled by the client
afterwards.

**"Early career" filters what you can apply to** *(2026-09-11)*
The chip filtered on the early-career label alone, so of 986 qualifying
postings it showed 385 and hid 52 stating one to three years — including
**every one** of the 33 three-year roles, which is the exact band it was
being used to find.

Renaming it "Labelled early career only" to make that visible was tried
and failed immediately: the user could not find the control they reach for
by recognition. The name went back, and the **behaviour** changed instead.
The chip and the experience sort now read one shared definition, because a
chip filtering to a different set than the sort orders by would make the
rows leading the list vanish when you narrow to them.

**New grad is a separate flag from early career** *(2026-09-11)*
Asked for separately, so stored separately. `is_new_grad` reads the title
only. Stored rather than matched in SQL at read time, because the
alternative was a second copy of the patterns as a Postgres regex — the
drift the company-tier work already learned to avoid, and something the
SQLite test database cannot run at all.

**Gold is budgeted**
One gold fill per viewport. Never on secondary buttons, timestamps,
ordinary borders, status badges, or unknown states.

**Em dashes are prohibited in the interface**
A permanent content rule. Titles arriving from sources with one are
normalised to a comma at render time, since ACE does not control upstream
text.

---

## Data

**Marks are durable and server-side**
Saved, reviewed, dismissed and applied are the only job data ACE cannot
recompute. `review_state` is one column rather than two booleans because
reviewed and dismissed both mean "handled", and a row claiming both would
have no correct rendering. Saved and Archive filter **in SQL**, so they
search all postings — a browser-local version filtered whichever page
happened to be loaded, so a job saved at position 400 silently vanished.

**Marked pages ignore the gate** *(2026-09-07)*
The Applied page showed a fraction of the applications, because
`mark=applied` still carried the default `statuses=PASS`. Asking the gate
"should you apply to this" about something already applied to is
meaningless, and it silently deleted most of the record.

**The corpus has a start date, and it matters** *(2026-09-07)*
ACE first saw anything on **2026-08-29**. Application history predates it,
and only postings still open on that date could ever be linked. This is
not a matching failure and must not be presented as one; `/api/stats`
exposes `corpus_started_at` so the interface can say it plainly.

**Application import never guesses** *(2026-09-06)*
The asymmetry decides the design: a missed match costs one row you
re-check by hand, while a wrong match silently tells you that you already
applied somewhere you did not, so you never apply. Three strategies,
strongest first: posting URL, company plus exact title, then company plus
0.75 title-word overlap. **When two postings are equally good the row is
reported as ambiguous and left to you**, never resolved by an arbitrary
tiebreak. Ambiguity is a reason not to guess *which* posting it was, never
a reason to forget the application happened.

---

## Engineering practice

**Tests pin every bug found.** 706 Python tests, a real-Chrome browser
suite, and 89 matcher cases.

**Confirm a new test fails against the bug it describes.** A test written
for a fixed bug once passed against the reintroduced bug, and only a
deliberate mutation run caught it. On another occasion the mutation itself
silently matched nothing and "passed" — check that the mutation took.

**Assert on the server, not the DOM, for anything that persists.**
Waiting on rendered text confirms a click was handled, not that the write
completed. A racing test once left four real jobs marked applied.

**The client has browser tests because unit tests never found an
interface bug.** Every one so far was found by a person looking at the
page: a primary action pushed below the fold, a list stuck on skeletons, a
sort that silently did nothing, and a deletion that removed unrelated
functions and left the app blank.

**Verify, don't assume.** Numbers in reports come from the running system,
not memory.

**State limitations plainly.** Several good decisions came from saying
"this cannot be done" rather than attempting a workaround.

**Do not bypass access controls.** Apple's bot protection was respected
rather than circumvented. Microsoft's certificate mismatch was not worked
around by disabling verification. This is the standing policy.

**One change at a time**, verified against live data before the next.
