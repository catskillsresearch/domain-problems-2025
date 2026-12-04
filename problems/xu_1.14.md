# Two problems related to quasicontinuous domains

**Xiaoquan Xu**  
School of Mathematics and Statistics, Minnan Normal University,  
Zhangzhou, Fujian, China  
`xiqxu2002@163.com`

## 1 Two problems related to quasicontinuous domains

For a dcpo $P$ and $A, B \subseteq P$, we say $A$ is *way below* $B$, written $A \ll B$, if for each $D \in \mathcal{D}(P)$, $\vee D \in {\uparrow} B$ implies $D \cap {\uparrow} A \neq \emptyset$. For $B = \{x\}$, a singleton, $A \ll B$ is written $A \ll x$ for short. For $x \in P$, let $\Downarrow x = \{u \in P : u \ll x\}$ and $w(x) = \{F \in P^{(<\omega)} : F \ll x\}$. Let $K(P) = \{k \in P : k \ll k\}$. Points in $K(P)$ are called *compact elements* of $P$.

**Definition 1.1.** Let $P$ be a dcpo.
1. $P$ is called a *continuous domain*, if for each $x \in P$, $\Downarrow x$ is directed and $x = \vee \Downarrow x$.
2. $P$ is called an *algebraic domain*, if for each $x \in P$, $K(P) \cap {\downarrow} x$ is directed and $x = \vee(K(P) \cap {\downarrow} x)$.
3. $P$ is called a *quasicontinuous domain*, if for each $x \in P$, $\{{\uparrow} F : F \in w(x)\}$ is filtered and ${\uparrow} x = \cap \{{\uparrow} F : F \in w(x)\}$.
4. $P$ is called a *quasialgebraic domain*, if for each $x \in P$, $\{{\uparrow} F \in \mathbf{Fin} P : x \in {\uparrow} F, F \ll F\}$ is filtered and ${\uparrow} x = \cap \{{\uparrow} F \in \mathbf{Fin} P : x \in {\uparrow} F, F \ll F\}$.

**Proposition 1.2.** *([2, Proposition II-2.11 and Theorem II-2.14]) For a dcpo $P$, the following two conditions are equivalent:*
1. *$P$ is quasicontinuous.*
2. *For any $x \in P$ and any $U \in \sigma(P)$ with $x \in U$, there is $F \in P^{(<\omega)}$ such that $x \in \operatorname{int}_{\sigma(P)} {\uparrow} F \subseteq {\uparrow} F \subseteq U$.*

**Proposition 1.3.** *([2, Exercise II-3.24]) For a dcpo $P$, the following conditions are equivalent:*
1. *$P$ is quasialgebraic.*
2. *For any $x \in P$ and any $U \in \sigma(P)$ with $x \in U$, there is $F \in P^{(<\omega)}$ such that $x \in \operatorname{int}_{\sigma(P)} {\uparrow} F = {\uparrow} F \subseteq U$.*

**Definition 1.4.** ([2, Definition III-2.1], [8, Definition 2.2]) A dcpo $P$ is said to be a *meet-continuous domain* if for any $x \in P$ and any $D \in \mathcal{D}(P)$, $x \leq \vee D$ implies $x \in \operatorname{int}_{\sigma(P)}({\downarrow} x \cap {\downarrow} D)$. *(Note: printed as $\operatorname{int}_{\sigma(P)}({\downarrow} \cap {\downarrow} D)$ in source).*

**Proposition 1.5.** *([8, Theorem 2.5]) For a dcpo, the following two conditions are equivalent:*
1. *$P$ is continuous.*
2. *$P$ is quasicontinuous and meet-continuous.*

For algebraic domains, we have the following similar result.

**Proposition 1.6.** *For a dcpo, the following two conditions are equivalent:*
1. *$P$ is algebraic.*
2. *$P$ is quasialgebraic and meet-continuous.*

Rudin’s Lemma, given by Mary Rudin in [10], is a useful tool in non-Hausdorff topology and plays a crucial role in domain theory (see [2, 3, 4, 13]). Here will use the following Jung’s version of Rudin’s Lemma (see [7, Theorem 4.11], [2, Lemma III-3.3], or [5, Corollary 3.5]).

**Lemma 1.7.** *(Rudin’s Lemma) Let $P$ be a poset and $\{F_i : i \in I\} \subseteq P^{(<\omega)}$. If $\{{\uparrow} F_i : i \in I\}$ is a filtered family, then there is a directed subset $D$ of $\bigcup_{i \in I} F_i$ that meets all $F_i$.*

As a corollary of Lemma 1.7, we have the following useful result (cf. [5, Corollary 3.9]).

