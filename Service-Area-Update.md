# handleServiceAreaUpdate — Logic Explanation

Dispatcher handling the cleaning-area update event from the robot, updating the Matter `ServiceArea` attributes `selectedAreas`, `currentArea`, `progress`, and `estimatedEndTime`.

Progress reporting uses the native Matterbridge 3.10.12+ `ServiceArea` progress API (`ServiceArea.Feature.ProgressReporting`, enabled in `RoborockVacuumCleaner.createDefaultServiceAreaClusterServer`). `AreaManagementService` keeps a mirror of the `progress` attribute (`setProgress` / `getProgress`) that must stay in sync with the Matter attribute.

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

Before the branches, the handler checks run transitions (see Run Lifecycle below). Docked/Charging with no active cleaning returns early so finalized progress is kept.

**CLEANING_STATES** includes:

- Predefined area: `RoomClean`, `ZoneClean`, `SpotCleaning`, `RoomMopping`, `ZoneMopping`, `RoomCleanMopCleaning`, `RoomCleanMopMopping`, `ZoneCleanMopCleaning`, `ZoneCleanMopMopping`
- General: `Paused`, `Cleaning`, `Mapping`, `CleanMopCleaning`, `CleanMopMopping`
- B01/Q10 cleaning states are added via `isB01Q10CleaningState` (`src/share/b01Q10StatusResolver.ts`) when `isB01Q10Robot` is true.

---

## Run Lifecycle (Progress)

"Actively cleaning" is a whitelist of `RvcOperationalState` values (`isActivelyCleaningOperationalState`): `Running`, `Paused`, `SeekingCharger`, `EmptyingDustBin`, `CleaningMop`, `FillingWaterTank`, `UpdatingMaps`. Docked/Charging are not in the whitelist, so they never wipe progress.

**Run start** (not actively cleaning → actively cleaning):

- Progress is reseeded with Pending rows and written to the Matter `progress` attribute and the mirror immediately.
- Seed source: `buildPendingProgressSeed()` uses the selected areas, or all rooms of the active map when none are selected (`resolveAllRoomsForActiveMap()`).
- `RoborockVacuumCleaner.resetProgressForNewRun()` performs the same seed on Start. It is a no-op while already actively cleaning, so a resume from Paused keeps progress.
- `RoborockServiceAreaServer.selectAreas` clears progress to `[]` before every new selection. It sets `this.state.progress` inside the command and does not await `updateAttribute` (see the rule in [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline)).

**Run end** (was actively cleaning → Docked/Charging or Idle):

- `finalizeProgressOnRunEnd()`: Operating → Completed, Pending → Skipped, other statuses unchanged.
- `currentArea` and `estimatedEndTime` are set to `null`, and session timers are cleared via `resetOperationSessionTimers()` (`operationCompletionTracker.ts`).

**Idle** (Branch 1 path): `selectedAreas` is restored from the Roborock service. Progress is cleared unless it is already finalized (Completed/Skipped). `currentArea` and `estimatedEndTime` are set to `null`.

**skipArea** (`RoborockServiceAreaServer.skipArea`): rejected unless the robot is Running or Paused, the area is in `selectedAreas`, and it is the room currently being cleaned (`currentArea`). Validation runs before the native skip. On success, `RoborockVacuumCleaner.finalizeSkipArea()` marks the room Skipped and computes the next Pending room. It returns `{ updatedProgress, nextAreaId }` and writes only the service mirror. It does not write attributes. The handler then sets `this.state.progress` and `this.state.currentArea` from those values.

---

## Branch 1 — Idle

Sync `selectedAreas` from the Roborock service. Run-end handling is described above.

```
selectedAreas ← roborockService.getSelectedAreas()
currentArea   ← null
```

---

## Branch 2 — `handleCleaningWithoutInfo`

Robot is running but the server has not yet sent `cleaningInfo`. Logic:

