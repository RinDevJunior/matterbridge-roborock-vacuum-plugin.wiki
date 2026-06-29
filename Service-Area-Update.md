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

| mappedArea  | selectedAreas (unchanged) | currentArea | Apple Home             |
| ----------- | ------------------------- | ----------- | ---------------------- |
| found       | `[1, 2]`                  | `1`         | "Cleaning (Room)" ✅   |
| not found   | `[1, 2]`                  | `null`      | "Traveling to room" ✅ |
| not found   | `[]`                      | `null`      | "Preparing" ⚠️         |

---

## Related Files

- `src/platformRunner.ts` — implementation
- `src/types/MessagePayloads.ts` — `ServiceAreaUpdateMessage`
- `src/roborockCommunication/enums/operationStatusCode.ts` — `OperationStatusCode`
