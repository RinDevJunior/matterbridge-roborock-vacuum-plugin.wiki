# Matterbridge Roborock Vacuum Plugin — Wiki

Plugin integrating Roborock vacuum cleaners into the Matter ecosystem via Matterbridge. Enables control through Apple Home and other Matter-compatible apps.

---

## Architecture & Reference

- [Code Structure](Code-Structure) — Full architecture overview, directory layout, module responsibilities, data flow, and design patterns
- [Authentication Flow](Authentication-Flow) — Roborock auth flow with diagram (login, token refresh, 2FA)
- [Service Area Update](Service-Area-Update) — Logic for `handleServiceAreaUpdate`, Matter attribute mapping, Apple Home display behavior
- [Status Update Flow](Status-Update-Flow) — Device status push vs polling, handler dispatch pipeline
- [Room / Map Sync Flow](Room-Map-Sync-Flow) — Map and room fetch, push to Matter ServiceArea cluster

---

## Message & Protocol Flow

| Page                                                                           | Description                                                                         |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline)                         | PlatformRunner dispatch to handler functions; burst polling trigger                 |
| [Message Listeners Architecture](Message-Listeners-Architecture)               | Broadcaster/listener pub-sub pattern; V1/B01/MapInfo listener detail                |
| [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing) | V10/Q7/Q10 dispatcher selection; protocol-specific field encoding                   |
| [Feature Flags & Device Capabilities](Feature-Flags-Device-Capabilities)       | `featureSetDecoder` Groups A–G; feature-flag-gated clean modes                      |
| [Room / Map Data Pipeline](Room-Map-Data-Pipeline)                             | DTO → Mapper → application model transformation; `AreaManagementService` endpoint   |
| [B01 Map Parsing](B01-Map-Parsing)                                             | B01 protobuf map decode; Phase 1 CLI pose probe (`b01-pose-info`); Phase 2 deferred |

---

## Implemented Features

- [Email Notifications](Email-Notifications) — SMTP alerts for connection lifecycle events (opt-in)

## Documentation Backlog

Planned wiki pages (see main-repo `docs/wiki-gap-checklist/wiki-gap-checklist.md`):

| Page                            | Description                                               |
| ------------------------------- | --------------------------------------------------------- |
| Home Data Sync Runtime          | Cloud polling fallback via `updateFromHomeData`           |
| Protocol Builders & Serializers | Outbound message encoding per protocol version            |
| Types & Message Contracts       | `NotifyMessageTypes`, `MessagePayload`, shared interfaces |
| Error Class Hierarchy           | Typed errors vs Matter operational errors                 |
| Constants Reference             | Timeouts, thresholds, plugin metadata                     |
| Supported Devices               | Tested models and how to add new ones                     |
| Testing Guide                   | Vitest layout, mocks, conventions                         |
| Troubleshooting                 | Known issues (e.g. stuck at updating)                     |

---

## Domain Reference Pages

Detailed reference documentation for each functional domain of the plugin.

| Page                                                                 | Description                                                                                                           |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| [Startup & Initialization](Startup-Initialization)                   | `onStart`, `onConfigure`, `onShutdown` sequences in `src/module.ts`                                                   |
| [Device Command Execution](Device-Command-Execution)                 | Full call chain from Matter cluster handler to wire-level MQTT/TCP                                                    |
| [Clean Mode Domain](Clean-Mode-Domain)                               | All clean modes, numeric IDs, `CleanModeConfig` shape, capability registry, mode resolution                           |
| [MQTT & Local Communication](MQTT-Local-Communication)               | `ClientRouter` routing, MQTT connection, local UDP discovery, local TCP client, reconnection                          |
| [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format)     | Message header, protocol enum, encryption per version, DPS key scheme, `MessageDeserializer` flow                     |
| [Device Discovery & Filtering](Device-Discovery-Filtering)           | Cloud fetch, `Home` entity, whitelist, unsupported model exclusion, server mode, `DeviceRegistry`                     |
| [Matterbridge Device Registration](Matterbridge-Device-Registration) | What a "robot" is, creation/registration flow, Matter clusters, `BehaviorDeviceGeneric`                               |
| [Polling & Real-Time Connection](Polling-Real-Time-Connection)       | `PollingService`, burst polling, watchdog, cloud-polling skip condition                                               |
| [Scene & Routine Domain](Scene-Routine-Domain)                       | Roborock scenes, mapping to Matter `ServiceArea`, how routines are triggered                                          |
| [Error Handling & Reporting](Error-Handling-Reporting)               | `VacuumErrorCode` → `ErrorState` table, `DockStationStatus` bit-fields, `errorStateHandler` flow, email notifications |
| [Configuration Domain](Configuration-Domain)                         | All config sections, `MatterOverrideSettings`, `CleanModeSettings`, `PlatformConfigManager`, schema file              |
| [CLI Tool](CLI-Tool-Domain)                                          | Full command list, authentication path, connection logic, session file format                                         |
| [Supporting Domains](Supporting-Domains)                             | Battery helpers, state resolver, Matter state names, filter logger, `ServiceContainer` / DI                           |
