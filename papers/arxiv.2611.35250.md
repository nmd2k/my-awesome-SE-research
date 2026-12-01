---
tags: Empirical SE & Benchmarks, Benchmarks & Datasets
url: https://arxiv.org/abs/2611.35250
publication:
date: Nov 25, 2026
dateAdded: 2026-12-01
dateModified:
---
Title: SWE-sweep: Can Agents Autonomously Find and Fix Bugs?

TL;DR: Reframes repository maintenance as open-ended bug discovery plus repair, not issue-conditioned fixing, and shows current agents solve only a small fraction of latent bugs.

Brief Summary: SWE-sweep builds 100 repositories whose selected base commits maximize the number of concurrently present real bugs, then asks an agent to find and fix as many as possible with no hints. The benchmark is notable both for scale (4,068 bugs, 22 languages) and for the curation work needed to ensure bugs are discoverable from the repository alone.

Key Result: The best evaluated model resolves only 4.7% of all bugs, with analyses showing that discovery is the main bottleneck rather than repair once a bug has been found.
