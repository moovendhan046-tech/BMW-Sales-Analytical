Automotive Sales Performance & YoY Growth Analysis (2010–2024)

Tech Stack: SQL (Exploratory Aggregation, YoY Growth Calculations, Conditional Grouping) • Power BI (Interactive Dashboards, Dynamic Date Slicers) • Excel

1. Executive Summary

An end-to-end exploratory and time-series sales analysis covering 15 years (2010–2024) of global BMW sales data across 11 vehicle models, 6 global regions, 4 fuel types, and 3 engine size categories. While macro-level annual sales remain relatively steady between 149M and 164M, Year-over-Year (YoY) percentage growth modeling uncovers sharp divergence across individual models—highlighting rapid expansion in SUVs/flagships (X6 +186.7%, 7 Series +166.7%) alongside steep contraction in sports sedans (M3 -80.0%, 3 Series -33.3%).

2. Key Analytical Findings & Dashboard Insights


A. Macro Yearly Trend & Model-Wise Overall Sales

• Steady Annual Volume (2010–2024): Total yearly sales remain stable across the 15-year period, peaking at 164M in 2022 (followed by 161M in 2024) and dipping to a low of 149M in 2023.
• Cumulative Model Leaders: Across all 11 models, cumulative sales are led by the 7 Series (218M), i8 (215M), X1 (215M), and 3 Series (214M), while the M3 (205M) ranks lowest overall.

B. YoY Model Performance & Growth Divergence (Core Finding)

• Top Growth Models (2010–2024): Average YoY percentage change analysis identifies strong long-term expansion in the X6 (+186.7%), 7 Series (+166.7%), and 5 Series (+146.7%), followed by M5 (+80.0%) and X3 (+80.0%).
• Contracting Models: Only two models show negative average YoY percentage growth over the full period—the M3 (-80.0%) and 3 Series (-33.3%)—while average absolute YoY unit/volume deltas show the sharpest single-period dips in X5 (-1.45M) and M5 (-1.40M).
• Dynamic Year Slicing: Interactive date-range filtering (2010–2024) tracks how Top 3 and Bottom 3 growth rankings shift across custom economic windows.

C. Regional, Powertrain & Engine Category Breakdown

• Regional Distribution: Sales are closely balanced across all 6 global regions, led by Europe (38.59M) and Asia (38.41M), followed by North America (37.56M), Middle East (37.29M), South America (36.95M), and Africa (36.90M). Top model-region combinations include i8 in Europe (39M), X1 in Asia (38M), and 7 Series across North America (38M) & Middle East (37M).
• Fuel Type & Transmission Split:
	• Fuel Mix: Nearly evenly distributed across Hybrid (592M | 25.45%), Petrol (581M | 25.00%), Electric (580M | 24.94%), and Diesel (572M | 24.61%).
	• Transmission Mix: Manual (50.27%) holds a narrow lead over Automatic (49.73%).
• Engine Size Funnel: Medium Engines (732M) generate the highest cumulative sales, followed by Large Engines (627M) and Small Engines (301M — 41.2% of Medium Engine volume).

3. Analytical Workflow & SQL Engineering

1. Data Validation & Schema Profiling: Verified numeric precision, decimal/integer casting, and regional consistency across multi-year records prior to modeling.
2. SQL Exploratory & YoY Queries: Wrote GROUP BY, CASE WHEN, and period-over-period comparison queries to compute cumulative sales, regional/fuel breakdowns, engine size tiers, and YoY growth percentages.
3. Multi-View Power BI Reporting: Built 10 focused analytical views with dynamic year-range slicers to separate macro stability from model-level YoY volatility.

4. Actionable Business Recommendations

1. Re-Evaluate Positioning for Contracting Sedans: Investigate pricing, regional demand, and buyer migration away from the M3 (-80.0%) and 3 Series (-33.3%) toward SUVs like the X6 (+186.7%).
2. Use Rolling YoY % Metrics Over Cumulative Totals: Because cumulative sales hide multi-year declines (e.g., 3 Series ranks 4th in total volume at 214M despite a -33.3% YoY decline), track rolling YoY growth rates to spot downturns early.
3. Prioritize Medium-Engine & Balanced Powertrain Inventory: Align production and regional distribution around Medium Engine platforms while maintaining balanced Hybrid, Electric, Petrol, and Diesel supply across Europe and Asia.

5. Repository Contents

• SQL Queries/ — Exploratory aggregation, regional/fuel breakdown, and YoY growth SQL scripts.
• Dashboard/ — Power BI visual exports covering macro trends, YoY model rankings, regional comparisons, and powertrain splits. 


"Note: This project uses a public Kaggle dataset. Its total sales numbers are much higher than BMW's real-world sales, so the analysis focuses on year-on-year trends, not absolute volume."