```
selectedAreas ← robot attr ?? service ?? []

if clean_area = 0 || clean_time = 0
    → selectedAreas = selectedAreas, currentArea = null   (robot has not started cleaning yet)

else if selectedAreas.length = 1
    → publish progress, currentArea = selectedAreas[0]

else if selectedAreas.length > 1
    → currentArea = V1 resolved segment (if confirmed and selected)
      else last known currentArea (if still selected)
      else selectedAreas[0]                               (fallback; progress still published)

else
    → selectedAreas = [], currentArea = null              (no room information)
```

| Condition                                          | selectedAreas | currentArea       | Apple Home                |
| -------------------------------------------------- | ------------- | ----------------- | ------------------------- |
| `clean_area=0` and `selectedAreas=[1,2]`           | `[1, 2]`      | `null`            | "Traveling to room" ✅    |
| `clean_area=0` and `selectedAreas=[]`              | `[]`          | `null`            | "Preparing" ⚠️            |
| 1 room, cleaning started                           | `[1]`         | `1`               | "Cleaning (Room)" ✅      |
| multiple rooms, cleaning started, V1 segment known | `[1, 2]`      | resolved room     | "Cleaning (Room)" ✅      |
| multiple rooms, cleaning started, not resolved     | `[1, 2]`      | last known or `1` | "Cleaning (Room)" ✅      |
| cleaning started, no selected areas                | `[]`          | `null`            | "Preparing" ✅ workaround |

> ⚠️ If `clean_area=0` but `getSelectedAreas()` returns `[]` (no room info yet), Apple Home will show "Preparing" instead of "Traveling to room".

---

## Branch 3 — `resolveAreaFromCleaningInfo` (happy path)

Server has sent full information. Resolve `currentArea` from `segment_id` via the `RoomIndexMap` mapping table.

```
segment_id  ← cleaningInfo.segment_id ?? cleaningInfo.target_segment_id
mappedArea  ← roomIndexMap.getAreaId(segment_id, activeMapId) ?? getAreaIdV2(segment_id)

if no room map yet      →  store pending resolution (retried later), no publish
if segment is invalid   →  no currentArea update
if mappedArea not found →  currentArea = null, store pending resolution
if mappedArea found     →  publishAreaProgress(selectedAreas, mappedArea)
```

`publishAreaProgress` writes `selectedAreas`, `currentArea`, `estimatedEndTime`, and `progress` (Operating for the active room, Completed for rooms previously Operating, Pending for the rest).

| mappedArea | selectedAreas | currentArea | Apple Home             |
| ---------- | ------------- | ----------- | ---------------------- |
| found      | `[1, 2]`      | `1`         | "Cleaning (Room)" ✅   |
| not found  | `[1, 2]`      | `null`      | "Traveling to room" ✅ |
| not found  | `[]`          | `null`      | "Preparing" ⚠️         |

### B01 / Q10 source of `cleaningInfo`

`B01StatusListener` builds the ServiceArea payload from Q10 pushes:

- `room_id_list` (first entry, inside `common_request.clean_expand`) becomes `cleaningInfo.segment_id`, which then takes the same Branch 3 path as V1.
- `clean_progress` (DPS 87) becomes `cleaningProcess.clean_percent`, which feeds `estimatedEndTime`.
- Q10 status codes are kept as raw wire values in `StatusChangeMessage`. Non-canonical codes live in `B01Q10OperationStatusCode` (`src/roborockCommunication/enums/b01Q10OperationStatusCode.ts`) and are classified by the resolver in `src/share/b01Q10StatusResolver.ts`. They are never added to `OperationStatusCode`.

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

Gated by `enableEstimatedEndTime` (requires `enableAdvancedFeature = true`). `shouldPublishEstimatedEndTime()` in `serviceAreaHandler.ts` checks `platform.configManager.isEstimatedEndTimeEnabled` and that the device is in a cleaning state (V1 and B01/Q10 cleaning states).

