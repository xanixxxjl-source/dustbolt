# Dustbolt

![Dustbolt](cover.png)

Jeu de survie à la troisième personne : on pilote un robot araignée dont la tourelle tire seule sur des hordes d'insectes mécaniques, à travers trois cartes, Vestiges, Caldeira et Éclipse.

## ▶ Jouer

**[Jouer dans le navigateur](https://xanixxxjl-source.github.io/dustbolt/)**

- Sur ordinateur, avec clavier et souris, dans Chrome, Edge ou Firefox récent (WebGL 2).
- Le jeu pèse environ 51 Mo (musiques comprises) : le premier chargement prend quelques secondes.
- La progression est enregistrée dans le navigateur.

## Commandes

| Action | Touche |
| --- | --- |
| Se déplacer | ZQSD, WASD ou flèches |
| Regarder | Souris (clic pour capturer le curseur) · Molette : distance · C : épaule |
| Sauter (double saut possible) | Espace |
| Ouvrir un coffre, activer un site | E |
| Constellation et statistiques | T |
| Carte | M |
| Choix de carte · spécialisation | 1, 2, 3 · 1 à 4 |
| Relancer les cartes | R (3 fois par partie) |
| Changer de musique | N |
| Pause | Échap ou P |
| Plein écran · son | F · V |

## Technique

Three.js (WebGL 2) et shaders GLSL, compilés en un seul fichier `index.html` autonome, qui fonctionne aussi hors ligne : on peut le télécharger et l'ouvrir directement.
