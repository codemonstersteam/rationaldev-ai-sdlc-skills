# Formats — proposal card, selection menu, commit, fix log

Companion to [`SKILL.md`](./SKILL.md). Read at Step 1. All user-facing text follows the report's
language (default Russian); field names stay as written here so they can be matched mechanically.

---

## 1. Proposal card (Step 1 — one per finding)

```markdown
### PG-014 · Critical · `local`

- **Where:** `src/main/java/com/acme/order/OrderRepository.java:88` → `select * from orders where customer_id = ?`
- **Fix:** добавить индекс `idx_orders_customer_id` миграцией Liquibase (`CREATE INDEX CONCURRENTLY`),
  запрос не менять.
- **Blast radius:** 1 файл миграции; таблица `orders` (~12 млн строк), онлайн-создание индекса.
- **Expected effect:** High — seq scan → index scan на самом горячем запросе заказа.
- **Risk:** создание индекса под нагрузкой; `CONCURRENTLY` не идёт в транзакции — отдельный changeset.
- **Verified by:** `EXPLAIN` до/после на стейдж-дампе + существующий `OrderRepositoryIT`.
```

Rules for the card:

- `Class` is one of `local` · `contract` · `manual` (`SKILL.md`, Step 1). Only `local` reaches the menu.
- `Where` MUST point at the finding's own `Evidence`. Evidence no longer matches the code →
  write `**Stale:** evidence не совпадает с кодом` instead of a fix, and do not propose it.
- `Fix` describes the change, not the ideal architecture. One to three sentences.
- `Risk` is never empty. "Нет" is a claim — justify it in half a line.

---

## 2. Selection menu (Step 2 — then stop and wait)

Critical first, at most 10 entries per menu, one line each:

```markdown
Готов чинить. Выбери, что делать (номера через запятую, `все Critical`, `все` или `ничего`):

 1. [Critical] PG-014    — индекс по `orders.customer_id`               (1 файл, эффект High)
 2. [Critical] HIB-007   — N+1 при выгрузке позиций заказа              (2 файла, эффект Very High)
 3. [High]     SPR-021   — транзакция держится на время HTTP-вызова     (1 файл, эффект High)
 4. [High]     KAFKA-011 — синхронный `send().get()` в обработчике      (1 файл, эффект Medium)

Каждый выбранный фикс уедет в свою ветку feature/AI_fix_<ID>.
Вне этого списка — 3 находки класса `contract` (нужен обычный SemVer-поток, Gate #1/#2)
и 5 из `Manual Checks` (нужны замеры). Показать?
```

Never widen the menu past 10; offer «показать ещё» instead. Never pre-select. Never start on the
strength of «сделай что считаешь нужным» alone — ask which numbers that means.

---

## 3. Branch and commit (Step 5)

```
branch: feature/AI_fix_PG-014

AI_fix_PG-014: индекс по orders.customer_id

Finding: PG-014 (Critical, Confidence High) — seq scan на самом горячем запросе заказа.
Evidence: OrderRepository.java:88, docs/perf-review/2026-08-24/report.md
Fix: миграция Liquibase 042 — CREATE INDEX CONCURRENTLY idx_orders_customer_id.
Verification: mvn -pl order verify — зелено; EXPLAIN на стейдж-дампе: seq scan → index scan.
Expected effect: High.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
```

- Branch: `feature/AI_fix_<RULE-ID>`, cut fresh from the trunk for this finding alone; back to the
  trunk after the commit.
- Subject: `AI_fix_<RULE-ID>: <текст>` — Russian, lowercase, no trailing period, ≤ 72 characters total.
- `Verification` states what actually ran. Nothing ran → write `Verification: не проверено — <причина>`
  and say the same thing to the user. Never dress an unverified fix as verified.
- Stage by path (`git add <files>`), never `git add -A`.

---

## 4. Fix log — `docs/perf-review/<YYYY-MM-DD>/fix-log.md`

Append one row per finding the loop touched, whatever the outcome:

```markdown
| Finding | Severity | Outcome | Branch | Commit | Note |
|---|---|---|---|---|---|
| PG-014 | Critical | fixed | `feature/AI_fix_PG-014` | `a1b2c3d` | EXPLAIN: seq scan → index scan |
| HIB-007 | Critical | fixed | `feature/AI_fix_HIB-007` | `e4f5g6h` | join fetch; OrderServiceIT зелёный |
| SPR-021 | High | rejected | — | — | пользователь: чиним в следующем спринте |
| ARCH-004 | High | escalated | — | — | class=contract → minor-вертикаль, Gate #1 |
| PG-029 | Medium | manual | — | — | нужен pg_stat_statements с прода |
| JOOQ-018 | Low | stale | — | — | код переписан после ревью, нужен новый прогон |
```

`Outcome` is one of `fixed` · `rejected` · `escalated` · `manual` · `stale`. One `fixed` row = one
branch = one commit; a row with two commits, or two findings on one branch, means Step 5 was
violated. The log is the honest record of the pass — a rejected or escalated finding is as much a
result as a fixed one.
