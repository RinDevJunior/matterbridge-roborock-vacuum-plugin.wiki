# Error Handling & Reporting

This page documents how hardware errors from the vacuum and dock station are translated into Matter `RvcOperationalState` error states, how the error state handler works, and how email notifications are sent on disconnection events.

---

## VacuumErrorCode → ErrorState Mapping

Source: `src/model/VacuumStatus.ts`

When the vacuum reports a non-zero error code, the plugin maps it to a standardized Matter `RvcOperationalState.ErrorState`. This allows Matter controllers (e.g. Apple Home) to display actionable error messages.

| VacuumErrorCode(s)                                                                                                                                                                                        | Matter ErrorState           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `LidarBlocked`, `CompassError`, `CliffSensorError`, `OpticalFlowSensorDirt`, `WallSensorDirty`, `CameraError`, `WallSensorError`                                                                          | `NavigationSensorObscured`  |
| `BumperStuck`, `RobotTrapped`, `RobotTilted`, `VerticalBumperPressed`, `VibrariseJammed`, `RobotOnCarpet`                                                                                                 | `Stuck`                     |
| `WheelsSuspended`, `WheelsJammed`                                                                                                                                                                         | `WheelsJammed`              |
| `MainBrushJammed`, `SideBrushJammed`, `SideBrushError`, `ClearBrushPositioningError`, `MoppingRollerJammed`, `MoppingRollerJammed2`                                                                       | `BrushJammed`               |
| `NoDustbin`, `StrainerError`, `CleanAutoEmptyDock`                                                                                                                                                        | `DustBinMissing`            |
| `FilterBlocked`                                                                                                                                                                                           | `DustBinFull`               |
| `LowBattery`                                                                                                                                                                                              | `LowBattery`                |
| `ChargingError`                                                                                                                                                                                           | `UnableToStartOrResume`     |
| `DockNotConnectedToPower`, `ReturnToDockFail`, `DockLocatorError`                                                                                                                                         | `FailedToFindChargingDock`  |
| `NogoZoneDetected`, `InvisibleWallDetected`, `CannotCrossCarpet`                                                                                                                                          | `CannotReachTargetArea`     |
| `InternalError`, `TemperatureProtection`, `CleanCarouselException`, `FanError`, `BatteryError`, `AutoEmptyDockVoltage`, `AudioError`, `MoppingRollerNotLowered`, `SinkStrainerHoare`, `CheckCleanCarouse` | `UnableToCompleteOperation` |
| `ClearWaterBoxHoare`, `ClearBrushInstalledProperly`, `FilterScreenException`, `UpWaterException`, `WaterCarriageDrop`                                                                                     | `WaterTankMissing`          |
| `ClearWaterTankEmpty`                                                                                                                                                                                     | `WaterTankEmpty`            |
| `DirtyWaterBoxHoare`, `DrainWaterException`, `CleanCarouselWaterFull`                                                                                                                                     | `DirtyWaterTankFull`        |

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

`getMatterOperationalError()` reads these fields in priority order and returns the first matching `ErrorState`:

| Priority    | Field                        | ErrorState           |
| ----------- | ---------------------------- | -------------------- |
| 1 (highest) | `cleanFluidStatus` error     | `WaterTankMissing`   |
| 2           | `waterBoxFilterStatus` error | `WaterTankLidOpen`   |
| 3           | `dustBagStatus` error        | `DustBinFull`        |
| 4           | `dirtyWaterBoxStatus` error  | `DirtyWaterTankFull` |
| 5 (lowest)  | `clearWaterBoxStatus` error  | `WaterTankEmpty`     |

---

## DockErrorCode → ErrorState Mapping

| DockErrorCode                                     | ErrorState                  |
| ------------------------------------------------- | --------------------------- |
| `WaterEmpty`                                      | `WaterTankEmpty`            |
| `DuctBlockage`                                    | `DustBinFull`               |
| `WasteWaterTankFull`, `CleaningTankFullOrBlocked` | `DirtyWaterTankFull`        |
| `MaintenanceBrushJammed`                          | `BrushJammed`               |
| `DirtyTankLatchOpen`                              | `DirtyWaterTankMissing`     |
| `NoDustbin`                                       | `DustBinMissing`            |
| `None`                                            | `NoError`                   |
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

The plugin optionally sends email alerts when communication with a device is interrupted.

> **Note**: Email notifications are currently wired to **disconnection events only** (via `DisconnectNotificationListener`). Integration with vacuum hardware errors (e.g., triggered by `handleErrorOccurred`) is not yet implemented. See [Email Notification Plan](Email-Notification-Plan) for the planned full integration.

- **Transport**: [nodemailer](https://nodemailer.com/) with SMTP.
- **Trigger**: fires on `DisconnectNotificationListener` events (MQTT client or local TCP client disconnection).
- **Startup test**: if email notifications are enabled, a test email is sent during `onConfigure` to verify SMTP connectivity before any real disconnect occurs.

| Config Key     | Default | Description                            |
| -------------- | ------- | -------------------------------------- |
| `smtpHost`     | —       | SMTP server hostname                   |
| `smtpPort`     | `587`   | SMTP port                              |
| `smtpSecure`   | `false` | Use TLS (`true`) or STARTTLS (`false`) |
| `smtpUser`     | —       | SMTP authentication username           |
| `smtpPassword` | —       | SMTP authentication password           |
| `recipient`    | —       | Email address to receive notifications |
