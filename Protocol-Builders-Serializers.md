# Protocol Builders & Serializers

Outbound Roborock messages are built in two stages before they hit the wire:

1. **Body builders** — turn a `RequestMessage` into a JSON payload string (DPS envelope).
2. **Serializers** — encrypt that string and wrap it in the binary frame (version, seq, nonce, timestamp, protocol, CRC32).

Inbound messages reverse the path in `MessageDeserializer` (see [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format)).

Dispatchers (V10/Q7/Q10) construct `RequestMessage` objects; `MessageSerializer` and `MessageDeserializer` are protocol-version agnostic orchestrators.

---

## End-to-End Outbound Flow

```
AbstractMessageDispatcher
        │
        ▼
  RequestMessage  (method, params, dps, protocol, secure, …)
        │
        ▼
  MessageSerializer.serialize(duid, request)
        │
        ├── hello_request / ping_request → empty payload (no encryption)
        │
        └── otherwise:
              MessageBodyBuilderFactory.getMessageBodyBuilder(version, useUnknown)
                    │
                    ▼
              buildPayload(request, context) → JSON string
                    │
                    ▼
              MessageSerializerFactory.getMessageSerializer(version)
                    │
                    ▼
              encode(payload, localKey, timestamp, seq, nonce, …) → Buffer
                    │
                    ▼
              23-byte header + encrypted payload + CRC32
```

Source: `src/roborockCommunication/protocol/serializers/messageSerializer.ts`

---

## MessageSerializer

Source: `src/roborockCommunication/protocol/serializers/messageSerializer.ts`

| Responsibility          | Detail                                                                  |
| ----------------------- | ----------------------------------------------------------------------- |
| Supported wire versions | `V1` (`"1.0"`), `A01`, `B01`, `L01`                                     |
| Sequence counter        | Per-serializer instance; incremented on each `buildBuffer`              |
| Version resolution      | `request.version ?? context.getMQTTProtocolVersion(duid)`               |
| No-payload protocols    | `hello_request`, `ping_request` — skips encryption entirely             |
| Local key required      | Throws if `context.getLocalKey(duid)` is missing for encrypted messages |
| Unknown body fallback   | When `request.body` is set, uses `UnknownMessageBodyBuilder`            |

Frame layout (encrypted messages):

| Offset | Field                      |
| ------ | -------------------------- |
| 0–2    | 3-byte ASCII version       |
| 3–6    | `seq` (uint32 BE)          |
| 7–10   | `nonce` (uint32 BE)        |
| 11–14  | `timestamp` (uint32 BE)    |
| 15–16  | `protocol` (uint16 BE)     |
| 17–18  | `payloadLen` (uint16 BE)   |
| 19+    | encrypted payload          |
| end-4  | CRC32 over preceding bytes |

---

## MessageBodyBuilderFactory

Source: `src/roborockCommunication/protocol/builders/messageBodyBuilderFactory.ts`

| Protocol version | Builder class               | Payload shape                                                                           |
| ---------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| `V1` (`"1.0"`)   | `V01MessageBodyBuilder`     | `{ dps: { [protocol]: JSON.stringify(DpsPayload) }, t }` with optional `security` block |
| `L01`            | `L01MessageBodyBuilder`     | Same as V01; remaps `general_request` → `rpc_request` in DPS key                        |
| `A01`            | `A01MessageBodyBuilder`     | `{ dps: request.dps, t }` — dispatcher supplies DPS map                                 |
| `B01`            | `B01MessageBodyBuilder`     | `{ dps: request.dps, t }` — dispatcher supplies DPS map                                 |
| (fallback)       | `UnknownMessageBodyBuilder` | Parses pre-built `request.body` JSON, injects `t`                                       |

### V01 / L01 body (RPC-style)

`V01MessageBodyBuilder` wraps:

```json
{
  "dps": { "101": "{\"id\":…,\"method\":\"get_status\",\"params\":[],…}" },
  "t": 1710000000
}
```

When `request.secure` is true, adds `security.endpoint` and `security.nonce` from `MessageContext`.

