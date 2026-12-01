# Metro_INC


# Metro Inc.: Building a Cash-Efficient and Resilient Grocery Supply Chain

**Operations & Supply Chain Analytics – Group 6 – Coding and analysis**

This repository contains the Python analysis behind our group project on Metro Inc., Canada's third-largest grocer (FY2025 sales of \$22.0 billion, 1,006 food stores and 638 pharmacies in Québec, Ontario and New Brunswick). The analysis uses only Metro's public filings and answers three questions:

1. **Cash:** Why is Metro taking longer to turn inventory into cash, and how much cash could it release?
2. **Demand:** What is the most accurate way to forecast Metro's sales, given its uneven 12-12-16-12-week fiscal quarters?
3. **Resilience:** After the September 2025 refrigeration failure at the Toronto frozen DC, is a standby distribution site in Ontario worth paying for?

---

## Files

| File | What it contains |
|---|---|
| [`Metro_Stage1_2.ipynb`](Metro_Stage1_2.ipynb) | Stage 1 – supply chain metrics; Stage 2 – demand forecasting (11 models) |
| [`Metro_Stage3.ipynb`](Metro_Stage3.ipynb) | Stage 3 – network design with Gurobi: transportation model, DC knockout test, standby-site decision |
| [`Metro_Forecasting.xlsx`](Metro_Forecasting.xlsx) | Input data compiled from Metro's annual and quarterly reports, FY2019–FY2025 |
| [`metro-supply-chain.pptx`](metro-supply-chain.pptx) | Final presentation |

### How to run

