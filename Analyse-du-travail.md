# Structure du projet

Concernant la structure du projet, nous avons opté pour une arborescence regroupant les différents types de fichiers :

- bin : contient l'exécutable `main`
- build : contient les fichiers .o servant d'intermédiaire dans la compilation.
- data : contient les fichiers csv en lien avec le projet. Il y a des sous-dossiers au nom de chaque ville où un grand prix se déroule.
- docs : contient la documentation du projet. Le README explique comment exécuter le code.
- include : contient les fichiers .h nécessaires aux fichiers .c pour définir ou importer des librairies et fonctions.
- src : contient les fichiers .c, noyaux du projet. Chaque fichier se consacre à une partie précise du code.

# Découpage en modules

Dans le dossier `src` se trouvent les fichiers suivants :

- car : regroupe toutes les fonctions manipulant une voiture.
- display : gère l'affichage dans le terminal.
- file_manager : permet de lire ou écrire dans un fichier csv.
- main : code principal qui simule une phase d'un grand prix.
- semaphore : concerne les sémaphores et la mémoire partagée.
- simulate : regroupe les différentes simulations possibles.
- utils : fichier de fonctions utilitaires qui aident le reste du code.

# Plan des modules principaux

## Car.c

Les fonctions principales de `car.c` sont : `generate_sector_times`, `gestion_points` et `find_overall_best_times`.

1.  <u>generate_sector_times</u>

La fonction attribue à la voiture mise en paramètre un temps aléatoire entre `min_time` et `max_time` (ex: 25s et 45s) pour chaque secteur et additionne ces trois temps pour obtenir le temps général. Une vérification des temps se fait pour savoir si la voiture a battu son meilleur temps actuel. La probabilité de faire un pit-stop se fait à ce moment car il se fait dans le 3e secteur.
Pour finir, la durée totale qu'a roulée la voiture est actualisée.

2.  <u>gestion_points</u>

Cette fonction permet d'attribuer les points aux voitures en fonction de leur classement. Il faut lire le fichier csv contenant ces points s'il ne s'agit pas de la première course afin de récupérer les points déjà attribués. Après cette lecture, chaque voiture se voit attribuer un nombre de points en fonction de son placement à la fin de la course du dimanche. Un point bonus sera attribué à la voiture avec le meilleur tour s'il est dans le top 10 (course) ou top 8 (sprint).

3.  <u>find_overall_best_times</u>

Cette fonction attribue à une voiture imaginaire les meilleurs temps généraux pour chaque secteur et le tour complet ainsi que le numéro des voitures pour chaque temps.

## Display.c

Dans le fichier `display.c`, la fonction qui sera le plus utilisée est `display_practice_results`. Il s'agit de la fonction qui permet de visualiser les temps des voitures pour les séances d'essai/qualification et les dépassements lors de la course ou sprint. Après avoir créé l'en-tête, la fonction détermine le type de session pour afficher les valeurs pertinentes à la session simulée. La boucle `for` permet de créer chaque ligne du tableau et les conditions dans la boucle permettent d'afficher l'état de la voiture (pit-stop, out).

## File_manager.c

Comme brièvement expliqué dans la section _découpage en modules_, `file_manager.c` regroupe toutes les fonctions manipulant un fichier ou nom de fichier. Les fonctions principales sont : `save_session_results`, `combine_session_results` et `create_directories_from_csv_values`.

1. <u>save_session_results</u>
   `save_session_results` enregistre les résultats finaux d'une session dans le fichier indiqué par le paramètre `file_name`, avec le même format que l'affichage terminal : un tableau reprenant les meilleurs scores de chaque voiture et une deuxième partie indiquant les meilleurs temps généraux.

2. <u>combine_session_results</u>
   Cette fonction est utilisée pour stocker les meilleurs temps par secteurs et le meilleur temps général d'un même type de session. Par exemple, à la fin de la 3e session d'essai, la fonction va récupérer les meilleurs temps de `essai_1.csv`, `essai_2.csv` et `essai_3.csv` et comparer la section meilleur temps et ne retenir que le meilleur secteur 1 des trois essais, etc.

3. <u>create_directories_from_csv_values</u>

Grâce à cette fonction, il est possible de créer tous les dossiers nécessaires au stockage des résultats des différents grands prix. À son exécution, elle récupère les noms des villes du fichier csv contenant la liste des grands prix de l'année et crée les différents noms en lien : `x_ville`. _x_ représente le numéro du grand prix et _ville_ le nom de la ville où se déroulera le week-end. Le code vérifie ensuite si ces noms de dossiers existent afin de ne pas créer de doublons.

## Main.c

Dans le fichier `main.c`, aucune fonction n'est créée. Elles sont importées de différentes librairies (librairies existantes ou librairies créées à partir des autres fichiers `.c`).
Avant d'initialiser les voitures, il faut vérifier si la session peut être simulée. Les principales vérifications sont l'existence des fichiers précédents ou si le numéro indiqué est possible (<= 0 et > 3 sont impossibles, sauf pour la course car il y en a qu'une seule). Après toutes les vérifications et l'initialisation, le code détermine la session à simuler et exécutera la fonction adéquate.

## Semaphore.c

On y retrouve tout ce qui touche aux sémaphores et à la mémoire partagée.

## Simulate.c

Ce fichier contient les méthodes qui permettent les différentes simulations :

1. <u>simulate_pit_stop</u>
2. <u>simulate_sess</u>
3. <u>simulate_qualification</u>
4. <u>simulate_course</u>

## Utils.c
