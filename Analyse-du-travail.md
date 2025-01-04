# Structure du projet

Concernant la structure du projet, nous avons opté pour une arborescence regroupant les différents types de fichiers:

- bin : contient l'exécutable main´
- build : contient les fichiers .o servant d'intermédiaires dans la compilation.
- data : contient les fichiers csv en lien avec le projet. Il y a des sous-dossiers au nom de chaque ville où un grand prix se déroule.
- docs : contient la documentation du projet. Le fichier README explique comment exécuter le code
- include : contient les fichiers .h nécessaire aux fichiers .c pour définir ou importer des librairies et fonctions
- src : contient les fichiers .c, noyaux du projet. Chaque fichier est dédié à une partie précise du code.

# Structure fichier CSV

Les fichiers `CSV` crées pour chaque simulation contient 2 parties principales:

- Un tableau regroupant les meilleurs temps pour chaque secteur de chaque voiture ainsi que son meilleur temps d'un tour de piste.

- Un résumé comprenant le meilleur temps général de chaque secteur ainsi que la voiture detenant ce temps et le meilleur temps général pour un tour de circuit complet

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

Ce fichier contient les fonctions qui concernent la gestion des sémaphores et l'initialisation des voitures. Pour la gestion des sémaphores, on utilise l'algorithme de Courtois.

1.  <u>init_semaphore</u>

La fonction initialise un sémaphore ("sem" dans notre cas) nommé avec une valeur initiale de 1 (sémaphore binaire) via sem_open. Elle crée le sémaphore s'il n'existe pas, vérifie les erreurs d'ouverture, affiche un message en cas d'échec, et arrête le programme si nécessaire. Ce sémaphore est utilisé pour synchroniser l'accès entre plusieurs processus.

2.  <u>destroy_semaphore</u>

Cette méthode va "détruire" le sémaphore quand on en a plus besoin.

3.  <u>enter_critical_section</u>

Cette fonction permet au processus _i_ de demander l'accès à une section critique. Elle utilise un mécanisme de tourniquet pour attendre son tour tout en s'assurant qu'aucun autre processus n'est déjà dans la section critique. Une fois son tour venu, le processus marque qu'il a acquis la section critique.

4.  <u>exit_critical_section</u>

Une fois que le processus à fini, on passe au suivant et on libère la section critique.

5.  <u>generate_sector_times</u>

La fonction gère une voiture à la fois et lui attribue un temps aléatoire entre _min_time_ et _max_time_ (ex: 25s et 45s) pour chacun des 3 secteur et additionne ces derniers pour obtenir le temps pour compléter un tour de circuit.
Une comparaison est effectuée entre les meilleurs temps actuels par secteur de la voiture et les temps réalisés au dernier tour pour déterminer si la voiture a battu ses records (secteurs 1 à 3 et temps total).
Chaque voiture a la possibilité de s'arrêter en pit-stop, moment où les pneus sont changés et le plein est effectué. Les stands où se déroulent les pit-stops se trouvent dans le dernier secteur de la course. Afin de simuler ce moment, une petite probalité a été définie pour indiquer s'il faut s'arreter ou pas.
Enfin, la durée totale de conduite de la voiture est actualisée.

6.  <u>update_best_times</u>

Cette fonction va mettre à jour le meilleur temps de chaque voiture.

7.  <u>gestion_points</u>

Cette fonction permet d'attribuer les points aux voitures en fonction de leur classement d'arrivée pour un grand prix. S'il ne s'agit pas de la première course, le fichier CSV `gestion_points.csv` contenant les points est lu afin de récupérer les points déjà attribués. Chaque voiture se voit attribuer un nombre de point en fonction de son classement d'arrivée à la fin de la course du dimanche. Un point bonus est attribué à la voiture avec le meilleur tour mais uniquement dans le cas où la voiture termine la course dans le top 10 ou le sprint dans le top 8.
Pour terminer, le ficheir des points est mis à jour avec les points gagnés lors du grand prix

8.  <u>find_overall_best_times</u>

