# mario-2d-engine

Platformer 2D style Mario fait avec LibGDX. 3 niveaux jouables, ennemis, pièces, système audio.

Projet de groupe (L3) — Daideche Mebarek & Katib Kachi.

---

## Prérequis

- Java 17+
- LibGDX
- Tiled
- IDE recommandé : IntelliJ IDEA ou VS Code

---

## Installation
```bash
git clone https://github.com/mebarekdaideche/mario-2d-engine.git
```

---

## Compilation et Exécution
```bash
# Windows
.\gradlew.bat run

# Linux/Mac
./gradlew run
```

---

## Fonctionnalités

- Naviguer dans les niveaux avec les touches du clavier
- Collecter des pièces pour augmenter le score
- Éviter ou éliminer les ennemis (Goombas)
- Terminer le niveau en atteignant la fin de la carte
- Système audio intégré
- Caméra suivant le joueur

---

## Architecture du Jeu

MVC avec plusieurs composants :

- **Entity** : Classe de base pour tous les objets du jeu
- **LevelLoader** : Gère le chargement des niveaux TMX
- **CollisionSystem** : Gère les collisions entre objets
- **Factory Method** : Pattern utilisé pour la création des entités
- **HUD** : Gère l'affichage du score et des informations

---

## Création de Niveaux

1. Crée une carte dans Tiled Map Editor
2. Ajoute les calques : `Collision` (tuiles), `Entities` (objets)
3. Types d'entités supportés : `player`, `goomba`, `coin`
4. Sauvegarde en `.tmx` dans `assets/levels/`

---

## Ajout de Nouvelles Entités

1. Crée une classe étendant `Entity`
2. Enregistre dans `LevelLoader.createEntityFromObject()`
3. Utilise dans Tiled avec le `type` correspondant

---

## Auteurs

- Daideche Mebarek — [github.com/mebarekdaideche](https://github.com/mebarekdaideche)
- Katib Kachi — [github.com/katib-source](https://github.com/katib-source)