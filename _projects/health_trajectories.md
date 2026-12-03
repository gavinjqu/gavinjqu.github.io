---
layout: page
title: "From Medical Charts to Market Forces: How Health Types Shape Labour-Market Outcomes"
description: "Standard labour-economics models treat health status as static measurements and impose thresholds on continuous values. I instead use an unsupervised machine learning method (k-means clustering) to identify latent health types on individuals' frailty trajectories in pre-retirement years (52–60). Four dynamic health types emerge: a Resilient type (61.3%) with the lowest mean frailty; a Mild type (29.1%) with elevated frailty; a Frail type (8.8%) with a more persistently high frailty level, and a Rapid Decline type (0.7%) that diverges sharply in gradient from the previous three. Descriptively, the more frail types display lower employment, lower earnings, and lower educational qualification than the more resilient types. I find that these latent health types have significant predictive power for future frailty beyond the baseline at age 52, but most of that information is the trajectory's endpoint: conditional on frailty at 60, they add little for employment, retirement, pay or hours. Long-term sickness and disability is the exception, where the types retain predictive power against every benchmark and on held-out individuals; implying health states may be more consequential than health trajectories in determining key labour supply decisions."
img: assets/img/health_types_frailty.webp
importance: 1
category: theses
status: "MSc thesis, University of Essex, 2024 · Advisor: David Zentler-Munro"
pdf: /assets/pdf/Qu_MSc_thesis.pdf
---

MSc thesis, University of Essex, November 2024 (this version September 2026). Advisor: David Zentler-Munro.

[Read the thesis (PDF)](/assets/pdf/Qu_MSc_thesis.pdf){:target="_blank" rel="noopener"}

Standard labour-supply models treat health as a static measure. Using 15 waves of the UK Household Longitudinal Study (UKHLS), I cluster frailty trajectories over ages 52–60 into latent health types with k-means, following Borella et al. (2024). I then test whether the types predict outcomes after age 60 beyond a static frailty measure.

- **Four health types emerge:** resilient (61%), mild (29%), frail (9%), and rapid decline (0.7%).
- **Future health:** the types reproduce some future-frailty results, to my knowledge for the first time outside the US Health and Retirement Study.
- **Labour-market outcomes:** the types add little for employment, pay, or hours once contemporaneous frailty is controlled for.
- **The exception is long-term sickness and disability,** where the types add predictive power that survives every static benchmark and a held-out test with the clustering refit.
- **Methods:** column-mean imputation on an unbalanced panel sorts respondents by interview coverage rather than health. I document this problem and correct for it.
