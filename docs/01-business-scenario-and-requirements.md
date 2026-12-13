# ProcureFlow – Business Scenario and Requirements

> Independent case study. The company, vendors and data are fictional. The system is a local Odoo 18 Community instance configured by Yuetong Liu.

## 1. Business scenario

**Corrib Convenience Ltd** runs three convenience stores in the west of Ireland and one small central warehouse in Galway. It buys about 60 products from four regular vendors (drinks, snacks, packaging, cleaning supplies).

Today purchasing runs on email and spreadsheets:

- Store managers email the warehouse lead when stock looks low.
- The warehouse lead phones or emails the vendor; there is often no written purchase order.
- Goods arrive and are counted on a paper docket; short or damaged deliveries are noted by hand, if at all.
- Vendor invoices arrive by email to finance, who pay them against the invoice total without checking what was ordered or received.

### Problems reported by stakeholders

| # | Stakeholder | Problem |
|---|---|---|
| P1 | Finance | Paid invoices for goods that never arrived or arrived short; no way to check this before paying. |
| P2 | Owner | Large orders (over €1,000) placed without anyone approving them. |
| P3 | Warehouse | Partial deliveries are hard to track; the remainder is often forgotten. |
| P4 | Store managers | Stock-outs of fast-moving drinks and snacks at weekends. |
| P5 | Finance | Month-end takes 3 days because invoices, dockets and emails must be matched by hand. |

## 2. Scope

**In scope:** vendors, products, purchase requests and orders, approval, goods receipt (including partial and over-delivery), vendor bills, bill control against received quantities, vendor payments, reorder rules, basic purchase reporting.

**Out of scope:** sales, point of sale, multi-currency, landed costs, EDI with vendors, budget control.

## 3. Requirements

Priority uses MoSCoW (M = must, S = should, C = could).

| ID | Requirement | Priority | Addresses |
|---|---|---|---|
| FR-01 | Every purchase is raised as a purchase order (RFQ → PO) in the system; no off-system orders. | M | P1, P5 |
| FR-02 | Purchase orders with an untaxed total of €1,000 or more need approval by the Purchase Manager before they are sent to the vendor. | M | P2 |
| FR-03 | Vendor master data holds contact details, payment terms and default lead time. | M | P5 |
| FR-04 | Products hold internal reference, category, cost, preferred vendor and vendor price. | M | P1 |
| FR-05 | Warehouse records goods received against the PO, including partial receipts; the remaining quantity stays open as a backorder. | M | P3 |
| FR-06 | Vendor bills are created from the PO, and the quantity that can be billed is limited to the quantity received. | M | P1 |
| FR-07 | Finance can see, before payment, any bill line where billed quantity or price differs from the PO or receipt. | M | P1, P5 |
| FR-08 | Vendor payments are registered against bills and the bill shows as paid. | M | P5 |
| FR-09 | Reorder rules (min/max) suggest replenishment for fast-moving products. | S | P4 |
| FR-10 | Purchase reporting shows spend by vendor, lead time and open POs. | S | P5 |
| FR-11 | Returns of damaged goods to the vendor are recorded and reflected in what can be billed. | C | P1 |

### Roles

| Role | Odoo access |
|---|---|
| Purchase Officer (warehouse lead) | Purchase: User; Inventory: User |
| Purchase Manager (owner) | Purchase: Administrator |
| Finance Clerk | Invoicing: Billing |

### Non-functional requirements

- NFR-01 Each PO, receipt and bill keeps an audit trail (chatter log) of who did what and when.
- NFR-02 Users can complete their main task by following a one-page guide.

## 4. Assumptions and open questions

- Approval threshold of €1,000 is an assumption agreed with the owner for this case.
- Prices are tax-exclusive; Irish VAT is configured but not analysed.
- Whether Odoo Community supports full three-way matching out of the box must be checked during configuration; if not, FR-07 is met by bill control on received quantities plus a discrepancy report (to be documented in the configuration guide).
