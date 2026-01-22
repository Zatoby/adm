In einem [[Schlichte Graphen|schlichten]] ungerichteten [[Graphen]] $G$ ist die Anzahl
$$
d(v) = |\Gamma(v)| =|\{w \in V(G) | vw \in E(G)\}|
$$
der [[Nachbarn]] von $v \in V(G)$ der **Knotengrad** von $v \in V(G)$.

---

In einem gerichteten Graphen $G$ heißen die Elemente 
$$
\Gamma^+(v) =\{w \in V(G) \ | \ (v,w) \in E(G)\}
$$
**Nachfolger** und
$$
\Gamma^-(v) =\{w \in V(G) \ | \ (w,v) \in E(G)\}
$$
**Vorgänger** von $v \in V(G)$.

Die Anzahl $d^+(v) = |\Gamma^+(v)|$ der Nachfolger von $v$ ist der **Weggrad**.

Die Anzahl $d^-(v) = |\Gamma^-(v)|$ der Vorgänger von $v$ ist der **Hingrad**.