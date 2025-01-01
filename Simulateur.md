<p align="center">
<img src="https://github.com/MelvinCou/The-translation/blob/expermiment/simulator/docs/imgs/simulator-gui.png?raw=true" height=500 alt="Simulator Window">
</p>

<hr>

## Installation

### Simulateur de base

#### Pré-requis
* Linux (x86-64)
* Git
* PlatformIO

#### Installer l’environnement PlatformIO

1. Ouvrir un terminal
2. Naviguer dans le dossier `~/.platformio/platforms/` (créer si pas présent)
3. Cloner le dépôt Git [MisterPeModder/pio-esp32-hosted](https://github.com/MisterPeModder/pio-esp32-hosted) avec le nom `esp32-hosted`
4. Vérifier l'installation : la commande `pio platform list` devrait lister la platforme `esp32-hosted`

En commandes
```cmd
mkdir -p ~/.platformio/platforms
cd ~/.platformio/platforms
git clone https://github.com/MisterPeModder/pio-esp32-hosted esp32-hosted
pio platform list
```

#### Compilation

* **En ligne de commande**: `pio run -e m5stack-simulated`
* **VSCode**: Barre du bas > "Environement PIO" > "m5stack-simulated" puis "Build" (en haut à droite)
* **CLion**: Changer l'environement en "m5stack-simulated" et cliquer "Build" (en haut à droite)

#### Lancement

* **En ligne de commande**: `pio run -e m5stack-simulated -t exec`
* **VSCode**: Extension PIO > Platform > "Execute the built program"
* **CLion**: Cliquer sur le triangle vert

<img src="https://github.com/user-attachments/assets/5514567f-80df-4449-b0b5-78358a3c9d13" alt="Appliction simulée en CLI" height=300>


### Tests unitaires

Suivre les étapes pour le simulateur de base ci-dessus.

#### Lancement
* **En ligne de commande**: `pio test --environment testing -v` (le flag `-v` est optionnel)

<img src="https://github.com/user-attachments/assets/1c0c7dc1-df73-4825-b554-fbcae614dd5b" alt="Tests" height=300>

### Simulateur graphique

Suivre les étapes pour le simulateur de base.

#### Pré-requis
* CMake
* Compilateur C++11 (GCC/Clang)
* Raylib (installée en librairie système)
* Ninja (optionnel)

#### Compilation

* **En ligne de commande**:
```shell
cd PROJECT_DIRECTORY
cd ./simulator-gui
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja -S . -B cmake-build-debug
cmake --build cmake-build-debug --target simulator-gui -j$(nproc)
```
* **VSCode**:
  1. Installer l'extension CMake
  2. Ouvrir le dossier `simulator-gui` en tant que projet
  3. Cliquer sur "build"
* **CLion**:
  1. Ouvrir le dossier `simulator-gui` en tant que projet CMake
  2. Cliquer sur "build"

#### Lancement
* **En ligne de commande**: (après la compilation) `./cmake-build-debug/src/simulator-gui`
* **VSCode**: Panneau CMake > Launch/Lancer
* **CLion**: Cliquer sur le triangle vert

<img src="https://github.com/user-attachments/assets/2889b6d5-8f72-42c0-80a4-2b5af1491def" alt="Simulateur graphique" height=300>


## Architecture

```mermaid
graph LR
App[TheTranslation App]
HW[Simulated Hardware]
FreeRTOS["FreeRTOS / ESP-IDF"]
L[Linux]
SC[SimControl]
GUI[Graphical Simulation]
UT[Unit Tests]

subgraph Application Process
  App --> HW
  App --> FreeRTOS
  HW --> FreeRTOS
  FreeRTOS --> L
end

subgraph Control Process
  SC <-. "Unix Socket" .-> HW
  GUI --> SC
  UT  --> SC
end
```

## Configuration

## Simulation graphique

## Tests unitaires