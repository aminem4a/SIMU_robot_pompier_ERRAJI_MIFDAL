# Simulation de Robots Pompiers – Système Multi-Agents

## Présentation du projet

Ce projet implémente une **simulation de robots pompiers** dans un environnement discret, selon une approche **multi-agents**. Il respecte strictement les **spécifications UML fournies** et met l’accent sur la clarté architecturale, la robustesse de la simulation et la portabilité du code.

> **Remarque UML**
>
> * Le diagramme de séquences du **UC.01** se trouve dans le dossier `Collaboration 1`.
> * Le diagramme de séquences du **UC.02** se trouve dans le dossier `Collaboration 3` (et non `Collaboration 2`).

---

## 1. Installation & Déploiement

### A. Environnement d’exécution

* **Langage** : Python **3.10+** recommandé (testé sous **Python 3.13**)
* **Dépendances externes** : Aucune
  Le projet repose exclusivement sur la **Python Standard Library**, garantissant une excellente portabilité.

### B. Modules standard utilisés

* `tkinter` : Moteur de rendu graphique (Canvas et boucle événementielle)
* `heapq` : Implémentation de file de priorité pour l’algorithme A*
* `abc` : Gestion de l’abstraction (classe mère `Robot`)

### C. Exécution

```bash
python robot_pompier.py
```

---

## 2. Architecture & Choix d’Implémentation

### A. Modèle comportemental – *State Pattern*

Les robots sont modélisés via une **Machine à États Finis (FSM)**.

**Cycle de vie d’un robot :**

```
IDLE → PLANIFICATION → DEPLACEMENT → EXTINCTION → RETOUR_BASE
```

* La logique de transition est encapsulée dans la méthode `evoluer()`
* Cette méthode est appelée à chaque **tick d’horloge** de la simulation

---

### B. Navigation & Pathfinding

* **Algorithme** : A* (A-Star) sur une grille discrétisée
* **Heuristique** : Distance de Manhattan
* **Optimisations** :

  * Utilisation de tuples légers et de dictionnaires pour la gestion des ensembles *Open* et *Closed*
  * Réduction de l’overhead mémoire et CPU par rapport à une approche orientée objets complète
* **Fail-safe** :

  * Limiteur d’itérations pour éviter le blocage du thread graphique en cas de cible inaccessible

---

### C. Architecture centralisée

* **Pattern Manager** : Allocation centralisée des tâches
* **Algorithme d’allocation** : Greedy (robot disponible le plus proche)
* **Boucle de simulation** :

  * Synchronisée via `root.after()` (Tkinter)
  * Joue le rôle d’horloge globale

---

## 3. État Fonctionnel du Projet

### Simulation (Core)

* Boucle temporelle stable (fréquence ajustable)
* Instanciation dynamique des agents via configuration UI

### Logique métier (Robots)

* Respect du cycle de vie complet :

  * Extinction → consommation de ressource → recharge
* Polymorphisme avec **3 types de robots** :

  * Roues
  * Chenilles
  * Pattes
* Attributs différenciés : vitesse, capacité, autonomie

### Interaction & Environnement

* Propagation dynamique des incendies (augmentation de la puissance par tick)
* Modification dynamique de la topologie :

  * Ajout / suppression d’obstacles
* Gestion des événements :

  * **Clic gauche** : création d’un incendie
  * **Clic droit** : ajout d’un obstacle

### Visualisation

* Rendu vectoriel via `Canvas` (Tkinter)
* Feedback visuel en temps réel :

  * Jauge de ressource
  * Vecteur de direction
  * Puissance du feu (label centré)

---

## Limitations Connues

* Algorithme d’allocation volontairement naïf

  * Pas de renégociation ou de réaffectation dynamique des tâches
* Pathfinding recalculé uniquement lors de changements d’état critiques

  * Pas de replanification dynamique en cours de déplacement (hors changement d’état)

---

## Auteur

Projet académique – Simulation multi-agents en Python
