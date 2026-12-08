# IT Support Operations Analytics & Budget Optimization (2016–2020)

An end-to-end data analytics and operational optimization case study evaluating **97,498 IT support tickets** across **50 support agents** over a five-year period. Combining **Microsoft Excel** (interactive dashboarding, weighted cost-benefit modeling, and Excel Solver optimization) with **Python (`pandas`, `scipy.stats`, `seaborn`)** for statistical hypothesis validation, this project answers a core executive question: **How should IT leadership allocate budget across agent hiring, training, or software automation?**

---

## Executive Dashboard Preview

![Interactive Excel Dashboard]("D:\self practice and projects\IT Ticket Analysis\dashboard_excel.png")

*Interactive Excel dashboard featuring dynamic KPI cards, 8 linked Pivot visualizations, and multi-dimensional slicers (`Year`, `Priority`, `Request Category`, `Severity`) for live executive exploration.*

---

## Business Problem & Objectives
Between 2016 and 2020, annual IT ticket volume more than doubled (**+122.9%**, rising from `13,051` to `29,088` tickets/year). Leadership needed data-backed answers to four operational questions:
1. **Capacity & Staffing:** Are support agents overloaded, requiring new full-time hires?
2. **Process Bottlenecks:** Which ticket categories, issue types, and routing gaps cause the longest delays?
3. **Agent Performance:** Do agent age demographics impact outcomes, and which specific agents require coaching?
4. **Investment & Optimization:** Which budget allocation delivers the highest operational ROI, and what realistic SLA target can be achieved?

---

## Key Strategic Findings

### 1. Volume Scalability vs. Resolution Bottlenecks
* **Demand Surge Without Quality Drop:** Total volume averaged **53.4 tickets/day** (`97,498` total) and peaked in Q4 2020 (`7,684` tickets), yet customer satisfaction improved slightly from **4.0 to 4.2/5.0** while overall resolution speed stayed flat at **4.6 days**.
* **The 60% Technical Bottleneck:** While **Hardware** has the longest individual wait time (**7.6 days**, `9.98%` share), **System (`40.00%`, `6.6 days`)** and **Software (`20.07%`, `5.2 days`)** account for **60.07%** of all tickets and represent the largest combined operational time drain. Meanwhile, **Login Access (`29.94%`)** resolves in **0.3 days**.
* **Service Requests vs. Errors:** **IT Requests** represent **75.1%** of volume (`73,220` tickets) and take **5.0 days** on average, compared to **3.1 days** for **IT Errors** (`24,278` tickets).

### 2. Staffing Capacity & Targeted Coaching
* **No Staffing Shortage:** Even in peak 2020, the 50 agents handled an average of **582 tickets/year** (**2.2 tickets per working day**), proving that permanent new hires are unnecessary.
* **Targeted Coaching Watchlist:** Cross-referencing the bottom 10 agents in satisfaction against the top 10 slowest agents isolated **four dual-metric underperformers** (**Agents 3, 6, 22, and 28**, averaging `5.3–5.5` days and `3.6` CSAT) who should enter structured peer shadowing rather than termination.

---

## Statistical Validation (`Python` & `scipy.stats`)

To ensure visual trends were backed by statistical rigor rather than random variance, four formal hypothesis tests were executed across all `97,498` records:

| Hypothesis Test | Variables Tested | Test Statistic | P-Value | Analytical Conclusion |
| :--- | :--- | :--- | :--- | :--- |
| **One-Way ANOVA** (`f_oneway`) | `Request Category` vs. `Resolution Time` | `F = 24,123.38` | `< 0.0001` | **Statistically Significant:** Ticket category is a primary structural driver of resolution delays. |
| **Welch's T-Test** (`ttest_ind`) | `IT Request` vs. `IT Error` (`Resolution Time`) | `t = 69.87` | `< 0.0001` | **Statistically Significant:** Service requests take meaningfully longer (`+1.9` days) than error fixes. |
| **Pearson / Spearman Correlation** | `Agent Age` & `Severity` vs. `Resolution Time` | `r = -0.02` | `< 0.0001` | **Negligible Practical Effect:** Despite large-sample significance, near-zero `r` proves age does not linearly drive speed. |
| **Chi-Square Independence** (`chi2_contingency`) | `Request Category` vs. `Priority Level` | `χ² = 12.99` (`dof=9`) | `0.1632` | **Independent (No Link):** Priority levels (`~30%` Unassigned, `~36%` High) are assigned uniformly across categories, exposing broken ticket triage. |

| Category Distribution (ANOVA) | Priority Routing Audit (Chi-Square) |
| :---: | :---: |
| ![ANOVA Boxplot]("D:\self practice and projects\IT Ticket Analysis\1_anova_catVstime_boxplot.png") | ![Chi-Square Heatmap]("D:\self practice and projects\IT Ticket Analysis\4_chisquare_priority_heatmap.png") |

---

## Cost-Benefit Decision & Solver What-If Optimization

### 1. Weighted Cost-Benefit Scoring Matrix (1–5 Scale)
Evaluating options across **Cost Efficiency**, **Speed Impact**, and **Satisfaction Impact** (`15` points max):
1. **1st Priority — Targeted Agent Training (`13.0 / 15`):** Lowest cost (`5.0`), high satisfaction lift (`4.5`), moderate speed gain (`3.5`).
2. **2nd Priority — Ticket Software Automation (`12.5 / 15`):** Higher licensing cost (`2.5`), maximum speed (`5.0`) and satisfaction (`5.0`) impact across System/Software bottlenecks.
3. **Not Recommended — Hire Additional Agents (`7.0 / 15`):** High recurring payroll cost (`2.0`) with minimal impact (`3.0` speed, `2.0` CSAT) given `2.2` tickets/agent/day capacity.

### 2. Excel Solver Optimization (2020 Baseline Projection)
Using **Excel Solver** with realistic category improvement caps (preventing single-category distortion), overall company resolution time can be reduced by **15.2%** (from **4.6 days to 3.9 days**):
* **Software:** `5.3` → **`4.2` days** (`-20.8%` via automated patching and self-service)
* **Hardware:** `7.7` → **`6.4` days** (`-16.9%` via vendor SLA tracking)
* **System:** `6.7` → **`5.8` days** (`-13.4%` via diagnostic automation)
* **Login Access:** Remains steady at **`0.3` days** (`0.0%`)

---

## Actionable Recommendations
* **People:** Place Agents 3, 6, 22, and 28 (plus mid-career cohorts) into peer shadowing with top senior performers; freeze new agent hiring.
* **Technology:** Invest in automated diagnostics and self-service portals targeting System and Software requests to replicate Login Access efficiency.
* **Process:** Mandate priority classification on ticket submission to eliminate the **30.2% Unassigned Priority** backlog exposed by the Chi-Square audit.

---

## Tools & Skills Demonstrated
* **Microsoft Excel:** Data Cleaning, `VLOOKUP`, Dynamic Pivot Tables & Slicers, Weighted Decision Matrix, Goal Seek, Scenario Manager, Excel Solver.
* **Python:** `pandas`, `numpy`, `scipy.stats` (ANOVA, Welch's T-Test, Pearson/Spearman Correlation, Chi-Square), `matplotlib`, `seaborn`.
