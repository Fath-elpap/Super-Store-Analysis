# Super Store Analysis

An end-to-end analytics project on a US retail orders dataset: ETL in Power Query, a star-schema model, and a single dark-theme dashboard that answers where sales come from, what comes back, and how orders ship.

![Super Store dashboard](images/super-store-dashboard.jpg)

## Key numbers

| Metric | Value |
| --- | --- |
| Orders | 5,003 |
| Customers | 793 |
| Quantity sold | 37.8K |
| Returns | 295 |
| Total profit | 286.7K |

## What the analysis found

1. **This is a repeat-purchase business.** 5,003 orders from 793 customers is about six orders per customer, so the value sits in the existing base rather than in one-off acquisition.
2. **Returns are countable and concentrated.** 295 returns recorded against 5,003 orders, and the five most-returned products sit at a similar count. Returns are a pattern across the catalogue, not one bad product to pull.
3. **Standard Class carries the operation.** Standard Class is 63% of shipments, Second Class 20% and First Class 17%. Speed is a premium feature for a minority of orders, not the default.
4. **Sales concentrate geographically.** Texas is the heaviest state on the map, with Washington, California, New York and Pennsylvania rounding out the top five. Fulfilment and inventory decisions follow that footprint.

## Data

US retail orders with order lines, products, categories, customers, ship mode, returns and state geography.

## How it was built

- **Power Query** — imported the orders and returns, cleaned product and geography fields, and built the ship-mode and category lookups.
- **Data model** — star schema with order lines as the fact table and date, product, customer and geography dimensions, plus a returns table so returns can be compared against orders.
- **DAX** — total sales, total profit, quantity, order count, customer count, returns and return rate.
- **Report design** — a dark-theme single page: KPI strip, ship-mode and category mix, a filled map by state, and the top returned products.

## What is in this repository

- `images/super-store-dashboard.jpg` — the dashboard.
- The Power BI file is not committed here.

## Tools

Power BI · Power Query · DAX · star schema · ETL
