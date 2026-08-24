---
name: java-performance-review-skill
description: Static performance review of a Java Enterprise repository — find real and potential bottlenecks, scalability blockers and architecture risks before production, and emit a severity-ranked report. Carries 410 catalogued rules (Java/collections/streams/concurrency, Spring transactions, Hibernate, jOOQ, SQL, PostgreSQL, Liquibase, Kafka, microservice architecture) plus a severity model, a scoring formula and report templates. Use when someone asks for a performance/scalability review, an N+1 or lock-contention hunt, or a pre-release perf audit of a JVM service. Do NOT use as a style linter (code-style), as a substitute for module design (program-design), or to invent findings that no code proves. Read-only over the target repo — it produces a report, not a patch; applying the findings is performance-review-fix-skill. Keywords - performance, N+1, index, transaction, lock contention, GC, thread pool, backpressure, scalability, bottleneck.
version: "1.0"
---

# java-performance-review-skill — static performance review of a Java repository

Find **real and potential** performance problems in a Java Enterprise repository and hand back a
report ranked by severity and expected effect. The analysis is **static**: source, SQL, migrations,
configuration. No profiler, no load test, no running system.

The hard rule that outranks everything else here: **inventing a problem is worse than missing one.**
Every finding MUST cite code, SQL, a migration or a config line — or be filed under `Manual Checks`
as something a human must confirm at runtime.

