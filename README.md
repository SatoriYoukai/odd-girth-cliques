# Odd cycle packings and faster approximation for geometric cliques

Siyuan Li · [Paper](main.pdf) · [LaTeX source](main.tex) · [Checksums](SHA256SUMS)

For maximum-weight clique on disk graphs and three-dimensional unit-ball graphs, the deterministic approximation scheme in [Theorem 2](main.pdf#page=1) runs in $2^{O(\varepsilon^{-2}\log(2/\varepsilon))}L^{O(1)}$ time. Given the graph, weights and accuracy, it returns a clique of weight at least $(1-\varepsilon)$ times optimum. No coordinates or radii are needed. Weights are nonnegative rationals and $L$ counts all input bits.

The improvement over [Das, Das and Islam, Theorem 25](https://arxiv.org/pdf/2612.31106v1#page=17) comes from reducing the depth of their recursion.

* [Theorem 1](main.pdf#page=1) concerns independent sets. Suppose the odd girth is at least $4b+3$ for an integer $b\ge2$. Suppose at most $q$ vertex-disjoint induced odd cycles can occur with no edges between them. A polynomial-time algorithm guarantees a fraction $(1-1/b)^q$ of optimum without taking $b$ or $q$ as input.
* [Lemma 3](main.pdf#page=2) pairs layers around two vertices of a shortest odd cycle. Deleting one such pair separates two bipartite pieces and leaves a region with smaller packing number.
* [Theorem 4](main.pdf#page=3) gives the weighted additive approximation under a bounded neighbourhood VC dimension. This step takes a packing bound and an error parameter as input. [Section 4](main.pdf#page=4) applies it to complements of closed neighbourhoods using packing bound one.

The proofs require no computational certificates. The results do not determine the four-dimensional Borsuk number.

## Rebuilding

Check the original files with `sha256sum -c SHA256SUMS`. The PDF was built with Tectonic 0.17.0 using `SOURCE_DATE_EPOCH=1798663620 tectonic main.tex`. The timestamp is a build constant.

## Contributions and verification

Siyuan Li organized the project and set its goals and review criteria. Google's Gemini 4 Neon explored local fractional colouring and geometric properties of diameter graphs that motivated the question. OpenAI Codex with GPT models developed the two-root construction, the packing argument and its algorithmic applications, checked the literature, ran small examples, wrote the manuscript and conducted the internal reviews. There has been no independent human verification.
