# Ising Glauber dynamics on transitive graphs: relaxation versus mixing

**Affirmative answer to Question 4 of §26.1 in Levin, Peres and Wilmer, *Markov Chains and Mixing Times* (2nd ed.)**, for every class of connected vertex-transitive graphs on which β·deg(G) is bounded.

The question asks whether, for the Ising model on transitive graphs, the relaxation time of Glauber dynamics is of order n if and only if the mixing time is of order n log n.

Fix a bound B on β·deg(G). For a sequence of finite connected vertex-transitive graphs with n → ∞ and β·deg(G) ≤ B, the following three statements are equivalent:

- t_rel = O(n);
- t_mix = O(n log n);
- the susceptibility χ stays bounded.

The implication "t_rel = O(n) ⇒ t_mix = O(n log n)" holds with no restriction on β·deg(G).

For the converse we prove a quantitative lower bound. If χ and 1 + βΔ are n^{o(1)}, then

t^c_mix ≥ (½ − o(1)) · log(2χ) / log 9 · log n.

[Paper (PDF)](paper/lpw-q4-ising.pdf) · [LaTeX](paper/lpw-q4-ising.tex) · [How the proof was checked](verification/review.md) · [Build](BUILD.md)

## Method

**Upper bounds.** They come from the log-Sobolev inequality of Bauerschmidt and Dagallier together with hypercontractivity. On connected transitive graphs, a bounded susceptibility already forces β·deg(G) = O(1).

**Lower bound.** We compare the dynamics started from all plus spins with a random-pinning chain. Each step of that chain keeps a random fraction 1/(2χ) of the spins and resamples the rest from the conditional Gibbs measure. The comparison uses the censoring inequality of Peres and Winkler. A second-order bound, uniform in the system size, controls the mean magnetisation of the chain. That bound comes from a cavity recursion and the correlation inequality of Ding, Song and Sun.

## Status and attribution

This is a working paper.

- It has not been peer reviewed.
- No Lean formalization has been carried out.

Shuo Zhang directed this AI-assisted work. Each AI system's contribution:

- **Claude** developed Part I and the reduction to the remaining window, and wrote the manuscript.
- **GPT** contributed the random-pinning chain and the argument of Part II.
- **Gemini** contributed an intermediate reduction and refereed every part in blind reviews with planted errors.

Every proof step was checked by a system from a vendor other than its author. The record of those checks is in [verification/review.md](verification/review.md).
