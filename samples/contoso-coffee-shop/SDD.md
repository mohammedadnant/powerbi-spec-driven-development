# Contoso Coffee Shop — example specification

**Status:** Illustrative draft, not a production-approved design. Apply the root [SDD](../../SDD.md), [instructions](../../INSTRUCTIONS.md) and [skill](../../SKILL.md).

## Business objective and scope
A fictional coffee-shop manager wants to understand revenue, orders and average order value by month, store and product. This local Import-mode exercise embeds synthetic transactions in Power Query; no server, gateway, credentials or external dataset is required. No production deployment or RLS is included.

## Run the example
1. Clone or download the repository; keep all project folders together.
2. Open `Contoso Coffee Shop.pbip` with a current Power BI Desktop version supporting PBIP, TMDL and enhanced PBIR.
3. Refresh the model, inspect both report pages and run the DAX queries below in DAX Query View.
4. Give the three root Markdown files and this example specification to any AI assistant. Ask it to propose an amendment and tests; approve the exercise scope before implementation.

## Model contract
| Table | Grain / key | Purpose |
|---|---|---|
| FactSales | One row per unique sale_id | Eight transactions; quantity and USD revenue |
| DimDate | One row per date, 2025-01-01 to 2025-03-31 | Month (YYYY-MM), quarter and year |
| DimProduct | One row per product_id | Three products; unit price in USD |
| DimStore | One row per store_id | Two fictional stores |
| Contoso Measures | Hidden placeholder column | Explicit DAX measures |

Three relationships connect dimensions to the fact on date, product and store keys. Revenue is quantity times unit price. For this fixture, a transaction is one order, not an order line within a multi-line order.

## Requirements and acceptance
| ID | Requirement | Expected unfiltered value / behavior | Test |
|---|---|---|---|
| REQ-001 | Total Revenue = SUM(FactSales[revenue]) | $72 | T01 |
| REQ-002 | Total Orders = COUNTROWS(FactSales) | 8 | T01 |
| REQ-003 | Avg Order Value = DIVIDE([Total Revenue], [Total Orders], 0) | $9 | T01 |
| REQ-004 | Revenue and orders by month | Jan $13 / 2; Feb $19 / 2; Mar $40 / 4 | T02 |
| REQ-005 | Revenue and orders by store | Downtown $39 / 4; Riverside $33 / 4 | T03 |
| REQ-006 | Revenue by product | Latte $24; Mocha $30; Tea $18 | T04 |
| REQ-007 | Overview and Products pages | KPI cards, monthly combo chart, store table and product chart; no broken bindings | T05 |
| REQ-008 | Referential integrity and row counts | 8 sales, 90 dates, 3 products, 2 stores; no orphan keys | T06 |

Empty-context revenue/orders follow native SUM/COUNTROWS blank semantics; average uses explicit zero alternate result. No fiscal/time intelligence or performance SLA is asserted.

## Test queries (run in Desktop DAX Query View)
```dax
EVALUATE ROW("Revenue", [Total Revenue], "Orders", [Total Orders], "AOV", [Avg Order Value])

EVALUATE SUMMARIZECOLUMNS(DimDate[Month], "Revenue", [Total Revenue], "Orders", [Total Orders])

EVALUATE SUMMARIZECOLUMNS(DimStore[store_name], "Revenue", [Total Revenue], "Orders", [Total Orders])

EVALUATE SUMMARIZECOLUMNS(DimProduct[product_name], "Revenue", [Total Revenue])

EVALUATE ROW("Sales", COUNTROWS(FactSales), "Dates", COUNTROWS(DimDate), "Products", COUNTROWS(DimProduct), "Stores", COUNTROWS(DimStore))

EVALUATE ROW(
    "OrphanDates", COALESCE(COUNTROWS(EXCEPT(DISTINCT(FactSales[date_key]), DISTINCT(DimDate[Date]))), 0),
    "OrphanProducts", COALESCE(COUNTROWS(EXCEPT(DISTINCT(FactSales[product_key]), DISTINCT(DimProduct[product_id]))), 0),
    "OrphanStores", COALESCE(COUNTROWS(EXCEPT(DISTINCT(FactSales[store_key]), DISTINCT(DimStore[store_id]))), 0)
)
```
Run queries individually; expect zero unmatched keys. Inspect T05 manually after refresh and test filters, titles, accessibility and layout.

| Gate | Status |
|---|---|
| Synthetic fixture arithmetic | PASS — calculated from authored rows |
| JSON parsing and file presence | PASS — static checks |
| Desktop open, refresh, DAX execution and rendered visual QA | NOT RUN — requires Power BI Desktop |
| Service deployment and RLS | N/A — local sample only |

## Practice change
Propose REQ-009 for Total Units = SUM(FactSales[quantity]), expected 18, and a new card on Overview. Add acceptance criteria, assess impact, obtain approval, implement a minimal change and run the new test and T01–T06 regression. This baseline does not yet implement the measure.

## Attribution
Adapted from the MIT-licensed [HenryLabs Consulting Contoso Coffee Shop structural PBIP sample](https://github.com/HenryLabsConsulting/powerbi-mcp-server/tree/be887ed97869888db1c46a4649d150c3582d7c56/sample), pinned to commit `be887ed97869888db1c46a4649d150c3582d7c56`. The original project supplies report/model structure; this adaptation replaces empty Power Query partitions with original synthetic rows, adds test expectations, omits service-specific item identities, and includes the upstream [LICENSE](LICENSE). It is not an official Microsoft Contoso dataset or a Microsoft-endorsed project.

Microsoft guidance: [Power BI Projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview), [PBIR](https://learn.microsoft.com/en-us/power-bi/developer/embedded/projects-enhanced-report-format), [star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema).
