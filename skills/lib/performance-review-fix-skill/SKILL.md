---
name: performance-review-fix-skill
description: Turn a finished java-performance-review-skill report into applied fixes, one finding at a time, under human selection. For every finding the agent drafts a fix proposal (what changes, where, blast radius, expected effect, risk); the USER picks which ones to fix; the agent then loads the domain skill the finding's technology routes to, makes that one change, verifies it, and commits it alone on its own branch cut from the trunk — one fix = one branch `feature/AI_fix_<RULE-ID>` = one commit = one PR. Use after a performance report exists and the user wants the findings actually fixed. Do NOT use to produce the report (java-performance-review-skill), to fix anything the user did not select, or to push a contract/schema-breaking change through — that escalates to the normal SemVer vertical with its gates. Keywords - perf fix, apply findings, N+1 fix, index fix, AI_fix, one branch per fix.
version: "1.0"
---

# performance-review-fix-skill — from report to committed fixes, one finding at a time

**In:** a finished report from [`java-performance-review-skill`](../java-performance-review-skill/SKILL.md) —
`docs/perf-review/<YYYY-MM-DD>/report.md`, findings carrying `ID` / `Severity` / `Evidence`.
**Out:** one branch per fixed finding, carrying exactly one commit, plus a fix log that ties each
branch and commit back to the finding it closes.

The loop is deliberately **not** autonomous. The agent proposes; **the user selects**; only then does
code change. Selection is the human gate of this skill — the agent never decides on its own that a
finding is worth fixing, and never fixes anything adjacent that "was obviously wrong too".

