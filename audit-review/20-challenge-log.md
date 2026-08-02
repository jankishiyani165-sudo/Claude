# 20 — A6 Challenger (Red Team) — Challenge Log

**Entity:** Astral Industries Limited · **Period:** FY ended 31 December 2025 · **Framework:** IFRS for SMEs + Kenyan Companies Act 2015 + ISAs  
**Calibration applied to every severity below:** MATERIALITY 2,300,000 · PERF_MATERIALITY 1,725,000 · TRIVIAL_THRESHOLD 115,000 · ROUNDING_TOLERANCE 1 (all orchestrator-assumed at 0.5% of revenue; the draft states no materiality — see F-A5-039 and §2 below).  
**Input:** 274 pooled findings (A1 42 · A2 56 · A3 64 · A4 71 · A5 41), filed HIGH 95 · MEDIUM 75 · LOW 43 · INFO 61.

## Outcome

| Decision | Count |
|---|---|
| UPHELD | 115 |
| DEMOTED | 18 |
| MERGED away | 138 |
| KILLED | 3 |
| **Total input findings** | **274** |
| NEW (A6) | 4 |

**Final register: 137 findings** — HIGH 38 · MEDIUM 48 · LOW 19 · INFO 32 (from HIGH 95 · MEDIUM 75 · LOW 43 · INFO 61).

---

## 1. Arbitration: the KES 1 balance sheet difference

Two rules collide. The structural rule grades an unbalanced balance sheet HIGH; the calibration sets ROUNDING_TOLERANCE at 1 unit, which would make it INFO. A1 flagged the conflict explicitly (F-A1-006) and declined to resolve it. My resolution:

**The tolerance argument fails on the facts, and the HIGH argument fails on the consequences.**

1. *It is not rounding.* Accounting Policy 1 states the figures are "rounded off to the nearest Shilling" and the ERP is in whole shillings, so the normalisation factor is 1 and there is no presentation unit inside which a one-shilling difference could hide. Every one of the 18 breaks is a genuine casting failure caused by a workbook carrying unrounded decimals and displaying whole shillings. ROUNDING_TOLERANCE = 1 is therefore inapplicable, not satisfied — it was set for a document in thousands.
2. *The 2025 total is forced.* 32,145,046 + 663,698,455 = 695,843,501, but 695,843,502 is printed. The printed total is not the sum of the two components above it; it has been typed to agree to the asset side. That is a deliberate override, not an arithmetic slip, and it is the same defect at the foot of the cash flow (36,778,726 printed against 36,778,725 computed), which is why the cash flow closes at 8,046,777 against 8,046,776 in Note 16 and on the face of the balance sheet.
3. *But nothing turns on it.* One shilling is 0.00087% of the trivial threshold and 0.00000014% of total assets. No user's decision changes, no assertion is misstated, and an auditor would not qualify on it. Grading it HIGH would put a one-shilling typing error alongside 19.1m of unposted depreciation and would discredit the whole severity scale.

**Decision.** The 18 breaks are consolidated into one **MEDIUM** systemic finding (F-A1-007) — a pervasive preparation-integrity and control defect, correctable in one pass by rounding once at source — and the balance-sheet break is kept visible in its own right at **LOW** (F-A1-006, absorbing F-A4-001) because it is the one break a reader can detect from the face of a primary statement and it must be fixed before issue. The two must not be added together; the aggregate monetary effect of the whole population is 18 shillings.

## 2. Calibration challenges recorded against the assumed materiality

Three severities in this log do not survive a mechanical application of the calibration and are graded on qualitative grounds; each is flagged in its row:

- **F-A5-032** (offsetting inside trade and other payables). The 2024 gross-up of 2,183,092 exceeds PERF_MATERIALITY, which would make it HIGH. It is graded MEDIUM because the misstatement is classificatory within a single caption, affects neither net assets nor profit, and the current-year amount (385,289) is well below the threshold. A4 filed the same point at HIGH; that grade does not survive.
- **F-A2-041** (32,821,207 of abnormal debit balances netted inside trade payables). Nineteen times PERF_MATERIALITY, but the account mapping was never established, so it is retained at MEDIUM/UNVERIFIED and named in residual risk rather than inflated to HIGH on an untested figure.
- **F-A2-005** (net PPE 1,239,974 over the ledger). Below PERF_MATERIALITY, which would make it MEDIUM. It is held at HIGH because the finding's substance is that the gross cost and accumulated depreciation columns presenting 561.8m and 190.9m have no ledger support at all over 53% of total assets — an evidence failure, not a difference.

**On the benchmark itself (F-A5-039, demoted to INFO but conceded on the merits).** 0.5% of revenue gives 2,300,000, which is 18.3% of reported profit before tax, 7.2% of equity and 0.33% of total assets. For an entity whose users are lenders holding 503,298,232 of debt against 32,145,046 of equity, a net-assets or total-assets benchmark is at least as defensible and would give a materiality between roughly 1.6m (0.25% of total assets) and 3.2m (10% of equity). The assumed figure sits at the high end. I have not re-graded the register on an alternative benchmark, but note that **lowering materiality would raise, not lower, the HIGH count** — so the 38 HIGHs below are a floor, not a ceiling.

## 3. The watermark trap — result

**Zero false positives.** No finding in the pool of 274 reports watermark residue as a typographical defect, and none reports run-together justified text (`Theboardofdirectors`) as a drafting error. Where agents quoted watermarked extractions (`EquityF Bank`, `iTn page 2`, `evAent`, `endedF 31 December`, `Contingent liabilities D`) — F-A4-010, F-A4-022, F-A4-024, F-A4-008, F-A4-020 — the finding in each case rests on a different, genuine defect and the agent silently corrected the glyph. The three genuine typographical defects that survive (`coirse`, `company's'`, "The director consider") were each checked against the structure map's glyph table and are not D/R/A/F/T artifacts; they are folded into F-A4-034. Nothing was killed under this head.

## 4. Findings built on assumption rather than source

Per the hard rule, none of these is killed; each is converted to a question and re-graded.

- **F-A3-006** — small companies regime. The s.624 thresholds are given as "understood to be" KES 50m / KES 20m and are not sourced to the Act or a legal notice. Verdict changed CONTRADICTED → **UNVERIFIED**, title rephrased as a question, severity HIGH → **MEDIUM**. The direction of the conclusion nevertheless holds on any plausible threshold (turnover 464,525,260; balance sheet total 695,843,502; net assets 32,145,046 — two conditions fail unless the thresholds are an order of magnitude higher than any comparable regime), and the threshold-independent argument inherited from F-A3-007 — the same report records a statutory audit under s.719(2) and presents a full disclosure set, not abridged accounts — stands without any threshold at all. A5-030 merged in.
- **F-A3-055** (average employees) and **F-A3-063** (donations). Both assert a Companies Act 2015 requirement "following the Companies Act model on which it is based" with no cited section. Both demoted to **LOW** and rephrased as questions.
- **F-A5-016** — the S11.13 present-value limb is withdrawn. Section 11.13 does not require discounting of a liability repayable on demand, which is exactly what F-A3-024 concludes these shareholder loans are; A5 cannot have it both ways. What survives (unattributed interest, contradiction with the fixed-rate policy assertion) is graded **MEDIUM**.
- **F-A5-005** — A5's characterisation of the 30,394,274 as "an undisclosed non-cash transfer of bank debt to the directors" **does not survive**. A2's Query 1 shows Note 18's 107,635,142 and Note 19's 395,663,090 both reproduce from the ledger exactly (F-A2-033, F-A2-034), so the balance sheet is right and the error is confined to the derivation of the four financing lines. The hypothesis is preserved on the survivor F-A2-035 as an open question only. It is worth recording that a transfer of exactly that shape *did* occur, for a different amount: F-A2-037 shows 11,000,000 moved from the Gilbi Construction Ltd loan account to the Devshi Kerai director loan account by a journal created after 1 June 2026.
- **F-A5-019** — the "running costs are 1.47× net book value" rhetoric is withdrawn: 48 of the 62 vehicles in the asset register are fully depreciated and a fully-depreciated fleet still incurs running costs, so the ratio proves nothing. Demoted to MEDIUM on the caption point, which does survive.

## 5. Conflict handled per the rules, not averaged

