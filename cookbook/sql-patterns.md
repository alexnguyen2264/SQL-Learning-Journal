# SQL Patterns Cookbook (T-SQL)

Organized by **what you're trying to do**, not by which course taught it. This is the file you'll still open a year from now.

Each entry: when to use it, the pattern, a note on gotchas, and where you learned it.

---

## Filtering and sorting

### Example entry: filter to a date range

**Use when:** pulling one fiscal period from a transactions table.

```sql
SELECT cost_center, account, amount
FROM gl_actuals
WHERE posting_date >= '2027-01-01'
  AND posting_date <  '2027-02-01'   -- half-open range avoids time-of-day misses
ORDER BY cost_center, account;
```

**Gotcha:** `BETWEEN '2027-01-01' AND '2027-01-31'` drops rows stamped after midnight on the 31st if the column is `datetime`.
**Source:** Course 1, Module _

---

## Aggregating (GROUP BY, HAVING)

## Joining tables

## Built-in functions (string, date, math, conversion)

## Handling NULLs

## Subqueries and CTEs

## Window functions (running totals, rank, period-over-period)

## Views and schemas

## Inserting, updating, deleting

## Transactions and error handling

## Data cleaning in SQL