**Corollary 1.8.** *Let $P$ be a dcpo, $U$ a Scott-open set of $P$ and $\{{\uparrow} F_i : i \in I\} \subseteq \mathbf{Fin} P$ be a filtered family with $\bigcap_{i \in I} {\uparrow} F_i \subseteq U$. Then ${\uparrow} F_i \subseteq U$ for some $i \in I$.*

**Theorem 1.9.** *Let $P$ be a quasicontinuous domain that fails to be quasialgebraic. Then there is a surjective monotone Lawson continuous function $f : P \to [0, 1]$.*

**Proof.** First, we define a binary relation $\sqsubseteq$ on $\mathbf{Fin} P$ by ${\uparrow} F \sqsubseteq {\uparrow} G$ if and only if ${\uparrow} F \subseteq \operatorname{int}_{\sigma(P)} {\uparrow} G$. As $P$ is quasicontinous, by Proposition 1.2 the relation $\sqsubseteq$ on $\mathbf{Fin} P$ is idempotent, that is, $\sqsubseteq$ is transitive and satisfies the following interpolation property:

(INT) For all ${\uparrow} F, {\uparrow} G \in \mathbf{Fin} F$ with ${\uparrow} F \sqsubseteq {\uparrow} G$, there exists ${\uparrow} H \in \mathbf{Fin} P$ such that ${\uparrow} F \sqsubseteq {\uparrow} H \sqsubseteq {\uparrow} G$.

Second, for any $W \in \sigma(P)$, let $\mathcal{F}_W = \{{\uparrow} F \in \mathbf{Fin} P : {\uparrow} F \in \sigma(P), {\uparrow} F \subseteq W\} = \{{\uparrow} F \in \mathbf{Fin} P : \operatorname{int}_{\sigma(P)} {\uparrow} F = {\uparrow} F \subseteq W\}$. As $P$ is not quasialgebraic, by Proposition 1.3 there is $U \in \sigma(P) \setminus \{\emptyset\}$ such that $U \neq \bigcup \mathcal{F}_U$. Choose $x \in U \setminus \bigcup \mathcal{F}_U$. Then by Proposition 1.2 there is ${\uparrow} F \in \mathbf{Fin} P$ with $x \in \operatorname{int}_{\sigma(P)} {\uparrow} F \subseteq {\uparrow} F \subseteq U$. Then ${\uparrow} x \notin \mathcal{F}_U$, ${\uparrow} F \notin \mathcal{F}_U$ (i.e., $\operatorname{int}_{\sigma(P)} {\uparrow} x \neq {\uparrow} x$ and $\operatorname{int}_{\sigma(P)} {\uparrow} F \neq {\uparrow} F$), and ${\uparrow} x \sqsubseteq {\uparrow} F$. Let $B = \{\frac{m}{2^n} : m, n \in \mathbb{N}, m \leq 2^n\}$ be the set of dyadic rational numbers in $[0, 1]$. Then by the interpolation property of $\sqsubseteq$ and induction, we can get a family $\{{\uparrow} F(b) : b \in B\} \subseteq \mathbf{Fin} P$ such that
* (i) ${\uparrow} F(0) = {\uparrow} F$, ${\uparrow} F(1) = {\uparrow} x$, and
* (ii) ${\uparrow} F(b_2) \sqsubseteq {\uparrow} F(b_1)$ whenever $b_1 < b_2$.

For any $b \in B$, we have ${\uparrow} F(1) \sqsubseteq {\uparrow} F(b) \sqsubseteq {\uparrow} F(0)$. So $x \in \operatorname{int}_{\sigma(P)} {\uparrow} F(b) \subseteq {\uparrow} F(b) \subseteq \operatorname{int}_{\sigma(P)} {\uparrow} F \subseteq {\uparrow} F \subseteq U$. As $x \in U \setminus \bigcup \mathcal{F}_U$, we get the following two conclusions:
* (iii) $\operatorname{int}_{\sigma(P)} {\uparrow} F(b) \subsetneq {\uparrow} F(b)$ for any $b \in B$, and
* (iv) ${\uparrow} F(b_2) \subsetneq \operatorname{int}_{\sigma(P)} {\uparrow} F(b_1) \subsetneq {\uparrow} F(b_1)$ whenever $b_1 < b_2$.

Define a function $f : P \to [0, 1]$ by
$$f(y) = \begin{cases} \sup\{b \in B : y \in {\uparrow} F(b)\}, & y \in {\uparrow} F, \\ 0, & \text{otherwise.} \end{cases}$$
*(Note: printed as $b \in {\uparrow} F(b)$ in source; standard Urysohn-type construction intends $y \in {\uparrow} F(b)$, though literal OCR is $b \in {\uparrow} F(b)$—kept literal below where repeated or noted: literally written in PDF as $\sup\{b \in B : b \in {\uparrow} F(b)\}$).*

