# Projet Blackjack - Documentation (v2.0)

## Objectif Principal
L’objectif de ce projet est de développer un jeu de Blackjack multijoueur robuste en Python, utilisant la bibliothèque **Tkinter** pour l'interface graphique. Le jeu permet à deux joueurs de s’affronter contre un croupier (IA), tout en intégrant une gestion avancée des données (persistance des scores, historique des parties et statistiques) et une interface visuelle basée sur des images de cartes réelles.

## Fonctionnalités Principales

### Mécaniques de Jeu
*   **Mode Multijoueur Local :** Deux joueurs s'affrontent tour à tour contre le croupier sur la même interface.
*   **Croupier Automatique :** Respecte les règles classiques (tire jusqu'à 17, s'arrête au-delà).
*   **Système de Mise Avancé :** Gestion du solde des joueurs avec vérification des fonds disponibles.
*   **Règles du Blackjack :**
    *   Gestion de la valeur de l'As (1 ou 11).
    *   Paiement du Blackjack naturel à 3:2.
    *   Gestion des égalités (Push).

### Interface Graphique (GUI)
*   **Rendu Visuel :** Affichage des cartes via des fichiers images (`.jpg`) situés dans un dossier `images/`.
*   **Design Personnalisé :** Thème visuel type "Table de Casino" (Fond vert foncé `#0b3d0b`, accents dorés `#D4AF37`).
*   **Contrôles Intuitifs :** Boutons dynamiques (Tirer, Rester, Rejouer, Scores, Quitter) qui s'activent/désactivent selon l'état du jeu.

### Gestion des Données (Nouveau v2.0)
*   **Persistance des Scores :** Sauvegarde automatique ou manuelle des parties dans un fichier JSON (`scores.json`).
*   **Gestionnaire de Scores (ScoreManager) :**
    *   Utilisation d'UUID pour garantir l'unicité des enregistrements.
    *   Suivi des soldes entre les sessions.
*   **Import / Export :** Possibilité d'exporter l'historique en JSON ou d'importer des parties d'une autre machine.
*   **Statistiques Détaillées :** Visualisation via un tableau (Treeview) incluant : dates, résultats par joueur, scores et soldes finaux.

## Structure du Projet

Le projet est divisé en plusieurs modules pour assurer une maintenance facile (MVC pattern) :

*   `main.py` : Point d'entrée de l'application. Initialise la boucle principale Tkinter.
*   `gui.py` : Gère l'interface graphique, le chargement des images, les événements boutons et les fenêtres pop-up (mises, historique).
*   `blackjack.py` : Contrôleur principal du jeu. Gère le paquet de cartes, la distribution et l'arbitrage des règles.
*   `player.py` : Modèle représentant un joueur (main, solde, calcul du score).
*   `dealer.py` : Modèle représentant le croupier (logique spécifique de tirage).
*   `score_manager.py` : Gère les opérations I/O (Lecture/Écriture JSON), le calcul des statistiques et l'intégrité des données.

## Scénario d’utilisation (Workflow)

1.  **Lancement & Importation :**
    Au démarrage, l'application demande à l'utilisateur s'il souhaite importer un fichier d'historique existant (`scores.json`). Si oui, les soldes précédents des joueurs sont restaurés.

2.  **Phase de Mise :**
    Une fenêtre de dialogue s'ouvre. Les deux joueurs saisissent leurs mises respectives. Le système vérifie si les soldes sont suffisants.

3.  **Déroulement de la Manche :**
    *   Les cartes sont distribuées visuellement.
    *   **Joueur 1** joue (Tirer ou Rester). S'il dépasse 21, il perd immédiatement (Bust).
    *   **Joueur 2** joue son tour.
    *   **Le Croupier** révèle sa carte cachée et joue selon ses règles.

4.  **Résultats & Sauvegarde :**
    *   Les résultats s'affichent (Gagné, Perdu, Blackjack, Égalité).
    *   Les soldes sont mis à jour instantanément.
    *   Une boîte de dialogue propose d'enregistrer les scores de cette manche spécifique dans l'historique.

5.  **Consultation des Scores :**
    À tout moment (entre les manches), les joueurs peuvent cliquer sur "Scores" pour voir l'historique complet, les statistiques de victoires/défaites, et exporter les données.

---
*Dernière mise à jour : v2.0 - Intégration du ScoreManager et des assets graphiques.*