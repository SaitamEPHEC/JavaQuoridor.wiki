Composition du groupe : 
Chellé Adrien
Gassmann Mathias
Riat Nicky

Description du cahier des charges : 
Création du jeu "Quoridor" en java
Implémentation d'un mode de jeu originel, ainsi que d'un mode de jeu avec des règles différentes
(mode de jeu personnalisé)
Implémentation d'un mode de jeu en ligne (jeu en tour par tour)
potentiellement un historique des coups afin de revenir en arriere 
voir si on fait egalement un mode de jeu a 4 joueur


URL du repository github : 

Wiki du github (a mettre dans le git et non pas sur le devoir) : 

Quoridor

Compositon : 
Chellé Adrien
Gassmann Mathias
Riat Nicky

Règles du jeu :
Quoridor est joué sur un plateau de 81 tuiles carrées (9x9). Chaque joueur y est représenté par un pion 
qui part de la tuile centrale du côté du plateau situé face à lui (dans un jeu à  deux, les joueurs se font 
face). L'objectif est d'être le premier joueur à atteindre n'importe laquelle des neufs tuiles situèes sur 
le bord opposé du plateau.
Le jeu Quoridor comporte aussi vingt murs. Ce sont des plaquette de bois longues de deux tuiles qui 
peuvent être placées dans l'interstice entre les tuiles. les murs restreignent le déplacement de tous les 
pions, qui doivent les contourner. Les murs sont distribués également entre les joueurs au début de la 
partie ; une fois placés sur le plateau, ils ne peuvent plus être retirés ni bougés de la partie. Quand 
vient son tour de jouer, un joueur peut choisir soit de déplacer son pion, soit (si possible) de placer un 
mur. Les pions peuvent être déplacés d'une tuile à une tuile adjacente, mais pas en diagonale. Si un pion 
est situé sur une tuile dont une tuile voisine comporte elle-même un autre pion, alors le premier pion
peut sauter au-dessus du second pion. Si la tuile qui pourrait recevoir ainsi un pion sauteur est occupée 
par un troisième pion, ou si un mur empêche d'accéder à cette tuile, alors le pion sauteur peut être posé 
sur n'importe quelle autre tuile adjacente au pion sauté. Les règles du jeu sont mal définies en ce qui
concerne les bords du plateau.
Les murs sont plaçables entre deux paires de tuiles. Ils ne peuvent se chevaucher. Ils ne doivent pas non
plus interdire l'accès aux ligens d'arrivées des pions adverses.
(source : https://fr.wikipedia.org/wiki/Quoridor)

Mode de jeu personnalisé :
Nous voulons implémenter 2 modes de jeu, un mode "classqiue" et un mode "personnalisé", l'utilisateur hôte
ayant le choix du type de mode en début de partie.
Nous voulons ajouter des cases bonus au jeu ; si un joueur atteint cette case une récompense aléatoire lui 
sera attribué. Par exemple, la possibilité de placer 2 murs, ou bien placer un mur qui disparaitra au bout 
de 3 tours, ou bien de placer un mur qui change de sens a chaque tour, d'autes idées sont potentiellement 
à venir. 

Historique des coups :
Nous voulons ajouter un historique des coups (peut être uniquement au mode classique) afin de pouvoir
revenir en arrière si les joueurs le désirent.

Le wiki sera mis à jour au fur et à mesure avec les différentes étapes de la programmation.

 