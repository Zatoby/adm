aka. Siebformel

$$
|A \cup B| = |A| + |B| - |A \cap B|
$$

Wir addieren also zuerst alles was jeweils in beiden [[Menge|Mengen]] ist und ziehen dann ihren Durchschnitt ab.

![[Inklusions-Exklusions-Prinzip.png]]

Das Gleiche funktioniert auch bei drei (oder mehr) Mengen, wird allerdings etwas aufwändiger:
$$
|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|
$$

Man beachte: Dadurch, dass wir den Gesamtdurchschnitt einmal zu oft abgezogen haben, müssen wir ihn am Ende einmal dazuzählen.

![[Inklusions-Exklusions-Prinzip_2.png]]

So lässt sich das ganze weiterführen. Es wird also immer abwechselnd hinzugefügt und wieder abgezogen (alle 1-Elementigen werden addiert, alle 2-Elementigen subtrahiert, 3-Elementige addiert, 4-Elementige subtrahiert… usw.).