![Gulp](http://julienrenaux.fr/wp-content/uploads/2014/05/gulp-860x200.png)

# GulpJS

## A quoi ça sert ?

GulpJS est un automatiser de tâche, dans notre cas il permet de compiler le CoffeeScript automatiquement.

## Pré-requis :

* [NodeJS](http://nodejs.org)
* [Npm](https://www.npmjs.org/) (Est installé normalement avec NodeJS)

## Installation

[Voir une vidéo pour comprendre l'utilisation de GulpJS (FR)](http://www.grafikart.fr/tutoriels/html-css/gulp-js-490)

Dans un premier temps vous devez installer la ligne de commande en global pour ça tapez :

```shell
npm install -g gulp
```

Dans un deuxième temps, vous devez installer les modules 'node' nécessaires pour compiler le CoffeeScript etc.
Donc placez vous dans le dossier du projet et tapez :

```shell
npm install
```

Après ça Gulp est enfin prêt à être utiliser.

## Utilisation

Voici la liste des commandes disponibles :

```
gulp watch
```
> Permet d'écouter les fichiers, et compile automatiquement tous les fichiers (**Il ne faut pas fermer le terminal mais le laisser tourner, car il y a une tâche de fond qui permet d'écouter et d'exécuter les fonctions.**)

```
gulp scss
```
> Compile les fichiers scss 

```shell
gulp scssadmin
```
> Compile les fichiers scss du panel Admin

```
gulp javascripts
```
> Minimifie les fichiers JS

```
gulp images
```
> Optimise les images

