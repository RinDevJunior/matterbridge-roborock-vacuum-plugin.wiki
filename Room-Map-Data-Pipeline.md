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

Room name resolution in `processValidData` (`getSupportedAreas.ts`): a room's own `iot_name` wins; otherwise the name of another room (never the room itself) whose `id` matches the room's `iot_name_id` or `id` is used; otherwise `Unknown Room N`. Before the fix, a nameless room could match itself and fall through to `Unknown Room N`.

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

## V1 Protocol: Legacy Room Resolution Fallback

**Status:** Implemented and validated against Roborock Q7-generation (V1) devices. Resolves `currentArea` when a status update arrives during active multi-room cleaning without segment-level `cleaningInfo`.

Source files:

- `src/runtimes/handlers/serviceAreaHandler.ts` — `handleCleaningWithoutInfo()` fallback logic (lines 233–252)
- `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts` — `tryParseV1MapBinary()` parser
- `src/services/areaManagementService.ts` — cache storage and refresh request routing
- `src/services/messageRoutingService.ts` — `requestHomeMapPush()` RPC wrapper

### Flow Diagram

```
Status update arrives (state in CLEANING_STATES)
  ↓
serviceAreaHandler.handleCleaningWithoutInfo()
  ↓ (device.pv === ProtocolVersion.V1?)
Yes → Get RoomIndexMap from AreaManagementService
  ↓
  → Check V1 segment cache (getV1ResolvedSegment, 30s TTL)
    ↓
    ├─ Cache HIT: segmentId in cache
    │   ↓
    │   → Resolve segmentId → areaId via RoomIndexMap.getAreaId() or getAreaIdV2()
    │   ↓
    │   → updateCurrentArea(resolved areaId or null)
    │
    └─ Cache MISS: no cache entry
        ↓
        → requestV1MapRefresh() (fire-and-forget, async)
          ↓
          → messageRoutingService.requestHomeMapPush(duid)
            ↓
            → MessageDispatcher.getHomeMap(duid) RPC
              ↓
              (device asynchronously sends map_response push)
        ↓
        → Meanwhile, currentArea set to null (no resolution yet)
        ↓
        (async) MapInfoListener receives map_response (Protocol.map_response)
          ↓
          → tryParseV1MapBinary() gate: deviceProtocol === V1?
            ↓
            → decryptAndUnzipV1Map() → LegacyMapParser.parse() + resolveCurrentRoom()
            ↓
            → If room resolved: onV1RoomResolved callback
              ↓
              → AreaManagementService.setV1ResolvedSegment(duid, segmentId)
                ↓
                (cache updated; 30s TTL reset; next tick will hit the cache)
```

### Cache Behavior

**Storage:** `AreaManagementService.v1RoomResolutionCache` (Map of duid → `{ segmentId, resolvedAtMs }`)

**Staleness gate:** `getV1ResolvedSegment(duid, maxAgeMs = 30_000)`

- Returns `number` if cache hit and entry is ≤30s old (default; customizable)
- Returns `undefined` if cache miss or stale (>30s)

**Wiring:**

- **Write:** `MapInfoListener.tryParseV1MapBinary()` calls `onV1RoomResolved` callback (bound in `ConnectionService`) → `AreaManagementService.setV1ResolvedSegment()`
- **Read:** `serviceAreaHandler.handleCleaningWithoutInfo()` → `RoborockService.getV1ResolvedSegment()` → `AreaManagementService.getV1ResolvedSegment()`
- **Cleanup:** `AreaManagementService.clearAll()` wipes the cache on disconnect/reload

### Important Nuances

**Protocol gate:** The fallback logic is gated on `robot.device.pv === ProtocolVersion.V1` and only runs when:

1. Status update state is in `CLEANING_STATES` (actively cleaning), AND
2. `cleaningInfo` is absent (no segment info), AND
3. `selectedAreas` does not resolve to exactly one area (else the dominant path handles it)

When all three conditions hold, the fallback checks the cache; if stale/empty, it requests a fresh map push.

**Not reachable via resolveAreaFromCleaningInfo:** An earlier implementation mistakenly placed the fallback inside `resolveAreaFromCleaningInfo`, making it dead code (that function only runs when `cleaningInfo` IS present). The correct placement in `handleCleaningWithoutInfo()` was fixed during review and validated by test cases.

**Fail-safe:** If the V1 parser can't resolve a segment (missing `roomIndexMap`, empty cache, unmapped segment ID), `currentArea` falls back to `null` — same as prior behavior; never guesses a wrong area.

### RoomIndexMap Lookup

The resolved segment ID is looked up in the cached `RoomIndexMap` via two strategies (tried in order):

