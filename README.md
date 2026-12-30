# OLA Ride Booking Analytics | SQL + Power BI

An interactive five-page ride-booking analytics project examining booking outcomes, vehicle types, booking values, cancellation reasons and ratings for a July 2024 sample dataset.

## Project overview
- **Tools:** SQL (MySQL syntax), Power BI, DAX
- **Dataset:** 20,407 records, 20 columns; July 1–30, 2024
- **Pages:** Overall, Vehicle Type, Revenue, Cancellation, Ratings
- **Interactivity:** Sidebar page navigation and date slicers

## Verified findings
| Metric | Result |
|---|---:|
| Total bookings | 20,407 |
| Successful bookings | 12,652 (62.00%) |
| Canceled by driver | 3,654 (17.91%) |
| Canceled by customer | 2,081 (10.20%) |
| Driver not found | 2,020 (9.90%) |
| Unsuccessful bookings | 7,755 (38.00%) |
| Total booking value (all statuses) | 11,148,671 |
| Booking value on successful rides | 6,900,234 |

**Metric note:** Unsuccessful bookings include both cancellations and “Driver Not Found”; they should not all be labelled canceled. Booking value is not necessarily realized revenue; the dashboard's revenue page shows booking values.

## Dashboard pages
1. **Overall:** Booking count, status mix and daily ride volume.
2. **Vehicle Type:** Booking values, ride distance and vehicle categories.
3. **Revenue:** Booking value by payment method/date and customer comparison.
4. **Cancellation:** Unsuccessful booking rate, cancellations and reasons.
5. **Ratings:** Average driver and customer ratings by vehicle type.

## Repository files
- `OLA_Analytics_Report.pdf` — concise project summary and findings.
- `sql_ques_query.sql` — your original SQL queries (add your existing file).
- `OLA_SQL_Questions_and_Answers.pdf` — formatted SQL questions and answer queries.
- `Bookings.csv` — source data (add your existing file).
- `OLA_Dashboard.pbix` — Power BI report (add your existing file).
- `screenshots/` — five dashboard screenshots (add your existing files).

## How to explore
Open the `.pbix` file in Power BI Desktop. Use the left navigation to switch pages and the date controls to filter. The SQL queries use a MySQL table named `bookings` imported from `Bookings.csv`.

## Data and limitations
This is a **tutorial-based learning project**, not a production or official OLA dataset. The tutorial materials describe synthetic/sample data generation. Results are descriptive and should not be presented as real-world OLA performance. Some payment methods are blank for non-successful bookings; comparisons by payment method exclude those blanks unless stated.

## Learning source
Dashboard project inspired by the Top VarSity OLA Data Analyst tutorial: https://youtu.be/1uPUyT9LoHQ
