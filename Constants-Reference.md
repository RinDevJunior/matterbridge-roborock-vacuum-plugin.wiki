# Constants Reference

Centralized constants live in `src/constants/`. Import from the barrel:

```typescript
import { ROUTINE_MAP_ID, MESSAGE_TIMEOUT_MS, BATTERY_THRESHOLD_OK } from '../constants/index.js';
```

---

## IDs & Area Ranges

Source: `src/constants/ids.ts`

| Constant                      | Value  | Usage                                             |
| ----------------------------- | ------ | ------------------------------------------------- |
| `SCENE_AREA_ID_MIN`           | `5000` | Minimum Matter area ID for routines/scenes        |
| `SCENE_AREA_ID_MAX`           | `9000` | Maximum routine area ID                           |
| `INVALID_SEGMENT_ID`          | `-1`   | Sentinel for unknown map segment                  |
| `MULTIPLE_MAP_AREA_ID_OFFSET` | `100`  | Per-map area ID offset in multi-map indexing      |
| `DEFAULT_AREA_ID_UNKNOWN`     | `1`    | Fallback when area cannot be resolved             |
| `DEFAULT_AREA_ID_ERROR`       | `2`    | Error-case area placeholder                       |
| `RANDOM_ROOM_MIN`             | `1000` | Lower bound for generated fallback room names     |
| `RANDOM_ROOM_MAX`             | `9999` | Upper bound for generated fallback room names     |
| `AREA_ID_WHOLE_HOUSE`         | `0`    | Whole-home clean (no specific room)               |
| `ROUTINE_MAP_ID`              | `999`  | Pseudo-map for routines in `ServiceArea.Map` list |

`ROUTINE_MAP_ID` is appended alongside physical maps so Apple Home can show a "Routine" floor. See [Scene & Routine Domain](Scene-Routine-Domain).

---

## Timeouts & Intervals

Source: `src/constants/timeouts.ts`

| Constant                                | Value              | Usage                                            |
| --------------------------------------- | ------------------ | ------------------------------------------------ |
| `MANUAL_RECONNECT_DELAY_MS`             | 30_000             | Manual reconnect if MQTT auto-reconnect stalls   |
| `MESSAGE_TIMEOUT_MS`                    | 10_000             | Sync RPC / query timeout                         |
| `RECONNECT_DELAY_MS`                    | 10_000             | Delay before reconnect attempt                   |
| `MQTT_FORCE_RECONNECT_INTERVAL_MS`      | 3_600_000 (1 h)    | Forced MQTT reconnect to avoid stale connections |
| `AUTH_ERROR_BACKOFF_MS`                 | 3_600_000 (1 h)    | Backoff after repeated MQTT auth errors          |
| `VERIFICATION_CODE_RATE_LIMIT_MS`       | 900_000 (15 min)   | Min gap between 2FA code requests                |
| `DEFAULT_REFRESH_INTERVAL_SECONDS`      | 60                 | Default home-data poll interval                  |
| `REFRESH_INTERVAL_BUFFER_MS`            | 100                | Jitter buffer on refresh timer                   |
| `MAX_RETRY_COUNT`                       | 10                 | Max generic retries                              |
| `HELLO_RESPONSE_TIMEOUT_MS`             | 10_000             | Local hello handshake timeout                    |
| `CONNECTION_RETRY_DELAY_MS`             | 1_000              | Delay between connect attempts                   |
| `MAX_CONNECTION_ATTEMPTS`               | 30                 | Connect attempts before failure                  |
| `MQTT_REFRESH_INTERVAL_MULTIPLIER`      | 500                | `×` base interval for MQTT polling               |
| `LOCAL_REFRESH_INTERVAL_MULTIPLIER`     | 1_000              | `×` base interval for local polling              |
| `FAILURE_THRESHOLD`                     | 5                  | Consecutive failures before backoff              |
| `BACKOFF_DELAY_MS`                      | 1_800_000 (30 min) | Backoff after failure threshold                  |
| `BURST_POLLING_INTERVAL_MS`             | 10_000             | Burst poll interval after commands               |
| `WATCHDOG_THRESHOLD_MS`                 | 300_000 (5 min)    | No-update watchdog error threshold               |
| `WATCHDOG_CHECK_INTERVAL_MS`            | 60_000 (1 min)     | Watchdog timer tick                              |
| `CONSUMABLE_STATUS_REFRESH_INTERVAL_MS` | 21_600_000 (6 h)   | Consumable (filter life) status refresh interval |

`DEFAULT_SERVICE_CONFIG` in `src/types/config.ts` duplicates some connection defaults (`connectionRetryDelayMs: 500`, `maxConnectionAttempts: 20`) for service-layer injection.

---

