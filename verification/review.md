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

### Revision v1.1 (11 December 2026)

- David Levin (one of the book's authors) pointed us to the 2026 update of the open-problem list, which records a partial answer under further assumptions via spectral independence (Chen–Liu–Vigoda; Chen–Štefankovič–Vigoda). Our v1.0 did not cite this line of work.
- The cited statements ([CLV] Thm 12, [CŠV] Def 1.2 and Thms 1.6, 1.7, 1.9, [AJKPV] Thm 1) were read in the arXiv versions (2011.02075v4, 2307.13826v5, 2307.10466v1). [CŠV] Thms 1.6 and 1.9 are stated for the hard-core model; the monograph states that analogous statements hold for all 2-spin systems.
- A targeted search for earlier proofs of the converse direction (fast mixing at fixed ε ⇒ fast relaxation, or a lower bound of the form log χ · n log n) found none. The closest method is the censoring argument of Ding and Peres (2011), whose bound does not involve χ. This search did not cover Google Scholar citation lists.
- The new §1.5 was refereed by Gemini 4 Neon against the sources. It found no fatal issue. We adopted its corrections on attribution (spectral independence is due to Anari, Liu and Oveis Gharan, now cited), on separating the two [CŠV] theorems, on the role of Proposition 7.1 (it removes the bound on β·deg(G), not on the degree), on the uniformity of the pinned-relaxation hypothesis, and on Proposition 3.1(1) being essentially [CŠV, Thm 1.7] for the zero-field Ising model. Two of its remarks did not match the sources and were not adopted: [CLV] numbers the theorem as Theorem 12 in arXiv v4, and the remark on ε-uniform mixing is in [CŠV, §1.3].

### Revision v1.2 (11 December 2026)

- The restriction to bounded β·deg(G) was removed from the main theorem by a new short argument (Proposition 15.1, written by Claude). Fast mixing gives χ = O(log n) by Theorem 1.4(3). For β ≤ 1, Remark 14.5(1) then bounds β·deg(G). For β > 1, Proposition 7.1(1) bounds the degree, and the GKS path bound gives χ ≥ n − 2 once β ≥ log n. So 1 + β·deg(G) = O((log n)²), and Theorem 1.2 applies.
- GPT (GPT-6.2 Astra, high effort), a non-author of this step, refereed the argument against excerpts of every result it cites: Theorems 1.2 and 1.4, Propositions 3.1, 5.1, 6.2 and 7.1, the GKS consequences (G1)–(G3), and Section 14. It found no fatal issue and no gap. Its wording suggestions were adopted. This review contained no planted error.

## What has not been done

- No Lean formalization.
- No review by a human expert.
