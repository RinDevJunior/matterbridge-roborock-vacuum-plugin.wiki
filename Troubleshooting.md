# Troubleshooting

Common issues when running the Matterbridge Roborock plugin, how to diagnose them, and where to look in code or logs.

For issue reports, follow [`docs/README_REPORT_ISSUE.md`](../docs/README_REPORT_ISSUE.md) — include Matterbridge logs and reproduction steps.

---

## Prerequisites Checklist

| Requirement                                | Symptom if wrong                              |
| ------------------------------------------ | --------------------------------------------- |
| Matterbridge **childbridge** mode          | Plugin does not load or devices do not appear |
| Node **22.13+, 24 or 26** (`engines.node`) | Install or runtime errors                     |
| Matterbridge **≥ 3.11.8**                  | API mismatch with `matterbridge` package      |
| Valid Roborock account + home selected     | No devices discovered                         |
| Plugin built (`npm run build`)             | Stale or missing `dist/` behavior             |

After `npm install`, run `npm run build:local` if the plugin fails to register.

---

## Device Stuck on "Updating" (state 14)

Roborock firmware state `14` = **Updating**. Apple Home may show "Updating" indefinitely if:

1. The robot is actually installing firmware — wait for the Roborock app to finish.
2. Cloud polling returns stale state — check whether `hasRealTimeConnection` is true; live MQTT should override within seconds.
3. Watchdog fires — log line: `No status update received in the last 5 minutes` (`WATCHDOG_THRESHOLD_MS`).

**Actions:**

- Confirm robot is online in the official Roborock app.
- Restart Matterbridge after firmware update completes.
- Enable burst polling path by sending any command (triggers faster status refresh).

Status code reference: [`docs/status.md`](../docs/status.md) and [Status Update Flow](Status-Update-Flow).

---

## No Devices Appear in Apple Home

| Cause                     | Log hint                    | Fix                                                |
| ------------------------- | --------------------------- | -------------------------------------------------- |
| Whitelist excludes device | `not in whiteList`          | Pick the vacuum with + in `whiteList`, or clear it |
| Unsupported model prefix  | `not a supported model`     | Model must be `roborock.vacuum.*`                  |
| Server mode off           | Only first vacuum used      | Set `enableServerMode: true` for multi-robot       |
| Auth failure              | `AUTH_ERROR` / token errors | Press RE-LOGIN in plugin settings, then restart    |
| Wrong home ID             | Empty device list           | Select correct home in plugin config               |

See [Device Discovery & Filtering](Device-Discovery-Filtering) and [Authentication Flow](Authentication-Flow).

---

## Connection / MQTT Issues

| Symptom                       | Likely cause                     | Investigation                                  |
| ----------------------------- | -------------------------------- | ---------------------------------------------- |
| Repeated reconnect logs       | Network / firewall blocking MQTT | Check LAN; email notification may fire         |
| `Failed to connect to device` | `DeviceConnectionError`          | DUID in metadata; verify local key from cloud  |
| `no local key for device`     | Missing key in home data         | Re-fetch home; check shared device permissions |
| Hello timeout                 | Robot asleep or wrong IP         | `HELLO_RESPONSE_TIMEOUT_MS` (10 s); wake robot |

Connection constants: [Constants Reference](Constants-Reference). Transport detail: [MQTT & Local Communication](MQTT-Local-Communication).

---

## Rooms Show as "Room 1" / Generic Names at Startup

| Cause                           | Mitigation                                                    |
| ------------------------------- | ------------------------------------------------------------- |
| Map info arrived after room map | `resolveInitialAreas` sync-bootstrap before endpoint creation |
| Missing `iot_name` in raw tuple | `enrichMapRoomDtoFromMapInfo` uses cached `MapInfo` names     |
| Live map updates race           | Initial bootstrap bypasses V2-only path                       |

If names appear then revert, check for a later `ServiceAreaUpdate` that merges without names — see [Room / Map Sync Flow](Room-Map-Sync-Flow).

---

## Secondary Map Visible Without Rooms

| Config                     | Expected behavior                                             |
| -------------------------- | ------------------------------------------------------------- |
| `enableMultipleMap: false` | Only primary map + Routine pseudo-map (`ROUTINE_MAP_ID` 999)  |
| `enableMultipleMap: true`  | All physical maps with rooms after bootstrap `switchMap` loop |

Extra map with zero rooms usually means multi-map bootstrap did not run or live push merged map list before room fetch completed.

---

## ValidationError: AreaID 0 Not in Supported Areas

Matter rejects `selectedAreas` containing IDs not in `supportedAreas`.

Common triggers:

- Active map changed while cleaning (handler skips switch during clean).
- Live map update published map list before room data loaded.
- Routine area selected on wrong map context.

Fix path: `handleActiveMapChanged` intersects selection with current `supportedAreas` before write. See [Service Area Update](Service-Area-Update).

---

## Live Map Updates vs Polling

| `liveMapUpdates` | Room/map source                                                                |
| ---------------- | ------------------------------------------------------------------------------ |
| OFF              | Periodic / on-demand `getMapInfo` + `getRoomMap` (V1-style)                    |
| ON               | `MapInfoListener` push path for updates; **initial** load still sync-bootstrap |

