# African Pharma – Commercial & Operations Analytics

> Power BI • Simulated portfolio case study • Marketing, inventory and scenario analytics

This four-page dashboard uses a dummy dataset created by Ujjal Saha. It is an educational analytics project, not actual pharmaceutical company performance, medical advice, or a validated commercial forecast.

## Project files

- [Download the original Power BI report](African%20Pharma%20upd.pbix) — opens in Power BI Desktop. The embedded dataset is synthetic.
- [Dashboard showcase PDF](African_Pharma_Dashboard_Showcase.pdf) — verified KPI cover plus four original Power BI report exports. Some custom KPI cards do not export; the map requires sign-in. Use the original PBIX for interactive views.
- [Verified KPI summary](assets/verified-kpi-summary.svg) — a separate infographic of observed values, not a dashboard screenshot.

![African Pharma verified KPI summary](assets/verified-kpi-summary.svg)

## Business questions

- How do revenue, volume and marketing spend move over time?
- Which promotional approaches are associated with stronger sales and reported return on marketing spend?
- Where should inventory health and potential reorder issues receive closer review?
- How could changing price and marketing inputs affect the displayed forecast scenario?

## Dashboard walkthrough

### 1. Executive overview (January 2022–October 2025)
- Sales: **$951,123** (dashboard card: $951K)
- Sales volume: **189K units** (rounded)
- Marketing spend: **$485,414.50** (card: $485K)
- Reported marketing ROI: **95.94%** (card: 95.9%)
- Critical stock count: **1,811**
- Average promotion reach: **65.89** (dashboard measure)

### 2. Marketing and promotion effectiveness
- Sales with promotion: **$537,514.28**, versus approximately **$413,608** without promotion.
- Reported promotion uplift: **30%**; revenue uplift card: **$124K**.
- Social Media is the highest displayed sales channel (~$177K), followed by Field Sales (~$170K). These are associated sales figures, not causal attribution.

### 3. Geographic and operational performance
- Reported stock health: **84%**.
- Average days of stock: **2** (dashboard display).
- Critical stock count: **1,811**.
- Stock turnover ratio: **915** as displayed; its definition should be confirmed before interpretation.
- Country/product-category reorder alerts and sales by pharmacy type support investigation. The Azure map requires sign-in and was not enabled during review.

### 4. Forecast and what-if scenario
- Forecast display covers November 2025–December 2027.
- Base forecast: **$26K** revenue and **5K units** (rounded).
- The selected what-if inputs were a marketing-spend change of -5% and price change of -17%.
- Adjusted forecast: **$20K** and displayed revenue change of approximately **-$5K**. Independently rounded cards do not add exactly; use the report's original precision for reconciliation.

## Analysis and recommendations

The simulated report highlights the need to investigate stock availability alongside marketing outcomes, compare promotional performance against costs, and test assumptions before implementing any scenario. Promotion comparisons are observational; do not interpret the displayed uplift as a proven causal effect. Forecasts are illustrative and have not been validated against out-of-sample results.

## Data model and tools

Power BI report pages use sales and forecast fact tables, dimensions covering date, geography, customer, payment, pharmacy, product and promotion, measure groups, and two what-if inputs. The underlying DAX definitions and data-source lineage have not been independently audited. All numeric results above were read from the dashboard itself; rounded values are marked.

## Author
Ujjal Saha — Data Analyst portfolio | [GitHub profile](https://github.com/Ujjal201) | [LinkedIn](https://www.linkedin.com/in/ujjal-saha-ai/).
