---
tags: Maintenance & Evolution, Program Repair
url: https://arxiv.org/abs/2611.40698
publication:
date: Nov 30, 2026
dateAdded: 2026-12-01
dateModified:
---
Title: Two Views, One Fix: Multi-Modal Learning for Automated Vulnerability Repair

TL;DR: Combines source tokens with a vulnerability dependence graph so the repair model can see long-range repair-relevant dependencies instead of only serialized code.

Brief Summary: The paper introduces GraphT5, a graph-augmented automated vulnerability repair model that encodes both the vulnerable function text and a sliced code-property-graph view targeted at the vulnerability. This is a meaningful step beyond "structure as prompt decoration" because the graph is fed directly into the model through a dedicated encoder and gated dual cross-attention.

Key Result: On 2,411 C or C++ samples from three datasets, GraphT5 beats VulMaster by 17.1% relative Exact Match, 19.6% BLEU-4, and 8.1% CodeBLEU, while also producing 12 plausible patches on 81 Vul4C cases and 15 test-passing patches on 35 Vul4J cases.
