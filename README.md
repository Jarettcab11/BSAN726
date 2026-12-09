# BSAN726

# BSAN 726: Enterprise Data Management (Fall 2026)

Code I wrote for this course at the University of Kansas.

## What's here

| Folder | Contents |
|--------|----------|
| `sql/` | Oracle SQL: a sales data warehouse (star schema) built from an operational purchase database, plus checks that compare the warehouse to its source |
| `cypher/` | Neo4j queries on an international trade network |
| `spark/` | PySpark code for exploring and cleaning public city 311 data and a Fortune Global 500 file |

## Highlights

- **Star schema:** one fact table (`FACT_SALES`) with three dimensions (customer, product, date), surrogate keys, and foreign keys.
- **Reconciliation:** row count, total amount, and missing-key checks to prove the load worked.
- **Graph queries:** counts, aggregations, and a two-relationship pattern, compared with the SQL equivalent.
- **Data wrangling in Spark:** inconsistent text values and numbers stored as text.

## Run order

1. `sql/01_dimensions.sql`
2. `sql/02_fact_table.sql`
3. `sql/03_reconciliation.sql`
