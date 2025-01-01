<p align="center">
<img src="https://github.com/MelvinCou/The-translation/blob/expermiment/simulator/docs/imgs/simulator-gui.png?raw=true" height=500 alt="Simulator Window">
</p>

<hr>

## Installation

### Simulateur / Tests unitaires

**Pré-requis**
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