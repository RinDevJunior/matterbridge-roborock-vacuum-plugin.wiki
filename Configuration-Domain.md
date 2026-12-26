# Configuration Domain

This page documents all configuration sections accepted by the plugin, the `PlatformConfigManager` that manages them at runtime, and the JSON schema file used by the Matterbridge UI.

---

## Top-Level Config Sections

Source: `src/model/RoborockPluginPlatformConfig.ts`

### `authentication`

Controls how the plugin authenticates with the Roborock cloud.

| Field                  | Type                               | Description                                                                      |
| ---------------------- | ---------------------------------- | -------------------------------------------------------------------------------- |
| `username`             | `string`                           | Roborock account email address (required)                                        |
| `region`               | `"US" \| "EU" \| "CN" \| "RU"`     | Account region — determines the base API URL                                     |
| `forceAuthentication`  | —                                  | Removed. Read once at startup for migration (see below); not shown in the UI     |
| `reLogin`              | `boolean`                          | RE-LOGIN button: deletes the saved login; restart Matterbridge to log in again   |
| `sendVerificationCode` | `boolean`                          | SEND CODE button: emails a 6-digit login code (one request per 15 minutes)       |
| `verifyCode`           | `boolean`                          | VERIFY button: logs in with the typed code and saves settings                    |
| `authenticationMethod` | `"VerificationCode" \| "Password"` | Which credential flow to use                                                     |
| `verificationCode`     | `string`                           | Legacy. Removed from the UI; a saved value is still read. Use SEND CODE / VERIFY |
| `password`             | `string`                           | Account password (used when `authenticationMethod = Password`)                   |

### `pluginConfiguration`

General plugin behavior settings.

| Field                   | Type       | Default | Description                                                                          |
| ----------------------- | ---------- | ------- | ------------------------------------------------------------------------------------ |
| `whiteList`             | `string[]` | `[]`    | DUIDs of the vacuums to allow, picked with the + button in the UI; empty = allow all |
| `enableServerMode`      | `boolean`  | `false` | If true, registers all filtered devices; if false, only the first vacuum             |
| `enableMultipleMap`     | `boolean`  | —       | Enables multi-map support                                                            |
| `sanitizeSensitiveLogs` | `boolean`  | —       | Redacts auth tokens and keys from log output                                         |
| `refreshInterval`       | `number`   | `60`    | Cloud polling interval in seconds (minimum 30; lower values are raised to 30)        |
| `debug`                 | `boolean`  | `false` | Enables verbose debug logging                                                        |
| `unregisterOnShutdown`  | `boolean`  | `false` | If true, removes all Matter endpoints from Matterbridge on shutdown                  |
| `clearStorage`          | `boolean`  | `false` | CLEAR STORAGE button: deletes plugin storage and devices; restart afterwards         |

### `advancedFeature.settings`

All fields in this section require `enableAdvancedFeature = true`.

| Field                               | Default | Description                                                                                                                                                                                                                                                                  |
| ----------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clearStorageOnStartup`             | —       | Removed. Read once at startup for migration to CLEAR STORAGE (see below)                                                                                                                                                                                                     |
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

| Field           | Default | Description                                                                                                |
| --------------- | ------- | ---------------------------------------------------------------------------------------------------------- |
| `smtpHost`      | —       | SMTP server hostname                                                                                       |
| `smtpPort`      | `587`   | SMTP port number                                                                                           |
| `smtpSecure`    | `false` | `true` = TLS on connect (port 465 only); `false` = STARTTLS upgrade (port 587). A mismatch shows a warning |
| `smtpUser`      | —       | SMTP authentication username                                                                               |
| `smtpPassword`  | —       | SMTP authentication password                                                                               |
| `recipient`     | —       | Destination email address for notifications                                                                |
| `sendTestEmail` | —       | SEND TEST EMAIL button: sends one test with the values on the form (no save needed)                        |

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

- Uses JSON Schema `if/then` conditions to show the `password` field or the SEND CODE / VERIFY buttons depending on the selected `authenticationMethod`.
- Advanced feature settings are nested under a conditional that only appears when `enableAdvancedFeature = true`.
- Field descriptions and titles match the UI labels seen in the Matterbridge configuration panel.

---

## Config Migrations

Source: `src/platform/configMigration.ts`

`configVersion` is a hidden, read-only integer that records the last migration applied (missing means 0). `initializePlugin()` (`src/module.ts`) calls `runConfigMigrations()` before the platform is created. It runs only the steps newer than the saved version, then sets `configVersion` to the latest. A higher saved version is left as is.

Rules for a new step:

- Append it to `CONFIG_MIGRATIONS`. Never reorder or remove a released step.
- Make it safe to run again: a stale settings page can drop `configVersion`.
- Give a new property no `default` in the schema, or saving the settings page could fill it before the step runs.
- To move a setting, use `moveSettings([['old.path', 'new.path']])`. It copies the value only if the new path is empty, and keeps the old value unless the move is marked `'secret'`. No settings are moved yet.

### Step 1: Legacy Switches

`forceAuthentication` and `advancedFeature.settings.clearStorageOnStartup` are retired. `migrateLegacySwitches()` (`src/platform/legacySwitchMigration.ts`) removes both keys and reports what to do once. `onStart()` saves the changed config and acts on the result:

- `forceAuthentication: true` → clears the saved login (same as RE-LOGIN).
- `clearStorageOnStartup: true` with advanced features on → `onStart()` returns early, then `onConfigure()` clears plugin storage and unregisters devices (same as CLEAR STORAGE). Restart Matterbridge afterwards.
- `clearStorageOnStartup: true` with advanced features off → only logs that the setting was ignored.

Use the RE-LOGIN and CLEAR STORAGE buttons (`src/platform/maintenanceActionHandler.ts`) from then on. Both show a toast and request a restart.
