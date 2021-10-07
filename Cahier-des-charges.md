# Cahier des charges

# Cahier des charges

# Contexte 
Dans le cadre du cours de développement web du 1er semestre de la 3ème année à la HE-ARC, nous développons une application web.

## Description
L’idée est d’ajouter des lieux qu’on souhaite visiter ou qu’on a visités. 
On peut ajouter des informations à propos du lieu 
(éventuellement lien avec Google maps), ainsi que des photos.

On souhaiterait implémenter un système de login et d’amis afin de 
partager (et rendre privé) l’accès à nos données (en particulier les photos).

## Objectifs
L'objectif du projet est de créer une application web en utilisant le framework PHP Laravel implémentant les fonctions principales listées ci-dessous. Le but final du projet est d'avoir une application déployée et utilisable par tout le monde.

## Fonctions principales
### Jeu
1. Jeu solo en local;
1. Système de survie;
1. Système de score;
1. Style de jeu : First-Person Shooter (FPS).
### Personnage
1. Personnage basique (humanoïde);
1. Déplacement 360° (avancer/reculer/gauche/droite);
1. Barre de vie;
1. Attaque avec une arme;
1. Possibilité de recharger l'arme.
### Map
1. Dans un premier temps, création d'une map avec différentes salles qui sont séparées par des couloirs.
### Armes
1. Dans un premier temps, possibilité d'avoir qu'une arme;
1. Munition limitée;
1. Animation de l'arme.
### Ennemies
1. Ennemie de type zombie;
1. Etat en attente (idle);
1. Attaque lorsque le joueur entre dans zone de détection (hitbox).
### Objets
1. Munition;
1. Vie;
1. Score.
### Sons
1. Musique d'accueil;
1. Musique en fonction du niveau;
1. Bruitages (Tir, mort, rechargement, etc.);
### Interface
1. Menu d'accueil;
1. Choix du niveau;
1. Crédits;
1. Didacticiel.

## Fonctions secondaires
Voici une liste de possibles améliorations du projet en fonction du temps restant :
### Jeu
1. Système de ranking (classement/score);
1. Jouable à la manette;
1. Système de checkpoint.
### Personnage
1. Ajout de mouvements supplémentaires (Saut, s'accroupir, etc.).
### Armes
1. Armes différentes;
1. Système de dégâts en fonction de l'arme;
1. Animation en fonction de l'arme;
1. Attaque au corps-à-corps (CaC).
### Objets
1. Invincibilité;
1. Dégâts de l'arme augmenté;
1. Grenade.
### Ennemies
1. Différents types d'ennemies avec différents aspects et comportements.
### Map
1. Ajout de niveaux supplémentaires;
1. Ajout de décor;
1. Ajout de différents thèmes accessible via des portails (Par ex. Première salle dans une maison puis la seconde salle dans une forêt);
1. Piège à éviter (Par ex. un obstacle à enjamber);
1. Interaction avec le décor.
### Interface
1. Menu pause;
1. Gestion des touches.

## Points chauds
Voici une liste des points chaud du projet :
1. Prise en main du moteur Unity;
1. Gestion des animations;
1. Gestion des collisions;