# Roborock Protocol & Wire Format

This page documents the binary wire format used by Roborock devices, including the message header structure, protocol versioning, encryption algorithms per protocol version, dispatcher selection, and the DPS (Data Point System) key scheme.

---

## Message Header

All protocol versions share the same header layout (big-endian):

| Field        | Size            | Description                                                        |
| ------------ | --------------- | ------------------------------------------------------------------ |
| `version`    | 3 bytes (ASCII) | Protocol version identifier: `"1.0"`, `"A01"`, `"B01"`, or `"L01"` |
| `seq`        | uint32          | Sequence number, incremented per request                           |
| `nonce`      | uint32          | Random nonce for this message                                      |
| `timestamp`  | uint32          | Unix timestamp (seconds)                                           |
| `protocol`   | uint16          | Maps to `Protocol` enum (see below)                                |
| `payloadLen` | uint16          | Length of the encrypted payload in bytes                           |
| `payload`    | bytes           | Encrypted payload (length = `payloadLen`)                          |
| `crc32`      | uint32          | CRC32 checksum over all preceding bytes                            |

Total fixed-length portion (excluding payload): 15 bytes of header fields + 4 bytes CRC32.

---

## Protocol Enum

Source: `src/roborockCommunication/models/protocol.ts`

| Value | Name                | Direction       |
| ----- | ------------------- | --------------- |
| 0     | `hello_request`     | Device → plugin |
| 1     | `hello_response`    | Plugin → device |
| 2     | `ping_request`      | Plugin → device |
| 3     | `ping_response`     | Device → plugin |
| 4     | `general_request`   | Bidirectional   |
| 5     | `general_response`  | Bidirectional   |
| 101   | `rpc_request`       | Plugin → device |
| 102   | `rpc_response`      | Device → plugin |
| 121   | `status_update`     | Device → plugin |
| 122   | `battery`           | Device → plugin |
| 123   | `suction_power`     | Device → plugin |
| 124   | `water_box_mode`    | Device → plugin |
| 301   | `map_response`      | Device → plugin |
| 500   | `device_status_ota` | Device → plugin |

---

## Encryption Per Protocol Version

### V01 (`"1.0"` protocol)

Algorithm: **AES-128-ECB**

```
key = md5(encodeTimestamp(ts) + localKey + "TXdfu$jyZ#TZHsg4").slice(0, 16)
```

`encodeTimestamp` shuffles the hex digits of the timestamp at index positions `[5, 6, 3, 7, 1, 2, 0, 4]`. See `src/roborockCommunication/helper/cryptoHelper.ts:27-30`.

### B01 (`"B01"` protocol)

Algorithm: **AES-128-CBC**

```
iv  = md5hex(nonceHex + "5wwh9ikChRjASpMU8cxg7o1d2E").substring(9, 25)
key = localKey (raw bytes)
```

The IV is derived by hashing the frame nonce concatenated with a fixed salt and extracting a 16-character substring.

### L01 (`"L01"` protocol)

Algorithm: **AES-256-GCM** (authenticated encryption)

```
key = sha256(encodeTimestamp(ts) + localKey + SALT)
iv  = sha256([seq, nonce, ts]).subarray(0, 12)
aad = [seq, connectNonce, ackNonce, nonce, ts]  // 20 bytes
```

The additional authenticated data (AAD) includes both the connection-phase nonces and the per-message nonce, binding the ciphertext to the session context.

---

## Dispatcher Selection

Source: `src/roborockCommunication/protocol/dispatcher/dispatcherFactory.ts`

The correct dispatcher is chosen based on the protocol version (`pv`) stored on the device and the device model suffix:

| Condition                         | Dispatcher             |
| --------------------------------- | ---------------------- |
| `pv = "1.0"`                      | `V10MessageDispatcher` |
| `pv = "L01"`                      | `V10MessageDispatcher` |
| `pv = "B01"` + model suffix `ss*` | `Q10MessageDispatcher` |
| `pv = "B01"` + model suffix `sc*` | `Q7MessageDispatcher`  |

