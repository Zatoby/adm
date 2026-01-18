Um einen minimalen (oder maximalen) [[Spannende Bäume|spannenden Baum]] zu finden, kann der **Kruskal-Algorithmus** verwendet werden.

1. Man nummeriere die Kanten $E = \{e_1, e_2, …, e_m\}$ nach steigendem Gewicht:
$$
w(e_1) \leq w(e_2) \leq ...\leq w(e_m).
$$
2. Setze $E' := \emptyset$ und $j := 1$.
3. Ist der Graph $(V, E' \cup \{e_j\})$ kreisfrei, so setze $E' := E' \cup \{e_j\}$.
4. Ist $|E'| = |V| - 1$ oder $j = m$, so wird der Algorithmus beendet und $W = (V, E')$ ist ein minimales Gerüst von $G$. Andernfalls setze $j := j + 1$ und gehe zu Schritt 3. 

Anders ausgedrückt werden immer die Kanten mit dem geringsten Gewicht so markiert, dass keine Kreise entstehen, bis alle Knoten erreicht wurden.

Um einen **maximalen** spannenden Baum zu finden, kann man den Algorithmus auch andersherum verwenden und mit dem höchsten Gewicht starten.

Es handelt sich hierbei um einen sogenannten [[Greedy-Algorithmus]].