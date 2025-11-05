# Bienvenue à MA-24-Projet-ARDA_LEO wiki!
## **Objectif Principal**
L’objectif de notre projet est de développer un jeu de Blackjack (21) en Python, avec une interface graphique (GUI) réalisée à l’aide de Tkinter.
Ce projet nous permet de combiner la logique du jeu avec la conception d’une interface interactive et ergonomique, afin d’offrir une expérience plus visuelle et intuitive à l’utilisateur.

## Fonctionnalités
### Le jeu comportera les fonctionnalités suivantes :
* Distribution automatique des cartes entre les joueurs et le croupier.
* Système de mise : le joueur dispose d’un solde initial et choisit le montant à parier à chaque partie.
* Interface graphique intuitive avec boutons pour les actions principales (Tirer / Rester / Rejouer).
* Comportement automatique du croupier : il tire des cartes jusqu’à atteindre 17 points ou plus.
* Calcul automatique du score, avec gestion spéciale de l’As (1 ou 11).
* Détermination du gagnant selon les règles du Blackjack (le plus proche de 21 sans dépasser).
* Affichage visuel des cartes, du score et du solde du joueur.
* Historique simple des parties (optionnel), avec nombre de victoires, défaites et égalités.

# Scénario d’utilisation
L’utilisateur lance l’application et voit une fenêtre Tkinter avec un design simple et clair.
Il commence avec un certain solde et peut définir sa mise avant chaque partie.
En cliquant sur le bouton “Tirer”, il reçoit une nouvelle carte ; en cliquant sur “Rester”, le tour passe au croupier.
Le jeu affiche ensuite le résultat (victoire, défaite ou égalité) et met à jour le solde.
L’utilisateur peut ensuite choisir de rejouer ou de quitter l’application.

## Exemple de déroulement :
1. L’utilisateur ouvre le jeu et saisit sa mise.
1. Les cartes sont affichées à l’écran : deux pour le joueur, une visible pour le croupier.
1. Le joueur choisit “Tirer” ou “Rester”.
1. Le croupier joue automatiquement.
1. Le résultat s’affiche (avec mise à jour du solde).