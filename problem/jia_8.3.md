# The Fubini–Tonelli equations for continuous valuations on DCPO

**Xiaodong Jia**  
School of Mathematics, Hunan University,  
Changsha, Hunan 410082, China  
`jiaxiaodong@hnu.edu.cn`

Let $\overline{\mathbb{R}}_+ = [0, \infty]$ be the non-negative extended reals, with the arithmetic extended by $r \cdot \infty = 0$ if $r = 0$, and $r \cdot \infty = \infty$ otherwise; for addition, $r + \infty = \infty + r = \infty$ always holds. Let $X$ be a topological space and $\mathcal{O}X$ denote the set of all open sets of $X$. A (extended) continuous valuation $\mu$ on $X$ is a function $\mu : \mathcal{O}X \to \overline{\mathbb{R}}_+$ that is
1. strict – $\mu(\emptyset) = 0$,
2. monotone – $\mu(U) \leq \mu(V)$ if $U \subset V$,
3. modular – $\mu(U) + \mu(V) = \mu(U \cup V) + \mu(U \cap V)$,
4. Scott-continuous – $\mu(\bigcup_{i \in I} U_i) = \sup_{i \in I} \mu(U_i)$ for any directed family of open sets $U_i$, $i \in I$.

A continuous valuation $\mu$ on $X$ is called bounded if $\mu(X) < \infty$. The set of all continuous valuations defined on $X$ is denoted by $\mathcal{V}X$. Let $f : X \to \overline{\mathbb{R}}_+$ be a lower semi-continuous map, that is, $f^{-1}(t, \infty]$ is open for each $t \in \mathbb{R}$. Such an $f$ is just a continuous map when $\overline{\mathbb{R}}_+$ is equipped with the Scott topology, the topology consisting of all upper sets that are also inaccessible by suprema of directed subsets. For a given continuous valuation $\mu$ on $X$, one could define an integral of $f$ against $\mu$ à la Choquet integral:
$$\int_X f(x) \, d\mu = \int_0^\infty \mu(f^{-1}(t, \infty]) \, dt.$$
As the function $t \mapsto \mu(f^{-1}(t, \infty])$ is decreasing, the Riemann integral on the right side of the equation makes sense. Now suppose we have two topological spaces $X$ and $Y$, and $\mu, \nu$ be two continuous valuations defined on them, respectively. For a lower semi-continuous map $f : X \times Y \to \overline{\mathbb{R}}_+$, it was proved in [1, Theorem 3.17] (the bounded case) and in [2, Proposition 4.1] that the following nested integrals agree.

**Theorem 8.1** (Fubini-Tonelli for continuous valuations on **Top**). *Let $X$ and $Y$ be two topological spaces, and $\mu \in \mathcal{V}X, \nu \in \mathcal{V}Y$. There is a unique product valuation $\mu \times \nu$ on $X \times Y$ such that for every $U \in \mathcal{O}X$ and for every $V \in \mathcal{O}Y$, $(\mu \times \nu)(U \times V) = \mu(U) \cdot \nu(V)$. For every lower semi-continuous function $f : X \times Y \to \overline{\mathbb{R}}_+$,*
$$\begin{aligned}
\int_{(x, y) \in X \times Y} f(x, y) \, d(\mu \times \nu) &= \int_{x \in X} \left( \int_{y \in Y} f(x, y) \, d\nu \right) d\mu \\
&= \int_{y \in Y} \left( \int_{x \in X} f(x, y) \, d\mu \right) d\nu.
\end{aligned}$$

Let $P$ be a directed complete poset (dcpo), that is, every directed subset of $P$ has a supremum. Every dcpo $P$ can be seen as a topological space $P_\sigma$ with its Scott topology $\sigma P$. Let us denote by $\mathcal{V}P$ the set of all continuous valuations defined on $P_\sigma$. As we have the Fubini-Tonelli equations for continuous valuations on topological spaces, one would expect that we would obtain a Fubini-Tonelli theorem for Scott-continuous maps and continuous valuations on dcpos, as an special case of Theorem 8.1. But this is not the case.

(The Fubini-Tonelli problems on dcpos). *Let $P$ and $Q$ be two dcpos, and $\mu \in \mathcal{V}P, \nu \in \mathcal{V}Q$. For a Scott-continuous function $f : P \times Q \to \overline{\mathbb{R}}_+$, do we have that*
$$\int_{x \in P} \left( \int_{y \in Q} f(x, y) \, d\nu \right) d\mu = \int_{y \in Q} \left( \int_{x \in P} f(x, y) \, d\mu \right) d\nu \ ? \tag{1}$$

The reason that we do not know an answer to Question 8.2 is subtle: products of dcpos do not usually coincide with products of their topological counterparts. Explicitly, the topology on $(P \times Q)_\sigma$ (where $\times$ is dcpo product) is finer, and in general strictly finer, than the product topology on $P_\sigma \times Q_\sigma$. (See [3, Exercise II-4.26] for an example where it is strictly finer.) As a consequence, there are more, and generally, strictly more Scott-continuous maps from $P \times Q$ to $\overline{\mathbb{R}}_+$ than continuous maps from the topological product $P_\sigma \times Q_\sigma$ to $\overline{\mathbb{R}}_+$. The Fubini-Tonelli formula holds for functions of the second, smaller class, but it is unknown whether it holds for the first kind of functions.