> **Companion file (read on demand, don't preload):**
> - [`proposal-template.md`](./proposal-template.md) — the proposal card, the selection menu format,
>   the commit-message template and the fix-log format. Read at Step 1, before you draft proposals.

## The loop

`1 propose` → `2 user selects` → `3 route to the domain skill` → `4 branch off trunk, apply, verify` →
`5 commit, return to trunk` → back to 2 for the next selected finding.

One pass through steps 3–5 handles **exactly one finding** and produces **exactly one branch with
exactly one commit on it**. Never put two findings in one pass, one branch or one commit, even when
they sit in the same file.

## Step 1 — propose a fix for every finding

Read the report. For each finding draft a **proposal card** (`proposal-template.md`) carrying:

`ID` · `Severity` · `Where` (file:line / SQL / changeset) · `Fix` (the concrete change, 1–3
sentences) · `Class` (see below) · `Blast radius` (files, modules, callers touched) ·
`Expected effect` (from the finding's `Expected Improvement`) · `Risk` · `Verified by` (which test,
benchmark or query plan proves it).

Every proposal MUST stay anchored to the finding's `Evidence`. A finding whose evidence has gone
stale (code moved or already changed) is reported as **stale**, not silently re-derived.

**Class** decides whether the finding is even eligible for this loop:

| Class | What it means | What happens |
|---|---|---|
| `local` | behaviour-preserving change inside a module — algorithm, container, fetch strategy, batch size, index, pool setting | eligible, this loop fixes it |
| `contract` | changes a documented contract: API response/params, message format, DB schema seen by another service, public method signature | **not** eligible — `STOP`, escalate to the SemVer vertical (`minor` / `major`) with Gate #1/#2 |
| `manual` | cannot be settled statically — needs `EXPLAIN ANALYZE`, GC logs, load numbers | **not** eligible — stays in `Manual Checks`, offer to prepare the measurement instead |

A `local` fix is `patch`-weight by construction: no contract change, no trunk bump, no tag, no merge
from this loop.

## Step 2 — the user selects (human gate)

Present the eligible proposals as a numbered menu, **Critical first, at most 10 at a time**
(`proposal-template.md` has the format). Then stop and wait.

- Accept a selection by numbers (`2, 5, 7`), by severity (`все Critical`), or `все` / `ничего`.
- **MUST NOT** start fixing before an explicit selection arrives. Silence is not consent.
- **MUST NOT** fix, refactor or reformat anything outside the selected finding — no drive-by cleanups.
- If the user rejects a proposal, record the rejection in the fix log and move on; do not re-argue it.
- Fix the selected findings **in the order the user gave**, one full pass each — each pass ends with
  its own branch and commit.
- Before starting, check whether two selected findings touch the same file. They do → say so now and
  offer the choice (merge the first, rebase the second onto the fresh trunk — or fix only one), because
  independent branches will conflict at merge. **MUST NOT** bundle them into one branch instead.

## Step 3 — route to the domain skill (deterministic)

The finding's rule prefix is the routing key — no judgement. Load the row's sources **before**
touching code:

| Rule prefix | Load |
|---|---|
| `JAVA-` · `JAVA-COL-` · `JAVA-STR-` | the finding's own `rules/java/*.md` + `code-style` |
| `SPR-` | `rules/spring/transactions.md` + `db-io` (transaction boundary, isolation) + `code-style` |
| `HIB-` · `JOOQ-` | the finding's own rule file + `db-io` |
| `SQL-` · `PG-` | the finding's own rule file + `db-io`; **+ `db-schema`** if the fix adds an index or a migration |
| `LB-` | `rules/liquibase/general.md` + `db-schema` |
| `KAFKA-` | the finding's own `rules/kafka/*.md` + `queue-io` |
| `ARCH-` | `rules/architecture/microservices.md` + `architecture`; **+ `http-io`** if the hop being changed is an outbound HTTP call |

Rule files live in the review skill: `skills/lib/java-performance-review-skill/rules/…`.

Orthogonal add-ons, by what the fix *touches* (not by prefix):

| The fix touches | Also load |
|---|---|
| logs, metrics, traces, health checks | `observability` |
| auth, secrets, PII on the changed path | `security` |
| the branch/commit mechanics of every pass | `git-conventions` (with the deviation in Step 5) |

**What these skills give you, and what they don't.** `db-io`, `queue-io`, `http-io`, `db-schema` and
`architecture` are rationaldev **design** skills, written around the slice pipeline and Go tooling.
Take the **discipline** from them — transaction boundaries, delivery semantics and idempotency,
load/payload budgets, forward-only migrations, module boundaries — and take the **Java and framework
specifics from the finding's own rule file**. Do not import their Go tooling choices into a Java
repository. If the project ships its own domain skill for the area (a `java-implementation` or the
team's Spring conventions), that skill wins over this fallback.

The library has **no Java/Spring/Hibernate implementer skill** yet — the gap is filed in
[`SKILLS-BACKLOG.md`](../../../SKILLS-BACKLOG.md). Until it exists, the rule file is the domain
authority for the fix itself.

## Step 4 — apply and verify

- **One finding, one change.** Touch only what the proposal named. If applying it reveals a second
  problem, file it as a new finding — do not fix it in this pass.
- **Behaviour preserved.** A perf fix that changes observable behaviour has been misclassified —
  go back to Step 1 and reclassify it as `contract`.
- **Verify before committing.** Run the project's build and the tests that cover the touched code.
  Report what you ran and what it said.
- **No test covers it?** Say so explicitly, and either add a characterization test that pins current
  behaviour, or record `Verified by: none — риск` in the proposal card. **MUST NOT** claim a fix is
  verified when nothing ran.
- **Measurable claims stay honest.** `Expected effect` is an expectation, not a measurement. Only
  call a gain measured when a query plan, benchmark or metric in this pass showed it.

## Step 5 — one fix = one branch `feature/AI_fix_<RULE-ID>` = one commit

Fixes are never stacked on a shared branch and never chained one off another.

```bash
git switch trunk                       # ALWAYS start from the trunk, never from the previous fix branch
git pull --ff-only                     # if the trunk has an upstream
git switch -c feature/AI_fix_PG-014    # feature/AI_fix_<RULE-ID> — the finding's ID, verbatim
#   … apply the fix (Step 4), verify …
git add <the files this fix touched>   # by path — never `git add -A`
git commit                             # AI_fix_<RULE-ID>: <текст>
git switch trunk                       # back to the trunk before the next selected finding
```

- **Branch name: `feature/AI_fix_<RULE-ID>`** — `feature/AI_fix_PG-014`, `feature/AI_fix_JAVA-COL-003`.
  The `<RULE-ID>` is the finding's ID **exactly as the report spells it**, case included. The rule ID
  is the fix's name: it ties branch → commit → report entry → fix log without a separate counter, and
  it survives a re-review, which an ordinal number would not.
- Branch already exists → **STOP and ask.** Do not append a suffix and do not reuse it: a second
  branch for the same ID means the finding was fixed once already, or two reviews are colliding.
- **MUST NOT** commit straight to the trunk, and **MUST NOT** cut a fix branch off another fix
  branch (`git-conventions`): a chained branch drags the earlier fix into this one's PR, so the two
  can no longer be reviewed, merged or reverted independently — which is the whole point of one
  branch per fix.
- **MUST NOT** leave the working tree on a fix branch when a pass ends. The next pass starts from
  the trunk.

**Commit subject:** `AI_fix_<RULE-ID>: <текст>`

- `<текст>` — Russian, lowercase, no trailing period, whole subject ≤ 72 characters.
- Body: `Finding` · `Evidence` · `Fix` · `Verification` · `Expected effect`, then the AI co-author
  trailer. Template in `proposal-template.md`.
- **One commit = one finding**, and only the files that finding's fix touched. `git add -A` is
  forbidden here — stage by path.

> **Deviation from `git-conventions`, on purpose.** That skill mandates `DOS-XXX (type): текст`,
> ≤ 50 characters. The `AI_fix_<RULE-ID>` prefix replaces the key+type here so that machine-made perf
> fixes are greppable as a class (`git log --grep '^AI_fix_'`, `git branch --list 'feature/AI_fix_*'`).
> Everything else from `git-conventions` holds: one task = one branch = one PR, branch cut from the
> trunk and short-lived, Russian text, one logical change per commit.
>
> If the target repository installs the `commit-msg` hook from `git-conventions` (or any hook that
> rejects this subject), **STOP and ask the user** which format wins. **MUST NOT** pass
> `--no-verify`, and MUST NOT silently drop the `AI_fix_` prefix.

After the commit, write the traceability back:

- in `report.md`, mark the finding `Fixed: <short-sha> (feature/AI_fix_<RULE-ID>)`;
- append a row to `docs/perf-review/<YYYY-MM-DD>/fix-log.md` (format in `proposal-template.md`) —
  including rejected and escalated findings;
- if a harness run is open, append one line to `.agent/decisions.log`.

Pushing a fix branch and opening its PR is offered, never assumed — ask before the first push.
Merging is a human decision (Gate #2) and is **not** part of this loop: this skill never merges,
never tags, never bumps the trunk. Branches are left for the user, each reviewable and revertable
on its own.

## STOP rules

- **No selection → no code change.** Not even a "trivially safe" one.
- **`contract` class → STOP.** Escalate to the SemVer vertical; a perf fix is not a licence to break
  a frozen contract.
- **Evidence stale → STOP** for that finding, re-review it instead of guessing.
- **Build or tests red before you started → STOP.** Fixing on a red baseline hides what you did.
- **Never `--no-verify`, never `git add -A`, never one commit or one branch for two findings.**
- **Never cut a fix branch off another fix branch**, and never commit to the trunk.
- **Never report a fix as verified without having run something**, and never inflate the effect.

## Self-check checklist

- [ ] Every finding in the report got a proposal card, or an explicit `stale` note
- [ ] Each proposal is classed `local` / `contract` / `manual`; non-`local` ones were routed out, not fixed
- [ ] Menu presented, Critical first, ≤ 10 at a time; work started only after an explicit selection
- [ ] Nothing outside the selected findings was touched
- [ ] Domain sources loaded per the router before code changed
- [ ] Build + covering tests run for each fix; result reported truthfully
- [ ] One branch `feature/AI_fix_<RULE-ID>` per fix, each cut fresh from the trunk
- [ ] Exactly one `AI_fix_<RULE-ID>` commit on it, staged by path; working tree back on the trunk after each pass
- [ ] Findings sharing a file were flagged as a merge conflict at Step 2, not bundled
- [ ] `report.md` marked `Fixed: <sha> (<branch>)`, `fix-log.md` appended (rejections and escalations included)
- [ ] Nothing pushed without asking, nothing merged, tagged or bumped by this skill

## Relation to `java-performance-review-skill`

`java-performance-review-skill` finds and reports; it is read-only and hands the report over by its
own mandatory handoff step. This skill is the other half: it is the only place where a performance
finding turns into a code change, and it does that strictly under the user's selection.
