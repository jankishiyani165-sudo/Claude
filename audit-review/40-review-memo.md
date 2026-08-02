# Draft Audit Report — Independent Review

| | |
|---|---|
| **Entity** | Astral Industries Limited · Kenya · reg. C.124967 · PIN P051185604T · manufacturer of plastic and steel tanks · three directors |
| **Period** | FY ended 31 December 2025 (comparative: FY ended 31 December 2024) |
| **Draft file** | `Astral_Industries_Limited__FY_2025_draft_6_260802_181353.pdf` — draft 6, generated 2 August 2026 |
| **Review date** | 2 August 2026 |
| **Framework** | IFRS for SMEs (IASB) + Kenyan Companies Act 2015 + ISAs |
| **Currency** | KES, whole shillings (draft is not in thousands; ERP normalisation factor = 1) |
| **Materiality** | **KES 2,300,000 — ASSUMED** (0.5% of revenue). The draft states no materiality anywhere and none was supplied with it. |
| **Performance materiality** | **KES 1,725,000 — ASSUMED** (75% of assumed materiality) |
| **Clearly trivial threshold** | **KES 115,000 — ASSUMED** (5% of assumed materiality) |
| **ERP** | `astral erp`, company `Astral Industries Limited`, read-only. 21 of 40 permitted calls used. Zero write operations. |
| **Register** | 210 claims (164 contradicted · 32 verified · 14 unverified); 137 findings after challenge — HIGH 38 · MEDIUM 48 · LOW 19 · INFO 32 |

> Every value marked **ASSUMED** above is an assumption of this review, not a figure taken from the draft or from the engagement file. Severity gradings throughout this memo are calibrated to those assumed thresholds. The Challenger's calibration note records that a net-assets or total-assets benchmark is at least as defensible for an entity whose users are lenders holding 503,298,232 of debt against 32,145,046 of equity, and that lowering materiality would **raise**, not lower, the HIGH count — so the 38 HIGH findings below are a floor.

---

## 1. Verdict

# NOT READY TO ISSUE — material corrections required

The financial statements report a profit before taxation of 12,557,005 that the accounting records do not produce — the ledger result is 31,666,461, and the entire 19,109,456 difference is 18,860,777 of depreciation charged in the accounts but never posted plus a 250,000 audit fee accrual with no ledger entry (F-A2-009, re-derived independently from source; residual 1,321, below the assumed trivial threshold). Thirty-seven further HIGH exceptions were identified and quantified from the ledger, the largest being a 70,423,799 "Materials" inventory balance that is a two-journal suspense account with no stock-ledger support at all (F-A2-015, 30.6× assumed materiality), a FY2024 comparative column that is neither the prior year as reported nor a restated prior year (F-A6-003), and 23,130,256 removed from cost of sales by journals created after 1 June 2026 and backdated into FY2025 (F-A2-024). The Independent Auditor's Report indexed at printed pages 5–6 is physically absent — a correction required before issue and a scope limitation recorded in full at section 7 — but it does not displace this verdict for the reason that a scope-insufficiency verdict is reserved for a review that cannot conclude, and this one can: the financial statements themselves are complete in the draft, were tested line by line against the general ledger and the sub-ledgers, and are materially misstated on the evidence obtained.

---

## 2. Findings requiring correction before issue (all HIGH — 38)

Ranked by monetary effect descending. The eight findings with no single monetary effect are placed by judgement and are marked **[non-monetary]**. Page references are **PDF pages** of the draft; the printed page is two higher from PDF p.6 onward (the document skips printed pages 5–6).