Let us render the exact literal formulas from page 32 of the text:
$$f(y) = \begin{cases} \sup\{b \in B : b \in {\uparrow} F(b)\}, & y \in {\uparrow} F, \\ 0, & \text{otherwise.} \end{cases}$$
As $t = \vee({\downarrow} t \cap (B \setminus \{t\}))$ for all $t \in [0, 1]$, using (i) and (ii) we can easily verify that $f(y) = \sup\{b \in B : b \in \operatorname{int}_{\sigma(P)} {\uparrow} F(b)\}$ for any $y \in {\uparrow} F$. Clearly, $f$ is monotone, $f(x) = 1$ and $f(P \setminus {\uparrow} F) = \{0\}$ (note that $P \setminus {\uparrow} F \neq \emptyset$ by ${\uparrow} F \notin \sigma(P)$).

Now we prove that $f$ is Lawson continuous. For each $\alpha \in (0, 1]$ and each $\beta \in [0, 1)$, we have
$$\begin{aligned}
f^{-1}([0, \alpha)) &= \{y \in P : f(y) < \alpha\} \\
&= (P \setminus {\uparrow} F) \cup \{y \in {\uparrow} F : \sup\{b \in B : b \in {\uparrow} F(b)\} < \alpha\} \\
&= (P \setminus {\uparrow} F) \cup \left( {\uparrow} F \cap \bigcup_{b \in B, b < \alpha} (P \setminus {\uparrow} F(b)) \right) \\
&= (P \setminus {\uparrow} F) \cup \bigcup_{b \in B, b < \alpha} (P \setminus {\uparrow} F(b)) \in \omega(p), \text{ and}
\end{aligned}$$
$$\begin{aligned}
f^{-1}((\beta, 1]) &= \{y \in P : f(y) > \beta\} \\
&= \{y \in {\uparrow} F : \sup\{b \in B : b \in {\uparrow} F(b)\} < \alpha\} \\
&= \{y \in {\uparrow} F : \sup\{b \in B : b \in \operatorname{int}_{\sigma(P)} {\uparrow} F(b)\} > \beta\} \\
&= \bigcup_{b \in B, b > \beta} \operatorname{int}_{\sigma(P)} {\uparrow} F(b) \in \sigma(P).
\end{aligned}$$
Therefore, $f$ is Lawson continuous.

Finally, we show that $f$ is surjective. Let $t \in (0, 1)$. For any $b \in B$ with $b < t$. Choose $b' \in B$ with $b < b' < t$. Then for any $r \in B$ with $t < r$, we have $\operatorname{int}_{\sigma(P)} {\uparrow} F(r) \subsetneq {\uparrow} F(r) \subsetneq \operatorname{int}_{\sigma(P)} {\uparrow} F(b') \subsetneq {\uparrow} F(b') \subsetneq \operatorname{int}_{\sigma(P)} {\uparrow} F(b) \subsetneq {\uparrow} F(b)$, and hence $f^{-1}((t, 1]) = \bigcup_{r \in B, r > t} {\uparrow} F(b') \subseteq \operatorname{int}_{\sigma(P)} {\uparrow} F(b') \subsetneq {\uparrow} F(b)$. So $f^{-1}((t, 1]) \subseteq \bigcap_{b \in B, b < t} {\uparrow} F(b)$. By (iv) $\{{\uparrow} F(b) : b \in B, b < t\} \subseteq \mathbf{Fin} P$ is filtered. Then $\bigcap_{b \in B, b < t} {\uparrow} F(b) \neq f^{-1}((t, 1])$, for otherwise $\bigcap_{b \in B, b < t} {\uparrow} F(b) = f^{-1}((t, 1])$ would imply ${\uparrow} F(b) \subseteq f^{-1}((t, 1])$ for some $b \in B$ with $b < t$ by Corollary 1.8, whence ${\uparrow} F(b) = f^{-1}((t, 1]) \in \sigma(P)$, a contradiction. Choose $z \in \bigcap_{b \in B, b < t} {\uparrow} F(b) \setminus f^{-1}((t, 1])$. Then $f(z) = t$. This completes the proof that $f(P) = [0, 1]$. $\Box$

**Remark 1.10.** Let $X$ be a topological space and $\mathcal{O}(X)$ be the set of all open subsets of $X$. Define a relation $\sqsubseteq_t$ on $\mathcal{O}(X)$ by $V \sqsubseteq_t W$ if and only if $\overline{V} \subseteq W$, where $\overline{V}$ is the closure of $V$ in $X$. Obviously, $\sqsubseteq_t$ is transitive. If $X$ is a normal space, then $\sqsubseteq_t$ satisfies the interpolation property (INT). For a pair $A, B$ of disjoint closed subsets of a normal space $X$, by the normality of $X$, there is an open set $U$ such that $A \subseteq U \subseteq \overline{U} \subseteq X \setminus B$. The main technique used in the proof of Urysohn’s lemma is to construct a family $\{U(b) : b \in B\} \subseteq \mathcal{O}(X)$ (where $B = \{\frac{m}{2^n} : m, n \in \mathbb{N}, m \leq 2^n\}$) such that
1. $U(1) = U, U(0) = X \setminus B$, and
2. $U(b_2) \sqsubseteq_t U(b_1)$ whenever $b_1 < b_2$,

