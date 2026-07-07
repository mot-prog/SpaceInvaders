# Space Invaders (C & SDL2) 👾

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)

Un clone du célèbre jeu d'arcade rétro _Space Invaders_, développé en langage **C** avec la bibliothèque graphique **SDL2**.

![Screenshot](Pictures/img.png)

## Fonctionnalités actuelles

- Déplacement fluide du vaisseau (avec gestion des collisions et limites de l'écran).
- Essaim d'aliens avec système de descente et d'animation.
- Système de tirs (missiles du joueur et bombes ennemies).
- Gestion des boucliers destructibles.
- Animations des dégâts et de destruction.
- **Support Manette** (Plug & Play) et Clavier.
- Écrans de victoire, de défaite et menu interactif.

## Prérequis et Installation

Ce projet est conçu pour être compilé sous environnement Linux. Il nécessite le compilateur `gcc`, l'utilitaire `make`, et les bibliothèques de développement SDL2.

**Installation des dépendances :**

_Arch Linux / Manjaro :_

```bash
sudo pacman -S base-devel sdl2 sdl2_ttf
```

_Debian / Ubuntu :_

```bash
sudo apt update
sudo apt install build-essential libsdl2-dev libsdl2-ttf-dev
```

## Compilation et Exécution

Le projet utilise un Makefile classique pour faciliter la compilation.
Placez-vous à la racine du projet et exécutez :

```bash
make clean && make
```

## 🎮 Contrôles

Le jeu est jouable au clavier ou à la manette (détectée automatiquement au démarrage).

| Action               | Clavier | Manette (à configurer) |
| -------------------- | ------- | ---------------------- |
| **Aller à gauche**   | `Q`     | Joystick gauche        |
| **Aller à droite**   | `D`     | Joystick droit         |
| **Tirer**            | `P`     | -                      |
| **Lancer la partie** | `S`     | -                      |
| **Menu Principal**   | `M`     | -                      |
| **Quitter le jeu**   | `W`     | -                      |

## Idées d'amélioration

Ce dépôt est un projet vivant. Voici les prochaines étapes de développement prévues :

- [ ] Faire fonctionner les manettes connues (playstation/Xbox...)
- [ ] Ajouts de pouvoirs activables via des bonus (qui tombent des invaders morts ...)
- [ ] Menu interactif pour personnaliser les stats du jeu.
- [x] Création d'un `.AppImage` pour Linux.
- [x] Création d'un `.exe` pour Windows.
- [ ] Ajout d'effets sonores et de musique de fond (avec SDL_mixer).
- [ ] Ajout d'un système de score et d'un "High Score" sauvegardé dans un fichier, consultable depuis le menu.
- [ ] Ajout de différents types d'aliens et d'un boss final.

## 📝 Licence

Ce projet a été réalisé dans un cadre pédagogique. Sentez-vous libre de forker, d'explorer le code et de proposer des améliorations.