**Nil deferred tax.** A2 filed F-A2-048 as VERIFIED (account 2.2.04.07 Deferred Tax has zero GL entries in the instance's entire history, 2016–2026); A3 and A5 filed it as CONTRADICTED (S29.15-16 makes recognition mandatory where taxable temporary differences exist, and Note 12 itself discloses accelerated capital allowances of 362,069 and 1,301,903). These are **not in conflict**: they agree on the fact and differ on whether the fact is correct. A2's verdict is preserved as corroborating evidence inside the survivor — it proves the nil is not a transcription error but a real accounting omission — and the finding stands at **HIGH** under F-A3-013, with the no-policy (F-A3-014) and no-analysis (F-A3-015) limbs folded in so that one omission carries one HIGH rather than three.

## 6. A4's nine HIGH findings — scrutiny result

**Not one survives as an independently owned HIGH.** F-A4-003 (Note 14 caption) is demoted to MEDIUM and survives as the cluster survivor; the other eight are all merged into better-evidenced versions of the same point (F-A1-006, F-A3-001, F-A5-007, F-A1-002, F-A1-004, F-A5-032, F-A3-043, F-A3-051). Of A4's 71 findings, 4 survive (1 MEDIUM, 3 LOW), 65 merge and 2 are killed. That is the expected yield from a drafting-hygiene charter run blind: A4 saw real defects but almost always saw the presentation of a defect another agent had evidenced from the arithmetic or the ledger.

---

## UPHELD — 115 findings

| ID | Agent | Filed | DECISION | New severity | Rationale |
|---|---|---|---|---|---|
| F-A1-002 | A1 | HIGH | UPHELD | HIGH | Survivor for the 2024 tax-reconciliation cluster: the arithmetic is complete, the 30% rate is cross-checked, and 2,829,755 is 1.64x performance materiality, so HIGH survives calibration. |
| F-A1-004 | A1 | HIGH | UPHELD | HIGH | Survivor for the omitted unrealised exchange adjustment: A1 alone proves the 2024 operating section foots only because the 7,983,354 was never removed, and the amount exceeds performance materiality. |
| F-A1-005 | A1 | HIGH | UPHELD | HIGH | Recomputation against the stated policy rates shows the depreciation convention changed between years with an effect of 3,117,301, above performance materiality, and the p.4 consistency assertion is contradicted. |
| F-A1-007 | A1 | MEDIUM | UPHELD | MEDIUM | Survivor for the systemic casting failure: 18 identical KES 1 breaks across every primary statement and eight notes, in a document that states it is rounded to the nearest shilling, is a pervasive preparation-integrity defect and MEDIUM is right for a control finding with a trivial aggregate. |
| F-A1-008 | A1 | MEDIUM | UPHELD | MEDIUM | 2024 buildings depreciation exceeds the stated 2.5% policy rate by 335,400 on an asset base that did not move; below performance materiality, so MEDIUM stands. |
| F-A1-009 | A1 | MEDIUM | UPHELD | MEDIUM | Survivor for the leasehold-land depreciation cluster: A1 alone derives the undisclosed 1.28% rate, and the S17.31 rate-disclosure gap from F-A3-022 is folded in. |
| F-A1-012 | A1 | MEDIUM | UPHELD | MEDIUM | Survivor for the bank-identity cluster: A1 alone quantifies that 97.5% of the disclosed borrowings have no stated collateral while security is described for two banks holding none of it. |
| F-A1-013 | A1 | LOW | UPHELD | LOW | Survivor for the 150 depreciation difference between Note 13 and Note 4 / the cash flow; trivial in amount but a genuine three-way tie-out failure. |
| F-A1-014 | A1 | LOW | UPHELD | LOW | Survivor for the 2025 tax-reconciliation foot and layout defect; the 1 difference and the slipped label line are correctly graded LOW. |
| F-A1-018 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record; retained so the coverage table shows what was tested without exception. |
| F-A1-020 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-021 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-022 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-024 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-026 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-028 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-030 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-031 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-032 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-033 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-036 | A1 | INFO | UPHELD | INFO | Clean-recomputation coverage record for three depreciation classes. |
| F-A1-040 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-041 | A1 | INFO | UPHELD | INFO | Clean-foot coverage record. |
| F-A1-042 | A1 | INFO | UPHELD | INFO | Correctly recorded as untestable rather than clean, so the coverage table does not overstate assurance. |
| F-A2-001 | A2 | HIGH | UPHELD | HIGH | Purchase discounts are a reduction of cost, not revenue from contracts with customers, they were nil in FY2024, and 5,594,845 is 3.2x performance materiality. |
| F-A2-002 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for FY2024 revenue. |
| F-A2-003 | A2 | MEDIUM | UPHELD | MEDIUM | Correctly left UNVERIFIED: the Sales Invoice population is not like-for-like with the sales control accounts and the reconciling items were never established, so the 4,665,780 is a scope gap rather than a proven misstatement — named in residual risk. |
| F-A2-004 | A2 | HIGH | UPHELD | HIGH | PROTECTED ledger finding, independently re-derived by the orchestrator: 19,799,242 is charged in the accounts against 938,465 posted, because 552.1m of the asset register carries calculate_depreciation = 0; the cost-of-sales limb from F-A2-018 is inherited. |
| F-A2-005 | A2 | HIGH | UPHELD | HIGH | The 1,239,974 difference is below performance materiality, but the substance is that the gross cost and accumulated depreciation columns presenting 561.8m and 190.9m have no ledger support at all over 53% of total assets, so HIGH survives. |
| F-A2-006 | A2 | HIGH | UPHELD | HIGH | The FY2024 comparative exceeds the ledger by 20,100,752 because accumulated depreciation was never deducted; 11.7x performance materiality. |
| F-A2-007 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for PPE additions. |
| F-A2-008 | A2 | HIGH | UPHELD | HIGH | FY2024 depreciation was double-posted in the ledger by 5,114,614, three times performance materiality, and neither the draft nor Note 23 discloses it. |
| F-A2-009 | A2 | HIGH | UPHELD | HIGH | PROTECTED: the 19,109,456 gap to the ledger result of 31,666,461 is fully explained (18,860,777 unposted depreciation plus a 250,000 audit fee accrual, residual 1,321) and was independently re-derived by the orchestrator. |
| F-A2-010 | A2 | HIGH | UPHELD | HIGH | The FY2024 comparative profit of 5,474,820 is a loss of 177,102 in the ledger — a 5,651,922 difference larger than the profit reported. |
| F-A2-011 | A2 | MEDIUM | UPHELD | MEDIUM | Total assets exceed the ledger by 1,508,233, below performance materiality, so MEDIUM is correct. |
| F-A2-012 | A2 | HIGH | UPHELD | HIGH | The FY2024 total assets comparative exceeds the ledger by 18,271,508 on a like-for-like basis. |
| F-A2-013 | A2 | HIGH | UPHELD | HIGH | Equity is negative in the ledger at both 1-Jan-2024 and 31-Dec-2024 against 14,117,890 and 19,592,710 in the statement of changes in equity; the opening balance of the whole statement is unsupported. |
| F-A2-014 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for share capital; it also disproves the 24,900,000 monetary effect claimed by F-A1-003. |
| F-A2-015 | A2 | HIGH | UPHELD | HIGH | PROTECTED and expressly NOT merged into the presentational Note 14 finding: 'Materials' 70,423,799 is account 1.2.02.07 Stock Variances, created by exactly two journals (65.4m backdated to 2022-12-31, 5.0m at 2024-12-31) with zero stock-ledger support; the 72,547,158 whole-inventory gap from F-A2-016 is inherited. |
| F-A2-017 | A2 | MEDIUM | UPHELD | MEDIUM | The FY2024 inventory comparative is 1,121,796 below the ledger and the error propagates into the derived purchases figure; below performance materiality, so MEDIUM. |
| F-A2-019 | A2 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED: purchases is a derived plug with no ERP account behind it, and the 1,121,797 error in the opening stock it is derived from is below performance materiality. |
| F-A2-020 | A2 | HIGH | UPHELD | HIGH | PROTECTED: a 19,675,046 GT Bank interest compromise journalled 2026-07-28 and backdated to 2025-12-31, grossing up finance costs and reducing cost of sales; 11.4x performance materiality. |
| F-A2-021 | A2 | HIGH | UPHELD | HIGH | A 9,111,892 gain on settlement of a trade liability netted against cost of sales by a journal created 2026-07-31, two days before the draft; 5.3x performance materiality. |
| F-A2-022 | A2 | HIGH | UPHELD | HIGH | PROTECTED: 4,654,955 of errors the entity itself describes as 2024 errors charged to FY2025 cost of sales instead of restated; 2.7x performance materiality. |
| F-A2-023 | A2 | MEDIUM | UPHELD | MEDIUM | The iTax reconciliation journal is real and misposted, but 1,422,989 is below performance materiality, so MEDIUM is correct. |
| F-A2-024 | A2 | HIGH | UPHELD | HIGH | Retained as the pervasive finding that FY2025 results were constructed after the year end; its 23,130,256 overlaps F-A2-020/021/022/023 and must not be added to them, and F-A5-018's unexplained gross-margin movement is the symptom it explains. |
| F-A2-025 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for trade and other receivables. |
| F-A2-026 | A2 | HIGH | UPHELD | HIGH | A specific disclosed line is wrong: related party receivables are stated at 272,578 while 30,513,188 is owed by the admitted related party Trident Plumbers Ltd inside trade receivables; 17.7x performance materiality. |
| F-A2-027 | A2 | MEDIUM | UPHELD | MEDIUM | Survivor for the frozen provision cluster: ledger-sourced, with named stale balances including 2,077,000 last moved in 2022; the shortfall is below performance materiality so MEDIUM stands. |
| F-A2-028 | A2 | MEDIUM | UPHELD | MEDIUM | The FY2024 receivables comparative is 774,217 below the ledger; above trivial, below performance materiality. |
| F-A2-029 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for cash and cash equivalents. |
| F-A2-030 | A2 | MEDIUM | UPHELD | MEDIUM | Overdrawn director-named petty cash floats of 1,094,793 netted inside cash at hand are amounts due from directors, not cash; below performance materiality but a related party point. |
| F-A2-031 | A2 | MEDIUM | UPHELD | MEDIUM | The FY2024 cash asset comparative is 398,600 above the ledger. |
| F-A2-033 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record that settles the direction of the cash-flow mis-split. |
| F-A2-034 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for shareholders' loans. |
| F-A2-035 | A2 | HIGH | UPHELD | HIGH | SURVIVOR for the 30,394,274 financing mis-split: A2 alone proves both closing balances reproduce from the ledger, so the balance sheet is right and the error is confined to the four financing lines; A1's roll-forward and A5's non-cash hypothesis are inherited, the latter as an open question only. |
| F-A2-036 | A2 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED: the maturity analysis behind the 17,533,968 / 90,101,174 split is outside the accounting records and could not be tested. |
| F-A2-037 | A2 | HIGH | UPHELD | HIGH | An 11,000,000 loan from a corporate lender presented in 2024 bank borrowings and moved to a director's loan account by a journal created after 1 June 2026; 6.4x performance materiality and an undisclosed related party transaction. |
| F-A2-038 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record; the 29,786 aggregate difference is below the trivial threshold. |
| F-A2-039 | A2 | MEDIUM | UPHELD | MEDIUM | Payroll control accounts are in net debit of 723,209 against a disclosed (385,289); the 337,920 difference is above trivial and below performance materiality. |
| F-A2-040 | A2 | HIGH | UPHELD | HIGH | The FY2024 payables comparative is 2,644,693 below the ledger, above performance materiality. |
| F-A2-041 | A2 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED on the mapping, but 32,821,207 of abnormal debit balances netted inside trade payables is a real gross-up exposure; retained at MEDIUM pending the party-level query in the residual-risk section. |
| F-A2-042 | A2 | MEDIUM | UPHELD | MEDIUM | The 250,000 audit fee disclosed in Note 6 has no FY2025 ledger entry and is one of only two reconciling items in the profit bridge; below performance materiality. |
| F-A2-043 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for Notes 5 to 11. |
| F-A2-044 | A2 | MEDIUM | UPHELD | MEDIUM | FY2024 rental income is disclosed at 260,000 against 845,000 in the ledger, a 585,000 understatement of other income. |
| F-A2-045 | A2 | MEDIUM | UPHELD | MEDIUM | Survivor for the 150,000 intangible impairment cluster: ledger-sourced and shows the underlying entry is a disposal loss, which the presentational versions could not establish. |
| F-A2-046 | A2 | LOW | UPHELD | LOW | Survivor for the exchange-difference split: the total is ledger-verified and only the realised / unrealised split is unsupported, which also disposes of F-A5-022's stronger claim that no retranslation was performed. |
| F-A2-047 | A2 | LOW | UPHELD | LOW | The 4,669 current tax charge is not posted anywhere in the ledger; trivial in amount, material as evidence that the tax computation is off-ledger. |
| F-A2-049 | A2 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED: the 2024 mapping is exact and the 2025 balance is 170,559 out on the same basis, above trivial and below performance materiality. |
| F-A2-050 | A2 | HIGH | UPHELD | HIGH | Survivor for the commitments cluster: 65 open purchase orders with 20,975,578 undelivered directly contradict Note 21, 12.2x performance materiality; the lease and hire-purchase limbs are inherited. |
| F-A2-051 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record for nil dividends. |
| F-A2-053 | A2 | INFO | UPHELD | INFO | Ledger-verified coverage record: revenue cut-off shows no manipulation — a genuine negative result worth recording. |
| F-A2-054 | A2 | HIGH | UPHELD | HIGH | SURVIVOR for the missing related party disclosure: A2 alone enumerates the population from the ledger (396.0m of loans, 30.5m of receivables, 46.1m of FY2025 trading), which is stronger than the framework-only versions. |
| F-A2-055 | A2 | MEDIUM | UPHELD | MEDIUM | Survivor for the interest-paid identity: ledger-sourced and shows 19,675,046 of the charge was non-cash, so interest paid cannot equal the charge; below performance materiality in its own right. |
| F-A2-056 | A2 | INFO | UPHELD | INFO | Data-hygiene coverage record; the cancelled population exceeding the live population by value is essential context for every ledger figure in this review. |
| F-A3-001 | A3 | HIGH | UPHELD | HIGH | SURVIVOR for the absent auditor's report: A3 alone cites the statutory and ISA basis (Companies Act ss.709-731, ISA 700.20-49); the signature-block and ISA 570 scope limitations are consequences of the same absence and are inherited. |
| F-A3-004 | A3 | INFO | UPHELD | INFO | Correct negative conclusion recorded for coverage: KAMs are not required for an unlisted Kenyan private company. |
| F-A3-005 | A3 | MEDIUM | UPHELD | MEDIUM | A first-year appointment engages ISA 510 and ISA 710 and neither can be tested while the report is absent; F-A4-064's prior-year audit fee point is inherited. |
| F-A3-008 | A3 | MEDIUM | UPHELD | MEDIUM | Contingent on F-A3-006 and correctly filed UNVERIFIED; if the small companies regime is unavailable the business review exemption falls away. |
| F-A3-010 | A3 | HIGH | UPHELD | HIGH | S33.7 requires key management personnel compensation in total and none is given against 43,737,318 of staff costs; a mandatory disclosure is absent, so HIGH survives calibration. |
| F-A3-012 | A3 | MEDIUM | UPHELD | MEDIUM | S33.5 requires the controlling party to be named whether or not transactions occurred; correctly UNVERIFIED and MEDIUM for a naming omission. |
| F-A3-013 | A3 | HIGH | UPHELD | HIGH | SURVIVOR for deferred tax: A3 alone cites S29.15-16 and establishes that non-recognition is not an available policy choice; the no-policy and no-analysis limbs and A2's ledger confirmation are inherited into one finding rather than three HIGHs. |
| F-A3-020 | A3 | HIGH | UPHELD | HIGH | Survivor for leases: S20.16 and S20.30 disclosures are entirely absent although the draft asserts the company is both lessee and lessor; a mandatory disclosure set is missing, so HIGH survives. |
| F-A3-023 | A3 | HIGH | UPHELD | HIGH | S11.42 terms and conditions are absent for 503,298,232 of debt, 15.7x equity; a mandatory disclosure over the dominant balance, so HIGH survives. |
| F-A3-024 | A3 | HIGH | UPHELD | HIGH | S4.7: 47,651,077 was in fact repaid during the year and no term is disclosed, so the wholly non-current presentation is unsupported and reclassification turns net current assets of 146,955,974 into net current liabilities of 248,707,116 — opinion-relevant. |
| F-A3-025 | A3 | MEDIUM | UPHELD | MEDIUM | Survivor for the risk-disclosure cluster, and A3's grading is right where F-A5-031's HIGH is not: the IFRS for SMEs has no IFRS 7 equivalent mandating quantitative credit and liquidity risk disclosure, so this is an incomplete voluntary section, not a mandatory-disclosure failure. |
| F-A3-026 | A3 | MEDIUM | UPHELD | MEDIUM | A hedging assertion with no instrument, no hedge accounting policy and no derivative anywhere is unsupported template language a reader would take as fact. |
| F-A3-027 | A3 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED: the fixed-rate assertion cannot be corroborated and no interest rate is disclosed for any facility. |
| F-A3-029 | A3 | HIGH | UPHELD | HIGH | Survivor for pledged assets: S17.32(a), S11.44 and S13.22(e) all require carrying amounts of assets pledged as security and none is given over 53% and 19% of total assets; a mandatory disclosure is missing, so HIGH survives. |
| F-A3-032 | A3 | MEDIUM | UPHELD | MEDIUM | S11.41 category carrying amounts are absent, but every line item is presented, so the gap is the aggregation rather than the information; MEDIUM is correct. |
| F-A3-034 | A3 | HIGH | UPHELD | HIGH | Survivor for going concern disclosure: S3.8-3.9 requires the assessment and any material uncertainty to be addressed in the financial statements, not only in the directors' narrative; the bare assertions at pp.4-5 are inherited. |
| F-A3-036 | A3 | MEDIUM | UPHELD | MEDIUM | Survivor for the wrong-framework cluster: the IFRIC claim damages the S3.3 explicit and unreserved compliance statement, and the IAS 39, IAS 10, available-for-sale, share premium and 'profit or loss and retained earnings' references are inherited as one MEDIUM rather than eight items. |
| F-A3-042 | A3 | INFO | UPHELD | INFO | Correct negative conclusion recorded for coverage: no segment reporting section exists in the IFRS for SMEs. |
| F-A3-043 | A3 | HIGH | UPHELD | HIGH | Survivor for the unquantified contingent liabilities: S21.15 requires an estimate of financial effect where practicable and two guarantees are left as 'Kshs XXXX' of unknown size against equity of 32,145,046; a mandatory disclosure is missing, so HIGH survives. |
| F-A3-044 | A3 | MEDIUM | UPHELD | MEDIUM | Correctly UNVERIFIED: an unidentified beneficiary could make these related party guarantees, which is exactly the population F-A2-054 shows is undisclosed. |
| F-A3-045 | A3 | MEDIUM | UPHELD | MEDIUM | Survivor for the comparatives note: S10.13 requires nature, amount and reason and none is given; the substantive comparative misstatements are carried separately by F-A2-010/012/013/022 and F-A6-003, so MEDIUM is correct here. |
| F-A3-047 | A3 | LOW | UPHELD | LOW | Survivor for the note and policy numbering collision; correctly LOW because no individual cross-reference on the primary statements is wrong. |
| F-A3-051 | A3 | HIGH | UPHELD | HIGH | Survivor for approval and signature: every approval date and signature line is blank, the statements cannot be issued, the auditor's report cannot be dated and the S32.9 authorisation disclosure cannot be made; opinion-relevant, so HIGH survives. |
| F-A3-052 | A3 | LOW | UPHELD | LOW | Formatting of the p.5 signature block; correctly LOW and F-A4-033 is inherited. |
| F-A3-053 | A3 | MEDIUM | UPHELD | MEDIUM | Survivor for the pagination cluster: A3 alone frames it as a scope-of-approval problem under ISA 700.24, which is why it is MEDIUM rather than a typographical nit. |
| F-A3-054 | A3 | MEDIUM | UPHELD | MEDIUM | Survivor for the singular/plural and unnamed-directors cluster: ss.653-654 require the directors who served during the year to be named and they are not. |
| F-A3-056 | A3 | INFO | UPHELD | INFO | Correct positive conclusion recorded for coverage. |
| F-A3-057 | A3 | LOW | UPHELD | LOW | Survivor for the revaluation OCI line; a nil line for a reserve that does not exist under the cost model is template residue and correctly LOW. |
| F-A3-058 | A3 | LOW | UPHELD | LOW | Survivor for the P&L caption defects; 'Operating profit before taxation' struck after finance costs is a real misreading risk but presentational, so LOW. |
| F-A3-059 | A3 | LOW | UPHELD | LOW | S7.2 expressly permits overdrafts within cash equivalents, so the treatment is legitimate and only the missing policy description is a defect — correctly LOW, and F-A4-065 is inherited. |
| F-A3-060 | A3 | LOW | UPHELD | LOW | Correctly UNVERIFIED and LOW: no fair value disclosure is mandated for amortised-cost items under the IFRS for SMEs, so this is an unsupported voluntary assertion. |
| F-A3-061 | A3 | LOW | UPHELD | LOW | Unresolved 'XXXXXX Branch' placeholder; correctly LOW and F-A4-032 is inherited. |
| F-A3-062 | A3 | MEDIUM | UPHELD | MEDIUM | S8.7 requires assumptions and sensitivities and only nature and carrying amount are given, against a visibly static receivables provision. |
| F-A3-064 | A3 | INFO | UPHELD | INFO | Disclosure checklist pass records retained for coverage. |
| F-A4-034 | A4 | LOW | UPHELD | LOW | Survivor for preparer's workpaper residue and typographical defects reaching the face of the statements and the notes; correctly LOW, and nine related items are inherited. None of these is watermark residue. |
| F-A4-044 | A4 | LOW | UPHELD | LOW | Survivor for caption and title inconsistencies across the face, the notes and the policies; three different names for the same 395,663,090 balance is the most substantive instance and eleven related nits are inherited. |
| F-A5-007 | A5 | HIGH | UPHELD | HIGH | Survivor for the 6,210,558 bad debt charge that appears in no 2024 expense note: A5 foots all four 2024 expense notes to prove the absence, the amount exceeds the whole of the reported 2024 profit, and it is 3.6x performance materiality. |
| F-A5-011 | A5 | HIGH | UPHELD | HIGH | Survivor for the unexplained 'Income not subject to tax': A5 proves no exempt income stream exists anywhere in the document, the item eliminates 3,762,433 of tax (2.2x performance materiality), and F-A2-047 shows the resulting charge was never posted. |
| F-A5-032 | A5 | MEDIUM | UPHELD | MEDIUM | Survivor for offsetting inside trade and other payables: S2.52 prohibits it, the gross-up is 2,183,092 in 2024 and 385,289 in 2025, and although the 2024 figure marginally exceeds performance materiality the misstatement is classificatory within one caption and affects neither net assets nor profit — MEDIUM, not the HIGH F-A4-007 filed. |
| F-A5-037 | A5 | MEDIUM | UPHELD | MEDIUM | The subsequent-events window is at least seven months, bounded by a date that has not been fixed, and the ERP shows FY2025 was still being adjusted in late July 2026; correctly UNVERIFIED at MEDIUM. |

## DEMOTED — 18 findings

| ID | Agent | Filed | DECISION | New severity | Rationale |
|---|---|---|---|---|---|
| F-A1-003 | A1 | HIGH | DEMOTED to MEDIUM | MEDIUM | The carried amount of 100,000 agrees to the balance sheet, the SOCE and the ledger (F-A2-014 VERIFIED), so the 24,900,000 is a spurious monetary effect and this is a defective S4.12(a) disclosure, not a misstatement. |
| F-A1-006 | A1 | HIGH | DEMOTED to LOW | LOW | ARBITRATED: the 'balance sheet must balance' rule and the KES 1 rounding tolerance conflict; because the draft is in whole shillings no break can be genuine rounding, but a one-shilling forced total is four orders of magnitude below the trivial threshold and changes no user's decision — a must-fix presentation defect at LOW, not HIGH. |
| F-A2-032 | A2 | MEDIUM | DEMOTED to LOW | LOW | The duplicates sit in the Bank Transaction staging doctype, not the GL, and the cash balance reconciles to both the ledger and the draft, so 10,890,509 is a data-hygiene exposure rather than an identified misstatement. |
| F-A3-006 | A3 | HIGH | DEMOTED to MEDIUM | MEDIUM | UNSOURCED THRESHOLDS: the s.624 turnover and net-asset limits are given as 'understood to be' and are not sourced, so no statutory breach can be asserted; the conclusion is directionally near-certain on any plausible threshold and F-A3-007's threshold-independent argument is inherited, so it is retained as a question at MEDIUM rather than killed. |
| F-A3-039 | A3 | HIGH | DEMOTED to MEDIUM | MEDIUM | Defective policy wording rather than a defective recognition outcome: A2's cut-off testing (Queries 16 and 17) found no evidence revenue was recognised on a stage-of-completion basis, so the misstatement risk this would carry at HIGH is not present. |
| F-A3-040 | A3 | HIGH | DEMOTED to MEDIUM | MEDIUM | The 464,525,260 monetary effect is spurious — revenue is mislabelled, not misstated — and the corrected effect is nil; the S23.30(b) disaggregation limb from F-A3-041 is inherited and MEDIUM is right for a caption that misdescribes the business. |
| F-A3-046 | A3 | HIGH | DEMOTED to MEDIUM | MEDIUM | The S3.24 content — domicile, legal form, registered office and principal activities — is present at pp.3-4 of the same document and merely sits outside the notes, so this is a placement failure rather than an absent disclosure. |
| F-A3-055 | A3 | MEDIUM | DEMOTED to LOW | LOW | The stated basis — 'a requirement in the accounts provisions of Part XXIV ... following the Companies Act model on which it is based' — is an inference, not a sourced section, so it must be phrased as a question and cannot carry MEDIUM. |
| F-A3-063 | A3 | MEDIUM | DEMOTED to LOW | LOW | The donations requirement is asserted 'following the Companies Act model on which the Kenyan Act is based' with no cited section, and it is contingent on the unsourced F-A3-006; it must be phrased as a question. |
| F-A4-003 | A4 | HIGH | DEMOTED to MEDIUM | MEDIUM | Survivor for the Note 14 caption, but the balance sheet figure is correct and the ledger supports the 135,371,832 total, so this is an S13.22(b) classification-label failure, not a misstatement; the substantive inventory findings are F-A2-015 and F-A6-002. |
| F-A4-019 | A4 | MEDIUM | DEMOTED to LOW | LOW | The face of the balance sheet is correct and the note simply runs the roll-forward in the opposite sign convention; a sign-presentation nit, not a MEDIUM. |
| F-A5-016 | A5 | HIGH | DEMOTED to MEDIUM | MEDIUM | BUILT PARTLY ON ASSUMPTION: S11.13 present-value measurement does not bite on a liability repayable on demand, which is precisely what F-A3-024 argues these loans are, so the measurement claim cannot be sustained; what survives is that the interest charge is not attributed between bank and shareholder debt and either the loans are interest-free or interest is unrecorded. |
| F-A5-017 | A5 | HIGH | DEMOTED to MEDIUM | MEDIUM | Intra-P&L classification only: allocating all depreciation to cost of sales changes neither profit nor net assets, the draft already mixes function and nature (F-A3-058), and the question is moot until the charge itself is corrected because F-A2-004 shows only 938,465 of it is in the ledger. |
| F-A5-019 | A5 | HIGH | DEMOTED to MEDIUM | MEDIUM | The 1.47x-net-book-value rhetoric does not hold — 48 of 62 vehicles are fully depreciated and still incur running costs — and F-A2-043 verifies sales and marketing costs to the ledger within 1,321, so what survives is the caption misdescription and the unsubstantiated composition. |
| F-A5-020 | A5 | HIGH | DEMOTED to MEDIUM | MEDIUM | F-A2-043 verifies staff costs to the ledger, so no misstatement is identified; what survives is an unexplained movement and a disclosure question already carried at HIGH by F-A3-010, and CR-115 was never ERP-tested — see residual risk. |
| F-A5-029 | A5 | HIGH | DEMOTED to MEDIUM | MEDIUM | The ratio rests on 'purchases' of 334,742,354, which F-A2-019 shows is a derived plug with no ERP account behind it, and payables reconcile to the ledger within 29,786, so the 19,390,725 excess is an analytical question, not an identified misstatement; named in residual risk. |
| F-A5-038 | A5 | MEDIUM | DEMOTED to LOW | LOW | Fee adequacy is an inference about the auditor rather than a defect in the draft; the testable limb — that the 250,000 has no ledger entry — is carried by F-A2-042. |
| F-A5-039 | A5 | MEDIUM | DEMOTED to INFO | INFO | A legitimate challenge to the review's own assumed benchmark rather than a finding about the financial statements; recorded at INFO and addressed in the calibration section of this log. |

## MERGED — 138 findings

Merge survivors and the number of findings each absorbed:

| Survivor | Final severity | Absorbed | Ids folded in |
|---|---|---|---|
| F-A1-007 | MEDIUM | 12 | F-A1-019, F-A1-023, F-A1-025, F-A1-027, F-A1-029, F-A1-034, F-A1-035, F-A1-037, F-A1-038, F-A1-039, F-A4-028, F-A4-030 |
| F-A4-044 | LOW | 10 | F-A4-031, F-A4-038, F-A4-039, F-A4-040, F-A4-041, F-A4-042, F-A4-043, F-A4-053, F-A4-063, F-A4-071 |
| F-A4-034 | LOW | 8 | F-A4-027, F-A4-045, F-A4-046, F-A4-047, F-A4-050, F-A4-060, F-A4-061, F-A4-068 |
| F-A3-036 | MEDIUM | 7 | F-A3-033, F-A3-037, F-A4-025, F-A4-054, F-A4-055, F-A4-056, F-A4-057 |
| F-A1-012 | MEDIUM | 6 | F-A2-052, F-A3-031, F-A4-010, F-A4-011, F-A4-012, F-A5-026 |
| F-A2-015 | HIGH | 4 | F-A1-011, F-A2-016, F-A4-015, F-A5-008 |
| F-A3-001 | HIGH | 4 | F-A3-002, F-A3-003, F-A4-002, F-A5-001 |
| F-A3-013 | HIGH | 4 | F-A2-048, F-A3-014, F-A3-015, F-A5-013 |
| F-A3-054 | MEDIUM | 4 | F-A4-022, F-A4-023, F-A4-048, F-A4-062 |
| F-A1-002 | HIGH | 3 | F-A3-016, F-A4-005, F-A5-012 |
| F-A1-009 | MEDIUM | 3 | F-A3-022, F-A4-066, F-A5-033 |
| F-A2-027 | MEDIUM | 3 | F-A1-017, F-A4-016, F-A5-006 |
| F-A2-045 | MEDIUM | 3 | F-A3-048, F-A4-014, F-A5-034 |
| F-A2-050 | HIGH | 3 | F-A3-021, F-A4-024, F-A5-024 |
| F-A2-054 | HIGH | 3 | F-A3-009, F-A3-011, F-A5-014 |
| F-A3-040 | MEDIUM | 3 | F-A3-041, F-A4-013, F-A5-023 |
| F-A3-051 | HIGH | 3 | F-A3-038, F-A4-009, F-A5-002 |
| F-A3-053 | MEDIUM | 3 | F-A4-020, F-A4-021, F-A5-040 |
| F-A4-003 | MEDIUM | 3 | F-A1-010, F-A3-050, F-A5-010 |
| F-A5-032 | MEDIUM | 3 | F-A1-016, F-A4-007, F-A4-018 |
| F-A1-003 | MEDIUM | 2 | F-A3-049, F-A4-017 |
| F-A1-004 | HIGH | 2 | F-A4-006, F-A5-021 |
| F-A1-013 | LOW | 2 | F-A4-029, F-A5-036 |
| F-A1-014 | LOW | 2 | F-A3-018, F-A4-059 |
| F-A2-035 | HIGH | 2 | F-A1-001, F-A5-005 |
| F-A2-055 | MEDIUM | 2 | F-A1-015, F-A4-067 |
| F-A3-006 | MEDIUM | 2 | F-A3-007, F-A5-030 |
| F-A3-020 | HIGH | 2 | F-A3-019, F-A4-070 |
| F-A3-029 | HIGH | 2 | F-A3-028, F-A3-030 |
| F-A3-034 | HIGH | 2 | F-A3-035, F-A5-003 |
| F-A3-043 | HIGH | 2 | F-A4-008, F-A5-025 |
| F-A3-045 | MEDIUM | 2 | F-A4-026, F-A5-028 |
| F-A3-047 | LOW | 2 | F-A4-051, F-A4-052 |
| F-A3-057 | LOW | 2 | F-A4-035, F-A5-035 |
| F-A3-058 | LOW | 2 | F-A4-036, F-A4-037 |
| F-A1-006 | LOW | 1 | F-A4-001 |
| F-A2-004 | HIGH | 1 | F-A2-018 |
| F-A2-024 | HIGH | 1 | F-A5-018 |
| F-A2-046 | LOW | 1 | F-A5-022 |
| F-A3-005 | MEDIUM | 1 | F-A4-064 |
| F-A3-010 | HIGH | 1 | F-A5-015 |
| F-A3-023 | HIGH | 1 | F-A5-027 |
| F-A3-024 | HIGH | 1 | F-A5-004 |
| F-A3-025 | MEDIUM | 1 | F-A5-031 |
| F-A3-039 | MEDIUM | 1 | F-A4-058 |
| F-A3-052 | LOW | 1 | F-A4-033 |
| F-A3-059 | LOW | 1 | F-A4-065 |
| F-A3-061 | LOW | 1 | F-A4-032 |
| F-A5-007 | HIGH | 1 | F-A4-004 |
| F-A5-011 | HIGH | 1 | F-A3-017 |
| F-A6-002 | HIGH | 1 | F-A5-009 |

| ID | Agent | Filed | DECISION | New severity | Rationale |
|---|---|---|---|---|---|
| F-A1-001 | A1 | HIGH | MERGED into F-A2-035 | — | Same 30,394,274/5 financing mis-split as F-A2-035 and F-A5-005; A2's ledger evidence settles which side is wrong, so A1's roll-forward arithmetic is inherited by that survivor. |
| F-A1-010 | A1 | MEDIUM | MERGED into F-A4-003 | — | Same Note 14 'Merchandise goods' mislabelled total; F-A4-003 states the consequence most sharply (the note as printed sums to 270,743,664). |
| F-A1-011 | A1 | MEDIUM | MERGED into F-A2-015 | — | The observation that Materials is identical to the shilling in both years is the symptom; F-A2-015 supplies the ledger cause (a two-journal Stock Variances suspense account with zero stock-ledger support). |
| F-A1-015 | A1 | LOW | MERGED into F-A2-055 | — | Same interest-charge / interest-paid identity; F-A2-055 is ledger-sourced and shows 19,675,046 of the charge was a non-cash waiver, which is the stronger evidence. |
| F-A1-016 | A1 | LOW | MERGED into F-A5-032 | — | Same offsetting of debit balances inside trade and other payables; F-A5-032 is filed at the severity the calibration supports and A1's two-year arithmetic (2,568,381) is inherited. |
| F-A1-017 | A1 | LOW | MERGED into F-A2-027 | — | Same frozen 6,210,558 provision; F-A2-027 is ledger-sourced and identifies specific stale balances. |
| F-A1-019 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-023 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-025 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-027 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-029 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-034 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-035 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-037 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-038 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A1-039 | A1 | INFO | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks enumerated in the systemic finding. |
| F-A2-016 | A2 | HIGH | MERGED into F-A2-015 | — | The 72,547,158 GL-versus-stock-ledger gap is 70,423,799 explained by the Stock Variances suspense account plus the 2,123,359 dealt with at F-A6-002; folded in to avoid double counting. |
| F-A2-018 | A2 | HIGH | MERGED into F-A2-004 | — | The same 18,860,778 of unposted depreciation seen from the cost-of-sales side; reporting it twice would double count. |
| F-A2-048 | A2 | MEDIUM | MERGED into F-A3-013 | — | Agreement on fact, disagreement on treatment: the ledger genuinely has no deferred tax activity, which corroborates rather than contradicts the S29 non-recognition finding, so it is folded in as supporting evidence, not averaged against it. |
| F-A2-052 | A2 | LOW | MERGED into F-A1-012 | — | Same bank-identity problem; the ledger evidence that four banks holding balances are omitted from the principal bankers list is inherited by the survivor. |
| F-A3-002 | A3 | HIGH | MERGED into F-A3-001 | — | A consequence of the report's absence, not an independent finding. |
| F-A3-003 | A3 | HIGH | MERGED into F-A3-001 | — | A consequence of the report's absence; the substantive going concern disclosure point is carried at HIGH by F-A3-034. |
| F-A3-007 | A3 | MEDIUM | MERGED into F-A3-006 | — | The same s.624(3) claim argued without reference to the unsourced thresholds; inherited by the survivor because it is what makes the finding survivable. |
| F-A3-009 | A3 | HIGH | MERGED into F-A2-054 | — | Same missing related party note; F-A2-054 carries the ledger-derived population and the S33.9 citation is inherited. |
| F-A3-011 | A3 | HIGH | MERGED into F-A2-054 | — | The directors' guarantee limb of S33.9(c) is part of the same total absence of a related party note. |
| F-A3-014 | A3 | HIGH | MERGED into F-A3-013 | — | The absent deferred tax policy is one limb of the single deferred tax failure. |
| F-A3-015 | A3 | HIGH | MERGED into F-A3-013 | — | The absent temporary-difference analysis is one limb of the single deferred tax failure. |
| F-A3-016 | A3 | HIGH | MERGED into F-A1-002 | — | Same 2024 tax reconciliation defect; A1's arithmetic is fuller and the S29.41 citation is inherited. |
| F-A3-017 | A3 | MEDIUM | MERGED into F-A5-011 | — | Same unexplained 'Income not subject to tax' of 4,108,063; F-A5-011 proves no exempt income stream exists in the document, which is the stronger evidence. |
| F-A3-018 | A3 | LOW | MERGED into F-A1-014 | — | Same tax reconciliation layout defect. |
| F-A3-019 | A3 | HIGH | MERGED into F-A3-020 | — | The absent lease policy and the absent lease disclosures are one omission under Section 20. |
| F-A3-021 | A3 | MEDIUM | MERGED into F-A2-050 | — | Same 'no commitments' contradiction; F-A2-050 quantifies it from the purchase order ledger. |
| F-A3-022 | A3 | HIGH | MERGED into F-A1-009 | — | The S17.31 rate-disclosure gap concerns the same leasehold land charge; folded into the survivor with the derived 1.28% rate. |
| F-A3-028 | A3 | HIGH | MERGED into F-A3-029 | — | Financial assets, PPE and inventories pledged under the same debenture are one disclosure omission, not three. |
| F-A3-030 | A3 | HIGH | MERGED into F-A3-029 | — | Inventories pledged under the same debenture; one disclosure omission. |
| F-A3-031 | A3 | MEDIUM | MERGED into F-A1-012 | — | Same collateral-paragraph bank mismatch. |
| F-A3-033 | A3 | MEDIUM | MERGED into F-A3-036 | — | One of the wrong-framework references folded into the single compliance-statement finding. |
| F-A3-035 | A3 | HIGH | MERGED into F-A3-034 | — | The bare going concern assertions are the same omission seen from the directors' report side. |
| F-A3-037 | A3 | MEDIUM | MERGED into F-A3-036 | — | IAS 10 citation is one instance of the same wrong-framework pattern. |
| F-A3-038 | A3 | HIGH | MERGED into F-A3-051 | — | The S32.9 authorisation date cannot be disclosed because every approval date is blank; one finding. |
| F-A3-041 | A3 | MEDIUM | MERGED into F-A3-040 | — | Both are the Note 3 revenue caption and disaggregation failure under S23.30. |
| F-A3-048 | A3 | MEDIUM | MERGED into F-A2-045 | — | Same 150,000 intangible impairment; the ledger shows it is a disposal loss. |
| F-A3-049 | A3 | MEDIUM | MERGED into F-A1-003 | — | Same incoherent share capital note; A1 carries the arithmetic. |
| F-A3-050 | A3 | MEDIUM | MERGED into F-A4-003 | — | Same Note 14 mislabelled total. |
| F-A4-001 | A4 | HIGH | MERGED into F-A1-006 | — | Same KES 1 balance sheet break; A1 flagged the severity-rule conflict explicitly and carries both columns. |
| F-A4-002 | A4 | HIGH | MERGED into F-A3-001 | — | Same absent auditor's report; A3 carries the statutory and ISA basis. |
| F-A4-004 | A4 | HIGH | MERGED into F-A5-007 | — | Same 6,210,558 charge that appears in no 2024 expense note; F-A5-007 foots all four 2024 expense notes to prove it. |
| F-A4-005 | A4 | HIGH | MERGED into F-A1-002 | — | Same 2024 tax reconciliation defect. |
| F-A4-006 | A4 | HIGH | MERGED into F-A1-004 | — | Same blank unrealised exchange adjustment line. |
| F-A4-007 | A4 | HIGH | MERGED into F-A5-032 | — | Same negative balances inside trade and other payables; A4's HIGH does not survive calibration (see the survivor's rationale). |
| F-A4-008 | A4 | HIGH | MERGED into F-A3-043 | — | Same 'Kshs XXXX' contingent liability placeholders. |
| F-A4-009 | A4 | HIGH | MERGED into F-A3-051 | — | Same blank approval dates and unsigned signature lines. |
| F-A4-010 | A4 | MEDIUM | MERGED into F-A1-012 | — | Same bank-identity mismatch between the principal bankers page and Note 18. |
| F-A4-011 | A4 | MEDIUM | MERGED into F-A1-012 | — | Same collateral paragraph naming Bank of Baroda and Prime Bank. |
| F-A4-012 | A4 | MEDIUM | MERGED into F-A1-012 | — | Same bank-identity mismatch, extended to Note 22. |
| F-A4-013 | A4 | MEDIUM | MERGED into F-A3-040 | — | Same 'plumbing services' revenue caption. |
| F-A4-014 | A4 | MEDIUM | MERGED into F-A2-045 | — | Same 150,000 intangible impairment. |
| F-A4-015 | A4 | MEDIUM | MERGED into F-A2-015 | — | Same unchanged 'Materials' balance; F-A2-015 supplies the ledger cause. |
| F-A4-016 | A4 | MEDIUM | MERGED into F-A2-027 | — | Same frozen provision and frozen related party receivable. |
| F-A4-017 | A4 | MEDIUM | MERGED into F-A1-003 | — | Same arithmetically impossible share capital note. |
| F-A4-018 | A4 | MEDIUM | MERGED into F-A5-032 | — | Same negative payroll liabilities inside payables. |
| F-A4-020 | A4 | MEDIUM | MERGED into F-A3-053 | — | Same non-existent page cross-references. |
| F-A4-021 | A4 | MEDIUM | MERGED into F-A3-053 | — | Same 'pages 7 to 24' approval scope defect. |
| F-A4-022 | A4 | MEDIUM | MERGED into F-A3-054 | — | Same singular-director drafting defect. |
| F-A4-023 | A4 | MEDIUM | MERGED into F-A3-054 | — | Same singular-director defect in the responsibility statement. |
| F-A4-024 | A4 | MEDIUM | MERGED into F-A2-050 | — | Same 'no commitments' contradiction. |
| F-A4-025 | A4 | MEDIUM | MERGED into F-A3-036 | — | Same IAS 10 citation under a wrong framework. |
| F-A4-026 | A4 | MEDIUM | MERGED into F-A3-045 | — | Same unquantified comparatives note. |
| F-A4-027 | A4 | MEDIUM | MERGED into F-A4-034 | — | Working paper caption left in a published note; folded into the single workpaper-residue finding. |
| F-A4-028 | A4 | LOW | MERGED into F-A1-007 | — | One of the 18 KES 1 breaks. |
| F-A4-029 | A4 | LOW | MERGED into F-A1-013 | — | Same 150 depreciation difference. |
| F-A4-030 | A4 | LOW | MERGED into F-A1-007 | — | A subset (eleven) of the 18 KES 1 breaks A1 enumerated across 167 checks. |
| F-A4-031 | A4 | LOW | MERGED into F-A4-044 | — | Cover-page date format; folded into the caption-consistency finding. |
| F-A4-032 | A4 | LOW | MERGED into F-A3-061 | — | Same 'XXXXXX Branch' placeholder. |
| F-A4-033 | A4 | LOW | MERGED into F-A3-052 | — | Same single signature line for two named directors. |
| F-A4-035 | A4 | LOW | MERGED into F-A3-057 | — | Same revaluation line under the cost model. |
| F-A4-036 | A4 | LOW | MERGED into F-A3-058 | — | Same mislabelled subtotal. |
| F-A4-037 | A4 | LOW | MERGED into F-A3-058 | — | Same closing caption defect. |
| F-A4-038 | A4 | LOW | MERGED into F-A4-044 | — | Note title versus income statement caption; folded into the caption-consistency finding. |
| F-A4-039 | A4 | LOW | MERGED into F-A4-044 | — | Note title versus income statement caption; folded into the caption-consistency finding. |
| F-A4-040 | A4 | LOW | MERGED into F-A4-044 | — | Note 10 'losses' lead-in against gains; folded into the caption-consistency finding. |
| F-A4-041 | A4 | INFO | MERGED into F-A4-044 | — | Capitalisation nit; folded into the caption-consistency finding. |
| F-A4-042 | A4 | INFO | MERGED into F-A4-044 | — | Singular/plural note title; folded into the caption-consistency finding. |
| F-A4-043 | A4 | INFO | MERGED into F-A4-044 | — | 'Inventory' versus 'Inventories'; folded into the caption-consistency finding. |
| F-A4-045 | A4 | INFO | MERGED into F-A4-034 | — | Note 18 duplicated subtotal; a layout defect folded into the residue finding. |
| F-A4-046 | A4 | INFO | MERGED into F-A4-034 | — | 'coirse' typo; genuine (checked against the watermark table — not a D/R/A/F/T artifact) and folded in. |
| F-A4-047 | A4 | INFO | MERGED into F-A4-034 | — | Doubled possessive apostrophe; genuine and folded in. |
| F-A4-048 | A4 | INFO | MERGED into F-A3-054 | — | Subject-verb disagreement repeating the singular-director defect. |
| F-A4-050 | A4 | LOW | MERGED into F-A4-034 | — | Orphan heading in Policy 1.3; folded into the residue finding. |
| F-A4-051 | A4 | INFO | MERGED into F-A3-047 | — | Same policy/note numbering collision. |
| F-A4-052 | A4 | INFO | MERGED into F-A3-047 | — | Same absence of Notes 1 and 2. |
| F-A4-053 | A4 | INFO | MERGED into F-A4-044 | — | Policy heading omits 'Property'; folded into the caption-consistency finding. |
| F-A4-054 | A4 | INFO | MERGED into F-A3-036 | — | Reference to a statement the entity does not present; wrong-framework template residue. |
| F-A4-055 | A4 | LOW | MERGED into F-A3-036 | — | 'Available-for-sale' is an IAS 39 category; wrong-framework residue. |
| F-A4-056 | A4 | LOW | MERGED into F-A3-036 | — | Same IFRIC compliance claim. |
| F-A4-057 | A4 | INFO | MERGED into F-A3-036 | — | Share premium policy for a balance the entity does not have; template residue. |
| F-A4-058 | A4 | LOW | MERGED into F-A3-039 | — | Same stage-of-completion criterion applied to the sale of goods. |
| F-A4-059 | A4 | LOW | MERGED into F-A1-014 | — | Same slipped label line in the tax reconciliation. |
| F-A4-060 | A4 | INFO | MERGED into F-A4-034 | — | Duplicated line in Note 12(i); folded into the residue finding. |
| F-A4-061 | A4 | INFO | MERGED into F-A4-034 | — | Mis-ordered responsibility list numeral; folded into the residue finding. |
| F-A4-062 | A4 | INFO | MERGED into F-A3-054 | — | Same singular/plural defect in the statutory confirmation. |
| F-A4-063 | A4 | INFO | MERGED into F-A4-044 | — | Index versus statement heading; folded into the caption-consistency finding. |
| F-A4-064 | A4 | LOW | MERGED into F-A3-005 | — | The prior-year audit fee against a first-year appointment is the ISA 510 / ISA 710 point A3 frames properly. |
| F-A4-065 | A4 | LOW | MERGED into F-A3-059 | — | The treatment is expressly permitted by S7.2; A3 frames it correctly as a missing policy description rather than an error. |
| F-A4-066 | A4 | LOW | MERGED into F-A1-009 | — | Same leasehold land depreciation restart. |
| F-A4-067 | A4 | INFO | MERGED into F-A2-055 | — | Same interest charge / interest paid identity. |
| F-A4-068 | A4 | INFO | MERGED into F-A4-034 | — | '(analysis below)' left in a caption; folded into the residue finding. |
| F-A4-070 | A4 | LOW | MERGED into F-A3-020 | — | The lessor relationship with no lease disclosure is part of the Section 20 omission. |
| F-A4-071 | A4 | INFO | MERGED into F-A4-044 | — | Title capitalisation; folded into the caption-consistency finding. |
| F-A5-001 | A5 | HIGH | MERGED into F-A3-001 | — | Same absent auditor's report, and A5's 695,843,502 monetary effect is total assets, not a misstatement. |
| F-A5-002 | A5 | HIGH | MERGED into F-A3-051 | — | Same unsigned and undated approval. |
| F-A5-003 | A5 | HIGH | MERGED into F-A3-034 | — | Same bare going concern assertion; A3 anchors it in S3.8-3.9. |
| F-A5-004 | A5 | HIGH | MERGED into F-A3-024 | — | Same non-current classification of shareholder loans; A3 cites S4.7. |
| F-A5-005 | A5 | HIGH | MERGED into F-A2-035 | — | Same financing mis-split. A5's characterisation as 'an undisclosed non-cash transfer of bank debt to the directors' DOES NOT SURVIVE: A2 proves both closing balances reproduce from the ledger exactly, so the error is confined to the cash flow derivation; the hypothesis is preserved on the survivor as an open question only. |
| F-A5-006 | A5 | HIGH | MERGED into F-A2-027 | — | Same frozen provision; the ledger version carries named stale balances. |
| F-A5-008 | A5 | HIGH | MERGED into F-A2-015 | — | 'No evidence a physical count occurred' is now evidenced: the balance is a two-journal suspense account with zero stock-ledger support. |
| F-A5-009 | A5 | HIGH | MERGED into F-A6-002 | — | The 'no finished goods' question is answered by the stock ledger — finished goods exist (IsinyaFG 19,296,492, MsaFG 1,608,035) inside the line captioned work in progress. |
| F-A5-010 | A5 | MEDIUM | MERGED into F-A4-003 | — | Same Note 14 mislabelled total. |
| F-A5-012 | A5 | HIGH | MERGED into F-A1-002 | — | Same 2024 tax reconciliation defect. |
| F-A5-013 | A5 | HIGH | MERGED into F-A3-013 | — | Same nil deferred tax; A3 cites S29.15-16 and establishes non-recognition is not a policy choice. |
| F-A5-014 | A5 | HIGH | MERGED into F-A2-054 | — | Same absent related party note; A2 enumerates the population from the ledger. |
| F-A5-015 | A5 | HIGH | MERGED into F-A3-010 | — | Same missing key management personnel disclosure; A3 cites S33.7. |
| F-A5-018 | A5 | HIGH | MERGED into F-A2-024 | — | The unexplained 4.5-point gross margin movement worth 21,143,164 is explained: 23,130,256 was credited to cost of sales by entries created after 1 June 2026 and backdated into FY2025. |
| F-A5-021 | A5 | HIGH | MERGED into F-A1-004 | — | Same omitted unrealised exchange adjustment; A1 proves the 2024 operating section foots only because it was omitted. |
| F-A5-022 | A5 | HIGH | MERGED into F-A2-046 | — | 'Retranslation was not performed' is contradicted by the ledger: net FX of 86,358 reproduces and a USD bank revaluation journal exists (ACC-JV-2026-03142); only the realised / unrealised split is unsupported. |
| F-A5-023 | A5 | HIGH | MERGED into F-A3-040 | — | Same 'plumbing services' revenue caption. |
| F-A5-024 | A5 | HIGH | MERGED into F-A2-050 | — | Same 'no commitments' contradiction; A2 quantifies it. |
| F-A5-025 | A5 | HIGH | MERGED into F-A3-043 | — | Same 'Kshs XXXX' contingent liabilities. |
| F-A5-026 | A5 | HIGH | MERGED into F-A1-012 | — | Same bank-name mismatch across four sections. |
| F-A5-027 | A5 | HIGH | MERGED into F-A3-023 | — | Same absence of terms for 503,298,232 of debt; A3 cites S11.42 and S11.45. |
| F-A5-028 | A5 | HIGH | MERGED into F-A3-045 | — | Same unquantified comparatives note. |
| F-A5-030 | A5 | HIGH | MERGED into F-A3-006 | — | Same s.624(3) small companies claim; A3 states the statutory basis, unsourced thresholds and all. |
| F-A5-031 | A5 | HIGH | MERGED into F-A3-025 | — | Same omission of credit and liquidity risk; A3's MEDIUM is correct because the IFRS for SMEs contains no IFRS 7 equivalent. |
| F-A5-033 | A5 | MEDIUM | MERGED into F-A1-009 | — | Same leasehold land depreciation restart. |
| F-A5-034 | A5 | MEDIUM | MERGED into F-A2-045 | — | Same 150,000 intangible impairment; the ledger shows a disposal loss. |
| F-A5-035 | A5 | LOW | MERGED into F-A3-057 | — | Same revaluation OCI line. |
| F-A5-036 | A5 | LOW | MERGED into F-A1-013 | — | Same 150 depreciation difference. |
| F-A5-040 | A5 | LOW | MERGED into F-A3-053 | — | Same non-existent page cross-references. |