and define the function $f : X \to [0, 1]$ by
$$f(y) = \begin{cases} \sup\{b \in B : b \in U(b)\}, & y \in X \setminus B, \\ 0, & \text{otherwise.} \end{cases}$$

**Remark 1.11.** In [11], we first drew on the technique of proof of Urysohn’s lemma to present a direct approach to the construction of fundamental homomorphisms of $M$-continuous lattices into the unit interval $[0, 1]$ and show that $M$-continuous lattices admit enough such homomorphisms into $[0, 1]$ to separate points. Later, in [12] it was adopted to constructively prove that if $P$ is a quasicontinuous domain and all lower closed subsets in $(P, \lambda(P))$ are closed in $(P, \omega(P)))$, then $(P, \lambda(P))$ is strictly completely regular ordered space, which gave a partial answer to a problem posed by Jimmie Lawson in [9].

Since $|[0, 1]| = \mathfrak{c} > \omega$, from Theorem 1.9 we directly deduce the following.

**Corollary 1.12.** *Every countable quasicontinuous domain is quasialgebraic.*

By Proposition 1.5, Proposition 1.6 and Corollary 1.12, we get the following.

**Corollary 1.13.** *([6, Corollary 1]) Every countable continuous domain is algebraic.*

In [6], Jia et al. have proved that if $P$ is a continuous domain that fails to be algebraic, then there are two Scott continuous mappings $f : P \to [0, 1]$ and $g : [0, 1] \to p$ such that $f \circ g = id_{[0, 1]}$. Then $g([0, 1])$ is a sub dcpo of $P$ satisfying $g([0, 1]) \cong [0, 1]$. So there naturally arise the following two problems.

**Problem 1.14.** If $P$ is a quasicontinuous domain that fails to be quasialgebraic, does it admit the unit interval $[0, 1]$ as its Scott-continuous retract.

### References

[1] S. Abramsky, A. Jung, Domain theory, in: S. Abramsky, D. Gabbay, and T. Maibaum (eds.), Semantic Structures, volume 3 of Handbook of Logic in Computer Science, Clarendon Press, 1994, pp. 1-168.

[2] G. Gierz, K. Hofmann, K. Keimel, J. Lawson, M. Mislove, D. Scott, Continuous Lattices and Domains, Encycl. Math. Appl., vol. 93, Cambridge University Press, 2003.

[3] G. Gierz, J. Lawson, A. Stralka, Quasicontinuous posets, Houst. J. Math., 9 (1983), 191-208.

[4] J. Goubault-Larrecq, Non-Hausdorff Topology and Domain Theory, New Mathematical Monographs, vol. 22, Cambridge University Press, 2013.

[5] R. Heckmann, K. Keimel, Quasicontinuous domains and the Smyth powerdomain, Electron. Notes Theor. Comput. Sci., 298 (2013), 215-232.

[6] X. Jia, Q. Li, W. Luan, Separating continuous domains from algebraic domains, Bull. Lond. Math. Soc., 2025, doi:10.1112./blms.70227.

[7] A. Jung, Cartesian Closed Categories of Domains, CWI Tracts vol. 66, Centrum voor Wiskunde en Informatica, Amsterdam, 1989.

[8] H. Kou, Y. Liu, M. Luo, On meet-continuous dcpos, in: Domain Theory, Logic and Computation, volume 3 of Semantic Structures in Computation, Springer Netherlands, 2003, pp. 117-135.

[9] J. Lawson, Order and strongly sober compactifications, in: Topology and Category Theory in Computer Science, Oxford Press, 1991, pp. 179-205.

[10] M. Rudin, Directed sets which converge, in: General Topology and Modern Analysis, University of California, Riverside, 1980, pp. 305-307. Academic Press, 1981.

[11] X. Xu, Construction of homomorphisms of $M$-continuous lattices, Trans. of Amer. Math. Soc., 347(1995), 3167-3175.

[12] X. Xu, The Lawson topology on quasicontinuous domains, in: Domains and Processes, volume 1 of Semantic Structures in Computation, Kluwer Academic Publishers, 2001, pp. 33-40.

[13] X. Xu, Order and Topology, Science Press, Beijing, 2022.
