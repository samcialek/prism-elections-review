# PRISM Elections Review

Interactive review tool for adjudicating disagreements between **PRISM** (the Political Refraction and Identity Spectrum Model quiz engine) and **ChatGPT** on archetype-to-candidate election voting, 1936-1960.

Loads 94 disagreement records — each is a (year, archetype) cell where PRISM's nearest candidate and ChatGPT's predicted vote differ.

## Features

- Archetype node signature (14 nodes × position × salience × anti-flags)
- PRISM vs ChatGPT matchup with both candidates' 14-node profiles
- Per-node pull chart: Δ contribution to D² showing which nodes drive the disagreement (anti-flag markers when triggered)
- Cross-year context: other years where the same archetype disagrees
- Decision verdicts: PRISM / ChatGPT / Tolerate either / Neither / Skip
- Free-text notes + tag chips (signature issue, scoring issue, candidate profile, judgment call, ChatGPT error, PRISM blindspot)
- Filters (year, undecided-only, decided-only); keyboard shortcuts; JSON export

Decisions persist in browser localStorage.

## Source

Source analysis lives in the main PRISM repo under `results/reconciliation/`.
