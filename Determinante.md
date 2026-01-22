Die **Determinante** einer quadratischen [[Matrizen|Matrix]] $A=(a_{ij}) \in K^{n \times n}$ ist durch
$$
\det{A} = \sum_{\pi\in S_n} \text{sgn}(\pi) a_{\pi(1)1}a_{\pi(2)2}...a_{\pi(n)n}
$$
gegeben. ($S_n$ bezeichnet die [[Menge]] aller [[Permutation|Permutationen]] der Zahl $1,2,…,n$ und $\text{sgn}(\pi)$ das [[Signum|Vorzeichen]] einer Permutation $\pi$)

In der Darstellung als [[quadratisches Schema]] schreibt man anstelle von $\det{A} = \det{(a_{ij})}$ auch
$$
\det{A} = 
\begin{vmatrix}   
a_{11} & a_{12} & ... & a_{1n}\\   
a_{21} & a_{22} & ... & a_{2n}\\
... & ... & ... & ...\\
a_{n1} & a_{n1} & ... & a_{nn}\\
\end{vmatrix}.
$$

Geometrisch gesehen ist die Determinante der Faktor der Veränderung der/des, durch die [[Basisvektoren]] eingeschlossenen, Fläche (im zweidimensionalen) bzw. Volumens (im dreidimensionalen).

Sorgt eine Abbildung geometrisch dafür, dass sich der Raum “flipt“ wird die Determinante negativ.

---

Zur Berechnung der Determinante, müssen also die Summe der „Vorwärts“- und der „Rückwärts“-Diagonalen voneinander abgezogen werden.

![[Determinante.png]]

Man beachte aber, dass für eine obere [[Dreiecksmatrix]]
$$
A_{\Delta} = 
\begin{pmatrix}   
a_{11} & a_{12} & ... & a_{1n}\\   
0 & a_{22} & ... & a_{2n}\\
... & ... & ... & ...\\
0 & ... & 0 & a_{nn}\\
\end{pmatrix}
$$
die Determinante leicht zu berechnen ist, da nur ein einziger Summand von 0 verschieden sein kann:
$$
\det{A_{\Delta}}=a_{11}a_{22}...a_{nn}.
$$

![[Determinante_saetze.png]]
![[Determinante_saetze2.png]]