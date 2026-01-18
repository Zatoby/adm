Eine [[Kantenfolge]] in einem [[Graphen]] $G$ heißt **Euler’sche Linie**, wenn sie jeden Knoten und jede Kante enthält, und zwar jede Kante genau einmal. Ein Graph wird als **Euler’scher Graph** bezeichnet, wenn er eine Euler’sche Linie besitzt.

Bei einer **geschlossenen Euler’schen Linie** stimmen Anfangs- und Endknoten überein, bei einer **offenen Euler’schen Linie** sind sie verschieden.

Ein ungerichteter Graph $G$ besitzt genau dann eine geschlossene Euler’sche Linie, wenn $G$ zusammenhängend ist und alle [[Knotengrad|Knotengrade]] $d(v) (v \in V(G))$ gerade sind.

Ein ungerichteter Graph $G$ besitzt genau dann eine offene Euler’sche Linie, wenn $G$ zusammenhängend ist und mit der Ausnahme von zwei Knoten $w_1, w_2 \in V(G)$ mit ungeradem Knotengrad alle übrigen Knotengrade $d(v) (v \in V(G)\backslash \{w_1, w_2\})$ gerade sind.

