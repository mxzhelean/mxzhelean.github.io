---
layout: page
title: "Auditing LLMs on teaching assistant tasks"
description: "Master's thesis: good individual answers can hide a narrow range of ideas"
importance: 1
category: evaluation
github: https://github.com/mxzhelean/MSDS-Thesis-Project
related_publications: false
---

[<i class="fa-brands fa-github"></i> Code on GitHub](https://github.com/mxzhelean/MSDS-Thesis-Project)

**Master's thesis, Boston University, 2026. Advisor: Allison McDonald.**

_A Task-Anchored Audit of Epistemic Enclosure in Higher Education LLMs_

## Question

When LLMs support graduate teaching assistants, do structural compliance and lexical diversity capture substantive quality? And does the quality of single answers say anything about the range of ideas a model offers across many answers?

## Approach

- 300 stateless, zero-shot responses from three commercial LLMs on two contrasting tasks: explaining KNN, and suggesting projects for an introductory AI ethics course.
- **Tier 1, individual quality:** task-specific gates for factual accuracy and project-scoping coherence.
- **Tier 2, collective diversity:** lexical variety, analogy distributions, and the presence of structural and marginalized-stakeholder perspectives.
- An LLM-as-judge instrument, validated against blind human coding of a stratified subsample (n = 72).
- Confidence intervals and response-level resampling, since several proposals come from the same response.

## Findings

- Individual quality and distributional breadth did not move together. The model with the strongest project-scoping quality had the lowest lexical diversity.
- In the KNN task, higher factual pass rates went with narrower analogy repertoires across the audited models.
- Structural or marginalized-stakeholder perspectives appeared in 7.34% of automatically coded proposals.

## Limits

The results cover three models, two tasks, and one prompt per task. Judge and human coders agreed well on factual gates and scoping quality, but the judge tended to undercount perspectives, so I treat its perspective counts as conservative bounds.
