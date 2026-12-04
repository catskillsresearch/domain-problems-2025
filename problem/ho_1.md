# The “Collatz Problem” of domain theory: is $\mathbf{FS} = \mathbf{RB}$?

**Weng Kin Ho**  
National Institute of Education,  
Nanyang Technological University, Singapore  
`wengkin.ho@nie.edu.sg`

### Abstract
We survey the open problem of whether the class of finitely separated domains coincides with the class of retracts of bifinite domains. The problem is easy to state but remains unresolved, and is widely regarded as a “Collatz-type” question in domain theory. We summarize the definitions, known inclusions, key examples, and current limitations.

## 1 Introduction

Domain theory provides mathematical models of computation via directed complete partial orders (dcpos) and Scott-continuous maps. Among continuous domains, several finitary subclasses have been proposed to capture computationally meaningful approximations.

Two such classes are:
* $\mathbf{RB}$: retracts of bifinite (i.e. algebraic and coherent) domains;
* $\mathbf{FS}$: finitely separated domains.

The central open problem is:

**Problem ($\mathbf{FS} = \mathbf{RB}$?).** Does $\mathbf{FS} = \mathbf{RB}$?

This question has been informally compared to the Collatz conjecture: simple to formulate, yet resistant to existing techniques.

## 2 Preliminaries

**Definition 7.1.** A *dcpo* is a partially ordered set $(P, \leq)$ in which every directed subset has a supremum. A dcpo is *pointed* if it has a least element $\perp$.

**Definition 7.2.** For a dcpo $P$, the *way-below relation* $\ll$ is defined by
$$y \ll x \iff \forall D \subseteq P \text{ directed}, \quad \bigvee D \geq x \Rightarrow \exists d \in D, \ d \geq y.$$

**Definition 7.3.** A dcpo $P$ is a *continuous domain* if for every $x \in P$, the set $\{y \mid y \ll x\}$ is directed with supremum $x$.

**Definition 7.4.** An element $x$ is *compact* if $x \ll x$. A domain is *algebraic* if every element is the supremum of compact elements below it.

A fundamental structural result is:

**Theorem 7.5.** *Every continuous domain is a retract of an algebraic domain.*

## 3 The Classes RB and FS

**Definition 7.6.** A domain $P$ is in $\mathbf{RB}$ if it is a Scott-continuous retract of a bifinite domain.

Here bifinite domains are algebraic domains satisfying an additional finiteness condition (coherence plus finitary basis), ensuring good computational behavior.

**Definition 7.7.** A domain $P$ is *finitely separated* ($\mathbf{FS}$) if for any finite set $F \subseteq P$ and any $x \not\leq \bigvee F$, there exists a Scott-continuous map to a finite poset separating $x$ from $F$.

Intuitively, FS domains admit finite observations that distinguish elements.

## 4 Known Results

The relationship between these classes is only partially understood.

**Proposition 7.8.** $\mathbf{RB} \subseteq \mathbf{FS} \subseteq \mathbf{Dom}$.

The inclusion $\mathbf{RB} \subseteq \mathbf{FS}$ follows from the finitary structure inherited from bifinite domains. The inclusion $\mathbf{FS} \subseteq \mathbf{Dom}$ is immediate.

Despite substantial effort, neither of the following has been established:
* $\mathbf{FS} \subseteq \mathbf{RB}$;
* existence of a domain in $\mathbf{FS} \setminus \mathbf{RB}$.

### Non-algebraic FS domains

There exist FS domains that are not algebraic. A key example is the Lawson disc domain.

**Definition 7.9.** Let $L$ be the set of closed discs in $\mathbb{R}^2$, together with $\mathbb{R}^2$, ordered by reverse inclusion:
$$D \leq E \iff D \supseteq E.$$

**Proposition 7.10.** *The dcpo $(L, \leq)$ is a continuous domain but not algebraic.*

The way-below relation admits a geometric characterization via interior containment. This domain has very few compact elements, yet still admits a basis via approximation.

Recent observations show:

**Proposition 7.11.** *The Lawson disc domain is finitely separated.*

This provides a nontrivial FS example beyond the algebraic setting, sharpening the FS–RB comparison.

## 5 Discussion

The problem $\mathbf{FS} = \mathbf{RB}$ remains open due to several obstacles:
* **Intrinsic vs. extrinsic definitions:** FS is defined via separation properties, while RB is defined via constructions (retracts).
* **Lack of representation theorems:** No general method converts FS domains into retracts of bifinite domains.
* **Absence of counterexamples:** No domain is known to lie in $\mathbf{FS} \setminus \mathbf{RB}$.

It is conceivable that new structural or categorical tools are required to resolve the problem.

## 6 Conclusion

The question $\mathbf{FS} = \mathbf{RB}$ compares two fundamental finitary notions in domain theory. A positive answer would unify intrinsic and representation-based approaches to finiteness; a negative answer would reveal a strictly larger class of finitely well-behaved domains.

At present, the problem remains a central open question in the field.

### References

[1] S. Abramsky and A. Jung, *Domain Theory*, Handbook of Logic in Computer Science, 1994.

[2] G. Gierz, K. Hofmann, K. Keimel, J. Lawson, M. Mislove, and D. Scott, *Continuous Lattices and Domains*, Cambridge University Press, 2003.

[3] J. D. Lawson, The structure of continuous lattices, Various papers.

[4] W. K. Ho, *The “Collatz Problem” of Domain Theory: Is $\mathbf{FS} = \mathbf{RB}$?*, Seminar talk, Tianyuan Mathematics Research Centre, 2025.
