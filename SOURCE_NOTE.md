# The regular half-braiding in the boundary-preparation proof

[Section 7.3](paper/boundary_preparation_center.tex#L630-L691) of the earlier preprint [*Boundary preparation and the center of a commuting-projector sector theory*](paper/boundary_preparation_center.pdf) derives the orthogonality relation (7.7) in finite coordinates. The abstract matrix-coefficient calculation and the isometry preserving the distinguished vector are due to S. Neshveyev and M. Yamashita, [*Drinfeld center and representation theory for monoidal categories*](https://arxiv.org/abs/1501.07390v3), Commun. Math. Phys. **345** (2016), 385–434, §§3.2 and 4.

The key input from the lattice model is that the matrix coefficient of the physical wall equals the delta function at the tensor unit.

## Matrix coefficients

Let $\mathcal F$ be the unitary fusion category of right boundary modules. Put $S=B(Q)$ and let $U$ forget the central structure. Write $s_X:US\otimes X\to X\otimes US$ for the unitary half-braiding and $\epsilon=n:US\to\mathbf 1_{\mathcal F}$ for the multiplication of the regular module in free coordinates.

Neshveyev and Yamashita work with a unitary half-braiding on an ind-object of a rigid $C^\ast$-tensor category. In their convention the vector is $\xi=\epsilon^\ast:\mathbf 1_{\mathcal F}\to US$ and the crossing is $c_X=s_X^{-1}=s_X^\ast$. Their [Lemma 4.12](https://arxiv.org/pdf/1501.07390v3#page=11) gives

$$
M_X^\varphi=(\epsilon\otimes 1_X)s_X^\ast(1_X\otimes\epsilon^\ast)=A_X^\ast.
$$

The two transport paths and the range computation on free modules show that $A_X$ is the orthogonal projection onto the tensor-unit summands of $X$. In particular, $\epsilon\epsilon^\ast=1$ and $\varphi(i)=\delta_{i,\mathbf 1}$ on simple objects.

## The regular object

For a standard cup $\bar R_i:\mathbf 1\to i\bar i$ of squared norm $d_i$, put $a_i=(1_i\otimes\epsilon)s_i$ and $u_i=(a_i\otimes 1_{\bar i})(1_{US}\otimes\bar R_i)$. Their [equation (4.8)](https://arxiv.org/pdf/1501.07390v3#page=15) gives the component $T_i:i\bar i\to US$ as

$$
T_i=\sqrt{d_i}(1_{US}\otimes\bar R_i^\ast)(s_i^\ast\otimes 1_{\bar i})(1_i\otimes\epsilon^\ast\otimes 1_{\bar i})
=\sqrt{d_i}\,u_i^\ast.
$$

For $\varphi=\delta_{\mathbf 1}$, [Example 4.9 and the proof of Theorem 4.10](https://arxiv.org/pdf/1501.07390v3#page=11) give the identity Gram matrix. Thus $u_i u_j^\ast=0$ for $i\ne j$ and $u_i u_i^\ast=1_{i\bar i}/d_i$, as in [equation (7.7)](paper/boundary_preparation_center.tex#L658-L661).

[Theorem 3.4](https://arxiv.org/pdf/1501.07390v3#page=8) supplies the regular half-braiding. [Proposition 4.15](https://arxiv.org/pdf/1501.07390v3#page=14) gives the central isometry $T:Z_{\mathrm{reg}}\to S$ preserving the distinguished vector. Here $UZ_{\mathrm{reg}}=\bigoplus_i i\bar i$.

## Surjectivity in the boundary category

Full modularity of the physical sector category and connectedness of $Q$ give full faithfulness of the positive free lift $B$. The complementary projection $p=1-TT^\ast$ is central and kills $\epsilon^\ast$. Hence $p=B(p_0)$ for a projection on $Q$ with $\epsilon F(p_0)=0$. On the free generator, with $\nu$ the unit of $Q$, this gives

$$
n(p_0\otimes 1)(1\otimes\nu)=p_0=0.
$$

It follows that $T$ is onto. This argument uses the unitary half-braiding of $S$. [Section 7.4](paper/boundary_preparation_center.tex#L692) treats arbitrary ordinary half-braidings, including those that are nonunitary on the given objects.
