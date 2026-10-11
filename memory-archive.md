# Memory Archive

Overflow from `.claude/memory.md` (capped at 10 bullets/section). Still true unless contradicted by newer code — consult when working on the matching area; not read at session start by any agent.

## Architecture Insights (archived)

- `ProgressStruct.estimatedTime` (ServiceArea) spec: set once at Progress-entry creation, unlike `estimatedEndTime` which re-publishes every tick. No per-room historical duration data exists (confirmed Jul 2026); only the active area can get a non-null estimate.
- `ModeUtils.assertModeChange` (matter.js mode-base) never checks operational state for Run/Clean Mode — only "is newMode supported"; mid-clean mode changes already work with zero guards anywhere in the chain.
- `ModeResolver.resolveFallback()` (`modeResolver.ts:55`, pre-fix Jul 22) discarded suction power/water flow entirely once the exact `suctionPower:waterFlow:mopRoute` triple missed all ~19 presets — always returned generic "...Default" (Auto tag). Any real mode (e.g. Max) with a non-canonical water/route combo showed as "Automatic" in HomeKit. Fix: category-aware match on suction power (vacuum/vacuum+mop) or water flow (mop-only) before falling to generic Default.
- Room data (supportedAreas, roomIndexMap) is in-memory only inside `AreaManagementService` private Maps keyed by duid — no file/db persistence.
- Room name resolution (`getSupportedAreas.ts:109-113`): `iot_name` → lookup by `iot_name_id` → `Unknown Room ${randomInt(1000,9999)}`. B01 path normalizes firmware tokens via `normalizeB01RoomName()`; R2 deterministic fallback deferred.
- Q7 map fetch: `Q7MessageDispatcher.getRoomMap`/`getRoomMapV2` fire `service.upload_by_maptype` (`get_room_mapping`) with `{ force: 1, map_type: 0 }` — primary-only, no fallback retry; `activeMap` param retained but not sent.
- `AreaManagementService.clearAll()` wipes all in-memory area data including room names. Fallback room name suffix (`RANDOM_ROOM_MIN=1000`, `MAX=9999`) is non-deterministic — changes every startup.
- `getSupportedAreas` is called from 3 sites: `areaManagementService.getMapInfo`, `areaManagementService.getRoomMap`, `mapInfoListener.updateAreas`.
- V10 cloud `tag` and B01 `roomTypeId` use different numbering (e.g. V10 Kitchen=14, B01 Kitchen=6). B01 sets `RoomMapping.areaType` via `roomTypeIdToAreaTag()` (covers 0–11 + extended 2001–2011 per ioBroker); V10 uses `populateAreaNamespaceTag` tag switch.
- `deviceCapabilityRegistry.ts` (clean-mode-only): `getExtraModes` returns `[]` without feature context, else `[vacFollowedByMopModeConfig]` if `is_clean_then_mop_mode_supported`; `hasSmartPlan` returns `features.is_smart_clean_mode_set_supported`; `getAllKnownModeConfigs` hardcodes `[vacFollowedByMopModeConfig, ...baseCleanModeConfigs]`.
- Feature-gated mode wiring: `deviceConfigurator.ts` → `behaviorFactory.ts` → `buildBehaviorConfig` → `getAllModesForDevice` thread `featureSet`/`newFeatureSet`; `roborockVacuumCleaner.ts` passes them to `getSupportedCleanModes`.
- `cleanModeHandler.ts:35` has only `DeviceSpecs` in scope (no featureSet) — out of scope for feature-gating. `matterStateNames.ts:6` calls `getAllKnownModeConfigs()` at module level (pure name lookup) — no change needed.
- SmartPlan (mode 4) gated by feature flag; VacAndMopDeep (mode 12) dropped — no feature flags found in DeviceFeatures. Decision: drop rather than gate by model string.
- `RoomMapping` stable key candidates: `id` (number), composite `${id}-${iot_map_id}` (string, matches `roomInfos` Map key), `iot_name_id` (string).
- Room data (supportedAreas, roomIndexMap) is in-memory only inside `AreaManagementService` private Maps keyed by duid — no file/db persistence.
- Room name resolution (`getSupportedAreas.ts:109-113`): `iot_name` → lookup by `iot_name_id` → `Unknown Room ${randomInt(1000,9999)}`. B01 path normalizes firmware tokens via `normalizeB01RoomName()`; R2 deterministic fallback deferred.
- Q7 map fetch: `Q7MessageDispatcher.getRoomMap`/`getRoomMapV2` fire `service.upload_by_maptype` (`get_room_mapping`) with `{ force: 1, map_type: 0 }` — primary-only, no fallback retry; `activeMap` param retained but not sent.

