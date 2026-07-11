# Device Command Execution Flow

This page traces the full call chain from a Matter cluster handler — triggered by an Apple Home action or any Matter controller — all the way to a wire-level MQTT publish or TCP socket write.

---

## Overview

```
Matter cluster command
  → RoborockVacuumCleaner (handler registration)
    → BehaviorDeviceGeneric.executeCommand()
      → behaviorFactory command handler
        → ModeHandlerRegistry.handle()
          → specific ModeHandler
            → RoborockService
              → MessageRoutingService
                → MessageDispatcher (V10 / Q7 / Q10)
                  → ClientRouter.send()
                    → MQTT client or local TCP client
```

---

## Step 1 — Matter Cluster Handler

Source: `src/types/roborockVacuumCleaner.ts`

`RoborockVacuumCleaner` extends `RoboticVacuumCleaner` (the Matterbridge base class). During device configuration, command handlers are wired via `robot.configureHandler(behaviorHandler)`:

| Matter Command          | Forwarded As                                              |
| ----------------------- | --------------------------------------------------------- |
| `changeToMode(newMode)` | `behaviorHandler.executeCommand(CHANGE_TO_MODE, newMode)` |
| `selectAreas(newAreas)` | `behaviorHandler.executeCommand(SELECT_AREAS, areas)`     |
| `pause`                 | `behaviorHandler.executeCommand(PAUSE)`                   |
| `resume`                | `behaviorHandler.executeCommand(RESUME)`                  |
| `goHome`                | `behaviorHandler.executeCommand(GO_HOME)`                 |
| `stop`                  | `behaviorHandler.executeCommand(STOP)`                    |

---

## Step 2 — BehaviorDeviceGeneric

Source: `src/behaviors/BehaviorDeviceGeneric.ts:38-47`

`BehaviorDeviceGeneric<Commands>` holds a `Map` of command name → handler function. `executeCommand(cmd, ...args)` looks up the handler and calls it. This is the decoupling point between the Matter layer and the Roborock domain logic.

---

## Step 3 — Command Handler Dispatch

Source: `src/share/behaviorFactory.ts`

The `CHANGE_TO_MODE` handler:

1. Looks up the activity label from `runModeMap[newMode]` or `config.cleanModes[newMode]`.
2. Calls `config.registry.handle(duid, newMode, activity, context)` — delegates to `ModeHandlerRegistry`.

Common commands (`pause`, `resume`, `goHome`, `selectAreas`, `identify`, `stop`) are registered via `registerCommonCommands(...)` and call `RoborockService` directly.

---

## Step 4 — ModeHandlerRegistry

Source: `src/behaviors/roborock.vacuum/core/modeHandlerRegistry.ts`

The registry holds an ordered list of `ModeHandler` implementations. When `handle(duid, mode, activity, context)` is called, it iterates the list and delegates to the first handler where `canHandle(mode, activity)` returns `true`.

Handlers are registered in priority order:

| Handler                   | Condition                              |
| ------------------------- | -------------------------------------- |
| `CleaningModeHandler`     | activity = "Cleaning"                  |
| `IdleModeHandler`         | activity = "Idle"                      |
| `GoVacationHandler`       | mode = 99                              |
| `SmartPlanHandler`        | device supports SmartPlan and mode = 4 |
| `DefaultCleanModeHandler` | clean mode change (default)            |
| `PresetCleanModeHandler`  | preset-specific logic                  |
| `CustomCleanModeHandler`  | custom mode parameter overrides        |

---

## Step 5 — Handler → RoborockService

Each handler translates the abstract command into a concrete `RoborockService` call:

| Handler                   | Service Call                                          | Wire Command                        |
| ------------------------- | ----------------------------------------------------- | ----------------------------------- |
| `CleaningModeHandler`     | `roborockService.startClean(duid)`                    | `{ type: 'global' }` → `app_start`  |
| `IdleModeHandler`         | `roborockService.pauseClean(duid)`                    | `app_pause`                         |
| `DefaultCleanModeHandler` | `roborockService.changeCleanMode(duid, setting)`      | `set_custom_mode` or DPS equivalent |
| `GoVacationHandler`       | `roborockService.stopAndGoHome(duid)`                 | `app_charge`                        |
| Room cleaning             | `roborockService.startRoomCleaning(duid, roomIds, 1)` | `app_segment_clean`                 |
| Routine                   | `iotApi.startScene(routineId)`                        | HTTP POST `user/scene/{id}/execute` |

### CleanCommand / CleanSelection Discriminated Unions

Source: `src/model/CleanCommand.ts`

```typescript
type CleanCommand =
  | { type: 'routine'; routineId: number }
  | { type: 'room'; roomIds: number[] }
  | { type: 'global' };

type CleanSelection =
  | { type: 'routine'; areaId: number }
  | { type: 'room'; roomId: number };
```

When `selectAreas` is called with areas containing IDs ≥ `SCENE_AREA_ID_MIN` (5000), these are treated as routines rather than rooms.

---

## Step 6 — MessageRoutingService

Source: `src/services/messageRoutingService.ts`

`MessageRoutingService` holds a `Map<string, AbstractMessageDispatcher>` keyed by device `duid`. All `RoborockService` command methods delegate through this service to find the correct dispatcher for the target device.

