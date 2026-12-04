# Ten open problems about semitopological cones and semitopological barycentric algebras

**Jean Goubault-Larrecq**  
Université Paris-Saclay, CNRS, ENS Paris-Saclay,  
Laboratoire Méthodes Formelles, 91190 Gif-sur-Yvette, France  
`jgl@lmf.cnrs.fr`

A *cone* $\mathfrak{C}$ is like a real vector space, except that only scalar multiplication by *non-negative* real numbers is allowed, and the axioms that require subtraction or multiplication by negative numbers are removed. A cone is *semitopological* if and only if addition $+ : \mathfrak{C} \times \mathfrak{C} \to \mathfrak{C}$ and scalar multiplication $\cdot : \mathbb{R}_+ \times \mathfrak{C} \to \mathfrak{C}$ are separately continuous, where $\mathbb{R}_+$ is given the Scott topology of its usual ordering. Then scalar multiplication is jointly continuous. $\mathfrak{C}$ is *topological* if and only if $+$ is jointly continuous as well. These were studied by Klaus Keimel [1].

A *barycentric algebra* is an abstraction of the notion of convex set. This is a set $\mathfrak{B}$ with a ternary operation $(x, a, y) \in \mathfrak{B} \times [0, 1] \times \mathfrak{B} \mapsto x +_a y \in \mathfrak{B}$ satisfying the laws one would expect from the map $(x, a, y) \mapsto a \cdot x + (1 - a) \cdot y$ on a cone $\mathfrak{C}$ or a real vector space. $\mathfrak{B}$ is *semitopological* if the map $(x, a, y) \mapsto x +_a y$ is separately continuous, where $[0, 1]$ is given its usual metric topology; it is *quasitopological* if and only the map $(x, a) \mapsto x +_a y$ is jointly continuous for every fixed $y \in \mathfrak{B}$; it is *topological* if and only if $(x, a, y) \mapsto x +_a y$ is jointly continuous. See [2] for their theory. The same paper lists a few open problems, which we will summarize, and expand upon slightly, here.

One example of a topological cone is the space $\mathfrak{M}X$ of all Borel measures on a topological space $X$, or the space $\mathbf{V}X$ of continuous valuations, with the weak topology, and the obvious algebraic operations. This does not embed into any real vector space, because any cone that embeds in a vector space is cancellative ($x + z = y + z$ implies $x = y$), and the fact that measures and valuations can assume the value $\infty$ contradicts cancellativity. The subspaces $\mathfrak{M}_1X$ of probability measures on $X$, or $\mathbf{V}_1X$ of probability valuations on $X$, are topological barycentric algebras. The spaces $\mathfrak{M}_{\leq 1}X$ of subprobability measures and $\mathbf{V}_{\leq 1}X$ of subprobability valuations are *pointed* topological algebras. A pointed (semi-, quasi-)topological barycentric algebra is one with a distinguished element $\perp$ (*the point*) that is least in the specialization preordering: in the cases of $\mathfrak{M}_{\leq 1}X$ and $\mathbf{V}_{\leq 1}X$, this is the zero measure and the zero valuation.

Every topological cone is semitopological. For a barycentric algebra, we have the implications topological $\Rightarrow$ quasitopological $\Rightarrow$ semitopological. Every semitopological cone, seen as a semitopological barycentric algebra, is quasitopological, but we may wonder whether this generalizes to barycentric algebras.

For a semitopological barycentric algebra $\mathfrak{B}$, is it true that if $\mathfrak{B}$ is locally convex (resp. weakly locally convex), then $\operatorname{cone}(\mathfrak{B})$ is, or $\operatorname{cone}_{\leq 1}(\mathfrak{B})$ is, or $\operatorname{tscope}_\alpha(\mathfrak{B})$ is, assuming $\mathfrak{B}$ pointed in the last case? What about the converse statements?

Let us say that a semitopological barycentric algebra is *lc-embeddable* if and only if it embeds through an affine topological embedding into a locally convex semitopological cone. Every locally affine $T_0$ semitopological barycentric algebra is lc-embeddable [2, Remark 10.16].

**Problem 6.8.** Can we characterize the lc-embeddable semitopological barycentric algebras? Are those the semitopological barycentric algebras $\mathfrak{B}$ such that $\operatorname{cone}(\mathfrak{B})$ is locally convex? (I doubt it). Same questions for pointed barycentric algebras, with $\operatorname{tscope}_\alpha$ instead of $\operatorname{cone}$.

We do not know of any space $X$ for which $\mathcal{L}X$ would not be locally convex. One can show that $\mathcal{L}\mathbb{Q}$ is not locally linear [2, Example 6.40], and that $\mathcal{L}X$ is locally linear, hence locally convex, for every space $X$ whose sobrification is $\odot$-consonant, see [3, Example 3.14].

### References

[1] Klaus Keimel. Topological cones: Functional analysis in a $T_0$-setting. *Semigroup Forum*, 77(1):109–142, 2008.

[2] Jean Goubault-Larrecq. Semitopological barycentric algebras. arXiv report 2512.12865, version 5 (first version: December 2025), June 2026. Submitted to a journal.

[3] Jean Goubault-Larrecq and Xiaodong Jia. Algebras of the extended probabilistic powerdomain monad. *Electronic Notes in Theoretical Computer Science*, 345:37–61, 2019. Proc. 8th International Symposium on Domain Theory (ISDT’19).
