# ESG Supplier Risk Analysis | Power BI

An interactive five-page Power BI portfolio project exploring supplier ESG risk, audit coverage, certification status, contract renewals and financial exposure.

> **Data disclaimer:** This project uses a simulated supplier dataset for demonstration and portfolio purposes. The suppliers, countries, sectors and results do not represent real organisations or verified real-world supplier performance.

## Project at a glance

- **300** simulated suppliers
- **16** countries
- **9** sectors
- **5** interactive report pages
- Power BI, Power Query and DAX

## Business objective

Procurement and sustainability teams need a structured way to identify suppliers with elevated ESG risk, understand where exposure is concentrated, monitor audit and certification coverage, and prioritise upcoming contract renewals.

This report demonstrates how supplier-level data can be transformed into an interactive management view and an operational follow-up register.

## Dashboard pages

### 1. Executive Overview
Portfolio-level KPIs, spend by risk category and supplier risk distribution.

![Executive Overview](screenshots/01_executive_overview.jpg)

### 2. Supplier Risk Analysis
Supplier concentration and average ESG risk across countries and sectors. Country, sector and risk-level slicers support interactive exploration.

![Supplier Risk Analysis](screenshots/02_supplier_risk_analysis.webp)

### 3. ESG Audit & Compliance
Audit coverage by country and supplier certification / climate-target status, including ISO 14001, ISO 45001, SA8000 and science-based targets.

![ESG Audit & Compliance](screenshots/03_esg_audit_compliance.jpg)

### 4. Contract & Renewal Risk
High-risk renewals and associated spend, compared across countries and sectors.

![Contract & Renewal Risk](screenshots/04_contract_renewal_risk.webp)

### 5. High-Risk Supplier Register
Supplier-level detail for high-risk suppliers with renewals in the next 12 months, including annual spend, ESG risk score, contract end date and audit age.

![High-Risk Supplier Register](screenshots/05_high_risk_supplier_register.webp)

## Selected findings from the simulated dataset

The unfiltered report shows:

- **€212.00M** total annual supplier spend.
- **300** suppliers in the portfolio.
- **80** suppliers classified as high risk.
- **€62.55M** annual spend associated with high-risk suppliers.
- **29.5%** high-risk spend share.
- **89.0%** audit coverage.
- **18** high-risk suppliers without a recorded valid audit.
- **49.3%** ISO 14001 coverage.
- **23** high-risk suppliers with renewals in the next 12 months.
- **€18.58M** high-risk renewal spend over the next 12 months.

These figures describe the project's simulated data only. They should not be interpreted as external benchmarks or real procurement exposure.

## Tools and techniques

- **Power BI Desktop** — report design, interactive visuals, slicers and KPI cards.
- **Power Query** — data preparation, type handling and display columns for Boolean status fields.
- **DAX** — measures for spend, supplier counts, average and spend-weighted risk, high-risk exposure, audit coverage and upcoming renewals.
- **Data modelling** — fact and dimension tables for suppliers, countries and sectors.
- **Conditional formatting** — risk scores, risk categories and audit-age indicators.

## Data model

The report uses a simple star-schema-style structure:

- `fact_supplier` — supplier-level attributes, spend, ESG scores, audit information, certifications and contract dates.
- `dim_country` — country and region attributes.
- `dim_sector` — sector attributes.
- `_Measures` — DAX measures used by report visuals.

Country and sector dimensions filter the supplier fact table through one-to-many relationships.

## Risk classification

The report uses the following ESG risk score thresholds:

| Risk score | Classification |
|---|---|
| 0–40 | Low |
| Greater than 40–58 | Medium |
| Greater than 58 | High |

## Repository contents

```text
esg-supplier-risk-analysis/
├── README.md
├── LICENSE
├── .gitignore
├── powerbi/
│   └── ESG_Supplier_Risk_Analysis.pbix
├── screenshots/
│   ├── 01_executive_overview.jpg
│   ├── 02_supplier_risk_analysis.webp
│   ├── 03_esg_audit_compliance.jpg
│   ├── 04_contract_renewal_risk.webp
│   └── 05_high_risk_supplier_register.webp
└── documentation/
    ├── DAX_Measures.md
    └── Data_Dictionary.md
```

## How to explore

1. Download `powerbi/ESG_Supplier_Risk_Analysis.pbix`.
2. Open it with Power BI Desktop.
3. Use the Country, Sector and Risk Level slicers to explore the report.
4. Review the supplier register for high-risk suppliers with renewals in the next 12 months.

## Limitations

- The dataset is simulated and intended for portfolio demonstration.
- Risk thresholds and KPI definitions are project assumptions, not an external ESG rating standard.
- Audit coverage is calculated using the presence of a non-blank ESG audit score.
- A missing audit record is treated as missing information, not as a zero score.
- Results depend on the assumptions and fields in the simulated dataset.

## Author

Created as an independent data analytics portfolio project to demonstrate Power BI reporting, data modelling, DAX, data visualisation and business-oriented risk analysis.