---

## Step 7 — MessageDispatcher

Three dispatcher implementations handle protocol differences:

| Dispatcher             | Protocol                         | Command Style                                                                                                                                                            |
| ---------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `V10MessageDispatcher` | `pv = "1.0"` or `"L01"`          | Named RPC methods: `app_start`, `app_pause`, `app_resume`, `app_charge`, `app_stop`, `app_segment_clean`, `set_custom_mode`, `set_water_box_custom_mode`, `set_mop_mode` |
| `Q7MessageDispatcher`  | `pv = "B01"`, model suffix `sc*` | B01 protocol DPS keys (numeric) rather than named RPC methods                                                                                                            |
| `Q10MessageDispatcher` | `pv = "B01"`, model suffix `ss*` | B01 protocol DPS keys                                                                                                                                                    |

---

## Step 8 — ClientRouter.send()

Source: `src/roborockCommunication/routing/clientRouter.ts:89-95`

The routing decision for each outbound message:

1. If `request.secure = true` → always sends via `mqttClient.send()` (no local fallback).
2. If `request.secure = false` → calls `getLocalClient(duid)`:
   - No local client registered → falls back to MQTT.
   - Local client `isReconnecting()` → falls back to MQTT (logged at debug level).
   - Local client `!isReady()` → falls back to MQTT.
   - Otherwise → sends via the local TCP client.

---

## Step 9 — Wire Serialization

`AbstractClient.sendInternal`:

1. Calls `serializer.serialize(duid, request)` → produces an encrypted binary frame.
2. The frame format: version header + sequence + nonce + timestamp + protocol + payload length + encrypted payload + CRC32.
3. Sent via:
   - **Local**: TCP socket write to device IP on port 58867.
   - **MQTT**: publish to topic `rr/m/i/{rriotU}/{mqttUsername}/{duid}`.

See [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) for full encryption details per protocol version.

---

## Verified Device Responses (Raw Command Reference)

Exploratory captures of raw/custom RPC methods sent via the CLI's `custom` command, verified against a real device. These commands are **not currently wired into any dispatcher, service, or handler in this codebase** — they are reference data only, kept for potential future use.

### `app_get_clean_estimate_info`

- **Status**: not used anywhere in the plugin's dispatcher/service layer. Exploratory only.
- **Verified**: 2026-07-11, real S8-family device, `V10MessageDispatcher`, MQTT transport.
- **CLI invocation**:

```
npm run cli -- --command custom --duid <duid> --method app_get_clean_estimate_info --params '[]'
```

- **Real device response — idle sample** (vacuum idle, not cleaning — hence all-zero values):

```json
{
  "clean_estimate": {
    "total_area": 0,
    "remaining_area": 0,
    "total_battery": 0,
    "remaining_battery": 0,
    "total_time": 0,
    "remaining_time": 0,
    "resume_wait_time": 0,
    "count": 0,
    "percent": 0,
    "clean_time_rate": "0.00",
    "battery_consumption_rate": "0.00"
  }
}
```

- **Real device response — cleaning-in-progress sample** (same device/dispatcher/transport, captured 2026-07-11 while the vacuum was actively cleaning, 9% into the run):

```
node dist/cli.js --command custom --duid <duid> --method app_get_clean_estimate_info --params []
```

```json
{
  "clean_estimate": {
    "total_area": 37272500,
    "remaining_area": 33875000,
    "total_battery": 43,
    "remaining_battery": 39,
    "total_time": 3354,
    "remaining_time": 3048,
    "resume_wait_time": 0,
    "count": 1,
    "percent": 9,
    "clean_time_rate": "90.00",
    "battery_consumption_rate": "0.63"
  }
}
```

Comparing the two samples: `percent` (9) tracks progress through the run, `total_area`/`total_time`/`total_battery` populate with plan totals (area in mm², time in seconds, battery in percent), and `remaining_*` fields count down from those totals as cleaning progresses. `count` reflects the clean pass number. `clean_time_rate` and `battery_consumption_rate` appear to be derived percentage-style ratios (meaning unconfirmed; note as unverified interpretation, not fact).

Potential future use: a richer `estimatedEndTime`/progress data source (see [Estimated End Time](Constants-Reference#estimated-end-time) constants and [Service Area Update](Service-Area-Update)). Both idle and in-progress shapes are now captured; further verification would be needed to confirm exact unit semantics for `total_area`/`remaining_area`.

### `get_clean_sequence`

- **Status**: raw/custom command — not wired into any dispatcher in this codebase. Unrelated to the plugin's own `CleanSequenceType` enum despite the similar name, which is a local Persist/OneTime concept, not this wire command.
- **Verified**: 2026-07-11, real S8-family device, `V10MessageDispatcher`, MQTT transport.
- **CLI invocation**:

```
node dist/cli.js --command custom --duid <duid> --method get_clean_sequence --params [] --debug
```

- **Real device response** (raw MQTT deserialized body, via `--debug` log):

```
{ data: { 102: { id: 17474, result: [ 4, 2, 3, 1 ] } } }
```

So the actual result payload is `result: [4, 2, 3, 1]` — likely a room/segment ID ordering sequence (meaning unconfirmed; note this as unverified interpretation, not fact).
