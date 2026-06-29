# Supporting Domains

This page covers miscellaneous supporting modules: battery and run-mode helpers, the state resolver, Matter state name utilities, sensitive-data log filtering, deprecated handlers, `DockInfo`, and the `ServiceContainer` dependency injection system.

---

## Battery & Run Mode Helpers

Source: `src/initialData/`

These small utility modules translate raw device values into Matter cluster values.

### `getBatteryStatus.ts`

- **`getBatteryStatus(pct: number)`** → `PowerSource.BatChargeLevel`:
  - `≥ 70%` → `Ok`
  - `≥ 40%` → `Warning`
  - `< 40%` → `Critical`
- **`getBatteryState(state, pct)`** → `PowerSource.BatChargeState` (charging, not charging, unknown).

### `getSupportedRunModes.ts`

- **`getRunningMode(modeTag)`** → looks up the run mode number from `baseRunModeConfigs` by `ModeTag`. Used to resolve which `RvcRunMode` number corresponds to a given cluster mode tag (e.g. `Cleaning`, `Idle`, `Mapping`).

### `getOperationalStates.ts`

- **`getOperationalStates()`** → returns the full list of `RvcOperationalState.OperationalStateStruct` entries used to initialize the cluster. Also provides DSS error mapping helper functions used by `errorStateHandler`.

### `regionUrls.ts`

Maps the `region` config string to the base Roborock API URL:

| Region | Base URL                 |
| ------ | ------------------------ |
| `US`   | `https://aiot2-...`      |
| `EU`   | `https://aiot2-...eu...` |
| `CN`   | `https://aiot2-...cn...` |
| `RU`   | `https://aiot2-...ru...` |

---

## State Resolution

Source: `src/share/stateResolver.ts`

`resolveDeviceState(message: StatusChangeMessage)` converts the raw Roborock device status into a `ResolvedState { runMode, operationalState, operationalError? }` for the Matter cluster.

The resolver implements a **48-row priority matrix** with three tiers:

### Tier 1 — Status Override Rules (highest priority)

These statuses produce a fixed state regardless of any other flags:

| Status                  | Result                                        |
| ----------------------- | --------------------------------------------- |
| `Sleeping`              | Idle run mode, Idle operational state         |
| `Idle`                  | Idle run mode, Idle operational state         |
| `InError`               | Error operational state                       |
| `ChargingError`         | Error operational state                       |
| `EmptyingDustContainer` | Cleaning run mode, specific operational state |
| `WashingTheMop`         | Cleaning run mode                             |
| `GoingToWashTheMop`     | SeekingCharger                                |
| `Mapping`               | Mapping run mode                              |

### Tier 2 — Cleaning Status Special Overrides

When the status is any cleaning variant, secondary flags take precedence:

| Flag                          | Overrides To     |
| ----------------------------- | ---------------- |
| `isLocating` or `isExploring` | `UpdatingMaps`   |
| `inWarmup`                    | `CleaningMop`    |
| `inReturning`                 | `SeekingCharger` |

### Tier 3 — Modifier Priority Chain

Applied after Tier 2 for remaining cases:

| Modifier                       | Result           |
| ------------------------------ | ---------------- |
| `inReturning`                  | `SeekingCharger` |
| `isExploring`                  | Mapping run mode |
| `inFreshState` (Charging only) | Idle / Docked    |

> **Note**: `stateResolver` is used only for **V1/V10 devices**. B01 devices (Q7/Q10) use direct status-to-state mapping in `B01StatusListener` and do not go through this matrix.

---

## AreaManagementService

Source: `src/services/areaManagementService.ts`

`AreaManagementService` manages room/map data for all connected devices and notifies Matter endpoints when room/map data changes.

**Initialization**: created by `ServiceContainer`, injected into `ConnectionService` and `MapInfoListener`.

| Method                                    | Description                                                                     |
| ----------------------------------------- | ------------------------------------------------------------------------------- |
| `setSupportedAreas(duid, areas)`          | Writes room list to Matter `ServiceArea` cluster (via `areasListener` callback) |
| `setSupportedMaps(duid, maps)`            | Writes map list to `ServiceArea` cluster                                        |
| `getMapInfo(duid)`                        | Fetches and caches current map info; returns `MapInfo \| undefined`             |
| `getRoomMap(duid, activeMap)`             | Fetches raw room mapping; returns `RawRoomMappingData \| undefined`             |
| `startPeriodicRefresh(duid, intervalMs?)` | Starts 5-minute (default) refresh interval for room/map data                    |
| `stopPeriodicRefresh(duid)`               | Clears the refresh interval                                                     |
| `clearAll()`                              | Wipes all in-memory area data and stops all refresh timers                      |

