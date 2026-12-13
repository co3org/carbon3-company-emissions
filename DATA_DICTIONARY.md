# Data dictionary: emissions.csv / emissions.parquet

One row per company and reporting year (company_slug + year is unique). Encoding UTF-8. Empty CSV cell = null. Snapshot date 2026-12-13.

| Column | Type | Unit | Description | Nulls |
|---|---|---|---|---|
| company_slug | string | | Stable Data Hub identifier for the company. Appended to https://carbon3.net/data/companies/ it gives the company page. | none |
| company_name | string | | Company name as held in the Data Hub, often with a stock ticker in brackets. | none |
| sector | string | | Data Hub sector label for the company (53 distinct values in this snapshot). Carbon3 label, not an official classification. | none |
| year | integer | calendar or fiscal year | Reporting year of the figures, as labelled in the Data Hub. | none |
| scope1_tco2e | decimal | tCO2e | Direct (Scope 1) emissions as reported by the company. | 206 rows (4.4%) |
| scope2_tco2e | decimal | tCO2e | Purchased energy (Scope 2) emissions as reported. See scope2_method. | 330 rows (7.0%) |
| scope3_tco2e | decimal | tCO2e | Value chain (Scope 3) emissions as reported, total across the categories the company counted. | 1,397 rows (29.6%) |
| scope2_method | string | | location, market or unknown, when the Data Hub recorded it. | 2,616 rows (55.5%) |
| reporting_boundary | string | | company_wide when the Data Hub recorded a company-wide boundary. Only that value occurs in this snapshot. | 2,594 rows (55.0%) |
| source_url | string (URL) | | The published report or filing the figures were read from. | none |
| data_hub_url | string (URL) | | The company's page on the Carbon3 Data Hub. Built from company_slug. | none |
| record_updated_at | timestamp (UTC, ISO 8601) | | When the Data Hub last changed the row. | none |
| review_flag | string | | Empty, or one or more of: magnitude_review, yoy_jump_over_50x, contains_zero, separated by semicolons. See below. | empty = no flag |

## Notes on values

- Unit: tonnes of CO2 equivalent, as the Data Hub normalises it. A null is "no figure stored", not zero.
- Values are decimals. Where a value is a whole number it is written without decimals in the CSV.
- Scope totals are as reported. The dataset does not add up scopes and does not fill gaps.

## review_flag values

- magnitude_review: any scope is above 1,000,000,000 tCO2e, or Scope 1 plus Scope 2 is above 500,000,000 tCO2e. Such values are possible for a very few companies (for example a large oil major's Scope 3), but several rows in this snapshot look like unit errors and need checking against the source.
- yoy_jump_over_50x: Scope 1 or Scope 3 is more than 50 times larger or smaller than the same company's previous available year. Can reflect a boundary change, a restatement or an extraction error.
- contains_zero: at least one scope is exactly 0. A zero may be a true reported zero or a placeholder, and has not been separately confirmed.

## Build checks run on this snapshot

Rows excluded before release: 2 (no source link) and 1 (source on cdp.net, not redistributable, see NOTICE.md). A further 7 company-year rows with known errors (ICBC 2024, China Merchants Bank 2024, Sunwoda 2023 and 2024, BenQ 2023, Ono Pharmaceutical FY2024 and MTU Aero Engines 2023) are held back pending correction. 3 duplicate company-year rows were collapsed, keeping the most recently updated one. No negative values. No years outside 2015 to 2026. Full report: qa/qa_report.txt in the preparation folder.
