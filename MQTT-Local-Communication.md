# MQTT & Local Network Communication

This page documents how the plugin establishes and manages communication with Roborock devices — over the Roborock cloud MQTT broker and directly over the local network via TCP.

---

## Architecture Overview

The plugin uses two parallel communication paths for each device:

| Path  | Protocol      | Transport             | When Used                                |
| ----- | ------------- | --------------------- | ---------------------------------------- |
| Cloud | MQTT (TLS)    | TCP → Roborock broker | Always; fallback for secure requests     |
| Local | Custom binary | TCP socket on LAN     | When device is on same network and ready |

`ClientRouter` arbitrates between the two paths for every outbound request. See [Device Command Execution](Device-Command-Execution) for how this fits into the command dispatch chain.

---

## ClientRouter Routing Logic

Source: `src/roborockCommunication/routing/clientRouter.ts:89-128`

For each outbound request, `ClientRouter.send()` applies the following decision tree:

```
request.secure = true
  → always use mqttClient.send()

request.secure = false
  → getLocalClient(duid)
      not found         → fallback to MQTT
      isReconnecting()  → fallback to MQTT (logged)
      !isReady()        → fallback to MQTT
      otherwise         → use local TCP client
```

Secure requests (e.g. those requiring cloud authentication tokens) always bypass the local path regardless of connectivity.

---

## MQTT Connection

Source: `src/roborockCommunication/mqtt/mqttClient.ts`

### Broker Configuration

The broker URL comes from `userData.rriot.r.m` returned by the Roborock auth API. Connection parameters are derived from auth data:

| Parameter   | Value                                       |
| ----------- | ------------------------------------------- |
| Broker URL  | `userdata.rriot.r.m` (typically `mqtts://`) |
| `clientId`  | `md5(u:k).substring(2, 10)`                 |
| `username`  | same as `clientId`                          |
| `password`  | `md5(s:k).substring(16)`                    |
| `keepalive` | 30 seconds                                  |

### Topics

- **Subscribe**: `rr/m/o/{rriotU}/{mqttUsername}/#`
- **Publish**: `rr/m/i/{rriotU}/{mqttUsername}/{duid}`

### Reconnection Strategy

The MQTT library handles automatic reconnection on drops. Additionally:

- A `setInterval` at `MQTT_FORCE_RECONNECT_INTERVAL_MS` (60 minutes) force-ends and reconnects the MQTT client to prevent silent stale connections.
- If the broker returns 5 consecutive authentication errors (code 5), the client enters a backoff of `AUTH_ERROR_BACKOFF_MS` (60 minutes) before retrying. Both constants live in `src/constants/timeouts.ts`.

---

## Known Limitations and Future Work

