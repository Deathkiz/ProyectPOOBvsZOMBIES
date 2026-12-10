# Architecture Assessment and Target Design

## Status and source inventory

This document distinguishes verified repository code from the target design. Today the project is a Java Swing application; Spring Boot services, REST endpoints, STOMP messaging, Angular, Phaser, and desktop packaging are planned and have not yet been implemented. `src/` and `astah/PoobVsZombies.asta` are the preserved legacy baseline.

The legacy source has 22 classes in `src/domain/` and 2 in `src/presentation/`. The `domain` package is a package name, not a claim that those 22 classes are already UI-independent: many directly depend on Swing or AWT. Migration must extract and adapt them rather than move them unchanged into a server.

## Current class responsibilities and coupling

### Current `domain` classes and intended Spring Boot engine mapping

| Existing class(es) | Verified current role/coupling | Target engine responsibility |
|---|---|---|
| `POOBvsZOMBIES` | Match coordinator: board arrays, resources, row updates, entity creation, horde generation, score/result rules; stores `JLayeredPane`, `JButton`s, and `Rectangle`s. | Extract rule/state responsibilities into a framework-independent `Match` aggregate/engine and application use cases. Keep Spring transport and visual concerns outside it. |
| `Plant`, `Zombie` | Abstract bases for health, cost, update/death, with Swing references and AWT geometry. | UI-neutral entity contracts/state. Replace component lifecycle methods with domain events/state transitions. |
| `Basic`, `Brainstein`, `BucketHead`, `ConeHead`, `ECIZombie` | Zombie variants; constructors and behavior use buttons/layered panes, images, geometry and/or game collections. | Zombie archetypes/configuration plus composable behaviors/abilities and server-owned state. |
| `Sunflower`, `Peashooter`, `Wallnut`, `PotatoMine`, `ECIPlant` | Plant variants; use Swing controls, image icons and visual geometry in current implementations. | Plant archetypes with data-driven stats and ability components; preserve existing rules while extracting them. `ECIPlant` is an existing custom-designed plant, not a generalized custom-content system. |
| `Sun`, `Brain` | Collectable/resource entities that load image assets and position themselves through Swing/AWT objects. | Resource-drop domain state and collection events; sprite selection belongs to the client. |
| `Pea`, `POOmba` | Projectile/effect-like classes using AWT/Swing visuals and position. | UI-neutral projectile/area-effect mechanics; `POOmba` behavior should be characterized from existing code before designing a generalized ability. |
| `Projectile` | Abstract projectile contract, with an AWT `Rectangle` hitbox. | Projectile state, collision geometry and behavior independent of AWT. |
| `Collectable` | Abstract serializable collectable contract without direct Swing/AWT imports. | Retain or evolve as a UI-neutral resource-drop abstraction. |
| `LawnMower` | Lane utility coupled to Swing components, image assets and AWT positioning. | Lane-defense entity/state with client-rendered appearance. |
| `PlantMachine`, `ZombieMachine` | Decision strategies; no direct Swing imports, but tied to the concrete `POOBvsZOMBIES` coordinator. | Strategy interfaces/implementations consuming explicit snapshots/commands, testable independently and optionally executed by the server. |

The `domain` classes that import Swing and/or AWT are `Basic`, `Brain`, `Brainstein`, `BucketHead`, `ConeHead`, `ECIPlant`, `ECIZombie`, `LawnMower`, `Pea`, `Peashooter`, `Plant`, `POOBvsZOMBIES`, `POOmba`, `PotatoMine`, `Projectile`, `Sun`, `Sunflower`, `Wallnut`, and `Zombie`. In particular, entity code loads `ImageIcon`s, reads Swing component sizes/locations, changes icons, or attaches/removes components. These are explicit decoupling targets.

### Current `presentation` classes and target Angular mapping

| Existing class | Verified current role | Target client responsibility |
|---|---|---|
| `POOBvsZOMBIESGUI` | `JFrame` application; menus/setup, board and controls, match orchestration, update loop, and label/score refresh. | Angular routes/components and application services for lobby/profile/loadout screens, match HUD, and controls. Phaser owns board rendering and animation. The client sends commands and renders authoritative server state. |
| `ColorButton` | Custom-drawn Swing `JButton`. | Angular/HTML controls and CSS; it has no direct server counterpart. |

