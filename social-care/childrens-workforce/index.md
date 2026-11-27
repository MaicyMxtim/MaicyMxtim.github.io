---
layout: report
title: Workforce Stability and Outcomes in Children's Social Work, 2017 to 2025
summary: Analysis of whether instability in the children's social work workforce is associated with Ofsted downgrades and outcomes for children across 151 English councils.
---

<p class="series">Social Care Intelligence · Analysis</p>

# Workforce Stability and Outcomes in Children's Social Work, 2017 to 2025

<p class="byline">Maicy Maritim · 2026</p>
<p class="sources">Data: open government data, 2017 to 2025 · Coverage: 151 English councils · Tools: Python, linearmodels, scikit-learn, lifelines, pytest</p>

## Summary

Agency reliance in children's social work peaked in 2023 at 19.3 per cent of the workforce and had fallen to 14.8 per cent by 2025. The gap between the highest and lowest region narrowed over the period.

Workforce instability does not predict an Ofsted downgrade. Across 153 councils and 24 downgrades, no measure of turnover, vacancies, agency use or caseload changed the risk. With so few events the analysis has limited power to detect a moderate effect.

Within a council, a one percentage point rise in the agency rate is followed by a 0.10 percentage point rise in re-referrals the next year. Clustering identified 66 councils with persistently unstable workforces, and these are less deprived than the rest.

## Question

A council that cannot keep its social workers is often treated as being at risk, and agency reliance in particular is read as a warning sign. That belief informs decisions about intervention and improvement support. This analysis tests whether open data supports it. Instability is measured by turnover, vacancies, agency reliance, caseload and sickness absence. The outcomes are an Ofsted downgrade, re-referrals within twelve months, repeat child protection plans and children moved between three or more placements.

## Data

All sources are open government data published under the Open Government Licence v3.0. The panel holds 1,349 council years covering 151 councils. Six areas reorganised during the period, so every source was translated onto one set of council codes before joining.

<table>
<caption>Table 1. Data sources</caption>
<tr><th>Source</th><th>Publisher</th><th>Used for</th></tr>
<tr><td>Children's social work workforce, 2017 to 2025</td><td>DfE</td><td>Turnover, vacancies, agency use, caseload, sickness absence</td></tr>
<tr><td>Children in need census</td><td>DfE</td><td>Re-referrals, repeat protection plans</td></tr>
<tr><td>Children looked after in England</td><td>DfE</td><td>Children with three or more placements</td></tr>
<tr><td>Local authority inspection outcomes to March 2026</td><td>Ofsted</td><td>Inspection dates and grades</td></tr>
<tr><td>Indices of deprivation 2019</td><td>MHCLG</td><td>Average deprivation score</td></tr>
<tr><td>Mid-2024 population estimates</td><td>ONS</td><td>Population aged 0 to 17</td></tr>
</table>

## Method

A Cox proportional hazards model, a regression for how long an event takes to happen, was used for Ofsted downgrades. Each council enters at its first inspection and is followed until a downgrade or 31 March 2026. Every workforce measure is lagged by one year, so the model asks whether last year's staffing predicts this year's judgement.

Fixed effects panel regressions were used for the other outcomes. These compare a council with itself over time, so everything about a council that does not change is accounted for, and year effects absorb national changes. Standard errors are clustered by council.

K-means clustering was used to group councils with similar trajectories of agency rate, turnover and caseload. Each measure was standardised within its year, and the number of groups was chosen by the silhouette score.

## Findings

### Agency reliance and turnover

Agency use peaked in 2023 at 19.3 per cent of the workforce and stood at 14.8 per cent in 2025. The gap between the highest and lowest region narrowed from 17.4 to 13.5 percentage points. In 2025 the highest region was the South West at 20.8 per cent and the lowest was Yorkshire and The Humber at 7.3 per cent. Turnover peaked in 2022 at 18.9 per cent and fell to 12.8 per cent by 2025.

<figure>
<img src="trajectory_agency_rate.png" alt="Agency rate by region, 2017 to 2025">
<figcaption>Figure 1. Agency rate by region, 2017 to 2025.</figcaption>
</figure>

### Ofsted downgrades

Of 153 councils followed from their first inspection, 24 were downgraded and 129 were not. The model uses 876 council years. None of the five measures has an interval that excludes one, so none changes the risk of a downgrade on its own. This is a null result, and an effect of moderate size could still escape detection with so few downgrades.

<table>
<caption>Table 2. Cox model, previous year measures</caption>
<tr><th>Measure</th><th>Hazard ratio</th><th>95% interval</th></tr>
<tr><td>Agency rate</td><td>1.001</td><td>0.978 to 1.024</td></tr>
<tr><td>Turnover rate</td><td>1.007</td><td>0.973 to 1.043</td></tr>
<tr><td>Average caseload</td><td>1.053</td><td>0.960 to 1.155</td></tr>
<tr><td>Vacancy rate</td><td>0.999</td><td>0.976 to 1.023</td></tr>
<tr><td>Deprivation score</td><td>0.999</td><td>0.969 to 1.029</td></tr>
</table>

<figure>
<img src="forest_cox_hazard_ratios.png" alt="Forest plot of hazard ratios for an Ofsted downgrade">
<figcaption>Figure 2. Hazard ratios and 95% intervals for an Ofsted downgrade.</figcaption>
</figure>

### Outcomes for children

For re-referrals within twelve months (1,156 council years, 150 councils), a one percentage point rise in the previous year's agency rate is followed by a 0.099 percentage point rise in the re-referral rate (95% interval 0.030 to 0.168). The effect is small and is measured within councils. For repeat child protection plans, agency reliance points the other way, at -0.072 percentage points, and a single measure moving two outcomes in opposite directions calls for caution.

### Persistently unstable workforces

Clustering identified 66 councils with a persistently unstable workforce. They are less deprived than the rest, so instability tracks something other than deprivation.

<figure>
<img src="map_workforce_clusters.png" alt="Map of council workforce clusters">
<figcaption>Figure 3. Councils grouped by agency rate, turnover and caseload trajectories.</figcaption>
</figure>

## Limitations

Open data holds no measure of social worker wellbeing at council level. Published sources record how many social workers left, not how the remaining ones are. Sickness absence and agency reliance are weak proxies, so every conclusion about wellbeing is inferred from staffing behaviour. With 24 downgrades, the survival analysis has limited statistical power.

## Recommendation

Agency reliance is best tracked as an operational risk to case continuity, and the data gives no support for treating it as an early warning of an inspection downgrade.
