---
tags: Software Understanding, Code Review
url: https://arxiv.org/abs/2611.31316
publication:
date:
dateAdded: 2026-12-01
dateModified:
---
Title: Diffs Are Cheap, Show Me the Trajectory: An Empirical Study of Trajectory-Informed Code Review

TL;DR: Development trajectories can improve automated code review, but raw full trajectories are noisy; compact trajectory views improve reference-comment recall by 4.05 to 7.32 points over diff-only review.

Brief Summary: The paper studies whether review agents should inspect only the final diff or also the coding agent's trajectory. Using 339 implementations of 113 DeepSWE tasks, 882 synthetic reference review comments, and two reviewer harnesses, it compares full trajectory access with four more structured ways of surfacing process evidence.

Key Result: Full trajectory access only modestly helps (23.03% to 25.87% mean reference recall), while curated representations such as evidence-linked maps push recall higher, showing that trajectory structure matters more than simply dumping the raw log into review.
