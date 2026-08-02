# 50 — ERP Evidence Log (complete audit trail)

**Entity / ERP company:** `Astral Industries Limited` · **Connector:** `astral erp` · **Access: READ-ONLY**

Every ERP call made during this engagement appears below, verbatim, with its result. If a query is not in
this file, the finding it supports is not evidenced.

**Call census — 21 of the 40-call `standard` budget used, 19 unused:**

| Caller | Calls | Tool | Kind |
|---|---:|---|---|
| Orchestrator — Phase 0 scoping | 2 | `run_database_query` | SELECT |
| A2 — Phase 2 sweep | 17 | `run_database_query` | SELECT |
| Orchestrator — Phase 3 arbitration | 2 | `run_database_query` | SELECT |
| **Total** | **21** | | **all SELECT** |

**Write operations issued against the ERP: ZERO.** No `create_document`, `update_document`,
`delete_document`, `submit_document`, `run_workflow`, `create_dashboard`, or `create_dashboard_chart` call
was made by any agent at any point. `run_python_code` was not invoked. The `Trident_erp` connector present
in the session was never touched — it is a different entity and outside the engagement scope, notwithstanding
that Trident Plumbers Ltd emerged as a related party of this entity (see A2 Query 7 and finding F-A2-054).

**Standing filters applied on every ledger query** (playbook traps 1, 3, 6, 7):
`is_cancelled = 0`, `docstatus = 1`, `company = 'Astral Industries Limited'`, explicit `posting_date` bounds.

> **Trap 3 confirmed live in this instance.** A2 Query 12 shows 49,477 cancelled GL rows carrying 16.58bn of
> debits against 254,353 live rows carrying 12.40bn — the cancelled population is 1.34x the live one by value.
> Omitting `AND is_cancelled = 0` would have corrupted every figure in this review.
>
> **Trap 6 confirmed live.** The ledger runs to 2026-09-18, nine months past the reporting date, and holds
> 91,818 post-period rows. Any unbounded query would have pulled FY2026 activity into the FY2025 figures.

---

# Part A — Orchestrator calls, Phase 0 (scoping)

Connector: `astral erp`. Read-only. 2 calls, both `run_database_query` (SELECT).

## Call O-1 — confirm `ERP_COMPANY` string
```sql
SELECT name, abbr, default_currency, country FROM `tabCompany`
```
Result — 1 row:
| name | abbr | default_currency | country |
|---|---|---|---|
| Astral Industries Limited | AIL | KES | Kenya |

