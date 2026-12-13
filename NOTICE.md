# NOTICE: sources, upstream terms and exclusions

Version v0.1.1, snapshot 2026-12-13. This is not legal advice.

## Included

| Part | Origin | Terms | Treatment |
|---|---|---|---|
| Emission figures (scope1_tco2e, scope2_tco2e, scope3_tco2e, scope2_method, reporting_boundary) | Company-published reports, linked per row in source_url | Reported figures are facts. Third-party data keeps each source's own terms, so each company's own terms for its report still apply. These terms were not reviewed one by one (about 2,400 different source hosts). | Included. Every row links to its source. |
| Carbon3 fields (company_slug, sector label, data_hub_url, record_updated_at, review_flag, normalisation to tCO2e, selection and arrangement) | Carbon3 | Section 4 of the Carbon3 terms (https://carbon3.net/terms) allows CC BY 4.0 for Carbon3's own fields only. Credit: "Source: Carbon3 Data Hub, https://carbon3.net/data" | Released under CC BY 4.0 |

## Left out

| Source | Why | Terms |
|---|---|---|
| CDP responses | CDP data is licensed for non-commercial use only, which CC BY 4.0 does not allow. One row whose source link was on cdp.net was removed. | CDP Open Data Portal Terms of Use and License (April 2024), https://cdn.cdp.net/cdp-production/comfy/cms/files/files/000/009/099/original/CDP_Open_Data_Portal_Terms_of_Use_and_License_JE_WIP__120324.pdf : "These rights explicitly exclude commercial use." and "Use of Content and the Database for any commercial purpose is strictly prohibited." General site terms: https://www.cdp.net/en/terms-and-conditions |
| SBTi Target Dashboard (science-based target status) | The SBTi website terms are not an open licence. They allow non-commercial use with credit and ask others to contact SBTi. Not included until SBTi gives written permission. | https://sciencebasedtargets.org/about-us/website-terms-of-use : "You may retrieve and view content from our site ... and may store these pages for research, your personal use, or other non-commercial use provided that wherever you cite the data, you credit the 'Science Based Targets initiative' as the source and provide a link to the relevant page of the website." and "If you wish to use data from our site in any way not expressly permitted in these terms ... please contact info@sciencebasedtargets.org." |
| Rows with no source link | 2 rows, cannot be traced | |
| Rows with known errors | 7 company-year rows (ICBC 2024, China Merchants Bank 2024, Sunwoda 2023 and 2024, BenQ 2023, Ono Pharmaceutical FY2024 and MTU Aero Engines 2023) held back pending correction in the source database | |

## Not used in this snapshot

- EU ETS and other EEA data are not part of this dataset. For reference, the EEA legal notice says EEA materials are published under CC BY and may be re-used with acknowledgement: https://www.eea.europa.eu/en/legal-notice
- Voluntary carbon credit retirements are not part of this dataset.
