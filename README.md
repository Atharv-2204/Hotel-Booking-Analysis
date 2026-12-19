# Hotel Booking Demand: SQL Analysis

A PostgreSQL analysis of 119,390 hotel bookings from a city hotel and a resort hotel, covering July 2015 to August 2017. It looks at cancellations, revenue by month, guest origin and booking behavior, and ends with a RevPAR-style measure by hotel and month. Everything is written in SQL and run in pgAdmin 4.

## Contents

- [Questions](#questions)
- [Dataset](#dataset)
- [Repository structure](#repository-structure)
- [Findings](#findings)
- [Query results](#query-results)
- [Sample query](#sample-query)
- [SQL skills](#sql-skills)
- [Notes and limitations](#notes-and-limitations)
- [How to run](#how-to-run)
- [What I learned](#what-i-learned)
- [Contact](#contact)

## Questions

- How often do guests cancel, and what goes with a higher cancellation rate?
- Which months and countries bring the most bookings and revenue?
- How do lead time, deposit type and guest history relate to cancellation?
- What does a RevPAR-style measure look like by hotel and month?

## Dataset

The source is the Kaggle [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) dataset.

| Detail | Value |
|---|---|
| Rows | 119,390 bookings |
| Columns | 32 |
| Arrival dates | July 2015 to August 2017 |
| Hotels | City Hotel (79,330 bookings), Resort Hotel (40,060 bookings) |
| Tools | PostgreSQL, pgAdmin 4 |

Revenue in the queries is `adr * (stays_in_weekend_nights + stays_in_week_nights)` for bookings that were not canceled.

## Repository structure

```
Hotel-Booking-SQL-Analysis/
├── queries/
│   ├── 01_exploration.sql        # SELECT, GROUP BY, WHERE
│   ├── 02_intermediate.sql       # CASE WHEN, CTEs, subqueries
│   ├── 03_window_functions.sql   # LAG, RANK, SUM OVER
│   └── 04_advanced.sql           # room changes, repeat guests, RevPAR measure
├── results/
│   ├── q1_summary.png
│   ├── q7_deposit_insight.png
│   └── q13_revpar.png
└── README.md
```

## Findings

1. City Hotel cancels 41.7% of its bookings (33,102 of 79,330) and Resort Hotel 27.8% (11,122 of 40,060). The overall rate is 37.0%. The data has no trip purpose, so it cannot say why the two hotels differ.
2. Bookings with a Non Refund deposit cancel 99.4% of the time (14,494 of 14,587), against 28.4% for No Deposit and 22.2% for Refundable. The dataset does not explain this result, and I did not test an explanation.
3. Cancellation rises with lead time. It is 18.6% for bookings made 0 to 30 days ahead, 37.7% for 31 to 90 days, 44.7% for 91 to 180 days and 57.0% beyond 180 days. Bookings made within a week of arrival cancel at 9.6%.
4. Repeat guests make 3,810 bookings, 3.2% of the total. They cancel at 14.5% against 37.8% for new guests, and they pay a lower average daily rate, 64.45 against 103.06.
5. August is the highest-revenue month in 2015, 2016 and 2017, at 1.14M, 1.81M and 1.97M. January is the lowest in 2016 (0.26M) and 2017 (0.51M). The 2015 data starts in July.
6. Portugal is the largest source market at 40.7% of bookings, followed by the UK at 10.2% and France at 8.7%.
7. The RevPAR-style measure runs from 24.2 to 124.0 across hotel and month. Both hotels peak in August 2017, City Hotel at 88.1 and Resort Hotel at 124.0.

## Query results

### Hotel summary (Q1)

![Hotel summary](results/q1_summary.png)

### Deposit type and cancellation (Q7)

![Deposit type and cancellation](results/q7_deposit_insight.png)

### RevPAR-style measure (Q13)

![RevPAR by hotel and month](results/q13_revpar.png)

## Sample query

Month-over-month revenue growth. Month names are text and sort alphabetically, so `TO_DATE(arrival_date_month, 'Month')` turns them into dates that `LAG()` can order correctly.

```sql
WITH monthly_rev AS (
  SELECT
    arrival_date_year AS year,
    arrival_date_month AS month,
    TO_DATE(arrival_date_month, 'Month') AS month_num,
    ROUND(SUM(adr * (stays_in_weekend_nights + stays_in_week_nights)), 2) AS revenue
  FROM hotel_bookings
  WHERE is_canceled = 0
  GROUP BY arrival_date_year, arrival_date_month
)
SELECT
  year, month, revenue,
  LAG(revenue) OVER (ORDER BY year, month_num) AS prev_month_rev,
  ROUND(
    (revenue - LAG(revenue) OVER (ORDER BY year, month_num)) * 100.0
    / LAG(revenue) OVER (ORDER BY year, month_num), 1
  ) AS mom_growth_pct
FROM monthly_rev
ORDER BY year, month_num;
```

All 13 queries are in the `queries/` folder.

## SQL skills

| Skill | Where it is used |
|---|---|
| Aggregate functions | `COUNT`, `SUM`, `AVG`, `ROUND` across all queries |
| Filtering | `WHERE` and `HAVING` with aggregate conditions |
| Conditional logic | `CASE WHEN` for lead-time buckets, guest type and room assignment |
| CTEs | `WITH` clauses for the multi-step queries |
| Window functions | `LAG() OVER`, `RANK() OVER`, `SUM() OVER` for trends and rankings |
| Date handling | `TO_DATE()` to sort text month names in calendar order |
| Data cleaning | Replacing missing values in `country` and `children` |

## Notes and limitations

- The dataset has no room inventory, so true RevPAR cannot be calculated. In Q13, occupancy is the share of bookings that were not canceled, which ranges from 32.8% to 86.5% by hotel and month. The measure is the average daily rate of non-canceled bookings multiplied by that share, so treat it as a proxy.
- The months are not equally covered. July and August have three years of data, September to December have two, and January to June have two. Findings that compare months do so within a year.
- The file marks 488 missing countries as `NULL` and 4 missing values in `children` as `NA`.
- The dataset does not record why guests cancel, who made the booking or the purpose of the trip, so the findings describe patterns and not causes.

## How to run

1. Install PostgreSQL and pgAdmin 4.
2. Create a database named `hotel_analysis`.
3. Run the `CREATE TABLE` statement in `01_exploration.sql`.
4. Download `hotel_bookings.csv` from the Kaggle link above and load it with pgAdmin's Import/Export Data tool.
5. Run the cleanup queries for missing values in `children` and `country`.
6. Run the files in `queries/` in order.

## What I learned

- Text month names sort alphabetically. `LAG()` returned the wrong previous month until I converted the names with `TO_DATE()`.
- PostgreSQL does not accept a `SELECT` alias in `HAVING`, so the aggregate has to be repeated.
- `PARTITION BY` restarts a window calculation at each group boundary. Without it, `LAG()` runs across the whole timeline.
- Canceled bookings still carry a daily rate, so they have to be filtered out before revenue is calculated.
- RevPAR needs room availability, which this dataset lacks. I used a proxy and stated the difference in the write-up.

## Contact

Atharv Dhole

- LinkedIn: https://www.linkedin.com/in/atharv-dhole/
- Email: atharvdhole22@gmail.com
