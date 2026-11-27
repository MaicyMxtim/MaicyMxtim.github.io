---
layout: report
title: Local Variation in Long-Term Adult Social Care Support across English Councils
summary: Analysis of long-term adult social care support rates across 153 English councils, using funnel plots and a negative binomial model.
---

<p class="series">Social Care Intelligence · Analysis</p>

# Local Variation in Long-Term Adult Social Care Support across English Councils

<p class="byline">Maicy Maritim · 2026</p>
<p class="sources">Data: open government data, to 31 March 2026 · Coverage: 153 upper tier councils · Tools: Python, statsmodels, SciPy, GeoPandas, pytest</p>

## Summary

Long-term support rates across the 153 councils range from 733 to 2,841 adults per 100,000, a 3.9-fold gap. Councils differ about 87 times more than chance alone would produce, so sampling error cannot account for the spread.

A negative binomial model including age structure, deprivation and region explains 63.6 per cent of the deviance. Deprivation is the strongest single factor, at 1.16 times the rate for each standard deviation. The care workforce vacancy rate shows no measurable association with the support rate.

Variation remains after adjustment, with observed to expected ratios from 0.69 to 1.36. Across 18 monthly snapshots, 8 councils sit outside the funnel plot limits in at least four fifths of months.

## Question

Councils in England support very different shares of their adult population. Part of the difference is expected, because populations differ in age and deprivation and councils differ in how easily they recruit care workers. This analysis measures how much variation remains once those factors are accounted for, and which councils are still outliers.

## Data

All sources are open government data, published under the Open Government Licence v3.0 (the Skills for Care estimates are free to reuse with attribution). Every file was downloaded from its published URL and recorded with a download date and a SHA256 hash.

<table>
<caption>Table 1. Data sources</caption>
<tr><th>Source</th><th>Publisher</th><th>Used for</th></tr>
<tr><td>Client level data, long-term support and assessments, to March 2026</td><td>DHSC</td><td>Adults receiving long-term support and assessments completed, by council</td></tr>
<tr><td>Mid-2024 population estimates</td><td>ONS</td><td>Population by single year of age</td></tr>
<tr><td>Indices of deprivation 2019</td><td>MHCLG</td><td>Average deprivation score</td></tr>
<tr><td>ASC-WDS local area estimates 2024/25</td><td>Skills for Care</td><td>Care workforce vacancy rate</td></tr>
<tr><td>Counties and unitary authorities, December 2023</td><td>ONS Open Geography</td><td>Boundaries for the maps</td></tr>
</table>

## Method

Funnel plots were used to compare councils. A funnel plot shows each council as a point, with population size on the horizontal axis and the rate on the vertical axis. Control limits fan out from the national rate, wide for small populations and narrow for large ones, because a rate measured over a small population varies more. The limits were widened for overdispersion, which is the tendency of real councils to vary more than chance predicts, following Spiegelhalter (2005).

A negative binomial model, a regression for counts that allows more variation than a Poisson model, was fitted to the support counts with population as an offset. Age structure, deprivation and the care workforce vacancy rate were standardised, and region indicators were included. Results are reported as rate ratios, the multiplier applied to the rate for a one standard deviation rise in each factor. A ratio of 1.00 means no effect.

A monthly check flags when a publisher reissues a source file, so revisions can be included in later analyses.

## Findings

### Scale of variation

The England rate is 1,475 adults per 100,000. The median council rate is 1,486, and the middle half of councils fall between 1,328 and 1,688. Middlesbrough has the highest rate at 2,841 and the Isles of Scilly the lowest at 733.

Before any adjustment, 125 of 153 councils sit outside the 99.8 per cent limits. Once the limits are widened for overdispersion, 1 council sits outside the 99.8 per cent limits and 17 sit outside the 95 per cent limits.

<figure>
<img src="funnel_long_term_support.png" alt="Funnel plot of long-term support rates by council">
<figcaption>Figure 1. Funnel plot of long-term support rates per 100,000 adults, by council population. Both the unadjusted and the overdispersion-adjusted limits are drawn.</figcaption>
</figure>

### Factors associated with support rates

The model was fitted to 147 councils. Deprivation and the share of adults aged 65 and over are both associated with higher support rates. The care workforce vacancy rate is not. Vacancy pressure is often offered as an explanation for differences between councils, and at this level of aggregation the data gives that explanation no support.

<table>
<caption>Table 2. Negative binomial model, rate ratio per standard deviation</caption>
<tr><th>Factor</th><th>Rate ratio</th><th>95% interval</th></tr>
<tr><td>Share of adults aged 65 and over</td><td>1.086</td><td>1.062 to 1.110</td></tr>
<tr><td>Deprivation score</td><td>1.159</td><td>1.136 to 1.183</td></tr>
<tr><td>Care workforce vacancy rate</td><td>1.002</td><td>0.985 to 1.018</td></tr>
</table>

<figure>
<img src="forest_incidence_rate_ratios.png" alt="Forest plot of rate ratios from the negative binomial model">
<figcaption>Figure 2. Rate ratios and 95% intervals from the negative binomial model.</figcaption>
</figure>

### Geographic pattern

<figure>
<img src="map_support_rate.png" alt="Map of long-term support rates by council">
<figcaption>Figure 3. Long-term support rate per 100,000 adults, by council.</figcaption>
</figure>

## Limitations

Assessment rates vary far more between councils than support rates, which suggests that councils record assessments in different ways. Comparisons between councils on assessment based measures should wait until recording practice converges. The vacancy rate is measured at council level, so the analysis cannot show whether vacancies affect individual services.

## Recommendation

Sustained position outside the funnel plot limits is a suitable trigger for review. When a low rate is being explained, eligibility thresholds should be examined first.
