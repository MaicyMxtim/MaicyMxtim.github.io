---
layout: default
title: Children's Social Work Workforce
---

<header class="hero">
<p class="kicker">Social Care Intelligence · Data analysis</p>
<h1>Children's social work workforce stability across 151 English councils, 2017 to 2025.</h1>
<p class="sub">This project links open government data on the children's social work workforce, Ofsted inspections, children in need and deprivation. Fixed-effects regression tests whether changes in a council's workforce are associated with Ofsted downgrades or poorer outcomes for children the following year, and k-means clustering groups councils by agency staffing rates, turnover and caseloads.</p>
<ul class="chips"><li>Python</li><li>linearmodels</li><li>scikit-learn</li><li>lifelines</li><li>pytest</li></ul>
</header>

<div class="case">

<h2>Brief for a Director of Children's Services</h2>

<p>Agency reliance peaked in 2023 at 19.3 per cent of the children's social work workforce and has fallen to 14.8 per cent. The gap between regions narrowed over the period.</p>

<p>Workforce instability does not predict an Ofsted downgrade. Across 153 authorities and 24 downgrades, no measure of turnover, vacancies, agency use or caseload shifts the risk. With that few events the analysis has limited power to detect a moderate effect.</p>

<p>Agency reliance tracks re-referrals. Within an authority, a one point rise in the agency rate is followed by a 0.10 point rise in re-referrals the next year.</p>

<p>66 authorities form a persistently unstable group. They are less deprived than the rest, so instability tracks something other than deprivation.</p>

<p class="question"><strong>Recommendation.</strong> Track agency reliance as an operational risk to case continuity rather than as an inspection early warning. No open data measures social worker wellbeing at authority level, and that gap limits every conclusion here.</p>

<h2>Results</h2>

<figure>
<img src="trajectory_agency_rate.png" alt="Agency worker rate trajectories by council, 2017 to 2025">
<figcaption>Agency worker rate by council, 2017 to 2025.</figcaption>
</figure>

<figure>
<img src="forest_cox_hazard_ratios.png" alt="Forest plot of hazard ratios for Ofsted downgrades">
<figcaption>Hazard ratios for an Ofsted downgrade. No workforce measure shifts the risk.</figcaption>
</figure>

<figure>
<img src="map_workforce_clusters.png" alt="Map of council workforce clusters">
<figcaption>Councils grouped by agency staffing rate, turnover and caseload.</figcaption>
</figure>

<h2>Method</h2>
<ul>
<li>Open government data on the workforce, Ofsted inspections, children in need and deprivation, combined into one panel for 151 councils from 2017 to 2025.</li>
<li>Fixed-effects regression using workforce measures from the previous year.</li>
<li>Survival analysis of Ofsted downgrades.</li>
<li>K-means clustering to identify persistently unstable workforces.</li>
<li>Automated tests with pytest.</li>
</ul>

<p class="back"><a href="../../">← Back to projects</a></p>
</div>