If rooms never appear with live updates ON, verify `resolveInitialAreas` completed in logs before handler activation.

---

## Q10 / B01 Devices

| Issue                            | Notes                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------- |
| Device in list but commands fail | Q10 dispatcher partially implemented — check logs for `Q10MessageDispatcher` |
| Map rooms empty                  | B01 binary parse may fail — see [B01 Map Parsing](B01-Map-Parsing)           |
| Requires API v3                  | Home fetch must merge v3 device list                                         |

Q10 (`ss07`) is explicitly **not** fully supported — see [Supported Devices](Supported-Devices).

---

## Clean Modes Missing or Wrong

1. Feature flags not yet decoded — need `featureSet` / `newFeatureSet` from device status.
2. Smart Plan requires `is_smart_clean_mode_set_supported`.
3. Mode label mismatch — check [Clean Mode Domain](Clean-Mode-Domain).

---

## Estimated End Time Not Showing

Gated by `enableEstimatedEndTime` in advanced settings. Only active when:

- Config flag is ON.
- V1 status path provides `clean_time` / `clean_percent`.
- `clean_percent` ≥ `MIN_CLEAN_PERCENT` (5).

See [Service Area Update](Service-Area-Update).

---

## Cleaning Run Not Restored After Restart (Persist Cleaning State)

Setting: `enablePersistCleaningState` (advanced features, **V1 vacuums only**, experimental).

- While a clean is running, the plugin saves the selected rooms and per-room progress. After a restart it restores them if the robot is still cleaning.
- A saved run is **not** restored when the room list changed, the snapshot is too old, the device or version does not match, or the run is empty. Logs show `Saved cleaning run not restored: <reason>`.
- Turning the flag **OFF** deletes all saved cleaning-run data at startup.

## Clean Ends Early With Go Home

A clean can stop and return to the dock when a Matter controller sends `goHome`. Check your automations and scenes first. The plugin maps `GoHome` to `stopAndGoHome`, which uses `app_charge` on the device.

## Filter Life Percentage Does Not Match the Roborock App

- The plugin computes filter condition from `filter_work_time` against a rated life of **540000 s (150 h)**. Other values in the Roborock app will not match.
- Reads only apply to **V1** devices. Check the raw value with `npm run cli -- --command custom --duid <duid> --method get_consumable` (see [CLI Tool](CLI-Tool-Domain)).

## Scheduled Apple Home Clean Does Not Start (selectAreas Hang)

**Symptom:** an automation that sends `selectAreas` and then starts the clean does nothing on some days, usually after a finished clean. The log shows `Tx ... waiting on @...` after `selectAreas`, and no `selecting areas` or start line follows.

**Cause:** the old `selectAreas` / `skipArea` path awaited `updateAttribute('progress')` inside the command transaction. That waits on the lock the command holds, so the command never returns. Every later `selectAreas` queues behind it.

**Action:** restart Matterbridge to clear the stuck transaction. Confirm the fix is in your version (the release after 1.2.0-rc06, PR #184). Until then, the hang can return after the next finished clean.

See [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) for the rule and [Service Area Update](Service-Area-Update) for progress handling.

---

## Build / Test Failures After Pull

```sh
npm run deepClean
npm install
npm run build:local
npm run test:ci
```

Common test failure: `resolveInitialAreas is not a function` — update mocks in `src/tests/helpers/testUtils.ts`.

---

## Log Collection

1. Reproduce with Matterbridge logging enabled.
2. Download **MATTERBRIDGE LOG** from the Matterbridge UI.
3. Sensitive fields are redacted via `sensitiveDataRegexReplacements` before filter logger output — tokens/passwords should not appear verbatim.

Open issue: [GitHub Issues](https://github.com/RinDevJunior/matterbridge-roborock-vacuum-plugin/issues)

### Which Controller Sent a Command

Each Matter command logs at info level, e.g. `Pause command from fabric 2 "Home", peer node 0x..., session 0x...`. Use it to tell which controller (fabric label/index) and which peer node issued a command. A line reading `commissioning (PASE) session` means the command came during commissioning. Keys are never logged. Format source: [Command Dispatch Flow](Command-Dispatch-Flow#2a-bis-command-sender-logging).

---

## Diagnostic Flow (overview)

```
Accessory wrong in Home?
        │
        ├─ No accessory at all → discovery / auth / whitelist / server mode
        │
        ├─ Status frozen → connection / watchdog / cloud poll skip
        │
        ├─ Wrong rooms/maps → area bootstrap / enableMultipleMap / liveMapUpdates
        │
        ├─ Command fails → dispatcher logs (V10 vs Q7 vs Q10)
        │
        └─ Error banner → ErrorOccurred path → Error-Handling-Reporting
```

---

## Cross-Links

- [Error Handling & Reporting](Error-Handling-Reporting) — vacuum/dock error codes in Home
- [Error Class Hierarchy](Error-Class-Hierarchy) — plugin thrown errors in logs
- [Polling & Real-Time Connection](Polling-Real-Time-Connection) — burst polling and backoff
- [Configuration Domain](Configuration-Domain) — all tunable settings
- [CLI Tool](CLI-Tool-Domain) — probe device protocol without Matterbridge
