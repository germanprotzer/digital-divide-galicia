# Analysis 📊

This folder documents the analytical approach for comparing digital technology access in Galicia and Spain from 2022 to 2026.

## Analytical questions

- What is the difference between Galicia and Spain for each indicator and year?
- Does the gap narrow or widen over the period?
- Which indicators show the largest and smallest regional differences?
- What is the year-on-year change for each territory and indicator?

## Comparison approach

The cleaned dataset is structured at one record per indicator, year and territory. The initial PivotTable is organised as follows:

- **Rows:** `Indicador`, then `Año`
- **Columns:** `Territorio`
- **Values:** `Valor`

The PivotTable is a starting point for comparison. Subtotals and grand totals across years should be disabled because adding percentage values from different years does not produce a meaningful analytical total.

## Suggested derived measures

Once the PivotTable layout is finalised, calculate:

- **Gap (percentage points):** Galicia value − Spain value.
- **Absolute gap:** absolute value of the difference in percentage points.
- **Year-on-year change:** current-year value − previous-year value, calculated separately for each territory and indicator.

A difference between two percentages should be expressed in **percentage points**, not as a percentage change, unless a relative change is explicitly calculated.

## Interpretation principles

- Compare like with like: same indicator, year and definition.
- Distinguish percentage-point differences from relative percentage changes.
- Do not infer causation from descriptive comparisons.
- Consider the survey population and methodology when interpreting regional differences.
- Avoid treating multi-year sums of percentages as meaningful totals.

## Current progress

The cleaned 50-row table has been loaded into Excel and an initial PivotTable has been created. The PivotTable layout still needs its subtotals and grand totals removed before the comparison is finalised.

No final findings are reported in this repository yet. Conclusions will be added only after the calculations have been checked.
