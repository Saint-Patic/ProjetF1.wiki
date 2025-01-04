# Principales difficultés
## 1) Peu de consignes de codage
Pour ce projet de simulation F1, la liste des fonctionnalités était complète et bien détaillée. Cependant, la façon de coder n'était pas précisé, la consigne étant d'utiliser le language C (voir point 3 des difficultés) et de synchroniser le processus pour la gestion des données, sans donner plus d'informations sur la structure des fichiers ou la méthodologie de codage. Cela nous a contraints à remanier plusieurs fois la structure des nombreux fichiers du projet.

## 2) Taille du projet
Comme mentionné ci-dessus ,les fonctionnalités de ce projet sont très bien détaillées, mais elles sont très nombreuses. La différence entre la taille du projet de fin d'année du cours d'OS de Bac1 et le projet de simulation F1 de cette année est considérable. L'autre difficulté liée à la taille du projet est l'absence d'expérience sur des projets de cette ampleur. Pour un premier gros projet, le nombre de fonctionnalités et la façon dont elles doivent interagir entre elles sont compliqués à gérer et prennent beaucoup de temps.

## 3) Peu d'expérience avec le C
Le principal problème de ce projet était l'absence d'expérience en C. Le projet en première année était assez simple, mais dans ce cas-ci, nous avons dû coder bien plus d'éléments différent (fonctions, structures, compilation). Nous devions apprendre un langage nouveau, assez différent de ce que nous connaissions, et ce, dans un projet très complet, ce qui a encore augmenté la charge de travail.

## 4) Sémaphore et mémoire partagée
La consigne de synchroniser la gestion des données a été précisée par l'obligation de passer par des sémaphores et de la mémoire partagée. Cependant, nous n'avions vu cette matière que plus tard, après la présentation du projet. Nous aurions pu commencer par cette partie dans le projet pour ne pas devoir tout modifier pour les intégrer, mais cela aurait signifié attendre les dernières semaines de cours pour en connaître la théorie.

## 5) Courses sprint
L'implémentation des courses sprint sans devoir créer de nouvelles fonctions très similaires à celles existantes a été un vrai défi. Cela nous a obligés à fortement remanier les fonctions concernées et à adapter le code pour qu'il soit optimisé. Pour cela, il a fallu éviter la redondance dans les fonctions, ce qui a demandé encore plus de temps sur un projet déjà long.

# Évolutions futures possibles
- Modification du paramètre lors de l'exécution, car il est inutile d'écrire à chaque fois data/fichiers/.../....csv.
Il faudrait juste pouvoir noter x_ville/type.

- Amélioration du code lui-même pour le rendre plus performant.

- Création d'une interface graphique pour l'affichage des résultats.

- Sauvegarde des résultats dans une base de données consultable.