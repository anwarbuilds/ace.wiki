# Coverage and Discovery

Discovery used to be entirely downstream of three community-maintained
README files. That made ACE's recall a function of whoever last edited
someone else's repository.

One example settled it: a Cursor posting was found by hand, and ACE had
missed it. Cursor runs on Ashby, an adapter ACE has supported from the
start, and resolving its board takes one call with 128 jobs behind it.
None of the three lists mentioned Cursor even once, so no automated path
could ever have reached it.

**The machinery was never the problem. The list of names was.**

---

## ACE owns its target list

`backend/app/coverage/companies.py` holds **411** companies. Add a name
there and the next discovery run probes it, verifies the board really
belongs to that employer, and registers it.

A name that resolves to nothing is not a mistake. It stays on the list and
is retried, because a company that self-hosts today may move onto a
supported board tomorrow.

> **Write names that identify one company.** Verification compares a
> board's declared name against the name on the list, and a short generic
> name passes against the wrong employer. "Aurora" matched a board
> declaring itself "Aurora Labs", a Web3 company rather than the
> self-driving one. It was registered, caught in an audit, and removed.
> Prefer "Aurora Innovation" over "Aurora", "Bolt Financial" over "Bolt".

---

## Where coverage stands

283 of 411 reachable. Every company that is not is recorded with the
reason, in `source_probes`.

| Outcome | Count | Meaning |
|---|---|---|
| Reachable | 283 | Board found, verified, polling |
| `no_board_found` | 94 | Careers page renders client-side; needs a headless render step |
| `site_unreachable` | 18 | Nothing answers for the name |
| `other_ats` | 10 | Hires through an ATS with no adapter yet |
| `no_postings` | 5 | Readable board, nothing open today |
| `refused` | 1 | Name resolves to a different company |

That is five distinct pieces of future work, three of them countable,
rather than one undifferentiated wall of 128 failures.

---

## How a board is found

```mermaid
flowchart TB
    N["Company name"] --> G["Guess board slugs<br/>Greenhouse · Ashby · Lever<br/>SmartRecruiters"]
    N --> C["Read the company's own<br/>careers page for a board link"]

    G --> V{"Verify"}
    C --> V

    V -->|"board's declared name<br/>matches the company"| REG["Register in job_sources"]
    V -->|"mismatch, placeholder<br/>postings, or namesake"| REJ["Record why in source_probes"]

    style REG fill:#1e4620,color:#fff
    style REJ fill:#4a3a10,color:#fff
```

**Workday is never guessed.** The data-centre number is not derivable, so
a Workday tenant is only ever read off a careers page.

**SmartRecruiters verifies best** of the guessable ones, because every
posting carries `company.name` written by the employer itself.

---

## Verification is a floor, not a formality

A sweep once proposed 26 boards. **Four were wrong, and all four had
passed every automated check.**

- `ashby/astera` is the Astera Institute, a research foundation, not
  Astera Labs.
- `smartrecruiters/glean` is Glean AI, an expense-management fintech, not
  Glean the search company.
- The `uber` and `bigcommerce` SmartRecruiters boards hold nothing but
  "Test UAT" and "Rene's Test Job".

Three changes came out of that audit:

1. Posting prose is held to the **whole name** rather than a
   suffix-stripped key.
2. Boards holding only placeholder postings are refused.
3. The two namesakes are recorded in `NAMESAKE_BOARDS`, because **no rule
   separates two real companies with one name** — which is what a human
   confirmation is for.

Rejecting was not enough on its own. With the other fixes in place the
search continued and found the *right* boards: Astera Labs at
`greenhouse/asteralabs` with 164 postings, and BigCommerce at its real
Workday tenant.

---

## Three smaller faults, each costing real companies

- **Calm's board declares itself "Calm.com"**, and exact equality against
  "Calm" refused it.
- **Zendesk's careers page is larger than the 200 KB the page reader
  took**, so the Workday link sat past the cut and the company looked
  unreachable because of a buffer size.
- **Guessing `<name>.com` and reading whatever answered** put "Adept" on
  Omron's robotics division and "Beta Technologies" on an unrelated
  software firm — pages that were then searched for a board to subscribe
  to.
- **`worldlabs.com` is a parked domain** whose title carries the company
  name, so it read as a positive identification and ended the search
  before `worldlabs.ai`, where the real board is linked in plain HTML.

---

## What the last audit recovered

Coverage had reported 154 of 411 companies as out of reach, with the
standing explanation that they self-host, sit on Workday, or build their
careers page in the browser. Auditing them one at a time found that
explanation was **mostly wrong**.

Discovery had only ever probed three of the nine ATSs ACE can already
read. The Workday, SmartRecruiters and Eightfold adapters had existed for
months, while the board-guessing list contained only Greenhouse, Ashby and
Lever. So Canva (263 postings), Freshworks (144), Wise (427), Cadence
(591) and Zendesk (89) were invisible to a system that could read every
one of them.

Result: **24 new boards and 2,280 postings** that were not arriving
before.

---

## The bucket deliberately left open

94 companies publish careers pages that render entirely in the browser
(Zoom, Shopify, Wiz, Retool, dbt Labs and others). Closing that gap needs
a headless render step inside discovery.

That is new surface area — a browser in the scheduler path — and is worth
explicit sign-off before building rather than being added quietly.
