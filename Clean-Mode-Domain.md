# Clean Mode Domain

This page documents all clean modes supported by the plugin, their numeric IDs, the `CleanModeConfig` data shape, the device capability registry, and how clean modes are resolved from incoming device status messages.

---

## Mode Numeric IDs

Source: `src/behaviors/roborock.vacuum/core/cleanModeConfig/types.ts:64-84`

Each clean mode is identified by a numeric ID used in the Matter `RvcCleanMode` cluster. The plugin exposes these as `ModeOption` entries in the cluster.

| Label                           | Mode ID |
| ------------------------------- | ------- |
| Smart Plan                      | 4       |
| Vacuum & Mop: Default           | 5       |
| Vacuum & Mop: Quick             | 6       |
| Vacuum & Mop: Max               | 7       |
| Vacuum & Mop: Min               | 8       |
| Vacuum & Mop: Quiet             | 9       |
| Vacuum & Mop: Energy Saving     | 10      |
| Vacuum & Mop: Vac Follow by Mop | 11      |
| Vacuum & Mop: Deep              | 12      |
| Mop: Default                    | 31      |
| Mop: Max                        | 32      |
| Mop: Min                        | 33      |
| Mop: Quick                      | 34      |
| Mop: Deep                       | 35      |
| Vacuum: Default                 | 66      |
| Vacuum: Max                     | 67      |
| Vacuum: Quiet                   | 68      |
| Vacuum: Quick                   | 69      |
| Go Vacation                     | 99      |

---

## CleanModeConfig Shape

Source: `src/behaviors/roborock.vacuum/core/cleanModeConfig/types.ts:3-8`

```typescript
interface CleanModeConfig {
  mode: number;
  label: string;
  setting: CleanModeSetting;
  modeTags: { value: number }[];
}
```

- `mode` — the numeric ID used as the Matter `RvcCleanMode` mode number.
- `label` — human-readable name shown in Matter controllers.
- `setting` — the Roborock device parameters this mode maps to (see below).
- `modeTags` — `RvcCleanMode.ModeTag` values that classify the mode for Matter controllers (e.g. `Vacuum`, `Mop`, `DeepClean`).

### CleanModeSetting Fields

| Field          | Type                      | Description                                                  |
| -------------- | ------------------------- | ------------------------------------------------------------ |
| `suctionPower` | `VacuumSuctionPower` enum | Fan speed (Off, Quiet, Default, Boost, Max, Max+)            |
| `waterFlow`    | `MopWaterFlow` enum       | Water output level                                           |
| `distance_off` | `number`                  | Mop-lift distance in mm (0 = disabled)                       |
| `mopRoute`     | `MopRoute` enum           | Mop movement pattern (Standard, Deep, Deep+)                 |
| `sequenceType` | `CleanSequenceType`       | `Persist` (0) = persistent mode; `OneTime` (1) = single-pass |

---

## Special Mode Configs

Source: `src/behaviors/roborock.vacuum/core/cleanModeConfig/special.ts`

Two modes are **not** part of `baseCleanModeConfigs` and are only added when the device's feature flags indicate support:

| Config                       | Mode ID | Condition                                                                     |
| ---------------------------- | ------- | ----------------------------------------------------------------------------- |
| `smartPlanModeConfig`        | 4       | `is_smart_clean_mode_set_supported` feature flag present (see `hasSmartPlan`) |
| `vacFollowedByMopModeConfig` | 11      | `is_clean_then_mop_mode_supported` feature flag present                       |

---

## Device Capability Registry

Source: `src/behaviors/roborock.vacuum/core/deviceCapabilityRegistry.ts`

The capability registry determines which modes a specific device model supports at runtime.

- **`getExtraModes(_model, featureSet?, newFeatureSet?)`** — returns extra modes based purely on decoded feature flags. Returns `[vacFollowedByMopModeConfig]` if `is_clean_then_mop_mode_supported` is set; returns `[]` if neither `featureSet` nor `newFeatureSet` is provided.
- **`hasSmartPlan(_model, featureSet?, newFeatureSet?)`** — returns `true` if `is_smart_clean_mode_set_supported` is set in the decoded feature flags. The model parameter is unused.
- **`getAllModesForDevice(model, featureSet?, newFeatureSet?)`** — returns the full mode list: `[...extraModes, ...baseCleanModeConfigs]`.

---

## getSupportedCleanModes

Source: `src/initialData/getSupportedCleanModes.ts`

This function is called once per device during `RoborockVacuumCleaner` construction to populate the `RvcCleanMode` cluster's initial supported modes.

1. Calls `getAllModesForDevice(model, featureSet, newFeatureSet)` → gets `CleanModeConfig[]`.
2. Calls `getModeOptions(configs)` → converts each config to `RvcCleanMode.ModeOption { mode, label, modeTags }`.
3. If `configManager.forceRunAtDefault = true` → only uses `baseCleanModeConfigs` (device-specific extra modes are excluded).
4. If `useVacationModeToSendVacuumToDock = true` → appends the GoVacation mode (99) to the list.

---

## Clean Mode Resolution (Status → Matter)

Source: `src/runtimes/handlers/cleanModeHandler.ts`

When the device reports its current status, the plugin must map the raw device settings back to a numeric mode ID for the Matter cluster. This is the reverse of command dispatch.

1. Receives the raw `{ suctionPower, waterFlow, distance_off, mopRoute, seq_type }` fields from the device status push.
2. Calls `getCleanModeResolver(deviceData.model, forceRunAtDefault)` — returns a resolver function that matches the incoming `CleanModeSetting` fields against all known `CleanModeConfig` entries.
3. The resolver walks the mode list and returns the `mode` number of the first config whose `setting` matches all provided fields.
4. Writes `RvcCleanMode.currentMode = resolvedModeNumber` on the Matter endpoint, keeping the controller UI in sync with the device's actual state.

---

## RvcCleanMode DirectModeChange Feature

Source: `src/types/roborockVacuumCleaner.ts` — `createDefaultRvcCleanModeClusterServer()`

The `RvcCleanMode.Feature.DirectModeChange` capability is declared on all devices. This signals to Matter controllers (e.g., Apple Home) that the device supports mid-clean mode changes — suction power and water flow can be adjusted without requiring the vacuum to stop or return to idle.

**Declaration only** — handler logic for actual mode changes was already supported; this feature flag is a pure capability advertisement. The device advertises this capability unconditionally at cluster initialization.
