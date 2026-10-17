# Runtime Handlers Pipeline

`PlatformRunner` acts as a runtime dispatcher: it receives a `MessagePayload` (a discriminated union on `NotifyMessageTypes`) and routes each message type to one of the handler functions in `src/runtimes/handlers/`.

---

## Handler Inventory

Source: `src/runtimes/handlers/`

| File                     | Function(s)                      | Payload type                            |
| ------------------------ | -------------------------------- | --------------------------------------- |
| `deviceStateHandler.ts`  | `handleDeviceStatusUpdate`       | `StatusChangeMessage`                   |
| `deviceStateHandler.ts`  | `handleDeviceStatusSimpleUpdate` | `{ duid, status: OperationStatusCode }` |
| `batteryStateHandler.ts` | `handleBatteryUpdate`            | `BatteryMessage`                        |
| `errorStateHandler.ts`   | `handleErrorOccurred`            | `DeviceErrorMessage`                    |
| `cleanModeHandler.ts`    | `handleCleanModeUpdate`          | `CleanModeSetting`                      |
| `serviceAreaHandler.ts`  | `handleServiceAreaUpdate`        | `ServiceAreaUpdateMessage`              |
| `serviceAreaHandler.ts`  | `handleActiveMapChanged`         | `{ duid, mapId: number }`               |

`deviceStateHandler.ts` also integrates `operationCompletionTracker.ts` (see below). `serviceAreaHandler.ts` also calls `resetOperationSessionTimers()` from `operationCompletionTracker.ts` at run end, and its `handleServiceAreaUpdate` persists or clears the cleaning-run snapshot in a `finally` (V1 only, behind `enablePersistCleaningState`). See [Service Area Update](Service-Area-Update) for the progress lifecycle and persistence.

---

## Operation Completion Tracking

Source: `src/runtimes/handlers/operationCompletionTracker.ts`, called from `deviceStateHandler.ts`

Tracks cleaning/mapping session timing and emits Matter `RvcOperationalState` `operationCompletion` events when a session ends.

| Function                                                  | Purpose                                                                                                                                                 |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `captureSessionSnapshot(robot)`                           | Reads current `runMode`, `operationalState`, `errorStateId` before a status update                                                                      |
| `captureSessionSnapshotFromResolved(resolvedState)`       | Same, from a `ResolvedState` object                                                                                                                     |
| `trackOperationSessionTiming(robot, before, after)`       | Records session start time; accumulates pause duration when entering/leaving `Paused`                                                                   |
| `maybeEmitOperationCompletion(robot, before, after, log)` | When `runMode` transitions out of Cleaning/Mapping, emits `operationCompletion` with `totalOperationalTime` and `pausedTime`, then resets session state |

The event payload (`OperationalState.OperationCompletionEvent`) includes elapsed seconds and optional paused seconds. Emitted via `robot.triggerEvent(RvcOperationalState, 'operationCompletion', ...)`.

---

## PlatformRunner Dispatch

Source: `src/platformRunner.ts` (`updateRobotWithPayload`, lines 76–127)

`PlatformRunner.updateRobotWithPayload(payload: MessagePayload)` uses a type-safe `switch` on the `NotifyMessageTypes` discriminant:

```
NotifyMessageTypes.ErrorOccurred      → handleErrorOccurred(robot, data, platform)
NotifyMessageTypes.BatteryUpdate      → handleBatteryUpdate(robot, data, platform)
NotifyMessageTypes.DeviceStatus       → handleDeviceStatusUpdate(robot, data, platform) → check burst
NotifyMessageTypes.DeviceStatusSimple → handleDeviceStatusSimpleUpdate(robot, data, platform)
NotifyMessageTypes.CleanModeUpdate    → handleCleanModeUpdate(robot, data, platform)
NotifyMessageTypes.ServiceAreaUpdate  → handleServiceAreaUpdate(robot, data, platform)
NotifyMessageTypes.HomeData           → updateFromHomeData(data, platform)
NotifyMessageTypes.ActiveMapChanged   → handleActiveMapChanged(robot, mapId, platform)
```

Each case calls `executeWithRobot(duid, data, handlerFn)` which looks up the `RoborockVacuumCleaner` instance by `duid` before invoking the handler.

---

## Handler Signatures

Common signature for most handlers:

```typescript
async function handleXxx(
  robot: RoborockVacuumCleaner,
  message: SpecificMessageType,
  platform: RoborockMatterbridgePlatform,
): Promise<void>
```

Exception: `handleDeviceStatusUpdate` returns `Promise<boolean>`:

```typescript
async function handleDeviceStatusUpdate(
  robot: RoborockVacuumCleaner,
  message: StatusChangeMessage,
  platform: RoborockMatterbridgePlatform,
): Promise<boolean>
```

- Returns `true` when the resolved state is `Cleaning` or `Mapping` → signals PlatformRunner to start burst polling.
- Returns `false` for all other states (including the charging-skip guard and DSS error path).

Handlers write Matter cluster attributes via `robot.updateAttribute()` (writes + emits change events) or `robot.setAttribute()` (writes without events).

**Rule: never `await` `updateAttribute` / `setStateOf` on the same endpoint inside a Matter command handler.** The command already holds that endpoint's transaction, so the awaited write waits on its own lock and the command never finishes. Inside the command, set `this.state.<attr>` directly. Outside it, use `updateAttribute` as usual. Fire-and-forget handlers must catch and log errors (see [Command Dispatch Flow](Command-Dispatch-Flow)).

---

## BurstPollingManager Integration

Source: `src/platform/burstPollingManager.ts`

When `handleDeviceStatusUpdate` returns `true`, `PlatformRunner` calls:

```typescript
if (shouldBurst && !this.burstPolling.has(robot.device.duid)) {
  this.burstPolling.startBurstPolling(robot.device.duid);
}
```

The `has()` check prevents double-starting a burst timer that is already running for the same device.

See [Polling & Real-Time Connection](Polling-Real-Time-Connection) for `BurstPollingManager` configuration (10-second interval, stop condition, double-start guard).

---

## Cross-Links

- [Status Update Flow](Status-Update-Flow) §3–4 — how payloads arrive from listeners
- [Room / Map Sync Flow](Room-Map-Sync-Flow) §5–6 — `ServiceArea` and `ActiveMapChanged` handler context
- [Polling & Real-Time Connection](Polling-Real-Time-Connection) — BurstPollingManager detail
- [Message Listeners Architecture](Message-Listeners-Architecture) — how listeners build `MessagePayload` objects