- **Recovery mechanism:** the hourly forced reconnect (`keepConnectionAlive`, see Reconnection Strategy) is still the only proactive recovery path.
- **Shelved redesign:** a health-monitor / backoff redesign (PR #145) was reviewed and not adopted. Reasons are recorded in `workspace/review-pr-145-mqtt/answer.md`:
  - Only `get_map_v1` is a secure request, so a health monitor would receive almost no signal.
  - `disconnect()` returns early before clearing backoff timers.
  - Manual reconnect bypasses backoff.
- Any future redesign should address these three points first.

---

## Local UDP Discovery

Source: `src/roborockCommunication/local/udpClient.ts`

`LocalNetworkUDPClient` listens on UDP port **58866** for device broadcast messages. This is used exclusively for B01 devices (Q7/Q10 product line).

**Lifecycle (per device):**

- The client is stored in `ConnectionService.udpClientMap`, keyed by DUID. Port 58866 is shared by all B01 devices.
- It is created only on the fall-through path: the device status carries no IP, or local setup failed. When local setup succeeds (fast path), no UDP socket is opened.
- Re-initialising a device calls `closeUdpClient(duid)` on the old client first. Shutdown closes every stored client and clears the map.

Broadcast message formats:

- **V10**: AES-128-ECB encrypted, key = `qWKYcdQWrbm9hPqe`
- **L01**: AES-256-GCM encrypted

Each message deserializes to `NetworkInfo { duid, ip }`. When `ConnectionService` sees a broadcast from a known `duid`, it calls `setupLocalClient(device, ip)` to initiate a direct TCP connection to that device.

---

## Local TCP Client

Source: `src/roborockCommunication/local/localClient.ts`

The local client connects to the device IP on TCP port **58867**.

### Connection Handshake

On connect, the client sends a hello message (V1 or L01 protocol format). The device responds with a nonce, which is also used to determine the device's protocol version for all subsequent frames.

### Frame Format

Frames use a 4-byte big-endian length prefix followed by the payload. See [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) for full header and encryption details.

### Keepalive

- Ping sent every **5 seconds**.
- If no ping response is received within **15 seconds** → `disconnect()` + `connect()` (full reconnect).

---

## AbstractClient

Source: `src/roborockCommunication/routing/abstractClient.ts`

`AbstractClient` is the base class for all communication clients. It owns the serializer, deserializer, and both broadcasters.

**Owned resources:**

| Resource                | Type                    | Role                                            |
| ----------------------- | ----------------------- | ----------------------------------------------- |
| `serializer`            | `MessageSerializer`     | Encodes outbound messages                       |
| `deserializer`          | `MessageDeserializer`   | Decodes inbound binary frames                   |
| `responseBroadcaster`   | `ResponseBroadcaster`   | Routes decoded messages to registered listeners |
| `connectionBroadcaster` | `ConnectionBroadcaster` | Pub-sub for connection state events             |

**Abstract methods** (implemented by concrete subclasses):

- `sendInternal(duid, request): void` — transport-specific send (MQTT publish or TCP write)
- `isConnected(): boolean` — transport-specific connectivity check

**Concrete template methods:**

- `connect()` / `disconnect()` — start/stop the connection state listener
- `send(duid, request)` — delegates to `sendInternal`
- `query<T>(duid, request, parseFn, timeoutMs?)` — registers a `OneShotResponseListener`, sends the request, and awaits the typed response
- `registerMessageListener(listener)` — adds a listener to the `responseBroadcaster`
- `registerConnectionListener(listener)` — adds a listener to the `connectionBroadcaster`
- `registerDevice(duid, localKey, pv, nonce)` — stores device context in `MessageContext`

**Concrete implementations:**

| Class                | Source                                           | Transport                                          |
| -------------------- | ------------------------------------------------ | -------------------------------------------------- |
| `MQTTClient`         | `src/roborockCommunication/mqtt/mqttClient.ts`   | TLS MQTT, auto-reconnect, topic-based subscription |
| `LocalNetworkClient` | `src/roborockCommunication/local/localClient.ts` | LAN TCP, low-latency, 5-second keepalive ping      |

See [Message Listeners Architecture](Message-Listeners-Architecture) for the broadcaster/listener pub-sub pattern hosted by `AbstractClient`.

---

## ConnectionService and ClientManager

- **`ClientManager`** (`src/services/clientManager.ts`) holds a single `ClientRouter` instance per `UserData` object. It is the authoritative owner of client lifecycle.
- **`ConnectionService`** orchestrates device registration: `registerDevice` stores device context, `connect` establishes MQTT first, then attempts the local TCP path.
- When MQTT connects successfully, `device.specs.hasRealTimeConnection = true` is set. This flag is checked by the cloud-polling skip condition in `PlatformRunner`.

After a new device connection is established, `synchronizeMessageClients()` propagates the updated `ClientRouter` reference to all dependent services that hold a reference.

---

## Message Lifecycle

### Outbound (send)

1. `RequestMessage` is built by the dispatcher with method name and parameters.
2. `AbstractMessageBodyBuilder.buildPayload` wraps it in the DPS envelope and JSON-stringifies.
3. `AbstractSerializer.encode` applies version-specific AES encryption and prepends the binary header.
4. The resulting binary frame is sent via TCP write (local) or MQTT publish (cloud).

### Inbound (receive)

1. MQTT `onMessage` callback or local socket `onMessage` fires with raw binary.
2. `MessageDeserializer.deserialize` parses the header, verifies the CRC32, and decrypts the payload.
3. The resulting `ResponseMessage` is passed to `ResponseBroadcaster.onMessage`.
4. All registered `AbstractMessageListener` instances inspect the message. Relevant listeners (e.g. `V1StatusListener`, `B01StatusListener`) extract status data and emit it upstream.