Cette fonction a pour but de trouver les meilleurs temps réalisés par des voitures lors d'une simulation. Elle compare les temps de chaque voiture pour déterminer laquelle a réalisé le meilleur tour complet et les meilleurs temps dans les 3 sections du circuit. Lorsqu'elle trouvé les meilleurs temps et quelle voiture l'a réalisé, elle les attribue à une voiture imaginaire afin de stocker les données.

9.  <u>handle_pit_stop</u>

## Display.c

Dans le fichier display.c, la fonction qui est la plus utilisée est `display_practice_results`. Il s'agit de la fonction qui permet de visualiser les temps des voitures pour les séances d'essai/qualification et les dépassements lors de la course ou d'un sprint. Après avoir créé l'en-tête, la fonction détermine le type de session (i.e. essais, dépassents, ...) pour afficher les valeurs pertinentes à la session simulée. La boucle `for` permet de créer chaque ligne du tableau et les conditions dans la boucle permette d'afficher l'état de la voiture (pit_stop, out).

## File_manager.c

Comme brièvement expliqué dans la section _découpage en module_, `file_manager.c` regroupe toutes les fonctions manipulant les fichiers ou les noms de fichier. Les fonctions principales sont : `save_session_results`, `combine_session_results` et `create_directories_from_csv_values`

1. <u>save_session_results</u>

   `save_session_results` enregistre les résultats finaux d'une session dans le fichier indiquer par le paramètre \*`file_name`\_, avec le même format que l'affichage terminal: un tableau reprenant les meilleurs scores de chaque voiture et deuxième partie indiquant les meilleurs temps généraux de la simulation.

2. <u>combine_session_results</u>

   Cette fonction est utilisée pour stocker les meilleurs temps par secteur et le meilleur temps sur un tour de circuit d'un même type de session. Par exemple, à la fin de la 3e session d'essai, la fonction va récupérer les meilleurs temps de `esssai_1.csv`, `esssai_2.csv` et `esssai_3.csv` et comparer la section meilleur temps et ne retenir que le meilleur temps de secteur 1 des trois essais, etc.

3. <u>create_directories_from_csv_values</u>

   Grâce à cette fonction, il possible de créer tous les dossiers nécessaire au stockage des résultats des différents grands prix. Lors de son exécution, elle récupère les noms des villes du fichier csv contenant la liste des grands prix de l'année et crée les différents noms en lien: `x_ville`. _x_ représente le numéro du grand prix et _ville_ le nom de la ville où se déroulera le week-end. Le code vérifie en outre si les noms de dossiers existent afin de ne pas créer des doublons.

## Main.c

Dans le fichier `main.c`, aucune fonction n'est créée. Toutes les focntions utilisées dans ce fichier sont importées de différentes librairies (librairies existantes ou librairies crées à partir des autres fichiers `.c`).
Avant de mettre à 0 tous les attributs des voitures (ex: numéro de la voiture, meilleure temps par secteur, etc.), il faut vérifier si la session peut être simulée. Les principales vérifications sont l'existences des fichiers précédents (il n'est pas possible de simuler essai_2 si essai_1 n"existe pas) ou si le numéro de la simulation indiqué est possible (les valeurs <= 0 et > 3 sont interdites, sauf pour la course car il y en a qu'une seule). Après toutes les vérifications et l'initialisation, le code détermine la session a simulé et exécutera la fonction adéquate.

## Simulate.c

Ce fichier contient les méthodes qui permettent les différentes simulations :

1. <u>simulate_pit_stop</u>

   Cette fonction est appelée quand une des voitures veut effectuer un pit stop. Le temps d'un pit stop est généré de manière aléatoire (entre 24 et 26 secondes). Seuls certains paramètres des voitures seront modifiés, comme le temps global que la voiture roule, le temps de son tour actuel et son nombre de pit stop déjà effectués.

