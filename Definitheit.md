Eine symmetrische [[Matrizen|Matrix]] $G=(g_{ij}) \in \mathbb{R}^{n \times x}$ heißt **positiv definit**, wenn für alle [[Vektoren]] $x \in \mathbb{R}^n \backslash \{0\}$ 
$$
x^T \cdot G \cdot x > 0
$$
gilt, und $G$ heißt **negativ definit**, wenn für alle Vektoren $x \in \mathbb{R}^n \backslash \{0\}$
$$
x^T \cdot G \cdot x < 0
$$
gilt. Symmetrische Matrizen, die weder positiv noch negativ definit sind, heißen **indefinit**.

Beispielsweise sind [[Diagonalmatrizen]] mit positiven Diagonalelementen positiv definit (und mit negativen Diagonalelementen negativ definit).

Aus dem [[Spektralsatz]] folgt sofort, dass eine symmetrische Matrix $G$ genau dann positiv (negativ) definit ist, wenn alle [[Eigenwerte]] positiv (negativ) sind. 

Eine einfache Art die Definitheit zu bestimmen, ist das [[Hauptminorenkriterium]].