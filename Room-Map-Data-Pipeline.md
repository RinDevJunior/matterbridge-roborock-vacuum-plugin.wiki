# Room / Map Data Pipeline

Room and map data travels from Roborock API responses through DTO classes, a mapper layer, application models, and finally into `AreaManagementService` which writes the data to the Matter `ServiceArea` cluster.

---

## Pipeline Diagram

```
API Response (raw JSON or binary)
  ↓ V10MessageDispatcher.query() or MapInfoListener.tryParse*()
DTO Layer: MapRoomDto[], MultipleMapDto, RawRoomMappingData
  ↓ HomeModelMapper (transformation methods)
Application Models: RoomMapping[], MapInfo, RoomMap
  ↓ getSupportedAreas() → { supportedAreas, supportedMaps, roomIndexMap }
    ↓ toSupportedMaps(mapInfo) → real map list, OR
    ↓ buildPlaceholderSupportedMaps(areas) → synthetic maps from area mapIds if real list empty
  ↓ AreaManagementService.applySupportedAreasResult() / setSupportedAreas()
Matter ServiceArea cluster attributes
```

---

## DTO Layer

Source: `src/roborockCommunication/models/home/`

| File                | Type              | API shape                                                                 |
| ------------------- | ----------------- | ------------------------------------------------------------------------- |
| `MapDataDto.ts`     | `MapDataDto`      | `{ mapFlag, add_time, length, name, bak_maps, rooms?: MapRoomDto[] }`     |
| `MapRoomDto.ts`     | `MapRoomDto`      | `{ id, tag, iot_name_id, iot_name?, iot_map_id? }`                        |
| `MultipleMapDto.ts` | `MultipleMapDto`  | `{ max_multi_map, max_bak_map, multi_map_count, map_info: MapDataDto[] }` |
| `RoomDto.ts`        | `RoomDto`         | `{ id, name }` — room names from the Roborock home data API               |
| `mappers.ts`        | `HomeModelMapper` | Transformation functions (see Mapper Pipeline below)                      |

`RawRoomMappingData` is a type alias for `([number, string] | [number, string, number | undefined])[]` — the tuple array format returned by `get_room_mapping`.

---

## Mapper Pipeline

Source: `src/roborockCommunication/models/home/mappers.ts` and `src/initialData/getSupportedAreas.ts`

**`HomeModelMapper` methods:**

**1. `toRoomMapping(dto: MapRoomDto, rooms: RoomDto[]): RoomMapping`**

Resolves room display name: looks up `rooms` by `dto.id` or `dto.iot_name_id` → uses `room.name` if found, else `dto.iot_name`, else falls back to `"Room ${dto.id}"`. Sets `areaType` from `dto.tag` when present.

**2. `rawArrayToMapRoomDto(raw: RawRoomMappingEntry, activeMap: number): MapRoomDto`**

Converts `[roomId, iot_name_id]` or `[roomId, iot_name_id, tag]` tuple from `get_room_mapping` into a `MapRoomDto`, injecting the resolved `activeMap` id as `iot_map_id`.

**3. `enrichMapRoomDtoFromMapInfo(dto: MapRoomDto, mapInfo: MapInfo): MapRoomDto`**

Fills missing `iot_name` from cached `MapInfo` room entries (prevents generic `"Room N"` placeholders when map info arrives before room map data).

**4. `rawRoomDataToRoomMappings(rawData, mapId, mapInfo, rooms): RoomMapping[]`**

Consolidated pipeline: `rawArrayToMapRoomDto` → `enrichMapRoomDtoFromMapInfo` → `toRoomMapping`. Used by `AreaManagementService.applyRoomMapData` and `MapInfoListener`.

**5. `toMapInfo(dto: MultipleMapDto): MapInfo`**

Wraps `new MapInfo(dto)` — convenience factory used when a `MultipleMapDto` needs to become the application model.

**`getSupportedAreas` helpers:**

**6. `toSupportedMaps(mapInfo, enableMultipleMap?): ServiceArea.Map[]`**

