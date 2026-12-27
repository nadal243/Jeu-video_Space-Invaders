# Jeu video - Space Invaders

Une reproduction minimaliste de Space Invaders, developpee en langage C avec la bibliotheque graphique X11.

## Apercu

Le jeu affiche un vaisseau pilote par le joueur et quinze aliens disposes sur trois lignes. Les vaisseaux sont representes par des sprites construits a partir de matrices de 0 et de 1.

## Fonctionnalites

- Affichage graphique d'un vaisseau et de trois types d'alien
- Affichage de plusieurs couleurs pour les personnages
- Deplacement du vaisseau vers la gauche et la droite
- Deplacement automatique des aliens entre les deux bords
- Gestion des evenements clavier avec X11
- Affichage de fond etoile genere aleatoirement

## Controles

| Touche | Action |
| --- | --- |
| Fleche gauche | Deplacer le vaisseau vers la gauche |
| Fleche droite | Deplacer le vaisseau vers la droite |
| Espace | Touche disponible pour l'ajout d'un tir |
| Echap | Quitter le jeu |

## Prerequis

- Linux avec un serveur graphique compatible X11
- Un compilateur C, tel que GCC
- Les bibliotheques de developpement X11

Sous Debian ou Ubuntu, les dependances peuvent etre installees avec :

```bash
sudo apt update
sudo apt install build-essential libx11-dev
```

## Compilation

Depuis la racine du projet :

```bash
make
```

Cette commande compile les fichiers `main.c`, `affichage.c` et `alien.c`, puis produit l'executable `space`.

La compilation peut aussi etre lancee directement avec GCC :

```bash
gcc main.c affichage.c alien.c -o space -lX11
```

## Execution

Avec le serveur graphique actif :

```bash
./space
```

La fenetre peut etre fermee avec la touche **Echap** ou avec le bouton de fermeture de la fenetre.

Pour supprimer l'executable :

```bash
make clean
```

## Structure du projet

```text
.
├── main.c        # Initialisation du jeu, sprites et boucle principale
├── affichage.c   # Implementation de l'affichage X11
├── affichage.h   # Types et fonctions publiques d'affichage
├── alien.c       # Deplacement et affichage des aliens
├── alien.h       # Structure et fonctions des aliens
├── makefile      # Compilation et nettoyage du projet
└── README.md
```

## Fonctionnement

Le fichier `main.c` cree le vaisseau, initialise quinze aliens et lance la boucle principale. Chaque alien possede une position, une couleur, un compteur de deplacement et un pointeur vers son sprite.

La fonction `miseAJourAffichage()` copie l'image dans la fenetre, traite les touches pressees et gere la temporisation de l'affichage. La fonction `afficheSprite()` dessine chaque pixel actif d'un sprite avec une taille multipliee par quatre.

## Etat actuel

Cette version contient le mouvement du vaisseau, le mouvement des aliens et l'affichage graphique. Le tir, les collisions, les projectiles, les scores et les niveaux ne sont pas encore implementes dans la boucle principale.
