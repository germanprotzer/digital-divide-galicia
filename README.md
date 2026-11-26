# Digital Divide in Galicia: A Comparison with Spain (2022–2026) 📶

An Excel and Power Query project exploring household access to digital technologies in Galicia compared with Spain.

## Project overview

This project examines five indicators of household technology access across Galicia and Spain from 2022 to 2026. The goal is to prepare a reliable, traceable dataset and use it to compare regional results with the national picture over time.

The project is part of a practical portfolio focused on Excel, data preparation, business analysis and BI foundations.

## Questions to explore

- How does Galicia compare with Spain across the selected digital-access indicators?
- Is the gap between Galicia and Spain narrowing, widening or remaining stable?
- Which technologies show the largest differences?
- How have the indicators evolved between 2022 and 2026?

These are analysis questions, not conclusions. Findings will be added after the data validation and comparison are complete.

## Dataset

**Source:** Instituto Galego de Estatística (IGE), table **T4780 – Equipamiento tecnológico de los hogares**, based on the Spanish household ICT equipment and use survey conducted by the Instituto Nacional de Estadística (INE).

**Geographical scope:** Galicia and Spain  
**Period:** 2022–2026  
**Indicators:** 5  
**Expected analytical records:** 50 (5 indicators × 5 years × 2 territories)

The indicators cover households with:
1. Any type of computer
2. Internet access
3. Broadband connection
4. Fixed telephone
5. Mobile telephone

**Important methodological note:** The published percentages refer to households with at least one member aged 15 to 74. The denominator and survey methodology must be considered when interpreting the results.

The original source data is retained separately from the transformed analytical table. No sales, market-share or other synthetic business figures are introduced.

## Tools and techniques

- Microsoft Excel
- Power Query
- Data cleaning and transformation
- Unpivoting columns (wide-to-long transformation)
- Data types and data-quality checks
- PivotTables
- Comparative analysis and dashboard design (planned)

## Workbook structure

The working Excel file is organised into four sheets:

| Sheet | Purpose |
|---|---|
| `Raw_Data` | Original source data, preserved as published |
| `Clean_Data` | Tidy analytical table produced with Power Query |
| `Analysis` | PivotTable and comparative calculations |
| `Dashboard` | Final visual summary (planned) |

The cleaned table is named `tbl_BrechaDigital` and uses the fields `Indicador`, `Año`, `Territorio` and `Valor`.

Values are stored on the source percentage scale (0–100). They should not be converted to Excel percentage formatting without first dividing by 100.

## Repository structure

- `01_Data/` — source, data scope, definitions and preparation notes.
- `02_Analysis/` — analytical questions, comparison approach and findings.
- `03_Dashboard/` — planned dashboard layout and visualisation notes.

## Current status

- [x] Source data imported into Excel.
- [x] Original data retained in `Raw_Data`.
- [x] Power Query transformation completed.
- [x] Clean table created with 50 records and validated column types.
- [x] Initial PivotTable created in `Analysis`.
- [ ] Finalise PivotTable layout and remove misleading grand totals/subtotals.
- [ ] Calculate and interpret Galicia–Spain gaps and year-on-year changes.
- [ ] Build and review the dashboard.
- [ ] Document final findings and limitations.

This status reflects the work completed so far; the analysis and dashboard are not yet presented as finished.

## Data quality and transparency

- Keep the original source data unchanged.
- Record source, period, geography, definitions and relevant methodological notes.
- Distinguish published data from calculations derived during analysis.
- Do not interpret the sum of percentages across different years as a meaningful total.
- Document any limitations before drawing conclusions.

## Author

**German Protzer**  
Data Analytics | Excel | Power Query | Power BI