V10 uses named JSON-RPC method calls. B01 dispatchers use numeric DPS keys instead of method names.

---

## Encode Pipeline

Source: `src/roborockCommunication/protocol/serializers/`

Outbound messages follow this serialization pipeline:

1. Dispatcher calls the appropriate command method (e.g. `goHome`, `startCleaning`) → builds a `RequestMessage` with `method` and optional `params`.
2. `AbstractMessageBodyBuilder.buildPayload(request)` wraps the request in the DPS envelope and JSON-stringifies.
3. A protocol-specific body builder applies the envelope format differences (V01/A01/B01/L01 differ in how the DPS key and payload are structured).
4. `AbstractSerializer.encode(payload, nonce, timestamp, localKey)` applies version-specific AES encryption and prepends the binary header (version + seq + nonce + timestamp + protocol + payloadLen).
5. Output: wire-ready binary frame including the trailing CRC32.

---

## Serializer Factory

Source: `src/roborockCommunication/protocol/serializers/messageSerializerFactory.ts`

`MessageSerializerFactory` selects the serializer based on protocol version string:

| Protocol | Serializer      | Encryption                                        |
| -------- | --------------- | ------------------------------------------------- |
| `"1.0"`  | `V01Serializer` | AES-128-ECB (see Encryption Per Protocol Version) |
| `"A01"`  | `A01Serializer` | A01 variant                                       |
| `"B01"`  | `B01Serializer` | AES-128-CBC (see Encryption Per Protocol Version) |
| `"L01"`  | `L01Serializer` | AES-256-GCM (see Encryption Per Protocol Version) |

Encryption details for each serializer are documented in [Encryption Per Protocol Version](#encryption-per-protocol-version).

See [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing) for how the dispatcher selects command codes before serialization.

---

## DPS (Data Point System)

`Dps` is typed as `Record<number | string, string | DpsPayload | Buffer | Record<string, unknown>>`.

The DPS key is the `Protocol` enum value. For example, a response with key `102` carries `rpc_response` data.

### V10/V1 DPS Structure

Payloads are wrapped in a JSON envelope:

```json
{
  "dps": {
    "102": "{\"id\": 1, \"result\": {...}}"
  }
}
```

The inner value is a JSON-stringified RPC result.

### Q10 DPS Structure

Each status field is a separate DPS entry. Keys 121–135 map to individual device status fields (battery, fan power, water mode, etc.).

### Q7 DPS Structure

All status data arrives under a single DPS key `10001` in an envelope:

```json
{
  "method": "prop.get",
  "data": {
    "status": 5,
    "quantity": 100,
    "wind": 3,
    "water": 2,
    "fault": 0
  }
}
```

---

## MessageDeserializer Flow

Source: `src/roborockCommunication/protocol/deserializers/messageDeserializer.ts`

1. **Parse header**: reads the 3-byte version string and validates it against the known set (`V1`, `A01`, `B01`, `L01`).
2. **Early exit for control messages**: `hello_request`, `hello_response`, `ping_request`, `ping_response`, and `general_response` carry no payload — the method returns after parsing the header.
3. **Parse content**: reads `payloadLen`, then the payload bytes, then the 4-byte CRC32.
4. **Verify CRC32**: computes CRC32 over all header and payload bytes and compares against the trailing checksum. Mismatches are logged and the message is discarded.
5. **Decrypt**: calls the version-specific serializer (`V01Serializer`, `B01Serializer`, or `L01Serializer`) with the nonce, timestamp, and `localKey`.
6. **Parse by protocol type**:
   - `rpc_response` or `general_request` → JSON-parses the DPS envelope, returns a `ResponseMessage`.
   - `map_response` → returns the raw decrypted buffer (map data is handled by the map processor).
   - `device_status_ota` → JSON-parses the status payload.
