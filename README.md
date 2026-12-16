# Algebraic Cycles and Intersection Ranks over Number Fields for Abelian Eightfolds with a Quartic CM Field Action

**Kenan Jiang** · Preprint

[Read the paper · 14 pages](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/quartic-action-eightfolds)

Four explicit cycle classes on a product of curves give the determinant classes of a family of simple non-CM abelian eightfolds with endomorphism field $\mathbb{Q}(\zeta_{12})$. Two good reductions determine the geometric endomorphism algebra.

For products of independently chosen members, the paper computes the ranks of intersection pairings over number fields and proves the rational Tate conjecture on all powers. The limiting fraction of the geometric Hodge rank is the reciprocal of an explicit field extension degree.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
