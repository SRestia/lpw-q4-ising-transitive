# How the proof was checked

This working paper has not been peer reviewed. This file records the checks made before release, so a reader can judge how much weight to give them.

## Principle

No step was accepted on the word of the system that produced it. Each part of the proof was checked by an AI system from a different vendor than its author. To measure whether a reviewer was actually reading, the copies sent for review contained deliberately planted errors. A review only counted if it found the planted errors. The reviewer was not told how many errors were planted or where.

## Rounds

| Part | Author | Reviewer | Planted errors | Result |
|---|---|---|---|---|
| Part I (Sections 2–8: susceptibility, log-Sobolev upper bounds, reduction to Lemma L) | Claude | Gemini 4 Neon, two blind reviews (the planted error was in the first) | 1 | found; no other fatal issue |
| Lower bound for transitive graphs of subexponential growth (an earlier route, now superseded and not in the paper) | Claude | Gemini 4 Neon | 2 | both found |
| Part II (Sections 9–14: random-pinning chain, curvature bound, mean estimate) | GPT-6.2 Astra (argument), Claude (write-up) | Gemini 4 Neon, two blind reviews | 2 | both found; no other fatal issue |
| Part II, same copy | as above | Claude, blind (counted only as a reliability check, since Claude co-wrote the text) | 2 | both found |
| Whole manuscript in 7 segments | as above | Gemini 4 Neon | 7 (one per segment) | all 7 found; no fatal issue; 37 minor issues fixed |
| All revisions after the whole-manuscript review | as above | Gemini 4 Neon (re-read of the full diff) | – | no fatal issue and no needed change; new elementary claims confirmed |

Before the whole-manuscript review, the key step of Part II was checked independently. Three separate line-by-line checks by Claude and an adversarial review by Gemini found no fatal error.

## Numerical checks

- **Curie–Weiss model.** Exact computations up to n = 8000 show that the curvature quantity bounded in Proposition 13.1 stays bounded as n grows, instead of growing like √n. Its growth in χ is about χ^2.4, below the χ^5 used in the proof.
- **Small graphs.** Exact enumeration on small transitive graphs found no violation of any stated inequality.
- **Monte Carlo.** Simulations on PSL(2,p) Cayley graphs, which are expanders, were consistent with the window estimates.

## Literature

- Bibliographic data of all journal references were checked against Crossref. The two textbook section numbers were checked against the publishers' tables of contents.
- The external theorems [BD], [DSC], [DSS] and [LPW] were checked against the original texts at the cited theorem and equation numbers.
- Before release we searched arXiv, DataCite (which covers Zenodo) and the Palomar registry of AI-assisted results on 10 December 2026, and again on the same day before release. We found no earlier solution or claimed solution of this question.

## What has not been done

- No Lean formalization.
- No review by a human expert.