**Callback registration**: `registerAreasListener(duid, callback)` registers a callback fired on every `setSupportedAreas` call. This callback writes the updated room and map lists to the Matter `ServiceArea` cluster attributes.

**Lifecycle**: initialized in `ServiceContainer`. `startPeriodicRefresh` is called after the first successful map data fetch to keep room data fresh.

See [Room / Map Data Pipeline](Room-Map-Data-Pipeline) for the DTO → Model transformation that feeds this service.
See [Room / Map Sync Flow](../docs/room-map-sync-flow.md) §1–2 for initialization and request paths.

---

## Matter State Names

Source: `src/share/matterStateNames.ts`

Pure lookup functions that convert numeric cluster values to human-readable strings for log output:

| Function                         | Returns                                            |
| -------------------------------- | -------------------------------------------------- |
| `getRunModeName(mode)`           | Name for a `RvcRunMode` number                     |
| `getOperationalStateName(state)` | Name for a `RvcOperationalState` value             |
| `getCleanModeName(mode)`         | Name for a `RvcCleanMode` number                   |
| `getOperationalErrorName(error)` | Name for an `RvcOperationalState.ErrorState` value |
| `getRunModeNameV2(mode)`         | Alternate run mode name lookup                     |

`getAllKnownModeConfigs()` is called once at module load time to build a static lookup table used by these functions.

---

## Sensitive Data Filtering

Source: `src/share/filterLogger.ts`

`FilterLogger` is a logger wrapper that redacts sensitive values from log output.

- Wraps an `AnsiLogger` delegate.
- On each `log()` call: applies `sensitiveDataRegexReplacements` to the message string and all additional parameters before forwarding to the delegate.
- Controlled by the `sanitizeSensitiveLogs` config flag — when disabled, `FilterLogger` passes messages through unmodified.

Typical redacted values include auth tokens, `localKey` values, and MQTT credentials.

---

## Deprecated / Stub Modules

### `handleCloudMessage.ts`

This file is entirely commented out. It was the original DPS message handler for cloud-pushed updates. The functionality has been superseded by `V1StatusListener` and `B01StatusListener`. The file is kept as a historical reference but plays no active role.

### `handleLocalMessage.ts`

Contains only `triggerDssError(robot, platform)` — a helper that sets the dock station error state on a robot endpoint. This is called by `errorStateHandler` when processing dock status updates, not as part of the local message path.

---

## DockInfo

Source: `src/roborockCommunication/models/dockInfo.ts`

`DockInfo` is a thin wrapper class around a `DockType` enum value. Beyond its constructor, it has no methods. It serves as a typed placeholder for dock-type-specific logic that may be added in the future.

---

## ServiceContainer / Dependency Injection

Source: `src/services/serviceContainer.ts`

`ServiceContainer` is the composition root of the plugin's service layer. It wires all services together at construction time:

| Service                     | Responsibility                                                        |
| --------------------------- | --------------------------------------------------------------------- |
| `ClientManager`             | Owns `ClientRouter` lifecycle; one instance per `UserData`            |
| `MessageRoutingService`     | Routes commands to the correct `AbstractMessageDispatcher` per device |
| `AreaManagementService`     | Manages room/map data and notifies endpoints on changes               |
| `ConnectionService`         | Orchestrates device registration and MQTT/local connection setup      |
| `PollingService`            | Manages local polling intervals per device                            |
| `DeviceManagementService`   | Fetches device/home data from the Roborock cloud API                  |
| `AuthenticationCoordinator` | Manages the Roborock authentication lifecycle                         |

`RoborockService` is a **facade** over `ServiceContainer` — all plugin code (module, deviceConfigurator, platformRunner) calls `RoborockService` methods, which delegate to the appropriate service internally.

After establishing a new device connection, `synchronizeMessageClients()` propagates the updated `ClientRouter` reference to all services that hold one, ensuring consistent routing without requiring services to re-query the container.
