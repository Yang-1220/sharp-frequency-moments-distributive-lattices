# Sharp Frequency Moments for Finite Distributive Lattices

**Version 1.0.0.** Research manuscript; no claim of peer review or priority.

**Yang Chen (陈洋) — Project Initiator and Research Coordinator.** Formal author metadata is reserved for a separate decision. Yang Chen initiated the project, set research directions and review criteria, coordinated the work and managed the results. AI systems performed the mathematical derivation and technical review and assisted with writing. No human proof or independent human verification is claimed here. No institutional affiliation is stated. This manuscript has not been formalized in Lean.

## Abstract

For every finite poset \(P\), let \(A\) be a uniformly random upset and write \(p_i=\Pr(i\in A)\) and \(N=|\mathcal O(P)|\). For every real \(q\ge1\), we prove \(\sum_i p_i^q\ge 2^{-q}\log_2 N\). Equality holds precisely for antichains. The dual statement bounds the moments of the omission probabilities. The argument uses positive association of the uniform lattice measure and a nonlinear interpolation inequality, and applies to the canonical upset representation of every finite distributive lattice. It does not establish the corresponding conjecture for arbitrary union-closed families.

## Theorem and proof

An upset is a subset \(A\) such that \(i\in A\) and \(i\le j\) imply \(j\in A\). Write \(\mathcal O(P)\) for the set of all upsets of \(P\).

**Theorem.** If \(q\ge1\) is real, then
\[
\sum_{i\in P}p_i^q\ \ge\ 2^{-q}\log_2|\mathcal O(P)|.
\]
For each fixed \(q\ge1\), equality holds if and only if \(P\) is an antichain. Also \(\sum_i(1-p_i)^q\ge 2^{-q}\log_2|\mathcal O(P)|\), with the same equality cases.

**Interpolation lemma.** For \(0\le a\le b\), \(0<p<1\), and \(q\ge1\),
\[
((1-p)a+pb)^q\ge (1-p^q)a^q+p^q b^q.
\]
For \(b=0\) both sides vanish; for \(q=1\) this is equality. Otherwise put \(u=a/b\) and subtract the two sides after dividing by \(b^q\). The resulting function
\[
h(u)=((1-p)u+p)^q-(1-p^q)u^q-p^q
\]
vanishes at 0 and 1, and on \((0,1)\)
\[
\frac{h'(u)}{q u^{q-1}}=(1-p)\bigl(1-p+p/u\bigr)^{q-1}-(1-p^q)
\]
is decreasing. Hence \(h'\) cannot change from negative to positive, so \(h\ge0\) on the interval.

**Proof of the theorem.** Induct on \(|P|\), the empty poset being immediate. Select a maximal element \(x\). The upsets containing \(x\), after deleting \(x\), are the upsets of \(P_1=P\setminus\{x\}\); the upsets omitting \(x\) are those of \(P_0=P\setminus\downarrow x\). Set \(N_j=|\mathcal O(P_j)|\), \(N=N_0+N_1\), and \(p=N_1/N\). Adding \(x\) injects the omitting slice into the containing slice, so \(p\ge1/2\). Both slices are nonempty.

For each \(i\ne x\), let \(a_i,b_i\) be its conditional inclusion probabilities in the omitting and containing slices. The uniform measure on \(\mathcal O(P)\) satisfies the FKG lattice condition with equality, since this lattice has union and intersection as its operations. The indicator functions of inclusion of \(i\) and \(x\) are increasing. Positive association gives \(a_i\le b_i\). For \(i\notin P_0\), set \(a_i=0\); this is its actual probability in the omitting slice. Applying the interpolation lemma and induction gives
\[
2^q\sum_{i\in P}p_i^q\ge 2^q p^q+(1-p^q)\log_2 N_0+p^q\log_2 N_1.
\]
Subtract \(\log_2 N\) and write the right side as
\[
g_q(p)=2^q p^q+(1-p^q)\log_2(1-p)+p^q\log_2 p.
\]
It vanishes at \(p=1/2\), and
\[
(\ln2)g_q'(p)=q p^{q-1}\left(2^q\ln2+\ln\frac{p}{1-p}\right)+p^{q-1}-\frac{1-p^q}{1-p}
\ge q(2\ln2-1)+p^{q-1}>0
\]
on \([1/2,1)\). Here the mean value theorem gives \((1-p^q)/(1-p)\le q\). This proves the inequality.

If \(x\) has a strict predecessor, then an upset containing that predecessor is not the image of an upset omitting \(x\) under addition of \(x\). Hence \(p>1/2\), giving strictness. In a non-antichain one may choose a maximal element above a strict predecessor. In an antichain all inclusion probabilities are \(1/2\) and \(N=2^{|P|}\), giving equality. Taking complements identifies \(\mathcal O(P)\) with \(\mathcal O(P^{\mathrm{op}})\) and proves the dual assertion. \(\square\)

## Scope and references

The full lattice of upsets is essential to the two recursive slice identifications. A union-closed family in an arbitrary set representation need not be intersection-closed, and the proof does not assert positive association for such a family. The case \(q=1\) also follows from Reimer's general average-size theorem; the content here is the sharp higher moments and the common proof with equality. The manuscript makes no same-scope novelty claim pending a broader bibliography check.

- C. M. Fortuin, P. W. Kasteleyn, J. Ginibre, *Correlation inequalities on some partially ordered sets*, Communications in Mathematical Physics 22 (1971), 89–103. [Primary paper](https://math.bme.hu/~balint/oktatas/perkolacio/percolation_papers/fortuin_kasteleyn_ginibre.pdf).
- D. Reimer, *An average set size theorem*, Combinatorics, Probability and Computing 12 (2003), 89–93. [Publisher DOI](https://doi.org/10.1017/S0963548302005230).

## Appendix: a stronger cutoff inequality for series–parallel posets

For a poset built from singletons by disjoint union and ordinal sum, one additionally has, for every \(s\ge0\),
\[
\sum_i(p_i-s)_+\ge (1/2-s)_+\log_2N .
\]
This assertion is stronger than the moment theorem on this class. No corresponding assertion for arbitrary posets is made.

The one-point case is immediate, and the two sides are additive for disjoint union. In the ordinal sum, put the first poset below the second, with upset counts \(N_1,N_2\ge2\). There are \(N=N_1+N_2-1\) upsets: upsets confined to the upper part, and the full upper part joined to an upset of the lower part, with one overlap. Let \(\alpha=N_1/N\), \(t=(N_1-1)/N\), and \(L_i=\log_2N_i\). Lower-part probabilities are \(\alpha p_i^{(1)}\); upper-part probabilities are \(t+(1-t)p_i^{(2)}\). By induction the cutoff sum is at least
\[
(\alpha/2-s)_+L_1+((1+t)/2-s)_+L_2.
\]
For the upper part when \(s<t\), use the cutoff-zero bound and the fact that the upper part contains at least \(L_2\) coordinates; for \(s\ge t\), apply the asserted bound at rescaled cutoff \((s-t)/(1-t)\). On \(0\le s\le1/2\), the difference between the displayed lower bound and \((1/2-s)\log_2N\) attains its minimum at \(s=\alpha/2\): the two slopes are \(\log_2N-L_1-L_2\le0\) and \(\log_2N-L_2>0\). Twice that minimum is
\[
\frac{(N-1)\log_2N_2-(N_2-1)\log_2N}{N}>0
\]
since \(\log u/(u-1)\) decreases strictly for \(u>1\). For \(s>1/2\) the required right side vanishes. This proves the appendix.
