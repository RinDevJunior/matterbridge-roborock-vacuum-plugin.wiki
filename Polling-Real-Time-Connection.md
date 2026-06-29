# Polling & Real-Time Connection Management

This page documents how the plugin keeps device state up to date through a combination of real-time push events, local polling, burst polling during active cleaning, a watchdog for stale connections, and a cloud polling fallback.

---

## Real-Time Push vs. Polling Fallback

The plugin supports two real-time push paths depending on the device's protocol version:

| Protocol                    | Real-Time Listener  | Transport          |
| --------------------------- | ------------------- | ------------------ |
| V1 / V10 (`"1.0"`, `"L01"`) | `V1StatusListener`  | MQTT or local TCP  |
| B01 (`"B01"`)               | `B01StatusListener` | Local TCP (Q7/Q10) |

When a real-time message arrives, `device.specs.hasRealTimeConnection = true` is set. The cloud polling interval acts as a fallback for stale data, not the primary update path.

---

## PollingService

Source: `src/services/pollingService.ts`

`PollingService` handles supplemental local polling that runs in parallel with real-time push.

- **`activateDeviceNotifyOverLocal(device)`**: starts a `setInterval` with a period of `refreshInterval × LOCAL_REFRESH_INTERVAL_MULTIPLIER`. On each tick it sends a `get_prop ['get_status']` request to the device via the local TCP client.
- **`requestStatusOnce(duid)`**: sends a single one-shot status request outside of the polling interval. Used after command execution to get a quick state update.

---

## Burst Polling

Source: `src/platform/burstPollingManager.ts`

Burst polling activates when a device enters an active cleaning or mapping state. It provides faster status refresh during operation without increasing the background poll rate permanently.

| Setting            | Value                                                                          |
| ------------------ | ------------------------------------------------------------------------------ |
| Trigger condition  | `handleDeviceStatusUpdate` returns `true` (device entered Cleaning or Mapping) |
| Interval           | `BURST_POLLING_INTERVAL_MS = 10_000 ms` (10 seconds)                           |
| Per-tick action    | `roborockService.requestDeviceStatusOnce(duid)`                                |
| Stop condition     | `operationalState` becomes Docked or Charging                                  |
| Double-start guard | Checks `this.timers.has(duid)` before starting a new timer                     |

Burst polling ensures that when a robot is actively moving and cleaning, the Matter controller sees state changes (map updates, room completions, errors) within 10 seconds rather than waiting for the full refresh interval.

See [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) for the handler that triggers burst polling.

---

## Watchdog

Source: `src/platformRunner.ts:26-44`

The watchdog monitors all robots for stale connections.

| Setting         | Value                                                                     |
| --------------- | ------------------------------------------------------------------------- |
| Check interval  | `WATCHDOG_CHECK_INTERVAL_MS = 60_000 ms` (1 minute)                       |
| Stale threshold | `WATCHDOG_THRESHOLD_MS = 5 minutes`                                       |
| Action on stale | Logs an error (`robot.lastUpdateAt < Date.now() - WATCHDOG_THRESHOLD_MS`) |

The watchdog is **logging-only** — it does not trigger a reconnect or re-fetch itself. It is the operator's signal that a device may have gone offline or lost its connection. Started via `platformRunner.startWatchdog()` in `onConfigure`, stopped via `platformRunner.stopWatchdog()` in `onShutdown`.

---

## Cloud Polling Skip Condition

Source: `src/platformRunner.ts:55-69`

`requestHomeData()` avoids unnecessary cloud fetches when all robots are receiving real-time updates. The skip condition checks every robot:

```
skip cloud fetch if ALL robots satisfy:
  device.specs.hasRealTimeConnection === true
  AND robot.lastUpdateAt > Date.now() - WATCHDOG_THRESHOLD_MS
```

If **any** robot fails either condition (no real-time connection, or last update is older than 5 minutes), the plugin fetches `getHomeDataForUpdating(rrHomeId)` from the Roborock cloud and dispatches the resulting `HomeData` payload to all registered status handlers.

This conditional fetch prevents redundant cloud API calls when everything is healthy, while still ensuring stale state gets refreshed.

---

## Summary: Update Path Priority

```
1. Real-time push (MQTT / local TCP)       — immediate, always preferred
2. Local polling (setInterval)             — supplemental, runs in parallel
3. Burst polling (10s during cleaning)     — high-frequency during active operation
4. Cloud polling (requestHomeData)         — fallback when real-time stale
```
