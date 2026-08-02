# 00 — Document Structure Map

**Entity:** Astral Industries Limited
**Period:** FY ended 31 December 2025
**Draft file:** `Astral_Industries_Limited__FY_2025_draft_6_260802_181353.pdf` (draft 6)
**Extraction:** `pdfplumber` layout mode, page-indexed, 20 PDF pages, text layer intact on every page. No OCR required. Extraction confidence: **high**.

---

## 1. Extraction artifact — READ BEFORE REVIEWING TEXT FINDINGS

The PDF carries a large diagonal **"DRAFT"** watermark. Its glyphs (`D`, `R`, `A`, `F`, `T`) sit in the text layer and interleave with body text during extraction. Confirmed artifacts include:

| Extracted | Actual text | Page |
|---|---|---|
| `EquityF Bank (Kenya) Limited` | Equity Bank (Kenya) Limited | 3 |
| `as set out iTn page 2` | as set out in page 2 | 4 |
| `material evAent` | material event | 4 |
| `accounting poliFcies` | accounting policies | 10 |
| `annual finanRcial statements` | annual financial statements | 10 |
| `best reTflects the pattern` | best reflects the pattern | 11 |
| `necessary tTo make the sale` | necessary to make the sale | 13 |
| `during the year endedF 31 December` | during the year ended 31 December | 20 |
| `Contingent liabilities D` | Contingent liabilities | 20 |

Isolated capitals `T F A R D` appearing alone on a line are watermark residue, not content.

**These are NOT drafting defects and must not be reported as such.** Genuine textual defects are recorded separately below and in the findings register.

---

## 2. Section map (PDF page → printed page)

| PDF p. | Printed p. | Section | Status |
|---|---|---|---|
| 1 | — | Cover: "ASTRAL INDUSTRIES LIMITED / Annual Financial Statements / For the year ended 31 December, 2025" | present |
| 2 | 1 | Index | present |
| 3 | 2 | Corporate Information | present |
| 4 | 3 | Director's Report | present |
| 5 | 4 | Statement of Director's Responsibility | present |
| — | **5–6** | **Independent Auditors' Report** | **ABSENT** |
| 6 | 7 | Statement of Profit or Loss and Other Comprehensive Income | present |
| 7 | 8 | Statement of Financial Position | present |
| 8 | 9 | Statement of Changes in Equity | present |
| 9 | 10 | Statement of Cash Flows | present |
| 10–14 | 11–15 | Accounting Policies (1 … 2.4) | present |
| 15–20 | 16–21 | Notes 3 – 25 | present |
| — | 22–24 | referenced by every statement footer ("pages 7 to 24") | **do not exist** |

The printed page sequence runs 1, 2, 3, 4, **7**, 8, 9, 10 … — the document itself skips printed pages 5 and 6.

## 3. Opinion type as drafted

**Cannot be determined.** The Independent Auditors' Report is indexed at pages 5–6 but is not present in the PDF. There is no opinion paragraph, no basis-for-opinion, no responsibilities section, no engagement partner or signature block, and no place or date of signing anywhere in the document.

Consequently the following are **untestable in this draft** and are recorded as scope limitations, not as clean results:
- ISA 700/701/705/706 report elements and opinion wording
- Key audit matters (if applicable to this engagement)
- Auditor's going concern reporting under ISA 570
- Auditor's responsibilities for other information (ISA 720) over the Director's Report
- Engagement partner name, signature, place and date (Kenyan Companies Act s.731; ISA 700.46–49)

## 4. Note numbering

Notes are numbered **3 to 25**. There is no Note 1 and no Note 2 — the Accounting Policies section is numbered independently (1, 1.1 … 2.4), so the two sequences collide: an "accounting policy 2.0 Revenue" and a "Note 3 Revenue" both exist. The primary statements reference note numbers 3–20 only.

## 5. Expected under IFRS for SMEs + Kenyan Companies Act 2015 but ABSENT

