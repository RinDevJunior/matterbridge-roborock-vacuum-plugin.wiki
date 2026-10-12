# Feature Flags & Device Capabilities

Device capabilities are encoded as bitmask integers (`featureSet`, `newFeatureSet`) returned by the Roborock cloud API. The plugin decodes these into a `DeviceFeatures` object (120+ boolean flags) which gates optional clean modes and other functionality.

---

## Feature Set Decoder

Source: `src/share/featureSetDecoder.ts`

Function signature: `decodeFeatureSet(featureSet?: string, newFeatureSet?: string): DeviceFeatures`

- Input: `featureSet` (64-bit integer encoded as string; lower 32 bits = Group A, upper 32 bits = Group B) + `newFeatureSet` (hex string; Groups C–D)
- Output: `DeviceFeatures` interface (120+ boolean flags)
- On invalid input: returns an all-`false` object (wraps `BigInt()` parse in `try/catch`)

---

## Flag Groups A–G

Source: `src/share/featureSetDecoder.ts`

| Group | Source field                                      | Flag count | Domain                                                                         |
| ----- | ------------------------------------------------- | ---------- | ------------------------------------------------------------------------------ |
| A     | Lower 32 bits of `featureSet`                     | 25         | Map edit, video, smart scenes, mop paths, carpet, dust collection              |
| B     | Upper 32 bits of `featureSet`                     | 17         | Smart floor, furniture, room tags, backup maps                                 |
| C     | Last 8 hex chars of `newFeatureSet`               | 27         | Volume control, clean estimate, stuck zones, incremental map                   |
| D     | Nibble-index extraction from `newFeatureSet`      | 60+        | 2-key video, dirty replenish, smart clean mode, clean-then-mop, Matter support |
| E     | `robot_features` (requires `APP_GET_INIT_STATUS`) | 7          | Always `false` in this decoder                                                 |
| F     | `model_whitelist/blacklist`                       | 10         | Always `false` in this decoder                                                 |
| G     | `product_features`                                | 8          | Always `false` in this decoder                                                 |

> Groups E, F, and G require data sources not available to `decodeFeatureSet` (device RPC call and model-specific data). They always decode to `false`. See the `featureSet / newFeatureSet` section of `.claude/memory.md` for the Python reference.

---

## Key Flags for Clean Mode Gating

Source: `src/share/featureSetDecoder.ts` (Group D), `src/behaviors/roborock.vacuum/core/deviceCapabilityRegistry.ts`

| Flag                                | Bit index | Effect                                                   |
| ----------------------------------- | --------- | -------------------------------------------------------- |
| `is_smart_clean_mode_set_supported` | 55        | Enables SmartPlan (mode 4) via `hasSmartPlan()`          |
| `is_clean_then_mop_mode_supported`  | 93        | Enables VacFollowedByMop (mode 11) via `getExtraModes()` |

See [Clean Mode Domain](Clean-Mode-Domain) for the full list of mode IDs and `CleanModeConfig` shape.

---

## Device Capability Registry

Source: `src/behaviors/roborock.vacuum/core/deviceCapabilityRegistry.ts`

The registry is **feature-flag-driven** — no static model-string lookup is used for clean mode selection.

| Function                 | Signature                                                 | Behaviour                                                                                                                 |
| ------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `getExtraModes`          | `(model, featureSet?, newFeatureSet?): CleanModeConfig[]` | Returns `[vacFollowedByMopModeConfig]` if `is_clean_then_mop_mode_supported`; returns `[]` if no feature context provided |
| `hasSmartPlan`           | `(model, featureSet?, newFeatureSet?): boolean`           | Returns `features.is_smart_clean_mode_set_supported`; `model` parameter is unused                                         |
| `getAllModesForDevice`   | `(model, featureSet?, newFeatureSet?): CleanModeConfig[]` | Returns `[...extraModes, ...baseCleanModeConfigs]`                                                                        |
| `getAllKnownModeConfigs` | `(): CleanModeConfig[]`                                   | Full deduplicated mode list; used for label lookups when model is unavailable                                             |

---

## Feature Gating at Initialization

- Feature flags are read once per device during `RoborockVacuumCleaner` construction.
- `getAllModesForDevice(model, featureSet, newFeatureSet)` builds the `RvcCleanMode` cluster mode list.
- No dynamic re-querying during operation — the mode list is fixed for the device's lifetime in the session.
- If the device has no `featureSet` / `newFeatureSet` → only base modes are offered (extra modes require feature context).

---

## Advanced Feature Toggles (V1 only)

Source: `src/platform/platformConfigManager.ts`, `src/types/roborockVacuumCleaner.ts`

These toggles are read from `advancedFeature.settings` (see [Configuration Domain](Configuration-Domain)); both default to `false` and are ignored unless `enableAdvancedFeature = true`. Both are gated to V1-protocol devices only.

| Flag                         | Getter                                        | Effect                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ---------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableFilterMonitoring`     | `configManager.isFilterMonitoringEnabled`     | Adds `HepaFilterMonitoring` cluster. `supportsFilterMonitoring = isV1Device(...) && flag`. Condition % comes from `src/model/ConsumableStatus.ts` (`FILTER_RATED_LIFE_SEC` = 540000 s = 150 h; `% = round((540000 - filter_work_time) / 540000 * 100)`, clamped 0-100). Change indication: Warning at <= 15%, Critical at <= 5%. Reset command resets the Matter attribute and sends `reset_consumable` with `['filter_work_time']`. Handled by `consumableStateHandler`. |
| `enablePersistCleaningState` | `configManager.isPersistCleaningStateEnabled` | Enables saving/restoring the running clean. Protocol gate is `isCleaningRunPersistenceSupported` in `src/share/cleaningRunSnapshot.ts` (V1 only). See [Startup & Initialization](Startup-Initialization).                                                                                                                                                                                                                                                                 |

Open items: Q10 is excluded from filter monitoring because its `filter_work_time` unit semantics are unverified. Q7 has no filter data source.

---

## Cross-Links

- [Clean Mode Domain](Clean-Mode-Domain) — mode IDs, `CleanModeConfig` shape, mode resolution
- [Code Structure](Code-Structure) — behavior system overview
