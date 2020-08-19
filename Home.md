## Amélie Courtin							  





				                          Puissance 4
## Analyse:



### Descriptif: 

J'ai réaliser le jeu du puissance 4. <br>
Les règles du jeu sont les suivantes: <br>
Initialement, il y a une grille de 42 emplacements répartis en 6 lignes et 7 colonnes mais j'ai ajouté la possibilité de pouvoir jouer sur une grille qui peut comporter 4, 7 ou 20 colonnes et entre 4 et 20 lignes.
Les jetons sont de 2 couleurs/symboles différentes et il y a 2 joueurs.

### La partie:

Lorsque l'on démarre la vue console, on tombe sur un menu qui nous propose de lancer une partie ou de quitter, si on commence la partie les joueurs choisissent la taille de leur grille puis ils doivent entrer leur nom et un symbole ( R ou J ) leur sera attribué.
Ils jouerons ensuite chacun leur tour. 
Pour gagner la partie, il suffit d’être le premier à aligner 4 jetons de sa couleur horizontalement, verticalement et en diagonale.
Si lors d’une partie, la grille est remplie sans qu’il y est d’alignement de jetons, la partie est déclaré nulle.

#### UML : <br>

![alt tag](https://user-images.githubusercontent.com/22935657/90554441-27f60500-e196-11ea-9945-32b455a9a2e4.png)

Mon projet a été réalisé en respectant l’architecture MVC ( modèle, vue, contrôleur).Chaque classe du modèle a son contrôleur. <br>
Mes deux vues sont la vue console et la vue de l’interface graphique.
J’ai  bien utilisé la notion d'héritage ( un joueur hérite d’une personne ), j’ai aussi utilisé une HashMap pour stocker les coordonnées des jetons et une arrayList pour les joueurs.
 



#### Implémentation et robustesse: <br>

J’ai utilisé des exceptions pour vérifier chaque input du joueur ( pour vérifier qu’il n'entre pas une lettre quand on attend un chiffre par exemple) des if pour que le joueur place son jeton dans une colonne comprise entre 1 et 7 si la partie se joue avec une grille avec 7 colonne.
Lorsqu’une colonne est remplie, le joueur ne peut plus y placer de jeton et si toute la grille est remplie alors il y a un match nul.

### Documentation :
Manuel d'installation: Pour jouer à mon puissance 4 il suffit de télécharger le dossier contenant mon code sur mon GitHub (voir lien juste en dessous), de l'importer dans un workspace dans Eclipse puis de faire un "run" de la vue console ou de la vue GUI.
#### Bilan: <br>

Réaliser ce projet seule m’a permis de vraiment me poser les bonnes questions, de cibler clairement les points qui me posaient problème avant.
Je suis vraiment contente d’être arrivée à ce résultat même si ca a pris quelques années, je me sens plus à l’aise avec l’orienté objet et avec la maîtrise de java.
C’est en effet la première fois que je peux présenter un jeu fonctionnel et une interface graphique, malgrés tout j’aurais aimé avoir un peu plus de temps pour approfondir certain aspects, la règle du jeu supplémentaire, améliorer l’interface graphique, prendre le temps de faire des classes de test.




Lien Github:  https://github.com/AmelieC/Puissance4Java.git <br>
Lien Wiki: https://github.com/AmelieC/Puissance4Java/wiki/Home/_edit
