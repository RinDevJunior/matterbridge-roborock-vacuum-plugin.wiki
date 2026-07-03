# CLI Tool

This page documents the CLI tool bundled with the plugin — its commands, authentication path, connection logic, session file format, and intended use case.

---

## Purpose

The CLI is a **developer and debugging tool** that allows direct interaction with a Roborock device without running the full Matterbridge plugin. It is useful for testing protocol behavior, inspecting device state, verifying credentials, and sending arbitrary RPC commands.

Source: `src/cli/main.ts`

---

## Full Command List

| Command           | Description                                                                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `login`           | Interactive: prompts for email and 2FA code, authenticates, and saves session to `.cli-session.json`                                                                                                                                     |
| `devices`         | Lists all devices found in the saved session                                                                                                                                                                                             |
| `status`          | Fetches and displays the current operational status of a device                                                                                                                                                                          |
| `start`           | Sends a start-cleaning command                                                                                                                                                                                                           |
| `stop`            | Sends a stop command                                                                                                                                                                                                                     |
| `pause`           | Sends a pause command                                                                                                                                                                                                                    |
| `resume`          | Sends a resume command                                                                                                                                                                                                                   |
| `ping`            | Sends a ping to the device and reports latency                                                                                                                                                                                           |
| `room-info`       | Lists all rooms and their numeric IDs (for use with room-cleaning commands)                                                                                                                                                              |
| `map-info`        | Lists available maps                                                                                                                                                                                                                     |
| `legacy-map-info` | V1 vacuums only: fetches live binary map (`get_map_v1`), decrypts the Protocol 301 push inner layer, resolves robot position to a room segment (enriched with room names from `get_multi_maps_list`), and prints position + segment list |
| `clean-mode`      | Retrieves and displays the current clean mode settings                                                                                                                                                                                   |
| `network-info`    | Returns device network information: IP address, MAC address, WiFi SSID                                                                                                                                                                   |
| `scenes`          | Lists all Roborock scenes / routines configured for the device                                                                                                                                                                           |
| `custom`          | Sends an arbitrary RPC method name with optional parameters (fire-and-forget or query mode)                                                                                                                                              |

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

---

## Legacy Map Decryption (`legacy-map-info`)

Source: `src/roborockCommunication/map/legacy/v1MapDecryptor.ts`, `src/cli/commands/legacyMapInfo.ts`

The Protocol 301 map push arrives from `ClientRouter` **outer-decrypted only** — it is not a ready-to-parse `"rr"` binary. Before `LegacyMapParser.parse()` can run, the CLI must decrypt an inner layer:

1. Strip the 24-byte envelope header from the push buffer.
2. Decrypt the remainder with AES-128-CBC, keyed by the session's serialize nonce (`ClientRouter.getSerializeNonce()` exposes `MessageContext.serializeNonce` for this purpose).
3. Gunzip the decrypted bytes to recover the `"rr"`-prefixed binary map.

`LegacyMapParser` itself is unaffected — it only ever consumes the final `"rr"` binary. This inner-decryption step matches the wire format used by ioBroker's and roborock-gitlab's V1 map handling.

---

## Shared Map List Helpers (`map-info` / `legacy-map-info`)

Source: `src/cli/mapListHelpers.ts`

Both `map-info` and `legacy-map-info` resolve the active map and its room names through the same shared helpers, so they follow identical rules:

- `resolveActiveMapId(status)` — derives the active map flag from a device status push (`map_status >> 2`); returns `undefined` if missing or the sentinel value `63` (unknown).
- `parseMapInfoPush(msg)` / `parseDeviceStatusPush(msg)` — push-matcher predicates used with `waitForPush` to pick out the `get_multi_maps_list` result and the device status result from the RPC response stream.
- `extractNamedRooms(mapResult, activeMapId)` — builds a `LegacyNamedRoom[]` (`{ id, name }`) from the `map_info[].rooms[].iot_name` of the map matching `activeMapId`. Returns `[]` when the active map is unknown or the device returned no rooms.
- `roomDisplayName(segmentId, namedRooms)` — looks up a segment's name, returning `''` (caller renders `(unnamed)`) when not found.

`legacy-map-info` requests the V1 map binary, `get_multi_maps_list`, and device status **in parallel** (three concurrent pushes) and enriches the segment list and current-room output with names from the active map. `map-info` already fetched the map list and status this way; it now imports the same helpers instead of duplicating the logic. Names are only ever taken from the **active** map — if active-map detection fails, all segments show `(unnamed)` rather than guessing from another floor plan.
