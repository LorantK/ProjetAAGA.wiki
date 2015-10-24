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


