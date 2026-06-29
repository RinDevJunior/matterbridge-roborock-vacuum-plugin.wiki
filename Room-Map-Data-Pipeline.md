# Room / Map Data Pipeline

Room and map data travels from Roborock API responses through DTO classes, a mapper layer, application models, and finally into `AreaManagementService` which writes the data to the Matter `ServiceArea` cluster.

---

## Pipeline Diagram

```
API Response (raw JSON or binary)
  ↓ V10MessageDispatcher.query() or MapInfoListener.tryParse*()
DTO Layer: MapRoomDto[], MultipleMapDto, RawRoomMappingData
  ↓ HomeModelMapper (3 transformation methods)
Application Models: RoomMapping[], MapInfo, RoomMap
  ↓ getSupportedAreas() → { supportedAreas, roomIndexMap }
  ↓ AreaManagementService.setSupportedAreas() / setSupportedMaps() / setSupportedAreaIndexMap()
Matter ServiceArea cluster attributes
```

---

## DTO Layer

Source: `src/roborockCommunication/models/home/`

| File                | Type              | API shape                                                                      |
| ------------------- | ----------------- | ------------------------------------------------------------------------------ |
| `MapDataDto.ts`     | `MapDataDto`      | `{ mapFlag, add_time, length, name, bak_maps, rooms?: MapRoomDto[] }`          |
| `MapRoomDto.ts`     | `MapRoomDto`      | `{ id, tag, iot_name_id, iot_name?, iot_map_id? }`                             |
| `MultipleMapDto.ts` | `MultipleMapDto`  | `{ max_multi_map, max_bak_map, multi_map_count, map_info: MapDataDto[] }`      |
| `RoomDto.ts`        | `RoomDto`         | `{ id, name }` — room names from the Roborock home data API                    |
| `mappers.ts`        | `HomeModelMapper` | Transformation functions: `toRoomMapping`, `rawArrayToMapRoomDto`, `toMapInfo` |

`RawRoomMappingData` is a type alias for `([number, string] | [number, string, number | undefined])[]` — the tuple array format returned by `get_room_mapping`.

---

## Mapper Pipeline

Source: `src/roborockCommunication/models/home/mappers.ts`

Three transformation methods in `HomeModelMapper`:

**1. `toRoomMapping(dto: MapRoomDto, rooms: RoomDto[]): RoomMapping`**

Resolves room display name: looks up `rooms` by `dto.id` or `dto.iot_name_id` → uses `room.name` if found, else `dto.iot_name`, else falls back to `"Room ${dto.id}"`.

**2. `rawArrayToMapRoomDto(raw: RawRoomMappingEntry, activeMap: number): MapRoomDto`**

Converts `[roomId, iot_name_id]` or `[roomId, iot_name_id, tag]` tuple from `get_room_mapping` into a `MapRoomDto`, injecting the resolved `activeMap` id as `iot_map_id`.

**3. `toMapInfo(dto: MultipleMapDto): MapInfo`**

Wraps `new MapInfo(dto)` — convenience factory used when a `MultipleMapDto` needs to become the application model.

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

## MapInfoListener Integration

Source: `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts`

`MapInfoListener` is where DTO → Application Model transformation is triggered for all push-based map data (V1 and B01). It calls `HomeModelMapper` and `getSupportedAreas()` internally, then writes results to `AreaManagementService`.

See [Message Listeners Architecture](Message-Listeners-Architecture) for the full listener detail including all five `tryParse*` methods.

---

## AreaManagementService Endpoint

Source: `src/services/areaManagementService.ts`

`AreaManagementService` is the final consumer of room/map data. All state is stored per-device, keyed by `duid`.

| Method                                     | Description                                                                                        |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `setSupportedAreas(duid, areas)`           | Stores room list and fires `areasListener` callback (which writes to Matter `ServiceArea` cluster) |
| `setSupportedMaps(duid, maps)`             | Stores map list                                                                                    |
| `setSupportedAreaIndexMap(duid, indexMap)` | Stores `RoomIndexMap` for segment-id resolution                                                    |
| `getMapInfo(duid)`                         | Fetches latest map info via `MessageRoutingService`; caches result                                 |
| `getRoomMap(duid, activeMap)`              | Fetches raw room mapping; converts to `RoomMapping[]` via `HomeModelMapper`                        |
| `startPeriodicRefresh(duid, intervalMs?)`  | Starts 5-minute refresh interval (default) for room/map data                                       |
| `stopPeriodicRefresh(duid)`                | Clears the refresh interval                                                                        |
| `clearAll()`                               | Wipes all in-memory data and stops all refresh timers                                              |

**Lifecycle**: created by `ServiceContainer`, injected into `ConnectionService` and `MapInfoListener`. The `areasListener` callback fires on every `setSupportedAreas` call, propagating changes to the registered Matter endpoint.

---

## Cross-Links

- [Room / Map Sync Flow](../docs/room-map-sync-flow.md) §2–4 — map fetch paths and DTO → model transformation
- [Message Listeners Architecture](Message-Listeners-Architecture) — `MapInfoListener` detail
- [Service Area Update](Service-Area-Update) — downstream Matter cluster attribute writes
- [Supporting Domains](Supporting-Domains) — `AreaManagementService` lifecycle
