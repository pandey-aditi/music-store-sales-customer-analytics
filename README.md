# Music Store Sales & Customer Analytics

A SQL-driven business analytics project using PostgreSQL to explore music-store
sales, customer purchasing behaviour, artist performance, genre preferences,
and geographic trends.

> **Source & ownership note:** This repository is a reworked presentation of the
> supplied public project. Original-source information is retained in
> `SOURCE_ATTRIBUTION.md`. Do not claim source work as entirely self-created;
> document any genuine additions in `CONTRIBUTIONS.md`.

## Project Objective

The analysis converts transactional music-store data into answers to practical
business questions, including:

- Which employees have the highest organisational levels?
- Which countries generate the most invoices?
- Which cities and customers contribute the most revenue?
- Which artists have the strongest presence in Rock music?
- Which tracks are longer than the average track length?
- Which artists generate the highest sales?
- What is the most purchased genre by country?
- Who is the highest-spending customer in each country?

## Technology Stack

| Area | Technology |
|---|---|
| Database | PostgreSQL |
| SQL Client | pgAdmin 4 |
| Querying | SQL |
| Analysis | Aggregation, joins, subqueries, CTEs |
| Advanced SQL | Window functions |

## SQL Skills Demonstrated

The analysis includes practical use of:

- `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`
- `GROUP BY` and aggregate functions such as `SUM`, `COUNT`, `AVG`
- Multi-table `JOIN`s
- Nested subqueries
- Common Table Expressions (CTEs)
- `ROW_NUMBER()` window functions
- Filtering and ranking
- Revenue and purchase calculations
- Country/customer/artist segmentation

## Analysis Workflow

```text
Source Dataset
      ↓
Database Tables
      ↓
Business Questions
      ↓
SQL Query Development
      ↓
Aggregations + Joins + CTEs
      ↓
Ranking / Segmentation
      ↓
Business Insights
```

## Repository Structure

```text
music-store-sales-analytics/
│
├── README.md
├── CONTRIBUTIONS.md
├── SOURCE_ATTRIBUTION.md
├── LICENSE_NOTE.md
├── .gitignore
│
├── sql/
│   └── music_store_analysis.sql
│
├── docs/
│   └── business_questions.pdf
│
└── data/
    └── README.md
```

## Query Groups

### 01 — Executive / Sales Overview

Questions cover:
- senior-most employee
- invoice volume by country
- highest invoice values
- highest-revenue city
- best customer by total spend

### 02 — Customer & Content Analysis

Questions cover:
- Rock-music listeners
- top Rock artists/bands
- tracks above average duration

### 03 — Advanced Business Analysis

Questions cover:
- customer spending by artist
- most popular genre by country
- highest-spending customer by country

## Example Business Logic

### Best Customer

Customer revenue is calculated by aggregating invoice totals by customer
and ranking customers from highest to lowest spend.

### Most Popular Genre by Country

Purchases are aggregated by country and genre, then ranked within each country
using a window function.

### Top Customer by Country

Customer spending is aggregated by country and customer and ranked using
`ROW_NUMBER()` to identify the highest-spending customer in each country.

## How to Run

1. Install PostgreSQL.
2. Open pgAdmin 4.
3. Create/connect to the music-store database.
4. Load the dataset and confirm the required tables exist.
5. Open `sql/music_store_analysis.sql`.
6. Execute queries individually or by analysis section.
7. Review the result sets and convert useful findings into business insights.

## Interview Preparation

Before putting this project on a CV, be able to explain:

1. Why each table is joined.
2. The difference between `WHERE` and `HAVING`.
3. Why `GROUP BY` is required for the aggregate queries.
4. When a subquery is useful.
5. Why a CTE improves readability.
6. How `ROW_NUMBER()` ranks records within each country.
7. How revenue is calculated from invoice/invoice-line data.
8. What business decision each query could support.
9. Limitations of the dataset and analysis.
10. Any changes you personally made to this project.

## Suggested CV Positioning

**Music Store Sales & Customer Analysis | PostgreSQL, SQL**

Focus the resume bullets on the SQL techniques and business questions actually
completed. Avoid claiming dashboarding, Python, machine learning, or other tools
unless they were genuinely used.

## Attribution

See `SOURCE_ATTRIBUTION.md` for the source project information and reuse note.
