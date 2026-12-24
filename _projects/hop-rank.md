---
layout: page
title: "Cross-task homogeneity in LLMs"
description: "Even-looking choice frequencies can mask systematic positional preferences"
importance: 1
category: interpretability
related_publications: false
---

**Independent study, Boston University, Fall 2026. Advisor: Naomi Saphra.**

## Question

Does a model carry the same internal habit from one task to another when only the type of reasoning changes?

## Approach

- A closed-ended graph-reasoning testbed: 3 lexical regimes × 2 token-length buckets × 2 reasoning tasks (pattern extraction and deductive reasoning), using the same shuffled context.
- **Hop-Rank**, an edge-level measure that ranks each candidate path by where its edges sit in the context.
- Head-level attribution and ablation on open-weight Qwen2.5 models (3B, 7B, 14B), compared with random-control heads, with a zero-overlap validation split on 7B and 14B.

## Findings

- Aggregate choice frequencies looked nearly uniform, but Hop-Rank exposed systematic positional preferences.
- These preferences varied with the task and with whether the content carried meaning.

## Status

The mechanistic results are preliminary and limited to one model family and small prompt sets. A 13-page technical report documents the design decisions, failed hypotheses, and limitations. Full circuit tracing is the next step I want to take.
