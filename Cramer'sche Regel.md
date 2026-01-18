Sei $A \in K^{n \times n}$ eine reguläre [[Matrizen|Matrix]] und $b \in K^n$. Bezeichnet man mit $A_j (1 \leq j \leq n)$ jene Matrix, die aus $A$ dadurch hervorgeht, dass man die $j$-te Spalte durch $b$ ersetzt, so ist die einzige Lösung des linearen Gleichungssystems $Ax = b$ durch
$$
x = \frac{1}{\det A}
\begin{pmatrix}
\det A_1\\
... \\
\det A_n
\end{pmatrix}
$$

gegeben.

Man kann also durch $x_j = \frac{\det A_j}{\det A}$ jede Koordinate der Lösung einzeln berechnen.