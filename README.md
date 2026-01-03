# Extraction de sous-graphes fréquents (Molécules Thérapeutiques)

Ce projet de Master (Université de Caen Normandie) explore l'extraction de **pharmacophores** par la fouille de graphes moléculaires.

## Objectifs
* **Modélisation** : Représentation des molécules en graphes complets (nœuds = fonctions chimiques, arêtes = distances).
* **Évaluation** : Comparaison d'algorithmes de pointe pour identifier les motifs récurrents responsables de l'activité biologique.

## Méthodologies Testées
* **Pattern-growth** : Gaston, gSpan.
* **Compression** : GraMi, Subdue.
* **Graphes Neuronaux** : GraphSAGE, SPMiner.

## Résultats
* **Gaston (Java)** : Le plus performant pour retrouver l'intégralité des 99 motifs de référence.
* **gSpan** : Très rapide mais limité sur les motifs de grande taille.
* **Norns** : Logiciel de référence optimisé pour la rapidité sur les graphes complets.

## Auteurs
Benheddi Alaeddine, Rachmaine Imane, Taghi Chaimaa (Janvier 2026).
