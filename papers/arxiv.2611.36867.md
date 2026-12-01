---
tags: Software Validation, Fuzzing & Dynamic Analysis
url: https://arxiv.org/abs/2611.36867
publication: TOSEM
date:
dateAdded: 2026-12-01
dateModified:
---
Title: Enhancing Protocol Fuzzing via LLM-Generated Semantic-Aware Mutators

TL;DR: Uses LLMs offline to synthesize protocol-aware mutators, parsers, and constraint fixers, letting a fuzzing engine reach deeper states and uncover more bugs than AFLNet or ChatAFL.

Brief Summary: LEMUR-Fuzz turns RFC or protocol-spec knowledge into four checked components per protocol: message templates, parser or reassembler pairs, semantic-aware field mutators, and cross-field constraint fixers. This keeps mutation-based fuzzing protocol aware without putting an LLM in the hot loop, which is a pragmatic design for real fuzzing campaigns.

Key Result: Across 12 implementations over 10 protocols, it improves average branch coverage by 6.93% over AFLNet and 5.28% over ChatAFL, finds all 14 reproducible benchmark bugs, and discovers a previously unknown Mosquitto vulnerability that developers confirmed and fixed.