2. <u>simulate_sess</u>

   La fonction `simulate_sess` permet de simuler une session qui est utilisée soit pour des essais, des qualifications ou bien la course. Elle utilise un tableau de voitures, un nombre total de tours, et un type de session (par exemple, "course" ou "essai"). Le code commence par créer un segment de mémoire partagée pour que les processus enfants puissent accéder et modifier les données des voitures. Les informations des voitures sont copiées dans ce segment. Pour chaque tour, un processus enfant est créé pour chaque voiture grâce à un fork. Chaque processus enfant gère un seul tour pour une voiture. Il effectue des tâches comme gérer les arrêts au stand et mettre à jour les données dans la mémoire partagée. Une fois son travail terminé, le processus enfant se termine. Le processus parent attend ensuite la fin de tous les processus enfants. Il récupère les données des voitures depuis la mémoire partagée et met à jour le tableau initial. Les résultats et les meilleurs temps sont affichés après chaque tour. À la fin de la session, la mémoire partagée est détachée et libérée. Cela garantit que les ressources sont correctement nettoyées. Ce code simule efficacement une session où chaque voiture peut agir indépendamment, mais les données sont centralisées pour une analyse globale.

3. <u>simulate_qualification</u>

   La fonction `simulate_qualification` simule une session de qualifications en fonction du numéro de session, du type de session, et du lieu de l'événement. Elle détermine combien de voitures participent et combien sont éliminées, ajuste la durée de la session et le fichier de résultats en fonction du type de session ("shootout" ou normal). Si ce n'est pas la première session, les voitures déjà éliminées sont chargées. Un tableau des voitures éligibles est créé, et le nombre de tours est estimé selon la durée. La simulation est réalisée avec simulate_sess. Après la session, les voitures sont triées, les résultats sont sauvegardés, et les voitures éliminées sont identifiées et enregistrées. Les ressources allouées sont libérées à la fin.

4. <u>simulate_course</u>

   La fonction `simulate_course` simule une session de course pour un événement. Elle ajuste la distance de la course et le chemin du fichier de classement en fonction du type de session (course normale ou "sprint"). Le fichier de classement est utilisé pour lire la grille de départ, qui est ensuite affichée. La course démarre après une brève pause, et le nombre total de tours est calculé en fonction de la ville et de la distance. La simulation de la session est réalisée avec `simulate_sess`. À la fin, les résultats sont sauvegardés, les points des voitures sont calculés et affichés, et les ressources allouées pour le fichier de classement sont libérées.

## Utils.c

Ce fichier utils.c implémente diverses fonctions utilitaires pour la gestion et la validation des sessions de course, ainsi que des calculs liés à la simulation.

Fonctions principales :
1. <u>check_file_exists</u> et <u>check_session_num</u> :

Vérifient l'existence de fichiers nécessaires ou valident les numéros de session.
Utilisées pour gérer les contraintes des sessions.

2. <u>verifier_parametres</u> :

Valide les paramètres d'entrée pour une session en s'assurant que le fichier de session, la ville, et le type de session respectent les contraintes spécifiques (exemple : week-end spécial avec des sprints).

3. <u>verifier_dossier_precedent</u> :

Vérifie si un dossier correspondant à la ville précédente existe et contient un fichier résumé, pour maintenir une continuité dans les données.

4. <u>initialize_random<\u> et <u>random_float</u> :

Initialisent et génèrent des nombres aléatoires, utilisés dans la simulation de course.

5. <u>estimate_max_laps</u> :

Calcule le nombre maximum de tours possibles en fonction de la durée de session et du temps d'un tour.

6. <u>trim</u> :

Supprime les espaces en début et en fin de chaîne, utile pour manipuler proprement les entrées utilisateur.

7. <u>ternaire_moins_criminel</u> :

Simplifie les conditions complexes pour retourner des valeurs spécifiques en fonction d'un numéro de session.

8. <u>is_special_weekend</u> :

Détermine si un week-end est "spécial" (exemple : avec des courses sprint) en lisant les données du fichier CSV des circuits.

9. <u>calculate_total_laps</u> :

Calcule le nombre total de tours pour une session donnée, basé sur la distance du circuit et de la session.