Es sei $f: V → W$ eine [[Lineare Abbildung]]. Die Mengen
$$
ker(f) = \{x \in V | f(x) = 0\} 
$$
und
$$
f(V) = \{f(x) | x \in V\}
$$

heißen **Kern** und **Bild** von $f$. Die [[Dimension]] des Kerns und des Bilds sind der [[Defekt]] und der [[Rang]] von f.

→ Das Bild sind alle Abbildungen ohne ker(f).

Der Kern sind also alle $x$ die auf $0$ abgebildet werden.

Der Raum $ker(f)$ bestimmt sich, mithilfe der [[Abbildungsmatrix]], durch
$$
f(x) = A \cdot x = 0
$$
und ist die [[lineare Hülle]] der Spalten von $A$.

Berechnen lässt sich das mit einem [[Lineares Gleichungssystem|linearen Gleichungssystem]] und dem [[Gauß’sches Eliminationsverfahren|Gauß’schen Eliminationsverfahren]]. Danach können die Variablen $x1, x2, …, xn$ durch $t$ ausgedrückt werden (durch Umformen). Die [[Basis]] ergibt sich dann, indem wir die durch $t$ ausgedrückten Werte in einem [[Vektoren|Vektor]] darstellen und $t$ herausheben. 