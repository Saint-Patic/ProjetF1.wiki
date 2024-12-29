# Plan de l'application

# Découpage en module

Concernant le découpage du projet, nous avons opté pour une structure regroupant les différents types de fichiers:
 - bin : contient l'exécutable `main´
 - build : contient les fichiers `.o` servant d'intermédiaire dans la compilation. 
 - data : contient les fichiers csv en lien avec le projet. Il y a des sous-dossiers au nom de chaque ville où un grand prix se déroule.
 - docs : contient la documentation du projet. Le README explique comment exécuter le code
 - include : contient les fichiers `.h` nécessaire aux fichiers `.c` pour définir ou importer des librairies et fonctions
 - src : contient les fichiers `.c`, noyaux du projet. Chaque fichier se consacre à une partie précise du code.
   - car : regroupe toutes les fonctions manipulant une voiture
   - display : gère l'affichage dans le terminal
   - file_manager : permet de lire ou écrire dans un fichier csv
   - main : code principal qui simule une phase d'un grand prix
   - simulate : regroupe les différentes simulations possible
   - utils : fichier de fonctions utilitaires qui aident le reste du code