## KILLED — 3 findings

The hard rule was applied: incomplete evidence produced UNVERIFIED, never a kill. All three kills are false positives or pure duplication.

| ID | Agent | Filed | DECISION | New severity | Rationale |
|---|---|---|---|---|---|
| F-A4-049 | A4 | LOW | KILLED | — | FALSE POSITIVE: the first sentence is expressly scoped to contingencies 'arising from legal claims' and the guarantees disclosed two lines later are not legal claims, so the two statements do not contradict each other — A4's own evidence concedes the point. |
| F-A4-069 | A4 | INFO | KILLED | — | NOT A DEFECT: an index conventionally lists neither itself nor the cover page, and printed page numbering starting on the index is a normal presentation choice; the substantive pagination problem is F-A3-053. |
| F-A5-041 | A5 | HIGH | KILLED | — | PURE AGGREGATION: a register that indexes findings reported individually elsewhere (F-A3-024, F-A2-054, F-A3-013, F-A3-020, F-A3-025 and others), contributing no independent evidence and admitting of no separate correction; killed as duplication, not for want of evidence. |

---

## NEW findings raised by A6 — 4

| ID | Severity | Monetary effect | Title |
|---|---|---|---|
| F-A6-002 | HIGH | 64,948,033 | Note 14's 'Work in progress' of 64,948,033 is the entire physical stock ledger, finished goods included — the entity does hold finished goods and both inventory captions are wrong |
| F-A6-003 | HIGH | 20,647,275 | The FY2024 comparative column is unusable as presented: eleven separate ledger differences plus 4,654,955 of admitted 2024 errors pushed into FY2025 require retrospective restatement under S10.21 |
| F-A6-001 | HIGH | 5,732,837 | The FY2025 tax charge of 4,669 is computed on a profit base the ledger does not support and is itself unposted — potential current tax understatement of about 5,732,837 |
| F-A6-004 | MEDIUM | 1,132,000 | The audit fee provision was released, not created: 1,132,000 was debited to the audit fee provision and credited to cost of sales on 2026-07-29, while the 250,000 disclosed for FY2025 has no ledger entry at all |

