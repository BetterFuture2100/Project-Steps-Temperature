# Project Steps&Temperature w/ Power BI

[Dashboard Page 1](/images/Project1%20page1.png)
## Introduction

The Personal Health & Activity Analytics Dashboard is an interactive data visualization tool built for health enthusiasts, biohackers, and data-driven individuals who want to investigate the direct correlation between daily physical exertion and body temperature. Instead of looking at health metrics in isolation, this dashboard bridges the gap between cause and effect, allowing users to analyze time-lagged data to see exactly how one event influences another.

## Skills Showcased

This project demonstrates a comprehensive blend of data engineering, statistical analysis, and dashboard design. Below are the key competencies utilized to build this analytics tool:

### 1. Advanced Data Analytics & Statistical Modeling
* **Time-Lagged Analytics:** Developed a predictive approach by correlating independent variables from one day (*Steps*) with dependent variables from the following day (*Tomorrow's Temperature*), rather than just looking at same-day data.
* **Statistical Insights:** Implemented core statistical measures within the data model, including correlation coefficients, median baselines, averages, and customized percentage distribution thresholds (*Red Zone %*).
* **Trend & Regression Visualization:** Engineered a scatter plot with a calculated trendline to visually demonstrate the strength and direction of the linear relationship between metrics.

### 2. Business Intelligence (BI) & Dashboard Design
* **User-Centric UX/UI:** Designed an intuitive, interactive user interface featuring dynamic date-range sliders, global filter toggles (*Temperature*, *Steps*), and a dedicated "Reset Filters" action.
* **Advanced Navigation:** Integrated a *Drill-Through* mechanism (*Drill through to Daily Step Details*) allowing users to seamlessly transition from high-level monthly summaries to granular daily logs.
* **Effective Information Hierarchy:** Applied the "Scannable Dashboard" framework—positioning high-level KPI cards at the top for immediate insights, followed by time-series charts, and concluding with deep-dive correlation plots.

## Dashboard Overview

[Dashboard Page 1](/images/Project1%20page1.png)

Delivers immediate high-level metrics including *Median Daily Steps*, *Average Temperature*, a custom *Red Zone %* tracking peak training thresholds, and a real-time calculated *Correlation Coefficient* ($0.05$).
 Compares monthly aggregate activity volumes side-by-side with continuous daily temperature fluctuations, utilizing dynamic median reference lines to highlight baseline deviations.
* **Predictive Correlation Matrix:** Features a multi-variable scatter plot mapping *Steps vs. Next Day Average Temperature*. The integrated linear regression trendline visually confirms a flat correlation coefficient ($r = 0.05$), proving that step variances do not show a meaningful linear relationship with next-day body temperature.

### Page 2: Job Drill Through

[Dashboard Page 2](/images/Project1%20page2.png)

This is the deep-dive page. From the main dashboard, you can drill through to this view to get specific details for quantity of steps for each day.

## Conclusion

The main goal of this project was to determine if daily physical activity (**Steps**) has a direct influence on body recovery (**Next-Day Temperature**). 

The data delivers a clear answer: **There is no meaningful connection.** 

With a calculated **correlation coefficient of 0.05**—and a completely flat trendline on the scatter plot—the analysis proves that walking more (or fewer) steps today does not predict or change your body temperature tomorrow. Your body successfully regulates its baseline temperature regardless of your daily activity levels.

