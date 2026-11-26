# Data and preparation 📂

This folder documents the dataset and the preparation decisions for the **Digital Divide in Galicia** project.

## Source

- **Publisher:** Instituto Galego de Estatística (IGE)
- **Table:** T4780 – Equipamiento tecnológico de los hogares
- **Underlying statistical operation:** Household ICT equipment and use survey by the Instituto Nacional de Estadística (INE)
- **Territories:** Galicia and Spain
- **Period:** 2022–2026

The source provides household-level percentages for five technology-access indicators. The published methodology refers to households with at least one member aged 15 to 74.

## Indicators

1. Households with any type of computer
2. Households with Internet access
3. Households with a broadband connection
4. Households with a fixed telephone
5. Households with a mobile telephone

## Data model

The cleaned table is in long (tidy) format:

| Field | Description | Data type |
|---|---|---|
| `Indicador` | Technology-access indicator | Text |
| `Año` | Reference year | Whole number |
| `Territorio` | Spain or Galicia | Text |
| `Valor` | Published percentage value on a 0–100 scale | Decimal number |

Expected grain: one record per **indicator × year × territory**. With five indicators, five years and two territories, the cleaned table contains 50 records.

## Excel / Power Query workflow

1. Preserve the downloaded source in the `Raw_Data` worksheet.
2. Remove non-data header and footer rows from the query input.
3. Standardise indicator labels and column names.
4. Unpivot the year/territory columns to create a long-format table.
5. Split the attribute into `Año` and `Territorio`.
6. Assign appropriate data types.
7. Validate row count, territories, years, blanks and errors.
8. Load the result to `Clean_Data` as `tbl_BrechaDigital`.

## Important handling note

The `Valor` field contains values expressed as percentages on a 0–100 scale (for example, 95.4 means 95.4%). Do not apply Excel percentage formatting directly to these values, because that would display them incorrectly. If a true percentage-formatted numeric field is needed, divide by 100 in a separate derived field and document that transformation.

## Files

The Excel workbook is maintained by the author and is intended to be added to this repository separately. Do not treat this README as a copy of the source dataset. Check the IGE/INE source for the original data and its current methodological notes before reusing it.
