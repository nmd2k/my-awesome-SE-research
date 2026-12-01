---
tags: Software Security, Secure Software Generation
url: https://arxiv.org/abs/2611.26312
publication:
date:
dateAdded: 2026-12-01
dateModified:
---
Title: Static Analysis Guidance for Secure LLM Code Generation

TL;DR: Injecting static-analysis findings during generation can approach iterative repair-loop security gains at a fraction of the token cost, but only when alerts align with the task and the model can apply the fix.

Brief Summary: The paper isolates the value of static-analysis feedback by comparing two in-generation guidance strategies against iterative repair baselines and unguided or self-refine controls across three Python security benchmarks. It explicitly studies when analyzer feedback helps, when it is ignored, and when it makes the model overcomply with the tool instead of the task.

Key Result: On RiskyPy with DeepSeek-V4.1-flash, Steering improves the functional-and-secure rate from 52.5% to 64.4% while using 1.7x baseline tokens, close to the best iterative approach at 66.2% but far cheaper; gains collapse when alerts miss the bug or conflict with the specification.
