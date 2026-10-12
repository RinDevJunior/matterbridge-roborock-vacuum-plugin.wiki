# Types & Message Contracts

Internal runtime messages use a **discriminated union** keyed by `NotifyMessageTypes`. Producers emit `MessagePayload`; `PlatformRunner.updateRobotWithPayload` switches on `payload.type` and routes to the matching handler.

This layer sits between Roborock transport/listeners and Matter cluster updates.

---

## NotifyMessageTypes

Source: `src/types/notifyMessageTypes.ts`

| Enum value           | Emitted when                                               |
| -------------------- | ---------------------------------------------------------- |
| `HomeData`           | Cloud home snapshot refreshed (polling fallback)           |
| `DeviceStatus`       | Real-time status push (V1 listener or B01)                 |
| `DeviceStatusSimple` | Status from home-data API only (no live connection)        |
| `BatteryUpdate`      | Battery percentage / charge state change                   |
| `ErrorOccurred`      | Non-zero vacuum or dock error reported                     |
| `CleanModeUpdate`    | Suction, water flow, mop route, sequence type change       |
| `ServiceAreaUpdate`  | Cleaning progress, selected areas, supported areas refresh |
| `ActiveMapChanged`   | Device switched active floor map                           |

---

## MessagePayload Union

Source: `src/types/MessagePayloads.ts`

```typescript
type MessagePayload =
  | HomeDataPayload
  | BatteryUpdatePayload
  | ErrorOccurredPayload
  | DeviceStatusPayload
  | DeviceStatusSimplePayload
  | CleanModeUpdatePayload
  | ServiceAreaUpdatePayload
  | ActiveMapChangedPayload;
```

Each variant has `type: NotifyMessageTypes.<X>` and a typed `data` field.

### HomeDataPayload

| Field  | Type                          | Description                                       |
| ------ | ----------------------------- | ------------------------------------------------- |
| `type` | `NotifyMessageTypes.HomeData` | Discriminator                                     |
| `data` | `Home`                        | Full cloud home entity (devices, products, rooms) |

**Handler:** `updateFromHomeData` → per-device cloud status refresh.

### DeviceStatusPayload

| Field               | Type                   |
| ------------------- | ---------------------- |
| `data.duid`         | `string`               |
| `data.status`       | `OperationStatusCode`  |
| `data.inCleaning`   | `boolean \| undefined` |
| `data.inReturning`  | `boolean \| undefined` |
| `data.inFreshState` | `boolean \| undefined` |
| `data.isLocating`   | `boolean \| undefined` |
| `data.isExploring`  | `boolean \| undefined` |
| `data.inWarmup`     | `boolean \| undefined` |

**Handler:** `handleDeviceStatusUpdate` — may trigger burst polling.

### DeviceStatusSimplePayload

Subset: `{ duid, status }` only. Used when `hasRealTimeConnection` is false.

**Handler:** `handleDeviceStatusSimpleUpdate`.

### BatteryUpdatePayload

| Field               | Type                  |
| ------------------- | --------------------- |
| `data.duid`         | `string`              |
| `data.percentage`   | `number`              |
| `data.chargeStatus` | `number \| undefined` |
| `data.deviceStatus` | `number \| undefined` |

**Handler:** `handleBatteryUpdate`.

### ErrorOccurredPayload

| Field                    | Type                  |
| ------------------------ | --------------------- |
| `data.duid`              | `string`              |
| `data.vacuumErrorCode`   | `VacuumErrorCode`     |
| `data.dockErrorCode`     | `DockErrorCode`       |
| `data.dockStationStatus` | `number \| undefined` |

**Handler:** `handleErrorOccurred` → Matter `ErrorState` + optional email.

### CleanModeUpdatePayload

| Field               | Type                  |
| ------------------- | --------------------- |
| `data.duid`         | `string`              |
| `data.suctionPower` | `number`              |
| `data.waterFlow`    | `number`              |
| `data.distance_off` | `number`              |
| `data.mopRoute`     | `number \| undefined` |
| `data.seq_type`     | `number \| undefined` |

**Handler:** `handleCleanModeUpdate`.

### ServiceAreaUpdatePayload

Wraps `ServiceAreaUpdateMessage`:

| Field                  | Type                            |
| ---------------------- | ------------------------------- |
| `data.duid`            | `string`                        |
| `data.state`           | `OperationStatusCode`           |
| `data.cleaningProcess` | `CleanProcess`                  |
| `data.cleaningInfo`    | `CleanInformation \| undefined` |

**Handler:** `handleServiceAreaUpdate` — progress, ETA, selected areas.

### ActiveMapChangedPayload

| Field        | Type     |
| ------------ | -------- |
| `data.duid`  | `string` |
| `data.mapId` | `number` |

**Handler:** `handleActiveMapChanged` — lazy-load rooms for new map, clear progress.

---

## PlatformRunner Dispatch

