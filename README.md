# Carbon3 Data Hub: company-reported greenhouse gas emissions (open snapshot)

Version v0.1.1, snapshot 2026-12-13.

A table of company-reported greenhouse gas emissions (Scope 1, 2 and 3, in tonnes of CO2 equivalent) taken from the public Carbon3 Data Hub, one row per company and reporting year, with a link to the source report on every row.

- Rows: 4,716 company-year records
- Companies: 2,496
- Reporting years: 2019 to 2026 (most rows are FY2023: 1,483, FY2024: 2,039 and FY2025: 1,092)
- Formats: CSV and Parquet (same content)
- Seven company-year rows with known errors (ICBC 2024, China Merchants Bank 2024, Sunwoda 2023 and 2024, BenQ 2023, Ono Pharmaceutical FY2024 and MTU Aero Engines 2023) are held back pending correction.
- Licence: CC BY 4.0 for the Carbon3 compilation. See "Licence and source terms" below.
- Browse the same data on the web: https://carbon3.net/data

## What is in the files

| File | Content |
|---|---|
| emissions.csv, emissions.parquet | One row per company and reporting year |
| DATA_DICTIONARY.md | Every column, its type, unit and null meaning |
| NOTICE.md | Sources, upstream terms and what was left out |
| CITATION.cff | How to cite |

### Columns (short version)

company_slug, company_name, sector, year, scope1_tco2e, scope2_tco2e, scope3_tco2e, scope2_method, reporting_boundary, source_url, data_hub_url, record_updated_at, review_flag. The full definitions are in DATA_DICTIONARY.md.

## Where the numbers come from

Each figure was read from a report that the company published (sustainability report, annual report, stock exchange filing and similar). The report link is in source_url. The Data Hub extracts these figures with AI assistance, checks them against the source, and normalises the units to tCO2e. The extraction is not perfect, so please follow the source_url before you rely on a single figure.

Carbon3 does not estimate or model emissions in this dataset. A blank value means no figure was stored for that scope, not that the company emitted nothing.

## Coverage

- Scope 1 is present in 95.6% of rows, Scope 2 in 93.0% and Scope 3 in 70.4%.
- Coverage follows what Carbon3 has processed so far. A company that is missing has not been reached yet. It does not mean the company reports nothing.
- Most rows are for 2023 to 2025 reporting years. Earlier years are sparse (88 rows before 2023).
- scope2_method (location or market based) is stated in 44.5% of rows. reporting_boundary is stated in 45.0% of rows.

## Update cadence

The Data Hub refreshes daily or as sources change. This dataset is a dated snapshot. Planned cadence: a new snapshot each month, tagged by date. The snapshot date for this version is 2026-12-13.

## Known limitations

- Figures are as reported by each company, under that company's own boundary and method. They are not harmonised across companies, so compare with care.
- Values were extracted with AI assistance. `review_flag` marks rows that need a second look: magnitude_review (2 rows with an implausibly large value, for example a Scope 3 figure over 1 billion tCO2e), yoy_jump_over_50x (32 rows where Scope 1 or 3 differs from the same company's adjacent year by more than 50 times) and contains_zero (157 rows with a reported or stored zero that has not been separately confirmed). Flagged rows are kept so nothing is hidden, but treat them as unverified.
- Years are the reporting year as labelled in the Data Hub. Fiscal year end dates differ between companies.
- Some source links point to a third-party host that republishes the company's report. Check the report itself if it matters.
- This dataset does not include any science-based target status, credit or offset data.

## Licence and source terms

Section 4 of the Carbon3 terms (https://carbon3.net/terms) allows CC BY 4.0 for Carbon3's own fields only, meaning the selection, normalisation, matching, identifiers, flags and compilation the Data Hub adds (https://creativecommons.org/licenses/by/4.0/). When you reuse those fields, please credit "Source: Carbon3 Data Hub, https://carbon3.net/data". Data taken from third-party sources, such as the emission figures in company reports, stays under each source's own terms. The emission figures are facts that each company reported, and every row links to its report. See NOTICE.md for the sources that were excluded and why.

## How to cite

Carbon3 (2026). Carbon3 Data Hub: company-reported greenhouse gas emissions, open snapshot v0.1.1 (2026-12-13). https://carbon3.net/data

Short credit line: "Source: Carbon3 Data Hub, https://carbon3.net/data" and link the company's Data Hub page (the data_hub_url column) where you show a single company.

## About

The Carbon3 Data Hub is a free public directory of company emissions, targets and related registries: https://carbon3.net/data . Questions or corrections: use the contact form at https://carbon3.net .

## Changelog

### v0.1.1 (correction, 13 December 2026)

- Removed 7 company-year rows found wrong in a later review: ICBC 2024, China Merchants Bank 2024, Sunwoda 2023 and 2024, BenQ 2023, Ono Pharmaceutical FY2024 and MTU Aero Engines 2023.
- Added back 4 company-year rows that were held back from v0.1, with the corrected values now in the Data Hub: Acer 2023, JD Sports Fashion 2025, Kyocera 2024 and NTT 2024.
- Corrected Cummins 2023 Scope 1 from 297,271 to 294,759 tCO2e, the value now in the Data Hub.
- Cleared the yoy_jump_over_50x flag on 4 rows whose jump came from a removed neighbour: BenQ 2024, China Merchants Bank 2025, MTU Aero Engines 2024 and Ono Pharmaceutical 2025.
- Net change: 4,719 to 4,716 rows, 2,495 to 2,496 companies.

### v0.1 (13 December 2026)

- First open snapshot. Four company-year rows with known unit errors (Acer 2023, JD Sports Fashion 2025, Kyocera 2024 and NTT 2024) were held back.
