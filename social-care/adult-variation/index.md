---
layout: default
title: Adult Social Care Variation
---

<header class="hero">
<p class="kicker">Social Care Intelligence · Data analysis</p>
<h1>Variation in adult social care support across 153 English councils.</h1>
<p class="sub">This project compares long-term adult social care support rates across 153 English councils using open government data. Funnel plots identify councils outside the expected range, and a negative binomial model tests whether age structure, deprivation and care workforce vacancies are associated with the differences.</p>
<ul class="chips"><li>Python</li><li>statsmodels</li><li>SciPy</li><li>GeoPandas</li><li>pytest</li></ul>
</header>

<div class="case">

<h2>Brief for a Director of Adult Social Services</h2>

<p>Long-term support rates across the 153 councils run from 733 to 2,841 per 100,000 adults, a 3.9-fold gap. Councils vary about 87 times more than chance alone would produce, so sampling error cannot account for the spread.</p>

<p>A negative binomial model with age structure, deprivation and region explains 64 per cent of that variation. Deprivation is the strongest single factor, at 1.16 times the rate per standard deviation. The care workforce vacancy rate has no measurable effect (1.00, interval 0.99 to 1.02).</p>

<p>Unexplained variation remains wide, from 0.69 to 1.36 times predicted. Over 18 monthly snapshots, 8 councils sit outside the limits in at least four fifths of months.</p>

<p class="question"><strong>Recommendation.</strong> Use sustained position outside the limits as the trigger for review, and look first at eligibility thresholds when explaining a low rate.</p>

<h2>Results</h2>

<figure>
<img src="funnel_long_term_support.png" alt="Funnel plot of long-term support rates by council">
<figcaption>Funnel plot of long-term support rates. Councils outside the limits vary by more than chance allows.</figcaption>
</figure>

<figure>
<img src="forest_incidence_rate_ratios.png" alt="Forest plot of incidence rate ratios from the negative binomial model">
<figcaption>Incidence rate ratios from the negative binomial model.</figcaption>
</figure>

<figure>
<img src="map_support_rate.png" alt="Map of long-term support rates by council">
<figcaption>Long-term support rate by council.</figcaption>
</figure>

<h2>Method</h2>
<ul>
<li>Open government data on adult social care, population, deprivation and care workforce vacancies, combined for 153 councils.</li>
<li>Funnel plots with overdispersion-adjusted limits to identify councils outside the expected range.</li>
<li>Negative binomial regression to test the associations.</li>
<li>A monthly check that flags when a publisher reissues a source file, so revisions can be included in future analyses.</li>
<li>Automated tests with pytest.</li>
</ul>

<p class="back"><a href="../../">← Back to projects</a></p>
</div>