Builds the Matter map list. When `enableMultipleMap` is `false`, returns only the primary map (`maps[0]`).

**7. `buildPlaceholderSupportedMaps(areas): ServiceArea.Map[]`**

Backfill helper: when the real map list is empty but areas carry non-null `mapId` values (e.g., on first push from the device before `query_response` populates the map list), extracts the distinct mapIds from areas and creates synthetic map entries. Ensures `supportedMaps` is never empty when areas are present — guards against Matter ServiceArea cluster assertion errors.

**7. `roomTypeIdToAreaTag(roomTypeId): number | null`**

Maps B01 `roomTypeId` values to Matter `AreaNamespaceTag` for `areaType` on `ServiceArea.Area`.

---

## Application Models

Source: `src/core/application/models/`

**`MapInfo`** (`MapInfo.ts`)

- `maps: MapEntry[]` — each entry: `{ id: number, name: string | undefined, rooms: MapRoomDto[] }`
- `allRooms: MapRoomDto[]` — flattened room list across all maps
- `get hasRooms: boolean`
- `getById(id): string | undefined` — map name by id
- `getByName(name): number | undefined` — map id by name (case-insensitive)
- `getActiveMapId(roomData): number` — cross-references a raw room mapping array against stored maps to identify which map is active
- `resolveMapIdForRoomData(roomData, expectedMapId?): number` — resolves map ID for incoming room data; uses `expectedMapId` when provided, else matches against cached maps, else falls back to `maps[0]?.id`
- `MapInfo.empty()` — factory for an empty instance

**`RoomMapping`** (`RoomMapping.ts`)

Fully resolved room entry:

```typescript
interface RoomMapping {
  id: number;
  iot_name_id: string;
  tag: number;
  iot_map_id: number;
  iot_name?: string;
  areaType?: number | null; // Matter AreaNamespaceTag (B01); bypasses V10 tag switch when set
}
```

**`RoomMap`** (`RoomMap.ts`)

- `constructor(roomMappings: RoomMapping[])`
- `get rooms: RoomMapping[]`
- `get hasRooms: boolean`
- `getRooms(map_info, enableMultipleMap?): RoomMapping[]` — filters to active map when multi-map is disabled
- `RoomMap.empty()` — factory
- `RoomMap.fromMapInfo(vacuum, context)` — async factory that fetches map info + room map via `RoborockService`

**`RoomIndexMap`** (`RoomIndexMap.ts`)

Bidirectional index map used by `serviceAreaHandler` to resolve Roborock `segment_id` → Matter `areaId`:

- `areaInfo: Map<number, AreaInfo>` — keyed by `areaId`
- `roomInfo: Map<string, SegmentInfo>` — keyed by `"${roomId}-${mapId}"`
- `getAreaId(roomId, mapId): number | undefined`
- `getAreaIdV2(roomId): number | undefined` — map-id-agnostic lookup
- `getRoomId(areaId): number | undefined`

---

## Multi-Map Selection & Switching Logic

Source: `src/types/roborockVacuumCleaner.ts` — `trySwitchMap()` and `resolveAllRoomsForActiveMap()`

**`trySwitchMap(selectedAreaIds)`** — guards against unguarded switchMap RPCs

- Called only when a user explicitly selects rooms from the Matter controller.
- Looks up the target map for the first area in the selection.
- Compares against `homeInFo.activeMapId` — if they match, skips the RPC.
- On **V10/V1 devices, `activeMapId` is permanently -1** (does not report back), so all explicit selections trigger a switch attempt (necessary for explicit user intent).
- On **V2/S+ devices with multi-map support**, the guard prevents redundant RPCs when the user selects rooms already on the active map.

**`resolveAllRoomsForActiveMap()`** — resolves all rooms for empty selection (global cleaning)

