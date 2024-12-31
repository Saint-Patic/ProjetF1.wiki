# Plan de l'application

# Découpage en module

Concernant le découpage du projet, nous avons opté pour une structure regroupant les différents types de fichiers:
    <ul id="main-list">
        <li id="bin">
            <strong>bin :</strong> contient l'exécutable <code>main</code>
        </li>
        <li id="build">
            <strong>build :</strong> contient les fichiers <code>.o</code> servant d'intermédiaire dans la compilation.
        </li>
        <li id="data">
            <strong>data :</strong> contient les fichiers csv en lien avec le projet. Il y a des sous-dossiers au nom de chaque ville où un grand prix se déroule.
        </li>
        <li id="docs">
            <strong>docs :</strong> contient la documentation du projet. Le README explique comment exécuter le code.
        </li>
        <li id="include">
            <strong>include :</strong> contient les fichiers <code>.h</code> nécessaires aux fichiers <code>.c</code> pour définir ou importer des librairies et fonctions.
        </li>
        <li id="src">
            <strong>src :</strong> contient les fichiers <code>.c</code>, noyaux du projet. Chaque fichier se consacre à une partie précise du code.
            <ul id="src-sublist">
                <li id="car"><strong>car :</strong> regroupe toutes les fonctions manipulant une voiture</li>
                <li id="display"><strong>display :</strong> gère l'affichage dans le terminal</li>
                <li id="file_manager"><strong>file_manager :</strong> permet de lire ou écrire dans un fichier csv</li>
                <li id="main-file"><strong>main :</strong> code principal qui simule une phase d'un grand prix</li>
                <li id="simulate"><strong>simulate :</strong> regroupe les différentes simulations possibles</li>
                <li id="utils"><strong>utils :</strong> fichier de fonctions utilitaires qui aident le reste du code</li>
            </ul>
        </li>
    </ul>

# Plan des modules principaux

## Car.c

Les fonctions principales de `car.c` sont : generate_sector_times, gestion_points et find_overall_best_times. 

 1. <u>generate_sector_times</u>

La fonction attribue à la voiture mise en paramètre un temps aléatoire entre min_time et max_time (ex: 25s et 45s) pour chaque secteur et additionne ces trois temps pour avoir le temps général. Une vérification des temps se fait pour savoir si la voiture a battu son meilleur temps actuel. La probabilité de faire un pit_stop se fait à ce moment car il se fait dans le 3e secteur. 
Pour finir, la durée totale qu'a roulée la voiture est actualisée.

 2. <u>gestion_points</u>

Cette fonction permet d'attribuer les points aux voitures en fonction de leur classement. Il faut lire le fichier csv contenant ces points s'il ne s'agit pas de la première course afin de récupérer les points déjà attribués. Après cette lecture, chaque voiture se voit attribuer un nombre de point en fonction de leur placement à la fin de la course du dimanche. Un point bonus sera attribuée à la voiture avec le meilleur tour et s'il est dans le top 10 (course) ou top 8 (sprint). 

 3. <u>find_overall_best_times</u>

Cette fonction attribue à une voiture imaginaire les meilleurs temps généraux pour chaque secteur et le tour complet ainsi que le numéro des voitures pour chaque temps.    


## Display.c

Dans le fichier display.c, la fonction qui sera le plus utilisée est `display_practice_results`. Il s'agit de la fonction qui permet de visualiser les temps des voitures pour les séances d'essai/qualification et les dépassements lors de la course ou sprint. Après avoir créé l'en-tête, la fonction détermine le type de session pour afficher les valeurs pertinentes à la session simulée. La boucle `for` permet de créer chaque ligne du tableau et les conditions dans la boucle permette d'afficher l'état de la voiture (pit_stop, out).


## File_manager.c

Comme brièvement expliqué dans <a href="#file_manager">file_manager</a> de la section _découpage en module_, `file_manager.c` regroupe toutes les fonctions manipulant un fichier ou nom de fichier. La fonction principale est `save_session_results` qui enregistre les résultats finaux d'une session, avec le même format que l'affichage : un tableau reprenant les meilleurs scores de chaque voiture et deuxième partie indiquant les meilleurs temps généraux. 
