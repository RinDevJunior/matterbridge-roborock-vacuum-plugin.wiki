# Error Handling & Reporting

This page documents how hardware errors from the vacuum and dock station are translated into Matter `RvcOperationalState` error states, how the error state handler works, and how email notifications are sent on disconnection events.

---

## VacuumErrorCode → ErrorState Mapping

Source: `src/model/VacuumStatus.ts` (`VACUUM_ERROR_TO_MATTER`)

When the vacuum reports a non-zero error code, the plugin maps it to a standardized Matter `RvcOperationalState.ErrorState`. This allows Matter controllers (e.g. Apple Home) to display actionable error messages. Unmapped non-zero codes fall back to `UnableToCompleteOperation` (never `NoError`).

| VacuumErrorCode(s)                                                                                                                                             | Matter ErrorState           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `None`                                                                                                                                                         | `NoError`                   |
| `LidarBlocked`, `CompassError`, `CliffSensorError`, `OpticalFlowSensorDirt`, `WallSensorDirty`, `CameraError`, `WallSensorError`                               | `NavigationSensorObscured`  |
| `BumperStuck`, `RobotTrapped`, `RobotTilted`, `VerticalBumperPressed`, `VibrariseJammed`, `RobotOnCarpet`                                                      | `Stuck`                     |
| `WheelsSuspended`, `WheelsJammed`                                                                                                                              | `WheelsJammed`              |
| `MainBrushJammed`, `SideBrushJammed`, `SideBrushError`, `ClearBrushPositioningError`, `MoppingRollerJammed`, `MoppingRollerJammed2`, `MoppingRollerNotLowered` | `BrushJammed`               |
| `NoDustbin`                                                                                                                                                    | `DustBinMissing`            |
| `StrainerError`, `CleanAutoEmptyDock`, `AutoEmptyDockFanError`, `FilterBlocked`                                                                                | `DustBinFull`               |
| `LowBattery`                                                                                                                                                   | `LowBattery`                |
| `ChargingError`                                                                                                                                                | `UnableToStartOrResume`     |
| `DockNotConnectedToPower`, `ReturnToDockFail`, `DockLocatorError`                                                                                              | `FailedToFindChargingDock`  |
| `NogoZoneDetected`, `InvisibleWallDetected`, `CannotCrossCarpet`                                                                                               | `CannotReachTargetArea`     |
| `InternalError`, `TemperatureProtection`, `CleanCarouselException`, `FanError`, `BatteryError`, `AutoEmptyDockVoltage`, `AudioError`, `CheckCleanCarouse`      | `UnableToCompleteOperation` |
| `SinkStrainerHoare`, `ClearWaterBoxHoare`, `ClearBrushInstalledProperly`, `UpWaterException`                                                                   | `WaterTankMissing`          |
| `FilterScreenException`                                                                                                                                        | `WaterTankLidOpen`          |
| `WaterCarriageDrop`                                                                                                                                            | `MopCleaningPadMissing`     |
| `ClearWaterTankEmpty`                                                                                                                                          | `WaterTankEmpty`            |
| `DirtyWaterBoxHoare`                                                                                                                                           | `DirtyWaterTankMissing`     |
| `DrainWaterException`, `CleanCarouselWaterFull`                                                                                                                | `DirtyWaterTankFull`        |
| _(any other non-zero)_                                                                                                                                         | `UnableToCompleteOperation` |

---

## DockStationStatus Bit-Fields

Source: `src/model/DockStationStatus.ts`

For devices with an auto-empty dock, the dock reports status as a bitmask integer. Each 2-bit field encodes a status:

| Bits  | Field                  | Values                   |
| ----- | ---------------------- | ------------------------ |
| 0–1   | `isUpdownWaterReady`   | 0=Unknown, 1=Error, 2=OK |
| 2–3   | `clearWaterBoxStatus`  | 0=Unknown, 1=Error, 2=OK |
| 4–5   | `dirtyWaterBoxStatus`  | 0=Unknown, 1=Error, 2=OK |
| 6–7   | `dustBagStatus`        | 0=Unknown, 1=Error, 2=OK |
| 8–9   | `waterBoxFilterStatus` | 0=Unknown, 1=Error, 2=OK |
| 10–11 | `cleanFluidStatus`     | 0=Unknown, 1=Error, 2=OK |

