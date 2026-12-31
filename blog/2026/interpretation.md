+++
title = "Interpretations of the Hirsch conjecture"
hasmath = false
hascode = false

date = Date(2026, 12, 12)
tags = ["blog","theory"]

rss_title = title
rss_description = "Experts disagree."
rss_pubdate = date
+++

> A series on blog posts on theoretical computer science as a scientific pursuit.
> Table of contents:
> 0. [Introduction](/blog/2026/tcs-as-science)
> 1. Interpretations of the Hirsch refutation (you are here)
> 2. [The big-O model of time](/blog/2026/bigo)
> 3. [The Exponential Time Hypothesis](/blog/2026/eth)
> 4. [The empirical content of theory](/blog/2026/nphard)
> 5. [Conclusion](/blog/2026/tcs-as-science-conclusion)

For this second installment of the series we talk about interpretations of theorems.
Interpretation and opinion are everywhere, though you will mostly find them written within abstracts, introductions, research statements, and grant proposals.
And you can often hear them in talks, which is why attending seminars and workshops is so important.

Today's subject is interpretations of (OpenAI's refutation of) the polynomial Hirsch conjecture.
Two weeks ago [I wrote](/blog/2026/hirsch) about the result itself.
They claim a construction of an infinite family of polyhedra with growing facet count $n$ in sublinear dimension $d = n^{o(1)}$ for which the combinatorial diameter is superpolynomial $n^{\omega(1)}$.

One effect is this: there is a family of polyhedra $\{x : Ax \leq b\}$ with $A \in \mathbb{R}^{n \times d}, b \in \mathbb{R}^n$ such that for every basic feasible solution $x^B = A_B^{-1}b_B, B \subset [n],$ there is an objective vector $c \in \mathbb{R}^d$ such that for every pivot rule, if one were to run a simplex method on the basic feasible solutions of $\{x : Ax \leq b\}$ using that pivot rule, it would take at least $n^{\omega(1)}$ pivot steps before reaching an optimal basic feasible solution maximizing the objective $x \mapsto c^T x$.

This part is technically-mathematically uncontroversial. Let us compare the above statement to an uncontroversial restatement of the result of Klee and Minty:
there is a family of polyhedra $\{x : Ax \leq b\}$ with $A \in \mathbb{R}^{n \times d}, b \in \mathbb{R}^n, n=2d,$ such that **there is a** basic feasible solution $x^B$ **and** an objective vector $c \in \mathbb{R}^d$ such that for **Dantzig's most-negative reduced cost** pivot rule, if one were to run a simplex method on the basic feasible solutions of $\{x : Ax \leq b\}$ using that pivot rule, it would take at least **$2^{n/2}$** pivot steps before reaching an optimal basic feasible solution maximizing the objective $x \mapsto c^T x$.

There are three differences between these two statements.
1. the poly-Hirsch refutation quantifies over every BFS whereas KM quantify existentially.
2. the poly-Hirsch refutation holds for every pivot rule, KM only for the most-negative reduced cost rule (and later literature has studied many other named pivot rules).
3. KM achieve an exponential lower bound, OAI only superpolynomial.

What we ask today is this: what do OAI's and KM's statements say about "the worst-case complexity of the simplex method"?
This depends on who you ask. There are multiple camps of interpretation each with their own respectable opinions, depending largely on what counts as 'a simplex method'.

## Different sides of the argument

