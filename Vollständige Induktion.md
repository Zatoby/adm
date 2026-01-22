Aus dem [[Induktionsaxiom]] leitet sich das Beweisprinzip der **vollständigen Induktion** ab.

$$
P(0) \land (\forall{n} \in \mathbb{N}: P(n) \Rightarrow P(n+1)) \Longrightarrow \forall{n} \in \mathbb{N} : P(n)
$$

Heruntergebrochen:
- $P(n)$ → Eigenschaft für eine natürliche Zahl $n$
- Gilt $P(n)$ für alle natürlichen Zahlen?
- $P(0)$ muss gelten
- $P(n’) = P(n+1)$ muss gelten

Eine vollständige Induktion besteht aus:
- **Induktionsanfang**
- **Induktionsschritt**
	- **Induktionsvoraussetzung**
	- **Induktionsbehauptung**

Der Induktionsanfang ist nicht fix und kann verschoben werden.