| # | Required disclosure | Basis | Why it is expected here |
|---|---|---|---|
| 1 | **Independent Auditor's Report** | Companies Act 2015 ss.709–731; ISA 700 | Indexed at pp.5–6, physically absent |
| 2 | **Related party disclosures** | IFRS for SMEs S33 | Shareholder loans 395,663,090 (12.3× equity); related party receivables 272,578; directors' personal guarantees cited in the Note 18 collateral paragraph |
| 3 | **Key management personnel / directors' remuneration** | IFRS for SMEs S33.7; Companies Act 2015 | Note 7 discloses 43.7m of staff costs with no KMP split |
| 4 | **Deferred tax** | IFRS for SMEs S29 | Nil deferred tax recognised against 370.9m PPE, with accelerated capital allowances of 362,069 (2025) and 1,301,903 (2024) explicitly disclosed in Note 12 |
| 5 | **Lease disclosures (lessee and lessor)** | IFRS for SMEs S20 | Policy 1.1 states the company is "party to leasing arrangements, both as a lessee and as a lessor"; no lease note exists; Note 21 asserts no commitments |
| 6 | **Credit risk and liquidity risk** | IFRS for SMEs S11.40–11.48 | Policy 2.4 covers only currency and interest rate risk; receivables 177.2m with a static 6.2m provision; current liabilities 177.9m |
| 7 | **Receivables ageing** | IFRS for SMEs S11.41 | Provision unchanged at 6,210,558 while gross receivables rose 50.6m |
| 8 | **Terms of borrowings** — interest rates, maturity profile, repayment schedule | IFRS for SMEs S11.42 | Notes 18 and 19 give balances only for 503.3m of debt |
| 9 | **Assets pledged as security — carrying amounts** | IFRS for SMEs S17.32(a), S13.22(e) | Note 18 collateral paragraph describes a legal charge over properties and a debenture over movable assets, but no carrying amount of pledged PPE or inventory is given |
| 10 | **Quantification of contingent liabilities** | IFRS for SMEs S21.15 | Note 22 states guarantees and a letter of credit "amounting to Kshs XXXX" |
| 11 | **Going concern support** | IFRS for SMEs S3.8–3.9 | Assertion made with no disclosure of the basis, given 663.7m liabilities against 32.1m equity |
| 12 | **Average number of employees** | Companies Act 2015 | Not disclosed |
| 13 | **Revenue disaggregation / segment information** | IFRS for SMEs S23.30 | Single line, and captioned inconsistently with the stated principal activity |
| 14 | **Intangible assets policy** | IFRS for SMEs S18 | Note 8 records a 150,000 "Impairment loss on intangible asset" in 2024 with no such asset or policy anywhere |
| 15 | **Statement of comparative-figure restatement detail** | IFRS for SMEs S10.13 | Note 23 asserts comparatives "have been adjusted" with no nature or amount |

## 6. Genuine unresolved placeholders (not watermark artifacts)

| Page | Text | Field |
|---|---|---|
| 3 | `XXXXXX Branch` | I & M Bank branch |
| 20 | `guarantees amounting to Kshs XXXX` | Note 22 contingent liability |
| 20 | `Letter of Credit amounting to Kshs XXXX` | Note 22 contingent liability |
| 4 | `on __________________, 2026` | Director's report approval date |
| 5 | `on ___________________ 2026` | Responsibility statement approval date |
| 7 | `on the ____________________ , 2026` | SOFP approval date |
| 4, 5, 7 | `________________________` | Unsigned director signature lines |

## 7. Presentation basis

- **Currency:** Kenyan Shillings, **whole shillings** (Accounting Policy 1, printed p.11: "rounded off to the nearest Shilling"). Note column headings read "Kshs". The draft is **not** in thousands.
- **ERP units:** also whole shillings (`Company.default_currency = KES`). **Normalisation factor between draft and ERP = 1.**
- **Rounding tolerance applied:** KES 1.
