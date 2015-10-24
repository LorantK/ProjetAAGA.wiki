#Récupérer l'implémentation
Cet implémentation n'ayant besoin d'aucune librairie, il vous suffit simplement d'ajouter le JAR en tant que librairie dans vos projets !

# Executer l'algorithme sur l'ensemble de points fournis 
Avec la commande suivante, vous disposerez d'une interface graphique pouvant générer une liste de point aléatoires et appliquer l'algorithme dessus, afin de pouvoir tester.
```
ant run
```
# Exemple d'implémentation
Si vous voulez appeler l'algorithme dans vos projets, il suffit d'appeler la méthode statique calculFVS de la classe Evaluation et de lui passer en paramètre une ArrayList de Point, comme le montre ce bout de code : 
```java
   Evaluation.calculFVS(points);
```

#Documentation
Pour plus de précisions, veuillez consultez la javadoc dans le dossier docs