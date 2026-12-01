---
tags: Empirical SE & Benchmarks, Benchmarks & Datasets
url: https://arxiv.org/abs/2611.38050
publication:
date:
dateAdded: 2026-12-01
dateModified:
---
Title: NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature

TL;DR: Introduces a production-scale, from-scratch repository-building benchmark that grades feature completeness instead of only whole-task success or raw test pass rate.

Brief Summary: NL2Repo-Pro asks agents to build 150 real libraries from layered per-feature specifications across five languages, with a median original size of 74K LOC. Its key idea is Feature Acceptance Rate (FAR), which evaluates whether every test touching a feature passes, giving a much better picture of partial progress than test pass rate alone.

Key Result: The strongest system reaches 87.2% test pass rate but only 61.7% FAR, with just 7 of 150 libraries fully accepted, showing that current agents can deliver large fractions of a production library yet rarely complete one cleanly end to end.
