# Manufacturing Production Line Productivity, Downtime, and Operational Efficiency Analysis | Power BI | Power Query | DAX | Microsoft Excel
 
**Tools:** Power BI Desktop, Power Query, DAX, Microsoft Excel  
**Project focus:** Manufacturing productivity, downtime, operator performance, and product efficiency

## Project Overview

This project examines manufacturing line productivity to compare production time with established standards, identify major downtime sources, and explore differences in operator and product performance. An interactive four-page Power BI report supports both high-level monitoring and detailed investigation of individual production batches.

![dashboard_screenshot](dashboard_screenshot.png)  

## Project Files

- [Executive_Report_Production_Line_Efficiency_Analysis](/Executive_Report_Production_Line_Efficiency_Analysis.pdf)
- [Methodology_Production_Line_Efficiency_Analysis](/Methodology_Production_Line_Efficiency_Analysis.pdf)
- [Power_BI_Dashboard](/dashboard_production_line_efficiency_analysis.pbiz)
- [KPI_Validation_Script](/remote_work_intelligence_analysis.ipynb)
- [Dashboard_Images](/dashboard_production_line_efficiency_analysis_screenshots.pdf)

## Business Objectives

- Measure overall manufacturing time efficiency.
- Compare actual and standard production durations.
- Quantify production time overruns and recorded downtime.
- Identify downtime factors accounting for the greatest lost time.
- Explore operator-level workload, efficiency, and operator-error downtime.
- Compare product-level performance and investigate high-overrun batches.

## Dataset

The source Excel workbook contains four related tables:

| Table | Grain / purpose | Records after preparation |
|---|---|---:|
| Line Productivity | One record per production batch | 38 |
| Line Downtime | One recorded batch–downtime-factor combination per row after unpivoting | 61 |
| Products | One row per product with flavor, volume, and minimum batch time | 6 |
| Downtime Factors | One row per downtime factor, including description and operator-error classification | 12 |

## Data Preparation and Transformation

Prepared the data in Power Query by:

1. Promoting the correct header row in the downtime sheet and checking column types, empty fields, and duplicates.
2. Standardizing batch identifiers as text to support table relationships.
3. Unpivoting the 12 downtime factor columns to **Batch**, **Factor**, and **Downtime Minutes**; blank factor values were omitted in the resulting long-format table.
4. Standardizing product volume into millilitres, including converting 2 L to 2,000 mL.
5. Calculating actual batch duration in minutes, including batches that cross midnight.
6. Merging each product's minimum batch time into the production records.
7. Calculating excess production time as actual production duration minus minimum batch time.

A cross-midnight duration check for batch **422148** returned **130 minutes**. No negative excess production times were observed; the maximum batch overrun was **107 minutes**.

## Data Modelling

The report uses a **star-schema-inspired dimensional model** rather than a strict star schema. Two fact-like tables hold the production and downtime observations; the product and downtime-factor tables supply descriptive attributes.

Relationships:

- `Products[Product]` (1) → `Line Productivity[Product]` (*)
- `Line Productivity[Batch]` (1) → `Line Downtime[Batch]` (*)
- `Downtime Factors[Factor]` (1) → `Line Downtime[Factor]` (*)

## Findings

### Overall productivity

- **38 batches** were produced.
- **3,858 minutes** of actual production time were recorded, compared with **2,470 minutes** of standard time.
- Total excess production time was **1,388 minutes**, and overall time-based production efficiency was **64.02%**.
- **3 of 38 batches** met the standard production time, a compliance rate of approximately **7.9%**.

### Downtime

- Recorded downtime totalled **1,388 minutes** across **35 downtime-affected batches**.
- **Machine adjustment** was the leading individual factor at **332 minutes**, followed by **machine failure (254 minutes)** and **inventory shortage (225 minutes)**.
- These three factors accounted for **811 minutes**, or approximately **58.4%** of recorded downtime.
- The equality of total downtime and total excess production time should be verified *for each batch* before being treated as an exact batch-level relationship.

### Operator performance

- **776 minutes (approximately 56%)** of downtime were classified as operator-related.
- **Machine adjustments** contributed **332 minutes**, approximately **42.8%** of operator-related downtime.
- Recorded operator-related downtime by operator was **Charlie: 228 minutes; Dee: 192; Mac: 192; Dennis: 164**.
- Average operator-related downtime per recorded batch-factor entry was approximately **25 minutes for Charlie, 19 for Dee, 27 for Mac, and 27 for Dennis** (dashboard-rounded values).
- Operator efficiency was approximately **67% for Charlie, 64% for Dee, 63% for Dennis, and 61% for Mac**.

### Product performance

- **CO-600** accounted for the most production batches (**15**) and the largest cumulative excess production time (**494 minutes**).
- **OR-600** had the lowest observed efficiency (approximately **44.44%**), but this is based on **one batch** and should not be treated as a stable product-level pattern.


## Business Implications and Recommendations

1. **Investigate machine adjustments first.** Review setup procedures and recurring adjustment requirements, then monitor minutes lost and affected batches after the review.
2. **Examine machine failures and inventory shortages.** Review maintenance records and material availability to determine which operational improvements are justified.
3. **Compare operators using normalized measures.** Consider average downtime, standard batch requirements, product mix, and number of batches before drawing conclusions from cumulative downtime.
4. **Prioritize high-overrun batches for root-cause review.** Examine their associated factors and validate whether recorded downtime reconciles with excess production time batch by batch.
5. **Track trends over future periods.** Monitor efficiency, standard-time compliance, and the distribution of downtime factors to evaluate whether interventions improve results.

These actions are **recommendations for investigation**, not claims that the underlying root causes have been established.

## Assumptions and Limitations

- A batch whose end time precedes its start time is assumed to finish the following calendar day; the duration logic assumes batches take less than 24 hours.
- Empty downtime-factor cells are treated as no recorded downtime for that factor; they are not evidence of a measured zero-duration incident.
- A downtime row represents a batch-factor combination and might combine multiple incidents of the same factor.
- The dataset does not provide confirmed unit output per batch, so batch counts are not equivalent to units manufactured.
- Operator attribution relies on the assignment and the source `Operator Error` classification.
- Product and operator subgroup sizes differ, and conclusions based on small groups require caution.
- Recorded downtime matching excess production time in aggregate does not alone establish that each batch's entire overrun was caused by the recorded factors.
- The dataset is small and does not, by itself, establish long-term manufacturing patterns.

## Tools and Skills Demonstrated

- **Power Query:** Data profiling, type management, unpivoting, normalization, merges, and custom duration calculations.
- **DAX:** Time-based measures, filter-aware aggregation, distinct counts, ratios, and downtime classification measures.
- **Power BI:** Dimensional relationships, interactive filtering, KPI cards, comparative charts, and drill-down to batch detail.
- **Microsoft Excel:** KPI validation
- **Analytical practice:** Reconciliation checks, definition of KPI denominators, interpretation of variability, and evidence-based recommendations.

## Author

**Tessy Odiley | AnalystLab Africa**
