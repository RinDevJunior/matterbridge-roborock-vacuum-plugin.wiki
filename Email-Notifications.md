# Email Notifications

Opt-in SMTP email alerts for device connection events. Configured under **Advanced Features → Email Notification** in the plugin schema.

**Status:** Implemented

---

## Overview

When enabled, the plugin sends emails via [nodemailer](https://nodemailer.com/) for connection lifecycle events on both **local TCP** and **MQTT** clients.

A **startup test email** is sent during `onConfigure()` when notifications are enabled, to verify SMTP settings before any real event occurs.

The **SEND TEST EMAIL** button sends one test with the values on the form (no save needed). `PlatformConfigManager.smtpPairingWarning` warns when port and TLS do not match (587 with TLS on, or 465 with TLS off).

---

## Configuration

Source: `src/platform/platformConfigManager.ts`, `matterbridge-roborock-vacuum-plugin.schema.json`

| Key            | Default | Description                                     |
| -------------- | ------- | ----------------------------------------------- |
| `enabled`      | `false` | Master switch                                   |
| `smtpHost`     | —       | SMTP server hostname (required when enabled)    |
| `smtpPort`     | `587`   | SMTP port                                       |
| `smtpSecure`   | `false` | `true` for TLS (port 465); `false` for STARTTLS |
| `smtpUser`     | —       | SMTP username / From address                    |
| `smtpPassword` | —       | SMTP password                                   |
| `recipient`    | —       | Alert recipient address                         |

`PlatformConfigManager.emailNotificationSettings` returns `undefined` when `enabled` is `false`.

---

## Architecture

| Component                        | Source                                                                                         | Role                                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `EmailNotificationService`       | `src/services/emailNotificationService.ts`                                                     | nodemailer wrapper; `send()`, `sendTestEmail()`                  |
| `DisconnectNotificationListener` | `src/roborockCommunication/routing/listeners/implementation/disconnectNotificationListener.ts` | Connection event → email                                         |
| `ConnectionService`              | `src/services/connectionService.ts`                                                            | Creates service once; registers listener on local + MQTT clients |

`DisconnectNotificationListener` is registered on **both** `LocalNetworkClient` and `MQTTClient` connection broadcasters. The email subject includes the connection type (`Local` or `MQTT`).

---

## Events that send email

| Listener callback | Fires email?        |
| ----------------- | ------------------- |
| `onDisconnected`  | Yes                 |
| `onConnected`     | Yes                 |
| `onError`         | Yes                 |
| `onOffline`       | Yes                 |
| `onClose`         | Yes                 |
| `onReconnect`     | No (debug log only) |

> Vacuum hardware errors (`handleErrorOccurred`) do **not** trigger email today. See [Error Handling & Reporting](Error-Handling-Reporting).

---

## Registration flow

Source: `src/services/connectionService.ts`

1. `getEmailService()` lazily creates one `EmailNotificationService` when `isEmailNotificationEnabled` is true.
2. After each local client is set up → `new DisconnectNotificationListener(emailService, logger, 'Local')`.
3. After MQTT client is created → `new DisconnectNotificationListener(emailService, logger, 'MQTT')`.
4. `sendTestEmailNotification()` delegates to `emailService.sendTestEmail()`.

---

## Cross-links

- [Configuration Domain](Configuration-Domain) — full config schema
- [MQTT & Local Communication](MQTT-Local-Communication) — connection lifecycle
- [Startup & Initialization](Startup-Initialization) — startup test email in `onConfigure`
- [Error Handling & Reporting](Error-Handling-Reporting) — vacuum error reporting (separate from connection emails)