Source: `src/platformRunner.ts`

```
updateRobotWithPayload(payload)
  │
  ├─ activateHandlers === false → no-op (startup guard)
  │
  └─ switch (payload.type)
        ├─ ErrorOccurred      → errorStateHandler
        ├─ BatteryUpdate      → batteryStateHandler
        ├─ DeviceStatus       → deviceStateHandler (+ burst polling)
        ├─ DeviceStatusSimple → deviceStateHandler (simple path)
        ├─ CleanModeUpdate    → cleanModeHandler
        ├─ ServiceAreaUpdate  → serviceAreaHandler
        ├─ HomeData           → handleHomeDataMessage
        └─ ActiveMapChanged   → serviceAreaHandler (map switch)
```

`executeWithRobot` looks up `RoborockVacuumCleaner` by `duid`, invokes handler, sets `robot.lastUpdateAt`.

See [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) for handler internals and [Status Update Flow](Status-Update-Flow) for producer paths.

---

## DeviceNotifyCallback

Source: `src/types/communication.ts`

```typescript
type DeviceNotifyCallback = (payload: MessagePayload) => Promise<void>;
```

Registered on `RoborockService` / listeners. Typically bound to `platformRunner.updateRobotWithPayload`.

---

## Other Type Modules

Barrel export: `src/types/index.ts`

| Module                      | Key exports                                    | Purpose                                            |
| --------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| `state.ts`                  | `DeviceState`, `RoutineStartResult`            | Per-device area/routine state in `RoborockService` |
| `config.ts`                 | `ServiceConfig`, `DEFAULT_SERVICE_CONFIG`      | Connection retry / refresh multipliers             |
| `device.ts`                 | `MapRoomResponse`, `Security`                  | Device-facing response shapes                      |
| `callbacks.ts`              | `LoadUserDataCallback`, `SaveUserDataCallback` | Persist auth/session hooks                         |
| `factories.ts`              | `Factory`                                      | Generic factory interface                          |
| `roborockVacuumCleaner.ts`  | `RoborockVacuumCleaner`                        | Matter endpoint subclass                           |
| `WssSendSnackbarMessage.ts` | WSS snackbar type                              | Matterbridge UI messages                           |

---

## Persisted Cleaning Run Snapshot

Source: `src/share/cleaningRunSnapshot.ts`, `src/services/cleaningRunStateStore.ts`

Storage type only (not a `MessagePayload`). Saved per device under `cleaningRun:<duid>` when `enablePersistCleaningState` is on (V1 only).

| Field             | Type                   | Description                                                     |
| ----------------- | ---------------------- | --------------------------------------------------------------- |
| `version`         | `1`                    | Schema version                                                  |
| `duid`            | `string`               | Device id; must match on restore                                |
| `savedAtMs`       | `number`               | Last change time; runs older than 3 h are discarded             |
| `activeMapId`     | `number`               | Active map at save time                                         |
| `areaFingerprint` | `string`               | Sorted `mapId:areaId:roomId` entries joined by `\|`; must match |
| `selectedAreas`   | `number[]`             | Areas selected for the run                                      |
| `currentArea`     | `number \| null`       | Area being cleaned                                              |
| `progress`        | `{ areaId, status }[]` | Per-area progress; status only                                  |

`parseCleaningRunSnapshot` rejects malformed input. `RestoredRunSeed` (`activeMapId`, `selectedAreas`, `currentArea`, `progress`) is the restore output passed to `RoborockVacuumCleaner` as its optional 8th constructor argument. `CleaningRunStateStore` methods never reject and skip duplicate saves.

---

## DeviceState (in-memory)

Source: `src/types/state.ts`

```typescript
interface DeviceState {
  supportedAreas?: ServiceArea.Area[];
  supportedRoutines?: ServiceArea.Area[];
  selectedAreas?: number[];
  areaIndexMap?: RoomIndexMap;
}
```

Owned by `AreaManagementService` private maps (not persisted to disk). See [Room / Map Data Pipeline](Room-Map-Data-Pipeline).

---

## Adding a New Message Type

1. Add enum value to `NotifyMessageTypes`.
2. Define `*Payload` interface in `MessagePayloads.ts` with `type` discriminator.
3. Extend `MessagePayload` union.
4. Add `case` in `PlatformRunner.updateRobotWithPayload`.
5. Implement handler under `src/runtimes/handlers/`.
6. Emit from the relevant listener or service via `DeviceNotifyCallback`.
7. Add unit tests mirroring existing handler tests under `src/tests/runtimes/handlers/`.

---

## Cross-Links

- [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) — handler functions and operation completion
- [Message Listeners Architecture](Message-Listeners-Architecture) — who produces payloads
- [Status Update Flow](Status-Update-Flow) — V1 vs cloud polling producers
- [Service Area Update](Service-Area-Update) — `ServiceAreaUpdate` payload semantics
