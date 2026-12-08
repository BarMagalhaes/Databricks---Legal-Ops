# Legal Spend Analytics in Databricks

A portfolio project that uses Databricks Free Edition, Unity Catalog tables, an AI/BI Genie space, and a dashboard to analyze outside counsel spend for a legal operations team.

## Problem

Legal departments often pay many outside law firms across many matters. Legal operations teams need quick answers to questions like:

- How much are we spending, and on what kinds of matters?
- Which law firms generate the most disputed invoices?
- Which matters are going over budget?

This project shows how business users can answer those questions in plain English, without writing SQL.

## Data

The data is **fictional and synthetic**. No real firms, clients, or matters are included. It consists of three related tables:

| Table | Rows | Description |
|---|---|---|
| `law_firms` | 8 | Outside law firms with specialty, city, and hourly rate |
| `matters` | 60 | Legal matters with practice area, business department, risk level, status, dates, and budget |
| `invoices` | 234 | Invoices with hours, fees, expenses, total, and payment status |

Relationships:
- `matters.firm_id` → `law_firms.firm_id`
- `invoices.matter_id` → `matters.matter_id`
- `invoices.firm_id` → `law_firms.firm_id`

CSV files are in the `data/` folder.

## What I built

1. **Loaded the data** as managed Delta tables in Unity Catalog (`workspace.default`).
2. **Created a Genie space** over the three tables, with instructions that define business terms (for example, "legal spend" = sum of `invoices.total_usd`, and "over budget" = invoiced spend greater than `budget_usd`).
3. **Built a dashboard** with [list your charts, e.g. spend by practice area, monthly spend, disputed invoices by firm, matters over budget].

## Genie examples

Questions I asked in natural language:

- "What is total legal spend by practice area?"
- "Which law firm has the most disputed invoices?"
- "Which matters are over budget?"
- "Show total spend by month in 2025."

[Add screenshots here: `images/genie-spend-by-practice-area.png`, etc.]

## Dashboard

[Add a dashboard screenshot here: `images/dashboard.png`]

## Findings

[Fill in with what you actually saw in your data. Examples of the format:]

- [Practice area X had the highest spend, at $Y.]
- [Firm Z had the most disputed invoices (N of M).]
- [N matters exceeded their budget, mostly in practice area X.]

## What I learned

- How Unity Catalog organizes data as catalog, schema, and table.
- How Genie instructions affect answer quality, and how to check the SQL it generates.
- [Add one thing that went wrong and how you fixed it, such as separating three CSV files that were first merged into one table.]

## Tools

Databricks Free Edition, Unity Catalog, Delta tables, AI/BI Genie, Databricks dashboards, SQL.

## Repository structure

```
.
├── README.md
├── data/
│   ├── law_firms.csv
│   ├── matters.csv
│   └── invoices.csv
├── genie_instructions.md
└── images/
```
