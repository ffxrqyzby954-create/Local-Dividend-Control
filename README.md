# Local Dividend Control at a Free Boundary with Several Insurers

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Local_Dividend_Control.pdf) · [LaTeX source](Local_Dividend_Control.tex)

An insurer can be required to pay dividends continuously on a set of times of zero length. The construction in Section 7 prescribes the entire dividend measure over a claim-free interval, even with smooth claim densities and a smooth ruin penalty.

The paper studies [MathFinLib MF-OP-013](https://github.com/formal-applied-math/mathfinlib/issues/549), prompted by [Azcue and Muler](https://doi.org/10.1007/s00245-019-09602-0). The decision rules take the value function as input.

| Question | Result |
| --- | --- |
| How can dividends be chosen at a nonsmooth boundary? | Theorems 4.1 and 4.3 give a local limiting rule and an explicit formula on a continuous graph. |
| Is the value attained? | Theorems 3.1 and 5.1 handle threshold atoms, including signed continuation values. Proposition 6.1 exhibits nonattainment. |
| Are payment rates and lump sums sufficient in general? | Theorem 7.1 and Corollary 7.3 give a negative answer. |

The counterexamples use the freedom to choose the ruin penalty. The geometry of the two numerical merger examples in Section 6 of Azcue and Muler remains a separate question.

## Build

Run `latexmk -pdf Local_Dividend_Control.tex` with a current TeX Live installation. The article contains its bibliography.
