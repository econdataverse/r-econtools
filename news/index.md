# Changelog

## econtools (development version)

## econtools 0.1.2

- `safe_weo_get()` now uses the most recent WEO release again (requires
  `imfweo` \>= 0.2.0) and fails gracefully with an informative message
  and `NA` values when IMF WEO data is unavailable, instead of erroring
  ([\#13](https://github.com/econdataverse/r-econtools/issues/13)).
- Updated package URLs to the new `econdataverse` GitHub organization.

## econtools 0.1.1

CRAN release: 2026-01-18

- Introduced `safe_weo_get()` and fixed `year = 2025` and
  `publication = "Spring"` until `imfweo` support most recent
  publication again.

## econtools 0.1.0

CRAN release: 2025-09-05

- Initial CRAN submission with
  [`add_gdp_column()`](https://econdataverse.github.io/r-econtools/reference/add_gdp_column.md),
  [`add_gov_exp_column()`](https://econdataverse.github.io/r-econtools/reference/add_gov_exp_column.md),
  [`add_gov_exp_share_column()`](https://econdataverse.github.io/r-econtools/reference/add_gov_exp_share_column.md),
  [`add_income_level_column()`](https://econdataverse.github.io/r-econtools/reference/add_income_level_column.md),
  [`add_iso3_codes_column()`](https://econdataverse.github.io/r-econtools/reference/add_iso3_codes_column.md),
  [`add_population_column()`](https://econdataverse.github.io/r-econtools/reference/add_population_column.md),
  [`add_population_density_column()`](https://econdataverse.github.io/r-econtools/reference/add_population_density_column.md),
  [`add_population_share_column()`](https://econdataverse.github.io/r-econtools/reference/add_population_share_column.md),
  [`add_poverty_ratio_column()`](https://econdataverse.github.io/r-econtools/reference/add_poverty_ratio_column.md),
  and
  [`add_short_names_column()`](https://econdataverse.github.io/r-econtools/reference/add_short_names_column.md).
