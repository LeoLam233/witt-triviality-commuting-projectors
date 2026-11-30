# The regular half-braiding in the boundary-preparation proof

A source note to §7.3 of *Boundary preparation and the center of a commuting-projector sector theory*

Neshveyev and Yamashita established the abstract matrix-coefficient and vector-preserving isometry used in the regular half-braiding calculation. Their result applies to a rigid \(C^*\)-tensor category and a unitary half-braiding on an ind-object. The finite unitary fusion category of right boundary modules is an instance. The microscopic step in the boundary-preparation proof is to identify the distinguished coefficient of the particular physical wall with the delta function at the tensor unit. Given that identification, the abstract calculation in equation (7.7) of the WITT manuscript has an exact published predecessor. [S. Neshveyev and M. Yamashita, *Drinfeld center and representation theory for monoidal categories*, Commun. Math. Phys. **345** (2016), 385–434, arXiv:1501.07390v3, §§3.2 and 4](https://arxiv.org/pdf/1501.07390)

Write \(\mathcal F\) for the boundary category, \(S=B(Q)\), \(U\) for the functor forgetting its central crossing, \(s_X:US\otimes X\longrightarrow X\otimes US\), and \(\epsilon=n:US\to\mathbf1_{\mathcal F}\) for the multiplication of the regular module in the free coordinates. The vector in Neshveyev–Yamashita's convention is \(\xi=\epsilon^*:\mathbf1_{\mathcal F}\to US\), and their crossing is \(c_X=s_X^{-1}=s_X^*\). Their Lemma 4.12 then reads
\[
 M_X^\varphi=(\epsilon\otimes1_X)s_X^*(1_X\otimes\epsilon^*)=A_X^*.
\]
In WITT, the two choices of physical transport and the ensuing free-module range computation show that \(A_X\) is the orthogonal projection onto the tensor-unit summands of \(X\). In particular \(\varphi(i)=\delta_{i,\mathbf1}\) on the simples, and \(\epsilon\epsilon^*=1\). This input is specific to the boundary proof.

For a standard cup \(\bar R_i:\mathbf1\to i\bar i\) of squared norm \(d_i\), put \(a_i=(1_i\otimes\epsilon)s_i\) and \(u_i=(a_i\otimes1_{\bar i})(1_{US}\otimes\bar R_i)\). Their equation (4.8) gives the component \(T_i:i\bar i\to US\) as
\[
 T_i=\sqrt{d_i}(1_{US}\otimes\bar R_i^*)(s_i^*\otimes1_{\bar i})(1_i\otimes\epsilon^*\otimes1_{\bar i})
    =\sqrt{d_i}\,u_i^*.
\]
Example 4.9 computes the identity Gram matrix for \(\varphi=\delta_{\mathbf1}\), in conjunction with the computation in Theorem 4.10. This gives \(u_iu_j^*=0\) for \(i\ne j\) and \(u_iu_i^*=1_{i\bar i}/d_i\). Theorem 3.4 supplies the regular crossing and Proposition 4.15 produces the central isometry \(T:Z_{\mathrm{reg}}\to S\) preserving its distinguished vector. In the finite case \(UZ_{\mathrm{reg}}=\bigoplus_i i\bar i\). [Example 4.9 and Lemma 4.12](https://arxiv.org/pdf/1501.07390#page=11) · [Proposition 4.15 and equation (4.8)](https://arxiv.org/pdf/1501.07390#page=15)

In the boundary application, the positive free lift \(B\) has also been proved fully faithful using the assumed full modular physical category and connectedness of \(Q\). The complementary projection \(p=1-TT^*\) is central and kills \(\epsilon^*\), so \(p=B(p_0)\) for some projection on \(Q\) with \(\epsilon F(p_0)=0\). Restriction to the free generator gives \(n(p_0\otimes1)(1\otimes\nu)=p_0=0\). Thus the isometry is onto in this application. The WITT article derives the finite coordinate calculation and the absence of this complement directly. Its separate all-target argument later treats arbitrary ordinary half-braidings, which may be nonunitary on their presented objects. Neshveyev–Yamashita's theorem applies here to the already unitary \(S\).
