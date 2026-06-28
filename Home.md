# Matterbridge Roborock Vacuum Plugin — Wiki

Plugin integrating Roborock vacuum cleaners into the Matter ecosystem via Matterbridge. Enables control through Apple Home and other Matter-compatible apps.

---

## Architecture & Reference

- [Code Structure](Code-Structure) — Full architecture overview, directory layout, module responsibilities, data flow, and design patterns
- [Authentication Flow](Authentication-Flow) — Roborock auth flow with diagram (login, token refresh, 2FA)
- [Service Area Update](Service-Area-Update) — Logic for `handleServiceAreaUpdate`, Matter attribute mapping, Apple Home display behavior

---

## Refactoring & Design Notes

- [Refactoring Recommendations](Refactoring-Recommendations) — Identified improvement areas and architectural notes

---

## Completed Implementation Plans

| Plan | Status | Description |
|------|--------|-------------|
| [Fire-and-Forget Architecture](Plan-Fire-and-Forget) | ✅ Done | Replace `PendingResponseTracker` with push-pipeline pattern — overview |
| [Fire-and-Forget V2 (Detailed)](Plan-Fire-and-Forget-V2) | ✅ Done | Phase-by-phase implementation guide with exact code changes |
| [Fire-and-Forget Tasks](Tasks-Fire-and-Forget) | ✅ Done | Task checklist tracking all 3 phases (Phases 1–3) |
| [PlatformRunner Split](Plan-PlatformRunner-Split) | ✅ Done | Extract private handler methods to `src/runtimes/handlers/` |
| [CleanModeConfig Split](Plan-CleanModeConfig-Split) | ✅ Done | Split `cleanModeConfig.ts` into focused submodules |

---

## Feature Plans

- [Email Notification Plan](Email-Notification-Plan) — Planned email notification support via SMTP/SendGrid

---

## Domain Reference Pages

Detailed reference documentation for each functional domain of the plugin.

| Page | Description |
|------|-------------|
| [Startup & Initialization](Startup-Initialization) | `onStart`, `onConfigure`, `onShutdown` sequences in `src/module.ts` |
| [Device Command Execution](Device-Command-Execution) | Full call chain from Matter cluster handler to wire-level MQTT/TCP |
| [Clean Mode Domain](Clean-Mode-Domain) | All clean modes, numeric IDs, `CleanModeConfig` shape, capability registry, mode resolution |
| [MQTT & Local Communication](MQTT-Local-Communication) | `ClientRouter` routing, MQTT connection, local UDP discovery, local TCP client, reconnection |
| [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) | Message header, protocol enum, encryption per version, DPS key scheme, `MessageDeserializer` flow |
| [Device Discovery & Filtering](Device-Discovery-Filtering) | Cloud fetch, `Home` entity, whitelist, unsupported model exclusion, server mode, `DeviceRegistry` |
| [Matterbridge Device Registration](Matterbridge-Device-Registration) | What a "robot" is, creation/registration flow, Matter clusters, `BehaviorDeviceGeneric` |
| [Polling & Real-Time Connection](Polling-Real-Time-Connection) | `PollingService`, burst polling, watchdog, cloud-polling skip condition |
| [Scene & Routine Domain](Scene-Routine-Domain) | Roborock scenes, mapping to Matter `ServiceArea`, how routines are triggered |
| [Error Handling & Reporting](Error-Handling-Reporting) | `VacuumErrorCode` → `ErrorState` table, `DockStationStatus` bit-fields, `errorStateHandler` flow, email notifications |
| [Configuration Domain](Configuration-Domain) | All config sections, `MatterOverrideSettings`, `CleanModeSettings`, `PlatformConfigManager`, schema file |
| [CLI Tool](CLI-Tool-Domain) | Full command list, authentication path, connection logic, session file format |
| [Supporting Domains](Supporting-Domains) | Battery helpers, state resolver, Matter state names, filter logger, `ServiceContainer` / DI |
