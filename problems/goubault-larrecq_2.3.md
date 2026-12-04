# A few open problems in the theory of continuous valuations

**Jean Goubault-Larrecq**  
Université Paris-Saclay, CNRS, ENS Paris-Saclay,  
Laboratoire Méthodes Formelles, 91190 Gif-sur-Yvette, France  
`jgl@lmf.cnrs.fr`

Let $\overline{\mathbb{R}}_+$ be $\mathbb{R}_+ \cup \{\infty\}$, with $\infty$ largest. A *continuous valuation* on a topological space $X$ is a function $\nu$ from the lattice $\mathcal{O}X$ of open subsets of $X$ to $\overline{\mathbb{R}}_+$ that is *strict* ($\nu(\emptyset) = 0$), *Scott-continuous* ($\nu$ is monotonic and for every directed family $(U_i)_{i \in I}$ of open subsets of $X$, $\nu(\bigcup_{i \in I} U_i) = \sup_{i \in I} \nu(U_i)$) and *modular* (for all $U, V \in \mathcal{O}X$, $\nu(U) + \nu(V) = \nu(U \cup V) + \nu(U \cap V)$).

Continuous valuations are close cousins of measures, which were made popular in the semantics of programming languages by Claire Jones [1, 2]. Let $\mathbf{V}X$ denote the set of all continuous valuations on $X$, with the *stochastic ordering*: $\mu \leq \nu$ if and only if $\mu(U) \leq \nu(U)$ for every $U \in \mathcal{O}X$. With this ordering, $\mathbf{V}X$ is a directed-complete partial order (*a dcpo*), meaning that all directed families have a supremum. Equating every dcpo $X$ with the topological space obtained by equipping it with its Scott topology, this turns $\mathbf{V}$ into an endofunctor on the Cartesian-closed category $\mathbf{Dcpo}$ of all dcpos and Scott-continuous maps between them, whose action on morphisms is given by $\mathbf{V}f(\nu)(V) \stackrel{\text{def}}{=} \nu(f^{-1}(V))$ for every Scott-continuous map $f : X \to Y$ and every $V \in \mathcal{O}Y$. There are analogous endofunctors $\mathbf{V}_1$ of *probability* valuations ($\nu(X) = 1$) and of *subprobability* valuations ($\nu(X) \leq 1$).

It is often desirable to work in full Cartesian-closed subcategories of $\mathbf{Dcpo}$ with nicer properties, ideally of continuous dcpos. A standard use case is giving semantics of higher-order probabilistic programming languages, where the Cartesian-closed structure serves to interpret the higher-order part and $\mathbf{V}_{\leq 1}$ interprets domains of (sub)probabilistic choice.

Many candidate categories are excluded: $\mathbf{V}$ does not define an endofunctor on the full subcategories of continuous lattices, of bc-domains for example, while the category of continuous dcpos is not Cartesian-closed. The status of two candidates remains open: the category $\mathbf{FS}$ of *FS-domains* [3], and the category $\mathbf{RB}$ of *RB-domains*, a.k.a. *retracts of bifinite domains* [4]. $\mathbf{RB}$ is a full subcategory of $\mathbf{FS}$, but it is not known whether $\mathbf{RB} = \mathbf{FS}$ or not; this is mentioned in another paper in this volume.

The following questions, already asked by Achim Jung and Regina Tix [5] are therefore natural.

More generally:

**Problem 2.3.** Is there a full Cartesian-closed category of $\mathbf{Dcpo}$, consisting of continuous dcpos, and closed under the action of the $\mathbf{V}$ (resp. $\mathbf{V}_{\leq 1}$, $\mathbf{V}_1$) functor?

The paper [5] is still close to the start of the art today. Among the properties preserved or enforced by the $\mathbf{V}$, $\mathbf{V}_{\leq 1}$, and $\mathbf{V}_1$ endofunctors we find the following.