## Common Pitfalls (archived)

- `handleCleaningWithoutInfo`'s `robot.getAttribute(ServiceArea.id,'currentArea',...)` reuse read (`serviceAreaHandler.ts:309`, PR #150/ef1efb1) was suspected unreliable from an older capture — SUPERSEDED (Aug 3, 2026): re-checked against `exampleData/matterbridge.log` (this is the only call site of that read, 34/34 occurrences match the prior write) — reads correctly in this capture. The "Fix (Jul 25): `AreaManagementService.lastKnownAreaCache`" previously recorded here was never actually implemented (`grep` confirms zero occurrences anywhere in `src/`) — treat as an unimplemented/aspirational note, not a shipped fix.
- `src/roborockCommunication/map/v1/` (not `map/legacy/`) is the live import path for `mapParser.js`/`v1MapDecryptor.js` — pre-existing uncommitted rename (Jul 3, 2026); don't revert if dirty.
- `Device` (`roborockCommunication/models/device.ts`) has no `.rooms` — room data lives in `Device.mapInfos: MapEntry[]` (each entry has `.rooms: MapRoomDto[]`).
- `npm run format` covers `**/*.md` — it can reformat markdown emphasis in unrelated dirty files. Diff-check after formatting and revert out-of-scope changes.
- `LegacyMapParser` V1 widths: position x/y are `Int32LE` 4 bytes apart (`+0`, `+4`); image `segmentCount` `UInt32LE` at `+0x08`, top/left/height/width `Int32LE` at `+0x0c..+0x18`. Cross-check binary layouts against a second OSS parser.

## Decisions Made (archived)

