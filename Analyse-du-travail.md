# Structure du projet

Concernant la structure du projet, nous avons opté pour une arborescence regroupant les différents types de fichiers:

- bin : contient l'exécutable main´
- build : contient les fichiers .o servant d'intermédiaire dans la compilation.
- data : contient les fichiers csv en lien avec le projet. Il y a des sous-dossiers au nom de chaque ville où un grand prix se déroule.
- docs : contient la documentation du projet. Le README explique comment exécuter le code
- include : contient les fichiers .h nécessaire aux fichiers .c pour définir ou importer des librairies et fonctions
- src : contient les fichiers .c, noyaux du projet. Chaque fichier se consacre à une partie précise du code.

# Découpage en module

Dans le dossier `src` se trouve les fichiers suivants:

- car : regroupe toutes les fonctions manipulant une voiture
- display : gère l'affichage dans le terminal
- file_manager : permet de lire ou écrire dans un fichier csv
- main : code principal qui simule une phase d'un grand prix
- simulate : regroupe les différentes simulations possible
- utils : fichier de fonctions utilitaires qui aident le reste du code

# Plan des modules principaux

## Car.c

Les fonctions principales de `car.c` sont : generate_sector_times, gestion_points et find_overall_best_times.

1.  <u>generate_sector_times</u>

La fonction attribue à la voiture mise en paramètre un temps aléatoire entre min_time et max_time (ex: 25s et 45s) pour chaque secteur et additionne ces trois temps pour avoir le temps général. Une vérification des temps se fait pour savoir si la voiture a battu son meilleur temps actuel. La probabilité de faire un pit_stop se fait à ce moment car il se fait dans le 3e secteur.
Pour finir, la durée totale qu'a roulée la voiture est actualisée.

2.  <u>gestion_points</u>

Cette fonction permet d'attribuer les points aux voitures en fonction de leur classement. Il faut lire le fichier csv contenant ces points s'il ne s'agit pas de la première course afin de récupérer les points déjà attribués. Après cette lecture, chaque voiture se voit attribuer un nombre de point en fonction de leur placement à la fin de la course du dimanche. Un point bonus sera attribuée à la voiture avec le meilleur tour et s'il est dans le top 10 (course) ou top 8 (sprint).

3.  <u>find_overall_best_times</u>

Cette fonction attribue à une voiture imaginaire les meilleurs temps généraux pour chaque secteur et le tour complet ainsi que le numéro des voitures pour chaque temps.

## Display.c

Dans le fichier display.c, la fonction qui sera le plus utilisée est `display_practice_results`. Il s'agit de la fonction qui permet de visualiser les temps des voitures pour les séances d'essai/qualification et les dépassements lors de la course ou sprint. Après avoir créé l'en-tête, la fonction détermine le type de session pour afficher les valeurs pertinentes à la session simulée. La boucle `for` permet de créer chaque ligne du tableau et les conditions dans la boucle permette d'afficher l'état de la voiture (pit_stop, out).

## File_manager.c

Comme brièvement expliqué dans la section _découpage en module_, `file_manager.c` regroupe toutes les fonctions manipulant un fichier ou nom de fichier. Les fonctions principales sont : `save_session_results`, `combine_session_results` et `create_directories_from_csv_values`

1. <u>save_session_results</u>
   `save_session_results` enregistre les résultats finaux d'une session dans le fichier indiquer par le paramètre \*`file_name`\_, avec le même format que l'affichage terminal: un tableau reprenant les meilleurs scores de chaque voiture et deuxième partie indiquant les meilleurs temps généraux.

2. <u>combine_session_results</u>
   Cette fonction est utilisée pour stocker les meilleurs temps par secteurs et le meilleur temps général d'un même type de session. Par exemple, à la fin de la 3e session d'essaie, la fonction va récupérer les meilleurs temps de `esssai_1.csv`, `esssai_2.csv` et `esssai_3.csv` et comparer la section meilleur temps et ne retenir que le meilleur secteur 1 des trois essais, etc.

3. <u>create_directories_from_csv_values</u>

