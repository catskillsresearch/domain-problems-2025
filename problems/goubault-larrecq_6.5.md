# Ten open problems about semitopological cones and semitopological barycentric algebras

**Jean Goubault-Larrecq**  
Université Paris-Saclay, CNRS, ENS Paris-Saclay,  
Laboratoire Méthodes Formelles, 91190 Gif-sur-Yvette, France  
`jgl@lmf.cnrs.fr`

A *cone* $\mathfrak{C}$ is like a real vector space, except that only scalar multiplication by *non-negative* real numbers is allowed, and the axioms that require subtraction or multiplication by negative numbers are removed. A cone is *semitopological* if and only if addition $+ : \mathfrak{C} \times \mathfrak{C} \to \mathfrak{C}$ and scalar multiplication $\cdot : \mathbb{R}_+ \times \mathfrak{C} \to \mathfrak{C}$ are separately continuous, where $\mathbb{R}_+$ is given the Scott topology of its usual ordering. Then scalar multiplication is jointly continuous. $\mathfrak{C}$ is *topological* if and only if $+$ is jointly continuous as well. These were studied by Klaus Keimel [1].

A *barycentric algebra* is an abstraction of the notion of convex set. This is a set $\mathfrak{B}$ with a ternary operation $(x, a, y) \in \mathfrak{B} \times [0, 1] \times \mathfrak{B} \mapsto x +_a y \in \mathfrak{B}$ satisfying the laws one would expect from the map $(x, a, y) \mapsto a \cdot x + (1 - a) \cdot y$ on a cone $\mathfrak{C}$ or a real vector space. $\mathfrak{B}$ is *semitopological* if the map $(x, a, y) \mapsto x +_a y$ is separately continuous, where $[0, 1]$ is given its usual metric topology; it is *quasitopological* if and only the map $(x, a) \mapsto x +_a y$ is jointly continuous for every fixed $y \in \mathfrak{B}$; it is *topological* if and only if $(x, a, y) \mapsto x +_a y$ is jointly continuous. See [2] for their theory. The same paper lists a few open problems, which we will summarize, and expand upon slightly, here.

One example of a topological cone is the space $\mathfrak{M}X$ of all Borel measures on a topological space $X$, or the space $\mathbf{V}X$ of continuous valuations, with the weak topology, and the obvious algebraic operations. This does not embed into any real vector space, because any cone that embeds in a vector space is cancellative ($x + z = y + z$ implies $x = y$), and the fact that measures and valuations can assume the value $\infty$ contradicts cancellativity. The subspaces $\mathfrak{M}_1X$ of probability measures on $X$, or $\mathbf{V}_1X$ of probability valuations on $X$, are topological barycentric algebras. The spaces $\mathfrak{M}_{\leq 1}X$ of subprobability measures and $\mathbf{V}_{\leq 1}X$ of subprobability valuations are *pointed* topological algebras. A pointed (semi-, quasi-)topological barycentric algebra is one with a distinguished element $\perp$ (*the point*) that is least in the specialization preordering: in the cases of $\mathfrak{M}_{\leq 1}X$ and $\mathbf{V}_{\leq 1}X$, this is the zero measure and the zero valuation.

Every topological cone is semitopological. For a barycentric algebra, we have the implications topological $\Rightarrow$ quasitopological $\Rightarrow$ semitopological. Every semitopological cone, seen as a semitopological barycentric algebra, is quasitopological, but we may wonder whether this generalizes to barycentric algebras.

Is every pointed topological barycentric algebra strictly embeddable? Same question with “quasitopological” instead of “topological”.

A semitopological barycentric algebra (or cone) $\mathfrak{B}$ is *locally affine* (resp. *locally linear*, when $\mathfrak{B}$ is pointed or a cone) if and only if its topology has a subbase of open sets of the form $\Lambda^{-1}({]1, \infty]})$, where $\Lambda$ ranges over the affine (resp. linear) lower semicontinuous maps from $\mathfrak{B}$ to $\overline{\mathbb{R}}_+$; $\overline{\mathbb{R}}_+$ is $\mathbb{R}_+$ plus a point $\infty$ larger than all others. “Locally affine” and “locally linear” really mean the same thing on semitopological pointed barycentric algebras and cones, but “locally linear” is the standard notion on cones, and would make no sense on non-pointed semitopological barycentric algebras. Every locally affine semitopological barycentric algebra is topological.

A semitopological barycentric algebra (or cone) $\mathfrak{B}$ is *locally convex* if and only if every point has a base of convex open neighborhoods. It is *weakly locally convex* if and only if every point has a base of convex neighborhoods. We have the implications locally affine $\Rightarrow$ locally convex $\Rightarrow$ weakly locally convex. ${]-\infty, 0]}$ is locally convex but not locally affine, because its only affine lower semicontinuous maps to $\overline{\mathbb{R}}_+$ are constant.

**Problem 6.5.** Is weak local convexity the same notion as local convexity on semitopological cones? on semitopological pointed barycentric algebras? on semitopological barycentric algebras?

Not every semitopological, or even topological, barycentric algebra is weakly locally convex: there is a counterexample, inspired by one due to Tychonoff in the realm of locally convex real vector spaces [2, Example 6.44]. A more complex counterexample shows that not every semitopological cone is weakly locally convex [2, Example 6.45].

### References

[1] Klaus Keimel. Topological cones: Functional analysis in a $T_0$-setting. *Semigroup Forum*, 77(1):109–142, 2008.

[2] Jean Goubault-Larrecq. Semitopological barycentric algebras. arXiv report 2512.12865, version 5 (first version: December 2025), June 2026. Submitted to a journal.