| # | ID | Page | Issue | Effect (KES) | Required correction |
|---:|---|---:|---|---:|---|
| 1 | F-A3-001 | 2 (index) | **Independent Auditor's Report is indexed at printed pp.5–6 and is physically absent.** No opinion, no basis, no going-concern section, no other-information section, no responsibilities, no engagement partner, no signature, no date. Every ISA 700 element is untestable. | **[non-monetary]** — ranked first by judgement | Insert the complete Independent Auditor's Report at printed pp.5–6 and re-issue the draft for review. Until then a scope limitation over ISA 700/701/705/706/570/710/720 stands in the review file and no opinion element may be recorded as satisfactory. |
| 2 | F-A3-051 | 4, 5, 7 | Every approval date is blank (`__________, 2026`) and every director's signature line is unsigned, on the Director's Report, the Responsibility Statement and the Statement of Financial Position. | **[non-monetary]** | Obtain board approval; complete and date all three approval blocks with the same date; obtain directors' signatures. The auditor's report cannot be dated before board approval. |
| 3 | F-A3-023 | 19–20 | No terms, interest rates, maturities, repayment schedules or covenants disclosed for **503,298,232** of debt (Note 18 bank 107,635,142 by lender name only; Note 19 a single line 395,663,090). S11.42/S11.45. | 503,298,232 | Disclose for each borrowing the interest rate, security, maturity date, repayment profile and covenants, with a maturity analysis of the total, and confirm whether any covenant has been breached. |
| 4 | F-A3-029 | 18, 20 | Carrying amount of PPE, inventories and financial assets pledged as security not disclosed, against a collateral paragraph describing a legal charge over properties, log books over vehicles and a debenture over movable assets. S17.32(a), S13.22(e). | **[non-monetary]** | Disclose in Note 13 or Note 18 the carrying amount at each reporting date of the land, buildings, motor vehicles and inventory subject to the charges and the debenture. |
| 5 | F-A2-054 | 20 | **No related party note exists anywhere.** The ledger carries 396.0m of related-party loans, 30.5m of related-party receivables and 46.1m of FY2025 trading with Trident Plumbers Ltd (both directions), plus director loan accounts, a director credit card and director petty-cash floats. | 395,663,090 | Prepare the full IFRS for SMEs S33 disclosure: the loans and their terms, the two-way trading with Trident Plumbers Ltd, the director loan accounts and credit card, the director petty-cash floats, and directors' personal guarantees over company borrowings. |
| 6 | F-A3-024 | 7 | Shareholder loans of 395,663,090 classified wholly non-current with no evidence of an unconditional right to defer settlement, while the cash flow shows 47,651,077 repaid in FY2025 and Note 19 discloses no terms. Reclassification turns net current assets of 146,955,974 into **net current liabilities of 248,707,116**. | 395,663,090 | Obtain the loan agreements. If repayable on demand or of no fixed term, reclassify to current liabilities, restate the comparative and disclose the terms in the related party note. |
| 7 | F-A3-034 | 10 | No going concern disclosure within the financial statements. Policy 1 says only "prepared on the going concern basis"; the substantive assertions sit at pp.4–5, outside the audited statements. Liabilities 663.7m against equity 32.1m (20.6× gearing). S3.8–3.9. | **[non-monetary]** | Add a going concern note stating the period assessed, the basis of the assessment, the reliance on shareholder funding and bank facilities, and any material uncertainty. |
| 8 | F-A2-015 | 19 | Inventory **"Materials" of 70,423,799 is a suspense account.** Account 1.2.02.07 "Stock Variances" was created by exactly two journals (65,423,799 backdated to 2022-12-31, no narrative; 5,000,000 at 2024-12-31) with zero stock-ledger support and zero FY2025 movement. The whole physical stock ledger across 22 warehouses is 62,824,674 against disclosed inventory of 135,371,832. | 72,547,158 | Obtain the physical stock count and valuation supporting 70,423,799; absent that, write the balance off. This is the single largest unsupported balance identified. |
| 9 | F-A6-002 | 19 | Note 14's "Work in progress" of 64,948,033 is GL account 1.2.02.03 **"Stocks"** — the entire physical holding including at least 20,904,527 of finished goods (IsinyaFG 19,296,492, MsaFG 1,608,035), raw materials, tools and spares. Neither Note 14 caption corresponds to anything the entity holds. Residual GL-to-stock-ledger difference 2,123,359. | 64,948,033 | Rebuild Note 14 from the stock ledger by warehouse and item group into raw materials, work in progress and finished goods; disclose each carrying amount; reconcile the 2,123,359; deal with the 70,423,799 separately per F-A2-015. |
| 10 | F-A2-026 | 19 | Related party receivables disclosed as 272,578 while **30,513,188 is owed by Trident Plumbers Ltd** inside trade receivables — 17.0% of gross receivables, and the same counterparty is the 296,490,928 lender and a supplier. | 30,513,188 | Disclose all related party receivables, payables and trading under S33. 272,578 is not the related party receivable balance. |
| 11 | F-A3-010 | 16 | Key management personnel / directors' remuneration not disclosed against 43,737,318 of staff costs, with indirect salaries up 176%. S33.7. | **[non-monetary]** | Disclose total KMP compensation for FY2025 and FY2024, and consider whether the Companies Act 2015 additionally requires a statement of directors' emoluments. |
| 12 | F-A2-035 | 9 | The cash flow **mis-splits 30,394,274** between bank borrowings and shareholders' loans in opposite directions. Both closing balance-sheet figures agree to the ledger exactly, so the error is in the derivation of the four financing lines. | 30,394,274 | Rebuild the financing section from the loan account movements and exclude the non-cash items (Gilbi 11,000,000 transfer to a director loan; GT Bank interest compromise 19,675,046). |
| 13 | F-A2-024 | 6 | **23,130,256 net was removed from cost of sales by entries created on or after 1 June 2026 and backdated into FY2025** (12 entries on account 5.1.01.01.01 alone), alongside 19,135,162 of interest, an 11,000,000 loan transfer and 5,871,108 of salary payable. | 23,130,256 | Obtain and audit the full population of post-year-end FY2025 journals. Consider the implications for management override (ISA 240) and for the reliability of cut-off. |
| 14 | F-A2-050 | 20 | Note 21 asserts no commitments while **65 purchase orders totalling 118,600,057 gross (20,975,578 undelivered) were live at 31 December 2025**, and the policies describe leases as both lessee and lessor. | 20,975,578 | Disclose purchase commitments of 20,975,578 undelivered (118,600,057 gross) at 31 December 2025, or evidence that the orders were cancelled before the year end. |
| 15 | F-A3-020 | 15 | No lessee or lessor lease disclosures anywhere, though Policy 1.1 states the company is party to leasing arrangements in both capacities, Note 5 shows rental income and Note 8 shows land rent. S20.13/20.16/20.23/20.30. | **[non-monetary]** | Add a leases note with the lessee and lessor disclosures required by Section 20, including maturity bands of future minimum lease payments and a description of the arrangements including the leasehold land. |
| 16 | F-A3-043 | 20 | Contingent liabilities left as **"Kshs XXXX"** placeholders in two places (I & M Bank guarantees; Consolidated Bank letter of credit), with a directors' conclusion drawn on them anyway. S21.15. | **[non-monetary]** | Insert the actual guarantee and letter of credit amounts at both dates, or state why an estimate is impracticable. Also correct the typographical error "coirse" in the same paragraph. |
| 17 | F-A2-013 | 8 | **Equity per the ledger is negative at 31-Dec-2024 (−1,054,565) and at 1-Jan-2024 (−877,463)**; the draft shows 19,592,710 and 14,117,890. FY2025 closing equity is also 1,538,018 over the ledger. | 20,647,275 | Reconcile opening 1 January 2024 equity to the ledger and disclose the reconciliation. The statement of changes in equity as drafted is unsupported in every year presented. |
| 18 | F-A6-003 | 20 | **The FY2024 comparative column is unusable as presented** — eleven separate ledger differences (profit, equity, total assets, PPE, payables, receivables, inventory, cash, rental income, double-posted depreciation, an unlocatable 6,210,558 bad debt charge) plus 4,654,955 of admitted 2024 errors charged to FY2025. Note 23 discloses no restatement at all. | 20,647,275 | Determine which differences are prior-period errors and which are reclassifications; restate the FY2024 column and the 1 January 2024 opening statement of financial position retrospectively under S10.21; replace Note 23 with the S10.23 disclosure of the nature of each error, the correction to each line item and the correction to opening retained earnings. Present the 4,654,955 as a restatement, not a current-year cost. |
| 19 | F-A2-006 | 7 | FY2024 PPE comparative of 378,272,964 equals the ledger's **cost accounts alone** and ignores the three accumulated depreciation accounts entirely; ledger net is 358,172,212. | 20,100,752 | Restate the 2024 PPE comparative, or explain and disclose why the accumulated depreciation accounts are excluded. |
| 20 | F-A2-020 | 16 | A **19,675,046 GT Bank interest compromise** was journalled on 2026-07-28 (five days before this draft), debiting finance costs and crediting cost of sales. Profit effect nil; both captions misstated by 19.7m. | 19,675,046 | Present the waiver as a gain on modification/extinguishment of a financial liability, remove the corresponding gross-up from finance costs, and disclose the compromise. |
| 21 | F-A2-009 | 6 | **Profit before taxation of 12,557,005 is 19,109,456 below the ledger result of 31,666,461.** The gap is fully explained by 18,860,777 of unposted depreciation and a 250,000 unposted audit fee; residual 1,321. Orchestrator re-derived independently from source. | 19,109,456 | Post the missing depreciation and audit fee, or remove them from the statements. The reported profit cannot be supported as drafted; the two positions cannot both stand. |
| 22 | F-A2-004 | 18 | Depreciation charge of 19,799,242 is not in the ledger — only **938,465** was posted in FY2025, because the three largest asset holdings (552,072,835, 84% of the register) all carry `calculate_depreciation = 0` and no depreciation schedule exists. Nothing was posted for leasehold land, buildings or plant and machinery. | 18,860,777 | Either post the 18,860,777 depreciation journal in the ERP and re-run the FY2025 figures, or withdraw the Note 13 charge. Fix `calculate_depreciation` on the fixed asset register. (Recommendation only — no ERP change was made by this review.) |
| 23 | F-A2-012 | 7 | FY2024 total assets comparative of 628,497,285 exceeds the ledger by 18,271,508 on a like-for-like basis (grossing up the 19,675,046 overdraft the draft presents as a liability). | 18,271,508 | Reconcile and restate the 2024 comparatives. Note 23 currently asserts adjustment with no nature or amount. |
| 24 | F-A2-037 | 19 | An **11,000,000 loan from Gilbi Construction Ltd** sits inside 2024 bank borrowings and was transferred to the Devshi Kerai director loan account in FY2025 by a journal created after 1 June 2026. | 11,000,000 | Reclassify the 11,000,000 out of 2024 bank borrowings, disclose it as a related party loan, and disclose the FY2025 transfer to the director's account as a non-cash related party transaction. |
| 25 | F-A2-021 | 20 | A **9,111,892 supplier compromise** was debited to Payables Control and credited to cost of sales on 2026-07-31, two days before the draft. A gain on settlement netted against cost of sales, undisclosed. | 9,111,892 | Present the write-back separately (other income or a disclosed credit), obtain the settlement agreement, and consider whether it is an adjusting event. |
| 26 | F-A1-004 | 9 | The 2024 operating reconciliation omits the **7,983,354 unrealised exchange gain** disclosed in Note 10 — the adjustment line is captioned but blank in both columns, and the 2024 section foots only because the item was never inserted. Reversing it turns 7,488,171 generated from operations into (495,183) consumed. | 7,983,354 | Insert the 2024 unrealised gain of (7,983,354) as a non-cash adjustment and present the offsetting movement as a non-cash reconciling item in financing rather than as a cash flow. Correct the caption from "loss" to "gain". |
| 27 | F-A5-007 | 19 | The **6,210,558 bad debt charge** Note 15 says was recognised in 2024 profit or loss appears in no 2024 expense note — Notes 4, 6, 8 and 9 each foot exactly without it. The amount exceeds the whole of the reported 2024 profit. | 6,210,558 | Reconcile the 2024 provision movement to the 2024 general ledger. If charged, identify and disclose the caption; if recognised against opening retained earnings or netted against revenue, restate and disclose under S10.13 with Note 23. |
| 28 | F-A6-001 | 17 | The FY2025 tax charge of 4,669 is computed on a profit base the ledger does not support **and is itself unposted** (accounts 5.2.03.01.01 and 2.2.03.02 both stand at 0.00). The only FY2025 movement on the tax provision was a 538,789 **debit** released to cost of sales on 2026-07-29. Potential current tax understatement of about 5,732,837 at 30%, before capital allowances. | 5,732,837 | Prepare the FY2025 computation from the corrected ledger result of 31,666,461 (depreciation added back, capital allowances claimed), agree the charge and liability to ledger postings, and restate Note 12(i), Note 12(ii) and the face of the profit or loss statement. Explain and either reverse or disclose the 538,789 release. |
| 29 | F-A2-010 | 6 | **FY2024 comparative profit of 5,474,820 is a loss of 177,102 in the ledger** (income 321,238,794 against expenses 321,415,896). | 5,651,922 | Reconcile the FY2024 comparative to the ledger and disclose the reconciling items under Note 23. |
| 30 | F-A2-001 | 6 | FY2025 revenue of 464,525,260 includes **5,594,845 of "Discount Received"**, which is a reduction of cost, not revenue — and which was nil in FY2024, so the caption is not applied consistently between years. Ledger sales accounts are 458,930,415. | 5,594,845 | Reduce revenue to 458,930,415 and present the 5,594,845 of supplier discounts within cost of sales or other income; restate Note 3 and the comparability disclosure. |
| 31 | F-A2-008 | 18 | **FY2024 depreciation was double-posted in the ledger by 5,114,614** — charged both against the cost accounts (18,363,772, matching the disclosed charge) and separately against the accumulated depreciation accounts (5,114,463). | 5,114,614 | Reconcile the FY2024 depreciation expense account to the Note 13 charge and correct the duplicate posting. |
| 32 | F-A2-022 | 20 | **4,654,955 of errors the entity itself labels 2024 errors** was charged to FY2025 cost of sales by journal ACC-JV-2026-04193-2, created 2026-07-29, rather than restated; 6,325,744 of 2024 payroll liabilities was reinstated in the same entry. | 4,654,955 | Restate the 2024 comparatives under S10.21–10.23 and disclose the nature and amount, or explain why the error is immaterial to 2024. |
| 33 | F-A5-011 | 17 | Profit before tax of 12,557,005 is taxed at 4,669 (0.037%) solely because of an unexplained **"Income not subject to tax (4,108,063)"** — 32.7% of profit — in a single-stream trading entity whose entire other income is 794,807. | 4,108,063 | Disclose the nature of the 4,108,063 (S29.32(b)) and produce the supporting tax computation. If it is in substance a timing difference or a disallowable adjustment, restate the charge. |
| 34 | F-A1-005 | 18 | **Depreciation basis changed between years** — 2025 charges a full year on additions, 2024 charges none — against a Director's Report assertion of consistent policies. Effect on the 2025 charge 3,117,301. | 3,117,301 | Adopt one convention for additions, apply it to both years, restate the comparative charge and net book values, and disclose the convention in accounting policy 1.2. |
| 35 | F-A1-002 | 17 | The **2024 tax reconciliation foots to 2,829,755 against a reported 2024 tax expense of nil.** The reconciliation fails its own purpose in the comparative year. | 2,829,755 | Complete the 2024 reconciliation with the missing reconciling items (e.g. utilisation of brought-forward losses) so that it foots to the nil expense recognised, or restate the 2024 charge. Correct 30% of 5,474,820 to 1,642,446. |
| 36 | F-A2-040 | 7 | FY2024 trade and other payables comparative of 83,805,826 is **2,644,693 below the ledger** (86,450,519 on the draft's own presentation basis). | 2,644,693 | Reconcile and restate the 2024 payables comparative. |
| 37 | F-A3-013 | 17 | **Nil deferred tax** recognised against PPE of 370,953,337, while the same note discloses accelerated capital allowances of 362,069 (2025) and 1,301,903 (2024). Non-recognition is not an available policy choice under S29.15–29.16. There is also no deferred tax policy and no analysis of temporary differences. The ledger confirms the Deferred Tax account has never been used in the instance's history — so this is a real omission, not a transcription error. | **[non-monetary]** | Compute the temporary difference between carrying amount and tax base of PPE (and of the 6,210,558 doubtful debt provision and any tax losses), recognise the resulting deferred tax liability/asset, add the policy and the temporary-difference analysis, and restate the comparatives. |
| 38 | F-A2-005 | 7, 18 | Net PPE of 370,953,337 exceeds the ledger by 1,239,974, and the **gross cost and accumulated depreciation columns have no ledger support at all**: draft cost 561,842,858 against ledger 390,752,430 and asset-register 659,593,115; draft accumulated depreciation 190,889,521 against ledger 21,039,067. Three sources, three answers, over 53% of total assets. Held at HIGH on the evidence failure, not the difference. | 1,239,974 (columns unsupported by 171,090,428 / 169,850,454) | Reconcile Note 13 to the fixed asset register and to the ledger and disclose the reconciliation. The gross-up of 171,090,428 in both columns is unsupported by any accounting record inspected. |

---

## 3. Findings to resolve or explain (all MEDIUM — 48)

Ranked by monetary effect descending; non-monetary items follow, grouped by area.

| # | ID | Page | Issue | Effect (KES) | Required correction |
|---:|---|---:|---|---:|---|
| 39 | F-A5-016 | 16 | Finance cost of 7,898,826 on average debt of ~514m is not attributed between bank and shareholder debt: either the shareholder loans are interest-free or interest has not been recorded. | 395,663,090 | Establish the contractual interest terms of the 395,663,090. If interest-bearing, verify completeness of the 7,895,739 charge. Correct policy 2.4 to describe the borrowings actually held. |
| 40 | F-A1-012 | 20 | The collateral paragraph secures loans from two banks that hold none of the 107,635,142 of disclosed borrowings; 97.5% of the debt has no stated collateral. | 107,635,142 | Rewrite the collateral paragraph to name the lenders actually in the Note 18 analysis and state the carrying amount of PPE and inventory charged (S17.32(a)). |
| 41 | F-A5-019 | 16 | Motor vehicle running expenses of 26,186,640 are 92% of the caption "Sales and marketing costs". | 26,186,640 | Re-caption as distribution costs with motor vehicle running shown separately; analyse the 26,186,640 between fuel, repairs, insurance and hire; consider whether any element is capital or director private use requiring related party disclosure. |
| 42 | F-A5-029 | 20 | Trade payables rose 82% against a 59% rise in purchases; payable days moved 141 → 163, an excess of about 19,800,000. **UNVERIFIED.** | 19,390,725 | Disclose the ageing of trade payables and the liquidity risk position (S11.42). Perform purchases and inventory cut-off testing either side of 31 December 2025, a search for unrecorded liabilities, and supplier statement reconciliations. |
| 43 | F-A2-055 | 9 | Interest paid in the cash flow equals the accrued interest charge exactly in both years, which the ledger does not support given a 19.7m non-cash component. | 19,675,046 | Determine interest actually paid from the bank ledger and present the difference as a working capital or non-cash movement. |
| 44 | F-A2-036 | 7 | The current / non-current split of bank borrowings cannot be reproduced from the ledger. **UNVERIFIED.** | 14,812,908 | Obtain the loan agreements and amortisation schedules and disclose the maturity profile under S11.42. |
| 45 | F-A5-020 | 16 | Indirect salaries +176%, overtime +1,736%, advertising +359% — about 12,000,000 of unexplained movement against a reported profit of 12,552,336. **UNVERIFIED.** | 11,994,839 | Explain each movement in the Director's Report review of results. Obtain a payroll reconciliation from the payroll system to the ledger and test the overtime and indirect salary increases, including whether any part is director remuneration requiring S33.7 disclosure. |
| 46 | F-A5-017 | 15 | The entire 19,799,242 depreciation charge is allocated to cost of sales, including 6,411,497 on motor vehicles, computers and leasehold land whose running costs the draft puts in selling. | 6,411,497 | Allocate depreciation by function consistently with the related running costs, or present depreciation as a single line by nature. Restate the comparative on the same basis. |
| 47 | F-A2-041 | 20 | Abnormal debit balances of 32,821,207 netted inside trade payables, including a 5,342,129 supplier debit outstanding for a year. **UNVERIFIED** — account mapping never established; named in residual risk. | 5,342,129 | Gross up debit balances in creditors to other receivables; investigate the Gleneagle (USD) debit and the dormant Chester Insurance payable. |
| 48 | F-A2-003 | 15 | The Sales Invoice sub-ledger (463,596,195) does not agree to the sales GL accounts (458,930,415) in either year. **UNVERIFIED.** | 4,665,780 | Obtain and audit a reconciliation of Sales Invoice net totals to the 4.1.x accounts for both years. |
| 49 | F-A2-027 | 19 | Provision unchanged at 6,210,558 while gross receivables rose 49,893,420 (39%); stale balances persist, one with no movement for three years. | 2,077,000 | Obtain an aged receivables analysis at 31-Dec-2025 and a specific provision assessment; disclose the ageing under S11.41. |
| 50 | F-A2-011 | 7 | Total assets of 695,843,502 exceed the ledger by 1,508,233. | 1,508,233 | Reconcile total assets to the trial balance and correct the components identified. |
| 51 | F-A2-023 | 15 | 1,226,715 of sales present in the KRA iTax ledger but missing from the ERP were journalled in on 2026-07-16 **with the debit taken to cost of sales**. | 1,422,989 | Reclassify the debit from cost of sales to trade receivables and investigate why sales invoices exist in iTax but not in the ERP — a revenue completeness indicator, not a one-off. |
| 52 | F-A6-004 | 15 | The audit fee provision was **released**, not created: 1,132,000 debited to the provision and credited to cost of sales on 2026-07-29, while the 250,000 disclosed for FY2025 has no ledger entry at all. | 1,132,000 | Trace the 1,132,000 to the engagement letters and invoices it was raised against; present the release as a credit to administrative expenses or prior-period income rather than netting it in cost of sales; post or reverse the 250,000 so Note 6 agrees to the ledger. |
| 53 | F-A2-019 | 15 | Purchases of 334,742,354 in Note 4 is a derived plug with no ERP account behind it, computed off an opening inventory that is itself 1,121,797 wrong. **UNVERIFIED.** | 1,121,797 | Present purchases from a purchases / goods-received analysis reconciled to Purchase Invoices; correct the opening stock input. |
| 54 | F-A2-017 | 7, 19 | FY2024 inventory comparative is 1,121,796 below the ledger. | 1,121,796 | Restate the 2024 inventory comparative to 116,850,289 or explain the 1,121,796. |
| 55 | F-A2-030 | 19 | Cash at hand of 624,805 is net of **1,094,793 of overdrawn director-named petty cash floats**. | 1,094,793 | Reclassify overdrawn director floats to related party receivables and disclose under S33; disclose the Lakhman Lalji Patel credit card debit balance of 286,670 similarly. |
| 56 | F-A2-028 | 7 | FY2024 trade and other receivables comparative is 774,217 below the ledger, and the 272,578 related party line has been carried back into a year in which the balance did not exist. | 774,217 | Restate the 2024 receivables comparative and remove the 272,578 from the 2024 column. |
| 57 | F-A2-044 | 15 | FY2024 rental income disclosed as 260,000 against 845,000 in the ledger. | 585,000 | Restate the 2024 other income comparative and add the lessor disclosures required by S20. |
| 58 | F-A2-031 | 19 | FY2024 cash asset of 5,548,182 is 398,600 above the ledger (the 19,674,996 overdraft comparative is verified). | 398,600 | Reconcile and restate the 2024 cash comparative. |
| 59 | F-A5-032 | 20 | Negative balances presented inside trade and other payables — payroll liabilities (385,289) in 2025 and other payables (2,183,092) in 2024. Graded MEDIUM on judgement: classificatory within one caption, no effect on net assets or profit. | 385,289 | Reclassify debit balances to receivables and present payables gross. Investigate the nature of both debits. |
| 60 | F-A2-039 | 20 | Payroll related liabilities presented as (385,289) against a **net debit of 723,209** in the ledger; neither figure is a liability. | 337,920 | Reconcile every payroll and statutory deduction account to the December 2025 payroll and to the KRA / NSSF / SHA filings. |
| 61 | F-A1-009 | 18 | Leasehold land amortised at an undisclosed 1.28% in 2025 and at nil in 2024. | 335,550 | Add leasehold land to the rate table in policy 1.2 with its amortisation period or unexpired lease term; restate the 2024 comparative on the same basis or explain why no charge arose. |
| 62 | F-A1-008 | 18 | 2024 buildings depreciation of 5,863,272 exceeds the 2.5% straight-line policy rate by 335,400 on an asset base that did not move. | 335,400 | Restate the 2024 buildings charge to 5,527,872 and present leasehold land amortisation on its own line in both years, or explain the 335,400 in Note 13. |
| 63 | F-A2-042 | 15 | Auditor's remuneration of 250,000 has **no ledger entry**; every other component of administrative expenses reproduces to KES 1. | 250,000 | Accrue the 250,000 audit fee in the ERP or remove it from Note 6; also correct the release of the 1,132,000 prior-year provision from cost of sales (F-A6-004). |
| 64 | F-A2-049 | 17 | The 2024 tax current account of 4,204,204 reproduces exactly; the 2025 balance of 4,266,491 is 170,559 off on the same mapping. **UNVERIFIED.** | 170,559 | Provide the tax account reconciliation showing which ledger accounts comprise the 4,266,491. |
| 65 | F-A2-045 | 16 | The 2024 "impairment loss on intangible asset" of 150,000 is a **gain/loss on asset disposal** in the ledger; no intangible asset or policy exists anywhere. | 150,000 | Re-caption the 2024 comparative as a loss on disposal of PPE. This also removes the apparent need for an intangibles accounting policy. |
| 66 | F-A1-007 | all | **Systemic casting failure: 18 separate KES 1 differences** across every primary statement and eight notes, caused by a workbook carrying unrounded decimals displayed as whole shillings. No table in the draft is guaranteed to cast. | 18 (aggregate) | Round the source data to whole shillings once, at the trial balance, then re-cast and re-cross-cast every schedule. Do not patch individual totals — they will simply move. |
| 67 | F-A1-003 | 19 | Note 17 does not multiply: 25,000 shares × Kshs 1,000 par = 25,000,000, not the 100,000 stated (which agrees to the ledger). | 0 (24.9m disclosure discrepancy) | Restate Note 17 so that shares × par equals the disclosed amount for both authorised and issued lines, and agree the issued share count to the register of members and the CR12. |
| 68 | F-A3-040 | 15 | Revenue captioned as **plumbing services** although the principal activity is manufacturing tanks, and the revenue policy describes services. | 0 | Re-caption Note 3 to the actual revenue streams (sale of manufactured goods, services separately) consistently with the principal activity and policy 2.0. |
| 69 | F-A5-037 | 20 | Subsequent events asserted as at a report date that does not exist, seven months after the year end; framework cited as IAS 10. **UNVERIFIED.** | 0 | Fix the approval date, extend subsequent events procedures to that date, and correct the reference from IAS 10 to IFRS for SMEs Section 32. |
| 70 | F-A4-003 | 19 | Note 14 presents the inventory **total** as a third category called "Merchandise goods", so the note as printed sums to 270,743,664 against a balance sheet figure of 135,371,832. | — | Relabel the 135,371,832 / 115,728,493 line as the note total (or insert a separate total line), and disclose the genuine merchandise-goods balance if one exists. |
| 71 | F-A3-005 | 4 | First-year appointment implies ISA 510 opening balances and ISA 710 predecessor-auditor reporting, neither testable while the report is absent. **UNVERIFIED.** | — | Confirm whether FY2024 was audited and by whom; ensure the report carries the ISA 710.13 Other Matter paragraph (or ISA 710.14 disclosure if the comparatives were unaudited). |
| 72 | F-A3-006 | 4 | The **small companies regime** claimed under s.624(3) cannot be sustained by an entity with turnover 464,525,260 and a balance sheet total of 695,843,502. **UNVERIFIED** — thresholds not sourced to the Act; the conclusion holds on any plausible threshold, and the same report records a statutory audit under s.719(2) and presents a full disclosure set. | — | Delete the small companies regime claim and the s.624(3) citation, and prepare the directors' report to the full statutory content requirements. |
| 73 | F-A3-008 | 4 | No business review, principal risks or key performance indicators in the Director's Report. **UNVERIFIED** (contingent on F-A3-006). | — | Add a business review covering development and performance during the year, the position at the year end and the principal risks and uncertainties, including dependence on shareholder funding. |
| 74 | F-A3-012 | 20 | Controlling party not identified. S33.5. **UNVERIFIED.** | — | Disclose the name of the controlling party, or state that there is no single controlling party, in the related party note. |
| 75 | F-A3-025 | 14 | Risk management disclosure covers only currency and interest rate risk — **credit and liquidity risk omitted**, against receivables of 177.2m with a static provision and current liabilities of 177.9m. | — | Extend policy 2.4 to describe exposure to and management of credit risk (concentration; basis of the doubtful debt provision) and liquidity risk (how obligations will be met). |
| 76 | F-A3-026 | 14 | Policy asserts **currency hedging** but no hedging instrument, hedge accounting policy or derivative appears anywhere. | — | Delete the hedging reference, or, if forward contracts exist, recognise and disclose them under Sections 11 and 12. |
| 77 | F-A3-027 | 14 | The assertion that all borrowings are at fixed rates is unsupported and untestable from the notes. **UNVERIFIED.** | — | Disclose the actual interest rate basis for each facility and delete or amend the fixed-rate assertion if any facility is variable. |
| 78 | F-A3-032 | 12 | No disclosure of the carrying amounts of each category of financial asset and financial liability; the category labels used are not those of the framework. | — | Add a financial instruments note showing total financial assets at amortised cost and total financial liabilities at amortised cost at each reporting date. |
| 79 | F-A3-036 | 10 | The compliance statement claims adherence to **IFRIC interpretations**, which are not part of the IFRS for SMEs, weakening the explicit and unreserved S3.3 statement. | — | Amend policy 1 to state compliance with the IFRS for SMEs Accounting Standards as issued by the IASB and the Kenyan Companies Act 2015, and delete the IFRIC reference. |
| 80 | F-A3-039 | 14 | The revenue policy states the **services** criterion and omits the two principal sale-of-goods recognition criteria, including transfer of risks and rewards. | — | Rewrite policy 2.0 to state the five S23.10 conditions for the sale of goods, adding a separate S23.14 services policy only if services revenue exists. |
| 81 | F-A3-044 | 20 | Beneficiary of the guarantees is not identified — possible undisclosed related party guarantee. **UNVERIFIED.** | — | State whose obligations the guarantees and letter of credit support; if any beneficiary is a related party, disclose under S33.9. |
| 82 | F-A3-045 | 20 | Note 23 asserts comparatives "have been adjusted" with no nature, amount or reason. | — | Either delete Note 23 if nothing was reclassified, or state the nature, amount and reason for each reclassification (and see F-A6-003, which requires full retrospective restatement). |
| 83 | F-A3-046 | 15 | No general information note — domicile, legal form, registered office and nature of operations are not in the notes. This is why the notes begin at 3. | — | Insert a Note 1 "General information" and renumber the notes from 1. |
| 84 | F-A3-053 | 4 | Approval and integral-part statements refer to **pages that do not exist** ("pages 7 to 24"); three different page ranges are given for the same content. | — | Correct all approval and integral-part cross-references to the actual page range once the auditor's report is inserted and the document repaginated. |
| 85 | F-A3-054 | 4 | Directors who held office during the year are not named, and the report is written in the singular for a three-director board. | — | Name all persons who were directors at any time during FY2025 with any appointment/resignation dates, and correct the singular references throughout the report and the responsibility statement. |
| 86 | F-A3-062 | 10 | Estimation uncertainty disclosures give no assumptions, ranges or sensitivities, at a point where the receivables provision is static against a 39% increase in the gross balance. | — | Expand the disclosure to state the basis of the doubtful debt provision, the assumptions applied, and why no additional provision was considered necessary in FY2025. |

---

## 4. Minor and presentational (LOW 19 · INFO 32 — condensed)

### 4.1 LOW — text and presentation fixes (19)

| Group | IDs | Substance and fix |
|---|---|---|
| **Unresolved placeholders and signature blocks** | F-A3-061 (p3), F-A3-052 (p5) | `XXXXXX Branch` for I & M Bank on the corporate information page — insert the branch name and re-run a placeholder sweep across the whole document. One signature line presented for two named directors — standardise all three approval blocks so each named signatory has a line. |
| **Primary statement captions and casting** | F-A1-006 (p7), F-A4-034 (p7), F-A3-057 (p6), F-A3-058 (p6) | The balance sheet is out by KES 1 (695,843,501 computed against 695,843,502 printed — the printed total is typed, not summed); the caption "Retained earnings (Changes in Equity)" carries a spreadsheet cross-reference; the OCI line refers to a revaluation reserve inconsistent with the stated cost model; P&L captions are inaccurate and the expense analysis mixes function and nature. Fix all four; the KES 1 is a symptom of F-A1-007 and must be fixed at source, not patched. |
| **Note numbering and cross-references** | F-A3-047 (p15), F-A4-044 (p20) | Notes begin at 3 and collide with the separately numbered policies — renumber to a single sequence. Note 19 heading, line item and balance-sheet caption use three different names for the same balance — standardise on "Shareholders' loans". |
| **Internal disagreements of small amount** | F-A1-013 (p9), F-A1-014 (p17), F-A4-019 (p17), F-A2-047 (p17) | 2024 depreciation disagrees between Note 13 (18,363,622) and Note 4 / cash flow (18,363,772) by 150; the 2025 tax reconciliation foots to 4,670 against a stated 4,669 and the profit figures sit on the tax-rate row; the tax asset is bracketed in Note 12(ii) but positive on the face; the 4,669 current tax charge is not recorded in the ledger at all. |
| **Policy gaps of small effect** | F-A3-059 (p19) | Bank overdrafts included in cash and cash equivalents without a supporting policy — extend the policy to say overdrafts repayable on demand and integral to cash management are a component. |
| **Open points carried at LOW pending source** | F-A3-063 (p15), F-A3-055 (p16), F-A5-038 (p15), F-A3-060 (p20), F-A2-046 (p16), F-A2-032 (p19) | Donations of 340,000 and average employee numbers — both requirements were inferred from the UK model, not sourced to the Kenyan Act, so both are carried as questions (section 5). Audit fee of 250,000 for a 695.8m balance sheet raises an ISQM 1 / ISA 220 resourcing question for the engagement partner. Note 24's blanket fair value assertion over 503m of debt is unsupported — delete or state the basis. The 2024 realised/unrealised FX split (35,138) cannot be reproduced. 98 duplicate bank transaction groups totalling 10,890,509 need review for double posting. |

### 4.2 INFO — tested clean, and matters recorded for the file (32)

| Group | IDs | Substance |
|---|---|---|
| **Primary statements that foot and cross-cast** | F-A1-018, F-A1-020, F-A1-021, F-A1-022 | The 2025 P&L column, all SOFP sub-totals and every line-to-note agreement, the SOCE both ways in both years, and the cash flow's working capital, tax, depreciation and capex reconciliations to the notes — all clean. |
| **Notes that foot and agree to the face** | F-A1-024, F-A1-026, F-A1-028, F-A1-030, F-A1-031, F-A1-032, F-A1-033, F-A1-040, F-A1-041, F-A1-036 | Notes 3, 5, 7, 9, 10, 11, 12(ii), 19 and 20 all foot in both years and tie onward; depreciation recomputed against three of the four policy rates agrees exactly on the 2025 basis. |
| **Balances that reproduce from the ledger** | F-A2-002, F-A2-007, F-A2-014, F-A2-025, F-A2-029, F-A2-033, F-A2-034, F-A2-038, F-A2-043, F-A2-051, F-A2-053 | FY2024 revenue; PPE additions 12,479,615; share capital 100,000; every component of trade and other receivables; cash and cash equivalents 8,046,776; bank borrowings 107,635,142 and all three lender balances; shareholders' loans 395,663,090 to within KES 1; payables to within 29,786; Notes 5–11 expense and income detail to within 1,321; nil dividends; and revenue cut-off at 31 December 2025 shows no evidence of manipulation. **These are the parts of the draft that are right, and they matter: the balance sheet captions largely agree to the ledger — it is the profit, the comparatives, the inventory analysis and the disclosures that do not.** Three carry riders: reclassify an 8,345 IPF loan debit out of cash at bank (F-A2-029); "deposits and prepayments" includes a 1,400,059 debit sitting in a liability account (F-A2-025); Stock Received But Not Billed carries an abnormal 27,679,078 debit netted against trade payables (F-A2-038). |
| **Requirements tested and found not to apply / satisfied** | F-A3-042, F-A3-064, F-A3-056, F-A3-004 | Segment reporting is not required under the IFRS for SMEs; a set of disclosure-checklist items was tested without exception; the relevant-audit-information statement is present in the required form (only the singular needs correcting); key audit matters are not mandatory for this entity, but the ISA 701 decision cannot be inspected while the report is absent. |
| **Data hygiene and control matters for the file** | F-A2-056, F-A5-039, F-A1-042 | **FY2025 is not locked.** The extract window holds 49,477 cancelled GL rows (1.34× the live population by value) and 91,818 post-period rows running to 2026-09-18; any further backdated journal will change the audited numbers. Close and lock FY2025 once the figures are agreed. Materiality is not documented anywhere — the engagement team must document the ISA 320.14 benchmark, percentage, rationale and performance materiality (the 2,300,000 used here is **ASSUMED**). Notes 21–25 and the OCI line contain no figures capable of being footed. |

---

## 5. Could not be verified

This section is mandatory and is not empty. It has two parts: the 24 findings whose verdict is UNVERIFIED, and the 14 register claims never closed. They overlap; overlaps are cross-referenced rather than repeated.

### 5.1 Findings carried as UNVERIFIED (24)

| ID | Sev | Why it could not be verified | Evidence that would close it |
|---|---|---|---|
| F-A3-024 | HIGH | Whether the 395,663,090 of shareholder loans is repayable on demand turns on documents outside the ERP. | The shareholder loan agreements; any signed subordination or non-recall undertaking dated before the reporting date. |
| F-A5-029 | MED | Payable-days analysis rests on a derived purchases figure (F-A2-019) that is itself a plug; no supplier-level ageing exists in the material inspected. | Aged creditors listing at 31-Dec-2025; supplier statements for the ten largest balances; purchases cut-off testing either side of the year end. |
| F-A2-036 | MED | The current / non-current split of bank borrowings is not derivable from the ledger — the maturity analysis sits outside the accounting records. | Loan agreements and amortisation schedules supporting a current portion of 17,533,968. |
| F-A5-020 | MED | The +176% indirect salaries, +1,736% overtime and +359% advertising movements are ledger-verified as to amount but were never explained; CR-115 was one of seven ERP-testable claims not reached. | Payroll system reconciliation to the ledger; headcount movement; the composition of 2,406,254 of overtime; confirmation whether any part relates to the three directors. |
| F-A2-003 | MED | The 4,665,780 Sales Invoice-to-GL gap was identified but the reconciling population was never established. | A voucher-level reconciliation of `tabSales Invoice` to accounts 4.1.01/4.1.02 by month, with returns separated (see residual risk 2). |
| F-A2-041 | MED | 32,821,207 of abnormal debit balances inside trade payables: the account mapping behind "Other payables 6,508,801" was never established, so the figure is untested. Held at MEDIUM rather than inflated to HIGH on an untested number. | The account listing behind Other payables; the Gleneagle (USD) and Chester Insurance account histories. |
| F-A2-019 | MED | Purchases of 334,742,354 is a balancing figure with no ERP account behind it; the FY2025 Purchase Invoice population of 405,238,203 was never split between inventory and expense. | A purchases / goods-received analysis reconciled to `tabPurchase Invoice`, with the inventory/expense split. |
| F-A2-049 | MED | Two defensible account mappings for the tax current account give 4,437,050 and 7,226 against a disclosed 4,266,491; the ambiguity was not resolved (CR-029/030/136/137 not reached). | The entity's tax account reconciliation naming the constituent ledger accounts; the voucher for the 66,956 payment. |
| F-A3-005 | MED | Whether ISA 510 / ISA 710 requirements are met cannot be assessed while the auditor's report is absent. | The prior-year signed financial statements and audit report; the predecessor auditor's identity and opinion. |
| F-A3-006 | MED | The s.624 monetary thresholds were not sourced to the Act or a legal notice; the finding was converted from CONTRADICTED to a question under the Challenger's assumption rule. | The text of s.624 of the Companies Act 2015 as in force for periods ending 31 December 2025, including any Gazette amendment. (The claim fails on turnover alone under any threshold yet prescribed.) |
| F-A3-008 | MED | Contingent on F-A3-006; whether s.655 imposes the business review on all non-small companies was not sourced. | The text of s.655 and any size qualification within it. |
| F-A3-012 | MED | Shareholding and control were not established — the ledger shows two share capital accounts (Devshi 43,000, Lakhman 57,000) but the register of members was not inspected. | CR12 / register of members; confirmation whether any one shareholder controls the company. |
| F-A3-027 | MED | The fixed-rate assertion cannot be corroborated from the notes, and no facility agreement was inspected. | The GT Bank, KCB, M Oriental and shareholder facility agreements. |
| F-A3-044 | MED | The beneficiary of the I & M Bank guarantees is not stated anywhere. | The guarantee and letter of credit documents naming the principal obligor. |
| F-A5-037 | MED | Subsequent events cannot be evaluated against a report date that is blank, seven months after the year end. | A dated board approval; subsequent events procedures extended to that date; management representations on facilities, shareholder demands and customer losses since 1 January 2026. |
| F-A3-063 | LOW | The donations disclosure requirement was inferred from the UK model, not sourced to the Kenyan Act. | The Companies Act 2015 directors'-report content requirements and any donations threshold. |
| F-A5-038 | LOW | Whether 250,000 buys a sufficient audit of a 695.8m balance sheet is an engagement-level question outside the draft. | The engagement letter, fee basis, budgeted hours, and whether inventory count attendance was in scope. |
| F-A2-046 | LOW | The 2024 realised / unrealised exchange split (difference 35,138) could not be reproduced from the ledger; CR-015 was not reached. | The year-end retranslation working supporting the split. |
| F-A3-055 | LOW | The average-employees requirement was inferred rather than sourced. | The relevant Companies Act 2015 section reference, if any. |
| F-A2-032 | LOW | 98 duplicate bank transaction groups totalling 10,890,509 were identified; whether any produced a double GL posting was not tested. | A review of the 98 groups for non-blank reference numbers and for a linked Payment Entry. |
| F-A3-060 | LOW | The Note 24 fair value assertion has no stated basis and covers instruments none of which is measured at fair value. | The directors' basis for the assertion, or deletion of the note. |
| F-A3-004 | INFO | The ISA 701 decision cannot be inspected because the auditor's report is absent. | The engagement letter and the report itself. |
| F-A5-039 | INFO | No materiality is documented anywhere in the draft or accompanying it; the 2,300,000 used throughout this review is **ASSUMED**. | The engagement team's ISA 320 materiality memorandum. |
| F-A1-042 | INFO | Notes 21–25 and the OCI line contain no figures capable of being footed. | The guarantee and letter of credit amounts, and the comparative restatement detail. |

### 5.2 Register claims never closed (14)

Nine are ERP-testable and were simply not reached before the query budget was closed; five are narrative or static data with no independent source available in this review.

| Claim | Page | Anchor | Why unverified | What would close it |
|---|---:|---|---|---|
| CR-015 | 6 | `foreign exchange gain 10 86,358` (FY2025) | ERP-testable, **not reached**. A nil year-end retranslation difference after 7,983,354 the previous year suggests the retranslation was not performed. | GL query over the exchange gain/loss accounts for FY2025, plus the year-end retranslation working. |
| CR-029 | 7 | `Tax current account 12 (ii) 4,266,491` | ERP-testable, **not reached**; mapping ambiguous (see F-A2-049). | The entity's tax account reconciliation; a GL query on the tax receivable/payable accounts at 31-Dec-2025. |
| CR-030 | 7 | `4,204,204 tax current account` (2024) | Same mapping question; the 2024 figure reproduces exactly, which is what makes the 2025 difference notable. | As CR-029. |
| CR-136 | 17 | `Balance as at year end (4,266,491)` | ERP-testable, **not reached**. | As CR-029. |
| CR-137 | 17 | `Payment during the period (66,956)` | ERP-testable, **not reached** — the budget closed before the payment was traced to a voucher. | The voucher for the 66,956 tax payment. |
| CR-115 | 16 | `Salaries and wages 13,129,277` | ERP-testable, **not reached**; the +176% movement is ledger-verified as to amount but unexplained. | Payroll reconciliation and headcount analysis (see F-A5-020). |
| CR-178 | 20 | `Other payables 6,508,801` | ERP-testable, **not reached**; no combination of ledger accounts reproduces the figure, though payables reconcile in aggregate to within 29,786. | The account listing behind Other payables. |
| CR-072 | 9 | `Increase in trade and other payables 20 76,594,397` | Not ERP-testable as posed; the movement is arithmetically correct but its cause (genuine credit stretch versus cut-off error) was not established. | Aged creditors listing; purchases and inventory cut-off testing; supplier statement reconciliations. |
| CR-123 | 16 | `The above net foreign exchange losses comprises` | Narrative; describes gains as losses, and the underlying retranslation was not tested (see CR-015). | The retranslation working and a corrected caption. |
| CR-186 | 20 | `no material difference between the fair value and carrying value` | Blanket assertion over 395.7m of shareholder loans with no supporting basis; recorded untestable rather than clean. | The directors' basis for the assertion, or deletion of Note 24. |
| CR-195 | 3 | `Tax reference number P051185604T` | Static corporate datum with no independent source in the draft or the ERP. | The KRA PIN certificate. |
| CR-201 | 4 | `The director is not aware of any other material event` | Narrative assertion by a single director for a three-director board, as at a report date that is blank. | A dated board approval and management representations covering the period to that date. |
| CR-202 | 4 | `adequate financial resources to continue in operation` | Going concern assertion; the conditions that drive an ISA 570 decision are present on the face (gearing 20.6×) but the auditor's conclusion is absent from the document. | The directors' going concern assessment and cash flow forecast; the auditor's report. |
| CR-206 | 5 | `not aware of any material uncertainties related to events` | Same assertion in the responsibility statement. | As CR-202. |

---

## 6. Open questions for management

Fifty-six findings carry an open question. The following are the ones that must be answered before the draft can be corrected; the remainder are drafting choices already covered by the required corrections in sections 2–4.

### To the directors

| # | Question | Source | Why it matters |
|---:|---|---|---|
| 1 | Are there written agreements fixing repayment of the 395,663,090 of shareholder loans more than twelve months after 31 December 2025, and is there a signed subordination or non-recall undertaking? | F-A3-024 | Determines whether the entity has net current assets of 146,955,974 or **net current liabilities of 248,707,116** — and therefore the going concern conclusion. |
| 2 | Between 1 January 2026 and the date of approval, have any facilities been called, renegotiated or defaulted on, has any shareholder demanded repayment, and have there been material customer losses? | F-A5-037, CR-201 | A seven-month unexamined window in an entity geared 20.6×. |
| 3 | Do the three named directors hold the shares, and does any one of them control the company? | F-A3-012, CR-195 | S33.5 requires the controlling party to be named; no related party note exists at all. |
| 4 | Are the I & M Bank guarantees and the Consolidated Bank letter of credit given for the company's own obligations, or for those of a director, shareholder or connected entity — and what are the limits and drawn amounts? | F-A3-043, F-A3-044, F-A1-042 | Two contingent liabilities are asserted as "Kshs XXXX"; if a beneficiary is related, S33.9 disclosure is engaged. |
| 5 | Were the FY2024 financial statements audited, by whom, and does a signed prior-year set exist against which the comparative column can be agreed? | F-A6-003, F-A3-005 | Determines whether the comparative column is a restatement or an unaudited reconstruction, and drives ISA 510 / ISA 710. |
| 6 | Were there any changes in the board during FY2025 or up to the date of the report? | F-A3-054 | Statutory content of the directors' report. |
| 7 | Have the land and buildings carrying amounts of 98,165,513 and 178,198,601 ever been revalued? | F-A3-057 | The OCI line refers to a revaluation reserve against a stated cost model. |

### To the finance function

| # | Question | Source | Why it matters |
|---:|---|---|---|
| 8 | What does journal ACC-JV-2024-06122 — 65,423,799, posted 2022-12-31, no narrative — represent, and what was its credit side? | F-A2-015 | It is 93% of the "Materials" inventory of 70,423,799, the largest unsupported balance in the accounts. |
| 9 | Do the 22 warehouses map cleanly to raw materials / WIP / finished goods, and does a 31 December 2025 count sheet exist for IsinyaFG and MsaFG? | F-A6-002 | Without it, neither Note 14 caption can be rebuilt and inventory existence is untested. |
| 10 | Which 2024 expense account carries the 6,210,558 bad debt charge Note 15 says was recognised in profit or loss — and if none does, was the provision raised through equity or netted against revenue? | F-A5-007 | The amount exceeds the whole of the reported 2024 profit. |
| 11 | Why was 23,130,256 removed from cost of sales, and 4,654,955 of 2024 errors added to it, by journals created between 16 and 31 July 2026 and backdated to 31 December 2025? Who authorised each? | F-A2-024, F-A2-022, F-A2-021, F-A2-020, F-A6-004 | Four of the five largest late journals move cost of sales. This is a management-override question under ISA 240, not a presentation question. |
| 12 | Why is 84% of the fixed asset register (552,072,835) configured with `calculate_depreciation = 0`, and will the 18,860,777 depreciation journal be posted or the Note 13 charge withdrawn? | F-A2-004, F-A2-009 | The single largest driver of the profit difference; the two positions cannot both stand. |
| 13 | What rate of interest, if any, do the shareholder loans carry, and is any of the 7,895,739 finance charge attributable to them? | F-A5-016, F-A3-027, F-A1-032 | A 1.6% implied rate across 503.3m of debt is below any Kenyan market rate. |
| 14 | What accounts make up "Other payables 6,508,801", and what are the 32,821,207 of debit balances netted inside trade payables — including the 5,342,129 Gleneagle (USD) debit outstanding for a year? | F-A2-041, CR-178 | Nineteen times performance materiality, untested. |
| 15 | Which vouchers cause the 4,665,780 FY2025 gap between the Sales Invoice sub-ledger and the sales GL accounts, and how many further iTax-only invoices exist? | F-A2-003, F-A2-023 | Revenue completeness: the entity itself found 1,226,715 of sales in iTax and missing from the ERP. |
| 16 | What is the aged profile of the 178,968,808 of gross receivables, and on what basis was the 6,210,558 provision left unchanged while the book grew 39%? | F-A2-027, F-A3-062 | The provision is the draft's own named source of estimation uncertainty. |
| 17 | How many indirect staff were added in 2025, what drove 2,406,254 of overtime against 131,041, and does any part of the 8,364,762 increase in indirect salaries relate to the three directors? | F-A5-020, CR-115 | About 12,000,000 of unexplained movement against a reported profit of 12,552,336; potential undisclosed KMP remuneration. |
| 18 | What does the 26,186,640 of motor vehicle running expenses consist of, and does any part relate to vehicles not owned by the company or to director private use? | F-A5-019 | 92% of a caption called "Sales and marketing costs". |
| 19 | What capital allowances were claimed in the FY2025 return, what specifically is the 4,108,063 of "income not subject to tax", and can the filed or draft KRA self-assessment be produced? | F-A6-001, F-A5-011, F-A1-002 | The reconciling item eliminates 99.96% of the tax charge and has no counterpart in any income disclosed. |
| 20 | Has a deferred tax computation been prepared at all, and what is the tax written-down value of PPE at both dates? | F-A3-013 | Nil deferred tax against 370,953,337 of PPE with accelerated allowances disclosed in the same note. |
| 21 | On what balance did the 2024 unrealised exchange gain of 7,983,354 arise — foreign-currency borrowings, or trade balances already in the working capital lines? | F-A1-004 | Determines whether correcting the cash flow creates a double count; the 2024 operating cash flow swings from +7,488,171 to (495,183). |
| 22 | Which depreciation convention does the company intend for additions, and what is the unexpired term of the leasehold land? | F-A1-005, F-A1-009 | The basis changed between years, adding 3,117,301 to the 2025 charge. |
| 23 | Does the 1,132,000 audit fee provision released to cost of sales relate to the predecessor auditor's FY2024 fee? | F-A6-004, F-A2-042 | The Companies Act auditor's-remuneration disclosure is unsupported in both directions. |
| 24 | Is the par value Kshs 1,000 with 100 shares issued, or a lower par with 25,000 shares issued? | F-A1-003, F-A2-014 | Note 17 does not multiply; the ledger says 100,000. |
| 25 | Does the company enter into forward foreign exchange contracts, and does it have a plumbing services revenue line at all? | F-A3-026, F-A3-040 | Two policy/caption assertions that the rest of the document contradicts. |

### To the engagement partner

| # | Question | Source | Why it matters |
|---:|---|---|---|
| 26 | Is the Independent Auditor's Report omitted because it is not yet drafted, or was it dropped in PDF assembly — and which version of the document was intended for review? | F-A3-001 | Determines whether this review can be completed at all over pp.5–6. Nothing in ISA 700/701/705/706/570/710/720 has been reviewed. |
| 27 | What materiality, performance materiality and clearly trivial threshold were set for this engagement, on what benchmark, and was the benchmark revisited when equity was found to be 4.6% of total assets? | F-A5-039 | Every severity in this memo is calibrated to an **ASSUMED** 2,300,000. Lowering it raises the HIGH count. |
| 28 | Does the 250,000 fee cover the statutory audit alone, what hours were budgeted, and was attendance at the 31 December 2025 inventory count within scope? | F-A5-038 | ISQM 1 / ISA 220 resourcing, against a 695,843,502 balance sheet whose largest inventory line has no count behind it. |
| 29 | Given four of the five largest late journals move cost of sales and FY2025 is not locked, has a fraud risk assessment under ISA 240 been documented, and will the period be locked before the report is dated? | F-A2-024, F-A2-056 | Any further backdated journal changes the audited numbers. |
| 30 | Confirm against the Companies Act 2015 and the applicable edition of the IFRS for SMEs: the s.624 small-company thresholds, the s.655 business review, directors' remuneration, average employee numbers, donations disclosure, and the Section 20 and S3.24 paragraph references used in this memo. | F-A3-006, F-A3-008, F-A3-010, F-A3-055, F-A3-063, F-A3-020, F-A3-046 | Six findings rest on requirements inferred rather than sourced; the Challenger converted each to a question rather than killing it. |

---

## 7. Coverage

The table below is the pre-computed coverage table, reproduced as-is.

| Area | Claims | Verified | Contradicted | Unverified | Findings | of which HIGH |
|---|---:|---:|---:|---:|---:|---:|
| Front matter | 3 | 1 | 2 | 0 | 1 | 1 |
| Corporate information | 6 | 4 | 1 | 1 | 1 |  |
| Director's report | 8 | 1 | 5 | 2 | 8 | 1 |
| Directors' responsibilities | 3 | 0 | 2 | 1 | 1 |  |
| P&L (face) | 26 | 4 | 21 | 1 | 10 | 5 |
| Balance sheet (face) | 33 | 4 | 27 | 2 | 13 | 5 |
| Equity statement | 6 | 2 | 4 | 0 | 2 | 1 |
| Cash flow statement | 19 | 6 | 12 | 1 | 5 | 2 |
| Accounting policies | 13 | 1 | 12 | 0 | 9 | 1 |
| Revenue | 1 | 0 | 1 | 0 | 6 |  |
| Cost of sales | 7 | 0 | 7 | 0 | 2 |  |
| Other income | 3 | 2 | 1 | 0 | 2 |  |
| Admin expenses | 6 | 0 | 6 | 0 | 4 |  |
| Staff costs | 6 | 2 | 3 | 1 | 4 | 1 |
| Establishment | 2 | 0 | 2 | 0 | 1 |  |
| Sales & marketing | 2 | 0 | 2 | 0 | 2 |  |
| Foreign exchange | 3 | 1 | 1 | 1 | 2 |  |
| Finance costs | 2 | 1 | 1 | 0 | 3 | 1 |
| Taxation | 10 | 0 | 8 | 2 | 8 | 3 |
| Property, plant & equipment | 11 | 0 | 11 | 0 | 6 | 3 |
| Inventory | 4 | 0 | 4 | 0 | 3 | 2 |
| Receivables | 7 | 0 | 7 | 0 | 4 | 2 |
| Cash & bank | 3 | 0 | 3 | 0 | 5 |  |
| Share capital | 2 | 0 | 2 | 0 | 2 |  |
| Borrowings | 8 | 1 | 7 | 0 | 5 | 3 |
| Shareholder loans | 2 | 0 | 2 | 0 | 5 | 1 |
| Payables | 6 | 1 | 4 | 1 | 7 | 1 |
| Commitments | 1 | 0 | 1 | 0 | 1 | 1 |
| Contingencies | 3 | 0 | 3 | 0 | 2 | 1 |
| Comparatives | 1 | 0 | 1 | 0 | 3 | 2 |
| Fair value | 1 | 0 | 0 | 1 | 1 |  |
| Subsequent events | 1 | 0 | 1 | 0 | 1 |  |
| Notes (general) | 1 | 1 | 0 | 0 | 2 |  |
| **Total** | **210** | **32** | **164** | **14** | **137** | **38** |

### ERP query census

**21 of the 40-call `standard` budget used; 19 unused. All calls `run_database_query`, SELECT only. Zero write operations.**

| Caller | Calls | Purpose |
|---|---:|---|
| Orchestrator — Phase 0 (scoping) | 2 | Confirm the ERP company string; establish ledger coverage and cut-off risk. |
| A2 — Phase 2 (the sweep) | 17 | Two-year trial balance by account; batched scalar tests; stock ledger by warehouse; fixed asset register; bank reconciliation and duplicates; composition of the Stock Variances account; related-party trading scan; December-2025 journals with creation timestamps; open purchase orders; GL lines of the five late journals; FY2025 postings created on or after 1 June 2026; docstatus/cancellation census; customer balances; deferred tax / dividend / income tax accounts; supplier balances; revenue cut-off; post-period credit notes. |
| Orchestrator — Phase 3 (arbitration) | 2 | Independent re-derivation of the FY2025 ledger result from source, and of depreciation and the audit fee in both years, to arbitrate A2's central reconciliation (F-A2-009). |
| **Total** | **21** | |

Standing filters applied on every ledger query: `is_cancelled = 0`, `docstatus = 1`, `company = 'Astral Industries Limited'`, explicit `posting_date` bounds. Two data traps were confirmed live and would have corrupted every figure in this review if unfiltered: 49,477 cancelled GL rows carrying 1.34× the live population by value, and 91,818 post-period rows running to 18 September 2026. The `Trident_erp` connector present in the session was never touched — it is a different entity and outside scope, notwithstanding that Trident Plumbers Ltd emerged as a related party of this one.

### What was NOT reviewed, and why

- **The Independent Auditor's Report was not reviewed, because it is not in the document.** It is indexed at printed pages 5–6 and physically absent. No opinion, basis for opinion, going concern section, other information section, responsibilities section, engagement partner name, signature, place or date exists to inspect. Nothing under ISA 700, 701, 705, 706, 570, 710 or 720 has been tested and none of it may be recorded as satisfactory. This is a scope limitation over the whole of the report section of the deliverable.
- **Seven ERP-testable claims were never reached** before the query budget was closed: CR-015 (FX retranslation), CR-029, CR-030, CR-136 and CR-137 (tax current account mapping and the 66,956 payment), CR-115 (indirect salaries +176%) and CR-178 (other payables 6,508,801). Nineteen calls of the budget remained unused; these seven are the first candidates for them.
- **No source vouchers were traced.** Engagement depth was `standard`, not `deep`. No invoice, contract, bank statement, loan agreement, guarantee, board minute, payroll record or KRA return was inspected. Every ledger figure in this memo comes from the GL, the sub-ledgers or the registers inside the ERP — never from the document behind the entry.
- **No confirmations were obtained.** No bank, lender, customer, supplier, related-party or legal confirmations were sought or received.
- **No physical inspection occurred.** No inventory count was attended or observed, and no property, plant or equipment was inspected. This matters directly: the largest single unsupported balance in the accounts is a 70,423,799 inventory line with no count behind it.
- **No enquiry of management was possible.** This is a document-and-records review. Every question in section 6 is unanswered. Where a finding turns on management's intention or on a document outside the ERP, it is carried as UNVERIFIED in section 5, not resolved.
- **The FY2023 opening position was not tested.** Equity at 31 December 2023 is derived by rolling back the FY2024 ledger result (giving negative 877,463 against a disclosed 14,117,890) and has not been tested directly. In a first-year engagement this is an ISA 510 opening balances matter that the absent auditor's report cannot address.
- **No analytical work was performed on the FY2026 period** despite the ledger running to 18 September 2026, other than to identify FY2025 postings created after 1 June 2026.

---

## 8. Residual risk

The Challenger's three most likely locations of an undetected material misstatement, reproduced verbatim from the challenge log.

> **Basis:** 17 of 30 permitted ERP queries were used, so 13 remain. Seven ERP-testable claims were never reached — **CR-015** (FX retranslation), **CR-029 / CR-030 / CR-136 / CR-137** (tax current account mapping and the 66,956 payment), **CR-115** (indirect salaries +176%) and **CR-178** (other payables 6,508,801). The three areas below are ranked by exposure × absence of testing, not by suspicion.

*[Lead reviewer note: A6's basis line counts A2's sweep budget only. The engagement-level census in section 7 is the authoritative one — 21 of 40 calls used, 19 unused. The seven unreached claims are the same seven in both counts.]*

### 1. Purchases, cost of sales cut-off and the goods-received-not-invoiced position — exposure roughly 20m to 70m

**Why.** "Purchases" of 334,742,354 in Note 4 is a derived plug with no ERP account behind it (F-A2-019), computed off an opening inventory that is itself 1,121,796 wrong. The Purchase Invoice sub-ledger for FY2025 is 405,238,203 (A2 Query 2) and no one reconciled it to anything. Trade payables rose 82% against 59% purchase growth (F-A5-029). 65 purchase orders were open at the year end with 20,975,578 undelivered (F-A2-050), and 23,130,256 was removed from cost of sales by journals created after 1 June 2026 (F-A2-024). Cut-off was tested on **revenue** (Queries 16 and 17, clean) and never on **purchases** — the far larger risk given that every post-year-end journal found so far moved cost of sales.

**Test.** Two queries against `tabPurchase Invoice` and `tabPurchase Receipt`:

```sql
-- (a) late-created and boundary purchase invoices, Nov-2025 to Feb-2026
SELECT DATE_FORMAT(pi.posting_date,'%Y-%m') AS ym, COUNT(*) AS n,
       SUM(pi.base_net_total) AS net,
       SUM(CASE WHEN pi.creation > '2026-01-31' THEN pi.base_net_total ELSE 0 END) AS created_late,
       SUM(CASE WHEN pi.is_return=1 THEN pi.base_net_total ELSE 0 END) AS debit_notes
FROM `tabPurchase Invoice` pi
WHERE pi.company='Astral Industries Limited' AND pi.docstatus=1
  AND pi.posting_date BETWEEN '2025-11-01' AND '2026-02-28'
GROUP BY ym ORDER BY ym;

-- (b) goods received not invoiced at 31-Dec-2025 (the classic understated-payable)
SELECT COUNT(*) AS n, SUM(pr.base_grand_total*(100-pr.per_billed)/100) AS grni
FROM `tabPurchase Receipt` pr
WHERE pr.company='Astral Industries Limited' AND pr.docstatus=1
  AND pr.posting_date <= '2025-12-31' AND pr.per_billed < 100;
```

A third query should split the FY2025 movement on `5.1.01.01.01 - Cost of Goods Sold` by `voucher_type`, so that the journal-posted portion is separated from the Purchase Invoice / Stock Entry portion. If the journal-posted portion materially exceeds the 23,130,256 already identified, cost of sales is not derived from transactions at all.

### 2. Revenue completeness — the 4,665,780 sub-ledger gap that was never explained

**Why.** The Sales Invoice population for FY2025 is 463,596,195 against sales control accounts of 458,930,415 — a gap of 4,665,780 (2.7× performance materiality) that F-A2-003 correctly left UNVERIFIED because the reconciling population was never established. The direction matters: the sub-ledger is *higher* than the ledger, which is the shape of unposted or reversed invoices. It is not a theoretical risk — the entity itself found 1,226,715 of sales sitting in the KRA iTax ledger and missing from the ERP and journalled them in on 2026-07-16, taking the debit to cost of sales instead of receivables (F-A2-023). If iTax found one gap, the reconciliation was never done properly.

**Test.** Isolate revenue by posting source, which A2 never did:

```sql
SELECT gl.voucher_type, COUNT(*) AS n, SUM(gl.credit - gl.debit) AS revenue
FROM `tabGL Entry` gl
WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.account IN ('4.1.01 - Sales - AIL','4.1.02 - Sales Vee - AIL')
  AND gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY gl.voucher_type ORDER BY revenue DESC;
```

Anything not of `voucher_type = 'Sales Invoice'` is revenue created by journal and needs a name and a reason. Pair it with a per-month reconciliation of `tabSales Invoice` (`is_return` separated) to the same two GL accounts to localise the 4,665,780, and with a `tabSales Invoice` count where `docstatus=1` but no GL Entry exists for the document.

### 3. The shareholder and director loan accounts — 183,009,492 of proceeds and 47,651,077 of repayments, never analysed at party level

**Why.** This is the single largest balance in the accounts (395,663,090, 12.3× equity) and the year's largest cash flows, and it is entirely undisclosed as a related party matter (F-A2-054). A2 confirmed the *total* reproduces from accounts 2.1.02.* and 2.1.03.02/.03/.05/.06 but never broke it down by lender, never tested whether the 183,009,492 of "proceeds" is cash or journal, and never looked at what moved. What has already surfaced from a single incidental query is a transfer of 11,000,000 from a corporate lender to a named director created after 1 June 2026 (F-A2-037), plus 1,094,793 of overdrawn director petty-cash floats netted inside cash at hand (F-A2-030). Undisclosed director drawings routed through a loan account would look exactly like this, and CR-115 — indirect salaries up 176% and overtime up 1,736%, ledger-verified as to amount but never explained — sits in the same space.

**Test.** One query, with the creation timestamp, over the loan and director-cash accounts:

```sql
SELECT gl.account, gl.voucher_type,
       SUM(CASE WHEN gl.posting_date <= '2024-12-31' THEN gl.credit-gl.debit ELSE 0 END) AS bal_2024,
       SUM(CASE WHEN gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' THEN gl.debit ELSE 0 END) AS dr_fy2025,
       SUM(CASE WHEN gl.posting_date BETWEEN '2025-01-01' AND '2025-12-31' THEN gl.credit ELSE 0 END) AS cr_fy2025,
       SUM(CASE WHEN gl.creation >= '2026-06-01' THEN 1 ELSE 0 END) AS n_created_after_1jun2026,
       COUNT(*) AS n
FROM `tabGL Entry` gl
WHERE gl.company='Astral Industries Limited' AND gl.is_cancelled=0 AND gl.docstatus=1
  AND gl.posting_date <= '2025-12-31'
  AND (gl.account LIKE '2.1.02%' OR gl.account LIKE '2.1.03%' OR gl.account LIKE '1.2.01.03%')
GROUP BY gl.account, gl.voucher_type ORDER BY gl.account, cr_fy2025 DESC;
```

This names every shareholder and director account, shows whether the movements are Payment Entries (cash) or Journal Entries (paper), and flags how much of the balance was created after 1 June 2026. A follow-up on `tabJournal Entry` for the largest accounts, ordered by `creation`, would establish whether the 183,009,492 of "proceeds from other loans" in the cash flow statement is cash at all — which, given that 30,394,274 of the financing section is already known to be mis-derived (F-A2-035), is an open question the register does not currently close.

---

*Prepared by A7, Lead Reviewer, 2 August 2026. Punch list for the drafter: `41-corrections.md`. Supporting files: `00-claim-register.json`, `00-structure.md`, `20-challenge-log.md`, `30-findings-final.json`, `50-erp-evidence.md`.*
