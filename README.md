# ProyectPOOBvsZOMBIES

A lane-based plants-versus-zombies game currently implemented as a Java Swing desktop application. The repository is being prepared for an additive migration to an authoritative Spring Boot multiplayer backend and an Angular + TypeScript client, with Canvas/Phaser rendering and optional cross-platform desktop packaging.

> **Implementation status:** the Swing game and Astah UML model are the existing baseline. The Spring Boot server, REST/STOMP APIs, Angular client, Phaser scene, multiplayer synchronization, and desktop installers are target work—not implemented features. The `backend/` and `frontend/` folders currently contain planning READMEs only.

## Project overview

The legacy Java source includes plant and zombie variants, projectiles, collectables, lawn mowers, resource balances, scores, timed zombie hordes, and plant/zombie machine strategies. The Swing UI provides PvP, PvM, and MvM setup and match controls. The 22 classes in `src/domain/` are not all UI-independent today: several depend directly on Swing/AWT components, images, or geometry. The migration will preserve their observed behavior while extracting a UI-free engine.

The design model is [astah/PoobVsZombies.asta](astah/PoobVsZombies.asta). The current application remains in `src/` and is intentionally kept compilable during the work.

## Tech stack

### Existing baseline

- Java + Swing/AWT desktop UI.
- Astah UML model under `astah/`.
- Direct JDK compile/run workflow; there is not currently a root Maven/Gradle build or automated test suite.

### Target stack

- **Backend:** Java + Spring Boot. A UI-independent core engine will own authoritative rules and match state.
- **REST:** lobby management, player profiles, and custom plant loadouts (plus match setup as contracts are defined).
- **Real-time transport:** Spring WebSockets with STOMP for online match commands and server-published updates.
- **Simulation:** fixed-tick server-side match loop. The server validates and sequences actions; clients render server state rather than independently simulating outcomes. Client rendering cadence is separate from the server tick rate.
- **Frontend:** Angular + TypeScript for reactive screens, controls, and network services.
- **Game rendering:** HTML5 Canvas / Phaser for board rendering, sprite animation, and visual effects, targeting smooth 60 FPS where device performance permits.
- **Desktop distribution:** package the web client with Electron or Tauri (decision pending). The desktop client still connects to the online Spring Boot service.

## Architecture summary

```text
Angular + TypeScript client (browser or Electron/Tauri desktop)
	├─ Angular: lobby, profiles, loadouts, HUD, controls
	└─ Phaser / Canvas: board sprites, animation, effects
			 ├─ REST → lobby, profiles, loadouts, match setup
			 └─ STOMP over WebSocket ↔ live match commands and updates
																			│
																			▼
Spring Boot server (authoritative match owner)
	├─ REST and STOMP adapters / DTOs
	├─ application services and match orchestration
	└─ fixed-tick, framework-independent Java game engine
```

The server is the sole authority for game outcomes. Tick/revision metadata, command validation, reconnect snapshots, and reconciliation are part of the planned protocol. This avoids clients running competing rule simulations; it does not eliminate network latency. Exact endpoints, authentication, persistence, tick frequency, and Electron-versus-Tauri choice remain to be designed and implemented.

### Extensible plants, zombies, and abilities

The planned engine uses a data-driven **Factory + Strategy / Component** architecture built on extracted `Plant`, `Zombie`, and `Projectile` concepts. Approved content definitions describe archetypes and link to reviewed Java strategies/ability components; factories create valid entities, while components provide reusable attacks, status effects, resource generation, or multi-lane targeting. This is intended to support the existing roster, remaining classic PvZ-style plants, original content such as `ECIPlant` and `POOmba`-related mechanics, and future custom abilities without spreading hardcoded type switches through the tick loop. This is a target design, not a feature already available in the current code.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the detailed class mapping, current coupling findings, proposed Spring boundaries, and migration constraints.

## Five-phase roadmap

- [x] **Phase 1 — Baseline and migration plan:** inventory source, document current and target architecture, update ignore rules, preserve the legacy app, and add backend/frontend documentation scaffolds.
- [ ] **Phase 2 — Extract the UI-independent engine (active work):** characterize existing rules, remove Swing/AWT dependencies from engine state, model coordinates/collisions as domain values, and add deterministic tests.
- [ ] **Phase 3 — Spring Boot service (active work):** implement match/application services, REST workflows for lobby/profile/loadout use cases, and Spring WebSocket/STOMP command/event contracts.
- [ ] **Phase 4 — Authoritative multiplayer and extensible content (active work):** implement fixed-tick server ownership, sequencing/reconciliation, and factory/strategy/component-based approved content; test concurrency and interactions.
- [ ] **Phase 5 — Angular/Phaser client and desktop distribution (active work):** build reactive client screens and 60-FPS-target board rendering, integrate online play, package with Electron or Tauri, and run end-to-end tests.

Only Phase 1 is marked completed because it covers the documentation/scaffolding delivered so far. The other phases are planned/in progress and must not be interpreted as implemented functionality.

## Compile and run the current Java version

### Requirements

- JDK 8 or later.
- Run from the repository root; some current assets are loaded through paths relative to the project directory.

### Windows PowerShell or Command Prompt

Compile the existing Swing entry point and dependencies:

```powershell
javac -encoding UTF-8 -d out -sourcepath src src/presentation/POOBvsZOMBIESGUI.java
```

Run the game with the compiled classes and existing resources:

```powershell
java -cp "out;src" presentation.POOBvsZOMBIESGUI
```

### macOS/Linux

Use `:` as the classpath separator:

```sh
javac -encoding UTF-8 -d out -sourcepath src src/presentation/POOBvsZOMBIESGUI.java
java -cp "out:src" presentation.POOBvsZOMBIESGUI
```

The compile command has been verified successfully; `javac` reports an unchecked-operations note in the legacy game coordinator. `out/` is Git-ignored. There is not yet a configured automated test suite.

## Repository structure

```text
.
├── astah/PoobVsZombies.asta          # Existing UML model; preserve
├── backend/README.md                 # Spring Boot target scaffold documentation
├── frontend/README.md                # Angular/Phaser and desktop target documentation
├── src/                              # Existing, preserved Swing application
│   ├── domain/                       # 22 legacy classes to characterize/extract
│   ├── presentation/                 # 2 legacy Swing classes
│   └── resources/                    # Existing images and fonts
├── .gitignore
├── ARCHITECTURE.md
└── README.md
```

The migration is additive: do not delete the legacy source or rewrite its Git history. Keep it as a verifiable reference until the new engine and online client meet agreed acceptance criteria.
