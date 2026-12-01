---
tags: Maintenance & Evolution, Program Repair
url: https://arxiv.org/abs/2611.40186
publication:
date: Nov 30, 2026
dateAdded: 2026-12-01
dateModified:
---
Title: DUPLEX: A Dual-Plane Architecture for Monitored and Staged Repo-Level Code Repair

TL;DR: Splits repo-level repair into a monitor plane plus staged worker contexts to reduce agent stagnation and keep long-horizon repair on track, especially for cheaper open models.

Brief Summary: DUPLEX analyzes common failure patterns in public SWE-bench agent traces and then designs around them: loop detection and context backoff in the monitor plane, plus separate reproduction, implementation, and QA stages with controlled communication in the worker plane. The contribution is more about agent architecture and progress management than a new model.

Key Result: On SWE-bench Verified, DUPLEX improves repair accuracy by 10.0 percentage points over the strongest compared baseline with open-source models, and stays first or tied first across all evaluated backbone sizes.
