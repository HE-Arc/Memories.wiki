# Description général
Le but du projet est de réaliser une application web avec les spécifications suivantes :

* Framework Laravel;
* Gestion de memories;
* Gestion d'utilisateur;
* Gestion de carte géographique.

# Fonctionnalités principales

## Framework Laravel

Réaliser une application web avec le framework Laravel et VueJS.

## Gestion de memories

### Création

Lors de la création, chaque memory est identifier par :
- un nom;
- une date de visite;
- un lieu géographique;
- un utilisateur (créateur).

Chaque memory peut contenir :
- Une liste de photos;
- Une description effectué via un éditeur (par exemple via Vue2Editor).

![image](https://user-images.githubusercontent.com/91072148/138069738-46fa3d18-eade-4fc4-b48c-1c85f9193961.png)


### Modification

Uniquement les memories de l'utilisteur sont modifiable (nom, lieu, photos, ...).

### Suppression

Uniquement les memories de l'utilisteur sont supprimable.

### Visualisation

Lien de la maquette Figma : https://www.figma.com/file/rOBeTBbpVUWztsp8gLBjHy/Design-Memories?node-id=0%3A1

- La page memories permet de voir la liste de nos memories;
![image](https://user-images.githubusercontent.com/91072148/138069833-3212016d-1608-482f-bfd3-8a575d907831.png)


- En cliquant sur un memory nous pouvons le visualiser de 2 façons:
  - Version "blog" avec un slideshow
![image](https://user-images.githubusercontent.com/91072148/138069630-e979ef3e-4db8-4eb3-ac32-a82d2639c50b.png)


  - Version album photo

![image](https://user-images.githubusercontent.com/91072148/138069497-7d3c9575-8188-47a9-88a8-dc3a6fbd9b38.png)



## Gestion des utilisteurs

### Création de compte

Les informations suivante doivent être indiquer lors de la création du compte :
- nom d'utilisteur (unique);
- prénom;
- nom;
- mot de passe. 

### Ajout d'utilisteurs

Pour ajouter un ami :
- il  est  possible d'envoyer une demande à un utilisateur via son pseudo;
- il n'est pas possible d'envoyer de demande à un pseudo inexistant;
- il n'est pas possible d'envoyer de demande si on est déjà ami avec la personne;
- il n'est pas possible d'envoyer de demande si une demande a déjà été envoyé;

### Visualisation d'amis

Une page de visualisation d'amis permet :

- lister tous les amis;
- supprimer un ami dans la liste;
- accepter/refuser une demande d'ami.


## Gestion de carte géographique

Le site intègre une carte (par exemple open street map):
- la carte permet de visualiser la liste de nos memories;
- en cliquant sur un marker, on voit le nom du memories, et la date de visite;


# Fonctionnalités secondaires

## Gestion de memories

Ajout des fonctionnalitées :
- possibilité de visualiser les memories des autres utilisteurs en cliquant sur leur profil dans la liste d'amis.
- Possibilité de mettre nos memories en droit d'accès public, privé, ami seulement;
- Ajouter des amis avec qui on a visité le memory;
- Rechercher des memories en fonction d'un lieu (par exemple écrire 2300 La Chaux-de-Fonds dans une barre de recherche).

## Gestion des utilisteurs
- Ajouter des notification (par exemple une pastile rouge lors d'une demande d'ami).

## Gestion de carte géographique
- Ajouter un bouton permettant d'afficher les memories autours de nous;
- Lors d'un clique sur le marker, ajouter la possibilité d'ouvrir le memory en question.


![image](https://user-images.githubusercontent.com/91072148/138068890-de461f41-a543-481c-a5d1-95383859ffd3.png)
