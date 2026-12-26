# Room / Map Sync Flow

Describes how map and room data is fetched, parsed, and pushed to the Matter `ServiceArea` cluster.

---

## Overview

```
DeviceConfigurator.configureDevice
  └─ resolveInitialAreas (sync bootstrap, before robot construction)
        │
        ├─ fetchAndApplyMapInfo → fetchAndApplyRoomMap (active map)
        ├─ [enableMultipleMap] prefetch each map via ensureAreasForMap + switchMap
        └─ sortSupportedAreasByMap
        │
  └─ onConfigure (post-config) → startPeriodicAreaRefresh only
        │
        ├─ V10 (FF off) ──────► client.query (waits for response)
        │                              │
        │                        MapInfoListener (V1 path)
        │
        └─ V10 (FF on) / Q7 / Q10 ──► client.send (fire-and-forget)
                                              │
                                        MapInfoListener (B01 / V1 push path)
                                              │
                                    AreaManagementService
                                    applySupportedAreasResult / setSupportedAreas
                                              │
                                    areas listener callback
                                              │
                                    ServiceArea cluster attributes updated
```

---

## 1. Initialization (`DeviceConfigurator.configureDevice`)

During per-device configuration (before `RoborockVacuumCleaner` is constructed):

1. `roborockService.setDeviceRooms(duid, homeData.rooms)` — caches cloud room names for `HomeModelMapper` name resolution.
2. `roborockService.resolveInitialAreas(duid)` — synchronous bootstrap:
   - `fetchAndApplyMapInfo(duid)` — query-response `getMapInfo`; caches `MapInfo`, applies map list and any rooms embedded in map info.
   - `fetchAndApplyRoomMap(duid, -1)` — query-response `get_room_mapping` for the currently active map.
   - If `enableMultipleMap` is enabled: for each physical map missing rooms, calls `ensureAreasForMap(duid, mapId, { switchFirst: true })` (switches to that map, fetches its room data, merges incrementally).
   - Restores the original active map via `switchMap`.
   - `sortSupportedAreasByMap(duid)` — re-indexes `areaId`s in ascending `mapId` order.
3. Returns `{ supportedAreas, supportedMaps }` to `configureDevice`, which passes them into the `RoborockVacuumCleaner` constructor.

**Important:** `resolveInitialAreas` always uses the sync query-response path (`fetchAndApplyMapInfo` / `fetchAndApplyRoomMap`), even when `enableLiveMapUpdates` is on. The public `getMapInfo` / `getRoomMap` methods use V2 fire-and-forget only for ongoing refreshes.

After all devices are configured (`onConfigureDevice` post-config loop):

1. Calls `registerAreasListener()` per device (stored by `AreaManagementService`) — fires whenever areas/maps change and pushes `supportedMaps`, `supportedAreas` to the Matter `ServiceArea` cluster.
2. Starts a periodic refresh timer (`startPeriodicAreaRefresh`) — defaults to every 5 minutes, re-triggers `getMapInfo`.

---

## 2. Request Path (`AreaManagementService`)

`getMapInfo` and `getRoomMap` decide between two paths based on:

```ts
const useLive = this.liveMapUpdates || !dispatcher.supportsMapQueryResponse;
```

| Protocol | `supportsMapQueryResponse` | FF off                  | FF on       |
| -------- | -------------------------- | ----------------------- | ----------- |
| V10      | `true`                     | query-response (inline) | live (push) |
| Q7       | `false`                    | live (push)             | live (push) |
| Q10      | `false`                    | live (push)             | live (push) |

**Query-response path (V10, FF off):**

- Sends `get_multi_maps_list` / `get_room_mapping` via `client.query`.
- Response is parsed inline and returned directly.
- `AreaManagementService` processes the result and calls `setSupportedMaps` / `setSupportedAreas`.

**Live (fire-and-forget) path:**

- Sends `getMapInfoV2` / `getRoomMapV2` via `client.send` — no return value.
- Device pushes the response asynchronously; `MapInfoListener` handles it.

---

## 3. Push Listener (`MapInfoListener`)

Registered per-device in `ConnectionService` when the device connects. Handles all incoming push messages for map/room data.

### V1 protocol (`tryParseV1MapInfo`, `tryParseV1RoomMap`)

- Reads `Protocol.rpc_response` or `Protocol.general_response` DPS payload.
- If result is a `MultipleMapDto` → builds `MapInfo`, maps rooms via `HomeModelMapper`.
- If result is `RawRoomMappingData` → builds `RoomMap` from raw array entries.

### Q10 / B01 multimap (`tryParseB01MapInfo`)

- Reads `Q10RequestCode.multimap` DPS key.
- Extracts map list from `raw.data`, builds `MapInfo`, calls `areaService.setSupportedMaps`.
- Stores as `pendingB01MapInfo` — rooms arrive separately in the binary map.

