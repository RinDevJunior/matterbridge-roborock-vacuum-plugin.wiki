# Matterbridge Device Registration

This page explains what a "robot" endpoint is, how `DeviceConfigurator` creates and registers it with Matterbridge, which Matter clusters are exposed on each endpoint, and how command handling is wired through `BehaviorDeviceGeneric`.

---

## What a "Robot" Is

A **robot** is an instance of `RoborockVacuumCleaner`, which extends `RoboticVacuumCleaner` from `matterbridge/devices`. `RoboticVacuumCleaner` is itself a `MatterbridgeEndpoint` subclass that comes pre-configured with the RVC device type and a standard set of Matter clusters. Each physical Roborock vacuum becomes one robot endpoint on the Matter fabric.

---

## Creation and Registration Flow

Source: `src/platform/deviceConfigurator.ts:85-138`

For each vacuum that passes the discovery filter, `DeviceConfigurator.configureDevice` follows these steps:

### 1. Resolve Initial Areas

Before the Matter endpoint is created:

```typescript
roborockService.setDeviceRooms(vacuum.duid, homeData.rooms);
const resolved = await roborockService.resolveInitialAreas(vacuum.duid);
const supportedAreas = resolved.supportedAreas;
const supportedMaps = resolved.supportedMaps;
```

`resolveInitialAreas` performs a **synchronous bootstrap** (always uses query-response `getMapInfo` / `getRoomMap`, even when `enableLiveMapUpdates` is on). When `enableMultipleMap` is enabled, it prefetches rooms for every physical map via `switchMap` + `ensureAreasForMap`, then restores the original active map and re-sorts areas by `mapId`. See [Room / Map Sync Flow](Room-Map-Sync-Flow) §1.

### 2. Instantiate the Endpoint

```typescript
new RoborockVacuumCleaner(vacuum, homeInfo, configManager, roborockService, log, supportedAreas, supportedMaps, restoredRun?)
```

`restoredRun` (optional `RestoredRunSeed`) is only passed when a saved cleaning run was validated on startup (V1, `enablePersistCleaningState` on). See [Startup & Initialization](Startup-Initialization) and [Types & Message Contracts](Types-Message-Contracts).

The constructor immediately calls `getSupportedCleanModes`, `getOperationalStates`, and `getRunModeOptions` to populate the cluster's initial attribute values from the device model and feature flags. Pre-resolved areas/maps are written to the `ServiceArea` cluster at construction time.

### 3. Register the Areas Listener

An areas listener callback is registered with `registerAreasListener()` (stored by `AreaManagementService`). When the plugin receives updated map or room data (e.g. after a room rename), the callback pushes new `supportedMaps` and `supportedAreas` values to the Matter `ServiceArea` cluster on this endpoint. Routines (when `showRoutinesAsRoom` is enabled) are appended from `getSupportedRoutines` cache with pseudo-map `ROUTINE_MAP_ID` (999).

### 4. Configure Behavior

`configureBehavior(...)` returns a `BehaviorDeviceGeneric` instance pre-loaded with all command handlers for this device. The behavior configuration includes the `ModeHandlerRegistry`, clean mode list, and run mode configs. See [Device Command Execution](Device-Command-Execution) for the dispatch chain.

### 5. Wire Command Handlers

`robot.configureHandler(behaviorHandler)` connects each Matter cluster command to the corresponding `BehaviorDeviceGeneric` handler.

### 6. Register with Matterbridge (`addDevice`)

`addDevice(rvc)` performs the final platform registration:

1. Sets version metadata on the endpoint.
2. Applies `MatterOverrideSettings` if `overrideMatterConfiguration` is enabled in config (vendor name, vendor ID, product name, product ID).
3. Creates an `Identify` cluster with 5-second duration and `AudibleBeep` effect type.
4. Creates a `BridgedDeviceBasicInformation` cluster with serial number and vendor info.
5. Calls `platform.registerDevice(rvc)` — registers the endpoint with the Matterbridge platform, which adds the `bridgedNode` device type if it is missing.
6. Calls `registry.registerRobot(rvc)` — stores the robot in the internal `DeviceRegistry` keyed by `duid`.

---

## Matter Clusters on Each Endpoint

| Cluster                         | Purpose                                                                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `RvcRunMode`                    | Exposes run modes: Idle, Cleaning, Mapping                                                                                                      |
| `RvcCleanMode`                  | All supported clean mode entries for this device (vacuuming, mopping, combo modes)                                                              |
| `RvcOperationalState`           | Current operational state (Docked, Cleaning, Charging, etc.) and error state                                                                    |
| `PowerSource`                   | Battery level percentage and charge state                                                                                                       |
| `ServiceArea`                   | Supported maps, supported areas (rooms), current area, selected areas, and routines                                                             |
| `BridgedDeviceBasicInformation` | Serial number, vendor name/ID, product name/ID, software version                                                                                |
| `Identify`                      | Audible beep identification (5-second duration)                                                                                                 |
| `Descriptor`                    | Device type list (RVC device type + bridged node)                                                                                               |
| `HepaFilterMonitoring`          | V1 only, when `enableFilterMonitoring` is on: filter condition % and change indication (see [Feature Flags](Feature-Flags-Device-Capabilities)) |

---

## BehaviorDeviceGeneric and behaviorFactory

### BehaviorDeviceGeneric

`BehaviorDeviceGeneric<Commands>` is a typed command registry. It exposes:

- `setCommandHandler(cmd, handler)` — registers a handler for a named command.
- `executeCommand(cmd, ...args)` — looks up and invokes the registered handler.

This class is the decoupling layer between the Matter cluster interface and Roborock domain logic.

### configureBehavior / behaviorFactory

`configureBehavior(...)` calls `buildBehaviorConfig(model, featureSet, newFeatureSet)`:

1. Checks `hasSmartPlan(model, featureSet, newFeatureSet)` to determine if SmartPlan mode (4) should be included. SmartPlan is gated on the `is_smart_clean_mode_set_supported` feature flag decoded from the device's feature sets.
2. Builds a `ModeHandlerRegistry` with handlers registered in priority order.
3. Returns a `BehaviorConfig { name, cleanModes, cleanSettings, runModeConfigs, registry }`.

The factory then registers:

- **`CHANGE_TO_MODE`**: routes through `ModeHandlerRegistry` for mode-specific handling.
- **Common commands**: `pause`, `resume`, `goHome`, `selectAreas`, `identify`, `stop` — each calls the corresponding `RoborockService` method directly.

---

## RoborockVacuumCleaner Fields

Source: `src/types/roborockVacuumCleaner.ts`

| Field               | Type                             | Description                                                                                |
| ------------------- | -------------------------------- | ------------------------------------------------------------------------------------------ |
| `device`            | `Device`                         | Raw cloud device data (model, localKey, protocol version, scenes)                          |
| `homeInfo`          | `HomeEntity`                     | Active map ID and room map from the Roborock cloud                                         |
| `dockStationStatus` | `DockStationStatus \| undefined` | Last known dock station status (bit-field, see [Error Handling](Error-Handling-Reporting)) |
| `cleanModeSetting`  | `CleanModeSetting \| undefined`  | Last known clean settings reported by the device                                           |
| `lastUpdateAt`      | `number \| null`                 | Timestamp of the last real-time status update (used by the watchdog)                       |