- `commonCommands.ts` `SELECT_AREAS` handler only calls `setSelectedAreas` (queued, no live redirect); `trySwitchMap` fires an unguarded map-switch — do not enable `ServiceArea.Feature.SelectWhileRunning` until an idle/running guard exists.
- Group C masks `2147483648` (2^31) and `1073741824` (2^30) use `!== 0` comparison (JS signed-32-bit bitwise behavior).
- Legacy V1 map room names: not in `"rr"` binary — from `get_multi_maps_list` (`rooms[].iot_name`) filtered by active `mapFlag` (`map_status >> 2`); helpers in `src/cli/mapListHelpers.ts`. Active map unknown (sentinel 63) → `(unnamed)`, never flatten all maps (room ID collision).
- B01 `currentPose`/`roomMatrix` (Q10): Protocol 301 carries the whole payload as one opaque buffer (`messageDeserializer.ts:120-128`) — no new Protocol enum/listener; fields are siblings of `roomDataInfo` in `SCMap.RobotMap` already reaching `tryParseB01MapBinary()`. Extend `roborockProto.ts`/`b01MapParser.ts`/`types.ts` only.
- `roomMatrix` pixel decode deliberately unimplemented (`resolveRoomFromPose()` → `undefined`): no OSS reference decodes it, and a wrong guess would silently corrupt `currentArea`. Skeleton shipped; algorithm deferred until real Q10 capture.
- Two-phase pattern for unverifiable device-protocol features: Phase 1 = standalone CLI command (`connectDevice()` + `waitForPush()` skeleton) for real-hardware verification; Phase 2 wires the shared dependency-free pure module into production.
- Pose (`MapInfoListener`) and status (`B01StatusListener`) are decoupled — join via cache-write/read pair on `AreaManagementService` (per-duid `Map` + `setX`/`getX`, like `supportedAreaIndexMaps`), NOT a new `ServiceAreaUpdateMessage` field.
- Matterbridge SDK's `RoboticVacuumCleaner.createDefaultServiceAreaClusterServer` hardcodes `ServiceArea.Feature.Maps` only, no feature-flag param — enabling `ProgressReporting` requires overriding the method in `RoborockVacuumCleaner`, not a constructor arg. Override must copy base class's default literal arrays verbatim (line 154-175 `roboticVacuumCleaner.ts` in SDK).
- `ServiceAreaBaseServer.selectAreas()` (`@matter/node` SDK) has zero operational-state guard — SDK never enforces `SelectWhileRunning`; safety must come from our own command handler.
- B01/V1 status listener isolation: register `B01StatusListener` only when `device.pv === ProtocolVersion.B01`, `V1StatusListener` otherwise — in `connectionService.ts` `initializeMessageClientForLocal`. `MapInfoListener` stays dual-protocol (internal guards); do not split `ResponseBroadcasterFactory.register()`.
- SkipArea: `RoborockServiceAreaServer` extends `MatterbridgeServiceAreaServer`; V10 `stop_segment_clean` via `skipRoomCleaning`; Q10/Q7 throw → `InvalidInMode`. Progress/currentArea via `finalizeSkipArea()` + `markAreaSkipped`/`getNextPendingArea`.
- `resolveInitialAreas` (`areaManagementService.ts:273`) fetches the device's CURRENTLY-ACTIVE map's rooms first (`fetchAndApplyRoomMap(duid,-1)`) before the per-map loop (line 276) — that map's rooms always land as areaId 0..N-1 regardless of its `mapInfo.maps` index, so `supportedAreas` order silently depends on which map was active at restart, not map index. Fix: sort by mapId once after bootstrap, not inside `mergeSupportedAreasByMap` (reused by live-update runtime paths where insertion-order stability matters).
- `src/errors/` had 22/30 dead subclasses (whole `CommunicationError.ts`/`ConfigurationError.ts`/`ValidationError.ts` files) with test coverage only in their own dedicated `src/tests/errors/*.test.ts` — no production `throw`/`instanceof`. Verify via per-class grep before trusting an audit's dead-code count.
- `deviceBuilder.ts:buildDevices()` (CLI-only) vs `deviceManagementService.ts:listDevices()` (plugin runtime) build similar `Device` shapes but scenes-source differs: CLI reads embedded `device.scenes`, service calls live `getScenes()` API — not safe to unify without dropping the live call or changing `buildDevices()`'s signature.
- `MatterbridgeServiceAreaServer.selectAreas` (`@matterbridge/core`) unconditionally calls `super.selectAreas(request)` with the ORIGINAL request AFTER our command handler runs, writing `this.state.selectedAreas` directly (bypasses `updateAttribute`). Any empty-input resolution must intercept in `RoborockServiceAreaServer.selectAreas` and forward a RESOLVED request to `super.selectAreas`, not `updateAttribute` from `roborockVacuumCleaner.ts`'s command handler — that write always loses the race.
- `extra_time` → `estimatedEndTime` removed (Jul 2026); replacement: V1-only opt-in `enableEstimatedEndTime` (default off) + `clean_time`/`clean_percent` linear ETA in `src/share/estimatedEndTime.ts`; B01/Q7/Q10 stay `null`.
- `robot.homeInFo.activeMapId` inits to `-1` (`deviceConfigurator.ts:105`), only written via B01/Q7 `onActiveMapChanged` — V10/V1 NEVER updates it. `RoomIndexMap.getAreaId(roomId,mapId)` then always misses for V10/V1 multi-map; `getAreaIdV2(roomId)` is the correct fallback.
- No "currently selected map" Matter attribute exists — Apple Home infers active map from which map's rooms appear first in `supportedAreas`/`selectedAreas` (mirrors `roborockService.ts:350` `buildCleanCommand`).
- `handleActiveMapChanged` (`serviceAreaHandler.ts:234-275`) has no idle/cleaning guard — unconditionally overwrites `selectedAreas`/`currentArea`/`progress`; only matters if the device reports a genuinely different active map mid-clean.
- Shared state-update helper pattern (`applyResolvedStateUpdates`, `deviceStateHandler.ts:22-49`): extract identical Promise.all/snapshot/completion blocks into a private async helper; callers keep their own state resolution and return values.
- `AreaManagementService.supportedRoutines` (routine-as-room, `mapId=999`) is structurally separate from `supportedAreas` — "all rooms of active map" logic from `getSupportedAreas` excludes routines automatically.
- `homeInFo.activeMapId` alone is unreliable for active-map inference (stays -1 for V10/V1). Fallback order used in `SELECT_AREAS` empty-list handling: Matter `selectedAreas` mapId → `activeMapId` (if not -1) → first `supportedAreas` mapId.