### B01 / A01 body (DPS-style)

Q7 and Q10 dispatchers populate `request.dps` directly (e.g. `{ "10001": { … } }`). Builders only add the timestamp wrapper.

### Unknown body builder

Used when the caller provides a raw JSON `request.body` (legacy / escape hatch). Throws if `body` is missing.

---

## MessageSerializerFactory

Source: `src/roborockCommunication/protocol/serializers/messageSerializerFactory.ts`

| Protocol version | Serializer      | Encryption                                                      |
| ---------------- | --------------- | --------------------------------------------------------------- |
| `V1` (`"1.0"`)   | `V01Serializer` | AES-128-ECB; key = `md5(encodeTimestamp(ts) + localKey + SALT)` |
| `A01`            | `A01Serializer` | AES-128-CBC; IV from `md5hex(nonce + salt).substring(8, 24)`    |
| `B01`            | `B01Serializer` | AES-128-CBC; IV from `md5hex(nonce + salt).substring(9, 25)`    |
| `L01`            | `L01Serializer` | Same family as V01 (see wire-format page)                       |

`AbstractSerializer` interface: `encode(payload, localKey, timestamp, sequence, nonce, connectNonce?, ackNonce?)` and matching `decode`.

`SALT` constant: `TXdfu$jyZ#TZHsg4` in `src/roborockCommunication/helper/cryptoHelper.ts`.

---

## MessageDeserializer (inbound)

Source: `src/roborockCommunication/protocol/deserializers/messageDeserializer.ts`

Mirrors the serializer factory for decryption, then branches on `header.protocol`:

| Protocol                          | Handling                                                       |
| --------------------------------- | -------------------------------------------------------------- |
| hello/ping/general_response       | No payload body                                                |
| `rpc_response`, `general_request` | Parse JSON → `dps` → stringify nested DPS values               |
| `map_response` (301)              | Opaque binary buffer in `ResponseBody`                         |
| `device_status_ota` (500)         | JSON parse; warn and return empty body on failure              |
| Other                             | Best-effort JSON parse via `deserializeUnknownProtocolPayload` |

CRC32 is validated before decryption. Missing local key logs a notice and returns header-only response (cross-device noise on shared MQTT).

---

## Relationship to Dispatchers

| Layer         | Package                   | Responsibility                          |
| ------------- | ------------------------- | --------------------------------------- |
| Dispatchers   | `protocol/dispatcher/`    | Application commands → `RequestMessage` |
| Body builders | `protocol/builders/`      | `RequestMessage` → JSON string          |
| Serializers   | `protocol/serializers/`   | JSON string → encrypted bytes           |
| Deserializer  | `protocol/deserializers/` | Wire bytes → `ResponseMessage`          |

Dispatcher selection (V10 vs Q7 vs Q10) is documented in [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing). Builders and serializers key only on **wire protocol version** (`pv`), not on Q7/Q10 suffix.

---

## Tests

| File                                                                                  | Coverage                 |
| ------------------------------------------------------------------------------------- | ------------------------ |
| `src/tests/roborockCommunication/helper/messageSerializer.test.ts`                    | V01 serialize round-trip |
| `src/tests/roborockCommunication/helper/messageSerializerDeserializer.test.ts`        | Cross-version frames     |
| `src/tests/roborockCommunication/helper/messageSerializerDeserializer.A01B01.test.ts` | A01/B01 encryption       |
| `src/tests/roborockCommunication/helper/messageDeserializer.test.ts`                  | Inbound parsing          |
| `src/tests/roborockCommunication/helper/messageProcessorFactory.test.ts`              | Factory wiring           |

---

## Cross-Links

- [Roborock Protocol & Wire Format](Roborock-Protocol-Wire-Format) — header layout, encryption detail, Protocol enum
- [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing) — who builds `RequestMessage`
- [Device Command Execution](Device-Command-Execution) — full command call chain
- [B01 Map Parsing](B01-Map-Parsing) — `map_response` opaque payload handling
