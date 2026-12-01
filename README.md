# Insurance Risk & Claims Analysis Dashboard

An interactive Power BI dashboard that analyzes car insurance policies and claims, 
showing where claim amounts concentrate across vehicle, coverage, and customer segments.

![Dashboard overview](image/dashboard-overview.png)

## Business Problem
The insurance team needs a single view of claim amounts to understand which segments drive total claims and 
where to investigate risk further.

Full requirements: [`docs/business-requirements.docx`](docs/business-requirements.docx)

## Dataset
- **File:** `data/insurance_policies_data.xlsx`
- **Size:** 37,542 policies, 16 columns
- **Source:** [isi sumber: publik / sintetis / dari kursus]
- **Column definitions:** see [`docs/domain-doc.docx`](docs/domain-doc.docx)

## Key Metrics
| Metric | Value |
|---|---|
| Total policies | 37,542 |
| Total claim amount | $187.8M |
| Average claim amount | $5.0K |
| Average claim frequency | 0.5 per policy |

## Dashboard Contents
- Total claim amount by **car use**, **car make**, and **coverage zone**
- Claim amount by **age group**, **car year**, and **number of kids driving**
- Claim amount by **education** and **marital status** (matrix)
- Gender split of policyholders (18.7K male, 18.8K female)
- A **measure selector** to switch the visuals between measures

## Key Findings
- Private-use vehicles account for **$150.4M (80%)** of total claims, versus $37.4M 
  for commercial use. Private vehicles also make up about **80% of policies**, so the 
  gap reflects portfolio size rather than higher risk per policy.
- Ford ($16.6M) and Chevrolet ($14.8M) have the highest total claim amounts among car makes.
- Total claims are spread almost evenly across the five coverage zones (about 20% each).
- The average claim per policy stays close to **$5.0K** across car use, education, 
  marital status, and coverage zones. Differences in totals are mostly driven by the 
  **number of policies** in each segment.

## Limitations & Next Steps
- Totals alone do not show risk. Adding **average claim per policy** and **claim 
  frequency by segment** would allow a fairer risk comparison.
- Some policies have a claim amount greater than zero while their claim frequency is zero. 
  Check the field definitions in the domain document before interpreting claim amounts 
  as realized losses.
- One policy ID appears twice (37,541 unique IDs across 37,542 rows).
- [Isi kalau data bersifat latihan: "This is a practice dataset, so findings are 
  illustrative and not real business conclusions."]

## Tools
Power BI (data modeling, DAX), Microsoft Excel

## Repository Structure
```
insurance-risk-dashboard/
├── README.md
├── docs/
│   ├── business-requirements.docx
│   └── domain-doc.docx
├── data/
│   └── insurance_policies_data.xlsx
├── dashboard/
│   └── insurance_risk_dashboard.pbix
└── images/
    └── dashboard-overview.png
```

## How to Open
1. Download `dashboard/insurance_risk_dashboard.pbix`
2. Open it with Power BI Desktop (free)
3. If the data source path breaks, point it to `data/insurance_policies_data.xlsx`

## Author
Siti Fadilah Nurkhotimah
