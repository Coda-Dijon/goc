---
id: memento
number: 18
symbol: Mm
name: Memento
name_fr: Mémento
aliases: [Snapshot]
family: behavioral
scope: [object]
intent: "Sauvegarder et restaurer l'état d'un objet sans briser son encapsulation."
authors: [colomban-camelot]
updated: 2026-12-03 
status: published
related:
  - { id: command }
source: https://refactoring.guru/fr/design-patterns/memento
---

<!-- Squelette à compléter : suivez content/patterns/_template.md, ajoutez-vous dans authors,
     puis passez status à published. Cette fiche n'apparaît pas dans le build de production. -->

# Le Memento Pattern

Le **Memento Pattern** est un patron de conception comportemental.

C’est l’équivalent d’un **Ctrl+Z** sur PC. Il permet de faire une sauvegarde et de rétablir l’état précédent d’un objet (un objet est un élément concret qui regroupe ce qu’il est et ce qu’il sait faire).

Le Mémento Pattern permet donc de faire une copie complète de l’état interne d’un objet, qu’il soit public ou privé, sans jamais le rendre public, et cette copie est stockée à l’extérieur de l’objet d’origine.

## Les 3 rôles

Il repose sur la séparation des rôles en 3 parties :

* **L’Origine :** C’est l’objet dont on souhaite sauvegarder l’état. Il est le seul à savoir créer un mémento et restaurer son état à partir de lui.
* **Le Gardien :** Il conserve l’historique des mémentos, il déclenche la sauvegarde, il la range dans l’ordre et il déclenche la restauration, mais il ne peut pas lire ce qu’il y a dedans.
* **Le Mémento :** C’est l’équivalent d’une boîte scellée, il contient une copie des données de l’origine à un moment donné.

## Exemple concret : Git et les commits

Comme exemple parlant, on peut comparer le Mémento Pattern avec **Git** et ses commits :

* **L’Origine :** C’est ton dossier de projet sur ton ordinateur, avec les fichiers que tu modifies en direct.
* **Le Mémento :** Quand tu fais un **commit**, Git prend une photo figée et verrouillée de ton projet à cet instant précis.
* **Le Gardien :** C’est l’historique Git qui range tous ces commits dans l’ordre chronologique et te permet de revenir en arrière en cas d’erreur.

## Quel problème ça résout ?

De base, pour sauvegarder un objet depuis l’extérieur, la solution naïve consiste à rendre ses attributs publics ou à exposer des *getters/setters*. Le problème, c’est que ça dévoile l’implémentation interne de l’objet, ce qui rend le système fragile et surcharge l’objet principal s’il doit gérer lui-même son historique.

## Avantages et inconvénients

**Les avantages :**
* Il respecte strictement **l’encapsulation** (un principe qui consiste à protéger et cacher les données internes d’un objet, comme dans un coffre-fort).
* Il permet un code métier allégé, des sauvegardes fiables et une restauration rapide.

**Les inconvénients :**
* Il duplique l’état complet d’un objet à chaque fois, donc cela peut saturer la RAM, ce qui veut dire qu’il faut implémenter un système de nettoyage (par exemple, ne garder que les 50 dernières sauvegardes) pour éviter de prendre trop de mémoire.

## Quand l'utiliser (et quand l'éviter) ?

* **À utiliser :** Lorsque l’on veut rajouter un mécanisme « Annuler / Rétablir » dans une application, ou lorsque l’on veut créer des points de sauvegarde avant de faire une opération risquée.
* **À éviter :** Si l’objet à sauvegarder est très lourd en mémoire (comme une vidéo ou une image haute définition) ou s’il dépend de ressources actives impossibles à figer (comme une connexion réseau).

## Alternatives

* **Le patron Command :** Transforme chaque action en un objet capable d’exécuter l’opération mathématique inverse pour annuler, sans avoir besoin de sauvegarder tout l’état de l’objet.
* **Le patron Prototype :** Permet de cloner un objet à l’identique, mais sans la séparation stricte entre le Gardien et la boîte scellée.

## Compatibilité avec les autres patrons

* **Compatibles :** On peut le combiner avec les patrons de conception **Command**, **Iterator**, **Prototype** et **State**.
* **Incompatibilité :** Il faut éviter le **Singleton**, car il considère qu’un objet n’existe qu’en un seul exemplaire partagé par toute l’application : si on lui restaure brutalement un vieil état, ça risque de désynchroniser le reste du programme.

## Dans quels langages on l'utilise ?

* **Les langages principaux :** On l’utilise en **Java**, **C++** et **C#** (répandus pour les logiciels de bureau, les éditeurs graphiques).

* **Langages où il est inutile ou non adapté :** Dans les langages purement fonctionnels (comme **Haskell**, **Elixir** ou **Clojure**).

## Sources

* [Refactoring Guru — Mémento](https://refactoring.guru/fr/design-patterns/memento)
* [Wikipédia (FR) — Mémento (patron de conception)](https://fr.wikipedia.org/wiki/Mémento_(patron_de_conception))
* [Wikipedia (EN) — Memento pattern](https://en.wikipedia.org/wiki/Memento_pattern)
* [GeeksforGeeks — Memento Design Pattern](https://www.geeksforgeeks.org/system-design/memento-design-pattern/)