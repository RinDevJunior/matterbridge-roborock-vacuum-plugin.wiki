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
