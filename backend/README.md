# Backend — Spring Boot target

## Role

This directory is the planned home for the authoritative Java + Spring Boot game server. The server will host a framework-independent game engine, application services, REST controllers, and Spring WebSocket/STOMP adapters. The current directory is documentation-only: no Spring Boot application, build file, API implementation, or persistence has been added yet.

## Communication model

- **REST** will support lobby management, player profiles, and custom plant loadouts. Match setup may also use REST once its contract is specified.
- **Spring WebSockets with STOMP** will carry live match commands and server-originated state/events.
- Each active match will be advanced by a fixed-tick server loop. The server validates and sequences player commands, owns game outcomes, and publishes versioned updates or snapshots. Clients render and reconcile to server state; they do not run a competing authoritative simulation. Network latency remains a reality and must be handled through protocol/reconnect design.

Endpoint paths, authentication, persistence, tick frequency, multi-instance match ownership, and message schemas are implementation decisions. Do not treat them as existing capabilities until implemented and tested.

## Engine extraction

The legacy source has 22 `domain` package classes, but they are not all pure or server-ready: many reference Swing/AWT controls, image assets, and component geometry. Extract and characterize their rules rather than copying the old classes unchanged. In particular:

- Decompose `POOBvsZOMBIES` into UI-independent match state/rules and application use cases.
- Refactor `Plant`, `Zombie`, `Projectile`, concrete variants, `Collectable`, and `LawnMower` to use entity IDs, grid coordinates, and domain collision values instead of Swing components and AWT visual geometry.
- Adapt `PlantMachine` and `ZombieMachine` behind explicit strategy interfaces rather than coupling strategies to the legacy coordinator.
- Keep Spring, transport DTOs, persistence, timing adapters, and client assets outside the core engine.

The target entity/content design uses approved data-driven archetype definitions plus Factory, Strategy, and composable Ability/Component behavior. This should accommodate current types, future classic plants, existing original content such as `ECIPlant` and `POOmba`-related mechanics, status effects, and multi-lane attacks without scattering type switches. Executable gameplay behavior remains reviewed Java code; user loadouts reference validated content IDs rather than supply executable logic.

## Proposed source layout

```text
backend/
├── README.md
├── build.gradle or pom.xml             # choose when bootstrapping Spring Boot
└── src/
	├── main/java/.../domain/           # Plain Java match model and rules
	├── main/java/.../application/      # Use cases and match orchestration
	├── main/java/.../api/rest/         # REST controllers and DTOs
	├── main/java/.../api/stomp/        # STOMP commands, subscriptions, publishers
	├── main/java/.../infrastructure/  # Clock, persistence, match ownership/adapters
	└── test/java/...                  # Domain, use-case, API, and integration tests
```

The existing Java Swing application remains under `../src/` and is not changed by this scaffold. See [ARCHITECTURE.md](../ARCHITECTURE.md) for the full migration mapping and consistency considerations.
