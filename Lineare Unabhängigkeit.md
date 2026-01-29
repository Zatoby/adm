Eine Menge $M$ von [[Vektoren]] heißt **linear unabhängig**, wenn kein Vektor aus $M$ als [[Linearkombination]] der andren Vektoren aus $M$ dargestellt werden kann, also für alle $v \in M$ gilt
$$
v \notin [M \backslash \{v\}].
$$
Eine Menge $M$ ist genau dann linear unabhängig, wenn nur die triviale Linearkombination den [[Nullvektor]] darstellt:
$$
\lambda_1 \cdot v_1 + \lambda_2 \cdot v_2 + ... + \lambda_n \cdot v_n = 0 \ \Longrightarrow \ \lambda_1 = \lambda_2 = ... = \lambda_n = 0.
$$

Berechnung, bspw. durch ein [[Lineares Gleichungssystem]].
$$
\lambda_1 \cdot 
\begin{pmatrix}1\\3\\4\end{pmatrix}
+
\lambda_2 \cdot 
\begin{pmatrix}1\\2\\2\end{pmatrix}
+
\lambda_3 \cdot 
\begin{pmatrix}-1\\0\\2\end{pmatrix}
=
\begin{pmatrix}0\\0\\0\end{pmatrix}
$$
$$
1\lambda_1 + 1\lambda_2-1\lambda_3=0,
$$
$$
3\lambda_1 + 2\lambda_2+0\lambda_3=0,
$$$$
4\lambda_1 + 2\lambda_2+2\lambda_3=0,
$$

Sind Spalten oder Zeilen einer [[Matrizen|Matrix]] $A$ linear abhängig, so gilt
$$
\det{A} = 0.
$$
Sind sie unabhängig gilt folglich
$$
\det{A} \ne 0.
$$