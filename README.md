# ProcureFlow – Procure-to-Pay in Odoo Community

Independent ERP implementation case study: configuring a procure-to-pay process in Odoo 18 Community for a fictional Irish convenience retailer, from requirements to UAT and go-live support.

## Deliverables

| # | Deliverable | File |
|---|---|---|
| 1 | Business scenario and requirements | `docs/01-business-scenario-and-requirements.md` |
| 2 | As-is and To-be process maps | `docs/02-process-maps.md` |
| 3 | Configuration guide | `docs/03-configuration-guide.md` |
| 4 | UAT test cases and results | `docs/04-uat-test-cases.md` |
| 5 | Purchase analysis (cycle time, exceptions, stock variance) | `analysis/` |
| 6 | One-page user guide | `docs/06-user-guide.md` |
| 7 | Post-go-live issue log | `docs/07-issue-log.md` |

## Run locally

```bash
cd odoo
docker compose up -d
# open http://localhost:8069, create database "procureflow", install Purchase, Inventory and Invoicing
```

Seed data: `data/vendors.csv`, `data/products.csv` (import through Odoo's Import function).

## Plan

| Day | Work |
|---|---|
| 1 | Run Odoo, install apps, import vendors and products, set approval threshold and bill control |
| 2 | Run the P2P scenarios (normal, approval, partial receipt, price/quantity discrepancy, return) and capture screenshots |
| 3 | UAT write-up, process maps, configuration guide |
| 4 | Analysis in Excel, user guide, issue log, README polish |
