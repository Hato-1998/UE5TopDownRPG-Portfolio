# Aura · Unreal Engine RPG

[한국어](README.ko.md) · [日本語ポートフォリオ](https://hato-1998.github.io/GGOResume/ja/)

[Watch the gameplay demo](https://youtu.be/M6sWZnHQJJM)

A course-based personal project built from March to May 2026 in Unreal Engine 5.7 and C++. I connected combat and character progression through the Gameplay Ability System, built the combat HUD and worked on restoring the world after a map change.

## When a dungeon transition appeared to erase progress

Several asynchronous saves could target the same slot just before travel. An older snapshot could finish writing last. I switched critical pre-travel saves to synchronous writes and added a check that the destination map was registered. This trades a possible pause during a transition for predictable ordering.

## How restoration works

1. A game instance subsystem manages the selected slot and stores a separate set of actor records for each map.
2. On load, the game indexes records by persistent ID. Older records without IDs use a name lookup.
3. Actors already present in the map decide how to restore their transform and state. This path does not recreate arbitrary runtime actors.

## Design notes in Korean

[Architecture](docs/01-architecture.md) · [Combat](docs/02-combat.md) · [Input and UI](docs/03-input-ui.md) · [Saving and restoration](docs/04-save.md)

This repository contains documentation and diagrams. The source and game assets are private.

[GitHub profile](https://github.com/Hato-1998/) · [spdhfh31@gmail.com](mailto:spdhfh31@gmail.com)
