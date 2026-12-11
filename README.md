# Subscription Data Cleaning in BigQuery (6C Framework)

A hands-on SQL project that takes a messy, real-world style subscription dataset and cleans it into an analysis-ready table using BigQuery, applying the **6C data cleaning framework**.

## Why this project

Messy data is a common SQL interview scenario. If you count raw data as-is, basic business questions give wrong answers:

- How many active users do we have?
- What is the revenue generated each month?

This project shows how to profile first, then clean systematically.

## Tech stack

- Google BigQuery (fully managed, serverless data warehouse on GCP)
- Standard SQL

## Dataset

Table: `subs.subscriptions_raw` (162 rows)

| Column | Description |
|---|---|
| subscription_id | Unique ID per subscription |
| customer_id | Customer identifier |
| customer_email | Customer email |
| country | Customer country |
| plan | Subscription plan |
| monthly_price | Monthly price |
| status | Active / cancelled etc. |
| start_date | Stored as STRING, mixed formats |
| end_date | Stored as DATE |
| payment_method | Payment method |
| updated_at | Last update timestamp |
| internal_notes | Internal notes (dropped in final table) |

## Step 0: Profile before cleaning

Never write cleaning code before you know what is broken. Check for nulls, case mismatches, date format mismatches, inconsistent decimals, and null dates.

```sql
SELECT DISTINCT status, COUNT(*) AS total_counts
FROM subs.subscriptions_raw
GROUP BY status
```

**Finding:** "active" was written three ways (`ACTIVE`, `active`, `Active`). Each produces a separate count, which is wrong. They must be treated as one value.

## The 6C framework

| C | Question it answers |
|---|---|
| Completeness | Are all necessary values present? |
| Consistency | Is the same thing always written the same way? |
| Correctness | Are the values possible? |
| Conformity | Does the data follow the business rule? |
| Coherence | Do related columns make sense together? |
| Contextual Relevance | Does this row belong in the analysis? |

---

### 1. Completeness

**Issue:** Missing values across columns.

```sql
SELECT
  COUNT(*) AS total_rows,
  COUNTIF(customer_email IS NULL) AS missing_emails,
  COUNTIF(start_date IS NULL) AS missing_start_date,
  COUNTIF(end_date IS NULL) AS missing_end_date,
  COUNTIF(payment_method IS NULL) AS missing_payment_method
FROM subs.subscriptions_raw
```

**Result:** Of 162 rows: 5 missing emails, 3 missing start dates, 114 missing end dates, 9 missing payment methods.

- Missing end date is treated as "subscription still active".
- Missing emails are a decision point (keep or remove).

**Hidden nulls:** Checking the distinct values of `payment_method` showed nulls disguised as the strings `'NULL'` and `'N/A'`, so the count of 9 was wrong.

```sql
SELECT
  payment_method,
  COUNT(*) AS total_rows
FROM subs.subscriptions_raw
GROUP BY 1
ORDER BY COUNT(*) DESC
```

**Fix:** Standardise all null variants to `Unknown`.

```sql
SELECT
  CASE
    WHEN payment_method IS NULL OR payment_method IN ('NULL', 'N/A') THEN 'Unknown'
    ELSE payment_method
  END AS payment_method_clean,
  COUNT(*) AS total_rows
FROM subs.subscriptions_raw
GROUP BY 1
ORDER BY total_rows DESC
```

**Result:** The true missing payment method count is **18**, not 9.

**Concepts:** `COUNTIF`, `CASE WHEN`, `GROUP BY`, `ORDER BY`

---

### 2. Consistency

**Issue:** The same value written in multiple ways: case differences, trailing spaces, spelling variants (`canceled` vs `cancelled`), country aliases (`UK`, `U.K.`, `United Kingdom`), and mixed date formats. `start_date` is a STRING while `end_date` is a DATE.

```sql
SELECT
  plan,
  COUNT(*) AS total_rows
FROM subs.subscriptions_raw
GROUP BY 1
ORDER BY total_rows DESC
```

The same check was repeated for `status`, `country`, and dates.

**Fix:**

