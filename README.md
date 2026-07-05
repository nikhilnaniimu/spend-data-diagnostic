# StrateraQ Spend Data Diagnostic

**Live tool:** https://YOURUSERNAME.github.io/spend-data-diagnostic/
**California analysis (USD 151.2B, Grade A):** [PDF article](https://YOURUSERNAME.github.io/spend-data-diagnostic/StrateraQ-Field-Notes-01.pdf) &middot; [HTML report](https://YOURUSERNAME.github.io/spend-data-diagnostic/california-report.html) &middot; [raw results JSON](california-results.json)
**Reproduce it:** download the official dataset from [data.ca.gov](https://data.ca.gov/dataset/purchase-order-data) and drop it into the tool.

> After enabling GitHub Pages, edit this file and replace YOURUSERNAME with your GitHub username (2 minutes, instructions in the repo).

---

Score your procurement spend data's readiness for AI. Everything runs inside your browser; your file is never uploaded anywhere.

---

## Before you start

**What you need**
- A spend extract in CSV or TSV format (any delimiter works; the parser auto-detects it)
- A modern browser: Chrome, Edge, Firefox, or Safari, on desktop
- Two required columns somewhere in your file: a supplier name and a transaction amount. Everything else is optional and improves the diagnostic if present.

**What you do not need**
- No account, no login, no email
- No InfoSec approval for data transmission, because there is none. The page is static; after it loads, you can switch off your Wi-Fi and the diagnostic still runs. That is the verification, not a promise.

**File size guidance**
- Tested at 300,000 lines and 60 columns (roughly 75 MB). Files of this size analyze in 10 to 30 seconds depending on your machine.
- Files up to several hundred MB will work; the parser streams in chunks and never loads the whole file into memory.
- If your extract has millions of lines, consider pulling one fiscal year first. The verdict on 12 months of data is the same verdict.

**A note on Excel files**: export your sheet as CSV first (File, Save As, CSV UTF-8). Direct .xlsx is not supported in v1.

---

## The four steps

### Step 1: Load
Drag your CSV onto the drop zone, or click Choose file.

No file handy, or want to see it work before trusting it? Click **Run demo at scale**. The tool generates a synthetic 250,000-line, 60-column spend cube in your browser, seeded with realistic problems (fragmented supplier names, duplicates, unclassified spend, bad dates), and runs the full pipeline on it. This is the fastest way to understand what you will get.

### Step 2: Map columns
The tool reads your headers and a sample of values, then auto-detects which column plays which role: Supplier, Amount, Invoice date, Category, Invoice number, PO number, Currency, Business unit.

- Each detection is labeled **auto - high** (trust it), **auto - check** (glance at it), or **not found** (map it manually if the column exists under an unusual name).
- Only **Supplier** and **Amount** are mandatory. Every other role you map unlocks an additional part of the diagnostic; anything unmapped is simply skipped, not penalized twice.
- If you have both a local-currency and a base-currency amount column, map the base-currency one. The tool prefers it automatically when the header makes it obvious (for example Amount_USD).
- All other columns, even hundreds of them, are still profiled for completeness. You map roles, not the whole file.

### Step 3: Analyze
Watch the progress bar. Two phases run: streaming aggregation through your file, then fuzzy matching of supplier name variants. For a typical 100,000-line file this takes well under a minute. The page stays responsive; do not close the tab.

### Step 4: Read the findings

**The score.** A 0 to 100 readiness score with a letter grade, built from six weighted dimensions:

| Dimension | Weight | What it measures |
|---|---|---|
| Supplier master integrity | 25% | How many suppliers hide under multiple name variants, and the spend affected |
| Classification coverage | 20% | Share of spend (not lines) carrying a usable category; placeholders like UNCLASSIFIED count as junk |
| Critical field completeness | 20% | Fill rates of the key mapped fields |
| Duplicate exposure | 15% | Lines sharing supplier + invoice number + amount with another line |
| Amount integrity | 10% | Non-numeric, zero, and negative values |
| Date integrity | 10% | Missing or unparseable dates |

Rough grade interpretation: **A** means your data is genuinely AI-ready and rare. **B** means minor cleanup. **C** means fix the foundation in parallel with any AI initiative. **D or E** means an AI initiative on this data will automate the mess, not fix it.

**The column barcode.** One thin slat per column in your file; height and color show fill rate. Wide extracts with dozens of near-empty ghost columns are visible in a single glance. Hover any slat for the column name and exact fill rate.

**The findings cards.** Plain-language statements with the numbers inline: fragmentation spend at stake, uncategorized spend value, potential duplicate value, credit-memo counts, PO coverage, multi-currency warnings.

**The consolidation table.** Your top 15 fragmented suppliers by spend, with sample name variants shown so you can immediately judge whether the match is right.

---

## What to expect (and what not to)

**Expect**
- A directional, quantified readiness verdict you can defend in a leadership conversation
- Concrete, exportable evidence: which suppliers to consolidate, how much spend is unclassified, what the duplicate exposure looks like
- The same result every time on the same file; the analysis is deterministic

**Do not expect**
- An audit finding. Duplicate detection flags lines sharing supplier, invoice number, and amount; legitimate cases exist (installment billing, split postings). Treat it as a review queue, not a conclusion.
- Perfect fuzzy matching. The matcher is deliberately conservative to avoid merging genuinely different vendors. A handful of true variants may stay unmerged (for example a name and its abbreviation, like HP vs HP Enterprise). Missing a match is a smaller error than inventing one.
- Currency conversion. If your file mixes currencies and you map a local-amount column, totals are summed as-is and the tool warns you. Map a base-currency column for spend-true numbers.
- Analysis of what the data means. This measures whether your data can support analytics and AI, not what your category strategy should be.

---

## Take the evidence with you

- **Download report**: a self-contained HTML file with the score, all findings, and the consolidation table. Opens in any browser, prints cleanly to PDF, ready to attach to an email or a business case.
- **Consolidation CSV**: every fragmented supplier cluster with all name variants, ready for your MDM or supplier-master cleanup workstream.

Both files are generated locally in your browser, like everything else.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "Supplier and Amount columns are required" | Map both in Step 2; they are the minimum viable diagnostic |
| Score seems harsh | Check Step 2 first. An unmapped category or invoice column scores as absent. Remap and rerun. |
| Amounts flagged as invalid | Values like "N/A", text in the amount column, or unusual formats. The tool handles currency symbols, thousands separators, and accounting-style (500) negatives. |
| Very slow or tab warns about memory | Extremely large files (millions of lines) with an invoice column mapped build a large duplicate-tracking index. Try one fiscal year, or unmap the invoice column to skip duplicate detection. |
| Page will not load the tool at all | The page pulls one open-source library (PapaParse) and fonts from public CDNs on first load. Load it once with internet, then it runs offline. |

---

## Methodology, for the skeptics

Single-pass streaming aggregation over the file. Supplier matching: names are normalized (case, punctuation, legal-form suffixes like Inc, Ltd, GmbH, Pvt Ltd), grouped by prefix blocking, then compared with token-aligned Jaro-Winkler similarity at a 0.93 threshold, with short tokens requiring exact equality to prevent false merges. Duplicate detection keys on normalized supplier + invoice number + amount. Scores are weighted, clamped linear transforms of the underlying rates, spend-weighted where spend is what matters.

Found a bug or a file it handles badly? That feedback is the point. Reach out.