## Common Pitfalls (archived)

- Plan contracts can be internally inconsistent (param signature contradicting stated behavior) — implementer following the plan literally can still ship an unused-param diagnostic; reviewer must verify plan intent, not just conformance.
- `handleDeviceStatusSimpleUpdate` (`deviceStateHandler.ts`) had zero direct test coverage as of Jul 2026 audit — only `handleDeviceStatusUpdate` was tested; check before assuming refactors there are test-guarded.
- `decodeFeatureSet` returns all-false on invalid `featureSet` (try/catch around `BigInt()`); Group D nibble extraction returns false on out-of-range/non-hex chars.
- `Device` (`roborockCommunication/models/device.ts`) has no `.rooms` — room data lives in `Device.mapInfos: MapEntry[]` (each entry has `.rooms: MapRoomDto[]`).
- `npm run format` covers `**/*.md` — it can reformat markdown emphasis in unrelated dirty files. Diff-check after formatting and revert out-of-scope changes.

## Test Patterns (archived)

- **handleActiveMapChanged Matter guard:** pass `matterSupportedAreas` as 3rd arg to `createMockRobot` — `getAttribute(ServiceArea.id,'supportedAreas')` must intersect service-cache areas or `updateAttribute(selectedAreas)` is skipped.
- **mapInfoListener V1 enrichment:** call `onMessage` twice (map-info msg then room-map msg) on same listener; `getAreasPassedToService()` asserts `locationName`/`mapId` from `pendingV1MapInfo`.
- **AreaManagementService live bootstrap:** `resolveInitialAreas` with `liveMapUpdates=true` still calls sync `getMapInfo`/`getRoomMap` (not V2); public `getMapInfo`/`getRoomMap` on live service use V2 only — assert sync mocks not called on public methods.
- **SkipArea progress helpers:** unit-test exported `markAreaSkipped`/`getNextPendingArea` in `serviceAreaHandler.test.ts`; multi-room no-info path keeps `selectedAreas`, sets `currentArea` to first — update `platformRunner.test.ts` if stale.
- **estimatedEndTime handler tests:** all platform mocks need `configManager: createMockConfigManager(enabled)`; use `vi.useFakeTimers()` + `vi.setSystemTime` for handler ETA assertions (not the pure helper).
- **estimatedEndTime pure helper:** test `computeEstimatedEndTimeFromCleanProgress` with injected `nowEpochSeconds` — no fake timers; `cleanPercent=25,cleanTime=60` → `now+180`; `cleanPercent=100` → `now`.
- **createDefaultRvcCleanModeClusterServer tests:** override declares `RvcCleanMode.Feature.DirectModeChange` via `.with(...)`; defaults `currentMode=1`, three modes (Vacuum/1, Mop/2, DeepClean/3); returns `this` for chaining.
- **VacuumStatus tests:** `it.each` full `VACUUM_ERROR_TO_MATTER` table in `src/tests/model/VacuumStatus.test.ts`; unknown `999`/`47` → `UnableToCompleteOperation`; `hasError` for None/unknown/33; `VACUUM_ERROR_TO_MATTER.size` vs enum count. Slim semantic groups in `getOperationalStates.test.ts`.
- **CLI command tests (`src/tests/cli/`):** mock module boundaries via `vi.mock` with relative `.js` paths, static-import after the mocks. Class constructor mocks need a real `function` (not arrow) in `mockImplementation` or `new` throws.
- **AreaManagementService.resolveInitialAreas tests:** calls `getMapInfo` then `getRoomMap`, catches errors without throwing. Verify call order with `mock.invocationCallOrder`, error logging with `logger.error`.
- **RoborockVacuumCleaner constructor:** pass `resolvedAreas`/`resolvedMaps` (7th/8th params); `initializeDeviceConfiguration` merges resolved first, routines appended (map 999 if `showRoutinesAsRoom`). Use `asPartial<...>` for both config mocks.
- **handleDeviceStatusSimpleUpdate tests:** shared `applyResolvedStateUpdates` helper; mock `DockStationStatus` via `asPartial` with all 6 status codes + `hasError`. Test Idle/Cleaning, operationalError resolution, dss short-circuit, completion timing.
- **buildProgressUpdate tests:** `estimatedTime` set only on newly-created active-area entry; existing entries never overwritten; status transitions preserve `estimatedTime`. Call with `(existing, selectedAreas, activeAreaId, estimatedTimeForActiveArea)`.