The existing GUI calls `GAME.update(...)` on its own thread and updates Swing widgets from that thread. It remains a legacy concern and must not be copied as the server timing model.

## Target system context

```text
Angular + TypeScript desktop/web client
        ├─ Angular UI: lobby, player profiles, plant loadouts, match controls/HUD
        ├─ Phaser/HTML5 Canvas: board, sprites, effects, client-side interpolation
        └─ REST for lobby/profile/loadout workflows; STOMP over Spring WebSockets for live matches
                                                                                                                                                        │
                                                                                                                                                        ▼
Spring Boot server (authoritative)
        ├─ REST controllers + WebSocket/STOMP gateways
        ├─ application services and match/session orchestration
        └─ fixed-tick engine → framework-independent domain core
```

## Spring Boot backend design

### Authoritative server and hybrid transport

The planned backend is **Java + Spring Boot**. The server owns match state, validates all player actions, advances game rules, and broadcasts state changes. Clients do not independently simulate authoritative outcomes. This design prevents clients from disagreeing because of separate rule/timing implementations; networking delays still exist, so the client must reconcile its display to server updates rather than promise zero latency or zero visible delay.

- **REST API:** use request/response endpoints for lobby management, player profiles, and custom plant loadouts. Match creation/joining can also use REST for setup, followed by WebSocket subscription for the live session. Define the concrete routes, validation, identity/authentication, and persistence contract during implementation; they are not present in the legacy source.
- **Spring WebSockets with STOMP:** use authenticated/validated client commands and server-published match updates/events on match-scoped destinations. Define message schemas and ordering/versioning before client implementation. Do not expose Java entity instances directly.
- **Fixed-tick server loop:** each active match advances on a controlled server tick, independent of browser frame rate. Process validated commands at tick boundaries (with explicit sequencing/ownership rules), run deterministic update order, then publish snapshots and/or compact events. Choose tick frequency through profiling and playtesting; 60 FPS is a client rendering target, not a server tick commitment.
- **Consistency:** assign each match a single authoritative engine instance/owner, sequence accepted commands and updates, reject invalid/out-of-turn commands, and include match/tick or revision metadata. Clients render the latest accepted state and reconcile after reconnects or missed updates. Multi-instance deployment will require explicit match ownership/coordination; it is not assumed to be solved by WebSockets alone.

### Spring boundaries

```text
backend/src/main/java/.../
        domain/        Match, board, entities, rules, abilities, events; plain Java, no Spring/Swing
        application/   create/join match, submit command, advance tick, profile/loadout use cases
        api/rest/      REST controllers and request/response DTOs
        api/stomp/     STOMP configuration, inbound command handlers, outbound publishers
        infrastructure/clock, persistence, match registry/ownership, serialization adapters
```

This is a proposed organization, not an existing project layout. Keep Spring annotations, transport DTOs, storage, timers, and assets outside the core engine. Use injectable clock/random sources and deterministic tests for rule behavior. Persistence and authentication mechanisms remain implementation decisions.

### Migrating the 22 existing domain-package classes

Treat the existing classes as the behavioral source of truth, not as server-ready POJOs. Extract UI-free state/rules, characterize current behavior with tests, and replace component references with stable entity IDs, row/column coordinates, and domain geometry. Move image loading, screen-relative positioning, and visual cleanup to the client adapter. Separate `POOBvsZOMBIES` orchestration into match state/rules and use cases; adapt `PlantMachine`/`ZombieMachine` to explicit strategy interfaces. The Swing application can then be adapted to a compatibility view/adapter while the browser client is built separately.

## Extensible entity, ability, and content system

Use a **Factory + Strategy / Component** design around the extracted `Plant`, `Zombie`, and `Projectile` concepts. The goal is to support existing archetypes, remaining classic PvZ-style plants, original custom-designed plants such as the existing `ECIPlant` and `POOmba`-related mechanics, and future abilities without growing a giant type-switch in the match loop. This is target design; it does not imply that these patterns or the complete classic roster already exist.

