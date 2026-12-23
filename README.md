# Consolidated Financial & KPI Model (Microsoft Excel)

An end-to-end 31-week financial tracking model and executive dashboard built in Microsoft Excel to monitor multi-channel gross revenue, reconcile operating expenses and payment processing fees, and analyze how fixed-cost timing impacts weekly liquidity and profit margins.

---

## 📊 Executive Dashboard Overview

![Executive Financial Dashboard](Weekly_Executive_Financial_Dashboard.png)

### Summary Performance Metrics (Jan – Jul 2026)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Gross Revenue** | **$21,255.50** | Combined inflows across 31 operational weeks (`W01`–`W31`) |
| **Online Booking Revenue** | **$12,750.00** | `60.0%` of total gross revenue share |
| **POS System Sales** | **$8,505.50** | `40.0%` of total gross revenue share |
| **Operating Expenses (6 Categories)** | **$12,369.00** | Rent, Marketing, Labor, Inventory, Utilities, Software |
| **Payment Processing Fees** | **$573.91** | Statement-based fees from `Revenue_Log` (`2.7%` of gross revenue) |
| **Total Expenses** | **$12,942.91** | Operating expenses + processing fees (`$0.00` tie-out variance) |
| **Net Profit** | **$8,312.59** | Cumulative net earnings (`$21,255.50 − $12,942.91`) |
| **Total Profit Margin (Weighted)** | **39.1%** | Computed as `Total Net Profit ÷ Total Revenue` |
| **Compounded Weekly Growth (CMGR)** | **+0.6%** | `W01 ($395.50)` → `W31 ($470.00)` (`+18.8%` total over 30 intervals) |

---

## 🗂 Model Architecture & Workflow

### 1. Consolidated Weekly Financial Report
![Weekly Summary Report](Weekly_Summary_Report.png)

* **Multi-Channel Revenue Aggregation:** Automated weekly roll-ups comparing Online Bookings against physical POS System sales from `W01` to `W31`.
* **Full-Cost Expense Roll-Up:** Pulls operating bills from `Expense_Log` and statement-based processing fees from `Revenue_Log` into a single `Total Expenses` line without duplicating raw entries.
* **Margin & Growth Integrity:** Tracks weekly Net Profit (`$`), Profit Margin (`%`), and WoW revenue growth using zero-division guards (`IF(E5>0, ...)`); summarizes overall totals with weighted margin (`=G36/E36`) and compounded weekly growth (`=(E35/E5)^(1/30)-1`) rather than unweighted `AVERAGE` formulas.
* **Cross-Sheet Reconciliation:** Embedded category breakdown includes an active `Tie-out check` (`=L16-F36`) confirming a **`$0.00`** difference between the category summary and weekly totals.

### 2. Granular Expense Transaction Log
![Expense Transaction Log](Expense_Transaction_log.png)

* **Standardized Cost Categorization:** Maps operational expenditures across six core cost centers: *Rent & Space*, *Marketing*, *Labor / Contractors*, *Inventory & Supplies*, *Utilities*, and *Software & Tools*—paired with *Processing Fees* from `Revenue_Log` at the reporting layer.
* **Dynamic Week-Start Mapping:** Uses a Monday week-start formula (`=A5-WEEKDAY(A5,2)+1`) so every transaction lands strictly inside its true Mon–Sun week bucket (eliminating manual misbucketing errors such as Saturday `2026-05-02` falling into `W19` instead of `W18`).

---

## 🔍 Audit & Reconciliation Highlights

During the final model audit, four structural improvements were applied before publishing:
1. **Captured `$573.91` in Processing Fees:** Eliminated overstated Net Profit (`$8,886.50` → **`$8,312.59`**) by pulling statement-level fees directly from `Revenue_Log`.
2. **Corrected Misbucketed Expense Date:** Fixed a hardcoded `2026-05-02` `$85.00` software expense (`W19` → `W18`) via dynamic `WEEKDAY` Monday logic and verified all rows against date-range validation checks.
3. **Replaced Unweighted Averages:** Switched `TOTAL` row percentages from misleading simple averages (`43.5%` / `+13.5%`) to weighted Profit Margin (**`39.1%`**) and CMGR (**`+0.6%`**).
4. **Added `$0.00` Tie-Out & Clean PDF Output:** Reconciled the Dashboard category bar chart directly to `Weekly_Summary` (`$12,942.91`) and formatted a centered 1-page landscape PDF.

---

## 💡 Key Financial Insights

1. **Channel Concentration:** Digital bookings generate **60.0%** (`$12,750.00`) of total gross revenue versus **40.0%** (`$8,505.50`) from physical POS transactions, underscoring reliance on online conversion funnels.
2. **Fixed Overhead Dominance:** *Rent & Space* (`$5,950.00`) accounts for **46.0%** of total expenses (`$12,942.91`), exceeding the combined spend on *Marketing* (`$1,985.00`) and *Labor / Contractors* (`$1,670.00`)—totaling `$3,655.00`. *Processing Fees* represent **4.4%** of total expenses (`2.7%` of gross revenue).
3. **Weekly Liquidity & Cash Flow Timing:** Despite a **39.1%** overall profit margin, **6 out of 7 rent weeks** produce short-term negative net profit: **`W05` (`-$306.10`)**, **`W09` (`-$52.68`)**, **`W13` (`-$40.41`)**, **`W18` (`-$20.56`)**, **`W26` (`-$282.91`)**, and **`W31` (`-$392.18`)**—highlighting the need for cash reserves to smooth monthly fixed overhead.

---

## 🛠 Technical Skills Demonstrated

* **Spreadsheet Modeling:** Locked conditional aggregation (`SUMIFS`), dynamic date bucketing (`WEEKDAY`), explicit zero-division guarding (`IF`), compounded growth (`CMGR`), weighted ratio calculations, and `$0.00` cross-sheet tie-outs.
* **Financial Analysis & Auditing:** Revenue channel segmentation, fee-leakage detection, cost-center auditing, margin analysis, and weekly liquidity diagnostics.
* **Data Visualization:** Executive KPI cards, multi-series performance line chart (with clean negative-dip axis labeling), channel share doughnut chart, and reconciled horizontal expense bar chart.

---

## 📁 Included Files

* `Financial_Reports_Weekly_Tracker_2026.xlsx` — Complete audited workbook (live formulas)
* `Financial_Reports_Weekly_Tracker_2026.pdf` — Centered 1-page landscape executive report

---

💼 Interested in working together? [Hire Me / Contact Links](https://linktr.ee/itischukwuebuka) | [Connect on LinkedIn](https://www.linkedin.com/in/chukwuebuka-ugwuoke-60a664419)
