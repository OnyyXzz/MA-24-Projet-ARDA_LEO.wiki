# Bienvenue à MA-24-Projet-ARDA_LEO wiki!
## **Objectif Principal**
L’objectif de notre projet est de développer un jeu de Blackjack multijoueur en Python, avec une interface graphique (GUI) réalisée à l’aide de Tkinter.
Le jeu permet à deux joueurs de s’affronter contre un croupier contrôlé par l’ordinateur, dans une version fidèle et interactive du célèbre jeu de casino.
Ce projet vise à combiner la logique du Blackjack avec la conception d’une interface conviviale et dynamique.

## Fonctionnalités
### Le jeu comportera les fonctionnalités suivantes :
* Distribution automatique des cartes entre les deux joueurs et le croupier.
* Système de mise : chaque joueur dispose d’un solde initial et choisit le montant de sa mise avant chaque partie.
* Mode multijoueur local : les deux joueurs jouent à tour de rôle sur la même interface.
* Interface graphique intuitive : boutons pour les actions principales (Tirer, Rester, Rejouer).
* Croupier automatique (ordinateur) : il tire des cartes jusqu’à atteindre 17 points ou plus, selon les règles traditionnelles.
* Calcul automatique du score, avec gestion spéciale de l’As (1 ou 11).
* Détermination du gagnant pour chaque joueur, en comparant leur score avec celui du croupier.
* Affichage visuel des cartes, des scores et du solde de chaque joueur.
* Historique simple des parties (optionnel) : nombre de victoires, défaites et égalités pour chaque joueur.

# Scénario d’utilisation
Au lancement du programme, une fenêtre Tkinter s’ouvre avec une interface simple et claire.
Chaque joueur saisit sa mise de départ, puis le jeu distribue deux cartes à chaque joueur et deux au croupier (dont une visible).
Les joueurs jouent à tour de rôle :
* Le Joueur 1 choisit de Tirer ou Rester.
* Ensuite, le Joueur 2 fait de même.

Une fois que les deux joueurs ont terminé, le croupier (ordinateur) révèle sa carte cachée et tire automatiquement jusqu’à atteindre 17 points ou plus.
Le jeu affiche alors les résultats :
* Le score de chaque joueur,
* Les gagnants,
* Et la mise à jour des soldes.
Les joueurs peuvent ensuite choisir de rejouer une nouvelle partie ou de quitter le jeu.

## Exemple de déroulement :
1. Les deux joueurs entrent leur mise.
1. Les cartes sont distribuées et affichées à l’écran.
1. Joueur 1 choisit Tirer ou Rester.
1. Joueur 2 fait la même chose.
1. Le croupier joue automatiquement.
1. Les résultats s’affichent pour les deux joueurs.