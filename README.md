# Hilbert’s Tenth Problem in Two Variables over the Rationals

**Question.** Hilbert asked for an algorithm to decide whether a polynomial equation with integer coefficients has an integer solution. What if we allow **rational** solutions but use only two variables? Searching for a pair can find one, but how do we know when to stop if none exists?

**This work.** The preprint gives a **conditional** algorithm for deciding whether $F(x,y)=0$ has a rational solution. It also shows, **without those assumptions**, how to decide whether there are infinitely many solutions by asking a single existence question about another equation.

**Taoyu Zhu** · Research preprint · 20 December 2026 · Manuscript v7.2

[Hilbert's Tenth Problem in Two Variables over the Rationals (PDF, 18 pages)](Deciding-rational-points-on-plane-curves.pdf) · [LaTeX sources](tex/main.tex) · [References and acknowledgements](tex/references.tex)

## What is proved in the manuscript?

The **conditional** algorithm in Theorem 1.1 distinguishes empty, finite nonempty and infinite sets of affine rational points and lists every point, without repetitions, in the finite cases. It accounts for affine singular points even when they have no rational lift to the normalisation.

The required inputs are an algorithm for elliptic curve ranks over the rationals **and** a uniform algorithm listing rational points on smooth projective curves of genus at least two. The explicit affine height bound (H) in the paper suffices in place of the latter algorithm.

- For the first input, the paper explains why the BSD rank equality over the rationals suffices. See [the cited rank preprint, Theorem 1.1](https://github.com/openai/math/tree/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026). This route does not infer finiteness of the Tate–Shafarevich group from rank equality.
- For the second input, Section 4 compares (H) with the [Alpöge–Anonymous–Claude project 03 statement](https://github.com/AndrewVSutherland/alpoge-anon-claude/blob/91ea0fd91b5fa65ae27c3b5a743ea0b3a856fb14/projects/03-effective-mordell-skolem-ridout/src/Statements/EffectiveMordell.lean#L109-L119). Taking that result as an external theorem leaves BSD rank equality as a sufficient hypothesis. This manuscript does not reprove either upstream result.

Separately, Theorems 1.2 and 1.3 reduce infinitude to **one existence query** without either arithmetic input. For nonconstant $F$, the second construction gives a polynomial $L(F)$ of degree at most $16\deg(F)/3$ that has a rational zero if and only if $F$ has infinitely many rational zeros. Constructing a query does not answer it.

## Status

This is a preprint, not a claim of unconditional decidability or priority. The scope is two variables over the rationals. The paper discloses AI assistance on the first page. Its final section before the acknowledgements describes the partial Lean development. **The full theorem has not been verified end to end in Lean.** This GitHub repository contains the reviewed manuscript and its sources, not a certified decision program. No Zenodo deposit has been made.

## Reproduce the manuscript

From the repository root, check the distributed PDF and source files:

```sh
sha256sum -c SHA256SUMS
(cd tex && sha256sum -c SHA256SUMS)
```

On macOS use `shasum -a 256 -c` in place of `sha256sum -c`. To typeset a new copy with a standard TeX Live installation:

```sh
mkdir -p build
(cd tex && latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=../build main.tex)
```

The result is `build/main.pdf`. TeX versions and PDF metadata may change the binary digest.
