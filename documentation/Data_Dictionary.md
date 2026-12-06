# Data Dictionary

The report is built around a simulated supplier portfolio. The descriptions below reflect the fields used in the report.

## `fact_supplier`

| Field | Description |
|---|---|
| `supplier_id` | Unique supplier identifier |
| `country` | Supplier country |
| `sector` | Supplier sector |
| `annual_spend_eur` | Annual spend associated with the supplier, in euros |
| `esg_risk_score` | Numeric ESG risk score used in the report |
| `risk_level` | Risk category: Low, Medium or High |
| `esg_audit_score` | ESG audit score; blank indicates no recorded score |
| `last_audit_date` | Date of the latest recorded audit |
| `audit_age_months` | Months since the last recorded audit |
| `iso14001` | Boolean indicator for ISO 14001 certification |
| `iso45001` | Boolean indicator for ISO 45001 certification |
| `sa8000` | Boolean indicator for SA8000 certification |
| `has_science_based_target` | Boolean indicator for a science-based climate target |
| `renewal_next_12m` | Boolean indicator for a contract renewal within the next 12 months |
| `contract_end_date` | Contract end date |

The Power Query transformation also creates presentation fields for Boolean values:

- `SA8000 Status` — Certified / Not Certified
- `ISO 14001 Status` — Certified / Not Certified
- `ISO 45001 Status` — Certified / Not Certified
- `Climate Target Status` — Target Set / No Target Set

## `dim_country`

| Field | Description |
|---|---|
| `country` | Country key / display name |
| `region` | Geographic region |
| `country_risk` | Country risk attribute included in the source model |

## `dim_sector`

| Field | Description |
|---|---|
| `sector` | Sector key / display name |
| `sector_risk` | Sector risk attribute included in the source model |

## Data handling notes

- Decimal values in the source data use a dot as the decimal separator; locale-aware type conversion was used during import.
- Boolean fields are retained as True/False in the model; separate display columns provide user-friendly chart labels.
- Missing audit values are kept blank rather than replaced with zero.
- Country and sector dimension tables relate to `fact_supplier` through one-to-many relationships.