- **Content definitions:** store safe, validated archetype data (stable content ID, display metadata, costs, health, cooldowns, range/target rules, and references to supported abilities) in versioned backend definitions. Keep executable rules in reviewed Java behavior components; do not load arbitrary executable scripts from user loadouts.
- **Factories/registries:** map approved content IDs to archetype definitions and construct entities through factories. Validate that a player's loadout references known, unlocked/allowed IDs and that match rules permit them. Avoid scattering plant/zombie ID switches through controllers and ticks.
- **Strategies:** represent distinct targeting, firing, movement, or trigger policies behind small interfaces (for example target selection or attack strategy). The match engine owns invocation and timing.
- **Composable components/abilities:** attach reusable effects such as direct damage, area damage, resource generation, shielding, slow/other status effects, or multi-lane targeting as approved components. Specify duration, stacking, immunity, target filters, and tick semantics centrally. New abilities should be compositions of existing components where possible; genuinely new mechanics add a tested component rather than special cases throughout the engine.
- **Projectiles and effects:** model movement/collision/impact as domain state and events. A multi-lane attack is a rule targeting multiple lane coordinates, not a rendering trick. The frontend maps entity/effect IDs to sprites and visual effects.
- **Compatibility and balance:** version definitions and protocol-visible IDs, validate them server-side, test interactions and edge cases, and keep client visuals from granting authority over costs, damage, cooldowns, or outcomes.

## Angular, TypeScript, Canvas/Phaser, and desktop packaging

- **Angular + TypeScript:** replace `POOBvsZOMBIESGUI` with a reactive client. Angular owns menus, profile/loadout/lobby workflows, HUD, user input, accessibility, and REST/STOMP client services. Components display server-authoritative game state and issue commands rather than duplicating game rules.
- **Phaser / HTML5 Canvas:** use Phaser for the board scene, sprite animation, effects, and responsive rendering. Render at a target of 60 FPS where device performance allows; interpolate between server updates for visual smoothness without changing authoritative outcomes. Canvas frame rate and fixed server tick rate are separate concerns.
- **Online updates:** REST handles lobby/profile/loadout operations; STOMP subscriptions/commands handle active match play. Define reconnect, resubscription, stale update, and error behavior. Do not assume the client can recover authoritative state without a server snapshot/replay mechanism.
- **Cross-platform desktop:** package the Angular/TypeScript client as a downloadable desktop app with **Electron or Tauri** (choice remains open). Desktop packaging is a client delivery option, not a replacement backend: online play still connects to the Spring Boot service. Keep browser deployment possible through the same Angular client where practical.

## Proposed repository layout

```text
.
├── src/                              # Existing Java Swing application; preserved
│   ├── domain/                       # 22 legacy classes, to be characterized/extracted
│   ├── presentation/                 # 2 legacy Swing classes
│   └── resources/                    # Existing images and fonts
├── astah/PoobVsZombies.asta          # Existing UML model; preserved
├── backend/                          # Planned Spring Boot server
│   ├── README.md                     # Current scaffold documentation
│   └── src/main/java/...             # Future domain/application/API/adapters
├── frontend/                         # Planned Angular + Phaser client
│   ├── README.md                     # Current scaffold documentation
│   ├── src/app/                      # Future Angular UI/services
│   └── src-tauri/                    # Optional future Tauri wrapper
├── ARCHITECTURE.md
└── README.md
```

## Migration principles

1. Preserve and compile the existing Swing application and Astah model throughout extraction.
2. Characterize legacy rules before moving them; create UI-free domain types and deterministic tests.
3. Implement Spring Boot use cases, REST workflows, STOMP messaging, and authoritative fixed-tick processing with explicit protocol contracts.
4. Build Angular/Phaser against those contracts, then add Electron or Tauri packaging and end-to-end multiplayer tests.
5. Retire legacy code only after behavior, multiplayer consistency, and migration acceptance criteria have been reviewed; do not rewrite history.