```sql
SELECT
  INITCAP(TRIM(plan)) AS plan,
  REPLACE(LOWER(TRIM(status)), 'canceled', 'cancelled') AS status,
  CASE
    WHEN UPPER(TRIM(country)) IN ('UK', 'U.K.', 'UNITED KINGDOM') THEN 'United Kingdom'
    WHEN UPPER(TRIM(country)) IN ('IRELAND', 'IE') THEN 'Ireland'
    WHEN UPPER(TRIM(country)) IN ('GERMANY', 'DE') THEN 'Germany'
    WHEN UPPER(TRIM(country)) IN ('ITALY', 'IT') THEN 'Italy'
    ELSE INITCAP(TRIM(country))
  END AS country,
  COALESCE(
    SAFE.PARSE_DATE('%Y-%m-%d', start_date),
    SAFE.PARSE_DATE('%Y/%m/%d', start_date),
    SAFE.PARSE_DATE('%d/%m/%Y', start_date)
  ) AS start_date
FROM subs.subscriptions_raw
```

`SAFE.PARSE_DATE` converts a STRING to a DATE and returns `NULL` instead of failing the query when a value cannot be parsed. `COALESCE` then tries each format in order.

**Concepts:** `TRIM`, `LOWER`, `UPPER`, `INITCAP`, `REPLACE`, `CASE WHEN`, `SAFE.PARSE_DATE`, `COALESCE`

---

### 3. Correctness

**Issue:** Impossible values. `monthly_price` contained negative numbers, and some values were inflated (stored in cents instead of the main currency unit).

```sql
SELECT
  monthly_price,
  COUNT(*) AS total_rows
FROM subs.subscriptions_raw
GROUP BY 1
ORDER BY total_rows DESC
```

**Fix:**

```sql
SELECT
  monthly_price,
  CASE
    WHEN monthly_price < 0 THEN ABS(monthly_price)
    WHEN monthly_price > 100 THEN monthly_price / 100
    ELSE monthly_price
  END AS monthly_price_clean
FROM subs.subscriptions_raw
WHERE monthly_price < 0 OR monthly_price > 100
```

**Concepts:** `ABS`, `CASE WHEN`, filtering with `WHERE`

---

### 4. Conformity

**Business rule:** One row per subscription. Duplicate rows must be removed.

**Detect duplicates:**

```sql
SELECT
  subscription_id,
  COUNT(*) AS total_rows
FROM subs.subscriptions_raw
GROUP BY 1
HAVING COUNT(*) > 1
```

**Fix:** Keep only the most recent record per `subscription_id`.

```sql
WITH ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY subscription_id
      ORDER BY updated_at DESC
    ) AS row_num
  FROM subs.subscriptions_raw
)
SELECT * EXCEPT (row_num)
FROM ranked
WHERE row_num = 1
```

**Concepts:** CTEs, window functions (`ROW_NUMBER`, `PARTITION BY`), `HAVING`, `SELECT * EXCEPT`

---

### 5. Coherence

**Issue:** Each column can look fine on its own and still contradict its neighbour. Examples: an active subscription with an end date, a cancelled subscription without one, a paid plan with a zero price.

```sql
SELECT
  plan, monthly_price, status, end_date,
  CASE
    WHEN LOWER(status) LIKE '%active%' AND end_date IS NOT NULL THEN 'status active with an end date'
    WHEN LOWER(status) LIKE '%cancel%' AND end_date IS NULL THEN 'status cancelled without an end date'
    WHEN LOWER(plan) NOT LIKE '%free%' AND monthly_price = 0 THEN 'paid plan with 0 price'
    ELSE 'ok'
  END AS quality_flag
FROM subs.subscriptions_raw
```

Rows are flagged rather than deleted, so they can be reviewed.

**Concepts:** `CASE WHEN` for rule-based flags, `LIKE`, `IS NOT NULL`

---

### 6. Contextual Relevance

**Question:** Does this row belong in the analysis? Clean data can still be wrong for the question. For revenue from real customers, test accounts must be excluded.

```sql
SELECT *
FROM subs.subscriptions_raw
WHERE COALESCE(customer_email, ' ') NOT LIKE 'test%'
```

**Concepts:** `COALESCE` for null-safe filtering, `NOT LIKE`

---

## Final cleaning pipeline

All six steps are chained as CTEs into a single reusable table.