Conclusion: single-company instance. `ERP_COMPANY` = `Astral Industries Limited`, exactly matching `ENTITY`. Presentation currency KES matches the draft. Multi-company scoping trap (playbook #7) is not live, but company filters were still applied on all downstream queries.

## Call O-2 — establish ledger coverage and cutoff risk
```sql
SELECT company, MIN(posting_date) AS first_pd, MAX(posting_date) AS last_pd, COUNT(*) AS n
FROM `tabGL Entry`
WHERE is_cancelled = 0
GROUP BY company
```
Result — 1 row:
| company | first_pd | last_pd | n |
|---|---|---|---|
| Astral Industries Limited | 2016-01-01 | 2026-09-18 | 346,171 |

Conclusion: the ledger fully spans FY2024 and FY2025, so the draft is independently testable. **The maximum posting date is 2026-09-18 — nine months after the reporting date.** Any query not bounded by `posting_date <= '2025-12-31'` will pull post-period entries into the FY2025 figures. This was passed to A2 as a live cutoff risk (playbook #6).

---

# Part B — A2 calls, Phase 2 (the sweep)


**Connector:** `astral_erp` (read-only). **Company filter on every query:** `Astral Industries Limited`.
**Query budget:** 30. **Queries used: 17.** All calls were `mcp__astral_erp__run_database_query` (SELECT only).
No create / update / submit / cancel / delete / workflow call was made at any point.

**Standing filters applied (traps 1, 3, 6, 7):** `is_cancelled = 0`, `docstatus = 1`,
`company = 'Astral Industries Limited'`, and an explicit `posting_date` bound on every ledger query.
Verified in Query 12 that **no** GL Entry rows exist with `docstatus <> 1`, so the `docstatus = 1`
filter is not silently dropping data.

---

## Query 1 — Full two-year trial balance by account (the workhorse)

```sql
SELECT gl.account, a.root_type, a.account_type,
       SUM(CASE WHEN gl.posting_date <= '2024-12-31' THEN gl.debit - gl.credit ELSE 0 END) AS bal_20241231,
       SUM(CASE WHEN gl.posting_date <= '2025-12-31' THEN gl.debit - gl.credit ELSE 0 END) AS bal_20251231,
       SUM(CASE WHEN gl.posting_date BETWEEN '2024-01-01' AND '2024-12-31' THEN gl.debit - gl.credit ELSE 0 END) AS mv_fy2024,
       SUM(CASE WHEN gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' THEN gl.debit - gl.credit ELSE 0 END) AS mv_fy2025,
       COUNT(*) AS n
FROM `tabGL Entry` gl
LEFT JOIN `tabAccount` a ON a.name = gl.account
WHERE gl.is_cancelled = 0 AND gl.docstatus = 1
  AND gl.company = 'Astral Industries Limited'
  AND gl.posting_date <= '2025-12-31'
GROUP BY gl.account, a.root_type, a.account_type
ORDER BY a.root_type, gl.account
```

**Result: 233 account rows.** Root-type totals (signed debit − credit):

| Root type | Bal 31-Dec-2024 | Bal 31-Dec-2025 | Movement FY2024 | Movement FY2025 |
|---|---:|---:|---:|---:|
| Asset | 590,550,731 | 694,335,269 | 8,484,473 | 103,784,538 |
| Liability | (591,605,296) | (663,728,241) | (8,656,823) | (72,122,945) |
| Equity | 877,463 | 882,331 | (4,752) | 4,868 |
| Income | (321,238,794) | (786,558,917) | (321,238,794) | (465,320,123) |
| Expense | 321,415,896 | 755,069,558 | 321,415,896 | 433,653,661 |

Trial balance sums to exactly 0.00 at both dates — the extract is complete and self-balancing.

Derived from this extract (all figures whole KES):

| Item | 31-Dec-2024 / FY2024 | 31-Dec-2025 / FY2025 |
|---|---:|---:|
| Net equity (Assets − Liabilities) | **(1,054,565)** | **30,607,028** |
| Profit for the year (Income − Expense) | **(177,102)** | **31,666,461** |
| Revenue (4.1.01 Sales + 4.1.02 Sales Vee) | 319,561,384 | **458,930,415** |
| 4.2.01 Discount Received | 0 | **5,594,845** |
| Other income (4.2.02 + 4.2.05) | 722,359 | **794,806** |
| 4.2.03 Rent | **845,000** | 0 |
| Net FX gain (4.2.06 + reverse of 5.2.02.03.01) | 8,128,543 | **86,358** |
| Inventory consumed (5.1.01.01.01 + .04 + .09) | 216,843,089 | **315,099,014** |
| Depreciation expense (5.2.03.23) | **23,478,386** | **938,465** |
| PPE cost accounts (1.1.\* excl. "Accumulated") | 378,272,814 | **390,752,430** |
| PPE accumulated depreciation accounts | (20,100,602) | **(21,039,067)** |
| PPE net per ledger | 358,172,212 | **369,713,363** |
| PPE additions (Prod. Machine + Vehicle cost) | — | **12,479,616** |
| Inventory (1.2.02.03 Stocks + 1.2.02.07 Stock Variances) | **116,850,289** | **135,371,832** |
| — of which 1.2.02.07 "Stock Variances" | 70,423,799 | **70,423,799** |
| — of which 1.2.02.03 "Stocks" | 46,426,490 | **64,948,033** |
| Trade receivables gross (1.2.04.01 + 1.2.04.03) | 129,075,388 | **178,968,808** |
| Provision (1.2.04.04) | (6,210,558) | **(6,210,558)** |
| Related party receivable (1.2.04.02) | **0** | **272,578** |
| Bank accounts (1.2.01.01/.02) | (14,961,229) | **7,413,626** |
| — of which overdrawn (credit) balances | (19,675,046) | 0 |
| Cash / mobile (1.2.01.03/.04 + Mpesa till) | 435,765 | **624,805** |
| Bank borrowings (M-Oriental 2.1.04.08 + GT 2.1.04.10 + KCB 2.2.02.04) | 264,244,377 (2024 set) | **107,635,142** |
| Shareholder / other loans (2.1.02.\*, 2.1.03.02/.03/.05/.06) | 229,910,400 | **395,663,090** |
| 2.1.03.01 Gilbi Construction Ltd Loan | **11,000,000** | **0** |
| Trade payables (2.2.07.01 + .07 + .09 + 2.2.10.01) | 83,502,626 | **149,070,529** |
| VAT (2.2.04.03 less 1.2.03.03.05) | — | **5,207,504** |
| Payroll liabilities (all 2.2.01.01.\*) | (4,903,002) debit | **(723,209) debit** |

*(Full 233-row extract retained at `/tmp/claude-0/-home-user-Claude/d1357cfb-3383-58d8-b240-10047fa92c06/scratchpad/tb.json`.)*

---

## Query 2 — Batched scalar tests (asset register, invoices, POs, cutoff, cancellations)

```sql
SELECT 'accts_deferred_or_dividend' AS test, COUNT(*) AS cnt, 0 AS amt FROM `tabAccount`
  WHERE company='Astral Industries Limited' AND (account_name LIKE '%eferred%' OR account_name LIKE '%ividend%'
        OR account_name LIKE '%ax Expense%' OR account_name LIKE '%Income Tax%')
UNION ALL SELECT 'asset_register_submitted', COUNT(*), COALESCE(SUM(gross_purchase_amount),0) FROM `tabAsset`
  WHERE company='Astral Industries Limited' AND docstatus=1
UNION ALL SELECT 'sinv_fy2025', COUNT(*), COALESCE(SUM(base_net_total),0) FROM `tabSales Invoice`
  WHERE company='Astral Industries Limited' AND docstatus=1 AND posting_date BETWEEN '2025-01-01' AND '2025-12-31'
UNION ALL SELECT 'sinv_fy2024', COUNT(*), COALESCE(SUM(base_net_total),0) FROM `tabSales Invoice`
  WHERE company='Astral Industries Limited' AND docstatus=1 AND posting_date BETWEEN '2024-01-01' AND '2024-12-31'
UNION ALL SELECT 'pinv_fy2025', COUNT(*), COALESCE(SUM(base_net_total),0) FROM `tabPurchase Invoice`
  WHERE company='Astral Industries Limited' AND docstatus=1 AND posting_date BETWEEN '2025-01-01' AND '2025-12-31'
UNION ALL SELECT 'pinv_fy2024', COUNT(*), COALESCE(SUM(base_net_total),0) FROM `tabPurchase Invoice`
  WHERE company='Astral Industries Limited' AND docstatus=1 AND posting_date BETWEEN '2024-01-01' AND '2024-12-31'
UNION ALL SELECT 'open_po_at_20251231', COUNT(*), COALESCE(SUM(base_grand_total),0) FROM `tabPurchase Order`
  WHERE company='Astral Industries Limited' AND docstatus=1 AND transaction_date <= '2025-12-31'
        AND per_received < 100 AND status NOT IN ('Closed','Completed')
UNION ALL SELECT 'gl_entries_after_20251231', COUNT(*), COALESCE(SUM(debit),0) FROM `tabGL Entry`
  WHERE company='Astral Industries Limited' AND is_cancelled=0 AND docstatus=1 AND posting_date > '2025-12-31'
UNION ALL SELECT 'gl_cancelled_in_fy2025', COUNT(*), COALESCE(SUM(debit),0) FROM `tabGL Entry`
  WHERE company='Astral Industries Limited' AND is_cancelled=1 AND posting_date BETWEEN '2025-01-01' AND '2025-12-31'
```

| test | cnt | amt |
|---|---:|---:|
| accts_deferred_or_dividend | 5 | — |
| asset_register_submitted | 109 | 659,593,115 |
| sinv_fy2025 | 5,780 | 463,596,195 |
| sinv_fy2024 | 2,955 | 320,636,161 |
| pinv_fy2025 | 1,212 | 405,238,203 |
| pinv_fy2024 | 891 | 286,334,236 |
| open_po_at_20251231 | 65 | 118,600,057 |
| gl_entries_after_20251231 | 91,818 | 3,316,932,745 |
| gl_cancelled_in_fy2025 | 13,764 | 1,070,330,325 |

---

## Query 3 — Stock Ledger valuation by warehouse (trap: test inventory against SLE, not the GL)

```sql
SELECT sle.warehouse, COUNT(*) AS n,
       SUM(CASE WHEN sle.posting_date <= '2024-12-31' THEN sle.stock_value_difference ELSE 0 END) AS val_20241231,
       SUM(sle.stock_value_difference) AS val_20251231
FROM `tabStock Ledger Entry` sle
WHERE sle.company = 'Astral Industries Limited' AND sle.is_cancelled = 0
  AND sle.posting_date <= '2025-12-31'
GROUP BY sle.warehouse ORDER BY val_20251231 DESC
```

22 warehouses. Largest at 31-Dec-2025: IsinyaFG 19,296,492; IsinyaRM 18,379,278; Tools&Spares Isinya 4,128,545;
Recycling 3,373,846; offSite 3,237,839; Nairobi 2,990,902; MsaRM 2,460,325; Production Steel 1,625,995;
MsaFG 1,608,035; Pipe Production 1,599,186; Extrusion 1,545,232; remainder < 800,000 each.

**Total stock value per Stock Ledger: 31-Dec-2024 = 46,364,483; 31-Dec-2025 = 62,824,674.**

---

## Query 4 — Fixed asset register by status and category

```sql
SELECT a.status, a.asset_category, COUNT(*) AS n, SUM(a.gross_purchase_amount) AS gross,
       SUM(COALESCE(a.opening_accumulated_depreciation,0)) AS opening_acc_dep,
       SUM(COALESCE(a.value_after_depreciation,0)) AS value_after_dep,
       SUM(CASE WHEN a.calculate_depreciation=1 THEN 1 ELSE 0 END) AS n_calc_dep,
       MIN(a.purchase_date) AS first_purchase, MAX(a.purchase_date) AS last_purchase
FROM `tabAsset` a WHERE a.company='Astral Industries Limited' AND a.docstatus=1
GROUP BY a.status, a.asset_category ORDER BY gross DESC
```

| status | category | n | gross | opening acc dep | value after dep | n with calculate_depreciation=1 |
|---|---|---:|---:|---:|---:|---:|
| Partially Depreciated | Land & Buildings | 2 | 221,114,872 | 25,997,255 | 195,117,617 | **0** |
| Partially Depreciated | Plant and Machinery | 1 | 210,314,528 | 24,727,420 | 185,587,108 | **0** |
| Submitted | Land & Buildings | 1 | 120,643,435 | 0 | 120,643,435 | **0** |
| Fully Depreciated | Motor Vehicles | 48 | 62,725,842 | 44,179,952 | 0 | 48 |
| Partially Depreciated | Motor Vehicles | 12 | 25,302,541 | 14,936,698 | 9,765,843 | 1 |
| Submitted | Motor Vehicles | 9 | 13,313,793 | 0 | 13,313,793 | **0** |
| Sold | Motor Vehicles | 2 | 3,592,435 | 2,739,933 | 0 | 1 |
| Fully Depreciated | Computer & Equipments | 28 | 2,428,667 | 1,396,484 | 0 | 28 |
| Submitted | Electronics Office Equipments | 4 | 127,200 | 0 | 127,200 | 0 (purchased Mar–May **2026**) |
| Partially Depreciated | Computer & Equipments | 1 | 18,966 | 0 | 0 | 1 |
| Submitted | Plant and Machinery | 1 | 10,837 | 0 | 10,837 | 0 (purchased **2026**) |

Total gross 659,593,115. The three largest holdings (Land & Buildings 221.1m + 120.6m, Plant and Machinery 210.3m
= **552.1m, 84% of the register**) have `calculate_depreciation = 0` — no depreciation schedule, hence no GL charge.

---

## Query 5 — Bank reconciliation: linkage, duplicates, uncleared payments (traps 4 and 5)

```sql
SELECT 'bt_all_fy2025' AS test, COUNT(*) AS cnt, COALESCE(SUM(bt.deposit),0) AS deposits,
       COALESCE(SUM(bt.withdrawal),0) AS withdrawals
FROM `tabBank Transaction` bt WHERE bt.company='Astral Industries Limited' AND bt.docstatus=1
  AND bt.date BETWEEN '2025-01-01' AND '2025-12-31'
UNION ALL SELECT 'bt_unlinked_fy2025', COUNT(*), COALESCE(SUM(bt.deposit),0), COALESCE(SUM(bt.withdrawal),0)
FROM `tabBank Transaction` bt WHERE bt.company='Astral Industries Limited' AND bt.docstatus=1
  AND bt.date BETWEEN '2025-01-01' AND '2025-12-31'
  AND NOT EXISTS (SELECT 1 FROM `tabBank Transaction Payments` btp WHERE btp.parent = bt.name)
UNION ALL SELECT 'bt_duplicate_groups_fy2025', COUNT(*), COALESCE(SUM(x.extra),0), COALESCE(SUM(x.amt*x.extra),0)
FROM (SELECT bt.date, bt.reference_number, (bt.deposit + bt.withdrawal) AS amt, COUNT(*)-1 AS extra
      FROM `tabBank Transaction` bt WHERE bt.company='Astral Industries Limited' AND bt.docstatus=1
        AND bt.date BETWEEN '2025-01-01' AND '2025-12-31'
      GROUP BY bt.date, bt.reference_number, bt.deposit, bt.withdrawal HAVING COUNT(*) > 1) x
UNION ALL SELECT 'pe_unreconciled_fy2025', COUNT(*), COALESCE(SUM(pe.base_paid_amount),0), 0
FROM `tabPayment Entry` pe WHERE pe.company='Astral Industries Limited' AND pe.docstatus=1
  AND pe.posting_date BETWEEN '2025-01-01' AND '2025-12-31' AND (pe.clearance_date IS NULL)
```

| test | cnt | deposits | withdrawals / value |
|---|---:|---:|---:|
| bt_all_fy2025 | 11,519 | 927,438,896 | 923,906,387 |
| bt_unlinked_fy2025 (NOT EXISTS on `tabBank Transaction Payments`) | **18** | 1,997,466 | 0 |
| bt_duplicate_groups_fy2025 (same date + reference_number + deposit + withdrawal) | **98 groups / 152 extra rows** | — | **10,890,509** |
| pe_unreconciled_fy2025 (`clearance_date IS NULL`) | 4,761 | 27,276,896 | — |

Note: `clearance_date` deliberately used only as a secondary indicator (trap 4); the primary linkage test is the
`NOT EXISTS` subquery, which shows near-complete linkage (18 of 11,519).

---

## Query 6 — Composition of account 1.2.02.07 "Stock Variances" (the draft's "Materials 70,423,799")

```sql
SELECT gl.posting_date, gl.voucher_type, gl.voucher_no, gl.debit, gl.credit,
       LEFT(COALESCE(gl.remarks,''),80) AS remarks
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0
  AND gl.account='1.2.02.07 - Stock Variances - AIL' ORDER BY gl.posting_date
```

**Exactly 2 rows in the account's entire history:**

| posting_date | voucher_type | voucher_no | debit | remarks |
|---|---|---|---:|---|
| 2022-12-31 | Journal Entry | ACC-JV-**2024**-06122 | 65,423,798.76 | (blank) |
| 2024-12-31 | Journal Entry | ACC-JV-**2025**-02676 | 5,000,000.00 | "Note: Stock Variance noted during the year 2024 is being adjusted - to arrive at" |

No stock transaction, no Stock Ledger Entry, no Purchase Receipt. Zero movement in FY2025.

---

## Query 7 — Related-party trading (customer / supplier name scan)

```sql
SELECT 'Customer' AS dt, c.name AS party, COUNT(si.name) AS n, COALESCE(SUM(si.base_grand_total),0) AS fy2025_amt
FROM `tabCustomer` c LEFT JOIN `tabSales Invoice` si ON si.customer=c.name AND si.docstatus=1
  AND si.company='Astral Industries Limited' AND si.posting_date BETWEEN '2025-01-01' AND '2025-12-31'
WHERE c.name LIKE '%Trident%' OR c.name LIKE '%Jumbo%' OR c.name LIKE '%Gilbi%' OR c.name LIKE '%TVTC%'
   OR c.name LIKE '%Vocational%' OR c.name LIKE '%Kerai%' OR c.name LIKE '%Patel%' OR c.name LIKE '%Vekaria%'
   OR c.name LIKE '%Lalji%' GROUP BY c.name
UNION ALL
SELECT 'Supplier', s.name, COUNT(pi.name), COALESCE(SUM(pi.base_grand_total),0)
FROM `tabSupplier` s LEFT JOIN `tabPurchase Invoice` pi ON pi.supplier=s.name AND pi.docstatus=1
  AND pi.company='Astral Industries Limited' AND pi.posting_date BETWEEN '2025-01-01' AND '2025-12-31'
WHERE s.name LIKE '%Trident%' OR s.name LIKE '%Jumbo%' OR s.name LIKE '%Gilbi%' OR s.name LIKE '%TVTC%'
   OR s.name LIKE '%Vocational%' OR s.name LIKE '%Kerai%' OR s.name LIKE '%Patel%' OR s.name LIKE '%Vekaria%'
   OR s.name LIKE '%Lalji%' GROUP BY s.name
```

14 rows. FY2025 activity:
- Customer **Trident Plumbers Ltd (Dr)** — 38 invoices, 23,479,008
- Customer **Trident Plumbers Ltd (1)** — 5 invoices, 3,111,520
- Supplier **Trident Plumbers Ltd** — 29 invoices, 19,271,329
- Customer Trident Vocational Training Centre Ltd — 1 invoice, 20,445
- Customer Kg Patel & Sons Ltd — 3 invoices, 366,218
- Gilbi Construction Ltd, Jumbo Chem Kenya, Jumboda Kenya, Shiv Jumbo Hardware, Jubilee Jumbo Hardware,
  Pateli Engineering Works, Paresh Patel-Water Bill, Shree Cutchi Leva Patel Samaj, Trident Vocational
  Training Centre (supplier) — nil FY2025 activity.

---

## Query 8 — Journal Entries posted into December 2025, largest first, with creation timestamp

```sql
SELECT je.name, je.posting_date, je.creation, je.total_debit, LEFT(COALESCE(je.user_remark,''),70) AS remark
FROM `tabJournal Entry` je WHERE je.company='Astral Industries Limited' AND je.docstatus=1
  AND je.posting_date BETWEEN '2025-12-01' AND '2025-12-31' ORDER BY je.total_debit DESC LIMIT 20
```

Top rows (creation date is the key column — the draft PDF is dated 2026-08-02):

| name | posting_date | creation | total_debit | remark |
|---|---|---|---:|---|
| ACC-JV-2026-04156-1 | 2025-12-31 | **2026-07-28** | 19,675,046 | "Interest compromise from G.T. Bank is being booked to Cost of Goods So…" |
| ACC-JV-2026-04248 | 2025-12-31 | **2026-07-31** | 9,111,892 | "Compromise settlement with the supplier arrived in India - for part pa…" |
| ACC-JV-2026-04193-2 | 2025-12-31 | **2026-07-29** | 7,996,532 | "Expenses for the year 2024 were debited to Payables erroneously and no…" |
| ACC-JV-2026-00085 | 2025-12-30 | 2026-01-05 | 5,000,000 | (blank) |
| ACC-JV-2025-05708 | 2025-12-09 | 2025-12-11 | 4,001,550 | "Transfer SALE OF KES @ 129.50 TO ACC 1007051002317" |
| ACC-JV-2026-00224 | 2025-12-31 | 2026-01-09 | 2,760,484 | "Salary for the month of December 2025" |
| ACC-JV-2025-05734 | 2025-12-05 | 2025-12-11 | 2,533,000 | "loan to tpl for junior salaries" |
| ACC-JV-2026-03142 | 2025-12-31 | 2026-06-12 | 2,280,392 | (blank) |
| ACC-JV-2026-03814 | 2025-12-31 | **2026-07-16** | 1,422,989 | "Invoices in iTax Ledger not in ERP are being captured to tally iTax Le…" |

(11 further rows between 999,999 and 2,057,972, mostly December salary and inter-account transfers.)

---

## Query 9 — Open Purchase Orders at 31-Dec-2025 by year and status

```sql
SELECT YEAR(po.transaction_date) AS yr, po.status, COUNT(*) AS n, SUM(po.base_grand_total) AS total,
       SUM(po.base_grand_total*(100-po.per_received)/100) AS undelivered
FROM `tabPurchase Order` po
WHERE po.company='Astral Industries Limited' AND po.docstatus=1
  AND po.transaction_date <= '2025-12-31' AND po.per_received < 100
  AND po.status NOT IN ('Closed','Completed')
GROUP BY YEAR(po.transaction_date), po.status ORDER BY yr DESC
```

| yr | status | n | gross total | undelivered |
|---|---|---:|---:|---:|
| 2025 | To Receive and Bill | 62 | 118,593,205 | 20,968,726 |
| 2025 | To Receive | 3 | 6,852 | 6,852 |

All 65 open orders are dated 2025; none pre-date the period. **Undelivered commitment 20,975,578.**

---

## Query 10 — GL lines of the five late year-end journals

```sql
SELECT gl.voucher_no, gl.account, gl.debit, gl.credit, LEFT(COALESCE(gl.remarks,''),60) AS remarks
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0
  AND gl.voucher_no IN ('ACC-JV-2026-04156-1','ACC-JV-2026-04248','ACC-JV-2026-04193-2',
                        'ACC-JV-2026-03142','ACC-JV-2026-03814')
ORDER BY gl.voucher_no, gl.debit DESC
```

27 rows. Postings:

**ACC-JV-2026-04156-1** (created 2026-07-28, posted 2025-12-31)
- Dr 5.2.02.02.09 Interest Paid 19,135,162
- Dr 5.2.02.02.06 Interest on Term Loan 539,885
- Cr 5.1.01.01.01 Cost of Goods Sold **19,675,046**

**ACC-JV-2026-04248** (created 2026-07-31, posted 2025-12-31)
- Dr 2.2.07.01 Payables Control 9,111,892
- Cr 5.1.01.01.01 Cost of Goods Sold **9,111,892**

**ACC-JV-2026-04193-2** (created 2026-07-29, posted 2025-12-31) — *2024 errors put through FY2025*
- Dr COGS 5,871,108 / 272,113 / 118,423 / 64,100; Dr Audit fee provision 1,132,000; Dr Income tax provision 538,789
- Cr Salary Payable 5,871,108; Cr PAYE Payable 272,113; Cr Housing Levy 118,423; Cr DIT Payable 64,100;
  Cr COGS 1,132,000; Cr COGS 538,789
- **Net debit to FY2025 cost of sales for 2024 errors = 4,654,955**

**ACC-JV-2026-03814** (created 2026-07-16, posted 2025-12-31)
- Dr COGS 1,422,989; Cr 4.1.01 Sales 1,226,715; Cr VAT control 196,274

**ACC-JV-2026-03142** (created 2026-06-12, posted 2025-12-31) — USD bank revaluation, Dr Loss on Exchange 209,936.

---

## Query 11 — FY2025 postings created on or after 1 June 2026 (adjustments made after the year end)

```sql
SELECT gl.account, COUNT(*) AS n, SUM(gl.debit) AS dr, SUM(gl.credit) AS cr,
       SUM(gl.debit)-SUM(gl.credit) AS net
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0
  AND gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' AND gl.creation >= '2026-06-01'
GROUP BY gl.account HAVING ABS(SUM(gl.debit)-SUM(gl.credit)) > 100000
ORDER BY ABS(SUM(gl.debit)-SUM(gl.credit)) DESC
```

25 accounts. Largest net effects:

| account | n | net (Dr − Cr) |
|---|---:|---:|
| 5.1.01.01.01 Cost of Goods Sold | 12 | **(23,130,256)** |
| 5.2.02.02.09 Interest Paid | 1 | 19,135,162 |
| 2.1.03.01 Gilbi Construction LTD Loan | 1 | **11,000,000** |
| 2.1.02.09 Devshi Kerai-Loan Account | 1 | **(11,000,000)** |
| 2.2.07.01 Payables Control | 2 | 9,110,359 |
| 2.2.01.01.09 Salary Payable | 1 | (5,871,108) |
| 1.2.04.01 Receivables Control | 92 | (2,062,361) |
| 1.2.01.01.24 KWFT 1006110276 | 9 | 1,996,601 |
| 2.2.03.01 Audit fee provision | 1 | 1,132,000 |
| 1.2.01.01.04 I&M Bank-USD | 4 | (1,124,939) |
| 2.2.03.03 Non Claimed Deposits | 2 | 909,300 |
| 4.1.01 Sales | 4 | (878,205) |
| 5.2.02.02.06 Interest on Term Loan | 1 | 539,885 |
| 2.2.03.02 Income tax provision | 1 | 538,789 |
| (11 further accounts, each < 500,000) | | |

---

## Query 12 — GL Entry docstatus / is_cancelled census, plus two zero-balance account checks

```sql
SELECT CONCAT('docstatus=',gl.docstatus,'|is_cancelled=',gl.is_cancelled) AS k, COUNT(*) AS n,
       SUM(gl.debit) AS dr, SUM(gl.credit) AS cr
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.posting_date <= '2025-12-31'
GROUP BY gl.docstatus, gl.is_cancelled
UNION ALL
SELECT gl.account, COUNT(*),
       SUM(CASE WHEN gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' THEN gl.debit-gl.credit ELSE 0 END),
       SUM(gl.debit-gl.credit)
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0
  AND gl.posting_date<='2025-12-31'
  AND gl.account IN ('4.2.04 - Transport - AIL','2.2.01.01.14 - Standard Levy Payable - AIL')
GROUP BY gl.account
```

| key | n | debit | credit |
|---|---:|---:|---:|
| docstatus=1 \| is_cancelled=0 | 254,353 | 12,403,177,468 | 12,403,177,468 |
| docstatus=1 \| is_cancelled=1 | 49,477 | 16,582,708,205 | 16,582,981,979 |
| 4.2.04 Transport | 10 | 0 | 0 |
| 2.2.01.01.14 Standard Levy Payable | 4 | 0 | 0 |

**No rows with `docstatus <> 1` exist** — Query 1 is complete. The cancelled population (49,477 rows,
16.58bn of debits) is 1.34× the live population by value; omitting `is_cancelled = 0` would have destroyed
every figure in this report (trap 3 confirmed live in this instance).

---

## Query 13 — Customer balances at 31-Dec-2025 over 2,000,000

```sql
SELECT gl.party, SUM(gl.debit-gl.credit) AS bal_20251231, MAX(gl.posting_date) AS last_activity,
       SUM(CASE WHEN gl.posting_date >= '2025-01-01' THEN 1 ELSE 0 END) AS n_fy2025, COUNT(*) AS n_total
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date <= '2025-12-31' AND gl.party_type='Customer'
GROUP BY gl.party HAVING SUM(gl.debit-gl.credit) > 2000000 ORDER BY bal_20251231 DESC
```

13 rows, total 69,424,944 (39% of gross receivables of 178,968,808):

| party | balance | last activity | entries in FY2025 |
|---|---:|---|---:|
| **Trident Plumbers Ltd (1)** *(related party)* | **25,852,341** | 2025-09-30 | 8 |
| Central Electrical International Ltd | 7,425,070 | 2025-12-30 | 28 |
| **Trident Plumbers Ltd (Dr)** *(related party)* | **4,660,846** | 2025-12-23 | 111 |
| SunCulture Kenya Ltd | 4,511,253 | 2025-12-26 | 37 |
| Aliasger Hardware Ltd | 4,324,696 | 2025-12-31 | 690 |
| Jatelo Wholesalers | 3,752,587 | 2025-12-19 | 68 |
| Kanini Kaseo Wholesalers Co. Ltd | 3,287,704 | 2025-12-29 | 52 |
| Rene Hardware Ltd | 3,285,521 | 2025-12-15 | 51 |
| Hardware Professors Ltd | 2,910,620 | 2025-12-31 | 567 |
| Nice Harvest Ltd | 2,636,033 | 2025-12-31 | 52 |
| Joncil Enterprises | 2,478,592 | **2025-05-03** | 3 |
| Dovetail Enterprises | 2,222,681 | 2025-12-15 | 107 |
| Raj Chem & H/W Supplies | 2,077,000 | **2022-12-08** | **0** |

---

## Query 14 — Deferred tax / dividend / income tax accounts and their balances

```sql
SELECT a.name AS account, a.root_type, a.is_group, COALESCE(SUM(gl.debit-gl.credit),0) AS bal_20251231,
       COUNT(gl.name) AS n_entries
FROM `tabAccount` a
LEFT JOIN `tabGL Entry` gl ON gl.account=a.name AND gl.is_cancelled=0 AND gl.docstatus=1
     AND gl.posting_date<='2025-12-31'
WHERE a.company='Astral Industries Limited' AND (a.account_name LIKE '%eferred%' OR a.account_name LIKE '%ividend%'
   OR a.account_name LIKE '%Income Tax%' OR a.account_name LIKE '%ax Expense%' OR a.account_name LIKE '%Revaluation%')
GROUP BY a.name, a.root_type, a.is_group
```

| account | root_type | bal 31-Dec-2025 | entries ever |
|---|---|---:|---:|
| 2.2.03.02 Income tax provision | Liability | 0 | 3 |
| 2.2.04.02 Income Tax Payable | Liability | (120,445) | 8 |
| **2.2.04.07 Deferred Tax** | Liability | **0** | **0** |
| **3.3 Dividends Paid** | Equity | **0** | **0** |
| **5.2.03.01.01 Income Tax for the Current year** | Expense | **0** | 2 |

No revaluation reserve account exists.

---

## Query 15 — Supplier balances at 31-Dec-2025 over ±3,000,000

```sql
SELECT gl.party, SUM(gl.debit-gl.credit) AS bal_20251231, MAX(gl.posting_date) AS last_activity,
       SUM(CASE WHEN gl.posting_date >= '2025-01-01' THEN 1 ELSE 0 END) AS n_fy2025, COUNT(*) AS n_total
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date <= '2025-12-31' AND gl.party_type='Supplier'
GROUP BY gl.party HAVING SUM(gl.debit-gl.credit) < -3000000 OR SUM(gl.debit-gl.credit) > 3000000
ORDER BY bal_20251231 ASC
```

15 rows. Creditors: Kriti Internationals 56,226,283; Kolcatta Enterprises 21,301,932; Trinity Petroleum 13,626,510;
Gleneagle (KES) 12,916,410; Plumbuild And Engineering 9,347,340; Vihat 8,472,509; Goodride Auto Tyre 5,750,272;
Sriram Ventures 5,598,765; Transafrica Motors 5,484,790; **Chester Insurance Brokers 4,818,843 (last activity
2024-09-09, zero FY2025 entries)**; **Trident Plumbers Ltd 3,862,173 (related party)**; Aquosys 3,621,774;
Mafuko Industries 3,476,000; Rongai Workshop 3,432,329.
**Abnormal debit balance: Gleneagle Limited (USD) +5,342,129** (last activity 2025-01-01, 390 entries).

---

## Query 16 — Revenue cutoff: monthly sales invoices Sep-2025 to Mar-2026 with creation lag

```sql
SELECT DATE_FORMAT(si.posting_date,'%Y-%m') AS ym, COUNT(*) AS n, SUM(si.base_net_total) AS net_total,
       SUM(CASE WHEN si.creation > '2026-01-31' THEN 1 ELSE 0 END) AS n_created_after_31jan2026,
       SUM(CASE WHEN si.creation > '2026-01-31' THEN si.base_net_total ELSE 0 END) AS amt_created_after_31jan2026,
       SUM(CASE WHEN si.is_return=1 THEN si.base_net_total ELSE 0 END) AS credit_notes
FROM `tabSales Invoice` si WHERE si.company='Astral Industries Limited' AND si.docstatus=1
  AND si.posting_date BETWEEN '2025-09-01' AND '2026-03-31' GROUP BY ym ORDER BY ym
```

| month | n | net total | created after 31-Jan-2026 | credit notes |
|---|---:|---:|---:|---:|
| 2025-09 | 571 | 42,650,137 | 0 | (1,178,061) |
| 2025-10 | 642 | 51,419,877 | 0 | (889,869) |
| 2025-11 | 633 | 51,122,389 | 0 | (1,477,355) |
| 2025-12 | 654 | 56,082,368 | **0** | (1,884,261) |
| 2026-01 | 683 | 52,745,498 | 26 / 1,497,946 | (890,186) |
| 2026-02 | 712 | 53,336,096 | 711 / 53,314,544 | (1,398,418) |
| 2026-03 | 979 | 60,707,485 | 979 / 60,707,485 | **(14,192,662)** |

No December 2025 invoice was created after 31 January 2026; no year-end revenue spike.

---

## Query 17 — Do post-period credit notes reverse FY2025 revenue?

```sql
SELECT COALESCE(DATE_FORMAT(orig.posting_date,'%Y'),'no_return_against') AS original_invoice_year,
       COUNT(*) AS n, SUM(cn.base_net_total) AS credit_note_net
FROM `tabSales Invoice` cn
LEFT JOIN `tabSales Invoice` orig ON orig.name = cn.return_against
WHERE cn.company='Astral Industries Limited' AND cn.docstatus=1 AND cn.is_return=1
  AND cn.posting_date BETWEEN '2026-01-01' AND '2026-06-30'
GROUP BY original_invoice_year ORDER BY credit_note_net
```

| original invoice year | n | credit note net |
|---|---:|---:|
| 2026 | 230 | (22,458,996) |
| no return_against link | 38 | (2,629,254) |
| **2025** | **9** | **(264,745)** |
| 2024 | 2 | (25,767) |

Only 264,745 of H1-2026 credit notes reverse FY2025 invoices — below the trivial threshold of 115,000?
No: 264,745 exceeds 115,000 but is far below performance materiality; recorded as LOW.

---

**End of evidence log. 17 of 30 permitted ERP calls used. No write operation was performed.**

---

# Part C — Orchestrator calls, Phase 3 (arbitration of A2's central reconciliation)

These two calls were made by the orchestrator to independently re-derive A2's most consequential finding
(F-A2-009) before it was allowed into the memo. They confirmed its direction and corrected its arithmetic.

## Call O-3 — FY2025 income and expense by account, to re-derive the ledger result from source

```sql
SELECT a.root_type, gl.account, SUM(gl.credit-gl.debit) AS net_credit
FROM `tabGL Entry` gl
JOIN `tabAccount` a ON a.name = gl.account
WHERE gl.company = 'Astral Industries Limited'
  AND gl.is_cancelled = 0
  AND gl.docstatus = 1
  AND gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31'
  AND a.root_type IN ('Income','Expense')
GROUP BY a.root_type, gl.account
HAVING ABS(SUM(gl.credit-gl.debit)) > 0
ORDER BY a.root_type, ABS(SUM(gl.credit-gl.debit)) DESC
```

**Result: 71 account rows.** Totals:

| | KES |
|---|---:|
| Income | 465,320,122.63 |
| Expense | 433,653,661.34 |
| **Ledger profit before taxation FY2025** | **31,666,461.29** |

Income composition (the seven income accounts in full):

| Account | KES |
|---|---:|
| 4.1.01 Sales | 454,404,423.42 |
| 4.1.02 Sales Vee | 4,525,991.41 |
| **Sub-total, sales** | **458,930,414.82** |
| 4.2.01 Discount Received | 5,594,844.96 |
| **Sub-total = the draft's "Revenue" of 464,525,260** | **464,525,259.79** |
| 4.2.05 Other Revenue | 779,243.94 |
| 4.2.02 Interest Income | 15,562.51 |
| 4.2.06 Profit on Exchange | 57.70 |
| 4.1.05 Rounding Adjustment | (1.30) |

This independently confirms **F-A2-001**: the draft's revenue line is sales of 458,930,415 plus 5,594,845 of
*Discount Received* — supplier settlement discounts, which are not revenue from ordinary activities.

Notable expense lines: `5.1.01.01.01 Cost of Goods Sold` 325,857,318; `5.2.03.23 Depreciation` **938,465**;
no income tax expense account appears at all, confirming the 31,666,461 is a **pre-tax** figure.

## Call O-4 — depreciation and audit fee, both years

```sql
SELECT 'depreciation_all_accounts' AS test, gl.account AS k, SUM(gl.debit-gl.credit) AS amt, COUNT(*) AS n
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' AND gl.account LIKE '%eprecia%' GROUP BY gl.account
UNION ALL SELECT 'auditfee_fy2025', gl.account, SUM(gl.debit-gl.credit), COUNT(*)
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' AND gl.account LIKE '%udit%' GROUP BY gl.account
UNION ALL SELECT 'depreciation_fy2024', gl.account, SUM(gl.debit-gl.credit), COUNT(*)
FROM `tabGL Entry` gl WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date BETWEEN '2024-01-01' AND '2024-12-31' AND gl.account LIKE '%eprecia%' GROUP BY gl.account
```

| test | account | amount (Dr - Cr) | n |
|---|---|---:|---:|
| depreciation FY2025 | 5.2.03.23 Depreciation (expense) | **938,464.62** | 39 |
| depreciation FY2025 | 1.1.03.03.07.02 Vehicle (Accum. Depn) | (932,774.95) | 27 |
| depreciation FY2025 | 1.1.03.03.01.02 Computer (Accum. Depn) | (5,689.66) | 12 |
| audit fee FY2025 | 2.2.03.01 Audit fee provision | 1,132,000.00 *(a debit — the provision being released by the 2024-errors journal)* | 1 |
| depreciation FY2024 | 5.2.03.23 Depreciation (expense) | **23,478,385.58** | 355 |
| depreciation FY2024 | 1.1.03.03.07.02 Vehicle (Accum. Depn) | (4,808,078.32) | 207 |
| depreciation FY2024 | 1.1.03.03.01.02 Computer (Accum. Depn) | (306,535.26) | 147 |
| depreciation FY2024 | 1.1.03.01.14 Buildings (Accum. Depn) | **150.00** | 1 |

Three results follow:

1. **FY2025 depreciation posted to the ledger is 938,465** against the draft's 19,799,242. Confirms F-A2-004.
   Only vehicles and computers depreciate; the 552.1m of land, buildings and plant carrying
   `calculate_depreciation = 0` (A2 Query 4) generate no charge.
2. **No auditor's remuneration of 250,000 exists in FY2025.** The only movement on the audit fee account is a
   1,132,000 debit releasing a prior provision. Confirms F-A2-042.
3. **FY2024 ledger depreciation is 23,478,386** against the draft's comparative of 18,363,622 / 18,363,772 —
   the prior year is misstated in the opposite direction. Confirms F-A2-008.

A single **150.00** debit to Buildings Accumulated Depreciation in FY2024 is numerically equal to the
150 difference between Note 13's 2024 charge (18,363,622) and the figure used in Note 4 and the cash flow
(18,363,772). The coincidence is suggestive of the source of that break but is **not proof** — the entry is a
debit to accumulated depreciation, not a charge — and it is recorded here as an observation, not a conclusion.

### The reconciliation these two calls establish

| | KES |
|---|---:|
| Ledger profit before taxation, FY2025 | 31,666,461 |
| less depreciation charged in the accounts but never posted (19,799,242 - 938,465) | (18,860,777) |
| less auditor's remuneration accrued in Note 6, absent from the ledger | (250,000) |
| **= expected profit before taxation** | **12,555,684** |
| Draft profit before taxation, p.6 | 12,557,005 |
| **Unexplained residual** | **1,321** |

The residual is 1,321 — below the trivial threshold of 115,000. The draft's reported result is therefore fully
explained by two identified items, neither of which is supported by the accounting records.

**Correction to A2 as filed:** A2 reported the gap as 19,114,126 with a 3,349 residual, having compared the
draft's *post-tax* profit of 12,552,336 to the ledger's *pre-tax* result. On a like-for-like pre-tax basis the
gap is **19,109,456** and the residual is **1,321**. A2's direction and conclusion are upheld and strengthened;
only its arithmetic basis was corrected. Recorded under conflict-resolution rule 1 — source evidence governs.

---

**End of evidence log. 21 of 40 permitted ERP calls used. Zero write operations.**
