Ein **Fehlstand** einer [[Permutation]] $\pi$ ist ein Paar $(i,j)$ mit $i < j$ und $\pi(i) > \pi(j)$. D.h., dass die Abbildung einer Zahl in der Liste vor einer anderen Zahl ist, obwohl diese kleiner ist. 

Bspw:
$$
\pi = \pmatrix{
1 & 2 & 3 & 4 & 5 \\
3 & 5 & 4 & 1 & 2
}
$$
$(3,5)$ ist ein Fehlstand, genauso wie $(5,4)$ usw.

An der Anzahl dieser Fehlstände lässt sich außerdem das [[Signum]] ablesen:
$$
sgn(\pi) = -1^{|Fehlstände|}.
$$
Daraus folgt, dass eine gerade Anzahl an Fehlständen auch gleich ein gerades Signum bedeutet und eine ungerade ein ungerades.