* For every tree $X$, $\mathbf{V}X$, $\mathbf{V}_{\leq 1}X$ and $\mathbf{V}_1X$ are bc-domains, and $\mathbf{V}X$ is a continuous lattice; and every continuous lattice is a bc-domain, every bc-domain is an RB-domain, and every RB-domain is an FS-domain. By a *tree*, we mean a set $X$ with an element $*$ called the *root*, and a *predecessor* map $p : X \setminus \{*\} \to X$ such that for every $x \in X$, there is a natural number $n$ such that $p^n(x) = *$. $X$ is made a poset by taking $\leq$ to be the smallest ordering that makes $*$ least and $p(x) \leq x$ for every $x \in X \setminus \{*\}$. Special cases of this result are Theorem 13 of [5], which states that $\mathbf{V}_{\leq 1}X$ is an RB-domain for every finite tree $X$, and Lemma 6.8 of [6], which states that $\mathbf{V}_1X$ is a countably-based bc-domain for every finite tree $X$. The generalizations we have stated, on general, not finite, trees, are proved by similar arguments. An easy extension is that for every forest $X$, $\mathbf{V}_{\leq 1}X$ is a bc-domain and $\mathbf{V}X$ is a continuous lattice, where a forest is a disjoint union of trees.
* For every tree $X$, $\mathbf{V}_{\leq 1}(X^{op})$ is an FS-domain. In other words, applying $\mathbf{V}_{\leq 1}$ to a *reversed* tree produces an FS-domain. This was proved for finite (reversed) trees in [5, Theorem 17], but one can as easily prove it for general (reversed) trees. Jung conjectures that $\mathbf{V}_{\leq 1}Y$ is not an RB-domain already when $Y$ is the three element poset $\{a, b, \bullet\}$ with $a$ and $b$ incomparable and below $\top$ (note that $Y = X^{op}$, where $X$ is a very simple, finite tree.) This would give a negative answer to Problem 2.2, but showing it seems difficult.
* For every finite poset $X$ of height at most $2$, $\mathbf{V}_{\leq 1}X$ is an FS-domain. This was stated without proof in the concluding lines of [5], and the proof was made public in [7]. A poset is of *height* $2$ if it can be written as $\{a_1, \cdots, a_m, b_1, \cdots, b_n\}$ so that the only ordering relations that hold (apart from reflexivity) are of the form $a_i \leq b_j$ for selected pairs of indices $i, j$.
* For every totally ordered poset $X$, $\mathbf{V}X$ and $\mathbf{V}_{\leq 1}X$ are continuous lattices, and $\mathbf{V}_1X$, too, if $X$ has a least element, by a result of Mike Mislove [8]. In that case, $X$ is necessarily a continuous poset, with the property that $x < y$ implies $x \ll y$ for all $x, y \in X$, see [9] for this and a simple proof of Mislove’s observation.
* For every continuous dcpo $X$, $\mathbf{V}X$ and $\mathbf{V}_{\leq 1}X$ are continuous dcpos, and so is $\mathbf{V}_1X$ if $X$ has a least element [2, 10].
* For every Lawson-compact, continuous dcpo $X$ with a least element, $\mathbf{V}_{\leq 1}X$ is also a Lawson-compact, continuous dcpo $X$ with a least element, as shown by Jung and Tix [5, Theorem 19]. This result is somehow subsumed by the results of [11], where $\mathbf{V}_1X$ and $\mathbf{V}_{\leq 1}X$ are equipped with the weak topology instead of the Scott topology. Those two topologies coincide when $X$ is a continuous dcpo [12, Satz 8.6] or even a quasi-continuous dcpo [13, Corollary 6.2], but we prefer not to talk about the weak topology in this note.

  Every FS-domain is a Lawson-compact, continuous dcpo; in particular, one cannot hope of disproving Problem 2.1 (resp., Problem 2.2) by finding an FS-domain $X$ (resp., an RB-domain or even a finite poset) such that $\mathbf{V}_{\leq 1}X$ would not be Lawson-compact: they simply don’t exist.
