# Étude et Analyse de Graphes de Markov en C

Projet académique d'algorithmique avancée et de mathématiques appliquées réalisé en langage **C** (EFREI Bordeaux — Module *Algorithmique et Structures de données 2*).

L'objectif est de modéliser des chaînes de Markov à temps discret à partir de fichiers de données, de vérifier leur validité mathématique, d'analyser leur structure par théorie des graphes et de générer automatiquement leur visualisation.

## Compétences & concepts mis en œuvre

* **Langage C & gestion mémoire :** structures modulaires (`.c`/`.h`), pointeurs, allocation dynamique, listes chaînées et listes d'adjacence.
* **Algorithmique des graphes :** algorithme de Tarjan (composantes fortement connexes), construction de diagrammes de Hasse et réduction transitive.
* **Mathématiques appliquées :** chaînes de Markov, matrices de transition, classification des états (transitoires, persistants, absorbants, irréductibilité).
* **Outillage :** compilation via **CMake**, parsing de fichiers, export automatisé au format **Mermaid**.

## Fonctionnalités principales

1. **Chargement & validation :** lecture de graphes pondérés depuis des fichiers texte (`data/`), stockage en liste d'adjacence et vérification de la propriété de Markov (somme des probabilités sortantes par sommet).
2. **Analyse structurelle :**
   * Partitionnement du graphe en classes communicantes via l'**algorithme de Tarjan** (`tarjan.c`).
   * Génération du **diagramme de Hasse** inter-classes avec suppression des liens redondants (`hasse.c`).
   * Identification automatique des classes transitoires/persistantes, des états absorbants et de l'irréductibilité du graphe.
3. **Calculs matriciels :** manipulation des matrices de transition associées aux graphes (`matrix.c`) *(à préciser selon ton code : ex. puissances de matrice / convergence)*.
4. **Visualisation automatique :** export des graphes et diagrammes de Hasse au format `.mmd` (`output/`) pour rendu visuel sous Mermaid.

## Architecture du projet

```text
.
├── main.c              # Point d'entrée et orchestration des analyses
├── adj_list.c / .h     # Listes chaînées et listes d'adjacence dynamiques
├── tarjan.c / .h       # Algorithme de Tarjan (composantes fortement connexes)
├── hasse.c / .h        # Construction du diagramme de Hasse et réduction transitive
├── matrix.c / .h       # Représentation et opérations matricielles
├── utils.c / .h        # Fonctions utilitaires (identifiants Mermaid, outils divers)
├── data/               # Jeux de données de test (graphes valides, erronés, météo...)
├── output/             # Fichiers Mermaid (.mmd) générés
└── CMakeLists.txt      # Configuration de compilation CMake