`buildProgressUpdate()` accepts an optional `estimatedTimeForActiveArea` parameter. When set on a new progress entry for the active area (at Progress-entry creation, never overwritten after), it populates `ServiceArea.Progress[].estimatedTime`. This field is set only when:

- `enableEstimatedEndTime` is enabled in config.
- The vacuum is actively cleaning (determined by `shouldPublishEstimatedEndTime`).
- A single-area selection transitions to cleaning.
- The remaining time is computed via `computeAreaEstimatedTime()` → rounds remaining seconds based on clean progress.

The session-level `estimatedEndTime` attribute is also published when the same gate passes, using `computeEstimatedEndTimeFromCleanProgress()` from `clean_time` and `clean_percent`.

**Scope:** V1 and B01/Q10 (`clean_progress` feeds `clean_percent`). Q7 does not provide `clean_percent`, so no estimate is expected from that path.

---

## Cleaning Run Persistence (V1 only, opt-in)

- **Flag:** `advancedFeature.settings.enablePersistCleaningState`, default OFF. Effective only when advanced features are enabled (`platformConfigManager.ts`). See [Feature Flags & Device Capabilities](Feature-Flags-Device-Capabilities).
- **Support:** `isCleaningRunPersistenceSupported(pv)` (`src/share/cleaningRunSnapshot.ts`) limits persistence to V1 devices.
- **Save/clear:** `handleServiceAreaUpdate` calls `persistCleaningRunState` in a `finally` after the core logic. While actively cleaning, it saves a snapshot (active map ID, area fingerprint, `selectedAreas`, `currentArea`, progress). When the run has ended or the robot is idle, it clears the snapshot. An empty selection with no progress also clears it.
- **Restore:** the `RoborockVacuumCleaner` constructor seeds `selectedAreas`, `currentArea`, and `progress` from a `restoredRun` seed.
- **First status after restart:** `resolveRestoredRunOnFirstUpdate` confirms the restored run if the robot is still cleaning. Otherwise `discardRestoredRun` clears progress, `selectedAreas`, `currentArea`, and the stored snapshot. `handleActiveMapChanged` also discards a pending restored run.

---

## Related Files

- `src/runtimes/handlers/serviceAreaHandler.ts` — `handleServiceAreaUpdate()`, `buildProgressUpdate()`, `finalizeProgressOnRunEnd()`, `handleActiveMapChanged()`, `shouldPublishEstimatedEndTime()`, `persistCleaningRunState()`
- `src/runtimes/handlers/operationCompletionTracker.ts` — `resetOperationSessionTimers()`
- `src/types/roborockVacuumCleaner.ts` — `resolveAllRoomsForActiveMap()`, `buildPendingProgressSeed()`, `resetProgressForNewRun()`, `finalizeSkipArea()`, `trySwitchMap()`, `SELECT_AREAS` handler
- `src/behaviors/roborockServiceAreaServer.ts` — `selectAreas`, `skipArea` validation
- `src/services/areaManagementService.ts` — progress mirror (`setProgress` / `getProgress`), restored-run pending flag
- `src/roborockCommunication/routing/listeners/implementation/b01StatusListener.ts` — Q10 `room_id_list` and `clean_progress` to ServiceArea payload
- `src/share/b01Q10StatusResolver.ts` — Q10 cleaning/idle classification
- `src/share/cleaningRunSnapshot.ts` — run snapshot build, fingerprint, persistence support
- `src/share/estimatedEndTime.ts` — `computeAreaEstimatedTime()`, `computeEstimatedEndTimeFromCleanProgress()`
- `src/types/MessagePayloads.ts` — `ServiceAreaUpdateMessage`
- `src/roborockCommunication/enums/operationStatusCode.ts` — `OperationStatusCode`
- `src/roborockCommunication/enums/b01Q10OperationStatusCode.ts` — `B01Q10OperationStatusCode`
