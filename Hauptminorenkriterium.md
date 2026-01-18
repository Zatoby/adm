Eine [[symmetrische Matrix]] $G=(g_{ij}) \in \mathbb{R}^{n \times n}$ ist genau dann [[Definitheit|positiv definit]], wenn alle **Hauptminoren**
$$
M_k = 
\begin{vmatrix}   
g_{11} & ... & g_{1k}\\   
... &  & ...\\
g_{k1} & ... & g_{kk}\\   
\end{vmatrix}
\
(1 \leq k \leq n)
$$
positiv sind. $G$ ist genau dann negativ definit, wenn $M_k$ für gerades $k$ positiv und für ungerades $k$ negativ ist.

Wir betrachten also immer die [[Determinante]] der quadratischen „Untermatrizen“ von $G$, beginnend mit dem Element oben links.

$$
G = 
\begin{pmatrix}   
1 & 2 & 3\\   
4 & 5 & 6\\
7 & 8 & 9\\   
\end{pmatrix}
\Rightarrow
M_1 = 
\begin{vmatrix}   
1
\end{vmatrix}
\
M_2 = 
\begin{vmatrix}   
1 & 2 \\
4 & 5 \\
\end{vmatrix}
\
M_3 = 
\begin{vmatrix}   
1 & 2 & 3\\   
4 & 5 & 6\\
7 & 8 & 9\\   
\end{vmatrix}
$$
