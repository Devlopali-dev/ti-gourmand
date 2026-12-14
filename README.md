# Ti Gourmand 🍌🥭

Jeu de labyrinthe façon « mange-pastilles » aux couleurs de La Réunion : 19 niveaux, un fruit péi par niveau (de la banane au takamaka), et quatre décors (lagon, champs de canne, volcan, cirques la nuit).

## Comment jouer

- Ouvre `index.html` dans un navigateur (aucune installation nécessaire).
- Déplace Ti Gourmand avec les **flèches du clavier** (ou ZQSD), en glissant le doigt sur mobile, ou avec la croix tactile à l’écran.
- Mange toutes les pastilles pour passer au niveau suivant.
- Le **fruit du niveau** est une super-pastille : il fait fuir les fantômes pendant quelques secondes, et tu peux alors les manger.
- Un **fruit géant** (points ×3) apparaît deux fois par niveau : attrape-le vite !

## Déploiement

C'est un **site statique** : un seul fichier `index.html`, sans dépendance ni étape de build.

Sur **Coolify** :
1. Nouvelle ressource → Application → ce dépôt GitHub, branche `main`.
2. Build pack : **Static** (ou **Nixpacks**, qui détecte un site statique).
3. Dossier de publication : `/` (racine du dépôt).
4. Ajoute ton domaine puis déploie.