### Q7 / B01 query response (`tryParseB01RoomMap`)

- Reads `Q7RequestCode.query_response` DPS key.
- Parses JSON envelope; expects `method === 'service.get_map_list'`.
- Extracts `map_list`, builds `MapInfo`, calls `areaService.setSupportedMaps`.
- Fires `onActiveMapChanged` if a map is marked `cur: true`.

### B01 map binary (`tryParseB01MapBinary`)

- Reads `Protocol.map_response` DPS key (binary buffer).
- Skipped for V1 protocol devices.
- Decrypts using device model short-code and serial number via `B01MapParser`.
- Extracts room IDs, color IDs, and names; each name is normalized via `normalizeB01RoomName` (strips `rr_*` firmware prefixes, applies title case) before being stored; combines with `pendingB01MapInfo` (map list from prior push).
- Calls `updateAreas` with the combined `RoomMap` + `MapInfo`.
- Fires `onActiveMapChanged` if map ID is embedded in the binary.

`B01MapParser` also decodes `currentPose` (field 8) and raw `roomMatrix` bytes (field 13) from the RobotMap protobuf, but production `MapInfoListener` does not use them yet — pose-to-room resolution is **Phase 2 (deferred)**. B01/Q10 `currentArea` is driven by `room_id_list` in status pushes instead (see §6). Phase 1 exposes decode via the `b01-pose-info` CLI only. See [B01 Map Parsing](B01-Map-Parsing).

---

## 4. Area Update (`MapInfoListener.updateAreas`)

```
RoomMap + MapInfo
  └─ getSupportedAreas(homeEntity, logger, enableMultipleMap)
        └─ areaService.applySupportedAreasResult(duid, result, mergeMapId?)
              ├─ setSupportedMaps
              ├─ mergeSupportedAreasByMap (when enableMultipleMap + mergeMapId)
              │     or setSupportedAreaIndexMap + setSupportedAreas (full replace)
              └─ areas listener callback
```

`applySupportedAreasResult` is the unified publish path for live push updates. When `enableMultipleMap` is on and a `mergeMapId` is provided, `mergeSupportedAreasByMap` keeps areas from other maps and re-indexes `areaId`s after appending the incoming map's rooms.

`setSupportedAreas` triggers the areas listener registered in step 1, which pushes:

- `supportedMaps` to Matter `ServiceArea`
- `supportedAreas` to Matter `ServiceArea`
- resets `currentArea` to `null`

---

## 5. Active Map Change (`serviceAreaHandler.handleActiveMapChanged`)

Triggered when `onActiveMapChanged` fires (from `MapInfoListener`):

1. **Discard pending restored run** — if a V1 run was restored after restart and not yet confirmed, it is discarded (see [Service Area Update](Service-Area-Update), Cleaning Run Persistence).
2. **Skip if actively cleaning** — ignores map changes while `operationalState` is one of Running, Paused, SeekingCharger, EmptyingDustBin, CleaningMop, FillingWaterTank, or UpdatingMaps.
3. **Lazy-load rooms** — if no areas exist for the new `mapId`, calls `ensureAreasForMap(duid, mapId)` to fetch and merge them.
4. **Validate against Matter** — intersects area IDs with the Matter `supportedAreas` attribute currently on the endpoint (guards against stale/partial data).
5. Sets `selectedAreas` to valid area IDs on that map.
6. Clears `currentArea`, `estimatedEndTime`, and `progress` (progress mirror reset to `[]`).

---

## 6. Cleaning State → `currentArea` (`serviceAreaHandler.handleServiceAreaUpdate`)

When a status push arrives during cleaning:

- **Run start**: progress is reseeded with Pending rows for the selected areas (or all rooms of the active map) before `currentArea` is resolved.
- **Idle**: restores `selectedAreas` from service, clears `currentArea` and `estimatedEndTime`, and clears progress unless it is already finalized.
- **Docked/Charging with no active cleaning**: publishing is skipped so finalized progress is kept. On the run-end transition, progress is finalized (Operating → Completed, Pending → Skipped) and `currentArea` is cleared.
- **Cleaning, no `cleaningInfo`**: a single selected area is used directly. With multiple selected areas, the V1 resolved segment is used if confirmed, else the last known `currentArea` if still selected, else the first selected area.
- **Cleaning with `cleaningInfo`**: resolves `segment_id` → `areaId` via `RoomIndexMap` (`getAreaId`, then `getAreaIdV2`), then publishes `selectedAreas`, `currentArea`, `estimatedEndTime`, and `progress`. B01/Q10 pushes supply `segment_id` from `room_id_list`.

Details: [Service Area Update](Service-Area-Update).
