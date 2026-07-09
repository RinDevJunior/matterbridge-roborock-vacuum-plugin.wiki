# Message Listeners Architecture

The listeners layer sits between the raw transport (MQTT/TCP) and the application handler layer. Incoming `ResponseMessage` objects are routed via a broadcaster to all registered `AbstractMessageListener` instances, which parse protocol-specific content and emit typed payloads upstream.

---

## File Inventory

Source: `src/roborockCommunication/routing/listeners/`

```
listeners/
├── abstractMessageListener.ts          Interface: name, duid, requiresBody, onMessage()
├── abstractConnectionListener.ts       Interface: connection lifecycle events
├── abstractUDPMessageListener.ts       Interface: UDP-specific message listener
├── responseBroadcaster.ts              Interface: register/deregister/onMessage
├── responseBroadcasterFactory.ts       Selects V1 or B01 broadcaster per message
├── v1ResponseBroadcaster.ts            Routes to V1 listeners
├── b01ResponseBroadcaster.ts           Routes to B01 listeners
├── connectionBroadcaster.ts            Pub-sub for connection state events
├── oneShotResponseListener.ts          Generic query-response listener
└── implementation/
    ├── v1StatusListener.ts             V1/L01 device status push
    ├── b01StatusListener.ts            B01/Q7/Q10 device status push
    ├── mapInfoListener.ts              Map and room data (V1, Q7, Q10, binary)
    ├── connectionStateListener.ts      Reconnect / heartbeat management
    ├── disconnectNotificationListener.ts  Email notification on connection events
    ├── deviceStatusListener.ts         Supplemental device status
    ├── helloResponseListener.ts        Local TCP handshake (nonce capture)
    └── mapResponseListener.ts          Raw map binary handler
```

---

## Broadcaster / Listener Pattern

`AbstractMessageListener` interface (`abstractMessageListener.ts`):

```typescript
interface AbstractMessageListener {
  name: string;
  duid: string;
  requiresBody: boolean;
  onMessage(message: ResponseMessage): Promise<void>;
}
```

Registration: `responseBroadcaster.register(listener: AbstractMessageListener)`

`ResponseBroadcasterFactory` routes each inbound `ResponseMessage` to the correct broadcaster based on its protocol version header:

| Protocol version                    | Broadcaster              |
| ----------------------------------- | ------------------------ |
| `"1.0"`, `"A01"`, `"L01"` (non-B01) | `V1ResponseBroadcaster`  |
| `"B01"`                             | `B01ResponseBroadcaster` |

The factory reads `response.header.version` first, then falls back to the stored protocol for the `duid` via `context.getMQTTProtocolVersion(duid)`.

Message flow:

```
ResponseMessage → ResponseBroadcasterFactory.onMessage()
  → select V1 or B01 broadcaster
    → each listener.onMessage()
      → parse protocol-specific content
        → handler dispatch (onStatusChanged, onBatteryUpdate, …)
```

---

## V1StatusListener

Source: `src/roborockCommunication/routing/listeners/implementation/v1StatusListener.ts`

Handles push messages for V1/L01 protocol devices.

- Checks `Protocol.rpc_response` and `Protocol.general_request` DPS keys; ignores other protocols.
- Ignores simple `"ok"` responses and messages without a `state` field.
- Parses `DeviceStatus` DTO fields from `rpcData.result[0]`: `state`, `battery`, `charge_status`, `fan_power`, `water_box_mode`, `distance_off`, `mop_mode`, `seq_type`, `in_cleaning`, `in_returning`, `in_fresh_state`, `is_locating`, `is_exploring`, `in_warmup`, `clean_area`, `clean_time`, `cleaning_info`.
- Extracts `map_status` for active-map tracking: `mapFlag = mapStatus >> 2` (value 63 = no active map, skipped).

Handler call sequence (order matters):

1. `onError` — if `vacuumErrorCode` or `dockErrorCode` is non-zero
2. `onActiveMapChanged` — if map flag changed
3. `onBatteryUpdate` — battery percentage + charge status
4. `onStatusChanged` — resolved device state
5. `onCleanModeUpdate` — current clean mode settings
6. `onServiceAreaUpdate` — cleaning progress + room segment

Wraps calls in `AbstractMessageHandler` which converts these to `NotifyMessageTypes` payloads and fires the `deviceNotify` callback.

---

## B01StatusListener

Source: `src/roborockCommunication/routing/listeners/implementation/b01StatusListener.ts`

Handles push messages for B01 protocol devices (Q7 and Q10 product lines).

### Q10 push path (`tryHandleQ10Push`)

Individual DPS key updates. State is accumulated across messages in `lastState`, `lastBattery`, `lastSuctionPower`, etc.:

