# World-Bank-Procurement-Spend-Analysis
This project looks at how World Bank corporate procurement spending relates to governance quality in supplier countries. I combined the World Bank’s contract award dataset with the Worldwide Governance Indicators (WGI), cleaned and merged both datasets in Python, calculated several risk metrics, and then analyzed the relationship using statistical models and a Power BI dashboard.
What this project includes
1. Data processing in Python

-Loaded the procurement dataset (contracts above $100K);

-Loaded the WGI dataset with six governance indicators;

-Standardized country names and merged both datasets;

-Normalized WGI scores and converted them into “risk” values
(higher value = higher governance risk);

Calculated:

-Individual risk factors (GE, RL, PV, VA, CC, RQ);

-An overall risk score;

-Risk-weighted spend per contract and per country;

-Country-level and supplier-level summaries;

2. Statistical modelling

-Ran OLS regression to see how each governance risk factor impacts procurement spend;

-Ran a Random Forest Regression to see which risk factors are most important;

-Both methods produced a consistent picture;

-Rule of Law and Regulatory Quality generally reduce spend;

-Government Effectiveness and Political Stability tend to increase spend.

The overall explanatory power is small, which is expected, since procurement behavior depends on many factors beyond governance.

3. Power BI visualization

-Top Countries / Categories / Suppliers by Total Spend;

-Risk-Weighted Spend Map (Low / Medium / High segmentation);

-Year-over-Year trends;

-Bubble charts linking spend vs. average risk

Dataset disclaimer (as published by the World Bank):

This dataset contains contract awards made under World Bank Corporate Procurement Procedures. It includes fixed-price and IDIQ contracts with an estimated value above USD $100,000. (Before Q3 FY25: $250,000+.)

“Supplier Country / Economy” reflects the supplier’s registration location in the Vendor Database, which may not match the actual country of origin.

This dataset does not represent all contract awards, and values for IDIQ contracts are estimates.

For more details: https://www.worldbank.org/en/about/corporate-procurement

Key insights:

-Procurement spending does change depending on governance conditions, but the effect is not huge.

-The strongest negative effects on spend came from:

-Rule of Law;

-Regulatory Quality.

Positive effects came from:

-Government Effectiveness;

-Political Stability.

Random Forest importance ranking showed:

-Government Effectiveness is the most influential risk dimension;

-Control of Corruption also plays a large role.

Countries with both high spend and high governance risk stand out clearly when visualized (e.g., Afghanistan, Bangladesh, Kenya, etc.).