1. **Map-aware:** `roomIndexMap.getAreaId(segmentId, robot.homeInFo.activeMapId)` — uses both segment and map context (primary for multi-map devices)
2. **Map-agnostic:** `roomIndexMap.getAreaIdV2(segmentId)` — lookup by segment ID alone (fallback for single-map or when active map is unknown)

If both fail, `currentArea` is set to `null`.

### Fire-and-Forget Refresh Throttle

`requestV1MapRefresh()` is throttled to cache-miss only — it does NOT fire on every tick. The logic in `handleCleaningWithoutInfo()` checks:

```typescript
if (cachedSegmentId !== undefined) {
  // Use cache — don't refresh
} else {
  // Cache empty/stale — refresh once, fire-and-forget
  void platform.roborockService.requestV1MapRefresh(robot.device.duid);
}
```

This prevents spamming the device with repeated `getHomeMap` RPCs while the async map push is in flight.

---

## AreaManagementService Endpoint

Source: `src/services/areaManagementService.ts`

`AreaManagementService` is the final consumer of room/map data. All state is stored per-device, keyed by `duid`.

| Method                                                                            | Description                                                                                             |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `resolveInitialAreas(duid)`                                                       | Sync bootstrap before robot construction; prefetches all maps when `enableMultipleMap` is on            |
| `ensureAreasForMap(duid, mapId, options?)`                                        | Lazy-loads rooms for a map (optionally `switchFirst`); used by `handleActiveMapChanged`                 |
| `applySupportedAreasResult(duid, result, mergeMapId?)`                            | Unified publish path for live push updates; merges by map when `enableMultipleMap` + `mergeMapId`       |
| `setDeviceRooms(duid, rooms)`                                                     | Caches cloud `RoomDto[]` for mapper name resolution                                                     |
| `setSupportedAreas(duid, areas)`                                                  | Stores room list and fires the areas listener callback                                                  |
| `setSupportedMaps(duid, maps)`                                                    | Stores map list                                                                                         |
| `setSupportedAreaIndexMap(duid, indexMap)`                                        | Stores `RoomIndexMap` for segment-id resolution                                                         |
| `setSupportedRoutines(duid, routines)` / `getSupportedRoutines(duid)`             | Caches routine areas per device                                                                         |
| `setSelectedAreas(duid, ids)` / `getSelectedAreas(duid)`                          | Tracks selected area IDs per device                                                                     |
| `setProgress(duid, progress)` / `getProgress(duid)`                               | Tracks per-area cleaning progress                                                                       |
| `getMapInfo(duid)`                                                                | Fetches map info; V2 fire-and-forget when `liveMapUpdates`, else sync query-response                    |
| `getRoomMap(duid, activeMap)`                                                     | Fetches room mapping; same live/sync split as `getMapInfo`                                              |
| `isMultipleMapEnabled()`                                                          | Returns the `enableMultipleMap` flag passed at construction                                             |
| `startPeriodicRefresh(duid, intervalMs?)`                                         | Starts 5-minute refresh interval (default) for room/map data                                            |
| `stopPeriodicRefresh(duid)`                                                       | Clears the refresh interval                                                                             |
| `setV1ResolvedSegment(duid, segmentId)` / `getV1ResolvedSegment(duid, maxAgeMs?)` | V1-only: cache segment ID from live map push; 30s default staleness window                              |
| `requestV1MapRefresh(duid)`                                                       | V1-only: fire-and-forget RPC requesting fresh map push (via `messageRoutingService.requestHomeMapPush`) |
| `clearAll()`                                                                      | Wipes all in-memory data (including `mapInfoCache`, V1 segment cache) and stops all refresh timers      |

**Incremental merge:** `mergeSupportedAreasByMap` (`src/initialData/mergeSupportedAreasByMap.ts`) keeps areas from other maps when a single map's room data arrives, re-indexes `areaId`s, and rebuilds the `RoomIndexMap`.

**Lifecycle**: created by `ServiceContainer` with `liveMapUpdates` and `enableMultipleMap` from config. Injected into `ConnectionService` and `MapInfoListener`. The areas listener callback (`registerAreasListener`) fires on every `setSupportedAreas` call, propagating changes to the registered Matter endpoint.

---

## Cross-Links

- [Room / Map Sync Flow](Room-Map-Sync-Flow) §1–5 — map fetch paths, bootstrap, and active-map change
- [Message Listeners Architecture](Message-Listeners-Architecture) — `MapInfoListener` detail
- [Service Area Update](Service-Area-Update) — downstream Matter cluster attribute writes
- [Supporting Domains](Supporting-Domains) — `AreaManagementService` lifecycle