- Called when `selectAreas` receives empty `newAreas` (controller requesting clean all).
- Determines active map priority: (1) from currently-selected areas, (2) from `homeInFo.activeMapId` (if not -1), (3) first available map.
- Returns all area IDs matching that map — **critically, does not call `trySwitchMap`** because rooms are resolved FROM the active map.
- Prevents firing an unguarded `switchMap` RPC on V10/V1 devices (where `activeMapId` is stuck at -1).

---

## MapInfoListener Integration

Source: `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts`

`MapInfoListener` is where DTO → Application Model transformation is triggered for all push-based map data (V1 and B01). It calls `HomeModelMapper` and `getSupportedAreas()` internally, then writes results to `AreaManagementService`.

See [Message Listeners Architecture](Message-Listeners-Architecture) for the full listener detail including all five `tryParse*` methods.

---

## AreaManagementService Endpoint

Source: `src/services/areaManagementService.ts`

`AreaManagementService` is the final consumer of room/map data. All state is stored per-device, keyed by `duid`.

| Method                                                                | Description                                                                                       |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `resolveInitialAreas(duid)`                                           | Sync bootstrap before robot construction; prefetches all maps when `enableMultipleMap` is on      |
| `ensureAreasForMap(duid, mapId, options?)`                            | Lazy-loads rooms for a map (optionally `switchFirst`); used by `handleActiveMapChanged`           |
| `applySupportedAreasResult(duid, result, mergeMapId?)`                | Unified publish path for live push updates; merges by map when `enableMultipleMap` + `mergeMapId` |
| `setDeviceRooms(duid, rooms)`                                         | Caches cloud `RoomDto[]` for mapper name resolution                                               |
| `setSupportedAreas(duid, areas)`                                      | Stores room list and fires `areasListener` callback                                               |
| `setSupportedMaps(duid, maps)`                                        | Stores map list                                                                                   |
| `setSupportedAreaIndexMap(duid, indexMap)`                            | Stores `RoomIndexMap` for segment-id resolution                                                   |
| `setSupportedRoutines(duid, routines)` / `getSupportedRoutines(duid)` | Caches routine areas per device                                                                   |
| `setSelectedAreas(duid, ids)` / `getSelectedAreas(duid)`              | Tracks selected area IDs per device                                                               |
| `setProgress(duid, progress)` / `getProgress(duid)`                   | Tracks per-area cleaning progress                                                                 |
| `getMapInfo(duid)`                                                    | Fetches map info; V2 fire-and-forget when `liveMapUpdates`, else sync query-response              |
| `getRoomMap(duid, activeMap)`                                         | Fetches room mapping; same live/sync split as `getMapInfo`                                        |
| `isMultipleMapEnabled()`                                              | Returns the `enableMultipleMap` flag passed at construction                                       |
| `startPeriodicRefresh(duid, intervalMs?)`                             | Starts 5-minute refresh interval (default) for room/map data                                      |
| `stopPeriodicRefresh(duid)`                                           | Clears the refresh interval                                                                       |
| `clearAll()`                                                          | Wipes all in-memory data (including `mapInfoCache`) and stops all refresh timers                  |

**Incremental merge:** `mergeSupportedAreasByMap` (`src/initialData/mergeSupportedAreasByMap.ts`) keeps areas from other maps when a single map's room data arrives, re-indexes `areaId`s, and rebuilds the `RoomIndexMap`.

**Lifecycle**: created by `ServiceContainer` with `liveMapUpdates` and `enableMultipleMap` from config. Injected into `ConnectionService` and `MapInfoListener`. The `areasListener` callback fires on every `setSupportedAreas` call, propagating changes to the registered Matter endpoint.

---

## Cross-Links

- [Room / Map Sync Flow](Room-Map-Sync-Flow) §1–5 — map fetch paths, bootstrap, and active-map change
- [Message Listeners Architecture](Message-Listeners-Architecture) — `MapInfoListener` detail
- [Service Area Update](Service-Area-Update) — downstream Matter cluster attribute writes
- [Supporting Domains](Supporting-Domains) — `AreaManagementService` lifecycle
