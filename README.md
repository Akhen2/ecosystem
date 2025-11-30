## *Nom du projet:  Simulation d'Ecosystème en C++* 

Ce projet vise à simuler la vie dans un écosystème développer en C++ contenant des entités (CARNIVORES, HERBIVORE, PLANTES). Pour cela, on utilisera la Programmation Orientée Objet (POO) pour gérer la gestion des différentes entités et leurs comportements dans le dit écosystème et la SDL3 pour un rendu plus visuel. 


L'écosystème sera représenté par une fenêtre faite par la SDL3 où les entités seront représentées par des codes couleurs précises (rouge pour les CARNIVORES, bleu pour les HERBIVORES, vert pour les PLANTES). Dans cette fenêtre nous verrons les entités se déplacer, interagir, se reproduire et mourir.


## **Mécanismes clés pour le projet**

- Intraction: Définir les règles sur la chasse/la nutrition des entités;
- Reproduction: Donne une chance aux entités de se reproduire si ils possèdent suffisament d'énergie (mEnergyMax > 0);
- Mort: Quand l'énergie consommer à chaque cycle diminue jusqu'à attenidre zéro, l'entité meurt.


## 📁 **Architecture du dépôt**

Le projet sera structuré comme suit:

ecosystem_simulator/
├── include/
│   ├── Core/
│   │   ├── Structs.hpp
│   │   ├── Entity.hpp
│   │   └── Ecosystem.hpp
│   └── Graphics/
│       ├── Window.hpp
│       └── Renderer.hpp
├── src/
│   ├── Core/
│   │   ├── Entity.cpp
│   │   └── Ecosystem.cpp
│   ├── Graphics/
│   │   ├── Window.cpp
│   │   └── Renderer.cpp
│   └── main.cpp
├── assets/
│   └── (futures textures)
└── README.md


## Bon à avoir
- Installer les compilateurs appropriés (g++ ou clang++)
- Installer la SDL3
- Un éditeur de code
- une bonne maîtrise du language C++, de la POO et de la SDL3

## COMPILATION

g++ -std=c++17 -Iinclude -o ecosystem src/*.cpp src/Core/*.cpp src/Graphics/*.cpp -lSDL3 (avec g++)

clang++ -std=c++17 -Iinclude -o ecosystem src/*.cpp src/Core/*.cpp src/Graphics/*.cpp -lSDL3 (avec clang++)

## EXECUTION

./ecosystem


# Auteur

NKOA ESSONO PIERRE CELESTIN ARISTIDE