### F-A6-001 — HIGH — the tax charge is computed on a base the ledger does not support and is itself unposted

Three facts were each reported separately and never joined. (a) Note 12 reconciles from a profit before tax of 12,557,005; the ledger result is 31,666,461 (F-A2-009, orchestrator re-derived). (b) The 4,669 charge is not posted anywhere — accounts 5.2.03.01.01 and 2.2.03.02 both stand at 0.00 (F-A2-047, A2 Query 14). (c) The only FY2025 movement on the income tax provision account is a **debit** of 538,789 on 2026-07-29 with the credit taken to cost of sales (A2 Query 10). Depreciation is added back in a tax computation in any event, so on the ledger result the taxable base is understated by up to 19,109,456 — about **5,732,837** of current tax at 30%, 3.3× performance materiality, before capital allowances. The tax line, the tax current account and the reconciliation are all constructed outside the accounting records.

### F-A6-002 — HIGH — "Work in progress" is the whole stock ledger, and the finished goods A5 said were missing are inside it

GL account 1.2.02.03 is named **"Stocks"** and stands at exactly 64,948,033 — the figure the draft captions "Work in progress". The Stock Ledger values 22 warehouses at 62,824,674, and those warehouses include **IsinyaFG 19,296,492 and MsaFG 1,608,035 (finished goods)**, IsinyaRM 18,379,278 and MsaRM 2,460,325 (raw materials), Tools & Spares 4,128,545, Recycling 3,373,846 and eight production warehouses. So both captions in Note 14 are wrong, not one: "Materials" is a journal-created suspense account (F-A2-015) and "Work in progress" is everything the company physically holds. F-A5-009 asked why a tank manufacturer reports no finished goods; the answer is that it holds at least 20,904,527 of them and discloses them as work in progress. Residual GL-to-Stock-Ledger difference on this account: 2,123,359. F-A5-009 merged in.

