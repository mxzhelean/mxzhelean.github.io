---
layout: page
title: "[EXAMPLE] Ridge regression"
description: Notebook project with a formula and a figure
img: assets/img/ridge.png
importance: 1
category: applications
related_publications: false
---

**Question.** How much regularization does a high-degree polynomial fit need when there are only 30 noisy points?

**Method.** Ridge regression, which has the closed form

$$
\hat{w} = (X^\top X + \lambda I)^{-1} X^\top y
$$

**Result.** Held-out error is lowest at an intermediate $$\lambda$$, and rises on both sides.

{% include figure.liquid loading="eager" path="assets/img/ridge.png" title="Training and held-out error against lambda" class="img-fluid rounded z-depth-1" zoomable=true %}

<div class="caption">Training and held-out error against regularization strength, on synthetic data.</div>

The full notebook is in [the blog]({{ '/blog/' | relative_url }}).
