# Frontend — Angular + Phaser target

## Role

This directory is the planned home for a reactive Angular + TypeScript client, replacing the presentation responsibilities of the legacy `POOBvsZOMBIESGUI.java` over time. The directory currently contains documentation only: no Angular workspace, npm dependencies, Phaser scene, API contract, or desktop wrapper has been implemented. The Swing interface remains under `../src/presentation/` and is intentionally preserved.

## Client architecture

- **Angular** will host lobby, player profile, custom plant loadout, match HUD, and control screens. Angular services will own REST and STOMP connections; components present state and send player commands.
- **REST** will be used for lobby management, player profiles, and custom loadouts, with match setup flows defined by the backend contract.
- **Spring WebSocket/STOMP** will carry live match commands and authoritative server updates. The client must follow server sequence/revision data, handle reconnects, and reconcile from server snapshots. It must not simulate game outcomes as a second authority.
- **HTML5 Canvas / Phaser** will render the board, sprites, animations, and effects. Target smooth 60 FPS rendering where hardware allows; client frame rate is independent of the backend's fixed simulation tick. Interpolation may smooth visuals but cannot decide hits, costs, or outcomes.
- **Presentation mapping:** existing buttons, board controls, score/resource labels, menus, pause/game flows, and final result display in `POOBvsZOMBIESGUI` become Angular views/services and a Phaser board scene. `ColorButton` is replaced by normal accessible HTML controls and styling.

## Extensible visuals and content

Render stable server-provided entity/content IDs using frontend asset mappings. Add sprites and visual effects for new plant/zombie/ability IDs without embedding authoritative damage, targeting, resource, or status-effect rules in the client. The backend remains responsible for the Factory + Strategy / Component system described in [ARCHITECTURE.md](../ARCHITECTURE.md); Phaser is a renderer, not a gameplay-rule engine.

## Cross-platform desktop distribution

Package the same Angular client for desktop using **Electron or Tauri**; the wrapper decision is open. Produce platform-specific downloadable installers/releases as part of a future build pipeline. The desktop app is still an online client and connects to the separately deployed Spring Boot service; packaging does not embed or replace the authoritative server. Keep a browser build available where practical.

## Proposed layout

```text
frontend/
├── README.md
├── package.json                  # future Angular dependencies/scripts
├── angular.json                  # future Angular CLI configuration
├── src/app/                      # Angular views, services, and types
├── src/assets/                   # sprites, effects, and UI assets
└── src-tauri/                    # optional Tauri shell (alternative: Electron config)
```

This is a target structure, not an existing project. Establish API types and connection/error behavior with the backend before implementing online match interactions.
