![Gulp](http://www.tettori.net/wp-content/uploads/2014/08/gulp.png)

# GulpJS

## A quoi ça sert ?

GulpJS permet d'automatiser différentes taches.

## Pré-requis :

* [NodeJS](http://nodejs.org)
* [Npm](https://www.npmjs.org/) (Gestionnaire de paquets de Node)

## Installation

[Voir une vidéo pour comprendre l'utilisation de GulpJS (FR)](http://www.grafikart.fr/tutoriels/html-css/gulp-js-490)

Dans un premier temps vous devez installer la ligne de commande en global pour ça tapez :

```shell
npm install -g gulp
```

Dans un deuxième temps, vous devez installer les modules 'node' nécessaires au bon fonctionnement des différentes tâche définis dans le fichier gulpfile.js.

Donc placez vous dans le dossier du projet et tapez :

```shell
npm install
```

Après ça Gulp est enfin prêt à être utiliser.

## Utilisation

Voici la liste des commandes disponibles :


``` shell
gulp --livereload
```
> Permet de lancer la tache 'watch' ce qui permet d'écouter tout changement sur les fichiers scss et js et de les compiler. Les changements sont mis a jour via le service LiveReload qui lance un serveur sur le port 4000 de votre ordinateur. 


***


``` shell
gulp styles
```
> Compile les fichiers scss 


***

``` shell
gulp images
```
> Optimise les images


***

``` shell
gulp url
```
> Lance chrome sur 127.0.0.1:4000


***

``` shell
gulp server
```
> Instancie un server LiveReload sur le port 4000


***

``` shell
gulp dist
```
> Minifie, concatène tout les fichiers css / js et optimise toutes les images et créer un dossier 'dist' pret à la mise en production dans le dossier public.

