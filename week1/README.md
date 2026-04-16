# audit_orders.sql — Data Quality Audit

A SQL Server (T-SQL) script that audits a raw `orders` table for data quality issues
and applies a CTE-based cleaning layer before downstream use.

Built as part of a Data Engineering upskilling project — Week 1, Saturday project.

---

## What it does

Runs in three stages against a raw `orders` table:

1. **Audit report** — a single query that checks for six common data quality issues
   and returns one summary row per check (violation count, total rows, percentage)
2. **Cleaning CTE layer** — a chained CTE that deduplicates, normalises, flags bad
   values, and nulls out impossible dates — without silently dropping any rows
3. **Post-clean quality check** — verifies the cleaned output looks as expected
   (row count, flagged amounts, stale dates, completed orders missing a ship date)

---

## Checks performed

| Check | Rule |
|---|---|
| Null `customer_id` | Orders with no customer cannot be attributed downstream |
| Duplicate `order_id` | Primary key must be unique — duplicate = pipeline ran twice |
| Amount out of range | `amount <= 0` or `amount > 50000` flagged as invalid/suspicious |
| Invalid `status` value | Must be one of: `complete`, `pending`, `failed`, `shipped` |
| `shipped_date` before `order_date` | Physically impossible — indicates upstream bug |
| `order_date` before 2024 | Stale records flagged for review |

---

## Cleaning decisions

| Issue | Fix applied | Reason |
|---|---|---|
| Duplicate `order_id` | Keep one row via `ROW_NUMBER()` | Idempotent dedup — safe to re-run |
| Null `customer_id` | Exclude from clean layer | Cannot be used downstream |
| Mixed-case `status` | `LOWER(status)` normalisation | Prevents GROUP BY splits |
| Invalid/suspicious amounts | Flag column added — rows kept | Never silently drop data |
| `shipped_date < order_date` | Null out the bad date | Preserve order, remove bad field |
| Stale `order_date` | `stale_date_flag = 1` | Flag for review, not deleted |

---

## How to run

**Requirements:** SQL Server 2016+ or Azure SQL Database

```sql
-- Step 1: Run the audit report block (lines 10–40)
-- Review the output — check violation counts before proceeding

-- Step 2: Run the full script to get the cleaned result set
-- Or wrap the cleaned CTE in a CREATE TABLE / INSERT INTO as needed
```

**To load into a new table:**

```sql
SELECT *
INTO orders_clean
FROM cleaned;   -- replace 'cleaned' with the final CTE name
```

---

## Sample audit output

| check\_name | violations | total\_rows | pct |
|---|---|---|---|
| null customer\_id | 1 | 11 | 9.1 |
| duplicate order\_id | 1 | 11 | 9.1 |
| amount out of range | 3 | 11 | 27.3 |
| invalid status | 1 | 11 | 9.1 |
| shipped before ordered | 1 | 11 | 9.1 |
| order\_date before 2024 | 1 | 11 | 9.1 |

---

## File structure

```
de-learning/
└── week1/
    └── audit_orders.sql    ← this script
```

---

## Key patterns used

- `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` — violation counting without pulling rows
- `COUNT(*) - COUNT(DISTINCT col)` — duplicate detection
- `UNION ALL` — stacking multiple checks into one report query
- `ROW_NUMBER() OVER (PARTITION BY order_id ...)` — idempotent deduplication
- Chained CTEs — separating dedup, cleaning, and output into readable layers

---

## What I learned

This script is the Week 1 Saturday project from a Data Engineering upskilling plan.
It covers the four core data quality check patterns a DE uses daily:
null rates, duplicate PKs, out-of-range values, and date logic errors —
and shows how to layer a cleaning CTE on top without losing traceability of issues.

---

## Next steps

- Load a real CSV (e.g. NYC taxi data) into DuckDB and run the same audit patterns
- Extend the cleaning CTE to write output to a Parquet file (Week 2)
- Wrap these checks inside a dbt test once orchestration is introduced (Phase 2)