* For every quasi-continuous dcpo $X$, $\mathbf{V}X$ and $\mathbf{V}_{\leq 1}X$ are quasi-continuous dcpos, and so is $\mathbf{V}_1X$ if $X$ has a least element. In short, a quasi-continuous dcpo is a dcpo that is locally finitary compact and sober in its Scott topology. More generally, the same results hold if we only assume that $X$ is a locally finitary compact topological space, with a least element in the case of $\mathbf{V}_1X$, see [13].
* For every quasi-continuous coherent dcpo $X$, $\mathbf{V}X$ and $\mathbf{V}_{\leq 1}X$ are quasi-continuous coherent dcpos, and so is $\mathbf{V}_1X$ if $X$ has a least element. More generally, the same results hold if we only assume that $X$ is a locally finitary compact, coherent topological space, with a least element in the case of $\mathbf{V}_1X$, see [14]. The quasi-continuous coherent dcpos are the QRB-domains of [6] and also the QFS-domains [15], as shown in [16, 17], and the result of [14] is therefore an extension of [6, Theorem 6.10], which states that for every QRB-domain $X$ with a countable basis (an $\omega$*QRB-domain*), $\mathbf{V}_1X$ is an $\omega$QRB-domain.

### References

[1] Claire Jones and Gordon Plotkin. A probabilistic powerdomain of evaluations. In *Proceedings of the 4th Annual Symposium on Logic in Computer Science*, pages 186–195. IEEE Computer Society Press, 1989.

[2] Claire Jones. *Probabilistic Non-Determinism*. PhD thesis, University of Edinburgh, 1990. Technical Report ECS-LFCS-90-105.

[3] Achim Jung. The classification of continuous domains. In *Proceedings of the Fifth Annual IEEE Symposium on Logic in Computer Science*, pages 35–40. IEEE Computer Society Press, 1990.

[4] Samson Abramsky and Achim Jung. Domain theory. In S. Abramsky, D. M. Gabbay, and T. S. E. Maibaum, editors, *Handbook of Logic in Computer Science*, volume 3, pages 1–168. Oxford University Press, 1994.

[5] Achim Jung and Regina Tix. The troublesome probabilistic powerdomain. In A. Edalat, A. Jung, K. Keimel, and M. Kwiatkowska, editors, *Proc. 3rd Workshop on Computation and Approximation*, volume 13 of *Electronic Lecture Notes in Computer Science*, Amsterdam, The Netherlands, The Netherlands, 1998. Elsevier Science Publishers B. V. 23pp.

[6] Jean Goubault-Larrecq. QRB-domains and the probabilistic powerdomain. *Logical Methods in Computer Science*, 8(1:14), 2012.

[7] Achim Jung. Revisiting the troublesome probabilistic powerdomain. Talk given at Hunan University, March 3rd 2023.

[8] Michael W. Mislove. Domains and stochastic processes. *Theoretical Computer Science*, 807:284–297, 2020.

[9] Jean Goubault-Larrecq. Chains and nested spaces. `https://topology.lmf.cnrs.fr/chains-and-nested-spaces/`, August 2020.

[10] Abbas Edalat. Domain theory and integration. *Theoretical Computer Science*, 151:163–193, 1995.

[11] Achim Jung. Stably compact spaces and the probabilistic powerspace construction. In J. Desharnais and P. Panangaden, editors, *Domain-theoretic Methods in Probabilistic Processes*, volume 87 of *Electronic Lecture Notes in Computer Science*, pages 5–20, Amsterdam, The Netherlands, The Netherlands, 2004. Elsevier Science Publishers B. V. 15pp.

[12] Olaf Kirch. Bereiche und Bewertungen. Diplomarbeit, Technische Hochschule Darmstadt, 1993.

[13] Jean Goubault-Larrecq. Probabilistic powerdomains and quasi-continuous domains. *Topology Proceedings*, 60:1–16, 2022.

[14] Zhenchao Lyu and Hui Kou. The probabilistic powerdomain from a topological viewpoint. *Topology and its Applications*, 237:26–36, 2018.

[15] Gaolin Li and Luoshan Xu. QFS-domains and their Lawson compactness. *Order*, 30:233–248, 2013.

[16] Jean Goubault-Larrecq and Achim Jung. QRB, QFS, and the probabilistic powerdomain. In Bart Jacobs, Bart Silva, and Sam Staton, editors, *Proceedings of the 30th Annual Conference on Mathematical Foundations of Programming Semantics (MFPS XXX)*, pages 170–185, Amsterdam, The Netherlands, The Netherlands, June 2014. Elsevier Science Publishers B. V. Published in Electronic Notes in Theoretical Computer Science.

[17] Jimmie Lawson and Xiaoyong Xi. The equivalence of QRB, QFS, and compactness for quasicontinuous domains. *Order*, 32(2):227–238, July 2015.
