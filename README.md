# SQL Sales Analysis

Thirteen SQL Server scripts that explore about 60,000 sales records from a bicycle retailer, from first look to finished customer and product reports.

## What the data shows

The data covers 27,659 orders from 18,484 customers, between December 2010 and January 2014, with total sales of 29.4 million.

- **Bikes bring in almost all the money.** They are 25% of the items sold but 96.5% of sales. Accessories are 60% of the items and only 2.4% of sales.
- **Growth in 2013 came from many smaller orders.** Orders rose from 3,269 in 2012 to 21,287 in 2013, and sales rose from 5.8 to 16.3 million. The average order fell from about 1,790 to about 770.
- **Two countries lead.** The United States (31.2%) and Australia (30.9%) make up 62% of sales. Canada makes up 6.7%.

These figures were calculated from the CSV files in [`datasets/`](datasets). The data does not name a currency. 2010 and 2014 contain only a few weeks each, so they should not be compared with full years.

## What is inside

| Scripts | Question they answer |
| --- | --- |
| `01` to `04` | What is in the database, what period does it cover, and what are the main totals? |
| `05`, `06` | Which countries, categories, products and customers are biggest? |
| `07`, `08` | How do sales change over time, and what is the running total? |
| `09` | Is each product above its average, and better than last year? |
| `10` | How do customers and products split into groups? |
| `11` | What share of sales does each category bring? |
| `12`, `13` | Reusable customer and product reports |

**SQL used:** joins, CTEs, window functions such as `LAG` and `SUM() OVER`, `CASE`, date functions and views.

## How to run it

You need SQL Server and SQL Server Management Studio.

> **Warning:** `00_init_database.sql` deletes and recreates its database. Read the script before you run it.

1. In `scripts/00_init_database.sql`, change the three file paths to your copy of the `gold.*.csv` files in `datasets/`.
2. Run that script.
3. Run the other scripts in number order.

The data model comes from my [SQL data warehouse](https://github.com/saeedengai/sql-data-warehouse).

## Credit

Built during the Udemy course taught by Baraa Khatib Salkini. Course materials © their owners.

## License

[MIT](LICENSE)

Built by [Saeed Hosseinzadeh](https://github.com/saeedengai)
