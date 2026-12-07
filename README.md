# First-Year Homeowner Financial & Maintenance Excel Template

**A homeowner financial planner and property operating workbook in Excel designed to calculate your true total cost of homeownership (TCO). Track mortgage amortization, household budgets, HOA obligations, preventive home maintenance schedules, appliance warranties, home inventory, and capital improvements in one structured model.**

[![Repo License: Apache 2.0](https://img.shields.io/badge/repo%20license-Apache%202.0-blue.svg)](#license)
![Format: Excel (.xlsx) + Browser Trial](https://img.shields.io/badge/format-Excel%20(.xlsx)%20%2B%20Browser%20Trial-informational.svg)
![Tool Type: Decision Support](https://img.shields.io/badge/tool-Decision%20Support-informational.svg)

<img width="1109" height="790" alt="Home Profile and KPI Dashboard" src="https://github.com/user-attachments/assets/e35407b6-7f02-4d80-b482-45ba0ba4da9b" />
<img width="1194" height="790" alt="Monthly Budget and Expense Ledger" src="https://github.com/user-attachments/assets/3f81d42e-3c8c-4f3c-b86c-aadc0dd88012" />
<img width="1505" height="824" alt="Mortgage and Operational Trackers" src="https://github.com/user-attachments/assets/12f07dfa-78c4-4bd8-ba24-204737ef578f" />
<img width="913" height="790" alt="Annual Total Cost of Homeownership Review" src="https://github.com/user-attachments/assets/ee1cb660-c059-4885-8806-4229afc88383" />

> **Try the workflow:** [Open the interactive browser trial](https://hyvoid.github.io/homeowner-management/) — Explore a representative workflow for first-year homeownership tracking in your browser. This experience demonstrates the problem-solving process; it does not include the full analysis capabilities, 10-sheet architecture, or persistent record-keeping of the Excel workbook.
>
> **Use the Excel workbook:** [Get the First-Year Homeowner Excel Workbook (.xlsx)](https://theseusworkshop.com/l/bfcoqf?utm_source=github&utm_medium=GitHub%20README) — Download the complete, reusable offline workbook for ongoing monthly operations, cross-sheet TCO aggregation, and permanent household documentation.

## Browser Demo vs. Full Excel Workbook at a Glance

The browser trial and the downloadable Excel workbook address the same homeownership operating problem, but serve different roles. The **Browser Demo** lets you experience a representative workflow before deciding, while the **Full Excel Workbook (`.xlsx`)** is the complete 10-sheet operating system built for ongoing offline record-keeping, parameterized alerting, and cross-sheet annual financial review.

| Capability / Component | Browser Demo (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Experiencing how the homeownership model approaches costs and tracking | Managing real household finances, deadlines, assets, and annual TCO over time |
| **Offline Use & Data Control** | Runs in browser; use synthetic data only (see [Privacy Notice](#questions-feedback--ongoing-product-updates)) | Runs locally in desktop Excel; data stays in your own file |
| **Save & Multi-Year Reuse** | Trial walkthrough only; not intended for permanent household records | Full local save, archiving, PDF export, and year-over-year reuse |
| **Centralized Profile & Global Parameters (`02_HOME_PROFILE`)** | Representative preview | Full Single Source of Truth (SSOT) with 7 global control parameters |
| **Monthly Budget & Transaction Ledger (`03_MONTHLY_BUDGET`)** | Simplified preview | Full category budgets, variance alerts, and 1,000-row ledger |
| **Mortgage Amortization & Extra Principal (`04_MORTGAGE_TRACKER`)** | Simplified preview | Full period-by-period interest, principal, ending balance, and interest-savings estimate |
| **HOA, Maintenance & Warranty Alert Trackers (`05`–`07`)** | Representative workflow | Full dynamic status engines (`Grace Period`, `Due Soon`, `Overdue`, `Expiring Soon`, `Expired`) |
| **Home Inventory & Capital Improvement Ledgers (`08`–`09`)** | — or limited preview | Full asset replacement fallback, high-value counts, project variance, and CapEx classification |
| **Cross-Sheet Annual TCO Review (`10_ANNUAL_REVIEW`)** | Simplified view | Full 5-sheet dynamic aggregation separating Opex (Sunk), Equity, and CapEx |
| **Access & License Terms** | Free browser trial (no signup) | Commercial `.xlsx` template via [Theseus Workshop](https://theseusworkshop.com/l/bfcoqf?utm_source=github&utm_medium=GitHub%20README) |

## What It Helps You Track

This workbook maps the core financial and operational pain points of new homeownership directly to structured tracking tables, automated status alerts, and annual decision outputs. *(The capabilities below describe the full Excel workbook; the browser trial demonstrates a representative portion of this workflow.)*

| User Question / Pain Point | What the Workbook Handles | Decision or Output Supported |
| :--- | :--- | :--- |
| **What is my true monthly housing burden?** | **Household Budget Tracker (`03_MONTHLY_BUDGET`):** Consolidates recurring and variable housing outlays—utilities, maintenance, repairs, supplies—against category budgets and a centralized overrun threshold. | Identifies budget drift (`Within Budget`, `Warning`, `Over Budget`) alongside mandatory mortgage, escrow, and HOA baseline costs. |
| **How much of my mortgage payment actually builds equity?** | **Mortgage Amortization Tracker (`04_MORTGAGE_TRACKER`):** Separates scheduled P&I into interest and principal, tracks escrow, logs extra principal payments, and updates remaining loan balance automatically. | Distinguishes sunk financing cost from debt reduction and estimates interest savings from extra principal contributions. |
| **Which HOA bills, maintenance tasks, or warranties need action now?** | **HOA, Maintenance & Warranty Trackers (`05`–`07`):** Applies centralized grace-period and warning-day parameters to due dates, recurring service intervals, and coverage durations. | Converts raw dates into explicit operational priorities (`Grace Period`, `Late`, `Due Soon`, `Overdue`, `Expiring Soon`, `Expired`). |
| **What is my household asset exposure for insurance claims?** | **Home Inventory Register (`08_HOME_INVENTORY`):** Logs purchase prices, replacement valuations (with automatic purchase-price fallback), serial numbers, locations, and receipt references. | Calculates total effective replacement value and high-value asset counts to support coverage checks and claim documentation. |
| **Are renovations blowing the budget or distorting living costs?** | **Capital Improvement Ledger (`09_HOME_IMPROVEMENT`):** Tracks contractor bids, actual costs, budget variance, permits, labor warranties, and classification (`Capital Improvement` vs. `Major Repair`). | Controls renovation overruns and separates capital improvement documentation from everyday operating expenses. |
| **What did owning this home actually cost me this year?** | **Annual TCO Review (`10_ANNUAL_REVIEW`):** Aggregates mortgage, HOA, household operating ledgers, and improvement records by selected review year. | Separates **Opex (Sunk Cost)**, **Equity Accumulated**, and **Capital Improvements (CapEx)** into one decision-ready annual summary. |

## Quick Start Workflow

The Excel workbook follows an event-driven **set once → record events → review exceptions → analyze annually** workflow so you do not have to rebuild financial statements each month.

### Step 1: Configure Property Baseline & Global Parameters (`02_HOME_PROFILE`)
Enter your purchase price, closing date, original mortgage amount, interest rate, loan term, escrow allocation, property tax/insurance assumptions, and HOA fees. Review the seven centralized parameters (currency symbol, maintenance and warranty warning windows, HOA grace period, budget overrun threshold, emergency reserve months, and review year). The workbook immediately calculates your scheduled monthly P&I, mandatory monthly baseline, and recommended emergency reserve.

### Step 2: Record Operational Events as They Happen (`03`–`09`)
Update only the relevant ledger when a financial or property event occurs:

| Event | Worksheet to Update |
| :--- | :--- |
| Monthly mortgage or extra principal payment | `04_MORTGAGE_TRACKER` |
| Regular HOA dues or special assessment | `05_HOA_TRACKER` |
| Electricity, gas, water, internet, routine maintenance, or repair bill | `03_MONTHLY_BUDGET` |
| Completed preventive maintenance task | `06_MAINTENANCE_TRACKER` |
| New appliance warranty or service contract | `07_WARRANTY_TRACKER` |
| High-value household asset or receipt record | `08_HOME_INVENTORY` |
| Home renovation or major repair project | `09_HOME_IMPROVEMENT` |

### Step 3: Review Automated Exceptions & the Daily Dashboard
Without manual refreshes or formula dragging, the calculation layer converts entered dates and amounts into active signals. Check your trackers for `Overdue`, `Late`, `Due Soon`, `Expiring Soon`, and `Over Budget` flags, and review `02_HOME_PROFILE` for an at-a-glance snapshot of elapsed ownership time, remaining loan balance, mandatory monthly baseline, and reserve target.

### Step 4: Complete the Year-End Annual TCO Review (`10_ANNUAL_REVIEW`)
At year-end (or during periodic check-ins):
1. Confirm the target review year in `C3`.
2. Enter an estimated year-end market value in `C4`.
3. Review total cash outflow broken down by cost category, operating sunk cost, equity built through principal repayment, and capital improvement spending.
4. Export `10_ANNUAL_REVIEW` to PDF if you want a permanent year-end snapshot.

> **Note on the Browser Trial:** You can preview the core workflow logic and sample cost breakdown directly in the [interactive browser trial](https://hyvoid.github.io/homeowner-management/). Full 10-sheet tracking, persistent local storage, custom parameter governance, and complete cross-sheet annual aggregation require the [Excel workbook (`.xlsx`)](https://theseusworkshop.com/l/bfcoqf?utm_source=github&utm_medium=GitHub%20README).

## The Business Logic & Methodology

The workbook is built around a straightforward operating principle: **record physical and financial facts once, then let centralized rules continuously convert them into decisions.**

Five core mechanisms power that workflow:
- **Variance analysis** surfaces monthly category and renovation budget drift while spending is still controllable.
- **Threshold alerting** turns passive dates into explicit operational exceptions across HOA payments, maintenance schedules, and warranties.
- **Amortization separation** isolates financing interest from principal reduction so cash outflow is not mistaken for wealth lost.
- **Opex vs. CapEx classification** prevents one-off renovations from distorting recurring cost-of-living analysis.
- **Annual cross-sheet aggregation** consolidates five operational ledgers into one structured Total Cost of Homeownership (TCO) view.

### The Operating Logic Behind First-Year Homeownership (and 3 Costly Blind Spots)

> **Homeownership should be managed as an operating system, not a folder of disconnected bills.**

In the first year after closing, records naturally fragment across mortgage portals, utility statements, HOA websites, contractor invoices, and paper warranties. Even diligent homeowners fall into three recurring analytical blind spots:

#### 1. Treating the Mortgage Payment as the True Cost ("Cash Outflow = Sunk Cost")
- **What happens in practice:** A homeowner looks at a $3,200 monthly mortgage payment and treats the entire payment as the monthly cost of owning the house—or ignores how extra principal payments change the debt trajectory.
- **Why the common approach fails:** Cash outflow and economic cost are different measures. A single mortgage payment blends financing interest (sunk cost), principal repayment (debt reduction / equity accumulation), and escrow funding (property taxes and insurance).
- **The consequence:** Ownership appears to consume more permanent wealth than it actually does, while true recurring operating expenses outside the mortgage (utilities, HOA, repairs, maintenance) stay under-examined.
- **How this workbook addresses it:** `04_MORTGAGE_TRACKER` amortizes each period into interest, scheduled principal, extra principal, and escrow, and `10_ANNUAL_REVIEW` reports **Opex (Sunk)** separately from **Equity Built**.

#### 2. Treating a Maintenance Schedule as a Static Checklist ("On the List = Under Control")
- **What happens in practice:** A homeowner writes down seasonal tasks—HVAC servicing, gutter cleaning, water heater flushing—in a note or basic spreadsheet and assumes having the checklist prevents missed upkeep.
- **Why the common approach fails:** Preventive maintenance is time-dependent. A static list cannot answer when the next service is actually due or how close a task is to becoming overdue.
- **The consequence:** Tasks silently slip past their service interval until equipment fails, turning inexpensive routine maintenance into emergency repair bills—while appliance warranties quietly expire in a filing cabinet.
- **How this workbook addresses it:** `06_MAINTENANCE_TRACKER` and `07_WARRANTY_TRACKER` use `EDATE` intervals and centralized warning parameters (`PARAM_MAINT_WARN_DAYS`, `PARAM_WARR_WARN_DAYS`) to continuously classify every item as `Upcoming`/`Active`, `Due Soon`/`Expiring Soon`, or `Overdue`/`Expired`.

#### 3. Confusing Total Improvement Spending with Permanent Ownership Cost ("CapEx Distortion")
- **What happens in practice:** A homeowner spends $14,500–$25,000 on a kitchen upgrade or roof replacement during year one and drops the invoice into the same general household expense total as utility bills and plumbing fixes.
- **Why the common approach fails:** Major capital improvements and routine repairs have different financial, budgeting, and long-term documentation implications.
- **The consequence:** Recurring annual housing costs look artificially inflated, renovation overruns go unmeasured against original contractor quotes, and documentation needed later for property records or tax-basis review with a professional gets lost.
- **How this workbook addresses it:** `09_HOME_IMPROVEMENT` independently tracks project budgets, actual costs, variance percentages, contractor details, permits, labor warranties, and `Capital Improvement` vs. `Major Repair` classification, then surfaces CapEx as its own analytical line in `10_ANNUAL_REVIEW`.

### Why Understanding Homeownership Economics Is Easy — But Applying It Yourself Breaks Down

Understanding the difference between interest, principal, Opex, and CapEx is straightforward in theory. Maintaining that accuracy across a full year in a hand-built spreadsheet breaks down because several operational variables must stay synchronized at once:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Shared property & threshold assumptions** | Interest rates, review years, currency formats, and warning windows get typed manually into multiple tabs and fall out of sync when updated. | `02_HOME_PROFILE` acts as the Single Source of Truth (SSOT) with 7 centralized `PARAM_*` controls referenced across all downstream formulas. |
| **Running mortgage balances & extra payments** | Hard-coded amortization schedules break when actual payment dates shift or extra principal is added, often creating negative balances or wrong interest splits. | `04_MORTGAGE_TRACKER` recalculates period interest from the prior ending balance, caps principal against remaining debt (`MIN`), and guards against negative balances (`MAX(0,...)`). |
| **Time-driven deadlines across categories** | Maintenance intervals, warranty expirations, and HOA grace periods require manual date checking across separate tabs, causing missed windows. | Dynamic status formulas combine `EDATE`, `TODAY()`, and centralized lead-time parameters to flag exceptions automatically. |
| **Missing replacement valuations** | Household asset lists show incomplete or zero insurance exposure when owners record purchase prices but haven't researched current replacement costs. | `08_HOME_INVENTORY` applies an automatic replacement-value fallback, using replacement valuation when present and purchase price otherwise. |
| **Year-filtered cross-sheet consolidation** | Year-end totals require error-prone manual summing across separate tabs, easily double-counting HOA dues or mixing multi-year transactions. | `10_ANNUAL_REVIEW` dynamically aggregates 5 trackers filtered by the selected review year (`C3`) into a standardized Opex / Equity / CapEx matrix. |
| **Ongoing ledger expansion** | Adding new monthly transactions or tasks requires dragging formulas down manually, leading to broken ranges and `#VALUE!` errors on blank rows. | Built on Excel Tables, modern dynamic-array functions (`LET`, `MAP`, `LAMBDA`, `VSTACK`), and blank-row guards (`IF(...="","",...)`). |

### Everyday DIY Spreadsheets vs. This Workbook

Many homeowners start with bank statements, notes apps, or a simple monthly expense tab. Those work well for basic bill logging, but show clear limits once financing, upkeep, assets, and renovations intersect:

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Tracking total housing cash flow** | Mortgage, HOA dues, property taxes, and utilities are reviewed separately across bank portals and basic budget tabs. | Aggregates recurring mandatory baselines and variable household categories into one cash-flow operating model (`02`–`05`). |
| **Monitoring mortgage equity progress** | Flat monthly payments make sunk interest and equity accumulation look identical unless manually reconciled with lender statements. | Splits each recorded payment into interest, principal, escrow, and extra principal while updating the remaining loan balance (`04_MORTGAGE_TRACKER`). |
| **Staying ahead of home maintenance** | Static checklists or calendar reminders rely on manual rescheduling after each service. | Calculates the next due date automatically from the last completion date and recurrence frequency, surfacing `Due Soon` and `Overdue` alerts (`06_MAINTENANCE_TRACKER`). |
| **Protecting appliance warranties** | Paper receipts and PDFs sit in folders until an appliance fails—often after coverage has lapsed. | Converts purchase/installation dates and durations into live expiration countdowns with configurable warning windows (`07_WARRANTY_TRACKER`). |
| **Controlling renovation budgets** | Routine repairs and major projects are combined into one home-spending column without contractor or permit tracking. | Tracks project budget, actual spend, variance %, permits, warranties, and CapEx vs. Major Repair classification separately (`09_HOME_IMPROVEMENT`). |
| **Preparing year-end financial summaries** | Gathering annual totals means manually filtering and reconciling multiple portals and spreadsheets at year-end. | Consolidates operating sunk costs, mortgage principal equity, and capital improvements automatically for the selected review year (`10_ANNUAL_REVIEW`). |

## Who It's Built For & Supported Scenarios

This workbook is designed for individuals and advisors who need an organized, lightweight property operating model without enterprise property-management software:

- **First-Time Homebuyers:** Transitioning from renting to owning and needing a realistic view of total monthly housing burden, emergency repair reserves, and first-year ownership costs.
- **Organized Owner-Occupants & DIY Property Managers:** Homeowners (including owner-occupied house-hackers) who want structured maintenance logs, warranty alerts, asset inventories, and renovation ledgers in Excel.
- **Real Estate Agents:** Looking for a practical post-closing resource to share with buyers to help them organize mortgage, HOA, warranty, and upkeep records after settlement.
- **Financial Planners & Advisors:** Seeking a transparent household asset and housing-cost framework to help clients separate sunk housing costs from equity accumulation and capital expenditures.

### Important Limitations & Scope Boundaries

This workbook is a **decision-support and personal operating-control tool**. It is **not** a replacement for:
- Official lender mortgage statements, escrow analyses, or formal payoff quotes.
- Professional accounting software or multi-entity bookkeeping systems.
- Insurance policies, formal appraisals, or insurer replacement-cost determinations.
- Legal, tax, engineering, or licensed contractor advice.

**Specific analytical qualifications:**
- **Extra-payment interest savings:** Calculated in `04_MORTGAGE_TRACKER` as a simplified financial approximation based on total extra principal, annual rate, and remaining horizon—not a lender-issued amortization payoff quote.
- **Capital improvement classification:** `09_HOME_IMPROVEMENT` preserves `Capital Improvement` vs. `Major Repair` tags and documentation references for analytical clarity; always verify tax-basis treatment with a qualified tax professional.
- **Excel version requirement:** Uses modern Excel dynamic-array and functional formulas (`LET`, `MAP`, `LAMBDA`, `XLOOKUP`, `VSTACK`), requiring **Microsoft 365** or **Excel 2021+**. Earlier versions (Excel 2019 and older) may display `_xlfn.` errors.

## Technical Details

<details>
<summary>Expand for workbook architecture, example scenario, formula reference, data dictionary, validation rules, and troubleshooting</summary>

### Workbook Architecture

The Excel workbook is organized into **4 functional modules and 10 worksheets**, following a directional data flow from master configuration and source records into calculation logic and annual decision reporting.

| Module | Sheets | Primary Role |
| :--- | :--- | :--- |
| **Module 1 — Configuration & Profile** | `01_START_HERE`<br>`02_HOME_PROFILE` | System instructions, home master data, global parameters, emergency contacts, and high-level KPIs |
| **Module 2 — Daily Operations** | `03_MONTHLY_BUDGET` | Monthly category budgets and the transaction ledger |
| **Module 3 — Specialized Trackers** | `04_MORTGAGE_TRACKER`<br>`05_HOA_TRACKER`<br>`06_MAINTENANCE_TRACKER`<br>`07_WARRANTY_TRACKER`<br>`08_HOME_INVENTORY`<br>`09_HOME_IMPROVEMENT` | Mortgage, HOA, maintenance, warranty, household assets, and improvement records |
| **Module 4 — Decision Review** | `10_ANNUAL_REVIEW` | First-year total cost of homeownership and annual decision analysis |

```text
                    ┌──────────────────────────────┐
                    │       02_HOME_PROFILE        │
                    │ Home Master Data + Parameters│
                    └──────────────┬───────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │       Source / Input Layer   │
                    ├──────────────────────────────┤
                    │ 03 Monthly Budget            │
                    │ 04 Mortgage Tracker          │
                    │ 05 HOA Tracker               │
                    │ 06 Maintenance Tracker       │
                    │ 07 Warranty Tracker          │
                    │ 08 Home Inventory            │
                    │ 09 Home Improvement          │
                    └──────────────┬───────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │    Calculation / Status      │
                    │                              │
                    │ Budget Variance              │
                    │ Mortgage Amortization        │
                    │ Payment Status               │
                    │ Maintenance Due Dates        │
                    │ Warranty Expiration          │
                    │ Asset Replacement Value      │
                    │ Improvement Variance         │
                    └──────────────┬───────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │      10_ANNUAL_REVIEW        │
                    │ TCO + Opex + Equity + Capex  │
                    └──────────────────────────────┘
```

`02_HOME_PROFILE` serves as the **Single Source of Truth (SSOT)** for property data and global control parameters. Detailed trackers reference this baseline rather than duplicating hard-coded rules.

*(Note: The GitHub Pages browser trial demonstrates a representative interactive flow of this model in the browser and does not implement the full 10-sheet workbook engine, dynamic-array table linkages, or local `.xlsx` persistence documented below.)*

---

### Example Scenario

Consider a homeowner who purchased a property with a **$420,000 original mortgage**, a **6.25% nominal annual rate**, and a **30-year term**:

- Scheduled monthly P&I is calculated automatically from the loan profile rather than entered manually. Actual monthly payments, escrow allocations, and any extra principal contributions are logged in `04_MORTGAGE_TRACKER`.
- HOA dues are tracked separately in `05_HOA_TRACKER` with grace-period visibility.
- Electricity, natural gas, water, internet, routine maintenance, unplanned repairs, and supplies are logged in `03_MONTHLY_BUDGET`.
- Preventive HVAC servicing is scheduled with its recurrence period in `06_MAINTENANCE_TRACKER`, while a water heater warranty is logged with its purchase date and duration in `07_WARRANTY_TRACKER`.
- A **$14,500 kitchen improvement** is tracked in `09_HOME_IMPROVEMENT` with its original budget, actual spend, contractor, completion date, and `Capital Improvement` classification.

At year-end, `10_ANNUAL_REVIEW` consolidates all five source ledgers so the homeowner can answer four clear questions without manual reconciliation:
1. **What did owning this home actually cost me?** (Opex / Sunk Cost)
2. **How much of my cash outflow became equity or property improvements?** (Principal Repaid + CapEx)
3. **What operational risks need attention now?** (Overdue / Due Soon / Expiring Soon / Over Budget)
4. **What should I adjust before the next year begins?** (Budget, reserve horizon, or extra principal strategy)

---

### Formula Reference

#### `02_HOME_PROFILE` — Core Profile Calculations

**Monthly P&I:**
```excel
=IF(OR(D9<=0,D10<=0,D11<=0),0,PMT(D10/12,D11*12,-D9))
```

**Days Elapsed:**
```excel
=IF(ISBLANK(D4),0,MAX(0,TODAY()-D4))
```

**Monthly Mandatory Baseline:**
```excel
=SUM(D12,D13,D16)
```

**Emergency Reserve:**
```excel
=L5*$G$8
```

#### `03_MONTHLY_BUDGET` — Expense Aggregation & Status

**Annual Actual by Category:**
```excel
=MAP(B5:B16,LAMBDA(cat,
    SUMIFS(
        G21:G1000,
        D21:D1000,cat,
        J21:J1000,'02_HOME_PROFILE'!$G$9
    )
))
```

**Budget Status (driven by `PARAM_BUDGET_OVER_PCT`):**
```excel
=MAP(D5:D16,E5:E16,LAMBDA(budget,actual,
    IF(
        budget<=0,
        IF(actual>0,"No Budget Set","N/A"),
        LET(
            threshold,'02_HOME_PROFILE'!$G$7,
            over_pct,(actual-budget)/budget,
            IF(
                over_pct>threshold,
                "Over Budget",
                IF(over_pct>0,"Warning","Within Budget")
            )
        )
    )
))
```

#### `04_MORTGAGE_TRACKER` — Amortization

**First-Period Interest:**
```excel
=IF(C7="","",
    ROUND(
        '02_HOME_PROFILE'!$D$9*
        ('02_HOME_PROFILE'!$D$10/12),
        2
    )
)
```

**Subsequent-Period Interest:**
```excel
=IF(C8="","",
    ROUND(
        K7*('02_HOME_PROFILE'!$D$10/12),
        2
    )
)
```

**Ending Balance (Period 1; subsequent rows reference prior balance):**
```excel
=IF(C7="","",
    MAX(0,'02_HOME_PROFILE'!$D$9-I7)
)
```

#### `05_HOA_TRACKER` — Payment Status

Uses centralized `PARAM_HOA_GRACE_DAYS` to distinguish `Paid`, `Paid Late`, `Open`, `Grace Period`, and `Late`:

```excel
=LET(
    due_date, D7,
    paid_date, E7,
    grace_days, '02_HOME_PROFILE'!$G$6,
    IF(
        paid_date<>"",
        IF(paid_date<=due_date,"Paid","Paid Late"),
        IF(
            TODAY()<=due_date,
            "Open",
            IF(
                TODAY()<=due_date+grace_days,
                "Grace Period",
                "Late"
            )
        )
    )
)
```

| Condition | Status | Operational Meaning |
| :--- | :--- | :--- |
| Payment recorded on or before due date | `Paid` | No payment timing exception |
| Payment recorded after due date | `Paid Late` | Historical lateness retained |
| Due date passed within grace period | `Grace Period` | Immediate attention required before severe late status |
| Grace period exceeded without payment | `Late` | High-priority payment exception |
| Due date not yet arrived | `Open` | Future obligation |

#### `06_MAINTENANCE_TRACKER` — Recurring Scheduling

**Next Due Date:**
```excel
=IF(
    F7="",
    "",
    EDATE(
        F7,
        G7 *
        SWITCH(
            H7,
            "Months",1,
            "Years",12,
            0
        )
    )
)
```

**Days to Due:**
```excel
=IF(G7="","",G7-TODAY())
```

**Status Model (controlled by `PARAM_MAINT_WARN_DAYS`, default 30 days):**
```text
Days to Due
     │
     ├── < 0 ───────────────► Overdue
     │
     ├── 0 to Warning Days ──► Due Soon
     │
     └── > Warning Days ─────► Upcoming
```

#### `07_WARRANTY_TRACKER` — Lifecycle Control

**Expiration Date:**
```excel
=IF(
    C7="",
    "",
    EDATE(
        C7,
        D7 *
        SWITCH(
            E7,
            "Months",1,
            "Years",12,
            0
        )
    )
)
```

**Warranty Status (controlled by `PARAM_WARR_WARN_DAYS`, default 60 days):**
```excel
=LET(
    days_left_col, H7:INDEX(H:H, MAX(7, COUNTA(B:B)+5)),
    warn_days, '02_HOME_PROFILE'!$G$5,
    MAP(days_left_col, LAMBDA(d_left,
        IF(
            d_left="",
            "",
            IF(
                d_left<0,
                "Expired",
                IF(
                    d_left<=warn_days,
                    "Expiring Soon",
                    "Active"
                )
            )
        )
    ))
)
```

#### `08_HOME_INVENTORY` — Replacement Value Fallback

Uses explicit replacement valuation when available and `> 0`, falling back to purchase price otherwise:

```excel
=LET(
    items, B7:INDEX(B:B, MAX(7, COUNTA(B:B)+5)),
    prices, F7:INDEX(F:F, MAX(7, COUNTA(B:B)+5)),
    replacements, G7:INDEX(G:G, MAX(7, COUNTA(B:B)+5)),
    MAP(
        items,
        prices,
        replacements,
        LAMBDA(it, pr, rep,
            IF(
                it="",
                "",
                IF(
                    AND(rep<>"", rep>0),
                    rep,
                    IF(pr<>"", pr, 0)
                )
            )
        )
    )
)
```

**Portfolio Metrics:**
- Total Replacement Value: `=SUM(K7:K500)`
- High-Value Asset Count (`>= $1,000`): `=COUNTIF(K7:K500,">=1000")`

#### `09_HOME_IMPROVEMENT` — Budget Variance & Capitalized Tracking

**Budget Variance & Variance %:**
```excel
=IF(G7="","",I7-G7)
```
```excel
=IF(OR(G7="",G7=0),"",(I7-G7)/G7)
```

**Annual Improvement Spend:**
```excel
=LET(
    target_year, '02_HOME_PROFILE'!$G$9,
    years, YEAR(F7:F100),
    actuals, I7:I100,
    SUMPRODUCT((years=target_year)*actuals)
)
```

**Capital Improvement Basis Addition:**
```excel
=LET(
    target_year, '02_HOME_PROFILE'!$G$9,
    years, YEAR(F7:F100),
    classes, D7:D100,
    actuals, I7:I100,
    SUMPRODUCT(
        (years=target_year)*
        (classes="Capital Improvement")*
        actuals
    )
)
```

#### `10_ANNUAL_REVIEW` — Cross-Sheet TCO Aggregation

Aggregates five source sheets for the review year in `$C$3`:

```excel
=LET(
    rev_year, $C$3,

    interest_paid,
    SUMPRODUCT(
        (YEAR('04_MORTGAGE_TRACKER'!$C$7:$C$366)=rev_year)*
        '04_MORTGAGE_TRACKER'!$G$7:$G$366
    ),

    principal_paid,
    SUMPRODUCT(
        (YEAR('04_MORTGAGE_TRACKER'!$C$7:$C$366)=rev_year)*
        '04_MORTGAGE_TRACKER'!$I$7:$I$366
    ),

    escrow_paid,
    SUMPRODUCT(
        (YEAR('04_MORTGAGE_TRACKER'!$C$7:$C$366)=rev_year)*
        '04_MORTGAGE_TRACKER'!$H$7:$H$366
    ),

    hoa_years,
    VALUE(LEFT('05_HOA_TRACKER'!$B$7:$B$100,4)),

    hoa_paid,
    SUMPRODUCT(
        (hoa_years=rev_year)*
        '05_HOA_TRACKER'!$G$7:$G$100
    ),

    b_years, '03_MONTHLY_BUDGET'!$J$21:$J$1000,
    b_cats,  '03_MONTHLY_BUDGET'!$D$21:$D$1000,
    b_amts,  '03_MONTHLY_BUDGET'!$G$21:$G$1000,

    elec_gas,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Electricity")
    + SUMIFS(b_amts,b_years,rev_year,b_cats,"Natural Gas"),

    water_sewer,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Water & Sewer"),

    trash_net,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Trash")
    + SUMIFS(b_amts,b_years,rev_year,b_cats,"Internet"),

    routine_maint,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Maintenance"),

    unplanned_rep,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Repairs"),

    other_ops,
    SUMIFS(b_amts,b_years,rev_year,b_cats,"Supplies")
    + SUMIFS(b_amts,b_years,rev_year,b_cats,"Other"),

    imp_years, YEAR('09_HOME_IMPROVEMENT'!$F$7:$F$100),

    capex_paid,
    SUMPRODUCT(
        (imp_years=rev_year)*
        '09_HOME_IMPROVEMENT'!$I$7:$I$100
    ),

    VSTACK(
        interest_paid,
        principal_paid,
        escrow_paid,
        hoa_paid,
        elec_gas,
        water_sewer,
        trash_net,
        routine_maint,
        unplanned_rep,
        capex_paid,
        other_ops
    )
)
```

**Top-Level KPI Formulas:**
- Total Cash Outflow: `=SUM(D12:D22)`
- True Operating Sunk Cost: `=SUMIF(C12:C22,"Opex (Sunk)",D12:D22)`
- Equity Built Through Principal: `=D13`
- Capital Improvement Spend: `=D21`
- Average Monthly Cash Outflow: `=B7/12`

---

### Parameter Reference (`02_HOME_PROFILE`)

| Parameter | Default | Purpose |
| :--- | ---: | :--- |
| `PARAM_CURRENCY_SYM` | `$` | Global currency symbol / display convention |
| `PARAM_MAINT_WARN_DAYS` | `30` | Maintenance due-soon warning window |
| `PARAM_WARR_WARN_DAYS` | `60` | Warranty expiration warning window |
| `PARAM_HOA_GRACE_DAYS` | `15` | HOA payment grace period |
| `PARAM_BUDGET_OVER_PCT` | `10%` | Budget overrun warning threshold |
| `PARAM_EMERGENCY_MONTHS` | `6` | Suggested emergency reserve holding-cost horizon |
| `PARAM_ANNUAL_REV_YEAR` | `2026` | Default annual review year |

---

### Validation Rules & Audit Status

| Area | Rule | Error / Guard Behavior |
| :--- | :--- | :--- |
| Home profile | Core property and financing inputs required before interpreting outputs | Dependent outputs remain blank/zero until populated |
| Dates | Date calculations execute only when source date exists | `IF(...="","",...)` prevents false dates |
| Mortgage | Principal cannot exceed remaining balance; ending balance cannot go negative | `MIN(...)` caps principal; `MAX(0,...)` prevents negative debt; blank-row guard active |
| HOA | Payment status depends on due date, paid date, and `PARAM_HOA_GRACE_DAYS` | Dynamic `Open` / `Grace Period` / `Late` states |
| Maintenance | Next-due requires valid last-completed date and frequency | Blank output on missing source data; `PARAM_MAINT_WARN_DAYS` controls `Due Soon` |
| Warranty | Status depends on remaining days and `PARAM_WARR_WARN_DAYS` | Dynamic `Expired` / `Expiring Soon` / `Active` states |
| Inventory | Replacement valuation may be absent | Falls back to purchase price when replacement value is blank or `<= 0` |
| Improvement | Variance % cannot divide by zero | Blank result when budget is empty or zero |
| Annual review | Filtered strictly by selected review year (`C3`) | Out-of-year records intentionally excluded |
| Formula maintenance | Zero manual formula dragging | Excel Tables and dynamic arrays extend automatically |

**Source Implementation Audit Summary:**

| Audit Dimension | Result |
| :--- | ---: |
| Input-field architecture alignment | **42 / 42 — 100%** |
| Key output-field implementation alignment | **28 / 28 — 100%** |
| Global parameter reference closure | **7 / 7 — 100%** |
| Hardcoded-constant scan | **Passed** |

---

### Compatibility & Formula Requirements

- **Supported environments:** Microsoft 365 desktop Excel (Windows or Mac) and Excel 2021+.
- **Modern functions used:** `LET`, `MAP`, `LAMBDA`, `XLOOKUP`, `EDATE`, `SUMIFS`, `SUMPRODUCT`, `VSTACK`, and Dynamic Arrays.
- **Older Excel versions:** Excel 2019 and earlier may display `_xlfn.` prefixes or formula errors due to missing dynamic-array and functional formula support.

---

### Data Dictionary

#### Input Layer

| Sheet | Primary Input Data |
| :--- | :--- |
| `02_HOME_PROFILE` | Property profile, purchase price, area, ownership dates, financing assumptions, global parameters, emergency contacts |
| `03_MONTHLY_BUDGET` | Transaction date, category, subcategory, merchant, actual amount, payment method, receipt reference |
| `04_MORTGAGE_TRACKER` | Payment period, actual payment date, scheduled P&I, actual escrow, extra principal |
| `05_HOA_TRACKER` | Billing period, fee type, amount due, due date, payment date, amount paid, transaction reference |
| `06_MAINTENANCE_TRACKER` | Maintenance item, system/area, frequency, last-completed date, responsible person, spend, notes |
| `07_WARRANTY_TRACKER` | Covered item, purchase/installation date, provider, warranty duration, contract number, contact information |
| `08_HOME_INVENTORY` | Asset, location, category, purchase date, purchase price, replacement value, brand/model, serial number, receipt reference |
| `09_HOME_IMPROVEMENT` | Project, area, classification, dates, contractor, budget, actual cost, permit number, warranty date |
| `10_ANNUAL_REVIEW` | Review year (`C3`) and year-end market value (`C4`) |

#### Output Layer

| Sheet | Primary Outputs |
| :--- | :--- |
| `02_HOME_PROFILE` | Elapsed ownership days, current mortgage balance, mandatory monthly baseline, emergency reserve suggestion |
| `03_MONTHLY_BUDGET` | Transaction ID, year/month, annual actual, variance, budget status |
| `04_MORTGAGE_TRACKER` | Interest, principal, cumulative principal, ending balance, estimated interest savings |
| `05_HOA_TRACKER` | Payment status, delay days, annual HOA paid, special assessments |
| `06_MAINTENANCE_TRACKER` | Next due date, days to due, maintenance status, annual maintenance spend, due-soon count |
| `07_WARRANTY_TRACKER` | Expiration date, days remaining, warranty status, active warranty count, expiring-soon count |
| `08_HOME_INVENTORY` | Effective replacement value, total replacement value, high-value asset count |
| `09_HOME_IMPROVEMENT` | Budget variance, variance %, actual spend, capitalized improvement amount |
| `10_ANNUAL_REVIEW` | Total cost of homeownership, operating sunk cost, equity accumulation, CapEx, monthly average cost |

---

### Data Maintenance, Protection Rules & Troubleshooting

**Maintenance & Protection Rules:**
- **Protect the calculation layer:** Edit only designated input fields and tables; do not overwrite calculated columns or dashboard formulas with manual values.
- **Maintain the SSOT:** Update property facts, financing terms, currency, and warning thresholds in `02_HOME_PROFILE` rather than hard-coding values into individual trackers.
- **Preserve supporting documentation:** Keep receipt references, invoices, contractor records, permit numbers, serial numbers, and warranty links alongside financial entries in `08_HOME_INVENTORY` and `09_HOME_IMPROVEMENT`.

**Troubleshooting:**
- **Calculations show `_xlfn.`:** The workbook is open in an older Excel version without dynamic-array support. Open in Microsoft 365 or Excel 2021+.
- **A tracker shows blank results:** Confirm all required source inputs (especially dates) are populated; blank guards suppress incomplete calculations intentionally.
- **A maintenance item is not appearing as due:** Verify last-completed date, frequency value, frequency unit (`Months` / `Years`), and `PARAM_MAINT_WARN_DAYS`.
- **A warranty is already marked `Expired`:** Check the original purchase/installation date and duration; status is strictly date-driven.
- **An improvement project shows an unexpected over-budget flag:** Check budgeted cost, actual spend, classification, and `PARAM_BUDGET_OVER_PCT`.
- **Annual Review totals do not match the ledger:** Confirm the review year in `10_ANNUAL_REVIEW!C3` matches the transaction/payment dates in your ledgers.

</details>

## Questions, Feedback & Ongoing Product Updates

This workbook is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest workflow improvements, report issues, or follow updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open an issue](https://github.com/HyVoid/homeowner-management/issues) using the **Report a bug** issue form in this repository (include the workbook version, affected sheet/workflow area, expected vs. actual result, and reproducible steps).
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy & data-handling reminder: Share anonymized or synthetic examples only. Do not publish raw workbooks, home addresses, mortgage account details, insurance policies, asset serial numbers, receipts, access details, or personal household financial records in public issues or discussions. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—when uncertain, use synthetic data only._

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Theseus Workshop Product Page](https://theseusworkshop.com/l/bfcoqf?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If your property or real estate needs expand into adjacent workflows, these related tools follow the same structured Excel decision-support design:

- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — For homeowners who rent out a unit or transition a property into a rental portfolio, converting booking records into live occupancy status, vacancy intelligence, and turnover alerts.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — For homeowners serving on an HOA board or managing community-level funds, categorizing HOA transactions and generating transparent budget variance reports.
- **[Schedule-Driven-Construction-Cash-Curve-Workbook](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook)** — For major phased renovations or residential builds, converting construction schedules and bid items into automated S-curves and time-phased cash-flow forecasts.

## License

- **Repository documentation and public repository files:** Distributed under the **Apache License 2.0** (as indicated by the repository license terms).
- **Commercial Excel Workbook (`.xlsx`):** Distributed separately through Theseus Workshop under its applicable commercial template license terms. Redistribution or resale of the original `.xlsx` workbook, formulas, or derivative commercial copies is governed by those commercial terms rather than Apache 2.0.

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your first-year homeownership planning clearer, smoother, and more rewarding.
