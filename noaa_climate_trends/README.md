# NOAA Climate Trends (2015–2020)

This project analyzes NOAA GSOD climate data using BigQuery and Python to explore:
- Year-over-year temperature trends
- Monthly climate patterns
- Extreme weather indicators (heat, fog, precipitation)
- Data engineering with multi-table UNIONs
- Time-series reshaping with pandas pivot tables

The analysis pipeline includes:

1. Pulling BigQuery public NOAA GSOD data (2015–2020)
2. Combining yearly tables using SQL `UNION ALL`
3. Aggregating monthly average temperatures
4. Pivoting data for year-over-year comparisons
5. Visualizing climate trends with Matplotlib

This notebook is part of a broader Climate Analytics Portfolio.
![Climate Trend 2015–2020](noaa_trend_2015_2020.png)
*Year-over-year average monthly temperature trends from NOAA GSOD (2015–2020).*
