# Configuration Domain

This page documents all configuration sections accepted by the plugin, the `PlatformConfigManager` that manages them at runtime, and the JSON schema file used by the Matterbridge UI.

---

## Top-Level Config Sections

Source: `src/model/RoborockPluginPlatformConfig.ts`

### `authentication`

Controls how the plugin authenticates with the Roborock cloud.

| Field                  | Type                               | Description                                                             |
| ---------------------- | ---------------------------------- | ----------------------------------------------------------------------- |
| `username`             | `string`                           | Roborock account email address (required)                               |
| `region`               | `"US" \| "EU" \| "CN" \| "RU"`     | Account region — determines the base API URL                            |
| `forceAuthentication`  | `boolean`                          | If true, clears saved auth tokens and re-authenticates on every startup |
| `authenticationMethod` | `"VerificationCode" \| "Password"` | Which credential flow to use                                            |
| `verificationCode`     | `string`                           | 2FA code (used when `authenticationMethod = VerificationCode`)          |
| `password`             | `string`                           | Account password (used when `authenticationMethod = Password`)          |

### `pluginConfiguration`

General plugin behavior settings.

| Field                   | Type       | Default | Description                                                              |
| ----------------------- | ---------- | ------- | ------------------------------------------------------------------------ |
| `whiteList`             | `string[]` | `[]`    | List of device DUIDs to allow; empty = allow all                         |
| `enableServerMode`      | `boolean`  | `false` | If true, registers all filtered devices; if false, only the first vacuum |
| `enableMultipleMap`     | `boolean`  | —       | Enables multi-map support                                                |
| `sanitizeSensitiveLogs` | `boolean`  | —       | Redacts auth tokens and keys from log output                             |
| `refreshInterval`       | `number`   | `60`    | Cloud polling interval in seconds                                        |
| `debug`                 | `boolean`  | `false` | Enables verbose debug logging                                            |
| `unregisterOnShutdown`  | `boolean`  | `false` | If true, removes all Matter endpoints from Matterbridge on shutdown      |

### `advancedFeature.settings`

All fields in this section require `enableAdvancedFeature = true`.

| Field                               | Default | Description                                                                                                                                                                                                                                                                  |
| ----------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clearStorageOnStartup`             | `false` | Wipes all persisted data and re-registers devices from scratch on next start                                                                                                                                                                                                 |
| `showRoutinesAsRoom`                | `false` | Exposes Roborock scenes as `ServiceArea` rooms                                                                                                                                                                                                                               |
| `includeDockStationStatus`          | `false` | Surfaces dock station hardware errors as Matter operational errors                                                                                                                                                                                                           |
| `includeVacuumErrorStatus`          | `false` | Surfaces vacuum hardware errors as Matter operational errors                                                                                                                                                                                                                 |
| `forceRunAtDefault`                 | `false` | Uses only base clean modes; ignores device-specific extra modes                                                                                                                                                                                                              |
| `useVacationModeToSendVacuumToDock` | `false` | Adds the GoVacation mode (99) — sends vacuum to dock when selected                                                                                                                                                                                                           |
| `enableCleanModeMapping`            | `false` | Applies custom `cleanModeSettings` parameter overrides                                                                                                                                                                                                                       |
| `cleanModeSettings`                 | —       | Per-category clean parameter overrides (see below)                                                                                                                                                                                                                           |
| `overrideMatterConfiguration`       | `false` | Applies custom Matter identity (vendor/product info)                                                                                                                                                                                                                         |
| `matterOverrideSettings`            | —       | Custom Matter identity values (see below)                                                                                                                                                                                                                                    |
| `enableEmailNotification`           | `false` | Enables SMTP email alerts on device disconnection                                                                                                                                                                                                                            |
| `emailNotificationSettings`         | —       | SMTP configuration (see below)                                                                                                                                                                                                                                               |
| `enableLiveMapUpdates`              | `false` | Uses live push map updates instead of polling                                                                                                                                                                                                                                |
| `enableEstimatedEndTime`            | `false` | Publishes V1-only ETA via `ServiceArea.estimatedEndTime` and per-area progress (see [Service Area Update](Service-Area-Update))                                                                                                                                              |
| `enablePersistCleaningState`        | `false` | V1 only. Saves the running clean (rooms and per-room progress) and restores it after a restart while the robot is still cleaning; saved data is deleted when turned off and is also wiped by `clearStorageOnStartup`. See [Startup & Initialization](Startup-Initialization) |
| `enableFilterMonitoring`            | `false` | V1 only. Exposes HEPA filter life as the Matter `HepaFilterMonitoring` cluster (condition %, change indication) and adds a reset command. Not exposed on B01 devices (Q7/Q10)                                                                                                |

---

## MatterOverrideSettings

Source: `src/model/RoborockPluginPlatformConfig.ts:63-69`

When `overrideMatterConfiguration = true`, these values replace the default Matterbridge-assigned identity on the Matter fabric:

| Field                | Description                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `matterVendorName`   | Custom vendor name string                                                                |
| `matterVendorId`     | Custom vendor ID (numeric)                                                               |
| `matterProductName`  | Custom product name string                                                               |
| `matterProductId`    | Custom product ID (numeric)                                                              |
| `deviceProductNames` | `DeviceProductNameOverride[]` — per-device product name overrides keyed by serial number |

At registration time, `DeviceConfigurator` calls `ensureDeviceProductNameEntry(serialNumber, defaultProductName)` to auto-append a new entry when a device is first seen. `getProductNameForDevice(serialNumber)` returns the override at runtime when `overrideMatterConfiguration` is enabled.

---

## CleanModeSettings

Source: `src/model/RoborockPluginPlatformConfig.ts:71-93`

When `enableCleanModeMapping = true`, these settings override the Roborock device parameters sent for each mode category:

```
vacuuming:
  fanMode          — suction power override for vacuum-only modes
  mopRouteMode     — mop route override for vacuum-only modes