```sql
CREATE OR REPLACE TABLE subs.subscription_clean
AS
WITH
  completeness AS (
    SELECT
      * EXCEPT (payment_method),
      CASE
        WHEN payment_method IS NULL OR payment_method IN ('NULL', 'N/A')
          THEN 'unknown'
        ELSE payment_method
      END AS payment_method
    FROM subs.subscriptions_raw
  ),
  consistency AS (
    SELECT
      subscription_id,
      customer_id,
      LOWER(TRIM(customer_email)) AS customer_email,
      CASE
        WHEN UPPER(TRIM(country)) IN ('UK', 'U.K.', 'UNITED KINGDOM') THEN 'United Kingdom'
        WHEN UPPER(TRIM(country)) IN ('IE', 'IRELAND') THEN 'Ireland'
        WHEN UPPER(TRIM(country)) IN ('DE', 'GERMANY') THEN 'Germany'
        WHEN UPPER(TRIM(country)) IN ('IT', 'ITALY') THEN 'Italy'
        ELSE INITCAP(TRIM(country))
      END AS country,
      INITCAP(TRIM(plan)) AS plan,
      monthly_price,
      REPLACE(LOWER(TRIM(status)), 'canceled', 'cancelled') AS status,
      COALESCE(
        SAFE.PARSE_DATE('%Y-%m-%d', start_date),
        SAFE.PARSE_DATE('%Y/%m/%d', start_date),
        SAFE.PARSE_DATE('%d/%m/%Y', start_date)
      ) AS start_date,
      end_date,
      payment_method,
      updated_at,
      internal_notes
    FROM completeness
  ),
  correctness AS (
    SELECT
      * EXCEPT (customer_email, monthly_price, start_date),
      CASE
        WHEN customer_email LIKE '%@%' THEN customer_email
      END AS customer_email,
      CASE
        WHEN monthly_price < 0 THEN ABS(monthly_price)
        WHEN monthly_price > 100 THEN monthly_price / 100
        ELSE monthly_price
      END AS monthly_price,
      CASE WHEN start_date <= CURRENT_DATE() THEN start_date END AS start_date
    FROM consistency
  ),
  ranked AS (
    SELECT
      *,
      ROW_NUMBER() OVER (
        PARTITION BY subscription_id
        ORDER BY updated_at DESC
      ) AS row_num
    FROM correctness
  ),
  conformity AS (
    SELECT * EXCEPT (row_num)
    FROM ranked
    WHERE row_num = 1
  ),
  coherence AS (
    SELECT
      *,
      CASE
        WHEN end_date < start_date THEN 'ended before it started'
        WHEN status = 'active' AND end_date IS NOT NULL THEN 'active with an end date'
        WHEN status = 'cancelled' AND end_date IS NULL THEN 'cancelled without an end date'
        WHEN plan != 'Free' AND monthly_price = 0 THEN 'paid plan at zero price'
        ELSE 'ok'
      END AS quality_flag
    FROM conformity
  )

-- contextual relevance
SELECT * EXCEPT (internal_notes)
FROM coherence
WHERE COALESCE(customer_email, '') NOT LIKE 'test%';
```

Additions in the final pipeline beyond the individual steps:

- Emails are lower-cased and trimmed, and invalid emails (no `@`) become `NULL`.
- Future start dates are treated as invalid and set to `NULL`.
- `internal_notes` is dropped from the output.
- A new `ended before it started` coherence check is added.

## Answering the business questions

Once the clean table exists, the original questions become straightforward.

Active users:

```sql
SELECT COUNT(DISTINCT customer_id) AS active_users
FROM subs.subscription_clean
WHERE status = 'active';
```

Monthly revenue:

```sql
SELECT
  DATE_TRUNC(start_date, MONTH) AS month,
  SUM(monthly_price) AS revenue
FROM subs.subscription_clean
WHERE status = 'active'
GROUP BY 1
ORDER BY 1;
```

## SQL concepts covered

- Data profiling with `GROUP BY`, `HAVING`, `COUNTIF`
- Conditional logic with `CASE WHEN`
- Null handling with `COALESCE`, `IS NULL`
- String functions: `TRIM`, `LOWER`, `UPPER`, `INITCAP`, `REPLACE`, `LIKE`
- Safe type conversion with `SAFE.PARSE_DATE`
- Window functions: `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`
- CTEs for modular, readable pipelines
- `SELECT * EXCEPT` to drop or override columns
- `CREATE OR REPLACE TABLE` to persist the cleaned output

## Key takeaway

Profile first, clean second. Each C targets a different class of problem, and chaining them in a single pipeline makes the cleaning repeatable and easy to audit.

## Repo structure

```
.
├── README.md
├── queries/
│   ├── 00_profiling.sql
│   ├── 01_completeness.sql
│   ├── 02_consistency.sql
│   ├── 03_correctness.sql
│   ├── 04_conformity.sql
│   ├── 05_coherence.sql
│   ├── 06_contextual_relevance.sql
│   └── 07_final_pipeline.sql
└── data/
    └── subscriptions_raw.csv
```
