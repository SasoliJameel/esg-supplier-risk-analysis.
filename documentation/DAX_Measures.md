# DAX Measures

This document records the core measures used in the ESG Supplier Risk Analysis report.

```dax
Total Spend =
SUM ( fact_supplier[annual_spend_eur] )
```

```dax
Supplier Count =
DISTINCTCOUNT ( fact_supplier[supplier_id] )
```

```dax
Avg Risk Score =
AVERAGE ( fact_supplier[esg_risk_score] )
```

```dax
Spend-Weighted Risk Score =
DIVIDE (
    SUMX (
        fact_supplier,
        fact_supplier[annual_spend_eur]
            * fact_supplier[esg_risk_score]
    ),
    [Total Spend]
)
```

```dax
High Risk Spend =
CALCULATE (
    [Total Spend],
    fact_supplier[risk_level] = "High"
)
```

```dax
High Risk Spend % =
DIVIDE ( [High Risk Spend], [Total Spend] )
```

```dax
High Risk Suppliers =
CALCULATE (
    [Supplier Count],
    fact_supplier[risk_level] = "High"
)
```

```dax
Audit Coverage % =
DIVIDE (
    CALCULATE (
        [Supplier Count],
        FILTER (
            fact_supplier,
            NOT ISBLANK ( fact_supplier[esg_audit_score] )
        )
    ),
    [Supplier Count]
)
```

```dax
High Risk Without Valid Audit =
CALCULATE (
    [Supplier Count],
    FILTER (
        fact_supplier,
        fact_supplier[risk_level] = "High"
            && ISBLANK ( fact_supplier[esg_audit_score] )
    )
)
```

```dax
High Risk Renewals (12M) =
CALCULATE (
    [Supplier Count],
    fact_supplier[risk_level] = "High",
    fact_supplier[renewal_next_12m] = TRUE ()
)
```

```dax
High Risk Renewal Spend (12M) =
CALCULATE (
    [Total Spend],
    fact_supplier[risk_level] = "High",
    fact_supplier[renewal_next_12m] = TRUE ()
)
```

```dax
Spend Share % =
DIVIDE (
    [Total Spend],
    CALCULATE (
        [Total Spend],
        ALL ( fact_supplier )
    )
)
```

```dax
ISO 14001 Coverage % =
DIVIDE (
    CALCULATE (
        [Supplier Count],
        fact_supplier[iso14001] = TRUE ()
    ),
    [Supplier Count]
)
```

```dax
Risk Colour =
SWITCH (
    TRUE (),
    [Avg Risk Score] > 58, "#E74C3C",
    [Avg Risk Score] > 40, "#F39C12",
    "#27AE60"
)
```

```dax
Risk Category =
SWITCH (
    TRUE (),
    [Avg Risk Score] > 58, "High Risk",
    [Avg Risk Score] > 40, "Medium Risk",
    "Low Risk"
)
```

## Notes

- Percentage and currency formatting is applied in the Power BI model.
- `Risk Colour` returns a hex colour for conditional formatting; it is not intended as a KPI value.
- Audit coverage uses non-blank `esg_audit_score` as the available audit-record indicator.
- Renewal measures use `renewal_next_12m` and the `risk_level = "High"` condition.