## B01/Q7/Q10 current-room detection — reference research (external)

- No reference (python-roborock, ioBroker.roborock, roborock-gitlab) has a working current-room resolver for B01/Q7/Q10 — unsolved across the whole OSS ecosystem.
- python-roborock Q10 has `Q10TracePacket.robot_position` (protocol-302-style trace packet, `02 01` marker, `b01_q10_map_parser.py`) — live x/y from a different message than the room-list map; cached in `MapContentTrait.robot_position` but never joined to a room id.
- ioBroker.roborock `Q10MapCreator.ts` dock-anchor fallback (~70-79, 853-904) exists because the live map often omits the robot pose in the field — Q10 live position is unreliable in practice.
- roborock-gitlab `b01.proto` declares a richer `SCMap.RobotMap` (mapData, currentPose, roomMatrix, roomChain) than our `roborockProto.ts`; `MapContainerB01.getRobotPosition()` (:19-26) is a working `currentPose` reader — the empty `MapRendererB01.render()` stub is an unrelated class.
- `roborock-gitlab` (`@functor/roborock`) is reference-quality but NOT in `wiki/reference-workspaces.md` — flagged as a doc gap.
- No reference derives current-room from clean-record/history data — those carry only aggregate session totals, never per-room breakdowns.

## featureSet / newFeatureSet (python-roborock reference)

- Python ref: `feature_set`/`new_feature_set` (str) on `HomeDataDevice` (`containers.py:298-299`) from home data API; third source `feature_info` (int array) via `APP_GET_INIT_STATUS` RPC. All decoded by `DeviceFeatures.from_feature_flags()` (`device_features.py:560-640`).
- `featureSet` → 64-bit int (`new_feature_info`): lower and upper 32 bits gate different feature groups. `newFeatureSet` → hex string (`new_feature_info_str`): bits extracted by nibble index from the right.
- Our plugin: `featureSet`/`newFeatureSet` typed on `Device` (`models/device.ts:38-39`); capability gating was static model-string lookup only until `featureSetDecoder`.
- `NewFeatureStrBit` enum: 79 members, values 32–120 with gaps; `TIDYUP_ZONES = MECHANICAL_ARM_MODE = 89` (alias).
- `DeviceFeatures` dataclass: 7 source groups + 3 raw (`int`/`str`/`list[int]`) diagnostic fields.
- `featureSetDecoder.ts` (`src/share/`, first hex-parsing code in `src/`): `decodeFeatureSet` wraps `BigInt(featureSet)` in try/catch → private `buildAllFalse()` on failure; bit 89 intentionally decoded into both `is_mechanical_arm_mode_supported` and `is_tidyup_zones_supported`.
- **ModeHandler tests (IdleModeHandler):** test `canHandle(mode, activity)` returns true only for target activity (Idle), false for others (Cleaning/Mapping/unknown). Integration: add tests to `behaviorConfig.test.ts` that call `registry.handle(duid, mode, activity, context)` and verify `roborockService` method + logger call; run on both DefaultBehavior and BehaviorSmart configs.