### F-A6-003 — HIGH — the FY2024 comparative column is unusable and requires retrospective restatement

Eleven ledger differences on the comparative column were reported individually and no agent stated the aggregate: profit 5,651,922; equity 20,647,275 (negative in the ledger at both dates); total assets 18,271,508; PPE 20,100,752; payables 2,644,693; receivables 774,217; inventory 1,121,796; cash 398,600; rental income 585,000; depreciation double-posted 5,114,614; plus a 6,210,558 bad debt charge that appears in no 2024 expense note and a 2,829,755 tax reconciliation against a nil charge — and 4,654,955 of errors the entity itself labels 2024 errors pushed into FY2025 cost of sales by a journal created 2026-07-29. Note 23 discloses no restatement at all. The comparative column is neither the prior year as reported nor a restated prior year, which engages S10.21 retrospective restatement and S10.23 disclosure, and makes the opening balances an ISA 510 scope matter in a first-year engagement that the absent auditor's report cannot address.

### F-A6-004 — MEDIUM — the audit fee provision was released to cost of sales, not created

Journal ACC-JV-2026-04193-2 (created 2026-07-29, posted 2025-12-31) contains "Dr Audit fee provision 1,132,000" with the credit to Cost of Goods Sold. The ledger therefore contains **no** FY2025 audit fee expense at all — the 250,000 in Note 6 is one of only two items reconciling ledger profit to the draft (F-A2-042) — and instead releases 1,132,000 of a pre-existing provision into cost of sales five days before the draft. The Companies Act auditor's-remuneration disclosure is unsupported in both directions.

---

## Residual risk — the three most likely undetected material misstatements

Basis: 17 of 30 permitted ERP queries were used, so 13 remain. Seven ERP-testable claims were never reached — **CR-015** (FX retranslation), **CR-029 / CR-030 / CR-136 / CR-137** (tax current account mapping and the 66,956 payment), **CR-115** (indirect salaries +176%) and **CR-178** (other payables 6,508,801). The three areas below are ranked by exposure × absence of testing, not by suspicion.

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