There are plenty of people who put in writing that the polytope diameter lower bounds the worst-case complexity of the simplex method. Some recent examples:
[Lasse Wulf says](https://arxiv.org/abs/2502.16398) that "the runtime of the simplex algorithm is lower-bounded by diam(P)".
[Black, Borgwardt and Brugger say](https://arxiv.org/abs/2302.03977) that "the existence of a strongly polynomial pivot rule for the Simplex method would require [the polynomial Hirsch] conjecture to be true".
And [Francisco Santos Leal says](https://arxiv.org/abs/1006.2814) "apart of its central role in polytope theory, the significance of [the polynomial Hirsch] conjecture is that polynomial pivot rules cannot exist for the simplex method unless it holds.
Even [Kaibel and Kukharenko say](https://arxiv.org/abs/2307.05246) that "the motivation for the interest in the diameter of polytopes is that it necessarily bounded by a polynomial in n (i.e., the polynomial Hirsch-conjecture must be true) if a polynomial time pivot rule for the simplex algorithm for linear programming exists."

In another work Santos is more measured, [there he says](https://arxiv.org/abs/1307.5900): "But we do not know whether polynomial pivot rules exist. Of course, this is impossible (or, at least, it would require some delicate strategy to find a good initial vertex) if the answer to the Hirsch question turns out to be that [the maximum diameter for $d$ dimensions and $n$ facets] is not bounded by a polynomial."
This statement acknowledges the relevance of the poly Hirsch conjecture if we reason only about the second phase of a two-phase simplex method, and if we assume that the first phase does not use any knowledge about the objective vector.[^phaseone]

[Adler, Papadimitriou and Rubinstein go the other direction](https://arxiv.org/abs/1404.3320) by saying that "even a super-polynomial lower bound would only falsify the conjectures for primal pivoting rules (ones going through only feasible bases, i.e., vertices of the polytope), but not for the many other kinds of pivoting rules."
Adler still advocates this point of view, [telling Gil Kalai last month](https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/) that "disproving the polynomial Hirsch conjecture does not rule out the existence of a strongly polynomial vertex-following algorithm for LP" and pointing to [this IBM preprint](https://www.researchgate.net/publication/228938187_The_arrangement_method_for_linear_programming_is_equivalent_to_the_phase-one_method) which argues that the diameter of the usual phase-on feasible set is linearly bounded.

There are more results that could be seen to advocate against the diameter/simplex-running-time link. The [previously mentioned paper of Kaibel and Kukharenko](https://arxiv.org/abs/2307.05246) constructs an extended formulation with one additional variable such that the resulting polyhedron has bounded diameter, thus arguing that "if there is a pivot rule for the simplex algorithm for which one can bound the number of steps by a polynomial in the diameter plus the number of facets of the polyhedron of feasible solutions then the general linear programming problem can be solved in strongly polynomial time."
They are very measured in their formulation: although that hypothetical strongly poly time LP algorithm is pivoting exactly like a simplex method, they do not call it a simplex method because it operates on a different polyhedron.

## Telling a story

Everyone agrees what the theorems say, but everyone has different interpretations.
Oftentimes a person's opinion depends on their feelings about what the simplex method *really* is, theoretically speaking.

In [my blog post on the OAI result](/blog/2026/hirsch/) I wrote that it "implies that all hopes are dead for a polynomial time simplex method IF we restrict ourselves to the traditional way of thinking where the algorithm only visits exact basic feasible solutions."
This opinion exists in the context of [our by-the-book paper](https://arxiv.org/abs/2510.21613): there we argue the restriction to exact feasible bases is an artifact of theory that is not backed up by practical implementations of the simplex method.
Instead we argue that measures such as bound perturbation are first-class features of 'the simplex method' and the algorithm cannot be properly understood without accounting for their effect.

All of this is productive scientific disagreement.
We prove theorems because we want to understand certain phenomena, and even when we agree about a theorem we still have room to argue about the extent to which the theorem aids our understanding.
A theorem and its proof can be formalized in Lean, but our understanding and interpretation can only exist inside of people.


[^phaseone]: To the best of my knowledge this is true in practice: neither the starting basis nor the pivot directions during phase one make use of objective data. There are some exceptions: the objective is used during presolve, in [equilibration scaling](https://github.com/ERGO-Code/HiGHS/blob/ae2dc9ee986af5687dc9c0bf2759f3d5e8b558da/highs/lp_data/HighsLpUtils.cpp#L947), and when [sampling the bound perturbations](https://github.com/ERGO-Code/HiGHS/blob/ae2dc9ee986af5687dc9c0bf2759f3d5e8b558da/highs/simplex/HEkkPrimal.cpp#L2823). But under pre-2025 theorists' understanding of the simplex method, none of those things existed. So I won't fault Paco for not knowing about them.