mopping:
  waterFlowMode    — water flow override for mop-only modes
  mopRouteMode     — mop route override for mop-only modes
  distanceOff      — mop-lift distance override for mop-only modes

vacmop:
  fanMode          — suction power override for vacuum+mop modes
  waterFlowMode    — water flow override for vacuum+mop modes
  mopRouteMode     — mop route override for vacuum+mop modes
  distanceOff      — mop-lift distance override for vacuum+mop modes
```

---

## EmailNotificationSettings

| Field          | Default | Description                                         |
| -------------- | ------- | --------------------------------------------------- |
| `smtpHost`     | —       | SMTP server hostname                                |
| `smtpPort`     | `587`   | SMTP port number                                    |
| `smtpSecure`   | `false` | `true` = TLS on connect; `false` = STARTTLS upgrade |
| `smtpUser`     | —       | SMTP authentication username                        |
| `smtpPassword` | —       | SMTP authentication password                        |
| `recipient`    | —       | Destination email address for notifications         |

---

## PlatformConfigManager

Source: `src/platform/platformConfigManager.ts`

`PlatformConfigManager` is the runtime interface to the plugin configuration.

- **`create(config, log)`** — factory method. Applies defaults: `whiteList ??= []`, `advancedFeature ??= createDefaultAdvancedFeature()`.
- **`validateConfig()`** — checks that `username` is present. Returns an error message if not.
- **`validateAuthentication()`** — checks that credentials are present for the selected `authenticationMethod`.
- All advanced settings are gated behind `isAdvancedFeatureEnabled` — if `enableAdvancedFeature = false`, advanced setting getters return their safe defaults regardless of what is written in the config file.
- **`isDeviceAllowed({ duid })`** — applies whitelist logic.

The config object is cast (not validated at runtime) in `src/module.ts:31`. There is no JSON Schema validation at runtime — the schema file is used only by the Matterbridge UI.

---

## JSON Schema File

`matterbridge-roborock-vacuum-plugin.schema.json` (project root)

This file drives the Matterbridge web UI configuration form. Key features:

- Uses JSON Schema `if/then` conditions to show `verificationCode` or `password` fields depending on the selected `authenticationMethod`.
- Advanced feature settings are nested under a conditional that only appears when `enableAdvancedFeature = true`.
- Field descriptions and titles match the UI labels seen in the Matterbridge configuration panel.

---

## `clearStorageOnStartup` Behavior

When `clearStorageOnStartup` is set to `true`:

1. `onStart()` detects the flag, sets `startupCompleted = false`, and returns early.
2. `onConfigure()` then:
   - Clears all persisted NodePersist storage (session ID, auth tokens, cached data).
   - Unregisters all Matterbridge Matter endpoints (with a delay).
   - Shows a toast: "restart required".
   - Writes `clearStorageOnStartup = false` back to the config via `onConfigChanged`.
   - Returns early — no background tasks are started.
3. The user must restart Matterbridge. On the next start, the plugin performs full fresh discovery from scratch.

This is the recommended recovery path when devices fail to appear correctly or after significant account changes.
