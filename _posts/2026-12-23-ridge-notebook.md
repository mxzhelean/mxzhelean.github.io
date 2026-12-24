---
layout: post
title: "[EXAMPLE] A notebook, rendered as a post"
date: 2026-12-23 10:00:00-0500
description: Ridge regression on synthetic data
tags: notebook
giscus_comments: false
related_posts: false
---

This notebook fits a high-degree polynomial with ridge regression and shows how the error changes with the regularization strength.

{::nomarkdown}
{% assign jupyter_path = "assets/jupyter/ridge.ipynb" | relative_url %}
{% capture notebook_exists %}{% file_exists assets/jupyter/ridge.ipynb %}{% endcapture %}
{% if notebook_exists == "true" %}
{% jupyter_notebook jupyter_path %}
{% else %}

<p>Sorry, the notebook you are looking for does not exist.</p>
{% endif %}
{:/nomarkdown}
