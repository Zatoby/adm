Ob eine [[Restklassen|Restklasse]] ein multiplikatives Inverses besitzt, lässt sich mithilfe des ggT herausfinden. Der kann z.B. mithilfe des [[Euklidischer Algorithmus|Euklidischen Algorithmus]] berechnet werden.

Eine Restklasse $\overline{a} \in \mathbb{Z}_m$ besitzt genau dann eine multiplikatives Inverses, wenn $\text{ggT}(a,m) = 1$ ist. Also, wenn die Restklasse und der Modul teilerfremd sind.

Zur Berechnung des Inversen kann der erweiterte Euklidische Algorithmus verwendet werden.
Wir wollen das Inverse bzgl. der Multiplikation, also formen wir im Algorithmus auf die 1 um und lösen danach. Dann kommt eine [[Linearkombination]] heraus aus der sich das Inverse ablesen lässt.
$$
1 = x \cdot a^{-1} + m
$$
