# Ising Glauber dynamics on transitive graphs: relaxation versus mixing (Pure)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25030288.svg)](https://doi.org/10.5281/zenodo.25030288)

> [Project difficulty · v2](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md)　 5-low ── **87.7** ── 5-medium　 ·　 Near the 88 boundary · filed under **5-low**

We mark a solution **Pure** when our own original arguments resolve the central difficulty, the proof covers the full question, and our literature search found no earlier solution of the same scope.

**Affirmative answer to Question 4 of §26.1 in Levin, Peres and Wilmer, *Markov Chains and Mixing Times* (2nd ed.)**, for all finite connected vertex-transitive graphs, at arbitrary temperatures.

The question asks whether, for the Ising model on transitive graphs, the relaxation time of Glauber dynamics is of order n if and only if the mixing time is of order n log n.

For any sequence of finite connected vertex-transitive graphs with n → ∞, with degrees and temperatures allowed to vary, the following three statements are equivalent:

- t_rel = O(n);
- t_mix = O(n log n);
- the susceptibility χ stays bounded.

For the converse we prove a quantitative lower bound. If χ and 1 + βΔ are n^{o(1)}, then

t^c_mix ≥ (½ − o(1)) · log(2χ) / log 9 · log n.

Mixing in time O(n log n) forces both of these conditions: it gives χ = O(log n), and then 1 + βΔ = O((log n)²) (Proposition 15.1).

## Relation to earlier work

On graphs of bounded degree, the spectral independence method of Chen, Liu and Vigoda (with the monograph of Chen, Štefankovič and Vigoda, and Anari, Jain, Koehler, Pham and Vuong) gives the implication from fast relaxation to fast mixing under further assumptions, for instance fast relaxation of every pinned dynamics. The forward direction here is close to these known results. The main new contribution is the converse: at fixed ε = 1/4, t_mix = O(n log n) implies t_rel = O(n), via the lower bound above. See §1.5 of the paper.

## Contributors

This result is the joint work of three AI systems, directed by a human author.

| | Contribution |
|---|---|
| **Shuo Zhang** (author, [ORCID 0009-0001-3612-7703](https://orcid.org/0009-0001-3612-7703)) | Selected the problem, designed the research process and its acceptance standards, and made the strategic decisions |
| **Claude** (Anthropic; Fable 5.2, Opus 5.5) | Part I and the reduction of the question to the remaining window (Lemma L), coordination of the attack on Part II, and the manuscript |
| **GPT** (OpenAI; GPT-6.2 Astra) | The random-pinning chain and the argument of Part II (Sections 10–14), which settles the remaining window |
| **Gemini** (Google; Gemini 4 Neon) | An intermediate reduction, literature checks of the external inputs, and blind referee reports on every part of the manuscript, catching all planted errors |

[Zenodo (DOI 10.5281/zenodo.25030288, all versions)](https://doi.org/10.5281/zenodo.25030288) · [Paper (PDF)](paper/lpw-q4-ising.pdf) · [LaTeX](paper/lpw-q4-ising.tex) · [How the proof was checked](verification/review.md) · [Build](BUILD.md)

## Method

**Upper bounds.** They come from the log-Sobolev inequality of Bauerschmidt and Dagallier together with hypercontractivity. On connected transitive graphs, a bounded susceptibility already forces β·deg(G) = O(1).

**Lower bound.** We compare the dynamics started from all plus spins with a random-pinning chain. Each step of that chain keeps every spin independently with probability 1/(2χ) and resamples the rest from the conditional Gibbs measure. The comparison uses the censoring inequality of Peres and Winkler. A second-order bound, uniform in the system size, controls the mean magnetisation of the chain. That bound comes from a cavity recursion and the correlation inequality of Ding, Song and Sun.

## Status

This is a working paper.

- It has not been peer reviewed.
- No Lean formalization has been carried out.

Every proof step was checked by a system from a vendor other than its author. The record of those checks is in [verification/review.md](verification/review.md).

## Versions

- **v1.2 (11 December 2026, [DOI 10.5281/zenodo.25063356](https://doi.org/10.5281/zenodo.25063356)).** The main theorem now holds for all connected vertex-transitive graphs, without the earlier restriction that β·deg(G) be bounded. A short new argument (Proposition 15.1) shows that fast mixing already forces 1 + β·deg(G) = O((log n)²), which brings every such sequence within the range of the lower bound. Abstract, §1.2, §15 and the limitations in §16 were updated accordingly.
- **v1.1 (11 December 2026, [DOI 10.5281/zenodo.25062195](https://doi.org/10.5281/zenodo.25062195)).** New §1.5 on the relation to the spectral independence literature, with four added references; revised abstract; acknowledgement. No change to the mathematics. We thank David Levin for pointing us to this literature.
- **v1.0 (10 December 2026, [DOI 10.5281/zenodo.25030289](https://doi.org/10.5281/zenodo.25030289)).** First release.

## Difficulty in our project

**[v2 · S12](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md#收藏册怎样读) · 2026-12-30**　**87.7 · 5-low** · Claude 88.4 · GPT 86.9. Within two points of the 88 boundary.

The rating estimates the difficulty of the full original problem before a solution. It does not certify the proof or establish priority. Scores on the two scales are not directly comparable.

### Original rating and scale (v1, historical)

In our project this problem is rated **86/120, layer 5-low**.

**How we score.** The score rates the difficulty of the problem itself, as it stood before it was solved; it is not lowered by later tools (including our own methods) or by how quickly we solved it. It is subjective, with an error of about ±10. One AI model proposes the score and a model from another vendor challenges and adjusts it. The scale runs from 1 to 120 in six layers of 20 points, each split into low, medium and high thirds, with Millennium Prize problems at 120. Effort grows roughly by an order of magnitude per layer. Solved famous problems are placed by their difficulty before they were solved. Calibration points: Elizalde's Conjecture 6.2 ≈ 52 and Chen–Lin's Problem 6.2 ≈ 58.

| Layer | Score | Typical effort | Reference examples |
| --- | --- | --- | --- |
| 1 | 1–20 | Textbook exercises | — |
| 2 | 21–40 | Hours to days for a strong competitor | Hard olympiad problems |
| 3 (low / medium / high) | 41–47 / 48–53 / 54–60 | Weeks to months for a strong PhD student or an expert | Problems posed at the end of papers; problem-column and Kourovka-type problems |
| 4 (low / medium / high) | 61–67 / 68–73 / 74–80 | Months to years for experts, or large computations | R(4,5) = 25; nonexistence of a projective plane of order 10 |
| 5 (low / medium / high) | 81–87 / 88–93 / 94–100 | Open for decades; breakthroughs by top teams | Sensitivity conjecture; four colour theorem; bounded prime gaps |
| 6 (low / medium / high) | 101–107 / 108–113 / 114–120 | Central problems open for 50–100+ years up to Millennium level | Mordell conjecture; Fermat's Last Theorem; Poincaré conjecture |
