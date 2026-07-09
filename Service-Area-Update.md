# handleServiceAreaUpdate — Logic Explanation

Dispatcher handling the cleaning-area update event from the robot, updating two Matter attributes: `selectedAreas` and `currentArea`.

---

## Apple Home — How Attributes Are Read

| selectedAreas | currentArea | Apple Home displays      |
| ------------- | ----------- | ------------------------ |
| `[]`          | `null`      | "Preparing"              |
| `[1, 2]`      | `null`      | "Traveling to room"      |
| `[...]`       | `1`         | "Cleaning (Kitchen)"     |
| _(any)_       | _(any)_     | "Returning to dock" (\*) |

> (\*) "Returning to dock" is driven by `operationalState = SeekingCharger` and is unrelated to the two attributes above.

**Rule:** `selectedAreas` must have data for Apple Home to show "Traveling to room". If empty → always shows "Preparing".

---

## Dispatch Flow

```
message arrives
    ├── state = Idle                              → [Branch 1]
    ├── cleaningInfo = null + CLEANING_STATES     → [Branch 2] handleCleaningWithoutInfo
    ├── cleaningInfo = null + other state         → ignored
    └── cleaningInfo has data                     → [Branch 3] happy path
```

**CLEANING_STATES** includes:

- Predefined area: `RoomClean`, `ZoneClean`, `SpotCleaning`, `RoomMopping`, `ZoneMopping`, `RoomCleanMopCleaning`, `RoomCleanMopMopping`, `ZoneCleanMopCleaning`, `ZoneCleanMopMopping`
- General: `Paused`, `Cleaning`, `Mapping`, `CleanMopCleaning`, `CleanMopMopping`

---

## Branch 1 — Idle

Sync `selectedAreas` from the Roborock service. `currentArea` is left unchanged.

```
selectedAreas ← roborockService.getSelectedAreas()
currentArea   ← unchanged
```

---

## Branch 2 — `handleCleaningWithoutInfo`

Robot is running but the server has not yet sent `cleaningInfo`. Logic:

```
selectedAreas ← robot attr ?? service ?? []

if clean_area = 0 || clean_time = 0
    → selectedAreas = selectedAreas, currentArea = null   (robot has not started cleaning yet)

else if selectedAreas.length = 1
    → selectedAreas = selectedAreas, currentArea = selectedAreas[0]

else
    → selectedAreas = [], currentArea = null              (workaround)
```

| Condition                                | selectedAreas | currentArea | Apple Home                |
| ---------------------------------------- | ------------- | ----------- | ------------------------- |
| `clean_area=0` and `selectedAreas=[1,2]` | `[1, 2]`      | `null`      | "Traveling to room" ✅    |
| `clean_area=0` and `selectedAreas=[]`    | `[]`          | `null`      | "Preparing" ⚠️            |
| 1 room, cleaning started                 | `[1]`         | `1`         | "Cleaning (Room)" ✅      |
| multiple rooms, cleaning started         | `[]`          | `null`      | "Preparing" ✅ workaround |

> ⚠️ If `clean_area=0` but `getSelectedAreas()` returns `[]` (no room info yet), Apple Home will show "Preparing" instead of "Traveling to room".

---

## Branch 3 — `resolveAreaFromCleaningInfo` (happy path)

Server has sent full information. Resolve `currentArea` from `segment_id` via the `roomIndexMap` mapping table.

```
segment_id  ← cleaningInfo.segment_id ?? cleaningInfo.target_segment_id
mappedArea  ← roomIndexMap.getAreaId(segment_id, activeMapId)

if mappedArea found  →  currentArea = mappedArea
else                 →  currentArea = null
```

> `selectedAreas` is not modified — it retains the value set by the previous branch.

| mappedArea | selectedAreas (unchanged) | currentArea | Apple Home             |
| ---------- | ------------------------- | ----------- | ---------------------- |
| found      | `[1, 2]`                  | `1`         | "Cleaning (Room)" ✅   |
| not found  | `[1, 2]`                  | `null`      | "Traveling to room" ✅ |
| not found  | `[]`                      | `null`      | "Preparing" ⚠️         |

---

## SELECT_AREAS Empty Selection — Clean All Rooms

When a controller sends `selectAreas` command with empty `newAreas`, the plugin resolves all rooms of the active map (for global cleaning). This is handled by `RoborockVacuumCleaner.resolveAllRoomsForActiveMap()`:

**Logic:**

1. Attempt to find an active map from currently-selected areas (highest priority).
2. Fall back to `homeInFo.activeMapId` if available and valid (guards against V10/V1 devices where `activeMapId` is permanently -1).
3. Else default to the first available map.
4. Return all area IDs matching that map.

**Critical:** This path does **not** call `trySwitchMap` because the rooms were already resolved from the active map — there is no different map to switch to. This avoids firing an unguarded `switchMap` RPC on V10/V1 protocol devices.

---

## Per-Area Estimated Time & Progress Tracking

Gated by `enableEstimatedEndTime` (requires `enableAdvancedFeature = true`). `shouldPublishEstimatedEndTime()` in `serviceAreaHandler.ts` checks `platform.configManager.isEstimatedEndTimeEnabled` and that the device is in a cleaning state.

`buildProgressUpdate()` accepts an optional `estimatedTimeForActiveArea` parameter. When set on a new progress entry for the active area (at Progress-entry creation, never overwritten after), it populates `ServiceArea.Progress[].estimatedTime`. This field is set only when:

- `enableEstimatedEndTime` is enabled in config.
- The vacuum is actively cleaning (determined by `shouldPublishEstimatedEndTime`).
- A single-area selection transitions to cleaning.
- The remaining time is computed via `computeAreaEstimatedTime()` → rounds remaining seconds based on clean progress.

The session-level `estimatedEndTime` attribute is also published when the same gate passes, using `computeEstimatedEndTimeFromCleanProgress()` from `clean_time` and `clean_percent`.

**Scope:** V1 protocol only. B01/Q7/Q10 devices return `null` for estimated time (no reliable `clean_percent` feed).

---

## Related Files

- `src/runtimes/handlers/serviceAreaHandler.ts` — `handleServiceAreaUpdate()`, `buildProgressUpdate()`, `handleActiveMapChanged()`, `shouldPublishEstimatedEndTime()`
- `src/types/roborockVacuumCleaner.ts` — `resolveAllRoomsForActiveMap()`, `trySwitchMap()`, `SELECT_AREAS` handler
- `src/share/estimatedEndTime.ts` — `computeAreaEstimatedTime()`, `computeEstimatedEndTimeFromCleanProgress()`
- `src/types/MessagePayloads.ts` — `ServiceAreaUpdateMessage`
- `src/roborockCommunication/enums/operationStatusCode.ts` — `OperationStatusCode`