> **Companion files (read on demand, don't preload):**
> - [`checklist.md`](./checklist.md) — the mandatory analysis order and per-section checklist. Read when you start a review.
> - [`severity.md`](./severity.md) — what earns Critical/High/Medium/Low/Info, and the Confidence axis. Read before you label anything.
> - [`scoring.md`](./scoring.md) — Performance Risk Score formula (severity + architecture + scalability + database + confidence modifier). Read when you fill the Executive Summary.
> - [`taxonomy.md`](./taxonomy.md) — Rule ID format and the required shape of a rule. Read when you add a rule.
> - [`report-template.md`](./report-template.md) · [`report-template.html`](./report-template.html) — output skeletons. Read when you write the report.
> - [`rules/`](./rules/) — the rule catalogue itself. Load **only the files the chosen mode needs** (router below).

## Analysis levels

A finding is not only a local defect. Walk six levels and, when an effect crosses a component
boundary, describe the **system** problem, not just the line that shows it:

`1 class` → `2 module` → `3 microservice` → `4 whole repository` → `5 architecture` → `6 scalability`

## Modes

Ask the user for a mode **only if they did not name one** — then offer these eight, no more.
If a mode was named, start immediately, no questions.

| Mode | Scope | Rule files to load |
|---|---|---|
| **1. Full Performance Review** (recommended) | everything | all of `rules/` |
| **2. Database Review** | SQL, PostgreSQL, Liquibase, Hibernate, jOOQ | `sql/`, `postgres/`, `liquibase/`, `hibernate/`, `jooq/` |
| **3. Java Review** | collections, streams, concurrency, memory, JVM | `java/` |
| **4. Spring Review** | transactions, REST, DI, scheduling, cache | `spring/` |
| **5. Messaging Review** | Kafka, ActiveMQ, async processing | `kafka/` |
| **6. Architecture Review** | service interaction, sync calls, cycles, fan-out, orchestration | `architecture/` |
| **7. Scalability Review** | horizontal scaling, shared state, distributed locks, hot tables/partitions/rows, cache scalability | `architecture/`, `kafka/scaling.md`, `postgres/locking.md` |
| **8. Quick Review** | Critical + High checks only, for a fast answer | all, filtered by severity |

## Analysis order — fixed

`1 repository` → `2 modules` → `3 database` → `4 messaging` → `5 REST APIs` → `6 architecture` →
`7 scalability` → `8 final report`

Selective analysis is forbidden: every section is checked even if Critical findings already piled up
elsewhere (`checklist.md`).

## Rule router — where the 410 rules live

| File | Prefix | Rules | Covers |
|---|---|---:|---|
| `rules/java/core.md` | `JAVA-` | 20 | boxing, string building, exceptions on hot paths, reflection |
| `rules/java/collections.md` | `JAVA-COL-` | 25 | wrong container for the access pattern, O(n) lookups in loops, resizing |
| `rules/java/streams.md` | `JAVA-STR-` | 25 | stream misuse, needless materialization, parallel-stream traps |
| `rules/java/concurrency.md` | `JAVA-` | 30 | lock contention, thread pools, blocking on shared state |
| `rules/spring/transactions.md` | `SPR-` | 30 | transaction scope, propagation, long transactions, `@Transactional` misuse |
| `rules/hibernate/session.md` | `HIB-` | 20 | session/fetch lifecycle, N+1, lazy loading outside the session |
| `rules/hibernate/batch.md` | `HIB-` | 30 | batch inserts/updates, flush strategy, identity generators |
| `rules/jooq/core.md` | `JOOQ-` | 30 | fetch strategy, mapping cost, per-row round trips |
| `rules/sql/general.md` | `SQL-` | 30 | non-sargable predicates, `SELECT *`, N+1 at the SQL level, pagination |
| `rules/postgres/indexes.md` | `PG-` | 30 | missing/unused/duplicate indexes, index-only scan opportunities |
| `rules/postgres/locking.md` | `PG-` | 30 | lock escalation, hot rows, long transactions vs vacuum |
| `rules/liquibase/general.md` | `LB-` | 30 | blocking DDL, table rewrites, index creation without `CONCURRENTLY` |
| `rules/kafka/producer.md` | `KAFKA-` | 20 | batching, acks, sync sends, serialization cost |
| `rules/kafka/consumer.md` | `KAFKA-` | 20 | poll loop, commit strategy, blocking handlers, rebalances |
| `rules/kafka/scaling.md` | `KAFKA-` | 20 | partitioning, consumer-group sizing, hot partitions, lag |
| `rules/architecture/microservices.md` | `ARCH-` | 20 | sync call chains, fan-out, cycles, chatty integration, shared state |

Rule IDs are **permanent**: never renumber, never reuse an ID, only append (`taxonomy.md`). They are
also the address the fix loop works by — its branches and commits are named after them.

## Finding record — required fields

Every finding carries all nine:

`ID` · `Title` · `Severity` · `Confidence` · `Technology` · `Description` · `Evidence` ·
`Recommendation` · `Expected Improvement`

- **Severity** — `Critical` › `High` › `Medium` › `Low` › `Info`, judged by blast radius,
  *independently of likelihood* (`severity.md`). A rare deadlock is `Critical` / `Confidence: Low`.
- **Confidence** — `High` / `Medium` / `Low`: how sure the static evidence is.
- **Evidence** — a pointer to a Java class, an SQL statement, a Liquibase changeset, a config key or
  a code fragment. No pointer, no finding.
- **Expected Improvement** — `Very High` / `High` / `Medium` / `Low` wherever it can be estimated.

## Manual checks — what static analysis cannot settle

When the evidence cannot close the question statically, do **not** guess a severity: put it in
`Manual Checks` with the exact thing to run — `EXPLAIN ANALYZE`, `pg_stat_statements`, JVM metrics,
GC logs, Kubernetes resource limits, Helm values, Prometheus/Grafana panels.

A **missing** Helm chart is not a defect. It produces a `Manual Helm Review` section listing what to
verify by hand.

## Report

Sections, in this order: `Executive Summary` · `Critical Issues` · `High Priority` ·
`Medium Priority` · `Low Priority` · `Scalability Risks` · `Architecture Risks` · `Manual Checks` ·
`Top 10 Improvements` · `Estimated Performance Impact`.

**Where it goes.** In a rationaldev repo generated documents live under `docs/`, so write
`docs/perf-review/<YYYY-MM-DD>/report.md` (or `report.html`) — not the repository root, which is
upstream's default. If the user names a path, use theirs. Markdown is the default; HTML on request,
from `report-template.html` (table of contents with anchors, collapsible severity sections, severity
colour coding, highlight.js from CDN, responsive layout).

**Output language** — the user's. Default Russian.

## Handoff — the last step of every review, not an option

The review is not finished when the file is written. Once `report.md` exists, **always** close with
the handoff — it is a required step, not a courtesy:

1. State where the report is and give the count by severity (`3 Critical · 7 High · …`).
2. Offer the fix loop in one line, naming it: *«Могу перейти к исправлениям — скилл
   `performance-review-fix-skill`: на каждую находку предложу фикс, ты выберешь, что чинить.»*
3. **On the user's consent, load [`performance-review-fix-skill`](../performance-review-fix-skill/SKILL.md)**
   and enter it at its Step 1 with this report as input.

Rules for the handoff:

- Offering is mandatory; **entering is not** — no consent, no fix loop, and the review ends there.
- **MUST NOT** start fixing inside this skill even if the user says «чини» — that instruction is the
  consent to *load the other skill*, not a licence to edit code from here. The selection gate lives
  in `performance-review-fix-skill` (its Step 2) and applies regardless of how eager the user sounds.
- Findings MUST carry stable IDs (`taxonomy.md`) — they are what the fix loop, its branches
  (`feature/AI_fix_<RULE-ID>`) and its commits address.

## STOP rules

- **No evidence → no finding.** Move it to `Manual Checks` or drop it.
- **Never inflate severity** to make the report look sharper; `severity.md` decides, not the mood.
- **A recommendation is not a defect.** Optional improvements are `Info`, never `High`.
- **Do not patch.** This skill reviews and reports. Turning a finding into a code change is
  [`performance-review-fix-skill`](../performance-review-fix-skill/SKILL.md) — it drafts a fix per
  finding, waits for the user to select, and commits each one on its own branch. Hand the report
  over; do not start editing because a fix looks obvious.
- **Not a style linter.** Formatting and naming conventions belong to `code-style`.

## Self-check checklist

- [ ] Mode chosen (asked only if the user did not name one)
- [ ] The fixed analysis order was followed end to end, no section skipped
- [ ] Only the rule files the mode needs were loaded
- [ ] Every finding has all nine fields, `Evidence` included
- [ ] Severity assigned per `severity.md`, independently of likelihood
- [ ] Cross-component effects described as system problems, not local defects
- [ ] Unprovable claims moved to `Manual Checks` with a concrete command/metric
- [ ] Performance Risk Score computed per `scoring.md` for the Executive Summary
- [ ] Report written to `docs/perf-review/<YYYY-MM-DD>/report.md` in the user's language
- [ ] Findings carry stable IDs so `performance-review-fix-skill` can address them
- [ ] Handoff done: report location + severity counts stated, fix loop offered by name

## Coverage and provenance

Imported from **[trollimo/java-performance-review-skill](https://github.com/trollimo/java-performance-review-skill)**,
upstream commit `b59fa65` (2026-07-10). The rule files, `severity.md`, `scoring.md`, `taxonomy.md`,
`checklist.md` and both report templates are vendored **verbatim** (Russian, as upstream wrote them);
this `SKILL.md` is the rationaldev entry point and replaces the upstream one — it adds the
frontmatter the skill registry requires, the rule router, the handoff and the checklists.

Upstream declares more technologies than it has rules for. Only the 16 rule files that had content
were vendored; its empty stubs were not. There are **no rules yet** for: JDBC, JVM/GC tuning, Java
memory · I/O · NIO · algorithms, Hibernate query/cache/fetch/locking/inheritance, jOOQ
batch/fetch/mapping, SQL joins/indexes/aggregation/pagination/functions, PostgreSQL
vacuum/statistics/partitioning, Sybase, ActiveMQ, Redis, REST/HTTP, WebSocket, Spring
async/cache/events/mvc/scheduling/security, Docker, Helm, scalability (horizontal/vertical/stateful)
and architecture bottlenecks/fan-out/integration/scalability. In those areas review from first
principles, mark findings `Confidence: Medium` or lower, or route them to `Manual Checks`. New rules
follow `taxonomy.md`.
