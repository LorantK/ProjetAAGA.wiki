#Déroulement de l'algorithme
L'algorithme se déroule de la manière suivante : 
Prenant en paramètre l'ensemble de point V, on va tout d'abord enlever de l'ensemble tous les points de degré 1.

Ensuite, tant que l'ensemble V n'est pas vide, on va tout d'abord vérifier l'existence d'un cycle semi disjoint, c'est à dire d'un cycle dont au plus un seul point le formant a un degré supérieur à 2.

Pour cela on utilisera une implémentation d'un parcours en profondeur renvoyant la liste des points de ce cycle.

Ainsi, s'il existe un cycle semi-disjoint, on récupère le poids minimum parmi les points de ce cycle. Le poids est défini selon une fonction lié au degré. Et pour tous les points de ce cycle, on soustrait leur poids du poids minimum.

S'il n'existe pas de cycle semi-disjoint, on fait de même mais avec tous les points de l'ensemble V.

Une fois cela fait, on ajoute chaque point dont le poids est égal à 0 dans la liste résultat F ainsi que dans la pile STACK et on l'enlève de l'ensemble V.

Une fois l'ensemble V vide, on récupère le premier élément de la pile et on vérifie si en l'enlevant de la liste F, cette dernière est toujours un Feedback Vertex Set. Si oui, on peut l'enlever de la liste F.

#PseudoCode
Voici le pseudo code provenant directement de l'article Bafna-Berman-Fujito
```
Input: an undirected graph G = (V,E) with vertex weights w : V → Q+
Output: a feedback vertex set F
Initialize F = {u ∈ V : w(u)=0}, V = V − F. [i = 0]
Cleanup(G)
While V 6= ∅ do
   [i ← i + 1]
   If G contains a semidisjoint cycle C, then
      Let γ ← min{w(u) : u ∈ V (C)}.
      Set w(u) ← w(u) − γ, ∀u ∈ V (C).
      [Gi = C and wi(u) = γ, ∀u ∈ V (C)]
   Else [G is clean and contains no semidisjoint cycle]
      Let γ ← min{w(u)/(d(u) − 1) : u ∈ V }.
      Set w(u) ← w(u) − γ(d(u) − 1), ∀u ∈ V .
      [Gi = G and wi(u) = γ(d(u) − 1), ∀u ∈ V ]
   For each u ∈ V with w(u) = 0 do
      Remove u from V , add it to F, and push it onto STACK.
   Cleanup(G)
While STACK 6= ∅ do
   Let u ← pop(STACK).
   If F − {u} is an FVS in original G, then [u is redundant]
      Remove u from F.
Cleanup(G):
   While G contains a vertex of degree at most 1, remove it along with
      any incident edges.
```

