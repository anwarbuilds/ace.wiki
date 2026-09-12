# Operations

Everything needed to run, migrate, diagnose and recover ACE.

---

## Services

```bash
docker compose up -d
```

| Service | Port | Notes |
|---|---|---|
| `postgres` | **5433** on the host | Deliberately not 5432, to stay out of a local install's way |
| `migrate` | — | Runs `alembic upgrade head`, then exits. Has **its own image**. |
| `scheduler` | — | The polling loop. Healthcheck asks whether anything was polled lately. |
| `web` | **8000** | FastAPI plus the single-file client |

---

## The gotcha that has caused three incidents

> **`docker compose build` restarts nothing.**
>
> Containers bake the source at build time. After a build you must run
> `docker compose up -d --force-recreate <service>`, or the container
> keeps serving the old image.
>
> **Rebuild `migrate` too.** It has its own image off the same
> Dockerfile, so rebuilding only `web` and `scheduler` leaves migrations
> that exist on disk unapplied and the Alembic head one revision behind,
> **silently**.

```bash
docker compose build web scheduler migrate
docker compose up -d --force-recreate web scheduler migrate
```

---

## Health

The scheduler is a loop, not a server, so process liveness proves very
little: a crash loop reads as "restarting" and a wedged loop reads as
"up". The healthcheck asks the question that matters — has anything been
polled successfully in the last 45 minutes?

```bash
docker compose ps                      # healthy / unhealthy
docker compose logs -f scheduler
python -m backend.scripts.scheduler_health
```

The interface tells the truth about this too. It reads **"Not updating ·
Last pull 1h ago"** in amber rather than continuing to say "ACE Live". The
only clue before was a timestamp quietly ageing next to the word "Live".

```sql
-- when did each source last succeed?
SELECT source, source_account, last_success_at
FROM source_states ORDER BY last_success_at LIMIT 20;
```

---

## Migrations

```bash
docker compose exec web alembic current      # should say NNNN (head)
docker compose exec web alembic upgrade head
```

Current head: **`0028`**.

---

## Rebuilding derived data

Both are read-only until `--apply`.

```bash
# Evaluations. Run after every gate change, having bumped
# ELIGIBILITY_RULE_VERSION first.
python -m backend.scripts.backfill_job_evaluations
python -m backend.scripts.backfill_job_evaluations --apply
python -m backend.scripts.backfill_job_evaluations --apply --all   # force everything

# Resume scores
python -m backend.scripts.rescore_jobs --apply
```

A full re-evaluation of the corpus rewrites roughly 50,000 rows and takes
several minutes. It is safe to run while the scheduler is polling.

---

## Diagnosing "why is this job not in my queue?"

Work down the list. The answer is nearly always one of these.

1. **Is the company a source at all?**
   ```sql
   SELECT * FROM job_sources WHERE company_name ILIKE '%name%';
   ```
   If not, check `source_probes` for why, and see
   [Coverage and Discovery](Coverage-and-Discovery).

2. **Was the posting ever seen?**
   ```sql
   SELECT id, title, is_active, first_seen_at FROM jobs
   WHERE company ILIKE '%name%' ORDER BY first_seen_at DESC;
   ```

3. **What did the gate decide, and under which rules?**
   ```sql
   SELECT eligibility_status, rule_version, reason_codes
   FROM job_evaluations WHERE job_id = <id>;
   ```
   A `rule_version` older than the current one means the decision is
   stale — run the backfill.

4. **Is it filtered rather than absent?** The Queue's own filters, and the
   optional 15-day detection-age chip, hide without deleting.

---

## Recovering from a machine shutdown

**Nothing to do.** Compose restarts everything at boot, and the
scheduler's next cycle closes the gap by itself: it polls the live board
listings, so any posting that appeared while the machine was off and is
still open is detected as `NEW` on the next pass.

A 23-hour outage was verified to recover this way with no intervention.

---

## Timezones

Containers run on **UTC**. Anything rendering a **date** for a person to
read must go through `settings.display_timezone`, not the container clock,
or it reports the wrong day every evening.

---

## Never guess which rows are test data

> While cleaning up after a test, `job_marks` rows "updated in the last 20
> minutes" were deleted as a proxy for the test's own writes. The user had
> re-imported their spreadsheet minutes earlier, so that caught **52 real
> applications** along with the 3 test ones.
>
> Recovered only because the spreadsheet still existed.
>
> **Delete by an identity that is actually specific, or read the rows
> first and delete them by id.**

---

## Backups

Not yet automated — this is part of the production milestone. Until then:

```bash
docker compose exec postgres pg_dump -U ace ace | gzip > ace-$(date +%F).sql.gz
```

> Never run `docker compose down -v` unless the PostgreSQL volume should
> genuinely be destroyed.

---

## Secrets

Real credentials live in `.env`, which stays git-ignored. Safe
placeholders live in `.env.example`. Never commit API keys, tokens, or
database credentials.
