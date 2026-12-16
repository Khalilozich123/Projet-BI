# Changelog

## Unreleased

### Added
- README, data catalog and DAX measure reference, in English and French.
- Contribution guide, changelog and `.gitattributes`.
- Written report completed: Parts III to IX, conclusion, figures and an Overleaf archive.

### Changed
- Files organised into `data/`, `powerbi/` and `docs/`.
- Power BI project renamed from `Partie1+2+3` to `Sales_Analytics`.
- `localSettings.json` files are no longer tracked.

### Fixed
- Removed the `linguisticSchemaSyncVersion` property from `report.json`, which stopped the report from opening in the April 2026 version of Power BI Desktop.
- `Nb Produits Vendus` counts the products actually sold instead of the whole catalogue.
- The table of products never sold is no longer empty.
- Customer rankings no longer merge customers who share a name (new `Client` column).

## 2026-12-13
- Dashboards open on FY2020, new colour theme, Azure Maps visual.
- `Coût moyen` displayed in dollars.

## 2026-12-10
- Parts VI to VIII: geographic, customer and reseller, and logistics analysis.
- Part IX: five dashboards.

## 2026-12-09
- Parts III to V: DAX measures, commercial and product analysis. Project moved to the PBIP format.

## 2026-12-04
- Part II: star schema.

## 2026-12-03
- Part I: data preparation and written report.
