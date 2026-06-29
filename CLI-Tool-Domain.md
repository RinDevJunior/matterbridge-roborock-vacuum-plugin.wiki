# CLI Tool

This page documents the CLI tool bundled with the plugin — its commands, authentication path, connection logic, session file format, and intended use case.

---

## Purpose

The CLI is a **developer and debugging tool** that allows direct interaction with a Roborock device without running the full Matterbridge plugin. It is useful for testing protocol behavior, inspecting device state, verifying credentials, and sending arbitrary RPC commands.

Source: `src/cli/main.ts`

---

## Full Command List

| Command        | Description                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| `login`        | Interactive: prompts for email and 2FA code, authenticates, and saves session to `.cli-session.json` |
| `devices`      | Lists all devices found in the saved session                                                         |
| `status`       | Fetches and displays the current operational status of a device                                      |
| `start`        | Sends a start-cleaning command                                                                       |
| `stop`         | Sends a stop command                                                                                 |
| `pause`        | Sends a pause command                                                                                |
| `resume`       | Sends a resume command                                                                               |
| `ping`         | Sends a ping to the device and reports latency                                                       |
| `room-info`    | Lists all rooms and their numeric IDs (for use with room-cleaning commands)                          |
| `map-info`     | Lists available maps                                                                                 |
| `clean-mode`   | Retrieves and displays the current clean mode settings                                               |
| `network-info` | Returns device network information: IP address, MAC address, WiFi SSID                               |
| `scenes`       | Lists all Roborock scenes / routines configured for the device                                       |
| `custom`       | Sends an arbitrary RPC method name with optional parameters (fire-and-forget or query mode)          |

---

## Authentication

Source: `src/cli/commands/login.ts`

The `login` command uses its **own direct authentication path** — it does not reuse `AuthenticationService` or `AuthenticationCoordinator` from the plugin:

1. Instantiates `RoborockAuthenticateApi` directly.
2. Calls `requestCodeV4(email)` → sends a verification code email.
3. Prompts for the code interactively.
4. Calls `loginWithCodeV4(email, code)` → exchanges the code for auth tokens.

Only **verification-code (2FA) authentication** is supported in the CLI. Password-based authentication is not implemented for the CLI path.

After successful login, the session data is written to `.cli-session.json`.

---

## Connection

Source: `src/cli/connection.ts:33-65`

The CLI reuses `ClientRouter` directly rather than going through `RoborockService`:

1. Creates a `ClientRouter` instance.
2. Registers the device context.
3. Calls `connect()` to establish MQTT.
4. Polls `isReady() && isConnected()` every **200 ms** for up to **10 seconds** until the connection is established.
5. Creates a dispatcher via `MessageDispatcherFactory` for the device's protocol version.

### Local Mode

If the `--local` flag is provided:

1. Fetches the device IP via `getNetworkInfo` (sends a network-info RPC over MQTT first).
2. Registers a local TCP client for that IP.
3. Subsequent commands are routed via the local client by `ClientRouter`.

---

## Session File

Source: `src/cli/types.ts`

The session is stored in `.cli-session.json` in the project root. It persists between CLI invocations so you only need to `login` once per session.

```json
{
  "email": "user@example.com",
  "userData": {
    "rriot": {
      "u": "...",
      "s": "...",
      "k": "...",
      "r": { "m": "mqtts://...", "a": "https://..." }
    }
  },
  "devices": [...]
}
```

| Field      | Description                                                                      |
| ---------- | -------------------------------------------------------------------------------- |
| `email`    | Account email used to log in                                                     |
| `userData` | Full `UserData` object: contains `rriot` with MQTT credentials and API base URLs |
| `devices`  | Array of `Device` objects from the account's home                                |

The `userData.rriot` fields are sufficient to reconstruct both the MQTT connection and the IoT API HTTP calls without re-authenticating.
