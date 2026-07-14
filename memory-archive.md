# Memory Archive

Overflow from `.claude/memory.md` (capped at 10 bullets/section). Still true unless contradicted by newer code — consult when working on the matching area; not read at session start by any agent.

## Architecture Insights (archived)

- `getSupportedAreas` is called from 3 sites: `areaManagementService.getMapInfo`, `areaManagementService.getRoomMap`, `mapInfoListener.updateAreas`.
- V10 cloud `tag` and B01 `roomTypeId` use different numbering (e.g. V10 Kitchen=14, B01 Kitchen=6). B01 sets `RoomMapping.areaType` via `roomTypeIdToAreaTag()` (covers 0–11 + extended 2001–2011 per ioBroker); V10 uses `populateAreaNamespaceTag` tag switch.
- `deviceCapabilityRegistry.ts` (clean-mode-only): `getExtraModes` returns `[]` without feature context, else `[vacFollowedByMopModeConfig]` if `is_clean_then_mop_mode_supported`; `hasSmartPlan` returns `features.is_smart_clean_mode_set_supported`; `getAllKnownModeConfigs` hardcodes `[vacFollowedByMopModeConfig, ...baseCleanModeConfigs]`.
- Feature-gated mode wiring: `deviceConfigurator.ts` → `behaviorFactory.ts` → `buildBehaviorConfig` → `getAllModesForDevice` thread `featureSet`/`newFeatureSet`; `roborockVacuumCleaner.ts` passes them to `getSupportedCleanModes`.
- `cleanModeHandler.ts:35` has only `DeviceSpecs` in scope (no featureSet) — out of scope for feature-gating. `matterStateNames.ts:6` calls `getAllKnownModeConfigs()` at module level (pure name lookup) — no change needed.
- SmartPlan (mode 4) gated by feature flag; VacAndMopDeep (mode 12) dropped — no feature flags found in DeviceFeatures. Decision: drop rather than gate by model string.
- `RoomMapping` stable key candidates: `id` (number), composite `${id}-${iot_map_id}` (string, matches `roomInfos` Map key), `iot_name_id` (string).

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

## Common Pitfalls (archived)

- Plan contracts can be internally inconsistent (param signature contradicting stated behavior) — implementer following the plan literally can still ship an unused-param diagnostic; reviewer must verify plan intent, not just conformance.
- `handleDeviceStatusSimpleUpdate` (`deviceStateHandler.ts`) had zero direct test coverage as of Jul 2026 audit — only `handleDeviceStatusUpdate` was tested; check before assuming refactors there are test-guarded.

## Test Patterns (archived)

- **handleActiveMapChanged Matter guard:** pass `matterSupportedAreas` as 3rd arg to `createMockRobot` — `getAttribute(ServiceArea.id,'supportedAreas')` must intersect service-cache areas or `updateAttribute(selectedAreas)` is skipped.
- **mapInfoListener V1 enrichment:** call `onMessage` twice (map-info msg then room-map msg) on same listener; `getAreasPassedToService()` asserts `locationName`/`mapId` from `pendingV1MapInfo`.
- **AreaManagementService live bootstrap:** `resolveInitialAreas` with `liveMapUpdates=true` still calls sync `getMapInfo`/`getRoomMap` (not V2); public `getMapInfo`/`getRoomMap` on live service use V2 only — assert sync mocks not called on public methods.
- **SkipArea progress helpers:** unit-test exported `markAreaSkipped`/`getNextPendingArea` in `serviceAreaHandler.test.ts`; multi-room no-info path keeps `selectedAreas`, sets `currentArea` to first — update `platformRunner.test.ts` if stale.
- **estimatedEndTime handler tests:** all platform mocks need `configManager: createMockConfigManager(enabled)`; use `vi.useFakeTimers()` + `vi.setSystemTime` for handler ETA assertions (not the pure helper).
- **estimatedEndTime pure helper:** test `computeEstimatedEndTimeFromCleanProgress` with injected `nowEpochSeconds` — no fake timers; `cleanPercent=25,cleanTime=60` → `now+180`; `cleanPercent=100` → `now`.
- **createDefaultRvcCleanModeClusterServer tests:** override declares `RvcCleanMode.Feature.DirectModeChange` via `.with(...)`; defaults `currentMode=1`, three modes (Vacuum/1, Mop/2, DeepClean/3); returns `this` for chaining.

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