1. Put the notebooks and `Metro_Forecasting.xlsx` in the same folder.
2. Install the packages: `pip install pandas numpy matplotlib scikit-learn statsmodels lightgbm gurobipy openpyxl`
   (Gurobi's free restricted licence is enough for these small models.)
3. Open each notebook in Jupyter or Google Colab and choose **Restart Kernel and Run All**.

---

## Stage 1 – Supply chain metrics (descriptive)

**Data:** `Metro_Annual_Metrics` – sales, COGS, inventory, receivables and payables, FY2020–FY2025.

**Method:**
- Average balances = (opening + closing) ÷ 2, because balances are year-end snapshots while sales and COGS cover the whole year.
- DIO = avg inventory ÷ COGS × days; DSO = avg receivables ÷ sales × days; DPO = avg payables ÷ COGS × days; cash-to-cash cycle (CCC) = DIO + DSO − DPO.
- Each fiscal year's own number of days is used (FY2023 had 53 weeks, 371 days).
- Changes in days are converted into dollars with FY2025 COGS per day (\$48.5M) and sales per day (\$60.5M).

**Results:**

| Metric | FY2021 | FY2025 | Change |
|---|---|---|---|
| DIO | 30.3 days | 32.1 days | +1.8 |
| DSO | 13.2 days | 12.6 days | −0.6 |
| DPO | 37.4 days | 34.1 days | −3.3 |
| **Cash-to-cash cycle** | **6.1 days** | **10.6 days** | **+4.5** |
| Inventory turns | 12.0× | 11.3× | −0.7 |
| Gross margin | 20.0% | 19.9% | flat |

- The longer cycle ties up about **\$212M** of extra working capital: **\$158M** from paying suppliers sooner and **\$87M** from holding more inventory, partly offset by **\$33M** from faster collections.
- Average inventory grew **27.7%** while COGS grew **20.6%**; gross margin stayed flat, so the problem is operational, not pricing.
- Returning DIO and DPO to FY2021–22 levels would cut the cycle to about **5.3 days** and release about **\$255M** (\$92M from inventory, \$163M from payables). Each day recovered is worth about \$48M.

---

## Stage 2 – Demand forecasting (predictive)

**Data:** `Metro_Sales_Features` – 28 quarters, FY2019–FY2025.

**Data preparation:**
- Quarterly sales are divided by the weeks in each quarter. Raw quarterly sales make Q3 look 37% bigger only because it has 16 weeks; on a weekly basis Q3 is just 2.4% above average and Q2 3.0% below.
- A COVID flag marks FY2020 Q2 to FY2021 Q3.
- Holdout validation: models are trained on FY2019–FY2024 (24 quarters) and tested on FY2025 (4 quarters).

**Models compared (11):** linear trend with seasonal dummies; Holt-Winters (additive and multiplicative); ARIMA(1,1,0), (0,1,1), (1,1,1); SARIMA(1,1,1)(1,1,1)₄ and (0,1,1)(0,1,1)₄; LightGBM with lag and moving-average features in one-step, recursive and direct modes.

**Results (FY2025 test):**

| Rank | Model | RMSE (\$M/week) | MAPE |
|---|---|---|---|
| 1 | **SARIMA(1,1,1)(1,1,1)₄** | **2.06** | **0.47%** |
| 2 | Linear trend + seasonal dummies | 2.65 | 0.47% |
| 3 | Holt-Winters additive | 4.04 | 0.74% |
| 4 | SARIMA(0,1,1)(0,1,1)₄ | 4.20 | 0.79% |
| 5 | Holt-Winters multiplicative | 4.60 | 0.90% |
| 6 | ARIMA(1,1,1) | 7.42 | 1.22% |
| 8–10 | LightGBM (direct / recursive / one-step) | 13.0–14.7 | 3.0–3.3% |

- Every seasonal time-series model beat every non-seasonal one. LightGBM ranked near the bottom: with 20 training rows, decision trees cannot extrapolate Metro's steady growth.
- **FY2026 forecast** (SARIMA refitted on all 28 quarters): **\$22.85B (+3.8%)**, about **\$439.4M per week**, which is the demand input to Stage 3.
- **Check against actual results:** Metro reported FY2026 sales of **\$22.55B** (Nov 18, 2026), so the forecast was **+1.3%** off for the year. Q1 and Q2 were within 0.3%; Q3 (+2.6%) and Q4 (+1.8%) came in lower during the six-month strike at Metro's Laval produce DC. All four quarters stayed inside the 95% prediction interval.

---

## Stage 3 – Network design (prescriptive)

**Model:** a transportation linear program in Gurobi. Metro's three DCs (Laval, Terrebonne, Toronto) supply three provinces. Demand = FY2026 weekly forecast × each province's share of food stores. The objective minimises transport effort (\$M of sales × km of road distance). Metro does not publish DC capacities, freight rates or product mix, so the model measures **distance exposure**, and all dollar values come from Metro's own reported outage costs.

**Scenarios and results:**
- **Normal operations:** 11,143 \$M·km per week.
- **Toronto DC unavailable** (worst case): Ontario is supplied from Laval, 545 km instead of 20 km (27× further); total effort rises **6.9×** to 77,417 \$M·km per week.
- **Knockout test** (each DC switched off in turn): losing Toronto adds **+525 km** per Ontario sales dollar; losing Laval or Terrebonne adds only **+15 km**. Toronto is Metro's single point of failure.
- **Standby site near Toronto** (binary facility-location decision): removes **99%** of the extra transport effort. Valued at Metro's reported **\$27.7M** of direct outage costs (\$6.1M in Q4 FY2025 + \$21.6M in Q1 FY2026), it pays for itself when its annual fee is below *outage probability × \$27.4M*: about **\$2.7M a year** at a one-in-ten-year outage risk and \$1.4M at one in twenty.
- A standby site does **not** prevent the \$24.5M inventory write-off; that needs refrigeration redundancy at the DC itself.

---

## Recommendations

1. **Release about \$255M of cash** by restoring supplier terms (DPO about 37.5 days) and cutting excess DC inventory (DIO about 30.2 days).
2. **Plan on weekly sales with SARIMA**, cross-checked by the linear trend model, and report forecast error (MAPE) every quarter.
3. **Contract standby frozen capacity near Toronto** for less than about \$2.7M a year, and add refrigeration redundancy at the Toronto frozen DC.
4. **Re-run the DC knockout test every year**, including labour and capacity scenarios, and report it next to the cash-to-cash cycle.

---

## Limitations

- Public filings are company-wide and annual or quarterly, so there is no store-, SKU- or order-level data (no fill rate or on-time delivery).
- The forecast test window is only 4 quarters; SARIMA and the linear trend model should be treated as roughly tied.
- The network model has no capacities and splits demand by store count. The 2026 Laval strike (an estimated \$132M impact) shows that losing a DC can cost far more than its distance to a backup suggests.
- Compared with the proposal, the network model was simplified (three DCs and three provinces instead of suppliers, five regions, separate fresh and frozen DCs and a third-party warehouse), because capacities and freight rates are not public.

## Data sources

Metro Inc. annual reports FY2020–FY2025, quarterly reports FY2021–FY2026 and press releases ([corpo.metro.ca](https://corpo.metro.ca/en/investor-relations.html), [SEDAR+](https://www.sedarplus.ca)). Road distances from Google Maps.