| DPS key | `Q10RequestCode`  | Field                                       |
| ------- | ----------------- | ------------------------------------------- |
| 120     | `error_code`      | Vacuum error code                           |
| 121     | `state`           | Operation status                            |
| 122     | `battery`         | Battery percentage                          |
| 123     | `fan_power`       | Suction power (wire 1–8 → V1 range 101–108) |
| 124     | `water_box_mode`  | Water flow (wire 0–3 → V1 range 200–203)    |
| 133     | `charge_status`   | Charge status                               |
| 6       | `clean_time`      | Cleaning time                               |
| 7       | `clean_area`      | Cleaning area                               |
| 138     | `clean_task_type` | Current clean task type                     |

### Q7 response path (`tryHandleQ7Response`)

DPS key `Q7RequestCode.query_response` (10001), JSON envelope `{ "method": "prop.get" | "prop.post", "data": {...} }`:

| Q7 data field                    | Conversion                                      |
| -------------------------------- | ----------------------------------------------- |
| `status`                         | → `OperationStatusCode`                         |
| `quantity`                       | → battery percentage                            |
| `fault`                          | → vacuum error code                             |
| `wind` (1–5)                     | → V1 suction range via `q7WindToV1()`           |
| `water` (1–3)                    | → V1 water range via `q7WaterToV1()` (adds 200) |
| `clean_path_preference`          | → mop route                                     |
| `cleaning_area`, `cleaning_time` | → service area update                           |

---

## MapInfoListener

Source: `src/roborockCommunication/routing/listeners/implementation/mapInfoListener.ts`

Constructor receives: `duid`, `rooms: RoomDto[]`, `areaService: AreaManagementService`, `deviceModel`, `deviceSerial` (for B01 binary decryption), `onActiveMapChanged` callback, `deviceProtocol`, `allowV1AreaUpdate`, `logger`, `enableMultipleMap`.

On each `onMessage()` call, five `tryParse*` methods run in sequence:

1. `tryParseV1MapInfo` — `MultipleMapDto` in `rpc_response` / `general_response`
2. `tryParseV1RoomMap` — raw room mapping array in `rpc_response` / `general_response`
3. `tryParseB01MapInfo` — Q10 DPS key `Q10RequestCode.multimap` (61)
4. `tryParseB01RoomMap` — Q7 `query_response` (10001) with `method = 'service.get_map_list'`
5. `tryParseB01MapBinary` — decrypts `Protocol.map_response` binary via `B01MapParser` (rooms/map ID for production; `currentPose`/`roomMatrix` decoded but unused until Phase 2 — see [B01 Map Parsing](B01-Map-Parsing)); each room's `iot_name` is passed through `normalizeB01RoomName` (strips `rr_*` prefixes, applies title case) before the `MapRoomDto` is built

DTO → Model transformation path:

```
MapRoomDto[] → HomeModelMapper.toRoomMapping() → RoomMapping[]
MultipleMapDto → new MapInfo(dto) → MapInfo
(roomMap, mapInfo) → getSupportedAreas() → { supportedAreas, supportedMaps, roomIndexMap }
→ areaService.setSupportedAreas() / setSupportedMaps() / setSupportedAreaIndexMap()
```

`onActiveMapChanged` is fired when a map ID is embedded in a B01 binary parse result or detected in a Q7 map-list response (the `cur: true` entry).

---

## OneShotResponseListener Pattern

Source: `src/roborockCommunication/routing/listeners/oneShotResponseListener.ts`

`OneShotResponseListener<T>` is a generic fire-and-wait listener:

- Constructor: `(duid, parseFn: (msg) => T | undefined, timeoutMs?)`
- `waitFor(): Promise<T>` — registers a promise that resolves when `parseFn` returns a non-`undefined` value
- Auto-settles on first match; times out after `MESSAGE_TIMEOUT_MS` with a rejection
- Used for query-response flows on dispatchers where the fire-and-forget protocol does not include inline return values (V10 `client.query()` uses this internally)

---

## ConnectionBroadcaster

Source: `src/roborockCommunication/routing/listeners/connectionBroadcaster.ts`

Pub-sub for connection lifecycle events (connected, disconnected, offline, close, error, reconnect). Events are dispatched to all registered `AbstractConnectionListener` instances in registration order.

Consumed by:

- `ConnectionStateListener` — manages reconnect backoff and keepalive
- `DisconnectNotificationListener` — triggers email notifications on disconnect

---

## Cross-Links

- [Status Update Flow](../docs/status-update-flow.md) §1–2 — V1/B01 listener → handler chain
- [Room / Map Sync Flow](../docs/room-map-sync-flow.md) §3 — push listener registration in `ConnectionService`
- [Runtime Handlers Pipeline](Runtime-Handlers-Pipeline) — downstream of listener dispatch
- [Message Dispatchers & Protocol Routing](Message-Dispatchers-Protocol-Routing) — upstream protocol selection
- [MQTT & Local Communication](MQTT-Local-Communication) — `AbstractClient` that hosts broadcasters