This observation indicates that we *do* have that Equation 1 holds if the Scott and product topologies coincide on $P \times Q$, as Theorem 8.1 applies. Below we list several sufficient conditions ensuring coincidence.
1. If either $P$ or $Q$ is *core-compact*, i.e., either $\sigma P$ or $\sigma Q$ is a continuous lattice in the inclusion order, then $(P \times Q)_\sigma = P_\sigma \times Q_\sigma$, see [3, Theorem II-4.13], and Equation 1 holds.
2. If both $P_\sigma$ and $Q_\sigma$ are first countable, then $(P \times Q)_\sigma = P_\sigma \times Q_\sigma$. This is a result discovered by Matthew de Brecht, and for an argument see Jean Goubault-Larrecq’s blog post [4]. Hence Equation 1 holds.
3. If both $P$ and $Q$ only have countably many non-trivial ideals, then $(P \times Q)_\sigma = P_\sigma \times Q_\sigma$ [5, Lemma 4.1], and Equation 1 holds.
4. If both $P$ and $Q$ are $lc_\omega$ dcpos, then $(P \times Q)_\sigma = P_\sigma \times Q_\sigma$ [6, Theorem 4.10], and Equation 1 holds.

The aforementioned are situations where we put restrictions on $P$ and $Q$, hence on Scott-continuous maps from $P \times Q$ to $\overline{\mathbb{R}}_+$. The Equation 1 also holds when we put certain restrictions on continuous valuations.

* A continuous valuation $\mu$ on a topological space $X$ is called *point-continuous* if for every open set $U$ with $\mu(U) > r$, there exist a finite subset $F$ of $U$ such that for any open subset $V$ containing $F$, $\mu(V) > r$.
* Let $X$ be a space and $\mu \in \mathcal{V}X$. For a continuous map $f : X \to P_\sigma$, the push-forward valuation $f[\mu]$ of $\mu$ along $f$, defined on $P$, is such that $f[\mu](U) = \mu(f^{-1}(U))$.

We have the following positive results.
5. If either $\mu$ or $\nu$ in Question 8.2 is point-continuous, Equation 1 holds. See [7, Theorem 21].
6. If $\mu$ (or $\nu$) in Question 8.2 is of the form $f[\mu']$, for some $\mu'$, defined on a *core-compact* space $X$, and some continuous $f : X \to P$ (or to $Q$), then Equation 1 holds. See [8, Theorem].

A related question is whether Item 5 can be subsumed by Item 6.

**Question 8.3.** *Let $\mu$ be a point-continuous valuation on a dcpo $P$. Is $\mu$ of the form $f[\mu']$, for some $\mu'$ defined on a core-compact space $X$ and some continuous $f : X \to P$?*

### References

[1] Claire Jones. *Probabilistic Non-Determinism*. PhD thesis, University of Edinburgh, Edinburgh, 1990. Also published as Technical Report No. CST-63-90.

[2] Jean Goubault-Larrecq, Xiaodong Jia, and Clément Théron. A domain-theoretic approach to statistical programming languages. *J. ACM*, 70(5), October 2023.

[3] Gerhard Gierz, Karl H. Hofmann, Klaus Keimel, Jimmie D. Lawson, Michael Mislove, and Dana S. Scott. *Continuous Lattices and Domains*, volume 93 of *Encyclopedia of Mathematics and its Applications*. Cambridge University Press, Cambridge, 2003.

[4] Jean Goubault-Larrecq. On countability: the compact completed sequence, a note by Matthew de Brecht. Available at `https://topology.lmf.cnrs.fr/on-countability-the-compact-completed-sequence/`.

[5] Hualin Miao, Xiaoyong Xi, Qingguo Li, and Dongsheng Zhao. Not every countable complete distributive lattice is sober. *Mathematical Structures in Computer Science*, 33(9):809–831, 2023.

[6] Jimmie Lawson and Xiaoquan Xu. Spaces determined by countably many locally compact subspaces. *Topology and its Applications*, 354:108973, 2024.

[7] Xiaodong Jia, Bert Lindenhovius, Michael Mislove, and Vladimir Zamdzhiev. Commutative monads for probabilistic programming languages. In *Proc. 36th Annual ACM/IEEE Symposium on Logic in Computer Science (LICS’21)*, pages 1–14, Rome, Italy, 2021. IEEE Press. Article 19.

[8] Xiaodong Jia, Michael Mislove, and Vladimir Zamdzhiev. The central valuations monad. In *9th Conference on Algebra and Coalgebra in Computer Science (CALCO 2021)*, volume 211 of *Leibniz International Proceedings in Informatics (LIPIcs)*, pages 18:1–18:5. Schloss Dagstuhl – Leibniz-Zentrum für Informatik, 2021.
