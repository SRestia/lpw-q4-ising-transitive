# Ising Glauber dynamics on transitive graphs: relaxation versus mixing

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25030288.svg)](https://doi.org/10.5281/zenodo.25030288)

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
