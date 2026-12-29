# Witt triviality and the classification of commuting-projector phases

**[Dehao Lin](https://orcid.org/0009-0001-4551-8490)** · School of Physics, Sun Yat-sen University

Which anyon theories can arise from two-dimensional commuting projectors? When do two models with the same anyons describe the same microscopic phase?

| Preprint | PDF | LaTeX |
| --- | --- | --- |
| Witt triviality of two-dimensional commuting-projector models | [52 pages](paper/witt.pdf) | [witt.tex](paper/witt.tex) |
| Microscopic classification of two-dimensional commuting-projector phases | [106 pages](paper/classification.pdf) | [classification.tex](paper/classification.tex) |

The first paper gives a self-contained proof of the result on anyon theories. The second includes that proof and goes on to construct the circuits that compare two models. Readers interested in the classification can start with [Section 1 of the second paper](paper/classification.tex#L139).

## From local checks to a Drinfeld center

Both papers study periodic, finite-range commuting-projector spin systems on the oriented plane. On every sufficiently large compatible square torus, the model is frustration free and satisfies local indistinguishability and a buffered equality of reduced supports on squares (TQO-1 and TQO-2). The plane vacuum is a specified pure frustration-free local limit of torus ground states.

[Theorem 1.1](paper/witt.tex#L187-L200) proves that the full category of finite-statistics cone sectors is modular. Cutting the plane gives a Lagrangian algebra of charge preparations. The sector category is braided equivalent to the Drinfeld center of the category of right modules over this algebra, so its Witt class vanishes.

[Section 9](paper/witt.tex#L3253) shows why periodicity matters. A surface code with a fixed magnetic slit passes both square tests on its torus regularizations, yet its plane sector category has only two simple objects and cannot be a Drinfeld center.

## From the sector category to a circuit

[Theorem 1.2](paper/classification.tex#L306-L320) classifies the systems by unitary braided equivalence of their sector categories. After adjoining spins in product states, matching the lattices with orientation preserved and making one fixed enlargement of the periods, a bounded-depth, bounded-range circuit identifies the plane vacua and the full ground projectors on all sufficiently large compatible square tori. Every class has an ordinary Levin–Wen representative.

[Theorem 15.2](paper/classification.tex#L5518-L5523) realizes a chosen braided equivalence. The interleaved toric codes in [Section 16](paper/classification.tex#L5689) explain the period condition. Their ground-space dimension is four for odd side lengths and sixteen for even ones.

## Earlier manuscripts

The earlier proofs assume modularity and a uniform bound on the torus ground-space dimension. The current papers derive these properties from the microscopic hypotheses.

- *Boundary preparation and the center of a commuting-projector sector theory* · [28-page PDF](paper/boundary_preparation_center.pdf) · [LaTeX](paper/boundary_preparation_center.tex) · [Source note on §7.3](SOURCE_NOTE.md)
- *Lagrangian algebras in the sector theory of two-dimensional commuting projectors* · [27-page PDF](archive/original/witt_elementary.pdf) · [LaTeX](archive/original/witt_elementary.tex)

## Authorship and license

Dehao Lin directed the research. Generative AI contributed to the mathematical arguments and manuscript preparation.

Copyright © 2026 Dehao Lin. The manuscripts and original documentation are licensed under [CC BY 4.0](LICENSE).
