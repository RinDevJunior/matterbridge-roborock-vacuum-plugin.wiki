# Startup & Initialization

This page documents the three lifecycle hooks in `src/module.ts` that control plugin startup, configuration, and shutdown: `onStart()`, `onConfigure()`, and `onShutdown()`.

---

## `onStart()` Sequence

Source: `src/module.ts:147-197`

`onStart()` is the primary initialization entry point. It runs once when Matterbridge loads the plugin. Config migrations have already run by then, in `initializePlugin()`. The sequence is:

### 1. Preconditions

- Awaits `this.ready` and `this.clearSelect()` — Matterbridge lifecycle helpers that confirm the platform is ready to accept registrations.
- Initializes `NodePersist` storage at `<matterbridgePluginDirectory>/matterbridge-roborock-vacuum-plugin/persist`.
- If a config migration changed the config → saves it.
- If the migration found the retired `clearStorageOnStartup` switch on (with advanced features on) → returns early; `onConfigure` clears the storage.
- If the migration found the retired `forceAuthentication` switch on → clears persist storage once, so the plugin logs in again.
- If `enablePersistCleaningState` is on → creates `CleaningRunStateStore` (`platform.cleaningRunStateStore`). If off → `removeSavedCleaningRuns()` deletes every saved `cleaningRun:*` key (`src/module.ts`).

### 2. Config Validation

Calls `PlatformConfigManager.validateConfig()`, which verifies that `username` is present in the config. If validation fails, startup aborts.

### 3. Device Discovery

Calls `DeviceDiscovery.discoverDevices()`:

1. Loads or generates a `sessionId` (UUID) in persist storage.
2. Creates `RoborockService` with `RoborockAuthenticateApi` and `RoborockIoTApi` factories.
3. Authenticates via `AuthenticationCoordinator.authenticate()`. If authentication is incomplete (e.g. a 2FA verification code is pending) the method returns `false` and `onStart` aborts, waiting for the user to complete auth and restart.
4. Calls `roborockService.listDevices()` to fetch the full device list from the Roborock cloud.
5. Filters devices through whitelist (`isDeviceAllowed`) and supported-model check (`isSupportedDevice`). Unsupported or non-whitelisted devices are logged and skipped.
6. If server mode is disabled, keeps only `vacuums[0]` after filtering.
7. For each passing vacuum: calls `roborockService.initializeMessageClient(vacuum, userData)` (establishes MQTT connection) and `registry.registerDevice(vacuum)`.

### 4. Device Configuration

Calls `DeviceConfigurator.onConfigureDevice(roborockService)`:

1. Sets a `deviceNotify` callback on `roborockService` that routes incoming device status messages to `PlatformRunner.updateRobotWithPayload`.
2. For each vacuum in the registry, calls `configureDevice(vacuum, roborockService)`:
   - `roborockService.initializeMessageClientForLocal(vacuum)` — establishes a local TCP connection to the device IP.
   - If `vacuum.serialNumber` is missing, fetches it via MQTT using the `get_serial_number` RPC call.
   - `roborockService.setDeviceRooms(duid, homeData.rooms)` — caches cloud room names for mapper name resolution.
   - `roborockService.resolveInitialAreas(duid)` — **synchronous bootstrap** of map info + room data before the Matter endpoint is created (see [Room / Map Sync Flow](Room-Map-Sync-Flow) §1).
   - Cleaning-run restore (V1 with flag on): loads the saved snapshot via `CleaningRunStateStore`. If it validates (3 h age, matching area fingerprint, known area IDs), the seed is passed as the optional 8th `RoborockVacuumCleaner` constructor argument and `AreaManagementService.markRestoredRunPending(duid)` is called. The first status update either confirms the run (`cleaning`) or discards it (`docked`/`idle`), via `consumeRestoredRunPending`.
   - Creates a `RoborockVacuumCleaner` Matterbridge endpoint with pre-resolved `supportedAreas` / `supportedMaps`, plus all supported clean modes, run modes, and routines.
   - Calls `registerAreasListener()` (stored by `AreaManagementService`) — when supported maps/areas change, the callback pushes updated data to the Matter ServiceArea cluster.
   - Calls `configureBehavior(...)` to build a `BehaviorDeviceGeneric` with all command handlers wired to the device.
   - Calls `robot.configureHandler(behaviorHandler)` to connect Matter cluster commands to behavior logic.
   - Calls `addDevice(robot)` — registers the endpoint with Matterbridge (`platform.registerDevice`) and with the internal registry (`registry.registerRobot`).
3. For each configured device: calls `roborockService.activateDeviceNotify(robot.device)` to start local polling.
4. Calls `platformRunner.requestHomeData()` for the initial cloud data sync.
5. Calls `platformRunner.activateHandlerFunctions()` to enable routing of incoming device notifications.
6. For each device: schedules periodic area refreshes with `startPeriodicAreaRefresh(duid)` (defaults to every 5 minutes, re-triggers `getMapInfo`). Initial map/room data is **not** fetched here — that happens in step 2 via `resolveInitialAreas`.

### 5. Completion

Sets `startupCompleted = true`. Subsequent calls to `onConfigure` use this flag to determine whether to proceed.

---

## `onConfigure()` Sequence

Source: `src/module.ts:218-246`

`onConfigure()` is called by Matterbridge after all devices have been registered. It sets up ongoing background tasks.

1. Calls `super.onConfigure()`.
2. **One-time storage clear**: only if the config migration found the retired `clearStorageOnStartup` switch on (see [Configuration Domain](Configuration-Domain)). Runs the CLEAR STORAGE action:
   - Clears persist storage.
   - Unregisters all Matterbridge devices (with a delay to allow graceful teardown).
   - Shows a toast and requests a Matterbridge restart.
3. If startup did not complete (`startupCompleted = false`, which includes the storage clear above) → returns without starting background tasks.
4. Calculates `intervalMs = (refreshInterval ?? 60) * 1000 + 100` for the cloud-polling interval.
5. Starts a `setInterval` that calls `platformRunner.requestHomeData()` on each tick.
6. Calls `platformRunner.startWatchdog()` — logs a warning for any robot that has not received an update for more than 5 minutes.
7. Shows a snackbar: "Roborock Vacuum Plugin is ready".

---

## `onShutdown()` Sequence

Source: `src/module.ts:248-273`

`onShutdown()` is called when Matterbridge is stopping or the plugin is being unloaded.

1. Calls `super.onShutdown(reason)`.
2. Clears the home-data polling interval started in `onConfigure`.
3. Calls `burstPolling.stopAllBurstPolling()` — cancels all active burst-poll timers.
4. Calls `platformRunner.stopWatchdog()` — clears the watchdog interval.
5. Calls `roborockService.stopService()` — tears down the `ServiceContainer`: disconnects MQTT clients, disconnects local TCP clients, and clears in-memory maps.
6. If `unregisterOnShutdown` is enabled in config → calls `unregisterAllDevices(UNREGISTER_DEVICES_DELAY_MS)` to remove all Matter endpoints from Matterbridge.
7. Sets `startupCompleted = false`.

No cleaning-run state is saved at shutdown, so the last status update before shutdown can be lost on restart.