## Battery

Source: `src/constants/battery.ts`

| Constant                    | Value | Usage                                  |
| --------------------------- | ----- | -------------------------------------- |
| `BATTERY_THRESHOLD_OK`      | 70    | Healthy battery (≥70%)                 |
| `BATTERY_THRESHOLD_WARNING` | 40    | Low warning band (40–69%)              |
| `BATTERY_FULL`              | 100   | Full charge                            |
| `BATTERY_LEVEL_EMPTY`       | 0     | Empty                                  |
| `BATTERY_MATTER_MULTIPLIER` | 2     | Matter PowerSource expects 0–200 scale |

See [Supporting Domains](Supporting-Domains) for battery helper usage.

---

## Distance (clean mode)

Source: `src/constants/distance.ts`

| Constant              | Value | Usage                                  |
| --------------------- | ----- | -------------------------------------- |
| `DISTANCE_OFF_BASE`   | 0     | Distance offset when off-base disabled |
| `DISTANCE_MULTIPLIER` | 150   | Converts `distance_off` param to cm    |
| `DISTANCE_DEFAULT`    | 300   | Default distance offset                |

Used by clean-mode settings and Matter mode tags. See [Clean Mode Domain](Clean-Mode-Domain).

---

## Device Lifecycle

Source: `src/constants/device.ts`

| Constant                      | Value | Usage                                              |
| ----------------------------- | ----- | -------------------------------------------------- |
| `UNREGISTER_DEVICES_DELAY_MS` | 500   | Stagger before Matterbridge unregister on shutdown |

---

## Consumables (Filter Life)

Source: `src/model/ConsumableStatus.ts` (not exported from `constants/index.ts`)

| Constant                | Value            | Usage                                                                                                        |
| ----------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------ |
| `FILTER_RATED_LIFE_SEC` | `540000` (150 h) | Rated HEPA filter life; denominator for condition % (see [Feature Flags](Feature-Flags-Device-Capabilities)) |

---

## Cleaning Run Persistence

Source: `src/share/cleaningRunSnapshot.ts`

| Constant                           | Value            | Usage                                                        |
| ---------------------------------- | ---------------- | ------------------------------------------------------------ |
| `CLEANING_RUN_SNAPSHOT_VERSION`    | `1`              | Snapshot schema version; mismatches are rejected on restore  |
| `CLEANING_RUN_SNAPSHOT_MAX_AGE_MS` | `3 h`            | Saved run is discarded when older than this from last change |
| `CLEANING_RUN_KEY_PREFIX`          | `'cleaningRun:'` | node-persist key prefix (`cleaningRun:<duid>`)               |

---

## Estimated End Time

Source: `src/share/estimatedEndTime.ts`

| Constant            | Value | Usage                                          |
| ------------------- | ----- | ---------------------------------------------- |
| `MIN_CLEAN_PERCENT` | 5     | Minimum `clean_percent` before ETA calculation |

Gated by `enableEstimatedEndTime` config. See [Service Area Update](Service-Area-Update).

---

## Sensitive Log Redaction

Source: `src/constants/sensitiveDataRegexReplacements.ts`

Regex → replacement map used by filter logger to redact emails, IPs, MACs, UUIDs, DUIDs, tokens, passwords, verification codes, and usernames before writing logs.

Not imported from `constants/index.ts` — consumed directly by `src/share/filterLogger.ts`.

---

## Crypto Salt (protocol)

Source: `src/roborockCommunication/helper/cryptoHelper.ts`

| Constant | Value              | Usage                  |
| -------- | ------------------ | ---------------------- |
| `SALT`   | `TXdfu$jyZ#TZHsg4` | V01 AES key derivation |

Documented in [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) and [Protocol Builders & Serializers](Protocol-Builders-Serializers).

---

## Plugin Metadata (package.json)

| Field                  | Current value                                                   | Notes                                                                                                                     |
| ---------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `version`              | `1.2.0-rc10`                                                    | Release candidate; bumped by release-manager                                                                              |
| `engines.matterbridge` | `^3.11.8`                                                       | Required Matterbridge version (minimum 3.11.8; also in the `precondition` script `matterbridge@3.11.8`, not a dependency) |
| `engines.node`         | `>=22.13.0 <23.0.0 \|\| >=24.0.0 <25.0.0 \|\| >=26.0.0 <27.0.0` | Node 22 (22.13 or later), 24 or 26                                                                                        |

---

## Cross-Links

- [Polling & Real-Time Connection](Polling-Real-Time-Connection) — burst polling and watchdog
- [Configuration Domain](Configuration-Domain) — user-facing intervals vs these defaults
- [Protocol Builders & Serializers](Protocol-Builders-Serializers) — wire-level constants
