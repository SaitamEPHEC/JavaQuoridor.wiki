Wiki du github : 

Quoridor

Compositon : 
Chellé Adrien
Gassmann Mathias
Riat Nicky

**Cahier des charges :**
 
Dans le cadre du cours de développement informatique avancé, il nous a été demandé de réaliser un programme en java. Nous avons décidé de réaliser le jeu de société “Quoridor”.
L’application comprend un affichage console, une interface graphique, un mode de jeu multijoueur en ligne.

**Descriptif :**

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

**Version finale du diagramme UML du modèle : **

https://cdn.discordapp.com/attachments/447393812336345099/525704177796644866/UML-Quoridor.jpg

**Mode d'emploi pour installer et utiliser l'application : **

Extraire le fichier Quoridor.jar et l'exécuter ensuite.