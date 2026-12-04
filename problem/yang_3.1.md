# A problem connecting infinite-dimensional topology and continuous lattice

**Zhong-Qiang Yang**  
Shantou University, Shantou, Guangdong, China  
`zqyang@stu.edu.cn`

## 1 A problem connecting infinite-dimensional topology and continuous lattice

**Problem 3.1.** Let $L$ be a continuous lattice (or a completely distributive lattice (CDL), or a domain,...), $\Lambda L$ is the topological space $L$ with the Lawson topology. To give (necessary and sufficient; necessary; sufficient) conditions using the order on $L$ such that $\Lambda L$ is homeomorphic to the Hilbert cube $Q = [0, 1]^{\mathbb{N}}$ ($\Lambda L \approx Q$).

We first give some examples as follows:
1. Trivially, $Q$ with the pointwise order is a CDL and $\Lambda Q \approx Q$.
2. Let $\triangle = \{(x_n) \in Q : x_1 \leq x_2 \leq \cdots \}$. As a sublattice of $Q$, $\triangle$ is also a CDL and $\Lambda \triangle \approx Q$.
3. Let $X$ be a regular $T_1$ topological space and, $\operatorname{Cld}(X)$ is the family of all non-empty closed sets in $X$ and $\operatorname{Cld}^*(X) = \operatorname{Cld}(X) \cup \{\emptyset\}$ with the inverse inclusion order. Then it is a complete lattice. Moreover, we have the following
   * (i). $\operatorname{Cld}^*(X)$ is a continuous lattice if and only if $X$ is locally compact;
   * (ii). The Curtis-Schori-West Hyperspace Theorem: $\Lambda \operatorname{Cld}(X) \approx Q$ if and only if $X$ a non-degenerate Peano continuum (connected, locally connected, compact metric space) [1];
   * (iii). $\Lambda \operatorname{Cld}^*(X) \approx Q$ if and only if $X$ is a locally compact, locally connected, separable metrizable space with no compact components [2];
4. Let $X$ be a completely regular $T_1$ space and let $\operatorname{USC}(X)$ be the set of all upper semicontinuous maps from $X$ to $[0, 1]$ with the inversely pointwise order. Then $\operatorname{USC}(X)$ is a complete lattice. Moreover, we have that:
   * (i). $\operatorname{USC}(X)$ is a continuous lattice if and only if $X$ is locally compact;
   * (ii). $\Lambda \operatorname{USC}(X) \approx Q$ if and only if $X$ an infinite separable locally compact metrizable space [4];
   * (iii). $\Lambda F(X) \approx Q$ if $X$ is a non-degenerate convex set in $\mathbb{R}^n$, where $F(X)$ is the set of all fuzzy numbers which supports are conclued in $X$ as a sublattice of $\operatorname{USC}(X)$ [6].

Notice that many examples in 3,4 above are not CDLs. For example, $\operatorname{Cld}^*([0, 1])$ is a distributive continuous lattice but not a CDL. More examples see [5].

To give an answer for Problem 1.1, we should note the following theorem:

**Theorem 3.2** ([3] The Toruńczyk Characterization Theorem for the Hilbert Cube). *A metrizable space $X$ is homeomorphic to the Hilbert cube $Q$ if and only if it is a compact absolute retract with the disjoint-cells property.*

Here, a metrizable space $X$ is called an *absolute retract* if for each metrizable space $Y$ including $X$ as a closed subspace, there exists a continuous map $r : Y \to X$ such that $r|_X = \operatorname{id}_X$. A compact metric space $(X, d)$ is said to have *disjoint cells property* if for each $n$ and for each $f : [0, 1]^n \times \{1, 2\} \to X$, and for each $\varepsilon > 0$, there exists a continuous map $g : [0, 1]^n \times \{1, 2\} \to X$ such that $d(f, g) < \varepsilon$ and $g([0, 1]^n \times \{1\}) \cap g([0, 1]^n \times \{2\}) = \emptyset$.

We hope to give an answer for Problem 1.1 such that the examples in 3,4 are its corollaries.

### References

[1] D.W. Curtis and R.M. Schori, *Hyperspaces of Peano continua are Hilbert cube*, Fund. Math., **101**(1978), 19–38.

[2] K. Sakai and Z. Yang, *Hyperspaces of non-compact metrizable spaces which are homeomorphic to the Hilbert cube*, Topology Appl., **127**(2003), 331–342.

[3] H. Toruńczyk, *On CE-images of the Hilbert cube and characterizations of $Q$-manifolds*, Fund. Math., **106**(1980), 31–40.

[4] Z. Yang, *The hyperspace of the regiond of all lattice continuous and its Hilbert cube compactification*, Sci. China Ser. A, **48**:4(2005), 469–484.

[5] Z. Yang, H. Yang and E. Wu, Topological Structures of Function Spaces, Beijing World Publishing Corporation, Ltd., 2025.

[6] Z. Yang and L. Zhang, *The topological structure of fuzzy sets with endograph metric*, Fuzzy Sets Syst., **160**(2009), 2937–2946.
