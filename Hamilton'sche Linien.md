Eine [[Kantenfolge]] in einem (gerichteten oder ungerichteten) [[Graphen]] $G$ heißt **Hamilton’sche Linie**, wenn sie jeden Knoten (mit der möglichen Ausnahme, dass Anfangs- und Endpunkt übereinstimmen) genau einmal enthält. Ein Graph wird als **Hamilton’scher Graph** bezeichnet, wenn er eine Hamilton’sche Linie besitzt.

Bei einer **geschlossenen Hamilton’schen Linie** stimmen Anfangs- und Endknoten überein, bei einer **offenen** sind sie verschieden.

---

Es gibt bis heute kein allgemeines Kriterium für die Existenz von Hamilton’schen Linien. Es gibt aber viele Sätze z.B.:

Sei $G$ ein schlichter ungerichteter Graph mit $n$ Knoten, sodass für alle Knotenpaare $x,y \in V(G)$, die in $G$ nicht durch eine Kante verbunden sind
$$
d(x) + d(y) \geq n
$$
gilt. Dann gibt es in $G$ eine geschlossene Hamilton’sche Linie.

Also wenn die Summe der Knotengrade der beiden Knoten größer oder gleich der Anzahl der Knoten im Graph ist.