Grâce à cette fonction, il possible de créer tous les dossiers nécessaire au stockage des résultats des différents grands prix. A son exécution, elle récupère les noms des villes du fichier csv contenant la liste des grands prix de l'année et crée les différents noms en lien: `x_ville`. _x_ représente le numéro du grand prix et _ville_ le nom de la ville où se déroulera le week-end. Le code vérifie ensuite si ces noms de dossiers existent afin de ne pas créer des doublons.

## Main.c

Dans le fichier `main.c`, aucunes fonctions ne sont créées. Elles sont importées de différentes librairies (librairies existantes ou librairies crées à partir des autres fichiers `.c`.
Avant d'initialiser les voitures, il faut vérifier si la session peut être simulée. Les principales vérifications sont l'existences des fichiers précédents ou si le numéro indiqué est possible (<= 0 et > 3 sont impossible, sauf pour course car il y en a qu'une seule). Après toutes les vérifications et l'initialisation, le code détermine la session a simulé et exécutera la fonction adéquate.

## Simulate.c

Ce fichier contient les méthodes qui permettent les différentes simulations :

1. _<u>simulate_pit_stop</u>_ : 
Cette fonction est appelée quand une des voitures veut effectuer un pit stop. Le temps d'un pit stop est généré de manière aléatoire (entre 24 et 26 secondes). Seuls certains paramètres des voitures seront modifiés, comme le temps global que la voiture roule, le temps de son tour actuel et son nombre de pit stop déjà effectués.

2. _<u>simulate_sess</u>_ : 
La fonction `simulate_sess` permet de simuler une session qui est utilisée soit pour des essais, des qualifications ou bien la course. Elle utilise un tableau de voitures, un nombre total de tours, et un type de session (par exemple, "course" ou "essai"). Le code commence par créer un segment de mémoire partagée pour que les processus enfants puissent accéder et modifier les données des voitures. Les informations des voitures sont copiées dans ce segment. Pour chaque tour, un processus enfant est créé pour chaque voiture grâce à un fork. Chaque processus enfant gère un seul tour pour une voiture. Il effectue des tâches comme gérer les arrêts au stand et mettre à jour les données dans la mémoire partagée. Une fois son travail terminé, le processus enfant se termine. Le processus parent attend ensuite la fin de tous les processus enfants. Il récupère les données des voitures depuis la mémoire partagée et met à jour le tableau initial. Les résultats et les meilleurs temps sont affichés après chaque tour. À la fin de la session, la mémoire partagée est détachée et libérée. Cela garantit que les ressources sont correctement nettoyées. Ce code simule efficacement une session où chaque voiture peut agir indépendamment, mais les données sont centralisées pour une analyse globale.

3. _<u>simulate_qualification</u>_ : 
La fonction `simulate_qualification` simule une session de qualifications en fonction du numéro de session, du type de session, et du lieu de l'événement. Elle détermine combien de voitures participent et combien sont éliminées, ajuste la durée de la session et le fichier de résultats en fonction du type de session ("shootout" ou normal). Si ce n'est pas la première session, les voitures déjà éliminées sont chargées. Un tableau des voitures éligibles est créé, et le nombre de tours est estimé selon la durée. La simulation est réalisée avec simulate_sess. Après la session, les voitures sont triées, les résultats sont sauvegardés, et les voitures éliminées sont identifiées et enregistrées. Les ressources allouées sont libérées à la fin.

4. _<u>simulate_course</u>_ : 
La fonction `simulate_course` simule une session de course pour un événement. Elle ajuste la distance de la course et le chemin du fichier de classement en fonction du type de session (course normale ou "sprint"). Le fichier de classement est utilisé pour lire la grille de départ, qui est ensuite affichée.

La course démarre après une brève pause, et le nombre total de tours est calculé en fonction de la ville et de la distance. La simulation de la session est réalisée avec `simulate_sess`. À la fin, les résultats sont sauvegardés, les points des voitures sont calculés et affichés, et les ressources allouées pour le fichier de classement sont libérées.

## Utils.c
