---
tags: Software Validation, Program Testing
url: https://arxiv.org/abs/2611.21797
publication:
date:
dateAdded: 2026-12-01
dateModified:
---
Title: Can Coding Agents Write and Transpile Unit Tests?

TL;DR: Evaluates Cursor, Claude Code, and Codex on 240 repositories, showing that agent-written test suites often beat human suites on coverage and mutation score, but quality falls on larger projects and translated tests remain unreliable.

Brief Summary: The paper benchmarks three frontier coding agents on unit-test generation across 240 open-source Python, C++, and Rust projects, plus a 50-project C++-to-Rust test-transpilation setting. It combines structural metrics such as line coverage and mutation score with behavior and edge-case judging, which makes the evaluation much stronger than a simple pass-rate comparison.

Key Result: Agent-written suites generally exceed the measured human baseline on aggregate coverage and mutation score, but the gains come partly from writing more tests, degrade sharply as project size grows, and do not carry over cleanly to cross-language test translation.