`hasError()` returns true when **any** of the six fields above is in the Error state (value `1`), including `isUpdownWaterReady`.

`getMatterOperationalError()` reads these fields in priority order and returns the first matching `ErrorState`:

| Priority    | Field                        | ErrorState                  |
| ----------- | ---------------------------- | --------------------------- |
| 1 (highest) | `clearWaterBoxStatus` error  | `WaterTankEmpty`            |
| 2           | `dirtyWaterBoxStatus` error  | `DirtyWaterTankFull`        |
| 3           | `dustBagStatus` error        | `DustBinMissing`            |
| 4           | `cleanFluidStatus` error     | `WaterTankMissing`          |
| 5           | `waterBoxFilterStatus` error | `WaterTankMissing`          |
| 6 (lowest)  | `isUpdownWaterReady` error   | `UnableToCompleteOperation` |

---

## DockErrorCode → ErrorState Mapping

| DockErrorCode                                     | ErrorState                  |
| ------------------------------------------------- | --------------------------- |
| `None`                                            | `NoError`                   |
| `NoDustbinOrFilter`                               | `DustBinMissing`            |
| `AutoEmptyDockFanError`                           | `DustBinFull`               |
| `AutoEmptyDockVoltageError`                       | `UnableToCompleteOperation` |
| `DuctBlockage`                                    | `DustBinFull`               |
| `WaterEmpty`                                      | `WaterTankEmpty`            |
| `WasteWaterTankFull`, `CleaningTankFullOrBlocked` | `DirtyWaterTankFull`        |
| `MaintenanceBrushJammed`                          | `BrushJammed`               |
| `DirtyTankLatchOpen`                              | `DirtyWaterTankMissing`     |
| `NoDustbin`                                       | `DustBinMissing`            |
| _(any other)_                                     | `UnableToCompleteOperation` |

---

## errorStateHandler Flow

Source: `src/runtimes/handlers/errorStateHandler.ts`

This handler runs on every device status update and produces the current `RvcOperationalState.ErrorState`:

1. Check `configManager.includeVacuumErrorStatus`. If disabled → skip vacuum error processing entirely.
2. If `vacuumErrorCode !== None` → write `operationalState = Error` with the mapped `errorStateId` to the Matter cluster and return.
3. If the vacuum is `Running` with no error code → clear `operationalError` to `NoError` and return.
4. Check `configManager.includeDockStationStatus`. If disabled → skip dock status.
5. If `dockStationStatus` is present → call `parseDockStationStatus(dss)`: either write an `Error` state or clear to `NoError`.
6. If `dockErrorCode !== None` → call `parseDockErrorCode(code)` → write accordingly.
7. If none of the above → clear `operationalError` to `NoError`.

All error writes go to the `RvcOperationalState` cluster on the Matter endpoint and are immediately visible to any connected Matter controller.

---

## Error Surfacing

Errors are surfaced at two levels:

- **Matter cluster**: `RvcOperationalState` attributes (`operationalState`, `operationalError`) are written on the Matterbridge endpoint. Apple Home and other controllers can read these and show contextual error messages to the user.
- **Plugin logs**: errors are logged at `warn` level so they appear in the Matterbridge log output.

---

## EmailNotificationService

Source: `src/services/emailNotificationService.ts`

The plugin optionally sends email alerts for **connection lifecycle events** when email notifications are enabled in config.

> **Note**: Connection emails are sent via `DisconnectNotificationListener` (connect, disconnect, error, offline, close). Vacuum hardware errors (`handleErrorOccurred`) do **not** trigger email. See [Email Notifications](Email-Notifications).

- **Transport**: [nodemailer](https://nodemailer.com/) with SMTP.
- **Triggers**: `DisconnectNotificationListener` on MQTT and local TCP clients (see [Email Notifications](Email-Notifications) for the full event table).
- **Startup test**: if email notifications are enabled, a test email is sent during `onConfigure` to verify SMTP connectivity.

| Config Key     | Default | Description                            |
| -------------- | ------- | -------------------------------------- |
| `smtpHost`     | —       | SMTP server hostname                   |
| `smtpPort`     | `587`   | SMTP port                              |
| `smtpSecure`   | `false` | Use TLS (`true`) or STARTTLS (`false`) |
| `smtpUser`     | —       | SMTP authentication username           |
| `smtpPassword` | —       | SMTP authentication password           |
| `recipient`    | —       | Email address to receive notifications |
